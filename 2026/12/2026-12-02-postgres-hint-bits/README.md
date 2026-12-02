<!--
entry-meta
date: 2026-12-02
type: lesson
track: PostgreSQL
lesson: 15
category: Database Internals
title: Hint bits: why the first read after a commit writes, and what that costs
slug: postgres-hint-bits
-->

# Hint bits: why the first read after a commit writes, and what that costs

**2026-12-02 · PostgreSQL Track · Lesson 15 of 35**

## Where This Fits

- **Lesson 14 established** the second oracle that `pg_xact`'s `0x00` forces you to have: a snapshot, built in one `ProcArrayLock` pass, and `HeapTupleSatisfiesMVCC`'s decision ladder — which answers from the snapshot where it can and falls back on lesson 13's two `pg_xact` bits where it cannot ([lesson 14](../2026-12-01-postgres-snapshots-mvcc-visibility/README.md)). It enumerated the five `SetHintBits` call sites in that ladder and deliberately did not open `SetHintBits` itself.
- **This lesson opens it.** `SetHintBits` is about twenty lines and nineteen of them are an interlock against asynchronous commit. Then `MarkBufferDirtyHint` — the only path in the backend that dirties a page under a *shared* content lock — and `XLogSaveBufferForHint`, which is why, with checksums on, a `SELECT` can write a full-page image of every page it reads.
- **It sets up lesson 18** (freezing), because `buffer/README` rule 4 carves out exactly one exception to everything below: setting *both* xmin bits means frozen, which is a critical update needing an exclusive lock and real WAL; and **lesson 24** (checkpoints), because the whole FPI question is "has this page been full-page-written in this checkpoint cycle yet".
- **Not in scope, by assignment:** `pg_subtrans`'s page/entry layout and combo CIDs (lesson 16); `pg_multixact` (lesson 17); `relfrozenxid` and the freeze WAL records this lesson merely counts (lesson 18); `heap_page_prune`'s line-pointer rewriting, which is a real change under an exclusive lock and was lesson 07; nbtree's `LP_DEAD` index hint and the `kill_prior_tuple` protocol — a second, separate hint-bit family that belongs with lessons 29-30.

**Source provenance.** `apt-get source postgresql-16`, version `16.15-0ubuntu0.24.04.1` — the same build the lab cluster runs, ninth run in a row. `deb-src` had to be re-enabled by line number again (lines 32 and 40); the `grep -q deb-src` guard still reports success before the edit happens, because the stanza comment contains the string. The Debian patch series is **still 14 entries**. A caution for the next run: extracting its file list with `grep '^+++ b/'` **silently misses one patch** — `pgstat-report-conflicts-immediately.patch` uses `i/` and `w/` prefixes, not `a/`/`b/`. Matching `'^\+\+\+ '` and stripping any prefix recovers the full set, which is unchanged from 2026-11-30: `bufmgr.c`, `procsignal.c`, `postgres.c`, `pgstat_database.c`, `extension.c`, `dfmgr.c`, `guc_tables.c`, `llvmjit.c` plus four headers and `src/tutorial/README`.

Then the blob-SHA check: SHAs computed locally as `sha1("blob <len>NUL" + bytes)` and compared against upstream `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b`, read out of five `fields:["name","sha"]` directory listings so that no upstream file content entered the context. **Eleven files matched byte for byte:**

| File | local = upstream blob | bytes |
|---|---|---|
| `access/heap/heapam_visibility.c` | `a7160013` | 54,488 |
| `storage/buffer/README` | `011af7af` | 15,527 |
| `storage/page/README` | `e30d7ac5` | 3,745 |
| `storage/page/bufpage.c` | `9a302ddc` | 44,707 |
| `access/transam/transam.c` | `7629904b` | 11,226 |
| `access/transam/xloginsert.c` | `258cbd70` | 38,985 |
| `access/transam/xlog.c` | `d9a2ce5e` | 298,002 |
| `include/access/htup_details.h` | `e01f4f35` | 29,340 |
| `include/access/xlog.h` | `287b8af4` | 11,254 |
| `include/storage/bufmgr.h` | `166524c5` | 12,909 |
| `include/storage/buf_internals.h` | `98cd2499` | 15,007 |

**`bufmgr.c` is the one file this lesson reads that Debian patches, so it needs a different argument.** Its local blob is `3a8e7f56` / 168,391 bytes against upstream `9c8ff00f` / 168,389 — a 2-byte divergence. The patch responsible is `v8-0001-Fix-recovery-conflict-SIGUSR1-handling.patch`, whose *only* `bufmgr.c` hunk is `@@ -4923,8 +4923,8 @@ LockBufferForCleanup` — a single line-count-preserving substitution, starting 166 lines *after* the end of `MarkBufferDirtyHint`. Every line number cited below for `bufmgr.c` is therefore identical in both trees. `utils/adt/numeric.c`, cited in today's [Daily Diff](daily-diff.md), was instead verified the strong way: fetched whole from upstream at the pinned commit and found byte-identical to the local copy (`fde1fd50`, 302,599 bytes).

## 1. The justification is in a comment, and it is not "it is faster"

Lesson 14 left `HeapTupleSatisfiesMVCC`'s ladder falling back on `TransactionIdDidCommit()` — an SLRU lookup in `pg_xact` — whenever the snapshot could not answer by itself. A hint bit caches that answer in the tuple. The interesting part is *why PostgreSQL writes the cache late*, during a read, instead of eagerly at commit.

The header comment of `HeapTupleSatisfiesMVCC` (`heapam_visibility.c` L939-L960) gives two reasons, and neither is about speed in the obvious direction:

> *"Note that we may fail to detect that a tuple's xmin or xmax transaction is actually in progress ... checking that would require access to high-traffic shared data structures ... and it would not change the result of our visibility check anyway."*

The old coding called `TransactionIdIsInProgress()` per tuple **"to no avail"**. The point is that a commit cannot be written into the tuples it affected *at commit time*, because the committing backend would have to find and pin every page it touched — unbounded work inside the commit path, and work on pages that may no longer be in shared buffers. Deferring it to whoever next reads the tuple makes the cost proportional to what is actually read, and free for what is never read again.

