# JSON document index: comparison and progress of the prototypes

Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/json-index-prototypes/>

Patterns, typing errors, ranked text and vector search have [a page of their own](../json-index-search/README.md).

Two prototypes of an index attached to the sstables (HCD-740), compared with the engine of the
[existing implementation](https://github.com/eolivelli/cassandra/pull/281), which keeps its index apart from them. AI
agents build and measure them, and other AI models reviewed the comparison. State of 25 December 2026.

## Recommendation

**If users must be able to sort by nearly any path, it is SAI's own structures**, with optional compression, provided that a
team owns the format for years. **If a few declared sort paths are enough, it is Lucene in SAI.** It is then as small, and it
is one engine for filters, sorts and text, with a format that others maintain. If any path is needed and
no team owns a format, it is Lucene in SAI with a column for each path, about 12.4 TB, or no sorting by any path. This is for
a node with 10 TB of data and 11 billion documents. The existing design is made for about a billion documents a node.

Two decisions are open, sorts by any path and [tables by tenant](../json-index-search/README.md). Before a commitment one run of the final build of
each on x86 is needed, because no single build has all the numbers.

The five checks are answered.

1. The largest merges on a full node. Passed for both. 163 million rows took Lucene in SAI 26 minutes on two threads
   and the own structures 16 on one, with 135 allowed.
2. Cold lookups of both on x86 under one mix of queries. Answered, and mixed. Neither holds every limit. The own structures
   are a little cheaper for narrow queries and far cheaper for the first page of a wide range. Lucene in SAI is cheaper for
   all rows of wide ranges, far cheaper on one path and with about half the reads on eight.
3. Ranked text, with a small Lucene segment for the analyzed paths only. It works on its own beside either prototype. A
   search ends with an error at a limit, which is being built, because two really frequent words take about 11 s of CPU on a node of 10 billion rows,
   computed in a straight line.
4. Memory before a flush. Answered, it needs a setting. A node flushes 1.9 times as often as without an index, and 1.2
   times with a setting that takes 3.5 GB more outside the heap.
5. Ranges and two frequent values in the own structures. Answered. Held for frequent values, over the limit for some ranges.

Against the own structures speak two engines if ranked text is wanted, a format that only we have, dearer lookups in some
mixes, more memory before a flush, and damage that isn't noticed everywhere. CPU alone doesn't justify them. The proposal
allowed an own format at up to two thirds of Lucene's cores, and they need 57% at 50 paths, about 69% at 200, and about 72%
at 50 paths with a text field on both sides, computed.

| 50 paths, a node with 10 TB of data | Lucene in SAI | SAI's own structures | Existing engine |
|---|---|---|---|
| Sort on any path without declaring it | no | yes | no |
| CPU per document over its life, limit 850 µs | 163 to 175 µs, with sort columns for three paths | about 93 µs, with a column for nearly every path | 293 µs, about 360 with the splits of its shards |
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
- Both held 20,000 writes a second for two hours on the x86 host, and no compaction waited. CPU of the node per write was
  287 µs with Lucene in SAI and 199 with the own structures, against 34 without an index. 99% of the writes took 4.7 and
  0.74 ms or less, against 0.17. The two runs are not equal, because the build of Lucene in SAI still had the hashes.
  The own structures had 36 full garbage collections of about 0.1 s in that run, from a change that is taken back.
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
  answer. Further faults at the edges are being corrected.
