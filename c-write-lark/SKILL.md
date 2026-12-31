---
name: c-write-lark
description: >
  写飞书文档时使用。当用户说"写飞书文档""写个文档发到飞书""整理成飞书文档""把文档发到飞书"时触发。用 lark-cli 创建或更新飞书云文档。在要写飞书文档，或者用户运行这个 skill 时使用。
  Use when writing a Feishu document, or when the user runs this skill.
---

# 写飞书文档

## 安装 lark-cli

写飞书文档前，先确认本机已经装好 `lark-cli`。

1. 运行 `lark-cli --version`。能打出版本号，说明已经安装，接着做下面的配置和登录检查。不要跳过配置和登录。
2. 如果提示找不到命令，先确认本机有 Node.js 和 npm：

```bash
node -v
npm -v
```

没有 Node.js 或 npm 时，先安装 Node.js 和 npm，再继续。

3. 按飞书官方方式安装：

```bash
npx @larksuite/cli@latest install
```

这条命令会安装 `lark-cli`，并安装官方配套 skills。已经安装时，它会跳过 CLI，只补齐 skills。

4. 再运行一次 `lark-cli --version`。能打出版本号，安装完成。

5. 如果安装成功但仍提示找不到命令，把 npm 全局 bin 目录加入 `PATH`。先查看全局目录：

```bash
npm prefix -g
```

把输出目录下的 `bin` 加入 `PATH`。当前环境能改 PATH 时，先改当前 PATH 再检查版本；否则重新打开终端，再运行 `lark-cli --version`。

安装失败，或按第 5 步处理 PATH 后仍找不到命令时，停下来告诉用户原因，不要继续写文档。

## 配置和登录

写文档前先运行：

```bash
lark-cli auth status
```

还没有配置时，先看当前是不是 Agent 工作区。`OPENCLAW_HOME` 或 `HERMES_HOME` 有值，或 `OPENCLAW_CLI`、`HERMES_QUIET`、`LARK_CHANNEL` 的值是 `1` 时，就是 Agent 工作区。这些变量的值不是上面这样时，不要只因为设置了它们就当成 Agent 工作区。是 Agent 工作区时，先运行 `lark-cli config bind --help`，再向用户确认要绑定以及允许用户身份，然后运行 `lark-cli config bind --identity user-default`，不要运行 `config init --new`。本 skill 用 `--as user` 写文档，绑定身份要允许用户身份。不是 Agent 工作区时，再运行 `lark-cli config init --new`。如果 `config init --new` 被拒绝，并且提示改用 bind，就停下来，向用户确认后按上面的 bind 步骤绑定，不要使用 `--force-init`。配置或绑定完成后，重新运行 `lark-cli auth status`。已经配置、但还没有登录或登录已过期时，只做下面的登录。已经登录，就直接写文档。不要在已配置的机器上再次 `config init --new`。不要在配置完成后直接写文档。

配置和登录要在浏览器里完成。`auth status` 只用来确认是否已经配置和登录。

`config init --new` 会阻塞到用户在浏览器里完成。在后台运行，从输出里取出授权链接。取出后生成二维码，先发链接，再发二维码。

登录也会阻塞。按官方给 AI 的做法，使用 `--no-wait --json`，从 JSON 里取出授权链接和 `device_code`。把链接发给用户，等用户确认完成后再执行 `--device-code`，值换成这次取出的 `device_code`。不要把下面例子里的 `"这次取出的 device_code"` 原样填进命令，执行时换成 JSON 里的真实 `device_code`：

```bash
lark-cli auth login --recommend --no-wait --json
lark-cli auth login --device-code "这次取出的 device_code"
```

`--device-code` 完成后，再运行 `lark-cli auth status`。确认已经登录，再写文档。

配置链接和登录链接都用 `lark-cli auth qrcode "这次取出的授权链接"` 生成二维码，执行时换成这次取出的授权链接，先发链接，再发二维码。优先生成 PNG，这时要带 `--output`，路径用当前目录下的相对路径，例如 `./lark-auth.png`。用户拒绝授权，或链接过期时，停下来告诉用户，不要继续写文档。

登录或权限出问题时，先读：

```bash
lark-cli skills read lark-shared
```

## 写飞书文档

写飞书文档时，直接在飞书里创建或更新文档。先确认目标：新建文档，还是写入已有文档。写入已有文档时，需要用户提供文档 URL 或 token。用户给不出时，停下来问用户，不要继续更新。写飞书文档时保持用户身份，命令都加上 `--as user`，不要交给 CLI 自动选择。

写之前先读官方说明：

