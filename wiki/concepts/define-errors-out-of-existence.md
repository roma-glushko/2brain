---
type: concept
created: 2026-04-06
updated: 2026-04-06
sources: [2026-04-06-philosophy-of-software-design]
---

# Define Errors Out of Existence

## Definition

The best way to eliminate exception handling complexity is to define APIs so that there are no exceptions to handle. By subtly redefining what an operation does, error conditions can often be made to disappear. The overall goal: reduce the number of places where exceptions must be handled.

## Key Information

### Why Exceptions Are So Costly

- Exception handling code is inherently harder than normal-case code
- It creates opportunities for secondary exceptions (cascading failures)
- Language support is verbose and clutters code
- Exception handling code is rarely executed, so bugs hide in it
- More than 90% of catastrophic failures in distributed systems are caused by incorrect error handling (Yuan et al., 2014)

(Source: [[2026-04-06-philosophy-of-software-design]])

### Technique 1: Define Errors Out of Existence

Redefine the operation so the error case becomes a normal case:
- **Tcl `unset`**: Instead of "delete a variable" (error if it doesn't exist), redefine as "ensure a variable no longer exists" (always succeeds)
- **Unix file deletion**: Instead of failing when a file is open, mark for deletion and let processes finish — defines away two error types
- **Java `substring`**: Instead of throwing IndexOutOfBoundsException for out-of-range indices, return whatever characters overlap the range (Python does this)

(Source: [[2026-04-06-philosophy-of-software-design]])

### Technique 2: Exception Masking

Handle exceptional conditions at a low level so higher levels are unaware:
- **TCP**: Masks packet loss by resending within the protocol implementation
- **NFS**: Clients retry requests silently until server recovers — applications just hang rather than crash

(Source: [[2026-04-06-philosophy-of-software-design]])

### Technique 3: Exception Aggregation

Handle many exceptions with a single piece of code rather than individual handlers:
- In web servers, let all parameter/validation exceptions propagate to a single top-level handler that generates error responses
- **RAMCloud**: Promotes small errors (corrupted object) into larger ones (server crash) to reuse the crash recovery mechanism

(Source: [[2026-04-06-philosophy-of-software-design]])

### Technique 4: Just Crash

For rare, unrecoverable errors (out of memory, I/O errors, internal inconsistencies), crash the application with a clear error message. Simpler than attempting recovery that probably won't work anyway. (Source: [[2026-04-06-philosophy-of-software-design]])

### Design Special Cases Out of Existence

The same principle applies beyond exceptions. Example: instead of tracking whether a text selection exists (requiring null checks everywhere), always have a selection — sometimes empty. The empty case naturally produces correct results (deleting 0 characters, copying 0 bytes). (Source: [[2026-04-06-philosophy-of-software-design]])

### Overall: The Best Way to Reduce Bugs Is to Make Software Simpler

(Source: [[2026-04-06-philosophy-of-software-design]])

## Relations

- Application of: [[pull-complexity-downwards]]
- Produces: [[deep-modules]] (fewer exceptions = simpler interface)
- Related: [[general-purpose-modules]] (general semantics naturally handle more cases)
