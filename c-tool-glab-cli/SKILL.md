---
name: c-tool-glab-cli
description: >
  用 glab 或 GitLab API 操作 GitLab 时使用。检查登录、检查项目权限、创建和查看 MR、发布 MR 的整体评论和 inline 评论、拉取讨论、回复评论、resolve 讨论时触发。优先 glab；glab 做不到或要指定行号时改用 GitLab API。可以单独使用。在要用 glab 或 GitLab API 操作 GitLab，或者用户运行这个 skill 时使用。
  Use when operating GitLab with glab or the GitLab API, or when the user runs this skill.
---

# glab CLI 使用步骤

优先使用 glab 发起操作。glab 不可用，或 glab 做不到这次操作时，改用 GitLab API。inline 评论要指定行号，必须用 GitLab API 发送 JSON。

每次操作前先检查登录。后面各节按这次要做的事选用，不必从第 1 节做到第 9 节。

写操作失败时，停下来把错误告诉用户，不要当成已经成功。

## 占位符

第一次用到这些名字之前，先按这里取值：

- `<PATH_ENCODED>`：把项目路径里的 `/` 换成 `%2F`。
- `<USER_ID>`：当前用户的数字 ID。用 `glab api "/user"` 取返回里的 `id`。glab 不可用时，用下面「读取 token」得到的 token，请求 `GET https://<gitlab-host>/api/v4/user`。查询失败时，停下来告诉用户。
- `<MR_IID>`：项目里看到的 MR 编号，不是 GitLab 全局 `id`。
- `<gitlab-host>`：GitLab 主机名。

## 读取 token

inline 评论和 glab 不可用时的 GitLab API 请求，需要 token。按 glab 实际保存 token 的位置读取，不要把某一种系统路径写成唯一位置，也不要改 glab 的配置。

1. 环境变量已经有值时，按这个顺序取第一个有值的：`GITLAB_TOKEN`、`GITLAB_ACCESS_TOKEN`、`OAUTH_TOKEN`。这次用的是 `OAUTH_TOKEN` 时，记下这是 OAuth token。这次用的是 `GITLAB_ACCESS_TOKEN` 时，记下这是 access token。这次用的是 `GITLAB_TOKEN` 时：若 `GITLAB_TOKEN_KIND` 已经是 `oauth` 或 `access`，沿用这个值；否则按下面第 2 步判断种类，判断完成之前不要新 export `GITLAB_TOKEN`。不要只因为值来自 `GITLAB_TOKEN` 就记成 access token。不要在 token 已经放进 `GITLAB_TOKEN` 之后，再用 `OAUTH_TOKEN` 是否等于当前 token 来猜种类。
2. 需要判断种类时，先判断种类。环境变量里还没有 token 时，判断完再读取 token。判断种类时必须执行 `glab config get is_oauth2 --host <gitlab-host>`，值为 `true` 时记下这是 OAuth token。`GLAB_IS_OAUTH2` 为 `true` 时，同样记下这是 OAuth token。再执行 `glab auth status --hostname <gitlab-host>`，不要加 `--show-token`。输出表明当前是 OAuth 登录时，记下这是 OAuth token。`GITLAB_TOKEN` 已经在环境变量里时，不要只凭 `glab auth status` 的输出记成 access token；这时仍以 `is_oauth2` 和 `GLAB_IS_OAUTH2` 为准。都对不上时，记下这是 access token。种类判断完之后，如果还要从 glab 配置读取 token，再执行 `GITLAB_TOKEN="$(glab config get token --host <gitlab-host>)"`，把输出直接赋给 `GITLAB_TOKEN`，不要把这条命令的输出展示出来，这时先不要 export。这个命令会从配置文件或系统钥匙串取出当前主机的 token。不要在 token 已经放进 `GITLAB_TOKEN` 之后，再用 `OAUTH_TOKEN` 是否等于当前 token 来猜种类。
3. 需要确认配置文件位置时，用 `glab config path`。`GLAB_CONFIG_DIR` 已设置时，配置在该目录下。macOS 上也可能是 `$HOME/Library/Application Support/glab-cli/config.yml`，Linux 上通常是 `~/.config/glab-cli/config.yml`。目录名是 glab 自己的 `glab-cli`，不要改这个路径。

