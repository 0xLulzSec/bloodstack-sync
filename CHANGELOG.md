# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## Unreleased

- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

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
