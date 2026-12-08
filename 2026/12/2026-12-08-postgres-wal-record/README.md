<!--
entry-meta
date: 2026-12-08
type: lesson
track: PostgreSQL
lesson: 21
category: Database Internals
title: The WAL record: XLogRecord, block references, and the resource manager table
slug: postgres-wal-record
-->

# The WAL record: `XLogRecord`, block references, and the resource manager table

**2026-12-08 · PostgreSQL Track · Lesson 21 of 35**

## Where This Fits

- **Lesson 20** closed Part IV by establishing where SSI's check sits inside commit: `PreCommit_CheckForSerializationFailure` sets `prepareSeqNo` and `SXACT_FLAG_PREPARED` and runs *before* the commit record is written. That left the rest of commit unexplained, and this lesson opens the part that explains it. See [lesson 20](../2026-12-07-postgres-ssi-dangerous-structure/README.md).
- **This lesson** is the byte layout and the dispatch table: what one WAL record actually *is* on disk, how a record names the pages it changed, how a full-page image is squeezed, and how 22 resource managers share one `uint8`. It stays deliberately below `XLogInsert` — nothing here is about locking, buffer reservation, or when bytes reach the platter.
- **It sets up** lesson 22 (`XLogInsert`: insertion locks, registered buffers, full-page images), which takes the *writer* path that produces these bytes, and lesson 25 (crash recovery), which consumes them. Every `rm_redo` in the table at §3 is a lesson-25 subject.
- **Part V opens here**, so this run did the overdue per-file Debian patch-series audit. Result in §0.

## §0 — Provenance, and a pin change you need to know about

Lessons 07–20 all read Ubuntu source package `postgresql-16` **16.15-0ubuntu0.24.04.1**, which was also the build the container's cluster runs. **That source package is gone from the archive.** `apt-get source postgresql-16=16.15-0ubuntu0.24.04.1` now fails with `E: Can not find version`; the only fetchable source is **16.16-0ubuntu0.24.04.1**, while the installed binary is still 16.15:

```
$ apt-cache policy postgresql-16
  Installed: 16.15-0ubuntu0.24.04.1
  Candidate: 16.16-0ubuntu0.24.04.1
$ psql -V
psql (PostgreSQL) 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)
```

So for the first time in this track the source tree and the running server are different releases. Rather than hand-wave it, every file this lesson cites was blob-hashed locally and compared against **both** upstream tags. Upstream `REL_16_16` = `c0534eb02de050ac1035ad7b3ad7c3f02980f153`.

| File cited | local blob (16.16) | REL_16_16 | REL_16_15 | verdict |
|---|---|---|---|---|
| `include/access/xlogrecord.h` | `f355e08e` | `f355e08e` | `f355e08e` | identical in both |
| `include/access/rmgrlist.h` | `463bcb67` | `463bcb67` | `463bcb67` | identical in both |
| `include/access/xlogreader.h` | `da32c7db` | `da32c7db` | `da32c7db` | identical in both |
| `include/access/xlog_internal.h` | `b0fd338a` | `b0fd338a` | `b0fd338a` | identical in both |
| `include/access/xloginsert.h` | `31785dc5` | `31785dc5` | `31785dc5` | identical in both |
| `backend/access/transam/rmgr.c` | `7d67eda5` | `7d67eda5` | `7d67eda5` | identical in both |
| `backend/access/transam/xloginsert.c` | `258cbd70` | `258cbd70` | `258cbd70` | identical in both |
| `backend/access/transam/README` | `6de23787` | `6de23787` | `6de23787` | identical in both |
| `backend/access/transam/xlogreader.c` | `452fdc06` | `452fdc06` | **`6db8dc00`** | **DIFFERS** |

Eight of the nine files are byte-identical across the two minor releases, so their line numbers describe the running 16.15 binary exactly. **`xlogreader.c` is the one exception**, and its two changes between the tags are both backpatched fixes, identified by name this run rather than guessed:

- `4c271dc2` — *Fix memory leaks when freeing WAL readers*: adds a `ResetDecoder()` call in `XLogReaderFree()`. Not in the decode path.
- `bcb9d905` — *Fix incorrect LSNs in WAL decoding error messages*: makes decode errors report the record being decoded rather than the last one consumed. This touches the same function family §4 cites.

**Every `xlogreader.c` line number below is from 16.16 and may be off by a few lines against the 16.15 binary.** No other file in this entry carries that caveat. The `htup_details.h` and `heapam.c` facts in §2 were read locally only and are cited as such.

**Part V boundary patch audit (overdue since lesson 19, done here).** `debian/patches/series` still has **14 patches**. Extracting `^+++ ` from every patch and stripping any single-letter prefix yields **24 path lines, 23 real files** (the 24th is a legacy `postgresql-9.2-9.2~beta1/src/interfaces/libpq/pg_service.conf.sample` prefix inside the `pg_service.conf` patch). The list is unchanged in substance since 2026-11-28. **None of the 23 touches any file this lesson cites** — the two known-patched files, `storage/buffer/bufmgr.c` and `utils/misc/guc_tables.c`, are both absent from today's reading. Audit closed.

---

## §1 — The fixed header: 24 bytes, and why every field is where it is

`xlogrecord.h` L41–L54 opens with the whole contract, and it is worth reading as a layout spec rather than a struct:

```c
typedef struct XLogRecord
{
	uint32		xl_tot_len;		/* total len of entire record */
	TransactionId xl_xid;		/* xact id */
	XLogRecPtr	xl_prev;		/* ptr to previous record in log */
	uint8		xl_info;		/* flag bits, see below */
	RmgrId		xl_rmid;		/* resource manager for this record */
	/* 2 bytes of padding here, initialize to zero */
	pg_crc32c	xl_crc;			/* CRC for this record */
} XLogRecord;

#define SizeOfXLogRecord	(offsetof(XLogRecord, xl_crc) + sizeof(pg_crc32c))
```

