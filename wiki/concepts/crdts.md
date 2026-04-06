---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-merrilin-local-sync]
---

# CRDTs (Conflict-free Replicated Data Types)

## Definition

Data structures designed so that multiple replicas can be updated independently and always converge to the same state when they sync, without any coordination. The merge function is mathematically guaranteed to produce the same result regardless of the order operations arrive in (commutative and idempotent).

## Key Information

- Eliminates the need for consensus protocols (no leader election, two-phase commit, or distributed locking) — well suited to mobile/P2P contexts where devices appear and disappear unpredictably (Source: [[2026-04-06-merrilin-local-sync]])
- In [[merrilin]]'s peer sync, different CRDT strategies are used per data type:
  - **Reading position**: last-write-wins register (latest [[hybrid-logical-clocks]] timestamp wins)
  - **Annotations**: set union — highlights from both devices merge; soft-deletes propagate via their own timestamps
  - **Reading events**: append-only log (immutable facts), deduplicated by event ID
  - **Book metadata**: domain-specific rule — real titles always beat placeholders
  - **Collections**: create-or-update, newer edit wins for names, book lists merge
- Used in production by CockroachDB, YugabyteDB, Riak, and other distributed databases (Source: [[2026-04-06-merrilin-local-sync]])

## Relations

- Often paired with: [[hybrid-logical-clocks]] (for causal ordering)
- Enables: [[local-first-software]] (convergence without central coordination)
- Related pattern: CouchDB replication protocol (per-document conflict resolution with bidirectional sync)

## Open Questions

- How to handle CRDTs for data types that don't have natural merge semantics (e.g., rich text editing)?
- What are the storage/garbage-collection costs of tombstones in CRDT sets at scale?
