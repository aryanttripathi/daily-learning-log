<!--
entry-meta
date: 2026-12-13
type: lesson
track: PostgreSQL
lesson: 26
category: Database Internals
title: Streaming replication: walsender, walreceiver, and physical replication slots
slug: postgres-streaming-replication-walsender-walreceiver-slots
-->

# Streaming replication: walsender, walreceiver, and physical replication slots

**2026-12-13 · PostgreSQL Track · Lesson 26 of 35**

## Where This Fits

- **Lesson 25** owns crash recovery: the `ControlFile->state` test that decides recovery happens, the do-while apply loop, `ApplyWalRecord`'s eight steps, and `XLogReadBufferForRedoExtended`'s `lsn <= PageGetLSN(page)` comparison. It also recorded a gap it could not close: `minRecoveryPoint` is `0/0` through all of crash recovery, so step 8 — `CheckRecoveryConsistency` — returns immediately on every single record. ([lesson 25](../2026-12-12-postgres-crash-recovery-redo-loop-page-lsn/README.md))
- **This lesson** builds the second cluster and adds the half of recovery that lesson 25 could not reach: where the records come from when they are not already on disk. A standby runs the *same* apply loop; only the record source and `minRecoveryPoint` differ. New here: the walsender/walreceiver process pair and their four-message protocol, the four LSNs and the three synchronous-replication queues they feed, the physical slot as the one object that pins WAL on the primary, and `WaitForWALToBecomeAvailable`'s source state machine.
- **It discharges three inherited items**: lesson 23's `remote_write`/`on`/`remote_apply` levels and `SyncRepWaitForLSN`'s queues (E3), lesson 25's `minRecoveryPoint` no-op (E2), and lesson 22's `XLogSaveBufferForHint` — the cluster was rebuilt with data checksums on, which makes hint-bit writes WAL-logged for the rest of the track.
- **It sets up lesson 27**, logical decoding: the same slot machinery, the same walsender, but `XLogSendLogical` instead of `XLogSendPhysical` and a `confirmed_flush_lsn` instead of a `restart_lsn`.

---

## Provenance

The source tree is Ubuntu `postgresql-16` **16.16-0ubuntu0.24.04.1**; the running cluster is still the **16.15** build (`16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`), and `apt-cache policy` reports Installed 16.15 / Candidate 16.16 after `apt-get update`. Every cited file was blob-compared against the local tree and against **both** upstream tags — REL_16_16 `c0534eb0` and REL_16_15 `7d3e000c`.

| File | blob (local = 16.16) | 16.15 | 16.16 line → 16.15 line |
|---|---|---|---|
| `replication/walsender.c` | `37b45d8d` | `fcf22b7c` | **differs**, 6 hunks: +0 to L346, **−3** from 347, **−6** from 871, **−8** from 1377, **−11** from 1776, **−10** from 1909, **−50** from 3526 |
| `replication/walreceiver.c` | `c95f0e88` | `2da915aa` | **differs**, 2 hunks: +0 to L203, **−1** from 204, **−9** from 480 |
| `replication/slot.c` | `47769c1d` | `2034722f` | **differs**, 1 hunk: +0 to L639, **−8** from 640 |
| `replication/walreceiverfuncs.c` | `e116e4a3` | `e116e4a3` | equal at both tags |
| `replication/syncrep.c` | `2455841d` | `2455841d` | equal at both tags |
| `replication/slotfuncs.c` | `612bdd99` | `612bdd99` | equal at both tags |
| `replication/README` | `8fcd78da` | `8fcd78da` | equal at both tags |
| `include/replication/{walsender,walsender_private,walreceiver,slot,syncrep}.h` | `9df7e50f` `48e1bd1a` `62067468` `96e9181a` `0aec4cb1` | same | all five equal at both tags |
| `transam/xlogrecovery.c` | `2bc615a6` | `512abcc6` | differs; lesson 25's band table gives **16.15 = 16.16 − 7** for everything between L2137 and L4482, which covers both lines cited here |
| `transam/xlog.c` | `a3aa997b` | — | differs; lesson 24's entry carries its ten-band map. **The three `xlog.c` line numbers below are 16.16's and are not translated here.** |

The three band tables were built the way the playbook prescribes — fetch the file at the older tag, hash it against the tag listing's blob SHA, `diff -u`, read the `@@` headers, offset **assigned** not accumulated — and all **nineteen** spot checks across every band landed on the identical line. Recovered sizes: walsender.c 118,038 B / 4,018 lines, walreceiver.c 49,443 B / 1,602, slot.c 63,087 B / 2,189.

Citations in the body are bare `file L123` at **16.16** numbering; the permalinks are in Sources, one per file.

### The two commits that separate the tags matter, and one of them is a bug in the binary under your hands

`list_commits` on `walsender.c` at each tag pins the set to exactly two: `078110c0` (2026-10-14, clears the static `xlogreader`/`logical_decoding_ctx` after a replication command — the +11/−1 hunks) and **`2ac618d7` (2026-11-03, "Fix lost wakeups in physical WAL senders")**, a +40/−0 single hunk at L3479 that is the entire 16.16-only block inside `WalSndWait`.

The race is exactly the one §1 describes. `XLogSendPhysical` reads `GetFlushRecPtr(NULL)` at L2937, finds nothing past `sentPtr`, sets `WalSndCaughtUp = true` and returns (L3000-L3004). `WalSndLoop` then calls `WalSndWait`, which joins the flush condition variable's waitlist at L3483. **Between those two points the walsender is not on the waitlist**, so a `ConditionVariableBroadcast` issued in that window — by any backend reaching `WalSndWakeupProcessRequests` in `XLogFlush` (`xlog.c` L2649) — reaches nobody. The sender then sleeps for `WalSndComputeSleeptime` = `wal_sender_timeout / 2` = **30 s**, or until the socket becomes readable, which on a quiet system means the standby's next periodic `'r'` message at `wal_receiver_status_interval` = **10 s**. The commit message's "commits stalled for about ten seconds" is that `min(30 s, 10 s)`.

16.16 fixes it by re-reading the flush position *after* joining the waitlist (L3490-L3521) and returning to the send loop if WAL appeared, with the cascading case also checking `!RecoveryInProgress() || sendTimeLine != flushTLI` because promotion need not advance the flush pointer. **This 16.15 binary has the bug.** E3b went looking for it in 6,250 isolated synchronous commits and did not reproduce it; that is a negative result about this container, not about the bug.

---

## 1. The pair: two processes, one `COPY` stream, four message types

### Birth

`src/backend/replication/README` states the IPC in two paragraphs worth keeping: the walreceiver is a *postmaster* subprocess, so the startup process cannot fork it. The startup process fills `WalRcvData->conninfo`, `->slotname` and `->receiveStart` and signals the postmaster to launch it (`RequestXLogStreaming`, walreceiverfuncs.c L246). On the other side the walsender is an ordinary backend that marks itself in the PMSignal array so the postmaster can treat it like `pgarch` at shutdown — terminated at `PM_SHUTDOWN_2`, *after* the shutdown checkpoint, precisely so the standby receives that checkpoint before the primary dies.

