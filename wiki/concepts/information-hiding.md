---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Information Hiding

## Definition

The most important technique for achieving deep modules. Each module should encapsulate design decisions (data structures, algorithms, mechanisms) in its implementation, invisible to other modules through its interface. First described by David Parnas (1971).

## Key Information

### What to Hide

- How to store information in data structures and access it efficiently
- How to identify physical resources corresponding to logical abstractions
- How to implement protocols or algorithms
- How to schedule or manage system resources
- Lower-level details (page sizes, block sizes) and higher-level assumptions (most files are small)

(Source: [[2026-04-06-philosophy-of-software-design]])

### Two Benefits

1. **Simpler interfaces**: Module presents a more abstract, simplified view — reducing cognitive load
2. **Easier evolution**: Changes to hidden information affect only one module, with no external dependencies

(Source: [[2026-04-06-philosophy-of-software-design]])

### Information Leakage (Opposite)

Information leakage occurs when a design decision is reflected in multiple modules, creating dependencies. Types:
- **Interface leakage**: Information visible in the module's API (e.g., exposing internal data structures via getParams() returning a Map)
- **Back-door leakage**: Multiple modules share knowledge not visible in interfaces (e.g., two classes both knowing a file format). This is more pernicious because it's not obvious.

(Source: [[2026-04-06-philosophy-of-software-design]])

### Temporal Decomposition (Common Cause of Leakage)

Structuring code based on the order operations occur (read → modify → write as three classes) rather than grouping by knowledge. This scatters shared information across modules. Fix: focus on what knowledge is needed for each task, not when tasks occur. (Source: [[2026-04-06-philosophy-of-software-design]])

### Key Insight

Making classes slightly larger often improves information hiding — it brings together all code related to a particular capability. Private methods/variables help but are insufficient; getters and setters can expose as much as public fields. (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Core technique for: [[deep-modules]]
- Opposed by: information leakage, temporal decomposition
- Related: [[different-layer-different-abstraction]]
- Origin: David Parnas, "On the Criteria to be Used in Decomposing Systems into Modules" (1971)
