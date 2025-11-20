Let's say you need to pull a branch from remote & the branch you don't have in local
* First check if the remote branch is showing in your local (it shouldn't show)
```console
git branch -r
```
* Then fetch the branch from remote (lets say branch name is `feature_branch`)
```console
git fetch origin feature_branch:refs/remotes/origin/feature_branch
```
* Then check if the remote branch is showing in your local again (it should show)
```console
git branch -r
```
* Now create a local branch to track the remote branch
```console
git checkout -b feature_branch origin/feature_branch
```
* Switch to the feature branch
```console
git checkout feature_branch
```