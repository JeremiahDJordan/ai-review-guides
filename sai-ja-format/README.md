# SAI `GA` and `JA` On-Disk File Formats

Interactive visual design guide with animated walkthroughs, byte-level diagrams, and benchmark charts:
<https://jeremiahdjordan.github.io/ai-review-guides/sai-ja-format/>

Updated 27 December 2026. Grounded in the finalized pure-Java implementation on `JeremiahDJordan/cassandra` branch `poc/sai-ja-format` (`1c9d796200e`, 5 commits on `803b9cb9d02`, `smoke-5.0` green with 0 failures).

## Overview

Storage-Attached Index (SAI) format **`JA`** (`V10OnDiskFormat`) is an opt-in on-disk format extending **`GA`** (`V9OnDiskFormat`). Per-SSTable primary key maps (`V9` key stores), BM25 `DOC_LENGTHS`, `META` (`SegmentMetadata` + `TermsDistribution`), and JVector v6 vector graphs stay identical to `GA`. Format `JA` replaces both the literal byte-trie and the 1D numeric BKD tree with one unified `TERMS_DATA` + `POSTING_LISTS` engine, while `Version.LATEST` remains `GA`.

```mermaid
flowchart LR
  subgraph GA["SAI GA (V9OnDiskFormat)"]
    GPK["Per-SSTable V9 Key Stores<br/>RowToToken, RowToPartition,<br/>PKBlocks / CKBlocks"]
    GLIT["Literal Indexes<br/>TermsData (byte-trie) +<br/>PostingLists (FoR LE) + DocLengths"]
    GNUM["1D Numeric Indexes<br/>KDTree (1,024-pt BKD LE) +<br/>KDTreePostingLists (LE)"]
    GVEC["Vector Indexes (V3/V8)<br/>PQ + TermsData (JVector v6)<br/>+ PostingLists (V5)"]
  end

  subgraph JA["SAI JA (V10OnDiskFormat)"]
    JPK["Per-SSTable V9 Key Stores<br/>(unchanged)"]
    JUNI["Unified Literal & 1D Numeric Engine<br/>TERMS_DATA (BE) + POSTING_LISTS (BE)<br/>4,092 B pages + inline CRC32C [4092..4095]<br/>V10UpperTrie + 63x64B/page Bloom + BP128/bitset<br/>Compact 2-bit-tag Section B + adaptive aux pyramid<br/>(+ unchanged DocLengths on literals)"]
    JVEC["Vector Indexes (V3/V8)<br/>(unchanged)"]
  end

  GPK -- "Unchanged" --> JPK
  GLIT -- "Re-architected" --> JUNI
  GNUM -- "KDTree eliminated" --> JUNI
  GVEC -- "Unchanged" --> JVEC
```

## Side-by-Side Comparison

