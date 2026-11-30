<!--
entry-meta
date: 2026-11-30
type: lesson
track: PostgreSQL
lesson: 13
category: Database Internals
title: Transaction identifiers: xid assignment, pg_xact, and the two status bits per transaction
slug: postgres-xid-assignment-pg-xact
-->

# Transaction identifiers: xid assignment, `pg_xact`, and the two status bits per transaction

**2026-11-30 · PostgreSQL Track · Lesson 13 of 35**

## Where This Fits

- **Lesson 12 established** that `t_xmax` is a 32-bit field with *two* namespaces — plain xid or MultiXactId — discriminated by `HEAP_XMAX_IS_MULTI`, and it measured `t_xmax = 8` meaning MultiXactId 8 while live xids were 777-779 ([lesson 12](../2026-11-29-postgres-tuple-locks-locktuple-protocol/README.md)). It used `TransactionIdIsInProgress` and `TransactionIdDidAbort` as black boxes and said so. **This lesson owns the xid side of that field**: where the number comes from, what is recorded about it, and where.
- **This lesson adds** the global counter (`ShmemVariableCache->nextXid`), the lazy-assignment rule that makes a read-only transaction cost zero xids, the `pg_xact` two-bit encoding read byte-for-byte off disk, the SLRU that stores it, and the wraparound limit arithmetic verified against the server's own log line.
- **It sets up lesson 14** (snapshots), which combines *this* module's `TransactionIdDidCommit` with `TransactionIdIsInProgress` in `HeapTupleSatisfiesMVCC`'s decision order, and **lesson 15** (hint bits), which exists entirely because the lookup this lesson measures is too expensive to repeat. Part II closed with lesson 12; this opens Part III.
- **Not in scope, by assignment:** `pg_subtrans` internals and combo CIDs (lesson 16), `pg_multixact`'s offsets and members (lesson 17), freezing and anti-wraparound VACUUM mechanics (lesson 18), the `XLOG_XACT_COMMIT` record's own layout (lesson 23).

**Source provenance.** `apt-get source postgresql-16`, version `16.15-0ubuntu0.24.04.1` — the same build the lab cluster runs, seventh run in a row. The Debian patch series is **still 14 entries**, unchanged from 2026-11-28 and 2026-11-29, and none of the files below are touched by it (the series touches `bufmgr.c`, `procsignal.c`, `postgres.c`, `pgstat_database.c`, `extension.c`, `dfmgr.c`, `guc_tables.c`, `llvmjit.c`). Then the stronger check, per lesson 12's method: **git blob SHAs computed locally and compared against upstream `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b`.** Eleven files matched byte for byte:

| File | local = upstream blob | lines |
|---|---|---|
| `access/transam/varsup.c` | `334adac0` | 678 |
| `access/transam/clog.c` | `4a431d58` | 1028 |
| `access/transam/transam.c` | `7629904b` | 405 |
| `access/transam/xact.c` | `91dbfcc0` | 6279 |
| `access/transam/slru.c` | `71ac70fb` | 1615 |
| `access/transam/README` | `6de23787` | 913 |
| `include/access/clog.h` | `d99444f0` | 63 |
| `include/access/transam.h` | `f5af6d30` | 375 |
| `include/access/slru.h` | `a8a424d9` | 174 |
| `storage/ipc/procarray.c` | `c81c32d0` | 5263 |
| `storage/lmgr/README.barrier` | `f78e5ac8` | 197 |

Four directory listings, no file contents in context. Every permalink below is that commit. Next patch-series re-verification is due at the Part IV boundary (lesson 20).

---

## 1. The namespace before the counter

`TransactionId` is `uint32`. Four values are special, and the reason matters for everything after:

```c
#define InvalidTransactionId        ((TransactionId) 0)
#define BootstrapTransactionId      ((TransactionId) 1)
#define FrozenTransactionId         ((TransactionId) 2)
#define FirstNormalTransactionId    ((TransactionId) 3)
#define MaxTransactionId            ((TransactionId) 0xFFFFFFFF)
```

