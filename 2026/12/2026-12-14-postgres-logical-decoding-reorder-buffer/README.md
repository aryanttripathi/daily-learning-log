<!--
entry-meta
date: 2026-12-14
type: lesson
track: PostgreSQL
lesson: 27
category: Database Internals
title: Logical decoding: the reorder buffer and the output plugin callbacks
slug: postgres-logical-decoding-reorder-buffer
-->

# Logical decoding: the reorder buffer and the output plugin callbacks

**2026-12-14 · PostgreSQL Track · Lesson 27 of 35**

## Where This Fits

- **Lesson 26** mapped the *physical* sender: `WalSndLoop`'s cycle, `XLogSendPhysical`'s three ceilings, `MAX_SEND_SIZE` = 131,072, the four LSNs, `PhysicalConfirmReceivedLocation`, and `WaitForWALToBecomeAvailable`. Physical replication ships **bytes of WAL**; the standby is a byte-identical copy and the sender never looks inside a record. See [lesson 26](../2026-12-13-postgres-streaming-replication-walsender-walreceiver-slots/README.md).
- **This lesson** replaces the shipping with *interpretation*. The same WAL is parsed record by record, the records belonging to one transaction are gathered until its commit record arrives, and only then are they handed — in commit order, in LSN order within the transaction — to a loadable plugin that decides what the wire bytes look like. Three mechanisms carry it: `decode.c`'s rmgr dispatch, `reorderbuffer.c`'s per-transaction accumulator with its spill-to-disk eviction, and the 22-entry `OutputPluginCallbacks` table.
- **It sets up** lesson 28 (nbtree) by the sharpest possible contrast: logical decoding throws away *every index record in the stream*. Measured below at **65.5% of the WAL bytes** in one ordinary transaction. Whatever nbtree writes, the logical reader never reads.
- **Not re-taught, by design:** `WalSndLoop`, `WalSndWait`, slot creation/acquire/release, `ReplicationSlotReserveWal`'s physical branch, `KeepLogSeg`, `GetWALAvailability`. Lesson 26 owns all of them. Where this lesson touches the walsender it touches only `XLogSendLogical` (walsender.c L3134), `WalSndWaitForWal` (L1586) and `logical_read_xlog_page` (L925).

### Provenance

The running cluster is **PostgreSQL 16.15** (`16.15-0ubuntu0.24.04.1`); the only source package the archive now offers is **16.16-0ubuntu0.24.04.1** (`apt-get update` first, per the run playbook). Every local file cited below hashed **byte-equal to upstream `REL_16_16`**, so the local tree *is* upstream 16.16 — and six of the nine differ from `REL_16_15`, which is the binary being measured. Line numbers in this entry are **16.16** line numbers (they match the permalinks in Sources); the offset column maps them to the running binary.

| File | 16.16 blob | 16.15 blob | Lines 16.16 → 16.15 | How the map was built |
|---|---|---|---|---|
| `logical/reorderbuffer.c` | `0ea60493` | `11a131ea` | 5572 → 5456 | 2 commits, band table below |
| `logical/decode.c` | `f41d54ab` | `a591bf08` | 1304 → 1297 | 1 commit, 2 hunks |
| `logical/logical.c` | `0767999e` | `ce7f7143` | 2083 → 2057 | 1 commit, 3 hunks |
| `logical/snapbuild.c` | `b7502b74` | `6c49dda7` | 2228 → 2228 | 1 line-count-preserving hunk; **line numbers identical** |
| `include/replication/reorderbuffer.h` | `02dfbd21` | `1606e0ea` | 783 → 773 | 1 commit, 4 hunks |
| `pgoutput/pgoutput.c` | `ad13f58e` | `210d49a2` | 2436 → 2433 | 2 commits, 5 hunks |
| `logical/logicalfuncs.c` | `55a24c02` | `55a24c02` | **equal at both tags** | directory listing |
| `include/replication/output_plugin.h` | `3ac67293` | `3ac67293` | **equal at both tags** | directory listing |
| `include/replication/logical.h` | `61471fce` | `61471fce` | **equal at both tags** | directory listing |

**Band tables** (subtract the offset from a 16.16 line to get the 16.15 line; a line *inside* a changed hunk has no mapping):

- `reorderbuffer.c`: **0** below L236 · **2** over L244–2377 · **5** over L2388–3078 · **109** over L3189–3394 · **115** over L3416–3420 · **116** from L3428
- `decode.c`: **0** below L830 · **−1** over L837–860 (16.15 has one line *more*) · **7** from L877
- `logical.c`: **0** below L42 · **1** from L49 · **34** from L145 · **26** from L244
- `reorderbuffer.h`: **0** below L149 · **4** over L161–162 · **5** over L170–731 · **9** over L742–744 · **10** from L752
- `pgoutput.c`: **0** below L310 · **1** over L317–334 · **0** over L335–1912 · **3** from L1913
- `walsender.c` (`37b45d8d` / `fcf22b7c`): lesson 26's six-band table, unchanged. The four entry points above map to 16.15 **L919 / L1578 / L3124 / L1080**.

Each band table was derived from the exact `@@` headers of the commits that separate the tags, using the **assignment** formula `(o+ol)−(n+nl)` (playbook trap 37), and each one's total was checked against the two files' line counts — all six agree. **No independent spot check against a recovered 16.15 file was run this time**; the net-total check is the only verification, which is weaker than lesson 26's nineteen spot checks and is stated here rather than glossed. No Debian patch touches any file in `replication/logical/` or `replication/pgoutput/` (`grep '^+++ ' debian/patches/*.patch`, 14 patches, 23 files).

---

## 1. From a WAL record to a queued change

### 1.1 Two drivers, one pipeline

Logical decoding has two front ends and they share everything behind them:

| | Walsender (streaming) | SQL function |
|---|---|---|
| Entry point | `XLogSendLogical` — walsender.c L3134 | `pg_logical_slot_get_changes` → logicalfuncs.c |
| Wait for WAL | `WalSndWaitForWal` — L1586, **not** `WalSndWait` | returns at the current flush LSN |
| Page reader | `logical_read_xlog_page` — L925 | `read_local_xlog_page` |
| Ends at | never (keeps streaming) | `ctx->reader`'s end, or `upto_lsn`/`upto_nchanges` |
| Advances the slot | on the standby's reply | `get_changes` yes, `peek_changes` **no** |

Both call `LogicalDecodingProcessRecord` (decode.c L91) once per record. That function is 35 lines and does exactly three things:

```c
txid = XLogRecGetTopXid(record);
if (TransactionIdIsValid(txid))
    ReorderBufferAssignChild(ctx->reorder, txid, XLogRecGetXid(record), buf.origptr);

rmgr = GetRmgr(XLogRecGetRmid(record));
if (rmgr.rm_decode != NULL)
    rmgr.rm_decode(ctx, &buf);
else
    ReorderBufferProcessXid(ctx->reorder, XLogRecGetXid(record), buf.origptr);
```

