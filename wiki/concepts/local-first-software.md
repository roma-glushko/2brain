---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-merrilin-local-sync]
---

# Local-First Software

## Definition

Software where the local device is the primary copy. Data is stored locally and available instantly, without depending on a server. Sync with other devices or the cloud happens in the background. The user's data is theirs, accessible offline, and fast.

## Key Information

- Coined and defined by Ink & Switch in their 2019 essay "Local-first software: You own your data, in spite of the cloud" (Source: [[2026-04-06-merrilin-local-sync]])
- Key properties: works offline, fast (no network round-trip for reads/writes), user owns their data, supports collaboration via sync
- [[merrilin]] implements local-first with two lanes: fully offline P2P sync (guest-peer) and optional cloud sync (account-cloud). Local SQLite is always the working copy. (Source: [[2026-04-06-merrilin-local-sync]])
- Typically requires [[crdts]] or similar conflict-free merge strategies to converge without coordination
- Most local-first systems pick one consistency model; Merrilin runs two (peer and cloud) because the trust relationship is fundamentally different (Source: [[2026-04-06-merrilin-local-sync]])

## Relations

- Enabled by: [[crdts]], [[hybrid-logical-clocks]]
- Implementation patterns: [[outbox-pattern]] (for reliable write delivery)
- Related systems: CouchDB/PouchDB, Automerge, Yjs
- Reference: https://www.inkandswitch.com/local-first/
