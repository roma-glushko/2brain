---
type: entity
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-merrilin-local-sync]
---

# Merrilin

## Definition

An e-reading application that syncs files, reading progress, and annotations across devices. Supports both cloud-based and fully offline peer-to-peer sync over local networks.

## Key Information

- Built by Stonecharioteer; originally a Capacitor app scaffolded over a website, later rewritten (Source: [[2026-04-06-merrilin-local-sync]])
- Two sync lanes: guest-peer (P2P over LAN using mDNS, mTLS, CRDTs) and account-cloud (server-coordinated with outbox pattern and compare-and-swap) (Source: [[2026-04-06-merrilin-local-sync]])
- All sync is keyed by SHA-256 file hash — book files never need to leave the device (Source: [[2026-04-06-merrilin-local-sync]])
- Predecessor workflow: KoReader + SyncThing + WebDAV (too fragmented) (Source: [[2026-04-06-merrilin-local-sync]])
- Website: https://merrilin.ai/

## Relations

- Uses: [[crdts]], [[hybrid-logical-clocks]], [[mutual-tls]], [[outbox-pattern]], [[local-first-software]]
