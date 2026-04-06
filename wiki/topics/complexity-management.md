---
type: topic
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design, 2026-04-06-100-go-mistakes, 2026-04-06-merrilin-local-sync]
---

# Complexity Management

The central theme connecting all three sources: how to build systems that remain understandable and modifiable as they grow.

## Three Perspectives on the Same Problem

### Ousterhout: Complexity Theory
- **Complexity = dependencies + obscurity**, accumulated incrementally
- Manifests as: change amplification, cognitive load, unknown unknowns
- Fight it with: [[deep-modules]], [[information-hiding]], [[strategic-vs-tactical-programming]]
- Invest 10–20% of dev time in design quality — the payoff is rapid
- (Source: [[2026-04-06-philosophy-of-software-design]])

### Harsanyi: Complexity in Practice (Go)
- Catalogs 100 concrete ways complexity sneaks into Go code
- **Needless complexity** is one of 7 mistake categories — over-abstraction, interface pollution, premature generalization
- Go's philosophy: fewer features, fewer ways to do things. But "simple to learn" ≠ "easy to master" — concurrency, error handling, and performance optimization are deceptively hard.
- Variable shadowing, slice aliasing, channel misuse — small oversights that compound
- (Source: [[2026-04-06-100-go-mistakes]])

### Merrilin: Complexity Containment in Distributed Systems
- Sync across devices is inherently complex. The solution: **constrain the problem space**.
- By choosing [[crdts]] and [[hybrid-logical-clocks]], Merrilin eliminates the need for consensus protocols — no leader election, no two-phase commit, no distributed locking
- The two-lane architecture separates concerns by trust model, not by data type
- Lane switching (guest → cloud) reuses the same ingest endpoints — no special migration code path
- (Source: [[2026-04-06-merrilin-local-sync]])

## Shared Principles

| Principle | Ousterhout | Go Mistakes | Merrilin |
|-----------|-----------|-------------|----------|
| Simplicity over cleverness | Deep modules, not many shallow ones | Avoid interface pollution, over-abstraction | CRDTs over consensus protocols |
| Hide implementation details | Information hiding, pull complexity down | Consumer-side interfaces, functional options | Two-lane architecture hidden behind "data everywhere" |
| Design for the common case | Sensible defaults, simple interfaces | Guard clauses, early returns | Outbox pattern (UI never blocks on network) |
| Invest in design upfront | Strategic programming (10–20% time) | "Simple to learn, hard to master" | Upfront choice of CRDTs buys coordination-free convergence |
| Measure before optimizing | Ousterhout Ch 20 | Profile with pprof first | — |

## The Meta-Pattern

All three sources arrive at the same meta-pattern: **choose constraints that eliminate categories of problems**, rather than solving each problem individually.

- Ousterhout: deep modules eliminate the combinatorial explosion of shallow interfaces
- Go: explicit errors eliminate the "where was this exception thrown?" problem
- Merrilin: CRDTs eliminate the need for distributed coordination

The upfront cost of the constraint is always smaller than the ongoing cost of the problems it prevents.

## Related Concepts

- [[complexity]], [[deep-modules]], [[information-hiding]]
- [[strategic-vs-tactical-programming]], [[design-it-twice]]
- [[crdts]], [[local-first-software]]
