---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-100-go-mistakes]
---

# Functional Options Pattern

## Definition

A Go API design pattern for handling optional configuration. Instead of config structs or builder patterns, a constructor accepts variadic functions (`...Option`) that each modify the internal config. Popularized by Dave Cheney and Rob Pike.

## Key Information

### The Problem

How to create an object with many optional parameters in Go? Common approaches and their tradeoffs:

1. **Multiple constructors** (`NewServer`, `NewServerWithTimeout`, ...) — explodes combinatorially
2. **Config struct** — forces callers to construct a separate struct; unclear which fields are required vs optional; zero values are ambiguous (is `0` an explicit setting or "use default"?)
3. **Builder pattern** — works but requires a mutable intermediate object and deferred error handling

(Source: [[2026-04-06-100-go-mistakes]])

### The Solution

```go
type Option func(*options)

func WithPort(port int) Option {
    return func(o *options) { o.port = port }
}

func WithTimeout(timeout time.Duration) Option {
    return func(o *options) { o.timeout = timeout }
}

func NewServer(addr string, opts ...Option) (*Server, error) {
    cfg := defaultOptions()
    for _, opt := range opts {
        opt(&cfg)
    }
    // use cfg...
}
```

Usage: `NewServer("localhost", WithPort(8080), WithTimeout(5*time.Second))`

(Source: [[2026-04-06-100-go-mistakes]])

### Benefits

- **Sensible defaults**: unspecified options get default values automatically
- **Clean API**: common case is `NewServer("localhost")` with no options
- **Extensible**: adding a new option doesn't break existing callers
- **Self-documenting**: `WithTimeout(5*time.Second)` reads as natural language
- **Validation**: each option function can validate its own input

(Source: [[2026-04-06-100-go-mistakes]])

## Relations

- Exemplifies: [[deep-modules]] (simple interface, powerful configuration hidden behind it)
- Go-specific alternative to: builder pattern, config structs
- Related: [[general-purpose-modules]] (common case stays simple)
