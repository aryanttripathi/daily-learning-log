<!--
entry-meta
date: 2026-12-23
type: capstone
track: PostgreSQL
lesson: —
category: Database Internals
title: PostgreSQL capstone — the whole engine, and the four debts
slug: postgres-capstone
-->

# PostgreSQL capstone — the whole engine, and the four debts

**2026-12-23 · PostgreSQL Track · Capstone · 35 lessons, 2026-10-20 to 2026-12-22**

## Where This Fits

- **What the track established.** Thirty-five lessons, in seven parts, from `base/<dboid>/<relfilenode>` up to `TableAmRoutine`. Lessons 01–10 shipped 2026-10-20 to 2026-10-29; the track paused 29 days for JanusGraph; lessons 11–35 then ran one per day to [**35, the table AM interface**](../2026-12-22-postgres-table-am-interface/README.md), on 2026-12-22. Nothing was skipped and nothing was backfilled.
- **What this document adds.** Three things, in descending order of novelty. (1) It pays the track's largest outstanding debt — `execExpr.c` and `execExprInterp.c`, named by four consecutive lessons and read by none — with a real read at the pinned commit. (2) It assembles the seven parts into one picture, which is the only place the layer *boundaries* can be compared against each other. (3) It settles, in writing, every item the track left owing: what is paid, what is formally abandoned, and what is blocked on a human.
- **What it sets up.** Nothing in PostgreSQL. The subject closes here and `TRACK.md` opens a new one: **RocksDB**, pinned at `v11.14.0`. The pairing is deliberate — this track spent thirty-five days on an engine whose unit of storage is a *mutable page addressed by block number*, and the next one spends its days on an engine whose unit of storage is an *immutable file addressed by key range*. Almost every tradeoff below inverts.

---

## §1 — The engine in one pass

The useful way to assemble PostgreSQL is not by module but by following one statement down and the bytes back up. Seven layers, and the thing worth noticing is that **each boundary is a different *kind* of abstraction**, with a different enforcement mechanism and a different failure mode.

| # | Layer | The abstraction | What enforces it | Lessons |
|---|---|---|---|---|
| 1 | Planner | `Path`: four numbers (startup, total, rows, width) | Nothing — a cost is a float, invertible from outside | 31 |
| 2 | Executor nodes | `PlanState` + one function pointer (`ExecProcNode`) | A 42-arm switch in `ExecInitNode`; no vtable at all | 32, 33, 34 |
| 3 | Expressions | `ExprState->steps[]`, a flat array of 64-byte instructions | An `EEOP_DONE` sentinel and a `StaticAssertDecl` | **this document** |
| 4 | Tuple slots | `TupleTableSlotOps`, a 9-slot vtable | Real function pointers, checked at init | 32 |
| 5 | Table AM | `TableAmRoutine`, a 45-slot vtable | 39 `Assert()`s that compile to nothing | 35 |
| 6 | Buffers / storage | `BufferDesc`, pins, content locks, `smgr`/`md.c` | Reference counts and LWLocks, genuinely enforced | 08, 09, 10 |
| 7 | Durability | WAL records, page LSNs, checkpoints | One comparison: `lsn <= PageGetLSN(page)` | 21–27 |

**Read the "what enforces it" column downward and the engine's character shows up.** The abstractions at the top are *conventions* — a `Path` is four numbers and nothing stops you writing a fifth one nowhere; `ExecProcNode` is a pointer the executor rewrites twice at startup. The abstractions in the middle are *vtables with deliberate holes* — `amgettuple` and `amgetbitmap` are both nullable (30), 37 of `TableAmRoutine`'s 45 slots are "mandatory" only in the sense that a disabled assertion says so (35). The abstractions at the bottom are the only ones the machine itself will not let you violate: a pin is a counter, a content lock is an LWLock, and a page's LSN is compared on every redo. **The engine is strict exactly where corruption is unrecoverable and loose everywhere else**, and lesson 35's segfault — `CREATE TABLE` and `INSERT` accepted, then signal 11 and 1.86 s of redo on the first `SELECT` — is what the loose half costs when someone takes the contract at its word.

### 1.1 Down: from SQL text to a block number

1. **Parse → rewrite → plan.** The planner builds `RelOptInfo` per relation and ranks `Path`s by `startup_cost + total_cost`, searching the **equivalence-class closure of the query rather than the query** (31). Two facts from that lesson stay load-bearing for everything below: the cost model is closed-form arithmetic recoverable from outside (nine predictions, residual ≤ 0.003), and the *statistic* feeding it can be the wrong summary — `pg_stats.correlation` being a global Pearson coefficient, a table clustered into ~500 short runs reports −0.004631 and is charged 6,950 random fetches when it touches 598.
2. **`ExecInitNode`** walks the `Plan` tree and builds the mirror `PlanState` tree (32). Per node it also compiles **expressions**: the qual, the target list, join clauses, aggregate transitions. That compilation is §2 and is the part this track never read.
3. **Per tuple**, `ExecProcNode` calls the node's method. A scan node asks the **table AM** for the next tuple; the AM asks the **buffer manager** for a block; `smgr`/`md.c` maps `(relfilenode, fork, blocknum)` onto a segment file and an offset (08).
4. **The page** hands back a line pointer, the line pointer an offset, and `HeapTupleHeaderData` the `t_xmin`/`t_xmax`/`t_infomask` that `HeapTupleSatisfiesMVCC` needs (02, 03, 14).

### 1.2 Up: from bytes to a result row

The return path is where the layering actually earns its keep, because **the deform step is the only place the physical format meets the logical one**, and everything above it is type-agnostic:

- The AM stores a `HeapTuple` into a `TupleTableSlot` (35). The slot is still *physical* at that moment: `tts_nvalid == 0`.
- The first expression that references a column forces `slot_getsomeattrs(slot, last_var)`, which calls the slot's `getsomeattrs` op, which for a heap slot walks the tuple's attributes honouring `MAXALIGN` padding, 1-byte vs 4-byte varlena headers and `atthasmissing` (04), filling `tts_values[]`/`tts_isnull[]` up to `last_var` and no further.
- Every later `Var` reference is then **an array subscript**. That is the whole point of the design, and §2.3 shows the exact line that makes it true.
- Above the slot, nothing knows what a page is. `Gather`'s tuple queue ships `MinimalTuple`s through a 64 kB shared ring (34); `nodeAgg` hashes `Datum`s; `ModifyTable` builds new tuples and hands them back down.

### 1.3 Sideways: the three things that cross every layer

The layer table is a lie in exactly three places, and they are the three hardest things in the engine:

1. **Visibility.** A snapshot taken in the executor decides what a page read in the buffer manager means (14), hint bits written by a *reader* dirty a page the buffer manager must write (15), and freezing rewrites `t_xmin` under a wraparound clock (18). MVCC is not a layer; it is a field in a header consulted at every level.
2. **WAL.** Every layer that mutates a page must emit a record *before* the page is written (21–25), which couples the heap, nbtree, the FSM, the VM and the AM boundary to one monotonic LSN. This is the engine's one true global ordering.
3. **Locks.** Heavyweight locks are keyed by `LOCKTAG` in a partitioned hash table (11); tuple locks are **not a separate conflict matrix at all** but a static mapping of four tuple modes onto four *table* lock modes, measured identical in all sixteen cells (33); buffer pins and content locks are a third, finer system (10). Three lock systems, three scopes, one deadlock detector.

### 1.4 The whole engine, every layer

```mermaid
flowchart TB
    SQL["SQL text"] --> PARSE["parse / rewrite"]
    PARSE --> PLAN["planner: RelOptInfo, Path, cost constants (L31)"]
    PLAN --> INIT["ExecInitNode: 42-arm switch (L32)"]

    subgraph EXPR["Expression layer -- compiled once per query (this document)"]
        direction LR
        EI["ExecInitExpr / ExecInitQual<br/>execExpr.c"] --> STEPS["ExprState.steps[]<br/>flat array, 64 B per step"]
        STEPS --> READY["ExecReadyInterpretedExpr<br/>direct-threads or picks ExecJust*"]
    end

    INIT --> EI
    READY --> INTERP["ExecInterpExpr: 94 opcodes, computed goto"]

    subgraph EXEC["Executor nodes -- per tuple (L32, L33, L34)"]
        PROC["ExecProcNode wrapper"] --> SCAN["scan / join / agg / ModifyTable"]
        SCAN --> LOCKROWS["LockRows: table_tuple_lock + EPQ (L33)"]
        SCAN --> GATHER["Gather: 64 kB shm ring per worker (L34)"]
    end

    INTERP --> PROC

    subgraph SLOT["Tuple slots -- TupleTableSlotOps, 9 slots (L32)"]
        VIRT["TTSOpsVirtual"]
        HEAPSLOT["TTSOpsBufferHeapTuple"]
        DEFORM["getsomeattrs: deform to tts_values[]"]
    end

    PROC --> SLOT
    INTERP -. "slot_getsomeattrs(last_var)" .-> DEFORM

    subgraph AM["Table AM -- TableAmRoutine, 45 slots (L35)"]
        HEAPAM["heapam_methods"]
        TOASTAM["relation_toast_am -> relam"]
        PSCAN["parallelscan_*: 40 B of shmem"]
    end

    SLOT --> AM

    subgraph IDX["Index AM -- amgettuple / amgetbitmap both nullable (L28-L30)"]
        NBTREE["nbtree: high key, right-links, dedup"]
        BITMAP["TIDBitmap: tbm_union lossifies, tbm_intersect never does"]
    end

    AM --> IDX

    subgraph STORE["Storage (L02-L10)"]
        BUF["BufferDesc: pin + content lock, clock sweep"]
        PAGE["PageHeaderData 24 B, line pointers, special space"]
        TUP["HeapTupleHeaderData: t_xmin/t_xmax/t_ctid/t_infomask"]
        SMGR["smgr / md.c: 1 GB segments, three forks"]
    end

    AM --> BUF
    IDX --> BUF
    BUF --> PAGE --> TUP
    BUF --> SMGR

    subgraph MVCC["MVCC -- crosses every layer (L13-L20)"]
        SNAP["SnapshotData: xmin/xmax/xip"]
        HINT["hint bits: a read that writes"]
        FREEZE["relfrozenxid / anti-wraparound VACUUM"]
        SSI["SSI: SIREAD locks, dangerous structure"]
    end

    TUP <-. "HeapTupleSatisfiesMVCC" .-> SNAP
    PAGE <-. "dirties the page" .-> HINT

    subgraph WALL["WAL and recovery -- the one global order (L21-L27)"]
        XLOGINS["XLogInsert: 8 insertion locks, FPIs"]
        FLUSH["XLogFlush: synchronous_commit, group commit"]
        CKPT["checkpointer: REDO pointer, spread writes"]
        REDO["redo loop: lsn <= PageGetLSN(page)"]
        REPL["walsender / walreceiver / slots; logical decoding"]
    end

    PAGE --> XLOGINS --> FLUSH --> CKPT
    CKPT --> REDO
    FLUSH --> REPL

    SMGR --> DISK[("base/dboid/relfilenode + pg_wal")]
    REDO --> DISK
```

---

## §2 — Debt 1, paid: the expression layer

Four lessons (31, 32, 33, 34) named `execExpr.c` or `execExprInterp.c` and none opened them. This is that read, at the pinned commit `c0534eb0` (`REL_16_16`), the same tree the running 16.16 binary was built from. **Be clear about what kind of payment this is: it is a code read, not a measurement.** Nothing in §2 was timed, counted or reproduced in a container; where a number appears it is a byte count, a line number or an array length taken from the source. §6.2 states what a measured version would have to do and why this run did not do it.

Two files, both large enough that the track's standing reluctance was rational:

| file | bytes at `c0534eb0` | blob |
|---|---|---|
| `src/backend/executor/execExpr.c` | 125,260 | `11c430f2069e0b673f785dd4c805218a6bade679` |
| `src/backend/executor/execExprInterp.c` | 133,208 | `44eab486941bf11b01bae2ac6fc2603bd307a205` |

### 2.1 The representation: an expression is not a tree

PostgreSQL's planner hands the executor an `Expr` *tree*. The executor does not walk it. `src/backend/executor/README` states the design in one sentence — each separately executable expression tree "is represented by one ExprState node … stored as a flat array in ExprState->steps[] (an array of ExprEvalStep, not ExprEvalStep *)" — and gives three reasons: per-node work is too small to amortise a tree walk, a flat form evaluates non-recursively in one function, and the same form is usable by both an interpreter and a JIT.

