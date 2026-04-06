---
type: overview
created: 2026-04-06
---

# Knowledge Base Overview

> This Wiki is automatically maintained by LLM. You handle topic selection and questions; the LLM handles summarization, cross-referencing, archiving, and maintenance.

## Current Status
- Source count: 6
- Total pages: 40 (6 sources, 4 entities, 23 concepts, 4 topics, plus index, log, overview)
- Last updated: 2026-04-06

## Key Findings

### Software Design Philosophy (Ousterhout)
The central thesis: **complexity is the root enemy of software development**, and it accumulates incrementally through dependencies and obscurity. The most effective weapon against complexity is designing **deep modules** — powerful functionality behind simple interfaces. This requires an **investment mindset** (strategic programming): spending 10–20% of development time on design quality pays for itself quickly. Key tactical techniques include information hiding, defining errors out of existence, pulling complexity downwards, designing each thing twice, and using comments as a design tool rather than an afterthought.

### Go Mistakes and Mastery (Harsanyi)
Go is **simple to learn but hard to master**. A catalog of 100 common mistakes reveals that concurrency is the hardest area — most blocking bugs come from channel misuse, not mutex misuse. Key themes: avoid interface pollution (define on consumer side), use the **functional options pattern** for clean APIs, understand the difference between **concurrency and parallelism**, and be aware of **CPU cache effects** (false sharing, data alignment). Error handling is explicit in Go but the goal of reducing error-handling sites is shared with Ousterhout's "define errors out of existence."

### Local-First Sync (Merrilin)
Building sync for a mobile reading app is a distributed systems problem. The key insight: by restricting to **CRDTs** and **Hybrid Logical Clocks**, you can avoid consensus protocols entirely — no leader election, no two-phase commit, no distributed locking. Each device is sovereign over its own writes, and merge functions are commutative and idempotent. The two-lane architecture (P2P peer lane + server-coordinated cloud lane) uses different conflict resolution strategies because the trust models are fundamentally different. Security on the peer lane uses **mTLS with TOFU** (like SSH), and the **outbox pattern** ensures the UI never blocks on the network.

### Kubernetes Gateway API Extensions (Huabing Zhao)
The evolution from Kubernetes Ingress to Gateway API illustrates a recurring pattern: **standards are the lowest common denominator**, and the real design challenge is where to put the extension points. The Gateway API's **Policy Attachment** mechanism is an elegant answer — a stable, portable core API (Gateway, HTTPRoute) with orthogonal extension policies that controllers can define independently. Envoy Gateway uses this to collapse hundreds of lines of raw Envoy config into a few lines of policy YAML, exemplifying the "pull complexity downwards" principle.

### Polish A1 (Jędryka, Buława, Mijas)
A textbook for teaching Polish to asylum seekers, structured as a two-part course: an introductory "First Meeting" course (40h) that levels the playing field for diverse learners, followed by a thematic basic course (180h) built around 5 characters from different countries. Covers foundational grammar — 3 genders, 4 cases at A1, 3 conjugation patterns — all introduced through practical communicative situations (shopping, doctor visits, renting). Each lesson includes a "Life in Poland" cultural section.

### OAuth 2.1 (Hardt, Parecki, Lodderstedt)
OAuth 2.1 consolidates OAuth 2.0 with all subsequent security best practices. The key design: **separate authorization from authentication** via access tokens as the abstraction boundary. The 2.0→2.1 evolution removed insecure features outright (Implicit grant, password credentials) rather than patching them — a security application of "define errors out of existence." PKCE is now mandatory, making the authorization code flow secure for all client types.

## Suggested Queries

Questions worth exploring via the `query` command. Each would synthesize across sources into a new topic page.

### Cross-Cutting Design
- **How do "deep modules" apply to distributed system design?** — Merrilin's sync architecture as a case study of Ousterhout's principles at the systems level
- **When should you choose composition over inheritance for managing complexity?** — Ousterhout's implementation inheritance warnings + Go's composition-only model
- **What makes a good default?** — Functional options defaults, Unix I/O defaults, Merrilin's debounce/priority defaults, configuration parameter anti-pattern

### Concurrency and Coordination
- **What are the tradeoffs between coordination and convergence?** — Go channels/mutexes (coordination) vs CRDTs (convergence) — when to use which
- **How do you debug concurrent systems?** — Go's -race flag, data races vs race conditions, Merrilin's "fail hard" philosophy
- **When is eventual consistency acceptable?** — Merrilin's reading position sync vs Ousterhout's "define errors out of existence" — both accept imprecision for simplicity

### Code Quality at Scale
- **How do naming conventions reduce bugs?** — Ousterhout's block bug + Go's variable shadowing + Merrilin's hash-based identity
- **What's the right unit of abstraction?** — Ousterhout says "abstractions, not features"; Go culture says small interfaces; Merrilin says "lanes, not data types"
- **How do you keep documentation alive?** — Comments-first (Ousterhout) vs Go's godoc conventions vs Merrilin's self-documenting protocol design

### Security Design
- **How does "define errors out of existence" apply to security?** — OAuth 2.1 removing Implicit grant, Merrilin's "fail hard" on fingerprint mismatch, Unix file deletion vs Windows — compare approaches to eliminating vulnerability classes
- **What makes a good abstraction boundary in security protocols?** — OAuth's access token, mTLS certificates, Merrilin's device fingerprints — how each hides complexity while maintaining trust

### Extensibility and Standards
- **How do you design an extensible standard without fragmenting the ecosystem?** — Gateway API's Policy Attachment vs Ingress annotations vs Go's interface-on-consumer-side — three approaches to extensibility
- **When is an escape hatch worth the risk?** — EnvoyPatchPolicy (disabled by default) vs Go's `unsafe` package vs Ousterhout's "taking it too far" sections

### Performance
- **When should you optimize?** — Ousterhout's "measure before modifying" + Go's pprof-first workflow — a unified decision framework
- **How does data layout affect performance across languages?** — CPU cache awareness in Go structs, RAMCloud Buffer optimization, general principles
