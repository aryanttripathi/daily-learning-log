<!--
entry-meta
date: 2026-12-07
type: lesson
track: PostgreSQL
lesson: 20
category: Database Internals
title: Serializable Snapshot Isolation: SIREAD locks, the dangerous-structure test, and false positives
slug: postgres-ssi-dangerous-structure
-->

# Serializable Snapshot Isolation: SIREAD locks, the dangerous-structure test, and false positives

**2026-12-07 · PostgreSQL Track · Lesson 20 of 35**

## Where This Fits

- **Lesson 19 established the TID-recycling interlock** ([VACUUM: the two heap passes, the dead-TID store, and index bulk deletion](../2026-12-06-postgres-vacuum-two-passes/README.md)): a line pointer cannot be retired while an index entry still points at it, so `btbulkdelete` takes a cleanup lock on *every* leaf page and the heap's second pass waits behind the index phase. That interlock is the reason predicate locks can name a page or a tuple at all — the identity of `(relation, blocknum, offnum)` is stable for exactly as long as VACUUM says it is.
- **Lessons 13–19 built snapshot isolation**: xid assignment and `pg_xact`, `SnapshotData` and `HeapTupleSatisfiesMVCC`, hint bits, subtransactions, multixacts, freezing, VACUUM. All of that machinery answers one question — *is this tuple version visible to me?* — and it answers it correctly while still permitting anomalies that no serial execution of the same transactions could produce.
- **This lesson adds the layer that closes that gap**, and it is almost entirely separate code: `storage/lmgr/README-SSI` and `predicate.c`, 5,002 lines this track has never opened. SSI does not change visibility by one bit. It watches reads, watches writes, and aborts somebody. The whole of Part IV is this one lesson.
- **It sets up Part V** (lesson 21, `XLogRecord`): `PreCommit_CheckForSerializationFailure` runs *before* the commit record is flushed, which is the first time this track will care about the exact ordering inside commit. Lesson 23 (`XLogFlush`, `synchronous_commit`, group commit) inherits the question of where the SSI check sits relative to the WAL write.

Assumed known from earlier lessons and not re-explained: `SnapshotData`'s `xmin`/`xmax`/`xip`, `HeapTupleSatisfiesMVCC`'s decision order, HOT updates and when an update does *not* touch an index, line pointer flags, `pageinspect`, and the heavyweight lock manager's `LOCKTAG` and partitioning (lesson 11) — which predicate locking deliberately mirrors and deliberately diverges from.

---

## 1. The dangerous structure: one local test standing in for a global property

### 1.1 What snapshot isolation actually permits

Serializability is a property of a *schedule*: the result must equal some serial order. `README-SSI` frames it as a graph — each transaction a node, an edge `T1 → T2` meaning "T1 must appear to execute before T2". Three edge kinds exist:

| Edge | Name | Meaning |
|---|---|---|
| `T1 → T2` | wr-dependency | T2 read something T1 wrote (and T1 committed first) |
| `T1 → T2` | ww-dependency | T2 overwrote something T1 wrote |
| `T1 → T2` | **rw-antidependency** (rw-conflict) | **T1 read a version that T2 then overwrote** — T1 saw a state before T2's |

An anomaly exists exactly when this graph has a cycle (`README-SSI` L143-L148). Snapshot isolation already blocks ww-dependency cycles by first-updater-wins, and wr-dependencies cannot cycle on their own because they go forward in commit order. **rw-conflicts are the only edge SI leaves unpoliced**, and they are the only edge PostgreSQL's SSI tracks.

### 1.2 The reduction that makes it affordable

Detecting a cycle means maintaining a global graph and running a cycle search. SSI does not do that. It relies on the Cahill/Fekete result (`README-SSI` L160-L166) that **every** SI anomaly cycle contains a *dangerous structure* — two rw-conflict edges meeting at one node:

```
      Tin ------> Tpivot ------> Tout
            rw             rw
```

`Tpivot` is a transaction that both read something another transaction overwrote *and* wrote something a third transaction had already read. The test is purely local: when you add an rw-edge, look one hop in each direction. No graph traversal, no cycle search, nothing that grows with the number of transactions.

The price is stated in the same paragraph, and it is the thing worth internalising: *"there is a risk of false positives, because not every dangerous structure is embedded in an actual cycle."* Experiments E3 and E4 below construct both kinds.

Two optimizations narrow the test (`README-SSI` L176-L197):

1. **`Tout` must commit before anything else in the cycle** (Theorem 2.1 of the Cahill paper). So a dangerous structure whose `Tout` has not committed is not yet actionable — which is also why SSI never aborts anybody until one participant has successfully committed, giving the retry a chance to succeed.
2. **If `Tin` is read-only, an anomaly needs `Tout` to have committed before `Tin` took its snapshot.** `README-SSI` labels this one "an original one" and proves it in six lines at L497-L519. Section 4 measures it.

### 1.3 `SERIALIZABLEXACT`: what a transaction remembers

Everything SSI knows about a live serializable transaction is in one shared-memory struct, `predicate_internals.h` L58-L119. The fields that carry the algorithm:

| Field | Type | Role |
|---|---|---|
| `prepareSeqNo` | `SerCommitSeqNo` | set at `PreCommit`, L4712 — "about to commit" |
| `commitSeqNo` | `SerCommitSeqNo` | set shortly after commit. The comment at L63-L70 is explicit that the pair "doesn't give a strict commit order" and that the code may "err on the safe side and assume that there's a conflict" |
| `SeqNo.earliestOutConflictCommit` / `SeqNo.lastCommitBeforeSnapshot` | union | two meanings in one word, never both live at once |
| `outConflicts` | `dlist_head` | rw-edges **out**: "write transactions whose data we couldn't read" |
| `inConflicts` | `dlist_head` | rw-edges **in**: "read transactions which couldn't see our write" |
| `predicateLocks` | `dlist_head` | this xact's `PREDICATELOCK` objects |
| `possibleUnsafeConflicts` | `dlist_head` | for read-only xacts: concurrent r/w xacts that could still make them unsafe (section 4) |
| `xmin` | `TransactionId` | the snapshot's xmin |
| `finishedBefore` | `TransactionId` | invalid while running; otherwise when the struct may expire |
| `flags` | `uint32` | the twelve `SXACT_FLAG_*` bits |
| `perXactPredicateListLock` | `LWLock` | **only** used in parallel query, to protect one session's lock list against its own workers |

The twelve flags (L121-L142) are the state machine:

| Flag | Value | Set when |
|---|---|---|
| `SXACT_FLAG_COMMITTED` | `0x0001` | commit finished |
| `SXACT_FLAG_PREPARED` | `0x0002` | `PreCommit_CheckForSerializationFailure` passed, L4713 |
| `SXACT_FLAG_ROLLED_BACK` | `0x0004` | aborted |
| **`SXACT_FLAG_DOOMED`** | `0x0008` | **somebody else decided this xact must die** |
| `SXACT_FLAG_CONFLICT_OUT` | `0x0010` | has an rw-conflict out to a committed xact |
| `SXACT_FLAG_READ_ONLY` | `0x0020` | declared `READ ONLY` at snapshot time |
| `SXACT_FLAG_DEFERRABLE_WAITING` | `0x0040` | parked in `GetSafeSnapshot`, L1522 |
| `SXACT_FLAG_RO_SAFE` | `0x0080` | provably cannot be aborted — stop taking locks |
| `SXACT_FLAG_RO_UNSAFE` | `0x0100` | a deferrable wait that must be retried |
| `SXACT_FLAG_SUMMARY_CONFLICT_IN` / `_OUT` | `0x0200` / `0x0400` | the edge's other end has been summarized into `pg_serial` |
| `SXACT_FLAG_PARTIALLY_RELEASED` | `0x0800` | locks dropped early but the struct still needed |

