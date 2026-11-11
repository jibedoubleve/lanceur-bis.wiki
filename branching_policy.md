# Branching Policy

This page is the **reference** for branch names and version tags. The procedures that use them are described in [Release new version](how_to_release) and [Release hotfix](how_to_hotfix).

## Branches

| Branch             | Purpose                                                                 | Created from                       | Lifetime                              |
|--------------------|-------------------------------------------------------------------------|------------------------------------|---------------------------------------|
| `master`           | Latest state of the code                                                | —                                  | Permanent                             |
| `issue/xxx`        | Any work tracked by a GitHub issue: feature, bug fix, maintenance       | `master`                           | Deleted once the PR is merged         |
| `release/x.y.z`    | Triggers the build of the final version `x.y.z`                         | The commit tagged `x.y.z`          | Deleted once the release is published |
| `experimental/xxx` | Experimentation not related to any GitHub issue                         | `master`                           | Until the experiment ends             |

### master

`master` contains the **latest state of the code**. It can contain features that are not released yet as a final version.

Every push on `master` builds a **beta** (see [Versions and tags](#versions-and-tags)).

### issue/xxx

All the work goes in a branch named `issue/xxx`, where `xxx` is the number of the GitHub issue, **whatever its type** (feature, bug, maintenance…). The branch is merged into `master` through a PR.

> Example: to work on issue #42, create a branch named `issue/42`.

### release/x.y.z

A `release/x.y.z` branch is created from the commit tagged `x.y.z`. Pushing it triggers the CI, which builds the final version `x.y.z`.

- For a normal release, the tagged commit is on `master` (see [Release new version](how_to_release)).
- For a hotfix, the tagged commit is the cherry-picked fix on top of the previous release (see [Release hotfix](how_to_hotfix)).

No commit is ever made directly on a release branch, except the cherry-pick of a hotfix.

> Example: to release version 1.3.0, create the branch `release/1.3.0` from the tag `1.3.0`.

### experimental/xxx

An `experimental/xxx` branch, where `xxx` is a short description, is used for experimentation not related to any GitHub issue.

> Example: to experiment with a new logging approach, create a branch named `experimental/new-logging`.

## Versions and tags

| Tag            | Example         | GitHub release        | Built from                    |
|----------------|-----------------|-----------------------|-------------------------------|
| `x.y.z-beta.n` | `3.14.0-beta.1` | Pre-release           | Every push on `master`        |
| `x.y.z`        | `3.13.0`        | Release (**Latest**)  | Push of `release/x.y.z`       |

- The version number is computed by GitVersion from `next-version` in `GitVersion.yml` and the existing tags.
- `x.y.z` is the next version to release: all the betas of `3.14.0` precede the final `3.14.0`.
- Tags are lightweight tags (no `-a`).
