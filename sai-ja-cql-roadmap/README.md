# SAI `JA` CQL Search and Full-Text Roadmap

Interactive design proposal and 7-track parallel execution roadmap:
<https://jeremiahdjordan.github.io/ai-review-guides/sai-ja-cql-roadmap/>

Updated 27 December 2026. Grounded in standard Cassandra CQL grammar (`Parser.g`, `Operator.java`, `SelectStatement.java`, `StatementRestrictions.java`, `CreateIndexStatement.java`, `SelectOptions.java`) and the **upcoming `JA` v4 + Block-Max WAND iteration** (`V10OnDiskFormat`, `V10Bm25Scorer`, `V10Bm25Impacts`, `V10UpperTrie`, `DfaLiveTable`, `V10DictionaryReader`, `V10PostingsWriter`, `V10PageChecksums`, `InlinePageCheck`).

> **Version clarity:** This proposal builds on the upcoming `JA` v4 + Block-Max WAND iteration, not the earlier `1c9d796200e` snapshot on `poc/sai-ja-format` documented on the companion [SAI GA & JA On-Disk File Formats](../sai-ja-format/README.md) page. That earlier snapshot does not yet include `V10Bm25Scorer`, `V10Bm25Impacts`, `DfaLiveTable`, `InlinePageCheck`, or `DIR_FLAG_HAS_POSITIONS`. Changing `Version.LATEST` from `GA` to `JA` remains an **open decision** (`GA` stays the default until explicitly changed).

## CQL Grammar vs Native Protocol Impact

- **Zero native protocol version change** for every Tier 1 feature, every Tier 2 feature, and 3 out of 4 Tier 3 areas (`BM25_SCORE`/`SIMILARITY_SCORE`, `SNIPPET`, `SUGGEST`, standalone `GROUP BY`/`SELECT FACET(...)`, and `RRF`/`HYBRID`). New CQL syntax strings use standard bind types and return standard `ROWS` frames; client driver query-builder DSL updates are optional convenience only.
- **Combined multi-result queries (such as `SELECT ... ORDER BY ... FACET BY ...`):**
  - **Native protocol v4/v5:** Deliver secondary result data (facet buckets, etc.) via the existing `custom_payload` map (zero protocol version bump; works on all existing v4/v5 drivers), or execute a separate `SELECT FACET(...)` query returning standard `ROWS`.
  - **Native protocol v6+:** Introduce a **generic multi-result-set `RESULT` kind** (not facet-specific) carrying one primary `ROWS` result set plus one or more typed, named secondary `ROWS` result sets. Keeping the frame generic benefits other Cassandra features as well, including combined `FACET BY` hits + bucket tables, `BATCH` per-statement LWT/CAS results, `SELECT` + `SUGGEST` or query telemetry, and multi-statement or diagnostic payloads.

## Overview

SAI format **`JA`** (`V10OnDiskFormat`) combines four primitives on standard Cassandra tables:

1. **Unified page-aligned two-section dictionary** (`V10UpperTrie`, `V10BlockCodec`, `V10StringLeafBlock`, `V10NumericLeafBlock`, `V10SectionB`) with an optional single-pass numeric auxiliary pyramid.
2. **Streaming PFOR-128 postings with Pareto Block-Max WAND** (`V10PostingsWriter`, `V10PostingList`, `V10Bm25Impacts`, `V10Bm25Scorer`) and reserved `DIR_FLAG_HAS_POSITIONS` (`1 << 3`).
3. **Direct DFA-guided upper-trie traversal and 8-entry restart-bucket skipping** (`V10UpperTrie.collectAutomatonBlocks`, `DfaLiveTable`, `V10StringLeafBlock.scanAutomatonTerms`).
4. **Chunk-cache-native integrity and batch prefetching** (`V10PageChecksums`, `InlinePageCheck`, `V10DictionaryReader.probeTermsToLeaves`, `askLeafBlocks`, `askExternalPostings`, `setEncodedNorms`).

## Rollout Tiers

### Tier 1: Zero New CQL Syntax (Zero Native Protocol Change)

