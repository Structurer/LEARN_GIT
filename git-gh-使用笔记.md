# Git 与 GitHub CLI 使用笔记

环境实测：`git 2.53.0.windows.3`、`gh 2.106.1`，仓库 `LEARN_GIT` 目前为 `main` 分支、零提交、无远程。

---

## 0. 职责边界

| 工具 | 作用域 | 数据来源 | 典型动作 |
| --- | --- | --- | --- |
| `git` | 本地版本库 + 任意 Git 服务器 | 本地 `.git` 目录、SSH/HTTPS 协议 | 提交、分支、合并、同步 |
| `gh` | GitHub 平台 API | GitHub REST/GraphQL，依赖 token | 建仓、PR、Issue、Release、Actions |

判定规则：**凡是"版本历史"操作归 `git`；凡是"GitHub 平台对象"操作归 `gh`**。`gh` 内部仍会调用 `git`（如 `gh pr checkout` 会执行 fetch + switch），二者不是替代关系。

---

## 1. 基础模型

### 1.1 四个区域与数据流向

```mermaid
flowchart LR
    W["工作区<br/>Working Tree"] -->|"git add"| I["暂存区<br/>Index / Stage"]
    I -->|"git commit"| L["本地版本库<br/>.git / Repository"]
    L -->|"git push"| R["远程版本库<br/>Remote"]
    R -->|"git fetch / git pull"| L
    L -->|"git restore --staged"| I
    I -->|"git restore"| W
    L -->|"git reset --hard / git checkout"| W
```

- 工作区：磁盘上可见的文件，改动未受版本控制保护。
- 暂存区（index）：下一次提交的快照清单，本质是 `.git/index` 二进制文件。
- 本地版本库：对象数据库 + 引用，提交后数据不可变。
- 远程版本库：另一份完整仓库；`git` 中"远程"只是 URL 别名，不区分托管商。

### 1.2 提交状态的三态判定

| `git status` 提示 | 含义 | 对应操作 |
| --- | --- | --- |
| Untracked files | 新文件，未被跟踪 | `git add` |
| Changes not staged for commit | 已跟踪文件被修改，未暂存 | `git add` |
| Changes to be committed | 已暂存，待提交 | `git commit` |
| nothing to commit, working tree clean | 工作区与 HEAD 一致 | 无 |

### 1.3 对象模型

| 对象 | 内容 | 说明 |
| --- | --- | --- |
| blob | 文件内容（不含文件名） | 相同内容只存一份，天然去重 |
| tree | 目录项（名称、模式、指向的 blob/tree） | 一个 tree 即一个快照 |
| commit | 根 tree、父提交、作者/提交者、时间、信息 | 形成 DAG（有向无环图） |
| tag（annotated） | 指向 commit 的独立对象，含签名与说明 | 轻量 tag 只是引用 |

- 提交 ID 为对象内容的哈希（默认 SHA-1，40 位十六进制；`git init --object-format=sha256` 可切换）。
- 提交不可修改：`--amend`、`rebase`、`filter-repo` 都是"生成新对象 + 移动引用"，旧对象仍可通过 `reflog` 找回直至 gc。

### 1.4 引用体系

| 引用 | 含义 |
| --- | --- |
| `HEAD` | 当前检出的位置，通常指向某分支，`detached` 时直接指向 commit |
| `main` / `feature-x` | 本地分支，指向某个 commit |
| `origin/main` | 远程跟踪分支，只读快照，不随远端自动更新 |
| `origin` | 远程名（URL 别名） |
| `tag` | 语义化版本锚点 |
| `HEAD~n` / `HEAD^` / `HEAD@{2}` | 第 n 代祖先 / 第一父提交 / reflog 第 2 条 |

---

## 2. 初始配置

```bash
git config --global user.name  "Name"
git config --global user.email "mail@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase true          # pull 默认变基，避免多余 merge 提交
git config --global core.autocrlf true        # Windows：检出转 CRLF，提交转 LF
git config --global core.quotepath false      # 中文文件名不转义显示
git config --global core.editor "code --wait"
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global --list --show-origin      # 查看配置来源，排查覆盖关系
```

