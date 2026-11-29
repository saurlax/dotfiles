---
name: spec-writing
description: Write or revise technical specifications for accepted APIs, protocols, domain models, lifecycles, and compatibility contracts. Use when a decision changes what implementations or consumers can rely on.
---

# Write a technical specification

Identify the accepted decision, applicable requirements, and existing owner. When a material choice remains open, label it as a decision or proposal and state what would resolve it. Keep accepted contracts separate from working notes or competing alternatives.

- **Find the owner.** Read the nearest architecture or spec index and the section that defines the changed concept. Update that owner and repair related summaries and links. Use consistent names for states, identities, and versions across consumers.
- **Model representative flows.** Trace how each operation creates or changes state, which layer is authoritative, and what establishes completion. Give identity, revision, and compatibility axes independent names only when their semantics differ. Identify conceptual models and serialized formats explicitly.
- **Write conditions that can be checked.** Describe relevant inputs, outputs, ordering, state transitions, authority, and invariants. Include behavior for failure, retries, cancellation, or unknown outcomes when the operation exposes them. State security and compatibility requirements where they apply.
- **Choose the right representation.** Use a table for ownership or distinct failure outcomes and Mermaid for material lifecycle or interaction flows. Keep links to related contracts and put each rule with its owner. Scope implementation detail to what affects the contract.
- **Check consistency.** Search for conflicting terminology, stale references, ambiguous authority, and mismatches between prose, tables, and diagrams. Verify against the accepted decision and relevant code or tests. For a broader specification-to-code audit, use [code-review](../code-review/SKILL.md).

Use the [shared writing guide](../../guides/anti-defensive-writing.md). State what a result records and which evidence establishes completion when they are separate. Preserve strict constraints and security boundaries in precise language.