| Area | SAI `GA` (`V9OnDiskFormat`) | SAI `JA` (`V10OnDiskFormat`, `1c9d796200e`) |
|---|---|---|
| Per-SSTable components | `GroupComplete`, `GroupMeta`, `RowToToken`, `RowToPartition`, `PartitionToSize`, `PKBlocks/Offsets` (+ `CKBlocks/Offsets` on wide tables) | Identical |
| Literal index files | `Meta`, `TermsData` (BE byte-trie), `PostingLists` (LE FoR), `DocLengths` (BE) | `Meta`, `TermsData` (BE), `PostingLists` (BE), `DocLengths` (unchanged) |
| 1D numeric index files | `Meta`, `KDTree` (LE), `KDTreePostingLists` (LE) | Unified `Meta`, `TermsData` (BE), `PostingLists` (BE); `KDTree*` eliminated |
| Vector ANN files | `Meta`, `PQ`, `TermsData` (JVector v6), `PostingLists` (V5) | Identical (`compression` option disallowed) |
| Dictionary structure | Full byte-trie (every byte of every term) or 1,024-pt BKD leaves + heap inner tree | Page-aligned `V10UpperTrie` (shortest separators) over self-framing two-section leaf blocks inside 4,092-byte usable 4 KiB pages; mid-chunk numeric leaf flushing keeps repeated numeric values single-page |
| Fast negative lookup | None | Split-block Bloom filter packing 63 x 64-byte cache-line-aligned blocks (4,032 B) per 4 KiB page (strings with >=4 blocks & >=16 terms) |
| Small / singleton postings | Full FoR block + `BlocksSummary` in `POSTING_LISTS` | Inline in leaf Section B: 1-4 B row IDs for all-singletons; mixed blocks use 2-bit packed tags (`(N+3)>>>2` B) + 1-4 B big-endian slots (3.25 B/entry <=16M rows, 2.25 B <=64K) + inline varint pool (<=255 rows / 256 B) |
| Large posting lists | 128-row Lucene `DirectWriter` FoR blocks; interleaved `[delta, freq]` | Page-aware streaming pure-Java 4-lane `Bp128` (never straddling 4 KiB pages) + 1,024-bit dense bitset (>=224 rows/window) + separated frequencies + Block-Max WAND bounds (`maxFreq`, `minDocLength`) |
| Numeric range pyramid | 2-pass `OneDimBKDPostingsWriter` (reads back `KDTree`) | Single-pass memory-bounded adaptive sparse/dense `AuxRowAccumulator` pyramid (16 MiB cap, base 32 blocks, fanout 8, zero read-back) + bounded `RangeCollector` spillover (4 MiB bitset cap) |
| Block compression | None | Opt-in key-only Section A compression (`LZ4`/`Zstd`, 4 KiB default / 32 KiB max, 12.5% skip threshold, no inner block CRC) |
| Read-time integrity | Header/footer magic on open; full-file CRC32 on scrub/validation | Inline 4-byte CRC32C at `[4092..4095]` of every full 4 KiB page (and `[dataEnd-4..dataEnd)` on partial final pages; page index mixed in), verified once via 32 KiB/GiB off-heap bitmap |
| Default write version | `Version.LATEST = GA` | Opt-in via `-Dcassandra.sai.latest.version=ja` |

## Physical File Layouts

### `JA` 4 KiB Physical Page Framing (`TERMS_DATA` and `POSTING_LISTS`)

Every full 4 KiB physical page stores `4,092` bytes of usable payload (`[0..4091]`) plus a 4-byte big-endian CRC32C trailer at `[4092..4095]` covering the 8-byte page index followed by the page payload (catching both bit flips and swapped or misplaced pages):

```text
+---------------------------------------------------------------+-------------------+
| Usable Payload [0..4091] (4,092 B; 4 KiB / 64 B / 8 B aligned) | CRC32C [4092..4095]|
+---------------------------------------------------------------+-------------------+
```

Segment 0 begins at offset `0`. Appended segments in multi-segment files share the previous segment's trailing page unless fewer than `SAICodecUtils.headerSize()` (7) usable bytes remain on that page, in which case `V10PageChecksums.Writer` pads to the next 4 KiB page boundary. A segment's final (possibly partial) page places its 4-byte CRC32C at `[dataEnd - 4 .. dataEnd)` covering the page index and `[max(segmentStart, lastPageStart) .. dataEnd - 4)`.

Storing the checksum inline at `[4092..4095]` instead of an end-of-file table or start-of-page header gives four wins:

1. **Strictly 1 I/O on cold misses over network storage (`StorageProvider` + `ChunkCache`)** because there is no second read or extra `ChunkCache` lookup for a separate checksum table page.
2. **Natural alignment preserved at offset 0** because offset 0 stays 4 KiB, 64-byte, and 8-byte aligned (a 4-byte start-of-page header would misalign every `long` and every 64-byte Bloom block).
3. **Zero writer buffering or temp files** because the writer computes CRC32C while streaming `[0..4091]` and appends 4 bytes at `4092`.
4. **No inner compressed-block CRC32C** because the page checksum already verifies every compressed leaf block once on first load, removing per-read CRC CPU on warm compressed hits and 4 bytes per compressed block.

