# TRACK-ARCHIVE, Volume 2

**Continuation of [`TRACK-ARCHIVE.md`](TRACK-ARCHIVE.md), started 2026-12-15 by the lesson 28 run.**
Volume 1 is unchanged and remains authoritative for every row it already holds — SQLite rows
through "31 – 33" and PostgreSQL rows "PostgreSQL 10" and "PG 11" through "PG 25". New rows go here.

**Why a volume 2.** Volume 1 is 68,251 bytes. A single `create_or_update_file` / `push_files` call
carries the whole file content inline, and this run measured where that breaks: 44.6 KB, 44.4 KB,
43.8 KB and 11.5 KB of content all pushed first try, while a 66 KB call was rejected outright with
`InputValidationError` before it reached GitHub. Volume 1 is above that failure point, so appending
one row to it would have risked the file. The same split was made the same day for the run playbook
(`tracks/postgresql-run-playbook-2.md`), and the JanusGraph PR-candidate registers already use it.
**The rule, now recorded in `TRACK.md`: keep any file this log pushes under ~45 KB, and split rather
than gamble.** (Lesson 29 moved that line, and lesson 30 moved it again: see the `PG 27` row below.
**Known-good is now ≤ ~48.4 KB, measured** — `TRACK.md` at 47,152 bytes and the root `README.md` at
47,552 both accepted first try on 2026-12-17, and lesson 31 pushed `TRACK.md` at 47,315 and the root
`README.md` at 48,358 on 2026-12-18. 66 KB remains the only known-bad point and the band between
them is still untested. **Lesson 32 moved it again and by a wide margin: `TRACK.md` at 53,911 bytes,
the lesson entry at 53,914, the root `README.md` at 51,865 and this file at 18,459 all accepted first
try on 2026-12-19 — so known-good is now ≤ ~53.9 KB.** The useful reading is that the ceiling was
never 45 KB and three runs spent effort trimming toward a number nobody had measured.
**Lesson 33 moved it once more, on 2026-12-20: the root `README.md` written out inline at 55,110
bytes, accepted first try — known-good inline is now ≤ ~55.1 KB.** It also pushed `TRACK.md` at
58,633 bytes and the lesson entry at 54,844 **by reference**, which is a different and much larger
limit; see the note on trap (65) immediately below. **Lesson 34 moved both on 2026-12-21: by
reference, the lesson entry at 59,565 bytes, `TRACK.md` at 62,776 and the playbook at 59,040 were all
accepted first try, and the root `README.md` was written out inline at 57,655. So inline known-good
is ≤ ~57.7 KB and by-reference known-good is ≤ ~62.8 KB — but by reference the real wall is a
different one entirely: a single call's referenced files may total no more than 64 KB, which is why
every large file now goes in a call of its own.**)

**THE REFERENCE FORM IS NOT A HIGHER CEILING. CORRECTED 2026-12-22.** Everything above describes
"inline known-good" and "by-reference known-good" as two different numbers, and lesson 34's note
reads the 64 KB figure as a *per-call sum* rather than as the cap itself. **It is the cap itself.**
The lesson 35 run sent a single 66,103-byte file by reference, alone, and got *"The files this call
references add up to more than 64 KB, so nothing was sent."* **64 KB is the ceiling for both paths**,
and the entry had to be trimmed to 64,729 bytes to go out at all. Playbook volume 3, trap (83), has
the measured table. The practical consequence for a day's push: of the six files a run touches, the
root `README.md` and this file must be written out inline (trap (65), below) and everything else must
be under 64 KB whichever path it takes — **plan the lesson entry to land near 60 KB rather than
discovering at push time that it is at 66.** That discovery is also why playbook volume 2 was closed
at trap (78) and volume 3 started: at 68,231 bytes it had become unpushable by any route.

**Trap (65) now has a measured threshold rather than a guess.** The `sha256:<hex>:<abs path>`
reference form refuses a file that "contains what looks like encoded data", and three runs recorded
that as an unpredictable property of individual files. Lesson 33 pushed six files through the same
call shape on one day and the pattern is **density, not length**. Counting runs of 48 or more
characters from `[A-Za-z0-9+/=_-]`:

| file | bytes | runs ≥ 48 | longest | one run per | outcome |
|---|---:|---:|---:|---:|---|
| root `README.md` | 55,110 | 197 | 88 | **280 B** | **REFUSED** |
| `TRACK-ARCHIVE-2.md` | 22,542 | 12 | 84 | **1,879 B** | **REFUSED** |
| lesson entry `README.md` | 54,844 | 13 | **106** | 4,219 B | accepted |
| `TRACK.md` | 58,633 | 4 | 65 | 14,658 B | accepted |
| `postgresql-run-playbook-2.md` | 51,386 | 1 | 53 | 51,386 B | accepted |
| `daily-diff.md` | 10,711 | 0 | — | — | accepted |