What makes that deferral legal at all is `storage/buffer/README` **rule 4** (L58-L70), reserved since lesson 10 and spent here:

> *"It is considered OK to update tuple commit status bits (ie, OR the values `HEAP_XMIN_COMMITTED`, `HEAP_XMIN_INVALID`, `HEAP_XMAX_COMMITTED`, or `HEAP_XMAX_INVALID` into `t_infomask`) while holding only a shared lock and pin on a buffer. This is OK because another backend looking at the tuple at about the same time would OR the same bits into the field, so there is little or no risk of conflicting update; what's more, if there did manage to be a conflict it would merely mean that one bit-update would be lost and need to be done again later. These four bits are only hints (they cache the results of transaction status lookups in `pg_xact`), so no great harm is done if they get reset to zero by conflicting updates."*

Three separate properties are doing work there, and it is worth naming them, because every design decision in the rest of this lesson follows from one of them:

- **Idempotent.** The operation is `|=` with a constant. Two backends racing compute the same result.
- **Monotone and derivable.** The bit is a cache of a fact that is already durable elsewhere (`pg_xact`) and that never changes once set. Losing it costs one SLRU lookup, not correctness.
- **Single-word.** The write is `uint16 t_infomask`, within one aligned word, so a concurrent reader sees the old value or the new one, never a mixture.

Those are exactly the four bits (`htup_details.h` L204-L208):

| Bit | Value | Meaning |
|---|---|---|
| `HEAP_XMIN_COMMITTED` | `0x0100` | `t_xmin` committed |
| `HEAP_XMIN_INVALID` | `0x0200` | `t_xmin` invalid / aborted |
| `HEAP_XMAX_COMMITTED` | `0x0400` | `t_xmax` committed |
| `HEAP_XMAX_INVALID` | `0x0800` | `t_xmax` invalid / aborted |

**And rule 4 immediately carves out the exception that lesson 18 inherits:**

> *"Note, however, that a tuple is frozen by setting both `HEAP_XMIN_INVALID` and `HEAP_XMIN_COMMITTED`; this is a critical update and accordingly requires an exclusive buffer lock (and it must also be WAL-logged)."*

`HEAP_XMIN_FROZEN` is defined as exactly that pair (`htup_details.h` L206). So the same two bits are a *hint* individually and a *durable fact* together — because frozen means "this xid will never be looked up again", which is not derivable from anything once `relfrozenxid` has advanced past it. Nothing in the hint path may ever set the second one. This is why `SetHintBits` is only ever called with one of the four constants, never with `HEAP_XMIN_FROZEN`.

## 2. `SetHintBits`: twenty lines, nineteen of them an interlock

`heapam_visibility.c` L115-L134, in full:

```c
static inline void
SetHintBits(HeapTupleHeader tuple, Buffer buffer,
			uint16 infomask, TransactionId xid)
{
	if (TransactionIdIsValid(xid))
	{
		/* NB: xid must be known committed here! */
		XLogRecPtr	commitLSN = TransactionIdGetCommitLSN(xid);

		if (BufferIsPermanent(buffer) && XLogNeedsFlush(commitLSN) &&
			BufferGetLSNAtomic(buffer) < commitLSN)
		{
			/* not flushed and no LSN interlock, so don't set hint */
			return;
		}
	}

	tuple->t_infomask |= infomask;
	MarkBufferDirtyHint(buffer, true);
}
```

The actual mutation is two statements. Everything above them exists to answer one question: **could this hint bit become visible on disk before the commit record that justifies it?**

That is a real hazard and not a theoretical one. With `synchronous_commit = off`, `COMMIT` returns without flushing the commit record. If a reader then sets `HEAP_XMIN_COMMITTED` on a tuple, dirties the page, and the checkpointer writes that page out, a crash can leave a database where the page says "xmin committed" and `pg_xact` says `0x00`. The tuple would be visible to everyone, forever, for a transaction that never committed.

So the hint is only written if one of three escapes applies:

1. **`!TransactionIdIsValid(xid)`** — the caller passed `InvalidTransactionId`, meaning no check is wanted. The comment block (L98-L99) notes this is always safe for *aborts*: "We can always set hint bits when marking a transaction aborted. (Some code in heapam.c relies on that!)" An abort needs no durability interlock, because the absence of a commit record is itself the durable state (lesson 13: `0x00` is not a state, it is the absence of one). A crash that loses the `HEAP_XMIN_INVALID` bit loses nothing.
2. **`!BufferIsPermanent(buffer)`** — a temp or unlogged relation, which "will be obliterated by a crash anyway" (L91).
3. **`!XLogNeedsFlush(commitLSN)`** — the commit record is already on disk. This is the common case: with the default `synchronous_commit = on`, the commit has flushed before `COMMIT` returned, so the first reader hints immediately.
4. **`BufferGetLSNAtomic(buffer) >= commitLSN`** — the page's own LSN is already at or past the commit LSN, so the WAL protocol's existing rule ("flush WAL up to the page LSN before writing the page") already prevents the page from reaching disk first. This is the *LSN interlock* the comment means by "we can only use the LSN to interlock this if the buffer's LSN already is newer than the commit LSN".

Note what is **not** an option: setting the page LSN to force the interlock. L92-L94 is explicit — *"We cannot change the LSN of the page here, because we may hold only a share lock on the buffer"*. Under a shared lock you may only make idempotent single-word writes; the LSN is neither. So when none of the four escapes applies, the function simply gives up and returns, and the hint is retried by whichever read comes next. That is the whole reason hint-setting is phrased as an *attempt*.

### `TransactionIdGetCommitLSN` is deliberately imprecise, in three different ways

`transam.c` L381-L405. Its header comment (L368-L380) states the contract as a one-sided bound: *"This function returns an LSN that is late enough to be able to guarantee that if we flush up to the LSN returned then we will have flushed the transaction's commit record to disk."* It explicitly is **not** the commit record's LSN:

