---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Pull Complexity Downwards

## Definition

When unavoidable complexity exists, it is better for a module's developer to handle it internally than to push it onto users. It is more important for a module to have a simple interface than a simple implementation. Most modules have more users than developers, so it's better for the developers to suffer than the users.

## Key Information

### The Temptation

Developers naturally want to solve the easy parts and punt the hard ones to callers — throwing exceptions, exposing configuration parameters, requiring callers to assemble components manually. This amplifies complexity because many people must deal with the problem instead of just one. (Source: [[2026-04-06-philosophy-of-software-design]])

### Configuration Parameters: A Common Anti-Pattern

Configuration parameters are a classic case of pushing complexity upward. They provide an easy excuse to avoid determining the right behavior. In many cases:
- Users can't determine better values than the system could compute automatically
- The right values could be determined dynamically with a little extra implementation work
- Parameters become outdated as operating conditions change

Avoid configuration parameters when possible. If needed, compute reasonable defaults automatically. (Source: [[2026-04-06-philosophy-of-software-design]])

### When NOT to Pull Down

Use discretion — this can be overdone. Pull complexity down when:
- (a) It's closely related to the class's existing functionality
- (b) It simplifies many callers elsewhere
- (c) It simplifies the class's interface

Don't pull down if it would introduce information leakage (e.g., UI knowledge in a text class). (Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Produces: [[deep-modules]]
- Related: [[define-errors-out-of-existence]] (errors are a form of complexity to pull down)
- Opposite of: configuration parameter proliferation, throwing exceptions upward