把读到的 token 放进 `GITLAB_TOKEN` 并 export。种类记进 `GITLAB_TOKEN_KIND` 并 export：OAuth token 写成 `oauth`，access token 写成 `access`。种类是 `oauth` 时，同时 `export GLAB_IS_OAUTH2=true`，避免后续 glab 把这份 token 按 access token 发送。种类是 `access` 时，不要设置 `GLAB_IS_OAUTH2`。直接给后续请求用。不要回显，不要打印，不要写进对话或日志。读不到 token，或种类记不下来时，停下来告诉用户。

OAuth token 用 `Authorization: Bearer`。个人、项目、群组 access token 用 `PRIVATE-TOKEN`。后面各处 curl 回退，包括 inline 评论，都按这次记下的种类选请求头。

下面这段 python 只作为管道左侧，接到 curl 的标准输入，不要单独执行。单独执行会把带 token 的请求头打到输出。

```bash
python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body "https://<gitlab-host>/api/v4/user" -H @-
```

curl 请求头从标准输入传入，不要把 token 写在命令行参数里。每一处 curl 回退都这样传。

所用 curl 不能从标准输入读请求头时，改用权限受限的 curl 配置文件传入请求头，用完删掉。不要把 token 打印出来。

```bash
CURL_CFG="$(mktemp)"
chmod 600 "$CURL_CFG"
python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
out = sys.argv[1]
if kind == "oauth":
    header = "Authorization: Bearer %s" % token
elif kind == "access":
    header = "PRIVATE-TOKEN: %s" % token
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
open(out, "w").write("header = \"%s\"\n" % header.replace("\\", "\\\\").replace("\"", "\\\""))
' "$CURL_CFG"
curl -sS --fail-with-body -K "$CURL_CFG" "https://<gitlab-host>/api/v4/user"
rm -f "$CURL_CFG"
```

curl 回退都加上 `--fail-with-body`，HTTP 错误时以非零退出，并保留错误响应体。这个选项需要 curl 7.76 及以上。所用 curl 没有这个选项时，先把响应体和 HTTP 状态码分开保存；curl 自身失败，或状态码是 4xx、5xx 时，按失败停下，并保留错误响应体。命令失败时，停下来告诉用户。

```bash
BODY_FILE="$(mktemp)"
HTTP_CODE=$(python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS -o "$BODY_FILE" -w '%{http_code}' "https://<gitlab-host>/api/v4/user" -H @-) || { echo "请求失败" >&2; rm -f "$BODY_FILE"; exit 1; }
case "$HTTP_CODE" in
  4*|5*) echo "请求失败" >&2; cat "$BODY_FILE" >&2; rm -f "$BODY_FILE"; exit 1 ;;
esac
# 成功后再使用 "$BODY_FILE" 里的响应体
rm -f "$BODY_FILE"
```

后面各节的 curl 例子按有 `--fail-with-body`、并且能从标准输入读请求头来写。所用 curl 缺其中一项时，按上面的对应办法替换，不要把 token 写进命令行。

## 1. 检查登录状态

```bash
glab auth status
```

- 已登录 → 继续做这次要做的操作
- 未登录 → 执行登录：
  ```bash
  glab auth login
  ```
- 登录失败 → 停下来告诉用户

glab 不可用时，按「读取 token」取得 token，再请求：

```bash
python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body "https://<gitlab-host>/api/v4/user" -H @-
```

请求失败时，停下来告诉用户。

## 2. 检查项目权限

默认先查接口。查询失败时，停下来告诉用户，不要继续后面的写操作。

```bash
glab api "/projects/<PATH_ENCODED>/members/all/<USER_ID>" \
  | python3 -c "import sys,json; m=json.load(sys.stdin); print(m['access_level'])"
```

glab 不可用时：

```bash
python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/members/all/<USER_ID>" -H @-
```

权限数字：

`5=Minimal Access 10=Guest 15=Planner 20=Reporter 25=Security Manager 30=Developer 40=Maintainer 50=Owner`

- 通常能推代码：Developer 及以上
- 通常不能推代码：Reporter、Planner、Security Manager、Guest、Minimal Access
- Reporter、Planner、Security Manager 通常仍可评论 MR。项目把 merge request 设成 Only Project Members 时，Planner 通常不能评论
- Guest 通常不能走本 skill 的普通评论命令。公开项目上，以及 GitLab Self-Managed 的内部项目上，Guest 通常仍可通过 review Comment 留下评论；私有项目上通常不能评论。项目把 merge request 设成 Only Project Members 时，Guest 和 Planner 不能做对应的评论或 review Comment。不要把公开项目上的 Guest 当成可以直接用第 6 节、第 7 节的普通评论命令

