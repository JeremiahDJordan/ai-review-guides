# Cassandra 5.0 JSON Index: Architecture & On-Disk File Format

Interactive HTML architecture and byte-level format guide:
<https://jeremiahdjordan.github.io/ai-review-guides/json-index/>

Grounded in the Cassandra 5.0 JSON index architecture (`SegmentHead` v1 / `TextFormat` v1, `WindowScorer`, `PageChecksums`, `CheckedChunkReader`, `ComponentsContext`).

## Executive Overview

A Cassandra 5.0 JSON index indexes all paths of JSON documents stored in a regular `text` column on tables using `Murmur3Partitioner` and no static columns. Each SSTable holds a fixed set of immutable component files (6 files without analyzed text, 9 files with `text_paths`) regardless of how many distinct JSON paths documents contain, while each live memtable maintains sharded in-memory segments (`MemtableDocuments`).

```mermaid
flowchart LR
  subgraph Write["Write & Shredding"]
    CQL["CQL Write (JSON text)<br/>DocumentValidator"]
    SHRED["PreparedDocument (lock-free)<br/>DocumentKeys + TextPaths + 6B hash"]
    MEM["MemtableDocuments (Sharded)<br/>MemorySegment + MemtableTexts"]
  end

  subgraph Disk["Immutable SSTable Segments (StorageProvider)"]
    MERGE["OperationSegments + SegmentMerge<br/>Loser tree + SegmentTextMerge"]
    FILES["SAI+<ver>+<gen>+<idx>+<comp>.db<br/>JsonMeta, Keys, Rows, Ranks, RowKeys<br/>(+ TextWords, TextRows, TextLengths)<br/>+ ColumnComplete (IndexDefinitionDigest)"]
    IO["CheckedChunkReader / CheckedMmapRebufferer<br/>ChunkCache + Prefetches (32 KiB gap)"]
  end

  subgraph Query["Planning & Search"]
    PLAN["JsonExpression + ConditionChoice<br/>Warm/Cold cost model + read budget"]
    EXEC["JsonIndexSearcher / SortedSearch<br/>WindowScorer (4,096-row windows)"]
    VEC["Sibling Vector SAI ($vector)<br/>VectorEntries / NearestInPartitions"]
    VER["Base-Row Read & Verification<br/>SSTableSegments.Snapshot"]
  end

  CQL --> SHRED --> MEM --> MERGE --> FILES --> IO --> EXEC --> VER
  PLAN --> EXEC
  EXEC --> VEC --> VER
  MEM -. "Live memtable merge" .-> VER
```

## Component File Map & Immutable Build IDs

JSON index files reuse SAI component naming via `ComponentsContext` (`<sstable>-SAI+<version>+<generation>+<index>+<component>.db`, little-endian). Flushes and compactions write generation `1` (`FIRST_GENERATION = 1`). Rebuilds allocate strictly higher generations (`2, 3, ...`) so open readers and `ChunkCache` entries never collide with new builds. Because the index uses `Version.current(keyspace)` in SAI filenames and keeps its own internal version (`SegmentHead.VERSION = 1`) in `JsonMeta.db`, it coexists cleanly beside ordinary `GA` or opt-in `JA` SAI indexes on the same SSTable.

| Component Type | Suffix | Integrity Mechanism | Contents |
|---|---|---|---|
| `JSON_META` | `JsonMeta.db` | 24 B `SegmentHead` CRC32 + `PageChecksums` self-CRC + `SAICodecUtils` footer | Packed 4 KiB page-aligned header, all 4 KiB page checksums, `Blocks` trie, `PagesOfRowKeys`, optional `WholeKeys` trie, and small text metadata (`text.meta`, `text.tmd`, `text.nvm`, `text.tip`). |
| `JSON_KEYS` | `Keys.db` | 4 KiB `PageChecksums` + `SAICodecUtils` footer | Prefix-compressed typed keys (optionally LZ4/Zstd compressed, 4&ndash;32 KiB chunks, 12.5% minimum saving) paired with uncompressed `BlockRows` and `Others`. |
| `JSON_ROWS` | `Rows.db` | 4 KiB `PageChecksums` + `SAICodecUtils` footer | Fixed 256-byte delta-packed `RowList` blocks for keys with >16 rows, shared all-documents list, and optional sparse value ranks. |
| `JSON_RANKS` | `Ranks.db` | 4 KiB `PageChecksums` + `SAICodecUtils` footer | `PackedNumbers` dense per-row rank columns for paths present in >50% of rows, plus rank-interval `Keys.db` block offsets (every 128 ranks). |
| `JSON_ROW_KEYS` | `RowKeys.db` | Inline `CRC32 ^ (offset / 4096)` per 4 KiB page + `SAICodecUtils` footer | Primary keys (tokens, partition keys, optional clusterings and partition deletions), delta timestamps, and 6-byte document hashes. |
| `JSON_TEXT_WORDS` | `TextWords.db` (`text.tim`) | 4 KiB `PageChecksums` + Lucene footer | Lucene90 block-tree dictionary (128&ndash;254 words/block) when `text_paths` is configured. |
| `JSON_TEXT_ROWS` | `TextRows.db` (`text.doc`) | 4 KiB `PageChecksums` + Lucene footer | Lucene90 128-doc posting blocks with term frequencies and multi-level block-max `Impacts`. |
| `JSON_TEXT_LENGTHS` | `TextLengths.db` (`text.nvd`) | 4 KiB `PageChecksums` + Lucene footer | Lucene90 norms encoding 1-byte `SmallFloat.intToByte4` document lengths. |
| `COLUMN_COMPLETION_MARKER` | `ColumnComplete.db` | `IndexDefinitionDigest` | Written last after `JsonMeta.db` passes `FileChecksum#compare` and directory fsync. |

