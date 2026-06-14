# Badcoin support

This organization-wide support file is a fallback for repositories that do not
provide their own `SUPPORT.md`. Repo-local support files, README instructions,
documentation, and issue templates are authoritative for repository-specific
help.

## Where to start

Before opening an issue:

- Read the repository README and any docs linked from it.
- Search existing issues and discussions for similar reports.
- Check whether the repository is experimental, archived, under modernization,
  or tied to a specific branch.
- Remove credentials, cookies, wallet files, SQL dumps, logs with secrets,
  backups, runtime files, and local configs before sharing details publicly.

## Good public issues

Public issues are appropriate for reproducible bugs, documentation gaps, small
tasks, maintenance requests, and clearly scoped feature proposals.

Please include:

- The repository, branch, version, or commit you are using.
- Your operating system or relevant runtime environment.
- Clear steps to reproduce the behavior.
- Expected and actual behavior.
- Sanitized logs, screenshots, or error messages when useful.
- Any local changes that may affect the result.

## Security reports

Do not use public issues for vulnerabilities or secret exposure. Follow the
repository's `SECURITY.md` if present. If the repository does not have one, use
the organization fallback in `SECURITY.md`.

## Production and deployment support

Git merges are not production deployments. A merged pull request may still need
release notes, packaging, deployment review, migration planning, service
restart, cache invalidation, monitoring, or rollback planning before it affects
users.

Do not post production credentials, deployment secrets, private host details, or
private operational data in public issues.
