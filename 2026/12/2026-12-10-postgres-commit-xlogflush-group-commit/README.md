<!--
entry-meta
date: 2026-12-10
type: lesson
track: PostgreSQL
lesson: 23
category: Database Internals
title: Commit: XLogFlush, synchronous_commit levels, and group commit
slug: postgres-commit-xlogflush-group-commit
-->

# Commit: `XLogFlush`, `synchronous_commit` levels, and group commit

**2026-12-10 · PostgreSQL Track · Lesson 23 of 35**

## Where This Fits

- [Lesson 22](../2026-12-09-postgres-xloginsert/README.md) left the record sitting in a WAL buffer. It established the eight insertion locks, `insertingAt`, the reservation spinlock, and the rule stated at `xlog.c` L1434-L1439: `WaitXLogInsertionsToFinish` **must** run before `WALWriteLock` or an inserter that needs to evict a buffer deadlocks against the flusher. None of that is re-taught here.
- This lesson follows that rule downstream. It is about the moment the record stops being memory and becomes durable: who calls `XLogFlush`, what decides whether they call it at all, how a single `fsync` ends up covering dozens of other backends' commits for free, and what `commit_delay` actually buys.
- It sets up lesson 24 (checkpoints), which owns `Insert->RedoRecPtr`, `lastImportantAt`, and the FPI cost curve that lessons 21 and 22 deferred; and lesson 26 (streaming replication), which owns the standby half of `SyncRepWaitForLSN` that this lesson can only read, never exercise.

---

## 0. Provenance, and a correction to lesson 22's drift rule

The cluster binary and the source tree are still different minor releases, as they have been since 2026-12-08.

| | value |
|---|---|
| running server | `PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)` |
| source tree read | `postgresql-16-16.16` (`apt-cache policy`: Installed 16.15, Candidate 16.16-0ubuntu0.24.04.1) |
| upstream tags compared | `REL_16_16` = `c0534eb02de050ac1035ad7b3ad7c3f02980f153`, `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b` |
| Debian patches | 14 in `debian/patches/series`; **none** touches any file cited below |

Every cited file was blob-compared against **both** tags. Seven of ten are byte-identical across the two releases, so their line numbers describe the running binary exactly:

| file | local blob | `REL_16_16` | `REL_16_15` | line numbers valid at 16.15? |
|---|---|---|---|---|
| `access/transam/xact.c` | `662078da` | `662078da` | `91dbfcc0` | **yes, for this lesson** — see below |
| `access/transam/xlog.c` | `a3aa997b` | `a3aa997b` | `d9a2ce5e` | no — mapped exactly below |
| `storage/ipc/procarray.c` | `da1e2e72` | `da1e2e72` | `c81c32d0` | no — mapped exactly below |
| `replication/syncrep.c` | `2455841d` | `2455841d` | `2455841d` | yes |
| `postmaster/walwriter.c` | `266fbc23` | `266fbc23` | `266fbc23` | yes |
| `storage/lmgr/lwlock.c` | `59bbec7d` | `59bbec7d` | `59bbec7d` | yes |
| `storage/lmgr/lwlocknames.txt` | `6c7cf6c2` | `6c7cf6c2` | `6c7cf6c2` | yes |
| `include/access/xact.h` | `7d3b9446` | `7d3b9446` | `7d3b9446` | yes |
| `include/access/xlog.h` | `287b8af4` | `287b8af4` | `287b8af4` | yes |
| `access/transam/xlogfuncs.c` | `5044ff06` | `5044ff06` | `5044ff06` | yes |

### The method that replaced guessing

Lessons 21 and 22 resolved drift by finding the commits between the tags and reading their hunk headers. That works, but it is indirect. This run did something cheaper and exact: **fetch the file at the older tag with `get_file_contents`, let the oversized result persist to disk, strip the `[Resource from github at ...] ` prefix, verify the blob SHA, and run `diff -u` against the local tree.** Three files, three calls, and the answer is a hunk list rather than an argument. The blob SHA check is what makes it trustworthy — `xact.c` recovered to exactly `91dbfcc0` / 183,191 bytes, `xlog.c` to `d9a2ce5e` / 298,002, `procarray.c` to `c81c32d0` / 167,030, each matching the tag listing.

**And it falsified a rule this track has been carrying.** `TRACK.md` records lesson 22's finding as "add exactly 1 to every `xlog.c` line number taken from a 16.16 tree." That is true in the WAL *insertion* region and nowhere else. The real diff is ten hunks, all deletions of `LocalMinRecoveryPointTLI` assignments plus one recovery fix, and the offset **accumulates**:

```
@@ -628,7  +628,6  @@     offset becomes +1   (valid for 16.16 lines 634..2459)
@@ -2461,7 +2460,6 @@     offset becomes +2   (        2466..2493)
@@ -2496,7 +2494,6 @@     offset becomes +3   (        2500..2870)
@@ -2874,7 +2871,6 @@     offset becomes +4
@@ -5354,12 +5350,10 @@    offset becomes +6
@@ -5410,6  +5404,7 @@     offset becomes +5
...
@@ -8138,7 +8131,6 @@      offset is +8 by issue_xlog_fsync
```

