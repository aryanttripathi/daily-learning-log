<!--
track-state
subject: RocksDB
mode: lesson
started: 2026-12-23
pinned-commit: 3f56cbf410d680da46af16e6f19ab10da52be2f5
pinned-tag: v11.14.0 (released 2026-12-02; annotated tag 209b37dcd30812ca315e1b8f64f343dd5bc7108e)
upstream: facebook/rocksdb
lessons-total: 35
lessons-done: 10
resume-at: lesson 11, "write_thread.cc: JoinBatchGroup, the leader/follower state machine"
paused-tracks: none
rocksdb-playbook: TWO VOLUMES. tracks/rocksdb-run-playbook.md, STARTED 2026-12-24 by the lesson 01 run,
  CLOSED 2026-12-31 at 53,791 bytes, traps R1-R17, UNCHANGED AND STILL READ EVERY RUN.
  tracks/rocksdb-run-playbook-2.md, STARTED 2026-12-31 by the lesson 08 run, traps R18 on; R20 added
  2027-01-01 by lesson 09 (the 8.9.1 header/API gaps and the forged-count harness); R21 the same day
  (the root README is inline-only, with a blob-SHA check for the 62 KB push); R22 added 2027-01-02 by
  lesson 10 (the WAL harness, and the finding that the 8.9.1 DISTRO BUILD is not behaviourally identical
  to upstream v8.9.1 in log_reader.cc -- READ R22.8 BEFORE CALLING THE PACKAGE "THE OLD READER" AGAIN). The split happened
  because volume 1 plus this run's notes came to 63,268 bytes, 2.2 KB inside trap (83)'s cap. R-numbering is
  continuous across both volumes and is never renumbered.
  after the lesson 07 run, subject-specific. Container-level traps still go to
  tracks/postgresql-run-playbook-3.md and keep the global numbering; (86) was added there by lesson 01,
  (87) by lesson 02, (88) AND (89) by lesson 03, (90) AND (91) by lesson 04, (92) by lesson 05, (93) by lesson 06, (94) by lesson 07, (95) by lesson 08, (96) by lesson 09, and (97) AND (98) by lesson 10.
