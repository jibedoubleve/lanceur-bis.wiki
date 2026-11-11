### How to release a hotfix?

Here's the process about how to add a fix to an already released version and release it.

### Why?

- *master* always contains the latest state of the code. When a bug is found in a released version, *master* may already contain new features that are not ready to be released.
- A hotfix lets you release **only the fix** on top of the released version, without the work in progress.
- The fix is **always done on *master* first**, then copied to the released version. This way the fix can never be forgotten and the bug won't come back in the next release.

### Use case

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'master'}}}%%
gitGraph
  commit id: "init"
  branch issue/1234
  commit id: "feature A"
  checkout master
  merge issue/1234 tag: "1.1.0"
  branch issue/1235
  commit id: "feature B"
  checkout master
  merge issue/1235 tag: "1.2.0"
  branch release/1.2.x
  checkout master
  branch issue/1236
  commit id: "feature C"
  checkout master
  branch bug/1237
  commit id: "fix bug"
  checkout master
  merge bug/1237
  checkout release/1.2.x
  cherry-pick id: "fix bug" tag: "1.2.1"
  checkout master
  merge issue/1236 tag: "1.3.0"
```

### Release 1.1
 - Create a branch for the feature (name the branch *issue/1234*), implement it and send a PR
 - When PR integrated into *master*, you can delete the feature branch
 - When all the features are integrated, tag *master* with *1.1.0* and release it

### Release 1.2
 - Create a branch for the feature (name the branch *issue/1235*), implement it and send a PR
 - When PR integrated into *master*, you can delete the feature branch
 - When all the features are integrated, tag *master* with *1.2.0* and release it

### Release 1.3
 - Create a branch for the feature (name the branch *issue/1236*), implement it and send a PR
 - You find a bug in 1.2
 - Create a branch *bug/1237*, fix the bug and send a PR to *master*
 - When merged into *master*, delete the bug branch
 - Create a branch *release/1.2.x* from the tag *1.2.0* and cherry-pick the commit of the fix into it
 - Wait for the CI to pass on *release/1.2.x*, tag the commit with *1.2.1* and release it
 - When 1.3 is released and 1.2 is no longer supported, you can delete the branch *release/1.2.x* (the tags *1.2.0* and *1.2.1* are kept)

### Commands

```bash
# Create the release branch from the released version
git switch -c release/1.2.x 1.2.0

# Copy the fix from master (-x adds a reference to the original commit)
git cherry-pick -x <sha-of-the-fix>

# Tag and release
git tag -a 1.2.1 -m "Hotfix bug/1237"
git push origin release/1.2.x 1.2.1
```

### Rules
 - Never fix directly on *release/1.2.x*: always fix on *master* first, then cherry-pick
 - Never merge *release/1.2.x* into *master*: *master* already contains the fix
 - If another bug is found in 1.2, reuse *release/1.2.x* (or recreate it from the tag *1.2.1*) and tag *1.2.2*