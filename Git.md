## Commands

- `git init` → *initialize new git (under the .git folder)*
- `git add fileName` → *add file to git (now added files are in unstaged area)*
- `git commit -m "message"` → *create commit object (basically give an id to added files) (stage the files)*
- `git tag tagName commitID` → *add a tag to specific commit*

![](https://miro.medium.com/max/1294/1*7oToLmyPzxE02a9TzXG9ow.png)

<br />

- `git status` → *take the status of the git*
- `git diff` → *show the differences between old and new commit*
- `git log —graph —pretty —all`
- `git log —graph —decorate —all`
- `git branch` → *show the branches*
- `git branch -a` → *show all remote and local branches*
- `git branch -d <localbranchname>` → *locally deletes **localbranchname***
- `git push origin --delete <remotebranchname>` → *remotely deletes **remotebranchname***
- `git branch -r`→  *show the remote branches*
- `HEAD^^` → *get the id of two commit before HEAD*

<br />

- `git branch branchName` → *create a branch*
- `git checkout branchName` → *switch to the branch (move head to that branch) (commit will apply to that branch)*
- `git merge branchName` → *merge the branch to head branch*
- `git reset —hard commitID` → *move the branch and head to previous commit*

<br />

- `git clone  sourceFolder destinationFolder`
- `git pull origin branchName` → *origin refers a shorthand name for the remote repository that a project was originally cloned from*
- `git push origin branchName`
- `git push origin —tags` → *push new tags to origin*

<br />

- `git config --global user.email <emailadress>` → user email is set globally (meaning it will be seen from all repositories in the local computer) so that it can be used to make remote pushes
-  `git config --global user.name <username>` → user name is set for the same purpose

<br />

... and lastly

<br />

![](https://miro.medium.com/max/1200/0*tmfbLDU_hIeg0B3B.jpg)

<br />

# References
* https://www.freecodecamp.org/news/how-to-delete-a-git-branch-both-locally-and-remotely/
* https://youtu.be/1ffBJ4sVUb4