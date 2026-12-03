# Project discovery and compatibility

Use this reference before changing an unfamiliar project. Read [project-model.md](project-model.md) for the distinction between project roles and integration modes.

## Convention precedence

Resolve decisions in this order:

1. Explicit user requirements.
2. Existing repository behavior and build configuration.
3. The exact source revision for the declared server target and its PHP/API constraints.
4. Axolotl-PM and DevTools conventions for Axolotl-PM targets.
5. Upstream PocketMine-MP source or general PHP guidance when it matches the target or helps a scoped comparison.

Do not replace an existing local convention merely because another style is more familiar.

## First-pass inventory

Use `rg --files` and targeted `rg` searches. Inspect:

- Inspect `composer.json` and `composer.lock` for PHP, server, library, and analysis constraints.
- Inspect `plugin.yml` for plugin identity, main class, API, commands, permissions, dependencies, and load behavior.
- Inspect `virion.yml` for `antigen`, version, API, PHP, and virion dependency metadata.
- Inspect `devtools.yml` for virion injection, build paths, and release behavior.
- Inspect `.github/workflows/` for pinned builders, test matrices, artifact names, and release gates.
- Inspect `README*`, `LICENSE`, `resources/`, `tests/`, `examples/`, and `docs/`.
- Inspect representative classes in `src/`, especially the entry point and one class from each major subsystem.

## Classify the project

Determine its roles separately from its supported integration modes. A reusable API can be a library role delivered through Composer, Virion, or both. A standalone plugin is a plugin role. A repository can have both roles, with separate manifests and separately verified outputs.

Inspect `composer.json`, `virion.yml`, `plugin.yml`, README installation instructions, consumer examples, CI workflows, and release assets. A manifest or Composer package type is evidence to investigate, not proof that a consumer mode is documented or supported. Record only the modes the repository maintains. Keep reusable code separate from plugin lifecycle wiring when both roles are present.

## Establish the real target

Write down the facts that matter to implementation:

- Record the PHP version and extensions.
- Record the server package and exact locked revision. For AxolotlBucketLabs server projects, expect the Axolotl-PM source repository, `axolotl-pm/PocketMine-MP`.
- Record upstream `pmmp/PocketMine-MP` only when the project explicitly supports it or the task requires source comparison.
- Record the API version floor and any upper bound.
- Record the DevTools or VirionTools revision.
- Record supported modes such as Composer consumption, shared virion loading, standalone plugin installation, CLI use, or GitHub Actions integration.
- Check that CI validates each mode the README promises. A source folder, Composer package, plugin PHAR, and virion PHAR are different inputs or outputs.
- Record available test and static analysis commands.

If the repository claims a broad compatibility range but only pins one development revision, preserve that distinction in the README and final report.

## API and invariant grounding

Before using a symbol or changing behavior, establish its source of truth.

- Search the locked dependency, checked-out server source, vendor tree, or generated signature for the exact class, method, event, constant, manifest field, and return type.
- Search existing repository call sites and tests for the established usage. Prefer a proven local pattern when it matches the current contract.
- For AxolotlBucketLabs projects, verify any upstream PocketMine-MP implementation against the locked Axolotl-PM source before using it. For external projects, verify behavior against their declared target. Compare namespaces, signatures, lifecycle timing, return values, exceptions, and supported versions.
- Identify the invariant that the code relies on, such as ownership, event order, thread boundary, shading boundary, persistence format, or cleanup responsibility.
- If a symbol appears only in a prompt, a general memory, or an unrelated example, treat it as unverified until the repository or locked dependency confirms it.

Do not edit around an unverified API assumption. Record the missing evidence and investigate the dependency or source first.
