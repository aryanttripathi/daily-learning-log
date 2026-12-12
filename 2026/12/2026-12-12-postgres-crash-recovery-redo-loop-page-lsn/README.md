<!--
entry-meta
date: 2026-12-12
type: lesson
track: PostgreSQL
lesson: 25
category: Database Internals
title: Crash recovery, the redo loop, and the per-page LSN comparison
slug: postgres-crash-recovery-redo-loop-page-lsn
-->

# Crash recovery, the redo loop, and the per-page LSN comparison

**2026-12-12 · PostgreSQL Track · Lesson 25 of 35**

## Where This Fits

- [Lesson 24](../2026-12-11-postgres-checkpoints-redo-spread-writes/README.md) established the write side of the contract: `checkPoint.redo` is chosen under all eight insertion locks before any buffer is written, the checkpoint record is written *after* the flush, and the gap between the two is the work recovery will have to redo. It priced the full-page image at 31.8x and proved the identity `blocks carrying an FPI == distinct blocks first-touched since the checkpoint`.
- This lesson is the read side. It takes `checkPoint.redo` as given and follows what the startup process actually does with it: how it decides recovery is needed at all, the shape of the one-process apply loop, the four-way decision every single block reference goes through (`BLK_RESTORED` / `BLK_DONE` / `BLK_NEEDS_REDO` / `BLK_NOTFOUND`), and where redo stops.
- It sets up lesson 26 (streaming replication), which is the same apply loop with a different record source and a `minRecoveryPoint` that is no longer zero — the one field this lesson shows crash recovery never writes.

**Versions.** Running binary **16.15** (`16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`); source tree **16.16-0ubuntu0.24.04.1** (`apt-cache policy` after `apt-get update`: Installed 16.15, Candidate 16.16). Every line number below is 16.16's, and the Provenance table says for each file whether that number also describes the running binary. **The file this lesson turns on, `xlogutils.c`, is byte-identical at both tags, so its line numbers are exact.** Citations in the body are bare (`xlogutils.c L458`); the permalinks are in Sources.

---

## 1. Deciding that recovery is needed, and where it starts

Recovery is not triggered by finding WAL. It is triggered by one enum in `pg_control`.

- `StartupXLOG` switches on `ControlFile->state` (xlog.c L5069-L5092) and then tests exactly one thing: **`if (ControlFile->state != DB_SHUTDOWNED)` → `InRecovery = true`** (xlog.c L5121). A clean stop leaves `DB_SHUTDOWNED` and no redo happens at all. Anything else — `DB_IN_PRODUCTION` after a crash, `DB_IN_CRASH_RECOVERY` after a crash *during* recovery, `DB_SHUTDOWNED_IN_RECOVERY` — means redo.
- `InitWalRecovery` (xlogrecovery.c L518) picks the starting point. With no `backup_label`, it reads two separate fields: **`CheckPointLoc = ControlFile->checkPoint`** (L797) and **`RedoStartLSN = ControlFile->checkPointCopy.redo`** (L799). It logs `database system was not properly shut down; automatic recovery in progress` (L941) and writes **`ControlFile->state = DB_IN_CRASH_RECOVERY`** (L949) before replaying anything.
- Those two LSNs are not the same, and the difference is the whole reason recovery exists. `PerformWalRecovery` (L1627) tests `if (RedoStartLSN < CheckPointLoc)` and, when true, **backs up and re-reads the record sitting at the redo point** rather than continuing after the checkpoint record. Only a shutdown checkpoint has `redo == checkpoint record`, because nothing was running to insert WAL in between.
- The `redo starts at` line (L1704) prints `xlogreader->ReadRecPtr` *after* that first `ReadRecord`, so it is the start LSN of the first replayed record, not the control-file field. In practice they are equal, and E1 confirms it to the byte.

| field | E1's value | meaning |
|---|---|---|
| `checkPointCopy.redo` | `0/7013C98` | where redo starts |
| `checkPoint` | `0/7013CD0` | where the checkpoint record is |
| gap | **56 bytes** | one `Standby/RUNNING_XACTS` (len 50, MAXALIGN 56) |

That 56-byte quiesced floor is the same number lesson 24 measured, now seen a third and fourth time in this run's two independent checkpoints. On a busy cluster lesson 24 measured the same gap at 25,395,776 bytes.

```mermaid
flowchart TB
  subgraph CF["pg_control, read by StartupXLOG"]
    S{"ControlFile->state"}
    SD["DB_SHUTDOWNED<br/>clean stop"]
    CR["DB_IN_PRODUCTION / DB_IN_CRASH_RECOVERY<br/>/ DB_SHUTDOWNED_IN_RECOVERY"]
  end
  subgraph IWR["InitWalRecovery, xlogrecovery.c L518"]
    BL{"backup_label present?"}
    FROMBL["read_backup_label<br/>CheckPointLoc, RedoStartLSN from the label"]
    FROMCF["CheckPointLoc = ControlFile->checkPoint (L797)<br/>RedoStartLSN = checkPointCopy.redo (L799)"]
    SETST["state = DB_IN_CRASH_RECOVERY (L949)<br/>LOG: not properly shut down (L941)"]
  end
  subgraph PWR["PerformWalRecovery, L1627"]
    CMP{"RedoStartLSN < CheckPointLoc?"}
    BACK["back up: XLogPrefetcherBeginRead(RedoStartLSN)<br/>re-read the record AT the redo point"]
    NEXT["just read the record after the checkpoint record"]
    START["LOG: redo starts at RedoStartLSN (L1704)"]
  end
  S --> SD
  S --> CR
  SD -->|"InRecovery stays false"| NOREC["no redo; reuse the shutdown checkpoint"]
  CR -->|"InRecovery = true, xlog.c L5121"| BL
  BL -->|yes| FROMBL
  BL -->|no| FROMCF
  FROMCF --> SETST
  FROMBL --> SETST
  SETST --> CMP
  CMP -->|"yes: 56 bytes in E1"| BACK
  CMP -->|"no: shutdown checkpoint"| NEXT
  BACK --> START
  NEXT --> START
```

