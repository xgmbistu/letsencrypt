---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [.wally/scripts/create_task.py, .wally/scripts/sop_context.py, .codebuddy/hooks/_token_common.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, .codebuddy/hooks/stop_token_collect.py]
symbols: [create, route, checkpoint_issue, require_confirmation, merge_store, normalize_codex_usage, patch_overview]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md]
---

# 错误码、异常传播与降级标识字典

本仓无数字错误码枚举，全部错误以 `ValueError` / `RuntimeError` / `OSError` / `LockTimeout` 文本字面量与 CLI 退出码表达；采集侧另有 `partial` / `missing` / `unsupported` / `pending` 健康标识与 `note` 文案。以下只记录源码真实存在的字面量，严禁虚构编号。

## 1. 异常捕获与协议状态映射规则

| 边界位置（`路径:行号`） | 捕获的内部异常类型 | 映射后的对外状态码 / 错误结构 | 是否阻断写盘或重试 |
|---|---|---|---|
| `create_task.main()`（`.wally/scripts/create_task.py:170-173`） | `OSError` / `ValueError` / `KeyError` | `parser.exit(1, "[ERROR] " + str(error))` | 阻断任务创建，无写入 |
| `sop_context.main()`（`.wally/scripts/sop_context.py:410-411`） | `OSError` / `ValueError` / `subprocess.SubprocessError` | `error = "SOP context warning: " + str(exc)` | 非 Hook 模式退出 1；Hook 模式降级为 advisory 文案 |
| `sop_context.main()` 检查点（`:416-419`） | 缺口存在 | 退出码 `3` + `CONFIRM SOP <token>` 文案 | 阻断实现/部署/IT，等待用户逐字确认 |
| `__main__` Hook 守卫（`:467-473`） | 任意 `Exception` | `--hook` 打印 `{}` 并 `sys.exit(0)` | 不阻断宿主；非 Hook 退出 1 |
| `merge_store()`（`.codebuddy/hooks/_token_common.py:539-541,660-662`） | `LockTimeout` | 返回 `None`；`require_write=True` 时抛 `LockTimeout` | 本事件跳写，下个事件重试 |
| `record_claims()`（`:599-602`） | `LockTimeout` / `OSError` | 仅写 debug 日志 | 不影响本次账本合并 |
| 四采集器顶层 | 任意 `Exception` | 记日志 + `sys.exit(0)` | 不阻断 IDE 会话 |

---

## 2. 对外接口与领域层错误全表