- **`SizeOfXLogRecord` is 24**, and it is written as `offsetof(xl_crc) + sizeof(pg_crc32c)` rather than `sizeof(XLogRecord)` — the idiom this track has now seen on `xl_heap_header`, `XLogRecordBlockHeader` and here. It means *the bytes up to and including the last field*, not *what the compiler would pad the struct to*.
- **The two pad bytes at offsets 18–19 are not slack.** The comment says "initialize to zero", and the reason is the CRC: `ValidXLogRecord` (xlogreader.c L1218) covers `offsetof(XLogRecord, xl_crc)` = bytes 0..19 inclusive. Uninitialised padding would make the CRC non-deterministic for identical records. The parse in §Hands-On reads them and they are `00 00`.
- **`xl_tot_len` includes the 24 bytes of header.** It is the first field precisely because the reader must know the allocation size before it believes anything else, and `ValidXLogRecordHeader` L1146 rejects `xl_tot_len < SizeOfXLogRecord` as its very first act.
- **`xl_info` is split.** `XLR_INFO_MASK` is `0x0F` and `XLR_RMGR_INFO_MASK` is `0xF0` (L66–L67): the high nibble belongs entirely to the resource manager — it is how `XLOG_HEAP_INSERT` is told from `XLOG_HEAP_DELETE` — and only two of the low four bits are public. `XLR_SPECIAL_REL_UPDATE` (`0x01`) and `XLR_CHECK_CONSISTENCY` (`0x02`) may be passed by the `XLogInsert` caller; the rest are set internally.
- **`XLR_SPECIAL_REL_UPDATE` is used by nothing in PostgreSQL.** The header says so outright (L78–L82): it exists so that *external* tools that track modified blocks can recognise a record that touched relation files in ways the block references do not describe. It is a documented hook with no in-tree consumer.
- **`XLogRecordMaxSize` is `1020 * 1024 * 1024`**, not `MaxAllocSize`. The comment (L68–L75) explains the 4 MB shortfall: the reader must allocate the record *plus* decode overhead in one chunk, and the cap is set so that `DecodeXLogRecordRequiredSpace()` still fits. `XLogRecordAssemble` enforces it at xloginsert.c L903 with an `errmsg_internal("oversized WAL record")` — an internal error, because reaching it is a bug in the caller, not user input.

### `xl_prev` is a backward chain, and it is load-bearing for torn pages

The field holds the LSN of the *previous* record, which makes the WAL a singly linked list walked backwards. The reason is not navigation — recovery goes forwards — it is detecting stale bytes. `ValidXLogRecordHeader` has two modes (xlogreader.c L1161–L1191):

| mode | check | why |
|---|---|---|
| sequential (`randAccess` false) | `xl_prev != PrevRecPtr` → reject | the comment at L1178–L1181 is explicit: this "guards against torn WAL pages where a stale but valid-looking WAL record starts on a sector boundary" |
| random access (`randAccess` true) | only `xl_prev < RecPtr` → reject otherwise | "We can't exactly verify the prev-link, but surely it should be less than the record's own address" |

A WAL segment is recycled, not zeroed. Old bytes from a previous use of the file are still there, and a sector-aligned old record can have a perfectly valid header and a perfectly valid CRC. Nothing *inside* such a record is wrong; what is wrong is that it does not follow the record you just read. `xl_prev` is the only field that can catch that, and it is the reason a CRC alone would not be enough.

### The CRC is computed in an order that looks backwards

`XLogRecordAssemble` (xloginsert.c L890–L893):

```c
INIT_CRC32C(rdata_crc);
COMP_CRC32C(rdata_crc, hdr_scratch + SizeOfXLogRecord, hdr_rdt.len - SizeOfXLogRecord);
for (rdt = hdr_rdt.next; rdt != NULL; rdt = rdt->next)
	COMP_CRC32C(rdata_crc, rdt->data, rdt->len);
```

and the reader mirrors it exactly (xlogreader.c L1215–L1218):

```c
INIT_CRC32C(crc);
COMP_CRC32C(crc, ((char *) record) + SizeOfXLogRecord, record->xl_tot_len - SizeOfXLogRecord);
COMP_CRC32C(crc, (char *) record, offsetof(XLogRecord, xl_crc));
```

Body first, header last. The comment at L885–L888 gives the reason: **the prev-link is not known when the record is assembled.** The record's position in the WAL — and therefore `xl_prev` — is decided later, under the insertion locks, so the CRC over the header has to be deferred until the header is complete. The ordering is not an optimisation; it is forced by the fact that a record's content is built before its address exists. That the two sides agree byte-for-byte on an unusual order is the kind of coupling that would be a latent bug if either side were ever "tidied up".

---

## §2 — Block references: a self-describing chain with no terminator

### The shape

`xlogrecord.h` L22–L40 states the layout, and §1's diagram draws it. The essential properties:

- A record has **zero or more** `XLogRecordBlockHeader`s, then exactly one main-data header, then all the payload.
- **Only the `XLogRecord` is MAXALIGNed.** L32–L34: "XLogRecord structs always start on MAXALIGN boundaries in the WAL files, but the rest of the fields are not aligned." Hence the comment on `XLogRecordBlockHeader` (L98–L100): "we don't attempt to align the XLogRecordBlockHeader struct! So, the struct must be copied to aligned local storage before use." That is exactly what `DecodeXLogRecord`'s `COPY_HEADER_FIELD` macro (L1688) does — field-at-a-time `memcpy` into aligned locals, never a cast over the buffer.
- **Each fragment header starts with one `id` byte**, and the id space is partitioned (L241–L246):

| id | meaning | header size |
|---|---|---|
| `0`–`32` | a block reference; `XLR_MAX_BLOCK_ID` is 32 | 4 + optional parts |
| `252` | `XLR_BLOCK_ID_TOPLEVEL_XID` | 5 |
| `253` | `XLR_BLOCK_ID_ORIGIN` | 3 |
| `254` | `XLR_BLOCK_ID_DATA_LONG` | 5 |
| `255` | `XLR_BLOCK_ID_DATA_SHORT` | 2 |

The main-data header has **two forms purely to save one byte**: short carries a `uint8` length, long a `uint32`, and `XLogRecordAssemble` picks short below 256 bytes (xloginsert.c L864/L870). On a 100-byte record, saving 3 bytes is 3%.

- **`XLR_MAX_BLOCK_ID` is 32 "quite arbitrarily"** (L237–L239). The header also warns that a rmgr may use any id in range "although you should stick to small numbers, because the WAL machinery is optimized for that case" — and `DecodeXLogRecord` shows why: it tracks `max_block_id` and then does a *dense* loop `for (block_id = 0; block_id <= max_block_id; block_id++)` (L1927), skipping `!blk->in_use`. Using id 31 for your only block reference costs 32 iterations and a 32-slot array, not 1.