**The accepted file with the longest single run (106 characters) was accepted, and a refused file's
longest run was 84** — so no run-length rule explains it. The threshold sits between one run per
1,879 bytes and one run per 4,219 bytes. The runs come almost entirely from day-folder paths inside
markdown links (`2026/12/2026-12-18-postgres-planner-reloptinfo-path-cost-model/README.md` is 73
characters of base64url alphabet), which is why the two files that refuse are exactly the two that
carry a link table: the root README's 107-row index and this file's per-row *entry it indexes* lines.
**Both files are structurally destined to refuse and always will.** Budget to write them out inline;
do not spend calls re-testing the reference form on them.

**That last sentence was ignored on 2026-12-21 and cost exactly what it said it would.** The lesson 34
run sent this file by reference anyway, bundled with the day's `daily-diff.md`, and the refusal threw
away the whole call including the file that would have been accepted. **Two lessons: the advice above
is operative, not historical; and a mixed call is only as sendable as its least sendable file, so
never bundle a known-refusing file with anything.**

**Tested once more on 2026-12-22, deliberately and alone, and refused again** — this file at 33,220
bytes, one call, nothing else in it, *"contains what looks like encoded data"*. That was not a run
ignoring the advice: the file had grown by 11 KB since the threshold was measured and a single cheap
call settled whether the prediction still held, with nothing else at risk because the call carried
only this file. **It held. The prediction is now confirmed at two sizes 11 KB apart, and the question
is closed: write this file out inline, always, and if you must confirm anything, confirm it alone.**

**What an archive row is for.** `TRACK.md` keeps the handover notes for the two most recent lessons
only. Older notes are never deleted — they stay verbatim in `TRACK.md`'s own git history — and a row
here names the exact commit, blob and line range to read one back. The note-block policy is
explicit that a note may not be dropped without its archive row being added first.

## Rows

### PG 33 — PostgreSQL lesson 33 (2026-12-20), row locking, `table_tuple_lock` and EvalPlanQual

| field | value |
|---|---|
| archived on | 2026-12-22, by the lesson 35 run |
| read `TRACK.md` at commit | `d46fcfc9a45dbecbb1c677b02f09bff513716f18` |
| blob | `b82d4b0f625ffd29255469dd923fb9c9b6891de1` |
| blob size | 62,776 bytes |
| lines | **546–630** (the `-- LESSON 33 (2026-12-20) AS TAUGHT --` block, 7,171 bytes) |
| entry it indexes | [`2026/12/2026-12-20-postgres-row-locking-lockrows-epq/README.md`](2026/12/2026-12-20-postgres-row-locking-lockrows-epq/README.md) |

Rotated out on schedule: lesson 35's own note took its slot, leaving 34 and 35. At 7,171 bytes it was
**1,171 bytes over the ~6 KB cap**, which makes four consecutive overruns (31, 32, 33, 34) and five
counting lesson 35's own at ~7.4 KB. The cap has now been exceeded by every note since it was written.
**The honest reading is that ~6 KB is the wrong number for a lesson whose entry is 55–66 KB, not that
five runs in a row were undisciplined.** A future run that wants to fix this should raise the cap to
~8 KB in the policy rather than keep recording the overrun.

**Durable findings were carried forward before the note was dropped**, so reading the archived copy is
for provenance, not for facts still in use:

- The row-lock conflict matrix being *identical* to the table-lock conflict matrix in all sixteen
  cells, with `tupleLockExtraInfo[].hwlock` (heapam.c L144–L171) the only code involved, is in the
  entry and is the finding the note existed to protect.
- **`FOR UPDATE` changing which row VERSION a statement returns** — plain SELECT 10, same statement
  with `FOR UPDATE` 11 — was **used by lesson 34**, which measured the planner consequence: one
  `FOR UPDATE` on a 1,000-page table removes four workers from a 28,000-page scan in the same query,
  because `clauses.c` L936 sets UNSAFE on any `Query` with `rowMarks`.
- The three band tables this note carried (`execMain.c`, `heapam.c`, `nodeModifyTable.c`) are **void
  as of 2026-12-22**: the running binary is now 16.16 and no band table is owed to any future run. See
  `TRACK.md`'s `source-pin`.
- The three process wins are playbook volume 2 traps (73), (74) and (75) and are not repeated here.

