# SAI Lazy Posting List Merge (#2258 / #2259)

Interactive visualization, architecture walkthrough, and benchmark report:
<https://jeremiahdjordan.github.io/ai-review-guides/sai-lazy-range-merge/>

## Summary

Six commits in [JeremiahDJordan/cassandra#2259](https://github.com/JeremiahDJordan/cassandra/pull/2259) (fixing [#2258](https://github.com/JeremiahDJordan/cassandra/issues/2258)) on top of the single-walk SAI literal range merge stack (`cec788ea41a` → `d752c9e791e`):

1. **`3f4e376414f`** — Check for abort while reading and skipping open posting lists.
2. **`d2983cadd53`** — Record each closed posting list's end row to skip dead lists on advance.
3. **`bd7cc4bea8c`** — Serve sparse reads past open posting lists from a sorted array.
4. **`fd1e9447ffb`** — Replace lazy merge refills with windowed bit-set reads and O(1) closed-bound tracking.
5. **`0d90a3b171b`** — Store displaced single-row posting lists in a compact `int[]`.
6. **`d752c9e791e`** — Size the initial lazy merge window by row limit and bound retained closed-list records at 4 MiB per segment.
