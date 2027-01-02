# bloodstack-sync

A local-first sync engine in **pure Blood Lang**, part of Bloodstack.
Each replica holds a key/value register set, an append-only operation
log, a vector clock, a Lamport clock, and an offline outbox. Local
writes apply immediately and queue for delivery; remote operations
merge deterministically, so replicas that have seen the same operations
converge on the same state in any arrival order.

No FFI and no dependencies. The package owns no socket: sync batches
are JSON documents the caller moves over whatever transport it prefers
— unsigned, Ed25519-signed, or sealed (encrypted and signed, see
below) — and replica state exports as one JSON document the caller
can store wherever it prefers.

## Install

No release tag exists yet for this package (local development version 0.1.2), so there is no pinned `blood pkg add github:…@vX.Y.Z` install to copy today. Clone the repository next to your project and vendor it as a path dependency in `package.blood`:

```blood
Dep { name: "bloodstack_sync", source: .Path { path: "../bloodstack-sync" }, caps: [] }
```

Requires Blood toolchain 0.0.29.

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
shape). Ids shaped `${base}-e${digits}` are reserved for epoch
incarnations (`is_reserved_epoch_id`): a fresh replica cannot claim
one as its base identity, because it would collide with `base`'s
rotated clone. Values are plain strings — encode structured data however the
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
- **Conflict detection.** Concurrent divergent writes (neither vector
  clock dominates the other) are detected against the causal frontier
  of maximal operations per key — not just the current entry, so a
  concurrent write that already lost to a third write is still
  recorded. The merge applies the LWW winner and records a `Conflict`
  with a canonical pair identity (`id` is a SHA-256 digest over the key
  and both operation ids in sorted order), both operations in full
  (id, seq, lamport, clock, value), and the winner. The same divergence
  detected from either merge direction deduplicates to one record, and
  the open-conflict set is the same in every arrival order: a later
  write that saw both sides marks the pair `resolved` with
  `resolved_by` naming it. `open_conflicts()` lists unresolved pairs;
  `resolve_conflict(id, .Some(value))` (or `.None` to delete) writes a
  resolution operation that dominates both sides and propagates the
  resolution to peers. Resolving an already-resolved conflict is an
  error, so a stale resolution cannot clobber newer writes;
  concurrent resolutions on two replicas converge by LWW and surface
  as a fresh open conflict between the resolutions. A sequential overwrite — the writer had already
  seen the previous value — is not a conflict, and neither are
  concurrent identical writes or delete/delete.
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
  with every other node's count strictly below lamport (an honest
  observer ticks past what it claims), and the clock string must be in
  canonical form (sorted, no zero-padding), so one semantic operation
  has exactly one encoding and honest redelivery is always
  `Duplicate`, never a fork. `apply` additionally bounds lamport
  drift and seq gap relative to the receiving replica, so one crafted
  operation cannot claim another node's frontier, win every key
  forever, or exhaust the local seq/lamport counters. An operation
  authored under the receiving replica's own effective id ahead
  of a gap is adopted within a bounded window
  (`max_own_seq_gap()`, 16384 missing predecessors past the
  frontier): a restored clone receiving its own seq 5 first
  continues minting at seq 6 while the frontier stays at 0, but
  adopting a claimed own-id seq at the full gap bound would let
  one crafted operation jump the local counter past every fresh
  peer's gap bound and brick local writes, so a larger jump is
  rejected retryably and applies once its predecessors arrive
  (delta sync offers them). The window is frontier-anchored, so
  repeated crafted own-id operations cannot ratchet the counter
  past it.
  An operation's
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
`apply_batch` is partial-progress (valid operations apply, invalid
ones are counted rejected) and measures the lamport-drift bound
from the batch-start lamport, so stamps climbing by the drift bound
per operation cannot ratchet the local clock in one delivery;
far-ahead operations are rejected retryably for a later delta
round. `apply_batch_atomic(batch)` / `apply_signed_batch_atomic`
are the all-or-nothing forms: any rejection rolls the whole batch
back (fork evidence recorded during the attempt is retained). A
concurrent divergent operation against a compacted tombstone
summary is `ConflictWon`/`ConflictLost`, exactly as against a live
tombstone, so compaction timing cannot change the conflict set;
`conflicts()` / `open_conflicts()` are sorted by canonical pair id.

## Offline outbox

Local operations enter the outbox at write time and leave it when the
caller confirms delivery:

