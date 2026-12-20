<!--
entry-meta
date: 2026-12-20
type: lesson
track: PostgreSQL
lesson: 33
category: Database Internals
title: Row locking in the executor: LockRows, table_tuple_lock, and EvalPlanQual re-checks
slug: postgres-row-locking-lockrows-epq
-->

# Row locking in the executor: `LockRows`, `table_tuple_lock`, and EvalPlanQual re-checks

**2026-12-20 · PostgreSQL Track · Lesson 33 of 35**

## Where This Fits

- **Lesson 32** ([the executor: the `PlanState` tree, `ExecProcNode`, and tuple slots](../2026-12-19-postgres-executor-planstate-tuple-slots/README.md)) established how a tuple *moves between nodes*: one self-rewriting function pointer, one slot vtable with deliberate holes, and `tts_tid` as the field the running 16.15 binary sometimes fails to set. It handed this lesson `tts_tid` and the `xmin` slot-type oracle.
- **This lesson** takes what a node does when the tuple it just received turns out to be **the wrong version of the row**. Three mechanisms, in the order a tuple meets them: the `LockRows` node (`nodeLockRows.c`), the AM call it makes (`table_tuple_lock` → `heapam_tuple_lock` → `heap_lock_tuple`), and the re-check that runs when the lock landed on a *newer* version than the scan produced (`EvalPlanQual`).
- **It sets up lesson 34** (parallel query) with the one thing row locking is categorically not: parallel-safe. `LockRows` has no parallel variant, and the reason is in the `lnext:` loop below.
- **And it pays two provenance debts.** Lesson 32 ruled that `execMain.c` must be cited **by name only**; lesson 25 deliberately dropped `heapam.c` at 342 KB. **Both are mapped in §0 of this entry**, by local diff against both upstream tags, each band confirmed by multiple independent function anchors. Every EPQ and `heap_lock_tuple` line number below is exact for the running binary.

---

## §0 — Provenance: what was read, and whether its line numbers describe the running binary

The running cluster is `PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`; the only source package still in the archive is **16.16**. Every file cited is therefore hashed locally and compared against **both** upstream tags: `REL_16_16` = `c0534eb02de050ac1035ad7b3ad7c3f02980f153`, `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b`.

### §0.1 Blob table

Local blob SHA is `git hash-object` on the unpacked `postgresql-16-16.16` tree; the two tag columns are read out of GitHub directory listings at the pinned commits.

| File | 16.16 blob / size | 16.15 blob / size | Status |
|---|---|---|---|
| `executor/nodeLockRows.c` | `e459971d` / 10,712 | `e459971d` / 10,712 | **BYTE-EQUAL at both tags** |
| `nodes/lockoptions.h` | `bc5e9833` / 1,884 | `bc5e9833` / 1,884 | **BYTE-EQUAL at both tags** |
| `heap/README.tuplock` | `16f7d78b` / 12,622 | `16f7d78b` / 12,622 | **BYTE-EQUAL at both tags** |
| `heap/heapam_handler.c` | `5a17112c` / 76,500 | `5a17112c` / 76,500 | **BYTE-EQUAL** (4th confirmation) |
| `executor/README` | `642d63be` / 22,433 | `642d63be` / 22,433 | BYTE-EQUAL (confirms lesson 32) |
| `include/access/tableam.h` | `6c5b0f17` / 77,968 | `3893c24a` / 77,710 | differs — **1 hunk, at L1922** |
| `executor/execMain.c` | `6ba5fbd3` / 95,070 | `6a60fb33` / 94,524 | differs — **2 hunks, MAPPED** |
| `heap/heapam.c` | `52999bd0` / 342,774 | `b2516535` / 341,768 | differs — **8 hunks, MAPPED** |
| `executor/nodeModifyTable.c` | `e2c0cbc5` / 153,940 | `20056748` / 152,550 | differs — **partially mapped** |

The local tree's blob equals the **upstream 16.16** blob for every one of these nine files, so Debian patches none of them. Independently: the corrected boundary audit (playbook volume 2, trap (54)) reports **14 `series` entries and 24 `+++` path lines** — both sanity checks matching — and **none** of the 24 touches `executor/`, `access/heap/`, `lockoptions.h`, `tableam.h` or `execnodes.h`.

**The four files this lesson leans on hardest — `nodeLockRows.c`, `lockoptions.h`, `README.tuplock` and `heapam_handler.c` — are byte-identical at both tags.** Their line numbers are exact, with no mapping needed.

### §0.2 `execMain.c` is now mapped — lesson 32's "name only" rule is discharged

Two hunks, **both pure insertions in 16.16**, neither anywhere near the EPQ code:

| 16.16 range | Add to get 16.15 line | What is there |
|---|---|---|
| L1–L1623 | **0** | `InitPlan` (L828) |
| L1624–L1639 | *new in 16.16* | `ExecCloseTrigTargetRelations()` extracted |
| L1640–L2241 | **−16** | `ExecutePlan` (L1689) |
| L2242–L2247 | *new in 16.16* | `WCO_VIEW_CONFLICT_CHECK` arm |
| L2248–L3116 | **−22** | **the whole EvalPlanQual block** |

Confirmed by three anchors that straddle all three bands: `InitPlan` 16.16 L828 = 16.15 L828 (0); `ExecutePlan` L1689 → L1673 (−16); `ExecBuildSlotValueDescription` L2314 → L2292 (−22). All eight `EvalPlanQual*` entry points sit in the last band:

| function | 16.16 | 16.15 |
|---|---:|---:|
| `EvalPlanQual` | 2570 | 2548 |
| `EvalPlanQualInit` | 2639 | 2617 |
| `EvalPlanQualSetPlan` | 2681 | 2659 |
| `EvalPlanQualSlot` | 2698 | 2676 |
| `EvalPlanQualFetchRowMark` | 2726 | 2704 |
| `EvalPlanQualNext` | 2837 | 2815 |
| `EvalPlanQualBegin` | 2853 | 2831 |
| `EvalPlanQualStart` | 2920 | 2898 |
| `EvalPlanQualEnd` | 3084 | 3062 |

### §0.3 `heapam.c` is now mapped for the whole row-locking neighbourhood

Eight hunks. The band table, built by line-level alignment of the two files and then anchor-checked:

| 16.16 range | delta | 16.16 range | delta |
|---|---|---|---|
| L1–L718 | 0 | L3417–L3591 | −15 |
| L724–L737 | −4 | L3594–L7742 | **−17** |
| L746–L2090 | −2 | L7746–L9272 | −18 |
| L2093–L3397 | −4 | L9276–L9331 | −21 |
| L3401 | 0 | L9341–L10823 | −30 |

**Every function this lesson cites falls inside the single `−17` band**, and nine anchors confirm it: `heap_insert` 1886→1884 (−2), `heap_delete` 2581→2577 (−4), `heap_update` 3050→3046 (−4), then `heap_lock_tuple` 4395→4378, `heap_acquire_tuplock` 5097→5080, `compute_new_xmax_infomask` 5146→5129, `test_lockmode_for_conflict` 5427→5410, `heap_lock_updated_tuple` 5518→5501 and `MultiXactIdGetUpdateXid` 7631→7614 — all **−17**.

### §0.4 The two files still not safe to cite by line

