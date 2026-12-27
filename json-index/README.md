# Cassandra 5.0 JSON index architecture and file formats

Cassandra can index every field in a JSON document stored in a regular `text` column. One index supports field filters, sorting and optional ranked text search.

Each SSTable has six index files, or nine when text search is enabled. Adding fields to a document does not increase the file count. Active memtables keep their own indexes in memory.

The table must use `Murmur3Partitioner` and cannot have static columns.

[Follow a write or query and explore the file layouts](https://jeremiahdjordan.github.io/ai-review-guides/json-index/).

## How the index works

```mermaid
flowchart LR
  subgraph Write["Writes"]
    CQL["Write a JSON document"]
    SHRED["Extract indexed fields and words"]
    MEM["Update the in-memory index"]
  end

  subgraph Disk["SSTable files"]
    MERGE["Merge existing index entries"]
    FILES["Write six index files, plus three for text search"]
    IO["Fetch and verify index pages"]
  end

  subgraph Query["Queries"]
    PLAN["Choose filters and sort order"]
    EXEC["Find and rank matching rows"]
    VEC["Search the vector index"]
    VER["Check the current table row"]
  end

  CQL --> SHRED --> MEM --> MERGE --> FILES --> IO --> EXEC --> VER
  PLAN --> EXEC
  EXEC --> VEC --> VER
  MEM -. "Search active memtables" .-> VER
```

## File names and rebuilds

JSON index files follow SAI's naming convention:

```text
<sstable>-SAI+<version>+<generation>+<index>+<component>.db
```

The filename uses the keyspace's SAI version, `ga` or `ja`. The JSON index records its own format version (`SegmentHead.VERSION = 1`, `TextFormat.VERSION = 1`) in `JsonMeta.db`, so ordinary SAI indexes can coexist with it on the same table. Multi-byte fields in JSON index files use little-endian byte order, while sort keys in `Keys.db` use unsigned big-endian order.

Flushes and compactions create generation `1`. Each rebuild uses a higher generation (`2, 3, ...`) so readers can finish using the old files without confusing them with the new ones. Cassandra writes `ColumnComplete.db` last. It contains a digest of the index definition, excluding the query-only options `sort_paths` and `vector_column`.

| Component | File | Integrity check | Contents |
|---|---|---|---|
| `JSON_META` | `JsonMeta.db` | 24-byte header CRC32 + self-checked checksum pages + footer CRC32 | Segment settings, page checksums and lookup tables for keys, rows and text. |
| `JSON_KEYS` | `Keys.db` | 4 KiB page checksums + footer CRC32 | Sorted JSON paths and typed values, with references to matching rows. Only the keys may be compressed. |
| `JSON_ROWS` | `Rows.db` | 4 KiB page checksums + footer CRC32 | Longer lists of matching row IDs in 256-byte blocks, the shared document list and optional ranks for sparse paths. |
| `JSON_RANKS` | `Ranks.db` | 4 KiB page checksums + footer CRC32 | Per-row sort ranks for common paths and pointers back to the corresponding values in `Keys.db`. |
| `JSON_ROW_KEYS` | `RowKeys.db` | Inline `CRC32 ^ (offset / 4096)` per 4 KiB page + footer CRC32 | Cassandra primary keys, write timestamps, document hashes and optional partition deletions. |
| `JSON_TEXT_WORDS` | `TextWords.db` | 4 KiB page checksums + Lucene footer | Searchable words, grouped into blocks of 128–254 terms. |
| `JSON_TEXT_ROWS` | `TextRows.db` | 4 KiB page checksums + Lucene footer | Matching rows, word frequencies and score bounds that let the scorer skip blocks. |
| `JSON_TEXT_LENGTHS` | `TextLengths.db` | 4 KiB page checksums + Lucene footer | One byte per indexed field length, used to calculate relevance scores. |
| `COLUMN_COMPLETION_MARKER` | `ColumnComplete.db` | `IndexDefinitionDigest` | Written last to mark a completed build and identify the index definition it used. |

## On-disk file layouts

### How field values sort

```text
+-----------+--------------------+------+--------+----------+---------------------------+
| Scope 1 B | Escaped UTF-8 Path | 0xFF | Kind   | Type Tag | Order-Preserving Payload  |
| 0=DOC     | e.g. "user.age"    | End  | 0=GRAM | 0x10..48 | String <=128B / Numbers / |
| 1=MEMBER  |                    | Path | 1=VAL  | (or 0x60 | 8B SHA-256 elem hash /    |
|           |                    |      | 2=ELEM | /0x61)   | Bool (1B) / Date (8B BE)  |
+-----------+--------------------+------+--------+----------+---------------------------+
```

Integers and floating-point values sort together under the same type tag (`0x20`). At magnitudes of `2^53` and above, adjacent integers can round to the same 64-bit IEEE-754 double. For those integers, the index rounds down and appends the original integer in eight sortable bytes so their exact order is preserved.

Reference encoding: 8 big-endian bytes of `NumericUtils.doubleToSortableLong(floorToDouble(canonical)) ^ Long.MIN_VALUE`, plus `value ^ Long.MIN_VALUE` when `|n| >= 2^53`. Numbers that cannot be represented use `0xFFFFFFFFFFFFFFFF` and sort after finite numbers.

### Metadata and page checksums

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

`JsonMeta.db` collects the segment header, page checksums and small lookup tables in one file so Cassandra can open a segment without making a separate network request for each table. The checksum pages come before the data they protect, and each checksum page carries its own checksum mixed with its page index so verifying a page never depends on reading that page again.

### Why range queries can skip key decompression

```text
Compressed chunk (packed back-to-back, no separate chunk table):
+--------------+------------------+------------------+-----------------------+------------------+------------------+
| storedLen    | BlockHeader      | storedKeysLen    | Prefix-Compressed     | BlockRows (RAW)  | Others (RAW)     |
| 4 B LE int   | 5 unsigned vints | unsigned vint    | Keys (LZ4/Zstd or raw)| entries*rowBytes | inline / RowList |
+--------------+------------------+------------------+-----------------------+------------------+------------------+
                                                     |<-- unzipped lazily -->| |<--- NEVER compressed (range OK) -->|
```

A range query inspects keys only on the boundary blocks at the start and end of the range. For blocks entirely inside the range, every key already matches, so Cassandra reads the row references directly without decompressing the keys.

- Compression (LZ4 or Zstd) applies only to the keys section. If it saves less than 12.5%, keys are stored raw (`storedKeysLen == keysLength`).
- Each `BlockRows` slot stores either a single row ID (`< rowCount`) or an offset into `Others` (`>= rowCount`).
- Inside `Others`, lists of 2–16 rows are stored inline as delta-encoded row IDs. Lists longer than 16 rows point to `Rows.db` and carry up to 64 inline bookmarks (plus an 8-byte additive hash sum above 1,024 rows). Lists matching every row or every document reuse the shared document list.

### Finding matching rows and sorting them

```text
Rows.db 256-byte block (final block trimmed to payload):
+---------------+--------------+-----------+---------------------------------------+-------------------------------+
| firstRow (4B) | gapCount(2B) | bits (1B) | Bit-packed (row[i]-row[i-1]-1) deltas | Optional (gapCount+1) ranks   |
+---------------+--------------+-----------+---------------------------------------+-------------------------------+
|<--------- 7-byte header ---------------->| |<-------- up to 1,992 bits (LE) ------------------------------------>|
```

Each 256-byte block in `Rows.db` stores its first row ID and bit-packed gaps between subsequent IDs. Bookmarks stored in `Keys.db` (one every 64 blocks, up to 64) let Cassandra estimate the target block and double the search distance until it brackets the match without a separate skip-list file.

A **rank** is a value's position in the sorted list of distinct values for a path. Sparse paths (present in at most half the rows) store ranks beside each row ID inside `Rows.db`. Common paths (present in more than half the rows with more than one value) write a compact per-row rank column into `Ranks.db` (up to 56 bits per entry) along with block offsets into `Keys.db` every 128 ranks, allowing Cassandra to sort filtered matches without reading every original value.

### Finding the Cassandra primary key

`RowKeys.db` maps each internal row ID back to its Cassandra primary key, write timestamp and six-byte document hash. Pages start on 4 KiB boundaries and carry a 26-byte header containing their own `CRC32 ^ (offset / 4096)` checksum. Clustered tables add a partition directory (with optional deletion timestamps) and prefix-compressed clustering keys that restart in full every 16 rows.

For range bounds and token lookups, `WholeKey` encodes `[token ^ Long.MIN_VALUE (8 B BE)][escaped PK: 0x00 -> 0x00 0x01][0x00 0x00][clustering]`. Normally Cassandra finds a page from the 16-byte-per-page `PagesOfRowKeys` directory in `JsonMeta.db`. It writes an optional `WholeKeys` trie only when a single token spans more than two pages, avoiding linear page scans across very large partitions.

## How ranked text search works

Cassandra records which documents contain each word, how often it occurs and the length of the indexed field. BM25 uses these values to score each match.

The search checks memory first, then fetches missing word data across SSTables together. It keeps a shared cutoff for the best results found so far.

With windowed search enabled, Cassandra scores up to 4,096 rows at a time. It skips blocks whose maximum possible score cannot beat the cutoff.

The number of rows that pass the JSON filter determines when Cassandra applies it.

- **At most 1 in 64 rows.** Score matching rows directly.
- **More than 1 in 64 and at most 1 in 3.** Mark matching rows before scoring the window.
- **More than 1 in 3.** Apply the filter after scoring.

### Scoring details

- **Windowed scorer flag:** `cassandra.index.json.search_in_windows` enables the 4,096-row window scorer (`WindowScorer`).
- **Word file codecs:** Currently uses Lucene90 codecs directly (`Lucene90PostingsFormat(128, 254)` for term blocks and 128-document posting lists with multi-level score bounds, and `Lucene90NormsFormat` storing 1-byte `SmallFloat.intToByte4` field lengths) read through Cassandra's own file handles and page checksums. A future unified `JA` layout can share page-aligned framing via `SegmentHead.textVersion`.
- **Fast-path thresholds:** Reads field lengths in 512-byte slices (`PathLengths`), buckets short lists of at most 128 matching rows (`ShortLists`), and precomputes `[freq < 8][256 norms]` score tables for words appearing in at least 16,384 documents.

## Query planning, clustered tables and vector search

### Choosing filters

Conditions requiring at most 16 lookups always use the index. For costlier conditions such as long `$in` lists or broad ranges, Cassandra estimates match counts on the largest SSTable segment or memtable shard and compares index lookup cost against base-row read cost both with and without cached data. If reading rows looks cheaper under both models, Cassandra defers the expensive condition and caps how many base rows it will read. If that limit runs out before the page fills, it switches to applying every index condition and resumes after the last returned key.

### Queries on clustered tables

Tables with clustering columns must enable `cassandra.index.json.named_partitions`. Every query must specify all partition-key columns with `=` or `IN` (disallowing `$id`, clustering slices, `DISTINCT`, `GROUP BY` and `PER PARTITION LIMIT`).

### Combining JSON and vector search

A `$vector` sort combines matches from the JSON index with results from a separate vector index (up to `LIMIT 1000`). Cassandra joins results by primary key because the JSON document and its vector can live in different SSTables. Multi-partition queries run per-partition vector searches in parallel (`NearestInPartitions`).

| Strategy | When Cassandra picks it |
|---|---|
| **Exact distance** | Filtered matches are at most `max(1000, 10 * limit)`. |
| **Filter first, then ANN** | Expected matches fit within `maxFilterThenSortKeys()` and `sqrt(8 * window * docs)`. |
| **ANN first, then filter** | Large match sets. Switches to filtering first if rejected candidates exceed `4x` (`MAX_EXCESS`). |

## Compaction and failure handling

- **Does compaction parse every document again?** No. Compaction checks each surviving document's primary key, write timestamp and six-byte document hash against open input segments. Matching entries are merged in one streaming pass into all non-overlapping output SSTables (folding spilled temporary parts at `256`). Word postings merge without re-analyzing the text.
- **Can the index run on remote storage?** Yes. Every file opens through `StorageProvider`, works over `ChunkCache` without `mmap` and never mutates in place. Opening a segment uses file lengths recorded in `SegmentHead` to skip per-file length requests, and nearby cold reads within 32 KiB are combined alongside their checksum pages.
- **What happens when a checksum fails?** Cassandra verifies every 4 KiB page before admitting it to `ChunkCache`. On a mismatch, it retries once directly from storage. If the retry passes, the verified page enters the cache and the query continues. If the retry fails, Cassandra reports the file as damaged; nodes that build indexes schedule a rebuild under a higher generation, while other nodes fail only affected reads. Memory-mapped reads verify each page on first touch using a 1-bit-per-page bitmap.
- **How does Cassandra handle invalid file lengths?** Readers check stored lengths, offsets and bit counts against file bounds before allocating buffers (`SegmentHead` <= 16 MiB, `KeyBlockChunk` <= `maxChunkLength`, `RowKeysPage` aligned to 4 KiB and <= `maxPageBytes`, `RowList` `bits < 32` and <= 2,048 bits per block). Unknown future format versions are refused without marking files corrupt.
- **What happens to queries during a rebuild?** Queries hold a reference-counted snapshot of open SSTable segments. Rebuilds write new files under a higher generation and make them available together once complete. Active queries finish on the previous files before those files are deleted.

Server logs identify the damaged file and offset. CQL errors omit filenames and storage paths.
