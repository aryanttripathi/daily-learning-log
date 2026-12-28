# RocksDB Track — Contribution Candidate Register

**Opened 2026-12-28 by the lesson 05 run**, under the policy this track has carried since lesson 01:
a register starts once there are **three** candidates, and **no entry is made without first searching
for an existing upstream assertion, comment or issue.** The search is recorded beside each entry, and
"the search returned nothing" is recorded as weak evidence, not as proof of novelty.

**Numbering is permanent and never reused.** `C<n>` is a candidate — something that could become a
patch or an issue. `Q<n>` is an **open question** — something a run noticed and could not settle;
a question is promoted to a candidate only when a run settles it.

**Nothing here is submitted.** Posting to `github.com/meta/rocksdb` as Aryant is a human action and
an unattended run must not take it. This file is the queue, not the outbox — the same rule the
PostgreSQL track's 23-entry register ended on.

**Search endpoint, learned the hard way (trap 92).** `mcp__github__get_file_contents` works against
`facebook/rocksdb`. `mcp__github__search_issues` and `search_pull_requests` return **HTTP 422** for
that owner and must be given `repo:meta/rocksdb`.

---

## C1 — `kValueTypeForSeek` changed value between shipped releases and nothing records it in the file

**From lesson 01 (2026-12-24).** `kValueTypeForSeek` is `kTypeWideColumnEntity` (`0x16`) at `v8.9.1`
and `kTypeValuePreferredSeqno` (`0x18`) at the pin. It is the type byte stamped into a *shortened
separator* by `FindShortestInternalKeySeparator` and `FindShortInternalKeySuccessor`
(`index_builder.cc` L81-L123, re-read this run), so its value is embedded in index blocks of every
SST written by a given release — in a file whose header records no such thing.

**Why it may matter.** `dbformat.h`'s own comment says the enum values are embedded in on-disk data
structures and must not change. `kValueTypeForSeek` is a *sentinel chosen from* that enum, and
changing which member it names changes the bytes written without changing any member's value, so the
comment's rule is technically satisfied while the written bytes differ between releases.

**Status: argued, not demonstrated.** No run has yet produced a case where a reader behaves
differently because of it — the sentinel only has to sort above every real type, which both values
do. **To settle it, construct a file with a key whose own type byte sits between `0x16` and `0x18`
and compare seek results across the two readers.** Until then this is a documentation candidate at
most. **Search:** not yet run for this entry specifically.

## C2 — A bad magic number is reported as an unsupported `format_version`

**From lesson 02 (2026-12-25).** Truncating one byte off a valid `format_version = 6` SST produces
`Corrupt or unsupported format_version: 1536`. The real fault is the magic number, but
`enforce_table_magic_number` defaults to 0, so the only gate reached is
`IsSupportedFormatVersionForRead`'s fall-through and the message names the wrong field.

**Why it matters.** This is the first error an operator sees on a truncated or misidentified SST,
and it sends them to look at `format_version` compatibility — a configuration question — when the
file is simply not an SST, or not intact. The fix is a message, not a behaviour change.

**Status: reproduced, specific, low risk.** `Footer::DecodeFrom` (`table/format.cc`, re-read this
run at L1-L180) already distinguishes the legacy magic and the extended magic; a third branch that
says "this does not look like a block-based SST" when the magic matches nothing known is a few
lines. **Search 2026-12-28:** `repo:meta/rocksdb is:open corrupt or unsupported format_version
error message misleading magic number` → **0 results**.

## C3 — `GetBlockCompressionType` is an unchecked one-byte overread in a release build

**From lesson 04 (2026-12-27).** `GetBlockCompressionType(contents)` asserts
`contents.has_trailer`, but `has_trailer` lives inside `#ifndef NDEBUG` (`format.h` L516-L520). In
a shipped build the assertion is gone **and so is the field**, so calling it on a trailerless block
reads `data[size]` — one byte past the block — with no diagnostic of any kind.

**Why it matters.** It is the only guard on that call, and it is compiled out of every build anyone
actually runs. The read is one byte, so it is unlikely to fault, which is precisely what makes it
the kind of thing that is never noticed.

**Status: read, not triggered.** No run has produced a caller that reaches it with a trailerless
block; `VerifyChecksumInBlocks` passes `maybe_compressed = false` and takes a different path
(lesson 04 §4). **To settle it, find a caller.** If none exists the candidate is a hardening patch
rather than a bug fix — still worth the issue, because the next caller added will not know.
**Search 2026-12-28:** `repo:meta/rocksdb is:open block trailer compression type assertion
overread release build` → **0 results**.

---

## Q1 — Can an index partition be empty? Two iterators spin because nobody knows

**From lesson 05 (2026-12-28).** `PartitionedIndexIterator::FindBlockForward`
(`partitioned_index_iterator.cc` L128-L144) is a `do { ... } while (!block_iter_.Valid())` whose own
comment reads: *"the while loop inherits from two-level-iterator. We don't know whether a block can
be empty so it can be replaced by an 'if'."* The inherited loop is
`TwoLevelIndexIterator::SkipEmptyDataBlocksForward` (`two_level_iterator.cc` L155-L169), and
`SkipEmptyDataBlocksBackward` is its mirror.

**What the write path suggests.** `PartitionedIndexBuilder::MaybeFlush`
(`index_builder.cc` L247-L263) refuses to cut when `sub_index_builder_->index_block_builder_` is
empty, and `Finish` (L327-L337) pops a trailing empty partition before counting. So on the face of
it an empty leaf partition cannot be produced by this writer.

**Why it is a question and not a candidate.** "This writer cannot produce one" is not "no file
contains one": SSTs are written by other releases and, in principle, by other tools. Turning the
loops into `if`s is only safe if a malformed file with an empty partition is *rejected* rather than
silently iterated — and lesson 05 §7.2 showed that 8.9.1 happily accepts a block its own reader
cannot seek. **Settle it by construction**: build an SST whose partitioned index contains an empty
leaf, by any means including hand-editing and re-stamping the checksums (trap R8), and see what the
pin does with it. If it is rejected at `Block::Block`, the `while` is provably an `if` and that is a
small, verifiable patch. If it is accepted, the loop is load-bearing and the comment should say so.

**Search 2026-12-28:** `repo:meta/rocksdb is:open partitioned index two level index block
interpolation search` → **0 results**. (Broad on purpose; a narrower query for the loop itself
found nothing either.)

---

## Explicitly NOT candidates

Recorded so that no future run re-opens them:

- **The `FIXME?` on index and filter partition checksum coverage**
  (`block_based_table_reader.cc` L3256, lesson 04). Acknowledged upstream in the source.
- **`ScanForUniformity` as a per-data-block cost** (lesson 03). It returns on its first line for
  data blocks, because `block_based_table_builder.cc` L1574 passes `-1.0`. One grep killed it.
- **The `DataBlockFooter` bit-30 overflow** (lesson 05 §7.2). Documented in
  `data_block_footer.h`'s own forward-compatibility note *and* fixed at the pin, which now rejects
  the bit outright and validates every restart offset. It is a **method**, recorded in the run
  playbook as (R12), not a finding.
- **"A clean scan plus a clean `VerifyChecksum()` is not a soundness check."** True, demonstrated
  twice, and not a defect — it is what those two operations are specified to do.
