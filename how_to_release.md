# How to release a new version

Branch names and tag formats are defined in the [Branching policy](branching_policy).

## How releases are produced

The workflow `.github/workflows/on_push.yml` runs on every push on `master` and on `release/**`. It builds, tests and packages the application (zip + Inno Setup), then creates a **draft** GitHub release with GitReleaseManager:

- the version is computed by GitVersion (`next-version` in `GitVersion.yml` + existing tags);
- the draft is attached to the milestone `x.y.z` and its release notes are generated from the issues of this milestone;
- if the version contains `beta`, the draft is marked as **pre-release**.

| Pushed commit                    | Computed version | Draft                 |
|----------------------------------|------------------|-----------------------|
| Commit on `master` without tag   | `x.y.z-beta.n`   | Pre-release           |
| Commit tagged `x.y.z`            | `x.y.z`          | Release               |

Nothing is published automatically: a draft must be reviewed and published by hand. Publishing it creates the tag on GitHub (if it does not exist yet).

## Release a beta

1. Merge the PR of the `issue/xxx` branch into `master`.
2. Wait for the CI: it creates the draft pre-release `x.y.z-beta.n`.
3. On GitHub > Releases, review the draft and publish it. GitHub creates the tag `x.y.z-beta.n`.

## Release a final version

1. Find the commit to release on `master` (usually the commit of the last beta):

   ```bash
   git log --oneline
   ```

2. Tag it and create the release branch from it:

   ```bash
   git tag <x.y.z> <commit-hash>
   git switch -c release/<x.y.z> <x.y.z>
   ```

3. Push the tag and the branch. The push of the branch triggers the CI:

   ```bash
   git push origin <x.y.z> release/<x.y.z>
   ```

4. On GitHub > Releases, review the draft `x.y.z` and publish it.
5. Once published, delete the release branch:

   ```bash
   git push origin --delete release/<x.y.z>
   git branch -d release/<x.y.z>
   ```

6. On `master`, bump `next-version` in `GitVersion.yml` to the next version (e.g. `3.14.0` after `3.13.0`), so that the next betas get the right number.
