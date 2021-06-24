## Commands

- `git init` → *initialize new git in the current directory (under the .git folder)*
- `git add fileName` → *add file to git (now added files are in unstaged area)*
- `git commit -m "message"` → *create commit object (basically give an id to added files) (stage the files)*
- `git pull repositoryname branchname` → *gets the changes made in remote and merges them with the local branch, It is actually combination of **git fetch** and **git merge***
- `git fetch repositoryname` → *brings all the changes that are made on remote repository to the local repository but doesn't merge them*
- `git merge branchName` → *merge the branch to head branch*
- `git branch branchName` or `git checkout -b branchname`→ *create a branch*
- `git checkout branchName` → *switch to the branch (move head to that branch) (commit will apply to that branch)*
- `git reset —hard commitID` → *move the branch and **head** (pointer to the latest commit of the current branch) to previous commit*
- `git tag tagName commitID` → *add a tag to specific commit*

![](https://miro.medium.com/max/1294/1*7oToLmyPzxE02a9TzXG9ow.png)

<br />

- `git status` → *take the status of the git*
- `git diff` → *show the differences between old and new commit*
- `git log` → *shows entire git log history in chronological order*
- `git log —graph —pretty —all`
- `git log —graph —decorate —all`
- `git branch` → *show the branches*
- `git branch -a` → *show all remote and local branches*
- `git branch -d localbranchname` → *locally deletes **localbranchname***
- `git push origin --delete remotebranchname` → *remotely deletes **remotebranchname***
- `git branch -r`→  *show the remote branches*
- `HEAD^^` → *get the id of two commit before HEAD*
- `git rm --cached filename` → *removes a file from the staging area*
- `git rm -f filename` → *forces and deletes a file*

<br />

- `git clone sourceFolder destinationFolder` → *downloads a remote repository into the users local destinationFolder*
- `git pull origin branchName` → *origin refers a shorthand name for the remote repository that a project was originally cloned from*
- `git push origin —-tags` → *push new tags to origin*

<br />

- `git config --global user.email emailadress` → user email is set globally (meaning it will be seen from all repositories in the local computer) so that it can be used to make remote pushes
-  `git config --global user.name username` → user name is set for the same purpose

<br />

... and lastly

<br />

![](https://miro.medium.com/max/1200/0*tmfbLDU_hIeg0B3B.jpg)

<br />

# References
* https://www.freecodecamp.org/news/how-to-delete-a-git-branch-both-locally-and-remotely/
* https://youtu.be/1ffBJ4sVUb4
* https://www.datacamp.com/community/tutorials/git-push-pull?utm_source=adwords_ppc&utm_campaignid=1455363063&utm_adgroupid=65083631748&utm_device=c&utm_keyword=&utm_matchtype=b&utm_network=g&utm_adpostion=&utm_creative=278443377095&utm_targetid=aud-299261629574:dsa-429603003980&utm_loc_interest_ms=&utm_loc_physical_ms=1012782&gclid=Cj0KCQjw0oCDBhCPARIsAII3C_HiRI_vqFb68ubE5WDllqUuxsaWJqMsJjuyPV0aSaqWKc9CsMy4QbsaAnJvEALw_wcB
* https://www.atlassian.com/git/tutorials/syncing/git-fetch
* http://guides.beanstalkapp.com/version-control/common-git-commands.html
