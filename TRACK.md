<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 29
resume-at: 30
paused-tracks: none
run-playbook: tracks/postgresql-run-playbook.md (volume 1, traps 1-53) PLUS
  tracks/postgresql-run-playbook-2.md (volume 2, traps 54 on). READ BOTH BEFORE MEASURING AND
  UPDATE VOLUME 2 IN THE SAME PUSH WHEN YOU LEARN SOMETHING ABOUT THE ENVIRONMENT.
  **Volume 1's Debian-patch audit one-liner is WRONG and is superseded by trap (54) in volume 2.**

source-pin: **Ubuntu source package postgresql-16 = 16.16-0ubuntu0.24.04.1; the running cluster is
  still the 16.15 build.** 16.15-0ubuntu0.24.04.1 has LEFT THE UBUNTU ARCHIVE (`apt-get source
  postgresql-16=16.15-...` fails with `E: Can not find version`), so the source tree and the binary
  are DIFFERENT MINOR RELEASES and every cited file must be blob-compared against **BOTH** upstream
  tags. Upstream REL_16_16 = `c0534eb02de050ac1035ad7b3ad7c3f02980f153`;
  REL_16_15 = `7d3e000c5961a544302072058a1184e9a588837b`. Run `apt-get update` BEFORE believing
  `apt-cache policy`, and do the deb-src edit on lines 32 and 40 by number.

  **PROVENANCE NARRATIVE COMPRESSED 2026-12-15 (lesson 28).** Lessons 21-27 each added a paragraph
  here describing HOW its files were checked; at 70.6 KB this file was forcing every run to
  re-emit the whole thing to change two lines. The methods now live in the playbook (the band-table
  build at trap (52), the oversized-fetch recovery and the `list_commits`-per-path shortcut at the
  top of volume 1), the per-lesson reasoning lives in the entries, and what remains below is the
  flat index a future lesson actually needs. Nothing is lost: the full narrative is in this file's
  git history at commit `04925f7f8a85fb720f581887eb532258027244e4`, blob
  `705197bf5257b3e06db72f2c99cd988ad8790a98` (70,591 bytes), front matter lines 1-157.

  **VERIFIED BYTE-EQUAL AT BOTH TAGS, so their 16.16 line numbers describe the running 16.15 binary
  exactly.** Cite these freely.
  - `access/nbtree` (lesson 28, the WHOLE directory bar one file): README `52e646c7`,
    nbtcompare.c `720733b7`, nbtdedup.c `d4db0b28`, nbtinsert.c `d33f814a`, nbtree.c `6c5b5c69`,
    nbtsearch.c `b4d28313`, nbtsort.c `c2665fce`, nbtsplitloc.c `43b67893`, nbtutils.c `f81afbf7`,
    nbtvalidate.c `de823ddf`, nbtxlog.c `c87e46ed`; headers nbtree.h `9020abeb` (commit `3fa81b62`
    at both tags) and nbtxlog.h `7dd9fd02` (commit `cd7cdc55` at both tags).
  - `access/transam`: xlog.c `a3aa997b`, xlogrecovery.c `2bc615a6`, clog.c `4a431d58`,
    generic_xlog.c `6e747bf1`, rmgr.c `7d67eda5`, xloginsert.c `258cbd70`, xlogutils.c `2352dcd6`,
    xlogfuncs.c `5044ff06`, README `6de23787`; plus pruneheap.c `95c3128a`, visibilitymap.c
    `2e18cd88`, vacuumlazy.c `9fa88960`, checkpointer.c `147abe92`, sync.c `04fcb060`,
    bgwriter.c `f2e4f23d`, walwriter.c `266fbc23`, syncrep.c `2455841d`, lwlock.c `59bbec7d`.
  - `replication` + `replication/logical` + `replication/pgoutput` (lessons 26-27): walreceiverfuncs.c
    `e116e4a3`, slotfuncs.c `612bdd99`, replication/README `8fcd78da`, logicalfuncs.c `55a24c02`,
    proto.c `504f94d4`, message.c `c5de14af`, origin.c `b0255ffd`, launcher.c `a49c6648`,
    tablesync.c `66a2cf6d`, applyparallelworker.c `2495ad56`, snapbuild.c `b7502b74` (differs
    across tags but its ONE hunk is line-count preserving, so its line numbers are identical at
    both); headers walsender.h `9df7e50f`, walsender_private.h `48e1bd1a`, walreceiver.h `62067468`,
    slot.h `96e9181a`, syncrep.h `0aec4cb1`, output_plugin.h `3ac67293`, logical.h `61471fce`,
    snapbuild.h `f49b941b`, decode.h `14fa921a`, logicalproto.h `c5be981e`, message.h `6ce7f203`,
    origin.h `53135109`, pgoutput.h `b4a80154`, worker_internal.h `343e7818`, buf_internals.h
    `98cd2499`, pg_control.h `dc953977`, xact.h `7d3b9446`, xlog.h `287b8af4`, xlogrecord.h
    `f355e08e`, rmgrlist.h `463bcb67`, xlogreader.h `da32c7db`, xlog_internal.h `b0fd338a`,
    xloginsert.h `31785dc5`, xlogutils.h `d0545248`.

  **KNOWN TO DIFFER ACROSS THE TAGS — never cite one at 16.15 line numbers from a 16.16 tree.**
  htup_details.h, tableam.h, xact.c, multixact.c, twophase.c, gin_private.h, gist.h, reloptions.h,
  tupdesc.h, tupmacs.h, heapam.c (342 KB, deliberately dropped by lesson 25), xlogreader.c,
  reorderbuffer.c, decode.c, logical.c, reorderbuffer.h, pgoutput.c, walsender.c, walreceiver.c,
  slot.c, procarray.c. **Band tables for all of these are in the entries that built them
  (23, 24, 25, 26, 27); do not rebuild one without checking there first.**

  **`nbtpage.c`'s BAND TABLE IS CONFIRMED AND DISCHARGED (lesson 29, 2026-12-16).** 16.16 `cd7895d8`
  / 103,526 bytes / 3,117 lines vs 16.15 `6558aea4` / 103,285 bytes / 3,110 lines. Lesson 28 built the
  map from the two intervening commits' patches; **lesson 29 fetched the file at REL_16_15, hashed it
  to `6558aea4` / 103,285 exactly, and diffed it locally** — the stronger method (playbook volume 1's
  fetch-and-diff) — and the map came out identical: **offset 0 below 16.16 line 1957; +1 for
  1957-2392; unmapped for 2393-2407 (8 lines added in 16.16); -7 for L >= 2408**; 3,117 - 7 = 3,110.
  Four hunks, two of them comment-only. **The drift is NOT monotonic (+1 then -7)** — playbook trap
  (37). Mapped lines were spot-checked against the recovered file, not only against the total.
  **No band table is owed to lesson 30.** `access/nbtree`'s other eleven files and both headers are
  byte-equal at both tags, re-verified this run by local hash against the REL_16_16 listing.

  **THE BUG IN THE RUNNING BINARY IS NOW STATED PER HUNK (lesson 29's assignment, discharged).**
  Hunk 3 is `4bd8a961` (2026-10-26, backpatched through 14): 16.16 L2395-L2404 re-reads
  `leafleftsib`/`leafrightsib` after re-locking `leafbuf`; **16.15 L2396-L2397 is the bare
  `if (target != leafblkno) _bt_lockbuf(...)` with NO re-read**, so the running binary has the buggy
  shape, and with the leaf registered `REGBUF_WILL_INIT` a stale `leafleftsib` is what redo applies:
  **corrupted half-dead leaf pages on standbys.** Hunk 2 is `b87cc7a3`: 16.15 L1954 still carries the
  faulty `Assert(leafblkno == scanblkno)`, unreachable on this non-assert build. Hunks 1 and 4 are
  comment reflows. **Triggering it needs a multi-level deletion racing a split of the half-dead page's
  LEFT sibling — NOT attempted and not claimed; open, with lesson 34 as its home.** Everything lessons
  28-29 cited here sits below 1892 or in `_bt_pendingfsm_*` at 2957+, outside both differing regions.

  **DEBIAN PATCHES — THE PART VI BOUNDARY AUDIT IS DISCHARGED (lesson 28, 2026-12-15).** 14 series
  entries, 24 `+++` path lines, 23 real files; **none touches `access/nbtree/*`, `nbtree.h` or
  `nbtxlog.h`**. The next boundary audit is due at **Part VII, lesson 31** (`optimizer`,
  `executor`). The two files Debian DOES patch and that this track has had to work around are
  `storage/buffer/bufmgr.c` (local `3a8e7f56` vs upstream `9c8ff00f`, 2 bytes) and
  `utils/misc/guc_tables.c` (local `2f6ac1f2` vs upstream `5b047b2d`) — never cite an upstream
  permalink with line numbers for a GUC definition; confirm defaults from `pg_settings` instead.
  **AND THE AUDIT ONE-LINER ITSELF WAS ROTTEN: it globbed `debian/patches/*.patch`, which silently
  skips the SEVEN series entries that carry no `.patch` extension** and reports 12 path lines
  instead of 24 — dropping `guc_tables.c` among them. Fixed as trap (54) in playbook volume 2.
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 29 shipped 2026-12-16 and took the three things lesson 28 left alone** —
where the split point comes from, how duplicates are folded instead of split, and how a page leaves
the tree. `_bt_findsplitloc` proved to be a scored candidate list rather than a formula, and the
8-byte heap-TID reserve `_bt_recsplitloc` charges to the left page was shown to be the decisive
quantity: at `fillfactor = 100` the split lands at offset **407, not 408**, because 408 is illegal by
16 bytes, leaving **30.8** bytes free per leaf. **`record_length = 64 + block_data_length(0) +
block_data_length(1)`** closed four for four (752 / 112 / 3360 / 376), making a split record's size a
free exact readout of where the split point landed; `MARK_PAGE_HALFDEAD = 74` and `UNLINK_PAGE = 98`
decompose the same way, the latter confirming `SizeOfBtreeUnlinkPage` = 36 with its `safexid`
padding. The `nkeyatts == 1` guard on `_bt_afternewitemoff` was measured from outside the server as a
binary: **73 of 82 splits in a two-attribute index land exactly at `newitemoff`, 0 of 45 in a
single-attribute index given identical keys** — and the optimization it guards cost **30 points of
leaf density** (54.7% against 84.7%) when the groups stopped growing. Deduplication's ceiling was
derived and then measured to the TID: `BTMaxItemSize(8192)/2 = 1352` gives **222** TIDs per posting
list and `_bt_singleval_fillfactor`'s `8124 x 0.04 = 324` reduction gives **168** for the sixth —
observed as 781 tuples at 222 and 156 at 168, i.e. **1,278 heap TIDs on one leaf page, 6.4 bytes of
index per row against 20.** Page deletion closed arithmetically (**818 `MARK_PAGE_HALFDEAD` + 820
`UNLINK_PAGE` = exactly two deleted internal pages**, agreeing with `btpo_flags` 260 x 2 / 261 x 818)
and economically (**7,478 bytes of WAL per 8,192-byte page reclaimed**, 1,479 of 1,480 records
carrying an FPI). **Both of nbtree's transient flags were caught on disk with `kill -9`** — and
`btm_fastroot` finally diverged from `btm_root`. **The next run takes lesson 30, the index AM
interface.**

PREVIOUSLY: lesson 28 shipped 2026-12-15 with nbtree's high key and right-links — 200,546 leaf items
= 200,000 rows + exactly 546 high keys, the high key byte-identical to the right sibling's first data
key 60 of 60 times, and a scan parked at a leaf boundary returning its *original* high key after the
page split beneath it. Lesson 27 shipped 2026-12-14 with logical decoding, its per-change accounting
pinned to the byte from two independent directions.

The syllabus was written on 2026-10-19, the day the SQLite track's capstone shipped. The track was
paused on 2026-10-30 at Aryant's request so that JanusGraph could be the active subject; that track
ran 28 lessons and closed with its capstone on 2026-11-27, and this file was restored from commit
`b15be247946f61b279b6fc0491fd9db5b8228b0b` (blob `334867d68ca1a206a738886ba23de59d1d8d38be`,
83,498 bytes) by that run, byte-for-byte verified before editing. `tracks/postgresql.md` was
deleted in the same commit, as its own "How to resume" instructions required. Nothing in the
syllabus changed while the track was paused.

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
at **~6 KB, written as an index into the entry, not a restatement of it.** Lesson 27's AS TAUGHT note
was archived today (TRACK-ARCHIVE-**2**.md, row `PG 27`) exactly as the policy requires, leaving 28
and 29 below. Measurements go in the entry, tooling in the playbook; this section is about the TRACK.

**The next item is lesson 30 — the index AM interface: `amgettuple`, `amgetbitmap`, and the bitmap
heap scan.** First unchecked item, nothing skipped: 01-10 shipped 2026-10-20 to 2026-10-29, paused 29
days, then 11 on 2026-11-28 through **29 on 2026-12-16**, one per day; all twenty-nine are indexed in
the root [`README.md`](README.md). **No syllabus revision was needed** — lesson 29's scope matched its
title exactly, and the seam to 30 is clean: 29 owns how a page is split, folded and removed, 30 owns
how a scan reads one.

**LESSON 30'S STARTING POSITION.**

- **GIFT 1: posting lists are fully characterised, so lesson 30 only has to handle them, not derive
  them.** 222 TIDs max per posting list for an `int4` key (`MAXALIGN(16 + 6n) <= 1352`), 168 for the
  `_bt_singleval_fillfactor`-reduced sixth, six posting lists per single-value leaf, **1,278 TIDs on
  one 8 kB page.** `bt_page_items` exposes `tids` as an array and `array_length(tids,1)` is
  `nposting`; a non-posting tuple gives NULL, so `coalesce(...,0)` is the idiom. **This is exactly
  what `amgettuple` has to flatten one TID at a time and `amgetbitmap` does not** — `_bt_readpage`
  and `_bt_binsrch_posting` are lesson 30's material and are still unread by this track.
- **GIFT 2: the descent cost is now a two-point measurement, not one.** Lesson 28 had `shared hit=4`
  for a point lookup on a 3-level tree (`btm_fastlevel + 1` index pages + 1 heap). Lesson 29 produced
  **`shared hit=2` on the SAME index** after page deletion pushed `btm_fastroot` down to a leaf with
  `btm_fastlevel = 0` while `btm_root`/`btm_level` stayed at 290/2. Both arms are in the entry.
- **GIFT 3: tombstone pages are easy to manufacture now** — `DELETE` a contiguous range, `VACUUM`
  twice, and `bt_multi_page_stats` shows `btpo_flags` 261 (deleted leaf) / 260 (deleted internal) with
  `live_items = 0` and intact right-links. Three such indexes are left in place; see lesson 29's note.
- **DEBT, unchanged and deliberately not paid: `wal_level` is `replica`, `data_checksums` is OFF and
  `wal_log_hints` is OFF, all at `source = default`.** Lesson 29 measured at those settings and said
  so, so there are **no hint-bit FPIs in any of its numbers**. `wal_keep_size` was set to `4GB` for
  the run and **reset at the end** (re-verified `source = default`); without it, `pg_walinspect` over
  a range spanning a checkpoint fails with `segment ... has already been removed` — playbook trap
  (61).

**DISCHARGED, do not carry forward.** Lesson 28's four gifts to 29: **all four taken.** The split
record's field accounting became the `64 + bd0 + bd1` identity; the split-size signature was used as
the oracle for all three fillfactor arms; `pageinspect`'s `btpo_flags` was the instrument for every
flag claim; and the `nbtpage.c` band table was not merely used but independently re-derived by
fetch-and-diff and confirmed. **Lesson 28's open item (1), `BTP_INCOMPLETE_SPLIT` never observed, is
CLOSED** — block 32221, `btpo_flags = 129`, one such page in a 35,337-page index, with 1 downlink to
the left half and 0 to the right. **Open item (3), `btm_fastroot` never seen to diverge, is CLOSED**
— and the reason it never fired is a *direction*: `_bt_unlink_halfdead_page` L2567 needs the deleted
page to be the **leftmost** on its level. Deleting from the right end of the key space can never
trigger it; both arms are measured.

**NEW OPEN ITEMS, with homes.** (1) **Bottom-up index deletion was read and never triggered** — it
needs `indexUnchanged`, i.e. an `UPDATE` that does not touch the indexed column. **Lesson 33 (row
locking in the executor) is its home.** (2) **`_bt_afternewitemoff` priced only on the arm where the
bet is WRONG**; the symmetric arm (groups that keep growing, where it should beat 50:50) is one table
and two indexes. **Unowned — take it in 30 or drop it in writing.** (3) **`4bd8a961`'s failure, not
just its preconditions**, needs a multi-level deletion racing a left-sibling split plus a standby and
`wal_consistency_checking`. **Lesson 34.** Inherited and still open: the tuplecid Assert (27, needs
an assert build or GDB, still the only open claim in lesson 27's entry), the nine `stream_*`
callbacks (27), the `catalog_xmin` horizon (27), logical decoding on a standby (27), TOAST
reassembly (27), **redo past the resident working set (25, now five lessons old — claim it in 34 or
abandon it in writing)**, the lost-wakeup race under GDB (26), cascading replication and
`becameHistoric` (26), promotion and timeline switching (26), and lesson 24's hot-standby freeze path.

**THE MISSING-COUNTER CONTRIBUTION IS STILL NINETEEN DEEP, UNWRITTEN, BLOCKED ON A HUMAN** (needs
Aryant to post to `pgsql-hackers`; an unattended run must not). **A blocked item, not a to-do; the
entries and the two TRACK-ARCHIVE volumes hold all nineteen — summarise and point, never re-list.**
Lesson 29 added none and, like 28, is worth saying so: `pg_walinspect`, `bt_page_stats` and
`bt_multi_page_stats` all reported honestly, and every arithmetic prediction this lesson made closed
against them. The strongest of the nineteen remains `pg_stat_replication_slots.spill_bytes` omitting
`ReorderBufferDiskChange`'s 8-byte `Size` prefix per change (230,400,000 reported vs 233,600,000 on
disk).

**Do not re-teach — lesson 28's §1-§5 and lesson 29's §1-§5 are the index.** Read both AS TAUGHT
notes below before writing a word of lesson 30.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-15 INCLUSIVE.** Lesson 29 took **12-15 (76
stories)**, which the previous run had correctly recorded as *not yet published at fire time* rather
than non-existent — **the fourth time that honesty rule has paid.** `/2026-12-16/` was absent this run
(the archive served cleanly, labelled 12-15 "Latest" at 76, and left the 12-16 calendar cell
unlinked) and is recorded the same way: **not yet published at fire time. THE NEXT RUN TAKES 12-16 IF
IT HAS APPEARED, PLUS ITS OWN DAY.** Endpoint behaviour: `/archive/` and the dated Markdown permalink
`/2026-12-15.md` both served cleanly — same lead/lag shape as last run, so the dated `/<date>/` HTML
path was not probed and nothing new goes in the ledger. A 76-story edition needs two fetches (116,427
chars; the first covered 1-65 and truncated mid-story 66, an `offset: 100000` re-fetch recovered it
plus 11 more, **65 + 11 = 76 cross-checking the archive's own count**). Digest **11.5 KB for one
edition**, identical to last run — **~11.5 KB single against ~6.9 KB each when paired, so pair
editions whenever there is a backlog.** Deep dive was **TruffleSecurity on deleted and private
GitHub commits** — retained "for as long as one fork exists", short hashes accepted "as short as four
characters" (16^4 = 65,536), 40 valid API keys from deleted forks of three public repos — paired
because **the lesson supplies the terminating condition the post's system lacks**: nbtree stamps every
tombstone with `safexid` and the entry measures the horizon firing (820 deleted, `0 reusable`, then
`820 reusable`), while GitHub's network retention defines no expiry at all. **Its honest caveat: a
stored copy retrieved 2026-12-16 01:56 UTC, and the post names no API endpoints** — both said in the
digest. Unspent, take or drop: **PickBucket** (presigned S3 upload links triggering server-side copies
that expose private objects — highest absolute impact, zero track overlap) and **pg_vexec**
(vectorized batch execution in stock PostgreSQL via planner hooks, 2.17 s vs ClickHouse Local's
2.56 s), which is **held for lesson 32, the executor**, and should not be spent earlier. Lever
unchanged: ~7-8 dense topic-phrase theme bullets per edition from the first draft, never a per-story
list.

**EVERYTHING ABOUT THE ENVIRONMENT AND THE TOOLING LIVES IN THE RUN PLAYBOOK, WHICH IS TWO FILES —
READ BOTH BEFORE MEASURING ANYTHING.**
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) is volume 1, traps (1)-(53)
plus everything about the container; [`tracks/postgresql-run-playbook-2.md`](tracks/postgresql-run-playbook-2.md)
is volume 2, traps (54) onward, **with numbering continuous across the two**.
**(54) SUPERSEDES THE DEBIAN-PATCH AUDIT ONE-LINER PRINTED IN VOLUME 1 — volume 1's copy is wrong and
fails by passing; use volume 2's.** Lesson 29 added traps **(58)-(62)**: `stateDiagram-v2` rejecting
`<br/>` and named entities, `index_form_tuple` compressing wide varlena index keys, crash-timing
campaigns needing a never-committing loop, `wal_keep_size` being required for any `pg_walinspect`
range spanning a checkpoint, and `text || "char"` failing on `bt_page_stats.type`. **Trap (33) bit
again this run** (`group by 1` with an aggregate in the select-list expression) — it is written down
and it still cost a query; read the traps, do not skim them.

**THE PUSH CEILING, WITH A BAND RATHER THAN A GUESS.** A single `create_or_update_file` /
`push_files` call carries the whole file inline. **Known-good is now ≤ ~46.4 KB** — lesson 29 pushed
this file at ~46.8 KB and the root `README.md` at 46,213 bytes, both first try, and lesson 28's own
`TRACK.md` was 46,302 — while **66 KB is still the only known-bad point**; 46.4-66 KB is untested.
Keep ~45 KB as the planning target and split before you reach it, but **do not burn a pass trimming
46.3 KB down to 44.9 KB.** Measure in BYTES (`len(t.encode())`, not `len(t)`): em dashes and arrows
are multi-byte, and a 46,095-character file is a 47,098-byte push. Lesson 29 still paid for its new
front matter by compressing the band-table paragraph it discharged, which remains the pattern: every
addition funds itself from something it makes obsolete. **And `create_or_update_file` DOES NOT ACCEPT
AN `edits` PARAMETER** — passing one is silently ignored and `content` is written instead, which
truncated this file to 11 bytes on 2026-12-15. Always send the complete file content.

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

- [x] 28 — nbtree: the Lehman-Yao variant, the high key, and right-links
- [x] 29 — nbtree page splits, deduplication, and the half-dead page deletion dance
- [ ] 30 — The index AM interface: `amgettuple`, `amgetbitmap`, and the bitmap heap scan

### Part VII — Planner and executor (`optimizer`, `executor`)

- [ ] 31 — The planner: `RelOptInfo`, `Path`, the cost constants, and the join-order search
- [ ] 32 — The executor: the `PlanState` tree, `ExecProcNode`, and tuple slots
- [ ] 33 — Row locking in the executor: `LockRows`, `table_tuple_lock`, and EvalPlanQual re-checks
- [ ] 34 — Parallel query: parallel safety, the Gather node, and shared tuple queues — **also owns the parallel vacuum path (`vacuumparallel.c`, `parallel_vacuum_bulkdel_all_indexes`, `parallel_vacuum_get_dead_items`), assigned here by lesson 24 after lesson 19 read it only at its call sites; take it or abandon it in writing**
- [ ] 35 — The table AM interface: what `heap` assumes and what a different table AM must supply

<!--
NOTE BLOCK POLICY (set 2026-10-12, lesson 27 of the SQLite track; carried into the PostgreSQL track
2026-10-19; AMENDED 2026-12-06 BY THE LESSON 19 RUN, which took BOTH options lesson 18 offered).
This block holds the scope and handover notes for the **TWO** most recent lessons only (it was
three until 2026-12-06), and **a new AS TAUGHT note is capped at ~6 KB and must be an INDEX into
its entry, not a restatement of it** -- the entries are permanent and indexed, so a note that
repeats them is duplication. Operational knowledge about the container and the tooling does NOT
belong here either: it lives in the two run-playbook volumes under tracks/.
Older notes are not deleted: they are preserved verbatim in this file's own git history, and
TRACK-ARCHIVE.md records exactly which commit and blob to read for each archived range. Never drop
a note without adding its archive row first.

-- ARCHIVED NOTES: SQLITE 01-33, POSTGRESQL 01-26 -----------------------------------------------
CONSOLIDATED 2026-12-15 BY THE LESSON 28 RUN. This block previously held sixteen near-identical
per-lesson stubs (PostgreSQL 10 through 25), each repeating a commit SHA, a blob SHA and a line
range that TRACK-ARCHIVE.md already records authoritatively. At ~18 KB they were a third of this
comment block and every run had to re-emit them to add one new stub. They are replaced by this
paragraph; NOTHING has been lost and no archive row has been dropped.

  * **TRACK-ARCHIVE.md is the authoritative index.** Every archived note range has a row there
    naming the exact commit and blob to read, including SQLite rows up to "31 - 33" and PostgreSQL
    rows "PostgreSQL 10", "PG 11" through "PG 25", and now "PG 26".
  * **The notes themselves are intact in this file's git history.** Reading one is: take the
    commit from its TRACK-ARCHIVE.md row, `get_file_contents` TRACK.md at that commit (the older
    blobs, around 60 KB, still return inline; the newer ones do not and need the
    oversized-result recovery in playbook volume 1), and read the line range the row gives.
  * **Durable findings were never left only in a note.** Each was carried forward into the front
    matter above, into the root README's narrative, or into a playbook volume as a numbered trap.
    The notes are a record of what a run *believed*, which is why they are kept at all.
  * **The sixteen stubs are themselves preserved** in this file's git history at commit
    `04925f7f8a85fb720f581887eb532258027244e4`, blob
    `705197bf5257b3e06db72f2c99cd988ad8790a98` (70,591 bytes), lines 360-583.

-- LESSON 26 (2026-12-13) NOTE ARCHIVED ON 2026-12-15 -------------------------------------------
Lesson 26's full "AS TAUGHT" note (streaming replication) was rotated out by the lesson 28 run to
keep this block at the two most recent lessons, which is exactly what the note's own closing
instruction demanded ("ARCHIVE IT ON THE NEXT ROTATION rather than cut a number out of it") because
it had grown to 7.5 KB. It is preserved verbatim in this file's git history: read TRACK.md at
commit `04925f7f8a85fb720f581887eb532258027244e4`, blob
`705197bf5257b3e06db72f2c99cd988ad8790a98` (70,591 bytes), lines 584-673. See TRACK-ARCHIVE.md,
row "PG 26". Its durable findings are carried forward above: the byte-equality index for
`replication/`, the `walsender.c` / `walreceiver.c` / `slot.c` band tables (now pointed to from the
"KNOWN TO DIFFER" list), the lost-wakeup bug `2ac618d7` present in the running binary, and the
two-cluster recipe plus the Debian config trap, both of which live in playbook volume 1 as traps
(41)-(46). Its one still-open item, the lost-wakeup race under GDB, is carried in the open-items
list above.

-- LESSON 28 (2026-12-15) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-15-postgres-nbtree-high-key-right-links/README.md (single README,
44.6 KB, not split -- the two fields, the descent that tests them, the measurements that prove the
invariant, the split that maintains it and the scan that depends on it are one argument).
**44.6 KB against 51.8 (27), 50.9 (26), 38.9 (25). The budget held: five sections, three diagrams,
ten cited sources, a 13-row provenance table and ONE band table (lesson 27 paid ~3 KB for six).**
Daily Diff 11.5 KB for ONE edition against 6.9 KB each for two -- **pair editions when there is a
backlog.** Three Mermaid diagrams, all rendered from the FINISHED markdown on the FIRST pass with
labels read back: **`&equiv;`, `&hellip;`, `&nbsp;`, `&amp;&amp;`, `&ge;`, `&rarr;`, a literal `#`
inside a quoted label, `{{hexagon}}`, a stadium node, a `subgraph` with `direction TB` nested inside
a `flowchart TD`, and an `==>` edge between two subgraphs all survive.**

WHAT LESSON 28 OWNS, so no later lesson re-teaches it: **the entry's five numbered sections are the
index.** §1 is the page -- `BTPageOpaqueData`'s 16 bytes (nbtree.h L62), the nine `btpo_flags` as a
set with `P_IGNORE` = DELETED|HALF_DEAD (L225), the high key as **item 1** with
`P_FIRSTDATAKEY = P_RIGHTMOST ? 1 : 2` (L367-369), and the metapage's root/fastroot pair.
§2 is the descent -- `_bt_search` L100's loop, `_bt_moveright` L244 with
**`cmpval = key->nextkey ? 0 : 1` L276 being the ENTIRE nextkey distinction** and the high-key test
at L311, the release-before-acquire rule (safe right and up, not left or down), the
`forupdate && P_INCOMPLETE_SPLIT` repair at L302, and `_bt_compare` L689's forced `>` for the first
data key on an internal page. §3 is the invariant measured. §4 is the split's WAL record. §5 is the
remembered right-link. **NOT read: `nbtsort.c` (the build path) and `nbtutils.c` entirely;
`_bt_binsrch_insert`, `_bt_binsrch_posting`, `_bt_walk_left` and `_bt_readpage` were named and not
read; `nbtdedup.c` and `nbtsplitloc.c` were read ONLY at the fillfactor rule.**

MEASUREMENTS THAT CLOSED EXACTLY, so they can be cited rather than redone: **200,546 leaf items =
200,000 rows + exactly 546 high keys** (547 leaves, exactly 1 rightmost) and **548 level-1 items =
547 downlinks + 1 high key**; the right-link chain from the leftmost leaf visiting **547 blocks in
547 steps, 547 distinct**; **high key == right sibling's first data key 60/60 and == own last key
0/60**; **high key `t_tid` block == sibling's 60/60 with offset == 1 (the attribute count) 60/60**;
the root's two items being an 8-byte minus-infinity pivot and separator **103433**, which is
**page 3's own high key byte for byte**, whose own separator 367 is **leaf block 1's high key byte
for byte**; **ascending 273 `SPLIT_R` at min = max = mean = 752.00 and ZERO `SPLIT_L`** (reproduced
identically in two runs) against **random 150/149 at 3349.12/3350.44, min 768/752, max 3384/3368**;
**the record reconstructed from the format: 752 = 24+20+8+2+10+16+672 and 3368 =
24+20+8+8+2+10+16+3280**, pricing the right-sibling block reference at **exactly 8 bytes with zero
payload**; **total Btree WAL 6,607,620 ascending vs 7,404,220 random for the same 100,000 rows =
+12.05%, of which 796,288 of 796,600 bytes (99.96%) is split records**; **`shared hit=4` for a point
lookup = `btm_fastlevel + 1` index pages + one heap page**, with the metapage read charged to
*planning* (64 buffers) because `plancat.c` L466 calls `_bt_getrootheight` which fills `rd_amcache`;
and **the decisive arm: a scan parked after leaf block 1's 366th item returned 3670 (its ORIGINAL
high key) and not 213 (its new one) after the leaf split beneath it from 367 to 204 items and its
right-link moved 2 -> 17 with the index going 16 -> 32 pages -- 5,000 rows, 5,000 distinct, 0
duplicates, 0 omissions, 0 leakage.**