### There is no fragment terminator — the loop is arithmetic

This is the part of the format that is easy to get wrong, and the hand-parse in §Hands-On got it wrong on the first attempt in exactly the instructive way. Nothing marks the end of the header area. `DecodeXLogRecord` runs

```c
while (remaining > datatotal)
```

where every fragment it reads *adds its own payload length* to `datatotal` — `data_length` for block data, `bimg_len` for an image, `main_data_len` for main data. The loop stops the moment the bytes left over equal the payload it has been promised. **The main-data header ends the header area not because it is special but because it is the last fragment that contributes to `datatotal`.** A parser that keeps reading id bytes past that point reads the first byte of the first block's payload as an id, and — because 51 happens to be a legal block id and the next bytes happen to decode as a plausible `fork_flags`/`data_length`/`RelFileLocator` — produces confident nonsense. That is precisely what happened here before the condition was implemented: the bogus fragment claimed block id 2 with `data_length` 2050 in relation 1667457891.

### `BKPBLOCK_SAME_REL` and the per-record dictionary

`fork_flags` is a nibble of fork number plus four flags (L196–L202):

| flag | value | meaning |
|---|---|---|
| `BKPBLOCK_FORK_MASK` | `0x0F` | the `ForkNumber`, so main/fsm/vm live in the same field |
| `BKPBLOCK_HAS_IMAGE` | `0x10` | an `XLogRecordBlockImageHeader` follows |
| `BKPBLOCK_HAS_DATA` | `0x20` | there is rmgr payload for this block |
| `BKPBLOCK_WILL_INIT` | `0x40` | redo will re-initialise the page, so it need not be read first |
| `BKPBLOCK_SAME_REL` | `0x80` | the 12-byte `RelFileLocator` is omitted; reuse the previous one |

`BKPBLOCK_SAME_REL` is a one-entry compression dictionary: a record touching four pages of one relation pays 12 bytes once instead of four times, saving 36. `XLogRecordAssemble` sets it at L798 and the reader enforces that it cannot be first — `"BKPBLOCK_SAME_REL set but no previous rel"` at L1894. `BKPBLOCK_WILL_INIT` matters for recovery rather than size: it tells redo the page content need not be valid beforehand, which is what lets a page be reconstructed on a standby that has never seen it.

### The hole, and the one case where its length is stored

The FPI mechanism is where the format gets genuinely clever, and the measurement in §Hands-On pins every number.

`XLogRecordBlockImageHeader` is 5 bytes: `length` (uint16), `hole_offset` (uint16), `bimg_info` (uint8). The hole is the gap between `pd_lower` and `pd_upper` — all zeros, so it is dropped and **not covered by the CRC** (L121–L125). The asymmetry worth remembering:

- **Uncompressed image:** `hole_length` is *not stored*. It is derived as `BLCKSZ - length`. Measured: `length` 176, `hole_offset` 32, so hole = 8192 − 176 = 8016.
- **Compressed image:** that subtraction no longer works, because `length` is now the compressed size. So an extra `XLogRecordBlockCompressHeader` — a bare `uint16 hole_length` — is appended, and *only* then. The guard is `BKPIMAGE_HAS_HOLE && BKPIMAGE_COMPRESSED(bimg_info)`; with `wal_compression = pglz` the measured header grew from 27 to 29 bytes and carried `hole_length = 8016` explicitly.

`bimg_info` (L157–L167) is `HAS_HOLE 0x01`, `APPLY 0x02`, and three mutually-exclusive-in-practice algorithm bits `PGLZ 0x04`, `LZ4 0x08`, `ZSTD 0x10`, with `BKPIMAGE_COMPRESSED()` testing all three at once. The measured values were `0x03` (HAS_HOLE|APPLY) uncompressed and `0x07` (HAS_HOLE|APPLY|PGLZ) compressed.

**Compression is attempted and may be declined.** `XLogCompressBackupBlock` returns true only if `len >= 0 && len + extra_bytes < orig_len` (xloginsert.c L998–L999), returning false at L1004 otherwise — the page is then stored raw. Note `extra_bytes`: the 2-byte compress header is charged against the saving, so a page that compresses by exactly 2 bytes is not worth compressing. The CPU has already been spent either way.

### `HAS_IMAGE` and `HAS_DATA` are near-exclusive, and that is a real saving

`XLogRecordAssemble` L615–L621:

```c
if (regbuf->rdata_len == 0)
	needs_data = false;
else if ((regbuf->flags & REGBUF_KEEP_DATA) != 0)
	needs_data = true;
else
	needs_data = !needs_backup;
```

**When a full-page image is included, the per-block rmgr data is dropped**, because the image already contains the new tuple — logging both would write it twice. The measured FPI record confirms it: `fork_flags = 0x10`, `HAS_IMAGE` set, `HAS_DATA` clear, `data_length = 0`, while the equivalent no-FPI record had `fork_flags = 0x20` and `data_length = 51`. `REGBUF_KEEP_DATA` is the override, needed by rmgrs whose redo wants the data even with an image present.

And the decision itself, L596–L613:

```c
else if (!doPageWrites)
	needs_backup = false;
else
{
	XLogRecPtr	page_lsn = PageGetLSN(regbuf->page);
	needs_backup = (page_lsn <= RedoRecPtr);
	...
}
```

One comparison: *has this page been modified since the last checkpoint's redo point?* If not, the page on disk may be a torn mixture, so the whole page is logged. This single line is why "the first write to each page after a checkpoint is expensive" and why the Daily Diff's branching post can rely on `full_page_writes` to repair a non-atomic file copy.

---

## §3 — The resource manager table: 22 managers, one `uint8`, one macro

`xl_rmid` is a `uint8`. There is no registry file, no catalog, no string: the *order of lines in a header* defines the wire protocol. `rmgrlist.h` L18–L24 says so plainly:

> List of resource manager entries.  Note that order of entries defines the
> numerical values of each rmgr's ID, which is stored in WAL records.  New
> entries should be added at the end, to avoid changing IDs of existing
> entries.

The file is 49 lines, of which L28–L49 are the 22 `PG_RMGR` invocations, and it deliberately has **no include guard** ("there is deliberately not an `#ifndef RMGRLIST_H` here", L16) because it is designed to be included repeatedly with `PG_RMGR` redefined. Two consumers do exactly that:

**As an enum** (`rmgr.h` L22–L31) — the macro expands to just the symbol name, so the enum assigns the IDs positionally and `RM_NEXT_ID` falls out as the count:

```c
#define PG_RMGR(symname,name,redo,desc,identify,startup,cleanup,mask,decode) \
	symname,

typedef enum RmgrIds
{
#include "access/rmgrlist.h"
	RM_NEXT_ID
}			RmgrIds;
```

**As a table of function pointers** (`rmgr.c` L37–L43) — the same file, a different macro, now emitting initialisers:

```c
/* must be kept in sync with RmgrData definition in xlog_internal.h */
#define PG_RMGR(symname,name,redo,desc,identify,startup,cleanup,mask,decode) \
	{ name, redo, desc, identify, startup, cleanup, mask, decode },

RmgrData	RmgrTable[RM_MAX_ID + 1] = {
#include "access/rmgrlist.h"
};
```

Two derivations of one list, guaranteed consistent because they are the same bytes. The cost is that the ordering of arguments in `RmgrData` (`xlog_internal.h` L348–L359) and in the macro must match by hand, which is why L37 carries a "must be kept in sync" comment rather than a compile-time guarantee.

### The eight callbacks, and how sparse they are

`RmgrData` has `rm_name` plus seven function pointers: `rm_redo`, `rm_desc`, `rm_identify`, `rm_startup`, `rm_cleanup`, `rm_mask`, `rm_decode`. Reading down `rmgrlist.h`, the distribution is informative:

| callback | populated by | what it tells you |
|---|---|---|
| `rm_redo`, `rm_desc`, `rm_identify` | **all 22** | these three are mandatory in practice; `desc`/`identify` are what `pg_waldump` and `pg_walinspect` print |
| `rm_startup` / `rm_cleanup` | 4 — Btree, Gin, Gist, SPGist | only index AMs with incomplete-split state to resolve at the end of recovery |
| `rm_mask` | 9 — Heap, Heap2, and the index AMs + Sequence + Generic | masks bytes that legitimately differ between primary and standby, used only when `wal_consistency_checking` is on |
| `rm_decode` | 6 — XLOG, Transaction, Standby, Heap, Heap2, LogicalMessage | **logical** decoding; this is the set lesson 27 will care about, and the fact that Btree has none is the reason logical replication replicates rows, not index changes |

`RmgrIdExists` (`xlog_internal.h` L368–L372) is just `RmgrTable[rmid].rm_name != NULL` — the static initialiser zero-fills slots 22..255, so a NULL name *is* the "unregistered" marker. `RmgrStartup`/`RmgrCleanup` (rmgr.c L48–L75) walk all 256 slots, skip the non-existent, and call the hook if non-NULL.

### The ID space has a hole in the middle

`rmgr.h` L33–L39:

```c
#define RM_MAX_ID			UINT8_MAX
#define RM_MAX_BUILTIN_ID	(RM_NEXT_ID - 1)
#define RM_MIN_CUSTOM_ID	128
#define RM_MAX_CUSTOM_ID	UINT8_MAX
```

With 22 builtins, `RM_MAX_BUILTIN_ID` is 21, and `RmgrIdIsValid` is `RmgrIdIsBuiltin(rmid) || RmgrIdIsCustom(rmid)` — so **ids 22..127 are invalid**, reserved headroom for future builtins. A record claiming `xl_rmid = 50` is rejected by `ValidXLogRecordHeader` L1154 before the table is ever indexed; a record claiming `xl_rmid = 130` passes that gate and then hits `RmgrNotFound` (rmgr.c L81–L86) if no extension registered it:

```
resource manager with ID 130 not registered
HINT:  Include the extension module that implements this resource manager in shared_preload_libraries.
```

That distinction is the whole design: **an unknown-but-legal rmgr id is a configuration error, and an out-of-range one is corruption.** `RegisterCustomRmgr` (L97–L137) enforces registration-time hygiene — non-empty name, id in the custom range, `process_shared_preload_libraries_in_progress` only, no duplicate id, and a linear scan rejecting a duplicate *name* case-insensitively. There is no central authority: the comment points at a PostgreSQL wiki page where extension authors reserve an id by convention, and `RM_EXPERIMENTAL_ID` is 128 for development. Two extensions that both grabbed id 140 and are both in `shared_preload_libraries` get a startup error; two that are not loaded together silently produce WAL the other cannot read.

---

## §4 — What `pg_walinspect` is actually showing you

`pg_get_wal_resource_managers()` (rmgr.c L140–L161) is a thin SRF over the table — `rm_id`, `rm_name`, `rm_builtin` from `RmgrIdIsBuiltin` — and it reads live state, so a loaded custom rmgr appears in it. That makes it the right diagnostic for "can this server read that WAL?".

`pg_get_wal_records_info()`'s columns map onto the format exactly, and knowing the mapping is what makes it readable:

| column | where it comes from |
|---|---|
| `record_length` | `xl_tot_len` verbatim |
| `main_data_length` | the `DATA_SHORT`/`DATA_LONG` length |
| `fpi_length` | sum of `bimg_len` over blocks with `HAS_IMAGE` |
| `prev_lsn` | `xl_prev` |
| `record_type` | `rm_identify(xl_info)` |
| `resource_manager` | `RmgrTable[xl_rmid].rm_name` |
| `block_ref` | `rm_desc` output; `(FPW)`, `hole: offset/length` and `compression saved` are all rendered from the image header |

So `record_length − main_data_length − fpi_length` is *header bytes plus block data*, not a payload total — which is why the arithmetic in §Hands-On has to be done against raw bytes to actually close.

`RestoreBlockImage` (xlogreader.c L2073) is the other half of the hole trick, reinstating it on replay (L2167–L2172): copy `hole_offset` bytes, `MemSet` the hole to zero, copy the tail. The zeros are regenerated, never transmitted.

