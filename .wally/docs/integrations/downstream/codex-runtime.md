---
kind: downstream-contract
scope: codex-runtime
status: draft
origin: generated
source_paths: [.codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, .codebuddy/hooks/_token_common.py, .codex/hooks.json]
symbols: [state_dir, load_state, identity, normalize_codex_usage, scan_transcript, discover_guardians, synchronize, refresh_task]
upstream: [integrations/index.md, architecture/token-collector-hooks.md]
downstream: []
---

# 下游出向接口契约：`codex` 运行时状态

Codex 采集器是本仓唯一跨「会话状态文件 + rollout 日志 + SQLite 线程索引 + 任务账本」四方协同的组件。运行期索引与游标全部存放在仓库外 `~/.wally/wally-init/codex/`，仓库内只保留 `token.json` 账本；服务端 SQLite 目录格式与 rollout 写入机制属于外部黑盒，本仓只读且严格校验身份。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `.codex/hooks/codex_token_collect.py:1-614` | `:1-7` 模块契约 |
| 底层传输基类 | `sync_task_store(..., require_write=True)` + `file_lock("codex-state:"+path)` + `write_json()` | `.codex/hooks/codex_token_collect.py:509-511,542`、`.codebuddy/hooks/_token_common.py:444-449` |
| 状态目录 | `WALLY_CODEX_STATE_DIR` 环境变量覆盖，默认 `~/.wally/wally-init/codex` | `.codex/hooks/codex_token_collect.py:40-43` |
| 会话状态文件 | `<state_dir>/<sha256(session_id)>.json` | `:46-48` |
| 搜索根 | `CODEX_HOME` 环境变量或 `~/.codex`，只读 `sessions/` 与 `archived_sessions/` | `:289-301` |
| 成功判定条件 | 仅 `token_usage_record` 计费；`token_count` 标 `legacy=True` 不计入；身份/计数校验失败即跳行 | `:212-213,228-251`、`:128-151` |
| 计费口径 | `token_usage_record` 是逐响应计数；`token_count` 是累计诊断，严禁相加 | `:4-6` |

---

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `process_hook()` | Hook 六事件（`.codex/hooks.json:8,28,39,50,61,72`） | [`wf-token-collection.md`](../../business/wf-token-collection.md) | `.codex/hooks/codex_token_collect.py:520-571` |
| `synchronize()` | `process_hook()` | 同上 | `:570` |
| `refresh_task()` | `token_report.refresh_codex()` 子进程 | [`wf-token-report.md`](../../business/wf-token-report.md) | `.codebuddy/scripts/token_report.py:402-414` → `.codex/hooks/codex_token_collect.py:574-589` |
| `discover_guardians()` | `synchronize()` 内部 | 本契约 | `:444` |
| `scan_transcript()` | `synchronize()` 内部 | 本契约 | `:466` |
| `sync_task_store()` | `synchronize()`（`require_write=True`） | 账本写入 | `:509-511` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `state_dir() -> Path` / `state_path(session_id) -> Path` | 仓库外状态目录 | 路径解析 | 无副作用 | `:40-48` |
| 2 | `load_state(path) -> dict` | 会话状态 JSON | 读 | 结构损坏即抛 `ValueError` | `:60-67` |
| 3 | `identity(meta) -> dict` | session_meta | 纯转换 | 提取 thread/session/parent/agent_path/type | `:113-125` |
| 4 | `normalize_codex_usage(raw) -> dict` | usage 载荷 | 纯转换 | 严格校验：bool/负数/缺字段/不一致一律抛错 | `:128-151` |
| 5 | `scan_transcript(path, cursor) -> tuple[list,dict]` | rollout JSONL | 读 | 游标按 `offset`+`anchor` 增量；尾部不完整行重试 | `:154-257` |
| 6 | `locate_transcript(thread_id, homes)` | sessions/archived_sessions | 读 | 仅按已注册 id 搜索，校验首行 meta.id | `:260-271` |
| 7 | `discover_guardians(state) -> dict` | `state_*.sqlite` 只读索引 | 读 | `mode=ro`、`query_only=ON`、0.05s 超时 | `:322-387` |
| 8 | `valid_binding(binding) -> bool` | 任务 overview | 读 | 分支不匹配即视为 checkout 隐藏 | `:390-398` |
| 9 | `ledger_digest(task, session_id) -> str` | `token.json` | 读 | 仅取本会话 Codex 行算 sha256 | `:401-410` |
| 10 | `task_groups(state, only_task)` | 绑定表 | 纯转换 | 按任务目录分组 | `:413-428` |
| 11 | `synchronize(state, only_task) -> dict` | 账本 + 状态 | 读改写 | 状态与游标同一次原子写 | `:431-517` |
| 12 | `refresh_task(task)` | 报告回填 | 读改写 | 缺少绑定即抛 `OSError` | `:574-589` |

