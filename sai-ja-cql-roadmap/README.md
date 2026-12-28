# CQL search and full-text roadmap for SAI `JA`

This proposal explores how Cassandra could rank search results, find phrases and misspellings, page deeply through sorted rows, filter missing values and collections, and combine keyword and vector search on ordinary tables.

[Explore the queries and interactive roadmap](https://jeremiahdjordan.github.io/ai-review-guides/sai-ja-cql-roadmap/)

The proposal builds on the [`poc/sai-ja-format`](https://github.com/JeremiahDJordan/cassandra/tree/poc/sai-ja-format) branch on `JeremiahDJordan/cassandra` (commit [`b26bd2b2997`](https://github.com/JeremiahDJordan/cassandra/commit/b26bd2b2997), 7 commits on `803b9cb9d02`), keeping `Version.LATEST = GA` as the default with opt-in `JA` writes via `-Dcassandra.sai.latest.version=ja`. Five feature branches are implemented and verified on top of `b26bd2b2997`: disjunctive BM25 (§3.1) on [`cql-roadmap/sai-bm25-or`](https://github.com/JeremiahDJordan/cassandra/tree/cql-roadmap/sai-bm25-or) ([`af2b7362ec8`](https://github.com/JeremiahDJordan/cassandra/commit/af2b7362ec8)), phrase and proximity search (§3.2) on [`cql-roadmap/sai-phrases`](https://github.com/JeremiahDJordan/cassandra/tree/cql-roadmap/sai-phrases) ([`80fed95f9c2`](https://github.com/JeremiahDJordan/cassandra/commit/80fed95f9c2)), null predicates, sort null placement and negated analyzed matching (§3.5) on [`cql-roadmap/sai-nulls-not`](https://github.com/JeremiahDJordan/cassandra/tree/cql-roadmap/sai-nulls-not) ([`73b57b5da67`](https://github.com/JeremiahDJordan/cassandra/commit/73b57b5da67)), analyzed token wildcards and normalized ranges/sorts (§3.6) on [`cql-roadmap/sai-token-patterns`](https://github.com/JeremiahDJordan/cassandra/tree/cql-roadmap/sai-token-patterns) ([`9774e3f9f62`](https://github.com/JeremiahDJordan/cassandra/commit/9774e3f9f62)), and exact multi-facet counts (§4.3) on [`cql-roadmap/sai-facets`](https://github.com/JeremiahDJordan/cassandra/tree/cql-roadmap/sai-facets) ([`5148cfca2a2`](https://github.com/JeremiahDJordan/cassandra/commit/5148cfca2a2)). A combined integration branch (`poc/sai-query-enhancements`) combining the pushed branches on top of `poc/sai-ja-format` is being built. See the [format guide](../sai-ja-format/README.md) for the storage design.

Updated 28 December 2026.

## How ranking works

`JA` always stores Block-Max WAND scoring data for analyzed, non-collection text indexes. You can begin using BM25 later without rebuilding the index. Unanalyzed values and numbers omit this scoring data, term frequencies and document lengths.

For each index segment, Cassandra decides whether checking score bounds or directly finding rows containing every search term will save more work. It can stop checking bounds when the first few blocks eliminate too few rows. This choice needs no index option or change to the CQL query planner.

The scoring data adds 2.9%–3.2% to the measured size of `JA` without it. The resulting index remains 48% smaller than `GA` in those measurements. Queries that do not rank by BM25 skip the scoring data.

## Client protocol

New CQL syntax and options can use existing native protocol versions and standard bound values, returning ordinary `ROWS` frames.

Standalone `GROUP BY` and `SELECT FACET(...)` queries return ordinary `ROWS`. Combined queries that return matching rows together with grouped counts (`SELECT ... ORDER BY ... FACET BY ...`) need special handling:

- **Native protocol v4+ (shipped on `cql-roadmap/sai-facets`):** Return the matching rows normally and place the extra counts in `custom_payload["facets"]` as JSON on the first page, reusing the existing map for additional response data. Applications can also issue a standalone `SELECT FACET(...)` query returning a JSON `ROWS` result.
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
8. **Hardening complete, final smoke suite running (`cql-roadmap/sai-deep-paging`, `001aa42e0db`):** Page deeply past 1,000 sorted rows (`ORDER BY col ASC/DESC`) via opt-in `-Dcassandra.sai.enable_deep_paging=true` (default off) using `(lastSortValue, lastPrimaryKey)` inside the standard CQL paging state with bounded memory.
9. **Implemented locally, finishing hardening (`cql-roadmap/sai-pk-queries`; `lint` + 2,161/2,161 targeted green):** Combine `IN` on the full partition key with an indexed filter (`WHERE id IN (1, 2, 3) AND dept = 'sport'`) by dispatching targeted single-partition reads only to the owning replicas, avoiding ring scans and needing no index on `id`.

### Tier 2 — New search options and operators

1. **Implemented on `cql-roadmap/sai-bm25-or` (`af2b7362ec8`, 1 commit on `b26bd2b2997`; `lint`, 830/830 targeted unit/dtest, 828/828 `cqlsh`, and smoke suite 210/210 cells / 27,131 passed, 0 failures):** Match any term or a minimum number via `ORDER BY col BM25 OF '...' LIMIT k WITH bm25_options = {'operator': 'OR' | 'AND', 'minimum_should_match': N | P%}` (default remains conjunctive `AND`), using Block-Max WAND over existing `JA` block-max impacts (zero on-disk format change) with `GA`, `TrieMemtableIndex` and filtered-key BM25 parity, messaging-version wire compatibility with peer version gating, `cqlsh` completions and `NEWS.txt` updates.
2. **Implemented on `cql-roadmap/sai-phrases` (`80fed95f9c2`, based on `poc/sai-ja-format` `b26bd2b2997`; smoke suite 210/210 green):** Find exact phrases (`WHERE body : '"red shoe"'`) and nearby words (`WHERE body : '"red shoe"~2'`, slop `0..65535`) using `WITH OPTIONS = {'index_analyzer': 'standard', 'positions': 'true'}` (zero on-disk overhead when off; quotes preserve existing behavior on indexes without positions).
3. **Implemented locally, finishing hardening (`cql-roadmap/sai-fuzzy-regex-between`; `Operator` `126..127`, `lint` + 828/828 `cqlsh` green):** Match spelling variants with Damerau-Levenshtein `FUZZY 'term'~0|1|2` (counting adjacent character transpositions as 1 edit), patterns with `REGEX` or `RLIKE`, and inclusive ranges with `BETWEEN`.
4. Search several columns together and give selected columns more weight.
5. **Implemented on `cql-roadmap/sai-nulls-not` (`73b57b5da67`, 1 commit on `b26bd2b2997`; `lint`, 84/84 targeted cells / 1,216 tests, and smoke suite 210/210 green):** Filter absent values (`WHERE col IS NULL`, `WHERE col IS NOT NULL`) across all indexed column types using sparse `JA` presence bitsets (zero payload bytes on dense segments, no format version bump), reconcile live rows at command read timestamp (`nowInSec`), exclude rows matching analyzed tokens (`WHERE NOT (body : 'term')`, including null/absent rows) by subtracting posting lists, and control null placement with `ORDER BY col ASC|DESC NULLS FIRST|LAST`, behind `Operator` codes `105..106` and messaging-version peer compatibility gating.
6. **Implemented on `cql-roadmap/sai-token-patterns` (`9774e3f9f62`, 1 commit on `b26bd2b2997`; lint, 2,690/2,690 targeted unit + `test-latest` + `cqlsh` tests, and smoke suite 210/210 green):** Match analyzed tokens with infix `TOKEN_LIKE` (`WHERE body TOKEN_LIKE 'sho%'`, `'s_oe'`, `'s!_oe' ESCAPE '!'`) directly over existing `GA`/`JA` dictionaries and the memtable (normalizing pattern literals without tokenizing, with live-row recheck), and run normalized ranges and ordering (`WHERE NORMALIZED(name) >= 'a' AND NORMALIZED(name) < 'm'`, `ORDER BY NORMALIZED(name) ASC|DESC LIMIT 10`) on non-tokenizing analyzed indexes with normalized reconciliation keys, zero on-disk format changes, `Operator` codes `107..113`, messaging-version compatibility guards, and updated `CREATE/ALTER/DROP USER` and `cqlsh` completion while ordinary `LIKE`, ranges and `ORDER BY` keep their existing semantics.
7. **Implemented locally, finishing hardening (`cql-roadmap/sai-collections-search` & `cql-roadmap/sai-pk-queries`):** Match individual collection elements (`CONTAINS [KEY] LIKE`, `CONTAINS [KEY] < / <= / > / >=`) with a live single-element check, analyze map entries (`ENTRIES(attrs)` + `attrs['color'] : 'dark red'`) using composite `(key, token)` terms with no on-disk format change, allow creating an SAI index on a single-column partition key for cross-partition ranges, `LIKE` and `ORDER BY` (while plain `id = 5` keeps routing directly to the partition key), and allow partition-key equality inside `OR`.

### Tier 3 — New queries and result columns

1. Return relevance scores and highlighted passages. Scores can arrive in Phase 1, with snippets following in Phase 3.
2. Suggest completions with approximate counts.
3. **Implemented on `cql-roadmap/sai-facets` (`5148cfca2a2`, 3 commits on `b26bd2b2997`; all 3 commits individually compiled on JDK 11, `lint`, targeted `test`/`test-latest`/`jvm-dtest`, and smoke suite 210/210 green):** Standalone `SELECT FACET(...)` (value facets with optional `TOP N` / `INCLUDE MISSING`, numeric/temporal `RANGES (...)`, and `QUERIES (...)` filter facets returning a JSON `ROWS` result), combined `SELECT ... FROM t WHERE ... FACET BY ...` returning rows alongside exact facet counts in `custom_payload["facets"]` (native protocol v4+, first page only, deterministic `WHERE` predicates, respecting `UNMASK` on masked columns), an opt-in fast `JA` dictionary/term-frequency path under `-Dcassandra.sai.enable_count_pushdown=true` when provably exact with transparent fallback to exact live-row counting, and `facet_buckets_size` (default 1/1024 heap) plus combined `query_filters` guardrails.
4. Combine keyword and vector search using reciprocal rank fusion or weighted scores.
5. Sort by multiple scalar columns (`ORDER BY col1 ASC, col2 DESC`) via filter-then-sort on selective filters or streaming the first column and sorting each tie group with keyset paging.
6. **Design finalized (implementation starting):** Exact geospatial indexing on `JA` for stored points, lines and polygons (`PointType`, `LineStringType`, `PolygonType`, moving beyond approximate float-precision `vector<float, 2>` `GEO_DISTANCE` thresholds). Reuses `JA`'s 1-D numeric dictionary with 8-byte Z-order `(lat, lon)` keys (zero new on-disk format parts, zero row-proportional heap over `ChunkCache` / network storage and local SSD), supporting `GEO_WITHIN`, `GEO_WITHIN_BOX`, later `GEO_INTERSECTS`/`GEO_CONTAINS`, exact nearest-first `ORDER BY GEO_DISTANCE(col, point)` with `LIMIT` and paging, distance projection, combined SAI filters, and later map-cell heatmap counts building on facets (§4.3).
7. **Planned (scheduled after current `JA` query features converge):** Optional trigram index on `JA` (off by default because of index size and write cost) indexing 3-character pieces (plus an end mark for short suffixes) on literal text columns and optionally analyzed token dictionaries for `TOKEN_LIKE`. Intersects rare-piece posting lists and post-filters the stored row so `LIKE '%word%'`, `TOKEN_LIKE` and `REGEX` with at least 3 consecutive fixed literal characters stay exact, with a cap for very long values that keeps capped rows as candidates so `LIKE` remains exact; patterns without 3 consecutive fixed characters and `FUZZY` continue using the dictionary automaton walk.

## Delivery plan

First, agree on the `JA` storage layout (including present-row bitsets), how nodes check feature support and how replicas receive BM25 options.

Seven tracks can then proceed as their dependencies are ready. They cover storage, pattern matching, ranking, phrase search, multi-column indexes, result columns and counts, and combining results across replicas.

The interactive roadmap shows the dependencies and 27 delivery items across four phases:

- **Implemented on `poc/sai-ja-format` (`b26bd2b2997`):** Five Tier 1 capabilities (§2.1–§2.5).
- **Implemented on `cql-roadmap/sai-bm25-or` (`af2b7362ec8`, 1 commit):** Disjunctive `OR` & `minimum_should_match` BM25 (§3.1; `lint`, 830/830 targeted unit/dtest, 828/828 `cqlsh`, and smoke suite 210/210 cells / 27,131 passed, 0 failures).
- **Implemented on `cql-roadmap/sai-phrases` (`80fed95f9c2`):** Phrase & Proximity Search (§3.2; smoke suite 210/210 green).
- **Implemented on `cql-roadmap/sai-nulls-not` (`73b57b5da67`, 1 commit):** Null Predicates, Sort Null Placement & Negated Analyzed Matching (§3.5; `lint`, 84/84 targeted cells / 1,216 tests, and smoke suite 210/210 green).
- **Implemented on `cql-roadmap/sai-token-patterns` (`9774e3f9f62`):** Analyzed Token Wildcards & Normalized Ranges/Sorts (§3.6; lint, 2,690/2,690 targeted unit + `test-latest` + `cqlsh` tests, and smoke suite 210/210 green).
- **Implemented on `cql-roadmap/sai-facets` (`5148cfca2a2`, 3 commits):** Exact Multi-Facet Counts (§4.3; all 3 commits compiled individually on JDK 11, `lint`, targeted `test`/`test-latest`/`jvm-dtest`, and smoke suite 210/210 green).
- **Integration branch & in-flight tracks:** Combined integration branch `poc/sai-query-enhancements` (combining the pushed branches on top of `poc/sai-ja-format`) is being built and combined. Deep Keyset Paging (§2.8, `cql-roadmap/sai-deep-paging`, `001aa42e0db`) completed hardening with final smoke suite running; `BETWEEN`/`REGEX`/`FUZZY` (§3.3, `cql-roadmap/sai-fuzzy-regex-between`), Analyzed Map `ENTRIES` & Collection Search (§3.7, `cql-roadmap/sai-collections-search`), and Partition-Key SAI Queries (§2.9, §3.7, `cql-roadmap/sai-pk-queries`) are implemented locally and finishing hardening.
- **Starting & planned:** Geospatial Indexing (§4.6) is starting implementation (8-byte Z-order keys in `JA`'s 1-D numeric dictionary, zero new format parts), and the Optional Trigram Index (§4.7) is planned after current `JA` query features converge.

## Future investigations (after roadmap)

These are post-roadmap research items and are not part of Phase 1–3 delivery commitments.

1. **Deep paging for `ORDER BY ... BM25 OF ...`:** Unlike scalar sorting, BM25 scores depend on query terms and corpus statistics while Cassandra paging stays stateless across coordinators. The leading design freezes page 1's average document length and per-term IDF floats alongside `(lastScore, lastPK)` in the CQL paging state, applying `(lastScore, lastPK)` as an upper-bound ceiling with O(page size) memory and zero server-side state. Open questions include practical depth caps (because Block-Max WAND skips low-scoring blocks rather than blocks strictly above the ceiling) and whether lightweight per-block minimum bounds or segment hints justify extra metadata.
2. **Deep paging for `ORDER BY ... ANN OF [...]`:** Vector graphs (HNSW and DiskANN) lack a closed-form seek to an arbitrary similarity distance and lose recall at deep offsets. The leading stateless option carries `(lastSimilarity, lastPK)` in the CQL paging state and transitions from graph search on shallow pages to a SIMD scan over compressed vectors (PQ or BQ) on deep pages, reranking full-precision vectors only for that page (with an open question for segments without a separate flat compressed-vector table, such as inline quantized graph edges or uncompressed graphs). A stateful alternative to benchmark against it is a short-lived, TTL-bounded resumable graph cursor cache on replicas, trading lower per-page CPU against server-side state, visited-bitset memory accounting, searcher contention and SSTable reference pinning across compactions.