```bash
lark-cli skills read lark-doc
lark-cli skills read lark-doc references/lark-doc-xml.md
```

创建文档时再读：

```bash
lark-cli skills read lark-doc references/lark-doc-create.md
```

更新已有文档时再读：

```bash
lark-cli skills read lark-doc references/lark-doc-fetch.md
lark-cli skills read lark-doc references/lark-doc-update.md
```

写飞书文档时，默认使用 XML 格式。创建和更新时显式传入 `--doc-format xml`。用户明确要求 Markdown，或必须保真导入 Markdown 时，再改用 Markdown。改用 Markdown 时，先运行 `lark-cli skills read lark-doc references/lark-doc-md.md`，创建和更新都传 `--doc-format markdown`。

完整文档以唯一的 `<title>` 开头。正文标题使用 `<h1>` 到 `<h9>`，层级连续，不跳级。

正文标题使用 `seq="auto"`，让飞书按标题层级自动渲染标题顺序。一级标题显示为 `1`，二级标题显示为 `1.1`。文档的 `<title>` 不加 `seq="auto"`。

```xml
<title>文档标题</title>
<h1 seq="auto">概述</h1>
<p>正文</p>
<h2 seq="auto">背景</h2>
<p>正文</p>
```

新建文档前，默认把要写的内容写成当前目录下的 XML 文件。下面例子里的 `@./draft.xml` 换成这个文件名。改用 Markdown 时，改写成当前目录下的 Markdown 文件，创建命令传 `--doc-format markdown`，`--content` 换成这个 Markdown 文件。用户指定了文件夹或知识库时，按已读的创建说明加上对应的父节点参数，不要在这里展开官方参数表。

```bash
lark-cli docs +create --as user --doc-format xml --content "@./draft.xml"
```

创建成功后，把返回的文档 URL 交给用户。

更新已有文档时，先用 `docs +fetch` 读取当前内容，再按要改的范围做局部更新。优先使用 `docs +update` 的局部命令：替换文本、替换或插入某个 block、在指定位置增补章节、删除冗余内容。只在文末追加时，才用 `--command append`。

更新前和局部更新后的回查，按这次要改的范围读取。结构还不清楚时，用 `--scope outline`。已经知道要改哪一节时，用 `--scope section`，并带上 `--start-block-id`。已经知道起止 block 时，用 `--scope range`。只知道关键词时，才用 `--scope keyword`。整篇重建，或新建完成后要确认标题、正文和画板时，用 `--scope full` 读取全文。`block_*` 编辑前，fetch 要带 `--detail with-ids` 和收窄后的 `--scope`。

只有用户明确要求整篇重建，或原文已经没有保留价值时，才使用 `--command overwrite` 覆盖全文。覆盖会丢掉评论和部分资源。

下面例子里的 block ID 要换成这次 fetch 到的真实 ID。每写完一轮，重新 fetch，再取新的 ID。覆盖命令只在上面写明的两种情况下使用。

```bash
lark-cli docs +fetch --as user --doc "文档URL或token" --scope outline --detail with-ids
lark-cli docs +update --as user --doc "文档URL或token" --command str_replace --pattern "旧内容" --content "新内容" --doc-format xml
lark-cli docs +update --as user --doc "文档URL或token" --command block_replace --block-id blkTarget --doc-format xml --content '<p>新段落</p>'
lark-cli docs +update --as user --doc "文档URL或token" --command block_insert_after --block-id blkAnchor --doc-format xml --content '<h2 seq="auto">新章节</h2><p>章节内容</p>'
lark-cli docs +update --as user --doc "文档URL或token" --command block_delete --block-id blkTarget
lark-cli docs +update --as user --doc "文档URL或token" --command append --doc-format xml --content '<p>文末补充</p>'
lark-cli docs +update --as user --doc "文档URL或token" --command overwrite --doc-format xml --content "@./draft.xml"
```

文档里需要画板时，先读：

```bash
lark-cli skills read lark-doc references/lark-doc-whiteboard.md
```

查看或编辑已有画板时，再运行 `lark-cli skills read lark-whiteboard`。

写完后查看创建或更新返回里的 `warnings` 和 `tips`，再用带 `--as user` 和 `--doc "文档URL或token"` 的 `docs +fetch` 回查，确认标题、正文和画板都已经写进去。这次是新建或整篇重建，回查用 `--scope full`。这次是局部更新，回查的 `--scope` 按上面更新前的同一套范围来选。没有写进去时，这次是新建，就对这篇新文档按这次要写的内容再局部更新一次；这次是局部更新，就按这次要改的范围再局部更新一次；这次是 overwrite，就再 overwrite 一次。仍失败就告诉用户。
