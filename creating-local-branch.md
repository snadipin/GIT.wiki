git branch feature1
[root@shilpakavirayani3 java]# git branch feature1
[root@shilpakavirayani3 java]# lga
-bash: lga: command not found
[root@shilpakavirayani3 java]# git lga
* 596a2f2 (HEAD, origin/master, master, feature1) adding files
[root@shilpakavirayani3 java]# git checkout feature1
Switched to branch 'feature1'
[root@shilpakavirayani3 java]# git lga
* 596a2f2 (HEAD, origin/master, master, feature1) adding files
[root@shilpakavirayani3 java]# 
[root@shilpakavirayani3 java]# echo "helloworld" >> file1.txt
[root@shilpakavirayani3 java]# git status
# On branch feature1
# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#       modified:   file1.txt
#
no changes added to commit (use "git add" and/or "git commit -a")
[root@shilpakavirayani3 java]# git commit -am "adding to feature1 branch"
[feature1 0b472f8] adding to feature1 branch
 Committer: SNADIPIN <root@shilpakavirayani3.mylabserver.com>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:
    git config --global user.name "Your Name"
    git config --global user.email you@example.com
After doing this, you may fix the identity used for this commit with:
    git commit --amend --reset-author
 1 file changed, 1 insertion(+)
[root@shilpakavirayani3 java]# git lga
* 0b472f8 (HEAD, feature1) adding to feature1 branch
* 596a2f2 (origin/master, master) adding files
[root@shilpakavirayani3 java]# 