不能推代码时，不要创建 MR。没有评论权限时，不要发评论、回复或 resolve。resolve 还要满足 GitLab 对 resolve 的角色要求，或当前用户是被审查变更的作者。Reporter、Planner、Security Manager 通常能评论，但不能仅凭角色 resolve 别人的讨论。权限不够时，停下来告诉用户。

## 3. 拉取未处理的 MR 讨论

必须取完全部讨论，再筛选未处理项。讨论接口默认每页 20 条，不要只取第一页。

```bash
glab api --paginate --output ndjson \
  "/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/discussions?per_page=100"
```

`--output ndjson` 时每一行是一条讨论。按行解析。不要把全部输出一次性 `json.load`。

```bash
glab api --paginate --output ndjson \
  "/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/discussions?per_page=100" \
  | python3 -c "
import sys, json
result = []
for line in sys.stdin:
    line = line.strip()
    if not line:
        continue
    d = json.loads(line)
    notes = d['notes']
    unresolved = [n for n in notes if n.get('resolvable') and not n.get('resolved')]
    if unresolved:
        first = notes[0]
        position = first.get('position') or {}
        result.append({
            'discussion_id': d['id'],
            'file': position.get('new_path', '（MR 整体评论）'),
            'new_line': position.get('new_line'),
            'old_line': position.get('old_line'),
            'author': first['author']['name'],
            'body': first['body'],
        })
for r in result:
    print(json.dumps(r, ensure_ascii=False))
"
```

得到每条未处理讨论的：discussion_id、文件路径、`new_line`、`old_line`、作者、评论内容。整体评论没有文件路径和行号。删除行上的评论可能只有 `old_line`。

glab 不可用时，按页请求 GitLab API。先确认返回是讨论数组。不是数组，或请求失败，就停下来告诉用户。JSON 解析失败也停下来告诉用户，不要当成空数组结束翻页。空数组再结束翻页。

```bash
page=1
while :; do
  body=$(python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/discussions?per_page=100&page=${page}" -H @-) || { echo "请求失败" >&2; exit 1; }
  python3 -c "import json,sys
try:
    d=json.loads(sys.argv[1])
except Exception:
    raise SystemExit(3)
if not isinstance(d, list):
    raise SystemExit(2)
raise SystemExit(0 if d else 1)" "$body"
  status=$?
  if [ "$status" -eq 3 ]; then
    echo "讨论返回无法解析" >&2
    exit 1
  fi
  if [ "$status" -eq 2 ]; then
    echo "返回不是讨论数组" >&2
    exit 1
  fi
  if [ "$status" -eq 1 ]; then
    break
  fi
  printf '%s\n' "$body"
  page=$((page + 1))
done
```

把各页收齐后再按上面的规则筛选未处理讨论。请求失败时，停下来告诉用户。

## 4. 回复讨论

没有评论权限时，不要回复。

```bash
glab api -X POST \
  "/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/discussions/<DISCUSSION_ID>/notes" \
  --field body="回复内容"
```

glab 不可用时：

```bash
python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body -X POST \
  "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/discussions/<DISCUSSION_ID>/notes" \
  -H @- \
  --data-urlencode "body=回复内容"
```

失败时停下来，把错误告诉用户。

## 5. Resolve 讨论

没有评论权限时，不要 resolve。resolve 还要满足第 2 节写的角色要求，或当前用户是被审查变更的作者。权限不够时，停下来告诉用户。

```bash
glab api -X PUT \
  "/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/discussions/<DISCUSSION_ID>?resolved=true"
```

glab 不可用时：

```bash
python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body -X PUT \
  "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/discussions/<DISCUSSION_ID>?resolved=true" \
  -H @-
```

失败时停下来，把错误告诉用户。

## 6. 发布 MR 整体评论

没有评论权限时，不要发评论。

```bash
glab mr note <MR_IID> --message "..."
```

glab 不可用时：

```bash
python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body -X POST \
  "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/notes" \
  -H @- \
  --data-urlencode "body=评论内容"
```

失败时停下来，把错误告诉用户。

## 7. 发布 Inline 评论（挂在具体代码行）

没有评论权限时，不要发评论。

