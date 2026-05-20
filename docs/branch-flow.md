# Burner Wallet Branch Flow

This repository uses long-lived integration branches plus short-lived topic
branches. The goal is to keep `master` deployable, give contributors a stable
place to integrate work, and make event or production releases explicit.

## Long-lived branches

| Branch | Purpose | Merge direction |
| --- | --- | --- |
| `master` | Stable release branch. Code here should be reviewed, tested, and safe to deploy. | Receives reviewed release merges from `stage` or hotfix branches. |
| `stage` | Release candidate branch for final verification before `master`. | Receives release candidates from `dev`; merges forward to `master` after approval. |
| `dev` | Shared integration branch for day-to-day work. | Receives reviewed feature and fix branches; periodically promotes to `stage`. |
| `prod` | Optional production pointer for the currently deployed Burner Wallet. | Should only fast-forward from `master` when a deploy is made. |

If the repository only keeps one deployed branch, `prod` can be omitted and
`master` can act as the deploy source.

## Short-lived branches

Create work branches from `dev` unless the change is an urgent production
fix.

- `feature/<short-name>` for new modules, UI changes, or enhancements.
- `fix/<short-name>` for bug fixes that can wait for the next release.
- `hotfix/<short-name>` for urgent fixes based on `master`.
- `docs/<short-name>` for documentation-only work.
- `release/<version-or-event>` for staging a grouped release or event build.

Use lowercase names with hyphens, for example `feature/payment-request-copy` or
`fix/relay-timeout`.

## Normal contribution flow

1. Sync your fork with upstream.
2. Create a branch from `dev`.
3. Make the change in the smallest reviewable set of commits.
4. Open a pull request into `dev`.
5. Wait for review and required checks.
6. After merge, delete the topic branch.

Example:

```bash
git fetch upstream
git checkout dev
git merge --ff-only upstream/dev
git checkout -b feature/my-burner-module
```

If `dev` has not been created yet in your fork, branch from `master` and open
the pull request against `master` until maintainers create or publish `dev`.

## Release flow

Use `stage` as the release candidate branch.

1. Merge `dev` into `stage` when a release or event build is ready.
2. Verify the wallet against the target network and event configuration.
3. Fix release blockers with `fix/*` branches into `dev`, then promote them
   again to `stage`.
4. Merge `stage` into `master` after approval.
5. Tag the release from `master`.
6. If `prod` is used, fast-forward `prod` to the released `master` commit.

Hotfixes start from `master`:

```bash
git checkout master
git pull --ff-only upstream master
git checkout -b hotfix/relay-provider-config
```

Open the hotfix pull request into `master`. After merge, merge `master` back
into `dev` and `stage` so the fix is not lost in the next release.

## Branch protection

Protect long-lived branches in GitHub:

- `master`: require pull requests, one approval, and passing checks before
  merge. Restrict force pushes.
- `stage`: require pull requests and passing checks before merge.
- `dev`: require pull requests before merge, but allow maintainers to merge
  smaller contributor fixes quickly.
- `prod`: if used, restrict pushes to maintainers or deployment automation.

Do not force-push long-lived branches. Rebase or force-push only personal topic
branches that are not shared with another contributor.

## Reviewer checklist

Before merging to `dev`, confirm that the pull request:

- Has a clear title and issue reference when applicable.
- Includes focused commits that are easy to review.
- Describes manual verification or test output.
- Does not include generated files or unrelated formatting churn.

Before promoting to `stage` or `master`, confirm that:

- The release candidate has been tested on the intended network.
- Event-specific configuration is documented.
- Any deploy or rollback notes are captured in the pull request.
