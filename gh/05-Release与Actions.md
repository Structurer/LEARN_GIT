# gh 05 · Release 与 Actions

## 1. Release

Release 以 Git 标签为锚点，附加说明文本与可下载资产。

```bash
gh release create v1.0.0
gh release create v1.0.0 --generate-notes            # 按 PR 自动生成变更说明
gh release create v1.0.0 --title "首个正式版" --notes "修复若干问题"
gh release create v1.0.0 --notes-file CHANGELOG.md
gh release create v1.0.0 --draft                     # 草稿，不公开
gh release create v1.0.0 --prerelease                # 预发布标记
gh release create v1.0.0 --target main               # 指定标签所在提交
gh release create v1.0.0 --latest=false              # 不设为最新版本
```

带资产：

```bash
gh release create v1.0.0 ./dist/app.zip ./dist/app.tar.gz#校验包
gh release upload v1.0.0 ./dist/extra.zip --clobber
```

`文件路径#显示名` 可为资产起别名；`--clobber` 覆盖同名资产。

| 参数 | 作用 |
| --- | --- |
| `--generate-notes` | 依据合并的 PR 自动生成分类说明 |
| `--notes` / `--notes-file` | 手写说明 |
| `--draft` | 草稿状态，可先上传资产再发布 |
| `--prerelease` | 标记为预发布 |
| `--target` | 标签指向的分支或提交 |
| `--latest` | 是否标记为 Latest Release |
| `--verify-tag` | 标签不存在时报错而非自动创建 |

## 2. Release 管理

```bash
gh release list
gh release list --limit 10
gh release view v1.0.0
gh release view v1.0.0 --json tagName,assets --jq '.assets[].name'
gh release download v1.0.0                       # 下载全部资产
gh release download v1.0.0 --pattern "*.zip"     # 按模式筛选
gh release download --archive zip                # 下载源码压缩包
gh release edit v1.0.0 --notes "补充说明" --draft=false
gh release delete v1.0.0                         # 仅删 Release，保留标签
gh release delete v1.0.0 --cleanup-tag           # 同时删除标签
gh release verify v1.0.0                         # 校验发布证明（attestation）
```

## 3. 版本发布流程

```mermaid
flowchart LR
    A["主干提交稳定"] --> B["git tag -a v1.0.0"]
    B --> C["git push origin v1.0.0"]
    C --> D["gh release create v1.0.0 --generate-notes"]
    D --> E["上传构建产物"]
    E --> F["设为 Latest 或 Draft 待发布"]
```

| 步骤 | 命令 |
| --- | --- |
| 打附注标签 | `git tag -a v1.0.0 -m "首个正式版"` |
| 推送标签 | `git push origin v1.0.0` |
| 创建 Release | `gh release create v1.0.0 --generate-notes` |
| 上传产物 | `gh release upload v1.0.0 ./dist/*.zip` |
| 核对 | `gh release view v1.0.0` |

## 4. Actions：工作流

```bash
gh workflow list
gh workflow list --all                # 含已禁用的
gh workflow view ci.yml
gh workflow view ci.yml --web
gh workflow run ci.yml                     # 手动触发（需 workflow_dispatch）
gh workflow run ci.yml --ref feature/x
gh workflow run ci.yml -f env=prod -f dry_run=false
gh workflow enable ci.yml
gh workflow disable ci.yml
```

`-f` 传 `workflow_dispatch` 定义的输入项，也可用 `--raw-field` 或 `--json` 传复杂值。

## 5. Actions：运行记录

```bash
gh run list
gh run list --workflow=ci.yml --limit 5
gh run list --branch main --status failure
gh run list --json databaseId,status,conclusion,headBranch --jq '.[] | "\(.databaseId) \(.status) \(.conclusion)"'
gh run view <run-id>
gh run view <run-id> --log              # 全部日志
gh run view <run-id> --log-failed       # 仅失败步骤日志
gh run view <run-id> --job <job-id>
gh run watch <run-id>                   # 实时跟踪，等价 --exit-status + 轮询
gh run watch <run-id> --exit-status     # 失败时以非零码退出，便于脚本判断
gh run rerun <run-id>                   # 全部重跑
gh run rerun <run-id> --failed          # 只重跑失败作业
gh run cancel <run-id>
gh run download <run-id>                # 下载全部构件
gh run download <run-id> -n artifact名 -D ./out
```

状态取值：`queued`、`in_progress`、`completed`；结论取值：`success`、`failure`、`cancelled`、`skipped`、`timed_out`。

## 6. 密钥与变量

```bash
gh secret set API_KEY -b "value"                 # 仓库级 secret
gh secret set API_KEY < key.txt
gh secret set API_KEY --env production           # 环境级
gh secret set API_KEY --org my-org --repos a,b   # 组织级并限定仓库
gh secret list
gh secret delete API_KEY

gh variable set REGION -b "cn-east"
gh variable list
gh variable delete REGION
```

| 类型 | 加密 | 适用 |
| --- | --- | --- |
| Secret | 是，写入后不可回读 | token、密码、私钥 |
| Variable | 否，明文可读 | 环境名、开关、非敏感配置 |

## 7. 缓存

```bash
gh cache list
gh cache list --key npm- --limit 20
gh cache delete <cache-id>
gh cache delete --all
```

缓存占用计入仓库配额，合并后自动清理部分缓存，但长期未命中的缓存需手动处理。

## 8. 权限与安全

| 项 | 规则 |
| --- | --- |
| `GITHUB_TOKEN` | 工作流内置，权限由 `permissions:` 字段控制 |
| Secret 读取 | 只能在 Actions 运行时读取，本地 `gh secret list` 仅显示名称 |
| 日志泄露 | 打印 Secret 会被平台自动打码，但拼接后的值可能漏过 |
| 输入注入 | PR 标题等外部输入直接拼接进 `run:` 存在命令注入风险 |
| `pull_request_target` | 高危触发器，配合外部代码检出会导致密钥外泄 |

## 9. 常用排障命令

```bash
gh run view <id> --log-failed            # 定位失败步骤
gh run rerun <id> --failed               # 重跑失败作业
gh workflow list                         # 确认工作流是否被禁用
gh api /repos/{owner}/{repo}/actions/runs --jq '.workflow_runs[0].conclusion'
gh api /repos/{owner}/{repo}/actions/permissions
```