- **The cache fast path.** `if (TransactionIdEquals(xid, cachedFetchXid)) return cachedCommitLSN;` — the caller has just gone through `TransactionLogFetch`, so this almost always hits and avoids a second trip to shared memory. The comment says so: "all uses of this function are for xids that were just reported to be committed by `TransactionLogFetch`".
- **Non-normal xids return `InvalidXLogRecPtr`.** `FrozenTransactionId` and `BootstrapTransactionId` are "always known committed", so there is nothing to wait for — and `XLogNeedsFlush(InvalidXLogRecPtr)` is false, which takes escape 3 above.
- **Group granularity.** "because we group transactions on the same clog page to conserve storage, we might return the LSN of a later transaction that falls into the same group." And for long-past transactions whose clog pages have already migrated to disk, it returns `InvalidXLogRecPtr`.

Every one of those imprecisions is safe in the same direction: the returned LSN is never *earlier* than the real commit record. Being later only makes `SetHintBits` more conservative — it may skip a hint it could legally have set. Being earlier would be a correctness bug.

```mermaid
flowchart TB
    A["HeapTupleSatisfiesMVCC: TransactionIdDidCommit(t_xmin) says yes"] --> B["SetHintBits(tuple, buffer, HEAP_XMIN_COMMITTED, xid)"]
    B --> C{"TransactionIdIsValid(xid)?"}
    C -- "no: abort, or caller opted out" --> SET["tuple-&gt;t_infomask |= infomask"]
    C -- yes --> D["commitLSN = TransactionIdGetCommitLSN(xid)"]
    D --> E{"BufferIsPermanent(buffer)?"}
    E -- "no: temp or unlogged relation" --> SET
    E -- yes --> F{"XLogNeedsFlush(commitLSN)?"}
    F -- "no: commit record already on disk" --> SET
    F -- yes --> G{"BufferGetLSNAtomic(buffer) &lt; commitLSN?"}
    G -- "no: page LSN already interlocks the write" --> SET
    G -- "yes: not durable and no interlock" --> R["return. Hint NOT set. Retried by the next reader."]
    SET --> H["MarkBufferDirtyHint(buffer, true)"]
```

## 3. `MarkBufferDirtyHint`: dirtying a page you only share-lock

`bufmgr.c` L4625-L4757. Its own header comment (L4611-L4624) lists the three ways it differs from `MarkBufferDirty`, and each one is a consequence of §1's three properties:

> *"1. The caller does not write WAL; so if checksums are enabled, we may need to write an `XLOG_FPI_FOR_HINT` WAL record to protect against torn pages. 2. The caller might have only share-lock instead of exclusive-lock on the buffer's content lock. 3. This function does not guarantee that the buffer is always marked dirty (due to a race condition), so it cannot be used for important changes."*

The assertion at L4643 is the one line that encodes rule 4 as executable policy:

```c
Assert(GetPrivateRefCount(buffer) > 0);
/* here, either share or exclusive lock is OK */
Assert(LWLockHeldByMe(BufferDescriptorGetContentLock(bufHdr)));
```

A pin plus *either* lock mode. Compare `MarkBufferDirty`, which asserts the exclusive mode.

### The unlocked fast exit, and why a lost update is acceptable

```c
if ((pg_atomic_read_u32(&bufHdr->state) & (BM_DIRTY | BM_JUST_DIRTIED)) !=
	(BM_DIRTY | BM_JUST_DIRTIED))
```

The whole body is inside that test, read **without** the buffer header spinlock. The comment (L4647-L4656) is unusually candid about the consequence:

> *"This routine might get called many times on the same page, if we are making the first scan after commit of an xact that added/deleted many tuples. So, be as quick as we can if the buffer is already dirty. ... Since we make this test unlocked, there's a chance we might fail to notice that the flags have just been cleared, and failed to reset them, due to memory-ordering issues. But since this function is only intended to be used in cases where failing to write out the data would be harmless anyway, it doesn't really matter."*

"Called many times on the same page" is the common case, not the exception: one call per tuple, and §5 shows 81 tuples per page. So the cheap path is the one that matters, and the cost of getting it wrong is that a page which *was* dirty gets written out without this one hint — which is exactly the harm rule 4 already priced in.

This is also why `dirtied` in `EXPLAIN (BUFFERS)` **undercounts hint activity**: `dirtied = true` is only set when `!(buf_state & BM_DIRTY)`, so a hint set on a page that is already dirty for any other reason is invisible in that counter. §5 E3 relies on the `t_infomask` value rather than on `dirtied` for precisely this reason.

### Three ways out before any WAL is written

```c
if (XLogHintBitIsNeeded() &&
	(pg_atomic_read_u32(&bufHdr->state) & BM_PERMANENT))
```

`XLogHintBitIsNeeded()` is `(DataChecksumsEnabled() || wal_log_hints)` — `xlog.h` L115. On a default `initdb` cluster both are off, so **the entire WAL branch is skipped and a hint bit costs one dirty page and nothing else.** That is the cheap world most installations live in, and it is why the `wal_log_hints` experiment in §5 has to be set up deliberately.

If the branch is taken, there is still an early return:

```c
if (RecoveryInProgress() ||
	RelFileLocatorSkippingWAL(BufTagGetRelFileLocator(&bufHdr->tag)))
	return;
```

New WAL records cannot be written during recovery, so a standby must not dirty a clean page to record a hint. Note the asymmetry the comment calls out (L4679-L4684): the hint *has already been set in memory* by `SetHintBits` before this function was called. The page simply is not marked dirty, "so the hint is lost when we evict the page or shutdown". A hot standby therefore gets the benefit of hint bits within the lifetime of a buffer, and has to re-derive them after eviction, until the primary's own FPIs arrive carrying the bits. `storage/page/README` L59-L64 states the same thing from the other side.

### The `DELAY_CHKPT_START` kluge

```c
Assert((MyProc->delayChkptFlags & DELAY_CHKPT_START) == 0);
MyProc->delayChkptFlags |= DELAY_CHKPT_START;
delayChkptFlags = true;
lsn = XLogSaveBufferForHint(buffer, buffer_std);
```

The ordering requirement is "WAL record before dirty flag", and the comment (L4692-L4705) explains the race that creates:

