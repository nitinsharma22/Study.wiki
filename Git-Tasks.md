### 1. Undo changes of a specific file
eg: Pulling changes to "file1" from branch "dev". You are on branch "wip"

git checkout dev -- file1

### 2. create a new branch and switch to it at the same time
git checkout -b <new branch name>
OR
git branch <newbranchname>
git checkout <newbranchname>

### 3. Steps to merge changes from feature branch to dev branch

Pre-state : You are on feature branch
* git rebase origin/dev
* git rebase --continue
* ( fix the conflicts )- Merge conflicts using eclipse IDE
* git add src/file1.java ( add the file that you have merged
* git rebase --continue ( keep repeating this as long as conflicts are not respolved )
* git push origin feature ( Use git push -f origin feature  - do force push if there are too many differences)
* login to github.com and create a pull request from feature to dev branch
* Click on Rebase merge button

### 4. See Git Log
git log --graph --decorate