# AxolotlBucketLabs

[![CI](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs/actions/workflows/validate.yml) [![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Discord](https://img.shields.io/discord/1568295845374206052?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/Pk4FrNvHnM)

This repository is the shared source for AxolotlBucketLabs development guidance, community policy, project assignments, and GitHub ruleset exports. It contains one Codex skill centered on Axolotl-PM. Upstream PocketMine-MP is a reference for source comparison or explicitly supported compatibility. Organization policy applies only to repositories owned by AxolotlBucketLabs.

## Use the skill

Install this repository as the `axolotl-bucket-labs` Codex skill. For manual installation, place the repository folder at `~/.codex/skills/axolotl-bucket-labs`.

The skill covers Axolotl-PM plugins, virions, reusable PHP libraries, Axolotl-PM server core changes, documentation, testing, packaging, and organization maintenance. It selects the relevant guidance based on the target repository and change.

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
