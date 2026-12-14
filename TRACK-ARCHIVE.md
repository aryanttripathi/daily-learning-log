# TRACK-ARCHIVE.md

Where to find the per-lesson scope and handover notes that have rolled off the end of
[`TRACK.md`](TRACK.md).

## Why this file exists

`TRACK.md` carries a comment block of per-lesson notes: what each lesson took, what it
deliberately left for a later lesson, which source it read, which measurements reproduced and
which did not. On 2026-10-12 that block had reached **68 KB**, and because the GitHub API can
only replace a file whole, every daily run had to rewrite all 68 KB in order to tick one
checkbox and append one note.

So `TRACK.md` now keeps the notes for the **two most recent lessons** only (it was three until
2026-12-06). Older notes are **not deleted and not duplicated** — they are already stored
permanently and immutably in this repository's git history, which is what git is for. This file is
the index into that history. **The same convention now applies to the root `README.md`:** on
2026-12-07 its 30 KB of day-by-day method narrative (the tdd.cat endpoint-disagreement log and the
handover-correction ledger) was rolled into git history for exactly this reason — at 85 KB the file
was forcing every run to re-emit the whole thing to add one index row. The pointer is in the
README's own *How This Works* section.

## How to read an archived note

Fetch `TRACK.md` at the commit or blob listed below and read its comment block. With the GitHub
MCP tools:

```
get_file_contents(owner="aryanttripathi", repo="daily-learning-log",
                  path="TRACK.md", sha="<commit sha from the table>")
```

The `sha` argument accepts a commit SHA and returns the file as it stood at that commit. The blob
SHA in the last column is the stronger pointer: it identifies the exact bytes regardless of which
commit you reach them through.

**Most archived copies of `TRACK.md` are too large for one tool call.** At ~55 KB and up the call
exceeds the MCP tool-result token limit and saves the content to a local file instead. The saved
file is a 2-element JSON array and **either element gets you the content**, which is worth knowing
because the two earlier notes each described only one of them:
element `[0]['text']` is the content with a leading `[Resource from github at ...]` marker to strip
with one regex (used three times on 2026-12-03, for `TRACK.md`, this file and the root
`README.md` — the simpler path), and element `[1]['text']` is the raw JSON envelope whose content
sits at `json.loads(d[1]['text'])['content'][1]['resource']['text']` (confirmed 2026-11-29 and
2026-12-01). **Whichever path you use, verify the recovery** by computing the blob SHA of what you
recovered and comparing it against the SHA in the listing or the table below; 2026-12-03 did that
for all three files, and **2026-12-07 is the reason it is not optional**: that run joined *both*
elements, got 99,264 bytes for a 49,238-byte file, and caught it only on the hash. A doubled file
looks entirely plausible. Budget two steps, not one.

**2026-12-08 added the other half of that warning: forgetting the prefix strip fails the same way,
quietly.** That run recovered `TRACK.md` via element 0 but skipped the regex, and got `e553d66e` /
46,911 bytes against the repo's `44b2c014` / 46,781 — **exactly 130 bytes too long**, which is the
length of the `[Resource from github at ...] ` marker and nothing else. The file read perfectly well
and would have been pushed with a corrupt first line. So the hash check catches two distinct
failures, doubling and prefixing, and neither is visible by eye.

**And there is now a cheaper path for a file that came back INLINE but needs editing on disk.** A
`get_file_contents` result under ~55 KB is not saved to a local file, so the obvious options are to
retype it or to re-fetch it. Neither is necessary: the result is embedded verbatim as a `resource`
object in the session transcript at `/root/.claude/projects/-home-claude/<session>.jsonl`. Walk the
JSON for a `resource` whose `uri` contains the path and write its `text` out. 2026-12-08 recovered
the 16,205-byte run playbook that way and it hashed to `c404ff20` first try. This is the standard
path for the playbook, which is always inline and always needs editing.

**2026-12-10 added the symmetric check on the way back out.** Recovery is verified by a hash;
**the push is not**, because emitting 50 KB verbatim as a tool argument has no automatic check at
all. After pushing a large file, re-list the directory and compare the pushed blob SHA against the
local one — one call. That run pushed `TRACK.md` at `5887b755` / 47,514 bytes and the repo listing
returned exactly that, which is the only evidence that a 47 KB verbatim emission was byte-perfect.

**The live `TRACK.md` no longer fits in one tool call, as of 2026-12-03.** The eighteenth trim took
it from 81 KB to ~72 KB and the nineteenth from ~74 KB to ~60 KB — but at 60 KB it *already*
overflowed on the 2026-12-03 run and had to be recovered via the path above. The twentieth trim
rotated lesson 13 out and the file still came back at ~58 KB, because lesson 16's own note block is
long. So the practical limit is nearer **55 KB** than 80, and the only lever that works is the one
lesson 15 found: write each new note as a short *index* into the "Notes For The Next Run" section
rather than a second copy of it. Prefer that shape — one detailed forward-looking section plus short
per-lesson index blocks — over three long parallel notes, and assume the recovery step is required
rather than exceptional.

## Archived ranges

