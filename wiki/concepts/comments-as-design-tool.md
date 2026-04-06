---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Comments as a Design Tool

## Definition

Comments are not just documentation — they are a critical design tool. Writing comments first (before implementation) forces you to think about abstractions, improves design quality, and ensures documentation is never neglected.

## Key Information

### Why Comments Matter

- Comments are the only way to fully capture abstractions. Without them, you can't hide complexity — readers must read implementation code.
- Good comments reduce cognitive load and eliminate unknown unknowns
- Comments provide information at a different level of detail than code: either more abstract (intuition) or more precise (exact semantics)

(Source: [[2026-04-06-philosophy-of-software-design]])

### The Four Excuses (Debunked)

1. **"Good code is self-documenting"** — Code can't express informal interface aspects, rationale, or abstract descriptions
2. **"I don't have time"** — Comments add ~10% to development time at most, and pay for themselves quickly
3. **"Comments get out of date"** — Keep comments near code, avoid duplication, review diffs before committing
4. **"Comments I've seen are worthless"** — Most comments are bad because they repeat the code. Good comments describe things NOT obvious from the code.

(Source: [[2026-04-06-philosophy-of-software-design]])

### Write Comments First

1. Write the class interface comment
2. Write method interface comments and signatures (empty bodies)
3. Iterate until the structure feels right
4. Write instance variable declarations and comments
5. Fill in method bodies, adding implementation comments as needed

Benefits: better comments, better designs (comments serve as a canary for complexity), and it's more fun. (Source: [[2026-04-06-philosophy-of-software-design]])

### Comments as Complexity Canary

- If a method's interface comment must describe most of the implementation → the method is shallow
- If a variable needs a long comment to explain → the variable decomposition might be wrong
- If it's hard to write a simple, complete comment → the design probably has a problem

(Source: [[2026-04-06-philosophy-of-software-design]])

### Comment Categories

1. **Interface comments**: Define abstractions (class purpose, method behavior, args, return values, side effects, preconditions, exceptions)
2. **Data structure member comments**: Describe what the variable represents (nouns, not verbs)
3. **Implementation comments**: Describe what the code does and why (not how), at a higher level than the code
4. **Cross-module comments**: Document design decisions affecting multiple modules. Use a central `designNotes` file with references from code.

(Source: [[2026-04-06-philosophy-of-software-design]])

### Key Rules

- Use different words in the comment than in the name being documented
- Lower-level comments add precision (units, boundaries, null meaning, invariants)
- Higher-level comments enhance intuition (overall purpose, reasoning)
- Keep comments near the code; avoid duplication; check diffs before committing

(Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Design practice from: [[strategic-vs-tactical-programming]]
- Evaluates quality of: [[deep-modules]], [[information-hiding]]
- Related: [[choosing-names]] (names are a form of documentation)
