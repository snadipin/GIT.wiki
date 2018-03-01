shilpakavirayani3 login: user
Password: 
Last login: Thu Mar  1 06:18:27 on pts/0
[user@shilpakavirayani3 ~]$ su - root
Password: 
Last login: Thu Mar  1 06:18:44 UTC 2018 on pts/0
Last failed login: Thu Mar  1 06:23:51 UTC 2018 from host4-131-static.242-95-b.business.telecomitalia.it on ssh:notty
There were 6 failed login attempts since the last successful login.
[root@shilpakavirayani3 ~]# cd /home/user
[root@shilpakavirayani3 user]# cd core*
[root@shilpakavirayani3 core-java]# git status
# On branch master
# Your branch is ahead of 'origin/master' by 1 commit.
#   (use "git push" to publish your local commits)
#
nothing to commit, working directory clean
[root@shilpakavirayani3 core-java]# git push
warning: push.default is unset; its implicit value is changing in
Git 2.0 from 'matching' to 'simple'. To squelch this message
and maintain the current behavior after the default changes, use:

  git config --global push.default matching

To squelch this message and adopt the new behavior now, use:

  git config --global push.default simple

See 'git help config' and search for 'push.default' for further information.
(the 'simple' mode was introduced in Git 1.7.11. Use the similar mode
'current' instead of 'simple' if you sometimes use older versions of Git)

Username for 'https://github.com': 
Password for 'https://github.com': 
remote: Anonymous access to snadipin/core-java.git denied.
fatal: Authentication failed for 'https://github.com/snadipin/core-java.git/'
[root@shilpakavirayani3 core-java]# git remote -v
origin  https://github.com/snadipin/core-java.git (fetch)
origin  https://github.com/snadipin/core-java.git (push)
[root@shilpakavirayani3 core-java]# git remote rm origin
[root@shilpakavirayani3 core-java]# git remote -v
[root@shilpakavirayani3 core-java]# git remote add origin git@github.com:snadipin/core-java.git
[root@shilpakavirayani3 core-java]# git push
warning: push.default is unset; its implicit value is changing in
Git 2.0 from 'matching' to 'simple'. To squelch this message
and maintain the current behavior after the default changes, use:

  git config --global push.default matching

To squelch this message and adopt the new behavior now, use:

  git config --global push.default simple

See 'git help config' and search for 'push.default' for further information.
(the 'simple' mode was introduced in Git 1.7.11. Use the similar mode
'current' instead of 'simple' if you sometimes use older versions of Git)

Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
[root@shilpakavirayani3 core-java]# git remote rm origin
fatal: Authentication failed for 'https://github.com/snadipin/core-java.git/'
[root@shilpakavirayani3 core-java]# git remote
[root@shilpakavirayani3 core-java]# git remote add origin https://github.com/snadipin/core-java.git
[root@shilpakavirayani3 core-java]# git remote -v
origin  https://github.com/snadipin/core-java.git (fetch)
origin  https://github.com/snadipin/core-java.git (push)
[root@shilpakavirayani3 core-java]# gitpush
-bash: gitpush: command not found
[root@shilpakavirayani3 core-java]# git push
warning: push.default is unset; its implicit value is changing in
Git 2.0 from 'matching' to 'simple'. To squelch this message
and maintain the current behavior after the default changes, use:
  git config --global push.default matching
To squelch this message and adopt the new behavior now, use:
  git config --global push.default simple
See 'git help config' and search for 'push.default' for further information.
(the 'simple' mode was introduced in Git 1.7.11. Use the similar mode
'current' instead of 'simple' if you sometimes use older versions of Git)
Username for 'https://github.com': SNADIPIN
Password for 'https://SNADIPIN@github.com': 
Counting objects: 5, done.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 399 bytes | 0 bytes/s, done.
Total 3 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/snadipin/core-java.git
   d996c73..bffdd9a  master -> master
[root@shilpakavirayani3 core-java]# git status
# On branch master
nothing to commit, working directory clean
[root@shilpakavirayani3 core-java]# 