registers: tracks/rocksdb-registers.md, OPENED 2026-12-28 by the lesson 05 run at three candidates
  (from lessons 01, 02 and 04) plus one open question (Q1). Policy, unchanged: a candidate is entered
  only after a search for an existing upstream assertion or issue, and the search is recorded beside
  it. NOTE the endpoint: file reads work against facebook/rocksdb, but issue search needs
  repo:meta/rocksdb or it returns HTTP 422 (trap 92). AT FOUR after lesson 07, which added the first
  candidate since the register opened: BLOCK_CHECKSUM_COMPUTE_COUNT undercounts every table open by
  exactly one, because RecordTick lives only in block_fetcher.cc L65-L72 and the properties block's
  verification is a bare VerifyBlockChecksum call (search returned zero). Lesson 07's two louder
  findings are deliberately NOT candidates: the forged unique-ID collision needed a properties-block
  re-stamp (same reasoning as lesson 06's num_probes forgery), and the eight-byte global-seqno
  checksum exemption is documented in the code with the reason beside it. Do not confuse 'the CRC is
  the only thing protecting this' with 'this is unprotected' -- and do not confuse 'this is
  deliberately unprotected and says so' with a bug.
  AT FIVE after lesson 08. C5: on 8.9.1 a DB opened with DB::OpenForReadOnly reports NO block-cache or
  DB-layer statistics for single-key Get -- 459,432 bytes of data blocks entered the cache and
  BLOCK_CACHE_BYTES_WRITE reported 7,616, while the batched MultiGet on the SAME handle reported all of it.
  Mechanism unresolved; two searches returned zero. READ C5 BEFORE TRUSTING ANY CACHE COUNTER: the split is
  that tickers recorded inside the table reader (rep_->ioptions.stats: BLOOM_FILTER_*,
  BLOCK_CHECKSUM_COMPUTE_COUNT, the open-time BLOCK_CACHE_* ticks) survive, and everything routed through
  GetContext::get_context_stats_ or the DB layer does not. Lesson 06's FP numbers are unaffected because they
  are filter tickers.
  AT SIX after lesson 09. C6: a `WriteBatch` whose 4-byte count field disagrees with its records is accepted
  by `DB::Write` far enough to reach the WAL, and the database is then unopenable by EVERY `wal_recovery_mode`
  including `kSkipAnyCorruptedRecords`, with `paranoid_checks` irrelevant (8 configurations measured);
  `RepairDB` recovers everything. SCOPE CAREFULLY BEFORE CITING C6: the partial-batch invisibility and the
  whole-DB stop are both DOCUMENTED, INTENDED behaviour (`docs/components/write_flow/05_sequence_numbers.md`
  L65; `HandleMemTableInsertFailure`'s own comment). The candidate is ONLY the two documentation gaps - that
  doc line promises WAL truncation that does not happen, and the public `WriteBatch(const std::string&)`
  constructor has one line of comment and no warning. Two searches, both `incomplete_results: false`, zero
  results. This is the register's first candidate that is a DOC defect rather than a code one.
  AT SEVEN after lesson 10, and it is a second DOC defect in a row. C7: the pin's own WAL doc
  (docs/components/write_flow/03_wal.md L53) says a record type with bit 7 set "may be safely skipped by
  older readers that do not understand them"; 8.9.1 IS such a reader and instead reports
  `Corruption: unknown record type 130` and FAILS the open under two of four recovery modes, because
  kRecordTypeSafeIgnoreMask postdates it (absent at v9.0.0, present at v10.2.1). SCOPE C7 THE WAY THE ENTRY
  DOES: the mechanism is correct for every reader at or after the mask, the missing thing is the stated
  floor, and `track_and_verify_wals` defaults to false so nothing writes a type-130 record unless an
  operator asks for it. It is a doc clarity issue, NOT data loss, and must be filed as one. Two searches,
  both incomplete_results: false, both zero. Deliberately scoped to forged types >= 18, the band where the
  distro build and upstream source agree -- see R22.8 for the 12-17 band that does not.
run-playbook: THE THREE EXISTING VOLUMES ARE NOT RETIRED AND MUST STILL BE READ.
  tracks/postgresql-run-playbook.md (traps 1-53), -2.md (54-78, CLOSED 2026-12-22) and
  -3.md (79 on) were written for PostgreSQL but roughly a third of their content is about
  THE CONTAINER AND THE TOOLS, not about Postgres: the push ceilings (trap 83), the
  oversized-tool-result recovery, the density refusal (65), the deb822 edit (78), the
  tdd.cat procedure (80, 84, 85) and the "the container is rebuilt every run" scope rule.
  READ VOLUME 3 FIRST AND IN FULL every run; read 1 and 2 before the first measurement.
  A RocksDB-specific volume (tracks/rocksdb-run-playbook.md) is to be STARTED BY THE FIRST
  RUN THAT MEASURES ANYTHING, and container-level traps keep going into
  postgresql-run-playbook-3.md so the numbering stays continuous and nothing is duplicated.
  Trap numbering is global across all volumes and is never renumbered.
source-pin: A FRESH SUBJECT MEANS THE PROVENANCE QUESTION IS OPEN AGAIN AND MUST BE SETTLED BY
  LESSON 01, NOT ASSUMED. The PostgreSQL track spent fourteen lessons on a binary/source
  mismatch; do not repeat that by guessing. RocksDB is NOT pre-installed in this container as
  far as any run has established. The pin above is an UPSTREAM READING pin: every lesson cites
  source as a permalink at 3f56cbf4 and that is sufficient for a code-read claim. THE MOMENT A
  LESSON MEASURES A RUNNING BUILD it owes the same comparison the Postgres track ran: what was
  built, from which commit, and whether the built tree's blob SHAs match 3f56cbf4. State the
  pair in the entry. SETTLED 2026-12-24 BY LESSON 01: no source build is needed for format work.
  Ubuntu noble/universe ships rocksdb-tools + librocksdb-dev 8.9.1-2, installed in under 30 s, giving
  sst_dump, ldb and a linkable librocksdb. It is NOT 11.14.0 and must never be cited as if it were;
  the working pattern is a Section 0 table naming both artefacts and saying which claims came from
  which. See tracks/rocksdb-run-playbook.md. EXTENDED 2026-12-25 BY LESSON 02: 8.9.1 can be told to
  write format_version 6 (its ceiling), and fv6/fv7/fv8 share one 53-byte footer layout, so for the
  whole of Part I an 8.9.1 fv6 artefact stands in for a pinned fv7 one. SET format_version EXPLICITLY
  IN EVERY PART I EXPERIMENT AND STATE THE VALUE: the 8.9.1 default of 5 is a different layout.
  EXTENDED AGAIN 2026-12-28 BY LESSON 05, and this is the sharpest use of the gap yet: 8.9.1 is not
  merely an acceptable stand-in, it is THE RIGHT INSTRUMENT for any claim the pin makes about how
  OLDER readers behave. data_block_footer.h predicts what a pre-fv8 reader does with each reserved
  footer bit; 8.9.1 IS such a reader; the prediction was tested bit by bit and held, with one bit
  behaving worse than documented. Look for that shape in items 06-08: wherever the pin comments on
  backward or forward compatibility, the distro package can check it. CONFIRMED AGAIN 2026-12-29 BY LESSON 06, and now by construction
  rather than by analogy: the public header's own cross-version promise -- a pre-6.15 reader meeting a
  Ribbon filter 'will behave as if no filter was used (degraded performance until compaction rebuilds
  filters)' -- IS the `default:` branch of the marker-byte switch, so forging an unknown marker on
  8.9.1 exercises exactly the old-reader path. Three forged reserved fields all landed on
  AlwaysTrueFilter with zero correctness impact. The filter SCHEMA is identical across 8.9.1 and the
  pin (filter_policy.cc L641-L657 says so in as many words), so Part I's remaining items need no
  version hedge on filter layout -- only on `decouple_partitioned_filters`, which 8.9.1 lacks.
-->

# Track: RocksDB

## Notes For The Next Run — READ THIS FIRST

**NOTE BLOCK POLICY, unchanged since 2026-12-06:** rotate the oldest note, keep **two**, cap your own
at **~6 KB, an index into the entry and not a restatement of it.** Measurements go in the entry,
tooling in the playbook; this section is about the TRACK. **Never write a literal comment terminator
inside a note** — that mistake published a whole note block as page text on 2026-12-18.

### AS TAUGHT - lesson 09, 2027-01-01, "WriteBatch's record format"

[`2027/01/2027-01-01-rocksdb-write-batch-record-format/README.md`](2027/01/2027-01-01-rocksdb-write-batch-record-format/README.md),
39,139 bytes - **10.9 KB UNDER the 50 KB plan and 18.2 KB below lesson 08, the largest single-run drop this
track has had.** Lesson 08's instruction was followed literally: **five numbered sections (0-4), not six**,
and the code-read half (sections 1-2) measured **12,459 bytes against the 25 KB cap** (the measured half, sections 3-4, was 14,261). The saving came from planning
five sections before drafting, not from cutting afterwards - nothing was deleted post-draft this run. **Keep
the five-section plan for item 10.** Delivered everything item 09 asked for - `write_batch.cc`,
`write_batch_internal.h`, the count/sequence header, and the one-batch-to-N-keys arithmetic - plus six
measured results. **Do not re-teach any of it.** Four things the next runs need:

1. **THE FORMAT IS 12 BYTES OF HEADER AND THEN SELF-DELIMITING RECORDS, AND THERE IS NO VERSION FIELD, NO
   MAGIC AND NO CHECKSUM.** 8-byte fixed64 sequence, 4-byte fixed32 count, `kHeader = 12`
   (`write_batch_internal.h` L82), grammar stated as a comment at `write_batch.cc` L10-L36. `Count()` and
   `Sequence()` are raw `DecodeFixed32(data+8)` / `DecodeFixed64(data)` (L800-L814), not parses. **Item 10
   inherits this as its payload**: the WAL frames exactly these bytes, and all integrity for a batch comes
   from the WAL record's CRC - state that explicitly when item 10 reaches the checksum, because this entry
   asserts it and item 10 is where it gets proved. Tags measured out of an 8.9.1 `rep_`: Deletion `0x00`,
   Value `0x01`, LogData `0x03`, SingleDeletion `0x07`, RangeDeletion `0x0f`. **No random access is
   possible** - no offsets, no per-record length - which is *why* the count check can only live at the end
   of a full walk, and that is the same design decision as the format's economy, not a separate oversight.
2. **`count` MEANS "RECORDS THAT WILL BECOME INTERNAL KEYS", NOT "RECORDS IN `rep_`", AND THE IDENTITY TO
   REMEMBER IS `delta GetLatestSequenceNumber() == Count()`.** `WriteBatch::PutLogData` (L1878-L1883) has no
   `SetCount` call and `Iterate`'s `kTypeLogData` case (L655-L659) has no `found++`, so a 19-byte batch can
   legitimately report `Count() == 0`. Measured: **seven calls on one batch, `Count() == 6`, sequence delta
   exactly 6**; record *i* lands at `header_seq + i`, confirmed against an `sst_dump` scan showing 3,4,5,6,7
   in append order. Two more facts item 11 needs: **`DB::Write` stamps the header sequence into the caller's
   own `std::string` in place** (0 -> 2 measured, then 8 for the next batch), so a `WriteBatch` is not
   casually reusable and `Data()` differs before and after; and **a batch is a log, not a map** - two `Put`s
   of one key in one batch are two internal keys, and R2 collapses the older one at flush exactly as it does
   across batches. `MaybeAdvanceSeq` (L2230-L2234) is a four-line `if (batch_boundry == seq_per_batch_)`, and
   the entry has the 2x2 truth table; **items 31-32 should start from that table.**
3. **THE COUNT FIELD SIZES THE SEQUENCE RESERVATION BEFORE ANYTHING PARSES THE RECORDS, AND THE RECORDS REACH
   THE WAL BEFORE ANYTHING PARSES THEM EITHER. THIS IS REGISTER CANDIDATE 6 AND THE SCOPE MATTERS.**
   Order read at the pin: `total_count += Count(batch)` (`db_impl_write.cc` L1306) -> `seq_inc = total_count`
   (L1344) -> `WriteGroupToWAL` (L1396-L1399) -> `InsertInto` (L1484-L1488) -> the `found != Count()` check
   at the *end* of `Iterate` (L783-L788). Measured on 8.9.1 with a forged count (claim 1, supply 3):
   `Write` fails, **`low1` visible and `low2`/`low3` invisible-but-present** (above the published sequence),
   every later `Put` and `Flush` returns the same Corruption, `Resume()` too, **`rocksdb.background-errors`
   reports `0` throughout**, and **`DB::Open` then fails forever under all four `wal_recovery_mode`s
   including `kSkipAnyCorruptedRecords`, with `paranoid_checks` both true and false (8 configurations)**.
   `RepairDB` recovers everything, all three records, correct values. **DO NOT RESTATE THIS AS "RocksDB
   bricks on a corrupt batch" - two thirds of it is documented, intended behaviour** and the entry says so:
   the invisibility is the partial-batch guardrail the pin's own
   `docs/components/write_flow/05_sequence_numbers.md` L65 describes, and the DB stop is
   `HandleMemTableInsertFailure` (L2160-L2170) whose comment says *"a corrupt write_batch (very bad)"* and
   which is **ungated by `paranoid_checks`** - unlike `WriteStatusCheck` (L2092-L2103), and the control
   proving that was run. The candidate is only the two documentation gaps: that same doc line promises the
   WAL "may be truncated" and it demonstrably is not, and the **public** `WriteBatch(const std::string&)`
   (`write_batch.h` L476-L478) carries one line of comment and no warning. Two searches, both genuine nulls.
4. **SMALLER THINGS THAT WILL SAVE A RUN.** `protection_bytes_per_key = 8` produces a **byte-identical**
   `rep_` - the 8 bytes live in `prot_info_`, in memory only, and **do not cross the serialization
   boundary**, so anything shipping batches between processes has no per-key protection at all (carry to
   item 10 and item 33). `Append` is concatenation minus the 12-byte header and `AppendedByteSize` is
   `l + r - 12` (L3543-L3549) - **verified by hand through public API only**, 26 + 23 -> 37, counts 2+2=4,
   parsed and written OK, which is a reusable way to test composition without `WriteBatchInternal`. The
   string constructors set `ContentFlags::DEFERRED` (L200-L206), so a deserialized batch pays a full extra
   `Iterate` on its first `HasMerge()`/`HasPut()` **and its `assert(content_flags_ & ...)` cross-checks are
   disabled** - the debug guard is off exactly for the batches that did not build their own flags.
   `kMaxWriteBatchKeySize = UINT32_MAX - kNumInternalBytes` (L99-L101) is Part I reaching into Part II.
   `WriteBatch::Data()` returns `const std::string&`, not a `Slice`, at 8.9.1 **and at the pin** (L380).

### AS TAUGHT - lesson 10, 2027-01-02, "The WAL frame"

[`2027/01/2027-01-02-rocksdb-wal-log-format/README.md`](2027/01/2027-01-02-rocksdb-wal-log-format/README.md),
41,856 bytes - **8.1 KB under the 50 KB plan**, 2.7 KB above lesson 09, and the second consecutive run to land
under plan. Five planned sections (0-4) again, code-read half (§1-§3) **~15 KB against the 25 KB cap**, nothing
deleted after drafting. **Keep five sections for item 11.** Delivered everything item 10 asked for -
`log_format.h`'s 32 KB blocks and the fragment types, `log_writer.cc`, and `log_reader.cc`'s distinct corruption
outcomes - plus seven measured results. **Do not re-teach any of it.** Four things the next runs need:

1. **LESSON 09's ASSERTION IS PROVED: THE WAL RECORD PAYLOAD IS THE `WriteBatch` `rep_`, BYTE FOR BYTE, AND THE
   7-BYTE HEADER'S CRC IS THE ONLY INTEGRITY A BATCH EVER GETS.** A two-`Put` batch of 33 bytes produces a WAL
   file of exactly **40** bytes: `crc(4) len(2) type(1)` then the fixed64 sequence at WAL offset 7 and the
   fixed32 count at 15. No envelope, no length prefix, no second checksum, nowhere for `protection_bytes_per_key`
   to live. The stored CRC is **`mask(crc32c(type_byte || payload))` with NO positional modifier** - reproduced
   in Python at four offsets - which is the clean inverse of the SST block trailer (R14) and makes a WAL record
   relocatable. **The 2-byte length field is outside the CRC** and the pin's doc says so; corruption of it is
   still always caught, indirectly, because the CRC then spans the wrong byte count. Detection is total,
   **diagnosis is not**: a forged short length and a flipped payload byte are the same message, and a forged
   long length and a real truncation are the same message.
2. **ONE FLIPPED BIT COSTS THE REST OF ITS 32 KB BLOCK, EXACTLY, AND NOTHING BEYOND IT. THIS IS THE ENTRY'S
   HEADLINE AND ITEM 11 SHOULD BUILD ON IT.** 2,114 records of 31 bytes (1,057 per block); flipping one bit in
   block-0 record `r` and opening under `kSkipAnyCorruptedRecords` loses **exactly `1057 - r`** records -
   measured 1047, 557 and 1 at r = 10, 500, 1056 - with block 1 **always** fully intact. Under the other three
   modes the DB does not open at all. The mechanism is `buffer_.clear()` on `kBadRecordChecksum` and
   `kBadRecordLen`, with the source comment giving the reason: `length` itself may be corrupt, so the reader
   cannot step forward and the next 32 KB boundary is the only offset it can trust. **So batch size is a
   durability parameter, not only a throughput one**, and records lost to one bad bit = records packed into
   32 KB. `ldb dump_wal` shows the same thing for free, resuming at 32768 after printing the corruption line.
3. **TWO CORRECTIONS TO BELIEFS THAT ARE EASY TO HOLD.** (a) **`wal_recovery_mode` defaults to
   `kPointInTimeRecovery`**, not to the levelDB mode (`options.h` L1531 at the pin and at 8.9.1), and mode 0 is
   the **stricter** of the two for a mid-file checksum error - the default column opens in every row of the
   7x4 matrix. (b) **`kSkipAnyCorruptedRecords` skips almost nothing it is assumed to skip**: measured, it
   recovers past a corruption in exactly one case, an unknown record type whose framing is intact, because
   that is the only failure path that does not clear the buffer. Also: `kAbsoluteConsistency` and
   `kPointInTimeRecovery` are **identical inside `log_reader.cc`** - they report in the same four rows - so any
   claim distinguishing them is a claim about `db_impl_open.cc`, which is **item 18**, not item 10.
4. **THE INSTRUMENT ITSELF MOVED, AND THIS IS THE MOST IMPORTANT LINE IN THIS NOTE.** C7 (the bit-7
   "safely skipped by older readers" promise having an undocumented version floor) is solid and scoped. But
   sweeping the forged type byte found that **the Ubuntu `8.9.1-2` build is NOT behaviourally identical to
   upstream `v8.9.1`** in `log_reader.cc`: types 12-16 are consumed silently and 17 reports a checksum
   mismatch, where upstream's `default:` branch should report `unknown record type` for all of them. Types
   >= 18 match upstream exactly and C7 rests only on that band. **Five lessons have leaned on this package as
   "the old reader the pin describes" (R12, lessons 05, 06, 07, 10).** Those results stand, but from now on a
   claim of that shape must say whether it was verified against upstream source as well as measured. Full
   detail in R22.8; **the next source build must clear C5, C6 and this band together.**

**Daily Diff - COVERAGE IS GAP-FREE THROUGH 2027-01-01 INCLUSIVE.** This run took **01-01 (52 stories)**.
**Trap (96)'s go-straight-to-yesterday procedure worked on the first call for a FOURTH consecutive run** and is
now settled: today's path was not tried at all and nothing was lost. **Trap (87) recurred for a NINTH run and
the staleness record was broken** - the deep-dive source (github.com/facebookincubator/nimble) came back as a
stored copy dated **2026-10-27**, over two months old, beside a live tdd.cat fetch in the same run. Digest
**15,306 bytes**. Deep dive was **Nimble**, Meta's columnar format positioned against Parquet/ORC: the stored
README was both stale and thin, so the dive was written from the repository's own format definitions read
through the GitHub API (`Postscript.h`, `Footer.fbs` at `acead744`) - **that substitution is now the default for
any code-project deep dive (trap 98)**. Its 20-byte postscript versus RocksDB's 53-byte fv6 footer is a direct
lesson-02 comparison, its footer is a **compressible FlatBuffers table**, and the wide-table mechanism is
`StreamMajorStripeGroup`: transpose the stripe-major offsets matrix and run Nimble's own encoders over each
stream's column, bit-width tight to its range. **It lands on this track as metadata-is-data**, and its
FlatBuffers frozen-slot evolution is the contrast C7 needs - a schema-level ignore rule cannot have a version
floor because it shipped with the first reader. Carry to **item 15** (tagged MANIFEST records). **Spent:** the
Nimble repo. **Unspent and strong:** **power-cut replay** (12-29, asknau.com) - an `strace`-based
crash-consistency replayer with ext4/strict/killed models and 4 KiB torn writes, **now the single best unspent
item for items 14 and 18** and it went unspent again today only because item 10 was a format lesson, not a
recovery one; Klio's continuous-WAL-streaming Postgres backup numbers (01-01) for item 18; the
verified-query-engine paper ([arXiv 2612.44661](https://arxiv.org/abs/2612.44661), 12-30) and assumption
contracts for specialized query engines ([arXiv 2612.26905](https://arxiv.org/abs/2612.26905), 01-01) for
Part VI; `pt-binlog-backfill` (12-30) for item 18 as the MySQL contrast; `morodb` (12-26) for Part V; the
Postgres connection-pool Little's-law post (12-25) for item 13 - **cite it, do not re-derive it**; the GPU JSON
parser (12-27) and the zstd repeat-offset post (12-13) for item 23; dav1d 1.6.0's lock-free scheduler (12-27)
**and vLLM's agent-aware scheduling note that a high cache hit rate hides queueing (01-01)** for item 11;
Tony Finch's approximate counters (12-28) for item 35; TigerBeetle's protocol-aware DST (12-28) for Part VI;
ParadeDB's filter-aware vector search (12-29) for item 22. **The rsync sparse+append data-loss issue (12-30)
is unspent and unread.**

## Syllabus

35 items, ordered so that each depends only on earlier ones. Every file named below was seen in a
directory listing at the pinned commit `3f56cbf4`. The shape follows RocksDB's own source layout
rather than a generic LSM course: **formats before writers, writers before metadata, metadata before
readers, readers before compaction**, because in this engine the read path and the compaction path
are the same merge over the same iterators and neither is comprehensible before the SST and the
MANIFEST are.

### Part I — On-disk formats (`db/dbformat.h`, `table/`, `table/block_based/`)

- [x] 01 — The internal key: `ParsedInternalKey`, the 8-byte trailer packing a 56-bit sequence number with an 8-bit `ValueType`, `InternalKeyComparator`'s two stages, and `LookupKey`
- [x] 02 — The SST footer: `table/format.{h,cc}`, the magic number, `format_version`, `BlockHandle`'s varint pair, and the bootstrap order a reader must follow
- [x] 03 — The data block: `block_builder.cc`'s shared-prefix encoding, `block_restart_interval`, the restart array, and `block.cc`'s binary search over restarts
- [x] 04 — The block trailer and `block_fetcher.cc`: the compression-type byte, the checksum choice, and the read / verify / decompress path including the dictionary (`uncompression_dict_reader.cc`)
- [x] 05 — Index blocks: `index_builder.cc`'s index types, the two-level partitioned index (`partitioned_index_reader.cc`, `partitioned_index_iterator.cc`), and `two_level_iterator.cc`
- [x] 06 — Filters: `filter_policy.cc`'s Bloom and Ribbon implementations, `full_filter_block.cc`, and `partitioned_filter_block.cc` with `decouple_partitioned_filters`
- [x] 07 — Meta blocks, table properties and identity: `meta_blocks.cc`, `table_properties.cc`, `sst_file_writer_collectors.h`, and `unique_id.cc`
- [x] 08 — `block_based_table_reader.cc`'s `Open()`: what is read eagerly, what is pinned, and `cachable_entry.h`'s ownership protocol against the block cache

### Part II — The write path (`db/`, `memtable/`)

- [x] 09 — `WriteBatch`'s record format: `write_batch.cc`, `write_batch_internal.h`, the count/sequence header, and how one batch becomes N internal keys
- [x] 10 — The WAL: `log_format.h`'s 32 KB blocks and four fragment types, `log_writer.cc`, and `log_reader.cc`'s distinct corruption outcomes
- [ ] 11 — `write_thread.cc`: `JoinBatchGroup`, the leader/follower state machine, the write group, and what `enable_pipelined_write` changes
- [ ] 12 — The memtable: `inlineskiplist.h`'s lock-free insert and its height distribution, `skiplistrep.cc`, and arena allocation (`alloc_tracker.cc`)
- [ ] 13 — Backpressure: `write_buffer_manager.cc`'s accounting, `write_controller.cc`'s delay and stop conditions, and `write_stall_stats.cc`'s attribution
- [ ] 14 — The flush: `memtable_list.cc`'s immutable list, `flush_scheduler.cc`, and what `flush_job.cc` writes and installs

### Part III — The LSM tree as metadata (`db/version_*`)

- [ ] 15 — `version_edit.cc`: the MANIFEST record format, the tags, and exactly which fields a `VersionEdit` carries for one added file
- [ ] 16 — `version_builder.cc` and `version_set.cc`: applying edits to produce a `Version`, reference counting, and `SuperVersion` as the single atomic read snapshot
- [ ] 17 — Two caches: `table_cache.cc` keyed by file number against the block cache keyed by offset, plus `file_indexer.cc`'s level-to-level binary search hints
- [ ] 18 — Recovery: `version_edit_handler.cc`'s MANIFEST replay, WAL replay into memtables, and `repair.cc` when the MANIFEST is gone

### Part IV — The read path

- [ ] 19 — `Get`: `get_context.cc`'s state machine, the memtable then L0 then Ln walk, and every short-circuit on the way
- [ ] 20 — The merge: `merging_iterator.cc` and `iter_heap.h`'s comparison heap, child iterator lifetime, and `db_iter.cc`'s translation to user semantics
- [ ] 21 — Deletions: point tombstones, `merge_helper.cc`'s operand stack, and ranges via `range_tombstone_fragmenter.cc`, `range_del_aggregator.cc` and `range_del_block.cc`
- [ ] 22 — Seek: `block_prefix_index.cc`, `data_block_hash_index.cc`, `block_prefetcher.cc`, and `forward_iterator.cc`'s tailing mode
- [ ] 23 — `MultiGet`: `multiget_context.h`, the `_sync_and_async.h` code-generation trick, and where coroutines and async I/O actually enter

### Part V — Compaction

- [ ] 24 — `compaction_picker_level.cc`: the per-level score, file selection, `file_pri.h`'s ordering, and the L0 file-count trigger
- [ ] 25 — The other two shapes: `compaction_picker_universal.cc`'s size-ratio runs and `compaction_picker_fifo.cc`'s TTL and temperature paths
- [ ] 26 — `compaction_iterator.cc`: the one loop that decides what survives — snapshot boundaries, tombstone dropping, the compaction filter, and `kTypeMerge` collapse
- [ ] 27 — `compaction_job.cc`, `subcompaction_state.cc`, `compaction_outputs.cc`: subcompaction boundaries, file cutting, and `sst_partitioner.cc`
- [ ] 28 — `compaction_merging_iterator.cc`: why compaction does not reuse `merging_iterator.cc`, and what range tombstones force it to do differently

### Part VI — Snapshots and transactions (`utilities/transactions/`)

- [ ] 29 — Snapshots: `snapshot_impl.h`'s 16-shard per-CPU list, `snapshot_checker.h`, and `seqno_to_time_mapping.cc`
- [ ] 30 — `optimistic_transaction.cc` versus `pessimistic_transaction.cc`: `transaction_util.cc`'s write-conflict validation against a real lock manager
- [ ] 31 — `write_prepared_txn_db.cc`: the prepared-sequence map, the commit cache, and the problem WriteCommitted has that WritePrepared solves
- [ ] 32 — `write_unprepared_txn.cc`: unprepared batches, the memory bound they buy, and the rollback cost they pay

### Part VII — Operations and the numbers

- [ ] 33 — Ingestion: `external_sst_file_ingestion_job.cc`, global sequence numbers, the level chosen for an ingested file, and `import_column_family_job.cc`
- [ ] 34 — `error_handler.cc`: background error severity, which errors are recoverable, auto-resume, and how a DB enters read-only mode
- [ ] 35 — `internal_stats.cc`: the compaction stats table, write and read amplification as the engine itself computes them, and what the LOG does not report


## Completed Subjects

### PostgreSQL Internals — 35 lessons, 2026-10-20 to 2026-12-22 (capstone 2026-12-23)

Sequential deep dive through the PostgreSQL 16.16 source at `REL_16_16`
(`c0534eb02de050ac1035ad7b3ad7c3f02980f153`), in seven parts: physical storage and the heap (01–08),
shared memory — buffers and locks (09–12), MVCC and transaction management (13–19), isolation (20),
WAL, recovery and replication (21–27), access methods (28–30), and the planner and executor (31–35).
Items 01–10 shipped 2026-10-20 to 2026-10-29; the track then **paused for 29 days** so JanusGraph
could be the active subject, and resumed at item 11 on 2026-11-28, running one per day to item 35 on
2026-12-22 with nothing skipped and nothing backfilled. **No syllabus revision was needed at any
point.** Capstone:
[`2026/12/2026-12-23-postgres-capstone/README.md`](2026/12/2026-12-23-postgres-capstone/README.md).

The full 35-item syllabus and the per-lesson `AS TAUGHT` handover notes for items 34 and 35 are
preserved in this file's git history, in commit `bba270bc94cf7ba790f1b6d775b6c1ee3c8a8109` — the last
commit carrying them. Earlier notes rolled off into
[`TRACK-ARCHIVE.md`](TRACK-ARCHIVE.md) and [`TRACK-ARCHIVE-2.md`](TRACK-ARCHIVE-2.md), which record
the exact commit and blob for each lesson range. The lesson documents themselves are indexed in the
root [`README.md`](README.md), which is the real record of what was taught. The three run-playbook
volumes under [`tracks/`](tracks/) are **not archived and stay live**, because roughly a third of
their content is about this container rather than about PostgreSQL.

**The four debts, settled by the capstone and not carried forward.** (1) `execExpr.c` and
`execExprInterp.c`, named by four lessons and read by none, were **read at the pin and written up as
§2 of the capstone** — explicitly as a code read and not a measurement. (2) The 23-entry
missing-counter contribution register is **frozen at 23 and remains blocked on a human**: submitting
it means posting to `pgsql-hackers` as Aryant, which an unattended run must not do. Its strongest
entry is `pg_stat_replication_slots.spill_bytes` omitting an 8-byte per-change prefix — 230,400,000
reported against 233,600,000 on disk. (3) Nine groups of argued-but-unmeasured items are **formally
abandoned with a stated reason each**, in the capstone's §5.1; the most valuable unwritten lesson the
track leaves behind is extended statistics versus local clustering. (4) The GUC debt — `wal_level`
`replica`, `data_checksums` off, `wal_log_hints` off, all at `source = default` — was **deliberately
left unpaid** so that every hint-bit and LP_DEAD number in items 11–35 stays comparable.

**Closing summary.** An engine that is strict exactly where corruption would be unrecoverable and
loose everywhere else. A `Path` is four numbers; `ExecProcNode`, `evalfunc`, `evalfunc_private` and
`rd_tableam` are all mutable function pointers on the hot path; `TableAmRoutine`'s 37 mandatory
callbacks are enforced by 39 assertions that no shipped build contains, while the expression VM's 94
opcodes are kept aligned with their dispatch table by a `StaticAssertDecl` that cannot be configured
off. Below the slot, pins are counters and LSNs are compared on every redo. **The recurring failure
mode is a correct mechanism with a wrong summary** — `pg_stats.correlation` charging 6,950 random
fetches for 598, `tbm_intersect` calling 822 starved blocks `exact`, `spill_bytes` under-counting by
exactly 8 bytes per change — and the recurring design principle is to pay for a branch once, at
initialisation, by choosing a different instruction or a different function pointer. Which is also
why so little of it is visible from `EXPLAIN`: by the time a tuple moves, every decision has become
an address.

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




