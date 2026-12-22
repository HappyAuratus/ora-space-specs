# Desktop 工作流删除与只读运行归档核心用例

本文件登记[Desktop 工作流删除与历史运行解耦决策][adr]的核心验证义务与直接证据。

## Workflow Delete Blocks Only Active Or Unsettled Runs

### 风险

若删除门禁仍拦截全部历史运行，用户无法清理已停稳的工作流；若漏检未启动的 `Pending` 运行、活跃节点、绑定运行中会话、普通取消或调试的未停稳栅栏，软删工作流会破坏在途执行或让仍在运行的进程继续修改工作区。

### 前置状态与触发

目标工作流分别存在以下未删除运行记录时调用 `soft_delete_workflow`：
1. `wr.run_status` 为 `Pending`（含未启动与暂停态）或 `Running`，使用相应 `WorkflowRunStatus` 枚举值的 `database_value()` 写入整数。
2. 存在未软删的节点行，`workflow_node_runs.status` 使用 `WorkflowNodeStatus::Pending` 或 `WorkflowNodeStatus::Running` 的 `database_value()` 写入整数。
3. 存在未软删、经未软删的 `workflow_node_runs.session_id` 绑定且 `sessions.status` 为 `SessionStatus::Running.database_value()` 的会话。
4. 存在持久化调试操作，且 `workflow_debug_operations.state = 'stopping'`，或 `state = 'stop_failed'` 且 `released = 0`。
5. 纯脚本运行执行普通取消，运行和节点均已提交为 `Cancelled`，没有绑定会话或调试操作。分别在取消刚提交、脚本进程树尚未退出、停止失败尚未确认退出、以及确认退出并释放栅栏后尝试删除。
6. 仅存在已停稳的 `Succeeded`、`Failed`、`Cancelled` 运行，且无其他拦截条件。

### 必须成立

- 命中情形 1–4 任一条件或情形 5 的普通取消栅栏尚未释放时，拒绝删除并返回 `WorkflowActiveRuns`，工作流、草稿、快照与脚本确认记录保持原状。运行按 `wr.workflow_id = ?1` 归属。
- 情形 5 确认停稳并释放栅栏后，若没有其他拦截条件，重试删除成功。仅存在情形 6 的已停稳终态运行时同样允许删除。两种情况下均在删除事务中清理脚本确认。

### 禁止结果

