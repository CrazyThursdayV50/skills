---
name: c-workflow-git
description: >
  如果正在使用 git 进行版本管理，或者需要使用 git 来进行版本管理，都按照这个 skill 来做。
  If git is already being used for version management, or git is needed for version management, follow this skill.
  Manage source code with git: small cohesive commits on feature and fix branches during development,
  a release branch only when the user explicitly asks to publish finished work, and a merge of that release
  into main only after the user confirms the release is done. Conventional Commits, pull requests or merge requests, tags, and
  history. Use this skill whenever the user wants to commit, branch, push, open or merge a pull request or merge request, cut a
  release, tag a version, write a changelog, amend, rebase, reset, revert, squash, or otherwise manage git
  history — even if they never say "git workflow" or "version control". Also use it when they ask to split a
  change, ship a version, fix a production bug, clean up commits, or follow the team's git rules.
---

# Git 版本管理

用户要提交、开分支、开 pull request 或 merge request（下面统称合并请求）、打 tag、发版或改历史时，按这里做。先看仓库现在的状态，再动手。用户只是在问怎么做，就说明步骤，不要改仓库。

生产分支代表已经上线的代码。开发时每个 commit 是一块小而内聚的功能，留在 `feature/<name>` 或 `fix/<name>` 上。用户明确说要发布哪些已经完成的功能时，才创建 release 分支并把这些分支合进去。用户明确确认发布完成之后，才把 release 分支合进 main。这样单个功能能单独看、单独撤，发布时合进去的是一整版，而不是做到一半的半成品。

## 先看清仓库

并行看这几项：

- `git status`
- `git branch -vv`
- `git log --oneline -15`
- `git rev-parse --abbrev-ref HEAD`
- 生产分支：`git symbolic-ref --short refs/remotes/origin/HEAD` 能解析就用它。否则默认分支是 `main` 就用 `main`，是 `master` 就用 `master`。生产分支仍判断不出来时，问用户，不要猜。

不要改 git config，包括 user.name、user.email 和 alias。用户明确同意改本仓库本地 user.name 和 user.email 时，把改本地身份交给负责修改 Git 提交者信息的 skill。这次只改本地身份，不改写已有提交，除非用户另外明确要求改写。本机有多份时，让用户选一份。没有时，告诉用户并让用户补充；用户不补充，就停下来说明不能改本地身份，不要自己改。用户直接要求改本地身份、但没有走负责修改 Git 提交者信息的 skill 时，也不改。不要改全局 git config。不要用 `--no-verify` 跳过 hook。

只有用户明确要求提交、推送、合并、打 tag 或改历史时，才做对应的写操作。

例外：负责编写代码的流程写完代码、把提交交给本 skill 时，直接按本 skill 提交。负责处理 code review 结果的流程在它的步骤里要求提交或推送时，直接执行这一步要求的提交或推送。合并、打 tag 和改历史仍然要等用户明确要求。

## 分支

生产分支上不提交。要保存改动时，从最新的生产分支拉分支。

开发过程中只有两种分支：

| 目的 | 分支名 |
| --- | --- |
| 需求 | `feature/<name>` |
| 修复 | `fix/<name>` |

`<name>` 是需求或功能的短英文名，不要空格。多人做同一个需求时，每个人从该需求分支再拉 `feature/<name>-<who>`，做完合回需求分支。提测和开合并请求用需求分支，不用个人分支。

性能、文档、重构等提交类型也走这两种分支，不要再开别的前缀。

还有别的线上环境时，分支是 `<生产分支>-<env>`，例如 `main-saas`。修这个环境的问题，从它拉分支。

同一时间有多个需求时，每个需求都从生产分支新拉，不要从别人做到一半的功能分支拉。这样每个需求的起点都是一份完整的线上代码。

还在功能分支上开发时发现的问题，留在这条分支里用 `fix` 提交，不要再开一条平行的 `fix/<name>` 分支。线上 bug 从生产分支拉 `fix/<name>`。合回 main 或合进 release 都要等用户明确说。