1. **Block-Max WAND for conjunctive `BM25 OF`** (live on opt-in `JA` v4; changing `Version.LATEST` from `GA` to `JA` remains an open decision).
2. **Filtered BM25 (`WHERE ... ORDER BY BM25`)** using segment-local filter bitsets inside `V10Bm25Scorer`, enforcing multi-SSTable overwrite safety.
3. **DFA-accelerated `LIKE`** wiring existing `collectAutomatonBlocks` and `DfaLiveTable` into `V10DictionaryReader.rangeMatch` and `OrderedPostingsIterator`.
4. **Literal string ranges (`<, <=, >, >=`) and `ORDER BY text_col ASC/DESC`** lifting regular-column restrictions on static/PK columns and adding `inet` decoding (`BETWEEN` is placed in Tier 2 as zero-wire parser sugar).
5. **`COUNT(*)` pushdown** over `V10SectionB` and numeric `auxLevelCounts`, strictly separating provably exact zero-base-read invariants from minimal-column reconciled reads and explicit approximate opt-in.
6. **Optional `'compression'` index option and 16 KiB per-segment Zstd dictionaries** via `ZstdDictTrainer` stored page-checksummed in `TERMS_DATA`.
7. **1-byte `SmallFloat` norms, per-load 4 KiB CRC32C (`PageCheck`), and single-wait multi-term `Prefetches`** wired into `V10LiteralIndexSearcher.orderByBM25`.

### Tier 2: Low-Friction CQL Grammar / `WITH` Extensions (Zero Native Protocol Change)

1. **Disjunctive (`OR`) and `minimum_should_match` BM25** via `WITH bm25_options = {'operator': 'or', 'minimum_should_match': '2'}` (extensible bitflag serializer on `RowFilter`), pivot-based Block-Max WAND, `df == 0` guards, and optional Phase 3 global IDF pre-flight RPC.
2. **Phrase and proximity search** activating `DIR_FLAG_HAS_POSITIONS` behind `'positions': 'true'`, exposed via `PHRASE(col, query, slop)` and `WITH bm25_options = {'match_type': 'phrase', 'slop': 3}`.
3. **Fuzzy (`~1`, `~2`), `REGEX`/`RLIKE`, and `BETWEEN`** riding `Expression.Op.AUTOMATON` with mandatory determinization, edit-distance, minimum-length, and term-expansion guardrails.
4. **Multi-column composite SAI `(title, body)` and field boosts** reusing existing multi-target `CREATE CUSTOM INDEX` parsing, 1-byte `fieldId` prefixes inside one `TERMS_DATA` + `POSTING_LISTS` pair, `setEncodedNorms`, and weighted BM25 / BM25F.

### Tier 3: CEP Scope (v4/v5 `custom_payload` and v6+ Generic Multi-Result `RESULT` Kind for Dual-Result `FACET BY`)

1. **Score projection (`BM25_SCORE`, `SIMILARITY_SCORE`) and `SNIPPET` highlighting** (score projection fast-tracks in Phase 1 with zero wire or protocol changes by exposing existing `syntheticScoreColumn`; `SNIPPET` runs on the coordinator over final top-K rows).
2. **Prefix autocomplete and term suggestions (`SELECT SUGGEST(...)`)** over `visitPrefix` / `visitAutomaton` with explicit approximate-count semantics and standard `ROWS` responses.
3. **Faceted counts and range buckets** (`GROUP BY indexed_col` and `SELECT FACET(...)` return standard `ROWS` with zero protocol change; combined dual-result `FACET BY` uses existing `custom_payload` on native protocol v4/v5 and a generic multi-result-set `RESULT` kind on v6+ shared with LWT batches, query telemetry, and diagnostic payloads).
4. **Hybrid Vector + BM25 fusion (`ORDER BY RRF(...)` / `HYBRID(...)`)** starting with scale-invariant coordinator dual-top-K Reciprocal Rank Fusion before optional single-RPC replica fusion, returning standard `ROWS` frames.

## Parallel Execution Summary

- **Phase 0 (Must-Serialize Prerequisites):** `JA` on-disk flag/attribute freeze (`Version.LATEST` cutover from `GA` to `JA` is an open decision), `MessagingService`/`RowFilter`/`StorageCompatibilityMode` peer-guard registry, and extensible `BM25Options` bitflag serializer.
- **Tracks A through G (Independent Parallel Execution):** Storage & I/O (`A`), Automaton Query Engine (`B`), WAND Scorer (`C`), Positional Postings (`D`), Composite SAI (`E`), Projections & Count Pushdown (`F`), and Coordinator Search Aggregations (`G`) across Phases 1 through 3 (19 total deliverables).
