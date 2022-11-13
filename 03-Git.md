## Local git repository(repo) and operations
### initialise repo
```
# 确保你在正确的路径
git init
ls
ls -a #notice the .git directory
git status (有事不明就git status)
```
### modify-add-commit cycle
1. 干活
2. add
```
git add FILE_NAME #添加文件
git add . #添加所有修改
git add -p FILE_NAME # 
```
3. commit
```
git commit -m "Comment"
```
4. git push
```
git push
```
or
```
git push -u origin localBranch:remoteBranch
```
or without set-upstream
```
git push origin localBranch:remoteBranch
```

5. Pull
```
git pull <remote>:<branch_name>
```

### git tracks files not folders
.gitignore
.keep
etc.

### changing file contents with nano/vscode/jupyter lab/notebook
```
nano FILE_NAME #edit in nano
code FILE_NAME #edit in vscode
```
在使用code之前需要
1、把vscode的bin文件夹路径加到环境变量PATH里
2、git config --global core.editor Code

### looking at changes the git way
```
git log
git diff HEAD-2 FILE_NAME/<full-commit-id> FILE_NAME/<short-commit-id> FILE_NAME
```

### restoring previous versions and undo
```
git checkout HEAD FILE_NAME # reset to HEAD
git checkout <commit-id> FILE_NAME # reet to HEAD
```
(reset --hard --soft --mixed)
- soft  
使用--soft参数将会仅仅重置HEAD到制定的版本，不会修改index和working tree
而本地文件的内容并没有发生变化，而index中仍然有最近一次提交的修改，这时执行git status会显示这些修改已经在再暂存区中了，无需再一次执行git add.
- hard  
使用--hard同时也会修改working tree，也就是当前的工作目录，如果我们执行git reset --hard HEAD~，那么最后一次提交的修改，包括本地文件的修改都会被清楚，彻底还原到上一次提交的状态且无法找回.所以在执行reset --hard之前一定要小心.
- mixed  
使用--mixed参数与--soft的不同之处在于，--mixed修改了index，使其与第二个版本匹配。index中给定commit之后的修改被unstaged.
如果现在执行git commit 将不会发生任何事，因为暂存区中没有修改，在提交之前需要再次执行git add.
```
# undo a commit
git revert <commit-id>
```
revert 和 reset 区别  
revert --- 不删commit 新建一个commit
reset  --- 中间commit全删掉