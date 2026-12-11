<!--
entry-meta
date: 2026-12-11
type: lesson
track: PostgreSQL
lesson: 24
category: Database Internals
title: Checkpoints: the checkpointer's spread writes and the REDO pointer
slug: postgres-checkpoints-redo-spread-writes
-->

# Checkpoints: the checkpointer's spread writes and the REDO pointer

**2026-12-11 · PostgreSQL Track · Lesson 24 of 35**

## Where This Fits

- [Lesson 23](../2026-12-10-postgres-commit-xlogflush-group-commit/README.md) ended where a commit's WAL becomes durable. Durable WAL is not a durable *database* — it is a durable set of instructions for rebuilding one. It also left one loose end in the flush path: `XLogWrite`'s `finishing_seg` branch is the only place there that can start a checkpoint.
- This lesson is the other half of the bargain. A checkpoint is the claim that everything before a chosen LSN is already in the data files, so recovery may begin there and earlier WAL may be deleted. Three mechanisms make that claim true: the **REDO pointer** (that LSN, and why it is never the checkpoint record's own location), the **spread writes** that keep `BufferSync` from turning the buffer pool into one I/O storm, and the **triggers** — including the skip that makes an idle cluster free.
- It discharges the four items lessons 21 and 22 parked here, all of which meet at `Insert->RedoRecPtr`: the uncounted retry, `lastImportantAt` read but never exercised, the FPI cost curve, and `XLogCheckpointNeeded`'s caller.
- **Lesson 25** takes crash recovery: the redo loop that starts *at* this pointer, and the per-page LSN comparison that decides which replayed records to skip.

**Provenance.** Source is Ubuntu `postgresql-16` **16.16-0ubuntu0.24.04.1**; the running cluster is still the **16.15** build, so every cited file is blob-compared against *both* upstream tags (REL_16_16 `c0534eb0`, REL_16_15 `7d3e000c`). Five of the six files are byte-identical in both minor releases, so their line numbers describe the running binary exactly. `xlog.c` differs, and this run recovered it at REL_16_15 (blob `d9a2ce5e`, 298,002 bytes, verified) and diffed it, so its 16.15 line numbers are **exact, not estimated** — see the table in §4. Line references below are bare (`checkpointer.c L699`); every file's permalink at the pinned commit is in Sources.

---

## 1. Who starts a checkpoint, and when nothing starts one

The checkpointer is a plain `for (;;)` loop at `checkpointer.c` L348. Each pass resets its latch, calls `AbsorbSyncRequests()` and `HandleCheckpointerInterrupts()`, then asks two questions.

**Has anybody requested one?** The `ckpt_flags` word is read *without* `ckpt_lck` (L366-L374) — a nonzero test on a single word needs no protection — and a nonzero value bumps `requested_checkpoints`. **Has `checkpoint_timeout` elapsed?** (L383-L392), with an asymmetry that explains the statistics: a timed checkpoint is counted in `timed_checkpoints` **only if nothing else had already requested one**, but `CHECKPOINT_CAUSE_TIME` is set either way. Only then is the word fetched for real, under `ckpt_lck`, in the same critical region that increments `ckpt_started` (L404-L411). The unlocked read is a hint; the locked read is the decision.

### The three real causes

| Cause | Who sets it | Flag | Log line |
|---|---|---|---|
| Time | the checkpointer, `elapsed_secs >= CheckPointTimeout` | `CAUSE_TIME` | `checkpoint starting: time` |
| WAL volume | `XLogWrite`, when a segment fills | `CAUSE_XLOG` | `checkpoint starting: wal` |
| Request | `CHECKPOINT`, `CREATE`/`DROP DATABASE`, `ALTER TABLESPACE`, backup start, shutdown | `IMMEDIATE`/`FORCE`/`WAIT` | `checkpoint starting: immediate force wait` |

The WAL-volume trigger is the one lesson 22 parked here, and it is a double-check rather than a single test (`xlog.c` 16.16 L2277-L2282 / 16.15 L2278-L2283):

```c
if (IsUnderPostmaster && XLogCheckpointNeeded(openLogSegNo))
{
    (void) GetRedoRecPtr();                     /* refresh the stale local copy */
    if (XLogCheckpointNeeded(openLogSegNo))
        RequestCheckpoint(CHECKPOINT_CAUSE_XLOG);
}
```

`XLogCheckpointNeeded` reads the **backend-local** `RedoRecPtr` static — the same cache lesson 22 found driving the full-page-image decision. A stale cache can only make it *over*-estimate the distance, so the cheap test is tried first and `GetRedoRecPtr()` is paid for only when it looks like a checkpoint is due. The test itself (16.16 L2045 / 16.15 L2046) is one comparison:

```c
XLByteToSeg(RedoRecPtr, old_segno, wal_segment_size);
if (new_segno >= old_segno + (uint64) (CheckPointSegments - 1))
    return true;
```

And `CheckPointSegments` is not a setting. It is `(int)(ConvertToXSegs(max_wal_size_mb, wal_segment_size) / (1.0 + CheckPointCompletionTarget))`, floored at 1 (16.16 L1948 / 16.15 L1949). On this cluster — `max_wal_size = 1024 MB`, 16 MB segments, `checkpoint_completion_target = 0.9` — that is `floor(64 / 1.9) = 33`, so a WAL-volume checkpoint is requested when the segment just filled is **32 segments (512 MB) past the segment holding `RedoRecPtr`**. The divisor is the interesting part: `max_wal_size` is budgeted for *one* checkpoint cycle **plus** the WAL the next checkpoint will generate while it spreads its writes. Raising `checkpoint_completion_target` therefore lowers the trigger distance.

`CheckPointWarning` (30 s) fires only for WAL-caused checkpoints (L424-L431): `!do_restartpoint && (flags & CHECKPOINT_CAUSE_XLOG) && elapsed_secs < CheckPointWarning`. A timed checkpoint can never warn, which is why the comment notes it cannot complain about `CheckPointTimeout < CheckPointWarning`. **E4 triggered this branch eight times.**

`last_checkpoint_time = now` records the checkpoint's **start**, not its end (L478-L486), "so that time-driven checkpoints happen at a predictable spacing." A 54-second checkpoint does not push the next one 54 seconds later. And a *failed* restartpoint sets `last_checkpoint_time = now - CheckPointTimeout + 15`, a retry in 15 seconds expressed as a backdated clock.

### The skip that makes idle free

An idle system should not write a checkpoint record every five minutes forever. Unless one of `IS_SHUTDOWN | END_OF_RECOVERY | FORCE` is set, `CreateCheckPoint` releases the insertion locks and returns early on a single equality (16.16 L6583-L6596 / 16.15 L6589-L6602):

```c
if (last_important_lsn == ControlFile->checkPoint)
    /* "checkpoint skipped because system is idle" (DEBUG1) */
```

`ControlFile->checkPoint` is the LSN of the *last checkpoint record*. `last_important_lsn` comes from `GetLastImportantRecPtr()` (16.16 L6172 / 16.15 L6178), the maximum of `WALInsertLocks[i].l.lastImportantAt` over all eight insertion locks — and it takes each lock in **`LW_EXCLUSIVE`**, because WAL insert locks have no shared mode and a torn 64-bit read is possible on some platforms. It is called *before* the exclusive acquire, since it needs those locks itself.

`lastImportantAt` is only advanced for records that did not ask to be ignored (16.16 L873-L877 / 16.15 L874-L878). Exactly **four** call sites set `XLOG_MARK_UNIMPORTANT` (`xlog.h` L152): `LogCurrentRunningXacts` (`standby.c` L1361), `LogAccessExclusiveLocks` (`standby.c` L1416), `RequestXLogSwitch(mark_unimportant)` (`xlog.c` 16.16 L7663), and a GiST page-delete record (`gistxlog.c` L584).

The first of those is the one that matters, and it has a second consumer. The bgwriter logs a running-xacts snapshot every `LOG_SNAPSHOT_INTERVAL_MS = 15000` — but only `if (now >= timeout && last_snapshot_lsn <= GetLastImportantRecPtr())` (`bgwriter.c` L291-L296). So the two mechanisms interlock. After important WAL stops, the bgwriter writes **one** snapshot and then goes quiet, because its own record is unimportant and cannot re-arm the condition; and that one record cannot make the checkpointer think the system is busy. The `<=` rather than `<` is deliberate, and the comment says why: `GetLastImportantRecPtr()` points at a record's *start* while `last_snapshot_lsn` points just past its *end*.

```mermaid
flowchart TB
  subgraph LOOP["checkpointer.c for(;;) — one pass"]
    direction TB
    RL["ResetLatch &rarr; AbsorbSyncRequests()<br/>HandleCheckpointerInterrupts()"]
    Q1{"ckpt_flags != 0?<br/><i>unlocked read</i>"}
    Q2{"elapsed_secs &ge;<br/>CheckPointTimeout?"}
    FETCH["SpinLock(ckpt_lck)<br/>flags |= ckpt_flags; ckpt_flags = 0<br/>ckpt_started++"]
    SLEEP["WaitLatch(CheckPointTimeout &minus; elapsed)<br/>wait_event = CheckpointerMain"]
  end
  subgraph CCP["CreateCheckPoint(flags)"]
    direction TB
    GLI["GetLastImportantRecPtr()<br/>max over 8 lastImportantAt<br/><i>each taken LW_EXCLUSIVE</i>"]
    LOCK["WALInsertLockAcquireExclusive()"]
    SKIP{"last_important_lsn ==<br/>ControlFile-&gt;checkPoint<br/>and no SHUTDOWN/EOR/FORCE?"}
    SET["checkPoint.redo = curInsert<br/>RedoRecPtr = Insert-&gt;RedoRecPtr = redo"]
    REL["WALInsertLockRelease()"]
    GUTS["CheckPointGuts(redo, flags)<br/><i>the long part</i>"]
    REC["XLogInsert(XLOG_CHECKPOINT_ONLINE)<br/>ControlFile-&gt;checkPoint = ProcLastRecPtr"]
  end
  TRIG["XLogWrite: finishing_seg<br/>XLogCheckpointNeeded(openLogSegNo)<br/>&rarr; RequestCheckpoint(CAUSE_XLOG)"]
  RL --> Q1
  Q1 -- "no" --> Q2
  Q1 -- "yes" --> FETCH
  Q2 -- "no" --> SLEEP
  Q2 -- "yes, CAUSE_TIME" --> FETCH
  FETCH --> GLI
  GLI --> LOCK
  LOCK --> SKIP
  SKIP -- "yes: nothing happened" --> REL
  SKIP -- "no" --> SET
  SET --> REL
  REL --> GUTS
  GUTS --> REC
  REC --> SLEEP
  TRIG --> Q1
```

### E3 — the skip, measured

`checkpoint_timeout` was set to 60 s and the system was then left alone for 160 s, sampling `pg_control_checkpoint()` and `pg_current_wal_lsn()` every 10 s. Nothing in the harness wrote.

| t | `pg_current_wal_lsn()` | `checkpoint_lsn` | `checkpoints_timed` |
|---|---|---|---|
| 0 s | `0/2C7CF3F0` | `0/2C7CF378` | 5 |
| 10–50 s | `0/2C7D1278` | `0/2C7CF378` | 5 |
| 60 s | `0/2C7D1328` | **`0/2C7D12B0`** | **6** |
| 70–110 s | `0/2C7D1360` | `0/2C7D12B0` | 6 |
| **120 s** | `0/2C7D1360` | **`0/2C7D12B0`** *(unchanged)* | **7** |
| 130–160 s | `0/2C7D1360` | `0/2C7D12B0` | 7 |

The checkpoint at 60 s was real — autovacuum had generated important WAL after the previous experiment. The firing at **120 s incremented the counter and moved nothing**: `timed_checkpoints` went 6 → 7 while `ControlFile->checkPoint` stayed at `0/2C7D12B0`. That is the skip, and it is why the counter is not a count of checkpoint records.

The 176 bytes between the checkpoint record and the frozen WAL position decompose exactly:

```
0/2C7D12B0  XLOG/CHECKPOINT_ONLINE   len=114   &rarr; MAXALIGN(114) = 120
0/2C7D1328  Standby/RUNNING_XACTS    len=50    &rarr; MAXALIGN(50)  =  56
0/2C7D1360  &lt;&lt; pg_current_wal_lsn() sat here for 100 seconds &gt;&gt;
```

**One** 50-byte running-xacts record in a 100-second window, not the six that `LOG_SNAPSHOT_INTERVAL_MS` alone would predict — because `last_snapshot_lsn <= GetLastImportantRecPtr()` failed on every subsequent pass. WAL grew by 56 bytes and the system was still "idle" by the only definition the checkpointer uses. That is lesson 22's parked item (b), exercised.

---

## 2. The REDO pointer: chosen under eight locks, and never where the record is

The REDO pointer is the whole output of a checkpoint. Everything else — the buffer writes, the fsyncs, the SLRU flushes — exists to make this one LSN true.

It is picked while all eight WAL insertion locks are held, because the question "where would the next record go?" has no stable answer otherwise (16.16 L6579-L6655 / 16.15 L6585-L6661):

```c
WALInsertLockAcquireExclusive();
curInsert = XLogBytePosToRecPtr(Insert->CurrBytePos);
...
freespace = INSERT_FREESPACE(curInsert);
if (freespace == 0)
{
    if (XLogSegmentOffset(curInsert, wal_segment_size) == 0)
        curInsert += SizeOfXLogLongPHD;     /* 40 */
    else
        curInsert += SizeOfXLogShortPHD;    /* 24 */
}
checkPoint.redo = curInsert;

RedoRecPtr = XLogCtl->Insert.RedoRecPtr = checkPoint.redo;

WALInsertLockRelease();

SpinLockAcquire(&XLogCtl->info_lck);
XLogCtl->RedoRecPtr = checkPoint.redo;
SpinLockRelease(&XLogCtl->info_lck);
```

Three things are worth pulling out of that.

**The page-header skip.** If the current insert position lands exactly at the end of a WAL page, `checkPoint.redo` is advanced past the *next* page's header. The REDO pointer therefore never points at a page header — recovery can always start reading a record there. 24 bytes normally, 40 at a segment boundary; the same two constants lesson 22 measured as the `+24` LSN-span anomaly on 58 of 5,421 records.

**Three copies exist and they are not interchangeable.** `Insert.RedoRecPtr`, insertion-lock protected, is authoritative and is what `XLogRecordAssemble` compares a page LSN against for the full-page-image decision. `XLogCtl->RedoRecPtr`, `info_lck` protected, is what `GetRedoRecPtr()` reads. The plain `RedoRecPtr` static is each backend's private cache, refreshed only inside `XLogInsertRecord` on the DML path — the one whose staleness causes lesson 22's assemble-and-retry.

**A failed checkpoint leaves it too far forward, on purpose.** The comment is explicit: `RedoRecPtr` "will be left pointing past where it really needs to point… the only consequence is that XLogInsert might back up whole buffers that it didn't really need to." Advancing it cannot be postponed, because any insert that happens while buffers are being dumped must assume its changes are *not* in the checkpoint. The design chooses a bounded waste of WAL over a correctness window.

### Why the REDO pointer is not the checkpoint record's LSN

Between fixing `checkPoint.redo` and inserting the `XLOG_CHECKPOINT_ONLINE` record, the checkpointer releases the insertion locks and does all of `CheckPointGuts`. Other backends keep inserting the whole time. The in-tree comment puts it better than a paraphrase would:

> NB: this is NOT necessarily where the checkpoint record itself will be, since other backends may insert more XLOG records while we're off doing the buffer flush work. Those XLOG records are logically after the checkpoint, even though physically before it. Got that?

```mermaid
flowchart LR
  subgraph WAL["WAL, in physical byte order"]
    direction LR
    A["&hellip; earlier records"]
    R(["checkPoint.redo<br/><b>recovery starts here</b>"])
    B["records inserted by<br/>OTHER backends while<br/>CheckPointGuts runs<br/><i>logically AFTER the checkpoint</i>"]
    S["LogStandbySnapshot()<br/>RUNNING_XACTS, 56 bytes<br/><i>always present</i>"]
    C[("XLOG_CHECKPOINT_ONLINE<br/>114 bytes<br/>ControlFile-&gt;checkPoint")]
    D["&hellip; later records"]
  end
  A --> R --> B --> S --> C --> D
  R -. "gap = 56 B idle<br/>25,395,776 B under load" .-> C
```

### E1 — the gap, measured at both extremes

Two checkpoints on the same cluster, read straight out of `pg_control_checkpoint()`:

| | `redo_lsn` | `checkpoint_lsn` | gap | what is in the gap |
|---|---|---|---|---|
| **quiesced** | `0/14485ED0` | `0/14485F08` | **56 bytes** | exactly one `Standby/RUNNING_XACTS`, `len=50` |
| **3 writers inserting** | `0/1140E0A0` | `0/12C462E0` | **25,395,776 bytes** | 93,091 `Heap/INSERT` + 2,823 `Heap/INSERT+INIT` + 1 `RUNNING_XACTS` |

The 56-byte floor is structural, not noise: `CreateCheckPoint` calls `LogStandbySnapshot()` after `CheckPointGuts` and before the record (16.16 L6796 / 16.15 L6802), guarded by `!shutdown && XLogStandbyInfoActive()`. With `wal_level = replica` there is **always** at least one record between the REDO pointer and the checkpoint record.

Under load the gap was **1.51 WAL segments** of other people's work, and it accounts to within 17 bytes: 25,225,444 bytes of `record_length`, plus one `MAXALIGN` byte on each 263-byte insert (95,915), plus 3,100 page headers at 24 bytes (74,400) = 25,395,759 of 25,395,776; the residue is the two long headers at segment starts. **This is the window lesson 25 inherits:** on crash all 95,915 records must be replayed, and the uncommitted ones recognised as such.

### The checkpoint record, reconstructed to the byte

`pg_walinspect` reported the `XLOG/CHECKPOINT_ONLINE` record as `record_length = 114`, `main_data_length = 88`. Both are derivable from the struct, in the lesson-21 style:

```
sizeof(CheckPoint) = 88:  redo 8 @0 | ThisTimeLineID 4 @8 | PrevTimeLineID 4 @12
  | fullPageWrites 1 @16 (+3 pad, then 8-align) | nextXid 8 @24 | nextOid..oldestMultiDB 4x7 @32
  | time 8 @64 (8-aligned, @60 pads) | oldestCommitTsXid, newestCommitTsXid, oldestActiveXid 4x3 @72 (+4 tail)
record_length 114 = SizeOfXLogRecord 24 + XLogRecordDataHeaderShort 2 + 88
```

88 is also why `CheckPoint` cannot be changed casually: `pg_control` embeds a whole copy as `checkPointCopy`, and `ControlFileData` must fit in `PG_CONTROL_MAX_SAFE_SIZE = 512` bytes so that a `pg_control` update is a single-sector atomic write (`pg_control.h` L35-L65, L239-L245). The header says so in one line: "Changing this struct requires a `PG_CONTROL_VERSION` bump."

Note which LSN is stored. `ControlFile->checkPoint = ProcLastRecPtr` — the record's **start**, not `recptr`, its end (16.16 L6848 / 16.15 L6854). That is what makes the idle test in §1 an exact equality against `lastImportantAt`, which also points at a record's start.

---

## 3. Spread writes: `BufferSync` and the two throttles

`CheckPointGuts` (16.16 L7095 / 16.15 L7101) is a fixed sequence, and the order is the interesting part:

```
CheckPointRelationMap, CheckPointReplicationSlots, CheckPointSnapBuild,
CheckPointLogicalRewriteHeap, CheckPointReplicationOrigin
  -- ckpt_write_t stamped --
CheckPointCLOG, CheckPointCommitTs, CheckPointSUBTRANS,
CheckPointMultiXact, CheckPointPredicate, CheckPointBuffers(flags)
  -- ckpt_sync_t stamped --
ProcessSyncRequests()
  -- ckpt_sync_end_t stamped --
CheckPointTwoPhase(checkPointRedo)   /* "deliberately delay as long as possible" */
```

Two-phase state goes last by design. And `CheckPointGuts` is bracketed by two fences that wait out backends holding `DELAY_CHKPT_START` / `DELAY_CHKPT_COMPLETE` (16.16 L6755-L6788), each spin-waiting in 10 ms steps and calling `AbsorbSyncRequests()` inside the loop — the comment notes the deadlock that would otherwise be possible if the delaying process were itself trying to enqueue a sync request.

`CheckPointBuffers` is `BufferSync`, and it runs in two passes.

### Pass one: tag, and snapshot the work

```c
int mask = BM_DIRTY;
if (!((flags & (CHECKPOINT_IS_SHUTDOWN | CHECKPOINT_END_OF_RECOVERY |
                CHECKPOINT_FLUSH_ALL))))
    mask |= BM_PERMANENT;
```

(`bufmgr.c` L2514-L2525) An ordinary checkpoint writes only *permanent* dirty buffers; unlogged relations' buffers are skipped, because WAL will not rebuild them anyway. Three flags widen it to everything — and that is exactly the flag `CREATE DATABASE … STRATEGY = FILE_COPY` passes, as today's Daily Diff deep-dive shows.

The scan then walks all `NBuffers` under each buffer's header spinlock, sets `BM_CHECKPOINT_NEEDED`, and records a `CkptSortItem` into the preallocated `CkptBufferIds[]` (L2543-L2574). The flag is the definition of "dirty when the checkpoint began": anything dirtied after this pass does not carry it and is not this checkpoint's problem. The flag is also cleared by *whoever* writes the buffer — a backend or the bgwriter cleaning scan will clear it, and `BufferSync` will then find nothing to do for that buffer.

### The sort, and the per-tablespace min-heap

`sort_checkpoint_bufferids` orders by `ckpt_buforder_comparator` (L5470): `tsId`, then `relNumber`, then `forkNum`, then `blockNum`. Sorting turns scattered buffer-pool order into per-relation sequential writes.

But sorting alone would write one tablespace to exhaustion before starting the next, and on a machine with several independent devices that is the wrong shape. So `BufferSync` builds a `CkptTsStatus` per tablespace (L98-L122) and normalises progress so tablespaces of wildly different sizes advance comparably (L2671):

```c
ts_stat->progress_slice = (float8) num_to_scan / ts_stat->num_to_scan;
```

Each page written in a tablespace advances that tablespace's `progress` by its own slice, so a tablespace with 10 pages takes the same *normalised* step as one with 10,000 takes in 1,000 pages. A `binaryheap` keyed on `progress` then always hands back the furthest-behind tablespace, and the write loop round-robins by construction.

The loop body has one subtlety that is easy to misread (L2723-L2727):

```c
/* Measure progress independent of actually having to flush the buffer
 * - otherwise writing become unbalanced. */
ts_stat->progress += ts_stat->progress_slice;
ts_stat->num_scanned++;
ts_stat->index++;
```

Progress advances for buffers that were **not** written — ones whose `BM_CHECKPOINT_NEEDED` was already cleared by someone else. The pacing is a function of buffers *examined*, not buffers *written*. §"Where This Breaks Down" returns to what that costs.

### The two throttles

`CheckpointWriteDelay(flags, (double) num_processed / num_to_scan)` is called after **every** buffer (L2744). Its first act is to do nothing at all unless it is the checkpointer running (`checkpointer.c` L699-L705) — the startup process and `pg_basebackup`-driven paths call `BufferSync` too, and they are not throttled.

Then a four-way guard decides between sleeping and sprinting:

```c
if (!(flags & CHECKPOINT_IMMEDIATE) &&
    !ShutdownRequestPending &&
    !ImmediateCheckpointRequested() &&
    IsCheckpointOnSchedule(progress))
{
    /* ProcessConfigFile, AbsorbSyncRequests, CheckArchiveTimeout, pgstat */
    WaitLatch(MyLatch, WL_LATCH_SET | WL_EXIT_ON_PM_DEATH | WL_TIMEOUT,
              100, WAIT_EVENT_CHECKPOINT_WRITE_DELAY);
}
else if (--absorb_counter <= 0)
{
    AbsorbSyncRequests();
    absorb_counter = WRITES_PER_ABSORB;   /* 1000 */
}
```

`ImmediateCheckpointRequested()` is re-read from shared memory on every buffer, so a `CHECKPOINT` issued mid-flight **converts a spreading checkpoint into an immediate one** from the next buffer onward. The nap is a flat 100 ms, and the comment records that it used to be `bgwriter_delay` until the two processes were separated: "Checkpointer and bgwriter are no longer related so take the Big Sleep."

The `else` branch matters for a different reason: when the checkpoint is *not* sleeping, nothing would drain the fsync request queue, so it is drained every `WRITES_PER_ABSORB = 1000` writes (L139) to stop it overflowing.

`IsCheckpointOnSchedule` (L768-L833) is the controller, and it is three comparisons:

```c
progress *= CheckPointCompletionTarget;           /* the only use of the GUC */

if (progress < ckpt_cached_elapsed)  return false;   /* cheap short-circuit */

elapsed_xlogs = ((double)(recptr - ckpt_start_recptr) / wal_segment_size)
                / CheckPointSegments;
if (progress < elapsed_xlogs) { ckpt_cached_elapsed = elapsed_xlogs; return false; }

elapsed_time = (now - ckpt_start_time) / CheckPointTimeout;
if (progress < elapsed_time)  { ckpt_cached_elapsed = elapsed_time;  return false; }

return true;                                       /* on schedule &rarr; nap */
```

Two deadlines, whichever is nearer: *fraction of `checkpoint_timeout` elapsed* and *fraction of `CheckPointSegments` consumed*. `ckpt_cached_elapsed` is a monotone floor that avoids recomputing `GetInsertRecPtr()` and `gettimeofday()` on every one of possibly a million buffers.

```mermaid
flowchart TB
  subgraph P1["BufferSync pass 1 — tag"]
    direction TB
    SCAN["for buf_id in 0..NBuffers:<br/>LockBufHdr &rarr; test (state &amp; mask) == mask<br/>mask = BM_DIRTY | BM_PERMANENT"]
    TAG["set BM_CHECKPOINT_NEEDED<br/>append CkptSortItem{buf_id, tsId,<br/>relNumber, forkNum, blockNum}"]
  end
  subgraph P2["BufferSync pass 2 — write"]
    direction TB
    SORT["sort_checkpoint_bufferids()<br/>by tsId, relNumber, forkNum, blockNum"]
    HEAP[/"binaryheap over CkptTsStatus.progress<br/>progress_slice = num_to_scan / ts.num_to_scan"/]
    POP{"pop furthest-behind<br/>tablespace"}
    WRITE["SyncOneBuffer(buf_id)<br/><i>only if BM_CHECKPOINT_NEEDED still set</i>"]
    ADV["progress += progress_slice<br/><i>advances even when nothing was written</i>"]
    WB["IssuePendingWritebacks()<br/>checkpoint_flush_after = 32 x 8kB"]
  end
  subgraph THR["CheckpointWriteDelay(flags, num_processed/num_to_scan)"]
    direction TB
    G{"not IMMEDIATE<br/>and not shutting down<br/>and IsCheckpointOnSchedule()?"}
    NAP["WaitLatch 100 ms<br/>wait_event = CheckpointWriteDelay<br/>+ AbsorbSyncRequests, CheckArchiveTimeout"]
    ABS["every WRITES_PER_ABSORB = 1000:<br/>AbsorbSyncRequests()"]
  end
  SCAN --> TAG
  TAG --> SORT
  SORT --> HEAP
  HEAP --> POP
  POP --> WRITE
  WRITE --> ADV
  ADV --> G
  G -- "yes, ahead of schedule" --> NAP
  G -- "no, behind or forced" --> ABS
  NAP --> POP
  ABS --> POP
  POP -- "heap empty" --> WB
```

### E2 — the completion target is an equation, not a hint

`checkpoint_timeout = 60 s`, `checkpoint_completion_target = 0.9` (default), 16,384 shared buffers. A 11,348-page table was dirtied with HOT updates and then left alone; `pg_buffercache` confirmed 11,349 dirty buffers belonging to it out of 11,350 dirty in the pool. Sampling every 4 s:

| elapsed | dirty pages left | checkpointer `wait_event` | `buffers_checkpoint` |
|---|---|---|---|
| 0–56 s | 11,349 → 11,354 | `CheckpointerMain` | 54,826 *(frozen)* |
| 60 s | 11,020 | **`CheckpointWriteDelay`** | 55,163 |
| 64 s | 10,175 | `CheckpointWriteDelay` | 56,008 |
| 68 s | 9,331 | `CheckpointWriteDelay` | 56,852 |
| … | … linear … | … | … |
| 100 s | 148 | `CheckpointWriteDelay` | 66,035 |
| 104 s | **0** | `CheckpointerMain` | 66,183 *(frozen)* |

The log line:

```
checkpoint starting: time
checkpoint complete: wrote 11358 buffers (69.3%); 0 WAL file(s) added, 0 removed, 7 recycled;
  write=54.001 s, sync=0.001 s, total=54.004 s; sync files=7, longest=0.001 s, average=0.001 s;
  distance=108786 kB, estimate=146019 kB; lsn=0/2C7CF290, redo lsn=0/2C7CF258
```

**`write = 54.001 s` against a predicted `0.9 × 60 = 54.000 s`.** The drain rate was flat at 844–845 buffers per 4-second sample — 211 buffers/s, and `11,358 / 54.001 = 210.3`. `checkpoint_completion_target` is not an aspiration the checkpointer drifts toward; it is the literal controlling term in a feedback loop sampled once per buffer.

The same table, same ~11,350 dirty buffers, under a manual `CHECKPOINT`:

```
checkpoint starting: immediate force wait
checkpoint complete: wrote 7973 buffers (48.7%); ... write=0.028 s, sync=0.001 s, total=0.030 s;
```

**0.028 s versus 54.001 s for the same work: a factor of 1,929.** SQL `CHECKPOINT` passes `CHECKPOINT_IMMEDIATE | CHECKPOINT_WAIT | CHECKPOINT_FORCE` (`utility.c` L959), and `IMMEDIATE` is the first term of the four-way guard, so `IsCheckpointOnSchedule` is never even called. Every I/O goes out at once. `FORCE` separately means it can never take the idle skip.

`sync = 0.001 s` in both runs is a property of this container, not of PostgreSQL — lesson 23 measured fsync here at 25–35 µs. On real storage the sync phase is where a checkpoint is felt, and this harness cannot show that.

---

## 4. What a checkpoint costs, and what it buys back

### The full-page-image cliff (E5)

A checkpoint resets the FPI clock: the first modification of any page after `RedoRecPtr` advances must carry the whole page into WAL, because recovery cannot trust a page that may have been written torn. Lessons 21 and 22 designed this measurement and gave it two data points; here is the curve.

A 5,000-page table, `fillfactor = 50`; a target set of 2,000 rows chosen as `id % 40 = 1 and id <= 80000`, verified to sit on exactly 2,000 distinct pages, updated with HOT updates so the rows never leave their page. WAL measured with `pg_get_wal_records_info` and `pg_get_wal_block_info` over the exact LSN range, filtered to the relation — no `pg_stat_*` flush delay involved.

| round | `CHECKPOINT` first | `wal_compression` | records | records with an FPI | FPI bytes | total heap WAL | distinct pages touched | pages carrying an FPI |
|---|---|---|---|---|---|---|---|---|
| R1 | yes | `off` | 2,000 | 2,000 | 8,256,000 | 8,386,000 | 2,000 | **2,000** |
| R2 | no | `off` | 4,000 | **0** | 0 | 264,000 | 2,000 | **0** |
| R3 | no | `off` | 4,000 | **0** | 0 | 264,000 | 2,000 | **0** |
| R4 | yes | `pglz` | 4,000 | 2,000 | 1,108,419 | 1,374,419 | 2,000 | 2,000 |
| R5 | yes | `lz4` | 4,000 | 2,000 | 1,200,147 | 1,466,147 | 2,000 | 2,000 |

Three results.

**The first touch after a checkpoint costs 31.8× the steady-state touch**: 8,386,000 bytes against 264,000 for identical logical work — 4,193 bytes per page against 132. Uncompressed images averaged 4,128 bytes rather than 8,192, because `XLogRecordBlockImageHeader` carries `hole_offset`/`hole_length` and these pages are half empty at `fillfactor = 50`. A full page would cost twice this.

**`pglz` beat `lz4` on this data.** 554 bytes per image against 600 — 8.3% fewer bytes — reducing total WAL 6.1× against `lz4`'s 5.7×. `lz4` is the faster codec and the usual recommendation; on highly redundant half-empty pages `pglz` compresses harder. Either one turns the 31.8× cliff into roughly 5×, which is the single largest lever on checkpoint-driven WAL volume.

**And the FPI did not ride on the record anyone would expect.** Breaking the first post-checkpoint round down by type:

```
first touch after a checkpoint      second touch, same pages, no checkpoint
  Heap2/PRUNE       n=2000             Heap/HOT_UPDATE   n=2000  bytes=142,000  fpi=0
     bytes=8,184,000  fpi=8,064,000    Heap2/PRUNE       n=2000  bytes=122,000  fpi=0
  Heap/HOT_UPDATE   n=2000             Transaction/COMMIT n=1    bytes=34
     bytes=142,000    fpi=0
```

The `UPDATE` carried **no** image. `heap_page_prune_opt` ran first — the pages were full of dead tuples from earlier rounds — and its `Heap2/PRUNE` record was the first modification after the checkpoint, so it paid for all 2,000 full-page images. By the time `heap_update` registered the same buffer, the page LSN was already past `RedoRecPtr` and `needs_backup` was false. **Which statement pays the FPI tax depends on which code path reaches the page first, and it can be opportunistic maintenance the user never issued.** (R1 shows the other case: on a freshly vacuumed table there were no dead tuples, no pruning, and the 2,000 images rode on the `HOT_UPDATE`s.)

### GIFT 1a discharged: the retry has no counter, but it has an exact oracle

Lesson 22 left the assemble-and-retry uninstrumented and proposed `wal_fpi` against distinct pages touched since the checkpoint. E5 validates that oracle to the integer: **`pages carrying an FPI` equalled `distinct pages touched` — 2,000 — in every round that followed a checkpoint, and 0 in every round that did not.** The identity is exact, so

> `wal_fpi` − (distinct pages first-touched since the last checkpoint) = the number of assemble-and-retry events.

Across five rounds the excess was **zero**: a single-session workload never lost the `RedoRecPtr` cache race. That is a negative result, but it is the first time the instrument has been shown to read zero when it should, which is what makes a nonzero reading meaningful. The counter is still missing — nothing inside PostgreSQL computes this; it has to be derived from two sources outside the server.

### The moving average that sizes the WAL directory

After each checkpoint, `UpdateCheckPointDistanceEstimate(RedoRecPtr - PriorRedoPtr)` (16.16 L6424 / 16.15 L6430) updates an asymmetric average — instant on the way up, slow on the way down, because the point is to cater for peak load:

```c
PrevCheckPointDistance = nbytes;
if (CheckPointDistanceEstimate < nbytes)
    CheckPointDistanceEstimate = nbytes;
else
    CheckPointDistanceEstimate = (0.90 * CheckPointDistanceEstimate + 0.10 * (double) nbytes);
```

The `distance=` and `estimate=` fields of the log line are exactly `PrevCheckPointDistance` and `CheckPointDistanceEstimate` in kB, so the decay is directly checkable. Four consecutive transitions observed this run:

| previous estimate | distance | predicted `0.9 E + 0.1 D` | logged estimate |
|---|---|---|---|
| 215,631 kB | 58,892 kB | 199,957.1 | **199,957** |
| 199,957 kB | 95,684 kB | 189,529.7 | **189,529** |
| 150,156 kB | 108,786 kB | 146,019.0 | **146,019** |
| 106,461 kB | 61,529 kB | 101,967.8 | **101,968** |

Four for four. (The last differs from the kB-arithmetic prediction by one because the server computes in bytes and prints `(int)(x / 1024.0)`; the byte-exact interval for that row is [101,967, 101,968], which contains the logged value.) The estimate then sizes segment recycling through `XLOGfileslop` (16.16 L1994 / 16.15 L1995), which recycles up to `ceil((lastredoptr + 1.10 × (1 + target) × estimate) / wal_segment_size)` segments, clamped into `[min_wal_size − 1, max_wal_size − 1]` segments past the REDO pointer. That clamp is where `min_wal_size` earns its keep: it keeps recycled segments around so a quiet period does not force the next busy one to create files.

### E4 — the WAL trigger overshoots, and that is why `max_wal_size` is soft

With `max_wal_size = 128 MB` (so `CheckPointSegments = floor(8 / 1.9) = 4`, and `XLogCheckpointNeeded` should fire at `+3` segments = **48 MB** past `RedoRecPtr`), six sessions inserted 528 MB of WAL. Result: **8 WAL-caused checkpoints**, every one of them logging `checkpoint starting: wal` and every one of them preceded by `checkpoints are occurring too frequently (0 seconds apart)`.

Measured redo-to-redo distances: **61,529 · 76,075 · 82,687 · 86,964 · 73,241 · 79,107 kB** — 60 to 87 MB against a 48 MB trigger, a consistent 1.3–1.8× overshoot. Two reasons, both structural:

1. **Detection is quantised to a segment.** `XLogCheckpointNeeded` is only called from `XLogWrite`'s `finishing_seg` branch, i.e. when a 16 MB segment has just been filled and fsynced. Between boundaries, no amount of WAL triggers anything.
2. **`RedoRecPtr` is set after the request, not at it.** The request goes into shared memory; the checkpointer wakes, takes the insertion locks and fixes the new redo — by which time the writers have moved on. The gap is §2's gap, and here it was 24 MB.

So `max_wal_size` is a target that the design knowingly exceeds, and 528 MB of WAL in a 128 MB budget produced 8 checkpoints at ~66 MB apiece rather than 11 at 48 MB.

### Provenance table

| file | local blob / bytes | upstream REL_16_16 | REL_16_15 | line numbers cited here |
|---|---|---|---|---|
| `postmaster/checkpointer.c` | `147abe92` / 42,898 | `147abe92` ✓ | `147abe92` ✓ | exact for the running binary |
| `storage/sync/sync.c` | `04fcb060` / 19,506 | `04fcb060` ✓ | `04fcb060` ✓ | exact |
| `postmaster/bgwriter.c` | `f2e4f23d` / 11,639 | `f2e4f23d` ✓ | `f2e4f23d` ✓ | exact |
| `include/storage/buf_internals.h` | `98cd2499` / 15,007 | `98cd2499` ✓ | `98cd2499` ✓ | exact |
| `include/catalog/pg_control.h` | `dc953977` / 9,427 | `dc953977` ✓ | same commit `c8e1ba73` | exact |
| `include/access/xlog.h` | `287b8af4` / 11,254 | same commit `2a04624d` | same commit `2a04624d` | exact; local tree cited, no permalink requested |
| `storage/buffer/bufmgr.c` | `3a8e7f56` / 168,391 | `9c8ff00f` / 168,389 | `9c8ff00f` ✓ | Debian-patched; its one hunk `@@ -4923,8 +4923,8 @@` preserves line counts, so upstream line numbers hold throughout |
| `access/transam/xlog.c` | `a3aa997b` / 297,529 | `a3aa997b` ✓ | `d9a2ce5e` / 298,002 | **differs**; 10-hunk diff recovered and verified this run, so both numbers are given below |

The `xlog.c` offsets, derived from the verified `diff -u` rather than estimated: **+0** below line 628, **+1** from 628, **+2** from 2460, **+3** from 2494, **+4** from 2871, **+6** from 5350, **+5** from 5404, **+6** from 5833, **+7** from 7338, **+8** from 8131 (16.16 line numbers; add the offset to get 16.15). Seven spot-checks against the recovered file landed on the expected line. The whole of `CreateCheckPoint` and `CheckPointGuts` sits in the **+6** band.

None of the 14 patches in `debian/patches/series` touches `checkpointer.c`, `xlog.c`, `sync.c`, `bgwriter.c`, `pg_control.h`, `xlog.h` or `buf_internals.h`; `bufmgr.c` is the one exception and is accounted for above.

---

## Hands-On

Everything below runs against the pre-installed cluster. `pg_ctlcluster 16 main start` as root, then work as `postgres`. Scripts go in `/var/tmp/pglab` (the `postgres` user cannot read the scratchpad).

**1. Watch the REDO pointer diverge from the checkpoint record.** The whole of §2 in six lines:

```sql
CREATE EXTENSION IF NOT EXISTS pg_walinspect;
CHECKPOINT;  -- twice, to quiesce
CHECKPOINT;
SELECT redo_lsn, checkpoint_lsn, checkpoint_lsn - redo_lsn AS gap FROM pg_control_checkpoint();
SELECT r.start_lsn, r.resource_manager, r.record_type, r.record_length
  FROM pg_control_checkpoint() c, pg_get_wal_records_info(c.redo_lsn, c.checkpoint_lsn) r
 ORDER BY 1;
```

**What to look for:** `gap = 56` and exactly one `Standby/RUNNING_XACTS` of `len=50`. Then start three `psql -f writer.sql &` sessions inserting a few hundred thousand rows each, issue `CHECKPOINT` a second into it, and re-run. The gap becomes tens of megabytes of `Heap/INSERT` — records physically before the checkpoint record and logically after it.

**2. Make the spread writes visible.** This is the exercise worth doing, because `write=54.001 s` is more convincing when you produce it yourself:

```bash
psql -c "alter system set checkpoint_timeout='60s'" -c "select pg_reload_conf()"
# ^ two separate -c flags: ALTER SYSTEM cannot run inside a transaction block,
#   and psql -c 'a; b' wraps both statements in one.
psql -c "create table t(id int, v int) with (fillfactor=50)"
psql -c "insert into t select g,0 from generate_series(1,900000) g"
psql -c "checkpoint"                       # clean slate, resets the checkpointer's clock
psql -c "update t set v = v + 1"           # dirty ~11k pages
while :; do psql -At -c "select now()::time,
  (select count(*) from pg_buffercache b join pg_class c
     on b.relfilenode = pg_relation_filenode(c.oid)
   where c.relname='t' and b.isdirty),
  (select coalesce(wait_event,'(running)') from pg_stat_activity
    where backend_type='checkpointer')"; sleep 4; done
```

**What to look for:** the checkpointer sits in `CheckpointerMain` with every page still dirty until the 60-second mark, then flips to `CheckpointWriteDelay` and the dirty count falls *linearly* at a rate that lands on zero at 54 s. Then `tail` the server log and check `write=` against `0.9 × 60`. Finally run `CHECKPOINT` by hand on the same dirty set and watch `write=` collapse to hundredths of a second — that single comparison is the entire point of the mechanism.

**3. Price a full-page image, and check the retry oracle.** `wal_compression` is `PGC_SUSET`, so a session-level `SET` is enough — but it must be in the *same* statement batch as the DML, since repeated `-c` flags are separate transactions:

```sql
CHECKPOINT;
SELECT pg_current_wal_lsn();   -- call it L0
SET wal_compression = off; UPDATE t SET v = v+1 WHERE id % 40 = 1 AND id <= 80000;
SELECT pg_current_wal_flush_lsn();   -- call it L1
SELECT count(*), count(*) FILTER (WHERE fpi_length > 0), sum(fpi_length), sum(record_length)
  FROM pg_get_wal_records_info('L0','L1') WHERE resource_manager IN ('Heap','Heap2');
SELECT count(DISTINCT relblocknumber),
       count(DISTINCT relblocknumber) FILTER (WHERE block_fpi_length > 0)
  FROM pg_get_wal_block_info('L0','L1')
 WHERE relfilenode = pg_relation_filenode('t'::regclass);
```

**What to look for:** the two counts in the last query must be **equal** — that is the oracle. Repeat without the leading `CHECKPOINT` and the FPI count must be **0** while the distinct-block count stays the same. Then repeat with `pglz` and `lz4` and compare bytes per image. Also check *which record type* carries the images; on a table with dead tuples it will be `Heap2/PRUNE`, not your `UPDATE`.

Two traps that cost this run time: `pg_stat_checkpointer` does **not** exist in PostgreSQL 16 (it arrived in 17 — use `pg_stat_bgwriter`), and after a round of HOT updates a row's old `ctid` no longer resolves, so page-targeting by `ctid` silently matches zero rows on the second pass. Target by `id` instead; HOT guarantees the row stays on its page.

---

## Where This Breaks Down

- **`max_wal_size` is not a limit.** E4 measured 1.3–1.8× overshoot, for two structural reasons: `XLogCheckpointNeeded` is called only from `XLogWrite`'s `finishing_seg` branch, so detection is quantised to a 16 MB segment; and the new `RedoRecPtr` is fixed well after the request, by which time the writers have moved on. Sizing a WAL volume at exactly `max_wal_size` will fill it.
- **`IsCheckpointOnSchedule` is knowingly approximate, twice.** Its WAL test compares `GetInsertRecPtr()` against `ckpt_start_recptr` while the *trigger* compares against `RedoRecPtr` — the comment admits "this is not completely accurate… good enough for our purposes." And `ckpt_cached_elapsed` is a monotone floor: once behind, the short-circuit keeps the checkpoint sprinting even if the pressure eases.
- **Pacing counts buffers examined, not written.** A checkpoint whose pages were already cleaned by the bgwriter still walks the sorted array one `CheckpointWriteDelay` at a time and still burns `completion_target × checkpoint_timeout` of wall clock doing almost no I/O. The comment owns the trade: "otherwise writing become unbalanced."
- **`completion_target = 0.9` leaves no budget for the sync phase**, which runs after it. On storage where fsync is not nearly free, `total` can exceed `checkpoint_timeout` and checkpoints overlap their own deadline. This container's 25–35 µs fsync hides that completely — every `sync=` figure here is `0.001 s`, so **none** of these measurements says anything about the sync phase's real cost.
- **Any `IMMEDIATE` checkpoint discards the pacing**, and more paths take it than is obvious: `CHECKPOINT`, `CREATE`/`DROP DATABASE`, `ALTER TABLESPACE`, shutdown, backup start. Because `ImmediateCheckpointRequested()` is re-read per buffer, one `CHECKPOINT` from a monitoring script converts an in-flight spread checkpoint into an I/O spike from that buffer onward.
- **The FPI cliff is the unavoidable cost of checkpointing more often.** Halving `checkpoint_timeout` roughly doubles the pages that must carry a full image, priced here at 31.8× for a first touch. "Checkpoint more often to shorten recovery" and "checkpoint less often to reduce WAL" are one dial pulled in opposite directions, and compression (≈5×) is the only thing that blunts it.
- **Two counters mean less than their names suggest.** `timed_checkpoints` counts firings, not checkpoint records (E3), and `requested_checkpoints` counts a nonzero flags word, so several coalesced causes count once. And the idle skip rests on four `XLOG_MARK_UNIMPORTANT` call sites: any code path that writes periodic bookkeeping WAL without that flag silently makes an idle cluster checkpoint forever.

## Further Study

- [`src/backend/storage/buffer/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/buffer/README) — the buffer-manager design document, including the checkpoint/bgwriter interaction that `BufferSync` implements.
- [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/README) — the WAL design document's account of why the REDO pointer must precede the checkpoint record.
- [`src/include/storage/sync.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/storage/sync.h) — the `FileTag` / `SyncRequestType` contract behind `AbsorbSyncRequests` and `ProcessSyncRequests`.

## Next Steps

1. **Re-run E2 with two tablespaces** of very different sizes. The per-tablespace min-heap and `progress_slice` normalisation are the one part of §3 this run reasoned about but could not exercise — a single-tablespace cluster takes the `num_spaces == 1` degenerate path where the heap does nothing.
2. **Price the sync phase on storage where fsync is not free.** Every `sync=` number here is `0.001 s`; until that is measured, "the sync phase is where checkpoints hurt" is received wisdom, not a result from this log.
3. **Run the E5 oracle against lesson 22's 12-session insert storm.** It reads zero on a single session; a nonzero excess would be the first direct observation of an assemble-and-retry.
4. **Lesson 25 should start at `checkPoint.redo` and walk forward.** E1's 95,915-record gap is precisely what recovery must replay and the checkpoint does not cover; the per-page LSN comparison decides which of them are no-ops. Pair it with a sweep of `checkpoint_timeout` against measured recovery time, which gives the FPI trade its second axis.

## Sources

- [`src/backend/postmaster/checkpointer.c` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/postmaster/checkpointer.c) — the main loop, `CheckpointWriteDelay`, `IsCheckpointOnSchedule`, `RequestCheckpoint`, `WRITES_PER_ABSORB`.
- [`src/backend/access/transam/xlog.c` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlog.c) — `CreateCheckPoint`, `CheckPointGuts`, `XLogCheckpointNeeded`, `CalculateCheckpointSegments`, `XLOGfileslop`, `UpdateCheckPointDistanceEstimate`, `GetLastImportantRecPtr`, `XLogWrite`'s `finishing_seg` branch.
- [`src/backend/storage/buffer/bufmgr.c` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/buffer/bufmgr.c) — `BufferSync`, `CkptTsStatus`, `ckpt_buforder_comparator`.
- [`src/backend/postmaster/bgwriter.c` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/postmaster/bgwriter.c) — `LOG_SNAPSHOT_INTERVAL_MS` and the `last_snapshot_lsn <= GetLastImportantRecPtr()` condition.
- [`src/backend/storage/sync/sync.c` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/sync/sync.c) — `ProcessSyncRequests`, the `pendingOps` hash, the `longest`/`total_elapsed` statistics.
- [`src/include/catalog/pg_control.h` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/catalog/pg_control.h) — the `CheckPoint` struct, `XLOG_CHECKPOINT_ONLINE`, `PG_CONTROL_MAX_SAFE_SIZE`.
- [`src/include/storage/buf_internals.h` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/storage/buf_internals.h) — `BM_CHECKPOINT_NEEDED` and `CkptSortItem`.
- [`src/backend/storage/buffer/README` @ REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/buffer/README) — the buffer-manager design document.
- `src/include/access/xlog.h`, local tree blob `287b8af4` — the `CHECKPOINT_*` flag bits, `XLOG_MARK_UNIMPORTANT`, `CheckpointStatsData`. Verified unchanged across both tags by `list_commits` (newest commit `2a04624d` at each); no upstream permalink was requested this run, so none is cited.
- Local 16.16 tree only, no permalink: `src/backend/tcop/utility.c` L959 (`CHECKPOINT` = `IMMEDIATE|WAIT|FORCE`), `src/backend/commands/dbcommands.c` L568/L664, `src/backend/storage/ipc/standby.c` L1361/L1416.

## Takeaways

- **A checkpoint's only product is the REDO pointer.** Chosen under all eight WAL insertion locks, nudged past a page header if it would land on one, published to three locations with three different protections. Everything else a checkpoint does exists to make that one LSN truthful — and if the checkpoint fails, the pointer is deliberately left too far forward, trading wasted full-page images for the absence of a correctness window.
- **The REDO pointer is never where the checkpoint record is**, and the gap is other backends' work: 56 bytes on an idle cluster — a structural floor, since `LogStandbySnapshot()` always runs between them — and 25,395,776 bytes across 95,915 records under three writers. That gap is exactly what lesson 25 must replay.
- **`checkpoint_completion_target` is an equation, not a hint.** `write = 54.001 s` against `0.9 × 60 s`, draining a flat 211 buffers/s, from a controller that re-evaluates one comparison per buffer. The same buffers under `CHECKPOINT` went out in 0.028 s — 1,929× faster and 1,929× more concentrated — because `IMMEDIATE` is the first term of the guard, so the controller is never consulted.
- **A checkpoint resets the full-page-image clock, and the first touch afterwards costs 31.8×**: 4,193 bytes per page against 132. `wal_compression` cuts that to roughly 5×, and on half-empty redundant pages `pglz` beat `lz4` by 8.3% — the opposite of the usual recommendation.
- **Which record pays the FPI is not predictable from the statement.** Opportunistic pruning reached the pages first and absorbed all 2,000 images; the `UPDATE` that provoked it carried none.
- **`wal_fpi` is an exact count of distinct pages first-touched since the last checkpoint** — 2,000 of 2,000, and 0 of 2,000 — so any excess is an assemble-and-retry. The oracle now reads a correct zero, which is what makes a future nonzero reading worth believing.
- **An idle cluster costs nothing, and that depends on one flag bit.** `timed_checkpoints` went 6 → 7 while `ControlFile->checkPoint` did not move, after 100 seconds in which WAL grew by exactly one 50-byte unimportant record — because the same mark that lets the checkpointer skip also stops the bgwriter re-arming itself.
