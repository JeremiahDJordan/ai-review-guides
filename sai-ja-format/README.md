# SAI `GA` and `JA` On-Disk File Formats

Interactive visual design guide with the animated on-disk data-flow diagram, byte-level explorers, and benchmark charts:
<https://jeremiahdjordan.github.io/ai-review-guides/sai-ja-format/>

Updated 27 December 2026. Documents Cassandra SAI format `GA` (`V9OnDiskFormat`) and format `JA` v4 + Pareto Block-Max WAND (`V10OnDiskFormat`, pure Java, upcoming iteration on top of `poc/sai-ja-format`; `ga` / `Version.LATEST = GA` remains the default format unless changed).

## Overview

Storage-Attached Index (SAI) format **`JA`** (`V10OnDiskFormat`) extends **`GA`** (`V9OnDiskFormat`). Per-SSTable primary key maps (`V9` key stores), `META` (`SegmentMetadata` + `TermsDistribution`), and JVector v6 vector graphs stay identical to `GA`. Format `JA` v4 replaces both the literal byte-trie and the 1D numeric BKD tree with one unified `TERMS_DATA` + `POSTING_LISTS` engine, omits `DOC_LENGTHS` on non-BM25 indexes, adds per-load 4 KiB page CRC32C verification via `FileHandle.Builder#comparePages`, and adds compact multi-level Pareto Block-Max WAND on BM25-eligible literals.

```mermaid
flowchart LR
  subgraph GA["SAI GA (V9OnDiskFormat)"]
    GPK["Per-SSTable V9 Key Stores<br/>RowToToken, RowToPartition,<br/>PKBlocks / CKBlocks"]
    GLIT["Literal Indexes<br/>TermsData (byte-trie) +<br/>PostingLists (FoR LE) + DocLengths"]
    GNUM["1D Numeric Indexes<br/>KDTree (1,024-pt BKD LE) +<br/>KDTreePostingLists (LE)"]
    GVEC["Vector Indexes (V3/V8)<br/>PQ + TermsData (JVector v6)<br/>+ PostingLists (V5)"]
  end

  subgraph JA["SAI JA v4 (V10OnDiskFormat + Block-Max WAND)"]
    JPK["Per-SSTable V9 Key Stores<br/>(unchanged)"]
    JUNI["Unified Literal & 1D Numeric Engine<br/>TERMS_DATA (BE) + POSTING_LISTS (BE)<br/>4 KiB-aligned segments + PageCheck CRC32C [4092..4095]<br/>V10UpperTrie (DFA walk) + 63x64B/page Bloom<br/>Local-span / split-slot Sec B + (blocksStart, footerOffset)<br/>Unpadded PFOR-128 + Pareto Block-Max WAND (BM25 only)<br/>DOC_LENGTHS written ONLY on BM25-eligible literals"]
    JVEC["Vector Indexes (V3/V8)<br/>(unchanged)"]
  end

  GPK -- "Unchanged" --> JPK
  GLIT -- "Re-architected" --> JUNI
  GNUM -- "KDTree eliminated" --> JUNI
  GVEC -- "Unchanged" --> JVEC
```

## Side-by-Side Comparison (`GA` vs `JA` v4)

