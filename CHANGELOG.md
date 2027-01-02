# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## Unreleased

- Honest-limit elimination: GC frontier-gated anti-resurrect and
  deterministic fail-closed fork heal, 6 new tests (113 total).
  Summary pruning now folds the stable frontier and pruned stamp
  clocks into a persisted GC frontier watermark plus lamport
  floor (state payload v5; v4/v3/v2/v1 still import); live apply
  rejects new operations not causally following the watermark,
  so stale resurrection after prune fails closed for outsiders
  and Byzantine members with the membership guard on or off.
  Fork evidence quarantines the forked author at apply;
  `heal_fork(winning_op)` converges every replica given the same
  authenticated winner and refuses (no state change) a winner
  matching neither evidenced digest, a pruned forked id, a GC
  summary derived from the losing delete, or a lamport rollback.
  Two existing test bodies updated to the stronger semantics
  (names retained): r3 Byzantine stale-stamp and r5
  closed-membership guard now assert rejection after prune /
  guard-disable instead of resurrection.
- Integration of main `730dc5c` (v0.1.3 / Blood 0.0.30) into
  `hardening/qc-pass`: package/examples 0.1.3, workspace
  toolchain 0.0.30, CI installer Blood 0.0.30 with pinned
  SHA-256 (hardening pins retained), CODEOWNERS and SECURITY
  contact carried. SHA256SUMS regenerated last, complete
  including CI workflow and CODEOWNERS.

## [0.1.3] - 2027-01-02

### Changed

- Workspace toolchain pin moved from Blood 0.0.29 to Blood 0.0.30; package patch version bumped for the 0.0.30 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.2] - 2027-01-01

- Integration of main `42662fd` (v0.1.1 NOTICE, v0.1.2 / Blood
  0.0.29) into `hardening/qc-pass`: package/examples 0.1.2,
  workspace toolchain and CI installer Blood 0.0.29 (CI hardening
  pins retained), NOTICE carried over. Main's restored-clone gap
  semantics restored with a bounded own-id adoption window
  (`max_own_seq_gap()`, 16384): the main test "own operations
  ahead of a gap continue seq without frontier jump" passes
  verbatim again, while a crafted own-id jump at the full gap
  bound stays rejected (SYNC-01). 1 new boundary test (107
  total); per-field merge and sealed envelope unchanged.


- Honest-limit lane: per-field document merge and sealed transport
  envelope, 9 new tests (106 total).
  - Per-field registers (`try_put_field` / `try_delete_field` /
    `try_delete_document` / `get_field` / `document_fields` /
    `document_names`): concurrent edits to different fields of one
    document merge without loss or conflict; same-field edits keep
    LWW + conflict + resolution. Fields are operations under the
    canonical reserved key `bloodstack-sync/field/v1/...`, inheriting
    validation, GC, delta, signing, and persistence. Breaking:
    plain keys under that prefix are reserved — plain put/delete
    reject them and `validate_op` rejects non-canonical reserved
    keys and marker Puts on every entry path. Document delete is a
    marker tombstone with stamp-order visibility (compacted marker
    summaries still hide older fields).
  - Sealed envelope (`encryption_public_key` /
    `encode_sealed_batch` / `decode_sealed_batch` /
    `apply_sealed_batch(_atomic)` / `make_sealed_batches` /
    `make_sealed_delta_batches_ranges`): ephemeral X25519 +
    HKDF-SHA256 + ChaCha20-Poly1305 over the signed-batch JSON with
    an outer Ed25519 signature, verified fail-closed (size, version,
    algorithm, identities, unique trusted key, canonical hex,
    signature, shared secret, AEAD, inner authorship) with no state
    change on tamper. Caller supplies fresh CSPRNG ephemeral/nonce
    per envelope; reuse inside one sender call is refused.

- Audit 2026-12-31 fixes (SYNC-01/05/07 + membership Sybil):
  live apply bounds own-effective-id gap adoption to
  `max_own_seq_gap()` missing predecessors past the frontier
  instead of adopting a claimed seq counter unbounded (one
  crafted op at the gap bound previously bricked local writes
  permanently; past the window it is rejected retryably and
  predecessors heal it via delta, while a restored clone inside
  the window still continues seq without a frontier jump). `decode_batch_partial` /
  `PartialBatch` skip-and-count individually invalid wire
  operations so one poison op cannot head-of-line block a batch
  (strict `decode_batch` unchanged for signed batches).
  `requeue_outbox` accepts only own held operations. The
  distinct-author bound reserves slots for unseen declared
  members, and `declare_members` caps the final set including
  the auto-added local id at 1024.

