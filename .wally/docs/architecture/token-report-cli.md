---
kind: component
scope: token-report-cli
status: draft
origin: generated
source_paths: [.codebuddy/scripts/token_report.py, .codex/scripts/token_report.py, .claude/scripts/token_report.py, .codex/hooks/codex_token_collect.py]
symbols: [main, rollup_turns, _merge_turn, render, render_health, patch_overview, refresh_codex]
upstream: [architecture/index.md, business/wf-token-report.md]
downstream: [integrations/downstream/token-ledger.md]
---

# `token-report-cli`（回合级用量报告与 overview 回填组件）

本组件是 06 Review 阶段唯一允许改写任务 `00-overview.md` 的 CLI：读取任务账本 `token.json`，把逐请求的明细折叠成「一行 = 一个用户回合」的表格，附采集健康说明，再用唯一标记块替换 overview 中的旧报告。脚本以独立文件形式复制到 `.codebuddy/scripts/`、`.codex/scripts/`、`.claude/scripts/`，三份哈希同为 `2e4f34e6be30`。

## 1. 入口与执行模式

| 入口命令 | 挂载函数 | 源码锚点（`路径:行号`） | 核心交互闭环 | 备注 |
|---|---|---|---|---|
| `python3 .codebuddy/scripts/token_report.py [repo] [--branch B] [--overview P]` | `main()` | `.codebuddy/scripts/token_report.py:430-484` | 定位仓库→分支→overview→账本→渲染→替换 | CodeBuddy/Cursor 共用（`:7-8`） |
| `python3 .codex/scripts/token_report.py [repo]` | 同一 `main()` | `:9-10`、`:430-484` | 同上，并在渲染前执行 Codex 回填 | 三份副本同源 |
| `--refresh-task`（仅采集器） | `refresh_task()` | `.codex/hooks/codex_token_collect.py:574-589` | 重放绑定到该任务的所有 Codex 会话 | 由 `refresh_codex()` 以子进程调用 |

## 2. 核心处理管线与阈值

```text
.codebuddy/scripts/token_report.py:430 main()
  ├─ [1. locate] :444 find_repo()（向上找 .wally）→ :448 branch → :452 find_overview()
  ├─ [2. refresh] :458 refresh_codex()
  │    └─ :408 subprocess.run([python, codex_collector, --refresh-task, task], timeout=10)
  │         └─ 失败/超时 → 返回 note，不伪造回填成功（:410-413）
  ├─ [3. health] :460-469 读 collection 块；缺失/损坏只追加 note
  ├─ [4. ledger] :470 load_requests() → 按 started_at + request_id 排序（:118-120）
  ├─ [5. rollup] :291 rollup_turns()
  │    ├─ Cursor: 独占一行，禁止再次求和（:206-208）
  │    ├─ Codex: key=(session, thread, agent_kind, agent_type, root_turn_id) 分桶（:211-223）
  │    └─ CodeBuddy: 连续同 prompt + 同 session 合并（:185-192,225-228）
  ├─ [6. render] :278-365 render() 逐行 13 列 + 汇总行 + render_health()
  └─ [7. patch] :472 patch_overview() 正则替换 TOKEN_USAGE 标记块，count!=1 抛错（:422-426）
```

| 关键常量 / 规则 | 代码值 | 源码位置 | 业务/性能作用（修改影响） |
|---|---|---|---|
| 标记块 | `<!-- TOKEN_USAGE_START -->` / `<!-- TOKEN_USAGE_END -->` | `.codebuddy/scripts/token_report.py:31-32` | 替换范围；改名会使旧 overview 报告无法定位 |
| 账本文件名 | `token.json` | `:33` | 与采集端 `TOKEN_FILE_NAME` 必须一致 |
| 时间戳判定 | `> 10_000_000_000` 视为毫秒并除以 1000 | `:128-130` | 兼容 IDE/CLI 的 epoch ms 与秒 |
| Credit 列 | Codex/Claude 恒为 `—`；其余 `f"{value:.2f}"` | `:150-151,320-321` | 不做成本估算，避免臆造 |
| Reasoning 列 | 仅当 usage 含 `reasoning_output_tokens` 才显示，属于 output 不重复计入 | `:256-257,317-318,354-361` | 防止与 Output 列重复求和 |
| 空表回退 | `| _No records collected_ | ... |` 13 列占位 | `:325-326` | 空数据不写「零用量」结论 |
| 旧脚注清理 | 正则吞掉标记块后遗留的 `> 口径：` / `> 粒度：` 中文脚注 | `:419-421` | 兼容旧版报告格式 |
| 退出码 | 无仓库 / 找不到 overview → 1；分支禁用 → 0（SKIP） | `:446,451,455` | 与 SOP 门禁的 SKIPPED 语义一致 |

## 3. 输出契约与客户端健康视角（Client & Health）

| 输出段 | 生成函数 | 字段 / 口径 | 源码锚点 |
|---|---|---|---|
| 主表 13 列 | `render()` | `# / Client / Time / Prompt / Model / Total input / Uncached input / Cache read / Cache write / Output / of which reasoning / Tokens / Credit` | `.codebuddy/scripts/token_report.py:304-323,346-351` |
| 汇总行 | `render()` | `Total input = Uncached + Cache read + Cache write`；`Tokens = Total input + Output` | `:331-344,354-356` |
| 客户端标签 | `client_label()` | Cursor / Claude / Codex 主会话 / Codex 子代理 / guardian 审批 / CodeBuddy / `—` | `:154-167` |
| 采集健康 | `render_health()` | Codex 主/子/审批请求数、collection 状态、thread 状态、guardian 发现完整性 | `:368-399` |
| 粒度声明 | `render()` 固定脚注 | Cursor 整回合累计已按最大值去重，不再相加；Codex 按 thread+root_turn_id 分组；CodeBuddy 按连续同 prompt 分组合并 | `:357-362` |
| 快照声明 | `render()` 固定脚注 | 仅包含生成时已持久化的用量，后续请求不纳入 | `:362` |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 修改表格列：同步 `render()` 的列头（`:348-351`）、数据行 format（`:304-323`）、空表占位行（`:325-326`）、汇总行（`:331-344`）四处，并更新下游阅读方（`.wally/versions/3f84e7245abcc75d/core/gates.md:46-48` 的 token 回合口径）。
2. 修改聚合规则：`rollup_turns()`（`:195-230`）与 `_merge_turn()`（`:233-275`）必须同时改；Cursor 独占行规则（`:206-208`）不得改成求和。
3. 修改仓库定位：本页 `find_repo()`（`:81-88`）与采集端 `.codebuddy/hooks/_token_common.py:210-220` 逻辑需保持一致，否则报告与账本指向不同任务。
4. 三份副本同步：`token_report.py` 在 `.codebuddy/`、`.codex/`、`.claude/scripts/` 下哈希必须一致；局部补丁会让不同客户端渲染出不同表格。
5. 验证命令：`python3 .codebuddy/scripts/token_report.py --repo .`；无账本时脚本应输出 `[OK] Token rollup: 0 conversation turns...` 并写「未采集」健康段，而非报错。

报告所依赖的账本字段契约见 [令牌账本下游契约](../integrations/downstream/token-ledger.md)；回填依赖的 Codex 状态见 [Codex 运行时契约](../integrations/downstream/codex-runtime.md)。