```mermaid
flowchart TB
  subgraph HDR["Fixed header &mdash; XLogRecord, exactly 24 bytes, MAXALIGNed in the segment"]
    direction TB
    H1["xl_tot_len (uint32) &middot; bytes 0-3<br/>whole record, header included"]
    H2["xl_xid (TransactionId) &middot; 4-7"]
    H3["xl_prev (XLogRecPtr) &middot; 8-15<br/>LSN of the PREVIOUS record"]
    H4["xl_info (uint8) &middot; 16<br/>low nibble XLR_INFO_MASK 0x0F,<br/>high nibble is the rmgr's own"]
    H5["xl_rmid (RmgrId, uint8) &middot; 17"]
    H6["2 pad bytes &middot; 18-19<br/>zeroed, and they are inside the CRC"]
    H7["xl_crc (pg_crc32c) &middot; 20-23"]
    H1 --> H2 --> H3 --> H4 --> H5 --> H6 --> H7
  end
  subgraph FRAG["Fragment headers &mdash; unaligned, each starts with one id byte"]
    direction TB
    F1["id 0..32 = XLogRecordBlockHeader (4 bytes)<br/>id, fork_flags, data_length<br/>then, in this order:"]
    F2["+ XLogRecordBlockImageHeader (5)<br/>if BKPBLOCK_HAS_IMAGE 0x10"]
    F3["+ XLogRecordBlockCompressHeader (2)<br/>ONLY if HAS_HOLE and COMPRESSED"]
    F4["+ RelFileLocator (12)<br/>unless BKPBLOCK_SAME_REL 0x80"]
    F5["+ BlockNumber (4), always"]
    F6["id 253 ORIGIN (3) &middot; id 252 TOPLEVEL_XID (5)"]
    F7["id 255 DATA_SHORT (2) &middot; id 254 DATA_LONG (5)<br/>the main-data header ENDS the header area"]
    F1 --> F2 --> F3 --> F4 --> F5 --> F6 --> F7
  end
  subgraph PAY["Payload &mdash; no ids, no lengths, position is everything"]
    direction TB
    P1["block data / page image for block 0,<br/>then block 1, ... in block_id order"]
    P2["main data last"]
    P1 --> P2
  end
  subgraph MEAS["Measured this run, byte-parsed out of pg_wal"]
    direction TB
    M1["no-FPI heap INSERT: 24 + 4+12+4 + 2 + 51 + 3 = 100"]
    M2["FPI, hole, uncompressed: 24 + 4+5+12+4 + 2 + 176 + 3 = 230<br/>HAS_IMAGE set, HAS_DATA NOT set, no CompressHeader"]
    M3["FPI, hole, pglz: 24 + 4+5+2+12+4 + 2 + 72 + 3 = 128<br/>CompressHeader appears, hole_length 8016 stored"]
    M1 --> M2 --> M3
  end
  H7 --> F1
  F7 --> P1
  P2 --> M1
```

```mermaid
flowchart TB
  subgraph GATE["Reader gates, in this exact order &mdash; nothing is believed before the CRC"]
    direction TB
    G1["ValidXLogRecordHeader (xlogreader.c L1142)"]
    G2["xl_tot_len &lt; SizeOfXLogRecord ?<br/>reject: invalid record length (L1146)"]
    G3["RmgrIdIsValid(xl_rmid) ?<br/>reject: invalid resource manager ID (L1154)<br/>valid = 0..21 builtin OR 128..255 custom;<br/>ids 22..127 are rejected HERE, not by the table"]
    G4["xl_prev matches?<br/>sequential: must EQUAL PrevRecPtr (L1183)<br/>random access: only xl_prev &lt; RecPtr (L1167)"]
    G5["ValidXLogRecord (L1208): CRC over<br/>body first, then bytes 0..19 of the header"]
    G1 --> G2 --> G3 --> G4 --> G5
  end
  subgraph DEC["DecodeXLogRecord (L1679) &mdash; the loop that has no terminator byte"]
    direction TB
    D1["while (remaining) &gt; datatotal:<br/>read one id byte, dispatch on it"]
    D2["every fragment ADDS its length to datatotal:<br/>data_length, bimg_len, main_data_len"]
    D3["loop ends when the bytes left EQUAL<br/>datatotal &mdash; the payload is what remains"]
    D1 --> D2 --> D3
  end
  subgraph DISP["Dispatch &mdash; xl_rmid indexes a table, xl_info selects within it"]
    direction TB
    R1["RmgrTable[256], rmgr.c L41<br/>built by #include-ing rmgrlist.h<br/>through a redefined PG_RMGR macro"]
    R2["slot populated? RmgrIdExists tests rm_name != NULL<br/>22 builtin ids 0..21, custom 128..255"]
    R3["rm_redo &middot; rm_desc &middot; rm_identify<br/>rm_startup &middot; rm_cleanup &middot; rm_mask &middot; rm_decode"]
    R4["unregistered id: RmgrNotFound ERRORs and<br/>hints at shared_preload_libraries (L82)"]
    R1 --> R2 --> R3
    R2 --> R4
  end
  G5 --> D1
  D3 --> R1
```

---

## Hands-On

All of this runs against the container's cluster. Start it first — `pg_lsclusters` showed `16 main` down, and `pg_ctlcluster 16 main start` as root brought it up in under two seconds. `wal_compression` was `off`, `full_page_writes` `on`, `wal_level` `replica`, `block_size` 8192, all at `source = 'default'`. **No `postgresql.conf` edit and no restart is needed for any of this** — the third run in a row that is true.

```sql
create extension if not exists pg_walinspect;
create extension if not exists pageinspect;
```

### E1 — Produce one FPI record and one clean record, deliberately

Trap 7b is the whole trick: `CHECKPOINT` *before* the DML, so the first insert carries the image and the second does not.

```sql
drop table if exists wrec;
create table wrec(id int, pad text) with (autovacuum_enabled=off, fillfactor=100);
insert into wrec values (1, repeat('a',40));
checkpoint;                                    -- sets RedoRecPtr past the page's LSN
select pg_current_wal_insert_lsn() as la \gset
insert into wrec values (2, repeat('b',40));   -- first touch since checkpoint -> FPI
insert into wrec values (3, repeat('c',40));   -- same page, already logged -> no FPI
select pg_current_wal_insert_lsn() as lb \gset
insert into wrec values (4, repeat('d',40));
checkpoint;                                    -- flush, so pg_walinspect can read the range
select start_lsn, prev_lsn, xid, resource_manager, record_type,
       record_length, main_data_length, fpi_length, block_ref
from pg_get_wal_records_info(:'la', :'lb');
```

Observed:

```
 start_lsn | prev_lsn  | xid | resource_manager | record_type | record_length | main_data_length | fpi_length |  block_ref
-----------+-----------+-----+------------------+-------------+---------------+------------------+------------+-------------
 0/15D54F0 | 0/15D5478 | 751 | Heap             | INSERT      |           230 |                3 |        176 | blkref #0: rel 1663/5/16445 fork main blk 0 (FPW); hole: offset: 32, length: 8016
 0/15D55D8 | 0/15D54F0 | 751 | Transaction      | COMMIT      |            34 |                8 |          0 |
 0/15D5600 | 0/15D55D8 | 752 | Heap             | INSERT      |           100 |                3 |          0 | blkref #0: rel 1663/5/16445 fork main blk 0
 0/15D5668 | 0/15D5600 | 752 | Transaction      | COMMIT      |            34 |                8 |          0 |
```

**What to look for.** Three things, and all three are the lesson:

1. **The same statement costs 230 bytes or 100 bytes depending only on checkpoint timing.** 2.3× for an identical insert.
2. **`prev_lsn` chains exactly.** `0/15D5478 → 0/15D54F0 → 0/15D55D8 → 0/15D5600 → 0/15D5668`: each record's `prev_lsn` is the previous record's `start_lsn`. That is the invariant `ValidXLogRecordHeader` L1183 enforces on every sequential read, verified here from the outside.
3. **`hole: offset: 32, length: 8016`.** At FPI time the page held 2 tuples, so `pd_lower = 24 + 2*4 = 32` and `pd_upper = 8192 − 2*72 = 8048`; `hole_offset` is `pd_lower` and the hole runs to `pd_upper`. Confirm the tuple geometry with `select lp, lp_off, lp_len, t_hoff from heap_page_items(get_raw_page('wrec','main',0))` — four rows of `lp_len = 69`, `t_hoff = 24`, `lp_off` descending by 72.

### E2 — Parse the raw bytes out of `pg_wal` and make the arithmetic close

This is the exercise that makes the format real. `pg_walinspect` is an interpretation; the bytes are the fact.

An LSN maps to a file position directly: segment = `LSN / 16MB`, offset in segment = `LSN % 16MB`. The only subtlety is that each 8 kB WAL page starts with a header that is **not** part of any record — `SizeOfXLogShortPHD` 24 bytes, or 40 on the first page of a segment — so a reader must skip it and a record can straddle pages.

```python
SEG = 16*1024*1024; BLCKSZ = 8192; SHORT_PHD = 24; LONG_PHD = 40

def read_at(path, L, n):          # n logical record bytes starting at LSN L
    out = b''; f = open(path,'rb')
    while n > 0:
        off  = L % SEG
        pg   = (off // BLCKSZ) * BLCKSZ
        inpg = off % BLCKSZ
        hdr  = LONG_PHD if pg == 0 else SHORT_PHD
        if inpg < hdr: inpg = hdr
        take = min(BLCKSZ - inpg, n)
        f.seek(pg + inpg); out += f.read(take)
        n -= take; L += take
        if n > 0 and L % BLCKSZ: L = (L//BLCKSZ + 1) * BLCKSZ
    return out
```

Then unpack the 24-byte header with `struct.unpack_from('<IIQBB', b, 0)` plus `'<I'` at offset 20, and walk fragments **under the `while (tot - p) > datatotal` condition** from §2. Get the file name with `select pg_walfile_name('0/15D5600')`.

For the no-FPI record at `0/15D5600`, length 100, the first 48 bytes are:

```
64 00 00 00 f0 02 00 00 d8 55 5d 01 00 00 00 00 00 0a 00 00 b5 f9 93 82 00 20 33 00 7f 06 00 00 ...
└── xl_tot_len ──┘ └─ xl_xid ─┘ └──────── xl_prev ────────┘ │  │  └pad┘ └── xl_crc ──┘ │  │  └len┘
                                                       xl_info  xl_rmid              id  fork_flags
```

read out as:

```
XLogRecord (24 bytes)
  xl_tot_len = 100            xl_xid = 752        xl_prev = 0/15D55D8
  xl_info    = 0x00           xl_rmid = 10        pad = 00 00        xl_crc = 0x8293f9b5

fragments:
  @ 24 id=0  XLogRecordBlockHeader fork=0 fork_flags=0x20 [HAS_DATA] data_length=51
       +RelFileLocator spc=1663 db=5 rel=16445 (12 bytes)
       +BlockNumber=0 (4 bytes)
  @ 44 id=255 XLR_BLOCK_ID_DATA_SHORT  main_data_len=3

  header area ends @46 ; payload = 54 bytes = datatotal 54
  check: 24 + 22 header + 54 payload = 100  (xl_tot_len 100) -> EXACT
```

**What to look for.**

- **`xl_rmid = 10` is `RM_HEAP_ID`** — the eleventh `PG_RMGR` line, `rmgrlist.h` L38. Cross-check it against `select rm_id, rm_name from pg_get_wal_resource_managers() order by rm_id`, which returns 22 rows whose ids are exactly `line − 28`. The on-disk byte and the header's line ordering are the same fact.
- **`xl_info = 0x00` is `XLOG_HEAP_INSERT`** — the rmgr nibble is zero, which is why `record_type` printed `INSERT`.
- **No `BKPBLOCK_SAME_REL`**, so the 12-byte `RelFileLocator` is present: `1663/5/16445` matches `block_ref`'s `rel 1663/5/16445` exactly.
- **The 51 bytes of block data resolve exactly, and the resolution is a trap worth knowing.** From the local tree: `SizeOfHeapHeader` is 5 (`heapam_xlog.h` L144–L151: two `uint16`s and a `uint8`), and `heap_insert` registers the tuple from `SizeofHeapTupleHeader` onwards (`heapam.c` L2028, L2031–L2032). `SizeofHeapTupleHeader` is `offsetof(HeapTupleHeaderData, t_bits)` = **23**, *not* `t_hoff` = 24. With `lp_len = 69`: 5 + (69 − 23) = **51**. The WAL carries one byte of alignment padding that the page's `t_hoff` skips over — so a WAL payload is not the same shape as the tuple on the page, and guessing 50 from `t_hoff` is wrong.
- **Now break it on purpose.** Drop the `> datatotal` condition and keep reading id bytes. The first payload byte, 51, is a legal block id, and the bytes after it decode into a confident fabrication: block id 2, `data_length` 2050, relation `1667457891`. A format with no terminator punishes an optimistic parser with plausible garbage rather than an error.

