---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [Dockerfile, .wally/scripts/create_task.py, .wally/scripts/sop_context.py, .codebuddy/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .codex/hooks/codex_token_collect.py, .cursor/hooks/cursor_token_collect.py, .claude/hooks/claude_token_collect.py, .codebuddy/scripts/token_report.py, .wally/install-state.json]
symbols: [create, route, sync_task_store, process_hook, patch_overview]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md]
---

# 组件技术架构总表

本仓组件按运行时框架模型归类为四类：容器运行时、SOP CLI、事件驱动采集 Worker、报告 CLI；共享采集底座作为数据适配层被全部采集器复用。下表把全部顶层与二级源码载体纳入索引，Tier 3 轻量工具完整归档，确保源码目录零遗漏。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型（Archetype） | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `docker-image` | `UI & CLI / Runtime` | `Dockerfile:1-15` | `ENTRYPOINT` (`Dockerfile:15`) | 基于 `ubuntu:14.04` 克隆 letsencrypt，预热 certonly 命令并暴露 80/443 | 容器使用者 | letsencrypt 上游 CLI | [`wf-docker-image.md`](../business/wf-docker-image.md) |
| `sop-cli` | `UI & CLI` | `.wally/scripts/create_task.py:1-177`、`.wally/scripts/sop_context.py:1-474` | `create()` (`.wally/scripts/create_task.py:69`)、`route()` (`.wally/scripts/sop_context.py:87`) | 任务创建、分支路由、检查点与令牌确认、全量规则装载 | 开发者 / IDE Hook | 任务快照、绑定 Core 规则 | [`wally-sop-cli.md`](wally-sop-cli.md) |
| `token-collectors` | `Async/Cron Worker`（事件驱动） | `.claude/hooks/claude_token_collect.py:1-202`、`.codebuddy/hooks/stop_token_collect.py:1-431`、`.cursor/hooks/cursor_token_collect.py:1-250`、`.codex/hooks/codex_token_collect.py:1-614` | `main()` (`.claude/hooks/claude_token_collect.py:166`)、`process_hook()` (`.codex/hooks/codex_token_collect.py:520`) | 解析四客户端会话、规范化用量、增量合并；2.5s 硬截止不阻塞宿主 | IDE/CLI Hook 事件 | `token-common`、账本 | [`token-collector-hooks.md`](token-collector-hooks.md) |
| `token-common` | `Data & Adapter` | `.codebuddy/hooks/_token_common.py:1-666`（四份同哈希副本） | `sync_task_store()` (`:639`)、`merge_store()` (`:466`) | 账本合并、归属判定、`flock` 互斥、原子写、非阻塞 stdin | 四采集器 | `token.json` + claim ledger | [`token-ledger.md`](../integrations/downstream/token-ledger.md) |
| `token-report` | `UI & CLI` | `.codebuddy/scripts/token_report.py:1-488`（三份同哈希副本） | `main()` (`:430`)、`patch_overview()` (`:417`) | 回合级用量渲染、Codex 回填、overview 标记块替换 | 06 Review 人工执行 | `00-overview.md` | [`token-report-cli.md`](token-report-cli.md) |
| `codex-engine` | `Core Engine` | `.codex/hooks/codex_token_collect.py:128-517` | `normalize_codex_usage()` (`:128`)、`synchronize()` (`:431`) | Codex rollout 游标扫描、guardian 发现、会话绑定与去重 | `token-collectors` | Codex SQLite 与账本 | [`codex-runtime.md`](../integrations/downstream/codex-runtime.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码文件路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责说明 |
|---|---|---|---|
| `.wally/core/scope.md:1-5` | 请求分类规则 | `.wally/scripts/sop_context.py:437` | 决定咨询/文档操作是否进入开发 SOP；非开发请求不做任务路由 |
| `.wally/core/entry.md:1-57` | 六阶段入口与检查点说明 | `.wally/scripts/sop_context.py:88`、`AGENTS.md:3` | Agent 根入口，声明 Clarify/Plan/Implement/Deploy/IT/Review 门禁 |
| `.wally/versions/3f84e7245abcc75d/core/workflow.md:1-66` | 六阶段流程、`root-summary` 导出段 | `.wally/scripts/create_task.py:92-94`、`.wally/scripts/sop_context.py:148-151` | 绑定版本的流程权威源，导出段供根入口与 Hook 复用（`:18-49`） |
| `.wally/versions/3f84e7245abcc75d/core/gates.md:1-52` | 质量门禁与 Token 回合规则 | `.wally/scripts/sop_context.py:148-151` | 定义 UT/Deploy/IT/Review 门禁与 token 上报口径 |
| `.wally/versions/3f84e7245abcc75d/core/interaction.md:1-24` | 停止边界与风险分级 | `.wally/scripts/sop_context.py:148-151` | 区分质量门禁与确认节奏，低风险可继续可逆工作 |
| `.wally/versions/3f84e7245abcc75d/core/knowledge.md:1-25` | 知识增量与保护策略 | `.wally/scripts/sop_context.py:167-169` | 规定 `origin: human` 页免覆盖与 `fileToDocs` 提示语义 |
| `.wally/versions/3f84e7245abcc75d/core/clarify.md:1-9` | Clarify 阶段指引 | `.wally/scripts/sop_context.py:170-171` | 仅在阶段 01 装载 |
| `.wally/profiles/project.md:1-32` | 质量阈值与执行适配器 | `.wally/scripts/create_task.py:109`、`.wally/scripts/sop_context.py:145-147` | 绑定语言/运行时版本策略、80/70 等增量覆盖率阈值（`:14`） |
| `.wally/config.json:1-27` | `deploy` / `it` 执行方法 | `.wally/scripts/create_task.py:26-53` | `readiness: pending` 表示 BLOCKED，自动跳过需 command/guide 均为空 |
| `.wally/install-state.json:1-56` | `revision` / `steps` / `language` | `.wally/scripts/create_task.py:83-90` | 安装基线，含 `managed_files` 哈希清单（`:27-52`） |
| `.wally/review.md:1-37` | Review P0 门禁与知识一致性 | `.wally/versions/3f84e7245abcc75d/core/gates.md:35` | 检查六阶段时间记录、`.wiki-meta.json` 映射与漂移 |
| `.wally/rules/README.md:1-9` | 项目规则目录说明 | `.wally/scripts/sop_context.py:154-165` | Implement 阶段加载；仅此文件时表示无额外项目规则 |
| `.claude/settings.json:1-38`、`.codebuddy/settings.json:1-38`、`.codex/hooks.json:1-90`、`.cursor/hooks.json:1-43` | Hook 事件注册与超时 | 宿主 IDE/CLI | 注册 Stop / UserPromptSubmit / PreToolUse / token 事件，`timeout=3` 或 `5` |
| `.agents/skills/`、`.claude/skills/`、`.codebuddy/skills/`、`.codex/skills/`、`.cursor/skills/`、`.github/skills/`、`.windsurf/skills/` | `clarify` / `sop-aware-code-review` / `wally-open-cli` 三个 Skill 镜像 | Agent 宿主 | 仓库维护在 `.agents/skills/`，其余为符号链接（详见 [边界声明](../operations/boundary.md)） |
| `AGENTS.md:1-57`、`CODEBUDDY.md`、`CLAUDE.md`、`LICENSE.md:1-`、`LICENSES.md:1-`、`NOTICES.md:1-` | 根入口与许可证 | 全部 Agent / 分发流程 | 文档入口与第三方许可清单，不含可执行逻辑 |

依赖边、高扇入底座与环检测见 [模块依赖矩阵](module-dep-matrix.md)；跨组件执行顺序见 [主干调用链全景](../overview/callchain-panorama.md)。

## 3. 零遗漏覆盖对账与维护提示

- Tier 1/2 组件覆盖 `Dockerfile` 与 `.wally/scripts/`、四客户端 `hooks/`、三份 `token_report.py`；Tier 3 表归档 `.wally/core/`、`.wally/versions/`、`.wally/rules/`、`.wally/profiles/`、各宿主配置与 Skill 镜像，未映射源码目录数为 `0`。
- 组件页源码锚点首次出现一律写仓库根全路径加行号，例如 `.wally/scripts/create_task.py:69`；修改任一组件后按 [模块依赖矩阵](module-dep-matrix.md) 复核高扇入底座。
- 新增组件须同时更新本表、`INDEX.md` 的模块注册表与 `.wiki-meta.json` 的 `moduleTree`；SOP 权威页仍只在 `INDEX.md` 链接。

## 4. 组件变更核验清单

- 修改组件边界（新增入口、改变 Archetype、调整上下游）：先改对应组件专页的调用树与共变清单，再回写本表与 [主干调用链全景](../overview/callchain-panorama.md)，最后核对 `.wiki-meta.json` 的 `fileToDocs`。
- 修改 `_token_common.py` 或 `token_report.py`：确认四份与三份副本哈希一致，并以 [token 账本契约](../integrations/downstream/token-ledger.md) 的字典键为准。
- 所有源码引用保持 `路径:行号` 全路径；本页为索引页，不承载完整字典契约，细节由叶子页给出。
