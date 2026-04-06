---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-100-go-mistakes]
---

# CPU Cache Awareness

## Definition

Writing code with an understanding of how CPU caches work — cache lines, spatial/temporal locality, and their impact on performance. A cache miss fetches data from DRAM, costing hundreds of instruction cycles. In many programs, cache misses dominate overall performance more than computation.

## Key Information

### Cache Lines

- CPUs don't fetch individual bytes from memory; they fetch **cache lines** (typically 64 bytes)
- Accessing one element of a struct or array pulls the entire cache line into L1 cache
- **Spatial locality**: accessing data near recently accessed data is fast (same cache line)
- **Temporal locality**: re-accessing recently accessed data is fast (still in cache)

(Source: [[2026-04-06-100-go-mistakes]])

### Struct Layout: Slice of Structs vs Struct of Slices

- **Slice of structs** (`[]Point`): each Point's fields are contiguous — good spatial locality when accessing all fields of each point
- **Struct of slices** (`Xs []float64, Ys []float64`): each coordinate array is contiguous — good when accessing only one field across all points
- Choose layout based on access patterns

(Source: [[2026-04-06-100-go-mistakes]])

### False Sharing

When two goroutines write to different variables that share the same cache line, each write invalidates the other's cached copy, causing constant cache-line bouncing. Fix: pad structs so frequently written fields land on separate cache lines.

(Source: [[2026-04-06-100-go-mistakes]])

### Data Alignment

Struct field ordering in Go (and C/C++) affects padding and total memory size. Compilers insert padding to align fields to their natural alignment. Reordering fields from largest to smallest can reduce struct size significantly.

(Source: [[2026-04-06-100-go-mistakes]])

### Practical Advice

- Use `struct` field ordering to maximize spatial locality and minimize padding
- In concurrent code, separate frequently written fields onto different cache lines
- Measure with benchmarks and `pprof` before optimizing — intuitions about cache performance are often wrong
- Store structs in arrays directly (not pointers to structs) to keep data contiguous

(Source: [[2026-04-06-100-go-mistakes]])

## Relations

- Performance chapter in [[2026-04-06-philosophy-of-software-design]] advocates the same approach: use basic knowledge of what's expensive to choose "naturally efficient" designs
- Related: [[concurrency-vs-parallelism]] (false sharing is a concurrency-specific cache problem)
- Tools: Go's `pprof`, `perf`, and benchmarks for measuring cache effects