- **`tableam.h`** has one hunk, a TOAST-slice bounds check inserted at 16.16 L1922. Everything this lesson cites — `TM_Result` (L71–L102), `TM_FailureData` (L146–L151), the two lock flags (L264, L266), the vtable slot (L554) and the `table_tuple_lock` inline (L1583) — is **below** that hunk, so those line numbers are identical at both tags.
- **`nodeModifyTable.c`** aligns **non-monotonically** below L1282 (apparent deltas of 0, −1, +3, +2, +1, −2, −4, −6 in quick succession), and that region was **not** verified. Four bands above it *are* anchor-confirmed and are the only ones cited here: **L1282–L1919 at −15** (`ExecDelete` 1354→1339), **L1920–L2694 at −8** (`ExecUpdate` 1933→1925, `redo_act:` 2367→2359), **L2748–L3721 at −23**, **L3752–L4749 at −24** (`ExecModifyTable` 3778→3754, `ExecInitModifyTable` 4181→4157). **Nothing below 16.16 L1282 is cited with a line number in this entry.**
- `execnodes.h` keeps lesson 32's map (+1 inside L967–L2218), so `EPQState` at 16.16 **L1173–L1234** is 16.15 L1172–L1233. `LockRowsState` sits above that band and is cited **by name only**.

---

## §1 — Three enums, two translations, and a conflict matrix that is not written down

A `FOR UPDATE`/`FOR SHARE` clause is translated **three times** before anything is locked, and the third translation is where the whole conflict story lives.

### §1.1 The enums (`lockoptions.h`, byte-equal at both tags, 60 lines total)

| enum | values | where used |
|---|---|---|
| `LockClauseStrength` (L22–L27) | `LCS_NONE`, `LCS_FORKEYSHARE`, `LCS_FORSHARE`, `LCS_FORNOKEYUPDATE`, `LCS_FORUPDATE` | parse/plan; **"the highest numerical value takes precedence when a RTE is specified multiple ways"** |
| `LockWaitPolicy` (L36–L42) | `LockWaitBlock`, `LockWaitSkip`, `LockWaitError` | `SKIP LOCKED` / `NOWAIT`; same precedence rule |
| `LockTupleMode` (L47–L58) | `LockTupleKeyShare`, `LockTupleShare`, `LockTupleNoKeyExclusive`, `LockTupleExclusive` | the AM boundary |

Both "ordering is important" comments are load-bearing: `applyLockingClause` resolves a doubly-marked RTE by `max()`, which is why a relation named in two locking clauses silently gets the stronger one.

### §1.2 Translation 1: `ROW_MARK_*` → `LockTupleMode` (`nodeLockRows.c` L161–L178)

A flat four-arm switch, plus an `elog(ERROR, "unsupported rowmark type")` default that is dead for locking rowmarks:

```c
case ROW_MARK_EXCLUSIVE:      lockmode = LockTupleExclusive;      break;
case ROW_MARK_NOKEYEXCLUSIVE: lockmode = LockTupleNoKeyExclusive; break;
case ROW_MARK_SHARE:          lockmode = LockTupleShare;          break;
case ROW_MARK_KEYSHARE:       lockmode = LockTupleKeyShare;       break;
```

### §1.3 Translation 2: `LockTupleMode` → a **table-level** lock mode (`heapam.c` L144–L171)

This is the one that matters, and it is a static struct literal, not an algorithm:

```c
static const struct { LOCKMODE hwlock; int lockstatus; int updstatus; }
  tupleLockExtraInfo[MaxLockTupleMode + 1] = {
    { AccessShareLock,    MultiXactStatusForKeyShare,     -1 },  /* KeyShare  */
    { RowShareLock,       MultiXactStatusForShare,        -1 },  /* Share     */
    { ExclusiveLock,      MultiXactStatusForNoKeyUpdate,  MultiXactStatusNoKeyUpdate },
    { AccessExclusiveLock,MultiXactStatusForUpdate,       MultiXactStatusUpdate }
  };
```

The two `-1`s are the comment's own explanation — *"KeyShare does not allow updating tuples"* — and they are why a `FOR KEY SHARE` locker can never become an updater inside a MultiXact.

`LOCKMODE_from_mxstatus(status)` (L176–L177) and `MultiXactStatusLock[]` (L224) route the MultiXact path through the **same** `hwlock` column. So:

> **There is no tuple-lock conflict matrix in PostgreSQL.** `README.tuplock`'s hand-drawn table is a *restatement*: the four tuple lock modes are mapped onto four of the eight ordinary heavyweight lock modes, and `DoLockModesConflict()` — the plain lock manager's conflict test, used unchanged for `LOCK TABLE` — answers every question. `test_lockmode_for_conflict` (L5427) and `DoesMultiXactIdConflict` (L5492 call site) do nothing but call it.

### §1.4 Measured: the two 4×4 matrices are the same matrix

Both measured on the running 16.15 with one holder session holding a lock for 4 s and a probe session using `NOWAIT` (an error means conflict). Fixture: `pg33(id int primary key, k int unique, v text)`, 1,000 rows, 6 blocks.

**Tuple level** — `SELECT ... FROM pg33 WHERE id=500 FOR <mode> [NOWAIT]`:

| holder \ probe | KEY SHARE | SHARE | NO KEY UPDATE | UPDATE |
|---|:--:|:--:|:--:|:--:|
| **KEY SHARE** | ok | ok | ok | **conflict** |
| **SHARE** | ok | ok | **conflict** | **conflict** |
| **NO KEY UPDATE** | ok | **conflict** | **conflict** | **conflict** |
| **UPDATE** | **conflict** | **conflict** | **conflict** | **conflict** |

**Table level** — `LOCK TABLE pg33 IN <mode> MODE [NOWAIT]`, restricted to the four modes `tupleLockExtraInfo` names:

| holder \ probe | ACCESS SHARE | ROW SHARE | EXCLUSIVE | ACCESS EXCLUSIVE |
|---|:--:|:--:|:--:|:--:|
| **ACCESS SHARE** | ok | ok | ok | **conflict** |
| **ROW SHARE** | ok | ok | **conflict** | **conflict** |
| **EXCLUSIVE** | ok | **conflict** | **conflict** | **conflict** |
| **ACCESS EXCLUSIVE** | **conflict** | **conflict** | **conflict** | **conflict** |

**Cell for cell identical, all sixteen.** Ten conflicts, six not. Two things follow that the README does not state:

1. **The matrix is symmetric, and `README.tuplock` only prints the lower triangle** — ten cells. The six it omits are not "unspecified"; they are the mirror, and all sixteen were measured.
2. The diagonal is informative on its own: **`KEY SHARE` and `SHARE` are the only self-compatible modes**, which is precisely the set that maps to a *shared* `hwlock` and therefore the set that can produce a MultiXact (§5.2).

```mermaid
flowchart TD
  SQL["SELECT &hellip; FOR KEY SHARE / SHARE / NO KEY UPDATE / UPDATE"]
  LCS["LockClauseStrength&nbsp;&nbsp;lockoptions.h L22&ndash;L27<br/>LCS_FORKEYSHARE &lt; LCS_FORSHARE &lt; LCS_FORNOKEYUPDATE &lt; LCS_FORUPDATE<br/>(duplicate RTE marks resolved by max)"]
  RM["ROW_MARK_KEYSHARE / SHARE / NOKEYEXCLUSIVE / EXCLUSIVE<br/>PlanRowMark.markType"]
  LTM["LockTupleMode&nbsp;&nbsp;lockoptions.h L47&ndash;L58<br/>nodeLockRows.c L161&ndash;L178 switch"]
  subgraph TBL["heapam.c L144&ndash;L171 &mdash; tupleLockExtraInfo[]"]
    direction TB
    HW["hwlock column:<br/>KeyShare &rarr; AccessShareLock<br/>Share &rarr; RowShareLock<br/>NoKeyExclusive &rarr; ExclusiveLock<br/>Exclusive &rarr; AccessExclusiveLock"]
    MX["lockstatus / updstatus columns<br/>&minus;1 for KeyShare and Share<br/>(&quot;does not allow updating tuples&quot;)"]
  end
  DLC{{"DoLockModesConflict()<br/>the ORDINARY lock manager matrix<br/>&mdash; same function LOCK TABLE uses"}}
  README[["README.tuplock conflict table<br/>a RESTATEMENT, lower triangle only"]]
  MXP["MultiXact member flags<br/>LOCKMODE_from_mxstatus() L176&ndash;L177<br/>MultiXactStatusLock[] L224"]
  SQL --> LCS --> RM --> LTM --> TBL
  HW --> DLC
  MX --> MXP
  MXP -- "same hwlock column" --> DLC
  DLC -. "measured equal, 16/16 cells &sect;1.4" .-> README
```

