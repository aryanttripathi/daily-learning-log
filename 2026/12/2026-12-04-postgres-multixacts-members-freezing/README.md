<!--
entry-meta
date: 2026-12-04
type: lesson
track: PostgreSQL
lesson: 17
category: Database Internals
title: MultiXacts: pg_multixact's offsets and members, member flags, and multixact freezing
slug: postgres-multixacts-members-freezing
-->

# MultiXacts: `pg_multixact`'s offsets and members, member flags, and multixact freezing

**2026-12-04 · PostgreSQL Track · Lesson 17 of 35**

## Where This Fits

- **Lesson 16** ([subtransactions, the subxid cache and combo CIDs](../2026-12-03-postgres-subtransactions-subxid-cache-combocid/README.md)) established the SLRU measurement harness and the **D+1 law**: when a backend's 64-slot subxid cache overflows, every tuple written by a running subxid costs *nesting depth + 1* `pg_subtrans` lookups, paid **by the reader**, on every scan. It left two debts: *why does `pg_multixact` need an offsets file when `pg_subtrans` and `pg_xact` are flat arrays?*, and lesson 12's unopened multixact expansion.
- **This lesson** pays both. `pg_multixact` is the only SLRU pair in the tree, because a multixact is a *variable-length array* and the length has to come from somewhere. It is also the SLRU whose cost model is the **exact inverse** of lesson 16's: readers pay nothing, writers and VACUUM pay everything, a 256-entry per-transaction cache flattens the common case to one lookup per *thousands* of tuples — and the member space is consumed **quadratically** in the number of concurrent lockers.
- **Lesson 18** (freezing and wraparound) takes `relfrozenxid`/`datfrozenxid` and the anti-wraparound VACUUM. This lesson hands it the multixact half: `relminmxid`, `FreezeMultiXactId`'s five outcomes, and the measured law that **one live shared locker pins `relminmxid` for the entire table and no `VACUUM (FREEZE)` can move it**.

Everything in lessons 01–16 is assumed. In particular: SLRU page/segment arithmetic, `SimpleLruReadPage_ReadOnly`, the `t_infomask` xmax bits, the four tuple-lock strengths, and `HeapTupleSatisfiesMVCC`'s decision ladder.

**Provenance.** All code is `postgresql-16` `16.15-0ubuntu0.24.04.1` — the same build the measured cluster runs (`select version()` → `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`). Eleven files were byte-verified equal to upstream `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b` by computing `sha1("blob <len>\0" + bytes)` locally and comparing against the blob SHAs in four upstream directory listings; the Debian patch series is still 14 patches and touches **none** of them. Every line number below is from a file proven byte-identical to the permalink it cites.

---

## 1. Two SLRUs, because a multixact is a variable-length array

`pg_xact` stores 2 bits per xid. `pg_subtrans` stores 4 bytes per xid. Both are **flat arrays indexed directly by the xid**, so the address of an entry is pure arithmetic and there is nothing to look up. A multixact is a *set* of `(xid, status)` pairs whose size is not known in advance, so direct indexing is impossible — and that is the whole reason for the second file.

`multixact.c` L19-L25 states the design and the alternative it rejected:

> We use two SLRU areas, one for storing the offsets at which the data starts for each MultiXactId in the other one. This trick allows us to store variable length arrays of TransactionIds. (We could alternatively use one area containing counts and TransactionIds, with valid MultiXactId values pointing at slots containing counts; but that way seems less robust since it would get completely confused if someone inquired about a bogus MultiXactId that pointed to an intermediate slot containing an XID.)

So:

| | `pg_xact` | `pg_subtrans` | `pg_multixact/offsets` | `pg_multixact/members` |
|---|---|---|---|---|
| indexed by | xid | xid | **MultiXactId** | **MultiXactOffset** |
| entry width | 2 bits | 4 bytes | 4 bytes | 5 bytes (4 xid + 1 flag) |
| entries / 8 kB page | 32,768 | 2,048 | **2,048** | **1,636** |
| SLRU buffers | `shared_buffers/512`, 16–128 | 32 | **8** | **16** |
| resident window | ~4 M xids | 65,536 xids | **16,384 mxids** | **26,176 members** |
| survives crash | yes | **no** | **yes** | **yes** |
| WAL-logged | yes | **no** | **yes** | **yes** |
| hot read path lock | `LW_SHARED` first | `LW_SHARED` first | **`LW_EXCLUSIVE` always** | **`LW_EXCLUSIVE` always** |

Three of those rows are the whole operational story of multixacts and each is worth stating on its own.

**It must survive a crash, unlike `pg_subtrans`.** `multixact.c` L43-L49: *"Like clog.c, and unlike subtrans.c, we have to preserve state across crashes and ensure that MXID and offset numbering increases monotonically across a crash."* The reason is in `README.tuplock` L101-L105: a multixact may contain an **update or delete** xid, not only lockers, so a future reader has to be able to ask whether that update committed. Lesson 16's `pg_subtrans` could be thrown away at startup because a subtransaction of a crashed backend is dead by definition; a multixact's updater is not.

**The WAL rule is deliberately inverted.** L27-L41: the module *"ignores the WAL rule 'write xlog before data,'"* because the only way an MXID becomes reachable from a data page is `heap_lock_tuple()` or `heap_update()` putting it in an xmax, and *those* records obey the rule. If the SLRU data reaches disk first, nobody cares — after recovery no xmax refers to it. In exchange, `XLOG_MULTIXACT_CREATE_ID` records *"completely rebuild the data entered since the last checkpoint"` (`xl_multixact_create` carries the full member array, `multixact.h` L77-L84).

**Both SLRUs have a second wraparound counter.** The MXID space is 32 bits *and so is the member offset space*. These wrap independently, and the member space is the one that actually bites, because §4 shows it is consumed super-linearly. The documentation's figures: *"if the storage occupied by multixacts members exceeds about 10GB, aggressive vacuum scans will occur more often for all tables"*, and *"The members storage area can grow up to about 20GB before reaching wraparound."*

### The offsets array is a prefix-sum, and `nmembers` is a subtraction

There is no count stored anywhere. `GetMultiXactIdMembers` derives the length from the **next** entry (`multixact.c` L1511-L1526):

```c
tmpMXact = multi + 1;
if (nextMXact == tmpMXact)
    length = nextOffset - offset;        /* corner case 1: no next multixact yet */