`DOOMED` is the hinge. SSI is a *cooperative* killer: in most cases it cannot raise an error in another backend, so it sets `DOOMED` and the victim discovers it at its next write or at commit. `README-SSI` L245-L252 names the resulting gap outright — "To fully implement this guarantee there needs to be a way to roll back the active transaction for another process with a serialization failure SQLSTATE, even if it is 'idle in transaction'." That is a documented missing feature, not an oversight.

### 1.4 Where the test runs, and the ten reason codes

Two places. Every time an rw-edge is added, `FlagRWConflict` (L4440) calls `OnConflict_CheckForSerializationFailure` (L4475). And once per transaction, `PreCommit_CheckForSerializationFailure` (L4642) runs the one case edge-addition cannot see.

`OnConflict_CheckForSerializationFailure` is three independent checks against `(reader, writer)`:

- **Check 1, L4494-L4497.** `SxactIsCommitted(writer) && (SxactHasConflictOut(writer) || SxactHasSummaryConflictOut(writer))`. The writer is already gone and already had an edge out, so `reader → writer → T2` is complete and `T2` committed first. Abort.
- **Check 2, L4518-L4541.** Walk `writer->outConflicts`. The writer has become the pivot. Fire if the far transaction `t2` is at least `PREPARED` **and** committed early enough relative to three different reference points: `t2->prepareSeqNo <= reader->commitSeqNo`, `<= writer->commitSeqNo`, and — if the reader is read-only — `<= reader->SeqNo.lastCommitBeforeSnapshot`. The comment at L4512-L4516 explains why a merely-prepared `t2` counts: "T2 has already checked for conflicts, so if it commits first, making the above conflict real, it's too late for it to abort."
- **Check 3, L4554-L4588.** `SxactIsPrepared(writer) && !SxactIsReadOnly(reader)`. The *reader* has become the pivot: walk `reader->inConflicts` for a `T0` that is not doomed and either uncommitted or committed after `writer->prepareSeqNo`. The `!SxactIsReadOnly(reader)` guard in the function signature and the `!SxactIsReadOnly(t0)` test at L4583 are optimization 2 from §1.2, in code.

Victim selection, L4589-L4640, is a three-way branch: if the writer is me, `ereport` immediately; if the writer is already `PREPARED` it cannot be aborted any more, so kill the reader instead; otherwise set `DOOMED` on the writer and return. `PreCommit`'s own choice (L4694-L4707) is the opposite and the comment at L4635-L4641 says why: *"we kill the pivot transaction to make sure we make progress if the failing transaction is retried"* — the transaction that is committing writes is the one allowed through.

Ten distinct `Reason code:` strings exist in `predicate.c`. They are the only diagnostic SSI gives you, so they are worth having as a table:

| Line | Reason code | Who dies and why |
|---|---|---|
| 3941 | pivot, during conflict out checking | already `DOOMED`, noticed in `CheckForSerializableConflictOutNeeded` |
| 3977 | pivot, during conflict out checking | already `DOOMED`, noticed in `CheckForSerializableConflictOut` |
| 4010 | conflict out to old pivot *xid* | the far end was summarized into `pg_serial`; named xid |
| 4018 | pivot, with conflict out to old committed transaction *xid* | summarized far end, I am the pivot |
| 4057 | conflict out to old pivot | summarized, xid no longer resolvable |
| 4287 | pivot, during conflict in checking | already `DOOMED`, noticed at the top of `CheckForSerializableConflictIn` |
| **4606** | **pivot, during write** | I am the writer and I just closed the structure myself |
| 4618 | conflict out to pivot *xid*, during read | the writer is `PREPARED`, so the reader dies instead |
| **4665** | **pivot, during commit attempt** | somebody set `DOOMED` on me earlier; I find out now |
| 4701 | commit attempt with conflict in from prepared pivot | the pivot is already prepared, so I commit suicide |

Every abort measured in this lesson produced code 4665 — which is the signature of the cooperative kill: the decision was made by another backend, in a statement that succeeded.

```mermaid
flowchart TB
  subgraph GRAPH["The only structure SSI tracks"]
    direction LR
    TIN["Tin<br/>(reader)"]
    TP["Tpivot<br/>(reads AND writes)"]
    TOUT["Tout<br/>(writer, must commit FIRST)"]
    TIN -- "rw: Tin read what Tpivot wrote" --> TP
    TP -- "rw: Tpivot read what Tout wrote" --> TOUT
  end
  subgraph EDGEADD["Edge added: FlagRWConflict L4440 then OnConflict_CheckForSerializationFailure L4475"]
    direction TB
    C1["Check 1 L4494<br/>writer COMMITTED and has conflict-out<br/>= R to W to T2, W already gone"]
    C2["Check 2 L4518<br/>walk writer-&gt;outConflicts<br/>t2 PREPARED and committed before reader, writer, snapshot"]
    C3["Check 3 L4554<br/>writer PREPARED and reader not READ ONLY<br/>walk reader-&gt;inConflicts for a live T0"]
    C1 --> C2 --> C3
  end
  subgraph COMMIT["Commit path: PreCommit_CheckForSerializationFailure L4642"]
    direction TB
    P1["my DOOMED flag already set<br/>L4658"]
    P2["two-level walk: inConflicts, then<br/>each of THEIR inConflicts L4669-4687<br/>= I am Tout, the pivot is still live"]
    P1 --> P2
  end
  subgraph VERDICT["Victim selection"]
    direction TB
    V1["writer is me: ereport 40001 now<br/>'pivot, during write' L4606"]
    V2["writer is PREPARED: kill the reader<br/>'conflict out to pivot' L4618"]
    V3["otherwise: set SXACT_FLAG_DOOMED<br/>on the WRITER and let it find out L4639"]
    V4["doom the PIVOT, not me<br/>L4707 - I am committing writes,<br/>so letting me through guarantees progress"]
  end
  GRAPH --> EDGEADD
  GRAPH --> COMMIT
  C3 --> V1
  C3 --> V2
  C3 --> V3
  P2 --> V4
  P1 --> V5["ereport 40001<br/>'pivot, during commit attempt' L4665"]
```

### 1.5 `PreCommit`'s two-level walk

`PreCommit_CheckForSerializationFailure` (L4642-L4719) exists for one case the edge-addition path structurally cannot catch, and the comment at L4628-L4641 states it: *"The only way we could have a problem at commit is if this is the 'out' side of a pivot, and neither the 'in' side nor the pivot has yet committed."* So it walks two levels:

```c
dlist_foreach(near_iter, &MySerializableXact->inConflicts)      /* L4669 */
    if (!committed(nearConflict->sxactOut) && !doomed(...))
        dlist_foreach(far_iter, &nearConflict->sxactOut->inConflicts)   /* L4680 */
            if (farConflict->sxactOut == MySerializableXact
                || (!committed && !readOnly && !doomed))
                    nearConflict->sxactOut->flags |= SXACT_FLAG_DOOMED;  /* L4707 */
```

`near` is the pivot; `far` is `Tin`. Note the `farConflict->sxactOut == MySerializableXact` disjunct: a two-node cycle, where I am both `Tin` and `Tout`. That is ordinary write skew, and it is the branch E1 and E4 take. The `!SxactIsReadOnly(farConflict->sxactOut)` test is the same read-only optimization again, and E3 turns it on and off.

---

## 2. SIREAD locks: three granularities and a promotion cascade

### 2.1 Targets, locks, and the local shadow table

`README-SSI` L281-L285 states the design constraint that makes this unlike `lock.c`: *"Because the SIREAD locks don't block, traditional locking techniques have to be modified. Intent locking (locking higher level objects before locking lower level objects) doesn't work with non-blocking 'locks' (which are, in some respects, more like flags than locks)."* There is no lock mode matrix, no wait queue, no deadlock detector. An SIREAD lock is a note that says "somebody read this".

Three structures, two of them in shared memory:

- **`PREDICATELOCKTARGET`** (`predicate_internals.h` L284-L292) — the object. Keyed by `PREDICATELOCKTARGETTAG`, which is four bare `uint32`s (L267-L273) with a comment at L260-L265 warning that slack space must be initialized because the whole struct is hashed. The three tag shapes, L388-L404:

