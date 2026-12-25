# JSON document index: searching

Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/json-index-search/>

Searches for the two [prototypes of a JSON index](../json-index-prototypes/README.md) (HCD-740): parts of a string (`$like`),
typing errors (`$fuzzy`), words (`$match`), ranked text (`$search`), and vectors with a filter. The first use is finding the
text passages from which an AI model answers, the next one is the site of a shop. AI agents build and measure it, and other
AI models reviewed the plan. State of 25 December 2026, 12:45, US Central time.

- **What works.** Patterns, typing errors, ranked text and search while typing work in the tests of both designs, on one node and
  on three replicas. Three AI reviewers read each design and two checked the corrections, and found no missing or wrong row. Both
  gave the same answers to all 2,760 queries of a small try. Vector search with a filter passes its tests beside SAI's own
  structures and isn't built for Lucene in SAI yet. Words and vectors in one answer, counts and boosts are planned.
- **On x86.** Both designs run these searches on a quiet x86 host until about 16:30. Those numbers will replace the ones here.
- **Vectors with a filter.** The nearest 25 of a million passages took 5 to 88 ms of CPU, and 97 to 100 of the nearest 100 were
  found, on a machine under load.
- **How many vectors fit on a node.** About 60 million today, because their codes are on the Java heap. Codes of 64 bytes and one
  setting give about 230 million. With the codes in a file, which is being built, a node can have 5 TB for narrow filters. Wide
  filters then meet the next limit, the number of segments. All computed from measured bytes for each vector.
- **Questions in plain words.** 20 questions took 45 ms of CPU in the middle and 183 at worst over 40 million rows, and 27 and 42
  with a filter that keeps 1%, under load. For a billion rows on a node that is 0.4 to 0.6 s and 2.5 to 3.4 s without a filter,
  computed, so a cluster of such nodes answers some 50 to 80 a second.
- **What it costs.** The start of a string and typing errors take up to 2 ms of CPU in a segment of 5.9 million products. A
  wildcard in front takes 50 to 450 ms, or 0.5 to 8 with keys of three characters. Two frequent words take about 11 s on a node of
  10 billion rows, computed. Patterns were measured on a shared virtual machine under load.
- **The cluster.** One request for each node instead of one for each token range, about 200 instead of 6,304 with 200 nodes, by a
  simulation. It is built in both designs and passes its tests, and is not measured in a cluster.
- **Open question.** Should a table with many tenants be stored by tenant? A search would ask 2 nodes instead of 200, and a single
  busy tenant would have three nodes for its load.