### E1 — the exact record set redo consumes, accounted to zero bytes

Manual `CHECKPOINT`, then one writer: 400,000 single-row inserts into a new table with a primary key, 57,142 updates, 3,960 deletes. Then `pkill -9 -u postgres postgres`, restart, and inventory the replayed range with `pg_walinspect` — **after pinning the WAL with `wal_keep_size = '4GB'`, because the end-of-recovery checkpoint recycles the segments redo has just finished reading** (trap 36 below; the first attempt lost them).

| quantity | value |
|---|---|
| replayed range | `0/7013C98` → `0/CA72348` (the two log lines) |
| LSN span | **94,758,576 bytes** |
| records | **986,485** (avg 95.3 bytes) |
| `sum(record_length)` | 94,059,507 |
| MAXALIGN padding | 421,357 (862,670 of 986,485 records were already 8-aligned) |
| page headers | 277,712 = 11,563 × 24 + 5 × 40 |
| **94,059,507 + 421,357 + 277,712** | **= 94,758,576 — residual 0** |
| wall clock | 0.40 s (`CPU: user: 0.32 s, system: 0.04 s`) |
| rate | **2,466,212 records/s, 225.9 MB/s** |
| block references | 1,049,091 over **7,869 distinct blocks** |

Two things worth keeping. First, **redo is CPU-bound in a single process**: 0.38 s of CPU inside 0.40 s of elapsed time, no I/O wait, because the 7,869-page working set fits inside 16,384 shared buffers and the WAL is in the page cache. Any claim that recovery is I/O-bound is a claim about a working set larger than `shared_buffers`, not about the loop. Second, **the end-of-recovery checkpoint wrote 7,877 buffers against 7,869 distinct blocks referenced** — within 8 — which is the cleanest available confirmation that "blocks redo touched" and "buffers the next checkpoint must write" are the same set.

The record mix also explains why a bulk load is cheap to recover: of 1,049,091 block references only **30 carried a full-page image**, because 6,350 references belong to `+INIT` record types (`INSERT+INIT` 4,939, `UPDATE+INIT` 1,410, `MULTI_INSERT+INIT` 1) on pages of a relation that did not exist at checkpoint time. A page the WAL *initializes* needs no image of its previous contents.

---

## 2. The redo loop: one process, eight steps per record

`PerformWalRecovery`'s apply loop (L1710-L1799) is a `do { ... } while (record != NULL)`. There is no parallelism in it, no batching, and no transaction boundary — it is a flat replay of physical records.

- Per iteration: `ereport_startup_progress` (L1717, the `redo in progress, elapsed time:` line), `HandleStartupProcInterrupts`, a pause check that **deliberately skips the spinlock** on `recoveryPauseState`, `recoveryStopsBefore`, `recoveryApplyDelay`, `ApplyWalRecord` (L1788), `recoveryStopsAfter`, then `ReadRecord` again (L1798).
- Three exits: the two recovery-target breaks (dead code in crash recovery, where `recoveryTarget` is unset) and the loop condition — **`record == NULL`, which is `ReadRecord` failing to validate the next header.** That is the only exit a crash takes, and §4's E5 shows exactly what it looks like.
- `ApplyWalRecord` (L1874) runs eight steps in a fixed order. The order matters more than the steps:

| # | step | line | why the position matters |
|---|---|---|---|
| 1 | `AdvanceNextFullTransactionIdPastXid(xl_xid)` | L1888 | the xid counter must lead the record, before any redo routine can allocate |
| 2 | timeline-switch check for `RM_XLOG` records | L1898-L1931 | `replayTLI` is updated *before* the record is applied, because the record belongs to the new timeline |
| 3 | publish `replayEndRecPtr = EndRecPtr` | L1938 | so a concurrent `XLogFlush` advances `minRecoveryPoint` correctly |
| 4 | `xlogrecovery_redo` for `RM_XLOG` | L1954 | recovery's own bookkeeping records are handled here, not in `xlog_redo` |
| 5 | `GetRmgr(xl_rmid).rm_redo(xlogreader)` | L1957 | the actual work, one indirect call through the rmgr table |
| 6 | `verifyBackupPageConsistency` | L1965 | **after** redo, so it compares the replayed page against the primary's image |
| 7 | publish `lastReplayedEndRecPtr` | L1976 | only now is the record "replayed" for any observer |
| 8 | `CheckRecoveryConsistency` | L2017 | the hot-standby gate |