---

## §2 — `ExecLockRows`: one label, five ways out, and one `if` that changes everything

`nodeLockRows.c` is 405 lines and byte-equal at both tags. `ExecLockRows` (L37–L280) is the whole node.

### §2.1 Shape

```
lnext:                                        L58
  slot = ExecProcNode(outerPlan)              L59
  if (TupIsNull(slot)) { EvalPlanQualEnd; return NULL; }   L61-L66
  epq_needed = false                          L69
  foreach (aerm in node->lr_arowMarks)        L75       <-- one pass per locked relation
      markSlot = EvalPlanQualSlot(...); ExecClearTuple(markSlot)   L89-L90
      if (erm->rti != erm->prti) ... tableoid junk column ...      L93-L112
      datum = ExecGetJunkAttribute(slot, aerm->ctidAttNo, ...)     L117-L119
      if (relkind == RELKIND_FOREIGN_TABLE) ... RefetchForeignRow  L125-L156
      tid = *((ItemPointer) DatumGetPointer(datum))                L160
      switch (erm->markType) -> lockmode                           L161-L178
      lockflags = TUPLE_LOCK_FLAG_LOCK_UPDATE_IN_PROGRESS          L181
      if (!IsolationUsesXactSnapshot())
          lockflags |= TUPLE_LOCK_FLAG_FIND_LAST_VERSION           L182-L183
      test = table_tuple_lock(...)                                 L185-L189
      switch (test) { ... }                                        L191-L245
      erm->curCtid = tid                                           L251
  if (epq_needed) { EvalPlanQualBegin; EvalPlanQualSetSlot; EvalPlanQualNext }  L257-L277
  return slot                                 L280
```

Note what is **not** there: no buffer, no page, no visibility test, no expression evaluation. `LockRows` does not look at the heap at all — it reads a **junk `ctid` column** the planner added to its subplan's target list (`ExecBuildAuxRowMark`, `execMain.c` L2500, which builds the name `ctid%u` at L2511 and `elog`s if the planner failed to provide it) and hands that TID to the AM. The node is pure plumbing between a projection and a table AM call.

### §2.2 The seven `TM_Result` arms, and what each one does

`TM_Result` (`tableam.h` L71–L102) has seven values. `ExecLockRows` handles all seven; **four of them end the row.**

| arm | line | action | reachable here? |
|---|---:|---|---|
| `TM_WouldBlock` | L193–L195 | `goto lnext` — the `SKIP LOCKED` exit | yes, only with `LockWaitSkip` |
| `TM_SelfModified` | L197–L212 | `goto lnext` — **Halloween-problem guard** | yes |
| `TM_Ok` | L214–L222 | keep; **`if (tmfd.traversed) epq_needed = true;`** | the normal path |
| `TM_Updated` | L224–L231 | serialization failure if `IsolationUsesXactSnapshot()`, else `elog(ERROR, "unexpected ...")` | only under a transaction snapshot |
| `TM_Deleted` | L233–L239 | serialization failure under a transaction snapshot, else `goto lnext` | yes |
| `TM_Invisible` | L241–L243 | `elog(ERROR, "attempted to lock invisible tuple")` | should be unreachable |
| `TM_BeingModified` | — | falls to `default:` `elog(ERROR, "unrecognized ...")` | never returned by `tuple_lock` |

The `TM_SelfModified` comment is the most interesting code in the file, because it documents a deliberate *refusal*: fetching the updated version "would require changing `heap_update` and `heap_delete` to not complain about updating 'invisible' tuples, which seems pretty scary". So a row the current command already touched is treated **as if deleted**.

### §2.3 The one `if` (L182–L183)

```c
lockflags = TUPLE_LOCK_FLAG_LOCK_UPDATE_IN_PROGRESS;
if (!IsolationUsesXactSnapshot())
    lockflags |= TUPLE_LOCK_FLAG_FIND_LAST_VERSION;
```

`TUPLE_LOCK_FLAG_FIND_LAST_VERSION` is `(1 << 1)` (`tableam.h` L266). Withholding it is the *entire* difference between READ COMMITTED and REPEATABLE READ row locking:

- **with** the flag, `heapam_tuple_lock` follows the `t_ctid` chain to the newest version (§3), sets `tmfd->traversed`, and `ExecLockRows` runs EPQ (§4);
- **without** it, `heap_lock_tuple` returns `TM_Updated` immediately, L224–L231 fires, and the transaction aborts with `could not serialize access due to concurrent update`.

**Both branches were measured in §4.3, on the same race, and they differ by exactly this one bit.**

### §2.4 Five `goto lnext` statements, one indistinguishable symptom

