## Branching Policy

This project follows a structured branching strategy to organise development and releases clearly and efficiently.

### 1. **Production Branch: `master`**

* The `master` branch **always reflects the current production state**.
* Only stable, released versions are merged into `master`.

**Example:**
After releasing version `1.2.0`, the corresponding code should be available on the `master` branch.

---

### 2. **Development Branch: `develop`**

* All ongoing development for the next version takes place on the `develop` branch.
* Features, bug fixes, and other changes are first merged into `develop` before being considered for release.

**Example:**
If version `1.2.0` is the latest release, and you're preparing version `1.3.0`, all related development work should be done in the `develop` branch.

---

### 3. **Issue Branches: `issue/xxx`**

* Each GitHub issue should be handled in a dedicated branch named `issue/xxx`, where `xxx` is the issue number.
* This makes it easy to track which changes correspond to which issue.

**Example:**
To fix issue #42, create a branch named `issue/42`.

---

### 4. **Tagging Releases on `develop`**

* Before a version is released, the final state of `develop` should be tagged with that version number.
* This ensures that the version is traceable even if it hasn’t yet been merged into `master`.

**Example:**
If you're currently working on version `1.3.0` but version `1.2.0` hasn’t been released yet, make sure the `develop` branch contains a Git tag `1.2.0` pointing to the release-ready state of that version.

