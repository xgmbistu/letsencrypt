---
kind: component
scope: token-collector-hooks
status: draft
origin: generated
source_paths: [.codebuddy/hooks/stop_token_collect.py, .claude/hooks/claude_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codex/hooks/codex_token_collect.py, .codebuddy/hooks/_token_common.py, .codebuddy/settings.json, .codex/hooks.json, .cursor/hooks.json, .claude/settings.json]
symbols: [main, process_hook, normalize_usage, sync_task_store, scan_ide, scan_cli, parse_transcript, build_record, scan_transcript]
upstream: [architecture/index.md]
downstream: [integrations/downstream/token-ledger.md, integrations/downstream/codex-runtime.md]
---

# `token-collector-hooks`（四客户端事件驱动用量采集组件）

本组件由四个 IDE/CLI 专用采集器与一份共享底座 `_token_common.py` 构成，全部以短生命周期 Hook 进程运行：宿主在 `Stop` / `afterAgentResponse` / `token_usage_record` 等事件时拉起脚本，脚本解析会话记录、规范化用量、按 `request_id` 增量合并进任务账本后立刻退出。核心不变量是「不阻塞宿主、不重复计数、不跨任务污染」。

## 1. 后台任务类型全集（Job Registry）

| 任务标识（Kind） | 触发源（Hook 事件） | 超时阈值（配置） | 执行主函数（`路径:行号`） | 最终状态/产物落点 |
|---|---|---|---|---|
| `claude-stop` | `Stop`（`.claude/settings.json:3-13`） | 宿主 `timeout=3`（`:9`）、内部 `install_deadline(2.5)`（`:167`） | `main()`（`.claude/hooks/claude_token_collect.py:166-194`） | `token.json` 的 `source=claude_stop` 记录 |
| `codebuddy-stop` | `Stop`（`.codebuddy/settings.json:3-14`） | 宿主 `timeout=3`（`:9`）、`HOOK_DEADLINE_SEC=2.5` | `main()`（`.codebuddy/hooks/stop_token_collect.py:373-422`） | `token.json` 的 `ide_index` / `cli_jsonl` 记录 |
| `cursor-turn` | `beforeSubmitPrompt` / `afterAgentResponse` / `stop`（`.cursor/hooks.json:3-27`） | 宿主 `timeout=3`（`:7,18,25`） | `main()`（`.cursor/hooks/cursor_token_collect.py:200-241`） | `token.json` 的 `source=cursor_hook` 记录 |
| `codex-session` | `UserPromptSubmit` / `SubagentStart` / `Stop` / `SubagentStop` / `Interrupt` / `SessionEnd`（`.codex/hooks.json:3-77`） | 宿主 `timeout=3`、内部 2.5s（`.codex/hooks/codex_token_collect.py:600-601`） | `process_hook()`（`:520-571`） | `token.json` 的 `source=codex_rollout` 记录 |

## 2. 执行流与并发控制调用树

```text
Hook 进程启动 → .codebuddy/hooks/_token_common.py:112 install_deadline()
  └─ SIGALRM 2.5s → :131 os._exit(0)（宿主 3s 前干净退出，增量语义使中止安全）
     ├─ [input] :153 read_stdin_json() → select() 非阻塞，解析出完整 JSON 即返回（:190-192）
     ├─ [branch guard] :223 token_work_disabled() → main/master/release* 立即 no-op
     ├─ [repo] :210 find_repo() 向上找 .wally 目录 → :258 find_task_dir() 按 Branch 行定位任务
     ├─ [scan] 四采集器各自解析会话源（见下表）
     ├─ [merge] :639 sync_task_store()
     │    ├─ :613 foreign_ids() 排除其他任务已拥有的 request_id
     │    ├─ :466 merge_store() → :396 file_lock() 非阻塞 flock（<LOCK_WAIT_SEC=0.4s）
     │    ├─ :492 按 request_id 建字典，重复走 merged 分支并保留首次 branch（:508）
     │    └─ :444 write_json() → os.replace 原子替换（:449）
     └─ [claim] :571 record_claims() 写仓库外归属账本（上限 MAX_CLAIMS=5000，:69）
```

| 采集器 | 会话源与解析函数 | 关键字段来源 | 去重/合并策略 | 源码锚点 |
|---|---|---|---|---|
| Claude | JSONL transcript，`parse_transcript()` | `message.usage`、`requestId`/`message.id`/`uuid`、`last_prompt` 取前 500 字符 | 按 `request_id` 字典覆盖，后到覆盖先到 | `.claude/hooks/claude_token_collect.py:93-163,122-125,132-137` |
| CodeBuddy | IDE `index.json` 或 CLI `.jsonl`，`scan_ide()` / `scan_cli()` | IDE 从 `requests[].usage` + `messages` 元数据；CLI 从 `providerData.*`；沿 `parentId` 回溯 user 消息 | 全量重扫，重复请求由 `sync_task_store` 幂等替换 | `.codebuddy/hooks/stop_token_collect.py:236-278,319-370,299-316` |
| Cursor | Hook payload 累计字段，`build_record()` | `generation_id` 作 `request_id`；prompt/model 从 `/tmp/wally_debug/cursor_prompts/` 暂存回读 | `merge_cumulative_usage()` 逐元素**取最大值**，杜绝重复累加 | `.cursor/hooks/cursor_token_collect.py:174-197,91-108`、`.codebuddy/hooks/_token_common.py:363-393` |
| Codex | rollout JSONL + SQLite 线程索引，`scan_transcript()` | 仅 `token_usage_record` 计费；`token_count` 标记 `legacy` 不累加；`session_meta` 定身份 | 游标按 `offset` + `anchor` 增量扫描，尾部不完整行重试；`response_id` 去重 | `.codex/hooks/codex_token_collect.py:154-257,212-213,228-251` |

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> DeadlineArmed: install_deadline
    DeadlineArmed --> Reading: read_stdin_json
    Reading --> Skipped: 分支禁用或无任务
    Reading --> Scanning: find_repo + find_task_dir
    Scanning --> Merging: sync_task_store
    Merging --> Locked: file_lock acquired
    Locked --> Written: write_json + record_claims
    Merging --> Deferred: LockTimeout 跳过
    Written --> [*]
    Deferred --> Scanning: 下个事件重试
    Skipped --> [*]