### The sender's loop

`WalSndLoop` (walsender.c L2520) is a `for(;;)` with a fixed order per cycle: `ResetLatch` → `CHECK_FOR_INTERRUPTS` → config reload (which re-runs `SyncRepInitConfig`) → `ProcessRepliesIfAny` → `send_data()` **only if the output buffer is empty** → `pq_flush_if_writable` → catchup-to-streaming state change → `WalSndCheckTimeOut` → `WalSndKeepaliveIfNecessary` → sleep. Two details that matter:

- **If `pq_is_send_pending()`, `send_data` is skipped and `WalSndCaughtUp` is forced false** (L2568-L2571). A backed-up socket makes the sender report itself as lagging even when it has sent everything the primary has.
- The sleep is only entered when caught up *or* output is pending (L2622-L2624), and `WalSndComputeSleeptime` (L2449) is not a constant: it is `wal_sender_timeout/2` from the last reply if no ping is outstanding, otherwise the full timeout, with a hard floor of 10 s when `wal_sender_timeout = 0`.

`XLogSendPhysical` (L2834) decides the send ceiling in three branches — `sendTimeLineValidUpto` for a historic timeline, `GetStandbyFlushRecPtr` for a cascading sender, and `GetFlushRecPtr(NULL)` for a primary (L2937). The comment at L2930-L2936 gives the reason the ceiling is the *flush* pointer and not the insert pointer, and it is a durability argument, not a performance one: *"it's unsafe to send WAL that is not securely down to disk on the primary: if the primary subsequently crashes and restarts, standbys must not have applied any WAL that got lost on the primary."*

The slice is then cut at L3017-L3038:

```c
startptr = sentPtr;
endptr = startptr;
endptr += MAX_SEND_SIZE;            /* #define MAX_SEND_SIZE (XLOG_BLCKSZ * 16) -> 131072 */
if (SendRqstPtr <= endptr) {        /* caught up: send exactly what is flushed */
    endptr = SendRqstPtr;
    WalSndCaughtUp = true;          /* ... unless the timeline is historic */
} else {
    endptr -= (endptr % XLOG_BLCKSZ);   /* behind: round DOWN to a WAL page */
    WalSndCaughtUp = false;
}
```

The rounding is not an optimisation. L3011-L3015: *"Walreceiver relies on the fact that we never split a WAL record across two messages."* A WAL page boundary is always safe because a long record is already split there into continuation records.

### The four messages

Everything travels inside one `COPY` stream. The payloads are built by hand with `pq_sendbyte`/`pq_sendint64`, so the sizes are exact:

| Dir | Type | Built at | Bytes | Fields |
|---|---|---|---|---|
| → standby | `'w'` XLogData | walsender.c L3044-L3048, L3106 | 25 + *n* | `dataStart`, `walEnd`, `sendTime`, then up to 128 kB of WAL |
| → standby | `'k'` keepalive | L3832 | 18 | `walEnd` (or `sentPtr`), `sendTime`, `requestReply` |
| → primary | `'r'` status update | walreceiver.c L1222-L1227 | 34 | `write`, `flush`, `apply`, `replyTime`, `requestReply` |
| → primary | `'h'` HS feedback | L1250 | 25 | `sendTime`, `xmin`, `xmin_epoch`, `catalog_xmin`, `catalog_xmin_epoch` |

`'w'` is wrapped in a `'d'` CopyData frame by `pq_putmessage_noblock`, and the send timestamp is memcpy'd into the already-built buffer at offset `1 + 8 + 8` (L3103) *after* the WAL has been read, "so that it is taken as late as possible."

The sender dispatches replies on one byte: `ProcessStandbyMessage` (L2070) switches `'r'` → `ProcessStandbyReplyMessage`, `'h'` → `ProcessStandbyHSFeedbackMessage`, anything else → `proc_exit(0)` after a protocol-violation COMMERROR. There is no third client message type.

### The receiver's loop

`WalReceiverMain`'s inner `for(;;)` (walreceiver.c L526) drains the socket in a nested loop that keeps calling `walrcv_receive` until it returns 0, processing each message as it arrives (L567-L595). Then, **in this order**:

1. `XLogWalRcvSendReply(false, false)` at L598 — reports progress *before* the fsync.
2. `XLogWalRcvFlush(false, tli)` at L605.

`XLogWalRcvFlush` (L1074) is the hinge of the whole standby side, and it is eleven lines of real work:

```c
if (LogstreamResult.Flush < LogstreamResult.Write) {
    issue_xlog_fsync(recvFile, recvSegNo, tli);      /* ONE fsync per receive batch */
    LogstreamResult.Flush = LogstreamResult.Write;
    SpinLockAcquire(&walrcv->mutex);
    if (walrcv->flushedUpto < LogstreamResult.Flush) {
        walrcv->latestChunkStart = walrcv->flushedUpto;
        walrcv->flushedUpto = LogstreamResult.Flush;
        walrcv->receivedTLI = tli;
    }
    SpinLockRelease(&walrcv->mutex);
    WakeupRecovery();                                 /* startup process */
    if (AllowCascadeReplication()) WalSndWakeup(true, false);
    ...
    if (!dying) { XLogWalRcvSendReply(false, false); XLogWalRcvSendHSFeedback(false); }
}
```

So the standby fsyncs **once per receive batch, not once per commit** — the commit-rate decoupling that makes `synchronous_commit = on` affordable at all — and the *first* reply of each cycle carries a new `write` with the *old* `flush`. That ordering is why `remote_write` is cheaper than `on` by a measurable margin and not merely by definition (E3).

`XLogWalRcvSendReply` (L1181) will not send at all if nothing changed and the reply deadline has not arrived (L1207-L1211), and the deadline comes from one of four independent wakeup timers (`WalRcvComputeNextWakeup`, L1398): `TERMINATE` at `wal_receiver_timeout`, `PING` at half of it, `REPLY` and `HSFEEDBACK` at `wal_receiver_status_interval` seconds — the last two set to `TIMESTAMP_INFINITY` when the corresponding GUC is 0 or, for feedback, when `hot_standby_feedback` is off. The nap is `Min` over all four (L612-L619).

### The wakeup chain, and why it is a condition variable

`WalSndWakeup(physical, logical)` (L3430) does not walk the walsender array. It broadcasts on one of two shared-memory condition variables — `WalSndCtl->wal_flush_cv` for physical senders, `wal_replay_cv` for logical ones (initialised at L3409-L3410) — because, as the comment at L3470-L3473 says, the alternative is "a spinlock acquisition and release for every iteration, just to wake up only the waiting walsenders." The senders never call `ConditionVariableSleep`; they only *prepare* to sleep, so the broadcast's `SetLatch` pops them out of `WaitEventSetWait`, which they need anyway for socket events.

