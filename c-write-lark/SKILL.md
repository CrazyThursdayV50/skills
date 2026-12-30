---
name: c-write-lark
description: 写飞书文档时使用。当用户说"写飞书文档""写个文档发到飞书""整理成飞书文档""发到飞书"时触发。用 lark-cli 创建或更新飞书云文档。
---

# 写飞书文档

## 安装 lark-cli

写飞书文档前，先确认本机已经装好 `lark-cli`。

1. 运行 `lark-cli --version`。能打出版本号，说明已经安装，跳到后面的用法。
2. 如果提示找不到命令，先确认本机有 Node.js 和 npm：

```bash
node -v
npm -v
```

没有 Node.js 时，先安装 Node.js，再继续。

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

把输出目录下的 `bin` 加入 `PATH` 后，重新打开终端，再运行 `lark-cli --version`。

安装完成后，写文档前还需要配置应用并登录。这两步要在浏览器里完成：

```bash
lark-cli config init --new
lark-cli auth login --recommend
lark-cli auth status
```

`config init --new` 和 `auth login` 会给出授权链接。把链接发给用户，等用户在浏览器里完成后再继续。

登录或权限出问题时，先读：

```bash
lark-cli skills read lark-shared
```

## 写飞书文档

写飞书文档时，直接在飞书里创建或更新文档。先确认目标：新建文档，还是写入已有文档。写入已有文档时，需要用户提供文档 URL 或 token。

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

写飞书文档时，默认使用 XML 格式。创建和更新时显式传入 `--doc-format xml`。用户明确要求 Markdown，或必须保真导入 Markdown 时，再改用 Markdown。

完整文档以唯一的 `<title>` 开头。正文标题使用 `<h1>` 到 `<h9>`，层级连续，不跳级。

文章标题使用 `seq="auto"`，让飞书按标题层级自动渲染标题顺序。一级标题显示为 `1`，二级标题显示为 `1.1`。

```xml
<title>文档标题</title>
<h1 seq="auto">概述</h1>
<p>正文</p>
<h2 seq="auto">背景</h2>
<p>正文</p>
```

新建文档：

```bash
lark-cli docs +create --doc-format xml --content "@./draft.xml"
```

更新已有文档时，先用 `docs +fetch` 读取当前内容，再按要改的范围做局部更新。优先使用 `docs +update` 的局部命令：替换文本、替换或插入某个 block、在指定位置增补章节、删除冗余内容。只在文末追加时，才用 `--command append`。

只有用户明确要求整篇重建，或原文已经没有保留价值时，才使用 `--command overwrite` 覆盖全文。覆盖会丢掉评论和部分资源。

```bash
lark-cli docs +fetch --doc "文档URL或token" --detail with-ids
lark-cli docs +update --doc "文档URL或token" --command str_replace --pattern "旧内容" --content "新内容"
lark-cli docs +update --doc "文档URL或token" --command block_replace --block-id blkTarget --doc-format xml --content '<p>新段落</p>'
lark-cli docs +update --doc "文档URL或token" --command block_insert_after --block-id blkAnchor --doc-format xml --content '<h2 seq="auto">新章节</h2><p>章节内容</p>'
```

文档里需要画板时，先读：

```bash
lark-cli skills read lark-doc references/lark-doc-whiteboard.md
```

查看或编辑已有画板时，再读 `lark-whiteboard`。

写完后用 `docs +fetch` 回查这次改到的内容，确认标题、正文和画板都已经写进去。