配置优先级：`--system` < `--global` < `--local`（仓库内 `.git/config`）< `-c key=value` 临时覆盖。

---

## 3. 创建与获取仓库

| 动作 | 命令 |
| --- | --- |
| 新建本地仓库 | `git init` |
| 完整克隆 | `git clone <url> [dir]` |
| 浅克隆（只要最近历史） | `git clone --depth 1 <url>` |
| 部分克隆（按需拉取 blob） | `git clone --filter=blob:none <url>` |
| 单分支克隆 | `git clone -b main --single-branch <url>` |
| 转换为裸仓库 | `git clone --bare <url>` |

---

## 4. 日常提交循环

```bash
git status -sb                 # 简洁状态
git diff                       # 工作区 vs 暂存区
git diff --staged              # 暂存区 vs HEAD
git add <file>                 # 暂存指定文件
git add -p                     # 交互式按块暂存（拆分无关改动）
git add -A                     # 暂存全部（含新增、修改、删除）
git commit -m "feat: 说明"      # 提交
git commit -am "fix: 说明"      # 跳过 add，仅对已跟踪文件有效
git log --oneline --graph --decorate --all
```

提交信息规范（Conventional Commits）：

| 前缀 | 用途 |
| --- | --- |
| `feat` | 新功能 |
| `fix` | 缺陷修复 |
| `refactor` | 重构，行为不变 |
| `docs` / `style` / `test` / `build` / `ci` / `chore` | 文档、格式、测试、构建、CI、杂务 |
| `perf` | 性能优化 |
| `BREAKING CHANGE`（页脚） | 破坏性变更，触发主版本号 |

原则：一次提交只表达一个逻辑变更；标题行不超过 50 字符；正文说明"为什么"，而非"改了什么"。

---

## 5. 撤销与修正（按状态分类）

| 场景 | 命令 | 影响 |
| --- | --- | --- |
| 丢弃工作区某文件改动 | `git restore <file>` | 不可恢复，先确认 |
| 取消暂存，保留改动 | `git restore --staged <file>` | 回到未暂存状态 |
| 暂存区与工作区同时回退到 HEAD | `git restore --source=HEAD --staged --worktree <file>` | 双重丢弃 |
| 修改最后一次提交信息/内容 | `git add <file>; git commit --amend` | 生成新 commit，替换旧 ID |
| 撤销最后一次提交，保留改动在暂存区 | `git reset --soft HEAD~1` | 本地未推送时使用 |
| 撤销提交，改动退回工作区 | `git reset HEAD~1`（默认 `--mixed`） | 同上 |
| 彻底丢弃提交与改动 | `git reset --hard HEAD~1` | 高危，改动无法从工作区找回 |
| 撤销已推送的提交 | `git revert <sha>` | 生成反向提交，历史可追溯，公共分支唯一正确做法 |
| 撤销一次合并提交 | `git revert -m 1 <merge-sha>` | `-m 1` 指定保留第一父提交主线 |
| 找回误删的分支/提交 | `git reflog` → `git switch -c <branch> <sha>` | reflog 默认保留 90 天 |
| 删除未跟踪文件（预览） | `git clean -nd` | `-n` 为干跑，确认后再 `-fd` |

判定规则：**未推送用 `reset`，已推送用 `revert`；公共分支禁止 `reset --hard` + 强推。**

---

## 6. 分支

```bash
git branch                        # 本地分支
git branch -vv                    # 含上游与领先/落后计数
git switch -c feature/login       # 新建并切换
git switch main                   # 切换
git switch -                      # 回到上一个分支
git switch --detach <sha>         # 分离 HEAD，只读查看
git branch -d feature/login       # 已合并才允许删除
git branch -D feature/login       # 强制删除
git branch -m old new             # 重命名
git push origin --delete feature  # 删除远程分支
```

