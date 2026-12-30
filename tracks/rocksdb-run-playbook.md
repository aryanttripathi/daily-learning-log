# RocksDB Track — Run Playbook

**Started 2026-12-24 by the lesson 01 run, the first run of this track to measure anything.**
**Traps R5-R7 and the second standing-notes block added 2026-12-25 by the lesson 02 run.**
**Trap R8 and the third standing-notes block added 2026-12-26 by the lesson 03 run.**
**Traps R14-R15 and the sixth standing-notes block added 2026-12-29 by the lesson 06 run.**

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

## (R5) 8.9.1 CAN WRITE `format_version` 6, AND fv6 / fv7 / fv8 SHARE ONE 53-BYTE FOOTER LAYOUT. SET IT EXPLICITLY, EVERY TIME.

Trap (R1) settled *which* artefacts to use. This settles *which options to set on them*, and it is the
single most valuable thing the lesson 02 run learned about measuring this engine.

| | 8.9.1 (`/usr/include/rocksdb/table.h` L521) | pin `3f56cbf4` (`include/rocksdb/table.h` L819-L824) |
|---|---|---|
| default `format_version` | **5** | **7** |
| maximum | **6** | **8** (`kLatestSupportedFormatVersion`) |

**`format_version` 5 and 6 are different footer layouts, not a minor variation.** At fv ≤ 5 part 2 of
the footer is two varint `BlockHandle`s plus ignored zero padding; at fv ≥ 6 it is a checksummed record
(extended magic, footer checksum, `base_context_checksum`, metaindex size, 16 reserved bytes,
8 feature-flag bytes). fv7 adds nothing to the footer and fv8 only re-interprets one 4-byte field, so:

> **An 8.9.1 `format_version = 6` artefact is a faithful stand-in for a pinned `format_version = 7`
> one.** That bridge covers the whole of Part I. It does **not** cover fv8-only behaviour (the
> metaindex gap, the 64 KB metaindex cap, `optimize_key_common_prefix`, the value-delta escape),
> which 8.9.1 cannot write and which must be labelled a code read or measured from a source build.

```cpp
BlockBasedTableOptions t;
t.format_version = 6;               // NEVER leave this at the default for a format experiment
t.checksum = kCRC32c;
t.filter_policy.reset(NewBloomFilterPolicy(10, false));
o.compression = kNoCompression;     // trap R3
o.disable_auto_compactions = true;  // trap R2
o.table_factory.reset(NewBlockBasedTableFactory(t));
```

**Always write the same fixture at two versions and diff them.** Two fv6 files from identical input
differ in exactly footer bytes 5-12 (the footer checksum and the per-file random
`base_context_checksum`); two fv5 files from identical input have **byte-identical footers** even
though the files themselves differ inside the properties block. That one `cmp` is a complete
demonstration of what fv6 bought and costs nothing to run.

## (R6) `sst_dump` WILL NOT SHOW YOU THE FOOTER. DECODE IT BY HAND, AND USE `--command=none`.

There is no `sst_dump` command that prints `Footer::ToString()`. `--show_properties` prints the table
properties and the unique ID and stops; `--command=raw` prints user-key hex (trap R3 already noted it
writes `<file>_dump.txt` next to the SST). So the footer is reached only by arithmetic:

```bash
f=db_fv6/000009.sst; sz=$(stat -c%s $f)
od -A d -t x1z -v -j $((sz-53)) $f      # 53 = Footer::kNewVersionsEncodedLength
```

Useful flags learned this run:

- **`--command=none`** with `--show_properties` prints properties without scanning — the right call
  when you only want the handles and sizes.
- **`--read_num=N`** bounds a `--command=scan`, which matters when the point of the scan is only to see
  whether the file opens at all.
- **`options.env is 0x…` is printed on stderr on every invocation** and is noise; filter it.
- Cross-checks that cost nothing: `index block size (user-key? …)` in the properties equals the footer's
  index-handle `size + 5`, and `filter block size` equals the metaindex `fullfilter.*` handle's size.

**Recognise these twelve bytes.** The last 8 bytes of every block-based SST are
`f7 cf f4 85 b7 41 e2 88` (`kBlockBasedTableMagicNumber` = `0x88e241b785f4cff7` =
9863518390377041911, the value lesson 01 saw in decimal), and the 4 before them are the
`format_version` as `uint32` LE. If those twelve bytes are not where you computed, you have the wrong
offset — not a corrupt file.

## (R7) VERIFY ROCKSDB'S CHECKSUM ARITHMETIC YOURSELF IN PYTHON, AND SELF-TEST THE CRC FIRST.

RocksDB's block and footer checksums are reproducible from scratch in ~15 lines, which turns "the
reader accepted it" into "I know what the bytes mean":

```python
# CRC-32C (Castagnoli, reflected, poly 0x82F63B78) -> table, then:
def mask(c):      return (((c >> 15) | ((c << 17) & 0xFFFFFFFF)) + 0xa282ead8) & 0xFFFFFFFF
def modifier(b,o): return 0 if b == 0 else (b ^ ((o & 0xFFFFFFFF) + (o >> 32))) & 0xFFFFFFFF
assert crc32c(b"123456789") == 0xE3069283      # DO THIS BEFORE TRUSTING ANYTHING
```

- **footer (fv ≥ 6):** `mask(crc32c(53 bytes with bytes +5..+8 zeroed)) + modifier(base, footer_offset)`
- **any block:** `mask(crc32c(payload || compression_byte)) + modifier(base, block_offset)`

Both were confirmed to the bit this run, against real 8.9.1 output. **The self-test matters**: a wrong
CRC table produces a plausible 32-bit number and no error. Two failure signatures worth memorising —
off by a rotate-and-add means you forgot `mask`; off by exactly `base ^ offset` means you forgot the
modifier.

