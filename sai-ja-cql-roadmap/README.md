# CQL search and full-text roadmap for SAI `JA`

This proposal explores how Cassandra could rank search results, find phrases and misspellings, and combine keyword and vector search on ordinary tables.

[Explore the queries and interactive roadmap](https://jeremiahdjordan.github.io/ai-review-guides/sai-ja-cql-roadmap/)

The proposal builds on the upcoming `JA` index format. `GA` remains the default unless that decision changes. See the [format guide](../sai-ja-format/README.md) for the storage design.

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

1. Rank text with BM25 and skip groups that cannot reach the top results.
2. Apply safe `WHERE` filters while ranking.
3. Speed up `LIKE` by skipping impossible matches.
4. Extend indexed sorting to more column types.
5. Count directly from the index when the result is provably exact.
6. Compress repeated values with an optional 16 KiB Zstd dictionary.
7. Check pages on load, fetch several terms together and optionally store shorter document lengths.

### Tier 2 — New search options and operators

1. Match any term or a minimum number using `WITH bm25_options`.
2. Find phrases and nearby words using an index that stores word positions.
3. Match spelling variants with `FUZZY`, patterns with `REGEX` or `RLIKE`, and inclusive ranges with `BETWEEN`.
4. Search several columns together and give selected columns more weight.

### Tier 3 — New queries and result columns

1. Return relevance scores and highlighted passages. Scores can arrive in Phase 1, with snippets following in Phase 3.
2. Suggest completions with approximate counts.
3. Group results by category or numeric range, separately or alongside matching rows.
4. Combine keyword and vector search using reciprocal rank fusion or weighted scores.

## Delivery plan

First, agree on the `JA` storage layout, how nodes check feature support and how replicas receive BM25 options.

Seven tracks can then proceed as their dependencies are ready. They cover storage, pattern matching, ranking, phrase search, multi-column indexes, result columns and counts, and combining results across replicas.

The interactive roadmap shows the dependencies and 19 delivery items across four phases.
