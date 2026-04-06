---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Deep Modules

## Definition

A deep module is one that provides powerful functionality behind a simple interface. The best modules have interfaces that are much simpler than their implementations. Depth measures the cost-benefit ratio of a module: the benefit is its functionality, and the cost is its interface complexity.

## Key Information

- Visualize a module as a rectangle: the top edge is the interface (width = complexity), the area is the functionality. Deep modules are tall and narrow at the top. (Source: [[2026-04-06-philosophy-of-software-design]])
- **Shallow modules** are the opposite: they have complex interfaces relative to the functionality they provide. They don't help manage complexity because the cost of learning the interface negates the benefit.
- The "classes should be small" dogma leads to **classitis** — many shallow classes that increase system-wide complexity through interface proliferation. (Source: [[2026-04-06-philosophy-of-software-design]])

### Classic Examples

- **Unix file I/O**: Only 5 system calls (open, read, write, lseek, close) hide tens of thousands of lines of implementation dealing with disk management, caching, permissions, device drivers, etc. (Source: [[2026-04-06-philosophy-of-software-design]])
- **Garbage collectors**: Zero-interface modules that silently reclaim memory, removing complexity from every other part of the system. (Source: [[2026-04-06-philosophy-of-software-design]])

### Counter-Example

- **Java I/O**: Opening a file requires creating FileInputStream, BufferedInputStream, and ObjectInputStream separately. Buffering should be the default, not a separate concern. This is classitis. (Source: [[2026-04-06-philosophy-of-software-design]])

### Design Guideline

Interfaces should be designed to make the most common usage as simple as possible. Provide sensible defaults. Let rare use cases be handled through optional mechanisms that most users never need to learn about. (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Enabled by: [[information-hiding]], [[pull-complexity-downwards]]
- Measured by: interface comments — if the comment must describe most of the implementation, the module is shallow
- Related: [[general-purpose-modules]] (general-purpose interfaces tend to be deeper)
- Opposite: shallow modules, classitis
