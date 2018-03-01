shilpakavirayani3 login: user
Password: 
Last login: Thu Mar  1 11:09:42 on pts/3
[user@shilpakavirayani3 ~]$ su - root
Password: 
su: Authentication failure
[user@shilpakavirayani3 ~]$ su - root
Password: 
Last login: Thu Mar  1 11:10:08 UTC 2018 on pts/3
Last failed login: Thu Mar  1 11:11:46 UTC 2018 on pts/6
There was 1 failed login attempt since the last successful login.
[root@shilpakavirayani3 ~]# cd /home/user/java
[root@shilpakavirayani3 java]# git status
# On branch bug12345
nothing to commit, working directory clean
[root@shilpakavirayani3 java]# git branch
* bug12345
  feature1
  feature2
  master
[root@shilpakavirayani3 java]# echo "adding solution for one more bug #1234567" >> file1.txt
[root@shilpakavirayani3 java]# git status
# On branch bug12345
# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#       modified:   file1.txt
#
no changes added to commit (use "git add" and/or "git commit -a")
[root@shilpakavirayani3 java]# git stash
Saved working directory and index state WIP on bug12345: d22054c fixing al the bugs
HEAD is now at d22054c fixing al the bugs
[root@shilpakavirayani3 java]# git status
# On branch bug12345
nothing to commit, working directory clean
[root@shilpakavirayani3 java]# 
[root@shilpakavirayani3 java]# git stash list
stash@{0}: WIP on bug12345: d22054c fixing al the bugs
[root@shilpakavirayani3 java]# 
[root@shilpakavirayani3 java]# git stash apply
# On branch bug12345
# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#       modified:   file1.txt
#
no changes added to commit (use "git add" and/or "git commit -a")
[root@shilpakavirayani3 java]#
[root@shilpakavirayani3 java]# git commit -am "all the bugs"
[bug12345 b662172] all the bugs
 Committer: SNADIPIN <root@shilpakavirayani3.mylabserver.com>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:
    git config --global user.name "Your Name"
    git config --global user.email you@example.com
After doing this, you may fix the identity used for this commit with:
    git commit --amend --reset-author
 1 file changed, 1 insertion(+)
[root@shilpakavirayani3 java]# 



