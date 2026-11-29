---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [.wally/scripts/create_task.py, .wally/scripts/sop_context.py, .codebuddy/hooks/_token_common.py, .codex/hooks/codex_token_collect.py, .codebuddy/scripts/token_report.py, Dockerfile, .wally/config.json, .wally/install-state.json]
symbols: [is_relative_to, method_configured, foreign_ids, discover_guardians, patch_overview, token_work_disabled]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: []
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

本页汇总决定本仓结构的设计权衡，以及 Agent 修改时极易误踩的隐式耦合。最核心的两条：账本写入是「增量合并 + 原子替换」而非覆盖；规则与采集底座都以多份同哈希副本分发，改一处不改其余等于没改。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-01` | 不可变绑定规则快照 | `rule_root = ".wally/versions/" + revision`（`.wally/scripts/create_task.py:88-94`）；绑定路径正则强校验（`.wally/scripts/sop_context.py:130-132`） | 禁止用「最新规则」替代绑定版本；升级需新增 revision 目录并改 `.wally/install-state.json:4`，不改旧目录 |
| `ADR-02` | 原子创建任务目录 | `tempfile.TemporaryDirectory` + `staged.rename(task)`（`.wally/scripts/create_task.py:148-159`） | 禁止先 `mkdir` 再逐个写文件，失败会留下半成品任务；创建脚本不执行 Git 操作（`:160`） |
| `ADR-03` | 采集器增量合并 + 幂等 | `sync_task_store()` → `merge_store()` 按 `request_id` 去重（`.codebuddy/hooks/_token_common.py:639-666,492-516`） | 禁止把合并改成简单追加；重复事件必须收敛；中止安全依赖下个事件重试 |
| `ADR-04` | 归属先到先得 | `foreign_ids()` 双查兄弟账本与 claim ledger（`.codebuddy/hooks/_token_common.py:613-636`） | 禁止仅凭当前任务账本判定归属；分支切换隐藏旧任务后只剩 claim ledger 可判 |
| `ADR-05` | 宿主不阻塞优先 | `install_deadline()` 2.5s SIGALRM → `os._exit(0)`（`.codebuddy/hooks/_token_common.py:112-140`） | 内部截止必须小于宿主 `timeout=3`；禁止把截止调到 3s 以上 |
| `ADR-06` | 用量口径统一 | `normalize_usage()` 7 键不变量（`.codebuddy/hooks/_token_common.py:294-360`） | Cursor 累计计数按最大值合并（`:363-393`），禁止求和；reasoning 属 output 不重复计 |
| `ADR-07` | 报告唯一写入点 | `patch_overview()` 唯一 TOKEN 标记替换（`.codebuddy/scripts/token_report.py:417-427`） | 采集器禁止写 overview；标记不唯一即 Fail-Closed，不猜测替换目标 |
| `ADR-08` | 扁平模块 + 无构建前端 | 全仓仅 Python 脚本 + Markdown + Dockerfile，无 `src/` 分层、无前端构建 | 禁止引入复杂分层或打包步骤；新增依赖须先说明理由（stdlib-only 底座，`:13-15`） |
| `ADR-09` | 门禁与确认分离 | `checkpoint_issue()` / `require_confirmation()`（`.wally/scripts/sop_context.py:260-345`） | Hook advisory 不是显式检查点；令牌须用户逐字回传，Agent 不得代发或改状态文件 |

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制（为什么直接改会出 Bug） | 安全修改标准动作 |
|---|---|---|---|
| `.codebuddy/hooks/_token_common.py:639-666` | `sync_task_store` | 返回值四元组 `(added, updated, total, skipped)`；`require_write=True` 时锁超时抛错而非返回 `None` | 改签名前核对四个调用点（Claude/CodeBuddy/Cursor/Codex）与 `require_write` 分支 |
| `.codebuddy/hooks/_token_common.py:508` | `merge_store` 的 `branch` 保留 | **首次写入的 branch 永久保留**，分支切回后不会被覆盖；误改会丢失请求来源 | 保留 `previous.get("branch") or item.get("branch")` 语义 |
| `.codebuddy/hooks/_token_common.py:527-531` | `collection.sessions` 合并 | 用 `setdefault(...).update(...)` 增量合并；整体替换会丢失其他客户端健康状态 | 保持 `update` 语义，不要赋值整个 `collection` |
| `.codebuddy/hooks/_token_common.py:11-17`、`.wally/scripts/sop_context.py:62-68` | `is_relative_to` | 自定义实现是为 Python 3.7 兼容（`Path.is_relative_to` 是 3.9+）；替换会破坏旧运行时 | 保持 try/except ValueError 写法，不要改用内置方法 |
| `.wally/scripts/sop_context.py:232-233` | `plain_document` | `.wally` 下只有 `.wally/docs` 算被动文档；改 `.agents/skills/` 等控制文件会触发 edit 拦截 | 修改 Agent 规则/Skill 时先跑 `--checkpoint implement` |
| `.wally/scripts/sop_context.py:287-288` | fingerprint | 由 `scope + evidence` 计算；证据任何变化都会让已批准令牌失效 | 改检查点逻辑后必须重新获取令牌 |
| `.codex/hooks/codex_token_collect.py:160-173,255-256` | 游标 `offset`/`anchor`/`file_id` | 锚点是偏移前 128 字节哈希，同时检测替换与截断重写；改错会漏采或重复采 | 与 `ledger_snapshots` 复位逻辑（`:435-443`）一起改 |
| `.codex/hooks/codex_token_collect.py:553-556` | 主线程绑定 | 只有主线程事件能建立 root_turn→task 绑定；子代理从自己 cwd 推任务会绑错 | 保持 `primary == session_id` 守卫 |
| `.codex/hooks/codex_token_collect.py:349-350` | SQLite 只读连接 | `mode=ro` + `query_only=ON` + 0.05s 超时 + 进度处理器预算中断；写成可写会破坏宿主索引 | 禁止移除 `?mode=ro` 与 `PRAGMA query_only` |
| `.codebuddy/scripts/token_report.py:419-421` | `patch_overview` 正则 | 除标记块外还吞掉旧版中文脚注 `> 口径：` / `> 粒度：`；改正则可能留下重复脚注 | 保持旧脚注清理分支 |
| `.codebuddy/scripts/token_report.py:206-208` | Cursor 独占行 | Cursor 一次生成即一回合且已按最大值去重，再求和会翻倍 | 禁止把 `groups.append([item])` 改成合并逻辑 |
| `Dockerfile:1` | `ubuntu:14.04` | 基础镜像已停止维护，CA/SSL 与 apt 源可能不可用；改动需重新验证 clone 与预热 | 升级基础镜像时同步验证 `Dockerfile:10-11` |
| `Dockerfile:15` | `ENTRYPOINT` exec 形式 | 改为 shell 形式后宿主 `-c "..."` 不再作为 argv 传入 | 保持 JSON 数组形式 |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

> 以下代码在源码中真实存在（`Grep` 可搜到），但属于历史兼容、诊断或旧版回退，当前主链路不以其为权威入口。搜到同名符号后改错地方会导致修改在运行态完全不生效。

| 存量代码位置（`路径:行号`） | 符号 / 配置名 | 当前真实状态（未挂载 / 仅旧版回退 / Alias 重定向） | 当前真正生效的主入口位置 |
|---|---|---|---|
| `.wally/scripts/sop_context.py:116-129` | `compat/v1` 历史任务恢复 | 仅无 SOP Rules 行的历史任务走此分支；缺快照即阻断，不能隐式套用 2.0 规则 | 新任务走 `:130-171` 的绑定版本路径 |
| `.wally/scripts/sop_context.py:153-165` | `task/_rules/rules` 与 `.wally/rules/` 回退 | 仅阶段 `03` 装载；目录仅含 `README.md:1-9`，表示无额外项目规则，不是编码标准 | 绑定 Core 的 `gates.md` 才是质量门禁权威 |
| `.codebuddy/hooks/_token_common.py:76-77` | `CODEBUDDY_SOURCES` | 旧版 CodeBuddy 账本无 `client` 字段，靠 `source` 反推；新记录都带 `client` | 报告端 `record_client()`（`.codebuddy/scripts/token_report.py:175-182`）优先读 `client` |
| `.codebuddy/scripts/token_report.py:419-421` | 旧中文脚注 `> 口径：` / `> 粒度：` | 旧版报告留在标记块外的脚注，当前仅被正则清理，不再生成 | 新报告脚注在 `render()` 模板内（`:354-362`） |
| `.codex/hooks/codex_token_collect.py:212-213` | `token_count` 事件 | 诊断用累计计数，标 `legacy=True` 后不参与计费；误加会重复计数 | 仅 `token_usage_record` 计费（`:228-251`） |
| `.codex/hooks/codex_token_collect.py:478-485,516` | `deferred_records` | 任务目录被 checkout 隐藏时暂存，非当前任务主路径；状态文件保留绑定 | `groups` 中可见任务的 `records` 才是主写入路径（`:487-517`） |
| `.wally/install-state.json:27-52` | `managed_files` 哈希清单 | 安装期漂移检测依据，Agent 不应手工编辑；改内容会导致基线不一致 | wally-init 重新初始化时生成 |
| `.wally/config.json:8,20` | `deploy`/`it` 的 `readiness: pending` | 当前明确 BLOCKED，不是「已跳过」；无 command/guide 时创建任务不会自动 SKIPPED | `.wally/scripts/create_task.py:117-146` 写 BLOCKED 注解 |
| `.cursor/hooks.json:38` | `failClosed: false` | Cursor preToolUse 为 advisory，不阻断工具；`check_tool()` 也只对 `edit` 类生效 | 显式 `--checkpoint` 才是真门禁（`.wally/scripts/sop_context.py:369-391`） |
| `.wally/versions/3f84e7245abcc75d/core/clarify.md:1-9` | Clarify 指引 | 仅阶段 `01` 装载（`.wally/scripts/sop_context.py:170-171`），其他阶段不读 | 当前分支无绑定任务，全部阶段规则均未生效 |

共变修改链与必验命令见 [模块依赖矩阵](../architecture/module-dep-matrix.md) 与 [构建与单测映射](dev-and-test.md)。

## 4. 漂移复核与验证提示

- 本报告基准为 `chore/wally-init-20261129-c32026` @ `f9d25fda994ed197633912568b05253463bbedfd`；源码变动后须按 `path:行号` 回读并重新生成，不沿用旧锚点。
- 高扇入底座（`.codebuddy/hooks/_token_common.py:639` 等）与多份同哈希副本的改动必须全量同步，逐文件 `sha256sum` 核验。
- 存量死路径仅作历史兼容说明，不得作为新功能入口；当前分支无绑定 SOP 任务，所有阶段规则均未生效。
