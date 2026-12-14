<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 27
resume-at: 28
paused-tracks: none
run-playbook: tracks/postgresql-run-playbook.md (container, tooling and measurement traps; created
  2026-12-06 out of the "Notes For The Next Run" section, which had grown to 214 lines. READ IT
  BEFORE MEASURING AND UPDATE IT IN THE SAME PUSH WHEN YOU LEARN SOMETHING ABOUT THE ENVIRONMENT.)
source-pin: **LESSON 27 (2026-12-14) VERIFIED THE WHOLE OF src/backend/replication/logical,
  src/backend/replication/pgoutput AND src/include/replication ACROSS BOTH TAGS. The 16.16 pinned
  commit is `c0534eb02de050ac1035ad7b3ad7c3f02980f153`, and the local apt-get source tree hashed
  BYTE-EQUAL to it for all twelve files checked, so the local tree IS upstream 16.16 (walsender.c
  re-confirmed at `37b45d8d`, matching lesson 26).** EQUAL AT BOTH TAGS, so 16.16 line numbers
  describe the running 16.15 binary exactly: **logicalfuncs.c `55a24c02`, proto.c `504f94d4`,
  message.c `c5de14af`, origin.c `b0255ffd`, launcher.c `a49c6648`, tablesync.c `66a2cf6d`,
  applyparallelworker.c `2495ad56`**, and headers **output_plugin.h `3ac67293`, logical.h `61471fce`,
  snapbuild.h `f49b941b`, decode.h `14fa921a`, logicalproto.h `c5be981e`, message.h `6ce7f203`,
  origin.h `53135109`, pgoutput.h `b4a80154`, worker_internal.h `343e7818`**. **DIFFER, with band
  tables built from the separating commits' @@ headers (16.15 = 16.16 MINUS the offset):**
  **reorderbuffer.c** (16.16 `0ea60493` / 16.15 `11a131ea`, 5572 -> 5456 lines; **0** below L236,
  **2** over L244-2377, **5** over L2388-3078, **109** over L3189-3394, **115** over L3416-3420,
  **116** from L3428); **decode.c** (`f41d54ab` / `a591bf08`, 1304 -> 1297; **0** below L830,
  **MINUS 1** over L837-860, **7** from L877); **logical.c** (`0767999e` / `ce7f7143`, 2083 -> 2057;
  **0** below L42, **1** from L49, **34** from L145, **26** from L244); **reorderbuffer.h**
  (`02dfbd21` / `1606e0ea`, 783 -> 773; **0** below L149, **4** over L161-162, **5** over L170-731,
  **9** over L742-744, **10** from L752); **pgoutput.c** (`ad13f58e` / `210d49a2`, 2436 -> 2433;
  **0** below L310, **1** over L317-334, **0** over L335-1912, **3** from L1913); **snapbuild.c**
  (`b7502b74` / `6c49dda7`, 2228 -> 2228, ONE line-count-preserving hunk @@ -862,7 +862,7 @@ so
  **its line numbers are IDENTICAL at both tags**). The separating commits are `ff5ba5f1`,
  `e8d07931` (reorderbuffer.c), `07963803` (logical.c), `e8191e13` + `feb97591` (pgoutput.c).
  **WHAT LESSON 27 DID NOT DO, AND THE NEXT RUN SHOULD NOT ASSUME IT DID: no spot check of the
  mapped lines against a recovered 16.15 file.** Only the net totals were checked against the line
  counts (all six agree). That is weaker than lesson 26's nineteen spot checks and is stated in the
  entry's Provenance section rather than glossed. **The cheap win worth repeating: `list_commits`
  with `path=<file>` at BOTH tags plus `get_commit detail:"full_patch"` with a SMALL `perPage` to
  page straight to the source files gives you the band table AND the reason, without fetching one
  byte of a 164 KB file** -- lesson 27 built six band tables this way in five calls.
  **PREVIOUSLY, LESSON 26 (2026-12-13) VERIFIED THE WHOLE OF src/backend/replication AND
  src/include/replication ACROSS BOTH TAGS, AND BUILT BAND TABLES FOR THE THREE FILES THAT DIFFER.**
  Equal at BOTH tags, so their 16.16 line numbers describe the running 16.15 binary exactly:
  **walreceiverfuncs.c `e116e4a3`, syncrep.c `2455841d`, slotfuncs.c `612bdd99`,
  replication/README `8fcd78da`**, and ALL FIVE headers -- walsender.h `9df7e50f`,
  walsender_private.h `48e1bd1a`, walreceiver.h `62067468`, slot.h `96e9181a`, syncrep.h `0aec4cb1`.
  **DIFFER, with band tables built by diff and ALL NINETEEN spot checks landing:**
  **walsender.c** (16.16 `37b45d8d` / 16.15 `fcf22b7c`, 6 hunks, 16.15 = 16.16 **-3** from L347,
  **-6** from 871, **-8** from 1377, **-11** from 1776, **-10** from 1909, **-50** from 3526);
  **walreceiver.c** (`c95f0e88` / `2da915aa`, 2 hunks, **-1** from L204, **-9** from 480);
  **slot.c** (`47769c1d` / `2034722f`, 1 hunk, **-8** from L640). Recovered sizes: 118,038 / 49,443 /
  63,087 bytes. **xlog.c `a3aa997b` and xlogrecovery.c `2bc615a6` re-confirmed equal to the local
  tree from a src/backend/access/transam listing taken WITH html_url**, which also re-confirmed
  clog.c `4a431d58`, generic_xlog.c `6e747bf1`, rmgr.c `7d67eda5`, xloginsert.c `258cbd70`,
  xlogreader.c `452fdc06`, xlogutils.c `2352dcd6`, xlogfuncs.c `5044ff06`, transam/README `6de23787`.
  **AND THE PROVENANCE WORK PAID FOR ITSELF THIS TIME: `list_commits` on walsender.c at each tag
  pinned exactly two commits between the releases, and one of them is `2ac618d7`, "Fix lost wakeups
  in physical WAL senders" -- a REAL BUG PRESENT IN THE RUNNING 16.15 BINARY** (physical walsenders
  can sleep with WAL waiting, stalling synchronous commits for up to min(wal_sender_timeout/2,
  wal_receiver_status_interval) = 10 s). The other is `078110c0` (use-after-free cleanup).
  **Always run list_commits on a differing file's path at both tags -- the commit list is sometimes
  the most interesting thing in the lesson.**
  **LESSON 25 (2026-12-12) ADDED FOUR BYTE-EQUAL-AT-BOTH-TAGS FILES AND TWO NEW BAND
  TABLES, AND CORRECTED THE BAND FORMULA ITSELF.** Byte-equal at BOTH tags, so their 16.16 line
  numbers describe the running 16.15 binary exactly: **xlogutils.c `2352dcd6`** (the file the
  per-page LSN comparison lives in), **xlogutils.h `d0545248`**, **generic_xlog.c `6e747bf1`**;
  xloginsert.c `258cbd70` re-confirmed a third time. **DIFFER, with band tables built by diff and
  spot-checked line-for-line:** xlogrecovery.c (16.16 `2bc615a6` / 16.15 `512abcc6`, 3 hunks, 16.15
  = 16.16 **-6** from L328, **-7** from L2137, **-33** from L4482) and xlogreader.c (16.16
  `452fdc06` / 16.15 `6db8dc00`, 12 hunks, 16.15 = 16.16 **-3** from L174, **-2** from L1613).
  heapam.c ALSO differs (`52999bd0` / `b2516535`) and lesson 25 dropped it rather than diff a 342 KB
  file; pruneheap.c `95c3128a`, visibilitymap.c `2e18cd88`, vacuumlazy.c `9fa88960`, clog.c
  `4a431d58`, rmgr.c `7d67eda5` and transam/README `6de23787` are all equal at both tags if a later
  lesson wants them. **THE FORMULA CORRECTION, which cost three failed spot checks: the per-band
  offset is `(o+ol)-(n+nl)` ASSIGNED, NOT ACCUMULATED.** `off += (o+ol)-(n+nl)` double-counts the
  start offset and gave -13 where the truth is -7. Lesson 24's xlog.c table is unaffected because it
  lists absolute per-band values, which is what that expression already is.
  **LESSON 24 (2026-12-11) FINISHED THE JOB: THE xlog.c LINE MAP IS NOW AN EXACT BAND
  TABLE AND NO OFFSET RULE SHOULD EVER BE CARRIED FORWARD AGAIN.** Lesson 24 re-ran the recovery
  (blob `d9a2ce5e` / 298,002, verified) and took the complete `@@` header list rather than the
  first few: **ten hunks, and the drift is NOT monotonic.** 16.16 line -> add: **+0** below 628,
  **+1** from 628, **+2** from 2460, **+3** from 2494, **+4** from 2871, **+6** from 5350,
  **+5** from 5404 *(a hunk that ADDS a line, so the drift goes BACKWARD here — this is precisely
  why lesson 22's "add 1 everywhere" rule was wrong)*, **+6** from 5833, **+7** from 7338,
  **+8** from 8131. **CreateCheckPoint and CheckPointGuts are all in the +6 band.** Seven
  spot-checks against the recovered file landed exactly. Lesson 23's hunk starts (634/2466/2500/
  2875/8273) were read off the OLD file's numbering and are superseded by the list above, which is
  in 16.16 numbering. **THE METHOD IS THE DURABLE PART: fetch the older tag's file, let the
  oversized result persist, strip the `[Resource from github at ...] ` prefix, HASH IT AGAINST THE
  TAG LISTING, then `diff -u` and read the `@@` headers.** One call per file. Lesson 23 also
  settled xact.c
  (differs at `91dbfcc0`, but all four hunks start at line 2378, so **the whole commit path
  L1283-L1530 is byte-identical in both releases**) and procarray.c (differs at `c81c32d0`, ONE
  hunk `@@ -2568,8 +2568,13 @@`, so everything below shifts by -5 and MinimumActiveBackends at
  3500 is 3495). Lesson 23 re-verified byte-equal AT BOTH TAGS: syncrep.c `2455841d`,
  walwriter.c `266fbc23`, lwlock.c `59bbec7d`, lwlocknames.txt `6c7cf6c2`, xact.h `7d3b9446`,
  xlog.h `287b8af4`, xlogfuncs.c `5044ff06`.
  **THE OLDER COMMIT-READING METHOD, kept because it tells you WHY a file changed rather than just
  where:** `list_commits` with `path=src/backend/access/transam/xlog.c` gives `2a04624d` as the
  newest commit at REL_16_15 and `889df21e` at REL_16_16, so EXACTLY TWO commits separate them: `f0089b76` (+4/-3,
  hunks at old lines 5410 and 7426, both restartpoint/recovery code) and `889df21e` (+0/-9,
  removing `static TimeLineID LocalMinRecoveryPointTLI;` and its eight assignments — only ONE
  deleted line, at old line 631, lies above `XLogInsertRecord`). **Use `get_commit` with
  `detail: "full_patch"` on a small backpatch commit to locate hunks — it is cheap and it beats
  guessing.** Lesson 22 re-verified byte-equal at BOTH tags: xloginsert.c `258cbd70`,
  xloginsert.h `31785dc5`, transam/README `6de23787`, lwlock.c `59bbec7d`; plus xlogrecord.h
  `f355e08e` and xlog.h `287b8af4` against the REL_16_15 listing, and hashovfl.c `39bb2cb9`
  against REL_16_16 only. Ubuntu source
  package postgresql-16 **16.16-0ubuntu0.24.04.1**. The old pin, 16.15-0ubuntu0.24.04.1, which
  lessons 07-20 all read and which is still the build the pre-installed cluster runs, **HAS LEFT THE
  UBUNTU ARCHIVE**: `apt-get source postgresql-16=16.15-0ubuntu0.24.04.1` now fails with
  `E: Can not find version`. `apt-cache policy` reports Installed 16.15, Candidate 16.16. So the
  source tree and the running server are DIFFERENT RELEASES from lesson 21 onward, and every cited
  file must be blob-compared against **BOTH** upstream tags, not one. Upstream REL_16_16 =
  c0534eb02de050ac1035ad7b3ad7c3f02980f153; REL_16_15 = 7d3e000c5961a544302072058a1184e9a588837b.
  Lesson 21 verified NINE files, all byte-equal to the local 16.16 tree, and compared all nine
  across the two tags: EIGHT are byte-identical in 16.15 and 16.16, so their line numbers still
  describe the running binary — xlogrecord.h f355e08e, rmgrlist.h 463bcb67, xlogreader.h da32c7db,
  xlog_internal.h b0fd338a, xloginsert.h 31785dc5, rmgr.c 7d67eda5, xloginsert.c 258cbd70,
  transam/README 6de23787. **ONE DIFFERS: xlogreader.c is 452fdc06 at 16.16 but 6db8dc00 at 16.15**,
  and lesson 21 identified the two backpatched commits responsible rather than guessing —
  4c271dc2 (ResetDecoder in XLogReaderFree) and bcb9d905 (decode errors reporting the wrong LSN).
  Its line numbers are 16.16's and may be off by a few against the binary; the entry says so.
  ALSO NOW KNOWN TO DIFFER ACROSS THE TAGS, so never cite one at 16.15 line numbers from a 16.16
  tree: htup_details.h (e01f4f35 -> 77462b50), tableam.h, xact.c, xlog.c, multixact.c, twophase.c,
  xlogrecovery.c, gin_private.h, gist.h, reloptions.h, tupdesc.h, tupmacs.h.
  **ALSO NEW 2026-12-11 (lesson 24), all verified byte-equal AT BOTH TAGS**, so their line numbers
  describe the running 16.15 binary exactly: checkpointer.c `147abe92`, sync.c `04fcb060`,
  bgwriter.c `f2e4f23d`, buf_internals.h `98cd2499`; plus pg_control.h `dc953977` and xlog.h
  `287b8af4`, each confirmed unchanged across the tags by `list_commits` on its own path (newest
  commit `c8e1ba73` and `2a04624d` respectively, the SAME at both tags) — **a cheap substitute for
  a huge src/include/catalog or src/include/access listing; use it whenever you need one header's
  cross-tag answer and not a whole directory's.** xlog.c at 16.16 is `a3aa997b` and equals the local
  tree, so the local tree IS upstream 16.16.
  No Debian patch touches replication/logical/ or replication/pgoutput/ (re-checked 2026-12-14; still
  14 patches, 23 files). THE PART VI BOUNDARY AUDIT IS STILL DUE AT LESSON 28 -- lesson 27 checked
  only its own two directories, which does NOT discharge it.
  Earlier runs' verified blobs are still valid AS 16.15 BLOBS and are archived in TRACK-ARCHIVE.md
  and in lessons 07-20; do not reuse one as a 16.16 blob without re-checking.
  THE TWO DEBIAN-PATCHED FILES ARE UNCHANGED: bufmgr.c (local 3a8e7f56 / 168,391 vs upstream
  9c8ff00f / 168,389, line numbers argued from its single line-count-preserving hunk
  @@ -4923,8 +4923,8 @@, 166 lines past MarkBufferDirtyHint) and utils/misc/guc_tables.c
  (50-per-version-dirs.patch; confirm GUC defaults from pg_settings source='default', not the C).
  **THE PART V BOUNDARY PATCH AUDIT IS DONE — lesson 21 closed it.** 14 patches in
  debian/patches/series, 24 path lines / 23 real files (the 24th is a legacy
  postgresql-9.2-9.2~beta1/ prefix inside the pg_service.conf patch), none of them lesson 21's.
  Next boundary audit is due at **Part VI, lesson 28**. TRUST BLOB SHAs, NOT REMEMBERED LINE COUNTS,
  and **STRIP THE `[Resource from github at ...]` PREFIX** when recovering a big file — lesson 21's
  first TRACK.md recovery was 130 bytes long for exactly that reason and the blob SHA caught it.