Three consequences worth holding on to:

- **Subtransaction parentage is resolved before the switch, for every record.** The `top_xid` field that `XLogRecGetTopXid` reads is only populated when `wal_level = logical`; it is what lets the decoder attach a subxact to its parent *before* the commit record arrives.
- **The rmgr table is the filter.** Lesson 21 taught `RmgrData`; here the only field that matters is `rm_decode`. Six resource managers define it — `XLOG`, `Transaction`, `Storage`, `Heap`, `Heap2`, `Standby`, `LogicalMessage`. **Btree, Gin, Gist, SPGist, BRIN, Hash and SeqAm define `rm_decode = NULL`**, so their records fall into the `else` branch, which does nothing but note that the xid exists.
- **An unknown record is not an error.** The `else` branch is reached constantly and silently.

### 1.2 The snapbuild gate

`heap_decode` (decode.c L470) opens with a gate that every change must pass:

```c
if (SnapBuildCurrentState(builder) < SNAPBUILD_FULL_SNAPSHOT)
    return;
...
case XLOG_HEAP_INSERT:
    if (SnapBuildProcessChange(builder, xid, buf->origptr) && !ctx->fast_forward)
        DecodeInsert(ctx, buf);
```

`SnapBuildFindSnapshot` (snapbuild.c L1402) walks a slot from `SNAPBUILD_START` through `BUILDING_SNAPSHOT` and `FULL_SNAPSHOT` to `CONSISTENT`, and **each transition needs one `XLOG_RUNNING_XACTS` record whose running set has drained**. That is not a formality:

**E6 — one open writer stalls slot creation for its whole lifetime.** A session opened a transaction, wrote a row, and slept 6 s. One second in, a second session called `pg_create_logical_replication_slot`:

| | Elapsed | Server log |
|---|---|---|
| With one open write transaction | **5.045 s** | `found initial starting point at 0/FA94DE0` (03:48:25.050) → `found consistent point at 0/FA95090` (03:48:30.053) |
| Quiet cluster, same call | **0.050 s** | `found consistent point at 0/FA95AD0` only |

The two log timestamps are **5.003 s** apart — the slot waited out the holder exactly, to the millisecond, and only then declared the snapshot consistent. On the quiet cluster there is no "initial starting point" line at all, because the first `RUNNING_XACTS` record had an empty xip array and the builder went straight to `CONSISTENT`. **Creating a logical slot on a busy primary is not a fast operation and never was**; the cost is not the slot, it is waiting for a transaction-free instant.

### 1.3 What the decoder actually eats

**E1 — one ordinary transaction, measured both as WAL and as decoder output.** A table was created, then one transaction inserted 100 rows, updated 10, deleted 5, ran `ALTER TABLE ... ADD COLUMN`, and inserted one more row. `pg_walinspect` over the range against `test_decoding` over the same range:

| Resource manager / type | Records | Record bytes | Decoded? |
|---|---|---|---|
| `Btree / INSERT_LEAF` | 188 | 99,066 | **no** (`rm_decode == NULL`) |
| `Heap / INSERT` (+`INSERT+INIT`) | 111 | 26,223 | yes |
| `Heap2 / NEW_CID` | 42 | 2,520 | consumed by snapbuild, never emitted |
| `Heap2 / MULTI_INSERT` | 15 | 16,887 | yes |
| `Heap / HOT_UPDATE` + `UPDATE` + `UPDATE+INIT` | 12 | 1,293 | yes |
| `Transaction / INVALIDATION` | 8 | 1,606 | consumed, never emitted |
| `Heap / DELETE` | 5 | 320 | yes |
| `Heap / INPLACE` | 4 | 752 | catalog only, sets the catalog-changes flag |
| `Standby / LOCK` | 4 | 168 | consumed |
| `Storage / CREATE` | 4 | 168 | consumed |
| everything else (prune, locks, FPI, checkpoint, running_xacts, newroot) | 13 | 2,320 | mostly not |
| **total** | **406** | **151,323** | |

- **65.5% of the record bytes are btree**, and logical decoding discards all of them. On top of that the range carried **115,528 bytes of full-page images**, also irrelevant. A logical reader of this transaction needs 117 changes out of 406 records.
- Decoder output: **123 rows** = 102 INSERT + 10 UPDATE + 5 DELETE + 3 BEGIN + 3 COMMIT. With `skip-empty-xacts` it is **121** — the two missing rows are a `BEGIN`/`COMMIT` pair for a transaction that committed after the measured range with nothing decodable in it. **`test_decoding` emits a transaction envelope for every replayed transaction, changes or not**, unless you ask it not to.
- **All 42 `NEW_CID` records belong to the one transaction that ran DDL**, at exactly 60 bytes each. They exist only because `wal_level = logical`; together with the invalidations and the running-xacts record they are **4,176 bytes over 51 records** of pure logical-decoding overhead in this transaction, written whether or not a slot exists.

```mermaid
flowchart TB
    subgraph SRC["WAL source"]
        W[("pg_wal segments")]
        RD["logical_read_xlog_page (walsender L925)<br/>or read_local_xlog_page (SQL)"]
    end
    subgraph DISP["decode.c dispatch, once per record"]
        LDP["LogicalDecodingProcessRecord L91"]
        AC["ReorderBufferAssignChild<br/>(top_xid valid &rarr; attach subxact)"]
        RM{"GetRmgr(rmid)<br/>rm_decode set?"}
        NOP["ReorderBufferProcessXid<br/>note the xid, drop the record"]
    end
    subgraph DEC["the seven decoders"]
        XL["xlog_decode L132"]
        XA["xact_decode L203<br/>COMMIT / ABORT / PREPARE"]
        H1["heap_decode L470<br/>INSERT / UPDATE / DELETE / TRUNCATE"]
        H2["heap2_decode L406<br/>MULTI_INSERT / NEW_CID"]
        SB["standby_decode L360<br/>RUNNING_XACTS"]
        MG["logicalmsg_decode L593"]
    end
    subgraph SNAP["snapbuild state machine"]
        S1(["START"])
        S2(["BUILDING_SNAPSHOT"])
        S3(["FULL_SNAPSHOT"])
        S4(["CONSISTENT"])
        GATE{"state &ge; FULL_SNAPSHOT<br/>and SnapBuildProcessChange?"}
    end
    RB["ReorderBufferQueueChange<br/>reorderbuffer.c L802"]
    DROP["discarded"]
    W --> RD --> LDP --> AC --> RM
    RM -- "no: Btree, Gin, Gist, BRIN, Hash, SPGist" --> NOP
    RM -- yes --> XL
    RM -- yes --> XA
    RM -- yes --> H1
    RM -- yes --> H2
    RM -- yes --> SB
    RM -- yes --> MG
    SB -- "one drained RUNNING_XACTS per step" --> S1
    S1 --> S2 --> S3 --> S4
    H1 --> GATE
    H2 --> GATE
    GATE -- yes --> RB
    GATE -- no --> DROP
    H2 -- "NEW_CID &rarr; SnapBuildProcessNewCid L854" --> S3
```