— [`transam.h:31-35`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/transam.h#L31-L35)

Three consequences, all load-bearing:

- **`TransactionIdIsNormal(xid)` is `xid >= 3`**, and every comparison function branches on it. `TransactionIdPrecedes` ([`transam.c:280-293`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/transam.c#L280-L293)) is nine lines:

```c
	if (!TransactionIdIsNormal(id1) || !TransactionIdIsNormal(id2))
		return (id1 < id2);

	diff = (int32) (id1 - id2);
	return (diff < 0);
```

  Unsigned subtraction, reinterpreted as signed. For two normal xids this is modulo-2^32 comparison: **for every xid, exactly 2^31 - 1 others are "older" and 2^31 - 1 are "newer"**, and the relation is *not* transitive across the whole space. The docs state the same thing from the other side: *"Normal XIDs are compared using modulo-2^32 arithmetic. This means that for every normal XID, there are two billion XIDs that are 'older' and two billion that are 'newer'"* ([routine-vacuuming](https://www.postgresql.org/docs/16/routine-vacuuming.html)). The special xids get plain unsigned comparison because 1 and 2 must always compare as older than everything.

- **`TransactionIdAdvance` skips the special range on wrap**, so a counter never lands on 0, 1 or 2:

```c
#define TransactionIdAdvance(dest)	\
	do { \
		(dest)++; \
		if ((dest) < FirstNormalTransactionId) \
			(dest) = FirstNormalTransactionId; \
	} while(0)
```

  — [`transam.h:91-96`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/transam.h#L91-L96)

- **`FrozenTransactionId` = 2 compares older than every normal xid forever.** That is the whole trick of freezing (lesson 18): a tuple whose `t_xmin` is 2 needs no `pg_xact` lookup at all, because `TransactionLogFetch` short-circuits it to `TRANSACTION_STATUS_COMMITTED` before touching the SLRU ([`transam.c:67-74`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/transam.c#L67-L74)).

### FullTransactionId: the counter is 64-bit, the storage is not

`VariableCacheData.nextXid` is a `FullTransactionId` — a `uint64` wrapped in a struct *specifically* to block implicit conversion:

```c
typedef struct FullTransactionId
{
	uint64		value;
} FullTransactionId;
```

— [`transam.h:65-68`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/transam.h#L65-L68), with `EpochFromFullTransactionId(x)` = `value >> 32` and `XidFromFullTransactionId(x)` = `(uint32) value`.

So the *allocator* never wraps; the epoch counts how many times the low 32 bits have. But **nothing on a heap page, in a WAL record, or in `pg_xact` stores the epoch.** The docs are explicit: *"The internal transaction ID type `xid` is 32 bits wide and wraps around every 4 billion transactions. A 32-bit epoch is incremented during each wraparound. There is also a 64-bit type `xid8` which includes this epoch and therefore does not wrap around during the life of an installation"* ([transaction-id](https://www.postgresql.org/docs/16/transaction-id.html)). `pg_current_xact_id()` returns `xid8`; `t_xmin` is 32 bits. That asymmetry is the entire reason lessons 18 and 19 exist.

`FullTransactionIdAdvance` has to re-implement the skip, and the comment explains the subtlety — it steps over values that *would look* special if truncated to 32 bits:

```c
	dest->value++;
	if (FullTransactionIdPrecedes(*dest, FirstNormalFullTransactionId))
		return;
	while (XidFromFullTransactionId(*dest) < FirstNormalTransactionId)
		dest->value++;
```

— [`transam.h:127-138`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/transam.h#L127-L138)

### Where the counter lives

One struct in shared memory, with fields deliberately protected by *different* LWLocks and a comment admitting why ("For largely historical reasons, there is just one struct"):

| Field | Lock | Role |
|---|---|---|
| `nextXid` (FullTransactionId) | `XidGenLock` | next xid to assign |
| `oldestXid` | `XidGenLock` | cluster-wide minimum `datfrozenxid` |
| `xidVacLimit` | `XidGenLock` | start forcing autovacuum |
| `xidWarnLimit` | `XidGenLock` | start issuing WARNINGs |
| `xidStopLimit` | `XidGenLock` | refuse to assign |
| `xidWrapLimit` | `XidGenLock` | "where the world ends" (its own comment) |
| `latestCompletedXid` | `ProcArrayLock` | newest completed full xid — **lesson 14's `xmax`** |
| `xactCompletionCount` | `ProcArrayLock` | snapshot-cache invalidation counter |
| `oldestClogXid` | `XactTruncationLock` | oldest xid safe to look up in clog |

— [`transam.h:209-255`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/transam.h#L209-L255)

Three different locks on one cache line region. `latestCompletedXid` and `xactCompletionCount` are lesson 14's; `oldestClogXid` is the guard that stops a visibility check from reading a truncated-away `pg_xact` page.

---

## 2. Assignment is lazy, and that is measurable

`xact.c` never assigns an xid at `BEGIN`. `GetCurrentTransactionId` assigns on demand; `GetCurrentTransactionIdIfAny` does not:

```c
TransactionId
GetCurrentTransactionId(void)
{
	TransactionState s = CurrentTransactionState;

	if (!FullTransactionIdIsValid(s->fullTransactionId))
		AssignTransactionId(s);
	return XidFromFullTransactionId(s->fullTransactionId);
}
```

— [`xact.c:444-452`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/xact.c#L444-L452); the `IfAny` variant at [`xact.c:461-465`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/xact.c#L461-L465) is a bare field read.

**Measured, in `pg13lab` on PostgreSQL 16.15:**

```
BEGIN                                 -> pg_current_xact_id_if_assigned() = NULL
SELECT count(*) FROM pg13_t           -> NULL
INSERT INTO pg13_t VALUES (1,'a')     -> 743
pg_snapshot_xmin(pg_current_snapshot()) -> 743
```

The xid appears at the `INSERT`, not at `BEGIN`, not at the `SELECT`. And then the delta table — `nextXid` sampled via `pg_snapshot_xmax(pg_current_snapshot())` before and after each statement, each statement in its own autocommit transaction:

| Statement | xids consumed |
|---|---|
| `SELECT 1` | **0** |
| `SELECT count(*) FROM pg13_x` | **0** |
| `SELECT ... FOR SHARE` | 1 |
| `SELECT ... FOR UPDATE` | 1 |
| `UPDATE` matching **one** row | 1 |
| `UPDATE` matching **zero** rows | **0** |
| `DELETE` matching **zero** rows | **0** |
| `CREATE TEMP TABLE` | **2** |
| `VACUUM pg13_x` | **0** |
| `VACUUM FREEZE pg13_x` | **0** |
| `ANALYZE pg13_x` | 1 |
| `SET work_mem` | **0** |
| `BEGIN; LOCK TABLE pg13_x; COMMIT` | 1 |
| `SELECT pg_current_xact_id()` | 1 |
| `BEGIN; INSERT; ROLLBACK` | 1 |
| `CHECKPOINT` | **0** |
| 200 separate read-only psql sessions | **0** |

Four of those rows are worth more than the rest:

- **An `UPDATE` or `DELETE` that matches no rows consumes no xid.** The xid is taken inside `heap_update`/`heap_delete`, i.e. per *modified tuple*, not per statement that *could* modify one. Zero rows touched, zero xids burned.
- **`LOCK TABLE` consumes one**, even though it writes no data. At `wal_level >= replica` an AccessExclusiveLock has to be logged for the standby's benefit, and that log record needs an xid to be attributed to.
- **`CREATE TEMP TABLE` consumes two.** The DDL plus the temp-schema/relation bookkeeping; both are catalog writes.
- **`VACUUM` consumed zero here.** `varsup.c`'s own comment warns that *"VACUUM requires an XID if it truncates at `wal_level!=minimal`"* and that `VACUUM (ANALYZE)` assigns one ([`varsup.c:368-377`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L368-L377)) — so this 0 is a property of *this* table (nothing to truncate), not of VACUUM in general. Honest limit: I did not construct the truncating case.

And the WAL side, measured with `pg_wal_lsn_diff` with autovacuum off:

- **200 read-only transactions: 0 bytes of WAL.** Exactly zero, not "nearly".
- **10,000 xid-only transactions** (`PERFORM pg_current_xact_id(); COMMIT;` in a loop): 393,296 bytes = **39.3 bytes per transaction**. That is a bare `XLOG_XACT_COMMIT` record and nothing else — the floor price of having an xid at all.

A first measurement of the first read-only batch came out at 7,936 bytes for 200 transactions, which is suspiciously close to 39.7 bytes each. Autovacuum was running on a table that had just taken 335k inserts. With `autovacuum='off'` the number is 0. **The confound was real and the corrected number is the one above.**

### GetNewTransactionId: what happens under XidGenLock

[`varsup.c:49-255`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L49-L255), in order:

1. **Three refusals before the lock.** `IsInParallelMode()` → `elog(ERROR, "cannot assign TransactionIds during a parallel operation")`; bootstrap mode returns `BootstrapTransactionId` without touching the counter; `RecoveryInProgress()` → `elog(ERROR, ...)`. A hot standby therefore cannot assign an xid *at all*, which is why read-only queries are the only thing it can serve.
2. `LWLockAcquire(XidGenLock, LW_EXCLUSIVE)`, read `nextXid`.
3. **The wraparound gate**, and note the structure: the whole warning path is entered only when `xid >= xidVacLimit`, and it **releases `XidGenLock` before doing anything that could block** — because `get_database_name()` does catalog access and could deadlock against a lock held here. It then re-acquires and *re-reads* `nextXid` ([`varsup.c:162-166`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L162-L166)). The autovac signal is throttled to `(xid % 65536) == 0` to avoid swamping the postmaster.
4. **`ExtendCLOG(xid); ExtendCommitTs(xid); ExtendSUBTRANS(xid);`** — still under `XidGenLock`. Three SLRUs get room for this xid *before* the counter moves.
5. **`FullTransactionIdAdvance(&ShmemVariableCache->nextXid)`** — and the comment says exactly why this order: *"This must not happen until after we have successfully completed ExtendCLOG() --- if that routine fails, we want the next incoming transaction to try it again. We cannot assign more XIDs until there is CLOG space for them."* ([`varsup.c:181-186`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L181-L186))
6. **Publish to the ProcArray, still under `XidGenLock`:** `MyProc->xid = xid; ProcGlobal->xids[MyProc->pgxactoff] = xid;`. `transam/README` gives the reason in one sentence: *"If a backend released XidGenLock before storing its XID into `ProcGlobal->xids[]`, then it would be possible for another backend to allocate and commit a later XID, causing latestCompletedXid to pass the first backend's XID, before that value became visible in the ProcArray."* ([`README:280-284`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/README#L280-L284))
7. For a subxact: append to `MyProc->subxids.xids[]` if `nxids < PGPROC_MAX_CACHED_SUBXIDS`, else set `overflowed = true`. **`pg_write_barrier()` sits between the array store and the count increment** ([`varsup.c:244-246`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L244-L246)) — see the Daily Diff digest for today, which deep-dives exactly this pairing.
8. `LWLockRelease(XidGenLock)`.

**So one xid assignment is: one exclusive LWLock acquisition, three SLRU extension checks (each a cheap `TransactionIdToPgIndex(xid) != 0` test in the common case), one 64-bit increment, two shared-memory stores.** Measured throughput for the whole commit path around it: **125,082 xids/s** for 33,000 xid-only transactions single-backend, and **146,127 xids/s** for 1.2M. Under 24 concurrent pgbench clients doing one INSERT each: **20,984 tps**, consuming **exactly 335,497 xids for 335,496 transactions** — one per transaction, plus my probe. No waste, no gaps.

### Diagram: the assignment path and its lock scopes

```mermaid
flowchart TD
    A["GetCurrentTransactionId()  xact.c:444"] -->|"fullTransactionId invalid"| B["AssignTransactionId()  xact.c:626"]
    A -->|"already assigned"| Z["return existing xid"]
    B --> B1["recurse up: parents without xids first"]
    B1 --> C["GetNewTransactionId(isSubXact)  varsup.c:49"]

    subgraph GATE["before any lock"]
      C --> C1{"IsInParallelMode?"}
      C1 -->|yes| E1["ERROR: cannot assign TransactionIds during a parallel operation"]
      C1 -->|no| C2{"RecoveryInProgress?"}
      C2 -->|yes| E2["ERROR: cannot assign TransactionIds during recovery"]
    end

    C2 -->|no| L1["LWLockAcquire XidGenLock EXCLUSIVE"]

    subgraph HELD["XidGenLock held EXCLUSIVE"]
      L1 --> R1["read nextXid"]
      R1 --> G{"xid &gt;= xidVacLimit ?"}
      G -->|yes| GO["release lock, signal autovac, WARNING or ERROR, re-acquire, re-read nextXid"]
      GO --> X1
      G -->|no| X1["ExtendCLOG, ExtendCommitTs, ExtendSUBTRANS"]
      X1 --> ADV["FullTransactionIdAdvance nextXid"]
      ADV --> PUB["MyProc-&gt;xid = xid ; ProcGlobal-&gt;xids[pgxactoff] = xid"]
      PUB --> SUB["subxact: subxids.xids[n] = xid ; pg_write_barrier() ; count = n+1"]
    end

    SUB --> L2["LWLockRelease XidGenLock"]
    L2 --> POST["SubTransSetParent, RegisterPredicateLockingXid, XactLockTableInsert"]
    POST --> Z2["return FullTransactionId"]
```

The two things to read off this: **`ExtendCLOG` runs before the counter moves**, and **the ProcArray store happens inside the lock**. Both orderings are correctness, not optimisation.

---

## 3. `pg_xact`: two bits, and the arithmetic that finds them

Four status codes, two bits, all-zeroes as the initial state:

```c
#define TRANSACTION_STATUS_IN_PROGRESS		0x00
#define TRANSACTION_STATUS_COMMITTED		0x01
#define TRANSACTION_STATUS_ABORTED			0x02
#define TRANSACTION_STATUS_SUB_COMMITTED	0x03
```

— [`clog.h:27-30`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/clog.h#L27-L30)

The whole address decomposition is five macros:

```c
#define CLOG_BITS_PER_XACT	2
#define CLOG_XACTS_PER_BYTE 4
#define CLOG_XACTS_PER_PAGE (BLCKSZ * CLOG_XACTS_PER_BYTE)
#define CLOG_XACT_BITMASK	((1 << CLOG_BITS_PER_XACT) - 1)

#define TransactionIdToPage(xid)	((xid) / (TransactionId) CLOG_XACTS_PER_PAGE)
#define TransactionIdToPgIndex(xid) ((xid) % (TransactionId) CLOG_XACTS_PER_PAGE)
#define TransactionIdToByte(xid)	(TransactionIdToPgIndex(xid) / CLOG_XACTS_PER_BYTE)
#define TransactionIdToBIndex(xid)	((xid) % (TransactionId) CLOG_XACTS_PER_BYTE)
```

— [`clog.c:60-68`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L60-L68)

At `BLCKSZ = 8192`: **`CLOG_XACTS_PER_PAGE` = 32,768**. With `SLRU_PAGES_PER_SEGMENT = 32` ([`slru.h:34`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/slru.h#L34)), one segment file is **256 KB and holds 1,048,576 xids** — slru.h's own comment says "1M transactions for CLOG". The whole 32-bit space is **1 GB across 4,096 segment files**, named `%04X` by [`slru.c:63-64`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/slru.c#L63-L64).

Note what is *not* here: no per-xid timestamp, no xid, no length. The xid **is** the address. `pg_xact` is a bit array indexed by transaction id, which is why it costs 0.25 bytes per transaction and why its entries cannot be relocated or compacted — only truncated from the old end.

### Diagram: xid to bit position

```mermaid
flowchart LR
    X["xid = 756"] --> P["TransactionIdToPage = 756 / 32768 = page 0"]
    X --> I["TransactionIdToPgIndex = 756 % 32768 = 756"]
    I --> B["TransactionIdToByte = 756 / 4 = byte 189"]
    X --> K["TransactionIdToBIndex = 756 % 4 = 0"]
    K --> S["bshift = 0 * 2 = 0"]
    P --> F["file pg_xact/0000, offset = page*8192 + 189 = 189"]
    B --> F

    subgraph BYTE["byte 189 of page 0 = 0x99 = binary 1001 1001"]
      direction LR
      N3["bits 7..6 = 10<br/>xid 759 ABORTED"]
      N2["bits 5..4 = 01<br/>xid 758 COMMITTED"]
      N1["bits 3..2 = 10<br/>xid 757 ABORTED"]
      N0["bits 1..0 = 01<br/>xid 756 COMMITTED"]
    end

    F --> BYTE
    S --> N0
```

**That byte is measured, not drawn.** The experiment: burn xids until `nextXid % 4 == 0` (landed on 756), then run four transactions in order — commit, rollback, commit, rollback — `CHECKPOINT` to flush the SLRU, and read one byte with `pg_read_binary_file('pg_xact/0000', 189, 1)`:

```
aligned: next xid to be assigned = 756  (756 % 4 = 0)
assigned: 756(commit) 757(abort) 758(commit) 759(abort)

byte=0x99       -> 0b10011001

 bindex | xid | two_bits |  decoded
--------+-----+----------+-----------
      0 | 756 |        1 | COMMITTED
      1 | 757 |        2 | ABORTED
      2 | 758 |        1 | COMMITTED
      3 | 759 |        2 | ABORTED
```

Predicted 0x99 from `0x01 | (0x02<<2) | (0x01<<4) | (0x02<<6)`; read 0x99. **Four transactions' entire durable fate is one byte**, and the order inside the byte is little-end-first by `bindex`, so the byte reads *backwards* relative to xid order when you print it in hex.

A second check from the page-1 boundary: after burning 33,000 xids, the byte at file offset 8192 (page 1, byte 0, i.e. xids 32768-32771) read **`0x55` = `0b01010101`** — four consecutive committed transactions. Same encoding, different page.

---

## 4. Writing the two bits

Four layers, each with a distinct job:

| Function | Scope | Job |
|---|---|---|
| `TransactionIdCommitTree` / `AbortTree` | transam.c:240/270 | the intended entry point; picks the status constant |
| `TransactionIdSetTreeStatus` | clog.c:162 | split the xid tree by **page**, insert the SUB_COMMITTED phase if needed |
| `TransactionIdSetPageStatus` | clog.c:272 | one page; **try conditional lock, else group update, else wait** |
| `TransactionIdSetStatusBit` | clog.c:569 | the read-modify-write of one byte |

The innermost one is eight lines of bit work and is worth reading as written:

```c
	int			byteno = TransactionIdToByte(xid);
	int			bshift = TransactionIdToBIndex(xid) * CLOG_BITS_PER_XACT;
	...
	byteval = *byteptr;
	byteval &= ~(((1 << CLOG_BITS_PER_XACT) - 1) << bshift);
	byteval |= (status << bshift);
	*byteptr = byteval;
```

— [`clog.c:571-603`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L571-L603)

`/* note this assumes exclusive access to the clog page */`. It does: the assertion above it requires the current value to be 0, or SUB_COMMITTED moving to a final state, or already equal to the target ([`clog.c:594-597`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L594-L597)). **A `pg_xact` entry is written at most twice in its life and never goes backwards.**

### Why SUB_COMMITTED exists: atomicity is page-scoped

`TransactionIdSetTreeStatus` scans the subxids for the first one on a different page than the parent. If they are all on the parent's page, one call sets everything under one lock and the commit is atomic. If not, it runs the three-phase dance, and the header comment spells the example out ([`clog.c:131-152`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L131-L152)): mark off-page subxids SUB_COMMITTED, then atomically set the parent and its same-page subxids COMMITTED, then come back and finish the off-page ones. *"Note that as far as concurrent checkers are concerned, main transaction commit as a whole is still atomic."*

**0x03 is therefore a crash-window-only value on disk.** It is written, then overwritten, under one lock within a single `TransactionIdSetPageStatus` call per page. I did not succeed in observing a persisted 0x03 and did not construct the crash window that would show one — **stated as not verified**; the recovery side of it (`TransactionIdSetStatusBit`'s `InRecovery && status == SUB_COMMITTED && curval == COMMITTED` no-op at [`clog.c:586-588`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L586-L588)) exists precisely because replay re-performs both phases.

### The group update, and why it never fired

`TransactionIdSetPageStatus` has a three-way ladder: `LWLockConditionalAcquire(XactSLRULock)` → do it yourself; failed → `TransactionGroupUpdateXidStatus` → one leader does it for a lock-free linked list of followers; that declined → block on the lock. Eligibility is strict ([`clog.c:295-300`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L295-L300)): `all_xact_same_page`, `xid == MyProc->xid`, `nsubxids <= THRESHOLD_SUBTRANS_CLOG_OPT` (= 5), and the subxids must `memcmp`-equal `MyProc->subxids.xids`. The list is a CAS push onto `procglobal->clogGroupFirst` with the page number as the join condition, and a follower sleeps on `PGSemaphoreLock(proc->sem)` under wait event `XactGroupUpdate` ([`clog.c:434-497`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L434-L497)).

**Measured: it never ran.** 24 pgbench clients, 335,496 single-INSERT transactions in 16 s at 20,984 tps, 3,425 wait-event samples at 40 ms:

| wait_event | samples | share |
|---|---|---|
| `WALWrite` | 2,619 | 76.5% |
| *(null — running)* | 535 | 15.6% |
| `WALSync` | 154 | 4.5% |
| `ClientRead` | 102 | 3.0% |
| `BufferContent` | 12 | 0.35% |
| `SpinDelay` | 2 | 0.06% |
| `ProcArray` | 1 | 0.03% |
| **`XactGroupUpdate`** | **0** | **0** |
| **`XactSLRU`** | **0** | **0** |

Zero samples on either clog wait event. The reading: **on this machine the commit path is serialised by WAL flush long before `XactSLRULock` can become contended** — 81% of samples are in `WALWrite`/`WALSync`. The clog group-update optimisation is for machines where the WAL bottleneck has already been removed (fast NVMe, `synchronous_commit=off`, many cores); on 2 vCPU with default `synchronous_commit=on` it is dead code. Honest limit: this is the **same 40 ms sampling floor that has now blocked lessons 10, 11, 12 and 13** — a 2 µs `XactSLRULock` wait would be invisible to it. The *absence* of samples is weak evidence for "never"; the *presence* of 2,619 `WALWrite` samples is strong evidence for what the real bottleneck is.

### What `pg_xact` costs in WAL: almost nothing

`clog.c`'s header comment states the rule: *"this module generates an XLOG record whenever a new CLOG page is initialized to zeroes. Other writes of CLOG come from recording of transaction commit or abort in xact.c, which generates its own XLOG records for these events and will re-perform the status update on redo; so we need make no additional XLOG entry here."* ([`clog.c:13-17`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L13-L17))

Measured. Burning 33,000 xids across the page-0/page-1 boundary produced **exactly one** CLOG record in `pg_waldump`:

```
rmgr: CLOG  len (rec/tot): 30/30, tx: 0, lsn: 0/01AB1078, desc: ZEROPAGE page 1
```

**30 bytes per 32,768 transactions = 0.00092 bytes of WAL per transaction** for clog extension. And note `tx: 0`: the record carries *no* xid, because `ExtendCLOG` runs inside `GetNewTransactionId` *before* the new xid is published to `MyProc` — the zeroing is attributed to nobody. The file grew 8,192 → 16,384 bytes at the same moment: **SLRU segments are extended one page at a time, not preallocated.**

---

## 5. Reading the two bits

```c
	slotno = SimpleLruReadPage_ReadOnly(XactCtl, pageno, xid);
	byteptr = XactCtl->shared->page_buffer[slotno] + byteno;
	status = (*byteptr >> bshift) & CLOG_XACT_BITMASK;
	lsnindex = GetLSNIndex(slotno, xid);
	*lsn = XactCtl->shared->group_lsn[lsnindex];
	LWLockRelease(XactSLRULock);
```

— [`clog.c:650-658`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L650-L658)

A shift and a mask, behind a page read that may do I/O. One floor above it sits a one-element cache that is three static variables:

```c
static TransactionId cachedFetchXid = InvalidTransactionId;
static XidStatus cachedFetchXidStatus;
static XLogRecPtr cachedCommitLSN;
```

— [`transam.c:33-35`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/transam.c#L33-L35)

`TransactionLogFetch` checks it first, then short-circuits non-normal xids, then calls into clog, and then — the important line — **refuses to cache non-final states**:

```c
	if (xidstatus != TRANSACTION_STATUS_IN_PROGRESS &&
		xidstatus != TRANSACTION_STATUS_SUB_COMMITTED)
	{
		cachedFetchXid = transactionId;
		...
	}
```

— [`transam.c:85-91`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/transam.c#L85-L91)

The comment is the reason: *"We only cache status that is guaranteed not to change."* A one-element cache is correct here **only because the cached values are immutable**, and it is useful because of the access pattern it was built for — the header says *"for example when scanning a table just after a bulk insert, update, or delete"*, where every tuple on the page carries the same `t_xmin`.

### The asymmetry: IN_PROGRESS means two different things

`TransactionIdDidAbort`'s own header is the warning ([`transam.c:181-185`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/transam.c#L181-L185)):

> *"Returns true only for explicitly aborted transactions, as transactions implicitly aborted due to a crash will commonly still appear to be in-progress in the clog. Most of the time `TransactionIdDidCommit()`, with a preceding `TransactionIdIsInProgress()` check, should be used instead of `TransactionIdDidAbort()`."*

**Measured, and this is the result of the lesson.** Two transactions, both of which failed to commit:

- xid 33765: `BEGIN; INSERT; ROLLBACK` — an explicit rollback.
- xid 33766: `BEGIN; INSERT;` then `kill -9` on that backend pid, which took the whole postmaster into crash-restart. Recovery log: `database system was not properly shut down; automatic recovery in progress / redo starts at 0/1ADA920 / redo done at 0/1AFA6B0`.

After recovery, `CHECKPOINT`, then one byte off disk — file offset `page*8192 + byteno` = `1*8192 + 249` = **8441**:

```
  xid  | page | byteno | bshift | file_offset | byte | two_bits | pg_xact_status
-------+------+--------+--------+-------------+------+----------+----------------
 33765 |    1 |    249 |      2 |        8441 | 0x09 |        2 | aborted
 33766 |    1 |    249 |      4 |        8441 | 0x09 |        0 | aborted
```

One byte, `0x09` = `0b00001001`, holding four xids:

| bindex | xid | bits | stored state | what happened |
|---|---|---|---|---|
| 0 | 33764 | `01` | COMMITTED | committed normally |
| 1 | 33765 | `10` | **ABORTED** | explicit `ROLLBACK` wrote the bits |
| 2 | 33766 | `00` | **IN_PROGRESS** | crashed; **nothing was ever written** |
| 3 | 33767 | `00` | IN_PROGRESS | not yet assigned |

**`pg_xact_status()` reports `aborted` for both 33765 and 33766, but the stored bits differ: `10` and `00`.** The SQL-level answer is *derived* — not in the ProcArray and not committed therefore aborted — while the stored answer for a crashed transaction is **permanently `00`, indistinguishable from a transaction that has not started yet.** The row the crashed transaction inserted is invisible (`SELECT count(*) FROM pg13_crash` → 0, `xmin` column empty), and `nextXid` came back as 33767 — the counter did not go backwards, because recovery restores it from the checkpoint and advances it past every xid seen in WAL.

This is the fact that makes lesson 14 non-trivial: **`TRANSACTION_STATUS_IN_PROGRESS` is not a state, it is the absence of one.** A visibility check cannot read it as "still running"; it has to ask the ProcArray, and only the *combination* of a clog lookup and `TransactionIdIsInProgress` distinguishes a live transaction from a dead one. And it is the fact that makes crash recovery cheap: **aborting the in-flight transactions of a crash costs zero writes**, because the default state already means "did not commit".

### What a lookup costs: the SLRU is a 32-page window

`CLOGShmemBuffers()` is one line:

```c
	return Min(128, Max(4, NBuffers / 512));
```

— [`clog.c:680-683`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L680-L683)

With `shared_buffers = 128 MB` = 16,384 blocks: `16384/512` = **32 CLOG buffers** = 32 pages = **1,048,576 xids of cache**, i.e. exactly one segment file's worth. (A cluster would need `shared_buffers >= 64 GB` to reach the 128 cap.)

`pg_stat_slru` makes the whole thing observable without a debugger. Measured across 1.2M xid-only transactions:

| | before | after 1.2M xids |
|---|---|---|
| `blks_zeroed` | 10 | **47** |
| `blks_hit` | 681,008 | **1,881,008** |
| `blks_read` | 4 | 4 |
| `blks_written` | 2 | 8 |

37 pages zeroed for 1,200,000 xids — `1200000/32768` = 36.6, matching. And `pg_xact` on disk:

```
 file |  size
------+--------
 0000 | 262144     <- exactly 32 pages, the full segment
 0001 | 139264
```

**262,144 bytes = 256 KB exactly**, then a new file. `SLRU_PAGES_PER_SEGMENT = 32` and `CLOG_XACTS_PER_PAGE = 32768` confirmed from the filesystem.

Then the point of the whole exercise. With `nextXid` at 1,579,265 and only 32 pages resident, page 0 cannot still be cached. Asking for the status of xid 756:

```
pg_xact_status(756) = committed
Xact blks_read: 4 -> 5  (delta=1)
pg_xact_status(757) = aborted      -- same page
blks_read after second lookup = 5  (delta=0)
```

**One disk read for the first ancient xid, zero for the second on the same page.** This is lesson 12's handover made concrete: *a visibility check can do I/O*. 1.88 million hits against 5 reads in the whole lifetime of this cluster — and the reason the hit ratio is that absurd is the **access pattern, not the cache size**: writes always go to the newest page, so the 32-buffer window is effectively a write buffer. Reads only miss when something asks about an *old* xid, which means a table with unfrozen tuples older than a million transactions. That is exactly the workload freezing exists to eliminate.

---

## 6. The limits, computed and then read back from the server

`SetTransactionIdLimit` ([`varsup.c:344-424`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L344-L424)) derives four thresholds from one input, the cluster-wide oldest `datfrozenxid`:

| Threshold | Formula | Source |
|---|---|---|
| `xidWrapLimit` | `oldest + (MaxTransactionId >> 1)` = `oldest + 0x7FFFFFFF` | varsup.c:362 |
| `xidStopLimit` | `xidWrapLimit - 3,000,000` | varsup.c:378 |
| `xidWarnLimit` | `xidWrapLimit - 40,000,000` | varsup.c:392 |
| `xidVacLimit` | `oldest + autovacuum_freeze_max_age` | varsup.c:411 |

Each has a `< FirstNormalTransactionId` fixup, and the 3M comment explains the choice: *"This leaves lots of room for the DBA to fool around fixing things in a standalone backend... Also, at default BLCKSZ, this leaves two completely-idle segments. In the event of edge-case bugs involving page or segment arithmetic, idle segments render the bugs unreachable outside of single-user mode."* 3,000,000 xids is 91.5 pages, i.e. just under three segments — **the margin is sized in SLRU segments, not in transactions.**

The 40M comment is the one everyone quotes: *"if you let your gas gauge get down to 2% of full, would you be looking for the next gas station? ... (No, we're not gonna make this configurable. If you know enough to configure it, you know enough to not get in this kind of trouble in the first place.)"*

**Verified end to end.** This cluster: all four databases at `datfrozenxid = 722`, `autovacuum_freeze_max_age = 200000000`. Predicted from the formulas:

```
xidWrapLimit = 722 + 0x7FFFFFFF  = 2147484369
xidStopLimit = wrap - 3,000,000  = 2144484369
xidWarnLimit = wrap - 40,000,000 = 2107484369
xidVacLimit  = 722 + 200000000   =  200000722
```

Then `log_min_messages = debug1` and a restart, so `SetTransactionIdLimit`'s own `ereport(DEBUG1, ...)` prints its answer:

```
DEBUG:  transaction ID wrap limit is 2147484369, limited by database with OID 1
```

**2147484369 predicted, 2147484369 printed.** OID 1 is `template1` — all four databases tie at 722, and the "limiting" database is just whichever the catalog scan saw first, which is worth knowing before you go hunting for a problem in it.

Headroom on this cluster at `nextXid = 33767`: **2,144,450,602 transactions to `xidStopLimit`**. At the 146k xids/s measured here, that is about 170 days of nothing but xid-burning — which is the real answer to "how urgent is wraparound": not urgent per transaction, urgent per *unfrozen table*.

---

## Hands-On

A cluster, `pageinspect` not even required. Scripts must live in `/var/tmp/lab` and be `chown postgres`; the scratchpad path is not readable by the server.

**1. Watch an xid appear.** One session, nothing clever:

```sql
CREATE TABLE pg13_t(id int primary key, v text);
BEGIN;
  SELECT pg_current_xact_id_if_assigned();   -- NULL
  SELECT count(*) FROM pg13_t;               -- a real read
  SELECT pg_current_xact_id_if_assigned();   -- still NULL
  INSERT INTO pg13_t VALUES (1,'a');
  SELECT pg_current_xact_id_if_assigned();   -- now a number
COMMIT;
```

*What to look for:* the number appears at the `INSERT`, not at `BEGIN`. Then re-run the whole block but replace the `INSERT` with `UPDATE pg13_t SET v='z' WHERE id = -1`. **Still NULL.** A statement that could have written but didn't costs nothing.

**2. Read the two bits yourself.** Align to a byte, then write four known statuses:

```bash
# in bash, as postgres
q(){ psql -X -d pg13lab -t -A -c "$1"; }
for i in 1 2 3 4; do
  n=$(q "SELECT pg_snapshot_xmax(pg_current_snapshot())::text")
  [ $((n % 4)) -eq 0 ] && break
  q "SELECT pg_current_xact_id()" >/dev/null
done
BASE=$(q "SELECT pg_snapshot_xmax(pg_current_snapshot())::text"); echo "BASE=$BASE"
psql -X -q -d pg13lab -c "BEGIN" -c "SELECT pg_current_xact_id()" -c "COMMIT"   >/dev/null
psql -X -q -d pg13lab -c "BEGIN" -c "SELECT pg_current_xact_id()" -c "ROLLBACK" >/dev/null
psql -X -q -d pg13lab -c "BEGIN" -c "SELECT pg_current_xact_id()" -c "COMMIT"   >/dev/null
psql -X -q -d pg13lab -c "BEGIN" -c "SELECT pg_current_xact_id()" -c "ROLLBACK" >/dev/null
psql -X -q -d pg13lab -c "CHECKPOINT"
```

```sql
-- decode the byte. page*8192 + byteno is the FILE offset; forgetting the
-- page term is the one mistake that will silently give you another byte.
WITH v(x) AS (VALUES (:BASE::bigint)),
     c AS (SELECT x, (x/32768)::int page, ((x%32768)/4)::int byteno FROM v)
SELECT i AS bindex, (SELECT x FROM c)+i AS xid,
       (get_byte(pg_read_binary_file('pg_xact/0000',
          (SELECT page*8192+byteno FROM c), 1), 0) >> (i*2)) & 3 AS two_bits
FROM generate_series(0,3) i;
```

*What to look for:* `0x99`, and bits that run commit/abort/commit/abort from `bindex` 0 upward. Predict the byte before you read it.

**3. Make the crashed-vs-rolled-back distinction appear.** The experiment that produced the `0x09` table above:

```bash
psql -X -q -d pg13lab -c "BEGIN" -c "INSERT INTO pg13_crash VALUES(2,'crashed')" \
                       -c "SELECT pg_sleep(60)" >/dev/null 2>&1 &
sleep 4
read PID XC < <(q "SELECT pid||' '||backend_xid FROM pg_stat_activity
                   WHERE datname='pg13lab' AND backend_xid IS NOT NULL
                     AND query LIKE '%pg_sleep%' LIMIT 1")
kill -9 "$PID"      # takes the postmaster into crash-restart
```

*What to look for:* after recovery, `pg_xact_status` says `aborted` but the stored two bits are `00`, while an explicitly rolled-back xid in the same byte reads `10`. Do **not** read the xid out of the background psql's stdout — it is buffered and you will get nothing; take it from `pg_stat_activity.backend_xid`.

**4. Force a `pg_xact` disk read.** The cache is `Min(128, Max(4, shared_buffers_blocks/512))` pages:

```sql
CREATE OR REPLACE PROCEDURE pg13_burn(n int) LANGUAGE plpgsql AS $$
BEGIN FOR i IN 1..n LOOP PERFORM pg_current_xact_id(); COMMIT; END LOOP; END $$;
CALL pg13_burn(1200000);     -- ~8 s
CHECKPOINT;
SELECT blks_zeroed, blks_hit, blks_read FROM pg_stat_slru WHERE name='Xact';
SELECT pg_xact_status('756'::xid8);   -- an ancient xid, page 0
SELECT blks_read FROM pg_stat_slru WHERE name='Xact';   -- +1
SELECT pg_xact_status('757'::xid8);   -- same page
SELECT blks_read FROM pg_stat_slru WHERE name='Xact';   -- +0
```

*What to look for:* `blks_read` increments by **exactly one**, and the second lookup on the same page is free. Also watch `pg_ls_dir('pg_xact')` roll over from `0000` at 262,144 bytes to `0001`.

**5. Find the one WAL record `pg_xact` writes.** Burn across a page boundary and look for it:

```bash
L0=$(q "SELECT pg_current_wal_lsn()::text")
psql -X -q -d pg13lab -c "CALL pg13_burn(33000)"
/usr/lib/postgresql/16/bin/pg_waldump -p /var/lib/postgresql/16/main/pg_wal \
  -s $L0 -e $(q "SELECT pg_current_wal_lsn()::text") | grep -i CLOG
```

*What to look for:* exactly one `CLOG ... ZEROPAGE page 1`, 30 bytes, and **`tx: 0`** — the record belongs to no transaction. Ask yourself why before reading §4 again.

**6. Verify the wrap limit against the server's own arithmetic.** `ALTER SYSTEM SET log_min_messages='debug1'`, restart, and `grep "transaction ID wrap limit is"` in the server log. Compute `min(datfrozenxid) + 0x7FFFFFFF` first and commit to the number.

---

## Where This Breaks Down

- **The counter is a single exclusive LWLock on one cache line, cluster-wide.** Every writing transaction in every database serialises on `XidGenLock` for the duration of the increment. It did not show up here (0 of 3,425 samples) because WAL flush dominates, but on a machine where it doesn't, this is the hard ceiling on write transaction rate, and it is not shardable by design — the xid space is global so that a tuple from any database can be interpreted anywhere.
- **`TRANSACTION_STATUS_IN_PROGRESS` is overloaded and cannot be disambiguated from `pg_xact` alone.** Measured above: a crashed transaction and an unassigned xid are byte-identical. Every visibility decision therefore needs a second source of truth (the ProcArray), and that coupling is why `TransactionIdDidAbort` carries a comment telling you not to use it.
- **32 bits, and the epoch is not stored.** `oldest + 2^31 - 1` is a hard wall, and the only way to move it is to rewrite the `t_xmin` of every tuple older than the cutoff. That is not a tuning problem, it is a background rewrite proportional to table size, and it is why a 10 TB table with `autovacuum_freeze_max_age` left at the default is a scheduling problem rather than a configuration one.
- **`pg_xact` can only be truncated from the old end.** The xid *is* the array index, so there is no compaction, no relocation, and no way to reclaim a sparse region. A single long-running transaction or an abandoned replication slot pins `oldestXid` and the whole segment range behind it stays on disk and stays un-freezable.
- **The one-element status cache is a single xid per backend.** It wins exactly on the "page full of tuples from one bulk load" pattern it was written for. A scan over a page whose tuples come from many different transactions misses on every tuple and goes to the SLRU every time — which is precisely the gap lesson 15's hint bits close, and the reason they are worth a page write.
- **Group clog update is unreachable on small hardware.** Four strict eligibility conditions plus a page-number match, behind a conditional lock that succeeds whenever `XactSLRULock` is uncontended. On 2 vCPU it never fires. It is correct code that only earns its keep above a throughput this machine cannot reach — and there is **no counter anywhere** that would tell you whether it fired on a machine that could.
- **The 3M / 40M margins are not configurable and not proportional.** They are absolute transaction counts chosen in an era of much lower throughput. At 146k xids/s measured here, `xidStopLimit`'s 3,000,000-transaction escape hatch is **20 seconds** of headroom for a cluster already at the wall.

---

## Further Study

- [PostgreSQL 16 docs, 74.1. Transactions and Identifiers](https://www.postgresql.org/docs/16/transaction-id.html) — the `xid` / `xid8` distinction and the epoch, in two paragraphs.
- [PostgreSQL 16 docs, 25.1.5. Preventing Transaction ID Wraparound Failures](https://www.postgresql.org/docs/16/routine-vacuuming.html) — the user-facing side of §6, including the note that *"Contrary to what the hint states, it is not necessary or desirable to stop the postmaster or enter single user-mode in order to restore normal operation"* — i.e. the `errhint` in `varsup.c:131` is, by the project's own documentation, bad advice.
- [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/README) — lines 246-294 are the interlocking argument between xid assignment, `latestCompletedXid` and snapshot-taking. Read them before lesson 14, not after.
- [`src/backend/storage/lmgr/README.barrier`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/README.barrier) — lines 112-134 are the queue example that `GetNewTransactionId`'s subxid barrier is an instance of.
- [Jan Nidzwetzki, "How PostgreSQL orders memory accesses across shared processes" (2026-11-26)](https://jnidzwetzki.github.io/2026/11/26/memory-ordering-postgresql.html) — deep-dived in [today's Daily Diff digest](daily-diff.md); its worked PostgreSQL example is the `pg_write_barrier` in `varsup.c:245` paired with the `pg_read_barrier` in `procarray.c:1523`.

## Next Steps

1. **Lesson 14 (snapshots) inherits three things by name:** `latestCompletedXid + 1` as snapshot `xmax` (`transam.h:238`, and the README argument at lines 259-270), the fact that `TRANSACTION_STATUS_IN_PROGRESS` needs a ProcArray cross-check to be interpretable, and `oldestClogXid` as the bound that makes an old-xid lookup legal.
2. **Lesson 15 (hint bits) now has a measured motivation:** 1.88M `blks_hit` for one cluster's lifetime, a one-element cache, and one guaranteed disk read per cold page. Rule 4 of `storage/buffer/README` (hint bits need only a shared content lock) is **still unspent after lessons 10, 11, 12 and 13** — it is the oldest reservation in the track and lesson 15 is next.
3. **Instrument the group clog update.** `TransactionGroupUpdateXidStatus` returns a bool that says whether the optimisation was declined because of a page mismatch ([`clog.c:457-459`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c#L457-L459)) and nothing counts it. This is the **fifth** instance of the same accounting gap (lesson 09's `GetVictimBuffer` retries, 10's skipped cleanup locks, 11's wasted `DeadLockChecks`, 12's multixact expansion, now this). Five is a patch.
4. **Construct the persisted `0x03`.** A transaction with subxids spanning two clog pages, killed between `set_status_by_pages` phase 1 and phase 2. Needs >32,768 xids between parent and child, so burn xids inside the transaction's lifetime. This is the only way to see `TRANSACTION_STATUS_SUB_COMMITTED` on disk.
5. **Build the truncating-VACUUM case** that makes `VACUUM` consume an xid, to close the one row of §2's table that is a property of the table rather than the statement.

## Sources

Source files read this run, all byte-verified equal to upstream `REL_16_15` (`7d3e000c5961a544302072058a1184e9a588837b`):

- [`src/backend/access/transam/varsup.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c) — `GetNewTransactionId` L49-L255, `ReadNextFullTransactionId` L260-L270, `SetTransactionIdLimit` L344-L424
- [`src/backend/access/transam/clog.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c) — macros L47-L82, `TransactionIdSetTreeStatus` L112-L227, `TransactionIdSetPageStatus` L267-L330, `TransactionGroupUpdateXidStatus` L398-L561, `TransactionIdSetStatusBit` L563-L620, `TransactionIdGetStatus` L622-L661, `CLOGShmemBuffers` L663-L683, `ExtendCLOG` L830-L859, `TruncateCLOG` L862-L911
- [`src/backend/access/transam/transam.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/transam.c) — the cache L33-L94, `TransactionIdDidCommit` L118-L172, `TransactionIdDidAbort` L174-L227, `TransactionIdPrecedes` L276-L293
- [`src/backend/access/transam/xact.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/xact.c) — `GetTopTransactionId` / `GetCurrentTransactionId` and their `IfAny` variants L410-L465, `AssignTransactionId` L616-L770
- [`src/include/access/clog.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/clog.h) — read in full, 63 lines
- [`src/include/access/transam.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/transam.h) — read in full, 375 lines
- [`src/include/access/slru.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/slru.h#L21-L48) — segment sizing comment and `SLRU_PAGES_PER_SEGMENT`
- [`src/backend/access/transam/slru.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/slru.c#L60-L95) — `SlruFileName` and the segment/page split
- [`src/backend/storage/ipc/procarray.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c#L1519-L1535) — the `pg_read_barrier()` that pairs with `GetNewTransactionId`, and `UINT32_ACCESS_ONCE` at [L70](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c#L70)
- [`src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/README#L246-L294) — the assignment/snapshot interlocking argument
- [`src/backend/storage/lmgr/README.barrier`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/README.barrier#L112-L134) — the producer/consumer barrier pattern

Documentation and articles fetched this run:

- [PostgreSQL 16 docs — 74.1. Transactions and Identifiers](https://www.postgresql.org/docs/16/transaction-id.html)
- [PostgreSQL 16 docs — 25.1. Routine Vacuuming](https://www.postgresql.org/docs/16/routine-vacuuming.html)
- [Jan Nidzwetzki — How PostgreSQL orders memory accesses across shared processes](https://jnidzwetzki.github.io/2026/11/26/memory-ordering-postgresql.html)

Measurement environment: PostgreSQL 16.15 (Ubuntu `16.15-0ubuntu0.24.04.1`), x86_64, Linux 6.18, ext4, 2 vCPU / 8 GB RAM. `shared_buffers` 128 MB (16,384 blocks → 32 CLOG buffers), `block_size` 8192, `autovacuum_freeze_max_age` 200000000, `wal_level` replica, `synchronous_commit` on, no extensions required. Database `pg13lab`, tables `pg13_t`, `pg13_x`, `pg13_crash`, `pg13_bench`, procedure `pg13_burn`.

## Takeaways

- **An xid is not allocated at `BEGIN`; it is allocated at the first write.** Measured: `SELECT`, `SET`, `CHECKPOINT`, a zero-row `UPDATE` and 200 read-only sessions all consume zero xids and zero bytes of WAL. `LOCK TABLE` consumes one, because a standby has to be told.
- **The durable record of a transaction's outcome is two bits**, at an address that is pure arithmetic on the xid: `xid/32768` picks the page, `(xid%32768)/4` the byte, `(xid%4)*2` the shift. Four transactions share a byte; this run read `0x99` and `0x55` and `0x09` off disk and decoded each one.
- **`00` means both "running" and "crashed", permanently.** An explicit `ROLLBACK` writes `10`; a `kill -9` writes nothing, and the bits stay `00` after recovery. `pg_xact_status()` reports `aborted` for both by *inference*. Crash abort is therefore free, and every visibility check needs a second oracle.
- **`pg_xact` costs 0.25 bytes per transaction of disk and 0.0009 bytes per transaction of WAL** — one 30-byte `ZEROPAGE` record per 32,768 xids, carrying `tx: 0` because the extension happens before the xid exists.
- **The SLRU is a 32-page window that behaves like a write buffer**: 1,881,008 hits against 5 reads, and asking about one ancient xid costs exactly one read. That single read is why hint bits exist.
- **The wraparound limits are absolute, not proportional, and the arithmetic is four lines.** Predicted `xidWrapLimit = 2147484369` from `min(datfrozenxid) + 0x7FFFFFFF`; the server's own DEBUG1 line printed 2147484369. The 3M-transaction stop margin is 20 seconds at this machine's measured xid rate.