| Area | SAI `GA` (`V9OnDiskFormat`) | SAI `JA` v4 (`V10OnDiskFormat`) |
|---|---|---|
| Per-SSTable components | `GroupComplete`, `GroupMeta`, `RowToToken`, `RowToPartition`, `PartitionToSize`, `PKBlocks/Offsets` (+ `CKBlocks/Offsets` on wide tables) | Identical |
| Literal index files | `Meta`, `TermsData` (BE byte-trie), `PostingLists` (LE FoR), `DocLengths` (BE, all literals) | `Meta`, `TermsData` (BE), `PostingLists` (BE); `DocLengths` omitted on raw strings & collections (2 open FDs instead of 3) |
| 1D numeric index files | `Meta`, `KDTree` (LE), `KDTreePostingLists` (LE) | Unified `Meta`, `TermsData` (BE), `PostingLists` (BE); `KDTree*` eliminated |
| Vector ANN files | `Meta`, `PQ`, `TermsData` (JVector v6), `PostingLists` (V5) | Identical (`compression` option disallowed) |
| Dictionary & DFA | Full byte-trie or 1,024-pt BKD leaves + heap inner tree | `V10UpperTrie` (`IncrementalTrieWriter` + direct DFA-guided `AutomatonWalker`) over self-framing 4,092-byte two-section leaf blocks |
| Fast negative lookup | None | Power-of-2 foldable split-block Bloom filter packing 63 x 64-byte blocks (4,032 B) per 4 KiB page (strings with >=4 blocks, 256..42M terms, ~0.8% FPR) |
| Leaf Section B postings | Full FoR block + `BlocksSummary` in `POSTING_LISTS` | Local-span bit-packed singletons (`bit 9`), mixed 2-bit tags + split slots (`bit 10`), inline pool (<=255 rows / 256 B), and 20-byte `(blocksStart, footerOffset, totalCount)` external descriptors |
| Large posting lists | 128-row Lucene `DirectWriter` FoR blocks; interleaved `[delta, freq]` | Unpadded pure-Java **PFOR-128 with patched exceptions** (rows & separated PFOR freqs; no 1 B dense fallback) + factor-8 grouped delta-VInt skip directory |
| BM25 top-K scoring | Full posting + `DOC_LENGTHS` scan + per-hit maps | **Block-Max WAND (`V10Bm25Scorer`)** over factor-8 multi-level Pareto `(freq, 1 B SmallFloat norm)` impacts (BM25-only; +3.20% total), zero per-hit maps, lazy Phase-2 refill (`EXACT(0)` parity) |
| Numeric range pyramid | 2-pass `OneDimBKDPostingsWriter` (reads back `KDTree`) | Single-pass memory-bounded `V10RowIdSet` pyramid (16 MiB cap, skips unreachable group 0 & trailing groups) + bounded `RangeCollector` spillover (4 MiB bitset cap) |
| Block compression | None | Opt-in key-only Section A compression (`LZ4`/`Zstd`, 4 KiB default / 32 KiB max, 12.5% skip threshold, 0 B inner block CRC) |
| Per-load integrity | Header/footer magic on open; full-file CRC32 on scrub | 4 KiB-aligned segments + inline `[4092..4095]` page-index-bound CRC32C verified per load by `CheckedChunkReader` (1 direct retry) and on first touch by `CheckedMmapRebufferer` via `FileHandle.Builder#comparePages` |
| Default write version | `Version.LATEST = GA` | Opt-in via `-Dcassandra.sai.latest.version=ja` |

## Physical File Layouts (`JA` v4)

### Per-Load 4 KiB Page Integrity (`InlinePageCheck` + `CheckedChunkReader` / `CheckedMmapRebufferer`)

Every segment of `TERMS_DATA` and `POSTING_LISTS` begins on a 4 KiB physical page boundary. Every full 4 KiB page holds `4,092` bytes of usable payload (`[0..4091]`) plus a 4-byte big-endian page-index-bound CRC32C trailer at `[4092..4095]` (0.098% disk overhead):

```text
+---------------------------------------------------------------+-------------------+
| Usable Payload [0..4091] (4,092 B; 4 KiB / 64 B / 8 B aligned) | CRC32C [4092..4095]|
+---------------------------------------------------------------+-------------------+
```

