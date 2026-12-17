<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 30
resume-at: 31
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
  here describing HOW its files were checked; the methods now live in the playbook (band-table build
  at trap (52); oversized-fetch recovery and the `list_commits`-per-path shortcut at the top of
  volume 1), the per-lesson reasoning lives in the entries, and what remains below is the flat index
  a future lesson needs. Full narrative in git history at commit
  `04925f7f8a85fb720f581887eb532258027244e4`, blob `705197bf5257b3e06db72f2c99cd988ad8790a98`
  (70,591 bytes), front matter lines 1-157.

  **VERIFIED BYTE-EQUAL AT BOTH TAGS, so their 16.16 line numbers describe the running 16.15 binary
  exactly.** Cite these freely.
  - `access/nbtree` (lesson 28, the WHOLE directory bar one file): README `52e646c7`,
    nbtcompare.c `720733b7`, nbtdedup.c `d4db0b28`, nbtinsert.c `d33f814a`, nbtree.c `6c5b5c69`,
    nbtsearch.c `b4d28313`, nbtsort.c `c2665fce`, nbtsplitloc.c `43b67893`, nbtutils.c `f81afbf7`,
    nbtvalidate.c `de823ddf`, nbtxlog.c `c87e46ed`; headers nbtree.h `9020abeb` (commit `3fa81b62`
    at both tags) and nbtxlog.h `7dd9fd02` (commit `cd7cdc55` at both tags).
  - **`access/index` + `nodes/tidbitmap.c` + the three scan executor nodes + `heapam_handler.c`
    (lesson 30, ALL byte-equal, verified by local blob hash against BOTH tags this run):**
    indexam.c `715e91e2` (29,900 B), genam.c `67246406`, amapi.c `8b02cdbe`,
    tidbitmap.c `29a18584` (44,297 B), nodeBitmapHeapscan.c `143bb290`,
    nodeBitmapIndexscan.c `83ec9ede`, nodeIndexscan.c `4540c778`, nodeIndexonlyscan.c `5df96bea`,
    nodeBitmapAnd.c `4c5eb2b2`, heapam_handler.c `5a17112c` (76,500 B); headers amapi.h `2d70c567`,
    relscan.h `d03360ea`, genam.h `7188d428`, tidbitmap.h `b64e3643`. **Cite these freely — no band
    table is owed to lesson 31 either.**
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

  **`nbtpage.c`'s BAND TABLE IS CONFIRMED AND DISCHARGED (lesson 29, 2026-12-16), and NOTHING in
  Part VII needs it.** 16.16 `cd7895d8` / 3,117 lines vs 16.15 `6558aea4` / 3,110. The map — offset 0
  below 16.16 L1957; +1 for 1957-2392; unmapped 2393-2407; -7 for L >= 2408, **non-monotonic, trap
  (37)** — was built from the two intervening commits by lesson 28 and then independently re-derived
  by fetch-and-diff by lesson 29, identical both ways. Full derivation in lessons 28 and 29's entries.
  `access/nbtree`'s other eleven files and both headers are byte-equal at both tags, re-verified by
  local hash by lessons 29 AND 30.


  **THE BUG IN THE RUNNING BINARY IS STATED PER HUNK (lesson 29's assignment, discharged).** Hunk 3
  is `4bd8a961` (2026-10-26, backpatched through 14): 16.16 L2395-L2404 re-reads
  `leafleftsib`/`leafrightsib` after re-locking `leafbuf`; **16.15 L2396-L2397 has NO re-read**, so
  the running binary has the buggy shape and, with the leaf registered `REGBUF_WILL_INIT`, redo
  applies a stale `leafleftsib`: **corrupted half-dead leaf pages on standbys.** Hunk 2 (`b87cc7a3`)
  leaves a faulty `Assert` at 16.15 L1954, unreachable on this non-assert build; hunks 1 and 4 are
  comment reflows. **Triggering it needs a multi-level deletion racing a split of the half-dead
  page's LEFT sibling — NOT attempted and not claimed; open, lesson 34 is its home.**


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

**STATUS: active. Lesson 30 shipped 2026-12-17 and left nbtree's interior for the boundary above
it** — `IndexAmRoutine`, the two mutually exclusive scan entry points, and the `TIDBitmap` only one of
them can fill. The structural finding is that **`amgettuple` and `amgetbitmap` share everything below
the boundary and differ only in who holds the loop**: `btgetbitmap` has no bulk path into a leaf, it
spins on `so->currPos.items` calling `tbm_add_tuples(tbm, heapTid, 1, false)` one TID at a time, so
**the index-side buffer count is identical between the two (11 against 11, 3 against 3)** and the
entire divergence is heap revisits — **10,011 buffers against 609 for the same 10,000 rows on 598
distinct blocks, with index-scan heap accesses equal to rows returned EXACTLY and bitmap heap accesses
equal to distinct blocks EXACTLY.** Arm A is the honest counterweight: when every match is on its own
page, the two cost **503 buffers each, identical**. The bitmap's memory bound reduced to one division
— **`maxentries = work_mem_bytes / 64`**, from `sizeof(PagetableEntry) = 48` plus two pointers, with
`MAX_TUPLES_PER_PAGE = 291`, `WORDS_PER_PAGE = 5`, `PAGES_PER_CHUNK = 256` — and the threshold for a
10,310-page bitmap was **predicted at 644.375 kB before measuring and landed on the kilobyte: 645 kB
`exact=10310 lossy=0`, 644 kB `exact=5116 lossy=5194`.** Lossification then costs **zero extra
buffers (10,400 both ways) and 856,725 rechecks = 8.58 discards per returned row, 95.66% of the whole
relation visited one line pointer at a time.** The decisive arm is `kill_prior_tuple`: **one
`amgettuple` pass turned 2,000 dead TIDs into 16 LP_DEAD bits on exactly 3 leaves (132 + 1,188 + 680 =
2,000, `dirtied=3`) and cut the next scan 892 -> 4 buffers; three `amgetbitmap` passes set nothing and
paid 889 each; and the bitmap scan then free-rode the hints (889 -> 4, its `ntids` 2,000 -> 0).** And
the channel is **all-or-nothing per index tuple** — 1,000 of 2,000 dead, interleaved through the same
posting lists, produced **zero** hints and a second scan at full price. **The next run takes lesson 31,
the planner — and owes the Part VII boundary audit.**


PREVIOUSLY: lesson 29 shipped 2026-12-16 with nbtree's split point, deduplication and page deletion —
`_bt_findsplitloc` as a scored candidate list rather than a formula, `record_length = 64 + bd0 + bd1`
closing four for four, 1,278 heap TIDs on one leaf, and both transient on-disk flags caught with
`kill -9`. Lesson 28 shipped 2026-12-15 with the high key and right-links.

The syllabus was written on 2026-10-19, the day the SQLite track's capstone shipped. The track was
paused on 2026-10-30 at Aryant's request so that JanusGraph could be the active subject; that track
ran 28 lessons and closed with its capstone on 2026-11-27, and this file was restored from commit
`b15be247946f61b279b6fc0491fd9db5b8228b0b` (blob `334867d68ca1a206a738886ba23de59d1d8d38be`,
83,498 bytes) by that run, byte-for-byte verified before editing. `tracks/postgresql.md` was
deleted in the same commit, as its own "How to resume" instructions required. Nothing in the
syllabus changed while the track was paused.

The order follows PostgreSQL's actual source layout rather than a textbook outline. It was built from
two pieces of primary evidence read on 2026-10-19: the chapter list of
[Part VII Internals](https://www.postgresql.org/docs/current/internals.html), and the ~25 in-tree
design documents under `src/backend/{access,executor,optimizer,replication,storage,utils}/**/README*`
in `postgres/postgres@45fc51fc`, which is where the project writes down how each module actually
works. The full list is in this file's git history at commit
`04925f7f8a85fb720f581887eb532258027244e4`. Those READMEs are the backbone of this track; the
documentation and `doxygen.postgresql.org` are the supplement. The layering runs: on-disk format → shared-memory buffers and locks → MVCC →
isolation → WAL and recovery → access methods → planner and executor.

**Why PostgreSQL after SQLite.** The four tradeoffs the capstone identified — catalog placement,
writer concurrency, cost-model resolution, and the verification oracle — are each resolved the
*opposite* way here: a catalog of real tables, many concurrent writers with per-tuple visibility,
a floating-point cost model, and no `integrity_check` at all. Every lesson in this track should be
readable as the other answer to a question SQLite already answered.

## Notes For The Next Run — READ THIS FIRST

**NOTE BLOCK POLICY, unchanged since 2026-12-06:** rotate the oldest note, keep **two**, cap your own
at **~6 KB, written as an index into the entry, not a restatement of it.** Lesson 28's AS TAUGHT note
was archived today (TRACK-ARCHIVE-**2**.md, row `PG 28`) exactly as the policy requires, leaving 29
and 30 below. Measurements go in the entry, tooling in the playbook; this section is about the TRACK.

**The next item is lesson 31 — the planner: `RelOptInfo`, `Path`, the cost constants, and the
join-order search.** First unchecked item, nothing skipped: 01-10 shipped 2026-10-20 to 2026-10-29,
paused 29 days, then 11 on 2026-11-28 through **30 on 2026-12-17**, one per day; all thirty are
indexed in the root [`README.md`](README.md). **No syllabus revision was needed** — lesson 30's scope
matched its title exactly, and the seam to 31 is clean: 30 owns the two scan *shapes* the AM offers,
31 owns how a cost is put on choosing between them. **Lesson 31 OPENS PART VII**, which means two
things beyond the lesson itself.

**LESSON 31'S TWO STANDING DEBTS, BOTH DUE THIS RUN.**

1. **THE PART VII DEBIAN-PATCH BOUNDARY AUDIT IS DUE** (`optimizer`, `executor`). Part VI's was
   closed by lesson 28. **Use playbook volume 2 trap (54)'s one-liner, not volume 1's — volume 1's
   is wrong and fails by passing.** Expect `wc -l debian/patches/series` = 14 and 24 path lines for
   23 files; anything else means the package changed and the audit needs re-reading, not re-running.
   This is the first audit that will run with a working instrument.
2. **`guc_tables.c` IS ONE OF THE TWO FILES DEBIAN PATCHES** (local `2f6ac1f2` vs upstream
   `5b047b2d`), and lesson 31 is about *cost constants*, which are GUCs. **Never cite an upstream
   permalink with a line number for a GUC definition.** Confirm every default from
   `select name, setting, boot_val, source from pg_settings` instead — `source = 'default'` is
   stronger evidence than the C anyway. The other patched file is `storage/buffer/bufmgr.c`.

**LESSON 31'S STARTING POSITION.**

- **GIFT 1: the thing lesson 31 has to predict has already been measured, twice, on fixtures that are
  still on disk.** `pg30_t` (correlated-by-construction, `g = i % 2000`) and `pg30_r` (random `g`),
  both 1,000,000 rows / **10,310 heap blocks** / ~897 index blocks / correlation ≈ 0. The numbers a
  cost model has to reproduce: `g < 20` touches **598 distinct heap blocks for 10,000 rows**, and the
  index scan pays **one heap buffer access per returned row**. `random_page_cost`, `seq_page_cost`
  and `effective_cache_size` are all at `source = default`; **state them before quoting a cost.**
- **GIFT 2: `maxentries = work_mem_bytes / 64` is exact and derived, not fitted**, so the planner's
  bitmap-lossiness estimate can be checked against a known threshold rather than a guess. 645 kB
  exact / 644 kB lossy for a 10,310-page bitmap.
- **GIFT 3: the two scan shapes are fully characterised at the AM boundary**, so lesson 31 does not
  have to re-derive what `amgettuple` and `amgetbitmap` do — only what they *cost*. Lesson 30's §1-§5
  are the index; **do not re-teach them.**
- **DEBT, unchanged and deliberately not paid: `wal_level` is `replica`, `data_checksums` is OFF and
  `wal_log_hints` is OFF, all at `source = default`.** Lesson 30 measured at those settings and said
  so, so **the `dirtied=3` figure in its §5 carries no FPI**; a lesson that turns either on changes
  every hint-bit and LP_DEAD number in lessons 27-30 and must say which it changed (trap (46)).

**DISCHARGED, do not carry forward.** Lesson 29's three gifts to 30: **two taken, one abandoned in
writing, exactly as it offered.** Posting lists were taken (they are what `_bt_readpage` flattens and
what `_bt_killitems` cannot partially kill); the two-point descent measurement was taken as the §3
baseline; **and open item (2), pricing `_bt_afternewitemoff` on the arm where its bet is RIGHT, is
ABANDONED — it is an insertion-path question with no home in a lesson about scanning, and lesson 29
explicitly permitted dropping it in writing.** Lesson 29's tombstone and diverged-fastroot fixtures
were not reusable because the container is rebuilt every run; see the note below.

**NEW OPEN ITEMS, with homes.** (1) **`tbm_lossify`'s victim selection is admitted-bad in its own
comment** ("essentially random order… should be paying some attention to the number of bits set")
and nobody has priced how bad. **Unowned — take it in 31 alongside the cost model, or drop it in
writing.** (2) **The `maxentries/2` reading of the 644 kB split is consistent but NOT proven**:
`nchunks` is exposed by no view and the 643 kB row cannot be reconciled with it. Needs GDB or a
relation small enough to enumerate chunk-header blocks. **Unowned.** (3) **`BitmapAnd`/`BitmapOr`
and `tbm_union`/`tbm_intersect` were deliberately not read** — the only path by which one bitmap's
lossiness infects another. **Lesson 32 (the executor) is its home.** (4) **Everything in lesson 30's
§5 is primary-only** (`genam.c` L120); repeating it on a standby would confirm `dead_items` stays 0
for both entry points. **Unowned, cheap, needs the two-cluster recipe at traps (41)-(46).**
Inherited and still open: bottom-up index deletion never triggered (33), the tuplecid Assert (27),
the nine `stream_*` callbacks (27), the `catalog_xmin` horizon (27), logical decoding on a standby
(27), TOAST reassembly (27), **redo past the resident working set (25, now six lessons old — claim it
in 34 or abandon it in writing)**, the lost-wakeup race under GDB (26), cascading replication and
`becameHistoric` (26), promotion and timeline switching (26), lesson 24's hot-standby freeze path,
and `4bd8a961`'s actual failure (34).

**THE MISSING-COUNTER CONTRIBUTION IS STILL NINETEEN DEEP, UNWRITTEN, BLOCKED ON A HUMAN** (needs
Aryant to post to `pgsql-hackers`; an unattended run must not). **A blocked item, not a to-do; the
entries and the two TRACK-ARCHIVE volumes hold all nineteen — summarise and point, never re-list.**
Lesson 30 added none, and like 28 and 29 it is worth saying so: `EXPLAIN (ANALYZE, BUFFERS)`,
`pageinspect` and the property API all reported honestly, and **both arithmetic predictions this
lesson made closed against them** — `maxentries = work_mem/64` to the kilobyte and
`exact + lossy = total blocks` in every row. The strongest of the nineteen remains
`pg_stat_replication_slots.spill_bytes` omitting `ReorderBufferDiskChange`'s 8-byte `Size` prefix per
change (230,400,000 reported vs 233,600,000 on disk).

**Do not re-teach — lesson 29's §1-§5 and lesson 30's §1-§5 are the index.** Read both AS TAUGHT
notes below before writing a word of lesson 31.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-16 INCLUSIVE.** Lesson 30 took **12-16 (87
stories)**, which the previous run had correctly recorded as *not yet published at fire time*. **That
honesty rule has now paid for the fifth time.** `/2026-12-17/` returned a **client error** this run
while the front page served cleanly and labelled 12-16 "Latest" at 87 — recorded the same way:
**not yet published at fire time. THE NEXT RUN TAKES 12-17 IF IT HAS APPEARED, PLUS ITS OWN DAY.**
Endpoint behaviour: the dated Markdown permalink `/2026-12-16.md` served but **truncates at 100,000
of ~120,000 characters** and WebFetch says so explicitly in a note; the front page returned all 87
headlines with source domains in ONE call, so **take the headline list from the front page and use
the dated `.md` only to resolve the specific URLs you will cite** — that is cheaper than two
offset fetches and it is new. Digest **11.7 KB for one edition**, in line with 11.5 KB for each of the
last two single-edition days; **pair editions whenever there is a backlog (≈6.9 KB each).** Deep dive
was **DirtyWrap, CVE-2026-145930** — a kTLS `sk_msg` cursor left on an empty slot after a splice, so
the next `send()` wraps to `sg.start` and writes 34 bytes over `/bin/su`'s entry point *in the page
cache*; every kernel since v4.20, deterministic where `splice_to_socket()` exists. **Paired because
the lesson supplies the mirror image**: `indexam.c` L719's "just make sure this is false..." is the
same unchecked convention between two code paths, and PostgreSQL gets away with it only because a
lost hint costs performance rather than a root shell. **Caveat stated in the digest: a stored copy
retrieved 2026-12-16 17:51 UTC, exploit not run.** Unspent: **DuckIR** (vector search beyond memory
in DuckDB — lesson 30's §4 question answered by another system; strongest pairing candidate offered)
and **the log 13 years later** (companion to 21-27). **pg_vexec still held for lesson 32**;
**PickBucket dropped as stale.** Lever unchanged: ~7-8 dense
topic-phrase theme bullets per edition from the first draft, never a per-story list.

**EVERYTHING ABOUT THE ENVIRONMENT AND THE TOOLING LIVES IN THE RUN PLAYBOOK, WHICH IS TWO FILES —
READ BOTH BEFORE MEASURING ANYTHING.**
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) is volume 1, traps (1)-(53)
plus everything about the container; [`tracks/postgresql-run-playbook-2.md`](tracks/postgresql-run-playbook-2.md)
is volume 2, traps (54) onward, **with numbering continuous across the two**.
**(54) SUPERSEDES THE DEBIAN-PATCH AUDIT ONE-LINER PRINTED IN VOLUME 1 — volume 1's copy is wrong and
fails by passing; use volume 2's**, and lesson 31 is the run that needs it. Lesson 30 added trap
**(63)**: an autovacuum silently erasing LP_DEAD hints between the scan that set them and the query
that counts them, reported as a bare `0`. **THE CONTAINER IS FRESH EVERY RUN** — volume 1 still says
the cluster is "pre-installed", which is true, but it is **down**, the extensions are gone and no
previous run's fixtures survive; budget ~5 s for `pg_ctlcluster 16 main start` plus three
`CREATE EXTENSION`s and ~4 s for `apt-get update` + `apt-get source`.

**THE PUSH CEILING, WITH A BAND RATHER THAN A GUESS.** A single `create_or_update_file` /
`push_files` call carries the whole file inline. **Known-good is ≤ ~46.8 KB** — lesson 29 pushed
`TRACK.md` at 46,762 bytes and the root `README.md` at 46,213, both first try — while **66 KB is
still the only known-bad point**; 46.8-66 KB is untested. Keep ~45 KB as the planning target and
split before you reach it, but **do not burn a pass trimming 46.3 KB down to 44.9 KB.** Measure in
BYTES (`len(t.encode())`, not `len(t)`): em dashes and arrows are multi-byte. Lesson 30 paid for its
new front matter and note by archiving lesson 28's note and compressing the two paragraphs it
discharged (the `nbtpage.c` band table and the per-hunk bug statement), which remains the pattern:
**every addition funds itself from something it makes obsolete.** And `create_or_update_file` **DOES
NOT ACCEPT AN `edits` PARAMETER** — passing one is silently ignored and `content` is written instead,
which truncated this file to 11 bytes on 2026-12-15. Always send complete content and re-read after.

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
- [x] 30 — The index AM interface: `amgettuple`, `amgetbitmap`, and the bitmap heap scan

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
Lesson 26's note (streaming replication) was rotated out by the lesson 28 run. Verbatim in this
file's git history: TRACK.md at commit `04925f7f8a85fb720f581887eb532258027244e4`, blob
`705197bf5257b3e06db72f2c99cd988ad8790a98` (70,591 bytes), lines 584-673. **Row "PG 26" in
TRACK-ARCHIVE-2.md records what was carried forward** -- the `replication/` byte-equality index, the
three band tables, the lost-wakeup bug `2ac618d7` present in the running binary, and the two-cluster
recipe plus Debian config trap now living as playbook volume 1 traps (41)-(46). Its one still-open
item, that race under GDB, is in the open-items list above.

-- LESSON 28 (2026-12-15) NOTE ARCHIVED ON 2026-12-17 ------------------------------------------
Lesson 28's note (nbtree's high key and right-links) was rotated out by the lesson 30 run. Verbatim
in this file's git history: TRACK.md at commit `f414300193e3e08da40379da67668178eccc48f3`, blob
`a0cf1b3a51535a2ecbe0a7b32b6ab18ece3e728a` (46,762 bytes), lines 398-465 (5,885 bytes). **Row
"PG 28" in TRACK-ARCHIVE-2.md records what was carried forward** -- the access/nbtree byte-equality
index (re-verified by lesson 30), the discharged nbtpage.c band table, and the Debian-patch
instrument-rot finding now living as playbook volume 2 trap (54).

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


-- LESSON 30 (2026-12-17) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-17-postgres-index-am-interface/README.md (single README, 39.1 KB, not
split -- the struct, the boundary, the two costs, the bitmap and the hint channel are one argument
about a single nullable function pointer). Daily Diff 11.7 KB for ONE edition (87 stories).
**Five sections, EIGHT arms (A-H), three diagrams, 15 provenance rows: 6.3 KB UNDER lesson 29 for
three extra arms** -- the saving is that §1-§2 are code reading with no measurement, so every arm
lives in §3-§5. Three Mermaid diagrams rendered from the FINISHED markdown on the first pass with
labels read back; newly confirmed on top of lessons 27-29's set: **`&mdash;` and `&hellip;` inside a
`subgraph` title, `&rarr;` and `&ge;` inside a cylinder `[("...")]`, a `{{hexagon}}` as the join
point of two edges, and `-- "label" -->` carrying `&amp;` in a `flowchart LR`.**

WHAT LESSON 30 OWNS, so no later lesson re-teaches it: **the entry's five numbered sections are the
index.** §1 is `IndexAmRoutine` amapi.h L210-289 -- **`amgettuple` L279 and `amgetbitmap` L280 are
BOTH nullable and an AM supplies at least one**, plus the six-AM property table showing btree alone
with `can_order`. §2 is indexam.c as the whole executor-facing surface: `index_getnext_tid` L567,
`index_fetch_heap` L625 with **`kill_prior_tuple = all_dead` L645 the ONLY place the flag is set**,
`index_getnext_slot` L666, `index_getbitmap` L711 with **L719 forcing it false**; §2.1 is the shared
flattening -- `_bt_readpage` L1544, `_bt_saveitem` L1800, `_bt_setuppostingitems` L1830,
`_bt_savepostingitem` L1868, and `MaxTIDsPerBTreePage = (8192-24-16)/6 = 1358` sizing `items[]` at
13,580 B and `killedItems` at 5,432 B. §3 is the two costs. §4 is the TIDBitmap. §5 is
`_bt_killitems` nbtutils.c L1740 with the **`if (j == nposting)` all-or-nothing rule L1876**.
**NOT read: `tbm_union`/`tbm_intersect` (so BitmapAnd/BitmapOr are UNTOUCHED), nodeBitmapHeapscan's
prefetch machinery L357-560, `amcostestimate`, the parallel-scan trio, and `nbtsort.c` plus
`nbtutils.c` beyond `_bt_killitems` -- still unread after three lessons in that directory.**

MEASUREMENTS THAT CLOSED EXACTLY, citable rather than redoable: **index-scan heap buffer accesses ==
rows returned (10,000) and bitmap heap accesses == distinct blocks (598), both exact**, with 598
independently counted from `ctid` and **the index side 11 == 11**; the one-match-per-page arm at
**503 == 503** (index-only at 4); **`maxentries = work_mem_bytes / 64`** from
`sizeof(PagetableEntry) = 48` + 2 pointers (291 / 5 / 256 / 4, compiled standalone, not assumed),
**predicted 644.375 kB and measured 645 kB exact vs 644 kB `exact=5116 lossy=5194`**, with
`exact + lossy = 10,310` in every lossy row; **10,400 buffers identical exact vs lossy** with
**856,725 rechecks, 8.58 per returned row, 956,550 of 1,000,000 rows examined**; and the hint arm
**16 dead index tuples on exactly 3 leaves, 132 + 1,188 + 680 = 2,000 heap TIDs, `dirtied=3` matching
the leaf count, 892 -> 4 buffers (223x)** -- reproduced identically on a second, independently built
table -- against **three bitmap passes at 889 setting 0**, the bitmap then free-riding (**889 -> 4,
`ntids` 2,000 -> 0**), and the interleaved arm at **1,000 dead TIDs -> 0 hints, 892 -> 892**.

THE SURPRISE WORTH REPEATING: **the bitmap scan is a free rider on a channel it cannot use.**
`index_getbitmap` L719 nails `kill_prior_tuple` false, so `amgetbitmap` can never set an LP_DEAD
bit -- but `_bt_readpage` L1623's `ignore_killed_tuples` test is caller-agnostic, so it READS every
bit an `amgettuple` scan set and took the whole 223x. A bitmap-only workload never generates the
hints it benefits from. **Second: deduplication and LP_DEAD hinting are coupled and nothing in
EXPLAIN shows it.** `_bt_killitems` cannot kill part of a posting list, so the same optimisation that
made lesson 29's indexes six times smaller silently decides whether this channel fires -- a 223x
difference in second-scan cost between two tables identical in plan, statistics and index size.

HONEST LIMITS STATED IN THE ENTRY, not papered over: the `maxentries/2` reading of the 644 kB split
is **consistent, not proven** (`nchunks` is exposed by no view, and the 643 kB row cannot be
reconciled with it) and is carried as an open item; §5's numbers are **primary-only**, since
`genam.c` L120 disables both the setting and the reading of LP_DEAD in recovery.

ONE PROCESS FAILURE WORTH CARRYING: the first hint-channel fixture was built WITHOUT
`autovacuum_enabled=off`, and an autovacuum removed all 16 LP_DEAD entries between the scan and the
decomposition query -- which then reports a bare `0` with no error. The tell is `total_heap_tids`
dropping by exactly the deleted count. Written up as playbook volume 2 trap (63). A cheaper second
slip: `DELETE ... WHERE g = 5 AND id % 2 = 0` matched **nothing**, because `g = i % 100` makes every
g=5 id odd; it produced a useful control arm by accident, but check your key space's parity first.

Objects left: **pg30_t/pg30_t_g (81 MB + 7 MB) and pg30_r/pg30_r_g (81 MB) deliberately LEFT** as
correlated/uncorrelated bitmap fixtures with a known 10,310-page footprint; pg30_k, pg30_m, pg30_n,
pg30_o and pg30_p are fine to drop, they rebuild in under a second each.
**NOTE, AND THIS MATTERS MORE THAN THE FIXTURES: THIS CONTAINER IS FRESH EVERY RUN.** None of lesson
29's pg29_* fixtures existed, the cluster was `down` (`pg_ctlcluster 16 main start` as root, ~2 s),
and `pageinspect`/`pg_walinspect`/`pgcrypto` all had to be CREATEd again. **Treat every "objects
left" line in this file as a courtesy, never as a precondition.** `wal_keep_size` set to `4GB` and
**ALTER SYSTEM RESET at the end**; `wal_level` `replica`, `data_checksums` off, `wal_log_hints` off,
all `source = default`, untouched. No `kill -9` this run.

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