previous-track: JanusGraph, 28 lessons 2026-10-30 .. 2026-11-26, capstone 2026-11-27; PR-candidate
  registers live on at tracks/janusgraph-registers.md (1-64, FROZEN) and
  tracks/janusgraph-registers-2.md (65-83, next free 84) and are NOT part of this track
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 27 shipped 2026-12-14 with logical decoding -- the reorder buffer's accounting is pinned to the byte from two independent directions (a slope of 1.000 and a 104-byte intercept across two payload widths, and a 1 kB bisection putting the eviction cliff at exactly 11,520,000 = 20,000 x 576, with `>=` proven by the exact-equality point still spilling once); `spill_count` = ceil(total/work_mem) in 4 of 4 arms; **`spill_bytes` caught under-reporting the real disk write by exactly 8 bytes per change (230,400,000 reported vs 233,600,000 on disk at the peak of a 400,000-row transaction) = missing counter #19**; output order proven to be COMMIT order against a strictly interleaved two-writer stream, and intra-transaction order proven to be LSN order across five xids with the aborted subxact's LSN missing from the middle; a row decoded carrying an `integer` column the live catalog records only as `........pg.dropped.4........`; the whole pgoutput wire stream accounted field by field (67,322 payload + 1,120 pg_recvlogical newlines = 68,442, with ONE Relation message for 1,111 changes, 60.4% of test_decoding's bytes); and slot creation measured blocking 5.045 s on one open writer against 0.050 s quiet. The next run takes lesson 28, nbtree.**
PREVIOUSLY: lesson 26 shipped 2026-12-13 with streaming replication -- the second cluster was BUILT and three inherited items are discharged. `MAX_SEND_SIZE` proved from SQL alone (87/87 sampled `sent_lsn` values 8 kB-aligned and 86/86 increments exact multiples of 131,072 while behind; byte-exact and unaligned when caught up); the five `synchronous_commit` levels priced at 16.4 / 87.7 / 121.9 / 219.2 / 242.8 us mean with `remote_apply` the CHEAPEST of the four increments; synchronous commit **5.1x more expensive on an idle primary than under load**; `minRecoveryPoint` non-zero on a standby with consistency reached at exactly that LSN; the slot walked `reserved` -> `extended` -> `unreserved` -> `lost` with the checkpointer naming the overshoot in bytes; and 54,082 masked page comparisons proving the standby byte-identical at 16.3 us each. The next run takes lesson 27, logical decoding.**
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

**NOTE BLOCK POLICY, unchanged since 2026-12-06:** rotate the oldest note, keep **two**, cap your own
at **~6 KB, written as an index into the entry, not a restatement of it.** Lesson 25's AS TAUGHT note
was archived today (TRACK-ARCHIVE.md, row `PG 25`), leaving 26 and 27 below. **Lesson 26's note is
7.5 KB and its own instruction is to ARCHIVE IT ON THE NEXT ROTATION rather than cut a number out of
it -- that rotation is the lesson 28 run, i.e. you.** Measurements go in the entry, tooling in the
playbook; this section is about the TRACK only.

**The next item is lesson 28 — nbtree: the Lehman-Yao variant, the high key, and right-links.**
First unchecked item, nothing skipped: 01-10 shipped 2026-10-20 to 2026-10-29, paused 29 days, then
11 on 2026-11-28 through **27 on 2026-12-14**, one per day; all twenty-seven are indexed in the root
[`README.md`](README.md). **No syllabus revision was needed** -- lesson 27's scope matched its title
and its four sections fell out of `LogicalDecodingProcessRecord` -> the rmgr table ->
`ReorderBufferCheckMemoryLimit` -> `ReorderBufferProcessTXN` -> `OutputPluginCallbacks`.

**LESSON 28 OPENS PART VI AND TWO THINGS ARE DUE AT THAT BOUNDARY.**

- **THE PART VI DEBIAN PATCH BOUNDARY AUDIT IS DUE AND IS YOURS.** It has been pending since
  lesson 21 closed the Part V one. Lesson 27 checked only `replication/logical/` and
  `replication/pgoutput/` (clean) and that does **not** discharge it. The one-liner is in the
  playbook; run it against `src/backend/access/nbtree/*` and `src/include/access/nbtree.h`.
- **`src/backend/access/nbtree/README` is the longest and best design document in the tree** and it
  is the backbone of lessons 28-29. Read it before the code, not after.

**Lesson 28's starting position.**

- **GIFT 1: logical decoding ignores nbtree entirely, and lesson 27 measured by how much.** Btree
  was **65.5% of the record bytes** in an ordinary transaction (188 `INSERT_LEAF` records /
  99,066 bytes out of 151,323) and `rm_decode == NULL` for every index AM, so none of it is
  decodable. That is the cleanest possible opening contrast for a lesson on what nbtree actually
  writes: the expensive half of the write path that the logical reader cannot see.
- **GIFT 2: lesson 27 already produced a clean per-record inventory method.** `pg_walinspect`
  grouped by `(resource_manager, record_type)` over a pinned LSN range, with `sum(record_length)`
  and `sum(fpi_length)` side by side, is three lines of SQL and gives the whole WAL profile of a
  statement. Re-use it verbatim; lesson 28 wants `INSERT_LEAF` vs `SPLIT_L`/`SPLIT_R` vs
  `DEDUPLICATE` vs `VACUUM`/`DELETE` counts for the same workload at different fill factors.
- **GIFT 3: `pageinspect` is already installed and lesson 27 only used `heap_page_items` and
  `get_raw_page` from it.** `bt_page_stats`, `bt_page_items`, `bt_metap` and `bt_multi_page_stats`
  are the direct instruments for the high key and the right-links and need no setup at all.
- **DEBT: `wal_level` IS BACK TO `replica` AND `data_checksums` IS OFF.** Lesson 27 reset
  `wal_level` deliberately so that logical-level WAL would not inflate lesson 28's FPI and record
  counts. If lesson 28 wants WAL-logged hint bits it must re-run `pg_checksums --enable` or set
  `wal_log_hints` (playbook trap 46) and **say which in the entry, because it changes the FPI
  numbers.**

**DISCHARGED, do not carry forward.** Lesson 26's GIFT 1/2/3 handoffs to 27: **all taken** --
`XLogSendLogical`, `WalSndWaitForWal` and `logical_read_xlog_page` are in §1's table,
`ReplicationSlotReserveWal`'s logical branch is folded into §1.2's snapbuild argument, and
`confirmed_flush_lsn` vs `restart_lsn` is in §3.3's catalog-horizon paragraph. The second cluster was
**not** rebuilt and did not need to be, exactly as lesson 26 predicted.

**NEW OPEN ITEMS, with homes.** (1) **The tuplecid Assert is unreached** -- preconditions measured
twice on the running binary, failure not reachable from SQL because the open top-level transaction
pins the vacuum horizon against its own aborted subxact's debris. Needs an assert build or GDB.
**Unowned, and it is the only open claim in lesson 27's entry.** (2) **The nine `stream_*`
callbacks are untouched** -- `debug_logical_replication_streaming = immediate` is PGC_USERSET, so
this is one `SET` away and would cost one arm. (3) **The `catalog_xmin` horizon is unpriced** --
abandon a logical slot, run DDL, measure `pg_attribute`/`pg_class` bloat. (4) **Logical decoding on
a standby** and (5) **TOAST reassembly** (`ReorderBufferToastReplace`) are both named and unread.
Inherited and still open: **redo past the resident working set (from lesson 25, now three lessons
old -- claim it in 34 or abandon it in writing)**, the lost-wakeup race under GDB, cascading
replication and `becameHistoric`, promotion and timeline switching, and lesson 24's hot-standby
freeze path.

**THE MISSING-COUNTER CONTRIBUTION IS NOW NINETEEN DEEP, UNWRITTEN, BLOCKED ON A HUMAN** (needs
Aryant to post to `pgsql-hackers`; an unattended run must not). **A blocked item, not a to-do; the
first eighteen are in the entries and TRACK-ARCHIVE.md -- summarise and point, never re-list.**
Nineteen is the strongest of the set because it is a plain arithmetic error rather than a conflation:
**`pg_stat_replication_slots.spill_bytes` reports `txn->size` captured BEFORE the write, so it omits
`ReorderBufferDiskChange`'s 8-byte `Size` prefix on every change** -- 230,400,000 reported against
233,600,000 measured on disk, and the error scales with change COUNT, so it is 1.4% on 472-byte rows
and 4.6% on 69-byte ones. There is no counter for the real figure at all; `du` on `pg_replslot/`
during a decode is the only instrument and it works only while the files exist.

**Do not re-teach — lesson 27's §1-§4 and its Takeaways are the index.** Read both AS TAUGHT notes
below before writing a word of lesson 28.

**Daily Diff — THE GAP IS CLOSED. Covered 11-08 through 12-13 inclusive, NO GAPS. 12-14 was probed
directly (`/2026-12-14/`, `client_error`, no content) and is recorded as not yet published at fire
time, never as non-existent. THE NEXT RUN TAKES 12-14 IF IT HAS APPEARED, PLUS ITS OWN DAY.**
**12-12 PUBLISHED AFTER ALL, WITH 48 STORIES, AFTER TWO CONSECUTIVE RUNS RECORDED IT AS
UNFETCHABLE** -- the honesty rule in the playbook earned its place today, and the corollary is new
and worth keeping: **two failed fetches are not a death certificate; re-probe a dated edition on
every run until it either resolves or the window genuinely closes.** The digest covered 12-12 (48
stories) and 12-13 (54 stories) at **13.8 KB, i.e. 6.9 KB per edition**, confirming the two-edition
amortisation for the second time. Deep dive was 12-13's **eBPF + DWARF tracing of stripped
production PostgreSQL builds** -- the best pairing shape the playbook names, because the lesson had
spent the day deriving `sizeof(ReorderBufferChange)` by bisecting a GUC and the post builds the tool
that would have read it directly; the unpriced lever is **tracing overhead** (842 uprobes on an LTO
build and not one cycle measured). Unspent, take or drop: **12-10/12-13 ParadeDB unified text+vector
index (LISTED AND PASSED OVER TWICE NOW -- DROP IT)**. Lever unchanged: ~6-7 dense topic-phrase theme
bullets per edition from the first draft, never a per-story list.

**EVERYTHING ABOUT THE ENVIRONMENT AND THE TOOLING LIVES IN
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) — READ IT BEFORE MEASURING
ANYTHING.** Lesson 27 added traps (47)-(53): `pg_recvlogical -f` appending, the
`pg_get_wal_records_info` column names, the 10-slot ceiling, the free `peek_changes` GUC sweep, **the
build-a-band-table-from-the-commits method (52), which is the cheapest provenance tool in the file**,
and the `wal_level = logical` set-and-reset. Lesson 26 added (41)-(46), including the two-cluster
recipe and the Debian config trap that makes a `pg_basebackup` standby refuse to start.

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

