# GitHub ruleset exports

This directory contains versioned `main-baseline` exports for active projects in `projects.json`. Each filename matches its repository name. Archived repositories remain in the project registry but do not have active-branch exports.

The baseline targets `main`, requires one approval from someone other than the latest pusher, dismisses stale approvals, requires resolved review threads, and blocks deletion and force pushes. Each export records the repository's available required status checks. Projects without a hosted status check have an empty required check list. The normal bypass is limited to `NhanAZ`.

An export is configuration data. It does not apply itself or prove that the live GitHub ruleset matches. Import changes through GitHub and verify the live ruleset separately.
