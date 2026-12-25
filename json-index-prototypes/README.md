# JSON document index: comparison and progress of the prototypes

Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/json-index-prototypes/>

Two prototypes of an index attached to the sstables (HCD-740), compared with the engine of the
[existing implementation](https://github.com/eolivelli/cassandra/pull/281), which keeps its index apart from them. AI
agents build and measure them, and other AI models reviewed the comparison. State of 24 December 2026.

## Recommendation, provisional

**SAI's own structures are the front-runner for filters and sorts on nodes with 10 TB of data. Commit to them when
five checks are answered and nothing in them speaks against it. Two are open, and one needs a decision.** Lucene in SAI stays the alternative, and "neither" stays possible. The
existing design recommends about 1 TB a node if all kinds of queries are to work.

1. The largest merges on a full node, for both prototypes. Open.
2. Cold lookups of both on x86 under one mix of queries. Open.
3. Ranked text, with a small Lucene segment for the analyzed paths only. It works on its own beside either prototype. What
   a search may cost is to be decided, because several frequent words take 7 to 10 s of CPU on a node of 10 billion rows,
   computed in a straight line.
4. Memory before a flush. Answered, a node flushes 1.4 times as often as without an index. That costs memory, hardly CPU.
5. Ranges and two frequent values in the own structures. Held for frequent values, at the limit for narrow ranges. Check 2
   measures wide ranges for both prototypes.

If nobody can own a format for years, it is Lucene in SAI. Disk and ranked text weigh less for it than before. As far as is
known, the own structures no longer need more disk than its recommended layout, and the same text segment fits both. For nodes near 1 TB it is the existing engine.

| 50 paths, a node with 10 TB of data | Lucene in SAI | SAI's own structures | Existing engine |
|---|---|---|---|
| Sort on any path without declaring it | no | yes | no |
| CPU per document over its life, limit 850 µs | 323 to 347 µs, tuned 237 to 242 | 139 to 162 µs | 293 µs, about 360 with the splits of its shards |
| Index on disk, computed for 11 billion documents | 10.8 TB, 7 in the recommended layout, both with hashes that are gone now; being measured again | about 7.1 TB, 15.5 at the end of stage 1 | 20 TB, 15 with strings cut, also without a column for each path about 10 |
| Index kept in memory outside the heap | 11 to 15 GB in the recommended layout | about 1 GB for each path of unique values in use | not measured |
| Memory before a flush, per document | 1.3 KB, tuned 0.9, as files; real memory not measured | 2.0 to 2.8 KB of real memory | not measured |
| Segments | 160 | 160 | 6,000 to 13,000 |
| Ranked text | a small Lucene segment, tried on its own | the same segment beside them, tried on its own | in its design |

- CPU per document comes from a quiet x86 host, from before the format of the own structures changed. It will be measured
  again for both prototypes. Most other measurements come from an arm64 virtual machine shared with
  other work.
- The numbers for lookups with little cached don't compare yet, because they were not made in the same way.
- Inside Cassandra both prototypes filter and sort on one node and over two of three replicas, and the random comparison
  on the final code shows no difference in either. Both use the same coordinator.
- Lucene in SAI held 20,000 writes a second for two hours on the x86 host, and no compaction waited. The price of the index is
  CPU of 231 µs a write against 34 without it in the first half hour. 99% of the writes took 4.7 ms or less, against 0.17.
  SAI's own structures do the same run next.