---

## 2. The reorder buffer: accounting, eviction, spill

### 2.1 One struct, twelve meanings

`ReorderBufferChange` (reorderbuffer.h L89–L178) is a tagged union over twelve `ReorderBufferChangeType` values, of which only **five** ever reach a plugin — `INSERT`, `UPDATE`, `DELETE`, `MESSAGE`, `TRUNCATE`. The other seven are internal: `INVALIDATION`, `INTERNAL_SNAPSHOT`, `INTERNAL_COMMAND_ID`, `INTERNAL_TUPLECID`, and the three `SPEC_*` variants that `INSERT ... ON CONFLICT` needs.

The header is fixed: `lsn`, `action`, a back-pointer to the owning `ReorderBufferTXN`, `origin_id`, the union, and a `dlist_node`. Changes are not malloc'd one at a time: `ReorderBufferAllocate` (L317) builds **two slab contexts and a generation context** —

```c
buffer->change_context = SlabContextCreate(new_ctx, "Change", ...);
buffer->txn_context    = SlabContextCreate(new_ctx, "TXN", ...);
buffer->tup_context    = GenerationContextCreate(new_ctx, "Tuples", ...);
```

— a slab for the fixed-size change and txn records, a generation context for the variable-length tuple bodies, because tuple lifetimes inside a transaction are strictly FIFO.

### 2.2 The accounting is one line, and it is exact

`ReorderBufferChangeMemoryUpdate` (L3349) does the whole job in two statements:

```c
txn->size += sz;
rb->size  += sz;
```

where `sz` comes from `ReorderBufferChangeSize` (L4378), which for a row change is

```
sizeof(ReorderBufferChange) + [oldtuple: sizeof(HeapTupleData) + t_len] + [newtuple: same]
```

**E2a — the per-change constant, measured twice, to the byte.** Two 20,000-row single-statement transactions, identical except for payload width, decoded with `logical_decoding_work_mem = 64kB`:

| Payload | Heap `lp_len` | Changes | `spill_bytes` | Bytes per change |
|---|---|---|---|---|
| `repeat('z',40)` | 69 | 20,000 | 3,460,000 | **173.00** |
| `repeat('z',440)` | 472 | 20,000 | 11,520,000 | **576.00** |

Slope `(576−173)/(472−69)` = **1.000** exactly — one accounted byte per tuple byte, no rounding, no MAXALIGN. Intercept **104.00 bytes**, which by the formula above is `sizeof(ReorderBufferChange) + sizeof(HeapTupleData)`. With `HeapTupleData` at 24 bytes on LP64, that pins **`sizeof(ReorderBufferChange) = 80 bytes`** — derived, not compiled; see §4 of *Where This Breaks Down*.

**E2b — the eviction threshold is the accounted total, and the comparison is `>=`.** `ReorderBufferCheckMemoryLimit` (L3847) loops `while (rb->size >= logical_decoding_work_mem * 1024L)`. A bisection on the 11.52 MB transaction, with `pg_stat_replication_slots` read after each run:

| `logical_decoding_work_mem` | bytes | spill events |
|---|---|---|
| 11249 kB | 11,518,976 | 2 |
| **11250 kB** | **11,520,000** | **1** |
| 11251 kB | 11,521,024 | **0** |

The cliff sits at **exactly 11,520,000 = 20,000 × 576**, and at the exact-equality point the buffer **still spills once** — `>=`, not `>`. Two independent measurements of the same constant now agree: the 576 from the slope/intercept fit and the 576 from the threshold bisection.

**E2c — `spill_count` is `ceil(total / work_mem)`, in all four arms.** Same transaction, `peek_changes` (which does not advance the slot) swept across work_mem:

| work_mem | spill_txns | spill_count | spill_bytes | predicted `ceil(11.52MB / work_mem)` | elapsed |
|---|---|---|---|---|---|
| 64 kB | 1 | **176** | 11,520,000 | 175.8 → 176 | 0.151 s |
| 256 kB | 1 | **44** | 11,520,000 | 43.9 → 44 | 0.180 s |
| 1 MB | 1 | **11** | 11,520,000 | 10.99 → 11 | 0.137 s |
| 4 MB | 1 | **3** | 11,520,000 | 2.75 → 3 | 0.132 s |
| 11 MB | 0 | 0 | 0 | — | 0.104 s |
| 16 MB / 64 MB | 0 | 0 | 0 | — | 0.142 / 0.112 s |

Two things fall out. **`spill_bytes` does not depend on work_mem at all** — once a transaction spills, the whole of it is written; work_mem only decides how many write events that takes. And **spilling 11.52 MB in 176 separate events cost 47 ms more than not spilling at all** (0.151 vs 0.104), which is a page-cache number on a 2 vCPU / 8 GB host and should be read as "the spill is nearly free here", not as "the spill is nearly free".

### 2.3 `spill_bytes` is not the bytes spilled

`ReorderBufferSerializeTXN` (L3919) captures `Size size = txn->size;` **before writing anything**, and at the end does

```c
rb->spillCount += 1;
rb->spillBytes += size;
```

So the counter reports the *accounted* size. The serializer writes `sizeof(ReorderBufferDiskChange)` per change, and `ReorderBufferDiskChange` is `{ Size size; ReorderBufferChange change; }` — eight bytes more than the accounting counts.

**E2d — the gap, caught on disk.** 400,000 rows of 472-byte tuples in one transaction, decoded at `work_mem = 64kB` in the background while a 0.1 s sampler took `du -sb` of `pg_replslot/pg27_big/`:

| | Bytes |
|---|---|
| `spill_bytes` from `pg_stat_replication_slots` | 230,400,000 = 400,000 × **576** |
| Peak bytes actually on disk, minus the 200-byte `state` file | 233,600,000 = 400,000 × **584** |
| Difference | **3,200,000 = 400,000 × 8, exactly** |

**`spill_bytes` under-reports the real write by exactly 8 bytes per change — 1.39% on this transaction** — and the error is proportional to the change *count*, so it is worst precisely where it matters, on a transaction of many small rows. At 40-byte payloads the real figure would be 181/173 = **4.6% low**. This is **missing counter #19**: there is no counter anywhere that reports bytes written to the spill files, and the one that looks like it is measuring something else.

