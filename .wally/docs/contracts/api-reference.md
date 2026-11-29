---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [.wally/scripts/create_task.py, .wally/scripts/sop_context.py, .codebuddy/scripts/token_report.py, .claude/settings.json, .codebuddy/settings.json, .codex/hooks.json, .cursor/hooks.json, Dockerfile]
symbols: [main, create, route, process_hook, patch_overview]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口契约全集（CLI / Hook / Container Reference）

本仓不提供 HTTP/RPC/MCP 服务端点，全部入向接口为三类：Python CLI 命令、IDE/CLI Hook 事件、容器 `docker run` 调用。以下逐条列全，禁止以省略式描述跳过任何接口。接口总数少于 20，无需按分组拆子页。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 认证凭据提取 | 无鉴权；所有 CLI/Hook 均为本地进程，信任宿主环境 | 各脚本 `main()` |
| 分支级准入 | `token_work_disabled()` 对 `main/master/release*` 返回 `True`，采集器 no-op | `.codebuddy/hooks/_token_common.py:223-234` |
| 任务归属校验 | `route()` 以 `git branch --show-current` 匹配唯一任务的 Branch 行 | `.wally/scripts/sop_context.py:90-104` |
| 标准成功包络 | CLI：`stdout` 文本 + 退出码 0；Hook：JSON `{"hookSpecificOutput": {...}}` 或 Cursor 的 `{"permission": "allow"}` | `.wally/scripts/sop_context.py:446-461` |
| 标准错误包络 | CLI：`parser.exit(1, "[ERROR] ...")`；Hook：`{}` 或 advisory deny | `.wally/scripts/create_task.py:172-173`、`.wally/scripts/sop_context.py:467-473` |
| 待确认退出码 | `--checkpoint` 有缺口 → 退出码 3，文案含 `CONFIRM SOP <token>` | `.wally/scripts/sop_context.py:416-419,341-345` |

---

## 2. 全量入向接口路由总表（Master Inbound Inventory）

