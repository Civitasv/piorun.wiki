## Workflow

1. 从 master 新建功能分支: `git checkout master`, `git pull origin master`, `git checkout -b feature-xxx`
2. 添加功能，完成后：`git add .`, `git commit -m <commit_msg>`
3. 推送到远程之前，需要先与远程 master 保持一致（因为可能别人已经改了 master）：`git checkout master`, `git pull origin master`
4. 切换到功能分支 feature-xxx，执行 rebase 操作，从而基于 master 作变动：`git checkout feature-xxx`, `git rebase master`
5. rebase 操作可能出现冲突，若出现冲突，则先解决冲突，然后继续 rebase：`git add <conflict_file>`, `git rebase --continue`
6. 将功能分支提交到远程：`git push origin feature-xxx`
7. 在 github 上提交 PR，合并到远程 master 以后删除功能分支，并更新 master 分支：`git checkout master`, `git branch -D feature-xxx`, `git pull origin master`

## 提交信息

**\<module\>: 对该提交的简短描述**

如：

logger: 添加流式输出方法