- [x] 13 — Transaction identifiers: xid assignment, `pg_xact`, and the two status bits per transaction
- [x] 14 — Snapshots: `SnapshotData`'s `xmin`/`xmax`/`xip`, and `HeapTupleSatisfiesMVCC`'s decision order
- [x] 15 — Hint bits: why the first read after a commit writes, and what that costs
- [x] 16 — Subtransactions: `pg_subtrans`, the subxid cache, and combo CIDs
- [x] 17 — MultiXacts: `pg_multixact`'s offsets and members, member flags, and multixact freezing
- [x] 18 — Freezing and wraparound: `relfrozenxid`, `datfrozenxid`, and the anti-wraparound VACUUM
- [x] 19 — VACUUM: the two heap passes, the dead-TID store, and index bulk deletion

### Part IV — Isolation (`storage/lmgr/README-SSI`)

- [x] 20 — Serializable Snapshot Isolation: SIREAD locks, the dangerous-structure test, and false positives

### Part V — WAL, recovery, and replication (`access/transam`, `replication`)

- [x] 21 — The WAL record: `XLogRecord`, block references, and the resource manager table
- [x] 22 — `XLogInsert`: WAL insertion locks, registered buffers, and full-page images
- [x] 23 — Commit: `XLogFlush`, `synchronous_commit` levels, and group commit
- [x] 24 — Checkpoints: the checkpointer's spread writes and the REDO pointer
- [x] 25 — Crash recovery: the redo loop and the per-page LSN comparison
- [x] 26 — Streaming replication: walsender, walreceiver, and physical replication slots
- [x] 27 — Logical decoding: the reorder buffer and the output plugin callbacks

