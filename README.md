# AxolotlBucketLabs

[![CI](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs/actions/workflows/validate.yml) [![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Discord](https://img.shields.io/discord/1568295845374206052?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/Pk4FrNvHnM)

This repository is the canonical operating guide for AI agents working on AxolotlBucketLabs projects. It centers on Axolotl-PM and stores the organization's declared roles, project assignments, and GitHub ruleset exports. Organization policy applies only to repositories owned by AxolotlBucketLabs.

Read [Why I Maintain AxolotlBucketLabs](PURPOSE.md) for the founder's personal motivation and approach to project maintenance.

## For AI agents

When a user shares this repository for work on an AxolotlBucketLabs project, use it as the project's operating guide.

1. Read [`AGENTS.md`](AGENTS.md), then [`SKILL.md`](SKILL.md).
2. Confirm the target repository and its owner. Axolotl-PM is the default server target for AxolotlBucketLabs projects.
3. Use the route table in `SKILL.md` to read only the references relevant to the task.
4. Work in the requested target repository, follow its local instructions, verify the changed boundary, and report the observed results.
5. If the message contains only this link, explain what this repository guides and ask which project and outcome the user wants.

## Use the skill

Install this repository as the `axolotl-bucket-labs` Codex skill. For manual installation, place the repository folder at `~/.codex/skills/axolotl-bucket-labs`.

The skill covers Axolotl-PM plugins, virions, reusable PHP libraries, Axolotl-PM server core changes, documentation, testing, packaging, and organization maintenance.

## Organization records

`roles.json`, `members.json`, and `projects.json` contain the declared organization records. `PERMISSIONS.md` and `PROJECTS.md` explain the role and project policies. A declared permission does not confirm that the live GitHub setting has been applied.

Eligible role applications can be opened through the [role application form](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs/issues/new?template=role-application.yml). Applications are public. Use the [Discord server](https://discord.gg/Pk4FrNvHnM) for private questions.

## Ruleset exports

The versioned `main-baseline` exports are stored in `.github/rulesets/main-baseline/`. They document repository settings and do not apply themselves. Verify the live GitHub ruleset after importing an export.

## Contributing

Use a pull request for changes to the skill, organization records, issue forms, or ruleset exports. Keep the change focused and include the evidence needed to review it.

AI agents are welcome collaborators and may contribute through the same workflow as other contributors. See the [AI agent collaboration policy](SKILL.md#ai-agent-collaboration).

## License

This repository is available under the [MIT License](LICENSE).
