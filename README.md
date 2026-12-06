# LEARN_GIT

Git 与 GitHub CLI（gh）是两套独立软件，职责不同，命令体系不同。本仓库按软件分册存放，每册内部再按主题拆分文档。

## 目录结构

```
LEARN_GIT/
├── README.md                    本文件：总索引
├── 常用命令速查.md               三套工具的高频命令合集（一页速翻）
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
├── openssh/                     OpenSSH 工具集（远程登录、文件传输、隧道、证书）
│   ├── 00-索引.md               组件构成、知识地图、一页速查
│   ├── 01-安装与基础连接.md      各平台安装、首次连接、known_hosts、会话控制
│   ├── 02-密钥与认证.md          密钥类型、ssh-keygen、authorized_keys、agent
│   ├── 03-客户端配置.md          ~/.ssh/config、ProxyJump、连接复用、保活
│   ├── 04-端口转发与隧道.md       -L/-R/-D、跳板机、autossh、systemd 常驻
│   ├── 05-服务端配置与加固.md     sshd_config、加固基线、日志、Windows 服务端
│   ├── 06-文件传输.md            scp、sftp、rsync over ssh、tar 管道
│   ├── 07-证书与主机信任.md       CA 签发、known_hosts 语法、撤销
│   └── 08-排错与安全清单.md       分层定位、错误对照表、权限矩阵、风险清单
└── git-gh-使用笔记.md           早期单文件合并版（保留备查，内容已拆入 git/ 与 gh/）
```

## 三册的分工

| 维度 | `git/` | `gh/` | `openssh/` |
| --- | --- | --- | --- |
| 作用对象 | 提交、分支、标签、树对象 | 仓库、PR、Issue、Release、Actions | 主机、密钥、隧道、文件传输 |
| 数据通道 | 本地 `.git` + Git 协议 | GitHub REST / GraphQL API | SSH 协议（22 端口或自定义端口） |
| 依赖 | 与托管平台无关 | 必须持有 GitHub token | 服务端运行 sshd |
| 断网可用 | 是（除 fetch/push） | 否 | 否（隧道与传输需链路） |
| 典型命令 | `git commit`、`git rebase` | `gh pr create`、`gh issue list` | `ssh`、`scp`、`ssh-keygen` |

判定规则：**改版本历史归 `git`，改 GitHub 上的平台对象归 `gh`，建立加密通道与传输文件归 `openssh`。** `gh` 内部会调用 `git`，`git` 通过 SSH 或 HTTPS 与远端通信，三者是叠加关系。

`git/05-远程协作.md` 的 SSH 部分只覆盖 Git 场景所需的密钥与 URL 写法，协议细节、隧道、服务端加固集中在 `openssh/` 一册。

## 建议阅读顺序

| 阶段 | 顺序 | 目标 |
| --- | --- | --- |
| 入门 | `git/00` → `git/01` → `git/02` → `openssh/01` → `openssh/02` | 能独立完成 init → add → commit → push，并理解推送依赖的 SSH 认证 |
| 日常 | `git/04` → `git/05` → `gh/01` → `gh/02` → `gh/03` | 掌握分支协作、PR 流程与远端同步 |
| 运维 | `openssh/03` → `openssh/04` → `openssh/05` | 配置多主机、建隧道、加固服务端 |
| 稳态 | `git/03` → `git/06` → `gh/05` → `gh/06` → `openssh/08` | 能撤销错误、排查异常、接入 CI |
| 深化 | `openssh/07` + 各册末尾的速查表 | 证书体系与命令肌肉记忆 |

## 本仓库环境

| 项 | 值 |
| --- | --- |
| git | 2.53.0.windows.3 |
| gh | 2.106.1 |
| OpenSSH | OpenSSH_for_Windows_9.5p2, LibreSSL 3.8.2 |
| 对象哈希格式 | SHA-256（本地与远端必须一致） |
| 托管仓库 | `Structurer/LEARN_GIT` |
| 默认分支 | `main` |

对象哈希格式是本仓库的实际坑点：远端为 SHA-256 仓库，若本地以默认 SHA-1 执行 `git init`，`git push` 会直接报 `the receiving end does not support this repository's hash algorithm`。建仓命令固定为 `git init -b main --object-format=sha256`，详见 `git/05-远程协作.md` 与 `git/06-排错与维护.md`。