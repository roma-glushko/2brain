---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Different Layer, Different Abstraction

## Definition

In a well-designed system, each layer provides a different abstraction from the layers above and below it. If adjacent layers have similar abstractions, it's a red flag suggesting a problem with the class decomposition.

## Key Information

### Pass-Through Methods

The most common symptom. A pass-through method does little except invoke another method with a similar or identical signature. This makes classes shallower and creates unnecessary dependencies. Solutions:
- Expose the lower-level class directly to callers
- Redistribute functionality between classes
- Merge the classes

(Source: [[2026-04-06-philosophy-of-software-design]])

### When Interface Duplication Is OK

- **Dispatchers**: Methods that select which of several other methods to invoke based on arguments
- **Multiple implementations of the same interface**: e.g., different disk drivers with the same API. Each provides useful, distinct functionality.

(Source: [[2026-04-06-philosophy-of-software-design]])

### Decorators (Wrappers)

Decorators add functionality to an existing object with a similar API. They tend to be shallow — lots of boilerplate for little new functionality. Before creating a decorator, consider:
- Adding the functionality directly to the underlying class
- Merging with the use case
- Merging with an existing decorator
- Implementing as an independent stand-alone class

(Source: [[2026-04-06-philosophy-of-software-design]])

### Pass-Through Variables

Variables passed through a long chain of methods where intermediate methods don't use them. Solutions:
- Store in a shared object accessible to both endpoints
- Use a **context object** — a single object storing all application-wide global state, passed via constructors and stored as instance variables

(Source: [[2026-04-06-philosophy-of-software-design]])

### Interface vs Implementation

A class's interface should normally be different from its implementation representation. If they're the same, the class likely isn't very deep. Example: a text class storing lines internally should offer a character-oriented (not line-oriented) interface. (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Detects: shallow modules, unnecessary layers
- Related: [[deep-modules]], [[information-hiding]]
- Red flags: pass-through methods, decorators, pass-through variables
