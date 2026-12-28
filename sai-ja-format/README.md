# SAI `GA` and `JA` On-Disk Formats

Interactive guide with animated operations, clickable file layouts, and charts:
<https://jeremiahdjordan.github.io/ai-review-guides/sai-ja-format/>

Updated 27 December 2026.

## Overview

Cassandra's Storage-Attached Indexes (SAI) use the `GA` format (`V9OnDiskFormat`) by default. The new `JA` format (`V10OnDiskFormat`) stores strings and numbers in the same layout, checks index pages as it reads them, and can skip documents that cannot rank among the best search results.

`JA` keeps `GA`'s primary key maps, index statistics, and vector indexes. It changes how Cassandra stores and searches strings and numbers. Writing `JA` files is opt-in (`Version.LATEST` remains `GA`, enabled via `-Dcassandra.sai.latest.version=ja`). The [`poc/sai-ja-format`](https://github.com/JeremiahDJordan/cassandra/tree/poc/sai-ja-format) branch on `JeremiahDJordan/cassandra` (commit [`b26bd2b2997`](https://github.com/JeremiahDJordan/cassandra/commit/b26bd2b2997), 7 commits on `803b9cb9d02`) implements this unified `JA` format and Block-Max WAND, along with filtered BM25, DFA-guided `LIKE`, literal string ranges, and opt-in exact `COUNT(*)` pushdown.

```mermaid
flowchart LR
  subgraph GA["SAI GA (Default)"]
    GPK["Per-SSTable Primary Key Map<br/>RowToToken, RowToPartition,<br/>PKBlocks / CKBlocks"]
    GLIT["Strings & Composites<br/>Full prefix tree + FoR row lists<br/>+ DocLengths on all literals"]
    GNUM["1D Numbers<br/>Separate BKD tree +<br/>KDTreePostingLists"]
    GVEC["Vector Indexes (V3 / V8)<br/>PQ + JVector v6 + V5 postings"]
  end

  subgraph JA["SAI JA (Opt-in)"]
    JPK["Per-SSTable Primary Key Map"]
    JUNI["Strings and numbers share a layout<br/>TERMS_DATA: Keys and short row lists<br/>POSTING_LISTS: Long row lists<br/>Page checksums on every 4 KiB page<br/>DocLengths only for ranked text"]
    JVEC["Vector Indexes (V3 / V8)"]
  end

  GPK -- "Unchanged" --> JPK
  GLIT -- "Shared layout" --> JUNI
  GNUM -- "Shared layout" --> JUNI
  GVEC -- "Unchanged" --> JVEC
```

## `GA` and `JA` Compared

| Area | SAI `GA` (`V9OnDiskFormat`) | SAI `JA` (`V10OnDiskFormat`) |
|---|---|---|
| Primary key map | Shared per-SSTable key stores (`RowToToken`, `RowToPartition`, `PartitionToSize`, `PKBlocks`, `CKBlocks`) | Unchanged |
| String index files | `Meta`, `TermsData`, `PostingLists`, and `DocLengths` on all literals | `Meta`, `TermsData`, `PostingLists`; `DocLengths` written only for ranked text (analyzed, non-collection), saving 4 B/row and 1 open file on raw strings and collections |
| Numeric index files | Separate BKD tree (`KDTree`, `KDTreePostingLists`) | Shares `TermsData` and `PostingLists` with strings; `KDTree` files removed |
| Vector index files | `Meta`, `PQ`, `TermsData` (JVector v6), `PostingLists` (V5) | Unchanged (`compression` option disallowed) |
| Finding keys & absent keys | Full prefix tree for strings; 1,024-value BKD leaves for numbers; no filter | Small prefix tree points to the right block; string Bloom filter rules out absent keys before reading a block |
| Short & long row lists | Every key writes a posting block and trailing summary to `POSTING_LISTS` | Short row lists stay beside the key; longer lists stream into `POSTING_LISTS` in groups of 128 |
| Ranked search & ranges | Ranked search scores every match; numeric range shortcuts require a 2nd pass over `KDTree` | Ranked search skips blocks whose maximum possible score is too low; numeric range shortcuts build in one pass |
| Key compression | Not supported | Optional LZ4 or Zstd on keys only (4-32 KiB blocks; original kept if saving <12.5%); row lists stay raw |
| Page integrity | Whole-file CRC32 checked on scrub | 4-byte checksum at the end of every full 4 KiB page, checked on load (`ChunkCache`) or first touch (`mmap`) |
| Default write format | Default (`Version.LATEST = GA`) | Opt-in via `-Dcassandra.sai.latest.version=ja` |

