# CEP-57 Design Document & Review Guide (Trie Team)

[Explore the interactive guide with animated protocol flows and byte-layout explorers](https://jeremiahdjordan.github.io/ai-review-guides/cep57-review-guide/)

> [!IMPORTANT]
> **Branch Answer First:** **`datastax/cep57-arch-v2-5.0stack` (`29845a9a8aa`) is NOT the full CEP-57 implementation with all performance improvements.** It is an earlier architectural milestone (101 commits on the 5.0 review stack base `a8235e94691`).
>
> The **most complete pre-JA CEP-57 performance snapshot — excluding the async non-blocking coordinator series — is pinned at [`e9928a42bfd`](https://github.com/JeremiahDJordan/cassandra/tree/e9928a42bfd11b4c4fed42f17f3b18e31016450e)** (pushed on `JeremiahDJordan/cassandra` as `datastax/cep57-next-5.0stack`), which fast-forwards `29845a9a8aa` by **108 commits** (`209` commits above `a8235e94691`; `148` commits / `483` files / `+81,271 / -2,271` above the trie memtable foundation `c7e8b4243ec`).
>
> Note that the async branch (`053d8d9a1f5`, `datastax/cep57-next-5.0stack-async`) is a **sibling** of `e9928a42bfd`, not a child: both branch from `cfd3c8ba59f` (`e9928a42bfd` adds the single write-epoch optimization; `053d8d9a1f5` adds 7 async-series commits including a `ResultSet` paging/metadata decoder bug fix `aa6519c9d8d` that `e9928a42bfd` does not yet have). Always cite immutable commit SHAs when reviewing.

---

## 1. Branch Lineage & Scope (Immutable SHAs)

All source `file:line` references in this document refer to [`e9928a42bfd`](https://github.com/JeremiahDJordan/cassandra/tree/e9928a42bfd11b4c4fed42f17f3b18e31016450e/src/java/org/apache/cassandra) unless noted otherwise.

| Snapshot SHA | Fork Ref | Ancestry | Commits above `a8235e94691` | What Is Included / Excluded |
|---|---|---|---:|---|
| `c7e8b4243ec` | *(foundation)* | Base trie memtable stack | 61 | Deletion-aware trie memtables (`TrieMemtable`), basic/range cursors, trie partition updates |
| `29845a9a8aa` | `datastax/cep57-arch-v2-5.0stack` | Foundation + 40 | 101 | Initial `trie` SSTable format `aa` (footer v1), direct flush & compaction, `VERSION_DS_23` trie read path, `TRIE_ROWS` native protocol, direct CQL trie write encoding, SAI on trie SSTables, partition index, whole-SSTable & legacy subrange streaming. **Missing 108 perf/cleanup commits.** |
| `803b9cb9d02` | *(SAI PoC fork point)* | `29845a9a8aa` + 92 | 193 | Pre-cleanup CEP-57 (footer v1) + compact nodes, `PackedCells`, adaptive chunk length, 4 KiB uncompressed checksums, large-collection compaction branch copy, pre-freeze upgrade/tombstone tests |
| `cfd3c8ba59f` | *(cleanup tip)* | `803b9cb9d02` + 15 | 208 | 15-commit Dec 26–27 cleanup (`803b9cb9d02..cfd3c8ba59f`): footer v2 -> v3 -> v4, `ResponseUse`, single-read SAI, one-pass flush, copy-more compaction, raw partition-frame streaming |
| **`e9928a42bfd`** *(review target)* | **`datastax/cep57-next-5.0stack`** | `cfd3c8ba59f` + 1 | **209** | **Full pre-JA CEP-57 + all performance improvements** (adds `e9928a42bfd` pure-live memtable write-epoch skip). Excludes SAI `ja` work and the 7 async-series commits. |
| `053d8d9a1f5` | `datastax/cep57-next-5.0stack-async` | `cfd3c8ba59f` + 7 *(sibling of `e9928a42bfd`)* | 215 | Cleanup + 7 async-series commits (non-blocking native reads/writes, callback-driven replica completion, request-sensor optimization `797ceceae98`, `ResultSet` decoder fix `aa6519c9d8d`). Lacks `e9928a42bfd`. |
| `1c9d796200e` / `b26bd2b2997` | `poc/sai-ja-format` / `poc/sai-ja-format-next` | `803b9cb9d02` + 5 / + 7 | 198 / 200 | Separate SAI `ja` format work (`b26bd2b2997` adds Block-Max WAND, `LIKE`, filtered BM25, optional exact count pushdown). Not part of base CEP-57. |

```mermaid
flowchart LR
    BASE["a8235e94691<br/>5.0 Review Stack Base"]
    FND["c7e8b4243ec<br/>Trie Foundation (61)"]
    ARCH["29845a9a8aa<br/>cep57-arch-v2-5.0stack (101)"]
    FORK["803b9cb9d02<br/>Pre-Cleanup / SAI Fork (193)"]
    CLN["cfd3c8ba59f<br/>Cleanup Tip · Footer v4 (208)"]
    PERF["e9928a42bfd<br/>Review Target · 209 commits<br/>(cep57-next-5.0stack)"]
    ASYNC["053d8d9a1f5<br/>cep57-next-5.0stack-async (215)<br/>Missing epoch-skip; has aa6519c9d8d"]
    JA1["1c9d796200e<br/>poc/sai-ja-format (198)"]
    JA2["b26bd2b2997<br/>poc/sai-ja-format-next (200)"]

    BASE -->|"+61 trie foundation"| FND
    FND -->|"+40 architecture"| ARCH
    ARCH -->|"+92 perf & correctness"| FORK
    FORK -->|"+15 cleanup"| CLN
    CLN -->|"+1 write-epoch skip"| PERF
    CLN -->|"+7 async series"| ASYNC
    FORK -->|"+5 SAI JA PoC"| JA1
    FORK -->|"+7 SAI JA next"| JA2
```

> [!WARNING]
> **Format `aa` Footer Version & Freeze Status:** The public SSTable version string remains `aa`, while the internal `TrieTableFooter` version evolved from **1** (`29845a9a8aa` and `803b9cb9d02`) -> **2** (`14f01c13c8f`) -> **3** (`14521b7b4f3`, dropped per-partition checksums) -> **4** (`93041907612`, one-pass flush layout). Normal loading refuses footer versions other than `4` (`TrieTableFooter.java:59–62`). Format `aa` is not yet frozen.

---

## 2. High-Level Architecture & Scope of Changes

CEP-57 keeps Cassandra's partition data in **deletion-aware byte-comparable trie form end to end** — from CQL mutation encoding through `TrieMemtable`, commit log, `trie` SSTables (`Data.db` + `Partitions.db`), compaction, streaming, replica-to-coordinator trie read responses, and optionally all the way to the native protocol (`TRIE_ROWS`, `TRIE_FORMAT=1`) — avoiding repeated `BTreeRow` / `UnfilteredRowIterator` materialization, re-sorting, and re-encoding across layers.

```mermaid
flowchart LR
    CQL["CQL Client<br/>(Native Protocol V5+<br/>optional TRIE_FORMAT=1)"]
    WE["TrieWriteEncoder<br/>(direct CQL INSERT/UPDATE)"]
    CL["CommitLog<br/>(direct cached write)"]
    TM["TrieMemtable<br/>(live + deletion-aware tries;<br/>skip epoch on pure live)"]
    FL["One-Pass Direct Flush<br/>(TrieTableWriter)"]
    SS["TrieTable SSTable (aa, footer v4)<br/>Data.db + Partitions.db + 4KiB CRC.db (uncompressed)"]
    CP["TrieCompactionMerger<br/>(raw copy + PackedCellsMerge +<br/>large-collection branch copy)"]
    ST["TrieTableStreamWriter/Reader<br/>(raw frames <= 4MiB)"]

    CQL -->|INSERT/UPDATE| WE --> CL --> TM --> FL --> SS
    SS <--> CP
    SS <--> ST

    subgraph ReadPath["Opt-In Trie Read Path (DS 23..DS 29, Custom Verbs 501–506)"]
        EL["TrieReadEligibility + TrieReadPlan"]
        CO["TrieCoordinatorExecutor + TrieDataResolver<br/>(XXH3-128 logical digests,<br/>ResponseUse: MERGED/COMPARED/SINGLE/COUNT)"]
        DC["Step 2: TrieDeletionCheckExecutor<br/>(Verb 505/506, view/epoch/truncate guarded)"]
        RR["TrieBlockingReadRepair +<br/>TrieReadRepairDiffBuilder"]
        LO["TrieLocalReadExecutor / TrieSaiLocalReadExecutor<br/>(one-walk, direct cell seek, column skip)"]
    end

    CQL -->|SELECT| EL --> CO
    CO -->|TRIE_READ / TRIE_RANGE| LO
    LO --> TM
    LO --> SS
    CO -->|SUMMARIZED live candidates| DC
    CO -->|diff / repair| RR
    CO -->|TRIE_ROWS or TrieRowsEncoder -> ROWS| CQL
```

### Opt-In Controls vs Default-Path Changes

The major CEP-57 subsystems sit behind three boolean switches, one budget setting, and the SSTable format selector:

| `cassandra.yaml` Setting | Default | Scope & Notes |
|---|---|---|
| `sstable.selected_format` (`Config.java:396–403`) | `""` (resolves to `bti`, or `big` in `CASSANDRA_4`) | Selecting `trie` requires `storage_compatibility_mode: NONE` and SAI version `ba`+ (`DatabaseDescriptor.java:1732–1759`, `StorageCompatibilityMode.java:167–176`) |
| `trie_read_path_enabled` | `false` | Enables coordinator selection of internode trie read verbs (`501`–`506`) when all contacted peers support `VERSION_DS_23 <= version < VERSION_DS_30` (excludes DS 30 / 6.0; `MessagingService.java:294–306,435–455`) |
| `trie_read_exact_tombstone_budget` (`Config.java:568–573`) | `0` (`max(1, tombstone_warn_threshold / 16)`, or `64` if warn threshold <= 0 -> **62** at default 1,000) | Explicit positive value wins (`DatabaseDescriptor.java:5742–5761`). Exceeding entry count or byte cap `clamp(max_mutation_size / 64, 4 KiB, 256 KiB)` switches deletion summaries from `EXACT` to `SUMMARIZED` |
| `trie_native_protocol_enabled` | `false` | Enables `TRIE_FORMAT=1` (`ResultMessage.TrieRows`, kind `0x40`) and direct `TrieWriteEncoder` for eligible user-table CQL `INSERT`/`UPDATE`/batches |
| `adaptive_sstable_chunk_length_enabled` | `false` | Per-SSTable chunk length selection (4 KiB for <= 4 KiB avg rows, 16 KiB otherwise; uncompressed if compression saves < 12.5%); per-table override via `extensions` |

> [!CAUTION]
> **Changes Active Under Default Settings (Review Carefully Even Without Opt-In):**
> Several commits in `e9928a42bfd` change default execution paths regardless of the opt-in flags above and must be reviewed for default-path regression risk:
> 1. **Uncompressed 4 KiB `CRC.db` & `crc_check_chance = 1.0`:** Newly written uncompressed SSTables across all formats write 4 KiB checksums in `CRC.db` (`DataComponent.java:43–47,105–110`), and reads/compactions verify uncompressed non-`mmap` data by default.
> 2. **Single-update mutation length framing & cached buffer reuse** (`Mutation.java:654–737`, `CommitLog.java:523–547`, `d0db9bf2e72`, `d50c1017246`).
> 3. **Approximate-clock meters** (`CassandraMetricsRegistry.java:54`, `2d6e62f4096`).
> 4. **Batchlog hash sharding** across `TrieMemtable` shards (`c915a041b0d`).
> 5. **In-memory trie shared leaf/chain cell storage** (`InMemoryBaseTrie.java:113–125,703–718,792–798`, `41c4a5af2c8`) and **preservation of original SSTable starts during rewrites** (`35dcbd9618a`).

---

## 3. Core Subsystem Design

### 3.1 On-Disk `trie` SSTable Format (`aa`, Footer Version 4)
Packages: `org.apache.cassandra.io.sstable.format.trie`, `org.apache.cassandra.db.tries`, `org.apache.cassandra.db.rows`

- **Data model (`OnDiskDeletionAwareTrie`, `TrieTablePartitionWriter`, `OnDiskCursor`, `OnDiskDeletionAwareCursor`):**
  - Each partition in `Data.db` is stored in ascending decorated-key order as a self-contained `OnDiskDeletionAwareTrie` frame (`TrieTablePartitionFrame`), written by `TrieTablePartitionWriter` via `ForwardOnDiskTrieWriter` (collecting the root deletion branch separately, `TrieTablePartitionWriter.java:58–68,353–354`).
  - Live entries live in the primary on-disk trie; a node's deletion branch (partition, range, row, complex-column, or cell deletions) is itself a complete on-disk range trie in the same stream, wired via `ContentStyle.ALTERNATE_BRANCH` and `OnDiskCursor.alternateBranch()` (`OnDiskCursor.java:764–770`, `OnDiskDeletionAwareCursor.java:45–53,86–92`; note that `OnDiskDeletionAwareTrie.java:34` Javadoc still has a stale reference to `alternateInAscentSlot`).
  - All internal trie pointers are **relative backward offsets** from the referencing node. Because bytes below the partition root depend on nothing outside the partition, a live subtrie can be copied byte-for-byte into a compacted SSTable (writing a new SSTable root, `TrieTableWriter.java:1240–1252`), a raw stream frame, or a trie read response (`TrieTableSerDe#rawPartitionRoot` writes the compact response root `TYPE_PARTITION_DATA = 10`, `TrieTableSerDe.java:150–172`).
- **Compact encoding (`TrieCellCodec`, `TrieTableSerDe`, `PackedCells`, `PackedCellsBuilder` in `db.rows`):**
  - One-byte cell type + flags (`TrieCellCodec.java:52–68`, `387c7101fcc`), with some compact leaves omitting the implied cell header entirely, and row timestamps encoded once per row when shared.
  - Partition root payloads use either `TYPE_LIVE_PARTITION` (`0x60`, bit-packed flags) or general `TYPE_PARTITION` (`11`), always starting with the type byte followed by partition key length and bytes (`TrieTableSerDe.java:48–69,95–103`). Partition `EncodingStats` deltas anchor to the first content carrying timestamps/deletion times, allowing single-pass writes.
  - Complex collections (`set`/`list`/`map`/UDT) with exact cell-path ordering up to a configurable byte limit (default **16,384 bytes**, `0` disables packing; `CassandraRelevantProperties.java:1405–1407`, `TrieTablePartitionWriter.java:394–398`) are packed into a single `PackedCells` payload (which may also carry its own complex and element deletions).
- **Framing & Partition Index (`FrameTrailer`, `TrieTablePartitionIndex`, `TrieTableFooter`):**
  - Each partition frame in `Data.db` ends with a `FrameTrailer` carrying the frame length (distance from frame start to root) plus framing magic `TRP` (`0x545250`): **5 bytes** for short lengths, **15 bytes** (`short 0, long frameLength, short 0, TRP`) for extended lengths (`FrameTrailer.java:32–40,59–77`).
  - `Partitions.db` stores a shortest-distinguishing-prefix trie (plus hash bits, mirroring `BtiFormat`) mapping keys to root offsets in `Data.db` (1 hash byte + 1–8 byte sized integer root position, not an unsigned vint). Callers verify the full key against the partition root.
  - `Partitions.db` ends with `TrieTableFooter` (`TrieTableFooter.java:59–62,190–212,256–259`): metadata section (`staticIndexes`, `regularIndexes`, optional `maxDeletionOrExpiringTimestamp`, `partitionCount`, `dataLength`, `firstKey`, `lastKey`), plus a **36-byte** fixed trailer (`rootPosition` 8 B, `metadataOffset` 8 B, `metadataLength` 4 B, `formatVersion = 4` 4 B, `crc32c` 4 B covering metadata + first 24 trailer bytes, `TRIETBL2` 8 B).

```mermaid
flowchart TB
    subgraph Lookup["1. Partitions.db Lookup (Shortest Prefix + Full-Key Verify)"]
        FTR["TrieTableFooter (v4, 36 B Trailer + CRC32C + TRIETBL2)"] -->|"Index root on open"| PFX["Shortest Distinguishing Prefix"]
        DK["Decorated Key Bytes"] --> PFX
        PFX --> HB["Check Hash Byte + 1..8 B Sized Root Pos"]
    end

    subgraph DataDB["2. Data.db Partition Frame (Physical L->R, Pointers Walk Backward)"]
        FS["frameStart"] --> NODES["Live Trie Nodes + Interleaved Deletion Range Tries<br/>(Relative Backward Offsets · ContentStyle.ALTERNATE_BRANCH)<br/>PackedCells (0x80, 16 KiB packing budget)"]
        NODES --> ROOT["Root Node Written Last<br/>(0x60|liveFlags: keyLen -> key -> [moreFlags] -> stats -> summary;<br/>0x0B: keyLen -> key -> flags -> stats -> summary)"]
        ROOT --> RPOS["root pos / trailer start<br/>(Read node code backward)"]
        RPOS --> TRL["FrameTrailer: 5 B (uint16 + TRP) or 15 B (00 00 + int64 + 00 00 + TRP)"]
    end

    subgraph CRCDB["3. CRC.db & Chunk Cache"]
        CRC["4 B chunk-size header + 4 B CRC32 per 4 KiB uncompressed"] --> CC["ChunkCache Verified Bit (Long.MIN_VALUE on offset)<br/>Zero extra field; skips redundant cell header checks"]
    end

    HB -->|"Seek to root pos"| RPOS
    RPOS -->|"Compare full partition key"| ROOT
    NODES -.->|"4 KiB chunk checksum"| CRC
```
  - When `Data.db` is encrypted, `Partitions.db` is encrypted page by page (`TrieTablePartitionIndex.PageLayout`), with all index offsets expressed as logical content positions excluding per-page encryption trailers.
- **Checksums & Adaptive Chunk Length (`FileHandle`, `ChunkChecksums`, `AdaptiveChunkLength`):**
  - Newly written uncompressed SSTables across formats write a checksum every **4 KiB** in `CRC.db`. Ordinary reads and iterator compactions verify uncompressed non-`mmap` chunks per `crc_check_chance` (default `1.0`; `FileHandle.java:598–605,637–665`). Direct trie compaction and verification scans **force** checksum verification of all available chunks, including through a separate verifying reader when data is memory-mapped (`TrieTableReader.java:538–560`, `TrieCompactionMerger.java:1614–1616`). Missing or short `CRC.db` files weaken those checks (`ChunkChecksums.java:84–99`).
  - The chunk cache records per chunk whether its checksum was verified without extra memory; `trie` reads on verified chunks skip redundant per-cell checks while retaining bounds and `max_value_size` checks.
  - `adaptive_sstable_chunk_length_enabled` (`AdaptiveChunkLength.java:65–72,83–142,160–204,224–233`): flush samples up to 64 KiB of serialized input; compaction uses input stats for average size and samples distributed blocks for compressibility; sliced inputs, encrypted compressors, `NoopCompressor`, streaming, and `CQLSSTableWriter` bypass adaptive selection.

### 3.2 Write Path, Memtable & One-Pass Direct Flush
Packages: `org.apache.cassandra.db.partitions`, `org.apache.cassandra.db.memtable`, `org.apache.cassandra.db.commitlog`

- **Direct CQL-to-Trie Encoding (`TrieWriteEncoder`):**
  - Client-built `TRIE_MUTATION` was prototyped early and **removed in `4898a018f8d`**.
  - When `trie_native_protocol_enabled: true` and `TrieMemtableFactory` supplies the trie partition-update factory (`TrieMemtableFactory.java:68–72`), eligible user-table `INSERT`, `UPDATE`, and batches containing only them encode straight from CQL terms into serialized trie `PartitionUpdate` bytes (DS 21/23 cached single-update encoding, independent of client `TRIE_FORMAT` negotiation; `ModificationStatement.java:223–240`, `BatchStatement.java:387–395`, `TrieWriteEncoder.java:66–76,359–368,395–449`). Duplicate clusterings/cell paths, row or complex deletions, oversized updates, LWTs, counters, list read-before-write, and `DELETE` revert cleanly to the standard builder.
- **Skip Write-Epoch Tracking for Pure Live Updates (`e9928a42bfd`):**
  - `PartitionUpdate.mayHaveDeletionOrExpiring` conservatively defaults to `true` for untracked implementations and local replay, while remote deserialization validates and derives the flag so remote pure live non-expiring updates also skip write-epoch tracking (`TriePartitionUpdateSerializer.java:303–309,384–403`, `TrieMemtable.java:576–602,1149–1157,1211–1220`).
  - Safe because pure live non-expiring inserts publish atomically via `FORCE_COPY_PARTITION_BOUNDARY` and cannot shadow a Step 2 candidate without placing a live entry with timestamp **`>= minTimestampOfInterest`**, which `TrieDeletionCheckExecutor` detects and retries (`TrieDeletionCheckExecutor.java:293–306`). Tracked writes (containing deletions or expiring data) retain the opening store-store fence and closing release store.
- **One-Pass Direct Memtable Flush (`TrieTableWriter.java:335–366,401–402,432–447`, `93041907612`):**
  - Requires compatible column numbering and primary-key-only flush observers. Flushes partitions directly in one pass; when a partition has deletions and observers exist, it walks the original in-memory partition trie a second time for primary keys (separate from the disk readback used for large observer batches).

### 3.3 Compaction, Streaming, Scrub & Verify
Packages: `org.apache.cassandra.db.compaction`, `org.apache.cassandra.db.streaming`, `org.apache.cassandra.io.sstable.format.trie`

- **Trie-Native Compaction (`TrieCompactionMerger`, `PackedCellsMerge`):**
  - Eligible when all inputs and output are `trie` SSTables, compaction controller behavior permits, only SAI secondary indexes exist, and the table does not use strict liveness, counters, or `system.paxos` (`CompactionTask.java:326–344`, `TrieCompactionMerger.java:273–295`).
  - Merges deletion-aware cursors directly, dropping covered deletions (`065ec818fa8`) while buffering active deletions up to an ~2 GiB in-memory trie limit (`TrieCompactionMerger.java:331`). Compares **effective content** against BTI (covered physical entries can differ; `TrieCompactionComparison.java:89–93`).
  - Evaluates raw-copy eligibility at **partition, row, and large-collection element-branch granularity** (`81d702d19c0`, `a076601437f`, `TrieCompactionMerger.java:351–359,854–865,1035–1051`).
  - Feeds SAI index observers from retained output bytes in memory up to a **16 MiB** retention budget, falling back to disk readback above that (`TrieTableWriter.java:154–159,1481–1504,1556–1573`, `a076601437f`; initial SAI compaction readback was `7a9be3c15f9`).
  - Schema column renumbering is applied lazily via `TrieSchemaNormalizer` / `TrieSchemaRemappingCursor` / `TrieSchemaRowRemappingCursor` (`5ad442bb0be`) so only rows actually read or rewritten pay remapping cost.
- **Trie Streaming (`TrieTableStreamWriter`, `TrieTableStreamReader`, `TrieTableLegacyStreamWriter`):**
  - Whole-SSTable streaming works between `storage_compatibility_mode: NONE` peers (`CassandraEntireSSTableStreamReader.java:281–289`).
  - Sub-range streaming (`d0db9bf2e72`) sends raw `trie` partition frames up to **4 MiB inclusive** (frame contents excluding trailer) when peers accept `trie` SSTables (`TrieTableStreamWriter.java:44–59,109–135`). Counter tables and incompatible peers use legacy row streaming; receivers write in their own selected format and validate token ownership (`TrieTableStreamReader.java:63–78,100–115`).
  - **Missing `CRC.db` caveat (`f3ac8128405`):** When `CRC.db` is missing, the sender refuses to copy unchecked raw frames and falls back to row streaming with a warning naming the file. Note that **row fallback can still transmit damaged values** (the writer logs an explicit warning); it avoids blindly copying unchecked frames rather than guaranteeing uncorrupted values.

```mermaid
flowchart TD
    subgraph ReadPath["A. Ordinary Read"]
        R1["Load 4 KiB Chunk"] --> R2{"crc_check_chance<br/>& non-mmap?"}
        R2 -->|Yes| R3{"CRC32 Matches?"}
        R2 -->|No| R4["Normal Structural Cell Checks"]
        R3 -->|Yes| R5["Set ChunkCache Verified Bit<br/>Skip Redundant Header Checks"]
        R3 -->|No| R6["Mark SSTable Suspect<br/>Throw CorruptSSTableException"]
    end

    subgraph ScrubPath["B. Operator Scrub (Manual)"]
        S1["Operator Runs nodetool scrub"] --> S2["TrieTableFrameScanner<br/>Find TRP Trailers Backward"]
        S2 --> S3["Validate Batches Forward<br/>Skip Variable-Length Frames Overlapping<br/>Damaged 4 KiB Chunks (Warn if CRC.db Missing)"]
        S3 --> S4["Rewrite Recoverable Partitions"]
    end

    subgraph StreamPath["C. Partial Subrange Streaming"]
        T1{"Compatible Non-Counter Peer?"} -->|No| T2["Legacy Big-Format Stream"]
        T1 -->|Yes| T3{"Usable CRC.db<br/>Checksums?"}
        T3 -->|Missing/Incomplete| T4["Warn & Serialize ROWS (2)<br/>(Damaged values may survive)"]
        T3 -->|CRC Mismatch| T5["Fail Damaged Stream"]
        T3 -->|Verified| T6{"Frame <= 4 MiB<br/>(excl. trailer)?"}
        T6 -->|Yes| T7["FRAME (1): Copy [frameStart, root)"]
        T6 -->|No| T8["ROWS (2): Serialize Partition"]
    end
```
- **Scrub, Verify & External Import (`TrieTableScrubber`, `TrieTableVerifier`, `TrieTableStructureVerifier`, `SSTableImporter`):**
  - `TrieTableScrubber` (`163fb2c84b4`, `a5ee1a51a73`) scans frames in linear time (`TrieTableFrameScanner`), skipping damaged/truncated 4 KiB blocks and out-of-order partitions under ordinary settings (counter/index tables use stricter failure handling; `TrieTableScrubber.java:129–138,183–234`). Offline scrub can recover without `Partitions.db`, though an unreadable footer makes column-ID recovery depend on the current schema (`TrieTableReaderLoadingBuilder.java:132–141,186–209`).
  - `nodetool verify -f` checks digest and other components; `-e` (or absent digest) adds index and data checksum checks; `-e -v` adds full structural and cell-content validation (`TrieTableVerifier.java:85–132`, `Verify.java:80–85`).
  - `nodetool import` flags (`--no-verify`, `--quick`, `-e`) control import checks (`Import.java:98–110`, `SSTableImporter.java:480–492`); `-Dcassandra.sstable.trie.verify_external_paths=false` applies separately to loader and receiving nodes for bulk loads (`import -e` overrides it when verification is enabled). Refused external bulk loads do not trigger `disk_failure_policy`.

### 3.4 End-to-End Trie Read Path, Digests & Two-Step Read Repair
Package: `org.apache.cassandra.service.reads.trie` + `org.apache.cassandra.net.Verb`

- **Internode Verbs (`MessagingService.VERSION_DS_23 <= v < VERSION_DS_30`):**
  - Relative custom verb IDs **`501`–`506`** (`Verb.java:249–254,567–569`; absolute serialized IDs `16383 - relativeId` = **`15882`–`15877`**, `Message.java:1008`):
    - `TRIE_READ_REQ` (`501` / `15882`) / `TRIE_READ_RSP` (`502` / `15881`)
    - `TRIE_RANGE_REQ` (`503` / `15880`) / `TRIE_RANGE_RSP` (`504` / `15879`)
    - `TRIE_DELETION_CHECK_REQ` (`505` / `15878`) / `TRIE_DELETION_CHECK_RSP` (`506` / `15877`)
- **Eligibility & `ResponseUse` (`TrieReadEligibility`, `TrieReadCommand`, `TrieReadPlan`):**
  - `TrieReadEligibility` (`TrieReadEligibility.java:79–120,148–219`) checks the **entire candidate set** (including potential speculative replicas). Transient replicas, repaired-data tracking, row caching (`3356d66eff1`), strict liveness, unsupported filters/limits, or tables lacking both a trie memtable and any live trie SSTable fall back to the legacy path.
  - `TrieReadCommand.ResponseUse` (`TrieReadCommand.java:28–48`, `d23c3a0139c`) tells replicas what the response will be used for (distinct from the `DIGEST` request flag and the `EXACT`/`SUMMARIZED` deletion-summary mode):

| Wire Ordinal | `ResponseUse` | Intended Use | Deletion Information |
|---:|---|---|---|
| `0` | `MERGED` | Full reconciliation (only mode supplying usable Step 2 view tokens) | Exact entries or summarized spans |
| `1` | `COMPARED` | Projected comparison (range comparisons use digest queries after first response) | Relevant deletion information |
| `2` | `SINGLE` | Single-replica read used directly | No deletion descriptions needed |
| `3` | `COUNT` | Eligible single-partition `SELECT count(*)` using one response (no index plan, paging state, query tracker, or explicit limits) | No row data needed |

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Replica A (v=blue @100)
    participant B as Replica B (DEL v @120, SUMMARIZED)

    Note over C,B: Round 1 — Projected Comparison (ResponseUse=COMPARED, queried col v only)
    C->>A: TRIE_READ_REQ (COMPARED, DATA)
    C->>B: TRIE_READ_REQ (COMPARED, DIGEST)
    A-->>C: Live v=blue @100 (EXACT)
    B-->>C: 19 B Digest (SUMMARIZED, digest differs)

    Note over C,B: Round 2 — Full Reconciliation (ResponseUse=MERGED, required before Step 2)
    C->>A: TRIE_READ_REQ (MERGED, full data)
    C->>B: TRIE_READ_REQ (MERGED, full data)
    A-->>C: Full live partition (v @100)
    B-->>C: SUMMARIZED span + view/schema/truncate tokens

    Note over C,B: Round 3 — Step 2 Deletion Check (Verb 505/506, candidate v >= @100)
    C->>B: TRIE_DELETION_CHECK_REQ (tokens + candidate v @100)
    Note right of B: Check schema/truncate -> capture view token<br/>Reconcile candidate -> apply covering DEL @120<br/>Recheck view token & schema/truncate
    B-->>C: OK (status=0): deletion @120 covers v @100

    Note over C,A: Read Repair (blocking)
    C->>A: TrieBlockingReadRepair (apply DEL v @120)
    A-->>C: Ack (suppress stale v=blue @100)
```
- **Replica Execution (`TrieLocalReadExecutor`, `TrieRowWalk`, `QueriedPaths`, `RequestedRows`):**
  - Walks on-disk trie SSTables and memtables in one pass (`00ed65d2c43`), seeks directly to requested rows (`33d4ae555a2`) and queried cells (`2121f0e6f08`), skips older SSTables when timestamps prove newer data shadows them (`63a217facc0`), and skips unqueried columns/elements (`d975cabd93a`). Uses `RefCountedTrieBuffer` off-heap pools (`1f0e6062872`) with active chunk retention and scan cache-bypass (`637fa2a2ae9`).
- **Logical Digests (`TrieReadResponse.java:248–259,313–320,945–949,1157–1194`):**
  - XXH3-128 logical digest over: schema version, summary mode, continuation flag, row count, canonical live entries, logical `EXACT` deletions (**deliberately omitting `localDeletionTime` from ordinary deletion markers**), and omitted entries — excluding `SUMMARIZED` spans. Legacy digests, repair Merkle trees, and SSTable checksums are untouched.
- **`EXACT` vs `SUMMARIZED` Deletion Summaries, Step 2 Deletion Check & Read Repair (`TrieDeletionSummaryBuilder`, `TrieCoordinatorExecutor`, `TrieDataResolver`, `TrieDeletionCheckExecutor`, `TrieBlockingReadRepair`):**
  - Replicas can switch from `EXACT` to `SUMMARIZED` based on estimated source marker counts before enumerating them, or when serialized deletions exceed `clamp(max_mutation_size / 64, 4 KiB, 256 KiB)` (`TrieDeletionSummaryBuilder.java:153–177,207–217,412–429`).
  - **Key `SUMMARIZED` semantics (`NEWS.txt:439–462`, `TrieReadRepairDiffBuilder.java:103–120,457–466`, `TrieReadLimitTracker.java:249–276`):**
    - Equal unprojected `SUMMARIZED` responses need no automatic Step 2.
    - When live candidates survive on one replica and are missing on a `SUMMARIZED` replica within its coverage and a potentially deleting span, Step 2 (`TRIE_DELETION_CHECK_REQ`, `505/506`) probes that replica (`TrieCoordinatorExecutor.java:477–511,577–593`, `TrieDataResolver.java:1008,1618–1687`).
    - `SUMMARIZED` **does not propagate dead-key-only tombstones** where no contacted replica holds live data (anti-entropy repair remains necessary). Skipped tombstones do not count toward `tombstone_warn_threshold`, `tombstone_failure_threshold`, or read tombstone metrics (visited tombstones warn at warn threshold and abort at failure threshold).
  - **Step 2 concurrency token (`TrieReadMergeResolver.java:366–395`, `TrieDeletionCheckExecutor.java:85–95,153–159,205–245`, `TrieCoordinatorExecutor.java:80–101`):** Combines `Tracker` view generation with per-partition write epochs (point reads), total shard epochs (ranges), or operation counts (other memtables), alongside independent `expectedSchemaVersion` and `expectedTruncateGeneration` checks and timestamp-bound pruning. On concurrent change, Step 2 retries once and then falls back or times out.
  - **Projected-column multi-replica reads (`d975cabd93a`):** Replicas first compare only queried columns plus row liveness, partition/range/row deletions, and (for rows without PK liveness) the first live cell. Any digest mismatch, schema disagreement, or projected `SUMMARIZED` summary forces full responses for merge and repair (subject to the table's `read_repair` strategy). Byte-limited paging and `read_thresholds_enabled` / local read size thresholds bypass column skipping.
- **SAI Integration (`TrieSaiReadExecutor`, `TrieSaiLocalReadExecutor`, `TrieTopKResolver`):**
  - Requires SAI version `ba`+; runs vector `ANN`, `BM25`, `ORDER BY col LIMIT K`, and single-replica SAI filtering queries on the trie read path, reusing inspected rows to read each matching row once (`40fe0e64cd5`, especially for filtered queries).
  - `TrieTopKResolver` (`TrieTopKResolver.java:104–129,215–239,332–371`) requires exact, complete responses and valid scores for multi-contributor top-K reduction, falls back when correctness cannot be established, and resolves via `resolveWithoutReadRepair`.

### 3.5 Native Protocol Extension (`TRIE_FORMAT=1` / `ResultMessage.TrieRows`)
Package: `org.apache.cassandra.transport.messages`

- Negotiated in `STARTUP` (`TRIE_FORMAT=1`) on V5+ when `trie_native_protocol_enabled: true`; unsupported `TRIE_FORMAT` versions are rejected with `ProtocolException` (`StartupMessage.java:59–63,161–171`; earlier `TRIE_FORMAT=2` from historical commit `3cf3117ddd6` was superseded by `26658fc5a66`).
- Eligible `SELECT` responses return `ResultMessage.Kind.TRIE_ROWS` (`0x40`, `ResultMessage.java:72,430–439`) when the trie read path is active, the projection uses eligible plain columns, and key/path types support exact OSS50 decoding (byte-limited paging and several query shapes bypass `TRIE_ROWS`; `TrieProjection.java:65–85`, `TrieReadPlan.java:382–401,414–456`).
- `TrieLayoutDescriptor` describes partitioner, PK/CK schema (including reversal bits), and projection slots invariant across `ALTER TABLE` on unprojected columns. With `SKIP_METADATA` matching layout-inclusive `result_metadata_id`, the protocol metadata envelope (flags + column count) is retained while column specifications and `TrieLayoutDescriptor` are omitted (`ExecuteMessage.java:243–261`, `ResultMessage.java:642–645`, `ResultSet.java:470–482`).
- Segment flags (`KNOWN_SEGMENT_FLAGS = 0x1F`): `SINGLE_PARTITION` (`0x01`), `REVERSED` (`0x02`), `HAS_STATIC_ROW` (`0x04`), `HAS_ROW_ORDER` (`0x08` — unpaged single segment with trailing unsigned vint permutation for SAI `ORDER BY`), `HAS_COLUMN_REMAP` (`0x10` — explicit `trieColId -> resultSlot` pairs).
- Standard clients encode directly from trie responses to `ROWS` frames via `TrieRowsEncoder` (`dec9ee251c5`) in one walk (`750f600c18c`).

---

## 4. Reported Performance & CI Snapshot

> [!NOTE]
> The benchmark figures and CI totals below are **reported measurements from prior validation runs** (not re-verified from git source alone). All multi-GB x86 numbers were measured on JDK 21 (XFS on NVMe) **before the Dec 26–27 15-commit cleanup (`803b9cb9d02..cfd3c8ba59f`)**; full-query x86 benchmarks on `e9928a42bfd` have not yet been re-run.

- **Compaction & Disk (`Data.db`, x86 JDK 21, pre-cleanup):**
  - `profiles` small collections (32 GB, 67.9M partitions): **`0.86x` CPU**, **`0.82x` wall time**, `1.025x` disk (effective content identical to BTI).
  - Large collections (1,000–10,000 elements, 10 GB), often overwritten: **`0.39x` CPU**, **`0.48x` wall time**, **`0.91x` disk** (with `81d702d19c0`).
  - Large collections (1,000–10,000 elements, 10 GB), mostly live: **`1.13x` CPU** (down from `1.46x`), **`1.06x` wall time**, `0.97x` disk.
  - Cohere Wikipedia 1024D + text (47 GB with indexes, pre-new-collection format): **`0.95x` time**, `0.98x` CPU, `1.01x` disk.
- **Reads (x86 JDK 21, chunk cache on, pre-cleanup):**
  - `profiles` small collections: `1.04x–1.05x` BTI (`4.04` vs `3.88 µs` full row; `4.23` vs `4.03 µs` one element).
  - Medium collections (30–900 elements): **`0.89x` full row** (`27.7` vs `31.3 µs`), **`0.76x` one element** (`25.9` vs `34.1 µs`), higher p99 (`118` vs `77 µs`).
  - **Known remaining gap:** Large collections (1,000–10,000 elements) on ordinary single-node reads remain **`1.42x–1.73x` BTI CPU** (a read-side prototype was dropped after regressing 30–900 elements by 4%). Multi-replica single-element projected trie reads dropped from `3,155 µs -> 8.8 µs` in arm64 in-process testing.
- **Adaptive Chunk Length & 4 KiB Uncompressed Checksums:**
  - Adaptive chunk length (`4 KiB` / uncompressed): **`-35%` to `-52%` uncached read CPU** on vectors, `kv`, and barely compressible text; **`-29%` to `-51%` vector compaction CPU** (`+9%` to `+13%` disk for 4 KiB `kv`/passages).
  - 4 KiB uncompressed checksum check (`crc_check_chance = 1.0`): zero overhead when chunk-cached; `~0.1–0.6 µs` on x86 vector reads from SSD/page cache.
- **Memtable Write-Epoch Skip (`e9928a42bfd`, arm64 JDK 21 memtable microbench):** `+38.5%` median (`0.81M -> 1.13M writes/s`) under concurrent read epoch checks; x86 full-request impact not yet measured.
- **Reported CI on `e9928a42bfd`:** `smoke-5.0` 210/210 green (`26,628` passed, `159` skipped, `0` failed), `700` targeted tests + lint green; a wider `37,668`-test run passed at `5ad442bb0be` (5 commits behind `e9928a42bfd`).
- **Known Open Test Issue:** `TrieSaiReadTest.java:209–222` (`testVectorTopKOmitsUnprojectedVectorOnTrieTable`) asserts global networking buffer-pool usage before/after a query, which is vulnerable to concurrent pool activity (reported as an intermittent 1-in-8 flake before cleanup).

---

## 5. Structured Review Guide for the Trie Team (8 Waves)

Review the **final tree at `e9928a42bfd`** subsystem by subsystem across these 8 waves (later cleanup commits refactored earlier ones, so chronological commit-by-commit review wastes effort).

### Wave 1 — Foundation, Compatibility, Default-Path Changes & `VERSION_DS_23` Gate
- **Key files:** `MessagingService.java:294–306,435–455`, `StorageCompatibilityMode.java:167–215`, `Config.java`, `DatabaseDescriptor.java`, `Verb.java:249–254,567–569`, `DataComponent.java:43–47,105–110`, `CassandraMetricsRegistry.java:54`, `DataStax40TrieTableUpgradeTest.java:64–100`, `NEWS.txt:404–411,498–510`.
- **Review questions:**
  - Can every supported upgrade and rollback path preserve commit logs, hints, batchlog, and Paxos state? DS 23 serializes stored updates as DS 21 — rewriting `trie` SSTables alone does not establish rollback compatibility.
  - Do the default-active changes (4 KiB uncompressed `CRC.db`, mutation framing, approximate-clock meters `2d6e62f4096`, batchlog hash sharding `c915a041b0d`, original SSTable start preservation `35dcbd9618a`) introduce any regression with all opt-in flags off?
  - Are DS 30 / 6.0 peers cleanly excluded from `VERSION_DS_23 <= v < VERSION_DS_30` trie read routing?

### Wave 2 — On-Disk Deletion-Aware Trie & `TrieTableFormat` (`aa`, Footer v4)
- **Key files:** `OnDiskDeletionAwareTrie.java`, `OnDiskDeletionAwareCursor.java:45–53,86–92`, `OnDiskCursor.java:764–770`, `TrieTableFormat.java`, `TrieTablePartitionWriter.java:58–68,353–398`, `TrieTableWriter.java:1120–1135,1637–1661,1745–1761,1885–1938`, `TrieTablePartitionFrame.java`, `TrieTablePartitionIndex.java`, `FrameTrailer.java:32–77`, `TrieTableFooter.java:59–62,190–259`, `TrieTableSerDe.java`, `TrieCellCodec.java`, `PackedCells.java`, `AdaptiveChunkLength.java`, `FileHandle.java:598–665`.
- **Review questions:**
  - **Early-open safety:** Can an early-open reader ever see rewritten or truncated cached bytes? Check partial compressed chunks, partition-index tails, cache invalidation, pending early opens, and synchronized reset of data + partition-index writers (`TrieTableWriter.java:1120–1135,1637–1661,1745–1761,1885–1938`).
  - Does `ContentStyle.ALTERNATE_BRANCH` / `OnDiskCursor.alternateBranch()` preserve relative backward pointers under raw subtrie copy, and do `TYPE_LIVE_PARTITION`, `TYPE_PARTITION`, `TrieCellCodec`, and `PackedCells` handle `EMPTY`, `null`, TTLs, `Long.MIN_VALUE` timestamps, and dropped/re-added/renumbered columns (`a52c37cfa1d`)?
  - Does `Partitions.db` `PageLayout` arithmetic under encryption match `BtiFormat`, and does `conf/cassandra.yaml:733–736` need updating for the new uncompressed checksum semantics?

### Wave 3 — Write Path, In-Memory Trie Storage, `TrieMemtable` Write-Epoch Skip & One-Pass Flush
- **Key files:** `InMemoryBaseTrie.java:113–125,703–718,792–798`, `Mutation.java:654–737`, `CommitLog.java:523–547`, `TrieWriteEncoder.java`, `TrieMemtable.java:576–602,1149–1220`, `TriePartitionUpdateSerializer.java:303–309,384–403`, `TrieTableWriter.java:335–447`.
- **Review questions:**
  - **Shared leaf/chain storage (`41c4a5af2c8`):** Does a leaf sharing its cell with a chain survive conversion to sparse/prefix nodes, recycling, and concurrent readers, with external values released exactly once (`InMemoryBaseTrie.java:113–125,703–718,792–798`)?
  - **Cached mutation ownership:** Are cached serialized mutation bytes strictly immutable across forwarding, commit-log writing, and replay (`Mutation.java:688–737`, `CommitLog.java:523–547`)?
  - **Write-epoch skip (`e9928a42bfd`):** Can any `PartitionUpdate` containing any deletion or expiring cell/liveness ever arrive with `mayHaveDeletionOrExpiring == false`? Do tracked writes' store-store fence + closing release store pair cleanly with `TrieLocalReadExecutor` / `TrieDeletionCheckExecutor`?

### Wave 4 — Trie-Native Compaction & Streaming
- **Key files:** `CompactionTask.java:326–344`, `TrieCompactionMerger.java:273–359,854–865,1035–1051,1614–1616`, `PackedCellsMerge.java`, `TrieTablePartitionFrame.java:57–74`, `TrieTableWriter.java:1223–1252,1481–1573`, `TrieTableStreamWriter.java:44–135`, `TrieTableStreamReader.java:63–115`.
- **Review questions:**
  - Can mixed packed/unpacked collection elements, hidden deletions, and TTLs share branches safely during compaction (`TrieCompactionMerger.java:1035–1051`)? Can dropped-column-only partitions produce empty SSTable outputs?
  - **Stream receiver buffer ownership:** Verify `TrieTableStreamReader` never retains a view into its reused frame buffer after `appendFrame` (`TrieTableStreamReader.java:94–109`, `TrieTablePartitionFrame.java:57–74`, `TrieTableWriter.java:1223–1237`).
  - Confirm raw-copy eligibility disables whenever `gcBefore`, `only_purge_repaired_tombstones`, column remapping, or overlapping sources require merging, and that missing `CRC.db` triggers the row-streaming fallback warning.

### Wave 5 — Scrub, Verify & Recovery
- **Key files:** `ChunkChecksums.java:84–99`, `TrieTableScrubber.java:129–234`, `TrieTableFrameScanner.java`, `TrieTableVerifier.java:85–132`, `TrieTableStructureVerifier.java:102–139`, `TrieTableReaderLoadingBuilder.java:132–209`, `SSTableImporter.java:480–492`.
- **Review questions:**
  - Distinguish missing, short, stale-long, and corrupt `CRC.db` files (`ChunkChecksums.java:84–99`).
  - Does structural validation cover every frame and partition-index entry (`TrieTableStructureVerifier.java:102–139`)?
  - Under offline recovery after schema changes (missing/unreadable footer), can `TrieTableReaderLoadingBuilder.java:186–209` silently reinterpret column IDs against the current schema?

### Wave 6 — End-to-End Trie Read Path, Digests & Two-Step Read Repair (Highest Risk)
- **Key files:** `TrieReadEligibility.java`, `TrieReadPlan.java`, `TrieReadCommand.java`, `TrieReadRequest.java:246–258,581–611`, `TrieReadResponse.java`, `TrieCoordinatorExecutor.java`, `TrieLocalReadExecutor.java`, `TrieDataResolver.java`, `TrieReadMergeResolver.java`, `TrieDeletionCheckExecutor.java`, `TrieBlockingReadRepair.java`, `TrieReadRepairDiffBuilder.java`, `TrieReadVerbHandlers.java:163–191`, `Tracker.java:194–211,684–688`, `RefCountedTrieBuffer.java`.
- **Review questions:**
  - **Concurrency & Step 2 races:** Check `Tracker` view publication vs generation increments (`Tracker.java:194–211,684–688`), partitions absent at Step 1, equal-timestamp live/dead reconciliation, short-read coverage, deferred `IN` repairs, and late speculative callbacks (`TrieReadRequest.java:246–258,581–611`, `TrieLocalReadExecutorTest.java:3074,3229`).
  - **Buffer & chunk retention:** Verify `RefCountedTrieBuffer` retention across async reply serialization (`TrieReadVerbHandlers.java:163–191`) and `OnDiskCursor` chunk retention on timeouts, cancellations, and exceptions.
  - **Digest & projected-column soundness:** Confirm logical digest omission of `localDeletionTime` cannot hide actionable divergence, and that projected-column mismatch / `SUMMARIZED` full re-read preserves liveness for `UPDATE`-only rows without PK liveness.

### Wave 7 — SAI Integration on Trie SSTables & Trie Read Path
- **Key files:** `TrieSaiReadExecutor.java`, `TrieSaiLocalReadExecutor.java`, `TrieTopKResolver.java:104–129,215–239,332–371`, `TrieReadEligibility.java`.
- **Review questions:**
  - Verify score provenance when different replicas return the same key, equal timestamps with different scores, stale index candidates, and fallback when `SUMMARIZED` summaries or continuations prevent exact resolution (`TrieTopKResolver.java:215–239,337–371`).
  - Confirm `resolveWithoutReadRepair` behavior and single-read row reuse (`40fe0e64cd5`) cannot drop post-filtering or static-only rejection (`2b82b3aa6f7`).

### Wave 8 — Native Protocol (`TRIE_FORMAT=1` / `TRIE_ROWS`)
- **Key files:** `StartupMessage.java:59–63,161–171`, `ExecuteMessage.java:243–261`, `ResultMessage.java:72,430–645,762–771`, `TrieLayoutDescriptor.java`, `TrieRowsEncoder.java`, `ResultSet.java:422–433,470–482`.
- **Review questions:**
  - **Known bug in `e9928a42bfd` (fix already exists on async branch):** In `e9928a42bfd`, `ResultSet.java:422–433` decodes the metadata ID *before* the paging state when both `HAS_MORE_PAGES` and `METADATA_CHANGED` are set, whereas `ResultSet.java:470–480` encodes paging state first. **Commit `aa6519c9d8d` on `053d8d9a1f5` fixes this** and should be cherry-picked into `datastax/cep57-next-5.0stack`.
  - **Column-remap validation:** `ResultMessage.java:552–568` validates `rowOrder` as a permutation, while `ResultMessage.java:602–623` only checks truncation on column-remap pairs without the same semantic validation of projection slots — verify whether stricter slot validation is needed.
  - Test mapped keyspaces, duplicate projections, and dropped/re-added columns under `SKIP_METADATA`.

---

## 6. Before Freezing `trie` Format `aa` / GA Checklist
1. **Cherry-pick `aa6519c9d8d`** (paging state before metadata ID in `ResultSet` decoder) from `053d8d9a1f5` onto `datastax/cep57-next-5.0stack` (`e9928a42bfd`), and update stale `conf/cassandra.yaml:733–736` and `OnDiskDeletionAwareTrie.java:34` Javadoc comments.
2. **Re-run full-query x86 benchmarks on `e9928a42bfd`** (measuring the post-cleanup code + `e9928a42bfd` write-epoch skip across single-node and multi-node workloads, and evaluating the remaining `1.42x–1.73x` large-collection single-node read gap).
3. **Re-run the full pre-freeze upgrade and mixed-version test matrix** on footer version `4` (`e9928a42bfd`).
4. **Stabilize `TrieSaiReadTest#testVectorTopKOmitsUnprojectedVectorOnTrieTable`** (`TrieSaiReadTest.java:209–222`) so it does not assert against a shared global buffer pool.
5. **Decide whether to merge the remaining 6 async-series commits** (`053d8d9a1f5`, rebased onto `e9928a42bfd`) together or as a follow-up PR.