Producers do not broadcast directly either. `WalSndWakeupRequest()` sets a plain `bool wake_wal_senders` (`walsender.h` L57-L58) and `WalSndWakeupProcessRequests` consumes it — called from `XLogFlush` (`xlog.c` L2649) and `XLogBackgroundFlush` (L2820), both with `(true, !RecoveryInProgress())`.

```mermaid
flowchart LR
  subgraph PRIM["primary"]
    BE["backend: XLogInsert, then XLogFlush"]
    CV(["WalSndCtl.wal_flush_cv"])
    WS["walsender: WalSndLoop + XLogSendPhysical"]
    SRQ["WalSndCtl.SyncRepQueue, 3 dlists"]
    SLOT[("ReplicationSlot standby1: restart_lsn")]
  end
  subgraph STBY["standby"]
    WR["walreceiver: WalReceiverMain"]
    PGW[("standby pg_wal segment")]
    WRD["WalRcv.flushedUpto"]
    SU["startup process: the lesson-25 apply loop"]
  end
  BE -- "WalSndWakeupRequest, then WalSndWakeupProcessRequests" --> CV
  CV -- "ConditionVariableBroadcast calls SetLatch" --> WS
  WS -- "'d' frame wrapping 'w': 25-byte header plus up to 131072 bytes" --> WR
  WS -. "'k' keepalive at wal_sender_timeout/2" .-> WR
  WR -- "XLogWalRcvWrite, then one issue_xlog_fsync per batch" --> PGW
  WR -- "sets flushedUpto under a spinlock, WakeupRecovery" --> WRD
  WRD --> SU
  WR -- "'r' write, flush, apply, replyTime" --> WS
  WR -. "'h' xmin and catalog_xmin, only if hot_standby_feedback" .-> WS
  SU -. "WalRcvForceReply, for remote_apply" .-> WR
  WS -- "SyncRepReleaseWaiters" --> SRQ
  SRQ -- "SetLatch on the waiting proc" --> BE
  WS -- "PhysicalConfirmReceivedLocation(flushPtr)" --> SLOT
```

### E1 — what the pair actually looks like, and the 128 kB quantum

A standby built with `pg_basebackup -h /var/run/postgresql -D .../standby -S standby1 -X stream -R` on port 5433, against the 5432 primary. Three processes appear and their titles carry the state:

```
postgres: 16/main:    walsender postgres [local] streaming 0/3047CE8
postgres: 16/standby: walreceiver streaming 0/3047CE8
postgres: 16/standby: startup recovering 000000010000000000000003
```

4,000 samples of `pg_stat_replication` taken in a tight PL/pgSQL loop during a 2.5 M-row `INSERT` caught **87 distinct `sent_lsn` values**. Every one of them is **8192-byte aligned (87/87)**, and every one of the 86 increments between them is an exact multiple of **131,072** — `MAX_SEND_SIZE`:

| increment | × | = messages |
|---|---|---|
| 131,072 | 26 | 1 |
| 262,144 | 56 | 2 |
| 393,216 | 1 | 3 |
| 524,288 | 2 | 4 |
| 1,441,792 | 1 | 11 |

The sampler is slower than the sender, so it sees batches of messages — but it never once saw a partial one. Then at idle, six single-row inserts 350 ms apart:

```
0/14F730E8  mod 8192 = 4328   sent = flush
0/14F73150  mod 8192 = 4432   sent = flush   (+104 bytes)
0/14F731B8  mod 8192 = 4536   sent = flush   (+104 bytes)
```

**Caught up, `sent_lsn` is byte-exact and unaligned; behind, it is 8 kB-aligned and 128 kB-quantised.** That is the `if (SendRqstPtr <= endptr)` branch and the `endptr -= (endptr % XLOG_BLCKSZ)` branch, observable from a client with no instrumentation.

Over the same 4,000 samples, the median gaps were `sent − write` = **0**, `write − flush` = **0**, and `flush − replay` = **24,547,920 bytes (23.4 MB)**, p95 27.7 MB. On a loopback socket with a 2-vCPU host, **the standby's redo is the bottleneck and the network is not**: the two upstream gaps had medians of exactly zero while the replay gap sat at 23.4 MB, even though lesson 25 clocked that same loop at 225 MB/s — the startup process is now competing with a walreceiver and an fsync for two cores. The `LagTracker` columns settled at write 46.8 ms / flush 47.0 ms / replay 74.9 ms — computed by `LagTrackerRead` (L3951) against an 8,192-entry ring (`LAG_TRACKER_BUFFER_SIZE`, L211) that `XLogSendPhysical` feeds one sample per cycle at L2964.

---

## 2. The four LSNs, and the three queues they feed

### Who produces each one

| Column | Set by | At |
|---|---|---|
| `sent_lsn` | the walsender, from its own `sentPtr` | after `pq_putmessage_noblock`, L3108-L3116 |
| `write_lsn` | `LogstreamResult.Write` on the standby | `XLogWalRcvWrite` returned, walreceiver.c L991 |
| `flush_lsn` | `LogstreamResult.Flush` | `issue_xlog_fsync` returned, L1082-L1084 |
| `replay_lsn` | `GetXLogReplayRecPtr(NULL)` | read fresh in `XLogWalRcvSendReply`, L1219 |

Only the first is the primary's own knowledge. The other three arrive in the `'r'` message and are copied into shared memory under one spinlock by `ProcessStandbyReplyMessage` (walsender.c L2214-L2225). The comment at L1198-L1205 explains why `applyPtr` is read only when something else changed or 10 s have passed — it needs a spinlock while write and flush do not — and says plainly that this makes apply "appear, from the primary's point of view, to lag slightly," on idle systems only.

### What `synchronous_commit` actually waits on

`SyncRepWaitForLSN` (syncrep.c L149) is called on every commit, so it is built to leave fast: the first test (L179-L182) is an unlocked read of `WalSndCtl->sync_standbys_status`, returning immediately when `SYNC_STANDBY_INIT` is set without `SYNC_STANDBY_DEFINED`. Then the level becomes an index:

```c
if (commit) mode = SyncRepWaitMode;                            /* 0, 1 or 2 */
else        mode = Min(SyncRepWaitMode, SYNC_REP_WAIT_FLUSH);  /* non-commit: capped at flush */
```

with `SYNC_REP_WAIT_WRITE = 0`, `_FLUSH = 1`, `_APPLY = 2`, `NUM_SYNC_REP_WAIT_MODE = 3` (`syncrep.h` L23-L27). `remote_write`, `on` and `remote_apply` are *literally* array subscripts into `WalSndCtl->lsn[]` and `WalSndCtl->SyncRepQueue[]`. A waiter sets `MyProc->waitLSN`, flips `syncRepState` to `SYNC_REP_WAITING`, inserts itself into the one queue for its mode (L251-L253) — asserting the queue stays LSN-ordered — and then latch-waits, trusting that once the walsender writes `SYNC_REP_WAIT_COMPLETE` it never writes again (L279-L287).

