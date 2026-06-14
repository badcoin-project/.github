# Badcoin repository hygiene

This organization-wide hygiene guide is a fallback for repositories that do not
provide their own maintenance rules. Repo-local files remain authoritative for
repository-specific build output, runtime paths, generated files, release
artifacts, deployments, and secrets handling.

## Keep repositories reviewable

Badcoin repositories should favor clear, focused changes that are easy to review
later. Contributors should:

- Keep formatting-only work separate from behavior changes.
- Avoid unrelated file moves or generated output in feature and bug-fix pull
  requests.
- Explain why a change exists, not only what changed.
- Include validation appropriate to the repository.
- Preserve attribution, copyright notices, and license headers.

## Do not commit secrets or local state

Never commit or attach sensitive or machine-local material, including:

- Credentials, passwords, access tokens, API keys, deploy keys, SSH keys, and
  private keys.
- Browser cookies, session tokens, OAuth refresh tokens, and authentication
  headers.
- Wallet files, wallet backups, seed phrases, private spend keys, node keys, and
  private wallet or daemon configuration.
- SQL dumps, database backups, table exports, snapshots, and production data.
- Logs, traces, crash dumps, screenshots, or copied terminal output containing
  secrets, user data, internal hostnames, private IPs, or tokens.
- Backups, archives, runtime files, cache directories, generated state, PID
  files, lock files, and temporary files.
- Local configs such as `.env`, unreviewed `*.conf`, editor settings containing
  secrets, or machine-specific deployment configuration.

If a repository needs sample configuration, provide sanitized examples such as
`.env.example` or documented placeholder values.

## Handle accidental exposure quickly

If sensitive material is committed or posted:

1. Stop sharing the material publicly.
2. Notify maintainers through the repository security process.
3. Rotate or revoke exposed credentials, keys, cookies, or tokens.
4. Treat wallet files, private keys, and seed phrases as compromised.
5. Coordinate history cleanup only after rotation decisions are made.

Deleting a branch, issue comment, pull request, or commit does not guarantee the
material is gone.

## Generated and runtime files

Generated files should be committed only when the repository expects them to be
versioned. Runtime files, caches, local database state, temporary artifacts, and
machine-specific output should stay out of Git unless repo-local docs explicitly
say otherwise.

When in doubt, ask in the pull request before adding generated or operational
files.

## Repository-local authority

Organization defaults help new repositories start with consistent expectations,
but they are not a substitute for repository-specific instructions. Core, pool,
explorer, tool, and web repositories may have different testing, release,
deployment, and operational needs.

Read the local README, docs, templates, and maintainer notes before changing a
repository.