| 错误码 / 异常类型 / 关键错误前缀 | 状态码 | 产出函数与精确源码行（`路径:行号`） | 精确触发条件 | 调用方或排障处置动作 |
|---|---|---|---|---|
| `task name must be YYYY-MM-DD_title without path separators` | CLI 1 | `.wally/scripts/create_task.py:72` | 任务名正则不匹配或末尾为 `.` | 改为 `YYYY-MM-DD_title` 格式 |
| `supply the actual non-default task branch` | CLI 1 | `:75` | 分支空 / 含竖线反引号换行 / 为 `main|master|HEAD` | 先切到非默认任务分支 |
| `execution configuration escapes repository` | CLI 1 | `:30` | `.wally/config.json` 解析后越出仓库根 | 修正配置路径，禁止符号链接逃逸 |
| `broken execution configuration link` | CLI 1 | `:32` | 配置是断链符号链接 | 修复或删除链接 |
| `invalid execution configuration schema` | CLI 1 | `:40` | `schema != 1` 或非 dict | 恢复 schema 1 配置 |
| `invalid execution method: <phase>` | CLI 1 | `:45` | deploy/it 字段类型非法 | 修正 `command`/`guide` 等为字符串 |
| `invalid execution readiness: <phase>` | CLI 1 | `:47` | `readiness` 不在 `None/pending/ready` | 使用合法枚举值 |
| `invalid execution gaps: <phase>` | CLI 1 | `:50` | `gaps` 非字符串数组 | 修正为字符串数组 |
| `ready execution method requires a command or guide: <phase>` | CLI 1 | `:52` | `readiness=ready` 但 command/guide 均空 | 补执行方法或改回 pending |
| `finish pending project translations before creating a new task` | CLI 1 | `:85` | `translation_sources` 非空 | 先完成项目翻译 |
| `upgrade SOP initialization before creating six-phase tasks` | CLI 1 | `:87` | `schema != 2` 或 `steps != 6` | 重新初始化安装态 |
| `invalid SOP revision` | CLI 1 | `:90` | revision 非 16 位 hex | 恢复有效 revision |
| `missing bound SOP rule: <filename>` | CLI 1 | `:94` | 四个绑定 core 文件任一缺失 | 补齐绑定版本快照 |
| `task already exists: <name>` | CLI 1 | `:97` | 同名任务目录已存在 | 换任务名或复用已有任务 |
| `branch already belongs to task: <name>` | CLI 1 | `:104` | 分支已绑定另一任务 | 解绑或换分支 |
| `new task templates must retain all six phases` | CLI 1 | `:58` | `steps != 6` | 保留六阶段模板 |
| `missing bound overview template` | CLI 1 | `:107` | 模板缺少 `00-overview.md` | 补齐模板 |
| `task appeared while preparing: <name>` | CLI 1 | `:158` | 暂存期间并发出现同名任务 | 重试创建 |
| `Cannot route SOP without an actual Git branch; resolve Git state first.` | CLI 1 | `.wally/scripts/sop_context.py:95` | `git branch --show-current` 为空 | 先切到明确分支 |
| `Multiple SOP tasks match branch <b>` | CLI 1 | `:107` | 多个任务 Branch 行相同 | 解绑重复任务 |
| `Historical task is missing its compat/v1 policy snapshot` | CLI 1 | `:121` | 历史任务无 compat 快照 | 补齐快照或显式迁移 |
| `Invalid bound SOP Rules path; do not use the latest rules as a fallback.` | CLI 1 | `:132` | core 路径正则不匹配 | 修正 overview 的 SOP Rules 行 |
| `Missing current phase section in task overview` | CLI 1 | `:51` | 无 `## Current phase` / `## 当前步骤` 段 | 补齐 overview |
| `Missing current phase file link in task overview` | CLI 1 | `:58` | Current phase 段无 `./xxx.md` 链接 | 补齐阶段链接 |
| `Current phase number and file link disagree` | CLI 1 | `:142` | 阶段号与链接文件名不一致 | 修正二者一致 |
| `invalid or missing Core export markers: <marker>` | CLI 1 | `:32,35` | 导出标记缺失/重复/顺序错误/空内容 | 修复 Core 文件标记 |
| `Invalid SOP confirmation state` | 令牌拒绝 | `:300,304,308` | 确认状态结构非法 | 修复 `.wally/local/sop-confirmations.json` |
| `Invalid pending SOP confirmation` | 令牌拒绝 | `:305` | pending 项字段缺失或 checkpoint 非法 | 重新触发检查点生成令牌 |
| `SOP context warning: ...` | CLI 1 / Hook advisory | `:411,431` | 路由阶段异常 | 按文案修复 Git/文件状态 |
| `SOP checkpoint failed: ...` | CLI 1 | `:473` | 非 Hook 模式未捕获异常 | 按堆栈修复 |

---

## 3. 下游错误码 → 本仓错误翻译矩阵（Downstream Error Translation）

| 下游系统 | 下游原始错误码 / 条件 | 本仓拦截位置（`路径:行号`） | 翻译后的本仓错误码 / 降级返回值 |
|---|---|---|---|
| token 账本 | `flock` 0.4s 未获取 | `.codebuddy/hooks/_token_common.py:424-428,539-541` | `LockTimeout` → `merge_store()` 返回 `None` → 非严格模式 `(0,0,0,skipped)` |
| token 账本 | `strict=True` 且账本非预期结构 | `:486-489` | `ValueError("invalid token store: <path>")` |
| token 账本 | claim ledger 写失败 | `:601-602` | `skip claims: lock timeout` / `claim ledger write failed` debug 日志，账本仍写成功 |
| Git CLI | `returncode != 0` 或超时（1s/3s） | `.codebuddy/hooks/_token_common.py:253-254`、`.wally/scripts/sop_context.py:93-95` | 采集端回退第二条命令最终 `""`；SOP 路由抛 `Cannot route SOP without an actual Git branch` |
| Codex rollout | 计数非 int / 负数 / 不一致 | `.codex/hooks/codex_token_collect.py:130-145` | `ValueError("invalid token counter: <name>")` / `missing counter: <name>` / `inconsistent token counters` → 记 `bad_lines` 跳过 |
| Codex rollout | `session_id` 不匹配 | `:231-232` | `ValueError("session identity mismatch")` → 跳过该行 |
| Codex rollout | 缺 `response_id`/`turn_id`/`root_turn_id` | `:235-236` | `ValueError("missing request identity")` |
| Codex SQLite | `sqlite3.Error` / `OSError` / 锁定 | `:374-375` | `index_unavailable:<ExceptionName>` 加入 `health.issues`，状态降为 `partial` |
| Codex 任务绑定 | 任务目录被 checkout 隐藏 | `:423-424` | `OSError("bound task is unavailable: <task>")` |
| Codex 回填 | 绑定会话缺失 | `:588-589` | `OSError("Codex runtime bindings are missing; snapshot could not be refreshed")` |
| overview 标记 | 标记缺失或不唯一 | `.codebuddy/scripts/token_report.py:422-426` | `RuntimeError("<path> missing Token marker")` / `Token marker is not unique` → overview 不修改 |