else
{
    ...
    nextMXOffset = *offptr;
    if (nextMXOffset == 0)
        ereport(ERROR, (errcode(ERRCODE_DATA_CORRUPTED),
                        errmsg("MultiXact %u has invalid next offset", multi)));
    length = nextMXOffset - offset;
}
```

Which forces `RecordNewMultiXact` to write **two** offset entries per creation — its own, and the next MXID's (L1002-L1028), crossing to the next page if `multi+1` lands there. The lookahead is exactly one, and it is observable on disk (E1).

Offset `0` is reserved to mean *"unset"*, which creates a genuine ambiguity at offset wraparound and a genuine special case at bootstrap. `GetNewMultiXactId` L1222-L1229 skips it by bumping the first multixact's reservation by one slot; `GetMultiXactIdMembers` L1573-L1580 copes on the read side by ignoring a member slot that contains xid 0, because *"zero isn't a valid transaction ID so it can't be a multixact member."* E1 catches that reserved slot sitting empty on disk.

---

## 2. The byte layout, exactly

### Offsets

```c
#define MULTIXACT_OFFSETS_PER_PAGE (BLCKSZ / sizeof(MultiXactOffset))   /* 8192/4 = 2048 */
#define MultiXactIdToOffsetPage(xid)    ((xid) / 2048)
#define MultiXactIdToOffsetEntry(xid)   ((xid) % 2048)
#define MultiXactIdToOffsetSegment(xid) (MultiXactIdToOffsetPage(xid) / 32)
```

`SLRU_PAGES_PER_SEGMENT` is 32 (`slru.h` L34), so one `pg_multixact/offsets/NNNN` segment covers **65,536 MXIDs** in **262,144 bytes**, and the file name is `%04X` of the segment number — the same `SlruFileName` macro lesson 16 used for `pg_subtrans`. The byte offset of MXID *m* inside its segment file is therefore

```
((m / 2048) % 32) * 8192 + (m % 2048) * 4
```

### Members: the 20-byte group

Members cannot be a flat array of `(xid, flags)` pairs without alignment pain, so `multixact.c` L117-L143 interleaves them in **groups of four**: four flag bytes, then the four 4-byte xids they describe.

```mermaid
flowchart TB
  subgraph PAGE["pg_multixact/members page — 8192 bytes"]
    direction TB
    subgraph G0["group 0 — bytes 0..19 — offsets 0,1,2,3"]
      direction TB
      F0["flag word (4 bytes, uint32)<br/>byte 0 = status of offset 0<br/>byte 1 = status of offset 1<br/>byte 2 = status of offset 2<br/>byte 3 = status of offset 3"]
      X0["xid of offset 0 (bytes 4..7)"]
      X1["xid of offset 1 (bytes 8..11)"]
      X2["xid of offset 2 (bytes 12..15)"]
      X3["xid of offset 3 (bytes 16..19)"]
      F0 --> X0 --> X1 --> X2 --> X3
    end
    subgraph G1["group 1 — bytes 20..39 — offsets 4,5,6,7"]
      direction TB
      F1["flag word"]
      Y["4 xids"]
      F1 --> Y
    end
    GN["... groups 2 .. 408 ..."]
    WASTE["bytes 8180..8191 — 12 bytes UNUSED<br/>(409 x 20 = 8180; 'simplicity trumps<br/>space efficiency here')"]
    G0 --> G1 --> GN --> WASTE
  end
  subgraph ADDR["address of member at offset k"]
    direction TB
    A1["page = k / 1636"]
    A2["flagsoff = ((k / 4) % 409) * 20"]
    A3["bshift = (k % 4) * 8"]
    A4["memberoff = flagsoff + 4 + (k % 4) * 4"]
    A5["status = (flagword &gt;&gt; bshift) &amp; 0xFF"]
    A1 --> A2 --> A3 --> A4 --> A5
  end
  PAGE -.-> ADDR
```

`MULTIXACT_MEMBERGROUP_SIZE` = `4*sizeof(TransactionId) + 4` = **20**; `MULTIXACT_MEMBERGROUPS_PER_PAGE` = `8192/20` = **409**; `MULTIXACT_MEMBERS_PER_PAGE` = `409*4` = **1636**. One members segment holds `1636*32` = **52,352** members. The 12 bytes per page that `409*20 = 8180` leaves over are simply abandoned, with a comment saying so (L122-L124).

Note what the flag word is *not*: it is not a bitmap. `MXACT_MEMBER_BITS_PER_XACT` is **8** and `MXACT_MEMBER_FLAGS_PER_BYTE` is **1** (L130-L131), so each member gets a whole byte, of which only values `0x00`–`0x05` are ever used. Five bytes per member, three of them in every status byte wasted — in exchange for `MXOffsetToFlagsBitShift` being a shift by a multiple of 8 and `*flagsptr` being a naturally aligned `uint32` write (L1062-L1069).

### Measured (E1)

Two sessions take `FOR SHARE` on the same row of a freshly initialised cluster, then a third expands it with `FOR KEY SHARE`. `heap_page_items` reports `t_xmax` and the `HEAP_XMAX_IS_MULTI` bit; `pg_read_binary_file` reads the raw SLRU bytes after a `CHECKPOINT`:

| probe | `t_xmax` | `t_infomask` | members, from `pg_get_multixact_members` |
|---|---|---|---|
| locker A only | `745` | `0x03d2` — plain xid, `SHR_LOCK` + `LOCK_ONLY` | — |
| A + B | **`1`** | `0x13d2` — **`+0x1000 HEAP_XMAX_IS_MULTI`** | `745 sh`, `746 sh` |
| A + B + C | **`2`** | `0x13d2` | `745 sh`, `746 sh`, `747 keysh` |

The offsets file, read entry by entry:

```
offsets/0000 bytes 0..23 = 00000000 01000000 03000000 06000000 00000000 00000000
   entry 0 -> 0   (reserved: MXIDs start at 1)
   entry 1 -> 1   mxid 1 starts at member offset 1
   entry 2 -> 3   => nmembers(1) = 3 - 1 = 2
   entry 3 -> 6   => nmembers(2) = 6 - 3 = 3   <- written by mxid 2's RecordNewMultiXact
   entry 4 -> 0   NOT YET SET: the lookahead is exactly one
```

And the members file, first two groups:

```
group 0 (bytes 0..19)  = 00 01 01 01 | 00000000 | e9020000 | ea020000 | e9020000
group 1 (bytes 20..39) = 01 00 00 00 | ea020000 | eb020000 | 00000000 | 00000000

 offset | xid | status      offset 0 is the RESERVED slot: xid 0, status 0, never read
 ------ | --- | ------
   0    |  0  |  0x00  <-- GetNewMultiXactId L1222-L1229 skipped it
   1    | 745 |  0x01   }  mxid 1
   2    | 746 |  0x01   }
   3    | 745 |  0x01   }
   4    | 746 |  0x01   }  mxid 2
   5    | 747 |  0x00   }
