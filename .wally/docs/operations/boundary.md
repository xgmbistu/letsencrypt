---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: []
symbols: []
upstream: [INDEX.md]
downstream: []
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

本套 `.wally/docs/` 只对当前工作树中真实存在的源码负责。凡本仓未包含服务端实现的外部系统，一律只记录本仓已核实的调用边界与字典契约，远端内部逻辑、真实配额与宿主环境配置均属黑盒，禁止脑补。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c32026` @ `f9d25fda994ed197633912568b05253463bbedfd`。
- **生成模式与覆盖目录**：`FULL`（无有效 `.wiki-meta.json` 基线，按全量构建）；已完整扫描 `Dockerfile`、`.wally/scripts/`、`.wally/core/`、`.wally/versions/`、`.wally/rules/`、`.wally/profiles/`、`.wally/config.json`、`.wally/install-state.json`、`.claude/`、`.codebuddy/`、`.codex/`、`.cursor/`、`.windsurf/`、`.agent/`、`.github/`、`README.md` 与许可证文件。
- **生成物可信度声明**：除显式标为 `origin: human` / `status: verified` 的页面外，本目录全部自动生成页均为 `status: draft`；本次检查未发现受保护人工页，故无覆盖、无漂移提醒。Agent 改动核心逻辑前必须按页内 `path:行号` 回读源码字面核验。
- **输出语言**：`TARGET_LANG = zh-CN`（用户提问语言优先；`.wally/install-state.json:26` 的 SOP `language: en` 不决定 CodeWiki 语言）。
- **外部权威页**：`.wally/docs/apis/`、`.wally/docs/sqls/`、`.wally/docs/unittest/`、`.wally/docs/integration_test/`、`.wally/docs/devops/` 由 wally-init 维护，属于 SOP 执行规范外部引用页；本套文档仅在 [INDEX.md](../INDEX.md) 链接，不复制正文、不改写为 codewiki 模板、不计入 `pageOrder`。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

以下目标仅在本仓库内存在调用封装或 CLI 调用，其服务端内部实现不在本仓库内：

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| letsencrypt 上游仓库 / ACME CA | `Dockerfile:10-11`、`:15` | `git clone` 目标路径、`letsencrypt-auto certonly --help` 预热、ENTRYPOINT argv | 上游仓库内容、ACME 协议实现、CA 签发逻辑与限流 |
| Git CLI 与宿主仓库 | `.wally/scripts/sop_context.py:90-92`、`.codebuddy/hooks/_token_common.py:237-255` | argv 列表、超时、stdout 分支解析、两级回退 | Git 内部实现、ref 解析细节、宿主 PATH 与权限 |
| IDE / CLI 宿主（Claude Code、CodeBuddy、Cursor、Codex） | `.claude/settings.json:1-38`、`.codebuddy/settings.json:1-38`、`.cursor/hooks.json:1-43`、`.codex/hooks.json:1-90` | Hook 事件名、payload 字段、超时、输出 JSON 结构 | 宿主调度策略、模型调用实现、真实计费与配额 |
| Codex 运行时（rollout 日志与 SQLite 索引） | `.codex/hooks/codex_token_collect.py:154-387` | `token_usage_record` 字段、游标机制、只读索引查询与身份校验 | rollout 写入机制、SQLite 内部格式、guardian 调度 |
| 宿主文件系统与 `/tmp/wally_debug/` | `.codebuddy/hooks/_token_common.py:62,404-405`、`.cursor/hooks/cursor_token_collect.py:75` | 日志/锁/暂存路径与用途 | 宿主磁盘状态、清理策略、并发宿主进程 |

## 3. 动态分发与运行期注入边界

列出依赖运行期外部文件、动态反射或字符串映射的关键点（修改或排障时需结合运行环境确认）：

| 动态机制位置（`路径:行号`） | 机制说明 | Agent 注意事项 |
|---|---|---|
| `.wally/scripts/sop_context.py:98-104` | 按 `git branch --show-current` 动态匹配 `.wally/plans/*/00-overview.md` 的 Branch 行 | 当前分支无绑定任务，路由返回引导文案；不要为跑通流程手工伪造任务目录 |
| `.wally/scripts/sop_context.py:116-129` | 历史任务无 RULES 行时回退 `.wally/compat/v1/` 快照 | 快照缺失即阻断，不能隐式套用当前 2.0 规则 |
| `.wally/scripts/sop_context.py:145-147` | 任务级 `profile.md` 存在则替代 `.wally/profiles/project.md` | 策略差异以任务快照为准，读取前确认文件是否存在 |
| `.codebuddy/hooks/_token_common.py:551-553` | `WALLY_TOKEN_CLAIMS` 覆盖归属账本路径 | 宿主环境变量文件内容不在 Git 仓内；本地验证用临时文件 |
| `.codex/hooks/codex_token_collect.py:40-43,289-301` | `WALLY_CODEX_STATE_DIR` / `CODEX_HOME` 覆盖状态与搜索根 | 只按已注册 thread id 搜索，禁止枚举无关会话内容 |
| `.claude/hooks/claude_token_collect.py:42-45`、`.codebuddy/hooks/stop_token_collect.py:79-82` | `CLAUDE_CONFIG_DIR` / `CODEBUDDY_EXTENSION_DATA` 追加可信转录根 | 未列入的目录视为干扰源，不读取其会话 |
| `.cursor/hooks/cursor_token_collect.py:85-88` | `generation_id` 经字符白名单过滤后作为 `/tmp` 暂存文件名 | 防御路径形注入；不要放宽为原始字符串 |
| `.codebuddy/scripts/token_report.py:437-443` | `CODEBUDDY_PROJECT_DIR` / `CLAUDE_PROJECT_DIR` / `CURSOR_PROJECT_DIR` 三级候选定位仓库 | 多仓嵌套时先试工作区根，再试 cwd |

## 4. 静态分析局限与未验证项

- 本仓**未找到**自动化测试、CI 配置、覆盖率工具与 lint 配置，故未执行任何测试；相关门禁在 [构建与单测映射](dev-and-test.md) 中如实标注「未找到」。
- `.wally/config.json:3-26` 的 deploy/it 均为 `readiness: pending`，SOP 中判 BLOCKED；本次文档生成不执行部署或集成验证。
- 当前分支无绑定 SOP 任务，`sop_context.py` 路由只做引导，不代表任何阶段门禁通过。
- 镜像构建未在本次生成中执行；`Dockerfile:10` 的 `git clone` 依赖构建期网络与上游可用性。
- 所有 `path:行号` 锚点均按本报告快照写入；源码变动后须重新生成或人工复核。

架构总览见 [系统技术架构](../overview/system-architecture.md)，高危雷区见 [ADR 与陷阱](pitfalls-and-adr.md)。