## On-Disk File Layouts

### Typed `SegmentKeys` Key Format (Unsigned Big-Endian Order)

```text
+-----------+--------------------+------+--------+----------+---------------------------+
| Scope 1 B | Escaped UTF-8 Path | 0xFF | Kind   | Type Tag | Order-Preserving Payload  |
| 0=DOC     | e.g. "user.age"    | End  | 0=GRAM | 0x10..48 | String <=128B / Numbers / |
| 1=MEMBER  |                    | Path | 1=VAL  | (or 0x60 | 8B SHA-256 elem hash /    |
|           |                    |      | 2=ELEM | /0x61)   | Bool (1B) / Date (8B BE)  |
+-----------+--------------------+------+--------+----------+---------------------------+
```

Numbers (`0x20`) share one cross-type total order across `Long` and `Double`: 8 big-endian bytes of `sortable(floorToDouble(canonical))`, plus an 8-byte `sortable((long) canonical)` tie-breaker when `|n| >= 2^53`.

### `JsonMeta.db` & `PageChecksums` (4 KiB Page-Aligned)

```text
Offset 0 (4 KiB aligned parts):
+--------------------+-------------------+--------------------+-----------------+----------+-------------+--------+
| SegmentHead        | PageChecksums     | Text Small Parts   | PagesOfRowKeys  | text.tip | Blocks Trie | Footer |
| "JSIX" v1 (24 B) + | N x 4,096 B pages | text.meta/.tmd/.nvm| + opt WholeKeys | (opt)    | (largest)   | 16 B   |
| body + 4 KiB pad   | 1023 CRC + self   | (opt, 4 KiB align) | (4 KiB align)   |          |             | CRC32  |
+--------------------+-------------------+--------------------+-----------------+----------+-------------+--------+

Single 4,096-byte PageChecksums page:
+--------------------------------------------------------------+---------------------------+
| 1,023 x 4-byte LE CRC32 [0..4091]                            | Self-CRC32 [4092..4095]   |
| Order: JsonMeta tail pages, then Keys, Rows, Ranks, Text*    | CRC32([0..4091] || pgIdx) |
+--------------------------------------------------------------+---------------------------+
```

Because `PageChecksums` precedes every part it covers inside `JsonMeta.db` (and covers external files from `JsonMeta.db`), checking a page never depends on itself or any later page.

### `Keys.db` Two-Section Blocks (`KeyBlockWriter` / `KeyBlockChunk`)

```text
Compressed chunk (packed back-to-back, no separate chunk table):
+--------------+------------------+------------------+-----------------------+------------------+------------------+
| storedLen    | BlockHeader      | storedKeysLen    | Prefix-Compressed     | BlockRows (RAW)  | Others (RAW)     |
| 4 B LE int   | 5 unsigned vints | unsigned vint    | Keys (LZ4/Zstd or raw)| entries*rowBytes | inline / RowList |
+--------------+------------------+------------------+-----------------------+------------------+------------------+
                                                     |<-- unzipped lazily -->| |<--- NEVER compressed (range OK) -->|
```

- If compression saves less than 12.5%, `storedKeysLen == keysLength` and keys are stored raw.
- Interior blocks of range scans read `BlockRows` and `Others` via `KeyBlockChunk#readRest()` and `SegmentCursor#rowsOfValues()` without decompressing keys.
- `BlockRows` values `< rowCount` are inline singleton row IDs; values `>= rowCount` point to `Others` (`<= 16` inline delta rows, or external `RowList` offset + length + up to 64 sparse marks + optional 64-bit hash sum for `> 1,024` rows).

### `Rows.db` (`RowList`) & `Ranks.db` (`PackedNumbers`)

```text
Rows.db 256-byte block (final block trimmed to payload):
+---------------+--------------+-----------+---------------------------------------+-------------------------------+
| firstRow (4B) | gapCount(2B) | bits (1B) | Bit-packed (row[i]-row[i-1]-1) deltas | Optional (gapCount+1) ranks   |
+---------------+--------------+-----------+---------------------------------------+-------------------------------+
|<--------- 7-byte header ---------------->| |<-------- up to 1,992 bits (LE) ------------------------------------>|
```

