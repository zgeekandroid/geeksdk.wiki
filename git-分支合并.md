根据以下命令执行，就可解决冲突，将主分支上的代码合并到自己分支上 

去自己的工作分支

 `$ git checkout work`

 工作
 ....

 提交工作分支的修改

` $ git commit -a`

 回到主分支

 `$ git checkout master`

 获取远程最新的修改，此时不会产生冲突

` $ git pull`

 回到工作分支

` $ git checkout work`

 用rebase合并主干的修改，如果有冲突在此时解决

` $ git rebase master`

 回到主分支

` $ git checkout master`

 合并工作分支的修改，此时不会产生冲突。

 `$ git merge work`

 提交到远程主干

` $ git push`