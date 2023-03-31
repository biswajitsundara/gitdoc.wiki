Consider the Scenario
* Let's say you are working on a branch `JIRA_123_Biswajit` 
* You have made few commits 
* Now you want to go back (restore) to one of the previous commits


### 1. Switch to the specific branch where we need to manipulate
<pre>
git checkout JIRA_123_Biswajit
</pre>

### 2. Get the commit history by using command `git log`
<pre>
C:\Users\biswajit\&gt;git log

commit 737083a9a7f02c9dfaf (HEAD -&gt; JIRA_123_Biswajit, origin/JIRA_123_Biswajit)
Author: Biswajit Sundara &lt;myemail@gmail.com&gt;
Date:   Sat Nov 26 23:20:30 2022 +0530

    card designs

commit 654a6baeea8a94291dbaa
Author: Biswajit Sundara &lt;myemail@gmail.com&gt;
Date:   Wed Oct 19 00:31:22 2022 +0530

    flex box

commit 531d94cdf4184ed
Author: Biswajit Sundara &lt;myemail@gmail.com&gt;
Date:   Tue Oct 18 23:10:29 2022 +0530

    base line
</pre>

### 3. Then reset hard to the specific commit `git reset --hard <commit_id>`
<pre>
git reset --hard 531d94cdf4184ed
</pre>

### 4. Then push the branch to remote `git push -f origin <branch_name>`
<pre>
git push -f origin JIRA_123_Biswajit
</pre>

### 5. Now check the commit history
<pre>
C:\Users\biswajit\&gt;git log

commit 531d94cdf4184ed
Author: Biswajit Sundara &lt;myemail@gmail.com&gt;
Date:   Tue Oct 18 23:10:29 2022 +0530

    base line
</pre>

### 6. Caution
* Please note the previous commits will be deleted from the commit history
* So use this approach when you don't want to keep the commit history.

### 7. Summary
<pre>
git checkout &lt;branch_name&gt;
git log (pick the commit id from the list)
git reset --hard &lt;commit_id&gt;
git push -f origin &lt;branch_name&gt;
</pre>