| Type | field1 | field2 | field3 | field4 |
|---|---|---|---|---|
| `PREDLOCKTAG_RELATION` | `dbOid` | `relOid` | `InvalidBlockNumber` | `InvalidOffsetNumber` |
| `PREDLOCKTAG_PAGE` | `dbOid` | `relOid` | `blocknum` | `InvalidOffsetNumber` |
| `PREDLOCKTAG_TUPLE` | `dbOid` | `relOid` | `blocknum` | `offnum` |

  The hierarchy is encoded in the tag itself: `GetParentPredicateLockTag` (L2011-L2048) just blanks the finest non-invalid field. There is no parent pointer anywhere.

- **`PREDICATELOCK`** (L317-L328) — the lock, keyed by the pair `(myTarget, myXact)`, i.e. two *pointers*. `predicatelock_hash` (L1358) is a custom hash function with a long comment explaining why: both hash tables share one set of partition locks, so a `PREDICATELOCK`'s hash code must agree with its target's in the low-order bits that `dynahash.c` uses for the partition number. `LOG2_NUM_PREDICATELOCK_PARTITIONS` is 4 (`lwlock.h` L102-L103), so **16 partitions**, against 16 for the heavyweight manager — the same number, for the same reason.

- **`LOCALPREDICATELOCK`** (L347-L355) — **backend-local**, not shared. Two fields beyond the tag: `held` (bool) and `childLocks` (int). This is the entire promotion mechanism, and the fact that it is process-local is what makes promotion cheap: the decision needs no shared-memory read.

Shared memory is sized once at postmaster start (`PredicateLockShmemSize`, L1296-L1343). `NPREDICATELOCKTARGETENTS()` is `max_pred_locks_per_transaction × (MaxBackends + max_prepared_xacts)` (L260-L261), the `PREDICATELOCK` table gets twice that many entries, the sum gets a 10% margin, and then the transaction structures are sized at `(MaxBackends + max_prepared_xacts) × 10` `SERIALIZABLEXACT`s with a `× 5` rw-conflict pool on top. On this cluster `MaxBackends` is 122 (`max_connections` 100 + 3 autovacuum + 1 + 8 worker processes + 10 wal senders), so **7,808 lock targets and 15,616 locks for the whole cluster** — not per backend. `README-SSI` L286-L288: *"This size cannot be changed without a restart."*

### 2.2 The promotion rule, and the formula

`CheckAndPromotePredicateLockRequest` (L2265-L2316) runs on **every** acquire. It walks ancestors, increments `childLocks` on each, remembers the **coarsest** ancestor over threshold, and acquires that one:

```c
while (GetParentPredicateLockTag(&targettag, &nexttag)) {
    targettag = nexttag;
    parentlock = hash_search(LocalPredicateLockHash, &targettag, HASH_ENTER, &found);
    if (!found) { parentlock->held = false; parentlock->childLocks = 1; }
    else parentlock->childLocks++;
    if (parentlock->childLocks > MaxPredicateChildLocks(&targettag)) {
        promotiontag = targettag;    /* keep going: want the COARSEST */
        promote = true;
    }
}
if (promote) { PredicateLockAcquire(&promotiontag); return true; }
```

`MaxPredicateChildLocks` (L2227-L2253) is where the two thresholds come from:

| Target type | Threshold |
|---|---|
| `PREDLOCKTAG_PAGE` | `max_predicate_locks_per_page` — default **2** |
| `PREDLOCKTAG_RELATION` | `max_predicate_locks_per_relation < 0 ? (max_predicate_locks_per_xact / -max_predicate_locks_per_relation) - 1 : max_predicate_locks_per_relation` |
| `PREDLOCKTAG_TUPLE` | `Assert(false)` — nothing is finer than a tuple |

At stock settings (`max_pred_locks_per_transaction` 64, `max_pred_locks_per_relation` **−2**, `max_pred_locks_per_page` 2, all confirmed `source = default` in `pg_settings`), the relation threshold is `64 / 2 − 1 = 31`. The negative-value convention means "a fraction of the per-transaction budget", so raising `max_pred_locks_per_transaction` raises the relation threshold with it. The test is strict `>`, so promotion fires at the **(threshold + 1)**-th descendant.

Release order matters and is the opposite of what intent locking would do. `PredicateLockAcquire` (L2456-L2512) creates the coarse lock *first*, then calls `DeleteChildTargetLocks` (L2153-L2226) to drop everything it covers — and `CheckForSerializableConflictIn`'s comment at L4296-L4300 explains why from the other side: *"It is important that we check for locks from the finest granularity to the coarsest granularity, so that granularity promotion doesn't cause us to miss a lock. The new (coarser) lock will be acquired before the old (finer) locks are released."* Two non-blocking data structures, no shared lock spanning the transition, and the overlap window is the only thing keeping a writer from slipping through.

```mermaid
flowchart TB
  subgraph LOCAL["LocalPredicateLockHash - per backend, NOT shared memory"]
    direction TB
    LT["LOCALPREDICATELOCK for the TUPLE tag<br/>held = true"]
    LP["LOCALPREDICATELOCK for the PAGE tag<br/>held = false, childLocks = N"]
    LR["LOCALPREDICATELOCK for the RELATION tag<br/>held = false, childLocks = M"]
  end
  subgraph SHARED["Shared memory, 16 hash partitions"]
    direction TB
    ST["PREDICATELOCKTARGET keyed by<br/>PREDICATELOCKTARGETTAG<br/>(dbOid, relOid, blocknum, offnum)"]
    SL["PREDICATELOCK keyed by<br/>(target pointer, SERIALIZABLEXACT pointer)"]
    ST --> SL
  end
  subgraph PROMOTE["CheckAndPromotePredicateLockRequest L2265 - runs on EVERY acquire"]
    direction TB
    W["walk ancestors via GetParentPredicateLockTag L2011<br/>tuple to page to relation"]
    I["childLocks++ on each ancestor"]
    T1{"childLocks &gt; max_pred_locks_per_page<br/>default 2"}
    T2{"childLocks &gt; max_pred_locks_per_xact / 2 - 1<br/>= 64/2 - 1 = 31 at defaults"}
    CO["remember the COARSEST eligible tag<br/>then PredicateLockAcquire it L2308"]
    W --> I --> T1
    I --> T2
    T1 -- "yes" --> CO
    T2 -- "yes" --> CO
  end
  subgraph CASCADE["The cascade, measured"]
    direction TB
    X1["acquiring the PAGE lock is itself an acquire,<br/>so it bumps the RELATION childLocks again"]
    X2["5 tuple reads on ONE page with page=4, rel=5<br/>gave a RELATION lock, not a page lock:<br/>5 tuples + 1 page = 6 &gt; 5"]
    X1 --> X2
  end
  LT --> W
  LP --> T1
  LR --> T2
  CO --> ST
  CO --> X1
  CO --> DEL["DeleteChildTargetLocks L2153<br/>drops every finer lock the new one covers,<br/>AFTER the coarse lock exists"]
```

### E2 — The promotion thresholds, exact, and the cascade

`pg20_h`: 12,000 rows, `int` + `int` + `char(8)`, `fillfactor=100`, 77 heap pages, **157 rows per page**, pkey on `id`. One session opens `BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE`, sets `enable_seqscan=off` and `enable_bitmapscan=off`, runs *k* single-row index lookups selecting the non-indexed column `v`, then sleeps; a second session counts `pg_locks` rows with `mode = 'SIReadLock'` per relation.

**E2a — all *k* reads on heap page 0 (ids 1…k):**

| *k* | SIREAD on `pg20_h` | SIREAD on `pg20_h_pkey` |
|---|---|---|
| 1 | `tuple` × 1 | `page` × 1 |
| 2 | `tuple` × 2 | `page` × 1 |
| **3** | **`page` × 1** | `page` × 1 |
| 4 | `page` × 1 | `page` × 1 |
| 10 | `page` × 1 | `page` × 1 |

