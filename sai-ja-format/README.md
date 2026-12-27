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

## Measured Benchmarks (arm64, OpenJDK 25)

### 1. BM25 Block-Max WAND (1,000,000 Docs, Pareto Multi-Level Impacts)

Isolated arm64 Linux host (Amazon Corretto JDK 25.0.5.1, pinned cores, pure Java, zero JNI). Corpus: 1,000,000 docs, 20,009 distinct terms, 21,596,113 postings (`avgDocLen = 76.94`). Parity vs `GA`: **`EXACT(0)`** across all 60 runs (250K & 1M, `mmap` & `ChunkCache`, including shadowed 2-pass refills).

#### Disk Size & Build Time (1M Docs)

| Variant | Terms | Postings | DocLens | Total | vs GA | Build (mmap / ChunkCache) |
|---|---:|---:|---:|---:|---:|---:|
| GA (V9) | 0.16 MB | 53.02 MB | 3.81 MB | 56.99 MB | base | 470.4 ms / 481.2 ms |
| JA v4 | 1.71 MB | 23.13 MB | 3.81 MB | 28.65 MB | -49.7% | 382.9 ms / 367.0 ms |
| **JA + BMW** | 1.71 MB | 24.04 MB | 3.81 MB | **29.56 MB** | **-48.1%** | 431.3 ms / 421.7 ms |

Impact overhead vs `JA` v4: `+961,936 B` (`+3.97%` postings, `+3.20%` total).

#### Query Latency — 1M Docs (`ChunkCache`)

| Query | GA (ms) | JA v4 (ms) | JA + BMW (ms) | vs GA | vs JA v4 | Blk Skip | DocLen Skip | Passes | Parity |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1-term freq (df~35%) L10 | 15.421 | 15.881 | **0.392** | **39.34x** | **40.51x** | 91.8% | 99.9% | 1 | EXACT(0) |
| 1-term freq (df~35%) L50 | 15.412 | 14.518 | **0.635** | **24.26x** | **22.85x** | 86.9% | 99.7% | 1 | EXACT(0) |
| 2-term topic (df~30+22%) L10 | 13.961 | 8.640 | **1.551** | **9.00x** | **5.57x** | 67.4% | 97.8% | 1 | EXACT(0) |
| 2-term topic (df~30+22%) L50 | 13.520 | 8.083 | **2.000** | **6.76x** | **4.04x** | 49.7% | 95.1% | 1 | EXACT(0) |
| 3-term topic (30+22+15%) L10 | 11.851 | 5.215 | **3.246** | 3.65x | 1.61x | 17.6% | 93.6% | 1 | EXACT(0) |
| 2-term indep freq+freq L10 | 16.237 | 10.000 | **4.571** | 3.55x | 2.19x | 6.3% | 99.7% | 1 | EXACT(0) |
| 2-term indep freq+freq L50 | 16.118 | 9.866 | **4.950** | 3.26x | 1.99x | 0.6% | 99.0% | 1 | EXACT(0) |
| 2-term indep freq+med L10 | 5.892 | 2.810 | **1.774** | 3.32x | 1.58x | 4.3% | 99.0% | 1 | EXACT(0) |
| 2-term indep freq+med L50 | 5.828 | 2.783 | **1.862** | 3.13x | 1.50x | 0.1% | 96.5% | 1 | EXACT(0) |
| 3-term indep L10 | 13.239 | 5.829 | **4.941** | 2.68x | 1.18x | 0.0% | 98.7% | 1 | EXACT(0) |
| 5-term indep L10 | 8.469 | **2.768** | 3.774 | 2.24x | 0.73x | 31.0% | 60.0% | 1 | EXACT(0) |
| 5-term indep L50 | 8.376 | **2.776** | 3.686 | 2.27x | 0.75x | 31.0% | 7.2% | 1 | EXACT(0) |
| 1-term L10 top-50 shadowed (60) | 17.425 | 16.572 | **0.949** | **18.35x** | **17.45x** | 88.3% | 99.6% | 2 | EXACT(0) |
| 2-term topic L10 shadowed (60) | 13.609 | 7.980 | **3.401** | **4.00x** | **2.35x** | 56.5% | 95.8% | 2 | EXACT(0) |
| 2-term indep L10 shadowed (60) | 16.580 | 10.348 | **9.484** | 1.75x | 1.09x | 3.3% | 99.2% | 2 | EXACT(0) |

#### Query Latency — 1M Docs (`mmap`)

