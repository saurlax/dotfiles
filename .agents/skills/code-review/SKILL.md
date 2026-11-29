---
name: code-review
description: Review code changes for material defects or audit repository consistency, specification conformance, and obsolete paths. Use for requested reviews or changes with meaningful correctness or integration risk.
---

# Code Review

For a repository or revision-range consistency audit, follow [the audit guide](references/repository-consistency.md). Use its scope and evidence rules and apply the severity and reporting rules below. For findings about validation, retry, or error handling, consult the [programming guide](../../guides/anti-defensive-programming.md) when available.

For a change review, review the supplied change as an independent reader. Establish the base and candidate before evaluating findings. Use the user's stated base when provided. For a pull request, use its target and candidate diff. For uncommitted work, include the staged and unstaged changes relevant to the request and inspect relevant new files.

Apply existing requirements and settled design decisions. Verify candidate behavior through code, tests, and available reproduction evidence. Keep the review read-only unless the user also requests fixes or publication.

## When to Request Independent Review

- Request independent review when the user asks for it, when a material change affects architecture, public contracts, permissions, persistent state, concurrency, recovery, or interactions between components, or when a specific uncertainty benefits from a second assessment.
- Base the decision on risk. Routine documentation, formatting, generated files, mechanical renames, straightforward test edits, and small fixes with focused coverage generally need targeted verification.
- Default to reviewing the diff and the invariants it directly touches. Request architectural depth when the change crosses a consequential boundary or the design itself is in question.
- Give the reviewer the exact diff or files, the intended behavior, affected boundaries and invariants, the requested depth, and any concrete question to resolve.

## How to Review

1. Establish intended behavior, scope, and the invariants that must hold. Read the diff first, then consult the surrounding implementation, specifications, and tests needed to evaluate it.
2. Trace the affected inputs, state changes, side effects, and error paths. Examine permissions, persistence, concurrency, recovery, performance, or observability when the change reaches those areas.
3. Verify each potential issue against the code and expected behavior. Identify a credible trigger and resulting impact. Stop once the affected paths and constraints have been covered.

## What Qualifies as a Finding

- In a change review, report issues the change introduces, makes materially worse, or must address to deliver the requested behavior. In a full audit, assess established defects in the requested scope even when they predate the target revision. For every finding, establish a concrete trigger, a meaningful effect, a connection to the change, and a proportionate remedy.
- Raise an existing defect when the change worsens it or starts relying on the broken behavior. Keep speculative risks, preferences, cosmetic issues, and unrelated refactors out of the findings.
- Treat review feedback as evidence to check. Confirm each finding against the code, specification, and tests before applying a fix. Explain disagreements when they materially affect correctness, scope, or the outcome.

## Severity and Reporting

| Priority | Use when |
| --- | --- |
| P0 | An exploitable security defect, data loss or corruption, an outage, or a critical workflow failure requires immediate action and has no reasonable workaround. |
| P1 | A verified, high-impact problem in core behavior, architecture, reliability, permissions, data integrity, or a critical workflow must be fixed before merge. |
| P2 | A concrete, non-blocking issue introduced or worsened by the change has a credible trigger and meaningful cost. |
| P3 | A bounded optional improvement has a clear benefit. Include it only when the review calls for optional improvements or exhaustive feedback. |

- List findings in severity order. Give the file and line, triggering conditions, observed or demonstrable effect, why the change causes or worsens it, and the smallest appropriate fix.
- Use **Discussion Needed** for a material unresolved decision about intended behavior, scope, architecture, or merge readiness. State the decision, the available evidence, and what depends on it.
- A review can finish with zero findings. Report that outcome directly. Mention a remaining verification gap only if it materially changes confidence in the result. Keep praise, narration, and generic recommendations out of the findings.

## Applying review findings

- Use P0 and P1 only when the evidence establishes the severity and its consequences. A missing test warrants a finding when the review can name a specific regression risk. Keep optional work out of merge requirements.
- An architectural review still follows the affected design, contracts, and invariants. Expand the scope when evidence connects another component to the change.
- Confirm findings independently before fixing them. Keep each repair within the reviewed change unless the user expands the scope. Reopen a clean review when the diff or evidence materially changes.
