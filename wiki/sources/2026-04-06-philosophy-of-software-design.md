---
type: source
date: 2026-04-06
source: raw/books/a-philosophy-of-software-design/
tags: [software-design, complexity, architecture, modules, abstractions]
---

# Source: A Philosophy of Software Design (2nd Edition)

**Author:** [[john-ousterhout]]
**Published:** 2018 (2nd edition 2021)
**Origin:** Stanford CS 190 course on software design

## Key Points

- The fundamental challenge of software design is **managing complexity** — complexity is anything about a system's structure that makes it hard to understand and modify
- Complexity manifests as: change amplification, cognitive load, and unknown unknowns
- Complexity is caused by **dependencies** and **obscurity**, and it accumulates incrementally
- The best modules are **deep**: they provide powerful functionality behind simple interfaces
- **Information hiding** is the most important technique for achieving deep modules
- **Strategic programming** (investing 10–20% of time in design) beats **tactical programming** (just making it work) in the long run
- General-purpose interfaces tend to be simpler and deeper than special-purpose ones
- Errors and special cases should be **defined out of existence** whenever possible
- Comments should describe things not obvious from the code; write them first as a design tool
- Code should be **obvious** — the reader's first guess about behavior should be correct
- Clean design and high performance are compatible; simplicity usually makes systems faster

## Summary of Design Principles

1. Complexity is incremental: sweat the small stuff
2. Working code isn't enough
3. Make continual small investments to improve system design
4. Modules should be deep
5. Interfaces should make the most common usage as simple as possible
6. A module's interface matters more than its implementation simplicity
7. General-purpose modules are deeper
8. Separate general-purpose and special-purpose code
9. Different layers should have different abstractions
10. Pull complexity downward
11. Define errors (and special cases) out of existence
12. Design it twice
13. Comments should describe things not obvious from the code
14. Design for ease of reading, not ease of writing
15. Increments of development should be abstractions, not features

## Summary of Red Flags

- **Shallow Module**: interface isn't much simpler than implementation
- **Information Leakage**: a design decision reflected in multiple modules
- **Temporal Decomposition**: structure based on execution order, not information hiding
- **Overexposure**: API forces awareness of rarely used features
- **Pass-Through Method**: method does nothing except delegate to similar method
- **Repetition**: nontrivial code repeated over and over
- **Special-General Mixture**: special-purpose code mixed with general-purpose code
- **Conjoined Methods**: two methods too dependent to understand independently
- **Comment Repeats Code**: comment adds no information beyond the code
- **Implementation Documentation Contaminates Interface**: interface docs include implementation details
- **Vague Name**: name too imprecise to convey useful information
- **Hard to Pick Name**: difficulty naming suggests unclear design
- **Hard to Describe**: needing long documentation suggests complex interface
- **Nonobvious Code**: behavior can't be understood with a quick reading

## Key Quotes

> "Complexity is anything related to the structure of a software system that makes it hard to understand and modify."

> "The best modules are those whose interfaces are much simpler than their implementations."

> "If a system is hard to understand and modify, it is complex; if it is easy to understand and modify, it is simple."

> "Working code is not enough. The primary goal should be to produce a great design."

## Relationships to Other Sources

- Builds on David Parnas's 1971 paper "On the Criteria to be Used in Decomposing Systems into Modules" — the foundational work on information hiding
- Contrasts with "classes should be small" dogma from some OOP traditions
- Critiques test-driven development as encouraging tactical programming
- References the "Design Patterns" book (Gamma et al.) — useful but warns against over-application

## Derived Concepts

- [[complexity]]
- [[deep-modules]]
- [[information-hiding]]
- [[strategic-vs-tactical-programming]]
- [[define-errors-out-of-existence]]
- [[design-it-twice]]
- [[pull-complexity-downwards]]
- [[different-layer-different-abstraction]]
- [[general-purpose-modules]]
- [[code-obviousness]]
- [[comments-as-design-tool]]
- [[choosing-names]]
- [[consistency-in-software]]
