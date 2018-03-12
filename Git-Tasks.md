1. Undo changes of a specific file
eg: Pulling changes to "file1" from branch "dev". You are on branch "wip"

git checkout dev -- file1

2. create a new branch and switch to it at the same time
git checkout -b <new branch name>
OR
git branch <newbranchname>
git checkout <newbranchname>