The cliff is at *k* = 3 and nowhere else: `childLocks` on page 0 reaches 3, `3 > 2` fires, and the three tuple locks are **gone** — replaced by one page lock, not supplemented by it. The index side is one page lock from the first read, because an index scan locks the leaf page it lands on, never the index tuple (§3.2).

**E2b — one read on each of *p* distinct heap pages:**

| *p* | SIREAD on `pg20_h` | SIREAD on `pg20_h_pkey` |
|---|---|---|
| 2 | `tuple` × 2 | `page` × 1 |
| 30 | `tuple` × 30 | `page` × 13 |
| **31** | **`tuple` × 31** | `page` × 13 |
| **32** | **`relation` × 1** | `page` × 14 |
| 33 | `relation` × 1 | `page` × 14 |
| 40 | `relation` × 1 | `page` × 17 |

31 tuple locks survive; the 32nd collapses all of them into one. `(64 / 2) − 1 = 31` predicted it to the lock. The index relation's counter is separate and still at 14, well under 31, so the index keeps page granularity while the heap has gone to relation granularity — **the two relations promote independently**, which is why a query can hold a coarse heap lock and a fine index lock at the same time.

**E2c — move the GUCs and watch the formula move.** Both are `PGC_SIGHUP`, so `ALTER SYSTEM` + `pg_reload_conf()` is enough. Set `max_pred_locks_per_page = 4`, `max_pred_locks_per_relation = 5`:

| Scenario | Expected from the formula | Measured |
|---|---|---|
| 4 reads on one page | page threshold 4, `4 > 4` false → 4 tuple locks | `tuple` × 4 ✓ |
| **5 reads on one page** | page threshold fires → **1 page lock** | **`relation` × 1** ✗ |
| 5 reads on 5 distinct pages | relation threshold 5, `5 > 5` false → 5 tuple locks | `tuple` × 5 ✓ |
| 6 reads on 6 distinct pages | `6 > 5` fires → 1 relation lock | `relation` × 1 ✓ |

Three of four as predicted, and **the fourth is the finding**: five reads on one page produced a *relation* lock, skipping the page level entirely. The reason is in the recursion. `PredicateLockAcquire(page tag)` calls `CheckAndPromotePredicateLockRequest(page tag)` in turn (L2495-L2500), which bumps the relation's `childLocks` **again**. So the relation counter counted five tuple acquires plus one page acquire — `6 > 5` — and promoted immediately. **Promotion cascades, and the relation-level counter is incremented once per descendant lock *acquired*, including the ones promotion itself creates.** At stock settings the cascade is invisible because 3 tuples + 1 page = 4 is nowhere near 31; shrink the relation budget and it surfaces at once.

---

## 3. Where locks are taken and where conflicts are checked

### 3.1 The two gates

Nothing happens unless `SerializationNeededForRead` (L512-L549) or `SerializationNeededForWrite` (L556-L575) says so. The read gate, in order:

1. `MySerializableXact == InvalidSerializableXact` → false. This is how `READ COMMITTED` and `REPEATABLE READ` pay nothing: no struct, no checks.
2. `!IsMVCCSnapshot(snapshot)` → false. Excludes `CLUSTER` and `REINDEX`, which participate wholesale through `TransferPredicateLocksToHeapRelation` and `CheckTableForSerializableConflictIn` instead.
3. **`SxactIsROSafe(MySerializableXact)` → `ReleasePredicateLocks(false, true)` and false.** The first read after a read-only transaction becomes provably safe drops every lock it holds and resets `MySerializableXact`, so every later call short-circuits at step 1. Section 4 measures this.
4. `!PredicateLockingNeededForRelation(relation)` → false. L494-L510: temp tables and non-user relations are out, matching `README-SSI` L202-L206 — *"those areas in PostgreSQL which don't use SI can't be brought under SSI."*

The write gate is the same minus the snapshot and the RO-safe step, plus one side effect: `CheckForSerializableConflictIn` sets `MyXactDidWrite = true` at L4295, which is how a transaction that was not *declared* `READ ONLY` but never wrote still gets some of the read-only treatment at commit.

### 3.2 Heap rules versus index rules

These are genuinely different policies, and the difference is the single most useful thing to know about SSI's false positives.

**Heap** (`README-SSI` L304-L323, and the call sites):

| Access | Lock taken | Code |
|---|---|---|
| Sequential or sample scan | **whole relation**, at `beginscan`, before a single tuple is examined | `heapam.c` L1032-L1041 |
| Index scan fetching a heap tuple | that **tuple** | `heapam.c` L1468, L1615; `heapam_handler.c` L2217 |
| Bitmap heap scan | that tuple | `heapam_handler.c` L2217 |
| Index-only scan, page not all-visible | the heap **page** | `nodeIndexonlyscan.c` L229 |
| Writing a heap tuple | checks tuple, then page, then relation | `heapam.c` L2817, L3803 |
| **Inserting** a heap tuple | checks **relation only** — `CheckForSerializableConflictIn(relation, NULL, InvalidBlockNumber)` | `heapam.c` L1931, L2218, L2488 |

That last row is the asymmetry. `README-SSI` L320-L323 spells it out: *"Inserting a new tuple creates a rw-conflict with any transaction holding a SIREAD lock on the entire relation. It doesn't conflict with page-level locks, because page-level locks are only used to aggregate tuple locks. Unlike index page locks, they don't lock 'gaps' on the page."* A heap page lock covers the tuples that were there; it is not a gap lock. An index page lock is.

`PredicateLockTID` (L2560-L2595) also has two early exits worth knowing: if `relation->rd_index == NULL` and `TransactionIdIsCurrentTransactionId(tuple_xid)`, return — you wrote it, so you already hold a write lock on it, and `README-SSI` L309-L314 argues this is safe because an rw-conflict there would also be a ww-dependency, which has stricter enforcement. Then a "quick-but-not-definitive" relation-level `PredicateLockExists` probe, which the comment at L2578-L2582 is careful to describe as one-sided: it never returns early when the relation is *not* locked, but may miss that it is.

**Index AMs** (`README-SSI` L328-L345). The correctness requirement is stated in terms of *re-execution*: an insert must conflict if, after it, re-running the other transaction's index scan *"would access the heap for a row not accessed during the previous execution."* So index locks are gap locks and they are taken at page granularity:

| AM | Read side | Write side |
|---|---|---|
| nbtree | `PredicateLockPage` on each leaf page scanned (`nbtsearch.c` L1413, L2037, L2139, L2451); `PredicateLockRelation` only when the index is **empty** (L1395, L2439) | `CheckForSerializableConflictIn` on the leaf page about to receive the entry (`nbtinsert.c` L251, L639) |
| hash | `hashsearch.c` L175, L352 | `hashinsert.c` L95 |
| gist | `gistget.c` L346 | `gist.c` L1301 |
| gin | 7 call sites in `ginget.c`, including the metapage at L1847 | `gininsert.c` L219/L229, `ginbtree.c` L94, `ginfast.c` L295/L359 |
| any | — | `indexam.c` L231; `PredicateLockRelation` at L311 for a bitmap scan |

`nbtsearch.c` L1382-L1400 has the one case where ordering is subtle enough to need a retry: on an *empty* index there is no leaf page to lock, so the code takes a relation lock and then **re-runs `_bt_search`**, because *"it's possible for another transaction to insert data between `_bt_search()` and `PredicateLockRelation()`"*. Page splits and deletions move the gaps, so they move the locks: `PredicateLockPageSplit` (L3083) and `PredicateLockPageCombine` (L3168) are called from `nbtpage.c` L2194, `hashpage.c` L1105, `gist.c` L356, `gindatapage.c` L1826 and `ginvacuum.c` L160.

### E1 — Write skew, and why the textbook demo never shows you a tuple lock