开发过程中不要创建 release 分支，也不要把代码合进 release 或 main。功能做完就留在自己的分支上。已经存在的 release 分支也一样，这次没有明确指令就不要往里合。

用户明确说要发布哪些已经完成的功能时，才从当前生产分支创建 `release/<version>`，并把点名的分支 merge 进去。版本号用下面「发版」一节的规则，例如 `release/1.2.0` 或 `release/v1.2.4`。这一版的 release 分支已经存在就沿用，不要另起一条。没点名的分支不要合进去。

用户明确确认这一版发布完成之后，才把该 release 分支 merge 进 main。没确认就停在 release 上，不要合进 main，也不要把这次 release 推到 main。用户要求推送 release 分支时，可以推送这条 release 分支。

功能分支已经合进它该去的地方，并且用户确认可以删了，再用 `git branch -d <branch>` 删本地分支。release 分支在这一版已经合进 main、用户确认可以删之后再删。不要删生产分支。

## 提交的粒度

一个 commit 对应一个具体功能，这个功能越小越好。这和设计接口是同一件事：接口要小、要内聚，大接口靠小接口组装，而不是写成一个什么都做的入口。commit 也要对应一块内聚的小功能。一个版本里看起来很大的能力，是这些小 commit 在 release 分支上组装出来的。

提交前看这次 diff 能不能用一句没有「并且」的英文 subject 说完，并且单独 revert 时不会拆掉另一件独立的事。说不完，或撤掉它会连带撤掉别的行为，就拆成多次提交。独立的功能还可以拆成不同的功能分支。用户明确要求发布时，再把这些分支合进 release。不要为了少一次提交把几件互不依赖的事捆在同一个 commit 里。

## 提交说明

说明用英文 Conventional Commits：

```text
<type>(<scope>): <subject>

<body>

<footer>
```

`type` 和 `subject` 必填。`scope`、body、footer 选填。`subject` 不超过 50 个字符。body 按大约 72 列换行。

- `feat` 新功能
- `fix` 修 bug。开发过程中发现的问题，以及提测或上线之后修的 bug，都用 `fix`。分支仍按「分支」一节来拉
- `docs` 只改文档，例如 README、CHANGELOG
- `style` 只改格式、注释，或删掉多余文件和调试输出，不改行为
- `refactor` 重构，不新增功能，也不修 bug
- `perf` 性能
- `test` 测试
- `revert` 回滚某次提交
- `build` 构建系统或外部依赖
- `ci` CI 配置和脚本
- `chore` 其他不改源码和测试的改动，例如配置

`scope` 写这次改动的主要模块或文件，例如 `login` 或 `app.css`。

`subject` 用祈使句，小写开头，句末不加句号。

body 需要解释时再写，回答三件事：为什么要改，怎么改的，有没有副作用或风险。一行能说清的小改动可以不写 body。

footer 用来关联 issue，例如 `Closes #123`。

```text
feat(login): raise the session timeout

The old timeout dropped active users during checkout.
Keep the existing token format so current sessions stay valid.
```

提交前看 `git diff` 和 `git diff --staged`。不要提交密钥、`.env` 或明显的调试垃圾。用户没指定文件时，只暂存和这次目的有关的文件。

仓库如果已经有 commitlint 或 husky，提交说明要能过检查。检查失败就改说明，不要绕过 hook。用户没要求装这些工具时，不要新装 commitlint、husky 或 commitizen。

多行说明用 HEREDOC 提交，换行才不会丢：

```bash
git commit -m "$(cat <<'EOF'
feat(login): raise the session timeout

The old timeout dropped active users during checkout.

EOF
)"
```

## 合并请求

发布用的合并按「分支」一节做，不要用合并请求代替。团队的 Git 规范要求必须用合并请求才能合进目标分支时，按下面这一段做。