| 分组 | 协议 / 方法 | 精确路径 / Action / Tool / 命令 | 鉴权级别 | 执行模式 | Handler 符号与源码锚点 | 下游调用链落点 |
|---|---|---|---|---|---|---|
| SOP CLI | CLI | `python3 .wally/scripts/create_task.py <name> --branch <b> [--repo-root .]` | 本地进程 + 分支校验 | 同步一次性 | `main()`（`.wally/scripts/create_task.py:164-173`） | `create()` → 任务快照 |
| SOP CLI | CLI | `python3 .wally/scripts/sop_context.py [--repo .]` | 本地进程 | 同步只读 | `main()`（`.wally/scripts/sop_context.py:394-421`） | `route()` → 规则装载 |
| SOP CLI | CLI | `python3 .wally/scripts/sop_context.py --checkpoint implement` | 本地进程 + 检查点 | 同步校验 | `main()`（`:416-419`） | `checkpoint_issue()` |
| SOP CLI | CLI | `python3 .wally/scripts/sop_context.py --checkpoint deploy` | 同上 | 同步校验 | 同上 | 同上 |
| SOP CLI | CLI | `python3 .wally/scripts/sop_context.py --checkpoint it` | 同上 | 同步校验 | 同上 | 同上 |
| SOP CLI | CLI | `python3 .wally/scripts/sop_context.py --hook --client <client> --event <event>` | 本地进程 | Hook 同步 | `main()`（`:405-411,422-461`） | `check_tool()` / `accept_confirmation()` |
| Claude Hook | Hook `Stop` | `python3 "$wally_repo_root/.claude/hooks/claude_token_collect.py"` | 宿主可信 | 事件驱动 | `.claude/settings.json:3-13` → `main()`（`.claude/hooks/claude_token_collect.py:166`） | `sync_task_store()` |
| Claude Hook | Hook `UserPromptSubmit` | `sop_context.py --hook --client claude --event UserPromptSubmit` | 宿主可信 | 事件驱动 | `.claude/settings.json:14-24` | `accept_confirmation()` |
| Claude Hook | Hook `PreToolUse` | `sop_context.py --hook --client claude --event PreToolUse` | 宿主可信 | advisory | `.claude/settings.json:25-37` | `check_tool()` |
| CodeBuddy Hook | Hook `Stop` | `python3 "$CODEBUDDY_PROJECT_DIR/.codebuddy/hooks/stop_token_collect.py"` | 宿主可信 | 事件驱动 | `.codebuddy/settings.json:3-14` → `main()`（`.codebuddy/hooks/stop_token_collect.py:373`） | `sync_task_store()` |
| CodeBuddy Hook | Hook `UserPromptSubmit` | `sop_context.py --hook --client codebuddy --event UserPromptSubmit` | 宿主可信 | 事件驱动 | `.codebuddy/settings.json:15-25` | `accept_confirmation()` |
| CodeBuddy Hook | Hook `PreToolUse` | `sop_context.py --hook --client codebuddy --event PreToolUse` | 宿主可信 | advisory | `.codebuddy/settings.json:26-37` | `check_tool()` |
| Cursor Hook | Hook `beforeSubmitPrompt` | `python3 "$CURSOR_PROJECT_DIR/.cursor/hooks/cursor_token_collect.py"` | 宿主可信 | 事件驱动 | `.cursor/hooks.json:3-13` → `main()`（`.cursor/hooks/cursor_token_collect.py:200`） | `stage_prompt()` |
| Cursor Hook | Hook `afterAgentResponse` | 同采集器 | 宿主可信 | 事件驱动 | `.cursor/hooks.json:14-20` | `build_record()` → `sync_task_store()` |
| Cursor Hook | Hook `stop` | 同采集器 | 宿主可信 | 事件驱动 | `.cursor/hooks.json:21-27` | 同上 |
| Cursor Hook | Hook `sessionStart` | `sop_context.py --hook --client cursor --event sessionStart` | 宿主可信 | 事件驱动 | `.cursor/hooks.json:28-33` | `context_text()` |
| Cursor Hook | Hook `preToolUse` | `sop_context.py --hook --client cursor --event preToolUse`（`failClosed: false`） | 宿主可信 | advisory | `.cursor/hooks.json:34-40` | `check_tool()` |
| Codex Hook | Hook `UserPromptSubmit` | `codex_token_collect.py --repo <root>` | 宿主可信 | 事件驱动 | `.codex/hooks.json:3-12` → `process_hook()`（`.codex/hooks/codex_token_collect.py:520`） | `synchronize()` |
| Codex Hook | Hook `SubagentStart` | 同上 | 宿主可信 | 事件驱动 | `.codex/hooks.json:23-33` | `register_thread()` |
| Codex Hook | Hook `Stop` | 同上 | 宿主可信 | 事件驱动 | `.codex/hooks.json:34-44` | `synchronize()` |
| Codex Hook | Hook `SubagentStop` | 同上 | 宿主可信 | 事件驱动 | `.codex/hooks.json:45-55` | `register_thread()` |
| Codex Hook | Hook `Interrupt` | 同上 | 宿主可信 | 事件驱动 | `.codex/hooks.json:56-66` | `process_hook()` |
| Codex Hook | Hook `SessionEnd` | 同上 | 宿主可信 | 事件驱动 | `.codex/hooks.json:67-77` | `process_hook()` |
| Codex Hook | Hook `PreToolUse` | `sop_context.py --hook --client codex --event PreToolUse` | 宿主可信 | advisory | `.codex/hooks.json:78-88` | `check_tool()` |
| 报告 CLI | CLI | `python3 .codebuddy/scripts/token_report.py [repo] [--branch B] [--overview P]` | 本地进程 | 同步写 overview | `.codebuddy/scripts/token_report.py:430-484` | `patch_overview()` |
| 报告 CLI | CLI | `python3 .codex/scripts/token_report.py [repo]` | 本地进程 | 同步写 overview | `:9-10`、`:430-484` | 同上 |
| 报告 CLI | CLI | `python3 .claude/scripts/token_report.py [repo]` | 本地进程 | 同步写 overview | 同哈希副本 | 同上 |
| 报告 CLI | CLI | `python3 .codex/hooks/codex_token_collect.py --refresh-task <task>` | 本地进程 | 同步回填 | `.codex/hooks/codex_token_collect.py:592-610` | `refresh_task()` |
| 容器 | CLI | `docker build .` / `docker run ... adop/letsencrypt:VERSION -c "command"` | 宿主 Docker 权限 | 构建/运行 | `Dockerfile:1-15`、`README.md:14-30` | `ENTRYPOINT` → letsencrypt-auto |

---

## 3. 逐接口入参/出参精确契约（Endpoint Schemas）

### `[CLI] python3 .wally/scripts/create_task.py <name> --branch <b>`

- **入口与编排链**：`.wally/scripts/create_task.py:164 main()` → `:69 create()`（关联流程：[WF-01](../business/wf-task-bootstrap.md)）。
- **入参字典 / Schema**：

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| `argv[1]` | `name` | `str` | 是 | `\d{4}-\d{2}-\d{2}_[\w.-]+`，日期须真实，不以 `.` 结尾 | 任务目录名 |
| `--branch` | `branch` | `str` | 是 | 非空；禁 `main/master/HEAD`；禁竖线、反引号、换行符（见 `.wally/scripts/create_task.py:74`） | 写入 overview 的 Branch 行 |
| `--repo-root` | `repo_root` | `str` | 否 | `"."` | 仓库根，所有路径经 `resolve()` 校验包含关系 |