The sampler also caught **13 spill files at the peak**. `ReorderBufferSerializedPath` names them `pg_replslot/<slot>/xid-%u-lsn-%X-%X.spill` with the segment number of the change's LSN, so the count is one file per WAL segment the transaction's changes span, not one file per spill event. 3,509 spill events wrote into 13 files; the mean bytes per event was **65,667 against the 65,536 limit**, a 131-byte mean overshoot, which is the change that tipped the loop over.

```mermaid
flowchart TB
    Q["ReorderBufferQueueChange L802"]
    MU["ReorderBufferChangeMemoryUpdate L3349<br/>txn-&gt;size += sz; rb-&gt;size += sz"]
    SZ["ReorderBufferChangeSize L4378<br/>80 + 24 + t_len  (measured: 104 + t_len)"]
    CK{"rb-&gt;size &ge; logical_decoding_work_mem * 1024<br/>(measured cliff: 11,520,000 for 20k x 576)"}
    subgraph EV["ReorderBufferCheckMemoryLimit L3847"]
        CAN{"ReorderBufferCanStartStreaming<br/>and a streamable toptxn exists?"}
        LST["ReorderBufferLargestStreamableTopTXN L3803<br/>walks txns_by_base_snapshot_lsn, picks max total_size"]
        LT["ReorderBufferLargestTXN L3755<br/>hash_seq over by_txn, picks max size<br/>(may be a SUBTRANSACTION)"]
        STR["ReorderBufferStreamTXN L4261<br/>stream_* callbacks fire NOW, pre-commit"]
        SER["ReorderBufferSerializeTXN L3919<br/>spillBytes += txn-&gt;size (BEFORE writing)"]
    end
    subgraph DK["on disk"]
        F[("pg_replslot/&lt;slot&gt;/xid-N-lsn-X-X.spill<br/>one file per WAL segment spanned")]
        W["ReorderBufferSerializeChange L4011<br/>writes sizeof(ReorderBufferDiskChange) = 88<br/>&rArr; 8 bytes MORE per change than counted"]
    end
    Q --> MU --> SZ --> CK
    CK -- "no" --> KEEP["stays in the slab and generation contexts"]
    CK -- "yes" --> CAN
    CAN -- yes --> LST --> STR
    CAN -- no --> LT --> SER --> W --> F
    STR -. "loop until rb-&gt;size &lt; limit" .-> CK
    SER -. "loop until rb-&gt;size &lt; limit" .-> CK
```

### 2.4 Eviction picks a subtransaction if a subtransaction is largest

The two selectors differ in a way that is easy to miss. `ReorderBufferLargestTXN` runs `hash_seq_search` over `rb->by_txn`, which contains **every** transaction including subxacts, and returns the largest by `txn->size`. `ReorderBufferLargestStreamableTopTXN` iterates `rb->txns_by_base_snapshot_lsn`, asserts `!rbtxn_is_known_subxact(txn)`, and compares `txn->total_size` — the top-level rollup. So **the spill path can evict a single subtransaction while leaving its parent in memory; the streaming path never can.** The code comment is explicit that the two "should give us the same transaction" only because subtransaction memory is not accounted separately under streaming.

---

## 3. Replay: commit order outside, LSN order inside, historic catalog throughout

### 3.1 Nothing is emitted until the commit record

`DecodeCommit` (decode.c L658) is where a transaction becomes output. Until then every change sits in the buffer, tagged with its own subxact's xid, interleaved on disk with every other concurrent writer's.

**E3a — write order and output order are different orders.** Two sessions on an absolute timeline (playbook trap 1c), each inserting twice, arranged so that the session which writes *first* commits *last*:

Write order on disk, from `pg_walinspect`:

| LSN | xid | row |
|---|---|---|
| `0/F81CAF0` | 765 | `A1-first-write` |
| `0/F81CB70` | 766 | `B1-second-write` |
| `0/F81CBB8` | 765 | `A2-third-write` |
| `0/F81CC00` | 766 | `B2-fourth-write` |
| `0/F81CC78` | 766 | **COMMIT 766** |
| `0/F81CCA8` | 765 | **COMMIT 765** |

Decoder output, in order: `BEGIN 766`, `B1`, `B2`, `COMMIT 766`, `BEGIN 765`, `A1`, `A2`, `COMMIT 765`. The strictly interleaved physical stream came out as two contiguous blocks, ordered by **commit LSN**, not by xid and not by first write. xid 766 is the higher xid and it goes first.

### 3.2 The iterator is a binary heap over (toplevel + every subxact) × (memory + disk)

`ReorderBufferIterTXNInit` (L1276) builds a `binaryheap` with one entry for the top-level transaction and one per subtransaction that has changes. Each entry holds that transaction's next change; `ReorderBufferIterTXNNext` (L1404) pops the lowest LSN and refills from the same source, pulling the next batch off disk with `ReorderBufferRestoreChanges` (L4463) when the source is serialized — `max_changes_in_memory = 4096` at a time, and the header comment says plainly that the constant is now "**for restore only**".

**E3b — five xids merged into one stream, one of them dropped.** A single transaction with three savepoints, one of them rolled back:

```
xid 769 (top) ──INSERT 0/F995550  "top-1"
xid 770 (sub) ──INSERT 0/F995590  "sub1-2"
xid 769 (top) ──INSERT 0/F9955D8  "top-3"
xid 771 (sub) ──INSERT 0/F995618  "sub2-4-DOOMED"   74 bytes
xid 771       ──ABORT  0/F995668                     34 bytes
xid 772 (sub) ──INSERT 0/F995690  "top-5"
xid 773 (sub) ──INSERT 0/F9956D8  "sub3-6"
xid 769       ──COMMIT 0/F995720   "subxacts: 770 772 773"
```

The decoder emitted exactly five changes, all under `BEGIN 769`/`COMMIT 769`, at LSNs `550, 590, 5D8, 690, 6D8` — **the full set minus `0/F995618`**. Three observations:

- **Changes from four distinct xids were merged into one LSN-ordered stream.** The subxact identity does not survive into the output at all.
- **The missing LSN is the proof the change was decoded and then discarded.** `DecodeAbort` for 771 ran `ReorderBufferAbort`, which freed its queued change. Nothing in the output marks the gap.
- The commit record's subxact list is `770 772 773` — **the aborted 771 is absent**, and `top-5` is xid **772**, not 769: `ROLLBACK TO SAVEPOINT` re-establishes the savepoint, so the next statement gets a fresh subxact.

### 3.3 The historic snapshot, and what it is actually for

`ReorderBufferProcessTXN` (L2088) opens a real transaction (`BeginInternalSubTransaction` if one is already running, else `StartTransactionCommand`), calls `ReorderBufferBuildTupleCidHash` (L1750), and installs a historic snapshot. The hash is keyed on `(RelFileLocator, ItemPointerData)` and valued with `(cmin, cmax, combocid)` — it is the only way to answer "was this catalog tuple visible to command *k* of the transaction I am replaying", because the live catalog has since moved on.

