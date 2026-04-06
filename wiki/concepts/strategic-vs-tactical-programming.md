---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Strategic vs Tactical Programming

## Definition

Two opposing mindsets for approaching software development. **Tactical programming** focuses on getting features working quickly, accepting complexity shortcuts. **Strategic programming** treats design quality as the primary goal, investing time to keep the system clean.

## Key Information

### Tactical Programming

- Primary focus: make it work as fast as possible
- Introduces small complexities with each task — "just this once" compromises
- Leads to the **tactical tornado**: a programmer who ships fast but leaves a trail of destruction that others must clean up
- Once started, very hard to reverse — complexity accumulates and refactoring seems impossible
- Example: Facebook's original "Move fast and break things" culture — eventually changed to "Move fast with stable infrastructure"

(Source: [[2026-04-06-philosophy-of-software-design]])

### Strategic Programming

- Primary goal: produce a great design that makes future changes easy
- Requires an **investment mindset**: spend ~10–20% of development time on design improvements
- Investments are both **proactive** (trying multiple designs, writing good documentation) and **reactive** (fixing design problems as they're discovered)
- The initial 10–20% slowdown is quickly recovered as the cleaner design accelerates future work
- Companies like Google and VMware succeeded with strategic approaches while Facebook proved tactical works too — but strategic is more enjoyable

(Source: [[2026-04-06-philosophy-of-software-design]])

### When Modifying Existing Code

The strategic mindset applies equally to changes: resist the "smallest possible change" temptation. After each change, the system should look as if it were designed from the start with that change in mind. Every modification is an opportunity to improve the design. (Source: [[2026-04-06-philosophy-of-software-design]])

### Key Insight

Good engineers are expensive but worth it — they care about design. If your codebase degrades, it becomes harder to recruit good engineers, creating a downward spiral. (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Motivates: [[deep-modules]], [[design-it-twice]]
- Related: [[complexity]] (tactical programming causes incremental complexity)
- Application: [[comments-as-design-tool]] (writing comments first is a strategic practice)