- `pending_count()` / `pending_ops()` inspect the queue.
- `take_outbox()` drains it for delivery — but returns nothing while
  the replica is offline (`set_online(false)`), holding the queue
  until reconnect. `requeue_outbox(ops)` puts operations back after a
  failed send, without duplicating any already queued; only this
  replica's own held operations requeue — a foreign, unheld, or
  fork-variant operation is refused instead of wedging `pending`
  (exchange acks only own delivered operations).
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
operations. `decode_batch` is strict — one invalid operation
rejects the whole document, which is what signed batches need.
For unsigned delivery, `decode_batch_partial(text)` returns a
`PartialBatch { batch, rejected }`: header/version/sender/clock
and size bounds still fail closed whole, but an individually
invalid operation is counted and skipped, so one poison operation
cannot head-of-line block the valid operations around it; apply
the result with `apply_batch`.

A network sync round is: ask the peer for its clock, send
`encode_batch(make_delta_batch(peer_clock))`, decode and `apply_batch`
whatever comes back, then `ack_outbox` the delivered ids. Batches are
bounded at `max_batch_ops()` (16384) operations and
`max_batch_bytes()` (8 MiB encoded) — receivers reject oversized
batches whole — so large deltas go through
`make_delta_batches` / `make_delta_batches_ranges` /
`make_batches` (outbox), which chunk by count and by estimated
encoded size. A peer-supplied seen-range list past
`max_seen_ranges()` (65536) or a hand-built peer clock past
`max_clock_entries()` is refused (empty delta /
`can_serve_delta` false) instead of forcing unbounded work.

## Garbage collection

Tombstone and log GC is causal-stability based. Declare the closed
membership with `declare_members([effective ids])`, and record each
member's ack frontier with `record_ack(node, clock)` — acks merge
monotonically and are recorded automatically by `exchange` (in-process)
and `apply_signed_batch` (verified signer); an unsigned batch header
clock is never an ack. `stable_frontier()` is the element-wise minimum
of all member acks: an operation it dominates has been seen by every
member.

- `compact_stable()` drops tombstones dominated by the stable frontier,
  retaining a stamp summary per key unconditionally. Summary
  pruning is the separate explicit `prune_gc_summaries()`: it
  folds the stable frontier and each pruned stamp's causal clock
  into a retained GC frontier watermark (`gc_frontier()`) plus a
  lamport floor (`gc_lamport_floor()`), persisted in the v5 state
  payload, and live `apply` thereafter fails closed on any new
  operation whose clock does not dominate the watermark or whose
  lamport is at or below the floor. A Byzantine member (or
  outsider) minting a stale-stamped put under a fresh operation
  id therefore cannot resurrect the key, with or without the
  membership guard; only a write causally following the pruned
  delete lands. The cost is frontier semantics: pre-stability
  operations never held here are rejected permanently, and a
  member joining after the prune must sync or bootstrap past the
  watermark before its writes land. The explicit prune still
  requires per-member proof — a held operation
  from each other member whose clock dominates the delete at a
  greater lamport, with all that member's earlier operations
  already received here — never acks alone. A member that has
  not acked blocks the tombstone drop (measured no-op);
  undeclared membership is an error. Recording an ack for the
  local effective id is refused (self stability is the local
  frontier by definition), and acks are refused before
  membership is declared, so a pre-membership ack cannot become
  GC-trusted by declaring the node later.
- `compact_tombstones(before_lamport)` is the legacy threshold form; it
  retains the same stamp summary, so compacting early can no longer
  resurrect a key — a late older put loses to the summary and is
  `Stale`. Summaries persist in the state export.
- `prune_log_stable()` removes log operations dominated by the stable
  frontier (every member already holds them), retaining per-key winner
  operations, outbox operations, and the lamport-maximum operation, plus
  a content digest per pruned id so redelivery is `Duplicate` and a
  forked redelivery is rejected. Frontier and seen ranges are unchanged.
  A peer that does not hold pruned operations (new/non-member) must
  bootstrap from `export_state()`; `can_serve_delta(peer_ranges)` checks.