**E4a — three rows, one transaction, three different column sets.** One transaction did `INSERT` → `ADD COLUMN b` → `INSERT` → `DROP COLUMN a` → `INSERT`:

```
BEGIN 775
table public.pg27_hs: INSERT: id[integer]:1 a[text]:'before-add'
table public.pg27_hs: INSERT: id[integer]:2 a[text]:'after-add' b[text]:'bee'
table public.pg27_hs: INSERT: id[integer]:3 b[text]:'after-drop'
COMMIT 775
```

Each row was resolved against the catalog **as of its own command id**. Eleven `NEW_CID` records were written for xid 775; they are what made that possible.

**E4b — the stronger case: a column the live catalog no longer has.** Four statements ran *after* that transaction committed and *before* decoding: insert, `ADD COLUMN c`, insert with `c = 55`, `DROP COLUMN c`. Decoding then produced

```
table public.pg27_hs: INSERT: id[integer]:5 b[text]:'row-five' c[integer]:55
```

while the live catalog reads `id:integer, ........pg.dropped.2........, b:text, ........pg.dropped.4........`. **The decoder reconstructed a tuple descriptor that the current catalog cannot produce.** That is the whole point of a historic snapshot, and it is why `catalog_xmin` on a logical slot is not negotiable: drop the slot's catalog horizon and this row becomes undecodable bytes.

The two `ALTER` statements also show up as `BEGIN`/`COMMIT` pairs with no changes and with 3 and 2 `NEW_CID` records respectively — catalog-only transactions are decoded, replayed, and emit nothing.

```mermaid
flowchart TB
    DC["DecodeCommit L658<br/>the commit record arrives"]
    RC["ReorderBufferCommit L2747 &rarr; ReorderBufferProcessTXN L2088"]
    subgraph PREP["before the first callback"]
        TX["BeginInternalSubTransaction / StartTransactionCommand"]
        TCH["ReorderBufferBuildTupleCidHash L1750<br/>key (RelFileLocator, ItemPointer) &rarr; (cmin, cmax, combocid)"]
        HS["SetupHistoricSnapshot<br/>catalog reads answer as of command k"]
    end
    subgraph ITER["ReorderBufferIterTXNInit L1276"]
        E0["entry: toplevel txn"]
        E1["entry: subxact 1"]
        E2["entry: subxact n"]
        BH{{"binaryheap, ordered by change-&gt;lsn"}}
        RS["ReorderBufferRestoreChanges L4463<br/>refills 4096 changes at a time from .spill"]
    end
    subgraph OUT["per change"]
        REL["RelationIdGetRelation + RelationIsLogicallyLogged"]
        CB["rb-&gt;apply_change &rarr; change_cb"]
        PW["OutputPluginPrepareWrite L790"]
        WR["OutputPluginWrite L803 &rarr; ctx-&gt;out &rarr; walsender buffer / SRF tuplestore"]
    end
    DC --> RC --> TX --> TCH --> HS --> E0
    E0 --> BH
    E1 --> BH
    E2 --> BH
    RS -. "when the source is serialized" .-> BH
    BH -- "pop lowest LSN" --> REL --> CB --> PW --> WR
    WR -. "next change" .-> BH
    BH -- "exhausted" --> FIN["commit_cb, then TeardownHistoricSnapshot"]
```

---

## 4. The output plugin: 22 callbacks and one gate

### 4.1 The table

`OutputPluginCallbacks` (output_plugin.h, **equal at both tags**) holds **22 function pointers** in three groups: eight for the original non-streaming path (`startup`, `begin`, `change`, `truncate`, `commit`, `message`, `filter_by_origin`, `shutdown`), five for two-phase commit (`filter_prepare`, `begin_prepare`, `prepare`, `commit_prepared`, `rollback_prepared`), and nine for in-progress streaming (`stream_start`, `stream_stop`, `stream_abort`, `stream_prepare`, `stream_commit`, `stream_change`, `stream_message`, `stream_truncate`). Only `startup_cb`, `begin_cb`, `change_cb`, `commit_cb` and `shutdown_cb` are mandatory; the rest are optional and the reorder buffer checks for NULL.

`_PG_output_plugin_init` is the sole required symbol. `pgoutput` fills all 22 (pgoutput.c L257); `test_decoding` fills them too, which is why it is the reference implementation worth reading.

Writing is a two-call protocol, `logical.c` L790 and L803:

```c
OutputPluginPrepareWrite(ctx, last_write);   /* resets ctx->out, writes the frame header */
/* ... plugin appends to ctx->out ... */
OutputPluginWrite(ctx, last_write);          /* hands the buffer to ctx->write */
```

`ctx->write` is `WalSndWriteData` for a walsender and `LogicalOutputWrite` for the SQL functions. The plugin does not know which, and that is the whole abstraction.

### 4.2 The plugin is now a security boundary

`StartupDecodingContext` (logical.c L188) consults the **`output_plugin_libraries`** GUC before `LoadOutputPlugin` (L833) runs. That GUC arrived in `4e1252ee` (2026-08-10, **CVE-2026-6471**) because REPLICATION users could previously bypass the `$libdir/plugins` restriction that `LOAD` enforces.

**E5a — the gate, on the running binary.** Default is `pgoutput, test_decoding`:

| `output_plugin_libraries` | `pg_create_logical_replication_slot(..., 'test_decoding')` |
|---|---|
| `pgoutput, test_decoding` (default) | succeeds |
| `''` | `ERROR: library "test_decoding" may not be used as an output plugin` + a HINT naming the GUC |
| `'pgoutput'` | same ERROR for `test_decoding`; `'pgoutput'` slot succeeds |

The error is raised at **slot creation**, not at first decode, because `CreateInitDecodingContext` runs `StartupDecodingContext` immediately.

**E5b — the one place 16.15 and 16.16 behave differently, and it is observable.** `07963803` (2026-11-06) added a `check_hook` to that GUC. It is **not** in 16.15. So on the running binary:

```
postgres=# set output_plugin_libraries='"unclosed';
SET
postgres=# show output_plugin_libraries;
 """unclosed"
postgres=# select set_config('output_plugin_libraries','"unclosed',false);
 "unclosed
```

Both `SET` and `set_config()` **accept a syntactically invalid list**, and 16.16 would reject both at assignment time. What happens next is the interesting part: with that value in place, slot creation fails with the *generic* `may not be used as an output plugin`, not a syntax error, because 16.15's `StartupDecodingContext` handles a `SplitGUCList` failure by logging at `LOG` and setting `elemlist = NIL` — **an unparseable list silently becomes an empty one, so every plugin is rejected**. 16.16 replaces that block with `elog(ERROR, "internal error: invalid output_plugin_libraries syntax after check_hook")`, which can only be reached if the hook is missing. The commit message names exactly this hole: "a DBA could still accidentally put a bad value into postgresql.conf, and a superuser could do the same with connection options or set_config()". The failure mode on 16.15 is a server that refuses all logical replication and tells you the wrong reason.

