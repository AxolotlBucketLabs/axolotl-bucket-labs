# Public release and marketplace review

Read this reference only when the user asks to prepare a public release, submit to a marketplace, or review whether a plugin is publishable. These are release-policy checks, not universal coding rules. Recheck the destination's current policy before submission.

## Purpose and scope

- The plugin should solve a concrete problem and describe that problem clearly.
- Avoid bundling unrelated features that create bloat or a confusing maintenance boundary.
- A private-server plugin may be intentionally narrow. Do not reject it as "not useful to the majority" unless the destination marketplace requires that criterion.
- When a project duplicates an existing plugin, document the difference in purpose, maintenance status, compatibility, or user value.

## Provenance and completeness

- Submit code and assets with clear authorship and license provenance.
- For a fork or replacement, preserve attribution and check the original license and permission requirements.
- Do not republish an abandoned project as if it were original work.
- A release should be complete and functional. Mark experimental or incomplete features honestly and do not advertise them as stable.
- Do not ship arbitrary remote code execution, unsafe auto-updaters, obfuscated source, or remote behavior that can silently change the plugin's executable logic.

## External services

- Use an external API only when it is reasonably necessary for the feature.
- Document the provider, endpoint purpose, required credentials, data sent, rate limits, failure behavior, and whether a free/usable plan exists.
- Do not use a plugin as unsolicited advertising for a server, paid plan, or unrelated resource.
- Do not add artificial feature restrictions merely to coerce a purchase or subscription.

## Target and compatibility

- Release only against a stable, explicitly supported API target unless the destination has an experimental channel.
- Treat Axolotl-PM as the expected server target for AxolotlBucketLabs releases. Mention upstream PocketMine-MP only when the project intentionally supports it, and verify that compatibility separately.
- Keep plugin name, manifest name, release name, namespace, and artifact name consistent. Do not put version numbers such as `-PM5` in the plugin name.

## User-facing documentation

- Provide an English description for a broad public release, with additional translations where useful.
- Explain purpose and behavior in text. Screenshots or videos alone are not documentation.
- Use clean Markdown with sections for requirements, installation, configuration, commands, permissions, dependencies, compatibility, and license.
- Include a user-readable changelog for updates. Mention breaking changes, migrations, behavior changes, and important fixes rather than cosmetic repository edits.
- Include an SPDX-compatible open-source license at the project root and check licenses for bundled dependencies and assets.

## Library and integration publication

- Treat library as a project role. Treat Composer and Virion as separate ways to consume or package reusable code. A server-facing library commonly supports both when the project maintains both contracts.
- Add a standalone plugin mode only when the project provides independently useful server behavior. Do not create a plugin wrapper just to distribute a library.
- State which roles and integration modes the repository supports. A `composer.json` used for development does not by itself establish a public Composer integration.
- Document Composer package identity and autoloading separately from Virion metadata, consumer shading, plugin installation, resources, and lifecycle behavior.
- When a repository supports both plugin and virion modes, publish separate artifacts and describe each one accurately.

## Final release checklist

Before submission, verify:

- Build the artifact from the intended commit.
- Confirm that the manifest, README, changelog, license, namespace, and version agree.
- Declare required dependencies and optional integrations accurately.
- Confirm that the PHAR or package contains the required source and resources without accidental secrets or development files.
- Confirm that the advertised API target and PHP range match what was actually tested.
- State known limitations and unverified compatibility.
