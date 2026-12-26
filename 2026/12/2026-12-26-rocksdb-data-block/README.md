<!--
entry-meta
date: 2026-12-26
type: lesson
track: RocksDB
lesson: 03
category: Database Internals
title: The data block
slug: rocksdb-data-block
-->

# The data block

**2026-12-26 · RocksDB Track · Lesson 03 of 35**

## Where This Fits

- **Lesson 01** established the internal key: a user key followed by an 8-byte little-endian trailer packing a 56-bit sequence number with an 8-bit `ValueType`, and `InternalKeyComparator`'s two-stage ordering (user key ascending, then packed trailer *descending*). Every byte this lesson decodes is one of those keys. → [`2026-12-24-rocksdb-internal-key`](../2026-12-24-rocksdb-internal-key/README.md)
- **Lesson 02** established the file skeleton: the 53-byte `format_version ≥ 6` footer, `BlockHandle`'s varint `(offset, size)` pair, the `next = offset + size + 5` chaining rule, and the block trailer `Mask(CRC32C(payload ‖ compression_byte)) + (base_context_checksum ^ block_offset)`. That arithmetic is what lets this lesson *prove* where a data block's payload ends. → [`2026-12-25-rocksdb-sst-footer`](../2026-12-25-rocksdb-sst-footer/README.md)
- **This lesson** opens the payload. Three things: how `BlockBuilder` turns a key stream into `<shared><non_shared><value_length><key_delta><value>` entries, what `block_restart_interval` actually buys and costs (measured, both directions), and how `BlockIter`'s binary search over the restart array finds a key — including an experiment that confirms *which* restart points a given `Seek` touches by corrupting one it should not touch.
- **It sets up** item 04 (the block trailer and `block_fetcher.cc`: this lesson re-stamps a block checksum by hand, so item 04 inherits a working oracle) and item 05 (index blocks: the restart array, `DecodeKeyV4`, and the `is_uniform` → interpolation-search path all belong there, and §6 hands them over precisely).

---

## §0 — Provenance

Per [`tracks/rocksdb-run-playbook.md`](../../../tracks/rocksdb-run-playbook.md) (R1), this track reads one artefact and measures another. Both are named here and every claim below says which side it came from.

| | Artefact | Used for |
|---|---|---|
| **Source** | `facebook/rocksdb` @ `3f56cbf410d680da46af16e6f19ab10da52be2f5` (`v11.14.0`) | Every file/line citation and every `§1–§4` mechanism claim. Permalinked. |
| **Measurement** | Ubuntu 24.04 `noble/universe` `rocksdb-tools` + `librocksdb-dev` **8.9.1-2** | Every number, byte table and tool output in `§5`. |
| **Bridge** | `format_version = 6`, set explicitly (trap R5) | fv6/fv7/fv8 share one footer layout, so an 8.9.1 fv6 artefact stands in for a pinned fv7 one for file-level structure. |

**The bridge is weaker for this lesson than it was for lesson 02, and that is the interesting part.** The *entry* encoding (`§1`) is unchanged from LevelDB and is identical in both. The *restart array* (`§3`) is identical. But the data block's packed footer gained three feature bits at the pin, the reader gained a restart-offset validation loop, and `DecodeEntry` turned an `assert` into a branch. `§5.4` measures 8.9.1's behaviour in exactly those places and `§6` states what the pin does instead. **Where a claim is a code read with no 8.9.1 counterpart, it says so in the sentence.**