### E3 — Make the compress header appear

```sql
drop table if exists wcmp;
create table wcmp(id int, pad text) with (autovacuum_enabled=off, fillfactor=100);
insert into wcmp values (1, repeat('a',40));
set wal_compression = pglz;         -- PGC_SUSET, session-local; no ALTER SYSTEM needed
checkpoint;
select pg_current_wal_insert_lsn() as lc \gset
insert into wcmp values (2, repeat('b',40));
select pg_current_wal_insert_lsn() as ld \gset
insert into wcmp values (9, 'flush');
checkpoint;
```

`pg_walinspect` reports `record_length` 128, `fpi_length` 72, and `hole: offset: 32, length: 8016, compression saved: 104, method: pglz`. The byte parse shows what changed:

```
  @ 24 id=0  XLogRecordBlockHeader fork=0 fork_flags=0x10 [HAS_IMAGE] data_length=0
       +ImageHeader length=72 hole_offset=32 bimg_info=0x07 [HAS_HOLE,APPLY,PGLZ]
       +CompressHeader hole_length=8016
       +RelFileLocator spc=1663 db=5 rel=16450 (12 bytes)
       +BlockNumber=0 (4 bytes)
  @ 51 id=255 XLR_BLOCK_ID_DATA_SHORT  main_data_len=3
  check: 24 + 29 header + 75 payload = 128  (xl_tot_len 128) -> EXACT
```

**What to look for.** The header grew 27 → 29 bytes and `hole_length = 8016` is now *stored* rather than derived — the conditional field from §2, appearing exactly when `HAS_HOLE && COMPRESSED`. `compression saved: 104` is `176 − 72`. And the uncompressed FPI record from E1 has **no** CompressHeader at all despite having a hole, which is the asymmetry to internalise. Set `wal_compression` back by ending the session; verify with `select name, setting, source from pg_settings where name = 'wal_compression'` returning `off / default`.

### E4 — Confirm the ID space has a hole, from SQL

```sql
select count(*) as builtin, max(rm_id) as max_builtin
from pg_get_wal_resource_managers() where rm_builtin;
```

22 and 21. **What to look for:** `RM_MAX_BUILTIN_ID` = 21 and `RM_MIN_CUSTOM_ID` = 128 means ids **22..127 can never appear in valid WAL**, and `RmgrIdIsValid` rejects them at xlogreader.c L1154 before `RmgrTable` is indexed. A corrupt `xl_rmid` of 50 reports `invalid resource manager ID`; one of 130 reports `resource manager with ID 130 not registered` with a `shared_preload_libraries` hint. Two different failures, two different causes — corruption versus a missing extension — and the diagnostic value of knowing which is which is the reason for the gap.

---

## Where This Breaks Down

- **`xl_rmid` is a `uint8` and that is a wire-format commitment.** `rmgr.h` L19–L20 states that widening `RmgrId` "will affect the XLOG file format". 22 builtins and 128 custom slots on a byte means custom rmgr ids are allocated by *wiki page convention*, with no enforcement. Two extensions that both claimed 140 collide at load; worse, they produce mutually unreadable WAL if deployed separately. The format has no vendor-prefix escape.
- **`xl_prev` catches stale records only when you read sequentially.** In `randAccess` mode the check degrades to `xl_prev < RecPtr`, which a recycled segment's old record will usually satisfy. Random-access readers therefore lean entirely on the CRC plus the page header's `xlp_pageaddr`, and the torn-page guard the comment advertises is simply weaker there.
- **The CRC does not cover the hole, by design.** Zeros are regenerated on replay and never checksummed. A bug in `RestoreBlockImage`'s arithmetic, or an `hole_offset`/`hole_length` pair that passes the decoder's sanity checks but is wrong, corrupts a page in a way the record's own CRC cannot detect. The decoder does cross-check (`hole_offset == 0 || hole_length == 0 || bimg_len == BLCKSZ` is rejected when `HAS_HOLE`, L1828; the inverse at L1846), but those are consistency tests on three small integers, not integrity over the data.
- **FPI cost is driven by checkpoint timing, not by write volume**, and the 2.3× measured here understates it: a 230-byte record where 176 bytes are one page's image means a workload touching many pages just after a checkpoint can pay ~8 kB per page regardless of how little it changed. `wal_compression` trades CPU for that, and `XLogCompressBackupBlock` may decline after spending the CPU anyway.
- **`BKPBLOCK_SAME_REL` saves bytes only for runs.** It compares against the *immediately previous* block reference, so a record alternating between two relations gets nothing, and there is no dictionary beyond one entry.
- **`XLR_MAX_BLOCK_ID = 32` is a hard ceiling and sparse ids are penalised.** `DecodeXLogRecord`'s dense loop to `max_block_id` means an rmgr that uses id 31 alone pays for 32 slots, and one needing 33 block references cannot exist.
- **Nothing counts WAL per resource manager — instance 13 of this track's missing-counter thread.** `pg_stat_wal` has exactly `wal_records`, `wal_fpi`, `wal_bytes`, `wal_buffers_full`, `wal_write`, `wal_sync`, and the two time columns. There is **no per-rmgr breakdown**, so "which subsystem is producing my WAL — heap, btree, or vacuum?" cannot be answered from cumulative statistics at all; you must dump the segments with `pg_waldump` or scan them with `pg_walinspect`, both of which read files rather than counters and neither of which covers WAL already recycled. Worse for tuning: **nothing counts compression attempts that were declined** at xloginsert.c L998–L999. `wal_fpi` counts images, not images-we-paid-to-compress-and-then-stored-raw, so the one question that decides whether `wal_compression` earns its CPU — what fraction of attempts failed the `len + extra_bytes < orig_len` test — has no counter anywhere. Previous twelve: 09 `GetVictimBuffer` retries, 10 skipped cleanup locks, 11 wasted `DeadLockCheck`s, 12 multixact expansion, 13 declined group clog update, 14 `GetSnapshotDataReuse` hits, 15 declined hint bits, 16 subxid overflow, 17 `mXactCache` hit rate, 18 discarded freeze plans, 19 pass-2 page visits and WAL bytes, 20 serialization failures and granularity promotions.

## Further Study

