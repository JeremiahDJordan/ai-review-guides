# CEP-57 on `datastax/cep57-next-5.0stack`: design and review guide

Interactive version: <https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/>

How the branch keeps a partition in trie form from the memtable to the client, why the tricky parts are built the way
they are, and how to review it. Written for someone who knows Cassandra and has read CEP-57, and has not seen this code.

Everything here describes
[`datastax/cep57-next-5.0stack` at `111755115b0`](https://github.com/JeremiahDJordan/cassandra/tree/111755115b08815b1ccafadf09e2daf6a9fd9f55)
(36 commits: 27 Stage 0 fixes, 8 Stages 1–4 commits, and KV read optimization `111755115b0`).
All source links point to that commit. A follow-up branch,
[`datastax/cep57-next-5.0stack-async` at `28db4824d46`](https://github.com/JeremiahDJordan/cassandra/tree/28db4824d46aaf015a42160990a6e4224b5568fb)
(+6 Stage 5 async commits on top of `111755115b0`, with `TrieReadRequest` async completion rewritten onto the
lock-free packed state), lets client requests complete without a thread that waits for the replicas. It is off by
default and is not covered here.

**State on 31 December 2026.** Work on this branch is paused at `111755115b0`. All six uses in [section 1](#1-the-idea)
are implemented there, and [section 12](#12-known-issues-and-open-items) lists what is open. The heads are kept as tags:
[`datastax/cep57-next-5.0stack`](https://github.com/JeremiahDJordan/cassandra/tree/cep57-paused-2026-12-31/datastax/cep57-next-5.0stack) (this guide),
[`datastax/cep57-next-5.0stack-async`](https://github.com/JeremiahDJordan/cassandra/tree/cep57-paused-2026-12-31/datastax/cep57-next-5.0stack-async) and, for the SAI and JSON index work that was
built on an earlier state of it, [`poc/cep57-sai-json`](https://github.com/JeremiahDJordan/cassandra/tree/cep57-paused-2026-12-31/poc/cep57-sai-json). Each tag has the name of its branch after
`cep57-paused-2026-12-31/`.

## Contents

1. [The idea](#1-the-idea)
2. [What you opt into, and what changes without opting in](#2-what-you-opt-into-and-what-changes-without-opting-in)
3. [The data path, end to end](#3-the-data-path-end-to-end)
4. [Where the code lives](#4-where-the-code-lives)
5. [The `trie` SSTable](#5-the-trie-sstable)
6. [Writes and the memtable](#6-writes-and-the-memtable)
7. [Flush and compaction](#7-flush-and-compaction)
8. [The trie read path](#8-the-trie-read-path)
9. [Native protocol `TRIE_ROWS` result sets](#9-native-protocol-trie_rows-result-sets)
10. [Checksums, scrub, verify and streaming](#10-checksums-scrub-verify-and-streaming)
11. [How to review it](#11-how-to-review-it)
12. [Known issues and open items](#12-known-issues-and-open-items)
13. [Updated drivers and review guides](#13-updated-drivers-and-review-guides)
14. [Benchmarks](#14-benchmarks)

## 1. The idea

Cassandra changes the shape of a partition many times on its way through a node. A trie memtable holds it as a trie. A
flush turns it into rows to write an SSTable. A read turns SSTable bytes into `BTreeRow` objects behind an
`UnfilteredRowIterator`, serializes them for the coordinator, which builds rows again to merge the replicas, and
serializes them a last time for the client. Every change of shape costs CPU and allocation, and deletions travel
through each of them as separate markers that have to be scanned whether or not they matter to the query.

CEP-57 keeps one shape. A partition is a *deletion-aware trie*. The live data is a trie keyed by the byte-comparable
form of clustering key, column and cell path. A node of that trie can point to a second trie, its *deletion branch*,
which holds the deletions that apply below it. Live data and deletions are kept apart, so code that only needs one of
them never reads the other.

This branch uses that shape in six places:

1. **In memory.** `TrieMemtable` holds partitions as deletion-aware tries. The shipped `cassandra.yaml` already selects
   it as the default memtable.
2. **On disk.** A new SSTable format named `trie` (version `aa`) stores each partition as one such trie.
3. **In compaction.** Compactions of `trie` SSTables merge tries, and copy the parts that no other input touches as
   bytes.
4. **In streaming.** Partitions of a `trie` SSTable are sent as the bytes they have on disk.
5. **Between replicas and the coordinator.** A new read path sends the live trie of the result with a description of
   the deletions, instead of serialized rows.
6. **To the client.** With native protocol `TRIE_ROWS` result sets, a client that asks for them receives the trie
   bytes of the result.

One property of the on-disk trie makes most of this cheap. Its nodes point to their children by distance, not by file
position, so a subtree is a run of bytes that means the same wherever it is placed. The same bytes can move from
`Data.db` into another SSTable, a stream, a read response or a result set without being decoded. Section 5 shows why.

Sections 2 to 4 give the big picture. Sections 5 to 10 each explain one subsystem. Section 11 is the review plan, in
eight waves.

## 2. What you opt into, and what changes without opting in

Almost all of CEP-57 is off until an operator turns it on. Three settings in `cassandra.yaml` do that, and each depends
on the state of the cluster.

| Setting | Default | What it turns on | What it needs |
|---|---|---|---|
| `sstable.selected_format: trie` | empty, which means `bti` (`big` in `CASSANDRA_4` mode) | Flushes, compactions and streams write `trie` SSTables. Compactions whose inputs are all `trie` merge tries. | `storage_compatibility_mode: NONE` on every node, and SAI index version `ba` or later. |
| `trie_read_path_enabled` | `false` | Coordinators read eligible queries with the trie read verbs. | Every replica the read can contact speaks a messaging version from DS 23 up to, not including, DS 30. The table has a trie memtable or at least one `trie` SSTable. |
| `trie_native_protocol_enabled` | `false` | Native protocol `TRIE_ROWS` result sets for clients that negotiate `TRIE_FORMAT=1`, and direct encoding of `INSERT` and `UPDATE` into trie bytes. | `TRIE_ROWS` needs protocol V5 and `trie_read_path_enabled`. The direct write encoding needs a trie memtable and a storage mode that writes partition updates in the trie encoding. |

**Versions and modes.** This release speaks messaging version DS 23 and serializes partition updates as DS 21, the
first version with the trie encoding. A node stores partition updates in that encoding only in the `UPGRADING` and
`NONE` storage compatibility modes, and the shipped `cassandra.yaml` selects `HCD_1`. DS 30 is DataStax 6.0, which does
not have the trie read verbs and counts as a peer without them. ([`MessagingService.java:294–306`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/net/MessagingService.java#L294-L306),
[`MessagingService.java:412–423`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/net/MessagingService.java#L412-L423), [`MessagingService.java:438–441`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/net/MessagingService.java#L438-L441))

Two more settings tune behaviour:

- `trie_read_exact_tombstone_budget` (default `0`, which derives it) sets how many deletion markers a replica lists in
  a read response before it sends only a summary. The derived value is a sixteenth of `tombstone_warn_threshold`, so 62
  with the default threshold of 1,000, or 64 if the threshold is disabled. Section 8 explains what the summary is.
  ([`DatabaseDescriptor.java:5742–5761`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/config/DatabaseDescriptor.java#L5742-L5761))
- `adaptive_sstable_chunk_length_enabled` (default `false`) lets each SSTable choose its compression chunk length from
  the data written to it: 4 KiB if rows average 4 KiB or less, 16 KiB otherwise, and no compression if it would save
  less than 12.5%. It applies to every SSTable format.

### Changes that are active with every switch off

A few changes affect paths that run for every table. They deserve a regression review of their own, because nobody
chooses them.

1. **Checksums for uncompressed SSTables.** SSTables written without compression, in any format, now get a checksum
   for every 4 KiB in `CRC.db`, where they had one for every 64 KiB. Reads and compactions check them by the table's
   `crc_check_chance`, which is 1.0 by default, unless the data is memory-mapped. ([`DataComponent.java:46–47`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/DataComponent.java#L46-L47),
   [`DataComponent.java:105–110`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/DataComponent.java#L105-L110))
2. **Mutations of one partition update.** At messaging versions that serialize as DS 21, which are DS 21 and DS 23, a
   mutation with a single update writes the update's length in front of it. DS 22 serializes as DS 20 and has no such
   length. A node that receives such a mutation keeps its serialized bytes if they are within the cacheable size. Its
   commit log takes them as they are when it writes at a version that serializes in the same way, which is the case in
   `UPGRADING` and `NONE`. ([`PartitionUpdate.java:511–517`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/PartitionUpdate.java#L511-L517), [`Mutation.java:654–737`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/Mutation.java#L654-L737), [`CommitLog.java:462–482`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/commitlog/CommitLog.java#L462-L482),
   [`CommitLog.java:523–547`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/commitlog/CommitLog.java#L523-L547))
3. **Meters read the approximate clock.** ([`CassandraMetricsRegistry.java:54`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/metrics/CassandraMetricsRegistry.java#L54))
4. **Batchlog writes are spread over the shards of the trie memtable** by a hash of the key. Batchlog keys are in time
   order, so shards that are token ranges would put them all on one. ([`TrieMemtable.java:189–198`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/memtable/TrieMemtable.java#L189-L198))
5. **In-memory trie storage.** The content of a leaf can share its storage slot with the single-child chain node that
   leads to it, and is moved to a slot of its own when the trie grows there. ([`InMemoryBaseTrie.java:113–125`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/InMemoryBaseTrie.java#L113-L125))
6. **SSTable rewrites that keep their originals.** A rewrite that opens its output early moves the start of each
   original SSTable past the rows it has rewritten. It does not do that for originals that it keeps, which stay in the
   live set and have to cover all their rows. ([`SSTableRewriter.java:293–313`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/SSTableRewriter.java#L293-L313))

## 3. The data path, end to end

The diagram follows one partition through a write and a read on a cluster with every CEP-57 option on. Each stage is a
trie. The table below it says what the same stage does with the shipped defaults, and which setting changes it.

```mermaid
flowchart LR
    subgraph W["Write"]
        direction LR
        W1["CQL write<br/>trie bytes written directly"] --> W2["Commit log and replicas<br/>the same bytes"] --> W3["Memtable<br/>in-memory trie"] --> W4["Flush<br/>one walk of the trie"] --> W5["trie SSTable<br/>one trie per partition"]
    end
    subgraph M["Maintenance"]
        direction LR
        M1["Compaction<br/>merges tries, copies bytes"]
        M2["Streaming of ranges<br/>frames as bytes"]
    end
    subgraph R["Read"]
        direction LR
        R1["Replica reads<br/>one walk of its tries"] --> R2["Response<br/>live trie and deletion summary"] --> R3["Coordinator<br/>compares digests, merges tries"] --> R4["Client<br/>TRIE_ROWS, or ROWS encoded from the trie"]
    end
    W5 --> M1
    W5 --> M2
    W3 --> R1
    W5 --> R1
```

| Stage | With the shipped defaults | With everything on | Turned on by |
|---|---|---|---|
| CQL write | The statement builds rows and from them a partition update, serialized in the row encoding. | `INSERT` and `UPDATE`, and batches of them, write the serialized trie of the update directly. Deletes, conditional and counter updates, and list operations that read before writing keep the existing path. | `trie_native_protocol_enabled`, on tables with a trie memtable ([`TrieWriteEncoder.java:66–76`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/TrieWriteEncoder.java#L66-L76)) |
| Commit log, replicas | The mutation is serialized in the row encoding. | The bytes the coordinator wrote are the bytes the replicas get, and the bytes their commit logs take if the mutation is within the cacheable size. | A storage mode that stores partition updates as DS 21 (`UPGRADING` or `NONE`) and a trie memtable ([`TrieMemtableFactory.java:64–73`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/memtable/TrieMemtableFactory.java#L64-L73)) |
| Memtable | A trie. `TrieMemtable` is the default memtable. | A trie. | |
| Flush | The memtable presents rows, which the `bti` writer serializes. | The writer walks each partition's memtable trie once and writes it as an on-disk trie. | `sstable.selected_format: trie` ([`TrieTableWriter.java:349–395`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableWriter.java#L349-L395)) |
| SSTable | `bti`: rows in `Data.db`, trie indexes over partitions and rows. | `trie`: one deletion-aware trie per partition in `Data.db`, a partition index in `Partitions.db`. | `sstable.selected_format: trie` |
| Compaction | Iterators or cursors merge rows. | Tries are merged. Unchanged partitions, rows and branches of large collections are copied as bytes. | Every input is `trie` and `trie` is selected ([`CompactionTask.java:326–341`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/CompactionTask.java#L326-L341)) |
| Streaming of ranges | The sender sends the file sections that hold the ranges as they are, as compressed chunks if the SSTable is compressed. The receiver reads rows from them. | Each partition's frame is copied into the stream after its checksums are checked, and the receiver appends it without building rows. | The SSTable is `trie` and the peer accepts `trie` SSTables ([`TrieTableStreamWriter.java:99–141`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/streaming/TrieTableStreamWriter.java#L99-L141)) |
| Streaming of whole SSTables | Files are sent as they are. | Files are sent as they are, only to peers in `storage_compatibility_mode: NONE`. | |
| Replica reads | Row iterators over memtable and SSTables are merged. | The replica walks its tries once and writes the live result as a trie. | `trie_read_path_enabled` |
| Response to coordinator | Serialized rows and tombstones, or an MD5 digest. | The live trie's bytes with a deletion summary, or a 19-byte digest. | `trie_read_path_enabled` |
| Coordinator merges | Every response is deserialized into rows and merged. | Equal digests need no merge. Otherwise the responses' tries are walked side by side. | `trie_read_path_enabled` |
| Result to client | A `ResultSet` built from rows. | `TRIE_ROWS` with the trie bytes for clients that negotiated it. A `ROWS` result encoded in one walk of the trie for all others. | `trie_read_path_enabled`, plus `trie_native_protocol_enabled` for `TRIE_ROWS` |

A query the trie read path does not support, such as one on a counter table, takes the existing path whatever the
settings are.

## 4. Where the code lives

The classes in the last column are good places to start reading. Most of them open with a comment that describes the
design of their area.

| Area | Package | Start with |
|---|---|---|
| Trie structures | `db.tries` | [`OnDiskTrie.md`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/OnDiskTrie.md), [`OnDiskDeletionAwareTrie.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/OnDiskDeletionAwareTrie.java), [`OnDiskCursor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/OnDiskCursor.java) |
| `trie` SSTable format | `io.sstable.format.trie` | [`TrieTablePartitionIndex.java:51–70`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTablePartitionIndex.java#L51-L70), [`TrieTableWriter.java:134–152`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableWriter.java#L134-L152), [`TrieTableSerDe.java:46–62`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableSerDe.java#L46-L62) |
| Cell encoding | `db.rows` | [`TrieCellCodec.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/rows/TrieCellCodec.java), [`PackedCells.java:42–61`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/rows/PackedCells.java#L42-L61) |
| Writes and memtable | `db.partitions`, `db.memtable` | [`TrieWriteEncoder.java:66–76`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/TrieWriteEncoder.java#L66-L76), [`TrieMemtable.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/memtable/TrieMemtable.java) |
| Compaction | `db.compaction` | [`TrieCompactionMerger.java:82–92`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/TrieCompactionMerger.java#L82-L92) |
| Streaming | `db.streaming` | [`TrieTableStreamWriter.java:44–50`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/streaming/TrieTableStreamWriter.java#L44-L50) |
| Read path | `service.reads.trie` | [`TrieCoordinatorExecutor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieCoordinatorExecutor.java), [`TrieLocalReadExecutor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieLocalReadExecutor.java), [`TrieDataResolver.java:87–95`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieDataResolver.java#L87-L95) |
| Native protocol | `transport.messages` | [`ResultMessage.java:428–438`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/ResultMessage.java#L428-L438), [`TrieLayoutDescriptor.java:53–60`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/TrieLayoutDescriptor.java#L53-L60) |
| User-facing notes | | [`NEWS.txt:404–481`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/NEWS.txt#L404-L481) |

## 5. The `trie` SSTable

A `trie` SSTable has the usual components (statistics, Bloom filter, digest, compression information or `CRC.db`) and
two of its own: `Data.db`, which holds the partitions, and `Partitions.db`, which maps partition keys to their place in
`Data.db`. Its version string is `aa`. The footer of `Partitions.db` carries a second, internal version number, which
is 4 at this commit. A reader refuses any other footer version, and the format is not frozen yet.

### One partition, one frame

`Data.db` holds the partitions in key order. Each is a contiguous run of bytes called a *frame*. A frame is the
partition's trie followed by a short trailer.

The trie is written from the leaves up. A node can only be written once its children are, because it has to say where
they are. So the children come first in the file and the root comes last. A node finds a child by a *distance back*
from itself. No pointer in a partition holds a file position, and no pointer leads out of the partition.

The root's payload carries what a reader needs first: the partition key, the base values that timestamps in the
partition are encoded against, and a summary of the partition. A lookup therefore reads the root, compares the key, and
walks back from there.

**The example used in this guide.** A table `readings (sensor text, at int, value text, PRIMARY KEY (sensor, at))`. One
partition holds the readings of one sensor, here `sensor = 's1'`. Its rows are the readings at `at = 1`, `2` and `7`,
called row 1, row 2 and row 7 in the figures.

```mermaid
flowchart LR
    subgraph F["One partition frame in Data.db (the file grows to the right)"]
        direction LR
        D["deletion branch<br/>a trie of deletions<br/>(only if the partition has any)"]
        A["row 1<br/>its cells, as a subtree"]
        B["row 2<br/>subtree"]
        C["row 7<br/>subtree"]
        R["root<br/>key, summary"]
        T["trailer<br/>length, TRP"]
    end
    R -->|"distance back"| C
    R -->|"distance back"| B
    R -->|"distance back"| A
    R -.->|"pointer to the deletion branch"| D
    R --- T
```

Take a partition with three rows and no deletions, and a compaction that copies it into a new SSTable, where the frame
starts at another position. Everything below the root is copied as it is, and every distance still leads to the right
child. With file positions instead of distances, each pointer in the partition would have to be found and rewritten.
Only the root is written again, because its payload is encoded against the statistics of the SSTable it is in, and the
trailer follows it.

A partition that has deletions cannot be copied whole, because a compaction has to merge and purge deletions. It can
still copy single rows whose cells are all live and that no other input has.

### Deletions sit in a side branch

A partition deletion, a range tombstone or a row deletion is not stored among the live cells. It goes into the deletion
branch, which is a trie of ranges written into the same frame before the node it belongs to. A node that has one is
flagged in its node code, and a reader only follows the pointer when it asks for deletions. A read of a partition
without deletions therefore pays nothing for the mechanism.

Two kinds of deletion can stay with the live data. The deletion of a collection and its deleted elements are written
with the collection's cells when the row has live content and the collection is packed, as described below. Otherwise
the column's deletion goes to the deletion branch, and so do deleted elements when a compaction writes them. Deleted
and expired cells of simple columns are left in the live trie as tombstone cells by a flush. A compaction moves those
it must keep into the deletion branch as point markers of their own kind, which exists only on disk. It writes a
tombstone cell instead when the deletion branch it holds in memory has no room left.
([`TrieTablePartitionWriter.java:58–68`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTablePartitionWriter.java#L58-L68), [`TrieCompactionMerger.java:1232–1248`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/TrieCompactionMerger.java#L1232-L1248))

### What is inside a frame

- **The root payload.** It starts with a type byte, then the length and bytes of the partition key. Two types exist. A
  partition with no deletions, no tombstone cells and live content in every row gets the compact type `0x60`, whose low
  bits are flags, and a *live summary*: row and cell counts, data size, the range of timestamps and the first expiry
  time. With the summary, a read of the whole partition can copy the partition's trie bytes into its response without
  decoding them and count its rows against the query's limits, and an eligible `count(*)` is answered from the row
  count. A compaction can tell from the summary that the frame is safe to copy. Any other partition gets type `0x0b`
  (11) with counts of rows, tombstones and markers. ([`TrieTableSerDe.java:67–89`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableSerDe.java#L67-L89), [`LiveSummary.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/LiveSummary.java))
- **Cells.** One byte holds a cell's type and flags. Timestamps are stored as differences to the partition's base
  values, and a row whose cells share its timestamp stores it once. ([`TrieCellCodec.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/rows/TrieCellCodec.java))
- **Small collections.** The cells of a set, list, map or non-frozen UDT are packed into one payload at the column's
  node when their estimated size is at most 16,384 bytes and their cell paths sort in a trie as they do for their type.
  The payload can also hold the deletion of the column and deleted elements. Other collections put each element on a
  branch of its own below the column. The limit is the system property `cassandra.sstable.trie.max_packed_cells_size`,
  and 0 turns packing off. ([`PackedCells.java:42–61`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/rows/PackedCells.java#L42-L61))
- **The trailer.** It holds the distance from the start of the frame to the root and the magic bytes `TRP`. It takes 5
  bytes when the distance fits in two bytes and 15 bytes otherwise. It can be read from either end, which lets a scrub
  find the frames by walking the file backwards without an index. ([`FrameTrailer.java:32–77`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/FrameTrailer.java#L32-L77))

### `Partitions.db`

The partition index is a trie too, built like the partition index of `bti`. A key's entry sits at the shortest prefix
of its byte-comparable form that no other key shares, and holds some bits of the key's hash and the position of the
partition's root in `Data.db`. A prefix can match a key that is not in the SSTable, so whoever uses an entry compares
the full key with the one in the partition's root.

The file ends with a footer: the numbering of the table's columns in this SSTable, the partition count, the length of
`Data.db`, the first and last keys, and a fixed 36-byte trailer with the position of the index root, the footer version
(4), a CRC32C and the magic `TRIETBL2`. If the table's compression encrypts, `Partitions.db` is encrypted page by page,
because it holds partition keys. ([`TrieTableFooter.java:34–62`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableFooter.java#L34-L62))

## 6. Writes and the memtable

### Encoding a write once

With `trie_native_protocol_enabled`, an `INSERT` or `UPDATE` on a table with a trie memtable (in the `UPGRADING` or
`NONE` storage compatibility mode) is not turned into rows first. The statement's operations record the liveness and
cells of each row, and `TrieWriteEncoder` writes them as an on-disk trie straight into the serialized form of the
mutation. Those bytes are what the commit log stores and what the other replicas receive, and the memtable reads the
update's trie from them in place. This applies to any client, on normal `QUERY`, `EXECUTE` and `BATCH` requests. It
does not depend on the client negotiating anything.

The encoder covers the plain case only. An update with a row or collection deletion, with two rows of the same
clustering, or one that is sure to exceed the mutation size limit is built the existing way. So are conditional and
counter updates, list operations that read before they write, and `DELETE`. ([`TrieWriteEncoder.java:66–76`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/TrieWriteEncoder.java#L66-L76))

### The write epoch, and why most writes skip it

The trie read path sometimes asks a replica a follow-up question about a response it has already sent (the *deletion
check* of section 8). The answer is only valid if the replica's data has not changed in between in a way that matters.
To detect that, the memtable counts writes:

- Each shard has a *write epoch*. A write makes it odd before it changes the trie and even again when it is done, like
  a seqlock.
- Each partition has an epoch of its own, which a write to it increments.

A reader that finds the shard's epoch odd, or changed while it was reading the partition's epoch, knows a write is
under way. A replica puts the partition's epoch into a token that goes out with its response, and the deletion check
later compares the token with the current state.

Maintaining the epochs costs every write ordered memory stores on the shard and on the partition. Pure live writes skip
the epochs to avoid that cost.

```mermaid
flowchart TD
    A["A write reaches a memtable shard"] --> L["Take the shard's write lock"]
    L --> Q{"May the update hold a deletion,<br/>a tombstone cell or anything with a TTL?"}
    Q -->|"no: a pure live write"| M1["Merge the update into the trie.<br/>The partition's new state becomes visible in one step."]
    Q -->|"yes"| E1["Make the shard's epoch odd"]
    E1 --> M2["Merge the update into the trie"]
    M2 --> E2["Increment the partition's epoch"]
    E2 --> E3["Make the shard's epoch even"]
    M1 --> U["Release the lock"]
    E3 --> U
```

**Why skipping is safe.** The deletion check asks one question about a path: is there a deletion or an expired entry
here that is at least as new as a given timestamp? Consider what a concurrent write can do to the answer.

- A write with a deletion or an expiring entry can change it, and nothing in the data says that it arrived after the
  response was sent. These writes keep the epochs, and the check retries when the token differs.
- A pure live write adds no deletion and nothing that expires, so it cannot make anything deleted.
- A pure live write can replace an older tombstone or expiring entry on the same path, which the check would otherwise
  have reported. It can only do that with a higher timestamp. The check then finds a live entry at or above the
  timestamp it asked about, and it answers "retry" from that alone. ([`TrieDeletionCheckExecutor.java:291–304`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieDeletionCheckExecutor.java#L291-L304))

**How the memtable knows which kind a write is.** A partition update reports whether it may hold a deletion or
anything expiring, through `PartitionUpdate.mayHaveDeletionOrExpiring()`. The default answer is yes, so an
implementation that does not track it keeps the epochs. Updates replayed from the local commit log also answer yes. An
update from another node is walked once on arrival to validate it, and the flag is derived during that walk.
([`TrieMemtable.java:1171–1244`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/memtable/TrieMemtable.java#L1171-L1244), [`PartitionUpdate.java:119–126`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/PartitionUpdate.java#L119-L126), [`TriePartitionUpdateSerializer.java:303–309`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/TriePartitionUpdateSerializer.java#L303-L309),
[`TriePartitionUpdateSerializer.java:384–403`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/TriePartitionUpdateSerializer.java#L384-L403))

## 7. Flush and compaction

### Flush in one pass

A flush to a `trie` SSTable walks each partition's memtable trie once and writes it as a frame. The partition's base
values for delta-encoding timestamps are taken from the first content that has timestamps, so cells can be encoded
without a second pass. Two conditions apply. The memtable has to number the table's columns the way the SSTable does,
and every flush observer has to accept being told only the primary keys of the rows. SAI accepts that on a flush,
because its memtable index already holds the indexed values and needs the primary keys only to map them to row ids. If
either condition fails, the partition is written from rows as before. A partition with a deletion branch is the
exception to the single walk. When there are observers, its memtable trie is walked a second time to give them the
primary keys of its rows. ([`TrieTableWriter.java:335–404`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableWriter.java#L335-L404), [`StorageAttachedIndexWriter.java:229–244`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/index/sai/disk/StorageAttachedIndexWriter.java#L229-L244))

### Compaction copies what it does not need to change

When every input is a `trie` SSTable, `TrieCompactionMerger` merges the inputs' tries partition by partition in key
order, with the purge rules of the existing compaction: `gc_grace_seconds`, `only_purge_repaired_tombstones`, and the
check for overlapping SSTables. Because a subtree is position-independent, the merger looks for the largest piece it
can pass through untouched, at three levels. Each level has its own checks, and a piece that fails them is merged.

```mermaid
flowchart TD
    P{"Does only one input have the partition,<br/>with a live summary and nothing expired?"}
    P -->|"yes"| PC["Copy the frame up to the root.<br/>Write a new root and trailer."]
    P -->|"no"| MG["Merge the inputs' tries.<br/>Hold the merged deletions in memory."]
    MG --> RW{"For each row: does only one input have it,<br/>all cells live with the row's times?"}
    RW -->|"yes"| RC["Copy the row's subtree"]
    RW -->|"no"| CL{"For each branch of a large collection:<br/>does only one input have elements in it,<br/>with the row's times and no deletion?"}
    CL -->|"yes"| CC["Copy the branch"]
    CL -->|"no"| CM["Reconcile cell by cell.<br/>Apply and purge deletions."]
```

- **Whole partition.** Only one input has the partition, and its live summary says that nothing in it is deleted or has
  expired. The frame is copied up to the root after its checksums are checked. This needs the input to number the
  table's columns as the output does, and the output to have all of the input's columns. Without usable checksums the
  partition is read and rewritten instead. ([`TrieCompactionMerger.java:380–392`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/TrieCompactionMerger.java#L380-L392))
- **Single rows.** When several inputs have the partition, it is merged. While the merge walks it, a row that only one
  input has is copied as a subtree if all its cells are live and have the row's times. Those are its timestamp and, for
  a row that expires, its TTL and expiration time. Such cells do not depend on the partition's base values, so the
  bytes are valid in the output's partition too. Static rows, expired rows and tables with counters are not copied.
  ([`TrieCompactionMerger.java:870–907`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/TrieCompactionMerger.java#L870-L907), [`LiveRowCopy.java:40–44`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/LiveRowCopy.java#L40-L44),
  [`TrieCellCodec.java:166–173`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/rows/TrieCellCodec.java#L166-L173))
- **Large collections.** A collection above the packing limit is stored as a subtree of element branches. When an
  update touched a few elements of a map with thousands of entries, most branches still come from one input. The merger
  copies a branch if only one input has elements in it, they all have the row's times, and no deletion of the column or
  of an element applies to it. ([`TrieCompactionMerger.java:1074–1092`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/TrieCompactionMerger.java#L1074-L1092))
- **Deletions.** The deletions of all inputs are merged first and held in memory as a trie for the length of the
  partition. Live content is checked against them as the walk reaches it. Deletions that can be purged are dropped, as
  are those covered by a newer deletion. The rest become the output's deletion branch. A partition whose row and range
  deletions need more than about 2 GiB there fails the compaction with an `IllegalStateException`.
  ([`TrieCompactionMerger.java:314–378`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/TrieCompactionMerger.java#L314-L378))

The merger checks the checksum of every chunk it reads, whatever the table's `crc_check_chance` is, as long as the
SSTable has checksums.

Three more points about the compaction path.

- **When it is used.** All inputs are `trie` SSTables and `trie` is the selected format. The table's indexes, if any,
  are all storage-attached. The table has no counters and no strict liveness, it is not `system.paxos`, and the
  operation is not one that needs the sources of tombstones, such as `nodetool garbagecollect`. Anything else compacts
  with iterators. ([`CompactionTask.java:326–341`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/CompactionTask.java#L326-L341))
- **Indexes.** SAI builds its index from the rows the compaction writes. The writer keeps up to 16 MiB of what it wrote
  in memory for that purpose and reads larger partitions back from the new file. ([`TrieTableWriter.java:154–159`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableWriter.java#L154-L159))
- **Schema changes.** An SSTable numbers its columns as the table had them when it was written. When a column was added
  or dropped since then, the numbers of an input and of the output differ. The reader renumbers lazily, and only for
  the rows that are read, so an old SSTable costs nothing extra until its rows are touched. Rows of such an input are
  merged, not copied. ([`TrieSchemaNormalizer.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieSchemaNormalizer.java))

## 8. The trie read path

This is the largest and riskiest part of the branch, and the part where the design differs most from what Cassandra
does today. It replaces the messages between coordinator and replicas for the reads it supports, and it changes what a
replica has to do about tombstones.

### When a read takes this path

With `trie_read_path_enabled`, the coordinator checks each read before it sends anything. All replicas it may contact,
including the ones it would use for speculative retries, must speak a messaging version that has the trie read verbs.
The table must have a trie memtable or a `trie` SSTable. Tables with counters, strict liveness, compact storage or a
row cache are excluded, as are reads with transient replicas, with repaired-data tracking, with a row filter that no
SAI index serves, with `GROUP BY` or `DISTINCT`. A read that does not qualify uses the existing path, and so does a
read that runs into trouble halfway, such as a replica that stops qualifying. ([`TrieReadEligibility.java:68–121`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadEligibility.java#L68-L121),
[`TrieReadEligibility.java:187–219`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadEligibility.java#L187-L219))

The path adds six verbs, three requests with their responses: `TRIE_READ` for single partitions, `TRIE_RANGE` for range
reads, and `TRIE_DELETION_CHECK`. ([`Verb.java:249–254`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/net/Verb.java#L249-L254))

### What a replica sends back

A data response has two parts.

- **The live trie.** The rows and cells that are live on this replica, as on-disk trie bytes. Anything this replica
  knows to be deleted or expired is left out.
- **The deletion summary.** What the replica left out and why. The coordinator needs it to merge. If replica A returns
  a row and replica B does not, the coordinator has to know whether B deleted the row or never had it.

A digest response is 19 bytes: one byte that marks it as a digest, one for the mode of the deletion summary, one that
says whether more data follows, and a 128-bit XXH3 hash. The hash covers the live entries in a canonical form, the
schema version, the mode, the more-data flag, the number of rows and, in `EXACT` mode, the listed deletions. It is a
hash of the logical content, so two replicas with the same data in different SSTables produce the same digest. The
digests of the existing read path, the Merkle trees of repair and the checksums of SSTables are untouched.
([`TrieReadResponse.java:1223–1247`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadResponse.java#L1223-L1247), [`TrieReadResponse.java:1285–1296`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadResponse.java#L1285-L1296))

### Two ways to describe deletions

The summary comes in two modes.

- **`EXACT`** lists every deletion that affected the read: partition, range and row deletions with their timestamps,
  and the cells and rows that were left out as tombstones or expired. With this list the coordinator can apply one
  replica's deletions to another replica's data, exactly as the existing path does with tombstones.
- **`SUMMARIZED`** lists nothing. It gives a few *spans* of keys in which the replica may hold deletions, each with the
  newest timestamp of a deletion or an expiring entry inside it. It says "something may be deleted between here and
  there, and nothing in there is newer than this".

A replica starts in `EXACT` mode and switches when listing would cost too much: when the read meets more deletion
markers than `trie_read_exact_tombstone_budget` (62 by default), or when the listed deletions would take more than a
64th of `max_mutation_size`, bounded to between 4 KiB and 256 KiB. The decision can be made early, from the marker
counts that each source keeps, before the markers are listed. The replica then does not enumerate its tombstones. It
still visits the ones it needs to tell which of its own data is live. That is the point of the mode. The cost of a read
no longer grows with every tombstone in its way. ([`TrieDeletionSummaryBuilder.java:153–156`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieDeletionSummaryBuilder.java#L153-L156),
[`TrieDeletionSummaryBuilder.java:412–430`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieDeletionSummaryBuilder.java#L412-L430))

The price is that a summarized response cannot settle a disagreement by itself. That is what the deletion check is
for. The three cases below show how.

**The example.** The table `readings (sensor text, at int, value text, PRIMARY KEY (sensor, at))` of section 5, with
replication factor 3. A client runs `SELECT * FROM readings WHERE sensor = 's1'` at `QUORUM`, and the coordinator
contacts replicas A and B.

#### Case 1: the replicas agree

Both replicas hold the same data for the partition.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Replica A
    participant B as Replica B
    C->>A: data request
    C->>B: digest request
    Note over A: walks its tries once, writes the live trie
    A-->>C: live trie, summary EXACT
    B-->>C: digest
    Note over C: digests are equal, so A's response is the result
```

This is the pattern of the existing read path, with new verbs. Each `TRIE_READ_REQ` also says what the response will be
used for. Here that is `MERGED`, which means the coordinator will compare the responses and merge them if they differ,
so the replicas must describe their deletions. The digests match, nothing is merged and no rows are built. With native
protocol `TRIE_ROWS` result sets, the trie bytes that A sent are the bytes the client receives.

#### Case 2: one replica missed a delete

The row `at = 7` was written at timestamp 100 and deleted at timestamp 120. Replica B has the deletion. Replica A
missed it and still returns the row.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Replica A
    participant B as Replica B
    C->>A: data request
    C->>B: digest request
    A-->>C: live trie with row 7
    B-->>C: digest
    Note over C: digests differ
    C->>B: data request
    B-->>C: live trie without row 7, EXACT, row 7 deleted at 120
    Note over C: merges row by row, the deletion at 120 beats row 7 at 100
    C->>A: read repair, deletion of row 7 at 120
    A-->>C: ack
```

The coordinator needs data from every replica that answered. A already sent its data, so only B is asked again. B has
one deletion in this partition, far below the budget, so its summary is in `EXACT` mode and lists the row deletion. The
coordinator walks both live tries side by side, one row at a time. The deletion wins and row 7 is left out of the
result. Everything the coordinator needed was in the two responses. If the table's `read_repair` is `BLOCKING`, the
coordinator sends A the deletion. The repair mutation is built as a trie and sent and awaited like the read repairs of
the existing path.

#### Case 3: too many tombstones to list

The partition is used like a queue. Thousands of rows were written and deleted again, and both replicas hold a row
deletion for each. The row `at = 7` was written at timestamp 100 and deleted at 120, and replica A missed that one
deletion.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Replica A
    participant B as Replica B
    C->>A: data request
    C->>B: digest request
    Note over B: thousands of deletion markers, over the budget of 62, not listed
    A-->>C: live trie with row 7, SUMMARIZED
    B-->>C: digest, SUMMARIZED
    Note over C: digests differ, A has row 7 and B does not
    C->>B: data request
    B-->>C: live trie without row 7, SUMMARIZED, one span, newest deletion 120, view token
    Note over C: row 7 is live on A at 100. B may have deleted it, or never had it
    C->>B: deletion check, row 7, anything deleted at or after 100?
    Note over B: tokens unchanged, looks up the paths, finds the row deletion at 120, tokens still unchanged
    B-->>C: row 7 deleted at 120
    Note over C: row 7 is left out of the result
    C->>A: read repair, deletion of row 7 at 120
```

1. **The replicas do not list their tombstones.** Each replica sees from the counts kept with its sources that this
   partition has thousands of deletion markers. That is over the budget, so it does not enumerate them. It returns its
   live rows, for which it visits only the deletions that decide what is live, and marks its summary `SUMMARIZED`. A
   read on the existing path would have scanned every one of them, warned above `tombstone_warn_threshold` and failed
   above `tombstone_failure_threshold`.
2. **B returns a span in place of a list.** B's summary has a single span that covers the rows of the partition, and
   says that the newest deletion or expiring entry in it has timestamp 120. B knows that without reading the markers,
   because every source keeps the newest such timestamp of each partition. The response also carries three tokens that
   identify the state B read: its schema version, its truncation count, and a *view token* made from the set of
   SSTables and the partition's write epoch (section 6).
3. **The coordinator cannot decide.** During the merge it finds row 7 in A's response, written at 100. B did not return
   it. B's span covers the row's key and holds a deletion as new as 120, so B may have deleted row 7. Or B may never
   have received it, in which case it is live and B needs it. The responses cannot tell these apart. The coordinator
   notes every such entry, which the code calls a candidate. Here the candidates are the row's liveness and its `value`
   cell. An entry is a candidate only if it lies in the part of the read that B's response covers, and inside a span
   whose timestamp is not older than the entry.
4. **The deletion check.** The coordinator sends B a `TRIE_DELETION_CHECK_REQ`. It names the exact paths in question,
   each with the timestamp of the live entry, and returns the three tokens from B's response. This is the request the
   code calls Step 2. It is small. It asks about the candidates, not about the partition.
5. **B looks up only what was asked.** B first checks that its schema, truncation count and view token are what they
   were. It then looks up each path in its tries and finds the row deletion at 120 that covers row 7. It checks the
   tokens again and replies with the deletion. Had anything changed in between, B would have answered "retry", and the
   coordinator would have run the read again, once, before falling back to the existing path.
6. **Finish the merge, repair, answer.** Row 7 is left out, and with `read_repair = BLOCKING` A is sent the deletion.
   If B had answered that nothing deletes row 7, the row would be in the result and B would be sent the row. The read
   touched two live tries and one deletion, in a partition with thousands of tombstones.

[`TrieCoordinatorExecutor.java:450–564`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieCoordinatorExecutor.java#L450-L564) drives the rounds, [`TrieDataResolver.java:1400–1687`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieDataResolver.java#L1400-L1687) finds the candidates
and sends the checks, and [`TrieDeletionCheckExecutor.java:85–245`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieDeletionCheckExecutor.java#L85-L245) answers them.

### Why the deletion check carries tokens

The check is a second question about a first answer. The coordinator is merging the response B gave, and B's reply has
to describe the same state. Three things could change it between the two messages, and each has a guard:

- **A schema change** could give the paths another meaning. The check compares schema versions before and after it
  reads.
- **A truncation** could remove the data. The check compares the table's truncation count before and after.
- **A flush, a compaction or a write** could change what is deleted. The view token combines a counter that the table's
  tracker increments whenever its set of memtables and SSTables changes with the write epoch of the partition, or of
  all shards for a range read. If a deletion or an expiring write is in flight when the token is taken, the token is
  the value "unstable" and the check asks for a retry.

Only a response requested for merging carries a usable view token. The check also refuses to answer if it finds a live
entry on a candidate's path that is at least as new as the candidate, because that means a write arrived after the
response. That rule is what lets pure live writes skip the write epoch. ([`TrieReadMergeResolver.java:362–391`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadMergeResolver.java#L362-L391),
[`TrieLocalReadExecutor.java:250–261`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieLocalReadExecutor.java#L250-L261))

### Reads that select some columns

A request tells the replica what its response is for, and the replica does less work when less is needed. The four
uses are an enum in [`TrieReadCommand.java:33–48`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadCommand.java#L33-L48).

| Use | When | What the replica may leave out |
|---|---|---|
| `MERGED` | Several replicas, and the responses are merged if they differ | Nothing. This is the use in the three cases above. |
| `COMPARED` | Several replicas, and the query selects only some columns or collection elements | Cells and deletions of what is not queried |
| `SINGLE` | One replica, and its response is the result | The description of deletions, and what is not queried |
| `COUNT` | An eligible `SELECT count(*)` of one partition from one replica | All data. Only the number of rows is returned. |

`COMPARED` is an optimisation for queries such as `SELECT value FROM ...` on a wide table. The replicas skip what is
not queried and the coordinator compares only what is: the queried cells and their deletions, the liveness of rows, and
the deletions of rows, ranges and partitions. For a row that exists only through its cells, the first live cell is kept
too, because it shows that the row exists. If the compared responses are equal, each already is what a merge would
produce. If they differ, they do not say what is missing, so the coordinator discards them and reads the same replicas
again with `MERGED`. It also does that whenever a compared response is `SUMMARIZED`. Equal digests are what lets a
compared read do without the full data, and a digest says nothing about what a summary leaves out. A deletion inside
one replica's span can cover something on another replica that the comparison did not include. The full `MERGED`
responses let the coordinator run the deletion check. `NEWS.txt` documents one consequence. A difference between
replicas in a column that the query does not select is not detected, and not repaired, by that query.
([`TrieCoordinatorExecutor.java:444–448`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieCoordinatorExecutor.java#L444-L448), [`TrieCoordinatorExecutor.java:574–599`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieCoordinatorExecutor.java#L574-L599))

### What a summary does not do

**Summarized reads do not spread tombstones that shadow nothing.** On the existing path a read at `QUORUM` with
blocking read repair copies every tombstone it sees to the replicas that lack it. On the trie path, a deletion in a
summarized response reaches another replica only if that replica returned live data that the deletion covers. A
tombstone for a key that no contacted replica has live is left where it is until anti-entropy repair, or until a read
meets a replica that still has the old data. The design relies on the deletion check to keep deleted data from coming
back. A live copy on one contacted replica that a summarized replica did not return is checked whenever it lies in what
that replica's response covers and inside a span that may delete it. Repair within `gc_grace_seconds` matters as much
as before.

**Tombstone thresholds count less.** `tombstone_warn_threshold`, `tombstone_failure_threshold` and the tombstone
metrics count the tombstones a read visits. The ones it skips are not counted.

### KV read path optimizations (`111755115b0`)

Commit `111755115b0` (`CNDB-XXX: Reduce CPU and allocation overhead on the trie KV read path`) removes per-read
allocation, locking and lookup overhead on both replica and coordinator trie reads:

- **View selection without per-read `Refs`.** `TrieLocalReadExecutor` and `TrieDeletionCheckExecutor` call `cfs.select`
  under `ReadExecutionController` or `cfs.readOrdering`, matching `SinglePartitionReadCommand`.
  ([`TrieLocalReadExecutor.java:211`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieLocalReadExecutor.java#L211))
- **Cached trie schema version.** `TableMetadata.trieSchemaVersion()` caches the deterministic schema UUID directly on
  immutable `TableMetadata` instead of looking it up in a weak-key Caffeine cache on every read.
  ([`TableMetadata.java:242–248`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/schema/TableMetadata.java#L242-L248))
- **`computeViewToken` fast paths.** Digest-only reads skip `computeViewToken`, `TrieMemtable` tracks a
  `hasDeletionOrExpiringWrites` flag so clean memtables return write epoch `0` without scanning shards, and
  `View.getAllMemtables()` returns `liveMemtables` directly without `Iterables.concat` when `flushingMemtables` is
  empty. ([`TrieLocalReadExecutor.java:250–261`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieLocalReadExecutor.java#L250-L261), [`TrieMemtable.java:574–614`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/memtable/TrieMemtable.java#L574-L614), [`View.java:135–138`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/lifecycle/View.java#L135-L138))
- **Lock-free request state in `TrieReadRequest`.** A packed `AtomicLong` state with single-waiter
  `LockSupport.parkNanos` replaces `synchronized`/`Object.wait`/`notifyAll` on the normal reply path.
  ([`TrieReadRequest.java:94–110`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadRequest.java#L94-L110), [`TrieReadRequest.java:533–563`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadRequest.java#L533-L563))
- **Faster digest hashing.** `LiveDigestAccumulator.putBytes` adds heap-array and direct-`ByteBuffer` fast paths and
  reuses `HashStream128` through a `FastThreadLocal` slot.
  ([`TrieReadResponse.java:1257–1269`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadResponse.java#L1257-L1269))
- **Cached `Partitions.db` root page.** `TrieTableReader` caches the up-to-4 KB page ending at the root of a finished
  `Partitions.db` so lookups avoid the chunk cache and share one rebufferer. Verifying scans still read the page from
  disk. ([`TrieTableReader.java:159–183`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableReader.java#L159-L183))

### Storage-attached indexes

SAI queries on tables with trie memtables or `trie` SSTables run on this path too: vector `ANN`, `BM25` and `ORDER BY
column` queries with a `LIMIT`, and filtering queries that read from a single replica. A replica reads each matching
row once and reuses the row it inspected for the filter as the row it returns. Top-K results from several replicas are
reduced by a resolver that needs exact, complete responses with valid scores, and gives the query to the existing path
when it cannot be sure. It does not read-repair. Filtering queries over several replicas keep the existing path,
because they need its replica filtering protection. So do filtering queries in the reverse of the clustering order, and
`ORDER BY` queries over several partitions selected with `IN`. A column that a query filters or orders by but does not
select is read and left out of the response. ([`TrieSaiReadExecutor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieSaiReadExecutor.java), [`TrieTopKResolver.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieTopKResolver.java))

## 9. Native protocol `TRIE_ROWS` result sets

On the trie read path the coordinator ends up holding the result as trie bytes. A client that understands them can have
them as they are. That is a new result kind, `TRIE_ROWS` (`0x40`), next to `ROWS`. A client gets it only if three
things hold: the node has `trie_native_protocol_enabled` and `trie_read_path_enabled`, the connection uses protocol V5
or later, and the client sent `TRIE_FORMAT=1` in its `STARTUP` options. With the setting on, a client that sends
another value for `TRIE_FORMAT` gets a `ProtocolException`. Every other client gets `ROWS` as always, and nothing about
its connection changes.

Not every query qualifies. The selection must be plain columns, the key types must have a byte-comparable form that
decodes back to the exact value, and pages limited in bytes are excluded. A query that does not qualify is answered
with `ROWS` on the same connection. ([`TrieReadPlan.java:370–401`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadPlan.java#L370-L401), [`TrieProjection.java:73–87`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieProjection.java#L73-L87))

### What the client needs to decode a trie

A `ROWS` result describes its columns by name and type. That is not enough to decode a trie. The client has to know the
partitioner, the types of the partition key, the types and directions of the clustering columns, and where each
selected column comes from. A `TrieLayoutDescriptor` carries that. It is sent wherever the column specifications are
sent, and left out wherever they are.

Prepared statements already have a way to skip metadata. The client sends the `result_metadata_id` it knows with
`SKIP_METADATA`, and the server sends the metadata again only if the id is out of date. `TRIE_ROWS` reuses that
mechanism without changing it. The id of a `TRIE_ROWS` result is a hash of the normal id and the layout. A client that
only has the id from `PREPARE` therefore gets one full response, and skips metadata and layout from then on.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: STARTUP with TRIE_FORMAT 1, protocol V5
    S-->>C: READY
    C->>S: PREPARE SELECT at, value FROM readings WHERE sensor = ?
    S-->>C: statement id and the usual result_metadata_id M
    C->>S: EXECUTE with M and SKIP_METADATA
    S-->>C: TRIE_ROWS with METADATA_CHANGED, new id M2, column specifications, layout, segments
    Note over C: keeps M2 with the columns and the layout
    C->>S: EXECUTE with M2 and SKIP_METADATA
    S-->>C: TRIE_ROWS with NO_METADATA, no column specifications or layout
```

M2 is a hash of M and the layout. The layout does not hold table-wide column positions. It describes the selected
columns only, so adding or dropping a column that the statement does not select leaves the layout and its id unchanged,
and clients keep skipping metadata. ([`TrieLayoutDescriptor.java:53–60`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/TrieLayoutDescriptor.java#L53-L60), [`ExecuteMessage.java:243–261`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/ExecuteMessage.java#L243-L261),
[`ResultSet.java:470–480`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/cql3/ResultSet.java#L470-L480))

### What a `TRIE_ROWS` result contains

| Part | Field | Present |
|---|---|---|
| Result metadata | flags, column count | always |
| | paging state | on a page that has more pages after it, also with `NO_METADATA` |
| | new metadata id | with `METADATA_CHANGED`, which is set on the first execution and after the table or the layout changed |
| | column specifications, layout descriptor | whenever `NO_METADATA` is not set |
| Segments | segment count | always |
| Each segment | flags (1 byte), row count | always |
| | partition key | if the segment is one partition (`0x01`) |
| | column map | if flagged (`0x10`) |
| | length and bytes of the live trie | always |
| | row order | if flagged (`0x08`) |

A segment is the live trie of one partition, or of a run of partitions in a range read. The segment flags are `0x01`
single partition, `0x02` reversed, `0x04` has a static row, `0x08` has a row order and `0x10` has a column map. The
column map pairs column numbers in the trie with positions in the result, and is sent when they are not in the layout's
default order. ([`ResultMessage.java:430–438`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/ResultMessage.java#L430-L438), [`ResultMessage.java:571–687`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/ResultMessage.java#L571-L687))

**Row order for SAI.** An SAI `ORDER BY` result is not paged and has one segment. The trie holds its rows in key order,
which is not the order the client asked for. After the trie bytes come as many unsigned vints as there are rows. The
first is the position in the trie of the first row of the result, the second that of the second row, and so on. The
receiver checks that they form a permutation.
For a trie with rows `at = 3` (score 0.72), `at = 5` (0.91) and `at = 9` (0.85), the row order `1, 2, 0` returns
`at = 5`, then `at = 9`, then `at = 3`.

Clients without `TRIE_FORMAT` benefit as well. When the read took the trie path, their `ROWS` result is encoded
straight from the trie in one walk by `TrieRowsEncoder`. That needs only `trie_read_path_enabled`. For the client-side
`TRIE_FORMAT=1` and row-order implementations, see the
[Java driver review guide](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/drivers/java-driver.html)
and the
[Rust driver review guide](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/drivers/scylla-rust-driver.html),
or [section 13](#13-updated-drivers-and-review-guides) for all five updated driver forks.

## 10. Checksums, scrub, verify and streaming

Copying bytes without decoding them is only safe if damaged bytes are caught first. A row-based compaction would trip
over many kinds of damage while it deserializes. A byte copy would pass them on. The branch therefore leans on chunk
checksums wherever it copies, and gives the operator's tools a way to find partitions without trusting the index.

### Where the checksums are

A partition frame has no checksum of its own. The data is covered by the checksums of its chunks. Compressed SSTables
store one with every compressed chunk, as they always did. Uncompressed SSTables store one for every 4 KiB in `CRC.db`.
That finer grain is the default-path change listed in section 2.

- **Reads** check a chunk by the table's `crc_check_chance` when it is loaded, unless the file is memory-mapped. A
  mismatch throws `CorruptSSTableException`. The chunk cache remembers that a chunk was checked, in the top bit of the
  offset it stores for the chunk, and reads of a `trie` SSTable skip some per-cell sanity checks on checked chunks.
  ([`ChunkCache.java:356–360`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/cache/ChunkCache.java#L356-L360))
- **Compactions that merge tries, scrub, `nodetool verify -f -e` and streams of ranges** read through a reader that
  checks every chunk, whatever `crc_check_chance` says and also when the data is memory-mapped.
  ([`TrieTableReader.java:570–574`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableReader.java#L570-L574))
- **If `CRC.db` is missing or too short**, there is nothing to check against. `nodetool verify -f -e` fails and
  SSTables from outside the cluster are refused. Scrub, streams of ranges and trie compactions log a warning that names
  the file and go on by reading the data instead of copying it, which finds some damage but can keep damaged values.
  ([`ChunkChecksums.java:80–100`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/util/ChunkChecksums.java#L80-L100))

### Scrub finds frames from the end

Scrub does not use `Partitions.db`. Every frame ends with a trailer that gives its length, so the scrubber walks
`Data.db` backwards from the end, trailer by trailer, and then validates the frames in file order. Where a trailer is
damaged, it searches for the last intact one before it and treats the gap as a damaged part.

In an uncompressed `Data.db` with one damaged 4 KiB chunk, every frame that overlaps the chunk is skipped and the
others are rewritten into a new SSTable. Scrub also skips a partition whose key is not after the previous one, and
rewrites the summaries of partitions where only the summary was wrong. On counter tables and secondary index tables it
fails instead of skipping, unless told to skip. The offline scrubber works on an SSTable whose `Partitions.db` is
missing or unreadable. If the footer is lost with it, it has to assume that columns are numbered as in the current
table, which is only right if no column was added or dropped since. ([`TrieTableFrameScanner.java:35–44`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableFrameScanner.java#L35-L44),
[`TrieTableScrubber.java:122–138`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableScrubber.java#L122-L138))

### Verify has three depths

- `nodetool verify -f` checks the digest of the data file, the footer of `Partitions.db`, the statistics, the Bloom
  filter and the SAI components.
- With `-f -e`, or if the SSTable has no digest, it also walks the whole partition index and checks the checksum of
  every chunk.
- With `-f -e -v` it reads every partition and checks its structure and content, and that the summaries and statistics
  agree with the data.

`nodetool verify` refuses to run without `-f` ([`Verify.java:81–85`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/tools/nodetool/Verify.java#L81-L85)). The deepest check also guards the door. Reads
trust the structure of the tries, so `trie` SSTables from outside the cluster are checked at that depth and refused if
malformed: by `nodetool import`, by `sstableloader` before it streams, and by the nodes that receive a bulk load.
`-Dcassandra.sstable.trie.verify_external_paths=false` turns that off. `nodetool import` skips it with `--no-verify` or
`--quick` and always does it with `-e`. ([`TrieTableVerifier.java:79–134`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableVerifier.java#L79-L134), [`SSTableImporter.java:480–492`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/SSTableImporter.java#L480-L492))

### Streaming part of an SSTable

When a repair or a bootstrap needs only some token ranges of a `trie` SSTable, the sender decides partition by
partition whether to send the frame's bytes or to fall back to rows.

```mermaid
flowchart TD
    P{"Does the peer accept trie SSTables,<br/>and is the table free of counters?"}
    P -->|"no"| L["Rows, in the existing stream format"]
    P -->|"yes"| K{"Checksums of the SSTable?"}
    K -->|"missing or too few"| W["Every partition as rows,<br/>with a warning that names the SSTable.<br/>A damaged value can still be sent."]
    K -->|"a chunk does not match"| X["The stream fails and reports<br/>a corrupt SSTable"]
    K -->|"complete, chunk matches"| Z{"Frame of 4 MiB or less?"}
    Z -->|"yes"| F["The frame's bytes,<br/>from its start to its root"]
    Z -->|"no"| R["This partition as rows"]
```

This tagged stream is used only when the peer accepts `trie` SSTables and the table has no counters. A partition in it
starts with a tag: `1` for a frame, `2` for rows, and `0` ends the stream. The receiver holds a frame in memory, which
is the reason for the size limit. The limit of 4 MiB applies to the frame from its start up to and including the root,
without the trailer. It checks that it owns the partition's token and writes it in its own selected format, so a node
that writes `bti` can receive frames. ([`TrieTableStreamWriter.java:99–141`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/streaming/TrieTableStreamWriter.java#L99-L141), [`TrieTableStreamReader.java:96–115`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/streaming/TrieTableStreamReader.java#L96-L115))

## 11. How to review it

Review the tree as it is at the pinned commit, one subsystem at a time, in the order below. Later commits on the branch
reworked earlier ones, so reading the commits in order means reviewing code that no longer exists. Each wave builds on
the ones before it. Wave 6 is where a mistake would cost the most, and it is easier with waves 2 and 3 in mind.

### Wave 1: compatibility, versions and the default-path changes

Files: [`MessagingService.java:294–306`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/net/MessagingService.java#L294-L306), [`MessagingService.java:434–457`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/net/MessagingService.java#L434-L457), [`StorageCompatibilityMode.java:167–176`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/utils/StorageCompatibilityMode.java#L167-L176),
[`DatabaseDescriptor.java:1732–1759`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/config/DatabaseDescriptor.java#L1732-L1759), [`Config.java:568–573`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/config/Config.java#L568-L573), [`Verb.java:249–254`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/net/Verb.java#L249-L254), [`DataComponent.java:43–47`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/DataComponent.java#L43-L47),
[`Mutation.java:654–737`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/Mutation.java#L654-L737), [`CommitLog.java:523–547`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/commitlog/CommitLog.java#L523-L547), [`DataStax40TrieTableUpgradeTest.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/test/distributed/org/apache/cassandra/distributed/upgrade/DataStax40TrieTableUpgradeTest.java), [`NEWS.txt:404–481`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/NEWS.txt#L404-L481)

- Walk every supported upgrade and rollback. This release speaks DS 23, which serializes as DS 21, and stores partition
  updates as DS 21 in `UPGRADING` and `NONE`. DS 22 serializes as DS 20. Commit logs, hints, the batchlog and Paxos
  state written at DS 21 cannot be read by earlier 5.0 releases. Is every point of no return in `NEWS.txt`? Rewriting
  `trie` SSTables to `bti` is necessary for a rollback and not sufficient.
- With all three switches off, does any of the six default-path changes of section 2 alter results, on-disk bytes that
  older nodes read, or timing in a way a test would not catch?
- Are DS 30 (DataStax 6.0) peers excluded from trie reads and whole-file `trie` streams in every place that checks a
  peer's version?
- Is `trie` refused as selected format in every storage mode but `NONE`, and with SAI version `aa`?

### Wave 2: the on-disk trie and the `trie` format

Files: [`OnDiskTrie.md`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/OnDiskTrie.md), [`OnDiskDeletionAwareTrie.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/OnDiskDeletionAwareTrie.java), [`OnDiskDeletionAwareCursor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/OnDiskDeletionAwareCursor.java), [`OnDiskCursor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/OnDiskCursor.java),
[`ForwardOnDiskTrieWriter.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/ForwardOnDiskTrieWriter.java), [`TrieTableFormat.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableFormat.java), [`TrieTablePartitionWriter.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTablePartitionWriter.java),
[`TrieTableWriter.java:1113–1145`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableWriter.java#L1113-L1145), [`TrieTableWriter.java:1637–1661`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableWriter.java#L1637-L1661), [`TrieTablePartitionIndex.java:51–125`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTablePartitionIndex.java#L51-L125),
[`FrameTrailer.java:32–77`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/FrameTrailer.java#L32-L77), [`TrieTableFooter.java:34–62`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableFooter.java#L34-L62), [`TrieTableSerDe.java:67–173`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableSerDe.java#L67-L173), [`TrieCellCodec.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/rows/TrieCellCodec.java),
[`PackedCells.java:42–61`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/rows/PackedCells.java#L42-L61), [`AdaptiveChunkLength.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/AdaptiveChunkLength.java), [`FileHandle.java:597–666`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/util/FileHandle.java#L597-L666)

- Is everything below a partition's root really independent of its position and of the SSTable it is in? Look for any
  encoding below the root that depends on the SSTable's statistics or on the partition's base values, other than
  through the root.
- Do the two root types, the cell codec and packed cells round-trip the awkward values: empty and null values, TTLs,
  `Long.MIN_VALUE` timestamps, local deletion times past 2038, and columns that were dropped, re-added or renumbered?
- Can a reader that was opened early see bytes that the writer later truncates and rewrites? Check the reset of the
  data and index writers together, the tail of the partition index, partial compressed chunks, and the invalidation of
  the chunk cache.
- Does the page arithmetic of an encrypted `Partitions.db` match what `bti` does for its indexes? Can a node larger
  than a page occur in an encrypted file, and what happens then?
- The footer version is 4 and the format is not frozen. Is there anything in the layout that should change before it
  is?

### Wave 3: writes, the memtable and the flush

Files: [`TrieWriteEncoder.java:66–76`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/TrieWriteEncoder.java#L66-L76), [`Mutation.java:654–737`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/Mutation.java#L654-L737), [`CommitLog.java:523–547`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/commitlog/CommitLog.java#L523-L547),
[`InMemoryBaseTrie.java:113–125`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/InMemoryBaseTrie.java#L113-L125), [`TrieMemtable.java:574–614`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/memtable/TrieMemtable.java#L574-L614), [`TrieMemtable.java:1171–1244`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/memtable/TrieMemtable.java#L1171-L1244),
[`PartitionUpdate.java:119–126`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/PartitionUpdate.java#L119-L126), [`TriePartitionUpdateSerializer.java:303–309`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/TriePartitionUpdateSerializer.java#L303-L309),
[`TriePartitionUpdateSerializer.java:384–403`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/partitions/TriePartitionUpdateSerializer.java#L384-L403), [`TrieTableWriter.java:335–448`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableWriter.java#L335-L448)

- **The write-epoch skip.** Can any update that holds a deletion, a tombstone cell or anything expiring report
  `mayHaveDeletionOrExpiring() == false`? Check every way an update is built or changed: the direct encoder, the
  builders, merges of updates, deserialization from peers, and updates whose columns are filtered after the fact.
- Follow the argument of section 6 against the code. Is there a sequence of a pure live write and a deletion check in
  which the check returns a wrong answer without seeing a newer live entry? Consider expiring data that was live when
  the response was built.
- For writes that keep the epochs, are the stores ordered so that a reader of the shard's and the partition's epoch can
  never see a finished state from the middle of a write?
- The serialized bytes of a mutation are now shared between the message, the commit log and the update's trie. Is
  there any path that changes them, or that keeps them alive past the buffer they came from?
- The encoder and the regular builder must produce the same update for the same statement. What decides which one
  runs, and do the tests compare both for the same inputs?
- When a leaf's content shares a storage slot with its single-child chain node, does every transformation of that node
  move the content out first, and is the slot released once?

### Wave 4: compaction and streaming

Files: [`CompactionTask.java:326–341`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/CompactionTask.java#L326-L341), [`TrieCompactionMerger.java:82–92`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/TrieCompactionMerger.java#L82-L92), [`TrieCompactionMerger.java:301–391`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/TrieCompactionMerger.java#L301-L391),
[`TrieCompactionMerger.java:870–907`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/TrieCompactionMerger.java#L870-L907), [`TrieCompactionMerger.java:1074–1092`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/TrieCompactionMerger.java#L1074-L1092), [`PackedCellsMerge.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/compaction/PackedCellsMerge.java),
[`LiveRowCopy.java:40–120`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/LiveRowCopy.java#L40-L120), [`LivePartitionCopy.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/LivePartitionCopy.java), [`TrieTableWriter.java:1179–1252`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableWriter.java#L1179-L1252),
[`TrieSchemaNormalizer.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieSchemaNormalizer.java), [`CassandraOutgoingFile.java:207–239`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/streaming/CassandraOutgoingFile.java#L207-L239), [`TrieTableStreamWriter.java:44–141`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/streaming/TrieTableStreamWriter.java#L44-L141),
[`TrieTableStreamReader.java:63–115`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/streaming/TrieTableStreamReader.java#L63-L115)

- For each of the three copy levels, list what must be true for a copy to be right, and find where the code checks it.
  Cases to try: a row whose cells have different timestamps, a row with a TTL that has not expired yet, a partition
  deletion that lies between a row's cells in the file, renumbered columns, a purgeable deletion next to a copied row.
- Does the merged output have the same effective content as an iterator compaction of the same inputs? Entries covered
  by a deletion may differ physically. Nothing a read can observe may differ.
- Can a collection whose elements are packed in one input and on branches in another be merged with a deletion of the
  column and with element tombstones, in every order?
- When a row is copied, the deletions that the partition's deletion branch holds under that row's path are still
  written by the merge. Can the copied row and those deletions disagree, for example when another input deletes part of
  the row?
- Can a partition end up empty after purging, and is it then left out of the data, the index, the Bloom filter and the
  statistics alike?
- The stream receiver reuses one buffer for the frames it reads. Does anything keep a view of that buffer after the
  frame is appended?
- Does the fallback to rows happen in each case of the streaming diagram, and does a checksum mismatch fail the stream
  instead of sending the bytes?

### Wave 5: checksums, scrub, verify and import

Files: [`ChecksumWriter.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/util/ChecksumWriter.java), [`ChunkChecksums.java:66–99`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/util/ChunkChecksums.java#L66-L99), [`FileHandle.java:597–666`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/util/FileHandle.java#L597-L666), [`ChunkCache.java:356–360`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/cache/ChunkCache.java#L356-L360),
[`TrieTableReader.java:570–574`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableReader.java#L570-L574), [`TrieTableFrameScanner.java:35–44`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableFrameScanner.java#L35-L44), [`TrieTableScrubber.java:122–138`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableScrubber.java#L122-L138),
[`TrieTableVerifier.java:79–134`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableVerifier.java#L79-L134), [`TrieTableStructureVerifier.java:102–108`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableStructureVerifier.java#L102-L108),
[`TrieTableReaderLoadingBuilder.java:186–209`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/io/sstable/format/trie/TrieTableReaderLoadingBuilder.java#L186-L209), [`SSTableImporter.java:480–492`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/SSTableImporter.java#L480-L492)

- Tell apart a `CRC.db` that is missing, too short, longer than the data needs, and wrong. What does each do to reads,
  compactions, scrub, verify and streams?
- Reads of checked chunks skip some per-cell checks. Which checks, and is there a way for an unchecked chunk to be
  marked as checked, for example through the chunk cache after a file is replaced?
- Can bytes inside a value that look like a frame trailer make the backward scan pick a wrong frame boundary, and does
  the forward validation catch it?
- Does the structure check of `verify -f -e -v` cover every frame and every index entry, including that the frames fill
  the whole file?
- Offline scrub of an SSTable with an unreadable footer takes the column numbering from the current schema. Is the
  operator told, and can the wrong numbering write plausible but wrong data?

### Wave 6: the trie read path (highest risk)

Files: [`TrieReadEligibility.java:68–219`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadEligibility.java#L68-L219), [`TrieReadPlan.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadPlan.java), [`TrieReadCommand.java:33–48`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadCommand.java#L33-L48),
[`TrieReadRequest.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadRequest.java), [`TrieReadResponse.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadResponse.java), [`TrieCoordinatorExecutor.java:444–600`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieCoordinatorExecutor.java#L444-L600),
[`TrieLocalReadExecutor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieLocalReadExecutor.java), [`TrieDeletionSummaryBuilder.java:153–430`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieDeletionSummaryBuilder.java#L153-L430), [`TrieDataResolver.java:1400–1687`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieDataResolver.java#L1400-L1687),
[`TrieReadMergeResolver.java:362–391`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadMergeResolver.java#L362-L391), [`TrieDeletionCheckExecutor.java:85–304`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieDeletionCheckExecutor.java#L85-L304), [`TrieBlockingReadRepair.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieBlockingReadRepair.java),
[`TrieReadRepairDiffBuilder.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadRepairDiffBuilder.java), [`TrieReadVerbHandlers.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadVerbHandlers.java), [`Tracker.java:190–211`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/lifecycle/Tracker.java#L190-L211), [`Tracker.java:684–688`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/lifecycle/Tracker.java#L684-L688),
[`RefCountedTrieBuffer.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/RefCountedTrieBuffer.java), [`TrieLocalReadExecutorTest.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/test/unit/org/apache/cassandra/service/reads/trie/TrieLocalReadExecutorTest.java)

- **The central claim.** For every pair of replica states, does the merged result equal what the existing path returns?
  Take one live entry and one replica that did not return it, and enumerate: listed deletion, summarized span that
  covers it, span that does not, no deletion at all. Then add equal timestamps, expiring cells, and a row that exists
  only through its cells.
- **Spans.** A span must cover every key at which the replica holds a deletion that it did not list, and its newest
  timestamp must not be lower than any of them. Check how spans are merged when they run over their own budget, and
  that static rows and partition deletions are covered.
- **Races around the deletion check.** Is the tracker's counter incremented for every change of the view, and before or
  after the new view is visible? What if the partition was not in the memtable when the response was built and is
  there at the check? What if a flush moves the data between the two?
- **Retries and fallbacks.** After a retry status the coordinator reads again once and then gives the query to the
  existing path. Are responses released on every one of those exits, and on timeouts, cancelled speculative reads and
  late callbacks?
- **Short reads and limits.** When replicas stop at different rows, the merge only trusts the part every replica has
  covered. Check that follow-up reads extend it correctly, for reversed reads and per-partition limits too.
- **Digests.** A deletion's local deletion time is left out of the digest, as the existing digests do. Can two
  responses with equal digests differ in anything the client can observe or that should be repaired?
- **Compared responses.** Is the full re-read forced in every case where a compared response cannot stand for a merged
  one, including a replica whose schema differs?
- **Buffers.** Responses hold reference-counted off-heap buffers, and cursors keep chunks of SSTables alive. Follow one
  response from the replica's read through asynchronous serialization, and one through the coordinator into a result
  set.

### Wave 7: storage-attached indexes on the trie path

Files: [`TrieSaiReadExecutor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieSaiReadExecutor.java), [`TrieSaiLocalReadExecutor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieSaiLocalReadExecutor.java), [`TrieTopKResolver.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieTopKResolver.java),
[`TrieReadEligibility.java:149–173`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadEligibility.java#L149-L173), [`TrieSaiReadTest.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/test/unit/org/apache/cassandra/service/reads/trie/TrieSaiReadTest.java)

- Which index queries are eligible, and does each exclusion in the eligibility check have a test that shows the query
  falling back?
- When two replicas return the same key with different scores, or with equal timestamps and different values, which
  score does the top-K resolver use, and is the result the one the existing path gives?
- Does the resolver fall back whenever a response is summarized, incomplete or lacks scores? It does not read-repair.
  Is that documented where users will find it?
- A replica reuses the row it read for filtering as the row it returns. Can that skip a post-filter, or return a row
  that matched only on its static columns?
- A row of a `bti` or `big` SSTable is read without the values of columns that are fetched but not queried. Does every
  column that a filter or a score needs count as queried, also if the statement does not select it?
  ([`TrieSaiLocalReadExecutor.java:106–123`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieSaiLocalReadExecutor.java#L106-L123))

### Wave 8: native protocol `TRIE_ROWS` result sets

Files: [`StartupMessage.java:59–63`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/StartupMessage.java#L59-L63), [`StartupMessage.java:161–171`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/StartupMessage.java#L161-L171), [`ExecuteMessage.java:243–261`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/ExecuteMessage.java#L243-L261),
[`ResultMessage.java:430–438`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/ResultMessage.java#L430-L438), [`ResultMessage.java:552–687`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/ResultMessage.java#L552-L687), [`ResultMessage.java:762–771`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/ResultMessage.java#L762-L771),
[`TrieLayoutDescriptor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/transport/messages/TrieLayoutDescriptor.java), [`TrieProjection.java:73–87`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieProjection.java#L73-L87), [`TrieReadPlan.java:370–456`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieReadPlan.java#L370-L456),
[`TrieNativeReadExecutor.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieNativeReadExecutor.java), [`TrieRowsEncoder.java`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/service/reads/trie/TrieRowsEncoder.java), [`ResultSet.java:422–433`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/cql3/ResultSet.java#L422-L433), [`ResultSet.java:470–480`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/cql3/ResultSet.java#L470-L480)

- Can a connection that did not negotiate `TRIE_FORMAT=1`, or one on a protocol version before V5, ever be sent a
  `TRIE_ROWS` result?
- Does the layout-inclusive metadata id change whenever a client's cached layout would decode wrongly: a changed key
  type, a dropped and re-added selected column, a keyspace that is mapped to another name? Does it stay the same when
  it should?
- The decoder checks that a row order is a permutation. The column map is only checked for truncation. Should its slots
  be validated too?
- Is the `ROWS` result that `TrieRowsEncoder` writes byte for byte what the existing path writes for the same query,
  including duplicate columns in the selection and paging state?

## 12. Known issues and open items

These are open at the pinned commit.

- **A stale reference in a class comment.** [`OnDiskDeletionAwareTrie.java:34`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/tries/OnDiskDeletionAwareTrie.java#L34) refers to
  `OnDiskCursor#alternateInAscentSlot`, a name that `OnDiskCursor` does not have.
- **A test that asserts on a shared pool.** `TrieSaiReadTest#testVectorTopKOmitsUnprojectedVectorOnTrieTable` compares
  the bytes in use in the global networking buffer pool before and after a query ([`TrieSaiReadTest.java:209–222`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/test/unit/org/apache/cassandra/service/reads/trie/TrieSaiReadTest.java#L209-L222)).
  Any other activity on the pool makes it fail.
- **The format is not frozen.** SSTable version `aa` with footer version 4 is what this commit writes and the only
  footer version it reads. The upgrade and mixed-version tests should be run again on the final layout before it is
  declared stable.
- **Earlier builds in sections 2 through 5.** [Section 14](#14-benchmarks) names the build of each measurement. The KV
  read optimization and regression sweep ran on `9b9a5ef6ff2` and `111755115b0`, the 3-start feature ladder and
  writes/major compaction ran on `3e590ad2ec3`, and the RF=3 asynchronous suite ran on `e8c856a306a`. Sections 2
  through 5 are from earlier builds, and large collections and the write-epoch skip remain to be measured again on this
  commit.

- **The messaging version will change.** The branch uses DS 23 (113) for the trie verbs and trie streaming. It needs a
  number after 113 when it is rebased. Its switches over messaging versions serialize DS 23 like DS 21, the first version
  with the trie encoding of updates, and the new number has to do the same. Nodes with the present and the new number can't
  share a cluster, and commit logs, hints and SSTables of the present build aren't meant to be read by a later one.
- **The reason in a comment is the wrong way round.** [`TupleType#hasExactByteComparableOrder`](https://github.com/JeremiahDJordan/cassandra/blob/111755115b08815b1ccafadf09e2daf6a9fd9f55/src/java/org/apache/cassandra/db/marshal/TupleType.java#L257)
  returns `false`, which is right. For types such as `tuple<int, int>`, a null and an empty component have the same
  byte-comparable form, though `compare` tells them apart. The comment says that they can have different forms.
- **Compactions of very many overlapping SSTables.** In measurements of an earlier build, merging 50 overlapping `trie`
  SSTables with sets took 0.67 times the CPU of `bti`, and merging 200 took 1.42 times. The merge of collections
  (`CollectionMergeCursor`) took most of it. This hasn't been measured again.

## 13. Updated drivers and review guides

Section 9 describes `TRIE_ROWS` from the server's side. Two drivers can ask for it, the Java driver and the Rust
driver. The other three receive ordinary `ROWS` results, and their branches improve how they speak protocol V5 and
decode rows. Each driver has one branch to review, with a guide of its own that explains the code, suggests a reading
order and lists what to check.

| Driver | Branch | Diff | What the branch does | Guide |
|---|---|---|---|---|
| [`java-driver`](https://github.com/JeremiahDJordan/java-driver) | [`cep57-b4-sai-vector`](https://github.com/JeremiahDJordan/java-driver/tree/cep57-b4-sai-vector) | [against `trunk`](https://github.com/JeremiahDJordan/java-driver/compare/trunk...cep57-b4-sai-vector) | Asks for `TRIE_FORMAT=1` on protocol V5 connections, caches the trie layout with prepared statement metadata, and decodes `TRIE_ROWS` results, including the row order of SAI searches. | [Java guide](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/drivers/java-driver.html) |
| [`scylla-rust-driver`](https://github.com/JeremiahDJordan/scylla-rust-driver) | [`cep57-perf-fixes`](https://github.com/JeremiahDJordan/scylla-rust-driver/tree/cep57-perf-fixes) | [against `main`](https://github.com/JeremiahDJordan/scylla-rust-driver/compare/main...cep57-perf-fixes) | Adds protocol V5 with LZ4, `TRIE_FORMAT=1` with row order on top of it, and a connection whose reader and writer run in separate tasks. | [Rust guide](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/drivers/scylla-rust-driver.html) |
| [`python-driver`](https://github.com/JeremiahDJordan/python-driver) | [`cep57-perf-fixes`](https://github.com/JeremiahDJordan/python-driver/tree/cep57-perf-fixes) | [against `apache/base-trunk`](https://github.com/JeremiahDJordan/python-driver/compare/apache/base-trunk...cep57-perf-fixes) | Reworks V5 segment reading, the asyncio and libev loops and row decoding, and lets each request complete only once. It reads `ROWS` results only. | [Python guide](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/drivers/python-driver.html) |
| [`cassandra-gocql-driver`](https://github.com/JeremiahDJordan/cassandra-gocql-driver) | [`cep57-perf-fixes`](https://github.com/JeremiahDJordan/cassandra-gocql-driver/tree/cep57-perf-fixes) | [against `apache/base-trunk`](https://github.com/JeremiahDJordan/cassandra-gocql-driver/compare/apache/base-trunk...cep57-perf-fixes) | Frames and reads V5 segments without extra copies, stops using a connection after a partial write, and corrects tuple scanning and replica selection. It reads `ROWS` results only. | [Go guide](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/drivers/cassandra-gocql-driver.html) |
| [`cassandra-cpp-driver`](https://github.com/JeremiahDJordan/cassandra-cpp-driver) | [`cep57-perf-fixes`](https://github.com/JeremiahDJordan/cassandra-cpp-driver/tree/cep57-perf-fixes) | [against `apache/base-trunk`](https://github.com/JeremiahDJordan/cassandra-cpp-driver/compare/apache/base-trunk...cep57-perf-fixes) | Implements the released protocol V5 and LZ4, checks lengths before decoding, and corrects prepared statement, host and session handling. It reads `ROWS` results only. | [C++ guide](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/drivers/cassandra-cpp-driver.html) |

## 14. Benchmarks

The [benchmarks page](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/benchmarks.html) has the charts and the full tables. The workloads are synthetic, apart from one measurement with text embeddings. Each comparison is with `bti`, or with a feature turned off.
Each table names its host and build, and results of different hosts or builds are not combined.

| Measurement | Host and build | Result |
|---|---|---|
| [KV read optimization and regression sweep](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/benchmarks.html#kv-opt) | x86-64 host B (Ryzen AI Max+ PRO 495), `9b9a5ef6ff2` → `111755115b0` | Evenly paced client, 3 starts per cell. On 3-node KV reads (`LOCAL_QUORUM`, RF=3), `111755115b0` reaches 533±32k reads/s (+7% vs `bti`, -3% CPU) on the trie read path and 543±13k reads/s (+9% vs `bti`, -6% CPU) with `TRIE_FORMAT=1`. In the full regression sweep with `TRIE_FORMAT=1`, reads and 50/50 workloads gain +2% to +7% throughput (-2% to -6% CPU), while 3-node KV writes only stay within the spread (333.6±4.5k → 331.6±8.0k ops/s, 5 starts). |
| [Four-step feature ladder](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/benchmarks.html#ladder-steps) | x86-64 host B (Ryzen AI Max+ PRO 495), `3e590ad2ec3` | 3 starts per cell. Full stack (Step 4 vs `bti`) gains +8.0% to +17.3% max throughput on 1 node (-4.6% to -10.4% CPU/req) and +10.3% to +16.5% on 3-node time series, while 3-node KV was flat before `111755115b0` (-2.2% and -0.3%). Trie SSTables without the trie read path cost 9% to 13% read throughput. An apparent 1-node time-series p99 rise under `TRIE_FORMAT=1` was a 1 ms burst-pacing artifact in `latte`; re-measured with evenly spaced requests on `3e590ad2ec3`, `TRIE_FORMAT=1` is equal or better at every load (8% to 9% less CPU, +14% max throughput). |
| [Writes, major compaction and size](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/benchmarks.html#ladder-writes) | x86-64 host A (Ryzen AI Max+ PRO 395, SN850X), `3e590ad2ec3` | 3 starts per cell (`bti` vs `trie` SSTables). Unthrottled 4-task time-series major compaction cuts time by 35.8% and CPU by 37.4% (+55.5% MB/s, -1.6% size), while KV major compaction adds 3.8% time and 6.1% CPU (-0.5% size). Under 5-minute full-speed writes, TS gains +2.9% (1 node) and KV drops -1.7% (1 node) with UCS compacting more often on trie. |
| [RF=3 async reads and writes](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/benchmarks.html#ladder-async) | x86-64 host A (Ryzen AI Max+ PRO 395), `e8c856a306a` | 3 starts per cell on 3 nodes (`RF=3`, `QUORUM`, in memory) with `max_concurrent_async_writes=256`. All 4 workloads separate across starts, gaining +25.5% to +36.5% max throughput, -11.9% to -15.7% fixed-rate CPU and -15% to -59% fixed-rate p99. |
| [End-to-end reads and writes](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/benchmarks.html#e2e) | x86-64 host A, `86200abab2f` | On read-only `kv` and on `timeseries`, trie SSTables with the trie read path have 3.6% to 4.9% more peak throughput than `bti`, and 6.3% to 14.0% lower p99 latency at full load. The mixed `kv` workload loses 1.6% of throughput. The mean GC pause under writes is 19% shorter. |
| [SSTable reads and compaction](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/benchmarks.html#sstable) | x86-64 host A, `a0ca86ec1dd` and `1b3109fd2fe` | Reading one key of a large map takes 5.45 µs on the trie read path and 672.9 µs with `bti`. Compacting overwritten maps takes 0.39 times the CPU of `bti`. Checksums of uncompressed vectors cost 1% to 7% CPU without the chunk cache. |
| [Compaction, size and chunk sizes](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/benchmarks.html#compaction-study) | arm64 VM, `1b3109fd2fe`, and x86-64 host A | Compaction takes between 0.41 times the CPU of `bti`, with large collections, and 1.16 times, for `timeseries`. Files are between 9% smaller and 4% larger. A second part compares compression chunk sizes. |
| [Protocol versions and drivers](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/benchmarks.html#protocol-v5) | arm64 VM and x86-64 host C | Reads of 200 rows with `TRIE_FORMAT=1` reach 277% more throughput than protocol V4 with the Rust driver and 120% more with the Java driver, with 72% and 64% less server CPU. The changed drivers take 22% to 56% less client CPU than the unmodified ones on the workloads measured. |
