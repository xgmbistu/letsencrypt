---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/scripts/create_task.py, .codebuddy/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .codex/hooks/codex_token_collect.py, .cursor/hooks/cursor_token_collect.py, .claude/hooks/claude_token_collect.py, .codebuddy/scripts/token_report.py]
symbols: [route, create, sync_task_store, file_lock, synchronize, patch_overview]
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md]
---

# 仓内模块依赖矩阵与影响面图谱

本仓依赖呈现「底座单一、扇入极高」形态：`_token_common.py` 被四个采集器与报告脚本共同依赖，`sop_context.py` 的 `method_configured()` 被 `create_task.py` 反向导入。模块间无循环导入，唯一跨进程边界是 `sop_context.py` 与 `token_report.py` 中的 `subprocess` 调用。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    UI["SOP CLI (create_task.py)"] --> Ctx["SOP 路由 (sop_context.py)"]
    Hook["IDE Hook 事件 (settings.json)"] --> Ctx
    Hook --> Collectors["四客户端采集器 (hooks/)"]
    Collectors --> Common["共享底座 (_token_common.py)"]
    Collectors --> CodexEngine["Codex 引擎 (codex_token_collect.py)"]
    Common --> Ledger["token.json 账本"]
    Common --> Claim["归属账本"]
    CodexEngine --> Ledger
    Report["报告 CLI (token_report.py)"] --> Ledger
    Report --> CodexEngine
    Ctx --> Rules["绑定 Core 规则 (versions/)"]
```

## 2. 模块×模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质（Import 调用 / Hook / 子进程 / 共享表） | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| [`sop-cli`](wally-sop-cli.md) | [`sop-context`](wally-sop-cli.md) | `from create_task import method_configured` 反向复用 | `method_configured()` | `.wally/scripts/sop_context.py:8` |
| [`sop-context`](wally-sop-cli.md) | 绑定 Core 规则 | 文件读取（非 import） | `workflow.md` / `gates.md` / `interaction.md` / `knowledge.md` | `.wally/scripts/sop_context.py:148-151,167-169` |
| [`claude-collector`](token-collector-hooks.md) | [`token-common`](../integrations/downstream/token-ledger.md) | `from _token_common import ...` | `sync_task_store()` | `.claude/hooks/claude_token_collect.py:23-35` |
| [`codebuddy-collector`](token-collector-hooks.md) | [`token-common`](../integrations/downstream/token-ledger.md) | `from _token_common import ...` | `sync_task_store()` | `.codebuddy/hooks/stop_token_collect.py:43-56` |
| [`cursor-collector`](token-collector-hooks.md) | [`token-common`](../integrations/downstream/token-ledger.md) | `from _token_common import ...` | `merge_cumulative_usage()` | `.cursor/hooks/cursor_token_collect.py:58-71` |
| [`codex-collector`](token-collector-hooks.md) | [`token-common`](../integrations/downstream/token-ledger.md) | `from _token_common import ...` | `file_lock()` / `write_json()` | `.codex/hooks/codex_token_collect.py:22-35` |
| [`codex-collector`](token-collector-hooks.md) | [`codex-engine`](../integrations/downstream/codex-runtime.md) | 同文件内函数调用 | `synchronize()` | `.codex/hooks/codex_token_collect.py:570` |
| [`token-report`](token-report-cli.md) | [`codex-engine`](../integrations/downstream/codex-runtime.md) | `subprocess.run([sys.executable, collector, --refresh-task, ...])` | `refresh_task()` | `.codebuddy/scripts/token_report.py:402-414` |
| [`token-report`](token-report-cli.md) | [`token-common`](../integrations/downstream/token-ledger.md) | 共享 `token.json` 文件契约（无 import） | `requests[]` / `collection` | `.codebuddy/scripts/token_report.py:457-470` |
| Hook 配置 | [`sop-context`](wally-sop-cli.md) | IDE/CLI Hook 命令 | `main()` | `.claude/settings.json:18`、`.codex/hooks.json:16`、`.cursor/hooks.json:10` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（High Fan-In — 改签名必须全仓搜索调用点并跑全量相关校验）**：
  1. `_token_common.py::sync_task_store()`（被 4 个采集器直接调用）：契约 `sync_task_store(repo, task_dir, incoming, usage_merger, *, collection, require_write)`（`.codebuddy/hooks/_token_common.py:639-647`）；四份副本哈希相同（`e16d5f03fb8e`），修改必须同步四处。
  2. `_token_common.py::normalize_usage()`（被 Claude、CodeBuddy、Cursor 三个采集器调用，Codex 用独立严格版）：契约 7 键 usage 结构（`.codebuddy/hooks/_token_common.py:294-360`）；改动会同时改变账本与报告口径。
  3. `token_report.py`（三份同哈希副本 `2e4f34e6be30`）：`rollup_turns()` / `render()` 决定 overview 最终表格（`.codebuddy/scripts/token_report.py:195-365`）。
  4. `sop_context.py::method_configured()`（被自身与 `.wally/scripts/create_task.py:20-23` 双份定义）：判定「pending 不算执行方法」的规则需保持一致。
- **循环依赖与函数内延迟导入（Lazy Import）记录**：未发现模块间循环导入。`_token_common.py` 在 `install_deadline()`（`:122`）、`read_stdin_json()`（`:169`）、`file_lock()`（`:412`）内部延迟导入 `signal` / `select` / `fcntl`，目的是保持 stdlib-only 且规避平台缺失；`.codex/hooks/codex_token_collect.py:11` 导入 `sqlite3` 同理。
- **内嵌/跨进程边界约定**：
  - `.codebuddy/hooks/_token_common.py:13-15`：模块被复制到 `.codebuddy/hooks/`、`.cursor/hooks/`、`.codex/hooks/`、`.claude/hooks/`，禁止从采集器反向 import，否则副本结构被破坏。
  - `.codebuddy/scripts/token_report.py:35-36`：客户端常量内联而非 import，因为脚本作为独立文件复制部署。
  - `.wally/versions/3f84e7245abcc75d/`：不可变规则快照，修改规则需升 revision 而非原地改（`.wally/scripts/create_task.py:86-94`）。

## 4. 跨仓依赖矩阵（`repo_deps` · 多仓工作区适用）

本仓为**单仓模式**，无仓到仓依赖边；对外依赖统一为 IDE/CLI 宿主、Git CLI、letsencrypt 上游仓库与 Codex 运行时，详见 [上下游集成总览](../integrations/index.md) 与 [认知边界声明](../operations/boundary.md)。上表所有边均附仓内真实 `路径:行号` 证据，零笛卡尔积占位边、零「待人工确认」假证据。

代理修改高扇入底座前的标准动作见 [高危雷区与历史陷阱](../operations/pitfalls-and-adr.md)。
