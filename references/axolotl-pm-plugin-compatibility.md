
# Maintaining an existing plugin for Axolotl-PM

Use this workflow when a user asks to adopt, port, or update an existing plugin for Axolotl-PM. Read it with the [project discovery](project-discovery.md), [official sources](official-sources.md), [plugin workflow](plugin-workflow.md), [quality and security rules](quality-and-security-rules.md), [Virion workflow](virion-workflow.md), [DevTools workflow](devtools-workflow.md), [localization workflow](localization-workflow.md), and [README and release workflow](readme-release.md) references that apply to the task.

A request to document or systematize this workflow authorizes documentation work. It does not authorize updating a plugin's source code. Apply only the migration steps the user asks you to carry out.

## Set the requested boundary

Before editing, record the target plugin or library, its upstream repository when applicable, the requested Axolotl-PM version or latest stable default, the intended local directories, and the requested branch. Identify any dependencies, integrations, locales, and tests the user named.

Treat requests such as "use the latest API", "update every dependency", "audit every issue", "integrate this add-on", or "support 14 languages" as separate scope items. Confirm that each item applies to the selected plugin instead of assuming it does.

When the user requests local-only work, keep the work local. Do not create an organization repository, remote fork, pull request, issue, release, or push unless the user separately asks for that action. Follow the user's branch instruction. Do not create or delete branches unless the request calls for it.

## Establish the source and server baseline

Inspect the upstream repository's owner, default branch, license, current source revision, manifests, README, contributor instructions, build files, dependencies, tests, open and closed issues, and pull requests. Check the local Git status before updating anything. Preserve existing user changes and local commits.

Resolve the Axolotl-PM target from the actual `axolotl-pm/PocketMine-MP` source or package. Unless the user selects another target, use the latest stable Axolotl-PM release or stable source revision available when work begins. Do not use the upstream `pmmp/PocketMine-MP` project as a substitute. Record the exact Axolotl-PM API release or commit, PHP version, required extensions, and server revision used for validation. Keep the plugin API floor, the development dependency, and the server revision tested as separate facts.

For server workspaces, place the plugin in `plugins/<PluginName>/` and shared local libraries in `virions/<LibraryName>/` when those locations match the workspace's build and runtime model. Confirm each directory is its own intended project or dependency checkout. Do not create extra clones or duplicate a library without a current consumer.

## Review dependencies and licenses

Trace direct and transitive dependencies from manifests, Composer files, lockfiles, build declarations, source imports, and runtime integrations. Check [`projects.json`](../projects.json) and the maintained AxolotlBucketLabs repositories first. Prefer an existing organization library or virion when its API, license, server support, and PHP range fit the consumer. Do not add an external equivalent or clone another copy until that check is complete. Update a related project only when the plugin depends on its behavior or the requested compatibility work requires the change.

Inspect each dependency's supported server and PHP versions, current revision, license, tests, and packaging model. Keep Composer and Virion consumption distinct. Make dependency manifests, lockfiles, autoloading, and DevTools declarations agree.

Preserve each source project's license and attribution. Include the required notices when integrating code from another project. A missing upstream license does not permit copying its source. Choose a suitable license for new original code only when the repository owner has authority and the user delegates that choice.

For Axolotl-PM plugin and virion work that needs packaging, resolve AxolotlBucketLabs DevTools `@latest` at task time. Confirm that it supports the selected Axolotl-PM revision and PHP 8.4, then record the exact release and commit. Pin the resolved version in reproducible CI and release workflows. Follow the [DevTools workflow](devtools-workflow.md) and remove `.poggit.yml` and Pharynx-based build wiring when migrating to this path.

## Remove legacy marketplace and Pharynx build configuration

When migrating an Axolotl-PM plugin or library to the organization build path, remove `.poggit.yml` and legacy Pharynx build commands, workflow steps, and configuration. Keep `virion.yml` when the project still provides a virion. Do not remove a runtime library only because it was historically built or distributed through Pharynx. Retain the old distribution path only when the user explicitly requires it.

## Audit all upstream issues and pull requests

Inventory all issue API pages with `state=all`. Include open and closed reports, and record the audit's date, upstream revision, and pagination or query used so the result is reproducible.

For each issue, classify the report as a bug, feature request, support question, duplicate, resolved behavior, or unsupported request. For bug reports, trace the affected code and reproduce the report when practical on the target server. Check closed issues against the current source because their old resolution may no longer apply. If a report cannot be reproduced or lacks enough detail, document that instead of claiming it was fixed.

