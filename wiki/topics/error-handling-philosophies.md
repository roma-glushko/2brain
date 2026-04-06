---
type: topic
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design, 2026-04-06-100-go-mistakes]
---

# Error Handling Philosophies

Two opposing approaches to error complexity — and how they share the same goal.

## The Divide

### Ousterhout: Define Errors Out of Existence
- Redefine operations so error cases become normal cases: "ensure variable doesn't exist" instead of "delete variable" (always succeeds)
- Use **exception masking** (handle at low level so callers are unaware), **exception aggregation** (single handler for many errors), or **just crash** for unrecoverable errors
- The argument: more than 90% of catastrophic failures in distributed systems are caused by incorrect error handling. Fewer error paths = fewer bugs.
- (Source: [[2026-04-06-philosophy-of-software-design]])

### Go: Make Errors Explicit and First-Class
- Errors are values, not exceptions. Every function that can fail returns an `error`.
- **Don't panic**: panics are for programmer errors, not runtime conditions
- Wrap errors with `%w` for the chain; use `errors.Is`/`errors.As` — never compare error strings
- Handle errors once, at the right level — don't log and return (double handling)
- (Source: [[2026-04-06-100-go-mistakes]])

## Common Ground

Despite opposite mechanisms, both approaches share the same goal: **reduce the number of places where errors must be handled**.

| Principle | Ousterhout | Go |
|-----------|-----------|-----|
| Reduce error sites | Redefine API so errors can't happen | Handle once at the right level; don't double-handle |
| Default behavior | Operations should "do the right thing" without being asked | Sensible defaults via functional options |
| Error propagation | Mask at low level or aggregate at top level | Wrap and propagate; let caller with context decide |
| Unrecoverable errors | Just crash | Don't panic (but crash is OK for truly fatal cases like OOM) |

## The Practical Synthesis

- **At the API boundary**: define errors out of existence when you can (e.g., substring with out-of-range indices returns empty, not an exception)
- **Inside the system**: Go's explicit errors make the flow visible and debuggable
- **At the top level**: aggregate errors into a single handler (Go's `errgroup`, web server dispatch pattern)
- **For rare catastrophic failures**: just crash with a clear message

## Related Concepts

- [[define-errors-out-of-existence]]
- [[pull-complexity-downwards]] (error masking is a form of pulling complexity down)
- [[deep-modules]] (fewer exceptions = simpler interface)