```

| 状态存储与轮询机制 | 代码实现细节 | 源码锚点（`路径:行号`） |
|---|---|---|
| 账本结构 | `{"version":1,"updated_at":...,"requests":[...]}`，可选 `collection` 健康块 | `.codebuddy/hooks/_token_common.py:452-463,527-536` |
| 归属账本 | `claims: {request_id: task_key}`，FIFO 裁剪到 `MAX_CLAIMS=5000` | `.codebuddy/hooks/_token_common.py:571-602,69` |
| 失败不阻塞 | 四采集器异常均吞掉并 `sys.exit(0)`；日志写 `/tmp/wally_debug/stop_token_collect.log` | `.codebuddy/hooks/stop_token_collect.py:425-431`、`.codebuddy/hooks/_token_common.py:62,93-104` |
| 时间预算常量 | `HOOK_DEADLINE_SEC=2.5`、`STDIN_TIMEOUT_SEC=0.8`、`GIT_TIMEOUT_SEC=1.0`、`LOCK_WAIT_SEC=0.4` | `.codebuddy/hooks/_token_common.py:81-84` |
| 进度游标（Codex） | `offset` + `file_id` + 128 字节 `anchor` 检测替换/截断重写 | `.codex/hooks/codex_token_collect.py:160-173,255-256` |
| 进程重启影响 | 账本与 claim ledger 持久化，进程重启后下个事件重扫即可续接；Codex 游标在仓库外 state 文件 | `.codebuddy/hooks/_token_common.py:639-666`、`.codex/hooks/codex_token_collect.py:40-48` |

## 4. 采集器差异与重复副本约束

- **`_token_common.py` 四份副本哈希一致**：`.claude/hooks/`、`.codebuddy/hooks/`、`.codex/hooks/`、`.cursor/hooks/` 下均为 `e16d5f03fb8e`；模块头部明确「copied into target repository, must stay stdlib-only, must never import from a collector」（`.codebuddy/hooks/_token_common.py:13-15`）。
- **严格版 vs 宽容版用量**：Codex 用 `normalize_codex_usage()` 对 `bool`、负数、`total != input + output` 一律抛错（`.codex/hooks/codex_token_collect.py:128-151`）；其余客户端用宽容版 `normalize_usage()` 兜底字段拼写差异（`.codebuddy/hooks/_token_common.py:294-360`）。
- **可信转录根不同**：Claude 只认 `~/.claude/projects` 与 `CLAUDE_CONFIG_DIR/projects`（`.claude/hooks/claude_token_collect.py:38-59`）；CodeBuddy 额外排除 `.bugbot` / `codebuddy-config-dir` 干扰（`.codebuddy/hooks/stop_token_collect.py:69-100`）；Codex 只按已注册 thread id 搜索，禁止枚举无关会话（`.codex/hooks/codex_token_collect.py:260-271`）。
- **工作区定位差异**：Cursor 先试 `CURSOR_PROJECT_DIR` / `workspace_roots` 再试 `cwd`（`.cursor/hooks/cursor_token_collect.py:128-158`）；其余采集器从 payload `cwd` 或环境变量向上找 `.wally`。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 修改账本记录结构：改 `.codebuddy/hooks/_token_common.py:22-45` 文档契约 → 同步 `normalize_usage()` 返回值（`:352-360`）→ 同步四份副本 → 同步 `.codebuddy/scripts/token_report.py:170-182,278-365` 解包与渲染 → 更新 [账本契约](../integrations/downstream/token-ledger.md)。
2. 修改合并策略：区分「最终值替换」与「累计最大值」两条路径（`.codebuddy/hooks/_token_common.py:466-541`、`:363-393`）；Cursor 必须继续传 `usage_merger=merge_cumulative_usage`（`.cursor/hooks/cursor_token_collect.py:235-237`），否则重复累加。
3. 调整时间预算：四个常量（`:81-84`）与宿主 `timeout=3`（各 settings/hooks.json）必须匹配，内部截止必须小于宿主超时。
4. 新增采集事件：同步 Hook 配置注册（如 `.codex/hooks.json:23-77`）与采集器 `EVENTS` 白名单（`.codex/hooks/codex_token_collect.py:37`），遗漏任一侧事件都不会被处理。
5. 单测隔离铁律：采集器默认写共享账本，本地验证须用临时 `WALLY_TOKEN_CLAIMS` 与隔离仓库；禁止提交 `token.json` 与 `/tmp/wally_debug/` 日志。

完整字段名与字典契约见 [令牌账本下游契约](../integrations/downstream/token-ledger.md)，Codex 专属状态见 [Codex 运行时契约](../integrations/downstream/codex-runtime.md)。