### Part VI — Access methods (`access/nbtree`, `indexam`)

- [ ] 28 — nbtree: the Lehman-Yao variant, the high key, and right-links
- [ ] 29 — nbtree page splits, deduplication, and the half-dead page deletion dance
- [ ] 30 — The index AM interface: `amgettuple`, `amgetbitmap`, and the bitmap heap scan

### Part VII — Planner and executor (`optimizer`, `executor`)

- [ ] 31 — The planner: `RelOptInfo`, `Path`, the cost constants, and the join-order search
- [ ] 32 — The executor: the `PlanState` tree, `ExecProcNode`, and tuple slots
- [ ] 33 — Row locking in the executor: `LockRows`, `table_tuple_lock`, and EvalPlanQual re-checks
- [ ] 34 — Parallel query: parallel safety, the Gather node, and shared tuple queues — **also owns the parallel vacuum path (`vacuumparallel.c`, `parallel_vacuum_bulkdel_all_indexes`, `parallel_vacuum_get_dead_items`), assigned here by lesson 24 after lesson 19 read it only at its call sites; take it or abandon it in writing**
- [ ] 35 — The table AM interface: what `heap` assumes and what a different table AM must supply

<!--
NOTE BLOCK POLICY (set 2026-10-12, lesson 27; carried into the PostgreSQL track 2026-10-19;
AMENDED 2026-12-06 BY THE LESSON 19 RUN, which took BOTH options lesson 18 offered).
This block holds the scope and handover notes for the **TWO** most recent lessons only (it was
three until 2026-12-06), and **a new AS TAUGHT note is capped at ~6 KB and must be an INDEX into
its entry, not a restatement of it** -- the entries are permanent and indexed, so a note that
repeats them is duplication. Operational knowledge about the container and the tooling does NOT
belong here either: it lives in tracks/postgresql-run-playbook.md, created by the same run.
Older notes are not deleted: they are preserved verbatim in this file's own git history, and
TRACK-ARCHIVE.md records exactly which commit and blob to read for each archived range. Never drop
a note without adding its archive row first.

-- SQLITE TRACK CLOSED 2026-10-19 (capstone). --------------------------------------------------
The SQLite track's lessons 31-33 notes were archived on that run; see TRACK-ARCHIVE.md, row
"31 - 33". The capstone document (2026/10/2026-10-19-sqlite-capstone/README.md) closes the track
and records which items were deliberately left unread. None of these carry forward into the
PostgreSQL track. Do not hand them to a PostgreSQL lesson.

-- LESSON 10 (2026-10-29) NOTE ARCHIVED ON 2026-11-30 -------------------------------------------
Lesson 10's full "AS TAUGHT" note was rotated out by the lesson 13 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 10bab0a1fef4635ae51e3e8543f4e7f8e2897184, blob 1998603bb600d8703035f075464168d82ca4919a
(83,421 bytes), lines 236-476. See TRACK-ARCHIVE.md, row "PostgreSQL 10". Its three reusable
environment facts are carried forward above and in lessons 11-13's notes.

-- LESSON 11 (2026-11-28) NOTE ARCHIVED ON 2026-12-01 -------------------------------------------
Lesson 11's full "AS TAUGHT" note was rotated out by the lesson 14 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit b496a87cdd0915ae13a692e5552d99f00796dad9, blob 1e9d7be5bf53cc075921c51ca9568de4a1f2c4a3
(81,146 bytes), lines 251-504. See TRACK-ARCHIVE.md, row "PG 11". Its still-open item (confirm the
lock partition assignment is content-addressed; force a genuine DS_SOFT_DEADLOCK; measure
FastPathTransferRelationLocks vs max_connections) is carried forward in lesson 14's note below.

-- LESSON 12 (2026-11-29) NOTE ARCHIVED ON 2026-12-02 -------------------------------------------
Lesson 12's full "AS TAUGHT" note was rotated out by the lesson 15 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit e3e8dd516c18012f8eb1b598335f4fca540cbb5d, blob d0efb83cb92b6bb2f536c989f3bef0c80d1e08cc
(72,650 bytes, 906 lines), lines 312-549. See TRACK-ARCHIVE.md, row "PG 12". Its one durable
finding is carried forward in the summary above and in the root README: row locks do not live in
the lock manager at all -- they are two bits in t_infomask, with a short-lived heavyweight lock
used only as a fairness ticket. Its entry-size complaint (64 KB, "15 KB too long") is now the
entry-size note at the top of this file.

