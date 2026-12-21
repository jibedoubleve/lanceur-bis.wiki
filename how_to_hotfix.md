# How to release a hotfix

How to add a fix to an already released version and release it. Branch names and tag formats are defined in the [Branching policy](branching_policy).

> [!WARNING]
> **This procedure does not work with the current CI.** Since #1545, the final release is built by `release_draft.yml`, which rejects a tag that is not on `master` (*"The tag x.y.z is not on master."*), and `on_push.yml` no longer builds the `release/**` branches. The tag of a hotfix is on `release/x.y.z`, not on `master`: no draft is created. Until the workflow supports hotfixes, see #1598.

## Why?

- *master* always contains the latest state of the code. When a bug is found in a released version, *master* may already contain new features that are not ready to be released.
- A hotfix lets you release **only the fix** on top of the released version, without the work in progress.
- The fix is **always done on *master* first**, then copied to the released version. This way the fix can never be forgotten and the bug won't come back in the next release.

## Use case

Version 1.2.0 is released, feature C (issue #1236) is in progress on *master*, and a bug (issue #1237) is found in 1.2.0.

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'master'}}}%%
gitGraph
  commit id: "init"
  branch issue/1235
  commit id: "feature B"
  checkout master
  merge issue/1235 tag: "1.2.0"
  branch release/1.2.1
  checkout master
  branch issue/1236
  commit id: "feature C"
  checkout master
  branch issue/1237
  commit id: "fix bug"
  checkout master
  merge issue/1237
  checkout release/1.2.1
  cherry-pick id: "fix bug" tag: "1.2.1"
  checkout master
  merge issue/1236 tag: "1.3.0"
```

1. Create a branch *issue/1237*, fix the bug and send a PR to *master*.
2. When merged into *master*, delete the branch *issue/1237*.
3. Create a branch *release/1.2.1* from the tag *1.2.0* and cherry-pick the commit of the fix into it.
4. Tag the cherry-picked commit with *1.2.1* and push the branch and the tag: the CI should build the draft release *1.2.1* (see the warning above).
5. On GitHub > Releases, review the draft *1.2.1* and publish it.
6. Once published, delete the branch *release/1.2.1* (the tags *1.2.0* and *1.2.1* are kept).

## Commands

```bash
# Create the release branch from the released version
git switch -c release/1.2.1 1.2.0

# Copy the fix from master (-x adds a reference to the original commit)
git cherry-pick -x <sha-of-the-fix>

# Tag and push the branch and the tag
git tag 1.2.1
git push origin 1.2.1 release/1.2.1

# Once the release is published
git push origin --delete release/1.2.1
git branch -d release/1.2.1
```

## Rules

- Never fix directly on the release branch: always fix on *master* first, then cherry-pick.
- Never merge the release branch into *master*: *master* already contains the fix.
- If another bug is found in 1.2, start again from the tag *1.2.1* with a branch *release/1.2.2*.
- The release notes are generated from the milestone *1.2.1*: create it on GitHub and assign the issue of the fix to it before pushing.
