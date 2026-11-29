---
name: docs-writing
description: Write or revise README files, user guides, API documentation, and technical explanations. Use for documentation structure, examples, localization, or accuracy checks.
---

# Write and revise documentation

Use the [shared writing guide](../../guides/anti-defensive-writing.md) for voice, qualifications, and substantive edits. Follow the destination's language and publishing conventions. For normative behavior, use [spec-writing](../spec-writing/SKILL.md).

1. **Establish the reader and job.** Identify what readers need to understand or accomplish. For a guide, lead with the first successful path. Put common options next, with troubleshooting and rare cases where readers can find them. For a reference, start with the lookup structure readers need.
2. **Check the source of truth.** Read the owning contract, implementation, and adjacent docs. Verify commands, public names, configuration keys, inputs, defaults, and output. Check executable examples through their normal entry point when feasible. Mark real prerequisites and conditions next to the relevant step.
3. **Choose the level of detail.** Use public behavior and actionable instructions for user guides. In architecture explanations, follow the main execution path and explain ownership or design decisions that change the outcome. Use a compact Mermaid diagram when it clarifies a relationship or flow.
4. **Preserve navigation.** Check inbound links and anchors before moving or renaming sections. Update related indexes, translations, and metadata when the site uses them. Update generated docs through their source and check dependent bundles when applicable.
5. **Verify the result.** Check paths, cross-references, examples, and displayed behavior. Run the relevant documentation checks. Describe any verification limit that changes how readers should use the result.

For README work during project initialization, use the [README template](../create-project/assets/README.template.md). For a local edit, preserve the established voice and document structure unless they are part of the request.
