# Repository instructions

These instructions apply to the unified AxolotlBucketLabs skill and organization records.

## Unified skill

Use [`SKILL.md`](SKILL.md) as the entry point for AxolotlBucketLabs and Axolotl-PM guidance. Read the [writing style](references/writing-style.md) before changing human-facing prose. Follow the skill's [AI agent collaboration policy](SKILL.md#ai-agent-collaboration).

## Keep one project

- Keep one root `SKILL.md` as the only skill entry point.
- Do not recreate the archived repositories as nested projects, skills, or submodules.
- Keep topic-specific instructions in the existing references and keep organization records in the root JSON files.
- Keep one canonical source for each policy. Link to it instead of copying another version.
- Do not add a document, helper, dependency, example, or workflow without a current consumer.

## Preserve scope

- Apply organization permissions, identity, and roles only to repositories owned by AxolotlBucketLabs.
- Treat Axolotl-PM as the default server target for AxolotlBucketLabs projects. Use upstream PocketMine-MP only for source comparison or explicitly requested compatibility.
- Keep Axolotl-PM technical guidance usable for relevant repositories outside the organization. Use upstream PocketMine-MP guidance only for external projects that target it or for explicitly requested compatibility work.
- Treat the Axolotl-PM server core checkout as separate from plugins. Apply core-only patterns only to its source and tooling.
- Keep the JSON registries separate from live GitHub state. Verify live settings before reporting that a policy is active.
- Do not change external repository settings, permissions, rulesets, releases, or archive state unless the user requests that action.

## Prose and Markdown

- Write natural, active, direct prose. Use complete sentences, keep one main idea per sentence or bullet, and remove filler.
- Write standalone bullets as complete sentences that begin with an uppercase letter and end with a period.
- Avoid semicolons in ordinary prose.
- Do not use em dash or en dash characters as sentence punctuation. Use an ASCII hyphen only when a dash is needed.
- Use straight double quotes in authored prose.
- Use inline code for technical literals and fenced blocks for multiline code, commands, configuration, JSON, or logs.
- Keep comments focused on intent, invariants, compatibility, security, or a non-obvious reason.
- Support claims about checks, releases, and remote changes with observed results. State meaningful verification limits.
- Do not add dates that only record when an agent edited a file.

## Validation

- Run `python scripts/validate_project.py` after changing project content.
- Run `python -m unittest discover --start-directory tests --pattern "test_*.py"` after changing validator behavior or its tests.
- Run the official Codex skill validator before publishing a revision.
- Review the final diff and relevant internal links. Check JSON registries, ruleset exports, issue forms, and required status checks when the change touches them or may affect them.
- Verify the remote repository, branch, metadata, team access, live ruleset, and hosted validation workflow separately after publishing.