L146 (FDW could not lock), L195 (`TM_WouldBlock`), L212 (`TM_SelfModified`), L239 (`TM_Deleted`), L275 (EPQ qual failed). All five drop the row **before** it reaches `return slot` at L280 — and therefore before `ExecProcNodeInstr` (lesson 32's §2) ever increments the node's row counter.

> **A `LockRows` node can report fewer `actual rows` than its child for five unrelated reasons, and `EXPLAIN ANALYZE` prints no line distinguishing them.** There is no `Rows Removed by EPQ Recheck`, no `Rows Skipped by SKIP LOCKED`. §4.4 measures two of the five producing a byte-identical plan output **3,600× apart in runtime**.

```mermaid
flowchart TD
  L["lnext: &nbsp;L58"]
  SUB["slot = ExecProcNode(outerPlan) &nbsp;L59"]
  NUL{"TupIsNull(slot)?"}
  DONE(["EvalPlanQualEnd(); return NULL &nbsp;L64&ndash;L65"])
  FE["epq_needed = false &nbsp;L69<br/>foreach aerm in lr_arowMarks &nbsp;L75"]
  JUNK["ExecGetJunkAttribute(slot, ctidAttNo) &nbsp;L117<br/>tid = *(ItemPointer) &nbsp;L160"]
  FDW{"relkind == FOREIGN_TABLE? &nbsp;L125"}
  RF["RefetchForeignRow() &nbsp;L138"]
  FL["lockflags = LOCK_UPDATE_IN_PROGRESS &nbsp;L181<br/>if (!IsolationUsesXactSnapshot())<br/>&nbsp;&nbsp;|= FIND_LAST_VERSION &nbsp;L182&ndash;L183"]
  TTL[["test = table_tuple_lock() &nbsp;L185"]]
  SW{"switch (test) &nbsp;L191"}
  OK["TM_Ok &nbsp;L214<br/>if (tmfd.traversed)<br/>&nbsp;&nbsp;epq_needed = true &nbsp;L220"]
  ERR1(["serialization failure<br/>TM_Updated L224 / TM_Deleted L233<br/>under a transaction snapshot"])
  ERR2(["elog ERROR &mdash; TM_Invisible L241<br/>default L243"])
  EPQ{"epq_needed? &nbsp;L257"}
  RUN["EvalPlanQualBegin L260<br/>EvalPlanQualSetSlot L266<br/>slot = EvalPlanQualNext L271"]
  QF{"TupIsNull(slot)? &nbsp;L272"}
  RET(["return slot &nbsp;L280"])
  L --> SUB --> NUL
  NUL -- yes --> DONE
  NUL -- no --> FE --> JUNK --> FDW
  FDW -- yes --> RF
  RF -- "markSlot null &rarr; goto lnext &sect;1 of 5 &nbsp;L146" --> L
  FDW -- no --> FL --> TTL --> SW
  SW -- TM_Ok --> OK
  SW -- "TM_WouldBlock &rarr; goto lnext &sect;2 of 5 &nbsp;L195" --> L
  SW -- "TM_SelfModified &rarr; goto lnext &sect;3 of 5 &nbsp;L212" --> L
  SW -- "TM_Deleted &rarr; goto lnext &sect;4 of 5 &nbsp;L239" --> L
  SW -- "xact snapshot" --> ERR1
  SW -- "TM_Invisible / default" --> ERR2
  OK --> EPQ
  EPQ -- no --> RET
  EPQ -- yes --> RUN --> QF
  QF -- "yes &rarr; goto lnext &sect;5 of 5 &nbsp;L275" --> L
  QF -- no --> RET
```

---

## §3 — `table_tuple_lock` and the `t_ctid` chain walk

### §3.1 The AM boundary (`tableam.h`, all below the one hunk, so exact at both tags)

- `TM_FailureData` (L146–L151) is the out-parameter. Its fields are `ctid`, `xmax`, `cmax` and — **the one this lesson turns on** — `bool traversed` (L151).
- The two flags: `TUPLE_LOCK_FLAG_LOCK_UPDATE_IN_PROGRESS` = `(1 << 0)` (L264), `TUPLE_LOCK_FLAG_FIND_LAST_VERSION` = `(1 << 1)` (L266).
- The vtable slot is `TM_Result (*tuple_lock)(...)` (L554); the inline wrapper `table_tuple_lock` (L1583) is a straight dispatch with no logic.
- Heap binds it at `heapam_handler.c` L2573: `.tuple_lock = heapam_tuple_lock`.

### §3.2 `heapam_tuple_lock` (`heapam_handler.c` L358–L571 — byte-equal at both tags)

The function is 213 lines and **the first 20 are the whole job**; the other 190 are the chain walk.

```c
follow_updates = (flags & TUPLE_LOCK_FLAG_LOCK_UPDATE_IN_PROGRESS) != 0;   /* L370 */
tmfd->traversed = false;                                                   /* L371 */
tuple_lock_retry:                                                          /* L375 */
    tuple->t_self = *tid;
    result = heap_lock_tuple(relation, tuple, cid, mode, wait_policy,
                             follow_updates, &buffer, tmfd);               /* L377 */
    if (result == TM_Updated && (flags & TUPLE_LOCK_FLAG_FIND_LAST_VERSION))  /* L380 */
```

Note the **two different flags doing two different jobs**: `LOCK_UPDATE_IN_PROGRESS` becomes `follow_updates`, which is passed *down* into `heap_lock_tuple` and governs whether it locks the rest of an in-progress update chain. `FIND_LAST_VERSION` is consumed *here*, at L380–L381, and governs whether this function walks the chain itself. `ExecLockRows` always sets the first and conditionally sets the second — so under REPEATABLE READ the heap still locks in-progress updaters, it simply refuses to move to a new version.

Inside the `FIND_LAST_VERSION` branch:

| step | line | detail |
|---|---:|---|
| release the buffer, compare TIDs | L385–L388 | `if (!ItemPointerEquals(&tmfd->ctid, &tuple->t_self))` at L388 — **equal means deleted, not updated**, and the `else` at L558–L561 returns `TM_Deleted` |
| follow one link | L394–L396 | `*tid = tmfd->ctid; priorXmax = tmfd->xmax;` |
| **record that it moved** | L399 | `tmfd->traversed = true;` — the only write to the field, and the only input to `epq_needed` |
| arm a dirty snapshot | L406 | `InitDirtySnapshot(SnapshotDirty)` — sees uncommitted rows, which is the point |
| partition escape hatch | L409–L412 | `ItemPointerIndicatesMovedPartitions(tid)` → `ERRCODE_T_R_SERIALIZATION_FAILURE`, *"tuple to be locked was already moved to another partition"*. **Row locking cannot cross a partition boundary. Ever.** |
| fetch | L415 | `heap_fetch(relation, &SnapshotDirty, tuple, &buffer, true)` |
| identity check | L427–L431 | if `xmin != priorXmax` the line pointer was recycled → `TM_Deleted` |
| corruption check | L435–L442 | a dirty `SnapshotDirty.xmin` → `ERRCODE_DATA_CORRUPTED`, *"t_xmin %u is uncommitted in tuple (%u,%u)"* |
| **the wait policy, again** | L448–L468 | `LockWaitBlock` → `XactLockTableWait(..., XLTW_FetchUpdated)` (L454); `LockWaitSkip` → `return TM_WouldBlock` (L461); `LockWaitError` → *"could not obtain lock on row in relation"* (L464) |
| Halloween guard | L486–L497 | `priorXmax` is ours **and** `HeapTupleHeaderGetCmin >= cid` → `TM_SelfModified` |
| retry | L504 | `goto tuple_lock_retry` — a live tuple, so lock *it* |
| end of chain | L542–L546 | `ItemPointerEquals(&tuple->t_self, &tuple->t_data->t_ctid)` → `TM_Deleted` |
| next link | L550–L552 | `*tid = tuple->t_data->t_ctid; priorXmax = HeapTupleHeaderGetUpdateXid(...)` |
| store | L568 | `ExecStorePinnedBufferHeapTuple(tuple, slot, buffer)` — **transfers the pin into the slot** |

**The wait policy is honoured in two separate places** — once in `heap_lock_tuple` for the tuple the scan produced, and again at L448–L468 for every version the walk meets. A `SKIP LOCKED` query can therefore give up at link 1 or at link 7, and the caller cannot tell which.

**And `ExecStorePinnedBufferHeapTuple` at L568 is why `LockRows` must hold a buffer-heap slot**: `markSlot` comes from `EvalPlanQualSlot` → `table_slot_create`, and the `Assert(TTS_IS_BUFFERTUPLE(slot))` at L373 is the contract. Lesson 32's §3.1 showed `table_slot_callbacks` (`tableam.c` L84) hands a *virtual* slot to any `RELKIND_PARTITIONED_TABLE` — which is the second, structural reason the partition escape hatch at L409 has to exist.

```mermaid
flowchart TD
  CALL["ExecLockRows L185<br/>table_tuple_lock(tid from junk ctid)"]
  RETRY["tuple_lock_retry: &nbsp;heapam_handler.c L375"]
  HLT[["heap_lock_tuple() &nbsp;L377<br/>heapam.c L4395 &nbsp;(16.15: L4378)"]]
  CHK{"result == TM_Updated<br/>&amp;&amp; FIND_LAST_VERSION? &nbsp;L380"}
  NOFLAG(["return TM_Updated<br/>&rarr; ExecLockRows L224<br/>&rarr; 40001 serialization failure"])
  CMP{"ItemPointerEquals(tmfd&minus;&gt;ctid,<br/>tuple&minus;&gt;t_self)? &nbsp;L388"}
  DEL(["return TM_Deleted &nbsp;L560"])
  TRAV["*tid = tmfd&minus;&gt;ctid &nbsp;L394<br/>priorXmax = tmfd&minus;&gt;xmax &nbsp;L396<br/><b>tmfd&minus;&gt;traversed = true</b> &nbsp;L399"]
  DIRTY["InitDirtySnapshot(SnapshotDirty) &nbsp;L406"]
  subgraph WALK["the chain walk &mdash; for (;;) L407&ndash;L556"]
    direction TB
    PART{"ItemPointerIndicatesMovedPartitions? &nbsp;L409"}
    FETCH{"heap_fetch(SnapshotDirty) &nbsp;L415"}
    XMIN{"xmin == priorXmax? &nbsp;L427"}
    XMAX{"TransactionIdIsValid(SnapshotDirty.xmax)? &nbsp;L448"}
    WAITP{"wait_policy &nbsp;L449&ndash;L468"}
    SELF{"priorXmax is ours &amp;&amp;<br/>cmin &gt;= cid? &nbsp;L486"}
    ENDC{"t_self == t_data&minus;&gt;t_ctid? &nbsp;L542"}
    NEXT["*tid = t_data&minus;&gt;t_ctid &nbsp;L550<br/>priorXmax = GetUpdateXid &nbsp;L552"]
  end
  PARTERR(["40001 &mdash; &quot;already moved to another partition&quot; &nbsp;L410&ndash;L412"])
  BLOCKW["XactLockTableWait(XLTW_FetchUpdated) &nbsp;L454"]
  WB(["return TM_WouldBlock &nbsp;L461"])
  LE(["ERROR 55P03 &mdash; could not obtain lock on row &nbsp;L464"])
  SM(["return TM_SelfModified &nbsp;L497"])
  STORE(["ExecStorePinnedBufferHeapTuple &nbsp;L568<br/>return result"])
  CALL --> RETRY --> HLT --> CHK
  CHK -- no --> STORE
  CHK -- "no, and TM_Updated" --> NOFLAG
  CHK -- yes --> CMP
  CMP -- "equal &rarr; deleted" --> DEL
  CMP -- "differs &rarr; updated" --> TRAV --> DIRTY --> PART
  PART -- yes --> PARTERR
  PART -- no --> FETCH
  FETCH -- "not found" --> ENDC
  FETCH -- found --> XMIN
  XMIN -- no --> DEL
  XMIN -- yes --> XMAX
  XMAX -- yes --> WAITP
  WAITP -- LockWaitBlock --> BLOCKW --> FETCH
  WAITP -- LockWaitSkip --> WB
  WAITP -- LockWaitError --> LE
  XMAX -- no --> SELF
  SELF -- yes --> SM
  SELF -- "no &mdash; live tuple" --> RETRY
  ENDC -- yes --> DEL
  ENDC -- no --> NEXT --> PART
```

---

## §4 — EvalPlanQual: a second executor, and a row that vanishes without a trace

### §4.1 What EPQ actually is

`executor/README` L350 opens the section *"EvalPlanQual (READ COMMITTED Update Checking)"*; L255 states the rule that produces it. The implementation is **a whole second executor**: `EvalPlanQualStart` (`execMain.c` L2920) calls `CreateExecutorState()` and builds a cut-down `ExecutorStart` over the *same* `Plan` tree with a *different* `EState`.

`EPQState` (`execnodes.h` L1173–L1234; 16.15 L1172–L1233) is thirteen fields. The three that carry the mechanism:

| field | line | role |
|---|---:|---|
| `epqParam` | L1177 | the `Param` id whose `chgParam` bit forces every scan node in the child tree to rescan |
| `relsubs_done` | L1222 | *"true if there is no EPQ tuple for this relation"* — set per RTI, consumed by the scan nodes |
| `relsubs_blocked` | L1231 | the **sticky** version: relations that must never return a tuple during this EPQ run |

`EvalPlanQualBegin` (L2853) is where the two interact, and the three lines are the clearest statement of the design:

```c
memcpy(epqstate->relsubs_done, epqstate->relsubs_blocked,
       rtsize * sizeof(bool));                                      /* reset, L2876 */
...
rcplanstate->chgParam = bms_add_member(rcplanstate->chgParam,
                                       epqstate->epqParam);         /* force rescan, L2908 */
```

So EPQ is not "re-run the qual". It is **re-run the entire plan subtree with exactly one row substituted for the target relation and every other locked relation blocked from producing anything**, then see whether a tuple comes out. `EvalPlanQualNext` (L2837) is four lines — a memory-context switch around a single `ExecProcNode(epqstate->recheckplanstate)`.

`EvalPlanQual` itself (L2570) brackets that with `ExecMaterializeSlot` (so the result survives the child plan's memory being reused) and then `relsubs_blocked[rti - 1] = true` on the way out, so a second call for a different target relation cannot accidentally re-read this one.

### §4.2 Two callers, two shapes

| caller | entry point | retry label | on EPQ returning NULL |
|---|---|---|---|
| `LockRows` | `EvalPlanQualNext` directly, L271 — `EvalPlanQualBegin`/`SetSlot` done by hand at L260/L266 | `lnext:` L58 | `goto lnext` L275 — **row silently dropped** |
| `ModifyTable` | `EvalPlanQual()` L1616 in `ExecDelete`, the `TM_Updated` arm | `redo_act:` 16.16 L2367 (16.15 L2359) in `ExecUpdate` | skips the delete/update and returns `epqslot` so the caller can re-derive the new tuple |

`ExecUpdate`'s `redo_act:` is the mirror of `lnext:` — same pattern, different consequence: `LockRows` abandons the row, `ModifyTable` re-computes the new tuple from the *newer* old tuple and tries again. That is why `UPDATE ... WHERE` under READ COMMITTED silently operates on rows your snapshot never saw.

### §4.3 Measured: 400 rows vanish, and one bit decides whether that is an error

Fixture `epq(id int primary key, status text, amt int)`, 1,000 rows all `status='open'`, `VACUUM (ANALYZE, FREEZE)`d. Session B at the named isolation level; session A updates 400 of them and holds, B issues its locking read, A commits.

```
B: begin isolation level read committed;
B: select count(*) from epq where status='open';        -- 1000   (snapshot taken)
A: begin; update epq set status='closed' where id <= 400;   -- not yet committed
B: explain (analyze, timing off, costs off)
     select id from epq where status='open' for update;  -- BLOCKS
A: commit;                                               -- B unblocks
```

**READ COMMITTED result:**

```
LockRows (actual rows=600 loops=1)
  ->  Seq Scan on epq (actual rows=1000 loops=1)
        Filter: (status = 'open'::text)
Execution Time: 1929.322 ms
```

and `select count(*) from (select id from epq where status='open' for update) s` returns **600**.

**REPEATABLE READ, identical script:**

```
ERROR:  could not serialize access due to concurrent update
```

| | READ COMMITTED | REPEATABLE READ |
|---|---|---|
| rows the scan produced | 1,000 | 1,000 |
| rows `LockRows` returned | **600** | — (aborted) |
| rows dropped | **400, silently** | — |
| `lockflags` | `LOCK_UPDATE_IN_PROGRESS \| FIND_LAST_VERSION` | `LOCK_UPDATE_IN_PROGRESS` |
| path taken | L380 branch → chain walk → `traversed` → L220 → L271 → **L275** | `heap_lock_tuple` → `TM_Updated` → **L224** |
| diff in source | **one `if`, `nodeLockRows.c` L182** | |

The 1,929 ms is almost entirely `XactLockTableWait`, and it is **charged to the node** — so a `LockRows` node's `actual time` includes arbitrary amounts of other transactions' latency.

> **The 400 appears nowhere.** Not as a counter, not as an `EXPLAIN` line, not in `pg_stat_*`. The only trace it leaves anywhere in PostgreSQL is the arithmetic difference between a `LockRows` node's `actual rows` and its child's.

### §4.4 Measured: `SKIP LOCKED` produces a byte-identical signature by a completely different route

Same table shape (`epq2`, 1,000 rows), holder locks `id <= 400` with `FOR UPDATE`, then:

| variant | rows | wall ms | exit used |
|---|---:|---:|---|
| `for update skip locked` | 600 | 29 | `TM_WouldBlock` → `goto lnext` **L195** |
| `for update nowait` | — | 27 | `ERROR: could not obtain lock on row in relation "epq2"` |
| `for key share skip locked` | 600 | 26 | L195 |
| `for no key update skip locked` | 600 | 27 | L195 |

```
LockRows (actual rows=600 loops=1)
  ->  Seq Scan on epq2 (actual rows=1000 loops=1)
        Filter: (status = 'open'::text)
Execution Time: 0.532 ms
```

**The plan output is identical to §4.3's, line for line — same 600, same 1,000 — and the two were produced by different `goto lnext` statements 80 lines apart, at 0.532 ms against 1,929.322 ms.** A 3,627× runtime difference with the same visible result shape. If you are debugging a `LockRows` node that is dropping rows, `EXPLAIN ANALYZE` will not tell you whether the cause is contention, skipping, self-modification, deletion, or a failed qual re-check; only the *timing* separates the blocking case from the rest.

---

## §5 — What a row lock costs, and what it leaves behind

### §5.1 Measured: every lock mode writes byte-identical WAL, and an UPDATE writes lock records nobody asked for

Method: `CHECKPOINT`, then `pg_current_wal_insert_lsn()` either side of the statement, then `pg_get_wal_records_info(L0, L1)` grouped by `record_type`. `pg_walinspect` separates `fpi_length` from `record_length`, so full-page images do not contaminate the per-record figure.

**500 rows locked, each of the four modes, on the 6-block `pg33`:**

| mode | `LOCK` records | Σ `record_length` | mean | Σ `fpi_length` |
|---|---:|---:|---:|---:|
| `FOR KEY SHARE` | 500 | 51,507 | 103.0 | 24,492 |
| `FOR SHARE` | 500 | 51,507 | 103.0 | 24,492 |
| `FOR NO KEY UPDATE` | 500 | 51,507 | 103.0 | 24,492 |
| `FOR UPDATE` | 500 | 51,507 | 103.0 | 24,492 |

**Identical to the byte in all four.** The record-length histogram explains the mean: **496 records at 54 bytes with `main_data_length = 8`**, plus four carrying an FPI (8,223 / 4,043 / 4,223 bytes). `xl_heap_lock` is `xmax` (4) + `offnum` (2) + `infobits_set` (1) + `flags` (1) = **8 bytes**; the lock *mode* travels in `infobits_set`, so it is free. The `description` column makes that visible directly:

```
xmax: 770, off: 101, infobits: [LOCK_ONLY, EXCL_LOCK, KEYS_UPDATED], flags: 0x00
```

**Re-locking and upgrading**, 100 rows:

| statement sequence | `LOCK` records | Σ record bytes net of FPI |
|---|---:|---:|
| one `FOR KEY SHARE` | 100 | 5,405 |
| **two** `FOR KEY SHARE` on the same rows, same xact | **100** | 5,405 |
| `FOR KEY SHARE` then `FOR UPDATE` on the same rows | **200** | 10,805 |
| plain `SELECT` (no locking clause) | **0** | the window contained no record at all |

So **re-locking in the same mode is free, and an upgrade costs a second full record — 54 bytes, exactly what the first one cost.** The second KEY SHARE finds its own xid already in `t_xmax` with the right infomask and writes nothing; the upgrade must change `infomask`/`infomask2` and therefore must be logged.

**And the finding that was not expected: `UPDATE` emits `XLOG_HEAP_LOCK` records of its own.**

| statement | `LOCK` | `UPDATE` | `UPDATE+INIT` | `HOT_UPDATE` |
|---|---:|---:|---:|---:|
| `update pg33c set v=v where id between 1 and 100` (fillfactor 100, clean rows) | **100** | 99 | 1 | 0 |
| `update pg33f set v=v where id between 1 and 100` (fillfactor 50, clean rows) | **0** | 0 | 0 | **100** |
| the same statement again on `pg33f` | **19** | 19 | 0 | **81** |

The arithmetic closes in all three rows: 99 + 1 = 100 non-HOT updates with 100 `LOCK` records; 100 HOT updates with none; 19 + 81 = 100 with exactly 19. The mechanism is in `heap_update`: at 16.16 L3637 (16.15 L3620),

```c
if (need_toast || newtupsize > pagefree)
```

— and inside that branch, at L3650, the comment *"We can reuse xl_heap_lock for this temporary modification"*, with the `XLogInsert(RM_HEAP_ID, XLOG_HEAP_LOCK)` at **L3715** (16.15 L3698). When the new version cannot go on the old version's page, `heap_update` must drop the content lock to find a new page, and it marks the old tuple as locked-by-us first so that a crash in the gap is recoverable.

> **The count of `XLOG_HEAP_LOCK` records in an `UPDATE`'s WAL is exactly its count of non-HOT updates.** It is a HOT-ratio oracle readable straight off the WAL stream, and it costs 54 bytes per missed HOT update on top of the new tuple itself. Nothing in `pg_stat_user_tables` separates "HOT update that fit" from "non-HOT update that needed a lock record first"; `n_tup_hot_upd` gives you the complement, but only per-table and only cumulatively.

### §5.2 Measured: the five states of `t_xmax`, and the field that holds two ID spaces

Single-row table `mx`, frozen, inspected with `pageinspect`'s `heap_page_items(get_raw_page('mx',0))` while lockers hold.

| state | `t_xmax` | `t_infomask` | IS_MULTI `0x1000` | LOCK_ONLY `0x0080` | KEYSHR `0x0010` | EXCL `0x0040` | KEYS_UPDATED (mask2 `0x2000`) |
|---|---:|---|:--:|:--:|:--:|:--:|:--:|
| after `VACUUM FREEZE` | 0 | `0x0B02` | — | — | — | — | — |
| one `FOR KEY SHARE` locker | **812** | `0x0392` | — | **set** | **set** | — | — |
| **two** `FOR KEY SHARE` lockers | **7** | `0x1392` | **set** | set | set | — | — |
| after both commit | **7** | `0x1392` | **set** | set | set | — | — |
| one `FOR UPDATE` locker | **814** | `0x03C2` | — | set | — | **set** | **set** |

Three things to take from the table:

1. **`t_xmax` went from 812 to 7 and then stayed there.** 7 is a `MultiXactId`, from a numbering space entirely disjoint from transaction ids, and here it is numerically *smaller* than the xids beside it. The only thing distinguishing the two interpretations of that 32-bit field is `HEAP_XMAX_IS_MULTI`. `README.tuplock` states this; the measurement is what makes it concrete that you cannot tell by looking at the value.
2. **`HEAP_XMAX_INVALID` (`0x0800`) is cleared the moment anything locks the row** — `0x0B02` → `0x0392` — so a locked row and a deleted row are indistinguishable without reading `HEAP_XMAX_LOCK_ONLY`.
3. **The multixact survives both lockers committing.** Row 4 is identical to row 3. A page read therefore tells you a multixact is referenced, never whether any of its members is still live; answering that requires resolving it against `pg_multixact`. This is the concrete reason `pg_class.relminmxid` exists and why MultiXact freezing is a separate obligation from xid freezing.
4. `FOR UPDATE` sets `HEAP_XMAX_EXCL_LOCK` **and** `HEAP_KEYS_UPDATED`; `FOR NO KEY UPDATE` sets only the former. That is `README.tuplock`'s note — *"`HEAP_XMAX_EXCL_LOCK` does not distinguish FOR NO KEY UPDATE from FOR UPDATE; this is implemented by the `HEAP_KEYS_UPDATED` bit"* — measured, and it is why the conflict matrix needs a bit in `t_infomask2` at all.

---

## Hands-On

Everything below runs against a stock cluster in well under a minute. `psql` as a superuser; `pageinspect` and `pg_walinspect` are needed for the last two.

**1. Reproduce the silent 400.** Two terminals.

```sql
-- setup (either session)
create table epq(id int primary key, status text);
insert into epq select g, 'open' from generate_series(1,1000) g;
vacuum (analyze, freeze) epq;

-- session B
begin isolation level read committed;
select count(*) from epq where status='open';          -- 1000; snapshot is now fixed

-- session A
begin; update epq set status='closed' where id <= 400;  -- do NOT commit

-- session B  (blocks)
explain (analyze, timing off, costs off)
  select id from epq where status='open' for update;

-- session A
commit;                                                 -- B unblocks
```

**What to look for:** `LockRows (actual rows=600)` directly above `Seq Scan on epq (actual rows=1000)`. **Nothing else in the output mentions 400.** Now re-run the whole thing with `begin isolation level repeatable read` in session B and watch the same race become `ERROR: could not serialize access due to concurrent update`. One `if` at `nodeLockRows.c` L182 is the difference.

**2. Prove the conflict matrix is the table-lock matrix.** With a holder session running `begin; select id from epq where id=1 for share; select pg_sleep(20);`, probe from a second session:

```sql
begin; select id from epq where id=1 for no key update nowait; rollback;  -- 55P03
begin; select id from epq where id=1 for key share      nowait; rollback;  -- succeeds
```

Then replace the holder with `begin; lock table epq in row share mode; select pg_sleep(20);` and probe with `lock table epq in exclusive mode nowait` and `lock table epq in access share mode nowait`. **What to look for:** the same two answers in the same order. `RowShare` is what `tupleLockExtraInfo[LockTupleShare].hwlock` is, and `DoLockModesConflict` does not know a tuple from a table.

**3. Count the WAL a lock costs, and catch an `UPDATE` writing lock records.**

```sql
create extension if not exists pg_walinspect;
checkpoint;
select pg_current_wal_insert_lsn() as l0 \gset
begin; select id from epq where id between 1 and 100 for key share; commit;
select pg_current_wal_insert_lsn() as l1 \gset
select record_type, count(*), sum(record_length), sum(fpi_length)
  from pg_get_wal_records_info(:'l0', :'l1') group by 1 order by 2 desc;
```

**What to look for:** `LOCK | 100 | ... `, and in a `record_length` histogram the overwhelming majority at **54 bytes**. Then swap the locking statement for `update epq set status=status where id between 1 and 100` on a `fillfactor=100` table and watch 100 `LOCK` records appear that no locking clause requested; repeat on a `with (fillfactor=50)` copy and watch them become 100 `HOT_UPDATE`s and **zero** `LOCK`s.

**4. Watch `t_xmax` change ID space.**

```sql
create extension if not exists pageinspect;
create table mx(id int primary key, v text);
insert into mx values (1,'a'); vacuum (analyze, freeze) mx;

select t_xmax, t_infomask::bit(16),
       (t_infomask & 4096) <> 0 as xmax_is_multi,
       (t_infomask &  128) <> 0 as lock_only,
       (t_infomask2 & 8192) <> 0 as keys_updated
  from heap_page_items(get_raw_page('mx',0)) where lp = 1;
```

Run that after each step: (a) baseline, (b) one session holding `for key share`, (c) a **second** session also holding `for key share`, (d) both committed, (e) one session holding `for update`. **What to look for:** at (c) `t_xmax` drops to a small number and `xmax_is_multi` flips — and at (d) **it stays that way**. At (e), `keys_updated` is the only bit separating `FOR UPDATE` from `FOR NO KEY UPDATE`.

**5. Find the five exits yourself.** `grep -n 'goto lnext' nodeLockRows.c` returns exactly five lines: 146, 195, 212, 239, 275. For each, work out which SQL you would have to write to reach it. Two of them (195 and 275) you have already produced above, with identical `EXPLAIN` output.

---

## Where This Breaks Down

- **Row locking cannot cross a partition.** `heapam_handler.c` L409–L412 raises `40001` *"tuple to be locked was already moved to another partition due to concurrent update"* and there is no recovery path. An `UPDATE` that moves a row between partitions is a `DELETE`+`INSERT`, which breaks the `t_ctid` chain by design — `ItemPointerIndicatesMovedPartitions` is a sentinel in the TID, not a forwarding address. Any `SELECT ... FOR UPDATE` on a partitioned table racing a partition-key update must be prepared to retry at the application level, at *every* isolation level.
- **The wait is unbounded and is billed to the node.** §4.3's `LockRows` node reports 1,929 ms, essentially all of it inside `XactLockTableWait`. There is no per-node lock-wait breakdown, so a plan that looks catastrophically slow and a plan that spent its life waiting on someone else's transaction are the same plan.
- **`LockRows` has no instrumentation of its own and five reasons to drop a row.** §4.4 shows two of them producing identical output. Adding a counter would cost nothing — `nodeLockRows.c` already has the control flow to attribute each drop — and its absence is this track's twenty-first missing-counter finding.
- **EPQ re-runs an arbitrarily large plan subtree, per row.** `EvalPlanQualStart` builds a second executor over the same `Plan`; for a `LockRows` over a deep join, every traversed row re-executes that join with one substituted tuple. The cost is invisible: it is attributed to neither the `LockRows` node nor its children, because the child `PlanState` tree is a *different* tree in a *different* `EState`.
- **An upgrade is not atomic with the original lock.** `FOR KEY SHARE` then `FOR UPDATE` is two WAL records and two separate visits (§5.1). `README.tuplock` documents the deadlock hazard this creates and the deliberate exception — skipping `LockTuple()` on an upgrade when the tuple is already multiply locked — which trades a deadlock for the starvation the two-level protocol existed to prevent.
- **Everything here is single-node, primary-only, uncontended beyond the two or three sessions each test uses**, `shared_buffers` 128 MB with every fixture resident, `work_mem` at its 4 MB default, `wal_level = replica`, `data_checksums` off, `wal_log_hints` off (all `source = default`, untouched by this run). The timings in §4.4 are psql round trips, not server-side.
- **Not read, and named rather than summarised:** `heap_lock_tuple` itself beyond its signature and its two `XLOG_HEAP_LOCK` sites — the 350-line body, `compute_new_xmax_infomask` (L5146), `heap_lock_updated_tuple` (L5518) and the MultiXact member walk at L7705–L7830 are **unread**; so are `multixact.c` entirely, `GetMultiXactIdMembers`, the `XLTW_*` wait-event taxonomy, `execCurrent.c` and `WHERE CURRENT OF`, `ROW_MARK_COPY` and the `wholerow` junk column path, `RefetchForeignRow` and all FDW locking, and `MERGE`'s own EPQ re-entry (`executor/README` L255). `execExpr.c`/`execExprInterp.c` remain wholly unread from lesson 32 and are still Part VII's largest hole.

---

## Further Study

- [`src/backend/access/heap/README.tuplock`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/heap/README.tuplock) — 12.6 KB, byte-equal at both tags, and the one document that explains the two-level protocol (`LockTuple()` → `XactLockTableWait()` → mark → `UnlockTuple()`), the upgrade exception, and the infomask bit patterns measured in §5.2. Its last two sections, on locking for in-place-updated catalogs and on torn reads of in-place-updated columns, are untouched by this lesson.
- [`heapam.c` L5146 `compute_new_xmax_infomask`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c) (16.15 L5129) — the function that decides, for every lock and every update, whether `t_xmax` stays an xid or becomes a MultiXactId. §5.2 measured its output; the decision itself is unread.
- [`heapam.c` L7705–L7830](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c) (16.15 L7688–L7813) — `DoesMultiXactIdConflict` and the member walk, which is where `LOCKMODE_from_mxstatus` is applied per member. The natural follow-on to §1.3.
- [`nodeModifyTable.c` `ExecUpdate` at 16.16 L1933 / `redo_act:` at L2367](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/executor/nodeModifyTable.c) (16.15 L1925 / L2359) — the other EPQ caller, with the opposite response to a failed re-check. §4.2 is only its shape.
- [PostgreSQL documentation, *Explicit Locking*](https://www.postgresql.org/docs/current/interactive/explicit-locking.html) — Table 13.3 is the row-level matrix measured in §1.4, and §13.3.1 is the table-level one. Reading them against each other is the fastest way to see §1.3's point from outside the source. *(Retrieved this run as a stored copy, 2026-12-19 17:45 UTC.)*
- [Hermitage](https://github.com/ept/hermitage) — Martin Kleppmann's hand-run anomaly suite. Its **P4 (lost update)** test is reproduced against the running 16.15 in today's [Daily Diff digest](daily-diff.md), where `FOR UPDATE` turns the anomaly off and §2.3's single `if` turns it into an abort instead.

## Next Steps

1. **Read `heap_lock_tuple` properly** (16.16 L4395 / 16.15 L4378, ~350 lines), now that the band table makes its line numbers citable. Specifically: how `follow_updates` is consumed, where `heap_acquire_tuplock` (L5097) is skipped per `README.tuplock`'s upgrade exception, and whether that skip is observable from SQL.
2. **Answer open item (1) with the tools this lesson built.** Lesson 32 failed twice to produce a wrong `ctid` from the two missing `c5c36ae6` `tts_tid` assignments. `ExecForceStoreHeapTuple`'s callers include `nodeModifyTable.c` (2) and `trigger.c` (10), and `table_tuple_lock` takes a TID that now demonstrably comes from a junk column — so a `BEFORE UPDATE` trigger over a `LockRows` plan is the shape to try. **This lesson did not attempt it and does not claim it.**
3. **Measure the EPQ re-execution cost directly.** Build a `LockRows` over a three-way join, force a high `traversed` rate, and compare `Execution Time` against the same plan with no contention. EPQ's cost is attributed to no node, so the only instrument is the total.
4. **Count MultiXact pressure.** `pg_get_multixact_members` plus `pg_class.relminmxid` against a workload of concurrent `FOR KEY SHARE` lockers would turn §5.2's row 4 (the multixact that outlives its members) into a freezing-obligation number.
5. **Carry the partition finding into lesson 35.** `ItemPointerIndicatesMovedPartitions` is a sentinel TID, i.e. a table-AM-level convention leaking into the executor. Lesson 35 (the table AM interface) should ask what a non-heap AM is obliged to do about it.

## Sources

Every link below was read this run: the source files with `get_file_contents` at a pinned commit, the two web pages with a fetch.

- [`src/backend/executor/nodeLockRows.c` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeLockRows.c) — byte-equal at both tags
- [`src/backend/access/heap/README.tuplock` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/heap/README.tuplock) — byte-equal at both tags
- [`src/backend/access/heap/heapam_handler.c` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/heap/heapam_handler.c) — byte-equal at both tags
- [`src/include/nodes/lockoptions.h` @ REL_16_15](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/nodes/lockoptions.h) — byte-equal at both tags
- [`src/include/access/tableam.h` @ REL_16_15](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/tableam.h) — one hunk at L1922, all citations below it
- [`src/backend/executor/execMain.c` @ REL_16_15](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/executor/execMain.c) — the 16.15 side of §0.2's band table
- [`src/backend/access/heap/heapam.c` @ REL_16_15](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c) — the 16.15 side of §0.3's band table
- [`src/backend/executor/nodeModifyTable.c` @ REL_16_15](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/executor/nodeModifyTable.c) — the 16.15 side of §0.4
- [PostgreSQL documentation, *Explicit Locking*](https://www.postgresql.org/docs/current/interactive/explicit-locking.html) — stored copy, retrieved 2026-12-19 17:45 UTC
- [Hermitage](https://github.com/ept/hermitage) — stored copy, retrieved 2026-10-20 01:53 UTC

Directory listings at both pinned commits (`src/backend/executor`, `src/backend/access/heap`) supplied every blob SHA and size in §0.1; the local tree is Ubuntu source package `postgresql-16 16.16-0ubuntu0.24.04.1`, and its `debian/patches/series` was audited per playbook volume 2, trap (54).

## Takeaways

- **There is no tuple-lock conflict matrix.** `tupleLockExtraInfo[].hwlock` (`heapam.c` L144–L171) maps the four tuple lock modes onto four ordinary table lock modes and `DoLockModesConflict()` answers everything. Measured both ways: the 4×4 tuple matrix and the 4×4 table-level submatrix are **identical in all sixteen cells**, and the documentation prints both tables without ever saying they are one table.
- **One `if` separates "silently drop 400 rows" from "abort the transaction."** `nodeLockRows.c` L182 withholds `TUPLE_LOCK_FLAG_FIND_LAST_VERSION` under a transaction snapshot. With the flag: chain walk, `traversed`, EPQ, 600 of 1,000 rows returned, no error. Without it: `TM_Updated`, `40001`. Same race, same fixture, same statement.
- **`FOR UPDATE` does not only lock — it changes which row version your statement sees.** The lock follows `t_ctid` to the newest committed version and re-runs the plan against *that*, so a locking read under READ COMMITTED returns rows its own snapshot never contained, and drops rows its own snapshot did contain.
- **A `LockRows` node has five ways to drop a row and no way to say which.** Two of them were measured producing byte-identical `EXPLAIN ANALYZE` output, 3,627× apart in runtime. The gap between a `LockRows` node's `actual rows` and its child's is the only trace any of the five leaves anywhere in PostgreSQL.
- **A row lock costs 54 bytes of WAL, and the mode is free.** All four modes write the same record; `main_data_length` is 8 bytes and the mode rides in `infobits_set`. Re-locking in the same mode writes nothing; upgrading writes a second 54-byte record.
- **An `UPDATE` writes one `XLOG_HEAP_LOCK` record per non-HOT update and none per HOT update** — 100/0/19 across three controlled fixtures, closing exactly against the `HOT_UPDATE` counts. That makes the WAL stream a HOT-ratio oracle, and it is 54 bytes of hidden cost per update that outgrew its page.
- **`t_xmax` holds values from two disjoint ID spaces and the multixact outlives its members.** A second shared locker turns 812 into 7; both lockers committing leaves it at 7. Nothing on the page says whether anyone still holds the lock.
- **Row locking cannot cross a partition, at any isolation level.** `heapam_handler.c` L409 raises `40001` with no recovery path, because a partition-key `UPDATE` breaks the `t_ctid` chain by construction.
