---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [Dockerfile, .wally/install-state.json, .wally/scripts/sop_context.py, .wally/scripts/create_task.py, .codebuddy/hooks/_token_common.py, .codebuddy/scripts/token_report.py]
symbols: [sync_task_store, normalize_usage, rollup_turns, route, create, install_deadline]
upstream: [INDEX.md]
downstream: [business/domain-models/index.md, operations/boundary.md]
---

# 领域术语与代码符号精确映射表

本仓库是「letsencrypt Docker 镜像 + Wally SOP 自动化框架」双层结构；下表消除需求话术（任务、分支、用量、令牌账本）与底层符号之间的命名鸿沟，供 Agent 把自然语言请求精准翻译为代码符号。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/业务常见叫法（含别名/缩写） | 精确技术与业务定义 | 源码对应类 / 键 / 字段 / 字面量 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 镜像 / 产品本体 | 以 `ubuntu:14.04` 为基底、克隆 letsencrypt 上游并暴露 80/443 的容器镜像 | `FROM ubuntu:14.04`、`EXPOSE 80 443`、`ENTRYPOINT` | `Dockerfile:1`、`Dockerfile:13`、`Dockerfile:15` |
| 证书申请命令 | 容器启动时执行的 letsencrypt 客户端入口 | `/opt/letsencrypt/letsencrypt-auto` | `Dockerfile:10-11`、`Dockerfile:15` |
| SOP / 六阶段流程 | 绑定不可变规则版本的 01–06 开发流程，`steps=6` | `"sop_version": "2.0"`、`"steps": 6` | `.wally/install-state.json:2-6` |
| 规则版本 / 绑定版本 | 16 位十六进制修订号，决定 `core` 规则与模板目录，禁止回退到最新规则 | `"revision": "3f84e7245abcc75d"`、`rule_root` | `.wally/install-state.json:4`、`.wally/scripts/create_task.py:88-94` |
| 任务（task） | `.wally/plans/YYYY-MM-DD_title/` 下的一组不可变快照产物 | `task = inside(".wally/plans/" + name)` | `.wally/scripts/create_task.py:95-97` |
| 分支绑定（Branch binding） | 从任务 `00-overview.md` 的 Branch 行反查唯一任务，作为路由主键 | `BRANCH` 正则、`route()` | `.wally/scripts/sop_context.py:19`、`.wally/scripts/sop_context.py:87-104` |
| 阶段（phase） | 当前任务所处 01–06 阶段，决定加载哪些规则文件 | `PHASE` 正则、`FILENAMES` 映射 | `.wally/scripts/sop_context.py:21-23` |
| 门禁检查点（checkpoint） | implement / deploy / it 三类显式校验入口，返回码 3 表示待确认 | `checkpoint_issue()`、`--checkpoint` | `.wally/scripts/sop_context.py:260-290`、`.wally/scripts/sop_context.py:416-419` |
| 确认令牌（CONFIRM SOP <token>） | 用户逐字回传的 12 位十六进制令牌，用于记录缺口例外授权 | `require_confirmation()`、`accept_confirmation()` | `.wally/scripts/sop_context.py:325-345`、`.wally/scripts/sop_context.py:348-366` |
| 令牌采集器（collector） | 把 IDE/CLI 会话用量增量写入任务账本的 Hook 脚本 | `claude_token_collect`、`stop_token_collect`、`cursor_token_collect`、`codex_token_collect` | `.claude/hooks/claude_token_collect.py:1-2`、`.codex/hooks/codex_token_collect.py:1-2` |
| 令牌账本（token ledger） | 每个任务独占的 `token.json`，按 `request_id` 去重合并 | `TOKEN_FILE_NAME`、`sync_task_store()` | `.codebuddy/hooks/_token_common.py:63`、`.codebuddy/hooks/_token_common.py:639-666` |
| 请求记录（request） | 账本 `requests[]` 中的一条用量记录，含身份、来源、prompt、usage | `"request_id"`、`"source"`、`"usage"` | `.codebuddy/hooks/_token_common.py:22-45` |
| 用量规范（normalized usage） | 统一 7 键计数结构，`input = uncached + cache_read + cache_write`、`total = input + output` | `normalize_usage()` | `.codebuddy/hooks/_token_common.py:294-360` |
| 累计合并（cumulative merge） | Cursor 回合累计计数用逐元素最大值合并，杜绝重复求和 | `merge_cumulative_usage()` | `.codebuddy/hooks/_token_common.py:363-393` |
| 归属账本（claim ledger） | 仓库外的 `token_claims.json`，记录每个 `request_id` 归属哪个任务目录 | `CLAIM_LEDGER_ENV`、`record_claims()` | `.codebuddy/hooks/_token_common.py:67-69`、`.codebuddy/hooks/_token_common.py:571-602` |
| 会话回合（turn） | 报告中一行 = 一个用户回合；Codex 按 `root_turn_id`、CodeBuddy 按连续同 prompt 聚合 | `rollup_turns()`、`_merge_turn()` | `.codebuddy/scripts/token_report.py:195-230`、`.codebuddy/scripts/token_report.py:233-275` |
| Credit | CodeBuddy/Cursor 的成本估值；Codex 与 Claude 恒为 `—`，不做成本估算 | `format_credit()`、`CLIENT_CODEX` 分支 | `.codebuddy/scripts/token_report.py:150-151`、`.codebuddy/scripts/token_report.py:320-321` |
| 外部权威文档 | `apis/`、`sqls/`、`unittest/`、`integration_test/`、`devops/` 下由 wally-init 维护的 SOP 执行规范，codewiki 只链接不改写 | `"docs"` 清单 | `.wally/install-state.json:7-15` |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（`源码符号`） | 概念 B（`源码符号`） | 关键差异（粒度 / 读写时机 / 存储位置 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| 令牌账本 `token.json` | 归属账本 `token_claims.json` | 前者在任务目录内、是量化明细；后者在 `~/.wally/wally-init/`、只存 `request_id → task_dir` 映射，用于分支切换后仍判定归属；混用会把历史任务请求灌入新任务 | `.codebuddy/hooks/_token_common.py:63` vs `.codebuddy/hooks/_token_common.py:67-69` |
| `request_id`（单次模型调用） | `root_turn_id`（用户回合） | 一个回合可能包含多次模型调用；报告按回合聚合，账本仍逐请求保存。把回合当请求会让 Codex 子代理调用被拆成多行 | `.codex/hooks/codex_token_collect.py:233-251` vs `.codebuddy/scripts/token_report.py:209-224` |
| `token_count`（诊断事件） | `token_usage_record`（计费事件） | Codex 中前者是累计诊断计数，严禁相加；后者才是逐响应计费来源 | `.codex/hooks/codex_token_collect.py:4-6`、`.codex/hooks/codex_token_collect.py:212-213` |
| SOP `status: draft`（生成页） | `origin: human` / `status: verified`（人工页） | 前者可被全量/增量重跑覆盖；后者严禁覆盖，源码漂移只报提醒 | `.wally/docs/overview/system-architecture.md:3-4`、`.wally/scripts/create_task.py:83-87` |
| `checkpoint` 前置校验 | Hook `PreToolUse` 建议拦截 | 前者必须显式执行并可能产生 3 号退出码；后者是 advisory，不能替代显式检查点 | `.wally/scripts/sop_context.py:369-391`、`.wally/scripts/sop_context.py:416-419` |
| `input_tokens`（IDE 口径） | `uncached_input_tokens`（Anthropic 口径） | CodeBuddy/Cursor 的 `input_tokens` 已含缓存；Claude 的 `input_tokens` 是不含缓存的未命中部分，`normalize_usage()` 统一拆成三份 | `.codebuddy/hooks/_token_common.py:296-303`、`.claude/hooks/claude_token_collect.py:141-147` |

