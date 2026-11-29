---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [Dockerfile, .wally/scripts/sop_context.py, .wally/scripts/create_task.py, .codebuddy/hooks/_token_common.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, .wally/install-state.json]
symbols: [main, route, create, sync_task_store, synchronize, patch_overview]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md]
---

# 系统技术架构

本仓不是常驻服务，而是「letsencrypt 容器镜像」与「Wally SOP 事件驱动工具链」两套并行运行形态：前者以 `Dockerfile:15` 的 `ENTRYPOINT` 为唯一进程入口，后者由 IDE/CLI Hook 在每次事件时短生命周期拉起 Python 脚本，全部状态落在任务目录与仓库外账本中。分层红线是——业务规则只认绑定版本的 Core 文件，用量计量只认 `token.json` 账本，任何层都不得硬编码内部平台地址或凭据。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["事件触发层"]
        Docker["容器入口 ENTRYPOINT (Dockerfile:15)"]
        Hook["IDE / CLI Hook (settings.json)"]
        Operator["人工 CLI create_task (.wally/scripts/create_task.py:164)"]
    end
    subgraph orch ["SOP 路由与规则层"]
        Router["SOP 路由 route (.wally/scripts/sop_context.py:87)"]
        Creator["任务创建 create (.wally/scripts/create_task.py:69)"]
        Core["绑定 Core 规则 (.wally/versions/3f84e7245abcc75d/core/workflow.md:1)"]
    end
    subgraph collect ["用量采集层"]
        Common["共享采集底座 (.codebuddy/hooks/_token_common.py:639)"]
        Codex["Codex 状态同步 (.codex/hooks/codex_token_collect.py:431)"]
    end
    subgraph persist ["持久化层"]
        Ledger["token.json 账本 (.codebuddy/hooks/_token_common.py:466)"]
        Claim["归属账本 (.codebuddy/hooks/_token_common.py:571)"]
        Plan["任务快照 (.wally/plans/)"]
    end
    Docker --> Router
    Hook --> Router
    Hook --> Common
    Operator --> Creator
    Router --> Core
    Creator --> Plan
    Common --> Ledger
    Common --> Claim
    Codex --> Ledger
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 事件触发层 | `Dockerfile:1-15`、`.claude/settings.json:1-38`、`.codebuddy/settings.json:1-38`、`.codex/hooks.json:1-90`、`.cursor/hooks.json:1-43` | 容器启动、Hook 事件注册、命令拼装与超时声明 | 禁止在 Hook 命令里内联业务逻辑；命令须保持 `python3 <脚本>` 形态 |
| SOP 路由与规则层 | `.wally/scripts/sop_context.py:1-474`、`.wally/scripts/create_task.py:1-177`、`.wally/versions/3f84e7245abcc75d/core/*.md` | 分支→任务路由、门禁检查点、确认令牌、不可变任务快照创建 | 禁止用「最新规则」替代绑定版本（`.wally/scripts/sop_context.py:131-132`） |
| 用量采集层 | `.claude/hooks/claude_token_collect.py:1-202`、`.codebuddy/hooks/stop_token_collect.py:1-431`、`.cursor/hooks/cursor_token_collect.py:1-250`、`.codex/hooks/codex_token_collect.py:1-614`、`.codebuddy/hooks/_token_common.py:1-666` | 解析 IDE/CLI 会话、规范化用量、按 `request_id` 增量合并 | 采集器禁止写 SOP overview；只有 `token_report.py` 负责渲染（`.codebuddy/hooks/stop_token_collect.py:16-17`） |
| 持久化层 | `.wally/plans/*/token.json`、`~/.wally/wally-init/token_claims.json`、`.wally/install-state.json:1-56`、`.wally/config.json:1-27` | 用量明细、跨任务归属、安装状态与部署/IT 执行方法 | 账本写入必须经 `write_json()` 的 `os.replace` 原子替换（`.codebuddy/hooks/_token_common.py:444-449`） |

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

容器形态只有一条线性链，无后台守护线程；Hook 形态则由宿主事件反复拉起，进程级「停机」体现为硬截止自杀。