So `XLogInsertRecord` really is `+1`, and `XLogFlush` — 2514 in the 16.16 tree — is **2517** in the running 16.15 binary, not 2516. `issue_xlog_fsync` at 8273 is **8281**. Every `xlog.c` line in this entry is written as *16.16 line (16.15 line)*. `procarray.c` has a single hunk, `@@ -2568,8 +2568,13 @@`, so everything below it shifts by &minus;5: `MinimumActiveBackends` at 3500 is **3495** in the binary.

`xact.c` is the happy case. It differs across the tags, but its four hunks start at line 2378, and the entire commit-record path lives between L1283 and L1530. **Every `xact.c` line number below is identical in both releases**, which is a stronger statement than any of the previous three lessons could make about their files.

---

## 1. Two gates, in two different places, with two different conditions

`RecordTransactionCommit` ([xact.c L1283](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xact.c#L1283)) writes the commit record at L1410 and then makes **two independent decisions** that are usually described as one.

**Gate 1 — do we flush locally?** L1467-L1468:

```c
if ((wrote_xlog && markXidCommitted &&
     synchronous_commit > SYNCHRONOUS_COMMIT_OFF) ||
    forceSyncCommit || nrels > 0)
{
    XLogFlush(XactLastRecEnd);                       /* L1470 */
    if (markXidCommitted)
        TransactionIdCommitTree(xid, nchildren, children);   /* L1476 */
}
else
{
    XLogSetAsyncXactLSN(XactLastRecEnd);             /* L1491 */
    if (markXidCommitted)
        TransactionIdAsyncCommitTree(xid, nchildren, children, XactLastRecEnd);  /* L1499 */
}
```

**Gate 2 — do we wait for a standby?** L1525, *outside* the if/else, and gated on something completely different:

```c
if (wrote_xlog && markXidCommitted)
    SyncRepWaitForLSN(XactLastRecEnd, true);
```

The level itself does not appear in gate 2 at all. The decision has been pushed inside `SyncRepWaitForLSN`.

### The enum is a total order, and the comparison is `> OFF`

`xact.h` L68-L77 defines the five levels as a plain enum, and L80 defines the default:

| enum | value | name in `postgresql.conf` |
|---|---|---|
| `SYNCHRONOUS_COMMIT_OFF` | 0 | `off` |
| `SYNCHRONOUS_COMMIT_LOCAL_FLUSH` | 1 | `local` |
| `SYNCHRONOUS_COMMIT_REMOTE_WRITE` | 2 | `remote_write` |
| `SYNCHRONOUS_COMMIT_REMOTE_FLUSH` | 3 | `on` (`#define SYNCHRONOUS_COMMIT_ON SYNCHRONOUS_COMMIT_REMOTE_FLUSH`) |
| `SYNCHRONOUS_COMMIT_REMOTE_APPLY` | 4 | `remote_apply` |

Because gate 1 tests `> SYNCHRONOUS_COMMIT_OFF`, **four of the five levels take byte-identical local paths.** `local`, `remote_write`, `on` and `remote_apply` differ only in what `SyncRepWaitForLSN` does afterwards, and on a cluster with no `synchronous_standby_names` it does nothing: `syncrep.c` L179-L181 returns before even taking `SyncRepLock` when `SyncRepRequested()` is false (level &le; `LOCAL_FLUSH`) or when `sync_standbys_status` has `SYNC_STANDBY_INIT` without `SYNC_STANDBY_DEFINED`.

```mermaid
flowchart TB
  subgraph REC["RecordTransactionCommit, xact.c"]
    direction TB
    A["XactLogCommitRecord &mdash; L1410<br/>record is in a WAL buffer, nothing on disk"]
    G1{"L1467-1468<br/>wrote_xlog AND markXidCommitted<br/>AND synchronous_commit &gt; OFF<br/>OR forceSyncCommit OR nrels &gt; 0"}
    S["XLogFlush(XactLastRecEnd) &mdash; L1470<br/>then TransactionIdCommitTree &mdash; L1476"]
    N["XLogSetAsyncXactLSN &mdash; L1491<br/>then TransactionIdAsyncCommitTree &mdash; L1499"]
    R["SyncRepWaitForLSN &mdash; L1525<br/>gated only on wrote_xlog AND markXidCommitted"]
    A --> G1
    G1 -- "true" --> S
    G1 -- "false" --> N
    S --> R
    N --> R
  end
  subgraph LVL["what each synchronous_commit level reaches"]
    direction TB
    L0["off &mdash; enum 0<br/>skips the local flush entirely"]
    L1["local &mdash; enum 1"]
    L2["remote_write &mdash; enum 2"]
    L3["on = remote_flush &mdash; enum 3"]
    L4["remote_apply &mdash; enum 4"]
  end
  subgraph EXIT["SyncRepWaitForLSN fast exit, syncrep.c L179-181"]
    direction TB
    X["SyncRepRequested() is false when level &le; LOCAL_FLUSH<br/>or sync_standbys_status says no standby defined<br/>&rarr; return before touching SyncRepLock"]
  end
  L0 -.-> G1
  L1 -.-> G1
  L2 -.-> G1
  L3 -.-> G1
  L4 -.-> G1
  R --> X
```

### E1 — the levels, counted in `fsync`s

3,000 single-row `INSERT`s, each its own transaction, one session, `track_wal_io_timing = on`, a `CHECKPOINT` and a 2 s stats settle before each run. Deltas from `pg_stat_wal`:

| `synchronous_commit` | wall | `wal_records` | `wal_write` | `wal_sync` | `wal_sync_time` |
|---|---|---|---|---|---|
| `on` | 132.9 ms | 6,000 | 3,000 | **3,000** | 103.672 ms |
| `local` | 153.2 ms | 6,000 | 3,000 | **3,000** | 125.396 ms |
| `remote_write` | 170.2 ms | 6,000 | 3,000 | **3,000** | 141.012 ms |
| `off` | **28.5 ms** | 6,000 | 40 | **4** | 0.000 ms |
| `on` (repeat) | 103.0 ms | 6,000 | 3,000 | **3,000** | 77.205 ms |

Four things worth reading off this table.

1. **`on`, `local` and `remote_write` are exactly 3,000 syncs each — not approximately.** That is gate 1's `> OFF` comparison, visible as an integer.
2. **`off` is 4 syncs for 3,000 commits, a 750&times; reduction, and 4.7&times; the throughput.** The 4 syncs are the walwriter's; `wal_sync_time` is 0 for this backend because the backend itself issued none.
3. **The WAL volume is identical in every row: 6,000 records, 285,000 bytes.** Two records per iteration (the heap `INSERT` and the `XLOG_XACT_COMMIT`). `synchronous_commit` changes nothing about what is written — only when it is made durable. The variable is syscalls, not bytes.
4. **The `fsync` on this container costs 25-35 µs** (103.672 ms / 3,000 = 34.6 µs; the repeat run, 25.7 µs). That is far below a real spinning disk or a network-attached volume, and the honest consequence is that *every* throughput ratio in this entry **understates** what group commit buys on hardware where an `fsync` costs 1-10 ms.

### E5 — the two disjuncts that override `off`

Gate 1's `|| forceSyncCommit || nrels > 0` is not decoration. `nrels` is the count of relations with pending physical deletes: a transaction that drops a table **must** flush its commit record before the files can go, or a crash could leave a committed drop with the data still present and the catalog gone. 300 transactions each, `synchronous_commit = off` in both:

| workload at `synchronous_commit = off` | `wal_records` | `wal_sync` | syncs per commit |
|---|---|---|---|
| `insert into pg23_e5 values(i)` | 638 | 3 | **0.010** |
| `drop table pg23_e5_i` | 4,694 | 300 | **1.000** |

Exactly 1.000. `nrels > 0` promotes every one of those 300 commits back to synchronous, and no setting the user can reach will stop it. This is the cheapest possible demonstration that "turn off `synchronous_commit` for bulk work" is a statement about *your DML*, not about your session.

---

## 2. `XLogFlush`: the queue that makes group commit free

`XLogFlush` ([xlog.c L2514 (2517)](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlog.c#L2514)) is the whole of group commit. There is no separate group-commit module, no leader election, no queue structure. There is a `for(;;)` loop and one unusual lock call.

Its own comment states the intent at L2545 (2548): *"Since fsync is usually a horribly expensive operation, we try to piggyback as much data as we can on each fsync: if we see any more data entered into the xlog buffer, we'll write and fsync that too, so that the final value of `LogwrtResult.Flush` is as large as possible."*

```mermaid
flowchart TB
  E["XLogFlush(record) &mdash; xlog.c L2514"]
  Q{"record &le; LogwrtResult.Flush<br/>quick exit, L2528"}
  E --> Q
  Q -- "yes, someone flushed it" --> DONE["return &mdash; zero syscalls"]
  Q -- "no" --> LOOP
  subgraph LOOP["for(;;) &mdash; the group-commit queue"]
    direction TB
    R1["spinlock: read LogwrtRqst.Write and LogwrtResult<br/>raise WriteRqstPtr to the global request"]
    C1{"record &le; LogwrtResult.Flush now?"}
    W["WaitXLogInsertionsToFinish(WriteRqstPtr)<br/>returns insertpos &mdash; must precede WALWriteLock"]
    AOW{"LWLockAcquireOrWait(WALWriteLock, EXCLUSIVE)"}
    C2{"recheck: record &le; LogwrtResult.Flush?"}
    D{"CommitDelay &gt; 0 AND enableFsync<br/>AND MinimumActiveBackends(CommitSiblings)<br/>L2617-2618"}
    SL["pg_usleep(CommitDelay) then<br/>WaitXLogInsertionsToFinish(insertpos) again<br/>&mdash; moves insertpos forward, never waits"]
    XW["WriteRqst.Write = WriteRqst.Flush = insertpos<br/>XLogWrite(...) &rarr; issue_xlog_fsync<br/>release WALWriteLock"]
    R1 --> C1
    C1 -- "yes" --> BRK["break"]
    C1 -- "no" --> W
    W --> AOW
    AOW -- "false: lock was busy, waited,<br/>did NOT acquire" --> R1
    AOW -- "true: acquired" --> C2
    C2 -- "yes, the holder flushed us" --> BRK
    C2 -- "no" --> D
    D -- "yes" --> SL
    D -- "no" --> XW
    SL --> XW
  end
  BRK --> DONE2["END_CRIT_SECTION, wake walsenders"]
  XW --> DONE2
```

### `LWLockAcquireOrWait` is the entire trick

`lwlock.c` L1423 and its header comment are unusually explicit about why this function exists:

> *"The semantics of this function are a bit funky. If the lock is currently free, it is acquired in the given mode, and the function returns true. If the lock isn't immediately free, the function waits until it is released and returns false, but does not acquire the lock. This is currently used for `WALWriteLock`: when a backend flushes the WAL, holding `WALWriteLock`, it can flush the commit records of many other backends as a side-effect. Those other backends need to wait until the flush finishes, but don't need to acquire the lock anymore. They can just wake up, observe that their records have already been flushed, and return."*

Three consequences, all structural:

- **The followers never acquire the lock.** A conventional `LWLockAcquire` would serialize *N* backends into *N* lock acquisitions and *N* flushes. `LWLockAcquireOrWait` returns false, the backend `continue`s to the top of the loop, re-reads `LogwrtResult` under the spinlock, finds its LSN already below `Flush`, and breaks. Its commit cost one spinlock and no syscall.
- **The winner flushes to `insertpos`, not to its own LSN.** `WriteRqst.Write = WriteRqst.Flush = insertpos` where `insertpos` came from `WaitXLogInsertionsToFinish`. The flusher deliberately covers *everything that has finished inserting*, including records from backends that have not yet reached `XLogFlush`.
- **`WriteRqstPtr` is raised to `XLogCtl->LogwrtRqst.Write` on every pass.** A backend that entered wanting 2 KB flushed can end up driving a flush of a full page, because the global request moved while it was queued.

There is no fairness in any of this, and none is needed: being overtaken is the good outcome.

### E2 — the group-commit curve, with `commit_delay = 0` throughout

*N* sessions, 20,000 commits each, `synchronous_commit = on`, every session launched with a plain `&` (playbook trap 24), `CHECKPOINT` and a 2 s settle before each point. **No tuning of any kind** — `commit_delay` is at its default of 0 for every row.

| sessions | commits | wall | commits/s | `wal_sync` | **commits per fsync** | `wal_write` |
|---|---|---|---|---|---|---|
| 1 | 20,000 | 1.157 s | 17,291 | 20,000 | **1.00** | 20,001 |
| 2 | 40,000 | 2.208 s | 18,119 | 37,912 | **1.06** | 37,913 |
| 4 | 80,000 | 2.625 s | 30,473 | 37,419 | **2.14** | 37,420 |
| 8 | 160,000 | 3.610 s | 44,319 | 43,628 | **3.67** | 43,631 |
| 12 | 240,000 | 4.635 s | 51,774 | 47,244 | **5.08** | 47,249 |
| 16 | 320,000 | 5.292 s | 60,470 | 50,246 | **6.37** | 50,252 |

**The single-session row is exactly 1.00 — 20,000 commits, 20,000 `fsync`s, no rounding.** That is the baseline, and it is the only row where `XLogFlush` behaves like a naive implementation.

Then read the `wal_sync` column down: 20,000 &rarr; 50,246 while commits go 20,000 &rarr; 320,000. **Commits rise 16&times;; syncs rise 2.5&times;.** Throughput rises 3.5&times; and the extra came from nowhere — nobody configured anything. The `wal_write` column tracks `wal_sync` to within six counts at every point, which says each flush is one `pwrite` plus one `fdatasync`, not a batch of writes.

The 2-session row is the interesting anomaly: 1.06 commits per sync and essentially no throughput gain. With two backends on 2 vCPUs the pair almost never overlaps at the lock — one is inserting while the other flushes. Group commit does not begin paying until the arrival rate at `WALWriteLock` exceeds the service rate, which is the same condition that makes a queue form at all.

---

## 3. `commit_delay`: the only explicit knob, and the gate that silently disables it

The sleep is eleven lines, at [xlog.c L2617-L2630 (2620-2633)](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlog.c#L2617), **inside** the branch that already holds `WALWriteLock`:

```c
if (CommitDelay > 0 && enableFsync &&
    MinimumActiveBackends(CommitSiblings))
{
    pg_usleep(CommitDelay);
    insertpos = WaitXLogInsertionsToFinish(insertpos);
}
```

Three details that are easy to get wrong:

- **The sleeper is holding the lock.** Every other committer is parked in `LWLockAcquireOrWait` for the duration. That is the point — the delay exists to let the backlog grow — but it means `commit_delay` is a *latency tax on every concurrent committer*, not just on the one that sleeps.
- **The second `WaitXLogInsertionsToFinish(insertpos)` is not a wait.** Its comment says so explicitly: calling it while holding `WALWriteLock` would normally risk the deadlock lesson 22 described, *"But we know that all the insertions up to `insertpos` have already finished... We're only calling it again to allow `insertpos` to be moved further forward, not to actually wait for anyone."* It harvests, it does not block.
- **`MinimumActiveBackends` is deliberately unlocked and deliberately approximate** ([procarray.c L3500 (3495)](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/ipc/procarray.c#L3500)). Its comment: *"for speed, we don't acquire ProcArrayLock. This is a little bit bogus, but since we are only testing fields for zero or nonzero, it should be OK."* It counts procs with `proc->xid != InvalidTransactionId`, skipping itself, prepared xacts (`pid == 0`) and **anything blocked on a lock** (`proc->waitLock != NULL`) — because a backend waiting on a lock will not become ready to commit during the delay. It breaks out as soon as `count >= min`, so it is O(`commit_siblings`), not O(`max_connections`).

### E3 — sweeping the delay, and closing the gate

16 sessions, 5,000 commits each (80,000 total), `synchronous_commit = on`. `commit_delay` and `commit_siblings` are both settable per session (`PGC_SUSET` and `PGC_USERSET`), so this needed no `ALTER SYSTEM`, no reload and no restart — **the fifth run in a row with no `postgresql.conf` edit.**

| run | `commit_delay` | `commit_siblings` | wall | commits/s | `wal_sync` | **commits per fsync** | bytes per fsync |
|---|---|---|---|---|---|---|---|
| A | 0 µs | 5 | 1.381 s | 57,923 | 12,845 | 6.23 | 604 |
| B | 50 µs | 5 | 1.484 s | 53,892 | **5,799** | **13.80** | 1,338 |
| C | 200 µs | 5 | 1.994 s | 40,113 | 5,429 | 14.74 | 1,455 |
| D | 1000 µs | 5 | 6.690 s | **11,957** | 5,016 | 15.95 | 1,547 |
| **E** | **1000 µs** | **100** | 1.747 s | 45,793 | **13,235** | **6.04** | 586 |
| A2 | 0 µs | 5 | 1.555 s | 51,453 | 12,496 | 6.40 | 621 |

Run **E** is the proof. It asks for a full millisecond of delay and gets *none of it*: 13,235 syncs, statistically indistinguishable from the two `commit_delay = 0` controls (12,845 and 12,496), and 3.8&times; the throughput of run D which differs only in `commit_siblings`. With 16 sessions the `MinimumActiveBackends(100)` test can never pass, so the `&&` short-circuits and `pg_usleep` is never reached. **A `commit_delay` above a `commit_siblings` your workload cannot reach is not a conservative setting; it is a no-op**, and nothing in `pg_stat_wal`, `pg_settings` or the logs will tell you which case you are in.

The curve itself is the other lesson. From A to B — 50 µs — syncs **halve** for a 7% throughput cost. From B to D, twenty times more delay buys 13.80 &rarr; 15.95 commits per sync (a 16% improvement) and costs 4.5&times; the throughput. The reason the curve flattens is structural: **you cannot batch more commits than there are concurrent committers.** With 16 sessions the ceiling is 16, run D reaches 15.95, and the remaining delay is spent waiting for backends that are, by construction, already in the batch.

---

## 4. The asynchronous path, and the size of the window

When gate 1 goes the other way, the backend publishes rather than flushes. `XLogSetAsyncXactLSN` ([xlog.c L2361 (2362)](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlog.c#L2361)) stores the LSN in `XLogCtl->asyncXactLSN` and ends with:

```c
if (ProcGlobal->walwriterLatch)
    SetLatch(ProcGlobal->walwriterLatch);
```

and the CLOG update is deferred too: `TransactionIdAsyncCommitTree` records the LSN that must be flushed *before* the clog page may be written, so an asynchronous commit cannot become durably visible ahead of its own WAL.

`XLogBackgroundFlush` ([xlog.c L2704 (2707)](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlog.c#L2704)) is the consumer, and it is a three-branch decision, not a timer:

- back off `WriteRqst.Write` to the last complete 8 kB page boundary;
- if that is already flushed, take `XLogCtl->asyncXactLSN` instead and set `flexible = false` — **this is the only path by which a partial page gets flushed for an async commit**;
- then flush only if `WalWriterFlushAfter == 0`, or `wal_writer_delay` has elapsed since `lastflush`, or `flushbytes >= WalWriterFlushAfter` (default 1 MB = 128 blocks). Otherwise `WriteRqst.Flush = 0` and the data is written to the OS but not synced.

It uses a plain `LWLockAcquire(WALWriteLock)`, not `LWLockAcquireOrWait` — the walwriter has nothing to discover and no reason to be overtaken.

```mermaid
flowchart TB
  subgraph PROD["producers &mdash; lesson 22's territory"]
    direction TB
    I1["backend: XLogInsertRecord<br/>holds one of 8 WAL insertion locks"]
    WB["WAL buffers &mdash; wal_buffers = 512 pages = 4 MB<br/>insertingAt per lock"]
    I1 --> WB
  end
  subgraph FLUSH["flushers &mdash; all three serialize on ONE lock"]
    direction TB
    B2["backend at COMMIT<br/>XLogFlush, L2514<br/>LWLockAcquireOrWait"]
    WW["walwriter<br/>XLogBackgroundFlush, L2704<br/>plain LWLockAcquire"]
    CK["checkpointer / others<br/>XLogFlush"]
    LK(["WALWriteLock &mdash; lwlocknames.txt line 16, slot 8"])
    XW["XLogWrite, L2069<br/>pwrite the whole pages, then<br/>issue_xlog_fsync, L8273"]
    B2 --> LK
    WW --> LK
    CK --> LK
    LK --> XW
  end
  subgraph ASYNC["the asynchronous path"]
    direction TB
    AX["XLogSetAsyncXactLSN, L2361<br/>publishes XLogCtl-&gt;asyncXactLSN<br/>and SetLatch(walwriterLatch)"]
    POL["XLogBackgroundFlush picks it up:<br/>flush only if wal_writer_delay elapsed<br/>or flushbytes &ge; wal_writer_flush_after"]
    AX --> POL
    POL --> WW
  end
  WB --> B2
  WB --> WW
  XW --> DISK[("pg_wal segment<br/>LogwrtResult.Flush advances")]
```

### E4 — the window, in bytes and milliseconds

The documentation bounds the loss window at "three times `wal_writer_delay`" (600 ms at the default). That is the worst case. The actual window is directly observable as the gap between `pg_current_wal_insert_lsn()` and `pg_current_wal_flush_lsn()` — one asynchronous commit, then poll from the same session every 20 ms, doing nothing else:

```
ASYNC t= 1.1 ms  insert=0/9CF3C60  flush=0/9CF3BF8  unflushed_bytes=104
ASYNC t=21.4 ms  insert=0/9CF3C60  flush=0/9CF3BF8  unflushed_bytes=104
ASYNC t=41.6 ms  insert=0/9CF3C60  flush=0/9CF3BF8  unflushed_bytes=104
ASYNC t=61.7 ms  insert=0/9CF3C60  flush=0/9CF3C60  unflushed_bytes=0
SYNC  immediately after commit: insert=0/9CF3CC8 flush=0/9CF3CC8 unflushed_bytes=0
```

**104 bytes of committed-but-not-durable WAL, visible for between 41.6 and 61.7 ms.** That is the entire exposure of one asynchronous commit on this cluster, and it is a number you can quote to someone asking "how much do I actually lose?". The 104 bytes are the `INSERT` record plus the `XLOG_XACT_COMMIT` record.

The closure took ~50 ms rather than one full 200 ms `wal_writer_delay` cycle because `XLogSetAsyncXactLSN` set the walwriter's latch, so the walwriter woke early rather than on its timer. The last line is the control: with `synchronous_commit = on`, the gap is zero the instant the commit returns, which is the definition of the setting.

---

## Hands-On

The cluster is pre-installed and down. As root:

```bash
pg_lsclusters && pg_ctlcluster 16 main start && psql -V
mkdir -p /var/tmp/pglab && chmod 777 /var/tmp/pglab     # the postgres user cannot read your home
```

**1. Watch one commit become 1.00 fsyncs, then watch it stop.** As the `postgres` user:

```sql
set track_wal_io_timing = on;
create table pg23_demo(id int);
checkpoint; select pg_sleep(2);
select wal_sync, wal_sync_time from pg_stat_wal;  \gset b_
do $$ begin for i in 1..3000 loop insert into pg23_demo values(i); commit; end loop; end $$;
select pg_sleep(2);
select wal_sync - :b_wal_sync as syncs, wal_sync_time - :b_wal_sync_time as ms from pg_stat_wal;
```

**What to look for:** `syncs` is exactly 3000. Re-run the whole block with `set synchronous_commit = off;` at the top and it drops to single digits while `wal_records` stays identical. The bytes do not change; the syscalls do.

**2. Make group commit appear.** Write one file per session and launch them with a plain `&` — not `( cmd & )`, which will not schedule them:

```bash
for j in $(seq 1 16); do
  printf 'set synchronous_commit=on;\ndo $$ begin for i in 1..20000 loop insert into pg23_demo values(%d); commit; end loop; end $$;\n' $j > /var/tmp/pglab/w$j.sql
done
psql -c checkpoint; sleep 2
psql -At -c "select wal_sync from pg_stat_wal"
for j in $(seq 1 16); do psql -q -f /var/tmp/pglab/w$j.sql & done; wait
sleep 2; psql -At -c "select wal_sync from pg_stat_wal"
```

**What to look for:** 320,000 commits against roughly 50,000 syncs. Run it again with a single session and 320,000 commits and you get 320,000 syncs. Same code, same settings; the only variable is how many backends are queued at `WALWriteLock`.

**3. Prove the `commit_siblings` gate exists.** Repeat (2) twice, adding `set commit_delay=1000;` to every file, with `set commit_siblings=5;` and then `set commit_siblings=100;`.

**What to look for:** the first collapses throughput and the sync count; the second is indistinguishable from `commit_delay=0`. **Nothing reports that the delay was skipped** — this is the experiment that teaches you to distrust a `commit_delay` you have not measured.

**4. See the durability window.** Run E4's poll loop above. **What to look for:** the `unflushed_bytes` value, how long it stays non-zero, and that it is zero on the very first sample when `synchronous_commit = on`.

**5. Find the override.** With `synchronous_commit = off`, run 300 `drop table` statements in a loop and diff `wal_sync`. **What to look for:** exactly 300 — one per commit, because `nrels > 0`.

Leave nothing behind: `drop table if exists pg23_demo;` and `pkill -f "psql -At"` before the next run, or the next `DROP TABLE` blocks forever on `AccessExclusiveLock`.

---

## Where This Breaks Down

- **The whole mechanism is one lock.** `WALWriteLock` is a single `LWLock` (slot 8 of `MainLWLockArray`). Lesson 22 measured 12 inserters moving from `LWLock:WALInsert` to `LWLock:WALWrite` to `IO:WALSync` as load rose; this lesson explains the middle term. Group commit converts *contention* into *batching*, which is a very good trade, but the ceiling is still one `fsync` at a time for the whole cluster, and PostgreSQL has no equivalent of the eight insertion locks on the write side.
- **The batch size is bounded by concurrency, not by configuration.** E3's ceiling of 15.95 at 16 sessions is not a tuning failure. If your workload has four concurrent committers, no value of `commit_delay` will give you more than four commits per flush, and every microsecond beyond the point where all four have arrived is pure latency.
- **`commit_delay` is a superuser-only setting whose effect depends on a count it does not report.** `MinimumActiveBackends` is approximate by design, excludes lock-waiters, and is evaluated once per flush. There is no counter anywhere for "times the delay was skipped because the sibling test failed" — see the missing-counter list below.
- **`synchronous_commit = off` is not uniform.** Gate 1's `nrels > 0` and `forceSyncCommit` silently re-promote DDL and any command that asks for it. A session that believes it is running asynchronously can be issuing one `fsync` per statement.
- **`fsync` here costs 25-35 µs, which is not a real storage device.** Every ratio in this entry is therefore a *lower* bound on the benefit. On a volume where `fsync` costs 2 ms, E2's single-session row would be ~500 commits/s and the 16-session row would be bounded by syncs rather than by CPU, which is the regime where `commit_delay` is actually worth setting.
- **Half of `synchronous_commit` could not be exercised at all.** `remote_write`, `on` and `remote_apply` differ only once a standby exists, and `SyncRepWaitForLSN`'s queue, `SyncRepWakeQueue`, and the `sync_standbys_status` race it guards against are read-only knowledge until lesson 26 builds a second cluster.
- **Missing counter #15.** `pg_stat_wal` has `wal_sync` but nothing that distinguishes *"I issued this fsync"* from *"someone else's fsync covered me."* The two have completely different remedies — the first says reduce flushes, the second says you are already batching — and the ratio between them is exactly the number this lesson had to compute by hand from `commits / wal_sync`. There is also no counter for the skipped `commit_delay` of run E. Previous fourteen instances are listed in `TRACK.md`; all of them remain unwritten because posting to `pgsql-hackers` needs a human.

---

## Further Study

- [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/README) — the in-tree design document for WAL and transaction management; the "Write-Ahead Log Coding" section is the prose version of gate 1.
- [`19.5. Write Ahead Log`](https://www.postgresql.org/docs/16/runtime-config-wal.html) — the authoritative statement of all five `synchronous_commit` levels, the "three times `wal_writer_delay`" bound, and the `commit_delay` / `commit_siblings` interaction.
- [`src/backend/storage/lmgr/lwlock.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/lmgr/lwlock.c#L1423) — `LWLockAcquireOrWait`'s header comment, which is the clearest explanation of group commit anywhere in the tree.
- [`src/backend/replication/syncrep.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/syncrep.c) — read the fast-exit block now, then return to it in lesson 26 with a standby attached.

---

## Next Steps

1. **Lesson 24, checkpoints.** It inherits three debts: `Insert->RedoRecPtr` and the retry-has-no-counter problem from lesson 22, `lastImportantAt` / `XLOG_MARK_UNIMPORTANT` whose consumer is `CreateCheckPoint`'s skip, and the FPI cost curve (WAL bytes against pages touched since checkpoint, at several `checkpoint_timeout` values, with and without `wal_compression`). It also now inherits `XLogWrite`'s `finishing_seg` branch, which calls `XLogCheckpointNeeded` and `RequestCheckpoint(CHECKPOINT_CAUSE_XLOG)` — the only place in the flush path that can start a checkpoint.
2. **Re-run E2 with `fsync = off`** to separate the `fsync` cost from the lock cost. The expectation is that the curve flattens entirely; if it does not, `WALWriteLock` itself is the constraint on this hardware and that is worth knowing before lesson 26.
3. **Measure `commit_delay` at a `commit_siblings` the workload exactly straddles** (8 sessions, siblings 7 vs 8) to find whether the gate is as sharp as E3 suggests or whether the unlocked read makes it fuzzy at the boundary.
4. **Carry the parallel-vacuum DSM question (lesson 19's DEBT 1) to lesson 34 or abandon it in writing.** This is the fourth consecutive run to say so.

---

## Sources

Read this run. Source files were read in the local `postgresql-16-16.16` tree and blob-verified against both upstream tags; the links are `REL_16_16` permalinks obtained from directory listings taken this run.

| what was read | link |
|---|---|
| `RecordTransactionCommit`, both gates | [xact.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xact.c#L1283) |
| `XLogFlush`, `XLogWrite`, `XLogBackgroundFlush`, `XLogSetAsyncXactLSN`, `issue_xlog_fsync` | [xlog.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlog.c#L2514) |
| `SyncRepWaitForLSN`'s fast exit | [syncrep.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/syncrep.c) |
| `LWLockAcquireOrWait`'s contract | [lwlock.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/lmgr/lwlock.c#L1423) |
| `MinimumActiveBackends`'s unlocked scan | [procarray.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/ipc/procarray.c#L3500) |
| the walwriter main loop and hibernation | [walwriter.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/postmaster/walwriter.c) |
| the five-level enum and `SYNCHRONOUS_COMMIT_ON` | [xact.h](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/xact.h) |
| `XLogFlush` / `XLogNeedsFlush` declarations and the `SYNC_METHOD_*` constants | [xlog.h](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/xlog.h) |
| `WALWriteLock` at slot 8 | [lwlocknames.txt](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/lmgr/lwlocknames.txt) |
| the WAL design document | [transam/README](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/README) |
| every GUC quotation in sections 3 and 4 | [PostgreSQL 16 docs, 19.5 Write Ahead Log](https://www.postgresql.org/docs/16/runtime-config-wal.html) |

---

## Takeaways

- **Group commit is not a feature; it is the return value of one lock call.** `LWLockAcquireOrWait` returns false to the losers, and a loser that re-reads `LogwrtResult` discovers its commit is already durable. No queue, no leader, no configuration.
- **Measured: 20,000 commits cost 20,000 `fsync`s at one session and 320,000 commits cost 50,246 at sixteen.** 16&times; the work for 2.5&times; the syncs, with nothing tuned.
- **Four of the five `synchronous_commit` levels take identical local paths**, because gate 1 tests `> SYNCHRONOUS_COMMIT_OFF` and the remote decision lives in a different function behind a different condition.
- **`commit_delay` is gated on `MinimumActiveBackends(commit_siblings)`, and a gate that never opens is invisible.** 1000 µs at `commit_siblings = 100` measured identically to no delay at all; the same 1000 µs at `commit_siblings = 5` cost 3.8&times; the throughput.
- **The batch ceiling is the number of concurrent committers, not the delay.** 15.95 commits per `fsync` at 16 sessions, and the last 2 of those 16 cost twenty times more delay than the first 14.
- **An asynchronous commit's exposure on this cluster was 104 bytes for ~50 ms** — measurable directly as `pg_current_wal_insert_lsn() - pg_current_wal_flush_lsn()`, and bounded in the documentation by three `wal_writer_delay` cycles.
- **`synchronous_commit = off` does not mean "no flush."** `nrels > 0` forced exactly 1.000 syncs per commit across 300 `DROP TABLE`s that had asked for `off`.
- **Blob-diffing the older tag beats reasoning about commit hunks.** It showed that lesson 22's "+1" drift rule is only locally true: the `xlog.c` offset accumulates from +1 to +8 across the file, and `XLogFlush` sits at +3.