Inspect every open and closed pull request. Read the full diff, changed files, tests, stated target, and license implications. Compare it with the current plugin and dependency versions. Record whether the change is already present, useful and safe to implement, superseded, incompatible, or out of scope. Do not merge, cherry-pick, or copy a change only because it has a green status.

Keep a concise audit record in the target project when the user asks for an audit. Link each issue or pull request to its disposition and any local fix commit. Do not comment on or reopen upstream reports unless the user authorizes that communication.

## Update behavior and integrate add-ons

Trace each affected feature through its manifest, command registration, event listeners, configuration, persistent data, public API, dependencies, examples, and tests. Preserve existing public APIs and stored data unless the requested change requires a documented migration. Reproduce reported bugs before fixing them when practical.

If the user asks to integrate a companion add-on into the main plugin, inspect its source and license and port only the behavior needed by the main plugin. Keep optional integrations optional, use the dependency's stable public API, and test both with and without the optional plugin when that boundary applies.

Search an unavailable companion project through its forks and credible archives when the user requests it. Verify the source revision and license before using archived code. If no suitable source can be found, record where and how it was searched and leave the integration unimplemented.

## Keep localization complete

Use the [localization workflow](localization-workflow.md) for translation and review. Keep the exact locale list requested by the user or already supported by the target project. Do not infer a locale list from a requested count. Translate in context without machine-translation APIs or tools, and have a reviewer check the result. Keep locale files aligned with the source language's keys, placeholders, command names, permissions, and formatting tokens. Report the languages that were actually reviewed.

## Test commands and forms with Bedrock Engineering Suite

Use [Bedrock Engineering Suite's Golem player simulation](https://github.com/NhanAZ/BedrockEngineeringSuite/blob/main/docs/golem.md) for local runtime checks when the suite and the target server can support the scenario. Build and install the documented Golem and GolemAgent components on a disposable server. Keep the companion data directory and test world private. Do not use a production server for command or form testing.

Enumerate every implemented command from the plugin manifest and source. Use Golem's player command or chat actions to exercise each command. Cover valid input, missing or invalid arguments, permission success and denial, online and offline targets, and the operation's observable result where applicable.

Enumerate every implemented form and test how it opens, each meaningful submission or button path, cancellation, and invalid or missing input. Assert the resulting player message, balance or stored data, permission state, or other observable server behavior. Mark forms as not applicable only when the plugin has none.

Read the current Bedrock Engineering Suite validation guide before testing because its Golem protocol, runtime pin, and commands can change. Save a deterministic scenario or test notes and cite the test result in the audit record. Do not commit private captures, authentication data, player data, or generated server files. If the suite cannot exercise a required behavior, state the limitation and use a focused test that can. Do not claim that a network capture alone tested plugin commands or forms.

## Run quality checks and inspect the build

Configure PHPStan at level `max` for the plugin or library being changed and each related dependency updated as part of the task. Use PHP 8.4 as the minimum and default build runtime for a new or substantially migrated AxolotlBucketLabs project, following [official-sources.md](official-sources.md#php-baseline-and-project-default). Fix reported type and behavior problems at their source. Do not hide findings with ignores or a baseline unless the user specifically authorizes an exception and the reason is documented.

Run the repository's relevant static analysis, PHP syntax checks, automated tests, and supported database checks. Use a disposable server for runtime checks. Exercise every command and form required by the user. Build through the selected DevTools revision and inspect the artifact's manifest, source, resources, translations, and bundled namespaces.

Update the README for the actual installation, configuration, commands, permissions, integrations, compatibility, and license. Add badges only for real workflows or releases that exist. Keep the README and manifests synchronized, and do not claim an API version or runtime behavior that was not tested. Follow the [writing style](writing-style.md).

## Commit and report

When the user asks for local commits, commit each independent fix or update separately on the requested branch. Keep unrelated user changes out of each commit. Do not push or open a pull request unless the user requests it.

Report the source and Axolotl-PM revisions, dependency revisions, license handling, issue and pull request audit coverage, locales checked, commands and forms exercised, DevTools version, build result, checks run, local commit IDs, and any behavior that remains unverified.

Use this record when a task needs a durable handoff:

- **Upstream source:** repository, branch, and commit.
- **Axolotl-PM target:** API release or commit, PHP version, and server revision.
- **Dependencies:** repositories, revisions, licenses, and packaging mode.
- **Issues and pull requests:** complete query scope and recorded dispositions.
- **Localization:** locale list and key or placeholder parity result.
- **Runtime behavior:** command and form scenarios exercised with Bedrock Engineering Suite.
- **Build and checks:** DevTools revision, artifact checks, static analysis, syntax checks, and other tests.
- **Commits:** local commit IDs and one-line summaries.
- **Unverified behavior:** specific checks that could not be run and why.
