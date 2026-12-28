---
name: c-code-review-fix
description: >
  处理 code review 结果。当用户要处理 CR 报告、处理 CR 评论、按 review 结果修代码时触发。先并行核实每条问题是否属实、要不要修；要修的问题一起修好并提交；再做一次整体 code review。循环到报告里没有需要修复的问题。
  Handle code review results from HTML reports and merge request comments. Verify issues in parallel, fix the ones that need fixing in one batch, commit once, then run a full review. Repeat until the report has nothing left that needs fixing.
  Use when the user asks to handle CR results, CR comments, or review findings, or runs /c-code-review-fix.
---

# 处理 Code Review 结果

处理 HTML 报告里的问题，也处理 MR 评论里的问题。两种都算这次要处理的 CR 结果。

整个处理要持续进行。先核实，再修复，再整体 review。最后生成的 CR 报告里没有需要修复的问题，才算结束。

## 收集问题

先把这次要处理的问题收齐。

用户给了 HTML 报告，就从报告里取出必须修改和建议修改。用户给了 MR 评论，就取出还没处理完的评论。用户两种都给了，就都收进来。

没有给出报告或评论时，向用户要这次要处理的 CR 结果。

## 选定 Code Review

开始处理前，扫描本机安装了哪些负责做 code review 的 skill。

只找到一份，就记下这次用这一份。找到多份，就列出来让用户选一份。一份都没有，就停下来告诉用户。

选定之前，不开始核实，也不开始修复。

## 核实

多条问题交给 sub agent 并行核实。每一条单独判断：这个问题是否属实，以及要不要修复。

问题不属实，或者有充足理由不修复，这一条就不修。理由不充足，就不能判定为不修复。

不修复时要说明原因。这条来自 MR 评论，就回复这条评论，写明不修复的理由，然后把这条评论解决掉。这条来自报告，就在对话里写明不修复的理由。

要修复的问题记下来。全部核实完成之前，不开始修复。

## 修复

要修复的问题不并行处理。把这些问题放在一起，用负责编写代码的 skill 修复。修复时要同时照顾这些问题，避免改一处破坏另一处。

全部修完之后提交一次。提交按负责版本管理的 skill 来做。

提交之后，来自 MR 评论并且已经修好的问题，回复这条评论。回复写明已修复，并附上这次提交的链接，然后把这条评论解决掉。来自报告的问题，在对话里说明已经修好。

## 整体 Code Review

提交之后，用选定的 skill 对当前提交做一次完整的 code review。这次 review 如果生成了报告，不要自动打开。

阅读这份报告，处理里面所有必须修改和建议修改。处理仍按「核实」「修复」「整体 Code Review」来做。

已经判定不用修复的问题，后面再出现时，仍按原来的理由处理，不要重新当成必须修复。

最后生成的 CR 报告里没有需要修复的问题，这次处理才结束。
