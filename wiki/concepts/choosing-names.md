---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Choosing Names

## Definition

Good names are a form of documentation and abstraction. They should create a clear image in the reader's mind of what the entity is (and isn't). Good names have two properties: **precision** and **consistency**.

## Key Information

### Precision

- Names should be specific enough that readers can guess the meaning without reading documentation
- Bad: `count` (count of what?), `blinkStatus` (what is blinking?), `result` (in a void method)
- Good: `getActiveIndexlets`, `cursorVisible`, `NOT_YET_VOTED`, `charIndex`/`lineIndex`
- If it's hard to find a good name → red flag that the entity may not have a clean design

(Source: [[2026-04-06-philosophy-of-software-design]])

### Consistency

Three requirements:
1. Always use the same name for the same purpose
2. Never use that name for a different purpose
3. The purpose must be narrow enough that all variables with the name behave the same

Use distinguishing prefixes for related variables: `srcFileBlock`, `dstFileBlock`. (Source: [[2026-04-06-philosophy-of-software-design]])

### The Block Bug

A distributed OS (Sprite) used `block` for both physical disk blocks and logical file blocks. This ambiguity caused a data corruption bug that took 6 months to find. Different names (`fileBlock` vs `diskBlock`) would have prevented it. (Source: [[2026-04-06-philosophy-of-software-design]])

### Short Names

Short names (i, j, n) are fine when scope is small and usage is visible at a glance. The greater the distance between declaration and use, the longer the name should be. Go style favoring very short names is controversial — readability is determined by readers, not writers. (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- A form of: documentation, abstraction
- Contributes to: [[code-obviousness]], [[consistency-in-software]]
- Detects design problems: "Hard to Pick Name" red flag