> *"We must issue the WAL record before we mark the buffer dirty. Otherwise we might write the page before we write the WAL. That causes a race condition, since a checkpoint might occur between writing the WAL record and marking the buffer dirty. We solve that with a kluge, but one that is already in use during transaction commit ... we simply prevent the checkpoint WAL record from being written until we have marked the buffer dirty."*

If a checkpoint completed in that window, it would not see the page as dirty, would not flush it, and its REDO pointer would move past the FPI record — leaving the torn-page risk uncovered. `DELAY_CHKPT_START` holds the checkpoint's start until L4747 clears it. And the last sentence of the comment is a constraint on `CreateCheckPoint` itself: *"It's possible we may enter here without an xid, so it is essential that `CreateCheckPoint` waits for virtual transactions rather than full transactionids."* A read-only `SELECT` has no xid at all (lesson 13: assignment is lazy), yet it is the thing generating this WAL.

### Setting the page LSN under the *header* lock, not the content lock

§2 said you may not set the page LSN under a shared content lock. L4723-L4736 does it anyway, and legalises it by substituting a different lock:

```c
if (!XLogRecPtrIsInvalid(lsn))
	PageSetLSN(page, lsn);
```

inside the `LockBufHdr(bufHdr)` region. The comment:

> *"We aren't supposed to set this when only holding a share lock but as long as we serialise it somehow we're OK. We choose to set LSN while holding the buffer header lock, which causes any reader of an LSN who holds only a share lock to also obtain a buffer header lock before using `PageGetLSN()`, which is enforced in `BufferGetLSNAtomic()`."*

That is a reciprocal obligation, and `BufferGetLSNAtomic` (`bufmgr.c` L3631-L3655) is the other half of it — including the fast path that shows the obligation only exists when hint-bit WAL is in play at all:

```c
if (!XLogHintBitIsNeeded() || BufferIsLocal(buffer))
	return PageGetLSN(page);
```

So `SetHintBits` → `BufferGetLSNAtomic` → `LockBufHdr` is a three-layer dependency created entirely by this one write. With checksums and `wal_log_hints` both off, it collapses to a plain memory read.

The last detail is the accounting. `dirtied` increments `VacuumPageDirty`, `pgBufferUsage.shared_blks_dirtied` and, if `VacuumCostActive`, `VacuumCostBalance += VacuumCostPageDirty`. The second is what `EXPLAIN (BUFFERS)` prints; the third means **hint bits set during a VACUUM are charged to the vacuum cost delay**.

## 4. The torn page, and `XLOG_FPI_FOR_HINT`

`storage/page/README` L36-L46 states the problem in five sentences, and it is the clearest statement of it in the tree:

> *"Any write of a data block can cause a torn page if the write is unsuccessful. Full page writes protect us from that, which are stored in WAL. Setting hint bits when a page is already dirty is OK because a full page write must already have been written for it since the last checkpoint. Setting hint bits on an otherwise clean page can allow torn pages; this doesn't normally matter since they are just hints, but when the page has checksums, then losing a few bits would cause the checksum to be invalid. So if we have `full_page_writes = on` and checksums enabled then we must write a WAL record specifically so that we record a full page image in WAL."*

The reason checksums change everything is in L15-L22 of the same file: **"The checksum is not valid at all times on a data page!!"** It is computed immediately before the buffer is flushed and verified when the page re-enters the pool. So a hint bit does not invalidate a stored checksum — it invalidates nothing, because there is no valid checksum in shared buffers to invalidate. The hazard is the *write*: a torn write of a page whose checksum was computed over the whole 8 KB leaves a page that fails verification on read, and a 16-bit checksum turns "a few lost hint bits" from harmless into an unreadable block.

`XLogSaveBufferForHint` (`xloginsert.c` L1052-L1116) is the response, and its comment (L1031-L1051) explains why it cannot reuse the ordinary registered-buffer machinery:

> *"We can't use the plain backup block mechanism since that relies on the Buffer being exclusively locked. Since some modifications (setting LSN, hint bits) are allowed in a sharelocked buffer that can lead to wal checksum failures. So instead we copy the page and insert the copied data as normal record data."*

A normal FPI is taken by `XLogInsert` reading the buffer in place while the record's CRC is computed. Under a shared lock another backend can be ORing bits into the same page concurrently, so the bytes could change between CRC computation and the memcpy — a WAL CRC failure on a record that was never corrupt. Copying first removes the race at the price of an 8 KB stack copy (`PGAlignedBlock copied_buffer`).

The hole-skipping is the same optimisation lesson 02 established for `pd_lower`/`pd_upper`:

```c
memcpy(copied_buffer.data, origdata, lower);
memcpy(copied_buffer.data + upper, origdata + upper, BLCKSZ - upper);
```

guarded by the comment's own assumption: *"We assume `pd_lower`/`upper` cannot be changed without an exclusive lock, so the contents bkp are not racy."* That is rule 4 again — the two pointers are not hints, so they are stable under a shared lock.

And the gate that makes this bounded rather than catastrophic:

```c
RedoRecPtr = GetRedoRecPtr();
lsn = BufferGetLSNAtomic(buffer);
if (lsn <= RedoRecPtr)
{ ... XLogInsert(RM_XLOG_ID, XLOG_FPI_FOR_HINT); }
```

Only if the page has **not** already been full-page-written in this checkpoint cycle. That is one FPI per page per checkpoint cycle, maximum — the same bound `full_page_writes` has. The `Assert((MyProc->delayChkptFlags & DELAY_CHKPT_START) != 0)` at the top is what makes `GetRedoRecPtr()` meaningful: the caller's kluge is what stops `RedoRecPtr` from moving under this test.

Redo is trivial. `xlog.c` L8061-L8078 handles `XLOG_FPI` and `XLOG_FPI_FOR_HINT` identically: the record is nothing but block references, each restored as a full image, no resource-manager logic, no recovery conflicts. And the comment notes a case worth remembering — `XLOG_FPI_FOR_HINT` records "may include no full-page images if `full_page_writes` was disabled when they were generated. In this case there is nothing to do here." An empty record, emitted for nothing.

