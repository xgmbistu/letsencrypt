---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .codebuddy/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, Dockerfile]
symbols: [find_repo, sync_task_store, refresh_codex, git_branch, route]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md]
---

# 上下游集成与调用拓扑总览

本仓没有 HTTP/RPC 服务端点，集成面由三类边界构成：入向是 IDE/CLI Hook 事件与人工 CLI 命令；出向是本地文件账本、Git CLI、Codex 运行时状态与 letsencrypt 上游仓库。全部外部服务端实现均不在本仓内，严禁推测远端内部逻辑。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        Hook["IDE / CLI Hook 事件"]
        CLI["人工 CLI 命令"]
        DockerRun["docker run 容器使用者"]
    end
    subgraph internal ["本仓编排与业务封装层"]
        Router["SOP 路由 (sop_context.py)"]
        Collectors["四客户端采集器 (hooks/)"]
        Common["采集底座 (_token_common.py)"]
        Report["报告 CLI (token_report.py)"]
    end
    subgraph outbound ["外部下游系统"]
        Ledger["token.json 账本"]
        Claim["归属账本"]
        Git["Git CLI (外部黑盒)"]
        Codex["Codex 运行时状态"]
        Upstream["letsencrypt 上游仓库"]
    end
    Hook --> Router
    Hook --> Collectors
    CLI --> Router
    CLI --> Report
    DockerRun --> Upstream
    Collectors --> Common
    Common --> Ledger
    Common --> Claim
    Router --> Git
    Report --> Ledger
    Report --> Codex
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方（符号 + `路径:行号`） | 调用的仓内下游模块 | 调用的外部下游封装 | 组件架构页 |
|---|---|---|---|---|---|
| SOP 路由 | `.wally/scripts/sop_context.py:87-173` | Hook `UserPromptSubmit` / `PreToolUse`（`.codex/hooks.json:16,82`） | 绑定 Core 规则 | Git CLI（`:90`） | [`wally-sop-cli.md`](../architecture/wally-sop-cli.md) |
| 任务创建 | `.wally/scripts/create_task.py:69-161` | 人工 CLI `main()`（`:164`） | `sop_context.py` 的 `method_configured` 镜像 | `.wally/config.json`、`.wally/install-state.json` | [`wally-sop-cli.md`](../architecture/wally-sop-cli.md) |
| CodeBuddy 采集器 | `.codebuddy/hooks/stop_token_collect.py:373-422` | Hook `Stop`（`.codebuddy/settings.json:8`） | 共享采集底座 | IDE `index.json` / CLI `.jsonl`、账本 | [`token-collector-hooks.md`](../architecture/token-collector-hooks.md) |
| Claude 采集器 | `.claude/hooks/claude_token_collect.py:166-194` | Hook `Stop`（`.claude/settings.json:8`） | 共享采集底座 | Claude JSONL transcript、账本 | [`token-collector-hooks.md`](../architecture/token-collector-hooks.md) |
| Cursor 采集器 | `.cursor/hooks/cursor_token_collect.py:200-241` | Hook 三事件（`.cursor/hooks.json:6,17,24`） | 共享采集底座 | 累计 token payload、暂存文件、账本 | [`token-collector-hooks.md`](../architecture/token-collector-hooks.md) |
| Codex 采集器 | `.codex/hooks/codex_token_collect.py:520-571` | Hook 六事件（`.codex/hooks.json:8,28,39,50,61,72`） | 共享采集底座 | Codex SQLite + rollout JSONL、账本 | [`codex-runtime.md`](downstream/codex-runtime.md) |
| 共享采集底座 | `.codebuddy/hooks/_token_common.py:639-666` | 四采集器（各文件 import 段） | — | `token.json`、claim ledger、`flock` | [`token-ledger.md`](downstream/token-ledger.md) |
| 报告 CLI | `.codebuddy/scripts/token_report.py:430-484` | 06 Review 人工执行 | Codex 采集器（子进程） | `00-overview.md`、账本 | [`token-report-cli.md`](../architecture/token-report-cli.md) |
| 容器镜像 | `Dockerfile:1-15` | `docker build` / `docker run` | — | letsencrypt 上游 Git 仓库 | [`wf-docker-image.md`](../business/wf-docker-image.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

> 强制区分传输底座与业务封装层：本仓「传输底座」是 `_token_common.py` 的 `merge_store()` / `write_json()` / `file_lock()`（`.codebuddy/hooks/_token_common.py:396-449,466-541`），「业务封装层」是四个采集器各自的会话扫描与字段组装函数（`.codebuddy/hooks/stop_token_collect.py:236-370` 等）。严禁只登记底座而漏掉组装层。

| 下游系统名 | 承担业务职责 | 协议与成功码判定 | 底层传输基类（`路径:行号`） | 本仓业务封装文件（组装参数层） | 封装方法数 | 超时 / 重试配置 | 出向字典契约专页 |
|---|---|---|---|---|---|---|---|
| `token.json` 账本 | 用量请求明细持久化 | 文件 JSON；`merge_store()` 返回三元组即成功，`LockTimeout` 则跳写 | `merge_store()`（`.codebuddy/hooks/_token_common.py:466-541`） | `sync_task_store()`（`:639-666`）、`normalize_usage()`（`:294-360`） | 11 | `LOCK_WAIT_SEC=0.4`（`:84`），超时下个事件重试 | [`token-ledger.md`](downstream/token-ledger.md) |
| claim ledger | 跨任务归属判定 | 文件 JSON；`record_claims()` 无异常即成功 | `write_json()`（`.codebuddy/hooks/_token_common.py:444-449`） | `foreign_ids()`（`:613-636`）、`record_claims()`（`:571-602`） | 4 | 同锁内串行，上限 5000 条（`:69`） | [`token-ledger.md`](downstream/token-ledger.md) |
| Git CLI | 分支识别与仓库根探测 | 子进程 stdout 非空即成功 | `subprocess.check_output`（`.codebuddy/hooks/_token_common.py:237-255`） | `git_branch()` 四份实现 | 4 | `GIT_TIMEOUT_SEC=1.0`（`:83`）；报告版 `timeout=3`（`.codebuddy/scripts/token_report.py:72`） | [`git-cli.md`](downstream/git-cli.md) |
| Codex 运行时 | rollout 用量与 guardian 发现 | 仅 `token_usage_record` 计费；身份/行数校验通过才落账 | `sync_task_store()`（`require_write=True`） | `scan_transcript()` / `synchronize()` / `discover_guardians()`（`.codex/hooks/codex_token_collect.py:154-517`） | 9 | 2.5s 进程截止；SQLite `timeout=0.05`（`:349`） | [`codex-runtime.md`](downstream/codex-runtime.md) |
| letsencrypt 上游 | ACME 客户端源码获取 | `git clone` 退出码 0 | Dockerfile `RUN`（`Dockerfile:10`） | `ENTRYPOINT` 调用 letsencrypt-auto（`:11,15`） | 2 | 构建期执行一次，无重试 | [`git-cli.md`](downstream/git-cli.md) |

字段级入向→出向映射见 [参数组装与字段映射矩阵](topology-and-mapping.md)，外部不可见范围见 [认知边界声明](../operations/boundary.md)。

## 4. 维护与核验提示

- 本页下游注册表以「每外部目标独立成篇」为硬规则；新增下游系统须创建 `integrations/downstream/<target>.md` 并展开真实字典键，禁止只登记共享底座。
- 仓内组件双向表的每一行必须给出 `路径:行号` 证据；调用关系变动后先更新 [模块依赖矩阵](../architecture/module-dep-matrix.md) 再回写本页。
- 网关式「传输底座 vs 业务封装」边界不可混淆：底座为 `.codebuddy/hooks/_token_common.py:466-541`，封装层为四采集器的会话扫描函数；详见 [字段映射矩阵](topology-and-mapping.md)。