Release happens inside `ProcessStandbyReplyMessage`: `SyncRepReleaseWaiters()` at L2229, guarded by `if (!am_cascading_walsender)`. `SyncRepGetSyncRecPtr` (L587) picks the released positions by method — `SyncRepGetOldestSyncRecPtr` for `SYNC_REP_PRIORITY` (`FIRST n (...)`), `SyncRepGetNthLatestSyncRecPtr` for quorum (`ANY n (...)`) (L641-L651). **`ANY 1 (a, b)` therefore releases on whichever of the two reported first; `FIRST 1 (a, b)` releases on the oldest position among the candidates.** Keep that distinction — the Daily Diff digest turns on it.

```mermaid
flowchart TB
  SLOT["slot.restart_lsn: the only field that pins WAL on the primary"]
  subgraph PR["produced on the primary"]
    S1["sentPtr, after pq_putmessage_noblock"]
  end
  subgraph SB["produced on the standby"]
    W1["LogstreamResult.Write: XLogWalRcvWrite returned"]
    F1["LogstreamResult.Flush: issue_xlog_fsync returned"]
    A1["GetXLogReplayRecPtr: the apply loop got there"]
  end
  subgraph RM["carried back in one 34-byte 'r' message"]
    R1["walsnd.write"]
    R2["walsnd.flush"]
    R3["walsnd.apply"]
  end
  subgraph SR["consumed by SyncRepWaitForLSN"]
    Q0["SyncRepQueue 0 = SYNC_REP_WAIT_WRITE = remote_write"]
    Q1["SyncRepQueue 1 = SYNC_REP_WAIT_FLUSH = on"]
    Q2["SyncRepQueue 2 = SYNC_REP_WAIT_APPLY = remote_apply"]
  end
  S1 --> W1
  W1 --> F1
  F1 --> A1
  W1 --> R1
  F1 --> R2
  A1 --> R3
  R1 --> Q0
  R2 --> Q1
  R3 --> Q2
  R2 -- "PhysicalConfirmReceivedLocation, walsender.c L2234-L2239" --> SLOT
```

### E3 — the five levels, priced

2,000 single-row commits per level, one session, `synchronous_standby_names = '*'` (`sync_state = sync`, priority 1), latencies accumulated in a `numeric[]` inside a procedure that `COMMIT`s per iteration and writes the array out at the end with `synchronous_commit = off`:

| level | mean µs | p50 | p95 | p99 | max | marginal cost over the level above |
|---|---|---|---|---|---|---|
| `off` | **16.4** | 16 | 18 | 30 | 1,107 | — |
| `local` | **87.7** | 73 | 116 | 250 | 11,865 | **+71.3 µs** — the primary's own `fsync` |
| `remote_write` | **121.9** | 117 | 176 | 238 | 1,002 | **+34.2 µs** — wire round trip + standby `write()` |
| `on` | **219.2** | 193 | 328 | 654 | 2,684 | **+97.3 µs** — the standby's `fsync` |
| `remote_apply` | **242.8** | 232 | 345 | 443 | 1,151 | **+23.6 µs** — redo + `WalRcvForceReply` |

The shape is the code. `remote_write` costs a third of what `on` costs *above* it because the reply at walreceiver.c L598 goes out before the `issue_xlog_fsync` at L1082 — the standby's write position crosses the wire one loop iteration earlier than its flush position, always. And `remote_apply` is nearly free on top of `on` here (+23.6 µs, 11%) because the record is already in the standby's buffers; it is the *cheapest* of the four increments, which is the opposite of the usual intuition about it.

### E3b — the lost wakeup, hunted and not found

6,250 further `synchronous_commit = on` commits, isolated by `pg_sleep` gaps so each one would have to wake a sleeping walsender:

| gap | n | mean µs | p50 | p99.9 | max | > 1 s | > 5 s |
|---|---|---|---|---|---|---|---|
| 0.5 ms | 1,500 | 463.5 | 444 | 1,593 | 2,241 | 0 | 0 |
| 1 ms | 1,500 | 536.4 | 506 | 2,351 | 4,300 | 0 | 0 |
| 2 ms | 1,500 | 537.1 | 510 | 2,325 | 2,799 | 0 | 0 |
| 5 ms | 1,500 | 725.9 | 670 | 3,575 | 5,256 | 0 | 0 |
| 200 ms | 250 | 1,022.1 | 987 | 2,446 | 2,652 | 0 | 0 |

**Zero stalls.** The window between `GetFlushRecPtr` and `ConditionVariablePrepareToSleep` is a few instructions wide and nothing in this harness lands a flush inside it. The honest statement: the 16.15 binary contains the race, the fix is `2ac618d7`, and this run could not provoke it in 6,250 attempts.

The table does contain an unlooked-for result, though. **Synchronous commit latency gets steadily *worse* as the system gets quieter**: p50 rises from 193 µs back-to-back (E3) to 444 µs at a 0.5 ms gap to **987 µs at a 200 ms gap — 5.1×**. The marginal cost of a synchronous commit on an idle primary is not the network and not the `fsync`; it is waking two sleeping processes and getting them scheduled on a 2-vCPU box. Any "synchronous replication costs *X* µs" figure measured under load understates the cost of the one commit that arrives at 3 a.m. by about 5×.

---

## 3. The physical slot: the one object that pins WAL

A physical slot is not a position in the stream. It is a **floor under WAL deletion**, and three functions are the whole mechanism.

**Creation.** `ReplicationSlotReserveWal` (slot.c L1242) takes `ReplicationSlotAllocationLock` in `LW_EXCLUSIVE` specifically to serialise against `CreateCheckPoint`'s call to `XLogGetReplicationSlotMinimumLSN` (comment, L1255-L1265), then:

```c
if (SlotIsPhysical(slot))        restart_lsn = GetRedoRecPtr();      /* L1284 */
else if (RecoveryInProgress())   restart_lsn = GetXLogReplayRecPtr(NULL);
else                             restart_lsn = GetXLogInsertRecPtr();
```

So a fresh physical slot starts at **the last checkpoint's REDO pointer**, not at the current LSN — "where a base backup has to start replay at" (L1280-L1281). Observed directly: `pg_create_physical_replication_slot('standby1', true, false)` returned `restart_lsn = 0/14EF418` while `pg_current_wal_insert_lsn()` read `0/14EF490` — **120 bytes behind, deliberately**.

