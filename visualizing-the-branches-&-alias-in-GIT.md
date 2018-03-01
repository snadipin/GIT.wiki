[root@shilpakavirayani3 core-java]# git  log --graph --oneline
* bffdd9a added commet lines to git repo in file hello.java
* d996c73 this change has been done by shilpa to harish repsitory
* b4c2cfc Add files via upload
* e5dc3d2 Add files via upload
* a73c045 Add files via upload
* 08729ec Initial commit
[root@shilpakavirayani3 core-java]# git  log --graph --oneline --all --decorate
* bffdd9a (HEAD, tag: v1.o, tag: v1.0_with_message, origin/master, master) added commet lines to git repo in file hello.java
* d996c73 this change has been done by shilpa to harish repsitory
* b4c2cfc Add files via upload
* e5dc3d2 Add files via upload
* a73c045 Add files via upload
* 08729ec Initial commit
[root@shilpakavirayani3 core-java]# git config --global alias.lga "log --graph --oneline -all --decorate"
[root@shilpakavirayani3 core-java]# lga
-bash: lga: command not found
[root@shilpakavirayani3 core-java]# git lga
fatal: unrecognized argument: -all
[root@shilpakavirayani3 core-java]# git config --global alias.lga "log --graph --oneline --all --decorate"
[root@shilpakavirayani3 core-java]# git lga
* bffdd9a (HEAD, tag: v1.o, tag: v1.0_with_message, origin/master, master) added commet lines to git repo in file hello.java
* d996c73 this change has been done by shilpa to harish repsitory
* b4c2cfc Add files via upload
* e5dc3d2 Add files via upload
* a73c045 Add files via upload
* 08729ec Initial commit
[root@shilpakavirayani3 core-java]# 