- **出参结构**：stdout `Created <task> (SOP 2.0 / <revision>)`，退出码 0（`:160`）。
- **错误分支**：参数/基线/分支冲突 → `parser.exit(1, "[ERROR] ...")`（`:172-173`）。

### `[Hook] sop_context.py --hook --client <client> --event <event>`

- **入口与编排链**：`.wally/scripts/sop_context.py:394 main()` → `:409 route()`（关联流程：[WF-02](../business/wf-sop-routing.md)）。
- **入参字典 / Schema**：

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| stdin JSON | `tool_name` | `str` | Hook 时 | 用于 `tool_kind()` 分类（`:201-207`） | 决定是否触发 edit 拦截 |
| stdin JSON | `tool_input` | `dict|str` | 否 | 字符串时 `json.loads` | 提取 `file_path` / `filePath` / `path` / `patch` |
| stdin JSON | `prompt` | `str` | 否 | `UserPromptSubmit` 事件读取 | 传入 `accept_confirmation()` |
| `--client` | client | `str` | 否 | `codex|codebuddy|cursor|claude`（默认 `codex`） | 决定输出 JSON 结构 |
| `--event` | event | `str` | 否 | 默认 `PreToolUse` | 决定 `pre_tool` 分支 |

- **出参结构**：Cursor 为 `{"continue":true,...}` / `{"permission":"allow"|"deny"}` / `{"additional_context":...}`；其余为 `{"hookSpecificOutput": {"hookEventName": ..., "additionalContext"|"permissionDecision"...}}`（`:446-461`）。
- **错误分支**：任何异常在 `--hook` 模式打印 `{}` 并退出 0，绝不阻断宿主（`:467-473`）。

### `[CLI] python3 .codebuddy/scripts/token_report.py [repo]`

- **入口与编排链**：`.codebuddy/scripts/token_report.py:430 main()` → `:472 patch_overview()`（关联流程：[WF-04](../business/wf-token-report.md)）。
- **入参字典 / Schema**：

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| `argv[1]` | `repo` | `str` | 否 | `CODEBUDDY_PROJECT_DIR` / `CLAUDE_PROJECT_DIR` / `CURSOR_PROJECT_DIR` / cwd | 仓库定位起点 |
| `--branch` | `branch` | `str` | 否 | `git_branch(repo)` | 定位 overview |
| `--overview` | `overview` | `str` | 否 | `find_overview()` | 直接指定 overview 路径 |

- **出参结构**：stdout `[OK] Token rollup: <turns> conversation turns, model requests <n>, observed <total> tokens, <credit> credit → <overview>`（`:479-484`）。
- **错误分支**：无 `.wally` → `[ERROR] Cannot find the .wally directory`，退出 1；无 overview → 退出 1；禁用分支 → `[SKIP]`，退出 0。

### `[Container] docker run ... adop/letsencrypt:VERSION -c "command"`

- **入口与编排链**：`README.md:17-30` → `Dockerfile:15 ENTRYPOINT` → letsencrypt-auto（关联流程：[WF-05](../business/wf-docker-image.md)）。
- **入参字典 / Schema**：

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| `-p` | `80:80` / `443:443` | `str` | 是（standalone） | 见 `README.md:18-19` | ACME HTTP/TLS 质询端口 |
| `-v` | `<store-path>:/etc/letsencrypt` | `str` | 是 | `README.md:19-20,30` | 证书持久化卷 |
| `--net` | `<network-name>` | `str` | 否 | `README.md:21` | 容器网络 |
| `-c` | `command` | `str` | 是 | `letsencrypt-auto certonly --standalone -d ${DOMAIN_NAME} ...`（`:28`） | 追加到 ENTRYPOINT 的 argv |

- **出参结构**：证书写入 `/etc/letsencrypt`；stdout 为 letsencrypt-auto 输出。
- **错误分支**：占位符未替换、卷未挂载、域名未解析均导致运行失败；无仓内自动重试。

错误码、异常类型与降级标识见 [错误码字典](error-codes.md)，环境变量与配置键见 [配置手册](configuration.md)。

## 4. 接口变更核验清单

- 新增或删除入向接口：同步本页总表与逐接口 Schema、对应组件架构页、[错误码字典](error-codes.md) 和 Hook 注册配置（如 `.codex/hooks.json:3-77`）。
- 修改 CLI 参数：`.wally/scripts/create_task.py:164-169` 的 argparse 定义、`.wally/scripts/sop_context.py:394-401` 的参数解析、`.codebuddy/scripts/token_report.py:430-435` 三处需保持一致。
- 修改 Hook payload 字段：[字段映射矩阵](../integrations/topology-and-mapping.md) 与四采集器的 `records.append` 组装点必须同步；容器参数占位符见 [容器镜像工作流](../business/wf-docker-image.md)。