-- LESSON 13 (2026-11-30) NOTE ARCHIVED ON 2026-12-03 -------------------------------------------
Lesson 13's full "AS TAUGHT" note was rotated out by the lesson 16 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 16dbce10ae67524217d51284c608b306dca00899, blob 893083f959daf4f41fae6239538332e8b1bc2eea
(60,655 bytes, 767 lines), lines 336-528. See TRACK-ARCHIVE.md, row "PG 13" -- at 60 KB that blob
still reads in ONE get_file_contents call, which the newer ones do not. Its durable findings are
carried forward above: TRANSACTION_STATUS_IN_PROGRESS (0x00) means both "running" and "crashed",
byte-identically and permanently; and the whole reusable measurement recipe (pre-installed cluster,
pg_snapshot_xmax(pg_current_snapshot()) as a no-extension nextXid probe, pg_read_binary_file with
offset page*8192+byteno, and the plpgsql PROCEDURE-with-COMMIT xid burner, re-used by lesson 16 at
134,318 xids/s). Its still-open item -- construct a persisted 0x03 SUB_COMMITTED on disk -- is
carried in lesson 16's note below and is now three lessons old.

-- LESSON 14 (2026-12-01) NOTE ARCHIVED ON 2026-12-04 -------------------------------------------
Lesson 14's full "AS TAUGHT" note was rotated out by the lesson 17 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit a6918e7ed6d81fb4c7d49d56b591b20f6ee28cab, blob c37ef50f0d1907b6dcbf5cdd986fcfcbf553db8c
(58,208 bytes, 745 lines), lines 383-489. See TRACK-ARCHIVE.md, row "PG 14". Its durable findings
are carried forward above and in lessons 15-17's notes: xmax == latestCompletedXid + 1 exactly;
SNAPSHOT SKIP RULE 3 (an open writer whose xid EQUALS xmax appears nowhere in the snapshot and
needs an unrelated "bump" commit to materialise) which is now trap (8); the subxid cliff at 65.5
SLRU lookups per tuple which lesson 16 refined into the exact D+1 law; MyProc->xmin's lifetime
including that an unclosed cursor in an idle READ COMMITTED session pins the horizon as hard as
REPEATABLE READ does; and the 32,208-byte SnapshotData of which 98% is an almost-always-empty
subxip array. Its still-open items (GetSnapshotDataReuse's invisible hit rate;
pg_visible_in_snapshot's bsearch threshold of 30) are carried in lesson 16's note below.

-- LESSON 15 (2026-12-02) NOTE ARCHIVED ON 2026-12-05 -------------------------------------------
Lesson 15's full "AS TAUGHT" note was rotated out by the lesson 18 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit ad5b0903a85056b3761fd2716e070b9f129095cc, blob d2b23e73093b3015d3f347358d4a95ff33c6698c
(64,387 bytes, byte-verified by that run), lines 425-501. See TRACK-ARCHIVE.md, row "PG 15". ALL
THREE of the items it reserved for lesson 18 are now DISCHARGED and written up in
2026/12/2026-12-05-postgres-freezing-wraparound/README.md: the frozen-tuple exception to
buffer/README rule 4 (sections 1), what FREEZE_PAGE's 227 bytes contain (section 3, reproduced
exactly as one plan plus 81 offsets), and why its E5 fpi_size was 0 (section 3 -- no CHECKPOINT
intervened, so the pages were already imaged and lazy_scan_prune's third disjunct never armed). Its
remaining reservations stand: initdb --data-checksums is still a gap (wal_log_hints was the stand-in
and cannot exercise torn-page DETECTION), the standby claims are still unmeasured -> LESSON 26, and
GetRedoRecPtr/DELAY_CHKPT_START/FPI-volume -> LESSON 24. Its two reusable techniques (the Debian-
patched-file line-number argument, and fetch-whole-file-and-hash for a file too big to verify from
a listing) are carried forward in the source-pin above.


-- LESSON 16 (2026-12-03) AND LESSON 17 (2026-12-04) NOTES ARCHIVED ON 2026-12-06 ---------------
Both notes were rotated out together by the lesson 19 run, which changed this block's policy from
three notes to TWO and capped a new note at ~6 KB. They are preserved verbatim in this file's git
history: read TRACK.md at commit 27c00a706bac76b76618df23c763ae26966f3a9e, blob
ea19a22605393a5c199455ba0296c135043c9da3 (68,296 bytes, 856 lines) -- lesson 16 at lines 418-540,
lesson 17 at lines 541-676. See TRACK-ARCHIVE.md, row "PG 16 - 17". Lesson 16 is subtransactions
(pg_subtrans, the PGPROC subxid cache, combo CIDs, and the exact D+1 SLRU-lookup law); lesson 17 is
multixacts (the two SLRUs, member flags, expansion, multixact freezing, and the single-locker pin).
Their still-open items are carried forward above: FRM_RETURN_IS_MULTI (lesson 17 item 3, now three
lessons old and a candidate for abandonment), the concurrency shape of the two multixact SLRU locks,
the released-savepoint question, PL/pgSQL EXCEPTION blocks as a quadratic multixact generator, and
the "members" limit exceeded path. Lesson 13's 0x03 SUB_COMMITTED item, which lesson 16's note was
carrying, is CLOSED BY ABANDONMENT -- see the reasoning in the section above.

-- LESSON 18 (2026-12-05) NOTE ARCHIVED ON 2026-12-07 -------------------------------------------
Lesson 18's full "AS TAUGHT" note was rotated out by the lesson 20 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 2019850b8a357d23e42ad6e581b9d4dd27c6c5e5, blob 3d94237126bd448a2c0582f052bf4a3992fa1c57
(49,238 bytes), lines 359-484. See TRACK-ARCHIVE.md, row "PG 18". Its three handoffs are carried
forward in lesson 19's and lesson 20's notes below: FRM_RETURN_IS_MULTI (now ABANDONED),
GetRedoRecPtr/DELAY_CHKPT_START/FPI volume (-> lesson 24), and the hot-standby freeze path
(-> lesson 26).

-- LESSON 19 (2026-12-06) NOTE ARCHIVED ON 2026-12-08 -------------------------------------------
Lesson 19's full "AS TAUGHT" note was rotated out by the lesson 21 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 171483125386ec752df00f99f6d1c5d2f36e16c2, blob 44b2c014e8c58986437c1798c46b70c1b1f26d81
(46,781 bytes, 596 lines), lines 368-449. See TRACK-ARCHIVE.md, row "PG 19". Lesson 19 is VACUUM
itself -- the two heap passes as one state machine, the dead-TID store and all four clamps, index
bulk deletion through ambulkdelete, and the four bypasses. Three of its findings are worth knowing
without reading it: the **ceil(ndead/MAXDEADITEMS) index-scan law**, verified exact at four
maintenance_work_mem points, with extra rounds costing ~1,378 buffer reads each against a
1,374-page index and **flat WAL** -- extra rounds are read amplification, not write amplification;
the **bypass cliff is a strict `<`** at 2% of pages (19 of 1,000 bypassed, 20 did not); and its
**contribution-grade finding**, that without DISABLE_PAGE_SKIPPING the `continue` at vacuumlazy.c
L877 means `nonempty_pages` counts only SCANNED pages, so the rel_pages/16 truncation heuristic
fires on a table it should not, and the field comment at L196 ("last nonempty page + 1") is wrong
in the skipping case. Its still-open parallel-vacuum DSM question is carried as DEBT 1 above.

-- LESSON 20 (2026-12-07) NOTE ARCHIVED ON 2026-12-09 -------------------------------------------
Lesson 20's full "AS TAUGHT" note was rotated out by the lesson 22 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 21d659e11bee4a2c18e9c9ad6346120e59ff795d, blob 3e9ac0f5353121de0db831a7f3b738549e6c66aa
(45,848 bytes, 586 lines), lines 385-464. See TRACK-ARCHIVE.md, row "PG 20". Lesson 20 is
Serializable Snapshot Isolation -- SIREAD locks, the dangerous-structure test, the three
OnConflict call sites, the promotion cascade and the read-only optimization. Three of its findings
are worth knowing without reading it: the dangerous structure is tested **incrementally at three
different call sites** rather than by any graph walk; **granularity promotion is lossy and
irreversible**, so a promoted predicate lock produces false positives for the rest of the
transaction; and the **4 KB entry budget is per-page, not per-transaction**, which is why the
promotion thresholds interact the way they do. Its measurement traps (21) and (22) live in
tracks/postgresql-run-playbook.md.

-- LESSON 21 (2026-12-08) NOTE ARCHIVED ON 2026-12-10 -------------------------------------------
Lesson 21's full "AS TAUGHT" note was rotated out by the lesson 23 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit d1db47d4cdaf74b333b058f14003e85fbbb6fa21, blob 8bc26ca1061548a794372662b111165603b69bd7
(45,118 bytes, 577 lines), lines 398-464. See TRACK-ARCHIVE.md, row "PG 21". Lesson 21 is the WAL
record format -- the 24-byte XLogRecord header, block references, the rmgr table and the reader.
Three of its findings are worth knowing without reading it: **the block-reference list has no
terminator**, so the loop is `while (remaining > datatotal)` and an optimistic parser produces
confident nonsense rather than an error; **the 51-byte resolution**, block data =
SizeOfHeapHeader (5) + (lp_len - SizeofHeapTupleHeader 23), where 23 is offsetof(t_bits) and NOT
t_hoff = 24; and the same INSERT measured 100 bytes with no FPI, 230 with an uncompressed image
and 128 with pglz -- 2.3x on checkpoint timing alone. Its four still-open items are discharged or
rehomed above: declined-compression rate and BKPBLOCK_WILL_INIT -> lessons 24/25,
XLR_CHECK_CONSISTENCY plus the nine rm_mask callbacks -> lesson 25, custom rmgrs read-only.

-- LESSON 22 (2026-12-09) NOTE ARCHIVED ON 2026-12-11 -------------------------------------------
Lesson 22's full "AS TAUGHT" note was rotated out by the lesson 24 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 8f4bf4074976e0aec060886de1f864d6926314de, blob 5887b755faa6fb8b50eac6ad8a302d15947155e1
(47,514 bytes, 597 lines), lines 420-477. See TRACK-ARCHIVE.md, row "PG 22". Lesson 22 is
XLogInsert -- the construction working area, the full-page-image decision, and the eight insertion
locks. Four of its findings are worth knowing without reading it: **needs_data = !needs_backup**, so
taking an image DROPS registered per-block data (proved by two Hash/SQUEEZE_PAGE records at 17,050
and 143 bytes, reconstructed to the byte); **RedoRecPtr and doPageWrites are backend-local statics**
refreshed only inside XLogInsertRecord on the DML path, which is the cache lesson 24's triggers and
retry-oracle both turn on; **the recheck-then-retry do-while**, whose only direct observation
anywhere in the log is that note's 61-bytes-to-222-bytes measurement with zero intervening WAL; and
NUM_XLOGINSERT_LOCKS = 8 with cache-line padding and sticky affinity. Its open items are discharged:
the retry counter and lastImportantAt went to lesson 24 and are closed there; XLogSaveBufferForHint
remains unexercisable on this cluster (checksums and wal_log_hints both off) unless lesson 25 builds
a second cluster.

-- LESSON 23 (2026-12-10) NOTE ARCHIVED ON 2026-12-12 -------------------------------------------
Lesson 23's full "AS TAUGHT" note was rotated out by the lesson 25 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit feac2f3a19b452ba95d77b5440673c64a5aad42d, blob a9cf3f46a7ab4a418f7b19a00799969ed69ab160
(52,082 bytes, 647 lines), lines 446-510. See TRACK-ARCHIVE.md, row "PG 23". Lesson 23 is commit --
the two independent decisions in RecordTransactionCommit, XLogFlush's for(;;), LWLockAcquireOrWait
as the entire group-commit mechanism, and commit_delay's silent gate. Three of its findings are
worth knowing without reading it: **3,000 commits = 3,000 wal_sync at `on`, `local` AND
`remote_write`, but 4 at `off`**, with wal_records/wal_bytes identical in all four -- the variable is
syscalls, not bytes; the **group-commit curve** rising from 1.00 syncs/commit at one session to 6.37
at sixteen, with the ceiling **15.95 commits/fsync at 16 sessions = the session count**, so batch
size is bounded by concurrency and not by the delay; and **commit_delay above a reachable
commit_siblings count is a SILENT no-op** (1000 us at siblings=100 measured identically to
commit_delay=0, while 1000 us at siblings=5 cost 3.8x the throughput). Its honest qualification
carries forward and still applies to every ratio in lessons 24 and 25: **fsync on this container
costs 25-35 us**, so it is not a real storage device and every durability-cost ratio measured here
is a LOWER bound. Its three left-open items are all lesson 26's now and are listed above.

-- LESSON 24 (2026-12-11) NOTE ARCHIVED ON 2026-12-13 -------------------------------------------
Lesson 24's full "AS TAUGHT" note was rotated out by the lesson 26 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit ae340013cd22b2cec707a2a071d3033ec4739ab7, blob 101fbdee3c95201698b24c5d75e6a1d3b140cbbf
(56,653 bytes, 694 lines), lines 474-554. See TRACK-ARCHIVE.md, row "PG 24". Lesson 24 is
checkpoints -- the three triggers and the idle skip, the REDO pointer chosen under all eight
insertion locks, BufferSync's two passes and the completion-target controller, and the FPI cliff.
Four of its findings are worth knowing without reading it: **the spread write landing at 54.001 s
against a predicted 0.9 x 60 = 54.000 s**, draining a flat 844-845 buffers per 4 s sample, **against
0.028 s for the same ~11,350 buffers under a manual CHECKPOINT -- a factor of 1,929**; the **FPI
cliff at 31.8x** (4,193 vs 132 bytes per page for the same work with and without an intervening
checkpoint), with **pglz beating lz4 by 8.3%** on this data; the **distance-estimate 0.90/0.10 decay
reproducing the logged value on four consecutive transitions**; and the surprise that **the
full-page image did not ride on the UPDATE** -- heap_page_prune_opt reached the page first, so all
2,000 images landed on Heap2/PRUNE records while the HOT_UPDATEs that provoked them carried fpi = 0.
**That last one reproduced unprompted in lesson 26's E4** (record count jumping 50,001 -> 58,164
between two identical UPDATE rounds), so treat it as a standing property of this cluster, not a
one-off. Its parallel-vacuum reassignment to lesson 34 stands and is written into the syllabus.