**And one caution.** `sst_dump`'s *reported* `stored(context removed)` / `computed` pair did **not**
reproduce under this arithmetic for one deliberately-corrupted file, while reproducing exactly for the
uncorrupted one. See lesson 02 §5.6 — the verdict was trusted, the two printed numbers were not, and
the discrepancy is published as unexplained rather than smoothed over. **Do not quote those two
numbers as if they were understood.**

## Standing notes added 2026-12-25 (lesson 02 run)

- **Error strings are a diagnostic channel, not just failure text.** `block checksum mismatch:
  stored = …` versus `stored(context removed) = …` tells you which `format_version` regime the reader
  believes it is in, because `all_or_nothing` zeroes the modifier when `base_context_checksum` is 0.
- **A wrong magic number surfaces as an unsupported `format_version`.** `enforce_table_magic_number`
  defaults to 0, so the only gate is `IsSupportedFormatVersionForRead`'s fall-through. Truncating one
  byte off a valid fv6 SST reports `Corrupt or unsupported format_version: 1536`. Expect the message to
  name the version when the real problem is the magic — and note it is a **contribution candidate**.
- **The by-file read trick from lesson 01 held for four large files this run** (`format.h` 633 lines,
  `format.cc` 913, `block_based_table_builder.cc` 4,235, `include/rocksdb/table.h` 1,329). The JSON
  duplicate still follows the content, so `head -n $(($(grep -n '^{"content":' f | head -1 | cut -d: -f1)-1))`
  is the one-liner that trims it, and **the `[Resource from github …]` prefix must be stripped from
  line 1 before anything is pushed back**.
- **Sizes pushed successfully this run:** entry **52,415 bytes**, `daily-diff.md` **13,945**,
  `TRACK.md` **27,532**, this file **~16.3 KB**, `postgresql-run-playbook-3.md` **22,193**, root
  `README.md` **56,031 inline**. Six files, all under the 64 KB cap (trap 83), none needing a trim.


## (R8) 8.9.1 DOES NOT VALIDATE THE RESTART ARRAY. TO TEST BLOCK STRUCTURE, MUTATE A BYTE AND **RE-STAMP THE BLOCK CHECKSUM**.

Trap (R7) gave the checksum arithmetic. This is what to *do* with it: it is the only way to get a
reader past the CRC gate and into the structural code, which is where the interesting behaviour is.

```python
struct.pack_into("<I", d, rstart + 4*ridx, newval)      # mutate one fixed32 restart offset
p2 = bytes(d[0:payload_len])
new = (mask(crc32c(p2 + bytes([d[payload_len]]))) + modifier(base, block_offset)) & 0xFFFFFFFF
struct.pack_into("<I", d, payload_len + 1, new)         # the block trailer's 4 checksum bytes
```

`base` is the `base_context_checksum` at footer offset +9 (fv ≥ 6); `block_offset` is 0 for the data
block at the start of the file. **Confirm `SstFileReader::VerifyChecksum()` returns OK before drawing
any conclusion** — otherwise the experiment is testing the CRC, not the thing you mutated.

**What 8.9.1 then does, measured on three fixtures (lesson 03 §5.4):**

| Mutation | `VerifyChecksum` | Result |
|---|---|---|
| `restarts[k]` → past the block | OK | **SIGABRT** `Assertion 'limit - p >= 3' failed` in `DecodeEntry`, *only* for targets whose binary search probes index `k` |
| `restarts[k]` → duplicate of `restarts[k-1]` | OK | correct answers, **silently longer linear scans** |
| `restarts[0]` → non-zero | OK | `Corruption: bad entry in block` for the first interval only |

Three things to carry forward:

- **There is no restart-array validation in 8.9.1 at all** — no bounds check, no monotonicity check.
  The pin added a strictly-increasing + in-range loop in `Block::Block` (`block.cc` L1657-L1686). If a
  claim about restart-array robustness is made, say which side of that it is on.
- **The Ubuntu `librocksdb-dev` 8.9.1-2 is built with assertions LIVE.** That is why an out-of-bounds
  probe aborts instead of reading past the block, and it is a property of the *package*, not of 8.9.1:
  a release build would read OOB. Compiling your own TU with `-DNDEBUG` changes nothing, because the
  assert is inside the shared library. **Any "it aborts, therefore it is safe" reasoning is wrong.**
- **`sst_dump --command=scan` reported all keys on every corrupt fixture.** Forward iteration walks
  `NextEntryOffset()` and never indexes the restart array for position, so a full scan is blind to
  this entire class of damage. **A successful scan is not evidence that seeks are safe.**

**The technique generalises and is the most reusable thing lesson 03 produced: corrupt what the search
should NOT touch.** Transcribe the search, predict the probe set, break an offset outside it, and show
the same file is simultaneously correct and fatal depending only on the key asked for. That converts a
predicted probe set into a measurement, and it needs nothing but this recipe.

## Standing notes added 2026-12-26 (lesson 03 run)

- **Check which caller passes the flag before accusing a function of wasted work.** `ScanForUniformity`
  reads every restart key and looks like a per-block cost for an index-only feature — but
  `block_based_table_builder.cc` L1574 passes `-1.0 /* uniform_cv_threshold */` for the data block, and
  the function returns on its first line. One grep turned a contribution candidate into a non-finding.
  **The register still stands at two.**
- **8.9.1 records no restart interval anywhere in the SST.** `open(f,'rb').read().find(b'restart')`
  returns `-1`. At the pin it is the table property `rocksdb.data.block.restart.interval`
  (`table/table_properties.cc` L511-L514). So any decoder must *derive* the interval from the restart
  offsets, and `SeekToRestartPoint`'s `cur_entry_idx_ = index * block_restart_interval_ - 1` is why the
  reader has to be told it out of band (`create_context`, `block_based_table_builder.cc` L1609-L1610).