Classic write skew on `pg20_ws` (4 rows, one page, pkey). T1 sums `class = 1` then inserts a `class = 2` row; T2 sums `class = 2` then inserts a `class = 1` row. Both read 20. Timeline: T1 begins at t=0, T2 at t=0.5, both insert at ≈t=1.5-2.0, T1 commits at ≈t=3.0, T2 at ≈t=4.0.

`pg_locks` at t=2.2:

```
632|relation|pg20_ws|||SIReadLock
633|relation|pg20_ws|||SIReadLock
```

Outcome: T1 `COMMIT`; T2 `ERROR: could not serialize access due to read/write dependencies among transactions` / `DETAIL: Reason code: Canceled on identification as a pivot, during commit attempt.`

Two things to take from it. First, the abort came from code **4665** — T1's `PreCommit` walk found itself at the far end of its own pivot and set `DOOMED` on T2; T2's own statement had already succeeded. Second, **both transactions hold a relation-level lock, not tuple locks.** A 4-row table on one page is seq-scanned, and `heapam.c` L1041 locks the relation before examining anything. The docs say it plainly: *"A sequential scan will always necessitate a relation-level predicate lock."* Every write-skew demo written against a tiny table is therefore demonstrating relation-granularity conflict detection, and tells you nothing about whether tuple-level detection would have aborted anybody. E4 is the experiment that separates them.

### E4 — A false positive manufactured by one extra read

Both runs are identical except for how many rows T1 reads. `pg20_k`: 8,000 rows, **`fillfactor=70`** so that an update of the non-indexed column `v` stays HOT and inserts **no index entry** (confirmed: `n_tup_upd = 1`, `n_tup_hot_upd = 1`). Heap page 0 holds ids 1-109.

- **T1**: `SELECT v FROM pg20_k WHERE id = 1..k` (index scans), then `UPDATE pg20_c SET v = v + 1 WHERE id = 1`, then commit.
- **T2**: `SELECT v FROM pg20_c WHERE id = 1`, then `UPDATE pg20_k SET v = v + 1 WHERE id = 100`, then commit.

T1 and T2 touch **disjoint rows of `pg20_k`** in both runs: T1 reads ids 1-3 at most, T2 writes id 100. The mutual rw-conflict through `pg20_c` is identical in both runs.

| *k* | T1's SIREAD on `pg20_k` | T1 | T2 |
|---|---|---|---|
| 2 | `tuple` × 2 | `COMMIT` | **`COMMIT`** |
| 3 | `page` × 1 | `COMMIT` | **40001, code 4665** |

That is the whole experiment. One extra `SELECT` of a row nobody writes crosses `max_pred_locks_per_page`, the two tuple locks become one page lock, the page lock covers id 100, T2's write now creates the second rw-edge, the structure closes, and T2 dies. **No anomaly was possible in either run.** `README-SSI` L265-L268: *"Coarse granularities can cause some false positive indications of conflict. The number of false positives can be influenced by plan choice."* This is that sentence, costing one transaction.

**The first attempt at this experiment failed, and the failure is the better lesson.** With `fillfactor=100` the same A/B aborted T2 at *both* k=2 and k=3. With a full page the update of `v` cannot be HOT, so it inserts into `pg20_k_pkey` — and T1's index scan is holding a `page` SIREAD lock on the leaf page that covers ids 1 through roughly 360, id 100 included. The index gap lock created the edge that the heap tuple locks had correctly declined to create. **Index-level predicate locks are coarser than heap-level ones by design, so a non-HOT update can be aborted by a reader that provably never read the row.** Whether an `UPDATE` is HOT is therefore an input to your serialization-failure rate, which means `fillfactor` is too.

---

## 4. Read-only transactions, the safe snapshot, and structural false positives

### 4.1 Three levels of read-only

SSI treats "read-only" as three distinct states, and they cost three different amounts:

| State | Flag | Takes SIREAD locks? | Can be aborted? |
|---|---|---|---|
| Not declared read-only, happens not to write | `MyXactDidWrite` stays false | yes | yes, but excluded by several tests |
| `SERIALIZABLE READ ONLY` | `SXACT_FLAG_READ_ONLY` | yes, until it becomes RO-safe | yes |
| `SERIALIZABLE READ ONLY DEFERRABLE` | `_READ_ONLY` + `_RO_SAFE` after the wait | **no, never** | **no, never** |

The middle row is the interesting one, because it can become the bottom row mid-transaction. `SetPossibleUnsafeConflict` (L662-L686) registers, for each read-only transaction, the set of concurrent r/w transactions that could still make it unsafe, in `possibleUnsafeConflicts`. As each of those finishes, if it committed without a conflict out to an earlier snapshot, it is removed. When the list empties, the reader is flagged `RO_SAFE`, and the next `SerializationNeededForRead` call drops all its locks (L539-L543). `FlagSxactUnsafe` (L695) is the other outcome: an r/w transaction that *did* have a problematic conflict out marks the reader `RO_UNSAFE`.

`GetSafeSnapshot` (L1497-L1555) turns that from luck into a guarantee. It is only reachable with `Assert(XactReadOnly && XactDeferrable)`, and it loops:

```c
snapshot = GetSerializableTransactionSnapshotInt(origSnapshot, NULL, InvalidPid);
if (MySerializableXact == InvalidSerializableXact)
    return snapshot;                      /* no concurrent r/w xacts; trivially safe */
MySerializableXact->flags |= SXACT_FLAG_DEFERRABLE_WAITING;
while (!(dlist_is_empty(&MySerializableXact->possibleUnsafeConflicts) ||
         SxactIsROUnsafe(MySerializableXact))) {
    LWLockRelease(SerializableXactHashLock);
    ProcWaitForSignal(WAIT_EVENT_SAFE_SNAPSHOT);     /* L1528 */
    LWLockAcquire(SerializableXactHashLock, LW_EXCLUSIVE);
}
...
if (SxactIsROUnsafe(...)) { ReleasePredicateLocks(false, false); continue; }  /* throw it away, retry */
Assert(SxactIsROSafe(MySerializableXact));
ReleasePredicateLocks(false, true);        /* L1552 */
return snapshot;
```

Note what the retry does: an unsafe candidate snapshot is **discarded and a new one taken** (with a `DEBUG2` "deferrable snapshot was unsafe; trying a new one"), so a deferrable transaction can wait more than once. The docs call this *"the only case where Serializable transactions block but Repeatable Read transactions don't."*

### E5 — The safe snapshot, measured from a second session

Writer: `BEGIN SERIALIZABLE; UPDATE pg20_a SET v = v + 1 WHERE id = 1; pg_sleep(2.0); COMMIT`. Reader, starting 0.5 s later: `BEGIN SERIALIZABLE READ ONLY [DEFERRABLE]`, then three index reads on `pg20_k` ids 1-3, then a long sleep. A third session samples `pg_stat_activity` joined to `pg_locks`.

**At t=1.5, while the writer is still open:**

| Variant | reader `state` | `wait_event_type/wait_event` | reader's query | reader's SIREAD locks | `pg_safe_snapshot_blocking_pids` |
|---|---|---|---|---|---|
| `READ ONLY` | active | `Timeout/PgSleep` | `select pg_sleep(2.5)` — already past its reads | **2** | — |
| `READ ONLY DEFERRABLE` | active | **`IPC/SafeSnapshot`** | `select v from pg20_k where id = 1` — **stuck on its first read** | **0** | **the writer's pid** |

**At t=4.0, after the writer has committed and the reader is mid-sleep, per backend:**

| Variant | reader's SIREAD locks |
|---|---|
| `READ ONLY` | **2** |
| `READ ONLY DEFERRABLE` | **0** |