On read, each opened segment checks each page once via a lock-free off-heap 1-bit-per-page bitmap (32 KiB per 1 GiB), so warm reads pay zero CRC CPU while silent bit flips and swapped pages fail fast before data is consumed.

### `JA` `TERMS_DATA` (4,092 B Usable Pages, Big-Endian)

```text
+-----+--------------------+-----+---------+-----+---------------+-----+-------------+-----+-----+
| Hdr | Leaf Blocks        | CRC | Aux Dir | CRC | V10UpperTrie  | CRC | Bloom Fltr  | CRC | Ftr |
| 7 B | 2 KiB str / 4-32K  | 4 B | (num    | 4 B | BFS clusters  | 4 B | 63x64B=4032 | 4 B | 16B |
| "ja"| inside 4,092 B pgs | end |  opt)   | end | <= 4,092 B    | end | per 4K page | end | CRC |
+-----+--------------------+-----+---------+-----+---------------+-----+-------------+-----+-----+
      ^                          ^               ^                     ^
      blocks_start               aux_dir_start   trie_start            filter_start
      (All region pointers + segment_start/data_end live in META ComponentMetadata.attributes)
```

### Two-Section Leaf Block (`V10BlockCodec`)

```text
Uncompressed compact (10 B header, 0 B block trailer; 16 B if FLAG_WIDE_BLOCK):
  [u16 entryCount][u16 flags][u16 secALen][u16 secBLen][u16 prevBlockDelta][Section A][Section B]

Key-only compressed compact (12 B header, 0 B inner block CRC; 20 B if FLAG_WIDE_BLOCK):
  [u16 entryCount][u16 flags][u16 secARawLen][u16 secAStoredLen][u16 secBLen][u16 prevBlockDelta]
  [Compressed Section A (LZ4/Zstd)] [Raw Section B]
  |<------ compressed only ------->| |<-- always raw so readSectionBOnly() skips decompression -->|
```

- **String Section A (`V10StringLeafBlock`)**: `[vint blockPrefixLen][blockPrefix][u16 numRestarts][u16/u32 restartOffsets (interval 4)][optional byte[N] h2Tags for SWAR 8-way scan][nibble-packed entries]`.
- **Numeric Section A (`V10NumericLeafBlock`)**: `[u16 chunkCount][u32 chunkOffsets[]]` + up to 128-element columnar chunks (`INT4` / `INT8` base + bit-packed deltas for O(1) branchless binary search; `FIXED_BYTES` common prefix + fixed-stride suffixes). `V10DictionaryWriter` flushes mid-chunk whenever adding the next value and posting estimate would exceed the 4,092-byte page budget so repeated numeric values stay single-page zero-copy.
- **Compact Section B (`V10SectionB`)**: all-singletons fast path (`FLAG_ALL_SINGLETONS`, packing `entryCount * (1..4 B)` big-endian row IDs) or mixed `[u8[(N+3)>>>2] 2-bit packed tags][width*N big-endian slots (1..4 B via ROW_ID_WIDTH in flags)][u32 extCount][u64[] extOffsets][inlinePool]`. Mixed metadata shrinks from `5.0 B/entry` to `3.25 B/entry` for `<= 16M` rows (`2.25 B/entry` for `<= 64K` rows).

### `JA` `POSTING_LISTS` (Page-Aware Streaming, Big-Endian)

```text
+-----+------------------------------------------+-----+-------------------------------+-----+-----+
| Hdr | Page-Aware Streaming Posting Blocks      | CRC | List Footer & Skip Directory  | CRC | Ftr |
| 7 B | Type 0: BP128 (4-lane, never crosses pg) | 4 B | u8 flags, vint count/blks,    | 4 B | 16B |
|     | Type 1: Bitset-1024 (16xu64, >=224 rows) | end | vlong span, blockMaxRowIds[], | end | CRC |
|     | Type 2: Tail-VInt (<128 sparse rows)     |     | relOffsets[], maxFreqs[],     |     |     |
|     |                                          |     | minDocLengths[] (BM-WAND)     |     |     |
+-----+------------------------------------------+-----+-------------------------------+-----+-----+
```

