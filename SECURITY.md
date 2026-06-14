# Badcoin organization security policy

Badcoin is a community-driven project made up of multiple repositories. This
organization-wide policy is a fallback for repositories that do not provide
their own `SECURITY.md`. Repo-local security policies are authoritative for
repo-specific supported versions, reporting channels, scope, and response
expectations.

## Supported repositories and versions

Security support depends on the repository and the maintainers currently
responsible for it. When a repository documents supported branches, release
lines, or versions, use that information first.

If no repo-local policy exists, assume security fixes are considered for:

- The repository's default branch.
- Actively maintained development or release branches named in that repository.

Older, archived, experimental, or unmaintained branches may not receive fixes.

## Reporting a vulnerability

Please do not open public GitHub issues for security-sensitive reports. This
includes, but is not limited to:

- Remote code execution.
- Authentication, authorization, or access-control bypasses.
- Credential, token, cookie, wallet, or private-key exposure.
- SQL injection or unsafe database access.
- Denial-of-service vectors that are cheap to exploit.
- Chain, consensus, wallet, pool, explorer, or service issues with material user
  impact.
- Leaks of production configuration, backups, logs, runtime files, local configs,
  or database dumps.

Use the repository's private vulnerability reporting feature in the GitHub
Security tab when available. If private reporting is not available, open a
minimal public issue that does not include exploit details and clearly says that
you need a maintainer to contact you privately about a security report.

Include, when possible:

- A clear description of the issue and impact.
- The affected repository, branch, version, commit, or deployment context.
- Reproduction steps or proof-of-concept details suitable for private handling.
- Relevant logs or stack traces with secrets removed.
- Whether the issue is already public or known to be exploited.

We prefer reports in English, but will make a reasonable effort to understand
reports in other languages using translation tools.

## Secret-safety rules

Never commit, paste into public issues, attach to pull requests, or otherwise
publish sensitive project or user material, including:

- Credentials, passwords, access tokens, API keys, deploy keys, SSH keys, and
  private keys.
- Browser cookies, session tokens, OAuth refresh tokens, and authentication
  headers.
- Wallet files, wallet backups, seed phrases, private spend keys, node keys, and
  private configuration for wallets or daemons.
- SQL dumps, database backups, table exports, snapshots, and production data.
- Logs, crash dumps, traces, or screenshots that include secrets, user data,
  internal hostnames, private IPs, or tokens.
- Backups, archives, runtime files, cache directories, generated state, and
  temporary files.
- Local configs such as `.env`, unreviewed `*.conf`, editor settings containing
  secrets, or machine-specific deployment configuration.

If sensitive material is accidentally published, notify maintainers immediately.
Assume exposed secrets must be revoked or rotated; deleting a GitHub comment,
commit, branch, or pull request is not enough once material has been exposed.

## Coordinated disclosure

Badcoin prefers coordinated disclosure:

1. The issue is reported privately.
2. Maintainers triage severity and scope.
3. A fix is designed, reviewed, and merged into the appropriate branch or
   branches.
4. Affected repositories, releases, deployments, or users are updated as
   appropriate.
5. Technical details may be shared publicly after users have had a reasonable
   opportunity to update.

The exact timeline depends on severity, complexity, and maintainer availability.
Critical issues affecting funds, keys, consensus, authentication, or public
services should be treated with the highest priority.

## Out of scope

The following are generally not treated as vulnerabilities in a Badcoin
repository unless the repository itself caused or documented the insecure
behavior:

- Misconfigured user systems, firewalls, nodes, wallets, pools, or explorers.
- Compromise of systems not controlled by the relevant Badcoin maintainers.
- Attacks requiring local malware, keyloggers, or physical access.
- Generic internet-scale bandwidth exhaustion.
- Issues in third-party services that merely use Badcoin software.

If you are unsure whether something is in scope, report it privately and let
maintainers triage it.

## Attribution and thanks

Researchers who report valid, previously unknown security issues and work with
maintainers on coordinated disclosure may be credited in documentation, release
notes, or advisories if they wish.

There is currently no organization-wide bug bounty program. Contributions and
reports are handled on a best-effort, community basis unless a repository states
otherwise.
