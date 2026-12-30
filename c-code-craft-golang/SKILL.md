---
name: c-code-craft-golang
description: 写 Go 代码的习惯和技巧。在编写或修改 Go 代码时使用。推荐使用 use-modern-go，按项目的 Go 版本采用现代写法。与代码规范冲突时，代码规范优先。
---

# Go 写代码习惯

本 skill 说明写 Go 代码时应该遵循的习惯。与代码规范冲突时，代码规范优先。

## 使用现代 Go 写法

根据项目 `go.mod` 中声明的 Go 版本，优先使用该版本支持的现代写法，包括语言特性、标准库和惯用写法，避免使用过时的写法。

推荐使用 JetBrains 提供的 [use-modern-go](https://github.com/JetBrains/go-modern-guidelines) skill。

### 获取 use-modern-go

先检查本机是否已经安装 use-modern-go。

- **已经安装**：默认直接使用。
- **没有安装，需要用户确认**：简要介绍这个 skill，询问用户是否安装并使用。用户同意后安装。
- **没有安装，不需要用户确认**：当前处于放开所有权限、允许自动执行的模式时，直接安装并使用。

无法判断当前是否需要用户确认时，按需要确认处理。

### 安装 use-modern-go

按照仓库 README 中对应当前 agent 的方式安装。没有专门的安装方式，或者该方式需要在会话里手动操作时，使用下面的命令全局安装：

```bash
npx -y skills add JetBrains/go-modern-guidelines --skill use-modern-go -g -y -a <当前 agent>
```

不确定 `<当前 agent>` 的取值时，用 `npx -y skills add --help` 查看。

安装后如果当前会话还没有加载这个 skill，直接读取它的 `SKILL.md` 来使用。

### 使用 use-modern-go

按照 use-modern-go 自身的说明使用。

### 无法使用时

用户选择不安装，或者安装失败时，继续按项目的 Go 版本编写代码。不确定某个 API 或写法在该版本是否可用时，查阅 Go 官方文档确认。安装失败时告诉用户失败原因。