Step 8 is where crash recovery and archive recovery part company. `CheckRecoveryConsistency` (L2142) opens with **`if (XLogRecPtrIsInvalid(minRecoveryPoint)) return;`** and crash recovery never sets `minRecoveryPoint`, so the function is a no-op on every one of the 986,485 calls in E1. The comment above it states the consequence plainly: *"During crash recovery, we don't reach a consistent state until we've replayed all the WAL."* There is no partial consistency and no read-only window — which is also why there is nothing to record, and nothing to resume from.

```mermaid
flowchart TB
  subgraph LOOP["main redo apply loop, do-while at xlogrecovery.c L1710-L1799"]
    R["record = ReadRecord(prefetcher, LOG, false, replayTLI) (L1689 / L1798)"]
    PROG["ereport_startup_progress (L1717)"]
    INT["HandleStartupProcInterrupts"]
    SB{"recoveryStopsBefore?"}
    AP["ApplyWalRecord (L1788)"]
    SA{"recoveryStopsAfter?"}
    NULLQ{"record != NULL?"}
  end
  subgraph ONE["ApplyWalRecord, L1874, fixed order, one process"]
    A1["1. AdvanceNextFullTransactionIdPastXid(xl_xid) (L1888)"]
    A2["2. timeline switch check for RM_XLOG records"]
    A3["3. publish replayEndRecPtr = EndRecPtr (L1938)"]
    A4["4. xlogrecovery_redo for RM_XLOG (L1954)"]
    A5["5. GetRmgr(xl_rmid).rm_redo(xlogreader) (L1957)"]
    A6["6. if XLR_CHECK_CONSISTENCY: verifyBackupPageConsistency (L1965)"]
    A7["7. publish lastReplayedEndRecPtr (L1976)"]
    A8["8. CheckRecoveryConsistency (L2017)"]
  end
  R --> PROG --> INT --> SB
  SB -->|yes| BRK["break: reachedRecoveryTarget"]
  SB -->|no| AP
  AP -.-> A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7 --> A8
  AP --> SA
  SA -->|yes| BRK
  SA -->|no| NULLQ
  NULLQ -->|yes| R
  NULLQ -->|"no: ReadRecord could not validate the next header"| DONE["RmgrCleanup (L1838)<br/>LOG: redo done at ReadRecPtr (L1841)"]
  BRK --> DONE
  DONE --> EOR["RequestCheckpoint(CHECKPOINT_END_OF_RECOVERY | IMMEDIATE | WAIT), xlog.c L5933"]
```

### E4 — crash recovery is restartable, and it keeps no progress marker

333 MB of WAL (3,404,785 records), `kill -9`, then start the postmaster with `pg_ctl -W` and `kill -9` again **0.5 s into redo**.

| observation | value |
|---|---|
| recovery #1 | `redo starts at 0/25BC2AB8`; no `redo done` line |
| `pg_control` after the interrupted recovery | **state `in crash recovery`, Minimum recovery ending location `0/0`** |
| recovery #2 | `redo starts at 0/25BC2AB8` — **byte-identical** |
| recovery #2 cost | 1.30 s for 3,404,785 records / 333,509,500 bytes = **2.62M records/s, 245 MB/s** |
| end-of-recovery checkpoint | wrote 16,385 buffers (**100.0%** of the pool) |
| result | 1,700,000 rows, `sum(id) = 1445000850000` — exactly the pre-crash values |

So a crash during crash recovery throws away all the work done so far and starts over from the same checkpoint. That is not a bug but the direct consequence of `minRecoveryPoint` staying `0/0`: with nothing written down, there is nothing to resume from, and the only thing that makes the restart safe is that **every redo routine is idempotent** — which is what §3 is about. Recovery #2 also emits a message worth recognising: `database system was interrupted while in recovery at ...` with the `HINT: This probably means that some data is corrupted and you will have to use the last backup for recovery.` For a crash-recovery restart that hint is simply wrong, and it will scare whoever reads the log at 3 a.m.

Measured three times on three different streams, redo ran at 2.47M, 2.68M and 2.62M records/s. The log's own timestamps give millisecond resolution and are a better instrument than the `system usage: ... elapsed:` field, which prints 0.00 s for anything under 10 ms.

---

## 3. The per-page LSN comparison

Every block reference in every replayed record passes through `XLogReadBufferForRedoExtended` (xlogutils.c L376). It returns one of four values from `XLogRedoAction` (xlogutils.h L69-L76) and, for the two interesting ones, it is a single comparison that decides.

- **`lsn` is `record->EndRecPtr`** (L381) — the LSN *after* the record, not its start. That is the same value `PageSetLSN` stamps into a page when the record is applied, which is what makes the comparison a straight equality test on re-application.
- Two `elog(PANIC)`s guard the contract before any page is touched: a block marked `BKPBLOCK_WILL_INIT` must be requested in an `RBM_ZERO_*` mode, and a block requested in an `RBM_ZERO_*` mode must be marked `WILL_INIT`. Both directions are a PANIC, not an error — this is an invariant between the insert path and the redo routine, and lesson 21 left `BKPBLOCK_WILL_INIT` open as exactly this question.
- **The image branch** (L410): `XLogRecBlockImageApply` is true only when an image is present *and* `BKPIMAGE_APPLY` is set. Then the buffer is read `RBM_ZERO_AND_LOCK`, `RestoreBlockImage` overwrites it wholesale, `PageSetLSN(page, lsn)` is applied unless the page is new, the buffer is marked dirty, and the function returns `BLK_RESTORED` (L444). The comment above the function says why this wins even over a newer-looking page: *"We assume that the XLOG data must be good because it has passed a CRC check, while the database page might not be."*
- **The comparison branch**: read the buffer in the caller's mode, take the exclusive or cleanup lock, then

