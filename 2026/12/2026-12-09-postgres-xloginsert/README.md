<!--
entry-meta
date: 2026-12-09
type: lesson
track: PostgreSQL
lesson: 22
category: Database Internals
title: XLogInsert: the construction working area, the full-page-image decision, and the eight insertion locks
slug: postgres-xloginsert
-->

# `XLogInsert`: the construction working area, the full-page-image decision, and the eight insertion locks

**2026-12-09 · PostgreSQL Track · Lesson 22 of 35**

## Where This Fits

- **[Lesson 21](../2026-12-08-postgres-wal-record/README.md) established the output**: `XLogRecord`'s 24-byte header field by field, the block-reference headers, the two-mode `hole_length`, the fragment loop with no terminator, and the resource-manager table. Three records were hand-parsed out of `pg_wal` with the arithmetic closing exactly (100, 230, 128 bytes). It read `xloginsert.c` only far enough to see what `XLogRecordAssemble` emits.
- **This lesson is the writer side**: the per-backend working area that `XLogRegisterBuffer`, `XLogRegisterBlock`, `XLogRegisterData` and `XLogRegisterBufData` fill in; the `REGBUF_*` flags and the two booleans (`needs_backup`, `needs_data`) they feed; where the backend's `RedoRecPtr` comes from, when its copy is stale, and the recheck-and-retry that makes a stale copy safe; and the two-step reservation-then-copy protocol guarded by one spinlock and eight `WALInsertLock`s.
- **It sets up lesson 23** (`XLogFlush`, `synchronous_commit`, group commit): `WaitXLogInsertionsToFinish` — read here as the consumer of `insertingAt` — is the bridge from insertion to flushing, and `WALWriteLock` is the lock immediately downstream of the eight read today. Lesson 24 (checkpoints) owns where `Insert->RedoRecPtr` is *set*; today only shows where it is *read*.

## Version pair and source provenance

**The source package moved again, and the running binary is now a different minor release from the tree.** `apt-cache policy postgresql-16` after `apt-get update`:

```
Installed: 16.15-0ubuntu0.24.04.1
Candidate: 16.16-0ubuntu0.24.04.1
```

`apt-get source postgresql-16=16.15-0ubuntu0.24.04.1` still fails with `E: Can not find version` — the 16.15 source is gone from the archive, exactly as lesson 21 found. So **every cited file is blob-compared against both upstream tags** (`REL_16_16` = `c0534eb02de050ac1035ad7b3ad7c3f02980f153`, `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b`), computing `sha1("blob <len>\0" + bytes)` on the local tree and reading upstream's SHAs out of directory listings.

| File | local 16.16 blob | `REL_16_16` | `REL_16_15` | line numbers valid for the running 16.15 binary? |
|---|---|---|---|---|
| `access/transam/xloginsert.c` | `258cbd70` | `258cbd70` | `258cbd70` | **yes, exactly** |
| `access/transam/README` | `6de23787` | `6de23787` | `6de23787` | **yes, exactly** |
| `include/access/xloginsert.h` | `31785dc5` | `31785dc5` | `31785dc5` | **yes, exactly** |
| `include/access/xlogrecord.h` | `f355e08e` | — | `f355e08e` | **yes, exactly** |
| `include/access/xlog.h` | `287b8af4` | — | `287b8af4` | **yes, exactly** |
| `storage/lmgr/lwlock.c` | `59bbec7d` | `59bbec7d` | `59bbec7d` | **yes, exactly** |
| `access/hash/hashovfl.c` | `39bb2cb9` | `39bb2cb9` | — | 16.16 listing only; not re-listed at 16.15 |
| `access/transam/xlog.c` | `a3aa997b` | `a3aa997b` | `d9a2ce5e` | **no — add 1, see below** |

**`xloginsert.c` is byte-identical at both tags**, so every line number for the registration API, the flag decisions and `XLogRecordAssemble` in this entry describes the binary that ran the measurements. `xlog.c` differs, and this run pinned the difference exactly rather than hand-waving it: `list_commits` on that path shows the newest commit touching it is `2a04624d` at `REL_16_15` and `889df21e` at `REL_16_16`, so **exactly two backpatched commits separate them**:

| Commit | xlog.c change | hunk lines (old file) | above `XLogInsertRecord`? |
|---|---|---|---|
| `f0089b76` — fix checkpointer restartpoint assertion failure | +4 / &minus;3 | 5410, 7426 | no |
| `889df21e` — remove unused global variables | +0 / &minus;9 | 631, 2460, 2494, 2871, 5350 (&times;2), 5833, 7338, 8131 | **one line: 631** |

The single relevant deletion is `static TimeLineID LocalMinRecoveryPointTLI;` in the globals block. Everything else is in recovery and restartpoint code, far below. So: **for any `xlog.c` line number in this entry, add 1 to get the line in the running 16.15 binary.** `XLogInsertRecord` begins at 16.16 line 732, which is line 733 in 16.15.

None of the 14 patches in `debian/patches/series` touches `xloginsert.c`, `xlog.c`, `lwlock.c`, `xloginsert.h` or `xlogrecord.h`. The Part VI boundary re-audit is still due at lesson 28.

---

## 1. The construction working area is per-backend, static, and allocated once

Everything between `XLogBeginInsert()` and `XLogInsert()` accumulates into **file-scope statics in `xloginsert.c`**. There is no handle, no context object, no re-entrancy: one WAL record is under construction per backend at a time, and `begininsert_called` (L133) is the whole concurrency control.

| Static | Line | What it holds |
|---|---|---|
| `registered_buffers` | L90 | array of `registered_buffer`, indexed by `block_id` |
| `max_registered_buffers` | L91 | allocated length of that array |
| `max_registered_block_id` | L92 | highest `block_id` + 1 registered so far |
| `mainrdata_head` / `mainrdata_last` | L99-L100 | head and tail of the main-data `XLogRecData` chain |
| `mainrdata_len` | L101 | running total of main-data bytes |
| `curinsert_flags` | L104 | `XLOG_INCLUDE_ORIGIN` / `XLOG_MARK_UNIMPORTANT` |
| `rdatas` / `num_rdatas` / `max_rdatas` | L129-L131 | the pool of `XLogRecData` cells every registration draws from |
| `hdr_scratch` | L117 | MAXALIGNed, zero-padded buffer the headers are built into |
| `begininsert_called` | L133 | the only guard against nesting |

`registered_buffer` (L69-L88) is the interesting one, because its last member dominates it:

```c
typedef struct
{
    bool        in_use;
    uint8       flags;              /* REGBUF_* flags */
    RelFileLocator rlocator;
    ForkNumber  forkno;
    BlockNumber block;
    Page        page;               /* page content */
    uint32      rdata_len;          /* total length of data in rdata chain */
    XLogRecData *rdata_head;
    XLogRecData *rdata_tail;
    XLogRecData bkp_rdatas[2];      /* used in XLogRecordAssemble() */
    char        compressed_page[COMPRESS_BUFSIZE];
} registered_buffer;
```