-- LESSON 25 (2026-12-12) NOTE ARCHIVED ON 2026-12-14 -------------------------------------------
Lesson 25's full "AS TAUGHT" note was rotated out by the lesson 27 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit e939c9354c7a7726fdd4043d2ce6a3c3fa0ee925, blob
a624e9e3e5c902c4d33d1e76f818664f8e6873e4 (60,489 bytes, byte-verified by that run before editing),
lines 521-589. See TRACK-ARCHIVE.md, row "PG 25". Its durable findings are carried forward above and
in lesson 26's note: the zeroed-WAL-tail surprise (12.7 MB of zeros, 20,000 committed rows gone,
`database system is ready to accept connections` on the next line), 4,096 bytes of random garbage
failing on the prev-link BEFORE the CRC, the 986,485-record / 94,758,576-byte redo accounted to
ZERO bytes, and 2.5 us per masked comparison -- which lesson 26 then replicated at 16.3 us and
lesson 27 cited as the local-vs-replicated baseline. Its still-open item **redo past the resident
working set** is carried in the open items above and is now THREE lessons old; claim it or abandon
it in writing.

-- LESSON 26 (2026-12-13) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-13-postgres-streaming-replication-walsender-walreceiver-slots/README.md
(single README, 50.9 KB, not split -- the sender, the four LSNs, the slot and the WAL source are one
path and the flush pointer is the hinge of all four). **50.9 KB against 38.9 (25), 49.8 (24), 37.4
(23). The bare-citation lever was applied FROM THE FIRST DRAFT and held; the overrun is content, and
the diagnosis is arithmetic: SEVEN measurement arms (E1, E2, E3, E3b, E4, E4b, E5), THREE diagrams,
SIXTEEN cited sources and a ten-row provenance table. The playbook's rule "three diagrams and five
experiments is a ~45 KB entry" is right, and seven arms is ~51 KB. THE LESSON FOR THE NEXT RUN THAT
INHERITS DEBTS: discharging three inherited items in one day costs two extra arms and ~12 KB -- plan
for that explicitly, or split the entry; do not try to write it tighter. THIS NOTE IS 7.5 KB AGAINST
THE ~6 KB CAP and the overrun is the MEASUREMENTS paragraph, which is seven arms' worth; the right
fix is to archive this note on the FIRST rotation rather than cut a number out of it.** Daily Diff 10.8 KB with
NO new edition to summarise (four endpoint probes plus a flagged unspent item taken from a covered
edition). Four Mermaid diagrams (three in the lesson: the walsender/walreceiver pair with the
condition variable, the sync-rep queues and the slot; the four LSNs from production through the
34-byte reply to the three queues; the WAL source state machine with the segment truncation -- plus
one in the digest contrasting the pair against an `ANY 1` two-acker). All four rendered from the
FINISHED markdown with labels read back, none needing a second pass; **`&minus;`, `&lt;`, an em dash,
a quoted `(FLUSH)` and a bare `+` inside a quoted label all survive**, and a node declared at root
level and first referenced only in an edge AFTER all subgraphs correctly stays out of every subgraph.