- `V10OnDiskFormat#pageCheckFor` wires `InlinePageCheck` into `FileHandle.Builder#comparePages(PageCheck)`, removing custom per-segment verifier maps and recovery-epoch plumbing.
- **`ChunkCache` (`CheckedChunkReader`)**: verifies every 4 KiB page on load before inserting into `ChunkCache` (and on uncached reads). On a CRC mismatch, short read, or transient `NoSuchFileException`, it performs **one direct storage retry** before throwing `CorruptSSTableException` (wrapping `CorruptIndexException`).
- **`mmap` (`CheckedMmapRebufferer`)**: lazily allocates an off-heap 1-bit-per-page bitmap (32 KiB per 1 GiB) and verifies each 4 KiB page on first touch, returning contiguous slices across adjacent verified pages with zero warm-read CRC CPU.
- **Multi-segment alignment & partial final pages**: appended segments pad the preceding segment's 16-byte `SAICodecUtils` footer page to 4,092 bytes, stamp its CRC32C, and begin cleanly at the next 4 KiB boundary. Final partial pages stay unpadded whenever payload + 4 B CRC32C + 16 B footer fit inside `4,092` bytes.

### `JA` v4 `TERMS_DATA` (4,092 B Usable Pages, Big-Endian)

```text
+-----+--------------------+-----+---------+-----+---------------+-----+-------------+-----+-----+
| Hdr | Leaf Blocks        | CRC | Aux Dir | CRC | V10UpperTrie  | CRC | Bloom Fltr  | CRC | Ftr |
| 7 B | 4,092 B uncomp /   | 4 B | (num    | 4 B | Incremental   | 4 B | 63x64B=4032 | 4 B | 16B |
| "ja"| 4-32K comp leaves  | end |  opt)   | end | Trie + DFA    | end | per 4K page | end | CRC |
+-----+--------------------+-----+---------+-----+---------------+-----+-------------+-----+-----+
      ^                          ^               ^                     ^
      root (blocksStart)         aux_dir_start   trie_root             filter_start
      (All region pointers live in META SegmentMetadata.ComponentMetadata)
```

### Two-Section Leaf Block (`V10BlockCodec` v4)

```text
Uncompressed compact (10 B header, 0 B block trailer; 16 B if FLAG_WIDE_BLOCK):
  [u16 entryCount][u16 flags][u16 secALen][u16 secBLen][u16 prevBlockDelta][Section A][Section B]

Key-only compressed compact (12 B header, 0 B inner block CRC; 20 B if FLAG_WIDE_BLOCK):
  [u16 entryCount][u16 flags][u16 secARawLen][u16 secAStoredLen][u16 secBLen][u16 prevBlockDelta]
  [Compressed Section A (LZ4/Zstd)] [Raw Section B]
  |<------ compressed only ------->| |<-- always raw so readSectionBOnly() skips decompression -->|
```

- **String Section A (`V10StringLeafBlock`)**: `[vint blockPrefixLen][blockPrefix][u16 numRestarts][u16/u32 restarts (interval 8)][opt h2Tags][front-coded entries]`; uncompressed leaves target `4,092` B and `<= 128` entries.
- **Numeric Section A (`V10NumericLeafBlock`)**: `[u16 chunkCount][u32 chunkOffsets[]]` + up to 128-element columnar chunks (`INT4`/`INT8` base + O(1) bit-packed deltas; `FIXED_BYTES` common prefix + fixed stride) with mid-chunk leaf flushing so repeated numeric values stay single-page zero-copy.
- **Compact Section B (`V10SectionB`)**:
  - **All-singletons**: fixed-width `1..4 B` row IDs OR local-span delta bit-packing (`FLAG_ROW_ID_DELTA_BITPACKED`, bit 9: `[i32 baseRow][u8 bw (0..31)][packed deltas]`, O(1) lookup).
  - **Mixed**: 2-bit packed tags (`(N+3)>>>2` B), uniform `1..4 B` slots OR split slots (`FLAG_SPLIT_SLOTS`, bit 10: separate compact widths for singletons and inline offsets), **20-byte external descriptors `(u64 blocksStart, u64 footerOffset, u32 totalCount)`**, and `inlinePool` (`<= 255` rows, `<= 256` B, with `ALL_ONE` / `RAW_BYTE` / `VINT` / `SPARSE` freq modes).

### `JA` v4 `POSTING_LISTS` & Pareto Multi-Level Block-Max WAND