**重要：`glab mr note --position` 参数不存在。现行 glab 的 `--field` 默认把参数放进 JSON 请求体，以 `{` 开头的值会解析成 JSON 对象；带方括号的字段名在 JSON 请求体里会报错。不要用 `position[base_sha]=...` 这种带方括号的字段名。嵌套的 `position` 可以用 `-F 'position={...}'` 或 `--input` 发送。本 skill 下面的步骤用 `curl` + `Content-Type: application/json` 发送。**

### Step 1：获取 MR 的 diff 版本信息

```bash
glab api "/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/versions" \
  | python3 -c "import sys,json; v=json.load(sys.stdin); raise SystemExit('versions empty') if not v else print(v[0]['base_commit_sha'], v[0]['start_commit_sha'], v[0]['head_commit_sha'])"
```

glab 不可用时：

```bash
versions=$(python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/versions" -H @-) || { echo "请求失败" >&2; exit 1; }
python3 -c "import sys,json; v=json.loads(sys.argv[1]); raise SystemExit('versions empty') if not isinstance(v, list) or not v else print(v[0]['base_commit_sha'], v[0]['start_commit_sha'], v[0]['head_commit_sha'])" "$versions"
```

versions 列表为空，或请求失败时，停下来告诉用户。

### Step 2：读取 token

按上面「读取 token」一节读取。不要打印 token。

### Step 3：构造 JSON 并用 curl 发送

先按评论落在哪一种行，决定要填的行号：

- 新增的行（diff 中 `+` 开头）→ 填 `new_line`
- 删除的行（diff 中 `-` 开头）→ 填 `old_line`
- 上下文行（未改动）→ 同时填 `new_line` 和 `old_line`

每次请求使用各自的临时文件，例如 `mktemp`。不要写死 `/tmp/inline_comment.json`，也不要只按 MR IID 区分。用完可以删掉。

用 python 生成 JSON，由程序负责转义正文。不要把未转义的评论正文填进 JSON 模板。删除行和上下文行按下面例子后面的说明，改行类型和传入的行号。

先取项目数字 id，再发评论。glab 可用时只走第一支；glab 不可用时只走第二支。不要两支一起执行。取 id 失败时，停下来告诉用户。

glab 可用时：

```bash
PROJECT_ID=$(glab api "/projects/<PATH_ENCODED>" | python3 -c "import sys,json; print(json.load(sys.stdin)['id'])")
```

glab 不可用时：

```bash
project=$(python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>" -H @-) || { echo "请求失败" >&2; exit 1; }
PROJECT_ID=$(python3 -c "import sys,json; print(json.loads(sys.argv[1])['id'])" "$project")
```

```bash
MR_IID="<MR_IID>"
INLINE_JSON="$(mktemp)"
INLINE_BODY="评论内容（支持 Markdown）"

python3 -c '
import json, sys
body, new_path, old_path, out = sys.argv[1], sys.argv[2], sys.argv[3], sys.argv[4]
base_sha, start_sha, head_sha = sys.argv[5], sys.argv[6], sys.argv[7]
line_kind = sys.argv[8]
position = {
    "base_sha": base_sha,
    "start_sha": start_sha,
    "head_sha": head_sha,
    "position_type": "text",
    "new_path": new_path,
    "old_path": old_path,
}
# 新增行填 new_line；删除行填 old_line；上下文行两个都填。
if line_kind == "added":
    position["new_line"] = int(sys.argv[9])
elif line_kind == "removed":
    position["old_line"] = int(sys.argv[9])
elif line_kind == "context":
    position["new_line"] = int(sys.argv[9])
    position["old_line"] = int(sys.argv[10])
else:
    raise SystemExit("line kind must be added, removed, or context")
json.dump({"body": body, "position": position}, open(out, "w"), ensure_ascii=False)
' "$INLINE_BODY" "文件路径，如 internal/engine/handler_match.go" "同上（文件未重命名时与 new_path 相同）" "$INLINE_JSON" "<base_commit_sha>" "<start_commit_sha>" "<head_commit_sha>" "added" "<新文件中的行号>"

python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
sys.stdout.write("Content-Type: application/json\n")
' | curl -sS --fail-with-body -X POST "https://<gitlab-host>/api/v4/projects/${PROJECT_ID}/merge_requests/${MR_IID}/discussions" \
  -H @- \
  -d @"$INLINE_JSON"
```