So **expression evaluation in PostgreSQL is a bytecode VM**, and the instruction format is the thing to look at first ([`execExpr.h` L268–L296](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/executor/execExpr.h#L268-L296)):

```c
typedef struct ExprEvalStep
{
    intptr_t    opcode;          /* enum ExprEvalOp, later a label address */
    Datum      *resvalue;        /* where to store the result */
    bool       *resnull;
    union { ... } d;             /* inline operands */
} ExprEvalStep;
```

The comment on the union is the design constraint, verbatim: the union "should be kept to no more than 40 bytes on 64-bit systems (so that the entire struct is no more than 64 bytes, a single cacheline on common systems)" ([L284–L285](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/executor/execExpr.h#L284-L285)). **One instruction is one cacheline, by rule.** That is 8 + 8 + 8 = 24 bytes of header and 40 of operands — and it explains why operands that cannot fit, such as a `FunctionCallInfoBaseData`, are separately allocated and reached by pointer rather than inlined.

Three structural consequences, all visible in the source:

- **`resvalue`/`resnull` are pointers, not slots in a register file.** There is no register allocator. `ExecInitExprRec` is told where to put its result and points the step at it. The README gives the canonical case: for `a + b`, the two `Var` steps have their `resvalue` pointing *directly* at the `args[].value`/`.isnull` elements of the function step's `FunctionCallInfoBaseData`, so nothing copies the operands into place. **The dataflow graph is encoded as aliasing**, decided at compile time.
- **The program is linear and self-terminating.** The last step is always `EEOP_DONE`, "which removes the need to test for end-of-array while iterating" (README). There is no instruction count in the loop.
- **The array is grown by doubling from 16** ([`execExpr.c` L2540–L2555](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L2540-L2555)), and `ExprEvalPushStep`'s own comment warns that this "potentially re-allocates es->steps, therefore no pointer into that array may be used while the expression is still being built." Which is why jumps are *step numbers* and not pointers — see §2.4.

### 2.2 The instruction set: 94 opcodes, and the assert that keeps them honest

`ExprEvalOp` is declared at [`execExpr.h` L65](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/executor/execExpr.h#L65) and ends with `EEOP_LAST` at [L264](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/executor/execExpr.h#L264). The dispatch table in `ExecInterpExpr` lists 95 label addresses, [L416–L510](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L416-L510), under a comment that reads "This array has to be in the same order as enum ExprEvalOp", and the next statement is the thing that makes the coupling safe ([L513–L514](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L513-L514)):

```c
StaticAssertDecl(lengthof(dispatch_table) == EEOP_LAST + 1,
                 "dispatch_table out of whack with ExprEvalOp");
```

So `EEOP_LAST == 94`: **94 real opcodes, numbered 0 to 93, plus a sentinel.** And note what kind of check that is, because it is the exact counterpoint to lesson 35's central finding. `TableAmRoutine`'s 37 "mandatory" callbacks are enforced by 39 `Assert()` calls that evaporate at `debug_assertions = off` — which this image reports — so a `NULL` mandatory slot segfaults a production build. The expression VM's equivalent invariant is a **`StaticAssertDecl`: a compile-time check that cannot be configured off.** Same engine, same release, two interface contracts, and only one of them exists in the shipped binary.

The opcode families, read off the enum, are worth having as a map because they say what the VM is actually *for*:

| family | representative opcodes | what it tells you |
|---|---|---|
| slot access | `EEOP_{INNER,OUTER,SCAN}_FETCHSOME`, `_VAR`, `_SYSVAR`, `ASSIGN_*_VAR`, `ASSIGN_TMP`, `WHOLEROW` | the single largest family; **expression evaluation is mostly moving columns** |
| control flow | `EEOP_DONE`, `EEOP_JUMP`, `EEOP_JUMP_IF_NULL`, `EEOP_JUMP_IF_NOT_NULL`, `EEOP_JUMP_IF_NOT_TRUE`, `EEOP_QUAL` | jumps by step index, never by pointer |
| function calls | `EEOP_FUNCEXPR`, `_STRICT`, `_FUSAGE`, `_STRICT_FUSAGE` | strictness and usage tracking are *separate opcodes*, not runtime flags |
| booleans | `EEOP_BOOL_AND_STEP_FIRST`, `_AND_STEP`, `_AND_STEP_LAST`, and the `OR` triple, `BOOL_NOT_STEP` | three opcodes per connective so the loop never asks "am I first?" |
| SQL-specific | `EEOP_NULLTEST_*`, `EEOP_BOOLTEST_*`, `EEOP_CASE_TESTVAL`, `EEOP_SQLVALUEFUNCTION`, `EEOP_ARRAYEXPR`, `EEOP_ROWCOMPARE_STEP`, `EEOP_MINMAX`, `EEOP_XMLEXPR`, `EEOP_JSON_CONSTRUCTOR`, `EEOP_IS_JSON` | the long tail; most are one opcode calling out to a helper |
| aggregates | `EEOP_AGG_STRICT_DEPS_NULLS`, `EEOP_AGG_PLAIN_TRANS_{INIT_STRICT_,STRICT_,}BY{VAL,REF}`, `EEOP_AGG_PRESORTED_DISTINCT_{SINGLE,MULTI}`, `EEOP_AGG_ORDERED_TRANS_{DATUM,TUPLE}` | **the by-value/by-reference distinction is in the instruction set**, not behind a branch |

That last row is the design in miniature. `nodeAgg` does not evaluate a transition function and then ask whether the state is pass-by-value; `ExecBuildAggTrans` ([`execExpr.c` L3438](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L3438)) emits one of **six** different transition opcodes at compile time, and the hot loop contains no test at all. **The cost of a branch is paid once, at init, by choosing a different instruction.** That principle appears at least four times in these two files, and §2.5 is its most aggressive instance.

### 2.3 Where the expression layer meets the storage layer

This is the join between §2 and everything the first thirty lessons established, and it is two opcodes wide.

A step list that touches any user column **begins** with a `FETCHSOME` step (README; enum comment "apply slot_getsomeattrs on corresponding tuple slot", [`execExpr.h` L70](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/executor/execExpr.h#L70)). The implementation is five lines ([`execExprInterp.c` L540–L547](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L540-L547)):

```c
EEO_CASE(EEOP_INNER_FETCHSOME)
{
    CheckOpSlotCompatibility(op, innerslot);
    slot_getsomeattrs(innerslot, op->d.fetch.last_var);
    EEO_NEXT();
}
```

and the payoff is the next opcode ([L567–L582](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L567-L582)):

```c
EEO_CASE(EEOP_INNER_VAR)
{
    int         attnum = op->d.var.attnum;
    /* ... we can just grab the value directly out of the slot's
       decomposed-data arrays.  But let's have an Assert ... */
    Assert(attnum >= 0 && attnum < innerslot->tts_nvalid);
    *op->resvalue = innerslot->tts_values[attnum];
    *op->resnull = innerslot->tts_isnull[attnum];
    EEO_NEXT();
}
```

**A `Var` reference is two array subscripts and a store.** Every byte-layout fact from lessons 02, 03 and 04 — line pointers, `t_hoff`, `MAXALIGN` padding between attributes, 1-byte varlena headers, `atthasmissing` — is consumed exactly once per tuple per *slot*, inside `slot_getsomeattrs`, and never again by any expression. `last_var` is the high-water mark: a query selecting column 2 of a 40-column table deforms two attributes and stops, which is the mechanism behind every "put your hot columns first" folk rule.

And the `Assert` on `tts_nvalid` is the same shape of contract as lesson 35's: **it is the only thing standing between a mis-ordered step list and a read past the end of `tts_values[]`, and it is compiled out of this image.** `EEOP_*_VAR` trusts that a `FETCHSOME` ran. Nothing in a release build checks it.

#### The elision, and why it is the cleanest cross-layer decision in the engine

The compiler does not always emit the `FETCHSOME` step. `ExecComputeSlotInfo` ([`execExpr.c` L2834–L2925](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L2834-L2925)) returns whether the step is needed, and its last three lines are the decision:

```c
/* if the slot is known to always virtual we never need to deform */
if (op->d.fetch.fixed && op->d.fetch.kind == &TTSOpsVirtual)
    return false;

return true;
```

Read that against lesson 32, which proved from plain SQL that a slot's *type* is observable from outside and that the oracle runs opposite to intuition. Here is the other end of the same fact. `op->d.fetch.fixed` is true only when the child node's result slot type is **invariant across every invocation** — the function tests `parent->inneropsset`/`inneropsfixed`, `outeropsset`/`outeropsfixed` and `scanopsset`/`scanopsfixed` in turn ([L2855–L2903](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L2855-L2903)) and falls back to `isfixed = false` the moment a node says its slot type can vary. So:

- a scan over a heap table feeds `TTSOpsBufferHeapTuple` → `fixed` is true, kind is not `TTSOpsVirtual` → **the deform step is emitted**;
- a node above a `Result` or a projection producing a virtual slot → `fixed` true, kind `TTSOpsVirtual` → **the step is not emitted at all**, because a virtual slot's `tts_values[]` is already populated by construction;
- an `Append` over children of *different* slot types → `fixed` false → the step is emitted **and** `CheckOpSlotCompatibility` has real work to do at runtime.

**The table access method's choice of slot type, made in `slot_callbacks` (lesson 35), propagates up through `ExecGetResultSlotOps` and decides whether an instruction exists in a bytecode program compiled one layer above.** That is the single tightest coupling the track found between the AM boundary and anything above the executor, and it is invisible in `EXPLAIN` in both directions: nothing prints the slot type, and nothing prints the step list.

### 2.4 Control flow: a one-pass compiler with backpatching

There is no second pass over the step list, and no label table. Jumps are **step indices fixed up after the fact**, and `ExecInitQual` ([`execExpr.c` L213–L286](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L213-L286)) is the clearest 70 lines in either file because it compiles the single hottest expression in the engine — a `WHERE` clause — in full view:

1. `state->flags = EEO_FLAG_IS_QUAL` ([L232](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L232)) — the qual-ness is a flag on the program, not a different entry point.
2. `ExecCreateExprSetupSteps(state, (Node *) qual)` ([L235](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L235)) walks the whole qual list *first*, collects the maximum attribute number referenced per slot, and emits the `FETCHSOME` steps for all of them before any evaluation step exists. **One deform per slot per tuple for the entire qual, not one per clause.**
3. For each clause: `ExecInitExprRec` emits the clause's steps, then an `EEOP_QUAL` step is pushed with `jumpdone = -1` and its index remembered in `adjust_jumps` ([L252–L264](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L252-L264)).
4. After the loop, every remembered index is patched to point at `state->steps_len` — the one-past-the-end position, which is where `EEOP_DONE` is about to go ([L266–L274](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L266-L274)). Two `Assert`s guard the patch; both compile out here.
5. `EEOP_DONE` is pushed ([L281](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L281)) and `ExecReadyExpr` finishes the program.

The comment at L276–L280 is the whole short-circuit argument: *"the last qual expr must have yielded TRUE, and since its result is stored in the desired output location, we're done."* Every clause writes into the same `state->resvalue`/`state->resnull`, so **falling off the end is already the answer** and the success path needs no instruction at all.

`EEOP_QUAL` itself is 20 lines and exists purely to avoid `BOOL_AND`'s three-valued logic ([`execExprInterp.c` L937–L957](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L937-L957)):

```c
EEO_CASE(EEOP_QUAL)
{
    /* simplified version of BOOL_AND_STEP for use by ExecQual() */
    if (*op->resnull || !DatumGetBool(*op->resvalue))
    {
        *op->resnull = false;
        *op->resvalue = BoolGetDatum(false);
        EEO_JUMP(op->d.qualexpr.jumpdone);
    }
    /* Otherwise, leave the TRUE value in place, in case this is the last qual. */
    EEO_NEXT();
}
```

`ExecInitQual`'s own comment explains why a whole opcode exists for this: *"As qual evaluation is a hot-path this warrants using a special opcode for qual evaluation that's simpler than BOOL_AND (which has more complex NULL handling)."* **NULL and FALSE are the same outcome for a qual and different outcomes for an `AND`**, so SQL's three-valued logic is collapsed to two by a dedicated instruction rather than by a branch inside a general one. That is the §2.2 principle again.

```mermaid
flowchart LR
    subgraph COMPILE["Compile once: ExecInitQual, WHERE a > 1 AND b < 9"]
        direction TB
        SETUP["ExecCreateExprSetupSteps:<br/>scan the WHOLE qual list first"]
        SETUP --> S0["[0] SCAN_FETCHSOME last_var = max(a,b)"]
        S0 --> S1["[1] SCAN_VAR a -> fcinfo.args[0]"]
        S1 --> S2["[2] CONST 1 -> fcinfo.args[1]"]
        S2 --> S3["[3] FUNCEXPR_STRICT int4gt -> state.resvalue"]
        S3 --> S4["[4] QUAL jumpdone = -1"]
        S4 --> S5["[5] SCAN_VAR b -> fcinfo.args[0]"]
        S5 --> S6["[6] CONST 9"]
        S6 --> S7["[7] FUNCEXPR_STRICT int4lt -> state.resvalue"]
        S7 --> S8["[8] QUAL jumpdone = -1"]
        S8 --> PATCH["backpatch: every remembered QUAL<br/>jumpdone := steps_len = 9"]
        PATCH --> S9["[9] DONE"]
        S9 --> READY["ExecReadyInterpretedExpr:<br/>steps_len != 3, so no ExecJust*;<br/>opcode := label address, set DIRECT_THREADED"]
    end

    subgraph RUN["Run per tuple: ExecInterpExpr"]
        direction TB
        D0["deform a and b once into tts_values[]"]
        D0 --> D1["array subscript, array subscript, call"]
        D1 --> Q1{"resvalue false or null?"}
        Q1 -- "yes" --> OUT["jump to [9]: return FALSE"]
        Q1 -- "no" --> D2["second clause, same shape"]
        D2 --> Q2{"false or null?"}
        Q2 -- "yes" --> OUT
        Q2 -- "no" --> FALL["fall off the end: TRUE is already in resvalue"]
    end

    READY -.-> D0
```

### 2.5 Dispatch: a computed goto, and the four-byte decision that skips the VM entirely

The interpreter has two bodies compiled from one source. The macro contract is documented at [`execExprInterp.c` L95–L100](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L95-L100) and defined twice:

| macro | direct-threaded ([L117–L120](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L117-L120)) | switch-threaded ([L122–L128](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L122-L128)) |
|---|---|---|
| `EEO_SWITCH()` | *(empty)* | `starteval: switch ((ExprEvalOp) op->opcode)` |
| `EEO_CASE(name)` | `CASE_##name:` | `case name:` |
| `EEO_DISPATCH()` | `goto *((void *) op->opcode)` | `goto starteval` |
| `EEO_OPCODE(opcode)` | `((intptr_t) dispatch_table[opcode])` | `(opcode)` |

With GCC or Clang, `ExprEvalStep.opcode` **stops being an enum**: `ExecReadyInterpretedExpr` overwrites each step's opcode field with the address of its implementation block and sets `EEO_FLAG_DIRECT_THREADED` to remember it (file header comment, [L30–L33](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L30-L33)). This is why the struct field is `intptr_t` and not `ExprEvalOp`, and why `reverse_dispatch_table[EEOP_LAST]` exists at [L115](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L115) — once the opcodes are addresses, anything that needs to know what a step *is* (the JIT, `llvmjit_expr.c`) has to map backwards. The stated reason for the whole scheme is branch prediction: in direct threading the jumps "are happening from different locations" instead of from one shared dispatch point ([L23–L28](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L23-L28)).

`EEO_NEXT()` is therefore `op++; goto *op->opcode` ([L131–L135](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L131-L135)) and `EEO_JUMP(n)` is `op = &state->steps[n]; goto *op->opcode` ([L137–L141](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L137-L141)) — which is the answer to "why are jump targets indices?": they are resolved against `state->steps` at jump time, so the array may have been reallocated any number of times during compilation.

**The fast paths are the sharper finding.** `ExecReadyInterpretedExpr` ([L243–L370](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L243-L370)) starts its optimisation with one test ([L283](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L283)):

```c
if (state->steps_len == 3)
```

Three steps — a `FETCHSOME`, one real instruction, a `DONE` — and the interpreter is **not used at all**; `evalfunc_private` is set to a hand-written C function and the VM's "startup", minimal as it is, is skipped. The patterns recognised are `{INNER,OUTER,SCAN}_VAR`, `ASSIGN_{INNER,OUTER,SCAN}_VAR`, `EEOP_CASE_TESTVAL`, `EEOP_CONST`, and the `*Virt` variants for slots known to be virtual. The implementation is the part worth reading ([L2113–L2126](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L2113-L2126)):

```c
ExecJustVarImpl(ExprState *state, TupleTableSlot *slot, bool *isnull)
{
    ExprEvalStep *op = &state->steps[1];
    int         attnum = op->d.var.attnum + 1;
    CheckOpSlotCompatibility(&state->steps[0], slot);
    /* Since we use slot_getattr(), we don't need to implement the
       FETCHSOME step explicitly ... */
    return slot_getattr(slot, attnum, isnull);
}
```

**The fast path reads step 1's operand out of a program it then refuses to execute**, and replaces the `FETCHSOME`/`VAR` pair with a single `slot_getattr` — which does its own bounds handling, so the `Assert` from §2.3 is not merely compiled out but genuinely unnecessary on this path. Note the `+ 1`: `attnum` is 0-based in the step and 1-based in `slot_getattr`, a conversion that exists only because these two layers count differently.

The `*Virt` variants ([L2268 onward](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L2268)) go one step further and read `slot->tts_values[attnum]` directly, with no call at all, because a virtual slot is by definition already deformed — **the same `TTSOpsVirtual` test as `ExecComputeSlotInfo`'s, made in a second place for a second reason.**

So a trivial projection in PostgreSQL 16 executes **zero bytecode instructions**. The step list is built, the backpatching runs, the program is validated, and then a pointer comparison throws it away. That is a real cost — `ExecInitQual`/`ExecBuildProjectionInfo` do the work per *query*, not per tuple — and it is the structural reason the executor's init overhead shows up on short OLTP statements while being invisible on analytic ones.

### 2.6 `evalfunc` is rewritten twice, and that completes a pattern

Lesson 32 proved that `ExecProcNode` is a function pointer the executor displaces at startup (into `ExecProcNodeReal`, with a wrapper substituted) and measured the wrapper from outside at 3.09 / 9.21 / 64.39 ns per tuple per node. **The expression layer does the same trick, twice, and for a different reason.**

`ExecReadyInterpretedExpr` sets `state->evalfunc = ExecInterpExprStillValid` ([L266](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L266)), and the comment above it says exactly why: *"First time through, check whether attribute matches Var. Might not be ok anymore, due to schema changes. We do that by setting up a callback that does checking on the first call, which then sets the evalfunc callback to the actual method of execution."* So:

| call | `state->evalfunc` | what happens |
|---|---|---|
| init | `ExecInterpExprStillValid` | nothing yet |
| 1st | `ExecInterpExprStillValid` | `CheckExprStillValid` walks the steps and checks each `Var` against the live slot descriptor, then installs the real function |
| 2nd … | `ExecInterpExpr` **or** an `ExecJust*` | the check never runs again |

**A one-time runtime validation is implemented as a self-replacing function pointer**, so the steady-state path pays nothing for it — not a flag test, not a counter. Counting the layers the track has now seen do this: `ExecProcNode` (32), `evalfunc` here, `evalfunc_private` for the fast paths, and `rd_tableam` which lesson 35 had to *temporarily overwrite* to get past `heap_getnext`'s identity check. **Four separate places where PostgreSQL's hot path is a mutable pointer rather than a dispatch decision** — which is also, precisely, why so little of this engine is observable from `EXPLAIN`: by the time a tuple moves, the decisions have been compiled into addresses.

---

## §3 — The cross-cutting tradeoffs

Five, each of which the track measured from more than one layer and which therefore belong to the whole engine rather than to any lesson.

### 3.1 Every read is potentially a write

The single most consequential consequence of MVCC-in-the-heap. A `SELECT` writes in at least four ways the track established separately: **hint bits** (15), where the first read after a commit sets `HEAP_XMIN_COMMITTED` and dirties the page; **LP_DEAD index hints** (30), set by an `amgettuple` scan and *free-ridden* by the bitmap path that cannot set them; **pruning** (07), where `heap_page_prune` can run on a read; and **freezing** (18), on a scan that triggers an anti-wraparound VACUUM. The cost is not symmetric across configurations, which is exactly the GUC debt in §5.3: with `wal_log_hints` off and `data_checksums` off, a hint-bit write is *not* WAL-logged and so is cheap and invisible; turn either on and the same read emits WAL.

### 3.2 The summary statistic is the weak link, everywhere

Three independent instances, three layers:

- **The planner** charges a clustered-into-runs table 6,950 random fetches for 598 actual ones, because `pg_stats.correlation` is one global Pearson coefficient and local clustering has nowhere to be recorded (31).
- **The bitmap layer** reports `exact` for 822 blocks touched to return 126 rows, because `tbm_intersect` never lossifies and so never admits to the starvation that `tbm_union` reports honestly (32).
- **The replication slot view** under-reports spilled bytes because `spill_bytes` omits a per-change 8-byte prefix (the strongest item in the register, §4).

**In all three the mechanism is correct and the number describing it is wrong**, which is the most expensive failure mode in a database because it passes every test.

### 3.3 Nothing in `EXPLAIN` is a contract about cost

The track accumulated a list of things that change performance by integer factors and print nothing, or print something misleading:

| the thing | the measured consequence | lesson |
|---|---|---|
| `EXPLAIN ANALYZE`'s own instrumentation | a node is **20.9× more expensive** than in production, scaling with *tuples × nodes* | 32 |
| a `PARALLEL RESTRICTED` function in a target list | gives back **83% of a 1.73× speedup** while still printing `Workers Launched: 2` | 34 |
| one `FOR UPDATE` on a 1,000-page table | removes four workers from a 28,000-page scan in the same statement | 34 |
| `FOR UPDATE` under READ COMMITTED | **returns 600 of 1,000 rows**; the missing 400 appear in no counter and no plan line | 33 |
| an all-visible table losing all-visibility | the same `Index Only Scan` goes from **zero** `index_fetch_tuple` calls to one per row | 35 |
| a bare `EXPLAIN` without `ANALYZE` | still calls `scan_begin` and `scan_end` in the AM | 35 |
| a parallel-unsafe one-statement SQL function | is inlined away; all three label variants print the identical `Filter:` line | 34 |

### 3.4 The AM boundaries are deliberately holed, and the holes are the design

`amgettuple` and `amgetbitmap` are both nullable, and that one decision is what makes btree the only built-in AM capable of an ordered scan (30). `TableAmRoutine` has 45 slots of which 37 are mandatory only by assertion, and the two optional `scan_*_tidrange` callbacks are the entire reason a `TidRangeScan` plan exists (35). **An access method interface in PostgreSQL is not a contract the engine enforces; it is a menu the planner reads.** The cost is that a wrong answer is a segfault rather than an error. The benefit is that `heap` itself can decline parts of its own interface — `heapam_relation_toast_am` returning `rel->rd_rel->relam` is the clearest case, making a custom AM silently its own TOAST store.

### 3.5 Space, time and the one global order

WAL is the only total order in the system, and everything that wants durability must serialise against it: 8 insertion locks, one REDO pointer chosen under all of them, one `lsn <= PageGetLSN(page)` comparison deciding per block whether recovery restores or patches (21–25). Everything that wants *concurrency* is built to avoid touching it: HOT updates emit no `XLOG_HEAP_LOCK` while non-HOT updates emit one per row, which quietly makes the WAL stream a HOT-ratio oracle (33); the parallel tuple queue is a 64 kB shared ring that is not WAL at all and chooses not to flush, batching to a quarter of the ring (34); and a row lock is 54 bytes, byte-identical across all four modes (33). **The engine's performance work is almost entirely the work of not writing WAL**, and its correctness work is almost entirely the work of ordering what it does write.

---

## §4 — Debt 2: the contribution register, and why this run did not post it

**Twenty-three candidate missing counters, blocked on a human.** The register is the track's largest single artifact and it is not re-listed here: every entry lives in the lesson that found it and in the two `TRACK-ARCHIVE` volumes, which record the exact commit and blob for each. Re-listing twenty-three items a third time would be the exact duplication this log's own index rule exists to prevent.

**What the register is.** Each entry is a mechanism the engine implements correctly and reports incompletely or not at all through `pg_stat_*`, `EXPLAIN` or any view — found by measuring the mechanism from two sides and finding the instrumentation agrees with neither. The classes, counted rather than enumerated: under-counted byte totals (the strongest, below); entirely absent dimensions, such as any view reporting parallel-scan chunk size; costs attributed to the wrong actor, such as EvalPlanQual re-execution; and plan-affecting labels that are computed and then discarded, such as the function identity behind a lost `Gather`.

**The strongest remains `pg_stat_replication_slots.spill_bytes`**, which omits `ReorderBufferDiskChange`'s 8-byte `Size` prefix per change: **230,400,000 bytes reported against 233,600,000 on disk**, a difference that is exactly 8 × the change count and therefore not a rounding artifact. It is reproducible from `pg_ls_dir` on the slot's spill files against the view, needs no debug build, and is the one entry that is a straightforward patch rather than a design discussion.

**Why nothing was posted.** Submitting these means posting to `pgsql-hackers` under Aryant's name, and an unattended scheduled run must not speak as a person to a public mailing list. **This is a blocked item, not a to-do, and the capstone does not unblock it.** Lesson 35 added no new entry and said so; its two candidates — the 2× `index_fetch_tuple` count on TOAST chunk reads, and the absence of any view reporting parallel-scan chunk size — were recorded as follow-up work rather than register entries because neither was confirmed from outside a custom extension, and that judgement stands.

**The one action this document takes:** the register's numbering is frozen at 23. Any future PostgreSQL work starts a new one rather than extending a list whose provenance spans three files.

---

## §5 — Debts 3 and 4: what is formally abandoned

The track's handover notes carried a list of items that were argued from code, never measured, and progressively re-owned by later lessons until the capstone was the last owner. **Settling them in writing is the point of this section; carrying them into a new track would be dishonest, since nobody will open PostgreSQL again for months.**

### 5.1 Abandoned, with the reason

| item | owed since | why it is abandoned |
|---|---|---|
| `nodeBitmapHeapscan.c`'s prefetch machinery | lesson 30 (seven lessons) | needs `effective_io_concurrency` > 0 and storage whose readahead is observable; this container's I/O is a shared virtual disk with no stable prefetch signal |
| `BitmapAnd`'s N × `work_mem` peak; `4bd8a961`'s failure past the resident working set | lesson 32, expired at 34 | needs a working set larger than container RAM; the measurement would describe the host, not PostgreSQL |
| `heap_lock_tuple`'s 350-line body and the MultiXact member walk | 33 | a code read, deliverable — but it belongs to a MultiXact lesson that no longer exists ahead of it |
| MultiXact visibility in `pg_stat_*`; `WHERE CURRENT OF` and `execCurrent.c`; EPQ's unattributed re-execution cost | 33 | the first is a register candidate that was never confirmed; the other two are genuine gaps, and §7 keeps them as follow-ups rather than claiming them |
| bottom-up index deletion; `amcostestimate` and the Mackert–Lohman `T > b` branch; extended statistics vs local clustering | 31 | the third is the proper sequel to §3.2 and is the single most valuable unwritten PostgreSQL lesson this track leaves behind |
| the tuplecid Assert; the nine `stream_*` callbacks; the `catalog_xmin` horizon; logical decoding on a standby; TOAST reassembly | 27 | all require a second cluster or a streaming consumer; buildable, not built |
| the lost-wakeup race under GDB; cascading replication and `becameHistoric`; promotion and timeline switching | 26 | same — and `debug_assertions = off` here makes any GDB assertion claim false by construction |
| lesson 24's hot-standby freeze path; LP_DEAD on a standby | 24, 30 | need a standby |
| the 16 kB publish threshold; `Gather Merge`'s startup latency | 34 | argued from code, never measured; both are reachable with the §6 instrument and neither was attempted |

### 5.2 The `execExpr` debt: paid, with its limit stated

§2 is a code read at a pinned commit. It is not a measurement, and the difference matters for three specific claims that look like performance facts and are not: that direct threading predicts better than switch threading, that the `ExecJust*` fast paths are worth their init cost, and that `ExecInterpExprStillValid` costs nothing in the steady state. **All three are the source's own reasoning, reported as such.** §6 is the exercise that would turn them into numbers, and this run did not run it.

### 5.3 The standing GUC debt, unpaid and deliberately so

`wal_level = replica`, `data_checksums = off`, `wal_log_hints = off`, all at `source = default` — the configuration every measurement in lessons 11–35 was taken under. **Any exercise that changes one of these invalidates every hint-bit and LP_DEAD number the track published**, because a hint-bit write becomes WAL-logged. §6 therefore changes none of them, and says so in its own setup. A future run that does change one owes a statement of which, and a re-measurement of the affected lessons rather than a footnote.

---

## §6 — Hands-On: build an expression-step disassembler

**The project.** A PGXS extension, `exprdis`, that takes a SQL string, plans it, walks the resulting `PlanState` tree, and prints every `ExprState`'s step list as a disassembly — opcode name, operands, jump targets, and whether the program was direct-threaded or replaced by an `ExecJust*` fast path. Eight steps, each cross-checked against something independent, as the SQLite capstone's reader was.

**Why this one.** It makes §2 observable, which is the thing `EXPLAIN` structurally cannot do — and it is *supported*, not a hack. Two exported entry points exist precisely for this: `ExecEvalStepOp(state, op)` ([`execExprInterp.c` L2385–L2404](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L2385-L2404)) recovers an opcode from a direct-threaded step by `bsearch` over `reverse_dispatch_table`, and `ExecInterpExpr(NULL, …)` returns the dispatch table itself ([L516–L517](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c#L516-L517)) because the JIT needs it. **The engine ships its own disassembly primitives and nothing in `psql` exposes them.**

**Setup, unchanged from the track's standing recipe.** The playbook's trap (81) build is the whole environment: `apt-get install -y postgresql-server-dev-16 build-essential`, four PGXS files, `su postgres -c psql` for everything, `/var/tmp/pglab` with mode 777. **Change no GUC** — §5.3 — and in particular leave `jit` at its default, because a JIT-compiled expression has no interpreted step list to read and the first surprise of this exercise is likely to be a program that vanished.

### The eight steps

| # | Step | Cross-check |
|---|---|---|
| 1 | `_PG_init` + a `exprdis.disassemble(text) RETURNS SETOF record` returning `(expr_kind, step_no, opcode, operands, jump_to)`. Use `SPI_prepare`/`SPI_cursor_open` or `pg_plan_query` to get a `PlannedStmt`, then `CreateExecutorState` + `ExecInitNode`. | The extension loads and `SELECT exprdis.disassemble('SELECT 1')` returns rows. |
| 2 | For each `PlanState`, dump `ps->qual` and `ps->ps_ProjInfo->pi_state`. Resolve opcodes with `ExecEvalStepOp`. | Opcode count per program equals `state->steps_len`; the last one is always `EEOP_DONE` (§2.1). |
| 3 | Print `state->flags`. | `EEO_FLAG_DIRECT_THREADED` set on GCC/Clang builds; `EEO_FLAG_IS_QUAL` set for a `WHERE` clause and not for a target list (§2.4 step 1). |
| 4 | Disassemble `WHERE a > 1 AND b < 9` on a two-column table. | Exactly one `SCAN_FETCHSOME` for both clauses, and **both** `EEOP_QUAL` steps' `jumpdone` pointing at the same index — the `EEOP_DONE` position (§2.4, the backpatch). |
| 5 | Print `op->d.fetch.last_var` for each `FETCHSOME`. Then select column 2, then column 40, of a 40-column table. | `last_var` is 2 and then 40. This is the mechanism behind column ordering, measured rather than asserted. |
| 6 | Disassemble a projection over a child producing a virtual slot (e.g. above a `Result`, or a `VALUES` scan) and over a heap scan. | **No `FETCHSOME` step at all** in the virtual case — `ExecComputeSlotInfo`'s last three lines (§2.3). This is the single highest-value check in the list. |
| 7 | Disassemble a bare `SELECT a FROM t`. | `steps_len == 3` and `evalfunc_private` non-NULL: the program exists and **will never run** (§2.5). Confirm by comparing `state->evalfunc` against `ExecInterpExprStillValid` before and after one evaluation (§2.6). |
| 8 | Sum `sizeof(ExprEvalStep) * steps_alloc` across a nontrivial query's programs. | `sizeof(ExprEvalStep)` is **64** on this platform (§2.1's cacheline rule), and `steps_alloc` is a power of two ≥ 16 (`ExprEvalPushStep`'s doubling). |

### What to look for

- **The deform high-water mark (step 5)** is the one result that changes how you write SQL, and it is the only place in the engine where a column's *ordinal position* has a cost.
- **The missing instruction (step 6)** is the cross-layer coupling of §2.3: a table access method's `slot_callbacks` choice removing an instruction from a bytecode program two layers up.
- **The program that never runs (step 7)** reframes "executor overhead". Init built a program, validated it, direct-threaded it, and then a `steps_len == 3` test discarded it. On a short OLTP statement that is the dominant expression-layer cost, and it is per *query*.
- **Where it will break.** `ExecInitNode` outside a real executor run needs a live snapshot and will trip on anything requiring `ExecutorStart`'s full setup; start with `SELECT` over one table and add joins only once the simple case disassembles. A parallel plan's `Gather` child initialises in the leader only. And if `jit_above_cost` is crossed, there is nothing to disassemble — which is itself the finding, and the reason step 1 prints `state->flags` before anything else.

### The measurements this would settle

Three of §5.2's unpaid claims become reachable once the disassembler works, and all three are honest open questions rather than things this document asserts:

1. **Does the `ExecJust*` path pay for itself?** Compare `SELECT a FROM t` against `SELECT a+0 FROM t` — identical output, one extra step, which pushes `steps_len` to 4 and forces the full interpreter. The difference is the fast path's entire value, and it is measurable with `pgbench -f` at a fixed row count.
2. **What does direct threading buy?** It cannot be toggled at runtime; it needs a second build with `EEO_USE_COMPUTED_GOTO` undefined. That is a real afternoon, and the honest statement is that the 2–3× claims in the literature are about interpreter dispatch in general, not about this file.
3. **What is `last_var`'s cost curve?** Steps 5 and 8 together give deform cost as a function of attribute count on a real heap tuple, which is the measurement lessons 02–04 implied and never took.

---

## Where This Breaks Down

- **A capstone is a map, and a map is not the territory.** Every number in §1 and §3 was measured by a lesson under one configuration (§5.3) in one container, and several — the parallel worker ladder, the 21-arm callback census — are closed-form in `relpages` or in SQL shape and will move with either. Treat them as *reproducible procedures with recorded results*, not as constants.
- **§2 is a read, not a measurement.** Said once in §5.2 and worth repeating here because it is the section most likely to be quoted: nothing in the expression layer was timed. The claims about branch prediction and fast-path value are PostgreSQL's own, cited.
- **This image's `debug_assertions = off` makes a whole class of claim unavailable.** Lesson 35 established it and §2.3 relies on it: the `Assert` guarding `tts_nvalid` and the 39 guarding `TableAmRoutine` are absent from the binary. **Any statement anywhere in this track about an assertion firing is false by construction**, and a reader who moves to a debug build will see behaviour this track could not.
- **Thirty-five lessons is not PostgreSQL.** Unread, by name: the whole of `src/backend/parser` and `src/backend/rewrite`; GiST, GIN, SP-GiST and BRIN beyond their `amparallelvacuumoptions` byte; `nodeAgg.c`'s hash-aggregate spill path (150 KB, the largest unread executor file); `nodeHash.c`'s batching; `tuplesort.c` entirely; background workers and `autovacuum.c`'s scheduling; partitioning beyond `execPartition.c`'s name; two-phase commit; and all of `src/backend/jit`, which is the natural sequel to §2 and never opened.
- **The register is blocked and will stay blocked.** §4. The engine has twenty-three places where it reports less than it knows, and this log's contribution to fixing them is zero until a person posts.

## Further Study

- [`src/backend/executor/README` at `c0534eb0`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/README) — the design rationale for §2 in the authors' own words, including the three reasons for a flat step array and the `EEOP_DONE` sentinel argument. Read it before `execExpr.c`, not after.
- [`src/include/executor/execExpr.h` at `c0534eb0`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/executor/execExpr.h) — the whole instruction set in one file; the enum at L65 and the 64-byte struct at L268 are the two things to read first.
- [`ExecBuildAggTrans`, `execExpr.c` L3438](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c#L3438) — the six transition opcodes chosen at compile time (§2.2's last row); the single best illustration of the "pay for the branch once" principle in the engine.
- [Tournament trees in k-way merge](https://maksimkita.com/blog/k-way-merge.html) — this day's Daily Diff deep dive, and the reason it is here rather than only in the digest: it is the measured counter-argument to the textbook structure behind `MergeAppend` and `Gather Merge`, and it is the first thing the next track will need.

## Next Steps

1. **Build `exprdis` (§6).** Steps 1–7 are an afternoon; step 6 alone justifies it.
2. **Write the extended-statistics-vs-local-clustering lesson** that §5.1 names as the most valuable unwritten PostgreSQL entry. It is the direct sequel to §3.2 and needs no new tooling.
3. **Post the `spill_bytes` finding** (§4). One person, one email, one patch. Everything else in the register can wait behind it.
4. **Read `src/backend/jit`.** §2 is half the story: the step list exists in the shape it does so that a JIT can consume it, and the track never looked at the consumer.
5. **Do not reopen PostgreSQL to tidy §5.1.** Those items are abandoned on purpose; a new track starts tomorrow and re-owning them would be the thing this log's handover discipline exists to prevent.

## Sources

Every link was read during this run, at commit `c0534eb02de050ac1035ad7b3ad7c3f02980f153` (`REL_16_16`) for PostgreSQL source.

- https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExprInterp.c
- https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execExpr.c
- https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/executor/execExpr.h
- https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/README
- https://maksimkita.com/blog/k-way-merge.html
- https://tdd.cat/archive
- https://tdd.cat/2026-12-22/

## Takeaways

- **An expression in PostgreSQL is a bytecode program, not a tree** — 94 opcodes, one 64-byte cacheline per instruction by rule, compiled once per query by a one-pass compiler that backpatches its own jumps and terminates on a sentinel so the loop never tests for the end.
- **The dataflow graph is encoded as pointer aliasing decided at init.** `a + b` copies nothing: the two `Var` steps write straight into the function step's argument slots.
- **The engine pays for a branch once, by choosing a different instruction** — six aggregate transition opcodes, three opcodes per boolean connective, a dedicated `EEOP_QUAL` so SQL's three-valued logic collapses to two. Then it goes further and skips the VM entirely: `steps_len == 3` means a trivial projection executes zero bytecode instructions.
- **The hot path is a mutable function pointer in at least four places** — `ExecProcNode`, `evalfunc`, `evalfunc_private`, `rd_tableam` — which is exactly why so little of this engine is visible in `EXPLAIN`. By the time a tuple moves, the decisions are addresses.
- **The same engine enforces one interface at compile time and another not at all.** `StaticAssertDecl` keeps 94 opcodes aligned with their dispatch table in every build; 39 `Assert()`s keep `TableAmRoutine`'s 37 mandatory callbacks honest in no shipped build. The expression VM's contract exists; the AM's does not.
- **A table access method's slot-type choice deletes an instruction from a program two layers above it.** `ExecComputeSlotInfo`'s last three lines are the tightest cross-layer coupling the track found, and it is unobservable from both ends.
- **The recurring failure mode is a correct mechanism with a wrong summary** — `pg_stats.correlation`, `tbm_intersect`'s `exact`, `spill_bytes` — and it is the expensive kind, because it passes every test.
- **Say what you did not do.** Four debts: one paid as a read and labelled as a read, one blocked on a human and left blocked, one list formally abandoned with reasons, one configuration deliberately untouched so that thirty-five lessons' numbers stay comparable.
