---
kind: domain-model
scope: sop-task
status: draft
origin: generated
source_paths: [.wally/scripts/create_task.py, .wally/scripts/sop_context.py, .wally/versions/3f84e7245abcc75d/plans-template/00-overview.md, .codebuddy/scripts/token_report.py]
symbols: [create, route, phase_link, patch_overview]
upstream: [business/domain-models/index.md, business/wf-task-bootstrap.md]
downstream: [architecture/wally-sop-cli.md]
---

# 领域实体：`SopTask`（SOP 任务快照）

`SopTask` 是 `.wally/plans/YYYY-MM-DD_title/` 下的目录级实体，承载一次开发任务从 Clarify 到 Review 的全部阶段产物、绑定规则版本与执行方法快照。它由 `create_task.py` 一次性创建，由 `sop_context.py` 按分支只读路由，由 `token_report.py` 唯一改写 overview 的 TOKEN 标记块。

## 1. 实体结构与存储关系图

```mermaid
erDiagram
    SOP_TASK ||--o| OVERVIEW : "00-overview.md"
    SOP_TASK ||--o| EXECUTION_JSON : "execution.json"
    SOP_TASK ||--o| PHASE_ARTIFACT : "01..06-*.md"
    SOP_TASK ||--o| PROFILE : "profile.md 可选"
    SOP_TASK ||--o| TOKEN_LEDGER : "token.json 运行期"
    SOP_TASK {
        string dir_name PK
        string branch
        string bound_core
        string current_phase
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / 文件路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| 目录名 | `str` | 必填 | `YYYY-MM-DD_title`，`\d{4}-\d{2}-\d{2}_[\w.-]+` 且不以 `.` 结尾 | `.wally/scripts/create_task.py:71-73` |
| `00-overview.md` 的 Branch 行 | `str` | 必填 | 主键路由字段；`\|` / 反引号 / 换行剔除后比较 | `.wally/scripts/sop_context.py:19,102-104`、`.wally/scripts/create_task.py:102` |
| `00-overview.md` 的 SOP Rules 行 | `str` | 新任务必填 | `\.wally/versions/[0-9a-f]{16}/core` | `.wally/scripts/sop_context.py:20,130-132` |
| `00-overview.md` 的 Current phase | `str` | 必填 | `01`–`06`（历史任务为 `legacy`） | `.wally/scripts/sop_context.py:21,133-136` |
| `00-overview.md` 的时间日志 | `markdown 表` | 必填（Review 门禁） | 六行 `01`–`06`，完成阶段须有 start/end/duration/rounds | `.wally/versions/3f84e7245abcc75d/core/gates.md:40-44` |
| TOKEN_USAGE 标记块 | `markdown` | 可选 | `<!-- TOKEN_USAGE_START -->` … `<!-- TOKEN_USAGE_END -->` 唯一一对 | `.codebuddy/scripts/token_report.py:31-32,422-426` |
| `execution.json.schema` | `int` | 必填 | `1` | `.wally/scripts/create_task.py:39-40` |
| `execution.json.deploy` | `object` | 必填 | `command`/`guide`/`verify`/`rollback`/`readiness`/`gaps` | `.wally/scripts/create_task.py:41-52` |
| `execution.json.it` | `object` | 必填 | `command`/`guide`/`success_criteria`/`readiness`/`gaps` | `.wally/scripts/create_task.py:41-52` |
| `readiness` | `str` | 可选 | `null` / `"pending"` / `"ready"`；`ready` 必须有 command 或 guide | `.wally/scripts/create_task.py:46-52` |
| `profile.md` | `markdown` | 可选 | 存在则替代 `.wally/profiles/project.md` | `.wally/scripts/sop_context.py:145-147` |
| `01..06-*.md` | `markdown` | 必填 | 与 `FILENAMES` 映射一致 | `.wally/scripts/sop_context.py:22-23,138-143` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径模板 | 权威写入方 | 读取消费方 | 并发与原子性机制 |
|---|---|---|---|---|
| 任务目录 | `.wally/plans/<name>/` | `create()`（`.wally/scripts/create_task.py:148-159`） | `route()`（`.wally/scripts/sop_context.py:98-104`） | `tempfile` + `staged.rename()` 原子 |
| overview | `<task>/00-overview.md` | `patch_overview()`（`.codebuddy/scripts/token_report.py:417-427`） | `route()`、`find_overview()`（`:91-106`） | 唯一标记正则替换；不唯一即拒 |
| 阶段产物 | `<task>/0[1-6]-*.md` | Agent 各阶段 | `checkpoint_issue()`（`.wally/scripts/sop_context.py:267-274`） | Implement 检查点比对模板判空 |
| execution.json | `<task>/execution.json` | `create()`（`.wally/scripts/create_task.py:114-115`） | `checkpoint_issue()`（`.wally/scripts/sop_context.py:276`） | 创建时快照，之后只读 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 修改 Branch 行格式：同步 `.wally/scripts/create_task.py:102`、`.wally/scripts/sop_context.py:19`、`.codebuddy/scripts/token_report.py:100` 三处正则，以及 `wf-task-bootstrap.md` / `wf-sop-routing.md` 两份流程页。
- 修改阶段清单：同步 `FILENAMES`（`.wally/scripts/sop_context.py:22-23`）、`.wally/scripts/create_task.py:117-146` 的 deploy/it 阶段注解、`.wally/versions/.../plans-template/` 六个模板。
- 修改 TOKEN 标记：同步 `.codebuddy/scripts/token_report.py:31-32` 与 `patch_overview()` 正则（`:419-421`），否则旧 overview 报告无法替换。
- 提交纪律：任务目录中的 `execution.json` 可提交，`token.json` 与 `_rules/` 运行期数据按项目规则处理；当前仓库 `.gitignore:5` 排除 `.wally/plans/**/token.json`。

任务创建流程见 [WF-01](../wf-task-bootstrap.md)，路由流程见 [WF-02](../wf-sop-routing.md)。
