---
name: c-code-review-fix
description: >
  处理 code review 结果。当用户要处理 CR 报告、处理 CR 评论、按 review 结果修代码时触发。先并行核实每条问题是否属实、要不要修；核实完直接处理。要修的问题一起修好并提交，涉及远程评论时先推送再回复；再做一次整体 code review。远程 CR 评论的拉取、回复和 resolve 使用对应平台的 skill。确认问题已经解决或不用解决之后，才 resolve 对应评论。问题没有解决时，按修复、review 循环处理；循环超过 3 轮就停止，记下未解决的问题，最后汇报。
  Handle code review results from HTML reports and remote review comments. Verify issues in parallel, then act without waiting for another confirmation. Fix the ones that need fixing in one batch, commit once, push before replying to remote comments, then run a full review. Use the platform skill to fetch, reply to, and resolve remote comments. Resolve a comment only after confirming the issue is solved or does not need to be solved. If an issue is not solved, repeat fix and review. After 3 rounds, stop, record the unsolved issue, and report it at the end.
  Use when the user asks to handle CR results, CR comments, review findings, 处理评论, 回复 CR, MR 评论, or runs /c-code-review-fix.
---

# 处理 Code Review 结果

处理 HTML 报告里的问题，也处理远程 CR 评论里的问题。GitHub、GitLab 等平台上的评论都算远程 CR 评论。两种都算这次要处理的 CR 结果。

整个处理要持续进行。先核实，再修复，再整体 review。核实完直接处理，不修复的写明理由。确认问题已经解决，或者确认问题不用解决之后，才 resolve 对应的远程评论。问题没有解决时，继续修复再 review。修复和整体 review 最多做 3 轮。做完 3 轮之后仍未解决的问题，停止循环，记下来，最后汇报。

## 缺少对应的 skill 时

下面要用某个 skill，而本机没有安装时，告诉用户缺的是哪一种，并让用户补充。用户补充了，就按补充的内容做。用户不补充，就由模型按自己的能力自动处理这一步。

## 收集问题

先把这次要处理的问题收齐。

用户给了 HTML 报告，就从报告里取出必须修改和建议修改。

用户给了远程 CR 评论，先扫描本机安装了哪些负责该平台操作的 skill。只找到一份，就记下这次用这一份。找到多份，就列出来让用户选一份。一份都没有，就按「缺少对应的 skill 时」处理。选定之后，用这份 skill 取出还没处理完的评论。每条评论记下定位信息、作者和评论内容。

用户两种都给了，就都收进来。

没有给出报告或评论时，向用户要这次要处理的 CR 结果。

## 选定 Code Review

开始处理前，扫描本机安装了哪些负责做 code review 的 skill。

只找到一份，就记下这次用这一份。找到多份，就列出来让用户选一份。一份都没有，就按「缺少对应的 skill 时」处理。

选定之前，不开始核实，也不开始修复。

## 核实

多条问题交给 sub agent 并行核实。每一条单独判断：这个问题是否属实，以及要不要修复。

核实远程评论时，按评论里的文件和行号读取对应代码。判断评论指出的问题在代码里是否真实存在；涉及规范时，对照这次技术栈的代码规范，看是否确实违反；再看评论的修改建议是否合理可行。手头没有规范条文时，不拿规范做依据，只看代码里问题在不在、建议能不能做。分析时保持客观，该修的修，不该修的给出理由。

问题不属实，或者有充足理由不修复，这一条就不修。理由不充足，就不能判定为不修复。

核实完直接处理。不修复时要说明原因。这条来自远程评论，就用选定的平台 skill 回复这条评论，写明不修复的理由。确认这条评论对应的问题不用解决之后，再用这份平台 skill 把这条评论解决掉。这条来自报告，就在对话里写明不修复的理由。回复语言简洁。

平台 skill 显示当前只有只读权限时，只回复，不改代码。

要修复的问题记下来。全部核实完成之前，不开始修复。

## 修复

要修复的问题不并行处理。把这些问题放在一起，用负责编写代码的 skill 修复。修复时要同时照顾这些问题，避免改一处破坏另一处。

全部修完之后提交一次。提交按负责版本管理的 skill 来做。

这一轮有来自远程评论并且已经修好的问题时，提交之后先把这次提交推送到远程。推送按负责版本管理的 skill 来做。推送成功之后，再用选定的平台 skill 回复这条评论。回复写明已修复，并附上这次提交的链接。推送失败时，不回复，停下来告诉用户。这一轮只修了报告里的问题时，不用推送。这时还不要 resolve。来自报告的问题，在对话里说明已经修好。

## 整体 Code Review

提交之后，用选定的 skill 对当前提交做一次完整的 code review。这次 review 如果生成了报告，不要自动打开。

阅读这份报告，确认这次要修的问题是否已经解决。

问题已经解决：来自远程评论的，用选定的平台 skill 把这条评论解决掉。来自报告的，记下已经解决。

问题没有解决：不要 resolve。继续按「修复」「整体 Code Review」再处理。

一次修复加上随后的一次整体 review，算 1 轮。已经做完 3 轮之后，如果还有问题没有解决，就停止循环。把这些未解决的问题记下来，对应的远程评论保持未解决，最后向用户汇报。

报告里新出现的必须修改和建议修改，仍按「核实」「修复」「整体 Code Review」处理，并计入同一套 3 轮上限。

已经判定不用修复的问题，后面再出现时，仍按原来的理由处理，不要重新当成必须修复。

没有未解决的问题，这次处理才结束。因做完 3 轮仍有未解决问题而停下时，汇报这些问题之后结束。
