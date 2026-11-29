---
kind: downstream-contract
scope: token-ledger
status: draft
origin: generated
source_paths: [.codebuddy/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .claude/hooks/claude_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py]
symbols: [sync_task_store, merge_store, normalize_usage, merge_cumulative_usage, foreign_ids, record_claims, load_requests]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：`token.json` 账本与归属账本

`token.json` 是每个 SOP 任务独占的用量账本，由四个采集器通过 `_token_common.py` 写入、由 `token_report.py` 读取渲染；归属账本 `token_claims.json` 位于仓库外，记录每个请求的归属任务。二者共同构成「跨会话、跨客户端、跨任务」的计量底座，远端实现不存在——它们就是本仓定义的文件协议。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `.codebuddy/hooks/_token_common.py`（四份同哈希副本 `e16d5f03fb8e`） | `.codebuddy/hooks/_token_common.py:1-15` |
| 底层传输基类 | `merge_store()` + `file_lock()` + `write_json()`（非网络基类，是文件原子写底座） | `:466-541`、`:396-441`、`:444-449` |
| 账本路径 | `<repo>/.wally/plans/<task>/token.json`，由 `TOKEN_FILE_NAME` 固定 | `:63`、`:655` |
| 归属账本路径 | `WALLY_TOKEN_CLAIMS` 环境变量覆盖，默认 `~/.wally/wally-init/token_claims.json` | `:67-69`、`:551-553` |
| 公共请求信封格式 | `{"version": 1, "updated_at": "<iso8601>", "requests": [...]}`；可选 `collection` 健康块 | `:452-463`、`:527-536` |
| 成功判定条件 | `merge_store()` 返回 `(added, updated, total)` 三元组；`LockTimeout` 返回 `None` 并跳写 | `:466-541`、`:539-541` |
| 原子写保证 | 写 `<path>.tmp.<pid>` 后 `os.replace(temp, path)` | `:444-449` |

---

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

> 修改 `sync_task_store()` 签名或 request 记录结构前，必须逐一核对以下全部调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `sync_task_store()` | Claude `main()` | [`wf-token-collection.md`](../../business/wf-token-collection.md) | `.claude/hooks/claude_token_collect.py:193` |
| `sync_task_store()` | CodeBuddy `main()` | [`wf-token-collection.md`](../../business/wf-token-collection.md) | `.codebuddy/hooks/stop_token_collect.py:406` |
| `sync_task_store()` | Cursor `main()`（`usage_merger=merge_cumulative_usage`） | [`wf-token-collection.md`](../../business/wf-token-collection.md) | `.cursor/hooks/cursor_token_collect.py:235-237` |
| `sync_task_store()` | Codex `synchronize()`（`require_write=True`） | [`wf-token-collection.md`](../../business/wf-token-collection.md) | `.codex/hooks/codex_token_collect.py:509-511` |
| `merge_store()` | `sync_task_store()` 内部 | 本契约 | `.codebuddy/hooks/_token_common.py:655-659` |
| `load_requests()` | 报告 `main()` | [`wf-token-report.md`](../../business/wf-token-report.md) | `.codebuddy/scripts/token_report.py:470` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `normalize_usage(raw: dict) -> dict` | usage 规范化 | 纯转换 | 无副作用，宽容字段拼写 | `:294-360` |
| 2 | `merge_cumulative_usage(previous, incoming) -> dict` | 累计计数合并 | 纯转换 | 逐元素 `max`，恒等可重放 | `:363-393` |
| 3 | `file_lock(tag, wait_sec=0.4)` | flock 文件锁 | 互斥 | 超时跳写，下个事件重试 | `:396-441` |
| 4 | `write_json(path, payload)` | 任意 JSON 落盘 | 写 | `os.replace` 原子替换 | `:444-449` |
| 5 | `load_store(path) -> dict` | 账本读取 | 读 | 损坏回退 `empty_store()` | `:456-463` |
| 6 | `merge_store(path, incoming, usage_merger, collection, strict) -> tuple|None` | 账本合并 | 读改写 | 按 `request_id` 幂等；锁内完成 | `:466-541` |
| 7 | `load_claims(path) -> dict[str,str]` | 归属账本读取 | 读 | 损坏回退 `{}` | `:556-568` |
| 8 | `record_claims(task_dir, request_ids)` | 归属账本写入 | 写 | FIFO 裁剪至 `MAX_CLAIMS=5000` | `:571-602` |
| 9 | `store_request_ids(path) -> set[str]` | 取账本已有 ID | 读 | — | `:605-610` |
| 10 | `foreign_ids(repo, task_dir, request_ids) -> set[str]` | 跨任务归属过滤 | 读 | 兄弟账本 + claim ledger 双查 | `:613-636` |
| 11 | `sync_task_store(repo, task_dir, incoming, usage_merger, *, collection, require_write) -> tuple` | 一站式同步 | 读改写 | 过滤 + 合并 + 记账 | `:639-666` |

