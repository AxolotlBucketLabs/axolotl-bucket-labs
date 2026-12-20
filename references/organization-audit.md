# Repository audit sequence

Use this reference when auditing or changing an AxolotlBucketLabs repository, repository registry, team access, or ruleset.

## Organization-wide README, badge, and release audit

Use this procedure to compare project presentation across the organization. Audit each repository and its maintained output, not just one README per repository. The goal is a consistent voice and truthful signals with content tailored to each project's role and consumers. Do not impose one badge count, README template, release channel, or release note layout on every project.

Read [project-model.md](project-model.md) to classify roles, integration modes, and actual delivery paths. Apply [readme-release.md](readme-release.md) for README and badge expectations, [repository-lifecycle.md](repository-lifecycle.md) for versioning and release notes, and [writing-style.md](writing-style.md) for prose.

### Build the current inventory

1. List the repositories available from the live organization inventory and compare them with [`projects.json`](../projects.json). Include active and archived repositories. Mark inaccessible repositories and registry mismatches as evidence limits or audit findings instead of silently omitting them.
2. Confirm each repository's live default branch, visibility, and archive state. Treat the registry as declared policy, not proof of current GitHub state.
3. For every repository, identify its primary reader, declared role, supported integration modes, actual output, and maintained delivery path. When those do not agree, inspect the README, manifests, workflows, package metadata, release assets, and consumer instructions before classifying the repository.
4. Read the default-branch README and inspect each badge's image target and destination. Check whether the linked workflow, license, package, release, compatibility source, or community page exists and supports the claim.
5. Inspect the latest release or published snapshot for every repository with a release path. Review the previous release when available to assess whether the project uses a stable style. Review all historical releases only when the task asks for a historical audit.

### Compare shared rules and project-specific choices

For each project and each separately maintained output, check that:

- The README identifies the project, names its audience, and gives the primary consumer a clear next step.
- Sections describe the role and actual usage path. Projects with multiple outputs distinguish their install, integration, compatibility, and migration instructions.
- Badges describe real, useful status or distribution signals, resolve to working destinations, and do not overstate support.
- Badges follow the canonical CI, primary distribution, compatibility, license, and Discord slot order in [readme-release.md](readme-release.md). Omit inapplicable slots among the first four without reordering the rest. Every README, including archived repositories, must retain the exact required Discord badge and invite.
- A release or package badge appears only when its service is a maintained delivery path. Missing GitHub Releases are not a defect when another documented path or an intentional no-release policy fits the project.
- Release titles, tags, manifests, package versions, and assets agree where those values form one version contract.
- Release notes explain user-visible changes and consumer actions in a concise, factual voice. Their headings and length may differ when the artifact or change calls for it.
- Archived repositories direct readers to a successor when one exists and do not present stale support or distribution claims as current. They still include the required organization Discord badge.

Classify each observation as aligned, an intentional project-specific choice, a confirmed mismatch, stale or unsupported information, or not verifiable from available evidence. A different set of applicable badges among the first four slots, README section order, release channel, or release-note layout is not a mismatch by itself. A missing or different Discord badge is a confirmed mismatch. Badge slots should still follow the shared canonical order. Confirm the project's actual consumer path before recommending other changes.

### Report findings

Use a compact matrix with one row per repository and separate rows for distinct outputs when needed. Include:

- Repository link and live status.
- Declared and observed project role, primary reader, and maintained output.
- README fit and any material missing or stale content.
- Badge signals, destinations, and whether each signal is relevant and supported.
- Release or delivery path, latest version or snapshot identity when present, and release-note fit.
- Classification, finding, and links to the evidence.

Separate confirmed consistency issues from acceptable project-specific variation and evidence gaps. Do not create a permanent audit snapshot in the skill repository unless a current workflow or owner needs to maintain it. A one-time audit report should describe the checked repositories and scope so it can be repeated against live state.

## Discover the target

1. Read the current local instructions and working tree status.
2. Read the Git remote and confirm the owner is `AxolotlBucketLabs`.
3. Read the live repository metadata, default branch, visibility, license, homepage, topics, and archive state.
4. Read the root `projects.json`, `members.json`, and `roles.json` records when the task depends on organization policy. Read the target repository's README, Composer metadata, plugin and virion manifests, workflows, and release files. Compare declared project roles and supported integration modes with those sources. Do not infer a library role from a Composer package type or manifest alone.

## Check repository state

- Confirm the default branch is `main`.
- List branches and look for stale branches such as `master`, `pm5`, or an old documentation branch.
- Check workflows for triggers that target old branches.
- Check status checks on the current `main` commit and compare them with the required contexts in the live ruleset.
- Search current tracked files for stale organization Discord invites, old badge server IDs, private links, prompt context, and unsupported claims.

## Check team access

Use the organization team repository endpoint for the team permission. Confirm:

- The `Lab Associates` team exists.
- The intended member has an active team membership.
- The team has `maintain` access on the intended repository.
- The team does not have `admin` access unless explicitly requested.
- The member is not in the `main-baseline` bypass list unless explicitly requested.

Do not use public repository visibility as proof of explicit access. Do not replace a team policy with a long list of direct collaborator grants unless the project needs an exception.

## Check the ruleset

Inspect the repository's `main-baseline` ruleset and verify:

- It is active and targets `refs/heads/main`.
- It requires one approval.
- The latest push approval must come from another person.
- Stale approvals and unresolved review threads are handled according to policy.
- Required status checks are real contexts produced by the repository workflows.
- The bypass list contains only the authorized actor.

## Verify after a write

After changing GitHub state:

1. Read the live object again through the API or GitHub interface.
2. Verify the repository, team, permission, ruleset, or metadata at the same boundary that was changed.
3. Check the hosted workflow if a workflow or required status check changed.
4. Check the pushed commit and local working tree separately.

Report any layer that was not verified. Do not turn a successful API response into a claim that a workflow, release, or runtime artifact is healthy.
