# Check特定远程分支到本地
1. `git clone`：clone远程Git库到本地，默认为master分支  
2. `git fetch origin`：获取远程分支信息  
3. `git checkout -b local_branch_name origin/remote_branch_name`：checkout远程分支  


如果要用远程分支强行覆盖本地修改的文件，先切换到本地修改分支，然后使用-f参数checkout。  
如：`git checkout -f origin/remote_branch_name`