```

Both segment files were exactly 8192 bytes — one page — for the whole experiment. `t_xmax` on the tuple is literally the MXID, and the MXID is literally the index into a prefix-sum array.

---

## 3. The member flags *are* the `MultiXactStatus` enum, and readers never look at them

Six statuses, declared in `multixact.h` L41-L52:

| value | `MultiXactStatus` | reached by | `TUPLOCK_from_mxstatus` → |
|---|---|---|---|
| `0x00` | `MultiXactStatusForKeyShare` | `SELECT … FOR KEY SHARE` | `LockTupleKeyShare` |
| `0x01` | `MultiXactStatusForShare` | `SELECT … FOR SHARE` | `LockTupleShare` |
| `0x02` | `MultiXactStatusForNoKeyUpdate` | `SELECT … FOR NO KEY UPDATE` | `LockTupleNoKeyExclusive` |
| `0x03` | `MultiXactStatusForUpdate` | `SELECT … FOR UPDATE` | `LockTupleExclusive` |
| `0x04` | `MultiXactStatusNoKeyUpdate` | `UPDATE` not touching key columns | `LockTupleNoKeyExclusive` |
| `0x05` | `MultiXactStatusUpdate` | `DELETE`, or `UPDATE` of a key column | `LockTupleExclusive` |

`ISUPDATE_from_mxstatus(status)` is just `status > MultiXactStatusForUpdate` (L56-L58) — the enum is ordered so that "is this member an updater rather than a mere locker" is a single comparison. The reverse map, `MultiXactStatusLock[]` at `heapam.c` L224-L236, is lossy: `0x02` and `0x04` both map to `LockTupleNoKeyExclusive`, `0x03` and `0x05` both to `LockTupleExclusive`. The strength is recoverable from the status; the *updaterness* is not recoverable from the strength.

### `GetMultiXactIdHintBits`: a six-value array summarised into four bits

A multixact has up to thousands of members, and a tuple header has four spare xmax bits. `GetMultiXactIdHintBits` (`heapam.c` L7533-L7599) resolves the whole member array once, at creation time, and reduces it to:

- the **strongest** lock mode held by any member → one of `HEAP_XMAX_KEYSHR_LOCK` / `HEAP_XMAX_SHR_LOCK` / `HEAP_XMAX_EXCL_LOCK`;
- `HEAP_KEYS_UPDATED` in `t_infomask2` if any member is `ForUpdate` or `Update`;
- **`HEAP_XMAX_LOCK_ONLY` if and only if no member is an updater** (`if (!has_update) bits |= HEAP_XMAX_LOCK_ONLY;`).

Its header comment says *"Normally this should be called for a multixact that was just created, and so is on our local cache, so the GetMembers call is fast"* — which is §4's cache doing load-bearing work.

That last bit is the hinge of the whole design, and it is the reason multixacts do not behave like lesson 16's subxids. In `HeapTupleSatisfiesMVCC`:

```c
/* heapam_visibility.c L1079-L1085, the committed-xmin path */
if (tuple->t_infomask & HEAP_XMAX_INVALID)      /* xid invalid or aborted */
    return true;

if (HEAP_XMAX_IS_LOCKED_ONLY(tuple->t_infomask))
    return true;

