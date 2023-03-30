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