```mermaid
flowchart TB
    subgraph S["MarkBufferDirtyHint, holding only a SHARED content lock"]
        direction TB
        A1{"state already has BM_DIRTY and BM_JUST_DIRTIED?"}
        A1 -- yes --> Z["return. No lock, no WAL, no work."]
        A1 -- no --> A2{"XLogHintBitIsNeeded() and BM_PERMANENT?"}
        A2 -- "no: checksums off and wal_log_hints off" --> D1["no WAL at all"]
        A2 -- yes --> A3{"RecoveryInProgress() or RelFileLocatorSkippingWAL()?"}
        A3 -- yes --> Z2["return. Bit stays in memory, page left clean, hint lost on eviction."]
        A3 -- no --> A4["MyProc-&gt;delayChkptFlags |= DELAY_CHKPT_START"]
        A4 --> A5["XLogSaveBufferForHint"]
    end
    A5 --> B1{"BufferGetLSNAtomic(buffer) &lt;= RedoRecPtr?"}
    B1 -- "no: already FPI-logged this checkpoint cycle" --> B2["return InvalidXLogRecPtr"]
    B1 -- yes --> B3["copy 8 KB, skipping pd_lower..pd_upper"]
    B3 --> B4["XLogInsert(RM_XLOG_ID, XLOG_FPI_FOR_HINT)"]
    B2 --> C1["LockBufHdr"]
    B4 --> C1
    D1 --> C1
    C1 --> C2["if lsn valid: PageSetLSN(page, lsn)"]
    C2 --> C3["buf_state |= BM_DIRTY, BM_JUST_DIRTIED. UnlockBufHdr."]
    C3 --> C4["clear DELAY_CHKPT_START, then count shared_blks_dirtied"]
```

## 5. What it costs, measured

All on the lab cluster: PostgreSQL 16.15 (Ubuntu `16.15-0ubuntu0.24.04.1`), `data_checksums = off`, `full_page_writes = on`. Table shape held constant throughout: `(id int, pad text)` with `fillfactor = 100` and `autovacuum_enabled = off`, 100,000 rows of a 60-byte `pad`, which packs to **1,235 pages / 10,117,120 bytes, 81 tuples per page**.

### E1 — a read-only `SELECT` dirties every page it touches

Load, `COMMIT`, `CHECKPOINT` to get the pages clean, then the same query twice:

```
-- first read
Aggregate (actual rows=1 loops=1)
  Buffers: shared hit=1235 dirtied=1235
  ->  Seq Scan on pg15_hint (actual rows=100000 loops=1)
        Buffers: shared hit=1235 dirtied=1235

-- second read
Aggregate (actual rows=1 loops=1)
  Buffers: shared hit=1235
  ->  Seq Scan on pg15_hint (actual rows=100000 loops=1)
        Buffers: shared hit=1235
```

**1,235 of 1,235 — 100% of the relation — dirtied by `SELECT count(*)`**, and zero on the second pass. This is the headline fact of the lesson, and note that the second scan still does 1,235 buffer *hits*: the saving is not in the scan, it is that the SLRU lookups and the page writes are gone.

The resulting `t_infomask`, uniform across all 81 tuples of page 0:

```
t_infomask | hex | count | xmin_committed | xmax_invalid
      2306 | 902 |    81 | t              | t
```

`0x0902` = `HEAP_XMAX_INVALID` (`0x0800`) | `HEAP_XMIN_COMMITTED` (`0x0100`) | `HEAP_HASVARWIDTH` (`0x0002`). The `xmax` side is hinted too, by the third of §2's escapes — `t_xmax` is 0, so `SetHintBits` is called with `InvalidTransactionId` and takes the no-check path.

### E3 — the asynchronous-commit interlock, caught in the act

`synchronous_commit = off`, load 200 rows, `COMMIT`, then read immediately. Right after the commit:

```
page_lsn  | insert_lsn | flush_lsn
0/214AF20 | 0/214CDA0  | 0/2130000
```

`flush_lsn` is **behind** both, so `XLogNeedsFlush(commitLSN)` is true, and `page_lsn` (`0/214AF20`) is below the commit record, so there is no LSN interlock. All three conditions of the refusal hold. After the read:

```
t_infomask | hex | count
      2048 | 800 |   200
```

`0x0800` alone — `HEAP_XMAX_INVALID` is there, `HEAP_XMIN_COMMITTED` is **not**. The reader looked the xid up in `pg_xact`, found it committed, returned the tuple as visible, and *declined to write the hint*. Then force a flush (any `synchronous_commit = on` transaction will do) and read the same page again:

```
flush_after | page_lsn
0/2151468   | 0/214AF20
```

```
t_infomask | hex | count
      2304 | 900 |   200
```

`0x0800` → `0x0900`. The bit appears on the second read, with no change to the data, purely because the WAL flush position moved past the commit LSN. This is `SetHintBits`'s escape 3 switching on. **Both reads reported `dirtied=0`** — the pages were still dirty from the `INSERT`, so §3's unlocked fast exit fired; this is the case where `dirtied` tells you nothing and `t_infomask` tells you everything.

### E4 — with `wal_log_hints = on`, a `SELECT` writes the table into WAL

`ALTER SYSTEM SET wal_log_hints = on` plus a restart (it is `PGC_POSTMASTER`; the docs say "can only be set at server start"). Fresh table, `CHECKPOINT`, then one `SELECT count(*)`, measuring `pg_current_wal_insert_lsn()` either side:

| Measurement | Value |
|---|---|
| Heap size | 10,117,120 bytes (1,235 pages) |
| Buffers dirtied by the `SELECT` | 1,235 |
| **WAL written by the `SELECT`** | **10,123,544 bytes (9,886 kB)** |
| WAL written by the second `SELECT` | 0 |

Reproduced on two independent tables: 10,123,504 and 10,123,544 bytes. **A read-only query generated 1.0006× the size of the table it read, in WAL.** The `pg_walinspect` breakdown of that range:

```
resource_manager/record_type | count | record_size | fpi_size  | combined_size
XLOG/FPI_FOR_HINT            |  1235 |       60515 | 10029640  |      10090155
```

