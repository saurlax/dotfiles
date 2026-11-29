# Avoid Defensive Programming

- Assume documented invariants within trusted code. Validate untrusted input at the boundary and enforce authorization and data integrity where they belong.
- Handle failure modes supported by the contract or a concrete execution path. Let unexpected failures surface through the established error-handling path. Avoid catch-all exception handling, silent defaults, and retries that hide defects or duplicate side effects.
- Add a guard, fallback, abstraction, or retry when it addresses a specific requirement or failure mode. For example, validate a request once at the boundary unless a downstream layer has its own independent trust boundary.
- Preserve behavior existing callers rely on, including supported legacy data. When a change affects writes, retries, or concurrency, verify the relevant failure and recovery paths.

## Examples

- **Duplicate checks.** Validate a request field at the public boundary and pass a value that satisfies that contract to internal functions. Add another check when a caller can enter through a separate trust boundary or the value can become invalid.
- **Unexpected errors.** Handle a documented “resource missing” response where it has product meaning. Route unexpected errors through the application's normal error handling so they remain visible.
- **Retries.** Retry a transient read when the caller can tolerate the delay. Before retrying a write, establish how the system recognizes a duplicate or determines whether the first attempt succeeded.
- **Legacy data.** Keep compatibility logic when the repository supports records written by an earlier version. Establish where that compatibility belongs and test the affected read or write path.