### 6.1 合并策略对比

| 方式 | 命令 | 历史形态 | 适用 |
| --- | --- | --- | --- |
| 快进合并 | `git merge feature` | 线性，无 merge 提交 | 分支落后于特性分支，无分叉 |
| 强制合并提交 | `git merge --no-ff feature` | 保留分支拓扑 | 需要可回溯的功能块 |
| 压缩合并 | `git merge --squash feature` | 所有改动压成一个提交，不产生父子关联 | 特性分支提交零碎 |
| 变基 | `git rebase main` | 线性，重写提交 ID | 本地分支整理后再提交 PR |

**变基铁律**：已被他人拉取的提交不做变基。变基会重写 SHA，导致协作方历史分叉。

### 6.2 交互式变基

```bash
git rebase -i HEAD~3
```

| 指令 | 作用 |
| --- | --- |
| `pick` | 保留 |
| `reword` | 改提交信息 |
| `edit` | 暂停以便修改内容 |
| `squash` / `fixup` | 合并到上一提交（后者丢弃信息） |
| `drop` | 删除提交 |
| `exec` | 插入命令 |

配套：`git commit --fixup <sha>` + `git rebase -i --autosquash` 自动归并修补提交。

### 6.3 摘取与移植

```bash
git cherry-pick <sha>              # 把单个提交复制到当前分支（新 SHA）
git cherry-pick <a>..<b>           # 区间
git cherry-pick -x <sha>           # 在信息中记录来源 SHA
git rebase --onto main old-base feature   # 把 feature 中 old-base 之后的提交搬到 main
```

---

## 7. 冲突处理流程

1. `git status` 列出 `both modified` 文件。
2. 编辑冲突标记区（`<<<<<<<` / `=======` / `>>>>>>>`），保留目标内容。
3. `git add <file>` 标记已解决。
4. 按上下文收尾：
   - merge 中：`git merge --continue`
   - rebase 中：`git rebase --continue`
   - cherry-pick 中：`git cherry-pick --continue`
5. 放弃本次操作：`git merge --abort` / `git rebase --abort` / `git cherry-pick --abort`。

辅助配置：

```bash
git config --global merge.conflictstyle zdiff3   # 显示共同祖先片段，判断更准
git config --global rerere.enabled true          # 记录冲突解决方式，重复冲突自动复用
git checkout --ours <file> / --theirs <file>     # 整体取一边（注意 rebase 中 ours/theirs 语义反转）
```

---

## 8. 远程协作

```bash
git remote -v
git remote add origin git@github.com:owner/repo.git
git remote set-url origin <new-url>
git remote rename origin upstream
git fetch origin                  # 只更新远程跟踪分支，不动工作区
git fetch --prune                 # 清理远端已删除的分支引用
git pull                          # fetch + merge（或按 pull.rebase 变基）
git pull --rebase                 # 显式变基拉取
git push -u origin main           # 首次推送并建立上游
git push                          # 之后可省略参数
git push --force-with-lease       # 安全强推：远端有新提交则拒绝
git push origin --tags
git push origin :refs/tags/v1.0   # 删除远程标签
```

| 概念 | 说明 |
| --- | --- |
| 上游（upstream） | 本地分支默认追踪的远程分支，`git branch -u origin/main` 可设 |
| ahead / behind | `git status` 中的领先与落后提交数，决定 push / pull |
| 远程跟踪分支 `origin/main` | 只在 fetch 时更新，是判断差异的基准 |
| `git fetch origin pull/12/head:pr-12` | 直接拉取 PR 分支到本地 |

---

## 9. 暂存、标签与多工作区

```bash
git stash push -m "wip: 调试中"    # 收入临时栈
git stash list
git stash pop                     # 恢复并删除该条
git stash apply --index           # 恢复并保留原暂存状态
git stash drop / git stash clear

git tag                           # 列表
git tag -a v1.0.0 -m "首个正式版"  # 附注标签（推荐）
git tag -d v1.0.0                 # 删本地
git push origin --delete v1.0.0   # 删远程

git worktree add ../hotfix main   # 同一仓库多目录并行，无需 stash 切分支
git worktree list
git worktree remove ../hotfix
```

