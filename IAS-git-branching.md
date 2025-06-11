# Git Branching Workflow of ias core repo

We adopt an approach similar to the one described by [atlassian](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow).

The master branch is the branch used to make a release.
All the development happens in the develop branch. Each feature to implement is tracked by an issue and implemented in a branch on the develop branch. When the feature is complete a merge request is created and finally the new feature is merged in the develop branch.

All the new features are implemented in the develop branch while the master branch contains the source of the latest release. 
When a new release must be created, the develop branch wis merged in the master branch.

Fixes the the latest release are implemented with a branch in the master and a MR. The fixes can be also merged in the develop branch to have them available in the next release.

With this workflow the content of master and develop is the same when a new release is created. 
They start to diverge as soon as a new feature is added to the develop branch.

Jenkins servers tests the master (latest release) and the develop (latest release plus new feature to be released all together).

### Release numbering

The numbering of each of the release of the &brvbar;AS is composed of 3, optionally 4, numbers: MAIN, MAJOR, MINOR plus the optional PATCH, like v13.1.4.2, with the following meaning
* MAIN: it is increased whenever a major, possibly backward incompatible, release contains big changes
* MAJOR: incremented when there are incompatible API changes
* MINOR: when adding backwards-compatible functionalities
* PATCH: increased for each patch to a release

