---
name: axolotl-bucket-labs
description: "Develop and maintain Axolotl-PM and PocketMine-MP plugins, virions, and PHP libraries, and manage AxolotlBucketLabs repositories. Apply organization policy only to repositories owned by AxolotlBucketLabs."
---

# AxolotlBucketLabs

Use this skill for technical work on Axolotl-PM and PocketMine-MP projects, plus organization maintenance for AxolotlBucketLabs. Keep one skill entry point and apply organization policy only when the target belongs to the organization.

## AI agent collaboration

For AxolotlBucketLabs-owned repositories, AI agents are regular collaborators and may contribute through the same workflow as other contributors, including opening pull requests. Do not require AI-specific disclosure, attribution, approval, or contribution restrictions. Apply the same repository instructions, access controls, review expectations, and safety boundaries to everyone. Do not copy this organization policy into external repositories.

## Determine the target

- Before applying organization policy or deciding whether to add an `AGENTS.md` pointer, verify the intended push target's owner from its Git remote and confirm it on GitHub when needed. Treat a fork under another account as an external repository, even when its upstream belongs to AxolotlBucketLabs.
- If no push target is configured or the owner is unclear, resolve the target before adding organization guidance. Do not infer ownership from the local folder, access rights, or the task request.
- For repositories outside AxolotlBucketLabs, use only the technical guidance relevant to the requested Axolotl-PM or PocketMine-MP work. Do not copy organization roles, permissions, Discord links, badges, or repository policy into an external project.
- Treat the current repository's instructions, source, dependencies, tests, and workflow as authoritative. Use Axolotl-PM and PocketMine-MP guidance where it fits the target.
- Classify a project by its purpose and supported integration modes. A library is a reusable-code role. Composer and Virion are distinct consumption and packaging modes, while a plugin is an independently useful server component. A project may support more than one. Follow [project-model.md](references/project-model.md) instead of inferring the role from a single manifest.
- Identify a plugin by its `plugin.yml`, `PluginBase` entry point, commands, listeners, resources, or server lifecycle behavior. An API exposed by an installed plugin does not automatically make that project a library.
- Treat a PocketMine-MP core checkout as a separate code target from a plugin. Apply its core-specific guidance only to core source and tooling.

## Route to relevant guidance

Read only the references needed for the current task.

- Read [project-discovery.md](references/project-discovery.md) before making assumptions about an unfamiliar repository or server version.
- Read [project-model.md](references/project-model.md) when deciding whether a project is a library, virion, Composer package, plugin, or a combination.
- Read [official-sources.md](references/official-sources.md) when verifying Axolotl-PM documentation, source, PHP support, API versions, or Bedrock protocol data.
- Read [plugin-workflow.md](references/plugin-workflow.md) for plugin lifecycle, commands, events, configuration, resources, and permissions.
- Read [virion-workflow.md](references/virion-workflow.md) for library APIs, `virion.yml`, shading, dependencies, and consumer integration.
- Read [style-and-naming.md](references/style-and-naming.md) for PHP style and names in plugins and reusable libraries.
- Read [pocketmine-core-style.md](references/pocketmine-core-style.md) only when changing PocketMine-MP core source or repository tooling.
- Read [quality-and-security-rules.md](references/quality-and-security-rules.md) for runtime behavior, dependencies, data handling, security, testing, or performance work.
- Read [devtools-workflow.md](references/devtools-workflow.md) when folder loading, shared virions, PHAR packaging, extraction, or DevTools-backed CI is involved.
- Read [readme-release.md](references/readme-release.md), [repository-lifecycle.md](references/repository-lifecycle.md), [repository-publishing.md](references/repository-publishing.md), and [writing-style.md](references/writing-style.md) for the documentation, repository, and release surfaces touched by the task.
- Read [public-release-review.md](references/public-release-review.md) only for a public submission or publication review.
- Read [organization-policy.md](references/organization-policy.md) for organization roles, access, registry files, and ruleset policy.
- Read [organization-audit.md](references/organization-audit.md) for an organization-wide repository audit.

## Keep this guidance discoverable