允许删除命中 D1 门禁的工作流，包括趁普通取消已提交但栅栏尚不可见时删除，或在停止失败后误判停稳。禁止因仅存在已停稳的终态历史运行而拒绝删除，或仅按 `snapshot_id IN (未删除快照)` 遗漏归属于该工作流的活跃运行。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| `Pending`（含未启动）或 `Running` 运行阻止工作流删除并返回 `WorkflowActiveRuns` | [workflow_archive_preserves_shared_frozen_snapshot_until_last_run_is_deleted](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/db/src/repository_tests.rs#L706) | Covered |
| 存在未软删的 `Pending`/`Running` 节点行、或未软删且经 `workflow_node_runs.session_id` 绑定的 `Running` 会话时阻止工作流删除 | [workflow_archive_preserves_shared_frozen_snapshot_until_last_run_is_deleted](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/db/src/repository_tests.rs#L706) | Covered |
| 存在未停稳调试操作（`stopping`，或 `stop_failed` 且 `released = 0`）时阻止工作流删除；栅栏已释放且无其他活跃条件时不阻止 | [workflow_archive_preserves_shared_frozen_snapshot_until_last_run_is_deleted](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/db/src/repository_tests.rs#L706) | Covered |
| 普通取消提交 `Cancelled` 与发布栅栏之间没有可删除窗口。纯脚本进程仍在等待退出或停止失败时，返回 `WorkflowActiveRuns` 且不修改工作流及关联记录。确认退出、释放栅栏且无其他拦截项后，重试删除成功 | [real_executor_cancel_fence_blocks_restart_resume_and_debug_during_stopping_and_stop_failed](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/script_engine_tests.rs#L1904) | Covered |
| 仅存在已停稳的 `Succeeded`/`Failed`/`Cancelled` 运行时允许软删工作流，且删除判定按 `wr.workflow_id = ?1` 生效 | [workflow_archive_preserves_shared_frozen_snapshot_until_last_run_is_deleted](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/db/src/repository_tests.rs#L706)（已停稳成功运行直接验证；[archived_failed_run_refuses_both_rollback_modes_without_worktree_changes](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1561) 证明 Failed 可删除）；[归档 Cancelled 与共享 v3 快照联合回归](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/e2e/tests/desktop/core/workflow_archive.rs#L270) 两条真实 Agent 运行进入 AwaitingInput 后取消、会话停稳，另一工作流的 Pending 运行只阻断其自己的定义删除；[skill_uninstall_before_cancel_recovers_then_archives](https://github.com/ora-space/desktop/blob/18c0d14d5c0df4d0a91088609094188ab960834f/e2e/tests/desktop/core/session/tests/workflow_asset_lifecycle.rs#L320) 补充插件 Skill 卸载和重装后真实运行取消、归档及删除。 | Covered |

### 决策依据

[Desktop 工作流删除与历史运行解耦决策，D1][adr] 及不变量 1。

## Archived Runs Stay Readable And Deletable While Blocking Execution

### 风险

父工作流软删后，若历史运行无法查看或删除，用户失去复盘与清理手段；若仍允许启动、整次重启、恢复、调试或脚本确认，会在已删工作流下重新产生活跃运行、卡死在已清理的脚本确认门禁，或触发误导性的 `workflow_not_found` / `previewFailed`。

### 前置状态与触发

工作流在保留已停稳的 `Succeeded`/`Failed`/`Cancelled` 历史运行的情况下被软删；随后分别触发：读取运行摘要与运行详情（含冻结快照图）、删除运行、新建运行、启动、整次重启、恢复预览与恢复、运行内调试预览与提交、脚本确认写入，以及前端侧栏与详情页渲染。

### 必须成立

- 归档运行的摘要与详情仍可读取，返回冻结快照图与历史执行记录，并携带 `workflowDeleted = true`；归档运行仍可被单删或级联删除，改名仅变更显示名称及对应审计时间。
- 新建运行返回 `workflow_not_found`；启动、整次重启、恢复预览/恢复、运行内调试预览/提交及脚本确认写入统一返回 `workflow_run_workflow_deleted`，且不进入 MCP/Skill 依赖预检、不改变运行状态。
- 项目运行侧栏继续展示归档运行并标注「工作流已删除」，保留查看和删除入口；详情页隐藏恢复、再次运行和调试入口，并对 `Failed`/`Cancelled` 归档运行跳过打开时的自动恢复预览。
- 工作流删除成功后失效运行列表与详情查询缓存；`WorkflowActiveRuns` 中英文文案与删除确认弹窗准确说明活跃拦截与历史运行保留语义。

### 禁止结果

归档运行在侧栏消失、无法查看冻结快照或无法删除；任一执行/调试/脚本确认入口放行归档运行；或打开 `Failed`/`Cancelled` 归档运行详情时自动请求恢复预览并报 `previewFailed`。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 归档运行仍可读取摘要、详情和冻结快照图，摘要与详情均返回 `workflowDeleted = true`，并允许删除 | [workflow_archive_preserves_shared_frozen_snapshot_until_last_run_is_deleted](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/db/src/repository_tests.rs#L706)、[deleting_workflow_removes_script_confirmations](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1654) | Covered |
| 新建运行返回 `workflow_not_found`；start、restart、resume（含恢复预览）、调试预览/提交与脚本确认写入均返回 `workflow_run_workflow_deleted`，优先于 MCP/Skill 预检且零状态变更 | [deleting_workflow_removes_script_confirmations](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1654) | Covered |
| 归档运行允许改名，详情中仅显示名称和运行的 `updatedAt` 可变，项目摘要仅显示名称可变 | [归档 Cancelled 与共享 v3 快照联合回归](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/e2e/tests/desktop/core/workflow_archive.rs#L470) 比较改名前后的完整运行详情和项目摘要，并复核第二条归档运行与冻结快照保持不变。 | Covered |
| 归档运行的启动输入修改、AI 失败诊断与阻塞 Agent 重试均返回 `workflow_run_workflow_deleted`，保持历史不变 | [deleting_workflow_removes_script_confirmations](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1654) | Covered |
| 项目运行侧栏继续展示归档运行并标注「工作流已删除」，删除工作流成功后失效运行相关查询 | [labels a stopped historical run whose workflow has been deleted](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L1093)（直接侧栏证据）；[删除后所有归档查询失效](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L5703) 经实际删除 mutation 验证项目列表、按工作流列表、运行详情和影响查询全部失效，无关缓存不失效。 | Covered |
| 运行详情页对 `workflowDeleted = true` 隐藏恢复、再次运行和调试入口，并对 `Failed`/`Cancelled` 跳过自动恢复预览；`WorkflowActiveRuns` 与删除确认中英文文案准确 | [Failed 与 Cancelled 归档详情](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L2654) 验证 Failed/Cancelled 均可读且没有恢复、重启按钮或恢复预览请求；[已取消节点的归档调试入口正反对照](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/packages/app-shell/src/features/workflow-run/run-act-inspector.test.tsx#L154) 用有物理执行记录的 Cancelled 目标对照未归档可编辑、归档无调试入口但执行记录可读；[中文删除确认](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L3862)、[英文删除确认](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L3879) 及 [中英文活跃运行错误](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/packages/app-shell/src/i18n/contract-error.test.ts#L165) 验证中英文删除确认及 WorkflowActiveRuns。 | Covered |

### 决策依据

[Desktop 工作流删除与历史运行解耦决策，D2、D5][adr] 及不变量 2、6。

## Snapshot Lifecycle Keeps Referenced Snapshots Alive And Reclaims Orphans Atomically

### 风险

若工作流软删时误删被历史运行引用的快照，历史详情与 v3 降级闸门均会失效；反之若删除最后一个引用运行后不回收父工作流已删的孤儿快照，孤儿 v3 快照将永久阻塞降级且无法经 `soft_delete_snapshot` 清理。

### 前置状态与触发

工作流同时存在草稿快照、未被引用的历史发布快照，以及被多条已停稳历史运行共享引用的不可变快照（含 v3 图快照）。先软删该工作流，再依次单删或经级联路径删除引用该快照的历史运行。

### 必须成立

- 软删工作流的同一事务内，草稿与未被任何未删除运行引用的快照置为 `is_deleted = 1`；被未删除运行引用的不可变快照保持 `is_deleted = 0`，仍可被详情读取和 v3 降级闸门识别。
- 删除共享快照的前序运行时，该快照仍保持 `is_deleted = 0`。
- 单删或级联删除最后一条引用该快照的未删除运行时，若父工作流已软删，同一事务将该快照置为 `is_deleted = 1`；若父工作流仍存活，则不自动软删该快照。

### 禁止结果

被未删除运行引用的快照被提前软删；父工作流已软删且最后一条引用运行删除后仍残留 `is_deleted = 0` 的孤儿快照；或父工作流仍存活时因删除运行误删发布快照。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 软删工作流同事务软删草稿与未引用快照，同时保持被未删除运行引用的快照为 `is_deleted = 0`（对详情与 v3 降级闸门仍可见） | [workflow_archive_preserves_shared_frozen_snapshot_until_last_run_is_deleted](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/db/src/repository_tests.rs#L706)（仓储删除后的草稿与共享快照状态直接证据）；[归档 Cancelled 与共享 v3 快照联合回归](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/e2e/tests/desktop/core/workflow_archive.rs#L270) 通过公开 Backend 删除后检查真实数据库，草稿、两个未引用历史／当前发布版本软删，被两条 Cancelled 归档引用的 v3 快照保留且可读；对 SQLite 一致副本执行真实 0034 降级检查，归档存在及单删一个引用后均拒绝，最后引用回收后通过；[定义删除与最终引用单删的事务回滚](https://github.com/ora-space/desktop/blob/dbeb3bbb0bdd891e663d6aa80ad8063e729d50d3/e2e/tests/desktop/core/workflow_archive/atomicity.rs#L60) 通过条件 SQLite 触发器在草稿已软删后令工作流定义更新失败，并核对专属触发器诊断，公开读取的工作流、运行及全部快照标志保持不变，移除故障后归档成功。 | Covered |
| 多条运行共享同一快照时，删除前序运行保持快照 `is_deleted = 0`，单删最后一条引用运行同事务软删父工作流已删的孤儿快照 | [workflow_archive_preserves_shared_frozen_snapshot_until_last_run_is_deleted](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/db/src/repository_tests.rs#L706)、[归档 Cancelled 与共享 v3 快照联合回归](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/e2e/tests/desktop/core/workflow_archive.rs#L270)（公开单删前序归档引用后剩余引用与冻结快照仍可读）、[单删最终引用对照](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/e2e/tests/desktop/core/workflow_archive.rs#L686)（公开单删最后引用时验证存活定义保留快照，已归档定义则回收）；[定义删除与最终引用单删的事务回滚](https://github.com/ora-space/desktop/blob/dbeb3bbb0bdd891e663d6aa80ad8063e729d50d3/e2e/tests/desktop/core/workflow_archive/atomicity.rs#L60) 在最后一个归档引用快照已软删后令运行更新失败并核对专属触发器诊断，完整历史和快照标志同步回滚，移除故障重试后回收。 | Covered |
| 级联删除运行（含父工作流已软删场景）同事务回收不再被引用的孤儿快照；父工作流未删时不误删快照 | [project_cascade_reclaims_last_archived_frozen_snapshot](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/db/src/repository_tests.rs#L712)（仓储级真实项目级联）；[归档 Cancelled 与共享 v3 快照联合回归](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/e2e/tests/desktop/core/workflow_archive.rs#L270) 在同一项目级联中删除两个不同定义的运行，已归档定义最后一个 v3 引用回收，仍存活定义的发布快照及草稿保持不变；[任务与工作区级联回归](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/e2e/tests/desktop/core/workflow_archive/task_cascade.rs#L15) 创建真实独立 Git 任务工作区，任务级联删除回收已归档定义的最后一个引用快照，保留存活定义的快照和主工作区的运行；[任务先删保留共享快照](https://github.com/ora-space/desktop/blob/dbeb3bbb0bdd891e663d6aa80ad8063e729d50d3/e2e/tests/desktop/core/workflow_archive/task_cascade.rs#L29) 验证任务先级联时同一归档快照及主工作区历史仍可读，最后主工作区运行单删后回收；[项目与任务级联事务回滚](https://github.com/ora-space/desktop/blob/dbeb3bbb0bdd891e663d6aa80ad8063e729d50d3/e2e/tests/desktop/core/workflow_archive/atomicity.rs#L157) 在已回收快照后分别强制项目、任务更新失败并核对各自专属触发器诊断，完整运行、任务、项目、工作区和快照标志保持原状，移除故障后任务级联成功并回收。 | Covered |

### 决策依据

[Desktop 工作流删除与历史运行解耦决策，D3][adr] 及不变量 3。

## Concurrent Delete And Execution Serialize Cleanly Including Rollback Resume

### 风险

工作流删除与并发新建/启动/重启/恢复/调试/脚本确认若缺少同一事务边界内的存活复查，会出现“新运行绑定已删除快照”或“已删工作流下出现活跃运行”的数据撕裂；带 worktree 回滚的恢复若在回滚副作用前不预检或在事务内拒绝时隐瞒已生成的回滚检查点，会造成不必要的 worktree 修改或难以排查的残留改动。

### 前置状态与触发

分别验证以下提交顺序与回滚时机：
1. 工作流删除先提交，随后并发的创建运行、启动、整次重启、恢复、调试受理或脚本确认写入进入事务；
2. 执行入口先提交进入活跃/未停稳状态，随后工作流删除进入事务；
3. 面向已停稳终态运行的脚本确认先提交，运行没有被启动，且该工作流不存在其他活跃或未停稳运行，随后工作流删除进入事务；
4. 对已删工作流发起带 worktree 回滚的恢复；以及预检通过、worktree 回滚完成后、事务提交前父工作流被并发删除。

### 必须成立

- 删除先提交时：`create_run` 的 `IMMEDIATE` 事务经 `WHERE EXISTS` 复查工作流与快照存活及归属后返回 `workflow_not_found`；其余执行与确认入口在事务边界复查后返回 `workflow_run_workflow_deleted`，零状态推进。
- 执行先提交进入活跃/未停稳状态时：工作流删除在同一写事务内命中 D1 门禁并返回 `WorkflowActiveRuns`。
- 脚本确认先提交且运行仍处于停稳终态时：确认没有推进运行状态，工作流删除成功，同时清理先提交的确认记录，运行及其冻结快照继续作为只读归档可读。
- 带回滚的恢复在父工作流已软删时，副作用前预检即拒绝并返回 `workflow_run_workflow_deleted`，零 worktree 改动；若预检通过后遭遇并发删除，事务内复查拒绝恢复并返回 `workflow_run_workflow_deleted`，同时在错误中明确告知已生成的回滚检查点。

### 禁止结果

并发下产生绑定已软删快照的新运行、让归档运行进入活跃态，或在删除后写入或留下脚本确认。禁止把单独提交的脚本确认视作活跃执行而拦截删除。禁止在父工作流已删时仍执行 worktree 回滚，或在事务内拒绝回滚恢复时丢失已生成的检查点提示。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 删除先提交时，`create_run` 事务内 `WHERE EXISTS` 复查返回 `workflow_not_found`，其余执行/调试/确认入口事务内复查返回 `workflow_run_workflow_deleted` 且零状态推进 | [deleting_workflow_removes_script_confirmations](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1654)、[workflow_archive_preserves_shared_frozen_snapshot_until_last_run_is_deleted](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/db/src/repository_tests.rs#L706)（归档后真实入口、创建/重启/确认及 start/resume/debug preview/claim 仓储直接拒绝；[archive_after_rollback_reports_checkpoint_and_rejects_snapshot_commit](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L760) 验证实际快照提交事务拒绝；其余事务竞态直接证据待补） | Partial |
| 执行先进入活跃或未停稳状态时，并发工作流删除被 D1 门禁拦截并返回 `WorkflowActiveRuns` | [real_executor_cancel_fence_blocks_restart_resume_and_debug_during_stopping_and_stop_failed](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/script_engine_tests.rs#L1904)（取消停稳窗口）；[multiple_inflight_diagnoses_hold_workflow_deletion_gate_until_last_finishes](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/operations/cancel_fences.rs#L162)（诊断并发注册及释放） | Partial |
| 已停稳终态运行的脚本确认先提交且无其他拦截条件时，工作流删除成功并在同一事务清理确认，归档运行和冻结快照保持可读 | [deleting_workflow_removes_script_confirmations](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1654) | Covered |
| 带 worktree 回滚的恢复在父工作流已删时于回滚前拒绝且零 worktree 副作用；预检后并发删除导致事务内拒绝时，返回 `workflow_run_workflow_deleted` 并告知已生成的回滚检查点 | [archived_failed_run_refuses_both_rollback_modes_without_worktree_changes](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1561)（真实 Failed，NodeFiles 与 Checkpoint 零副作用）、[archive_after_rollback_reports_checkpoint_and_rejects_snapshot_commit](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L760)（实际回滚后删除再提交，保留 checkpoint 及原运行/节点状态，含切换与保持快照）、[归档 Cancelled 与共享 v3 快照联合回归](https://github.com/ora-space/desktop/blob/49064595b6047ec21d9a3591e7b2f0e2e9c4386a/e2e/tests/desktop/core/workflow_archive.rs#L270)（真实 Cancelled，归档前通过公开预览取得 NodeFiles／Checkpoint 有效确认，Checkpoint 明确包含被修改的 history.txt 恢复操作；归档后携带确认的两个请求及 Keep 均在执行入口以归档错误拒绝，worktree 文件和 checkpoint refs、运行详情及 ACP journal 完全一致）。 | Covered |

### 决策依据

[Desktop 工作流删除与历史运行解耦决策，D4][adr] 及不变量 4、5。

## Archived Runs Bound Legacy Client Downgrade Support

### 风险

v3 与脚本修订闸门可能放行仅含旧格式快照的归档运行。缺少归档门禁的旧客户端能打开这类库，并可能把归档运行重置为可再次执行的状态。

### 前置状态与触发

在新版中删除一个只有旧格式快照、无需脚本确认且没有受限脚本修订的工作流，保留一条已停稳归档运行。使用数据库副本分别检查旧版打开、从新版删除全部归档运行后降级，以及恢复目标旧版的兼容备份后打开。

### 必须成立

- 归档仍存在时，新版拒绝整次重启；旧版可能通过现有闸门并能按旧逻辑重启该运行。用副本核实这一反例，并在降级文档中将该操作列为不受支持。
- 新版能够删除归档运行，并在最后一条引用消失时回收对应快照。库中没有未删除的归档运行且符合原有兼容条件时，目标旧版可打开处理后的库。
- 恢复一份适用于目标旧版且不含归档运行的兼容备份后，旧版可正常打开该备份。

### 禁止结果

将现有闸门放行视为旧客户端能够安全使用含归档运行的数据库，或把旧版重启归档运行当作受支持行为。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 用含旧格式归档运行的数据库副本复核新版拒绝重启、旧版可通过现有闸门且缺少归档重启保护，降级文档明确支持边界 | [旧版 10b57de6 与新版 144b67484 SQLite 数据库副本实测](https://github.com/ora-space/circus/issues/2074#issuecomment-7833560575)（SQLite 启动与仓储层，旧版复刻重启反例）；[降级文档（中文）](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/docs/core/persistence.zh.md#L65)、[降级文档（英文）](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/docs/core/persistence.md#L77) | Covered |
| 在新版清理全部归档运行并回收孤儿快照后，满足既有兼容条件的库可由旧版打开 | [旧版 10b57de6 与新版 144b67484 SQLite 数据库副本实测](https://github.com/ora-space/circus/issues/2074#issuecomment-7833560575)（清理副本可打开，已删运行不存在） | Covered |
| 恢复适用于目标旧版且不含归档运行的备份后，旧版可正常打开该备份 | [旧版 10b57de6 与新版 144b67484 SQLite 数据库副本实测](https://github.com/ora-space/circus/issues/2074#issuecomment-7833560575)（归档前兼容备份可打开、运行仍 Succeeded） | Covered |

### 决策依据

[Desktop 工作流删除与历史运行解耦决策，D6][adr]。

[adr]: ../../../../decisions/desktop/core/workflow/20261217-workflow-delete-read-only-run-archive.md