```text
+-----+------------------------------------------+-----+-------------------------------+-----+-----+
| Hdr | Unpadded PFOR-128 Posting Blocks         | CRC | Factor-8 Skip Tree & Pareto   | CRC | Ftr |
| 7 B | 1 B fused hdr (bw|minD1|exc|wide)        | 4 B | u8 dirFlags, groupMaxRowIds[],| 4 B | 16B |
|     | 4-lane bw*16 B + <=31 patched exceptions | end | L0 delta-VInt + <=3 Pareto    | end | CRC |
|     | Separated PFOR freqs; 0xFF tail (<128r)  |     | (freq, 1 B SmallFloat norm)   |     |     |
|     | Streams smoothly across 4 KiB pages      |     | + L1..L4 coarse (8^L, BM25)   |     |     |
+-----+------------------------------------------+-----+-------------------------------+-----+-----+
```

- **Dual entry from Section B**: sequential `nextPosting()` starts at `blocksStart` with zero footer I/O; `advance()` and Block-Max WAND jump straight to `footerOffset` and defer loading Block 0 until needed.
- **Pareto impacts (`V10Bm25Impacts`, BM25-only)**: floor-quantizes `docLen` via `SmallFloat.intToByte4(docLen)` (`decodeNorm(norm) <= docLen`) and keeps up to `3` non-dominated `(freq, norm)` pairs per 128-row block and factor-8 coarse superblock (`8^L` blocks, up to 4 levels). Single-pair skylines (`freq <= 127`) encode in 2 bytes. Non-BM25 indexes pay 0 bytes.
- **Block-Max WAND (`V10Bm25Scorer`)**: shared BM25 path with zero per-hit maps, skipping coarse superblocks, PFOR-128 blocks, frequencies, and `DOC_LENGTHS` reads whose upper bound cannot beat `theta`. Seamless lazy Phase-2 refill (`4x` growth, up to 3 WAND passes then full drain) handles tombstones, overwrites, and post-filters in strict `(score DESC, rowId ASC)` order with `EXACT(0)` parity.

## Compression, Peer Guard & Exact 4-Step Rollback Order

- **Key-only compression (`IndexCompressionOptions`)**: configured with `WITH OPTIONS = {'compression': '{"class": "ZstdCompressor", "compression_level": 1}'}` on non-vector indexes. Compresses Section A blocks up to 32 KiB (4 KiB default) when saving at least 12.5% (`min_compress_ratio = 1.142857`), honors `flush_compression`, and rejects encrypting compressors.
- **Peer & compatibility guard**: `MessagingService.supportsSaiBlockCompression()` requires all peers to support DataStax 5.0 messaging version **DS 23** (`version >= VERSION_DS_23 && version < VERSION_DS_30`, excluding **DS 30 / 6.0** and **DSE 6.8**) and `storage_compatibility_mode` in `UPGRADING` or `NONE`.
- **Exact 4-step rollback order** before downgrading to a release without `JA`:
  1. Unset `cassandra.sai.latest.version` (do **not** set it to `ga` if rolling back to HCD 1.2 in `HCD_1`, because HCD 1.2 uses `ec`).
  2. Restart the node so the static property takes effect.
  3. Drop and recreate any indexes using the `compression` option without it.
  4. Run `nodetool upgradesstables -a` to rewrite SSTable SAI components.

## Measured Benchmarks (x86-64 Zen 5 XFS NVMe & arm64, OpenJDK 25)

All runs execute pure Java (zero JNI) on OpenJDK 25.0.5 over both `ChunkCache` and `mmap`. Strings, 1D Numerics, Large Postings, and Bloom Filter tables report **3-round medians across isolated JVMs** on a quiet 32-core x86-64 (Zen 5) XFS NVMe host. The 1M-doc and 250K-doc BM25 Block-Max WAND tables report isolated-JVM steady-state benchmark medians on both 32-core x86-64 (Zen 5, XFS NVMe) and arm64 Linux.

### 1. Strings (x86-64 Zen 5, `ChunkCache` & `mmap`, 3-Round Isolated-JVM Medians)

