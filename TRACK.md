<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 28
resume-at: 29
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

  **THE ONE LIVE BAND TABLE, built by lesson 28 and OWED TO LESSON 29: `nbtpage.c`**, 16.16
  `cd7895d8` / 103,526 bytes vs 16.15 `6558aea4` / 103,285 bytes, 3,117 vs 3,110 lines. Exactly TWO
  commits separate the tags (`f58af9f4` newest at REL_16_15, `4bd8a961` newest at REL_16_16), so the
  map was built from their patches, not from the file. Given a 16.16 line L, the 16.15 line is:
  **L for L < 1892** (and 1892-1902 is a line-count-preserving comment reflow, so same numbering,
  changed text); **L for 1903-1956**; **L+1 for 1957-2392**; **unmapped for 2393-2407** (8 lines
  added in 16.16); **L-7 for L >= 2408**. **The drift is NOT monotonic (+1 then -7)** — playbook
  trap (37) again. Everything lesson 28 cited is below 1892, i.e. offset zero. **Both differing
  regions are page-deletion code, i.e. lesson 29's.**

  **A REAL BUG IN THE RUNNING BINARY, found by that check.** `4bd8a961` (2026-10-26, backpatched
  through 14) is in 16.16 and NOT in 16.15: `_bt_unlink_halfdead_page` does not re-read `btpo_prev`
  / `btpo_next` after relocking the half-dead leaf, and because that buffer is registered
  `REGBUF_WILL_INIT` a stale `leafleftsib` is what redo applies — **corrupted half-dead leaf pages
  on standbys, demonstrated to fail `wal_consistency_checking`**. Needs a multi-level page deletion
  racing a split of the half-dead page's LEFT sibling. The second commit, `b87cc7a3`, means 16.15
  still carries a faulty `Assert(leafblkno == scanblkno)` in `_bt_pagedel` (unreachable on this
  non-assert Debian build). **Lesson 29 reads this code and should say, per hunk, whether the 16.15
  shape it is reading is the buggy or the fixed one.**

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

**STATUS: active. Lesson 28 shipped 2026-12-15 and opened Part VI with nbtree** — the high key
proved to be a real line pointer slot with a countable cost (200,546 leaf items = 200,000 rows +
*exactly* 546 high keys, one per non-rightmost leaf, and 548 level-1 items = 547 downlinks + 1 high
key); the high key proved byte-identical to the right sibling's FIRST data key in 60 of 60 sampled
pages and never to the page's own last key, with the copied heap block still sitting in the
vestigial half of a `t_tid` whose offset has been overwritten with the attribute count (60/60 on
both halves of that test); a parent's separator key proved byte-identical to its child's high key,
twice, in one nine-line page dump; minus infinity found on disk as an 8-byte tuple with no key at
all; the split WAL record **reconstructed to the byte from the record format** (752 = 24+20+8+2+10+
16+672 and 3368 = 24+20+8+8+2+10+16+3280), which prices the right-link fixup at **exactly 8 bytes**
and shows `fillfactor` to be a rightmost-page-only parameter (ascending: 273 `SPLIT_R` at min = max
= 752.00 and ZERO `SPLIT_L`; random: 150/149 at mean 3349/3350); insertion order priced at **+12.05%
of total index WAL, 99.96% of which is split records**; and the decisive arm, a scan parked at the
end of a leaf that then split beneath it returning **3670, its original high key, and not 213, its
new one** — 5,000 rows, 5,000 distinct, zero duplicates, zero omissions, with the leaf's right-link
having moved 2 -> 17 and the index 16 -> 32 pages in the meantime. **The next run takes lesson 29,
nbtree page splits and page deletion.**

