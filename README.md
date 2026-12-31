# bloodstack-sync

A local-first sync engine in **pure Blood Lang**, part of Bloodstack.
Each replica holds a key/value register set, an append-only operation
log, a vector clock, a Lamport clock, and an offline outbox. Local
writes apply immediately and queue for delivery; remote operations
merge deterministically, so replicas that have seen the same operations
converge on the same state in any arrival order.

No FFI and no dependencies. The package owns no socket: sync batches
are JSON documents the caller moves over whatever transport it prefers,
and replica state exports as one JSON document the caller can store
wherever it prefers.

## Install

Vendor the package and add it as a path dependency in `package.blood`:

```text
deps: [{ name: "bloodstack_sync", path: "../bloodstack-sync" }]
```

Requires Blood toolchain 0.0.28.

## Quick start

```blood
namespace app

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    let phone = bloodstack_sync.Replica.new("phone")
    let laptop = bloodstack_sync.Replica.new("laptop")

    let _ = phone.put("title", "Trip notes")
    let _ = bloodstack_sync.exchange(mut phone, mut laptop)

    // Offline edits still apply locally and wait in the outbox.
    phone.set_online(false)
    let _ = phone.put("packing", "passport, charger")
    std.sys.Stdio.write_out("pending=${phone.pending_count()}\n")?

    phone.set_online(true)
    let stats = bloodstack_sync.exchange(mut phone, mut laptop)
    std.sys.Stdio.write_out("applied=${stats.applied} packing=${laptop.get("packing") ?? ""}\n")?
}
```

Node ids must be unique across replicas that exchange operations, and
use only letters, digits, `-` and `_` (`is_valid_node_id` checks the
shape). Values are plain strings — encode structured data however the
application prefers.

## How merging works

Every write is an operation: `id` (`"node:seq"`), per-node `seq`,
`lamport` stamp, `kind` (`Put`/`Delete`), `key`, `value`, the writer's
vector-clock snapshot, and a caller-supplied `wall_ms` that ordering
never depends on.

- **Last-writer-wins.** The higher `(lamport, node, seq)` stamp wins a
  key. The order is total, so every replica picks the same winner.
- **Tombstones.** A delete keeps its stamp as a tombstone entry, so an
  older put arriving late stays stale instead of reviving the key. A
  newer put after the delete revives it normally.
- **Idempotent apply.** Re-applying an operation already in the log is
  a `Duplicate` and changes nothing, so transports may redeliver.
- **Conflict detection.** When an incoming operation and the current
  entry were written concurrently (neither vector clock dominates the
  other) and they disagree, the merge still applies the LWW winner but
  records a `Conflict` with both values and the winning node, for the
  application to surface or reconcile. A sequential overwrite — the
  writer had already seen the previous value — is not a conflict.
- **Delta sync.** A replica's vector clock is its *contiguous
  frontier*: counter `n` for a node means operations `1..n` from that
  node are all in the log. An operation arriving ahead of a gap
  (seq 5 before seq 3) joins the log and the seen ranges but does not
  advance the frontier past the gap, so `ops_since(peer_clock)` /
  `make_delta_batch` still offer the missing operations and the gap
  heals on the next round. `seen_ranges()` /
  `ops_since_ranges(peer_ranges)` / `make_delta_batch_ranges` describe
  holdings exactly, including operations ahead of a gap, for a delta
  with no resends. `exchange` uses ranges.
- **Validation.** Every operation passes the same checks on every
  entry path (`apply`, `apply_batch`, wire decode, state import, local
  writes): node-id shape, `id` matching `node:seq`, seq/lamport within
  bounds, lamport at least seq, key/value size limits, delete carrying
  an empty value, and a clock snapshot containing exactly `node=seq`
  with no count above lamport. `apply` additionally bounds lamport
  drift and seq gap relative to the receiving replica, so one crafted
  operation cannot claim another node's frontier, win every key
  forever, or exhaust the local seq/lamport counters. An operation's
  clock snapshot and a batch's header clock are never merged into the
  local frontier — only operations actually held advance it. Invalid
  operations are `Rejected` with no state change; drift/gap rejections
  succeed on redelivery after the replica catches up. `validate_op(op)`
  and `apply_checked(op)` expose the checks and the rejection reason;
  `Replica.try_new` / `try_put` / `try_delete` are the explicit-error
  local constructors/writes (legacy `put`/`delete` return a rejected
  sentinel with seq 0 and change nothing on invalid input).