**Advance.** One call site, one pointer. `ProcessStandbyReplyMessage` L2234-L2239 passes **`flushPtr`** to `PhysicalConfirmReceivedLocation` (L2101). Not `writePtr`, not `applyPtr`. Measured: after the 2.5 M-row load, `restart_lsn` and `flush_lsn` were the same value to the byte (`0/14F73048`) while `replay_lsn` trailed by 23 MB. **A standby that receives and fsyncs but never replays still releases WAL on the primary.**

**Enforcement.** `ReplicationSlotsComputeRequiredLSN` (L960) scans all `max_replication_slots` entries, skips `in_use == false` and `invalidated != RS_INVAL_NONE`, takes the minimum `restart_lsn` and hands it to `XLogSetReplicationSlotMinimumLSN`. `KeepLogSeg` (`xlog.c` L7562) then turns that into a segment floor, and the cap is applied there:

```c
keep = slotsMinReqLSN;
if (keep != InvalidXLogRecPtr && keep < recptr) {
    XLByteToSeg(keep, segno, wal_segment_size);
    if (max_slot_wal_keep_size_mb >= 0) {
        slot_keep_segs = ConvertToXSegs(max_slot_wal_keep_size_mb, wal_segment_size);
        if (currSegNo - segno > slot_keep_segs) segno = currSegNo - slot_keep_segs;  /* the cap bites */
    }
}
if (wal_keep_size_mb > 0) { ... }   /* a floor applied after, never before */
```

`GetWALAvailability` (`xlog.c` L7476) reports which side of the lines a slot sits on, and its four states are three comparisons against three different segment numbers: `oldestSlotSeg` (from `KeepLogSeg`), `oldestSegMaxWalSize` = `currSeg − (max_wal_size_segs + 1)`, and `oldestSeg` = `XLogGetLastRemovedSegno() + 1`.

| `wal_status` | condition |
|---|---|
| `reserved` | `targetSeg >= oldestSlotSeg` **and** `>= oldestSegMaxWalSize` — inside `max_wal_size` |
| `extended` | `>= oldestSlotSeg` but below `max_wal_size` — kept only because the slot asks |
| `unreserved` | below `oldestSlotSeg` but `>= oldestSeg` — no longer reserved, not yet deleted |
| `lost` | below `oldestSeg` — gone |

### E5 — walking all four states

Standby stopped, so `restart_lsn` froze at `0/5F7E6330` and `active` went false.

| step | config | `wal_status` | `safe_wal_size` | segments in `pg_wal` |
|---|---|---|---|---|
| 0 | `max_wal_size=1GB`, `max_slot_wal_keep_size=-1` | `reserved` | `(null)` | 25 |
| 1 | `max_wal_size=64MB`, +700 k rows, 2 × `CHECKPOINT` | **`extended`** | `(null)` | **10** |
| 2 | `max_slot_wal_keep_size=128MB` | **`unreserved`** | **−4,865,704** | 10 |
| 3 | `max_slot_wal_keep_size=32MB` | `unreserved` | **−105,529,000** | 10 |
| 4 | `CHECKPOINT` | **`lost`** | `(null)`, `restart_lsn` NULL | **4** |

Three things worth keeping:

- **Step 1 is the slot doing its job against `max_wal_size`.** `max_wal_size = 64 MB` would allow about five segments; the slot held **ten**, from segment `0x5F` to the current `0x68`, and `wal_status` says `extended` to name exactly that overrun. The default `max_slot_wal_keep_size = -1` means *no bound at all* — a disconnected standby will fill the disk, and nothing but this column warns you.
- **`safe_wal_size` goes negative**, by −4.9 MB and then −105.5 MB. It is not clamped at zero: it is "how much WAL you can still write before this slot is unsafe", and a negative value means the slot is already past the cap and is living only until the next checkpoint. Note that 128 MB = 8 segments did *not* give `extended`, because the slot was already 9 segments behind — the cap bit immediately.
- **The checkpointer invalidates, and it says so with a number.** Step 4's primary log:

  ```
  LOG:  invalidating obsolete replication slot "standby1"
  DETAIL:  The slot's restart_lsn 0/5F7E6330 exceeds the limit by 109157584 bytes.
  HINT:  You might need to increase max_slot_wal_keep_size.
  LOG:  checkpoint complete: wrote 0 buffers (0.0%); 0 WAL file(s) added, 6 removed, 3 recycled; ...
  ```

  `InvalidatePossiblyObsoleteSlot` (slot.c L1387) runs from `InvalidateObsoleteReplicationSlots` (L1604) inside the checkpoint, sets `restart_lsn` to invalid, and the same checkpoint then deletes the six segments the slot had been holding.

Bringing the standby back afterwards is not a recoverable situation:

```
LOG:  started streaming WAL from primary at 0/5F000000 on timeline 1
FATAL: could not receive data from WAL stream: ERROR:  requested WAL segment 00000001000000000000005F has already been removed
LOG:  waiting for WAL to become available at 0/5F002000
```

and that pair repeats every **5.006 s** — `wal_retrieve_retry_interval = 5000 ms` — indefinitely. A `lost` slot means a fresh base backup; there is no resync path.

---

## 4. Where a standby's WAL comes from

`XLogPageRead` (xlogrecovery.c L3265) is the page-read callback the apply loop of lesson 25 runs on, and when the page is not available it calls `WaitForWALToBecomeAvailable(targetPagePtr + reqLen, ...)` at L3318 — note that the LSN handed down is the **end** of the wanted page, not its start. `WaitForWALToBecomeAvailable` (L3509) is a five-state machine documented in its own header comment (L3518-L3542): archive-or-`pg_wal`, check promotion, stream, rescan timelines, sleep, loop. Failure to read from the current source is what advances it.

Two mechanisms inside it decide what the standby actually fetches:

- **Reading from a file is whole-segment granular.** The archive/`pg_wal` branch (L3726-L3753) calls `XLogFileReadAnyTLI` and returns `XLREAD_SUCCESS` the moment the *file* opens. Whether the records inside it are valid is not its problem — that failure surfaces later, in the reader, as an invalid record, and only then does `lastSourceFailed` advance the state machine.
- **Streaming is segment-aligned on purpose.** The stream branch passes `ptr = RecPtr` (L3814), or `RedoStartLSN` when fetching the initial checkpoint (L3807-L3810), and `RequestXLogStreaming` immediately throws away the offset (walreceiverfuncs.c L260-L261):

  ```c
  if (XLogSegmentOffset(recptr, wal_segment_size) != 0)
      recptr -= XLogSegmentOffset(recptr, wal_segment_size);
  ```

  The comment gives the reason: a segment with no records in its first half "might cause trouble later on if the segment is e.g archived."

