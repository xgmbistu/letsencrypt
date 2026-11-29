---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [.wally/install-state.json, .wally/scripts/create_task.py, .codebuddy/hooks/_token_common.py, .codex/hooks/codex_token_collect.py, .wally/config.json]
symbols: [create, sync_task_store, load_state, execution_config]
upstream: [business/index.md]
downstream: [architecture/index.md]
---

# 核心领域与数据模型总览

本仓没有数据库，所有状态以 JSON 文件与任务目录形式存在。五个核心实体分别是：安装基线 `InstallState`、任务快照 `SopTask`、用量账本 `TokenLedger`、归属账本 `ClaimLedger` 与 Codex 运行时状态 `CodexState`。读写归属清晰——采集器只写账本与状态，报告只读账本并写 overview，SOP CLI 只读基线并写任务目录。

## 1. 实体与存储关系图

```mermaid
erDiagram
    INSTALL_STATE ||--o{ SOP_TASK : "revision 绑定"
    SOP_TASK ||--o| TOKEN_LEDGER : "token.json"
    SOP_TASK ||--o| EXECUTION_JSON : "execution.json"
    TOKEN_LEDGER ||--o{ REQUEST : "requests[]"
    TOKEN_LEDGER ||--o| COLLECTION_HEALTH : "collection"
    REQUEST ||--o| CLAIM_LEDGER : "request_id 归属"
    SOP_TASK ||--o| CODEX_STATE : "bindings.task"
```

## 2. 精确字段字典总览（Exact Schema Dictionary）

| 实体 | 权威存储位置 | 核心身份键 | 主要字段来源 | 权威定义位置（`路径:行号`） |
|---|---|---|---|---|
| `InstallState` | `.wally/install-state.json` | `revision` | `schema` / `sop_version` / `revision` / `steps` / `language` / `managed_files` | `.wally/install-state.json:1-56` |
| `SopTask` | `.wally/plans/<name>/` | 目录名 `YYYY-MM-DD_title` | `00-overview.md` 的 Branch / SOP Rules / Current phase / 时间日志 | `.wally/scripts/create_task.py:95-159` |
| `TokenLedger` | `.wally/plans/<task>/token.json` | `requests[].request_id` | `version` / `updated_at` / `requests` / `collection` | `.codebuddy/hooks/_token_common.py:452-463,527-536` |
| `ClaimLedger` | `~/.wally/wally-init/token_claims.json` | `claims[request_id]` | `version` / `updated_at` / `claims` | `.codebuddy/hooks/_token_common.py:551-568` |
| `CodexState` | `~/.wally/wally-init/codex/<sha256>.json` | `session_id` | `bindings` / `threads` / `ledger_snapshots` / `deferred_records` | `.codex/hooks/codex_token_collect.py:60-67,543-544` |
| `ExecutionConfig` | `.wally/plans/<task>/execution.json` | `phase`（deploy / it） | `command` / `guide` / `verify` / `rollback` / `readiness` / `gaps` | `.wally/scripts/create_task.py:26-53,114-115` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名或路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| JSON 安装基线 | `.wally/install-state.json` | wally-init（安装期一次性） | `.wally/scripts/create_task.py:83`、`sop_context.py` 间接 | 只读；哈希存于 `managed_files`（`:27-52`） |
| 任务目录 | `.wally/plans/<name>/` | `create()`（`.wally/scripts/create_task.py:148-159`） | `route()`（`.wally/scripts/sop_context.py:98-104`） | `staged.rename()` 原子暴露 |
| 任务 overview | `<task>/00-overview.md` | `patch_overview()`（`.codebuddy/scripts/token_report.py:417-427`） | `route()`（`:101-104`）、`find_overview()`（`:91-106`） | 唯一标记块正则替换，`count!=1` 即拒 |
| token 账本 | `<task>/token.json` | `merge_store()`（`.codebuddy/hooks/_token_common.py:466-541`） | `load_requests()`（`.codebuddy/scripts/token_report.py:109-121`） | `flock` + `os.replace` 原子写 |
| 归属账本 | `~/.wally/wally-init/token_claims.json` | `record_claims()`（`:571-602`） | `foreign_ids()`（`:613-636`） | 同锁内写入，FIFO 裁剪 5000 条 |
| Codex 会话状态 | `<state_dir>/<sha256>.json` | `process_hook()`（`.codex/hooks/codex_token_collect.py:569-571`） | `refresh_task()`（`:574-589`） | `file_lock("codex-state:")` 串行化 |
| 执行配置 | `<task>/execution.json` | `create()`（`.wally/scripts/create_task.py:114-115`） | `checkpoint_issue()`（`.wally/scripts/sop_context.py:276`） | 任务创建时快照写入，之后只读 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增/重命名字段时必须同步：`InstallState` 读取（`.wally/scripts/create_task.py:83-90`）→ 任务模板（`.wally/versions/.../plans-template/`）→ `execution_config()` 校验（`:39-52`）→ 账本结构（`.codebuddy/hooks/_token_common.py:22-45`）→ 报告解包（`.codebuddy/scripts/token_report.py:170-182,278-365`）→ 对应单测 Fixture。
- 所有账本类文件均为运行期数据，禁止提交；`.gitignore:3-7` 已排除 `.wally/local/` 与 `token.json`。
- 子实体专页：[SOP 任务](sop-task.md) · [Token 账本](token-store.md) · [Codex 状态](codex-state.md) · [安装基线](install-state.md)。

实体关系与组件职责见 [组件架构总表](../../architecture/index.md)，端到端流程见 [业务能力总表](../index.md)。