- Sparse marks (1 per 64 blocks, capped at 64) sit inside `Keys.db` `Others`, allowing `RowList#search` to locate blocks via interpolation and exponential search without a separate skip file.
- Dense paths (`pathCount > rowCount / 2`) write per-row ranks into `Ranks.db` (`PackedNumbers`, up to 56 bits/value) alongside a `blocksOfRanks` offset index (1 entry per 128 ranks).

### `RowKeys.db` 4 KiB Self-Checksummed Pages & `WholeKey`

- Every page starts on a 4 KiB boundary with a 26-byte header (`CRC32 ^ (offset / 4096)`, length, `firstRow`, `rows`, `partitions`, `minTimestamp`, `timeBytes`, flags).
- Plain tables pack `[token, deltaTs, 6 B hash, keyEnd]` and raw partition keys. Clustered (named-partition) tables add a partition directory (with optional deletion timestamps) and prefix-compressed clustering keys with full restarts every 16 rows.
- `WholeKey` encodes `[token ^ Long.MIN_VALUE (8 B BE)][PK with 0x00 -> 0x00 0x01][0x00 0x00][clustering]` for unsigned total ordering across SSTable bounds and the optional `WholeKeys` trie (written only when a single token spans more than two pages).

## Ranked Full-Text Search & `WindowScorer`

- Word files currently use Lucene90 codecs (`Lucene90PostingsFormat(128, 254)` and `Lucene90NormsFormat` with 1-byte `SmallFloat.intToByte4` norms) read through `TextInput` over `FileHandle`, `ChunkCache`, and `PageChecksums` (leaving room for an optional future unified `JA` layout versioned by `SegmentHead.textVersion`).
- `WordsAhead` tries a zero-overhead warm read first (`stopAtMissing(true)`). On `MissingPart`, it probes missing dictionary blocks, skip tables, posting ranges, and norms across all segments and dispatches coalesced `Prefetches`.
- `WindowScorer` (enabled via `cassandra.index.json.search_in_windows`) scores in 4,096-row windows:
  - Partitions words into leading and non-leading using Lucene90 `ImpactsEnum` upper bounds, skipping dead blocks via `passBlocks` with exponential span doubling.
  - Selective filters keeping `<= 1/3` of rows pre-populate an `inFilter` bitset so disallowed rows skip BM25 computation; filters keeping `<= 1/64` switch to row-driven `searchRows`.
  - Precomputes `[8 freq][256 SmallFloat]` score tables for frequent terms (`df >= 16,384`), buffers dense norms in 512-byte `PathLengths` slices, and buckets short terms (`<= 128` docs) into `ShortLists`.

## Query Planning, Named Partitions & Vectors

- **`ConditionChoice`**: keeps cheap conditions (`<= 16` lookups) on the index and evaluates costlier conditions on the largest segment/shard against both warm memory (`MIN_GAIN = 2`) and cold disk (`steps + pages * PAGE_READ`) models. Deferred conditions run under a strict `readsLeft` budget, switching to `lookUpAll()` from the last `RowKey` if exhausted.
- **Named partitions & vectors**: tables with clustering columns require explicit partition restrictions (`=` / `IN`). Sorts by `$vector` join the JSON filter with a sibling SAI JVector column via `VectorEntries`, selecting exact scan (`<= max(1000, 10 * limit)`), filter-then-ANN, or ANN-then-filter (with a `4x` excess fallback), and parallelize multi-partition vector queries via `NearestInPartitions`.

## Compaction, Network Storage & Safety Invariants

1. **Bounded-memory streaming merge**: `OperationSegments` and `SegmentMerge` (prefix-aware loser tree) stream surviving input segments and spilled temporary `ParsedDocuments` parts (folded at `MERGED_PARTS = 256`) into all non-overlapping output SSTable segments in one pass; `SegmentTextMerge` merges word postings without re-analyzing documents.
2. **StorageProvider & zero-mmap reads**: every file opens through `StorageProvider`, never mutates in place, works over `ChunkCache` without `mmap`, and uses `withLengthOverride` to avoid cold length RPCs.
3. **Per-page integrity with one direct retry**: `CheckedChunkReader` validates every loaded 4 KiB page against `PageChecksums` and performs one direct-channel retry before admitting the chunk to `ChunkCache` (catching transient transfers without caching corrupt bytes). Mapped files use `CheckedMmapRebufferer` with an off-heap 1-bit-per-page verification bitmap.
4. **Length validation before allocation**: `SegmentHead`, `KeyBlockChunk`, `RowKeysPage`, and `RowList` validate all stored lengths, offsets, and bit budgets against file bounds before allocating or slicing.
5. **Lock-free snapshots & error hygiene**: `SSTableSegments.Snapshot` holds reference-counted open segments with precomputed overlapping `replacers[]`. Corrupt filenames are logged on the server (`CorruptSSTableException`) and never exposed in CQL client errors.
