# LEARN_GIT

Git 与 GitHub CLI（gh）是两套独立软件，职责不同，命令体系不同。本仓库按软件分册存放，每册内部再按主题拆分文档。

## 目录结构

```
LEARN_GIT/
├── README.md                    本文件：总索引
├── git/                         Git 版本控制（本地 + 任意 Git 服务器）
│   ├── 00-索引.md               知识地图、核心模型、命令速查
│   ├── 01-安装与配置.md          安装、config 层级、身份、换行符、SSH、凭据
│   ├── 02-仓库与提交.md          init/clone、四区、status/diff/add/commit、ignore
│   ├── 03-撤销与历史重写.md       restore/reset/revert/amend/reflog/filter-repo
│   ├── 04-分支与合并.md          branch/switch/merge/rebase/cherry-pick/tag/worktree
│   ├── 05-远程协作.md            remote/fetch/pull/push/上游/强推/多远程
│   └── 06-排错与维护.md          错误对照表、fsck/gc/bisect/性能/大文件
├── gh/                          GitHub CLI（GitHub 平台对象操作）
│   ├── 00-索引.md               gh 定位、与 git 的边界、命令地图
│   ├── 01-安装与认证.md          安装、auth 全流程、scope、config、环境变量
│   ├── 02-仓库操作.md           repo create/clone/fork/sync/edit/delete
│   ├── 03-PR工作流.md           pr create/list/view/checkout/review/merge
│   ├── 04-Issue管理.md          issue 全流程、label、milestone、develop
│   ├── 05-Release与Actions.md   release 发布资产、workflow/run/secret
│   ├── 06-API与扩展.md          gh api、graphql、alias、extension、search、gist
│   └── 07-排错与最佳实践.md      错误对照表、CI 用法、脚本化、安全
└── git-gh-使用笔记.md           早期单文件合并版（保留备查，内容已拆入上述两册）
```

## 两册的分工

| 维度 | `git/` | `gh/` |
| --- | --- | --- |
| 作用对象 | 提交、分支、标签、树对象 | 仓库、PR、Issue、Release、Actions |
| 数据通道 | 本地 `.git` + Git 协议 | GitHub REST / GraphQL API |
| 依赖 | 与托管平台无关 | 必须持有 GitHub token |
| 断网可用 | 是（除 fetch/push） | 否 |
| 典型命令 | `git commit`、`git rebase` | `gh pr create`、`gh issue list` |

判定规则：**改版本历史归 `git`，改 GitHub 上的平台对象归 `gh`。** `gh` 内部会调用 `git`（如 `gh pr checkout`），二者是分层调用关系，不是替代关系。

## 建议阅读顺序

| 阶段 | 顺序 | 目标 |
| --- | --- | --- |
| 入门 | `git/00` → `git/01` → `git/02` | 能独立完成 init → add → commit → push |
| 日常 | `git/04` → `git/05` → `gh/01` → `gh/02` → `gh/03` | 掌握分支协作与 PR 流程 |
| 稳态 | `git/03` → `git/06` → `gh/05` → `gh/06` | 能撤销错误、排查异常、接入 CI |
| 深化 | `gh/07` + 各册末尾的速查表 | 形成个人命令肌肉记忆 |

## 本仓库环境

| 项 | 值 |
| --- | --- |
| git | 2.53.0.windows.3 |
| gh | 2.106.1 |
| 对象哈希格式 | SHA-256（本地与远端必须一致） |
| 托管仓库 | `Structurer/LEARN_GIT` |
| 默认分支 | `main` |

对象哈希格式是本仓库的实际坑点：远端为 SHA-256 仓库，若本地以默认 SHA-1 执行 `git init`，`git push` 会直接报 `the receiving end does not support this repository's hash algorithm`。建仓命令固定为 `git init -b main --object-format=sha256`，详见 `git/05-远程协作.md` 与 `git/06-排错与维护.md`。