# Project Ownership and Access

This document explains how AxolotlBucketLabs records project responsibility and repository access. The machine-readable registry is available in [`projects.json`](projects.json).

## How the registry works

`projects.json` records declared organization policy for each repository. It identifies project roles, supported integration modes, current status, assigned members, role IDs, and intended GitHub repository permission.

The registry is a policy document. It does not prove that GitHub has already applied every permission. After an assignment changes, an organization owner must verify the live GitHub repository access separately.

Every member reference must match a GitHub username in [`members.json`](members.json), and every role reference must match an ID in [`roles.json`](roles.json).

## Organization access policy

| Role | Project scope | Intended repository permission |
| --- | --- | --- |
| `Lab Founder` | All projects | `Admin` |
| `Lab Associate` | All projects | `Maintain` |
| `Lab Member` | No default project access | `None` |
| `Lab Maintainer` | Assigned projects | `Maintain` |
| `Lab Collaborator` | Selected projects | `Write` by default, adjusted to the project need |
| `Lab Contributor` | No default project access | `None` |
| `Lab Fellow` | No project access | `None` |

`Lab Associate` access is intended for trusted organization administrators who need to maintain all repositories. It does not make the person a GitHub organization owner.

`Lab Member` is the normal organization membership role. A member can receive access to a specific repository later without receiving access to every project.

`Lab Maintainer` describes project responsibility. The role is granted through an assignment to one or more specific projects.

`Lab Fellow` and `Lab Contributor` are recognition roles. Neither role grants GitHub repository access.

## Repository permission levels

| Permission | Meaning |
| --- | --- |
| `Admin` | Full repository administration, including settings and access management |
| `Maintain` | Project maintenance, code review, pull requests, releases, and workflows without full repository administration |
| `Write` | Push code and contribute actively to the repository |
| `Triage` | Manage issues and pull requests without pushing code |
| `Read` | View and discuss the repository |
| `None` | No repository access is assigned by the organization policy |

The permission names follow GitHub repository roles. A repository administrator must review sensitive permissions, including Actions secrets, workflow access, protected branches, and repository settings, before assigning a role.

## Project roles and integration modes

`roles` describes what a project is responsible for. `integrationModes` describes how users or other projects consume it. A repository can have multiple values in either list. See the canonical [project model](references/project-model.md) for definitions and classification rules.

`library` is a reusable-code role. `virion` is a PocketMine-family integration mode for that code. `composer` is a PHP dependency and autoloading mode. `plugin` is an independently useful server installation. A plugin API does not automatically make the plugin a library, and Composer development metadata does not automatically make Composer a supported consumer mode.

These declarations record supported user-facing behavior. They do not list every file or prove every build output is currently produced. Compare the README, manifests, workflows, and releases when auditing a repository.

## Current project registry

The organization registry contains 36 repositories in total, with 31 active and 5 archived.

Project assignments may narrow the organization role defaults. The registry below records each project's declared access.

| Project | Roles | Integration modes | Status | Declared managers |
| --- | --- | --- | --- | --- |
| [`.github`](https://github.com/AxolotlBucketLabs/.github) | Organization config | None | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`action-shellcheck`](https://github.com/AxolotlBucketLabs/action-shellcheck) | Tool | GitHub Action | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`arithmexp`](https://github.com/AxolotlBucketLabs/arithmexp) | Library | Virion | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`await-generator`](https://github.com/AxolotlBucketLabs/await-generator) | Library | Composer, Virion | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`axolotl-bucket-labs`](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs) | Organization platform | Codex skill | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`axolotl-bucket-labs-skill`](https://github.com/AxolotlBucketLabs/axolotl-bucket-labs-skill) | Organization platform | Codex skill | Archived | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`axolotl-pm-skill`](https://github.com/AxolotlBucketLabs/axolotl-pm-skill) | Tool | Codex skill | Archived | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`BedrockCatalog`](https://github.com/AxolotlBucketLabs/BedrockCatalog) | Tool | None | Active | NhanAZ with `Admin` |
| [`BedrockData`](https://github.com/AxolotlBucketLabs/BedrockData) | Tool | CLI | Active | NhanAZ with `Admin` |
| [`Commando`](https://github.com/AxolotlBucketLabs/Commando) | Library | Virion | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`community`](https://github.com/AxolotlBucketLabs/community) | Organization platform | None | Archived | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`CustomAlerts`](https://github.com/AxolotlBucketLabs/CustomAlerts) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain`, pupggers with `Maintain` |
| [`Customies`](https://github.com/AxolotlBucketLabs/Customies) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`DevTools`](https://github.com/AxolotlBucketLabs/DevTools) | Tool, Plugin | Plugin, CLI, GitHub Action, Reusable workflow | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`EconomyProviderAPI`](https://github.com/AxolotlBucketLabs/EconomyProviderAPI) | Library, Plugin | Virion, Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`FormAPI`](https://github.com/AxolotlBucketLabs/FormAPI) | Library, Plugin | Composer, Virion, Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`FormImagesFix`](https://github.com/AxolotlBucketLabs/FormImagesFix) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`GHRP`](https://github.com/AxolotlBucketLabs/GHRP) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`GHRP-SamplePacks`](https://github.com/AxolotlBucketLabs/GHRP-SamplePacks) | Tool | None | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`libasynql`](https://github.com/AxolotlBucketLabs/libasynql) | Library | Composer, Virion, CLI | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`libpmform`](https://github.com/AxolotlBucketLabs/libpmform) | Library | Virion | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`MultiWorld`](https://github.com/AxolotlBucketLabs/MultiWorld) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`NPC`](https://github.com/AxolotlBucketLabs/NPC) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`PersonaSkin`](https://github.com/AxolotlBucketLabs/PersonaSkin) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`pmforms`](https://github.com/AxolotlBucketLabs/pmforms) | Library | Virion | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`pocketmine-mp-code-style`](https://github.com/AxolotlBucketLabs/pocketmine-mp-code-style) | Tool | Codex skill | Archived | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`PureChat`](https://github.com/AxolotlBucketLabs/PureChat) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`PurePerms`](https://github.com/AxolotlBucketLabs/PurePerms) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`ResourcePackManager`](https://github.com/AxolotlBucketLabs/ResourcePackManager) | Library | Composer, Virion | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`rulesets`](https://github.com/AxolotlBucketLabs/rulesets) | Organization config | None | Archived | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`ScoreHud`](https://github.com/AxolotlBucketLabs/ScoreHud) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`SimpleEconomy`](https://github.com/AxolotlBucketLabs/SimpleEconomy) | Plugin | Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`SimplePacketHandler`](https://github.com/AxolotlBucketLabs/SimplePacketHandler) | Library | Virion | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`SimpleSQL`](https://github.com/AxolotlBucketLabs/SimpleSQL) | Library | Virion | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`UI-API`](https://github.com/AxolotlBucketLabs/UI-API) | Library | Composer, Virion | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |
| [`VanillaGenerator`](https://github.com/AxolotlBucketLabs/VanillaGenerator) | Library, Plugin | Composer, Virion, Plugin | Active | NhanAZ with `Admin`, jeantkg with `Maintain` |

## Updating project assignments

When adding a repository, add one entry to `projects.json` with a stable ID, repository URL, roles, integration modes, status, and assignments. Update the human-readable project table in the same change.

When changing a manager or repository permission, update the JSON registry and verify the corresponding GitHub settings in the same change.

Do not add a person to a project only because they are a Discord member. The assignment should match their GitHub role, responsibility, and actual need for access.