Exactly one record per page. Per record: 49 bytes of record header, 8,124 bytes of FPI. And a single record, as `pg_get_wal_records_info` prints it:

```
record_type  | record_length | main_data_length | fpi_length | block_ref
FPI_FOR_HINT |          8173 |                0 |       8124 | blkref #0: rel 1663/5/16463 fork main blk 0 (FPW); hole: offset: 348, length: 68
```

`main_data_length = 0` — the record carries no payload at all, only the image. `fpi_length = 8124 = 8192 - 68`, the 68-byte hole being all that `fillfactor = 100` left between `pd_lower` and `pd_upper`. The hole-skipping of §4 saved 0.8%; on a half-empty page it would save half the record.

### E5 — `VACUUM FREEZE` does the same work 26× cheaper, and then reads are free

Same load, but `VACUUM (FREEZE)` immediately after it instead of waiting for a reader:

| | WAL bytes | First read after |
|---|---|---|
| Lazy hint path (E4) | 10,123,544 | — |
| `VACUUM (FREEZE)` | **391,976** | **0 bytes, 0 dirtied** |

**25.8× less WAL**, and the subsequent `SELECT` is genuinely free. The breakdown shows why:

```
resource_manager/record_type | count | record_size | fpi_size | combined_size
Heap2/FREEZE_PAGE            |  1235 |      280275 |        0 |        280275
Heap2/VISIBLE                |  1235 |       72870 |     8192 |         81062
XLOG/FPI_FOR_HINT            |     2 |          98 |    16384 |         16482
```

227 bytes per page of freeze plans instead of 8,173 bytes of page image. **The honest caveat: `fpi_size = 0` for `FREEZE_PAGE` because there was no `CHECKPOINT` between the `INSERT` and the `VACUUM`**, so these pages had already been full-page-written by the insert within the same checkpoint cycle, and §4's `lsn <= RedoRecPtr` gate declined. A `VACUUM` run after a checkpoint would pay FPIs for the first touch of each page like anything else. The comparison is still the right one, because "vacuum straight after a bulk load" is the actual recommendation and the actual measurement.

The two incidental `FPI_FOR_HINT` records are the catalog pages the vacuum itself hinted — a reminder that this mechanism applies to every page type, not just heaps ("Note that this may be called for a variety of page types, not just heaps", `xloginsert.c` L1032).

Afterwards `t_infomask` is `0x0b02` = `HEAP_XMIN_FROZEN` (`0x0300`) | `HEAP_XMAX_INVALID` | `HEAP_HASVARWIDTH`, and `pg_visibility` reports `all_visible = t, all_frozen = t` for page 0. That is the §1 exception taken deliberately, under an exclusive lock and WAL-logged — and it is lesson 18's subject.

## Hands-On

Run as a superuser on a throwaway cluster. Every table uses the `pg15_` prefix; drop them when done.

### 1. Watch the read write

```sql
create extension if not exists pageinspect;
create table pg15_hb (id int, pad text) with (autovacuum_enabled = off, fillfactor = 100);
insert into pg15_hb select g, repeat('x',60) from generate_series(1,100000) g;
checkpoint;
explain (analyze, buffers, costs off, timing off, summary off) select count(*) from pg15_hb;
explain (analyze, buffers, costs off, timing off, summary off) select count(*) from pg15_hb;
```

**What to look for:** `dirtied=` equal to `hit=` on the first plan and absent on the second. If `dirtied` is 0 on the first run, you forgot the `CHECKPOINT` and the pages were still dirty from the insert — §3's fast exit, not a failure of hinting.

### 2. Read the bits directly

```sql
select t_infomask, to_hex(t_infomask) as hex, count(*),
       (t_infomask & 256) <> 0  as xmin_committed,
       (t_infomask & 2048) <> 0 as xmax_invalid
  from heap_page_items(get_raw_page('pg15_hb', 0)) group by 1 order by 1;
```

**What to look for:** `0x0902`. Then re-run step 1's first query against a *new* table and run this query *before* the scan: you will see `0x0802`, with `xmin_committed` false. `heap_page_items` does not run a visibility check, so it observes without hinting.

### 3. Make `SetHintBits` refuse

```sql
set synchronous_commit = off;
create table pg15_async (id int) with (autovacuum_enabled = off);
begin; insert into pg15_async select g from generate_series(1,200) g; commit;
select (select lsn from page_header(get_raw_page('pg15_async',0))) as page_lsn,
       pg_current_wal_insert_lsn(), pg_current_wal_flush_lsn();
select count(*) from pg15_async;                      -- the hinting read
select to_hex(t_infomask), count(*) from heap_page_items(get_raw_page('pg15_async',0)) group by 1;
set synchronous_commit = on;
create table pg15_flush(i int); drop table pg15_flush; -- forces a WAL flush
select count(*) from pg15_async;                      -- read it again
select to_hex(t_infomask), count(*) from heap_page_items(get_raw_page('pg15_async',0)) group by 1;
```

**What to look for:** `800` then `900`. Confirm `pg_current_wal_flush_lsn()` is behind `page_lsn` before the first read — that is the condition being tested. Ignore `dirtied` here; it is 0 either way.

### 4. Price the WAL

```sql
alter system set wal_log_hints = on;   -- then restart: pg_ctlcluster 16 main restart
```

```sql
create extension if not exists pg_walinspect;
create table pg15_fpi (id int, pad text) with (autovacuum_enabled = off, fillfactor = 100);
insert into pg15_fpi select g, repeat('q',60) from generate_series(1,100000) g;
checkpoint;
select pg_current_wal_insert_lsn() as b \gset
explain (analyze, buffers, costs off, timing off, summary off) select count(*) from pg15_fpi;
select pg_current_wal_insert_lsn() as a \gset
set synchronous_commit = on;
create table pg15_f(i int); drop table pg15_f;   -- flush, so pg_walinspect can read the range
select (:'a'::pg_lsn - :'b'::pg_lsn) as wal_bytes, pg_relation_size('pg15_fpi') as heap_bytes;
select "resource_manager/record_type", count, record_size, fpi_size
  from pg_get_wal_stats(:'b'::pg_lsn, :'a'::pg_lsn, true) where count > 0;
select record_type, record_length, main_data_length, fpi_length, block_ref
  from pg_get_wal_records_info(:'b'::pg_lsn, :'a'::pg_lsn) limit 1;
```

