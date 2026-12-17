---
status: approved
---

# Desktop 工作流删除与历史运行解耦：拦截活跃执行、归档终态运行并按引用回收快照

Desktop 软删工作流时，只拦截仍处于活跃或尚未停稳状态的运行，不再因存在历史终态运行而拒绝删除。工作流软删后，已停稳的 `Succeeded`、`Failed`、`Cancelled` 历史运行转为只读归档，项目侧栏继续展示并标注「工作流已删除」，详情继续读取其固定的不可变快照并支持删除；服务端禁止对归档运行执行任何新建、启动、整次重启、恢复（含预览）、调试或脚本确认操作。被未删除运行引用的快照保持 `is_deleted = 0`，在父工作流已软删且最后一个未删除引用消失时于同一事务内回收。

本决策当前为 `approved`，承接已关闭决策 [ora-space/circus#2058](https://github.com/ora-space/circus/issues/2058) 与落地任务 [ora-space/circus#2069](https://github.com/ora-space/circus/issues/2069)，约束 `ora-space/desktop` 的工作流仓储、运行执行入口、调试/恢复协调与前端工作流/运行视图。本决策不修改 SQLite 表结构，不新增数据库迁移，不引入工作流回收站或反删除能力。对应核心验证义务登记在[工作流删除与只读运行归档核心用例](../../../../test-cases/desktop/core/workflow/workflow-delete-read-only-run-archive.md)。

## 背景与问题

在 `ora-space/desktop` 既有实现中（`crates/db/src/repository/workflow.rs:210-264`），`SqliteWorkflowRepository::soft_delete_workflow` 在软删工作流前只检查是否存在 `is_deleted = 0` 且引用未删除快照的 `workflow_runs`，完全不区分 `run_status`；前端 `packages/app-shell/src/features/workflow-editor/translations.ts:17` 又将 `workflow_active_runs` 翻译为「该工作流仍有运行中的任务。」。结果用户只要运行过一次工作流，即使所有历史运行均已停稳，也无法删除该工作流，被迫手动删光所有历史运行记录才能清理工作流库。

另一方面，Desktop 的终态运行并非天然只读：`Failed`/`Cancelled` 可从失败点恢复，非 `Running` 状态可整次重启，终态运行还能被运行内调试重新激活；同时工作流删除会清理脚本确认记录，而单删快照要求父工作流存活。因此解耦工作流删除与历史运行保留，必须同时确立精确的活跃门禁、归档只读边界、事务并发约束与孤儿快照回收规则。

## 继承与修改

| 前序决策 | 处理 | 本决策的边界 |
| --- | --- | --- |
| [脚本运行节点](20261208-script-execution-node.md) D4 第 1 条 | 继承并补充 | 工作流删除时继续在同一写事务内清理 `workflow_script_confirmations`。父工作流已软删后，归档运行的脚本确认写入与执行入口统一按只读归档拒绝（`workflow_run_workflow_deleted`），避免运行因确认被删而卡死在确认门禁。 |
| [节点级统一失败路由](20261208-node-failure-routing.md) D5（降级清理） | 继承并补充 | 被未删除归档运行引用的 v3 不可变快照在工作流软删时保持 `is_deleted = 0`，继续由 v3 降级闸门扫描。删除最后一个引用该快照的未删除运行（单删或级联）时，同事务软删父工作流已删的孤儿 v3 快照，使 D5 清理步骤在父工作流已软删时仍可完成。 |
| [运行内脚本配置编辑](20261216-debug-script-configuration.md) D5（降级补救手段） | 修改 | 当受影响的可续算 run 所属父工作流已软删时，该 run 处于只读归档，不能通过「切换到新发布快照基线」解除降级阻塞；此时仅能通过删除受影响的归档 run 或恢复升级前兼容备份完成降级补救。 |
| [运行内局部调试](20261124-debug-from-selected-execution.md) D1（准入集合） | 修改 | `Running`、`Failed`、`Cancelled`、`Succeeded` 目标进入运行内调试预览与提交前，增加前置条件「父工作流未软删」；父工作流已软删的归档运行阻止预览与提交并返回 `workflow_run_workflow_deleted`。 |
| [工作流派发前拒绝缺失的已选 MCP](../agent/session/mcp/20261119-workflow-mcp-preflight.md) D1（准入集合） | 修改 | `startWorkflowRun`、`restartWorkflowRun` 与 `resumeWorkflowRunFromFailure` 对父工作流已软删的归档运行直接返回 `workflow_run_workflow_deleted`，不进入 MCP/Skill 依赖预检。 |

## D1　删除门禁与精确活跃谓词

软删工作流在单个 `IMMEDIATE` 写事务内，按 `wr.workflow_id = ?1` 检查该工作流所有 `wr.is_deleted = 0` 的运行（不再沿用 `snapshot_id IN (未删除快照)` 过滤）。只要满足以下任一条件，即拒绝删除并返回 `WorkflowActiveRuns`：

1. 运行状态为 `Pending` 或 `Running`（`wr.run_status IN ('pending', 'running')`）；未启动的 `Pending` 运行同样阻止删除，用户可先经既有单删运行入口删除该 `Pending` 运行后再删工作流；
2. 该运行存在未软删且状态为 `Pending` 或 `Running` 的节点执行行（`workflow_node_runs.is_deleted = 0 AND status IN ('pending', 'running')`）；
3. 该运行存在未软删、经未软删的 `workflow_node_runs.session_id` 绑定且状态为 `Running` 的会话（与单删运行的活跃判定 `workflow_run.rs:203-229` 保持一致）；
4. 该运行存在尚未停稳的持久化调试操作（`status = 'stopping'`，或 `status = 'stop_failed'` 且 `released = 0`）。

已经停稳的 `Succeeded`、`Failed`、`Cancelled` 运行（不命中上述任一活跃/未停稳条件）不阻止工作流删除，并随父工作流软删进入只读归档。

**选择依据**：仅按 `wr.run_status = 'running'` 判断会漏掉 HITL 暂停、尚未停稳的调试进程树、或仍在运行中的绑定会话；按 `wr.workflow_id = ?1` 直接限定运行范围，避免快照软删状态与运行归属发生漂移。拦截未启动的 `Pending` 运行可避免刚创建待启动的运行在删除后变为无法启动的孤立空壳，同时既有单删入口已经允许删除未启动的 `Pending` 运行。

## D2　只读归档、类型化错误码与界面反馈

父工作流软删后，保留的未删除历史运行进入**只读归档**状态：

| 能力类别 | 归档运行行为 | 错误码 / 界面表现 |
| --- | --- | --- |
| 查询列表、查看详情、读取冻结快照图与历史尝试 | 允许 | 运行摘要与运行详情 DTO 均携带 `workflowDeleted: true` |
| 单删运行、级联删除运行 | 允许 | 同事务按 D3 回收不再被引用的孤儿快照 |
| 新建运行（create run） | 拒绝 | 继续返回 `workflow_not_found` |
| 启动（start）、整次重启（restart）、失败恢复（resume 及恢复预览）、运行内调试（预览与提交）、脚本执行确认 | 拒绝 | 统一返回专用类型化错误码 `workflow_run_workflow_deleted` |

前端与文案同步落实以下行为：

- **项目运行侧栏**：继续显示已删工作流的归档运行，依据 `workflowDeleted` 标注「工作流已删除」，保留查看详情与删除入口（这是用户访问与清理归档运行的唯一入口）。
- **运行详情页**：依据 `workflowDeleted` 隐藏恢复、再次运行与运行内调试入口；对 `Failed`/`Cancelled` 归档运行，打开详情页时跳过自动恢复预览（`workflow-run-workspace.tsx:503-514`），避免每次打开都报 `previewFailed`。
- **缓存失效**：删除工作流成功后使运行列表与运行详情相关查询失效（`workflows.ts:268-285`），保证侧栏标记与详情页入口状态即时收敛。
- **文案与文档**：更新 `WorkflowActiveRuns` 中英文文案（`translations.ts:17/695`）与删除确认弹窗文案（`translations.ts:159-160`），明确说明「存在待启动、运行中或尚未停稳的执行时会阻止删除」以及「删除工作流后历史运行记录仍可查看和删除」；实现时同步更新相关 README 与代码注释。

## D3　快照生命周期与孤儿快照同事务回收

软删工作流与删除运行共同维护不可变快照的引用计数不变量：

1. **软删工作流时**：在 D1 门禁通过后的同一 `IMMEDIATE` 写事务内，软删该工作流的草稿快照以及所有未被任何 `is_deleted = 0` 的 `workflow_runs` 引用的不可变快照，删除 `workflow_script_confirmations` 中该工作流的确认记录，并将 `workflows.is_deleted` 置为 `1`。被至少一条未删除运行引用的不可变快照保持 `is_deleted = 0`。
2. **删除运行时（单删与级联删除）**：在软删 `workflow_runs` 及其节点/相关记录的同一写事务内，检查本次删除涉及的 `snapshot_id` 集合；对其中父工作流已软删（`workflows.is_deleted = 1`）且不再被任何剩余 `is_deleted = 0` 的 `workflow_runs` 引用的快照，同一事务内置为 `is_deleted = 1`。
3. **共享快照**：当多条未删除运行引用同一不可变快照时，删除前序运行不会提前软删该快照，直到最后一条未删除引用被删除时才同事务回收。

**选择依据**：被引用快照保持 `is_deleted = 0`，保证历史详情读取、历史尝试回放以及 [节点级统一失败路由](20261208-node-failure-routing.md) D5 的 v3 降级闸门均能持续看到在用快照；同事务回收孤儿快照避免出现「父工作流已删导致 `soft_delete_snapshot` 拒绝删除、进而永远无法清理 v3 快照」的死锁。

## D4　并发事务边界与带回滚恢复的双重检查顺序

为消除工作流删除与并发执行入口之间的 TOCTOU 竞态：

1. **工作流删除**：D1 活跃门禁检查与 D3 工作流/草稿/未引用快照软删、脚本确认清理必须位于同一个 `IMMEDIATE` 写事务内。
2. **创建运行**：在 `workflow_run.rs` 现有 `IMMEDIATE` 写事务内，使用 `WHERE EXISTS` 复查目标工作流存活（`workflows.is_deleted = 0`）、目标快照存活（`workflow_snapshots.is_deleted = 0`）且快照仍归属该工作流（`workflow_snapshots.workflow_id = ?`）；任一不满足时拒绝创建并返回 `workflow_not_found`。
3. **启动、整次重启、恢复、调试受理与脚本确认**：在写入新的运行状态、认领调试操作或写入脚本确认记录之前，于同一数据库写事务边界内复查父工作流 `is_deleted = 0`；若父工作流已软删，事务拒绝写入并返回 `workflow_run_workflow_deleted`。
4. **并发串行化结果**：删除先提交时，并发执行入口必须返回类型化错误（新建返回 `workflow_not_found`，其余返回 `workflow_run_workflow_deleted`）且零状态推进；执行入口先提交进入活跃/未停稳状态时，并发删除必须被 D1 门禁拦截返回 `WorkflowActiveRuns`。
5. **带 worktree 回滚的恢复顺序**：带回滚的失败恢复会在数据库事务外先执行 worktree 回滚并生成回滚检查点（`rollback.rs:404/428/434`）。该路径必须执行双重检查：
   - **副作用前预检**：在执行任何 worktree 回滚副作用之前先检查父工作流是否存活；已软删时直接返回 `workflow_run_workflow_deleted`，零 worktree 改动。
   - **事务内复查**：worktree 回滚完成后进入写事务提交恢复状态前，再次复查父工作流存活；若期间发生并发删除导致事务内复查被拒绝，拒绝提交恢复状态返回 `workflow_run_workflow_deleted`，并在错误信息中明确告知用户已生成的回滚检查点标识，便于用户核对或手动恢复工作区。

## D5　Desktop 与 Cloud 的行为边界

Cloud [ora-space/circus#1987](https://github.com/ora-space/circus/issues/1987)（承接 `#436`）面向多用户云端协作，允许在途运行继续执行的同时归档工作流，归档后运行列表收起、按运行 ID 仍可读取详情。Desktop 面向单机本地工作区与本地进程树管理，采用与 Cloud 明确区分的策略：拦截活跃或未停稳运行后再允许删除工作流，删除后在项目运行侧栏保留归档运行并标注「工作流已删除」，确保用户始终有入口查看复盘与主动删除历史记录。

## 不变量

1. 任何存在 `Pending`/`Running` 运行、未删除的 `Pending`/`Running` 节点行、未删除且经 `workflow_node_runs.session_id` 绑定的 `Running` 会话，或未停稳调试操作（`stopping` 或 `stop_failed` 且 `released = 0`）的工作流，均不得被软删。
2. 父工作流软删后，不存在任何路径可以为其新建运行，或将已归档运行重新推进为可执行/活跃状态，也不得写入新的脚本确认记录。
3. 任意未删除运行引用的不可变快照始终保持 `is_deleted = 0`；当父工作流已软删且该快照不再被任何未删除运行引用时，该快照在删除最后一个引用的同一事务内变为 `is_deleted = 1`。
4. 删除工作流与并发创建/启动/重启/恢复/调试/脚本确认之间满足串行化二选一：要么删除先提交、并发执行被类型化错误拒绝且无状态推进，要么执行先进入活跃/未停稳状态、删除被 `WorkflowActiveRuns` 拦截。
5. 带 worktree 回滚的恢复在父工作流已删除时不产生 worktree 副作用；若在副作用之后、事务提交前遭遇并发删除，必须拒绝恢复并向用户报告已生成的回滚检查点。
6. 归档运行的摘要与详情始终携带 `workflowDeleted = true`，前端不展示不可用的执行入口，且不对 `Failed`/`Cancelled` 归档运行自动触发恢复预览。

## 为什么不是这些替代方案

| 方案 | 优势 | 否决理由 |
| --- | --- | --- |
| 选项 B：维持禁止删除有历史运行的工作流，仅修改文案并提供一键清理 | 数据库快照软删逻辑零改动 | 强迫用户为清理工作流库而销毁审计与复盘所需的历史运行记录，违背解耦目标。 |
| 软删工作流时连带软删所有历史运行与快照 | 不必维护只读归档状态和孤儿快照回收 | 静默销毁历史执行记录与工作区产出上下文，用户失去复盘依据。 |
| 软删工作流时直接软删全部快照，读详情时忽略快照 `is_deleted` | 无需在删除运行时回收孤儿快照 | 破坏 [节点级统一失败路由](20261208-node-failure-routing.md) D5 的 v3 降级闸门（闸门只扫描 `is_deleted = 0` 的在用快照），导致旧版误放行仍被运行引用的 v3 快照。 |
| 允许已删工作流的归档运行继续重启、恢复或调试 | 保留更多历史复跑能力 | 已删工作流的脚本确认已清理且无法编辑或发布新版本，放开执行会造成“已删工作流下不断产生新活跃运行”及外部脚本永久卡在确认门禁的语义混乱。 |
| 用异步后台 GC 清理孤儿快照 | 减少删除运行事务内的检查语句 | 存在清理窗口期，用户在删除最后一个引用运行后立即执行降级清理时仍会被 v3 闸门误拦；同事务回收确定性更高且代价极低。 |

## 本决策未解决的问题

- **工作流回收站与反删除**：本决策不引入工作流恢复（undelete）能力；若未来支持反删除，需另行决策已清理脚本确认记录、草稿与孤儿快照的重建语义。
- **Desktop 与 Cloud 归档语义收敛**：若后续阶段需要 Desktop 与 Cloud 在同步工作流归档状态上对齐，需在对应跨端同步 ADR 中单独定义映射规则。

## 落地顺序

按以下可独立验收的阶段在 [ora-space/circus#2069](https://github.com/ora-space/circus/issues/2069) 下实施，核心验证义务见[工作流删除与只读运行归档核心用例](../../../../test-cases/desktop/core/workflow/workflow-delete-read-only-run-archive.md)：

1. **仓储层门禁、并发复查与孤儿快照回收**：改造 `soft_delete_workflow` 为 D1 精确活跃谓词与 D3 选择性快照软删；在 `create_run` 事务内补 `WHERE EXISTS` 复查；在单删与级联删除运行事务内补齐孤儿快照回收。独立验证所有门禁谓词、共享快照回收与并发事务竞争。此阶段前端视图尚未展示归档标记，但底层数据不变量先成立。
2. **执行入口归档拒绝、回滚恢复双重检查与 DTO 标记**：在 start/restart/resume（含恢复预览）/调试/脚本确认入口落地 `workflow_run_workflow_deleted` 事务边界检查；在带回滚恢复路径落地副作用前预检与事务内复查及检查点提示；在运行摘要与详情 DTO 输出 `workflowDeleted`。此阶段全部后端归档契约生效。
3. **前端归档展示、查询失效与文案/文档同步**：项目运行侧栏标注「工作流已删除」并保留查看/删除入口；运行详情页隐藏执行/调试入口并跳过 `Failed`/`Cancelled` 归档运行的自动恢复预览；工作流删除后失效运行相关查询；更新中英文文案、删除确认提示、README 与代码注释。