- Every BP128 block fits inside a single 4,092-byte usable page, so every block decode takes 1 `ChunkCache` lookup and 1 zero-copy slice.
- Sequential `nextPosting()` advances forward via self-framing `nextBlockPos` and never reads the skip directory.
- `advance(targetRowId)` binary-searches `blockMaxRowIds[]` in the trailing directory and jumps directly to `blockStartRelOffsets[b]`.
- Single-pass numeric aux pyramid uses memory-bounded adaptive sparse/dense `AuxRowAccumulator` (default `16 MiB` cap, starts as `int[]`, converts to a 64-aligned bitset at `>= 4,096` dense rows, demotes on sparse outliers, zero `POSTING_LISTS` read-back). Read-side `RangeCollector` bounds inline bitset spillover at `4 MiB` (`65,536`-row trigger) and falls back to `LazyMergePostingList` when external posting lists exceed `maxLazy`.

## Compression, Peer Guard & Exact 4-Step Rollback Order

- **Key-only compression (`IndexCompressionOptions`)**: configured with `WITH OPTIONS = {'compression': '{"class": "ZstdCompressor", "compression_level": 1}'}` on non-vector indexes. Compresses Section A blocks up to 32 KiB (4 KiB default) when compression saves at least 12.5% (`min_compress_ratio = 1.142857`), honors `flush_compression`, and rejects encrypting compressors because postings and incompressible blocks stay uncompressed.
- **Peer & compatibility guard**: `MessagingService.supportsSaiBlockCompression()` requires all peers to support DataStax 5.0 messaging version **DS 23** (`version >= VERSION_DS_23 && version < VERSION_DS_30`, excluding **DS 30 / 6.0** and **DSE 6.8**) and `storage_compatibility_mode` set to `UPGRADING` or `NONE` (rejecting pre-5 modes and `CASSANDRA_5`).
- **Version safety**: `Version.LATEST` remains `GA`. Upgrade every node before enabling `-Dcassandra.sai.latest.version=ja`. When set explicitly, `-Dcassandra.sai.latest.version=ja` overrides the storage compatibility mode default SAI version except in `DSE_6_8`, `DSE_6_9`, and `CASSANDRA_5` (which writes Apache `aa` components).
- **Exact 4-step rollback order** before downgrading to a release without `JA`:
  1. Unset `cassandra.sai.latest.version` (do **not** set it to `ga` if rolling back to HCD 1.2 in `HCD_1`, because HCD 1.2 uses `ec`).
  2. Restart the node so the static property takes effect.
  3. Drop and recreate any indexes using the `compression` option without it.
  4. Run `nodetool upgradesstables -a` to rewrite SSTable SAI components.

## Measured Benchmarks (arm64, OpenJDK 25)

Median of 3 isolated JVMs on arm64 OpenJDK 25 (pure Java, zero JNI). Note that concurrent CI jobs were active on the arm64 host during the `1c9d796200e` runs, so disk sizes are exact while absolute latencies reflect shared-host contention. **Quiet-host x86-64 XFS NVMe validation is pending.**

### Compact `V10SectionB` Disk-Size Delta (`d5b538243b3` -> `1c9d796200e`)

| Dataset | Variant | GA KB | Pre-SectionB KB | `1c9d796200e` KB | Delta | vs GA |
|---|---|---:|---:|---:|---:|---:|
| Int4-200K | **JA uncomp** | 637.5 | 1,355.6 | **960.1** | **-29.2%** | +50.6% |
| Int4-200K | JA LZ4 / Zstd-1 | 637.5 | 1,289.0 | **888.1** | **-31.1%** | +39.3% |
| Int4-Rep50-200K | **JA uncomp** | 839.0 | 505.7 | **469.1** | **-7.2%** | **-44.1%** |
| Int4-Rep50-200K | JA LZ4 / Zstd-1 | 839.0 | 471.1 | **436.6** | **-7.3%** | **-48.0%** |
| English-200K | **JA uncomp** | 1,290.3 | 861.8 | **813.8** | **-5.6%** | **-36.9%** |
| English-200K | JA LZ4 / Zstd-1 | 1,290.3 | 777.8 / 765.8 | **721.8 / 709.8** | **-7.2% / -7.3%** | **-44.1% / -45.0%** |
| UUID-200K | JA uncomp / LZ4 / Zstd-1 | 20,362.7 | 8,316.1 / 7,788.1 / 4,916.1 | **8,312.1 / 7,788.1 / 4,916.1** | 0.0% | **-59.2% / -61.8% / -75.9%** |
| URL-200K | JA uncomp / LZ4 / Zstd-1 | 7,963.8 | 2,828.1 / 1,440.1 / 1,216.1 | **2,832.1 / 1,428.1 / 1,212.1** | -0.8% / -0.3% | **-64.4% / -82.1% / -84.8%** |

