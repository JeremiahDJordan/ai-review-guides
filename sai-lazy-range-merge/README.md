# SAI Lazy Posting List Merge (#2258 / #2259)

Interactive visualization, architecture walkthrough, and benchmark report:
<https://jeremiahdjordan.github.io/ai-review-guides/sai-lazy-range-merge/>

## Summary

Two commits in [JeremiahDJordan/cassandra#2259](https://github.com/JeremiahDJordan/cassandra/pull/2259) (fixing [#2258](https://github.com/JeremiahDJordan/cassandra/issues/2258)) on top of [#2445](https://github.com/JeremiahDJordan/cassandra/pull/2445):

1. **`67623642617`**: Read the posting lists of a range in windows of rows.
2. **`debd76a1801`**: Read a smaller first window for range queries with a row limit.