- [PostgreSQL 16 documentation — WAL Internals](https://www.postgresql.org/docs/16/wal-internals.html) — the user-facing framing: LSNs, 16 MB segments divided into 8 kB pages, `--wal-segsize`, `--with-wal-blocksize`, and the `pg_control` → checkpoint record → REDO startup sequence that lesson 25 will take apart. It points at `access/xlogrecord.h` for the header and says no more, which is the gap this lesson fills.
- [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/README) — this track has opened it before for subtransactions; its WAL sections are the design rationale behind §1 and §2 and the right companion to lesson 22.
- [`xloginsert.c`'s `XLogRecordAssemble`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xloginsert.c#L535-L930) — read the whole function once. Lesson 22 covers the registration API that feeds it.
- [`xlogreader.c`'s `DecodeXLogRecord` and `RestoreBlockImage`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlogreader.c#L1679-L2184) — the consumer side in full, including the sanity checks §2 only sampled.

## Next Steps

1. **Lesson 22 — `XLogInsert`.** Take the registration API (`XLogRegisterBuffer`, `XLogRegisterBlock`, `XLogRegisterData`, `XLogRegisterBufData`, `XLogSetRecordFlags`), the `REGBUF_*` flags whose effects §2 observed from the outside, and the WAL insertion locks. `XLogEnsureRecordSpace` and the `fpw_lsn` out-parameter at xloginsert.c L610–L611 are the hooks into it.
2. **Lesson 23 should state where the SSI check falls relative to the WAL insert and the flush** — lesson 20's gift, still unspent, and now with §1's "the CRC is deferred because the address is not known yet" as the reason the ordering is observable at all.
3. **Measure the FPI cliff properly.** E1 showed 230 vs 100 on one page. The real question is the shape of the curve: WAL bytes against pages-touched-since-checkpoint, at a few `checkpoint_timeout` values, with and without `wal_compression`. Trap 7b makes it reproducible; `pg_stat_wal.wal_fpi` plus `wal_bytes` across a sleep makes it cheap.
4. **Quantify the declined-compression rate the hard way**, since no counter exists: `pg_waldump` a segment, sum `fpi_length` for records with `HAS_HOLE` set and no `method:`, and compare against the total. If the fraction is material, instance 13 has a number attached and the missing-counter write-up has its strongest case yet.
5. **The missing-counter contribution is now thirteen instances deep and still unwritten.** It was due before lesson 22. Writing it means posting to `pgsql-hackers`, which is outside what an unattended run should do on its own; it needs Aryant. The material is complete.

## Sources

Read at pinned commit `c0534eb02de050ac1035ad7b3ad7c3f02980f153` (upstream `REL_16_16`), each file blob-verified byte-identical to the local tree, and also against `REL_16_15` per the table in §0.

| File | Read for |
|---|---|
| [`src/include/access/xlogrecord.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/xlogrecord.h) | the whole on-disk format: `XLogRecord`, the three block headers, every flag, the id space |
| [`src/include/access/rmgrlist.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/rmgrlist.h) | the 22 `PG_RMGR` lines and the callback distribution |
| [`src/include/access/rmgr.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/rmgr.h) | the enum trick and the builtin/custom id ranges |
| [`src/include/access/xlog_internal.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/xlog_internal.h) | `RmgrData` and `RmgrIdExists` |
| [`src/backend/access/transam/rmgr.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/rmgr.c) | `RmgrTable`'s construction, `RegisterCustomRmgr`, the SRF |
| [`src/backend/access/transam/xloginsert.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xloginsert.c) | the writer: FPI decision, hole handling, CRC order, size cap |
| [`src/backend/access/transam/xlogreader.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlogreader.c) | the reader: validation gates, the decode loop, image restore |
| [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/README) | design context, re-read from an earlier lesson |
| `src/include/access/heapam_xlog.h`, `src/include/access/htup_details.h`, `src/backend/access/heap/heapam.c` | the 51-byte resolution. **Local tree only** — `htup_details.h` differs between the two tags (`e01f4f35` at 16.15, `77462b50` at 16.16), so no permalink with line numbers is cited for it |

- [PostgreSQL 16 documentation — WAL Internals](https://www.postgresql.org/docs/16/wal-internals.html)
- Upstream commits identified this run for the one divergent file: [`4c271dc2`](https://github.com/postgres/postgres/commit/4c271dc216065c8e6c99ba3097e831e6ef6cd9e1) and [`bcb9d905`](https://github.com/postgres/postgres/commit/bcb9d90519a80d62b0759f0ffddd31d1415a231d).
- All measurements from the container's `postgresql-16` cluster, `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`, defaults except the session-local `wal_compression` of E3.

## Takeaways

- **A WAL record is 24 bytes of header, a chain of self-describing fragment headers, and an undelimited payload whose boundaries are implied by lengths already read.** There is no terminator. `DecodeXLogRecord` stops when the bytes remaining equal the payload it has been promised, and a parser that ignores that reads payload as structure and gets plausible garbage.
- **`xl_prev` exists for torn pages, not navigation.** A recycled segment's old record can have a valid header and a valid CRC; only the prev-link proves it is not the record that follows the one you just read — and only on sequential reads.
- **The CRC is computed body-then-header because the record's address is not known when its content is built.** The writer and reader agree on that unusual order byte-for-byte.
- **The FPI hole is a two-mode field.** Uncompressed, `hole_length` is derived from `BLCKSZ − length`; compressed, that subtraction breaks and a 2-byte `CompressHeader` appears. Measured: 27-byte header without it, 29 with.
- **An image suppresses the per-block data** (`needs_data = !needs_backup`), so the same insert is 230 bytes with an FPI and 100 without — a 2.3× swing decided by checkpoint timing alone.
- **The order of lines in `rmgrlist.h` is the wire protocol.** The file is included twice with `PG_RMGR` redefined, once to number an enum and once to populate a 256-slot table of function pointers, which is why `xl_rmid = 10` on disk and `rmgrlist.h` line 38 are the same fact.
- **The rmgr id space has a deliberate hole at 22..127**, and it buys a diagnostic distinction: out of range means corruption, in the custom range but unregistered means a missing extension.
- **The WAL payload is not shaped like the tuple on the page.** `heap_insert` logs from `SizeofHeapTupleHeader` = `offsetof(t_bits)` = 23, not from `t_hoff` = 24, so the record carries an alignment byte the page skips. 5 + (69 − 23) = 51, and reasoning from `t_hoff` gives the wrong answer.
