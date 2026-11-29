---
kind: component
scope: wally-sop-cli
status: draft
origin: generated
source_paths: [.wally/scripts/create_task.py, .wally/scripts/sop_context.py, .wally/versions/3f84e7245abcc75d/core/workflow.md, .wally/versions/3f84e7245abcc75d/core/gates.md, .wally/config.json, .wally/install-state.json]
symbols: [create, main, route, context_text, checkpoint_issue, require_confirmation, execution_config]
upstream: [INDEX.md, architecture/index.md]
downstream: [business/wf-task-bootstrap.md, business/wf-sop-routing.md, contracts/configuration.md]
---

# `wally-sop-cli`（SOP 任务创建与分支路由 CLI 组件）

本组件是 SOP 2.0 的唯一可执行入口，包含两个无构建步骤的 Python 脚本：`create_task.py` 负责一次性创建绑定不可变规则的任务快照，`sop_context.py` 负责每次 Hook/CLI 调用时按当前 Git 分支装载真实规则、执行检查点并输出客户端协议。两者都不执行 Deploy/IT 命令，只读配置与路由。

## 1. 入口与子命令分发表

| CLI 子命令 / Hook 模式 | 挂载入口函数 | 源码锚点（`路径:行号`） | 核心交互闭环 | 历史兼容/未挂载备注 |
|---|---|---|---|---|
| `create_task.py <name> --branch <b> [--repo-root .]` | `main()` → `create()` | `.wally/scripts/create_task.py:164-173`、`:69-161` | 校验 name/branch → 展开绑定模板 → 临时目录暂存 → 原子 rename | `--repo-root` 默认 `.`，不做 Git 操作（`:160`） |
| `sop_context.py [--repo .]` | `main()` → `route()` | `.wally/scripts/sop_context.py:394-421`、`:87-173` | 打印全量 `context_text()` 供 Agent 读取 | 非 Hook 模式遇路由错误退出码 1 |
| `sop_context.py --checkpoint implement|deploy|it` | `checkpoint_issue()` → `require_confirmation()` | `.wally/scripts/sop_context.py:416-419`、`:260-345` | 满足先决条件退出 0；有缺口写 pending 令牌退出 3 | 返回文案明确「不是执行证据」 |
| `sop_context.py --hook --client <codex|...> --event <事件>` | `check_tool()` / `accept_confirmation()` | `.wally/scripts/sop_context.py:422-461`、`:369-391`、`:348-366` | 按客户端输出 `hookSpecificOutput` / `additional_context` JSON | Hook 内任意异常吞掉并返回 `{}`（`:467-473`） |

## 2. 核心符号与精确规则表

```text
.wally/scripts/create_task.py:69 create(root, name, branch)
  ├─ [guard: name] :71-73 re.fullmatch(r"\d{4}-\d{2}-\d{2}_[\w.-]+") + datetime.strptime
  ├─ [guard: branch] :74-75 拒空 / |`\n\r / main|master|HEAD
  ├─ [guard: state] :83-87 translation_sources 空 + schema==2 + steps==6
  ├─ [guard: rules] :88-94 revision 为 16 位 hex + 四个 core 文件存在
  ├─ [guard: unique] :98-104 既有 overview 的 Branch 行不得重复
  ├─ [transform] :105-113 templates() 展开 {{STEPS}}/{{RULE_ROOT}} 并替换标题/日期占位
  ├─ [config] :114-115 execution_config() 读取 .wally/config.json → execution.json
  ├─ [annotation] :117-146 deploy/it 写 BLOCKED/PENDING/SKIPPED 执行状态
  └─ [atomic] :148-159 tempfile + staged.rename(task)

.wally/scripts/sop_context.py:394 main()
  ├─ [--hook] :406-411 json.load(stdin) + route(root)
  ├─ :409 route() → :90 git branch --show-current (timeout=3)
  ├─ :98-104 BRANCH 正则唯一匹配任务；:116-132 RULES 路径强校验
  ├─ :133-143 phase 与 phase_link 交叉校验，不一致即拒实现
  ├─ :152-171 按角色装载 workflow/gates/interaction/profile/phase/_rules/knowledge/clarify
  └─ :176-198 context_text(compact) 组装输出，时间日志段在 compact 模式被裁掉（:187）