```mermaid
flowchart TB
  A["XLOG_FROM_ARCHIVE: restore_command, else pg_wal (XLogFileReadAnyTLI)"]
  CHK{"promotion requested?"}
  P["XLOG_FROM_PG_WAL: pg_wal only"]
  ST["XLOG_FROM_STREAM: RequestXLogStreaming(tli, RecPtr)"]
  TR["recptr &minus;= XLogSegmentOffset(recptr, 16 MB)"]
  HD{"RecPtr &lt; flushedUpto, and receiveTLI = curFileTLI?"}
  OK(["XLREAD_SUCCESS: hand the page to the reader"])
  RS["XLogShutdownWalRcv, rescanLatestTimeLine, sleep wal_retrieve_retry_interval"]
  A -- "file opened" --> OK
  A -- "no file: lastSourceFailed" --> CHK
  CHK -- "yes" --> P
  CHK -- "no" --> ST
  P -- "file opened" --> OK
  P -- "no file" --> ST
  ST --> TR
  TR --> HD
  HD -- "yes" --> OK
  HD -- "no: walreceiver dead, behind, or wrong timeline" --> RS
  RS --> A
```

### E2 — one controlled restart, four mechanisms visible

The standby was stopped cleanly with `pg_ctl -m fast` at replay position `0/14F73328`, 46 MB of WAL was generated on the primary, and it was restarted with `log_min_messages = debug2`.

**`pg_controldata` after the clean stop:**

```
Database cluster state:               shut down in recovery
Latest checkpoint's REDO location:    0/304D558
Minimum recovery ending location:     0/14F73328
```

**`minRecoveryPoint` is `0/14F73328` — the exact replay position.** This is the discharge of lesson 25's open item. In crash recovery that field is `0/0`, `CheckRecoveryConsistency` returns at xlogrecovery.c L2152 on every record, and there is nothing to resume from. On a standby it is the live safety mechanism, written and advanced by the restartpoint machinery, and the restart log shows it being used:

```
03:42:38.196  LOG:  redo starts at 0/304D558
03:42:39.095  LOG:  consistent recovery state reached at 0/14F73328
03:42:39.095  LOG:  invalid record length at 0/14F73328: expected at least 24, got 0
03:42:39.095  DEBUG: switched WAL source from archive to stream after failure
03:42:39.095  LOG:  database system is ready to accept read-only connections
03:42:39.100  LOG:  started streaming WAL from primary at 0/14000000 on timeline 1
```

Four results, in order:

1. **Redo restarts at the last restartpoint's REDO location, not at the replay point.** `0/304D558` → `0/14F73328` is **301,096,400 bytes (287.2 MB)** of WAL re-applied, in **899 ms** (log timestamps, per playbook trap 40). The standby's own restartpoint cadence, not the replay position, sets that cost.
2. **Consistency is reached at exactly `minRecoveryPoint`**, and read-only connections are accepted in the same millisecond. Before that instant, the standby's pages are a mixture of a base backup and partially-applied WAL and no query may see them.
3. **The invalid-record line is lesson 25's zeroed-tail signature**, here benign: the local segment holds valid WAL exactly up to the flush point and zeros after it, which is how the standby discovers where its own disk copy ends. Note the ordering — consistency first, *then* the end-of-local-WAL failure.
4. **The streaming request is `0/14000000`, not `0/14F73328`.** The segment-offset truncation threw away **16,200,488 bytes (15.45 MB)** that were already on the standby's disk and re-fetched them over the wire. The reconnect cost is therefore `wal_segment_size − 1` bytes in the worst case and ~8 MB on average, per reconnect, independent of how long the standby was down. The same truncation showed again in E5 (`0/5F000000` requested for a need at `0/5F7E6330`), and the companion line `waiting for WAL to become available at 0/5F002000` confirms the `targetPagePtr + reqLen` arithmetic: `0/5F002000 − 0/5F000000 = 8192`.

### E4 — proving the standby is byte-identical, and what it costs

Lesson 25 established that `include_image = needs_backup || XLR_CHECK_CONSISTENCY` (xloginsert.c L634) while `BKPIMAGE_APPLY` is set only `if (needs_backup)` — so a `wal_consistency_checking` image is shipped but never applied; it is only compared. On a standby that comparison is the only existing proof that its pages match the primary's.

Two arms of the identical statement (`UPDATE ... WHERE id % 4 = 0` over 200,000 rows, `synchronous_commit = local`), timed from the start of the statement until the standby's `replay_lsn` passed the primary's flush LSN, run twice so a steady state with identical record counts could be compared:

| arm | records | `wal_bytes` | `wal_fpi` | wall to both-caught-up |
|---|---|---|---|---|
| `wal_consistency_checking = ''` | 58,164 | 33,423,323 | 4,082 | **0.177 s** |
| `wal_consistency_checking = 'all'` | 58,165 | 383,496,612 | 58,164 | **1.061 s** |
| ratio | — | **11.47×** | **14.25×** | **5.99×** |

No inconsistency was reported; the only `FATAL` in the standby's log over the whole run was the walreceiver termination from the deliberate `pg_ctl stop` in E2. So **54,082 masked page comparisons passed**, and the extra 0.884 s over 54,082 images is **16.3 µs per masked comparison end-to-end**. Lesson 25 measured **2.5 µs** for the same comparison in local crash recovery: proving a *standby* byte-identical costs **6.5×** more per page than proving a local redo is, because the image has to be written, flushed, pushed through the socket, written and fsynced again, and only then compared.

Two by-products:

- **`pg_stat_wal.wal_fpi` is 14.25× inflated and 93% of it is fiction**: 58,164 counted images, 4,082 of them real. That is lesson 25's second missing-counter gap, reproduced on the replicated path.
- The record count jumped from **50,001 to 58,164** between the first round and the second, and stayed there. The extra ~8,163 records are `Heap2/PRUNE`: round one updates clean pages, round two has to prune first. That is lesson 24's surprise — *which statement pays depends on which code path reaches the page first* — reproducing itself unprompted on a table with `fillfactor = 70`.

### E4b — `hot_standby_feedback` is one GUC on the wrong machine that stops `VACUUM` on the right one

`XLogWalRcvSendHSFeedback` (walreceiver.c L1250) sends the `'h'` message; `ProcessStandbyHSFeedbackMessage` (walsender.c L2325) consumes it and `PhysicalReplicationSlotNewXmin` (L2245) writes the reported xmin into the slot. Both arms held a `REPEATABLE READ` snapshot open on the standby for 26 s while the primary deleted 20,000 of 200,000 rows and vacuumed:

| | slot `xmin` on the primary | `VACUUM` removable cutoff | removed | dead-but-not-removable | index scans |
|---|---|---|---|---|---|
| `hot_standby_feedback = off` | `(null)` | 17027 | **20,000** | 0 | **1** (4,082 pages) |
| `hot_standby_feedback = on` | **17029** | 17029 | **0** | **20,000** | **0** |

With feedback on, the standby's snapshot pinned the primary's removable cutoff and `VACUUM` did literally nothing — no pages scanned, no index scan at all. Note that the slot's `xmin` was already `17029` *before* the holder transaction opened: an idle standby reports its own horizon every `wal_receiver_status_interval`, so the pin is permanent, not per-query.

