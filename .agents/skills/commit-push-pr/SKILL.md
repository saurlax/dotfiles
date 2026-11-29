---
name: commit-push-pr
description: Prepare focused Conventional Commits, push a branch, and open or update a GitHub pull request. Use when asked to commit, push, or hand off changes as a PR.
---

# Commit, push, and pull request

## Determine the handoff

- Complete the stages requested by the user. A commit-only request ends after commit. A push-only request may publish an existing commit. A request to open a PR includes the needed branch, commit, and push. Merging, requesting reviews, and running deployments require their own authorization.
- Reuse the branch and worktree associated with the task. Inspect branch status, staged and unstaged diffs, relevant new files, and the destination remote. Confirm materially ambiguous changes or destinations before publishing.
- For GitHub, verify the authenticated account, host, and repository against the intended remote. Reuse the appropriate existing credential and finish independent local work if remote authorization is missing.
- For a new PR, use a topic branch and confirm the target branch. Follow repository rules for protected branches and fork contributions.

## Validate and commit

- Follow the repository's checks. Reuse verified results while relevant inputs are unchanged. Follow any pre-push review gate required by the project. Use [code-review](../code-review/SKILL.md) when independent review is requested or warranted by risk.
- Stage explicit paths for the requested change. Inspect the staged paths and diff, including files staged before the task. Keep unrelated edits, machine-specific configuration, credentials, caches, logs, and temporary outputs out of the commit. Run the staged whitespace check before committing.
- Use an English Conventional Commit such as `fix(auth): reject expired sessions`. Use the repository's type and scope rules. Describe the outcome in the subject and add a body when a decision, compatibility impact, or migration needs explanation.
- If a hook changes files, inspect the resulting diff and rerun affected checks. Keep relevant hooks enabled and preserve existing authorship.

## Push

- Confirm the remote, branch, and commit. For a new branch, push with upstream tracking. Use a normal push for a fast-forward update. Inspect divergent remote history before deciding how to integrate it.
- Rewrite published history only when the user has authorized the specific rewrite. When replacing a branch, use `--force-with-lease` against the expected remote ref. If a push result is uncertain, check the remote ref before retrying.
- Verify the remote head matches the intended commit.

## Open or update a PR

- Query for an open PR matching both the head and base. Update the existing PR when appropriate. Preserve its draft state unless the user asks to change it.
- Use the base repository's PR title convention and template. Describe the observable result, impact, relevant verification, and compatibility or migration steps. Mark only verified checklist items and link the associated issue when applicable. Commit message conventions apply to PR titles when the repository says so.
- For visual changes, attach representative screenshots when the repository requires them or they help reviewers assess the change. Check them for sensitive data before uploading. Use the authorized destination and reuse existing attachment links on PR edits.
- For a multiline body, use the connector's structured body parameter or keep the body in a temporary file and pass it to `gh` with `--body-file`. Query for an existing PR before retrying an uncertain creation result.
- Verify the PR URL, base, head, and draft state after publishing. Report current checks for the pushed commit. Tie review and validation results to the PR head they cover. When the user requests monitoring or remediation, follow the current head until the requested condition is reached. A new push calls for checking the new head.

## Report the result

- Report the completed stages, branch and commit, push destination, PR link if applicable, and material check failures or blockers.
