---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [.codebuddy/hooks/stop_token_collect.py, .claude/hooks/claude_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codex/hooks/codex_token_collect.py, .codebuddy/hooks/_token_common.py, .codebuddy/settings.json, .cursor/hooks.json]
symbols: [main, process_hook, scan_ide, scan_cli, parse_transcript, build_record, scan_transcript, sync_task_store]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/token-store.md, integrations/downstream/token-ledger.md]
---

# `WF-03` · 跨客户端用量采集

四个 IDE/CLI 采集器在宿主事件时增量扫描会话记录，把每次模型调用的用量规范化后合并进当前任务账本。流程的核心难点是「事件重复到达」「同一窗口切换多个任务」「宿主 3 秒超时」三重约束，分别由幂等合并、归属账本与硬截止解决。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: IDE/CLI Hook 事件
  ├─ [CodeBuddy Stop] .codebuddy/hooks/stop_token_collect.py:373 main()
  │    ├─ :374-393 read_payload → find_repo → token_work_disabled → find_task_dir
  │    ├─ :395-404 resolve_transcript()（可信根校验，IDE index.json 优先）
  │    ├─ :401-404 .jsonl? scan_cli() : scan_ide()
  │    └─ :406 sync_task_store() → :418-422 日志 added/updated/other-task/pending
  ├─ [Claude Stop] .claude/hooks/claude_token_collect.py:166 main()
  │    ├─ :175-188 transcript 可信根 + find_repo + 分支门禁 + find_task_dir
  │    └─ :191-193 parse_transcript() → sync_task_store()
  ├─ [Cursor 三事件] .cursor/hooks/cursor_token_collect.py:200 main()
  │    ├─ :202-209 事件白名单 + generation_id 校验
  │    ├─ :211-219 resolve_repo → git_branch → token_work_disabled
  │    ├─ [prompt 事件] :221-223 stage_prompt() → return
  │    └─ [collect 事件] :225-237 find_task_dir → build_record → sync_task_store(merge_cumulative_usage)
  └─ [Codex 六事件] .codex/hooks/codex_token_collect.py:520 process_hook()
       ├─ :522-534 事件白名单 + session_meta 身份校验
       ├─ :535-540 find_repo → 分支门禁 → find_task_dir → state_path
       ├─ :542-569 file_lock 内绑定 root_turn→task，register_thread
       └─ :570-571 synchronize(state) → write_json

公共落账链 → .codebuddy/hooks/_token_common.py:639 sync_task_store()
  ├─ :652-654 foreign_ids() 排除他任务 request_id
  ├─ :655-659 merge_store() → :485 file_lock → :492-516 按 ID 合并
  ├─ :518-537 排序 + updated_at + collection 健康块 → :444 write_json()
  └─ :665 record_claims() 写归属账本
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 事件白名单 | `process_hook()`（`.codex/hooks/codex_token_collect.py:37,522-524`） | `event not in EVENTS` | 直接 return，不读 stdin 之外的资源 | 无副作用 |
| 分支门禁 | `token_work_disabled()`（`.codebuddy/hooks/_token_common.py:223-234`） | `name in ("master","main")` 或 `name == "release"` 或 `startswith("release/")` | `True` → 采集器 no-op 并记日志 | 不写账本 |
| 任务定位 | `find_task_dir()`（`:258-291`） | 无 `.wally/plans`、无 Branch 匹配、或剩余预算 `< 0.15s` 提前停止扫描 | 返回 `None` → 采集器跳过 | 无副作用 |
| 转录可信校验 | `is_trusted_transcript()`（`.claude/hooks/claude_token_collect.py:48-59`） | 解析后路径不在 `~/.claude/projects` 或 `CLAUDE_CONFIG_DIR/projects` 下 | 返回 `False` → 跳过 | 无副作用 |
| CodeBuddy 干扰源排除 | `is_trusted_transcript()`（`.codebuddy/hooks/stop_token_collect.py:85-100`） | 路径含 `.bugbot` 或 `codebuddy-config-dir` | 拒绝并回退按 session_id 定位真实 IDE 会话 | 记 debug 日志 |
| 零用量丢弃 | `scan_ide()` / `build_record()`（`.codebuddy/hooks/stop_token_collect.py:261-262`、`.cursor/hooks/cursor_token_collect.py:181-182`） | `not usage["total_tokens"]` | 跳过该记录 | 不写账本 |
| 累计合并 | `merge_cumulative_usage()`（`.codebuddy/hooks/_token_common.py:375-393`） | 逐元素 `max(input, read, write, out, credit)`；`uncached = max(0, inp-read-write)`；`total = inp+out` | 重复事件收敛到最终回合总量，不重复累加 | 账本 usage 更新 |
| 归属过滤 | `foreign_ids()`（`:613-636`） | `request_id` 出现在兄弟账本或 claim ledger 且 owner 非当前任务 | 加入 `foreign` 集合，从 `mine` 剔除 | `skipped` 计数 +1 |
| 锁超时 | `file_lock()`（`:396-441`） | `LOCK_EX|LOCK_NB` 在 0.4s 内未获取 | 抛 `LockTimeout` → `merge_store` 返回 `None` → 下个事件重试 | 本事件不写账本 |
| Codex 计数严格校验 | `normalize_codex_usage()`（`.codex/hooks/codex_token_collect.py:130-145`） | `bool` / 负数 / 缺 `input/output/total` / `read+write>input` / `reasoning>output` / `total!=input+output` | 抛错 → 该行记 `bad_lines` 并跳过 | 不写账本 |
| Codex 游标复位 | `synchronize()`（`:435-443`） | `ledger_snapshots[task] != ledger_digest(...)` | 清除相关线程游标，重放该会话 | 游标回退，账本由幂等合并保护 |

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> Armed: install_deadline (2.5s)
    Armed --> Reading: read_stdin_json
    Reading --> Skipped: 分支禁用/无任务/无转录
    Reading --> Scanning: 解析会话源
    Scanning --> Filtering: foreign_ids
    Filtering --> Locked: file_lock acquired
    Filtering --> Deferred: 归属他任务
    Locked --> Written: write_json + record_claims
    Locked --> Deferred: LockTimeout
    Written --> [*]
    Deferred --> Scanning: 下个事件重试
    Skipped --> [*]
