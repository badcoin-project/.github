# Contributing to Badcoin repositories

Badcoin is an open, community-driven modernization effort. Contributions are
welcome across the organization in the form of peer review, testing,
documentation, issue triage, refactoring, and code patches.

These organization-wide defaults apply only when a repository does not provide
its own `CONTRIBUTING.md`. Repo-local contributing files, developer notes, build
instructions, release notes, and maintainer guidance are authoritative for that
repository.

## Project structure and governance

Badcoin follows an open contributor model. There is no special class of "core
developer" with automatic authority across every repository. For practical
purposes, maintainers are responsible for reviewing, merging, and keeping their
repositories healthy. Trust is earned over time through clear, reliable, and
respectful contributions.

Different Badcoin repositories may serve different parts of the project,
including core software, pool infrastructure, explorers, tools, documentation,
and web properties. Do not assume that instructions from one repository apply
unchanged to another.

## Contributor workflow

All changes should be proposed with pull requests unless a maintainer has
documented another workflow for a specific repository.

1. Fork or branch from the repository you want to change.
2. Create a scoped branch, such as `docs/update-readme`,
   `bugfix/null-config`, `feature/api-filter`, or `refactor/template-loader`.
3. Keep commits atomic and reviewable.
4. Do not mix formatting-only changes, file moves, or generated output with
   functional changes unless the repository maintainer asks for it.
5. Write commit messages that explain why the change exists. A short subject is
   enough for obvious documentation fixes; more complex changes should include a
   short body with reasoning and context.
6. Open a pull request with a focused summary, related issues, testing performed,
   and any known risks.

Use issue references such as `Refs #123`, `Fixes #123`, or `Closes #123` when
appropriate.

## Pull request expectations

Pull requests should be focused. A pull request may fix a bug, add a feature,
update documentation, or refactor existing code, but it should not bundle
unrelated changes together.

In general, pull requests should:

- Describe what changed and why.
- Include tests or verification appropriate to the repository and risk.
- Update documentation when behavior, configuration, support, or operation
  changes.
- Avoid new dependencies unless the benefit is clear and the maintenance cost is
  understood.
- Preserve existing license headers and attribution.
- Avoid publishing credentials, wallet files, SQL dumps, logs with secrets,
  backups, runtime files, local configs, cookies, or other private material.

If a pull request is not ready for review, mark it as a draft or use `[WIP]` in
the title.

## Review language

Badcoin uses familiar open-source review shorthand:

- `ACK` means the reviewer has tested or otherwise verified the change and
  supports merging it.
- `utACK` means the reviewer has reviewed the change but has not tested it.
- `Concept ACK` means the reviewer supports the idea or direction.
- `NACK` means the reviewer does not support merging the change. A NACK should
  include clear technical, security, licensing, or maintenance reasoning.
- `Nit` means a minor, usually non-blocking suggestion.

Reviewers should be specific about what they reviewed, especially when a pull
request changes after review.

## Branches

Use the branch policy in `docs/branch-policy.md` unless a repository provides a
more specific policy. In short:

- `main` is the default integration branch and should stay reviewable.
- `development` may be used by repositories that need a staging branch.
- Scoped branches should be short-lived and named for their purpose.

Merging a pull request is a Git history event. It is not, by itself, a production
deployment.

## Security-sensitive work

Do not open public issues or pull requests containing exploit details,
credentials, private keys, wallet files, production configuration, private
database exports, session cookies, access tokens, or other sensitive material.
Use the repository's `SECURITY.md` if present. If no repo-local policy exists,
use this organization's `SECURITY.md` fallback.

## Licensing

Unless a repository states otherwise, contributions are made under the license
used by that repository. Preserve third-party copyright notices, license headers,
and attribution when modifying or moving existing work.

Thank you for helping keep Badcoin repositories clear, reviewable, and useful to
the community.