```c
if (lsn <= PageGetLSN(BufferGetPage(*buf)))
    return BLK_DONE;        /* xlogutils.c L458-L459 */
else
    return BLK_NEEDS_REDO;  /* L461 */
```

  …and if the buffer is invalid (the page is beyond end-of-file, or all zeroes, in `RBM_NORMAL`), `BLK_NOTFOUND` (L464) after `log_invalid_page` (L105) has recorded it in a hash table that `XLogCheckInvalidPages` (L248) walks at the end of recovery: a page still missing then is a PANIC, because the WAL should have contained the drop or truncation that explains it.

The `<=` rather than `<` is not cosmetic, and E2 measures how much of the work it saves.

A redo routine's side of the contract is three lines. `generic_redo` (generic_xlog.c L479-L525) is the whole pattern with nothing else in it: `action = XLogReadBufferForRedo(...)`, then `if (action == BLK_NEEDS_REDO)` apply the delta, `PageSetLSN(page, lsn)`, `MarkBufferDirty`. `BLK_RESTORED` and `BLK_DONE` are both handled by **doing nothing** — in the first case the page is already the final image, in the second it already contains this change.

```mermaid
flowchart TB
  CALL["redo routine calls XLogReadBufferForRedoExtended<br/>xlogutils.c L376; lsn = record->EndRecPtr (L381)"]
  TAG{"XLogRecGetBlockTagExtended<br/>found block_id?"}
  WI{"BKPBLOCK_WILL_INIT xor RBM_ZERO_* mode?"}
  APPLY{"XLogRecBlockImageApply (L410)<br/>i.e. image present AND BKPIMAGE_APPLY set"}
  REST["XLogReadBufferExtended RBM_ZERO_AND_LOCK<br/>RestoreBlockImage; PageSetLSN(page, lsn); MarkBufferDirty"]
  READ["XLogReadBufferExtended(mode); take exclusive or cleanup lock"]
  VALID{"BufferIsValid?"}
  LSNQ{"lsn &le; PageGetLSN(page)? (L458)"}
  R1(["BLK_RESTORED (L444)<br/>400 refs in E2"])
  R2(["BLK_DONE (L459)<br/>600 refs in E2, 400 of them by equality"])
  R3(["BLK_NEEDS_REDO (L461)<br/>400 refs in E2"])
  R4(["BLK_NOTFOUND (L464)<br/>log_invalid_page; XLogCheckInvalidPages at end"])
  CALL --> TAG
  TAG -->|no| PANIC1["elog(PANIC) bogus block_id"]
  TAG -->|yes| WI
  WI -->|"mismatch either way"| PANIC2["elog(PANIC)<br/>WILL_INIT must be zeroed, and vice versa"]
  WI -->|"consistent"| APPLY
  APPLY -->|yes| REST --> R1
  APPLY -->|no| READ --> VALID
  VALID -->|no| R4
  VALID -->|yes| LSNQ
  LSNQ -->|yes| R2
  LSNQ -->|no| R3
  R1 --> IGN["redo routine does nothing further"]
  R2 --> IGN
  R3 --> DOIT["apply the delta; PageSetLSN(page, lsn); MarkBufferDirty<br/>e.g. generic_redo, generic_xlog.c L479-L525"]
```

### E2 — a designed 200/200 split, predicted from the on-disk page LSNs at crash time

The branch taken is not instrumented anywhere, so the experiment computes it instead: capture every block reference's `end_lsn` before the crash, read every page's `pd_lsn` out of the data file while the server is down, and apply the function above by hand. The construction, on a 400-page table with one target row per page (`fillfactor=70`, so every update is HOT and no row leaves its page):

