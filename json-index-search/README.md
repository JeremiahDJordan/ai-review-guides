# JSON document index: searching

Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/json-index-search/>

Searches for the two [prototypes of a JSON index](../json-index-prototypes/README.md) (HCD-740): parts of a string (`$like`),
typing errors (`$fuzzy`), words (`$match`), ranked text (`$search`), and vectors with a filter. The first use is finding the
text passages from which an AI model answers, the next one is the site of a shop. AI agents build and measure it, and other
AI models reviewed the plan. State of the morning of 25 December 2026.

- **What works.** Patterns and typing errors work in the tests of both designs, on three replicas with Lucene in SAI. Ranked
  text answers in tests on one node with Lucene in SAI, and is being built for SAI's own structures. Vector search with a filter
  is being built. Words and vectors in one answer, counts and boosts are planned.
- **What it costs.** The start of a string and typing errors take up to 2 ms of CPU in a segment of 5.9 million products. A
  wildcard in front takes 50 to 450 ms, or 0.5 to 8 with keys of three characters. Two frequent words take about 11 s on a node of
  10 billion rows, computed. Patterns were measured on a shared virtual machine under load.
- **The cluster.** One request for each node instead of one for each token range, about 200 instead of 6,304 with 200 nodes, by a
  simulation. It is built on a branch and not measured in a cluster.
- **Open question.** Should a table with many tenants be stored by tenant? A search would ask 2 nodes instead of 200, and a single
  busy tenant would have three nodes for its load.
