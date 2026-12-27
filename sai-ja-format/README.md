# SAI `GA` and `JA` On-Disk File Formats

Interactive visual design guide with animated walkthroughs, byte-level diagrams, and benchmark charts:
<https://jeremiahdjordan.github.io/ai-review-guides/sai-ja-format/>

Updated 26 December 2026.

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
    JUNI["Unified Literal & 1D Numeric Engine<br/>TERMS_DATA (BE) + POSTING_LISTS (BE)<br/>4,092 B pages + inline CRC32C [4092..4095]<br/>V10UpperTrie + 63x64B/page Bloom + BP128/bitset<br/>(+ unchanged DocLengths on literals)"]
    JVEC["Vector Indexes (V3/V8)<br/>(unchanged)"]
  end

  GPK -- "Unchanged" --> JPK
  GLIT -- "Re-architected" --> JUNI
  GNUM -- "KDTree eliminated" --> JUNI
  GVEC -- "Unchanged" --> JVEC
```

## Side-by-Side Comparison

| Area | SAI `GA` (`V9OnDiskFormat`) | SAI `JA` (`V10OnDiskFormat`) |
|---|---|---|
| Per-SSTable components | `GroupComplete`, `GroupMeta`, `RowToToken`, `RowToPartition`, `PartitionToSize`, `PKBlocks/Offsets` (+ `CKBlocks/Offsets` on wide tables) | Identical |
| Literal index files | `Meta`, `TermsData` (BE byte-trie), `PostingLists` (LE FoR), `DocLengths` (BE) | `Meta`, `TermsData` (BE), `PostingLists` (BE), `DocLengths` (unchanged) |
| 1D numeric index files | `Meta`, `KDTree` (LE), `KDTreePostingLists` (LE) | Unified `Meta`, `TermsData` (BE), `PostingLists` (BE); `KDTree*` eliminated |
| Vector ANN files | `Meta`, `PQ`, `TermsData` (JVector v6), `PostingLists` (V5) | Identical (`compression` option disallowed) |
| Dictionary structure | Full byte-trie (every byte of every term) or 1,024-pt BKD leaves + heap inner tree | Page-aligned `V10UpperTrie` (shortest separators) over self-framing two-section leaf blocks inside 4,092-byte usable 4 KiB pages |
| Fast negative lookup | None | Split-block Bloom filter packing 63 x 64-byte cache-line-aligned blocks (4,032 B) per 4 KiB page (strings with >=4 blocks & >=16 terms) |
| Small / singleton postings | Full FoR block + `BlocksSummary` in `POSTING_LISTS` | Inline in leaf Section B (1-4 B packed row IDs for all-singletons; inline pool up to 255 rows / 256 B) |
| Large posting lists | 128-row Lucene `DirectWriter` FoR blocks; interleaved `[delta, freq]` | Page-aware streaming pure-Java 4-lane `Bp128` (never straddling 4 KiB pages) + 1,024-bit dense bitset (>=224 rows/window) + separated frequencies + Block-Max WAND metadata |
| Numeric range pyramid | 2-pass `OneDimBKDPostingsWriter` (reads back `KDTree`) | Single-pass `FixedBitSet` pyramid (base 32 blocks, fanout 8, zero read-back) |
| Block compression | None | Opt-in key-only Section A compression (`LZ4`/`Zstd`, 4 KiB default / 32 KiB max, 12.5% skip threshold) |
| Read-time integrity | Header/footer magic on open; full-file CRC32 on scrub/validation | Inline 4-byte CRC32C at bytes `[4092..4095]` of every 4 KiB page (with page index mixed in), verified once via 32 KiB/GiB off-heap bitmap |
| Default write version | `Version.LATEST = GA` | Opt-in via `-Dcassandra.sai.latest.version=ja` |

## Physical File Layouts

### `JA` 4 KiB Physical Page Framing (`TERMS_DATA` and `POSTING_LISTS`)

Every 4 KiB physical page stores `4,092` bytes of usable payload (`[0..4091]`) plus a 4-byte big-endian CRC32C trailer at `[4092..4095]` with the page index mixed in (catching both bit flips and swapped or misplaced pages):

```text
+---------------------------------------------------------------+-------------------+
| Usable Payload [0..4091] (4,092 B; 4 KiB / 64 B / 8 B aligned) | CRC32C [4092..4095]|
+---------------------------------------------------------------+-------------------+
```

Storing the checksum at `[4092..4095]` instead of an end-of-file table or start-of-page header gives three concrete wins:

1. **Strictly 1 I/O on cold misses over network storage (`StorageProvider` + `ChunkCache`)** because there is no second read or extra `ChunkCache` lookup for a separate checksum table page.
2. **Natural alignment preserved at offset 0** because offset 0 stays 4 KiB, 64-byte, and 8-byte aligned (a 4-byte start-of-page header would misalign every `long` and every 64-byte Bloom block).
3. **Zero writer buffering or temp files** because the writer computes CRC32C while streaming `[0..4091]` and appends 4 bytes at `4092`.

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
      (All region pointers live in META SegmentMetadata.ComponentMetadata.attributes)
```

