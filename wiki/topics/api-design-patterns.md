---
type: topic
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design, 2026-04-06-100-go-mistakes, 2026-04-06-envoy-gateway-extensions, 2026-04-06-oauth-2-1]
---

# API Design Patterns

How to design interfaces that are simple to use, hard to misuse, and hide complexity from callers.

## The Core Principle

All sources converge on the same idea: **powerful functionality behind simple interfaces**. Ousterhout calls these [[deep-modules]]; Go idioms express the same idea through patterns like [[functional-options-pattern]] and consumer-side interface definitions.

## Across Sources

### Ousterhout: Deep Modules
- The best modules have interfaces much simpler than their implementations
- Interfaces should make the **common case trivial** — provide sensible defaults, hide rarely used options
- Counter-example: Java I/O requires three objects to open a buffered file stream; Unix needs one `open()` call
- [[general-purpose-modules]] are deeper: fewer methods that each do more (Source: [[2026-04-06-philosophy-of-software-design]])

### Go: Functional Options
- The [[functional-options-pattern]] is deep-modules thinking applied to Go constructors: `NewServer("localhost")` for the common case, `NewServer("localhost", WithPort(8080), WithTimeout(5*s))` when you need more
- **Interface pollution**: Go's convention is to define interfaces on the consumer side, not the producer side — the opposite of Java. This keeps interfaces small and focused. (Source: [[2026-04-06-100-go-mistakes]])
- Getters/setters are considered an anti-pattern in Go — they create shallow modules that expose implementation without adding value (Source: [[2026-04-06-100-go-mistakes]])

### Merrilin: Architecture as API
- The two-lane sync architecture hides sophisticated distributed state management behind a simple user abstraction: "your data is everywhere"
- All sync keyed by SHA-256 file hash — callers never deal with internal IDs or conflict resolution (Source: [[2026-04-06-merrilin-local-sync]])

### Kubernetes Gateway API: Extensible Standards
- The [[kubernetes-gateway-api]] solves the "lowest common denominator" problem: the core API (Gateway, HTTPRoute) is general-purpose and portable; implementation-specific features (rate limiting, auth) are added via **[[policy-attachment]]** without modifying the core
- [[envoy-gateway]] reduces hundreds of lines of raw Envoy config to a few lines of policy YAML — a concrete example of [[pull-complexity-downwards]]
- The escape hatch (EnvoyPatchPolicy) is deliberately risky and disabled by default — the design nudges users toward the clean API, reserving raw access for edge cases (Source: [[2026-04-06-envoy-gateway-extensions]])

### OAuth 2.1: Security Through Role Separation
- OAuth's four-role architecture (resource owner, client, auth server, resource server) is information hiding at the protocol level — the access token is the abstraction boundary
- The evolution from 2.0 to 2.1 removed insecure features (Implicit grant, password grant) rather than patching them — [[define-errors-out-of-existence]] applied to a security protocol
- The auth server encapsulates all user authentication logic (MFA, passwordless, etc.) — clients are completely auth-agnostic. A textbook [[deep-modules]] design. (Source: [[2026-04-06-oauth-2-1]])

## Key Tension

Ousterhout advocates making classes **slightly larger** to improve information hiding. Go culture tends toward small, focused interfaces. Both arrive at "hide complexity from callers" but disagree on the unit size. The reconciliation: it's about interface simplicity, not code size.

## Related Concepts

- [[deep-modules]], [[information-hiding]], [[general-purpose-modules]]
- [[functional-options-pattern]]
- [[pull-complexity-downwards]]
- [[kubernetes-gateway-api]], [[policy-attachment]]
