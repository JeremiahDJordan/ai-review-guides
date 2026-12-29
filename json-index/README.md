# Cassandra JSON index: architecture and file formats

Read it as a web page, with diagrams and byte layouts to click through:
<https://jeremiahdjordan.github.io/ai-review-guides/json-index/>

This page describes the code of commit
[`3e7f5f648f8`](https://github.com/JeremiahDJordan/cassandra/commit/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83) of 28 December 2026,
on the public branch [`json-search`](https://github.com/JeremiahDJordan/cassandra/tree/json-search). Page updated on 29 December
2026. [What changed since the last update](#changes-since-the-last-update) is at the end.

## Use the index

**You want to use the index, not read its design? Go to the
[user guide for JSON search](https://jeremiahdjordan.github.io/json-search-examples/).** It has filters, sorting, text and vector
search, with examples to copy.

You store a JSON document in a `text` column and create one index on that column. Then you can filter and sort by the fields of
the documents, including a field that only a later document has. A query is a small JSON object inside `expr()`.

```cql
CREATE TABLE books (id int PRIMARY KEY, doc text);
CREATE CUSTOM INDEX by_book ON books (doc)
USING 'org.apache.cassandra.index.sai.json.JsonIndex';

INSERT INTO books (id, doc) VALUES (1, '{"title":"River Trails","price":12,"tags":["walk","river"]}');

SELECT id FROM books
WHERE expr(by_book, '{"filter":{"tags":"river","price":{"$lt":20}}}');
```

## How the index works

The index covers one regular `text` column. The table must use `Murmur3Partitioner` and can't have static columns. Each SSTable
has one segment of the index, and each memtable has an index in memory. The number of JSON paths doesn't change the number of
files.

- **Writes.** Cassandra normally takes the values and words out of a document before it locks the memtable shard. Then it updates the row
  and the index in memory together.
- **Flushes and compactions.** The entries of the old segments are merged into the new ones. A document is parsed again only if no
  input has its entries.
- **Queries.** A query searches the memtables and the segments of the SSTables that can have its rows, and tests each row that it finds against the current
  row of the table.

```mermaid
flowchart LR
  subgraph Write["Writes"]
    CQL["Write a JSON document"]
    SHRED["Take out values and words"]
    MEM["Update the index in memory"]
  end

  subgraph Disk["SSTable files"]
    MERGE["Merge index entries"]
    FILES["Write six files, or nine with words"]
    IO["Read and check pages"]
  end

  subgraph Query["Queries"]
    PLAN["Choose conditions and order"]
    EXEC["Find and order rows"]
    VEC["Search the vector index"]
    VER["Test the current row"]
  end

  CQL --> SHRED --> MEM --> MERGE --> FILES --> IO --> EXEC --> VER
  PLAN --> EXEC
  EXEC --> VEC --> VER
  MEM -. "Search memtables" .-> EXEC
```

## Files of a segment

```text
<sstable>-SAI+<version>+<generation>+<index>+<component>.db
```

The version in the name is the one that SAI uses for new indexes of the keyspace. The JSON index has a format version of its own
in `JsonMeta.db`. Flushes and compactions write generation 1, and each rebuild uses a higher one. So queries can finish with the old
files.

| Component | File | Check of the whole file | Contents |
|---|---|---|---|
| `JSON_META` | `JsonMeta.db` | CRC32 at its end | The head of the segment, the page checksums of all files and the small lookup tables |
| `JSON_KEYS` | `Keys.db` | CRC32 at its end | Sorted paths and typed values, with references to the matching rows |
| `JSON_ROWS` | `Rows.db` | CRC32 at its end | The longer lists of rows, the list of all documents, and ranks beside the rows of rarer paths |
| `JSON_RANKS` | `Ranks.db` | CRC32 at its end | For common paths the rank of each row, and the places from which a rank leads back to its value |
| `JSON_ROW_KEYS` | `RowKeys.db` | CRC32 at its end | The primary key of each row, the write time and a six-byte hash of its document, and deletions |
| `JSON_TEXT_WORDS` | `TextWords.db` | CRC32 in `text.meta` | The words, up to 128 in a block, with the rows of rarer words |
| `JSON_TEXT_ROWS` | `TextRows.db` | CRC32 in `text.meta` | The rows of the other words, how often a row has the word, and score limits to skip blocks |
| `JSON_TEXT_LENGTHS` | `TextLengths.db` | CRC32 in `text.meta` | The lengths of the texts, one byte for each |
| `COLUMN_COMPLETION_MARKER` | `ColumnComplete.db` | | A digest of the index definition without `vector_column`. Written last. A segment without it isn't used |

The three text files exist only with the option `text_paths`. The pages of 4 KiB of all files with data have a CRC32 in
`JsonMeta.db`. The head and the pages of checksums there have one of their own.

### Keys of the values

```text
+-----------+--------------------+------+--------+----------+---------------------------+
| Scope 1 B | Escaped UTF-8 path | 0xFF | Kind   | Type tag | Value, sortable           |
| 0=document| e.g. "user.age"    | End  | 0=GRAM | 0x18..48 | String (up to 128 B),     |
| 1=member  |                    | of   | 1=VALUE| (0x60 or | number, boolean (1 B),    |
|           |                    | path | 2=ELEM.| 0x61 for | date (8 B), or hash of an |
|           |                    |      | ...    | elements)| array or object (8 B)     |
+-----------+--------------------+------+--------+----------+---------------------------+
```

The other kinds are `LENGTH` (3), `EMPTY` (4), `PATH` (5) and `MISSING` (6). Not all kinds have a value. Only an array or object
that is an element of another array has a hash. All entries of a path are together, and its values are in
the order in which a sort has them: null, numbers, strings, objects, arrays, booleans, dates.

Integers and decimal numbers have the same tag and sort together. The value is eight bytes of a `double` that sort like the number.
From `2^53` on, integers beside each other can have the same `double`. For these the key has the largest `double` that isn't above the
integer, and then the integer itself.

### JsonMeta.db

```text
+--------------------+-------------------+-----------+-----------------+-----------+-------------+--------+
| SegmentHead        | PageChecksums     | text.meta | PagesOfRowKeys, | text.tree | Trie of the | Footer |
| "JSIX", 24 B, body | N x 4,096 B       | (words)   | WholeKeys trie  | (words)   | key blocks  | 16 B   |
+--------------------+-------------------+-----------+-----------------+-----------+-------------+--------+

One page of checksums:
+------------------------------------------------------------+------------------------------------+
| 1,023 x CRC32 (4 B), each of one page                      | CRC32 of these and the page number |
| later pages of JsonMeta.db, then Keys, Rows, Ranks,        |                                    |
| RowKeys, TextRows, TextWords, TextLengths                  |                                    |
+------------------------------------------------------------+------------------------------------+
```

Each part but the footer starts on a page of 4 KiB. The head has what Cassandra needs to open the segment, also the lengths of the
other files. The checksums come before the other parts, so a page never needs a checksum from itself or from a later page.

### Keys.db

```text
Compressed block:
+-----------+--------------+---------------+------------------+----------------------+-------------------+
| Length    | Header       | Stored length | Keys             | One number for       | Rows of the other |
| 4 B       | 5 vints      | of the keys   | (compressed)     | each key             | keys              |
+-----------+--------------+---------------+------------------+----------------------+-------------------+
                                                              |<------------ never compressed ---------->|
```

A query for a range of values needs the keys only where the range starts and ends. In the blocks between, every key matches, so
Cassandra takes the row references and leaves the keys compressed. Compression is off unless the index has the option.

- The number of a key is the only row that has it, or a place in the last part of the block.
- 2 to 16 rows are stored there. For more rows there is the place of a list in `Rows.db`, with up to 64 bookmarks.
- A key that all documents have needs no list, because the list of all documents is there once.

### Rows.db and Ranks.db

```text
Block of 256 bytes (the last one of a list can be shorter):
+---------------+--------------+-----------+----------------------------------+----------------------------+
| First row 4 B | Gaps 2 B     | Bits 1 B  | Gaps between the rows, packed    | Ranks of the rows, packed  |
+---------------+--------------+-----------+----------------------------------+----------------------------+
```

A **rank** is the position of a value among the different values of a path. If a path has several values, and more than 16 rows and
more than half of all rows have it, `Ranks.db` has the rank of each row. For a rarer path with more than 16 rows, the ranks are beside the rows in
`Rows.db`. So Cassandra can sort matching rows without reading their values. For the first value and every 128th after it, `Ranks.db` has the block of
`Keys.db` where it is.

### RowKeys.db

Pages of 4,096 bytes with a header of 22 bytes: length, first row, number of rows and partitions, the smallest write time, how many
bytes the differences of the write times have, and flags. After it come the rows and then the keys. In a table with clustering
columns each partition is there once in a page, and each clustering leaves out what it shares with the one before. Every 16th is
whole. A page with a very long key is longer, by whole pages.

`PagesOfRowKeys` in `JsonMeta.db` has 16 bytes for each page: its first row, its place and its first token. If more than two pages
can have the rows of a token, the trie `WholeKeys` leads to the page of a row.

### Text files

The words of all text paths are together, each with the number of its path in front. The blocks of words and the lists of rows are
formats of SAI's own code. No file has a format of Lucene. The analyzers that cut a text into words come from there, and
so does the way to write a length in one byte.

- **`TextWords.db`**: blocks of up to 128 words and about 4 KiB. For a word in one row the block has the row. A list of up to 128
  rows and 256 bytes is in the block too. For a longer one there is its place in `TextRows.db`.
- **`TextRows.db`**: blocks of 128 rows with packed gaps and frequencies. If there are two or more, a table behind them has the
  last row, the place and up to three pairs of frequency and length for each block. No row of the block gets a higher score from the
  word than these pairs allow.
- **`TextLengths.db`**: one byte for each text, exact up to 40 words and rounded down above. If all texts of a path are equally
  long, their length can be in `text.meta` alone.
- **`text.tree`** in `JsonMeta.db`: a trie that leads from a word to its block.
- **`text.meta`** in `JsonMeta.db`: the number of texts and the sum of their lengths by path, a hash of the paths and index analyzers, and
  the CRC32 of each text file.

## Ranked text search

A search with `$search` gives each matching text a score with BM25. In a segment on disk, Cassandra normally goes through windows of up to
4,096 rows and skips blocks that can't have a row that is good enough. The memtables come first, so that the cutoff is high early.

- **The filter leads** if it is cheap: to go through its rows must cost at most 1/64 of the rows of the segment, and at most the rows
  divided by the number of words that are looked for. Then only the rows of the filter get a score, and there are no windows.
- **The filter goes first** if that costs at most a third of the rows, and no more than there are rows with the words. Its rows are
  marked before the scores are computed.
- **The filter goes last** in the other cases. Only rows with a good score are tested.

## Which conditions use the index

A condition for which the index needs at most 16 lookups is always looked up. For one that needs more, such as a long `$in` list, the planner
estimates how many rows match, from the segment or memtable shard with the most rows. It compares the cost of the lookups with that of reading
these rows, as if all pages were in memory and as if none were. If reading rows is cheaper in both cases, the condition is left to the
rows, but only for a limited number of them. If that is used up before the page is full, Cassandra looks up all conditions and goes on
after the last row that it has read.

## Tables with clustering columns

Each row has its own document. Such a table needs the setting `-Dcassandra.index.json.named_partitions=true` on every node, which is
off by default. Every query with the JSON index then has to name its partitions, with `=` or `IN` for each column of the partition key.

## Vector search

The vectors are in a column of their own with an ordinary SAI index. The filter goes into `expr()` and the vector into `ORDER BY`:

```cql
ALTER TABLE books ADD embedding vector<float, 3>;
CREATE CUSTOM INDEX by_embedding ON books (embedding) USING 'StorageAttachedIndex';

SELECT id, doc FROM books WHERE expr(by_book, ?)
ORDER BY embedding ANN OF ? LIMIT 10;
```

A driver can also bind the number of candidates, with `WITH ann_options = {'rerank_k': ?}` after the `LIMIT`.

The expression can also have the vector itself, as `"sort": {"$vector": …}`. Both forms run the same search. A vector query needs a
`LIMIT` of 1 to 1,000 and returns one page. The document and the vector of a row can be in different SSTables, so Cassandra joins the
results of the two indexes by primary key.

| Keys that match the filter, by an estimate | What Cassandra does |
|---|---|
| Up to `max(1000, 10 x LIMIT)` | Lists them and compares their vectors |
| Up to `sqrt(8 x window x documents)`, but no more than `maxFilterThenSortKeys()` | Lists them and searches the vector index only among them |
| More | Searches the vector index and tests the candidates. After more than four times as many as expected, and at least 4,000, it tries once more to list the keys |

The window is 8 x `LIMIT`, at least 150 and at most 1,000, or the number in `rerank_k` or `candidates`, which partitions share that are searched
one by one. A search without the filter
asks for more if the filter keeps few rows.

A node searches the segments of the vector index one after the other. For compressed vectors, the segments with the same compression
share a cutoff. It comes from the best approximate scores found so far, so a later segment has fewer full vectors to compare. The
cutoff is an approximation, and `cassandra.sai.rerank_floor=false` turns it off. Segments with fused graphs don't use it.

## Checks and failures

- **When are pages checked?** Before a search uses them. A page of a memory-mapped file is compared at its first use. A page that is
  read through the chunk cache is compared before it goes into the cache, and read once more if its checksum doesn't match.
- **What happens to a damaged file?** The node writes its name to the log and normally builds the segment again in the
  background. Queries go on if enough other replicas have a sound index for the consistency level. Some queries can fail until the
  coordinators know of the damage. The error that a client gets doesn't name the file.
- **What if a compaction meets a damaged index?** It goes on and parses the documents whose entries it can't use. If the
  merge can't be finished, the segments of the new SSTables are built from their documents.
- **What happens to queries during a rebuild?** They finish with the files they started with. These files stay until then, so leave
  room for both.

## Changes since the last update

The last update described commit [`92c1194d4bc`](https://github.com/JeremiahDJordan/cassandra/commit/92c1194d4bc1b92e282a5241c88219b2097ca7f4).
This one describes [`3e7f5f648f8`](https://github.com/JeremiahDJordan/cassandra/commit/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83)
([all changes](https://github.com/JeremiahDJordan/cassandra/compare/92c1194d4bc1b92e282a5241c88219b2097ca7f4...3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83),
[NEWS.txt](https://github.com/JeremiahDJordan/cassandra/blob/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83/NEWS.txt)). The file formats of the JSON index are the same in both.

| Change | What it means | Code |
|---|---|---|
| Bound ANN options | A `SELECT` can have bind markers for `rerank_k` (int) and `use_pruning` (boolean) in `WITH ann_options`. An unset value leaves the option out, and null is refused. A query on a JSON index takes `rerank_k` but not `use_pruning` | [`9f942183889`](https://github.com/JeremiahDJordan/cassandra/commit/9f942183889a0eed9063bcd266e3fd8cbfa249ef), [`SelectOptions`](https://github.com/JeremiahDJordan/cassandra/blob/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83/src/java/org/apache/cassandra/cql3/statements/SelectOptions.java) |
| Size of a sorted page | A page of a sorted query stops when its rows pass `page_weight_fail_threshold`, as in other queries. The next page goes on from there. A vector query, a query without pages or one with a `LIMIT` below the page size returns fewer rows then | [`SortedQueryPager`](https://github.com/JeremiahDJordan/cassandra/blob/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83/src/java/org/apache/cassandra/index/json/search/SortedQueryPager.java) |
| Long words | Words of more than 1,024 bytes still aren't indexed. A write with such a word now returns a warning | [`TextPaths`](https://github.com/JeremiahDJordan/cassandra/blob/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83/src/java/org/apache/cassandra/index/json/text/TextPaths.java), [`JsonIndex`](https://github.com/JeremiahDJordan/cassandra/blob/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83/src/java/org/apache/cassandra/index/sai/json/JsonIndex.java) |
| Number of indexes | JSON indexes count together with SAI indexes for `sai_indexes_per_table` and `sai_indexes_total` | [NEWS.txt](https://github.com/JeremiahDJordan/cassandra/blob/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83/NEWS.txt) |
| Import | A `nodetool import` that requires index files also checks those of JSON indexes | [`JsonIndexGroup`](https://github.com/JeremiahDJordan/cassandra/blob/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83/src/java/org/apache/cassandra/index/sai/json/JsonIndexGroup.java), [`JsonComponents`](https://github.com/JeremiahDJordan/cassandra/blob/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83/src/java/org/apache/cassandra/index/sai/json/JsonComponents.java) |
| Transaction logs | In the storage compatibility modes `UPGRADING` and `NONE`, the time that a log has for an SSTable leaves out its index files and its table of contents, because an index build can write them later. The other modes keep the old form of the log, so that an earlier version can read it | [`897d6cde8fc`](https://github.com/JeremiahDJordan/cassandra/commit/897d6cde8fc94bfaeb8139a27ff38bf3def57dcc), [`LogRecord`](https://github.com/JeremiahDJordan/cassandra/blob/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83/src/java/org/apache/cassandra/db/lifecycle/LogRecord.java) |

**Going back to an earlier 5.0 release:** if a node stopped during a compaction in `UPGRADING` or `NONE`, that release can refuse to
start with the logs it finds. Stop the node and look for files named `*_txn_*.log` in its data directories. If there are any, run
`sstableutil --cleanup <keyspace> <table>` of this version first.

**New on this page, but not new in the code:** the cutoff that vector segments share
([`cefe20695bb`](https://github.com/JeremiahDJordan/cassandra/commit/cefe20695bbc2ce8d1928748bb4c25fc11a202a3), [`RerankFloor`](https://github.com/JeremiahDJordan/cassandra/blob/3e7f5f648f882c9e3b45b1a11ffe4a16d3f30c83/src/java/org/apache/cassandra/index/sai/disk/vector/RerankFloor.java)).