### Two-Section Leaf Block (`V10BlockCodec`)

```text
Uncompressed compact (10 B header, 0 B block trailer; 16 B if FLAG_WIDE_BLOCK):
  [u16 entryCount][u16 flags][u16 secALen][u16 secBLen][u16 prevBlockDelta][Section A][Section B]

Key-only compressed compact (12 B header, 4 B block CRC32C trailer; 20 B + 4 B if FLAG_WIDE_BLOCK):
  [u16 entryCount][u16 flags][u16 secARawLen][u16 secAStoredLen][u16 secBLen][u16 prevBlockDelta]
  [Compressed Section A (LZ4/Zstd)] [Raw Section B] [u32 CRC32C]
  |<------ compressed only ------->| |<-- always raw so readSectionBOnly() skips decompression -->|
```

- **String Section A (`V10StringLeafBlock`)**: `[vint blockPrefixLen][blockPrefix][u16 numRestarts][u16/u32 restartOffsets (interval 4)][optional byte[N] h2Tags for SWAR 8-way scan][nibble-packed entries]`.
- **Numeric Section A (`V10NumericLeafBlock`)**: `[u16 chunkCount][u32 chunkOffsets[]]` + 128-element columnar chunks (`INT4` / `INT8` base + bit-packed deltas for O(1) branchless binary search; `FIXED_BYTES` common prefix + fixed-stride suffixes).
- **Shared Section B (`V10SectionB`)**: all-singletons fast path (`FLAG_ALL_SINGLETONS`, packing `entryCount * (1..4 B)` row IDs) or mixed `[u8[] tags][u32[] slots][u32 extCount][u64[] extOffsets][inlinePool]`.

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

## Compression & Rollout Rules

- **Key-only compression (`IndexCompressionOptions`)**: configured with `WITH OPTIONS = {'compression': '{"class": "ZstdCompressor", "compression_level": 1}'}` on non-vector indexes. Compresses Section A blocks up to 32 KiB (4 KiB default) when compression saves at least 12.5% (`min_compress_ratio = 1.142857`), honors `flush_compression`, and rejects encrypting compressors because postings and incompressible blocks stay uncompressed. Creating an index with `compression` requires all cluster peers to support the option and `storage_compatibility_mode` in `UPGRADING` or `NONE`.
- **Version safety**: `Version.LATEST` remains `GA`. Upgrade every node before enabling `-Dcassandra.sai.latest.version=ja`. Before downgrading to a release without `JA`, drop and recreate any index using `compression` without it, revert `cassandra.sai.latest.version` to `ga`, and rewrite `ja` components with `nodetool upgradesstables -a`.

## Measured Benchmarks (arm64, OpenJDK 25)

Median of 3 isolated JVMs on arm64 OpenJDK 25 (pure Java, zero JNI). **x86 XFS validation is pending.**

### Warm String Exact Lookups