标签选择：发布版本用附注标签（可签名 `-s`），临时标记用轻量标签。

---

## 10. 检索与排错

| 目的 | 命令 |
| --- | --- |
| 图形化历史 | `git log --oneline --graph --decorate --all` |
| 按作者/时间过滤 | `git log --author="Name" --since="2026-11-01"` |
| 按内容检索提交 | `git log -S"functionName" --oneline`（pickaxe） |
| 看某次提交详情 | `git show <sha>` / `git show <sha>:path/to/file` |
| 两个版本的差异 | `git diff main..feature --stat` |
| 逐行追责 | `git blame -L 10,20 <file>` |
| 谁改动了某函数 | `git log -L :funcName:file` |
| 二分定位坏提交 | `git bisect start` → `git bisect bad` → `git bisect good <sha>` → `git bisect reset` |
| 自动化二分 | `git bisect run ./test.sh` |
| 统计贡献 | `git shortlog -sn --all` |
| 仓库完整性 | `git fsck --full` |
| 引用变更全记录 | `git reflog show --all` |

---

## 11. 忽略规则与文件属性

`.gitignore` 语法要点：

| 写法 | 含义 |
| --- | --- |
| `*.log` | 任意目录下匹配 |
| `/build/` | 仅仓库根目录 |
| `!important.log` | 反向排除，需在忽略之后声明 |
| `**/temp` | 任意层级 |

已跟踪文件不受 `.gitignore` 约束，需先 `git rm --cached <file>`。

`.gitattributes` 用途：

```
* text=auto eol=lf
*.png binary
*.psd filter=lfs diff=lfs merge=lfs -text
```

- `text=auto` 统一换行处理，解决跨平台 CRLF 噪音。
- `linguist-vendored` 可让 GitHub 统计时排除第三方代码。
- 大文件走 Git LFS：`git lfs install` → `git lfs track "*.mp4"` → 提交 `.gitattributes`。

---

## 12. gh 认证与全局设置

```bash
gh auth login                 # 交互式：GitHub.com → HTTPS/SSH → 浏览器授权
gh auth login --web --scopes "repo,workflow"
gh auth status                # 查看当前账号、token 权限范围
gh auth setup-git             # 把 gh 注册为 git 的凭据助手
gh auth switch                # 多账号切换
gh auth logout

gh config set editor "code --wait"
gh config set git_protocol ssh
```

无交互场景（CI）：设置环境变量 `GH_TOKEN` 或 `GITHUB_TOKEN`，`gh` 自动读取，无需 `gh auth login`。

---

## 13. gh 仓库操作

| 动作 | 命令 |
| --- | --- |
| 把本地仓库发布到 GitHub | `gh repo create <name> --private --source=. --remote=origin --push` |
| 新建空远程仓库 | `gh repo create <name> --public --add-readme` |
| 克隆 | `gh repo clone owner/repo` |
| 打开网页 | `gh repo view --web` |
| 查看信息 | `gh repo view owner/repo` |
| Fork 并克隆 | `gh repo fork owner/repo --clone` |
| 同步 Fork 与上游 | `gh repo sync owner/repo -b main` |
| 归档/删除 | `gh repo archive owner/repo` / `gh repo delete owner/repo --yes` |

---

## 14. PR 全流程

```bash
git switch -c feature/login
# 编码、提交
git push -u origin feature/login

gh pr create --base main --title "feat: 登录页" --body "变更说明"   # 交互式
gh pr create --fill --draft                                        # 用提交信息填充、草稿
gh pr list --state open --search "author:@me"
gh pr view 12 --web
gh pr diff 12
gh pr checkout 12                       # 本地检出任一 PR 分支评审
gh pr checks 12 --watch                 # 观察 CI 检查
gh pr review 12 --approve               # 或 --comment / --request-changes -b "意见"
gh pr merge 12 --squash --delete-branch # 合并方式：--merge / --rebase / --squash
gh pr merge 12 --auto --squash          # 检查通过后自动合并
gh pr close 12 / gh pr reopen 12
```