- External audit (2026-12-31) regression pins: the distinct-
  author bound reserves a clock slot for the local replica, so
  1023 foreign authors cannot brick local writes, and `exchange`
  does not ack outbox operations the peer rejected (92 tests).

- Residual-review r5, 7 new tests (92 total). Additive; no
  breaking changes, state payload v4 (v3/v2/v1 still import,
  older binaries reject v4):
  - Chunked state export/import (`export_state_chunked` /
    `export_state_chunks` / `import_state_chunks`, signed forms
    `export_state_chunked_signed` /
    `import_state_chunks_signed_fresh`): a state past the 64 MiB
    single-document import cap can be imported again, in bounded
    chunks (default 1 MiB data, at most 16384 chunks, at most
    512 MiB reassembled), any order, per-chunk and whole-state
    SHA-256 plus manifest agreement checked before parsing.
    Missing/duplicate/tampered/mixed chunk sets fail closed; the
    unsigned import refuses signed chunks.
  - Signed-by-default transport helpers
    (`make_signed_batches` / `make_signed_delta_batches(_ranges)`,
    `apply_signed_batches_atomic`, `apply_signed_op`): actor
    spoofing fails closed, a delta relaying foreign operations
    errors instead of silently dropping them, and an unsigned
    document fed to the signed receiver changes nothing. The
    unsigned paths remain, unauthenticated by design.
  - Closed-membership epoch guard (`declare_members_closed`,
    `set_membership_guard`, `membership_epoch`,
    `prune_gc_summaries_guarded`): live apply rejects non-member
    authors, so a stale non-member put after guarded summary
    pruning is rejected instead of resurrecting the key. Epoch,
    guard, and the new `conflicts_dropped()` count persist in
    the v4 payload. The guard is an allowlist, not
    authentication; pair it with signed batches.

- Differential-review r4 hardening, 7 new tests (85 total).
  Breaking changes are marked:
  - `import_state_signed_fresh_seen(text, pub, expected_node,
    expected_effective, known_frontier, known_seen_ranges,
    known_lamport)`: exact-holdings freshness for replacing a
    live replica. Frontier dominance alone cannot see operations
    held ahead of a gap, an incarnation swap under the same base
    node, or lamport regression; the seen form binds all three.
  - BREAKING: state import rejects conflict records ahead of the
    state lamport (phantom history that let `resolve_conflict`
    exhaust the local clock), and a failed `resolve_conflict`
    is atomic (lamport restored; ceiling conflicts error).
  - `rotate_epoch` also skips incarnation ids declared as
    members / ack sources (a peer that has not written yet);
    `rotate_epoch_with_entropy` rejects such a candidate.
  - Prune/import frontier rebuild applies the same
    lamport-consistency guard as live append, so a spoofed
    dominance claim cannot suppress a maximal (and its future
    conflict detection) after `prune_log_stable`.
  - BREAKING: live apply rejects a new operation author past
    `max_clock_entries()` distinct authors (reserving the local
    slot), instead of bricking local writes and batch headers
    at 1025 authors. State-import replay still loads legacy
    over-bound states.
  - BREAKING: `decode_batch` enforces `max_batch_bytes()` (was
    the 64 MiB state cap), `decode_signed_batch` rejects an
    oversized inner batch / envelope before verify, and
    `apply_batch` measures the encoded size exactly in the
    escape-amplification grey zone (quote/control values).
  - Resource: clock decode/merge, stable frontier, missing
    pruned count, and GC summary proof are indexed/grouped
    instead of quadratic/cubic rescans. A signed empty batch
    (pure ack attestation) still cannot prune a GC summary
    without a held proof operation (regression-tested).

- Differential-review r2 hardening, 10 new tests (78 total).
  Breaking changes are marked:
  - BREAKING: the lamport-drift bound in `apply_batch` /
    `exchange` chunks is measured from the batch-start lamport;
    a batch whose stamps climb by `max_lamport_drift()` per
    operation no longer ratchets the local clock (~1.7e10 in one
    16384-operation delivery). Far-ahead operations are rejected
    retryably and accepted on a later delta round.
  - `apply_batch_atomic` / `apply_signed_batch_atomic`:
    all-or-nothing batch apply with rollback on any rejection
    (fork evidence retained). `apply_batch` stays partial.
  - BREAKING: a concurrent divergent operation losing to a
    compacted tombstone summary returns `ConflictLost` (was
    `Stale`) and records the conflict, matching a live tombstone;
    stats count it under stale+conflicts. `conflicts()` /
    `open_conflicts()` are sorted by canonical pair id.
  - BREAKING: `load()` / `load_with_recovery()` and signed-state
    import accept only the checksummed envelope
    (`Replica.import_state_strict`); a substituted legacy v1
    document no longer loads. `import_state` still migrates v1.
    `load()` rotates the epoch automatically after backup
    recovery so rolled-back seq numbers are never reused.
    `save()` only copies a checksum-valid previous main file to
    `<path>.bak`, so a corrupt main cannot destroy the backup.
  - State import rejects phantom GC stamp summaries (not naming
    a held/pruned delete, or ahead of the state lamport), bounds
    members/acks/pruned-ranges/forks arrays, and checks pruned
    coverage by binary search instead of a quadratic scan.
    Local writes fail explicitly when the entry/GC summary for
    the key is ahead of the local lamport instead of minting an
    operation peers install while this replica does not.
  - `VectorClock.decode` rejects text past `max_clock_bytes()`
    before splitting; per-key causal frontier cap is
    `max_key_frontier()` (also on import rebuild).