**Settled since this note was written:** the inherited `tts_tid` item, which lesson 33 took and
abandoned in writing and lesson 34 did not touch, was **closed by lesson 35** from `tableam.h`
L1396–L1401 — `tts_tid` is the AM's output parameter and the slot layer owns only the representation —
and confirmed in the other direction by a 14,335-block trace that read a correct block number out of
`slot->tts_tid` after every `scan_getnextslot`. The 16.15 binary that was missing `c5c36ae6`'s two
assignments is no longer installed, so the warning attached to that item is void as well. **Four
lessons and two formal abandonments to close one item; the thing that closed it was not more reading
but a different vantage point.**

**Still open from this note:** `heap_lock_tuple`'s 350-line body and the MultiXact member walk,
`multixact.c` entirely, `execCurrent.c` / `WHERE CURRENT OF`, `ROW_MARK_COPY` and the `wholerow` junk
path, `RefetchForeignRow` and all FDW locking, MERGE's EPQ re-entry, and EPQ's re-execution cost
(argued from code, never measured). All of them are now the capstone's or nobody's.

### PG 32 — PostgreSQL lesson 32 (2026-12-19), the executor and tuple slots

| field | value |
|---|---|
| archived on | 2026-12-21, by the lesson 34 run |
| read `TRACK.md` at commit | `a809ba42a19ddc99ce6d43c30080e06240b208c7` |
| blob | `101e5a6d8dd5f558bc18bdbf96be5a5f69dffc00` |
| blob size | 58,633 bytes |
| lines | **504–591** (the `-- LESSON 32 (2026-12-19) AS TAUGHT --` block, 7,449 bytes) |
| entry it indexes | [`2026/12/2026-12-19-postgres-executor-planstate-tuple-slots/README.md`](2026/12/2026-12-19-postgres-executor-planstate-tuple-slots/README.md) |

Rotated out on schedule: lesson 34's own note took its slot, leaving 33 and 34. At 7,449 bytes it was
**1,449 bytes over the ~6 KB cap** — the second consecutive overrun after lesson 31's 511 bytes, and
larger. The cap is advisory and nothing enforces it; two overruns in a row is the point at which that
is worth saying out loud rather than noting per-lesson. Lesson 34's own note came in at 8,186 bytes,
which makes three.

**Durable findings were carried forward before the note was dropped**, so reading the archived copy is
for provenance, not for facts still in use:

- The thirteen-file executor byte-equality index is compressed into `TRACK.md`'s front matter, where
  lesson 34 extended it with sixteen more parallel-query files and a one-row `clauses.c` band.
- **The three-way dispatch decomposition (3.09 / 9.21 / 64.39 ns per tuple per node, `EXPLAIN ANALYZE`
  at 20.9× the node itself) is in the entry and was USED by lesson 34**, which quoted the plain-node
  figure when deciding that a 21.45 ns/tuple tuple-queue cost is the funnel rather than the extra node.
- **`OFFSET (SELECT 0)` is playbook volume 2 trap (69), and lesson 34 found its boundary**: it
  de-parallelises a query completely, because the `Limit` plus its attached `InitPlan` is exactly the
  shape the hazard walker treats as parallel-restricted. That is now trap (77), and it is the first
  time one of this track's own instruments has been shown to be *incompatible with a subject* rather
  than merely wrong.
- The `(g * 7919) % 1000` integer overflow and the bijection argument are trap (70).
- The `tbm_union`/`tbm_intersect` asymmetry — a starved `BitmapAnd` touching 822 blocks instead of 125
  to return the same 126, every one reported `exact` — is in the entry and summarised in the root
  `README.md`'s narrative, which was itself compressed to a stub on 2026-12-21 for the same funding
  reason (commit `a809ba42`, blob `7b2e766a`, 55,110 bytes).

**Still open from this note:** the two missing `tts_tid` assignments (`c5c36ae6`) are now **four
lessons old and unreproduced** — lesson 33 took and abandoned them in writing, lesson 34 did not touch
the slot layer at all. Lesson 35 is a table-AM lesson and the shape fits; it or the capstone must take
them or abandon them for good. `execExpr.c` and `execExprInterp.c` remain **wholly unread for the
third consecutive lesson** and are the largest remaining Part VII hole. `BitmapAnd`'s N × `work_mem`
peak was lesson 34's to take and lesson 34 did not take it: formally expired.

*(Closed 2026-12-22: lesson 35 took the `tts_tid` item and settled it — see the `PG 33` row above.
`execExpr.c` reached a **fourth** consecutive unread lesson and is now the capstone's single largest
debt.)*

