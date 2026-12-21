# 续跑被拒后的显式文件恢复

## Rejected Resume Must Expose Its Exact Pre-Rollback Checkpoint

### 风险

续跑数据库事务未提交时，工作区可能已经被全部或部分回滚。丢失本次恢复点会使用户无法恢复回滚前文件。

### 前置状态与触发

同快照和换快照续跑分别选择回滚文件，工作区包含本次回滚会覆盖、删除的文件；通过实际续跑入口触发 checkpoint 按来源契约生效后、事务提交前的各类拒绝或失败。另触发 Keep 及本次 checkpoint 生效前的拒绝或失败。

### 必须成立

原错误码、reason 及类型化 params 保持原语义，checkpoint 按来源契约生效后的失败附带本次 `preRollbackCheckpoint` oid。该 oid 标识本次已生效的回滚前 Git 快照。历史来源的初次 checkpoint 未校验逐字节保真，保证范围为 Git checkpoint 可表示的文件内容。新来源遵循[回滚前原始字节保真核心用例](pre-rollback-checkpoint-byte-fidelity.md)；无续跑数据库提交及节点派发。Keep 及本次 checkpoint 生效前的拒绝或失败时字段为空，先前有效来源的资格遵循各自来源契约。成功响应仍符合既有契约。

### 禁止结果

丢失部分回滚后的有效恢复点、返回未生效候选或其他 checkpoint、把失败改成成功、误报 checkpoint 或继续派发。

### 验证义务与证据

