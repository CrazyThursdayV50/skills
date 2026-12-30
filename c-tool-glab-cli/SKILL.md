---
name: c-tool-glab-cli
description: 用 glab 或 GitLab API 操作 GitLab 时使用。检查登录、检查项目权限、创建和查看 MR、发布 MR 的整体评论和 inline 评论、拉取讨论、回复评论、resolve 讨论时触发。优先 glab；glab 做不到或要指定行号时改用 GitLab API。可以单独使用。
---

# glab CLI 使用步骤

**优先使用 glab CLI 发起操作。** 若 glab 不可用或遇到无法解决的问题，再改用 GitLab OpenAPI 发起请求。

## 1. 检查登录状态

```bash
glab auth status
```

- 已登录 → 直接进入下一步
- 未登录 → 执行登录：
  ```bash
  glab auth login
  ```

## 2. 检查项目权限

```bash
glab api "/projects/<PATH_ENCODED>/members/all/<USER_ID>" \
  | python3 -c "import sys,json; m=json.load(sys.stdin); print(m['access_level'])"
# 10=Guest 20=Reporter 30=Developer 40=Maintainer 50=Owner
```

也可直接询问用户当前权限，跳过查询。

- **只读（Reporter/Guest）**
- **可写（Developer 及以上）**

## 3. 拉取未处理的 MR 讨论

```bash
glab api "/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/discussions" \
  | python3 -c "
import sys, json
discussions = json.load(sys.stdin)
result = []
for d in discussions:
    notes = d['notes']
    unresolved = [n for n in notes if n.get('resolvable') and not n.get('resolved')]
    if unresolved:
        first = notes[0]
        result.append({
            'discussion_id': d['id'],
            'file': first.get('position', {}).get('new_path', '（MR 整体评论）'),
            'line': first.get('position', {}).get('new_line'),
            'author': first['author']['name'],
            'body': first['body'],
        })
for r in result:
    print(json.dumps(r, ensure_ascii=False))
"
```

得到每条未处理讨论的：discussion_id、文件路径、行号、作者、评论内容。

## 4. 回复讨论

```bash
glab api -X POST \
  "/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/discussions/<DISCUSSION_ID>/notes" \
  --field body="回复内容"
```

## 5. Resolve 讨论

```bash
glab api -X PUT \
  "/projects/<PATH_ENCODED>/merge_requests/<MR_IID>/discussions/<DISCUSSION_ID>?resolved=true"
```

## 6. 发布 MR 整体评论

```bash
glab mr note <MR_ID> --message "..."
```

## 7. 发布 Inline 评论（挂在具体代码行）

**重要：`glab mr note --position` 参数不存在，`glab api --field` 发送的是 form-data，GitLab 无法识别嵌套的 `position` 对象，评论会降级为普通 DiscussionNote 而不是 DiffNote。**

必须用 `curl` + `Content-Type: application/json` 才能正确发布 inline 评论。

### Step 1：获取 MR 的 diff 版本信息

```bash
glab api "/projects/<PROJECT_PATH_ENCODED>/merge_requests/<MR_ID>/versions" \
  | python3 -c "import sys,json; v=json.load(sys.stdin)[0]; print(v['base_commit_sha'], v['start_commit_sha'], v['head_commit_sha'])"
```

PROJECT_PATH_ENCODED：将项目路径中的 `/` 替换为 `%2F`

### Step 2：获取 OAuth2 Token

```bash
cat "$HOME/Library/Application Support/glab-cli/config.yml" | grep -A 6 "<your-gitlab-host>" | grep "^        token:" | awk '{print $2}'
```

### Step 3：构造 JSON 并用 curl 发送

```bash
GITLAB_TOKEN="<token>"
PROJECT_ID="<project_id>"   # 用 glab api "/projects/<PATH_ENCODED>" | python3 -c "import sys,json; print(json.load(sys.stdin)['id'])" 获取
MR_IID="<mr_iid>"

cat > /tmp/inline_comment.json << 'EOF'
{
  "body": "评论内容（支持 Markdown）",
  "position": {
    "base_sha": "<base_commit_sha>",
    "start_sha": "<start_commit_sha>",
    "head_sha": "<head_commit_sha>",
    "position_type": "text",
    "new_path": "内文件路径，如 internal/engine/handler_match.go",
    "old_path": "同上（文件未重命名时与 new_path 相同）",
    "new_line": <新文件中的行号，针对新增行>
  }
}
EOF

curl -s -X POST "https://<gitlab-host>/api/v4/projects/${PROJECT_ID}/merge_requests/${MR_IID}/discussions" \
  -H "Authorization: Bearer $GITLAB_TOKEN" \
  -H "Content-Type: application/json" \
  -d @/tmp/inline_comment.json
```

### Step 4：验证评论是否正确挂上

检查返回结果中 note 的 `type` 字段：
- `DiffNote` + `position` 不为 null → 成功，已挂在具体代码行
- `DiscussionNote` 或 `position` 为 null → 失败，position 没有生效

```bash
# 验证
curl -s ... | python3 -c "
import sys, json
d = json.load(sys.stdin)
note = d['notes'][0]
print('type:', note['type'])
print('has_position:', note.get('position') is not None)
"
```

**new_line vs old_line：**
- 新增的行（diff 中 `+` 开头）→ 用 `new_line`
- 删除的行（diff 中 `-` 开头）→ 用 `old_line`
- 上下文行（未改动）→ 同时提供 `new_line` 和 `old_line`

## 8. 创建 MR

先确认源分支已经推送到远程，再创建：

```bash
glab mr create \
  --source-branch "<SOURCE_BRANCH>" \
  --target-branch "<TARGET_BRANCH>" \
  --title "MR 标题" \
  --description "MR 描述" \
  --yes
```

`--yes` 只跳过创建时的交互确认，不会合并 MR。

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