The shape worth noting, and it is the counterpart to lesson 31's: **lesson 32 made four gifts and
lesson 33 used two; lesson 33 made four and lesson 34 used one.** The declined ones were declined for
the same stated reason both times — the instrument answered a per-page or per-record question and the
next lesson's questions were per-tuple or per-latency. **Three consecutive declines of
`pg_get_wal_records_info` is not three lazy lessons; it is evidence that Part VII's questions do not
live in the WAL stream.** That is only legible against the original notes, which is the argument for
archiving them rather than folding them into a summary.

### PG 31 — PostgreSQL lesson 31 (2026-12-18), the planner and the cost model

| field | value |
|---|---|
| archived on | 2026-12-20, by the lesson 33 run |
| read `TRACK.md` at commit | `538262459b8c538ca6dbdd7a569f8a46fbe67070` |
| blob | `59bc2d4b0fc867d81e6ad2eb6f678a15f6dfc8c4` |
| blob size | 53,654 bytes |
| lines | **461–535** (the `-- LESSON 31 (2026-12-18) AS TAUGHT --` block, 6,511 bytes) |
| entry it indexes | [`2026/12/2026-12-18-postgres-planner-reloptinfo-path-cost-model/README.md`](2026/12/2026-12-18-postgres-planner-reloptinfo-path-cost-model/README.md) |

Rotated out on schedule: lesson 33's own note took its slot, leaving 32 and 33. At 6,511 bytes it was
**511 bytes over the ~6 KB cap**, which is the first overrun since the cap was set — worth recording
because the cap is advisory and nothing enforces it.

**Durable findings were carried forward before the note was dropped**, so reading the archived copy
is for provenance, not for facts still in use:

- The `optimizer/` byte-equality index and the five band tables it built (`pathnodes.h`, `relnode.c`,
  `pathnode.c`, `allpaths.c`, `joinrels.c`) are compressed into `TRACK.md`'s front matter. Lesson 33
  added three more band tables there — `execMain.c`, `heapam.c` and a partial `nodeModifyTable.c` —
  **discharging lesson 32's name-only rule for `execMain.c` and lesson 25's deliberate drop of
  `heapam.c`.**
- **The cost-model inversion trick is playbook volume 2 trap (68)** and remains the cheapest planner
  instrument this track has. Lesson 32 declined it in writing (per-page instrument, per-tuple
  question); **lesson 33 declined it too, for the same reason**, and built a two-session `NOWAIT`
  probe harness and a `pg_get_wal_records_info` byte counter instead (trap (72)).
- The `pg_stats.correlation` blind spot — two statistically indistinguishable tables 10.5× apart in
  real clustering, priced within 8% of each other, 6,950 random fetches charged for 598 touched — is
  in the entry, which is permanent, and is summarised in the root `README.md`'s narrative.
- The GEQO cutover landing exactly at `geqo_threshold = 12`, and the 2,489× planning-time difference
  between a closable and a non-closable join graph at thirteen relations, are likewise in the entry.
- Lesson 30's **open item (2)** (the `maxentries/2` reading) was RESOLVED here: `compute_bitmap_pages`
  alone, costsize.c L6173.

**Still open from this note:** `amcostestimate` as a black box, the Mackert-Lohman `T > b` branch, and
extended statistics versus local clustering — all three unowned, and all three now two lessons old.

The shape worth noting: lesson 31 made four offers and **two were declined in writing by lesson 32**;
lesson 33 then declined a third (the correlation ladder) and used only the byte-equality method. **A
gift declined by two consecutive lessons is evidence the gift was about the wrong layer, not that the
lessons were lazy** — 31's instruments are all per-page, and Part VII's remaining questions are all
per-tuple. That distinction is only visible against the original text, which is the argument for
archiving notes rather than folding them into a summary.

### PG 30 — PostgreSQL lesson 30 (2026-12-17), the index AM interface

| field | value |
|---|---|
| archived on | 2026-12-19, by the lesson 32 run |
| read `TRACK.md` at commit | `844c2ce7d06fe2ced6a4f5632f5edeb00ebcd3c5` |
| blob | `39c91f3de808beca386c51a058839948d7a14689` |
| blob size | 47,315 bytes |
| lines | **396–465** (the `-- LESSON 30 (2026-12-17) AS TAUGHT --` block, 5,936 bytes) |
| entry it indexes | [`2026/12/2026-12-17-postgres-index-am-interface/README.md`](2026/12/2026-12-17-postgres-index-am-interface/README.md) |

