---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [.wally/config.json, .wally/install-state.json, .codebuddy/hooks/_token_common.py, .codebuddy/hooks/stop_token_collect.py, .claude/hooks/claude_token_collect.py, .cursor/hooks/cursor_token_collect.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, .wally/scripts/create_task.py]
symbols: [execution_config, token_work_disabled, state_dir, claim_ledger_path, trusted_roots]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md]
---

# 配置项、环境变量与动态开关全集

全仓 8 个环境变量、1 份客户执行配置 `.wally/config.json`、1 份安装基线 `.wally/install-state.json`，以及 5 个硬编码时间/容量常量。所有外部地址与凭据均不落库、不回显、不写日志；本仓没有需要配置的密钥。

## 1. 配置覆盖优先级链

`显式 CLI 参数（--repo/--branch/--overview/--repo-root）` > `进程环境变量` > `任务 execution.json 快照` > `.wally/config.json 客户执行方法` > `.wally/install-state.json 安装基线` > `代码硬编码默认值`。

解析入口：`.codebuddy/scripts/token_report.py:437-443`（repo 定位）、`.codebuddy/hooks/_token_common.py:551-553`（归属账本）、`.codex/hooks/codex_token_collect.py:40-43`（Codex 状态目录）。

---

## 2. 进程环境变量全集（100% 扫描 `os.environ.get` / `getenv`）

| 环境变量名 | 类型 | 代码默认值 | 必填 | 控制行为与边界影响 | 读取锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `WALLY_TOKEN_CLAIMS` | `str`（路径） | `~/.wally/wally-init/token_claims.json` | 否 | 归属账本位置；改为临时路径可隔离本地验证 | `.codebuddy/hooks/_token_common.py:67-69,551-553` |
| `WALLY_CODEX_STATE_DIR` | `str`（路径） | `~/.wally/wally-init/codex` | 否 | Codex 会话状态目录，含游标与绑定 | `.codex/hooks/codex_token_collect.py:40-43` |
| `CODEX_HOME` | `str`（路径） | `~/.codex` | 否 | Codex rollout 与 `state_*.sqlite` 搜索根；仅按已注册 thread id 搜索 | `:289-301` |
| `CODEBUDDY_PROJECT_DIR` | `str`（路径） | cwd / `CLAUDE_PROJECT_DIR` | 否 | CodeBuddy 采集器与报告定位仓库根 | `.codebuddy/hooks/stop_token_collect.py:376-379`、`.codebuddy/scripts/token_report.py:439` |
| `CODEBUDDY_EXTENSION_DATA` | `str`（路径） | 无 | 否 | 追加一个可信 IDE 数据根；未列出的配置目录视为干扰源 | `.codebuddy/hooks/stop_token_collect.py:79-82` |
| `CLAUDE_PROJECT_DIR` | `str`（路径） | cwd | 否 | Claude 采集器与报告的仓库根；Cursor 采集器也作为候选 | `.claude/hooks/claude_token_collect.py:179`、`.cursor/hooks/cursor_token_collect.py:131`、`.codebuddy/scripts/token_report.py:440` |
| `CLAUDE_CONFIG_DIR` | `str`（路径） | `~/.claude` | 否 | 追加 `CLAude_CONFIG_DIR/projects` 为可信转录根 | `.claude/hooks/claude_token_collect.py:42-45` |
| `CURSOR_PROJECT_DIR` | `str`（路径） | cwd | 否 | Cursor 采集器首选仓库根；报告端作为第三候选 | `.cursor/hooks/cursor_token_collect.py:131`、`.codebuddy/scripts/token_report.py:441` |

> 变量名大小写严格匹配；`CLAUDE_CONFIG_DIR` 在源码中用于拼接 `projects` 子目录，不要误填为 transcript 文件本身。

---

## 3. 动态运行时 / 单实例策略开关表

