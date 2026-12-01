<!--
entry-meta
date: 2026-12-01
type: lesson
track: PostgreSQL
lesson: 14
category: Database Internals
title: Snapshots: SnapshotData's xmin/xmax/xip, and HeapTupleSatisfiesMVCC's decision order
slug: postgres-snapshots-mvcc-visibility
-->

# Snapshots: `SnapshotData`'s `xmin`/`xmax`/`xip`, and `HeapTupleSatisfiesMVCC`'s decision order

**2026-12-01 · PostgreSQL Track · Lesson 14 of 35**

## Where This Fits

- **Lesson 13 established** where an xid comes from (`ShmemVariableCache->nextXid` under `XidGenLock`), that assignment is lazy, and that the durable record of its outcome is two bits in `pg_xact` — with the measured conclusion that `TRANSACTION_STATUS_IN_PROGRESS` (`0x00`) **is not a state, it is the absence of one**: an explicit `ROLLBACK` writes `0x02`, a `kill -9` writes nothing at all, and the bits stay `0x00` forever ([lesson 13](../../11/2026-11-30-postgres-xid-assignment-pg-xact/README.md)). It deliberately left `latestCompletedXid` and `xactCompletionCount` untouched.
- **This lesson adds the second oracle** that `0x00` forces you to have. It is the ProcArray, and the object you build from it is a snapshot: three numbers and an array, built in one pass under a shared `ProcArrayLock`. Then it walks `HeapTupleSatisfiesMVCC`'s decision ladder and shows exactly where the snapshot answers and where it has to fall back on lesson 13's two bits.
- **It sets up lesson 15** (hint bits), which exists because the fallback is expensive and the answer is stable once a transaction is done; and **lesson 19** (VACUUM), which needs the `MyProc->xmin` publication measured in §6 to decide what is removable.
- **Not in scope, by assignment:** `pg_subtrans`'s page/entry layout and combo CIDs (lesson 16) — §7 measures its *cost* from the outside and stops there; `pg_multixact` (lesson 17); `relfrozenxid` and freezing (lesson 18); SSI's `SERIALIZABLEXACT` and SIREAD locks (lesson 20); `pg_export_snapshot`'s file format and parallel-worker snapshot propagation (lesson 34).

**Source provenance.** `apt-get source postgresql-16`, version `16.15-0ubuntu0.24.04.1` — the same build the lab cluster runs, eighth run in a row. `deb-src` had to be re-enabled again, and the usual `sed 's/^Types: deb$/Types: deb deb-src/'` **silently did nothing** this time: the stanza comment in `ubuntu.sources` contains the string `deb-src`, so a `grep -q deb-src` guard reports success before the edit happens. Edit lines 32 and 40 by number instead. The Debian patch series is **still 14 entries**, extracted per file; the only backend C files it touches are `extension.c`, `dfmgr.c`, `guc_tables.c`, `llvmjit.c`, `bufmgr.c`, `procsignal.c`, `postgres.c` and `pgstat_database.c` — **none of the files below**.

Then the blob-SHA check: SHAs computed locally as `sha1("blob <len>NUL" + bytes)` and compared against upstream `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b`, read out of **eight directory listings** with `fields:["name","sha"]` so that no upstream file content entered the context. Fourteen files matched byte for byte:

| File | local = upstream blob | lines |
|---|---|---|
| `storage/ipc/procarray.c` | `c81c32d0` | 5263 |
| `utils/time/snapmgr.c` | `681ca822` | 2381 |
| `access/heap/heapam_visibility.c` | `a7160013` | 1790 |
| `utils/adt/xid8funcs.c` | `09500e63` | 528 |
| `access/transam/subtrans.c` | `62bb6101` | 391 |
| `access/transam/varsup.c` | `334adac0` | 678 |
| `access/transam/README` | `6de23787` | 913 |
| `utils/init/postinit.c` | `35aa077a` | 1322 |
| `include/utils/snapshot.h` | `583a667a` | 219 |
| `include/utils/snapmgr.h` | `980d37a1` | 181 |
| `include/access/transam.h` | `f5af6d30` | 375 |
| `include/storage/proc.h` | `e16ab4a2` | 466 |
| `include/storage/procarray.h` | `d8cae3ce` | 99 |
| `include/port/pg_lfind.h` | `59aa8245` | 130 |

`snapshot.h` was additionally pulled through `get_file_contents` directly and its reported blob SHA agreed with the locally computed one, which is the control on the method. Every permalink in Sources is that commit. Next patch-series re-verification is due at the Part IV boundary (lesson 20).

---

## 1. What a snapshot actually is

A snapshot is not a copy of anything. It is a **predicate over xids**, stored in three fields, that answers one question — *was this transaction running when I looked?* — and it answers it the same way every time it is asked, which is the whole point.

The contract is stated in two comment lines in `snapshot.h` and they are worth memorising because every later section is an elaboration of them:

```c
TransactionId xmin;         /* all XID < xmin are visible to me */
TransactionId xmax;         /* all XID >= xmax are invisible to me */
```

Flag the naming trap once: `xmin`/`xmax` on a *snapshot* have nothing to do with `t_xmin`/`t_xmax` on a *tuple header* (lesson 03). The tuple fields are the xids that created and destroyed a row version; the snapshot fields are the bounds of a search window. They meet only inside `HeapTupleSatisfiesMVCC`, which feeds the one into the other.

### The struct, field by field

`SnapshotData` is one struct serving seven jobs, and the file says so — a `TODO` at `snapshot.h:135-137` proposes splitting it with a `NodeTag`. For an MVCC snapshot the fields divide cleanly:

| Field | Type | Role in an MVCC snapshot |
|---|---|---|
| `snapshot_type` | `SnapshotType` | `SNAPSHOT_MVCC` = 0. Seven values; replaced a per-AM callback so one snapshot can serve several table AMs. |
| `xmin` | `TransactionId` | Lower bound. Every xid below it is **finished** — committed or aborted, the snapshot does not say which. |
| `xmax` | `TransactionId` | Upper bound, always `latestCompletedXid + 1`. Every xid at or above it counts as **running**. |
| `xip` / `xcnt` | `TransactionId *` / `uint32` | The running **top-level** xids in `[xmin, xmax)`. The comment guarantees `xmin <= xip[i] < xmax`. |
| `subxip` / `subxcnt` | `TransactionId *` / `int32` | Running **sub**-xids. Guaranteed `>= xmin`; deliberately *not* filtered against `xmax`. |
| `suboverflowed` | `bool` | At least one backend had more live subxids than its PGPROC cache holds, so `subxip` is incomplete. This flips the lookup algorithm. |
| `takenDuringRecovery` | `bool` | On a standby all xids go into `subxip` and `xip` is left empty, which also flips the lookup algorithm. |
| `curcid` | `CommandId` | Intra-transaction cutoff: within my own xact, `cid < curcid` is visible. This is what makes `UPDATE` not see its own output. |
| `active_count` / `regd_count` / `ph_node` | `uint32` / `uint32` / `pairingheap_node` | Snapshot-manager bookkeeping. §6 is entirely about these three. |
| `snapXactCompletionCount` | `uint64` | The value of `ShmemVariableCache->xactCompletionCount` when it was built. §4 is entirely about this one. |
| `vistest` / `speculativeToken` / `whenTaken` / `lsn` / `copied` | — | Not used by `SNAPSHOT_MVCC`; `vistest` belongs to `SNAPSHOT_NON_VACUUMABLE`, `speculativeToken` to `SNAPSHOT_DIRTY`. |

Three things follow immediately, and all three get measured below:

1. **The snapshot cannot distinguish committed from aborted.** It only says *running* or *finished*. Deciding which kind of finished requires `pg_xact` — lesson 13's two bits. The division of labour is the subject of §5.
2. **`xmin` is an optimisation, not a definition.** `snapshot.h:152-154` says so outright: it "is stored as an optimization to avoid needing to search the XID arrays for most tuples." The authoritative content is `xip` plus the `>= xmax` rule.
3. **Top-level and sub-transaction xids live in separate arrays with different guarantees.** That asymmetry is the source of the worst cost cliff in the whole mechanism (§7).

---

## 2. Building one: `GetSnapshotData` in a single shared-lock pass

