# Project roles and integration modes

Use this model when classifying a project, updating its README, or recording it in `projects.json`. A project can have more than one role and more than one supported integration mode.

## Roles

- The `library` role means the project provides reusable code with a consumer-facing API or package contract.
- The `plugin` role means the project provides independently useful server behavior that can be installed and enabled as a plugin.
- The `tool` role means the project helps developers build, validate, or operate other projects.
- The `organization-config` role means the project stores GitHub organization profile or workflow configuration.
- The `organization-platform` role means the project stores the organization's shared policy, registry, or agent guidance.

An API inside a plugin does not automatically make the repository a library. Classify it as a library when consumers are expected to depend on its code directly, rather than only calling an API exposed by an installed plugin.

## Integration modes

- The `composer` mode means consumers can use the project as a Composer package or dependency. A `composer.json` used only for development, tests, or static analysis does not establish this mode.
- The `virion` mode means a PocketMine-family consumer can use the reusable source through `virion.yml` and the target's virion loading or build mechanism. A virion is a PocketMine integration and packaging mode for library code. It is not a standalone plugin.
- The `plugin` mode means the project has a separately useful server plugin entry point and installation path. Its plugin artifact is separate from any virion artifact.
- The `cli`, `github-action`, and `reusable-workflow` modes describe developer tooling entry points.
- The `codex-skill` mode describes an installable agent skill.

List an integration mode only when the project documents and maintains that consumer path. Do not infer Composer support from `composer.json` alone, infer a library role from Composer's `type`, or infer standalone plugin behavior from the existence of PHP classes that use PocketMine APIs.

## Roles, integrations, and delivery

Roles describe what a project provides. Integration modes describe how a consumer uses its code or tooling. Neither one proves that the repository publishes a downloadable release, package, dataset snapshot, or other artifact.

When reviewing presentation or releases, identify the maintained delivery path from the README, manifests, workflows, registries, release assets, and actual consumer instructions. A plugin can be distributed through a release, marketplace, or another documented channel. A configuration repository may be applied from its default branch. A dataset may publish content-addressed snapshots. Record and describe only the paths that the project actually maintains.

Use the primary reader and the actual output to shape the README and release notes. Projects with multiple roles or outputs can share an identity and house voice while keeping distinct installation, compatibility, versioning, and migration instructions for each consumer path. See [readme-release.md](readme-release.md) and [repository-lifecycle.md](repository-lifecycle.md) for those presentation rules.

## Manifest provenance and authorship

Every AxolotlBucketLabs `plugin.yml` and `virion.yml` must declare both top-level keys, with `author` immediately above `authors`. The [Axolotl-PM plugin manifest reference](https://axolotl-pm.org/docs/developers/plugin-docs/plugin-manifest) lists these fields as optional plugin metadata. AxolotlBucketLabs requires both fields in plugin and virion manifests.

### Verify project provenance first

Repository ownership and project origin are separate facts. The roles in `projects.json` describe project function, not provenance. Do not treat every repository owned by AxolotlBucketLabs as an original organization project.

- Classify a repository as an upstream fork when live GitHub metadata identifies it as a fork and names its parent repository. Confirm the remote and upstream when needed.
- If GitHub no longer records a fork relationship, use repository history and source records to verify the original project and its upstream. Do not label a repository as an original organization project just because the fork flag is absent.
- Treat a repository as an original AxolotlBucketLabs project only when its history or reliable project records show that the organization originated it. If provenance is unclear, verify it before changing attribution.
- Record the verified classification and its evidence in audit or change notes before editing manifests. Do not infer provenance from the current repository owner, package name, or author fields alone.

### Apply the author fields

- Use `author` for the verified primary author of the original project. Preserve the original primary author in a fork. Do not replace that attribution with `AxolotlBucketLabs`.
- Use `authors` for additional credited contributors. For an organization-maintained fork, put `AxolotlBucketLabs` first, then retain the other credited contributors in their established order.
- For an original project created by AxolotlBucketLabs, use `author: AxolotlBucketLabs` when the organization is the primary author. Put additional contributors in `authors`.
- Keep both fields when there are no additional contributors. Use an empty list such as `authors: []` instead of duplicating the primary author.
- Confirm names from the source manifest, project history, or reliable project documentation. Do not invent or silently remove attribution.
- Apply the same rules to every manifest in a repository, including example plugins and separate plugin or virion outputs.

Place the fields together in this order. Keep the value types accepted by the target manifest loader. The Axolotl-PM manifest reference documents `author` as a string and `authors` as a list. The current Axolotl-PM plugin loader also accepts a list in `author`. Preserve a verified existing form rather than rewriting attribution for style alone.

The following examples use role labels instead of real account names:

```yaml
# Verified upstream fork
author: ["OriginalPrimaryAuthor"]
authors: ["AxolotlBucketLabs", "OtherCreditedContributor"]
```

```yaml
# Original AxolotlBucketLabs project with no additional authors
author: AxolotlBucketLabs
authors: []
```

## Choosing a combination

- A PocketMine-family library commonly pairs Composer metadata and autoloading with a virion manifest. Composer describes PHP package identity, dependencies, and autoloading. The virion manifest describes the server-specific package identity and compatibility contract. They serve different consumers and should agree on namespace, source layout, version, and dependencies.
- A pure PHP library can use Composer without a virion manifest when it has no PocketMine-specific integration requirement.
- A plugin should have a plugin manifest and a real standalone server purpose. Do not add a plugin wrapper only to make a library installable from `plugins/`.
- A project can be both a library and a plugin when it supports both direct code reuse and an independently useful server installation. Keep `composer.json`, `virion.yml`, and `plugin.yml` aligned when all three modes are supported.
- A repository with both `plugin.yml` and `virion.yml` produces separate plugin and virion artifacts. One PHAR must not be described as both outputs unless the build actually creates and verifies each one.
- A Composer package is not a PHAR or a server plugin. A Composer package may supply source used to prepare a virion or build a plugin, but that does not make those outputs interchangeable.

## Evidence for each mode

Review the README's installation instructions, package metadata, manifests, examples, CI workflows, and release assets together. Record the user-facing modes the project actually supports, then compare each mode with the workflow that validates or builds it. Treat missing build coverage as an implementation gap only when the project promises that output or integration.

Keep the role and integration declarations in `projects.json` synchronized with [`PROJECTS.md`](../PROJECTS.md). They describe intended project policy. They do not prove that a release asset, hosted workflow, or live GitHub setting currently works.
