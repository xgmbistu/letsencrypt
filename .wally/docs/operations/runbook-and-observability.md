---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [.codebuddy/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, .wally/scripts/sop_context.py, .wally/config.json]
symbols: [log, read_stdin_json, scan_transcript, render_health, route, checkpoint_issue]
upstream: [contracts/error-codes.md]
downstream: []
---

# 可观测性信号与故障定位决策树（Agent Runbook）

本仓没有健康检查端点与指标系统；可观测性完全依赖 debug 日志、账本健康块与 CLI 退出码。以下以「症状 → 确定性排查路径」组织，所有判断均给出源码锚点，禁止凭空猜测。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘文件位置 | 核心诊断字段 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| 采集器 debug 日志 | `/tmp/wally_debug/stop_token_collect.log` | `skip: ...` / `sync task=...` / `fatal ...` / `deadline: abort` | `.codebuddy/hooks/_token_common.py:62,93-104`、`.codebuddy/hooks/stop_token_collect.py:418-422,425-431` |
| 任务账本 | `.wally/plans/<task>/token.json` | `requests[]`、`updated_at`、`collection.<client>.sessions` | `.codebuddy/hooks/_token_common.py:452-463,527-536` |
| 归属账本 | `~/.wally/wally-init/token_claims.json`（或 `WALLY_TOKEN_CLAIMS`） | `claims[request_id] → task_dir` | `:67-69,551-568` |
| Codex 会话状态 | `~/.wally/wally-init/codex/<sha256>.json` | `bindings`、`threads[*].scan_status`、`guardian_discovery_positions`、`deferred_records` | `.codex/hooks/codex_token_collect.py:40-48,472-474,506-511` |
| 报告健康段 | `<task>/00-overview.md` 的 TOKEN 块 | `Observed Codex usage`、`Codex collection status`、`Thread status` | `.codebuddy/scripts/token_report.py:368-399` |
| SOP 路由输出 | `python3 .wally/scripts/sop_context.py --repo .` stdout/stderr | `SOP context: task=... rules=... phase=...`、`SOP context warning: ...` | `.wally/scripts/sop_context.py:432-442,411` |
| 检查点退出码 | `--checkpoint implement|deploy|it` | `0`（通过）、`3`（待确认）、`1`（路由失败） | `:416-419`、`:467-473` |

## 2. 症状 → 根因定位与修复决策树

### 症状 A：账本没有新增用量记录

1. 查 debug 日志是否含 `skip: token collect disabled on branch=...`（`.codebuddy/hooks/stop_token_collect.py:388`）：若是，当前分支为 `main/master/release*`，属设计行为，切到任务分支（`.codebuddy/hooks/_token_common.py:223-234`）。
2. 查是否含 `skip: no task for branch=...`（`:392`）：路由未命中任务，核对 `.wally/plans/*/00-overview.md` 的 Branch 行与 `git branch --show-current` 是否一致（`.wally/scripts/sop_context.py:19,98-104`）。
3. 查是否含 `skip: transcript not found`（`:397`）：转录路径不在可信根内；CodeBuddy 见 `trusted_roots()`（`:69-100`），Claude 见 `.claude/hooks/claude_token_collect.py:38-59`。
4. 查是否含 `skip merge: lock timeout`（`.codebuddy/hooks/_token_common.py:540`）：并发写冲突，0.4s 内未拿到锁；下个事件会自动重试，无需手工干预。
5. 查是否含 `added=0 updated=0 other-task=N`（`.codebuddy/hooks/stop_token_collect.py:418-422`）：请求被判为其他任务所有，核对归属账本 `claims`（`:613-636`）。

### 症状 B：Hook 似乎卡住或宿主超时