- Differential-review r3 hardening, 7 new tests (68 total).
  Breaking changes are marked:
  - Fork evidence persists in state export/import (payload v3,
    held digest verified on import; v2/v1 payloads still import,
    older binaries reject v3 payloads). Exchange also compares
    pruned-vs-pruned holdings.
  - `rotate_epoch_with_entropy(entropy)` mints
    `node-e<epoch>-<24 hex>` incarnations, so two clones of the
    same snapshot no longer collide when each supplies
    independent entropy; incarnation ids are reserved and
    persist across export/import.
  - BREAKING: `compact_stable()` retains GC stamp summaries
    unconditionally. Summary pruning is the explicit opt-in
    `prune_gc_summaries()` (honest closed membership only):
    a Byzantine/outsider stale-stamped put under a fresh id
    could otherwise resurrect a deleted key after any proof.
  - `import_state_signed_fresh(text, pub, expected_node,
    known_frontier)` binds signed state to its node and rejects
    stale/rolled-back frontiers; plain `import_state_signed`
    remains authorship-only.
  - BREAKING: `record_ack` refuses acks before membership is
    declared (no pre-membership ack smuggling into GC trust;
    stored acks without membership are dropped on import).
    `exchange` counts pruned operations a peer cannot be served
    as rejected instead of silently reporting convergence.
  - BREAKING: batches are byte-bounded (`max_batch_bytes()`
    8 MiB): chunked delta/outbox builders chunk by estimated
    encoded size, `apply_batch` rejects over-byte batches whole,
    and `encode_signed_batch` refuses over-byte batches.
    Peer seen-range lists past `max_seen_ranges()` and peer
    clocks past `max_clock_entries()` are refused.
  - Clock actor spoof: an operation claiming a held operation
    stamped at or past its own lamport is rejected; conflict
    resolution/suppression requires lamport-consistent causal
    dominance. Conflict recording is indexed and capped
    (`max_conflicts()`), with a bounded per-key causal frontier.


- Differential-review hardening (fork equivocation, ack forgery,
  frontier gaps, conflict-resolution races, signed-batch replay,
  epoch clone collisions, GC resurrection variants), 8 new tests
  (61 total):
  - Forks are recorded as `ForkEvidence` (`forks` / `fork_count` /
    `op_digest_of`); `exchange` compares overlapping holdings (seen
    ranges cannot see a fork), counts forked ids as rejected, and
    never acks rejected operations out of the outbox.
  - GC stamp summaries prune only with per-member proof (a held
    operation dominating the delete, earlier member operations all
    received), never on acks alone; `record_ack` refuses the local
    effective id and self stability is exactly the local frontier.
  - Operation/batch clocks must be canonical; duplicate-entry
    hand-built clocks join by maximum in get/compare/encode;
    `can_serve_delta` / `ops_since_ranges` merge peer ranges
    (adjacent coverage, binary search, no quadratic blowup).
  - `resolve_conflict` on an already-resolved conflict is an error.
  - Signed batches attest authorship: every operation must be
    authored by the signer (encode and decode), duplicate trusted
    keys are rejected, the ack is recorded only on a clean apply,
    and `verify_op_signature_for` binds op signatures to the author.
  - `${base}-e${digits}` ids are reserved for epoch incarnations
    (`is_reserved_epoch_id`, `try_new`/epoch-1 writes reject them);
    `rotate_epoch` skips incarnation ids already in history; local
    writes claim exactly their own seq even when another incarnation
    claimed a higher counter.
  - State-import replay no longer re-applies live drift/gap bounds,
    so pruned drift-chain states import; stored conflict records
    must be real concurrent divergences with the LWW winner named.