Rotated out on schedule: lesson 32's own note took its slot, leaving 31 and 32. At 5,936 bytes it was
just inside the ~6 KB cap, so nothing was cut from it before archiving.

**Durable findings were carried forward before the note was dropped**, so reading the archived copy
is for provenance, not for facts still in use:

- The byte-equality index for `access/index`, `nodes/tidbitmap.c`, the three scan executor nodes and
  `heapam_handler.c` is in `TRACK.md`'s front matter. **Lesson 32 independently re-verified
  `tidbitmap.c` at `29a18584` for the third consecutive run**, and added the whole of
  `backend/executor/` plus `tableam.c` as a sibling block.
- `maxentries = work_mem_bytes / 64`, derived in lesson 30 from `sizeof(PagetableEntry) = 48` plus
  two pointers and compiled standalone rather than assumed, has now been **confirmed on three
  independent instruments**: the executor's own lossy threshold (30), the planner's
  `compute_bitmap_pages` (31), and the `BitmapAnd`/`BitmapOr` asymmetry at 64 kB (32).
- Lesson 30's **open item (2)** — whether the `/2` in the lossy-page estimate was the planner's or
  the executor's — was **RESOLVED by lesson 31**: `compute_bitmap_pages` alone, costsize.c L6173.
- Lesson 30's named gap, `tbm_union`/`tbm_intersect` and therefore `BitmapAnd`/`BitmapOr` being
  **UNTOUCHED**, was **RESOLVED by lesson 32**, which read both fold functions and measured the
  lossy-input asymmetry. That is the finding worth keeping: `tbm_union` lossifies (tidbitmap.c L530)
  and `tbm_intersect` never does — it sets `apage->recheck = true` (L640) and keeps the page exact,
  so a `work_mem`-starved AND reports `exact=822` where a well-fed one reports `exact=125`, with no
  `lossy=` line anywhere.
- The `IndexAmRoutine` / `indexam.c` section index, `MaxTIDsPerBTreePage = (8192-24-16)/6 = 1358`,
  the `kill_prior_tuple = all_dead` single assignment site, and `_bt_killitems`'s
  `if (j == nposting)` all-or-nothing rule all live in the entry, which is permanent.
- The method findings are playbook volume 2 traps **(63)–(65)**: autovacuum silently erasing LP_DEAD
  hints and reporting a bare `0`, "pre-installed" meaning the package and not a running cluster, and
  a file whose content looks like encoded data not being pushable by reference. **Trap (65) fired
  again on this very file this run**, which is why it was written out inline rather than sent by
  reference. *(Lesson 33 fired it a third time on this file, and finally measured the threshold —
  see the table at the top. Lesson 34 fired it a fourth time, by re-testing the form against the
  file's own written advice not to. Lesson 35 fired it a fifth time, deliberately and in a call
  carrying nothing else, to confirm the prediction still held 11 KB later. It did.)*

**Still open from this note:** LP_DEAD on a standby, and `nodeBitmapHeapscan.c`'s prefetch machinery
(L357–L560), which is now **four lessons** old and unread by every lesson that has passed through its
neighbourhood — 30, 31 and 32 each cited the file and each skipped that block. *(Seven lessons as of
2026-12-22, and still unread.)*

The shape worth noting: lesson 30 made three offers to lesson 31 and **all three were taken**,
including the `maxentries/2` reading it flagged as unproven and which 31 then corrected. Lesson 31
made four offers to lesson 32 and **two were declined in writing** — the three-table correlation
ladder and the cost-model inversion trick, both per-page instruments with nothing to say about a
per-tuple question. A declined gift is only visible against the original text, which is the argument
for archiving notes rather than folding them into a summary.

### PG 29 — PostgreSQL lesson 29 (2026-12-16), nbtree splits, deduplication and page deletion

| field | value |
|---|---|
| archived on | 2026-12-18, by the lesson 31 run |
| read `TRACK.md` at commit | `edbd51c5aa01676b23097307d38e76fb23d05502` |
| blob | `00d020ae8231fdfdaa172e9dbcb0e5a85154fa38` |
| blob size | 47,152 bytes |
| lines | **402–470** (the `-- LESSON 29 (2026-12-16) AS TAUGHT --` block, 5,981 bytes) |
| entry it indexes | [`2026/12/2026-12-16-postgres-nbtree-splits-dedup-page-deletion/README.md`](2026/12/2026-12-16-postgres-nbtree-splits-dedup-page-deletion/README.md) |

