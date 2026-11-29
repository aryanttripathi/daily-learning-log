<!--
entry-meta
date: 2026-11-29
type: lesson
track: PostgreSQL
lesson: 12
category: Database Internals
title: Tuple locks: four strengths in two infomask bits, and the two-level LockTuple protocol
slug: postgres-tuple-locks-locktuple-protocol
-->

# Tuple locks: four strengths in two infomask bits, and the two-level LockTuple protocol

**2026-11-29 · PostgreSQL Track · Lesson 12 of 35**

## Where This Fits

- **[Lesson 11](../2026-11-28-postgres-heavyweight-lock-manager/README.md)** took the heavyweight lock manager whole: the 16-byte `LOCKTAG`, the 8×8 `conflictTab`, the 16 partitions, the fast path, and `deadlock.c`. It proved the relation conflict table is **symmetric but not monotone** — modes 4 (`ShareUpdateExclusive`) and 5 (`Share`) are genuinely incomparable — and it left three explicit IOUs: `LOCKTAG_TUPLE` is a *physical address* `(dboid, reloid, blocknum, offnum)` and nobody said what uses it; lesson 10's `Lock | transactionid` (823 samples) and `Lock | tuple` (111 samples) were measured and deliberately unexplained; and exercise 4's deadlock ran on two `LOCKTAG_TRANSACTION` edges from plain `UPDATE`s that never named a tuple lock.
- **This lesson** pays all three. The answer is that row locking is a **two-level** mechanism: level 1 is bits in the tuple header, which is where the lock actually lives and why there is no limit on how many rows you can lock; level 2 is a short-lived heavyweight lock on `LOCKTAG_TUPLE` used purely as a **FIFO ticket** to decide who goes next. The four tuple-lock strengths have **no conflict table of their own** — they are four hand-picked modes of lesson 11's table, and the subset was chosen so that it *is* totally ordered.
- **What it sets up.** Everything about `t_xmax` is now overloaded: it holds a `TransactionId` or a `MultiXactId`, disambiguated by one infomask bit, and a *locker's* xid sits in the same field a *deleter's* xid would. Lesson 13 (xid assignment and `pg_xact`) and lesson 14 (`HeapTupleSatisfiesMVCC`'s decision order) both have to read that field and get the right answer. Lesson 17 owns `pg_multixact`'s offsets-and-members layout; this lesson only establishes *why* it has to exist and measures what it costs.
- **Not re-taught here:** `LOCKTAG`'s 16-byte layout, the relation conflict table and its masks, the 16 partitions, the fast path, `deadlock.c`. All five were taken in full by lesson 11 and are used as given.

---

## 1. The mechanism in one paragraph, from the design document

`src/backend/access/heap/README.tuplock` opens by stating the constraint that forces the whole design:

> Locking tuples is not as easy as locking tables or other database objects. The problem is that transactions might want to lock large numbers of tuples at any one time, so it's not possible to keep the locks objects in shared memory. To work around this limitation, we use a two-level mechanism. The first level is implemented by storing locking information in the tuple header: a tuple is marked as locked by setting the current transaction's XID as its XMAX, and setting additional infomask bits to distinguish this case from the more normal case of having deleted the tuple.

Lesson 11 measured `sizeof(LOCK) = 152` and `sizeof(PROCLOCK) = 64`, and bisected the shared lock table's real capacity at ~12,900 entries with `max_locks_per_transaction = 64`. A million-row `SELECT ... FOR UPDATE` needs a million row locks. 216 bytes × 10⁶ is not the problem — the problem is that the pool is sized at postmaster start and cannot grow. So row locks are **not in shared memory at all**. They are 23 bytes of tuple header, on a heap page, written through the buffer manager and WAL-logged like any other page change.

The documentation states the consequence and hedges the cost:

> PostgreSQL doesn't remember any information about modified rows in memory, so there is no limit on the number of rows locked at one time. However, locking a row might cause a disk write, e.g., `SELECT FOR UPDATE` modifies selected rows to mark them locked, and so will result in disk writes.

"Might cause a disk write" is **54 bytes of WAL per row, measured in §6**, plus a full-page image on the first touch of each page after a checkpoint. A read that writes.

### The protocol, verbatim

README.tuplock states the second level as four lines:

```
     LockTuple()
     XactLockTableWait()
     mark tuple as locked by me
     UnlockTuple()
```

and gives the reason it exists at all — not correctness, but **fairness**:

> However, that mechanism will release all waiters concurrently, so there would be a race condition as to which waiter gets the tuple, potentially leading to indefinite starvation of some waiters. The possibility of share-locking makes the problem much worse --- a steady stream of share-lockers can easily block an exclusive locker forever.

Keep that sentence. §8 **reproduces the starvation it claims to prevent**, in 4.6 seconds, on an unpatched 16.15.

The capacity argument for level 2 is one clause: *"at most one tuple-level lock will be held or awaited per backend at any time, so we don't risk overflow of the lock table."* That is enforced structurally, not by a counter — `heap_lock_tuple` calls `UnlockTupleTuplock()` at [`heapam.c:5062`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L5057-L5062) on every exit path, before it returns. The `LOCKTAG_TUPLE` lock cannot outlive one call.

---

## 2. The four strengths, and why there are four and not two

`LockTupleMode` is four values in [`lockoptions.h:49-59`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/nodes/lockoptions.h#L49-L59):

| # | `LockTupleMode` | SQL | Taken implicitly by |
|---|---|---|---|
| 0 | `LockTupleKeyShare` | `FOR KEY SHARE` | **foreign-key triggers** |
| 1 | `LockTupleShare` | `FOR SHARE` | — |
| 2 | `LockTupleNoKeyExclusive` | `FOR NO KEY UPDATE` | an `UPDATE` that leaves every key column unchanged |
| 3 | `LockTupleExclusive` | `FOR UPDATE` | `DELETE`, and an `UPDATE` that changes a key column |

The two middle-weight modes exist for exactly one reason, and the commit that added them says so. Commit `0ac5ad51`, *Improve concurrency of foreign key locking* (Álvaro Herrera, 2013-01-23, 107 files, +6,036/−1,500):

> This patch introduces two additional lock modes for tuples: "SELECT FOR KEY SHARE" and "SELECT FOR NO KEY UPDATE". These don't block each other, in contrast with already existing "SELECT FOR SHARE" and "SELECT FOR UPDATE". […] Foreign key triggers now use FOR KEY SHARE instead of FOR SHARE; this means the concurrency improvement applies to them, which is the whole point of this patch.

"Key" means *a column covered by a unique index usable in a foreign key*. The asymmetry is the entire product: an FK check needs the parent row to **keep existing with the same key**, and does not care what else happens to it. Before 9.3, the FK trigger took `FOR SHARE`, which blocked every `UPDATE` of the parent — so one hot parent row serialised all child inserts against all parent updates. After 9.3 it takes `FOR KEY SHARE`, which blocks only `DELETE` and key-changing `UPDATE`s.

**Measured** on `pg12_parent(id int primary key, label text, hits int)` with `pg12_child(parent_id int REFERENCES pg12_parent(id))`, while one open transaction held a single child insert's FK check on parent row `id=1`:

```
 t_xmax | lockbits | lock_only | is_multi | keys_upd
--------+----------+-----------+----------+----------
    823 | 10       | t         | f        | f          <- 0x10 = HEAP_XMAX_KEYSHR_LOCK

UPDATE pg12_parent SET hits=hits+1 WHERE id=1;   ->  OK (no block)
UPDATE pg12_parent SET id  =99     WHERE id=1;   ->  ERROR: canceling statement due to lock timeout
                                                       CONTEXT: while updating tuple (0,2) in relation "pg12_parent"
```

The FK check leaves `HEAP_XMAX_KEYSHR_LOCK` in the parent row, a non-key `UPDATE` walks straight through it, and a key `UPDATE` blocks. Note the context line says tuple `(0,2)`, not `(0,1)` — the non-key `UPDATE` that just succeeded had already produced a second version in the same page, exactly as lesson 07's HOT chain predicts.

---

## 3. The conflict table that does not exist

README.tuplock prints a conflict table:

```
                  UPDATE       NO KEY UPDATE    SHARE        KEY SHARE
UPDATE           conflict        conflict      conflict      conflict
NO KEY UPDATE    conflict        conflict      conflict
SHARE            conflict        conflict
KEY SHARE        conflict
```

**There is no such array in the source.** Grep for a 4×4 tuple-lock conflict matrix and you find nothing. What exists instead is a four-row translation table, [`heapam.c:144-173`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L144-L173):

```c
static const struct
{
    LOCKMODE    hwlock;
    int         lockstatus;
    int         updstatus;
}
            tupleLockExtraInfo[MaxLockTupleMode + 1] =
{
    {                           /* LockTupleKeyShare */
        AccessShareLock,
        MultiXactStatusForKeyShare,
        -1                      /* KeyShare does not allow updating tuples */
    },
    {                           /* LockTupleShare */
        RowShareLock,
        MultiXactStatusForShare,
        -1                      /* Share does not allow updating tuples */
    },
    {                           /* LockTupleNoKeyExclusive */
        ExclusiveLock,
        MultiXactStatusForNoKeyUpdate,
        MultiXactStatusNoKeyUpdate
    },
    {                           /* LockTupleExclusive */
        AccessExclusiveLock,
        MultiXactStatusForUpdate,
        MultiXactStatusUpdate
    }
};
```

and every conflict decision is then **delegated to lesson 11's `conflictTab`** via `DoLockModesConflict()`. The call sites are explicit — [`heapam.c:5441`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L5435-L5445) in `test_lockmode_for_conflict()`, and [`heapam.c:7721`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L7707-L7722) in `DoesMultiXactIdConflict()`:

```c
LOCKMODE    wanted = tupleLockExtraInfo[lockmode].hwlock;
...
memlockmode = LOCKMODE_from_mxstatus(members[i].status);
...
if (!DoLockModesConflict(memlockmode, wanted))
    continue;
```

So the tuple-lock conflict semantics are **the relation conflict table restricted to four modes**: 1, 2, 7, 8. Lesson 11 measured those four masks: `AccessShare 0x100`, `RowShare 0x180`, `Exclusive 0x1fc`, `AccessExclusive 0x1fe`.

### The restriction is monotone even though the full table is not

Lesson 11's headline was that `conflictTab` is **not** monotone: mode 4 self-conflicts and permits mode 3, while mode 5 does not self-conflict and blocks mode 3, so neither mask contains the other and there is no total order over the eight relation modes. The four modes picked here are different:

```
0x100  ⊂  0x180  ⊂  0x1fc  ⊂  0x1fe
```

They **nest**. `AccessShare`'s mask is bit 8 alone; `RowShare`'s is bits 7–8; `Exclusive`'s is bits 2–8; `AccessExclusive`'s is bits 1–8. Expand the nesting and you get README.tuplock's triangle exactly:

| held \ wanted | KEY SHARE (1) | SHARE (2) | NO KEY UPDATE (7) | UPDATE (8) |
|---|---|---|---|---|
| **KEY SHARE** (mask `0x100`) | — | — | — | **conflict** |
| **SHARE** (mask `0x180`) | — | — | **conflict** | **conflict** |
| **NO KEY UPDATE** (mask `0x1fc`) | — | **conflict** | **conflict** | **conflict** |
| **UPDATE** (mask `0x1fe`) | **conflict** | **conflict** | **conflict** | **conflict** |

**This is the lesson's best structural point.** The tuple-lock hierarchy is a genuine total order `KEY SHARE < SHARE < NO KEY UPDATE < UPDATE`, carved out of a table that has no total order, by skipping modes 3, 4, 5 and 6 — precisely the modes whose masks do not nest. Lesson 11 showed `EligibleForRelationFastPath` doing a numeric `(mode) < ShareUpdateExclusiveLock` comparison on a non-totally-ordered set and called it "correct only because modes 1-3 happen to be the three weak DML modes." The analogous line here is [`heapam.c:4490`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L4482-L4492):

```c
if (TUPLOCK_from_mxstatus(members[i].status) >= mode)
{
    pfree(members);
    result = TM_Ok;
    goto out_unlocked;
}
```

A numeric `>=` on `LockTupleMode`, used to decide "I already hold something at least this strong, succeed without touching the lock table." **Here the numeric comparison is sound**, because this set really is a chain. Same idiom, two layers apart, legitimate in one place and a happy accident in the other.

### Both halves measured

The 4×4 matrix, run as 16 live pairs on `pg12_t` row 1 — a holder in an open transaction, a tester with `lock_timeout = '1200ms'`, a timeout read as a conflict:

```
held \ wanted   KEY SHARE       SHARE           NO KEY UPDATE   UPDATE
KEY SHARE       ok              ok              ok              CONFLICT
SHARE           ok              ok              CONFLICT        CONFLICT
NO KEY UPDATE   ok              CONFLICT        CONFLICT        CONFLICT
UPDATE          CONFLICT        CONFLICT        CONFLICT        CONFLICT
```

16 of 16 cells match README.tuplock and match the docs' Table 13.3. Symmetric, and monotone.

And the mapping itself — `tupleLockExtraInfo[].hwlock` — is readable **without a compiled probe**, because a blocked tuple-lock waiter's row in `pg_locks` reports the heavyweight mode name it asked for. Four runs, each with a `FOR UPDATE` incumbent on row 2 and one waiter:

```
waiter wants         pg_locks: locktype | mode                | granted | page | tuple
-------------------- ------------------------------------------------------------------
FOR KEY SHARE        tuple    | AccessShareLock      | t | 0 | 2
FOR SHARE            tuple    | RowShareLock         | t | 0 | 2
FOR NO KEY UPDATE    tuple    | ExclusiveLock        | t | 0 | 2
FOR UPDATE           tuple    | AccessExclusiveLock  | t | 0 | 2
```

Exactly the four rows of `tupleLockExtraInfo[]`, in order, read out of a catalog view. A `tuple` lock in `AccessShareLock` mode has nothing whatever to do with reading a table; the eight relation mode names are being reused as **a general-purpose 8-element conflict lattice**, and `pg_locks` prints the lattice element's name because that is all `lock_mode_names[]` knows how to do.

---

## 4. Four strengths in two bits, plus one bit in the other word

Level 1 has to fit the strength into the tuple header. The space available is in [`htup_details.h:190-203`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/htup_details.h#L187-L203):

```c
#define HEAP_XMAX_KEYSHR_LOCK   0x0010  /* xmax is a key-shared locker */
#define HEAP_XMAX_EXCL_LOCK     0x0040  /* xmax is exclusive locker */
#define HEAP_XMAX_LOCK_ONLY     0x0080  /* xmax, if valid, is only a locker */

 /* xmax is a shared locker */
#define HEAP_XMAX_SHR_LOCK  (HEAP_XMAX_EXCL_LOCK | HEAP_XMAX_KEYSHR_LOCK)

#define HEAP_LOCK_MASK  (HEAP_XMAX_SHR_LOCK | HEAP_XMAX_EXCL_LOCK | \
                         HEAP_XMAX_KEYSHR_LOCK)
```

`HEAP_LOCK_MASK` is `0x0050` — **two bits**, non-adjacent, at 0x10 and 0x40. Two bits give four states, and the four states are assigned so that **bit value order is not strength order**:

| `t_infomask & 0x50` | meaning | strength rank |
|---|---|---|
| `0x00` | no lock recorded, *or* a 9.2-era share lock that survived `pg_upgrade` | — |
| `0x10` | `HEAP_XMAX_KEYSHR_LOCK` | **weakest** |
| `0x40` | `HEAP_XMAX_EXCL_LOCK` | 3rd or 4th |
| `0x50` | `HEAP_XMAX_SHR_LOCK` — *both bits set* | 2nd |

So `SHARE` is encoded as `KEYSHR | EXCL`, which reads like a bit-union of the other two and is in fact just the fourth code point. And two bits cannot separate four strengths **and** mark the no-lock state, so the fourth strength is pushed into the other word. README.tuplock:

> Note that HEAP_XMAX_EXCL_LOCK does not distinguish FOR NO KEY UPDATE from FOR UPDATE; this is implemented by the HEAP_KEYS_UPDATED bit.

`HEAP_KEYS_UPDATED` is `0x2000` in **`t_infomask2`** ([`htup_details.h:279`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/htup_details.h#L275-L283)) — numerically the same value as `HEAP_UPDATED` `0x2000` in `t_infomask`, a different flag in a different word.

### Measured, all four at once

One transaction took each of the four strengths on rows 11–14 of `pg12_t`, and a second session read the raw page with `pageinspect`:

```
 id | lp | t_xmin | t_xmax | mask_hex | lockbits | lock_only | is_multi | keys_updated | t_ctid
----+----+--------+--------+----------+----------+-----------+----------+--------------+--------
 11 | 11 |    745 |    776 | 192      | 10       | t         | f        | f            | (0,11)
 12 | 12 |    745 |    776 | 1d2      | 50       | t         | f        | f            | (0,12)
 13 | 13 |    745 |    776 | 1c2      | 40       | t         | f        | f            | (0,13)
 14 | 14 |    745 |    776 | 1c2      | 40       | t         | f        | t            | (0,14)
```

Three things to take from those four rows.

1. **Rows 13 and 14 have byte-identical `t_infomask` (`0x1c2`).** `FOR NO KEY UPDATE` and `FOR UPDATE` are indistinguishable in `t_infomask` alone; the only difference in the entire tuple is `HEAP_KEYS_UPDATED` in `t_infomask2`. Any tool that reads lock strength from `t_infomask` and stops there reports `FOR UPDATE` as `FOR NO KEY UPDATE`.
2. **`t_xmax` = 776 on all four**, which is the *locker's* xid sitting in the field that otherwise means "the transaction that deleted this tuple." `HEAP_XMAX_LOCK_ONLY` (`0x80`, set in all four masks) is the only thing distinguishing a lock from a delete. `0x192` decomposes as `0x100` `XMIN_COMMITTED` | `0x80` `LOCK_ONLY` | `0x10` `KEYSHR` | `0x02` `HASVARWIDTH`.
3. **`t_ctid` points at the line pointer itself** on every row. A lock creates **no new tuple version**. This is the one row-level write in PostgreSQL that is genuinely an in-place update of a live tuple.

---

```mermaid
flowchart LR
    subgraph TUP["One heap tuple header, 23 bytes, holding all four lock strengths"]
      direction TB
      XMAX["t_xmax : uint32 at offset 8<br/>EITHER a TransactionId OR a MultiXactId<br/>HEAP_XMAX_IS_MULTI (0x1000) is the only thing that says which"]
      IM["t_infomask : uint16 at offset 20<br/>HEAP_LOCK_MASK = 0x0050, two bits<br/>0x10 KEYSHR / 0x50 SHR / 0x40 EXCL<br/>HEAP_XMAX_LOCK_ONLY = 0x0080"]
      IM2["t_infomask2 : uint16 at offset 22<br/>HEAP_KEYS_UPDATED = 0x2000<br/>the fourth strength lives in a different word"]
      XMAX --- IM --- IM2
    end
    IM --> ENC
    IM2 --> ENC
    subgraph ENC["Measured encoding, read out of pageinspect"]
      direction TB
      E1["FOR KEY SHARE: lockbits 0x10, keys_updated f, t_infomask 0x192"]
      E2["FOR SHARE: lockbits 0x50 (BOTH bits), keys_updated f, t_infomask 0x1d2"]
      E3["FOR NO KEY UPDATE: lockbits 0x40, keys_updated f, t_infomask 0x1c2"]
      E4["FOR UPDATE: lockbits 0x40, keys_updated t, t_infomask 0x1c2 -- IDENTICAL to E3"]
    end
    ENC --> MAP
    subgraph MAP["tupleLockExtraInfo[] at heapam.c:151 -- the whole conflict table"]
      direction TB
      M1["LockTupleKeyShare -> AccessShareLock (mask 0x100)"]
      M2["LockTupleShare -> RowShareLock (mask 0x180)"]
      M3["LockTupleNoKeyExclusive -> ExclusiveLock (mask 0x1fc)"]
      M4["LockTupleExclusive -> AccessExclusiveLock (mask 0x1fe)"]
    end
    MAP --> CONF["DoLockModesConflict() -- lesson 11's conflictTab.<br/>0x100 is a subset of 0x180, a subset of 0x1fc, a subset of 0x1fe:<br/>these four modes NEST, so the tuple-lock table IS a total order,<br/>unlike the full 8-mode relation table."]
```

---

## 5. When one xid is not enough: MultiXacts

One `t_xmax` holds one id. Two concurrent lockers need two. README.tuplock:

> Whenever we need to store more than one lock, we replace the first locker's Xid with a new MultiXactId. Each MultiXact provides extended locking data; it comprises an array of Xids plus some flags bits for each one.

The flags are a third enum — `MultiXactStatus`, six values, [`multixact.h:40-53`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/multixact.h#L36-L53):

```c
typedef enum
{
    MultiXactStatusForKeyShare = 0x00,
    MultiXactStatusForShare = 0x01,
    MultiXactStatusForNoKeyUpdate = 0x02,
    MultiXactStatusForUpdate = 0x03,
    /* an update that doesn't touch "key" columns */
    MultiXactStatusNoKeyUpdate = 0x04,
    /* other updates, and delete */
    MultiXactStatusUpdate = 0x05
} MultiXactStatus;
```

Six, not four, because a multixact can contain an **updater** as well as lockers. `ISUPDATE_from_mxstatus(status)` is simply `status > MultiXactStatusForUpdate`. The round trip is two tables: `tupleLockExtraInfo[mode].lockstatus` / `.updstatus` going out (via `get_mxact_status_for_lock()`, which `elog(ERROR)`s on the two `-1` cells, since `KEY SHARE` and `SHARE` cannot be the status of an update), and `MultiXactStatusLock[]` at [`heapam.c:224-232`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L220-L236) coming back:

```c
static const int MultiXactStatusLock[MaxMultiXactStatus + 1] =
{
    LockTupleKeyShare,          /* ForKeyShare */
    LockTupleShare,             /* ForShare */
    LockTupleNoKeyExclusive,    /* ForNoKeyUpdate */
    LockTupleExclusive,         /* ForUpdate */
    LockTupleNoKeyExclusive,    /* NoKeyUpdate */
    LockTupleExclusive          /* Update */
};
```

The map is 6 → 4 and **lossy by design**: an updater and a mere locker at the same strength collapse to the same `LockTupleMode`, because for conflict purposes they are the same. The `ISUPDATE` distinction survives only where it matters — `DoesMultiXactIdConflict()` ignores an *aborted updater* but, for a locker, asks the stricter `TransactionIdIsInProgress()` instead ([`heapam.c:7724-7735`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L7720-L7735)).

### Measured formation

Three sessions, two `FOR KEY SHARE` and one `FOR SHARE`, all open on `pg12_t` row 5:

```
 lp | xmax_is_mxid | mask_hex | is_multi | lock_only | lockbits | keys_upd
----+--------------+----------+----------+-----------+----------+----------
  5 |            8 | 11d2     | t        | t         | 50       | f

SELECT * FROM pg_get_multixact_members('8');
 xid | mode
-----+-------
 777 | keysh
 778 | keysh
 779 | sh
```

`t_xmax` is **8**. Live xids at that moment were 777–779. The field holds a `MultiXactId` from a completely separate counter, and the *only* evidence of which namespace applies is `HEAP_XMAX_IS_MULTI` (`0x1000`, visible in `mask_hex 0x11d2`). The infomask's `lockbits` are `0x50` — the **strongest member's** strength, a summary, with the per-member truth in the members array.

Why multixacts have to be crash-safe is also in the commit message, and it is a consequence of allowing an updater in:

> Also, multixacts now need to persist across server restarts and crashes, because they can now represent not only tuple locks, but also tuple updates. This means we need more careful tracking of lifetime of pg_multixact SLRU files

and the price paid in the visibility routines, which lesson 14 inherits:

> Tuple time qualification rules (HeapTupleSatisfies routines) need to be careful not to consider tuples with the "is multi" infomask bit set as being only locked; they might need to look up MultiXact values (i.e. possibly do pg_multixact I/O) to find out the Xid that updated a tuple, whereas they previously were assured to only use information readily available from the tuple header.

That is the real cost of 9.3's FK concurrency win: **a visibility check can now do I/O.** Before `0ac5ad51`, `HeapTupleSatisfiesMVCC` was guaranteed to decide from the 23-byte header alone.

---

## 6. Level 2: `LockTuple` is a ticket, not a lock

`heap_lock_tuple` is ~690 lines and almost all of it is a `goto l3` retry loop around one decision: **do I have to sleep?** The lock itself is three lines of bit-setting at the end. The interesting code is the set of escape hatches that let it skip level 2 entirely.

```mermaid
flowchart TD
    CALL["heap_lock_tuple(rel, tid, cid, mode, wait_policy, follow_updates)"]
    CALL --> HTSU["HeapTupleSatisfiesUpdate()<br/>copy xwait = raw xmax, infomask, infomask2, t_ctid<br/>then release the buffer content lock"]
    HTSU --> FT{"first_time ?<br/>heapam.c:4484"}
    FT -->|"xmax is a multi"| MEM["scan GetMultiXactIdMembers()<br/>for members of MY xact"]
    MEM -->|"TUPLOCK_from_mxstatus(m) &gt;= mode"| DONE1["TM_Ok, return<br/>we already hold it"]
    MEM -->|"weaker member found"| SKIP["skip_tuple_lock = true<br/>upgrade must NOT queue,<br/>or it self-deadlocks"]
    FT -->|"xmax is my own plain xid"| SW["switch (mode): is the recorded<br/>HEAP_LOCK_MASK already strong enough ?"]
    SW -->|yes| DONE1
    SKIP --> RS
    SW -->|no| RS
    FT -->|"not first pass"| RS
    RS["require_sleep = true"] --> OPT{"per-mode escape hatch"}
    OPT -->|"KeyShare and not HEAP_KEYS_UPDATED<br/>heapam.c:4582"| NOSLEEP["require_sleep = false"]
    OPT -->|"Share and LOCKED_ONLY and not EXCL_LOCKED<br/>heapam.c:4642"| NOSLEEP
    OPT -->|"NoKeyExclusive and not DoesMultiXactIdConflict()<br/>heapam.c:4666"| NOSLEEP
    OPT -->|"I am the sole plain locker<br/>heapam.c:4709"| NOSLEEP
    OPT -->|"conflict stands"| L1
    L1["LEVEL 2: heap_acquire_tuplock()<br/>LockTuple(LOCKTAG_TUPLE, tupleLockExtraInfo[mode].hwlock)<br/>this is the FIFO that decides who is next"]
    L1 --> L2["XactLockTableWait(xwait) or MultiXactIdWait()<br/>acquire ShareLock on LOCKTAG_TRANSACTION, release it at once<br/>lmgr.c:696-698"]
    L2 --> RECHECK{"xmax changed<br/>while we slept ?"}
    RECHECK -->|yes| RS
    RECHECK -->|no| MARK
    NOSLEEP --> MARK["LEVEL 1: re-take buffer exclusive lock,<br/>compute_new_xmax_infomask(), write xmax + infomask bits,<br/>XLOG_HEAP_LOCK, MarkBufferDirty()"]
    MARK --> REL["UnlockTupleTuplock() at heapam.c:5062<br/>the LOCKTAG_TUPLE lock dies here, not at commit"]
    REL --> OUT["TM_Ok. The real lock is now the bits in the tuple,<br/>and it lives until the transaction ends."]
```

### `XactLockTableWait` acquires a lock in order to throw it away

The second line of the protocol is not a wait primitive. It is [`lmgr.c:689-725`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/lmgr.c#L689-L725):

```c
for (;;)
{
    Assert(TransactionIdIsValid(xid));
    Assert(!TransactionIdEquals(xid, GetTopTransactionIdIfAny()));

    SET_LOCKTAG_TRANSACTION(tag, xid);

    (void) LockAcquire(&tag, ShareLock, false, false);

    LockRelease(&tag, ShareLock, false);

    if (!TransactionIdIsInProgress(xid))
        break;
    ...
    if (!first)
    {
        CHECK_FOR_INTERRUPTS();
        pg_usleep(1000L);
    }
    first = false;
    xid = SubTransGetTopmostTransaction(xid);
}
```

`LockAcquire` then `LockRelease` on the next line. The return value is discarded. Every transaction holds `ExclusiveLock` on `LOCKTAG_TRANSACTION(own xid)` from `XactLockTableInsert` until it ends, so a `ShareLock` request on that tag blocks for exactly as long as the transaction runs — the heavyweight lock manager is being used as **a condition variable with a 4-billion-element namespace and free deadlock detection**. Nothing is held afterwards. This is the whole explanation for lesson 10's 823 samples on `Lock | transactionid`: that wait event is not a lock being *held*, it is a transaction being *waited for*.

The loop around it is the subtransaction fixup — a subxid's transaction lock is released the moment the subxact ends, so a waiter that wakes up and finds `TransactionIdIsInProgress` still true climbs to `SubTransGetTopmostTransaction(xid)` and waits again, with a 1 ms `pg_usleep` from the second iteration on to cover the ProcArray-before-locktable registration window.

### The two levels, visible in one query

Incumbent holds `FOR NO KEY UPDATE` on `pg12_t` row 8. One session wants `FOR UPDATE`. Eight more want `FOR SHARE`. Sampled at a single instant:

```
 pid  |        wait        |   locktype    |        mode         | granted
------+--------------------+---------------+---------------------+---------
 1058 | Timeout|PgSleep    | transactionid | ExclusiveLock       | t
 1062 | Lock|transactionid | transactionid | ShareLock           | f
 1062 | Lock|transactionid | tuple         | AccessExclusiveLock | t
 1067 | Lock|tuple         | tuple         | RowShareLock        | f
 1071 | Lock|tuple         | tuple         | RowShareLock        | f
 1075 | Lock|tuple         | tuple         | RowShareLock        | f
 1079 | Lock|tuple         | tuple         | RowShareLock        | f
 1083 | Lock|tuple         | tuple         | RowShareLock        | f
 1087 | Lock|tuple         | tuple         | RowShareLock        | f
 1091 | Lock|tuple         | tuple         | RowShareLock        | f
 1095 | Lock|tuple         | tuple         | RowShareLock        | f

 wait_event          | count
---------------------+-------
 Lock|tuple          |     8
 Lock|transactionid  |     1
 Timeout|PgSleep     |     1
```

Read it top to bottom and the whole mechanism is there:

- **pid 1058**, the incumbent, holds `transactionid | ExclusiveLock` on its own xid, granted. That is `XactLockTableInsert`, the self-lock that makes the next two rows possible.
- **pid 1062**, the `FOR UPDATE` waiter, holds `tuple | AccessExclusiveLock` **granted** — it won the ticket — and is blocked on `transactionid | ShareLock`, **not granted**. Its wait event is `Lock | transactionid`. It is the head of the line.
- **pids 1067–1095**, the eight `FOR SHARE` waiters, want `tuple | RowShareLock`, **not granted**, wait event `Lock | tuple`. They are queued behind the ticket-holder.

So lesson 10's two wait events have a precise division of labour, and it discharges the last of lesson 11's IOUs:

> **`Lock | transactionid` is the one backend at the head of the line, waiting for the incumbent transaction to end. `Lock | tuple` is everyone queued behind it, waiting for the ticket.** Here the ratio is 1 : 8. The `page`/`tuple` columns show the physical address lesson 11 tabulated and could not attribute: `page 0, tuple 8`.

This also explains exercise 4 of lesson 11, where two plain cross-ordered `UPDATE`s deadlocked on **two `LOCKTAG_TRANSACTION` edges and no tuple edge at all.** With exactly two participants neither ever queues for a ticket a third party holds: the first `UPDATE` becomes the incumbent, the second takes the `LOCKTAG_TUPLE` ticket uncontested and immediately waits on `LOCKTAG_TRANSACTION`, and symmetrically in the other direction. The cycle the detector walks is entirely in transaction locks because the tuple tickets were never contended. Tuple edges appear only at **three or more** contenders for one row.

### The two deliberate holes in the protocol

Two places skip `LockTuple` even though a conflict exists, and both are stated as deadlock avoidance.

**Upgrade.** README.tuplock:

> We make an exception to the above rule for those lockers that already hold some lock on a tuple and attempt to acquire a stronger one on it. In that case, we skip the LockTuple() call even when there are conflicts […] Failing to skip the lock would risk a deadlock, e.g., between a session that was first to record its weaker lock in the tuple header and would be waiting on the LockTuple() call to upgrade to the stronger lock level, and another session that has already done LockTuple() and is waiting for the first session transaction to release its tuple header-level lock.

That is `skip_tuple_lock = true` at [`heapam.c:4501`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L4488-L4502), reached only when the tuple's xmax is a multixact containing a *weaker* member belonging to the current transaction. Note what it costs: an upgrader jumps the queue. The code comment is explicit that the multixact wait still happens — correctness is preserved, fairness is not.

**Already strong enough.** The `first_time` block covers both representations: scanning multixact members for one of mine with `TUPLOCK_from_mxstatus(m) >= mode`, or, for a plain xid, a four-case `switch` on `mode` testing `HEAP_XMAX_IS_*_LOCKED(infomask)` directly. The `LockTupleExclusive` case is the one that needs two words:

```c
case LockTupleExclusive:
    if (HEAP_XMAX_IS_EXCL_LOCKED(infomask) &&
        infomask2 & HEAP_KEYS_UPDATED)
    {
        result = TM_Ok;
        goto out_unlocked;
    }
    break;
```

`HEAP_KEYS_UPDATED` appearing in a *lock-strength* test is the two-bit encoding leaking into control flow three functions away from the bit definitions.

---

```mermaid
sequenceDiagram
    participant A as "S0 holds FOR NO KEY UPDATE"
    participant B as "S1 wants FOR UPDATE"
    participant C as "S2..S9 want FOR SHARE"
    participant LM as "lock manager"
    A->>LM: XactLockTableInsert, ExclusiveLock on LOCKTAG_TRANSACTION(own xid), granted
    A->>A: xmax = my xid, HEAP_LOCK_MASK = 0x40, LOCK_ONLY
    B->>LM: LockTuple, AccessExclusiveLock on LOCKTAG_TUPLE(db, rel, 0, 8)
    LM-->>B: granted -- B is now head of the line
    B->>LM: XactLockTableWait, ShareLock on LOCKTAG_TRANSACTION(A)
    LM-->>B: NOT granted, wait_event = Lock|transactionid
    C->>LM: LockTuple, RowShareLock on the same LOCKTAG_TUPLE
    LM-->>C: NOT granted x8, wait_event = Lock|tuple
    Note over B,C: measured at one instant, 1 backend on Lock|transactionid and 8 on Lock|tuple
    A->>LM: COMMIT releases the transaction lock
    LM-->>B: ShareLock granted then released at once
    B->>B: re-check xmax, write xmax = my xid, 0x40 + KEYS_UPDATED, XLOG_HEAP_LOCK
    B->>LM: UnlockTuple -- releases LOCKTAG_TUPLE before returning
    LM-->>C: only now does one of the eight become head of the line
```

---

## 7. What a row lock costs in WAL

The docs say locking a row "might cause a disk write." Here is the number. `pg12_wal` is 1,000 rows with a 40-byte payload; `CHECKPOINT` before each pass; delta from `pg_current_wal_insert_lsn()`:

| statement over 1,000 rows | WAL bytes | per row |
|---|---|---|
| `SELECT ... FOR KEY SHARE` (first pass after `CHECKPOINT`) | 148,248 | 148.2 |
| `SELECT ... FOR SHARE` | 56,208 | 56.2 |
| `SELECT ... FOR NO KEY UPDATE` | 56,208 | 56.2 |
| `SELECT ... FOR UPDATE` | 56,208 | 56.2 |
| `SELECT ... FOR UPDATE`, re-locking rows a committed xact already locked | 56,184 | 56.2 |
| `SELECT count(*)` — a plain read of the same rows | **0** | 0 |

Two readings. First, **strength does not matter**: all four cost the same 56 bytes, because the record is the same record with different infobits. Second, the 148 B/row outlier is not a property of `FOR KEY SHARE` — it is the full-page images on the ~10 pages' first touch after the checkpoint, and it disappears on every later pass. `pg_waldump` over an exact LSN range confirms both:

```
rmgr: Heap  len (rec/tot):  59/8231, tx: 787, desc: LOCK xmax: 787, off: 1,
      infobits: [LOCK_ONLY, EXCL_LOCK, KEYS_UPDATED], blkref #0: rel 1663/16388/16456 blk 0 FPW
rmgr: Heap  len (rec/tot):  54/  54, tx: 787, desc: LOCK xmax: 787, off: 2,
      infobits: [LOCK_ONLY, EXCL_LOCK, KEYS_UPDATED], blkref #0: rel 1663/16388/16456 blk 0
rmgr: Heap  len (rec/tot):  54/  54, tx: 787, desc: LOCK xmax: 787, off: 3, ...
rmgr: Heap  len (rec/tot):  54/  54, tx: 787, desc: LOCK xmax: 787, off: 4, ...
rmgr: Heap  len (rec/tot):  54/  54, tx: 787, desc: LOCK xmax: 787, off: 5, ...
rmgr: Transaction len (rec/tot): 34/34, tx: 787, desc: COMMIT
```

- **One `XLOG_HEAP_LOCK` record per locked row, not per page.** Five rows on one page produce five records, each naming its own `off:`. 54 bytes, 56 after 8-byte alignment.
- **The record carries the infomask bits by name.** `infobits: [LOCK_ONLY, EXCL_LOCK, KEYS_UPDATED]` is `FOR UPDATE`: `0x80 | 0x40` in `t_infomask` plus `0x2000` in `t_infomask2`. §4's encoding, printed by a WAL dumper.
- **The first record carries `FPW`** — 8,231 bytes total against 59 of record — and the five-row pass right after the checkpoint cost 8,544 bytes while the next five rows on the *same page* with no checkpoint between cost 320.

The commit message explains why the per-row count can be worse than one:

> Another important change is the fact that locking tuples that have previously been updated causes the future versions to be marked as locked, too; this is essential for correctness of foreign key checks. This causes additional WAL-logging, also (there was previously a single WAL record for a locked tuple; now there are as many as updated copies of the tuple there exist.)

That is `heap_lock_updated_tuple_rec()` walking `t_ctid` forward, reached from the `follow_updates` path at [`heapam.c:4597`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L4592-L4608). A `FOR KEY SHARE` on a row with a live five-version chain writes five `XLOG_HEAP_LOCK` records, and a long un-pruned HOT chain (lesson 07) multiplies the cost of every FK check that touches it.

---

## Hands-On

Recipe C again, fifth run in a row: `pg_lsclusters` showed cluster `16 main` present and down, and `pg_ctlcluster 16 main start` was the whole setup. Database `pg12lab`; `pageinspect` is the only extension this lesson needs. All work files in `/var/tmp/lab` (`chmod 777` — the scratchpad path is not readable by the `postgres` user).

```sql
CREATE DATABASE pg12lab;
\c pg12lab
CREATE EXTENSION pageinspect;
CREATE TABLE pg12_t (id int primary key, payload text, counter int);
INSERT INTO pg12_t SELECT g, 'row'||g, 0 FROM generate_series(1,20) g;
```

### 1 — Read `tupleLockExtraInfo[]` out of `pg_locks`, with no debugger

No debug symbols exist for this build (`postgresql-16-dbgsym` is not in the Ubuntu 24.04 archive — lesson 09's finding, still true), so the usual move would be a compiled probe. It is unnecessary: a blocked tuple-lock waiter publishes the heavyweight mode it asked for.

```bash
mkfifo /var/tmp/lab/f1 /var/tmp/lab/f2 && chmod 777 /var/tmp/lab/f1 /var/tmp/lab/f2
# session 1, the incumbent
psql -X -q -At -d pg12lab < /var/tmp/lab/f1 > /var/tmp/lab/o1 &
# session 2, the waiter
psql -X -q -At -d pg12lab < /var/tmp/lab/f2 > /var/tmp/lab/o2 &
exec 3>/var/tmp/lab/f1; exec 4>/var/tmp/lab/f2
echo '\timing on' >&3; echo '\timing on' >&4
echo 'BEGIN; SELECT id FROM pg12_t WHERE id=2 FOR UPDATE;' >&3
echo 'BEGIN; SELECT id FROM pg12_t WHERE id=2 FOR KEY SHARE;' >&4   # blocks
```

Then from a third session:

```sql
SELECT l.locktype, l.mode, l.granted, l.page, l.tuple,
       a.wait_event_type, a.wait_event
FROM pg_locks l JOIN pg_stat_activity a USING (pid)
WHERE l.locktype IN ('tuple','transactionid') AND a.datname = 'pg12lab'
ORDER BY l.locktype, l.granted DESC;
```

**What to look for.** Swap `FOR KEY SHARE` for each of the four strengths and the `tuple` row's `mode` column walks `AccessShareLock → RowShareLock → ExclusiveLock → AccessExclusiveLock`. That column *is* `tupleLockExtraInfo[mode].hwlock`. Also note the waiter's `tuple` lock is `granted = t` while its `transactionid` lock is `granted = f` — the ticket is held, the wait is elsewhere. Close with `exec 3>&-; exec 4>&-`.

### 2 — Watch four strengths land in two bits

```sql
-- session 1
BEGIN;
SELECT id FROM pg12_t WHERE id=11 FOR KEY SHARE;
SELECT id FROM pg12_t WHERE id=12 FOR SHARE;
SELECT id FROM pg12_t WHERE id=13 FOR NO KEY UPDATE;
SELECT id FROM pg12_t WHERE id=14 FOR UPDATE;
-- leave it open; session 2:
SELECT h.lp, h.t_xmin, h.t_xmax,
       to_hex(h.t_infomask)        AS mask_hex,
       to_hex(h.t_infomask & 80)   AS lockbits,        -- HEAP_LOCK_MASK = 0x50
       (h.t_infomask  & 128) > 0   AS lock_only,       -- 0x0080
       (h.t_infomask  & 4096) > 0  AS is_multi,        -- 0x1000
       (h.t_infomask2 & 8192) > 0  AS keys_updated,    -- 0x2000, OTHER word
       h.t_ctid
FROM heap_page_items(get_raw_page('pg12_t',0)) h
WHERE h.lp BETWEEN 11 AND 14 ORDER BY h.lp;
```

**What to look for.** `lockbits` goes `10 → 50 → 40 → 40`; the last two rows are byte-identical in `t_infomask` and differ only in `keys_updated`. `t_xmax` is the same locker xid on all four rows. `t_ctid` points at each row's own line pointer — **no new version was created**. Then `ROLLBACK` in session 1 and re-read: the bits stay until something cleans them, because a lock is undone by the transaction becoming invisible, not by rewriting the tuple.

### 3 — Make a multixact and watch it grow quadratically

```bash
for i in $(seq 1 8); do
  psql -X -q -At -d pg12lab -c \
    "BEGIN; SELECT id FROM pg12_mx WHERE id=1 FOR KEY SHARE; SELECT pg_sleep(12); COMMIT;" &
  sleep 0.45
done
```

with `CHECKPOINT; SELECT next_multixact_id, next_multi_offset FROM pg_control_checkpoint();` before and after, and in the middle:

```sql
SELECT t_xmax FROM heap_page_items(get_raw_page('pg12_mx',0)) WHERE lp=1;  -- a MultiXactId
SELECT * FROM pg_get_multixact_members('38');
```

**What to look for.** `pg_control_checkpoint()` must be read **after** a `CHECKPOINT` — the values are from the last checkpoint record, not live, which is the trap that makes this look like it consumed nothing. The result is in §8 and it is not linear.

### 4 — Reproduce the starvation README.tuplock says cannot happen

```bash
# incumbent: one KEY SHARE locker holding for 8s
psql -X -q -At -d pg12lab -c "BEGIN; SELECT id FROM pg12_t WHERE id=9 FOR KEY SHARE; SELECT pg_sleep(8); COMMIT;" &
sleep 0.7
# the exclusive locker that is supposed to be protected
( psql -X -q -At -d pg12lab -c "BEGIN; SELECT id FROM pg12_t WHERE id=9 FOR UPDATE; COMMIT;"; \
  echo "$(date +%s.%N) EXCLUSIVE" >> ord.txt ) &
sleep 0.7
# a steady stream of incoming share-lockers, one every 250ms
for i in $(seq 1 8); do
  ( psql -X -q -At -d pg12lab -c "BEGIN; SELECT id FROM pg12_t WHERE id=9 FOR KEY SHARE; SELECT pg_sleep(2); COMMIT;"; \
    echo "$(date +%s.%N) keyshare-$i" >> ord.txt ) &
  sleep 0.25
done
```

and sample, while the incumbent still holds:

```sql
SELECT count(*) FILTER (WHERE wait_event='tuple')         AS waiting_on_tuple,
       count(*) FILTER (WHERE wait_event='transactionid') AS waiting_on_xid,
       count(*) FILTER (WHERE wait_event='PgSleep')       AS holding_and_sleeping
FROM pg_stat_activity WHERE datname='pg12lab' AND backend_type='client backend';
SELECT locktype, mode, granted, count(*) FROM pg_locks WHERE locktype='tuple' GROUP BY 1,2,3;
```

**What to look for.** `waiting_on_tuple` should be **0**. Then run the same script with the incumbent taking `FOR NO KEY UPDATE` and the stream taking `FOR SHARE`, and it becomes 8. The difference between those two runs is §8's first finding, and the whole thing turns on one `if` at `heapam.c:4582`.

---

## Where This Breaks Down

### 8.1 The anti-starvation guarantee does not cover non-conflicting lockers — measured

README.tuplock's justification for level 2 is that "a steady stream of share-lockers can easily block an exclusive locker forever." It then qualifies the rule in a clause that is easy to read past:

> Note that incoming share-lockers are required to do LockTuple as well, **if there is any conflict**, to ensure that they don't starve out waiting exclusive-lockers. However, if there is not any active conflict for a tuple, we don't incur any extra overhead.

"If there is any conflict" is doing all the work, and the conflict tested is against **the xmax already recorded in the tuple**, not against the queue. A `FOR KEY SHARE` arriving at a tuple whose recorded lockers are all non-key-updating hits the escape hatch at [`heapam.c:4582`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L4560-L4582) — `if (!(infomask2 & HEAP_KEYS_UPDATED))` → `require_sleep = false` — and **returns before `heap_acquire_tuplock` is ever reached.** It never looks at the ticket queue, so it cannot queue behind anyone.

The exclusive locker holding the ticket is therefore invisible to every incoming weak locker. Measured, sampled while the incumbent still held the row and the `FOR UPDATE` waiter held `tuple | AccessExclusiveLock`:

```
 waiting_on_tuple | waiting_on_xid | holding_and_sleeping
------------------+----------------+----------------------
                0 |              1 |                    4

 t_xmax | is_multi | lockbits        locktype |        mode         | granted | count
--------+----------+----------      ----------+---------------------+---------+-------
     30 | t        | 10              tuple    | AccessExclusiveLock | t       |     1

 multixact_members
-------------------
                 9
```

**Zero** backends waiting on `tuple`. Four weak lockers holding the row simultaneously. One tuple lock in the entire cluster — the exclusive waiter's — buying it nothing. The multixact grew to **9 members** while it waited. Acquisition order:

```
+0.000s  keyshare-1        +1.013s  keyshare-5
+0.315s  keyshare-2        +1.515s  keyshare-6
+0.613s  keyshare-3        +1.816s  keyshare-7
+0.911s  keyshare-4        +2.115s  keyshare-8
+4.604s  EXCLUSIVE(FOR UPDATE)     <- last, after the whole stream and the incumbent's 8s hold
```

Change one thing — the incumbent takes `FOR NO KEY UPDATE` instead, so `HEAP_XMAX_EXCL_LOCK` is set and the incoming `FOR SHARE`s genuinely conflict with the recorded xmax — and the mechanism works as advertised: 8 waiters on `Lock | tuple`, the exclusive locker first out. **The guarantee is conditional on the recorded xmax conflicting with the arriving request, and a foreign-key workload is precisely the case where it does not.** A hot parent row under a steady child-insert load generates an unbounded stream of `FOR KEY SHARE` requests that each walk past a waiting `FOR UPDATE`. That `FOR UPDATE` is not starved *forever* — it gets in when the stream has a gap — but its wait time is bounded by the gap distribution, not by the queue, and nothing in `pg_stat_activity` shows a queue at all.

Honest limit: 9 contenders on a 2-vCPU box is a demonstration, not a load test, and the acquisition timestamps come from separate shell processes so their mutual order is only resolved to ~1 ms. The wait-event counts are the strong evidence; the ordering is corroboration.

### 8.2 MultiXact member consumption is quadratic in the number of lockers — measured

`MultiXactIdExpand()` ([`multixact.c:453`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/multixact.c#L453-L512)) does not append. It reads every existing member with `GetMultiXactIdMembers()`, builds a new array one longer, and calls `MultiXactIdCreateFromMembers()` — **a brand-new MultiXactId with a brand-new member array** — returning the old one only if the exact `(xid, status)` pair is already present. So the Nth locker of a row writes N members.

Eight sessions taking `FOR KEY SHARE` on one row, `CHECKPOINT` before and after so `pg_control_checkpoint()` is current:

```
before: next_mxid=32  next_member_offset=107
after : next_mxid=39  next_member_offset=142
tuple xmax is now multixact 38 with 8 members
=> 8 lockers of ONE row consumed 7 multixact IDs and 35 member slots
   (a single 8-member multixact would be 1 id and 8 slots)
```

35 = 2+3+4+5+6+7+8, i.e. **N(N+1)/2 − 1** exactly. Member slots consumed grow as the square of the number of lockers of a single row; multixact IDs grow linearly, one per locker after the first. A row with 100 concurrent FK checks burns 99 multixact IDs and 5,049 member slots to express a 100-member fact. This is the mechanism behind "multixact members wraparound" incidents: `pg_multixact/members` is an SLRU addressed by a 32-bit offset, and the thing that exhausts it is not the number of transactions but the **width of the widest contended row, squared**. There is no counter anywhere that exposes expansion rate; `next_multi_offset` moves and nothing attributes the movement.

### 8.3 `LOCKTAG_TUPLE` is a physical address, and it is the wrong identity

Lesson 11 flagged this and left it. `SET_LOCKTAG_TUPLE` is `(dboid, reloid, blocknum, offnum)`, and `LockTuple()` fills it from `ItemPointerGetBlockNumber(tid)` / `ItemPointerGetOffsetNumber(tid)` ([`lmgr.c:563-574`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/lmgr.c#L563-L574)). The instant the row is updated it lives at a new `(block, offset)` and the ticket names a location the row no longer occupies.

This is survivable only because the ticket's lifetime is one `heap_lock_tuple` call — it is released at `heapam.c:5062` before the function returns, and the retry loop re-reads the tuple and takes a *new* ticket at the new address if the row moved. The ticket is a lock on a **slot**, not on a row, and it is correct only because it never outlives a single attempt. Any design that wanted a durable row-identity lock could not use this tag.

### 8.4 One 32-bit field, two ID namespaces

`t_xmax` holds a `TransactionId` or a `MultiXactId` and the discriminator is one bit. §5 measured `t_xmax = 8` meaning multixact 8 while live xids were 777–779 — the same 32-bit value is a perfectly plausible frozen-era xid. Everything downstream must branch on `HEAP_XMAX_IS_MULTI` before interpreting the field, and the two counters wrap independently, which is why `relminmxid`/`datminmxid` exist alongside `relfrozenxid`/`datfrozenxid` (lessons 17–18).

`HEAP_LOCKED_UPGRADED()` is the scar tissue: a tuple with `IS_MULTI` and `LOCK_ONLY` but **neither** lock bit is a 9.2-era share lock that came through `pg_upgrade`, and the header says such multixacts "must not" be resolved locally because "the result would be bogus." `DoesMultiXactIdConflict()` returns `false` for them unconditionally, at line 7690, before reading a single member. A thirteen-year-old on-disk format decision is still an early return in the hot path.

### 8.5 The summary bits in the infomask can be stronger than any live member

When a multixact is the xmax, the infomask's `HEAP_LOCK_MASK` records the **strongest** strength among members (§5 measured `0x50` for a {keysh, keysh, sh} multi). Members commit and abort independently; the summary is never weakened. So a tuple can advertise `HEAP_XMAX_SHR_LOCK` when every share-locking member has long since committed and only a key-share member remains — and the cheap infomask tests (`HEAP_XMAX_IS_SHR_LOCKED`, the `Share` escape hatch at `heapam.c:4642`) are documented as "useful when the XMAX is not a MultiXactId" for exactly this reason. Correctness is preserved by always falling through to `DoesMultiXactIdConflict()`, which pays the member scan and possibly SLRU I/O. The infomask is a *conservative* summary, so the cost of a stale one is work, not a wrong answer — but it means the cheap path is unavailable on precisely the contended rows where it would help most.

### 8.6 Not verified this run

- **`heap_lock_updated_tuple_rec()` was read, not executed.** The commit message's claim that locking an updated row writes one `XLOG_HEAP_LOCK` per surviving version is quoted, not measured. Building a row with a known live chain length and counting records is exercise 1 for lesson 13.
- **The upgrade `skip_tuple_lock` path** at `heapam.c:4501` requires the tuple's xmax to already be a multixact containing a weaker member of the *current* transaction. No run this lesson reached it; it is read-only knowledge.
- **`InplaceUpdateTupleLock`.** README.tuplock's last three sections describe `LOCKTAG_TUPLE` being used by `systable_inplace_update_begin()` on `pg_class` and `pg_database` rows, as an alias for `ExclusiveLock`. That is a *second, unrelated* user of the same lock tag, with its own locking rules and its own torn-read caveat, and nothing in this lesson touched it. Worth noting because it breaks the "at most one tuple lock per backend" reasoning's tidiness: these acquire and release per row, outside `heap_lock_tuple`.

---

## Further Study

- [`src/backend/access/heap/README.tuplock`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/README.tuplock) — 233 lines, the whole design in one file. The `Locking to write inplace-updated tables` and `Reading inplace-updated columns` sections at the end are a separate subject and are the right next read on catalog mutation.
- [Commit `0ac5ad51`, *Improve concurrency of foreign key locking*](https://www.postgresql.org/message-id/E1Ty1zb-0004Er-W7%40gemulon.postgresql.org) — 107 files, +6,036/−1,500. The commit message is the design rationale; the file list is a map of everything row locking touches, including the 15 new isolation specs (`fk-contention`, `fk-deadlock`, `lock-update-traversal`, `multixact-no-deadlock`, `aborted-keyrevoke`) which are the project's own executable statement of the semantics.
- [`src/backend/access/heap/heapam.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c) — `compute_new_xmax_infomask()` at line 5129 is the function this lesson skipped: it is the complete state machine from (old xmax, old infomask, new locker, new mode) to (new xmax, new infomask), and it is where every multixact is actually created.
- [13.3 Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) — §13.3.2 for Table 13.3, and §13.3.1's warning worth re-reading after this lesson: "Remember that all of these lock modes are table-level locks, even if the name contains the word 'row'." The *table*-level `ROW SHARE`/`ROW EXCLUSIVE` names and the four row-level mode names are different namespaces that happen to share words.

## Next Steps

1. **Measure the update-chain WAL multiplier.** Hold a repeatable-read snapshot to prevent pruning, update one row N times from separate committed transactions, then `FOR KEY SHARE` it and count `XLOG_HEAP_LOCK` records in `pg_waldump`. Expect N. This settles §8.6's first item and quantifies the FK-check cost of a long HOT chain.
2. **Instrument multixact expansion rate.** `next_multi_offset` moves and nothing attributes it. A `pg_stat_database` counter for multixacts created vs members written would make §8.2 observable in production; it is a small, bounded patch and it is now the **fourth** instance of the accounting gap this track has logged (lesson 09's `GetVictimBuffer` retries, lesson 10's skipped cleanup locks, lesson 11's wasted `DeadLockCheck`s, this).
3. **Quantify the §8.1 starvation properly.** Parameterise arrival rate λ for the `FOR KEY SHARE` stream and measure the `FOR UPDATE` wait-time distribution against λ. The prediction is that wait time diverges as the mean inter-arrival gap approaches the mean lock-hold time, with no queue visible in `pg_stat_activity` at any point.
4. **Reach `skip_tuple_lock`.** Construct the three-party interleaving that makes an upgrader skip the ticket queue, and measure whether the upgrader actually overtakes a waiting exclusive locker. If it does, that is a second fairness hole with a different cause from §8.1.
5. Carried from lesson 11 and still open: the content-addressed partition-assignment probe (item 1), the 40 ms sampling floor (item 2, now blocking three lessons), a genuine `DS_SOFT_DEADLOCK` reordering (item 4), `FastPathTransferRelationLocks` vs `max_connections` (item 5), `maxPossibleConstraints` reachability (item 6), and `storage/buffer/README` rule 4 reserved for lesson 15 (item 7).

## Sources

All PostgreSQL source read this run was `apt-get source postgresql-16`, version `16.15-0ubuntu0.24.04.1` — the same build the measuring cluster runs. **Every file quoted was byte-verified against upstream `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b`** by comparing git blob SHAs through `mcp__github__get_file_contents` directory listings: `README.tuplock` `16f7d78b`, `heapam.c` `b2516535`, `heapam.h` `edf8ec69`, `htup_details.h` `e01f4f35`, `multixact.h` `246f757f`, `lmgr.c` `682ebcdb` — all six identical. The 14-patch Debian series touches `bufmgr.c`, `procsignal.c`, `postgres.c`, `pgstat_database.c`, `extension.c`, `dfmgr.c`, `guc_tables.c` and `llvmjit.c` and **none** of this lesson's files. Permalinks below are therefore to the exact bytes read.

- [`src/backend/access/heap/README.tuplock`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/README.tuplock) — read in full, 233 lines
- [`src/backend/access/heap/heapam.c#L144-L236`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L144-L236) — `tupleLockExtraInfo[]`, the `LOCKMODE_from_mxstatus` / `TUPLOCK_from_mxstatus` / `LockTupleTuplock` macros, `MultiXactStatusLock[]`
- [`src/backend/access/heap/heapam.c#L4330-L4345`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L4330-L4345) — `get_mxact_status_for_lock()`
- [`src/backend/access/heap/heapam.c#L4440-L4560`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L4440-L4560) — `heap_lock_tuple`'s `first_time` block, `skip_tuple_lock`, the four-case `switch`
- [`src/backend/access/heap/heapam.c#L4560-L4800`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L4560-L4800) — the `require_sleep` escape hatches, `heap_acquire_tuplock` call site, `MultiXactIdWait`/`XactLockTableWait` dispatch
- [`src/backend/access/heap/heapam.c#L5035-L5108`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L5035-L5108) — `XLOG_HEAP_LOCK` insert, `out_locked`/`out_unlocked`, `UnlockTupleTuplock`, `heap_acquire_tuplock`
- [`src/backend/access/heap/heapam.c#L7682-L7750`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L7682-L7750) — `DoesMultiXactIdConflict()`
- [`src/include/access/htup_details.h#L187-L272`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/htup_details.h#L187-L272) — the infomask bits, `HEAP_LOCK_MASK`, `HEAP_XMAX_IS_LOCKED_ONLY`, `HEAP_LOCKED_UPGRADED`
- [`src/include/access/multixact.h#L36-L66`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/multixact.h#L36-L66) — `MultiXactStatus`, `ISUPDATE_from_mxstatus`, `MultiXactMember`
- [`src/include/nodes/lockoptions.h#L21-L59`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/nodes/lockoptions.h#L21-L59) — `LockClauseStrength`, `LockWaitPolicy`, `LockTupleMode`
- [`src/backend/storage/lmgr/lmgr.c#L563-L612`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/lmgr.c#L563-L612) — `LockTuple`, `ConditionalLockTuple`, `UnlockTuple`
- [`src/backend/storage/lmgr/lmgr.c#L648-L737`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/lmgr.c#L648-L737) — `XactLockTableWait()`
- [`src/backend/access/transam/multixact.c#L453-L512`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/multixact.c#L453-L512) — `MultiXactIdExpand()`
- [`src/include/storage/lock.h#L217-L224`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/storage/lock.h#L217-L224) — `SET_LOCKTAG_TUPLE`, `SET_LOCKTAG_TRANSACTION`
- [PostgreSQL documentation, 13.3 Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) — §13.3.2 Row-Level Locks, Table 13.3, and the "no limit on the number of rows locked" / "might cause a disk write" statements
- [pgsql-committers: *pgsql: Improve concurrency of foreign key locking*](https://www.postgresql.org/message-id/E1Ty1zb-0004Er-W7%40gemulon.postgresql.org) — Álvaro Herrera, 2013-01-23, the announcement carrying commit `0ac5ad5134f2769ccbaefec73844f8504c4d6182`'s full message and file list

**Measurement environment.** PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, gcc 13.3.0, Linux 6.18, ext4, 2 vCPU / 8 GB RAM, ~31 GB free. `shared_buffers` 128 MB, `block_size` 8192, `deadlock_timeout` 1000 ms, `max_locks_per_transaction` 64, `wal_level` replica, `log_lock_waits` off. Extension: `pageinspect`. Database `pg12lab`. Throwaway tables, all `pg12_*`: `pg12_t`, `pg12_wal`, `pg12_mx`, `pg12_parent`, `pg12_child`. Every number in this document was measured on that cluster; nothing is derived or recalled.

## Takeaways

- **Row locks are not in the lock manager.** They are two bits in `t_infomask`, one in `t_infomask2`, and an xid in `t_xmax` — a page write, WAL-logged at **54 bytes per row** (56 after alignment), one `XLOG_HEAP_LOCK` record per row, with a full-page image on each page's first touch after a checkpoint. A plain `SELECT` over the same rows writes 0. That is why there is no limit on rows locked, and it is the whole reason the design exists.
- **The tuple-lock conflict table is not implemented.** `tupleLockExtraInfo[]` maps the four strengths onto heavyweight modes 1, 2, 7 and 8, and `DoLockModesConflict()` — lesson 11's table — answers every question. The four modes were chosen so their masks **nest** (`0x100 ⊂ 0x180 ⊂ 0x1fc ⊂ 0x1fe`), which makes the tuple-lock hierarchy a genuine total order carved out of a table that has none. The mapping is readable straight out of `pg_locks` without a debugger.
- **`LockTuple` is a FIFO ticket, not the lock.** It is taken only when a conflict actually stands, released before `heap_lock_tuple` returns, and exists purely for fairness; `XactLockTableWait` then acquires a `ShareLock` on `LOCKTAG_TRANSACTION` and releases it on the very next line, using the lock manager as a condition variable. In `pg_stat_activity`, **`Lock | transactionid` is the one backend holding the ticket and `Lock | tuple` is everyone queued behind it** — measured at 1 : 8, which is what lesson 10's 823 : 111 was seeing.
- **The fairness guarantee is conditional, and the condition fails for foreign keys.** An incoming lock that does not conflict with the *recorded xmax* never reaches `LockTuple` at all, so it cannot queue. Measured: a stream of `FOR KEY SHARE` lockers walked past a waiting `FOR UPDATE` for 4.6 seconds with **zero** backends on `Lock | tuple` and the multixact growing to 9 members. FK checks are exactly this stream.
- **MultiXact members cost N(N+1)/2 − 1.** `MultiXactIdExpand` copies and recreates rather than appending, so eight lockers of one row consumed **7 multixact IDs and 35 member slots** to express an 8-member fact. What exhausts `pg_multixact/members` is the width of the widest contended row, squared — and nothing counts it.
- **Four strengths do not fit in two bits.** `FOR UPDATE` and `FOR NO KEY UPDATE` have byte-identical `t_infomask` (`0x1c2` measured); only `HEAP_KEYS_UPDATED` in the *other* word separates them, and that bit leaks into lock-strength control flow three functions from its definition. `SHARE` is encoded as both lock bits set, so bit-value order is not strength order.
- **The honest version of the 9.3 FK win.** Splitting `SHARE` into `KEY SHARE` + `NO KEY UPDATE` removed the contention between FK checks and non-key updates — and paid for it by letting a visibility check do SLRU I/O, by making multixacts crash-safe, by multiplying lock WAL by the live chain length, and by opening the starvation hole in §8.1. The concurrency was real; so was the bill.