## 3. 代码命名与枚举惯例

- **客户端常量**：`CLIENT_CODEBUDDY` / `CLIENT_CURSOR` / `CLIENT_CODEX` / `CLIENT_CLAUDE` 四个字面量集中定义于 `.codebuddy/hooks/_token_common.py:71-74`，`token_report.py` 因需独立部署而内联副本（`.codebuddy/scripts/token_report.py:35-41`），两处必须同步。
- **采集来源字面量**：`ide_index`、`cli_jsonl`（CodeBuddy，`.codebuddy/hooks/stop_token_collect.py:270,362`）、`claude_stop`（`.claude/hooks/claude_token_collect.py:156`）、`cursor_hook`（`.cursor/hooks/cursor_token_collect.py:188`）、`codex_rollout`（`.codex/hooks/codex_token_collect.py:242`）。旧版 CodeBuddy 记录无 `client` 字段，靠 `CODEBUDDY_SOURCES` 反推（`.codebuddy/hooks/_token_common.py:76-77`）。
- **禁用令牌采集的分支字面量**：`main`、`master`、`release`、`release/*`（`.codebuddy/hooks/_token_common.py:223-234`）；命中时采集器立即 no-op，避免在集成分支上把主线会话灌入历史任务。
- **状态字面量**：SOP 阶段为 `01`–`06`（`.wally/scripts/sop_context.py:22-23`）；执行状态为 `BLOCKED` / `PENDING` / `SKIPPED`（`.wally/scripts/create_task.py:120`）；Codex 采集状态为 `ok` / `partial` / `missing` / `unsupported` / `pending`（`.codex/hooks/codex_token_collect.py:472-474`）。
- **核心链路上游**：[主干调用链全景](callchain-panorama.md) 与 [业务能力总表](../business/index.md) 使用同一套 `WF-*` / `CC-*` 编号，禁止在页面间自造别名。

## 4. 术语维护与核验提示

- 新增术语须给出真实源码锚点（`路径:行号`），并同步 [领域模型总览](../business/domain-models/index.md) 的实体字段字典。
- 易混概念对照表中的每一项都要能用字面证据复核；弱命中近邻词不得写入术语表。
- 客户端字面量集合与状态字面量集合分别定义于 `.codebuddy/hooks/_token_common.py:71-77` 与 `.codex/hooks/codex_token_collect.py:472-474`，改动须两处同查。
