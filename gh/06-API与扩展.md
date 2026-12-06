# gh 06 · API、别名与扩展

## 1. gh api 基本语法

```bash
gh api <endpoint> [--method METHOD] [flags]
```

| 要点 | 说明 |
| --- | --- |
| 认证 | 自动附加当前 token，无需手动构造 Header |
| 占位符 | `{owner}`、`{repo}`、`{branch}` 自动从当前仓库解析 |
| 默认方法 | GET；有 `-f`/`-F`/`--input` 时切换为 POST |
| 输出 | 默认 JSON，`--jq` 或 `--template` 可裁剪 |
| Host | `--hostname` 指定企业版主机 |

## 2. 常用示例

```bash
gh api /repos/{owner}/{repo}
gh api /repos/{owner}/{repo}/pulls/12 --jq .state
gh api /repos/{owner}/{repo}/contents --jq '.[].name'
gh api /repos/{owner}/{repo}/commits/main --jq .sha
gh api /user
gh api /user/repos --paginate --jq '.[].full_name'
gh api rate_limit --jq '.rate'
```

## 3. 传参方式

| 参数 | 类型处理 | 示例 |
| --- | --- | --- |
| `-f, --raw-field` | 字符串 | `-f description="新简介"` |
| `-F, --field` | 自动类型（数字、布尔、`@file`） | `-F private=true`、`-F body=@desc.md` |
| `--input` | 整个 JSON 体 | `--input payload.json` |
| `-H, --header` | 自定义头 | `-H "Accept: application/vnd.github+json"` |
| `-X, --method` | 指定方法 | `-X PATCH` |
| `--paginate` | 自动翻页，合并结果 | 列表接口 |
| `--slurp` | 翻页结果合并为单个数组 | 配合 `--paginate` |
| `--cache` | 缓存时长 | `--cache 1h` |
| `--jq` | 内置 jq 表达式 | `--jq '.[].name'` |
| `--template` | Go 模板 | `--template '{{range .}}{{.name}}{{"\n"}}{{end}}'` |

写操作示例：

```bash
gh api -X PATCH /repos/{owner}/{repo} -f description="学习仓库"
gh api -X POST /repos/{owner}/{repo}/issues -f title="新问题" -f body="正文"
gh api -X PUT /repos/{owner}/{repo}/contents/README.md -f message="docs: 更新" -f content="$(base64 -w0 README.md)"
gh api -X DELETE /repos/{owner}/{repo}/git/refs/tags/v0.9
```

## 4. GraphQL

```bash
gh api graphql -f query='
{
  viewer {
    login
    repositories(first: 5, orderBy: {field: PUSHED_AT, direction: DESC}) {
      nodes { nameWithOwner pushedAt }
    }
  }
}'

gh api graphql -f query='query($owner:String!,$name:String!){repository(owner:$owner,name:$name){stargazerCount}}' -f owner=Structurer -f name=LEARN_GIT
```

适用场景：一次请求取多级关联数据、精确选择字段、避免 REST 多次往返。

## 5. 别名

```bash
gh alias set co 'pr checkout'
gh alias set prc 'pr create --fill'
gh alias set myprs 'pr list --author @me --state open'
gh alias set pv 'pr view --web'
gh alias list
gh alias delete co
gh alias import aliases.yml
```

shell 别名（可执行管道与变量）：

```bash
gh alias set --shell failed 'run list --status failure --limit 5'
gh alias set --shell cleanbr '!git branch --merged main | grep -v main | xargs -r git branch -d'
```

区别：普通别名只替换 `gh` 子命令；`--shell` 别名通过 shell 执行，可调用 `git`、`grep` 等外部命令。

## 6. 扩展

```bash
gh extension list
gh extension install owner/gh-extension-name
gh extension upgrade --all
gh extension remove gh-extension-name
gh extension create my-ext        # 脚手架，生成脚本或 Go 项目
gh extension browse               # 交互式浏览扩展
```

扩展安装后以 `gh <扩展名>` 形式调用，本质是可执行文件，继承 `gh` 的认证上下文。

## 7. search

```bash
gh search repos "git 学习" --limit 10
gh search repos --language=markdown --stars=">100"
gh search code "object-format" --repo owner/repo
gh search issues "登录 超时" --state open --owner Structurer
gh search prs --author @me --merged
gh search commits "fix: typo" --author @me
```

| 子命令 | 检索对象 | 常用限定 |
| --- | --- | --- |
| `repos` | 仓库 | `--language`、`--stars`、`--topic`、`--owner` |
| `code` | 代码内容 | `--repo`、`--language`、`--filename` |
| `issues` | Issue 与 PR | `--state`、`--label`、`--author`、`--owner` |
| `prs` | 仅 PR | `--base`、`--draft`、`--merged` |
| `commits` | 提交 | `--author`、`--repo` |

代码搜索需要登录且索引存在延迟，刚推送的私有代码可能检索不到。

## 8. gist

```bash
gh gist create file.md
gh gist create file.md --desc "说明" --public
gh gist create - < input.txt
gh gist list --limit 10
gh gist view <id> --files
gh gist edit <id>
gh gist clone <id>
gh gist delete <id>
```

适合分享单文件片段，不代替正式仓库。

## 9. 其他常用子命令

```bash
gh status                       # 当前账号在各仓库的 PR / Issue 概览
gh org list
gh ruleset list                 # 分支与标签保护规则
gh ruleset check main
gh attestation verify <file> -R owner/repo
gh browse --settings
gh config list
gh completion -s bash           # 生成补全脚本
```

## 10. 脚本化范式

| 目标 | 写法 |
| --- | --- |
| 取字段 | `gh pr list --json number,title --jq '.[] | "\(.number) \(.title)"'` |
| 计数 | `gh pr list --state open --json number --jq 'length'` |
| 循环处理 | `gh issue list --json number --jq '.[].number' \| ForEach-Object { ... }` |
| 失败即退出 | `gh pr checks --watch --fail-fast` |
| 静默执行 | `GH_PROMPT_DISABLED=1 gh repo delete x --yes` |
| 指定仓库 | `GH_REPO=owner/repo gh pr list` |