删除行把行类型换成 `removed`，行号换成旧文件中的行号。上下文行把行类型换成 `context`，并同时传入新文件中的行号和旧文件中的行号。

### Step 4：验证评论是否正确挂上

直接检查刚才 POST 的返回，不要再发一次 curl。检查返回的讨论里第一条 note：

- `type` 是 `DiffNote`，并且带有 `position` 对象 → 成功，已挂在具体代码行
- 不是 `DiffNote`，或没有 `position` 对象 → 失败，position 没有生效

不要按 `position` 为 null 判断。验证失败时，不要当成已经挂上行，把错误告诉用户。

## 8. 创建 MR

不能推代码时，不要创建 MR。先确认源分支已经推送到远程。

创建前先查看同一源分支是否已有 MR：

```bash
glab mr list --source-branch "<SOURCE_BRANCH>"
```

glab 不可用时：

```bash
python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/merge_requests?source_branch=<SOURCE_BRANCH>&state=opened" -H @-
```

已经有 MR 时，查看已有 MR，不要再创建。

没有已有 MR 时再创建：

```bash
glab mr create \
  --source-branch "<SOURCE_BRANCH>" \
  --target-branch "<TARGET_BRANCH>" \
  --title "MR 标题" \
  --description "MR 描述" \
  --yes
```

glab 不可用时：

```bash
python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body -X POST "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/merge_requests" \
  -H @- \
  --data-urlencode "source_branch=<SOURCE_BRANCH>" \
  --data-urlencode "target_branch=<TARGET_BRANCH>" \
  --data-urlencode "title=MR 标题" \
  --data-urlencode "description=MR 描述"
```

`--yes` 只跳过创建时的交互确认，不会合并 MR。创建成功后，记下返回的 MR 链接。创建失败时，停下来把错误告诉用户。

## 9. 查看 MR

```bash
# 查看某个源分支上已有的 MR
glab mr list --source-branch "<SOURCE_BRANCH>"

# 查看 MR 详情
glab mr view <MR_IID>

# 查看 MR 状态、流水线状态和评论是否都已解决
glab api "/projects/<PATH_ENCODED>/merge_requests/<MR_IID>" \
  | python3 -c "
import sys, json
m = json.load(sys.stdin)
print('state:', m['state'])
print('merge_status:', m.get('detailed_merge_status') or m.get('merge_status'))
print('pipeline:', (m.get('head_pipeline') or {}).get('status'))
print('discussions_resolved:', m.get('blocking_discussions_resolved'))
print('url:', m['web_url'])
"

# 查看审批情况
glab api "/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/approvals" \
  | python3 -c "
import sys, json
a = json.load(sys.stdin)
print('approved:', a.get('approved'))
print('approved_by:', [x['user']['name'] for x in a.get('approved_by', [])])
"
```

glab 不可用时：

```bash
# 列出同一源分支上已有的 MR
python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/merge_requests?source_branch=<SOURCE_BRANCH>&state=opened" -H @-

# 查看 MR 详情
mr=$(python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/merge_requests/<MR_IID>" -H @-) || { echo "请求失败" >&2; exit 1; }
python3 -c "
import sys, json
m = json.loads(sys.argv[1])
print('state:', m['state'])
print('merge_status:', m.get('detailed_merge_status') or m.get('merge_status'))
print('pipeline:', (m.get('head_pipeline') or {}).get('status'))
print('discussions_resolved:', m.get('blocking_discussions_resolved'))
print('url:', m['web_url'])
" "$mr"

# 查看审批情况
approvals=$(python3 -c '
import os, sys
kind = os.environ.get("GITLAB_TOKEN_KIND")
token = os.environ["GITLAB_TOKEN"]
if kind == "oauth":
    sys.stdout.write("Authorization: Bearer %s\n" % token)
elif kind == "access":
    sys.stdout.write("PRIVATE-TOKEN: %s\n" % token)
else:
    raise SystemExit("GITLAB_TOKEN_KIND missing")
' | curl -sS --fail-with-body "https://<gitlab-host>/api/v4/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/approvals" -H @-) || { echo "请求失败" >&2; exit 1; }
python3 -c "
import sys, json
a = json.loads(sys.argv[1])
print('approved:', a.get('approved'))
print('approved_by:', [x['user']['name'] for x in a.get('approved_by', [])])
" "$approvals"
```

查看失败时，停下来告诉用户。
