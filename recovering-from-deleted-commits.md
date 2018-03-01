[root@shilpakavirayani3 java]# git reflog
b135676 HEAD@{0}: commit: done feature2
596a2f2 HEAD@{1}: checkout: moving from master to feature2
596a2f2 HEAD@{2}: checkout: moving from fix1 to master
d22054c HEAD@{3}: commit: fixing al the bugs
596a2f2 HEAD@{4}: checkout: moving from feature1 to fix1
bc62d83 HEAD@{5}: commit: done
0b472f8 HEAD@{6}: commit: adding to feature1 branch
596a2f2 HEAD@{7}: checkout: moving from master to feature1
596a2f2 HEAD@{8}: commit (initial): adding files
[root@shilpakavirayani3 java]# git branch bug12345 59602f2
fatal: Not a valid object name: '59602f2'.
[root@shilpakavirayani3 java]# git branch bug12345 d22054c
[root@shilpakavirayani3 java]# git lga
* b135676 (HEAD, feature2) done feature2
| * d22054c (bug12345) fixing al the bugs
|/  
| * bc62d83 (feature1) done
| * 0b472f8 adding to feature1 branch
|/  
* 596a2f2 (origin/master, master) adding files
[root@shilpakavirayani3 java]# git checkout bug12345
Switched to branch 'bug12345'
[root@shilpakavirayani3 java]# git branch
* bug12345
  feature1
  feature2
  master
[root@shilpakavirayani3 java]# 