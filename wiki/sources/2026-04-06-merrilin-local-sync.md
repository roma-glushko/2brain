---
type: source
date: 2026-04-06
source: raw/articles/what-i-was-reading-last.md
tags: [distributed-systems, local-first, sync, mobile, crdt, p2p]
---

# Source: What Was I Reading Last? In Three Not-So-Easy Pieces

**Author:** Stonecharioteer
**Published:** 2026-03-27
**URL:** https://tech.stonecharioteer.com/posts/2026/merrilin-local-sync/

## Key Points

- [[merrilin]] is an e-reading app that syncs reading progress, annotations, and files across devices
- The system uses **two sync lanes**: a guest-peer lane (P2P over LAN, no accounts) and an account-cloud lane (server-coordinated)
- Device discovery uses **mDNS** (multicast DNS) with a custom service type; pairing uses QR code + shared secret following **Trust-on-First-Use (TOFU)** model (like SSH)
- Peer-to-peer security uses **[[mutual-tls]]** with self-signed certificates + request signing — no certificate authority needed
- Guest-peer sync is a single bidirectional HTTP POST per round, using watermark-based cursors
- Cloud sync uses the **[[outbox-pattern]]** for writes (local-first, background flush) and polling/WebSocket for reads
- All data is keyed by **SHA-256 file hash**, not internal IDs — devices recognize the same book without a central registry
- Conflict resolution differs by lane:
  - **Peer lane**: [[hybrid-logical-clocks]] for ordering, [[crdts]] for merge (union for annotations, last-write-wins for position, append-only for events)
  - **Cloud lane**: version-based **compare-and-swap** for reading position with intent-aware auto-rebase; same CRDT merge for annotations/events
- Lane switching (guest → cloud) is just replaying local history through the same cloud ingest endpoints — no special migration code
- Book files never need to leave the device; all sync operates on metadata and hashes

## Key Quotes

> "By restricting to CRDTs and Hybrid Logical Clocks, I didn't need consensus. No leader election, no two-phase commit, no distributed locking."

> "Each device is sovereign over its own writes. The merge function is commutative and idempotent, so it doesn't matter what order devices sync in."

> "I'd rather be annoying than insecure." (on failing hard when fingerprint verification fails)

## Relationships to Other Sources

- The two-lane architecture reflects [[deep-modules]] thinking from [[2026-04-06-philosophy-of-software-design]] — complex sync internals hidden behind a simple "your data is everywhere" abstraction
- Closest real-world analog: CouchDB replication protocol (bidirectional cursor exchange with per-document conflict resolution)

## Derived Concepts

- [[crdts]]
- [[hybrid-logical-clocks]]
- [[local-first-software]]
- [[outbox-pattern]]
- [[mutual-tls]]
