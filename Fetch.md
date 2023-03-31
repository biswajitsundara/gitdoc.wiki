Git fetch is a primary command used to download contents from a remote repository.

## Real world Scenario
* Let's say we are working on a project with a team of developers 
* And each developer has their own local branch for working on new features or bug fixes.
* When a developer completes the work in local branch, will push their changes to a shared remote repository
* Other developers also work on their own local branches and push their changes to same remote repository
* To ensure everyone is working with the latest codebase
* Developers can use `git fetch` to periodically check for updates in the remote repository. 

## 
* By running git fetch, developers can download any new changes that have been pushed to the remote repository
* without merging those changes into their local branches.
* Once developers have fetched the latest changes
* They can review the changes and merge them into their local branches if necessary. 
* This helps to keep everyone on the same page and avoid conflicts 
* That could arise from different developers working on the same codebase simultaneously.

## The workflow
1. Be on the `master` branch
```console
git branch
*master
```
2. Run the git fetch command to fetch the latest changes from the remote repository. 
* This will download all the latest changes from the origin remote repository into your local repository, 
* but it will not integrate those changes into your local branch.
```console
git fetch origin
```

3. Review the changes pulled in from remote
* We can view the changes that were fetched by running the `git log` command with the origin/master argument
* This will display the commit history for the `origin/master` branch, 
* which includes all the changes that were fetched in the previous step.
```console
git log origin/master
```

4. Merge the changes to the local branch those are pulled from remote 
* We can run the `git merge` command with the `origin/master` argument to merge the fetched remote changes to the local
```console
git merge origin/master
```

## Notes
* `git fetch origin` will download all new commits made to origin remote repository from the last time we fetched/pulled.
* This will update local copies of the remote-tracking branches, such as `origin/master`, `origin/develop`, and so on
* However, git fetch will not modify your local `master` branch or any other local branches. 
* That means that you will not see any changes or merge conflicts in the local master branch 
* until we explicitly merge or rebase the fetched changes using git merge/ git rebase.
* So, after running `git fetch origin` while on the master branch, 
* you can use git log or other commands to view the fetched changes in the remote-tracking branches
* such as origin/master, and then decide whether to integrate those changes into the local master branch using git merge or git rebase.