---

## 4. 后台异步任务失败与优雅降级标识表（`degraded` / `reason` Literals）

| 标识字符串字面量 | 产出位置（`路径:行号`） | 触发条件 | 系统自动兜底行为 |
|---|---|---|---|
| `SOP context: task=...; rules=...; phase=...` | `.wally/scripts/sop_context.py:432-434` | Hook `PreToolUse` 且有有效路由 | advisory 提示显式运行 `--checkpoint`，非执行证据 |
| `SOP checkpoint ready (prerequisites satisfied or exception explicitly confirmed). This is not evidence of execution or a passed test.` | `:418` | 检查点无缺口或令牌已批准 | 允许继续，但不代表门禁通过 |
| `SOP user confirmation required: ...` | `:338-345` | 检查点有缺口且未批准 | 要求用户逐字回复 `CONFIRM SOP <token>` |
| `SOP confirmation is unknown or stale; rerun the checkpoint and request a new confirmation. No authorization was recorded.` | `:366` | 令牌不匹配/过期 | 不记录授权，需重试 |
| `No development task is bound. This is informational, not a blocker for consultation or repository operations.` | `.wally/scripts/sop_context.py:440-441` | 非 Hook 且错误含 `No SOP task for branch` | 咨询/仓库操作继续，开发任务被阻断 |
| `skip: token collect disabled on branch=<b>` | `.codebuddy/hooks/stop_token_collect.py:388`、`.cursor/hooks/cursor_token_collect.py:218` | `main/master/release*` | 采集器 no-op，不写账本 |
| `skip merge: lock timeout <path>` | `.codebuddy/hooks/_token_common.py:540` | 账本锁超时 | 下个事件重试 |
| `Codex backfill is incomplete; values include saved usage only.` | `.codebuddy/scripts/token_report.py:411` | Codex 回填子进程非 0 | 保留已持久化用量，报告写 note |
| `Codex backfill is incomplete or timed out; values include saved usage only.` | `:413` | 回填超时 | 同上 |
| `Usage ledger missing or unreadable; do not assume zero usage.` | `:469` | 账本缺失/损坏 | 报告写空表与健康 note，不声称零用量 |
| `Codex collection status: not registered; usage cannot be assumed complete or zero.` | `:394` | `collection.codex.sessions` 为空 | 报告提示不可假定完整或零 |
| `No usage records collected; this does not mean complete zero usage.` | `:398` | `requests` 为空 | 报告空表 + 提示 |
| `Guardian discovery is incomplete or unverified; the snapshot may omit internal approval usage.` | `:392` | `guardian_discovery.status != "ok"` | 报告提示可能遗漏审批用量 |
| `status: ok / partial / missing / unsupported / pending` | `.codex/hooks/codex_token_collect.py:472-474,503-505` | 扫描结果不同 | 写入 `collection.codex.sessions` 健康块 |
| `index_missing` / `budget` / `candidate_metadata_unavailable` / `candidate_identity_unverified` / `index_unavailable:*` | `.codex/hooks/codex_token_collect.py:341-386` | guardian 发现各失败分支 | `health.issues` 去重后报告 |
| `[SKIP] Token rollup is disabled for branch <b>` | `.codebuddy/scripts/token_report.py:450` | 报告在禁用分支执行 | 退出 0，不修改 overview |

排障决策树见 [排障 Runbook](../operations/runbook-and-observability.md)，字段契约见 [令牌账本](../integrations/downstream/token-ledger.md)。
