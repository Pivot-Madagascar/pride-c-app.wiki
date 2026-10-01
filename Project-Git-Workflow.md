This repository uses a **trunk-based workflow**. All day-to-day work happens on short-lived branches taken off `dev`, and `dev` is periodically merged into `main` to cut production releases, which are automated with [release-please](https://github.com/googleapis/release-please).

## Overview

```mermaid
gitGraph
    commit id: "v1.0.0" tag: "v1.0.0"
    branch dev
    checkout dev
    branch "123-add-login"
    commit
    commit
    checkout dev
    merge "123-add-login" id: "feat: add login (#45)"
    branch "130-fix-timeout"
    commit
    checkout dev
    merge "130-fix-timeout" id: "fix: handle timeout (#46)"
    checkout main
    merge dev id: "release PR merged" tag: "v1.1.0"
```

| Branch | Purpose | Merges into |
| ------ | ------- | ----------- |
| `main` | Production. Every commit here is releasable and tagged by release-please. | n/a |
| `dev` | Integration branch. Latest completed work. | `main` (for releases) |
| `<issue-number>-<description>` | Short-lived branch for a single feature or fix. | `dev` |

## Branch Naming

Branches are named after the GitHub issue they address, followed by a short kebab-case description:

```
<issue-number>-<description>
```

Examples:

- `123-add-login-page`
- `42-internationalization-and-localization-support`

## Day-to-Day Development

1. **Pick up an issue.** Make sure there is a GitHub issue describing the work.
2. **Branch off `dev`.**
   ```bash
   git checkout dev
   git pull origin dev
   git checkout -b 123-add-login-page
   ```
3. **Commit as you go.** Commit messages on your feature branch are free-form because they will be squashed, but small, meaningful commits make review easier.
4. **Keep your branch fresh.** Rebase or merge `dev` into your branch regularly to avoid long-lived divergence.
5. **Open a pull request into `dev`.** See [Pull Requests](#pull-requests) below.
6. **Squash merge** once approved. Delete the branch after merging.

Keep branches small and short-lived. If a feature is large, break it into increments that can each be merged to `dev` safely.

## Pull Requests

- **Target branch:** `dev`
- **Merge method:** **Squash and merge** only
- **PR title must follow [Conventional Commits](https://www.conventionalcommits.org/).** On squash merge, the PR title becomes the commit message on `dev`, and release-please uses it to determine the next version and generate the changelog.

### Conventional commit format

```
<type>(<optional scope>): <description>
```

| Type | Use for | Version bump |
| ---- | ------- | ------------ |
| `feat` | A new feature | Minor |
| `fix` | A bug fix | Patch |
| `perf` | A performance improvement | Patch |
| `docs` | Documentation only | None |
| `refactor` | Code change that neither fixes a bug nor adds a feature | None |
| `test` | Adding or correcting tests | None |
| `build` / `ci` | Build system or CI changes | None |
| `chore` | Maintenance and other changes | None |

Append `!` after the type/scope (e.g. `feat!: drop Node 16 support`) or include a `BREAKING CHANGE:` footer for a **major** version bump.

Examples:

```
feat(auth): add login page
fix: handle timeout when fetching user profile
docs: update setup instructions
feat(api)!: remove deprecated v1 endpoints
```

> **Tip:** Because only the PR title ends up in the history, take care to get it right before merging. Reference the issue in the PR description (e.g. `Closes #123`) so it is closed automatically.

### Pull request requirements

Before a PR can be merged into `dev`:

- [ ] **Approval:** at least one reviewer has approved the PR.
- [ ] **CI checks pass:** all required status checks are green.
- [ ] **Linked issue:** the PR description references the issue it resolves using a closing keyword (e.g. `Closes #123`), so the issue is closed automatically on merge.

## Releasing to Production

Releases are managed by **release-please**.

1. Work accumulates on `dev` via squash-merged PRs.
2. When ready to release, open a PR from **`dev` into `main`** and merge it using a **regular merge commit** (not squash or rebase). This preserves every conventional commit from `dev` in `main`'s history, which release-please needs to calculate the version bump and build an accurate changelog.
3. On the push to `main`, release-please opens (or updates) a **release PR** that:
   - bumps the version based on the conventional commits since the last release
   - updates `CHANGELOG.md`
4. Review and **merge the release PR**. release-please then creates the Git tag and GitHub Release.
5. Any deployment automation triggered by the release or tag runs from there.

> **Do not** manually edit version numbers or `CHANGELOG.md`; release-please owns them.

## Hotfixes

Urgent fixes follow the standard workflow:

1. Branch off `dev` (`<issue-number>-<description>`).
2. Open a PR into `dev` with a `fix:` conventional commit title and squash merge it.
3. Merge `dev` into `main` right away and merge the resulting release-please PR to ship it.

Because `dev` is merged into `main` as a whole, any other completed work on `dev` will be included in that release. Keep `dev` in a releasable state so a fix can ship at any time. 

## Quick Reference

| I want to... | Do this |
| ------------ | ------- |
| Start new work | Branch `<issue-number>-<description>` off `dev` |
| Submit work | PR into `dev` with a conventional commit title |
| Merge a PR | Squash and merge, then delete the branch |
| Ship to production | Merge `dev` into `main`, then merge the release-please PR |
