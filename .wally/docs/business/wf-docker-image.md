---
kind: workflow
scope: WF-05
status: draft
origin: generated
source_paths: [Dockerfile, README.md, .wally/config.json, .wally/install-state.json]
symbols: [FROM, RUN, EXPOSE, ENTRYPOINT]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/install-state.md, operations/deployment-and-runtime.md]
---

# `WF-05` · 容器镜像构建与证书申请

本仓的产品本体是一个 letsencrypt Docker 镜像：构建期在 `ubuntu:14.04` 上安装 git、克隆上游 letsencrypt 客户端并预热 certonly 帮助命令；运行期以 letsencrypt-auto 为唯一入口，通过 80/443 端口完成 ACME 质询并把证书写入挂载卷。README 中的运行示例含未解析占位符，故本仓 deploy/it 执行方法仍处于 `readiness: pending`。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
构建期: docker build .
  → Dockerfile:1 FROM ubuntu:14.04
    ├─ [Step 1: 维护者] Dockerfile:3 MAINTAINER Maksym Nebot <...@accenture.com>
    ├─ [Step 2: 工具链] Dockerfile:5-8
    │    ├─ apt-get update
    │    ├─ apt-get -y install git
    │    ├─ apt-get clean
    │    └─ rm -rf /var/lib/apt/lists/*
    ├─ [Step 3: 上游] Dockerfile:10 git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt
    ├─ [Step 4: 预热] Dockerfile:11 /opt/letsencrypt/letsencrypt-auto certonly --help
    └─ [Step 5: 边界] Dockerfile:13 EXPOSE 80 443

运行期: docker run ... adop/letsencrypt:VERSION -c "command"
  → Dockerfile:15 ENTRYPOINT ["/opt/letsencrypt/letsencrypt-auto"]
    ├─ 宿主挂载 <store-path> → /etc/letsencrypt（README.md:19-20,30）
    ├─ 宿主端口映射 80:80 / 443:443（README.md:18-19）
    └─ README.md:28 certonly --standalone -d ${DOMAIN_NAME} --text
         --register-unsafely-without-email --agree-tos
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数 / 指令（`路径:行号`） | 精确规则 / 阈值 / 字面量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 基础镜像 | `FROM`（`Dockerfile:1`） | `ubuntu:14.04`，无版本浮动标签 | 固定旧版基础镜像，构建期不可变 | 镜像层固化 |
| 工具安装 | `RUN`（`Dockerfile:5-8`） | `apt-get -y install git` → `apt-get clean` → `rm -rf /var/lib/apt/lists/*` | 任一命令非 0 即构建失败 | 镜像层含 git，无 apt 缓存 |
| 源码获取 | `RUN`（`Dockerfile:10`） | `git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt` | clone 失败即构建失败，无重试 | `/opt/letsencrypt` 目录落成 |
| 启动预热 | `RUN`（`Dockerfile:11`） | `letsencrypt-auto certonly --help` 退出码 0 | 非 0 即构建失败 | 验证 CLI 可执行 |
| 端口暴露 | `EXPOSE`（`Dockerfile:13`） | `80 443` | 仅声明，实际映射由 `docker run -p` 决定 | 网络边界声明 |
| 入口固定 | `ENTRYPOINT`（`Dockerfile:15`） | exec 形式 `["/opt/letsencrypt/letsencrypt-auto"]`，非 shell 形式 | 宿主参数整体追加为 argv | 容器进程唯一入口 |
| 证书卷 | 运行约定（`README.md:19-20,30`） | `-v <store-path>:/etc/letsencrypt` | 未挂载时证书写入容器临时层，重启丢失 | 证书持久化依赖宿主卷 |
| 未解析变量 | 运行示例（`README.md:28,30`） | `${DOMAIN_NAME}`、`<container-name>`、`<store-path>`、`<network-name>`、`VERSION` 均为占位符 | 直接执行会失败；必须在宿主注入真实值 | `.wally/config.json` 中 deploy/it 标 `pending` |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> Base: FROM ubuntu:14.04
    Base --> Tooled: apt install git + clean
    Tooled --> Sourced: git clone letsencrypt
    Sourced --> Warmed: certonly --help 退出 0
    Warmed --> Exposed: EXPOSE 80 443
    Exposed --> ImageReady: ENTRYPOINT 固化
    ImageReady --> Running: docker run 注入参数与卷
    Running --> CertificatesIssued: certonly 成功并写入 /etc/letsencrypt
```

- **不可违反的业务不变量**：容器入口必须是已克隆的 `/opt/letsencrypt/letsencrypt-auto`（`Dockerfile:11,15`），禁止改写为 shell 拼接；80/443 是 ACME standalone 质询的硬依赖（`Dockerfile:13`、`README.md:18-19`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 构建期 apt 失败 | `RUN` 链任一非 0（`Dockerfile:5-8`） | Docker 构建中止，层不提交；重跑 `docker build` |
| 上游仓库不可达 | `git clone` 非 0（`Dockerfile:10`） | 构建中止；无内置镜像缓存或重试 |
| 预热失败 | `certonly --help` 非 0（`Dockerfile:11`） | 构建中止，不产出镜像 |
| 运行参数占位符未替换 | `README.md:17-30` 中的 `<...>` / `${DOMAIN_NAME}` | 运行时失败；脚本需注入真实值，禁止把占位符提交为配置 |
| 证书卷未挂载 | 缺少 `-v <store-path>:/etc/letsencrypt`（`README.md:19-20`） | 证书写入容器可写层，容器删除即丢失 |
| 部署/IT 无执行方法 | `.wally/config.json:8,20` 的 `readiness: pending` | SOP 中判 BLOCKED 并请求缺口信息，不自动跳过 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 修改基础镜像或安装命令：`Dockerfile:1-8` 变更后必须重新验证 `Dockerfile:10-11` 的路径与可执行性（旧 `ubuntu:14.04` 的 CA/SSL 兼容性）。
2. 修改入口：`Dockerfile:15` 的 exec 形式不可改为 shell 形式，否则宿主参数不再作为 argv 传入。
3. 修改运行示例：`README.md:17-30` 的占位符需与 `.wally/config.json:9-25` 的 `gaps` 同步；真实命令到位后同时把 `readiness` 从 `pending` 改为 `ready` 并填 `command`/`guide`，且需静态验证后才算就绪。
4. 许可证边界：`LICENSE.md`、`LICENSES.md`、`NOTICES.md` 随镜像分发，改动构建资产时核对清单（见 [认知边界声明](../operations/boundary.md)）。
5. 验证命令：`docker build .`（构建期）；运行期需用户提供真实域名与卷路径，本仓未提供可自动执行的 IT 命令。

执行适配器与阈值策略见 [配置手册](../contracts/configuration.md)，部署产物细节见 [部署与运行时](../operations/deployment-and-runtime.md)。
