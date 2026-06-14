# Badcoin branch policy

This organization-wide branch policy is a fallback for repositories that do not
provide their own branch, release, or deployment policy. Repo-local files remain
authoritative for repository-specific branching, release, deployment, and
operator instructions.

## Branch roles

### `main`

`main` is the default integration branch. It should remain reviewable and useful
as the primary place contributors look for current work.

Repositories should protect `main` according to their risk and maturity. Common
expectations include pull-request review, passing required checks when checks
exist, and avoiding direct pushes except for documented maintainer emergencies.

`main` may not always mean production. In some repositories it may be active
development; in others it may track released or deployed work. Read the
repo-local README and docs before making assumptions.

### `development`

Repositories may use `development` as a staging branch for active integration,
modernization, or coordinated work that should not go directly to `main`.

When a repository uses `development`, maintainers should document how and when it
flows back to `main`. Contributors should target the branch named by the
repo-local instructions.

### Scoped branches

Scoped branches should be short-lived and named for their purpose. Examples:

- `docs/org-repo-governance`
- `bugfix/config-validation`
- `feature/explorer-filter`
- `refactor/template-loader`
- `maintenance/dependency-refresh`

Prefer one focused purpose per branch. Avoid long-running personal branches that
silently become alternate integration branches.

## Pull requests

Use pull requests for reviewable changes. Keep pull requests focused, describe
the reason for the change, and include validation appropriate to the repository.

When a pull request depends on another branch or pull request, state that
dependency clearly. Mark work as draft or `[WIP]` until it is ready for review.

## Merges are not deployments

A Git merge records that code, documentation, or configuration changed in a
repository. It does not automatically mean:

- A service was deployed.
- A release was built or published.
- A node, pool, explorer, wallet, or website was restarted.
- A database migration ran.
- Operators have updated their environments.
- Users are protected by the change.

Deployment, release, migration, monitoring, rollback, and operator steps must be
handled through the repo-local process for the affected repository.

## Emergency changes

Emergency changes should still preserve traceability. If maintainers must bypass
the normal review flow, they should follow up with a pull request, issue,
security advisory, release note, or post-incident note as appropriate for the
repository and sensitivity of the issue.
