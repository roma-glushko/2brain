---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Design It Twice

## Definition

For every major design decision, consider at least two or three alternatives before committing to one. Designing software is hard enough that your first idea is unlikely to be the best. Comparing alternatives teaches you what makes designs better or worse.

## Key Information

### Process

1. Sketch a few radically different approaches (even ones you think are bad)
2. List pros and cons of each, focusing on: ease of use for callers, simplicity of interface, generality, implementation efficiency
3. Choose the best, or combine features from multiple alternatives into a new design
4. If none are attractive, use the problems you identified to drive new designs

(Source: [[2026-04-06-philosophy-of-software-design]])

### Apply at Multiple Levels

- Module interfaces (the most critical)
- Implementation strategies within a module
- High-level system decomposition
- User-facing features

(Source: [[2026-04-06-philosophy-of-software-design]])

### Time Investment

For a class, 1–2 hours of design exploration. Trivial compared to days or weeks of implementation, and the better design more than pays for itself. (Source: [[2026-04-06-philosophy-of-software-design]])

### A Note on Smart People

Smart people often have their first idea accepted throughout their career, developing a habit of going with the first solution. Eventually problems get hard enough that this doesn't work. The best designers consider multiple options regardless of confidence. (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Supports: [[strategic-vs-tactical-programming]] (a key strategic practice)
- Improves: [[deep-modules]], [[general-purpose-modules]]
- Related: [[comments-as-design-tool]] (writing comments first helps evaluate designs)
