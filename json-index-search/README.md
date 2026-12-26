# JSON document index: searching

Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/json-index-search/>

Searches for the two [prototypes of a JSON index](../json-index-prototypes/README.md) (HCD-740): parts of a string (`$like`),
typing errors (`$fuzzy`), words (`$match`), ranked text (`$search`), and vectors with a filter. The first use is finding the
text passages from which an AI model answers, the next one is the site of a shop. AI agents build and measure it, and other
AI models reviewed the plan. State of 26 December 2026, 3:30, US Central time.

- **Both on x86, second run.** Each design ran once over 40 million rows on the same quiet host, on one node without replicas.
  Differences below about a third mean little. The two are about level now. Without writes Lucene in SAI is more than 25% faster in
  14 of 110 kinds of search and SAI's own structures in 17. In the first run it was 34 and 14 of 104. With nothing cached it is 21
  and 14 of 85.
- **Beside writes, 16 clients.** 188 to 196 searches a second with Lucene in SAI and 248 to 274 with SAI's own structures.
- **The answers.** The same rows in the same order in 12,703 of 12,705 queries. In the two others two neighbours with nearly equal
  scores changed places. No row was lost. One pattern without keys of three characters ended with a timeout in the own structures.
- **What was slow and is corrected.** The newest rows for a user in 500 groups took 141 ms in the smallest tenant of the own
  structures and take 1.7 now, words for a user in 500 groups 80 and 24, words in stock 153 and 5.2. The search code was the reason,
  not the form of the files.
- **What is still weaker in the own structures.** The newest rows for a user in 100 groups (15 ms against 8), a part number with a
  typing error and no filter (50 against 31), typing in titles with nothing cached (17 against 6.5) or beside writes (19 against 7).
- **What is still weaker in Lucene in SAI.** Words for a user in 100 groups beside writes (86 ms against 47), a question over ten
  tenants (224 against 151), a part number with a typing error of one tenant (23 against 2.6).
- **Typing got slower in both.** Three letters of a title took 2.8 ms and take 4.0 and 6.4 now, at the same CPU. The reason isn't known.
- **A word anywhere in a title** takes 2.5 and 2.3 ms with keys of three characters, and 431 and 166 without them.
- **Typing with a filter that keeps few rows** finds every fitting word of these rows now, with a few exceptions that the page names.
- **Loading at full speed.** 69,000 and 65,000 rows a second, with 7,424 and 17,579 writes that took too long and were sent again.
- **A billion rows on a node, computed.** A question without a filter takes about 1.4 s of CPU, so a cluster of such nodes answers
  some 25 a second.
- **What works.** Patterns, typing errors, ranked text and search while typing work in both designs, on one node and on three
  replicas. Vector search with a filter is part of the branch of SAI's own structures and reviewed. It isn't built for Lucene in
  SAI yet. Words and vectors in one answer, counts and boosts are planned.
- **Vectors.** With a filter the nearest 25 of a million passages took 5 to 88 ms of CPU on a machine under load. A node holds about
  60 million vectors today, because their codes are on the Java heap. Codes of 64 bytes give about 230 million, computed. Codes in a
  file are built as a setting, and with them a node can have 5 TB for narrow filters, computed.
- **The cluster.** One request for each node instead of one for each token range, about 200 instead of 6,304 with 200 nodes, by a
  simulation. It is built in both designs and passes its tests, and is not measured in a cluster.
- **Open question.** Should a table with many tenants be stored by tenant? A search would ask 2 nodes instead of 200, and a single
  busy tenant would have three nodes for its load.
