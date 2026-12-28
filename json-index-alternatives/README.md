# JSON document index: five alternatives to the detached Lucene index

> **This is an older page.** It was written before the choice between the versions and is no longer kept up to date. The version
> with SAI's own structures goes on, and the Lucene version is paused. For the index as it is now, read
> [JSON index: architecture and file formats](../json-index/README.md).

Read the comparison as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/json-index-alternatives/>

HCD-740 asks for an index on the content of JSON documents in Cassandra: filters on any path, sorting with deep paging,
text, vectors, counts and aggregations. The [existing design](https://github.com/eolivelli/cassandra/pull/280) keeps a
Lucene index per table and node beside the sstables. Five AI agents each proposed another way from the same goals. The
comparison covers all six and recommends a direction for nodes that hold 5 TB of documents, ideally 10 to 20 TB.

AI agents wrote the proposals and the comparison, and other AI models reviewed them. None of the five proposals is
built, and nothing was measured on a cluster. Each page marks its numbers as measured, derived, simulated or guessed.

| Proposal | Idea |
|---|---|
| [1. Evolve SAI](https://jeremiahdjordan.github.io/ai-review-guides/json-index-alternatives/1-evolve-sai.html) | One SAI index for the whole document, in a new segment format that compaction merges |
| [2. Document storage](https://jeremiahdjordan.github.io/ai-review-guides/json-index-alternatives/2-document-storage.html) | A binary document type; each sstable also holds its terms and columns |
| [3. Distributed index](https://jeremiahdjordan.github.io/ai-review-guides/json-index-alternatives/3-distributed-index.html) | Declared paths get replicated tables sorted by value; everything else stays in SAI |
| [4. Lucene inside SAI](https://jeremiahdjordan.github.io/ai-review-guides/json-index-alternatives/4-search-engine.html) | A Lucene segment in each sstable, with SAI in charge of its lifecycle |
| [5. Tidemark](https://jeremiahdjordan.github.io/ai-review-guides/json-index-alternatives/5-blank-sheet.html) | Replicas number their writes, so that one replica can prove it is current and search alone |

## Recommendation

- Put one document index inside SAI, attached to the sstables. Lucene's segments inside SAI are the expected format.
- Before building it, run two tests: the lookup rate over 5 TB on one node, and one workload through SAI's own segments,
  Lucene's segments inside SAI, and the detached index. If only the detached index passes, keep the existing design.
- Search two of three replicas for sorts, text and vectors at LOCAL_QUORUM.
- Add a distributed index for a few declared paths only if large clusters need it.
- Do not embed OpenSearch or Solr.

## Decisions needed

1. Attached to SAI if the tests allow it, or detached whatever they say.
2. Whether most writes replace documents or change one small field. No design makes the second cheap.
3. Whether a few thousand cold whole-table lookups a second per cluster are enough.
4. How many documents have a vector, and whether those are often updated in other fields.
5. Which release line to build it on.
