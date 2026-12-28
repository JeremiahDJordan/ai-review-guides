# JSON document index: comparison and progress of the prototypes

> **This is an older page.** It was written before the choice between the versions and is no longer kept up to date. The version
> with SAI's own structures goes on, and the Lucene version is paused. For the index as it is now, read
> [JSON index: architecture and file formats](../json-index/README.md).

Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/json-index-prototypes/>

Patterns, typing errors, ranked text and vector search have [a page of their own](../json-index-search/README.md).

Two prototypes of an index attached to the sstables (HCD-740), compared with the engine of the
[existing implementation](https://github.com/eolivelli/cassandra/pull/281), which keeps its index apart from them. AI
agents build and measure them, and other AI models reviewed the comparison. State of 26 December 2026.

## Recommendation

**SAI's own structures, with Zstd.** In the final runs they are as small as Lucene in SAI with a few sort paths, answer queries
beside writes about 2 to 4 times as fast, start faster, and had no failed write. Only they can sort by nearly any path at that
size. **Lucene in SAI is a good second choice** if a few declared sort paths are enough. It is one engine for filters, sorts and
text, with a format that others maintain. A write costs about the same in both. This is for a node
with 10 TB of data and 11 billion documents. The existing design is made for about a billion documents a node.

**The text searches are about level.** In their [second run on x86](../json-index-search/README.md) Lucene in SAI is clearly
faster in 14 of 110 kinds of search and the own structures in 17, without writes. Beside writes the own structures answer 248 to
274 searches a second and Lucene in SAI 188 to 196. The filters that were slow in the first run are corrected. 

**State of 26 December 2026.** Both versions were kept at that time. None was chosen and none was ruled out. The shared search is
developed in one place, in the version with SAI's own structures. A later choice hangs on whether sorts by nearly any path are
needed, on how many writes go on beside the searches, and on the users' own documents.

## The final runs

One run of the final build of each on 25 December, on the same quiet x86 host. The own structures ran with Zstd, and in the two
hours with another split of the memory for writes. Only the lower levels of merges were reached.

| | Lucene in SAI | SAI's own structures |
|---|---|---|
| Queries beside 20,000 writes a second for two hours, in the middle | 7.5 to 11 ms | 2.4 to 6.3 ms |
| The same, 99% of the queries | 22 to 32 ms | 6.4 to 23 ms |
| Queries beside 40,000 writes a second for five minutes, in the middle | 15 to 28 ms | 3.7 to 9.3 ms |
| Writes at 20,000 a second, in the middle and 99% | 0.12 and 0.73 ms | 0.19 and 0.63 ms |
| Writes at 40,000 a second, in the middle and 99% | 0.13 and 30 ms | 0.21 and 6.5 ms |
| CPU of the node per write, 20,000 and 40,000 a second | 221 and 199 µs | 208 and 209 µs |
| First answer after a start with empty caches | 22 s | 3.7 s |

What isn't good in the own structures: a page of two conditions that many rows match takes 39 to 41 ms of CPU against 22, and all rows of a wide range
2.6 to 2.8 times as much. What isn't good in Lucene in SAI: after a restart the first
two pages of a queue fail at 10 s if no query had met its million finished items (0.26 to 0.28 s in the own structures since a
correction), 8 of some 170 million
writes failed and were sent again, and a full node would compare checksums for about 25 minutes before queries work, computed.

The five checks are answered.

1. The largest merges on a full node. Passed for both. 163 million rows took Lucene in SAI 26 minutes on two threads
   and the own structures 16 on one, with 135 allowed.
2. Cold lookups of both on x86 under one mix of queries. Answered, and mixed. Neither holds every limit. With Zstd
   the own structures are dearer for rare values, cheaper for narrow ranges and far cheaper for the first page of a wide range. Lucene in SAI is cheaper for
   all rows of wide ranges, far cheaper on one path and with about half the reads on eight.
3. Ranked text, with a small Lucene segment for the analyzed paths only. It works on its own beside either prototype. A
   search ends with an error at a limit, because two really frequent words take about 11 s of CPU on a node of 10 billion rows,
   computed in a straight line.
4. Memory before a flush. Answered, it needs a setting. A node flushes 1.9 times as often as without an index, and 1.2
   times with a setting that takes 3.5 GB more outside the heap.
5. Ranges and two frequent values in the own structures. Answered. Held for frequent values, over the limit for some ranges.

Against the own structures speak two engines, because ranked text takes a small Lucene segment beside them, a format that only we
have, dearer lookups in some mixes, more memory before a flush, and damage that isn't noticed everywhere. CPU alone doesn't
justify them. The proposal allowed an own format at up to two thirds of Lucene's cores, and they need 56 to 61% at 50 paths and
about 68 to 73% at 200, without text, computed.

| 50 paths, a node with 10 TB of data | Lucene in SAI | SAI's own structures | Existing engine |
|---|---|---|---|
| Sort on any path without declaring it | no | yes | no |
| CPU per document over its life, limit 850 µs | 163 to 175 µs, with sort columns for three paths | 91 µs, 99 with Zstd, with a column for nearly every path | 293 µs, about 360 with the splits of its shards |
| Index on disk, sorts on three declared paths | about 4.7 TB | about 6.6 TB, 4.5 with Zstd | 20 TB, 15 with strings cut, also without a column for each path about 10 |
| Index on disk, sorts on nearly any path | about 12.4 TB | about 6.6 TB, 4.5 with Zstd | not measured |
| Index kept in memory outside the heap | about 9 GB in the recommended layout | for each path in use 0.7 GB with unique ids, up to 6.2 with long texts | not measured |
| Memory before a flush, per document | 0.5 to 0.6 KB as files; real memory not measured | 2.1 KB of real memory, 7.1 at 200 paths | not measured |
| Segments | 160 | 160 | 6,000 to 13,000 |
| Ranked text | one engine | a second engine, a small Lucene segment beside them | in its design |

- CPU per document comes from a quiet x86 host, with the same contents and the same sum for both prototypes. Most other
  measurements come from an arm64 virtual machine shared with other work.
- Inside Cassandra both prototypes filter and sort on one node and over two of three replicas, and the random comparison
  on the final code shows no difference in either. Both use the same coordinator.
- The format of the own structures got smaller. Rare paths no longer have empty places in sort columns. 2 million GitHub
  events take 824 bytes a document instead of 1,677, and 600 with optional Zstd. The generated orders take 600 instead of
  641, and 410 with Zstd. Lucene in SAI takes 592 and 425 with three sort paths. Zstd costs 0.7 to 2 µs a document in each
  merge, and more reads and CPU for some lookups. All measured.
- All sizes leave out the file with the key of each row, 44 bytes a row in the own structures and 36 in Lucene in SAI.
- A sorted page of the own structures over a node of 2.56 billion rows holds the limit of 15 ms, except for filters that keep
  about 1 of 10,000 rows, where it takes up to 50. For Lucene in SAI a whole node wasn't measured.
- A fault of the own structures is corrected. Documents over a limit, nearly always 2,000 members, that were there before the
  index was created were left out of it without an error.
- The third review of the own structures named 17 points at the edges. All are answered, and 45,941 random queries agree with a
  scan since. Two reviewers checked them again and found no wrong
  answer. The last checks of both designs, with the text searches, found no wrong row.
