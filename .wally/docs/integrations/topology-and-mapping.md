---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [.codebuddy/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .claude/hooks/claude_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, .wally/scripts/sop_context.py]
symbols: [normalize_usage, build_record, scan_ide, parse_transcript, scan_transcript, sync_task_store, rollup_turns]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/token-ledger.md, integrations/downstream/codex-runtime.md]
---

# 上下游参数组装与字段映射矩阵

本仓的「入向 DTO」是 IDE/CLI Hook payload 与会话转录行，「下游请求字典」是写入 `token.json` 的 request 记录，「返回解包」是 `token_report.py` 从账本提取并渲染成表格的字段。下表逐字段追踪变形规则，杜绝「其余字段类似」式省略。

## 1. 上游入口 → 下游扇出编排顺序表（Fan-Out Sequence）

| 上游入口（Hook / CLI） | 主编排函数（`路径:行号`） | 按序调用的下游封装方法链（含条件分支） | 短路 / 聚合规则 |
|---|---|---|---|
| CodeBuddy `Stop` | `main()`（`.codebuddy/hooks/stop_token_collect.py:373`） | `read_stdin_json` → `find_repo` → `token_work_disabled` → `find_task_dir` → `resolve_transcript` → `[.jsonl] scan_cli / [index.json] scan_ide` → `sync_task_store` | 分支禁用 / 无任务 / 无转录任一命中即 return；按 `request_id` 幂等合并 |
| Claude `Stop` | `main()`（`.claude/hooks/claude_token_collect.py:166`） | `read_stdin_json` → `is_trusted_transcript` → `find_repo` → `token_work_disabled` → `find_task_dir` → `parse_transcript` → `sync_task_store` | 非可信转录根直接 return；`total_tokens <= 0` 的记录丢弃（`:148-149`） |
| Cursor 三事件 | `main()`（`.cursor/hooks/cursor_token_collect.py:200`） | `[prompt 事件] stage_prompt → return`；`[采集事件] resolve_repo → git_branch → find_task_dir → build_record → sync_task_store(merge_cumulative_usage)` | 无 `generation_id` 或 `total_tokens==0` 即跳过；累计计数取最大值 |
| Codex 六事件 | `process_hook()`（`.codex/hooks/codex_token_collect.py:520`） | `read_meta → identity → find_repo → find_task_dir → file_lock → register_thread → synchronize → write_json` | 会话身份不符即拒（`:533-534`）；仅主线程可建立任务绑定（`:555`） |
| 报告 CLI | `main()`（`.codebuddy/scripts/token_report.py:430`） | `find_repo → token_work_disabled → find_overview → refresh_codex → load_requests → rollup_turns → render → patch_overview` | 无仓库/无 overview 退出 1；分支禁用退出 0 |

## 2. 入向字段 → request 字典键映射（Field-Level Mapping）

### 场景 A：CodeBuddy IDE `index.json` → request 记录

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游键路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|
| `requests[].id` (`str`) | 转字符串作主键 | `request_id` (`str`) | `.codebuddy/hooks/stop_token_collect.py:266` |
| payload `session_id` (`str`) | 直传 | `session_id` (`str`) | `:267` |
| `git_branch(repo)` (`str`) | 由 Git CLI 取得 | `branch` (`str`) | `:268` |
| 常量 `CLIENT_CODEBUDDY` | 固定字面量 | `client` (`str`) | `:269` |
| 常量 `"ide_index"` | 固定字面量 | `source` (`str`) | `:270` |
| transcript 文件路径 | `str(path)` | `transcript_path` (`str`) | `:271` |
| `requests[].startedAt` (`int`) | 直传（毫秒） | `started_at` (`int`) | `:272` |
| 反向遍历 `messages`，取最后 role=user 的 `content.text` | `content_text()` + `clean_prompt()` 剥 `<user_query>` | `prompt` (`str`) | `:273`、`:227-233`、`:168-179` |
| 反向遍历 assistant 的 `extra.modelName/modelId` | `json.loads(extra)`，找不到填 `"unknown"` | `model` (`str`) | `:274`、`:211-224` |
| `requests[].usage` (`dict`) | `normalize_usage()` 统一 7 键 | `usage` (`dict`) | `:260`、`.codebuddy/hooks/_token_common.py:294-360` |

### 场景 B：Cursor Hook payload → request 记录

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游键路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|
| `generation_id` (`str`) | 直接作 `request_id`，空则跳过整条 | `request_id` (`str`) | `.cursor/hooks/cursor_token_collect.py:175-177,184` |
| `conversation_id` (`str`) | 直传 | `session_id` (`str`) | `:185` |
| `session_id` 暂存 JSON 的 `started_at` | 缺失时 `now_ms()` 兜底 | `started_at` (`int`) | `:193` |
| 暂存 JSON 的 `prompt` | `stage_prompt()` 在 `beforeSubmitPrompt` 时写入 `/tmp` | `prompt` (`str`) | `:194`、`:91-108` |
| `model_id` 优先，回退 `model`，再 `"unknown"` | `resolve_model()` | `model` (`str`) | `:195`、`:123-125` |
| `input_tokens` / `output_tokens` / `cache_read_tokens` / `cache_write_tokens` | `normalize_usage()` 统一；`credit` 固定 0 | `usage.{7键}` | `:161-171`、`.codebuddy/hooks/_token_common.py:294-360` |