```

| 精确规则（源码字面） | 代码值 / 行为 | 源码位置 |
|---|---|---|
| 任务名正则 | `\d{4}-\d{2}-\d{2}_[\w.-]+` 且不以 `.` 结尾 | `.wally/scripts/create_task.py:71-72` |
| 绑定规则路径正则 | `\.wally/versions/[0-9a-f]{16}/core` | `.wally/scripts/sop_context.py:131` |
| revision 正则 | `[0-9a-f]{16}` | `.wally/scripts/create_task.py:89` |
| 模板阶段数 | `steps != 6` 即拒绝 | `.wally/scripts/create_task.py:57-58` |
| Hook 截止提示 | `SOP context: task=...; rules=...; phase=...` | `.wally/scripts/sop_context.py:432-434` |
| 检查点映射 | `01/02/03 → implement`、`04 → deploy`、`05 → it` | `.wally/scripts/sop_context.py:390` |
| 确认令牌正则 | `CONFIRM SOP ([0-9a-f]{12})` | `.wally/scripts/sop_context.py:352-354` |
| 令牌生成 | `secrets.token_hex(6)`（12 位 hex） | `.wally/scripts/sop_context.py:334` |
| 工具分类 | `tool_kind()` 把 Write/Edit 归 `edit`，Bash/Shell 归 `shell` | `.wally/scripts/sop_context.py:201-207` |
| 被动文档白名单 | `parts[0] == ".wally" and parts[1] != "docs"` 即排除 | `.wally/scripts/sop_context.py:232-233` |

## 3. 任务状态机与执行方法判定

```mermaid
stateDiagram-v2
    [*] --> Created: create_task 原子落盘
    Created --> Clarify: route 匹配 branch
    Clarify --> Plan: 01 完成
    Plan --> Implement: 02 完成 + checkpoint
    Implement --> Deploy: 03 完成
    Deploy --> IT: 04 完成或 SKIPPED
    IT --> Review: 05 完成或 SKIPPED
    Review --> [*]: 06 完成
    Implement --> PendingConfirm: checkpoint 有缺口
    PendingConfirm --> Implement: 令牌匹配
```

`method_configured()` 定义「pending setup guides 不算执行方法」：仅当 `readiness != "pending"` 且 `command`/`guide` 至少一个非空才算已配置（`.wally/scripts/create_task.py:20-23`）。`.wally/config.json:3-26` 当前 deploy 与 it 均为 `readiness: pending` 且 `gaps` 非空，因此任务创建时写 `BLOCKED` 而非自动 `SKIPPED`（`.wally/scripts/create_task.py:120`）。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 修改模板占位符或阶段数：先改 `.wally/versions/<revision>/plans-template/*`（`.wally/scripts/create_task.py:105-113` 读取），再同步 `templates()` 中 `{{STEPS}}` / `{{RULE_ROOT}}` 替换逻辑，最后核对 `00-overview.md` 的 Branch / Created 行替换（`:111-113`）。
2. 修改路由正则：`BRANCH` / `RULES` / `PHASE` 三个常量必须同步（`.wally/scripts/sop_context.py:19-21`），且 `.wally/scripts/create_task.py:102` 的 Branch 正则与 `.codebuddy/scripts/token_report.py:100` 的 find_overview 正则都要同步；否则任务创建、路由、报告三处失配。
3. 修改确认机制：`require_confirmation()` / `accept_confirmation()` / `confirmation_state()` / `save_confirmation_state()` 四处联动（`.wally/scripts/sop_context.py:293-366`），fingerprint 由 scope+evidence 计算（`:287-288`），改动后旧 pending 令牌必须失效。
4. 修改路径安全：两处 `is_relative_to()` 实现保持一致（`.wally/scripts/create_task.py:11-17`、`.wally/scripts/sop_context.py:62-68`），保持 Python 3.7 兼容，不改用 `Path.is_relative_to`。
5. 验证命令：`python3 .wally/scripts/sop_context.py --repo .` 观察路由输出；`python3 .wally/scripts/create_task.py --help` 验证参数解析。当前分支 `chore/wally-init-20261129-c32026` 未绑定任务，路由返回引导文案而非执行许可。

配置键与降级策略见 [配置手册](../contracts/configuration.md)，任务创建流程见 [任务创建工作流](../business/wf-task-bootstrap.md)。