| Dataset | Variant | Total KiB (vs GA) | Build ms (CC/mm) | Hit ns (CC/mm) | In-Miss ns (CC/mm) | Prefix us (CC/mm) | LIKE us (CC/mm) | 4K H / M (CC) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| English-200K | GA | 1,290.3 (base) | 105.7 / 112.1 | 382.9 / 262.3 | 239.6 / 167.6 | 1,736.1 / 1,237.5 | 1,665.6 / 1,545.9 | 3.00 / 2.00 |
| English-200K | **JA v4** | **811.5 (-37.1%)** | 63.0 / 63.7 | 468.3 / 414.2 | **88.0 / 78.3** | **295.2 / 294.1** | **555.6 / 540.6** | 3.00 / **1.00** |
| English-200K | JA v4 LZ4 / Zstd-1 | 735.5 / **719.5 (-44.2%)** | 65.0 / 73.9 (CC) | 828.7 / 2,520.2 (CC) | 82.9 / 87.0 (CC) | 305.4 / 307.7 (CC) | **472.3** / 684.4 (CC) | 3.88 / 1.00 |
| URL-200K | GA | 7,963.8 (base) | 211.5 / 216.6 | 795.8 / 773.0 | 585.5 / 479.0 | 551.9 / 528.1 | 74,372.3 / 72,130.9 | 3.53 / 2.48 |
| URL-200K | **JA v4** | **2,728.1 (-65.7%)** | **63.0 / 62.6** | 1,046.5 / 929.4 | **89.7 / 82.7** | **37.5 / 35.2** | **2,294.4 / 2,234.7** | 3.94 / **1.05** |
| URL-200K | JA v4 LZ4 / Zstd-1 | 1,320.1 / **1,088.1 (-86.3%)** | 64.4 / 69.6 (CC) | 1,616.8 / 3,663.4 (CC) | 93.5 / 109.9 (CC) | **34.6** / 36.9 (CC) | 3,224.7 / 15,253.3 (CC) | 4.16 / 1.03 |
| UUID-200K | GA | 20,362.7 (base) | 312.2 / 316.0 | 610.2 / 467.3 | 270.8 / 194.8 | 419.9 / 401.2 | 97,634.3 / 93,095.9 | 3.86 / 2.88 |
| UUID-200K | **JA v4** | **8,172.1 (-59.9%)** | **41.0 / 35.0** | **426.6 / 360.8** | **72.9 / 60.1** | **10.8 / 14.8** | **10,833.9 / 10,568.6** | 3.95 / **1.00** |
| UUID-200K | JA v4 LZ4 / Zstd-1 | 7,652.1 / **4,780.1 (-76.5%)** | 38.3 / 47.0 (CC) | 601.7 / 3,799.3 (CC) | 79.8 / 103.6 (CC) | 36.1 / 18.9 (CC) | 10,846.3 / 16,273.6 (CC) | 4.64 / 1.00 |
| UUID-1M | GA | 92,474.9 (base) | 1,371.6 / 1,322.7 | 640.1 / 500.5 | 323.9 / 230.9 | — | — | 4.00 / 3.00 |
| UUID-1M | **JA v4** | **41,380.5 (-55.3%)** | **155.7 / 124.7** | **494.6 / 365.9** | **88.4 / 99.3** | — | — | 4.00 / **1.00** |
| UUID-1M | JA v4 LZ4 / Zstd-1 | 38,688.5 / **24,540.5 (-73.5%)** | 133.4 / 171.4 (CC) | 871.8 / 3,965.2 (CC) | 76.9 / 79.2 (CC) | — | — | 4.61 / 1.00 |

- Warm single-hit CPU tradeoff (`JA` v4 vs `JA` v3): adopting Cassandra's shared `IncrementalTrieWriterPageAware` + `Walker` adds `+65-304 ns` (up to `+500 ns` on deep URL paths) while cutting UUID upper-trie size by `27%-30%`, and unifying `mmap` on `CheckedMmapRebufferer` adds `+81.7 ns` per 3-hop lookup in exchange for per-load `InlinePageCheck` CRC32C protection across every page.