### 场景 C：Codex `token_usage_record` → request 记录

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游键路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|
| `payload.response_id` (`str`) | 前缀 `"codex:"` 拼接 | `request_id` (`str`) | `.codex/hooks/codex_token_collect.py:233,241` |
| `session_meta.session_id` (`str`) | 必须与 payload 一致，否则抛错 | `session_id` (`str`) | `:231-232,242` |
| `session_meta.id` (`str`) | 作 thread 身份 | `thread_id` (`str`) | `:119,243` |
| `payload.turn_id` / `root_turn_id` (`str`) | 必须非空字符串，否则抛错 | `turn_id` / `root_turn_id` (`str`) | `:235-236,243-244` |
| `parent_thread_id` 或 `thread_spawn.*` | 非空即 `agent_kind="subagent"`，否则 `"main"` | `agent_kind` (`str`) | `:246`、`:121-122` |
| `source.subagent.other == "guardian"` | 命中即注入 `agent_type="guardian"` | `agent_type` (`str`，可选) | `:123,247` |
| ISO `row.timestamp` | `datetime.fromisoformat` → epoch ms，失败 0 | `started_at` (`int`) | `:81-86,248` |
| 上下文 `contexts[turn].prompt` | 来自 `item_completed/UserMessage` 或 `agent_message` | `prompt` (`str`) | `:216-227,249` |
| `payload.usage` 六计数器 | `normalize_codex_usage()` 严格校验：`read+write<=input`、`reasoning<=output`、`total==input+output` | `usage.{8键}`（含 `reasoning_output_tokens`） | `:128-151,237,250` |

### 场景 D：Claude JSONL → request 记录

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游键路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|
| `requestId` / `message.id` / `uuid` / `f"claude-{session}-{idx}"` | 按优先级取第一个非空 | `request_id` (`str`) | `.claude/hooks/claude_token_collect.py:132-137` |
| `entry.sessionId` / payload `session_id` / `path.stem` | 三级回退 | `session_id` (`str`) | `:153` |
| 最近一条非 `isMeta` user 消息文本 | `_extract_text()`，截断前 500 字符 | `prompt` (`str`) | `:122-126`、`:62-75` |
| `message.usage.input_tokens`（未缓存口径） | 作为 `uncached_input_tokens` 交给 `normalize_usage()` | `usage.uncached_input_tokens` | `:141-147` |
| `cache_read_input_tokens` / `cache_creation_input_tokens` / `output_tokens` | 原样映射 | `usage.cache_read_tokens` / `cache_write_tokens` / `output_tokens` | `:144-146` |

## 3. 核验锚点与工具链

- 本页所有字典键均取自源码字面；修改前用 `Read(path, offset, limit)` 回读对应组装行，尤其注意 Codex 严格版 `normalize_codex_usage()` 的六项计数校验。
- 字段级变更的最小验证集：账本契约 [token ledger](downstream/token-ledger.md) + 报告渲染列定义（`.codebuddy/scripts/token_report.py:304-323,348-351`）+ 四份同哈希副本一致性。
- 外部黑盒范围见 [认知边界声明](../operations/boundary.md)；不得把 IDE payload 字段推断为本仓自定义协议。

## 4. 通用字典拼装模式与共变修改清单

- **公共请求信封构造器**：`sync_task_store()`（`.codebuddy/hooks/_token_common.py:639-666`）—— 固定流程 `foreign_ids()` 过滤 → `merge_store()` 合并 → `record_claims()` 记账；返回 `(added, updated, total, skipped)` 四元组。
- **usage 规范构造器**：`normalize_usage()`（`.codebuddy/hooks/_token_common.py:294-360`）—— 固定 7 键：`input_tokens` / `uncached_input_tokens` / `cache_read_tokens` / `cache_write_tokens` / `output_tokens` / `total_tokens` / `credit`；Codex 严格版额外注入 `reasoning_output_tokens`。
- **返回解包入口**：`load_requests()`（`.codebuddy/scripts/token_report.py:109-121`）按 `started_at` + `request_id` 排序，`rollup_turns()`（`:195-230`）按回合折叠后由 `render()` 渲染 13 列。
- **新增透传字段标准改动链（Agent Checklist）**：
  1. 入向采集器组装字典新增键：对应采集器 `records.append({...})` 处（如 `.codebuddy/hooks/stop_token_collect.py:264-277`）。
  2. 规范层接受新键：`normalize_usage()` 返回字典（`.codebuddy/hooks/_token_common.py:352-360`）与四份副本同步。
  3. 账本合并保留键：`merge_store()` 的 `merged = dict(item)` 天然保留，但 `merge_cumulative_usage()` 显式重建字典（`:383-393`）需同步。
  4. 报告解包新键：`render()` 列定义与 format（`.codebuddy/scripts/token_report.py:304-323,346-351`）。
  5. 更新下游契约页 [token ledger](downstream/token-ledger.md) 与 Mock/隔离验证；禁止提交真实 `token.json`。

完整字段字典见 [令牌账本契约](downstream/token-ledger.md) 与 [Codex 运行时契约](downstream/codex-runtime.md)；入向事件清单见 [入向接口参考](../contracts/api-reference.md)。
