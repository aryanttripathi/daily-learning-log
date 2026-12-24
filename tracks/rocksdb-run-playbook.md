# RocksDB Track — Run Playbook

**Started 2026-12-24 by the lesson 01 run, the first run of this track to measure anything.**

**Scope, and the division of labour with the PostgreSQL volumes.** This file holds traps that are
about **RocksDB** — its tools, its options, its on-disk artefacts. Traps about **the container, the
push ceilings, the GitHub tools and the Daily Diff procedure** continue to go into
[`postgresql-run-playbook-3.md`](postgresql-run-playbook-3.md) so the global numbering stays
continuous and nothing is duplicated. Those three volumes are **not retired** and are still read
every run; roughly a third of their content was never about PostgreSQL.

**Numbering here is local and prefixed `R`**, precisely so it cannot be confused with the global
trap numbers. Never renumber.

**Contract for every run:** read this file before the first measurement, and update it in the same
push when you learn something about RocksDB's tooling.

## (R1) ROCKSDB DOES NOT NEED TO BE BUILT FROM SOURCE FOR FORMAT WORK. THE DISTRO PACKAGES ARE ENOUGH, AND THEY TAKE 30 SECONDS.

`TRACK.md`'s opening `source-pin` note said "expect to build from source". **That was a guess and it
was wrong-footed.** The Ubuntu 24.04 archive is inside the network allowlist (as trap (81) already
established for PostgreSQL) and carries both packages:

```bash
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq rocksdb-tools librocksdb-dev
ldb --version                       # ldb from RocksDB 8.9.1
dpkg-query -W rocksdb-tools librocksdb-dev
#   rocksdb-tools    8.9.1-2
#   librocksdb-dev   8.9.1-2
which sst_dump ldb                  # /usr/bin/sst_dump  /usr/bin/ldb
ls /usr/include/rocksdb/db.h        # the header check
```

Both from `http://archive.ubuntu.com/ubuntu noble/universe amd64`. **Elapsed: under 30 s for the
pair.** A one-file program links with a bare `-lrocksdb`:

```bash
g++ -O0 -g ik.cc -o ik -lrocksdb && ./ik
```

No CMake, no 10-minute build, no `make static_lib`. **Reach for a source build only when a lesson
needs a symbol or an option that 8.9.1 does not have**, and say so explicitly when you do.

**The version gap is the price, and it is paid by stating it, not by hiding it.** The working
pattern, established by lesson 01 and to be repeated: a **§0 provenance table** at the top of the
entry naming (a) the pinned upstream commit for source claims and (b) the exact distro package
version for measured claims, plus one sentence saying what bridges the two. For lesson 01 the bridge
was `db/dbformat.h`'s own comment — *"DO NOT CHANGE THESE ENUM VALUES: they are embedded in the
on-disk data structures"* — plus a dump that independently reproduced three of those values out of
an 8.9.1-written SST. **That is evidence. "It's probably the same" is not.**

**Where the gap is known to bite:** `kValueTypeForSeek` is `kTypeWideColumnEntity` (`0x16`) at
`v8.9.1` and `kTypeValuePreferredSeqno` (`0x18`) at the pin. Any experiment that depends on the
numeric value of the seek sentinel's type byte must be run against the pin or not claimed.

## (R2) A FLUSH IS A COMPACTION. WITHOUT A HELD SNAPSHOT, OLDER VERSIONS NEVER REACH THE SST.

This is the RocksDB equivalent of trap (79) — an experiment that measures nothing and reports
success.

```cpp
db->Put(WriteOptions(), "alpha", "v1");   // seq 1
db->Put(WriteOptions(), "alpha", "v2");   // seq 2
db->Put(WriteOptions(), "alpha", "v3");   // seq 6
FlushOptions fo; fo.wait = true; db->Flush(fo);
```

```
$ sst_dump --file=db/000009.sst --command=scan
'alpha' seq:6, type:1 => v3
```

**One entry.** Seq 1 and seq 2 are gone: with no snapshot pinning them, a newer `kTypeValue` for the
same user key makes the older ones unreachable, and the flush's compaction iterator drops them on the
way out of the memtable. A run that was trying to show version ordering would dump a single row,
conclude the memtable only holds one version per key, and be wrong about the mechanism it was
measuring.

**The fix is one call between writes:**

```cpp
db->Put(WriteOptions(), "k", "v1");
const Snapshot* s1 = db->GetSnapshot();   // pins seq 1
db->Put(WriteOptions(), "k", "v2");
const Snapshot* s2 = db->GetSnapshot();   // pins seq 2
db->Put(WriteOptions(), "k", "v3");
// flush -> three entries, seq 3 / 2 / 1, in that order
```

**Rule: any byte-level experiment on version ordering either holds snapshots, or states in the entry
that it is measuring post-collapse output.** Also set `o.disable_auto_compactions = true`, or a
background compaction can rewrite the file between the flush and the dump — and a bottommost
compaction will additionally **zero the sequence numbers** of surviving entries, which destroys the
very field you are looking at. For the same reason, **do not use `ldb ... compact` to "force a
flush"**: it runs a full-range manual compaction to the bottom level. Use `DB::Flush()` from a
program.

