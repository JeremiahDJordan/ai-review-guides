# JSON document index: searching

Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/json-index-search/>

Searches for the two [prototypes of a JSON index](../json-index-prototypes/README.md) (HCD-740): parts of a string (`$like`),
typing errors (`$fuzzy`), words (`$match`), ranked text (`$search`), and vectors with a filter. The first use is finding the
text passages from which an AI model answers, the next one is the site of a shop. AI agents build and measure it, and other
AI models reviewed the plan. State of 25 December 2026, 14:15, and of the slow filters 19:45, US Central time.

- **Both on x86.** Each design ran once over 40 million rows on the same quiet host. 11,466 of 11,467 queries gave the same rows
  in the same order, and one was refused in both. Without writes most searches for words take the same time. A question in plain
  words took 94 and 95 ms (Lucene in SAI and SAI's own structures), typing three letters of a title 2.8 ms in both.
- **Beside writes, 16 clients.** 114 and 230 searches a second.
- **What isn't good.** SAI's own structures are slow at filters. Words in stock took 153 ms against 26, and the newest rows for a
  user in 500 groups 34 against 1.1. Lucene in SAI is slow at words beside writes. Two letters typed took 270 ms against 92 in the
  long texts. Both are being worked on.
- **Why the own structures are slower.** Without writes they are more than 25% slower in 34 of 104 kinds and faster in 14. 23 of the
  34 are one search in variations, rows for a user in 100 or 500 groups. The search code was the reason, not the files. Corrected
  since, words for a user in 500 groups take 4 to 7 ms instead of 24 to 37, and words in stock 5 instead of 35. That is with 8
  million rows on a shared virtual machine, and not through all tests and reviews. Only a second run on x86 will tell how it stands
  beside Lucene in SAI. A word anywhere in a title stays slower by the form of the files, unless it has keys of three characters.
- **Loading at full speed.** 68,000 and 65,000 rows a second, with 6,911 and 17,888 writes that took too long and were sent again.
- **A billion rows on a node, computed.** A question without a filter takes about 1.4 s of CPU, so a cluster of such nodes answers
  some 25 a second.
- **What works.** Patterns, typing errors, ranked text and search while typing work in both designs, on one node and on three
  replicas. Vector search with a filter is part of the branch of SAI's own structures and in review. It isn't built for Lucene in
  SAI yet. Words and vectors in one answer, counts and boosts are planned.
- **Vectors.** With a filter the nearest 25 of a million passages took 5 to 88 ms of CPU on a machine under load. A node holds about
  60 million vectors today, because their codes are on the Java heap. Codes of 64 bytes give about 230 million, computed. Codes in a
  file are built as a setting, and with them a node can have 5 TB for narrow filters, computed.
- **The cluster.** One request for each node instead of one for each token range, about 200 instead of 6,304 with 200 nodes, by a
  simulation. It is built in both designs and passes its tests, and is not measured in a cluster.
- **Open question.** Should a table with many tenants be stored by tenant? A search would ask 2 nodes instead of 200, and a single
  busy tenant would have three nodes for its load.