Rotated out on schedule: the note-block policy caps the block at the two most recent lessons, and
lesson 31's own note took its slot, leaving 30 and 31. At 5,981 bytes it was just inside the ~6 KB
cap, so nothing was cut from it before archiving.

**Durable findings were carried forward before the note was dropped**, so reading the archived copy
is for provenance, not for facts still in use:

- The `nbtpage.c` band table — built by lesson 28 from the two intervening commits and then
  **independently re-derived by fetch-and-diff by lesson 29, identical both ways** — is recorded as
  confirmed and discharged in `TRACK.md`'s front matter, now compressed to its shape (non-monotonic,
  trap (37)) plus a pointer to the two entries that derived it. **Part VII never needed it, and
  Part VII is now closed.**
- The per-hunk statement of `4bd8a961`'s presence in the running 16.15 binary — the missing re-read
  of `leafleftsib`/`leafrightsib`, and therefore corrupted half-dead leaf pages on standbys under
  redo — is compressed into the front matter with its trigger condition stated as **not attempted and
  not claimed**. It was lesson 34's and **lesson 34 did not take it: formally expired on 2026-12-21,
  the capstone's or nobody's.** *(And void as of 2026-12-22: the 16.15 binary is no longer
  installed.)*
- The split-point, deduplication and page-deletion section index (`_bt_findsplitloc`,
  `_bt_recsplitloc`, `_bt_deltasortsplits`, `_bt_defaultinterval`, `_bt_split_penalty`,
  `_bt_strategy`, `_bt_afternewitemoff`, `_bt_do_singleval`) lives in the entry, which is permanent.
- The `record_length = 64 + block_data_length(0) + block_data_length(1)` closure, the 1,278 heap TIDs
  on one leaf, and both transient on-disk flags caught with `kill -9` are measured in full in the
  entry and summarised in the root README's Part VI paragraph.
- The method findings are playbook volume 2 traps **(58)–(62)**: `stateDiagram-v2` rejecting `<br/>`
  and named entities in transition labels, `index_form_tuple` compressing a wide varlena index key,
  the never-committing-loop recipe for a crash-timing campaign, `wal_keep_size` needing to be pinned
  before any `pg_walinspect` range spanning a checkpoint, and the `text || "char"` cast.
  *(Trap (59) has a heap-side twin as of 2026-12-22: `repeat('t', 60000)` compresses to 697 bytes and
  never leaves the tuple, so a TOAST measurement silently measures nothing. Volume 3, trap (79).)*

The shape worth noting here, because it is the point of keeping notes rather than summaries: lesson
29's note made **three** offers to lesson 30 and said in advance which could be dropped. Two were
taken and **the third — pricing `_bt_afternewitemoff` on the arm where its bet is right — was
abandoned in writing**, exactly as the note permitted. Lesson 30 in turn made three to lesson 31 and
**all three were taken**, including one the note itself flagged as unproven: the `maxentries/2`
reading of its 644 kB split. **Lesson 31 resolved it against the note** — the `/2` is in the
planner's `compute_bitmap_pages`, never in `tbm_lossify`, which is why lesson 30 could not reconcile
its 643 kB row. That correction is only checkable against the original text.

### PG 28 — PostgreSQL lesson 28 (2026-12-15), nbtree's high key and right-links

| field | value |
|---|---|
| archived on | 2026-12-17, by the lesson 30 run |
| read `TRACK.md` at commit | `f414300193e3e08da40379da67668178eccc48f3` |
| blob | `a0cf1b3a51535a2ecbe0a7b32b6ab18ece3e728a` |
| blob size | 46,762 bytes |
| lines | **398–465** (the `-- LESSON 28 (2026-12-15) AS TAUGHT --` block) |
| entry it indexes | [`2026/12/2026-12-15-postgres-nbtree-high-key-right-links/README.md`](2026/12/2026-12-15-postgres-nbtree-high-key-right-links/README.md) |

Rotated out on schedule: the note-block policy caps the block at the two most recent lessons, and
lesson 30's own note took its slot. At 5,885 bytes it was a little under the ~6 KB cap, so nothing
was cut from it before archiving.

**Durable findings were carried forward before the note was dropped**, so reading the archived copy
is for provenance, not for facts still in use:

- The byte-equality index for the whole of `src/backend/access/nbtree` — eleven files plus
  `nbtree.h` and `nbtxlog.h` — is in `TRACK.md`'s front matter under *VERIFIED BYTE-EQUAL AT BOTH
  TAGS*, and **lesson 30 re-verified every one of those files by local blob hash this run**, adding
  `indexam.c`, `genam.c`, `tidbitmap.c`, `nodeBitmapHeapscan.c`, `nodeBitmapIndexscan.c`,
  `nodeIndexscan.c`, `heapam_handler.c`, `amapi.h`, `relscan.h`, `genam.h` and `tidbitmap.h` to the
  same list.