团队的 Git 规范要求必须用合并请求才能合进目标分支时，先开合并请求。合并前确认该规范要求的条件已经满足，例如测试、质量检查、审查评论和批准。条件满足并且用户要求合并时，用负责该平台操作的 skill 完成这次合并，不要再在本地把这次合进目标分支。具体命令仍使用负责该平台操作的 skill。没有这条规定时，仍按「分支」一节在本地合并。

用户只说「开一个 PR」或「开一个 MR」并指定了目标分支（例如「开到 main」）时，按他说的目标准备合并请求，不要改成 release，也不要直接合并。

先看源分支相对目标分支的全部提交：`git log <base>..<branch>` 和 `git diff <base>...<branch>`。标题用和提交说明同一套 header。正文写这一版或这个功能改了什么、为什么、怎么验证。

创建、查看和完成合并请求时，具体命令都使用负责该平台操作的 skill。本机有多份时，让用户选一份。没有时，告诉用户并让用户补充；用户不补充，就由模型按自己的能力自动处理。平台工具不可用时，把这次要做的操作、源分支、目标分支和准备执行的命令完整写下来；创建合并请求时，再把标题和正文写下来。

用户没说要合并或推送时，合并请求建好就停。不要 force push，不要关别人的合并请求。

## 发版、tag、changelog

打 tag 只有用户要求时才做。已经推送的 tag 不移动、不删除。发出去的版本不改内容，要改就发新版本。

工具库和组件库用 `X.Y.Z`，数字前面不补零。

- 不兼容的 API 改动升 X，Y 和 Z 归零
- 向下兼容的功能升 Y，Z 归零
- 向下兼容的修复只升 Z
- `0.Y.Z` 表示还不稳定，接口可以变
- `1.0.0` 是第一个稳定版

产品自己有版本号时，tag 和产品版本一致，例如 `v1.2.4`。发出去之后的修复是 `v1.2.4-fix1`，次数递增。

产品没有版本号时，用这次大功能当版本。模块之间用 `.`，最多两个点，例如 `userDetail.home`。发出去之后的修复加 `-fix1`。

用户要求打 tag 时，在这一版 release 分支的顶点打。工具库再用仓库里已有的 conventional-changelog 生成 CHANGELOG，并单独做一个提交。产品仓库用户没提 changelog 就不生成。把 release 合进 main 的时机见「分支」。用户要求推送 tag 时，只推送点名的 tag，例如 `git push origin <tag>`。

## 历史

公共分支包括生产分支、release 分支，以及别人也在用的需求分支。这些分支的历史只能往前。

用户明确要求修改已有提交的作者或提交者姓名、邮箱时，优先使用负责修改 Git 提交者信息的 skill。本机有多份时，让用户选一份。没有时，告诉用户并让用户补充；用户不补充，就停下来说明不能改写，不要自己改写这些提交的作者或提交者。不要自己写 filter-branch。

- 不要 `git push -f`，也不要 `--force-with-lease`。用户明确要求把已经改写作者的分支更新到远程时，优先使用负责修改 Git 提交者信息的 skill。本机有多份时，让用户选一份。没有时，告诉用户并让用户补充；用户不补充，就停下来说明不能更新远程，不要自己强制推送。
- 公共分支和已经推送的分支不要 rebase。未推送的功能分支上，用户明确要求改更早的说明或合并连续提交时，按下面的例外处理
- 不要用 `git reset` 回滚。要撤掉改动就 `git revert`，可以是一个提交，也可以是一段范围

还没推送的功能分支上，只有两种情况可以 `git commit --amend`：用户要求改刚刚那条说明，或者 hook 改动了文件、需要补进同一次提交。这条提交必须是你这次对话里创建的，而且没有推送。不要 amend 别人的提交。

要改更早的说明，或把连续提交合成一个，也只在未推送的功能分支上，并且用户明确要求时，才用 `git rebase -i`。已经推送或在公共分支上，就新做一个提交，或者 revert。不要用 rebase 去改公共分支上的说明。

如果 HEAD 不在任何分支上，先基于当前提交建一个功能分支，再继续。不要把用户还要留下的提交留在分离 HEAD 上。
