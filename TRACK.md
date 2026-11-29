<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 12
resume-at: 13
paused-tracks: none
source-pin: Ubuntu source package postgresql-16 16.15-0ubuntu0.24.04.1, re-fetched and
  patch-checked per file on 2026-11-29 by the lesson 12 run. Lessons 07-12 all read this same
  release, which lesson 12 BYTE-VERIFIED equals upstream REL_16_15 =
  7d3e000c5961a544302072058a1184e9a588837b for the files it quoted (see NOTE BLOCK).
  Lessons 01-06 read upstream git trees: 01 @ddd468ca, 02 @3cde90ec, 03 @f2edf5dd,
  04 @f52d4051, 05 @126976a8, 06 @0019a1ec. RE-VERIFY THE PATCH SERIES AT EACH PART BOUNDARY:
  as of 2026-11-29 there are STILL 14 patches in debian/patches/series and the backend C files
  they touch are bufmgr.c, procsignal.c, postgres.c, pgstat_database.c, extension.c, dfmgr.c,
  guc_tables.c and llvmjit.c -- extract the +++/--- paths per file, never in bulk. THE PART III
  BOUNDARY VERIFICATION WAS DONE EARLY, BY LESSON 12 ON 2026-11-29, AND THE SERIES IS UNCHANGED
  FROM 2026-11-28. Lesson 13 opens Part III and need not re-do it, but should re-check at Part IV
  (lesson 20)
previous-track: JanusGraph, 28 lessons 2026-10-30 .. 2026-11-26, capstone 2026-11-27; PR-candidate
  registers live on at tracks/janusgraph-registers.md (1-64, FROZEN) and
  tracks/janusgraph-registers-2.md (65-83, next free 84) and are NOT part of this track
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 12 shipped 2026-11-29 and closed Part II; the next run takes lesson 13,
which opens Part III.**
The syllabus was written on 2026-10-19, the day the SQLite track's capstone shipped. The track was
paused on 2026-10-30 at Aryant's request so that JanusGraph could be the active subject; that track
ran 28 lessons and closed with its capstone on 2026-11-27, and **this file was restored from commit
`b15be247946f61b279b6fc0491fd9db5b8228b0b` (blob `334867d68ca1a206a738886ba23de59d1d8d38be`,
83,498 bytes) by that run, byte-for-byte verified before editing.** `tracks/postgresql.md` was
deleted in the same commit, as its own "How to resume" instructions required. Nothing in the
syllabus or the NOTE BLOCK below changed while the track was paused.

