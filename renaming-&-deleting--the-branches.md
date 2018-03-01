 renaming & deleting  the branches

git branch -m <old name> <new name>

git branch -m fix1 bug12345

[root@shilpakavirayani3 java]# git branch -m fix1 bug12345
[root@shilpakavirayani3 java]# git lga
* d22054c (bug12345) fixing al the bugs
| * bc62d83 (feature1) done
| * 0b472f8 adding to feature1 branch
|/  
* 596a2f2 (HEAD, origin/master, master) adding files
[root@shilpakavirayani3 java]# 


deleting

git branch -d <branch name>

git branch -d bug12345

[root@shilpakavirayani3 java]# git branch -d bug12345
error: The branch 'bug12345' is not fully merged.
If you are sure you want to delete it, run 'git branch -D bug12345'.
[root@shilpakavirayani3 java]# git branch -D bug12345
Deleted branch bug12345 (was d22054c).
[root@shilpakavirayani3 java]# 
[root@shilpakavirayani3 java]# 
[root@shilpakavirayani3 java]# git branch
  feature1
* master
[root@shilpakavirayani3 java]# git lga
* bc62d83 (feature1) done
* 0b472f8 adding to feature1 branch
* 596a2f2 (HEAD, origin/master, master) adding files


// second feature

git checkout -b feature2   # creating and branch fetaure and checking out to it


echo "feature 2" >> file1.txt

git commit -am "added"

git status


git lga
























