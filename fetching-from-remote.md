[root@shilpakavirayani3 user]# git init core-java
Initialized empty Git repository in /home/user/core-java/.git/
[root@shilpakavirayani3 user]# cd core-java
[root@shilpakavirayani3 core-java]# git remote add origin https://github.com/snadipin/core-java.git
[root@shilpakavirayani3 core-java]# git fetch
remote: Counting objects: 159, done.
remote: Total 159 (delta 0), reused 0 (delta 0), pack-reused 159
Receiving objects: 100% (159/159), 46.76 KiB | 62.00 KiB/s, done.
Resolving deltas: 100% (34/34), done.
From https://github.com/snadipin/core-java
 * [new branch]      master     -> origin/master
[root@shilpakavirayani3 core-java]# 
From https://github.com/snadipin/core-java
 * [new branch]      master     -> origin/master
[root@shilpakavirayani3 core-java]# git log
fatal: bad default revision 'HEAD'
[root@shilpakavirayani3 core-java]# git log origin/master
commit d996c73fa5c8f26240199f6db2ea2d3a931852a2
Author: shilpakavirayani <shilpakavirayani@gmail.com>
Date:   Wed Feb 21 08:15:39 2018 +0000
    this change has been done by shilpa to harish repsitory
commit b4c2cfcfd2fea432fe6b2e0d9645e25b03fe0a6d
Author: snadipin <saiharishnadipineni@gmail.com>
Date:   Wed Jan 24 16:08:21 2018 +0530
    Add files via upload
commit e5dc3d2c938edba390f14250015461f16c3c55d9
Author: snadipin <saiharishnadipineni@gmail.com>
Date:   Sun Nov 5 02:12:53 2017 +0530
    Add files via upload
commit a73c045715388d283387a1f811cec40adccc8484
Author: snadipin <saiharishnadipineni@gmail.com>
Date:   Mon Oct 23 18:09:17 2017 +0530
    Add files via upload
commit 08729ec326b5d9ae7b380b9bc67a0b8cc903af64
[root@shilpakavirayani3 core-java]# git merge origin/master
[root@shilpakavirayani3 core-java]# git log
commit d996c73fa5c8f26240199f6db2ea2d3a931852a2
Author: shilpakavirayani <shilpakavirayani@gmail.com>
Date:   Wed Feb 21 08:15:39 2018 +0000
    this change has been done by shilpa to harish repsitory
commit b4c2cfcfd2fea432fe6b2e0d9645e25b03fe0a6d
Author: snadipin <saiharishnadipineni@gmail.com>
Date:   Wed Jan 24 16:08:21 2018 +0530
    Add files via upload
commit e5dc3d2c938edba390f14250015461f16c3c55d9
Author: snadipin <saiharishnadipineni@gmail.com>
Date:   Sun Nov 5 02:12:53 2017 +0530
    Add files via upload
commit a73c045715388d283387a1f811cec40adccc8484
Author: snadipin <saiharishnadipineni@gmail.com>
Date:   Mon Oct 23 18:09:17 2017 +0530
    Add files via upload
commit 08729ec326b5d9ae7b380b9bc67a0b8cc903af64
Author: snadipin <saiharishnadipineni@gmail.com>
Date:   Mon Oct 23 15:18:46 2017 +0530
    Initial commit
[root@shilpakavirayani3 core-java]# 
Author: snadipin <saiharishnadipineni@gmail.com>
Date:   Mon Oct 23 15:18:46 2017 +0530
    Initial commit
[root@shilpakavirayani3 core-java]# 