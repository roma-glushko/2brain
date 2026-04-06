---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Complexity

## Definition

Complexity is anything related to the structure of a software system that makes it hard to understand and modify. It is defined practically — if a system is hard to understand and modify, it is complex; if it is easy, it is simple. Complexity is determined by the most common activities developers perform.

## Key Information

### Formula

The overall complexity of a system (C) is the sum of each part's complexity (c_p) weighted by the fraction of time developers spend on that part (t_p): C = Σ c_p × t_p. This means isolating complexity is almost as good as eliminating it. (Source: [[2026-04-06-philosophy-of-software-design]])

### Three Manifestations

1. **Change Amplification**: A seemingly simple change requires many code modifications across the system. Caused primarily by dependencies.
2. **Cognitive Load**: The amount of information a developer must know to complete a task. More code can actually be simpler if it reduces cognitive load.
3. **Unknown Unknowns**: It's unclear what code needs to be modified or what information is needed. This is the worst manifestation — you don't even know what you don't know.

(Source: [[2026-04-06-philosophy-of-software-design]])

### Two Root Causes

1. **Dependencies**: When code cannot be understood or modified in isolation. Dependencies are fundamental and unavoidable, but should be minimized and made obvious.
2. **Obscurity**: When important information is not obvious. Often caused by poor documentation, but also a design problem — simpler designs need less documentation.

(Source: [[2026-04-06-philosophy-of-software-design]])

### Key Property: Incremental Accumulation

Complexity is not caused by a single catastrophic decision. It accumulates through hundreds of small dependencies and obscurities over time. Each individually seems acceptable, but collectively they make the system unmanageable. This makes it critical to adopt a "zero tolerance" approach. (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Addressed by: [[deep-modules]], [[information-hiding]], [[strategic-vs-tactical-programming]]
- Reduced by: [[define-errors-out-of-existence]], [[consistency-in-software]], [[code-obviousness]]
- Detected via: red flags (shallow modules, information leakage, temporal decomposition, etc.)

## Open Questions

- How to precisely measure complexity in practice beyond intuition?
- What are the boundaries where complexity isolation breaks down?
