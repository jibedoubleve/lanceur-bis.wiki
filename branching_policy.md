# Branching Policy

This page is the **reference** for branch names and version tags. The procedures that use them are described in [Release new version](how_to_release) and [Release hotfix](how_to_hotfix).

## Branches

| Branch             | Purpose                                                                 | Created from                       | Lifetime                              |
|--------------------|-------------------------------------------------------------------------|------------------------------------|---------------------------------------|
| `master`           | Latest state of the code                                                | —                                  | Permanent                             |
| `issue/xxx`        | Any work tracked by a GitHub issue: feature, bug fix, maintenance       | `master`                           | Deleted once the PR is merged         |
| `release/x.y.z`    | Hotfix of a released version only                                       | The tag of the released version    | Deleted once the release is published |
| `experimental/xxx` | Experimentation not related to any GitHub issue                         | `master`                           | Until the experiment ends             |

### master

`master` contains the **latest state of the code**. It can contain features that are not released yet as a final version.

Every push on `master` builds a **beta** (see [Versions and tags](#versions-and-tags)).

### issue/xxx

All the work goes in a branch named `issue/xxx`, where `xxx` is the number of the GitHub issue, **whatever its type** (feature, bug, maintenance…). The branch is merged into `master` through a PR.

> Example: to work on issue #42, create a branch named `issue/42`.

### release/x.y.z

A `release/x.y.z` branch is used **only for a hotfix**: it is created from the tag of the released version, and receives the cherry-pick of the fix (see [Release hotfix](how_to_hotfix)).

A normal release needs no branch: the final version is built when its tag is pushed on `master` (see [Release new version](how_to_release)).

No commit is ever made directly on a release branch, except the cherry-pick of a hotfix.

> Example: to fix version 1.2.0, create the branch `release/1.2.1` from the tag `1.2.0`.

### experimental/xxx

An `experimental/xxx` branch, where `xxx` is a short description, is used for experimentation not related to any GitHub issue.

> Example: to experiment with a new logging approach, create a branch named `experimental/new-logging`.

## Versions and tags

| Tag            | Example         | GitHub release        | Built from                         |
|----------------|-----------------|-----------------------|------------------------------------|
| `x.y.z-beta.n` | `3.14.0-beta.1` | Pre-release           | Every push on `master`             |
| `x.y.z`        | `3.13.0`        | Release (**Latest**)  | Push of the tag `x.y.z` on `master` |

- `x.y.z` is the next version to release: all the betas of `3.14.0` precede the final `3.14.0`.
- Tags are lightweight tags (no `-a`).

## How the version is computed

The version is computed by GitVersion (`GitVersion.yml`, workflow `GitHubFlow/v1`) from the last tag and the [Conventional Commits](https://www.conventionalcommits.org/) made since (see `CONTRIBUTING.md`):

| Commit message since the last tag              | Example                                  | Increment |
|------------------------------------------------|------------------------------------------|-----------|
| Any type with `!` (breaking change)            | `feat(#1600)!: Drop the legacy settings` | Major     |
| `feat`                                         | `feat(#1521): Support new chart types`   | Minor     |
| `fix`, `perf`, or any other type               | `fix(#1583): Fix crash on startup`       | Patch     |

- The strongest increment found since the last tag is applied **once**: ten `feat` commits after `3.13.0` give `3.14.0`, not `3.23.0`.
- An untagged commit on `master` gets the label `beta`: `x.y.z-beta.n`, where `n` increases with each commit.
- A commit on an `issue/xxx` branch gets the label `alpha-issue.xxx` (local builds only: nothing is released from these branches).
- There is no version to bump by hand in `GitVersion.yml`.