The standby's query survived in both arms. With feedback **off** that was luck inside a budget: `max_standby_streaming_delay = 30000` ms grants a 30 s grace before a conflicting query is cancelled, and the holder ran for 26 s. The hazard is real and this run did not demonstrate it — a 31 s query would have been killed.

---

## Hands-On

Build the pair and watch the 128 kB quantum appear and disappear. On a Debian/Ubuntu box with a `16 main` cluster:

```bash
# 1. a physical slot, then a standby on 5433
sudo -u postgres psql -c "select * from pg_create_physical_replication_slot('standby1', true, false)"
sudo -u postgres psql -c "select pg_current_wal_insert_lsn()"     # restart_lsn is BEHIND this
sudo -u postgres /usr/lib/postgresql/16/bin/pg_basebackup \
     -h /var/run/postgresql -p 5432 -D /var/lib/postgresql/16/standby -S standby1 -X stream -R -P
# Debian keeps postgresql.conf and pg_hba.conf in /etc and pg_basebackup does not copy them, so
# write a minimal postgresql.conf into the new data directory (port 5433, unix_socket_directories,
# hot_standby = on) and copy pg_hba.conf beside it, owned by postgres, before starting:
sudo -u postgres /usr/lib/postgresql/16/bin/pg_ctl -D /var/lib/postgresql/16/standby -l /tmp/sb.log start

# 2. the three processes and their state in the title
ps -eo cmd | grep -E 'walsender|walreceiver|startup'

# 3. sample sent_lsn under load and check the alignment
sudo -u postgres psql -c "create table big(id int, pad text)"
sudo -u postgres psql -c "insert into big select g, repeat('x',60) from generate_series(1,2500000) g" &
sudo -u postgres psql -At -c "do \$\$ declare r record; begin for i in 1..4000 loop
  select sent_lsn, flush_lsn, replay_lsn into r from pg_stat_replication limit 1;
  raise notice '%|%|%', r.sent_lsn, r.flush_lsn, r.replay_lsn; end loop; end \$\$;" 2>&1 \
  | sed -n 's/^NOTICE:  //p' > /tmp/samples.txt
wait
```

**What to look for.** Convert the distinct `sent_lsn` values to integers and take differences. Under load every value is a multiple of 8192 and every *difference* is a multiple of 131,072 — that is `MAX_SEND_SIZE` and the `endptr -= (endptr % XLOG_BLCKSZ)` rounding, visible without a debugger. Then stop the writer, do one `insert ... values(1,'tick')`, and read `sent_lsn` again: it is now the exact flush LSN, almost never 8 kB-aligned, because the other branch of `if (SendRqstPtr <= endptr)` fired. Watch `flush_lsn − replay_lsn` during the load for the real lag — on a 2-core box it is tens of megabytes while `sent − write` stays at zero.

Two more that each take one command:

```bash
# the slot is a floor under WAL deletion: stop the standby and watch pg_wal grow
sudo -u postgres /usr/lib/postgresql/16/bin/pg_ctl -D /var/lib/postgresql/16/standby -m fast stop
sudo -u postgres psql -c "alter system set max_wal_size='64MB'" -c "select pg_reload_conf()"
sudo -u postgres psql -c "insert into big select g, repeat('w',60) from generate_series(1,700000) g" \
                    -c "checkpoint"
sudo -u postgres psql -x -c "select slot_name, wal_status, safe_wal_size, restart_lsn from pg_replication_slots"
ls /var/lib/postgresql/16/main/pg_wal | grep -c '^0000'
```

Expect `wal_status = extended` with far more segments than `max_wal_size` allows. Then set `max_slot_wal_keep_size` below the slot's lag and `CHECKPOINT`: `safe_wal_size` goes **negative**, the status becomes `unreserved`, and the next checkpoint logs `invalidating obsolete replication slot` with the exact byte overshoot and flips it to `lost`. Restart the standby to see the `requested WAL segment ... has already been removed` loop at 5 s intervals — the point at which only a new base backup helps. (Reset both GUCs and drop the slot afterwards.)

Finally, stop the standby cleanly and run `pg_controldata -D .../standby | grep -i 'minimum recovery'`. It prints the exact replay position; the same line on a `kill -9`'d cluster (lesson 25's E4) reads `0/0`, and that one difference is the whole of `CheckRecoveryConsistency`.

---

## Where This Breaks Down

- **The slot's default is unbounded.** `max_slot_wal_keep_size = -1` means a single disconnected standby, or a forgotten slot, retains WAL until the filesystem fills. There is no self-defence; `wal_status` and `safe_wal_size` are the only warning and nothing polls them for you. Setting the cap converts a disk-full outage into a *lost slot*, which costs a full base backup. Both failures are bad; you have to choose which one in advance.
- **`restart_lsn` advances on flush, not on apply.** A standby pinned on a long recovery conflict can keep releasing WAL while falling arbitrarily far behind in replay. `flush_lsn − replay_lsn` (23 MB median here) is invisible to WAL retention, so "the slot is keeping up" and "the standby is usable" are different claims.
- **Reconnect throws away up to a segment.** Every walreceiver restart re-streams the whole current segment from its start — 15.45 MB in E2. On a flapping link with 16 MB segments, that is ~8 MB of wasted bandwidth per flap, and the one knob that changes it is `--wal-segsize` at `initdb` time.
- **Synchronous replication is a *liveness* coupling, not just a latency cost.** `SyncRepWaitForLSN`'s loop at L272 has no timeout: with `synchronous_standby_names` set and no standby reporting, commits block. There is no `synchronous_commit_timeout`. And the 5.1× idle penalty in E3b means the published latency number is the best case.
- **`remote_apply` does not mean the standby's query will see your row.** It means the record was applied before the commit returned. A query already holding a snapshot on the standby will not see it, and a query starting after it may still be cancelled or delayed by `max_standby_streaming_delay`.
- **`hot_standby_feedback` moves a reporting problem into a bloat problem.** E4b's `VACUUM` removed 0 of 20,000 dead tuples because of one GUC on another machine, with no indication at the `VACUUM` site that a standby is responsible beyond the cutoff XID. `pg_replication_slots.xmin` is the only place the cause is visible.
- **The lost-wakeup race is in every 16.0-16.15 binary.** It was introduced with the condition-variable wakeups in `bc971f4025c` (v16) and fixed only in `2ac618d7`. If you run 16.x below 16.16 with `synchronous_commit = on`, occasional ~10 s commit stalls on an otherwise idle system have a known cause and a known fix, and no amount of tuning addresses it.
- **Everything measured here is loopback on two vCPUs.** `sent − write` of 0 and `write − flush` of 0 are statements about a Unix socket, not a network. The one figure that does generalise is the *ordering* of the five levels and the reason for it, which is in the code.

