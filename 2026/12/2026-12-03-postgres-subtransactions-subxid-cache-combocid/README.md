<!--
entry-meta
date: 2026-12-03
type: lesson
track: PostgreSQL
lesson: 16
category: Database Internals
title: Subtransactions: pg_subtrans, the subxid cache, and combo CIDs
slug: postgres-subtransactions-subxid-cache-combocid
-->

# Subtransactions: `pg_subtrans`, the subxid cache, and combo CIDs

**2026-12-03 · PostgreSQL Track · Lesson 16 of 35**

Lesson 14 bought the number from the outside and left the mechanism unopened: the same
`select count(*)` over 1,069 rows cost **0** `Subtrans` SLRU lookups against an unoverflowed
snapshot and **69,984** against an overflowed one. Sixty-five SLRU lookups per tuple, for a scan
that returns nothing, triggered by nothing more exotic than a sixty-fifth `SAVEPOINT`.

This lesson owns the mechanism behind that number, and it turns out to be governed by an exact law
rather than a vague "overflow is expensive". Measured today at four depths on 500 invisible rows,
the per-tuple cost is exactly **D + 1** SLRU lookups — where D is the nesting depth of the
subtransaction that wrote the tuple — and **0**, not "small", below the cliff (full table in
section 6). The whole amplification is in-memory lock traffic, not I/O: every run read **zero**
pages from disk, because a transaction's entire parent chain is written into *consecutive*
`pg_subtrans` entries and therefore lands on one 8 KB page.

## The hint-bit hinge, stated up front

Lesson 15 established that hint bits cache a `pg_xact` verdict in four `t_infomask` bits and make
the second read of a page free. The obvious question is whether they also cache this. The answer is
sharp, and it falls out of one line:

- `HeapTupleSatisfiesMVCC` opens with `if (!HeapTupleHeaderXminCommitted(tuple))`
  (`heapam_visibility.c` L970). A tuple carrying `HEAP_XMIN_COMMITTED` skips the entire
  in-progress branch, and `XidInMVCCSnapshot` — the only caller of
  `SubTransGetTopmostTransaction` on the read path — is never reached. **So hint bits do eliminate
  the chain walk, permanently, after the top-level transaction has committed and one scan has paid
  for the bits.**
- But `SetHintBits` only fires on a *settled* verdict (committed or aborted). While the writing
  transaction is still open there is nothing to cache, so **hint bits eliminate nothing during the
  transaction's lifetime**. Every reader pays D + 1 lookups per tuple, on every scan, for as long
  as the transaction stays open.

That is the real shape of the cost. It is not a per-page one-time charge like the hint-bit write;
it is a per-tuple, per-scan charge that persists exactly as long as a session sits in
`idle in transaction` with a deep savepoint stack. Measured wall clock on the same 500 invisible
rows, three consecutive runs each: depth 60 gave 0.584 / **0.090** / 0.184 ms, depth 210 gave
2.145 / 2.071 / **1.936** ms — steady state ~2.0 ms against ~0.14 ms, **14×**. Dividing the
difference by 105,500 lookups puts one `SimpleLruReadPage_ReadOnly` hit at about **18 ns** — one shared LWLock
round trip plus a linear scan of up to 32 buffer slots. Cheap individually; the problem is the
multiplier.

## Where This Fits

- **Lesson 13** established the xid allocator and `pg_xact`'s two status bits per transaction, and
  flagged `TRANSACTION_STATUS_SUB_COMMITTED` (`0x03`) as a state it would not open.
  **Lesson 14** gave `SnapshotData`, `GetSnapshotData`'s four skip rules, and
  `XidInMVCCSnapshot`'s three-step test — including the `suboverflowed` fork it did not follow.
  **Lesson 15** ([`../2026-12-02-postgres-hint-bits/README.md`](../2026-12-02-postgres-hint-bits/README.md))
  gave hint bits and the write-on-read they cause.
- **This lesson** follows the `suboverflowed` fork all the way down: the three places a
  subtransaction's identity is recorded (backend-local stack, shared-memory cache, on-disk SLRU),
  the exact page and entry arithmetic of `pg_subtrans`, why the parent chain is *walked* rather
  than flattened, and the second mechanism subtransactions force into the tuple header — combo
  CIDs, which exist because `cmin` and `cmax` share one 4-byte field and a single transaction can
  legitimately need both.
- **It sets up** lesson 17 (MultiXacts, the other SLRU whose entries are reached through a tuple
  header field), lesson 18 (freezing — which is what finally discharges a `pg_subtrans` entry), and
  lesson 20 (SSI, which has to reason about subtransaction rollback when deciding whether a
  dangerous structure is real).

Everything from lessons 13–15 is assumed: SLRU page mechanics, `SnapshotData`'s fields,
`t_infomask`, `pg_xact`'s encoding, and `GetNewTransactionId`'s locking.

---

## 1. Three records of the same fact

A subtransaction's existence is recorded in three different places, with three different lifetimes
and three different costs. Almost every surprising behaviour in this area comes from one of them
being present while another is absent.

| where | what it holds | scope | lifetime | capacity |
|---|---|---|---|---|
| `TransactionState` stack (`xact.c`) | `fullTransactionId`, `subTransactionId`, `childXids[]` | backend-local | top transaction | unbounded (heap) |
| `PGPROC.subxids` + `subxidStatus` (`proc.h` L40–L51) | up to 64 subxids, a `uint8` count, an `overflowed` flag | shared memory, all backends | top transaction | **64, hard** |
| `pg_subtrans` SLRU | immediate parent xid, 4 bytes per xid | on disk | until truncated | unbounded |

The first is how a backend reasons about *itself*. `TransactionIdIsCurrentTransactionId`
(`xact.c` L926–L1010) walks the stack, skipping levels in `TRANS_ABORT` and levels with no xid, and
binary-searches each level's `childXids` array. Nothing shared is touched: a backend answers "is
this xid mine?" with no lock at all.

The second is how *other* backends reason about this one, and it is the one with a hard limit:

```c
/* src/include/storage/proc.h L36-L51 */
/* See src/test/isolation/specs/subxid-overflow.spec if you change this. */
#define PGPROC_MAX_CACHED_SUBXIDS 64	/* XXX guessed-at value */

typedef struct XidCacheStatus
{
	/* number of cached subxids, never more than PGPROC_MAX_CACHED_SUBXIDS */
	uint8		count;
	/* has PGPROC->subxids overflowed */
	bool		overflowed;
} XidCacheStatus;

struct XidCache
{
	TransactionId xids[PGPROC_MAX_CACHED_SUBXIDS];
};
```

`64 /* XXX guessed-at value */` is the whole justification, verbatim, and it has been there long
enough that the file now points at an isolation test instead of defending the number. 64 xids is
256 bytes per backend; `GetMaxSnapshotSubxidCount()` sizes a snapshot's `subxip` array at
`(64 + 1) * MaxBackends`, which lesson 14 measured at 31,720 bytes — 98% of every `SnapshotData`,
reserved for a case most workloads never hit.

The third is the fallback, and `transam/README` L384–L391 states exactly why it has to exist:

