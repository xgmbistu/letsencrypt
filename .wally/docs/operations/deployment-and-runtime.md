---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [Dockerfile, README.md, .wally/config.json, .wally/install-state.json, .codebuddy/hooks/_token_common.py, .codex/hooks/codex_token_collect.py]
symbols: [ENTRYPOINT, EXPOSE, find_repo, state_dir, claim_ledger_path]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md]
---

# 部署产物、进程拓扑与持久化目录契约

本仓同时产出两类运行资产：letsencrypt 容器镜像（产品本体）与 SOP 工具链的运行期状态（任务账本、归属账本、Codex 会话状态）。前者通过 `Dockerfile` 构建，后者不打包进镜像，只在 Agent 宿主本地生成。

## 1. 构建资产清单

| 构建文件（`路径`） | 构建产物 | 注入的关键目录与运行用户约束 |
|---|---|---|
| `Dockerfile:1-15` | letsencrypt 容器镜像 | `FROM ubuntu:14.04`；`git clone ... /opt/letsencrypt`（`:10`）；`EXPOSE 80 443`（`:13`）；`ENTRYPOINT` exec 形式（`:15`） |
| `README.md:14-30` | `docker run` 使用模板（非构建资产） | 挂载 `<store-path>:/etc/letsencrypt`（`:19-20`）、端口 `-p 80:80 -p 443:443`（`:18-19`）、`--net <network-name>`（`:21`） |
| `LICENSE.md` / `LICENSES.md` / `NOTICES.md` | 许可证与声明 | 随镜像与源码分发，约束第三方组件使用 |

## 2. 运行期持久化数据目录树契约（Disk Layout Contract）

> Agent 编写涉及文件读写的逻辑前，必须严格对齐以下目录层次；仓库外路径不得硬编码为内部平台地址。

```text
<repo>/.wally/
├── install-state.json                  # 安装基线 revision/schema/steps（.wally/install-state.json:1-56）
├── config.json                         # 客户执行方法 deploy/it（.wally/config.json:1-27）
├── core/                               # 请求分类与入口规则
├── versions/3f84e7245abcc75d/          # 不可变规则快照 + plans-template
├── plans/<YYYY-MM-DD_title>/           # 任务目录
│   ├── 00-overview.md                  # 路由主键 + TOKEN_USAGE 报告块
│   ├── execution.json                  # 执行方法快照（.wally/scripts/create_task.py:114-115）
│   ├── 0[1-6]-*.md                     # 六阶段产物
│   ├── profile.md                      # 可选任务级策略
│   └── token.json                      # 运行期账本，禁止提交（.gitignore:5）
└── docs/                               # 本知识库（codewiki 管理页 + SOP 权威页）

<host>~/.wally/wally-init/
├── token_claims.json                   # 归属账本（.codebuddy/hooks/_token_common.py:67-69）
└── codex/<sha256(session_id)>.json     # Codex 会话状态与游标（.codex/hooks/codex_token_collect.py:40-48）

<host>~/.codex/
├── sessions/**/*<thread_id>.jsonl      # Codex rollout 计费来源
├── archived_sessions/**/               # 归档会话
└── state_*.sqlite                      # guardian 发现索引（只读）

/tmp/wally_debug/
├── stop_token_collect.log              # 采集器 debug 日志（.codebuddy/hooks/_token_common.py:62）
├── token-<sha256>.lock                 # flock 锁文件（:404-405）
└── cursor_prompts/<safe-id>.json       # Cursor prompt 暂存（.cursor/hooks/cursor_token_collect.py:75）
```

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与端口/协议 | 调用模块（`路径:行号`） | 安全与超时约束 |
|---|---|---|---|
| 入向监听 | `EXPOSE 80 443`（`Dockerfile:13`） | letsencrypt-auto（`:15`） | standalone 质询依赖宿主 `-p` 映射（`README.md:18-19`） |
| 本地子进程 | `git branch --show-current` / `symbolic-ref` / `rev-parse` | `.wally/scripts/sop_context.py:90-92`、`.codebuddy/hooks/_token_common.py:237-255` | argv 列表，`timeout=3`/`1.0`，`stderr=DEVNULL` |
| 本地子进程 | `python3 <codex_collector> --refresh-task <task>` | `.codebuddy/scripts/token_report.py:402-414` | argv 列表，`timeout=10`，失败转 note |
| 文件锁 | `flock` 非阻塞 `LOCK_EX|LOCK_NB` | `.codebuddy/hooks/_token_common.py:396-441` | 等待上限 0.4s，超时跳写 |
| 原子落盘 | `os.replace(temp, path)` | `.codebuddy/hooks/_token_common.py:444-449` | 临时文件带 pid 后缀，避免半写 |
| 只读 SQLite | `mode=ro` + `PRAGMA query_only = ON` | `.codex/hooks/codex_token_collect.py:349-350` | `timeout=0.05`，进度处理器在预算不足时中断查询 |
| 出向 HTTPS | `git clone https://github.com/letsencrypt/letsencrypt`（`Dockerfile:10`） | Docker 构建期 | 公开仓库、无凭据；上游内部实现为黑盒 |
| HTTP/API | 无服务端点 | 全仓 `Grep` 未发现 HTTP server 框架 | 不虚构服务拓扑 |

## 4. 目录与文件写入禁令

1. `.wally/versions/<revision>/` 与 `.wally/install-state.json` 为安装基线，禁止原地改写；升级需新增 revision 目录（`.wally/scripts/create_task.py:86-94`）。
2. `.wally/plans/<task>/token.json` 与仓库外归属账本为运行期数据，禁止提交（`.gitignore:5`）。
3. `/tmp/wally_debug/` 仅用于诊断，日志不含密钥；本仓无密钥读取点，禁止引入硬编码凭据。
4. 所有仓库内路径经 `is_relative_to()` 校验（`.codebuddy/hooks/_token_common.py` 对应的 `.wally/scripts/sop_context.py:62-77`、`.wally/scripts/create_task.py:77-81`），越界即拒。

容器运行示例与占位符见 [容器镜像工作流](../business/wf-docker-image.md)，未就绪执行方法见 [配置手册](../contracts/configuration.md)，黑盒边界见 [认知边界声明](boundary.md)。
