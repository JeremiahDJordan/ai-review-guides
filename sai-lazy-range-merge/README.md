# SAI Lazy Posting List Merge (#2258 / #2259)

Interactive visualization, architecture walkthrough, and benchmark report:
<https://jeremiahdjordan.github.io/ai-review-guides/sai-lazy-range-merge/>

## Summary

Four commits in [JeremiahDJordan/cassandra#2259](https://github.com/JeremiahDJordan/cassandra/pull/2259) (fixing [#2258](https://github.com/JeremiahDJordan/cassandra/issues/2258)) on top of the single-walk SAI literal range merge stack (`cec788ea41a` → `48e13e764d5`, `+824 / −306`):

1. **`a10c46dd98d`** — Replace lazy merge refills with windowed reads and open-list abort checks.
2. **`a6df670ea4d`** — Record each closed posting list's end row to skip dead lists on advance.
3. **`80779f2c1e5`** — Serve sparse reads past open posting lists from a sorted array.
4. **`48e13e764d5`** — Size initial lazy merge capacity by row limit and bound retained records (`32 × maxCapacity`).