- The `nbtpage.c` band table it built from two intervening commits was **independently re-derived
  by fetch-and-diff by lesson 29 and came out identical**; it is recorded as confirmed and
  discharged in the front matter, and lesson 30 cited no line in `nbtpage.c`.
- The instrument-rot finding this note is most worth reading for — **the playbook's own
  Debian-patch audit one-liner failing by passing**, reporting 12 path lines instead of 24 and
  silently dropping `guc_tables.c` — is playbook volume 2 trap (54), and is the eighteenth entry in
  the root README's corrections taxonomy.
- The `edits`-parameter process failure that truncated `TRACK.md` to 11 bytes is in the push-ceiling
  paragraph of `TRACK.md` and in playbook volume 2.

The shape worth noting here: lesson 28's note promised four specific gifts to lesson 29 and
**all four were taken**, which is only checkable against the original text. Lesson 29's note made
three to lesson 30; **two were taken and the third — pricing `_bt_afternewitemoff` on its winning
arm — was abandoned in writing**, which is the other outcome the policy is meant to make visible.

### PG 27 — PostgreSQL lesson 27 (2026-12-14), logical decoding and the reorder buffer

| field | value |
|---|---|
| archived on | 2026-12-16, by the lesson 29 run |
| read `TRACK.md` at commit | `fdc747fba34c5219809d12afd72cb88424338685` |
| blob | `9f755f2fcd754be19c06ecdce82ea597d11cb023` |
| blob size | 46,302 bytes |
| lines | **406–467** (the `-- LESSON 27 (2026-12-14) AS TAUGHT --` block) |
| entry it indexes | [`2026/12/2026-12-14-postgres-logical-decoding-reorder-buffer/README.md`](2026/12/2026-12-14-postgres-logical-decoding-reorder-buffer/README.md) |

Rotated out because the note-block policy caps the block at the two most recent lessons, and lesson
29's own note took its slot. At 5,310 bytes it was inside the ~6 KB cap, so nothing was cut from it
before archiving — unlike the PG 26 row below, this one was rotated on schedule rather than because
it had outgrown the block.

**Durable findings were carried forward before the note was dropped**, so reading the archived copy
is for provenance, not for facts still in use:

- The byte-equality index for `src/backend/replication`, `replication/logical` and
  `replication/pgoutput`, and for the ~24 headers lesson 27 cited, is in `TRACK.md`'s front matter
  under *VERIFIED BYTE-EQUAL AT BOTH TAGS*, including the `snapbuild.c` special case (it differs
  across the tags but its one hunk is line-count preserving, so its line numbers are identical).
- The `reorderbuffer.c` / `decode.c` / `logical.c` / `pgoutput.c` / `walsender.c` band tables are
  pointed to from the *KNOWN TO DIFFER* list and live in full in the lesson 27 entry.