`apply` returns an `ApplyOutcome`: `Applied`, `Duplicate`, `Stale`,
`ConflictWon` (concurrent, incoming won), `ConflictLost`
(concurrent, existing entry kept), or `Rejected` (failed validation,
nothing changed). `apply_batch` and `exchange` summarize a round as
`SyncStats { applied, duplicates, stale, conflicts, rejected }`.

## Offline outbox

Local operations enter the outbox at write time and leave it when the
caller confirms delivery:

- `pending_count()` / `pending_ops()` inspect the queue.
- `take_outbox()` drains it for delivery — but returns nothing while
  the replica is offline (`set_online(false)`), holding the queue
  until reconnect. `requeue_outbox(ops)` puts operations back after a
  failed send, without duplicating any already queued.
- `make_batch()` snapshots the queue without draining it;
  `ack_outbox(ids)` removes delivered operations by id.
- `exchange(mut a, mut b)` runs one bidirectional round between two
  replicas in the same process and acks delivered operations on both
  sides. While either side is offline it moves nothing.

## Wire protocol

`encode_batch` / `decode_batch` convert a `Batch` to and from one JSON
document; `encode_op` / `decode_op` do the same for a single operation:

```json
{"v":1,"from":"phone","clock":"laptop=1,phone=3","ops":[
  {"id":"phone:2","node":"phone","seq":2,"lamport":2,"kind":"put",
   "key":"title","value":"Trip notes (phone)",
   "clock":"laptop=1,phone=2","wall_ms":0}
]}
```

Vector clocks encode canonically as sorted `node=count` pairs joined
by commas (`""` when empty) via `VectorClock.encode` / `decode`.
Decoding runs the same `validate_op` checks as `apply` (plus version
and operation kind) and returns `Err` with a reason instead of
guessing, so wire and in-process delivery accept exactly the same
operations.

A network sync round is: ask the peer for its clock, send
`encode_batch(make_delta_batch(peer_clock))`, decode and `apply_batch`
whatever comes back, then `ack_outbox` the delivered ids.

## Persistence

`export_state()` serializes the full replica — operation log, outbox
membership, recorded conflicts, clocks, online flag — as one JSON
document; `Replica.import_state(text)` rebuilds the replica by
replaying the log through the same validation as live delivery, with
sequence numbers continuing without reusing operation ids. Stored
seq/lamport are checked against the replayed log within the same
drift/gap bounds, the stored clock is syntax-checked and then ignored
(the frontier is derived from held operations), duplicate outbox ids
dedupe, and unknown outbox ids are an error — a crafted state file
cannot poison the frontier or exhaust the counters. `save(path)` /
`Replica.load(path)` are thin file wrappers around that pair. Entries
are always derived from the log, so the log is the single source of
truth.

## API