**What to look for:** `wal_bytes` ≈ `heap_bytes`; one `FPI_FOR_HINT` per page; `main_data_length = 0`. **Two traps.** `pg_walinspect` fails with `could not find a valid record after <lsn>` if the range is not yet flushed — hence the dummy transaction. And re-running the `SELECT` on an already-hinted table produces 0 bytes and the same error, so always use a fresh table. Reset with `alter system set wal_log_hints = off` and restart.

### 5. Buy it back with a vacuum

```sql
create table pg15_mit (id int, pad text) with (autovacuum_enabled = off, fillfactor = 100);
insert into pg15_mit select g, repeat('m',60) from generate_series(1,100000) g;
select pg_current_wal_insert_lsn() as b \gset
vacuum (freeze) pg15_mit;
select pg_current_wal_insert_lsn() as a \gset
select (:'a'::pg_lsn - :'b'::pg_lsn) as vacuum_wal;
checkpoint;
select pg_current_wal_insert_lsn() as c \gset
explain (analyze, buffers, costs off, timing off, summary off) select count(*) from pg15_mit;
select (pg_current_wal_insert_lsn() - :'c'::pg_lsn) as read_wal;
```

**What to look for:** `vacuum_wal` around 25× smaller than step 4's `wal_bytes`, and `read_wal = 0` with no `dirtied` on the plan. Then `select to_hex(t_infomask) ... ` → `b02`, the frozen pair.

## Where This Breaks Down

- **The first read after any bulk load is a write, and it is the reader who pays.** The cost lands on whichever query happens to touch the page first — typically the first analytical query after an ETL run, or the first user-facing request after a deploy that backfilled a column. It is invisible in `pg_stat_statements` as anything but unexplained I/O on a `SELECT`. E1's 1,235-page dirtying is 100% of the table, and with checksums on, E4's 9.9 MB of WAL is charged to the same innocent query.
- **With checksums enabled, "read-only replica" and "read-only query" both become misnomers.** Checksums force `XLogHintBitIsNeeded()` true with no way to opt out — the docs are explicit that "if data checksums are enabled, hint bit updates are always WAL-logged and this setting is ignored". The WAL then has to be shipped and replayed on every standby. This is a real argument against enabling checksums that is rarely stated alongside the usual argument for them.
- **A hot standby cannot keep its own hints.** §3's `RecoveryInProgress()` return means a standby re-derives hint bits after every buffer eviction, and only gets them permanently when the primary's FPIs arrive. A read-mostly reporting replica therefore does more `pg_xact` SLRU work than the primary for the same query, indefinitely.
- **The unlocked fast exit means hint-setting is lossy by design and silent about it.** There is no counter anywhere for "hint I declined to write", "hint lost to a race", or "hint lost because the page was evicted clean during recovery". `shared_blks_dirtied` conflates hint dirtying with real dirtying, and as E3 shows it reports zero in exactly the case a diagnostician would most want a signal.
- **The LSN interlock means `synchronous_commit = off` buys write latency and pays for it in read amplification.** Not just once: every read before the WAL flush catches up declines the hint and redoes the SLRU lookup. On a workload that commits asynchronously and reads immediately, hint bits can be defeated almost entirely, and nothing reports that they were.
- **`TransactionIdGetCommitLSN`'s clog-page grouping makes the refusal coarser than necessary.** Returning a later transaction's LSN means a hint can be declined for a transaction whose own commit record is already durable. Harmless, but it widens the window in which asynchronous commits suppress hinting.
- **The whole mechanism assumes the four bits are derivable, which stops being true the moment they are not.** `HEAP_XMIN_FROZEN` is the demonstration: the same two bits, set together, become undroppable. Any future optimisation that wants to cache more in `t_infomask` has to prove derivability first, and that is a much harder property than "idempotent".

## Further Study