Four facts out of two runs. The deferrable reader blocks on its **first read**, not at `BEGIN` — the snapshot is acquired lazily, so the wait surfaces at the first statement that needs one. `GetSafeSnapshotBlockingPids` (L1567) is exposed as `pg_safe_snapshot_blocking_pids()` and names the exact transaction you are waiting on, which is the only SSI wait that is diagnosable this way. The deferrable reader holds **zero** predicate locks at every point — not "fewer", zero, because `ReleasePredicateLocks(false, true)` at L1552 runs before it reads anything and `SerializationNeededForRead` then short-circuits for the rest of the transaction. And the non-deferrable reader's **2** locks are one heap page lock on `pg20_k` (three reads on page 0 promoted, per E2a) plus one leaf-page lock on `pg20_k_pkey` — it is still fully instrumented, and still abortable.

The practical consequence, stated as a rule: a long-running reporting query at `SERIALIZABLE READ ONLY DEFERRABLE` costs one wait at the start and **nothing** thereafter — no shared-memory lock entries, no conflict checks, no risk of 40001. The same query at `SERIALIZABLE READ ONLY` pays per page read and can be killed hours in.

### E3 — The structural false positive, and the read-only optimization that fixes it

This one is three transactions and a genuine `Tin → Tpivot → Tout` chain, not a two-node cycle.

- **T1** (`t=0`): `BEGIN SERIALIZABLE [READ ONLY]`; `SELECT v FROM pg20_a WHERE id = 1`; sleep 6; commit.
- **T2** (`t=0.5`): `BEGIN SERIALIZABLE`; `SELECT v FROM pg20_b WHERE id = 1`; at `t≈1.5` `UPDATE pg20_a SET v = v + 1 WHERE id = 1` → **edge T1 → T2**; commit at `t≈4.0`.
- **T3** (`t=2.0`): `BEGIN SERIALIZABLE`; `UPDATE pg20_b SET v = v + 1 WHERE id = 1` → **edge T2 → T3**; commit at `t≈3.0`.

T2 is the pivot. T3 is `Tout` and commits first, which satisfies optimization 1. T3's `PreCommit` walk finds `T3->inConflicts = {T2}`, then `T2->inConflicts = {T1}`, and dooms T2.

| T1 declared | T1 | T2 | T3 |
|---|---|---|---|
| `READ WRITE` (default) | COMMIT | **40001, code 4665** | COMMIT |
| **`READ ONLY`** | COMMIT | **COMMIT** | COMMIT |

**There is no cycle in either run.** T1 read `pg20_a` before T2 wrote it, so T1 precedes T2. T2 read `pg20_b` before T3 wrote it, so T2 precedes T3. The serial order T1, T2, T3 reproduces both results exactly. The first run aborts a transaction to prevent an anomaly that cannot occur — the textbook false positive, and it is not caused by granularity, by plan choice, or by anything tunable. It is caused by the algorithm being a local test.

The second run is the fix, and it is one word in the `BEGIN`. The test at `predicate.c` L4683-L4685 is

```c
if (farConflict->sxactOut == MySerializableXact
    || (!SxactIsCommitted(farConflict->sxactOut)
        && !SxactIsReadOnly(farConflict->sxactOut)      /* <-- T1 READ ONLY lands here */
        && !SxactIsDoomed(farConflict->sxactOut)))
```

and `README-SSI`'s own proof (L497-L519) is what licenses skipping it: for a cycle to exist there must be some `T0` preceding `Tin`, the last edge into a read-only `Tin` must be a wr-dependency, which means `T0` committed before `Tin` started, which combined with "`Tout` commits first" means `T0` committed before `Tout` started — so the closing edge cannot exist.

So: **declaring a reporting transaction `READ ONLY` is not a hint and not a micro-optimization; it removes it from the set of transactions that can serve as `Tin` in somebody else's dangerous structure.** `README-SSI` L228-L231 lists it as the first performance recommendation and this is why.

### 4.2 What happens to the bookkeeping afterwards

Three mechanisms keep shared memory bounded, all worth knowing exist even though this lesson did not measure them:

- **`ClearOldPredicateLocks`** (L3636) and `SetNewSxactGlobalXmin` (L3190) release finished transactions once no live serializable xact can still need them. `README-SSI` L456-L460 notes this is a divergence from the Cahill thesis, which tracks the oldest *active* xid; PostgreSQL tracks the oldest snapshot xmin among serializable transactions.
- **`SummarizeOldestCommittedSxact`** (L1442) and `SerialAdd` (L842) push a committed transaction's conflict information into the `pg_serial` SLRU when the `SERIALIZABLEXACT` pool is exhausted, replacing it with the two `SXACT_FLAG_SUMMARY_CONFLICT_*` bits. That is a lossy compression: once summarized, the specific far-end identity is gone, every check becomes "assume conflict", and reason codes 4010/4018/4057 are the aborts it produces. `CheckPointPredicate` (L1010) truncates it.
- **Two-phase commit** gets full support: `AtPrepare_PredicateLocks` (L4729) writes every held lock into the 2PC state file and `predicatelock_twophase_recover` (L4848) rebuilds them, which is why `SXACT_FLAG_PREPARED` appears throughout the conflict tests as a state that can persist for a long time rather than for microseconds.

---

## Hands-On

Everything below ran on the container's pre-installed `postgresql-16` cluster. Start it with `pg_ctlcluster 16 main start` as root; harness scripts must live somewhere the `postgres` user can read (`/var/tmp/pglab`, not a home directory).

### 1. See the granularity cliff yourself (the cheapest useful exercise)

```sql
CREATE TABLE p20 (id int primary key, v int, pad char(8))
  WITH (autovacuum_enabled=off, fillfactor=100);
INSERT INTO p20 SELECT g, g, 'x' FROM generate_series(1, 12000) g;
VACUUM ANALYZE p20;

-- session 1
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SET enable_seqscan = off; SET enable_bitmapscan = off;
SELECT v FROM p20 WHERE id = 1;
SELECT v FROM p20 WHERE id = 2;      -- stop here, then look
-- SELECT v FROM p20 WHERE id = 3;   -- then run this and look again
```

```sql
-- session 2
SELECT locktype, relation::regclass, page, tuple, mode
FROM pg_locks WHERE mode = 'SIReadLock' ORDER BY 2, 3, 4;
```

**What to look for:** two rows with `locktype = 'tuple'` after the second read; after the third, those two rows are *gone* and exactly one `locktype = 'page'` row has taken their place. Then re-run the whole thing without `SET enable_seqscan = off` and watch a single `relation` row appear before you have read anything — that is `heapam.c` L1041 and it is the reason small-table demos teach you nothing about granularity.

### 2. Find your own promotion threshold arithmetic

```sql
SELECT current_setting('max_pred_locks_per_transaction')::int AS per_xact,
       current_setting('max_pred_locks_per_relation')::int    AS per_rel,
       current_setting('max_pred_locks_per_page')::int        AS per_page,
       CASE WHEN current_setting('max_pred_locks_per_relation')::int < 0
            THEN current_setting('max_pred_locks_per_transaction')::int
                 / (-current_setting('max_pred_locks_per_relation')::int) - 1
            ELSE current_setting('max_pred_locks_per_relation')::int
       END AS relation_threshold;
```

**What to look for:** `31` on a stock cluster. Then verify it empirically by reading one row from each of *n* distinct heap pages — `SELECT v FROM p20 WHERE id = $1` for the first id on each page, which you can enumerate with `SELECT (ctid::text::point)[0]::int AS pg, min(id) FROM p20 GROUP BY 1 ORDER BY 1` — and bisecting until the lock count collapses to one `relation` row. It will be at threshold + 1 exactly.

### 3. Reproduce E4's false positive and then remove it

Run E4 exactly as described in §3 with `fillfactor=70` and *k* = 2, then *k* = 3. **What to look for:** T2 commits at *k* = 2 and fails at *k* = 3, with the only difference being a `SELECT` of a row T2 never touches. Then raise `max_pred_locks_per_page` to 8 (`ALTER SYSTEM SET` + `SELECT pg_reload_conf()`; note it is `PGC_SIGHUP`, not `PGC_POSTMASTER`) and re-run *k* = 3 — T2 commits again. You have just traded shared memory for a lower abort rate, which is exactly the tradeoff the docs' tuning list offers.

