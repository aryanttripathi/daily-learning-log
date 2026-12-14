# PostgreSQL Track — Run Playbook

Operational knowledge for running a lesson of the **PostgreSQL Internals** track in this container:
the pre-installed cluster, how source provenance is proved, how to recover a file too large for one
tool call, how `WebFetch` behaves, the Mermaid rules that have been verified, and the cumulative
list of measurement traps.

**Created 2026-12-06 by the lesson 19 run**, lifted verbatim out of `TRACK.md`'s "Notes For The Next
Run" section, which had reached 214 lines because it was carrying all of this. None of it is
syllabus state. [`TRACK.md`](../TRACK.md) keeps what the next lesson needs to know about the
*subject*; this file keeps what it needs to know about the *machine*.

**Contract for every run:** read this file before the first measurement, and **update it in the same
push** when you learn something new about the container, the tools, or a trap. A trap that bites
twice is a bug in this file. Numbering is append-only — never renumber a trap, because the AS TAUGHT
notes and the archived blobs cite them by number.