THE SURPRISE WORTH REPEATING: **the instrument rotted by passing.** The playbook's own Debian-patch
audit one-liner globs `debian/patches/*.patch`, and only 7 of the 14 series entries carry that
extension -- so it reports 12 path lines instead of 24 and silently drops `guc_tables.c`, the one
file the playbook itself warns about. It still answers "clean" for nbtree, which is why nobody
caught it. Fixed as trap (54) in volume 2. **Second: provenance paid for itself for the third lesson
running.** `nbtpage.c` is the only file in the directory that differs across the tags, exactly two
commits separate them, and one of them (`4bd8a961`) fixes standby corruption in the page-deletion
path on the binary every number above was measured on.

ONE PROCESS FAILURE WORTH CARRYING: this run **truncated TRACK.md to an 11-byte placeholder** by
passing an `edits` parameter to `mcp__github__create_or_update_file`, which does not support it and
wrote the dummy `content` instead. Caught immediately and restored in the next commit, but the
lesson is in volume 2 and in the push-ceiling paragraph above: **there is no partial-edit path for a
GitHub file; always send complete content, and re-read the pushed file afterwards.**

Throwaway objects left by this run: NONE -- `pg28_*` tables all dropped except the read-only lab
tables `pg28_t`, `pg28_ly`, `pg28_seq`, `pg28_rnd`, `pg28_s9`, `pg28_r9` and `pg28_got`, which cost
~12 MB and which lesson 29 can either reuse or drop. **THE pgNN_* PREFIX CONVENTION HELD for the
sixth run running.** **NO PERMANENT CHANGE: nothing was `ALTER SYSTEM`-ed. `wal_level` is still
`replica`, `data_checksums` still OFF, `wal_log_hints` still OFF, all `source = default`** -- so
lesson 28's FPI numbers are the plain `replica` baseline and a lesson that changes either must say
so. `pageinspect` and `pg_walinspect` were CREATEd and left installed. Harness scripts in
/var/tmp/pglab; 16.16 source tree in /var/tmp/pgsrc.

