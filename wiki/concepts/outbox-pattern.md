---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-merrilin-local-sync]
---

# Outbox Pattern

## Definition

Instead of sending data directly to a remote server (which might be down), write it to a local queue (outbox) first. A background process drains the queue when the network is available. Provides instant local writes and reliable eventual delivery, even across app restarts and network outages.

## Key Information

- Originates from microservices architecture (transactional outbox pattern) for reliable event publishing (Source: [[2026-04-06-merrilin-local-sync]])
- In [[merrilin]]'s cloud lane, every action is saved to a local outbox, then flushed to the server in batches. The UI never waits for the network. (Source: [[2026-04-06-merrilin-local-sync]])
- The outbox can be **prioritized** — reading position updates flush first, reading events can wait
- A **debounce timer** collapses rapid actions (e.g., page turns) into a single sync
- If the app closes before flush, an Android WorkManager job picks it up later (Source: [[2026-04-06-merrilin-local-sync]])

## Relations

- Supports: [[local-first-software]] (decouples local writes from network availability)
- Complementary to: [[crdts]] (outbox handles delivery, CRDTs handle merge)
- Reference: https://microservices.io/patterns/data/transactional-outbox.html
