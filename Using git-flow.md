Git-flow is a development model described by
[I'm an inline-style link with title](http://nvie.com/posts/a-successful-git-branching-model/ "A successful git branching model").

It uses development branch as the main branch where all the development takes place,
and master branch where all the stable code is pushed to. Code in master should
be always working, whereas code in develop might be broken.

Further git-flow uses these supporting branches:
- feature (where development of more complex features takes place)
- release (where the stabilization before release takes place)
- hotfix (where fixing of bugs already in production takes place)
