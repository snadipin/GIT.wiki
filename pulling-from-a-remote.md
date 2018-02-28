pulling from a remote


git fetch

git merge origin/master

above two can use directly with a single command 

git pull

[root@shilpakavirayani3 core-java]# git pull
There is no tracking information for the current branch.
Please specify which branch you want to merge with.
See git-pull(1) for details
    git pull <remote> <branch>
If you wish to set tracking information for this branch you can do so with:
    git branch --set-upstream-to=origin/<branch> master
[root@shilpakavirayani3 core-java]# 

(due above message we have to set git local branch with  origin/master)

git branch --set-upstream master orgin/master
[root@shilpakavirayani3 core-java]# git branch --set-upstream master origin/master
The --set-upstream flag is deprecated and will be removed. Consider using --track or --set-upstream-to
Branch master set up to track remote branch master from origin.
[root@shilpakavirayani3 core-java]# git pull
Already up-to-date.
[root@shilpakavirayani3 core-java]# 
