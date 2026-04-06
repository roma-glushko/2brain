---
type: topic
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design, 2026-04-06-100-go-mistakes]
---

# Performance and Simplicity

Clean design and high performance are not opposing forces — they're usually the same thing.

## The Shared Insight

Both Ousterhout and Harsanyi agree: **simpler code tends to run faster**. Complicated code does extraneous or redundant work. Deep classes are more efficient than shallow ones because they get more work done per method call, with fewer layer crossings.

## Ousterhout: Design Around the Critical Path

- Use basic knowledge of what's expensive to choose "naturally efficient" designs
- Network round-trips (10–50µs datacenter), disk I/O (5–10ms), dynamic allocation, and cache misses are the expensive operations
- When optimizing: identify the critical path, imagine the **minimum code** needed for the common case, then design clean abstractions around that ideal
- The RAMCloud Buffer class was redesigned for 2x speedup while becoming 20% smaller and simpler
- (Source: [[2026-04-06-philosophy-of-software-design]])

## Go: Understand the Hardware

- **[[cpu-cache-awareness]]**: cache lines (64 bytes), spatial locality, struct layout (slice-of-structs vs struct-of-slices depending on access pattern)
- **False sharing**: concurrent writers on the same cache line thrash each other's caches — pad with cache-line alignment
- **Data alignment**: reorder struct fields largest-to-smallest to minimize padding
- **Escape analysis**: understand what allocates on stack vs heap; reduce heap allocations to ease GC pressure
- **Always measure first**: `pprof` for CPU/memory profiling, benchmarks with `-benchmem`, execution tracer for latency
- (Source: [[2026-04-06-100-go-mistakes]])

## The Process

Both sources prescribe the same workflow:

1. **Design for simplicity first** — clean code is usually fast enough
2. **Measure** — don't trust intuition about what's slow
3. **Optimize the critical path** — minimize code/allocations/cache misses for the common case
4. **Keep the design clean** — if an optimization adds complexity without measurable improvement, revert it

## Related Concepts

- [[cpu-cache-awareness]], [[deep-modules]]
- [[complexity]] (complicated code is slow code)
- [[strategic-vs-tactical-programming]] (investing in design pays off in performance too)
