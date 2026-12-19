<!--
entry-meta
date: 2026-12-19
type: lesson
track: PostgreSQL
lesson: 32
category: Database Internals
title: The executor: the PlanState tree, ExecProcNode, and tuple slots
slug: postgres-executor-planstate-tuple-slots
-->

# The executor: the `PlanState` tree, `ExecProcNode`, and tuple slots

**2026-12-19 · PostgreSQL Track · Lesson 32 of 35**

## Where This Fits

- **Lesson 31** ended at `add_path` and `standard_join_search`: a `Path` is four estimates (`rows`, `startup_cost`, `total_cost`, `pathkeys`) and the planner's whole job is to pick the cheapest one. It owns `RelOptInfo`, `Path`, the five cost constants, the two interpolations and the GEQO cutover — none of that is re-taught here. See [`2026-12-18-postgres-planner-reloptinfo-path-cost-model`](../2026-12-18-postgres-planner-reloptinfo-path-cost-model/README.md).
- **This lesson** picks up *after* the plan is chosen: the read-only `Plan` tree is mirrored into a mutable `PlanState` tree, every node is reached through **one function pointer that rewrites itself twice**, and every tuple that crosses a node boundary does so inside a `TupleTableSlot` whose behaviour is a 13-entry vtable with deliberate `NULL` holes. It also settles the inherited `BitmapAnd`/`BitmapOr` and `tbm_union`/`tbm_intersect` item, whose home this was.
- **It sets up lesson 33** (`LockRows`, `table_tuple_lock`, EvalPlanQual), which is entirely about what a node does when the tuple in its slot turns out to be the wrong version — so the slot's identity fields, `tts_tid` above all, are the thing lesson 33 will be reaching for.

---

## §0 — Provenance, and one real drift finding

The rules from the track's run playbook, applied in order.

**Debian patch boundary audit — Part VII, re-run with the corrected one-liner (trap 54).** `debian/patches/series` has **14** entries, the glob-everything form reports **24** path lines for 23 real files — both sanity checks pass — and **none of the 24 touches `src/backend/executor/*`, `src/backend/nodes/tidbitmap.c`, `src/include/nodes/execnodes.h` or `src/include/executor/*`.** Lesson 31 closed this audit for Part VII; this run confirms it with the files this lesson actually cites. Clean.

**Source pin, unchanged.** `apt-cache policy postgresql-16` after `apt-get update`: `Installed: 16.15-0ubuntu0.24.04.1`, `Candidate: 16.16-0ubuntu0.24.04.1`. `psql -V` is `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`. The source tree is 16.16, the running binary is 16.15, so every cited file is blob-compared against **both** upstream tags: `REL_16_16 = c0534eb02de050ac1035ad7b3ad7c3f02980f153`, `REL_16_15 = 7d3e000c5961a544302072058a1184e9a588837b`.

### Blob status of every file cited below

| File | local (16.16) | REL_16_16 | REL_16_15 | verdict |
|---|---|---|---|---|
| `backend/executor/README` | `642d63be` | `642d63be` | `642d63be` | **equal** |
| `backend/executor/execProcnode.c` | `4d288bc8` | `4d288bc8` | `4d288bc8` | **equal** |
| `backend/executor/nodeSeqscan.c` | `4da0f28f` | `4da0f28f` | `4da0f28f` | **equal** |
| `backend/executor/nodeBitmapAnd.c` | `4c5eb2b2` | `4c5eb2b2` | `4c5eb2b2` | **equal** |
| `backend/executor/nodeBitmapOr.c` | `0bf8af96` | `0bf8af96` | `0bf8af96` | **equal** |
| `backend/executor/nodeBitmapIndexscan.c` | `83ec9ede` | `83ec9ede` | `83ec9ede` | **equal** |
| `backend/nodes/tidbitmap.c` | `29a18584` | `29a18584` | `29a18584` | **equal** |
| `backend/access/table/tableam.c` | `771438c8` | `771438c8` | `771438c8` | **equal** |
| `include/executor/tuptable.h` | `4210d6d8` | `4210d6d8` | `4210d6d8` | **equal** |
| `include/nodes/execnodes.h` | `35143f12` | `35143f12` | `74718fa2` | **differs** |
| `include/executor/executor.h` | `d0930f72` | `d0930f72` | `baef7e03` | **differs** |
| `backend/executor/execTuples.c` | `994cf3ca` | `994cf3ca` | `d76651d5` | **differs** |
| `backend/executor/execMain.c` | `6ba5fbd3` | `6ba5fbd3` | `6a60fb33` | **differs** |

Nine of thirteen are byte-equal at both tags: their 16.16 line numbers describe the running 16.15 binary exactly. The four that differ were recovered at REL\_16\_15 and diffed locally (blob-hash verified: `execnodes.h` 103,231 B → `74718fa2`; `execTuples.c` 63,452 B → `d76651d5`; `executor.h` 26,623 B → `baef7e03`), and the line maps are these:

| File | hunks | effect on the lines cited here |
|---|---:|---|
| `include/nodes/execnodes.h` | 2 | one added line at 16.16 L969 (`SubPlanState.hashtablestale`), one comment reflowed at L2218 (`MemoizeState.keyparamids`). **Every 16.16 line in L967–L2218 is one greater than the 16.15 line.** `PlanState` is 16.16 **L1034–L1126** = 16.15 **L1033–L1125**. |
| `include/executor/executor.h` | 3 | all three hunks are at L586 and below-the-fold. **L1–L585 are identical at both tags**, so the `ExecProcNode` inline at L272–L278 is cited as-is. |
| `backend/executor/execTuples.c` | 7 | cumulative offset is **+37** at the four ops tables: 16.16 L1063/L1083/L1100/L1117 = 16.15 L1026/L1046/L1063/L1080, confirmed by direct grep of both files. |
| `backend/executor/execMain.c` | — | not mapped. **`ExecutePlan` is cited by name only, with no line number.** |

### The drift finding: the running binary is missing two `tts_tid` assignments

`execTuples.c` changed in three commits between the tags, and two of them are security fixes that land in exactly this lesson's subject:

- [`0c8ffa1a`](https://github.com/postgres/postgres/commit/0c8ffa1ad2f44be4b058a3ec96d9cb0c71f2593f) — attribute versioning to prevent unsafe deforming, **CVE-2026-6460**, backpatched through 14. This is what adds the `HeapTupleHeaderIsVersionedDatum` / `heap_datum_check` guard inside `ExecForceStoreHeapTuple`.
- [`aa2d0aef`](https://github.com/postgres/postgres/commit/aa2d0aefec71eec88dbab334b42a5f83360c1df7) — overflow-aware tuple size arithmetic, **CVE-2026-120139**.
- [`c5c36ae6`](https://github.com/postgres/postgres/commit/c5c36ae6f4965a1e5cba9347c5292ebf0d7587f8) — *Fix missing `tts_tid` assignments in `ExecForceStoreHeapTuple()`*.

The third one is the interesting one here, because it is a two-line patch and the diff is unambiguous. `ExecForceStoreHeapTuple` clears the destination slot before storing, which invalidates `tts_tid`, and before `c5c36ae6` it only restored the TID on the `TTSOpsHeapTuple` path. The 16.16 tree adds `slot->tts_tid = tuple->t_self;` to the buffer-heap branch (16.16 L1527) and to the virtual branch (16.16 L1546). **The 16.15 binary this container runs does not have either line.** Its own commit message says the consequence is wrong query results and, if the affected tuple is then locked by `SELECT ... FOR UPDATE`, data corruption.

The reachable callers in the 16.16 tree are `nodeIndexscan.c` (1), `nodeAgg.c` (1), `nodeModifyTable.c` (2) and `trigger.c` (10) — overwhelmingly the BEFORE-trigger path that stores a trigger's returned tuple back into a slot.

**Honest limit: I did not reproduce a wrong `ctid` from SQL on this binary.** Two attempts failed — an `UPDATE ... RETURNING ctid` behind a `BEFORE UPDATE` trigger that rewrites `NEW` returned the correct `(0,6)`, matching the post-update `ctid`, because `RETURNING` for `UPDATE` projects from the post-update slot rather than the trigger's; and a partition-routed `INSERT ... RETURNING ctid` also returned the true TID. The missing assignments are a fact about the binary, established from the diff; whether an unprivileged SQL statement can observe them on 16.15 is **not** established here. That stays open.

Everything else in this run is measured on that binary as it stands: `wal_level = replica`, `data_checksums` off, `wal_log_hints` off, all at `source = default`, untouched.

---

## §1 — Two trees, one read-only

`backend/executor/README` L49–L59 states the design rule that everything else follows:

> During executor startup we build a parallel tree of identical structure containing executor state nodes … This arrangement allows the plan tree to be completely read-only so far as the executor is concerned: all data that is modified during execution is in the state tree. Read-only plan trees make life much simpler for plan caching and reuse.

So the planner's output is immutable and shareable across executions of a prepared statement, and *all* mutable per-execution state lives in the mirror. `PlanState` (`execnodes.h` L1034–L1126, 16.15 L1033–L1125) is the abstract superclass of that mirror, and it is worth reading as four groups:

| group | fields | what it is for |
|---|---|---|
| identity | `type`, `plan` (L1039), `state` (L1041) | back-pointer to the read-only `Plan`, and to the one `EState` (L719) shared by the whole tree |
| **dispatch** | `ExecProcNode` (L1046), `ExecProcNodeReal` (L1047) | two pointers of type `ExecProcNodeMtd` (L1025) — §2 |
| structure | `qual`, `lefttree` (L1065), `righttree`, `initPlan`, `subPlan`, `chgParam` (L1077) | the mirror's own links, plus the rescan trigger |
| **slots** | `ps_ResultTupleDesc`, `ps_ResultTupleSlot` (L1083), `ps_ExprContext`, `ps_ProjInfo`, `scandesc`, and the twelve `scanops`/`outerops`/`innerops`/`resultops` + `*fixed` + `*set` fields (L1113–L1125) | §3 |

Twelve of the ~30 fields of the common superclass are about **which kind of slot** flows through this node. That proportion is the lesson: in PostgreSQL's executor, the tuple representation is not an implementation detail of a node, it is part of the node's published interface, because expression compilation reads it.

`ExecProcNodeMtd` is the whole abstraction (`execnodes.h` L1025):

```c
typedef TupleTableSlot *(*ExecProcNodeMtd) (struct PlanState *pstate);
```

One pointer, one argument, one return value. Everything a node type adds — 42 of them — is reached through it.

### `ExecInitNode`: a 42-arm switch, then one line that matters

`ExecInitNode` (`execProcnode.c` L142) is a flat `switch (nodeTag(node))` with exactly **42 `case T_*` arms**, each calling `ExecInitXxx` and casting the result back to `PlanState *`. `ExecEndNode` (L557) is the mirror image, also exactly 42 arms. The recursion is not in `ExecInitNode` — each `ExecInitXxx` recurses into its own children, which is why the dispatch file carries the comment at L21 that it "used to be three files … now all combined into one file so that it is easier to keep the dispatch routines in sync when new nodes are added."

Each `ExecInitXxx` sets its own method directly. `nodeSeqscan.c` L140:

```c
scanstate->ss.ps.ExecProcNode = ExecSeqScan;
```

and then, after the switch, `ExecInitNode` L391 does the thing the whole mechanism turns on:

```c
ExecSetExecProcNode(result, result->ExecProcNode);
```

It reads back what the node just installed and hands it to `ExecSetExecProcNode` (L425), which **moves it sideways**:

```c
node->ExecProcNodeReal = function;
node->ExecProcNode = ExecProcNodeFirst;
```

The node's real method is now in `ExecProcNodeReal`, and the pointer everyone calls points at a wrapper. A node that swaps its own method mid-execution calls `ExecSetExecProcNode` rather than assigning, so the wrapper is reinstalled "without the node having to know how that works" (L419–L422).

---

## §2 — One pointer that rewrites itself twice

The call site is an inline function in `executor.h` L271–L278, identical at both tags:

```c
static inline TupleTableSlot *
ExecProcNode(PlanState *node)
{
    if (node->chgParam != NULL) /* something changed? */
        ExecReScan(node);       /* let ReScan handle this */

    return node->ExecProcNode(node);
}
```

Two things happen per call: a null check on `chgParam`, and one indirect call. That is the entire volcano interface. `ExecutePlan` (`execMain.c`, name only) drives the root with it and stops on `TupIsNull(slot)`, which is (`tuptable.h` L299–L300):

```c
#define TupIsNull(slot) \
    ((slot) == NULL || TTS_EMPTY(slot))
```

— end-of-stream is *either* a null pointer *or* a non-null slot with `TTS_FLAG_EMPTY` set, and every node must accept both.

The self-rewriting part is `ExecProcNodeFirst` (`execProcnode.c` L443):

```c
check_stack_depth();

if (node->instrument)
    node->ExecProcNode = ExecProcNodeInstr;
else
    node->ExecProcNode = node->ExecProcNodeReal;

return node->ExecProcNode(node);
```

The stack-depth check runs **once per node per execution**, on the first tuple, "because it turns out to not be cheap on some common architectures (eg. x86)" (L446–L450), relying on the assumption that a given node is always entered at roughly the same depth. `ExecInitNode` L155–L159 does its own `check_stack_depth()` for the initialization recursion, for the same reason.

```mermaid
flowchart TD
    subgraph init["ExecInitNode &mdash; once per node, at startup"]
        A["ExecInitSeqScan sets<br/>ps.ExecProcNode = ExecSeqScan"] --> B["ExecInitNode L391:<br/>ExecSetExecProcNode(result, result&minus;>ExecProcNode)"]
        B --> C["ExecProcNodeReal = ExecSeqScan<br/>ExecProcNode = ExecProcNodeFirst"]
    end
    C --> D{{"first ExecProcNode call"}}
    D --> E["ExecProcNodeFirst L443<br/>check_stack_depth()"]
    E --> F{"node&minus;>instrument set?"}
    F -->|"no (normal execution)"| G["ExecProcNode := ExecProcNodeReal"]
    F -->|"yes (EXPLAIN ANALYZE)"| H["ExecProcNode := ExecProcNodeInstr"]
    G --> I[("steady state: 1 indirect call per tuple")]
    H --> J[("steady state: InstrStartNode + call + InstrStopNode")]
    J -.->|"measured &rarr; &sect;2.1"| K["+6.1 ns/tuple counters<br/>+55.2 ns/tuple two clock reads"]
```

`ExecProcNodeInstr` (L474) is five lines:

```c
InstrStartNode(node->instrument);
result = node->ExecProcNodeReal(node);
InstrStopNode(node->instrument, TupIsNull(result) ? 0.0 : 1.0);
```

Note the `1.0`/`0.0`: the per-node row count that `EXPLAIN ANALYZE` prints is accumulated **one tuple at a time, from the wrapper**, not reported by the node. This matters in §4.

### §2.1 — Measuring what the wrapper costs

**Fixture.** `pg32_p`, 1,000,000 rows, 4,425 pages, `vacuum (analyze, freeze)`d, fully in `shared_buffers` (128 MB).

**Instrument.** The problem with measuring per-node overhead is adding pipeline nodes without adding work. `OFFSET 0` does not survive the planner — it is folded away and the plan collapses to `Aggregate → Seq Scan`. **`OFFSET (SELECT 0)` does survive**, because the offset is no longer a constant: each nesting level yields one `Limit` node that passes every tuple through unchanged, plus a one-row `InitPlan Result`. Depth *d* therefore gives *d* `Limit` nodes over the same 1,000,000 tuples.

```sql
-- depth 2
select count(*) from (
  select i, g from (
    select i, g from (select i, g from pg32_p offset (select 0)) s0
    offset (select 0)) s1) t;
```

Three execution modes, seven repetitions each, **minimum** reported (ms):

| Limits | plain (`\timing`) | `EXPLAIN (ANALYZE, TIMING OFF)` | `EXPLAIN (ANALYZE, TIMING ON)` |
|---:|---:|---:|---:|
| 2 | 51.422 | 65.576 | 241.234 |
| 4 | 55.963 | 80.560 | 363.943 |
| 6 | 59.624 | 96.553 | 487.732 |
| 8 | 67.537 | 116.868 | 611.390 |
| 10 | 76.493 | 139.554 | 761.451 |

Least squares in the number of `Limit` nodes, and because each node sees exactly 1,000,000 tuples, **1 ms of slope is 1 ns per tuple per node**:

| mode | slope (ms per Limit) | R² | per tuple per node |
|---|---:|---:|---|
| plain | 3.0858 | 0.9656 | **3.09 ns** |
| `TIMING OFF` | 9.2132 | 0.9917 | **9.21 ns** |
| `TIMING ON` | 64.3940 | 0.9983 | **64.39 ns** |

Decomposed:

- a bare pass-through node — one `chgParam` test, one indirect call through `ExecProcNodeReal`, one `ExecLimit` body, one slot handed up — costs **3.09 ns per tuple**;
- `InstrStartNode`/`InstrStopNode` with `INSTRUMENT_ROWS` only adds **6.13 ns per tuple per node**, twice the node's own cost;
- the two `INSTR_TIME_SET_CURRENT` clock reads that `TIMING ON` adds cost a further **55.18 ns per tuple per node**;
- so `EXPLAIN (ANALYZE, TIMING ON)` makes a pass-through node **20.9x** more expensive than it is in production.

R² rising monotonically with the size of the effect (0.966 → 0.992 → 0.998) is itself the check: the model is linear and the residual is fixed measurement noise, not a modelling error.

**The practical reading.** `EXPLAIN ANALYZE`'s own per-node numbers are produced by the thing that distorts them, and the distortion is proportional to *tuples × nodes*, not to runtime. A plan that moves ten million tuples through six nodes pays ~3.9 s of pure instrumentation at 64 ns, which is why a deep plan can show a wall-clock time several times its production time while each node's *relative* share stays roughly honest. `TIMING OFF` costs about a seventh of that and still gives exact row counts and loop counts — which is the whole of what §4's arithmetic needs.

---

## §3 — The slot is a vtable with deliberate holes

`TupleTableSlot` (`tuptable.h` L114–L131, byte-equal at both tags) is eleven fields:

| field | note |
|---|---|
| `tts_flags` | `TTS_FLAG_EMPTY` (L95), `TTS_FLAG_SHOULDFREE` (L99), `TTS_FLAG_SLOW` (L103), `TTS_FLAG_FIXED` (L107) |
| `tts_nvalid` | how many leading entries of `tts_values`/`tts_isnull` are valid — §3.2 |
| `tts_ops` | `const TupleTableSlotOps *const` — **the type of the slot is a pointer value**, and `TTS_IS_VIRTUAL` etc. (L227–L230) are literally pointer comparisons against the four globals |
| `tts_tupleDescriptor`, `tts_values`, `tts_isnull`, `tts_mcxt` | shape and storage |
| `tts_tid`, `tts_tableOid` | identity — §3.1 |

Five of those carry a `FIELDNO_TUPLETABLESLOT_*` define (L117, L119, L122, L124, L126) because the JIT'd expression code addresses them by offset.

`TupleTableSlotOps` (L134–L217) has **13 members**: `base_slot_size`, `init`, `release`, `clear`, `getsomeattrs`, `getsysattr`, `materialize`, `copyslot`, `get_heap_tuple`, `get_minimal_tuple`, `copy_heap_tuple`, `copy_minimal_tuple`. Two of those thirteen are documented as nullable: "If the slot can not 'own' a heap tuple, it should not implement this callback and should set it as NULL" (L182–L185), and the same for minimal tuples (L190–L193).

The four implementations are at `execTuples.c` L1063 / L1083 / L1100 / L1117 (16.15: L1026 / L1046 / L1063 / L1080), and the `NULL` pattern across them is not incidental:

| ops table | `get_heap_tuple` | `get_minimal_tuple` | `copy_heap_tuple` | `copy_minimal_tuple` |
|---|---|---|---|---|
| `TTSOpsVirtual` | **NULL** | **NULL** | yes | yes |
| `TTSOpsHeapTuple` | yes | **NULL** | yes | yes |
| `TTSOpsMinimalTuple` | **NULL** | yes | yes | yes |
| `TTSOpsBufferHeapTuple` | yes | **NULL** | yes | yes |

**No slot type owns both forms, and the virtual slot owns neither.** The two `copy_*` callbacks are mandatory everywhere, because copying is always possible — it just allocates. So `get_*` means "hand me the representation you already have, free", and `copy_*` means "build it, and you own the result". `ExecFetchSlotHeapTuple` (L1710) and `ExecFetchSlotMinimalTuple` (L1758) are the dispatchers that choose between them and tell the caller via `*shouldFree` which it got. That is the same shape as lesson 30's `amgettuple`/`amgetbitmap`: **a nullable function pointer encoding a capability, with the caller required to branch on it** — the second time this codebase has used exactly that pattern for exactly that purpose.

Which node gets which ops table is decided one layer down, in `tableam.c` `table_slot_callbacks` (L57–L88, byte-equal):

```c
if (relation->rd_tableam)
    tts_cb = relation->rd_tableam->slot_callbacks(relation);    /* heap -> TTSOpsBufferHeapTuple */
else if (relation->rd_rel->relkind == RELKIND_FOREIGN_TABLE)
    tts_cb = &TTSOpsHeapTuple;                                  /* L75 */
else
{
    Assert(relation->rd_rel->relkind == RELKIND_VIEW ||
           relation->rd_rel->relkind == RELKIND_PARTITIONED_TABLE);
    tts_cb = &TTSOpsVirtual;                                    /* L84 */
}
```

and `nodeSeqscan.c` L158–L160 joins the two layers:

```c
ExecInitScanTupleSlot(estate, &scanstate->ss,
                      RelationGetDescr(scanstate->ss.ss_currentRelation),
                      table_slot_callbacks(scanstate->ss.ss_currentRelation));
```

**A relation with no storage gets a virtual slot.** That single line at L84 is what §3.1 measures.

```mermaid
flowchart LR
    subgraph api["one call, four behaviours &mdash; tuptable.h L409"]
        S["slot_getsysattr(slot, attnum, isnull)"]
        S --> T{"attnum"}
        T -->|"&minus;1 tableoid (L412)"| FA[("return tts_tableOid<br/>no dispatch, never fails")]
        T -->|"&minus;2 ctid (L417)"| FB[("return &amp;tts_tid<br/>no dispatch, never fails")]
        T -->|"xmin / xmax / cmin / cmax"| V["tts_ops&minus;>getsysattr(...)"]
    end
    V --> W{"which ops table?"}
    W -->|"TTSOpsBufferHeapTuple L1123"| X["tts_buffer_heap_getsysattr L713<br/>&rarr; heap_getsysattr L728"]
    W -->|"TTSOpsHeapTuple L1089"| Y["tts_heap_getsysattr L345<br/>&rarr; heap_getsysattr L360"]
    W -->|"TTSOpsVirtual L1069"| Z["tts_virtual_getsysattr L140<br/>ereport ERROR 0A000"]
    W -->|"TTSOpsMinimalTuple L1106"| Z2["tts_minimal_getsysattr L528<br/>ereport ERROR 0A000"]
    Z --> E1["cannot retrieve a system column in this context"]
    Z2 --> E1
```

### §3.1 — The slot type is visible from SQL, and the oracle is `xmin`

`slot_getsysattr` (`tuptable.h` L402–L425) special-cases exactly two system attributes out of the base struct and delegates the rest:

```c
if (attnum == TableOidAttributeNumber)
{ *isnull = false; return ObjectIdGetDatum(slot->tts_tableOid); }
else if (attnum == SelfItemPointerAttributeNumber)
{ *isnull = false; return PointerGetDatum(&slot->tts_tid); }

/* Fetch the system attribute from the underlying tuple. */
return slot->tts_ops->getsysattr(slot, attnum, isnull);
```

`tts_virtual_getsysattr` (L140) and `tts_minimal_getsysattr` (L528) are both three lines of `ereport(ERROR, errcode(ERRCODE_FEATURE_NOT_SUPPORTED), errmsg("cannot retrieve a system column in this context"))`. So **asking for `xmin` is a probe for the slot's type that any user can issue**, while `ctid` and `tableoid` never dispatch and therefore never report anything.

Setup — two partitions of one partitioned table, one of which has a dropped column so its physical row type does not match the root's:

```sql
create table utrtest (a int, b text) partition by list (a);
create table utr1 (a int check (a in (1)), q text, b text);
create table utr2 (a int check (a in (2)), b text);
alter table utr1 drop column q;
alter table utrtest attach partition utr1 for values in (1);
alter table utrtest attach partition utr2 for values in (2);
```

| # | statement | result |
|---|---|---|
| A1 | `insert into utrtest values (2,'bar') returning ctid, tableoid::regclass, xmin;` | `ERROR: cannot retrieve a system column in this context` |
| A2 | `insert into utrtest values (1,'foo') returning ctid, tableoid::regclass, xmin;` | `(0,1) \| utr1 \| 748` |
| A3 | `insert into plain1 values (1,'x') returning ctid, tableoid::regclass, xmin;` | `(0,1) \| plain1 \| 750` |
| A5a | `insert into utrtest values (2,'bar') returning ctid, tableoid::regclass;` | `(0,2) \| utr2` |
| A5b | `insert into utrtest values (1,'foo2') returning ctid, tableoid::regclass;` | `(0,2) \| utr1` |

This is the right way round, and it is the opposite of the obvious guess. **The partition whose row type *matches* the root is the one that fails.** When the types match, the routed tuple is stored straight into the root `ResultRelInfo`'s slot, and `table_slot_callbacks` gave that slot `TTSOpsVirtual` because `utrtest` is a `RELKIND_PARTITIONED_TABLE` with no storage — so `xmin` hits the `ereport` at L140. When the types *differ*, the tuple has to detour through the partition's own slot for conversion, and that slot came from `heap`'s `slot_callbacks`, so `xmin` resolves through `tts_buffer_heap_getsysattr` → `heap_getsysattr`. **A dropped column makes `xmin` work.** The same asymmetry is pinned in the tree's own regression output, `src/test/regress/expected/update.out` L846 and L864, under the comment "This is only partially supported, as seen in the results."

A5a and A5b are the other half of the finding: `ctid` and `tableoid` come back from *both* partitions, because the fast path never consults `tts_ops`. **So the four system attributes split into two classes with opposite failure modes** — `xmin`/`xmax`/`cmin`/`cmax` fail loudly with SQLSTATE `0A000` when the slot cannot supply them, and `ctid`/`tableoid` cannot fail at all, which is precisely why §0's two missing `slot->tts_tid = tuple->t_self;` assignments are a *silent* bug on 16.15 rather than an error. The loud path is the safe one.

### §3.2 — Deforming is a prefix operation, and one NULL costs 34%

`tts_nvalid` is a count, not a bitmap: `getsomeattrs(slot, natts)` fills the *first* `natts` entries, so reading attribute 40 means deforming attributes 1 through 40. `slot_getsomeattrs_int` is at `execTuples.c` L1968.

**Fixtures.** Two tables of 2,000,000 rows, 40 fixed-width `int` columns each:

- `pg32_w` — all 40 `not null`, 46,512 pages. Every attribute offset is computable from `attcacheoff`.
- `pg32_wn` — identical except `c2 int` is nullable and **every row has NULL in `c2`**, 48,781 pages. One NULL in the row invalidates `attcacheoff` for everything after it, which is what `TTS_FLAG_SLOW` (L103) is saved state for.

Query: `select count(*) from <t> where c<n> = -1` — the predicate never matches, so the only work that varies with *n* is how deep the deform goes. Seq scan, `TIMING OFF`, five repetitions, minimum (ms):

| attribute | `pg32_w` | `pg32_wn` |
|---:|---:|---:|
| 1 | 82.194 | 88.755 |
| 5 | 90.247 | 91.134 |
| 10 | 106.464 | 99.268 |
| 15 | 120.380 | 122.216 |
| 20 | 118.936 | 127.502 |
| 25 | 128.186 | 141.592 |
| 30 | 135.435 | 146.252 |
| 35 | 141.550 | 159.796 |
| 40 | 146.041 | 167.559 |

Least squares in the attribute number:

| table | slope | R² | per attribute per row |
|---|---:|---:|---|
| `pg32_w` (no NULLs) | 1.6008 ms/attr | 0.9515 | **0.80 ns** |
| `pg32_wn` (NULL at `c2`) | 2.1455 ms/attr | 0.9824 | **1.07 ns** |

Reaching attribute 40 instead of attribute 1 costs **63.8 ms** on the fast path and **78.8 ms** on the slow path, for 2,000,000 rows. **The slow path is 1.34x the fast path, +0.27 ns per attribute per row.** For fixed-width columns that is a modest penalty — the walk is `att_addlength_pointer` arithmetic rather than a lookup — but it is a real, repeatable 34%, and it is paid on *every attribute after the first NULL in the row*, not just on the NULL.

**Two consequences that follow from the shape, not from the numbers.** Column order in `CREATE TABLE` is an execution-time decision, because a selective predicate on attribute 3 is cheaper to evaluate than the same predicate on attribute 38 — the planner's cost model, which §31 showed has `rows`, `startup_cost`, `total_cost` and `pathkeys` and nothing else, has no representation for this at all. And putting nullable columns early forces the slow path for the whole row.

---

## §4 — `MultiExecProcNode`: the four nodes that do not return tuples

Four node types break the `TupleTableSlot *` contract entirely. `MultiExecProcNode` (`execProcnode.c` L502–L541) is their dispatcher, and its switch has exactly four arms — `T_HashState`, `T_BitmapIndexScanState`, `T_BitmapAndState`, `T_BitmapOrState` — with `elog(ERROR, "unrecognized node type")` as the default. Its header comment (L492–L498) spells out the two differences from `ExecProcNode`: it returns `Node *` and the caller must check it got the expected kind, and **it does no `InstrStartNode`/`InstrStopNode` "mainly because it can't tell how many returned tuples to count"**, so "each per-node function must provide its own instrumentation support."

It keeps the `chgParam` test (L511–L512) and the `check_stack_depth()` (L506), so the rescan and recursion discipline is identical. Only the payload type changes.

This section settles the item the track has been carrying since lesson 30.

### §4.1 — The code: union lossifies, intersection rechecks

`MultiExecBitmapAnd` (`nodeBitmapAnd.c` L110–L167) is a plain fold:

```c
subresult = (TIDBitmap *) MultiExecProcNode(subnode);      /* L135 */
if (!subresult || !IsA(subresult, TIDBitmap))
    elog(ERROR, "unrecognized result from subplan");
if (result == NULL)
    result = subresult;        /* first subplan  -- L141 */
else
{
    tbm_intersect(result, subresult);                      /* L144 */
    tbm_free(subresult);
}
if (tbm_is_empty(result))                                  /* L155 */
    break;
```

Three structural facts fall straight out:

1. **The first child's bitmap becomes `a`, and `a` is the one that gets iterated.** `tbm_intersect` (`tidbitmap.c` L539) walks `a`'s pagetable and probes `b` for each entry, so the cost is O(entries in `a`) hash probes into `b`. The in-code comment at L158–L161 says `indxpath.c` orders the subplans by selectivity, which makes the smallest bitmap `a` — and therefore the loop short.
2. **`tbm_is_empty(result)` (L669) lets the fold abandon the remaining children.**
3. **`tbm_intersect` never calls `tbm_lossify`.** `tbm_union` does, at `tidbitmap.c` L530. The asymmetry is structural: a union can grow past `maxentries` and must shed detail; an intersection can only shrink.

So what happens when one side *is* already lossy? `tbm_intersect_page` (L588–L661) has three branches, and the middle one is the answer:

```c
else if (tbm_page_is_lossy(b, apage->blockno))
{
    /*
     * Some of the tuples in 'a' might not satisfy the quals for 'b', but
     * because the page 'b' is lossy, we don't know which ones.  Therefore
     * we mark 'a' as requiring rechecks, to indicate that at most those
     * tuples set in 'a' are matches.
     */
    apage->recheck = true;      /* L640 */
    return false;
}
```

**The page stays exact and acquires a recheck flag.** It is not lossified, not dropped, not narrowed — every bit `a` had for that page survives, and the Bitmap Heap Scan is told to re-evaluate the qual on each of them. The other two branches do refine: the exact/exact branch ANDs word by word and ORs the recheck flags (L650–L658), and the chunk branch (L600–L629) clears a lossy bit only when the page is absent from `b` altogether (L617).

`MultiExecBitmapOr` (`nodeBitmapOr.c` L111–L184) has a shortcut its sibling cannot have. For a `BitmapIndexScanState` child it allocates **one** bitmap with `tbm_create(work_mem * 1024L, ...)` (L146), assigns it to the child's `biss_result` (L151) and lets the child OR straight into it — "to avoid an explicit `tbm_union` step for each child" (L136–L139). `nodeBitmapIndexscan.c` L87–L90 is the other end of that handshake: if `biss_result` is set it uses that bitmap and resets the field, otherwise it `tbm_create`s its own at L95. **An OR over N index scans therefore peaks at one `work_mem`; an AND over N index scans peaks at N**, because each child allocates and fills its own before the fold can touch it.

### §4.2 — The measurement: same memory pressure, two opposite signatures

**Fixture.** `pg32_b`, 1,000,000 rows, 5,406 pages, three btree indexes:

```sql
create table pg32_b (i int not null, x int not null, y int not null, z int not null);
insert into pg32_b select g, g % 1000, (abs(hashint8(g)) % 1000)::int, g % 10
  from generate_series(1,1000000) g;
```

`y` is hash-derived so it is independent of `x` and `z`; `x` and `z` are both derived from `g` and are not. Ground truth, counted directly from `ctid`:

| predicate | TIDs | distinct blocks |
|---|---:|---:|
| `x = 5` | 1,000 | — |
| `y = 260` | 994 | 930 |
| `z = 5` | 100,000 | 5,406 (every page) |
| `x = 5 and y = 260` | 5 | 5 |
| `y = 260 and z = 5` | 126 | 125 |
| `y in (260,438,512)` | 2,961 | 2,280 |

**D1 — the fold is exact.** `select count(*) from pg32_b where x=5 and y=260`:

```
->  Bitmap Heap Scan on pg32_b (actual rows=5 loops=1)
      Heap Blocks: exact=5
      ->  BitmapAnd (actual rows=0 loops=1)
            ->  Bitmap Index Scan on pg32_b_x (actual rows=1000 loops=1)
            ->  Bitmap Index Scan on pg32_b_y (actual rows=994 loops=1)
```

1,000 ∩ 994 = **5 TIDs on exactly 5 blocks**, matching ground truth with no recheck line at all.

**D2 — `tbm_is_empty` is visible with no instrumentation.** `where x=5 and y=-1`:

```
->  BitmapAnd (actual rows=0 loops=1)
      ->  Bitmap Index Scan on pg32_b_y (actual rows=0 loops=1)
      ->  Bitmap Index Scan on pg32_b_x (never executed)
```

**`never executed`** is the `break` at `nodeBitmapAnd.c` L155, printed by `EXPLAIN`. Execution time 0.023 ms against 0.228 ms for the non-empty case.

**D3 — the planner declines the AND when the second index is unselective.** `where x=5 and y between 0 and 499` gave no `BitmapAnd` at all: one `Bitmap Index Scan on pg32_b_x`, then `Filter: ((y >= 0) AND (y <= 499))`, `Rows Removed by Filter: 492`. Building and intersecting a ~500,000-entry bitmap to discard 492 of 1,000 rows loses to filtering them in the heap scan.

**D4 — ordering by selectivity, confirmed.** `where y=260 and z=5`, with `enable_indexscan` off:

```
->  Bitmap Heap Scan on pg32_b (actual rows=126 loops=1)
      Heap Blocks: exact=125
      ->  BitmapAnd (actual rows=0 loops=1)
            ->  Bitmap Index Scan on pg32_b_y (actual rows=994 loops=1)
            ->  Bitmap Index Scan on pg32_b_z (actual rows=100000 loops=1)
```

126 TIDs on 125 blocks, exact. And `y` (994) is first, so `a` has ~930 entries probing a 5,406-entry `b` — **not** 5,406 probes into 930.

**D5 — the headline. Drop `work_mem` and the AND does not go lossy; it goes wrong-but-exact.** Same query, `max_parallel_workers_per_gather = 0`:

| `work_mem` | rows | `Heap Blocks` | `Rows Removed by Index Recheck` | exec (ms) |
|---|---:|---|---:|---:|
| 64 kB | 126 | `exact=822` | 749 | 6.471 |
| 128 kB | 126 | `exact=745` | 669 | 4.672 |
| 512 kB | 126 | `exact=125` | — | 3.639 |
| 4 MB | 126 | `exact=125` | — | 3.148 |

And the single-sided control at the same 64 kB, `select count(*) from pg32_b where z=5`:

```
Heap Blocks: exact=768 lossy=4638
```

768 + 4638 = **5,406**, the true block count — the `exact + lossy = pages` invariant from lessons 30 and 31, holding again.

So at 64 kB the `z` bitmap is 85% lossy, and the AND against it reports **`exact=822`, zero lossy pages, and 749 rows removed by recheck**. That is `tbm_intersect_page` L640 exactly: for the 4,638 pages where `b` is a chunk, `a`'s bits survive unrefined and the page is flagged; for the 768 pages where `b` is exact, the bitwise AND runs and 108 of `a`'s 930 pages drop out entirely (930 → 822). The heap scan then touches **822 blocks instead of 125, a 6.6x amplification**, and examines 126 + 749 = **875 rows instead of 126, 6.9x** — to return the same 126 rows. Correct answer, 1.8x the time, and **nothing in the plan says `lossy`.**

Compare the OR at the same memory, `where y=260 or y=438 or y=512`:

| `work_mem` | rows | `Heap Blocks` | `Rows Removed by Index Recheck` | exec (ms) |
|---|---:|---|---:|---:|
| 64 kB | 2,961 | `exact=714 lossy=1566` | 287,569 | 23.300 |
| 4 MB | 2,961 | `exact=2280` | — | 3.447 |

994 + 980 + 987 = **2,961** = `actual rows` exactly, and 714 + 1566 = **2,280** = the true block count exactly. **Same pressure, same table, opposite signature: the union lossifies and says so; the intersection rechecks and says nothing.** The OR pays 6.8x in time, the AND 1.8x.

```mermaid
flowchart TB
    subgraph band["BitmapAnd &mdash; tbm_intersect, nodeBitmapAnd.c L144"]
        A1[("child 1: y=260<br/>994 TIDs, 930 pages, exact")] --> AF{{"fold: a := child 1"}}
        A2[("child 2: z=5<br/>100,000 TIDs, 5,406 pages<br/>at 64 kB: 768 exact + 4,638 lossy")] --> AF
        AF --> AP["tbm_intersect_page L588<br/>b page lossy &rArr; apage&minus;>recheck = true (L640)<br/>b page exact &rArr; bitwise AND (L650)<br/>b page absent &rArr; delete a page"]
        AP --> AR[("result: exact=822, lossy=0<br/>749 rows rechecked<br/>6.6x the blocks, same 126 rows")]
    end
    subgraph bor["BitmapOr &mdash; tbm_union, nodeBitmapOr.c L170"]
        B0["L146: tbm_create(work_mem * 1024)<br/>ONE shared bitmap"] --> B1["children OR straight in<br/>via biss_result (L151)"]
        B1 --> BL["tbm_union L457<br/>over maxentries &rArr; tbm_lossify (L530)"]
        BL --> BR[("result: exact=714 lossy=1566<br/>287,569 rows rechecked")]
    end
    AF -.->|"tbm_is_empty &rArr; break (L155)<br/>&rarr; 'never executed'"| SKIP[["remaining children skipped"]]
```

### §4.3 — A twentieth reporting gap, admitted in the code

Every `BitmapAnd` and `BitmapOr` above prints `actual rows=0`. That is not an artefact of the queries. `nodeBitmapAnd.c` L164 and `nodeBitmapOr.c` L182 are both:

```c
InstrStopNode(node->ps.instrument, 0 /* XXX */ );
```

Their children do better — `nodeBitmapIndexscan.c` L105 accumulates `nTuples += (double) index_getbitmap(scandesc, tbm)` and L119 passes it to `InstrStopNode`, which is why `Bitmap Index Scan` reports 994 and 100,000 honestly. **So a `BitmapAnd` node can never report how many TIDs it produced, and the number it does report is a hard-coded zero with an `XXX` beside it.** The information is not unavailable — `result->nentries` and the per-page popcounts are sitting right there in the `TIDBitmap`. Unlike the nineteen gaps this track has collected, this one is signposted by its own author, which makes it the weakest of the twenty as a contribution and the clearest as a teaching example: the `MultiExecProcNode` contract returns `Node *`, so the generic wrapper cannot count, and nobody went back to fill in the per-node half.

---

## Hands-On

Everything below runs against a stock cluster. `psql` as a superuser; `pg32_*` fixtures rebuild in about 15 s.

**1. Watch the dispatch pointer rewrite itself.** You cannot read `ExecProcNode` from SQL, but you can see the branch it takes. Run the same query three ways and compare `Execution Time`:

```sql
create table pg32_p (i int not null, g int not null);
insert into pg32_p select g, g % 2000 from generate_series(1,1000000) g;
vacuum (analyze, freeze) pg32_p;

\timing on
select count(*) from (select i, g from (select i, g from pg32_p offset (select 0)) s0 offset (select 0)) t;
\timing off
explain (analyze, timing off, costs off) select count(*) from (select i, g from (select i, g from pg32_p offset (select 0)) s0 offset (select 0)) t;
explain (analyze, timing on,  costs off) select count(*) from (select i, g from (select i, g from pg32_p offset (select 0)) s0 offset (select 0)) t;
```

**What to look for.** Two `Limit` nodes in the plan — if you see none, you wrote `offset 0` instead of `offset (select 0)` and the planner folded them away. Then the three times should sit roughly at 1 : 1.3 : 4.7. Add two more nesting levels and re-run: the `TIMING ON` number should grow by about 130 ms per pair of `Limit`s and the plain one by about 6 ms. That ratio is `ExecProcNodeInstr` versus `ExecProcNodeReal`, measured without a debugger.

**2. Use `xmin` as a slot-type probe.** Build the two-partition fixture from §3.1 and run A1 through A5b. **What to look for:** `xmin` fails on `utr2` and succeeds on `utr1`, `ctid` and `tableoid` succeed on both, and the SQLSTATE of the failure is `0A000`. Then try it on a view:

```sql
create view v1 as select * from plain1;
select xmin from v1;        -- the view is inlined; xmin resolves to plain1's slot
```

and on a `MATERIALIZED` CTE, where the tuplestore hands back minimal tuples. Each place the error appears is a place `table_slot_callbacks` (`tableam.c` L84) or a tuplestore chose a slot type with no `getsysattr`.

**3. Make deforming cost visible.** Build `pg32_w` from §3.2 and sweep the attribute number:

```sql
\timing off
explain (analyze, timing off, costs off) select count(*) from pg32_w where c1  = -1;
explain (analyze, timing off, costs off) select count(*) from pg32_w where c40 = -1;
```

**What to look for:** `c40` is ~1.8x `c1` with identical plans, identical buffer counts and zero rows returned by either. The only thing that changed is how far `slot_getsomeattrs_int` had to walk. Then build `pg32_wn` with a NULL in `c2` and repeat — the slope should rise by about a third.

**4. Catch the AND's silent amplification.** This is the one worth keeping:

```sql
set enable_seqscan = off; set enable_indexscan = off;
set max_parallel_workers_per_gather = 0;
set work_mem = '4MB';
explain (analyze, buffers, costs off, timing off) select count(*) from pg32_b where y=260 and z=5;
set work_mem = '64kB';
explain (analyze, buffers, costs off, timing off) select count(*) from pg32_b where y=260 and z=5;
```

**What to look for:** the row count is 126 both times. `Heap Blocks` goes from `exact=125` to `exact=822` — **still the word `exact`, still no `lossy=` line** — and a `Rows Removed by Index Recheck: 749` appears. A recheck line on a fully exact bitmap, with every qual index-checkable, is the tell that an ancestor `tbm_intersect` hit `apage->recheck = true`. Now run the OR from §4.2 at the same 64 kB and note it reports `lossy=1566` openly. **`Rows Removed by Index Recheck` on an `exact`-only Bitmap Heap Scan is the only signal PostgreSQL gives that a `BitmapAnd` was starved of `work_mem`.**

**5. See `never executed`.** `select count(*) from pg32_b where x=5 and y=-1;` under `explain (analyze)`. One child reports `actual rows=0`, the other reports `never executed`. Swap the predicates so the empty one is second and watch the label move — or fail to, if the planner reorders by selectivity first.

---

## Where This Breaks Down

- **The per-tuple dispatch is irreducible at ~3 ns a node.** One `chgParam` test plus one indirect call through a function pointer the CPU's branch predictor cannot usefully speculate past, per tuple, per node. A six-node plan over ten million rows spends ~0.19 s in dispatch alone before any node does work. This is the cost of the volcano model, and it is why every modern analytical engine batches — see the Daily Diff companion for today, where Sirius pushes the entire plan onto a GPU in Arrow-shaped columnar batches and reports 8.3x over CPU DuckDB on TPC-H SF100.
- **`EXPLAIN ANALYZE` cannot measure itself out of the picture.** At `TIMING ON` the instrument costs 20.9x the node, scaling with *tuples × nodes*, so the deeper and wider the plan the more the profile exaggerates. `TIMING OFF` cuts it to ~3x and keeps exact row and loop counts, which is enough for every arithmetic check in §4. There is no mode that gives per-node timings at production cost.
- **`tts_nvalid` has no way to express "attribute 38 only".** Reading one late column deforms every earlier one. For a 40-column table that is 39 wasted `att_addlength` steps per row, and the planner's four-field `Path` has nowhere to record that a predicate's column position matters.
- **The `getsysattr` hole is a genuine capability gap, not a bug.** A minimal tuple has no header, a virtual tuple has no tuple at all, so `xmin` cannot be answered. But the failure surfaces as a runtime `ERROR` on a statement the parser accepted, and whether a given query reaches a virtual slot depends on partition row-type matching — which is why `update.out` describes the behaviour as "only partially supported" rather than specified.
- **`ctid` and `tableoid` cannot report failure, by construction.** The fast path in `slot_getsysattr` L412–L420 reads two base-struct fields and returns them. If a code path forgot to populate `tts_tid` — as `ExecForceStoreHeapTuple` did on two of its three branches until [`c5c36ae6`](https://github.com/postgres/postgres/commit/c5c36ae6f4965a1e5cba9347c5292ebf0d7587f8), and still does on the 16.15 binary this ran on — the result is a plausible-looking wrong TID, not an error. The loud attributes are the trustworthy ones.
- **`tbm_intersect` is the one bitmap operation `work_mem` silently degrades.** Lesson 30 established that `maxentries = work_mem_bytes / 64` and lesson 31 confirmed it from the planner side; neither reaches this. The planner prices the *children's* bitmaps and the heap fetch, and `compute_bitmap_pages` models lossification for a single bitmap. It has no term for "child 2 was lossy, so child 1's pages survived unrefined", and §4.2 measures that as a 6.6x block amplification the plan reports as `exact`.
- **`BitmapAnd` peaks at N × `work_mem`, and nothing warns you.** `BitmapOr` was given a shared-bitmap shortcut (`nodeBitmapOr.c` L146–L151) and `BitmapAnd` cannot have one, because intersection is not incremental. A five-way AND at `work_mem = 256MB` can ask for 1.25 GB.
- **Unread, and named so no later lesson assumes otherwise.** `execExpr.c` and `execExprInterp.c` — expression compilation and the `ExprEvalStep` interpreter — are untouched, which means `ExecQual`, `ExecProject` and the `ExprState` half of `backend/executor/README` L81–L130 are unread. So is `ExecScan` itself, `execUtils.c`, `nodeBitmapHeapscan.c`'s prefetch machinery (still unread after three lessons), `tbm_lossify`'s victim choice, JIT, and all 39 of the other `nodeXxx.c` files. `execMain.c` differs across the tags and was not mapped, so `ExecutePlan` and `InitPlan` are cited by name only.

---

## Further Study

- [`src/backend/executor/README` at REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/README) — L47–L79 is the two-tree rule, L81–L130 the `ExprState` half this lesson did not read, L284–L314 the control-flow sketch.
- [`include/executor/tuptable.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/executor/tuptable.h) — read L28–L108 as a design document; the comments on slot ownership are better than any prose summary.
- [`c5c36ae6`](https://github.com/postgres/postgres/commit/c5c36ae6f4965a1e5cba9347c5292ebf0d7587f8) — the `tts_tid` fix, two lines and a precise commit message about why a cleared slot loses its identity.
- [`0c8ffa1a`](https://github.com/postgres/postgres/commit/0c8ffa1ad2f44be4b058a3ec96d9cb0c71f2593f) — CVE-2026-6460's attribute versioning, which is the largest change to `execTuples.c` in the 16.x series and a case study in back-patchable safety layers.

---

## Next Steps

1. **Lesson 33 — row locking in the executor.** `LockRows`, `table_tuple_lock`, EvalPlanQual re-checks. It starts from `tts_tid`, which §3.1 and §0 have just shown is both the one identity field that cannot report failure and the one the running binary sometimes fails to set.
2. **Lesson 34 — parallel query.** It already owns the parallel vacuum path. `nodeBitmapOr.c` L147's `isshared` / `es_query_dsa` branch and `nodeBitmapIndexscan.c`'s parallel-scan trio are the bitmap side of the same question, and `BitmapAnd`'s N × `work_mem` peak becomes N × workers × `work_mem`.
3. **Lesson 35 — the table AM interface.** `table_slot_callbacks` (`tableam.c` L57) is the first line of it, and §3 has already established what a slot type must supply and what it may leave `NULL`.
4. **Open, unowned: can a 16.15 binary be made to return a wrong `ctid`?** §0 failed twice. The trigger-path callers in `trigger.c` are the place to look, specifically a BEFORE trigger whose returned tuple is projected by `RETURNING` without an intervening re-fetch.
5. **Open, unowned: does `BitmapAnd` peak at N × `work_mem` in practice?** §4.1 argues it from the code. Measuring it needs per-backend memory accounting that `EXPLAIN` does not expose.

---

## Sources

Code read this run with `mcp__github__get_file_contents` at the pinned tags, or locally from `apt-get source postgresql-16` (16.16-0ubuntu0.24.04.1) with every file blob-verified against both tags as tabulated in §0:

- [`src/backend/executor/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/README)
- [`src/backend/executor/execProcnode.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execProcnode.c)
- [`src/backend/executor/execTuples.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execTuples.c)
- [`src/backend/executor/nodeSeqscan.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeSeqscan.c)
- [`src/backend/executor/nodeBitmapAnd.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeBitmapAnd.c)
- [`src/backend/executor/nodeBitmapOr.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeBitmapOr.c)
- [`src/backend/executor/nodeBitmapIndexscan.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeBitmapIndexscan.c)
- [`src/backend/nodes/tidbitmap.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/nodes/tidbitmap.c)
- [`src/backend/access/table/tableam.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/table/tableam.c)
- [`src/include/nodes/execnodes.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/nodes/execnodes.h) (differs at REL_16_15; line map in §0)
- [`src/include/executor/executor.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/executor/executor.h) (differs at REL_16_15; L1–L585 identical)
- [`src/include/executor/tuptable.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/executor/tuptable.h)

Commits read this run with `mcp__github__list_commits` / the tag diffs:

- [`c5c36ae6` — Fix missing `tts_tid` assignments in `ExecForceStoreHeapTuple()`](https://github.com/postgres/postgres/commit/c5c36ae6f4965a1e5cba9347c5292ebf0d7587f8)
- [`0c8ffa1a` — Introduce attribute versioning to prevent unsafe deforming (CVE-2026-6460)](https://github.com/postgres/postgres/commit/0c8ffa1ad2f44be4b058a3ec96d9cb0c71f2593f)
- [`aa2d0aef` — Protect against miscalculation of tuple sizes via int32 overflow (CVE-2026-120139)](https://github.com/postgres/postgres/commit/aa2d0aefec71eec88dbab334b42a5f83360c1df7)
- [`06e46b65` — Fix reuse of stale hash tables by duplicated hashed SubPlans](https://github.com/postgres/postgres/commit/06e46b6514a8994d4ebf9e39f57203151d4f0a77)
- [`b5ad785b` — Fix wrong results from Memoize with a Param inside a cache key](https://github.com/postgres/postgres/commit/b5ad785beb71f2c8581915648826aebc9839f946)
- [`eb13f3d2` — Update obsolete comments in ResultRelInfo struct](https://github.com/postgres/postgres/commit/eb13f3d2e05cc03e41058c1cfbe9749a79612cc9) (the newest `execnodes.h` commit at REL_16_15)
- [`0bb484a7`](https://github.com/postgres/postgres/commit/0bb484a7ec5cf7d73baaa7d0cf95f086b7188b3d) (the newest `execTuples.c` commit at REL_16_15)

Every measurement in §2.1, §3.1, §3.2 and §4.2 was taken this run on the container's own 16.15 cluster (2 vCPU / 8 GB, `shared_buffers = 128 MB`), single backend, primary only, uncontended, working set resident.

---

## Takeaways

- **The plan tree is read-only and the state tree is where everything mutable lives.** That one rule is what makes plan caching tractable, and it is why `PlanState` carries `plan` as a back-pointer rather than copying anything out of it.
- **A node is reached through a function pointer that rewrites itself twice** — `ExecInitXxx` installs the real method, `ExecSetExecProcNode` displaces it into `ExecProcNodeReal` and substitutes `ExecProcNodeFirst`, and the first tuple decides between `ExecProcNodeInstr` and the real method for good. The stack-depth check is paid once per node, not once per tuple, deliberately.
- **Measured: a pass-through node costs 3.09 ns per tuple; `EXPLAIN ANALYZE` with timing makes it 64.39 ns, 20.9x.** Counters alone are 9.21 ns. The overhead scales with *tuples × nodes* and R² rises to 0.998, so the model is exactly linear and `TIMING OFF` is the right instrument for anything that needs counts rather than times.
- **The slot's type is a pointer value, and two of its thirteen methods are deliberately `NULL`.** No slot type owns both a heap tuple and a minimal tuple; the virtual slot owns neither. It is the same nullable-function-pointer-as-capability pattern as lesson 30's `amgettuple`/`amgetbitmap`.
- **`xmin` is a slot-type oracle any user can issue, and `ctid` is not.** `slot_getsysattr` answers `tableoid` and `ctid` from base-struct fields with no dispatch, and delegates the rest to an ops table where two of four implementations are an unconditional `ERROR`. A dropped column in a partition is enough to flip which behaviour you get — and the loud path is the one you can trust, which is why the 16.15 binary's two missing `tts_tid` assignments are a silent wrong answer rather than an error.
- **Deforming is a prefix operation: 0.80 ns per attribute per row, 1.07 ns once a NULL invalidates `attcacheoff`, a measured 1.34x.** Column order is an execution-time decision the cost model has no field for.
- **`MultiExecProcNode` is the four-node exception that returns `Node *`, and its nodes must instrument themselves — so `BitmapAnd` reports a hard-coded `actual rows=0` with an `XXX` next to it.**
- **Union lossifies and admits it; intersection rechecks and does not.** `tbm_intersect` never calls `tbm_lossify`; it sets `apage->recheck = true` and keeps the page exact. Starved of `work_mem`, the same AND touches 822 blocks instead of 125 and examines 875 rows instead of 126 to return the same 126 — reported as `exact`, with a `Rows Removed by Index Recheck` line as the only tell.
