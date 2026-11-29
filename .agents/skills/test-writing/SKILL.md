---
name: test-writing
description: Add or revise maintainable regression tests. Use when deciding whether a change needs a committed test, choosing test scope, or reducing flaky or slow coverage.
---

# Write regression tests

## Decide what to keep

1. Read the repository's testing guidance and the closest existing tests. Identify the behavior that previously failed or could regress and the existing coverage for it.
2. Add or revise a test when the user or repository requires coverage, or when an existing test would miss a concrete regression. Extend the closest useful test when it can cover the behavior cleanly.
3. Use the smallest test that exercises the relevant contract or normal entry point. Assert the observable result. Use existing test helpers and the smallest meaningful fixture.

## Keep the suite fast and repeatable

- Keep setup concise, state isolated, and assertions focused. Use deterministic inputs and existing fakes or fixtures for dependencies that make the test unreliable.
- Keep disposable smoke checks, exploratory scripts, and their artifacts outside the tracked suite. Report their result as verification.
- Keep heavyweight end-to-end tests, cases that materially increase CI runtime, and tests that cannot run reliably out of commits. When behavior spans layers, prefer a focused integration test that exercises the relevant boundary.
- Tell the user before introducing a new test dependency, large fixture, or materially heavier test workflow. Explain what regression it covers and what it adds to maintenance or CI.

## Verify

Run the focused test with the normal repository command. For a bug fix, confirm it catches the reported regression when the earlier behavior can be reproduced safely. Check the final diff for temporary test files or outputs.