`COMPRESS_BUFSIZE` (L64) is `Max(Max(PGLZ_MAX_BLCKSZ, LZ4_MAX_BLCKSZ), ZSTD_MAX_BLCKSZ)`. `pg_config --configure` on this build reports `--with-lz4` and `--with-zstd`, so all three are live: `PGLZ_MAX_OUTPUT(8192)` = 8,196, `LZ4_COMPRESSBOUND(8192)` = 8,240, `ZSTD_COMPRESSBOUND(8192)` = 8,284. **The largest wins, so every slot carries an 8,284-byte scratch area whether or not `wal_compression` is ever turned on.**

`InitXLogInsert` (L1336) allocates the arrays once per backend, in a dedicated memory context named `"WAL record construction"`, sized from the two constants in `xloginsert.h`:

```c
registered_buffers = MemoryContextAllocZero(xloginsert_cxt,
        sizeof(registered_buffer) * (XLR_NORMAL_MAX_BLOCK_ID + 1));   /* 4 + 1 = 5 slots */
rdatas = MemoryContextAlloc(xloginsert_cxt,
        sizeof(XLogRecData) * XLR_NORMAL_RDATAS);                      /* 20 cells */
```

### E1 — the working area is measurable, and `XLogEnsureRecordSpace` grows it

That context is visible in `pg_backend_memory_contexts`, so the working area can be weighed directly. In one fresh backend:

```
-- fresh backend, before any WAL insert
WAL record construction | total 50200 | used 43824 | free 6376
-- after one heap INSERT (still 5 slots)
WAL record construction | total 50200 | used 43824 | free 6376
```

Two facts fall out. First, the context is **already populated before the first `XLogInsert`** — `InitXLogInsert` runs from `BaseInit`, not lazily on first use, so ~49 KB per backend is spent whether the backend ever writes WAL or not. Second, 5 slots account for almost all of it: `sizeof(registered_buffer)` is the 104-byte prefix plus the 8,284-byte scratch, padded to **8,392 bytes**, and 5 × 8,392 = 41,960 of the 43,824 used bytes. The remaining ~1.9 KB is the 20-cell `rdatas` array (480 bytes) and `hdr_scratch` (`HEADER_SCRATCH_SIZE` = 24 + 27×33 + 5 + 3 + 5 = 928 bytes), each rounded up to an allocation chunk.

Now the same backend runs a path that needs more than five block references. `XLogEnsureRecordSpace(max_block_id, ndatas)` (L176) `repalloc`s both arrays:

```
A5 | total 50200 | used 43824     -- after a heap INSERT
B7 | total 83368 | used 68328     -- after VACUUM drove a hash overflow-page squeeze
```

The jump is **+33,168 total / +24,504 used in a single backend**, and it is permanent for the life of the connection: `XLogResetInsertion` (L223) clears `in_use` flags and counters but never shrinks the arrays. Two extra `registered_buffer` slots are 16,784 bytes of that; the rest is the `rdatas` array growing from 20 cells to roughly 356, which is what `XLogEnsureRecordSpace(HASH_XLOG_FREE_OVFL_BUFS, 4 + nitups)` asked for with `nitups` index tuples being moved.

Three guards bound all of this:

- `XLogEnsureRecordSpace` asserts `CritSectionCount == 0` (L186) — it must be called **before** `START_CRIT_SECTION()`, because a `repalloc` failure inside a critical section is a PANIC. The `hashovfl.c` call site sits exactly one statement above `START_CRIT_SECTION()`.
- `max_block_id > XLR_MAX_BLOCK_ID` (32) is a hard `elog(ERROR, "maximum number of WAL record block references exceeded")` at L195.
- Registering past the allocated array without having called `XLogEnsureRecordSpace` is `elog(ERROR, "too many registered buffers")` — L254 in `XLogRegisterBuffer`, L307 in `XLogRegisterBlock`.

### What each registration call actually does

| Call | Line | Effect |
|---|---|---|
| `XLogBeginInsert` | L150 | asserts the area is clean, refuses during recovery (`XLogInsertAllowed`), sets `begininsert_called` |
| `XLogRegisterBuffer` | L243 | `BufferGetTag` fills `rlocator`/`forkno`/`block`; stores `BufferGetPage(buffer)` and the flags; bumps `max_registered_block_id` |
| `XLogRegisterBlock` | L296 | same, but the caller supplies the locator/block/page directly — for pages not in shared buffers |
| `XLogRegisterData` | L351 | takes a cell from `rdatas`, appends it to the main-data chain, adds to `mainrdata_len` |
| `XLogRegisterBufData` | L392 | takes a cell from `rdatas`, appends to **that block's** chain, adds to `regbuf->rdata_len` |
| `XLogSetRecordFlags` | L443 | `curinsert_flags \|= flags` |

Three details that bite:

- **`XLogRegisterBuffer` copies the page *pointer*, not the page.** The buffer must stay pinned and exclusive-locked until `XLogInsert` returns, because the assembly reads the page content later, possibly twice (once per retry).
- **Per-block data is capped at 65,535 bytes**, checked at L416, because `XLogRecordBlockHeader.data_length` is a `uint16`. Main data is not capped there — it is a `uint64` running total, bounded instead by `XLogRecordMaxSize`.
- **`block_id`s need not be contiguous.** `XLogRecordAssemble` loops `0 .. max_registered_block_id` and `continue`s on `!regbuf->in_use` (L588-L589). Gaps are normal and show up in real WAL, as the next section demonstrates.

```mermaid
flowchart LR
  subgraph CALLER["caller, inside START_CRIT_SECTION"]
    direction TB
    C1["XLogBeginInsert()"]
    C2["XLogRegisterBuffer(1, wbuf, REGBUF_STANDARD)"]
    C3["XLogRegisterBufData(1, itups, n)"]
    C4["XLogRegisterData(&xlrec, len)"]
    C5["XLogInsert(RM_HASH_ID, info)"]
  end
  subgraph AREA["per-backend statics in xloginsert.c"]
    direction TB
    RB["registered_buffers[0..max_registered_buffers&minus;1]<br/>8,392 bytes each, 5 by default"]
    RBS["slot 1: in_use, flags, rlocator, forkno,<br/>block, page ptr, rdata_len, rdata chain"]
    RD["rdatas[0..max_rdatas&minus;1]<br/>XLogRecData cells, 20 by default"]
    MD["mainrdata_head &rarr; ... &rarr; mainrdata_last<br/>mainrdata_len"]
    HS["hdr_scratch, 928 bytes, MAXALIGNed"]
  end
  subgraph OUT["XLogRecordAssemble output"]
    direction TB
    O1["hdr_rdt: XLogRecord + block headers<br/>+ main-data header, built in hdr_scratch"]
    O2["chained rdatas: per-block data,<br/>page images, main data"]
  end
  C1 --> RB
  C2 --> RBS
  C3 --> RD
  C4 --> MD
  RD --> RBS
  RD --> MD
  C5 --> O1
  RBS --> O2
  MD --> O2
  HS --> O1
```

---

## 2. `REGBUF_*` flags collapse into two booleans, and you can see both in the bytes

