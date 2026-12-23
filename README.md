# AI review guides

Guides for reviewing large changes with AI reviewers and human reviewers. Each guide says what the change is, where
to start, what each part changes and what to check in it. Triage reports list open work and what to do with it.
Design comparisons weigh several proposals for one feature.

Read them as web pages: <https://jeremiahdjordan.github.io/ai-review-guides/>

| Guide | Change |
|---|---|
| [Apache SAI fixes restored on DataStax main-5.0](sai-apache-ports/README.md) | 107 commits that bring Apache Cassandra's Storage-Attached Index fixes into DataStax's Cassandra 5.0 line, with a [one-page overview](https://jeremiahdjordan.github.io/ai-review-guides/sai-apache-ports/overview.html) of what was missing and the [audit report](https://jeremiahdjordan.github.io/ai-review-guides/sai-apache-ports/audit-report.html) behind them |
| [SAI filter-then-sort: #1198, #1220 and #1227](sai-filter-then-sort/README.md) | Alternative changes to the SAI filter-then-sort key cap of [datastax/cassandra#2849](https://github.com/datastax/cassandra/pull/2849): fixes to its cap and switch, row-based top-k and streamed ANN keys with no cap, or that design with key skipping, plan cost and fallback changes, and a whole-graph ANN search, with the [benchmark report](https://jeremiahdjordan.github.io/ai-review-guides/sai-filter-then-sort/benchmarks.html) comparing them |
| [SAI lazy posting list merge: #2259](sai-lazy-range-merge/README.md) | Two commits in [JeremiahDJordan/cassandra#2259](https://github.com/JeremiahDJordan/cassandra/pull/2259) ([#2258](https://github.com/JeremiahDJordan/cassandra/issues/2258)), on top of [#2445](https://github.com/JeremiahDJordan/cassandra/pull/2445): above 8,192 terms the merge reads the posting lists in windows of rows and keeps none of them open ([interactive visualization](https://jeremiahdjordan.github.io/ai-review-guides/sai-lazy-range-merge/)) |
| [JSON document index: five alternatives](json-index-alternatives/README.md) | Five AI-written proposals for indexing JSON documents in Cassandra (HCD-740), compared with the detached Lucene index of [eolivelli/cassandra#280](https://github.com/eolivelli/cassandra/pull/280): what each costs at 5 to 20 TB per node and up to 300 nodes, how each keeps its consistency level, a recommended direction and the tests to run first ([comparison](https://jeremiahdjordan.github.io/ai-review-guides/json-index-alternatives/)) |
| [JSON document index: proposed direction](json-index-proposal/README.md) | One direction out of the five alternatives: a Lucene segment per sstable inside SAI, with the document semantics and query language of the existing design, an answer to the reasons against it, and the limits a prototype has to meet ([proposal](https://jeremiahdjordan.github.io/ai-review-guides/json-index-proposal/)) |
| [Fork issue triage, 25 November 2026](fork-issue-triage/README.md) | The open bug reports on the [JeremiahDJordan/cassandra](https://github.com/JeremiahDJordan/cassandra/issues) fork grouped by area, with duplicates, merge proposals and the issues already fixed upstream |
