# 失败续跑外部脚本确认核心用例

[决策依据][adr] 的 D1–D3 约束恢复计划、确认材料和真实派发。

[adr]: ../../../../decisions/desktop/core/workflow/20261218-failure-resume-script-confirmation.md

## Resume Reviews Only Scripts That May Dispatch

### 风险

已保留的成功节点可能清理自己的入口；检查整图会阻断无需重跑它的续跑。遗漏待进入位置则可能在其他节点产生副作用后才暴露未确认脚本。

### 前置状态与触发

外部或来源缺失工作流已失败或取消，存在已保留节点、未派发位置、重算区域或待重放 foreach 后续项。选择同快照或兼容目标快照及保留文件续跑。

### 必须成立

预览、确认、依赖预检和准入使用同一恢复计划的可能派发集合。仅保留结果且不会重新进入的节点可跳过；其他位置缺失入口或未确认时拒绝。切换快照后按新的修订基线解析脚本配置。

### 禁止结果

历史入口已清理导致不必要的拒绝，或实际可能派发的入口未经确认即获准续跑。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 保留成功上游的缺失入口不阻断续跑；仍可能派发的缺失入口拒绝 | [keep_resume_ignores_missing_retained_upstream_entry](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L201) | Covered |
| 复合区域、待重放 foreach、未派发分支使用统一范围，换快照采用新修订基线 | [snapshot_switch_resume_preserves_unconfirmed_changed_inline_prefix](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1145)（快照切换保留前缀）；[续跑依赖预检范围核心用例](resume-dependency-preflight.md) 的恢复计划投影；[真实 foreach 失败后的回滚确认范围](https://github.com/HappyAuratus/desktop/blob/c9fb440f0a20e5a3e2daca62d6d86a6ec061ddbb/crates/backend/src/workflow/run/script_confirmation_tests.rs#L2374) 验证 checkpoint 预览使用待重放成员恢复字节、已结算 mutator 与未选分支排除，并按复合区域规则拒绝 NodeFiles。 | Covered |

### 决策依据

[脚本恢复确认决策][adr] D1。

## Rollback Preview Uses The Restored Entry Bytes

### 风险

工作区现有脚本与待恢复正文可能不同，展示错误正文会使确认与执行脱节。

### 前置状态与触发

准备失败续跑，选择保留文件、恢复失败节点文件或恢复整体检查点。分别包括重叠恢复路径、检查点没有入口、之后新增未跟踪入口和被忽略入口。

### 必须成立

保留文件读取当前入口；节点文件恢复取实际最后恢复的检查点字节，最早开始的失败节点胜出；整体恢复按实际恢复路径，删除的入口缺失时拒绝，未受影响入口读取当前文件。正文和指纹同源，遵守 UTF-8、大小和工作区路径约束。

### 禁止结果

预览修改工作区、错误取当前或错误检查点的正文、允许缺失或无法完整预览的入口执行。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 三种模式预览的文件正文来自实际预期恢复结果，且预览无工作区副作用 | [keep_resume_ignores_missing_retained_upstream_entry](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L201)、[rollback_resume_previews_restored_entry_and_rejects_stale_plan_before_writing](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L18)（Checkpoint 和 NodeFiles）；[Git 属性和过滤器保真](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L230)、[未来属性上下文](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/ordered_attributes.rs#L236)、[新建及断链符号链接拒绝](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/admission_evidence.rs#L16) 已覆盖相关拒绝和工作区保护。[子目录工作区与预览后新文件清单](https://github.com/HappyAuratus/desktop/blob/c9fb440f0a20e5a3e2daca62d6d86a6ec061ddbb/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L190)、[实际 Git 过滤器超时及诊断上限](https://github.com/HappyAuratus/desktop/blob/c9fb440f0a20e5a3e2daca62d6d86a6ec061ddbb/crates/gitlancer/tests/checkpoint.rs#L455) 已实测通过；[中间链接拒绝及断链恢复](https://github.com/HappyAuratus/desktop/blob/c9fb440f0a20e5a3e2daca62d6d86a6ec061ddbb/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L19) 在 WSL Ubuntu 上真实 Git 与脚本运行测试通过，验证中间链接计划拒绝、保持工作区不变及断链目标经确认后真实恢复和执行。 | Covered |
| 重叠路径恢复顺序正确；不存在、未跟踪及被忽略入口符合恢复语义 | [rollback_script_sources_follow_restore_order_and_unchanged_paths](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/rollback_content_tests.rs#L43) | Covered |
| 正文及指纹取同一份字节，异常编码或过大文件拒绝 | [rollback_resume_previews_restored_entry_and_rejects_stale_plan_before_writing](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L18)；[恢复异常编码和超限文件](https://github.com/HappyAuratus/desktop/blob/9de83bcd19db5f47d341d2ebe3b1d89f6dcef83d/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L207) 验证 Checkpoint 和 NodeFiles 均拒绝预览、确认或续跑，实际工作区文件保持不变。 | Covered |

### 决策依据

[脚本恢复确认决策][adr] D2。

## Stale Resume Confirmation Fails Before Rollback Or Dispatch

### 风险

预览后目标快照、回滚方案、脚本正文或可能派发集合变化，过时确认会放行未获授权的工作区修改和执行。

### 前置状态与触发

预览并确认选定的续跑计划。分别在准入前变更计划或正文，在工作区回滚后、数据库提交前使恢复依据过时，以及在提交后、实际派发前改变入口。

### 必须成立

准入拒绝旧确认时不写预回滚引用、不改工作区、不切换快照或调度。事务核对实际派发集合不得扩大到未经确认的范围，过时时数据库保持提交前状态，已有预回滚检查点保留，工作区可能已回滚。回滚前检查点按来源契约生效后的错误响应附带本次检查点，用户显式恢复遵循[回滚前文件恢复点的核心用例](resume-rejected-checkpoint-recovery.md)。派发继续校验实际入口字节，并使用同次读取的私有副本执行。

### 禁止结果

旧确认授权新的计划、提交时新增未确认位置、工作区实际字节未确认即执行。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 目标快照、回滚选择、脚本内容或配置变化使旧确认失效，副作用前拒绝 | [rollback_resume_previews_restored_entry_and_rejects_stale_plan_before_writing](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L18)、[resume_from_failure_blocks_unconfirmed_script_and_succeeds_after_confirmation](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1269) | Covered |
| 提交时恢复依据过时则拒绝未经确认的派发，数据库和预回滚引用符合事务边界 | [snapshot_resume_rejects_changed_run_snapshot_revision_and_payload](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L430)（原子提交过时拒绝）；[实际回滚后并发归档提交拒绝](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L760) 验证归档专用错误携带 checkpoint；[同与换快照事务拒绝和通用 checkpoint 恢复](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L703) 验证其他提交错误携带实际 oid、Git 原始字节仍可读取、失败运行与事务数据保持、可预览并显式恢复。 | Covered |
| 确认一致则按所选方案恢复，实际派发验证并执行同次读取的入口字节 | [rollback_resume_previews_restored_entry_and_rejects_stale_plan_before_writing](https://github.com/ora-space/desktop/blob/1a79ce68f495b8f0278576f4a9ee71f12b9e0b7a/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L18)，实际派发私有字节快照的直接测试见 [script-node.md](script-node.md) | Covered |

### 决策依据

[脚本恢复确认决策][adr] D3。
