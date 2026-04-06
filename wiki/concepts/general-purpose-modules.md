---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# General-Purpose Modules

## Definition

The principle that new modules should be **somewhat general-purpose**: the functionality reflects current needs, but the interface should be general enough to support multiple uses. The word "somewhat" is key — don't build something so general that it's difficult to use today.

## Key Information

### Why General-Purpose Interfaces Are Better

- They result in **simpler and deeper interfaces** with fewer methods
- They provide **cleaner separation between classes**, reducing information leakage
- They reduce **cognitive load** — developers learn a few methods that can be reused for many purposes
- They may save time in the future if the class is reused — but even if it's not reused, the simplicity is worth it

(Source: [[2026-04-06-philosophy-of-software-design]])

### Example: Text Editor

**Special-purpose API** (bad):
```java
void backspace(Cursor cursor);
void delete(Cursor cursor);
void deleteSelection(Selection selection);
```
Many shallow methods, each for one UI operation. Leaks UI abstractions into the text class.

**General-purpose API** (good):
```java
void insert(Position position, String newText);
void delete(Position start, Position end);
Position changePosition(Position position, int numChars);
```
Fewer, deeper methods that work for any text operation. The UI implements backspace by composing these primitives. (Source: [[2026-04-06-philosophy-of-software-design]])

### Self-Check Questions

1. What is the simplest interface that covers all my current needs?
2. In how many situations will this method be used? (Single use = red flag)
3. Is this API easy to use for my current needs? (Too much boilerplate = too general)

(Source: [[2026-04-06-philosophy-of-software-design]])

### Separation Principle

General-purpose code should be separated from special-purpose code. Lower layers tend to be more general-purpose, upper layers more special-purpose. Pull special-purpose code upward into higher layers. (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Produces: [[deep-modules]]
- Improves: [[information-hiding]]
- Related: [[different-layer-different-abstraction]]
- Guideline for: [[design-it-twice]]