## (R3) SNAPPY IS ON BY DEFAULT AND MAKES THE DATA BLOCK UNREADABLE TO `od`. SET `kNoCompression` FOR ANY BYTE-LEVEL WORK.

Two blocks from the same run, both with default options:

| Experiment | block content | stored as | first bytes |
|---|---|---|---|
| A — three distinct keys, 60-byte block | low redundancy | **uncompressed**, compression byte `0x00` | `00 0d 02 61 6c 70 68 61 …` — readable |
| B — three versions of one key, 46-byte block | high redundancy | **Snappy** | `2e 18 00 09 02 6b 01 03 …` — a varint length then a Snappy stream |

`sst_dump --command=scan` output is **identical** either way, and `--command=raw` prints only the
*user-key* hex, never the trailer. So a run can decode the `scan` output happily and never notice
that the bytes it also dumped are a compressed stream it has misread. The `--show_properties` line
`SST file compression algo:` is the tell, and it says `Snappy` in both cases — it reports the
*configured* algorithm, not what the block actually got.

**Set it explicitly:**

```cpp
o.compression = kNoCompression;   // then od shows the real block
```

With that, Experiment B's block decodes cleanly and shows the shared-prefix byte `02` absorbing the
type byte. **Confirm `SST file compression algo: NoCompression` in `--show_properties` before
trusting a single hex offset.**

**Corollary on tooling:** `xxd` is **not** installed in this container. `od -A d -t x1z -v <file>`
gives decimal offsets, hex bytes and an ASCII gutter, which is what every byte table in the RocksDB
entries is built from. `--command=raw` writes `<file>_dump.txt` **next to the SST**, not to the
working directory.

## (R4) A WRITE THAT IS REJECTED CONSUMES NO SEQUENCE NUMBER. `Merge` WITHOUT A MERGE OPERATOR IS REJECTED.

Seven write calls, `GetLatestSequenceNumber()` returns **6**:

```cpp
db->Put(...,"alpha","v1");       // seq 1
db->Put(...,"alpha","v2");       // seq 2
db->Put(...,"bravo","w1");       // seq 3
db->Delete(...,"bravo");         // seq 4
db->SingleDelete(...,"charlie"); // seq 5
db->Merge(...,"delta","m1");     // REJECTED - no merge operator configured
db->Put(...,"alpha","v3");       // seq 6
```

Two things to take from it. **Sequence numbers are allocated to accepted writes**, so a run that
counts its own `Put` calls and asserts the resulting seqnos will be off by the number of rejected
ones — and `Merge` returns its error through the ignored `Status`, so nothing in the output says a
write vanished. **Always print `GetLatestSequenceNumber()` after the writes and before the flush**,
and check it against the number of writes you expect to have landed.

To make `Merge` land, configure an operator:

```cpp
#include <rocksdb/merge_operator.h>
#include <rocksdb/utilities/options_util.h>
o.merge_operator = MergeOperators::CreateStringAppendOperator();
```

Also observed and worth knowing: **a `SingleDelete` for a key that was never written is accepted and
persisted.** Experiment A's SST contains `'charlie' seq:5, type:7` with no corresponding value
anywhere. Nothing checks that a tombstone has anything to delete.

## Standing notes added 2026-12-24 (lesson 01 run)

- **`facebook/rocksdb` is the owner that works.** Every `get_file_contents` call this run succeeded
  against `facebook/rocksdb`, both with `sha` pinned to `3f56cbf4` and with
  `ref: refs/tags/v8.9.1` (which resolved to `66594754…`). The previous run's note about a
  `get_latest_release` `html_url` pointing at `meta/rocksdb` remains unexercised: **`meta` has never
  been needed and should only be tried if a `facebook` call actually 404s.**
- **Reading a tag by `ref` works and returns the resolved commit in the resource URI.** Asking for
  `ref: refs/tags/v8.9.1` returned
  `repo://facebook/rocksdb/sha/6659475422306eaa455b08501ef349ca45bed1b5/contents/db/dbformat.cc` —
  so the resolved SHA for a permalink comes back free, with no `get_tag` call. That is the cheap way
  to do a two-version comparison.
- **`db/dbformat.h` is 1,373 lines / 52,456 bytes at the pin and is worth saving to a file rather
  than reading inline.** Fetched with the result-to-file option it costs almost no context and
  `grep -n` over it gives exact line numbers for permalinks directly. **The saved file's line
  numbers match the real file's**, because the `[Resource from github …]` prefix is prepended to
  line 1 rather than occupying a line of its own — but the tool appends a JSON duplicate of the whole
  file after the last content line, so always `head -n <content lines>` or anchor your `sed` ranges
  before the line that starts with `{"content":`.
- **Sizes pushed successfully this run:** entry **42,218 bytes**, `daily-diff.md` **16,277**,
  `TRACK.md` **~23.4 KB**, this file **~9 KB**, `postgresql-run-playbook-3.md` **~21 KB**, and the
  root `README.md` **~54.7 KB inline**. Six files, all under the 64 KB cap (trap 83), none needing a
  trim.
