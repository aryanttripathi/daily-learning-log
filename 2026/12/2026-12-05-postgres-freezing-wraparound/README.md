<!--
entry-meta
date: 2026-12-05
type: lesson
track: PostgreSQL
lesson: 18
category: Database Internals
title: Freezing and wraparound: relfrozenxid, datfrozenxid, and the anti-wraparound VACUUM
slug: postgres-freezing-wraparound
-->

# Freezing and wraparound: `relfrozenxid`, `datfrozenxid`, and the anti-wraparound VACUUM

**2026-12-05 · PostgreSQL Track · Lesson 18 of 35**

## Where This Fits

- **Lesson 17** took `pg_multixact` apart and finished with `FreezeMultiXactId`'s five `FRM_*` verdicts, proving that `cutoffs->OldestMxact` and not `MultiXactCutoff` decides the common case, and that one live shared locker pins `relminmxid` for the whole table. That is the *multixact* half of freezing. ([lesson 17](../2026-12-04-postgres-multixacts-members-freezing/README.md))
- **This lesson** builds the *xid* half beside it: what the frozen state physically is, the two cutoffs and the two candidate trackers that decide whether a page is frozen and what `relfrozenxid` becomes, the exact bytes of `XLOG_HEAP2_FREEZE_PAGE`, and the four-rung ladder from one table's `relfrozenxid` up to the cluster refusing to assign xids. It also discharges the three debts lesson 15 left: the frozen-tuple exception to `buffer/README` rule 4, what `FREEZE_PAGE`'s 227 bytes contain, and why lesson 15's `fpi_size` was 0.
- **It sets up lesson 19 (VACUUM)**, which owns the two heap passes, the dead-TID store and index bulk deletion — all of which the failsafe measured here switches *off*. Lesson 19 inherits the 5,000 dead item identifiers §4 leaves stranded on disk.

Everything in lesson 17 is assumed. The `FRM_*` ladder is not re-derived; where the multixact side matters it is pointed at.

---

## 1. What "frozen" is: two bits, and the number line they rescue

A `TransactionId` is a `uint32` (`transam.h` L31-L35). Four values are reserved:

| Value | Name | Meaning |
|---|---|---|
| 0 | `InvalidTransactionId` | no xid |
| 1 | `BootstrapTransactionId` | written by `initdb` bootstrap |
| 2 | `FrozenTransactionId` | "older than every snapshot" |
| ≥ 3 | `FirstNormalTransactionId` … | real transactions |

Comparison between two *normal* xids is modulo-2³², done by subtracting into a signed 32-bit integer (`transam.c`, `TransactionIdPrecedes`):

```c
if (!TransactionIdIsNormal(id1) || !TransactionIdIsNormal(id2))
    return (id1 < id2);
diff = (int32) (id1 - id2);
return (diff < 0);
```

So "older" is only meaningful inside a window of 2³¹ xids. Any tuple whose `xmin` falls more than 2³¹ behind the current counter flips from *ancient and visible* to *in the future and invisible*. That is the whole problem. The cure is to take such tuples off the number line entirely — which is what freezing means.

**Freezing does not rewrite `t_xmin`.** Since 9.4 it sets two bits in `t_infomask` (`htup_details.h` L204-L206):

```c
#define HEAP_XMIN_COMMITTED   0x0100   /* t_xmin committed */
#define HEAP_XMIN_INVALID     0x0200   /* t_xmin invalid/aborted */
#define HEAP_XMIN_FROZEN      (HEAP_XMIN_COMMITTED|HEAP_XMIN_INVALID)
```

Both bits together is a state that can never arise from honest hint-bit setting, so the pair is read as a sentinel: `HeapTupleHeaderGetXmin` returns `FrozenTransactionId` when it sees `0x0300`, while `HeapTupleHeaderGetRawXmin` still returns the original inserter's xid (`htup_details.h` L300-L317, L336-L356). The comment there is explicit that pre-9.4 PostgreSQL *did* overwrite `t_xmin` with 2 and that such tuples may still exist on disk.

### Measured: 200 rows, three states of one page

Fresh cluster, `nextXID` 730, `postgres` database, table with `autovacuum_enabled=off`. `t_infomask` read with `pageinspect`:

| | `t_xmin` | `t_infomask` | `(infomask & 0x300) == 0x300` | VM `all_visible` / `all_frozen` | `pg_class.relfrozenxid` |
|---|---|---|---|---|---|
| after `INSERT` | 743 | `0x0802` | false | f / f | 742 |
| after plain `VACUUM` | **743** | `0x0902` | false | **t** / f | 743 |
| after `VACUUM (FREEZE)` | **743** | `0x0B02` | **true** | t / **t** | 744 |

`0x0802` is `HEAP_XMAX_INVALID | HEAP_HASVARWIDTH`. Plain `VACUUM` added `0x0100` — the ordinary `HEAP_XMIN_COMMITTED` hint bit from lesson 15, nothing more. `VACUUM (FREEZE)` added `0x0200` on top, completing `HEAP_XMIN_FROZEN`. **`t_xmin` is 743 in all three rows.** The xid is still on the page; it has simply stopped being consulted.

### Debt discharged: the exception to `buffer/README` rule 4

Lesson 15 established rule 4 of `src/backend/storage/buffer/README` (L58-L67): the four commit-status bits may be OR'd into `t_infomask` under a *shared* buffer lock, because a conflicting update merely loses a hint that will be recomputed. The next three lines are the exception (L68-L70):

> Note, however, that a tuple is frozen by setting both HEAP_XMIN_INVALID and HEAP_XMIN_COMMITTED; this is a critical update and accordingly requires an exclusive buffer lock (and it must also be WAL-logged).

The reason is now mechanical rather than stylistic. `0x0100` alone is a cache of a `pg_xact` lookup; if it is lost, the next reader re-reads `pg_xact`. `0x0300` is a *claim that `pg_xact` no longer has to exist* for that xid — after `TruncateCLOG` the backing bytes are gone and the bit is the only record. Losing it is unrecoverable, so it is written in a critical section under `BUFFER_LOCK_EXCLUSIVE` and WAL-logged, and `heap_prepare_freeze_tuple` is the only producer.

### The xmax side, in one paragraph