### 4.3 What the two plugins put on the wire

**E5c — every byte of a `pgoutput` stream, accounted.** The same workload (1,000 inserts of a 40-char payload, 100 updates, 10 deletes, 1 flush insert = 1,111 changes in 4 transactions) was decoded twice: once through `pg_recvlogical -P pgoutput -o proto_version=4`, once through `test_decoding`. The binary stream was parsed message by message:

| Message | n | Payload bytes | Mean | First |
|---|---|---|---|---|
| `B` Begin | 4 | 84 | 21.0 | 21 |
| `R` Relation | **1** | 51 | 51.0 | 51 |
| `I` Insert | 1,001 | 60,920 | 60.9 | 59 |
| `U` Update | 100 | 5,992 | 59.9 | 59 |
| `D` Delete | 10 | 171 | 17.1 | 17 |
| `C` Commit | 4 | 104 | 26.0 | 26 |
| **total** | **1,120** | **67,322** | | |

67,322 payload bytes + **1,120 newline terminators** (one per message, added by `pg_recvlogical`, not by the protocol) = **68,442 bytes**, which is the file size exactly. The structure checks out field by field:

- **Begin = 21** = tag + `final_lsn`(8) + `commit_ts`(8) + `xid`(4).
- **Commit = 26** = tag + flags(1) + `commit_lsn`(8) + `end_lsn`(8) + `commit_ts`(8).
- **Insert = 59** for a 1-digit id = tag + relid(4) + `'N'` + ncols(2) + `('t',len4,"1")` + `('t',len4,40 bytes)`. The mean of 60.9 is the id growing to four digits.
- **Delete = 17**, because `REPLICA IDENTITY` is `default`: only the key column goes on the wire (`'K'` + id) and `payload` is a single unchanged-marker byte. A delete costs **3.5× less than an insert** here.
- **Relation = 51 bytes, sent once for 1,111 changes** — `maybe_send_schema` (pgoutput.c L717) keeps a `RelationSyncEntry.schema_sent` flag in `RelationSyncCache`, so the column names and type OIDs are transmitted exactly once per relation per connection.

Against that, `test_decoding` produced **111,469 bytes of text** for the same stream. pgoutput is **60.4% of the size** — 60.2 bytes per change against 100.3 — and essentially all of the difference is that `test_decoding` reprints `table public.pg27_w: INSERT: id[integer]:... payload[text]:...` on every single row where pgoutput sent it once.

---

## Hands-On

Everything below runs against a stock Debian/Ubuntu `postgresql-16` cluster. `wal_level` must be `logical`, which needs a restart:

```bash
pg_ctlcluster 16 main start
su postgres -c "psql -c \"alter system set wal_level='logical'\""
pg_ctlcluster 16 main restart
su postgres -c "psql -Atc 'show wal_level'"      # must print: logical
```

**1 — See the decoder's filter.** Create a slot, run a mixed transaction, and compare WAL to output.

```sql
create extension if not exists pg_walinspect;
select pg_create_logical_replication_slot('h1','test_decoding');
select pg_current_wal_insert_lsn() \gset start_
create table h(id int primary key, p text);
begin;
  insert into h select g, repeat('x',40) from generate_series(1,100) g;
  alter table h add column note text;
  insert into h values (1001,'after-ddl','n');
commit;
insert into h values (2001,'flush','f'); checkpoint;
select resource_manager, record_type, count(*), sum(record_length)
  from pg_get_wal_records_info(:'start_pg_current_wal_insert_lsn', pg_current_wal_insert_lsn())
 group by 1,2 order by 4 desc;
select data from pg_logical_slot_peek_changes('h1',NULL,NULL);
```

**What to look for:** the `Btree / INSERT_LEAF` row near the top of the WAL table and *nothing* corresponding to it in the decoder output; `Heap2 / NEW_CID` at exactly 60 bytes each, all attributed to the DDL transaction; and — the point of the exercise — the row with id 1001 carrying a third column that rows 1–100 do not have, **inside the same transaction**.

**2 — Find your own spill constant.** `peek_changes` does not advance the slot, so you can re-decode the same transaction as often as you like.

```sql
create table big(id int, p text);
select pg_create_logical_replication_slot('h2','test_decoding');
insert into big select g, repeat('z',440) from generate_series(1,20000) g;
-- SET and the call must share one statement string (playbook trap 32)
set logical_decoding_work_mem='64kB'; select count(*) from pg_logical_slot_peek_changes('h2',NULL,NULL);
-- wait ~2s for PGSTAT_MIN_INTERVAL (trap 3), then:
select spill_txns, spill_count, spill_bytes from pg_stat_replication_slots where slot_name='h2';
```

**What to look for:** `spill_bytes / 20000` should be `104 + lp_len`, where `lp_len` comes from `select avg(lp_len) from heap_page_items(get_raw_page('big',0)) where lp_len>0`. Then bisect `logical_decoding_work_mem` in 1 kB steps around `spill_bytes/1024` and find the exact value at which `spill_count` goes to zero — the kB just *above* `spill_bytes` is the first that does not spill, because the test is `>=`. Reset the slot stats between runs with `pg_stat_reset_replication_slot('h2')`.

**3 — Catch the spill files, and catch the counter lying.** You need a transaction big enough that decoding takes seconds.

```bash
su postgres -c "psql -Atc \"insert into big select g, repeat('z',440) from generate_series(1,400000) g\""
su postgres -c "psql -Atc \"set logical_decoding_work_mem='64kB'; select count(*) from pg_logical_slot_peek_changes('h2',NULL,NULL)\"" &
for i in $(seq 1 120); do du -sb /var/lib/postgresql/16/main/pg_replslot/h2/; sleep 0.1; done | sort -n | tail -1
wait
```

**What to look for:** the peak `du` figure, minus the 200-byte `state` file, is `400000 × (112 + lp_len)` — eight bytes per change more than `spill_bytes` reports. Also `ls` the directory mid-flight: the files are named `xid-<N>-lsn-<X>-<X>.spill`, one per WAL segment the transaction spans, *not* one per spill event.

**4 — Make the historic snapshot do something the live catalog cannot.**

```sql
select pg_create_logical_replication_slot('h3','test_decoding');
create table hs(id int, a text);
insert into hs values (1,'one');
alter table hs add column c int;
insert into hs(id,a,c) values (2,'two',55);
alter table hs drop column c;          -- the column is gone BEFORE we decode
select data from pg_logical_slot_get_changes('h3',NULL,NULL);
```

