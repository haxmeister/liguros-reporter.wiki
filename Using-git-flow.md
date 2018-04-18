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

### Example feature branch usage
So let's say you want to work on a new feature. This is how you would proceed using plain git commands and git-flow helper.

#### Creating a feature branch
When starting work on a new feature, branch off from the develop branch.

```
$ git checkout -b feature/new-feature develop
Switched to a new branch "feature/new-feature"
```
the same with help of *dev-vcs/git-flow*:
```
$ git flow feature start new-feature
Switched to a new branch 'feature/new-feature'

Summary of actions:
- A new branch 'feature/new-feature' was created, based on 'develop'
- You are now on branch 'feature/new-feature'

Now, start committing on your feature. When done, use:

     git flow feature finish new-feature
```

#### Merging a finished feature on develop
If the feature is finished and thoroughly tested, it can be merged into develop branch and incorporated into the next release.

```
$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff feature/new-feature
Updating ea1b82a..05e9557
(Summary of changes)
$ git branch -d feature/new-feature
Deleted branch new-feature (was 05e9557).
$ git push origin develop
```
the same with help of *dev-vcs/git-flow*:
```
$ git flow feature finish new-feature
Switched to branch 'develop'
Already up to date.
Deleted branch feature/new-feature (was 8077dfe).

Summary of actions:
- The feature branch 'feature/new-feature' was merged into 'develop'
- Feature branch 'feature/new-feature' has been locally deleted
- You are now on branch 'develop'
```

> The --no-ff flag causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward. This avoids losing information about the historical existence of a feature branch and groups together all commits that together added the feature.

## Release Branch

- Branched from: **develop**
- Merged back to: **master** and **develop**.

Before releasing a new version a *release* branch is created. Here the version number gets bumped and last minute changes, like typo, missing entries are performed.

When the release branch is merged into the master branch, the release branch gets tagged with the new version.

### Example release branch usage
So let's say you want to release a new version. This is how you would proceed using plain git commands and git-flow helper.

#### Creating a release branch
When starting work on a new release, branch off from the develop branch.

```
git checkout -b release/1.0.0 develop
Switched to a new branch "release/1.0.0"
$ ./bump_version.sh major|minor
Files modified successfully, version bumped to 1.0.0.
$ git commit -a -m "Bumped version number to 1.0.0"
[release/1.0.0 74d9424] Bumped version number to 1.0.0
1 files changed, 1 insertions(+), 1 deletions(-)
```
the same with help of *dev-vcs/git-flow*:
```
$ git flow release start 1.0.0
Switched to a new branch 'release/1.0.0'

Summary of actions:
- A new branch 'release/1.0.0' was created, based on 'develop'
- You are now on branch 'release/1.0.0'

Follow-up actions:
- Bump the version number now!
- Start committing last-minute fixes in preparing your release
- When done, run:

     git flow release finish '1.0.0'

$ ./bump_version.sh major|minor
```

#### Merging a finished release on develop
Now it is time to merge it back to master and create a version tag.
```
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff release/1.0.0
Merge made by recursive.
(Summary of changes)
$ git tag -a 1.0.0
```
To keep the changes made in release, we need to merge them back to develop.
```
$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff release/1.0.0
Merge made by recursive.
(Summary of changes)
$ git branch -d release/1.0.0
Deleted branch release/1.0.0 (was ff452fe).
```
the same with help of *dev-vcs/git-flow*:
```
$ git flow release finish 1.0.0
(Summary of git changes)
Summary of actions:
- Release branch 'release/1.0.0' has been merged into 'master'
- The release was tagged 'v1.0.0'
- Release tag 'v1.0.0' has been back-merged into 'develop'
- Release branch 'release/1.0.0' has been locally deleted
- You are now on branch 'develop'
```

## Hotfix branch

- Branched from: **master**
- Merged back to: **master** and *optionally* **develop**.

When we are developing on the develop branch and a serious bug is reported in the production release that needs immediate fixing, we will be creating a hotfix branch.
On the hotfix branch we will fix the bug, bump the version, and merge the hot fix back in to the master branch. Again we will tag the master branch with the new version.
Depending on whether or not the fix applies to the current development, we will merge the fix back into the develop branch.

### Example hotfix branch usage
Now you need to fix a bug that is already in production.

#### Creating a hotfix branch
```
$ git checkout -b hotfix-1.0.1 master
Switched to a new branch "hotfix-1.0.1"
$ ./bump_version.sh patch
Files modified successfully, version bumped to 1.0.1.
$ git commit -a -m "Bumped version number to 1.0.1"
[hotfix-1.0.1 41e61bb] Bumped version number to 1.0.1
1 files changed, 1 insertions(+), 1 deletions(-)
```
the same with help of *dev-vcs/git-flow*:
```
$ git flow hotfix start 1.0.1
Switched to a new branch 'hotfix/1.0.1'

Summary of actions:
- A new branch 'hotfix/1.0.1' was created, based on 'master'
- You are now on branch 'hotfix/1.0.1'

Follow-up actions:
- Start committing your hot fixes
- Bump the version number now!
- When done, run:

     git flow hotfix finish '1.0.1'
$ ./bump_version.sh patch
(Fix code here)
$ git commit -m "Fixed severe production problem"
[hotfix-1.0.1 abbe5d6] Fixed severe production problem
5 files changed, 32 insertions(+), 17 deletions(-)
```

#### Merging a finished hotfix on master/develop
```
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff hotfix-1.0.1
Merge made by recursive.
(Summary of changes)
$ git tag -a 1.0.1
(Merge to develop)
$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff hotfix-1.0.1
Merge made by recursive.
(Summary of changes)
$ git branch -d hotfix-1.0.1
Deleted branch hotfix-1.0.1 (was abbe5d6).
```
the same with help of *dev-vcs/git-flow*:
```
$ git flow hotfix finish 1.0.1
(Summary of git changes)
Summary of actions:
- Hotfix branch 'hotfix/1.0.1' has been merged into 'master'
- The hotfix was tagged 'v1.0.1'
- Hotfix tag 'v1.0.1' has been back-merged into 'develop'
- Hotfix branch 'hotfix/1.0.1' has been locally deleted
- You are now on branch 'develop'
```

And that is about it. Enjoy whatever method you like.

## Note on git-flow init
Before using the git-flow helper for the first time in your repository you have to initialize the settings.
```
git flow init
Which branch should be used for bringing forth production releases?
   - develop
   - master
Branch name for production releases: [master]

Which branch should be used for integration of the "next release"?
   - develop
Branch name for "next release" development: [develop]

How to name your supporting branch prefixes?
Feature branches? [feature/]
Bugfix branches? [bugfix/]
Release branches? [release/]
Hotfix branches? [hotfix/]
Support branches? [support/]
Version tag prefix? [] v
Hooks and filters directory? [~/funtoo-reporter.wiki/.git/hooks]
```