- **`SstFileReader` is the cheap seek oracle and needs no DB.** `r.Open(path)` → `VerifyChecksum()` →
  `NewIterator(ReadOptions())` → `Seek(user_key)`. Four lines, links with `-lrocksdb`, and it answers
  "what does the real reader return" for any fixture. Use it to check every hand-written decoder.
- **`kValueTypeForSeek`'s numeric value does not matter for a seek-target comparison.** It is `0x16` at
  8.9.1 and `0x18` at the pin (trap R1), but a `LookupKey` built with `kMaxSequenceNumber` is decided by
  the trailer comparison before the type byte is reached. Do not label such an experiment version-gated.
- **Sizes pushed successfully this run:** entry **60,723 bytes** (the largest yet; aim lower),
  `daily-diff.md` **14,491**, `TRACK.md` **28,938**, this file **21,184 bytes**,
  `postgresql-run-playbook-3.md` **26,503**, root `README.md` **58,195 inline**. Six files in **four
  separate push calls** — the 64 KB cap is per CALL, summed over the files in it (new trap 89) — all under
  the 64 KB cap (trap 83), none needing a trim.


## (R9) THE DEFAULT CHECKSUM IS `kXXH3`, AND IT DOES **NOT** HASH THE COMPRESSION BYTE. REPRODUCE ALL FOUR OR REPRODUCE NONE.

Trap (R7) gave the CRC32c arithmetic and said "verify it yourself". That was only a quarter of the job:
`BlockBasedTableOptions::checksum` defaults to **`kXXH3`** at the pin (`include/rocksdb/table.h` L376) and at
8.9.1 (`/usr/include/rocksdb/table.h` L257), so **the CRC32c recipe describes the case nobody actually
ships.** `ComputeBuiltinChecksum` (`format.cc` L718-L742) dispatches five genuinely different functions:

| `ChecksumType` | computed as | masked? | compression byte |
|---|---|---|---|
| `kNoChecksum = 0x0` | `0` | — | not read |
| `kCRC32c = 0x1` | `crc32c::Mask(crc32c::Value(data, len))` | **yes** | hashed |
| `kxxHash = 0x2` | `XXH32(data, len, 0)` | no | hashed |
| `kxxHash64 = 0x3` | `Lower32of64(XXH64(data, len, 0))` | no | hashed |
| `kXXH3 = 0x4` | `Lower32of64(XXH3_64bits(data, len-1)) ^ (data[len-1] * 0x6b9083d9)` | no | **not hashed** |

`len = block_size + 1`. Only CRC32c is masked; only XXH3 folds the last byte in arithmetically rather than
hashing it (`ModifyChecksumForLastByte`, `format.cc` L705-L715, chosen to avoid an XXH3 streaming state on
the read path). **`pip install --break-system-packages xxhash`** (4.1.0 installs in seconds, registry is
inside the allowlist) and then:

```python
def builtin(ctype, data):                 # data = payload || compression_byte
    if ctype == 1: return mask(crc32c(data))
    if ctype == 2: return xxhash.xxh32(data, seed=0).intdigest()
    if ctype == 3: return xxhash.xxh64(data, seed=0).intdigest() & 0xFFFFFFFF
    if ctype == 4:
        v = xxhash.xxh3_64(data[:-1]).intdigest() & 0xFFFFFFFF
        return (v ^ ((data[-1] & 0xFF) * 0x6b9083d9)) & 0xFFFFFFFF
    return 0                              # kNoChecksum
```

All four reproduced to the bit this run — the fv6 footer checksum **and** all 17 block trailers — on four
otherwise-identical 7,655-byte fixtures. **Write the fixture set once per lesson that touches a checksum,
one file per `t.checksum`, same input**: the four files have identical block layout, so any difference is
the algorithm. The XXH3 failure signature to memorise: hashing the **full** buffer instead of `len-1` gives a
plausible wrong 32-bit number and no error, exactly the (R7) trap in a new disguise.

**Cost, measured on four 105.9 MiB fixtures with `sst_dump --command=verify`, page cache warm, startup floor
0.006 s:** `kCRC32c` ≈ 1.1 GiB/s, `kxxHash` ≈ 3.3, `kxxHash64` ≈ 4.2, `kXXH3` ≈ 4.6. **CRC32c is ~4× the
default's cost here.** Caution: whether `crc32c::IsFastCrc32Supported()` engaged was not established (the
symbol is in `librocksdb.so.8.9.1` but was not called), so do not quote 1.1 GiB/s as CRC32C's ceiling.

**The trailer is self-delimiting, and that is a parser.** Since the equation has one solution for the payload
length, every block boundary in a file is recoverable with **no index**. Use an incremental CRC or it is
O(n²):

```python
while off < end:
    c = 0xFFFFFFFF; hits = []
    for s in range(0, min(end-off-5, 70000)+1):
        if s: c = _T[(c ^ d[off+s-1]) & 0xFF] ^ (c >> 8)      # extend over payload
        c2 = _T[(c ^ d[off+s]) & 0xFF] ^ (c >> 8)             # + compression byte
        comp = (mask(c2 ^ 0xFFFFFFFF) + modifier(base, off)) & 0xFFFFFFFF
        if s and struct.unpack_from("<I", d, off+s+1)[0] == comp: hits.append(s)
    assert len(hits) == 1
    out.append((off, hits[0])); off += hits[0] + 5
```

