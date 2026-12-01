# Review guide: SAI filter-then-sort, #1198, #1220 and #1227

*Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/sai-filter-then-sort/>*

This guide is for reviewers, human or AI, of alternative changes to
[datastax/cassandra#2849](https://github.com/datastax/cassandra/pull/2849) (CNDB-20391), the cap on the keys an SAI
filter-then-sort query collects:

- [#1198](https://github.com/JeremiahDJordan/cassandra/pull/1198) keeps the PR's design, a key cap with a switch to
  sort-then-filter above it, and fixes it in place.
- [#1220](https://github.com/JeremiahDJordan/cassandra/pull/1220), on top of
  [#1219](https://github.com/JeremiahDJordan/cassandra/pull/1219), replaces the design. Generic and BM25 ordering read
  rows and keep the best LIMIT rows; ANN streams its keys to each index. There is no cap.
- [#1227](https://github.com/JeremiahDJordan/cassandra/pull/1227), on top of #1220, keeps that design and changes what the plans read and how the
  planner picks them. Generic filter-then-sort skips the WHERE keys that can't beat the worst kept row. A planned
  sort-then-filter falls back to filter-then-sort after a budget of keys. BM25 plans are costed by the rows and
  postings they read, and the BM25 ordered scan scores documents as it reads them. ANN filter-then-sort searches the
  whole graph with a post-filter when the planner's filter is not selective. It also fixes
  [#1201](https://github.com/JeremiahDJordan/cassandra/issues/1201) and
  [#1202](https://github.com/JeremiahDJordan/cassandra/issues/1202).

The [benchmark report](https://jeremiahdjordan.github.io/ai-review-guides/sai-filter-then-sort/benchmarks.html) compares the five designs (`datastax/main`, the PR, #1198, #1220 and #1227)
with the planner choosing the plan, and when the plan is wrong. The PR descriptions have the measurements and test runs for
each commit.

## Summary

| | #1198 | #1219 + #1220 | #1227 |
|---|---|---|---|
| Branch on the fork | [datastax/issue-1190-fixes](https://github.com/JeremiahDJordan/cassandra/tree/datastax/issue-1190-fixes) | [datastax/issue-1190-rework](https://github.com/JeremiahDJordan/cassandra/tree/datastax/issue-1190-rework), then [datastax/issue-1190-vector-streaming](https://github.com/JeremiahDJordan/cassandra/tree/datastax/issue-1190-vector-streaming) | [datastax/issue-1190-combined](https://github.com/JeremiahDJordan/cassandra/tree/datastax/issue-1190-combined) |
| Base | PR 2849 head [`a595b994cf4`](https://github.com/JeremiahDJordan/cassandra/commit/a595b994cf4df6689183a3752dba5a7befb6346d) | the same | #1220 head [`84023ef718b`](https://github.com/JeremiahDJordan/cassandra/commit/84023ef718ba196f188b59e55c41f9b8a674710b) |
| Commits | 9 | 11 + 1 | 11 |
| Size | 15 files, +728 −206, of which tests +439 −110 | 43 files, +2,488 −503 against the PR head, of which tests +1,241 −147 | 55 files, +5,325 −527 against #1220, of which tests (22 files) +3,462 −109 |
| Generic and BM25 ordering | Keys collected and sorted; above 100k keys on a whole-ring query, switch to the ordering index's ordered scan | Rows read in partition batches into a top-k selector; no cap | As #1220; once the top-k is full, the WHERE keys are intersected with the ordering index's keys that can beat the worst kept row (fixed-size types; not text, BM25, or tables with static columns) |
| ANN ordering | Keys collected; above 100k keys, switch to a post-filtered graph search | Keys streamed in batches of 16,384 to a collector per sstable segment and memtable index; no cap | As #1220; when the planner picked filter-then-sort and a collector finds the filter isn't selective, it searches its whole graph and the rows are post-filtered |
| `cassandra.sai.max_filter_then_sort_keys` | Kept, 100,000, documented | Removed | Removed |
| Memory per query | Bounded by the cap, except the BM25 ordered scan above it (about 2 GB on 10M rows) and restricted queries (uncapped, as today) | LIMIT rows plus one partition batch; ANN: one key batch plus per-index pairs or bitsets | As #1220; the BM25 ordered scan keeps max(4 × LIMIT, 1024) documents per sstable segment |
| Planner | As the PR | As the PR | Costs generic filter-then-sort by the rows it reads with the key skip, and BM25 plans by the rows and postings they read; a planned generic sort-then-filter falls back after a budget of keys |
| Rows returned | Can differ from `datastax/main` across the cap (BM25, ANN, ties) | Same as `datastax/main`, except BM25 on indexes before ED, which changes once to table-wide statistics | As #1220 for the same plan. The planner picks the BM25 ordered scan earlier, and the whole-graph search can return other rows than filter-then-sort |

#1198 and #1219 add the timeout checks and resource closes the PR head misses, and #1227 carries #1219's. #1219 also carries the two fixes for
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
- **#1227 is faster than #1220** wherever filter-then-sort reads many keys of an int or float ordering, and where its
  planner changes pick a cheaper plan. Measured in the same run, over the 105 cases both finished, the median p50 ratio
  is 0.99, and #1227 is at least 1.5 times faster in 42 cases:
  - forced filter-then-sort on 8 sstables: 130, 87 and 70 ms at 100k, 300k and 1M keys, against 3.7 s, 6.2 s and a
    timeout; 76 against 177 ms at 10k keys; 11 ms against 5.4 s at 1M keys on one sstable;
  - the under-estimate at 100k rows: 288 ms against 4.2 s; at 300k rows the planner picks sort-then-filter, 12 ms;
  - planned correlated filters fall back to filter-then-sort and finish in 1.7, 3.1 and 6.6 s at 100k, 300k and 1M
    keys, and in 1.3 s for `pk = ?` at 200k keys, where every other design times out;
  - planned BM25 at 100k keys takes the ordered scan: 465 ms with 3 MB live, against 4.0 s on #1220. The ordered scan
    with no filter takes 436 ms with 3 MB live, against 1.3 s with about 2 GB;
  - planned ANN on four sstables and a memtable with a filter that isn't selective: 73 to 115 ms against 388 to 914 ms.
- **#1227 is slower or returns other rows** in these cases:
  - BM25 forced to filter-then-sort at 100k keys: 5.1 s against 4.0 s on #1220 (+28%, +35% on GA indexes), with
    5 MB live against 2 MB. The planner doesn't pick this plan;
  - ANN forced to filter-then-sort when half the WHERE keys share an sstable with their vectors and half come later:
    +4 to 7%, beyond the 0.97 to 1.03 spread of a second copy of the same build;
  - the whole-graph search with a post-filter returned 99 of today's 100 rows in one case;
  - the under-estimate with text ordering runs as on #1220, 4.2 and 7.5 s, where the PR head switches in 0.35 to
    0.39 s. A range skip for text waits on DataStax's text range queries, and one for tables with static columns comes
    in a follow-up PR.

```mermaid
flowchart TD
  P{"Planner"} -- "sort-then-filter" --> S["Ordered scan of the ordering index,<br>rows post-filtered"]
  P -- "filter-then-sort" --> D{"Design"}
  D -- "#1198" --> C["Collect the WHERE keys,<br>sort them per sstable and memtable index"]
  C -- "over 100k keys:<br>whole ring, or ANN" --> S
  D -- "#1219: generic, BM25" --> R["Read rows in partition batches,<br>keep the best LIMIT"]
  D -- "#1220: ANN" --> V["Stream the keys in batches of 16,384<br>to each index; brute force or graph search"]
  S -- "#1227: generic, over<br>its key budget" --> R
  R -. "#1227: top-k full" .-> K["Skip WHERE keys outside the ordering<br>index range that beats the worst kept row"]
  V -- "#1227: planned,<br>filter not selective" --> G["Search the whole graph,<br>post-filter the rows"]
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
5. For #1227, read the commits in order; each message gives the measurements behind its thresholds. Start with
   [`eb1fb184b4a`](https://github.com/JeremiahDJordan/cassandra/commit/eb1fb184b4a5aa93ee2cff20b804696d90d7672a), the key skip in `StorageAttachedIndexSearcher` and its cost in `Plan`, then [`28e0a5f010b`](https://github.com/JeremiahDJordan/cassandra/commit/28e0a5f010b4e786dbbff5cc942c3a91ebd90a59) (the
   fallback, `QueryController`) and [`aec277e98b8`](https://github.com/JeremiahDJordan/cassandra/commit/aec277e98b8b2214dea8bb8a2d1ab78f0904e3fd) (`WholeGraphSearch` and the two ANN collectors). [`f6c01027ba2`](https://github.com/JeremiahDJordan/cassandra/commit/f6c01027ba2f31d6a6180e34564cb9db6a422e6b), the
   largest, is the fix for #1201 and #1202 and can be read on its own.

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

## #1227: key skipping, plan costs and fallbacks, on #1220

| Commit | Change | Where |
|---|---|---|
| [`cccd75e939a`](https://github.com/JeremiahDJordan/cassandra/commit/cccd75e939a47ee5c715d057f51496836acd1718) | A names read in timestamp order recorded itself in the sstables-per-read histogram and the top partition samples, and again through `withSSTablesIterated`. It is now counted once. | `SinglePartitionReadCommand` |
| [`550e4fc2efa`](https://github.com/JeremiahDJordan/cassandra/commit/550e4fc2efa070725b91213696d68d2665e9a280) | The row path treats an empty value of a type whose empty values SAI doesn't index as no value, and selects float and double rows by their byte-comparable order, as the index orders them; the coordinator still orders the selected rows by type. The score-ordered result retriever reads each partition only from the memtables and the sstables whose key range holds it. `cassandra.sai.test.force_filter_then_sort` is read once. | `TopKProcessor`, `StorageAttachedIndexSearcher`, `QueryController` |
| [`423d1e2735d`](https://github.com/JeremiahDJordan/cassandra/commit/423d1e2735dd832f45ddd2e08e341c08544461b7) | The memtable index skips an update only when the old and new values have the same bytes, or the same index term, so a change between two values with the same term (NaNs, `1.0` and `1.000`) keeps the key indexed. | `TrieMemtableIndex`, `TrieMemoryIndex` |
| [`12fab980954`](https://github.com/JeremiahDJordan/cassandra/commit/12fab9809541018e9eebef5c4f73c5672bb43a56) | A forced `hybrid_sort_order: filter_then_sort` applies `intersection_clause_limit` to its WHERE clause plan. | `QueryController` |
| [`eb1fb184b4a`](https://github.com/JeremiahDJordan/cassandra/commit/eb1fb184b4a5aa93ee2cff20b804696d90d7672a) | Once the top-k is full, generic filter-then-sort intersects the remaining WHERE keys with the keys of the ordering index below (ASC) or above (DESC) the worst kept row, and tightens the range as the top-k improves. A range is tried, tightened or dropped by the measured cost of reading rows against building and stepping through the range. The planner costs this plan by the rows it reads plus the skips. Fixed-size ordering types on row-aware indexes only; not BM25, text, or tables with static columns. | `StorageAttachedIndexSearcher`, `Plan`, `QueryController`, `TrieMemtableIndex`, `TopKSelector` |
| [`28e0a5f010b`](https://github.com/JeremiahDJordan/cassandra/commit/28e0a5f010b4e786dbbff5cc942c3a91ebd90a59) | A planned generic sort-then-filter stops after reading the rows of max(1024, 8 × expected keys, the planned filter-then-sort cost divided by the cost per fetched key) keys, drops what it found, and runs filter-then-sort over the WHERE keys. The plan metrics and slow-query log record the fallback. No budget for ANN, BM25, forced plans or static-column WHERE clauses. | `QueryController`, `StorageAttachedIndexSearcher` |
| [`19fd9554d97`](https://github.com/JeremiahDJordan/cassandra/commit/19fd9554d97eb338994c05591ba186f16ada40a7) | The BM25 ordered scan scores each document as its postings are read and keeps the best max(4 × limit, 1024) (score, row id) pairs per sstable segment, reading the postings again for the next ones. The memtable and per-key paths keep key and score. Timeout checks every 1024 documents. | `InvertedIndexSearcher`, `BM25Utils`, `IntersectingPostingList` |
| [`ac512badcc6`](https://github.com/JeremiahDJordan/cassandra/commit/ac512badcc677fd5b62e6eee11f0fb9591096518) | BM25 filter-then-sort is costed as a row read per key, and the ordered scan as reading the postings of every matching document; the optimizer also compares the result with sort-then-filter for BM25. Term counts summed before ED are kept per segment, and document lengths are read in blocks of 1024 with a timeout check per block. | `Plan`, `Segment`, `DocLengthsReader`, `IndexInputReader` |
| [`282fd8bea6b`](https://github.com/JeremiahDJordan/cassandra/commit/282fd8bea6b42596f042740ed31cd88bd95a532e) | The ANN memtable collector moves its ordinals from a hash set to a bit set past the brute-force size, and both ANN collectors check the timeout every 1024 keys instead of every key. | `VectorMemtableIndex`, `V2VectorIndexSearcher` |
| [`aec277e98b8`](https://github.com/JeremiahDJordan/cassandra/commit/aec277e98b8b2214dea8bb8a2d1ab78f0904e3fd) | When the planner chose ANN filter-then-sort (not forced), a collector over the whole ring estimates from each batch how many lookups the remaining keys need. Once the keys match rows in at least 128 partitions and lookups × selectivity exceed 16 × limit, it stops and searches its whole graph for limit / selectivity rows, within an explicit `rerank_k`; the rows read are filtered with the WHERE clause. | `WholeGraphSearch`, `V2VectorIndexSearcher`, `VectorMemtableIndex`, `QueryController`, `Orderer` |
| [`f6c01027ba2`](https://github.com/JeremiahDJordan/cassandra/commit/f6c01027ba2f31d6a6180e34564cb9db6a422e6b) | #1202: ORDER BY a static vector column returns every live row of the partition that satisfies the WHERE clause, with the partition's score; PER PARTITION LIMIT keeps the best rows of each partition. Keys of a static or partition key predicate are expanded to row keys for ANN filter-then-sort, and vectors in primary key columns keep static and row keys apart. #1201: the sstable ANN collector takes a row key as greater than a ceiling that is the static row of its partition. Tests adopted from CASSANDRA-20086. NEWS.txt describes the rebuild for indexes flushed by earlier releases on a partition key vector of a table with static columns. | `StorageAttachedIndexSearcher`, `QueryController`, `TopKProcessor`, `FilterTree`, `PrimaryKeyListUtil`, `VectorPostings` |

### Checks for #1227

- **The key skip bound.** The range must hold every key whose row can still be kept: a live value is indexed in the
  memtable or sstable holding it, and stale entries only add keys that the live value then drops. The bound is strict
  because keys arrive in primary key order and ties go to the lower primary key. Check DESC, deletions and overwrites
  in a newer sstable or the memtable, and that the range comes from the same view the rows are read from.
- **When a range is tried or dropped.** The decisions in [`eb1fb184b4a`](https://github.com/JeremiahDJordan/cassandra/commit/eb1fb184b4a5aa93ee2cff20b804696d90d7672a) use measured times and memtable estimates.
  Check that a dropped or refused range only costs time, never rows, and that a single partition doesn't count more
  keys left than it read.
- **The fallback.** The rows found before the fallback are dropped, the filter-then-sort uses the plan's intersection
  clause limit, and the query's index metrics count the indexes that plan uses. Check the budget against queries
  restricted to a few partitions, where the planner counts the WHERE keys over the whole table.
- **BM25 scoring.** Documents come back in the same order as before, ties included, across the re-reads of a segment's
  postings. Check the re-read after the last returned (score, row id) pair, and the per-segment sums before ED after a
  timed-out query.
- **The whole-graph search.** It applies only to planned, whole-ring queries, and the rows it reads are post-filtered.
  Its rows can differ from the closest matching rows, as with any post-filtered search: one benchmark case returned 99
  of 100. Check the stop rule on a wide partition (the 128-partition floor) and the memtable estimate from tokens.
- **#1202.** Static rows: a static row alone is returned only if it is live and satisfies the WHERE clause on its own.
  Check PER PARTITION LIMIT and DISTINCT with static and regular vectors, and the NEWS.txt entry for indexes flushed by
  earlier releases.
- **Costs.** BM25 forced to filter-then-sort at 100k keys is 28 to 35% slower than #1220, which the planner doesn't
  pick after [`ac512badcc6`](https://github.com/JeremiahDJordan/cassandra/commit/ac512badcc677fd5b62e6eee11f0fb9591096518). ANN forced to filter-then-sort is 4 to 7% slower when half the WHERE keys come from later
  sstables than their vectors. The under-estimate with text ordering is unchanged from #1220: the key skip doesn't
  apply to text, and a skip for text waits on DataStax's text range queries; one for tables with static columns comes
  in a follow-up PR.

## Tests

| Class | Covers |
|---|---|
| `FilterThenSortBoundsTest` | #1198: the switch for each orderer, `rerank_k`, restricted queries, the ordering restriction, plan metrics, a failing switch, each timeout check. #1219/#1220: row-path results with deletions across read batches, ANN against the exact answer for 1 to 3,000 keys over five sstables and the memtable, timeouts, resource closes. |
| `PlanTest` | The switched soft limit and which restrictions reach the switched scan (#1198, #1219). |
| `OrderingCollectorTest` | #1220's collectors called directly. |
| `AutoResumingNodeScoreIteratorTest` | The timeout check before a graph search resumes. |
| `BM25Test`, `SSTablesIteratedTest`, `SinglePartitionReadCommandCQLTest` | BM25 statistics before ED, the names read with a synthetic column, the single-source names read. |
| `MixedVersionWideRowsTest` | #430: intersections, static column indexes and filtered ANN across SAI versions. |
| `FilterThenSortBoundsTest`, `PlanTest`, `TopKSelectorTest` | #1227: the key skip and its cost, the sort-then-filter fallback, BM25 costs and scoring, the whole-graph ANN search, empty and NaN ordering values. |
| `BM25Test`, `IntersectingPostingListTest`, `IndexInputReaderTest`, `QueryTracingTest` | #1227: BM25 scoring as postings are read, summed term counts before ED, block reads of document lengths. |
| `GenericOrderByUpdateDeleteTest`, `PerQueryHybridVectorOptimizerOptionsTest`, `SinglePartitionReadCommandCQLTest` | #1227: memtable updates to a value with the same term, the clause limit in a forced filter-then-sort, the names read metrics. |
| `StaticPredicateOrderByTest`, `StaticColumnOrderByTest`, `OrderByPerPartitionLimitTest`, `OrderByPerPartitionLimitDistributedTest`, `PrimaryKeyVectorTest`, `VectorColumnPositionsTest`, `PrimaryKeyListUtilTest` | #1227: #1202, static and partition key predicates, PER PARTITION LIMIT, vectors in every column position. `VectorTypeTest.testStaticVectorColumnIndex` and `VectorUpdateDeleteTest.testUpdatedVectorStaticVectorColumnIndex` come from CASSANDRA-20086. |

To run them on a branch:

```
ant testsome -Dtest.name=org.apache.cassandra.index.sai.cql.FilterThenSortBoundsTest
ant testsome -Dtest.name=org.apache.cassandra.index.sai.plan.PlanTest
ant testsome -Dtest.name=org.apache.cassandra.index.sai.disk.vector.OrderingCollectorTest
```

Add `-Dcassandra.sai.latest.version=ga` to run on the newest SAI version. The PR descriptions list the CI runs and
the failures that also fail on the PR head.

The recall assertions of the `VectorSiftSmall*Test` classes are flaky on both #1220 and #1227. In 60 runs of each class
on each head, 41 of 180 failed on #1220 and 47 of 180 on #1227 (Fisher's exact test, p = 0.54).

## Open items

- [#1197](https://github.com/JeremiahDJordan/cassandra/issues/1197) (a planned ANN query with a small `rerank_k`
  fails) is in all five designs and filed separately.
  [#1201](https://github.com/JeremiahDJordan/cassandra/issues/1201) (filter-then-sort drops rows on tables with static
  columns) and [#1202](https://github.com/JeremiahDJordan/cassandra/issues/1202) (ordering by a static vector column
  returns too few rows) are in the first four; #1227 fixes both.
- **The planner and correlated filters.** Without #1227, no design completes a correlated filter at 100k keys and more
  unless the query forces filter-then-sort. #1227 falls back to filter-then-sort after a budget of keys.
- **Under-estimates without a cap.** With #1220, a whole-ring query the planner under-estimates runs as long as
  `datastax/main` does, less 13 to 21%, within the timeout and a few MB of memory. #1227 skips most of those keys for
  int and float orderings; ordered by text, it runs as #1220.
- **BM25 above 100k keys.** #1198 keeps every matching document in the ordered scan; #1219 reads every matching row.
  #1227's planner takes the ordered scan, which keeps max(4 × limit, 1024) documents per segment.
- Follow-ups in all three, unchanged by #1227: the BM25 posting-list intersection can run between timeout checks, and
  the compressed ANN rerank refill has no timeout check (bounded by topK).
