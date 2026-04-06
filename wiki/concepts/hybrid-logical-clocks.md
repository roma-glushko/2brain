---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-merrilin-local-sync]
---

# Hybrid Logical Clocks (HLC)

## Definition

A clock that combines a physical wall-clock timestamp with a logical counter. Plain wall clocks drift between devices; pure logical clocks (Lamport clocks) lose track of real time. An HLC stays close to wall-clock time while guaranteeing consistent ordering even when device clocks are slightly off.

## Key Information

- Original paper: Kulkarni et al., 2014 (University at Buffalo)
- Used in production by CockroachDB and YugabyteDB for the same reason: need real-time proximity with causal consistency (Source: [[2026-04-06-merrilin-local-sync]])
- In [[merrilin]]'s guest-peer lane, HLC timestamps are the primary ordering mechanism for conflict resolution — last-write-wins for reading positions, per-annotation ordering for highlights (Source: [[2026-04-06-merrilin-local-sync]])

## Relations

- Enables ordering in: [[crdts]]
- Used in: [[local-first-software]], distributed databases
- Alternative to: Lamport clocks (logical only), vector clocks (more overhead), wall clocks (drift-prone)
