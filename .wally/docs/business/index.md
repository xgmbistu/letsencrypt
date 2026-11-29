---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [Dockerfile, .wally/scripts/create_task.py, .wally/scripts/sop_context.py, .codebuddy/hooks/_token_common.py, .codebuddy/scripts/token_report.py, .wally/config.json]
symbols: [create, route, sync_task_store, rollup_turns, main]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

本仓对外业务用例收敛为五条流程：镜像交付、任务创建、SOP 路由门禁、用量采集、用量报告。下表建立「业务场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」结构化索引，全部流程均有专页展开符号级调用树与精确分支阈值。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（路由 / 定时器 / 命令 + `路径:行号`） | 串联模块与外部下游链 | 变更的核心实体/状态 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | `DOM-02` | 绑定规则的任务创建 | `python3 .wally/scripts/create_task.py <name> --branch <b>`（`.wally/scripts/create_task.py:164-173`） | `main → create → install-state → Core 规则 → templates → execution.json → 原子 rename` | `SopTask`（无→落盘） | [`wf-task-bootstrap.md`](wf-task-bootstrap.md) |
| `WF-02` | `DOM-02` | SOP 分支路由与门禁 | Hook `UserPromptSubmit` / `PreToolUse`（`.codex/hooks.json:16,82`） | `main → route → BRANCH 匹配 → RULES 校验 → documents 装载 → checkpoint_issue → require_confirmation` | `SopTask.phase`（pending→approved） | [`wf-sop-routing.md`](wf-sop-routing.md) |
| `WF-03` | `DOM-03` | 跨客户端用量采集 | 四客户端 Stop / 累计事件 / rollout 事件（各 settings/hooks.json） | `采集器 → normalize_usage → foreign_ids → merge_store → write_json → record_claims` | `TokenLedger.requests`（未落账→已落账） | [`wf-token-collection.md`](wf-token-collection.md) |
| `WF-04` | `DOM-03` | 回合级用量报告渲染 | 06 Review 人工执行 `token_report.py`（`.codebuddy/scripts/token_report.py:430-484`） | `find_overview → refresh_codex → load_requests → rollup_turns → render → patch_overview` | `SopTask.00-overview.md` TOKEN 块 | [`wf-token-report.md`](wf-token-report.md) |
| `WF-05` | `DOM-01` | 容器镜像构建与证书申请 | `docker build` / `docker run`（`README.md:14-30`、`Dockerfile:1-15`） | `FROM → apt → git clone → certonly --help → EXPOSE → ENTRYPOINT` | 容器镜像层 | [`wf-docker-image.md`](wf-docker-image.md) |

## 2. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误码 / 降级标识前缀 | 核心控制配置键 |
|---|---|---|---|---|
| `DOM-01` | `docker run` CLI（`README.md:17-30`） | [letsencrypt 上游仓库](../integrations/downstream/git-cli.md) | Git clone 失败（构建期非 0 退出） | `DOMAIN_NAME`、`80/443` 端口映射（见 [配置手册](../contracts/configuration.md)） |
| `DOM-02` | `create_task.py` / `sop_context.py` CLI（[接口参考](../contracts/api-reference.md)） | [Git CLI](../integrations/downstream/git-cli.md) | `ValueError("task name must be ...")` / `CONFIRM SOP <token>`（见 [错误码字典](../contracts/error-codes.md)） | `.wally/config.json` 的 `deploy` / `it`、`readiness` |
| `DOM-03` | IDE/CLI Hook 事件（[接口参考](../contracts/api-reference.md)） | [token 账本](../integrations/downstream/token-ledger.md)、[Codex 运行时](../integrations/downstream/codex-runtime.md) | `LockTimeout` / `index_unavailable:*` / `部分采集 note`（见 [错误码字典](../contracts/error-codes.md)） | `WALLY_TOKEN_CLAIMS`、`WALLY_CODEX_STATE_DIR`、`CODEX_HOME` |

## 3. 流程 ↔ 数据模型 ↔ 组件映射

| 流程 ID | 写入 / 读取的数据模型 | 负责组件 | 组件架构页 |
|---|---|---|---|
| `WF-01` | `InstallState`（读）、`SopTask`（写） | `sop-cli` | [`wally-sop-cli.md`](../architecture/wally-sop-cli.md) |
| `WF-02` | `SopTask`（读）、`InstallState`（读） | `sop-cli` | [`wally-sop-cli.md`](../architecture/wally-sop-cli.md) |
| `WF-03` | `TokenLedger`（写）、`ClaimLedger`（写）、`CodexState`（写） | `token-collectors` + `codex-engine` | [`token-collector-hooks.md`](../architecture/token-collector-hooks.md) |
| `WF-04` | `TokenLedger`（读）、`CodexState`（读）、`SopTask`（写） | `token-report` | [`token-report-cli.md`](../architecture/token-report-cli.md) |
| `WF-05` | 镜像层（构建产物） | `docker-image` | [`deployment-and-runtime.md`](../operations/deployment-and-runtime.md) |

数据模型字段字典见 [核心领域与数据模型总览](domain-models/index.md)；全流程的入向接口参数见 [入向接口契约全集](../contracts/api-reference.md)；流程级不变量校验锚点见 [业务架构全景](../overview/business-architecture.md)。

## 4. 流程页维护与验证提示

- 新增业务流程必须同步本表、[业务架构全景](../overview/business-architecture.md) 的 `WF-*` 总表与 `.wiki-meta.json` 的 `moduleTree`；流程 ID 一经分配不得复用。
- 每个 `WF-*` 专页必须含符号级调用树、精确布尔条件表、状态机与共变清单；仅改页面标题不算更新流程。
- 当前无可执行自动化测试（[构建与单测映射](../operations/dev-and-test.md)），流程级验证以 CLI 自检与账本隔离验证为准，不得声称测试通过。
