# Review guide: SAI filter-then-sort, #1198 and #1220

*Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/sai-filter-then-sort/>*

This guide is for reviewers, human or AI, of two alternative changes to
[datastax/cassandra#2849](https://github.com/datastax/cassandra/pull/2849) (CNDB-20391), the cap on the keys an SAI
filter-then-sort query collects:

- [#1198](https://github.com/JeremiahDJordan/cassandra/pull/1198) keeps the PR's design, a key cap with a switch to
  sort-then-filter above it, and fixes it in place.
- [#1220](https://github.com/JeremiahDJordan/cassandra/pull/1220), on top of
  [#1219](https://github.com/JeremiahDJordan/cassandra/pull/1219), replaces the design. Generic and BM25 ordering read
  rows and keep the best LIMIT rows; ANN streams its keys to each index. There is no cap.

The [benchmark report](https://jeremiahdjordan.github.io/ai-review-guides/sai-filter-then-sort/benchmarks.html) compares the four designs (`datastax/main`, the PR, #1198 and #1220) with the
planner choosing the plan, and when the plan is wrong. The PR descriptions have the measurements and test runs for
each commit.

## Summary

| | #1198 | #1219 + #1220 |
|---|---|---|
| Branch on the fork | [datastax/issue-1190-fixes](https://github.com/JeremiahDJordan/cassandra/tree/datastax/issue-1190-fixes) | [datastax/issue-1190-rework](https://github.com/JeremiahDJordan/cassandra/tree/datastax/issue-1190-rework), then [datastax/issue-1190-vector-streaming](https://github.com/JeremiahDJordan/cassandra/tree/datastax/issue-1190-vector-streaming) |
| Base | PR 2849 head [`a595b994cf4`](https://github.com/JeremiahDJordan/cassandra/commit/a595b994cf4df6689183a3752dba5a7befb6346d) | the same |
| Commits | 9 | 11 + 1 |
| Size | 15 files, +728 −206, of which tests +439 −110 | 43 files, +2,488 −503 against the PR head, of which tests +1,241 −147 |
| Generic and BM25 ordering | Keys collected and sorted; above 100k keys on a whole-ring query, switch to the ordering index's ordered scan | Rows read in partition batches into a top-k selector; no cap |
| ANN ordering | Keys collected; above 100k keys, switch to a post-filtered graph search | Keys streamed in batches of 16,384 to a collector per sstable segment and memtable index; no cap |
| `cassandra.sai.max_filter_then_sort_keys` | Kept, 100,000, documented | Removed |
| Memory per query | Bounded by the cap, except the BM25 ordered scan above it (about 2 GB on 10M rows) and restricted queries (uncapped, as today) | LIMIT rows plus one partition batch; ANN: one key batch plus per-index pairs or bitsets |
| Rows returned | Can differ from `datastax/main` across the cap (BM25, ANN, ties) | Same as `datastax/main`, except BM25 on indexes before ED, which changes once to table-wide statistics |

Both add the timeout checks and resource closes the PR head misses. #1219 also carries the two fixes for
[#430](https://github.com/JeremiahDJordan/cassandra/issues/430) (intersections across SAI versions before and after GA).

## Where they differ in practice

With the planner choosing the plan, the designs are within noise of each other for most queries. The planner already
picks sort-then-filter for whole-ring generic queries above about 100k matching keys and for broad ANN filters. The
differences that remain:

- **#1220 is faster** at 1k to 10k keys on several sstables (20 to 25%), and for BM25 at 10k keys.
- **#1198 is faster** for BM25 at 100k keys (1.4 s against 3.9 s), where its switch holds about 2 GB live and returns
  other rows than `datastax/main`, and when the planner under-estimates a whole-ring match. With two predicates on the
  same 100k rows, the planner expects about 900 keys and picks filter-then-sort. The PR head switches and answers in
  0.38 s (#1198 switches the same way; it wasn't run on this query), #1220 takes 4.2 s and `datastax/main` 5.3 s.
- **Both time out** on a filter correlated with the order, because the planner picks sort-then-filter for it. Forced to
  filter-then-sort, #1220 answers in 4 to 6.5 s and #1198 times out after its switch.

```mermaid
flowchart TD
  P{"Planner"} -- "sort-then-filter" --> S["Ordered scan of the ordering index,<br>rows post-filtered"]
  P -- "filter-then-sort" --> D{"Design"}
  D -- "#1198" --> C["Collect the WHERE keys,<br>sort them per sstable and memtable index"]
  C -- "over 100k keys:<br>whole ring, or ANN" --> S
  D -- "#1219: generic, BM25" --> R["Read rows in partition batches,<br>keep the best LIMIT"]
  D -- "#1220: ANN" --> V["Stream the keys in batches of 16,384<br>to each index; brute force or graph search"]
```

## Where to start

1. Read the PR 2849 head commit [`a595b994cf4`](https://github.com/JeremiahDJordan/cassandra/commit/a595b994cf4df6689183a3752dba5a7befb6346d), then the description of each fork PR. Each lists what it changes in the
   PR head and why.
2. For #1198, read the commits in order. Each is small and does one thing. Start with `QueryController` in
   [`474b5c1e1dc`](https://github.com/JeremiahDJordan/cassandra/commit/474b5c1e1dca3366b605c5b71d50ac5fdbcf7a74) and [`d0b4d333c8f`](https://github.com/JeremiahDJordan/cassandra/commit/d0b4d333c8f481ee39ecc6c95799df16ab3fd567): that is where the switch runs.
3. For #1219, start with [`bd9a63c2c7c`](https://github.com/JeremiahDJordan/cassandra/commit/bd9a63c2c7c383a541788b3a87d0ecdbf0b93545), the row path: `StorageAttachedIndexSearcher.selectTopRows` and
   `QueryController.getPartition`. Then [`599d2f8a4a6`](https://github.com/JeremiahDJordan/cassandra/commit/599d2f8a4a62358bec1e9f9522aa3485c2e44182) (the cap limited to ANN) and the timeout commit [`2c13b4993c1`](https://github.com/JeremiahDJordan/cassandra/commit/2c13b4993c1b13c1c5016bfc476f3591b100c724).
4. For #1220, read `QueryController.collectTopKRows` and the two `ResultsCollector` classes in
   `V2VectorIndexSearcher` and `VectorMemtableIndex`, against the list-based `orderResultsBy` they replace.

## #1198: fixes to PR 2849

| Commit | Change | Where |
|---|---|---|
| [`474b5c1e1dc`](https://github.com/JeremiahDJordan/cassandra/commit/474b5c1e1dca3366b605c5b71d50ac5fdbcf7a74) | A failing switch closed the source key iterator a second time, releasing its sstable indexes twice. The source is closed, and the switch runs, after the `try`. | `QueryController` |
| [`d0b4d333c8f`](https://github.com/JeremiahDJordan/cassandra/commit/d0b4d333c8f481ee39ecc6c95799df16ab3fd567) | The cap applies to generic and BM25 ordering only on whole-ring queries; their ordered scans read the whole index whatever the key range. ANN keeps the cap for any range. The score-ordered retriever checks the timeout for each key it skips. | `QueryController`, `StorageAttachedIndexSearcher` |
| [`a3067bb0bef`](https://github.com/JeremiahDJordan/cassandra/commit/a3067bb0bef26f4f8b85c5ef25b4a44e8fc1f7ed) | Closes the BM25 document iterator when no document matches or reading throws, what the sstable BM25 ordered scan opened when a later open throws, and the memtable term intersection. These leaks predate the PR. | `BM25Utils`, `InvertedIndexSearcher`, `TrieMemtableIndex` |
| [`715af7c40c0`](https://github.com/JeremiahDJordan/cassandra/commit/715af7c40c0db9858d3bccc8eac16cb9f2571457) | Timeout checks: per document of the BM25 ordered scan, every 1024 documents scored, per key of the ANN key-to-ordinal mapping and memtable brute force, every 1024 keys of sstable brute force, before each graph search resume. | vector and BM25 searchers |
| [`73dd61be041`](https://github.com/JeremiahDJordan/cassandra/commit/73dd61be041a1a83a97cd66ed06b231edadc3563) | The switched scan keeps a RANGE predicate of the WHERE clause on the ordering column. Other predicates stay with the post-filter. | `Plan`, `QueryController` |
| [`e2bcde935de`](https://github.com/JeremiahDJordan/cassandra/commit/e2bcde935de94fa9d2ecfe0d1503e49f365017c3) | The switched scan's soft limit is divided by the selectivity when the planner expected more keys than the cap; otherwise it keeps the sort's limit and resumes. For ANN it never exceeds a positive explicit `rerank_k`. | `Orderer`, `Plan`, `QueryController` |
| [`49b572c22ec`](https://github.com/JeremiahDJordan/cassandra/commit/49b572c22ecee764a0378e46eae2f63700811381) | The recorded plan of a switched query names the ordered scan, for the plan metrics and the slow-query log. | `Plan`, `QueryController` |
| [`2806e505a92`](https://github.com/JeremiahDJordan/cassandra/commit/2806e505a925a0fd8ba24ddb8c8233abb5241bd1) | Corrects the javadoc of `cassandra.sai.max_filter_then_sort_keys` (which orderers and ranges, memory below the cap, results across the cap) and removes the unused `cassandra.sai.vector_search.max_materialized_keys`. | `CassandraRelevantProperties` |
| [`35553d5475b`](https://github.com/JeremiahDJordan/cassandra/commit/35553d5475b3b880301d2a57865b89e5fbf192dd) | Replaces the timing-based tests with tests that count the reads made after a forced timeout. 15 tests in `FilterThenSortBoundsTest`. | tests |

### Checks for #1198

- **The switch and the source.** On every path out of the switch (success, a throwing switch, a timeout), the source
  key iterator is closed exactly once. `testFailedSwitchReleasesIndexesOnce` covers the throwing switch.
- **Which queries the cap applies to.** A `pk = ?` or token-range generic or BM25 query is never capped; an ANN query is
  capped in any range. Check `QueryController` against the javadoc in `CassandraRelevantProperties`.
- **The soft limit.** The division by selectivity in [`e2bcde935de`](https://github.com/JeremiahDJordan/cassandra/commit/e2bcde935de94fa9d2ecfe0d1503e49f365017c3) applies only when the plan's key estimate is above
  the cap. Check the `rerank_k` clamp for values of 0 and below, which select search without rerank and are left as
  they are.
- **The ordering restriction.** `Plan.KeysSort.orderingRestriction` passes a RANGE predicate on the ordering index only
  when it is the source itself or a branch of the source's top-level intersection, so it restricts every key. A
  predicate under an OR stays with the post-filter.
- **What stays open.** A forced `hybrid_sort_order: filter_then_sort` is overridden above the cap. A correlated filter,
  LIMIT 1000, or a `pk = ?` query over many keys can still time out after the switch where `datastax/main` answers.
  Above the cap, the BM25 ordered scan keeps every document that contains the query terms.

## #1219: row-based top-k for generic and BM25 ordering

| Commit | Change | Where |
|---|---|---|
| [`bd9a63c2c7c`](https://github.com/JeremiahDJordan/cassandra/commit/bd9a63c2c7c383a541788b3a87d0ecdbf0b93545) | A filter-then-sort plan whose orderer is a regular column or BM25 reads the rows of the WHERE keys with the non-ordered result retriever, up to `cassandra.sai.partition_row_batch_size` rows per partition read, and keeps the LIMIT best rows by the live ordering value or the BM25 score. Partitions are read through the ordering index's query view, keeping the sstables whose key range holds the partition. `cassandra.sai.test.force_filter_then_sort` runs the SAI tests through this path. | `StorageAttachedIndexSearcher`, `QueryController`, `TopKProcessor` |
| [`2c13b4993c1`](https://github.com/JeremiahDJordan/cassandra/commit/2c13b4993c1b13c1c5016bfc476f3591b100c724) | Timeout checks in the ANN key-to-ordinal mapping (sstable and memtable), brute force, graph search resumes, the BM25 ordered scan and scoring, and summing document lengths. | vector and BM25 searchers, ordinals maps |
| [`599d2f8a4a6`](https://github.com/JeremiahDJordan/cassandra/commit/599d2f8a4a62358bec1e9f9522aa3485c2e44182) | The cap applies to ANN only, raised to 300,000, with the measurements behind the value in the message. | `QueryController`, `CassandraRelevantProperties` |
| [`56538e66b95`](https://github.com/JeremiahDJordan/cassandra/commit/56538e66b95aa8fd4dd5b0bd01eb63cdf9ef3ec8) | Tests of the ANN cap and of each timeout check. | tests |
| [`a2942073068`](https://github.com/JeremiahDJordan/cassandra/commit/a294207306807789eadfa045c314f8211b8f5dd0) | A names read ignores synthetic columns (the BM25 and ANN score) when deciding it has the whole row. A BM25 read otherwise read every sstable holding the partition. | `SinglePartitionReadCommand` |
| [`54035015ea3`](https://github.com/JeremiahDJordan/cassandra/commit/54035015ea3516b29514dbaa31324b262639e640) | BM25 over indexes written before ED sums their term count from document lengths once, so every index version uses table-wide statistics and takes the row path. Rankings on those versions change once. | `BM25Utils`, `Segment`, `V1SearchableIndex` |
| [`44d766c5ed6`](https://github.com/JeremiahDJordan/cassandra/commit/44d766c5ed633e2b9ddf12f2a8db8698d223a221) | `FilterTree` checks rows without allocating per row. | `FilterTree` |
| [`1aba4e6af99`](https://github.com/JeremiahDJordan/cassandra/commit/1aba4e6af99479acac63a5b1b02441ba127b0173) | A names read with a single source of rows returns that sstable's iterator. | `SinglePartitionReadCommand` |
| [`473bcd44e78`](https://github.com/JeremiahDJordan/cassandra/commit/473bcd44e784ce97fbeac9f6b7ddfbb9627ddec8) | The switched ANN search's soft limit, as in #1198's [`e2bcde935de`](https://github.com/JeremiahDJordan/cassandra/commit/e2bcde935de94fa9d2ecfe0d1503e49f365017c3). #1220 removes it again. | `Orderer`, `Plan`, `QueryController` |
| [`92e8746fafa`](https://github.com/JeremiahDJordan/cassandra/commit/92e8746fafae7b2468a24dddc0b615fbab9c50c4) | #430: `RowAwarePrimaryKeyMap` (versions BA to FB) looked up keys of other primary key factories without the token, so intersections across versions failed or missed rows. | `RowAwarePrimaryKeyMap` |
| [`dfc9a6b86e8`](https://github.com/JeremiahDJordan/cassandra/commit/dfc9a6b86e8982cc177db6726cea855c8db4686d) | #430: `WidePrimaryKeyMap` (GA) takes a key with a null clustering as the key of the whole partition, as an empty one. | `WidePrimaryKeyMap` |

### Checks for #1219

- **Rows against `datastax/main`.** The top-k keeps rows by the live value of the ordering column. Check deletions,
  overwrites in a newer sstable or the memtable, and partitions that cross a read batch. `FilterThenSortBoundsTest`
  covers these; `cassandra.sai.test.force_filter_then_sort=true` runs any SAI test class through the row path.
- **The partition read.** `QueryController.getPartition` reads through `sstablesHolding(view, key)`. Check that it
  keeps the memtables and every sstable whose range holds the key, and that it reads the same view the ordering index
  searched.
- **BM25 statistics.** They cover the query view's memtables and sstables on each replica. The first query on an index
  written before ED sums its document lengths, with a timeout check every 1024 rows. The WHERE keys must be closed if
  that fails.
- **The `SlowSAIQueryLoggerTest` change.** The row path doesn't search the ordering index, so the expected metrics
  drop to one sstable and segment hit and two partitions fetched.
- **Cost.** On one sstable at about 10k keys the row path is 6 to 9% slower than the PR head (about 3.5 ms). It reads
  each row where the per-source path reads one cached cell per key.

## #1220: streamed ANN keys, no cap

One commit, [`84023ef718b`](https://github.com/JeremiahDJordan/cassandra/commit/84023ef718ba196f188b59e55c41f9b8a674710b), on top of #1219.

- `QueryController.collectTopKRows` reads the WHERE keys in primary key order, in batches of 16,384, and passes each
  batch to the collectors (`OrderingCollector`) of the sstable segments and memtable indexes whose range holds a key.
  A collector past its last key is dropped, and the stream stops when none is left.
- The sstable collector (`V2VectorIndexSearcher.ResultsCollector`) maps a batch to row ids with the existing
  per-segment code. The state that code keeps between keys carries over to the next batch: the next sstable key after
  a missing key and its row id, the last row id, and the binary-search statistics. The primary key map and ordinals
  view are open only while a batch is mapped.
- While there are few enough matching rows to score by brute force, a collector keeps (row id, ordinal) pairs. Past
  that point it keeps a bitset of ordinals (graph size / 8 bytes). The memtable collector keeps its keys, then only
  their ordinals.
- At the end each collector orders its keys by brute force or by a graph search restricted to the ordinals, as
  before, and the results are merged as before.
- Removed: the cap, the switch with its soft limit and `rerank_k` clamp, the switched-plan recording, and the
  list-based `orderResultsBy` callers. The list-based methods throw `UnsupportedOperationException`.

### Checks for #1220

- **Mapping across batches.** A key split from its neighbours by a batch boundary must map as in one list: exact
  matches, missing keys, the sequential scan, and token collisions. `OrderingCollectorTest` runs batches of 1, 7 and
  all, keys split over several segments, and a token collision at a boundary on EC and GA.
- **Readers.** The primary key map and ordinals view are opened and closed once per batch, also when mapping throws.
- **Brute force or graph search.** The switch from pairs to a bitset must not change which search runs compared with
  the list-based code at the same key count.
- **Timeouts.** Checked every 1024 keys of the stream, for each key mapped, before each collector's search and each
  graph search.
- **Cost.** Time is linear in the matching keys: 1M keys on a 2M-row table take 49 to 55 ms where the cap's switch takes
  17 to 23 ms (and returns 9 of 10 rows). The planner picks sort-then-filter for those filters.

## Tests

| Class | Covers |
|---|---|
| `FilterThenSortBoundsTest` | #1198: the switch for each orderer, `rerank_k`, restricted queries, the ordering restriction, plan metrics, a failing switch, each timeout check. #1219/#1220: row-path results with deletions across read batches, ANN against the exact answer for 1 to 3,000 keys over five sstables and the memtable, timeouts, resource closes. |
| `PlanTest` | The switched soft limit and which restrictions reach the switched scan (#1198, #1219). |
| `OrderingCollectorTest` | #1220's collectors called directly. |
| `AutoResumingNodeScoreIteratorTest` | The timeout check before a graph search resumes. |
| `BM25Test`, `SSTablesIteratedTest`, `SinglePartitionReadCommandCQLTest` | BM25 statistics before ED, the names read with a synthetic column, the single-source names read. |
| `MixedVersionWideRowsTest` | #430: intersections, static column indexes and filtered ANN across SAI versions. |

To run them on a branch:

```
ant testsome -Dtest.name=org.apache.cassandra.index.sai.cql.FilterThenSortBoundsTest
ant testsome -Dtest.name=org.apache.cassandra.index.sai.plan.PlanTest
ant testsome -Dtest.name=org.apache.cassandra.index.sai.disk.vector.OrderingCollectorTest
```

Add `-Dcassandra.sai.latest.version=ga` to run on the newest SAI version. The PR descriptions list the CI runs and
the failures that also fail on the PR head.

## Open items

- Bugs in all four designs, filed separately: [#1197](https://github.com/JeremiahDJordan/cassandra/issues/1197) (a
  planned ANN query with a small `rerank_k` fails),
  [#1201](https://github.com/JeremiahDJordan/cassandra/issues/1201) (filter-then-sort drops rows on tables with static
  columns) and [#1202](https://github.com/JeremiahDJordan/cassandra/issues/1202) (ordering by a static vector column
  returns too few rows).
- **The planner and correlated filters.** No design completes a correlated filter at 100k keys and more unless the
  query forces filter-then-sort.
- **Under-estimates without a cap.** With #1220, a whole-ring query the planner under-estimates runs as long as
  `datastax/main` does, less 13 to 21%, within the timeout and a few MB of memory.
- **BM25 above 100k keys.** #1198 keeps every matching document in the ordered scan; #1219 reads every matching row.
- Follow-ups in both: the BM25 posting-list intersection can run between timeout checks, and the compressed ANN rerank
  refill has no timeout check (bounded by topK).