| 义务 | 主线证据或缺口 | 状态 |
| --- | --- | --- |
| 同/换快照实际续跑、依据变化或脚本复核拒绝、原错误和 oid、无提交派发 | [公开续跑两种 pin 拒绝、不同 checkpoint](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L703)；[同/换快照提交拒绝精确 oid、运行/节点行/内部派发计数保持](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L656)；[脚本旧确认在回滚前拒绝](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L18)；[公开拒绝批次无实际脚本执行、下一次运行见证增加](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L714)。尚缺 checkpoint 生效后专门脚本确认复核失败的直接测试；公开入口实际脚本执行见证不能替代内部派发调用计数，精确计数已有事务级证据。 | Partial |
| 部分回滚、并发删除、事务失败原码及确切 checkpoint | [同/换 pin 真实 smudge 部分回滚、两路径原字节保存及运行保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L212)；[两种 pin SQLite COMMIT 真正失败、运行和事务行不变、确切恢复点可公开预览](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L636)；[公开并发删除](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L902)；[两种 pin 并发删除事务级证据](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L769)。真实失败路径可能被 Git 移除，精确回滚前字节仍保存在本次有效来源。 | Covered |
| Keep、本次 checkpoint 生效前的拒绝或失败无 oid；成功响应保持 | [Keep 返回 None、Git refs 不变](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/rollback_tests.rs#L449)；[归档两种回滚拒绝参数为空](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1642)；[预回滚脚本确认与成功响应](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/script_confirmation_tests/resume.rs#L164)；[回滚前依赖拒绝](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/operations/precheck_tests.rs#L690)。[候选创建及发布失败的公开错误与零写入](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L572)；[同/换 pin 在真实候选快照创建时触发 clean 故障，返回空 oid、文件和运行保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L163)。 | Covered |

### 决策依据

[续跑失败时提供回滚前文件恢复点](../../../../decisions/desktop/core/workflow/20261218-resume-rejected-checkpoint-recovery.md) D1。

## Recovery Must Admit Only The Latest Checkpoint Of An Unchanged Inactive Run

### 风险

任意 oid、跨运行来源、过期恢复点或成功续跑后的工作区覆盖会破坏历史文件或活跃执行。当前终态相同无法证明运行没有重新执行过。

### 前置状态与触发

从实际被拒续跑取得 checkpoint，通过实际恢复预览和执行接口请求原工作区的恢复。分别构造其他运行或工作区、任意 oid、失效 ref、新回滚、成功续跑或整次重启后再次终态、活跃节点或会话、取消或调试 fence、已删除运行或工作区、不可确认状态，以及并发删除父工作流后的保留归档运行。

### 必须成立

预览和执行校验一致的来源，实际执行在 run gate 下复核 ref、oid、运行、工作区及最近一次回滚。运行维持原非活动终态且无活跃节点、会话或 fence；代次依据来自成功续跑或整次重启提交的数据或 ref 本身。符合条件的归档运行允许文件恢复，归档执行入口保持关闭。恢复只改变文件，不改变运行、快照、执行行、变量或派发状态。

### 禁止结果

放行异源或过期恢复点、仅凭状态相同放行曾成功续跑或整次重启的运行、通过恢复绕开归档执行门禁。

### 验证义务与证据

| 义务 | 主线证据或缺口 | 状态 |
| --- | --- | --- |
| 公开恢复实际回滚前修改/新增/删除 | [新版固定范围内在真实部分恢复失败后完成文件恢复](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L365)；[历史来源按照重新确认后的完整差异恢复、删除新文件并保留晚到未确认文件](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L987)；[新版固定范围排除计划外文件](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L236)。 | Covered |
| 跨运行、跨工作区、任意 oid、过期/缺失 ref、已删除/不可确认拒绝 | [公开旧及任意 oid、异运行和缺失历史 ref](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L703)；[分开真实 checkout 的异源请求，文件保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L1371)；[有效确认后公共运行删除，预览及执行拒绝](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L1409)；[独立工作区软删除状态，原运行仍保留，预览及执行拒绝](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L1422)。工作区删除状态由真实 SQLite 行注入，以隔离项目级删除级联。 | Covered |
| 新回滚、成功续跑/整次重启后再次终态拒绝，持久化代次依据 | [同时间、同内容不同回滚 oid](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/rollback_tests.rs#L328)；[新回滚拒绝旧 oid](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L703)；[成功续跑与整次重启后再次 Failed，旧点失效](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L868)。当前代次和 latest ref 的实现依据见[原始字节保真](pre-rollback-checkpoint-byte-fidelity.md)的来源原子生效义务及[latest alias 身份](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/rollback.rs#L836)。 | Covered |
| 活跃节点/会话、cancel/debug fence，预览后状态变化也拒绝 | [活动节点、活动会话拒绝预览](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L772)；[取消、调试 fence 下两个公开入口均拒绝，状态保持](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/operations/debug_fence_tests.rs#L154)；[有效预览后活动节点状态变化，执行在创建备份前拒绝且文件和完整运行状态保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L834)。预览后的活动状态由测试直接修改 SQLite 构造；跨运行共同调度 gate 见[共享工作树准入 ADR](../../../../decisions/desktop/core/workflow/20261220-shared-worktree-admission.md)。 | Covered |
| 并发删除保留归档运行可恢复，状态及执行入口保持 | [公开并发删除、归档恢复并比对完整运行详情](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L902)；[归档拒绝两种回滚](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1642)；[归档公开 start/restart/resume/debug 等执行入口拒绝](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1736)；[归档运行页不提供执行](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L2594)。 | Covered |

新版本来源在候选创建或原字节验证失败时保留旧有效来源，其验证义务及直接证据见[回滚前原字节保真核心用例](pre-rollback-checkpoint-byte-fidelity.md)。

### 决策依据

[续跑失败时提供回滚前文件恢复点](../../../../decisions/desktop/core/workflow/20261218-resume-rejected-checkpoint-recovery.md) D2。

## File Recovery Must Require Current Diff Confirmation And A Safety Snapshot

### 风险

恢复可能覆盖回滚后新增修改，确认后的变化或部分恢复失败也可能导致用户再次执行不曾确认的文件操作。

### 前置状态与触发

前端分别收到含和不含 checkpoint 的续跑错误；用户预览、确认，期间改变文件差异、同路径同行数的内容、文件存在状态或运行准入状态。另构造差异计算失败或结果不完整。另构造 pre-restore 快照失败及文件恢复中途失败。

### 必须成立

前端仅在有 checkpoint 时提供显式入口，提示文件可能部分回滚，展示完整恢复操作的覆盖及删除路径，确认绑定各项操作和受影响路径的当前内容及存在状态。执行前在 gate 下重新验证操作、文件状态、准入和 checkpoint；变化重新预览确认。差异计算失败或结果不完整时拒绝写入。写入前完成 pre-restore 快照并验证确认现存文件能按原字节检出，无法证明时零恢复写入。快照后重新验证固定确认集合，逐路径写入前复核。外部编辑器末次复核与 Git 写入之间仍有非原子窗口。恢复失败保留错误及 checkpoint，可重新确认最新差异后重试。恢复不自动续跑。

### 禁止结果

未经明确确认覆盖文件；差异变化直接写入；无 pre-restore 快照时写入；错误后丢失恢复入口或自动续跑。

### 验证义务与证据

| 义务 | 主线证据或缺口 | 状态 |
| --- | --- | --- |
| 类型化错误展示原运行恢复入口、显式预览覆盖/删除、另行确认；无 checkpoint 不开启恢复 | [实际错误传递、关闭及切换原运行恢复入口](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L2494)；[覆盖/删除两项真实 typed handler、确认及返回备份 oid](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/packages/app-shell/src/features/workflow-run/rollback-recovery-dialog.test.tsx#L20)；[不带 checkpoint 时显示原错误，保持续跑弹窗](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/packages/app-shell/src/features/workflow-run/resume-run-dialog.test.tsx#L484)。 | Covered |
| 确认后文件内容/存在/操作或准入变化、差异失败拒绝；重新预览 | [实际旧确认拒绝且原手工编辑保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L865)；[同行数另内容变化零写入](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L69)；[存在变化拒绝](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L86)；[真实恢复 diff 操作消失，旧确认拒绝](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L1385)；[预览后准入变化拒绝](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L834)；[历史来源真实 Git diff 失败，原文件保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L933)。尚缺公开入口差异计算结果不完整的独立直接场景。 | Partial |
| pre-restore 快照先于写入；创建失败、确认现有文件无法备份时零恢复写入 | [真实 pre-restore ref lock 阻塞快照，未进入写入 hook](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L949)；[历史来源真实 ignored 手工编辑遗漏拒绝，其他文件保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L542)。 | Covered |
| 备份须可检出确认的原字节，属性、编码、过滤器不完整时拒绝任何恢复写入 | [二进制与 CRLF 实际摘要](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L155)；[新版实际恢复 Git smudge 失败拒绝](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L273)；[历史来源有损 clean 公开拒绝，原字节保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L416)；[历史来源 UTF-16LE 属性变化公开拒绝及原字节保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L431)；[实际 UTF-16LE 备份再检出丢字节复现](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L200)。 | Covered |
| 忽略祖先属性、混合属性宏、多个变化祖先、真实索引 fallback 不能冒充已验证属性上下文 | [实际 ignored 属性宏混合导致二次检出丢本地行](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L268)；[完整可用上下文与中间组合/索引回退拒绝](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L358)；[历史来源公开混合属性拒绝、根及局部属性保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L480)。 | Covered |
| Windows 大小写别名/不准确现存路径、索引别名，以及多硬链接无法证明独立文件身份时拒绝 | [真实 Windows 大写根属性 checkout 丢字节及拒绝](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L440)；[真实 Windows 祖先属性路径别名与 checkout](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L524)；[Windows 索引回退别名](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L623)；[确认后新增硬链接，不写确认/未确认共享内容](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L417)；[公开 Windows 初次回滚属性别名拒绝](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L607)；[历史恢复公开 Windows 属性拒绝](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L421)；[公开恢复硬链接拒绝](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L811)。 | Covered |
| 确认集合固定、快照后变化全量拒绝，逐路径再核对可观察外部修改；外部最终检查与写入非原子 | [真实 Git 先写一路径后外部修改下一路径，拒绝覆盖](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/crates/gitlancer/tests/checkpoint_confirmation.rs#L115)；[历史来源公开快照后外部修改、新文件及未确认晚到文件不纳入写入](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L972)。不证明外部过程与 Git 写入互斥或原子 CAS。 | Covered |
| 实际部分恢复失败返回备份 oid、保留错误输入；重新显式确认后可重试、不自动续跑 | [新版有效来源真正部分恢复写入失败、返回备份 checkpoint](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L330)；[重新发起预览和确认后成功恢复两路径，完整运行详情保持](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L365)；[失败响应的备份 oid 可见、保留原拒绝、手动重预览并用新确认重试](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/packages/app-shell/src/features/workflow-run/rollback-recovery-dialog.test.tsx#L132)；[备份校验失败保留原拒绝与再次预览按钮](https://github.com/ora-space/desktop/blob/942190e78c49682c3effd994ee701b153ba7bde9/packages/app-shell/src/features/workflow-run/rollback-recovery-dialog.test.tsx#L83)。当前用例直接验证重新确认后的成功重试，未单列实际部分写入失败后重放旧确认的断言。 | Covered |
| 关闭/切换运行仍保留正确的恢复入口，迟到完成响应清除原运行入口 | [迟到错误保留原运行](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L2357)、[迟到成功清除旧入口](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L2428)、[切换运行隔离](https://github.com/ora-space/desktop/blob/4d34c93f1a7b6a8e30f0d787046750f79a169550/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L2494)。 | Covered |

### 决策依据

[续跑失败时提供回滚前文件恢复点](../../../../decisions/desktop/core/workflow/20261218-resume-rejected-checkpoint-recovery.md) D2。