| Call | Meaning |
|---|---|
| `Replica.try_new(node)` / `Replica.new(node)` | Create a replica (try_new rejects an invalid node id); starts online. |
| `r.try_put(key, value)` / `r.put(key, value)` (+ `_at` variants) | Local write; try_ returns `Result<Op, str>`, legacy returns the `Op` or a rejected seq-0 sentinel. |
| `r.try_delete(key)` / `r.delete(key)` (+ `_at` variants) | Local delete, leaving a tombstone; same error/sentinel split as put. |
| `r.get(key)` / `r.contains(key)` / `r.entry(key)` | Live value, presence, raw entry (tombstones included). |
| `r.keys()` / `r.entries_sorted()` | Sorted live keys / all entries including tombstones. |
| `r.live_count()` / `r.tombstone_count()` | Register-set size inspection. |
| `r.log_len()` / `r.log_ops()` / `r.has_op(id)` | Operation-log inspection. |
| `r.ops_since(peer_clock)` | Logged operations past the peer's frontier (heals gaps; may resend held ops). |
| `r.seen_ranges()` / `r.ops_since_ranges(peer_ranges)` | Exact held seq ranges / exact delta for a peer. |
| `r.frontier(node)` | Contiguous frontier counter for one node. |
| `r.set_online(bool)` / `r.is_online()` | Connectivity flag gating the outbox and `exchange`. |
| `r.pending_count()` / `r.pending_ops()` | Offline outbox inspection. |
| `r.take_outbox()` / `r.requeue_outbox(ops)` / `r.ack_outbox(ids)` | Drain, restore after a failed send, acknowledge delivery. |
| `r.apply(op)` / `r.apply_checked(op)` / `r.apply_batch(batch)` | Merge remote operations with validation; outcome / outcome-or-reason / stats. |
| `validate_op(op)` | Stateless operation validation shared by every entry path. |
| `exchange(mut a, mut b)` | One bidirectional in-process sync round. |
| `r.make_batch()` / `r.make_delta_batch(peer_clock)` / `r.make_delta_batch_ranges(peer_ranges)` | Outbox batch / frontier delta / exact ranges delta. |
| `encode_batch` / `decode_batch` / `encode_op` / `decode_op` | JSON wire format. |
| `r.conflicts()` / `r.conflict_count()` / `r.clear_conflicts()` | Recorded concurrent divergences. |
| `r.clock()` / `r.lamport_now()` / `r.node_id()` | Clock snapshots and identity. |
| `r.export_state()` / `Replica.import_state(text)` | Full-state JSON round trip. |
| `r.save(path)` / `Replica.load(path)` | State file wrappers. |
| `r.compact_tombstones(before_lamport)` | Drop old tombstones; see limits. |
| `VectorClock.new/tick/merge/compare/dominates/is_concurrent/encode/decode` | Vector clock operations. `compare` yields `Equal`/`Before`/`After`/`Concurrent`. |
| `Lamport.new/tick/observe/now` | Lamport clock operations. |
| `is_valid_node_id(node)` | Node-id shape check. |
| `max_op_seq()` / `max_lamport()` / `max_key_bytes()` / `max_value_bytes()` / `max_lamport_drift()` / `max_seq_gap()` | Validation bounds. |

## Example

```bash
cd examples && blood run
```

Two replicas sync, one goes offline and edits the same key the other
edits, then they reconnect and converge with the conflict recorded:

```text
synced title=Trip notes
offline pending=2 laptop title=Trip notes (laptop)
exchange applied=2 conflicts=2
phone title=Trip notes (phone) packing=passport, charger
laptop title=Trip notes (phone) packing=passport, charger
phone pending=0 clock=laptop=1,phone=3
wire bytes=614
```

## Tests

```bash
blood test
```

39 tests cover both clocks, the operation log, offline queue behavior,
LWW ordering in both arrival orders, tombstones, conflict detection
(put/put and delete/put), delta batches, frontier-gap healing (gap
arrival, stepwise frontier, permuted delivery, dropped-operation
healing, exchange without resends), crafted-operation rejection with
unchanged state (clock/lamport/seq poisoning, forked duplicate id,
oversized key/value, delete-with-value), drift/gap redelivery after
catch-up, local-write validation, batch-header validation, wire and
state-import rejection, clock ceiling saturation, JSON round trips,
state export/import, file save/load, tombstone compaction, and
three-replica convergence.

## Limits

- One register per key with whole-value LWW. There is no per-field or
  text merging: concurrent edits to the same key keep one whole value
  and record the other as a conflict. Richer CRDT types are future
  work, not part of this package yet.
- The operation log grows without bound. `compact_tombstones` drops
  tombstone entries, but the log itself is retained for delta sync and
  duplicate detection; long-lived replicas need a snapshot/pruning
  policy from the caller. Dropping a tombstone before every peer has
  synced past it lets a late older put revive the key.
- No transport, authentication, or encryption: batches are plain JSON
  and any peer that can deliver a batch can write well-formed
  operations. Validation bounds the damage a crafted operation can do
  to clocks and counters, but it is not authentication. Sign or
  encrypt at the transport layer if the deployment needs it.
- Drift/gap bounds mean a peer more than `max_lamport_drift()` /
  `max_seq_gap()` (about one million) operations ahead must be caught
  up to in stages: far-ahead operations are rejected until redelivered
  within bounds, which delta sync does automatically.
- Node ids must stay unique and stable per replica. Two live replicas
  sharing a node id will mint colliding operation ids.
- One `Replica` value is single-owner state; concurrent access from
  multiple processes to the same state file is not coordinated.
- Conflict history is recorded per merge direction, so the same
  divergence can appear once on each replica that merges it.

## License

MIT. See [LICENSE](LICENSE).
