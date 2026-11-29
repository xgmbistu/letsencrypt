---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/scripts/create_task.py, .codebuddy/hooks/stop_token_collect.py, .codex/hooks/codex_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codebuddy/hooks/_token_common.py, .codebuddy/scripts/token_report.py, Dockerfile]
symbols: [route, create, process_hook, main, sync_task_store, patch_overview]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

全仓提炼五条主干链路：两条同步 SOP 管理链、一条事件驱动采集链、一条人工报告链、一条容器启动链。静态 Grep 在 Hook 事件分发、`subprocess` 调用与 `os.replace` 原子落盘点会断链，下表以符号级条件调用树显式连接投递点与消费入口。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点（存储 / 下游 / 产物） | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | SOP 分支路由与上下文装载 | 同步 Hook | `main()`（`.wally/scripts/sop_context.py:394`） | stdout 的 JSON Hook 输出 / 退出码 3 | [`wf-sop-routing.md`](../business/wf-sop-routing.md) |
| `CC-02` | 绑定规则的任务创建 | 同步 CLI | `create()`（`.wally/scripts/create_task.py:69`） | `.wally/plans/<name>/` 原子落盘 | [`wf-task-bootstrap.md`](../business/wf-task-bootstrap.md) |
| `CC-03` | 用量采集与账本合并 | 事件驱动 | `process_hook()`（`.codex/hooks/codex_token_collect.py:520`） | `token.json` + `token_claims.json` | [`wf-token-collection.md`](../business/wf-token-collection.md) |
| `CC-04` | 回合级报告与 overview 回填 | 同步 CLI | `main()`（`.codebuddy/scripts/token_report.py:430`） | `00-overview.md` 的 TOKEN 标记块 | [`wf-token-report.md`](../business/wf-token-report.md) |
| `CC-05` | 容器镜像启动 | 进程启动 | `ENTRYPOINT`（`Dockerfile:15`） | letsencrypt-auto 进程 | [`wf-docker-image.md`](../business/wf-docker-image.md) |

---

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：SOP 分支路由与上下文装载

```text
Hook 事件 → .wally/scripts/sop_context.py:394 main()
  ├─ [--hook] :406 read_stdin_json() -> payload；非 dict 即 ValueError
  ├─ :409 route(root)
  │    ├─ :88 read(.wally/core/entry.md)
  │    ├─ :90 subprocess.run(git branch --show-current, timeout=3) -> branch
  │    ├─ [无分支] :94-95 raise ValueError("Cannot route SOP without an actual Git branch")
  │    ├─ :98-104 遍历 .wally/plans/*/00-overview.md，BRANCH 正则匹配唯一任务
  │    ├─ [多任务匹配] :106-107 raise ValueError("Multiple SOP tasks match branch")
  │    ├─ [无任务] :108-114 返回引导文案：建分支 + create_task.py
  │    ├─ :116-132 RULES 正则 → core 路径强校验，失败即拒绝回退最新规则
  │    └─ :133-171 phase_link/FILENAMES 校验 → 组装 documents[] → 返回 result
  ├─ [--checkpoint] :416-419 require_confirmation(root, checkpoint_issue(...))
  │    └─ 有缺口 → 写 pending 令牌 → 退出码 3
  └─ [:432-461] 按客户端输出 hookSpecificOutput / additional_context JSON
```

### `CC-02`：绑定规则的任务创建

```text
CLI → .wally/scripts/create_task.py:164 main()
  └─ :171 create(repo_root, name, branch)
       ├─ [name 校验] :71-73 re.fullmatch(\d{4}-\d{2}-\d{2}_[\w.-]+) + strptime
       ├─ [branch 校验] :74-75 拒 main/master/HEAD 与 |`\n\r
       ├─ :83-87 读 install-state.json：翻译未完成 / schema!=2 / steps!=6 即中止
       ├─ :88-94 revision 正则 + 四个绑定 core 文件存在性检查
       ├─ :98-104 扫描既有任务 overview 的 Branch 行，重复分支即中止
       ├─ :105-113 templates() 展开 {{STEPS}}/{{RULE_ROOT}}，替换 overview 占位符
       ├─ :114-115 execution_config() 读取 deploy/it 执行方法 → execution.json
       ├─ :117-146 deploy/it 各阶段写执行状态注解（BLOCKED/PENDING/SKIPPED）
       └─ :148-159 tempfile.TemporaryDirectory 暂存全部文件 → staged.rename(task) 原子暴露
```

### `CC-03`：用量采集与账本合并

```text
Hook 事件 → .codex/hooks/codex_token_collect.py:520 process_hook(payload)
  ├─ :522-524 event ∈ EVENTS 白名单（UserPromptSubmit/SubagentStart/Stop/SubagentStop/Interrupt/SessionEnd）
  ├─ :525-531 read_meta() + identity() 解析 session/thread/parent
  ├─ :533-534 拒绝与 payload.session_id 不一致的显式 transcript_path
  ├─ :535-539 find_repo() → token_work_disabled() → find_task_dir()
  ├─ :542-569 file_lock("codex-state") 内绑定 root_turn → task，写回 state
  ├─ :570 synchronize(state)
  │    ├─ :433-443 task_groups() + ledger_digest() 检测账本被 checkout 还原
  │    ├─ :444 discover_guardians() 只读 SQLite 索引候选并校验身份
  │    ├─ :446-476 scan_transcript() 逐行解析 token_usage_record → normalize_codex_usage()
  │    ├─ :478-486 按 root_turn_id 绑定分组，隐藏任务的记录 deferred
  │    └─ :487-517 sync_task_store(..., require_write=True) + collection 健康状态
  └─ :571 write_json(path, updated) 状态与游标同一次原子写

