---
type: overview
created: 2026-04-06
---

# Knowledge Base Overview

> This Wiki is automatically maintained by LLM. You handle topic selection and questions; the LLM handles summarization, cross-referencing, archiving, and maintenance.

## Current Status
- Source count: 3
- Total pages: 32 (3 sources, 3 entities, 19 concepts, 4 topics, plus index, log, overview)
- Last updated: 2026-04-06

## Key Findings

### Software Design Philosophy (Ousterhout)
The central thesis: **complexity is the root enemy of software development**, and it accumulates incrementally through dependencies and obscurity. The most effective weapon against complexity is designing **deep modules** — powerful functionality behind simple interfaces. This requires an **investment mindset** (strategic programming): spending 10–20% of development time on design quality pays for itself quickly. Key tactical techniques include information hiding, defining errors out of existence, pulling complexity downwards, designing each thing twice, and using comments as a design tool rather than an afterthought.

### Go Mistakes and Mastery (Harsanyi)
Go is **simple to learn but hard to master**. A catalog of 100 common mistakes reveals that concurrency is the hardest area — most blocking bugs come from channel misuse, not mutex misuse. Key themes: avoid interface pollution (define on consumer side), use the **functional options pattern** for clean APIs, understand the difference between **concurrency and parallelism**, and be aware of **CPU cache effects** (false sharing, data alignment). Error handling is explicit in Go but the goal of reducing error-handling sites is shared with Ousterhout's "define errors out of existence."

### Local-First Sync (Merrilin)
Building sync for a mobile reading app is a distributed systems problem. The key insight: by restricting to **CRDTs** and **Hybrid Logical Clocks**, you can avoid consensus protocols entirely — no leader election, no two-phase commit, no distributed locking. Each device is sovereign over its own writes, and merge functions are commutative and idempotent. The two-lane architecture (P2P peer lane + server-coordinated cloud lane) uses different conflict resolution strategies because the trust models are fundamentally different. Security on the peer lane uses **mTLS with TOFU** (like SSH), and the **outbox pattern** ensures the UI never blocks on the network.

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

### Performance
- **When should you optimize?** — Ousterhout's "measure before modifying" + Go's pprof-first workflow — a unified decision framework
- **How does data layout affect performance across languages?** — CPU cache awareness in Go structs, RAMCloud Buffer optimization, general principles
