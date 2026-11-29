---
name: create-project
description: Bootstrap a new software project, including the local checkout, framework scaffold, reusable agent skills, README, and initial Git history. Use when asked to initialize a project or create a repository with starter code.
---

# Create a project

## Establish the target

- Use the requested repository name, owner, visibility, local directory, stack, and package manager. Apply the user's project directory conventions when no location is specified. Default a newly requested remote repository to private when visibility is unspecified.
- Check the target directory before scaffolding or cloning. For a requested remote, verify the intended host and owner, then check whether the repository already exists. Reuse its checkout or clone it if needed. Inspect existing history and work before changing it.
- Decide whether the outcome is local initialization, remote creation, or both. A local-only request stops before publishing. Keep hosting, DNS, deployment, and licensing decisions within the requested scope.

## Scaffold the project

Use the framework's supported initializer and official setup instructions. Install and wire in the requested dependencies. Verify the normal entry point and run the relevant build or tests.

## Install the dotfiles bundle

Install the full bundle in each new project by default. Apply any narrower bundle selection the user requests.

1. Use the dotfiles source the user provides, or an available checkout of [saurlax/dotfiles](https://github.com/saurlax/dotfiles). When the skill was installed on its own and no checkout is available, retrieve the public bundle. Use one committed revision for the entire bundle.
2. Bring over `AGENTS.md`, every skill directory under `.agents/skills/`, and the shared guides under `.agents/guides/`. Preserve resource files such as templates and references, plus the relative paths that connect them. Limit the transfer to the bundle's tracked files.
3. Merge existing instructions and preserve framework-managed blocks. Keep project-owned files and report any unresolved collision.
4. Check the destination inventory against the selected source revision. Verify that every selected skill has its `SKILL.md` and supporting files, and that local links resolve from the new checkout.

## Write the README

Use [the README template](assets/README.template.md). Replace placeholders, omit inapplicable sections, and use the repository's actual scripts and prerequisites. Label planned features as planned.

Use the badge row for facts readers can verify. Keep the CI badge for a workflow that exists, and link docs, runtime, license, or community badges to the corresponding resource. Use GitHub's native workflow badge for GitHub Actions and Shields.io for the other labels. Remove rows for unavailable resources and substitute URL-safe badge text. Verify badge destinations and README commands before committing.

Inspect the files that would be committed for generated output, local configuration, and credentials.

## Hand off

- Create an initial Conventional Commit when the task calls for committed or published starter code. Use the existing default branch when extending a repository. For a new repository, follow the user's branch convention or use `main`.
- For an authorized GitHub creation or push, use the intended cached GitHub identity and verify it before mutating the remote. Publish the verified starter files with the requested visibility. Preserve existing remote history.
- Confirm the local path and verification results. If published, confirm the repository URL, visibility, branch, and remote commit.
