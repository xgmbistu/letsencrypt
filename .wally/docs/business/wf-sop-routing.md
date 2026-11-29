---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .wally/core/scope.md, .wally/versions/3f84e7245abcc75d/core/workflow.md, .wally/config.json, .codex/hooks.json]
symbols: [main, route, current_section, phase_link, checkpoint_issue, require_confirmation, accept_confirmation, check_tool]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/sop-task.md, contracts/error-codes.md]
---

# `WF-02` · SOP 分支路由与门禁检查点

每次 IDE/CLI Hook 事件或人工 CLI 调用都会触发一次路由：脚本以当前 Git 分支为主键定位唯一任务，校验绑定规则路径与阶段一致性，装载真实规则文件；在 Implement/Deploy/IT 前还需显式执行检查点，缺口通过一次性令牌授权例外，绝不自动把缺口判为通过。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: Hook UserPromptSubmit/PreToolUse/UserPromptSubmit-like → .wally/scripts/sop_context.py:394 main()
  ├─ [1. 请求分类] :437-442 非 Hook 模式注入 .wally/core/scope.md 前缀
  ├─ [2. payload] :405-411 --hook 时 json.load(stdin)，非 dict → ValueError
  ├─ [3. 路由] :409 route(root)
  │    ├─ :88 read(.wally/core/entry.md)
  │    ├─ :90-93 git branch --show-current（subprocess.run, timeout=3）
  │    ├─ [无分支] :94-95 raise ValueError
  │    ├─ :97-104 遍历 .wally/plans/*/00-overview.md → BRANCH 正则唯一匹配
  │    ├─ [多匹配] :106-107 raise ValueError("Multiple SOP tasks match branch")
  │    ├─ [无匹配] :108-114 文案引导建分支 + create_task.py（不执行）
  │    ├─ :116-132 RULES 正则 + 绑定路径正则强校验
  │    ├─ :133-136 current_section() + PHASE 正则
  │    ├─ :138-143 phase_link() 与 FILENAMES 交叉校验
  │    └─ :144-171 装载 workflow/gates/interaction/profile/phase/_rules/knowledge/clarify
  ├─ [4. 检查点] :416-419 require_confirmation(root, checkpoint_issue(..., args.checkpoint))
  │    └─ 有缺口 → require_confirmation 写 pending 令牌 → 退出码 3
  └─ [5. 协议输出] :422-461
       ├─ UserPromptSubmit → accept_confirmation(payload.prompt) 回执
       ├─ PreToolUse → check_tool(payload) 返回 deny/allow
       └─ 按 client 输出 cursor / codex/claude/codebuddy JSON 结构
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 分支获取 | `route()`（`.wally/scripts/sop_context.py:87-95`） | `git.returncode != 0` 或 `stdout.strip() == ""` | `branch=""` → `raise ValueError("Cannot route SOP without an actual Git branch")` | 路由中止 |
| 任务匹配 | `route()`（`:96-107`） | `len(matches) != 1` | 多匹配报错；零匹配返回引导文案（非异常） | 无副作用 |
| 历史任务 | `route()`（`:116-129`） | 无 RULES 行 → 找 `.wally/compat/v1/` 快照；缺快照即 `ValueError` | 返回 `legacy=True`、`phase="legacy"` | 只读 compat 目录 |
| 绑定规则校验 | `route()`（`:130-132`） | `not re.fullmatch(r"\.wally/versions/[0-9a-f]{16}/core", core)` | `raise ValueError("Invalid bound SOP Rules path; do not use the latest rules as a fallback.")` | 阻断实现 |
| 阶段一致性 | `route()`（`:140-143`） | `not filename.startswith(phase+"-")` 或 role 不在 `FILENAMES` 或 `Path(filename).name != filename` | `raise ValueError("Current phase number and file link disagree")` | 阻断实现 |
| 规则目录边界 | `route()`（`:156-165`） | rules_root 为符号链接 / 解析后越界 / 文件符号链接 | 抛对应 `ValueError` | 阻断实现 |
| Implement 检查点 | `checkpoint_issue()`（`:267-274`） | `not done` 或 `actual.strip() == template.strip()` | gap 文案：`01-clarify.md is still an empty template` 等 | 生成 fingerprint |
| Deploy/IT 检查点 | `checkpoint_issue()`（`:276-284`） | `not method_configured(method)` | gap 文案：`DEPLOY has no configured command or guide ready for execution` | 生成 fingerprint |
| Fingerprint | `checkpoint_issue()`（`:287-288`） | `sha256(json.dumps([scope, evidence], sort_keys=True))` | 绑定 scope+evidence，证据变化即失效 | 写入 pending 项 |
| 令牌校验 | `accept_confirmation()`（`:352-366`） | `pending["fingerprint"] == issue["fingerprint"]` 且 scope 一致 | 写入 `approved` 并删除 pending；否则返回「unknown or stale」 | 修改 `.wally/local/sop-confirmations.json` |
| 工具拦截判定 | `check_tool()`（`:369-391`） | `tool_kind(payload) != "edit"` 或全部路径为 passive doc 或全在任务目录内 | 任一满足即不产生拦截 | 返回空串 |

## 3. 能力状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> Routed: route 成功
    Routed --> Compact: --hook + 非 PreToolUse
    Routed --> Checkpoint: --checkpoint
    Checkpoint --> Ready: 无缺口
    Checkpoint --> PendingConfirm: 有缺口 + 写令牌
    PendingConfirm --> Approved: CONFIRM SOP 令牌匹配
    PendingConfirm --> PendingConfirm: 令牌不匹配/过期
    Ready --> [*]
    Approved --> [*]
```

- **不可违反的业务不变量**：检查点返回码 `3` 表示等待确认，必须由用户在聊天中**逐字**发送 `CONFIRM SOP <token>`，Agent 不得代为发送或编辑确认状态文件（`.wally/scripts/sop_context.py:341-345`）。确认只放行缺口，不把未验证工作标记为通过（`:345`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 确认状态文件非法 | `confirmation_state()`（`:298-308`） | 抛 `ValueError("Invalid SOP confirmation state")`；`require_confirmation` 返回「状态无法验证，不得继续」 |
| 确认写入中途失败 | `save_confirmation_state()`（`:311-323`） | 写临时文件 + `replace`；finally 清理临时文件；异常转为「未获授权」文案 |
| Hook 任意异常 | `main()` 外层（`:430-431`）与 `__main__`（`:467-473`） | `--hook` 模式打印 `{}` 并 `sys.exit(0)`，绝不阻断宿主；非 Hook 模式退出 1 |
| 无任务路由 | `route()` 无匹配（`:108-114`） | 返回引导文案；非 Hook 模式 `main()` 打印并退出 1 |
| 历史任务无快照 | `route()`（`:120-121`） | `raise ValueError("Historical task is missing its compat/v1 policy snapshot")` |
| 工具名识别 | `tool_kind()`（`:201-207`） | 仅 Write/Edit/MultiEdit 类归 `edit`；Shell/MCP 为 advisory，不拦截 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 修改路由正则：`BRANCH` / `RULES` / `PHASE`（`.wally/scripts/sop_context.py:19-21`）必须与 `.wally/scripts/create_task.py:102`、`.codebuddy/scripts/token_report.py:100` 同步。
2. 修改阶段映射：`FILENAMES`（`:22-23`）与 `checkpoint_issue()` 的阶段→检查点映射（`:390`）需同步；新增阶段必须同时更新六阶段常量与模板。
3. 修改确认机制：`require_confirmation` / `accept_confirmation` / `confirmation_state` / `save_confirmation_state`（`:293-366`）四处联动；fingerprint 算法（`:287-288`）变更会使所有 pending 令牌失效。
4. 修改 Hook 输出：`.codex/hooks.json:16,82`、`.cursor/hooks.json:10,30,36`、`.claude/settings.json:18,30` 的 `--event` 值必须与 `main()` 的事件分支（`:422-461`）一致。
5. 验证命令：`python3 .wally/scripts/sop_context.py --repo .` 观察当前分支路由；`--checkpoint implement` 验证缺口提示。当前分支无绑定任务，应返回引导文案。

错误文案与退出码见 [错误码字典](../contracts/error-codes.md)，门禁规则见 [配置与开关手册](../contracts/configuration.md)。
