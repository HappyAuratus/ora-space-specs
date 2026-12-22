# Desktop 运行内脚本配置编辑与候选图确认

本文件维护[运行内脚本配置编辑按调试候选图确认决策][adr]的核心验证义务。决策已进入 `implemented` 状态，实现与直接测试证据由 [ora-space/circus#1855](https://github.com/ora-space/circus/issues/1855) 的产品实现与落地运行承接。表中 `Covered` 表示有直接测试证据，`Partial` 表示已有证据仅覆盖部分义务，`Missing` 表示尚未登记直接证据。

剩余直接验证义务由 [ora-space/circus#2111](https://github.com/ora-space/circus/issues/2111) 承接，工作区回滚场景与 #1897 协调。

## Script Patch Whitelist Normalization And Replay Stay Consistent

### 风险

若预览、持锁重放和历史回放对默认值展开、整对象替换、清空或冻结字段的处理不一致，会导致同一配置指纹漂移、非法路径绕过校验，或容器内多修订叠加时把 `FieldMissing` 延迟到派发阶段。

### 前置状态与触发

选定运行中的脚本执行位置，针对 `/scriptConfig/runtime`、`source`、`inputs`、`workingDir`、`timeoutMs`、`retry`、`env` 提交合法及非法补丁，包括缺省与等价默认值对比、`inline`/`workspaceFile` 切换、清空操作、冻结字段修改以及容器内不同位置的叠加修订。

### 必须成立

- 补丁路径始终相对于内层节点 `data`（与 [节点级统一失败路由](../../../../decisions/desktop/core/workflow/20261208-node-failure-routing.md) 的 v3 外层封装及交换元数据无关），仅允许对规范化后存在的 7 条互不为前缀的白名单路径执行 `replace`。
- 默认值展开只反映既有脚本解析器语义；缺省与显式提交等价默认值产生相同的有效配置与精确指纹。
- `/scriptConfig/source` 包含另一种 `kind` 的成员、外部或来源未知工作流提交非空 `env`、输入绑定在适用求值位置不可见或非法、或尝试修改节点身份、端口、连线、`data.failureStrategy`、业务输出声明、`executionProfile` 时，补丁校验拒绝并定位字段路径与原因。
- `Recorded` 回放的旧路径放宽校验不适用于本决策新增的脚本路径；本地 `env` 编辑在表单提交前提示会随补丁持久化进入调试历史。

### 禁止结果

允许跨 `kind` 残留字段通过校验、放行冻结字段或非白名单路径、让缺省与等价默认值产生不同指纹，或在历史回放中对脚本路径放松形状校验。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 7 条白名单路径的整对象替换、缺省展开与清空语义在预览、持锁重放与历史回放中一致，缺省与等价默认值生成相同指纹 | [默认值展开][patch-defaults]、[预览与历史回放][patch-replay]及[七条路径的指纹回归][equivalent-defaults]共同验证规范化、整对象替换、清空、受理及历史尝试回放一致。 | Covered |
| 仅 `/scriptConfig/workingDir` 接受 `null` 且与缺省生成相同指纹；其余白名单路径提交 `null` 均被校验拒绝 | [清空语义][patch-null]及[七条路径的指纹回归][equivalent-defaults]验证缺省与 `null` 的指纹相同，其他六条路径提交 `null` 被预览拒绝。 | Covered |
| `/scriptConfig/source` 混入另一种 `kind` 成员、外部/来源未知提交非空 `env`、输入绑定越界或非法、修改 `data.failureStrategy`/输出声明/`executionProfile` 等冻结项均被拒绝并定位字段路径 | [来源成员校验][patch-source]覆盖跨类型字段；[预览补丁校验][preview-validation]和[输入绑定错误定位][input-validation]覆盖外部与未知来源的 `env`、冻结字段及非法选择器定位。 | Covered |
| 同一节点类型白名单路径互不为前缀，容器内不同位置的多条脚本修订按各自生效边界叠加回放，未编辑路径保持原边界，`Recorded` 回放仍按完整规则校验脚本路径 | [白名单检查][patch-whitelist]、[断点枚举][preview-scope]、[历史回放][patch-replay]及[v3 容器候选测试][container-confirmation]验证独立路径、跨断点组合和回放规则。 | Covered |
| 本地工作流编辑 `env` 时，表单提交前提示该值会持久化进入调试历史，且补丁历史可回查 | [运行表单测试][env-form]验证持久化提示；[本地 env 历史回归][env-history]验证提交后精确补丁及尝试配置回查。 | Covered |

### 决策依据

[运行内脚本配置编辑按调试候选图确认，D1][adr] 及不变量 4。

## Debug Confirmation Covers Every Effective Script Configuration In Recompute Scope

### 风险

若预览和确认只覆盖选中的单个目标位置，遗漏容器后缀修订叠加、条件分支或 `failBranch` 下游的脚本配置，未确认的配置会在操作生效后才被派发门禁拒绝，导致整次 run 失败。

### 前置状态与触发

在含脚本节点的运行中触发运行内调试预览与确认，覆盖：较早修订已修改后续项（如第 4 项超时）再于较早项（如第 3 项）修改脚本正文、启用 `failBranch` 时存在正常与失败下游、范围外存在保留前缀或独立分支、修改 `runtime`、外部/来源未知工作流去重展示，以及表单修改/切换/迟到响应场景。

### 必须成立

- 服务端按 `runId + previewId` 解析候选，基于「节点 × 容器执行 × 修订断点区间」枚举 `schedule` 与条件范围（含 `failBranch` 正常与失败下游）内全部有效脚本配置，排除范围外保留前缀、历史位置和独立分支。
- 预览校验该范围的全部有效配置并探测所需运行时解释器（含修改后的新运行时）；外部或来源未知工作流按「节点 ID + 精确指纹」去重展示完整正文、路径、执行配置及适用位置范围，展示与指纹使用同一份入口字节。
- 确认时复核预览仍有效并逐项校验当前材料，持久确认以 `(workflow_id, node_id, fingerprint)` 为键并可被其他 run 及正式运行精确复用；文件或候选内容变化时重新展示。
- 表单修改、运行/位置切换或预览刷新时丢弃旧确认材料与待提交状态，迟到响应不覆盖当前预览；来源门禁失败返回 `WorkflowScriptOriginBlocked`，调试过期/补丁/请求键问题返回既有 `workflow_debug_*` 错误。

### 禁止结果

仅确认选中位置而遗漏后缀叠加组合、把范围外未参与重算的保留前缀纳入阻断集合、让迟到响应覆盖当前预览，或用不同入口字节计算展示内容与指纹。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 容器内多修订断点叠加（如第 3 项改正文、第 4 项已有超时修订）时，预览与确认枚举全部组合（第 3 项与第 4 项起各自有效配置），并排除保留前缀与独立分支 | [断点枚举][preview-scope]验证两个配置、适用区间及范围排除；[v3 容器候选测试][container-confirmation]验证两种断点配置均须提交确认、等价指纹合并。 | Covered |
| 启用 `failBranch` 的节点重跑时，正常下游与失败下游中的脚本配置均进入预览、解释器探测与确认范围 | [失败分支候选回归](https://github.com/HappyAuratus/desktop/blob/9de83bcd19db5f47d341d2ebe3b1d89f6dcef83d/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L7) 验证两个下游均出现于候选确认、正常下游 Bash 与失败下游 Python 的独立解释器探测，以及遗漏任一确认时拒绝。 | Covered |
| 外部或来源未知工作流按 `(node_id, fingerprint)` 去重展示并持久化 `(workflow_id, node_id, fingerprint)`，展示与指纹共用同一份入口字节，文件或候选变更后要求重新展示 | [v3 容器候选测试][container-confirmation]验证真实断点去重、持久键、实际入口内容及材料变化后拒绝旧指纹；[文件字节确认][workspace-bytes]验证展示内容和字节指纹；[确认材料刷新][refresh-confirmation]验证前端重新展示。 | Covered |
| 预览阶段探测修改后的运行时解释器；表单修改、切换位置或迟到响应不会覆盖当前预览与确认状态 | [运行时变更预览][preview-runtime]、[候选运行时确认复查][commit-runtime]、[选择变化][selection-changed]、[迟到响应][late-confirmation]；[同一位置再次修改配置](https://github.com/HappyAuratus/desktop/blob/9de83bcd19db5f47d341d2ebe3b1d89f6dcef83d/packages/app-shell/src/features/workflow-run/run-debug-edit.test.tsx#L596) 验证旧确认失效并重新预览与确认。 | Covered |

### 决策依据

[运行内脚本配置编辑按调试候选图确认，D2][adr] 及不变量 2、3。

## Accepted Debug And Dispatch Enforce Effective Revision Config And Entry Bytes

### 风险

若调度波 run 级门禁、逐尝试门禁或脚本执行器读取已过时的发布快照，或门禁校验与解释器执行读取不同版本的外部入口文件，会导致未经确认或与尝试修订不符的脚本在本机执行。

### 前置状态与触发

对非本地含脚本节点的运行（包括无脚本调试修订的运行）触发调度波；对带脚本修订的运行执行持锁提交（含幂等重放、同键换凭据、过期读集、未匹配确认）、停稳生效、调度波派发、自动重试、外部文件受理后变更（变为未确认指纹或切回已确认指纹）、本地脚本执行以及 Desktop 进程重启续办。

### 必须成立

- 同键同凭据重放返回原操作及阶段，同键换凭据返回 `request_conflict`；新请求持运行锁复核取消栅栏、修订、读集及 D2 配置集合与确认，过期或确认不匹配时零新操作、零回执、零新修订、零派发，旧尝试与进程树停稳前新修订不生效。
- 非本地来源且含脚本节点的 run 每个调度波的 run 级门禁均检查仍可能派发位置的全部有效修订配置（跳过已结算保留位置），外部文件脚本在 run 级门禁校验来源环境约束，入口字节捕获与精确指纹校验由逐尝试门禁执行。
- 每次派发及自动重试从该尝试绑定修订与实际位置解析一次有效脚本配置，门禁、重试策略与解释器共用该配置；外部或来源未知文件脚本在实际工作区捕获入口字节，门禁与解释器共用同一份副本。
- 外部或来源未知脚本在受理后变为未经确认的指纹时，逐尝试派发门禁拒绝并按既有失败路径结算，且不激活 `failBranch`；若当前指纹已有有效确认（含切回先前已确认版本 B）则允许派发；本地来源保持免确认、工作区边界校验与工作区原路径执行。
- Desktop 进程重启后，已生效操作按原范围续办未认领位置，继续适用同一有效修订门禁。

### 禁止结果

门禁或执行器回读发布快照、在未停稳时生效新修订、让外部文件脚本在门禁与解释器之间读取不同字节、允许未确认指纹派发，或让执行前门禁拒绝激活 `failBranch`。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 持锁提交执行幂等回读、异凭据冲突与取消栅栏/修订/读集/确认复核；过期或确认不匹配时零新操作、零修订、零派发，停稳前新修订不生效 | [持锁确认与幂等回读][gated-confirmation]验证文件失效、零新增历史及幂等回执；[取消栅栏][cancel-gate]和[脚本停稳][stop-fence]验证取消与停稳阶段；[过期读集][stale-read-set]、[无副作用拒绝][stale-no-effect]、[幂等与异凭据][request-conflict]和[竞争操作][claim-race]验证拒绝、重放及持锁期间状态。 | Covered |
| 非本地含脚本节点的 run 每个调度波的 run 级门禁（包括无脚本调试修订时以及调试生效后经 `engine.resume` 恢复调度的那一波）跳过已结算保留位置、按有效修订配置检查剩余可派发位置，且逐尝试门禁、重试策略与解释器读取同一绑定修订配置 | [候选脚本派发与重试][dispatch-revision]验证绑定修订派发与重试；[容器重启与剩余范围][restart-container]及[调度波范围断言][wave-scope]验证剩余位置范围；[失败分支候选回归][fail-branch-preview]验证只重跑正常下游时，未确认的无关失败分支不阻断调试；[内联脚本运行级拒绝同波兄弟][wave-sibling]验证普通运行中目标被拒绝后，同波已确认兄弟亦未派发。文件脚本字节变更由逐尝试门禁处理。[调试生效后独立后端恢复波次](https://github.com/HappyAuratus/desktop/blob/c9fb440f0a20e5a3e2daca62d6d86a6ec061ddbb/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L645) 验证有效修订下丢失下游确认后 run 失败、同波已确认兄弟无实际派发。 | Covered |
| 外部或来源未知文件脚本门禁与解释器使用同一份入口字节副本；受理后变为未确认指纹被拒绝且不激活 `failBranch`，切回已确认指纹允许派发；本地来源免确认且原路径执行 | [文件字节确认][workspace-bytes]在执行器启动时修改原文件并验证副本仍为已确认字节；[后期变更派发门禁][late-file]验证未确认变更拒绝且不走失败分支、已确认的后期版本允许派发；[本地原路径执行][local-file]验证免确认和原路径。 | Covered |
| Desktop 进程重启续办已生效调试操作时，尚未认领的位置继续经同一有效修订门禁校验后派发 | [真实进程重启][boot-script]验证仅凭持久化数据库启动时，已生效未认领位置按有效修订派发，移除该指纹确认则拒绝。 | Covered |

### 决策依据

[运行内脚本配置编辑按调试候选图确认，D3][adr] 及不变量 1、3、5。

## Recovery And Restart Share Effective Revision Baseline For Script Confirmation

### 风险

普通失败恢复、整次运行重启或恢复时切换发布快照若从旧快照而非实际待派发的有效修订基线取数，会漏检修订后的脚本配置或误拦已保留前缀。

### 前置状态与触发

对带有脚本调试修订的失败或终态运行分别触发：普通失败恢复（含续跑既有容器与重建容器）、含工作区回滚的普通失败恢复、整次运行重启，以及恢复时切换发布快照。

### 必须成立

- 普通失败恢复按恢复计划中仍可能派发的位置取数：继续既有容器时应用对应轮或项的修订，重建容器时使用新容器入口配置，已保留结果不进入确认与解释器探测集合。
- 整次运行重启按新根下可能派发的全部位置取数：延续顶层修订，新容器使用入口配置，旧容器执行的成员修订留在历史。
- 恢复时切换发布快照采用新快照及该恢复计划的派发范围，旧补丁留在原修订历史。
- 含工作区回滚的普通失败恢复在回滚前按既有规则预览与提交复核；在 [失败续跑外部脚本确认](../../../../decisions/desktop/core/workflow/20261218-failure-resume-script-confirmation.md) 生效前，若回滚后入口文件变为未经确认的指纹，派发门禁在执行前拒绝，且此时工作区已回滚、该节点与 run 再次失败。

### 禁止结果

普通恢复或整次重启忽略有效脚本修订直接按旧快照预检、将旧容器成员修订泄露到重建后的新容器，或让回滚后未确认的脚本文件绕过派发门禁执行。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 普通失败恢复（含续跑容器与重建容器）的确认材料、解释器探测与 run 级门禁均按恢复计划的有效修订取数，并跳过已保留结果 | [终态整次重启测试][restart-confirmation]验证失败恢复跳过已结算前缀；[容器重启与剩余范围][restart-container]验证继续容器的剩余有效配置；[v3 容器候选及恢复测试][container-confirmation]分别验证普通恢复重建容器及独立失败后继续原容器的确认、解释器探测、实际派发与保留结果；[快照切换恢复][snapshot-switch]验证修订确认与实际恢复。 | Covered |
| 整次运行重启按新根与顶层修订取数，重建容器使用入口配置且不继承旧容器成员修订 | [容器重启与剩余范围][restart-container]；[实际容器整次重启](https://github.com/HappyAuratus/desktop/blob/9de83bcd19db5f47d341d2ebe3b1d89f6dcef83d/crates/backend/src/workflow/run/operations/debug_script_container_tests.rs#L8) 验证三个新成员均按入口代码产生 1，历史成员代码仍产生 9。 | Covered |
| 恢复时切换发布快照按新快照与恢复计划取数，旧脚本补丁留在历史基线 | [快照切换恢复][snapshot-switch]验证新快照确认材料、未确认拒绝、实际新快照执行及原脚本补丁与历史尝试未改变；[终态整次重启测试][restart-confirmation]验证切换时排除已结算前缀。 | Covered |
| 历史行为（失败续跑外部脚本确认落地前）：含工作区回滚的普通失败恢复若回滚后脚本入口变为未确认指纹，派发门禁拒绝执行且已回滚的工作区保持原状、节点与 run 再次失败 | [#1897 生效前的直接回滚派发验证][legacy-rollback]覆盖 `checkpoint` 与 `node_files`：先确认当前内容再实际恢复旧且未确认的文件，派发门禁拒绝，节点和 run 再次失败，工作区保留已回滚字节。#1897 的新准入边界见其[核心用例][rollback-successor]。 | Covered |

### 决策依据

[运行内脚本配置编辑按调试候选图确认，D4][adr] 及不变量 1、2。

## Downgrade Gate Blocks Unsafe Script Revisions And Allows Clean Old Version Restart

### 风险

旧版 Desktop 无法识别 `script` 调试补丁，会按发布快照静默派发脚本；同时若带条件的降级闸门在放行时向 `migrations` 表留下占位行或残留临时触发器，旧版下次启动会因未知迁移版本报错。

### 前置状态与触发

升级到包含本决策独立降级闸门迁移（排在 [节点级统一失败路由](../../../../decisions/desktop/core/workflow/20261208-node-failure-routing.md) 降级闸门迁移之后）的新版数据库后，分别在以下状态下触发旧版 Desktop 启动降级：
1. 库中存在未结束 `script` 调试操作（`stopping` 或未释放栅栏的 `stop_failed`）；
2. 库中存在未删除 run，且在最近一条 `workflow_debug_baselines` 记录（无基线记录则自修订 0 起）之后存在 `applied` 的 `script` 节点调试补丁（覆盖 `Running`、`Failed`、`Cancelled`、`Succeeded`）；
3. 受影响 run 已删除，或 `script` 补丁仅存在于最近一条 `workflow_debug_baselines` 记录之前的历史基线。

### 必须成立

- 存在上述任一受影响的可续算 run 时，本决策独立降级闸门迁移的 `down_sql` 通过 `RAISE(ABORT, ...)` 中止降级事务，完整保留原始操作、补丁、栅栏与尝试记录，新版可重新打开原库。
- 不存在受影响的可续算 run 时，独立降级闸门放行，且 `migrations` 表不残留占位行（如 `('', '', '', 0)`），库中不残留临时触发器。符合其他既有兼容条件且不含归档运行的测试库可在旧版 Desktop 降级并再次启动。含归档运行时参见[旧客户端降级边界](workflow-delete-read-only-run-archive.md#archived-runs-bound-legacy-client-downgrade-support)。
- 若库中保留已切换基线前的含脚本补丁历史尝试，旧版读取该历史尝试配置时回放按 `FieldNotEditable` 报错（仅影响历史读取，不影响执行）。
- 已发布的迁移 SQL 不得修改；本决策使用排在 [节点级统一失败路由](../../../../decisions/desktop/core/workflow/20261208-node-failure-routing.md) 之后的独立迁移，不向 [节点级统一失败路由](../../../../decisions/desktop/core/workflow/20261208-node-failure-routing.md) 的迁移追加条件。

### 禁止结果

放行仍含可续算脚本调试补丁的降级、在中止降级时破坏或丢失原始记录、在放行降级后留下占位行或临时触发器导致旧版再次启动失败，或修改已发布的旧迁移 SQL。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 存在未结束 `script` 调试操作（`stopping` / 未释放 `stop_failed`）或最近一条 `workflow_debug_baselines` 之后存在 `applied` `script` 补丁的可续算 run（含 `Running`/`Failed`/`Cancelled`/`Succeeded`）时，独立降级闸门 `down_sql` 中止降级事务并保留原始数据，新版可重开 | [未结束操作降级测试][down-pending]验证中止、保留操作及新版重开；[可续算状态测试][down-resumable]和[非零基线拦截][down-after-baseline]验证所有状态及非零基线后的新修订被阻止。 | Covered |
| 删除受影响 run 或在父工作流仍存活时切换新基线，确认已无受影响的可续算 run 后，独立降级闸门放行且不留占位行或临时触发器。符合其他既有兼容条件且不含归档运行的测试库降级后，旧版可再次启动。归档 run 无法切换基线，使用旧版前须按[降级要求](workflow-delete-read-only-run-archive.md#archived-runs-bound-legacy-client-downgrade-support)清理全部归档运行或恢复兼容备份 | [无残留降级测试][down-clean]验证删除、基线切换及无残留；[持久库连续启动][down-file-reopen]验证旧 catalog 通过生产 bootstrapper 降级后关闭数据库再启动。[实际旧版启动探针][legacy-boot]使用旧源码两次启动同一真实数据库并核对历史补丁读取 `FieldNotEditable`。 | Covered |
| 闸门放行时，库中不存在未删除、且当前基线之后有已生效脚本补丁的 run | [可续算状态测试][down-resumable]及[非零基线拦截][down-after-baseline]验证无基线及有非零基线均拦截新补丁；[无残留降级测试][down-clean]验证删除与历史基线放行。 | Covered |

### 决策依据

[运行内脚本配置编辑按调试候选图确认，D5][adr] 及不变量 6。

[adr]: ../../../../decisions/desktop/core/workflow/20261216-debug-script-configuration.md
[patch-defaults]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/workflow_debug/script_patch.rs#L233
[patch-null]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/workflow_debug/script_patch.rs#L180
[patch-source]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/workflow_debug/script_patch.rs#L203
[patch-whitelist]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/workflow_debug/script_patch.rs#L139
[patch-replay]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/workflow_debug/configuration.rs#L453
[env-form]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/packages/app-shell/src/features/workflow-editor/run-node-config-form.test.tsx#L855
[preview-scope]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/workflow_debug/script_scope.rs#L639
[preview-validation]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L763
[preview-runtime]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L820
[dispatch-revision]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L610
[restart-confirmation]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/script_confirmation_tests.rs#L902
[down-pending]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/migration/schema/schema_v0035.rs#L277
[down-resumable]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/migration/schema/schema_v0035.rs#L311
[down-clean]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/migration/schema/schema_v0035.rs#L363
[v3-replay]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/workflow_debug/script_scope.rs#L602
[gated-confirmation]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L320
[equivalent-defaults]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_container_tests.rs#L460
[input-validation]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_container_tests.rs#L644
[container-confirmation]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_container_tests.rs#L8
[env-history]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L222
[fail-branch-preview]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L7
[workspace-bytes]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/script_confirmation_tests.rs#L673
[refresh-confirmation]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/packages/app-shell/src/features/workflow-run/script-confirmation-dialog.test.tsx#L324
[selection-changed]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/packages/app-shell/src/features/workflow-run/run-debug-edit.test.tsx#L541
[late-confirmation]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/packages/app-shell/src/features/workflow-run/script-confirmation-dialog.test.tsx#L222
[cancel-gate]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L473
[stop-fence]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/script_engine_tests.rs#L960
[stale-read-set]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/workflow_debug/tests.rs#L17
[claim-race]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/workflow_debug/tests.rs#L690
[restart-container]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/workflow_debug/tests.rs#L1473
[late-file]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L495
[local-file]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_container_tests.rs#L575
[boot-script]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L724
[snapshot-switch]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L298
[down-after-baseline]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/migration/schema/schema_v0035.rs#L331
[down-file-reopen]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/db/src/migration/schema/schema_v0035.rs#L464
[stale-no-effect]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/debug_tests.rs#L1066
[request-conflict]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/debug_tests.rs#L1024
[legacy-boot]: https://github.com/ora-space/circus/issues/2131#issuecomment-7832710512
[legacy-rollback]: https://github.com/ora-space/circus/issues/2131#issuecomment-7832806056
[rollback-successor]: failure-resume-script-confirmation.md
[wave-scope]: https://github.com/ora-space/desktop/blob/6e04dea53dbc026b488aa6b3f2cd4b95cea2f241/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1013
[wave-sibling]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L632
[commit-runtime]: https://github.com/ora-space/desktop/blob/64ea3078f190a26a5ee19e6abafe1cab3bc4dbae/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L869
