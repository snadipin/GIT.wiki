[root@shilpakavirayani3 GIT]# touch h1 h2
[root@shilpakavirayani3 GIT]# ls -lrt
total 16
-rw-r--r--. 1 root root 1094 Feb 27 12:13 sample.git
-rw-r--r--. 1 root root   24 Feb 27 12:25 readme.txt
-rw-r--r--. 1 root root 3185 Feb 27 12:32 gitRepoCreation.txt
-rw-r--r--. 1 root root    0 Feb 27 12:44 new_file2_name.txt
-rw-r--r--. 1 root root  219 Feb 27 14:11 ready.txt
-rw-r--r--. 1 root root    0 Feb 27 14:31 h2
-rw-r--r--. 1 root root    0 Feb 27 14:31 h1
[root@shilpakavirayani3 GIT]# git status
# On branch master
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#
#       h1
#       h2
nothing added to commit but untracked files present (use "git add" to track)
[root@shilpakavirayani3 GIT]# git clean
fatal: clean.requireForce defaults to true and neither -n nor -f given; refusing to clean
[root@shilpakavirayani3 GIT]# git clean -f
Removing h1
Removing h2
[root@shilpakavirayani3 GIT]# git status 
# On branch master
nothing to commit, working directory clean
[root@shilpakavirayani3 GIT]# ls -lrt
total 16
-rw-r--r--. 1 root root 1094 Feb 27 12:13 sample.git
-rw-r--r--. 1 root root   24 Feb 27 12:25 readme.txt
-rw-r--r--. 1 root root 3185 Feb 27 12:32 gitRepoCreation.txt
-rw-r--r--. 1 root root    0 Feb 27 12:44 new_file2_name.txt
-rw-r--r--. 1 root root  219 Feb 27 14:11 ready.txt
[root@shilpakavirayani3 GIT]# 