#### Bloom Filter (`V10SegmentFilter` ON vs OFF, x86-64 Zen 5)

| Dataset | Segs | Filter KiB (%) | CC Hit On/Off (ns) | CC Miss On/Off (ns) | 4K Hit On/Off | 4K Miss On/Off | Coal 32K |
|---|---:|---:|---:|---:|---:|---:|---:|
| English-200K | 1 / 8 / 16 | 32.0 (4.9-5.2%) | 1,049/476 · **1,115**/2,832 · **2,340**/5,622 | **86**/353 · **662**/2,620 · **1,366**/5,326 | 3.0/2.0 · **10.0**/15.9 · **18.0**/31.3 | **1.0**/2.0 · **8.0**/15.9 · **16.1**/31.3 | 98.8-100% |
| URL-200K | 1 / 8 / 16 | 256.0 (7.1-9.4%) | 1,181/1,090 · **1,680**/7,818 · **2,488**/14,461 | **86**/1,047 · **627**/7,780 · **1,503**/14,295 | 3.9/2.9 · **10.9**/22.9 · **18.9**/39.0 | **1.0**/2.9 · **8.3**/22.4 · **16.1**/41.0 | 9.4-100% |
| UUID-200K | 1 / 8 / 16 | 256.0 (3.0-3.1%) | 1,884/1,002 · **1,400**/2,723 · **1,900**/4,053 | **107**/373 · **604**/2,632 · **1,180**/4,357 | 3.9/2.9 · **10.9**/21.7 · **18.3**/32.0 | **1.0**/2.9 · **8.2**/21.6 · **16.3**/32.0 | 14.8-100% |
| UUID-1M | 1 / 8 | 2,048.0 (4.8-4.9%) | 956/516 · **1,522**/4,252 | **106**/522 · **763**/4,548 | 4.0/3.0 · **10.9**/22.7 | **1.0**/3.0 · **8.0**/22.8 | 1.6-12.1% |

Multi-segment lookups issue one 1-RTT parallel `Prefetches` batch over all segment Bloom pages; single-segment lookups can speculatively pair Bloom + trie root in one concurrent fetch.

### 2. 1D Numerics & Large Postings (x86-64 Zen 5, 3-Round Isolated-JVM Medians)

| Dataset (ChunkCache) | GA KiB | v3 KiB | JA v4 KiB (Zstd-1) | Build ms (GA/v4) | Eq ns (GA / v4) | Narrow us (GA / v4) | 10% us (GA / v4) | 50% us (GA / v4) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Bigint8-TS-1M-Sorted | 3,289.0 | 5,214.9 | **3,327.3** (**1,783.9**) | 290.8 / **88.3** | 16,400 / **395** (41.5x) | 60.05 / **11.71** | 912.6 / **359.1** | 4,046.1 / **1,480.9** |
| Bigint8-TS-1M-Jitter | 3,314.5 | 5,349.3 | 5,243.7 (4,830.4) | 169.5 / **59.8** | 16,000 / **362** (44.2x) | 42.78 / **18.34** | 851.4 / **626.2** | 3,986.4 / **1,926.3** |
| Int4-Unique-200K | 608.5 | 783.8 | **503.9** (**314.4**) | 38.7 / **29.5** | 15,656 / **259** (60.4x) | 17.98 / **3.12** | 194.9 / **106.7** | 822.4 / **455.4** |
| Int4-Rand-1M | 6,657.3 | 7,917.9 | **6,849.8** (**6,556.0**) | 250.0 / **70.7** | 15,306 / **308** (49.8x) | 53.07 / **8.59** | 7,429.8 / **1,488.6** | 29,397.4 / **9,069.1** |
| Int4-200K | 637.5 | 960.1 | 980.5 (908.4) | 36.0 / **16.6** | 15,819 / **233** (67.8x) | 18.05 / **2.87** | 194.5 / 209.6 | 822.3 / **442.5** |
| Int4-Rep50-200K | 839.0 | 469.1 | **458.8** (**426.2**) | 47.4 / **12.3** | 14,789 / **414** (35.8x) | 19.00 / **3.31** | 251.4 / **183.5** | 961.1 / **577.5** |

