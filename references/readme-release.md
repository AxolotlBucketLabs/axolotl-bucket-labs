# README, compatibility, and release workflow

## README shape by role and integration

For a plugin, prefer a concise operator-focused README:

```text
identity and short description
features
requirements and installation
configuration
commands and permissions
integrations and compatibility
license
```

For a library, prefer an API-focused README and document each supported integration separately:

```text
identity and whether it is independently installable
requirements
Composer installation, if supported
Virion installation in a consumer build, if supported
quick-start code example
public API examples
lifecycle and cleanup
limitations/compatibility
license and asset notes
```

Use code examples that match the current method signatures. A short README is acceptable for a small plugin. A reusable library should usually include at least one complete consumer example.

Do not combine Composer, Virion, and plugin installation into one generic instruction. Explain what each supported mode provides. A project with a library role and standalone plugin role needs separate steps for using the library and installing the plugin.

## Tailor the README to the project

Use the declared roles and integration modes in [project-model.md](project-model.md) to identify the reader and the artifact. Treat these shapes as prompts for useful content, not required heading lists.

- For a developer tool, explain what it automates, how to install or invoke it, its inputs and outputs, and how a user can verify the result.
- For a GitHub Action or reusable workflow, document the caller-facing inputs, outputs, permissions, supported events, and a minimal workflow example. Link to the actual action or workflow entry point.
- For a catalog, dataset, or sample pack, explain what the records contain, where they come from, their license, format or schema, and how consumers find, import, update, or pin them.
- For organization configuration, explain which repositories or settings it affects, how maintainers apply or validate it, and which source is canonical. Do not present configuration as an independently installable server artifact.
- For an organization platform or agent skill, state who should use it, how to install or apply it, which work it covers, and where detailed references live. Keep organization policy distinct from technical instructions for external projects.
- For a project with multiple roles or outputs, explain the primary use first and give each supported consumer path its own clear instructions. Do not imply that one artifact can replace another unless that behavior is built and verified.
- For an archived repository, state its archived status and link to its successor when one exists. Remove current installation, compatibility, and community claims that no longer apply.

Keep the README focused on the common reader task. Link to deeper references for large inventories, policy details, API catalogs, migration history, or extensive troubleshooting.

## README Markdown structure

Keep the README easy to scan on GitHub. Apply the detailed prose and Markdown rules in [writing-style.md](writing-style.md), then use the following artifact-specific choices:

- Put badges near the project identity. Keep them on one or two compact lines and link each badge to a real destination.
- Put small, human-facing groups of commands, permissions, configuration keys, compatibility versions, and artifact details in a table when that makes them easier to scan. Follow the [structured data guidance](writing-style.md) for exhaustive inventories, registries, schemas, and generated data.
- Do not make the README the only source for a large or reusable dataset. Keep the canonical JSON or YAML separate and link to it or render a compact view from it.
- Put installation commands in a fenced `sh` block and code examples in a fenced block with the correct language tag.
- Use `<details>` for long troubleshooting sections, build logs, or optional implementation detail. Keep the summary useful without requiring the reader to expand it.
- Use a GitHub alert only for a compatibility limit, migration step, security warning, or other information that can block a successful installation or upgrade.
- If an example contains nested Markdown code fences, use a longer outer fence or a tilde fence so the inner content cannot close the outer block early.
- Do not put the whole README inside a code block. The document must remain navigable and its links, headings, tables, and examples must render normally.

## README badges and license defaults

Use the canonical badge block directly below the project title and short description. Keep the same slot order across the organization. Omit slots that do not apply, but do not move the remaining badges into a different order. Projects can use different real distribution and compatibility badges within the same slots.

Use these slots in this order:

1. **CI.** Show the workflow that builds, tests, packages, or validates the advertised output.
2. **Primary distribution.** Show the maintained GitHub Release, package registry, marketplace, or artifact channel. Use one primary channel unless users need separate badges to choose between maintained outputs.
3. **Compatibility.** Show only useful, maintained platform, runtime, API, protocol, locale, or schema claims that help consumers choose the artifact.
4. **License.** Show the license that applies to the repository contents being described.
5. **Discord.** Include the required organization Discord badge in every project README, using the fixed invite and server ID below. This slot is mandatory, including for archived repositories.

This is the canonical Markdown pattern. Replace example values in the first four slots with the real repository, workflow, destination, and compatibility details before using them. Remove an inapplicable slot among those four and preserve the order of the remaining slots. Keep the final Discord line exactly as shown. Never publish a badge that still points to `example.invalid`.