---

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 会话状态文件 `<sha256(session_id)>.json`

```json
{
  "version": 1,
  "session_id": "sess-xxx",
  "bindings": {"root-turn-1": {"repo": "/abs/repo", "task": "/abs/repo/.wally/plans/t1", "branch": "chore/..."}},
  "threads": {"thread-1": {"path": "/home/u/.codex/sessions/x.jsonl", "cursor": {"offset": 4096, "contexts": {}, "seen_turns": {}, "identity": {}, "partial": false, "file_id": [12, 34], "anchor": "<sha256>"}, "scan_status": "ok"}},
  "ledger_snapshots": {"/abs/repo/.wally/plans/t1": "<sha256>"},
  "deferred_records": {},
  "codex_homes": ["/home/u/.codex"],
  "guardian_discovery_positions": {},
  "guardian_discovery_issues": {}
}
```

| 键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `version` | `int` | 必填 | `1` | 新建 state 时常量 | `:543-544` |
| `session_id` | `str` | 必填 | 由 `identity()` 或 `registered_session()` 推导 | 缺则 `process_hook()` 直接 return | `:529-531` |
| `bindings` | `dict[str,dict]` | 必填 | `{}` | 仅主线程事件可写（`:555-556`） | `:555-561` |
| `bindings[*].repo` | `str` | 必填 | `str(repo.resolve())` | `find_repo()` 结果 | `:556` |
| `bindings[*].task` | `str` | 必填 | `str(task.resolve())` | `find_task_dir()` 结果 | `:556` |
| `bindings[*].branch` | `str` | 必填 | `git_branch()` | 分支禁用时不绑定 | `:536-539,556` |
| `threads[*].path` | `str` | 可选 | — | `register_thread()` 校验 `meta.id == thread_id` 后才写 | `:274-287` |
| `threads[*].cursor.offset` | `int` | 可选 | `0` | 读到完整行后 `stream.tell()` | `:188` |
| `threads[*].cursor.anchor` | `str` | 可选 | 128 字节 sha256 | 回退 128 字节做锚点，检测替换/截断重写 | `:168-171,255-256` |
| `threads[*].cursor.contexts` | `dict` | 可选 | `{}` | `turn_context` 写 `model`/`root_turn_id`；用户消息写 `prompt` | `:204-227` |
| `threads[*].cursor.seen_turns` | `dict` | 可选 | `{}` | 每个 `token_usage_record` 写 `root_turn=True` | `:239` |
| `threads[*].scan_status` | `str` | 可选 | — | `ok` / `partial` / `missing` / `unsupported` / `pending` | `:472-474` |
| `ledger_snapshots` | `dict[str,str]` | 可选 | — | `ledger_digest()` 检测账本被 checkout 还原，变化时清游标 | `:435-443` |
| `deferred_records` | `dict[str,dict]` | 可选 | `{}` | 任务被 checkout 隐藏时暂存，与游标同一次原子写 | `:478-485,516` |
| `collection.codex.sessions` | `dict` | 必填（写账本时） | — | 健康状态 `status`/`as_of`/`sources`/`guardian_discovery` | `:506-511` |

### 4.2 rollout JSONL → request 记录（`.codex/hooks/codex_token_collect.py:228-251`）