`GetSnapshotData` ([`procarray.c:2201`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c#L2201)) is the only place a normal MVCC snapshot is built. Its shape is: allocate once per backend, take `ProcArrayLock` **shared**, loop the whole array once, release, then update some globals.

### The allocation happens once per `SnapshotData`, forever

```c
if (snapshot->xip == NULL)
{
    snapshot->xip = (TransactionId *)
        malloc(GetMaxSnapshotXidCount() * sizeof(TransactionId));
    ...
    snapshot->subxip = (TransactionId *)
        malloc(GetMaxSnapshotSubxidCount() * sizeof(TransactionId));
}
```

Plain `malloc`, not `palloc` — these arrays must outlive any memory context, because `CurrentSnapshotData` is a file-scope static reused for the life of the backend. The comment is candid that the sizing is "usually overkill": `maxProcs` would do for `numProcs`, but reading `numProcs` needs the lock.

The two sizes are exported functions over shared-memory constants:

- `GetMaxSnapshotXidCount()` returns `procArray->maxProcs`, which is `PROCARRAY_MAXPROCS` = `MaxBackends + max_prepared_xacts` ([`procarray.c:384`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c#L384)).
- `GetMaxSnapshotSubxidCount()` returns `TOTAL_MAX_CACHED_SUBXIDS` = `(PGPROC_MAX_CACHED_SUBXIDS + 1) * PROCARRAY_MAXPROCS` ([`procarray.c:402-403`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c#L402-L403)), with `PGPROC_MAX_CACHED_SUBXIDS` = 64 and the comment `/* XXX guessed-at value */` ([`proc.h:38`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/storage/proc.h#L38)).

`MaxBackends` itself is four GUCs plus one, computed once in `InitializeMaxBackends` ([`postinit.c:567-568`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/init/postinit.c#L567-L568)) — `MaxConnections + autovacuum_max_workers + 1 + max_worker_processes + max_wal_senders`, where the extra 1 is the autovacuum launcher. **Measured on this cluster** (`max_connections` 100, `autovacuum_max_workers` 3, `max_worker_processes` 8, `max_wal_senders` 10, `max_prepared_transactions` 0):

| Quantity | Value |
|---|---|
| `MaxBackends` | 122 |
| `PROCARRAY_MAXPROCS` | 122 |
| `snapshot->xip` | 122 × 4 = **488 bytes** |
| `TOTAL_MAX_CACHED_SUBXIDS` | 65 × 122 = 7,930 entries |
| `snapshot->subxip` | 7,930 × 4 = **31,720 bytes** |
| per-`SnapshotData` malloc | **32,208 bytes** |

Each backend pays that 32 KB for `CurrentSnapshotData`, again for `SecondarySnapshotData` and again for `CatalogSnapshotData`, irrespective of how many transactions are actually running. Bounded, one-time, never freed.

### `xmax` is not computed, it is read

```c
latest_completed = ShmemVariableCache->latestCompletedXid;
...
/* xmax is always latestCompletedXid + 1 */
xmax = XidFromFullTransactionId(latest_completed);
TransactionIdAdvance(xmax);
```

The correctness of that one line is the subject of `access/transam/README` lines 246-294, which lesson 13 reserved for today. The requirement is stated formally:

> "if a snapshot A considers transaction X as committed, and any of transaction X's snapshots considered transaction Y as committed, then snapshot A must consider transaction Y as committed"

and what the implementation actually enforces is **stronger** and much simpler to reason about:

> "we do not allow any transaction to exit the set of running transactions while a snapshot is being taken"

The mechanism is an asymmetric lock. `GetSnapshotData` takes `ProcArrayLock` **shared**, so any number of backends build snapshots in parallel. `ProcArrayEndTransaction` takes it **exclusive** while it clears `ProcGlobal->xids[]` *and* advances `latestCompletedXid` — both under the same acquisition, which is what licenses `latestCompletedXid + 1` as a safe `xmax`: there can be no transaction at or above that value the snapshot would need to treat as completed. The README notes the commit-group optimisation on top ("one backend take ProcArrayLock and clear the XIDs of multiple processes at once") and that the rule **only binds transactions that have an xid** — a read-only transaction ends without touching `ProcArrayLock` at all, which is the pay-off for lesson 13's lazy assignment.

The assignment half belongs to lesson 13's `GetNewTransactionId`: the new xid must reach the shared ProcArray *before* `XidGenLock` is released, so that "all top-level XIDs <= latestCompletedXid are either present in the ProcArray, or not running anymore". The README is explicit that subxids get only "present or the overflow flag is set" — and that weaker guarantee is exactly what §7 prices.

**Measured (E1).** Session A assigns xid 1244 and commits; session B's next snapshot is `1245:1245:` and `pg_snapshot_xmax()` is 1245. `latestCompletedXid` is 1244, `xmax` is 1245, with nothing in between.

### The loop, and its four ways to skip you

With the lock held, one pass over `pgxactoff` 0..`numProcs-1`, reading from `ProcGlobal->xids`, `ProcGlobal->subxidStates` and `ProcGlobal->statusFlags` — three dense parallel arrays rather than pointer-chasing into `PGPROC`, which is why this loop is cheap. A proc is **skipped** on any of:

1. `xid == InvalidTransactionId` — no xid assigned, so no subxids either. Marked `likely()`, and on a read-mostly cluster it is the common case. This is lesson 13's lazy assignment paying off a second time.
2. `pgxactoff == mypgxactoff` — **my own xid is never put in my own snapshot.** It is folded into `xmin` before the loop ("take own xid into account, saves a check inside the loop"), but never into `xip`.
3. `!NormalTransactionIdPrecedes(xid, xmax)` — "such transactions will be treated as running anyway (and any sub-XIDs will also be >= xmax)". The `>= xmax` rule covers them for free, so recording them would be wasted space.
4. `statusFlags & (PROC_IN_LOGICAL_DECODING | PROC_IN_VACUUM)` — logical decoding manages its xmin separately, and a lazy `VACUUM` must not hold back everyone else's `xmin` horizon.

Rule 3 is not an edge case, it is what you hit first in a quiet cluster. **Measured (E2):** A opens a transaction and is assigned 1245. B's snapshot is `1245:1245:` — `xcnt` is **0**, A's xid appears nowhere, and yet `pg_visible_in_snapshot(1245, …)` is `f` and `pg_xact_status(1245)` is `in progress`. The xid is exactly equal to `xmax`, so rule 3 fires and the `>= xmax` rule does the work.

**Measured (E2b):** let one *unrelated* transaction commit, pushing `latestCompletedXid` past 1245, and B's next snapshot is `1245:1247:1245` — the same still-open xid, now below `xmax`, is materialised into `xip`. Nothing about A changed. **(E2c)** with three concurrent writers open: `1245:1250:1245,1247,1248`, `xcnt` 3, `xmin` 1245. That is the entire structure in one string.

The xid itself is read exactly once, through `UINT32_ACCESS_ONCE`, with a pointed `/* Fetch xid just once - see GetNewTransactionId */`. Lesson 13's `pg_write_barrier` on the assignment side is the other end of that contract; re-reading the slot would be a correctness bug, not a performance one.

### Copying subxids, and the read barrier

```c
if (subxidStates[pgxactoff].overflowed)
    suboverflowed = true;
else
{
    int nsubxids = subxidStates[pgxactoff].count;
    if (nsubxids > 0)
    {
        pg_read_barrier();  /* pairs with GetNewTransactionId */
        memcpy(snapshot->subxip + subcount,
               proc->subxids.xids, nsubxids * sizeof(TransactionId));
        subcount += nsubxids;
    }
}
```

Three deliberate choices here. `nsubxids` is fetched once because "the other backend can add more subxids concurrently, but cannot remove any" — a monotone array is safe to `memcpy` under a shared lock as long as you fix the length first, and any subxid added after that read "must postdate `xmax`" and is therefore covered by rule 3. The `pg_read_barrier()` pairs with the write barrier in `GetNewTransactionId` ([`varsup.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c)) so the count is never observed ahead of the slot it describes. And subxids are **not** filtered against `xmax`, because "it seems better not to do that much work while holding the ProcArrayLock" — the filtering is pushed into the reader instead.

Once `suboverflowed` is set, subxid collection stops for the rest of the loop: there is no point, since the array is already known incomplete.

### Publishing `xmin`, still under the lock

```c
if (!TransactionIdIsValid(MyProc->xmin))
    MyProc->xmin = TransactionXmin = xmin;
```

This is the line VACUUM depends on. `MyProc->xmin` is this backend's advertised horizon; it is set **only if not already set**, so within a transaction the *oldest* snapshot's `xmin` is what is published, and it is set inside the lock so `ComputeXidHorizons` cannot observe a backend with live snapshots and no `xmin`. Clearing it is the snapshot manager's job, and that is §6.

```mermaid
flowchart TD
    START["GetSnapshotData(snapshot)"] --> ALLOC{"snapshot-&gt;xip == NULL ?"}
    ALLOC -- yes --> MALLOC["malloc GetMaxSnapshotXidCount()*4 = 488 B<br/>malloc GetMaxSnapshotSubxidCount()*4 = 31,720 B<br/>(plain malloc: outlives every memory context)"]
    ALLOC -- no --> LOCK
    MALLOC --> LOCK["LWLockAcquire(ProcArrayLock, LW_SHARED)"]

    LOCK --> REUSE{"GetSnapshotDataReuse():<br/>xactCompletionCount unchanged ?"}
    REUSE -- yes --> FAST["refresh curcid + refcounts<br/>re-publish MyProc-&gt;xmin<br/>release lock, return"]
    REUSE -- no --> READ["latest_completed = ShmemVariableCache-&gt;latestCompletedXid<br/>curXactCompletionCount = ...-&gt;xactCompletionCount<br/>xmax = latest_completed + 1<br/>xmin = xmax, then fold in my own xid"]

    READ --> REC{"RecoveryInProgress() ?"}
    REC -- "yes (standby)" --> KA["KnownAssignedXidsGetAndSetXmin() -&gt; subxip<br/>xip left EMPTY"]
    REC -- no --> LOOP["for pgxactoff in 0..numProcs-1<br/>read ProcGlobal-&gt;xids[] via UINT32_ACCESS_ONCE"]

    LOOP --> S1{"xid == Invalid ?"}
    S1 -- "yes: no xid, no subxids" --> SKIP["skip"]
    S1 -- no --> S2{"pgxactoff == mypgxactoff ?"}
    S2 -- "yes: own xid never in own xip" --> SKIP
    S2 -- no --> S3{"xid &gt;= xmax ?"}
    S3 -- "yes: covered by the &gt;= xmax rule" --> SKIP
    S3 -- no --> S4{"statusFlags has<br/>PROC_IN_LOGICAL_DECODING<br/>or PROC_IN_VACUUM ?"}
    S4 -- yes --> SKIP
    S4 -- no --> TAKE["xmin = min(xmin, xid)<br/>xip[count++] = xid"]
    TAKE --> SUB{"subxidStates[off].overflowed ?"}
    SUB -- yes --> OVF["suboverflowed = true<br/>stop collecting subxids"]
    SUB -- no --> CPY["pg_read_barrier()<br/>memcpy count entries from proc-&gt;subxids.xids"]

    SKIP --> LOOP
    OVF --> LOOP
    CPY --> LOOP

    LOOP --> PUB["if MyProc-&gt;xmin invalid:<br/>MyProc-&gt;xmin = TransactionXmin = xmin<br/>(still inside the lock)"]
    KA --> PUB
    PUB --> UNLOCK["LWLockRelease(ProcArrayLock)"]
    UNLOCK --> GV["advance GlobalVis{Shared,Catalog,Data,Temp}Rels<br/>RecentXmin = xmin"]
    GV --> STORE["store xmin, xmax, xcnt, subxcnt, suboverflowed,<br/>snapXactCompletionCount, curcid; refcounts = 0"]
```

---

## 3. The recovery shape, in one paragraph

On a hot standby there is no ProcArray full of local backends to read, so the whole loop is replaced by `KnownAssignedXidsGetAndSetXmin(snapshot->subxip, &xmin, xmax)` and **every** xid — top-level or sub — goes into `subxip`, leaving `xip` empty. The comment explains the choice as a deliberate simplification: "In recovery we don't know which xids are top-level and which are subxacts, a design choice that greatly simplifies xid processing", and `subxip` is chosen because "this is by far the bigger array" (7,930 entries against 122 here — a 65× difference). The cost is that `XidInMVCCSnapshot` needs a second code path, which the comment acknowledges: "Either way we need to change the way XidInMVCCSnapshot() works depending upon when the snapshot was taken". This is the one place where a `bool` on the snapshot changes the meaning of its arrays rather than just their contents, and it is why `takenDuringRecovery` is stored at all.

---

## 4. Not building one: `snapXactCompletionCount`

The cheapest snapshot is the one you do not build. `GetSnapshotDataReuse` ([`procarray.c:2119`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c#L2119)) runs first, with `ProcArrayLock` already held, and its entire test is one `uint64` comparison:

```c
if (unlikely(snapshot->snapXactCompletionCount == 0))
    return false;
curXactCompletionCount = ShmemVariableCache->xactCompletionCount;
if (curXactCompletionCount != snapshot->snapXactCompletionCount)
    return false;
```

The argument for why that is sufficient is the same README rule from §2, run backwards, and the code spells it out: the set of xids considered running cannot change while `ProcArrayLock` is held; snapshot contents depend only on transactions that have xids; and `xactCompletionCount` is incremented whenever such a transaction finishes, **while holding `ProcArrayLock` exclusively**. So an unchanged counter is proof that rebuilding "the hard way would result in the same snapshot contents".

What the reuse path still does: refresh `curcid` via `GetCurrentCommandId(false)`, reset `active_count`/`regd_count`/`copied`, and re-publish `MyProc->xmin`. The comment justifies the last one carefully — none of the rows visible under the snapshot "could already have been removed (that'd require the set of running transactions to change)", and re-entering the same `xmin` "fulfills the requirement that concurrent `GetSnapshotData()` calls yield the same xmin".

`xactCompletionCount` lives in `VariableCacheData` next to `latestCompletedXid` ([`transam.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/transam.h)), which is the pairing lesson 13 flagged and left alone. Note the resolution: it is a **global** counter, not per-snapshot or per-relation. One commit anywhere in the cluster invalidates every cached snapshot everywhere. On a busy cluster the reuse path essentially never fires; on an idle read-mostly one it fires almost always, and a `SELECT` in READ COMMITTED gets its per-statement snapshot for the price of a shared `LWLockAcquire` and a 64-bit load.

---

## 5. Reading one: the three-step test, and who answers what

### `XidInMVCCSnapshot`

Despite being the core of heap visibility, this function lives in `snapmgr.c:2287` ([permalink](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/time/snapmgr.c#L2287)), not in `heapam_visibility.c`, and it is declared in `snapmgr.h:167`. It returns **true for still-in-progress**, which is the opposite polarity from the SQL function that mirrors it, so read the sign carefully.

```c
/* Any xid < xmin is not in-progress */
if (TransactionIdPrecedes(xid, snapshot->xmin))
    return false;
/* Any xid >= xmax is in-progress */
if (TransactionIdFollowsOrEquals(xid, snapshot->xmax))
    return true;
```

Those two lines are the "quick range check to eliminate most XIDs without looking at the xip arrays", and the comment proves the check stays valid even for subxids that will later be converted to their parent: "a subxact with XID < xmin has surely also got a parent with XID < xmin, while one with XID >= xmax must belong to a parent that was not yet committed at the time of this snapshot."

Only in the window `[xmin, xmax)` do the arrays get searched, and the order depends on `suboverflowed`:

- **Not overflowed** — `subxip` is complete, so search it first with `pg_lfind32`; on a miss fall through to `xip`. Two linear scans, no external lookups.
- **Overflowed** — `subxip` is useless. Convert to top level with `SubTransGetTopmostTransaction(xid)`, then re-test against `xmin` ("we might now have an xid < xmin, so recheck to avoid an array scan. No point in rechecking xmax"), then search `xip` only.

`pg_lfind32` is not a naive loop. [`pg_lfind.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/port/pg_lfind.h) broadcasts the key into a `Vector32` and compares **four vector registers per iteration** — 16 `uint32` per iteration on SSE2 — with a comment recording that the 4-register block "is ~40% faster than using a block of two registers", then combines the four results with two `OR`s and one `vector32_is_highbit_set`. Under `USE_ASSERT_CHECKING` it pre-computes the scalar answer and asserts against it. There is no binary search and no sorting: `xip` is in ProcArray order, and at 122 entries maximum a vectorised scan wins outright.

```mermaid
flowchart TD
    Q["XidInMVCCSnapshot(xid, snapshot)<br/>returns TRUE = still in progress"] --> A{"xid &lt; snapshot-&gt;xmin ?"}
    A -- yes --> F1["return false<br/>FINISHED (committed or aborted —<br/>the snapshot does not know which)"]
    A -- no --> B{"xid &gt;= snapshot-&gt;xmax ?"}
    B -- yes --> T1["return true<br/>RUNNING (started after I looked)"]
    B -- no --> R{"snapshot-&gt;takenDuringRecovery ?"}

    R -- "no (primary)" --> O{"snapshot-&gt;suboverflowed ?"}
    O -- no --> L1["pg_lfind32(xid, subxip, subxcnt)<br/>SIMD: 4 registers, 16 uint32 per iteration"]
    L1 -- found --> T2["return true"]
    L1 -- "not found" --> L2["pg_lfind32(xid, xip, xcnt)"]
    L2 -- found --> T3["return true"]
    L2 -- "not found" --> F2["return false"]

    O -- yes --> SUB["xid = SubTransGetTopmostTransaction(xid)<br/>walks the parent chain in pg_subtrans,<br/>one SLRU page lookup per level"]
    SUB --> RE{"converted xid &lt; xmin ?"}
    RE -- yes --> F3["return false"]
    RE -- no --> L3["pg_lfind32(xid, xip, xcnt)"]
    L3 -- found --> T4["return true"]
    L3 -- "not found" --> F4["return false"]

    R -- "yes (standby)" --> SO{"snapshot-&gt;suboverflowed ?"}
    SO -- yes --> SUB2["SubTransGetTopmostTransaction(xid), then recheck xmin"]
    SO -- no --> L4
    SUB2 --> L4["pg_lfind32(xid, subxip, subxcnt)<br/>xip is empty on a standby"]
    L4 -- found --> T5["return true"]
    L4 -- "not found" --> F5["return false"]
```

### The division of labour, made visible

Here is the part that is easy to state and easy to get wrong: **the snapshot answers "was it running", `pg_xact` answers "did it commit", and you need both.** PostgreSQL exposes each half separately in SQL, which makes the split measurable rather than assertable.

`pg_visible_in_snapshot(xid8, pg_snapshot)` is the snapshot half. Its implementation, `is_visible_fxid` ([`xid8funcs.c:226-254`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/adt/xid8funcs.c#L226-L254)), is the three-step test with the polarity flipped and **no clog lookup anywhere**:

```c
if (FullTransactionIdPrecedes(value, snap->xmin))      return true;   /* finished */
else if (!FullTransactionIdPrecedes(value, snap->xmax)) return false;  /* running */
#ifdef USE_BSEARCH_IF_NXIP_GREATER
else if (snap->nxip > USE_BSEARCH_IF_NXIP_GREATER)     /* 30 */
    return bsearch(...) ? false : true;
#endif
else { linear scan of snap->xip; found -> false; }
```

Two differences from the real thing matter, because both are easy to mistake for documentation of the engine. The SQL type **does** bsearch above 30 entries (the real `XidInMVCCSnapshot` never does), which it can afford because `pg_current_snapshot` calls `sort_snapshot()` so the xids are "guaranteed to be in ascending order", which also "removes any duplicate xips" — needed for the transient two-phase-commit state where a backend and its dummy PGPROC hold the same xid. And `pg_current_snapshot` copies `cur->xip` only; its header comment says plainly **"Note that only top-transaction XIDs are included in the snapshot."** The textual `xmin:xmax:xip_list` is therefore *not* the snapshot the executor uses: `subxip`, `suboverflowed`, `curcid` and `takenDuringRecovery` are invisible from SQL.

`pg_xact_status(xid8)` is the other half, characterised in lesson 13: `in progress`, `committed` or `aborted`, where `aborted` covers both an explicit `ROLLBACK` and a crash, by inference from `0x00` plus a ProcArray cross-check. Run them against the same xid and the two halves come apart:

**Measured (E3) — a committed transaction that a snapshot must keep treating as running.** B takes a REPEATABLE READ snapshot: `1250:1250:`. A then assigns xid 1250 and **commits**. From inside B:

| Question | Answer |
|---|---|
| `pg_xact_status('1250')` — did it commit? | `committed` |
| `pg_visible_in_snapshot('1250', '1250:1250:')` — was it running? | `f` |
| B's `pg_current_snapshot()` on re-read | `1250:1250:` (unchanged) |

The xid equals `xmax`, so step 2 of the test fires and will fire forever. `pg_xact` says committed, the snapshot says invisible, and the snapshot wins. This is the entire guarantee of REPEATABLE READ expressed as one integer comparison.

**Measured (E4) — the reverse: an aborted transaction the snapshot calls "not running".** A assigns xid 1251 and rolls back. B's snapshot is `1253:1253:`:

| Question | Answer |
|---|---|
| `pg_xact_status('1251')` | `aborted` |
| `pg_visible_in_snapshot('1251', …)` | `t` |

`t` here means *finished*, not *its rows are visible*. The xid is below `xmin`, so the snapshot discharges it as "not running" and declines to say more: below `xmin`, committed and aborted are indistinguishable. **That indistinguishability is precisely why `HeapTupleSatisfiesMVCC` cannot stop at the snapshot.**

### `HeapTupleSatisfiesMVCC`'s decision order

[`heapam_visibility.c:962`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam_visibility.c#L962). The function is one long ladder with two halves — *was this row version ever created?* then *was it destroyed?* — and the order is not arbitrary: every rung is cheaper than the one below it.

**The `t_xmin` half.** The outer test is `HeapTupleHeaderXminCommitted(tuple)`, an infomask bit, i.e. free. If it is set, the only remaining question is whether the committed inserter is nonetheless in *my* snapshot's running set, and even that is skipped when the tuple is frozen:

```c
if (!HeapTupleHeaderXminFrozen(tuple) &&
    XidInMVCCSnapshot(HeapTupleHeaderGetRawXmin(tuple), snapshot))
    return false;        /* treat as still in progress */
```

If the hint bit is *not* set, the ladder runs: `HeapTupleHeaderXminInvalid` (bit, free) → the two pre-9.0 `HEAP_MOVED_OFF`/`HEAP_MOVED_IN` upgrade branches → `TransactionIdIsCurrentTransactionId` (backend-local, no shared memory) → `XidInMVCCSnapshot` (snapshot arrays, no shared memory, no I/O) → **only then** `TransactionIdDidCommit` (lesson 13: the one-element cache, else `pg_xact` through the SLRU). The two outcomes of that last call both write a hint bit, `HEAP_XMIN_COMMITTED` or `HEAP_XMIN_INVALID` — and *that* is lesson 15's entire subject.

The `TransactionIdIsCurrentTransactionId` branch is where `curcid` earns its place: `HeapTupleHeaderGetCmin(tuple) >= snapshot->curcid` means "inserted after scan started" and the row is invisible to me even though I inserted it.

The header comment states the ordering policy outright, and it is the single most useful paragraph in the file:

> "we will not update the tuple status hint bits if the inserting/deleting transaction is still running according to our snapshot, even if in reality it's committed or aborted by now. This is intentional. Checking the true transaction state would require access to high-traffic shared data structures, creating contention we'd rather do without, and **it would not change the result of our visibility check anyway**."

That last clause is the justification for the whole ordering: when the snapshot already decides the outcome, the true state is *irrelevant*, so asking for it is pure cost. The comment goes on to record that the old code did the opposite — `TransactionIdIsInProgress` on every call, "to no avail, as long as the inserting/deleting transaction was still running — which was more cycles and more contention on ProcArrayLock". This is also where lesson 13's handoff lands: the pair of oracles a visibility check needs is `XidInMVCCSnapshot` *then* `TransactionIdDidCommit`, and the ProcArray-based `TransactionIdIsInProgress` has been deliberately removed from this path.

**The `t_xmax` half** runs only after `/* by here, the inserting transaction has committed */`, and short-circuits twice before looking at any xid: `HEAP_XMAX_INVALID` → visible; `HEAP_XMAX_IS_LOCKED_ONLY` → visible (lesson 12 — a locker is not a deleter). Then `HEAP_XMAX_IS_MULTI` routes through `HeapTupleGetUpdateXid` to pull the one real updater out of the MultiXact (lesson 17 owns the internals), and the same ladder repeats: current-xact → snapshot → `TransactionIdDidCommit`.

The polarity inverts on this side, which is the classic reading trap: on the `t_xmin` side `XidInMVCCSnapshot` returning true means **invisible** (creator still running), while on the `t_xmax` side it means **visible** (destroyer still running, so my row version is still alive). Same call, opposite conclusion, because the question changed.

```mermaid
flowchart TD
    IN["HeapTupleSatisfiesMVCC(htup, snapshot, buffer)"] --> XC{"HeapTupleHeaderXminCommitted ?<br/>(infomask bit — free)"}

    XC -- no --> XI{"HeapTupleHeaderXminInvalid ?"}
    XI -- yes --> NO1["return false"]
    XI -- no --> MV{"HEAP_MOVED_OFF / HEAP_MOVED_IN ?<br/>(pre-9.0 upgrades only)"}
    MV -- yes --> XVAC["xvac branches:<br/>current-xact, then snapshot, then clog"]
    MV -- no --> CUR{"TransactionIdIsCurrentTransactionId(t_xmin) ?<br/>(backend-local)"}
    CUR -- yes --> CMIN{"HeapTupleHeaderGetCmin &gt;= snapshot-&gt;curcid ?"}
    CMIN -- yes --> NO2["return false<br/>inserted after my scan started"]
    CMIN -- no --> MINE["my own insert is visible:<br/>fall through to the xmax tests<br/>using cmax vs curcid"]
    CUR -- no --> SNAP1{"XidInMVCCSnapshot(t_xmin) ?"}
    SNAP1 -- yes --> NO3["return false<br/>inserter was running — NO hint bit written"]
    SNAP1 -- no --> CLOG1{"TransactionIdDidCommit(t_xmin) ?<br/>(lesson 13: cache, else pg_xact SLRU)"}
    CLOG1 -- yes --> H1["SetHintBits(HEAP_XMIN_COMMITTED)"]
    CLOG1 -- no --> H2["SetHintBits(HEAP_XMIN_INVALID)<br/>return false — aborted or crashed"]

    XC -- yes --> FRZ{"frozen, or<br/>XidInMVCCSnapshot(t_xmin) ?"}
    FRZ -- "in snapshot" --> NO4["return false<br/>committed, but not for me"]
    FRZ -- "frozen / not in snapshot" --> OK
    H1 --> OK["inserting transaction has committed"]
    MINE --> OK

    OK --> MX1{"HEAP_XMAX_INVALID ?"}
    MX1 -- yes --> YES1["return true"]
    MX1 -- no --> MX2{"HEAP_XMAX_IS_LOCKED_ONLY ?<br/>(lesson 12: locker, not deleter)"}
    MX2 -- yes --> YES2["return true"]
    MX2 -- no --> MX3{"HEAP_XMAX_IS_MULTI ?"}
    MX3 -- yes --> UPD["xmax = HeapTupleGetUpdateXid()<br/>(lesson 17 owns the MultiXact)"]
    MX3 -- no --> MX4{"HEAP_XMAX_COMMITTED ?"}
    UPD --> SNAP2
    MX4 -- no --> SNAP2{"current-xact ? then<br/>XidInMVCCSnapshot(t_xmax) ?"}
    SNAP2 -- "in snapshot" --> YES3["return true<br/>deleter still running — row still alive"]
    SNAP2 -- "not in snapshot" --> CLOG2{"TransactionIdDidCommit(t_xmax) ?"}
    CLOG2 -- yes --> NO5["SetHintBits(HEAP_XMAX_COMMITTED)<br/>return false — deleted"]
    CLOG2 -- no --> YES4["SetHintBits(HEAP_XMAX_INVALID)<br/>return true — deleter aborted"]
    MX4 -- yes --> SNAP3{"XidInMVCCSnapshot(t_xmax) ?"}
    SNAP3 -- yes --> YES5["return true"]
    SNAP3 -- no --> NO6["return false"]
```

---

## 6. When snapshots are taken, and when `MyProc->xmin` is released

`GetSnapshotData` is the builder; `GetTransactionSnapshot` ([`snapmgr.c:251`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/time/snapmgr.c#L251)) is the policy, and the policy is where isolation levels actually live.

```c
if (!FirstSnapshotSet)
{
    InvalidateCatalogSnapshot();
    if (IsolationUsesXactSnapshot())
    {
        CurrentSnapshot = IsolationIsSerializable()
            ? GetSerializableTransactionSnapshot(&CurrentSnapshotData)
            : GetSnapshotData(&CurrentSnapshotData);
        CurrentSnapshot = CopySnapshot(CurrentSnapshot);   /* must outlive the static */
        FirstXactSnapshot = CurrentSnapshot;
        FirstXactSnapshot->regd_count++;
        pairingheap_add(&RegisteredSnapshots, &FirstXactSnapshot->ph_node);
    }
    else
        CurrentSnapshot = GetSnapshotData(&CurrentSnapshotData);
    FirstSnapshotSet = true;
    return CurrentSnapshot;
}
if (IsolationUsesXactSnapshot())
    return CurrentSnapshot;          /* REPEATABLE READ / SERIALIZABLE: frozen */
InvalidateCatalogSnapshot();
CurrentSnapshot = GetSnapshotData(&CurrentSnapshotData);   /* READ COMMITTED: fresh */
```

Three details worth having by name. The REPEATABLE READ snapshot is **copied** out of `CurrentSnapshotData`, because that static will be overwritten by later calls — the copy, not the static, is what the transaction holds. It is then registered in `RegisteredSnapshots`, a **pairing heap ordered by `xmin`**, so the oldest `xmin` is always `pairingheap_first` in O(1). And `IsInParallelMode()` is a hard error here: "cannot take query snapshot during a parallel operation" — workers inherit, never acquire.

Lifetime is the mirror image, in `SnapshotResetXmin` ([`snapmgr.c:944`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/time/snapmgr.c#L944)):

```c
if (ActiveSnapshot != NULL)
    return;                               /* something is mid-query; keep xmin */
if (pairingheap_is_empty(&RegisteredSnapshots))
{
    MyProc->xmin = TransactionXmin = InvalidTransactionId;   /* release the horizon */
    return;
}
minSnapshot = pairingheap_container(SnapshotData, ph_node,
                                    pairingheap_first(&RegisteredSnapshots));
if (TransactionIdPrecedes(MyProc->xmin, minSnapshot->xmin))
    MyProc->xmin = TransactionXmin = minSnapshot->xmin;      /* advance it */
```

No lock is taken — "we assume that storing an Xid is atomic" — and `xmin` is recomputed only when the active stack is empty, which "allows us not to need to track which active snapshot is oldest". The comment records the rejected alternative: `GetOldestSnapshot()` would let active snapshots participate, but it "compares by LSN not xmin so it's not entirely clear that it's the same thing".

**Measured (E5)** — `pg_stat_activity.backend_xmin` *is* `MyProc->xmin`, so the lifetime is directly observable, provided you watch from a third backend (reading `pg_stat_activity` from the backend under test takes a snapshot and sets the very field you are trying to see as NULL — the first version of this experiment measured its own observer). With session A holding an open xid 1253 the whole time:

| Session B's state | `backend_xmin` |
|---|---|
| not in a transaction | `NULL` |
| `BEGIN ISOLATION LEVEL READ COMMITTED`, one query run, now idle in transaction | **`NULL`** |
| `BEGIN ISOLATION LEVEL REPEATABLE READ`, one query run, now idle in transaction | **1253** |
| after `COMMIT` | `NULL` |
| READ COMMITTED with an open `CURSOR` | **1253** |
| after `CLOSE cur` | `NULL` |

Every row is a line of `SnapshotResetXmin`. READ COMMITTED idle-in-transaction holds **no** horizon at all, because the statement's snapshot was neither active nor registered once the statement ended. REPEATABLE READ holds one for the whole transaction, because `FirstXactSnapshot` is in the pairing heap. And a READ COMMITTED session with an open cursor holds one *exactly as long as the cursor is open* — the portal registers a snapshot, so `pairingheap_is_empty` is false. The operational reading: "idle in transaction" is dangerous for VACUUM only when the transaction has a registered snapshot, and an unclosed cursor in an otherwise idle READ COMMITTED session pins the horizon just as hard as a REPEATABLE READ transaction does.

This also settles a discrepancy between two secondary sources read this run. Jan Nidzwetzki's post says the REPEATABLE READ snapshot is taken "when the transaction starts"; interdb's §5.5 says a transaction "obtains a snapshot only when its first SQL command is executed". The code is unambiguous: `GetTransactionSnapshot` is driven by `FirstSnapshotSet`, which flips on the first call, and `BEGIN` on its own calls nothing. interdb is right, and E5's first row demonstrates it — `BEGIN` alone leaves `backend_xmin` NULL.

---

## 7. What it costs, measured

### The subxid cliff

Everything above is linear and bounded except one branch: `suboverflowed`. Crossing 64 live subtransactions in **one** backend changes the lookup algorithm for **every other backend's** snapshot, from a vectorised array scan to a `pg_subtrans` chain walk.

Setup: session A opens a transaction, then 64 nested `SAVEPOINT`s each doing an `INSERT` (so each gets its own subxid — 64 exactly, the cap at [`varsup.c:244-249`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L244-L249), where the 65th assignment takes the `else` and sets `MyProc->subxidStatus.overflowed = substat->overflowed = true`), plus 500 rows in one subxact. An unrelated session commits to push `latestCompletedXid` past the subxids so they land inside `[xmin, xmax)` rather than being discharged by the `>= xmax` rule. An observer then runs `SELECT count(*)` — which must evaluate `HeapTupleSatisfiesMVCC` on every row and find all of them invisible.

| Observer's snapshot | Rows A sees | Rows observer sees | `pg_stat_slru` `Subtrans` `blks_hit` delta for the scan |
|---|---|---|---|
| `1479:1545:1479`, not overflowed | 1069 | 0 | **0** |
| `1479:1551:1479`, **overflowed** | 1069 | 0 | **69,984** |
| same scan repeated | 1069 | 0 | **69,984** |
| control, `SELECT 1` | — | — | 0 |

Zero against 69,984 for the same query over the same rows. The non-overflowed scan resolves every tuple inside `pg_lfind32` over `subxip`; the overflowed scan calls `SubTransGetTopmostTransaction` per tuple, and that function ([`subtrans.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/subtrans.c)) loops `SubTransGetParent` until the parent precedes `TransactionXmin`, with each level doing one `SimpleLruReadPage_ReadOnly`. Because `SAVEPOINT` without `RELEASE` **nests**, the deepest subxact sits 69 levels down, and 69,984 / 1069 rows = **65.5 SLRU page lookups per tuple** — i.e. the per-tuple cost is the subtransaction nesting depth, not a constant. It is all `blks_hit` (0 `blks_read`): the pages are resident, so this is pure CPU and `SubtransSLRULock` traffic, not I/O. That is the best case. The lookups are still real work, repeated on every scan, and no hint bit can cache them away because the transaction is still in progress.

The honest boundary: `pg_subtrans`'s page/entry layout, `SubTransSetParent`, and the SLRU sizing are lesson 16's. What is measured here is only the *cost at the snapshot boundary*, which is lesson 14's to own.

**Measurement gotcha, recorded so the next run does not lose an hour to it.** `pg_stat_slru` deltas for this experiment appear to be zero unless you wait. Backend stats are flushed by `pgstat_report_stat`, which bails out early if less than `PGSTAT_MIN_INTERVAL` = 1000 ms has passed since the pending stats accumulated ([`pgstat.c:121`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/activity/pgstat.c#L121) in this tree). Three successive attempts measured 0 against 0 before the sleep was added. `sleep 1.6` plus `pg_stat_clear_snapshot()` plus `stats_fetch_consistency = none` in the reading session, and the signal appears immediately.

### The rest of the bill

- **One snapshot per statement in READ COMMITTED.** Each is a shared `LWLockAcquire` plus an O(`numProcs`) loop — 122 iterations maximum here, almost all hitting the `likely(xid == InvalidTransactionId)` skip. Cheap, and `GetSnapshotDataReuse` removes even that when nothing committed.
- **32,208 bytes malloc'd per `SnapshotData`**, of which 31,720 is `subxip` that is empty in the overwhelming majority of real workloads.
- **`pg_current_snapshot()` sorts and de-duplicates** on every call (`sort_snapshot`), which the real snapshot never does. Do not use it to reason about ordering inside `xip`.

---

## Hands-On

Everything below ran on the lab cluster during this lesson. Concurrency is the whole point, so a single `psql -c` will not do: the harness drives several `psql` sessions over pipes and uses `\echo` as the end-of-result marker.

### 0. The harness (and why `\echo`)

```python
# harness.py
import subprocess, time
class S:
    def __init__(self):
        self.p = subprocess.Popen(["su","postgres","-c","psql -At -q -X"],
            stdin=subprocess.PIPE, stdout=subprocess.PIPE,
            stderr=subprocess.STDOUT, text=True, bufsize=1)
    def q(self, sql):
        m = "__M%d__" % time.time_ns()
        self.p.stdin.write(sql.strip().rstrip(';') + ";\n\\echo " + m + "\n")
        self.p.stdin.flush()
        r = []
        while True:
            l = self.p.stdout.readline().rstrip("\n")
            if l == m: return r
            r.append(l)
    def one(self, sql):
        r = self.q(sql); return r[-1] if r else ""
```

**What to look for:** the marker must be `\echo`, not `SELECT '__M__'`. A `SELECT` marker deadlocks the harness the first time any statement errors inside a transaction block, because the follow-up `SELECT` then fails with *current transaction is aborted* and the marker line never arrives. `\echo` is a psql meta-command and prints regardless of transaction state. Two of this run's experiments hung on exactly that.

Also: a killed harness leaves `psql` children holding open transactions, and the next run's `DROP TABLE` will block forever behind them on `AccessExclusiveLock`. Always clean up first:

```bash
pkill -f "psql -At -q"
su postgres -c "psql -At -c \
  \"select pg_terminate_backend(pid) from pg_stat_activity
     where backend_type='client backend' and pid <> pg_backend_pid()\""
```

### 1. `xmax`, and the `>= xmax` skip rule firing then not firing

```python
A, B = S(), S()
A.q("begin"); x = A.one("select pg_current_xact_id()"); A.q("commit")
print(x, B.one("select pg_snapshot_xmax(pg_current_snapshot())"))   # x, x+1

A.q("begin"); xa = A.one("select pg_current_xact_id()")
print("A open as", xa, "->", B.one("select pg_current_snapshot()"))
print("xcnt:", B.one("select count(*) from pg_snapshot_xip(pg_current_snapshot())"))
print("running?", B.one(
    "select pg_visible_in_snapshot('%s'::xid8, pg_current_snapshot())" % xa))
C = S(); C.q("begin"); C.q("select pg_current_xact_id()"); C.q("commit")
print("after one unrelated commit ->", B.one("select pg_current_snapshot()"))
```

**What to look for:** `xmax` is exactly `x + 1` with no gap, every time — that one equality is the whole `transam/README:246-294` interlock argument, visible from SQL. Then: before C commits, `xcnt` is **0** and A's xid appears nowhere in the snapshot, yet `pg_visible_in_snapshot` still says `f` — skip rule 3, because the xid equals `xmax`. After C commits, the identical open transaction materialises into `xip`. Nothing about A changed; only `latestCompletedXid` moved.

### 2. Pull the two oracles apart

```python
B.q("begin isolation level repeatable read"); B.q("select 1")
snap = B.one("select pg_current_snapshot()")
A.q("begin"); x = A.one("select pg_current_xact_id()"); A.q("commit")
print(B.one("select pg_xact_status('%s'::xid8)" % x))                      # committed
print(B.one("select pg_visible_in_snapshot('%s'::xid8,'%s'::pg_snapshot)"  # f
            % (x, snap)))
```

Then the mirror case — roll back instead of commit, and ask about an xid below `xmin`: `pg_xact_status` says `aborted` while `pg_visible_in_snapshot` says `t`.

**What to look for:** the two functions disagreeing is the *correct* result, not a bug. `pg_visible_in_snapshot` is `is_visible_fxid` — three integer comparisons and an array search, **no clog access at all** — so `t` means "not in my running set", never "I can see its rows". Every `HeapTupleSatisfiesMVCC` call needs both answers, and §5's diagram is the order it asks for them in.

### 3. Watch `MyProc->xmin` appear and disappear

Keep one session holding an open xid, put a second through the states below, and read `backend_xmin` **from a third**:

```python
A.q("begin"); A.q("select pg_current_xact_id()")
bpid = B.one("select pg_backend_pid()")
def bx(): return OBS.one(
    "select coalesce(backend_xmin::text,'NULL') from pg_stat_activity where pid=%s" % bpid)

B.q("begin isolation level read committed"); B.q("select count(*) from pg_class")
print("RC idle-in-xact ", bx())            # NULL
B.q("commit"); B.q("begin isolation level repeatable read")
B.q("select count(*) from pg_class")
print("RR idle-in-xact ", bx())            # A's xid
B.q("commit")
B.q("begin isolation level read committed")
B.q("declare cur cursor for select * from pg_class")
print("RC + open cursor", bx())            # A's xid
B.q("close cur"); print("after CLOSE   ", bx())   # NULL
```

**What to look for:** READ COMMITTED idle-in-transaction shows `NULL` — it is holding back nothing. The cursor row is the one that matters operationally: a plain READ COMMITTED session with one forgotten open cursor pins the global `xmin` horizon exactly as hard as a REPEATABLE READ transaction, and `CLOSE` releases it instantly. If you must read `backend_xmin`, read it from a different backend than the one under test.

### 4. Buy the subxid cliff and price it

```python
A.q("begin"); A.one("select pg_current_xact_id()")
i = 1
while i < 65:                                  # exactly 64 = PGPROC_MAX_CACHED_SUBXIDS
    j = min(i+8, 65)
    A.q("".join("savepoint sp%d; insert into pg14_snap values (%d); " % (k,k)
                for k in range(i,j)))
    i = j
A.q("insert into pg14_snap select g from generate_series(1,500) g")
bump()                                         # push latestCompletedXid past the subxids
h0 = hit(); OBS.q("select count(*) from pg14_snap"); h1 = hit()
print("cached   :", h1-h0)                     # 0
i = 65
while i < 70:                                  # cross the cap
    j = min(i+8, 70)
    A.q("".join("savepoint sp%d; insert into pg14_snap values (%d); " % (k,k)
                for k in range(i,j)))
    i = j
bump()
h2 = hit(); OBS.q("select count(*) from pg14_snap"); h3 = hit()
print("overflowed:", h3-h2)                    # 69,984
```

where `hit()` is, and the sleep is **not optional**:

```python
def hit():
    time.sleep(1.6)                            # PGSTAT_MIN_INTERVAL = 1000 ms
    M.q("select pg_stat_clear_snapshot()")      # M ran: set stats_fetch_consistency = none
    return int(M.one("select blks_hit from pg_stat_slru where name='Subtrans'"))
```

**What to look for:** the cliff is a step function, not a slope — 0 before the 65th subxid, 69,984 after, for the same query over the same rows. Divide by the row count: the quotient is the *nesting depth*, which is the real cost model. And the `bump()` matters: without an unrelated commit the subxids sit at or above `xmax` and skip rule 3 discharges them for free, hiding the whole effect. Keep every throwaway table on the `pg14_*` prefix.

---

## Where This Breaks Down

- **One backend's 65th subtransaction degrades every other backend's visibility checks.** `suboverflowed` is a per-snapshot flag set from a per-PGPROC bit, and once set the lookup for *any* xid in `[xmin, xmax)` goes through `pg_subtrans`. Measured at 65.5 SLRU page lookups per tuple against 0, for the same query. The 64 in `PGPROC_MAX_CACHED_SUBXIDS` carries the comment `/* XXX guessed-at value */` and is not a GUC — changing it means recompiling.
- **The cost is proportional to nesting depth, and nothing reports the depth.** `SubTransGetTopmostTransaction` walks one SLRU lookup per level. There is no counter anywhere for subxid-cache overflow events, for `SubTransGetTopmostTransaction` calls, or for current nesting depth; `pg_stat_slru.blks_hit` is the only signal, it is cluster-wide, and it needs a 1-second flush interval respected to be read at all. **This is the sixth instance of the same accounting gap in this track** (lesson 09's `GetVictimBuffer` retries, 10's skipped cleanup locks, 11's wasted `DeadLockChecks`, 12's multixact expansion, 13's declined group clog update, now this).
- **`xactCompletionCount` is global, so snapshot reuse is all-or-nothing.** One commit anywhere in the cluster invalidates the cached snapshot of every backend in every database, including backends reading tables the committer never touched. The check is one `uint64` compare — exactly the right cost — but its resolution is the whole cluster.
- **Every `SnapshotData` costs 32,208 bytes here, 98% of it for subxids that are almost always absent.** `subxip` is sized for the worst case (`(64+1) × 122`) at the first `GetSnapshotData` call in each backend and never freed or shrunk. Scale `max_connections` and both the array and the per-backend count grow together, quadratically in aggregate.
- **A snapshot cannot distinguish committed from aborted, by construction.** Below `xmin` both are "finished"; the difference has to come from lesson 13's two bits, and on a cold page that is a guaranteed SLRU read per distinct xid. Lesson 15 exists to cache the answer in the tuple, and `storage/buffer/README`'s rule 4 (hint bits need only a shared content lock) is **still unspent after lessons 10-14** — the oldest reservation in the track.
- **What you can see from SQL is not the snapshot the executor uses, and it is read wrongly besides.** `pg_current_snapshot()` copies `xip` only and says so in its header comment, so the one textual form everybody debugs with is silent about `suboverflowed` — the field behind the worst cost cliff in the mechanism. And `is_visible_fxid` never consults clog: for any aborted xid below `xmin` `pg_visible_in_snapshot` returns `t` while every row that xid wrote is invisible. No SQL function composes the two oracles the way `HeapTupleSatisfiesMVCC` does.
- **`SNAPSHOT_MVCC` is one of seven behaviours sharing one struct**, with `xmin`/`xmax` repurposed as *output* parameters by `HeapTupleSatisfiesDirty` and `vistest` meaningful only for `SNAPSHOT_NON_VACUUMABLE`. The file's own `TODO` proposes splitting it by `NodeTag`. Until then, reading any snapshot field requires first knowing the type.

---

## Further Study

- [interdb.jp, "The Internals of PostgreSQL" §5.5 Transaction Snapshot](https://www.interdb.jp/pg/pgsql05/05.html) — the clearest statement of the `xmin:xmax:xip_list` text format, with a worked `100:104:100,102` example and a three-transaction timeline showing READ COMMITTED re-acquiring while REPEATABLE READ keeps `200:200:`. Correct on when the snapshot is taken (first command, not `BEGIN`); §6 above verifies that against `GetTransactionSnapshot`.
- [Jan Nidzwetzki, "Introduction to Snapshots and Tuple Visibility in PostgreSQL" (2024-04-03)](https://jnidzwetzki.github.io/2024/04/03/postgres-and-snapshots.html) — walks `SnapshotData` field by field and, more usefully for later lessons, dumps an exported snapshot file (`iso`, `xmin`, `xmax`, `xcnt`, `xip` lines) from `pg_export_snapshot`. Same author as lesson 13's Daily Diff deep-dive. Says the REPEATABLE READ snapshot is taken "when the transaction starts" — loose phrasing; the code disagrees.
- [PostgreSQL 16 docs, 13.2. Transaction Isolation](https://www.postgresql.org/docs/16/transaction-iso.html) — the user-facing contract that §5's and §6's measurements implement.
- [PostgreSQL wiki, MVCC violations](https://wiki.postgresql.org/wiki/MVCC_violations) — the catalogue of places where the model above is deliberately broken (system catalogs, sequences, `nextval`). Worth reading next to §6's `InvalidateCatalogSnapshot()` calls, which are the hook those violations hang on.

## Next Steps

1. **Lesson 15 (hint bits) inherits a fully measured motivation.** The exact call sites are in §5: the two `SetHintBits` calls after `TransactionIdDidCommit(t_xmin)` and the three on the `t_xmax` side. The header comment of `HeapTupleSatisfiesMVCC` already explains *why* they are written late rather than eagerly ("it would not change the result of our visibility check anyway") — lesson 15 should start from that paragraph and `storage/buffer/README` rule 4, now unspent for five lessons.
2. **Lesson 16 (subtransactions) has its cost measured before its mechanism is taught.** 69,984 `Subtrans` `blks_hit` for a 1069-row scan, 65.5 lookups per tuple, step-function at the 65th subxid. It owes the page/entry arithmetic, `SubTransSetParent`, and why the chain is walked rather than flattened.
3. **Instrument subxid overflow.** `varsup.c:249` sets `overflowed = true` and counts nothing. One counter in `PgStat_*` for overflow events plus one for `SubTransGetTopmostTransaction` calls would make the cliff visible in production, where today it presents only as unexplained CPU. Sixth instance of this gap; the accumulated case is now strong enough to write.
4. **Measure the reuse path's hit rate.** `GetSnapshotDataReuse` returning true is invisible — no counter. On this idle cluster it should fire on nearly every READ COMMITTED statement; under `pgbench` it should fire almost never. Confirming that needs either a `gdb` probe or a patched build, and it would settle whether the 64-bit check is worth its shared-memory read.
5. **Build the standby case.** Every assertion in §3 is from comments, not measurement: `xip` empty, all xids in `subxip`, `lastOverflowedXid` driving `suboverflowed`. It needs a streaming replica, which the track does not have until lesson 26 — note it there rather than guessing now.

## Sources

Source files read this run, all byte-verified equal to upstream `REL_16_15` (`7d3e000c5961a544302072058a1184e9a588837b`) via eight `fields:["name","sha"]` directory listings:

- [`storage/ipc/procarray.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c) — `ProcArrayStruct` L73, sizing macros L384-L411, `GetMaxSnapshot*Count` L2065-L2079, `GetSnapshotDataReuse` L2119, `GetSnapshotData` L2201-L2545
- [`utils/time/snapmgr.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/time/snapmgr.c) — statics L96-L106, `GetTransactionSnapshot` L251, `SnapshotResetXmin` L944, `XidInMVCCSnapshot` L2287
- [`access/heap/heapam_visibility.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam_visibility.c) — `HeapTupleSatisfiesMVCC` header comment L939-L960 and body L962-L1147
- [`utils/adt/xid8funcs.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/adt/xid8funcs.c) — `USE_BSEARCH_IF_NXIP_GREATER` L50, `is_visible_fxid` L226-L254, `pg_current_snapshot` L402, `pg_visible_in_snapshot` L586
- [`access/transam/subtrans.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/subtrans.c) — `SubTransGetParent`, `SubTransGetTopmostTransaction` and its `TransactionXmin` termination
- [`access/transam/varsup.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L226-L252) — subxid cache fill, `overflowed = true` at L249
- [`access/transam/README`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/README#L240-L300) — the correctness requirement, the stronger rule enforced, `latestCompletedXid + 1`, the read-only exemption
- [`utils/init/postinit.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/init/postinit.c#L560-L574) — `InitializeMaxBackends`
- [`include/utils/snapshot.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/utils/snapshot.h) — in full, 219 lines: seven `SnapshotType` contracts and all of `SnapshotData`
- [`include/utils/snapmgr.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/utils/snapmgr.h#L167) — `XidInMVCCSnapshot`'s declaration
- [`include/access/transam.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/transam.h) — `VariableCacheData`: `latestCompletedXid` and `xactCompletionCount` side by side
- [`include/storage/proc.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/storage/proc.h#L26-L50) — `PGPROC_MAX_CACHED_SUBXIDS` = 64 and its `/* XXX guessed-at value */`
- [`include/storage/procarray.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/storage/procarray.h) — in full, 99 lines
- [`include/port/pg_lfind.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/port/pg_lfind.h) — `pg_lfind32`'s four-register SIMD block and the `~40% faster` comment

Documentation and articles read this run:

- [interdb.jp — The Internals of PostgreSQL, §5.5 Transaction Snapshot](https://www.interdb.jp/pg/pgsql05/05.html)
- [Jan Nidzwetzki — Introduction to Snapshots and Tuple Visibility in PostgreSQL](https://jnidzwetzki.github.io/2024/04/03/postgres-and-snapshots.html)
- [PostgreSQL 16 docs — 13.2. Transaction Isolation](https://www.postgresql.org/docs/16/transaction-iso.html)
- [PostgreSQL wiki — MVCC violations](https://wiki.postgresql.org/wiki/MVCC_violations)

Seen in this run's search results but not fetched, so not relied on anywhere above: [doxygen.postgresql.org's `snapshot.h` source view](https://doxygen.postgresql.org/snapshot_8h_source.html) and [edu.postgrespro.com's DBA2 module 3 on MVCC snapshots](https://edu.postgrespro.com/16/dba2-16-en/dba2_03_mvcc_snapshots.html).

Measurement environment: PostgreSQL 16.15 (Ubuntu `16.15-0ubuntu0.24.04.1`), x86_64, Linux 6.18, 2 vCPU / 8 GB RAM, cluster `16/main` on port 5432. `max_connections` 100, `autovacuum_max_workers` 3, `max_worker_processes` 8, `max_wal_senders` 10, `max_prepared_transactions` 0 → `MaxBackends` 122. `stats_fetch_consistency` set to `none` in the stats-reading session only. Throwaway table `pg14_snap`, dropped at the end of every experiment.

## Takeaways

- **A snapshot is a predicate over xids, not a copy of data, and it answers exactly one question:** was this transaction running when I looked. `xmin` is explicitly "an optimization to avoid needing to search the XID arrays"; the real content is `xip` plus the `>= xmax` rule.
- **`xmax` is `latestCompletedXid + 1`, and that is load-bearing.** It works because `ProcArrayEndTransaction` clears `ProcGlobal->xids[]` and advances `latestCompletedXid` under one exclusive `ProcArrayLock` acquisition, while `GetSnapshotData` reads both under a shared one. Measured: commit xid 1244, next snapshot is `1245:1245:`.
- **Visibility needs two oracles and SQL exposes them separately.** `pg_visible_in_snapshot` is `is_visible_fxid`: three integer comparisons, no clog. Measured both ways — `committed` + not-visible-in-snapshot for an xid at `xmax`, and `aborted` + "visible" for an xid below `xmin`. Neither function alone answers "can I see this row".
- **`HeapTupleSatisfiesMVCC`'s order is strictly cheapest-first**, and the file says why: when the snapshot already decides the outcome, the true transaction state "would not change the result of our visibility check anyway", so asking costs contention for nothing. The same `XidInMVCCSnapshot` call means *invisible* on the `t_xmin` side and *visible* on the `t_xmax` side.
- **`MyProc->xmin` is held by registered and active snapshots, not by `BEGIN`.** Measured: READ COMMITTED idle-in-transaction publishes `NULL`; REPEATABLE READ publishes the horizon; and a READ COMMITTED session with one open cursor pins it just as hard, releasing it on `CLOSE`.
- **The 65th subtransaction in one backend is a step function in every other backend's cost.** 0 → 69,984 `pg_subtrans` page lookups for the same 1069-row scan, i.e. 65.5 per tuple, because the cost is the nesting depth. Nothing in `pg_stat_*` names this event.
- **Every backend mallocs 32,208 bytes per `SnapshotData`**, 31,720 of it `subxip` sized for `(64+1) × MaxBackends`, overwhelmingly unused — and the snapshot you can read from SQL omits that array entirely.