**What to look for:** row 2 decodes as `c[integer]:55` while `select attname from pg_attribute where attrelid='hs'::regclass` shows only `........pg.dropped.N........`. Then drop the slot and re-run the same sequence without one: nothing holds `catalog_xmin` back, and after a `VACUUM` of the catalog the information needed to decode that row is gone for good.

**5 — Read the wire.** With a publication in place:

```bash
su postgres -c "psql -Atc \"create publication p for table h\""
su postgres -c "psql -Atc \"select pg_create_logical_replication_slot('h4','pgoutput')\""
su postgres -c "psql -Atc \"insert into h values (3001,'wire','w')\""
rm -f /tmp/pgo.bin   # pg_recvlogical APPENDS; a stale file doubles your byte count
su postgres -c "pg_recvlogical -d postgres -S h4 --start -o proto_version=4 \
   -o publication_names=p --endpos=\$(psql -Atc 'select pg_current_wal_flush_lsn()') \
   --no-loop -f /tmp/pgo.bin"
xxd /tmp/pgo.bin | head -20
```

**What to look for:** the first byte of each message is its tag — `B`, `R`, `I`, `U`, `D`, `C` — and each message is followed by `0x0a`. Count the `R` messages: there should be exactly one no matter how many rows you insert. The appended newline is `pg_recvlogical`'s, not the protocol's; forgetting that, and forgetting the append-mode `-f`, are the two ways to get a byte count that is wrong by a clean factor.

**6 — Watch slot creation wait.**

```bash
( su postgres -c "psql -Atc 'begin; create table hold(x int); insert into hold values (1); select pg_sleep(6); commit;'" ) &
sleep 1
time su postgres -c "psql -Atc \"select pg_create_logical_replication_slot('h5','test_decoding')\""
grep -E 'initial starting point|consistent point' /var/log/postgresql/postgresql-16-main.log | tail -2
```

**What to look for:** the call blocks for the holder's remaining lifetime, and the two log lines are that many seconds apart. Repeat on a quiet cluster and the `initial starting point` line does not appear at all.

---

## Where This Breaks Down

**1. The 8-byte accounting error is structural, not a rounding artifact.** `spill_bytes` is the only published number for spill volume, and it is the pre-write `txn->size`. Every monitoring dashboard that alerts on `spill_bytes` is under-counting disk writes by `8 × nchanges` — 1.39% on 472-byte rows, 4.6% on 69-byte rows, and unboundedly worse as rows get narrower. There is no counter for the real figure; `du` on `pg_replslot/` during decoding is the only instrument, and it only works while the files exist.

**2. Streaming is all-or-nothing per transaction, and a partial change blocks it.** `ReorderBufferLargestStreamableTopTXN` skips any transaction with `rbtxn_has_partial_change`, so a transaction caught mid-TOAST or mid-speculative-insert cannot be streamed and falls through to the spill path however large it is. The header comment concedes the point and says a partial-stream design "will make the code and design quite complex".

**3. The historic snapshot costs a catalog horizon that nothing else can release.** A logical slot's `catalog_xmin` holds back vacuum of *every* catalog, cluster-wide, for as long as the slot's `confirmed_flush_lsn` lags. Lesson 26 measured the physical analogue of this (`hot_standby_feedback` at 20,000 removed / 4,082 pages versus 0 / 0 / 0); the logical version is worse because an abandoned logical slot bloats `pg_attribute` and `pg_class` rather than a user table, and the bloat is invisible in the table-level statistics people watch.

**4. `sizeof(ReorderBufferChange) = 80` is derived, not compiled.** The measurement pins `sizeof(ReorderBufferChange) + sizeof(HeapTupleData)` at exactly 104 bytes, twice. The split into 80 + 24 assumes `HeapTupleData` is 24 bytes on LP64, which follows from its five fields and standard alignment but was not verified against a compiler in this container — `pg_config.h` does not exist in an unconfigured source tree and no PostgreSQL headers are installed. The sum is measured; the split is arithmetic.