---

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `sync_task_store()` → `token.json`（`.codebuddy/hooks/_token_common.py:639-666`）

#### A. 发往账本的组装字典表（Outbound Payload Dict）

```json
{
  "version": 1,
  "updated_at": "<datetime.now().astimezone().isoformat(timespec=seconds)>",
  "requests": [
    {
      "request_id": "codex:resp-xxx",
      "session_id": "sess-xxx",
      "branch": "chore/wally-init-20261129-c32026",
      "client": "codex",
      "source": "codex_rollout",
      "transcript_path": "/home/u/.codex/sessions/xxx.jsonl",
      "started_at": 1764400000000,
      "prompt": "用户原文",
      "model": "hy4flash",
      "usage": {
        "input_tokens": 12000, "uncached_input_tokens": 2000,
        "cache_read_tokens": 8000, "cache_write_tokens": 2000,
        "output_tokens": 1500, "reasoning_output_tokens": 300,
        "total_tokens": 13500, "credit": 0.0
      }
    }
  ],
  "collection": {"codex": {"sessions": {"sess-xxx": {"status": "ok", "sources": []}}}}
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑（含动态 `update` 透传说明） | 组装行号 |
|---|---|---|---|---|---|
| `version` | `int` | 必填 | `1` | 常量字面量 | `:533` |
| `updated_at` | `str` | 必填 | `datetime.now().astimezone().isoformat(timespec="seconds")` | 每次合并重算 | `:534` |
| `requests` | `list[dict]` | 必填 | 排序后的 `records.values()` | 按 `(started_at, request_id)` 升序 | `:518-524,535` |
| `requests[].request_id` | `str` | 必填 | — | 采集器提供；`merge_store` 用 `str(item.get("request_id"))` 作字典键 | `:493-496` |
| `requests[].branch` | `str` | 必填（合并时保留首次值） | — | `merged["branch"] = previous.get("branch") or item.get("branch")` | `:508` |
| `requests[].session_id` | `str` | 各采集器必填 | — | Hook payload / transcript 元数据 | 各采集器 |
| `requests[].client` | `str` | 必填 | — | `CLIENT_*` 常量；旧 CodeBuddy 记录靠 `CODEBUDDY_SOURCES` 反推 | `.codebuddy/scripts/token_report.py:175-182` |
| `requests[].source` | `str` | 必填 | — | `ide_index` / `cli_jsonl` / `claude_stop` / `cursor_hook` / `codex_rollout` | 见 [字段映射矩阵](../topology-and-mapping.md) |
| `requests[].transcript_path` | `str` | 必填 | — | 会话文件真实路径 | 各采集器 |
| `requests[].started_at` | `int` | 必填 | — | epoch ms；报告端 `>10^10` 时除以 1000 | `.codebuddy/scripts/token_report.py:128-130` |
| `requests[].prompt` | `str` | 必填 | `""` | `clean_prompt()` 剥除 `<user_query>` 与 system-reminder | `.codebuddy/hooks/stop_token_collect.py:168-179` |
| `requests[].model` | `str` | 必填 | `"unknown"` | IDE 元数据 / payload / `agent_message` | 各采集器 |
| `requests[].usage` | `dict` | 必填 | 7 键全零 | `normalize_usage()` 或严格版 `normalize_codex_usage()` | `.codebuddy/hooks/_token_common.py:352-360` |
| `requests[].usage.input_tokens` | `int` | 必填 | 计算所得 | `uncached + cache_read + cache_write`（无显式值时） | `:331-340` |
| `requests[].usage.uncached_input_tokens` | `int` | 必填 | `max(0, input-read-write)` | Anthropic 未缓存口径直传或反推 | `:335-342` |
| `requests[].usage.cache_read_tokens` | `int` | 必填 | `0` | 兼容 `cache_read_input_tokens`/`cacheTokens`/`input_tokens_details[].cached_tokens` | `:312-323` |
| `requests[].usage.cache_write_tokens` | `int` | 必填 | `0` | 兼容 `cache_creation_input_tokens`/`cachedWriteTokens` | `:325-330` |
| `requests[].usage.output_tokens` | `int` | 必填 | `0` | 兼容 `outputTokens`/`completion_tokens` | `:307-311` |
| `requests[].usage.total_tokens` | `int` | 必填 | `input + output` | `total_tokens` / `totalTokens` 缺失时计算 | `:344-350` |
| `requests[].usage.credit` | `float` | 必填 | `0.0` | `as_float(raw.get("credit"))`；Codex/Claude 不估算 | `:359` |
| `requests[].usage.reasoning_output_tokens` | `int` | 可选 | — | 仅 Codex 严格版透传，属 output 的一部分 | `.codex/hooks/codex_token_collect.py:149` |
| `collection.<client>.sessions` | `dict` | 可选 | — | `current.setdefault("sessions", {}).update(...)` 合并健康状态 | `.codebuddy/hooks/_token_common.py:527-531` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `merge_store()` 返回值第 1 项 | `int` | 新增记录数 `added` | `.codebuddy/hooks/_token_common.py:538` |
| `merge_store()` 返回值第 2 项 | `int` | 更新记录数 `updated`（`previous != merged` 才计） | `:514-516,538` |
| `merge_store()` 返回值第 3 项 | `int` | 合并后总记录数 `total` | `:538` |
| `sync_task_store()` 返回值第 4 项 | `int` | 被其他任务拥有的 `skipped` 数 | `:663,666` |
| `load_store()` 失败 | `dict` | 返回 `empty_store()`：`{"version":1,"updated_at":None,"requests":[]}` | `:452-463` |
| `load_requests()` 的非 dict 元素 | — | 过滤掉，只保留 `isinstance(item, dict)` | `.codebuddy/scripts/token_report.py:117-121` |
| `collection` 非 dict | — | 报告端置 `{}` 并追加「账本不可读」note，不假定零用量 | `:462-469` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `LockTimeout` | 账本锁 0.4s 内未获取 | `merge_store()` 返回 `None`；非严格模式 `sync_task_store()` 返回 `(0,0,0,skipped)`；严格模式抛 `LockTimeout` | `.codebuddy/hooks/_token_common.py:539-541,660-662` |
| `ValueError("invalid token store")` | `strict=True` 且账本结构损坏 | 冒泡到采集器顶层异常捕获，记日志后退出 0/1 | `:486-489`、`.codex/hooks/codex_token_collect.py:607-609` |
| `OSError`（claim ledger 写失败） | 归属账本不可写 | 仅记 debug 日志，不影响本次账本合并 | `.codebuddy/hooks/_token_common.py:601-602` |
| `OSError`（claim ledger 路径越界） | 环境变量指向非法路径 | `claim_ledger_path()` 直接返回 Path，由 `file_lock` / `write_json` 报错并记录 | `:551-553` |

---

## 5. 归属账本（claim ledger）字段契约

```json
{"version": 1, "updated_at": "<iso8601>", "claims": {"codex:resp-xxx": "/abs/repo/.wally/plans/2026-11-29_demo"}}
```

| 键路径 | 类型 | 必填 | 规则 | 源码锚点 |
|---|---|---|---|---|
| `claims` | `dict[str,str]` | 必填 | 键为 `request_id`，值为 `task_dir.resolve()` 绝对路径 | `.codebuddy/hooks/_token_common.py:564-568,576` |
| 裁剪顺序 | — | — | 重复写入先 `pop` 再插入，保持活跃任务在年轻端；超出 `MAX_CLAIMS=5000` 从最老端删除 | `:583-588` |
| `foreign_ids()` 判定 | — | — | `claimed_by != task_key(task_dir)` 即视为他任务拥有 | `:633-635` |

---

## 6. 共变耦合与修改清单（Co-Change Playbook）

- **给账本记录新增字段**：改 `.codebuddy/hooks/_token_common.py` 的 usage/record 组装 → 同步四份同哈希副本 → 同步 `merge_cumulative_usage()` 显式重建字典（`:383-393`）→ 同步 `.codebuddy/scripts/token_report.py:170-182,278-365` 解包与列渲染 → 更新 [字段映射矩阵](../topology-and-mapping.md) → 用隔离仓库与临时 `WALLY_TOKEN_CLAIMS` 验证。
- **修改合并策略**：区分「最终值替换」（CodeBuddy/Claude/Codex 默认）与「累计最大值」（Cursor）两条路径；`merge_store()` 的 `usage_merger` 参数（`:469`）不得写死。
- **特殊协议陷阱**：① `branch` 以首次写入为准，分支切回后不会被覆盖（`:508`）；② `collection.sessions` 是 `update` 合并，不能整体替换，否则丢失其他客户端健康状态（`:527-531`）；③ 账本与归属账本是两套文件，只清账本不清理账本会导致归属仍被判定为占用。
- **提交禁令**：`token.json` 与 claim ledger 都是运行期数据，禁止提交；报告只提交 overview 中的 TOKEN 标记块。