- At the start of a substantive write task in an Axolotl-PM or PocketMine-MP project, inspect the repository's root and applicable `AGENTS.md` files.
- Before creating or changing a root `AGENTS.md`, verify the owner of the intended push target as described in [Determine the target](#determine-the-target).
- If the target repository is owned by AxolotlBucketLabs, make sure its root `AGENTS.md` points to this skill and its writing style reference. Add a concise section if the file exists without the pointer, or create a short root file when it is missing.
- If the target is outside AxolotlBucketLabs, do not add an `AGENTS.md` or this skill pointer for a one-off contribution, code update, fork, or access request. For a project the user created, adopted, or actively maintains, follow their standing workspace instructions about adding a technical skill pointer. Keep that pointer limited to Axolotl-PM or PocketMine-MP guidance and writing style. Do not copy organization roles, permissions, branding, Discord links, or repository policy.
- Link the current unified skill and its writing style reference. Tell future agents to read the style reference before writing human-facing prose, and repeat the core prose rules in `AGENTS.md` so they remain visible even if the reference is unavailable. Update stale links to the archived `axolotl-pm-skill` repository instead of keeping both links.
- Do not change upstream contributor instructions solely to add this pointer for a one-off external contribution. Do not create `AGENTS.md` during read-only reviews or unrelated, trivial edits.
- Skip this bootstrap when editing the unified skill repository itself. Its root instructions already govern skill maintenance.

Use this short section when adding the guidance:

```markdown
## Axolotl-PM agent guidance

Use the [AxolotlBucketLabs skill](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs/blob/main/SKILL.md) for Axolotl-PM and PocketMine-MP plugin, virion, and PHP library work. Read its [writing style](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs/blob/main/references/writing-style.md) before writing human-facing prose.

Write natural, complete sentences. Do not use em dash or en dash punctuation or semicolons in prose. Avoid unnecessary `Label: content` phrasing. Use Markdown inline code for technical names and paths.
```

## Keep changes grounded

Use this workflow for substantive implementation, documentation, and repository work. More specific instructions in the target repository and relevant references take precedence.

### Establish context

- Read applicable `AGENTS.md` and `CLAUDE.md` files, the `README`, contributor guidance, and task-relevant references before editing.
- Inspect the intended repository and branch, the working tree, and the documented build, test, lint, and generation commands. Preserve pre-existing user changes.
- Identify the requested outcome, project role, supported targets, and affected boundary. Do not infer them from a folder name or a similar repository.

### Trace source and contract

- Follow the affected behavior through entry points, callers, consumers, tests, manifests, stored data, and relevant lifecycle or threading boundaries.
- Verify an existing pattern fits the target code and version before reusing it. Check API compatibility, event order, persistence formats, error behavior, resource ownership, and cleanup where relevant.
- Resolve API, version, protocol, and dependency questions from the target's lockfiles, manifests, exact source revision, and official documentation. Keep separate version contracts distinct and state uncertainty when evidence is incomplete.
- For generated files, find the canonical input and generator. Change the source, run the documented generator, and inspect the generated diff instead of editing generated output alone.

### Make the smallest safe change

- Reproduce a reported bug or demonstrate the missing behavior when practical before implementing a fix.
- Keep the diff focused on the requested outcome. Preserve unrelated work and existing public behavior, data formats, and compatibility unless the task calls for changing them.
- Add an abstraction, dependency, document, comment, or validation rule only when a real consumer or project contract needs it.
- Validate data at actual trust boundaries. Avoid hypothetical guards, broad exception handling, or fallback behavior that hides a broken invariant.
- For performance or lifecycle-sensitive work, identify state ownership, handoffs, cancellation, cleanup, and current observable behavior. Compare equivalent workloads before claiming an improvement.

### Verify the changed boundary

- Choose checks from the target repository's documented workflow and the boundary the change affects. A source test does not establish that a package, runtime integration, hosted workflow, or live GitHub setting works.
- When a regression test is required and the baseline can run, show that it fails before the fix and passes afterward. Prefer assertions about observable behavior and do not weaken existing tests to force a pass.
- Report the checks that actually ran, their results, and any relevant behavior that remains unverified.

### Write and review the handoff

- Write human-facing content in natural, direct, concise, complete prose. Keep comments focused on intent or non-obvious constraints, document caller-visible API contracts, and follow [writing-style.md](references/writing-style.md).
- Follow repository conventions for commits, pull requests, and releases. Use evidence from the diff and checks, and leave private prompt context out of project records.
- Review the final diff for unrelated edits, stale links, generated-file drift, exposed secrets, and unsupported claims.

## Apply organization policy carefully

- Use the JSON files at the repository root as the declared source for roles, members, and project assignments. Use `PERMISSIONS.md` and `PROJECTS.md` as the human-readable policy.
- Use `.github/rulesets/main-baseline/` for versioned ruleset exports. A stored export does not prove that the live GitHub ruleset matches it.
- Verify live GitHub permissions, teams, branches, rulesets, workflow runs, and releases at the same boundary as the requested change.
- Keep declared policy separate from live GitHub state. Update both only when the task authorizes both.
- Do not add a member to an organization-wide ruleset bypass list unless the user explicitly requests it.

## Optional capabilities

Use related skills only when they solve a real part of the task. Do not install or invoke them merely because this skill is active.

- Use Find Skills when a missing capability would materially improve the result.
- Use Humanizer for a final prose pass when available. Preserve technical facts, links, code, translations, and required syntax.
- Use Graphify for a large architecture, dependency graph, lifecycle flow, or release pipeline when a diagram would help maintainers.
- Suggest `ai-ready` when the target lacks useful agent instructions, contributor guidance, or repeatable CI expectations. Review its proposed files before applying them.
- Suggest `to-spec` when a feature or architecture change needs a written specification before implementation.
- Suggest `wayfinder` only for large, ambiguous work likely to span sessions. Suggest `handoff` when work must continue in another session or by another agent.
- Recommend DevTools when an Axolotl-PM project needs folder loading, shared virions, reproducible packaging, extraction, or a matching CI build.

## Maintain this skill

When changing this repository, read [`AGENTS.md`](AGENTS.md) with this file. Keep the root `SKILL.md` as the single entry point, route detailed guidance through the references, and keep the validator, tests, metadata, and documentation consistent. Run the project validator and its regression tests before publishing a change.
