---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-100-go-mistakes]
---

# Concurrency vs Parallelism

## Definition

**Concurrency** is about structure — dealing with multiple things at once by interleaving their execution. **Parallelism** is about execution — doing multiple things simultaneously on multiple processors. Concurrency is a property of the program; parallelism is a property of the runtime.

## Key Information

- Rob Pike's formulation: "Concurrency is about dealing with lots of things at once. Parallelism is about doing lots of things at once." (Source: [[2026-04-06-100-go-mistakes]])
- A concurrent program may run on a single core (interleaving) or multiple cores (parallel). Parallelism requires concurrency, but concurrency doesn't require parallelism.
- **Concurrency is not always faster**: goroutines have overhead (creation, scheduling, context switching). For CPU-bound tasks with small workloads, a sequential approach can be faster. For I/O-bound tasks, concurrency often helps even on a single core. (Source: [[2026-04-06-100-go-mistakes]])

### Go's Model

- **M:N scheduling**: Go multiplexes M goroutines onto N OS threads. Goroutines are lightweight (~2KB initial stack) and managed by the Go runtime, not the OS.
- **Channels vs mutexes**: channels for communication and ownership transfer between goroutines; mutexes for protecting shared state. The 2019 study on Docker/gRPC/Kubernetes found most blocking bugs come from channel misuse, not mutex misuse. (Source: [[2026-04-06-100-go-mistakes]])

### Data Races vs Race Conditions

Two related but distinct concepts:
- **Data race**: two goroutines access the same memory concurrently and at least one writes, without synchronization. Detectable with Go's `-race` flag.
- **Race condition**: program correctness depends on the relative timing of operations. Can exist even without data races (e.g., two goroutines correctly using a mutex but the outcome depends on which acquires it first).

(Source: [[2026-04-06-100-go-mistakes]])

## Relations

- Go's concurrency primitives (goroutines, channels): [[2026-04-06-100-go-mistakes]]
- Related distributed systems concepts: [[crdts]], [[hybrid-logical-clocks]] (coordination across devices)
- Performance implications: [[cpu-cache-awareness]] (false sharing between concurrent writers)
