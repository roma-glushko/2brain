---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Code Obviousness

## Definition

Code is obvious when a reader can quickly understand its behavior without much thought, and their first guesses are correct. Obviousness is in the mind of the reader — if a reader says it's not obvious, it isn't, regardless of how clear it seems to the writer.

## Key Information

### What Makes Code More Obvious

- **Good names**: Precise, meaningful names that clarify behavior (see [[choosing-names]])
- **Consistency**: Familiar patterns readers can recognize instantly (see [[consistency-in-software]])
- **Judicious whitespace**: Blank lines between logical blocks, spaces within expressions, indented parameter docs
- **Comments**: Compensate when code can't be made obvious on its own

(Source: [[2026-04-06-philosophy-of-software-design]])

### What Makes Code Less Obvious

- **Event-driven programming**: Control flow is indirect (via registered handlers); document when each handler is invoked
- **Generic containers**: `Pair<Integer, Boolean>` hides meaning behind `.getKey()` and `.getValue()` — define specific types instead
- **Mismatched declaration and allocation types**: `List<Message> = new ArrayList<Message>()` misleads readers
- **Code violating expectations**: e.g., a constructor that spawns background threads — the program doesn't exit when `main` returns. Document nonobvious behavior.

(Source: [[2026-04-06-philosophy-of-software-design]])

### Three Ways to Ensure Readers Have Needed Information

1. **Reduce information needed**: Use abstraction, eliminate special cases
2. **Leverage existing knowledge**: Follow conventions, conform to expectations
3. **Present information explicitly**: Good names, strategic comments

(Source: [[2026-04-06-philosophy-of-software-design]])

### Code Reviews as Obviousness Test

The best way to determine if code is obvious is through code reviews. If a reviewer says it's not obvious, investigate why and clarify with better comments or code — don't argue. (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Goal of: [[choosing-names]], [[consistency-in-software]], [[comments-as-design-tool]]
- Opposite of: obscurity (a root cause of [[complexity]])
- Design for ease of reading, not ease of writing
