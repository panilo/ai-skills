---
name: conventional-commits
description: Apply the Conventional Commits convention to branches, commit messages, and pull requests. Use when naming a branch, writing a commit, or preparing a pull request.
---

# Branch, Commit, and Pull Request Convention

Use this convention when you create a branch, commit, or pull request. Keep existing names unchanged unless the user asks you to rename them.

Use one of these types: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, or `test`.

## Choose a scope

Before you create a branch or pull request, look for a Jira ticket key in the task context. If you find one, use it as the scope.

If the task context has no Jira ticket key, ask the user whether a Jira ticket is available. If the user has no ticket, ask whether they want to provide a scope.

If the user does not provide a scope, infer a short scope from the part of the codebase changed. Use lowercase kebab case for a scope that is not a Jira key. Use a Jira key in its original form, such as `PROJ-123`.

## Branches

Name new branches as `<type>/<scope>-<short-kebab-case-description>`, for example `feat/PROJ-123-add-product-search` or `fix/mobile-navigation-overflow`.

When there is no scope, omit `<scope>-` from the name, for example `docs/update-setup-guide`.

Use a type from the list above. Use lowercase words separated by hyphens in the description.

## Commit and pull request titles

Use `<type>(<optional-scope>): <description>`, for example `fix(cart): prevent duplicate submissions` or `feat(PROJ-123): add product search`.

Use a lowercase type. Add the selected scope when one exists. Use a concise description without a final period. Keep the full title at 100 characters or fewer.

Use `!` before the colon to mark a breaking change, for example `feat(api)!: remove the legacy endpoint`.

Use the same title format for pull requests. In the pull request description, summarize the change and report the checks you ran. If the change is breaking, describe the required user action and include a `BREAKING CHANGE:` footer.

## Commit body and footer

Put a blank line between the title and body, and between the body and footer. Keep body and footer lines at 100 characters or fewer, except URLs and email trailers.

Use a `BREAKING CHANGE: <description>` footer when you need to explain a breaking change in more detail. Put a blank line before the footer.
