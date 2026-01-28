## Branching Policy

This project follows a structured branching strategy to organise development and releases clearly and efficiently.

1. **Master Branch**

   The `master` branch contains the latest released status. By released, it means finalised features, whether in beta or final version.

2. **Feature Branches: issue/xxx**

   Work-in-progress features should be developed in a branch named `issue/xxx`, where `xxx` is the number of the corresponding GitHub Issue.

   > Example: If you are working on issue #42, create a branch named `issue/42`.

3. **Release Branches: release/xxx**

   A `release/xxx` branch, where `xxx` is the version number, is used to prepare and release a final version.

   > Example: To release version 1.3.0, create and use the branch `release/1.3.0`.

4. **Experimental Branches: experimental/xxx**

   An `experimental/xxx` branch, where `xxx` is a short description, is used for experimentation not related to any user story or GitHub Issue.

   > Example: To experiment with a new logging approach, create a branch named `experimental/new-logging`.
