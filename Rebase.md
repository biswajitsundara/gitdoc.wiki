 Git Rebase allows us to change the base of our branch to be a different branch
* and thereby incorporate changes from that branch into your own branch.
* When we perform a Git rebase, Git first identifies the common ancestor commit of the two branches involved. 
* It then applies each commit of the branch being rebased one by one on top of the target branch, 
* effectively rewriting the history of the rebased branch. 
* This results in a linear, chronological sequence of commits, 
* which can make it easier to review and understand the development history of a project.

## Caution
Git rebase should be used with caution, especially in a collaborative environment
* It can alter the history of a project and potentially cause conflicts for other team members. 
* It is generally recommended to use Git rebase on local, feature branches before merging them into a shared branch (main or release branch)

## Scenario
* This is a common scenario that we cut a `feature` branch from `master` branch
* We are working on the `feature` branch for some time
* During that time our team mates have merged their code to the `master` branch 
* So our branch is behind lot of commits as of `master` branch
* If we want to merge our code to `master`, we will have so many conflicts
* So before merging, we can `rebase` our branch with `master` so all the latest changes come in
* We resolve the conflicts if there are any and then finally merge to master

![rebase](https://github.com/biswajitsundara/gitdoc/blob/main/rebase.jpg)

## Problem
Let's replicate the scenario
<br><br>**1. Master branch**
* Has a file `hello.html`
* The content of the file is
```html
<html>
   <h1>Hello World</h1>
</html>
```
<br><br>**2. feature/contactus branch**
* Create a new file `contact.html`
* The content of the file is
```html
<html>
   <h1>Contact us</h1>
</html>
```
<br><br>**3. feature/about branch**
* Create a new file `about.html`
* The content of the file is
```html
<html>
   <h1>About us</h1>
</html>
```
* Update the `hello.html` file
```html
<html>
   <h1>Hello World</h1>
   <p>About us</p>
</html>
```
* Create an PR and merge the PR

<br><br>**feature/contactus branch**
* Update the `hello.html` file
```html
<html>
   <h1>Hello World</h1>
   <p>Contact us</p>
</html>
```
* If we go to PR preview, it will say we need to resolve one conflict
* The conflict is on the `hello.html` file

## Solution
1. First, make sure we are on feature branch  `git checkout feature/contactus`
1. Fetch the latest changes from the remote master branch `git fetch origin master`
1. Once latest changes are pulled, start the rebase `git rebase origin/master`
1. If any conflicts occur git will pause and ask to resolve the conflict
1. Edit the file, resolve the conflict and save the changes
1. Then stage the changes using `git add <file>`
1. Continue the rebase process after resolving all the conflicts `git rebase --continue`
1. Repeat steps 4-7 until all changes from the `master` branch have been applied to the `feature` branch.
1. Now the rebase process is complete
1. Push the changes to the remote feature branch `git push --force-with-lease origin feature/contactus`
1. Use `--force-with-lease` option to avoid overwriting any changes that have been made to the feature branch since your last push.
1. That's it! The feature branch should now include all the changes from the `master` branch.

```console
git checkout feature/contactus
git fetch origin master
git rebase origin/master
  |
  | if conflict occurs
  | git add <file>
  | git rebase --continue
  |
git push --force-with-lease origin features/contactus
```

## git rebase origin/master
This is a  git command that replays the changes made on the origin/master branch on top of your current branch.
* When you run this command, Git will first identify the common ancestor commit of your current branch and the origin/master branch.
* It will then apply each commit that exists in origin/main but not in your current branch, one by one, on top of your branch.
* This effectively integrates the changes made in `origin/master` into your branch's history.
* Using git rebase helps keeping the `feature` branch up-to-date with changes made to the master branch
* and helps to ensure a smoother merge when the feature is eventually merged back into the master branch.

## Git Rebase (accept all master changes when conflict)
* force push is safe here
* This will create a commit history but won't create merge commit 
```console
# 1. Get the latest code
git checkout feature/contactus
git fetch origin master

# 2. Rebase using 'ours' (Master) to resolve all conflicts automatically
git rebase -X ours origin/master

# 3. Push safely
git push --force-with-lease origin feature/contactus
```

## Git Rebase (another way)
* Force push is safe here as it will override only your branch
* Your branch is to safe to merge in master also
* If anyone else is working on your branch then their local will be broken, they should fix it.
```console
git checkout feature/contactus
git fetch
git rebase origin/master
git push origin feature/contactus --force
```
Note: instead of git fetch origin master, try `git fetch`
