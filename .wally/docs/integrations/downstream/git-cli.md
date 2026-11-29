---
kind: downstream-contract
scope: git-cli
status: draft
origin: generated
source_paths: [.wally/scripts/sop_context.py, .codebuddy/hooks/_token_common.py, .claude/hooks/claude_token_collect.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, Dockerfile]
symbols: [git_branch, find_repo, route, refresh_codex]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：`git` CLI（外部黑盒）

`git` 是本仓唯一的系统级外部进程依赖，承担两类职责：识别当前分支（SOP 路由与采集门禁的前置条件）与获取上游 letsencrypt 源码（构建期 `git clone`）。本仓只包含调用侧 argv 拼装与 stdout 解析，Git 服务端与命令行内部实现均为黑盒，严禁推测其内部行为。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `git_branch()` 四份实现：`_token_common.py`、`token_report.py` 各一份，`sop_context.py` 内联一份 | `.codebuddy/hooks/_token_common.py:237-255`、`.codebuddy/scripts/token_report.py:65-78`、`.wally/scripts/sop_context.py:90-95` |
| 底层传输基类 | `subprocess.check_output` / `subprocess.run`，全部 argv 列表、**无 `shell=True`** | `.codebuddy/hooks/_token_common.py:243-249`、`.codebuddy/scripts/token_report.py:68-73`、`.wally/scripts/sop_context.py:90-92` |
| 端点与超时配置键 | `GIT_TIMEOUT_SEC = 1.0`（采集端）／`timeout=3`（报告端与 SOP 路由） | `.codebuddy/hooks/_token_common.py:83`、`.codebuddy/scripts/token_report.py:72`、`.wally/scripts/sop_context.py:92` |
| 公共请求信封格式 | `["git", "symbolic-ref", "--short", "--quiet", "HEAD"]` 优先，失败回退 `["git", "branch", "--show-current"]` | `.codebuddy/hooks/_token_common.py:238-241` |
| 下游成功判定条件 | `returncode == 0` 且 `stdout.strip()` 非空；路由侧无分支即中止 | `.wally/scripts/sop_context.py:93-95`、`.codebuddy/hooks/_token_common.py:250-252` |
| 构建期职责 | `RUN git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt` | `Dockerfile:10` |

---

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

> 修改 `git_branch()` 的 argv 或超时前，必须逐一核对以下全部调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `git_branch()` | Claude `main()` | [`wf-token-collection.md`](../../business/wf-token-collection.md) | `.claude/hooks/claude_token_collect.py:183` |
| `git_branch()` | CodeBuddy `main()` | [`wf-token-collection.md`](../../business/wf-token-collection.md) | `.codebuddy/hooks/stop_token_collect.py:386` |
| `git_branch()` | Cursor `main()` | [`wf-token-collection.md`](../../business/wf-token-collection.md) | `.cursor/hooks/cursor_token_collect.py:216` |
| `git_branch()` | Codex `process_hook()` | [`wf-token-collection.md`](../../business/wf-token-collection.md) | `.codex/hooks/codex_token_collect.py:536` |
| 内联 `subprocess.run` | `sop_context.route()` | [`wf-sop-routing.md`](../../business/wf-sop-routing.md) | `.wally/scripts/sop_context.py:90` |
| `git_branch()` | `token_report.main()` | [`wf-token-report.md`](../../business/wf-token-report.md) | `.codebuddy/scripts/token_report.py:448` |
| `git -C <root> branch --show-current` | `.codex/hooks.json` 等 Hook 命令中的 repo-root 探测 | Hook 命令拼装 | `.codex/hooks.json:8`、`.claude/settings.json:8` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `git_branch(repo: Path) -> str` | `symbolic-ref --short --quiet HEAD` → `branch --show-current` | 读 | 两条命令顺序回退，无副作用 | `.codebuddy/hooks/_token_common.py:237-255` |
| 2 | `git_branch(repo: Path) -> str`（报告内联版） | `branch --show-current` | 读 | 异常返回 `""` | `.codebuddy/scripts/token_report.py:65-78` |
| 3 | 内联 `subprocess.run` | `git -C <root> branch --show-current` | 读 | 非 0 返回码 → `branch=""` → 中止路由 | `.wally/scripts/sop_context.py:90-95` |
| 4 | Hook 命令 `git rev-parse --show-toplevel` | 仓库根探测 | 读 | 失败 `|| exit 0`，不阻塞宿主 | `.codex/hooks.json:8`、`.claude/settings.json:8` |
| 5 | Dockerfile `RUN git clone` | 克隆 letsencrypt 上游 | 写（构建期） | 构建时执行一次，无重试 | `Dockerfile:10` |

---

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `git_branch()` → `git` 子进程（`.codebuddy/hooks/_token_common.py:237-255`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

