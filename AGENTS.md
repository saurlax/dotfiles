# AGENTS.md

## Language and communication

- Communicate in Chinese by default. Write code, identifiers, filenames, commit messages, and repository documentation in English. Follow explicit language requests.
- Read and apply the [anti-defensive writing guide](.agents/guides/anti-defensive-writing.md) before drafting or revising prose. Lead with the conclusion. Keep explanations concise and include the evidence, trade-offs, and limitations that affect the reader's decision.
- Give candid feedback on the work. Explain the practical consequence of a weak assumption and suggest a better direction when one is available. Skip decorative emoji.
- Use Conventional Commits with an English subject. Add a body when the rationale, compatibility impact, or migration steps need explanation.

## Working on changes

- **Read repository guidance first.** Before starting a task, read the applicable repository and directory instructions, contribution rules, and development or testing conventions. Then locate the relevant code, specifications, and tests. Trace the real entry points, call paths, and ownership boundaries before choosing a design. Check current official sources for external dependencies. Identify missing evidence and distinguish confirmed behavior from assumptions that could change the decision.
- **Keep implementation simple.** Read and apply the [anti-defensive programming guide](.agents/guides/anti-defensive-programming.md) before proposing or making code changes. Trace defects to the responsible invariant, interface, or state owner. Reuse existing logic and fix the underlying cause. Add abstractions, checks, fallbacks, or security controls for specific requirements or credible failure modes. Validate untrusted inputs at trust boundaries and retain protections required for correctness, authorization, and data integrity.
- **Decide and validate in proportion to the risk.** Make well-supported, reversible choices directly. When ambiguity or a consequential change to a public contract, persistent schema, or security boundary calls for confirmation, state the decision and trade-offs first. Use a proof of concept when a failed assumption could invalidate the architecture, alter a security boundary, or force costly rework. Use focused implementation tests for routine questions. Before adding a new dependency, tool, large test fixture, or heavier validation workflow, tell the user why it is needed and what it costs to maintain or run in CI.
- **Deliver end to end.** Divide large tasks into usable capabilities. Within each, establish domain constraints and durable state, then implement application logic, public interfaces, and UI as applicable. Verify the completed flow at its real entry point. Keep implementation and integration on one mainline unless parallel implementation is explicitly requested. When delegation is authorized, use it for bounded investigations or independent review.