if (tuple->t_infomask & HEAP_XMAX_IS_MULTI)
{
    TransactionId xmax;

    /* already checked above */
    Assert(!HEAP_XMAX_IS_LOCKED_ONLY(tuple->t_infomask));

    xmax = HeapTupleGetUpdateXid(tuple);
```

The `LOCK_ONLY` test at **L1082** sits *before* the `IS_MULTI` test at L1085. The same ordering appears on the current-transaction path at L1021-L1026. So an ordinary MVCC scan over a row held by any number of shared lockers **never calls `GetMultiXactIdMembers` at all** — the single bit set at creation time by `GetMultiXactIdHintBits` discharges the entire read.

**Measured (E6).** 2,000 rows across 25 pages, every one with `t_xmax` = a live lock-only multixact (`t_infomask` `0x13d2`). Two full sequential scans, 4,000 visibility checks:

```
MultiXactOffset  blks_hit = 0   blks_read = 0
MultiXactMember  blks_hit = 0   blks_read = 0
Subtrans         blks_hit = 0   blks_read = 0
```

Then a plain `VACUUM` over the identical 25 pages, which *does* have to resolve members (`FreezeMultiXactId` → `GetMultiXactIdMembers`):

```
MultiXactOffset  blks_hit = 1   MultiXactMember  blks_hit = 1
```

**Exactly one** SLRU lookup for 2,000 tuples — because all 2,000 share one MXID and the per-backend cache served the other 1,999. Set that against lesson 16's headline, same cluster, same instrument: 500 tuples written by a running subxid at depth 210 cost **105,500** `Subtrans` lookups, paid by a reader. The two mechanisms are built from the same SLRU primitive and have opposite cost models.

### The resolution path, end to end

```mermaid
flowchart TB
  START["tuple t_xmax, t_infomask"] --> INV{"HEAP_XMAX_INVALID?"}
  INV -->|yes| VIS["visible — no lookup"]
  INV -->|no| LO{"HEAP_XMAX_IS_LOCKED_ONLY?<br/>(LOCK_ONLY bit, or EXCL_LOCK<br/>alone with no IS_MULTI)"}
  LO -->|"yes — READER EXITS HERE"| VIS
  LO -->|no| MULTI{"HEAP_XMAX_IS_MULTI?"}
  MULTI -->|no| PLAIN["plain xid: TransactionIdDidCommit<br/>-> pg_xact (lesson 13)"]
  MULTI -->|yes| GM["GetMultiXactIdMembers(multi)"]

  GM --> C1{"mXactCacheGetById<br/>(local, 256 entries, LRU)"}
  C1 -->|hit| DONE["member array<br/>(palloc'd copy)"]
  C1 -->|miss| RANGE{"oldestMultiXactId &lt;= multi &lt; nextMXact?<br/>(MultiXactGenLock, LW_SHARED)"}
  RANGE -->|no| ERR["ERROR: 'apparent wraparound'"]
  RANGE -->|yes| OFF

  subgraph OFFS["offsets SLRU — MultiXactOffsetSLRULock, LW_EXCLUSIVE (L1476)"]
    direction TB
    OFF["read entry multi -> offset"]
    OFF2["read entry multi+1 -> nextMXOffset<br/>(or use nextOffset if multi is the newest)"]
    LEN["length = nextMXOffset - offset"]
    OFF --> OFF2 --> LEN
  end

  subgraph MEMS["members SLRU — MultiXactMemberSLRULock, LW_EXCLUSIVE (L1533)"]
    direction TB
    LOOP["for k in offset .. offset+length-1:<br/>page = k / 1636 (re-read only on page change)<br/>xid = *(page + memberoff(k))<br/>status = (flagword &gt;&gt; bshift(k)) &amp; 0xFF"]
    SKIP["skip any slot whose xid is 0<br/>(the reserved offset-zero slot)"]
    LOOP --> SKIP
  end

  LEN --> LOOP
  SKIP --> PUT["mXactCachePut: push_head,<br/>evict tail if count &gt; 256"]
  PUT --> DONE
```

Two things in that diagram are the lesson's sharpest findings.

**`LW_EXCLUSIVE`, on the read path, on both SLRUs.** `clog.c` L648-L650 and `subtrans.c` L124-L126 both read through `SimpleLruReadPage_ReadOnly`, which attempts the shared lock first and only upgrades on a buffer miss. `multixact.c` calls `SimpleLruReadPage_ReadOnly` in exactly **one** place — L2896-L2897, inside `find_multixact_start`, which is VACUUM-time truncation bookkeeping, not the hot path. `GetMultiXactIdMembers` takes `MultiXactOffsetSLRULock` exclusively at **L1476** and `MultiXactMemberSLRULock` exclusively at **L1533**, every single time, even on a pure buffer hit. Every member resolution in a cluster serialises against every other one, twice.

This is not a theoretical concern and it was not found by reading. Andrey Borodin's 2020 pgsql-hackers report, *"MultiXact\SLRU buffers configuration"*, describes a production cluster whose wait events were **"80% MultiXactOffsetLock, 20% IO DataFileRead"** during index repack and constraint validation — full table scans over a workload full of `SELECT FOR SHARE` and `SELECT FOR UPDATE` — and reports that raising `NUM_MXACTOFFSET_BUFFERS` from its compiled-in **8** reduced the contention. Eight buffers for the offsets SLRU against 32 for `pg_subtrans` and up to 128 for `pg_xact`, with exclusive-only locking, is the worst combination in the tree.

---

## 4. The write path: expansion never mutates, and the member space is quadratic

### A multixact is immutable; "expanding" one creates another

`MultiXactIdExpand` (`multixact.c` L453-L548) is named for an operation it does not perform. Its header comment, L440-L443:

> Note that we do NOT actually modify the membership of a pre-existing MultiXactId; instead we create a new one. This is necessary to avoid a race condition against code trying to wait for one MultiXactId to finish; see notes in heapam.c.

That immutability is what makes `MultiXactIdIsRunning`'s negative answer *permanent* (L558-L560: *"a 'false' result is certain not to change, because it is not legal to add members to an existing MultiXactId"*) — the same "negative answers are stable" property lesson 16 found in `cachedXidIsNotInProgress`, used here for the opposite purpose.

Expansion does three things, in order (L476-L541):

1. resolve the existing members (one `GetMultiXactIdMembers`);
2. if `(xid, status)` is **already** a member, return the same MXID unchanged (L498-L510);
3. otherwise filter: keep members that are `TransactionIdIsInProgress`, **plus** any `ISUPDATE_from_mxstatus` member that `TransactionIdDidCommit`. Append the new member. Create a fresh MXID from the result.

The comment on step 3 is worth keeping: *"Removing dead members is not just an optimization: freezing of tuples whose Xmax are multis depends on this behavior."* That is §5's precondition.

### Measured (E1, E2): the new MXID really is new

E1 saw `t_xmax` go `1` → `2` when a third locker joined, with mxid 1's two members still readable on disk. E2 drove all six statuses onto one row from a single transaction using savepoints — legal because *"tuple locks in a transaction do not conflict with other tuple locks in the same transaction, so it's possible to have otherwise conflicting locks in a MultiXact if they belong to the same transaction"* (`README.tuplock` L89-L92), and because *"each lock is attributed to the subtransaction that acquires it"* (L94). Five escalating savepoint locks then an `UPDATE`:

| MXID | offsets entry | members (xid, on-disk status byte) |
|---|---|---|
| 3 | 6 | 752→`0x00`, 753→`0x01` |
| 4 | 8 | + 754→`0x02` |
| 5 | 11 | + 755→`0x03` |
| 6 | 15 | 752→`0x00`, 753→`0x01`, 754→`0x02`, 755→`0x03`, **756→`0x04`** |
| 7 | 20 | 757→`0x00`, **758→`0x05`** |

The on-disk status bytes are the raw enum values, read with `pg_read_binary_file`, and they agree member-for-member with `pg_get_multixact_members`' `keysh / sh / fornokeyupd / forupd / nokeyupd / upd`. The tuple carrying MXID 6 had `t_infomask` `0x1342` — `IS_MULTI` **and `EXCL_LOCK` and no `LOCK_ONLY`**, because `GetMultiXactIdHintBits` saw `ForUpdate` (strongest → `EXCL_LOCK`) and `NoKeyUpdate` (`has_update` → no `LOCK_ONLY`) — and `t_infomask2` `0x6002` = `HEAP_KEYS_UPDATED | HEAP_HOT_UPDATED | natts 2`.

Two unplanned findings fell out of E2.

**The new tuple version inherits the lockers as a reused MXID.** After the `UPDATE`, the new HOT version at line pointer 4 carried `t_xmax` = **MXID 5** with `t_infomask` `0x30c2` (`HEAP_UPDATED | IS_MULTI | LOCK_ONLY | EXCL_LOCK`). `heap_update` must carry the surviving row locks forward onto the successor tuple (otherwise a `FOR KEY SHARE` lock protecting a foreign-key reference would evaporate on any non-key update), and the lockers-only member set `{752 keysh, 753 sh, 754 fornokeyupd, 755 forupd}` was **already an existing MXID** — so `mXactCacheGetBySet` returned MXID 5 instead of allocating a sixth. A measured cache hit on the *set* lookup, not the id lookup.

**Equal-or-weaker re-locks never reach the multixact machinery.** A first attempt at E3 took 20 savepoint-level `FOR SHARE` locks on one row and produced **no multixact at all** — `t_xmax` stayed a plain xid, `t_infomask` `0x03d0`. The cause is the `first_time` self-lock short-circuit in `heap_lock_tuple`, `heapam.c` L4466-L4530: if the current transaction (any of its subxids) already holds a lock *as strong as or stronger than* the one requested, it returns `TM_Ok` and `goto out_unlocked` without writing anything — so the sibling subtransactions never even got xids. E2 only worked because every one of its locks was a genuine **upgrade**. The same block holds lesson 12's still-open item: in the `IS_MULTI` branch, a member that *is* our own transaction but holds a weaker mode sets **`skip_tuple_lock = true` at L4509**, disabling heavyweight tuple-lock acquisition to avoid deadlocking against a locker that already holds it. E2's savepoints s3–s5 reached that line. Lesson 12 can be closed.

### The quadratic law

Because expansion creates a new MXID whose member array is a full copy, *k* lockers arriving one at a time on one row allocate arrays of size 2, 3, …, *k*. Summing:

> **A row locked by *N* concurrent transactions consumes *N−1* MultiXactIds and ∑(2..N) = N(N+1)/2 − 1 member slots — about 5·N²/2 bytes of `pg_multixact/members`.**

**Measured (E3).** 20 real concurrent sessions, staggered 0.5 s apart, each taking `FOR SHARE` on the *same single row*:

| | before | after | delta | predicted |
|---|---|---|---|---|
| `next_multixact_id` | 8 | 27 | **19** | `N−1` = 19 |
| `next_multi_offset` | 22 | 231 | **209** | `20·21/2 − 1` = 209 |

Exact, both columns. The final `t_xmax` was MXID 26 with 20 members and `t_infomask` `0x13d0`. One row, 20 lockers, **1,045 bytes** of member storage. Scaled up: 100 lockers on one row costs 5,049 slots (~25 kB); 1,000 lockers costs 500,499 slots (**~2.4 MB**) — for a single row. That is the shape of the member-space exhaustion the documentation warns about at 10 GB, and `GetNewMultiXactId` L1231-L1260 is where it stops you, with `OFFSET_WARN_SEGMENTS` = 20 segments of warning first and then `ERROR: multixact "members" limit exceeded`.

The counterweight is `mXactCacheGetBySet`, and it is why the quadratic law is survivable in practice: it keys on the **member set**, so the *second* transaction to lock a whole table reuses one MXID for every row it touches. E6 measured this directly — 2,000 rows locked `FOR SHARE` by two transactions consumed exactly **one** MXID (`next_multixact_id` 627 → 628) and **two** member slots. The quadratic blow-up needs many lockers converging on *the same row*, not many rows.

### The 256-entry cache, and its cliff

```c
/* multixact.c L315-L325 */
typedef struct mXactCacheEnt { ... } mXactCacheEnt;
#define MAX_CACHE_ENTRIES   256
static dclist_head MXactCache = DCLIST_STATIC_INIT(MXactCache);
static MemoryContext MXactContext = NULL;
```

A per-backend, **doubly-linked list** — not a hash table — searched linearly by `mXactCacheGetById` (L1673-L1712) and by `mXactCacheGetBySet` (L1630-L1671), with `dclist_move_head` on a hit making it an LRU, and `mXactCachePut` evicting the tail past 256 entries (L1749-L1760). It lives in a context created under `TopTransactionContext` (L1727-L1733), so **the cache's lifetime is one transaction** — exactly like lesson 16's combo-CID array.

An LRU of fixed size *C* traversed cyclically over a working set of *W* distinct keys has a hit rate of 100% when *W ≤ C* and **0%** when *W > C*. `MAX_CACHE_ENTRIES` is 256.

**Measured (E4).** 200 and 400 distinct two-member MXIDs were built (one locker holding the table, a second taking savepoint-level locks row by row, giving a distinct member set per row). A clean backend then resolved each MXID in ascending order, *P* times inside one transaction, via `pg_get_multixact_members` (which is a thin SQL wrapper on `GetMultiXactIdMembers`, L3524-L3583). `pg_stat_slru` was reset before each run and read 2.2 s after commit:

| working set | passes | `MultiXactOffset` `blks_hit` | `MultiXactMember` `blks_hit` | `blks_read` | hits / pass |
|---|---|---|---|---|---|
| 200 MXIDs | 1 | 200 | 200 | 0 | 200 |
| **200 MXIDs** | **2** | **200** | **200** | 0 | **200, 0** |
| 400 MXIDs | 1 | 400 | 400 | 0 | 400 |
| **400 MXIDs** | **2** | **800** | **800** | 0 | **400, 400** |
| **400 MXIDs** | **3** | **1200** | **1200** | 0 | **400, 400, 400** |

At 200 the second pass is **free**. At 400 it costs **full price**, and so does the third. The cliff is the 256-entry list, and the pathology is the scan order: the entry a cyclic scan needs next is always the one just evicted. `blks_read` was 0 in all five runs — 400 MXIDs occupy one offsets page and 800 members occupy one members page, so this is pure lock-and-scan traffic, not I/O, the same conclusion lesson 16 reached about `pg_subtrans`.

Wall clock could not see it, and that is worth recording honestly. Three repetitions each, `\timing` inside one session: 400 MXIDs took 1.394 / 0.914 / 1.014 ms per pass, 200 MXIDs took 0.547 / 0.533 / 0.445 ms — ≈2.4 µs per resolution either way. At lesson 16's measured ~18 ns per SLRU buffer hit, 400 extra hits is ~7 µs, i.e. **0.7%** of the pass. The counter is the only instrument with the resolution; the executor overhead of the SRF wrapper swamps everything else. What the exclusive LWLocks cost under *concurrency* is not measured here at all — see Where This Breaks Down.

---

## 5. Freezing: `FreezeMultiXactId`, `relminmxid`, and the pinning law

A frozen tuple must contain no xid and no MXID that could be interpreted against a wrapped-around counter, so VACUUM has to dispose of multixact xmaxes as well as plain ones. `FreezeMultiXactId` (`heapam.c` L6585-L6880) returns one of five verdicts through an output flag word (L6532-L6536):

| flag | meaning | `pagefrz->freeze_required` |
|---|---|---|
| `FRM_NOOP` | keep xmax as it is | left alone — **the only case** |
| `FRM_INVALIDATE_XMAX` | xmax → `InvalidTransactionId` + `HEAP_XMAX_INVALID` | forced |
| `FRM_RETURN_IS_XID` | replace the multi with a single updater xid | forced |
| `FRM_RETURN_IS_MULTI` | replace with a **new, smaller** MXID | forced |
| `FRM_MARK_COMMITTED` | additionally set `HEAP_XMAX_COMMITTED` | — |

The decision ladder, in the order the code tests it:

1. **Invalid MXID or a pg_upgraded share-lock** (`HEAP_LOCKED_UPGRADED`) → `FRM_INVALIDATE_XMAX` immediately (L6605-L6611). Such a multi provably cannot be running and must never be passed to `GetMultiXactIdMembers`.
2. **`multi < relminmxid`** → `ERROR: found multixact %u from before relminmxid %u` (L6612-L6616). A corruption check, not a path.
3. **`multi < cutoffs->OldestMxact`** (L6617-L6670) — the common case. Such a multi *cannot* have running members, and the code verifies it (`ERROR: … found to be still running`). If the tuple is `HEAP_XMAX_IS_LOCKED_ONLY`, xmax is simply dropped: `FRM_INVALIDATE_XMAX`. Otherwise the updater is extracted with `MultiXactIdGetUpdateXid` and either dropped (it must have aborted, or the tuple would already have been pruned) or kept alone as a plain xid: `FRM_RETURN_IS_XID`. **No member array is read on this path** for a lock-only multi — which is the cheap path and the one the header comment is advertising when it says *"It's useful to remove Multis on a proactive timeline (relative to freezing XIDs) to keep MultiXact member SLRU buffer misses to a minimum."*
4. **Otherwise**, walk the members (L6672-L6723). `need_replace` becomes true if any member xid is below `FreezeLimit`, or if `multi < MultiXactCutoff`. If neither — `FRM_NOOP`, and VACUUM's `NewRelfrozenXid`/`NewRelminMxid` trackers get **ratcheted back** to accommodate the surviving xmax.
5. If replacement is needed, a **second, stricter** pass (L6744-L6830) keeps only members that genuinely must survive: lockers only if still running, updaters only if committed-and-relevant. The result is `FRM_INVALIDATE_XMAX`, `FRM_RETURN_IS_XID`, or `FRM_RETURN_IS_MULTI` — and the comment on the last is emphatic: *"Allocating new multis during VACUUM should be avoided on general principle; only VACUUM can advance relminmxid, so allocating new Multis here comes with its own special risks."*

### `OldestMxact`, not `MultiXactCutoff`, decides the common case

```c
/* vacuum.c L1146 */
cutoffs->OldestMxact = GetOldestMultiXactId();
/* vacuum.c L1212-L1218 */
cutoffs->MultiXactCutoff = nextMXID - multixact_freeze_min_age;
if (cutoffs->MultiXactCutoff < FirstMultiXactId)
    cutoffs->MultiXactCutoff = FirstMultiXactId;
/* MultiXactCutoff must always be <= OldestMxact */
if (MultiXactIdPrecedes(cutoffs->OldestMxact, cutoffs->MultiXactCutoff))
    cutoffs->MultiXactCutoff = cutoffs->OldestMxact;
```

`GetOldestMultiXactId` (`multixact.c` L2646-L2697) is the minimum over every backend's `OldestMemberMXactId[]` and `OldestVisibleMXactId[]` slots — and when no backend has either set, it returns `nextMXact`. So on a cluster with no live multixact user, `OldestMxact` races straight up to the current counter and **step 3 fires for every multi in the table, under a plain `VACUUM`, regardless of `vacuum_multixact_freeze_min_age`.** That GUC (default 5,000,000) controls `MultiXactCutoff`, which only matters at step 4.

**Measured (E5).** 2,000 rows, every `t_xmax` the same live lock-only MXID:

| state | command | `relminmxid` | tuple `t_xmax` / `t_infomask` |
|---|---|---|---|
| initial, frozen | — | 627 | 0 / `0x0b02` |
| two lockers live | — | 627 | **628** / `0x13d2` (`mxid_age` = 1) |
| **lockers still live** | `VACUUM` | **628 — unchanged** | **628 / `0x13d2` — untouched** |
| **lockers still live** | `VACUUM (FREEZE)` | **628 — still unchanged** | **628 / `0x13d2` — still untouched** |
| lockers gone | `VACUUM` (plain) | **629** | **0 / `0x0b02`** |

Two laws, both measured:

- **A single live shared locker pins `relminmxid` for the whole table, and `VACUUM (FREEZE)` cannot move it.** `VACUUM (FREEZE)` sets `multixact_freeze_min_age = 0` (`vacuum.c` L392), which pushes `MultiXactCutoff` to `nextMXID` — but `OldestMxact` is held at the live locker's MXID by `GetOldestMultiXactId`, `MultiXactCutoff` is then clamped down to it at L1217-L1218, step 3 cannot fire, step 4 finds `need_replace` false, and `FRM_NOOP` ratchets `NewRelminMxid` back to 628. This is the single most operationally important fact in the lesson, because "run `VACUUM FREEZE`" is the reflex response to a multixact-age warning and it is **inert** while a locker is open.
- **Once the members are gone, an ordinary `VACUUM` removes a lock-only multixact immediately** — no freeze flag, no aggressive scan, no `vacuum_multixact_freeze_min_age` wait. The tuple went from MXID 628 to `t_xmax` 0 with `HEAP_XMAX_INVALID` under a plain `VACUUM`, and `relminmxid` advanced to 629.

### The two wraparound axes

`SetMultiXactIdLimit` (`multixact.c` L2352-L2420) sets the MXID-space limits, and its arithmetic is deliberately the same shape as `SetTransactionIdLimit`'s:

| limit | value | effect |
|---|---|---|
| `multiWrapLimit` | `oldest_datminmxid + (MaxMultiXactId >> 1)` = +2³¹ | the wrap point |
| `multiStopLimit` | `multiWrapLimit − 3,000,000` | refuse to assign new MXIDs |
| `multiWarnLimit` | `multiWrapLimit − 40,000,000` | `WARNING: database "%s" must be vacuumed before %u more MultiXactIds are used` |
| `multiVacLimit` | `oldest_datminmxid + autovacuum_multixact_freeze_max_age` | force autovacuum (400,000,000 on this cluster) |

The *member* space is not governed here at all — the comment at L2364-L2369 says so explicitly: *"separately from any concern about multixact IDs wrapping, we must ensure that multixact members do not wrap. Limits for that are set in SetOffsetVacuumLimit, not here."* Those thresholds are `MULTIXACT_MEMBER_SAFE_THRESHOLD` = `MaxMultiXactOffset/2` = 2,147,483,647 and `MULTIXACT_MEMBER_DANGER_THRESHOLD` = `MaxMultiXactOffset − MaxMultiXactOffset/4` = 3,221,225,473 (L177-L180) — the 10 GB and 20 GB figures in the documentation, at 5 bytes per member.

The documentation's final asymmetry is the useful one to remember: *"XID exhaustion will block all write transactions, but MXID exhaustion will only block a subset of write transactions, specifically those that involve row locks that require an MXID."*

---

## Hands-On

The cluster was already installed in this container and merely stopped. `pg_lsclusters` first, always; `pg_ctlcluster 16 main start` takes under two seconds. Only `pageinspect` and `pg_walinspect` are needed.

```bash
pg_lsclusters                      # 16  main  5432  down
pg_ctlcluster 16 main start
su postgres -c "psql -c 'create extension if not exists pageinspect'"
```

Put this decoder in place first — it is the whole SLRU reader:

```sql
create or replace function le32(b bytea) returns bigint language sql immutable as
$$ select get_byte(b,0)::bigint + get_byte(b,1)*256
        + get_byte(b,2)*65536 + get_byte(b,3)*16777216::bigint $$;
```

### 1. Read a multixact off the disk, byte by byte

Session A, then session B two seconds later, both `FOR SHARE` on the same row:

```sql
-- A and B, in two psql sessions:
begin; select id from t where id=1 for share;   -- leave open
```

Third session:

```sql
select t_xmax, to_hex(t_infomask) from heap_page_items(get_raw_page('t',0)) where lp=1;
select * from pg_get_multixact_members(
  (select t_xmax::text::xid from heap_page_items(get_raw_page('t',0)) where lp=1));
checkpoint;    -- REQUIRED, or you read stale SLRU bytes

-- the offsets array, as a prefix sum
select mx, le32(pg_read_binary_file('pg_multixact/offsets/0000',(mx%2048)*4,4)) as start_offset
  from generate_series(0,5) mx;

-- the members, decoded from the 20-byte groups
select off,
       le32(pg_read_binary_file('pg_multixact/members/0000',
            ((off/4)%409)*20 + 4 + (off%4)*4, 4)) as member_xid,
       (le32(pg_read_binary_file('pg_multixact/members/0000',
            ((off/4)%409)*20, 4))::bigint >> ((off%4)*8)) & 255 as status
  from generate_series(0,7) off;
```

**What to look for.** `t_xmax` stops being an xid and becomes a small integer the moment the second locker arrives, and `0x1000` appears in `t_infomask`. Entry *m+1* of the offsets array holds the end of multixact *m*'s members, entry *m+2* is still **0**, and entry 0 and member slot 0 are both reserved and empty. The `status` column is the raw `MultiXactStatus` enum; cross-check it against `pg_get_multixact_members`' `mode` strings. Then `select encode(pg_read_binary_file('pg_multixact/members/0000',0,20),'hex')` and find the four flag bytes in front of the four xids by eye.

### 2. Produce all six member statuses from one transaction

```sql
begin;
savepoint s1; select id from t where id=1 for key share;
savepoint s2; select id from t where id=1 for share;
savepoint s3; select id from t where id=1 for no key update;
savepoint s4; select id from t where id=1 for update;
savepoint s5; update t set pad='x' where id=1;
select * from pg_get_multixact_members(
  (select t_xmax::text::xid from heap_page_items(get_raw_page('t',0)) where lp=1));
select lp, t_xmax, to_hex(t_infomask), to_hex(t_infomask2)
  from heap_page_items(get_raw_page('t',0));
```

**What to look for.** Five members with statuses `0x00`–`0x04`, from five different subxids. Then reorder the savepoints so a later lock is *weaker* than an earlier one and watch the multixact **fail to appear** — `heapam.c` L4466-L4530's self-lock short-circuit returns `TM_Ok` without writing. Separately, note the new HOT version's `t_xmax`: it is a **reused** MXID, the lockers-only subset, served by `mXactCacheGetBySet`. For status `0x05`, use a second row: `savepoint; select … for key share; savepoint; delete from t where …`.

### 3. Make the quadratic law come out exactly

```bash
# one row, N concurrent FOR SHARE lockers, staggered so the order is deterministic
for i in $(seq 1 20); do
  printf 'select pg_sleep(%s);\nbegin;\nselect id from t where id=1 for share;\nselect pg_sleep(16);\nrollback;\n' \
    "$(python3 -c "print(($i-1)*0.5)")" > /tmp/h$i.sql
  su postgres -c "psql -q -f /tmp/h$i.sql" >/dev/null 2>&1 &
done
```

Before and after, with a `CHECKPOINT` in between:

```sql
select next_multixact_id, next_multi_offset from pg_control_checkpoint();
```

**What to look for.** `next_multixact_id` advances by exactly **N−1** and `next_multi_offset` by exactly **N(N+1)/2 − 1**. Then run the contrasting shape — *two* transactions locking *2,000 rows* — and watch `next_multixact_id` advance by **one**. The quadratic cost is per-row-contention, not per-row.

### 4. Find the 256-entry cache cliff

Build *W* distinct MXIDs (one session holding the whole table `FOR SHARE`, a second taking a savepoint-level `FOR SHARE` on each row in turn), then from a clean backend:

```sql
select pg_stat_reset_slru('MultiXactOffset');
select pg_stat_reset_slru('MultiXactMember');
begin;
  -- repeat this line P times
  select sum(c) from (select (select count(*) from pg_get_multixact_members(mx::text::xid)) c
                        from generate_series(LO,HI) mx) s;
commit;
-- then, from any session, AFTER at least 1.6 s:
set stats_fetch_consistency = none;
select name, blks_hit, blks_read from pg_stat_slru where name like 'MultiXact%';
```

**What to look for.** With *W* = 200, `blks_hit` is 200 whether *P* is 1 or 2 — the second pass is free. With *W* = 400 it is 400·*P* — every pass pays in full. `blks_read` stays 0 throughout, so what you are watching is lock-and-scan traffic, not I/O. Do **not** try to read the delta mid-transaction: `pgstat_report_stat` bails out below `PGSTAT_MIN_INTERVAL` = 1000 ms, and a backend inside a transaction never idles long enough to flush. Run each configuration as its own transaction and read the counter afterwards. Do not expect wall clock to show the difference either — at ~18 ns per SLRU hit, 400 extra hits is 0.7% of the pass.

---

## Where This Breaks Down

- **`LW_EXCLUSIVE` on a pure read, twice per resolution.** `GetMultiXactIdMembers` serialises against every other member resolution in the cluster on `MultiXactOffsetSLRULock` (L1476) and again on `MultiXactMemberSLRULock` (L1533), even when the page is already in an SLRU buffer. `clog.c` and `subtrans.c` both avoid this with `SimpleLruReadPage_ReadOnly`; `multixact.c` uses that function in exactly one non-hot place. Borodin's report measured 80% of wait time on the offsets lock in production. **This lesson did not measure the concurrency shape at all** — every number above is single-threaded. N backends resolving distinct MXIDs, finding where shared throughput stops scaling, is the number operators actually need and it is unmeasured.
- **Eight buffers.** `NUM_MULTIXACTOFFSET_BUFFERS` = 8 and `NUM_MULTIXACTMEMBER_BUFFERS` = 16 are compile-time constants in `multixact.h` L33-L34, against 32 for `pg_subtrans` and up to 128 for `pg_xact`. A resident window of 16,384 MXIDs is nothing on a cluster that burns MXIDs, and once you miss, a `SimpleLruReadPage` does a 8 kB `pread` **while holding the exclusive lock**. PostgreSQL 16 has no GUC for this; the hackers thread asking for one is from 2020.
- **The cache is a linked list, searched linearly, twice.** 256 entries, `dclist_foreach`, and `mXactCacheGetBySet` additionally `qsort`s the candidate member array on every call (L1639-L1641) before comparing. For a transaction that touches many distinct multixacts this is 256 pointer-chases per lookup; for one that locks a whole table it is the thing that saves you. There is no hash index on either lookup path and no counter for either hit rate.
- **A cyclic working set just over 256 gets a 0% hit rate.** Measured: 400 distinct MXIDs re-scanned in order hit the SLRU 400 times per pass, forever. This is the LRU-under-cyclic-scan pathology, and PostgreSQL has a documented fix for the identical problem in the buffer manager (the `BAS_BULKREAD` strategy ring, lesson 09) that is not applied here.
- **Quadratic member consumption.** A hot row under *N* lockers costs ~5·N²/2 bytes of members SLRU. There is no way to cap it, no counter for it, and the only visible symptom is the members directory growing — followed eventually by `ERROR: multixact "members" limit exceeded`, which blocks precisely the transactions that need row locks and nothing else, making it an unusually confusing outage.
- **`VACUUM (FREEZE)` is inert against a live locker.** Measured above. The operator's instinct when `mxid_age(relminmxid)` climbs is to freeze harder; the mechanism holding `relminmxid` back is `GetOldestMultiXactId`, which no `VACUUM` option overrides — you have to end the transaction. And because `relminmxid` is per-table, feeding `datminmxid` and then `pg_control`'s cluster-wide minimum (`README.tuplock` L107-L113), one never-vacuumed table can keep gigabytes of members on disk. Watch out for `mxid_age(0)` = `INT_MAX` (`xid.c` L124-L125) while sampling: it means `VACUUM` already cleared the xmax, not that the age is huge. It bit this run.
- **`HEAP_XMAX_COMMITTED` is never set alongside `HEAP_XMAX_IS_MULTI`** (`README.tuplock` L152-L153, asserted at `heapam.c` L5193-L5194). So the hint-bit shortcut lesson 15 measured — one write buys permanent freedom from `pg_xact` — has **no equivalent for a multixact xmax containing an update. Every reader of such a tuple pays `MultiXactIdGetUpdateXid` plus a `pg_xact` probe, every time, until VACUUM replaces the multi.** The `LOCK_ONLY` fast path covers lock-only multis and nothing else.

## Further Study

- [`multixact.c` L1-L68](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/multixact.c#L1-L68) — the module header comment is the best single document on multixacts and explains the rejected one-file design, the inverted WAL rule, and the truncation chain in 68 lines.
- [`README.tuplock`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/README.tuplock) — 233 lines; L76-L97 on why a MultiXact may now contain an updater, L117-L153 on every infomask bit involved.
- [PostgreSQL 16 documentation, 25.1.5.1 Multixacts and Wraparound](https://www.postgresql.org/docs/16/routine-vacuuming.html) — the operational contract: the 10 GB / 20 GB member thresholds, the 40-million warning and 3-million stop, and the four ways MXID recovery differs from XID recovery.
- [pgsql-hackers: "MultiXact\SLRU buffers configuration" (Borodin, 2020)](https://www.postgresql.org/message-id/2BEC2B3F-9B61-4C1D-9FB5-5FAB0F05EF86%40yandex-team.ru) — the production incident behind the exclusive-lock concern, with the 80/20 wait-event split and the `NUM_MXACTOFFSET_BUFFERS` experiment.
- [`FreezeMultiXactId`, `heapam.c` L6539-L6880](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c#L6539-L6880) — read the 58-line header comment before the body; it states the postconditions the two passes exist to preserve.

## Next Steps

1. **Measure the concurrency shape of `MultiXactOffsetSLRULock`.** N backends, each resolving a distinct MXID in a tight loop, N = 1..32 on 2 vCPUs. Find where aggregate resolutions/second stops rising. This is the one number that would make Borodin's 2020 report reproducible on a laptop, and it is the strongest evidence for either a GUC or a per-page lock.
2. **Build the `ERROR: multixact "members" limit exceeded` case.** `OFFSET_WARN_SEGMENTS` = 20 and `MULTIXACT_MEMBER_SAFE_THRESHOLD` = 2³¹−1 are far away, but the quadratic law makes them reachable: ~65,000 lockers on one row would do it, or a smaller N against a rebuilt cluster. Nobody appears to have published the failure mode.
3. **Check whether a `RELEASE`d savepoint's lock survives in the multixact.** `MultiXactIdExpand` keeps members that are `TransactionIdIsInProgress`, and a released subxid of a running transaction still answers true. Predict: releasing savepoints does not shrink the member array. Untested, and it pairs with lesson 16's open item (3).
4. **Settle PL/pgSQL `EXCEPTION` blocks.** They are internal subtransactions (`transam/README` L179-L186). A loop with one `EXCEPTION` block per iteration, each taking an *upgraded* lock on one row, should grow a multixact quadratically — and is the most plausible accidental route to the member-space problem in real application code. Lesson 16 left this open from the subxid side; it is now open from both.
5. **Hand lesson 18 the multixact half of freezing**: `FRM_RETURN_IS_MULTI` has not been observed (it needs a multi straddling `FreezeLimit` with two members worth keeping), and `FREEZE_PAGE`'s record contents for a multixact xmax are unexamined.

## Sources

Code was read from the Ubuntu source package `postgresql-16` `16.15-0ubuntu0.24.04.1` (`apt-get source postgresql-16`, 33 MB), the same build the measured cluster runs. Eleven files were proven **byte-identical** to upstream `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b` by computing `sha1("blob <len>\0" + bytes)` locally and comparing against the blob SHAs returned by `mcp__github__get_file_contents` directory listings of `src/backend/access/transam`, `src/backend/access/heap`, `src/include/access` and `src/backend/commands` — so every line number cited below is valid at the permalink given. The Debian patch series is 14 patches and touches none of these files.

| file | blob | read |
|---|---|---|
| [`src/backend/access/transam/multixact.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/multixact.c) | `0778a7c9` | most of it: L1-L330, L400-L560, L877-L1072, L1180-L1260, L1364-L1760, L2352-L2700, L2890-L2900, L3524-L3583 |
| [`src/include/access/multixact.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/multixact.h) | `246f757f` | in full (165 lines) |
| [`src/backend/access/heap/README.tuplock`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/README.tuplock) | `16f7d78b` | L1-L30, L76-L153 |
| [`src/backend/access/heap/heapam.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam.c) | `b2516535` | L130-L245, L4455-L4530, L5129-L5290, L6532-L6790, L7004-L7100, L7525-L7690 |
| [`src/backend/access/heap/heapam_visibility.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/heapam_visibility.c) | `a7160013` | L1008-L1110 |
| [`src/include/access/htup_details.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/htup_details.h) | `e01f4f35` | L190-L280, L360-L375 |
| [`src/backend/access/transam/slru.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/slru.c) | `71ac70fb` | the `ReadOnly` call sites |
| [`src/include/access/slru.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/slru.h) | `a8a424d9` | L25-L40 |
| [`src/backend/commands/vacuum.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/commands/vacuum.c) | `3185062b` | L385-L400, L1082-L1220 |
| [`src/backend/access/heap/vacuumlazy.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/vacuumlazy.c) | `9fa88960` | listing only |
| [`src/include/access/heapam.h`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/access/heapam.h) | `edf8ec69` | listing only |