On `mmap`, `JA` v4 equality runs **39.2x-84.8x faster** (`206-374 ns` vs `14,652-17,893 ns`), narrow ranges run **2.6x-7.5x faster**, and 50% ranges run **1.55x-2.71x faster**.

#### Large Posting Lists (`JA` v3 BP128+Bitset vs `JA` v4 PFOR-128 with Exceptions)

| Dataset | v3 KiB | v4 KiB (Delta) | Scan ms CC (v3 / v4) | Scan ms mmap (v3 / v4) | Adv us CC (v3 / v4) |
|---|---:|---:|---:|---:|---:|
| Skewed-Gaps-200K | 397.1 | **118.4 (-70.2%)** | 1.64 / 1.67 | 1.54 / 1.61 | 57.42 / 74.09 |
| BM25-Freqs-200K | 433.0 | **319.5 (-26.2%)** | 3.82 / **2.76 (1.38x)** | 3.69 / **2.68 (1.38x)** | 61.49 / 71.82 |
| Bool-50pct-1M | 137.9 | 237.7 (+72.4%) | 1.15 / 1.55 | 1.16 / 1.53 | 40.28 / 75.74 |

### 3. BM25 Block-Max WAND (1M & 250K Docs — x86-64 Zen 5 XFS NVMe & arm64)

Corpus: 1,000,000 docs, 20,009 distinct terms, 21,596,113 postings (`avgDocLen = 76.94`). Parity vs `GA`: **`EXACT(0)`** across all 15 queries on both architectures and both I/O modes.

#### Disk Size & Build Time (1M Docs)

| Variant | Terms | Postings | DocLens | Total (vs GA) | x86-64 Build (mmap / CC) | arm64 Build (mmap / CC) |
|---|---:|---:|---:|---:|---:|---:|
| GA (V9) | 0.16 MB | 53.02 MB | 3.81 MB | 56.99 MB (base) | 341.8 / 342.7 ms | 470.4 / 481.2 ms |
| JA v4 | 1.71 MB | 23.13 MB | 3.81 MB | 28.65 MB (-49.7%) | 358.1 / 359.5 ms | 382.9 / 367.0 ms |
| **JA + BMW** | 1.71 MB | 24.04 MB | 3.81 MB | **29.56 MB (-48.1%)** | 404.4 / 396.9 ms | 431.3 / 421.7 ms |

Impact overhead vs `JA` v4: `+961,936 B` (`+3.97%` postings, `+3.20%` total).

#### Query Latency — 1M Docs, x86-64 Zen 5 (`ChunkCache` / `mmap`)