1. `CHECKPOINT`, establishing `RedoRecPtr`.
2. **R1** — update all 400 target rows. First touch after the checkpoint, so **all 400 references carry an applied image**: 2,340,800 bytes, 5,852 bytes each.
3. **R2A** — update the 200 rows on pages 0-199. 600 references, **0 images**: 200 `Heap/HOT_UPDATE` on the low pages plus 400 `Heap2/PRUNE` across all 400 pages, because `heap_page_prune_opt` reaches each page ahead of the scan (lesson 24's surprise, reproduced).
4. **Force the pages to disk without a checkpoint** by prewarming a 16,471-page table through `shared_buffers` (16,384 buffers) four times.
5. **R2B** — update the 200 rows on pages 200-399. 400 references, **0 images**: 200 `HOT_UPDATE` on the high pages, 200 `PRUNE` on the low ones.
6. `kill -9`, copy the data file, parse all 400 `pd_lsn` values, restart.

The result, over all 1,400 block references in `[R1_START, R2B_END]`:

| pages | record | action | refs | decided by |
|---|---|---|---|---|
| 0-399 | R1 `HOT_UPDATE` | `BLK_RESTORED` | 400 | `BKPIMAGE_APPLY` |
| 0-199 | R2A `PRUNE` | `BLK_DONE` | 200 | `lsn < PageGetLSN` |
| 0-199 | R2A `HOT_UPDATE` | `BLK_DONE` | 200 | **`lsn == PageGetLSN`** |
| 200-399 | R2A `PRUNE` | `BLK_DONE` | 200 | **`lsn == PageGetLSN`** |
| 0-199 | R2B `PRUNE` | `BLK_NEEDS_REDO` | 200 | `lsn > PageGetLSN` |
| 200-399 | R2B `HOT_UPDATE` | `BLK_NEEDS_REDO` | 200 | `lsn > PageGetLSN` |
| | | **total** | **1,400** | 400 / 600 / 400 |

**400 of the 600 `BLK_DONE` references are decided by equality**, not by strict less-than — because the page on disk was last written by exactly that record, so its `pd_lsn` *is* the record's `EndRecPtr`. With `<` instead of `<=`, redo would re-apply 400 of 1,400 references in this one small experiment: harmless, because every redo routine is idempotent, but 29% of the block work for nothing. That is the entire practical content of the `=` in `<=`.

After recovery the table held 200 `'d'` rows and 200 `'e'` rows — the R2A and R2B values — so the 600 skipped references really were already on the page and the 400 applied ones really were not.

Two side findings from step 4, both about who writes a dirty page when no checkpoint is due:

- **An idle cluster never cleans.** After R2A, with all 400 pages dirty, a 20-second idle wait moved `pg_stat_bgwriter.buffers_clean` by exactly **0**. `BgBufferSync` is driven by the clock sweep's recent allocation rate; with no allocations there is no work, and a dirty page can sit in memory indefinitely.
- **Under the prewarm storm the bgwriter did all of it and the backends none.** `usagecount` for the 400 pages went 5 → 3 → 1 → evicted over four passes, and across the whole storm `buffers_backend` did not move from 34,273 while `buffers_clean` rose by 574. The bgwriter cleaned every dirty victim before the sweep reached it, which is precisely its job description and the first time this log has seen it demonstrated.

---

## 4. Consistency checking, and where redo stops

### `wal_consistency_checking`: an image that is deliberately not applied

The insert path and the redo path share one bit. In `XLogRecordAssemble`, `if (wal_consistency_checking[rmid]) info |= XLR_CHECK_CONSISTENCY` (xloginsert.c L567-L568), and then **`include_image = needs_backup || (info & XLR_CHECK_CONSISTENCY) != 0`** (L634) — while `bimg.bimg_info |= BKPIMAGE_APPLY` is set **only** `if (needs_backup)` (L708), where `needs_backup = (page_lsn <= RedoRecPtr)` (L607) is the ordinary first-touch test from lesson 22.

So a consistency-check record carries a full page image that `XLogRecBlockImageApply` rejects. §3's comparison branch runs normally, and then `verifyBackupPageConsistency` (xlogrecovery.c L2428) does the comparison the image was included for:

- skip records with no block refs; skip any block where `XLogRecBlockImageApply` is true, *"as that would result in comparing the full page stored in the record with itself"*;
- read the replayed page with `RBM_NORMAL_NO_LOG` and `memcpy` it to `replay_image_masked`;
- **skip if `PageGetLSN(replay_image_masked) > record->EndRecPtr`** (L2492) — the same LSN logic again, with the comment *"This can happen if recovery is restarted"*, which is E4's scenario;
- `RestoreBlockImage` into `primary_image_masked`, apply `rmgr.rm_mask` to **both** images if the rmgr has one, and `memcmp` 8,192 bytes. A mismatch is `elog(FATAL, "inconsistent page found, rel %u/%u/%u, forknum %u, blkno %u")` (L2524).

The masking is what makes the comparison possible at all, and it is sparse: **9 distinct `rm_mask` callbacks across 10 of the 22 resource managers** (`heap_mask` serves both `RM_HEAP_ID` and `RM_HEAP2_ID`; then `btree_mask`, `hash_mask`, `gin_mask`, `gist_mask`, `seq_mask`, `spg_mask`, `brin_mask`, `generic_mask`). The other twelve — XLOG, Transaction, Storage, CLOG, Database, Tablespace, MultiXact, RelMap, Standby, CommitTs, ReplOrigin, LogicalMessage — pass `NULL` and have their pages compared raw, which is sound only because they do not carry hint bits or other legitimately divergent state.

### E3 — what the check costs, in WAL and in redo

The same statement twice (`insert into … select g, repeat('z',60) from generate_series(1,20000)`), once with `set wal_consistency_checking='all'` in the same `-c` as the DML (it is `PGC_SUSET`, so no reload is needed — but a `SET` in its own `-c` is lost, trap 32). Each arm got its own checkpoint, its own `kill -9` and its own recovery.

| | arm A, off | arm B, `'all'` | ratio |
|---|---|---|---|
| records replayed | 40,177 | 40,182 | 1.00 |
| `sum(record_length)` | 3,878,863 | **177,877,411** | **45.9x** |
| block refs with an image | 29 | 40,195 | |
| …of those, `BKPIMAGE_APPLY` | 29 | **30** | |
| …image present, not applied | 0 | **40,165** | |
| redo wall clock (log timestamps) | **15 ms** | **116 ms** | **7.7x** |
| per record | 0.37 µs | 2.89 µs | |

No `inconsistent page found` fired, so all 40,165 masked comparisons passed. The marginal cost of one check — `RestoreBlockImage`, two `heap_mask` calls and an 8 KB `memcmp` — is **(116 − 15) ms / 40,165 = 2.5 µs**. `pg_walinspect` exposes the deciding flag directly: `block_fpi_info` came back as exactly three variants, `{}`, `{HAS_HOLE}` and `{HAS_HOLE,APPLY}`, and the presence of `APPLY` is the whole difference between `BLK_RESTORED` and a comparison. **`pg_stat_wal.wal_fpi` does not make that distinction** — it counted 40,196 for arm B — so on any cluster with consistency checking enabled `wal_fpi` stops meaning "full-page writes" and starts meaning "images of both kinds".

### E5 — redo stops at the first header it cannot validate, and that is the durability boundary

`ReadRecord` returning `NULL` is the only exit crash recovery takes, and `ValidXLogRecordHeader` (xlogreader.c L1142) decides it. Two tails, two different reasons, both produced deliberately:

| tail written at the flush LSN | log line | redo done at |
|---|---|---|
| 12,707,616 zero bytes from `0/3E3E18E0` | `invalid record length at 0/3E3E18E0: expected at least 24, got 0` (L1149) | `0/3E3E18B8` |
| 4,096 random non-zero bytes at `0/3E62F188` | `record with incorrect prev-link C2F4DC0B/7AA34FE0 at 0/3E62F188` (L1170) | `0/3E62F160` |

The zero case is what a real crash looks like: the length field in an unwritten region is 0, which fails the `SizeOfXLogRecord` = 24 test. **Random garbage does not reach the CRC check** at L1224 — the **`xl_prev` back-link** is tested first, and a 64-bit pointer that must equal the previous record's start LSN is a far cheaper filter than a checksum over the payload. The CRC's job is torn or bit-flipped records whose header still chains correctly.

And the consequence, which is the point of the experiment. In the zeroed run, **20,000 rows that had been committed and acknowledged were gone after recovery** — `batch1=20000, batch2=0` — while the cluster logged `database system is ready to accept connections` and reported nothing else. Destroying the WAL after a commit record destroys the commit, silently, because the WAL *is* the durability record; the heap pages for batch 2 were still in memory at `kill -9` time and were never written. This is the inverse of the per-page LSN comparison: redo will skip a change that is already on the page, and it will lose a change that is only in a WAL record it cannot read.

### Inherited debt: lesson 24's per-tablespace min-heap

Lesson 24 left `BufferSync`'s `num_spaces` path reasoned about but not exercised, because a single-tablespace cluster takes the `num_spaces == 1` shortcut. Discharged here: a second tablespace on `/var/tmp/pgts2` plus a table in each gave **three** tablespaces with dirty buffers at checkpoint time — `1663`/`pg_default` with 11,091, `65536`/`pg25_ts2` with 3,531, and `1664`/`pg_global` with 1 — and a single `CHECKPOINT` wrote 14,524 buffers (88.6%) with `sync files=30`. So the binary heap really did run with three entries and the `progress_slice = num_to_scan / ts.num_to_scan` values were 1.31, 4.11 and 14,524. **The round-robin interleaving itself is still not observable from userspace**: nothing exposes the order in which buffers were written, and the only visible consequence is that one checkpoint pass covered all three tablespaces. Calling the slice arithmetic "verified" would be overstating it; the path is exercised and the inputs are exact.

---

## Hands-On

All of this runs on a stock cluster in a few minutes. Pin the WAL first — without it the end-of-recovery checkpoint recycles the evidence.

```bash
# 0. keep the WAL you are about to replay (PGC_SIGHUP; reset it afterwards)
psql -c "alter system set wal_keep_size='4GB'" -c "select pg_reload_conf()"   # separate -c each!

# 1. a known redo point, then a measurable amount of work
psql -c "checkpoint"
psql -At -c "select 'redo='||redo_lsn||' ckptrec='||checkpoint_lsn||
            ' gap='||(checkpoint_lsn-redo_lsn) from pg_control_checkpoint()"
psql -c "create table t(id int primary key, pad text)" \
     -c "insert into t select g, repeat('x',60) from generate_series(1,400000) g"

# 2. crash it, and look at pg_control BEFORE restarting
pkill -9 -u postgres postgres
pg_controldata -D /var/lib/postgresql/16/main | grep -E 'cluster state|REDO location|Minimum recovery'

# 3. kill -9 leaves zombies holding the socket lock; clear both or the restart fails
rm -f /var/run/postgresql/.s.PGSQL.5432.lock /var/run/postgresql/.s.PGSQL.5432 \
      /var/lib/postgresql/16/main/postmaster.pid
pg_ctlcluster 16 main start

# 4. the four numbers that matter, from the log
grep -E 'not properly shut down|redo starts at|invalid record|redo done at|checkpoint complete' \
     /var/log/postgresql/postgresql-16-main.log | tail -5

# 5. the exact replayed set (use the two LSNs the log printed)
psql -At -c "select count(*), sum(record_length), count(*) filter (where fpi_length>0)
             from pg_get_wal_records_info('<redo starts at>','<redo done at>')"
psql -At -c "select count(*) filter (where 'APPLY'=any(block_fpi_info)) as restored,
                    count(*) as refs,
                    count(distinct relfilenode||'/'||relblocknumber) as blocks
             from pg_get_wal_block_info('<redo starts at>','<redo done at>',false)"
```

**What to look for.** (a) `redo starts at` equals `checkPointCopy.redo`, *not* `Latest checkpoint location` — the gap is the 56-byte floor on an idle cluster. (b) `Minimum recovery ending location: 0/0` before *and* after recovery: crash recovery writes no progress marker, which is why E4's interrupted recovery started over. (c) `redo done at` is the **start** LSN of the last good record, while the `invalid record length` line names the LSN *after* it; the difference is that record's padded length. (d) `buffers` in the end-of-recovery `checkpoint complete` line should match the distinct-block count from step 5 to within a handful.

Then the two variants that make the branches visible:

- **`BLK_DONE` by construction.** `CHECKPOINT`, update a set of pages (round 1 carries the images), update them again (round 2 carries none), force them to disk *without* a checkpoint by prewarming a relation larger than `shared_buffers` **four times** — watch `usagecount` fall 5 → 3 → 1 → gone in `pg_buffercache` — then update a disjoint half, `kill -9`, and parse `pd_lsn` from the data file with `struct.unpack_from('<II', page, 0)`. Every reference whose `end_lsn <= pd_lsn` is a reference redo will skip, and you can count them before restarting.
- **The cost of the check.** Run the same insert twice, the second time as `psql -c "set wal_consistency_checking='all'; insert …"` — one `-c`, not two — and compare `sum(record_length)` and the millisecond gap between `redo starts at` and `redo done at`. Expect roughly 46x the WAL and 8x the redo time for identical logical work.

## Where This Breaks Down

- **Redo is single-threaded, and that is a hard ceiling.** One startup process, one `rm_redo` call at a time. At 2.5M records/s it is fast on a resident working set, but `recovery_prefetch` (default `try`) only hides read latency; it does not add apply parallelism. A crash with a working set much larger than `shared_buffers` turns the loop into a synchronous read-modify-write per block and the measured rate here is meaningless for that case.
- **No progress is recorded, so recovery time is unbounded in the pathological case.** `minRecoveryPoint` stays `0/0`; a crash at 95% of redo costs the full replay again. The only lever is checkpoint frequency, and lesson 24 showed what buying shorter recovery with more frequent checkpoints costs: the full-page-image cliff at 31.8x.
- **The LSN comparison is only as good as the page LSN**, and hint bits do not bump it. With `data_checksums` off and `wal_log_hints` off — this cluster's defaults, and Debian's — a page can be written to disk with hint-bit changes and an unchanged `pd_lsn`. That is safe for redo (the comparison errs toward re-applying) but it means `pd_lsn` is not a complete description of what is on the page.
- **`wal_consistency_checking` cannot be left on.** 46x the WAL volume moves every downstream constant: checkpoint frequency via `max_wal_size`, archive volume, replication bandwidth, and redo time. It is a diagnostic for a reproducible corruption, not a safety net.
- **A silently truncated WAL tail is indistinguishable from a clean crash**, from the log's point of view. E5 lost 20,000 committed rows and the cluster reported `ready to accept connections`. Nothing in `pg_control` or the log says "I stopped earlier than your last commit", because nothing knows where your last commit was.
- **The sync phase of recovery remains unmeasured here**, as it was in lesson 24: `fsync` on this container costs 25-35 µs, so every `sync=` figure is 0.001 s. All recovery timings above are CPU and page-cache timings on a 2 vCPU / 8 GB host.

## Further Study

- [Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal.html) — the user-facing chapter; `wal_consistency_checking` is documented under developer options rather than WAL.
- [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/README) — the in-tree design document; its "Write-Ahead Log Coding" section states the idempotency requirement the four `XLogRedoAction` values exist to serve.
- [How Aurora DSQL handles snapshots](https://marc-bowes.com/dsql-snapshots.html) — today's Daily Diff deep dive, and the architectural inverse of this lesson: journal compaction per key in S3 rather than replay per page into a buffer pool. See [the digest](daily-diff.md).

## Next Steps

1. **Lesson 26 inherits the only field crash recovery never touches.** `minRecoveryPoint` is `0/0` throughout; on a standby it is the whole safety mechanism, and `CheckRecoveryConsistency`'s early return at L2152 becomes live code. Build the second cluster lesson 23 and lesson 24 both deferred to it.
2. **Measure redo with a working set larger than `shared_buffers`.** Every rate here (2.47M / 2.68M / 2.62M records/s) is a resident-page number. The interesting curve is where it falls off, and `recovery_prefetch = off` vs `try` should only matter past that point.
3. **`XLogCheckInvalidPages` and `BLK_NOTFOUND` are still unexercised.** Producing one needs a relation dropped or truncated after the records that reference it; the natural harness is `DROP TABLE` inside the redo window, and the payoff is seeing the hash table in `log_invalid_page` actually fill.
4. **`XLogSaveBufferForHint` is still unreachable on this cluster** (checksums and `wal_log_hints` both off), as lesson 22 noted. It needs a second cluster built with `initdb --data-checksums`, which would also make torn-page *detection* testable rather than just torn-page repair.

## Sources

Files read at the pinned upstream commit `c0534eb02de050ac1035ad7b3ad7c3f02980f153` (REL_16_16) and blob-compared against the local 16.16 tree and `7d3e000c5961a544302072058a1184e9a588837b` (REL_16_15); one clause each says what was read.

| file | what was read |
|---|---|
| [xlogutils.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlogutils.c) | `XLogReadBufferForRedoExtended` and the four actions, L376-L465, plus `log_invalid_page` and `XLogCheckInvalidPages` |
| [xlogrecovery.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlogrecovery.c) | `InitWalRecovery`, the apply loop, `ApplyWalRecord`'s eight steps, `CheckRecoveryConsistency` and `verifyBackupPageConsistency` |
| [xlogutils.h](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/xlogutils.h) | the `XLogRedoAction` enum and its four comments, L69-L76 |
| [xloginsert.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xloginsert.c) | how `XLR_CHECK_CONSISTENCY` adds an image without `BKPIMAGE_APPLY`, L567, L607, L634, L708 |
| [xlogreader.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlogreader.c) | `ValidXLogRecordHeader`'s length, rmgr-id, prev-link and CRC tests, and `RestoreBlockImage` |
| [generic_xlog.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/generic_xlog.c) | `generic_redo` as the minimal redo routine, L479-L525 |
| [xlog.c](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlog.c) | `StartupXLOG`'s state switch and the end-of-recovery checkpoint request |
| `src/include/access/rmgrlist.h` (local tree, blob `463bcb67`) | the `mask` column of all 22 `PG_RMGR` rows; no permalink taken this run |

Documentation and instruments: [WAL configuration](https://www.postgresql.org/docs/current/wal-configuration.html), [`pg_walinspect`](https://www.postgresql.org/docs/current/pgwalinspect.html).

### Provenance

| file | blob @ 16.16 | blob @ 16.15 | line numbers vs the running 16.15 binary |
|---|---|---|---|
| `xlogutils.c` | `2352dcd6` | `2352dcd6` | **exact — byte-identical at both tags** |
| `xlogutils.h` | `d0545248` | `d0545248` | **exact — byte-identical at both tags** |
| `xloginsert.c` | `258cbd70` | `258cbd70` | **exact — byte-identical at both tags** |
| `generic_xlog.c` | `6e747bf1` | `6e747bf1` | **exact — byte-identical at both tags** |
| `rmgrlist.h` | `463bcb67` | `463bcb67` | exact (lesson 21's cross-tag check; local tree equals 16.16) |
| `xlogrecovery.c` | `2bc615a6` | `512abcc6` | **differs — 3 hunks.** 16.15 = 16.16 **−6** from L328, **−7** from L2137, **−33** from L4482 |
| `xlogreader.c` | `452fdc06` | `6db8dc00` | **differs — 12 hunks.** 16.15 = 16.16 **−3** from L174, **−2** from L1613 |
| `xlog.c` | `a3aa997b` | `d9a2ce5e` | differs; lesson 24's band table applies (L5069-L5169 → **+4**, L5447 → **+5**, L5933 → **+6**) |

The 16.15 copies of `xlogrecovery.c` (152,979 bytes) and `xlogreader.c` (62,771 bytes) were fetched at the tag, prefix-stripped, hashed to `512abcc6` and `6db8dc00` exactly, and `diff -u`'d locally; eight band-mapped lines were spot-checked line-for-line against the recovered files and all eight landed. **The band offset is the per-hunk absolute value `(o+ol)−(n+nl)`, assigned and not accumulated** — accumulating it gave −13 where the truth is −7 and the spot checks caught it. None of Debian's 14 patches touches any file cited here.

## Takeaways

- **One enum decides whether recovery happens**: `ControlFile->state != DB_SHUTDOWNED`. Finding WAL has nothing to do with it.
- **Redo starts at `checkPointCopy.redo`, not at the checkpoint record**, and backs up to re-read the record sitting there. The gap was 56 bytes idle here, 25 MB under load in lesson 24.
- **The whole per-page decision is `lsn <= PageGetLSN(page)` with `lsn = record->EndRecPtr`.** Equality is the common case, not an edge case: 400 of E2's 1,400 block references were skipped on equality alone.
- **A full-page image with `BKPIMAGE_APPLY` unset is a consistency check, not a repair.** Same bytes in the record, opposite meaning in redo — 46x the WAL and 8x the redo time when it is turned on for everything.
- **Crash recovery records no progress at all.** `minRecoveryPoint` stays `0/0`, so an interrupted recovery replays from the same checkpoint, and the only thing that makes that safe is that every redo routine is idempotent.
- **Redo stops at the first header that fails validation, and the back-link catches garbage before the CRC does.** Whatever was committed past that point is gone, and nothing in the log will say so.
- **986,485 records, 94,758,576 bytes, 0.40 s, 0 bytes unaccounted.** Recovery on a resident working set is a CPU-bound single-threaded parse-and-apply loop at ~2.5M records/s; it only becomes an I/O problem when the pages it needs are not in memory.
