# JSON document index: proposed direction and prototype

Read the proposal as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/json-index-proposal/>

It picks one direction for HCD-740 out of the [five alternatives](../json-index-alternatives/README.md) and the
[existing design](https://github.com/eolivelli/cassandra/pull/280): keep the existing design's document semantics, query
language and encodings, and put one Lucene segment per sstable inside SAI instead of a separate Lucene index with its own
journal and merges. It is planned for nodes with 5 TB of documents, ideally 10 to 20 TB.

**Note, 25 December 2026.** The [comparison of the prototypes](../json-index-prototypes/README.md) confirms this direction if a
few declared sort paths are enough. If users must sort by nearly any path, it recommends SAI's own structures instead. The
proposal stays as it was written.

AI agents wrote it, and other AI models reviewed it. Both prototypes are
built and measured, see [progress and results](../json-index-prototypes/README.md).

- **The main gain** is one lifecycle: the index follows its sstable.
- **The price** is that compaction also merges the index. The page answers the
  [existing design's reasons](https://github.com/eolivelli/cassandra/blob/42c54614eab/docs/json-index/01-ARCHITECTURE.md)
  against attaching one by one, and says what is left of them.
- **The prototype** has two stages. The first measures Lucene alone: the CPU of all merges, lookups from disk, the rule
  for sorted queries over two replicas, and the cost of finding a row's older copy. The second is a thin slice inside
  Cassandra. A second prototype does the same with SAI's own structures. "Neither design" is a possible outcome.
