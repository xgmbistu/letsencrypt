---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [.wally/scripts/create_task.py, .wally/install-state.json, .wally/config.json, .wally/versions/3f84e7245abcc75d/plans-template/00-overview.md]
symbols: [main, create, execution_config, templates, method_configured, is_relative_to]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/sop-task.md, contracts/configuration.md]
---

# `WF-01` · 绑定规则的任务创建

开发者在已确认的任务分支上执行一次 `create_task.py`，把不可变的 SOP 规则快照、项目策略与执行方法配置固化为一个任务目录。该流程一次性、同步、无 Git 操作，产物经临时目录原子暴露，失败不留下半成品任务。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
CLI: python3 .wally/scripts/create_task.py <name> --branch <b> [--repo-root .]
  → .wally/scripts/create_task.py:164 main()
    ├─ [argparse] :165-169 注册 name / --branch(必填) / --repo-root(默认.)
    └─ :171 create(repo_root, name, branch)
         ├─ [Step 1: 参数准入] :71-75
         │    ├─ name 不匹配 \d{4}-\d{2}-\d{2}_[\w.-]+ 或末尾 "." → ValueError
         │    ├─ datetime.strptime(name[:10], "%Y-%m-%d") 校验真实日期
         │    └─ branch 空 / 含 |`\n\r / ∈{main,master,HEAD} → ValueError
         ├─ [Step 2: 边界守卫] :77-81 inside(rel) → resolve() 后 is_relative_to(root)
         ├─ [Step 3: 基线校验] :83-94
         │    ├─ translation_sources 非空 → 拒绝（翻译未完成）
         │    ├─ schema!=2 或 steps!=6 → 拒绝（需升级初始化）
         │    └─ revision 非 16 位 hex / 四个 core 文件缺失 → 拒绝
         ├─ [Step 4: 分支唯一] :95-104 遍历既有 */00-overview.md 的 Branch 行
         ├─ [Step 5: 模板展开] :105-113 templates() 读 plans-template/*，替换 {{STEPS}}/{{RULE_ROOT}}
         ├─ [Step 6: 配置快照] :114-115 execution_config() → files["execution.json"]
         ├─ [Step 7: 执行状态注解] :117-146
         │    └─ deploy/it 各按 method_configured + readiness 写 BLOCKED/PENDING/SKIPPED
         └─ [Step 8: 原子落盘] :148-159
              ├─ task.parent.mkdir(parents=True, exist_ok=True)
              ├─ tempfile.TemporaryDirectory(prefix=".new-task-", dir=task.parent)
              └─ staged.rename(task) → 一次性暴露完整任务
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 任务名校验 | `create()`（`.wally/scripts/create_task.py:71-73`） | `not re.fullmatch(r"\d{4}-\d{2}-\d{2}_[\w.-]+", name) or name.endswith(".")` | 抛 `ValueError("task name must be YYYY-MM-DD_title without path separators")` | 无写入 |
| 日期校验 | `create()`（`:73`） | `datetime.strptime(name[:10], "%Y-%m-%d")` 抛 `ValueError` | 冒泡到 `main()` 的 `parser.exit(1, "[ERROR] ...")` | 无写入 |
| 分支校验 | `create()`（`:74-75`） | `not branch or any(c in branch for c in "\|`\n\r") or branch in ("main","master","HEAD")` | 抛 `ValueError("supply the actual non-default task branch")` | 无写入 |
| 路径逃逸守卫 | `inside()`（`:77-81`） | `not is_relative_to(path.resolve(), root)` | 抛 `ValueError("path escapes repository: ...")` | 无写入 |
| 安装基线 | `create()`（`:83-87`） | `translation_sources` 非空、`schema != 2`、`steps != 6` 任一成立 | 抛对应 ValueError | 无写入 |
| 规则修订 | `create()`（`:88-94`） | `not re.fullmatch(r"[0-9a-f]{16}", revision)` 或四个 core 文件不全 | 抛 `ValueError("invalid SOP revision")` / `missing bound SOP rule` | 无写入 |
| 分支唯一 | `create()`（`:98-104`） | `match.group(1).strip() == branch` 且任务名非 `_template` | 抛 `ValueError("branch already belongs to task: ...")` | 无写入 |
| 阶段数硬约束 | `templates()`（`:56-58`） | `steps != 6` | 抛 `ValueError("new task templates must retain all six phases")` | 无写入 |
| 执行方法判定 | `method_configured()`（`:20-23`） | `readiness != "pending"` 且 `(command or guide).strip()` 非空 | `True` → `PENDING`；`False` + pending → `BLOCKED`；`False` + 非 pending → `SKIPPED` | overview 注解 + 阶段行打 `[SKIPPED: not configured]` |
| 原子落盘 | `create()`（`:157-159`） | `task.exists()` 复查后 `staged.rename(task)` | 竞争出现同名任务即抛错，暂存目录由上下文管理器清理 | 任务目录一次性可见 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> Validating: create() 入口
    Validating --> Rejected: 参数/基线/分支任一校验失败
    Validating --> Staging: 模板与配置准备完成
    Staging --> Created: staged.rename(task)
    Staging --> Rejected: 竞争出现同名任务
    Created --> Bound: sop_context.route() 按 Branch 命中
    Rejected --> [*]
```

- **不可违反的业务不变量**：任务目录必须经 `staged.rename()` 一次性创建，禁止先 `mkdir` 再逐个写文件（`.wally/scripts/create_task.py:148-159`）；创建脚本本身不执行任何 Git 操作，分支切换由用户负责（`:160`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 同名任务重复创建 | `if task.exists(): raise ValueError("task already exists")`（`:96-97`） | 直接拒绝，不修改已有任务 |
| 暂存期间并发出现同名任务 | `if task.exists(): raise ValueError("task appeared while preparing")`（`:157-158`） | 拒绝；`TemporaryDirectory` 自动清理暂存目录 |
| 执行配置越界 | `is_relative_to(path.resolve(), Path(root).resolve())`（`:29-30`） | 抛 `ValueError("execution configuration escapes repository")` |
| 执行配置符号链接断裂 | `path.is_symlink() and not path.exists()`（`:31-32`） | 抛 `ValueError("broken execution configuration link")` |
| 执行方法 schema 非法 | `config.get("schema") != 1`（`:39-40`） | 抛 `ValueError("invalid execution configuration schema")`；`main()` 以退出码 1 报告 |
| `ready` 但无 command/guide | `method.get("readiness") == "ready" and not method_configured(method)`（`:51-52`） | 抛 `ValueError("ready execution method requires a command or guide")` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 修改模板占位符：改 `.wally/versions/<revision>/plans-template/` 内文件 → 同步 `templates()` 的 `{{STEPS}}` / `{{RULE_ROOT}}` 替换（`.wally/scripts/create_task.py:64`）→ 同步 `00-overview.md` 的标题与日期替换（`:111-113`）。
2. 修改 Branch 发现格式：三处正则必须联动——`.wally/scripts/create_task.py:102`、`.wally/scripts/sop_context.py:19`、`.codebuddy/scripts/token_report.py:100`。
3. 修改执行状态注解：`.wally/scripts/create_task.py:117-146` 与 `.wally/config.json:3-26` 的 `readiness` / `gaps` 字段必须匹配，中英文 reason 分支（`:123-127`）都要更新。
4. 验证命令：`python3 .wally/scripts/create_task.py --help`；实际创建需在独立临时仓库进行，禁止在当前分支生成任务目录。

配置优先级与字段语义见 [配置手册](../contracts/configuration.md)，任务实体字段见 [SOP 任务模型](domain-models/sop-task.md)。
