# Wiki Index

> 6 sources · 4 entities · 23 concepts · 4 topics — [[overview]]

## Sources
| Date | Title |
|------|-------|
| 2026-04-06 | [[2026-04-06-oauth-2-1\|OAuth 2.1 Authorization Framework]] — Hardt, Parecki, Lodderstedt |
| 2026-04-06 | [[2026-04-06-polski-na-dobry-start\|Polski na dobry start]] — Jędryka, Buława, Mijas |
| 2026-04-06 | [[2026-04-06-envoy-gateway-extensions\|Envoy Gateway API Extensions]] — Huabing Zhao |
| 2026-04-06 | [[2026-04-06-100-go-mistakes\|100 Go Mistakes]] — Teiva Harsanyi |
| 2026-04-06 | [[2026-04-06-merrilin-local-sync\|Merrilin Local Sync]] — Stonecharioteer |
| 2026-04-06 | [[2026-04-06-philosophy-of-software-design\|A Philosophy of Software Design]] — John Ousterhout |

## Entities
- [[envoy-gateway]] — Official Envoy-based Ingress Gateway for Kubernetes
- [[john-ousterhout]] — Professor at Stanford, creator of Tcl
- [[merrilin]] — E-reading app with local-first P2P and cloud sync
- [[teiva-harsanyi]] — Senior engineer at Docker, author of 100 Go Mistakes

## Concepts

### Software Design
Managing complexity through module design, abstraction, and coding discipline.

- [[complexity]] — The root problem: dependencies + obscurity, accumulates incrementally
- [[deep-modules]] — Powerful functionality behind simple interfaces
- [[information-hiding]] — Encapsulate design decisions within implementations
- [[general-purpose-modules]] — Somewhat general-purpose interfaces are deeper
- [[different-layer-different-abstraction]] — Each layer should offer a distinct abstraction
- [[pull-complexity-downwards]] — Developers absorb complexity so users don't have to
- [[define-errors-out-of-existence]] — Redefine APIs so error conditions disappear
- [[design-it-twice]] — Always consider multiple alternatives
- [[functional-options-pattern]] — Go pattern: variadic option functions for clean configuration APIs

### Code Quality
Practices for writing code that is readable, maintainable, and obvious.

- [[strategic-vs-tactical-programming]] — Investment mindset vs. get-it-working-fast
- [[comments-as-design-tool]] — Write comments first; use them as a design canary
- [[choosing-names]] — Precision and consistency in naming
- [[consistency-in-software]] — Cognitive leverage through uniform patterns
- [[code-obviousness]] — Reader's first guess about behavior should be correct

### Concurrency and Performance
Understanding hardware and runtime to write efficient concurrent code.

- [[concurrency-vs-parallelism]] — Structure (concurrency) vs execution (parallelism)
- [[cpu-cache-awareness]] — Cache lines, spatial locality, false sharing, data alignment

### Distributed Systems and Cloud Native
Patterns for syncing, replicating, securing, and routing traffic across systems.

- [[local-first-software]] — Local device as primary copy; sync in the background
- [[crdts]] — Conflict-free replicated data types for coordination-free convergence
- [[hybrid-logical-clocks]] — Wall-clock + logical counter for distributed ordering
- [[outbox-pattern]] — Local queue for reliable eventual delivery
- [[mutual-tls]] — Two-way certificate auth and TOFU for P2P security
- [[kubernetes-gateway-api]] — Next-gen Kubernetes Ingress with extensible routing and Policy Attachment
- [[policy-attachment]] — Extend the Gateway API via custom policies without modifying the core

### Security and Authorization
- [[oauth-2-1]] — OAuth authorization framework: access tokens, PKCE, role separation

### Language Learning
- [[polish-a1-grammar]] — Foundational Polish grammar: 3 genders, 4 cases at A1, verb conjugation patterns

## Topics
Cross-source synthesis — patterns, tensions, and shared principles across materials.

- [[complexity-management]] — The central theme: how all sources fight complexity differently
- [[api-design-patterns]] — Deep modules, functional options, Policy Attachment, consumer-side interfaces
- [[error-handling-philosophies]] — Define errors away (Ousterhout) vs make them explicit (Go)
- [[performance-and-simplicity]] — Clean design and high performance are the same thing

## Solutions
<!-- Problem-solving experiences will appear here -->