Also read this run: [`subtrans.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/subtrans.c) (`62bb6101`) and [`clog.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/clog.c) (`4a431d58`) for the `SimpleLruReadPage_ReadOnly` comparison, and [`xid.c`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/utils/adt/xid.c) for `mxid_age`.

Documentation and mailing list:

- [PostgreSQL 16 docs, 25.1 Routine Vacuuming — 25.1.5.1 Multixacts and Wraparound](https://www.postgresql.org/docs/16/routine-vacuuming.html)
- [pgsql-hackers, "MultiXact\SLRU buffers configuration", Andrey M. Borodin, 2020](https://www.postgresql.org/message-id/2BEC2B3F-9B61-4C1D-9FB5-5FAB0F05EF86%40yandex-team.ru)
- [PostgreSQL source browser, `multixact.c` (git master, for cross-checking function boundaries)](https://doxygen.postgresql.org/multixact_8c_source.html)
- [AWS Database Blog, "MultiXacts in PostgreSQL: usage, side effects, and monitoring"](https://aws.amazon.com/fr/blogs/database/multixacts-in-postgresql-usage-side-effects-and-monitoring/)

**Measurement environment.** PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, Linux 6.18, ext4, 2 vCPU / 8 GB. `block_size` 8192, `shared_buffers` 128 MB, `data_checksums` off, `wal_log_hints` off, `synchronous_commit` on, `autovacuum_multixact_freeze_max_age` 400,000,000, `vacuum_multixact_freeze_min_age` 5,000,000. Extensions: `pageinspect`, `pg_walinspect`. Six experiments; throwaway tables `pg17_e1`–`pg17_f`.

## Takeaways

- **The offsets file exists because a multixact is variable-length.** It is a prefix-sum array with a one-entry lookahead, so `nmembers` is a subtraction and every creation writes **two** offset entries. Offset 0 is reserved to mean "unset", which costs one wasted member slot at bootstrap and one special case on each side.
- **Member flags are the `MultiXactStatus` enum, one whole byte each, interleaved in 20-byte groups of four.** Verified by reading the raw bytes and matching them against `pg_get_multixact_members` member for member. Five bytes per member; 12 bytes per page abandoned for alignment.
- **`HEAP_XMAX_LOCK_ONLY` is the bit that keeps readers out of `pg_multixact`.** Measured: 4,000 visibility checks against live lock-only multixacts cost **zero** SLRU lookups, because `heapam_visibility.c` L1082 returns before L1085 ever tests `IS_MULTI`. This is the exact inverse of lesson 16's D+1 law, where the reader paid everything.
- **Expansion never mutates — it copies.** So *N* lockers converging on one row cost **N−1 MXIDs and N(N+1)/2 − 1 member slots**, measured exactly (19 and 209 at N = 20). The per-backend set cache is what keeps this survivable: two transactions locking 2,000 rows consumed **one** MXID.
- **`MAX_CACHE_ENTRIES` = 256, and it is a cliff, not a slope.** A cyclic working set of 200 distinct MXIDs re-reads for free; 400 pays full price on every pass, forever. Same shape as lesson 16's 64-slot subxid cache, one order of magnitude up.
- **The read path takes both SLRU locks `LW_EXCLUSIVE`, every time** — the only hot SLRU read path in the tree that does not try shared first, backed by only 8 and 16 buffers. That single design choice is the whole multixact scalability story, and it is visible in the source as an absence: `SimpleLruReadPage_ReadOnly` appears once in `multixact.c`, and not where it matters.
- **One live shared locker pins `relminmxid` for the whole table and `VACUUM (FREEZE)` cannot move it**, because `GetOldestMultiXactId` holds `OldestMxact` back and `MultiXactCutoff` is clamped to it. Conversely, once the lockers are gone, a plain `VACUUM` drops a lock-only multixact immediately, regardless of `vacuum_multixact_freeze_min_age`.
- **There are two 32-bit wraparound counters here, not one.** The MXID space is governed by `SetMultiXactIdLimit`; the member space is governed separately and is the one the quadratic law threatens. MXID exhaustion is also the only wraparound failure in PostgreSQL that blocks *some* write transactions and not others.