### Warm String Exact Lookups (Inline CRC32C, `e923cc67d76` & Inner-CRC-Removed `d5b538243b3`)

| I/O | Dataset | Variant | Total KB (`e923cc6`) | Hit ns (`e923cc6`) | Hit ns (`d5b5382`) | In-Range Miss (ns) | Out-of-Range Miss (ns) |
|---|---|---|---:|---:|---:|---:|---:|
| ChunkCache | UUID-200K | GA | 20,362.7 | 1,044.5 | - | 436.2 | 131.2 |
| ChunkCache | UUID-200K | **JA uncomp** | **8,316.1** | **471.0** | **466.6** | **76.8** | **74.3** |
| ChunkCache | UUID-200K | JA LZ4 | 7,792.1 | 736.2 | 797.9 | 79.0 | 70.1 |
| ChunkCache | UUID-200K | JA Zstd-1 | 4,924.1 | 4,964.6 | 4,788.4 | 141.4 | 86.5 |
| ChunkCache | URL-200K | GA | 7,963.8 | 1,287.1 | - | 884.3 | 130.7 |
| ChunkCache | URL-200K | **JA uncomp** | **2,828.1** | **559.8** | **533.3** | **77.9** | **68.6** |
| ChunkCache | URL-200K | JA LZ4 | 1,448.1 | 1,151.7 | 1,137.9 | 84.2 | 72.3 |
| ChunkCache | URL-200K | JA Zstd-1 | 1,220.1 | 3,884.6 | 3,889.0 | 106.8 | 86.9 |
| ChunkCache | English-200K | GA | 1,290.3 | 526.1 | - | 280.7 | 126.0 |
| ChunkCache | English-200K | **JA uncomp** | **885.8** | **420.6** | **409.9** | **61.0** | **59.6** |
| ChunkCache | English-200K | JA LZ4 / Zstd-1 | 777.8 / 765.8 | 1,025.2 / 3,389.2 | 891.1 / 3,146.0 | 62.5 / 68.5 | 60.4 / 69.9 |
| ChunkCache | UUID-1M | GA | 92,474.9 | 1,209.2 | - | 615.9 | 123.7 |
| ChunkCache | UUID-1M | **JA uncomp** | **40,624.3** | **660.4** | - | **91.2** | **79.2** |
| ChunkCache | UUID-1M | JA Zstd-1 | 24,012.3 | 5,165.4 | - | 178.3 | 151.4 |
| mmap | UUID-200K | GA | 20,362.7 | 753.9 | - | 260.6 | 90.2 |
| mmap | UUID-200K | **JA uncomp** | **8,316.1** | **187.1** | 237.1 | **36.3** | **33.8** |
| mmap | URL-200K | GA | 7,963.8 | 949.9 | - | 743.6 | 111.0 |
| mmap | URL-200K | **JA uncomp** | **2,828.1** | **314.8** | 316.4 | **33.9** | **25.2** |
| mmap | English-200K | GA | 1,290.3 | 389.9 | - | 220.1 | 112.9 |
| mmap | English-200K | **JA uncomp** | **885.8** | **293.0** | 260.4 | **15.0** | **20.9** |
| mmap | UUID-1M | GA | 92,474.9 | 986.9 | - | 450.8 | 113.3 |
| mmap | UUID-1M | **JA uncomp** | **40,624.3** | **407.4** | - | **33.2** | **29.5** |