| PR 合并方式 | 结果历史 |
| --- | --- |
| `--merge` | 生成 merge 提交，保留分支拓扑 |
| `--squash` | 压成单提交，历史最干净，主流团队默认 |
| `--rebase` | 逐提交重放到主干，线性无 merge 提交 |

PR 评审约定：一个 PR 解决一件事；描述中写清动机、方案、影响面、回滚方式；关联 Issue 用 `Closes #12` 自动关闭。

---

## 15. Issue、Release 与 Actions

```bash
gh issue create --title "登录超时" --body "复现步骤" --label bug --assignee @me
gh issue list --state open --label bug
gh issue view 34
gh issue comment 34 --body "已定位"
gh issue close 34 --reason "not planned"
gh issue develop 34 --checkout          # 依据 Issue 建关联分支并切换

gh release create v1.0.0 --generate-notes --target main
gh release create v1.0.0 ./dist/app.zip#资产说明
gh release list
gh release download v1.0.0
gh release delete v1.0.0 --yes

gh workflow list
gh run list --workflow=ci.yml --limit 5
gh run view <run-id> --log-failed
gh run watch <run-id>
gh run rerun <run-id> --failed
gh workflow run deploy.yml -f env=prod
```

---

## 16. gh api 与扩展

```bash
gh api /repos/{owner}/{repo}                       # 占位符自动填充当前仓库
gh api /repos/{owner}/{repo}/pulls/12 --jq '.state'
gh api -X PATCH /repos/{owner}/{repo} -f description="新简介"
gh api --paginate /repos/{owner}/{repo}/issues
gh api graphql -f query='{viewer{login}}'

gh alias set prc 'pr create --fill'
gh alias list
gh extension list
gh extension install owner/gh-extension-name
```

`gh api` 是能力兜底：CLI 未封装的接口均可通过它调用，`-f` 传字符串字段、`-F` 传强类型字段、`--input` 传 JSON 文件。

---

## 17. 三种典型工作流

### 17.1 个人单线

```
init → add → commit → repo create --push → 后续 push/pull
```

主干即工作区，提交即发布，无评审环节。

### 17.2 团队 PR 流（推荐）

```
main 保护 → 从 main 切 feature 分支 → 小步提交 → push → gh pr create
→ CI 通过 → 评审 → squash merge → 删除分支 → 拉取最新 main
```

规则：`main` 只接受 PR 合入；合并后立即本地同步 `git switch main && git pull --rebase`。

### 17.3 紧急修复

```
git switch -c hotfix/xxx main → 修复 → 提交 → PR → 快速合并打标签
gh release create v1.0.1 --generate-notes
```

若生产版本与 `main` 不一致，从对应 tag 切分支：`git switch -c hotfix v1.0.0`。

---

## 18. 高频错误对照表

| 现象 | 原因 | 处置 |
| --- | --- | --- |
| `rejected (fetch first)` | 远端有新提交 | `git pull --rebase` 后再 push |
| `fatal: refusing to merge unrelated histories` | 两套独立历史拼接 | `git pull --allow-unrelated-histories` |
| `detached HEAD` 提交丢失风险 | 直接在 commit 上提交 | `git switch -c new-branch` 固化 |
| `push` 后提交未出现在 GitHub | 分支名拼错 / 推到错误远程 | `git branch -vv` 核对上游 |
| rebase 冲突反复出现 | 未开启 `rerere`，或分支长期不更新 | 缩小 PR 粒度，定期变基 |
| 中文文件名显示为八进制 | `core.quotepath` 未关闭 | `git config --global core.quotepath false` |
| 换行符导致整文件 diff | 跨平台 CRLF/LF 混用 | 统一 `.gitattributes: * text=auto eol=lf` |
| `.gitignore` 不生效 | 文件已被跟踪 | `git rm --cached <file>` |
| `gh: command not found` | 未安装或 PATH 未刷新 | 重装 CLI 并重开终端 |
| `gh` 提示权限不足 | token 缺 scope | `gh auth login --scopes repo,workflow` |
| 误提交密钥 | 已进入历史 | 立即作废密钥 → `git filter-repo` 重写历史 → 全员重新克隆 |

