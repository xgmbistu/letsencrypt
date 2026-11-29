---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [Dockerfile, .wally/scripts/create_task.py, .wally/scripts/sop_context.py, .codebuddy/hooks/_token_common.py, .codebuddy/scripts/token_report.py, .wally/config.json, .wally/versions/3f84e7245abcc75d/core/workflow.md]
symbols: [create, route, sync_task_store, rollup_turns, method_configured]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

本仓面向三类触发角色：容器使用者通过 `docker run` 申请证书，开发者通过 SOP CLI 创建并推进六阶段任务，IDE/CLI 宿主通过 Hook 事件驱动用量采集与路由。业务闭环收敛为两个域——「letsencrypt 镜像交付」与「SOP 任务与用量治理」，二者共享的唯一事实源是任务目录 `.wally/plans/<task>/`。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源 (Actors & Triggers)"]
        User["容器使用者 (docker run)"]
        Dev["开发者 (create_task.py)"]
        Host["IDE / CLI 宿主 (Hook)"]
    end
    subgraph domains ["业务能力域"]
        D1["镜像交付 (DOM-01)"]
        D2["任务治理 (DOM-02)"]
        D3["用量审计 (DOM-03)"]
    end
    subgraph comps ["支撑组件与下游"]
        C1["SOP 路由 (sop_context.py)"]
        C2["采集底座 (_token_common.py)"]
        C3["报告渲染 (token_report.py)"]
    end
    User --> D1
    Dev --> D2
    Host --> D2
    Host --> D3
    D2 --> C1
    D3 --> C2
    D3 --> C3
    D1 --> C1
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入/配额约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | letsencrypt 镜像交付 | 提供可运行的 ACME 客户端容器，处理 80/443 端口与证书卷挂载 | 容器镜像层 | `Dockerfile:1-15` | `ENTRYPOINT` 必须指向已克隆的 letsencrypt-auto（`:15`） | [业务总表](../business/index.md) |
| `DOM-02` | SOP 任务治理 | 创建绑定不可变规则的任务、按分支路由、执行三类检查点与例外授权 | `SopTask`、`InstallState` | `.wally/scripts/create_task.py:69-161`、`.wally/scripts/sop_context.py:87-173` | 任务名须 `YYYY-MM-DD_title`、分支禁默认分支（`:71-75`） | [业务总表](../business/index.md) |
| `DOM-03` | 用量审计与合规 | 跨四客户端采集 token 用量、按请求去重、按回合聚合渲染报告 | `TokenLedger`、`ClaimLedger`、`CodexState` | `.codebuddy/hooks/_token_common.py:639-666`、`.codebuddy/scripts/token_report.py:278-365` | `main/master/release*` 禁采集（`:223-234`）；未配置采集不等于零用量 | [业务总表](../business/index.md) |

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口（路由 / 定时器 / 命令） | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 绑定规则的任务创建 | `python3 .wally/scripts/create_task.py <name> --branch <b>`（`.wally/scripts/create_task.py:164-173`） | `main → create → execution_config → templates → 临时目录 rename` | 无任务 → 任务目录落盘 | [`wf-task-bootstrap.md`](../business/wf-task-bootstrap.md) |
| `WF-02` | SOP 分支路由与门禁 | Hook `UserPromptSubmit` / `PreToolUse`（`.codex/hooks.json:3-22,78-88`） | `route → current_section → phase_link → checkout_issue → require_confirmation` | pending → approved（令牌匹配） | [`wf-sop-routing.md`](../business/wf-sop-routing.md) |
| `WF-03` | 跨客户端用量采集 | 四客户端 Stop / afterAgentResponse / token_usage_record 事件 | `采集器 → normalize_usage → sync_task_store → write_json` | 未落账 → 已落账（added/updated） | [`wf-token-collection.md`](../business/wf-token-collection.md) |
| `WF-04` | 回合级用量报告渲染 | 06 Review 阶段手工执行 `token_report.py`（`.codebuddy/scripts/token_report.py:430-484`） | `load_requests → rollup_turns → render → patch_overview` | 账本 → overview 表格 | [`wf-token-report.md`](../business/wf-token-report.md) |
| `WF-05` | 容器镜像构建与证书申请 | `docker build` / `docker run`（`README.md:14-30`、`Dockerfile:1-15`） | `FROM → apt → git clone → warmup → ENTRYPOINT` | 源码 → 运行镜像 | [`wf-docker-image.md`](../business/wf-docker-image.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

1. **任务名与分支唯一性不变量**：任务名必须匹配 `\d{4}-\d{2}-\d{2}_[\w.-]+` 且不以 `.` 结尾，分支不得为主分支或含 `` |`\n\r ``；同一分支只能归属一个任务，否则拒绝创建 —— 校验锚点：`.wally/scripts/create_task.py:71-75`、`.wally/scripts/create_task.py:98-104`。
2. **绑定规则不可漂移不变量**：`core` 路径必须匹配 `\.wally/versions/[0-9a-f]{16}/core`，缺失快照即阻断，禁止回退到最新版规则 —— 校验锚点：`.wally/scripts/sop_context.py:130-132`。
3. **采集分支禁用不变量**：`main/master/release*` 分支上采集器立即 no-op，防止把主线会话灌入历史任务账本 —— 校验锚点：`.codebuddy/hooks/_token_common.py:223-234`。
4. **归属先到先得不变量**：`request_id` 归属以首次写入者为准；分支切换隐藏旧任务后，由仓库外 claim ledger 继续判定归属 —— 校验锚点：`.codebuddy/hooks/_token_common.py:613-636`。
5. **计数口径不变量**：`input = uncached + cache_read + cache_write`、`total = input + output`；Cursor 累计计数按最大值合并而非求和，reasoning 属于 output 不重复计入 —— 校验锚点：`.codebuddy/hooks/_token_common.py:352-360`、`.codebuddy/scripts/token_report.py:354-361`。
6. **配置未就绪阻断不变量**：`.wally/config.json` 中 deploy/it 的 `readiness: pending` 视为 BLOCKED，不得自动跳过；`ready` 必须已有 command 或 guide —— 校验锚点：`.wally/scripts/create_task.py:46-52`、`.wally/config.json:3-26`。

各流程的精确分支阈值与状态机见 [业务流程总表](../business/index.md)，运行时落盘目录见 [部署与运行时](../operations/deployment-and-runtime.md)。