WHAT LESSON 26 OWNS, so 27 does not re-teach it: **the entry's four numbered sections are the
index.** In one line each: §1 is the pair -- `WalSndLoop`'s fixed cycle (and that
`pq_is_send_pending()` SKIPS `send_data` and forces `WalSndCaughtUp` false), `XLogSendPhysical`'s
three ceilings and its durability argument for the FLUSH pointer, `MAX_SEND_SIZE` = `XLOG_BLCKSZ*16`
= 131072 with the never-split-a-record reason for the page rounding, the four messages at exactly
25+n / 18 / 34 / 25 bytes, `WalReceiverMain`'s drain loop with the reply fired BEFORE
`XLogWalRcvFlush`, ONE `issue_xlog_fsync` per receive batch, the four `WalRcvComputeNextWakeup`
timers, and the two-CV wakeup chain where senders only PREPARE to sleep. §2 is the four LSNs, who
sets each, `LagTracker`'s 8,192-entry ring, and `SyncRepWaitForLSN`'s mode-as-array-index plus the
PRIORITY-vs-QUORUM split. §3 is the slot: `SlotIsPhysical -> GetRedoRecPtr` at creation,
`PhysicalConfirmReceivedLocation(flushPtr)` and ONLY flushPtr as the advance, `KeepLogSeg`'s cap and
`GetWALAvailability`'s four states. §4 is `WaitForWALToBecomeAvailable`'s state machine, file reads
being whole-SEGMENT granular, and `RequestXLogStreaming` throwing away the segment offset.
**NOT read and NOT blob-verified: anything under src/backend/replication/logical/.**

MEASUREMENTS THAT CLOSED EXACTLY, so they can be cited rather than redone: **87 distinct `sent_lsn`
values over 4,000 samples, 87/87 of them 8192-byte aligned and 86/86 increments exact multiples of
131,072** (26x1, 56x2, 2x4, 1x3, 1x11 messages), **against byte-exact unaligned values 104 bytes
apart at idle** -- `MAX_SEND_SIZE` and the page rounding proved from SQL with no debugger; the
quartet's median gaps at **`sent-write` 0, `write-flush` 0, `flush-replay` 24,547,920 bytes
(23.4 MB)** with lag columns at 46.8 / 47.0 / 74.9 ms, i.e. **redo is the bottleneck by orders of
magnitude over a loopback socket**; a fresh physical slot's `restart_lsn` at **0/14EF418 while the
insert LSN read 0/14EF490, 120 bytes behind, because it is the checkpoint REDO pointer**; the five
`synchronous_commit` levels at **16.4 / 87.7 / 121.9 / 219.2 / 242.8 us mean** (p50 16 / 73 / 117 /
193 / 232), i.e. marginal costs of **+71.3 us local fsync, +34.2 us wire-plus-standby-write, +97.3 us
standby fsync, +23.6 us apply** -- `remote_apply` the CHEAPEST of the four increments, which is the
opposite of the usual intuition; **synchronous commit 5.1x worse on an idle primary** (987 us p50 at
200 ms gaps vs 193 us back-to-back) because the cost is waking two sleeping processes; E2's clean
stop giving **`shut down in recovery` with `Minimum recovery ending location: 0/14F73328`** and a
restart that **re-replayed 301,096,400 bytes (287.2 MB) in 899 ms from the last restartpoint** before
`consistent recovery state reached at 0/14F73328` -- exactly minRecoveryPoint -- then
**`started streaming WAL from primary at 0/14000000`, re-streaming 16,200,488 bytes (15.45 MB) it
already had**; E4's steady-state `wal_consistency_checking` at **11.47x the WAL, 14.25x the FPI count
and 5.99x the end-to-end time for IDENTICAL record counts (58,164 / 58,165)**, i.e. **16.3 us per
masked comparison replicated against lesson 25's 2.5 us local = 6.5x**, with 54,082 comparisons
passing and zero inconsistency reports; E4b's `hot_standby_feedback` contrast at **20,000 removed /
4,082 pages / 1 index scan versus 0 / 0 / 0**, with the slot's xmin at 17029 set before the holder
even opened; and E5's four-state walk with the checkpointer's **`The slot's restart_lsn 0/5F7E6330
exceeds the limit by 109157584 bytes`** and `safe_wal_size` going NEGATIVE (-4,865,704 then
-105,529,000) before `lost`.

THE SURPRISE WORTH REPEATING: **the provenance check found a live bug in the running binary, not
just a line-number shift.** `list_commits` on walsender.c at both tags pinned exactly two commits,
and `2ac618d7` is "Fix lost wakeups in physical WAL senders" -- `XLogSendPhysical` reads
`GetFlushRecPtr` and returns caught-up BEFORE `WalSndWait` joins the flush CV's waitlist, so a flush
in that window broadcasts to nobody and the sender sleeps for min(wal_sender_timeout/2,
wal_receiver_status_interval) = **10 s**. 16.16 rechecks after joining; **16.15 does not, and that is
the binary this log measures on.** Second finding: **6,250 isolated synchronous commits did NOT
reproduce it** (max 5.26 ms, zero over 1 s) -- the window is a few instructions wide. **A blob diff
you run for line numbers can hand you the lesson's best paragraph; always run `list_commits` on a
differing file's path at both tags.**

LEFT OPEN, with homes: see the open items above -- (1) provoke the lost wakeup under GDB, (2)
cascading replication and the `becameHistoric` path, (3) promotion and timeline switching, (4) redo
past the resident working set (inherited from 25, still open). Also unowned: lesson 24's hot-standby
freeze path, which this lesson did not take.

Throwaway objects left by this run: NONE -- pg26_e1, pg26_e3, pg26_lat, pg26_e4 and procedure
pg26_run are dropped (`pg_tables where tablename like 'pg26%'` and `pg_proc where proname like
'pg26%'` both return 0), slot `standby1` is dropped (`pg_replication_slots` is empty), the standby
data directory `/var/lib/postgresql/16/standby` is removed, and `max_wal_size`,
`max_slot_wal_keep_size`, `synchronous_standby_names` and `wal_consistency_checking` are all back to
their defaults. **THE pgNN_* PREFIX CONVENTION HELD for the fourth run running.**
**ONE PERMANENT CHANGE, DELIBERATE AND RECORDED: `data_checksums` is now ON** (converted with
`pg_checksums --enable` while the cluster was down, 948 files / 2,820 blocks, seconds), which closes
lesson 22's `XLogSaveBufferForHint` item and makes hint-bit writes WAL-logged. A FRESH container is
back to checksums off, so **re-run the conversion if a lesson depends on it** (playbook trap 46).
Harness scripts live in /var/tmp/pglab.

-- LESSON 27 (2026-12-14) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-14-postgres-logical-decoding-reorder-buffer/README.md (single README,
51.8 KB, not split -- the dispatch, the buffer, the replay and the plugin are one pipeline and the
commit record is the hinge). **51.8 KB against 50.9 (26), 38.9 (25), 49.8 (24). The bare-citation
lever was applied from the first draft and held; the overrun against lesson 25 is content and the
arithmetic is the playbook's: SIX measurement arms, THREE diagrams, sixteen cited sources, a
nine-row provenance table AND six band tables. The band tables are the new cost -- ~3 KB that
lesson 26 did not pay, because lesson 26 had three differing files and this lesson had six. If a
later lesson again finds half a directory changed between the tags, budget 3 KB for the maps or put
them in the playbook instead of the entry.** Daily Diff 13.8 KB for TWO editions (48 + 54 stories)
= 6.9 KB each, which confirms the two-edition economics for the second time. Four Mermaid diagrams
(three in the lesson: the rmgr dispatch with the snapbuild state machine as a subgraph; the memory
accounting and the two eviction selectors down to the spill file; the replay path with the
binaryheap merge -- plus one in the digest contrasting name-based uprobes against DWARF
copy-address probing). **All four rendered from the FINISHED markdown on the FIRST pass with labels
read back; `&rarr;`, `&rArr;`, `&ge;`, `&lt;slot&gt;`, a stadium node, a hexagon `{{...}}`, and a
label containing `txn-&gt;size += sz; rb-&gt;size += sz` with a semicolon all survive.**

