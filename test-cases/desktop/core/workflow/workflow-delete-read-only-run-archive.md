# Desktop 工作流删除与只读运行归档核心用例

本文件登记[Desktop 工作流删除与历史运行解耦决策][adr]的核心验证义务与直接证据。

## Workflow Delete Blocks Only Active Or Unsettled Runs

### 风险

若删除门禁仍拦截全部历史运行，用户无法清理已停稳的工作流；反之若门禁漏检未启动的 `Pending` 运行、活跃节点、绑定运行中会话或未停稳调试栅栏，软删工作流会破坏在途执行或留下无法收敛的活跃状态。

### 前置状态与触发

目标工作流分别存在以下未删除运行记录时调用 `soft_delete_workflow`：
1. `run_status = Pending`（含未启动与暂停态）或 `run_status = Running`；
2. 存在 `is_deleted = 0` 且 `status IN ('pending', 'running')` 的 `workflow_node_runs`；
3. 存在 `is_deleted = 0`、经未删除 `workflow_node_runs.session_id` 绑定且 `status = 'running'` 的 `sessions`；
4. 存在未停稳调试操作（`stopping`，或 `stop_failed` 且 `released = 0`）；
5. 仅存在已停稳的 `Succeeded`、`Failed`、`Cancelled` 运行（无上述活跃/未停稳条件）。

### 必须成立

- 命中情形 1–4 任一条件时，按 `wr.workflow_id = ?1` 判定拒绝删除并返回 `WorkflowActiveRuns`，工作流、草稿、快照与脚本确认记录保持原状。
- 仅存在情形 5 的已停稳终态运行时，工作流软删成功，并同事务清理其脚本确认记录。

### 禁止结果

允许软删仍含活跃/未停稳运行（或未启动 `Pending` 运行）的工作流；因存在已停稳的 `Succeeded`/`Failed`/`Cancelled` 历史运行而拒绝删除工作流；或仅按 `snapshot_id IN (未删除快照)` 遗漏按 `workflow_id` 归属的活跃运行。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| `Pending`（含未启动）或 `Running` 运行阻止工作流删除并返回 `WorkflowActiveRuns` | — | Missing |
| 存在未软删的 `Pending`/`Running` 节点行、或未软删且经 `workflow_node_runs.session_id` 绑定的 `Running` 会话时阻止工作流删除 | — | Missing |
| 存在未停稳调试操作（`stopping`，或 `stop_failed` 且 `released = 0`）时阻止工作流删除；栅栏已释放且无其他活跃条件时不阻止 | — | Missing |
| 仅存在已停稳的 `Succeeded`/`Failed`/`Cancelled` 运行时允许软删工作流，且删除判定按 `wr.workflow_id = ?1` 生效 | — | Missing |

### 决策依据

[Desktop 工作流删除与历史运行解耦决策，D1][adr] 及不变量 1。

## Archived Runs Stay Readable And Deletable While Blocking Execution

### 风险

父工作流软删后，若历史运行无法查看或删除，用户失去复盘与清理手段；若仍允许启动、整次重启、恢复、调试或脚本确认，会在已删工作流下重新产生活跃运行、卡死在已清理的脚本确认门禁，或触发误导性的 `workflow_not_found` / `previewFailed`。

### 前置状态与触发

工作流在保留已停稳的 `Succeeded`/`Failed`/`Cancelled` 历史运行的情况下被软删；随后分别触发：读取运行摘要与运行详情（含冻结快照图）、删除运行、新建运行、启动、整次重启、恢复预览与恢复、运行内调试预览与提交、脚本确认写入，以及前端侧栏与详情页渲染。

### 必须成立

- 归档运行的摘要与详情仍可读取，返回冻结快照图与历史执行记录，并携带 `workflowDeleted = true`；归档运行仍可被单删或级联删除。
- 新建运行返回 `workflow_not_found`；启动、整次重启、恢复预览/恢复、运行内调试预览/提交及脚本确认写入统一返回 `workflow_run_workflow_deleted`，且不进入 MCP/Skill 依赖预检、不改变运行状态。
- 项目运行侧栏继续展示归档运行并标注「工作流已删除」，保留查看和删除入口；详情页隐藏恢复、再次运行和调试入口，并对 `Failed`/`Cancelled` 归档运行跳过打开时的自动恢复预览。
- 工作流删除成功后失效运行列表与详情查询缓存；`WorkflowActiveRuns` 中英文文案与删除确认弹窗准确说明活跃拦截与历史运行保留语义。

### 禁止结果