| Lessons | Subject | Where the notes live | `TRACK.md` blob SHA at that commit |
|---|---|---|---|
| 13 – 24 | SQLite Internals | commit `724c164b9a3edfddd6993c458cbfa87c0c521805` (2026-10-12, the last commit before the first trim) | `e3aa5a6715fee568a4dfdead028d3d7624ca883f` |
| 25 | SQLite Internals | commit `5429a52018a46573b419ac99bf80d8fb3b0777b9` (2026-10-13, the last commit before the second trim) | `29cf5381c8b006917033a062727d9e6ce68b2cfb` |
| 26 | SQLite Internals | commit `ad3839f8be496cef3cf2db47fd4866cc7733b04d` (2026-10-14, the last commit before the third trim) | `68c8bcb936ccc25efac2076b649494b22a755cc2` |
| 27 | SQLite Internals | commit `8d6880a7dace31a374afc865d1556b9e3593caa4` (2026-10-15, the last commit before the fourth trim) | `e5e40ca598fb43fd2f26d090bc2bb10f576f4d5b` |
| 28 | SQLite Internals | commit `815ea964987e5764d01f917e944ca8a7eb5e2851` (2026-10-16, the last commit before the fifth trim) | `b11a76fdd03a5ee9ede69de38ec2585b029d0efd` |
| 29 | SQLite Internals | commit `aea7ae911690ab140bb7036d5588d06369ac10f7` (2026-10-17, the last commit before the sixth trim) | `1cb2703f12208654808b5bebde2299d80fddb95a` |
| 30 | SQLite Internals | commit `99aeb34381108985d51952987e71f9be978f235f` (2026-10-18, the last commit before the seventh trim) | `6c348998957d33c83ab6a3bc80755743eeec223a` |
| 31 – 33 | SQLite Internals | commit `5c5c0d88e5f5caf0c4b43c579dd76edeb64be644` (2026-10-19, the last commit before the syllabus was replaced by the PostgreSQL track) | `a21eb5940c9fd0dd7a3d47bce2e141b2628cd550` |
| **PG 01** | **PostgreSQL Internals** | commit `2fd269184b17e59f9091b82cb8934672fd32c8f7` (2026-10-23, the last commit before the eighth trim — the first of the PostgreSQL track) | `1feb2d21947ee646bf23f350c8ac84424fe87251` |
| **PG 02** | **PostgreSQL Internals** | commit `4b7ea85dcfcc830f71ca8ff16d7f26d84344b7a5` (2026-10-24, the last commit before the ninth trim) | `f47b8260ba0cab419ce2f4fc59a3e9c439ef6650` |
| **PG 03** | **PostgreSQL Internals** | commit `610357515b8e64cde4cb22cfaa3a34dd019456c4` (2026-10-25, the last commit before the tenth trim) | `91f09a63f3a86af94a3d519f09c62e5d69272be5` |
| **PG 04** | **PostgreSQL Internals** | commit `fffcd6bafd24c05eb83f0e2e46d0efab0597d880` (2026-10-26, the last commit before the eleventh trim) | `9fb0a858ff439a121aa72abf94e642c6fb06bc4b` |
| **PG 05** | **PostgreSQL Internals** | commit `5d3a81e3c7b92c6679f964fb9354092862b4c6a3` (2026-10-26, the last commit before the twelfth trim) | `54c92e672c6081eec9935d5f6f8514ad8520a7ed` |
| **PG 06** | **PostgreSQL Internals** | commit `01878f9bb5d3979a81c03925c2ae8219292b7dc6` (2026-10-28, the last commit before the thirteenth trim) | `df40aec01bc9a115a92e1d609bce79b1b8901e25` |
| **PG 07** | **PostgreSQL Internals** | commit `99a7b3b7eab710319907cbd11d5c311ebe61d4fa` (2026-10-29, the last commit before the fourteenth trim) | `937bfd19f68fdc42eebe5c83f1f636869629a59e` |
| **PG 08** | **PostgreSQL Internals** | commit `0fe7e863679c97fa83c2cc7ce35226b40c87ff6c` (2026-11-28, the last commit before the fifteenth trim — the first after the 29-day pause) | `458173fa9a1255ce9f3ce6232eec4ae5cffa6da2` |
| **PG 09** | **PostgreSQL Internals** | commit `f82697824b16bb308e6b4b7d1783e48a30643445` (2026-11-29, the last commit before the sixteenth trim) | `b76e6f7f5738a9c3262a9488eb9559b57b12b658` |
| **PG 10** | **PostgreSQL Internals** | commit `10bab0a1fef4635ae51e3e8543f4e7f8e2897184` (2026-11-30, the last commit before the seventeenth trim) | `1998603bb600d8703035f075464168d82ca4919a` |
| **PG 11** | **PostgreSQL Internals** | commit `b496a87cdd0915ae13a692e5552d99f00796dad9` (2026-12-01, the last commit before the eighteenth trim) | `1e9d7be5bf53cc075921c51ca9568de4a1f2c4a3` |
| **PG 12** | **PostgreSQL Internals** | commit `e3e8dd516c18012f8eb1b598335f4fca540cbb5d` (2026-12-02, the last commit before the nineteenth trim) | `d0efb83cb92b6bb2f536c989f3bef0c80d1e08cc` |
| **PG 13** | **PostgreSQL Internals** | commit `16dbce10ae67524217d51284c608b306dca00899` (2026-12-02, the lesson 15 commit — the last before the twentieth trim) | `893083f959daf4f41fae6239538332e8b1bc2eea` |
| **PG 14** | **PostgreSQL Internals** | commit `a6918e7ed6d81fb4c7d49d56b591b20f6ee28cab` (2026-12-03, the lesson 16 commit — the last before the twenty-first trim) | `c37ef50f0d1907b6dcbf5cdd986fcfcbf553db8c` |
| **PG 15** | **PostgreSQL Internals** | commit `ad5b0903a85056b3761fd2716e070b9f129095cc` (2026-12-05, the last commit before the twenty-second trim) | `d2b23e73093b3015d3f347358d4a95ff33c6698c` |
| **PG 16 – 17** | **PostgreSQL Internals** | commit `27c00a706bac76b76618df23c763ae26966f3a9e` (2026-12-06, the last commit before the twenty-third trim — **the first trim to archive TWO notes at once**, under the amended policy) | `ea19a22605393a5c199455ba0296c135043c9da3` |
| **PG 18** | **PostgreSQL Internals** | commit `2019850b8a357d23e42ad6e581b9d4dd27c6c5e5` (2026-12-07, the last commit before the twenty-fourth trim) | `3d94237126bd448a2c0582f052bf4a3992fa1c57` |
| **PG 19** | **PostgreSQL Internals** | commit `171483125386ec752df00f99f6d1c5d2f36e16c2` (2026-12-08, the last commit before the twenty-fifth trim) | `44b2c014e8c58986437c1798c46b70c1b1f26d81` |
| **PG 20** | **PostgreSQL Internals** | commit `21d659e11bee4a2c18e9c9ad6346120e59ff795d` (2026-12-08, the lesson 21 commit — the last commit before the twenty-sixth trim) | `3e9ac0f5353121de0db831a7f3b738549e6c66aa` |
| **PG 21** | **PostgreSQL Internals** | commit `d1db47d4cdaf74b333b058f14003e85fbbb6fa21` (2026-12-10, the last commit before the twenty-seventh trim) | `8bc26ca1061548a794372662b111165603b69bd7` |
| **PG 22** | **PostgreSQL Internals** | commit `8f4bf4074976e0aec060886de1f864d6926314de` (2026-12-10, the lesson 23 commit — the last commit before the twenty-eighth trim) | `5887b755faa6fb8b50eac6ad8a302d15947155e1` |
| **PG 23** | **PostgreSQL Internals** | commit `feac2f3a19b452ba95d77b5440673c64a5aad42d` (2026-12-12, the last commit before the twenty-ninth trim — the lesson 25 run's write-probe cleanup, which left `TRACK.md` byte-for-byte as the lesson 24 commit wrote it) | `a9cf3f46a7ab4a418f7b19a00799969ed69ab160` |
| **PG 24** | **PostgreSQL Internals** | commit `ae340013cd22b2cec707a2a071d3033ec4739ab7` (2026-12-13, the last commit before the thirtieth trim — the lesson 26 run's write-probe cleanup, which again left `TRACK.md` byte-for-byte as the lesson 25 commit wrote it) | `101fbdee3c95201698b24c5d75e6a1d3b140cbbf` |
| **PG 25** | **PostgreSQL Internals** | commit `e939c9354c7a7726fdd4043d2ce6a3c3fa0ee925` (2026-12-14, the last commit before the thirty-first trim — the lesson 27 run's write-probe cleanup, which again left `TRACK.md` byte-for-byte as the lesson 26 commit wrote it) | `a624e9e3e5c902c4d33d1e76f818664f8e6873e4` |

Notes on the rows:

- The **PG 23** blob (52,082 bytes, 647 lines) holds lesson 23's "AS TAUGHT" note at lines 446-510 —
  commit, `XLogFlush` and group commit. Open it for the two curves, which are the point of that
  lesson and are not worth re-measuring: **3,000 commits costing 3,000 `fsync`s at `on`, `local` and
  `remote_write` alike but 4 at `off`**, with `wal_records` and `wal_bytes` identical in all four
  configurations, and the **group-commit curve from 1.00 syncs per commit at one session to 6.37 at
  sixteen**, with the ceiling at 15.95 commits per flush — the session count, not the delay. Also
  open it for the `commit_delay` gate that fails silently (1000 µs at `commit_siblings = 100`
  measured identically to no delay at all, because `MinimumActiveBackends` can never pass) and for
  the measured asynchronous window, 104 bytes unflushed for ~50 ms. **Its honest qualification still
  governs every durability ratio this track reports, including lessons 24's and 25's:** fsync on this
  container costs 25-35 µs, so it is not a real storage device and every such ratio is a lower bound.
  This is also the blob the lesson 25 run archived **without the note having changed since lesson 24
  wrote it** — the commit named in the row is that run's write-probe cleanup, which touched no
  tracked file, so the bytes are the lesson 24 commit's.

- The **PG 25** blob (60,489 bytes) holds lesson 25's "AS TAUGHT" note at **lines 521-589** — crash
  recovery, the redo loop and the per-page LSN comparison. Open it for the two things that are not
  worth re-measuring: **986,485 records / 94,758,576 bytes replayed in 0.40 s and accounted to ZERO
  bytes** (94,059,507 record bytes + 421,357 MAXALIGN padding + 277,712 page headers = the LSN span
  exactly), at **2,466,212 records/s and 225.9 MB/s with 0.38 s of CPU inside 0.40 s elapsed**, i.e.
  single-threaded and CPU-bound on a resident working set; and **E2's designed split, 1,400 block
  references as 400 BLK_RESTORED / 600 BLK_DONE / 400 BLK_NEEDS_REDO with 400 of the 600 skips
  decided by EQUALITY** (`lsn == PageGetLSN`), so `<` instead of `<=` would redundantly re-apply 29%
  of that experiment's block work. Open it also for the surprise, which is the most quotable result
  in the whole track: **a zeroed WAL tail destroys committed data silently and the cluster reports a
  clean start** — 12.7 MB of zeros, `invalid record length ... expected at least 24, got 0`, **20,000
  committed rows gone**, and `database system is ready to accept connections` on the very next log
  line. Plus the mechanism finding that 4,096 bytes of random garbage **never reached the CRC**,
  failing on `record with incorrect prev-link` instead — a 64-bit back-link being a far cheaper
  filter than a checksum over the payload. Its `wal_consistency_checking` figure (**45.9x the WAL,
  7.7x the redo time, 2.5 µs per masked comparison**) is the local baseline that lesson 26 then
  replicated at 16.3 µs and lesson 27 cited in its §1 contrast. Its one still-open item, **redo past
  the resident working set**, is carried forward in `TRACK.md` and is now three lessons old. Like the
  PG 23 and PG 24 rows, the commit named is a write-probe cleanup that touched no tracked file, so
  the bytes are the lesson 26 commit's.

- The **PG 24** blob (56,653 bytes, 694 lines) holds lesson 24's "AS TAUGHT" note at lines 474-554 —
  checkpoints, the REDO pointer and the spread writes. Open it for the controller arithmetic, which
  is the point of that lesson and closed exactly: **a spread write landing at 54.001 s against a
  predicted `0.9 × 60` = 54.000 s**, draining a flat 844-845 buffers per 4 s sample with
  `wait_event = CheckpointWriteDelay` on eleven consecutive samples, **against 0.028 s for the same
  ~11,350 buffers under a manual `CHECKPOINT` — a factor of 1,929**; the **full-page-image cliff at
  31.8×** (4,193 versus 132 bytes per page for identical work with and without an intervening
  checkpoint), with **`pglz` beating `lz4` by 8.3%** on that data and the FPI identity exact at
  2,000 of 2,000 and 0 of 2,000; and `UpdateCheckPointDistanceEstimate`'s 0.90/0.10 decay
  **reproducing the logged value on four consecutive transitions**. Open it also for the surprise,
  which has since become a standing property of this container rather than a one-off: **the
  full-page image did not ride on the `UPDATE`** — `heap_page_prune_opt` reached each page first, so
  all 2,000 images landed on `Heap2/PRUNE` records while the `HOT_UPDATE`s that provoked them carried
  `fpi = 0`. **Lesson 26's E4 reproduced that unprompted**, as a record count jumping from 50,001 to
  58,164 between two identical `UPDATE` rounds on a `fillfactor = 70` table. The same note is where
  the parallel-vacuum path was reassigned from lesson 19 to lesson 34; that assignment stands and is
  written into the syllabus itself, so the note is not load-bearing for it.

- The **PG 22** blob (47,514 bytes, 597 lines) holds lesson 22's "AS TAUGHT" note at lines 420-477 —
  `XLogInsert`, the construction working area and the full-page-image decision. Open it for two
  things lesson 24 leaned on without re-deriving. First, the **proof of `needs_data =
  !needs_backup`**: two Hash/SQUEEZE_PAGE records at 17,050 and 143 bytes, both reconstructed to the
  byte, with 8 bytes of `XLogRegisterBufData` present in one and silently dropped in the other.
  Second, the **only direct observation of the assemble-and-retry**: a cross-session `CHECKPOINT`
  turned the same INSERT from 61 bytes into 222, with *zero* bytes of WAL between the checkpoint
  record's `end_lsn` and the insert's `start_lsn`, which is what makes it a proof rather than an
  inference. Lesson 24 built the oracle for that retry (`wal_fpi` against distinct pages touched
  since the checkpoint, verified exact at 2,000 of 2,000 and 0 of 2,000) but measured zero retries,
  so this note is still the only place the event itself appears.

- The **PG 21** blob (45,118 bytes, 577 lines) holds lesson 21's "AS TAUGHT" note at lines 398-464 —
  the WAL record format. Open it for the byte arithmetic, which is the point of that lesson: the
  same heap INSERT measured 24 + 22 + 54 = **100** bytes with no full-page image, 24 + 27 + 179 =
  **230** with an uncompressed image, and 24 + 29 + 75 = **128** with pglz, so checkpoint timing
  alone is worth 2.3×. Also worth opening for the parser-bug finding — dropping the
  `> datatotal` loop condition made a 51-byte payload's first byte read as a block id and
  fabricate a plausible fragment, which is what a terminator-free format does to an optimistic
  reader — and for the 51-byte resolution (`SizeOfHeapHeader` 5 + `lp_len` − `SizeofHeapTupleHeader`
  23, where 23 is `offsetof(t_bits)` and reasoning from `t_hoff` = 24 is off by one). **One claim
  in that note has since been narrowed: its "add exactly 1 to every `xlog.c` line number" drift
  rule is true only in the WAL insertion region. Lesson 23 (2026-12-10) diffed the two tags
  directly and found ten hunks with an accumulating offset (+1, +2, +3, +4 … +8).** Read the note
  for the method it introduced (`list_commits` on a path at both tags, then `get_commit` with
  `detail: "full_patch"`), not for that rule.

- The **PG 19** blob (46,781 bytes, 596 lines) holds lesson 19's "AS TAUGHT" note at lines 368-449 —
  VACUUM itself. Open it for the measurement tables, which are the fullest this track has produced:
  the `ceil(ndead/MAXDEADITEMS)` index-scan law verified exact at four `maintenance_work_mem` points
  with the per-round buffer and WAL deltas, both `dead_items` sizing branches read live out of
  `pg_stat_progress_vacuum`, and the exact WAL formulae `PRUNE = 55 + 2N` and
  `HEAP2 VACUUM = 48 + 2N` at four points each. Its three durable findings are summarised in the
  pointer that replaced it in `TRACK.md`, so you do not need the blob for those. **The one thing only
  the blob has** is the full reasoning on the truncation heuristic: that the `continue` at
  `vacuumlazy.c` L877 makes `nonempty_pages` count only scanned pages, so `possibly_freeable` came
  out as `160-0` and the `rel_pages/16` threshold waved through a truncation it should not have, with
  the L196 field comment wrong in the skipping case. That is the contribution-grade finding of the
  lesson and the argument for a comment or documentation fix if one is ever wanted. Note that its
  `source-pin` references are **16.15 blobs**, and 16.15 left the Ubuntu archive on 2026-12-08 — see
  `TRACK.md`'s current `source-pin`, and never reuse one of those SHAs as a 16.16 blob.

- The **PG 18** blob (49,238 bytes, 621 lines) contains the notes for PostgreSQL lessons 18 and 19,
  with lesson 18's at lines 359-484 — freezing and wraparound end to end: `relfrozenxid`,
  `datfrozenxid`, the anti-wraparound VACUUM and the `XLOG_HEAP2_FREEZE_PAGE` byte formula. Its
  handoffs were all re-stated in lesson 19's and lesson 20's notes before it was dropped: the
  `FRM_RETURN_IS_MULTI` item (carried from lesson 17, still unobserved after four lessons, and
  **now formally abandoned** — see lesson 20's note), the `GetRedoRecPtr` / `DELAY_CHKPT_START` /
  FPI-volume question (→ lesson 24), and the hot-standby halves of the freeze path
  (`snapshotConflictHorizon`, `isCatalogRel`, the `visibility_cutoff_xid`-vs-`OldestXmin` choice at
  vacuumlazy.c L1832-L1848, → lesson 26). It is also the last note written before
  `tracks/postgresql-run-playbook.md` existed, so the environment facts it carried inline are now
  in the playbook instead. **This blob is also the one the doubling trap bit on:** the lesson 20 run
  recovered it as 99,264 bytes by joining both JSON elements, and only the hash caught it.

- The **PG 15** blob (64,387 bytes, 814 lines) contains the notes for PostgreSQL lessons 15, 16 and
  17, with lesson 15's at lines 425-501 — hint bits end to end, from the `t_infomask` bit through
  `MarkBufferDirtyHint` to `XLOG_FPI_FOR_HINT`. **All three items it reserved for lesson 18 were
  discharged on 2026-12-05** and are written up in
  `2026/12/2026-12-05-postgres-freezing-wraparound/README.md`: the frozen-tuple exception to
  `buffer/README` rule 4 (why `0x0100` is a cache and `0x0300` is an assertion); what
  `XLOG_HEAP2_FREEZE_PAGE`'s 227 bytes contain (one freeze plan and 81 offset numbers, reproduced
  exactly as a prediction from the measured formula `53 + 12*nplans + 2*ntuples`); and why its E5
  `fpi_size` was 0 (no `CHECKPOINT` intervened, so the pages had already been imaged in that
  checkpoint cycle and `lazy_scan_prune`'s third disjunct never armed). Its still-open reservations
  are `initdb --data-checksums` / torn-page DETECTION, the unmeasured standby claims (→ lesson 26),
  and `GetRedoRecPtr` / `DELAY_CHKPT_START` / FPI volume (→ lesson 24). Its two reusable techniques
  — arguing line numbers from a Debian patch's hunk header, and fetch-whole-file-and-hash for a file
  too big to verify from a directory listing — are carried forward in `TRACK.md`'s `source-pin`.
  **CORRECTION TO THE PG 14 ROW BELOW, established by the lesson 18 run:** the recovery-path hash
  mismatch is NOT caused by a trailing newline. The saved tool-result JSON has **two** elements —
  element 0 is the prefixed file content, element 1 is the raw JSON envelope — and joining both
  doubles the file (129,990 bytes instead of 64,387). Take element 0 only, strip the
  `[Resource from github at ...] ` prefix, write with `newline=''`, and the blob SHA matches with
  the trailing newline intact. Verified on this very blob: `d2b23e73`, 64,387 bytes, first try.

- The **PG 14** blob (58,208 bytes, 745 lines) contains the notes for PostgreSQL lessons 14, 15 and
  16, with lesson 14's at lines 383-489 — `SnapshotData` field by field, `GetSnapshotData`'s four
  skip rules, `XidInMVCCSnapshot`'s three-step test and the full `HeapTupleSatisfiesMVCC` ladder.
  Its durable findings are carried forward in prose at the top of `TRACK.md`: snapshot `xmax` ==
  `latestCompletedXid + 1` exactly; **skip rule 3**, that an open writer whose xid *equals* `xmax`
  appears nowhere in the snapshot and needs an unrelated "bump" commit to materialise, which is now
  measurement trap (8) and has bitten three separate runs; that an unclosed cursor in an idle READ
  COMMITTED session pins the xmin horizon as hard as REPEATABLE READ does; and that 98% of a
  32,208-byte `SnapshotData` is a `subxip` array that is empty in almost every real workload.
  **This blob is the first archived row that does NOT read in one `get_file_contents` call** — at
  58 KB it overflows and needs the recovery path above, including the trailing-newline fix the
  lesson 17 run found (`jq -r` and `json.load`+`write` both append a newline the original lacks, so
  strip it before hashing or the SHA will not match).

- The **PG 13** blob (60,655 bytes, 767 lines) contains the notes for PostgreSQL lessons 13, 14 and
  15, with lesson 13's at lines 336-528 — xid assignment, `GetNewTransactionId`, `pg_xact`'s two
  status bits, and the measured negative that `TRANSACTION_STATUS_IN_PROGRESS` (`0x00`) means both
  "running" and "crashed", byte-identically and permanently. It also carries the reusable
  environment recipe this track runs on (the pre-installed cluster, `pg_snapshot_xmax` as a
  no-extension `nextXid` probe, `pg_read_binary_file` with the `page*8192 + byteno` offset, and the
  plpgsql `PROCEDURE` with `COMMIT` inside the loop as the xid burner); those facts are carried
  forward in prose at the top of `TRACK.md` and are not lost with the rotation. At 60 KB this is
  the **smallest** archived PostgreSQL blob so far and reads in one `get_file_contents` call.
  Lesson 13's still-open item — construct a persisted `0x03` `SUB_COMMITTED` on disk — was still
  open after lesson 16 and is carried in that lesson's note. **It is now closed by abandonment**
  (2026-12-06); see lesson 19's and lesson 20's notes for the reasoning.

- The **PG 12** blob (72,650 bytes, 906 lines) contains the notes for PostgreSQL lessons 12, 13 and
  14, with lesson 12's at lines 312-549 — the four tuple-lock strengths, the delegated conflict
  table, the `t_infomask` encoding, the multixact and the two-level `LockTuple` protocol. This blob
  is **small enough to read in one `get_file_contents` call**, which makes it the easiest archived
  note in the series to consult; the rows above mostly are not. The lesson's durable finding is
  that row locks are not in the lock manager at all, which the root README now states directly.

- The **PG 11** blob (81,146 bytes, 990 lines) contains the notes for PostgreSQL lessons 11, 12 and
  13, with lesson 11's at lines 251-504. It is the only convenient place to read lesson 11's note —
  `LOCKTAG`, the conflict table, the lock partitions, the fast path and `deadlock.c`. Its one
  still-open item (confirm the partition assignment is content-addressed, force a genuine
  `DS_SOFT_DEADLOCK`, measure `FastPathTransferRelationLocks` against `max_connections`) was carried
  forward in prose by lesson 14's note, but the measurements are only here. **This is also the
  largest state `TRACK.md` has reached**: rotating lesson 11 out took the file from 81 KB to ~72 KB,
  back under the single-call limit.

- The **PG 10** blob (83,421 bytes, 1,021 lines) contains the notes for PostgreSQL lessons 10, 11
  and 12, with lesson 10's at lines 236–476. It is the only convenient place to read lesson 10's
  note — pins versus content locks, the cleanup lock, and the LWLock implementation — including the
  two-cluster primary/standby recipe, the `postgresql-server-dev-16` compile-time-constant probe,
  and the `#undef printf` trap that goes with it. Lesson 13's run carried those three environment
  facts forward in prose, but the measurements are only here.

- The **13 – 24** blob also contains the notes for lessons 25 and 26, which were retained in
  `TRACK.md` at the time of the first trim.
- The **25** blob contains the notes for lessons 25, 26 and 27. It is the more convenient place to
  read lesson 25's note, because the 13–24 blob is 68 KB.
- The **26** blob contains the notes for lessons 26, 27 and 28, and is the most convenient place to
  read lesson 26's note — the one on the `WhereLoop` cost model, the closed-form `SEARCH`/`SCAN`
  crossover, and the tie rule.
- The **27** blob contains the notes for lessons 27, 28 and 29, and is the most convenient place to
  read lesson 27's note — the one on `sqlite_stat1` arithmetic, the `sqlite_stat4` sample
  selection, and the `szTabRow` boundary where the scan-versus-index decision flips because of a
  column the query never mentions. It also carries the standing reminder that `WHERETRACE` needs
  **both** `SQLITE_DEBUG` and `SQLITE_ENABLE_WHERETRACE`, and that `sqlite3WhereTrace` is
  `SQLITE_PRIVATE`, so a harness must `#include "sqlite3.c"` to set it.
- The **28** blob contains the notes for lessons 28, 29 and 30, and is the most convenient place to
  read lesson 28's note — the one on the VDBE sorter: the PMA on-disk format decoded by hexdump, the
  `mxPmaSize` memory threshold and the spill boundary predicted to the single row, the 16-PMA cliff
  reachable by one page of `cache_size`, the `typeMask` fast-path gates, and `LIMIT -1` measuring
  2.74× slower than no `LIMIT` at all. Its unresolved sorter-mmap item was **closed by lesson 31**,
  whose note records the answer.
- The **29** blob contains the notes for lessons 29, 30 and 31, and is the most convenient place to
  read lesson 29's note — the one on savepoints and statement journals: a statement transaction
  *is* a savepoint at `db->nSavepoint + db->nStatement`; `WHERE_ONEPASS` shown to have **no
  effect** on statement journalling because `mayAbort` is never set for a `DELETE`; and the 64 KB
  spill threshold predicted in closed form and then hit to the single input row, 65,600 bytes in
  exactly two `xWrite` calls.
- The **30** blob contains the notes for lessons 30, 31 and 32, and is the most convenient place to
  read lesson 30's note — the one on virtual tables and `xBestIndex`: every output field's entry
  value read from inside the callback (`estimatedCost = 5e+98`, `estimatedRows = 25`, both reset on
  every call), the cost channel's `10·log₂` quantisation and the point above 2×10⁹ where
  `sqlite3LogEstFromDouble` stops computing a logarithm and reads the IEEE-754 exponent instead, the
  K+4 call-schedule bound, the `xDestroy == 0` trap that yields a misleading `no such module`, and
  the `sqlite_dbpage` truncation finding that **contradicts the documented** "any `ROLLBACK TO` will
  cancel the null-INSERT" rule, with the two differing statement sequences measured by file size.
- The **31 – 33** blob is the **final state of the SQLite `TRACK.md`**: it carries the notes for
  lessons 31, 32 and 33 *and* the complete 33-item syllabus with every lesson title as taught,
  all 33 boxes checked. It is therefore the right place to read lesson 31's mmap/allocator note
  (the 256-byte `unixFetch` end-of-file gate, the 4,368-byte cost of a cached 4,096-byte page, and
  `setupLookaside`'s three-branch arithmetic matched at nine configurations), lesson 32's verifier
  note (the two checkers, the min-heap byte-accounting proof, and the `quick_check` gap), and
  lesson 33's `VACUUM` note (the randomly-named `ATTACH`, the transfer optimisation, and the
  post-commit `xTruncate`). Read it before writing anything that refers back to the SQLite track.
- The **PG 01** blob is the first PostgreSQL-track trim, and it carries the notes for PostgreSQL
  lessons **01, 02 and 03** together with the handover that was written *to* lesson 04. It is
  therefore the right place to read lesson 01's note — the one on `RelFileLocator` and
  `RelFileNumber` being a typedef of `Oid` (so the compiler cannot catch an OID/filenode mix-up),
  `GetRelationPath()`'s nine `sprintf` branches and its deliberate return-by-value, the
  `forkNames[]` array with **no underscores in it** (the underscore comes from the `"%u_%s"`
  format string, which is why `pg_relation_size(rel,'fsm')` takes `'fsm'` and not `'_fsm'`),
  `md.c`'s on-disk segment invariant and the zero-length K+1st segment that `mdtruncate()` keeps
  on purpose, and the reusable ceilings: `BLCKSZ` 8192, `RELSEG_SIZE` 131072 blocks, 32,767
  segments per fork, and 32 TiB **minus 16 KiB** per fork because *two* `BlockNumber` values are
  reserved rather than one. Note that lessons 01 and 02 were written **without a cluster** and
  claim no observed figures; lesson 04 later measured and confirmed lesson 02's two outstanding
  predictions.
  **Read this one with lesson 08's note in hand:** lesson 08 (2026-10-27) turned the segment
  invariant and the zero-length K+1st segment from paper into measurements — a 142,858-block
  relation with segment 0 at exactly 1,073,741,824 bytes and a `.1` of 11,786 blocks, and a
  `VACUUM` truncation that left `.1` present at **0 bytes** and invisible to `mdnblocks`.
- The **PG 02** blob carries the notes for PostgreSQL lessons **02, 03 and 04** together with the
  handover that was written *to* lesson 05. It is therefore the right place to read lesson 02's
  note — the one on `PageHeaderData` by byte offset, the `SizeOfPageHeaderData = offsetof` trick,
  the page fingerprint `00 20 04 20` at offsets 16–19, `pd_flags`' four defined bits, `ItemIdData`'s
  three bitfields and why they cap `BLCKSZ` at 32 KB, the four `lp_flags` states,
  `PageAddItemExtended`'s four-way `PANIC` check and its three `WARNING` refusals, the 8160-vs-8164
  `MAXALIGN` derivation, `MaxHeapTuplesPerPage` = 291, the four free-space functions and why there
  are four, `compactify_tuples`' two modes, and the modified FNV-1a checksum in full — including
  the **checksum validity window** ("many or even most pages in shared buffers have invalid page
  checksums"), which is the fact most likely to be needed again.
  **Read this one before citing the fingerprint:** lesson 05 later showed by measurement that
  bytes 16–19 are identical on an FSM page, so the fingerprint identifies *zero special space*,
  not *heap*. Lesson 02's framing of it is narrower than it reads.
- The **PG 03** blob carries the notes for PostgreSQL lessons **03, 04 and 05** together with the
  handover that was written *to* lesson 06. It is therefore the right place to read lesson 03's
  note — the one on `HeapTupleHeaderData` by byte offset (0 `t_xmin`, 4 `t_xmax`, 8 `t_field3`,
  12 `t_ctid`, 18 `t_infomask2`, 20 `t_infomask`, 22 `t_hoff`, 23 `t_bits[]`, with
  `SizeofHeapTupleHeader` = 23 and `MinHeapTupleSize` = 24), the two nested unions and the
  27-versus-23 resolution of the documentation's Table 66.4, `ItemPointerData`'s six bytes and why
  `BlockIdData` is split into `bi_hi`/`bi_lo` at all, `t_ctid`'s **four** meanings with the
  chain-following rule (`xmin(next) == xmax(this)`), all sixteen `t_infomask` bits and all of
  `t_infomask2` tabulated against their owning lesson, the composite constants that are not bits
  (`HEAP_XMIN_FROZEN` = `0x0300`, `HEAP_MOVED` = `0xC000`), the `BITMAPLEN`/`t_hoff` step function
  measured at natts 8/9/16/72/73, and the null bitmap's LSB-first order with **1 meaning NOT
  NULL**. **Read this one before re-deriving anything about the tuple header**; lesson 06 cites its
  numbers without re-deriving them. It is also the blob that still contains lesson 04's incorrect
  `HEAP_FSM_CREATION_THRESHOLD` claim in the lesson 04 note — see the `PG 02` annotation above and
  the correction recorded in lesson 05's note.
  **And read it with lesson 12's note in hand for the `t_infomask` lock bits**, which lesson 03
  tabulated against their owning lesson and lesson 12 spent: `HEAP_LOCK_MASK` is `0x0050`, two
  non-adjacent bits, and `HEAP_KEYS_UPDATED` `0x2000` in `t_infomask2` is numerically the same
  value as `HEAP_UPDATED` `0x2000` in `t_infomask`.
  **Lesson 21 (2026-12-08) spent the `SizeofHeapTupleHeader` = 23 fact in a way worth knowing:**
  `heap_insert` registers a tuple's WAL payload from offset **23**, not from `t_hoff` = 24, so a
  WAL block-data length is `SizeOfHeapHeader` (5) + (`lp_len` − 23) and the record carries one
  alignment byte the page itself skips over. Reasoning from `t_hoff` gives an answer one byte short.
- The **PG 04** blob carries the notes for PostgreSQL lessons **04, 05 and 06** together with the
  handover that was written *to* lesson 07. It is therefore the right place to read lesson 04's
  note — the one on attribute storage: the unifying thesis that `heap_compute_data_size()` is
  **both** the layout oracle and the TOAST loop's measuring stick (every one of the four TOAST
  passes is a `while (heap_compute_data_size(...) > maxDataLen)`), the six alignment macros on two
  axes (nominal vs conditional × datum vs pointer) with the `att_align_nominal` pointer-alignment
  "hack" comment that is sound only because `t_hoff` is `MAXALIGN`ed, `att_addlength_pointer`'s
  three cases proved exhaustive by its own `AssertMacro`, the varlena bit-layout comment quoted
  whole for both endiannesses, the **126-byte boundary** derived from `VARATT_CAN_MAKE_SHORT` and
  then measured with `pg_column_size` (124→125, 125→126, 126→127, 127→**131**), the pad-byte peek
  with its two-line four-case proof, and the measured column-order result (18 pad bytes in a
  54-byte payload). It also carries lesson 04's two **closed** lesson-02 debts: the heap page
  fingerprint `1c00 e01f 0020 0420` at bytes 12–19 and `MaxHeapTupleSize` 8160 pinned by the
  constant "row is too big: size 8168" message across `n = 8133..8140`.
  **Read this one with the `PG 02` and `PG 03` annotations in hand:** it is also where lesson 04's
  incorrect `HEAP_FSM_CREATION_THRESHOLD` / `FSM_LOCAL_MAP` handover claim lives, which lesson 05
  disproved (the patch was reverted in 2019 and never re-landed — no released PostgreSQL has a
  small-table FSM exemption).
- The **PG 05** blob carries the notes for PostgreSQL lessons **05, 06 and 07** together with the
  handover that was written *to* lesson 08. It is therefore the right place to read lesson 05's
  note — the one on the Free Space Map: `FSM_CATEGORIES` 256 and `FSM_CAT_STEP` 32 with the floor/
  ceil asymmetry between `fsm_space_avail_to_cat` and `fsm_space_needed_to_cat` and why category
  255 is reserved, `NonLeafNodesPerPage` 4095 against `SlotsPerFSMPage` **4069** as the ragged
  remainder, the reusable byte offsets (`fp_next_slot` at page offset 24, the page root at 28, leaf
  slot *k* at **4123 + k**), `fsm_logical_to_physical` fully evaluated so the fork is **not**
  level-major and the minimum fork is three blocks, `fsm_search_avail`'s expanding search triangle
  and the two self-correcting rebuild paths, `fp_next_slot` written under a *shared* lock on
  purpose, the measured finding that **the upper levels are stale until `VACUUM`** (the same
  `INSERT` landing on a different block before and after), the 32-byte ceiling trap measured to the
  byte (8 bytes of rounding costing one 8 KB page), `MaxHeapTuplesPerPage` = 291 first *observed*,
  and the honest non-result that the predicted 291-ceiling `PageGetHeapFreeSpace() == 0` trap
  **did not fire**. It is also where the correction to lesson 04's `HEAP_FSM_CREATION_THRESHOLD`
  claim is recorded in full, and where the "bytes 16–19 identify zero special space, not heap"
  correction to lesson 02 lives.
  **Two of its claims were narrowed by later runs:** lesson 06 showed that "a one-page table has no
  FSM fork" holds only *pre-*`VACUUM`, and lesson 08 answered its open question about whether the
  three-block FSM floor is a consequence of extension (it is `fsm_logical_to_physical`'s
  interleaving, not `smgrextend`).
- The **PG 06** blob carries the notes for PostgreSQL lessons **06, 07 and 08** together with the
  handover that was written *to* lesson 09. It is therefore the right place to read lesson 06's
  note — the one on the visibility map: all of `visibilitymapdefs.h` (`BITS_PER_HEAPBLOCK` 2,
  `VISIBILITYMAP_ALL_VISIBLE` `0x01`, `ALL_FROZEN` `0x02`, `VALID_BITS` `0x03`, and the `0b10` code
  point that is **unreachable by assertion at both ends**), the flat-array geometry (`MAPSIZE`
  8168, `HEAPBLOCKS_PER_BYTE` 4, `HEAPBLOCKS_PER_PAGE` **32672** = 255.25 MiB of heap per VM page,
  with no tree and therefore no ragged remainder, unlike lesson 05's 4069), the reusable address
  formula (VM page `b / 32672`, byte `24 + (b % 32672)/4`, bit shift `(b % 4) * 2`) **measured at
  the first VM page boundary crossed in this track** — heap block 32,671 landing on page offset
  **8191**, the last byte of the page, and block 32,672 on byte 24 of the next, on a 35,000-block
  table whose FSM fork independently confirmed lesson 05's arithmetic at 11 blocks; the
  two-places-one-truth argument for `PD_ALL_VISIBLE` and the pin-before-lock dance it forces; the
  five `visibilitymap_clear` call sites in `heapam.c` with their four `XLH_*_ALL_VISIBLE_CLEARED`
  flags and `MarkBufferDirty` rather than `MarkBufferDirtyHint`; **PG 16's own quoted argument for
  why setting a VM bit must be WAL-logged while the FSM pays nothing**, priced with `pg_waldump` at
  **59 bytes per heap page marked** (978 of 980 records at exactly 59 bytes, 5.65% of one 16 MB
  segment); `COPY FREEZE` setting both bits at load time with no `VACUUM`; the byte sequence
  `85 → 255 → 243` (`0x55` = `VISIBLE_MASK8`, then `0xff`, then `0xf3`) that proves the addressing
  scheme in three `get_byte` calls; and the **blind spot**: with the map truncated to nothing and
  861 heap pages still claiming `PD_ALL_VISIBLE`, `pg_check_visible` returned **zero rows**,
  because the checks detect over-claiming only. It also carries the seven-point 16-versus-master
  divergence table for `visibilitymap_set` (who locks, who logs, and the return value).
  **Read this one with lesson 07's note in hand:** lesson 06's headline "one cold update costs
  **59** heap fetches" was corrected by lesson 07 to **58** on a one-row-narrower table — the
  figure is `rows-on-the-dirtied-block + 1`, not a constant. Lesson 06's refinement of lesson 05
  stands: a one-block heap *does* get an FSM fork, but only after its first `VACUUM`.
  **And read it with lesson 09's note in hand** for the layer underneath: lesson 06's `RBM_ZERO_ON_ERROR`
  and `vm_extend` treated the buffer manager as a black box, which lesson 09 (2026-10-28) opened.
- The **PG 07** blob carries the notes for PostgreSQL lessons **07, 08 and 09** together with the
  handover that was written *to* lesson 10, and is the version of `TRACK.md` that still contains
  all three of those note sections. It is therefore the right place to read lesson 07's note — the
  one on HOT updates and page pruning: `LP_REDIRECT` and the line-pointer state machine, the
  819-byte prune heuristic located to within one row, the HOT-blocking matrix, the zero-growth
  steady state, the WAL comparison (166 vs 247 bytes/update), and the one-idle-transaction
  finding. Archived on **2026-10-29 by the lesson 10 run**.
- The **PG 08** blob carries the notes for PostgreSQL lessons **08, 09 and 10** together with the
  handover that was written *to* lesson 11, and it is also **the last state of `TRACK.md` from
  before the 29-day JanusGraph pause ended** — the version the 2026-11-27 run restored
  byte-for-byte from git history. It is therefore the right place to read lesson 08's note — the
  one on `smgr` and `md.c`: the segment map, relation extension batching and the fsync request
  queue, with `strace` rather than SQL as the primary instrument, the 142,858-block relation whose
  segment 0 measured exactly 1,073,741,824 bytes, and the `VACUUM` truncation that left a
  zero-byte `.1` segment invisible to `mdnblocks`. It is also where the **per-file patch-check
  discipline** was established: lesson 08 found that one of the Debian patches touches `bufmgr.c`
  and insisted that the `+++`/`---` paths be extracted **per file rather than in bulk**, which is
  the rule every later lesson has followed. Archived on **2026-11-28 by the lesson 11 run**.
  **Read it with lesson 11's note in hand for one correction of method, not of fact:** lesson 08's
  note recorded 15 patches in `debian/patches/series`; lesson 11 re-fetched the same
  16.15-0ubuntu0.24.04.1 source on 2026-11-28 and counted **14**. The series is not frozen even
  within one upstream version, which is exactly why the check is per-run and per-file.
  **And lesson 12 superseded the per-file check itself** — see the `PG 09` annotation below.
  **Lesson 20 (2026-12-07) found the second patched file**, four lessons after the per-file rule was
  reaffirmed: `utils/misc/guc_tables.c`, local `2f6ac1f2` against upstream `5b047b2d`. `bufmgr.c`
  was never the only one — it was the only one anybody had looked at.
  **And lesson 21 (2026-12-08) found the harder version of the same lesson: the *source package*
  is not frozen either.** 16.15-0ubuntu0.24.04.1 left the Ubuntu archive entirely, so a run can no
  longer fetch the release the installed binary was built from. The method that replaces it is to
  blob-compare each cited file against **both** upstream tags and flag the ones that differ; eight
  of nine were identical across 16.15 and 16.16, and `list_commits` on the ninth file's path named
  the two backpatched commits in one call.
- The **PG 09** blob carries the notes for PostgreSQL lessons **09, 10 and 11** together with the
  handover that was written *to* lesson 12. It is therefore the right place to read lesson 09's
  note — the one on the buffer manager and the clock sweep: the four shared-memory arrays and their
  per-buffer costs measured out of `pg_shmem_allocations`, `BufferDesc`, `GetVictimBuffer` and the
  strategy ring, `initscan`'s `rs_nblocks > NBuffers / 4` threshold, and `BgBufferSync`. It is also
  where two **standing environment facts** were first recorded and are still cited: that
  `postgresql-16-dbgsym` **is not in the Ubuntu 24.04 archive** at all, so `gdb` cannot resolve a
  file-static like `StrategyControl`; and that `/usr/bin/time` does not exist, with `psql \timing`
  as the substitute. Archived on **2026-11-29 by the lesson 12 run**.
  **Read it with lesson 12's note in hand for one genuine supersession of method, which is the most
  useful kind of correction this file records.** Lesson 09 concluded from the missing debug symbols
  that "any lesson planning to read a shared-memory struct directly must find another way," and
  offered its own arc trick as that way. Lesson 12 found a second and better one for a whole class
  of cases: **a static C table that feeds a `LOCKMODE` is readable straight out of `pg_locks`**, so
  `tupleLockExtraInfo[].hwlock` was recovered — all four entries, in order — from a catalog view
  with no probe and no debugger. Lesson 12 also replaced lesson 08's per-file patch-series check
  with a strictly stronger one: **compute each local file's git blob SHA and compare it against
  upstream's, which a GitHub directory listing returns for free**, which proves byte identity
  rather than inferring it. Both are available to every later lesson, and the patch-series check is
  now a cross-check rather than the primary evidence.
  **Lesson 13 (2026-11-30) scaled that method up and it is now the standard:** eleven files
  verified against upstream `REL_16_15` in four directory listings, with no file content entering
  the context at all. **Lesson 14 (2026-12-01) took it to fourteen files across eight listings**,
  and added the one control the method was missing: one of the fourteen was *also* fetched directly
  through `get_file_contents`, and its reported blob SHA agreed with the locally computed one.
  Do that once per track and the whole method is anchored rather than assumed.
  **Lesson 17 (2026-12-04) made the opposite refinement and it is the cheaper one:** eleven files
  verified across **four** listings rather than lesson 16's six, by grouping the files by directory
  before fetching. The listing count, not the file count, is what a run pays for.
  **Lesson 20 (2026-12-07) added the one remaining cost saving:** ask the listing for `html_url`
  in the *first* call, alongside `name` and `sha`. A listing taken with `name`+`sha` only has to be
  re-requested to get the permalinks, which is a second call for nothing.
  **Lesson 21 (2026-12-08) added the two-tag variant the archive change forced**, and it costs one
  extra listing per directory: compare every cited file against `REL_16_15` *and* `REL_16_16`, since
  the source tree and the running binary are no longer the same release. A file equal at both tags
  has line numbers valid for the binary; a file that differs must say so in the entry.
- Lessons 01–12 of the SQLite track predate the note block; those lessons have no handover notes,
  only their documents.

After the 2026-10-19 run, `TRACK.md` describes a **new track — PostgreSQL Internals, 35 lessons** —
and after the 2026-12-10 run its note block holds the notes for PostgreSQL lessons **22 and 23**
only, plus the handover to lesson 24. Every SQLite note, and now PostgreSQL lessons 01–21's, lives
in git history, indexed by the table above.

**The 29-day pause changed nothing about this file's contract.** The PostgreSQL track was paused on
2026-10-30 after lesson 10 and resumed on 2026-11-27; lesson 11 shipped on 2026-11-28 and performed
the fifteenth trim exactly as the procedure below requires — archive row first, then drop. A pause
does not rotate the note block, so the `PG 08` row was the first archival in **30 days** and the
block it trimmed had sat unchanged throughout. The sixteenth trim followed one day later, on
2026-11-29, the seventeenth on 2026-11-30, the eighteenth on 2026-12-01, the nineteenth on
2026-12-02, the twentieth on 2026-12-03, the twenty-first on 2026-12-04 and the twenty-second on
2026-12-05; the cadence is back to one per run. **The twenty-first trim is the first one that did
NOT shrink the file**: rotating lesson 14 out removed 107 lines, and lesson 17's own note plus a
rewritten "Notes For The Next Run" section added more, taking `TRACK.md` from 58 KB to **64 KB**.
Rotation alone no longer pays for a run's additions, so the next trim must cut the forward-looking
section as well as rotate.

**The twenty-second trim (2026-12-05) did both and STILL did not shrink the file**, which settled
the question. It rotated lesson 15 out *and* cut "Notes For The Next Run" from 216 lines to ~105,
and `TRACK.md` went 64,387 → 68,296 bytes regardless. The arithmetic is simple and did not close:
a rotated note is replaced by a ~1.5 KB stub, while each new AS TAUGHT note cost 9–12 KB.

**The twenty-third trim (2026-12-06, the lesson 19 run) changed the policy rather than applying it,
and it is the first trim that actually shrank the file: 68,296 → ~49,200 bytes.** It did three
things at once, and all three are now the standing policy:

1. **Two notes, not three.** Lessons 16 and 17 were archived together — the `PG 16 – 17` row above,
   and the reason that row covers a range rather than a single lesson.
2. **An AS TAUGHT note is capped at ~6 KB and must be an index into its entry, not a restatement.**
   The entries are permanent, indexed and far more readable than a note that repeats them, which is
   the same argument the "What this file is not" section below already makes.
3. **Operational knowledge was moved out of `TRACK.md` entirely**, into
   `tracks/postgresql-run-playbook.md`: the pre-installed cluster, the blob-SHA provenance method,
   the big-file recovery path, `WebFetch`'s behaviour, the verified Mermaid rules, and the now
   twenty-nine cumulative measurement traps. That material is a property of the container and the
   tools, not of the syllabus, and it was what had made "Notes For The Next Run" 214 lines long on
   its own. **The playbook's trap numbering is append-only**, because notes and archived blobs cite
   traps by number. A later track should create its own playbook on day one rather than growing one
   inside `TRACK.md`.

**The twenty-fourth trim (2026-12-07, the lesson 20 run) applied that policy without amending it,
and it held: `TRACK.md` 49,238 → ~46,800 bytes.** Lesson 18's note rotated out, lesson 20's own came
in at ~6.7 KB as an index into its entry, and the three things it learned about the container went
to the playbook rather than into the note. **It also extended the same convention to the root
`README.md`**, which had reached 85 KB and was growing ~2 KB a day: the tdd.cat endpoint log and the
handover-correction ledger were rolled into git history at commit
`461aba97cb2d5e03bfa17d71baaba3491dab0259`, blob `12b1b73102ab0e3c9c1647335db7fdb2015c2440`
(82,407 bytes), with their operative rules kept in condensed form. That took the README to ~55 KB,
of which 28 KB is the index itself and therefore irreducible. **Watch that file: the index grows one
row a day and nothing else there can be cut.**

**The twenty-fifth trim (2026-12-08, the lesson 21 run) held the line again at roughly flat:
`TRACK.md` 46,781 → 45,848 bytes**, with lesson 19's note rotated out and lesson 21's added. Two
things about it are worth recording. First, **the trim is now paying for itself only just**: the
rotation freed ~82 lines and the new note plus a rewritten `source-pin` consumed nearly all of it,
because the pin had to absorb a genuine environment change (the 16.15 source package leaving the
Ubuntu archive) and that is load-bearing for every later run. Second, **that run's "Notes For The
Next Run" section came in at ~8.6 KB, over the 6 KB cap, and said so in the section itself rather
than quietly restating the cap** — which is the right handling: the cap is a budget, not a fiction,
and a run that exceeds it should name the reason and expect the next one to come back under. Do the
same rather than silently widening the policy.

**The twenty-sixth trim (2026-12-09, the lesson 22 run) was the first to make `TRACK.md` SMALLER
while adding a note: 45,848 → 45,118 bytes.** Lesson 20's note rotated out (the `PG 20` row above),
lesson 22's came in, and the thing that paid for it was **the `source-pin` block becoming settled
fact**: lesson 21 had to spend ~2 KB explaining that the archive had moved and that line numbers
were therefore uncertain, where lesson 22 replaced the uncertainty with a one-line rule ("add 1 to
every `xlog.c` line number") plus the two commits that prove it. **That is the general pattern worth
copying: a block in this file or in `TRACK.md` is large while a situation is unresolved and small
once it is pinned, so resolving the situation is a size lever as well as a correctness one.** The
run's own "Notes For The Next Run" section still came in at ~7.5 KB against the 6 KB cap and said so
in the section, as the twenty-fifth trim established; it named the two things that should be cut next
(the pre-12-04 Daily-Diff unspent-item lines, unused for five days) rather than leaving the overrun
unexplained. The root `README.md` is now ~66 KB and still growing one index row a day, as the
twenty-fourth trim warned; nothing there has been cut since.

**The twenty-seventh trim (2026-12-10, the lesson 23 run) kept `TRACK.md` essentially flat while
adding a note: 45,118 → 47,514 bytes**, and for the first time since the cap was written the "Notes
For The Next Run" section came in **UNDER** it, at ~5.6 KB. Three things paid for that, and all
three were items earlier trims had named and deferred: **the pre-12-04 Daily-Diff unspent-item
ledger was finally deleted** (the twenty-sixth trim named it and no run had used it in five days),
the gift/debt list went from five bullets to three, and the `source-pin` block again absorbed the
run's provenance news instead of letting it sit in the notes. The one thing that grew is the
`source-pin` block itself, because lesson 23 **replaced** a rule rather than confirming one — which
is the same pattern as the twenty-sixth trim in reverse: **a block grows while a rule is being
corrected and shrinks once the correction is a method rather than an exception.** The method is
worth copying wherever a large file must be compared across two refs: fetch it at the older ref,
let the oversized result persist to disk, strip the `[Resource from github at ...] ` prefix, hash
it against the tag's directory listing, and `diff -u`. Three calls replaced three arguments. The
root `README.md` is now ~70 KB and still growing one index row a day; **it is the next thing that
should be cut, and no trim has touched it yet.**

**The twenty-eighth (2026-12-11, lesson 24) and twenty-ninth (2026-12-12, lesson 25) trims both grew
the file, and the reason is the same both times and worth naming: the `source-pin` block is where a
track's provenance debt accumulates.** The twenty-eighth rotated lesson 22 out and took `TRACK.md`
47,514 → 52,082 bytes; the twenty-ninth rotated lesson 23 out and took it 52,082 → 56,653. In both
cases the rotation freed ~60 lines, the new AS TAUGHT note cost 7 KB, and the pin absorbed a further
1.5–3 KB of cross-tag line-mapping fact. The lesson 25 run did cut "Notes For The Next Run" from
7.1 KB back to 6.1 KB, and it did collapse the sixteen-instance missing-counter roll-call to a single
line pointing here — both things earlier trims had asked for — and the file still grew. **So the
honest state of the policy is that rotation plus a 6 KB cap no longer holds a 56 KB file flat, and
the next real lever is the AS TAUGHT note's "WHAT LESSON NN OWNS" paragraph**, which is now the
largest single block in each note and is, by construction, an index into a permanent document that
the entry itself already carries. Lesson 25's note says so about its own.

## Procedure for the next trim

When `TRACK.md`'s note block holds more than **two** lessons' notes (it was three until
2026-12-06 — see the twenty-third trim above):

1. Note the current `TRACK.md` blob SHA and the current commit SHA **before** editing.
2. Remove the oldest notes from `TRACK.md`, keeping the **two** most recent.
3. Add a row here with the lesson range, that commit, and that blob SHA.
4. Keep your own new note under ~6 KB, and put anything you learned about the container, the tools
   or a measurement trap in `tracks/postgresql-run-playbook.md` instead of in the note.

Never delete a note without adding its row here first.

**When a track ends and a new one begins**, the outgoing track's last three notes are the ones most
worth keeping readable: they carry the handoffs that the capstone has to close. Archive them as a
single range row — done for SQLite lessons 31–33 on 2026-10-19 — on the run that replaces the
syllabus, rather than trimming them one at a time into a syllabus they no longer describe. Note
that this row is also the only pointer to the outgoing track's full syllabus text, so the
**Completed Subjects** entry in `TRACK.md` must name it.

**Label rows by track once more than one track has been archived.** SQLite rows are bare numbers
for historical reasons; every PostgreSQL row is prefixed `PG`, because "lesson 01" is now ambiguous
on its own. A future third track should do the same.

**A note's claims are not automatically true later.** Lesson 04's handover asserted
`HEAP_FSM_CREATION_THRESHOLD = 4` and `FSM_LOCAL_MAP` with specific behaviour; lesson 05 found that
neither identifier exists in any branch — the patch that introduced them was reverted in 2019 and
never re-landed — and said so in the lesson. Lesson 07 did the same thing to a *measurement*:
lesson 06's "59 heap fetches after one cold update" turned out not to be a constant but
`rows-on-the-dirtied-block + 1`, and reproduced as **58** on a table one row per page narrower. So treat
an archived or live note as *what that run believed*, not as established fact: it is working memory,
and one header fetch (or one re-measurement) is usually enough to check a specific claim before
building on it. When a later lesson overturns an earlier note, record the correction in the new note
**and** annotate the archived row, as the `PG 02`, `PG 03`, `PG 04`, `PG 05`, `PG 06`, `PG 08`,
`PG 09` and `PG 21` rows above now are. The `PG 08` annotation is the mildest kind and worth the
precedent: it
corrects a **count of patches**, not a claim about PostgreSQL, and the lesson it teaches is that an
environment fact can go stale inside a single upstream version. **The 2026-12-08 addition to that
same row is the strongest instance yet**: not the patch count but the *entire source package* went
stale and became unfetchable, which retires nothing about PostgreSQL and everything about how a run
proves what it read. **And lesson 22 (2026-12-09) showed that the staleness itself can be measured
rather than hedged:** two `list_commits` calls — one at each tag, on the one file's path — pinned the
difference between 16.15 and 16.16 to exactly two backpatched commits, and `get_commit` with
`detail: "full_patch"` located their hunks, which turned "the line numbers may be off by a few"
into "add exactly 1". A caveat you can quantify is not really a caveat.
**The `PG 21` annotation is the newest kind and the most instructive: a correction of a rule's
SCOPE rather than its content.** "Add exactly 1" was correct, measured, and derived from real
hunks — and still wrong the moment it was applied 6,000 lines away from where it was derived,
because the offset accumulates. Lesson 23 (2026-12-10) found this by diffing the two tags directly
rather than reasoning from commits. **When a note states a numeric rule, record the region it was
derived over, not just the number.**

**The `PG 09` annotation is a different and more valuable kind: a superseded *method*.** Lesson 09's
"no debug symbols, so find another way" and lesson 08's per-file patch check were both correct and
both have since been improved on — a static `LOCKMODE` table turns out to be readable out of
`pg_locks`, and byte identity against upstream is provable from a directory listing's blob SHAs. A
note that records *how* a run got its evidence is therefore worth more over time than one that only
records what the evidence was, because the method generalises to lessons the note's author never
saw. Prefer writing down the instrument.

**Lesson 15 (2026-12-02) added the two cases the blob-SHA method did not cover, and both belong
here rather than in a lesson note.** First, a file that Debian *does* patch is not lost: if the
patch's only hunk for that file is line-count preserving and sits past the region being cited, the
cited line numbers are still provably identical upstream, and the hunk header is the proof. That is
how `bufmgr.c` — 2 bytes divergent — was read and cited. Second, when a directory listing is not
convincing enough or the file is too large to argue about, fetch the whole upstream file and hash
the bytes you received: it proves equality outright *and* lets each cited line number be checked
against the upstream text itself. That is how `numeric.c` (302,599 bytes) was handled. Between
them, the directory-listing check, the hunk argument and the whole-file fetch cover every file the
track is likely to need, in increasing order of cost.

**Lesson 20 (2026-12-07) added the third case, and it is the one that needs no argument at all.**
When a file turns out to be Debian-patched and the fact you want from it is a *default value*
rather than a line of code — as with `guc_tables.c`'s `max_pred_locks_*` entries — do not argue
about hunks and do not cite an upstream permalink. Read the local tree, say in the Sources table
that you did, and confirm the value from the **running server**: `pg_settings` with
`source = 'default'` is stronger evidence about what the build actually does than the C is.

**Lesson 21 (2026-12-08) added the fourth, which the other three had all assumed away: the source
tree and the running binary may be different releases.** When the pinned source package leaves the
archive, re-pin to what is fetchable and then compare each cited file against **both** upstream
tags from one directory listing each. A file whose blob is equal at both tags has line numbers valid
for the binary and needs no caveat; a file that differs gets one, and `list_commits` with the file's
path and the newer tag names the responsible commits in a single call — far cheaper than fetching
and diffing two large files.  Say in the entry which files carry the caveat and which do not.

**Lesson 23 (2026-12-10) added the fifth, and it supersedes the second half of the fourth: for a
file that DOES differ across the tags, fetch it at the older tag and diff it.** The call will
refuse to return a 300 KB file inline and will save it to a local path instead — that is the fast
path, not a failure. Take element 0, strip the prefix, **hash it against the tag listing's blob
SHA**, and `diff -u` against the local tree. Three files cost three calls and produced a hunk list,
which is strictly better than a commit-by-commit argument: it is exhaustive, it needs no reasoning
about backpatch order, and the line map falls out of the `@@` headers mechanically. Lesson 21's
`list_commits` method is still the right tool for learning *why* a file changed; this one is the
right tool for learning *where*.

**Lesson 26 (2026-12-13) found the sixth, and it is the cheapest of the lot: run `list_commits` on
a differing file's path at BOTH tags before you diff anything.** Two calls pinned the set of commits
separating 16.15 from 16.16 for `walsender.c` to exactly two, and one of them was `2ac618d7`, "Fix
lost wakeups in physical WAL senders" — a live bug present in the binary this log measures on, which
became the most interesting paragraph in lesson 26. The band table still has to be built by diff
(lesson 26 built three, nineteen spot checks, all landing), but **the commit list tells you whether
the drift is incidental or whether the release you are running behaves differently**, and that is a
different question from "where did the lines move".

**Lesson 24 (2026-12-11) closed the fifth by running it to completion, and the result is that the
fifth method should always be preferred over an offset rule.** Lesson 22 had inferred "add exactly 1
to every `xlog.c` line" from a two-commit argument, and lesson 23 found that rule locally true and
globally wrong. Lesson 24 recovered `xlog.c` at REL_16_15 (blob `d9a2ce5e`, 298,002 bytes, verified)
and took the whole `@@` header list, which is **ten hunks** and yields offset *bands*, not an
offset: **+0** below 16.16 line 628, then **+1**, **+2** from 2460, **+3** from 2494, **+4** from
2871, **+6** from 5350, **−1 back to +5** from 5404, **+6** from 5833, **+7** from 7338, **+8** from
8131. Note the non-monotonicity at 5404 — a hunk that *adds* a line reverses the drift, which no
"add N" rule can express and which is exactly how lesson 22's rule went wrong. The whole of
`CreateCheckPoint` and `CheckPointGuts` sits in the **+6** band. Seven spot-checks of the computed
map against the recovered file landed on the expected line. **Build the band table once per file,
print it in the entry, and spot-check it; never carry an offset forward from a previous lesson.**

## What this file is not

It is not the record of what was taught. **The lesson documents are**, and they are indexed in the
root [`README.md`](README.md). These notes are working memory between runs: a fresh session reads
them to avoid re-teaching something or contradicting an earlier day. If you want to know what
lesson 19 covered, read lesson 19; read its note only if you need to know what lesson 19 decided
*not* to cover and why.
