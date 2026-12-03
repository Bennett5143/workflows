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

## OpenCodeReview

OpenCodeReview is optional, not a required merge check. A review starts only for
an exact `/open-code-review` comment newly created in a PR's Conversation by
GitHub user ID `187534285` (Bennett5143). Issue comments, edits, other authors,
and workflow reruns do not start a review. The workflow resolves the current PR
base and head when it runs.

There is no OCR caller in this repository. For the future `leetclip` caller,
create an Actions secret named `OPENCODE_GO_API_KEY` in that repository and
pass it explicitly. Pin the reusable workflow to a reviewed commit SHA; do not
use `secrets: inherit`. The caller needs `contents: read` and
`pull-requests: write` for the review job:

```yaml
name: OpenCodeReview
on:
  issue_comment:
    types: [created]
permissions: {}
jobs:
  review:
    permissions:
      contents: read
      pull-requests: write
    uses: Bennett5143/workflows/.github/workflows/reusable-open-code-review.yml@<reviewed-commit-sha>
    secrets:
      OPENCODE_GO_API_KEY: ${{ secrets.OPENCODE_GO_API_KEY }}
```

The pinned action checks out the trusted default-branch event revision, fetches
PR objects without checking out the PR head, and passes a revision range to OCR.
The OCR runtime and provider remain trusted components; offline checks do not
prove their behavior or prevent disclosure of PR content to the provider. A
real provider review requires separate approval. If the key is reused across
repositories, rotate it in each affected repository.
