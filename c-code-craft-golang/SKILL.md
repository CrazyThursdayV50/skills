---
name: c-code-craft-golang
description: 写 Go 代码的习惯和技巧。在编写或修改 Go 代码时使用。推荐使用 use-modern-go，按项目的 Go 版本采用现代写法。与代码规范冲突时，代码规范优先。
---

# Go 写代码习惯

本 skill 说明写 Go 代码时应该遵循的习惯。与代码规范冲突时，代码规范优先。

这次新写或修改的 Go 代码，按项目声明的 Go 版本采用现代写法。不要为了改成现代写法去改这次需求以外的已有代码。

## 使用现代 Go 写法

根据项目声明的 Go 版本，优先使用该版本支持的现代写法，包括语言特性、标准库和惯用写法，避免使用过时的写法。版本以当前所改模块的 `go.mod` 为准，从所改文件所在目录向上查找。找不到 `go.mod` 时，再向上查找 `go.work`。两者都没有时，先确认项目使用的 Go 版本，再写代码。

推荐使用 JetBrains 提供的 [use-modern-go](https://github.com/JetBrains/go-modern-guidelines) skill。

### 获取 use-modern-go

先检查当前会话是否已经可以使用 use-modern-go；如果会话里没有，再在本机已安装的 skill 中查找它的 `SKILL.md`。

- **已经安装**：默认直接使用。
- **没有安装，需要用户确认**：简要介绍这个 skill，并说明安装会全局写入本机、从 JetBrains 的 go-modern-guidelines 仓库拉取，首次使用还可能下载命令行工具。询问用户是否安装并使用。用户同意后安装。
- **没有安装，不需要用户确认**：当前处于放开所有权限、允许自动执行的模式时，直接安装并使用。

无法判断当前是否需要用户确认时，按需要确认处理。

### 安装 use-modern-go

按照仓库 README 中对应当前 agent 的方式安装。没有专门的安装方式，或者该方式需要在会话里手动操作时，使用下面的命令全局安装：

```bash
npx -y skills add JetBrains/go-modern-guidelines --skill use-modern-go -g -y -a <当前 agent>
```

`<当前 agent>` 要换成当前工具在 skills 命令里的名字，例如 Grok 用 `grok`。其他工具的名字以 skills CLI 的 Supported agents 说明为准（https://github.com/vercel-labs/skills/blob/main/docs/agents.md），不要对 `skills add` 使用 `--help` 来试。

安装后如果当前会话还没有加载这个 skill，到这次安装写出的目录读取它的 `SKILL.md` 来使用。

### 使用 use-modern-go

按照 use-modern-go 自身的说明使用。

### 无法使用时

用户选择不安装、安装失败，或者已经决定使用但当前环境用不了时，继续按项目的 Go 版本编写代码。不确定某个 API 或写法在该版本是否可用时，查阅 Go 官方文档确认。安装失败，或者使用失败时，告诉用户失败原因。安装命令因缺少 Node.js、npx 或其他原因无法执行时，按安装失败处理。
