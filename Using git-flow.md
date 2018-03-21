*Git Flow* is a development model described by
[A successful git branching model](http://nvie.com/posts/a-successful-git-branching-model/ "A successful git branching model").

*Git Flow* uses *development* branch as the main branch where all the development takes place,
and *production* branch where all the stable code is pushed to. Code in production should be always working, whereas code in development might be broken.

So the core branches are:
- **master**
- **develop**

Further git-flow uses these supporting branches:
- **feature** (where development of more complex features takes place)
- **release** (where the stabilization before release takes place)
- **hotfix** (where fixing of bugs already in production code base takes place)

## Feature Branch

- Branched from: **develop**
- Merged back to: **develop**

The feature branch is used, to work on new features or improve existing features.
After the feature is ready and finished it will be merged back into the develop branch.

## Release Branch

- Branched from: **develop**
- Merged back to: **master** and **develop**.

Before releasing a new version a *release* branch is created. Here the version number gets bumped and last minute changes, like typo, missing entries are performed.

When the release branch is merged into the master branch, the release branch gets tagged with the new version.

## Hotfix branch

- Branched from: **master**
- Merged back to: **master** and *optionally* **develop**.

When we are developing on the develop branch and a serious bug is reported in the production release that needs immediate fixing, we will be creating a hotfix branch.
On the hotfix branch we will fix the bug, bump the version, and merge the hot fix back in to the master branch. Again we will tag the master branch with the new version.
Depending on whether or not the fix applies to the current development, we will merge the fix back into the develop branch.