### 4. Watch a deferrable transaction wait, and confirm it then costs nothing

```sql
-- session 1
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
UPDATE p20 SET v = v + 1 WHERE id = 500;      -- hold it open

-- session 2
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE;
SELECT v FROM p20 WHERE id = 1;               -- this blocks

-- session 3
SELECT pid, state, wait_event_type, wait_event,
       pg_safe_snapshot_blocking_pids(pid) AS blocked_by,
       (SELECT count(*) FROM pg_locks l WHERE l.pid = a.pid AND l.mode='SIReadLock') AS sireads
FROM pg_stat_activity a WHERE backend_type = 'client backend';
```

**What to look for:** session 2 showing `IPC` / `SafeSnapshot` with `sireads = 0` and `blocked_by` naming session 1's pid. Commit session 1 and sample again: session 2 proceeds and `sireads` **stays at 0** for the rest of its life. Drop `DEFERRABLE` and repeat — now it never waits, and `sireads` climbs with every page it reads.

### 5. Read the reason code, not the message

Every serialization failure carries the same `errmsg` and a different `errdetail`, and `errdetail_internal` goes to the client, so psql shows it as `DETAIL:` with no settings change.

**What to look for:** `pivot, during commit attempt` means **another backend doomed you** while all your own statements succeeded — retry is likely to work. `during write` means you closed the structure yourself. `conflict out to old pivot` means the far end had been summarized into `pg_serial`, i.e. you are over capacity and now taking *capacity-induced* false positives on top of the structural ones. Three different responses; the `errmsg` cannot tell them apart.

---

## Where This Breaks Down

