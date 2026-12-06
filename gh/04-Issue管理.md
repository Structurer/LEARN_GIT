# gh 04 · Issue 管理

## 1. 创建

```bash
gh issue create --title "登录超时" --body "复现步骤：..." 
gh issue create --title "文档缺失" --body-file issue.md
gh issue create --label bug --assignee @me --milestone v1.0
gh issue create --web                       # 浏览器中按模板填写
gh issue create --template bug_report.md    # 指定模板
```

| 参数 | 作用 |
| --- | --- |
| `--title` | 标题，缺省时进入交互式填写 |
| `--body` / `--body-file` | 正文 |
| `--label` | 标签，逗号分隔 |
| `--assignee` | 负责人，`@me` 为本人 |
| `--milestone` | 里程碑名称 |
| `--project` | 关联项目看板 |
| `--template` | 模板文件名（位于 `.github/ISSUE_TEMPLATE/`） |
| `--web` | 打开浏览器创建页 |

## 2. 查询

```bash
gh issue list
gh issue list --state all --limit 50
gh issue list --label bug --assignee @me
gh issue list --search "is:open no:assignee"
gh issue list --json number,title,labels,assignees --jq '.[] | "\(.number)\t\(.title)"'
gh issue view 34
gh issue view 34 --comments
gh issue view 34 --web
gh issue view 34 --json state,labels,closedAt
```

搜索限定词：

| 限定词 | 含义 |
| --- | --- |
| `is:open` / `is:closed` | 状态 |
| `is:issue` / `is:pr` | 类型 |
| `label:bug` | 标签 |
| `assignee:@me` | 指派给自己 |
| `no:assignee` | 未指派 |
| `author:@me` | 自己创建 |
| `milestone:v1.0` | 里程碑 |
| `created:>=2026-11-01` | 创建时间 |
| `sort:updated-desc` | 排序 |

## 3. 维护

```bash
gh issue comment 34 --body "已定位到原因"
gh issue comment 34 --body-file reply.md
gh issue edit 34 --title "新标题" --add-label confirmed --remove-label triage
gh issue edit 34 --add-assignee alice --milestone v1.1
gh issue close 34
gh issue close 34 --reason "not planned"
gh issue reopen 34
gh issue pin 34                 # 置顶
gh issue lock 34 --reason spam  # 锁定讨论
gh issue transfer 34 other-owner/other-repo
gh issue delete 34 --yes        # 仅仓库管理员可用，不可逆
```

关闭原因取值：`completed`（默认，已完成）、`not planned`（不处理）。

## 4. 与分支联动

```bash
gh issue develop 34                 # 基于 Issue 创建关联分支
gh issue develop 34 --name fix/34-login
gh issue develop 34 --base develop
gh issue develop 34 --checkout      # 创建并切换到该分支
gh issue develop 34 --list          # 列出关联分支
```

生成的 Issue 会记录关联分支，PR 合并后该分支自动在 Issue 时间线上留痕。

## 5. Issue 与 PR 的关系

| 维度 | Issue | PR |
| --- | --- | --- |
| 本质 | 问题 / 需求记录 | 代码变更提议 |
| 是否含 diff | 否 | 是 |
| 合并行为 | 无 | 合入目标分支 |
| 编号空间 | 与 PR 共用同一序列 | 与 Issue 共用同一序列 |
| `is:issue` / `is:pr` | 区分方式 | 区分方式 |
| 自动关闭 | 被 `Closes #n` 引用 | 合并时触发 |

同一编号不会既是 Issue 又是 PR，`gh issue view 12` 与 `gh pr view 12` 指向不同对象时不会冲突，因为编号全局唯一。

## 6. 标签体系

```bash
gh label list
gh label create "priority:high" --color d73a4a --description "高优先级"
gh label edit bug --new-name "type:bug"
gh label delete stale --yes
gh label clone owner/template-repo          # 从其他仓库复制标签集
```

推荐分类：

| 前缀 | 示例 | 用途 |
| --- | --- | --- |
| `type:` | `type:bug`、`type:feature` | 变更类型 |
| `priority:` | `priority:high` | 优先级 |
| `status:` | `status:blocked` | 流转状态 |
| `area:` | `area:cli`、`area:docs` | 影响范围 |
| `good first issue` | — | 新贡献者入口 |

## 7. 模板

`.github/ISSUE_TEMPLATE/bug_report.md`：

```markdown
---
name: 缺陷报告
about: 记录可复现的问题
labels: bug
---

## 现象

## 复现步骤

## 期望行为

## 环境
- 版本：
- 系统：
```

`config.yml` 可关闭空白 Issue 并给出引导链接。

## 8. 里程碑与项目

```bash
gh api repos/{owner}/{repo}/milestones --jq '.[] | "\(.title) \(.open_issues)/\(.closed_issues)"'
gh issue list --milestone v1.0
gh project list --owner owner
gh issue create --project "Roadmap"
```

里程碑用于版本分组与进度统计，Projects 用于看板式排期，二者可叠加。

## 9. 批量操作

```bash
# 把所有未指派且无标签的 Issue 打上 triage 标签
gh issue list --search "is:open no:assignee no:label" --json number --jq '.[].number' |
  ForEach-Object { gh issue edit $_ --add-label triage }

# 批量关闭已解决的历史 Issue
gh issue list --search "is:open label:stale" --json number --jq '.[].number' |
  ForEach-Object { gh issue close $_ --reason "not planned" }
```

脚本化前提：`gh` 已认证，且关闭交互提示（`gh config set prompt disabled` 或 `GH_PROMPT_DISABLED=1`）。