Closed membership can be enforced in code instead of promised by
the caller: `declare_members_closed(ids)` (or
`set_membership_guard(true)` after declaring) makes live `apply`
reject operations authored outside the declared set, so a stale
non-member put after summary pruning is `Rejected`, never a
resurrection. `prune_gc_summaries_guarded()` refuses to prune
unless that guard is on; prefer it over the legacy opt-in
`prune_gc_summaries()`. The guard is an author allowlist, not
authentication — pair it with signed batches, or a non-member can
claim a member's node id on the unsigned path — and a Byzantine
member can still write (that is what membership means).
`membership_epoch()` counts membership generations: it increments
only when the declared set actually changes, and the epoch, guard
flag, and dropped-conflict count persist in the state payload.
Disabling the guard (`set_membership_guard(false)`) is explicit;
it no longer re-opens resurrection for pruned summaries, because
the GC frontier watermark keeps rejecting stale operations.

Retiring a member (re-declaring without it) is how a permanently
offline replica stops blocking GC; only retire a member that will never
send again, because summary/log pruning assumes no sender outside
the declared set. If a removed member later rejoins missing pruned
operations, `exchange` counts the unservable pruned operations as
rejected instead of silently reporting convergence; that peer must
bootstrap from `export_state()`.

## Per-field document merge

A document is a set of independent per-field registers, not one
whole-value register: `try_put_field(doc, field, value)` /
`try_delete_field(doc, field)` / `get_field(doc, field)` /
`document_fields(doc)` / `document_names()`. Concurrent edits to
different fields of the same document both survive the merge with no
conflict; only concurrent edits to the same field resolve by LWW and
record a conflict, resolvable with `resolve_conflict` as usual. Each
field is an ordinary operation under a canonical reserved key
(`bloodstack-sync/field/v1/<doc len>:<doc>/<field len>:<field>`,
`field_key` / `parse_field_key`), so field writes inherit validation,
tombstones, GC summaries, delta sync, signing/sealing, and state
export/import unchanged. Plain `put`/`delete` reject the reserved
prefix, and `validate_op` rejects any non-canonical reserved key on
every entry path, so application keys cannot collide with field
registers. Document and field text may contain slashes, colons, and
unicode; the encoded key must fit `max_key_bytes()`.