1. 查 `deadline: abort after 2.5s`（`.codebuddy/hooks/_token_common.py:128`）：进程已按硬截止自杀，宿主 3s 超时前退出，属预期保护；增量采集会在下个事件重试。
2. 查 `STDIN_TIMEOUT_SEC=0.8`（`:82`）：宿主未关闭 stdin 时 `read_stdin_json()` 用 `select` 提前返回（`:153-193`）。
3. 查 `GIT_TIMEOUT_SEC=1.0`（`:83`）与宿主 `timeout=3`（`.codebuddy/settings.json:9`）：若 Git 进程卡住，采集器回退第二条命令后返回空分支。
4. 查 `LOCK_WAIT_SEC=0.4`（`:84`）：锁等待超时会跳写，不会阻塞宿主。

### 症状 C：报告显示「部分采集」或空表

1. 查 `Codex collection status: ...`（`.codebuddy/scripts/token_report.py:387-389`）：`partial` 时读 `Thread status` 的逐线程状态；`missing` 表示 rollout 文件未定位到；`unsupported` 表示仅有 `token_count` 诊断事件。
2. 查 `Guardian discovery is incomplete or unverified`（`:390-392`）：SQLite 线程索引不可用或身份未验证，报告可能遗漏审批用量；不得据此声称完整（`.codex/hooks/codex_token_collect.py:322-387`）。
3. 查 `Usage ledger missing or unreadable; do not assume zero usage.`（`:469`）：账本损坏或缺失，报告写空表但明确「不可假定零用量」。
4. 查 `No usage records collected; this does not mean complete zero usage.`（`:398`）：零记录不等于零用量。

### 症状 D：`--checkpoint` 返回退出码 3

1. 读 stdout 中的 `SOP user confirmation required: <reason>`（`.wally/scripts/sop_context.py:338-345`），确认缺口是 Clarify/Plan 空模板还是 Deploy/IT 未配置（`:267-284`）。
2. 用户须在聊天中逐字发送 `CONFIRM SOP <12位hex令牌>`（`:341-345`）；Agent 不得代为发送。
3. 若提示 `SOP confirmation is unknown or stale`（`:366`），重新运行检查点获取新令牌。
4. 确认只放行缺口，不把未验证工作标记为通过（`:345`）。

### 症状 E：报告未更新 overview

1. 查是否 `RuntimeError: <path> missing Token marker` 或 `Token marker is not unique`（`.codebuddy/scripts/token_report.py:422-426`）：TOKEN_USAGE 标记块缺失或重复，需人工修复为唯一一对。
2. 查是否 `[SKIP] Token rollup is disabled for branch`（`:450`）：禁用分支上报告主动跳过。
3. 查是否 `[ERROR] Cannot find 00-overview.md for branch`（`:455`）：Branch 行不匹配，核对 `find_overview()` 的正则（`:100`）。

## 3. 证据可信度与上报纪律

- 日志中的 `observed N tokens` 是**已持久化账本快照**，不是全量真实用量；后续请求不在内（`.codebuddy/scripts/token_report.py:362`）。
- 采集失败、账本不可读、空表均**不等于零用量**（`:394,398,469`）。
- Hook 的 `additionalContext` 是 advisory，不能替代显式 `--checkpoint`（`.wally/scripts/sop_context.py:432-434`）。
- 四客户端 usage 口径统一为 `input = uncached + cache_read + cache_write`、`total = input + output`（`.codebuddy/hooks/_token_common.py:352-360`）；reasoning 属于 output，不重复计入（`.codebuddy/scripts/token_report.py:354-361`）。

验证命令与无测试套件的说明见 [构建与单测映射](dev-and-test.md)，错误字面量全集见 [错误码字典](../contracts/error-codes.md)。

## 3. 信号可信度分级与升级路径

- 一级信号（账本 `requests[]` 与采集 debug 日志）是事实源；二级信号（报告 TOKEN 块）是派生快照；三级信号（Hook `additionalContext`）仅为 advisory，不可作门禁结论。
- 升级路径：先在隔离仓库复现（设置 `WALLY_TOKEN_CLAIMS`、`WALLY_CODEX_STATE_DIR` 临时值）→ 查 debug 日志 → 查账本与 claim ledger → 查 Codex 状态 → 最后才改源码。
- 所有「跳过」「空表」「部分采集」字样均非通过证据；完整语义与退出码见 [错误码字典](../contracts/error-codes.md)。