### Realistic 1D Numeric Lookups & Ranges (`1c9d796200e`, arm64 under concurrent CI load)

| I/O | Dataset | Variant | Disk KB | vs GA | EQ Hit (ns) | Narrow (us) | Wide 10% (us) | Wide 50% (us) |
|---|---|---|---:|---:|---:|---:|---:|---:|
| ChunkCache | Int4-Zipf-200K | GA | 675.9 | base | 27,084.0 | 32.19 | 346.7 | 3,238.1 |
| ChunkCache | Int4-Zipf-200K | **JA uncomp** | **297.9** | **-55.9%** | **706.7** | **1.92** | **62.3** | **416.2** |
| ChunkCache | Int4-Rep50-200K | GA | 839.0 | base | 25,495.8 | 24.40 | 314.7 | 2,137.0 |
| ChunkCache | Int4-Rep50-200K | **JA uncomp / LZ4** | **469.1 / 436.6** | **-44.1% / -48.0%** | **710.8** / 818.4 | **4.42** / 9.56 | 645.5 / 337.5 | 1,976.9 / **875.6** |
| ChunkCache | Int4-Unique-200K | GA | 608.5 | base | 29,980.0 | 27.23 | 602.8 | 2,050.2 |
| ChunkCache | Int4-Unique-200K | **JA uncomp / LZ4** | 783.8 / **588.2** | +28.8% / **-3.3%** | **714.6** / 759.1 | 10.37 / **4.00** | 466.8 / **359.4** | **1,009.7** / 1,625.6 |
| ChunkCache | Int4-Rand-200K | GA | 1,279.6 | base | 34,770.5 | 30.36 | 1,668.7 | 7,525.3 |
| ChunkCache | Int4-Rand-200K | **JA uncomp / LZ4** | 1,444.6 / 1,336.6 | +12.9% / +4.5% | **411.3** / 573.0 | **2.45** / 2.73 | 297.8 / **214.6** | 1,965.1 / **1,448.4** |
| ChunkCache | Int4-200K | GA | 637.5 | base | 32,070.4 | 44.63 | 471.4 | 1,564.2 |
| ChunkCache | Int4-200K | **JA uncomp** | 960.1 | +50.6% | **768.5** | 40.25 | **227.3** | **495.6** |
| ChunkCache | Bigint8-200K | GA | 816.8 | base | 31,272.0 | 28.44 | 267.6 | 1,138.7 |
| ChunkCache | Bigint8-200K | **JA uncomp** | 1,119.0 | +37.0% | **441.2** | 39.04 | **121.8** | **285.9** |
| ChunkCache | Decimal24-100K | GA | 1,191.6 | base | 35,226.9 | 31.58 | 801.4 | 17,894.5 |
| ChunkCache | Decimal24-100K | **JA uncomp / Zstd-1** | 1,599.3 / **748.6** | +34.2% / **-37.2%** | **550.9** / 4,783.8 | **2.73** / 6.61 | **206.2** / 293.6 | **1,034.3** / 1,709.7 |
| ChunkCache | Int4-Rand-1M | GA | 6,657.3 | base | 23,837.0 | 74.79 | 14,572.6 | 53,224.2 |
| ChunkCache | Int4-Rand-1M | **JA uncomp / LZ4** | 7,917.9 / 7,376.8 | +18.9% / +10.8% | **579.7** / 787.8 | **7.52** / 9.33 | 1,924.5 / **1,495.2** | **9,470.9** / 9,731.6 |
| ChunkCache | Bigint8-TS-1M | GA | 3,314.5 | base | 28,692.9 | 65.73 | 1,043.9 | 5,830.1 |
| ChunkCache | Bigint8-TS-1M | **JA uncomp** | 5,349.3 | +61.4% | **682.4** | **12.29** | **274.3** | **1,159.1** |
| mmap | Int4-Zipf-200K | GA vs **JA uncomp** | 675.9 vs **297.9** | **-55.9%** | 46,292.8 vs **551.8** | 19.53 vs **2.02** | 140.6 vs **74.9** | 1,579.4 vs **524.9** |
| mmap | Int4-Unique-200K | GA vs **JA uncomp** | 608.5 vs 783.8 | +28.8% | 69,491.6 vs **256.5** | 23.09 vs **8.13** | 804.8 vs **262.5** | 2,549.1 vs **965.5** |
| mmap | Int4-Rand-200K | GA vs **JA uncomp** | 1,279.6 vs 1,444.6 | +12.9% | 42,621.4 vs **209.2** | 23.74 vs **2.41** | 774.3 vs **220.9** | 3,989.0 vs **2,382.8** |
| mmap | Int4-Rand-1M | GA vs **JA uncomp** | 6,657.3 vs 7,917.9 | +18.9% | 31,674.1 vs **478.0** | 59.28 vs **11.66** | 6,737.9 vs **1,796.6** | 28,364.4 vs **10,213.9** |
| mmap | Bigint8-TS-1M | GA vs **JA uncomp** | 3,314.5 vs 5,349.3 | +61.4% | 45,878.9 vs **359.1** | 77.72 vs **13.12** | 1,255.5 vs **459.9** | 6,086.6 vs **1,342.6** |