CodeBuddy 变体 → .codebuddy/hooks/stop_token_collect.py:373 main()
  ├─ :381-393 find_repo → token_work_disabled → find_task_dir
  ├─ :395-404 resolve_transcript()（可信根校验 + IDE index.json 优先）
  ├─ :401-404 .jsonl 走 scan_cli() 否则 scan_ide()
  └─ :406 sync_task_store() → :466 merge_store() → :444 write_json()
```

### `CC-04`：回合级报告与 overview 回填

```text
人工 CLI → .codebuddy/scripts/token_report.py:430 main()
  ├─ :444-451 find_repo() / token_work_disabled()
  ├─ :452-456 find_overview() 按 Branch 行定位任务 overview
  ├─ :458 refresh_codex() → subprocess.run(codex_token_collect.py --refresh-task, timeout=10)
  ├─ :460-469 读 collection 健康状态；账本缺失只写 note，不假定零用量
  ├─ :470 load_requests() 按 started_at + request_id 排序
  ├─ :291 rollup_turns()
  │    ├─ Cursor 直接独占一行（不再求和）
  │    ├─ Codex 按 session/thread/agent_kind/agent_type/root_turn_id 分桶
  │    └─ CodeBuddy 连续同 prompt + 同 session 合并为一行
  ├─ :278-365 render() 生成 TOKEN_USAGE 表格 + render_health()
  └─ :472 patch_overview() 用唯一标记正则替换，count!=1 即抛 RuntimeError
```

### `CC-05`：容器镜像启动

```text
docker run → Dockerfile:15 ENTRYPOINT ["/opt/letsencrypt/letsencrypt-auto"]
  ├─ Dockerfile:1 FROM ubuntu:14.04
  ├─ Dockerfile:5-8 git 安装 + apt 缓存清理
  ├─ Dockerfile:10 git clone letsencrypt → /opt/letsencrypt
  ├─ Dockerfile:11 certonly --help 预热依赖
  └─ Dockerfile:13 EXPOSE 80 443 → 运行时挂载证书卷接收参数
```

---

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

静态搜索在事件分发、`subprocess` 与原子落盘点会断链；下表显式连接投递点与消费入口：

| 投递方符号（`路径:行号`） | 桥接机制（Hook / Subprocess / 原子替换） | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `.claude/settings.json:8` | Hook `Stop` command | `.claude/hooks/claude_token_collect.py:166` `main()` | stdin JSON（`session_id` / `transcript_path` / `cwd`） |
| `.codebuddy/settings.json:8` | Hook `Stop` command | `.codebuddy/hooks/stop_token_collect.py:373` `main()` | stdin JSON（含 `transcript_path` / `session_id`） |
| `.cursor/hooks.json:6,17,24` | Hook `beforeSubmitPrompt` / `afterAgentResponse` / `stop` | `.cursor/hooks/cursor_token_collect.py:200` `main()` | stdin JSON（含 `generation_id` / 累计 token 字段） |
| `.codex/hooks.json:8,28,39,50,61,72` | Hook 六事件 | `.codex/hooks/codex_token_collect.py:520` `process_hook()` | stdin JSON（`hook_event_name` / `transcript_path`） |
| `.codebuddy/scripts/token_report.py:408` | `subprocess.run([sys.executable, collector, --refresh-task, task])` | `.codex/hooks/codex_token_collect.py:603` `refresh_task()` | argv 列表，`timeout=10` |
| `.wally/scripts/sop_context.py:90` | `subprocess.run(["git","-C",root,"branch","--show-current"])` | Git CLI（外部黑盒） | argv 列表，`timeout=3` |
| `.codebuddy/hooks/_token_common.py:449` | `os.replace(temp, path)` 原子落盘 | 下次 Hook 的 `load_store()`（`:456`） | `.tmp.<pid>` 临时文件 → 正式账本 |
| `.cursor/hooks/cursor_token_collect.py:94` | `/tmp/wally_debug/cursor_prompts/*.json` 跨事件暂存 | `:111` `read_stage()` 在带用量的事件回读 | `prompt` / `model` / `started_at` / `conversation_id` |
| `.codex/hooks/codex_token_collect.py:542` | `file_lock("codex-state:"+path)` 串行化会话状态 | `:570` `synchronize()` 同锁内写回 | 会话 JSON（bindings / threads / cursors） |

字段组装与映射细节见 [上下游参数组装矩阵](../integrations/topology-and-mapping.md)，异常到退出码/降级标识的映射见 [错误码字典](../contracts/error-codes.md)。

## 4. 链路维护与验证提示

- 新增链路必须同时更新本页链路索引、符号调用树与桥接表；桥接表中的每个 `subprocess.run`、Hook 事件、`os.replace` 都要有真实 `路径:行号`。
- 静态搜索在事件分发处会断链，排障时从 [入向接口参考](../contracts/api-reference.md) 的事件表反查消费入口。
- 账本字段变形见 [字段映射矩阵](../integrations/topology-and-mapping.md)；失败与降级标识见 [错误码字典](../contracts/error-codes.md)。
