---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-merrilin-local-sync]
---

# Mutual TLS (mTLS) and Trust-on-First-Use

## Definition

**Mutual TLS (mTLS)**: Both sides of a connection present certificates and verify each other, unlike regular TLS where only the server authenticates. **Trust-on-First-Use (TOFU)**: Trust is established out-of-band at first contact (e.g., QR code, pairing code); all subsequent connections verify against stored fingerprints. The SSH model.

## Key Information

- In [[merrilin]]'s peer-to-peer sync, there is no certificate authority. Each device generates a self-signed X.509 certificate stored in Android's Keystore. Trust comes from the pairing step, not a CA chain. (Source: [[2026-04-06-merrilin-local-sync]])
- Identity is based on certificate **fingerprints**, not IP addresses — devices recognize each other even across network/IP changes (Source: [[2026-04-06-merrilin-local-sync]])
- On top of mTLS, every sync request is **signed with the shared secret** from pairing (covers method, path, timestamp, nonce, body hash) — prevents forged requests even if TLS is somehow bypassed (Source: [[2026-04-06-merrilin-local-sync]])
- **Fail hard policy**: if fingerprint doesn't match, signature is wrong, or certificate changed → peer is deactivated immediately. No silent fallback. Manual re-pairing required. (Source: [[2026-04-06-merrilin-local-sync]])

## Relations

- Enables: secure peer-to-peer communication without infrastructure
- Used in: [[local-first-software]], service mesh (Istio, Linkerd), zero-trust architectures
- Analogy: SSH host key verification