- Causal-stability garbage collection: `declare_members` /
  `record_ack` / `stable_frontier`, `compact_stable` (tombstones
  dominated by the min-ack frontier, retained stamp summaries pruned
  only once every acked operation is received), and
  `prune_log_stable` (stable log operations pruned with per-id content
  digests; frontier/seen ranges unchanged; `can_serve_delta` for
  bootstrap checks). Legacy `compact_tombstones` now retains stamp
  summaries, so early compaction cannot resurrect a key, and summaries
  persist across export/import. Acks are recorded automatically by
  `exchange` and verified `apply_signed_batch`; unsigned header clocks
  are never acks.
- Conflict identity: conflicts are detected against the per-key causal
  frontier, carry a canonical pair id (SHA-256 over key + both op ids),
  both operations in full, winner, and resolution state; deduplicated
  across merge directions, open set arrival-order independent.
  `open_conflicts` / `resolve_conflict` added.
- Persistence: state export is now a v2 envelope with a SHA-256
  checksum over the payload (membership/acks/GC summaries/pruned
  digests/epoch included), verified before parsing, with stored
  counters/frontier checked against the replayed log; v1 documents
  still import. `save` is atomic (`write_atomic`) with a `.bak`
  previous generation; `load` recovers from it and
  `load_with_recovery` reports recovery.
- Signing and epochs: Ed25519 `signing_public_key`, `sign_op` /
  `verify_op_signature`, `encode_signed_batch` / `decode_signed_batch`
  / `apply_signed_batch` against trusted keys, signed state
  export/import, and `rotate_epoch` / `effective_id` so a
  restored/cloned replica mints under a fresh identity instead of
  reusing seq numbers.
- Scale: operation/entry/GC indexes and per-key causal frontier replace
  the quadratic log/entry rescans in apply, install, lookup,
  `seen_ranges`, `ops_since_ranges`, outbox ack/requeue, and import;
  batch/state size bounds (`max_batch_ops` etc.) reject oversized
  payloads whole, with chunked delta builders for large syncs.
  14 new tests (53 total), including GC resurrection, conflict
  permutation, checksum tamper, signing forgery, and 20k-op scale
  negative/positive tests.

- Vector clock is now a contiguous frontier: an operation arriving
  ahead of a seq gap no longer advances the clock past the gap, so
  delta sync keeps offering the missing operations and gaps heal.
  Added `seen_ranges` / `ops_since_ranges` / `make_delta_batch_ranges`
  for exact deltas and `frontier(node)`; `exchange` uses ranges.
- One validation path for every operation (`validate_op`, shared by
  `apply`/`apply_checked`, `apply_batch`, wire decode, state import,
  and local writes): clock must contain exactly `node=seq` with counts
  bounded by lamport, size/seq/lamport bounds, delete value empty, and
  stateful lamport-drift / seq-gap bounds in apply. Invalid operations
  return the new `Rejected` outcome (counted in `SyncStats.rejected`)
  with no state change; operation and batch clocks are never merged
  into the local frontier. Added `Replica.try_new` / `try_put` /
  `try_delete` explicit-error constructors/writes; legacy `put`/`delete`
  return a rejected seq-0 sentinel on invalid input. State import
  checks stored counters against the replayed log and derives the
  frontier from held operations. 14 new tests (39 total), including
  crafted-operation and gap-healing negative tests.
- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

## [0.1.2] - 2027-01-01

### Changed

- Workspace toolchain pin moved from Blood 0.0.28 to Blood 0.0.29; package patch version bumped for the 0.0.29 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.1] - 2027-01-01

### Added

- NOTICE file with copyright and license attribution, added after the v0.1.0 tag; patch release so the tagged tree carries it.


## [0.1.0] - 2026-12-31

### Added

- Local-first replica with an append-only operation log: local puts and
  deletes apply immediately, append an operation, and queue it in an
  offline outbox.
- Vector clock (tick, merge, causal compare, canonical encode/decode)
  and Lamport clock.
- Last-writer-wins merge by `(lamport, node, seq)` with tombstones, so
  replicas converge in any arrival order and deletes beat late older
  puts.
- Conflict detection for concurrent divergent writes, recorded with
  both values and the winning node.
- Offline outbox with online/offline gating, drain, requeue after a
  failed send, and acknowledgement by operation id.
- Delta batches by peer vector clock and a bidirectional in-process
  `exchange` round.
- JSON sync protocol for operations and batches, with validation on
  decode.
- Full-state JSON export/import plus file save/load wrappers, and
  tombstone compaction.
- 25 tests covering clocks, merge order, conflicts, the outbox, the
  wire format, persistence, and three-replica convergence.

Tested with Blood toolchain 0.0.28.