`XLogRecordAssemble` turns each in-use slot into `needs_backup` (take a full-page image?) and `needs_data` (include this block's registered data?). The whole decision is 30 lines, L591-L622:

```c
if (regbuf->flags & REGBUF_FORCE_IMAGE)     needs_backup = true;
else if (regbuf->flags & REGBUF_NO_IMAGE)   needs_backup = false;
else if (!doPageWrites)                     needs_backup = false;
else {
    XLogRecPtr page_lsn = PageGetLSN(regbuf->page);
    needs_backup = (page_lsn <= RedoRecPtr);           /* L607 */
    if (!needs_backup) {
        if (*fpw_lsn == InvalidXLogRecPtr || page_lsn < *fpw_lsn)
            *fpw_lsn = page_lsn;                       /* L612-L613 */
    }
}

if (regbuf->rdata_len == 0)                          needs_data = false;
else if ((regbuf->flags & REGBUF_KEEP_DATA) != 0)    needs_data = true;
else                                                 needs_data = !needs_backup;   /* L621 */
```

| Flag | Value | Effect |
|---|---|---|
| `REGBUF_FORCE_IMAGE` | `0x01` | image unconditionally; for an operation that rewrites most of the page |
| `REGBUF_NO_IMAGE` | `0x02` | never an image; only safe where torn pages do not matter |
| `REGBUF_WILL_INIT` | `0x04 \| 0x02` | implies `NO_IMAGE`, and sets `BKPBLOCK_WILL_INIT` (L628) so redo rebuilds the page from scratch — re-initialisation protects against torn pages the way an image does |
| `REGBUF_STANDARD` | `0x08` | page follows the standard layout, so the `pd_lower`..`pd_upper` hole is removed from the image |
| `REGBUF_KEEP_DATA` | `0x10` | keep the per-block data *even when* an image is taken |

Two things are worth stating plainly because they are easy to get backwards:

1. **`needs_data = !needs_backup` is the default**, so registering per-block data does **not** mean it will be in the record. If an image is taken, the data is dropped — redo will restore the page wholesale, so the delta is redundant. `REGBUF_KEEP_DATA` exists for the rmgrs that need the data for something other than page reconstruction.
2. **`include_image` is broader than `needs_backup`** (L634): `include_image = needs_backup || (info & XLR_CHECK_CONSISTENCY) != 0`. With `wal_consistency_checking` on, images are attached purely so redo can compare — and `BKPIMAGE_APPLY` is what tells replay whether to actually restore one.

### E2 — one real record type exercises almost all of it, and its bytes close exactly

`_hash_freeovflpage` in `hashovfl.c` is the best caller in the tree for this lesson: it calls `XLogEnsureRecordSpace`, uses **seven** block ids, mixes `REGBUF_STANDARD` with `REGBUF_NO_IMAGE`, and registers per-block data on blocks that may or may not get an image. Its registration block (hashovfl.c L657-L697):

```c
XLogBeginInsert();
XLogRegisterData((char *) &xlrec, SizeOfHashSqueezePage);              /* 12 bytes */
if (!xlrec.is_prim_bucket_same_wrt)
    XLogRegisterBuffer(0, bucketbuf, REGBUF_STANDARD | REGBUF_NO_IMAGE);
XLogRegisterBuffer(1, wbuf, REGBUF_STANDARD);
if (xlrec.ntups > 0) { XLogRegisterBufData(1, itup_offsets, ...); for (...) XLogRegisterBufData(1, itups[i], ...); }
XLogRegisterBuffer(2, ovflbuf, REGBUF_STANDARD);
if (BufferIsValid(prevbuf) && !xlrec.is_prev_bucket_same_wrt)
    XLogRegisterBuffer(3, prevbuf, REGBUF_STANDARD);
if (BufferIsValid(nextbuf)) XLogRegisterBuffer(4, nextbuf, REGBUF_STANDARD);
XLogRegisterBuffer(5, mapbuf, REGBUF_STANDARD);
XLogRegisterBufData(5, (char *) &bitmapbit, sizeof(uint32));           /* 4 bytes */
if (update_metap) {
    XLogRegisterBuffer(6, metabuf, REGBUF_STANDARD);
    XLogRegisterBufData(6, (char *) &metap->hashm_firstfree, sizeof(uint32));   /* 4 bytes */
}
recptr = XLogInsert(RM_HASH_ID, XLOG_HASH_SQUEEZE_PAGE);
```

Driving it — 8,000 rows all hashing to one key, so the bucket grows overflow pages, then deleting most of them and vacuuming — produced 14 `Hash/SQUEEZE_PAGE` records. Two of them, read out of `pg_get_wal_records_info`:

| | record A | record B |
|---|---|---|
| `record_length` | 17,050 | 143 |
| `main_data_length` | 12 | 12 |
| `fpi_length` | 16,940 | 40 |
| block refs present | #1, #2, **#3**, #5, #6 | #1, #2, #3, #5, #6 |
| images | #1 (hole 12), #2 (hole 8,152), #5 (hole 4,056), #6 (hole 3,608) | #2 only (hole 8,152) |

**`#0` and `#4` are absent and `#3` sits between present ids** — exactly the gap the `!in_use` skip at L588 permits. `#0` is missing because `is_prim_bucket_same_wrt` was true; `#4` because the freed page was at the end of its chain.

Both records' bytes close to the last one. Using lesson 21's sizes — `SizeOfXLogRecord` 24, `SizeOfXLogRecordBlockHeader` 4, `SizeOfXLogRecordBlockImageHeader` 5, `SizeOfXLogRecordDataHeaderShort` 2, `RelFileLocator` + `BlockNumber` 16 for the first block reference and 4 for each later one under `BKPBLOCK_SAME_REL`:

```
record A   24                                  XLogRecord
         + 4 +  5 + 16   = 25    block #1      header + image header + rel + blk
         + 4 +  5 +  4   = 13    block #2      SAME_REL
         + 4        +  4 =  8    block #3      no image
         + 4 +  5 +  4   = 13    block #5
         + 4 +  5 +  4   = 13    block #6
         + 2 + 12        = 14    main-data short header + payload
         ------------------------
                          110    structure
         + 8180 + 40 + 4136 + 4584 = 16,940    images: BLCKSZ &minus; hole_length, four of them
         ------------------------
                       17,050 = record_length   exact
```

```
record B   24 + 20 + 13 + 8 + 8 + 8 + 14 = 95  structure
         + 4 + 4                         =  8  per-block data for #5 and #6
         + 40                            = 40  one image (8192 &minus; 8152)
         ------------------------
                        143 = record_length    exact
```

**Compare the two and `needs_data = !needs_backup` is visible in bytes.** In record A, blocks #5 and #6 both got images, so the 4 bytes of `bitmapbit` and the 4 bytes of `hashm_firstfree` registered with `XLogRegisterBufData` were *dropped*; the record is 110 + images. In record B neither block got an image, so both 4-byte chunks are present and the structure is 95 + 8. Same code path, same registrations, eight bytes of difference decided entirely by whether the page had already been touched since the checkpoint.

The `ovflbuf` image in both records is worth a second look: `hole_length` 8,152 means the image is **40 bytes**. That page had just been through `_hash_pageinit`, so it is empty apart from its header and special space, and `REGBUF_STANDARD` strips everything between `pd_lower` and `pd_upper`. A full-page image of a freshly initialised page costs 40 bytes, not 8,192.

---

## 3. `RedoRecPtr` is a stale backend-local cache, and the retry loop is what makes that safe

This is the part lesson 21 could not reach. The full-page-image test at L607 compares the page's LSN against `RedoRecPtr` — and `RedoRecPtr` is **not** shared memory. It is a file-scope static in `xlog.c` (L277), with a companion `doPageWrites` (L290) whose comment says the thing out loud:

```c
/*
 * doPageWrites is this backend's local copy of (fullPageWrites ||
 * runningBackups > 0). ...
 * NB: Initially this is false, and there's no guarantee that it will be
 * initialized to any other value before it is first used. Any code that
 * makes use of it must recheck the value after obtaining a WALInsertLock,
 * and respond appropriately if it turns out that the previous value wasn't
 * accurate.
 */
```

`GetFullPageWriteInfo` (xlog.c L6081) hands those two statics back without taking any lock at all:

```c
void GetFullPageWriteInfo(XLogRecPtr *RedoRecPtr_p, bool *doPageWrites_p)
{ *RedoRecPtr_p = RedoRecPtr; *doPageWrites_p = doPageWrites; }
```

The authoritative value lives in `XLogCtl->Insert.RedoRecPtr` (xlog.c L440), protected by the insertion locks. A backend's copy is refreshed in exactly one place on the ordinary DML path — inside `XLogInsertRecord`, *after* the lock is held (xlog.c L818-L821):

```c
if (RedoRecPtr != Insert->RedoRecPtr)
{
    Assert(RedoRecPtr < Insert->RedoRecPtr);
    RedoRecPtr = Insert->RedoRecPtr;
}
doPageWrites = (Insert->fullPageWrites || Insert->runningBackups > 0);

if (doPageWrites &&
    (!prevDoPageWrites ||
     (fpw_lsn != InvalidXLogRecPtr && fpw_lsn <= RedoRecPtr)))
{
    /* Oops, some buffer now needs to be backed up that the caller didn't back up. Start over. */
    WALInsertLockRelease();
    END_CRIT_SECTION();
    return InvalidXLogRecPtr;
}
```

`GetRedoRecPtr()` (xlog.c L6051) also refreshes the local copy as a side effect, but its callers are few and none of them is on a plain heap insert: `XLogSaveBufferForHint` (xloginsert.c L1067, the `wal_log_hints`/checksums path), `nextval` (sequence.c L746), `rewriteheap.c`, `snapbuild.c`, `slot.c`, and two recovery sites. **On this cluster `data_checksums` and `wal_log_hints` are both `off`**, so even the hint-bit path cannot fire. For an ordinary `INSERT`, the backend's `RedoRecPtr` can only move inside `XLogInsertRecord`.

That makes `fpw_lsn` the whole safety mechanism. When assembly declines an image for a block, it records that block's LSN in `*fpw_lsn` (L612-L613), keeping the **lowest** such LSN. The record is then valid only on the assumption that `RedoRecPtr` was current. `XLogInsertRecord` rechecks that assumption under the lock and, if it was wrong, throws the assembled record away and returns `InvalidXLogRecPtr` — which `XLogInsert`'s `do { ... } while (EndPos == InvalidXLogRecPtr)` (xloginsert.c L491-L512) turns into a full re-assembly:

```c
do {
    GetFullPageWriteInfo(&RedoRecPtr, &doPageWrites);                  /* L505 */
    rdt = XLogRecordAssemble(rmid, info, RedoRecPtr, doPageWrites,
                             &fpw_lsn, &num_fpi, &topxid_included);
    EndPos = XLogInsertRecord(rdt, fpw_lsn, curinsert_flags, num_fpi, topxid_included);
} while (EndPos == InvalidXLogRecPtr);                                 /* L512 */
```

Note that the loop re-reads the statics at the top, so the second pass sees the value `XLogInsertRecord` just refreshed. The loop can only spin while checkpoints keep landing between assembly and lock acquisition; in practice it runs once, or twice just after a checkpoint.

### E3 — forcing the retry and watching the record grow 3.6×

Two sessions on an absolute timeline. Session A keeps one connection for the whole run so its `RedoRecPtr` cache is the thing under test; session B issues a `CHECKPOINT` in the middle. Table `t22` has `autovacuum_enabled=off, fillfactor=100` and all rows land on page 0.

| t | session A | session B |
|---|---|---|
| 0.0 | — | — |
| 0.6 | `insert (2)` then `insert (3)` | — |
| 1.8 | *(sleeping)* | `CHECKPOINT` |
| 2.8 | `insert (4)` then `insert (5)` | — |

`pg_get_wal_records_info` over the whole span:

| start_lsn | rmgr / type | record_length | fpi_length | block ref |
|---|---|---|---|---|
| `0/15C07F8` | Heap/INSERT | **150** | 96 | blk 0 **(FPW)**, hole 8,096 |
| `0/15C0890` | Transaction/COMMIT | 34 | 0 | |
| `0/15C08B8` | Heap/INSERT | **61** | 0 | blk 0 |
| `0/15C08F8` | Transaction/COMMIT | 34 | 0 | |
| `0/15C0920` | Standby/RUNNING_XACTS | 50 | 0 | |
| `0/15C0958` | **XLOG/CHECKPOINT_ONLINE** | 114 | 0 | |
| `0/15C09D0` | Heap/INSERT | **222** | 168 | blk 0 **(FPW)**, hole 8,024 |
| `0/15C0AB0` | Transaction/COMMIT | 34 | 0 | |
| `0/15C0AD8` | Heap/INSERT | **61** | 0 | blk 0 |
| `0/15C0B18` | Transaction/COMMIT | 34 | 0 | |

Read the four `Heap/INSERT`s in order:

1. **150 bytes, image.** First touch of page 0 after the setup checkpoint. `page_lsn <= RedoRecPtr`, so `needs_backup` on the first pass. No retry needed.
2. **61 bytes, no image.** `page_lsn` is now past `RedoRecPtr`, so no image and `fpw_lsn` = `page_lsn`. `XLogInsertRecord`'s recheck finds `RedoRecPtr` unchanged and `fpw_lsn > RedoRecPtr`, so the record stands.
3. **222 bytes, image — and this one is the retry.** Session A's cached `RedoRecPtr` was still the *old* checkpoint's value, so `XLogRecordAssemble` computed `needs_backup = false` and set `fpw_lsn = page_lsn`. Under the lock, `RedoRecPtr != Insert->RedoRecPtr` fired, the local copy advanced past `page_lsn`, `fpw_lsn <= RedoRecPtr` became true, and the record was discarded. The second pass took the image.
4. **61 bytes, no image.** Back to steady state with a fresh cache.

The retry is not directly observable — nothing counts it — but the record list closes the gap. The interval between `CHECKPOINT_ONLINE`'s end (`0/15C09D0`) and the third insert's start is **zero bytes**: the insert begins at exactly the LSN the checkpoint record ended at. Session A inserted nothing, read nothing from `GetRedoRecPtr`, and emitted no `XLOG_FPI_FOR_HINT` in between — with checksums and `wal_log_hints` off, it could not have. **So there is no path by which A's `RedoRecPtr` could have been fresh when assembly ran, and the image on that record can only have come from the recheck-and-retry.**

The cost is worth stating as a number: **the same `INSERT` statement produced a 61-byte record and a 222-byte record, a 3.6× difference**, decided by a checkpoint in another session that this backend had not yet noticed.

One aside from the same trace, since it surprised me: the first two records in the span (before `L0`) were `Heap2/PRUNE` on `pg_proc`, 7,376 and 7,744 bytes, carrying 15,000 bytes of images between them. The first catalog access after a checkpoint pays for opportunistic pruning of catalog pages at full-page-image prices. That is lesson 19's mechanism meeting lesson 22's accounting.

```mermaid
flowchart TB
  subgraph PASS["XLogInsert: the do-while, xloginsert.c L491-L512"]
    direction TB
    G["GetFullPageWriteInfo(): copy the backend-local<br/>RedoRecPtr and doPageWrites, no lock, may be stale"]
    A["XLogRecordAssemble(): per block,<br/>needs_backup = page_lsn &lt;= RedoRecPtr<br/>declined blocks set fpw_lsn = min(page_lsn)"]
    I["XLogInsertRecord(rdt, fpw_lsn, ...)"]
  end
  subgraph LOCKED["inside XLogInsertRecord, holding one WALInsertLock"]
    direction TB
    R["refresh: RedoRecPtr = Insert-&gt;RedoRecPtr<br/>doPageWrites = fullPageWrites or runningBackups &gt; 0"]
    Q{"doPageWrites and<br/>(not prevDoPageWrites or fpw_lsn &lt;= RedoRecPtr)?"}
    BAD["release lock, END_CRIT_SECTION,<br/>return InvalidXLogRecPtr"]
    OK["ReserveXLogInsertLocation, fill xl_prev,<br/>CRC the header, CopyXLogRecordToWAL"]
  end
  G --> A
  A --> I
  I --> R
  R --> Q
  Q -- "yes, our image decision was wrong" --> BAD
  Q -- "no" --> OK
  BAD -- "loop: re-read statics, re-assemble" --> G
  OK --> DONE["return EndPos, loop exits"]
```

---

## 4. Insertion is two steps: a spinlock for the space, one of eight locks for the copy

The comment at xlog.c L763-L794 is the design document, and it is worth reading as the contract:

> 1. Reserve the right amount of space from the WAL. The current head of reserved space is kept in `Insert->CurrBytePos`, and is protected by `insertpos_lck`.
> 2. Copy the record to the reserved WAL space. ... This can be done concurrently in multiple processes.
> ... Holding onto an insertion lock also protects `RedoRecPtr` and `fullPageWrites` from changing until the insertion is finished.

**Step 1, `ReserveXLogInsertLocation` (xlog.c L1047), is five assignments under a spinlock:**

```c
SpinLockAcquire(&Insert->insertpos_lck);
startbytepos = Insert->CurrBytePos;
endbytepos = startbytepos + size;        /* size = MAXALIGN(xl_tot_len) */
prevbytepos = Insert->PrevBytePos;
Insert->CurrBytePos = endbytepos;
Insert->PrevBytePos = startbytepos;
SpinLockRelease(&Insert->insertpos_lck);

*StartPos = XLogBytePosToRecPtr(startbytepos);
*EndPos   = XLogBytePosToEndRecPtr(endbytepos);
*PrevPtr  = XLogBytePosToRecPtr(prevbytepos);
```

The trick that keeps the critical section this short is the **"usable byte position"**: `CurrBytePos` counts only bytes that can hold record payload, excluding every WAL page header. Reserving X bytes is therefore literally `CurrBytePos += X`, and the conversion to an `XLogRecPtr` — which must account for the headers — happens *outside* the lock. `PrevBytePos` is how `xl_prev` gets filled: the reserver's own start becomes the next record's prev-link, which is why lesson 21 found the CRC computed body-first and header-last.

### E4 — the usable-byte mapping is visible in the LSN arithmetic

If the reservation is in header-free bytes, then for most records `end_lsn - start_lsn` equals `MAXALIGN(record_length)` exactly, and for a record that straddles a page boundary the LSN span must be larger by exactly one page header. Over 5,421 records in one 512 KB window of `pg_wal`:

| `(end_lsn - start_lsn) - MAXALIGN(record_length)` | records |
|---|---|
| 0 | **5,363** |
| 24 | **58** |

Twenty-four is `SizeOfXLogShortPHD`. Nothing else occurs. One of the 58:

```
start 0/1701FE0  end 0/1702040  Hash/INSERT  record_length 72  MAXALIGN 72  LSN span 96  extra 24
```

`0x1FE0` is 32 bytes short of the `0x2000` page boundary, so 32 bytes of the 72 land on this page and 40 go onto the next page after its 24-byte header: `0x2000 + 24 + 40 = 0x2040`. **The reservation was for 72 usable bytes; the record occupies 96 bytes of LSN space.** No 40-byte entries appeared because the window did not cross a segment boundary, where `SizeOfXLogLongPHD` would apply.

**Step 2, the copy, runs under one of eight locks.** `NUM_XLOGINSERT_LOCKS` is a compile-time `8` (xlog.c L154) — not a GUC. Each lock is a `WALInsertLock` (L378-L383) padded to `PG_CACHE_LINE_SIZE` in a `WALInsertLockPadded` union (L391-L395) so that neighbouring slots never share a cache line:

```c
typedef struct { LWLock lock; XLogRecPtr insertingAt; XLogRecPtr lastImportantAt; } WALInsertLock;
```

`WALInsertLockAcquire` (L1308) is deliberately not fair. It keeps a `static int lockToTry`, seeded from `MyProc->pgprocno % NUM_XLOGINSERT_LOCKS`, retries the same lock it used last time for cache affinity, and only advances `lockToTry` when the acquisition did **not** succeed immediately:

```c
immed = LWLockAcquire(&WALInsertLocks[MyLockNo].l.lock, LW_EXCLUSIVE);
if (!immed)
    lockToTry = (lockToTry + 1) % NUM_XLOGINSERT_LOCKS;
```

The `insertingAt` field is the progress indicator. A record that fits on one WAL page never touches it: `CopyXLogRecordToWAL` just `memcpy`s and the lock is released. A record that crosses a page boundary sets `xlp_rem_len` and `XLP_FIRST_IS_CONTRECORD` on the next page (xlog.c L1206-L1218), and any inserter that must *sleep* while holding an insertion lock calls `WALInsertLockUpdateInsertingAt` (L1408) first, so that a flusher is never blocked behind an inserter that is itself waiting. That is what `WaitXLogInsertionsToFinish` (L1441) consumes: it walks all eight locks and uses `LWLockWaitForVar` to wait either for the lock to be free or for `insertingAt` to pass `upto`. **This is the handoff to lesson 23** — the comment at L1434-L1439 states the ordering rule, that you must call it *before* taking `WALWriteLock`, or an inserter needing to evict a WAL buffer deadlocks against you.

`WALInsertLockAcquireExclusive` (L1353) takes all eight, and does something clever on the way: it sets `insertingAt = PG_UINT64_MAX` on the first seven so that nobody blocks waiting on them, leaving the eighth as the one that advertises real progress. Only `XLOG_SWITCH` uses it.

### E5 — eight locks against twelve inserters

Twelve concurrent sessions, each one statement inserting 250,000 rows into its own table, on a 2-vCPU host. An observer sampled `pg_stat_activity` every ~0.35 s:

| sample | state of the 12 client backends |
|---|---|
| s1 | **9 × `LWLock:WALInsert`**, 3 running |
| s2 | 6 × `LWLock:WALInsert`, 4 × `LWLock:WALWrite`, 1 running, 1 × `IO:DataFileExtend` |
| s3 | 6 × `LWLock:WALWrite`, 4 × `LWLock:WALInsert`, 2 running |
| s4 | 5 × `LWLock:WALInsert`, 5 × `LWLock:WALWrite`, 1 × `IO:WALSync` |

`pg_stat_wal` across the run: **3,000,014 records, 420,000,526 bytes** (140.0 bytes per record for a two-column row), and `wal_buffers_full` climbed by **45,824** — with `wal_buffers` at 512 pages (4 MB) and roughly 51,000 WAL pages produced, nearly every page had to wait for a buffer.

Two honest caveats on that table. First, **nine of twelve waiting on `WALInsert` is more than slot exhaustion alone explains**: with eight locks, only four backends should be queued. The affinity heuristic is the reason — a backend keeps returning to the lock it used last and only migrates after a failed attempt, so collisions persist for a while even when other slots are free. Second, **`wait_event = 'WALInsert'` conflates two different waits**: a backend queued in `LWLockAcquire` for an insertion lock, and a backend in `WaitXLogInsertionsToFinish` queued in `LWLockWaitForVar` on the same tranche — which a client backend reaches at commit, via `XLogFlush`. The counter cannot tell you which, and `pg_stat_wal` has no column for either.

### E6 — the xlog-switch holds all eight locks for the length of the segment remainder

`XLOG_SWITCH` is the one record that takes `WALInsertLockAcquireExclusive`, and it does not merely reserve the rest of the segment — `CopyXLogRecordToWAL` has to **fill** it, one page at a time, zeroing each page's header after `GetXLogBuffer` (xlog.c L1265-L1288), with all eight locks held throughout. Timing `pg_switch_wal()` at three different segment offsets:

| segment used before the switch | bytes left to fill | `pg_switch_wal()` |
|---|---|---|
| 376 bytes (`0/28000178`) | ~16.77 MB | **8.1 ms** |
| 14,445,928 bytes | ~2.33 MB | **1.1 ms** |
| 0 — already at a segment boundary | 0 | **0.0 ms** |

0.48 ms/MB in the first case, 0.47 ms/MB in the second: linear in the remainder. The third case is `ReserveXLogSwitch` (L1103) returning `false` — already at the start of a segment, so no space is reserved and nothing is written; the returned LSN was exactly `0/2A000000`.

What that costs an unrelated transaction: a single session ran 400,000 one-row inserts inside one transaction, timing each with `clock_timestamp()`, first alone and then alongside a loop of 18 `pg_switch_wal()` calls.

| | inserts | avg | **max** | inserts > 2 ms |
|---|---|---|---|---|
| baseline | 400,000 | 1.3 µs | **2.89 ms** | **2** |
| with concurrent switches | 400,000 | 1.6 µs | **11.92 ms** | **13** |

The mean barely moves — 1.3 µs to 1.6 µs. The tail moves 4.1×, and the count of inserts over 2 ms goes from 2 to 13. **An `archive_timeout`-driven forced switch on a quiet system is invisible in the average and shows up only in p99.9**, because during the zero-fill there is no insertion lock left to acquire.

```mermaid
flowchart TB
  subgraph SHARED["XLogCtl-&gt;Insert, shared memory"]
    direction TB
    SP["insertpos_lck, a spinlock"]
    CBP["CurrBytePos, PrevBytePos<br/>usable byte positions, no page headers"]
    RRP["Insert-&gt;RedoRecPtr, fullPageWrites, runningBackups"]
  end
  subgraph LOCKS["WALInsertLocks, NUM_XLOGINSERT_LOCKS = 8"]
    direction TB
    L0["slot 0: LWLock, insertingAt, lastImportantAt<br/>padded to PG_CACHE_LINE_SIZE"]
    L7["slot 7 ... chosen as pgprocno % 8, sticky,<br/>advanced only on a non-immediate acquire"]
  end
  subgraph BUFS["WAL buffers, wal_buffers = 512 pages"]
    direction TB
    GB["GetXLogBuffer(CurrPos): initialise the page if needed,<br/>may need WALBufMappingLock and eviction"]
    PG["8 kB pages, 24-byte short header or 40-byte long header<br/>xlp_rem_len + XLP_FIRST_IS_CONTRECORD on a contrecord"]
  end
  subgraph FLUSH["the consumer, lesson 23"]
    direction TB
    W["WaitXLogInsertionsToFinish(upto): LWLockWaitForVar<br/>over all 8 insertingAt values"]
    WW["then, and only then, WALWriteLock"]
  end
  L0 --> SP
  SP --> CBP
  L0 --> RRP
  CBP --> GB
  GB --> PG
  L0 --> W
  L7 --> W
  W --> WW
```

---

## Hands-On

Everything below ran against the pre-installed cluster with **no `postgresql.conf` edit, no restart and no `ALTER SYSTEM`** — the fourth lesson in a row that needed none.

```bash
pg_lsclusters                       # expect: 16 main 5432 down
pg_ctlcluster 16 main start
psql -V                             # 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)
sudo -u postgres psql -c "create extension if not exists pg_walinspect"
```

**1 — weigh the working area, then grow it.** Run these in *one* session; the point is that the growth is per-backend and permanent.

```sql
select name, total_bytes, used_bytes, free_bytes
  from pg_backend_memory_contexts where name = 'WAL record construction';
-- 50200 / 43824 / 6376, before you have inserted anything at all

create table h22(k int, pad text) with (autovacuum_enabled=off);
insert into h22 select 7, repeat('a',40) from generate_series(1,8000);  -- all one hash key
create index h22i on h22 using hash(k);
checkpoint;
delete from h22 where (ctid::text::point)[0] between 0 and 10;
vacuum h22;                         -- drives _hash_freeovflpage

select name, total_bytes, used_bytes from pg_backend_memory_contexts
  where name = 'WAL record construction';
-- 83368 / 68328
```

*What to look for:* the delta. Two extra `registered_buffer` slots are 16,784 bytes of it; the rest is `rdatas` going from 20 cells to a few hundred. Open a new session and the numbers are back to 50200/43824 — this is not shared memory.

**2 — find a record that needed `XLogEnsureRecordSpace`, and check its bytes.**

```sql
select start_lsn, record_length, main_data_length, fpi_length, block_ref
  from pg_get_wal_records_info('<lsn before the vacuum>', pg_current_wal_lsn())
 where record_type = 'SQUEEZE_PAGE' order by record_length desc limit 3;
```

*What to look for:* five block references with **ids #1, #2, #3, #5, #6** — the gaps are real. Then add up `24 + 4·(blocks) + 5·(images) + 16 + 4·(later blocks) + 2 + main_data_length` and the images as `8192 - hole_length`, and confirm it equals `record_length` to the byte. On a record where a block with registered data *also* got an image, the data is missing — that is `needs_data = !needs_backup`.

**3 — force the assemble-and-retry.** Two files, launched on an absolute timeline (one long-lived session is the whole point, so do not use `-c`).

```sql
-- a.sql
select pg_sleep(0.6);
select 'L0='||pg_current_wal_lsn();
insert into t22 values (2,'x');     insert into t22 values (3,'x');
select pg_sleep(2.2);
insert into t22 values (4,'x');     insert into t22 values (5,'x');
select 'L4='||pg_current_wal_lsn();
-- b.sql
select pg_sleep(1.8);
checkpoint;
```

```bash
psql -At -q -f b.sql & sleep 0.1; psql -At -q -f a.sql; wait
psql -c "insert into dummy22 values (1)" -c "checkpoint"    # flush, trap (7)
```

*What to look for:* four `Heap/INSERT` records at **150 / 61 / 222 / 61 bytes**, with `CHECKPOINT_ONLINE` between the second and third, and **nothing at all** between the checkpoint record's `end_lsn` and the third insert's `start_lsn`. That emptiness is the proof: the backend had no opportunity to refresh its `RedoRecPtr`, so the image came from the recheck.

**4 — count page-header crossings.**

```sql
with r as (select record_length,
                  (end_lsn - start_lsn)::bigint - (((record_length+7)/8)*8)::bigint as extra
             from pg_get_wal_records_info('0/1700000','0/1780000'))
select extra, count(*) from r group by 1 order by 1;
```

*What to look for:* two rows only, `0` and `24`. Any other value means you have misread either `MAXALIGN` or the page header size.

**5 — eight locks, twelve writers.** Twelve `psql -f w$i.sql &` jobs, each `insert into w22_$i select g, repeat('x',80) from generate_series(1,250000) g;`, with a sampler in the foreground:

```sql
select coalesce(wait_event_type,'(cpu)'), coalesce(wait_event,'-'), count(*)
  from pg_stat_activity
 where backend_type='client backend' and state='active' and pid<>pg_backend_pid()
 group by 1,2 order by 3 desc;
```

*What to look for:* `LWLock / WALInsert` dominating early and giving way to `LWLock / WALWrite`. Make the statements **long** — 250,000 rows, not 40,000. At 40,000 rows all twelve finish inside a second and the sampler sees an empty system, which is how this experiment failed on its first two attempts.

**6 — time an xlog switch, then watch a stranger pay for it.**

```sql
select pg_switch_wal();                      -- land at a segment boundary
insert into t22 values (90,'x');             -- put ~400 bytes into the fresh segment
select round(extract(epoch from (clock_timestamp()-t0))*1000,1), sw::text
  from (select clock_timestamp() t0) a, lateral (select pg_switch_wal() sw) b;
```

*What to look for:* ~8 ms with a nearly empty segment, ~1 ms with 2 MB left, 0.0 ms if you call it twice in a row. Then run a 400,000-iteration single-row-insert loop with and without a concurrent `pg_switch_wal()` loop and compare the **max**, not the mean: 2.89 ms against 11.92 ms here.

---

## Where This Breaks Down

- **Eight insertion locks is a compile-time constant, and the only knob is "recompile".** `NUM_XLOGINSERT_LOCKS` is a `#define` in `xlog.c`, with its own comment admitting the tradeoff: a higher value allows more concurrent insertions but adds CPU to flushing, which must iterate all the locks. On a machine with 64 cores there are still eight.
- **The affinity heuristic trades fairness for cache locality, and the trade is visible.** Twelve inserters put nine on `WALInsert` where slot exhaustion alone predicts four. The migration on a failed acquire is a gradual corrective, not an allocator.
- **A stale `RedoRecPtr` is cheap only because it is rare.** The retry re-reads every registered page and re-CRCs the whole record. Right after a checkpoint, every backend in the system has a stale copy, so a burst of retries is concentrated exactly where the checkpointer has already made the system busiest. Nothing counts them, so the cost is invisible.
- **`fpw_lsn` is a minimum, so one declined block forces the whole record to be re-assembled**, including blocks that had already been given images. There is no partial retry.
- **The 8,284-byte compression scratch in every slot is unconditional.** Five slots per backend is ~42 KB of the ~49 KB WAL construction context, allocated at backend start, whether or not `wal_compression` is ever enabled and whether or not the backend ever writes a WAL record. At 500 connections that is ~25 MB of backend-private memory for a feature that is off by default.
- **`XLogEnsureRecordSpace` only grows.** A connection that once ran a hash-overflow squeeze or a GiST multi-page split carries the enlarged arrays for its whole life; `XLogResetInsertion` resets counters, never allocations. In the measurement above one `VACUUM` cost that connection 33 KB permanently.
- **An `XLOG_SWITCH` is a full insertion barrier whose duration is set by how empty the current segment is.** The pathological case is exactly the one `archive_timeout` creates: a quiet system, a nearly empty segment, and a forced switch that stops all WAL insertion for ~8 ms per 16 MB segment. The busier the system, the cheaper the switch.
- **`wait_event = 'WALInsert'` cannot distinguish an inserter queued for a lock from a flusher waiting on `insertingAt`.** They have opposite remedies — more locks versus faster flushing — and the same name.
- **The 65,535-byte per-block data cap is a format limit, not a policy.** `XLogRegisterBufData` raises `too much WAL data` at L416 because `data_length` is a `uint16`; the code comment's advice, that if you need more than `BLCKSZ` you should log the page instead, is sound but the cliff is at 64 KB, not at 8 KB.

## Further Study

- [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/README) — the seven-step "general schema for executing a WAL-logged action" at lines 438-469 and the API walkthrough at 489-620. The ordering rule that `MarkBufferDirty` must precede the insert, and the note that `XLogEnsureRecordSpace` must be called outside the critical section, are both there.
- [`xloginsert.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xloginsert.c) L1015-L1130 — `XLogCheckBufferNeedsBackup` and `XLogSaveBufferForHint`, the hint-bit path that this cluster cannot exercise because `data_checksums` and `wal_log_hints` are both off, and the one ordinary-looking place that calls `GetRedoRecPtr()` directly.
- [`hashovfl.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/hash/hashovfl.c) L563-L712 — the fullest registration sequence in the tree; worth reading beside `gist.c`'s `XLogEnsureRecordSpace(npage, 1 + npage * 2)`, which sizes the request from the split fan-out.
- [`lwlock.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/lmgr/lwlock.c) — `LWLockWaitForVar`, `LWLockUpdateVar` and `LWLockReleaseClearVar`, the three operations that exist essentially for the WAL insertion locks. Lesson 10 covered the ordinary acquire path; this variant is the one that lets a waiter watch a holder's progress.

## Next Steps

1. **Lesson 23 — `XLogFlush`, `synchronous_commit`, group commit.** Start from `WaitXLogInsertionsToFinish` and the ordering rule at xlog.c L1434-L1439, then `WALWriteLock` and `XLogWrite`. The E5 table above already shows `WALWrite` overtaking `WALInsert` as concurrency rises, and the PgBouncer post in today's digest reports the same ordering independently; lesson 23 owes the explanation.
2. **Carry the declined-compression question forward unchanged.** Still unmeasured: `pg_waldump`, summing `fpi_length` for `HAS_HOLE` records with no `method:`, to get the rate at which `XLogCompressBackupBlock` (xloginsert.c L932) declines its own output. Lesson 24.
3. **Measure the retry rate properly.** With no counter, the only honest instrument is `wal_fpi` from `pg_stat_wal` against the number of distinct pages touched since the last checkpoint — retries inflate `wal_fpi` without inflating `wal_records`. Worth a design in lesson 24, where `Insert->RedoRecPtr` is actually set.
4. **`BKPBLOCK_WILL_INIT`'s effect on redo** — now two lessons old, read but never exercised. It needs a page the standby has never seen, so it belongs to lesson 25 or 26.
5. **`XLR_CHECK_CONSISTENCY` / `wal_consistency_checking`** plus the nine `rm_mask` callbacks: the `include_image` branch at L634 is the writer half, and today's reading makes the experiment concrete. Lesson 25.
6. **Debt from lesson 19, unchanged and now five lessons old:** the parallel vacuum path (`vacuumparallel.c`). Lesson 34 is the home. Assign it there or abandon it in writing.

## Sources

Everything below was read during this run: the local Debian 16.16 tree for code, and GitHub at the two release tags for provenance.

| Source | Read as | Used for |
|---|---|---|
| [`src/backend/access/transam/xloginsert.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xloginsert.c) @ `REL_16_16` | local tree, blob `258cbd70` verified equal at both tags; permalink from the `REL_16_16` directory listing | the whole registration API, the working-area statics, the flag decisions, the retry loop |
| [`src/backend/access/transam/xlog.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlog.c) @ `REL_16_16` | local tree, blob `a3aa997b`; differs from `REL_16_15` `d9a2ce5e` by two commits, one deleted line above `XLogInsertRecord` | `XLogInsertRecord`, the reservation, the eight locks, `GetFullPageWriteInfo`, `GetRedoRecPtr` |
| [`src/include/access/xloginsert.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/xloginsert.h) @ `REL_16_16` | fetched in full with `get_file_contents`; blob `31785dc5` identical at both tags | the five `REGBUF_*` values and the two `XLR_NORMAL_*` constants |
| [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/README) @ `REL_16_16` | local tree, blob `6de23787` identical at both tags | the WAL-logged-action protocol and the per-flag prose |
| [`src/backend/access/hash/hashovfl.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/hash/hashovfl.c) @ `REL_16_16` | local tree, blob `39bb2cb9` matching the `REL_16_16` listing | the seven-block-id registration sequence and the `XLogEnsureRecordSpace` call site |
| [`src/backend/storage/lmgr/lwlock.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/lmgr/lwlock.c) @ `REL_16_16` | local tree, blob `59bbec7d` identical at both tags | `LWLockWaitForVar` / `LWLockUpdateVar` / `LWLockReleaseClearVar` semantics |
| `src/include/access/xlogrecord.h`, `src/include/access/xlog.h` | local tree, blobs `f355e08e` and `287b8af4`, both matching the `REL_16_15` listing | header sizes for the byte arithmetic; `XLOG_INCLUDE_ORIGIN` / `XLOG_MARK_UNIMPORTANT` |
| [commit `889df21e`](https://github.com/postgres/postgres/commit/889df21e6377cb47ad1f37bc04159388cfce5163) | `get_commit`, full patch | one of the two `xlog.c` inter-tag deltas; located the single deleted line above the insertion path |
| [commit `f0089b76`](https://github.com/postgres/postgres/commit/f0089b766261470a7b8c095bb414b053ef9bab10) | `get_commit`, full patch | the other delta; both hunks confirmed below the insertion path |
| [commit `2a04624d`](https://github.com/postgres/postgres/commit/2a04624daa32a5ada3708f488b7f787de8b8f306) | `list_commits` on `xlog.c` at `REL_16_15` | established that exactly two commits separate the two tags for that file |
| Directory listings at [`REL_16_16`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/xlog.c) and `REL_16_15` | `get_file_contents` with `fields` | upstream blob SHAs and the permalinks cited above |

## Takeaways

- **The WAL record is built in per-backend statics, not in a handle.** One record at a time per backend, `begininsert_called` is the entire guard, and the arrays are allocated at backend start — ~49 KB, of which ~42 KB is five 8,392-byte slots whose bulk is an 8,284-byte compression scratch that is useless unless `wal_compression` is on.
- **Five block references and twenty data chunks are free; more costs a `repalloc` that never shrinks.** `XLogEnsureRecordSpace` must be called before the critical section, and one `VACUUM` driving a hash squeeze cost a connection 33 KB for the rest of its life.
- **`block_id`s are sparse.** `XLogRecordAssemble` skips `!in_use` slots, so a real `Hash/SQUEEZE_PAGE` carries ids #1, #2, #3, #5, #6 with genuine gaps.
- **`needs_data = !needs_backup` means registering per-block data is a request, not a guarantee.** Two `SQUEEZE_PAGE` records differing only in which pages were already dirty differed by exactly the eight bytes of `XLogRegisterBufData` payload, and both records' bytes added up to the last one.
- **`RedoRecPtr` is a backend-local cache that only the insertion path refreshes**, and `GetFullPageWriteInfo` hands it out with no lock at all. The safety net is `fpw_lsn` plus a recheck under the lock plus a `do`-`while` that re-assembles from scratch. A checkpoint in another session turned the same `INSERT` from 61 bytes into 222.
- **Insertion is a spinlock for the space and one of eight `LWLock`s for the copy**, with the reservation done in header-free "usable bytes" so the spinlock holds for five assignments. The conversion back to LSNs is what makes a 72-byte record occupy 96 bytes of LSN space when it straddles a page — 58 of 5,421 records in one window, every one of them off by exactly 24.
- **Eight is a `#define`.** Twelve inserters put nine backends on `LWLock:WALInsert`, and that wait event cannot tell an inserter queued for a lock from a flusher watching `insertingAt`.
- **An xlog-switch is the one exclusive insertion barrier, and it costs ~0.48 ms per MB of segment remainder.** It is invisible in the mean and obvious in the tail: p-max went from 2.89 ms to 11.92 ms for single-row inserts running alongside it.