WHAT LESSON 27 OWNS, so no later lesson re-teaches it: **the entry's four numbered sections are the
index.** In one line each: §1 is the pipeline -- the two front ends (`XLogSendLogical` walsender.c
L3134 / logicalfuncs.c) sharing `LogicalDecodingProcessRecord` (decode.c L91), the
`ReorderBufferAssignChild` call that runs BEFORE the switch for every record, the `rm_decode` table
as the filter (SIX rmgrs define it; every index AM is NULL), and `SnapBuildFindSnapshot`'s four
states each needing one drained RUNNING_XACTS. §2 is the buffer -- the twelve-member tagged union of
which FIVE reach a plugin, the slab/slab/generation context triple, `ReorderBufferChangeSize`
L4378, `ReorderBufferCheckMemoryLimit` L3847's `>=` loop, and the two selectors differing in that
`ReorderBufferLargestTXN` CAN pick a subtransaction while
`ReorderBufferLargestStreamableTopTXN` cannot. §3 is replay -- commit order outside, the
`binaryheap` over (toplevel + subxacts) x (memory + .spill) inside, `ReorderBufferBuildTupleCidHash`
L1750 keyed on (RelFileLocator, ItemPointer), and `max_changes_in_memory` = 4096 being restore-only.
§4 is the plugin -- the 22-entry callback table (5 mandatory), the
`OutputPluginPrepareWrite`/`Write` pair, and `output_plugin_libraries` as a security boundary.
**NOT read and NOT blob-verified: worker.c, applyparallelworker.c, tablesync.c, relation.c --
i.e. the whole SUBSCRIBER side. `ReorderBufferToastReplace` L4997 and the tup_context were named
and not read.**

MEASUREMENTS THAT CLOSED EXACTLY, so they can be cited rather than redone: **the per-change
accounting constant pinned TWICE independently** -- a slope of exactly **1.000** across tuple
lengths 69 and 472 (173.00 and 576.00 bytes per change) giving a **104.00-byte intercept**, and a
1 kB bisection putting the eviction cliff at **exactly 11,520,000 = 20,000 x 576** with
**11,520,000 itself still spilling once, proving `>=` not `>`**; **`spill_count` = ceil(total /
work_mem) in 4 of 4 arms** (176 / 44 / 11 / 3 at 64 kB / 256 kB / 1 MB / 4 MB) with **`spill_bytes`
INVARIANT at 11,520,000 across all four** -- work_mem buys write events, not bytes; **spilling
11.52 MB in 176 events cost 47 ms over not spilling at all (0.151 vs 0.104 s), a page-cache
number**; **E2d, the counter bug: 230,400,000 reported vs 233,600,000 actually on disk at the peak
of a 400,000-row transaction, a difference of exactly 400,000 x 8** (= `ReorderBufferDiskChange`'s
`Size` prefix), with **13 spill files, one per WAL segment spanned, not one per spill event**, and a
mean 65,667 bytes per event against the 65,536 limit; **E1's filter -- 406 records / 151,323 bytes
of WAL yielding 117 changes, with Btree at 65.5% of the record bytes and 115,528 bytes of FPI all
discarded**, 42 NEW_CID records at exactly 60 bytes each all attributed to the one DDL transaction,
and 4,176 bytes over 51 records of pure logical-only overhead; **E3a's ordering -- interleaved
writes at 0/F81CAF0, B70, BB8, C00 emerging as two contiguous blocks ordered by commit LSN, higher
xid FIRST**; **E3b's merge -- five xids, six heap INSERTs, output at LSNs 550/590/5D8/690/6D8 with
0/F995618 (the aborted subxact's) missing and nothing marking the gap**, and `ROLLBACK TO SAVEPOINT`
proven to allocate a FRESH subxid for the next statement (772, not 769); **E4b -- a row decoded as
`c[integer]:55` while the live catalog reads `........pg.dropped.4........`**; **E5c -- 67,322
pgoutput payload bytes + 1,120 pg_recvlogical newlines = 68,442 exactly**, B=21 / C=26 / I=59 /
U=59 / D=17 / R=51 with **ONE R message for 1,111 changes**, against 111,469 test_decoding text
bytes = **60.4%**; **E6 -- slot creation blocking 5.045 s on one open writer (log lines 5.003 s
apart) against 0.050 s quiet**.

THE SURPRISE WORTH REPEATING: **the provenance check found a live bug again, and this time the
preconditions were reproducible on the running binary but the failure was not.** `ff5ba5f1`
(2026-10-14, Bug #19555, backpatched to 14) is in 16.16 and NOT in 16.15: TUPLECID changes are
queued on the TOP-LEVEL transaction and a subxact abort never removed them, so
`ReorderBufferBuildTupleCidHash` can see two entries under one (RelFileLocator, ItemPointer) key.
Two independent traces produced exactly that -- pg_attribute **tid 1/13** (cmax 1 from the aborted
subxact, cmax 3 from the survivor) and **tid 6/10** (cmax 1 vs cmax 7). **Both of the function's
Asserts HOLD in both traces**, because command ids grow monotonically inside a transaction and the
aborted subxact always ran earlier, so its cmax is always the smaller one; the decoded output was
correct both times. Tripping it needs the dead catalog TID RE-INSERTED with a fresh cmin, which
needs the aborted subxact's dead pg_attribute tuple pruned before the second DDL -- and
**`VACUUM (FREEZE) pg_attribute` from a second session, timed into the gap, did NOT reclaim it,
because the still-open top-level transaction pins the vacuum horizon against its own aborted
subxact's debris** (lesson 14's MyProc->xmin finding, biting from a new side). The remaining path is
an assert-enabled build or a GDB breakpoint. **This is the one OPEN claim in the entry and it is
flagged as such in Where This Breaks Down §5.** Second finding, cheaper and fully closed:
`07963803` added a `check_hook` to `output_plugin_libraries` in 16.16 only, so on 16.15 both `SET`
and `set_config()` **accept a syntactically invalid list**, and `StartupDecodingContext` then reads
an unparseable list as the EMPTY list -- every plugin is refused and the error names the plugin
rather than the typo. **Verified on the running binary, both entry points.**

LEFT OPEN, with homes: (1) **reach the tuplecid Assert** -- assert build or GDB; unowned, and the
only way to close §5. (2) **the nine `stream_*` callbacks are completely unexercised** --
`debug_logical_replication_streaming = immediate` is one PGC_USERSET away; unowned. (3) **price the
`catalog_xmin` horizon** (pg_attribute/pg_class bloat behind an abandoned logical slot) -- the
logical counterpart to lesson 26's hot_standby_feedback arm; unowned. (4) **logical decoding on a
standby** -- `xlog_decode`'s XLOG_PARAMETER_CHANGE branch exists for it and was not touched.
(5) **TOAST reassembly** -- `ReorderBufferToastReplace` and the generation context are a different
accounting problem from §2's. Inherited and still open: redo past the resident working set
(25, now three lessons old), the lost-wakeup race under GDB (26), cascading replication and
`becameHistoric` (26), promotion and timeline switching (26), and lesson 24's hot-standby freeze
path, still unowned.

Throwaway objects left by this run: NONE -- all pg27_* tables are dropped
(`pg_tables where tablename like 'pg27%'` returns 0), `pg_replication_slots` is EMPTY,
`pg_publication` is EMPTY, `pg_replslot/` has no slot directories, and `logical_decoding_work_mem`,
`debug_logical_replication_streaming` and `output_plugin_libraries` are all back to `default`.
**THE pgNN_* PREFIX CONVENTION HELD for the fifth run running.**
**NO PERMANENT CHANGE: `wal_level` was set to `logical` for this lesson and ALTER SYSTEM RESET
afterwards, re-verified at `replica / default`** -- deliberately, because logical-level WAL adds
NEW_CID records to every transaction and would distort lessons 28-30's index measurements. A lesson
that needs logical decoding must re-set it; it costs one `ALTER SYSTEM` and one restart.
`data_checksums` is back OFF (fresh container, playbook trap 46) and this run did not re-enable it.
Harness scripts live in /var/tmp/pglab.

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
