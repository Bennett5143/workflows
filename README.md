# workflows

## PR metadata lint

The reusable PR metadata linter checks pull request titles and head branch names
independently. It does not inspect intermediate commits.

- Titles use `type: description` or `type(scope): description`, with an optional
  `!` before the colon. The scope must be nonempty and contain no whitespace or
  parentheses; the description must contain a non-whitespace character.
- Branches use `type/kebab-case`: lowercase letters and digits separated by
  single hyphens. A verified Dependabot PR author may use a different branch
  name, but its title must still pass.
- Supported types are `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`,
  `build`, `perf`, `style`, and `revert`. Title and branch types need not match.

This repository calls the reusable workflow from the same commit for PRs targeting
`main` on `opened`, `synchronize`, `reopened`, and `edited` events. Other
repositories should use the same event filter and call
`Bennett5143/workflows/.github/workflows/reusable-pr-metadata-lint.yml` pinned to
a reviewed commit SHA. Set `permissions: {}` in the caller; no secrets or
checkout are needed. Make the check required only after confirming a successful
run in the target repository.