```json
{
  "argv_primary": ["git", "symbolic-ref", "--short", "--quiet", "HEAD"],
  "argv_fallback": ["git", "branch", "--show-current"],
  "cwd": "<repo 绝对路径>",
  "stderr": "subprocess.DEVNULL",
  "timeout": 1.0
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `argv[0]` | `str` | 必填 | `"git"` | 常量字面量，禁止拼接 shell 字符串 | `:238`、`:241` |
| `argv[1]` | `str` | 必填 | `"symbolic-ref"` / `"branch"` | 优先级回退 | `:238`、`:240` |
| `argv[2]` | `str` | 必填 | `"--short"` / `"--show-current"` | 固定标志 | `:238`、`:240` |
| `argv[3]` | `str` | 主命令必填 | `"--quiet"` | 抑制 detached HEAD 报错 | `:238` |
| `argv[4]` | `str` | 主命令必填 | `"HEAD"` | 固定 ref | `:238` |
| `cwd` | `str` | 必填 | `str(repo)` | `find_repo()` 返回值 | `:246` |
| `stderr` | `int` | 必填 | `subprocess.DEVNULL` | 丢弃 Git 诊断输出 | `:247` |
| `timeout` | `float` | 必填 | `GIT_TIMEOUT_SEC = 1.0` | 防阻塞 IDE Hook | `:83,248` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `stdout` | `bytes` | `decode("utf-8", errors="replace").strip()`；非空即返回 | `:250-252` |
| `returncode != 0` | — | 异常被 `except Exception: pass` 吞掉，尝试下一条命令 | `:253-254` |
| 两条命令均失败 | — | 返回 `""`；调用方据此让采集器 no-op | `:255` |
| 路由侧 `branch == ""` | — | `raise ValueError("Cannot route SOP without an actual Git branch; resolve Git state first.")` | `.wally/scripts/sop_context.py:94-95` |
| 报告侧 `token_work_disabled("")` | — | 返回 0 并打印 `[SKIP]`，不报错 | `.codebuddy/scripts/token_report.py:449-451` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `subprocess.TimeoutExpired` | 1s / 3s 内未返回 | 采集端吞异常并回退下一条命令；报告端返回 `""` → SKIP | `.codebuddy/hooks/_token_common.py:253-254`、`.codebuddy/scripts/token_report.py:77-78` |
| `OSError`（git 不在 PATH） | 工具缺失 | 同上，最终返回 `""` | 同上 |
| 多任务同分支 | 非 Git 错误，路由层冲突 | `raise ValueError("Multiple SOP tasks match branch ...")`，退出码 1 | `.wally/scripts/sop_context.py:105-107` |
| `main/master/release*` 分支 | 集成分支 | `token_work_disabled()` 返回 `True`，采集器立即 no-op（非错误） | `.codebuddy/hooks/_token_common.py:223-234` |

---

## 5. 外部黑盒边界与不可见范围

| 边界目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| Git CLI | `.codebuddy/hooks/_token_common.py:237-255` | argv 列表、超时 1s、stdout 解析、两级回退 | Git 内部实现、ref 解析细节、宿主 PATH 配置 |
| letsencrypt 上游仓库 | `Dockerfile:10-11` | `git clone` 目标路径 `/opt/letsencrypt`、`letsencrypt-auto certonly --help` 预热 | 上游仓库内容、ACME 协议实现、证书签发服务端 |
| Hook 命令中的 repo-root 探测 | `.codex/hooks.json:8`、`.claude/settings.json:8` | `git rev-parse --show-toplevel` + `\|\| exit 0` | 宿主 shell 环境与工作目录 |

---

## 6. 共变耦合与修改清单（Co-Change Playbook）

- **修改分支识别逻辑**：同步四处实现——`.codebuddy/hooks/_token_common.py:237-255`、`.codebuddy/scripts/token_report.py:65-78`、`.wally/scripts/sop_context.py:90-95`、`.codex/hooks/codex_token_collect.py:536` 调用点；并同步 `BRANCH` 正则（`.wally/scripts/sop_context.py:19`）与 `.wally/scripts/create_task.py:102`、`.codebuddy/scripts/token_report.py:100` 的 overview 解析正则。
- **调整超时**：采集端 `GIT_TIMEOUT_SEC=1.0`（`:83`）必须小于宿主 Hook `timeout=3`；路由端 `timeout=3`（`.wally/scripts/sop_context.py:92`）需与 Hook 命令 `timeout=5` 匹配。
- **安全铁律**：所有调用保持 argv 列表形式，禁止引入 `shell=True` 或字符串拼接；Hook 命令中的 `wally_repo_root=` 探测已用 `|| exit 0` 兜底，改动不得移除。
- **验证**：在无 Git 仓库目录运行采集器应静默退出；在 `main` 分支运行应被 `token_work_disabled()` 拒绝，二者均不得产生账本写入。