```

| 状态存储与轮询机制 | 代码实现细节 | 源码锚点（`路径:行号`） |
|---|---|---|
| 账本 | `requests[]` 按 `request_id` 去重，按 `(started_at, request_id)` 排序 | `.codebuddy/hooks/_token_common.py:492-524` |
| 归属账本 | `claims` FIFO 裁剪至 5000 条 | `:571-602,69` |
| 轮询重试 | 任何跳写都由宿主下一个事件重扫；CodeBuddy 每次全量重扫转录 | `.codebuddy/hooks/stop_token_collect.py:4-9` |
| 进程重启 | 账本与 claim ledger 持久化；Codex 游标在仓库外 state 文件 | `.codex/hooks/codex_token_collect.py:40-48` |
| 截止时间 | `HOOK_DEADLINE_SEC=2.5` < 宿主 `timeout=3` | `.codebuddy/hooks/_token_common.py:81`、`.codebuddy/settings.json:9` |

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 同一事件重复到达 | `merge_store()` 中 `previous = records.get(key)`（`:500-516`） | 已存在则合并而非追加；`branch` 保留首次值 |
| 单窗口多任务 | `foreign_ids()`（`:613-636`） | 请求归属先到先得，旧任务请求不灌入新任务 |
| 并发写同账本 | `file_lock("store:"+path)`（`:485`） | 非阻塞 flock + 0.4s 超时；写失败不记账claims |
| Codex 账本被 checkout 还原 | `ledger_digest()` 变化（`:435-443`） | 清游标重放；幂等合并保证不重复 |
| Hook 超时 | `install_deadline()` SIGALRM → `os._exit(0)`（`:112-140`） | 安全中止，下个事件重试 |
| 宿主管道不关闭 | `read_stdin_json()` 用 `select` 在 0.8s 内解析完整 JSON 即返回（`:153-193`） | 不阻塞到宿主超时 |
| 采集异常 | 四采集器顶层 try/except + `sys.exit(0)` | 仅写 debug 日志，不影响宿主会话 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 修改记录结构：采集器 `records.append({...})` → `normalize_usage()` → 四份同哈希 `_token_common.py` 副本 → `token_report.py` 解包 → [账本契约](../integrations/downstream/token-ledger.md)。
2. 调整时间预算：四个常量（`.codebuddy/hooks/_token_common.py:81-84`）与各 Hook 配置 `timeout=3` 必须匹配。
3. 新增事件：同步 Hook 注册（如 `.codex/hooks.json:23-77`）与采集器白名单（`.codex/hooks/codex_token_collect.py:37`），Cursor 还需同步 `COLLECT_EVENTS` / `PROMPT_EVENTS`（`.cursor/hooks/cursor_token_collect.py:77-78`）。
4. 单测隔离铁律：本地验证须用临时仓库与 `WALLY_TOKEN_CLAIMS` 指向临时文件；禁止提交 `token.json` 与 `/tmp/wally_debug/` 日志。
5. 验证命令：`python3 .codebuddy/hooks/stop_token_collect.py </dev/null` 应在无 `.wally` 时静默退出 0；在 `main` 分支应被门禁拒绝。

字段映射见 [参数组装矩阵](../integrations/topology-and-mapping.md)，账本字段见 [Token 账本模型](domain-models/token-store.md)。
