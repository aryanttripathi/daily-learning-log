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
than gamble.**

**What an archive row is for.** `TRACK.md` keeps the handover notes for the two most recent lessons
only. Older notes are never deleted — they stay verbatim in `TRACK.md`'s own git history — and a row
here names the exact commit, blob and line range to read one back. The note-block policy is
explicit that a note may not be dropped without its archive row being added first.

## Rows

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
which is the fast path rather than a failure.
