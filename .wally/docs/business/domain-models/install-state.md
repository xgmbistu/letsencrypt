---
kind: domain-model
scope: install-state
status: draft
origin: generated
source_paths: [.wally/install-state.json, .wally/scripts/create_task.py, .wally/scripts/sop_context.py, .wally/config.json]
symbols: [execution_config, create, route]
upstream: [business/domain-models/index.md, business/wf-task-bootstrap.md]
downstream: [contracts/configuration.md]
---

# 领域实体：`InstallState`（SOP 安装基线）

`InstallState` 是 wally-init 安装期固化在 `.wally/install-state.json` 的全局基线，决定绑定规则版本、阶段数、语言与受管文件哈希清单。`create_task.py` 在每次任务创建前强制校验该基线，任一不达标即拒绝创建，防止用当前规则误跑历史任务。

## 1. 实体结构与存储关系图

```mermaid
erDiagram
    INSTALL_STATE ||--o{ SOP_TASK : "revision 绑定"
    INSTALL_STATE ||--o| MANAGED_FILE : "managed_files 哈希"
    INSTALL_STATE ||--o| EXECUTION_CONFIG : "config.json 独立"
    INSTALL_STATE {
        int schema PK
        string revision
        int steps
        string language
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `schema` | `int` | 必填 | 必须为 `2`，否则拒绝创建任务 | `.wally/install-state.json:2`、`.wally/scripts/create_task.py:86` |
| `sop_version` | `str` | 必填 | `"2.0"` | `.wally/install-state.json:3` |
| `revision` | `str` | 必填 | 16 位小写 hex；决定 `rule_root = ".wally/versions/" + revision` | `.wally/install-state.json:4`、`.wally/scripts/create_task.py:88-91` |
| `profile` | `str` | 必填 | `"generic"` | `.wally/install-state.json:5` |
| `steps` | `int` | 必填 | 必须为 `6` | `.wally/install-state.json:6`、`.wally/scripts/create_task.py:86` |
| `docs` | `list[str]` | 必填 | `architecture`/`relationship`/`apis`/`sqls`/`unittest`/`integration_test`/`devops` | `.wally/install-state.json:7-15` |
| `clients` | `list[str]` | 必填 | `codex`/`cursor`/`codebuddy`/`claude`/`windsurf`/`copilot`/`antigravity` | `:16-24` |
| `commit` | `str` | 必填 | `"no"` | `:25` |
| `language` | `str` | 必填 | `"en"`（SOP 文档语言；与 CodeWiki 的 `TARGET_LANG` 独立） | `:26` |
| `managed_files` | `dict[str,str]` | 必填 | 路径 → sha256；含 23 个受管文件 | `:27-52` |
| `translation_sources` | `dict` | 必填 / `{}` | 非空即拒绝创建任务（翻译未完成） | `:53`、`.wally/scripts/create_task.py:84-85` |
| `custom_commit` | `bool` | 必填 | `false` | `:54` |
| `language_basis` | `str` | 必填 | 语言判定依据：`README.md: CJK ratio 0.0% ... English` | `:55` |

## 3. 读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确路径 | 权威写入方 | 读取消费方 | 并发与原子性机制 |
|---|---|---|---|---|
| 安装基线 | `.wally/install-state.json` | wally-init 安装期 | `.wally/scripts/create_task.py:83-90` | 只读；`managed_files` 提供漂移检测依据 |
| 绑定规则 | `.wally/versions/<revision>/core/*.md` | wally-init 安装期 | `.wally/scripts/create_task.py:92-94`、`.wally/scripts/sop_context.py:148-151` | 不可变；修改需升 revision |
| 模板 | `.wally/versions/<revision>/plans-template/` | wally-init 安装期 | `.wally/scripts/create_task.py:105-113` | 不可变；`{{STEPS}}`/`{{RULE_ROOT}}` 占位符展开 |
| 执行配置 | `.wally/config.json` | 客户/项目 | `.wally/scripts/create_task.py:26-53` | 独立文件，非 `managed_files` 内容 |

## 4. 字段增删改共变清单（Schema Change Playbook）

1. 升级 `schema` 或 `steps`：必须同步 `.wally/scripts/create_task.py:86-87` 的校验条件与 `.wally/versions/<revision>/plans-template/` 六个模板；旧任务仍按其绑定版本解释，不回改。
2. 升 `revision`：新增 `.wally/versions/<new-revision>/` 完整快照，再把 `.wally/install-state.json:4` 指向新值；禁止原地修改旧版本目录（`.wally/scripts/sop_context.py:131-132`）。
3. 修改 `managed_files`：每个文件哈希需与实际内容一致，否则安装态被视为漂移；该文件本身由 wally-init 生成，Agent 不应手工编辑。
4. 语言字段独立性：`.wally/install-state.json:26` 的 SOP `language: "en"` 不决定 CodeWiki 的 `TARGET_LANG`；CodeWiki 语言按 skill 优先级另行锁定，不得混用。
5. 验证命令：`python3 -c "import json;d=json.load(open('.wally/install-state.json'));print(d['schema'],d['steps'],d['revision'])"` 应输出 `2 6 3f84e7245abcc75d`。

配置优先级与执行方法见 [配置手册](../../contracts/configuration.md)，创建流程见 [WF-01](../wf-task-bootstrap.md)。
