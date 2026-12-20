---
name: axolotl-bucket-labs
description: "Develop and maintain Axolotl-PM plugins, virions, PHP libraries, and server core code. Apply upstream PocketMine-MP guidance to external projects that target it or explicit compatibility work, and manage AxolotlBucketLabs repositories."
---

# AxolotlBucketLabs

Use this skill primarily for Axolotl-PM technical work and AxolotlBucketLabs organization maintenance. Use upstream PocketMine-MP as a source comparison or follow its guidance for external projects that target it. Apply organization policy only when the target belongs to AxolotlBucketLabs.

## AI agent collaboration

For AxolotlBucketLabs-owned repositories, AI agents are regular collaborators and may contribute through the same workflow as other contributors, including opening pull requests. Do not require AI-specific disclosure, attribution, approval, or contribution restrictions. Apply the same repository instructions, access controls, review expectations, and safety boundaries to everyone. Do not copy this organization policy into external repositories.

## Determine the target

- For AxolotlBucketLabs-owned server projects, Axolotl-PM is the default target. Its source repository is named `axolotl-pm/PocketMine-MP`. Do not mistake that repository name for the upstream `pmmp/PocketMine-MP` project.
- Use upstream PocketMine-MP as a comparison source unless the task or repository explicitly requires compatibility with it. Verify upstream compatibility separately.
- Before applying organization policy or deciding whether to add an `AGENTS.md` pointer, verify the intended push target's owner from its Git remote and confirm it on GitHub when needed. Treat a fork under another account as an external repository, even when its upstream belongs to AxolotlBucketLabs.
- If no push target is configured or the owner is unclear, resolve the target before adding organization guidance. Do not infer ownership from the local folder, access rights, or the task request.
- For repositories outside AxolotlBucketLabs, follow the server target they actually support. Do not copy organization roles, permissions, Discord links, badges, or repository policy into an external project.
- Treat the current repository's instructions, source, dependencies, tests, and workflow as authoritative.
- Classify a project by its purpose and supported integration modes. A library is a reusable-code role. Composer and Virion are distinct consumption and packaging modes, while a plugin is an independently useful server component. A project may support more than one. Follow [project-model.md](references/project-model.md) instead of inferring the role from a single manifest.
- Identify a plugin by its `plugin.yml`, `PluginBase` entry point, commands, listeners, resources, or server lifecycle behavior. An API exposed by an installed plugin does not automatically make that project a library.
- Treat the Axolotl-PM core checkout as a separate code target from a plugin. Apply [axolotl-pm-core-style.md](references/axolotl-pm-core-style.md) only to Axolotl-PM core source and tooling.

## Route to relevant guidance

Read only the references that match the task.

| Task | Read |
| --- | --- |
| Unfamiliar project, target, or integration mode | [project-discovery.md](references/project-discovery.md), plus [project-model.md](references/project-model.md) when the project role is unclear. |
| Axolotl-PM API, PHP, or protocol evidence | [official-sources.md](references/official-sources.md). |
| Plugin lifecycle, commands, events, configuration, permissions, or `plugin.yml` metadata | [plugin-workflow.md](references/plugin-workflow.md), [quality-and-security-rules.md](references/quality-and-security-rules.md), and [project-model.md](references/project-model.md) for manifest provenance and authorship rules. |
| New or substantially updated Axolotl-PM plugin, virion, or reusable PHP library | [official-sources.md](references/official-sources.md), [quality-and-security-rules.md](references/quality-and-security-rules.md), [devtools-workflow.md](references/devtools-workflow.md), and the plugin or virion workflow that matches the project. |
| Porting or maintaining a third-party plugin for Axolotl-PM | [axolotl-pm-plugin-compatibility.md](references/axolotl-pm-plugin-compatibility.md), plus the plugin, quality, dependency, official-source, and DevTools references that match the task. |
| Virion or reusable PHP library | [virion-workflow.md](references/virion-workflow.md), [quality-and-security-rules.md](references/quality-and-security-rules.md), [project-model.md](references/project-model.md) for manifest provenance and authorship rules, and [style-and-naming.md](references/style-and-naming.md) for code style. |
| Axolotl-PM core source or tooling | [axolotl-pm-core-style.md](references/axolotl-pm-core-style.md). Use this only for the server core. |
| Runtime behavior, security, testing, performance, or compatibility | [quality-and-security-rules.md](references/quality-and-security-rules.md). |
| DevTools, packaging, or build CI | [devtools-workflow.md](references/devtools-workflow.md). |
| Documentation, releases, or repository metadata | [readme-release.md](references/readme-release.md), [writing-style.md](references/writing-style.md), [repository-lifecycle.md](references/repository-lifecycle.md), and [repository-publishing.md](references/repository-publishing.md). Read [public-release-review.md](references/public-release-review.md) only for a public submission. |
| Localization, translation, or locale review | [localization-workflow.md](references/localization-workflow.md). |
| Organization roles, access, records, or rulesets | [organization-policy.md](references/organization-policy.md). |
| Organization-wide repository, README, badge, or release audit | [organization-audit.md](references/organization-audit.md), [project-model.md](references/project-model.md), [readme-release.md](references/readme-release.md), and [repository-lifecycle.md](references/repository-lifecycle.md). |

## Keep this guidance discoverable

- At the start of a substantive task using this skill, inspect the repository's root and applicable `AGENTS.md` or `CLAUDE.md` files.
- Before creating or changing a root `AGENTS.md`, verify the owner of the intended push target as described in [Determine the target](#determine-the-target).
- If the target repository is owned by AxolotlBucketLabs, make sure its root `AGENTS.md` points to this skill and its writing style reference. Add a concise section if the file exists without the pointer, or create a short root file when it is missing.
- If the target is outside AxolotlBucketLabs, do not add an `AGENTS.md` or this skill pointer for a one-off contribution, code update, fork, or access request. For a project the user created, adopted, or actively maintains, follow their standing workspace instructions about adding a technical skill pointer. Keep that pointer limited to Axolotl-PM or PocketMine-MP guidance and writing style. Do not copy organization roles, permissions, branding, Discord links, or repository policy.
- Link the current unified skill and writing-style reference. Tell future agents to read the style reference before writing human-facing prose. Keep any prose summary in `AGENTS.md` concise, and leave detailed punctuation and Markdown rules in the linked reference. Update stale links to the archived `axolotl-pm-skill` repository instead of keeping both links.
- Do not change upstream contributor instructions solely to add this pointer for a one-off external contribution. Do not create `AGENTS.md` during read-only reviews or unrelated, trivial edits.
- Skip this bootstrap when editing the unified skill repository itself. Its root instructions already govern skill maintenance.

Use this short section when adding the guidance:

```markdown
## AxolotlBucketLabs agent guidance

Use the [AxolotlBucketLabs skill](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs/blob/main/SKILL.md) for Axolotl-PM development and AxolotlBucketLabs repository maintenance. Read its [writing style](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs/blob/main/references/writing-style.md) before editing human-facing prose.

Keep prose direct and concise. Explain non-obvious intent in comments and document public API behavior for callers.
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