- The **tuplecid bug `ff5ba5f1`** (Bug #19555), present in the running 16.15 binary — TUPLECID
  changes queued on the top-level transaction that a subxact abort never removes — is the one still
  **open claim** in lesson 27's entry, and is carried in `TRACK.md`'s open-items list as needing an
  assert build or GDB. The second provenance finding, `07963803`'s missing `check_hook` on
  `output_plugin_libraries`, is fully closed and lives in the entry.
- The `logical_decoding_work_mem` sweep method, the `peek_changes` non-advancement trick, the
  `pg_recvlogical` append trap and the `max_replication_slots` wall are playbook volume 1 traps
  (47)–(53).
- **The strongest of the twenty missing counters** —
  `pg_stat_replication_slots.spill_bytes` omitting `ReorderBufferDiskChange`'s 8-byte `Size` prefix
  per change, 230,400,000 reported against 233,600,000 on disk — is summarised in `TRACK.md`'s
  missing-counter paragraph and measured in full in the entry.

**And a correction this row exists to record.** The "~45 KB push ceiling" stated at the top of this
file is **conservative by at least 1.5 KB**: lesson 29 pushed `TRACK.md` at 46,357 bytes and the root
`README.md` at 46,213 bytes, both first try, and the file this row archives from was itself pushed at
46,302 bytes by the lesson 28 run that wrote the rule. **The known-good band is therefore ≤ ~46.4 KB,
and the known-bad point is still 66 KB.** The rule stands as a planning target — split before you
reach it — but a run that lands at 46 KB should not spend an hour trimming. (Lesson 32 took this
further still: see the top of this file. Known-good is now ≤ ~53.9 KB. Lesson 33 took it to
~55.1 KB inline and showed that the reference form has a far higher limit still. Lesson 34 took
inline to 57.7 KB and by-reference to 62.8 KB, and found the reference form's real constraint: 64 KB
*per call*, summed across every file the call references. **Lesson 35 corrected the last clause: the
64 KB is the cap full stop, on one file alone as much as on a call's sum, and on the inline path
as much as the reference one. See the correction paragraph at the top.**)

### PG 26 — PostgreSQL lesson 26 (2026-12-13), streaming replication

| field | value |
|---|---|
| archived on | 2026-12-15, by the lesson 28 run |
| read `TRACK.md` at commit | `04925f7f8a85fb720f581887eb532258027244e4` |
| blob | `705197bf5257b3e06db72f2c99cd988ad8790a98` |
| blob size | 70,591 bytes |
| lines | **584–673** (the `-- LESSON 26 (2026-12-13) AS TAUGHT --` block) |
| entry it indexes | [`2026/12/2026-12-13-postgres-streaming-replication-walsender-walreceiver-slots/README.md`](2026/12/2026-12-13-postgres-streaming-replication-walsender-walreceiver-slots/README.md) |

Rotated out because the note-block policy caps the block at the two most recent lessons, and because
the note's own closing instruction demanded exactly this: at 7.5 KB it was over the ~6 KB cap and it
said to **archive it on the next rotation rather than cut a number out of it**. The lesson 28 run was
that rotation.

**Durable findings were carried forward before the note was dropped**, so reading the archived copy
is for provenance, not for facts still in use:

- The byte-equality index for `src/backend/replication` and `src/include/replication` is in
  `TRACK.md`'s front matter, under *VERIFIED BYTE-EQUAL AT BOTH TAGS*.
- The `walsender.c` / `walreceiver.c` / `slot.c` cross-tag band tables are pointed to from the
  *KNOWN TO DIFFER* list, and live in full in the lesson 26 entry.
- The **lost-wakeup bug `2ac618d7`** ("Fix lost wakeups in physical WAL senders"), present in the
  running 16.15 binary and found by that lesson's provenance check, is named in the entry; the
  open item to reproduce it under GDB is carried in `TRACK.md`'s open-items list.
- The two-cluster `pg_basebackup` recipe and the Debian config trap that makes such a standby refuse
  to start are playbook volume 1 traps (41)–(46).

Note the shape of this row, because it is the useful part: a note is **a record of what a run
believed at the time**, which is why it is kept rather than summarised away. Lesson 26 believed,
correctly, that the second cluster would not need rebuilding for lesson 27, and said so in advance —
that prediction is only checkable against the original text.

### Consolidated stubs — PostgreSQL 10 through 25

| field | value |
|---|---|
| consolidated on | 2026-12-15, by the lesson 28 run |
| read `TRACK.md` at commit | `04925f7f8a85fb720f581887eb532258027244e4` |
| blob | `705197bf5257b3e06db72f2c99cd988ad8790a98` |
| blob size | 70,591 bytes |
| lines | **360–583** (sixteen per-lesson archive stubs) |

Not an archived note — an archived *index*. `TRACK.md` carried sixteen near-identical stubs, one per
archived lesson note from PostgreSQL 10 to 25, each repeating a commit SHA, a blob SHA and a line
range that volume 1 of this file already records authoritatively. At roughly 18 KB they were a third
of `TRACK.md`'s comment block, and every run had to re-emit all sixteen to add one more. They were
replaced by a single paragraph pointing here.

**Nothing was dropped and no archive row was lost**: every one of those sixteen ranges still has its
row in [`TRACK-ARCHIVE.md`](TRACK-ARCHIVE.md), the notes themselves are still in `TRACK.md`'s git
history, and the stub text itself is at the commit and line range above.

Reading one back is: take the commit from its volume 1 row, `get_file_contents` `TRACK.md` at that
commit, and read the line range the row gives. **The older blobs, around 60 KB, still return inline
from one call; the newer ones do not** and need the oversized-result recovery described at the top
of playbook volume 1 — the tool saves the raw JSON to a local path that the error message names,
which is the fast path rather than a failure. **Anchor that cut on the full `{"content":[{"text"`
prefix and take the candidate that parses, not on the bare `{"content"` string: volume 2's own
trap (66) heading now contains that string, and lesson 32's first recovery of this playbook returned
a plausible 21 KB truncation of a 34 KB file. See trap (71).**
