The git merge command integrates the branch to the current branch

## Fast Forward Merge
* Let's say we cut a `feature` branch from the `master` branch
* We made few changes on the `feature` branch and in `master` branch there are no new changes after the feature branch was cut
* Now if we merge the feature branch to the master branch it is called `fast forward` merge.
* Because in this the branch being merged has all its changes ahead of the current branch.
* So instead of creating a new merge commit, Git can simply move the current branch pointer forward to the latest commit of the other branch.
* So the `master`(head) pointer will be moved to the latest commit of the `feature` branch
* This results in a linear history and a cleaner git log. 
* When we use the `git merge` command, it will check the current branch's history and if the changes are linear it will go for fast forward merge.
```console
//1. Currently on master branch
git branch
*master

//2. create a feature branch
git checkout -b feature/help

//3. Create a file and commit to the feature branch
create a file 'help.html'
git add --all
git commit -m "help"
git push -u origin feature/help

//4. Be on the branch to which the other branch 
//will be merged (master <--- feature/help)
git checkout master

//5. Merge the feature branch
git merge feature/help

Updating 137f151..9b5c4ff
Fast-forward
 help.html | 12 ++++++++++++
 1 file changed, 12 insertions(+)
 create mode 100644 help.html

//6. Push the local branch updates to remote
git push -u origin master
```
Note that a fast-forward merge can only be performed when there are no other changes made to the current branch after the branch being merged was created. 