```markdown
[![CI](https://github.com/OWNER/REPOSITORY/actions/workflows/WORKFLOW.yml/badge.svg?branch=main)](https://github.com/OWNER/REPOSITORY/actions/workflows/WORKFLOW.yml)
[![Release](https://img.shields.io/github/v/release/OWNER/REPOSITORY?display_name=tag)](https://github.com/OWNER/REPOSITORY/releases/latest)
[![Compatibility](https://img.shields.io/badge/PLATFORM-VERIFIED_VERSION-blue)](https://example.invalid/compatibility)
[![License](https://img.shields.io/github/license/OWNER/REPOSITORY)](https://example.invalid/LICENSE)
[![Discord](https://img.shields.io/discord/1568295845374206052?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/Pk4FrNvHnM)
```

Use the workflow badge for the workflow that produces its status. Use a direct link to the published artifact or package in the distribution slot. Use the actual license file for the license destination. Keep the exact Discord badge URL and invite shown in the template in every project README. Do not replace it with a project-specific server or invite.

For a plugin, the distribution slot can identify its GitHub Release or marketplace. A library can use its Composer or Virion package page. A tool or GitHub Action can use its actual versioned distribution. A catalog, dataset, or sample pack can identify a published snapshot. Organization configuration and policy repositories can use a CI badge without pretending to publish a software release. An archived repository should not keep badges that imply active support or a current delivery path.

Use the labels `CI`, the real distribution name, the actual compatibility contract, the license name, and `Discord` in the corresponding slots. Use an established badge provider when its target is valid. Do not duplicate the same claim, hard-code a stale version, invent a badge destination, or change a valid badge solely to make all projects look identical. A badge must describe a state or destination that a reader can verify. The fixed Discord badge is the required exception to conditional badge selection.

When no license has been selected, offer MIT as a common option for new original plugin or library code. Do not add a license file or declare a license in metadata until the user chooses one or explicitly delegates that choice. Do not relicense copied or bundled third-party code. Preserve its original license and attribution.

## Compatibility claims

Apply the PHP baseline and project default in [official-sources.md](official-sources.md#php-baseline-and-project-default).

Separate these facts:

- State the declared API floor.
- State the PHP version and extensions.
- State the exact dependency revision used by development and CI.
- State the revisions that were actually tested.
- State the revisions believed compatible but not independently tested.

Do not turn "the API constraint is `^5.0.0`" into "every Axolotl-PM 5.x release is verified". Update the README when implementation uses a newer method, changed packet behavior, extension, or resource-pack assumption.

## Build and release

Inspect the repository's existing build path first. Depending on the project, verify:

- Run `composer install` or the documented dependency setup.
- Run PHP lint and static analysis.
- Run unit or integration tests and a consumer smoke test when applicable.
- Run AxolotlBucketLabs DevTools or the repository's pinned DevTools or VirionTools build with the exact revision selected for the target.
- Inspect PHAR contents, the manifest, autoloading, shaded namespaces, and resources.
- Confirm the artifact name, version, changelog, license, and release notes.

Historical marketplace metadata can explain how an older project was built. When migrating an Axolotl-PM plugin or library to the organization build path, remove `.poggit.yml` and Pharynx build wiring and document the DevTools workflow. Keep a legacy marketplace path only when the user explicitly requires it.

## Release promotion

Use a candidate-first release process when the project publishes versioned artifacts.

Every verified upstream fork that publishes versioned artifacts must keep a detailed `CHANGELOG.md` with a version-by-version maintenance record. Record the source baseline and separate inherited upstream changes from AxolotlBucketLabs changes as described in [repository lifecycle](repository-lifecycle.md#maintained-forks).

- Identify the repository's source of truth for the version. Do not update several version fields independently when one manifest or release configuration already owns it.
- Build the candidate from the exact commit that is intended for release. Record the commit, artifact name, version, and relevant dependency revisions.
- Verify the candidate artifact, manifest, resources, dependencies, namespace shading, and runtime entry point before creating or moving a release tag.
- Promote the verified commit and artifact. Do not rebuild different bytes after verification and call them the same release. If a rebuild is necessary, verify it as a new candidate.
- Create a release, tag, download badge, or latest-release claim only after the corresponding GitHub state and artifact actually exist.
- Keep release notes focused on user-visible behavior, compatibility, migrations, and important fixes. Do not describe a release as stable when only a local build or an unverified CI job exists.
- Link every source or dependency commit mentioned in release notes to its GitHub commit page. Use a short SHA as the link text and the full SHA in the URL, such as ``Built from [`abc1234`](https://github.com/OWNER/REPO/commit/FULL_SHA).`` Verify that the commit resolves in the correct repository before publishing. If it is not publicly addressable, omit the raw SHA and link to the relevant repository or CI run instead. Keep artifact SHA-256 checksums as verification data.

## Completion checklist

Before reporting completion, confirm:

- Confirm that the requested behavior is implemented.
- Confirm that the target API was checked from the actual dependency or source.
- Confirm that code and manifests agree.
- Confirm that README examples run against the current API.
- Confirm that tests, lint, static analysis, and build checks were run when available.
- Confirm that the final artifact was inspected when packaging was part of the task.
- State unsupported compatibility or untested paths explicitly.