**5. The aborted-subxact tuplecid bug is in this binary, and its preconditions are reproducible, but the failure is not reachable from SQL.** `ff5ba5f1` (2026-10-14, Bug #19555, backpatched to 14) is in 16.16 and **not** in 16.15. It adds `ReorderBufferCleanupAbortedTupleCids`, called from `DecodeAbort`, because TUPLECID changes are queued on the *top-level* transaction and a subxact abort never removed them. Two independent traces on the running binary produced exactly the duplicate key the fix is about:

| Trace | Aborted subxact's entry | Surviving subxact's entry |
|---|---|---|
| E7a | `pg_attribute`, tid **1/13**, cmin `Invalid`, cmax **1** | `pg_attribute`, tid **1/13**, cmin `Invalid`, cmax **3** |
| E7b | `pg_attribute`, tid **6/10**, cmin `Invalid`, cmax **1** | `pg_attribute`, tid **6/10**, cmin `Invalid`, cmax **7** |

Both entries land in one `tuplecid_hash` under one key. `ReorderBufferBuildTupleCidHash` then takes the `found == true` branch and checks `Assert(ent->cmin == change->data.tuplecid.cmin)` and `Assert(ent->cmax == InvalidCommandId || new_cmax > ent->cmax)`. **Both hold in both traces**, because command ids grow monotonically inside a transaction and the aborted subxact always ran earlier, so its cmax is always the smaller one. The decoded output was correct in both cases, which is consistent with the commit message's "no known reports of anything actually breaking except assertion failures".

Tripping it needs the dead catalog TID to be *re-inserted* with a fresh cmin, which needs the aborted subxact's dead pg_attribute tuple pruned before the second DDL. An attempt with `VACUUM (FREEZE) pg_attribute` from a second session, timed into the gap, **did not reclaim the TID** — and the reason is lesson 14's: the top-level transaction is still open, so it pins the vacuum horizon against its own aborted subxact's debris. By the time it commits, the hash has already been built. The remaining path is a GDB breakpoint or an assert-enabled build, which is where `ff5ba5f1`'s own isolation specs live; they "pass in non-assert builds without the fix" for precisely this reason. **This is the one claim in this entry that is open: the precondition is measured, the consequence is not.**

**6. `max_changes_in_memory = 4096` governs only restore, and nothing else is tunable.** The constant that reads spilled changes back is `static const Size`, not a GUC. A transaction of 400,000 changes is restored in 98 batches of 4,096 and there is no way to ask for larger ones.

---

## Further Study

- The in-tree design document for this subsystem, read at the pinned commit: [`src/backend/replication/logical/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/logical/README) — it is short and it explains the snapbuild state machine better than the code does.
- [Logical Decoding Output Plugins](https://www.postgresql.org/docs/16/logicaldecoding-output-plugin.html) in the official documentation — the authoritative list of which callbacks are required.
- [`contrib/test_decoding`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/contrib/test_decoding/test_decoding.c) at the same commit, which is the reference implementation of all 22 callbacks in one readable file.
- [Bug #19555's commit](https://github.com/postgres/postgres/commit/ff5ba5f198a7efa362059458e2169f83bb2b7d75) and its two new isolation specs, for the assert-enabled version of §5 above.

## Next Steps

1. **Reach the tuplecid assert.** Build with `--enable-cassert` or attach GDB to the decoding backend and break on `ReorderBufferBuildTupleCidHash`; run `ff5ba5f1`'s `tuplecid_nested` spec against 16.15. This is the only way to close §5.
2. **Measure the streaming callbacks.** `debug_logical_replication_streaming = immediate` forces `ReorderBufferStreamTXN` on every change; the nine `stream_*` callbacks and the `stream_abort` path have not been exercised at all here.
3. **Price the `catalog_xmin` horizon.** Abandon a logical slot, run a DDL-heavy workload, and measure `pg_attribute`/`pg_class` bloat against the same workload with no slot — the logical counterpart to lesson 26's `hot_standby_feedback` arm.
4. **Decode from a standby.** PostgreSQL 16 added logical decoding on standbys; `xlog_decode`'s `XLOG_PARAMETER_CHANGE` branch (decode.c L152) exists specifically to invalidate slots when the primary's `wal_level` drops, and none of that was touched.
5. **TOAST reassembly.** `ReorderBufferToastReplace` (L4997) and the `tup_context` generation allocator were named here and not read; a transaction with wide out-of-line values is a different memory-accounting problem from the one measured in §2.

## Sources

Local tree is `postgresql-16-16.16` from `apt-get source`, hashed byte-equal to the permalinks below at `c0534eb02de050ac1035ad7b3ad7c3f02980f153` (`REL_16_16`). Line numbers in the body are bare; the permalinks are here, one per file.

- [`src/backend/replication/logical/reorderbuffer.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/logical/reorderbuffer.c) — the change union's lifecycle, memory accounting, eviction, spill, the iterator heap, the tuplecid hash.
- [`src/backend/replication/logical/decode.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/logical/decode.c) — the rmgr dispatch and the seven per-rmgr decoders.
- [`src/backend/replication/logical/logical.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/logical/logical.c) — decoding contexts, `LoadOutputPlugin`, the `output_plugin_libraries` gate, the write protocol.
- [`src/backend/replication/logical/snapbuild.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/logical/snapbuild.c) — the four-state snapshot builder and `SnapBuildProcessNewCid`.
- [`src/backend/replication/logical/logicalfuncs.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/logical/logicalfuncs.c) — the SQL front end, equal at both tags.
- [`src/backend/replication/pgoutput/pgoutput.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/pgoutput/pgoutput.c) — `_PG_output_plugin_init`, `maybe_send_schema`, the relation sync cache.
- [`src/backend/replication/walsender.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/walsender.c) — `XLogSendLogical`, `WalSndWaitForWal`, `logical_read_xlog_page`, `CreateReplicationSlot`.
- [`src/include/replication/reorderbuffer.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/replication/reorderbuffer.h) — `ReorderBufferChange`, the twelve change types, the `RBTXN_*` flags.
- [`src/include/replication/output_plugin.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/replication/output_plugin.h) — the 22-entry callback table, equal at both tags.
- [`src/backend/replication/logical/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/logical/README) — the subsystem's own design document.
- [commit `ff5ba5f1`](https://github.com/postgres/postgres/commit/ff5ba5f198a7efa362059458e2169f83bb2b7d75) — "Reorderbuffer: handle catalog-change-bearing aborted subxacts better", Bug #19555; the band table for `reorderbuffer.c`, `decode.c`, `snapbuild.c` and `reorderbuffer.h`.
- [commit `e8d07931`](https://github.com/postgres/postgres/commit/e8d079313a0b5f45e2e382ca77572fc780cad0ba) — "Fix relcache reference leak when decoding TRUNCATE"; the second `reorderbuffer.c` hunk.
- [commit `4e1252ee`](https://github.com/postgres/postgres/commit/4e1252ee56c33b8a1144b25b5803f47276662519) — "Add an output_plugin_libraries GUC to bless trusted output plugins", CVE-2026-6471; in 16.15.
- [commit `07963803`](https://github.com/postgres/postgres/commit/079638030a82300fb5d872897d00b522066008a1) — "Add a check_hook for output_plugin_libraries"; in 16.16 only, and the difference E5b measures.
- [commit `e8191e13`](https://github.com/postgres/postgres/commit/e8191e13f64b7f9ca4c92f21da5509d40782d30a) and [commit `feb97591`](https://github.com/postgres/postgres/commit/feb975917c6f7b6875ba7a186a80ebfe58c29c45) — the two `pgoutput.c` commits between the tags; its band table.
- [Logical Decoding Output Plugins](https://www.postgresql.org/docs/16/logicaldecoding-output-plugin.html) — the documented callback contract.

## Takeaways

- **Logical decoding is a filter before it is anything else.** Six resource managers define `rm_decode`; the index AMs do not, and in one ordinary transaction that meant discarding 65.5% of the WAL bytes and all 115 kB of full-page images. The expensive half of the write path is invisible to the logical reader.
- **The reorder buffer's memory accounting is exact and the threshold is `>=`.** `104 + t_len` bytes per row change, confirmed by a slope of 1.000 across two payload widths and independently by a 1 kB bisection that found the cliff at exactly 11,520,000 bytes. `spill_count` is `ceil(total / work_mem)` in every arm tested.
- **`spill_bytes` measures the wrong thing, by exactly 8 bytes per change.** 230,400,000 reported against 233,600,000 actually written. The counter is captured before the write and omits `ReorderBufferDiskChange`'s length prefix; the error scales with change count, so narrow rows are hurt most.
- **Output order is commit order; order within a transaction is LSN order across all its subxacts.** A strictly interleaved two-writer stream came out as two contiguous blocks ordered by commit LSN, and a five-xid transaction came out as one LSN-ordered sequence with the aborted subxact's change silently missing from the middle.
- **The historic snapshot is the feature, and `catalog_xmin` is its price.** A row decoded with an `integer` column that the live catalog records only as `........pg.dropped.4........`. Nothing else in PostgreSQL can reconstruct a tuple descriptor the catalog has thrown away.
- **The plugin boundary became a security boundary in 16.15, and 16.16 closed the last hole in it.** `output_plugin_libraries` rejects an unblessed plugin at slot creation; on 16.15 an unparseable value for that GUC is accepted by both `SET` and `set_config()` and then silently read as the empty list, so every plugin is refused and the error names the plugin rather than the typo.
- **`pgoutput` is 60% of `test_decoding`'s bytes, and the reason is one message.** The `R` Relation message went out once for 1,111 changes; 67,322 payload bytes plus 1,120 `pg_recvlogical` newlines accounted for the file exactly, field by field.