| Query | GA ms (CC / mm) | JA v4 ms (CC / mm) | JA + BMW ms (CC / mm) | vs GA (CC / mm) | vs JA v4 (CC / mm) | Blk Skip | DL Skip | Passes | Parity |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1-term freq (df~35%) L10 | 18.530 / 17.618 | 16.089 / 15.808 | **0.375 / 0.335** | **49.42x / 52.55x** | **42.91x / 47.15x** | 91.8% | 99.9% | 1 | EXACT(0) |
| 1-term freq (df~35%) L50 | 18.640 / 17.748 | 16.428 / 16.102 | **0.551 / 0.443** | **33.81x / 40.08x** | **29.80x / 36.36x** | 86.9% | 99.7% | 1 | EXACT(0) |
| 2-term topic (df~30+22%) L10 | 15.129 / 13.653 | 10.283 / 9.704 | **1.710 / 1.493** | **8.85x / 9.14x** | **6.01x / 6.50x** | 67.4% | 97.8% | 1 | EXACT(0) |
| 2-term topic (df~30+22%) L50 | 15.264 / 13.556 | 10.290 / 9.658 | **2.203 / 2.001** | **6.93x / 6.77x** | **4.67x / 4.83x** | 49.7% | 95.1% | 1 | EXACT(0) |
| 3-term topic (30+22+15%) L10 | 12.256 / 9.721 | 6.224 / 5.579 | **3.613 / 3.123** | 3.39x / 3.11x | 1.72x / 1.79x | 17.6% | 93.6% | 1 | EXACT(0) |
| 2-term indep freq+freq L10 | 34.136 / 16.478 | 12.656 / 12.160 | **4.750 / 4.504** | 7.19x / 3.66x | 2.66x / 2.70x | 6.3% | 99.7% | 1 | EXACT(0) |
| 2-term indep freq+freq L50 | 17.909 / 16.369 | 12.499 / 12.067 | **5.305 / 5.073** | 3.38x / 3.23x | 2.36x / 2.38x | 0.6% | 99.0% | 1 | EXACT(0) |
| 2-term indep freq+med L10 | 6.387 / 5.268 | 3.612 / 3.325 | **1.884 / 1.769** | 3.39x / 2.98x | 1.92x / 1.88x | 4.3% | 99.0% | 1 | EXACT(0) |
| 2-term indep freq+med L50 | 6.383 / 5.263 | 3.585 / 3.293 | **2.054 / 1.916** | 3.11x / 2.75x | 1.75x / 1.72x | 0.1% | 96.5% | 1 | EXACT(0) |
| 3-term indep L10 | 13.203 / 11.246 | 6.992 / 6.607 | **5.048 / 4.813** | 2.62x / 2.34x | 1.39x / 1.37x | 0.0% | 98.7% | 1 | EXACT(0) |
| 5-term indep L10 | 8.101 / 6.549 | **3.155 / 2.942** | 3.943 / 3.672 | 2.05x / 1.78x | 0.80x / 0.80x | 31.0% | 60.0% | 1 | EXACT(0) |
| 5-term indep L50 | 8.083 / 6.562 | **3.150 / 2.938** | 3.900 / 3.576 | 2.07x / 1.83x | 0.81x / 0.82x | 31.0% | 7.2% | 1 | EXACT(0) |
| 1-term L10 top-50 shadowed (60) | 18.915 / 18.318 | 18.988 / 16.123 | **0.879 / 0.734** | **21.52x / 24.96x** | **21.61x / 21.97x** | 88.3% | 99.6% | 2 | EXACT(0) |
| 2-term topic L10 shadowed (60) | 14.832 / 13.545 | 10.063 / 9.680 | **3.952 / 3.797** | **3.75x / 3.57x** | **2.55x / 2.55x** | 56.5% | 95.8% | 2 | EXACT(0) |
| 2-term indep L10 shadowed (60) | 17.789 / 16.390 | 12.402 / 12.061 | **10.073 / 9.553** | 1.77x / 1.72x | 1.23x / 1.26x | 3.3% | 99.2% | 2 | EXACT(0) |

- **250K-doc corpus on x86-64 Zen 5** (`14.54 MB GA -> 7.42 MB JA v4 / 7.63 MB JA + BMW`, `-47.5%`): 1-term L10 `0.242 ms CC / 0.122 ms mmap` (**18.74x / 36.97x** vs `GA`), 1-term L50 `0.192 / 0.172 ms` (**23.30x / 25.43x**), 2-term topic L10 `0.709 / 0.679 ms` (**5.24x / 5.10x**), 1-term top-50 shadowed `0.294 / 0.253 ms` (**15.39x / 17.96x**, 2 passes, `EXACT(0)`).
- **arm64 OpenJDK 25 cross-check (1M docs):** 1-term L10 `0.392 ms CC / 0.359 ms mmap` (**39.34x / 43.12x** vs `GA`), 2-term topic L10 `1.551 / 1.619 ms` (**9.00x / 7.19x**), 1-term top-50 shadowed `0.949 / 0.755 ms` (**18.35x / 22.51x**), 5-term indep L10 `3.774 / 3.467 ms` (`2.24x / 1.80x` vs `GA`, `0.73x / 0.70x` vs `JA` v4), `EXACT(0)` across all 60 runs.