---

## 19. 安全与规范底线

- 凭据永远不进仓库：`*.env`、`id_rsa`、云密钥文件列入 `.gitignore`；密钥泄露以"作废重置"为第一动作，历史清洗为第二动作。
- 强推只允许在个人分支使用 `--force-with-lease`，`main` 等保护分支直接禁用。
- 保护分支要求：必须 PR、必须通过 CI、必须至少一人评审、禁止直推。
- 提交信息不写敏感信息、内部地址、个人信息。
- 大文件、二进制资产用 LFS 或 Release 附件，避免仓库体积膨胀导致克隆不可用。
- `reset --hard`、`clean -fd`、`push --force`、`repo delete` 属不可逆或高影响命令，执行前先 `status`、`log`、干跑确认。

---

## 20. 连接已有远端仓库

场景：本地已 `git init` 并提交，GitHub 上已有同名仓库，需要把两端接起来。

```bash
gh repo list --limit 30                                  # 确认远端仓库名、可见性
gh repo view owner/repo --json name,isEmpty,defaultBranchRef
git remote add origin git@github.com:owner/repo.git
git remote -v
git push -u origin main
```

### 20.1 三种起始状态的处理分支

| 远端状态 | 本地状态 | 处理 |
| --- | --- | --- |
| 空仓库（`isEmpty: true`） | 有提交 | `git push -u origin main`，直接建立上游 |
| 有提交，与本地无共同祖先 | 有提交 | `git pull --allow-unrelated-histories` → 解决冲突 → 提交 → `push` |
| 有提交 | 空（无提交） | `git fetch origin` → `git switch -c main origin/main`，以远端为起点 |

### 20.2 哈希算法不兼容

报错：

```
fatal: the receiving end does not support this repository's hash algorithm
```

原因：Git 有 SHA-1 与 SHA-256 两种对象格式，对象 ID 长度与算法不同，**同一仓库的两端格式必须一致**。`git init` 默认 SHA-1，GitHub 建仓时若选了 SHA-256，两端就协商失败。

诊断：

```bash
git rev-parse --show-object-format                 # 本地存储格式，返回 sha1 或 sha256
$env:GIT_TRACE_PACKET="1"; git push -u origin main  # 抓握手报文，看远端通告的 object-format
```

报文中的关键行（`push<` 为远端返回）：

```
capabilities^{}\0... object-format=sha256 ...
```

处置一：提交少，按远端格式重建本地（最省事，本仓库即用此法）

```powershell
Move-Item .git ..\.git-backup                       # 保留旧对象库，可回退
git init -b main --object-format=sha256
git add -A
git commit -m "init"
git remote add origin git@github.com:owner/repo.git
git push -u origin main
```

处置二：提交多，做格式转换而非重建

```bash
git fast-export --all | (cd ../new-repo && git fast-import)
```

代价：所有提交 ID 全部改变，等价于重写历史；已克隆该仓库的协作者需重新克隆。

### 20.3 常用校验命令

```bash
git status -sb                      # ## main...origin/main 表示上游已建立
git log --oneline --decorate -3     # 提交旁出现 origin/main 即已同步
git rev-parse HEAD                  # 与远端比对：gh api /repos/owner/repo/commits/main --jq .sha
gh api /repos/owner/repo/contents   # 确认远端文件已落地
```

- 提交 ID 长度为 40 位十六进制 = SHA-1；64 位 = SHA-256，可作为格式的间接判据。