-- LESSON 29 (2026-12-16) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-16-postgres-nbtree-splits-dedup-page-deletion/README.md (single README,
45.4 KB, not split -- the split point, the strategies, the posting list and the page deletion are one
argument about scoring candidate lists). Daily Diff 11.5 KB for ONE edition (76 stories).
**Five sections, SEVEN arms, three diagrams, nine sources, one provenance table: 0.6 KB over lesson
28 for two extra arms, the cheapest arm-per-KB this track has managed** -- bare citations from the
first draft, a provenance TABLE, and both crash arms folded into one section. **NEW MERMAID RULE:
`stateDiagram-v2` REJECTS `<br/>` and named HTML entities in transition labels** (`got 'INVALID'`);
redrawn as a `flowchart TD`, first try. Newly confirmed on top of lessons 27-28's set: `&nbsp;`,
`&mdash;`, `&amp;` inside a quoted label, a `{{hexagon}}` annotation node, and a cycle in a
`flowchart TD`.

WHAT LESSON 29 OWNS, so no later lesson re-teaches it: **the entry's five numbered sections are the
index.** §1 is split-point *choice* -- `_bt_findsplitloc` L129 as enumerate / rank / narrow / choose,
`_bt_recsplitloc` L449's legality test charging firstright to BOTH sides plus an 8-byte leaf heap-TID
reserve, `_bt_deltasortsplits` L578's two delta formulas, `_bt_defaultinterval` L881's 0.050 tolerance
band, and **`_bt_split_penalty` L1136 being two different quantities: distinguishing attnum on a leaf,
firstright BYTE SIZE on an internal page.** §2 is
`_bt_strategy` L939's three strategies plus `_bt_afternewitemoff` L635's six gates. §3 is
deduplication -- `_bt_delete_or_dedup_one_page` nbtinsert.c L2683's three-way ordering,
`maxpostingsize`, `_bt_do_singleval` L781 and `_bt_singleval_fillfactor` L823. §4 is the deletion
state machine. §5 is the two interrupted states on disk. **NOT read: `nbtsort.c` and `nbtutils.c`
still, `_bt_simpledel_pass`, `_bt_bottomupdel_pass`'s body, `_bt_delitems_*`,
`_bt_lock_subtree_parent`'s loop, and `nbtxlog.c`'s redo routines beyond `REGBUF_WILL_INIT`.**