## How `JA` Checks Each Page

Each full 4 KiB page in `TERMS_DATA` and `POSTING_LISTS` contains `4,092` bytes of data (`[0..4091]`) and a 4-byte big-endian CRC32C checksum at `[4092..4095]` (0.098% disk overhead). The checksum covers the 8-byte page number and the payload, so it detects changed bytes and pages read from the wrong location. The reader receives the checksum in the same read as the data.

```text
+---------------------------------------------------------------+-------------------+
| Usable Payload [0..4091] (4,092 B; 4 KiB / 64 B / 8 B aligned) | CRC32C [4092..4095]|
+---------------------------------------------------------------+-------------------+
```

- `V10OnDiskFormat#pageCheckFor` wires `InlinePageCheck` into `FileHandle.Builder#comparePages(PageCheck)`.
- **`ChunkCache` (`CheckedChunkReader`):** verifies every 4 KiB page on load before adding it to `ChunkCache` (and on uncached reads). On a checksum mismatch, short read, or transient `NoSuchFileException`, it performs one direct storage retry before throwing `CorruptSSTableException` (wrapping `CorruptIndexException`).
- **`mmap` (`CheckedMmapRebufferer`):** lazily allocates an off-heap 1-bit-per-page bitmap (`32 KiB` per `1 GiB`) and checks each page once on first touch, returning contiguous slices across adjacent verified pages with zero checksum CPU on later reads.
- **Segment alignment and partial final pages:** every segment starts on a 4 KiB boundary (appended segments pad the previous segment's 16-byte footer page to 4,092 bytes and stamp its checksum). Final partial pages remain unpadded whenever payload + 4 B checksum + 16 B footer fit within `4,092` bytes.

## Where `JA` Stores Indexed Values (`TERMS_DATA`)

```text
+-----+--------------------+-----+---------+-----+---------------+-----+-------------+-----+-----+
| Hdr | Key Blocks         | CRC | Range   | CRC | Key Prefixes  | CRC | String Fltr | CRC | Ftr |
| 7 B | 4,092 B uncomp /   | 4 B | Shrtct  | 4 B | V10UpperTrie  | 4 B | 63x64B=4032 | 4 B | 16B |
| "ja"| 4-32K comp blocks  | end | (num)   | end | + DFA walker  | end | per 4K page | end | CRC |
+-----+--------------------+-----+---------+-----+---------------+-----+-------------+-----+-----+
      ^                          ^               ^                     ^
      root (blocksStart)         aux_dir_start   trie_root             filter_start
      (All region pointers live in META SegmentMetadata.ComponentMetadata)
```

- **Finding a key block (`V10UpperTrie`):** stores the shortest separating prefixes on Cassandra's page-aware `IncrementalTrieWriter`. For a pattern such as `abc%`, Cassandra skips branches that cannot start with `abc` using a compiled deterministic finite automaton (DFA) via `AutomatonWalker` before reading key blocks.
- **Ruling out absent keys (`V10SegmentFilter`):** packs `63 x 64`-byte split-block Bloom blocks (`4,032 B`) per 4 KiB page (~10 bits/key, ~0.8% false-positive rate, 32 MiB cap) for string segments with `>= 4` blocks and `256..42M` keys. Every filter probe fits on one page.

## How a Block Stores Keys and Row IDs (`V10BlockCodec`)

Section A holds sorted keys. Section B identifies the rows that contain them. Cassandra can compress the keys separately, so a range query can read the row IDs of a fully covered block without decompressing its keys.

```text
Uncompressed compact (10 B header, 0 B block trailer; 16 B if FLAG_WIDE_BLOCK):
  [u16 entryCount][u16 flags][u16 secALen][u16 secBLen][u16 prevBlockDelta][Section A][Section B]

Key-only compressed compact (12 B header, 0 B inner block CRC; 20 B if FLAG_WIDE_BLOCK):
  [u16 entryCount][u16 flags][u16 secARawLen][u16 secAStoredLen][u16 secBLen][u16 prevBlockDelta]
  [Compressed Section A (LZ4/Zstd)] [Raw Section B]
  |<------ compressed only ------->| |<-- always raw so readSectionBOnly() skips decompression -->|
```

- **String Section A (`V10StringLeafBlock`):** `[vint blockPrefixLen][blockPrefix][u16 numRestarts][u16/u32 restarts (interval 8)][opt h2Tags][front-coded entries]`; uncompressed blocks target `4,092` B and `<= 128` keys.
- **Numeric Section A (`V10NumericLeafBlock`):** `[u16 chunkCount][u32 chunkOffsets[]]` plus up to 128-element sorted chunks (`INT4`/`INT8` base + O(1) bit-packed deltas; `FIXED_BYTES` common prefix + stride), flushing mid-chunk if repeated values would overflow a 4,092-byte page.
- **Section B (`V10SectionB`):**
  - When each key matches one row, `JA` can store the smallest row ID once and save only the differences. For example, rows `1000`, `1002`, and `1005` become a base of `1000` and differences of `0`, `2`, and `5`. All-singleton blocks choose between fixed-width `1..4 B` row IDs and delta bit-packing (`FLAG_ROW_ID_DELTA_BITPACKED`, bit 9: `[i32 baseRow][u8 bw (0..31)][packed deltas]`), keeping O(1) lookup.
  - When a block mixes row IDs and pointers, `JA` writes 2-bit tags (`(N + 3) >>> 2` B), then sizes singleton row IDs and inline offsets either uniformly or separately (`FLAG_SPLIT_SLOTS`, bit 10), followed by 20-byte external descriptors `(u64 blocksStart, u64 footerOffset, u32 totalCount)` and the inline pool (up to **255 rows and 256 encoded bytes**, with `ALL_ONE` / `RAW_BYTE` / `VINT` / `SPARSE` frequency modes).

## Long Row Lists and Ranked Search (`POSTING_LISTS`)

Lists that exceed 255 rows or 256 encoded bytes go into `POSTING_LISTS`. `JA` groups row IDs in blocks of 128 and stores the gaps between them, storing unusually large gaps separately so they do not widen every entry (**PFOR-128**).

Suppose a ranked query asks for the ten best matches and the tenth result scores `4.0`. If every document in the next block can score at most `3.5`, Cassandra can skip that block. `JA` stores small summaries of term frequency and document length to compute these limits (Block-Max WAND).

```text
+-----+------------------------------------------+-----+-------------------------------+-----+-----+
| Hdr | Continuous PFOR-128 Row Blocks           | CRC | Skip Directory & Score Limits | CRC | Ftr |
| 7 B | 1 B header (bw|minD1|exc|wide)           | 4 B | u8 dirFlags, groupMaxRowIds[],| 4 B | 16B |
|     | 4-lane bw*16 B + <=31 patched exceptions | end | L0 delta-VInt + <=3 Pareto    | end | CRC |
|     | Separate PFOR freqs; 0xFF tail (<128r)   |     | (freq, 1 B SmallFloat norm)   |     |     |
|     | Unpadded across 4 KiB pages              |     | + L1..L4 groups (8^L, BM25)   |     |     |
+-----+------------------------------------------+-----+-------------------------------+-----+-----+
```

- **Two entry points:** sequential scans start at `blocksStart` with no footer read; `advance()` and ranked searches enter at `footerOffset` and defer Block 0 until needed.
- **Separate frequencies:** modes `0` (all-1 in 1 B), `1` (constant), `2/4` (PFOR-128), `3` (VInt tail); non-ranking queries jump past frequencies in O(1).
- **Score limits (`V10Bm25Impacts`, ranked text only):** rounds `docLen` down via `SmallFloat.intToByte4(docLen)` (`decodeNorm(norm) <= docLen`) and stores up to `3` non-dominated `(freq, norm)` pairs per 128-row block and factor-8 group (`8^L` blocks, up to 4 levels; 2 bytes for a single pair with `freq <= 127`; 0 bytes on non-BM25 indexes).
- **Refill on deleted or filtered rows (`V10Bm25Scorer` / `V10Bm25Iterator`):** if shadowing or post-filtering drains past `LIMIT K`, cursors reset strictly below `(ceilingScore, ceilingRowId)`, growing the target batch `4x` per pass (up to 3 passes before a full scan) in strict `(score DESC, rowId ASC)` order so primary keys and scores match `GA`.
- **Numeric range shortcuts (`V10RowIdSet`):** single-pass build (`16 MiB` segment cap, base 32 blocks, fanout 8 to 256 blocks, skipping unreachable group 0 and trailing groups); read-side `RangeCollector` caps inline bitset spillover at `4 MiB` (`65,536`-row trigger).

## Compression and Rollback

- **Compressing keys (`IndexCompressionOptions`):** configured via `WITH OPTIONS = {'compression': '{"class": "ZstdCompressor", "compression_level": 1}'}` on non-vector indexes. Compresses Section A blocks up to 32 KiB (4 KiB default), stores the original block when compression saves less than 12.5% (`min_compress_ratio = 1.142857`), honors `flush_compression`, and rejects encrypting compressors.
- **Peer check:** `MessagingService.supportsSaiBlockCompression()` requires all peers on DataStax 5.0 messaging version **DS 23** (`version >= VERSION_DS_23 && version < VERSION_DS_30`, excluding **DS 30 / 6.0** and **DSE 6.8**) and `storage_compatibility_mode` in `UPGRADING` or `NONE`.
- **Forward rollout:** upgrade every node in the cluster to a build that can read `JA` before enabling `-Dcassandra.sai.latest.version=ja`.
- **Exact four-step rollback order** before downgrading to a release that cannot read `JA`:
  1. Unset `cassandra.sai.latest.version` (do **not** set it to `ga` if rolling back to HCD 1.2 in `HCD_1`, because HCD 1.2 uses `ec`).
  2. Restart the node so the static property takes effect.
  3. Drop and recreate any indexes using the `compression` option without that option.
  4. Run `nodetool upgradesstables -a` to rewrite SSTable SAI components.

## Benchmarks

**Test setup:** pure Java (no JNI) on OpenJDK 25.0.5 over both `ChunkCache` and `mmap`. Strings, string-filter, and numeric tables are **3-round medians across isolated JVMs** on a quiet 32-core x86-64 (Zen 5) host with XFS NVMe. Ranked text tables are isolated-JVM steady-state benchmark medians on both 32-core x86-64 (XFS NVMe) and arm64 Linux (`-Xms2g -Xmx6g -XX:+UseG1GC`).

### 1. Strings (x86-64)

`JA` used 55.3%-65.7% less space for URLs and UUIDs without compression. Prefix and `LIKE` pattern searches were faster across all datasets. Cached exact matches varied by dataset. With `ChunkCache`, a URL lookup took `1,046.5 ns` in `JA` vs `795.8 ns` in `GA`, while a UUID lookup on the million-key dataset took `494.6 ns` in `JA` vs `640.1 ns` in `GA`.

| Dataset | Format | Total KiB (vs GA) | Build ms (CC / mmap) | Hit ns (CC / mmap) | Absent in-range ns (CC / mmap) | Prefix us (CC / mmap) | LIKE us (CC / mmap) | Cold 4 KiB Hit / Miss (CC) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| English-200K | GA | 1,290.3 (base) | 105.7 / 112.1 | 382.9 / 262.3 | 239.6 / 167.6 | 1,736.1 / 1,237.5 | 1,665.6 / 1,545.9 | 3.00 / 2.00 |
| English-200K | **JA** | **811.5 (-37.1%)** | 63.0 / 63.7 | 468.3 / 414.2 | **88.0 / 78.3** | **295.2 / 294.1** | **555.6 / 540.6** | 3.00 / **1.00** |
| English-200K | JA with LZ4 | 735.5 (-43.0%) | 65.0 / 64.0 | 828.7 / 703.4 | 82.9 / 76.9 | 305.4 / 300.2 | **472.3 / 441.9** | 3.88 / 1.00 |
| English-200K | JA with Zstd-1 | **719.5 (-44.2%)** | 73.9 / 79.2 | 2,520.2 / 2,393.1 | 87.0 / 79.9 | 307.7 / 303.2 | 684.4 / 769.4 | 3.83 / 1.00 |
| URL-200K | GA | 7,963.8 (base) | 211.5 / 216.6 | 795.8 / 773.0 | 585.5 / 479.0 | 551.9 / 528.1 | 74,372.3 / 72,130.9 | 3.53 / 2.48 |
| URL-200K | **JA** | **2,728.1 (-65.7%)** | **63.0 / 62.6** | 1,046.5 / 929.4 | **89.7 / 82.7** | **37.5 / 35.2** | **2,294.4 / 2,234.7** | 3.94 / **1.05** |
| URL-200K | JA with LZ4 | 1,320.1 (-83.4%) | 64.4 / 61.7 | 1,616.8 / 1,351.4 | 93.5 / 85.8 | **34.6** / 39.1 | 3,224.7 / 3,249.1 | 4.28 / 1.05 |
| URL-200K | JA with Zstd-1 | **1,088.1 (-86.3%)** | 69.6 / 65.8 | 3,663.4 / 3,602.4 | 109.9 / 103.0 | 36.9 / 37.5 | 15,253.3 / 9,473.5 | 4.16 / 1.03 |
| UUID-200K | GA | 20,362.7 (base) | 312.2 / 316.0 | 610.2 / 467.3 | 270.8 / 194.8 | 419.9 / 401.2 | 97,634.3 / 93,095.9 | 3.86 / 2.88 |
| UUID-200K | **JA** | **8,172.1 (-59.9%)** | **41.0 / 35.0** | **426.6 / 360.8** | **72.9 / 60.1** | **10.8 / 14.8** | **10,833.9 / 10,568.6** | 3.95 / **1.00** |
| UUID-200K | JA with LZ4 | 7,652.1 (-62.4%) | 38.3 / 41.7 | 601.7 / 432.1 | 79.8 / 59.6 | 36.1 / 44.4 | 10,846.3 / 10,381.0 | 4.89 / 1.00 |
| UUID-200K | JA with Zstd-1 | **4,780.1 (-76.5%)** | 47.0 / 47.9 | 3,799.3 / 3,749.2 | 103.6 / 92.1 | 18.9 / 19.1 | 16,273.6 / 33,274.3 | 4.64 / 1.00 |
| UUID-1M | GA | 92,474.9 (base) | 1,371.6 / 1,322.7 | 640.1 / 500.5 | 323.9 / 230.9 | — | — | 4.00 / 3.00 |
| UUID-1M | **JA** | **41,380.5 (-55.3%)** | **155.7 / 124.7** | **494.6 / 365.9** | **88.4 / 99.3** | — | — | 4.00 / **1.00** |
| UUID-1M | JA with LZ4 | 38,688.5 (-58.2%) | 133.4 / 130.9 | 871.8 / 538.5 | 76.9 / 57.6 | — | — | 4.94 / 1.00 |
| UUID-1M | JA with Zstd-1 | **24,540.5 (-73.5%)** | 171.4 / 171.5 | 3,965.2 / 3,860.2 | 79.2 / 63.9 | — | — | 4.61 / 1.00 |

#### When the String Filter Helps (x86-64)

| Dataset | Segments | Filter KiB (%) | ChunkCache Hit On/Off (ns) | ChunkCache Miss On/Off (ns) | 4 KiB Hit On/Off | 4 KiB Miss On/Off | Combined in 32 KiB |
|---|---:|---:|---:|---:|---:|---:|---:|
| English-200K | 1 / 8 / 16 | 32.0 (4.9-5.2%) | 1,049/476 · **1,115**/2,832 · **2,340**/5,622 | **86**/353 · **662**/2,620 · **1,366**/5,326 | 3.0/2.0 · **10.0**/15.9 · **18.0**/31.3 | **1.0**/2.0 · **8.0**/15.9 · **16.1**/31.3 | 98.8-100% |
| URL-200K | 1 / 8 / 16 | 256.0 (7.1-9.4%) | 1,181/1,090 · **1,680**/7,818 · **2,488**/14,461 | **86**/1,047 · **627**/7,780 · **1,503**/14,295 | 3.9/2.9 · **10.9**/22.9 · **18.9**/39.0 | **1.0**/2.9 · **8.3**/22.4 · **16.1**/41.0 | 9.4-100% |
| UUID-200K | 1 / 8 / 16 | 256.0 (3.0-3.1%) | 1,884/1,002 · **1,400**/2,723 · **1,900**/4,053 | **107**/373 · **604**/2,632 · **1,180**/4,357 | 3.9/2.9 · **10.9**/21.7 · **18.3**/32.0 | **1.0**/2.9 · **8.2**/21.6 · **16.3**/32.0 | 14.8-100% |
| UUID-1M | 1 / 8 | 2,048.0 (4.8-4.9%) | 956/516 · **1,522**/4,252 | **106**/522 · **763**/4,548 | 4.0/3.0 · **10.9**/22.7 | **1.0**/3.0 · **8.0**/22.8 | 1.6-12.1% |

Cassandra can request the filter pages for all segments at once. For a single segment, it can also fetch the first key-tree page at the same time.

### 2. Numbers (x86-64)

`JA` was 35.8-84.8x faster for numeric equality in these tests. Disk use depended on how closely matching row IDs were grouped. `Int4-Unique-200K` was 17.2% smaller without compression and `Int4-Rep50-200K` was 45.3% smaller, `Bigint8-TS-1M-Sorted` was 1.2% larger uncompressed (45.8% smaller with Zstd-1), `Int4-Rand-1M` was 2.9% larger uncompressed (1.5% smaller with Zstd-1), and `Bigint8-TS-1M-Jitter` was 58.2% larger uncompressed.

| Dataset (ChunkCache) | GA KiB | JA KiB (vs GA) | JA with Zstd-1 KiB (vs GA) | Build ms (GA / JA) | Equality ns (GA / JA) | Narrow range us (GA / JA) | 10% range us (GA / JA) | 50% range us (GA / JA) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Bigint8-TS-1M-Sorted | 3,289.0 | 3,327.3 (+1.2%) | **1,783.9 (-45.8%)** | 290.8 / **88.3** | 16,400 / **395** (41.5x) | 60.05 / **11.71** | 912.6 / **359.1** | 4,046.1 / **1,480.9** |
| Bigint8-TS-1M-Jitter | 3,314.5 | 5,243.7 (+58.2%) | 4,830.4 (+45.7%) | 169.5 / **59.8** | 16,000 / **362** (44.2x) | 42.78 / **18.34** | 851.4 / **626.2** | 3,986.4 / **1,926.3** |
| Int4-Unique-200K | 608.5 | **503.9 (-17.2%)** | **314.4 (-48.3%)** | 38.7 / **29.5** | 15,656 / **259** (60.4x) | 17.98 / **3.12** | 194.9 / **106.7** | 822.4 / **455.4** |
| Int4-Rand-1M | 6,657.3 | 6,849.8 (+2.9%) | **6,556.0 (-1.5%)** | 250.0 / **70.7** | 15,306 / **308** (49.8x) | 53.07 / **8.59** | 7,429.8 / **1,488.6** | 29,397.4 / **9,069.1** |
| Int4-200K | 637.5 | 980.5 (+53.8%) | 908.4 (+42.5%) | 36.0 / **16.6** | 15,819 / **233** (67.8x) | 18.05 / **2.87** | 194.5 / 209.6 | 822.3 / **442.5** |
| Int4-Rep50-200K | 839.0 | **458.8 (-45.3%)** | **426.2 (-49.2%)** | 47.4 / **12.3** | 14,789 / **414** (35.8x) | 19.00 / **3.31** | 251.4 / **183.5** | 961.1 / **577.5** |

On `mmap`, `JA` equality ran **39.2-84.8x faster** (`206-374 ns` vs `14,652-17,893 ns`), narrow ranges ran **2.6-7.5x faster**, and 50% ranges ran **1.55-2.71x faster**.

### 3. Ranked Text Search (BM25)

`JA` returned the **same primary keys and scores as `GA`** in all 15 tested queries across 1M and 250K documents on both x86-64 and arm64.

#### 1M-Document Index Size and Build Time (20,009 Terms, 21,596,113 Postings)

| Format | Terms | Postings | DocLengths | Total (vs GA) | x86-64 Build (mmap / ChunkCache) | arm64 Build (mmap / ChunkCache) |
|---|---:|---:|---:|---:|---:|---:|
| GA | 0.16 MB | 53.02 MB | 3.81 MB | 56.99 MB (base) | 341.8 / 342.7 ms | 470.4 / 481.2 ms |
| JA without score skipping | 1.71 MB | 23.13 MB | 3.81 MB | 28.65 MB (-49.7%) | 358.1 / 359.5 ms | 382.9 / 367.0 ms |
| **JA with score skipping** | 1.71 MB | 24.04 MB | 3.81 MB | **29.56 MB (-48.1%)** | 404.4 / 396.9 ms | 431.3 / 421.7 ms |

Score summaries add `+961,936 B` (`+3.20%` total) over `JA` without score skipping.

#### 1M-Document Query Times on x86-64 (ChunkCache / mmap)

| Query | GA ms (CC / mmap) | JA without skipping ms (CC / mmap) | JA with skipping ms (CC / mmap) | vs GA (CC / mmap) | Blocks skipped | Lengths skipped | Passes |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 common term (35% doc share), top 10 | 18.530 / 17.618 | 16.089 / 15.808 | **0.375 / 0.335** | **49.42x / 52.55x** | 91.8% | 99.9% | 1 |
| 1 common term (35% doc share), top 50 | 18.640 / 17.748 | 16.428 / 16.102 | **0.551 / 0.443** | **33.81x / 40.08x** | 86.9% | 99.7% | 1 |
| 2 topic terms (30% + 22%), top 10 | 15.129 / 13.653 | 10.283 / 9.704 | **1.710 / 1.493** | **8.85x / 9.14x** | 67.4% | 97.8% | 1 |
| 2 topic terms (30% + 22%), top 50 | 15.264 / 13.556 | 10.290 / 9.658 | **2.203 / 2.001** | **6.93x / 6.77x** | 49.7% | 95.1% | 1 |
| 3 topic terms (30% + 22% + 15%), top 10 | 12.256 / 9.721 | 6.224 / 5.579 | **3.613 / 3.123** | 3.39x / 3.11x | 17.6% | 93.6% | 1 |
| 2 unrelated common terms, top 10* | 34.136* / 16.478 | 12.656 / 12.160 | **4.750 / 4.504** | 7.19x* / 3.66x | 6.3% | 99.7% | 1 |
| 2 unrelated common terms, top 50 | 17.909 / 16.369 | 12.499 / 12.067 | **5.305 / 5.073** | 3.38x / 3.23x | 0.6% | 99.0% | 1 |
| 2 unrelated terms (common + medium), top 10 | 6.387 / 5.268 | 3.612 / 3.325 | **1.884 / 1.769** | 3.39x / 2.98x | 4.3% | 99.0% | 1 |
| 2 unrelated terms (common + medium), top 50 | 6.383 / 5.263 | 3.585 / 3.293 | **2.054 / 1.916** | 3.11x / 2.75x | 0.1% | 96.5% | 1 |
| 3 unrelated terms, top 10 | 13.203 / 11.246 | 6.992 / 6.607 | **5.048 / 4.813** | 2.62x / 2.34x | 0.0% | 98.7% | 1 |
| 5 unrelated terms, top 10 | 8.101 / 6.549 | **3.155 / 2.942** | 3.943 / 3.672 | 2.05x / 1.78x | 31.0% | 60.0% | 1 |
| 5 unrelated terms, top 50 | 8.083 / 6.562 | **3.150 / 2.938** | 3.900 / 3.576 | 2.07x / 1.83x | 31.0% | 7.2% | 1 |
| 1 term, top 10 (top 50 shadowed, 60 fetched) | 18.915 / 18.318 | 18.988 / 16.123 | **0.879 / 0.734** | **21.52x / 24.96x** | 88.3% | 99.6% | 2 |
| 2 topic terms, top 10 (top 50 shadowed) | 14.832 / 13.545 | 10.063 / 9.680 | **3.952 / 3.797** | **3.75x / 3.57x** | 56.5% | 95.8% | 2 |
| 2 unrelated terms, top 10 (top 50 shadowed) | 17.789 / 16.390 | 12.402 / 12.061 | **10.073 / 9.553** | 1.77x / 1.72x | 3.3% | 99.2% | 2 |

\* The `34.136 ms` `GA` time (and resulting `7.19x` ratio) for two unrelated common terms on x86-64 `ChunkCache` comes from a single noisy `GA` outlier run. Every other read path and top-50 variant for the same query measured `GA` at `14.1-17.9 ms` (`3.23x-3.66x` speedup for `JA` with score skipping).

For five unrelated terms, matching the row IDs already removes most candidates, so checking score limits added work (`0.80-0.82x` vs `JA` without score skipping on x86-64, `0.70-0.75x` on arm64), although `JA` remained faster than `GA`.

#### Platform Summary: 1M Documents (arm64) and 250K Documents (x86-64 & arm64)

| Corpus & Platform | Disk (GA / JA no skip / JA skip) | 1 term top 10 (ms, vs GA) | 2 topic terms top 10 (ms, vs GA) | 5 unrelated top 10 (ms, vs GA) | 1 term shadowed (ms, vs GA) |
|---|---|---:|---:|---:|---:|
| 1M docs · arm64 ChunkCache | 56.99 / 28.65 / 29.56 MB | **0.392** (39.34x) | **1.551** (9.00x) | 3.774 (2.24x) | **0.949** (18.35x) |
| 1M docs · arm64 mmap | 56.99 / 28.65 / 29.56 MB | **0.359** (43.12x) | **1.619** (7.19x) | 3.467 (1.80x) | **0.755** (22.51x) |
| 250K docs · x86-64 ChunkCache | 14.54 / 7.42 / 7.63 MB | **0.242** (18.74x) | **0.709** (5.24x) | 0.959 (2.03x) | **0.294** (15.39x) |
| 250K docs · x86-64 mmap | 14.54 / 7.42 / 7.63 MB | **0.122** (36.97x) | **0.679** (5.10x) | 0.888 (1.86x) | **0.253** (17.96x) |
| 250K docs · arm64 ChunkCache | 14.54 / 7.42 / 7.63 MB | **0.252** (17.4x) | **0.775** (4.6x) | — | **0.326** (15.0x) |
| 250K docs · arm64 mmap | 14.54 / 7.42 / 7.63 MB | **0.278** (16.6x) | **0.556** (5.9x) | — | **0.324** (13.9x) |
