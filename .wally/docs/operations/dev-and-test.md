---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [.wally/scripts/create_task.py, .wally/scripts/sop_context.py, .codebuddy/hooks/_token_common.py, .codebuddy/scripts/token_report.py, Dockerfile, .wally/config.json, .wally/profiles/project.md]
symbols: [main, create, route, sync_task_store, patch_overview]
upstream: [INDEX.md]
downstream: []
---

# 构建启动与单测验证手册（Agent Verification Playbook）

本仓**没有** `pyproject.toml`、`requirements.txt`、`Makefile` 或 `tests/` 目录（已对 `git ls-files` 全量核对），因此没有可执行的自动化测试套件与覆盖率门禁。可执行的验证是 CLI 自检、Hook 静默退出验证与 Docker 构建；SOP 中 Deploy/IT 因 `.wally/config.json:3-26` 标记 `readiness: pending` 而处于 BLOCKED，不得伪称已通过。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源（`路径:行号`） | 备注 / 前置环境变量 |
|---|---|---|---|
| 运行环境 | Python 3（源码使用 `from __future__ import annotations`、`dict|None`、f-string，需 3.10+ 解析联合类型注解） | `.codebuddy/hooks/_token_common.py:47,86` | 仓库未声明最低版本，按语法推断，**未找到**显式版本约束 |
| 安装依赖 | 无需安装；全部脚本仅用 stdlib | `.codebuddy/hooks/_token_common.py:49-60` | 不新增运行依赖 |
| SOP 路由自检 | `python3 .wally/scripts/sop_context.py --repo .` | `.wally/scripts/sop_context.py:394-421` | 当前分支无绑定任务，预期输出引导文案并退出 1 |
| 检查点自检 | `python3 .wally/scripts/sop_context.py --repo . --checkpoint implement` | `:416-419` | 有缺口时退出 3，须用户逐字确认 |
| 任务创建参数自检 | `python3 .wally/scripts/create_task.py --help` | `.wally/scripts/create_task.py:164-169` | 不实际创建任务 |
| 账本模块导入 | `python3 -c "import sys;sys.path.insert(0,'.codebuddy/hooks');import _token_common"` | `.codebuddy/hooks/_token_common.py:1-666` | 纯 stdlib，应无第三方依赖错误 |
| 报告 CLI 自检 | `python3 .codebuddy/scripts/token_report.py --repo .` | `.codebuddy/scripts/token_report.py:430-484` | 无任务时应输出 `[ERROR] Cannot find 00-overview.md`，不改文档 |
| 采集器静默退出 | `python3 .codebuddy/hooks/stop_token_collect.py </dev/null` | `.codebuddy/hooks/stop_token_collect.py:425-431` | 无 payload 时应退出 0 并写 debug 日志 |
| 镜像构建 | `docker build .` | `Dockerfile:1-15` | 构建期联网克隆 letsencrypt 上游 |
| 全量单测 | **未找到**可执行命令 | 无 `tests/`、无 `pyproject.toml` | 不得伪造 `pytest` 命令 |
| 单文件/单用例 | **未找到** | 同上 | — |
| 静态检查 / Lint | **未找到**配置 | 无 `.flake8`/`pyproject.toml`/`ruff.toml` | 源码内仅 `# noqa` / `# pylint` 局部注释 |

## 2. 源码模块 → 必跑回归测试映射表（Module-to-Test Map）

> 仓库无自动化测试文件；下表给出「改动模块 → 必须的等价人工/CLI 验证」，不虚构测试文件名。

| 被修改的源码文件 / 目录 | 必跑验证动作 | 关键验证契约点 | 精确运行命令 |
|---|---|---|---|
| `.wally/scripts/create_task.py` | 参数自检 + 在临时仓库走完一次创建 | 名称/分支校验、绑定规则存在性、原子 rename、`execution.json` 内容 | `python3 .wally/scripts/create_task.py --help` |
| `.wally/scripts/sop_context.py` | 路由自检 + 三个检查点 | BRANCH/RULES/PHASE 正则、退出码 0/1/3、Hook JSON 结构 | `python3 .wally/scripts/sop_context.py --repo . --checkpoint implement` |
| `.codebuddy/hooks/_token_common.py` | 导入自检 + 四副本哈希比对 | `normalize_usage` 7 键不变量、`merge_cumulative_usage` 最大值语义、`os.replace` 原子写 | `sha256sum .*/hooks/_token_common.py` |
| 任一采集器 | 空 payload 静默退出 + 禁用分支 no-op | 2.5s 截止、`token_work_disabled`、不写账本 | `python3 <collector> </dev/null` |
| `.codebuddy/scripts/token_report.py` | 报告自检 + 三副本哈希比对 | 空表占位、标记唯一性、Credit 隐藏规则 | `python3 .codebuddy/scripts/token_report.py --repo .` |
| `Dockerfile` | `docker build .` | apt 清理、clone 路径、预热命令、ENTRYPOINT exec 形式 | `docker build .` |
| `.wally/config.json` | 创建任务观察执行状态注解 | `readiness=pending` → BLOCKED，`gaps` 输出 | 修改后需重新走 `create_task.py --help` 并在临时仓库验证 |

## 3. 测试环境隔离与 Mock / Fixture 编写规范

1. **仓库隔离**：所有 CLI 验证在 `tempfile.TemporaryDirectory` 复制的临时仓库进行，禁止在当前任务目录创建测试任务；`.wally/scripts/create_task.py:150` 自身即用 `TemporaryDirectory(prefix=".new-task-")` 暂存。
2. **归属账本隔离**：设置 `WALLY_TOKEN_CLAIMS` 指向临时文件，避免污染真实 `~/.wally/wally-init/token_claims.json`（`.codebuddy/hooks/_token_common.py:67-69,551-553`）。
3. **Codex 状态隔离**：设置 `WALLY_CODEX_STATE_DIR` 指向临时目录，避免读取真实会话游标与绑定（`.codex/hooks/codex_token_collect.py:40-43`）。
4. **注入点**：采集器经 stdin JSON 接收 payload，可用 `printf '<json>' | python3 <collector>` 注入模拟事件；所有脚本均不读取外部配置密钥。
5. **时间预算**：Hook 内部 2.5s 截止（`.codebuddy/hooks/_token_common.py:81`），模拟事件应在此内完成；超时属预期保护行为。
6. **提交禁令**：禁止提交 `token.json`、`token_claims.json`、`/tmp/wally_debug/` 日志与任何任务账本；`.gitignore:5` 已排除 `token.json`。

## 4. 质量门禁与证据要求

`.wally/profiles/project.md:11-14` 声明默认增量覆盖率阈值（普通业务 80%/70%、核心逻辑 90%/80%、高风险基础设施 90%/85%），但本仓**未找到**可执行的覆盖率采集命令与测试配置，故这些阈值当前**不适用**，不得声称达标。`.wally/versions/3f84e7245abcc75d/core/gates.md:18-24` 要求「先写暴露问题的测试、Red 必须是断言失败而非环境失败」，文档类改动不伪造 Red/Green（`:23`）。本次 CodeWiki 生成属于纯文档增量，未执行任何测试；相关未验证项已在最终验收报告中声明。

排障入口见 [排障 Runbook](runbook-and-observability.md)，环境配置见 [配置手册](../contracts/configuration.md)。