MEASUREMENTS THAT CLOSED EXACTLY, citable rather than redoable: **fillfactor 90/100/50 ->
firstrightoff 367/407/204, record_length 752/112/3360**, 273/246/492 SPLIT_R each at min = max, and
**`record_length = 64 + block_data_length(0) + block_data_length(1)` four for four** (64+16+672,
64+16+32, 64+16+3280, 64+24+288), so block 1's data length over the item size IS the right page's
item count; **fillfactor 100 stopping at 407 because 408 is illegal by exactly 16 bytes** (leftfree
12 - 20 - 8), mean leaf free_size **30.8**; **73 of 82 splits at `firstrightoff == newitemoff` in a
two-attribute index against 0 of 45 in a single-attribute one**, the optimization costing **54.7% vs
84.7% leaf density** (159.3/291 vs 344.8/407) when the groups stopped growing -- widths differ, so
capacity is the normalisation and raw leaf counts are NOT comparable; **222 TIDs / 1352 bytes per
posting list and 168 / 1024 for the reduced sixth, derived before measured**, seen as 781 tuples at
222 and 156 at 168 over 158 leaves, i.e. **1,278 TIDs on leaf block 5 = 5x222 + 168**, 160 index pages
against 605 for 200,000 rows, and **live_items = 6.0 dead flat across 200 leaves** in the 1,000-dup
arm; 3,586 DEDUP records (190,468 B) buying 348,960 B of avoided splits; **818 MARK_PAGE_HALFDEAD +
820 UNLINK_PAGE, the difference being exactly the 2 deleted internal pages btpo_flags 260 counts**
against 818 at 261; **minimum record sizes 74 and 98 decomposing to the byte** (24+20+8+2+20 and
24+20+8+8+2+36, pinning SizeOfBtreeUnlinkPage at 36 with its safexid padding); **7,478 bytes of WAL
per 8,192-byte page reclaimed** (6,131,900 B / 820), 1,479 of 1,480 records with an FPI; **`0
reusable` then `820 reusable` across two VACUUMs of an unchanged index**; and **btm_fastroot 1098 /
fastlevel 0 against btm_root 290 / level 2**, the point lookup falling `shared hit=4` -> `2`.

