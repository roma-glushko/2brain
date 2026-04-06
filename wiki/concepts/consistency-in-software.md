---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Consistency in Software

## Definition

Similar things should be done in similar ways, and dissimilar things in different ways. Consistency creates **cognitive leverage**: once you learn how something works in one place, you immediately understand other places using the same approach.

## Key Information

### Examples of Consistency

- **Names**: Consistent variable naming conventions (see [[choosing-names]])
- **Coding style**: Indentation, naming conventions, commenting rules
- **Interfaces**: Multiple implementations of the same interface (e.g., different I/O drivers)
- **Design patterns**: Recognized solutions (MVC, observer, etc.) provide instant familiarity
- **Invariants**: Properties always true about data structures (e.g., lines always end with newline)

(Source: [[2026-04-06-philosophy-of-software-design]])

### How to Ensure Consistency

1. **Document**: Create and publicize style guides and conventions
2. **Enforce**: Write automated checkers (linters, pre-commit hooks)
3. **When in Rome**: Look at existing code and follow its patterns
4. **Don't change existing conventions**: The value of consistency almost always exceeds the value of a "better" approach. Only change if you have significant new information AND will update all old uses.

(Source: [[2026-04-06-philosophy-of-software-design]])

### Taking It Too Far

Don't force dissimilar things into the same pattern. If something looks like X but isn't actually X, that destroys trust in the convention and creates bugs. Consistency only helps when developers can safely assume "if it looks like X, it is X." (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Contributes to: [[code-obviousness]]
- Related: [[choosing-names]], [[complexity]] (reduces cognitive load)
- Investment mindset: extra work to establish and maintain, but pays off in speed and fewer bugs