> `pg_subtrans` is used to check whether the transaction in question is still running --- the main
> Xid of a transaction is recorded in `ProcGlobal->xids[]`, with a copy in `PGPROC->xid`, but since
> we allow arbitrary nesting of subtransactions, we can't fit all Xids in shared memory, so we have
> to store them on disk.

The guarantee the system actually makes is narrower than the one for top-level xids, and
`transam/README` L276–L280 is precise about the difference:

> This ensures that all top-level XIDs <= `latestCompletedXid` are either present in the ProcArray,
> or not running anymore. (This guarantee doesn't apply to subtransaction XIDs, because of the
> possibility that there's not room for them in the subxid array; instead we guarantee that they
> are **present or the overflow flag is set**.)

That "or" is the cliff. Below 65 subxids the shared-memory record is complete and a reader can
conclude absence from the array. At 65 the record becomes lossy, the flag goes up, and every reader
must consult disk.

### 1.1 Writing the three records

`AssignTransactionId` (`xact.c` L626–L774) is where all three are written, and its ordering comment
is the load-bearing part:

```c
/* xact.c L690-L693 */
 * NB: we must make the subtrans entry BEFORE the Xid appears anywhere in
 * shared storage other than PGPROC; because if there's no room for it in
 * PGPROC, the subtrans entry is needed to ensure that other backends see
 * the Xid as "running".  See GetNewTransactionId.
```

The sequence is:

1. **Ancestors first.** `xact.c` L649–L670: if the parent has no xid, walk up collecting
   unassigned ancestors into a `parents[]` array, then assign them top-down. The comment
   ("Mustn't recurse here, or we might get a stack overflow if we're at the bottom of a huge stack
   of subtransactions none of which have XIDs yet") is the reason this is an array and not a
   recursive call. This maintains the invariant that a child xid always *follows* its parent's —
   which `SubTransGetTopmostTransaction` later relies on to detect corruption.
2. `GetNewTransactionId(isSubXact)` — allocates the xid and, under `XidGenLock`, writes the
   shared-memory record (`varsup.c` L234–L250):

```c
	else
	{
		XidCacheStatus *substat = &ProcGlobal->subxidStates[MyProc->pgxactoff];
		int			nxids = MyProc->subxidStatus.count;
		...
		if (nxids < PGPROC_MAX_CACHED_SUBXIDS)
		{
			MyProc->subxids.xids[nxids] = xid;
			pg_write_barrier();
			MyProc->subxidStatus.count = substat->count = nxids + 1;
		}
		else
			MyProc->subxidStatus.overflowed = substat->overflowed = true;
	}
```

   The `pg_write_barrier()` between filling the slot and publishing the count is the write half of
   the pairing lesson 14 found on the read side (`procarray.c` L1523,
   `pg_read_barrier(); /* pairs with barrier in GetNewTransactionId() */`). Note what the `else`
   branch does *not* do: it does not count the event. A backend that overflows its cache raises a
   boolean and nothing else, forever.
3. `SubTransSetParent(child, parent)` — the disk record.
4. `XactLockTableInsert` — the xid lock, so other backends can wait on this subtransaction
   specifically.
5. If `XLogStandbyInfoActive()`, buffer the subxid in `unreportedXids[]` and emit an
   `XLOG_XACT_ASSIGNMENT` record every 64 assignments (`xact.c` L740–L773), so a hot standby can
   keep its own `KnownAssignedXids` list bounded. The same constant, used for a second purpose.

**A savepoint that writes nothing costs nothing.** `AssignTransactionId` is only called lazily, so
`SAVEPOINT` on its own allocates no xid and writes no `pg_subtrans` entry. Measured:

| | `nextXid` before | `nextXid` after | xids consumed |
|---|---|---|---|
| 1,000 `SAVEPOINT`s, no writes | 752 | **752** | **0** |
| 1,000 `SAVEPOINT`s, one `INSERT` each | 752 | 1,753 | **1,001** |

`pg_current_xact_id_if_assigned()` returned `NONE` from inside the dry transaction after 1,000
savepoints. The second row is 1 top-level xid plus 1,000 subxids — 4,004 bytes of `pg_subtrans` —
and it is also the single `INSERT`-per-level demonstration of step 1 above: in a separate run, D
bare `SAVEPOINT`s followed by **one** `INSERT` at the deepest level assigned all D + 1 xids at
once.

---

## 2. `pg_subtrans` is a flat array of parent pointers

`subtrans.c` is 374 lines and contains no cleverness whatsoever, which is the point. The entire
addressing scheme is three lines (`subtrans.c` L51–L55):

```c
/* We need four bytes per xact */
#define SUBTRANS_XACTS_PER_PAGE (BLCKSZ / sizeof(TransactionId))

#define TransactionIdToPage(xid) ((xid) / (TransactionId) SUBTRANS_XACTS_PER_PAGE)
#define TransactionIdToEntry(xid) ((xid) % (TransactionId) SUBTRANS_XACTS_PER_PAGE)
```

With the default 8 KB block size that is **2,048 entries per page**, and with
`SLRU_PAGES_PER_SEGMENT = 32` (`slru.h` L34), **65,536 xids per segment file** of 262,144 bytes.
`SlruFileName` (`slru.c` L63–L64) is `snprintf(path, MAXPGPATH, "%s/%04X", ctl->Dir, seg)`, so the
byte offset of any xid's parent pointer in the file `pg_subtrans/%04X` is:

```
segment  = xid / 2048 / 32
offset   = ((xid / 2048) % 32) * 8192  +  (xid % 2048) * 4
```

That is directly readable with `pg_read_binary_file` as superuser. Eight nested writing savepoints
produced top-level xid 743 and subxids 744–750; reading four bytes per entry straight off disk
after a `CHECKPOINT`:

| xid | page | entry | file | parent xid on disk |
|---|---|---|---|---|
| 742 | 0 | 742 | `0000` | 0 |
| **743** (top) | 0 | 743 | `0000` | **0** |
| 744 | 0 | 744 | `0000` | **743** |
| 745 | 0 | 745 | `0000` | **744** |
| 746 | 0 | 746 | `0000` | **745** |
| 747 | 0 | 747 | `0000` | **746** |
| 748 | 0 | 748 | `0000` | **747** |
| 749 | 0 | 749 | `0000` | **748** |
| **750** (deepest) | 0 | 750 | `0000` | **749** |
| 751 | 0 | 751 | `0000` | 0 |

Each entry holds the **immediate** parent, never the top. The chain is
`750 → 749 → 748 → 747 → 746 → 745 → 744 → 743 → 0`, and `0` (`InvalidTransactionId`) is what marks
a top-level transaction. Note that 742 and 751 — ordinary top-level transactions that never used a
savepoint — also read `0`: nothing writes their entries at all. `ExtendSUBTRANS` zeroes a whole
page when the allocator first reaches it (`subtrans.c` L307–L328, with the early return at L316 so
it is a no-op for 2,047 out of every 2,048 allocations), and the zero *is* the data.

### 2.1 Why the chain is walked and not flattened

`SubTransGetTopmostTransaction` (`subtrans.c` L149–L178) is the whole read path:

```c
	while (TransactionIdIsValid(parentXid))
	{
		previousXid = parentXid;
		if (TransactionIdPrecedes(parentXid, TransactionXmin))
			break;
		parentXid = SubTransGetParent(parentXid);

		/*
		 * By convention the parent xid gets allocated first, so should always
		 * precede the child xid. Anything else points to a corrupted data
		 * structure that could lead to an infinite loop, so exit.
		 */
		if (!TransactionIdPrecedes(parentXid, previousXid))
			elog(ERROR, "pg_subtrans contains invalid entry: xid %u points to parent xid %u",
				 previousXid, parentXid);
	}
```

One `SubTransGetParent` per level, each one a `SimpleLruReadPage_ReadOnly` plus an
`LWLockRelease(SubtransSLRULock)`. Storing the *top* xid in every entry instead would make this a
single lookup. It is not done, and there are two concrete reasons visible in the tree:

1. **`TransactionIdDidCommit` needs the immediate parent, recursively.** `transam.c` L152–L166
   handles `TRANSACTION_STATUS_SUB_COMMITTED` by calling `SubTransGetParent` and recursing into
   `TransactionIdDidCommit(parentXid)`. A subtransaction's commit status is the conjunction of its
   own and *every* ancestor's; `transam/README` L370–L376 states it as "any particular
   subtransaction's commit state is dependent on the commit status of each and every ancestor
   transaction". A flattened top pointer would answer the "is the tree running" question and lose
   the "did my immediate parent roll me back" question. Both callers exist.
2. **The entry is written before the parent's fate is known.** `SubTransSetParent` runs at xid
   assignment time, inside `AssignTransactionId`. At that moment the top xid is known, so a
   flattened pointer would in fact be writable — but the assertion that guards the entry
   (`subtrans.c` L95–L100) is that an entry is only ever written **once**, from invalid to one
   valid value:

```c
	if (*ptr != parent)
	{
		Assert(*ptr == InvalidTransactionId);
		*ptr = parent;
		SubTransCtl->shared->page_dirty[slotno] = true;
	}
```

   `ROLLBACK TO SAVEPOINT` followed by re-entering the same savepoint name creates a *new*
   subtransaction (`transam/README` L174–L177: "it's a completely new subtransaction as far as the
   internals are concerned"), so the immediate-parent relation is immutable once written.

The honest reading is a write-cheap / read-expensive choice, made where writes sit on the critical
path of every savepoint and reads were assumed rare. The measurements are what happens when that
assumption is wrong.

### 2.2 The function is allowed to lie

`SubTransGetTopmostTransaction`'s header (`subtrans.c` L142–L147) warns that it "will lie and
return an intermediate subtransaction ID instead of the true topmost parent ID" for anything below
`TransactionXmin`, and says why that is fine: the answer is only ever used to decide whether the
tree is still running or in a snapshot's running set, and "any XID before `TransactionXmin` is as
good as any other". The `break` at L161–L162 is that lie in code. The same reasoning licenses
`StartupSUBTRANS` to zero whole page ranges at startup (L248–L278) and licenses the module to do
**no WAL logging at all** (L18–L20: "There are no XLOG interactions since we do not care about
preserving data across crashes"). `pg_subtrans` is the one SLRU on disk purely because it is too
big for memory, not because it must survive anything.

---

## 3. The resolution ladder: how a reader reaches `pg_subtrans`

Two independent paths lead from a tuple to a parent-chain walk, and they are easy to confuse
because both are reached from `HeapTupleSatisfiesMVCC`.

**Path A — `XidInMVCCSnapshot` (`snapmgr.c` L2287–L2381).** This is the one lesson 14 measured and
the one all of today's numbers come from. Its fork is at L2317:

```c
		if (!snapshot->suboverflowed)
		{
			/* we have full data, so search subxip */
			if (pg_lfind32(xid, snapshot->subxip, snapshot->subxcnt))
				return true;
			/* not there, fall through to search xip[] */
		}
		else
		{
			xid = SubTransGetTopmostTransaction(xid);
			if (TransactionIdPrecedes(xid, snapshot->xmin))
				return false;
		}
```

One branch is a SIMD array scan over at most `(64+1) * MaxBackends` entries; the other is D + 1
LWLock round trips. The flag is per *snapshot*, set by `GetSnapshotData` if **any** backend's cache
had overflowed when the snapshot was taken — so one session with 65 savepoints degrades every
concurrent reader's snapshot, not just its own.

**Path B — `TransactionIdIsInProgress` (`procarray.c` L1398–L1620).** Its header documents four
ways to find a running transaction, and the fourth is the subtrans walk. The structure matters
because three cheap steps have to *fail* before step 4 runs:

- `xid < RecentXmin` → not running (L1417).
- `xid == cachedXidIsNotInProgress` → not running, no shared memory touched at all (L1428).
- `TransactionIdIsCurrentTransactionId(xid)` → running, backend-local (L1438).
- `latestCompletedXid < xid` → running (L1475). **This is the step that makes the whole effect
  disappear if you construct the experiment naively** — it is the same shape as lesson 14's skip
  rule 3.
- Scan `ProcGlobal->xids[]` for a matching main xid (L1505); then the cached subxid arrays
  (L1526–L1537); and critically, **collect into `xids[]` only the main xids of backends whose
  `overflowed` flag is set** (L1546–L1547).
- `if (nxids == 0) { cachedXidIsNotInProgress = xid; return false; }` (L1583–L1588) — if nobody
  overflowed, absence from shared memory is proof of completion, and the answer is memoised.
- Otherwise, step 4: `TransactionIdDidAbort(xid)` first (so a rolled-back subtransaction reads as
  not running even though its parent is), then `SubTransGetTopmostTransaction`.

The asymmetry in the memoisation is worth noticing: `cachedXidIsNotInProgress` is set on the
*negative* answers only. A tuple written by a still-running subtransaction gets no memo, so a scan
over N such tuples pays the full walk N times — which is precisely what the 500-row numbers show.

```mermaid
flowchart TD
  T["tuple: t_xmin = X"] --> HB{"HEAP_XMIN_COMMITTED<br/>set in t_infomask?"}
  HB -- yes --> DONE["visible by xmin.<br/>no snapshot test, no SLRU.<br/>heapam_visibility.c L970"]
  HB -- no --> OWN{"TransactionIdIsCurrentTransactionId(X)?<br/>walks local stack + childXids<br/>xact.c L926"}
  OWN -- yes --> CID["compare HeapTupleHeaderGetCmin(X)<br/>against snapshot-&gt;curcid<br/>→ section 4"]
  OWN -- no --> XIMS["XidInMVCCSnapshot(X, snapshot)<br/>snapmgr.c L2287"]

  XIMS --> R1{"X &lt; snapshot-&gt;xmin?"}
  R1 -- yes --> FIN["not in progress"]
  R1 -- no --> R2{"X &gt;= snapshot-&gt;xmax?"}
  R2 -- yes --> RUN["in progress"]
  R2 -- no --> OF{"snapshot-&gt;suboverflowed?"}

  OF -- "no (&lt;= 64 subxids anywhere)" --> LF["pg_lfind32 over subxip<br/>subxcnt entries, SIMD, no lock<br/>MEASURED: 0 SLRU lookups"]
  OF -- "yes (some backend hit 65)" --> WALK["SubTransGetTopmostTransaction(X)<br/>subtrans.c L149"]

  WALK --> LOOP["SubTransGetParent once per level<br/>SimpleLruReadPage_ReadOnly + LWLock<br/>MEASURED: D+1 lookups, ~18 ns each"]
  LOOP --> LF2["then pg_lfind32 over xip<br/>top-level xids only"]

  subgraph disk ["pg_subtrans, 4 bytes per xid"]
    direction TB
    P["page = xid / 2048<br/>entry = xid % 2048<br/>segment file = %04X of page/32"]
  end
  LOOP -.-> P
```

---

## 4. Combo CIDs: one 4-byte field, two command IDs

The second mechanism subtransactions force is unrelated to `pg_subtrans` but shares the lesson
because it has the same cause — a single transaction tree doing two things to one tuple — and
because its lifetime is the *top* transaction, not the subtransaction.

`HeapTupleFields` (`htup_details.h` L122–L132) has a union where a third xid-sized field would go:

```c
typedef struct HeapTupleFields
{
	TransactionId t_xmin;		/* inserting xact ID */
	TransactionId t_xmax;		/* deleting or locking xact ID */

	union
	{
		CommandId	t_cid;		/* inserting or deleting command ID, or both */
		TransactionId t_xvac;	/* old-style VACUUM FULL xact ID */
	}			t_field3;
} HeapTupleFields;
```

"or both" is the whole problem. `combocid.c` L6–L10 records the history: before 8.3 there were
separate `cmin` and `cmax` fields, and merging them saved four bytes per tuple on the grounds that
"you rarely insert and delete a tuple in the same transaction". When you do, a **combo CID** —
an index into a backend-private array of `(cmin, cmax)` pairs — goes in the field instead, and
`HEAP_COMBOCID` (`0x0020`, `htup_details.h` L195) says so.

The reason this is needed at all is visible in the visibility code, not the storage code.
`HeapTupleSatisfiesMVCC` L1014–L1017, on the branch where the tuple's xmin is the current
transaction:

```c
		else if (TransactionIdIsCurrentTransactionId(HeapTupleHeaderGetRawXmin(tuple)))
		{
			if (HeapTupleHeaderGetCmin(tuple) >= snapshot->curcid)
				return false;	/* inserted after scan started */
```

and again at L1037 for `HeapTupleHeaderGetCmax`. A transaction must be able to tell *which of its
own commands* inserted and deleted a tuple, or `UPDATE t SET x = x + 1` would see its own output
rows. Both numbers are needed, by the same backend, at the same time.

`HeapTupleHeaderAdjustCmax` (`combocid.c` L152–L175) decides:

```c
	if (!HeapTupleHeaderXminCommitted(tup) &&
		TransactionIdIsCurrentTransactionId(HeapTupleHeaderGetRawXmin(tup)))
	{
		CommandId	cmin = HeapTupleHeaderGetCmin(tup);

		*cmax = GetComboCommandId(cmin, *cmax);
		*iscombo = true;
	}
```

Two things to notice. `HeapTupleHeaderXminCommitted(tup)` is tested first "because it's cheaper
than a `TransactionIdIsCurrentTransactionId` call" — **a hint bit is being used to skip a stack
walk**, the same lesson-15 trick in a different place. And the function is deliberately separate
from `HeapTupleHeaderSetCmax` because it can `palloc` and therefore fail, and it must not fail
inside the critical section that modifies the shared buffer (`combocid.c` L147–L150).

### 4.1 Allocation and reuse, measured

`GetComboCommandId` (`combocid.c` L203–L276) keeps two structures in `TopTransactionContext`: a
growable array `comboCids[]` indexed by combo CID, and a hash table keyed on the `(cmin, cmax)`
pair so identical pairs share one combo CID. Both start at 100 entries (`CCID_ARRAY_SIZE`,
`CCID_HASH_SIZE`) and the array doubles.

One transaction, four commands, read back with `pageinspect` from inside the transaction:

```
BEGIN;
INSERT INTO pg16_e4 SELECT g FROM generate_series(1,3) g;  -- command 0 → cmin 0 for all three
DELETE FROM pg16_e4 WHERE id IN (1,2);                     -- command 1
DELETE FROM pg16_e4 WHERE id = 3;                          -- command 2
DELETE FROM pg16_e4 WHERE id = 99;                         -- command 3; id 99 inserted by an
                                                           --   earlier, committed transaction
```

| lp | row | `t_xmin` | `t_xmax` | `t_cid` | `t_infomask` | `HEAP_COMBOCID` |
|---|---|---|---|---|---|---|
| 1 | id 99 | 1754 (committed) | 1755 | **3** | `0x0100` | **f** |
| 2 | id 1 | 1755 | 1755 | **0** | `0x0020` | **t** |
| 3 | id 2 | 1755 | 1755 | **0** | `0x0020` | **t** |
| 4 | id 3 | 1755 | 1755 | **1** | `0x0020` | **t** |

Reading this table top to bottom gives the whole mechanism:

- **lp 1 is the control.** Inserted by a different, already-committed transaction, so `cmin` is
  nobody's business; `t_cid` holds the raw `cmax` **3** and `HEAP_COMBOCID` is clear. A plain
  `DELETE` of old rows allocates no combo CIDs at all.
- **lp 2 and lp 3 share combo CID 0.** Both are `(cmin 0, cmax 1)`, the hash table found the
  existing entry, and one array slot serves both rows. This is the reuse at
  `combocid.c` L260–L264 working: N deleted rows do not cost N combo CIDs, *distinct command pairs*
  do.
- **lp 4 got combo CID 1** because `(cmin 0, cmax 2)` is a different pair.
- `0x0020` with no `0x0100` — `HEAP_COMBOCID` set, `HEAP_XMIN_COMMITTED` not — is the signature of
  a tuple written and deleted inside a live transaction.

The worst case is quadratic and the file does the arithmetic (`combocid.c` L22–L27): "in the most
perverse case where each command deletes a tuple generated by every previous command, the number of
combo command ids required for N commands is N*(N+1)/2. That means that in the worst case, that's
enough for 92682 commands."

### 4.2 Where the subtransaction connection actually is

The combo array is allocated in `TopTransactionContext` and freed by `AtEOXact_ComboCid`
(`combocid.c` L181–L193), which does not even `pfree` — "they're going to go away at the end of
transaction anyway". So the mapping is per **top** transaction, which means a combo CID survives
`RELEASE SAVEPOINT` and is shared across every subtransaction in the tree. Measured, with the
insert and the delete in two *different* subtransactions:

```
BEGIN;
SAVEPOINT a; INSERT INTO pg16_e4b VALUES (1);     -- subxid 1759, command 0
SAVEPOINT b; DELETE FROM pg16_e4b WHERE id = 1;   -- subxid 1760, command 1
```

| `t_xmin` | `t_xmax` | `t_cid` | `t_infomask` | `HEAP_COMBOCID` |
|---|---|---|---|---|
| **1759** | **1760** | 0 | `0x0020` | **t** |

Two different xids, and still a combo CID. That is `HeapTupleHeaderAdjustCmax`'s comment — "a tuple
deleted that was inserted by (**any subtransaction of**) our transaction" — made visible, and it is
why `TransactionIdIsCurrentTransactionId` has to search `childXids` and not just compare against
the current level. The `Assert` inside `HeapTupleHeaderGetCmin` (`combocid.c` L109) is exactly that
call; without the childXids search, reading `cmin` back out of a tuple inserted by a sibling
subtransaction would trip it.

Because a combo CID is an array index, it is meaningless to a backend without an identical array —
so parallel query copies the array by hand: `EstimateComboCIDStateSpace`, `SerializeComboCIDState`
and `RestoreComboCIDState` (`combocid.c` L296–L364) ship `usedComboCids` plus the raw pairs through
the DSM segment, and the restore side re-inserts them in order, erroring out if any index comes
back different (L361–L362).

```mermaid
flowchart LR
  subgraph tup ["heap tuple header, 23 bytes fixed"]
    direction TB
    XMIN["t_xmin (4 B)<br/>subxid that inserted"]
    XMAX["t_xmax (4 B)<br/>subxid that deleted"]
    F3["t_field3 union (4 B)<br/>t_cid: cmin OR cmax OR combo index"]
    IM["t_infomask (2 B)<br/>HEAP_COMBOCID = 0x0020"]
  end

  F3 --> Q{"HEAP_COMBOCID set?"}
  Q -- no --> RAW["t_cid IS the cmin or the cmax.<br/>whichever one this reader can need.<br/>MEASURED: lp 1, t_cid = 3"]
  Q -- yes --> IDX["t_cid is an index into comboCids[]"]

  subgraph backend ["backend-private, TopTransactionContext, one set per TOP transaction"]
    direction TB
    ARR["comboCids[] : array of (cmin, cmax)<br/>CCID_ARRAY_SIZE 100, doubles<br/>GetRealCmin / GetRealCmax = array lookup"]
    HSH["comboHash : (cmin,cmax) -&gt; combocid<br/>CCID_HASH_SIZE 100<br/>makes identical pairs share one index"]
  end

  IDX --> ARR
  HSH -.-> ARR
  ARR --> OUT["cmin and cmax both recoverable,<br/>by this backend, until AtEOXact_ComboCid"]
  OUT --> VIS["HeapTupleSatisfiesMVCC L1016 / L1037:<br/>compare against snapshot-&gt;curcid"]

  SER["parallel worker:<br/>SerializeComboCIDState -&gt; DSM -&gt;<br/>RestoreComboCIDState re-inserts in order"]
  ARR -.-> SER
```

---

## 5. The SQL-visible snapshot has no subxids at all

Lesson 14 used `pg_visible_in_snapshot` as an oracle and set it against `pg_xact_status`. That
oracle has a blind spot exactly here, and it is worth measuring because the shape of the lie is
instructive.

`pg_snapshot`, the SQL type, has `xmin`, `xmax` and one `xip` array (`xid8funcs.c` L60–L70). There
is no `subxip` field. `pg_current_snapshot` fills it from `cur->xcnt` and `cur->xip` only
(`xid8funcs.c` L422–L430), under a comment that states the consequence in one line (L406):
*"Note that only top-transaction XIDs are included in the snapshot."* `is_visible_fxid`
(L226–L254) then has nothing but `xmin`, `xmax` and that array to work with.

Session A, holding a transaction open with exactly **one** subtransaction — well below the cliff,
cache not overflowed — and session B taking a fresh snapshot after an unrelated commit pushed
`latestCompletedXid` past both xids:

| probe | value |
|---|---|
| snapshot | `1762:1766:1762` |
| top-level xid | 1762 |
| subxid | 1763 |
| `pg_visible_in_snapshot(1762)` | **f** — correct, it is running |
| `pg_visible_in_snapshot(1763)` | **t** — the subtransaction is still running |
| `pg_xact_status(1762)` | `in progress` |
| `pg_xact_status(1763)` | `in progress` |
| `SELECT count(*)` over A's rows | **0** — real MVCC is correct |

The snapshot's `xip` list contains `1762` and nothing else. The real `SnapshotData` behind it had
`1763` in `subxip` — `suboverflowed` was false — but the SQL projection dropped it, so
`is_visible_fxid` found 1763 between `xmin` and `xmax`, absent from `xip`, and concluded "finished".
One snapshot reporting a child as complete and its parent as running is not a state the system can
be in.

**This is a documented caveat, not a bug, and the documentation is explicit.** `func.sgml` says of
`pg_visible_in_snapshot`: *"Note that this function will not give the correct answer for a
subtransaction ID (subxid)"*, of `pg_current_snapshot`: *"Only top-level transaction IDs are
included in the snapshot; subtransaction IDs are not shown"*, and of `xip_list`: *"This list does
not include the transaction IDs of subtransactions (subxids)."* Three places. The value of
measuring it is that the failure is silent and plausible — `t` is a perfectly ordinary answer — so
anything built on these functions to audit visibility will be wrong in exactly the cases where
savepoints are in play, including every PL/pgSQL `EXCEPTION` block. The correct SQL oracle for a
possibly-subtransaction xid is `pg_xact_status`, which goes through
`TransactionIdIsInProgress` / `TransactionIdDidCommit` and therefore consults `pg_subtrans`.

---

## 6. The cost, assembled

Putting sections 2, 3 and 5 together, the cost of a subtransaction has four components and only one
of them is large.

| component | size | when paid |
|---|---|---|
| `pg_subtrans` entry | **4 bytes** per xid | once, at assignment, under `SubtransSLRULock` exclusive |
| `PGPROC` cache slot | 4 bytes, 64 max | once, at assignment, under `XidGenLock` |
| `XLOG_XACT_ASSIGNMENT` record | one per 64 subxids, only if `XLogStandbyInfoActive()` | at assignment |
| **parent-chain walk** | **(D + 1) SLRU lookups per tuple per scan** | **every read, while the transaction is open, once the cliff is crossed** |

The first three are trivial. 1,000 writing savepoints cost 4,004 bytes of `pg_subtrans` and about
16 WAL assignment records. The fourth is the one that shows up in production, and the measurements
pin down its exact shape:

- **It is a step function, not a slope.** 60 savepoints: 0 lookups. 70: 35,500. There is no
  gradual degradation to watch for.
- **It is linear in depth above the step**, at exactly D + 1 per tuple — because
  `SubTransGetTopmostTransaction` makes one `SubTransGetParent` call per level plus one final call
  on the top-level xid that returns `InvalidTransactionId` and ends the loop.
- **It is per tuple examined, not per tuple returned.** All 500 rows in every run were invisible.
  A scan that returns nothing at all can be the expensive one.
- **It is not I/O.** `blks_read` was 0 in all four depth runs. Because `AssignTransactionId`
  assigns ancestors before children, a transaction's xids are *consecutive*, so a chain of up to
  2,048 levels occupies one page.

That last point survives real pressure. With a 70-deep transaction held open, 200,000 xids were
then burned by a third session — 1.489 s, 134,318 xids/s — which is more than the
`NUM_SUBTRANS_BUFFERS = 32` × 2,048 = **65,536-xid window** the SLRU can hold resident. The same
500-row scan afterwards:

| | `blks_hit` | `blks_read` | `blks_written` |
|---|---|---|---|
| immediately after the savepoints | 35,500 | 0 | 0 |
| after burning 200,000 xids | **35,499** | **1** | **1** |

Exactly one physical read, and one write to evict a dirty victim. The page came back and served the
remaining 35,499 lookups from the buffer. `pg_subtrans` on disk at that point was four segment
files — `0000`, `0001`, `0002` at 262,144 bytes each (32 pages) and `0003` at 24,576 bytes
(3 pages) — which is 99 pages for 202,335 xids, matching `xid / 2048` exactly.

So the honest statement of the cost is **lock traffic, not disk**: 35,500 shared acquisitions of
`SubtransSLRULock` for one `count(*)`, each followed by a linear scan of up to 32 slots
(`slru.c` L502–L519). On a single-threaded 500-row scan that is 2 ms. Under concurrency it is
contention on one LWLock, which is the mechanism behind every `SubtransSLRULock` report in the
wild — and the thing none of the seven cheap steps in `TransactionIdIsInProgress` can help with,
because they are all per-xid and this is per-tuple.

---

## Hands-On

The cluster in a Debian/Ubuntu container is usually already there and merely stopped:
`pg_lsclusters` then `pg_ctlcluster 16 main start` (run as root). Everything below needs only
`pageinspect`; no patched build, no debugger.

**1. Read the parent pointers off disk.** This is the one that makes `pg_subtrans` concrete.

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
CREATE TABLE sub_demo(lvl int);
BEGIN;
INSERT INTO sub_demo VALUES (0);
SAVEPOINT s1; INSERT INTO sub_demo VALUES (1);
SAVEPOINT s2; INSERT INTO sub_demo VALUES (2);
SAVEPOINT s3; INSERT INTO sub_demo VALUES (3);
SELECT 'top', pg_current_xact_id()::text;
SELECT lvl, xmin::text AS subxid FROM sub_demo ORDER BY lvl;
COMMIT;
CHECKPOINT;   -- forces the dirty SLRU page out; without it you read stale bytes
```

Then, substituting the xids you saw (as superuser):

```sql
SELECT xid, get_byte(b,0) + get_byte(b,1)*256 + get_byte(b,2)*65536
            + get_byte(b,3)*16777216 AS parent_xid
FROM (SELECT xid,
             pg_read_binary_file('pg_subtrans/'||lpad(upper(to_hex(xid/2048/32)),4,'0'),
                                 ((xid/2048)%32)*8192 + (xid%2048)*4, 4) AS b
      FROM generate_series(<top>-2, <deepest>+1) AS g(xid)) s ORDER BY xid;
```

**What to look for:** each subxid's entry holds its *immediate* parent, the top-level xid holds
`0`, and the xids on either side of your transaction also hold `0` — nothing writes them. `ls -l`
on `$PGDATA/pg_subtrans` should show a single 8,192-byte file if your xids are below 2,048: one
page, 2,048 entries, four bytes each.

**2. Cross the cliff and watch it step.** Needs three sessions, and the third one is not optional.

```sql
-- session A: hold it open. D = 60 for the control, D = 70 for the cliff.
CREATE TABLE cliff(g int);  -- commit this first, B must be able to see it
BEGIN;
SAVEPOINT p1; SAVEPOINT p2; ... SAVEPOINT p70;   -- generate these, no writes needed
INSERT INTO cliff SELECT g FROM generate_series(1,500) g;  -- assigns all 71 xids at once
-- now sit here

-- session C: the bump. WITHOUT THIS THE EFFECT VANISHES.
SELECT pg_current_xact_id();

-- session B:
SET stats_fetch_consistency = none;
SELECT pg_stat_reset_slru('Subtrans');
SELECT pg_sleep(1.6);  SELECT pg_stat_clear_snapshot();
SELECT count(*) FROM cliff;                       -- returns 0
SELECT pg_sleep(1.6);  SELECT pg_stat_clear_snapshot();
SELECT name, blks_hit, blks_read FROM pg_stat_slru WHERE name = 'Subtrans';
```

**What to look for:** `blks_hit` of exactly `500 * (D+1)` at D = 70, and exactly `0` at D = 60. The
`pg_sleep(1.6)` is not superstition — `pgstat_report_stat` bails out below `PGSTAT_MIN_INTERVAL`
(1,000 ms) and the delta reads as zero without it. The bump in session C is what pushes
`latestCompletedXid` past A's subxids so that `XidInMVCCSnapshot`'s `xid >= xmax` test stops
answering first; skip it and you will measure nothing and conclude the mechanism does not exist.
Then run `\timing on` and three consecutive `count(*)`s at each depth to see the ~14× in wall clock.

**3. Force the one disk read.** With session A still holding a 70-deep transaction open, burn past
the SLRU window from session C and re-run step 2's measurement:

```sql
CREATE OR REPLACE PROCEDURE burn(n int) LANGUAGE plpgsql AS $$
BEGIN FOR i IN 1..n LOOP PERFORM pg_current_xact_id(); COMMIT; END LOOP; END $$;
CALL burn(200000);   -- must be a PROCEDURE; only CALL permits transaction control
```

**What to look for:** `blks_read` goes from 0 to exactly **1**, `blks_written` to 1, and `blks_hit`
drops by one. 200,000 > 32 × 2,048, so A's page is guaranteed evicted — and it is still one read,
not thousands, which is the consecutive-xid property paying off.

**4. Catch a combo CID being reused.** All in one session, inside the transaction:

```sql
CREATE TABLE cc(id int) WITH (fillfactor=100);
INSERT INTO cc VALUES (99);       -- commit this: the control row
BEGIN;
INSERT INTO cc SELECT g FROM generate_series(1,3) g;   -- command 0
DELETE FROM cc WHERE id IN (1,2);                      -- command 1
DELETE FROM cc WHERE id = 3;                           -- command 2
DELETE FROM cc WHERE id = 99;                          -- command 3
SELECT lp, t_xmin, t_xmax, t_field3 AS t_cid, to_hex(t_infomask),
       (t_infomask & 32) <> 0 AS combocid
FROM heap_page_items(get_raw_page('cc',0)) WHERE lp_off > 0 ORDER BY lp;
```

**What to look for:** the two rows deleted by the same command share one `t_cid`, the third gets the
next integer, and the control row has no `HEAP_COMBOCID` and holds its raw `cmax` instead. Then
repeat with the `INSERT` and the `DELETE` in two different savepoints and confirm you still get a
combo CID across two different xids.

---

## Where This Breaks Down

**The 64 is unexamined and the failure mode is invisible.** `/* XXX guessed-at value */` has
outlived several rewrites of the surrounding code. There is no GUC, and — more to the point — there
is **no counter**. `varsup.c` L249 sets `overflowed = true` and counts nothing; `pg_stat_slru`
shows `Subtrans` traffic but cannot attribute it; `pg_stat_activity` has no column for it.
`procarray.c` L312–L347 does define `xc_by_recent_xmin`, `xc_by_main_xid`, `xc_by_child_xid`,
`xc_no_overflow`, `xc_slow_answer` and friends — but only under `#ifdef XIDCACHE_DEBUG`, which is
not a build option any distribution ships. The instrumentation was written and then compiled out.
So the operational signature of a subxid-overflowed cluster is "queries got slower and
`SubtransSLRULock` appears in `pg_stat_activity.wait_event`", with no way to confirm the cause
without a patched build.

**The flag is per-backend but the damage is cluster-wide.** `GetSnapshotData` sets
`snapshot->suboverflowed` if *any* backend's cache has overflowed. One session running a PL/pgSQL
loop with an `EXCEPTION` block per iteration — each of which is an internal subtransaction
(`transam/README` L179–L186) — degrades the visibility path for every other session's snapshots,
including sessions touching entirely different tables.

**`SubTransGetParent`'s assertion is a real constraint on when you may ask.**
`Assert(TransactionIdFollowsOrEquals(xid, TransactionXmin))` (`subtrans.c` L118) means the answer is
only available above the global horizon. Below it, `TransactionIdDidCommit` gives up and *assumes*
the parent crashed (`transam.c` L156–L157 returns false; L210–L211 returns true for the abort
question). Those two assumptions are opposite, and both are correct only because a transaction
below `TransactionXmin` cannot still be running.

**`pg_subtrans` truncation is tied to the global horizon.** `TruncateSUBTRANS`
(`subtrans.c` L337–L354) runs only at checkpoint and cuts at the segment containing the oldest
`TransactionXmin`, so the file grows with transaction *age*, not with savepoint usage. Nothing
bounds nesting depth either: `AtSubCommit_childXids` (`xact.c` L1622–L1698) only `ereport`s at
`MaxAllocSize / sizeof(TransactionId)` ≈ 268 million committed subtransactions.

**Combo CIDs are quadratic in the worst case and invisible in all cases.** `comboCids` lives in
`TopTransactionContext` with no cap other than memory, no counter, and no way to inspect
`usedComboCids` from SQL. A long transaction interleaving inserts and deletes of its own rows
across many commands grows it as N(N+1)/2; you would discover this as unexplained
`TopTransactionContext` growth.

**What was *not* verified here.** The hot-standby halves of both paths — `KnownAssignedXids`,
`lastOverflowedXid` (`procarray.c` L1365–L1366, L1573–L1574) and the
`snapshot->takenDuringRecovery` branch of `XidInMVCCSnapshot` (L2345–L2378) — are read from code
and comments only, with no replica in this environment. The `XLOG_XACT_ASSIGNMENT` path was
likewise not observed in WAL. Both go to lesson 26. And the persisted `0x03` `SUB_COMMITTED`
`pg_xact` state that `transam/README` L352–L368 describes as "a very short transitory state during
main transaction commit" remains uncaught on disk — carried open from lesson 13 for a third
lesson.

---

## Further Study

- [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/README) — "Subtransaction Handling" (L148–L188), "Transaction and Subtransaction Numbering" (L190–L221), "pg_xact and pg_subtrans" (L342–L396). The last of these is the clearest prose on why the two-phase sub-commit protocol exists.
- [`src/backend/access/transam/subtrans.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/subtrans.c) — 374 lines, worth reading end to end in one sitting.
- [`src/backend/utils/time/combocid.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/time/combocid.c) — the header comment L6–L31 is the complete design rationale, including the 92,682 figure.
- `src/test/isolation/specs/subxid-overflow.spec` — named directly from `proc.h` L36 as the thing to update if `PGPROC_MAX_CACHED_SUBXIDS` ever changes.

## Next Steps

1. **Build the "missing counters" patch proposal.** With this lesson the tally is **eight**
   instances of the same shape — a correct, cheap optimisation whose failure is invisible:
   `GetVictimBuffer` retries (09), skipped cleanup locks (10), wasted `DeadLockCheck`s (11),
   multixact expansion (12), declined group clog update (13), `GetSnapshotDataReuse` hits (14),
   declined hint bits (15), and now subxid overflow (16) — whose instrumentation *already exists*
   behind `XIDCACHE_DEBUG`. The subxid case is the strongest single example because the code is
   written and merely compiled out, which makes the ask small: expose
   `xc_no_overflow`/`xc_slow_answer` and an overflow count through `pg_stat_*` rather than a
   `#define`. This is now the best contribution candidate the track has produced; write it up
   before lesson 20.
2. **Measure the concurrency shape of `SubtransSLRULock`.** Everything today was single-threaded.
   Run N readers against one overflowed transaction and find where the shared-lock acquisition rate
   stops scaling. That is the number operators actually need.
3. **Count the PL/pgSQL `EXCEPTION`-block cost.** Each block is an internal subtransaction. A loop
   with one exception block per iteration should overflow at iteration 65 if the subtransactions
   nest, and never if they are released — determine which, and whether
   `RollbackAndReleaseCurrentSubTransaction` returns the cache slot (`XidCacheRemoveRunningXids`,
   `procarray.c` L3940–L4020, only runs on *abort*).
4. **Check whether a released savepoint ever frees its cache slot.** `AtSubCommit_childXids` passes
   xids *up* the stack but nothing removes them from `PGPROC.subxids`, and `overflowed` is
   documented as never cleared (`procarray.c` L1542–L1544). Confirm that 100 sequential
   `SAVEPOINT`/`RELEASE` pairs overflow the cache exactly as 100 nested ones do.

## Sources

Read this run with `mcp__github__get_file_contents` against the track's pinned upstream release
`REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b`, or locally from the byte-identical Ubuntu
source package (see provenance note below). One line per file.

- [`src/backend/access/transam/subtrans.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/subtrans.c) — read in full, 374 lines; cited: L6–L20, L51–L55, L73–L103, L108–L135, L142–L178, L248–L278, L307–L328, L337–L354.
- [`src/include/access/subtrans.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/subtrans.h) — read in full, 29 lines: `NUM_SUBTRANS_BUFFERS` L15.
- [`src/backend/utils/time/combocid.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/time/combocid.c) — read in full, 364 lines; cited: rationale L6–L31, `GetCmin`/`GetCmax` L103–L137, `AdjustCmax` L152–L175, `AtEOXact_ComboCid` L181–L193, `GetComboCommandId` L203–L276, serialization L296–L364.
- [`src/backend/access/transam/xact.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/xact.c) — read in part of 6,279 lines: `AssignTransactionId` L626–L774, `SubTransactionIsActive` L779–L810, `TransactionIdIsCurrentTransactionId` L926–L1010, `AtSubCommit_childXids` L1622–L1698.
- [`src/backend/storage/ipc/procarray.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c) — read in part of 5,263 lines: `XIDCACHE_DEBUG` counters L312–L347, `TransactionIdIsInProgress` L1371–L1620, `XidCacheRemoveRunningXids` L3931–L4020, `DisplayXidCache` L4022–L4040.
- [`src/backend/access/transam/varsup.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c) — read in part of 678 lines: the subxid-cache registration and its barrier commentary L195–L255.
- [`src/backend/access/transam/transam.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/transam.c) — read in part of 405 lines: `TransactionIdDidCommit` L125–L172, `TransactionIdDidAbort` L187–L227, `TransactionIdCommitTree` L239–L245.
- [`src/include/storage/proc.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/storage/proc.h) — read in part of 466 lines: `PGPROC_MAX_CACHED_SUBXIDS` and `XidCacheStatus` L25–L51, `PGPROC.subxidStatus`/`subxids` L260–L262, `PROC_HDR.subxidStates` L374–L377.
- [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/README) — read in part of 913 lines: subtransaction handling L148–L188, numbering L190–L221, the subxid exemption L270–L294, `pg_xact` and `pg_subtrans` L342–L396.
- [`src/backend/utils/time/snapmgr.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/time/snapmgr.c) — read in part of 2,381 lines: `XidInMVCCSnapshot` L2287–L2381, both the `suboverflowed` and `takenDuringRecovery` forks.
- [`src/backend/access/heap/heapam_visibility.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam_visibility.c) — read in part of 1,790 lines: `HeapTupleSatisfiesMVCC` L962–L1050, specifically the hint-bit gate L970 and the own-transaction `cmin`/`cmax` comparisons L1014–L1040.
- [`src/backend/access/transam/slru.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/slru.c) — read in part of 1,615 lines: `SlruFileName` L63–L64, `SimpleLruReadPage_ReadOnly` L481–L526.
- [`src/include/access/slru.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/slru.h) — read in part of 174 lines: `SLRU_PAGES_PER_SEGMENT` L34.
- [`src/include/access/htup_details.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/htup_details.h) — read in part of 811 lines: `HeapTupleFields` L122–L132, `HEAP_COMBOCID` L195, the `t_cid` get/set macros L386–L414.
- [`src/backend/utils/adt/xid8funcs.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/adt/xid8funcs.c) — read in part of 528 lines: `pg_snapshot` struct L60–L75, `is_visible_fxid` L222–L254, `pg_current_xact_id` L366–L399, `pg_current_snapshot` L401–L445.
- [`doc/src/sgml/func.sgml`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/doc/src/sgml/func.sgml) — read in part: the `pg_current_snapshot`, `pg_visible_in_snapshot` and `xip_list` entries carrying the three explicit subxid caveats quoted in section 5.
- [PostgreSQL 16 documentation, Transaction ID and Snapshot Information Functions](https://www.postgresql.org/docs/16/functions-info.html) — the rendered form of the same caveats.

**Provenance.** Everything was read locally from the Ubuntu source package
`postgresql-16 16.15-0ubuntu0.24.04.1` (`apt-get source postgresql-16`, tenth consecutive run),
which is the same build the measuring cluster runs — `select version()` reported
`PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`. Debian's patch series is **unchanged at 14
entries** and touches none of this lesson's files. All twelve C and header files plus the README
were then **byte-verified equal to upstream `REL_16_15`** by computing
`sha1("blob <len>\0" + bytes)` locally and comparing against the blob SHAs read out of six upstream
*directory* listings — so no upstream file content entered this run, and every cited line number is
upstream's:
`subtrans.c 62bb6101`, `subtrans.h 46a473c7`, `combocid.c 0e94bc93`, `combocid.h 2b496ee6`,
`xact.c 91dbfcc0`, `proc.h e16ab4a2`, `procarray.c c81c32d0`, `transam/README 6de23787`,
`varsup.c 334adac0`, `transam.c 7629904b`, `htup_details.h e01f4f35`, `slru.h a8a424d9`.
One correction to the record: lesson 14's note recorded `subtrans.c` as 391 lines; the file at this
commit is **374** lines, and the blob SHA it recorded (`62bb6101`) is correct.

**Measurement environment.** PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, Linux 6.18,
ext4, 2 vCPU / 8 GB RAM. `block_size` 8192, `shared_buffers` 128 MB, `NUM_SUBTRANS_BUFFERS` 32,
`data_checksums` off, `wal_log_hints` off, `synchronous_commit` on. `pageinspect` only. Tables
`pg16_e1`, `pg16_e2`, `pg16_e3_*`, `pg16_e4`, `pg16_e4b`, `pg16_e5`, `pg16_e6` in the default
database.

## Takeaways

- **`pg_subtrans` is a flat `uint32` array indexed by xid**, 2,048 entries per 8 KB page, 65,536
  per segment file, holding each transaction's **immediate** parent and `0` for a top-level one. It
  is WAL-free and crash-discardable because every question asked of it is only meaningful above
  `TransactionXmin`.
- **The cost is a step function at 65, then exactly D + 1 SLRU lookups per tuple per scan.**
  Measured: 0 at depth 60, 71.0 at 70, 141.0 at 140, 211.0 at 210. The multiplier is the
  *nesting depth of the writer*, and it applies to every tuple examined, including tuples the scan
  will not return.
- **It is lock traffic, not I/O.** Because ancestors are assigned xids before their children, a
  transaction's whole chain lands on one page: `blks_read` was 0 in every depth run, and exactly
  **1** even after 200,000 xids were burned past the 65,536-xid SLRU window. The real price is
  35,500 shared `SubtransSLRULock` acquisitions for one `count(*)` — ~18 ns each, ~2 ms total,
  14× the unoverflowed scan.
- **Hint bits fix this, but only after commit.** `HeapTupleSatisfiesMVCC` L970 skips the entire
  snapshot test once `HEAP_XMIN_COMMITTED` is set — and `SetHintBits` cannot fire while the
  transaction is open. Nothing caches the mapping during the transaction's life, which is the
  entire window in which the cost is paid.
- **`PGPROC_MAX_CACHED_SUBXIDS` is 64 with `/* XXX guessed-at value */` as its justification**, the
  overflow flag is never cleared, and one backend's overflow degrades every concurrent snapshot in
  the cluster. The instrumentation to see any of this exists and is compiled out behind
  `XIDCACHE_DEBUG`.
- **A savepoint that writes nothing is free** — 1,000 consumed 0 xids — while one that writes costs
  one xid, one 4-byte entry, and one `XLOG_XACT_ASSIGNMENT` record per 64.
- **Combo CIDs are an array index smuggled into the `t_cid` field**, flagged by `HEAP_COMBOCID`
  (`0x0020`), allocated per **top** transaction and therefore shared across subtransactions — a
  tuple inserted by subxid 1759 and deleted by subxid 1760 carries one. Identical `(cmin, cmax)`
  pairs share an index, so the cost is in distinct command pairs, not rows.
- **`pg_visible_in_snapshot` is structurally blind to subxids** — the SQL `pg_snapshot` type has no
  `subxip` field at all — and will report a running subtransaction as finished. This is documented
  in three places and still easy to walk into; `pg_xact_status` is the oracle that consults
  `pg_subtrans`.