THE SURPRISE WORTH REPEATING: **both transient flags were catchable with `kill -9`, and the trick is
to make the record you want recovery to MISS as large as possible.** Half-dead fell on attempt 1
(UNLINK_PAGE is ~6 kB, so the end of valid WAL lands inside one easily) -- block 855, flags 17, ONE
8-byte item at P_HIKEY with no key data and `ctid = (4294967295,0)` = InvalidBlockNumber, i.e.
BTreeTupleSetTopParent saying the leaf is its own top parent; **zero downlinks to it anywhere in the
index while btpo_prev/btpo_next still stitched it into the leaf chain**, a full range scan across it
returning 99,999 rows / 99,999 distinct, and the next VACUUM resuming with `107 newly deleted`.
`bt_page_stats` calls a half-dead page `type='e'`. Incomplete split took three kills and two failed
designs: **`index_form_tuple` COMPRESSES a wide varlena index key, so `repeat('x',2600)` became ~40
bytes**, and a bounded `INSERT ... generate_series` always finished before the kill -- the fix was
incompressible `gen_random_bytes` (capped at 1024 per call) in a never-committing `DO $$ LOOP ... END
LOOP $$`. Block 32221, flags 129, ONE such page in 35,337, **1 downlink to the left half and 0 to the
right**, cleared to flags 65 by `_bt_finish_split` on the next insert into that key space. Honest
limit, stated in the entry: that transaction never committed, so the table has 0 visible rows and the
scan-correctness claim is made only for the half-dead arm.

Objects left: pg29_s, pg29_d, pg29_g, pg29_hd and pg29_is dropped; **pg29_p/pg29_pi, pg29_q/pg29_qi
and pg29_r/pg29_ri deliberately LEFT** as ready-made tombstone-chain and diverged-fastroot fixtures
for lesson 30 (~10 MB each; drop if unwanted). `wal_keep_size` set to `4GB` and **ALTER SYSTEM RESET
at the end**, re-verified `source = default`; `wal_level`, `data_checksums` and `wal_log_hints`
untouched. **The cluster was `kill -9`'d eleven times and recovered cleanly every time**; trap (35)'s
socket-lock cleanup was needed before every restart.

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