```text
Dockerfile:15 ENTRYPOINT ["/opt/letsencrypt/letsencrypt-auto"]
  ├─ [1. base] Dockerfile:1 FROM ubuntu:14.04
  ├─ [2. tooling] Dockerfile:5-8 apt-get install git → apt-get clean → 清 /var/lib/apt/lists/*
  ├─ [3. source] Dockerfile:10 git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt
  ├─ [4. warmup] Dockerfile:11 /opt/letsencrypt/letsencrypt-auto certonly --help
  └─ [5. boundary] Dockerfile:13 EXPOSE 80 443 → Dockerfile:15 移交参数给 ENTRYPOINT

Hook 进程（以 CodeBuddy Stop 为例）:
.codebuddy/settings.json:8 python3 .codebuddy/hooks/stop_token_collect.py
  ├─ [0. deadline] .codebuddy/hooks/_token_common.py:112 install_deadline() → 2.5s SIGALRM → os._exit(0)
  ├─ [1. input] .codebuddy/hooks/_token_common.py:153 read_stdin_json() → 非阻塞读完即解析
  ├─ [2. locate] .codebuddy/hooks/_token_common.py:210 find_repo() → .codebuddy/hooks/_token_common.py:258 find_task_dir()
  ├─ [3. scan] .codebuddy/hooks/stop_token_collect.py:236 scan_ide() 或 :319 scan_cli()
  ├─ [4. merge] .codebuddy/hooks/_token_common.py:639 sync_task_store() → :466 merge_store() → :444 write_json()
  └─ [5. exit] .codebuddy/hooks/stop_token_collect.py:431 sys.exit(0)（任何异常均不阻塞宿主）
```

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 事件去重与幂等 | `sync_task_store()`（`.codebuddy/hooks/_token_common.py:639-666`） | 按 `request_id` 建记录字典，重复事件走 `merged` 分支并保留首次 `branch`；同一回合多次事件不会重复计数 |
| 跨任务归属隔离 | `foreign_ids()`（`.codebuddy/hooks/_token_common.py:613-636`） | 同时查兄弟任务 `token.json` 与仓库外 claim ledger；归属先到先得，避免单窗口多任务互相污染 |
| 并发写入互斥 | `file_lock()`（`.codebuddy/hooks/_token_common.py:396-441`） | 基于 `flock` 非阻塞 `LOCK_EX|LOCK_NB`，最多等 `LOCK_WAIT_SEC=0.4s`（`:84`），超时跳写由下个事件重试 |
| 硬性不阻塞宿主 | `install_deadline()`（`.codebuddy/hooks/_token_common.py:112-140`） | `HOOK_DEADLINE_SEC=2.5`（`:81`）早于宿主 3s 超时；SIGALRM → `os._exit(0)`，增量语义使中止安全 |
| 路径穿越防护 | `is_relative_to()` / `inside()`（`.wally/scripts/sop_context.py:62-77`、`.wally/scripts/create_task.py:77-81`） | 所有仓库内路径先 `resolve()` 再校验包含关系，越界即抛 `ValueError` |
| 门禁与例外授权 | `checkpoint_issue()` / `require_confirmation()`（`.wally/scripts/sop_context.py:260-290,325-345`） | 仅 implement/deploy/it 三类显式检查点可产生待确认；fingerprint 绑定 scope+evidence，令牌过期即失效 |
| 分支级采集禁用 | `token_work_disabled()`（`.codebuddy/hooks/_token_common.py:223-234`） | `main/master/release*` 立即 no-op；各采集器入口均调用（如 `.claude/hooks/claude_token_collect.py:184`） |
| 用量口径统一 | `normalize_usage()`（`.codebuddy/hooks/_token_common.py:294-360`） | 抹平 Cursor/CodeBuddy/Claude 字段拼写差异，强制 `input = uncached + cache_read + cache_write` |
| 外部黑盒降级 | `refresh_codex()`（`.codebuddy/scripts/token_report.py:402-414`） | Codex 回填不可用时保留既有账本并在报告写入 note，不伪造完成状态 |

## 4. 源码目录零遗漏对账

仓库全部顶层与二级源码载体均已映射到 [组件技术架构总表](../architecture/index.md) 或 [认知边界声明](../operations/boundary.md)，未映射目录数为 `0`：

| 顶层源码载体 | 归档位置 | 角色 |
|---|---|---|
| `Dockerfile`、`README.md`、`LICENSE.md`、`LICENSES.md`、`NOTICES.md` | `operations/deployment-and-runtime.md`、`operations/boundary.md` | 镜像构建资产与许可证边界 |
| `.wally/scripts/`、`.wally/core/`、`.wally/versions/`、`.wally/rules/`、`.wally/profiles/` | `architecture/wally-sop-cli.md`、`business/index.md` | SOP 引擎与规则快照 |
| `.claude/`、`.codebuddy/`、`.codex/`、`.cursor/`、`.windsurf/`、`.agent/`、`.github/` | `architecture/token-collector-hooks.md`、`architecture/index.md` 的 Tier 3 表 | Hook、Skill 镜像与规则分发 |
| `.wally/docs/apis/` 等 SOP 权威文档 | [INDEX.md](../INDEX.md) 外部引用清单 | 只链接、不改写，详见 [知识路由策略](../operations/boundary.md) |

组件清单与依赖边见 [模块依赖矩阵](../architecture/module-dep-matrix.md)，端到端执行流见 [主干调用链全景](callchain-panorama.md)。
