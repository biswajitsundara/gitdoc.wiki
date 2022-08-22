## Create a new branch
Let's create a new branch in local and push to remote.
* Make sure you are on the branch from where you want to cut the new branch
* Use the command `git branch` to check you are on which branch
* Here the branch name is `feature1`
* Usually the branch names have the naming convention: `yournameORId_ticketId_Desc`
* For example a branch name: `bis_JIRA2020_customerInfo`
<pre>
git checkout -b feature1
git add --all
git commit -m "message"
git push -u origin feature1
</pre>