- **False positives are not a bug and cannot be tuned away.** E3 aborts a transaction with no cycle anywhere, at tuple granularity, with no resource pressure. The dangerous-structure test is deliberately sound-but-incomplete, and `README-SSI` L167-L175 trades that for "keeping the detection overhead low". Any retry loop you write must treat 40001 as normal, not exceptional.
- **Granularity promotion converts memory pressure into aborts** (E4), and the promotion is per-(transaction, relation), so a query plan change can move you across the cliff without any schema or data change. The docs' advice to lower `random_page_cost` to favour index scans is really advice to keep predicate locks fine-grained, and it is in direct tension with picking the fastest plan.
- **Index predicate locks are coarser than heap ones and you do not control them.** A leaf page covers hundreds of keys. Any insert into that key range conflicts with any scan that touched the page, and a non-HOT update is an insert (E4's first attempt). `fillfactor`, column width and whether the updated column is indexed all feed into the abort rate.
- **A sequential scan is a relation lock, always**, taken before a single tuple is examined (`heapam.c` L1032-L1041). On small tables SSI effectively degrades to table-level conflict detection, which is why the familiar write-skew demos all work and tell you nothing.
- **The killer is cooperative, and the victim may be asleep.** `DOOMED` is a flag; the doomed transaction learns about it at its next write or at commit. `README-SSI` L245-L252 names the missing capability — cancelling a transaction that is `idle in transaction`. So a doomed transaction can hold its snapshot, pin `GlobalXmin` and block VACUUM (lesson 18's `OldestXmin`) indefinitely while being already dead. `idle_in_transaction_session_timeout` is the only defence.
- **Capacity is fixed at postmaster start and overflow is lossy.** `max_pred_locks_per_transaction` is `PGC_POSTMASTER`; exceeding the `SERIALIZABLEXACT` pool triggers `SummarizeOldestCommittedSxact`, after which conflict information is a single bit and every check errs toward abort. The degradation is silent — there is no counter for it (see Next Steps).
- **SSI covers only what uses snapshot isolation.** System catalogs, temp tables, sequences and hint-bit writes are outside it (`README-SSI` L202-L206, `PredicateLockingNeededForRelation` L494-L510). A business rule enforced through `nextval()` is not protected by `SERIALIZABLE` and never was.
- **It is all-or-nothing across sessions.** A single `READ COMMITTED` writer pays nothing and is invisible to SSI, so it can produce the exact anomaly the serializable transactions are paying to prevent. `README-SSI` L208-L212 says the quiet part: if you want SSI to enforce a rule, *every* transaction must run at `SERIALIZABLE`.

---

## Further Study

- [`src/backend/storage/lmgr/README-SSI`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/README-SSI) — 646 lines, and the only document that both states the algorithm and argues for the optimizations. The "Innovations" section (L405-L560) is the part no paper covers.
- [PostgreSQL 16 documentation, 13.2 Transaction Isolation](https://www.postgresql.org/docs/16/transaction-iso.html) — the Serializable section's tuning list is short and every item on it now has a mechanism behind it.
- [`src/backend/storage/lmgr/README`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/README) — read alongside `README-SSI` for the contrast: the heavyweight manager's conflict table, wait queues and deadlock detector are exactly what SSI does not have.
- [`src/backend/access/nbtree/nbtsearch.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/nbtree/nbtsearch.c) and [`nbtinsert.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/nbtree/nbtinsert.c) — the gap-locking side, and a preview of lessons 28-30.
- The two papers `README-SSI` L20-L32 cites: Cahill, Röhm and Fekete, *Serializable isolation for snapshot databases*, SIGMOD '08, [doi.acm.org/10.1145/1376616.1376690](http://doi.acm.org/10.1145/1376616.1376690); and Cahill's thesis, [hdl.handle.net/2123/5353](http://hdl.handle.net/2123/5353). Neither was fetched this run — these are the README's own citations, reproduced as it gives them.

## Next Steps

1. **Write the missing-counter contribution. It is now twelve instances deep and was already overdue before this lesson.** Lesson 20's instance is as strong as lesson 19's: **nothing counts serialization failures, nothing counts granularity promotions, and nothing counts `SummarizeOldestCommittedSxact` calls.** `pg_stat_database` has `deadlocks` but no `serialization_failures`. There is no way to answer "is my abort rate rising because of load or because I have crossed a promotion threshold", and no way to know you have entered the lossy summarization regime at all. Previous eleven: 09 `GetVictimBuffer` retries, 10 skipped cleanup locks, 11 wasted `DeadLockCheck`s, 12 multixact expansion, 13 declined group clog update, 14 `GetSnapshotDataReuse` hits, 15 declined hint bits, 16 subxid overflow, 17 `mXactCache` hit rate, 18 discarded freeze plans, 19 pass-2 page visits and WAL bytes.
2. **Measure the summarization regime.** Drive the `SERIALIZABLEXACT` pool to exhaustion — `(MaxBackends + max_prepared_xacts) × 10` entries, so it needs either many concurrent serializable transactions or a lowered `max_connections` — and catch reason codes 4010/4018/4057. That is the one false-positive class this lesson did not reach, and it is the one that shows up in production first.
3. **Exercise the `DOOMED`-but-idle hole.** Doom a transaction, leave it `idle in transaction`, and measure how long it pins `GlobalXmin` and blocks VACUUM from advancing `relfrozenxid` (lesson 18's machinery). `README-SSI` L245-L252 says the capability to cancel it does not exist; quantifying the cost is the argument for adding it.
4. **Settle the index-AM gap-locking comparison.** `README-SSI` L347-L365 lists optimizations that are "not all implemented yet". GIN's six write-side call sites versus nbtree's two, and GIN's metapage lock at `ginget.c` L1847, suggest GIN's false-positive rate is structurally worse. Lesson 30 (the index AM interface) is the natural home.
5. **Part V boundary re-verification of the Debian patch series is due at lesson 21 and is still outstanding.** This run confirmed the series is still 14 patches and found that it touches `guc_tables.c` — see Sources — but the full per-file audit has not been done since lesson 18.
6. **Inherited and unchanged:** lesson 19's parallel-vacuum DSM question (`pg_stat_progress_vacuum.max_dead_tuples` when `dead_items` lives in DSM); lesson 24's `GetRedoRecPtr()` / `DELAY_CHKPT_START` / FPI-volume question; lesson 26's hot-standby halves of the subtransaction paths; lessons 31-32's unspent arXiv:2608.06043.

## Sources

Local tree: Ubuntu source package `postgresql-16` **16.15-0ubuntu0.24.04.1**, unpacked this run. Upstream reference: `postgres/postgres` at **`7d3e000c5961a544302072058a1184e9a588837b`** (`REL_16_15`). Each blob SHA below was computed locally as `sha1("blob <len>\0" + bytes)` and compared against the SHA in a GitHub **directory listing** taken at that commit; `html_url` from the same listing supplies the permalink, so every link is to bytes actually read. **Eleven files verified byte-equal across four listings, all on the first attempt.**

| File | Blob SHA | Bytes / lines | What was read |
|---|---|---|---|
| [`storage/lmgr/README-SSI`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/README-SSI) | `50d2ecca` | 30,579 / 646 | L13-L33 (papers), L107-L197 (SSI algorithm, both optimizations), L199-L252 (caveats), L253-L300 (predicate locking), L301-L345 (heap and index AM rules), L405-L560 (innovations, the read-only proof) |
| [`storage/lmgr/predicate.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/predicate.c) | `44c6a136` | 162,782 / 5,002 | L256-L262, L494-L575 (both gates), L606-L726, L1296-L1357 (shmem sizing, custom hash), L1442-L1566 (summarization, `GetSafeSnapshot`), L2011-L2048, L2153-L2330 (`MaxPredicateChildLocks`, `CheckAndPromotePredicateLockRequest`), L2392-L2607 (acquire, relation/page/TID), L3083-L3190, L3636-L3774, L3930-L4105 (all ten reason codes), L4275-L4330, L4440-L4719 (the three checks and `PreCommit`), L4729-L4880 (2PC) |
| [`include/storage/predicate_internals.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/storage/predicate_internals.h) | `93f84500` | 17,478 / 478 | L58-L142 (`SERIALIZABLEXACT`, all twelve flags), L144-L247, L255-L367 (the four lock structs plus `LOCALPREDICATELOCK`), L388-L404 (the three tag macros), L428-L462 |
| [`include/storage/predicate.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/storage/predicate.h) | `cd48afa1` | 3,227 / 87 | L58-L71 (the complete external API: eleven functions) |
| [`include/storage/lwlock.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/storage/lwlock.h) | `cab38447` | 7,898 / 222 | L102-L112 (`LOG2_NUM_PREDICATELOCK_PARTITIONS` = 4) |
| [`storage/lmgr/README`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/README) + [`lock.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/lock.c) | `45de0fd2`, `ec8113bd` | 40,727 / 731; 143,692 / 4,695 | read for contrast with `README-SSI`; no line cited |
| [`access/heap/heapam.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c) | `b2516535` | 341,768 / 10,793 | L1032-L1041 (relation lock on seq/sample scan), L1468-L1471, L1609-L1615, L1755, L1931/L2218/L2488 (insert → relation-only check), L2817, L3803, L10703-L10792 |
| [`access/heap/heapam_handler.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam_handler.c) | `5a17112c` | 76,500 / 2,615 | L2217-L2220, L2408 (bitmap and sample scan call sites) |
| [`access/nbtree/nbtsearch.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/nbtree/nbtsearch.c) | `b4d28313` | 77,883 / 2,528 | L1382-L1413 (the empty-index relation lock and the `_bt_search` retry), L2037, L2139, L2439-L2451 |
| [`access/nbtree/nbtinsert.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/nbtree/nbtinsert.c) | `d33f814a` | 106,369 / 3,022 | L251, L639 (leaf-page conflict-in), L1219 (`PredicateLockPageSplit`) |

**Not blob-verified, and why.** `src/backend/utils/misc/guc_tables.c` is the **second file this track has found that Debian patches**: local `2f6ac1f2` / 132,434 bytes against upstream `5b047b2def7d225b06c4f5abb30209a134521b3e`, and `50-per-version-dirs.patch` is in `debian/patches/series`, which touches it. So the GUC definitions quoted in §2.2 (`max_pred_locks_per_transaction` default 64 min 10, `max_pred_locks_per_relation` default −2 and `PGC_SIGHUP`, `max_pred_locks_per_page` default 2 min 0) are cited as read from the **local Debian tree at L2621-L2652**, with no upstream permalink and no claim about upstream line numbers. The default *values* are independently confirmed from the running server: `pg_settings` reports 64, −2 and 2 with `source = default`, which is the stronger evidence. The hash, gist, gin, `nbtpage.c`, `indexam.c`, `nodeIndexonlyscan.c` and `tablecmds.c` call sites listed in §3.2 come from a `grep` of the same local tree and are given as a census, not as verified line citations.

**Patch series status.** Still **14 patches** in `debian/patches/series`, unchanged since 2026-11-28, touching 23 files. None of the eleven verified files above is among them. `bufmgr.c` and now `guc_tables.c` are the two patched files this track has read. **The Part V boundary re-verification is due at lesson 21 and has not been done.**

**Web pages fetched this run.** [PostgreSQL 16 docs, Transaction Isolation](https://www.postgresql.org/docs/16/transaction-iso.html) (served as a stored copy, `retrieved_at: 2026-12-06 12:40 UTC`).

**Measurement environment.** PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1) on x86_64-pc-linux-gnu, gcc 13.3.0, Linux 6.18.44, ext4, 2 vCPU / 8 GB. `block_size` 8192, `max_connections` 100, `MaxBackends` 122, `max_prepared_transactions` 0, `data_checksums` off. **All three `max_pred_locks_*` GUCs at their defaults for E1, E2a, E2b, E3, E4 and E5**; E2c set two of them by `ALTER SYSTEM` + `pg_reload_conf()` and reset them in the same run (`pg_settings.source` confirmed back to `default`). `postgresql.conf` was not edited and **the cluster was not restarted at any point**. Throwaway tables, all in the default database: `pg20_ws`, `pg20_g`, `pg20_h`, `pg20_k`, `pg20_a`, `pg20_b`, `pg20_c`. Harness scripts in `/var/tmp/pglab`.

## Takeaways

- **SSI is one local test standing in for a global property.** rw-conflicts are the only edge snapshot isolation leaves unpoliced, every anomaly cycle contains two adjacent rw-edges, so checking one hop in each direction on every new edge is sufficient — and it is deliberately not necessary. False positives are the price, and `README-SSI` names the price in the same paragraph as the theorem.
- **The abort you see is almost never the abort that was decided.** Nine of the ten reason codes come from a backend other than the victim's. `Canceled on identification as a pivot, during commit attempt` — the only code every experiment here produced — means somebody set your `DOOMED` flag while all your own statements succeeded.
- **Granularity promotion is exact arithmetic on a backend-local counter, and it cascades.** `childLocks > max_pred_locks_per_page` (2) and `childLocks > max_pred_locks_per_xact / 2 − 1` (31) predicted the cliffs at 3 tuples and 32 pages to the lock. Acquiring a promoted lock is itself an acquire, so the relation counter counts the page locks promotion created — which is how five reads on one page can produce a *relation* lock.
- **One extra `SELECT` can abort a transaction that reads nothing it writes.** E4's two runs touch disjoint rows and differ only in a third read that crosses the page threshold. Promotion replaced two tuple locks with one page lock, the page lock covered a row nobody read, and the dangerous structure closed. Plan choice and `fillfactor` are inputs to your serialization-failure rate.
- **`READ ONLY` is a correctness argument, not a hint.** The same three-transaction schedule aborts the pivot when `Tin` is read-write and commits cleanly when `Tin` is declared `READ ONLY`, because a read-only `Tin` cannot have the wr-dependency the closing edge would need. `READ ONLY DEFERRABLE` goes further: it waits once, then holds **zero** predicate locks and can never be aborted.
- **A sequential scan is a relation-level predicate lock taken before the first tuple is read.** Every small-table write-skew demo is therefore a demonstration of table-granularity detection. If you want to know what SSI will do to your workload, you have to test it at the table sizes and plans you actually run.