One more measured provenance fact, because it matters for `§5`: **8.9.1 does not record the restart interval anywhere in the file.** At the pin it is a table property, `"rocksdb.data.block.restart.interval"` ([`table/table_properties.cc#L511-L514`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/table_properties.cc#L511-L514)), written from `props.data_block_restart_interval` ([`block_based_table_builder.cc#L2028-L2030`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L2028-L2030)). In an 8.9.1-written SST the byte string `restart` does not occur at all:

```
$ python3 -c "d=open('db_s16/000009.sst','rb').read(); print(d.find(b'restart'))"
-1
```

So every restart interval reported in `§5` was **derived from the restart offsets**, not read from metadata. That is also why the Hands-On decoder has to reconstruct it.

---

## §1 — The entry

A data block is a flat array of variable-length entries followed by a restart array followed by a packed footer. One entry is five fields, in this order:

| Field | Encoding | Meaning |
|---|---|---|
| `shared` | varint32 | bytes this key shares with the *previous entry's* key, as a prefix |
| `non_shared` | varint32 | bytes of this key stored here |
| `value_length` | varint32 | length of the value that follows |
| key delta | `non_shared` raw bytes | the suffix of the internal key |
| value | `value_length` raw bytes | the value, inline |

The full key is `prev_key[0:shared] ‖ key_delta`. There is no length field for the whole key and no separator: the three varints *are* the framing.

**The decoder is a single functor with four shapes**, all in [`table/block_based/block_util.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h):

| Functor | Line | Reads | Used by |
|---|---|---|---|
| `DecodeEntry` | [L29-L66](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h#L29-L66) | all three varints | data blocks, meta blocks |
| `DecodeKey` | [L68-L76](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h#L68-L76) | the three, discards `value_length` | restart-point probes |
| `DecodeKeyV4` | [L81-L110](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h#L81-L110) | `shared`, `non_shared` only | index blocks (`format_version ≥ 4`), where the value is a self-delimiting `BlockHandle` |
| `DecodeEntryV4` | [L114-L121](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h#L114-L121) | delegates to `DecodeKeyV4`, forces `value_length = 0` | index-block iteration |

`DecodeEntry` has a three-byte fast path worth quoting, because it explains why the block layout puts the three small integers adjacent:

```cpp
*shared     = reinterpret_cast<const unsigned char*>(p)[0];
*non_shared = reinterpret_cast<const unsigned char*>(p)[1];
*value_length = reinterpret_cast<const unsigned char*>(p)[2];
if ((*shared | *non_shared | *value_length) < 128) {
  // Fast path: all three values are encoded in one byte each
  p += 3;
} else { /* three GetVarint32Ptr calls */ }
```

Three unconditional byte loads, one OR, one compare. The slow path is only taken when some field is ≥ 128 — i.e. keys longer than 127 bytes, or values longer than 127 bytes. **The common case does not call a varint decoder at all.** `block.cc` makes the same bet again in the per-key-checksum path, with a comment that measured it: *"DecodeEntry() for every entry measured up to 80% more instructions"* ([`block.cc#L1855`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1855)).

There is a fifth optional field at the pin — a `value_offset` varint, present only on restart entries when the block uses separated key/value storage. See `§6`.

---

## §2 — The builder

`BlockBuilder` is 618 lines and one hot function. The public surface is two `Add` entry points that differ only in where `last_key` comes from:

| Entry point | Line | `last_key` source |
|---|---|---|
| `Add` | [L259-L272](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L259-L272) | the builder's own `last_key_` member, copied on every call |
| `AddWithLastKey` | [L274-L298](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L274-L298) | passed in by the caller, who already has it |

`AddWithLastKey` exists to delete a `std::string::assign` per key. It also contains a small branchless trick worth noticing, because it is the shape of the whole file:

```cpp
size_t buffer_size = buffer_.size();
size_t last_key_size = last_key_param.size();
assert(buffer_size == 0 || buffer_size >= last_key_size - strip_ts_sz_);
Slice last_key(last_key_param.data(), last_key_size * (buffer_size > 0));
```

The first key in a block must have no predecessor to delta against. Rather than branch on `buffer_.empty()`, it multiplies the length by the boolean — an empty `Slice` costs a `imul`, not a predicted-badly jump. The comment says so explicitly: *"we want to avoid conditional jumps like `buffer_.empty() ? ... : ...` so we can use a fast arithmetic operation instead."*

### 2.1 — `AddWithLastKeyImpl`, the only function that writes a byte

[L300-L446](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L300-L446). The restart decision is five lines and comes *first*, before anything is written:

```cpp
uint32_t shared = 0;                           // number of bytes shared with prev key
if (counter_ >= block_restart_interval_) {
  restarts_.push_back(buffer_size32);          // L329 - record the offset of this entry
  estimate_ += sizeof(uint32_t);
  counter_ = 0;
} else if (use_delta_encoding_ && !skip_delta_encoding) {
  shared = static_cast<uint32_t>(
      key_to_persist.difference_offset(last_key_persisted));   // L335
}
```

Four facts fall out of those five lines, and three of them are easy to get wrong:

1. **A restart point is defined by `shared == 0`, not by the restart array.** The array records *where* restart points are; the `shared == 0` in the entry is what makes the entry self-contained. The reader relies on both and cross-checks them (`§4.3`).
2. **`restarts_` is initialised to `{0}` in the constructor** — [L105](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L105), `restarts_(1, 0), // First restart point is at offset 0`. So entry 0 is a restart point without the branch ever firing, and `counter_` starts at 0. The first interval therefore contains `block_restart_interval` entries and so does every other one.
3. **`shared` is computed over the *internal* key, trailer included.** `difference_offset` knows nothing about the 8-byte trailer. Two versions of the same user key share all of the user key *and* the leading trailer bytes that happen to match — which, because the trailer is little-endian, means the low byte of the packed `(seq << 8) | type` can be absorbed into the shared prefix. Lesson 01 §5.3 decoded exactly that case; this lesson's fixture avoids it by giving every key a distinct user key.
4. **`estimate_` is maintained incrementally**, and the flush policy reads it. `EstimateSizeAfterKV` ([L173-L207](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L173-L207)) is what `flush_block_policy` calls to decide whether the *next* key would overflow `block_size`. It is honest about being wrong: *"this is an imprecise estimate as it accounts for the whole key size instead of non-shared key size"*, and for value-delta encoding it guesses *"half the full value size"*. So `block_size` is a soft target computed from an acknowledged over-estimate — which is why the 1 MiB `block_size` in `§5` reliably produced exactly one data block for 64 keys.

The write itself is three statements:

```cpp
PutVarint32(&buffer_, shared, non_shared, value_size);        // L405 (non-V4, non-separated)
buffer_.append(key_to_persist.data() + shared, non_shared);   // L412
values_buffer.append(value.data(), value_size);               // L427 (== buffer_ when not separated)
...
counter_++;                                                   // L444
```

### 2.2 — `Finish`

[L210-L257](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L210-L257). In order:

1. (pin only) rewrite restart keys to strip the block-common prefix — `§6.1`
2. (pin only) `is_uniform_ = ScanForUniformity()` — `§6.3`
3. append the values section, if separated — `§6.2`
4. `for (i : restarts_) PutFixed32(&buffer_, restarts_[i]);` — **fixed 32, not varint**
5. build a `DataBlockFooter`, optionally append the data-block hash index, `footer.EncodeTo(&buffer_)`

Step 4 is the one choice that shapes everything downstream: the restart array is **fixed-width**, so the reader can index it with one multiply and read restart *k* without reading restart *k−1*. Random access into the array is the entire basis of binary search. A varint array would have saved roughly 2 bytes per restart on small blocks and destroyed the search.

---

## §3 — The restart array and the packed footer

Tail of every data block, in bytes:

```
[ entries ... ][ restarts[0] ][ restarts[1] ] ... [ restarts[n-1] ][ packed ]
                 4 bytes LE     4 bytes LE          4 bytes LE      4 bytes LE
```

`packed` is 28 bits of `num_restarts` plus four feature bits. At the pin the layout is spelled out in [`table/block_based/data_block_footer.h#L28-L36`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.h#L28-L36) and implemented in [`data_block_footer.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.cc):

| Bit | Constant | Meaning | Written by 8.9.1? |
|---|---|---|---|
| 31 | `kHashIndexBit` | `kDataBlockBinaryAndHash` — a data-block hash index follows the restart array | **yes** (its only feature bit) |
| 30 | `kExtendedMetadataBit` | **reserved escape.** No feature defines it; a set bit is rejected as corrupt | no |
| 29 | `kUniformKeysBit` | keys are uniformly distributed → `kAuto` index search picks interpolation | no |
| 28 | `kSeparatedKVBit` | keys and values live in separate sections inside the block | no |
| 27..0 | — | `num_restarts`, capped at `kMaxNumRestarts = (1u << 28) - 1` ([L71](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.h#L71)) | yes |

Two things in that header's comment are worth more than the table.

**First, bit 30 is reserved for a reason that is really a bug report about old readers.** The comment ([L47-L52](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.h#L47-L52)) explains that bits 28-29 set in a file read by an older RocksDB look like an *absurdly large* `num_restarts`, which that version's `num_restarts * sizeof(uint32_t) > size` check catches. But bit 30, multiplied by 4, **overflows 32 bits and the corruption check silently passes**. So bit 30 could not be used safely until `format_version 8` let the writer know the reader is new enough to reject it. The reserved bit is not caution; it is a specific arithmetic hazard being fenced off.

**Second, the `format_version 8` common-prefix feature deliberately uses no bit at all** ([L38-L45](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.h#L38-L45)): *"the prefix occupies the leading bytes `[0, restarts[0])` of the block, so a non-zero `restarts[0]` self-signals it. `restarts[0]` is always 0 in every other block (all versions, all block types), so the reader detects the prefix without a bit and without knowing `format_version`."* A value that was previously an invariant becomes the signal. `§5.4` shows what 8.9.1 does when it meets that signal, and the answer is not "nothing".

`kMaxNumRestarts`'s comment also contains a nice piece of arithmetic honesty: 2²⁸−1 is adequate because a 4 GiB block at `restart_interval = 1` with minimum-size entries (3 varint bytes + 9-byte internal key + empty value, plus 4 bytes of restart array = 16 bytes per restart) admits at most `(2³² − 4) / 16 ≈ 268 M` restarts. The cap was chosen to be exactly unreachable.

---

## §4 — The reader

### 4.1 — Bootstrap: `Block::Block`

[`block.cc#L1596-L1693`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1596-L1693). The constructor never sees `format_version`. It works out the block's shape from the bytes alone, back to front:

1. `DataBlockFooter::DecodeFrom(&input)` — consumes the packed uint32 from the end, and the `values_section_offset` before it if `kSeparatedKVBit` is set.
2. If the index type is `kDataBlockBinaryAndHash`, initialise the hash index and `remove_suffix` it, so `input` now ends with the restart array.
3. `restart_offset_ = input.size() - num_restarts_ * sizeof(uint32_t)`. If `input.size()` is smaller than that product, `size = 0` — the error marker.
4. **Validate every restart offset** (pin only, [L1657-L1686](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1657-L1686)): each must be `< keys_end_offset` and *strictly* greater than the previous one; an empty block must have exactly one restart at offset 0.
5. Then, and only then: `if (first_restart > 0) common_prefix_size_ = first_restart;`

Step 4 before step 5 is not incidental. The common-prefix signal is "`restarts[0] != 0`", and a corrupt `restarts[0]` is indistinguishable from it. The validation loop runs first so that the only way to reach step 5 is through a restart array that is internally consistent.

Note what is *not* validated: that restart offsets point at entries whose `shared == 0`. That is checked lazily, per probe, in `GetRestartKey`.

### 4.2 — Position: three one-liners that define iteration

| Function | Line | Body |
|---|---|---|
| `NextEntryOffset()` | [`block.h#L800-L803`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.h#L800-L803) | `(entry_.data() + entry_.size()) - data_` |
| `GetRestartPoint(i)` | [`block.h#L810-L817`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.h#L810-L817) | `DecodeFixed32(data_ + restarts_ + i * 4)` |
| `SeekToRestartPoint(i)` | [`block.h#L818-L828`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.h#L818-L828) | clears `raw_key_`, sets `entry_ = Slice(data_ + GetRestartPoint(i), 0)` |

`SeekToRestartPoint` does not decode anything. It sets `entry_` to a **zero-length slice at** the restart offset, so that the next `ParseNextKey` — which starts at `NextEntryOffset()`, i.e. the end of `entry_` — lands exactly on the restart entry. Positioning is expressed as "an empty entry just before the one I want". It also back-computes `cur_entry_idx_ = index * block_restart_interval_ - 1`, which is the only place the restart interval is needed at read time, and is why the reader has to be *told* it (`create_context` carries it, [`block_based_table_builder.cc#L1609-L1610`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L1609-L1610)).

### 4.3 — Decode: `ParseNextKey`

[`block.cc#L664-L773`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L664-L773). Advance, decode, then branch on `shared`:

- **`shared == 0`** → the key is wholly present in the block. `UpdateRawKeyAndMaybePadMinTimestamp(Slice(p, non_shared))` points `raw_key_` straight at the block buffer, **no copy**. (At the pin, if the block has a common prefix, `SetKeyPrependingPrefix` instead.)
- **`shared != 0`** → `raw_key_.TrimAppend(shared, p, non_shared)`: truncate the accumulated key to `shared` bytes and append the delta. The iterator's key buffer *is* the decompression state.

Then the restart cross-check, which is the cheapest piece of integrity checking in the engine:

```cpp
if (shared == 0) {
  while (restart_index_ + 1 < num_restarts_ &&
         GetRestartPoint(restart_index_ + 1) < current_) {
    ++restart_index_;
  }
}
```

The two representations of "where the restart points are" are reconciled on every self-contained entry, during forward iteration, for free.

Three corruption gates are in this function, all `UNLIKELY`-marked: `p == nullptr || raw_key_.Size() < shared` (a delta claiming more shared bytes than exist), `entry_length > key_limit - p` (an entry running past the keys section), and — pin only — a `value_offset`-carrying entry whose `shared != 0`.

### 4.4 — Search: `BinarySeekRestartPointIndex`

[`block.cc#L950-L1022`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L950-L1022). It is a binary search with a sentinel and two invariants stated in the comment above it ([L938-L949](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L938-L949)):

```cpp
int64_t left = -1;                 // sentinel: a key less than all keys
int64_t right = num_restarts_ - 1;
while (left != right) {
  int64_t mid = left + (right - left + 1) / 2;   // rounds UP, lands in (left, right]
  ...
  if (cmp < 0)       left  = mid;
  else if (cmp > 0)  right = mid - 1;
  else             { *skip_linear_scan = true; left = right = mid; }
}
```

- **The `-1` sentinel removes a bounds check.** `left` is "the last restart key known to be ≤ target"; `-1` stands for "none, and that's fine". The post-loop `if (left == -1)` then means *all* restart keys were > target, so the answer is entry 0 and no scan is needed.
- **`mid` rounds up** so that `mid > left` always, which is what guarantees termination when `right - left == 1`.
- **Two outputs, not one.** `*index` is where the linear scan starts; `*skip_linear_scan` says the restart key *is* the answer, so it need not be compared again. The contract additionally promises that *restart key `index+1` is strictly greater than target*, which the caller spends:

```cpp
// FindKeyAfterBinarySeek, block.cc L887-L895
max_offset = GetRestartPoint(index + 1);
...
if (current_ == max_offset) {
  assert(CompareCurrentKey(target) > 0);
  break;                       // terminate with NO key comparison
}
```

**The linear scan's termination test is an offset equality, not a key comparison.** One integer compare replaces one full `InternalKeyComparator` call on the last step of every seek that runs off the end of its interval. The assert documents the invariant that makes it legal; the `assert` is compiled out, the elision is not.

There is one more exit: `restarts_ == 0` returns `false` immediately, for SST files dedicated to range tombstones, whose index blocks have `num_restarts_ == 1` but no keys.

### 4.5 — The whole path

```mermaid
flowchart TB
  subgraph BYTES["Data block on disk (measured: db_ri4/000009.sst, 233-byte payload + 5-byte trailer)"]
    direction LR
    E["entries [0, 217)<br/>12 × &lt;shared&gt;&lt;non_shared&gt;&lt;value_length&gt;&lt;key_delta&gt;&lt;value&gt;"]
    R["restart array [217, 229)<br/>fixed32 LE: 0, 72, 144"]
    P["packed [229, 233)<br/>0x00000003"]
    T["trailer [233, 238)<br/>0x00 + CRC 0x48e96e80"]
    E --- R --- P --- T
  end

  P -->|"DataBlockFooter::DecodeFrom<br/>(bits 31/30/29/28, then low 28)"| C1
  subgraph BOOT["Block::Block, back to front (block.cc L1596-L1693)"]
    C1["num_restarts = 3<br/>is_uniform = false<br/>separated_kv = false"]
    C2["restart_offset_ = input.size() - 3*4"]
    C3{"validate:<br/>strictly increasing,<br/>all &lt; keys_end?"}
    C4["restarts[0] != 0<br/>⇒ common_prefix_size_"]
    C1 --> C2 --> C3
    C3 -->|no| CERR["size = 0 (error marker)<br/>GetCorruptionStatus()"]
    C3 -->|yes| C4
  end

  C4 --> NDI["NewDataIterator<br/>(no search-type argument:<br/>data blocks are ALWAYS binary)"]
  C4 --> NII["NewIndexIterator<br/>kAuto ⇒ is_uniform &amp;&amp; bytewise<br/>? kInterpolation : kBinary"]

  NDI --> SK["DataBlockIter::SeekImpl (L215)"]
  SK --> BS["BinarySeekRestartPointIndex (L950)<br/>left = -1 sentinel, mid rounds up<br/>probe = GetRestartKey + full compare"]
  BS -->|"index, skip_linear_scan"| FK["FindKeyAfterBinarySeek (L877)"]
  FK --> STR["SeekToRestartPoint(index)<br/>entry_ = zero-length slice at offset"]
  STR --> PN["ParseNextKey (L664)<br/>shared==0 ⇒ zero-copy<br/>shared!=0 ⇒ TrimAppend"]
  PN --> LOOP{"current_ == GetRestartPoint(index+1)?"}
  LOOP -->|yes| DONE["stop: NO key comparison"]
  LOOP -->|no| CMP{"CompareCurrentKey(target) >= 0?"}
  CMP -->|yes| DONE
  CMP -->|no| PN

  NII -.->|"item 05"| INTERP["InterpolationSeekRestartPointIndex (L1142)<br/>ReadBe64FromKey, kGuardLen=8,<br/>kMaxPoorSearches=8 ⇒ fall back to binary"]
```

---

## §5 — Measured

All of `§5` is 8.9.1, `format_version = 6`, `kNoCompression` (trap R3), `disable_auto_compactions = true` (trap R2), `block_size = 1 MiB`, no filter block, keys `key00..keyNN` written in ascending order so sequence numbers and key order agree. The fixture writer, the decoder and the search simulator are all reproduced in Hands-On.

### 5.1 — One block, 12 entries, decoded to the byte

`block_restart_interval = 4`, 12 keys. `sst_dump --show_properties` reports `data block size: 238`, so the payload is 233 bytes. **That boundary is not assumed — it is proved by the checksum**, using lesson 02's arithmetic (R7) with `base_context_checksum = 2047670519` read from the fv6 footer:

```
data block: payload=233B compression_byte=0x00 stored=0x48e96e80 computed=0x48e96e80 MATCH=True
```

```
0000000 00 0d 05 6b 65 79 30 30 01 01 00 00 00 00 00 00  >...key00........<
0000016 76 61 6c 30 30 04 09 05 31 01 02 00 00 00 00 00  >val00...1.......<
0000032 00 76 61 6c 30 31 04 09 05 32 01 03 00 00 00 00  >.val01...2......<
...
0000208 00 00 00 00 76 61 6c 31 31 00 00 00 00 48 00 00  >....val11....H..<
0000224 00 90 00 00 00 03 00 00 00 00 80 6e e9 48 00 05  >...........n.H..<
```

Decoded:

| # | off | `shared` | `non_shared` | `value_length` | user key | seq | type | value | restart? |
|---:|---:|---:|---:|---:|---|---:|---:|---|---|
| 0 | 0 | 0 | 13 | 5 | `key00` | 1 | 1 | `val00` | **YES** |
| 1 | 21 | 4 | 9 | 5 | `key01` | 2 | 1 | `val01` | |
| 2 | 38 | 4 | 9 | 5 | `key02` | 3 | 1 | `val02` | |
| 3 | 55 | 4 | 9 | 5 | `key03` | 4 | 1 | `val03` | |
| 4 | 72 | 0 | 13 | 5 | `key04` | 5 | 1 | `val04` | **YES** |
| 5 | 93 | 4 | 9 | 5 | `key05` | 6 | 1 | `val05` | |
| … | | | | | | | | | |
| 8 | 144 | 0 | 13 | 5 | `key08` | 9 | 1 | `val08` | **YES** |
| 9 | 165 | 4 | 9 | 5 | `key09` | 10 | 1 | `val09` | |
| 10 | 182 | **3** | **10** | 5 | `key10` | 11 | 1 | `val10` | |
| 11 | 200 | 4 | 9 | 5 | `key11` | 12 | 1 | `val11` | |

`num_restarts=3  restarts=[0, 72, 144]  keys_section=[0,217)`

Seven things this one table settles:

1. **`shared = 0, non_shared = 13` on a restart entry**: 5 user-key bytes + the 8-byte trailer. `01 01 00 00 00 00 00 00` little-endian is `0x101` = `(1 << 8) | 1` — seq 1, `kTypeValue`. Lesson 01's pack, read out of a block header.
2. **`shared = 4` for `key00 → key01`**: the shared prefix is `key0`, and `non_shared = 9` is one user byte plus the whole trailer. **The trailer is never shared here** — the sequence number differs on every key, and it sits at the *end*, so a differing seq forces 8 non-shared bytes. Delta encoding pays off on user-key prefixes and is defeated by the trailer.
3. **Entry 10's `shared = 3`** (`key09 → key10`, common prefix `key`) is the one place the fixture's own key names bite, and it accounts for exactly the 6 extra bytes seen in `§5.2`'s `ri = 64` row.
4. **`restarts[0] = 0`**, as the constructor's `restarts_(1, 0)` promises, and as the pin's common-prefix signal requires everywhere else.
5. **Restart offsets land exactly where arithmetic says.** Entry 0 is `3 + 13 + 5 = 21` bytes; entries 1-3 are `3 + 9 + 5 = 17`; `21 + 3×17 = 72` ✓. Interval two is `21 + 3×17 = 72` more → `144` ✓.
6. **The restart array is fixed32 and the packed footer is `03 00 00 00`** — `num_restarts = 3` with no feature bits, as expected from 8.9.1.
7. **`keys_section` ends at 217 = `restart_offset_`.** The decoder asserted that every restart offset begins an entry with `shared == 0` and that offsets are strictly increasing; both held.

### 5.2 — What `block_restart_interval` costs in space

64 keys, same fixture, interval swept:

| `ri` | `num_restarts` | data block (incl. trailer) | restart array + packed | entry bytes | file size |
|---:|---:|---:|---:|---:|---:|
| 1 | 64 | 1609 | **260** | 1344 | 2638 |
| 2 | 32 | 1353 | 132 | 1216 | 2382 |
| 4 | 16 | 1228 | 68 | 1155 | 2257 |
| 8 | 8 | 1166 | 36 | 1125 | 2195 |
| **16** (default) | 4 | **1135** | 20 | 1110 | 2164 |
| 32 | 2 | 1119 | 12 | 1102 | 2148 |
| 64 | 1 | 1111 | 8 | 1098 | 2140 |
| 128 | 1 | 1111 | 8 | 1098 | 2140 |

- **`ri = 1` is `64 × (3 + 13 + 5) = 1344` entry bytes, exactly.** Every key full, no delta at all.
- **`ri = 64` is `21 + 63 × 17 + 6 = 1098`**, where the `+6` is the six `key09→key10`, `key19→key20`, … transitions that share 3 bytes instead of 4. The model predicts the measurement to the byte in both extremes.
- **The restart array is 16% of the block at `ri = 1`** (260 of 1609) and 1.8% at the default. The array, not the key duplication, is the dominant cost at small intervals for short keys: going `1 → 2` saves 128 bytes of array and only 128 bytes of key.
- `ri = 128` is identical to `ri = 64`: the interval only ever *adds* restart points, so once the block has fewer entries than the interval there is exactly one.

### 5.3 — What `block_restart_interval` costs in time

A faithful transcription of `BinarySeekRestartPointIndex` + `FindKeyAfterBinarySeek` run over the *real block bytes*, for all 64 targets. **The probe counts come from the reimplementation, not from instrumented RocksDB** — but every final key the simulator predicts was checked against the real reader (`SstFileReader::Seek`) and matched on every target tested, including the off-the-end case.

| `ri` | restarts | avg probes | max probes | avg linear `Next()` | max linear | avg total key compares |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 64 | 6.02 | 7 | 0.98 | 1 | 7.00 |
| 2 | 32 | 5.05 | 6 | 1.47 | 2 | **6.52** |
| 4 | 16 | 4.11 | 5 | 2.44 | 4 | 6.55 |
| 8 | 8 | 3.23 | 4 | 4.38 | 8 | 7.61 |
| **16** | 4 | 2.48 | 3 | 8.25 | 16 | 10.73 |
| 32 | 2 | 1.98 | 2 | 16.00 | 32 | 17.98 |
| 64 | 1 | 1.00 | 1 | 31.50 | 63 | 32.50 |

Two traces, both verified against the reader:

```
db_s16 (ri=16, restarts=[0, 277, 555, 832], keys_end=1110)
  Seek(key37): 3 probes [r[1]=key16(<) -> r[2]=key32(<) -> r[3]=key48(>)]  index=2 + 5 linear Next() -> key37
  Seek(key2) : 2 probes [r[1]=key16(<) -> r[2]=key32(>)]                   index=1 + 4 linear Next() -> key20
db_s4  (ri=4, 16 restarts)
  Seek(key37): 4 probes [r[7]=key28(<) -> r[11]=key44(>) -> r[9]=key36(<) -> r[10]=key40(>)] index=9 + 1 Next() -> key37
```

Read the table carefully, because the obvious conclusion from it is wrong. Minimum *comparisons* is at `ri = 2`, and the shipped default of 16 costs 64% more of them. **The default is not chosen to minimise comparisons.** A probe is a random access into the block that decodes a key from scratch and runs the full `InternalKeyComparator`; a linear `Next()` is a sequential read of the adjacent bytes with a `TrimAppend` that reuses the key buffer, in cache lines already fetched. The default trades 6 cheap sequential steps for 1 expensive random one, and buys 30% of the block back in space (1135 vs 1609) and the same fraction of block cache and I/O. The comparison column is the one number that argues for a small interval and the only one that does.

Also note `Seek(key2)`: a target that matches no key still terminates correctly at `key20`, through the `cmp >= 0` exit rather than the `max_offset` exit, after 2 probes and 4 steps.

### 5.4 — Three corruptions, and what 8.9.1 does with each

The restart array is the one part of a block that a reader indexes arithmetically, so it is the right place to ask how much the format trusts itself. Each test rewrites one `fixed32` in the restart array of a copy of `db_s4` **and re-stamps the block checksum** with lesson 02's formula, so the reader gets past CRC verification and reaches the structural code. `VerifyChecksum()` returns OK on all three, confirming the re-stamp.

| Test | Mutation | `VerifyChecksum` | `Seek(key10)` (probes r[2]) | `Seek(key37)` (does not) |
|---|---|---|---|---|
| `c_oob` | `restarts[2]: 144 → 5000` (past the block) | OK | **SIGABRT** | `key37` ✓ |
| `c_equal` | `restarts[2]: 144 → 72` (duplicate of `restarts[1]`) | OK | `key10` ✓ | `key37` ✓ |
| `c_zero` | `restarts[0]: 0 → 7` | OK | `Corruption: bad entry in block` | `key37` ✓ |

**(a) The probe set is real, and this measures it.** The simulator predicts that `Seek(key10)` probes `r[7], r[3], r[1], r[2]` and `Seek(key37)` probes `r[7], r[11], r[9], r[10]`. Corrupting `restarts[2]` out of bounds kills the first and leaves the second returning the correct answer on the same file. `Seek(key63)` also still works. **A broken restart offset is only dangerous to the targets whose binary search happens to land on it** — which is a precise experimental confirmation of a predicted probe set, and incidentally the reason this class of corruption is miserable to diagnose in production.

The abort message names the mechanism exactly:

```
seek: ./table/block_based/block.cc:44: const char* rocksdb::DecodeEntry::operator()(
  const char*, const char*, uint32_t*, uint32_t*, uint32_t*):
  Assertion `limit - p >= 3' failed.
```

In 8.9.1 the three-byte bounds test was an `assert`. At the pin the same test is `if (UNLIKELY(limit - p < 3)) { return nullptr; }` ([`block_util.h#L37-L39`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h#L37-L39)), and `ParseNextKey`/`GetRestartKey` turn the `nullptr` into `CorruptionError()`. **The Ubuntu `librocksdb` is built with assertions live**, which is why this aborts rather than reading out of bounds — a release build of 8.9.1 would have done the latter.

**(b) A duplicate restart offset is accepted and silently costs work.** `BinarySeekRestartPointIndex`'s own comment says *"Assumes restart array does not contain duplicate keys"*. With `restarts[2] == restarts[1] == 72`, that assumption is false, and nothing complains: the search sees `key04` at both index 1 and index 2, settles on `index = 2`, and the linear scan starts at `key04` instead of `key08` — 6 steps instead of 2 for `Seek(key10)`, with the **right answer**. A pure performance corruption, invisible to every check 8.9.1 runs. This is precisely the case the pin's `i > 0 && restart <= previous_restart` test rejects up front ([`block.cc#L1670-L1673`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1670-L1673)).

**(c) The same bytes mean "corrupt" in 8.9.1 and "common prefix" at the pin.** Setting `restarts[0] = 7` makes 8.9.1 report `Corruption: bad entry in block` for targets in the first interval and work normally for everything else. At the pin, a non-zero `restarts[0]` is *the signal* that the block's leading 7 bytes are a stripped common user-key prefix ([`block.cc#L1680-L1686`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1680-L1686), and the header comment at [`data_block_footer.h#L38-L45`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.h#L38-L45)). This is exactly why the feature is gated on `format_version 8` *at the file level*: an old reader must refuse the whole file rather than meet a block whose leading bytes it will mis-parse.

**And `sst_dump --command=scan` reported all 64 keys on every corrupt file.** Forward iteration never indexes the restart array for position — it walks `NextEntryOffset()` — so a scan is blind to this entire class of damage. A full scan is not a check of the restart array.

---

## §6 — What is new at the pin, and handed on

8.9.1 cannot write any of these. Everything here is a **code read** at `3f56cbf4` with no measurement behind it, and it is flagged as such so a later lesson can measure it properly.

### 6.1 — The common user-key prefix (`format_version 8`)

`BlockBuilder` tracks the running common prefix of every user key in the block, cheaply, by exploiting `shared`: a non-restart key shares exactly its first `shared` bytes with its predecessor, so `prefix_len = min(prefix_len, shared, user_key_size)` ([`block_builder.cc#L338-L376`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L338-L376)). Restart entries have `shared` forced to 0, so they are rechecked with a real comparison — once per interval. At `Finish`, `RewriteRestartKeysStrippingPrefix` ([L449-L537](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L449-L537)) rebuilds the buffer with the prefix once at the front and `non_shared - p` on each restart entry, bulk-copying the non-restart entries **verbatim** because their encoded bytes do not depend on the prefix. Gated by `UseCommonPrefixForDataBlock` ([`block_based_table_builder.cc#L168-L188`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L168-L188)): `format_version >= 8`, delta encoding on, no UDT stripping, and the `optimize_key_common_prefix` mode. On the read side it buys more than space — a bytewise block can strip the prefix from the *seek target* once and compare shortened suffixes with no per-probe key materialisation (`StripSeekTargetPrefix` → `BinarySeekSuffix`, [`block.cc#L220-L245`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L220-L245)).

### 6.2 — Separated key/value storage

`separate_key_value_in_data_block` splits one block into a keys section and a values section ([`block_based_table_builder.cc#L1573`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L1573)). Restart entries then carry a fourth varint, `value_offset`; non-restart entries carry none and derive their value position from the previous one (`value_start = value_.data() + value_.size()`, [`block.cc#L748-L762`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L748-L762)). So the *values* are delta-positioned the same way the keys are delta-encoded, with the restart points as the re-synchronisation anchors in both. `kSeparatedKVBit` plus a `fixed32` before the packed footer carry it.

### 6.3 — `is_uniform` and interpolation search — **index blocks only, and this is worth getting right**

`BlockBuilder::ScanForUniformity` ([L580-L616](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L580-L616)) reads every restart key, maps each through `ReadBe64FromKey` (first 8 bytes past the boundary keys' common prefix, big-endian, right-zero-padded, trailer stripped — [`block_util.h#L124-L152`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h#L124-L152)), computes a coefficient of variation, and sets `kUniformKeysBit` if `cv < uniform_cv_threshold_`. `Block::NewIndexIterator` resolves `kAuto` to `kInterpolation` when the bit is set and the comparator is bytewise ([`block.cc#L2021-L2030`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L2021-L2030)).

It would be easy to read that and conclude data blocks pay for a scan nobody uses. **They do not, and checking rather than assuming is the point.** `block_based_table_builder.cc` constructs the data block's builder with `-1.0 /* uniform_cv_threshold */` ([L1574](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L1574)), and `ScanForUniformity`'s first line is `if (uniform_cv_threshold_ < 0 || restarts_.size() < 3) return false;`. A positive threshold reaches only the index-block builders ([`index_builder.h#L236-L253`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h#L236-L253)). So the bit is never set in a data block, and `NewDataIterator` ([`block.cc#L1956-L1993`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1956-L1993)) takes no search-type argument at all: **a data block is always binary-searched, at every `format_version`.** The feature is symmetric — index-only on write, index-only on read.

`InterpolationSeekRestartPointIndex` itself ([L1142-L1425](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1142-L1425)) belongs to item 05, but two of its constants are worth carrying there: `kGuardLen = 8` (windows that small go to binary search) and `kMaxPoorSearches = 8` (eight consecutive iterations that fail to halve the window and it gives up on interpolation for the rest of the seek). It is a search that measures its own model and abandons it.

### 6.4 — Hardening summary, 8.9.1 → pin

| Place | 8.9.1 (measured) | pin (code read) |
|---|---|---|
| `DecodeEntry` 3-byte bounds | `assert(limit - p >= 3)` — aborts in an assert-enabled build, reads OOB in a release one | `if (UNLIKELY(limit - p < 3)) return nullptr;` → `CorruptionError()` |
| restart offsets | **not validated at all** | strictly-increasing + in-range loop in `Block::Block`, before any iterator exists |
| duplicate restart offsets | accepted; degrades scan length silently | rejected (`restart <= previous_restart`) |
| `restarts[0] != 0` | `Corruption: bad entry in block` | the `format_version 8` common-prefix signal |
| restart interval in the file | absent — `b'restart'` not present in the SST | `rocksdb.data.block.restart.interval` table property |

---

## Hands-On

Everything below ran in this container in under two minutes, start to finish, on Ubuntu 24.04. Install first (trap R1):

```bash
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq rocksdb-tools librocksdb-dev
dpkg-query -W rocksdb-tools librocksdb-dev   # expect 8.9.1-2 for both
```

### 1. Build a fixture whose every byte you can predict

```cpp
// mk.cc  -- g++ -O0 -g mk.cc -o mk -lrocksdb
// usage: ./mk <dir> <restart_interval> <nkeys> <format_version>
Options o;
o.create_if_missing = true;
o.compression = kNoCompression;             // trap R3: Snappy makes the block unreadable
o.disable_auto_compactions = true;          // trap R2
BlockBasedTableOptions t;
t.format_version = atoi(argv[4]);           // trap R5: NEVER leave this at the default
t.checksum = kCRC32c;
t.block_restart_interval = atoi(argv[2]);
t.block_size = 1 << 20;                     // force a single data block
t.whole_key_filtering = false;
t.filter_policy.reset();                    // no filter block -> fewer meta blocks to chain past
t.no_block_cache = true;
o.table_factory.reset(NewBlockBasedTableFactory(t));
DB* db; DB::Open(o, argv[1], &db);
for (int i = 0; i < atoi(argv[3]); i++) {
  char k[64], v[64];
  snprintf(k, sizeof k, "key%02d", i);
  snprintf(v, sizeof v, "val%02d", i);
  db->Put(WriteOptions(), k, v);
}
printf("latest_seq=%llu\n", (unsigned long long)db->GetLatestSequenceNumber());  // trap R4
FlushOptions fo; fo.wait = true; db->Flush(fo);
delete db;
```

```bash
./mk db_ri4 4 12 6                 # expect latest_seq=12
sst_dump --file=db_ri4/000009.sst --command=none --show_properties 2>/dev/null \
  | grep -E "compression algo|data block size|# entries|raw key size"
od -A d -t x1z -v -N 250 db_ri4/000009.sst
```

**What to look for.** `SST file compression algo: NoCompression` — if it says Snappy, stop, because every offset below is meaningless. `data block size: 238`; subtract 5 for the trailer to get the payload. `raw key size: 156` = 12 × 13, which tells you the internal keys are uniform. Then in the `od`: offset 0 is `00 0d 05`, and `0d` = 13 = 5 user-key bytes + the 8-byte trailer. **`xxd` is not installed; `od -A d -t x1z -v` is the tool.**

### 2. Decode the block, and prove where it ends

The decoder (`dec.py`, ~60 lines) does three things in order: self-test CRC-32C against `crc32c("123456789") == 0xE3069283` (trap R7 — a wrong table gives a plausible number and no error); verify `Mask(CRC32C(payload ‖ compression_byte)) + (base ^ 0)` against the stored trailer checksum; then walk the entries.

```python
nr = struct.unpack_from("<I", payload, len(payload)-4)[0]
assert nr >> 28 == 0, f"feature bits set in packed footer: 0x{nr:08x}"   # 8.9.1 sets none
rstart = len(payload) - 4 - nr*4
restarts = list(struct.unpack_from(f"<{nr}I", payload, rstart))
i = 0; prev = b""
while i < rstart:
    shared, i = getvarint32(payload, i)
    non_shared, i = getvarint32(payload, i)
    vlen, i = getvarint32(payload, i)
    key = prev[:shared] + payload[i:i+non_shared]; i += non_shared
    val = payload[i:i+vlen]; i += vlen
    prev = key
    packed = struct.unpack("<Q", key[-8:])[0]     # lesson 01's trailer
    print(key[:-8], packed >> 8, packed & 0xFF, val, "RESTART" if ... else "")
```

**What to look for.** The loop must land exactly on `rstart` — if it overshoots or stops short, the payload length is wrong, which means the trailer boundary is wrong. Assert that each restart offset begins an entry with `shared == 0` and that offsets strictly increase: those are the two invariants the pin validates and 8.9.1 does not. Expect `restarts=[0, 72, 144]`, `num_restarts=3`.

### 3. Sweep the restart interval and watch both costs move

```bash
for ri in 1 2 4 8 16 32 64 128; do
  rm -rf db_s$ri; ./mk db_s$ri $ri 64 6 >/dev/null
  db=$(sst_dump --file=db_s$ri/000009.sst --command=none --show_properties 2>/dev/null \
       | awk -F': ' '/data block size/{print $2}')
  echo "ri=$ri data_block=$db file=$(stat -c%s db_s$ri/000009.sst)"
done
```

**What to look for.** `ri=1` must give exactly `64 × 21 = 1344` entry bytes and 260 bytes of restart array + packed footer; `ri=64` must give exactly one restart point. Then check that `ri=128` is byte-identical to `ri=64` — the interval only ever adds restarts. If your entry-byte arithmetic is off by a few, look for a `shared=3` transition like `key09 → key10`.

### 4. Reimplement the binary search and check it against the reader

Transcribe `BinarySeekRestartPointIndex` ([`block.cc#L950-L1022`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L950-L1022)) literally — `left = -1`, `mid = left + (right - left + 1) // 2`, the three-way branch — with the `InternalKeyComparator` from lesson 01 (user key ascending, packed trailer **descending**) and a seek target of `user_key ‖ pack(kMaxSequenceNumber, kValueTypeForSeek)`. Print the probe sequence. Then build the oracle:

```cpp
// seek.cc -- g++ -O0 -g seek.cc -o seek -lrocksdb
SstFileReader r(o); r.Open(argv[1]);
printf("verify_checksum: %s\n", r.VerifyChecksum().ok() ? "OK" : "...");
std::unique_ptr<Iterator> it(r.NewIterator(ReadOptions()));
for (int i = 2; i < argc; i++) {
  it->Seek(argv[i]);
  printf("seek(%s) -> %s\n", argv[i],
         it->Valid() ? it->key().ToString().c_str() : "<end>");
}
```

**What to look for.** Every predicted final key must match the reader, including `Seek("key2")` landing on `key20` and `Seek("key99")` landing on `<end>`. Then notice what the trace shows that the result does not: at `ri=16` the first probe is *always* `r[1]`, at `ri=4` always `r[7]`. `mid` rounding up makes the first probe deterministic, which is what makes the next exercise possible. Note too that the numeric value of `kValueTypeForSeek` is irrelevant here (`0x16` at 8.9.1, `0x18` at the pin, trap R1): with `kMaxSequenceNumber` the trailer comparison decides before the type byte is ever reached.

### 5. Corrupt a restart offset that the search never probes

This is the exercise that makes the mechanism visible rather than merely described.

```python
# re-stamp the checksum so the reader reaches the structural code, not the CRC gate
struct.pack_into("<I", d, rstart + 4*ridx, newval)          # mutate one restart offset
p2 = bytes(d[0:plen])
new = (mask(crc32c(p2 + bytes([d[plen]]))) + mod(base, 0)) & 0xFFFFFFFF
struct.pack_into("<I", d, plen+1, new)                      # block trailer checksum
```

```bash
./seek c_oob/000009.sst key37     # -> key37, correct
./seek c_oob/000009.sst key10     # -> SIGABRT in DecodeEntry
```

**What to look for.** First, `VerifyChecksum()` must say OK — otherwise you are testing the CRC, not the restart array. Then: pick the target whose predicted probe set *includes* the offset you broke and one whose does not, and confirm the file is simultaneously correct and fatal depending only on the key you ask for. Run `sst_dump --command=scan` on the same file and count the rows: all 64 are there, because forward iteration never indexes the restart array. Finally try `restarts[0] = 7` and read the error message with `§6.1` in mind — at `format_version 8` those same bytes are a feature, not a fault.

---

## Where This Breaks Down

- **Delta encoding is defeated by the trailer, by construction.** `shared` is computed over the internal key, and the 8-byte trailer sits at the end and differs on nearly every entry. So the saving is bounded by the user-key common prefix and never reaches the last 8 bytes. `§5.1` shows it concretely: 4 shared bytes out of 13. For short keys with little prefix structure — hashes, UUIDs, reversed IDs — delta encoding saves close to nothing and you are paying the restart array for no benefit. This is the hole `format_version 8`'s common-prefix section and separated KV storage are both aimed at, from opposite directions.
- **The restart interval is one number for every block in the file.** A table whose first half is dense prefixed keys and whose second half is random suffixes gets the same interval for both. `block_restart_interval` is a `BlockBasedTableOptions` field, read once at builder construction ([L1564](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L1564)); nothing adapts it per block, per column family lifetime, or per level. The pin's `is_uniform` bit is the first per-block *decision* of this kind in the format, and it decides the search algorithm, not the layout.
- **Comparisons are not the cost model, and `§5.3`'s best column is a trap.** The comparison-minimising interval is 2; the default is 16. Anyone reading that table as tuning advice will make blocks 42% larger, evict more from the block cache and read more from disk, in exchange for 4 fewer comparisons per seek against a block that is already resident. The table is useful for *understanding the shape* of the tradeoff and useless for setting the knob.
- **A block checksum proves nothing about a block's structure.** All three corrupt fixtures in `§5.4` pass `VerifyChecksum()` and two of them pass a full scan. Checksums catch bit rot in transit and on media; they are silent about a writer that wrote a wrong offset, and `VerifyChecksum` is the only verification most operational tooling runs.
- **8.9.1 trusts the restart array completely and this is measured, not inferred.** No bounds check, no monotonicity check, an `assert` where the pin has a branch. On a release build of 8.9.1 the out-of-bounds probe does not abort — it reads past the block. If you run 8.9.1 or anything near it, the restart array is an unvalidated index into a buffer, and the pin's validation loop is the fix.
- **Forward iteration and seek disagree about what the restart array is for.** `Next()` walks `NextEntryOffset()` and only consults the array to keep `restart_index_` in step; `Seek` indexes it arithmetically. So a corrupt array is invisible to the first and fatal to the second, and the blast radius depends on which restart offsets a particular key's binary search happens to probe. There is no way to tell from a successful scan whether seeks are safe.
- **The 1 MiB `block_size` in these fixtures is not production.** Every measurement here assumes one data block, no block cache, no filter and no compression. Real seek cost is dominated by `block_fetcher.cc` and the cache, which is item 04, not by anything in `§5.3`.

---

## Further Study

- [`table/block_based/block_util.h` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h) — all four decoder functors and `ReadBe64FromKey` in 161 lines. The shortest file in the block layer and the one that defines the format.
- [`table/block_based/data_block_footer.h` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.h) — read the 44-line comment before the struct. The forward-compatibility reasoning about bit 30 and the "no bit at all" design of the common prefix are the clearest statements of RocksDB's format-evolution philosophy in the tree.
- [`table/block_based/block_test.cc` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_test.cc) — 99 KB, unread this run. The place to look for the restart-array and common-prefix invariants as the project itself asserts them.
- [`table/block_based/block.cc#L1142-L1425` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1142-L1425) — `InterpolationSeekRestartPointIndex`, deferred to item 05 but readable now with `§4.4` in hand.

## Next Steps

1. **Item 04 inherits a working checksum oracle.** `§5.4` re-stamps a block checksum by hand and the reader accepts it. Item 04 should start by pointing that at `block_fetcher.cc`'s read / verify / decompress path and asking what a *compressed* block's trailer covers — the compression byte is inside the CRC, so the dictionary (`uncompression_dict_reader.cc`) is outside it. Lesson 02 §5.2 already verified the formula against a metaindex block; this lesson verified it against a data block and a mutated one.
2. **Measure delta encoding's actual yield on realistic keys.** Every number in `§5.2` comes from `keyNN`, which has a 3-4 byte common prefix by construction. Re-run the sweep with UUIDs, with reverse-timestamp keys, and with a shared long prefix, and report the entry-bytes column. That is the measurement that says when `block_restart_interval` is worth touching, and it needs no new tooling.
3. **Settle whether 8.9.1's release build reads out of bounds.** `§5.4(a)` aborts because the Ubuntu library has assertions live. Compiling one translation unit with `-DNDEBUG` against the same library will not change it — the assert is inside `librocksdb`. Establishing the release behaviour needs a source build of `v8.9.1`, which is the first concrete reason this track has had to want one.
4. **Carry `kGuardLen = 8` and `kMaxPoorSearches = 8` into item 05** along with `ReadBe64FromKey`'s right-zero-padding, and open item 05 at `index_builder.h`'s two parallel builders (`index_block_builder_` and `index_block_builder_without_seq_`), not at `two_level_iterator.cc`.
5. **Do not re-derive the entry encoding in item 05.** `DecodeKeyV4` and the missing `value_length` field are already stated in `§1`; item 05's new material is the *value* side (the delta-encoded `BlockHandle` and the fv8 escape), plus the `index_block_restart_interval = 1` default that makes every index entry a restart point.

## Sources

- [`table/block_based/block_builder.cc` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc) — read this run; 618 lines
- [`table/block_based/block.cc` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc) — read this run; 2,059 lines
- [`table/block_based/block.h` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.h) — read this run; 1,203 lines
- [`table/block_based/block_util.h` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h) — read this run; 161 lines
- [`table/block_based/data_block_footer.h` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.h) — read this run; 109 lines
- [`table/block_based/data_block_footer.cc` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.cc) — read this run
- [`table/block_based/block_based_table_builder.cc` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc) — read this run; 4,235 lines
- [`table/block_based/index_builder.h` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h) — read this run; 827 lines
- [`table/table_properties.cc` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/table_properties.cc) — read this run; 861 lines
- [`table/block_based` directory listing @ `3f56cbf4`](https://github.com/facebook/rocksdb/tree/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based) — read this run, for file sizes
- Ubuntu 24.04 `noble/universe`: `rocksdb-tools` 8.9.1-2, `librocksdb-dev` 8.9.1-2 — the measured artefact
- [`tracks/rocksdb-run-playbook.md`](../../../tracks/rocksdb-run-playbook.md) — traps R1-R7, all of which were applied

## Takeaways

- **A data block's entry format is three varints and two byte strings, and the whole design follows from `DecodeEntry`'s three-byte fast path**: put the three small integers adjacent so the common case is three byte loads, an OR and a compare, with no varint decoder call at all.
- **A restart point is `shared == 0`; the restart array is only *where* they are.** The format stores both and the reader reconciles them for free on every self-contained entry during forward iteration — which is also why a scan is completely blind to a corrupt restart array.
- **The restart array is `fixed32`, and that single choice is the entire basis of seek.** Varints would have saved a couple of bytes per restart and made random access into the array impossible.
- **`block_restart_interval` is a space knob that looks like a time knob.** Measured on 64 short keys: the comparison-minimising value is 2, the shipped default is 16, and the default costs 64% more comparisons to buy 30% of the block back. Comparisons are the one column that argues for a small interval, and it is the column that matters least.
- **The format trusts the restart array, and at 8.9.1 it trusts it completely.** No bounds check, no monotonicity check, an `assert` where the pin has a branch. Three corrupt fixtures all pass `VerifyChecksum()`; one is silently slower, one is correct-or-fatal depending on which key you ask for, and one is a `format_version 8` feature wearing a corruption's clothes.
- **Corrupting a restart offset that a given `Seek` never probes leaves that `Seek` correct.** That is a usable experimental technique — it turns a predicted probe set into a measurement — and a warning about how localised this class of corruption is in production.
- **`restarts[0] != 0` went from invariant to signal.** The `format_version 8` common-prefix section needs no footer bit because an existing universal invariant was available to spend, and spending it is why the whole file must be refused by older readers.
- **Check the caller before accusing the callee.** `ScanForUniformity` looks like a cost every block pays for a feature only index blocks use; `block_based_table_builder.cc` passes `-1.0` for data blocks and the function returns on its first line. One grep is the difference between a finding and a wrong claim.