`try_delete_document(doc)` writes one marker tombstone: fields at or
below the marker stamp are hidden on every replica (a compacted
marker's retained GC summary counts too), a concurrent field write
wins or loses against the delete by the same total stamp order, and a
field written after seeing the delete revives only that field. Inside
one field value, merging is still whole-value LWW — there is no text
or sequence CRDT.

## Signing and epochs

Batches can be authenticated with Ed25519 (standard library crypto):
`signing_public_key(seed)` derives the hex public key from a 32-byte
seed the caller holds; `encode_signed_batch(batch, seed)` emits an
envelope naming the signer, public key, and signature over the exact
batch JSON; `decode_signed_batch(text, trusted)` verifies the signer is
trusted (duplicate trusted entries for one signer are rejected), the
key matches, the signature verifies, the batch sender equals the
signer, and every operation is authored by the signer — a signed
batch attests authorship, so relayed third-party operations go
unsigned or with per-operation signatures. `apply_signed_batch`
additionally records the verified header clock as the signer's ack,
only when the batch applied with no rejections; replaying an old
signed batch is idempotent (duplicates, monotonic ack) and cannot
resurrect a key deleted since. `sign_op` / `verify_op_signature` do
the same for single operations, `verify_op_signature_for(op, trusted,
sig)` binds the key to the operation's author, and
`export_state_signed` / `import_state_signed` for state documents
(including recorded acks/membership). Signing proves authorship; it
does not encrypt. Plain signed import does not check freshness: a
replayed older signed state is a rollback. Use
`import_state_signed_fresh(text, pub, expected_node, known_frontier)`
to bind the state to its node and require its frontier to dominate
the known frontier, rejecting stale/rolled-back states. Frontier
dominance cannot see operations held ahead of a frontier gap, so
when replacing a live replica prefer
`import_state_signed_fresh_seen(text, pub, expected_node,
expected_effective, known_frontier, known_seen_ranges,
known_lamport)`, which also binds the effective id, lamport, and
exact seen ranges. An empty signed batch is a pure ack
attestation; like any ack it never prunes a GC summary without a
held proof operation.

Signed-by-default helpers are the recommended network path:
`make_signed_batches(seed)` / `make_signed_delta_batches(clock,
seed)` / `make_signed_delta_batches_ranges(ranges, seed)` on the
sender and `apply_signed_batches_atomic(docs, trusted)` /
`apply_signed_op(op, sig, trusted)` on the receiver. A signed
delta containing relayed third-party operations errors and emits
nothing (relay those with per-operation signatures); an unsigned
document fed to the signed receiver, or an operation claiming a
member's id but signed with another seed, fails closed with no
state change. The unsigned `apply` / `apply_batch` /
`encode_batch` paths remain for in-process or
transport-authenticated use and are unauthenticated by design.

Sealed envelopes add confidentiality on top of signing, still with no
socket: `encryption_public_key(secret)` publishes a recipient's
X25519 key, `encode_sealed_batch(batch, seed, recipient, enc_key,
ephemeral_secret, nonce)` encrypts the exact signed-batch JSON with
an ephemeral X25519 agreement + HKDF-SHA256 + ChaCha20-Poly1305 and
signs the header and ciphertext with Ed25519 (encrypt-then-sign), and
`decode_sealed_batch` / `apply_sealed_batch(_atomic)` verify size,
version, algorithm, sender/recipient identity, a unique trusted
sender key, canonical hex, the outer signature, the shared secret,
and the AEAD tag — then the full inner signed-batch check — failing
closed with no state change on any tamper. Sender helpers
`make_sealed_batches` / `make_sealed_delta_batches_ranges` chunk like
the signed forms and refuse a repeated ephemeral/nonce pair inside
one call. The caller must supply fresh CSPRNG ephemeral secret and
nonce per envelope and keep the recipient secret and signing seed in
its own custody; a replayed envelope is idempotent at the operation
layer but carries no freshness proof. The caller still moves the
resulting JSON document over its own transport — the envelope is the
encryption, not a socket.

A replica restored or cloned to run as a second live incarnation must
rotate before writing: seq restarts under a fresh effective id while
lamport, log, entries, and frontier are retained, so the clone cannot
mint colliding operation ids. Deterministic `rotate_epoch()`
(`node-e2`, `node-e3`, …, skipping ids already in history or
declared as members/ack sources) lands two
clones of the same snapshot on the same epoch; when more than one
copy of a snapshot may live, use
`rotate_epoch_with_entropy(entropy)` (at least 16 independent
cryptographic bytes per clone), which mints
`node-e<epoch>-<24 hex>` and persists in state export/import. The same applies after `load` recovers
the `.bak` generation or an old signed state is imported: that is a
rollback, so rotate before writing if the newer state may have sent
operations. `effective_id()` names the current minting identity;
membership, acks, and trusted keys use effective ids.

Fork equivocation — one operation id presented with two contents —
is rejected on every path and recorded as `ForkEvidence`
(`forks()` / `fork_count()`, with `op_digest_of(id)` for comparing
holdings without moving operations). `exchange` compares overlapping
holdings explicitly, because seen ranges alone cannot see a fork
(both sides claim the same seq), counts forked ids as rejected, and
never acks a rejected operation out of the sender's outbox.
Recording fork evidence quarantines the forked author
(`is_quarantined(node)` / `quarantined_authors()`): live `apply`
rejects new operations from that author, so neither side of the
fork can keep extending into other replicas. Local minting is not
blocked — one crafted variant must not brick the victim — but
peers quarantine the author until healed. `heal_fork(winning_op)`
installs an operator-authenticated winner deterministically:
every replica given the same winning operation converges to the
same log, entries, frontier, and conflict records for the healed
id, whichever side it held, and quarantine lifts for that id.
The library never picks a winner by digest order (an
attacker-supplied variant could win that flip). Heal fails
closed with no state change when the winner matches neither
evidenced digest, the forked id was pruned from the log, a GC
summary derives from the losing delete, or replacement would
roll back lamport; those cases bootstrap from a healed peer's
state export. Evidence persists in state export/import (held
digest verified on import; healed ids persist in v5 and must
name evidenced forks).

## Persistence

`export_state()` serializes the full replica — operation log, outbox
membership, conflicts with identity, membership/acks, GC stamp
summaries, pruned ranges/digests, epoch/incarnation, fork evidence,
clocks, online flag, membership epoch/guard, dropped-conflict
count, GC frontier watermark and lamport floor, healed fork
ids — as a v2
JSON envelope with a v5 payload (v4/v3/v2/v1 payloads still
import, guard off, epoch 0, empty watermark; older
binaries reject v5 payloads instead of dropping the new fields) `{"v":2,"checksum":<sha256 hex>,"state":<payload>}` where
the checksum covers the exact payload bytes. `Replica.import_state(text)`
verifies the checksum before parsing, replays the log through the same
validation as live delivery, and checks stored seq/lamport/frontier
against the replayed log plus pruned ranges — a corrupted or crafted
state cannot poison the frontier, exhaust the counters, resurrect a
compacted tombstone, or smuggle in an operation `apply` would reject.
Legacy v1 state documents still import through `import_state`
(conflicts get synthesized identity) for explicit migration;
`Replica.import_state_strict(text)` accepts only the checksummed
envelope. GC stamp summaries in a state document must name a
delete the document actually holds (log or pruned digest) and
cannot be ahead of the state lamport. Sequence numbers continue
without reusing operation ids.

A single state document is capped at `max_state_bytes()` (64 MiB)
on import, so a larger state — which `export_state()` emits
happily — moves chunked: `export_state_chunked()` /
`export_state_chunks(chunk_bytes)` split the exact export text
into bounded JSON chunk documents (default 1 MiB of data each,
at most `max_state_chunks()` chunks, reassembled at most
`max_chunked_state_bytes()`, 512 MiB), and
`Replica.import_state_chunks(docs)` reassembles them in any order,
checking every bound, the per-chunk and whole-state SHA-256, and
manifest agreement before the strict envelope import runs.
Missing, duplicate, tampered, or mixed-manifest chunk sets fail
closed. Unsigned chunks prove integrity, not authorship;
`export_state_chunked_signed(seed)` /
`Replica.import_state_chunks_signed_fresh(docs, pub, node,
frontier)` sign the manifest, bind it to the signer's effective
id, and reject rollback — and the unsigned import refuses signed
chunks rather than ignoring their signature. Reassembly holds
several copies of the document in memory, so the 512 MiB cap is
an allocation bound, not a memory guarantee; prune the log
before bootstrapping very large states.

`save(path)` writes atomically (`write_atomic`: temp file plus rename,
so a crash leaves the old or the new state, never a torn file) and keeps
the previous generation at `<path>.bak` — only when that previous
main file is checksum-valid, so a corrupt main never overwrites the
last recoverable backup. `Replica.load(path)` accepts only the
checksummed envelope format (a substituted legacy v1 document does
not load) and falls back to the backup generation when the main
file is corrupt; because recovery rolls seq back, `load` then
rotates the epoch automatically so no operation id is reused.
`load_with_recovery(path)` reports whether recovery happened and
leaves the rotate-versus-heal-by-sync choice to the caller.
Entries are always derived from the log, so the log is the single source
of truth.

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
| `r.apply(op)` / `r.apply_checked(op)` / `r.apply_batch(batch)` / `r.apply_batch_atomic(batch)` | Merge remote operations with validation; outcome / outcome-or-reason / stats; atomic form is all-or-nothing. |
| `validate_op(op)` | Stateless operation validation shared by every entry path. |
| `exchange(mut a, mut b)` | One bidirectional in-process sync round. |
| `r.make_batch()` / `r.make_delta_batch(peer_clock)` / `r.make_delta_batch_ranges(peer_ranges)` | Outbox batch / frontier delta / exact ranges delta. |
| `r.make_delta_batches(peer_clock)` / `r.make_delta_batches_ranges(peer_ranges)` / `r.make_batches()` | Deltas/outbox chunked to `max_batch_ops()` and `max_batch_bytes()`. |
| `encode_batch` / `decode_batch` / `encode_op` / `decode_op` | JSON wire format. |
| `signing_public_key(seed)` / `encode_signed_batch(batch, seed)` / `decode_signed_batch(text, trusted)` | Ed25519 signed batches against a trusted-key list. |
| `r.apply_signed_batch(text, trusted)` / `r.apply_signed_batch_atomic(text, trusted)` | Verify + apply a signed batch; records the signer's ack; atomic form rolls back on any rejection. |
| `r.make_signed_batches(seed)` / `r.make_signed_delta_batches(clock, seed)` / `r.make_signed_delta_batches_ranges(ranges, seed)` | Signed-by-default sender helpers; foreign-authored delta operations error, nothing emitted. |
| `r.apply_signed_batches(docs, trusted)` / `r.apply_signed_batches_atomic(docs, trusted)` / `r.apply_signed_op(op, sig, trusted)` | Signed-by-default receiver helpers; atomic form rolls the whole sequence back. |
| `sign_op(op, seed)` / `verify_op_signature(op, pub, sig)` / `verify_op_signature_for(op, trusted, sig)` | Single-operation signatures; `_for` binds the trusted key to the author. |
| `r.try_put_field(doc, field, value)` / `r.try_delete_field(doc, field)` / `r.try_delete_document(doc)` | Per-field document writes; different fields merge without loss, same field LWW + conflict. |
| `r.get_field(doc, field)` / `r.field_entry(doc, field)` / `r.document_fields(doc)` / `r.document_names()` | Live field value, raw register, sorted live fields, documents with live fields. |
| `field_key(doc, field)` / `parse_field_key(key)` / `is_field_key(key)` / `is_reserved_field_key(key)` | Canonical reserved field-key encoding and parsing. |
| `encryption_public_key(secret)` / `encode_sealed_batch(batch, seed, recipient, enc_key, ephemeral, nonce)` / `decode_sealed_batch(text, recipient, secret, trusted)` | X25519 + HKDF + ChaCha20-Poly1305 + Ed25519 sealed envelope over the signed batch. |
| `r.make_sealed_batches(seed, recipient, enc_key, ephemerals, nonces)` / `r.make_sealed_delta_batches_ranges(ranges, seed, recipient, enc_key, ephemerals, nonces)` | Sealed sender helpers; one fresh ephemeral/nonce per batch, reuse inside a call refused. |
| `r.apply_sealed_batch(text, secret, trusted)` / `r.apply_sealed_batch_atomic(text, secret, trusted)` | Verify + decrypt + apply a sealed batch addressed to this replica; any tamper fails closed. |
| `r.forks()` / `r.fork_count()` / `r.op_digest_of(id)` | Fork-equivocation evidence and held-operation digests. |
| `r.heal_fork(winning_op)` / `r.is_quarantined(node)` / `r.quarantined_authors()` / `r.healed_fork_count()` | Deterministic fail-closed fork heal with an authenticated winner; unhealed fork authors are quarantined at apply. |
| `r.conflicts()` / `r.open_conflicts()` / `r.resolve_conflict(id, value)` / `r.clear_conflicts()` | Conflict history with pair identity, open set, propagating resolution. |
| `r.clock()` / `r.lamport_now()` / `r.node_id()` / `r.effective_id()` / `r.epoch()` | Clock snapshots and identity. |
| `r.rotate_epoch()` / `r.rotate_epoch_with_entropy(entropy)` | New incarnation identity for a restored/cloned replica; entropy form for same-snapshot clones. |
| `r.declare_members(ids)` / `r.record_ack(node, clock)` / `r.stable_frontier()` | Membership, ack frontiers, causal-stability frontier. |
| `r.declare_members_closed(ids)` / `r.set_membership_guard(bool)` / `r.membership_epoch()` / `r.membership_guard_enabled()` | Closed-membership guard: live apply rejects non-member authors; epoch counts set changes. |
| `r.compact_stable()` / `r.prune_gc_summaries_guarded()` / `r.prune_gc_summaries()` / `r.prune_log_stable()` / `r.gc_stamp_count()` / `r.gc_frontier()` / `r.gc_lamport_floor()` / `r.pruned_count()` / `r.can_serve_delta(ranges)` | Causal-stability tombstone/log GC; summary prune installs the anti-resurrect GC frontier watermark, guarded form also requires the membership guard. |
| `r.conflicts_dropped()` / `r.conflict_log_full()` | Conflict-cap loss observability (dropped recording attempts). |
| `r.export_state()` / `Replica.import_state(text)` / `Replica.import_state_strict(text)` | Checksummed full-state JSON round trip (v1 importable via `import_state`; strict form rejects v1 downgrade). |
| `r.export_state_signed(seed)` / `Replica.import_state_signed(text, pub)` / `Replica.import_state_signed_fresh(text, pub, node, frontier)` / `Replica.import_state_signed_fresh_seen(text, pub, node, effective, frontier, seen_ranges, lamport)` | Signed state export/import; fresh forms reject rollback/wrong node, seen form also binds gap holdings/incarnation/lamport. |
| `r.export_state_chunked()` / `r.export_state_chunks(n)` / `Replica.import_state_chunks(docs)` | Chunked state transfer past the 64 MiB single-document cap; any order, checksum-bound. |
| `r.export_state_chunked_signed(seed)` / `r.export_state_chunks_signed(seed, n)` / `Replica.import_state_chunks_signed(docs, pub)` / `Replica.import_state_chunks_signed_fresh(docs, pub, node, frontier)` | Signed chunked state; manifest signed, signer-bound, fresh form rejects rollback. |
| `r.save(path)` / `Replica.load(path)` / `Replica.load_with_recovery(path)` | Atomic save with `.bak` generation; load with recovery. |
| `r.compact_tombstones(before_lamport)` | Legacy threshold compaction; retains stamp summaries. |
| `VectorClock.new/tick/merge/compare/dominates/is_concurrent/encode/decode` | Vector clock operations. `compare` yields `Equal`/`Before`/`After`/`Concurrent`. |
| `Lamport.new/tick/observe/now` | Lamport clock operations. |
| `is_valid_node_id(node)` | Node-id shape check. |
| `max_op_seq()` / `max_lamport()` / `max_key_bytes()` / `max_value_bytes()` / `max_lamport_drift()` / `max_seq_gap()` / `max_own_seq_gap()` | Validation bounds. |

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

113 tests cover both clocks, the operation log, offline queue behavior,
LWW ordering in both arrival orders, tombstones, conflict detection
(put/put and delete/put), delta batches, frontier-gap healing (gap
arrival, stepwise frontier, permuted delivery, dropped-operation
healing, exchange without resends), crafted-operation rejection with
unchanged state (clock/lamport/seq poisoning, forked duplicate id,
oversized key/value, delete-with-value), drift/gap redelivery after
catch-up, local-write validation, batch-header validation, wire and
state-import rejection, clock ceiling saturation, JSON round trips,
state export/import, file save/load, tombstone compaction, and
three-replica convergence — plus causal-stability GC (membership/ack
gating, summary resurrection guard, summary pruning, legacy compaction
across export/import), log pruning with fork checks and delta-serving
checks, conflict identity (three-writer permutation invariance,
cross-direction dedupe, resolution propagation, superseded pairs),
state checksum tamper/truncation rejection, atomic save with backup
recovery, Ed25519 op/batch/state signing with untrusted/wrong-key/
forged negative tests, epoch rotation for cloned replicas, oversized
batch rejection, and a 20,000-operation chunked sync plus 5,000-write
hot-key scale test — plus differential-review regressions: fork
equivocation evidence and exchange detection with rejected-outbox
retention, ack forgery (understated ack cannot prune a GC summary,
self-ack refused), duplicate-entry clocks and noncanonical clock
rejection, adjacent/overlapping peer ranges, conflict-resolution
races (stale resolution refused, concurrent resolutions converge),
signed-batch replay and foreign-authorship rejection, reserved
epoch ids and rotation skipping known incarnations, GC proof ahead
of a frontier gap, and pruned drift-chain state import — plus
differential r3 regressions: fork-evidence persistence, same-snapshot
clone rotation with entropy, Byzantine stale-stamp resurrection
after `compact_stable`, signed-state rollback/wrong-node rejection,
membership change mid-sync (pre-membership ack smuggling, removed
member ack, unservable pruned delta signalling), delta byte-size
amplification bounds, and clock actor-spoof dominance claims —
plus differential r4 regressions: signed fresh-seen gap rollback,
conflict-lamport clock bricking, rotate into a declared member
identity, prune-rebuild spoof suppression, distinct-author
bricking, encoded byte bound on decode/signed/apply, and signed
ack claims versus GC summary proof — plus residual r5 coverage:
chunked (signed) state past 64 MiB with tamper/missing/duplicate/
mixed-manifest rejection, signed-by-default spoof/relay rejection,
closed-membership guarded prune anti-resurrection, and conflict-cap
drop observability — plus per-field document merge (concurrent
different-field edits converge in any arrival order, same-field
conflict resolution propagates, document tombstone stamp semantics,
reserved-key canonical validation) and sealed-envelope coverage
(plaintext absent from the wire, tamper matrix over ciphertext /
signature / ephemeral key / nonce / sender / recipient / algorithm /
version / hex canonicality / low-order key, wrong recipient secret
and replica, untrusted and duplicate-trusted senders, cross-protocol
confusion, weak/reused ephemeral inputs, relayed-authorship
rejection), each asserting no state change on failure — plus GC
frontier-gate regressions (stale outsider/member resurrection
after summary prune with the guard off, v5 watermark persistence,
new-member sync-past-watermark, crafted watermark/healed-fork
state rejection) and fork-heal regressions (author quarantine,
deterministic convergence and conflict set from opposite sides,
wrong-winner / pruned-id / GC-loser fail-closed heal).

## Limits

- One register per key with whole-value LWW, and one register per
  document field (`try_put_field`): concurrent edits to different
  fields merge without loss, concurrent edits to the same key or the
  same field keep one whole value and record the other as a
  conflict. There is no text/sequence merging inside a value, and no
  nested-document type; richer CRDT types are future work. Document
  and field names share the `max_key_bytes()` encoded-key bound, and
  keys under the reserved `bloodstack-sync/field/v1/` prefix are no
  longer plain application keys (non-canonical reserved keys are
  rejected on every entry path).
- The log and tombstones are bounded by causal-stability GC
  (`compact_stable` / `prune_log_stable`) only once membership is
  declared and members ack; a member that never acks blocks GC until
  retired, a member that never writes after seeing a delete keeps
  that key's GC summary retained, and per-key winner operations plus
  retained GC summaries / pruned digests are kept by design.
  Summaries are retained unless the caller explicitly prunes
  them. Pruning summaries (either form) installs the GC
  frontier watermark, so a stale-stamp put under a fresh id —
  outsider or Byzantine member, guard on or off — is rejected
  instead of resurrecting the key; `prune_gc_summaries_guarded()`
  additionally requires the closed-membership guard. Frontier
  semantics are the price: pre-stability operations never held
  here are rejected permanently, and a member joining after a
  prune must sync/bootstrap past the watermark first. A genuinely
  newer write (dominating clock, greater lamport) still lands —
  on the unsigned path that includes a forged causal context, so
  authorship still needs signed/sealed batches plus the guard.
  Peers outside the declared membership bootstrap from state
  export, not deltas. Conflict history is capped at
  `max_conflicts()` records; past the cap, recording attempts are
  dropped and counted by `conflicts_dropped()` — convergence is
  unaffected, history is. Single-document state import caps at
  64 MiB and chunked state at 512 MiB reassembled.
- At most `max_clock_entries()` (1024) distinct operation authors
  (including the local effective id) can be held live; a new author
  past the bound is rejected so causal snapshots and batch headers
  stay decodable. Slots are reserved for the local id and for
  declared members not yet seen, so unknown authors arriving first
  under open membership cannot fill the bound and lock legitimate
  members out (declare membership before accepting peer traffic;
  authors already held are never evicted). `declare_members`
  likewise caps the final set including the auto-added local id
  at `max_members()` (1024). Larger deployments shard by replica
  set.
- No socket transport: the caller moves JSON documents itself.
  Unsigned batches are plain JSON and any peer that can deliver one
  can write well-formed operations; validation bounds the damage a
  crafted operation can do to clocks and counters, but it is not
  authentication. Use the signed-by-default helpers for authorship
  and the sealed helpers (`make_sealed_delta_batches_ranges` /
  `apply_sealed_batch_atomic`) for confidentiality plus authorship.
  Sealing is stateless: fresh CSPRNG ephemeral secret and nonce per
  envelope and secret/seed custody are the caller's duty (reuse
  inside one `make_sealed_*` call is refused; reuse across calls
  cannot be detected), and a replayed envelope is idempotent at the
  operation layer but carries no freshness proof.
- Drift/gap bounds mean a peer more than `max_lamport_drift()` /
  `max_seq_gap()` (about one million) operations ahead must be caught
  up to in stages: far-ahead operations are rejected until redelivered
  within bounds, which delta sync does automatically.
- Node ids must stay unique per live incarnation. Two live replicas
  sharing an effective id will mint colliding operation ids (detected
  as forks on merge, recorded as fork evidence, and the author is
  quarantined at apply until `heal_fork()` installs the same
  authenticated winner on every replica — deterministic
  convergence, never a digest-order coin flip; a pruned forked id
  or a GC summary derived from the losing delete cannot heal in
  place and bootstraps from a healed state export); a
  restored/cloned replica must `rotate_epoch()`
  before writing alongside the original, and only one live copy per
  snapshot may rotate to a given epoch. Base ids shaped
  `${base}-e${digits}` are reserved and cannot mint in epoch 1.
- One `Replica` value is single-owner state; concurrent access from
  multiple processes to the same state file is not coordinated.
- Conflict history is deduplicated by pair identity on each replica;
  a pair superseded before both sides arrive may never be recorded,
  while the open-conflict set is arrival-order independent either way.

## License

MIT. See [LICENSE](LICENSE).