PREVIOUSLY: lesson 27 shipped 2026-12-14 with logical decoding — the reorder buffer's accounting
pinned to the byte from two independent directions, `spill_bytes` caught under-reporting the real
disk write by exactly 8 bytes per change (missing counter #19), output order proven to be COMMIT
order and intra-transaction order proven to be LSN order, and the whole pgoutput wire stream
accounted field by field. Lesson 26 shipped 2026-12-13 with streaming replication and built the
second cluster three earlier lessons had deferred to it.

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
at **~6 KB, written as an index into the entry, not a restatement of it.** Lesson 26's AS TAUGHT note
was archived today (TRACK-ARCHIVE.md, row `PG 26`) exactly as its own instruction required, leaving
27 and 28 below. Measurements go in the entry, tooling in the playbook; this section is about the
TRACK only.

**The next item is lesson 29 — nbtree page splits, deduplication, and the half-dead page deletion
dance.** First unchecked item, nothing skipped: 01-10 shipped 2026-10-20 to 2026-10-29, paused 29
days, then 11 on 2026-11-28 through **28 on 2026-12-15**, one per day; all twenty-eight are indexed
in the root [`README.md`](README.md). **No syllabus revision was needed** — lesson 28's scope matched
its title, and the natural seam fell exactly where the syllabus put it: 28 took the two fields and
what a split *writes*, 29 takes how the split point is *chosen*, how duplicates are folded, and how
pages leave the tree.

**LESSON 29'S STARTING POSITION — this is the best-provisioned handover this track has produced.**

- **GIFT 1: the split record is already accounted to the byte, so lesson 29 never has to re-derive
  it.** `xl_btree_split` is 10 bytes (`level` 4 + `firstrightoff` 2 + `newitemoff` 2 + `postingoff`
  2) and the four block references are nailed down: 0 = origpage/left (`REGBUF_STANDARD`, carries
  the new high key and, only when `newitemonleft`, the new item), 1 = the new right page
  (`REGBUF_WILL_INIT`, tuples only — `_bt_restore_page` rebuilds the line pointers from insertion
  order), 2 = **the original right sibling, present only `if (!isrightmost)`, 8 bytes of header and
  zero payload**, 3 = the child, only `if (!isleaf)`. `nbtinsert.c` L1982-2053. **`SPLIT_L` vs
  `SPLIT_R` names which side the NEW ITEM went to, not which side the split favours** — lesson 29
  should not re-explain that, only build on it.
- **GIFT 2: the split-size signature is a free oracle for any split-policy experiment.** Ascending
  inserts give `SPLIT_R` records at min = max = **752 bytes**, dead constant over 273 of them in two
  independent runs, because `_bt_findsplitloc` applies `fillfactormult = leaffillfactor / 100.0`
  **only on the rightmost page of a level** (`nbtsplitloc.c` L283-290): 407 items x 0.90 = 366.3,
  and the record says `firstrightoff: 367, newitemoff: 408`. A balanced split moves 205 of 407 and
  logs 3,368. **So `record_length` alone tells you where the split point landed.** Lesson 29 wants
  this at `fillfactor = 100`, under `_bt_afternewitemoff`'s localized-grouping heuristic, and on an
  index with many duplicates where `DEDUP` records should appear instead of splits.
- **GIFT 3: the instruments are installed and the conventions held.** `pageinspect` and
  `pg_walinspect` are both live; `bt_metap`, `bt_page_stats`, `bt_page_items` and
  `bt_multi_page_stats` need no setup. The page-walk, the high-key/sibling comparison and the
  level-by-level item accounting are all three-line queries and are in lesson 28's Hands-On
  verbatim. `bt_page_stats` reports `btpo_flags`, so **`BTP_HALF_DEAD` and `BTP_DELETED` are
  directly observable** — which is lesson 29's whole subject.
- **GIFT 4: the `nbtpage.c` band table above is lesson 29's, pre-built, and both of its differing
  regions are in the code lesson 29 reads.** Plus a live standby-corruption bug in that exact path
  on the running binary.
- **DEBT, unchanged from lesson 27 and deliberately not paid: `wal_level` is `replica`,
  `data_checksums` is OFF and `wal_log_hints` is OFF, all at `source = default`.** Lesson 28
  measured at those settings and said so, so there are **no hint-bit FPIs in any of its numbers**.
  A lesson that re-enables either will get different FPI figures and must say which it changed.

**DISCHARGED, do not carry forward.** Lesson 27's three gifts to 28: **all taken** — the
`rm_decode == NULL` contrast opens §Where This Fits with lesson 27's own 65.5% figure, the
`pg_get_wal_records_info` grouping recipe was re-used verbatim and extended with
`pg_get_wal_block_info`, and `pageinspect`'s btree functions were used as predicted. The Part VI
Debian audit is **discharged** (see front matter); the next is Part VII, lesson 31.

**NEW OPEN ITEMS, with homes.** (1) **`BTP_INCOMPLETE_SPLIT` has never been observed set** — lesson
28 read it in the source and in `_bt_moveright`'s handling of it but did not catch a page carrying
it, which needs a backend killed between `_bt_split` and the parent insert. **It is the only
structural claim in lesson 28's entry that is source-read rather than observed, and it is flagged as
such. Lesson 29 owns it** — `bt_page_stats` shows the flag, so this is one arm.
(2) **The descent-cost-vs-tree-height arm is unclaimed**: `_bt_getrootheight` returns
`btm_fastlevel` and `selfuncs.c` L6945 charges `(tree_height + 1) * DEFAULT_PAGE_CPU_MULTIPLIER *
cpu_operator_cost`; build 2-, 3- and 4-level indexes and check measured buffers against
`fastlevel + 1` and the planner's cost against both. **Lesson 31 is its natural home.**
(3) **`btm_fastroot` has never been seen to diverge from `btm_root`** — that needs page deletion to
strip a level, i.e. lesson 29.
Inherited and still open: the tuplecid Assert (27, needs an assert build or GDB, **unowned and the
only open claim in lesson 27's entry**), the nine `stream_*` callbacks (27, one `SET` away), the
`catalog_xmin` horizon (27), logical decoding on a standby (27), TOAST reassembly (27), **redo past
the resident working set (25, now four lessons old — claim it in 34 or abandon it in writing)**, the
lost-wakeup race under GDB (26), cascading replication and `becameHistoric` (26), promotion and
timeline switching (26), and lesson 24's hot-standby freeze path.

**THE MISSING-COUNTER CONTRIBUTION IS STILL NINETEEN DEEP, UNWRITTEN, BLOCKED ON A HUMAN** (needs
Aryant to post to `pgsql-hackers`; an unattended run must not). **A blocked item, not a to-do; the
entries and TRACK-ARCHIVE.md hold all nineteen — summarise and point, never re-list.** Lesson 28
added none, which is worth saying: it looked for one in `pg_stat_user_indexes` and `bt_page_stats`
and found the btree instrumentation honest as far as it goes. The strongest of the nineteen remains
`pg_stat_replication_slots.spill_bytes` omitting `ReorderBufferDiskChange`'s 8-byte `Size` prefix
per change (230,400,000 reported vs 233,600,000 on disk).

**Do not re-teach — lesson 28's §1-§5 and its Takeaways are the index.** Read both AS TAUGHT notes
below before writing a word of lesson 29.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-14 INCLUSIVE.** Lesson 28 took **12-14 (73
stories)**, which the previous run had correctly recorded as *not yet published at fire time* rather
than non-existent — **the third time that honesty rule has paid.** `/2026-12-15/` returned
`client_error` this run and is recorded the same way: **not yet published at fire time. THE NEXT RUN
TAKES 12-15 IF IT HAS APPEARED, PLUS ITS OWN DAY.** Endpoint behaviour this run, for the ledger:
`/archive/` served cleanly and listed 12-14 at 73; the dated page `/2026-12-14/` returned
`client_error` while the dated Markdown permalink `/2026-12-14.md` served the full edition — **a new
lead/lag pattern, the thirty-sixth distinct one.** A 73-story edition needs two fetches (114,437
characters; the first covered stories 1-65, an `offset: 100000` re-fetch recovered the tail of 8,
and **65 + 8 = 73 cross-checks against the archive's own count**, so completeness was proved rather
than assumed). Digest 11.5 KB for one edition, against 13.8 KB for two last run — **the one-edition
cost is ~11 KB and the two-edition cost ~6.9 KB each, so pairing editions is worth roughly 40% per
edition and should be preferred when there is a backlog.** Deep dive was **DataFusion's
`PartitionedTopKExec`**, a per-partition bounded heap that deletes `SortExec` +
`BoundedWindowAggExec` + `FilterExec` from the plan — the right pairing because the lesson spent the
day on ordered access without an ordering pass, which is the same trade. **Its honest caveat: the
post served as a STORED COPY retrieved 2026-12-14 06:16 UTC, not a live read, and the entry says
so** (playbook failure mode: "a stale stored copy mistaken for live"). Unspent, take or drop: the
**ECDSA weak-nonce mass key recovery** (highest absolute impact in the edition, zero track overlap)
and the **DuckDB.NET store-forwarding stall** (a real CPU-level mechanism; the right pairing for a
lesson about memory layout, not page structure). **ParadeDB's unified text+vector index is DROPPED**
as the previous run instructed. Lever unchanged: ~6-7 dense topic-phrase theme bullets per edition
from the first draft, never a per-story list.

**EVERYTHING ABOUT THE ENVIRONMENT AND THE TOOLING LIVES IN THE RUN PLAYBOOK, WHICH IS NOW TWO
FILES — READ BOTH BEFORE MEASURING ANYTHING.**
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) is volume 1, traps (1)-(53)
plus everything about the container; [`tracks/postgresql-run-playbook-2.md`](tracks/postgresql-run-playbook-2.md)
is volume 2, traps (54) onward, **with numbering continuous across the two** — the same split the
JanusGraph PR-candidate registers use. **Lesson 28 split it and nothing in volume 1 was deleted.**
Lesson 28 added traps (54)-(57) in volume 2: the rotten Debian-patch glob, `pg_get_wal_block_info`
needing a non-empty LSN range, `FETCH` not being sub-queryable, and `ctid` text parsing.
**(54) SUPERSEDES THE DEBIAN-PATCH AUDIT ONE-LINER PRINTED IN VOLUME 1, which globs
`debian/patches/*.patch` and silently skips the seven series entries that carry no `.patch`
extension — volume 1's copy is wrong and volume 2 says so; use volume 2's.** Lesson 27
added (47)-(53), including the band-table-from-commits method (52), which is the cheapest provenance
tool in the file and the one lesson 28 used.

**WHY THE SPLIT, AND A LIMIT EVERY RUN NOW HAS TO RESPECT: a single `create_or_update_file` /
`push_files` call carries the file's whole content inline, and lesson 28 measured the ceiling.**
44.6 KB, 44.4 KB, 43.8 KB and 11.5 KB of content all pushed first try; **a 66 KB call was rejected
before it reached GitHub** (`InputValidationError`, reporting the byte count received). Volume 1 at
56.5 KB sits in the untested gap, so adding one trap to it would gamble the whole update.
**Keep every file this log pushes under ~45 KB and split it when it gets close.** That is why this
file went 70.6 -> 43.8 KB and the root README 78.3 -> 44.4 KB on 2026-12-15, in both cases by
rolling accumulated narrative into git history with a commit and blob pointer, never by deleting.

**AND A HARD-WON TOOL FACT FROM THE SAME RUN: `mcp__github__create_or_update_file` DOES NOT ACCEPT
AN `edits` PARAMETER.** Passing one (old_str/new_str, as the Artifact tool takes) is silently
ignored and **whatever is in `content` is written instead** — lesson 28 truncated this file to an
11-byte placeholder that way and had to restore it from its own draft in the next commit. There is
no partial-edit path for a GitHub file: **always send the complete file content, every time.**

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
- [ ] 29 — nbtree page splits, deduplication, and the half-dead page deletion dance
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

-- LESSON 27 (2026-12-14) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-14-postgres-logical-decoding-reorder-buffer/README.md (single README,
51.8 KB, not split -- the dispatch, the buffer, the replay and the plugin are one pipeline and the
commit record is the hinge). Daily Diff 13.8 KB for TWO editions (48 + 54 stories) = 6.9 KB each.
Four Mermaid diagrams, all rendered from the FINISHED markdown on the FIRST pass with labels read
back; `&rarr;`, `&rArr;`, `&ge;`, `&lt;slot&gt;`, a stadium node, a hexagon `{{...}}`, and a label
containing a semicolon all survive.

WHAT LESSON 27 OWNS, so no later lesson re-teaches it: **the entry's four numbered sections are the
index.** §1 is the pipeline -- the two front ends (`XLogSendLogical` walsender.c L3134 /
logicalfuncs.c) sharing `LogicalDecodingProcessRecord` (decode.c L91), the
`ReorderBufferAssignChild` call that runs BEFORE the switch for every record, the `rm_decode` table
as the filter (SIX rmgrs define it; **every index AM is NULL**), and `SnapBuildFindSnapshot`'s four
states each needing one drained RUNNING_XACTS. §2 is the buffer -- the twelve-member tagged union of
which FIVE reach a plugin, the slab/slab/generation context triple, `ReorderBufferChangeSize`
L4378, `ReorderBufferCheckMemoryLimit` L3847's `>=` loop, and the two selectors differing in that
`ReorderBufferLargestTXN` CAN pick a subtransaction while `ReorderBufferLargestStreamableTopTXN`
cannot. §3 is replay -- commit order outside, the `binaryheap` over (toplevel + subxacts) x (memory
+ .spill) inside, `ReorderBufferBuildTupleCidHash` L1750 keyed on (RelFileLocator, ItemPointer), and
`max_changes_in_memory` = 4096 being restore-only. §4 is the plugin -- the 22-entry callback table
(5 mandatory), the `OutputPluginPrepareWrite`/`Write` pair, and `output_plugin_libraries` as a
security boundary. **NOT read and NOT blob-verified: worker.c, applyparallelworker.c, tablesync.c,
relation.c -- i.e. the whole SUBSCRIBER side. `ReorderBufferToastReplace` L4997 and the tup_context
were named and not read.**

MEASUREMENTS THAT CLOSED EXACTLY, so they can be cited rather than redone: the per-change accounting
constant pinned TWICE independently (slope exactly **1.000** across tuple lengths 69 and 472, a
**104.00-byte intercept**; a 1 kB bisection putting the eviction cliff at **exactly 11,520,000 =
20,000 x 576** with that exact-equality point still spilling once, proving `>=` not `>`);
**`spill_count` = ceil(total / work_mem) in 4 of 4 arms** with `spill_bytes` INVARIANT across all
four -- work_mem buys write events, not bytes; **the counter bug, 230,400,000 reported vs
233,600,000 on disk, a difference of exactly 400,000 x 8**, with 13 spill files (one per WAL segment
spanned, NOT one per spill event); **E1's filter -- 406 records / 151,323 bytes of WAL yielding 117
changes, with Btree at 65.5% of the record bytes and 115,528 bytes of FPI all discarded**; E3a's
ordering (interleaved writes emerging as two contiguous blocks ordered by commit LSN, higher xid
FIRST); E3b's merge (five xids, the aborted subxact's LSN missing from the middle and nothing
marking the gap); E4b (a row decoded as `c[integer]:55` while the live catalog reads
`........pg.dropped.4........`); **E5c -- 67,322 pgoutput payload bytes + 1,120 newlines = 68,442
exactly**, with ONE Relation message for 1,111 changes, = 60.4% of test_decoding's bytes; and E6
(slot creation blocking 5.045 s on one open writer against 0.050 s quiet).

