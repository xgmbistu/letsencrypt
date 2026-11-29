# letsencrypt · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。基准提交：`chore/wally-init-20261129-c32026` @ `f9d25fda994ed197633912568b05253463bbedfd`。本次检查未发现受保护人工页。

本仓库是「letsencrypt Docker 镜像（ubuntu:14.04 + letsencrypt-auto，ENTRYPOINT 固定、暴露 80/443）」与「Wally SOP 2.0 事件驱动工具链（任务创建、分支路由门禁、四客户端 token 用量采集与报告）」双层结构。核心输入输出契约是任务目录 `.wally/plans/<task>/` 与账本 `token.json`，全仓无 HTTP/RPC 服务端点、无数据库、无自动化测试套件。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游**（采集器字段映射） | [参数组装与字段映射](integrations/topology-and-mapping.md) → [token 账本契约](integrations/downstream/token-ledger.md) → [Codex 运行时契约](integrations/downstream/codex-runtime.md) |
| **新增/修改本仓对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [SOP CLI 组件](architecture/wally-sop-cli.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游 / 修改下游返回解析** | [上下游集成总览](integrations/index.md) → [对应下游契约](integrations/downstream/token-ledger.md) → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转** | [业务能力总表](business/index.md) → [目标流程页](business/wf-sop-routing.md) → [SOP 任务模型](business/domain-models/sop-task.md) |
| **新增/修改采集器或 Hook 事件** | [采集器组件](architecture/token-collector-hooks.md) → [配置与开关手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑验证** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **理解镜像构建与证书申请** | [容器镜像工作流](business/wf-docker-image.md) → [部署与运行时](operations/deployment-and-runtime.md) → [认知边界声明](operations/boundary.md) |
| **检查文档覆盖与源码锚点** | [组件技术架构总表](architecture/index.md) → [认知边界声明](operations/boundary.md) → `.wiki-meta.json` |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

> 当用户直接指定修改某个源码目录或文件时，由此表 O(1) 反查对应知识文档：

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `Dockerfile` | `UI & CLI / Runtime` | [部署与运行时](operations/deployment-and-runtime.md) | [容器镜像工作流](business/wf-docker-image.md) |
| `README.md` / `LICENSE*.md` / `NOTICES.md` | 运行说明与许可证 | [认知边界声明](operations/boundary.md) | [容器镜像工作流](business/wf-docker-image.md) |
| `.wally/scripts/create_task.py` | `UI & CLI` | [SOP CLI 组件](architecture/wally-sop-cli.md) | [任务创建流程](business/wf-task-bootstrap.md) |
| `.wally/scripts/sop_context.py` | `UI & CLI` | [SOP CLI 组件](architecture/wally-sop-cli.md) | [SOP 路由流程](business/wf-sop-routing.md) |
| `.wally/core/` / `.wally/versions/` / `.wally/rules/` / `.wally/profiles/` | 绑定规则快照 | [SOP CLI 组件](architecture/wally-sop-cli.md) | [配置手册](contracts/configuration.md) |
| `.wally/config.json` / `.wally/install-state.json` | 客户执行配置与安装基线 | [配置手册](contracts/configuration.md) | [安装基线模型](business/domain-models/install-state.md) |
| `.claude/hooks/claude_token_collect.py` | `Async/Cron Worker` | [采集器组件](architecture/token-collector-hooks.md) | [用量采集流程](business/wf-token-collection.md) |
| `.codebuddy/hooks/stop_token_collect.py` | `Async/Cron Worker` | [采集器组件](architecture/token-collector-hooks.md) | [字段映射](integrations/topology-and-mapping.md) |
| `.cursor/hooks/cursor_token_collect.py` | `Async/Cron Worker` | [采集器组件](architecture/token-collector-hooks.md) | [token 账本契约](integrations/downstream/token-ledger.md) |
| `.codex/hooks/codex_token_collect.py` | `Core Engine` | [Codex 运行时契约](integrations/downstream/codex-runtime.md) | [Codex 状态模型](business/domain-models/codex-state.md) |
| `*/hooks/_token_common.py` | `Data & Adapter` | [token 账本契约](integrations/downstream/token-ledger.md) | [Token 账本模型](business/domain-models/token-store.md) |
| `.codebuddy/scripts/token_report.py` 等 | `UI & CLI` | [报告 CLI 组件](architecture/token-report-cli.md) | [用量报告流程](business/wf-token-report.md) |
| `.claude/settings.json` / `.codebuddy/settings.json` / `.codex/hooks.json` / `.cursor/hooks.json` | Hook 事件注册 | [入向接口参考](contracts/api-reference.md) | [采集器组件](architecture/token-collector-hooks.md) |
| `.wally/docs/apis/` / `sqls/` / `unittest/` / `integration_test/` / `devops/` | SOP 权威外部引用页 | 见下方「外部权威文档清单」 | 不改写、不计入 `pageOrder` |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `docker-image` | `UI & CLI / Runtime` | `Dockerfile:1-15` | `ENTRYPOINT` (`Dockerfile:15`) | 容器使用者 | letsencrypt 上游 | [流程页](business/wf-docker-image.md) |
| `sop-cli` | `UI & CLI` | `.wally/scripts/` | `create()` (`.wally/scripts/create_task.py:69`)、`route()` (`.wally/scripts/sop_context.py:87`) | 开发者 / Hook | 绑定 Core 规则、Git CLI | [组件页](architecture/wally-sop-cli.md) |
| `token-collectors` | `Async/Cron Worker` | 四客户端 `hooks/` | `main()` (`.claude/hooks/claude_token_collect.py:166`)、`process_hook()` (`.codex/hooks/codex_token_collect.py:520`) | Hook 事件 | `_token_common.py` | [组件页](architecture/token-collector-hooks.md) |
| `token-common` | `Data & Adapter` | `*/hooks/_token_common.py` | `sync_task_store()` (`:639`) | 四采集器 | token.json / claim ledger | [下游契约](integrations/downstream/token-ledger.md) |
| `codex-engine` | `Core Engine` | `.codex/hooks/codex_token_collect.py` | `synchronize()` (`:431`) | Codex 采集器 | 账本 / SQLite | [下游契约](integrations/downstream/codex-runtime.md) |
| `token-report` | `UI & CLI` | `*/scripts/token_report.py` | `patch_overview()` (`:417`) | 06 Review 人工执行 | 账本 / overview | [组件页](architecture/token-report-cli.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [入向接口参考](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [核心领域与数据模型](business/domain-models/index.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

---

## 5. 外部权威文档清单（SOP 执行规范，不纳入 codewiki 管理页）

| 路径 | 用途 | 排除理由 |
|---|---|---|
| [apis/index.md](apis/index.md) / [apis/_template.md](apis/_template.md) | API/入口契约 SOP 模板 | wally-init 维护的权威规范，codewiki 只链接不改写 |
| [sqls/README.md](sqls/README.md) | 数据库与 SQL SOP 规范 | 同上；本仓无数据库 |
| [unittest/unittest.md](unittest/unittest.md) | 单测规范 | 同上；本仓未找到测试套件 |
| [integration_test/integration_test.md](integration_test/integration_test.md) | 集成测试规范 | 同上；deploy/it 均为 `readiness: pending` |
| [devops/env.md](devops/env.md) / [devops/test-env-deploy.md](devops/test-env-deploy.md) | 环境与部署 SOP 规范 | 同上；不含可执行命令 |

上述页面无 codewiki YAML 路由头，不计入 `.wiki-meta.json` 的 `pageOrder` / `pageCount`；详见 [认知边界声明](operations/boundary.md)。