| Query | GA (ms) | JA v4 (ms) | JA + BMW (ms) | vs GA | vs JA v4 | Blk Skip | DocLen Skip | Passes | Parity |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1-term freq (df~35%) L10 | 15.482 | 14.545 | **0.359** | **43.12x** | **40.51x** | 91.8% | 99.9% | 1 | EXACT(0) |
| 1-term freq (df~35%) L50 | 14.788 | 14.262 | **0.495** | **29.88x** | **28.82x** | 86.9% | 99.7% | 1 | EXACT(0) |
| 2-term topic (df~30+22%) L10 | 11.645 | 7.796 | **1.619** | **7.19x** | **4.81x** | 67.4% | 97.8% | 1 | EXACT(0) |
| 2-term topic (df~30+22%) L50 | 11.397 | 8.369 | **1.789** | **6.37x** | **4.68x** | 49.7% | 95.1% | 1 | EXACT(0) |
| 3-term topic (30+22+15%) L10 | 8.844 | 4.792 | **3.018** | 2.93x | 1.59x | 17.6% | 93.6% | 1 | EXACT(0) |
| 2-term indep freq+freq L10 | 14.109 | 10.320 | **4.175** | 3.38x | 2.47x | 6.3% | 99.7% | 1 | EXACT(0) |
| 2-term indep freq+freq L50 | 13.513 | 9.530 | **4.641** | 2.91x | 2.05x | 0.6% | 99.0% | 1 | EXACT(0) |
| 2-term indep freq+med L10 | 4.441 | 2.544 | **1.674** | 2.65x | 1.52x | 4.3% | 99.0% | 1 | EXACT(0) |
| 2-term indep freq+med L50 | 4.768 | 2.720 | **1.719** | 2.77x | 1.58x | 0.1% | 96.5% | 1 | EXACT(0) |
| 3-term indep L10 | 10.168 | 5.416 | **4.651** | 2.19x | 1.16x | 0.0% | 98.7% | 1 | EXACT(0) |
| 5-term indep L10 | 6.256 | **2.432** | 3.467 | 1.80x | 0.70x | 31.0% | 60.0% | 1 | EXACT(0) |
| 5-term indep L50 | 6.151 | **2.415** | 3.333 | 1.85x | 0.72x | 31.0% | 7.2% | 1 | EXACT(0) |
| 1-term L10 top-50 shadowed (60) | 17.001 | 17.297 | **0.755** | **22.51x** | **22.91x** | 88.3% | 99.6% | 2 | EXACT(0) |
| 2-term topic L10 shadowed (60) | 11.407 | 7.779 | **2.944** | **3.87x** | **2.64x** | 56.5% | 95.8% | 2 | EXACT(0) |
| 2-term indep L10 shadowed (60) | 13.364 | 9.727 | **8.862** | 1.51x | 1.10x | 3.3% | 99.2% | 2 | EXACT(0) |

On the **250K-document corpus** (20,009 distinct terms, 5,397,236 postings, `avgDocLen = 76.75`), `JA + BMW` is `7.63 MB` vs `14.54 MB` for `GA` (`-47.5%`, `+2.91%` vs `JA` v4 `7.42 MB`), with 1-term L10 at `0.278 / 0.252 ms` (`16.6x / 17.4x` vs `GA`), 2-term topic L10 at `0.556 / 0.775 ms` (`5.9x / 4.6x`), and 1-term top-50 shadowed at `0.324 / 0.326 ms` (`13.9x / 15.0x`, 2 passes, `EXACT(0)`).

<!-- V4_BENCH_PLACEHOLDER -->
### 2. String & 1D Numeric Benchmarks (`GA` vs `JA` v4, arm64 OpenJDK 25)

*Run in progress — exact `GA` vs `JA` v4 string (`UUID-200K`, `URL-200K`, `English-200K`, `UUID-1M`), Prefix/`LIKE` DFA, realistic 1D numeric (`Int4-Zipf`, `Int4-Rep50`, `Int4-Unique`, `Int4-Rand-200K/1M`, `Bigint8-TS-1M`, `Decimal24-100K`), and large PFOR-128 posting tables will be added here once the current isolated run finishes.*
<!-- /V4_BENCH_PLACEHOLDER -->

<!-- X86_BENCH_PLACEHOLDER -->
### 3. Quiet-Host x86-64 XFS NVMe Benchmarks

*Upcoming: quiet-host x86-64 XFS NVMe results across warm/cold lookups, 1D numeric ranges, and 1M-doc BM25 Block-Max WAND will be added here once collected.*
<!-- /X86_BENCH_PLACEHOLDER -->
