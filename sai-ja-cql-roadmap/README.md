# CQL search and full-text roadmap for SAI `JA`

This proposal explores how Cassandra could rank search results, find phrases and misspellings, page deeply through sorted rows, filter missing values and collections, and combine keyword and vector search on ordinary tables.

[Explore the queries and interactive roadmap](https://jeremiahdjordan.github.io/ai-review-guides/sai-ja-cql-roadmap/)

The proposal builds on the [`poc/sai-ja-format`](https://github.com/JeremiahDJordan/cassandra/tree/poc/sai-ja-format) branch on `JeremiahDJordan/cassandra` (commit [`b26bd2b2997`](https://github.com/JeremiahDJordan/cassandra/commit/b26bd2b2997), 7 commits on `803b9cb9d02`), keeping `Version.LATEST = GA` as the default with opt-in `JA` writes via `-Dcassandra.sai.latest.version=ja`. See the [format guide](../sai-ja-format/README.md) for the storage design.

Updated 27 December 2026.

## How ranking works

`JA` always stores Block-Max WAND scoring data for analyzed, non-collection text indexes. You can begin using BM25 later without rebuilding the index. Unanalyzed values and numbers omit this scoring data, term frequencies and document lengths.

For each index segment, Cassandra decides whether checking score bounds or directly finding rows containing every search term will save more work. It can stop checking bounds when the first few blocks eliminate too few rows. This choice needs no index option or change to the CQL query planner.

The scoring data adds 2.9%–3.2% to the measured size of `JA` without it. The resulting index remains 48% smaller than `GA` in those measurements. Queries that do not rank by BM25 skip the scoring data.

## Client protocol

New CQL syntax and options can use existing native protocol versions and standard bound values, returning ordinary `ROWS` frames.

Standalone `GROUP BY` and `SELECT FACET(...)` queries return ordinary `ROWS`. Combined queries that return matching rows together with grouped counts (`SELECT ... ORDER BY ... FACET BY ...`) need special handling:

- **Native protocol v4/v5:** Return the matching rows normally and place the extra counts in `custom_payload`, an existing map for additional response data. Applications can also issue a separate query for the counts.
- **Proposed native protocol v6+:** Add a generic multi-result `RESULT` kind carrying a primary `ROWS` result and one or more named, typed secondary `ROWS` results. Other features returning several result sets (such as per-statement LWT batch results, query suggestions or telemetry, and diagnostic payloads) could share the same mechanism.

## What `JA` provides

- An ordered dictionary for finding strings and numeric ranges.
- Lists of matching rows with scoring information for skipping uncompetitive results.
- Pattern matching that skips groups of values that cannot match.
- Page checks and batched reads that reduce waits on network storage.

## Rollout tiers

### Tier 1 — Existing CQL syntax

1. **Implemented on `poc/sai-ja-format` (`b26bd2b2997`):** Rank text with always-on Pareto Block-Max WAND and skip-only runtime impact bypass.
2. **Implemented on `poc/sai-ja-format` (`b26bd2b2997`):** Apply safe `WHERE` filters while ranking via in-WAND segment candidate bitsets.
3. **Implemented on `poc/sai-ja-format` (`b26bd2b2997`):** Full `LIKE` patterns (`%abc`, `%abc%`, `a_b%c`, `ESCAPE`) with DFA-guided upper-trie scans and cancellation checkpoints.
4. **Literal ranges implemented on `poc/sai-ja-format` (`b26bd2b2997`):** Literal string range queries (`<`, `<=`, `>`, `>=`) on plain non-analyzed strings; extending indexed sorting to static/primary-key columns and `inet` remains planned.
5. **Single predicate implemented on `poc/sai-ja-format` (`b26bd2b2997`):** Opt-in exact single-predicate `COUNT(*)` pushdown (`-Dcassandra.sai.enable_count_pushdown=true`, default `false`); extending exact pushdown to arbitrary `AND`/`OR` filters via segment row-ID bitsets remains planned.
6. Compress repeated values with an optional 16 KiB Zstd dictionary.
7. Check pages on load, fetch several terms together and optionally store shorter document lengths.
8. Page deeply past 1,000 sorted rows (`ORDER BY col ASC/DESC`) using `(lastSortValue, lastPrimaryKey)` inside the standard CQL paging state with bounded memory.
9. Combine `IN` on the full partition key with an indexed filter (`WHERE id IN (1, 2, 3) AND dept = 'sport'`) by dispatching targeted single-partition reads only to the owning replicas, avoiding ring scans and needing no index on `id`.

### Tier 2 — New search options and operators

1. Match any term or a minimum number using `WITH bm25_options`.
2. **In active development:** Find phrases and nearby words using an index that stores word positions.
3. Match spelling variants with `FUZZY` (counting adjacent character transpositions as 1 edit), patterns with `REGEX` or `RLIKE`, and inclusive ranges with `BETWEEN`.
4. Search several columns together and give selected columns more weight.
5. Filter absent values (`IS NULL`, `IS NOT NULL`) across all indexed column types using a compact per-segment present-row bitset, exclude rows matching analyzed tokens (`NOT (col : 'term')`, including null rows) by subtracting posting lists, and control null placement with `ORDER BY ... NULLS FIRST | NULLS LAST`.
6. Run prefix and wildcard patterns over analyzed text tokens, and run normalized range, pattern and sort queries on non-splitting normalizers without altering raw-byte CQL comparisons.
7. Match individual collection elements (`CONTAINS LIKE`, `CONTAINS BETWEEN`) with a live single-element check, analyze map entries (`ENTRIES(attr)` + `attr['color'] : 'red'`) using composite `(key, token)` terms with no on-disk format change, allow creating an SAI index on a single-column partition key for cross-partition ranges, `LIKE` and `ORDER BY` (while plain `id = 5` keeps routing directly to the partition key), and allow partition-key equality inside `OR`.

### Tier 3 — New queries and result columns

1. Return relevance scores and highlighted passages. Scores can arrive in Phase 1, with snippets following in Phase 3.
2. Suggest completions with approximate counts.
3. **In active development:** Group results by category or numeric range (exact multi-facet counts), separately or alongside matching rows, supporting multiple facets in one read, an absent-value bucket, count-then-term ordering and more than 1,000 distinct values.
4. Combine keyword and vector search using reciprocal rank fusion or weighted scores.
5. Sort by multiple scalar columns (`ORDER BY col1 ASC, col2 DESC`) via filter-then-sort on selective filters or streaming the first column and sorting each tie group with keyset paging.
6. **Design proposal in progress:** Exact geospatial indexing on `JA` for stored points, lines and polygons (`PointType`, `LineStringType`, `PolygonType`, moving beyond approximate float-precision `vector<float, 2>` `GEO_DISTANCE` thresholds), supporting circle, bounding-box and polygon (with holes) filters, `intersects`/`within` on shapes, exact nearest-first `ORDER BY` with `LIMIT` and paging, distance projection, combined SAI filters, and later map-cell heatmap counts building on facets (§4.3). Format evaluation is currently underway comparing space-filling-curve-sorted `JA` blocks with per-block bounding boxes and upper box levels against a 2-D BKD tree across `ChunkCache` / network storage and local SSD with zero row-proportional heap.

## Delivery plan

First, agree on the `JA` storage layout (including present-row bitsets), how nodes check feature support and how replicas receive BM25 options.

Seven tracks can then proceed as their dependencies are ready. They cover storage, pattern matching, ranking, phrase search, multi-column indexes, result columns and counts, and combining results across replicas.

The interactive roadmap shows the dependencies and 26 delivery items across four phases. Five Tier 1 capabilities (§2.1–§2.5) are implemented and verified on `poc/sai-ja-format` (`b26bd2b2997`); **Phrase & Proximity Search (§3.2)** and **Exact Multi-Facet Counts (§4.3)** are currently in active development on top of `b26bd2b2997`, and **Geospatial Indexing (§4.6)** has a design proposal in progress.

## Future investigations (after roadmap)

These are post-roadmap research items and are not part of Phase 1–3 delivery commitments.

1. **Deep paging for `ORDER BY ... BM25 OF ...`:** Unlike scalar sorting, BM25 scores depend on query terms and corpus statistics while Cassandra paging stays stateless across coordinators. The leading design freezes page 1's average document length and per-term IDF floats alongside `(lastScore, lastPK)` in the CQL paging state, applying `(lastScore, lastPK)` as an upper-bound ceiling with O(page size) memory and zero server-side state. Open questions include practical depth caps (because Block-Max WAND skips low-scoring blocks rather than blocks strictly above the ceiling) and whether lightweight per-block minimum bounds or segment hints justify extra metadata.
2. **Deep paging for `ORDER BY ... ANN OF [...]`:** Vector graphs (HNSW and DiskANN) lack a closed-form seek to an arbitrary similarity distance and lose recall at deep offsets. The leading stateless option carries `(lastSimilarity, lastPK)` in the CQL paging state and transitions from graph search on shallow pages to a SIMD scan over compressed vectors (PQ or BQ) on deep pages, reranking full-precision vectors only for that page (with an open question for segments without a separate flat compressed-vector table, such as inline quantized graph edges or uncompressed graphs). A stateful alternative to benchmark against it is a short-lived, TTL-bounded resumable graph cursor cache on replicas, trading lower per-page CPU against server-side state, visited-bitset memory accounting, searcher contention and SSTable reference pinning across compactions.
