---
name: c-tool-change-git-author
description: >
  Rewrite the author and committer name and email on existing git commits with
  the rename.sh script in this skill. Use this skill whenever the user wants
  to change, correct, or rewrite a commit author, committer, name, or email in git
  history — even if they never say "git author". Also use it when they ask to fix
  who committed, replace an old email, or make past commits use a different identity.
  After the identity is chosen, ask whether to also set this repository's local
  git config user.name and user.email to the same values. Change that local config
  only after the user agrees. Do not change global git config.
---

# 改写 Git 作者

用户明确要求改写已有提交上的作者或提交者姓名、邮箱时，用本 skill 目录下的 `rename.sh`。不要自己写 `git filter-branch`、`git rebase` 或 `git commit --amend` 来改身份。用户只是在问怎么做，就说明步骤，不要改仓库，也不要改脚本。

这个脚本不改 git config，也不决定以后新提交用谁。它只改写执行时所在仓库的本地分支。

## 先看清仓库

在目标仓库根目录看：

- `git status`
- `git shortlog -sne --all`
- `git log --all --format='%an <%ae> | %cn <%ce>' | sort | uniq -c`
- `git branch`

工作区不干净就停。先让用户处理未提交的改动，不要带着这些改动改写历史。

把 `shortlog` 里的身份和用户要改的旧名字、旧邮箱对上。对不上就停下来问，不要猜。

脚本会改写全部分支，没有只改一条分支的参数。用户只要改其中一个分支时，停下来说明这一点，不要另写一条 filter-branch。

## 填写并运行

编辑脚本顶部这四项，其他行不要动：

| 变量 | 作用 |
| --- | --- |
| `OLD_NAME` | 旧名字。留空则不按名字匹配 |
| `OLD_EMAIL` | 旧邮箱。留空则不按邮箱匹配 |
| `NEW_NAME` | 新名字，必填 |
| `NEW_EMAIL` | 新邮箱，必填 |

`OLD_NAME` 和 `OLD_EMAIL` 至少填一项。两项都填时，必须同时命中才改写。只填一项时，按那一项匹配。作者和提交者分开判断，命中的那一侧改成新名字和新邮箱。

在目标仓库根目录执行本 skill 目录下的 `rename.sh`。

跑完立刻把这四项改回空字符串。不要把填好的脚本提交。

提交哈希会变。远程跟踪分支和 stash 不在改写范围内，远程也不会自动更新。

## 确认

```bash
git log --branches --format='%an <%ae> | %cn <%ce>' | sort | uniq -c
```

旧提交留在 `refs/original/`。用户确认结果之后，再删掉这些备份引用。没确认就留着。

目标名字和邮箱确定之后，询问用户要不要把本仓库的 git config 作者信息改成同一组。提交已经是这个身份、因此没有改写历史时，也要问。先说明本地 `user.name` 和 `user.email` 现在是什么；本仓库没设置就直接说没有。再说明准备写成的新值。

用户明确同意才写入本仓库的本地配置：

```bash
git config --local user.name "<NEW_NAME>"
git config --local user.email "<NEW_EMAIL>"
```

只改这两项。不要改全局 git config，也不要改其他配置。用户没同意，就不要改。

用户明确要求把改写后的分支更新到远程时，每个被改写、而且远程也有的分支都要强制推送。只推其中一个，其余远程分支仍是旧身份。用户没要求更新远程，就停在本地。