THE SURPRISE WORTH REPEATING: the provenance check found a live bug, and the preconditions were
reproducible on the running binary but the failure was not. `ff5ba5f1` (Bug #19555) is in 16.16 and
NOT in 16.15: TUPLECID changes are queued on the TOP-LEVEL transaction and a subxact abort never
removed them, so `ReorderBufferBuildTupleCidHash` can see two entries under one key. Two independent
traces produced exactly that (pg_attribute tid 1/13 and tid 6/10), **both Asserts HOLD in both
traces** because command ids grow monotonically and the aborted subxact always ran earlier, and the
decoded output was correct both times. Tripping it needs the dead catalog TID re-inserted with a
fresh cmin, and **`VACUUM (FREEZE) pg_attribute` from a second session did NOT reclaim it, because
the still-open top-level transaction pins the vacuum horizon against its own aborted subxact's
debris** (lesson 14's MyProc->xmin finding, biting from a new side). **This is the one OPEN claim in
the entry, flagged in Where This Breaks Down §5.** Second finding, fully closed: `07963803` added a
`check_hook` to `output_plugin_libraries` in 16.16 only, so on 16.15 both `SET` and `set_config()`
accept a syntactically invalid list and `StartupDecodingContext` reads it as the EMPTY list.

Throwaway objects left by this run: NONE -- all pg27_* tables dropped, `pg_replication_slots` and
`pg_publication` EMPTY, `pg_replslot/` clean, and `logical_decoding_work_mem`,
`debug_logical_replication_streaming` and `output_plugin_libraries` all back to `default`.
**NO PERMANENT CHANGE: `wal_level` was set to `logical` for this lesson and ALTER SYSTEM RESET
afterwards**, deliberately, because logical-level WAL adds NEW_CID records to every transaction and
would distort lessons 28-30's index measurements.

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