| 键路径 | 类型 | 校验 / 转换规则 | 源码行号 |
|---|---|---|---|
| `payload.thread_id` | `str` | 必须等于 `owner.thread_id`，否则跳过该行 | `:229-230` |
| `payload.session_id` | `str` | 必须等于 `owner.session_id`，否则抛 `ValueError("session identity mismatch")` | `:231-232` |
| `response_id` | `str` | 非空；拼前缀 `"codex:"` 作 `request_id` | `:233-236,241` |
| `turn_id` / `root_turn_id` | `str` | 均须非空 | `:235-236` |
| `usage.*` | `int` | `bool`、负数、缺 `input/output/total`、`read+write>input`、`reasoning>output`、`total!=input+output` 任一命中即抛错 | `:128-151` |
| `agent_kind` | `str` | `parent_thread_id` 非空 → `subagent`，否则 `main` | `:246` |
| `agent_type` | `str` | `source.subagent.other == "guardian"` 时注入 | `:123,247` |

### 4.3 SQLite 线程索引（guardian 发现，`:322-387`）

| 契约项 | 精确值 | 源码行号 |
|---|---|---|
| 候选文件 | `state_(\d+)\.sqlite`，取编号最大者 | `:336-343` |
| 连接方式 | `sqlite3.connect(path.as_uri() + "?mode=ro", uri=True, timeout=0.05)` + `PRAGMA query_only = ON` | `:349-350` |
| 查询 | `SELECT id, rollout_path FROM threads WHERE id > ? AND source LIKE ? ORDER BY id`，`LIKE '%"guardian"%'` | `:352-354` |
| 身份校验 | `session_id` 匹配且 `guardian_matches()` 通过才 `register_thread(..., discovered_by="codex_thread_index")` | `:359-367`、`:311-319` |
| 健康状态 | `ok` / `partial`；`issues` 去重，含 `index_missing` / `budget` / `candidate_metadata_unavailable` / `candidate_identity_unverified` / `index_unavailable:*` | `:341-342,357,362,367,375,384-386` |
| 时间预算 | `discovery_budget_low()` 在剩余 <1.2s 时停止发现 | `:304-308` |

### 4.4 下游错误码拦截与翻译

| 下游错误码 / 条件 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|
| `ValueError("invalid Codex runtime state")` | 状态文件损坏 → `read_json` 回退 `{}` 或冒泡；报告回填缺绑定抛 `OSError` | `:60-67`、`:588-589` |
| `ValueError("inconsistent token counters")` | 跳过该 usage 行并记 debug 日志，不写账本 | `:144-145,252-254` |
| `sqlite3.Error` / `OSError` | `health.issues += "index_unavailable:*"`，状态降为 `partial` | `:374-375` |
| `LockTimeout`（账本） | `sync_task_store(require_write=True)` 抛错；游标不推进，下次事件重试 | `.codebuddy/hooks/_token_common.py:660-662` |
| `OSError("bound task is unavailable")` | `refresh_task()` 中任务被 checkout 隐藏，回填失败 | `:423-424` |

---

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **修改 usage 校验**：`normalize_codex_usage()`（`:128-151`）与报告端 `reasoning_output_tokens` 列（`.codebuddy/scripts/token_report.py:256-257,317-318`）必须同步；放宽校验会让非法计数进入账本。
- **修改游标结构**：`scan_transcript()` 的 `offset` / `anchor` / `file_id` / `contexts` / `seen_turns`（`:172-173,255-256`）与 `synchronize()` 的 `ledger_snapshots` 复位逻辑（`:435-443`）联动；改错会导致漏采或重复采。
- **修改绑定规则**：`valid_binding()`（`:390-398`）与 `process_hook()` 中「仅主线程可绑定」（`:553-556`）共同防止子代理把自己的 cwd 误当任务；任一放松都会造成跨任务污染。
- **修改发现策略**：`discover_guardians()`（`:322-387`）与 `render_health()` 的 `guardian_discovery` 展示（`.codebuddy/scripts/token_report.py:390-392`）同步；索引格式属外部黑盒，变更需降级为 `partial` 而非猜测。
- **验证**：`python3 .codex/hooks/codex_token_collect.py --refresh-task <task>` 应能重放绑定会话；无绑定时应抛 `OSError` 并在报告中显示「回填未完成」，不得伪造完整数据。

外部不可见范围与黑盒声明见 [认知边界声明](../../operations/boundary.md)，账本字段契约见 [令牌账本契约](token-ledger.md)。