| I/O | Dataset | Variant | Total KB | Hit (ns) | In-Range Miss (ns) | Out-of-Range Miss (ns) |
|---|---|---|---:|---:|---:|---:|
| ChunkCache | UUID-200K | GA | 20,362.7 | 1,160.1 | 468.8 | 134.0 |
| ChunkCache | UUID-200K | **JA uncomp** | **8,306.5** | **524.8** | **72.9** | **64.4** |
| ChunkCache | UUID-200K | JA LZ4 | 7,776.8 | 831.9 | 77.1 | 69.8 |
| ChunkCache | UUID-200K | JA Zstd-1 | 4,912.5 | 4,963.4 | 117.1 | 81.1 |
| ChunkCache | URL-200K | GA | 7,963.8 | 1,172.7 | 847.5 | 123.5 |
| ChunkCache | URL-200K | **JA uncomp** | **2,823.3** | **475.7** | **64.0** | **58.4** |
| ChunkCache | URL-200K | JA LZ4 | 1,443.7 | 1,153.1 | 72.7 | 64.5 |
| ChunkCache | URL-200K | JA Zstd-1 | 1,215.7 | 3,924.5 | 100.2 | 89.3 |
| ChunkCache | English-200K | GA | 1,290.3 | 516.4 | 285.9 | 123.5 |
| ChunkCache | English-200K | **JA uncomp** | **881.5** | **381.2** | **53.3** | **55.1** |
| ChunkCache | UUID-1M | GA | 92,474.9 | 1,170.1 | 565.7 | 126.9 |
| ChunkCache | UUID-1M | **JA uncomp** | **40,575.6** | **559.2** | **74.3** | **70.6** |
| ChunkCache | UUID-1M | JA Zstd-1 | 23,971.9 | 5,112.1 | 185.4 | 155.7 |
| mmap | UUID-200K | GA | 20,362.7 | 763.8 | 276.9 | 90.1 |
| mmap | UUID-200K | **JA uncomp** | **8,306.5** | **206.3** | **30.8** | **25.6** |
| mmap | URL-200K | GA | 7,963.8 | 977.3 | 733.7 | 111.6 |
| mmap | URL-200K | **JA uncomp** | **2,823.3** | **284.2** | **18.9** | **15.0** |
| mmap | UUID-1M | GA | 92,474.9 | 954.3 | 404.7 | 113.4 |
| mmap | UUID-1M | **JA uncomp** | **40,575.6** | **387.5** | **19.5** | **17.7** |

### 1D Numeric Lookups & Ranges

| I/O | Dataset | Variant | Disk KB | EQ Hit (ns) | Narrow Range (us) | Wide 10% (us) | Wide 50% (us) |
|---|---|---|---:|---:|---:|---:|---:|
| ChunkCache | Int4-200K | GA | 637.5 | 20,021.3 | 23.34 | 246.9 | 840.5 |
| ChunkCache | Int4-200K | **JA uncomp** | 1,345.9 | **426.2** | **13.97** | **135.4** | **349.7** |
| ChunkCache | Bigint8-200K | GA | 816.8 | 23,062.2 | 25.52 | 210.0 | 783.9 |
| ChunkCache | Bigint8-200K | **JA uncomp** | 1,016.5 | **291.9** | **4.47** | **162.1** | **398.7** |
| ChunkCache | Decimal24-100K | GA | 1,191.6 | 23,736.6 | 25.90 | 527.7 | 3,354.1 |
| ChunkCache | Decimal24-100K | **JA uncomp** | 1,464.9 | **530.8** | **2.70** | **181.2** | **822.3** |
| ChunkCache | Decimal24-100K | JA Zstd-1 | **710.8** | 5,004.9 | 6.57 | 178.5 | **687.7** |
| mmap | Int4-200K | GA | 637.5 | 15,084.9 | 17.13 | 238.3 | 868.1 |
| mmap | Int4-200K | **JA uncomp** | 1,345.9 | **160.1** | **13.61** | **148.3** | **318.1** |
| mmap | Bigint8-200K | GA | 816.8 | 16,308.9 | 18.57 | 211.9 | 869.8 |
| mmap | Bigint8-200K | **JA uncomp** | 1,016.5 | **176.9** | **4.59** | **186.7** | **315.6** |
| mmap | Decimal24-100K | GA | 1,191.6 | 19,317.5 | 21.81 | 283.3 | 1,708.9 |
| mmap | Decimal24-100K | **JA uncomp** | 1,464.9 | **199.5** | **2.13** | **156.6** | **755.7** |

### Large 200K Posting Lists & Cold UUID-200K Lookups

| I/O | Dataset | Disk KB | Scan (us) | ns/posting | Advance (us) |
|---|---|---:|---:|---:|---:|
| mmap | Postings-BP128-200K | 218.2 | 448.4 | 2.24 | 42.0 |
| mmap | Postings-Bitset-200K | 68.3 | 220.9 | 1.10 | 14.5 |
| ChunkCache | Postings-BP128-200K | 218.2 | 474.7 | 2.37 | 102.2 |
| ChunkCache | Postings-Bitset-200K | 68.3 | 227.3 | 1.14 | 45.6 |

| I/O | Variant | Disk KB | Cold Hit (us) | Cold Miss (us) |
|---|---|---:|---:|---:|
| mmap | GA | 20,362.7 | 15.18 | 3.94 |
| mmap | **JA uncomp** | 8,306.5 | **4.93** | **0.37** |
| ChunkCache | GA | 20,362.7 | 65.97 | 9.48 |
| ChunkCache | **JA uncomp** | 8,306.5 | **62.97** | **1.43** |