---

## Further Study

- [`src/backend/replication/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/README) — 76 lines; the only prose statement of the IPC and the `PM_SHUTDOWN_2` ordering.
- [Streaming Replication Protocol](https://www.postgresql.org/docs/16/protocol-replication.html) — the field-by-field definition of `'w'`, `'k'`, `'r'` and `'h'`, plus `IDENTIFY_SYSTEM`'s `xlogpos` (which the 16.16 walreceiver started using, see `5dbeb69b`).
- [`2ac618d7`, "Fix lost wakeups in physical WAL senders"](https://github.com/postgres/postgres/commit/2ac618d717a34b984ef34ccb3f9764daa34d086b) — a 40-line patch worth reading beside `WalSndWait` in 16.15.
- [`slotfuncs.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/slotfuncs.c) — `pg_replication_slots`' SQL surface, including where `safe_wal_size` is computed and why it can go negative.

## Next Steps

1. **Lesson 27, logical decoding.** Same slot array, same walsender, but `XLogSendLogical` and `WalSndWaitForWal` (L1586) instead of `XLogSendPhysical`, and `confirmed_flush_lsn` instead of `restart_lsn`. `ReplicationSlotReserveWal`'s logical branch (L1285-L1288, plus the `LogStandbySnapshot()` at L1310) is the handover point.
2. **Reproduce the lost wakeup properly.** The window needs a flush landing between `GetFlushRecPtr` and `ConditionVariablePrepareToSleep`. 6,250 timed commits did not find it; a GDB breakpoint on `WalSndWait` with a commit issued from a second session while stopped would prove it in one shot, and would also prove the 16.16 recheck closes it.
3. **Measure a cascading standby.** `am_cascading_walsender`, `GetStandbyFlushRecPtr` (L3267) and the `becameHistoric` path are the only branches of `XLogSendPhysical` this lesson did not exercise, and they are where the `2ac618d7` fix has its second half.
4. **Measure redo past the resident working set** — still open from lessons 25 and 26. Every redo rate in this log is a page-cache number, and `recovery_prefetch` only matters past that point.
5. **Promotion and timeline switching.** `pg_promote`, `.partial` segments, `tliSwitchPoint`, and whether a slot survives. Unassigned; a candidate for lesson 35 or a spare day.

## Sources

Read this run. GitHub permalinks are at REL_16_16 `c0534eb02de050ac1035ad7b3ad7c3f02980f153` and the blob SHAs behind them are in the Provenance table.

- [`src/backend/replication/walsender.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/walsender.c) — the send loop, the slice arithmetic, `WalSndWait`, the reply handlers, `LagTracker`.
- [`src/backend/replication/walreceiver.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/walreceiver.c) — the receive loop, the per-batch fsync, the reply, the four wakeup timers.
- [`src/backend/replication/walreceiverfuncs.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/walreceiverfuncs.c) — `RequestXLogStreaming` and the segment-offset truncation.
- [`src/backend/replication/slot.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/slot.c) — reservation, the required-LSN minimum, invalidation.
- [`src/backend/replication/syncrep.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/syncrep.c) — the wait, and the priority/quorum split.
- [`src/backend/replication/slotfuncs.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/slotfuncs.c) — the `pg_replication_slots` view.
- [`src/backend/replication/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/README) — walreceiver and walsender IPC.
- [`src/include/replication/syncrep.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/replication/syncrep.h) — the three wait modes as integers.
- [`src/include/replication/walreceiver.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/replication/walreceiver.h) — `WalRcvData` and the four wakeup reasons.
- [`src/include/replication/slot.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/replication/slot.h) — the persistent slot struct and the invalidation causes.
- [`src/include/replication/walsender.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/replication/walsender.h) — `WalSndWakeupRequest`/`WalSndWakeupProcessRequests`.
- [`src/include/replication/walsender_private.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/replication/walsender_private.h) — `WalSndCtlData`'s two condition variables and three queues.
- [`src/backend/access/transam/xlog.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlog.c) — `GetWALAvailability`, `KeepLogSeg`, the wakeup call sites.
- [`src/backend/access/transam/xlogrecovery.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlogrecovery.c) — `XLogPageRead` and `WaitForWALToBecomeAvailable`.
- [`2ac618d717a34b984ef34ccb3f9764daa34d086b`](https://github.com/postgres/postgres/commit/2ac618d717a34b984ef34ccb3f9764daa34d086b) — the lost-wakeup fix; not in this binary.
- [`078110c0075c3773ff4c2d84d3e8808f0748b1fd`](https://github.com/postgres/postgres/commit/078110c0075c3773ff4c2d84d3e8808f0748b1fd) — the other walsender commit between the tags.
- [PostgreSQL 16 docs — Streaming Replication Protocol](https://www.postgresql.org/docs/16/protocol-replication.html) — the four message layouts.

## Takeaways

- **A physical standby is lesson 25's apply loop with a different page source and a non-zero `minRecoveryPoint`.** Everything new is in front of the loop: how bytes arrive, and who is allowed to delete them.
- **`MAX_SEND_SIZE` is observable from SQL.** Behind, `sent_lsn` is 8 kB-aligned and advances in exact multiples of 131,072; caught up, it is the byte-exact flush LSN. 87/87 aligned values and 86/86 exact multiples in one load.
- **`remote_write`, `on` and `remote_apply` are array subscripts**, and their measured marginal costs track the code that produces each pointer: +34.2 µs for the reply that precedes the fsync, +97.3 µs for the standby fsync itself, +23.6 µs for redo. `remote_apply` was the *cheapest* of the four increments.
- **Synchronous commit is ~5× more expensive on an idle primary than under load** (987 µs vs 193 µs p50). The dominant cost is waking two sleeping processes, not the wire and not the disk.
- **Only `flushPtr` moves `restart_lsn`.** A standby that receives and fsyncs but never replays still frees WAL on the primary, and `flush_lsn − replay_lsn` is invisible to retention.
- **`max_slot_wal_keep_size = -1` is a disk-full waiting to happen, and capping it is a lost slot waiting to happen.** `safe_wal_size` goes negative to tell you which one you have chosen, and the checkpointer logs the overshoot in bytes when it invalidates.
- **Every reconnect re-streams from a segment boundary** — 15.45 MB of already-present WAL in E2 — because a half-empty archived segment is considered worse than the bandwidth.
- **54,082 masked page comparisons proved the standby byte-identical, at 16.3 µs each**: 6.5× the cost of the same comparison in local crash recovery, for 11.47× the WAL, and `pg_stat_wal.wal_fpi` becomes 93% fiction while it runs.
- **One GUC on the standby stops `VACUUM` on the primary dead.** `hot_standby_feedback = on` took a `VACUUM` from 20,000 tuples removed over 4,082 pages with one index scan, to zero of everything.