The order follows PostgreSQL's actual source layout rather than a textbook outline. It was built
from two pieces of primary evidence read on 2026-10-19: the chapter list of
[Part VII Internals](https://www.postgresql.org/docs/current/internals.html) in the official
documentation, and the set of in-tree design documents in `postgres/postgres@45fc51fc`, which is
where the project writes down how each module actually works:

```
src/backend/access/{brin,gin,gist,hash,nbtree,spgist,rmgrdesc}/README
src/backend/access/heap/README.HOT        src/backend/access/heap/README.tuplock
src/backend/access/transam/README         src/backend/access/transam/README.parallel
src/backend/executor/README               src/backend/optimizer/README
src/backend/replication/README            src/backend/storage/aio/README.md
src/backend/storage/buffer/README         src/backend/storage/freespace/README
src/backend/storage/lmgr/README           src/backend/storage/lmgr/README-SSI
src/backend/storage/lmgr/README.barrier   src/backend/storage/page/README
src/backend/storage/smgr/README           src/backend/utils/mmgr/README
src/backend/utils/{fmgr,mb,misc,resowner}/README
```

Those files are the backbone of this track; the documentation and `doxygen.postgresql.org` are the
supplement. The layering runs: on-disk format → shared-memory buffers and locks → MVCC →
isolation → WAL and recovery → access methods → planner and executor.

**Why PostgreSQL after SQLite.** The four tradeoffs the capstone identified — catalog placement,
writer concurrency, cost-model resolution, and the verification oracle — are each resolved the
*opposite* way here: a catalog of real tables, many concurrent writers with per-tuple visibility,
a floating-point cost model, and no `integrity_check` at all. Every lesson in this track should be
readable as the other answer to a question SQLite already answered.

## Notes For The Next Run — READ THIS FIRST

**The next item is lesson 13 — transaction identifiers: xid assignment, `pg_xact`, and the two
status bits per transaction.** It is the first unchecked item and nothing was skipped: lessons
01-10 shipped 2026-10-20 to 2026-10-29, the track was paused for 29 days, lesson 11 shipped
2026-11-28 and lesson 12 on 2026-11-29. All twelve are indexed in the root
[`README.md`](README.md). **Lesson 12 closed Part II. Lesson 13 opens Part III (MVCC and
transaction management), which is a seven-lesson run to lesson 19.**

**Lesson 12 handed lesson 13 a loaded field, and the NOTE BLOCK below says so in detail.** Four
things from it are operational:

- **`t_xmax` is now known to be a two-namespace field and lesson 13 owns the xid namespace.**
  Lesson 12 MEASURED `t_xmax = 8` meaning MultiXactId 8 while live xids were 777-779, with
  `HEAP_XMAX_IS_MULTI` (0x1000) as the sole discriminator. Lesson 13 must not re-teach the
  infomask bits or the multixact side; it owns xid *assignment* and `pg_xact`'s two status bits.
- **Lesson 12 did NOT touch `pg_xact`, hint bits, or `TransactionIdDidCommit`.** It used
  `TransactionIdIsInProgress` and `TransactionIdDidAbort` as black boxes (they appear in
  `DoesMultiXactIdConflict` at heapam.c:7727/7733) and said so. Those are lesson 13/15's.
- **Do not re-teach:** the four `LockTupleMode` values, `tupleLockExtraInfo[]`, `HEAP_LOCK_MASK`,
  `HEAP_KEYS_UPDATED`, `HEAP_XMAX_LOCK_ONLY`, `MultiXactStatus`, `LockTuple`/`XactLockTableWait`,
  or the `Lock|tuple` vs `Lock|transactionid` distinction. All six taken in full.
- **`pg_multixact` INTERNALS ARE STILL LESSON 17'S.** Lesson 12 established only *why* multixacts
  exist and measured what they cost (N(N+1)/2 - 1 member slots). The offsets/members SLRU layout,
  member flags and freezing are untouched.
- **Use the `pg13_*` prefix for every throwaway table.** Lessons 11 and 12 both held the
  convention. Keep it.

**Source provenance, and a NEW and BETTER verification method.** `apt-get source postgresql-16`
remains the route and the recipe is in the NOTE BLOCK. But lesson 12 found a cheaper and stronger
check than reading the patch series: **compute the git blob SHA of each local file
(`sha1("blob <len>NUL" + bytes)`) and compare it against upstream's, which
`mcp__github__get_file_contents` returns for free in a DIRECTORY listing** (`fields:["name","sha"]`
— no file content enters the context at all). Six files matched upstream `REL_16_15` =
`7d3e000c5961a544302072058a1184e9a588837b` exactly on 2026-11-29. Do this: it proves byte identity
rather than inferring it from a patch list, it costs two tool calls for a whole directory, and it
yields the permalinks the Sources section needs. The patch-series check is still worth running as a
cross-check. Part III's boundary verification was done early by lesson 12; next due at Part IV
(lesson 20).

**Entry size.** Lesson 12 shipped at **64 KB** with a 14 KB digest — the largest entry of the
track, and arguably 15 KB too long; lesson 11 was 46 KB. Aim at 45-50 KB.
The real constraint on a run is **output**, not input: every file pushed must be emitted in full as a tool argument, so large
pre-existing files (this one, the root `README.md`) should be edited **in place on local disk with
small scripted replacements**. The root `README.md` index is one row per line — **edit the row, do
not rebuild the table.** Lesson 11's run did exactly that and it works.

**Reading this file at all is a two-step job.** At ~100 KB, `get_file_contents` on `TRACK.md`
**exceeds the MCP tool-result token limit and fails**, saving the content to a local file instead.
**The exact recovery, confirmed on 2026-11-29:** the saved file is a 2-element JSON array; element
`[1]['text']` is itself a JSON string, and the content is at
`json.loads(d[1]['text'])['content'][1]['resource']['text']` — clean, with no `[Resource from
github at ...]` prefix to strip. (Element `[0]['text']` carries that prefix and is the fallback
lesson 11 used.) One `python3 -I -c` then `sed -n`. The root `README.md` (~54 KB) fails the same
way. **Budget two tool calls plus a script, not one call.**

**Daily Diff procedure — the 2026-11-27 rule held again on 2026-11-29 and the pool is no longer
empty.** The front page `https://tdd.cat/` is a **floor, never a ceiling**. Try
`https://tdd.cat/{today}/`; then fetch **both** the front page and `https://tdd.cat/archive/`; take
the **maximum fetchable** edition across all three. On 2026-11-29 `/2026-11-29/`, `/2026-11-28/`
and `/2026-11-27/` all returned `client_error`, but the **front page served the 2026-11-27 edition
itself**, stating 41 Stories, while `/archive/` still named 11-26 as Latest across 151 editions.
**The front page and the archive disagree by one day; the site says editions have "a 2-day settling
window", which is the cause. ALWAYS PREFER THE FRONT PAGE'S OWN EDITION DATE OVER THE ARCHIVE'S
"Latest" LINK.** So 11-27 was fetchable and uncovered and no fallback was needed.
**Editions covered to date: 11-08 through 11-27 inclusive.** 11-28 onward are uncovered and had not
published as of 03:4x UTC on 2026-11-29. The remaining unspent single items are from the 2026-11-06
edition (two) and the 2026-11-18 edition (two).
**The sub-agent tail problem is SOLVED: ask for a re-fetch at an offset.** There is **no `WebFetch`
tool in this environment**; pages are fetched through a sub-agent. On 2026-11-28 the summarised tail
was unreliable. On 2026-11-29 the front page returned 39,975 of 69,309 characters verbatim (items
1-23), and a **second request asking for "only positions 24 through 41", re-fetched at offset
39000**, returned all 18 remaining items verbatim — 41 of 41, matching the page's own stated count.
The sub-agent also *volunteered a correction* to its first report. **Do this instead of accepting a
summarised tail, and always cross-check the recovered count against the page's stated figure.**

**Mermaid.** Render every diagram with `mmdc` before pushing and then inspect the rendered SVG: grep
it for a literal backslash-n (must be zero) and read the node labels back. Accumulated rules: quote
every node label containing parentheses, commas, `->`, `|` or angle brackets; **do not use numeric
HTML entities such as `&#40;` for parentheses — they render as literal `&(`** (found 2026-11-27);
use named entities such as `&lt;`, `&gt;` and `&amp;` for comparisons and ampersands, which
rendered correctly on 2026-11-28 in both diagram 1 (`MyProc-&gt;fpInfoLock`, `nLocks &gt; 0`) and
diagram 2 (`nWaitOrders &gt; 0 ?`); never escape a quote inside a label, drop the inner quotes
instead; a semicolon inside a `sequenceDiagram` message is a statement separator, so use a comma;
and a `flowchart` edge label takes a quoted string with `<br/>` in it and renders multi-line
correctly. A `subgraph` whose node labels contain `[16]` array subscripts renders fine as long as
the whole label is quoted.

**Sub-agents.** State the prohibition verbatim in every sub-agent prompt — naming `curl`, `wget`,
`gh`, `git` and `raw.githubusercontent.com`, and instructing the sub-agent to report failure rather
than find another route. It was obeyed and reported on 2026-11-26, 2026-11-27 and again on
2026-11-28 (three sub-agents, all three reported WebFetch-only compliance explicitly).

## Syllabus

### Part I — Physical storage and the heap (`access/heap`, `storage/page`, `storage/smgr`)

- [x] 01 — The cluster on disk: `base/<dboid>/<relfilenode>`, the three forks, and 1 GB segment files
- [x] 02 — The page: `PageHeaderData`'s 24 bytes, `pd_lower`/`pd_upper`, the line pointer array, and special space
- [x] 03 — `HeapTupleHeaderData`: `t_xmin`, `t_xmax`, `t_ctid`, `t_infomask`/`t_infomask2`, and `t_hoff`
- [x] 04 — Attribute storage: MAXALIGN padding between attributes, 1-byte vs 4-byte varlena headers, `atthasmissing`, and TOAST
- [x] 05 — The Free Space Map: the FSM tree pages and how a page with room is found
- [x] 06 — The Visibility Map: `PD_ALL_VISIBLE`, all-frozen, and the index-only scan it enables
- [x] 07 — HOT updates and page pruning: redirect line pointers, `heap_page_prune()`, and the HOT chain
- [x] 08 — `smgr` and `md.c`: relation extension, the segment map, and the fsync request queue

### Part II — Shared memory: buffers and locks (`storage/buffer`, `storage/lmgr`)

- [x] 09 — The buffer manager: `BufferDesc`, the clock-sweep victim search, and the strategy ring
- [x] 10 — Buffer pins versus content locks, and the LWLock implementation
- [x] 11 — The heavyweight lock manager: `LOCKTAG`, lock partitions, and the deadlock detector
- [x] 12 — Tuple locks: the four strengths, the conflict table, and the `LockTuple`/`XactLockTableWait` protocol

### Part III — MVCC and transaction management (`access/transam`)

- [ ] 13 — Transaction identifiers: xid assignment, `pg_xact`, and the two status bits per transaction
- [ ] 14 — Snapshots: `SnapshotData`'s `xmin`/`xmax`/`xip`, and `HeapTupleSatisfiesMVCC`'s decision order
- [ ] 15 — Hint bits: why the first read after a commit writes, and what that costs
- [ ] 16 — Subtransactions: `pg_subtrans`, the subxid cache, and combo CIDs
- [ ] 17 — MultiXacts: `pg_multixact`'s offsets and members, member flags, and multixact freezing
- [ ] 18 — Freezing and wraparound: `relfrozenxid`, `datfrozenxid`, and the anti-wraparound VACUUM
- [ ] 19 — VACUUM: the two heap passes, the dead-TID store, and index bulk deletion

### Part IV — Isolation (`storage/lmgr/README-SSI`)

- [ ] 20 — Serializable Snapshot Isolation: SIREAD locks, the dangerous-structure test, and false positives

### Part V — WAL, recovery, and replication (`access/transam`, `replication`)

- [ ] 21 — The WAL record: `XLogRecord`, block references, and the resource manager table
- [ ] 22 — `XLogInsert`: WAL insertion locks, registered buffers, and full-page images
- [ ] 23 — Commit: `XLogFlush`, `synchronous_commit` levels, and group commit
- [ ] 24 — Checkpoints: the checkpointer's spread writes and the REDO pointer
- [ ] 25 — Crash recovery: the redo loop and the per-page LSN comparison
- [ ] 26 — Streaming replication: walsender, walreceiver, and physical replication slots
- [ ] 27 — Logical decoding: the reorder buffer and the output plugin callbacks

### Part VI — Access methods (`access/nbtree`, `indexam`)

- [ ] 28 — nbtree: the Lehman-Yao variant, the high key, and right-links
- [ ] 29 — nbtree page splits, deduplication, and the half-dead page deletion dance
- [ ] 30 — The index AM interface: `amgettuple`, `amgetbitmap`, and the bitmap heap scan

### Part VII — Planner and executor (`optimizer`, `executor`)

- [ ] 31 — The planner: `RelOptInfo`, `Path`, the cost constants, and the join-order search
- [ ] 32 — The executor: the `PlanState` tree, `ExecProcNode`, and tuple slots
- [ ] 33 — Row locking in the executor: `LockRows`, `table_tuple_lock`, and EvalPlanQual re-checks
- [ ] 34 — Parallel query: parallel safety, the Gather node, and shared tuple queues
- [ ] 35 — The table AM interface: what `heap` assumes and what a different table AM must supply

<!--
NOTE BLOCK POLICY (set 2026-10-12, lesson 27; carried into the PostgreSQL track 2026-10-19).
This block holds the scope and handover notes for the three most recent lessons only. Older notes
are not deleted: they are preserved verbatim in this file's own git history, and TRACK-ARCHIVE.md
records exactly which commit and blob to read for each archived range. Never drop a note without
adding its archive row first.

-- SQLITE TRACK CLOSED 2026-10-19 (capstone). --------------------------------------------------
The SQLite track's lessons 31-33 notes were archived on that run; see TRACK-ARCHIVE.md, row
"31 - 33". The capstone document (2026/10/2026-10-19-sqlite-capstone/README.md) closes the track
and records which items were deliberately left unread. None of these carry forward into the
PostgreSQL track. Do not hand them to a PostgreSQL lesson.

-- LESSON 10 (2026-10-29) AS TAUGHT ------------------------------------------------------------
Document: 2026/10/2026-10-29-postgres-pins-content-locks-lwlock/README.md (single README, not
split -- pins, content locks and the cleanup lock are one access-control story, and the LWLock is
the implementation of the middle one; splitting would have hidden that the cleanup lock is built
out of the other two).

SOURCE PROVENANCE: `apt-get source postgresql-16` for the fourth run in a row, version
16.15-0ubuntu0.24.04.1, the same build the cluster runs. PATCH CHECK DONE PER FILE: lwlock.c,
lwlock.h, lwlocknames.txt, buf_internals.h, pruneheap.c, vacuumlazy.c and proclist_types.h are
UNTOUCHED. *** bufmgr.c's single hunk IS INSIDE THIS LESSON'S SUBJECT THIS TIME and was read
directly: v8-0001-Fix-recovery-conflict-SIGUSR1-handling.patch changes TWO COMMENT LINES above
HoldingBufferPinThatDelaysRecovery() at line 4923 ("Check called from RecoveryConflictInterrupt
handler" -> "Check called from ProcessRecoveryConflictInterrupts()"). NO EXECUTABLE LINE of the pin
or lock path differs from upstream. *** Trees/releases so far: 01 @ddd468ca, 02 @3cde90ec,
03 @f2edf5dd, 04 @f52d4051, 05 @126976a8, 06 @0019a1ec, 07 = release 16.15, 08 = release 16.15,
09 = release 16.15, 10 = release 16.15.
Files read IN FULL: storage/lmgr/lwlock.c (1994 lines), include/storage/lwlock.h (222 lines),
storage/lmgr/lwlocknames.txt (54 lines), storage/buffer/README (276 lines, re-read for the
access-rules section). Read in part: storage/buffer/bufmgr.c (PinBuffer, UnpinBuffer,
ReservePrivateRefCountEntry, NewPrivateRefCountEntry, GetPrivateRefCountEntry, LockBuffer,
LockBufferForCleanup, ConditionalLockBufferForCleanup, CheckBufferIsPinnedOnce,
HoldingBufferPinThatDelaysRecovery, the PrivateRefCount comment block at 175-205),
access/heap/pruneheap.c (heap_page_prune_opt), access/heap/vacuumlazy.c (the cleanup-lock branch of
lazy_scan_heap at 958-1001), include/postmaster/postmaster.h (MAX_BACKENDS and its note),
include/storage/proclist_types.h, and the XLogReadBufferForRedoExtended(..., true, ...) call sites
across src/backend/access/.

*** THIS RUN HAD TWO CLUSTERS -- A PRIMARY AND A STREAMING STANDBY -- AND EVERY number is measured.
*** PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, Linux 6.18, ext4, 2 vCPU / 8 GB RAM.
shared_buffers 128 MB = 16,384 buffers, max_connections 100, block_size 8192, data_checksums OFF.
pg_buffercache 1.4, pageinspect 1.12, pg_prewarm 1.2, pgbench 16.15.
*** THREE NEW ENVIRONMENT FACTS, ALL REUSABLE:
(a) postgresql-16 WAS ALREADY INSTALLED AGAIN (lesson 09's note holds); `pg_ctlcluster 16 main
    start` was the only step. deb-src had to be re-enabled: `sed -i 's/^Types: deb$/Types: deb
    deb-src/' /etc/apt/sources.list.d/ubuntu.sources` then `apt-get update`.
(b) *** postgresql-server-dev-16 INSTALLS AND IS THE ANSWER TO LESSON 09'S "NO DEBUG SYMBOLS"
    PROBLEM FOR ANYTHING THAT IS A COMPILE-TIME CONSTANT. A 30-line C program compiled with
    `gcc -I $(pg_config --includedir-server)` prints sizeof/offsetof/macro values directly. TRAP:
    postgres.h #defines printf to pg_printf, which is not in any library you link, so `#undef
    printf` and use fprintf(stdout, ...). This does NOT help with runtime shared-memory statics
    (StrategyControl, nextVictimBuffer) -- lesson 09's arc trick is still the way for those. ***
(c) A STANDBY IS CHEAP AND WORTH BUILDING: `pg_basebackup -D /var/lib/postgresql/16/standby -R -C
    -S lab_standby -X stream -c fast -h /var/run/postgresql -U postgres`, then start it with
    pg_ctl and -o '-c port=5433 -c data_directory=... -c hot_standby=on -c
    max_standby_streaming_delay=8s -c log_recovery_conflict_waits=on', pointing config_file/hba_file
    at /etc/postgresql/16/main/. chmod 700 the data dir first. wal_level was already replica.
    LESSONS 24-27 SHOULD DO THIS. ***
Traps hit: VACUUM and ALTER SYSTEM still cannot share a `psql -c` with other statements -- put GUCs
in PGOPTIONS instead (`PGOPTIONS='-c vacuum_freeze_min_age=0' psql -c 'VACUUM (FREEZE) t'`). And
psql -f scripts AND any file a background psql writes must live somewhere world-readable
(/var/tmp/lab, chmod a+w) -- the scratchpad path is not readable by the postgres user.

TOOK, and must not be re-taught:
- THE TWO MECHANISMS AND THEIR DIFFERENT PROPOSITIONS, from storage/buffer/README: a pin says THE
  PAGE IS STILL HERE, a content lock says NOBODY IS EDITING IT. All five access rules tabulated.
  *** RULE 2 IS WHY PINS EXIST AT ALL (drop the content lock, keep the pin, keep reading tuple
  data) and it is the licence under which lesson 03 read a HeapTuple pointing into shared memory.
  RULE 4 (hint bits need only a shared lock) IS LESSON 15'S and was deliberately left there. ***
  Ordering is absolute: LockBuffer() opens with Assert(BufferIsPinned(buffer)), and UnpinBuffer
  closes with Assert(!LWLockHeldByMe(content_lock)). Lock inside pin, always.
- *** BUF_REFCOUNT_MASK == MAX_BACKENDS == 262143 == 2^18-1, AND THAT IS CAUSAL, NOT A COINCIDENCE.
  postmaster.h: "MAX_BACKENDS is limited to 2^18-1 because that's the width reserved for buffer
  references in buf_internals.h." The server's process ceiling IS the refcount field width.
  Lesson 09 measured the field; this closes why it is that wide. ***
- THE BACKEND-LOCAL PIN HALF: REFCOUNT_ARRAY_ENTRIES = 8, PrivateRefCountArray + PrivateRefCountHash
  overflow, round-robin displacement via PrivateRefCountClock++ % 8, and the Reserve/New split whose
  reason is quoted ("called with a spinlock held"). A repeat pin of a buffer you already hold is a
  linear scan of 8 slots plus ref->refcount++ -- NO ATOMICS AT ALL on that path.
  MEASURED: 12 cursors in one transaction on 12 one-page tables -> 12 pinned buffers,
  pinning_backends=1 each, buffers_pinned=12, so FOUR entries were in the overflow hash.
  PrivateRefCountOverflowed is not exposed in SQL -- the overflow is inferred from 12 > 8.
- *** THE SAME BACKEND SHOWED TWELVE PINS AND ZERO pg_locks ROWS ABOUT THEM (only relation
  AccessShareLocks). PINS ARE NOT LOCKS AND NO LOCK-MONITORING QUERY WILL EVER SEE THEM. ***
- MEASURED: a 37,500-page seq scan held ~5 pins at the sampled instant, 0 before and after. A scan
  pins one page at a time; that is what makes "pins may be held for long intervals" survivable.
- *** THE STRUCT NUMBERS, PRINTED BY COMPILED PROBE, NOT DERIVED: sizeof(LWLock) = 16,
  LWLOCK_PADDED_SIZE = PG_CACHE_LINE_SIZE = 128, sizeof(LWLockPadded) = 128;
  sizeof(BufferDesc) = 52, BufferDescPadded = 64, offsetof(state) = 24,
  offsetof(wait_backend_pgprocno) = 28, offsetof(content_lock) = 36.
  NUM_INDIVIDUAL_LWLOCKS = 48 (45 named locks, 3 retired slots 0/10/45), NUM_BUFFER_PARTITIONS 128,
  NUM_LOCK_PARTITIONS 16, NUM_PREDICATELOCK_PARTITIONS 16, NUM_FIXED_LWLOCKS = 208.
  OFFSETS: individual 0, buffer-mapping 48, lock-manager 176, predicate-lock 192.
  LWTRANCHE_BUFFER_CONTENT = 56, LWTRANCHE_FIRST_USER_DEFINED = 77, 29 builtin tranche names. ***
- *** THE SIZE ASYMMETRY, THE LESSON'S BEST STRUCTURAL POINT: 208 named LWLocks = 26,624 bytes
  (LWLockShmemSize adds sizeof(int)+128 = 26,756) for the WHOLE SERVER -- ProcArrayLock,
  WALWriteLock, all 128 buffer-mapping partitions -- while 16,384 buffer content locks cost
  16384*16 = 262,144 bytes, A QUARTER of the 1,048,576-byte "Buffer Descriptors" allocation lesson
  09 measured. AND THE PADDING GOES THE "WRONG" WAY: the 208 rare locks are each padded to a full
  128-byte cache line (112 bytes of padding apiece, lwlock.h's reason quoted), the 16,384 hot ones
  are packed TWO PER CACHE LINE at 64 bytes per descriptor, so buffers i and i^1 false-share.
  Padding them would cost 2 MB instead of 262 KB. NOT MEASURED -- see open items. ***
  TRAP: the main array is allocated with ShmemAlloc(), not ShmemInitStruct(), so it has NO ROW in
  pg_shmem_allocations -- it is inside the "<anonymous>" entry (4,730,240 B here).
- THE 32-BIT LWLock STATE WORD, all bits: LW_FLAG_HAS_WAITERS 1<<30, LW_FLAG_RELEASE_OK 1<<29,
  LW_FLAG_LOCKED 1<<28, LW_VAL_EXCLUSIVE 1<<24 = 16777216, LW_VAL_SHARED 1,
  LW_SHARED_MASK (1<<24)-1, LW_LOCK_MASK (1<<25)-1. The exclusive sentinel is ADDED TO THE SAME
  COUNTER the shared holders increment, guarded by StaticAssertDecl(LW_VAL_EXCLUSIVE >
  MAX_BACKENDS).
- *** A STALE COMMENT FOUND AND REPORTED: lwlock.c's comment above LW_SHARED_MASK says "Must be
  greater than MAX_BACKENDS - which is 2^23-1, so we're fine." MAX_BACKENDS IS 0x3FFFF = 2^18-1 IN
  THIS TREE. The assertion still holds (64x headroom, not 2x); postmaster.h mentions 2^23-1 as a
  DIFFERENT ceiling (inval.c's 3-byte backend id). THE CODE IS RIGHT AND THE COMMENT IS STALE BY
  ONE REFACTOR -- say so if any later lesson quotes it. ***
- LWLockAttemptLock: ONE CAS LOOP, NO SPINLOCK, never blocks, returns true meaning "you must wait".
  *** THE CAS IS ISSUED EVEN WHEN THE LOCK IS SEEN AS BUSY, swapping in the unchanged value,
  because "this doubles as a memory barrier" (quoted). *** Shared acquisition of an uncontended
  lock is a single successful CAS. HISTORY: commit ab5194e6f617a9a9e7aadb3dd1cee948a42d0755
  "Improve LWLock scalability", Andres Freund, 2014-12-25, reviewed by Amit Kapila and Robert Haas,
  +653/-302 across lwlock.c and lwlock.h, fetched from the pgsql-committers archive and quoted.
- THE FOUR-PHASE ACQUIRE and the race it closes (header quoted: "by the time we have finished
  queuing, the former locker very well might have already finished it's work"). Attempt, queue,
  attempt again, sleep, loop back to attempt. *** BEING WOKEN DOES NOT MEAN OWNING THE LOCK, and
  the refusal to hand off is argued from a 29-Dec-2001 discussion, quoted ("a process swap for
  every lock acquisition"). *** LWLockDequeueSelf is the cost of winning phase 3. extraWaits
  re-posts unrelated semaphore signals. *** LWLockReportWaitStart() IN PHASE 4 IS THE ONLY REASON
  ANY OF THIS IS SQL-VISIBLE: a lock taken in phase 1 or 3 is reported NOWHERE. ***
- THE WAIT-LIST MUTEX IS BIT 28 OF THE WORD IT GUARDS. pg_atomic_fetch_or_u32 to take it, then
  PLAIN NON-ATOMIC READS in the perform_spin_delay loop, then fetch_and to release. The fast paths
  never touch it; comment quoted ("even though the wait list is locked, non-conflicting lock
  operations may still happen concurrently").
- LWLockWakeup's policy: EITHER one exclusive waiter OR a contiguous run of shared waiters up to the
  first exclusive one, never both. LW_WS_PENDING_WAKEUP is set before the semaphore is posted so
  LWLockDequeueSelf needs no rescan. LW_FLAG_RELEASE_OK is cleared to stop wakeup storms
  ("Prevent additional wakeups until retryer gets to run"). LWLockQueueSelf puts
  LW_WAIT_UNTIL_FREE waiters on the HEAD (proclist_push_head) and everyone else on the TAIL.
  proclist_head is two ints holding head/tail PGPROCNO -- INDEXES, NOT POINTERS, which is why the
  list works across processes mapping shmem at different addresses.
- *** LWLOCKS HAVE NO DEADLOCK DETECTION, NO TIMEOUT, NO FAIRNESS COUNTER, NO ORDERING
  ENFORCEMENT. That absence is lesson 11's entire reason to exist. The only protection is
  convention in comments, e.g. the README's "they must be locked in partition-number order". ***
- held_lwlocks[MAX_SIMUL_LWLOCKS=200] (3,200 B), searched BACKWARDS on release ("Usually, but not
  always, it will be the latest-acquired lock"), overflow is elog(ERROR, "too many LWLocks taken")
  checked BEFORE HOLD_INTERRUPTS(). *** HOLD_INTERRUPTS() SPANS THE WHOLE HELD PERIOD, SO A BACKEND
  HOLDING AN LWLOCK CANNOT BE CANCELLED -- statement_timeout, pg_cancel_backend() and recovery
  conflicts all queue behind it. Reason quoted. This is the premise the §13 standby measurement
  depends on: what gets cancelled is the PIN, not the lock. *** LWLockReleaseAll() on the error path.
- CALL-SITE COUNTS, grepped: LWLockAcquire 505, LWLockConditionalAcquire 14, LockBuffer 365,
  LockBufferForCleanup 15, ConditionalLockBufferForCleanup 7, and *** LWLockAcquireOrWait = 3
  (ONLY xlog.c:2593, WALWriteLock) and LWLockWaitForVar = 5 (ONLY xlog.c:1503, WALInsertLocks).
  TWO ENTRY POINTS EXIST FOR ONE SUBSYSTEM EACH -- BOTH ARE LESSONS 22-23 AND WERE LEFT THERE. ***
- THE CLEANUP LOCK AS A PROTOCOL, not a mode: exclusive content lock, then LockBufHdr, then
  refcount == 1. *** THE WAITER QUEUE IS ONE int (wait_backend_pgprocno, offset 28) AND ONE FLAG
  (BM_PIN_COUNT_WAITER, bit 29), with elog(ERROR, "multiple backends attempting to wait for
  pincount 1") as the overflow handler. ITS SAFETY IS BORROWED FROM LESSON 11: the README argues
  from the relation-level ShareUpdateExclusiveLock that stops two VACUUMs overlapping. ***
  The handoff is in UnpinBuffer, signalled by THE LAST OTHER PIN-HOLDER, never by a timer, and the
  waiter keeps its own pin throughout -- hence CheckBufferIsPinnedOnce's elog(ERROR, "incorrect
  local pin count") if you hold two.
- heap_page_prune_opt's ladder RE-READ and the gate NAMED: step 1 RecoveryInProgress() -> return
  (SO A STANDBY NEVER PRUNES ON ITS OWN -- every cleanup lock there comes from replay), step 5 is
  ConditionalLockBufferForCleanup. *** THIS CLOSES LESSON 07'S "OPPORTUNISTIC": one cursor on the
  page and pruning is skipped with NO retry, NO queue and NO counter anywhere. *** Lesson 07's
  819-byte minfree arithmetic was cited, not re-derived.
- *** THE PRIMARY-SIDE HEADLINE. An aggressive VACUUM (FREEZE) of a ONE-PAGE, 40-TUPLE table spent
  22.03 OF ITS 22.03 SECONDS blocked on one cursor's pin. pg_stat_activity: wait_event_type =
  BufferPin, wait_event = BufferPin. pg_locks for that pid: TWO ROWS, BOTH GRANTED (virtualxid
  ExclusiveLock, relation ShareUpdateExclusiveLock) -- NO ungranted row, NOTHING for
  pg_blocking_pids() to find. VACUUM VERBOSE reported "1 page, 40 tuples, 30 hits, 0 misses,
  elapsed: 22.03 s" and HAS NO LINE FOR A CLEANUP-LOCK WAIT. Recipe: vacuum_freeze_min_age=0 +
  vacuum_freeze_table_age=0 forces aggressive, so lazy_scan_noprune returns false and
  lazy_scan_heap falls through to LockBufferForCleanup under Assert(vacrel->aggressive).
  NON-AGGRESSIVE VACUUM NEVER WAITS -- it takes a share lock, runs lazy_scan_noprune and leaves
  relfrozenxid alone. The pin costs you latency OR freezing progress, decided by a GUC. ***
- *** THE STANDBY HEADLINE, AND THE REASON THIS LESSON NEEDED TWO CLUSTERS. Only heap_xlog_prune
  (heapam.c:9345), btree_xlog_vacuum (nbtxlog.c:614) and 8 hash_xlog.c sites pass
  get_cleanup_lock = true to XLogReadBufferForRedoExtended. One FETCH 1 on the standby held
  Heap2/PRUNE redo at 0/3C059830 for 8000.427 ms -- within HALF A MILLISECOND of
  max_standby_streaming_delay = 8s -- logged verbatim as "recovery still waiting after 1000.161 ms"
  (deadlock_timeout, LOG ONLY, no cancel) then "recovery finished waiting after 8000.427 ms", with
  the CONTEXT line showing nredirected 20 / redirected [1->41 ... 20->60] / blk 0. The query died
  with 'canceling statement due to conflict with recovery / User was holding shared buffer pin for
  too long' and confl_bufferpin went 0 -> 1.
  SETUP THAT MAKES IT WORK, AND THE CONFOUND TO AVOID: the pin holder must take its snapshot AFTER
  the updates commit, or ResolveRecoveryConflictWithSnapshot fires first and you measure the
  horizon instead of the pin. Recipe: open a long-lived snapshot ON THE PRIMARY, do the UPDATEs
  under it (so nothing prunes early), COMMIT it, open the standby cursor, THEN VACUUM the primary.
  ALSO: the primary's own reads prune opportunistically, so do not SELECT the table between the
  commit and the VACUUM or there will be no prune record to replay. ***
  set_ps_display_suffix("waiting") and LogRecoveryConflict are BOTH inside if (InHotStandby), so the
  primary case has NO log line and NO ps suffix at any log_* setting -- confirmed by ps.
- *** WHAT ACTUALLY WAITS, 8,785 pg_stat_activity SAMPLES AT ~50 ms OVER THREE WORKLOADS, AND THE
  RESULT IS A NULL RESULT FOR THE LESSON'S OWN SUBJECT. 1,697 (19.3%) were on an LWLock, in only 7
  of the 45+29 available tranches.
    A) 16 clients, HOT UPDATEs on ONE heap page, 8,190 tps, 227,882 updates, 3,424 samples:
       WALWrite 1525 (44.5%), Lock|transactionid 823, ClientRead 501, CPU 245, IO|WALSync 189,
       Lock|tuple 111, LockManager 27, ProcArray 1. *** ZERO BufferContent. ***
    B) 293 MB table / 128 MB shared_buffers, random UPDATE, synchronous_commit=off, 21,258 tps,
       1,584 samples, 430,279 client-backend evictions + 403,185 writes in pg_stat_io:
       ClientRead 1357, CPU 185, IO|DataFileWrite 27, ProcArrayGroupUpdate 10, BufferMapping 2,
       IO|DataFileRead 2, ProcArray 1. *** STILL ZERO BufferContent. ***
    C) 32 clients, monotonic INSERT into a bigserial PK (rightmost btree leaf), 31,744 tps,
       3,777 samples: ClientRead 3444, CPU 185, *** BufferContent 100 *** (30% of non-idle,
       non-CPU), XactBuffer 32, XidGen 6, XactGroupUpdate 6, ProcArray 2, LockManager 1,
       IO|DataFileExtend 1.
  CONCLUSION, AND IT IS THE LESSON'S THESIS: content locks are held for tens of instructions, so a
  50 ms sampler cannot see them even with 16-way serialization on one page. THE LWLOCKS YOU CAN SEE
  WAITING ARE THE ONES HELD ACROSS AN I/O (WALWriteLock, or FlushBuffer's SHARED content lock
  during a write). A rightmost-page btree split is the one cheap way to make BufferContent appear.
  SAMPLER: a bash loop of `psql -At -c "select wait_event_type, wait_event from pg_stat_activity
  where backend_type='client backend'"` every 0.05 s into a world-readable file. ***
DELIBERATELY TREATED AS BLACK BOXES, and the next lessons own them: the heavyweight lock manager,
LOCKTAG, lock partitions and the deadlock detector (11); tuple locks and Lock|tuple /
Lock|transactionid, which DOMINATED workload A and were left unexplained on purpose (12);
pg_xact and XactBuffer (13); hint bits and rule 4 (15); freezing, relfrozenxid and why
lazy_scan_noprune cannot finish an aggressive page (18); VACUUM's two passes (19); WALInsertLocks,
XLogInsert, XLogFlush, group commit and the two exotic LWLock entry points (22-23);
BufferSync and BM_CHECKPOINT_NEEDED (24); the startup process, redo and
ResolveRecoveryConflictWithBufferPin's internals (25); walsender/walreceiver and the slot (26);
btree leaf-page pins and xs_want_itup (28-30).

NO SYLLABUS REVISION THIS RUN. Lesson 10's title was taught exactly as written -- buffer pins,
content locks and the LWLock implementation were all three taken in full -- plus the two deferrals
lesson 09's handover assigned (BM_PIN_COUNT_WAITER / wait_backend_pgprocno, and
pg_buffercache.pinning_backends / buffers_pinned as pin instruments, which lesson 09's Next Steps
item 6 asked for by name). Lesson 11's title needs no change: this lesson established exactly the
gap it fills (no deadlock detection, no timeout, no ordering enforcement in LWLocks) and already
borrowed ShareUpdateExclusiveLock from it, so the partitions/LOCKTAG/detector framing is right.

OPEN ITEMS HANDED FORWARD, in priority order:
(1) *** THE CONTENT-LOCK FALSE SHARING IS CLAIMED BUT NOT MEASURED. *** Two BufferDescs per
    128-byte cache line is arithmetic, not an experiment. Pin two backends to different cores and
    compare exclusive-content-lock throughput on buffers i / i^1 versus i / i+2.
(2) The 50 ms sampling floor. -DLWLOCK_STATS (sh_acquire_count, ex_acquire_count, block_count,
    dequeue_self_count, spin_delay_count, dumped at backend exit) or eBPF on the
    TRACE_POSTGRESQL_LWLOCK_* tracepoints would turn workload A's zero into a real block count and
    give the phase-3 win rate. Both need a rebuild; neither was attempted.
(3) A SKIPPED CLEANUP LOCK IS COUNTED NOWHERE -- same gap lesson 09 found in GetVictimBuffer's
    retry paths. Auditing all 14 LWLockConditionalAcquire sites for silent-failure accounting is a
    bounded task with a patch at the end of it.
(4) max_standby_streaming_delay = -1 plus hot_standby_feedback = on was NOT run: replay should
    stall unboundedly with confl_bufferpin staying 0. A June 2026 pgsql-hackers thread ("[PATCH]
    Prevent repeated deadlock-check signals in standby buffer pin waits") identifies that regime as
    untested upstream and is worth reading before lessons 25-26.
(5) Whether a btree INDEX-ONLY scan's leaf pin (kept when xs_want_itup is set) can stall
    btree_xlog_vacuum replay the same way. Bring this to lesson 30.

Throwaway tables left by this run (cluster does not persist; names listed only to avoid collisions
within a future run): pintab1..pintab12, t_freeze, t_prune, t_std, t_std2, onepage, big1,
rightmost. NOTE: like lesson 08, this run did NOT use the pgNN_ prefix convention. Lesson 11 should
use pg11_*.

-- LESSON 11 (2026-11-28) AS TAUGHT ------------------------------------------------------------
Document: 2026/11/2026-11-28-postgres-heavyweight-lock-manager/README.md (single README, 46 KB, not
split -- LOCKTAG, the conflict table, the partitions, the fast path and deadlock.c are one vertical
slice and the fast path only makes sense as an escape from the partitions, which only make sense as
an escape from a single LockMgrLock).

SOURCE PROVENANCE: `apt-get source postgresql-16` for the fifth run in a row, version
16.15-0ubuntu0.24.04.1, the same build the cluster runs; deb-src had to be re-enabled again
(`sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/ubuntu.sources`, then
apt-get update). PATCH CHECK DONE PER FILE AND THE SERIES IS NOW 14, NOT 15: storage/lmgr/lock.c,
deadlock.c, lmgr.c, proc.c, include/storage/{lock,proc,lwlock,lockdefs}.h, storage/lmgr/README and
utils/adt/lockfuncs.c are ALL UNTOUCHED, so every line quoted is upstream verbatim. The backend C
files the series does touch: bufmgr.c + procsignal.c + tcop/postgres.c + include/storage/procsignal.h
+ include/tcop/tcopprot.h (v8-0001-Fix-recovery-conflict-SIGUSR1-handling.patch),
utils/activity/pgstat_database.c (pgstat-report-conflicts-immediately.patch), and
commands/extension.c + utils/fmgr/dfmgr.c + utils/misc/guc_tables.c + postgresql.conf.sample +
include/utils/guc.h (extension_destdir), plus jit/llvm/llvmjit.c (jit-s390x). MD5s of the files read
in full, for a future byte-level re-verification: lock.c a9671b2431ba1b14538f33a22e276623,
deadlock.c 341dcbeec83c590ae2f7c53175445609, lock.h 6556dada0739c8dc394a74a8f58d22a8,
lmgr/README bc707a5b4f3dffd56395da2088ac6870.
Files read IN FULL: storage/lmgr/README (731 lines), include/storage/lock.h (625 lines),
include/storage/lockdefs.h (61 lines). Read substantially: storage/lmgr/deadlock.c (1159 lines --
every function named in the lesson). Read in part: storage/lmgr/lock.c (4695 lines: LockConflicts,
lock_mode_names, the lock-method tables, NLOCKENTS, LockShmemSize, the FAST_PATH_* macros,
EligibleForRelationFastPath / ConflictsWithRelationFastPath, LockAcquireExtended's fast-path branch
at 925-1010, FastPathGrantRelationLock, FastPathTransferRelationLocks, proclock_hash at 541),
storage/lmgr/proc.c (1930 lines: ProcSleep's rule-2 loop at 1100-1175, the timer setup at 1209-1241,
the wait loop at 1280-1345, CheckDeadLock at 1726-1800, CheckDeadLockAlert),
utils/adt/lockfuncs.c (LockTagTypeNames and the pg_locks column mapping at 236-261),
utils/activity/wait_event.c (the PG_WAIT_LOCK cases at 90 and 147), storage/lmgr/lmgr.c:1307,
include/utils/wait_event.h (PG_WAIT_LOCK = 0x03000000).

*** THIS RUN HAD A CLUSTER AND EVERY number is measured. *** PostgreSQL 16.15
(Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, gcc 13.3.0, Linux 6.18, ext4, 2 vCPU / 8 GB RAM, ~31 GB
free. shared_buffers 128 MB = 16,384 buffers, max_connections 100, deadlock_timeout 1000 ms,
max_locks_per_transaction 64, max_prepared_transactions 0, block_size 8192, log_lock_waits turned
ON for the deadlock measurements. Extensions used: pageinspect, pg_buffercache, pgstattuple (only
pg_locks / pg_stat_activity / pg_shmem_allocations were actually needed -- NO extension is required
for this lesson, which is a first in the track). Database `pg11lab`.
ENVIRONMENT FACTS, ALL REUSABLE:
(a) Recipe C again, fourth run in a row: pg_lsclusters showed "16 main" present and DOWN,
    `pg_ctlcluster 16 main start` was the only setup step. ALTER SYSTEM + pg_reload_conf() is
    enough for log_lock_waits (it is PGC_SUPERUSER, not PGC_POSTMASTER -- no restart needed).
(b) *** THE TWO-FIFO HARNESS IS THE RIGHT INSTRUMENT FOR ANYTHING INVOLVING TWO BACKENDS AND AN
    EXACT INTERLEAVING, AND IT IS SIMPLER THAN LESSON 08'S strace VERSION BECAUSE NO PID IS NEEDED:
    mkfifo f1 f2; chmod 777 f1 f2; start `psql -X -q -At -d DB < f1 > o1 &` and the same for f2;
    then `exec 3>f1; exec 4>f2` and write statements into &3 / &4 with sleeps between. Put
    `\timing on` down both pipes FIRST -- psql's own \timing is the measurement instrument and it
    is accurate to the microsecond. Everything (fifos, output files, SQL scripts) must live in
    /var/tmp/lab chmod 777; the scratchpad path is NOT readable by the postgres user. Close with
    `exec 3>&-; exec 4>&-`. ***
(c) `LOCK TABLE` OUTSIDE A TRANSACTION BLOCK IS AN ERROR ("LOCK TABLE can only be used in
    transaction blocks") and a backgrounded `psql -c "LOCK TABLE ..."` therefore exits 1 silently
    if you redirect stderr. Wrap it: BEGIN; LOCK TABLE ...; COMMIT; in a -f script.
(d) /usr/bin/time still does not exist (lesson 09's note holds); psql \timing is the substitute.

TOOK, and must not be re-taught:
- *** LOCKTAG IS 16 BYTES WITH NO PADDING AND THAT IS CAUSAL, NOT COSMETIC: it is the hash key, and
  lmgr/README says a padding byte would make "the hash computation will be random". MEASURED:
  sizeof(LOCKTAG) = 16, field4 at 12, locktag_type at 14, locktag_lockmethodid at 15. The header's
  own phrasing -- "defined with malice aforethought" -- was quoted. ***
- *** THE SINGLE BEST FINDING OF THE LESSON, AND IT CLOSES A LESSON 10 LOOSE END: LockTagTypeNames[]
  (lockfuncs.c:29, 12 entries, StaticAssertDecl'd against LOCKTAG_LAST_TYPE+1) feeds BOTH
  pg_locks.locktype (lockfuncs.c:236) AND pg_stat_activity.wait_event for a Lock wait. proc.c:1328
  waits with event id `PG_WAIT_LOCK | locallock->tag.lock.locktag_type` = 0x03000000 | the tag type
  BYTE; wait_event.c:148 resolves it with GetLockNameFromTagType(); lmgr.c:1307 is
  `return LockTagTypeNames[locktag_type];`. SO THE WAIT EVENT NAME FOR A HEAVYWEIGHT LOCK IS THE
  LOW BYTE OF THE LOCKTAG. Lesson 10's workload A (823 Lock|transactionid, 111 Lock|tuple) was
  reading locktag_type 5 and 4. Confirmed live: a backend blocked on LOCK TABLE ACCESS EXCLUSIVE
  reported wait_event_type=Lock, wait_event=relation. ***
- The full 12-type LOCKTAG table with each type's field1..field4 meaning, tabulated from the
  SET_LOCKTAG_* macros. LOCKTAG_TUPLE is (dboid, reloid, blocknum, offnum) -- A PHYSICAL ADDRESS,
  explicitly flagged as lesson 12's problem statement and NOT resolved.
- *** THE CONFLICT TABLE IS SYMMETRIC BUT NOT MONOTONE, AND THIS IS THE LESSON'S BEST STRUCTURAL
  POINT. All 64 pairs checked programmatically: ZERO asymmetric pairs. Masks:
  AccessShare 0x100, RowShare 0x180, RowExclusive 0x1e0, ShareUpdateExclusive 0x1f0, Share 0x1d8,
  ShareRowExclusive 0x1f8, Exclusive 0x1fc, AccessExclusive 0x1fe. BUT mode 4
  (ShareUpdateExclusive) SELF-CONFLICTS and permits mode 3 (RowExclusive), while mode 5 (Share)
  does NOT self-conflict and BLOCKS mode 3. NEITHER MASK CONTAINS THE OTHER -- modes 4 and 5 are
  genuinely INCOMPARABLE, there is no total order, and that is why conflictTab exists instead of a
  >= comparison. *** THIS DISCHARGES LESSON 10'S IOU: VACUUM's "only one at a time, concurrently
  with writes" guarantee is literally the X at (4,4) in that matrix and nothing else. ***
  COROLLARY WORTH CARRYING: EligibleForRelationFastPath uses `(mode) < ShareUpdateExclusiveLock`,
  a NUMERIC comparison on a non-totally-ordered set, correct only because modes 1-3 happen to be
  the three weak DML modes. Mode 4 is in neither the eligible nor the conflicting set.
- DEFAULT_LOCKMETHOD and USER_LOCKMETHOD point at the SAME LockConflicts array and the same
  lock_mode_names; only the trace flag differs. MAX_LOCKMODES 10, MaxLockMode 8, sizeof(LOCKMASK) 4
  so there is room for 31.
- THE THREE REPRESENTATIONS OF ONE LOCK AS A COST LADDER: LOCALLOCK hit (no shared memory touched
  AT ALL, nLocks++ and return) -> fast path -> LOCK+PROCLOCK in the partitioned hash. LOCALLOCK's
  "when nLocks == 0 they should be considered garbage" comment quoted.
- *** THE STRUCT NUMBERS, PRINTED BY COMPILED PROBE, NOT DERIVED: sizeof(LOCKTAG) 16,
  sizeof(LOCK) 152, sizeof(PROCLOCK) 64, sizeof(PROCLOCKTAG) 16, sizeof(LOCALLOCK) 72,
  sizeof(LOCALLOCKTAG) 20, sizeof(PGPROC) 880. LOCK offsets: tag 0, grantMask 16, waitMask 20,
  procLocks 24, waitProcs 40, requested[] 64, nRequested 104, granted[] 108, nGranted 148.
  PGPROC offsets: myProcLocks[] 184, fpLockBits 760, fpRelId[16] 768, fpVXIDLock 832.
  NUM_LOCK_PARTITIONS 16, LOG2_NUM_LOCK_PARTITIONS 4, LOCK_MANAGER_LWLOCK_OFFSET 176 (matches
  lesson 10's lwlock.h figures exactly), FP_LOCK_SLOTS_PER_BACKEND 16, LOCKTAG_LAST_TYPE 11. ***
- proclock_hash's trick: `lockhash ^= ((uint32) procptr) << LOG2_NUM_LOCK_PARTITIONS;` (lock.c:541)
  -- shifting the proc pointer left by 4 leaves the low 4 bits, i.e. the partition, untouched, so a
  PROCLOCK always lands in its LOCK's partition. PGPROC.myProcLocks is itself per-partition
  (dlist_head[16] at offset 184) and README says why: fast-path transfer requires one backend to
  manipulate another's PROCLOCK lists.
- The partition-number-order rule, and README's refusal to optimise the detector ("trying to make
  this work does not seem a productive use of effort") quoted. CheckDeadLock releases in REVERSE
  order for two stated reasons, the second being "(2) This avoids O(N^2) behavior inside
  LWLockRelease" -- WHICH IS LESSON 10'S held_lwlocks[] BACKWARD SEARCH SURFACING TWO LAYERS UP.
- *** THE FAST PATH, MEASURED THREE WAYS. (1) SLOT EXHAUSTION IS A HARD CLIFF: 20 one-page tables
  read in one transaction gave EXACTLY fastpath=t 16 / fastpath=f 4. (2) PARTITIONING WALKS OFF IT:
  one `SELECT count(*) FROM pg11_part WHERE v = 0` on a 64-partition RANGE table took 66 relation
  AccessShareLocks, 16 fastpath and 50 through the shared hash, plus 1 fastpath virtualxid.
  (3) THE TRANSFER IS OBSERVABLE: backend A (pid 927) held a fastpath AccessShareLock on pg11_fp1
  and read fastpath=t; three seconds after backend B queued for ACCESS EXCLUSIVE, A's SAME ROW read
  fastpath=f WHILE A SAT INSIDE pg_sleep() DOING NOTHING. That is FastPathTransferRelationLocks
  running inside the strong locker and rewriting a stranger's PGPROC -- the only place in the server
  that does this. pg_blocking_pids() correctly returned {927}. ***
- FastPathStrongRelationLocks MEASURED IN SHARED MEMORY: pg_shmem_allocations row "Fast Path Strong
  Relation Lock Data", size 4100, allocated_size 4224 = 1024 uint32 counters + one 4-byte slock_t,
  confirming FAST_PATH_STRONG_LOCK_HASH_PARTITIONS = 1024 WITHOUT a probe. A 1024-way coarse
  partitioning in front of the 16-way fine one, read with NO LOCK. The memory-ordering argument was
  quoted in full ("either the value is truly zero, or if it is a stale value, the strong locker has
  yet to acquire the per-backend LWLock we now hold") -- and it RESTS ON LESSON 10'S OBSERVATION
  that LWLockAcquire doubles as a memory barrier, which there was only a comment justifying a
  redundant CAS and here is load-bearing for a lock-free read.
  TRAP: "LOCK hash" and "PROCLOCK hash" are only 2896 B each in pg_shmem_allocations -- that is the
  dynahash HEADER; the elements live in the 6,651,776-byte "<anonymous>" entry.
- *** TWO DEADLOCK PATHS EXIST AND THEY DIFFER BY ~3,800x. THIS IS THE HEADLINE.
  (A) EARLY DEADLOCK, in ProcSleep, NOT deadlock.c. Two sessions each took ShareLock on pg11_dl,
      then each requested ExclusiveLock. The second one's error came back in 0.265 ms:
      "ERROR: deadlock detected / DETAIL: Process 997 waits for ExclusiveLock on relation 16512 of
      database 16384; blocked by process 998. Process 998 waits for ... blocked by process 997."
      deadlock_timeout is 1000 ms and deadlock.c NEVER RAN. The mechanism is proc.c:1104-1156's
      two-question loop -- "Must he wait for me?" (conflictTab[proc->waitLockMode] & myHeldLocks)
      then "Must I wait for him?" (conflictTab[lockmode] & proc->heldLocks) -- which finds a
      two-node cycle with TWO BITMASK ANDS and calls RememberSimpleDeadLock(), setting
      early_deadlock. THE MOST COMMON REAL-WORLD DEADLOCK (the lock upgrade) NEVER TOUCHES THE
      DETECTOR. The DETAIL prints the relation by RAW OID because RememberSimpleDeadLock fills
      deadlockDetails[] from the tag with no catalog lookup.
  (B) THE TIMEOUT PATH. Two transactions, cross-ordered UPDATEs on pg11_dl. Victim errored at
      1000.736 ms client-side / 1000.182 ms in the log -- within 0.74 ms of deadlock_timeout. ***
- *** AND THE PART THAT MAKES (B) WORTH THE LOG LINES: THE NON-VICTIM RAN A FULL DEADLOCK CHECK AND
  FOUND NOTHING. Verbatim from the log: 03:41:16.546 [970] "process 970 still waiting for ShareLock
  on transaction 769 after 1000.221 ms" / DETAIL "Process holding the lock: 971. Wait queue: 970."
  -- then 03:41:17.550 [971] "process 971 detected deadlock while waiting for ShareLock on
  transaction 768 after 1000.182 ms" and the ERROR. 970's timer fired BEFORE 971 began waiting, so
  the cycle did not exist yet and its check was wasted: 16 exclusive partition LWLock acquisitions
  and a graph walk for nothing. THIS IS README'S MISC NOTE 1 EXECUTING ("the last process in the
  cycle to wait ... is certain to detect and resolve the cycle"). 970 then waited 2004.709 ms total
  -- one second for its own useless check, one for the victim's. BOTH EDGES WERE
  LOCKTAG_TRANSACTION from plain UPDATEs that never named a tuple lock: LESSON 12'S OPENING. ***
- deadlock.c's structure taken in full: DeadLockCheckRecurse pushes one soft-edge reversal onto
  curConstraints[] / recurses / pops; TestConfiguration calls ExpandConstraints then TopoSort per
  queue, then FindLockCycle from every constraint's waiter AND blocker AND startProc LAST ("because
  if it has a soft cycle still to be dealt with, we want to deal with that first"); FindLockCycle
  believes waitOrders[] over reality; hard edges come from proclock->holdMask & conflictMask, soft
  edges from queue position. TopoSort is DELIBERATELY the wrong algorithm and says so ("a lot
  simpler and slower than ... Knuth's Volume 1. However, Knuth's method doesn't try to minimize the
  damage to the existing order") -- it scans BACKWARDS and emits the last proc with
  beforeConstraints == 0. A SORT FAILURE IS INFORMATION, not an error: it means the newest reversal
  contradicts an earlier one, and README says detecting it is what stops the search looping.
- *** THE DETECTOR'S WORKSPACE IS ~31 KB PER BACKEND, palloc'd ONCE AT STARTUP INTO TopMemoryContext,
  for a reason quoted verbatim: "(a) the deadlock checker might be invoked when there's no free
  memory left, and (b) the checker is normally run inside a signal handler, which is a very
  dangerous place to invoke palloc from." With MaxBackends = 122 (100 + 3 autovacuum + 1 + 8
  max_worker_processes + 10 max_wal_senders) and sizeof(EDGE) = 40: visitedProcs/topoProcs 976 B
  (ALIASED -- topoProcs = visitedProcs, "it needn't run concurrently with FindLockCycle"),
  deadlockDetails ~2928, beforeConstraints 488, afterConstraints 488, waitOrders ~1464,
  waitOrderProcs 976, curConstraints 4880, possibleConstraints 4*MaxBackends*40 = 19520. ***
  maxCurConstraints = MaxBackends DOUBLES AS THE RECURSION LIMIT ("Making it really big might
  potentially allow a stack-overflow problem"). AND THE HONEST COMMENT, quoted: "Is this enough?
  In practice it seems it should be, but I don't quite see how to prove it. If we run out, we might
  fail to find a workable wait queue rearrangement even though one exists."
- *** TestConfiguration RETURNS -1 FOR BOTH A HARD DEADLOCK AND A SELF-INCONSISTENT OR
  OUT-OF-WORKSPACE CONSTRAINT SET, SO A RESOURCE SHORTFALL IS REPORTED AS A DEADLOCK AND NOTHING
  COUNTS IT. A transaction can be aborted for a rescuable soft deadlock. Handed forward as open
  item (3). ***
- *** max_locks_per_transaction IS A POOL-SIZING GUC, NOT A PER-TRANSACTION CAP, AND THIS WAS
  MEASURED BY BISECTION. At max_locks_per_transaction = 64, ONE transaction took 5,000 advisory
  locks (pg_advisory_xact_lock over generate_series) and reported 5,000 rows in pg_locks. 7,800 /
  7,808 / 8,000 / 8,500 / 9,000 / 10,000 all succeeded. Bisecting 10,000..40,000 put the wall
  between 12,812 (success) and 12,929 (failure) -- about 1.64x NLOCKENTS() = max_locks_per_xact *
  (MaxBackends + max_prepared_xacts) = 64 * 122 = 7,808, the excess coming from LockShmemSize's
  stated 10% safety margin plus dynahash slack. Failure is "ERROR: out of shared memory / HINT: You
  might need to increase max_locks_per_transaction." ***
- THE RELATION EXTENSION LOCK IS EXCLUDED FROM THE GRAPH BY FIAT: FindLockCycleRecurseMember returns
  false immediately for LOCKTAG_RELATION_EXTEND, justified by an invariant enforced only by an
  Assert in LockAcquireExtended (the file-static IsRelationExtensionLockHeld, which is
  PG_USED_FOR_ASSERTS_ONLY). In a non-assert build a path that took a heavyweight lock while holding
  an extension lock would create a cycle the detector refuses to look at.
- Tom Lane's 2001-01-19 pgsql-hackers message "Deadlock reimplementation notes (kinda long)" was
  FETCHED THIS RUN and is the design document that lmgr/README's deadlock section was committed
  from; the cover text says so outright. Quoted: "it's better to spend some time to guarantee that
  we've checked all possible escape routes".

*** THE NULL RESULT, AND IT CONFIRMS LESSON 10 FROM THE OTHER SIDE. Two workloads on the
64-partition table, max_parallel irrelevant here:
  (A) 16 clients, prepared `SELECT count(*) FROM pg11_part WHERE id = :k` with k in -5..-1 so
      runtime pruning scans NOTHING but all 66 locks are still taken: 61,272 tps, 0.261 ms mean
      latency, 1,225,086 transactions in 20 s, i.e. ~4 MILLION lock acquisitions/sec of which ~3M
      went through the 16 partition LWLocks. A 40 ms pg_stat_activity sampler caught ZERO
      LWLock|LockManager in 36 active samples -- THE SAMPLER IS ~150x SLOWER THAN THE TRANSACTION
      IT IS TRYING TO OBSERVE, and only 36 of 600 sampling attempts caught any active backend.
  (B) 16 clients, `SELECT count(*) FROM pg11_part WHERE v = 0` (real seq scans of all 64
      partitions): 347 tps, 46.1 ms mean latency, and LWLock|LockManager DID appear -- 9 of 159
      non-idle samples, alongside 150 Client|ClientRead.
  CONCLUSION, AND IT IS THE RIGHT ONE TO CARRY FORWARD: partition LWLocks are held for tens of
  instructions, exactly as lesson 10 concluded for content locks, SO THE WORKLOAD WHERE LOCK
  MANAGER CONTENTION MATTERS MOST IS THE ONE WHERE SAMPLING CAN SEE IT LEAST. Anyone sizing
  NUM_LOCK_PARTITIONS from pg_stat_activity is reading an instrument that cannot resolve the
  signal. A LOWER-OVERHEAD SAMPLER IS NOW THE TRACK'S BIGGEST INSTRUMENTATION GAP (see open item 2;
  this is the same gap lesson 10 logged as its own item 2, now independently confirmed). ***

NO SYLLABUS REVISION THIS RUN. Lesson 11's title was taught exactly as written -- LOCKTAG, lock
partitions and the deadlock detector were all three taken in full -- plus the two things lesson 10's
handover assigned by name (the ShareUpdateExclusiveLock argument it had borrowed, and the
LWLock-absence gap it had identified). Lesson 12's title needs no change: this lesson established
exactly the gap it fills (LOCKTAG_TUPLE is a physical address; Lock|transactionid and Lock|tuple
were measured and left unexplained; exercise 4's deadlock ran entirely on LOCKTAG_TRANSACTION
edges), so the strengths/conflict-table/LockTuple framing is right. Part III still begins at lesson
13 and the Part II/III boundary is where the next patch-series re-verification is due.

OPEN ITEMS HANDED FORWARD, in priority order:
(1) *** CONFIRM THE PARTITION ASSIGNMENT IS CONTENT-ADDRESSED. LockHashPartition is the low 4 bits
    of the dynahash hash of a 16-byte tag, so a lock's partition depends on WHAT is locked, not WHO
    locks it. Build 16 relations whose OIDs land in distinct partitions and check whether
    LWLock|LockManager tracks tag distribution rather than client count. Needs a compiled probe
    calling LockTagHashCode -- postgresql-server-dev-16 makes that routine (see the probe-trap note
    in the environment section). ***
(2) THE 40 ms SAMPLING FLOOR, NOW BLOCKING TWO LESSONS. Same gap lesson 10 logged. -DLWLOCK_STATS
    or eBPF on TRACE_POSTGRESQL_LWLOCK_* would turn workload (A)'s zero into a real block count;
    both need a rebuild and neither was attempted. THIS IS THE SINGLE HIGHEST-VALUE
    INFRASTRUCTURE INVESTMENT AVAILABLE TO THIS TRACK and lessons 22-23 will need it too.
(3) A WASTED DeadLockCheck IS COUNTED NOWHERE -- exercise 4's non-victim took 16 exclusive LWLocks
    and walked the graph for nothing. This is now the THIRD instance of the same accounting gap:
    lesson 09's GetVictimBuffer retries, lesson 10's skipped cleanup locks, and this. THREE IS A
    PATTERN AND ARGUABLY A PATCH -- a pg_stat_database or pg_stat_activity counter for
    deadlock-checks-run vs deadlocks-found would be a bounded, defensible first contribution.
(4) FORCE A GENUINE DS_SOFT_DEADLOCK AND CATCH THE REORDERING. Exercise 3 fired early_deadlock in
    ProcSleep instead, so the wait-queue rearrangement path -- the whole TopoSort/ExpandConstraints
    machine -- WAS NEVER OBSERVED EXECUTING, only read. Needs three or more waiters in one queue
    with a reorderable conflict pattern. log_lock_waits will NOT show it; DEBUG_DEADLOCK and
    PrintLockQueue would, and that needs a rebuild (folds into item 2).
(5) MEASURE FastPathTransferRelationLocks AS A FUNCTION OF max_connections. It scans every backend's
    array under every backend's fpInfoLock, so at max_connections = 1000 one ALTER TABLE should take
    ~1000 LWLocks. Time one LOCK TABLE ACCESS EXCLUSIVE at 100 vs 1000 connections.
(6) IS maxPossibleConstraints EXHAUSTION REACHABLE? The source says the proof is unknown. Either
    construct a configuration that hits it or demonstrate the bound is safe.
(7) For lesson 15: rule 4 of storage/buffer/README (hint bits need only a shared content lock) is
    STILL unspent -- lesson 10 left it, lesson 11 did not touch it.

Throwaway tables left by this run (cluster does not persist; names listed only to avoid collisions
within a future run), all correctly prefixed: pg11_fp1..pg11_fp20, pg11_dl, pg11_part and
pg11_part_0..pg11_part_63, in database `pg11lab`. Lesson 12 should use pg12_*.

-- LESSON 12 (2026-11-29) AS TAUGHT ------------------------------------------------------------
Document: 2026/11/2026-11-29-postgres-tuple-locks-locktuple-protocol/README.md (single README,
64 KB, not split -- the four strengths, the delegated conflict table, the infomask encoding, the
multixact and the LockTuple protocol are one vertical slice, and the protocol only makes sense once
you know the lock lives in the tuple. 64 KB is 15 KB too long; see the entry-size note above).

SOURCE PROVENANCE, AND THE NEW METHOD: `apt-get source postgresql-16` for the sixth run in a row,
16.15-0ubuntu0.24.04.1, same build the cluster runs; deb-src had to be re-enabled again
(`sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/ubuntu.sources`, apt-get
update). Series is STILL 14 (unchanged from 2026-11-28) and the per-file check passed: access/heap/
README.tuplock, heapam.c, include/access/{heapam,htup_details,multixact}.h, storage/lmgr/lmgr.c,
access/transam/multixact.c, include/nodes/lockoptions.h, include/storage/lock.h and
executor/nodeLockRows.c are ALL UNTOUCHED.
*** AND THEN THE STRONGER CHECK, WHICH IS THE METHODOLOGICAL FINDING OF THE RUN: git blob SHAs
computed locally (sha1("blob <len>\0" + bytes)) and compared against upstream's, read out of
mcp__github__get_file_contents DIRECTORY LISTINGS with fields:["name","sha"] -- no file content
enters the context. SIX FILES MATCHED upstream REL_16_15 = 7d3e000c5961a544302072058a1184e9a588837b
BYTE FOR BYTE: README.tuplock 16f7d78b, heapam.c b2516535, heapam.h edf8ec69, htup_details.h
e01f4f35, multixact.h 246f757f, lmgr.c 682ebcdb. Two tool calls for two whole directories. This is
strictly better than inferring identity from a patch list AND it yields the permalinks the Sources
section needs. USE IT EVERY RUN. ***
Files read IN FULL: access/heap/README.tuplock (233 lines). Read in part: access/heap/heapam.c
(10,793 lines: tupleLockExtraInfo at 144-173, the LOCKMODE_from_mxstatus / TUPLOCK_from_mxstatus /
LockTupleTuplock macros at 175-189, MultiXactStatusLock[] at 224-232, get_mxact_status_for_lock at
4330, heap_lock_tuple's first_time block at 4484-4557, the four require_sleep escape hatches at
4560/4642/4666/4709, the wait dispatch at 4764-4830, XLOG_HEAP_LOCK + out_locked/out_unlocked +
UnlockTupleTuplock at 5035-5065, heap_acquire_tuplock at 5080, DoesMultiXactIdConflict at
7682-7750), include/access/htup_details.h (811 lines: 187-272), include/access/multixact.h (165
lines: 36-66), include/nodes/lockoptions.h (341-line heapam.h was skimmed; lockoptions 21-59),
storage/lmgr/lmgr.c (1308 lines: LockTuple/ConditionalLockTuple/UnlockTuple 563-612,
XactLockTableWait 648-737), access/transam/multixact.c (3601 lines: MultiXactIdExpand 453-512),
include/storage/lock.h (SET_LOCKTAG_TUPLE 217-224).

*** THIS RUN HAD A CLUSTER AND EVERY number is measured. *** PostgreSQL 16.15
(Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, gcc 13.3.0, Linux 6.18, ext4, 2 vCPU / 8 GB RAM, ~31 GB
free. shared_buffers 128 MB, block_size 8192, deadlock_timeout 1000 ms, max_locks_per_transaction
64, wal_level replica, log_lock_waits OFF (not needed this run). Extension: pageinspect ONLY.
Database `pg12lab`.
ENVIRONMENT FACTS, ALL REUSABLE:
(a) Recipe C again, FIFTH run in a row: pg_lsclusters showed "16 main" present and DOWN,
    `pg_ctlcluster 16 main start` was the ONLY setup step. CHECK pg_lsclusters FIRST, ALWAYS.
(b) *** THE SINGLE MOST USEFUL HARNESS FINDING: FOR A 2-SESSION CONFLICT TEST YOU DO NOT NEED THE
    TWO-FIFO RIG. A backgrounded `psql -c "BEGIN; <lock>; SELECT pg_sleep(N); COMMIT;" &` as the
    holder, plus `psql -c "SET lock_timeout='1200ms'; BEGIN; <lock>; COMMIT;"` as the tester, with
    a timeout read as CONFLICT, measured the WHOLE 16-cell matrix in one shell loop. Much simpler
    than lesson 11's fifo rig, which is still the right tool when you need an exact INTERLEAVING
    rather than just a conflict verdict. ***
(c) Scripts must live in /var/tmp/lab chmod 777 AND be chown'd to postgres (`chown postgres x.sh;
    sudo -u postgres bash /var/tmp/lab/x.sh`). The scratchpad path is NOT readable by postgres.
(d) *** pg_control_checkpoint() IS STALE UNTIL YOU CHECKPOINT. next_multixact_id / next_multi_offset
    come from the last checkpoint RECORD, not live shared memory. Reading them without a CHECKPOINT
    before and after makes a multixact experiment look like it consumed NOTHING (it reported
    next_mxid=1 while mxid 8 existed). CHECKPOINT; read; work; CHECKPOINT; read. ***
(e) No debug symbols still (postgresql-16-dbgsym not in the Ubuntu 24.04 archive, lesson 09's
    finding holds) -- AND THIS LESSON DID NOT NEED ONE, see the pg_locks trick below.

TOOK, and must not be re-taught:
- *** THE HEADLINE: THERE IS NO TUPLE-LOCK CONFLICT TABLE IN THE SOURCE. README.tuplock prints a
  4x4 triangle but no such array exists. tupleLockExtraInfo[] (heapam.c:144-173) maps the four
  LockTupleModes onto FOUR HEAVYWEIGHT MODES -- AccessShareLock, RowShareLock, ExclusiveLock,
  AccessExclusiveLock -- and DoLockModesConflict() (lesson 11's conflictTab) answers every
  question. Call sites: heapam.c:5441 (test_lockmode_for_conflict) and 7721
  (DoesMultiXactIdConflict). ***
- *** AND THE STRUCTURAL PAYOFF, WHICH DISCHARGES LESSON 11'S NON-MONOTONE FINDING: the four chosen
  masks NEST. 0x100 (AccessShare) subset 0x180 (RowShare) subset 0x1fc (Exclusive) subset 0x1fe
  (AccessExclusive). So the tuple-lock hierarchy IS a genuine total order
  KEY SHARE < SHARE < NO KEY UPDATE < UPDATE, carved out of a table that has none, by skipping
  exactly modes 3,4,5,6 -- the ones whose masks do not nest. Expanding the nesting reproduces
  README's triangle cell for cell. COROLLARY: the numeric `TUPLOCK_from_mxstatus(m) >= mode`
  comparison at heapam.c:4490 IS SOUND HERE, where lesson 11's structurally identical
  `(mode) < ShareUpdateExclusiveLock` in EligibleForRelationFastPath was only a happy accident.
  Same idiom, two layers apart, legitimate once. ***
- *** THE MEASUREMENT TRICK WORTH MORE THAN THE LESSON: tupleLockExtraInfo[].hwlock IS READABLE OUT
  OF pg_locks WITH NO DEBUGGER. A blocked tuple-lock waiter's pg_locks row has locktype='tuple' and
  mode = the heavyweight mode it asked for. Four runs gave AccessShareLock / RowShareLock /
  ExclusiveLock / AccessExclusiveLock in order, i.e. the array, read from a catalog view. Generalise
  this: ANY static table that feeds a LOCKMODE is observable this way. ***
- THE 16-CELL CONFLICT MATRIX, MEASURED LIVE, 16/16 matching README.tuplock and docs Table 13.3.
  Symmetric and monotone.
- *** LESSON 10'S AND 11'S WAIT-EVENT IOU IS NOW FULLY PAID, AND THE ANSWER IS A DIVISION OF LABOUR:
  `Lock | transactionid` IS THE ONE BACKEND AT THE HEAD OF THE LINE (it HOLDS LOCKTAG_TUPLE,
  granted, and waits on LOCKTAG_TRANSACTION ShareLock, not granted); `Lock | tuple` IS EVERYONE
  QUEUED BEHIND IT. Measured at 1:8 in a single pg_locks+pg_stat_activity snapshot: pid 1058 holds
  transactionid|ExclusiveLock on its own xid (XactLockTableInsert); pid 1062 holds
  tuple|AccessExclusiveLock granted AND transactionid|ShareLock NOT granted; pids 1067-1095 want
  tuple|RowShareLock, 8 of them, not granted. page=0 tuple=8 -- lesson 11's physical address,
  attributed. ***
- *** AND IT EXPLAINS LESSON 11'S EXERCISE 4 EXACTLY: with only TWO participants neither ever queues
  for a ticket a third party holds, so both deadlock edges are LOCKTAG_TRANSACTION and no tuple edge
  exists. TUPLE EDGES REQUIRE THREE OR MORE CONTENDERS FOR ONE ROW. ***
- XactLockTableWait (lmgr.c:689-725) is `LockAcquire(ShareLock)` IMMEDIATELY FOLLOWED BY
  `LockRelease` ON THE NEXT LINE, return value discarded. The heavyweight manager is being used as
  A CONDITION VARIABLE WITH A 4-BILLION-ELEMENT NAMESPACE AND FREE DEADLOCK DETECTION. The for(;;)
  around it is the subtransaction fixup: SubTransGetTopmostTransaction + pg_usleep(1000L) from the
  second iteration on.
- THE TWO LEVELS AND WHY: README.tuplock's capacity argument (locks can't live in shared memory --
  lesson 11 bisected the pool at ~12,900 entries) and its FAIRNESS argument for level 2, which is
  the ONLY reason LockTuple exists. The 4-line protocol quoted. "at most one tuple-level lock will
  be held or awaited per backend at any time" is enforced STRUCTURALLY by UnlockTupleTuplock at
  heapam.c:5062 running on every exit path before return -- not by a counter.
- THE FOUR require_sleep ESCAPE HATCHES (heapam.c:4560 KeyShare/!KEYS_UPDATED, 4642
  Share/LOCKED_ONLY/!EXCL, 4666 NoKeyExclusive/!DoesMultiXactIdConflict, 4709 sole plain locker) and
  the TWO DELIBERATE QUEUE-SKIPS: skip_tuple_lock on upgrade (heapam.c:4501, justified in
  README.tuplock as deadlock avoidance -- an upgrader JUMPS THE QUEUE) and the first_time
  already-strong-enough switch, whose LockTupleExclusive case has to read HEAP_KEYS_UPDATED out of
  t_infomask2 inside a lock-strength test.
- *** THE ENCODING, MEASURED WITH pageinspect: HEAP_LOCK_MASK IS 0x0050 -- TWO NON-ADJACENT BITS
  (0x10 KEYSHR, 0x40 EXCL) -- AND BIT-VALUE ORDER IS NOT STRENGTH ORDER. 0x10 KEY SHARE (weakest),
  0x50 SHARE (= BOTH bits, the 4th code point), 0x40 EXCL, 0x00 none-or-pg_upgraded. Rows 11-14 of
  pg12_t under the four strengths: t_infomask 0x192 / 0x1d2 / 0x1c2 / 0x1c2. FOR UPDATE AND FOR NO
  KEY UPDATE ARE BYTE-IDENTICAL IN t_infomask; the ONLY difference in the entire tuple is
  HEAP_KEYS_UPDATED 0x2000 in t_infomask2 (numerically the same value as HEAP_UPDATED 0x2000 in
  t_infomask, different word). t_xmax = 776, the LOCKER's xid, in the field a deleter would use;
  HEAP_XMAX_LOCK_ONLY 0x80 is the only separator. *** AND: t_ctid POINTS AT EACH ROW'S OWN LINE
  POINTER ON ALL FOUR -- A LOCK CREATES NO NEW TUPLE VERSION. That is the one row-level write in
  PostgreSQL that is a true in-place update of a live tuple. ***
- MultiXactStatus is SIX values (multixact.h:40-53), not four, because a multi can hold an UPDATER;
  ISUPDATE_from_mxstatus is just `status > MultiXactStatusForUpdate`. The round trip is two tables:
  tupleLockExtraInfo[].lockstatus/.updstatus out (get_mxact_status_for_lock elog(ERROR)s on the two
  -1 cells) and MultiXactStatusLock[] back, 6 -> 4 and LOSSY BY DESIGN -- an updater and a locker at
  the same strength collapse, because for conflict purposes they are the same. The ISUPDATE
  distinction survives only in DoesMultiXactIdConflict, which ignores an ABORTED UPDATER but demands
  TransactionIdIsInProgress for a mere locker (heapam.c:7724-7735).
- *** MULTIXACT FORMATION MEASURED: three lockers (2 keysh + 1 sh) on pg12_t row 5 gave t_xmax = 8,
  mask 0x11d2, is_multi t, lockbits 0x50, and pg_get_multixact_members('8') = {777 keysh, 778 keysh,
  779 sh}. LIVE XIDS WERE 777-779, SO t_xmax=8 IS A MULTIXACTID FROM A SEPARATE COUNTER THAT IS
  ALSO A PERFECTLY PLAUSIBLE FROZEN-ERA XID. One 32-bit field, two namespaces, one discriminator
  bit. The lockbits are the STRONGEST MEMBER's strength -- a conservative summary that is never
  weakened as members finish, which is why the cheap infomask tests are documented as "useful when
  the XMAX is not a MultiXactId" and why the contended case always falls through to the member
  scan. Cost of a stale summary is WORK, not a wrong answer. ***
- *** THE QUADRATIC RESULT, AND IT IS THE BEST PRODUCTION-RELEVANT FINDING OF THE LESSON:
  MULTIXACT MEMBER CONSUMPTION IS N(N+1)/2 - 1. MultiXactIdExpand (multixact.c:453-512) DOES NOT
  APPEND -- it reads every existing member, builds an array one longer, and calls
  MultiXactIdCreateFromMembers, i.e. A BRAND-NEW MULTIXACT EVERY TIME. MEASURED: 8 sessions taking
  FOR KEY SHARE on ONE row consumed 7 MULTIXACT IDS AND 35 MEMBER SLOTS (next_mxid 32->39,
  next_member_offset 107->142) where a single 8-member multi would be 1 id and 8 slots. 35 =
  2+3+4+5+6+7+8 exactly. SO WHAT EXHAUSTS pg_multixact/members IS THE WIDTH OF THE WIDEST CONTENDED
  ROW, SQUARED -- not the transaction rate. 100 concurrent FK checks on one row = 99 ids and 5,049
  slots. NOTHING COUNTS THIS; next_multi_offset moves and nothing attributes the movement. ***
- *** THE NEGATIVE RESULT, AND IT CONTRADICTS THE PLAIN READING OF README.tuplock: THE
  ANTI-STARVATION GUARANTEE DOES NOT COVER NON-CONFLICTING LOCKERS. README says "a steady stream of
  share-lockers can easily block an exclusive locker forever" and that LockTuple prevents it -- but
  the qualifier "if there is any conflict" tests against THE XMAX ALREADY RECORDED IN THE TUPLE, not
  against the queue. An incoming FOR KEY SHARE at a tuple whose lockers are all non-key-updating
  hits the escape hatch at heapam.c:4582 and RETURNS BEFORE heap_acquire_tuplock IS REACHED, so it
  CANNOT queue behind the waiting exclusive locker. MEASURED: incumbent FOR KEY SHARE holding 8 s,
  one FOR UPDATE waiter holding tuple|AccessExclusiveLock, then 8 FOR KEY SHARE arrivals at 250 ms
  intervals -> ZERO backends on Lock|tuple, FOUR weak lockers holding the row simultaneously, the
  multixact grown to NINE members, and the FOR UPDATE acquired LAST at +4.604 s after the whole
  stream. Change the incumbent to FOR NO KEY UPDATE (so HEAP_XMAX_EXCL_LOCK is set and the incoming
  FOR SHAREs genuinely conflict) and the mechanism works as advertised: 8 waiters on Lock|tuple, the
  exclusive locker first out. THE GUARANTEE IS CONDITIONAL ON THE RECORDED XMAX CONFLICTING WITH THE
  ARRIVING REQUEST, AND AN FK WORKLOAD IS PRECISELY THE CASE WHERE IT DOES NOT. Honest limit: 9
  contenders on 2 vCPU, and the acquisition timestamps come from separate shell processes so their
  mutual order resolves only to ~1 ms -- THE WAIT-EVENT COUNTS ARE THE STRONG EVIDENCE, the ordering
  is corroboration. ***
- *** WAL COST, MEASURED AND THEN CONFIRMED WITH pg_waldump: ONE XLOG_HEAP_LOCK RECORD PER LOCKED
  ROW, NOT PER PAGE. 54 bytes, 56 after 8-byte alignment. 1,000 rows: FOR SHARE / FOR NO KEY UPDATE
  / FOR UPDATE all 56,208 bytes (56.2 B/row) -- STRENGTH DOES NOT MATTER, it is the same record with
  different infobits. A PLAIN SELECT OVER THE SAME ROWS: 0 BYTES. The 148.2 B/row outlier on the
  first pass was FULL-PAGE IMAGES after the CHECKPOINT and vanished on every later pass: 5 rows on
  one page cost 8,544 bytes right after a checkpoint (first record 59/8231 with FPW) and 320 bytes
  for the next 5 rows on the SAME page with no checkpoint between. pg_waldump prints the encoding
  by name: `infobits: [LOCK_ONLY, EXCL_LOCK, KEYS_UPDATED]`. THE DOCS SAY LOCKING "MIGHT CAUSE A
  DISK WRITE"; THIS IS THE NUMBER. ***
- FK CHECK = FOR KEY SHARE, MEASURED: one child INSERT left lockbits 0x10 / lock_only t on the
  parent row; `UPDATE parent SET hits=hits+1` (non-key) PASSED with no block; `UPDATE parent SET
  id=99` (key) BLOCKED with "ERROR: canceling statement due to lock timeout / CONTEXT: while
  updating tuple (0,2)" -- and note (0,2) not (0,1), because the non-key UPDATE had already made a
  second version in the page (lesson 07's HOT chain). 2,000 FK-checked child inserts on one hot
  parent row = 267,344 WAL bytes and the parent's xmax became a multixact.
- Commit 0ac5ad51 "Improve concurrency of foreign key locking" (Alvaro Herrera, 2013-01-23, 107
  files, +6,036/-1,500) FETCHED THIS RUN via the pgsql-committers announcement; it is the design
  document. Quoted: the two new modes and "the whole point of this patch"; that multixacts must now
  persist across crashes because they can represent updates; that HeapTupleSatisfies routines "might
  need to look up MultiXact values (i.e. possibly do pg_multixact I/O)" -- SO A VISIBILITY CHECK CAN
  NOW DO I/O, WHICH IT COULD NOT BEFORE 9.3, AND THAT IS LESSON 14'S INHERITANCE; and that locking a
  previously-updated tuple marks future versions too, with "as many [WAL records] as updated copies
  of the tuple there exist."
- LOCKTAG_TUPLE IS A LOCK ON A SLOT, NOT A ROW, and is correct ONLY because its lifetime is one
  heap_lock_tuple call -- the retry loop re-reads the tuple and takes a NEW ticket at the new
  address if the row moved. Lesson 11's physical-address problem statement is thereby RESOLVED, not
  by fixing the tag but by bounding its lifetime.
- HEAP_LOCKED_UPGRADED() is 2013 scar tissue still in the hot path: IS_MULTI + LOCK_ONLY + NEITHER
  lock bit means a 9.2-era share lock that came through pg_upgrade, and DoesMultiXactIdConflict
  returns false for it at line 7690 BEFORE READING A SINGLE MEMBER.

NOT VERIFIED THIS RUN, stated as such in the lesson: heap_lock_updated_tuple_rec() was READ, NOT
EXECUTED (the one-record-per-surviving-version claim is quoted from the commit message, not
measured); the skip_tuple_lock upgrade path was never reached; and InplaceUpdateTupleLock --
README.tuplock's last three sections, where systable_inplace_update_begin() uses LOCKTAG_TUPLE on
pg_class/pg_database rows as an alias for ExclusiveLock -- is A SECOND, UNRELATED USER OF THE SAME
LOCK TAG and was not touched at all. That last one is worth knowing because those acquire and
release per row OUTSIDE heap_lock_tuple, which complicates the tidy "one tuple lock per backend"
story.

NO SYLLABUS REVISION THIS RUN. Lesson 12's title was taught exactly as written -- the four
strengths, the conflict table (whose real answer is that it is delegated), and the
LockTuple/XactLockTableWait protocol -- plus the two things lesson 11's handover assigned by name
(LOCKTAG_TUPLE's physical address, and the Lock|tuple / Lock|transactionid split). Part II is
closed. Lesson 13's title needs no change. The Part III/IV boundary (lesson 20) is where the next
patch-series re-verification is due, since lesson 12 did Part III's early.

OPEN ITEMS HANDED FORWARD, in priority order:
(1) *** MEASURE THE UPDATE-CHAIN WAL MULTIPLIER. Hold a repeatable-read snapshot to stop pruning,
    update one row N times from separate committed transactions, then FOR KEY SHARE it and count
    XLOG_HEAP_LOCK records with pg_waldump. Expect N. This is the cheapest high-value experiment
    available (one hour, no rebuild) and it closes the one quoted-not-measured claim in lesson 12.
    Fits lesson 13 or 15. ***
(2) INSTRUMENT MULTIXACT EXPANSION RATE. next_multi_offset moves and nothing attributes it. This is
    now the FOURTH instance of the same accounting gap: lesson 09's GetVictimBuffer retries, lesson
    10's skipped cleanup locks, lesson 11's wasted DeadLockChecks, and this. FOUR IS NOT A PATTERN,
    IT IS A THESIS -- a pg_stat_database patch adding counters for work-done-vs-work-useful across
    these four sites would be a coherent, bounded first contribution, and lesson 12's quadratic
    result is the strongest motivating case.
(3) QUANTIFY THE STARVATION PROPERLY. Parameterise arrival rate lambda for the FOR KEY SHARE stream
    and measure the FOR UPDATE wait-time distribution against it. Prediction: wait time diverges as
    the mean inter-arrival gap approaches the mean hold time, with NO queue visible in
    pg_stat_activity at any point. This is a real, defensible bug report if it holds.
(4) REACH skip_tuple_lock AND SEE IF AN UPGRADER OVERTAKES A WAITING EXCLUSIVE LOCKER. Needs a
    three-party interleaving and the two-fifo rig. If it does overtake, that is a SECOND fairness
    hole with a different cause from (3).
(5) THE 40 ms SAMPLING FLOOR, NOW BLOCKING THREE LESSONS (10, 11, 12). -DLWLOCK_STATS or eBPF on
    TRACE_POSTGRESQL_LWLOCK_*; both need a rebuild. Lessons 22-23 will need it too.
(6) Carried unchanged from lesson 11: confirm the partition assignment is content-addressed (needs a
    compiled probe calling LockTagHashCode); force a genuine DS_SOFT_DEADLOCK and catch the
    reordering; measure FastPathTransferRelationLocks vs max_connections; decide whether
    maxPossibleConstraints exhaustion is reachable.
(7) For lesson 15: rule 4 of storage/buffer/README (hint bits need only a shared content lock) is
    STILL unspent -- lessons 10, 11 and 12 all left it. Lesson 15 is three lessons away; it is now
    the oldest unspent reservation in the track.

Throwaway tables left by this run (cluster does not persist; names listed only to avoid collisions
within a future run), all correctly prefixed: pg12_t, pg12_wal, pg12_mx, pg12_parent, pg12_child, in
database `pg12lab`. Lesson 13 should use pg13_*.

-->

## Completed Subjects

### JanusGraph Codebase — 28 lessons, 2026-10-30 to 2026-11-26 (capstone 2026-11-27)

Bottom-up deep dive through the JanusGraph source at pinned commit `a59ae8d8` (2026-10-28), in six
parts: the storage contract (01-07), graph ⇄ bytes (08-13), the write path (14-18), the read path
(19-22), Gremlin integration (23-24), and schema, mixed indexes and production backends (25-28).
Sessions 01-04 ran in `contributor-reading` mode and shipped with their `## My Notes` half as the
untouched template; the mode switched to `lesson` on 2026-11-03 and the 24 carried questions were
settled as the syllabus reached them. **Sessions 01-04's `## My Notes` remain Aryant's to fill at
any time and must never be edited by a run.** Capstone:
[`2026/11/2026-11-27-janusgraph-capstone/README.md`](2026/11/2026-11-27-janusgraph-capstone/README.md).

The full 28-item syllabus, the session log, and the `Verified by lesson 26/27/28` fact blocks are
preserved in this file's git history, in the commit immediately preceding the 2026-11-27 capstone
commit. The lesson documents themselves are indexed in the root [`README.md`](README.md), which is
the real record of what was taught. **The track's actual deliverable is the PR-candidate register**,
which was deliberately not archived and stays live at
[`tracks/janusgraph-registers.md`](tracks/janusgraph-registers.md) (candidates 1-64, frozen, plus
the "Still open, and who owns it" ledger) and
[`tracks/janusgraph-registers-2.md`](tracks/janusgraph-registers-2.md) (65-83, next free 84).

**Closing summary.** A property graph folded onto one sorted row per vertex, where every graph
concept is an encoding decision and the only distributed-systems machinery exists because a mixed
index commits *after* storage. Atomicity is **borrowed**, once: `PRIMARY_SUCCESS` is written inside
the storage mutation so it can serve as evidence that the storage write landed — and on default CQL
that loan does not clear, because the log is a different store in a different partition written by
a different unlogged batch. Repair is therefore **re-derivation from the edgestore, never a replay
of the log**, which is what makes it idempotent, convergent, order-free and correct even when the
log entry is wrong. The track's best transferable idea is the three-way idempotence taxonomy —
assignment, accumulation, delivery — whose dividing line has nothing to do with distribution. And
its honest qualification: **28 lessons, 20 outstanding experiments, and not one run ever executed
JanusGraph.**

### SQLite Internals — 33 lessons, 2026-09-16 to 2026-10-18 (capstone 2026-10-19)

Sequential deep dive through `btree.c`, `pager.c`, `wal.c`, the compiler and the VDBE, in five
parts: the on-disk format and the b-tree layer (01–13), the pager, journals and VFS (14–18),
write-ahead logging (19–20), the SQL compiler and bytecode engine (21–28), and operational and
advanced topics (29–33). Capstone:
[`2026/10/2026-10-19-sqlite-capstone/README.md`](2026/10/2026-10-19-sqlite-capstone/README.md).

The full 33-item syllabus, with every lesson title as taught, is preserved in this file's git
history — the last commit carrying it is the one recorded in
[`TRACK-ARCHIVE.md`](TRACK-ARCHIVE.md) under row "31 – 33". The lesson documents themselves are
indexed in the root [`README.md`](README.md), which is the real record of what was taught.

**Closing summary.** One file, one writer, a bytecode interpreter in the middle, tests instead of
types. The commit point is a filesystem operation (`unlink("-journal")` in rollback mode, a frame
header with a nonzero commit counter in WAL mode). The planner's cost channel is 10 bits wide.
And `quick_check` is a *weaker* check at nearly the same I/O as `integrity_check`, blind to index
key order — the single most useful operational fact the track produced.
