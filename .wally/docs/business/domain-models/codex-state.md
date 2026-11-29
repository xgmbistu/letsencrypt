---
kind: domain-model
scope: codex-state
status: draft
origin: generated
source_paths: [.codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, .codebuddy/hooks/_token_common.py]
symbols: [load_state, register_thread, synchronize, ledger_digest, refresh_task]
upstream: [business/domain-models/index.md, business/wf-token-collection.md]
downstream: [integrations/downstream/codex-runtime.md]
---

# 领域实体：`CodexState`（Codex 运行时会话状态）

`CodexState` 是仓库外的会话状态文件，记录 Codex 主线程与子代理的线程绑定、rollout 读取游标、guardian 发现进度与延迟记录。它与任务账本通过 `bindings[*].task` 关联，但生命周期独立于仓库——分支切换隐藏任务目录时，状态仍保留绑定并延迟记录，待任务重新可见后续传。

## 1. 实体与存储关系图

```mermaid
erDiagram
    CODEX_STATE ||--o{ BINDING : "bindings"
    CODEX_STATE ||--o{ THREAD : "threads"
    THREAD ||--o| CURSOR : "cursor"
    BINDING ||--o| SOP_TASK : "task 路径"
    BINDING ||--o| TOKEN_LEDGER : "sync_task_store"
    CODEX_STATE ||--o| DEFERRED_RECORD : "deferred_records"
    CODEX_STATE {
        int version
        string session_id PK
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `version` | `int` | 必填 / `1` | 新建状态常量 | `.codex/hooks/codex_token_collect.py:543-544` |
| `session_id` | `str` | 必填 | `load_state()` 校验非空，否则抛 `ValueError("invalid Codex runtime state")` | `:63-67` |
| `bindings` | `dict[str,dict]` | 必填 / `{}` | 仅主线程可建立；`root_turn_id → {repo,task,branch}` | `:555-556`、`:62-65` |
| `threads` | `dict[str,dict]` | 必填 / `{}` | `thread_id → entry` | `:64-65` |
| `threads[*].path` | `str` | 可选 | 仅当 `read_meta().id == thread_id` 且 session 匹配才写入 | `:282-286` |
| `threads[*].parent_thread_id` | `str` | 可选 | 子代理身份来源 | `:121,564-566` |
| `threads[*].agent_type` | `str` | 可选 | `"guardian"` 时触发特殊校验 | `:123,457-459` |
| `threads[*].cursor.offset` | `int` | 可选 / `0` | 读到完整行后的字节偏移 | `:188` |
| `threads[*].cursor.anchor` | `str` | 可选 | 偏移前 128 字节 sha256，检测替换/截断重写 | `:168-171,255-256` |
| `threads[*].cursor.file_id` | `list[int]` | 可选 | `[st_dev, st_ino]`，设备/inode 变化即复位游标 | `:162-164` |
| `threads[*].cursor.contexts` | `dict` | 可选 | `turn → {model, root_turn_id, prompt}` | `:204-227` |
| `threads[*].cursor.seen_turns` | `dict` | 可选 | `root_turn → True`，用于回合去重 | `:239` |
| `threads[*].scan_status` | `str` | 可选 | `ok` / `partial` / `missing` / `unsupported` / `pending` | `:472-474,503-505` |
| `ledger_snapshots` | `dict[str,str]` | 可选 | `task → ledger_digest()`；变化则清游标重放 | `:435-443` |
| `deferred_records` | `dict[str,dict]` | 可选 / `{}` | 任务目录被 checkout 隐藏时暂存，与游标同一次原子写 | `:478-485,516` |
| `guardian_discovery_positions` | `dict` | 可选 | SQLite 索引游标，按 `id > ?` 续扫 | `:332,352-354` |
| `guardian_discovery_issues` | `dict` | 可选 | 待续传的诊断问题 | `:333` |
| `codex_homes` | `list[str]` | 可选 | 从已知 thread path 反推或取 `CODEX_HOME` | `:289-301` |
| `collection.codex.sessions` | `dict` | 写账本时必填 | `{status, as_of, sources, guardian_discovery}` | `:506-511` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方 | 读取消费方 | 并发与原子性机制 |
|---|---|---|---|---|
| 会话状态 | `~/.wally/wally-init/codex/<sha256(session_id)>.json`（可由 `WALLY_CODEX_STATE_DIR` 覆盖，`:40-43`） | `process_hook()`（`:569-571`） | `refresh_task()`（`:580-587`） | `file_lock("codex-state:"+path)`（`:542`） |
| rollout 日志 | `<CODEX_HOME>/sessions/**/*<thread_id>.jsonl` | Codex 宿主（外部黑盒） | `scan_transcript()`（`:154-257`） | 只读；游标增量 + 身份校验 |
| 线程索引 | `<CODEX_HOME>/state_*.sqlite` | Codex 宿主（外部黑盒） | `discover_guardians()`（`:322-387`） | `mode=ro` + `query_only=ON` + `timeout=0.05` |
| 任务账本 | `<task>/token.json` | `sync_task_store(require_write=True)`（`:509-511`） | `token_report.load_requests()` | `flock` + `os.replace` |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 修改游标结构：`scan_transcript()` 的 `offset` / `anchor` / `file_id` / `contexts` / `seen_turns`（`:172-173,255-256`）与 `synchronize()` 的 `ledger_snapshots` 复位（`:435-443`）联动；改错会漏采或重复采。
- 修改绑定规则：`valid_binding()`（`:390-398`）与「仅主线程绑定」（`:553-556`）共同防止子代理误绑任务；任一放松会造成跨任务污染。
- 修改健康状态：`synchronize()` 写入的 `collection.codex.sessions`（`:506-511`）必须与 `token_report.render_health()` 的状态标签映射（`.codebuddy/scripts/token_report.py:380-392`）同步。
- 提交纪律：状态文件全部位于仓库外，禁止提交；`refresh_task()` 失败必须如实报「回填未完成」（`:588-589`）。

完整下游契约见 [Codex 运行时契约](../../integrations/downstream/codex-runtime.md)，采集流程见 [WF-03](../wf-token-collection.md)。