### Large 200K Posting Lists & Cold Uncached ZFS Lookups (`e923cc67d76`)

| I/O | Dataset | Disk KB | Scan (us) | ns/posting | Advance (us) |
|---|---|---:|---:|---:|---:|
| mmap | Postings-BP128-200K | 220.6 | 452.3 | 2.26 | 55.1 |
| mmap | Postings-Bitset-200K | 71.8 | 249.5 | 1.25 | 17.9 |
| ChunkCache | Postings-BP128-200K | 220.6 | 481.7 | 2.41 | 130.9 |
| ChunkCache | Postings-Bitset-200K | 71.8 | 218.3 | 1.09 | 59.1 |

| I/O | Cold ZFS UUID-200K | Disk KB | Cold Hit (us) | Cold Miss (us) |
|---|---|---:|---:|---:|
| mmap | GA | 20,362.7 | 15.79 | 3.44 |
| mmap | **JA uncomp** | 8,316.1 | 19.64 | **0.49** |
| mmap | JA LZ4 / Zstd-1 | 7,792.1 / 4,924.1 | 18.13 / 22.76 | 0.73 / 0.57 |
| ChunkCache | GA | 20,362.7 | 75.10 | 11.41 |
| ChunkCache | **JA uncomp** | 8,316.1 | 75.32 | **2.79** |
| ChunkCache | JA LZ4 / Zstd-1 | 7,792.1 / 4,924.1 | **72.93** / 89.17 | 2.21 / **1.88** |

**Caveats:** Warm string hits are 1.3x-4.0x faster uncompressed (English 1.3x, UUID/URL 1.8x-4.0x) with 4.6x-22x faster in-range misses, while warm Zstd-1 hits pay 3.1-5.2 us decompression CPU. Across the `1c9d796200e` realistic numeric tables, uncompressed equality hits run 36x-271x faster across both read modes (6x-104x compressed) and wide 50% ranges run 1.1x-17.3x faster (lowest is 1.1x on `Int4-Rep50-200K` `ChunkCache` and 1.7x on mapped `Int4-Rand-200K`); on `Int4-Rep50-200K`, the `ChunkCache` 10% range (`315 -> 646 us`) had a slower shared-host median with overlapping isolated runs (`248-581` vs `284-1,101 us`). On uncached ZFS `mmap`, median `JA` hits (`19.64` vs `15.79 us`) have overlapping 3-JVM runs (`11.8-21.7` vs `14.2-35.1 us`), `ChunkCache` cold hits stay level (`75.3` vs `75.1 us`) despite also verifying every page on first read, and cold misses drop 4.1x-7.0x; the true cold-hit delta awaits quiet-host x86-64 XFS NVMe measurement.