| 所属配置域（存储位置） | 配置键（Key） | 类型 | 默认值 | 允许取值范围 | 生效时机与副作用 | 读写校验锚点（`路径:行号`） |
|---|---|---|---|---|---|---|
| `.wally/config.json` | `schema` | `int` | `1` | 仅 `1` | 非 1 直接拒绝任务创建 | `.wally/scripts/create_task.py:39-40` |
| `.wally/config.json` → `deploy` | `command` / `guide` | `str` | `""` | 非空即视为已配置 | 与 `readiness` 共同决定 BLOCKED/PENDING/SKIPPED | `:41-52`、`.wally/config.json:3-14` |
| `.wally/config.json` → `deploy` | `verify` / `rollback` | `str` | `""` | 字符串 | 仅快照进 `execution.json`，本仓不执行 | `:44` |
| `.wally/config.json` → `deploy` | `readiness` | `str|null` | `"pending"` | `null` / `pending` / `ready` | `pending` = BLOCKED；`ready` 必须有 command/guide | `:46-52`、`.wally/config.json:8` |
| `.wally/config.json` → `deploy` | `gaps` | `list[str]` | 4 项 | 字符串数组 | 随 BLOCKED 提示输出，要求补齐 | `.wally/config.json:9-14` |
| `.wally/config.json` → `it` | `command` / `guide` / `success_criteria` | `str` | `""` | 非空即视为已配置 | 决定 IT 阶段状态 | `.wally/scripts/create_task.py:41-52`、`.wally/config.json:16-25` |
| `.wally/config.json` → `it` | `readiness` / `gaps` | `str` / `list[str]` | `"pending"` / 3 项 | 同 deploy | 当前无可执行 IT 命令，判 BLOCKED | `.wally/config.json:20-25` |
| `.wally/install-state.json` | `schema` | `int` | `2` | 仅 `2` | 非 2 拒绝创建任务 | `.wally/scripts/create_task.py:86` |
| `.wally/install-state.json` | `steps` | `int` | `6` | 仅 `6` | 非 6 拒绝创建任务 | `:86-87` |
| `.wally/install-state.json` | `revision` | `str` | `3f84e7245abcc75d` | 16 位 hex | 决定绑定规则与模板目录 | `:88-94` |
| `.wally/install-state.json` | `language` | `str` | `"en"` | SOP 文档语言 | 仅 SOP 用；CodeWiki 的 `TARGET_LANG` 另行锁定 | `.wally/install-state.json:26`、`:110` |
| `.wally/install-state.json` | `translation_sources` | `dict` | `{}` | 必须为空 | 非空即拒绝新建任务 | `.wally/scripts/create_task.py:84-85` |
| Hook 配置 | `timeout` | `int`（秒） | `3` / `5` | 宿主给定 | 采集 Hook 为 3，SOP context Hook 为 5 | `.claude/settings.json:9,19,31`、`.codex/hooks.json:9,17` |
| Cursor Hook | `failClosed` | `bool` | `false` | `true|false` | `false` 表示 advisory，不阻断工具 | `.cursor/hooks.json:38` |

---

## 4. 代码硬编码时间 / 容量常量（不可通过配置覆盖）

| 常量 | 代码值 | 作用 | 源码锚点 |
|---|---|---|---|
| `HOOK_DEADLINE_SEC` | `2.5` | 采集进程硬截止，早于宿主 3s 超时 | `.codebuddy/hooks/_token_common.py:81` |
| `STDIN_TIMEOUT_SEC` | `0.8` | 非阻塞 stdin 读取上限 | `:82` |
| `GIT_TIMEOUT_SEC` | `1.0` | 采集端 Git CLI 超时 | `:83` |
| `LOCK_WAIT_SEC` | `0.4` | `flock` 获取等待上限 | `:84` |
| `MAX_CLAIMS` | `5000` | 归属账本最大条数 | `:69` |
| `DEBUG_LOG` | `/tmp/wally_debug/stop_token_collect.log` | 采集器 debug 日志，不含凭据 | `:62` |
| `STAGE_DIR` | `/tmp/wally_debug/cursor_prompts` | Cursor prompt 跨事件暂存 | `.cursor/hooks/cursor_token_collect.py:75` |
| `CODEBUDDY_SOURCES` | `("ide_index","cli_jsonl")` | 旧版无 `client` 字段记录的反推依据 | `.codebuddy/hooks/_token_common.py:77` |

---

## 5. 外部目标与凭据安全规则

| 下游目标 | 地址/目录配置来源 | 凭据存储与脱敏规则 | 未配置时的默认回退行为 | 源码锚点 |
|---|---|---|---|---|
| Git CLI | `git_branch()` argv 固定；仓库根由 `find_repo()` 推导 | 无凭据；`stderr=DEVNULL` 不落日志 | Git 不可用 → 分支 `""` → 采集 no-op / SOP 路由阻断 | `.codebuddy/hooks/_token_common.py:237-255` |
| letsencrypt 上游 | `Dockerfile:10` 固定 `https://github.com/letsencrypt/letsencrypt` | 公开仓库，无凭据 | clone 失败即构建失败 | `Dockerfile:10` |
| token / claim 账本 | `WALLY_TOKEN_CLAIMS` 或 `~/.wally/wally-init/` | 不写日志、不提交；路径越界即拒 | 账本缺失 → 空账本 → 报告写「不可假定零用量」note | `.codebuddy/hooks/_token_common.py:551-553,452-463` |
| Codex 运行时 | `WALLY_CODEX_STATE_DIR` / `CODEX_HOME` | 只读 SQLite；不读取无关会话内容 | 目录缺失 → `scan_status=missing` / 回填失败 | `.codex/hooks/codex_token_collect.py:40-43,289-301` |
| LLM / API Key | 本仓无 LLM 调用、无 API Key 读取点 | 不适用 | 不适用 | 全仓 `Grep getenv` 仅命中上述 8 个变量 |

覆盖优先级与字段语义见 [SOP 任务模型](../business/domain-models/sop-task.md)；未就绪阶段的处置见 [错误码字典](error-codes.md) 与 [构建与单测映射](../operations/dev-and-test.md)。