- [PostgreSQL 16 docs — 20.5. Write Ahead Log](https://www.postgresql.org/docs/16/runtime-config-wal.html) — `wal_log_hints` and `full_page_writes` in full; the "ignored when checksums are on" sentence is the one that matters here.
- [brandur.org — How Postgres Makes Transactions Atomic](https://brandur.org/postgres-atomicity) — walks the clog→hint-bit relationship from the commit side, and is where to go for the "why is the commit log expensive" half of §1.
- `src/backend/storage/page/README` — 64 lines, and the best single explanation in the tree of why a checksum and a WAL CRC are different mechanisms with different jobs.

## Next Steps

1. **Lesson 16 (subtransactions) still owns the `pg_subtrans` arithmetic, and its cost is still the measurement lesson 14 left it:** 69,984 `Subtrans` `blks_hit` for a 1,069-row scan, 65.5 lookups per tuple. Hint bits are the reason that cliff is survivable at all — the second scan pays none of it — so lesson 16 should state up front which of its lookups hint bits can cache and which they cannot.
2. **Lesson 18 (freezing) inherits a specific debt from §1.** Rule 4's exception is quoted but not opened: why both bits together are not derivable, what `FREEZE_PAGE`'s 227 bytes per page actually contain, and why E5's `fpi_size = 0` would not hold after a checkpoint. The measurement is already in hand.
3. **Lesson 24 (checkpoints) owes the other half of §4.** `lsn <= RedoRecPtr`, `GetRedoRecPtr()`, and `DELAY_CHKPT_START` are all taken on trust here. The interesting question for that lesson: how much of a busy cluster's FPI volume is hint bits rather than real modifications, measured by checkpoint interval.
4. **Instrument declined hints.** `SetHintBits`'s `return` at `heapam_visibility.c` L128 counts nothing, and neither does the race in `MarkBufferDirtyHint`. One counter for declined hints would make the `synchronous_commit = off` interaction in §5/E3 visible in production, where today it presents only as a `SELECT` that keeps doing SLRU reads. This is the same shape of gap as lesson 14's subxid-overflow finding and lesson 13's; the accumulated case across three lessons is now worth writing up as a single proposal rather than three notes.
5. **Measure the checksum case directly.** Everything in §5 used `wal_log_hints` as a stand-in, which the docs endorse ("you can use this setting to test how much extra WAL-logging would occur if your database had data checksums enabled") — but it is a stand-in. A cluster built with `initdb --data-checksums` would confirm the FPI counts are identical and would also let the torn-page detection path be exercised, which `wal_log_hints` alone cannot do.
6. **The standby assertions in §3 are from comments, not measurement** — the same debt lesson 14 recorded for its recovery paragraph, and the same resolution: it needs a streaming replica, which the track does not have until lesson 26.

## Sources

Source files read this run. All but `bufmgr.c` byte-verified equal to upstream `REL_16_15` (`7d3e000c5961a544302072058a1184e9a588837b`) via five `fields:["name","sha"]` directory listings; `bufmgr.c`'s line numbers are argued from its single Debian hunk, as set out in *Where This Fits*.

- [`access/heap/heapam_visibility.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam_visibility.c#L84-L147) — `SetHintBits` comment L84-L113 and body L115-L134, `HeapTupleSetHintBits` L136-L147, and **57 `SetHintBits` call sites across six visibility functions** (`Self` 10, `Toast` 4, `Update` 12, `Dirty` 10, `MVCC` 9, `VacuumHorizon` 11) in the file's 1,790 lines
- [`storage/buffer/bufmgr.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/buffer/bufmgr.c#L4611-L4757) — `MarkBufferDirtyHint` comment L4611-L4624 and body L4625-L4757; `BufferGetLSNAtomic` L3631-L3655; `BufferIsPermanent` L3596-L3623
- [`storage/buffer/README`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/buffer/README#L58-L70) — rule 4 and its frozen-tuple exception
- [`storage/page/README`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/page/README) — in full, 64 lines: checksum validity L15-L22, the torn-page argument L36-L46, the recovery rule L59-L64
- [`access/transam/xloginsert.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/xloginsert.c#L1031-L1116) — `XLogSaveBufferForHint` comment L1031-L1051, body L1052-L1116, `XLOG_FPI_FOR_HINT` insert at L1112; `log_newpage` L1118-L1155 for the `XLOG_FPI` contrast
- [`access/transam/transam.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/transam.c#L368-L405) — `TransactionIdGetCommitLSN`, its one-sided-bound contract and three imprecisions
- [`access/transam/xlog.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/xlog.c#L8061-L8078) — `xlog_redo`'s shared handling of `XLOG_FPI` and `XLOG_FPI_FOR_HINT`
- [`include/access/xlog.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/xlog.h#L113-L115) — `XLogHintBitIsNeeded()` and the `wal_log_hints` declaration
- [`include/access/htup_details.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/htup_details.h#L204-L217) — the four hint bits, `HEAP_XMIN_FROZEN` as their union, and the `HEAP_MOVED` pair `SetHintBits`'s comment still has to mention
- [`utils/adt/numeric.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/adt/numeric.c#L165-L222) — read for today's [Daily Diff](daily-diff.md), fetched whole and found byte-identical: the two-bit format selector L165-L173, header sizes L175-L176, short-format field masks L214-L222

Documentation and articles read this run:

- [PostgreSQL 16 docs — 20.5. Write Ahead Log](https://www.postgresql.org/docs/16/runtime-config-wal.html) — `wal_log_hints`, `full_page_writes`
- [brandur.org — How Postgres Makes Transactions Atomic](https://brandur.org/postgres-atomicity)

Seen in this run's search results but not fetched, so not relied on anywhere above: [doxygen.postgresql.org's `heapam_visibility.c` source view](https://doxygen.postgresql.org/heapam__visibility_8c_source.html) and [postgresqlco.nf's `wal_log_hints` page](https://postgresqlco.nf/doc/en/param/wal_log_hints/).

Measurement environment: PostgreSQL 16.15 (Ubuntu `16.15-0ubuntu0.24.04.1`), x86_64, Linux 6.18, cluster `16/main` on port 5432, pre-installed in the container and started with `pg_ctlcluster 16 main start`. `data_checksums = off`, `full_page_writes = on`, `wal_log_hints` flipped from `off` to `on` by `ALTER SYSTEM` plus a restart for E4 and E5 only. Extensions `pageinspect`, `pg_walinspect`, `pg_visibility`. Throwaway tables all `pg15_*`.

## Takeaways

- **A hint bit is a cache of a fact that is already durable somewhere else.** That single property — derivability — is what licenses the shared-lock write, the lossy race, the silent refusal, and the loss on eviction. Every piece of the design is downstream of it, and `HEAP_XMIN_FROZEN` is the counter-example that shows what breaks when it does not hold.
- **The hard part of `SetHintBits` is not the hint, it is durability ordering.** Nineteen of its twenty lines exist to stop a page asserting a commit that `pg_xact` cannot confirm after a crash. Its answer to "I cannot prove this is safe" is to do nothing and let the next reader try — which is only an acceptable answer because the bit is a cache.
- **`MarkBufferDirtyHint` is the only path that dirties a page under a shared content lock, and it pays for the privilege three times:** an unlocked state test it may get wrong, a page copy instead of an in-place FPI, and a page-LSN write smuggled under the buffer header lock — which then obliges every share-locked LSN reader to take that lock too, via `BufferGetLSNAtomic`.
- **Measured, with checksums or `wal_log_hints` on, a read-only `SELECT` writes WAL roughly equal to the size of the table it reads** — 10,123,544 bytes for a 10,117,120-byte heap, one `FPI_FOR_HINT` per page, `main_data_length = 0`. That is the single number to remember from this lesson.
- **`VACUUM (FREEZE)` straight after a bulk load does the same job for 1/26th of the WAL and makes subsequent reads genuinely free.** The lazy path is the right default for unpredictable access; it is the wrong default for a table you just loaded and know will be scanned.
- **Two counters that do not exist would make this whole mechanism legible:** declined hints and race-lost hints. Their absence is why `synchronous_commit = off` defeating hint bits looks, in production, like a `SELECT` that mysteriously will not stop reading `pg_xact`.