13 blocks in each small fixture and **235 in a 65,420-byte partitioned one**, zero ambiguity over ~300,000
trials, each walk terminating exactly on the metaindex offset the footer gives. **Reach for this whenever a
block type's encoding is not yet understood** — it found the index partitions' boundaries this run even
though the index block itself could not be decoded (delta-encoded values, item 05's problem).

**And `kNoChecksum` at fv ≥ 6 is not "no checking".** `builtin` returns 0, so the four bytes are
`modifier(base, offset)` alone — a **position tag**. Measured: a flipped payload byte reads clean and
`Seek` returns `...value-20000-...` where `-00000-` was written; re-stamping block 0's trailer as
`modifier(base, 486)` is caught with `stored(context removed) = 30, computed = 0, type = 0`, and
`30 == (base ^ 486) - base` exactly. Misplacement detected, corruption not.

## (R10) USE `SstFileWriter` FOR FORMAT FIXTURES AND A DB ONLY WHEN YOU NEED `Get`. `sst_dump --command=verify` EXISTS.

Lessons 01-03 built every fixture through `DB::Open` + `Put` + `Flush`, which drags in traps (R2) and (R4).
For pure format work **`SstFileWriter(EnvOptions(), options)` → `Open(path)` → `Put` → `Finish(&info)` is
strictly better**: no snapshots to hold, no compaction to disable, no sequence-number accounting, no DB
directory, and `ExternalSstFileInfo::file_size` comes back for free. All `BlockBasedTableOptions` apply
normally. Use a DB **only** when the experiment needs a point lookup, because `SstFileReader` has **no
`Get()`** — it exposes `Open`, `VerifyChecksum` and `NewIterator` only, and an iterator never consults the
filter.

Tooling learned this run, all of it cheap:

- **`sst_dump --command=verify`** is in the help text and really does read and checksum every data block —
  confirmed by flipping a byte at file offset 50,000,000 in a 105.9 MiB file and seeing it reported at
  `offset 49999467 size 3936`. It is the right stopwatch for a checksum benchmark.
- **`/usr/bin/time` IS NOT INSTALLED** in this container (`bash: /usr/bin/time: No such file or directory`,
  and the shell builtin `time` cannot be given `-f`). Use `s=$(date +%s.%N); cmd; e=$(date +%s.%N);
  echo "$e - $s" | bc`. Always subtract the `--command=identify` floor (~0.006 s).
- **`Options::statistics = CreateDBStatistics()` plus `getTickerCount(BLOCK_CHECKSUM_COMPUTE_COUNT)` is the
  cheapest coverage oracle there is.** Measured: open costs **3** computes on a flat file and **35** with 16
  filter + 16 index partitions (16+16+top-level filter+top-level index+properties = 35 exactly), each
  subsequent data-block read costs exactly **1**, and `ReadOptions::verify_checksums = false` suppresses the
  per-read computes but **not** the open-time ones, because open uses its own `ReadOptions`. Decomposing a
  ticker delta answers "what did this call actually touch" without reading the call.
- **`pip install --break-system-packages zstandard`** works and closes the compression loop: strip the
  leading varint from a `kZSTD` block payload, decompress the rest, and compare against the same fixture
  written with `kNoCompression`. It came back **byte-identical at 4040 bytes** this run.
- **A corrupt index or filter *partition* is caught at `Open`, not by `VerifyChecksum()`** — both
  `DB::OpenForReadOnly` and `SstFileReader::Open` prefetch and parse partitions. There is **no**
  `BlockBasedTableOptions` field that disables it (`prefetch_index_and_filter_in_cache` is a
  `TableFactory::NewTableReader` argument, 8.9.1 `table.h` L877), and setting
  `cache_index_and_filter_blocks = true` changes nothing. If a lesson needs to reach `VerifyChecksum()` with
  a partition unread, it must call `NewTableReader` directly. **Publish that as a limit rather than
  concluding the partitions are verified.**

## Standing notes added 2026-12-27 (lesson 04 run)

- **The trailer is not versioned.** `Footer::GetBlockTrailerSize()` is inferred from the **magic number**, not
  from `format_version` (`BlockTrailerSizeForMagicNumber`, `format.cc` L220-L226): 5 for block-based, 0 for
  plain/cuckoo. So the five bytes are identical fv2→fv8 and only the additive context modifier is version
  gated. **Trailer claims need no version hedge; decompression claims need a large one**, because the pin
  replaced `UncompressionInfo`/`UncompressionDict` with the `Decompressor` interface and 8.9.1 predates it.
- **`maybe_compressed` does not describe the bytes.** It steers `PrepareBufferForBlockFromFile`
  (`block_fetcher.cc` L154-L198) and nothing else. `VerifyChecksumInBlocks` passes `false` for it *and* for
  `do_uncompress` (`block_based_table_reader.cc` L3160-L3164), so every block in a verification pass takes the
  final `else` and gets a fresh heap allocation — the 5,000-byte stack buffer is unreachable from there,
  because reaching it needs `do_uncompress_ || allow_mmap_reads`. Do not reason about allocation from the
  option name.
- **Compression is per block, not per file, and `--show_properties` cannot tell you which.** Trap (R3) said
  the properties line reports the *configured* algorithm; the confirmation is that a Snappy file still
  contains `0x00` blocks. The only authority is the byte at `data[block_size]`.
- **Two leading bytes that look identical are not.** A ZSTD block payload begins `c8 1f` (varint 4040) that
  **RocksDB** wrote (`compress_format_version = 2`, the default `Decompressor::ExtractUncompressedSize`,
  `compression.cc` L402-L420); a Snappy block payload begins `c8 1f` that **Snappy** wrote, and RocksDB
  special-cases it (`compression.cc` L1505-L1539, *"1st exception"*; XPRESS is the 2nd). Never assume a
  leading varint is RocksDB's.
- **Sizes pushed successfully this run:** entry **49,752 bytes**, `daily-diff.md` **17,179**, `TRACK.md`
  **29,571**, this file **30,928 bytes**, `postgresql-run-playbook-3.md` **31,919**, root `README.md`
  **58,348 inline**. Six files in **four calls**, bin-packed root-README alone / entry alone /
  digest + `TRACK.md` / the two playbooks, all under the 64 KB per-call cap (traps 83, 89).


## (R11) THE INDEX BLOCK IS NOT DECODABLE WITH THE DATA-BLOCK PARSER. THREE FIELDS DIFFER AND ONE OF THEM IS ABSENT.

Added 2026-12-28 by the lesson 05 run. Lesson 04 tried to decode an index block with lesson 03's parser and
could not; this is why, and this is the parser that works.

Against a data block, an index block at `format_version >= 4`:

1. has **no `value_length` varint** (`block_builder.cc` L10-L36, NOTE1) — the value's length is
   self-describing, so a three-varint header becomes a two-varint header;
2. encodes the value as `varint(offset) ‖ varint(size)` when `shared == 0`, and as a **bare
   `varsigned64` size delta** when `shared > 0`, with the offset recomputed as
   `prev.off + prev.size + 5` and never stored (`format.cc` L103-L184);
3. usually stores **user keys, not internal keys** — check `rocksdb.index.key.is.user.key` in the
   properties block before trying to strip an 8-byte trailer that is not there.

```python
def parse_index_block(payload, restarts_off):
    out=[]; p=0; prev=b''; poff=psize=None
    while p < restarts_off:
        sh,p = getvarint64(payload,p); ns,p = getvarint64(payload,p)
        k = prev[:sh] + payload[p:p+ns]; p += ns
        if sh == 0:
            off,p = getvarint64(payload,p); size,p = getvarint64(payload,p)
        else:
            delta,p = getvarsigned64(payload,p)
            off = poff + psize + 5; size = psize + delta      # 5 == kBlockTrailerSize
        out.append((k, off, size)); prev = k; poff, psize = off, size
    return out
```

Add `varint(len) ‖ first_internal_key` at the end of each value for `kBinarySearchWithFirstKey` — and note
that the embedded first key **is** a full 17-byte internal key even when the separator is a bare user key.

**Three free cross-checks, all of which held this run and none of which depend on the parser being right:**
the entry count equals `rocksdb.num.data.blocks`; `payload_size + 5` equals `rocksdb.index.size`; and the
last entry's `off + size + 5` lands exactly on the filter block's offset from the metaindex. The decode was
also checked against lesson 04's blind trailer walk and matched on **23 of 23** blocks.

**`index_block_restart_interval` defaults to 1**, so on a default file *every* entry is a restart point and
the delta branch above never executes. **Set it to 8 to exercise the codec** (442 B → 158 B on a 23-entry
index) — and remember that it is 1 by default because `DecodeCurrentValue` (`block.cc` L831-L874) applies
each delta against **its own previous result**, so handles cannot be decoded out of order.

## (R12) USE 8.9.1 AS THE INSTRUMENT FOR THE PIN'S OWN FORWARD-COMPATIBILITY CLAIMS. IT IS LITERALLY THE OLDER READER THEY DESCRIBE.

Added 2026-12-28 by the lesson 05 run. This is the sharpest thing the version gap is good for, and it turns
the track's biggest weakness into a measurement.

The pin's source is full of sentences of the form "older readers will do X". `data_block_footer.h` has a
whole paragraph of them about the four flag bits packed above `num_restarts`. **8.9.1 is such a reader.**
Recipe: set one bit in a real block's 4-byte footer, re-stamp the block checksum (R8), open with 8.9.1.

| forged bit | predicted | measured on 8.9.1 |
|---|---|---|
| 28 `separated_kv` | "extremely large num_restarts, caught as corruption" | `Corruption: bad block contents` ✔ |
| 29 `is_uniform` | same | `Corruption: bad block contents` ✔ |
| 30 RESERVED | "overflow, corruption check silently ignored" | **worse**: `Open` OK, `VerifyChecksum` OK, full scan returns all keys, `sst_dump --command=verify` prints *"The file is ok"*, first `Seek()` **segfaults** |
| 31 hash index | (legitimate bit in 8.9.1) | `SIGABRT`, `Assertion 'num_buckets_ > 0'`, `data_block_hash_index.cc:80` |

Why bit 30 is different, and the arithmetic to redo for any similar field: 8.9.1 computes
`restart_offset = payload_size − (1 + num_restarts) × 4` in **32 bits**. For bit 30,
`(1 + 1073741847) × 4` wraps to 96 and hands back the genuinely correct offset, so the only sanity check
passes while `num_restarts_` stays at a billion. The first binary-search probe then reads ~2.1 GB past a
442-byte block.

**Two standing rules out of this.** (1) Whenever the pin comments on backward or forward compatibility,
check whether the distro package is the reader being described — if it is, the claim is testable in minutes.
(2) **Never report "the file verifies and scans, so the structure is sound."** That is now false in two
independent ways: a corrupt restart array (R8) and a corrupt block footer (here). Forward iteration walks
`NextEntryOffset()` and never indexes the restart array; checksums are valid by construction after a
re-stamp.

## (R13) `metadata_block_size` GOVERNS TWO STRUCTURES AT ONCE. ALWAYS RUN THE `partition_filters` CONTROL.

Added 2026-12-28 by the lesson 05 run.

In the default coupled mode the partitioned **filter** cannot cut its own partition. It calls
`partitioned_index_builder_->RequestPartitionCut()` and returns `ShouldCutFilterBlock()`
(`partitioned_filter_block.cc` L88-L105 — *"Currently only index builder is in charge of cutting a
partition. We keep requesting until it is granted."*). The index grants on its next `MaybeFlush`, because
`partition_cut_requested_` short-circuits the size policy (`index_builder.cc` L247-L263).

So **any measurement of partitioned-index geometry is confounded by the filter unless you control for it.**
Four fixtures, identical but for `partition_filters`, `metadata_block_size = 512`:

| keys | `partition_filters` | partitions | entries/partition | top-level |
|---|---|---|---|---|
| 400 | off | 1 | 23 | 24 B |
| 400 | **on** | 2 | 19, 4 | 43 B |
| 4,000 | off | 9 | 25 | 172 B |
| 4,000 | **on** | **12** | **20** | **243 B** |

At 400 keys the index is 442 B, under its own 512 B budget, so with filters unpartitioned the two-level
index degenerates to the flat one **byte for byte** — which is also the cheapest possible sanity check that
your partitioned fixture is doing anything at all. `decouple_partitioned_filters` does not exist in 8.9.1
(`grep` on `/usr/include/rocksdb/table.h`: no match), so only the coupled path is measurable here.

Left to itself the index cuts at the `FlushBlockBySizePolicy` boundary: the estimate after the next entry
exceeds `metadata_block_size` **and** the current size already exceeds
`metadata_block_size × (100 − block_size_deviation)/100`. At 512/10 that is 460, and the observed cut was
25 entries / ~499 B. Predict it before you measure it; if the prediction misses, something else requested
the cut.

## Standing notes added 2026-12-28 (lesson 05 run)

- **`SstFileWriter` does not make a partitioned index lazy.** `Open()` costs **59**
  `BLOCK_CHECKSUM_COMPUTE_COUNT` on a 57-partition file against **2** on the flat equivalent — a difference
  of exactly the partition count, because `CacheDependencies` reads every partition under
  `prefetch_all || pin_partition`, and `prefetch_all` is true for `SstFileReader` and for every L0 file
  (`block_based_table_reader.cc` L759-L760, L1999-L2002). **To measure the lazy path you need a real DB with
  files below L0.**
- **An index block's binary search lands exactly on the answer at the default restart interval**, because
  every entry is a restart point. Lesson 03's "corrupt what the search should not touch" technique is
  therefore sharper on index blocks than on data blocks: there is no linear-scan phase to blur the probe set.
- **A pure-Python blind block walk needs an incremental CRC or it is O(n²) and times out.** Keep the running
  crc32c *internal* state across candidate lengths and fold the compression byte in per candidate; 23 blocks
  over 21,581 bytes then costs 250,699 trials and **0.15 s** instead of minutes.
- **`python3 -I` drops the script's own directory from `sys.path`.** Helper modules you wrote yourself will
  not import. Either add an explicit `sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))` or do
  not use `-I` for your own scripts — `PYTHONPATH=.` does **not** help, because `-I` ignores it too.
- **`mmdc` validates a Mermaid block in seconds and is the right last step before a push.** A diagram that
  fails here fails silently on GitHub. Both of this run's diagrams were checked this way:

~~~bash
awk '/^```mermaid$/{f=1;next} /^```$/{f=0} f' README.md > d.mmd && mmdc -i d.mmd -o d.svg
~~~

- **Sizes pushed successfully this run:** entry **57,100 bytes** (over plan — see `TRACK.md`),
  `daily-diff.md` **12,851**, `TRACK.md` **30,777**, `tracks/rocksdb-registers.md` **7,814**,
  `postgresql-run-playbook-3.md` **33,751**, this file **~40 KB**, root `README.md` **60,487 inline**.
  **Seven files needed FIVE calls, not four** — the two playbooks no longer fit together (39.8 + 33.8 KB
  = 73.6 KB, over the cap). Bin-packing that worked: root-README alone / entry alone /
  digest + `TRACK.md` / registers + `postgresql-run-playbook-3.md` / this file alone. **Both playbook
  volumes are now large enough to need their own call each; assume that from here.**

## (R14) THE CHECKSUM CONTEXT MODIFIER IS `base ^ offset`. THE WHOLE TRAILER EQUATION, WRITTEN OUT ONCE.

Added 2026-12-29 by the lesson 06 run, which **re-derived it from scratch rather than trusting (R8)**, because
(R8) wrote `modifier(base, block_offset)` without saying what the function was and the lesson 05 note recorded
it in a form (`(base ^ off) - base`) that is easy to misread. Derivation: take any fv>=6 file, compute
`builtin(type, payload || compression_byte)` for each block, subtract it from the stored 4 bytes, and look at
what is left. Three blocks of one fixture, all three agreeing exactly:

| block | offset | builtin (CRC32c, masked) | stored | stored - builtin | `base ^ offset` |
|---|---|---|---|---|---|
| filter | 140,589 | 2,607,297,134 | 3,048,879,820 | 441,582,686 | **441,582,686** |
| index | 153,143 | 991,874,098 | 1,433,486,198 | 441,612,100 | **441,612,100** |
| properties | 153,916 | 3,684,537,155 | 4,126,149,522 | 441,612,367 | **441,612,367** |

(`base_context_checksum = 441,459,059`, footer offset +9.) So, for every block in a `format_version >= 6` file:

```python
stored == (builtin(checksum_type, payload + bytes([compression_byte]))
           + (base_context_checksum ^ (block_offset & 0xFFFFFFFF))) & 0xFFFFFFFF
```

with `builtin` as (R9) defines it for all five `ChecksumType` values. **Re-stamping is the same line solved for
`stored`.** Verify it on every block of an untouched fixture *before* forging anything; if it does not reproduce,
the experiment is testing your CRC and not the thing you changed. Lesson 06 used it to re-stamp four forged
filter trailers and to independently confirm all seven filter partitions of a partitioned fixture.

## (R15) ASKING FOR RIBBON AND FLUSHING GIVES YOU BLOOM. `bloom_before_level` DEFAULTS TO 0.

Added 2026-12-29 by the lesson 06 run, which lost a measurement to it.

`NewRibbonFilterPolicy(double bloom_equivalent_bits_per_key, int bloom_before_level = 0)`. Per
`/usr/include/rocksdb/filter_policy.h` L183-L185, `bloom_before_level = 0` means *"Generate Bloom filters only
for flushes under Level and Universal compaction styles"*, and *"memtable flushes are considered level -1"*.

The failure signature, which is what makes it findable: **two DBs built with different policies returned
byte-identical counters.**

```
db_bloom_10/000009.sst    filter len = 250048   marker = -1   num_probes = 6
db_ribbon_10/000009.sst   filter len = 250048   marker = -1   num_probes = 6
USEFUL = 990241, FULL_POSITIVE = 9759    # IDENTICAL for both, to the digit
```

**Nothing in the file records that Ribbon was requested.** Same marker, same length, same probes.

- **For a DB experiment, pass `bloom_before_level = -1` and say so in the entry.** With it: 176,176 B vs
  250,048 B for 200,000 keys (**-29.5 %**) at FP 0.9567 % vs 0.9759 % \u2014 Ribbon is smaller *and* slightly more
  accurate.
- **`SstFileWriter` has no level context, so external SST files DO get Ribbon.** That is why a fixture written
  with `SstFileWriter` shows marker `-2` while a flushed L0 file from the same options shows `-1`. If a lesson
  needs both, build both and say which is which.
- `bloom_before_level` is mutable through `SetOptions`, so it can change under a running DB.
- **General rule this is an instance of: when two configurations produce identical counters, that is a finding,
  not a confirmation.** Check the artefact before believing the number.

## Standing notes added 2026-12-29 (lesson 06 run)

- **`ApproximateNumEntries` is the inverse of `CalculateSpace` and both are exact for Bloom.** Forward:
  `((ceil(n*millibits/8000) + 63) & ~63) + 5` predicted every Bloom filter block this run, down to individual
  partitions. Inverse: `RoundDownUsableSpace(b) = ((b - 5) & ~63) + 5`, then `8000 * (that - 5) / millibits`.
  Use the forward form as an oracle \u2014 a filter block that is not the predicted size means something other than
  key count changed.
- **`BLOOM_FILTER_USEFUL` and `BLOOM_FILTER_FULL_POSITIVE` are the cheapest filter oracle there is**, in the
  same spirit as (R10)'s `BLOCK_CHECKSUM_COMPUTE_COUNT`. `USEFUL` counts "filter said no", `FULL_POSITIVE`
  counts "filter said maybe". Reset the statistics after writing and flushing, then query only absent keys, and
  `FULL_POSITIVE / queries` is the measured FP rate directly. A filter that has been turned into
  `AlwaysTrueFilter` shows `USEFUL = 0` and `FULL_POSITIVE = queries` \u2014 unmistakable.
- **`SstFileReader` has no `Get()` and iterators never consult the filter** ((R10)), so **any** FP-rate or
  false-negative measurement needs a real DB. Lesson 06 used `SstFileWriter` for byte layout and
  `DB::OpenForReadOnly` for behaviour, in the same run, on fixtures built from the same key set.
- **A forged `num_probes` is the sharpest "correct and fatal at once" result this track has produced.** Marker,
  sub-impl and the reserved u16 all fail open to `AlwaysTrueFilter`; `num_probes` 6 -> 12 passes the
  `[1, 30]` guard and makes 197,936 of 200,000 present keys return `NotFound` while `OpenForReadOnly`,
  `VerifyChecksum()`, `sst_dump --command=verify` ("The file is ok") and a 200,004-line `--command=scan` all
  pass. **Run the re-stamped-but-unmodified control first, always.**
- **Poisson noise is the limit on any FP measurement.** 1,000,000 queries against a 20-bits-per-key filter give
  ~179 positives, standard error ~13, so differences under ~15 % are not differences. At 10 bits/key the same
  query count gives ~9,700 positives and ~1 % precision. **Pick the query count from the expected FP rate, not
  from habit.**
- **`mmdc` validates a Mermaid block in seconds and is the right last step before a push** (carried from the
  lesson 05 notes and used again on all three of this run's diagrams):

~~~bash
awk '/^```mermaid$/{f=1;next} /^```$/{f=0} f' README.md > d.mmd && mmdc -i d.mmd -o d.svg
~~~

- **Sizes pushed successfully this run:** entry **55,639 bytes**, `daily-diff.md` **15,363**, `TRACK.md`
  **33,081**, this file **~46 KB**, root `README.md` **60,751 inline**. **Five files in FOUR calls**: entry
  alone / root README alone / digest + `TRACK.md` / this file alone. No register update was due, which is the
  only reason it fit in four.


## (R16) THE COVERAGE ORACLE IS WRONG BY ONE. `BLOCK_CHECKSUM_COMPUTE_COUNT` NEVER SEES THE PROPERTIES BLOCK.

Added 2026-12-30 by the lesson 07 run, and it **corrects (R10)**, which promoted this ticker as "the cheapest
coverage oracle there is" without establishing its denominator.

`RecordTick(ioptions_.stats, BLOCK_CHECKSUM_COMPUTE_COUNT)` exists in exactly **one** place in the codebase:
`BlockFetcher::CheckBlockChecksum` (`block_fetcher.cc` L65-L72, with `BLOCK_CHECKSUM_MISMATCH_COUNT` beside
it). The properties block does not go through `BlockFetcher`'s checksum path at all — `ReadTablePropertiesHelper`
(`meta_blocks.cc` L549-L645) deliberately sets `modified_ro.verify_checksums = false`, parses the block (because
the parse is what finds `global_seqno_value_offset`), and then calls the bare `VerifyBlockChecksum` itself. So:

> **Every table open performs one checksum verification that the counter does not record.**

Measured with `SstFileReader` on three fv6 / `kCRC32c` / 400-key fixtures:

| fixture | after `Open()` | decomposition |
|---|---|---|
| no filter, flat index | **2** | metaindex + index |
| Bloom, flat index | **3** | + filter |
| 1 index + 1 filter partition (`metadata_block_size = 512`) | **5** | + top-level index, top-level filter |

**This also settles the lesson 05 note's "expect 2 below L0" prediction and names which two.** It is
*metaindex + index*, not *index + properties*. The properties block **is** verified — corrupt one bit of
`rocksdb.num.entries` and the open fails with `block checksum mismatch … offset 16633 size 898` — it simply
contributes nothing to the ticker.

**How to use the oracle from now on.** Decompose the delta as before, then **add one for the properties block
before claiming the decomposition is complete.** If a count is one lower than your model predicts, check that
first; do not go looking for a block that was not read. Entered as candidate C4 in
`tracks/rocksdb-registers.md` (upstream search: 0 results).

## (R17) DECODE THE METAINDEX FIRST, NOT THE FOOTER'S SECOND HANDLE. AT fv >= 6 THERE ISN'T ONE.

Added 2026-12-30 by the lesson 07 run, which lost twenty minutes to exactly this.

Two separate mistakes compound here, and the first one disguises the second:

1. **The fv <= 5 footer is 53 bytes too, not 48.** `kVersion0EncodedLength = 48` applies only to
   `format_version == 0` (legacy magic). For **any** fv >= 1, including 5, it is
   `kNewVersionsEncodedLength = 1 + 40 + 4 + 8 = 53`, because of the leading checksum-type byte. Reading an
   fv5 footer at `size - 48` shifts every field by five and yields a *plausible* handle: the lesson 07 run
   decoded `(16545, 83)` as the metaindex when that is the **index** block, and only the self-delimiting
   trailer walk of (R9) — which reported `ambiguous at 17623`, exactly the real footer offset — exposed it.
   **The 53-byte footer is not a fv >= 6 feature. The fv >= 6 feature is what is inside part 2.**
2. **At fv >= 6 there is no index handle in the footer and no metaindex *offset* either.** Part 2 is
   extended magic `3e 00 7a 00`, footer checksum, `base_context_checksum`, metaindex **size** as a `uint32`,
   16 reserved bytes and 8 feature-flag bytes. The metaindex offset is `footer_offset - 5 - metaindex_size`,
   derived from the required adjacency (`assert(metaindex_size == 0 || metaindex_block_end == footer_offset)`,
   `format.cc` L377). The index handle is a **metaindex entry** keyed `rocksdb.index`. The predicate is
   `FormatVersionUsesIndexHandleInFooter(version) { return version < 6; }` (`format.h` L248-L251).

**The recipe, which works for every block-based SST at any fv >= 1:**

```python
off = len(d) - 53                      # ALWAYS 53 for fv >= 1
assert d[off+45:off+53] == bytes.fromhex('f7cff485b741e288')
fv = struct.unpack_from('<I', d, off+41)[0]
if fv <= 5:                            # part 2 = two varint handles, then zero padding
    mi_off, p = gv64(d, off+1); mi_size, p = gv64(d, p)
    ix_off, p = gv64(d, p);     ix_size, p = gv64(d, p)
else:                                  # part 2 = fixed-width record; metaindex SIZE only
    foot_cksum  = struct.unpack_from('<I', d, off+5)[0]
    base_ctx    = struct.unpack_from('<I', d, off+9)[0]
    mi_size, _  = gv64(d, off+13)      # uint32LE; varint read works for < 128 too, prefer Fixed32
    mi_off      = off - 5 - mi_size
    # ix_* comes from the metaindex entry 'rocksdb.index', NOT from here
```

**Then decode the metaindex with the lesson-03 data-block walk, not the lesson-05 index walk.** Meta blocks
use plain `shared / non_shared / value_len` triples; the delta-encoded value codec of (R11) applies to *index*
blocks only. Two free sanity checks: the metaindex's `num_restarts` equals its entry count (restart interval 1)
and the properties block's `num_restarts` is **1** whatever its entry count (restart interval `INT32_MAX`).
If either is false you are parsing the wrong bytes.

**And the cheapest cross-version experiment this track has:** write one fixture twice, changing only
`t.format_version` between 5 and 6. The files differ by **exactly 24 bytes** — the `rocksdb.index` metaindex
entry, 20 bytes of key/value plus one 4-byte restart — and that number reproduces three independent ways
(file size, metaindex size, entry arithmetic). One `cmp` and two `od`s demonstrate the whole change.

## Standing notes added 2026-12-30 (lesson 07 run)

- **`SstFileWriter` files have `db_id = "SST Writer"` and `orig_file_number = 1`, always.** Measured on four of
  them. So for an external SST the unique ID's entropy is entirely in `db_session_id` — and that is per
  *writer*, not per process: four `SstFileWriter`s in one process got four consecutive base-36 session values
  (`…TS4G`, `…TS4H`, `…TS4I`, `…TS4J`). Any experiment that wants two files with *related* identities should
  make them in one process and read the session IDs out rather than trying to control them.
- **The unique ID is reproducible in Python and worth reproducing.** `xxhash.xxh3_128_digest(data, seed=...)`
  returns 16 **canonical big-endian** bytes as `high64 ‖ low64` — splitting them the other way gives a
  plausible wrong ID with no error. `Hash2x64(db_id, seed=session_upper)` then `^ file_number` then
  `BijectiveHash2x64(ptr[1] + kHiOffsetForZero, ptr[0] + kLoOffsetForZero)`, written little-endian. Five of
  five matched `sst_dump --show_properties` on the first run. **Keep the script**; it turns any claim about
  identity into arithmetic.
- **A properties-block value can be forged at constant width, which is what makes these experiments cheap.**
  The two external properties are written with `PutFixed32`/`PutFixed64`, not varints
  (`sst_file_writer_collectors.h` L44-L57), and `db_session_id` is a fixed 20 chars. Overwriting any of them
  changes no length field in the block, so only the trailer needs the (R14) re-stamp — and for
  `rocksdb.external_sst_file.global_seqno` **not even that**, because the reader re-verifies against a zeroed
  copy of those 8 bytes.
- **Always locate a property by the walk's own `ValueOffset()`, never by searching for the value bytes.**
  `0000000000000000` occurs more than once in a properties block; the block-relative value offset the walk
  computes (489 in the lesson 07 fixture) is the only unambiguous address, and it is the same number
  `ParsePropertiesBlock` hands back to the checksum code.
