---
kind: domain-model
scope: token-store
status: draft
origin: generated
source_paths: [.codebuddy/hooks/_token_common.py, .codebuddy/scripts/token_report.py, .cursor/hooks/cursor_token_collect.py, .codex/hooks/codex_token_collect.py]
symbols: [merge_store, normalize_usage, merge_cumulative_usage, sync_task_store, load_requests]
upstream: [business/domain-models/index.md, business/wf-token-collection.md]
downstream: [integrations/downstream/token-ledger.md]
---

# 领域实体：`TokenLedger` / `ClaimLedger`（用量账本与归属账本）

`TokenLedger` 是任务目录内的 `token.json`，保存逐模型请求的计量明细；`ClaimLedger` 是仓库外的 `token_claims.json`，保存 `request_id → task_dir` 归属映射。二者组合解决了「同一聊天窗口连续推进多个任务」时用量被灌错任务的问题。

## 1. 实体与存储关系图

```mermaid
erDiagram
    TOKEN_LEDGER ||--o{ REQUEST : "requests[]"
    REQUEST ||--o| USAGE : "usage"
    TOKEN_LEDGER ||--o| COLLECTION_HEALTH : "collection"
    REQUEST ||--o| CLAIM : "request_id 归属"
    TOKEN_LEDGER {
        int version
        string updated_at
    }
    REQUEST {
        string request_id PK
        string session_id
        string client
        string source
        string branch
        int started_at
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `version` | `int` | 必填 / `1` | 固定字面量 | `.codebuddy/hooks/_token_common.py:452-453,533` |
| `updated_at` | `str` | 必填 / `null` | `datetime.now().astimezone().isoformat(timespec="seconds")` | `:534` |
| `requests` | `list[dict]` | 必填 / `[]` | 按 `(started_at, request_id)` 升序 | `:518-524,535` |
| `requests[].request_id` | `str` | 必填 | 客户端前缀：Cursor 为 `generation_id`，Codex 为 `"codex:" + response_id` | `:493-496`、`.cursor/hooks/cursor_token_collect.py:184`、`.codex/hooks/codex_token_collect.py:241` |
| `requests[].session_id` | `str` | 必填 | 会话标识 | `:22-45`（契约注释） |
| `requests[].branch` | `str` | 必填 | 首次写入时固定，后续合并不覆盖 | `:508` |
| `requests[].client` | `str` | 必填 | `codebuddy` / `cursor` / `codex` / `claude`；旧记录靠 `source` 反推 | `:71-77`、`.codebuddy/scripts/token_report.py:175-182` |
| `requests[].source` | `str` | 必填 | `ide_index` / `cli_jsonl` / `claude_stop` / `cursor_hook` / `codex_rollout` | `.codebuddy/hooks/_token_common.py:77`、`.codex/hooks/codex_token_collect.py:242` |
| `requests[].prompt` | `str` | 必填 / `""` | 经 `clean_prompt()` 去 system-reminder 与 `<user_query>` 包裹 | `.codebuddy/hooks/stop_token_collect.py:168-179` |
| `requests[].model` | `str` | 必填 / `"unknown"` | 真实模型名 | 各采集器 |
| `requests[].started_at` | `int` | 必填 | epoch ms；报告端 `>10^10` 时转秒 | `.codebuddy/scripts/token_report.py:128-130` |
| `requests[].usage.input_tokens` | `int` | 必填 | `input = uncached + cache_read + cache_write` | `.codebuddy/hooks/_token_common.py:352-360` |
| `requests[].usage.uncached_input_tokens` | `int` | 必填 | `max(0, input-read-write)` | `:342`、`:385` |
| `requests[].usage.cache_read_tokens` | `int` | 必填 | 兼容多字段拼写 | `:312-323` |
| `requests[].usage.cache_write_tokens` | `int` | 必填 | 兼容多字段拼写 | `:325-330` |
| `requests[].usage.output_tokens` | `int` | 必填 | 兼容 `outputTokens` / `completion_tokens` | `:307-311` |
| `requests[].usage.total_tokens` | `int` | 必填 | `input + output`（缺失时计算） | `:344-350` |
| `requests[].usage.credit` | `float` | 必填 / `0.0` | Codex/Claude 不估算 | `:359` |
| `requests[].usage.reasoning_output_tokens` | `int` | 可选 | 仅 Codex 严格版提供，属于 output 不重复计入 | `.codex/hooks/codex_token_collect.py:149` |
| `collection.<client>.sessions` | `dict` | 可选 | `setdefault("sessions", {}).update(...)` 合并，不整体替换 | `.codebuddy/hooks/_token_common.py:527-531` |
| `claims` | `dict[str,str]` | 必填 / `{}` | `request_id → task_dir.resolve()`，FIFO 上限 5000 | `:564-568,576,587-588` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方 | 读取消费方 | 并发与原子性机制 |
|---|---|---|---|---|
| token 账本 | `.wally/plans/<task>/token.json` | `merge_store()`（`.codebuddy/hooks/_token_common.py:466-541`） | `load_requests()`（`.codebuddy/scripts/token_report.py:109-121`） | `flock` 0.4s + `os.replace` |
| 归属账本 | `~/.wally/wally-init/token_claims.json`（可被 `WALLY_TOKEN_CLAIMS` 覆盖，`:551-553`） | `record_claims()`（`:571-602`） | `foreign_ids()`（`:613-636`） | 同锁内写，FIFO 裁剪 |
| Cursor prompt 暂存 | `/tmp/wally_debug/cursor_prompts/<safe-id>.json` | `stage_prompt()`（`.cursor/hooks/cursor_token_collect.py:91-108`） | `read_stage()`（`:111-117`） | 单文件覆盖写，`generation_id` 经字符白名单过滤（`:87`） |
| 报告 MEMORY 块 | `<task>/00-overview.md` | `patch_overview()`（`.codebuddy/scripts/token_report.py:417-427`） | Agent / Review | 唯一标记替换 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增 usage 键：`normalize_usage()` 返回字典（`.codebuddy/hooks/_token_common.py:352-360`）→ `merge_cumulative_usage()` 显式重建字典（`:383-393`）→ 四份 `_token_common.py` 副本同步 → `render()` 列（`.codebuddy/scripts/token_report.py:304-323,348-351`）→ [账本契约](../../integrations/downstream/token-ledger.md)。
- 修改归属判定：`foreign_ids()`（`.codebuddy/hooks/_token_common.py:613-636`）与 `record_claims()`（`:571-602`）联动；只清账本不清理账本会导致归属仍被占用。
- 修改 `task_key()`：改用非 `resolve()` 路径会让分支切换后的归属判定失效（`:544-548`）。
- 提交纪律：`token.json` 已被 `.gitignore:5` 排除；归属账本与 Cursor 暂存均在仓库外，禁止写回仓库。

完整字典契约见 [令牌账本下游契约](../../integrations/downstream/token-ledger.md)，采集流程见 [WF-03](../wf-token-collection.md)。
