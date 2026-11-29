---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths: [.codebuddy/scripts/token_report.py, .codex/hooks/codex_token_collect.py, .codebuddy/hooks/_token_common.py, .wally/versions/3f84e7245abcc75d/core/gates.md]
symbols: [main, find_overview, refresh_codex, load_requests, rollup_turns, render, patch_overview]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/token-store.md, integrations/downstream/token-ledger.md]
---

# `WF-04` · 回合级用量报告渲染

在 06 Review 准备阶段，Agent 执行一次 `token_report.py`，把任务账本里的逐请求明细折叠成「一行 = 一个用户回合」的表格，附采集健康说明，并替换 `00-overview.md` 中的唯一标记块。报告只反映生成时已持久化的用量，未采集不等于零用量。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
CLI: python3 .codebuddy/scripts/token_report.py [repo] [--branch B] [--overview P]
  → .codebuddy/scripts/token_report.py:430 main()
    ├─ [Step 1: 定位] :437-443 start=repo|env|cwd → find_repo()
    │    └─ 无 .wally → "[ERROR] Cannot find the .wally directory" → 退出 1
    ├─ [Step 2: 分支] :448 branch = args.branch or git_branch(repo)
    │    └─ [禁用分支] :449-451 "[SKIP] Token rollup is disabled" → 退出 0
    ├─ [Step 3: overview] :452-456 args.overview or find_overview(repo, branch)
    │    └─ 未找到 → "[ERROR] Cannot find 00-overview.md for branch" → 退出 1
    ├─ [Step 4: Codex 回填] :458 refresh_codex(repo, overview)
    │    ├─ :403 collector 不存在 → 返回 ""
    │    ├─ :408 subprocess.run([python, collector, --refresh-task, task], timeout=10)
    │    └─ 非 0 / 超时 → note「回填不完整」，不伪造完整性
    ├─ [Step 5: 健康] :460-469 读 store.collection；非 dict → note「账本不可读」
    ├─ [Step 6: 明细] :470 load_requests() → 排序
    ├─ [Step 7: 回合折叠] :291 rollup_turns()
    │    ├─ Cursor → 独占一行
    │    ├─ Codex → (session,thread,agent_kind,agent_type,root_turn_id) 分桶
    │    └─ CodeBuddy → 连续同 prompt + 同 session 合并
    ├─ [Step 8: 渲染] :472 render() → 13 列表格 + 汇总 + render_health()
    ├─ [Step 9: 回填] :472 patch_overview()
    │    ├─ :420-421 正则匹配 START...END + 旧中文脚注
    │    ├─ 未找到标记 → RuntimeError("missing Token marker")
    │    └─ count != 1 → RuntimeError("Token marker is not unique")
    └─ [Step 10: 报告] :473-484 打印回合数/请求数/tokens/credit
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 仓库定位 | `find_repo()`（`.codebuddy/scripts/token_report.py:81-88`） | 向上遍历至 `cur.parent == cur` 仍无 `.wally` | 返回 `None` → 退出 1 | 无写入 |
| overview 定位 | `find_overview()`（`:91-106`） | Branch 正则不匹配；按 `st_mtime` 倒序取最新 | 无候选 → 退出 1；多候选取最新 | 无写入 |
| 分支禁用 | `token_work_disabled()`（`:58-62`） | `main/master` 或 `release*` | 退出 0（SKIP） | 不修改 overview |
| Codex 回填 | `refresh_codex()`（`:402-414`） | collector 非文件 / returncode != 0 / `TimeoutExpired` | 返回 note 文案，继续渲染已有账本 | 不阻断报告 |
| 账本健康 | `main()`（`:460-469`） | `collection` 非 dict 或账本读取失败 | `warning += "Usage ledger missing or unreadable; do not assume zero usage."` | 报告写入 note |
| 空表回退 | `render()`（`:325-326`） | `not rows` | 写 `| _No records collected_ |` 13 列占位行 | overview 仍被更新 |
| Credit 隐藏 | `render()`（`:320-321`） | `item.get("client") in (CLIENT_CODEX, CLIENT_CLAUDE)` | 显示 `—`，不计入汇总 credit | 防止臆造成本 |
| 旧脚注清理 | `patch_overview()`（`:419-421`） | 标记块后跟 `> 口径：` / `> 粒度：` 中文旧脚注 | 正则一并吞掉，写回单一新块 | 防止脚注重复累积 |
| 标记唯一性 | `patch_overview()`（`:422-426`） | `pattern.search(text)` 失败或 `count != 1` | 抛 RuntimeError，overview 不被修改 | Fail-Closed |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> Located: find_repo + find_overview
    Located --> Skipped: 分支禁用
    Located --> Refreshed: refresh_codex 完成或带 note
    Refreshed --> Rendered: rollup_turns + render
    Refreshed --> Rendered: 账本缺失（带 note，空表）
    Rendered --> Patched: patch_overview 唯一标记替换
    Rendered --> Failed: 标记缺失/不唯一
    Patched --> [*]
    Failed --> [*]
```

- **不可违反的业务不变量**：`token.json` 只是账本，不得提交；唯一允许写回仓库的是 `00-overview.md` 的 TOKEN 标记块（`.codebuddy/scripts/token_report.py:346-365`）。报告中的 Credit 列对 Codex/Claude 恒为 `—`（`:320-321`），禁止补成本估算。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 报告重复执行 | `patch_overview()` 用唯一标记块替换（`:417-427`） | 同一账本重复渲染结果一致（幂等） |
| Codex 回填失败 | `subprocess.run` 非 0 / 超时（`:408-413`） | 保留已持久化用量，写 note；不声称完整 |
| 账本结构损坏 | `store.get("requests")` 非 list（`:462-464`） | `collection={}`，追加 note；`load_requests()` 返回 `[]` → 空表 |
| overview 标记冲突 | `count != 1`（`:424-426`） | 抛 RuntimeError，文件不变；需人工修复重复标记 |
| 时间戳单位混淆 | `number > 10_000_000_000`（`:129-130`） | 毫秒转秒；异常值回退原始字符串 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 修改表格列：`render()` 列头（`:348-351`）、数据行（`:304-323`）、空表行（`:325-326`）、汇总行（`:331-344`）四处同步。
2. 修改聚合规则：`rollup_turns()`（`:195-230`）与 `_merge_turn()`（`:233-275`）联动；Cursor 独占行规则（`:206-208`）不得改为求和。
3. 修改仓库定位：`find_repo()`（`:81-88`）与采集端 `.codebuddy/hooks/_token_common.py:210-220` 保持一致。
4. 三份副本同步：`.codebuddy/`、`.codex/`、`.claude/scripts/` 下 `token_report.py` 哈希必须一致。
5. 验证命令：`python3 .codebuddy/scripts/token_report.py --repo .`；当前分支无任务应输出 `[ERROR] Cannot find 00-overview.md for branch`，属预期行为，不修改任何文档。

门禁中 token 回合口径定义于 `.wally/versions/3f84e7245abcc75d/core/gates.md:46-48`，账本契约见 [令牌账本下游契约](../integrations/downstream/token-ledger.md)，组件实现见 [报告 CLI 组件](../architecture/token-report-cli.md)。