归档运行在侧栏消失、无法查看冻结快照或无法删除；任一执行/调试/脚本确认入口放行归档运行；或打开 `Failed`/`Cancelled` 归档运行详情时自动请求恢复预览并报 `previewFailed`。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 归档运行仍可读取摘要、详情和冻结快照图，摘要与详情均返回 `workflowDeleted = true`，并允许删除 | — | Missing |
| 新建运行返回 `workflow_not_found`；start、restart、resume（含恢复预览）、调试预览/提交与脚本确认写入均返回 `workflow_run_workflow_deleted`，优先于 MCP/Skill 预检且零状态变更 | — | Missing |
| 项目运行侧栏继续展示归档运行并标注「工作流已删除」，删除工作流成功后失效运行相关查询 | — | Missing |
| 运行详情页对 `workflowDeleted = true` 隐藏恢复、再次运行和调试入口，并对 `Failed`/`Cancelled` 跳过自动恢复预览；`WorkflowActiveRuns` 与删除确认中英文文案准确 | — | Missing |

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
| 软删工作流同事务软删草稿与未引用快照，同时保持被未删除运行引用的快照为 `is_deleted = 0`（对详情与 v3 降级闸门仍可见） | — | Missing |
| 多条运行共享同一快照时，删除前序运行保持快照 `is_deleted = 0`，单删最后一条引用运行同事务软删父工作流已删的孤儿快照 | — | Missing |
| 级联删除运行（含父工作流已软删场景）同事务回收不再被引用的孤儿快照；父工作流未删时不误删快照 | — | Missing |

### 决策依据

[Desktop 工作流删除与历史运行解耦决策，D3][adr] 及不变量 3。

## Concurrent Delete And Execution Serialize Cleanly Including Rollback Resume

### 风险

工作流删除与并发新建/启动/重启/恢复/调试/脚本确认若缺少同一事务边界内的存活复查，会出现“新运行绑定已删除快照”或“已删工作流下出现活跃运行”的数据撕裂；带 worktree 回滚的恢复若在回滚副作用前不预检或在事务内拒绝时隐瞒已生成的回滚检查点，会造成不必要的 worktree 修改或难以排查的残留改动。

### 前置状态与触发

在两种提交顺序下模拟并发竞争：
1. 工作流删除先提交，随后并发的创建运行、启动、整次重启、恢复、调试受理或脚本确认写入进入事务；
2. 执行入口先提交进入活跃/未停稳状态，随后工作流删除进入事务；
3. 对已删工作流发起带 worktree 回滚的恢复；以及预检通过、worktree 回滚完成后、事务提交前父工作流被并发删除。

### 必须成立

- 删除先提交时：`create_run` 的 `IMMEDIATE` 事务经 `WHERE EXISTS` 复查工作流与快照存活及归属后返回 `workflow_not_found`；其余执行与确认入口在事务边界复查后返回 `workflow_run_workflow_deleted`，零状态推进。
- 执行先提交进入活跃/未停稳状态时：工作流删除在同一写事务内命中 D1 门禁并返回 `WorkflowActiveRuns`。
- 带回滚的恢复在父工作流已软删时，副作用前预检即拒绝并返回 `workflow_run_workflow_deleted`，零 worktree 改动；若预检通过后遭遇并发删除，事务内复查拒绝恢复并返回 `workflow_run_workflow_deleted`，同时在错误中明确告知已生成的回滚检查点。

### 禁止结果

并发下产生绑定已软删快照的新运行、已删工作流下进入活跃态的运行、父工作流已删仍执行 worktree 回滚，或事务内拒绝回滚恢复时丢失已生成检查点提示。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 删除先提交时，`create_run` 事务内 `WHERE EXISTS` 复查返回 `workflow_not_found`，其余执行/调试/确认入口事务内复查返回 `workflow_run_workflow_deleted` 且零状态推进 | — | Missing |
| 执行先进入活跃或未停稳状态时，并发工作流删除被 D1 门禁拦截并返回 `WorkflowActiveRuns` | — | Missing |
| 带 worktree 回滚的恢复在父工作流已删时于回滚前拒绝且零 worktree 副作用；预检后并发删除导致事务内拒绝时，返回 `workflow_run_workflow_deleted` 并告知已生成的回滚检查点 | — | Missing |

### 决策依据

[Desktop 工作流删除与历史运行解耦决策，D4][adr] 及不变量 4、5。

[adr]: ../../../../decisions/desktop/core/workflow/20261217-workflow-delete-read-only-run-archive.md