`heap_prepare_freeze_tuple` (`heapam.c` L6935) handles four fields, not one: `xmin`, `xmax` as a plain xid, `xmax` as a MultiXactId (delegated to lesson 17's `FreezeMultiXactId`), and `xvac` for pre-9.0 `VACUUM FULL` leftovers. There is no `HEAP_XMAX_FROZEN` bit; an obsolete `xmax` is *erased* instead (L7158-L7172):

```c
frz->xmax = InvalidTransactionId;
frz->t_infomask &= ~HEAP_XMAX_BITS;
frz->t_infomask |= HEAP_XMAX_INVALID;
frz->t_infomask2 &= ~HEAP_HOT_UPDATED;
frz->t_infomask2 &= ~HEAP_KEYS_UPDATED;
```

The asymmetry is forced by what each field means. `xmin` must stay readable because `HeapTupleHeaderGetRawXmin` is still used (by logical decoding and by `pageinspect`), and because a tuple's inserter is part of its identity. An `xmax` that is older than `OldestXmin` and did not commit is simply noise, and a lock-only `xmax` has no meaning once its lockers are gone — so the field is zeroed and marked invalid. A tuple is "totally frozen" when both halves are settled (L7179-L7180):

```c
*totally_frozen = ((freeze_xmin || xmin_already_frozen) &&
                   (freeze_xmax || xmax_already_frozen));
```

That flag, not the freeze itself, is what lets the page be marked all-frozen in the visibility map from lesson 06.

---

## 2. Two cutoffs, two trackers: `OldestXmin` freezes, `FreezeLimit` only compels

This is the part that is easy to get backwards, and lesson 17 flagged it in advance: on the multixact side `cutoffs->OldestMxact` decides the common case and `MultiXactCutoff` only forces the issue. The prediction was that the xid side has the same shape. **It does, and the line is `heapam.c` L6971:**

```c
/* Will set freeze_xmin flags in freeze plan below */
freeze_xmin = TransactionIdPrecedes(xid, cutoffs->OldestXmin);
```

`FreezeLimit` appears nowhere in that decision. It appears in a *different* function, `heap_tuple_should_freeze` (`heapam.c` L7950), whose only job is to answer "must the caller freeze this page?" (L7964-L7967):

```c
if (TransactionIdPrecedes(xid, *NoFreezePageRelfrozenXid))
    *NoFreezePageRelfrozenXid = xid;
if (TransactionIdPrecedes(xid, cutoffs->FreezeLimit))
    freeze = true;
```

So there are two independent questions per tuple, answered by two different cutoffs:

| Question | Cutoff | Where |
|---|---|---|
| *Can* this tuple be frozen? | `OldestXmin` | `heapam.c` L6971 |
| *Must* this page be frozen? | `FreezeLimit` | `heapam.c` L7966 |

And `FreezeLimit` is always the older of the two, enforced immediately after it is computed (`vacuum.c` L1193-L1200):

```c
cutoffs->FreezeLimit = nextXID - freeze_min_age;
if (!TransactionIdIsNormal(cutoffs->FreezeLimit))
    cutoffs->FreezeLimit = FirstNormalTransactionId;
/* FreezeLimit must always be <= OldestXmin */
if (TransactionIdPrecedes(cutoffs->OldestXmin, cutoffs->FreezeLimit))
    cutoffs->FreezeLimit = cutoffs->OldestXmin;
```

### The six values `vacuum_get_cutoffs()` produces

`vacuum_get_cutoffs()` (`vacuum.c` L1086) fills a `struct VacuumCutoffs` and *returns* the aggressive flag. Its inputs and the two clamps nobody expects:

| Field | Expression | Line |
|---|---|---|
| `relfrozenxid`, `relminmxid` | copied from `rel->rd_rel` | L1108-L1109 |
| `OldestXmin` | `GetOldestNonRemovableTransactionId(rel)` | L1122 |
| `OldestMxact` | `GetOldestMultiXactId()` | L1146 |
| `FreezeLimit` | `nextXID - Min(vacuum_freeze_min_age, autovacuum_freeze_max_age / 2)` | L1189, L1193 |
| `MultiXactCutoff` | `nextMXID - Min(vacuum_multixact_freeze_min_age, effective_multixact_freeze_max_age / 2)` | L1213 |
| *(return value)* aggressive | `relfrozenxid <= nextXID - Min(vacuum_freeze_table_age, autovacuum_freeze_max_age * 0.95)` | L1231-L1238 |

`OldestXmin` is the number `VACUUM VERBOSE` prints as **`removable cutoff`**. That identification is worth internalising: the cutoff that governs freezing is the same cutoff that governs dead-tuple removal, which is why a long-running transaction stalls both at once.

The two clamps mean the freeze GUCs are not what they claim when `autovacuum_freeze_max_age` is small. Measured with `autovacuum_freeze_max_age = 100000`:

```
 guc_freeze_min_age | effective_freeze_min_age | guc_freeze_table_age | effective_freeze_table_age
--------------------+--------------------------+----------------------+----------------------------
 50000000           |                    50000 | 150000000            |                      95000
```

Both defaults were overridden by a *third* GUC the user never mentioned. The comments say why: half, "so that autovacuums to prevent XID wraparound won't occur too frequently" (L1185-L1188), and 95%, "so that if you have e.g nightly VACUUM schedule, the nightly VACUUM gets a chance to freeze XIDs before anti-wraparound autovacuum is launched" (L1222-L1227). The 0.95 is a deliberate ordering: a manual aggressive VACUUM should always get first refusal.

`VACUUM (FREEZE)` is not a separate code path. It sets all four ages to 0 at `vacuum.c` L388-L394, which makes `FreezeLimit = nextXID` (then clamped to `OldestXmin`) and `freeze_table_age = 0`, so every table is aggressive. That is why `VACUUM (FREEZE)` in §1 logged **`aggressively vacuuming`**.

### The two trackers, and the one decision that chooses between them

`lazy_scan_prune` seeds *four* candidate values per page from the running relation-level pair (`vacuumlazy.c` L1565-L1568):

```c
pagefrz.FreezePageRelfrozenXid   = vacrel->NewRelfrozenXid;
pagefrz.FreezePageRelminMxid     = vacrel->NewRelminMxid;
pagefrz.NoFreezePageRelfrozenXid = vacrel->NewRelfrozenXid;
pagefrz.NoFreezePageRelminMxid   = vacrel->NewRelminMxid;
```

`NewRelfrozenXid` itself starts at `cutoffs.OldestXmin` (L460) — the most optimistic value possible. As tuples are examined, the `Freeze*` pair stays optimistic (frozen tuples contribute nothing) while the `NoFreeze*` pair is ratcheted *down* to every unfrozen xid actually seen. Then exactly one of the two pairs is adopted, by the condition at `vacuumlazy.c` L1797:

```c
if (pagefrz.freeze_required || tuples_frozen == 0 ||
    (prunestate->all_visible && prunestate->all_frozen &&
     fpi_before != pgWalUsage.wal_fpi))
```

- true → `NewRelfrozenXid = pagefrz.FreezePageRelfrozenXid` (L1805), plans executed, page may become all-frozen.
- false → `NewRelfrozenXid = pagefrz.NoFreezePageRelfrozenXid` (L1861), plans **thrown away**, `all_frozen` forced false, and the page can never be marked all-frozen on this pass.

```mermaid
flowchart TB
  subgraph CUT["vacuum_get_cutoffs(), vacuum.c L1086-L1245"]
    direction TB
    NX["nextXID = ReadNextTransactionId()"]
    OX["OldestXmin = GetOldestNonRemovableTransactionId(rel)<br/>L1122 &mdash; VERBOSE calls it 'removable cutoff'"]
    FMA["freeze_min_age = Min(vacuum_freeze_min_age,<br/>autovacuum_freeze_max_age / 2)  L1189"]
    FL["FreezeLimit = nextXID - freeze_min_age<br/>L1193, then clamped to OldestXmin L1198"]
    FTA["freeze_table_age = Min(vacuum_freeze_table_age,<br/>autovacuum_freeze_max_age * 0.95)  L1231"]
    AGG{"relfrozenxid &lt;= nextXID - freeze_table_age ?<br/>L1236"}
    NX --> OX --> FMA --> FL
    NX --> FTA --> AGG
  end

  subgraph PER["per tuple: heap_prepare_freeze_tuple(), heapam.c L6935"]
    direction TB
    Q1{"xmin &lt; OldestXmin ?<br/>L6971"}
    Q2{"xmin &lt; FreezeLimit ?<br/>heap_tuple_should_freeze L7966"}
    PLAN["build freeze plan<br/>set HEAP_XMIN_FROZEN in frz->t_infomask<br/>advance FreezePageRelfrozenXid"]
    NOPLAN["no plan<br/>ratchet NoFreezePageRelfrozenXid down to this xmin"]
    REQ["pagefrz.freeze_required = true"]
    Q1 -->|yes| PLAN
    Q1 -->|no| NOPLAN
    Q2 -->|yes| REQ
  end

  subgraph PAGE["per page: lazy_scan_prune(), vacuumlazy.c L1797-L1864"]
    direction TB
    D{"freeze_required<br/>OR tuples_frozen == 0<br/>OR (all_visible AND all_frozen AND pruning emitted an FPI)"}
    YES["EXECUTE the plans:<br/>heap_freeze_execute_prepared, WAL XLOG_HEAP2_FREEZE_PAGE<br/>NewRelfrozenXid := FreezePageRelfrozenXid<br/>page may be set all-frozen in the VM"]
    NO["DISCARD the plans:<br/>NewRelfrozenXid := NoFreezePageRelfrozenXid<br/>all_frozen forced false, page NEVER set all-frozen"]
    D -->|true| YES
    D -->|false| NO
  end

  FL --> Q2
  OX --> Q1
  AGG -->|"yes: aggressive, must visit every all-visible page"| PAGE
  AGG -->|"no: may skip all-visible page ranges"| PAGE
  PER --> PAGE
  YES --> UPD["vac_update_relstats(): pg_class.relfrozenxid := NewRelfrozenXid<br/>vacuum.c L1431, never moves backwards"]
  NO --> UPD
```

### Measured: the same plain `VACUUM` at three ages

One table, `autovacuum_freeze_max_age = 100000` so the effective cutoffs are 50,000 and 95,000, xids burned between runs with a PL/pgSQL loop of `EXCEPTION` blocks each inserting into a temp table (~300 ms per 100,000 xids).

| `age(relfrozenxid)` at VACUUM time | header | pages frozen | tuples frozen | `relfrozenxid` advanced by |
|---|---|---|---|---|
| 2 (§1's table) | `vacuuming` | 0 of 2 | 0 | **1** |
| 60,004 | `vacuuming` | **19 of 19** | **2,000** | **60,004** |
| 110,007 | **`aggressively vacuuming`** | **187 of 187** | **20,000** | **110,007** |

Three different behaviours out of one unchanged command. Reading them against the diagram:

- **At age 2**, every `xmin` is newer than `FreezeLimit`, so `freeze_required` stays false. Plans were prepared (the tuples *could* be frozen — their `xmin` 743 precedes `OldestXmin` 744) and then **discarded**. `relfrozenxid` went 742 → 743, which is `NoFreezePageRelfrozenXid`: the oldest `xmin` physically on the page, not `OldestXmin`. The VM shows the signature of that branch exactly — `all_visible = t, all_frozen = f`.
- **At age 60,004**, `FreezeLimit = nextXID − 50,000` is a normal xid that the tuples' `xmin` precedes, so `freeze_required` fired on the first tuple of every page. The VACUUM is *not* aggressive — it is free to skip all-visible pages — but every page it did visit was frozen, and `relfrozenxid` advanced by exactly the age, i.e. to `OldestXmin`.
- **At age 110,007**, `relfrozenxid ≤ nextXID − 95,000` so `vacuum_get_cutoffs` returned true and the scan became aggressive: it may no longer skip all-visible pages (`vacuumlazy.c` L1338-L1341).

**The law:** when a page takes the freeze branch, `relfrozenxid` lands on `OldestXmin`; when it takes the no-freeze branch, `relfrozenxid` lands on the oldest unfrozen xid still present. "`new relfrozenxid: N, which is K XIDs ahead of previous value`" with K equal to the age going in is the fingerprint of a fully frozen table. This is the same shape as lesson 17's measured multixact law, with `OldestXmin` in place of `OldestMxact` — the prediction held.

One asymmetry does *not* match. Lesson 17 found that a single live shared locker pins `relminmxid` and that `VACUUM (FREEZE)` cannot move it. There is no xid equivalent, because `OldestXmin` is a *snapshot* horizon: a live transaction holds `OldestXmin` back and therefore holds `relfrozenxid` back, but it does so for the whole relation uniformly rather than pinning one value behind an otherwise-advanced cutoff. The multixact case is worse precisely because `relminmxid` can be pinned by a multi that no snapshot cares about.

Finally, `vac_update_relstats` (`vacuum.c` L1431) refuses to move `relfrozenxid` backwards (L1514-L1530) unless the stored value is *in the future*, in which case it assumes corruption and overwrites. `lazy_scan_prune`'s assertion at L543-L546 is the matching invariant: an aggressive VACUUM must reach at least `FreezeLimit`; a non-aggressive one may advance by any amount including none.

---

## 3. The write: `XLOG_HEAP2_FREEZE_PAGE`, byte for byte

Freezing is WAL-logged by `heap_freeze_execute_prepared` (`heapam.c` L7238), which does three things in order: verify, mutate under a critical section, log.

**Verify.** Before `START_CRIT_SECTION()`, every plan carrying `HEAP_FREEZE_CHECK_XMIN_COMMITTED` gets a real `TransactionIdDidCommit(xmin)` call, and every plan carrying `HEAP_FREEZE_CHECK_XMAX_ABORTED` gets a `TransactionIdDidCommit(xmax)` call that must return false (L7247-L7290). The comment explains the split: `heap_prepare_freeze_tuple` does not do these checks itself because "pg_xact lookups are relatively expensive. They shouldn't be repeated by successive VACUUMs that each decide against freezing the same page." The checks deliberately ignore hint bits — this is the last moment before the xid becomes unreadable, so it is checked against `pg_xact` itself. Failure is `ERRCODE_DATA_CORRUPTED`, not a retry.

**Log.** The record is two structs and two arrays (`heapam_xlog.h` L325-L356):

```c
typedef struct xl_heap_freeze_plan {
    TransactionId xmax;          /* 4 */
    uint16    t_infomask2;       /* 2 */
    uint16    t_infomask;        /* 2 */
    uint8     frzflags;          /* 1 + 1 pad */
    uint16    ntuples;           /* 2 */
} xl_heap_freeze_plan;           /* = 12 bytes */

typedef struct xl_heap_freeze_page {
    TransactionId snapshotConflictHorizon;  /* 4 */
    uint16    nplans;                       /* 2 */
    bool      isCatalogRel;                 /* 1 */
} xl_heap_freeze_page;
#define SizeOfHeapFreezePage (offsetof(xl_heap_freeze_page, isCatalogRel) + sizeof(bool))  /* = 7 */
```

Plans are *deduplicated* by `heap_log_freeze_plan` (`heapam.c` L7432): tuples that end in the same `(xmax, t_infomask2, t_infomask, frzflags)` share one plan, and their offset numbers are appended to a single array. The register calls (L7325-L7331) carry a comment worth keeping:

> The freeze plan array and offset array are not actually in the buffer, but pretend that they are. When XLogInsert stores the whole buffer, the arrays need not be stored too.

So the arrays are registered as *buffer data*, which means an FPI swallows them.

### Measured: the record size is an exact formula

Measured with `pg_walinspect`, in the no-FPI case (a `CHECKPOINT` *before* the `INSERT`, so the insert pays the FPI and the freeze does not):

| plans | tuples | `record_length` | `main_data_length` | `fpi_length` |
|---|---|---|---|---|
| 1 | 1 | 67 | 7 | 0 |
| 1 | 10 | 85 | 7 | 0 |
| 1 | 50 | 165 | 7 | 0 |
| 1 | **81** | **227** | 7 | 0 |
| 1 | 100 | 265 | 7 | 0 |
| 1 | 226 | 517 | 7 | 0 |
| **2** | 80 | **237** | 7 | 0 |

Every row fits

```
record_length = 53 + 12 * nplans + 2 * ntuples
```

and the 53 decomposes exactly: 24 (`XLogRecord`) + 4 (`XLogRecordBlockHeader`) + 16 (`RelFileLocator` 12 + `BlockNumber` 4) + 2 (`XLogRecordDataHeaderShort`) + 7 (`SizeOfHeapFreezePage`). `main_data_length` is 7 in every single row, which *is* `SizeOfHeapFreezePage` measured from outside. The 12 is `sizeof(xl_heap_freeze_plan)` and the 2 is `sizeof(OffsetNumber)`.

**Debt discharged, exactly.** Lesson 15 observed `FREEZE_PAGE` records of **227 bytes per page** and could not say what was in them. 227 = 53 + 12·1 + 2·81: one freeze plan and **81 offset numbers**. The 81-tuple row above was run as a prediction and came back 227 on the nose. The two-plan row confirms the `nplans` term independently.

With an FPI the shape changes completely:

| tuples | `record_length` | `fpi_length` | hole |
|---|---|---|---|
| 50 | 3,882 | 3,824 | offset 224, length 4,368 |
| 226 | 8,218 | 8,160 | offset 928, length 32 |

The plan and offset arrays are gone — the image carries the already-frozen page — and the record costs the page minus its free-space hole. **Freezing a page is either ~70–520 bytes or ~8 KB, with nothing in between**, and which one you get is decided by whether a checkpoint happened recently. That matters more than it looks, because of the next finding.

### Debt discharged: why lesson 15's `fpi_size` was 0, and the FPI shortcut

The third disjunct of `vacuumlazy.c` L1797 is an opportunistic freeze whose comment (L1793-L1796) reads: "Also freeze when pruning generated an FPI, if doing so means that we set the page all-frozen afterwards." The logic is marginal-cost: pruning has *already* paid for a full-page image of this page, and an FPI contains the post-freeze bytes for free, so freezing now is zero extra WAL.

The policy that heuristic implements is written down on the struct, not in the function. `HeapPageFreeze`'s header comment (`heapam.h` L145-L147) says:

> However, it is recommended that vacuumlazy.c avoid early freezing when freezing does not enable setting the target page all-frozen in the visibility map afterwards.

Which is why the disjunct is a three-way AND rather than just "did pruning emit an FPI": `all_visible && all_frozen && fpi_before != pgWalUsage.wal_fpi`. Free WAL is not enough; the freeze must also buy a VM bit, because the VM bit is what lets a future non-aggressive VACUUM skip the page entirely. The same comment block (L154-L176) explains why *two* tracker pairs exist at all rather than one: "it is useful to use a definition of 'freeze the page' that does not overspecify how MultiXacts are affected" — the `Freeze*` pair exists so that lesson 17's lazy `FRM_NOOP` verdicts can leave a multi behind without invalidating the page's claim to have been frozen.

Measured with two identical tables — 300 rows, `fillfactor=100`, every row updated so pruning has 300 dead tuples to reclaim, plain `VACUUM` with `autovacuum_freeze_max_age` still at its 200,000,000 default so `freeze_required` is false everywhere:

| | sequence | `VACUUM VERBOSE` freeze line | FPIs in the VACUUM |
|---|---|---|---|
| **A** | `INSERT; UPDATE; CHECKPOINT; VACUUM` | `1 pages from table (16.67%) had 21 tuples frozen` | 5 |
| **B** | `CHECKPOINT; INSERT; UPDATE; VACUUM` | **`0 pages from table (0.00%) had 0 tuples frozen`** | 2 |

Same rows, same ages, same GUCs. The only difference is where the `CHECKPOINT` sits, and it decides whether 21 tuples get frozen. In A, block 2 (the one page holding both dead originals and 21 live new versions) had not been imaged since the checkpoint, so its prune record carried an FPI, `fpi_before != pgWalUsage.wal_fpi` became true, and the page was frozen on the spot. In B the `UPDATE` had already imaged that page in the same checkpoint cycle, so pruning emitted no new FPI and the plans were discarded.

That is lesson 15's open question answered: its E5 measured `fpi_size = 0` for the freeze records because **no checkpoint intervened between the writes and the VACUUM**, so the pages had already been imaged and the opportunistic path never armed. It was not a measurement error and not a quirk of `pg_walinspect`; it is the branch condition.

A caution about reproducing it: tables created `with (autovacuum_enabled=off)` are *not* safe from the anti-wraparound worker (see §4), so the post-hoc on-disk state of A and B was identical by the time it was re-examined — both fully frozen by autovacuum. The `VERBOSE` counters captured during the run are the evidence; a `pageinspect` snapshot taken later is not.

---

## 4. The ladder above the table: `datfrozenxid`, four limits, and an autovacuum you cannot switch off

`relfrozenxid` is a per-table promise: no unfrozen xid older than this exists in this relation. Three aggregations sit on top of it.

```mermaid
flowchart LR
  subgraph T["per table"]
    direction TB
    RFX["pg_class.relfrozenxid<br/>written by vac_update_relstats()<br/>vacuum.c L1431"]
  end
  subgraph D["per database"]
    direction TB
    DFX["pg_database.datfrozenxid<br/>= min(relfrozenxid) over this DB's pg_class<br/>vac_update_datfrozenxid() L1607, in-place update"]
  end
  subgraph C["cluster, shared memory + control file"]
    direction TB
    OLD["ShmemVariableCache->oldestXid<br/>= min(datfrozenxid) over pg_database<br/>vac_truncate_clog() L1826"]
    L1["xidVacLimit = oldestXid + autovacuum_freeze_max_age<br/>varsup.c L411"]
    L2["xidWarnLimit = xidWrapLimit - 40,000,000<br/>varsup.c L392"]
    L3["xidStopLimit = xidWrapLimit - 3,000,000<br/>varsup.c L378"]
    L4["xidWrapLimit = oldestXid + (MaxTransactionId &gt;&gt; 1)<br/>varsup.c L362"]
    OLD --> L4
    L4 --> L3 --> L2
    OLD --> L1
  end
  subgraph A["what GetNewTransactionId() does, varsup.c L96-L163"]
    direction TB
    A1["xid &gt;= xidVacLimit:<br/>SendPostmasterSignal(PMSIGNAL_START_AUTOVAC_LAUNCHER)<br/>once per 65,536 xids &mdash; fires even when autovacuum = off"]
    A2["xid &gt;= xidWarnLimit:<br/>WARNING 'database X must be vacuumed within N transactions'"]
    A3["xid &gt;= xidStopLimit:<br/>ERROR 'database is not accepting commands<br/>to avoid wraparound data loss'"]
  end
  RFX --> DFX --> OLD
  L1 --> A1
  L2 --> A2
  L3 --> A3
  OLD --> TR["TruncateCLOG(frozenXID) / TruncateMultiXact(minMulti)<br/>vacuum.c L1964-L1966: whole 262,144-byte segments unlinked"]
  A1 --> AV["autovacuum worker: relation_needs_vacanalyze() L3180-L3194<br/>force_vacuum when relfrozenxid &lt; recentXid - freeze_max_age<br/>overrides autovacuum_enabled = off, L3196"]
  AV --> FS{"vacuum_xid_failsafe_check()<br/>vacuum.c L1273: relfrozenxid &lt; nextXID -<br/>Max(vacuum_failsafe_age, freeze_max_age * 1.05) ?"}
  FS -->|yes| FSY["drop the strategy ring, disable index vacuuming,<br/>index cleanup, heap truncation and cost delays<br/>vacuumlazy.c L2614; freezing is NOT skipped"]
  FS -->|no| FSN["normal VACUUM"]
```

### `datfrozenxid`: a sequential scan of `pg_class`, once per database-wide VACUUM

`vac_update_datfrozenxid()` (`vacuum.c` L1607) runs at the end of a database-wide VACUUM (called from L705). Three details are load-bearing:

- It takes `LockDatabaseFrozenIds(ExclusiveLock)` to restrict itself to one backend per database, so two concurrent vacuums cannot move `datfrozenxid` backwards or hand `vac_truncate_clog` a *receding* value (L1625-L1629).
- It **seqscans `pg_class`** — "because there is no index that can help us here" (L1654-L1655) — and starts the minimum at `GetOldestNonRemovableTransactionId(NULL)`, the value a brand-new table would get.
- It writes with `systable_inplace_update_*` (L1755-L1792), not an MVCC update. `pg_database` rows are modified in place precisely so that `vac_truncate_clog` reading them later cannot see a stale version.

A relation whose `relkind` is not `r`, `m` or `t` is skipped with an assertion that its `relfrozenxid` is invalid (L1672-L1680) — indexes do not store xids and so do not participate. If any row's `relfrozenxid` is *newer* than `ReadNextTransactionId()` the whole function chickens out, because a bogus minimum would truncate `pg_xact` under live data (L1688-L1693).

`vac_truncate_clog()` (`vacuum.c` L1826) then scans `pg_database` for the cluster minimum and, if nothing is bogus, calls in order: `AsyncNotifyFreezeXids`, `AdvanceOldestCommitTsXid`, `TruncateCLOG`, `TruncateCommitTs`, `TruncateMultiXact`, then `SetTransactionIdLimit` and `SetMultiXactIdLimit` (L1949-L1975). The ordering comment is a nice piece of defensive design: commit timestamps are advanced *before* truncation "so that if a user requests a timestamp for a transaction we're truncating away right after this point, they get NULL instead of an ugly 'file not found' error" — and it notes this does not matter for `pg_xact`/`pg_multixact` "because they are not subject to arbitrary lookups from users."

### Measured: 548,864 bytes of `pg_xact` deleted by one `VACUUM (FREEZE)`

2,220,788 xids burned, then `VACUUM (FREEZE)` in `postgres` and `template1`:

```
# before
postgres|420786|1800002          -rw------- 262144  pg_xact/0000
template0|420786|1800002         -rw------- 262144  pg_xact/0001
template1|420786|1800002         -rw-------  24576  pg_xact/0002

# after
postgres|2220789|0               -rw-------  32768  pg_xact/0002
template0|2220789|0
template1|2220789|0
```

Two whole segments unlinked. The arithmetic is lesson 13's: `pg_xact` stores 2 bits per xid, so 8,192 bytes per page holds 32,768 xids and a 32-page segment holds 1,048,576. Truncation is at segment granularity, which is why `datfrozenxid` has to advance past a whole million xids before a byte is reclaimed. Segment `0002` grew from 24,576 to 32,768 bytes rather than shrinking, because the burn continued.

The derived ladder on that cluster (`autovacuum_freeze_max_age = 100000`; the warn and stop rungs were **not** reached — they are 2.1 billion xids away and were computed from the `varsup.c` formulas, not observed):

| limit | formula | value |
|---|---|---|
| `oldestXid` | `min(datfrozenxid)` | 2,420,792 (`template0`) |
| `xidVacLimit` | `oldestXid + autovacuum_freeze_max_age` | 2,520,792 |
| `xidWrapLimit` | `oldestXid + (MaxTransactionId >> 1)` | 2,149,904,439 |
| `xidWarnLimit` | `xidWrapLimit − 40,000,000` | 2,109,904,439 |
| `xidStopLimit` | `xidWrapLimit − 3,000,000` | 2,146,904,439 |

`MaxTransactionId >> 1` is 2,147,483,647 — exactly the comparison window of `TransactionIdPrecedes` from §1. The 3,000,000-xid reserve above the stop limit exists so a DBA in single-user mode still has xids to run the rescue VACUUM with; the `errhint` says so ("Stop the postmaster and vacuum that database in single-user mode", `varsup.c` L130-L139).

### Measured: `autovacuum = off` prevented nothing

The signalling in `GetNewTransactionId` (`varsup.c` L96-L117) is unconditional on the `autovacuum` GUC:

```c
if (TransactionIdFollowsOrEquals(xid, ShmemVariableCache->xidVacLimit))
{
    ...
    if (IsUnderPostmaster && (xid % 65536) == 0)
        SendPostmasterSignal(PMSIGNAL_START_AUTOVAC_LAUNCHER);
```

With `autovacuum = off` in `postgresql.conf` and `autovacuum_freeze_max_age = 100000`, while burning 2.2 million xids over 2 minutes 26 seconds:

| | |
|---|---|
| `current_setting('autovacuum')` throughout | `off` |
| automatic vacuums logged | **29,238** |
| …of which anti-wraparound | **29,238 (all of them)** |
| distinct worker PIDs | 233 |
| `postgres` / `template1` / **`template0`** | 28,158 / 540 / **540** |
| vacuums of tables with `reloptions = {autovacuum_enabled=off,…}` | **444** |

Three separate overrides are visible in that table:

1. **The global `autovacuum = off` is overridden.** The postmaster starts the launcher on `PMSIGNAL_START_AUTOVAC_LAUNCHER` regardless, and `relation_needs_vacanalyze` (`autovacuum.c` L3179-L3194) sets `force_vacuum` from `relfrozenxid < recentXid − freeze_max_age` before it looks at any enable flag.
2. **The per-table `autovacuum_enabled = off` is overridden**, by the parenthetical at `autovacuum.c` L3196: `if (!av_enabled && !force_vacuum)` — "(But ignore if at risk)".
3. **`datallowconn = false` is overridden.** `template0` cannot be connected to by `psql`, and it was never manually vacuumed in this run, yet its `datfrozenxid` tracked the others exactly and the log shows 540 anti-wraparound vacuums inside it. An autovacuum worker connects to a database chosen by `do_start_worker` (L1229-L1258), which picks "the one with oldest `datfrozenxid`, independently of autovacuum times" and gives xid-wraparound risk strict priority over multixact risk.

The documentation states the first of these plainly — "tables whose `relfrozenxid` is more than `autovacuum_freeze_max_age` transactions old are always vacuumed … even if autovacuum is otherwise disabled" — so it is documented behaviour rather than a bug; what is easy to miss is that the per-table and per-database switches fall the same way.

The one knob that genuinely stops this is `autovacuum_freeze_max_age` itself, and raising it does not reduce the work — it only defers it and makes each eventual pass larger. The docs put a number on the cost of raising it: at the two-billion maximum, `pg_xact` reaches about half a gigabyte and `pg_commit_ts` about 20 GB.

### Measured: the failsafe, and what it abandons

`vacuum_xid_failsafe_check()` (`vacuum.c` L1273) compares `relfrozenxid` against `nextXID − Max(vacuum_failsafe_age, autovacuum_freeze_max_age * 1.05)`. `vacuum_failsafe_age` is `PGC_USERSET`, so setting it to 0 leaves the 1.05 floor at 105,000 on this cluster. With 5,000 rows deleted from a 20,000-row indexed table and `age(relfrozenxid)` at 110,004:

```
INFO:  aggressively vacuuming "postgres.public.pg18_old"
WARNING:  bypassing nonessential maintenance of table "postgres.public.pg18_old"
          as a failsafe after 0 index scans
DETAIL:  The table's relfrozenxid or relminmxid is too far in the past.
...
tuples: 5000 removed, 15000 remain
new relfrozenxid: 420785, which is 110004 XIDs ahead of previous value
index scan bypassed by failsafe: 187 pages from table (100.00%) have 5000 dead item identifiers
WAL usage: 188 records, 0 full page images, 20522 bytes
```

"after **0** index scans" is the precheck at `vacuumlazy.c` L497, which runs before `dead_items` is even allocated. Once armed, `lazy_check_wraparound_failsafe` (L2614) sets `vacrel->bstrategy = NULL` — abandoning the `BAS_VACUUM` ring from lesson 09 in favour of all of `shared_buffers` — and clears `do_index_vacuuming`, `do_index_cleanup`, `do_rel_truncate`, `VacuumCostActive` and `VacuumCostBalance`.

What it does **not** clear is freezing. `relfrozenxid` still advanced the full 110,004. The failsafe's whole design is to spend the pass on the one thing that prevents data loss and abandon everything that merely recovers space — and the price is the 5,000 dead line pointers left on the heap with index entries still pointing at them, which the next non-failsafe VACUUM must clean up. That is lesson 19's subject.

---

## Hands-On

The cluster is pre-installed (`pg_lsclusters`; `pg_ctlcluster 16 main start`). `pageinspect`, `pg_walinspect` and `pg_visibility` are needed. Write harness scripts somewhere the `postgres` user can read, e.g. `/var/tmp/pglab`.

### 1. Watch the two bits appear, separately

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
CREATE EXTENSION IF NOT EXISTS pg_visibility;
DROP TABLE IF EXISTS fz;
CREATE TABLE fz (id int, pad text) WITH (autovacuum_enabled=off);
INSERT INTO fz SELECT g, repeat('x',40) FROM generate_series(1,200) g;

-- run this after the INSERT, after VACUUM fz, and after VACUUM (FREEZE) fz
SELECT lp, t_xmin, to_hex(t_infomask) AS infomask,
       (t_infomask & 768) = 768 AS xmin_frozen
FROM heap_page_items(get_raw_page('fz',0)) WHERE lp <= 3;
SELECT * FROM pg_visibility_map('fz',0);
SELECT relfrozenxid, age(relfrozenxid) FROM pg_class WHERE relname='fz';
```

**What to look for.** `t_xmin` must be the *same number* in all three readings. `t_infomask` goes `0x802 → 0x902 → 0xB02`: the plain VACUUM adds `0x100` only, and the freeze adds `0x200`. The VM goes `f/f → t/f → t/t`, and `all_frozen` flipping is what the no-freeze branch at `vacuumlazy.c` L1863 forbids. Note that plain VACUUM moved `relfrozenxid` by 1, not to the `removable cutoff` it printed — that gap is the no-freeze tracker.

### 2. Derive the record size, then predict one

```sql
CREATE EXTENSION IF NOT EXISTS pg_walinspect;
CREATE TABLE IF NOT EXISTS flush(i int);
DROP TABLE IF EXISTS w; CREATE TABLE w (id int) WITH (autovacuum_enabled=off);
CHECKPOINT;                                  -- the INSERT pays the FPI, not the freeze
INSERT INTO w SELECT g FROM generate_series(1,81) g;
SELECT pg_current_wal_flush_lsn() AS l0 \gset
VACUUM (FREEZE) w;
INSERT INTO flush VALUES (1); CHECKPOINT;    -- flush the VACUUM's WAL so it is readable
SELECT record_type, record_length, main_data_length, fpi_length
FROM pg_get_wal_records_info(:'l0', pg_current_wal_flush_lsn())
WHERE record_type LIKE '%FREEZE%';
```

**What to look for.** `main_data_length` is 7 — that is `SizeOfHeapFreezePage` read from outside the server. `record_length` is 227 = 53 + 12·1 + 2·81. Change 81 to any other count and check `53 + 12 + 2n`. Then move the `CHECKPOINT` to just before `VACUUM (FREEZE)` and watch `record_length` jump past 3,800 with a non-zero `fpi_length` and the plan arrays vanish into the image. The `INSERT INTO flush` + `CHECKPOINT` is not decoration: `pg_get_wal_records_info` needs a *flushed* LSN range or it fails with `could not find a valid record after …`.

### 3. Make the checkpoint decide whether a page freezes

```sql
-- A
DROP TABLE IF EXISTS fa; CREATE TABLE fa (id int, pad text)
  WITH (autovacuum_enabled=off, fillfactor=100);
INSERT INTO fa SELECT g, repeat('a',40) FROM generate_series(1,300) g;
UPDATE fa SET pad = repeat('b',40);
CHECKPOINT;                      -- <-- the only difference
VACUUM (VERBOSE) fa;

-- B: identical, but CHECKPOINT before the INSERT instead
```

**What to look for.** The `frozen:` line of `VACUUM VERBOSE`. A reports a page and ~21 tuples frozen; B reports `0 pages … 0 tuples`, with no GUC changed and no age difference. Read the counters from the VERBOSE output *during* the run — if `autovacuum_freeze_max_age` has been lowered anywhere in the session, an anti-wraparound worker will freeze both tables behind your back and a later `pageinspect` read will show them identical.

### 4. Reach the whole wraparound ladder in two minutes

Put `autovacuum_freeze_max_age = 100000`, `autovacuum = off` and `log_autovacuum_min_duration = 0` in `postgresql.conf` and restart. Burn xids cheaply — a PL/pgSQL `EXCEPTION` block is an internal subtransaction, and inserting into a **temp** table assigns it an xid without writing WAL:

```sql
CREATE TEMP TABLE burn_t(i int);
DO $$ BEGIN FOR i IN 1..100000 LOOP
  BEGIN INSERT INTO burn_t VALUES(1); EXCEPTION WHEN OTHERS THEN END;
END LOOP; END $$;                       -- ~300 ms per 100,000 xids
SELECT pg_snapshot_xmax(pg_current_snapshot());
```

**What to look for.** (a) Run `VACUUM (VERBOSE)` on an unvacuumed table at ages ~60,000 and ~110,000 and watch the header change from `vacuuming` to `aggressively vacuuming` at the 95,000 boundary, with the 60,000 run already freezing everything. (b) `grep -c 'automatic aggressive vacuum to prevent wraparound' $PGLOG` with `autovacuum` still reading `off`. (c) `SELECT datname, age(datfrozenxid) FROM pg_database` — `template0` advances without anyone connecting to it. (d) Burn past 1,048,576 xids, `ls -l $PGDATA/pg_xact` for more than one segment, then `VACUUM (FREEZE)` every database and watch segments disappear. (e) `SET vacuum_failsafe_age = 0`, delete a quarter of an indexed table, burn past `1.05 × autovacuum_freeze_max_age`, and VACUUM: the WARNING names `0 index scans` and the summary reports dead item identifiers left behind.

Do not leave `autovacuum_freeze_max_age = 100000` on anything you care about.

---

## Where This Breaks Down

- **Freezing costs a full page image per page, not a few bytes per tuple.** The aggressive pass over the 187-page table in §2 wrote **375 WAL records, 188 full page images, 1,554,801 bytes** — 8,315 bytes per page, i.e. the page itself plus change. The 227-byte record is what you pay only when the page has already been imaged in this checkpoint cycle. A table frozen in bulk, long after it was written, costs its entire size in WAL, and that WAL is replicated and archived. This is the real reason the defaults defer freezing for 50 million xids, and the real reason `vacuum_freeze_min_age = 0` is bad advice in general even though it eliminates wraparound risk.
- **The deferral is a bet that the rows will be deleted first, and for append-only tables it always loses.** A tuple that is never updated or deleted will be frozen eventually no matter what; delaying only guarantees that the freeze happens in one enormous pass, probably the anti-wraparound one, probably under load. The opportunistic FPI path is the only mechanism that spreads this out, and §3 shows it depends on a checkpoint happening to land in the right place.
- **`relfrozenxid` and `relminmxid` are two independent 32-bit axes with different units.** A table can be perfectly frozen on the xid axis and still pin the cluster on the multixact axis — lesson 17 measured exactly that, with one live shared locker holding `relminmxid` where even `VACUUM (FREEZE)` could not move it. `age()` only reads the xid axis; `mxid_age()` is the other one, and `mxid_age(0)` returns `INT_MAX` rather than an error.
- **The warn and stop rungs were not reached here.** They are 2.1 billion xids away and the figures in §4 are derived from the `varsup.c` formulas. What was observed is the `xidVacLimit` rung, the autovacuum forcing, the failsafe, and the truncation. The behaviour of a cluster actually at `xidStopLimit` — in particular whether the 3,000,000-xid reserve is sufficient for a real rescue VACUUM on a large database — is untested.
- **The failsafe trades space for safety and the trade is not free.** It leaves dead line pointers with live index entries pointing at them, abandons the buffer access strategy ring so a large VACUUM can evict the working set of every other query, and turns off cost delays so it competes for I/O at full speed. It is correct to prefer that to data loss; it is not correct to think of a cluster in failsafe as merely "vacuuming a bit faster".
- **`autovacuum = off` is not a control, it is a hint.** Three independent overrides were measured in §4. Anyone who has set it believing wraparound maintenance is suspended has the opposite of what they think.

---

## Further Study

- [Routine Vacuuming § 25.1.5, Preventing Transaction ID Wraparound Failures](https://www.postgresql.org/docs/16/routine-vacuuming.html) — the user-facing account of the same ladder. It gives the two monitoring queries worth memorising (`greatest(age(c.relfrozenxid), age(t.relfrozenxid))` joined through `reltoastrelid`, and `select datname, age(datfrozenxid) from pg_database`), states the storage cost of raising `autovacuum_freeze_max_age` to its two-billion maximum (~0.5 GB of `pg_xact`, ~20 GB of `pg_commit_ts`), and — notably — contradicts the `errhint` measured in §4 by saying single-user mode is *not* necessary to recover and should be avoided. It does not mention the failsafe at all.
- [Freezing/skipping strategies patch: motivating examples](https://wiki.postgresql.org/wiki/Freezing/skipping_strategies_patch:_motivating_examples) — the wiki page behind the eager-freezing work, i.e. the argument that the FPI heuristic in §3 is a proxy for something better.
- [Combine prune and freeze records emitted by vacuum](https://commitfest.postgresql.org/47/4793) — the commitfest entry for merging `XLOG_HEAP2_PRUNE` and `XLOG_HEAP2_FREEZE_PAGE` into one record. Read against §3's measurement, the motivation is obvious: the two records are emitted for the same page microseconds apart and the second one's cost depends entirely on whether the first one took the FPI.

---

## Next Steps

1. **Measure the second heap pass.** Everything in §4 about what the failsafe abandons was measured by its *absence*. `lazy_vacuum_heap_rel` and `VacDeadItems` sizing against `maintenance_work_mem` (`vacuum.h` L286-L292) are the next lesson's subject, and `pg18_old` is already sitting there with 5,000 dead item identifiers and live index entries pointing at them.
2. **Build the counter that does not exist.** `VACUUM VERBOSE` reports pages frozen; nothing anywhere reports pages whose freeze plans were *prepared and discarded* at `vacuumlazy.c` L1861. That is precisely the number needed to tell whether the opportunistic FPI path is firing on a given workload, and the only current alternative is reading WAL. This is the tenth instance this track has found of the same shape — a cheap correct optimisation whose failure is invisible in production — and it is now the strongest operational example in the set.
3. **Reach the warn and stop rungs.** At ~300 ms per 100,000 xids the burner needs roughly 1.8 hours of wall clock to get within 40 million of `xidWrapLimit`. The question worth the time is not whether the messages appear; it is whether the 3,000,000-xid reserve above `xidStopLimit` is actually enough to run a rescue VACUUM on a large database, now that the documentation says single-user mode is unnecessary.
4. **Exercise `snapshotConflictHorizon`.** `xl_heap_freeze_page` carries it and `isCatalogRel`, and `lazy_scan_prune` L1832-L1848 chooses between `visibility_cutoff_xid` and a retreated `OldestXmin` depending on whether the page will become all-frozen. Neither branch's effect was observed, because observing it needs a standby and a recovery conflict. Deferred to lesson 26 with the rest of the hot-standby work.
5. **Settle the five-lesson-old debt.** A persisted `0x03` `SUB_COMMITTED` state on disk (lesson 13) has now been deferred four times. Either construct it — subxids straddling a CLOG page boundary, 32,768 xids, the process killed between phase 1 and phase 2 of `transam/README` L352-L368 — or declare it abandoned in writing rather than carrying it another lesson.

---

## Sources

Source for this run: `apt-get source postgresql-16` at **16.15-0ubuntu0.24.04.1**, the same build the cluster runs (`psql -V` → `psql (PostgreSQL) 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`). The Debian patch series is still 14 patches and touches **none** of the files below. Every file was read locally and its git blob SHA computed as `sha1("blob <len>\0" + bytes)`, then matched against the upstream SHA read this run out of `mcp__github__get_file_contents` directory listings at `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b`. All thirteen matched on the first attempt, across seven directory listings (`backend/commands`, `backend/access/heap`, `backend/access/transam`, `backend/postmaster`, `include/access`, `include/commands`, `backend/storage/buffer`). Links are permalinks at that commit; ranges are the parts actually read.

| File | blob | lines read |
|---|---|---|
| [`backend/commands/vacuum.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/commands/vacuum.c) | `3185062b` | 386-398, 1086-1245, 1266-1318, 1505-1530, 1607-1700, 1740-1805, 1826-1976 |
| [`backend/access/heap/heapam.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c) | `b2516535` | 6892-6980, 7126-7200, 7238-7340, 7432, 7950-8040 |
| [`backend/access/heap/vacuumlazy.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/vacuumlazy.c) | `9fa88960` | 440-600, 1338-1341, 1540-1570, 1793-1870, 2614-2652 |
| [`backend/access/transam/varsup.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c) | `334adac0` | 84-170, 345-430, 480-512 |
| [`backend/access/transam/transam.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/transam.c) | `7629904b` | `TransactionIdPrecedes` |
| [`backend/postmaster/autovacuum.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/postmaster/autovacuum.c) | `246ac2be` | 1158-1260, 3104-3215 |
| [`include/access/transam.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/transam.h) | `f5af6d30` | 23-42 |
| [`include/access/heapam_xlog.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/heapam_xlog.h) | `db65621c` | 319-356 |
| [`include/access/htup_details.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/htup_details.h) | `e01f4f35` | 204-206, 300-356 |
| [`include/commands/vacuum.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/commands/vacuum.h#L245-L281) | `39fbd5f1` | 245-281 (`struct VacuumCutoffs`) |
| [`include/access/heapam.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/heapam.h#L111-L192) | `edf8ec69` | 111-192 (`HeapTupleFreeze`, `HeapPageFreeze`) |
| [`backend/access/transam/clog.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c) | `4a431d58` | `TruncateCLOG` |
| [`backend/storage/buffer/README`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/buffer/README#L58-L70) | `011af7af` | 58-70 |

Documentation seen this run: [Routine Vacuuming](https://www.postgresql.org/docs/16/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND).

**Measurement environment.** PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, Linux 6.18, ext4, 2 vCPU / 8 GB RAM. `block_size` 8192, `shared_buffers` 128 MB, `data_checksums` off, `wal_log_hints` off. §1 and §3 ran at stock `autovacuum_freeze_max_age = 200000000`; §2's three-age table and all of §4 ran at `autovacuum_freeze_max_age = 100000`, `autovacuum_multixact_freeze_max_age = 10000`, `autovacuum = off`, `log_autovacuum_min_duration = 0`. Eight experiments; every number above is measured except the `xidWarnLimit`/`xidStopLimit`/`xidWrapLimit` row, which is labelled as derived.

---

## Takeaways

- A frozen tuple is `t_infomask & 0x0300 == 0x0300` and **nothing else**; `t_xmin` keeps the original inserter's xid forever. That pair of bits is the one commit-status write that `buffer/README` rule 4 exempts from the shared-lock rule, because it is the claim that `pg_xact` no longer needs to exist for that xid.
- Two cutoffs, two different jobs. `OldestXmin` — the `removable cutoff` in `VACUUM VERBOSE` — decides what *can* be frozen (`heapam.c` L6971). `FreezeLimit` decides whether the page *must* be (`heapam.c` L7966), and is always clamped to be no newer than `OldestXmin`. Freeze the page and `relfrozenxid` lands on `OldestXmin`; discard the plans and it lands on the oldest unfrozen xid physically present.
- `vacuum_freeze_min_age` and `vacuum_freeze_table_age` are silently clamped to `autovacuum_freeze_max_age / 2` and `× 0.95`. Measured at `autovacuum_freeze_max_age = 100000`: 50,000,000 → 50,000 and 150,000,000 → 95,000.
- `XLOG_HEAP2_FREEZE_PAGE` without an FPI is **exactly** `53 + 12·nplans + 2·ntuples` bytes, verified at seven points. Lesson 15's unexplained 227 bytes is one plan and 81 offset numbers. With an FPI it is ~8 KB and the plan arrays are omitted entirely — so freezing a page costs either tens of bytes or a whole page, and a `CHECKPOINT` landing in the right place is what decides, both for the cost and (via `vacuumlazy.c` L1797's third disjunct) for whether the freeze happens at all.
- The ladder is `relfrozenxid` → `datfrozenxid` → `oldestXid` → four shared-memory limits, and only the cluster minimum matters: one neglected table in one database holds `pg_xact` truncation hostage for the whole instance. Truncation is at 1,048,576-xid segment granularity, so `datfrozenxid` must move a million xids to reclaim a byte.
- **`autovacuum = off` does not disable anti-wraparound vacuuming, and neither does `autovacuum_enabled = off` on a table, and neither does `datallowconn = false` on a database.** Measured: 29,238 anti-wraparound autovacuums in 2m26s with the GUC reading `off` the whole time, 444 of them on tables that had asked to be left alone and 540 inside `template0`.
- The failsafe gives up index vacuuming, index cleanup, heap truncation, the buffer strategy ring and cost delays — but never freezing. A cluster in failsafe is not vacuuming faster; it is triaging, and the bill arrives as dead line pointers for the next pass.
