# JSON document index: progress and results of the prototypes

Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/json-index-prototypes/>

Two prototypes of an index attached to the sstables (HCD-740), measured beside the engine of the
[existing implementation](https://github.com/eolivelli/cassandra/pull/281), which keeps its index apart from them. AI
agents build and measure them. State of 24 December 2026: stage 1, the structures alone, is done for both. Stage 2, a
working slice inside Cassandra, has started for both.

| 50 paths, a node with 10 TB of data | Lucene in SAI | SAI's own structures | Existing engine |
|---|---|---|---|
| CPU per document over its life, limit 850 µs | 347 µs, tuned 229 | 178 µs | 316 µs, about 390 with the splits of its shards |
| Index on disk, computed for 11 billion documents | 10.8 TB, 7 in the recommended layout | 15.5 TB, 11 with strings cut | about 20 TB, 15 with strings cut |
| Index kept in memory outside the heap | 51 GB, 11 to 15 in the recommended layout | about 1 GB for each path of unique values in use | not measured |
| Segments | about 160 | about 160 | 6,000 to 13,000 |
| Sort on any path without declaring it | no | yes | no |

- An attached index can be merged at compaction for about a third of the CPU of building it again, or less.
- Attaching Lucene saves neither CPU nor written bytes against the existing engine with the same contents. It saves the
  index build after a bootstrap if sstables are streamed whole, most of the segments, heap, and the read before an update
  as long as totals needn't be exact.
- When little of the index is cached, both prototypes can miss their CPU limits. Lucene in SAI holds them if a cold page
  of 4 KB costs up to about 11 µs of CPU. SAI's own structures miss for sorted pages whose filter keeps 0.1% of the rows.
- Lucene in SAI holds the limits of disk reads in its recommended layout only. SAI's own structures miss them for two
  frequent values and for wide date ranges.
- All CPU numbers come from a busy machine and will be measured again on a quiet x86 host. The CPU of SAI's own structures
  is that of the thread, that of the other two of the whole process. The comparison of the three designs waits for the
  repeated numbers.
