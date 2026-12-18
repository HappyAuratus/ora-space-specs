# 节点级失败路由

本文件登记[节点级失败路由决策][adr]及[快照切换续跑决策][snapshot-resume-adr]的核心验证义务。实现与直接测试证据由对应的产品工作承接。

## Failure Routing Is Available Only For Registered Capable Nodes

**风险**：编辑器和校验对策略支持范围的判断不一致，导致导入或执行时出现无法投影的出边。

**前置状态与触发**：创建或导入含 `agent`、`script`、控制流及复合容器的图，改变节点失败策略后校验并显示端口。

**必须成立**：图校验和编辑器遵循运行时能力。支持的节点在 `data.failureStrategy` 启用 `failBranch` 后公开 `fail` 端口，
图校验要求至少一条合法的 `fail` 出边，并拒绝该节点将 `errorType` 或 `errorMessage` 声明为业务输出。
未启用时沿用既有命名规则，策略缺省为 `fail`；容器内成员遵循同一能力规则。

**禁止结果**：接受未启用策略的 `fail` 出边、开启后没有 `fail` 出边、开启后错误变量与业务输出重名、未知策略（含 `defaultValue`），或依靠调度器的节点类型特判放行。

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 编辑器与图校验针对支持、不支持、缺省及区域内成员给出一致结果 | [图校验](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/application/src/workflow_run/engine/execution_document/tests.rs#L38) | Partial |
| 图校验对未知策略、出边与策略不匹配（含删除最后一条 `fail` 出边）给出明确错误 | [策略与出边校验](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/application/src/workflow_run/engine/execution_document/tests.rs#L38) | Partial |
| 原有脚本声明 `errorType` 或 `errorMessage` 仍可使用 `fail`，开启 `failBranch` 后拒绝重名 | — | Missing |
| 调度和分支投影从注册能力及状态推导 | [持久终态选路](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/application/src/workflow_run/engine/branch_projection.rs#L298) | Partial |

**决策依据**：[节点级失败路由 D1、D4][adr]。

## Only Eligible Execution Failures Activate The Failure Edge

**风险**：重试尚未结束就派发失败分支，或把取消与重启中断当作可吸收的失败。

**前置状态与触发**：运行带正常与失败出边的 Agent 或脚本节点，分别触发成功、暂时失败后重试成功、
重试耗尽、无适用重试的 Schema 失败、取消、重启中断和执行前校验失败。
对同时启用两种策略的自动 Agent，分别触发任务判定未通过、缺失和符合选路条件的技术失败。

**必须成立**：成功只激活正常边；有效的技术失败在既有自动重试不再适用后，以 `FailedHandled` 激活
`fail` 边。若活动路径最终正常结算，run 为 `Succeeded`。两种策略有剩余适用的自动重试时都先重试；此时不传播失败或激活失败边。
取消、重启中断和执行前校验失败按既有语义处理，失败边保持未激活。

**禁止结果**：双路同时推进；持久状态重算改变选路；把 `FailedHandled` 当作最终输出回退的成功生产者。

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| Agent 会话或结构化输出失败、脚本非零退出或超时在重试耗尽后持久化为 `FailedHandled`，只派发失败路径，运行可成功 | [Agent 重试耗尽后派发兜底](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/backend/src/workflow/run/retry_edge_tests.rs#L60) | Partial |
| 脚本实际产出的 Schema 错误直接按可路由错误结算；重试中或重试后成功时保持失败边未激活 | — | Missing |
| `fail` 在有适用预算时重试，预算耗尽且失败时按既有规则传播 | — | Missing |
| 用户取消、重启中断和执行前可判定的错误绝不激活失败边 | — | Missing |
| 自动 Agent 同时启用 `failureBlock` 与 `failBranch` 时，判定未通过或缺失停在 `Pending`，失败边保持未激活；符合 D2 的技术失败在无剩余适用重试后进入 `FailedHandled` 并激活失败边 | — | Missing |
| 运行时重算与运行视图从同一终态选路，最终输出回退跳过 `FailedHandled` | [后端投影](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/application/src/workflow_run/engine/branch_projection.rs#L298)、[前端投影](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/packages/workflow-runtime/src/branch-projection.test.ts#L49)、[兜底节点可提供运行输出](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/backend/src/workflow/run/retry_edge_tests.rs#L60) | Partial |

**决策依据**：[节点级失败路由 D2、D5][adr]。

## Failure Outputs Stay Typed And Aggregation Waits Only For Active Edges

**风险**：错误变量预填妨碍成功分支选值，或部分业务输出抢占兜底结果。

**前置状态与触发**：两条路径在 Aggregator 汇合，按顺序声明普通业务值和失败路径兜底值为同类型候选。
让 Agent 和脚本分别成功或进入失败分支，并覆盖脚本已收集或尚未取得系统输出的情况。

**必须成立**：仅启用策略的节点声明字符串类型的错误变量，成功时两者未赋值。
失败路径读取稳定错误类别及摘要，读取已采集的脚本系统输出，业务输出保持未赋值。
Aggregator 只等有效入边，并取声明顺序中首个已赋值候选；失效边上的业务结果不会参与选值。

**禁止结果**：写入半成品、伪造系统输出或退出码，或在终态已可见后才单独补写选路所需变量。

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 变量目录按启用状态声明错误变量，成功不赋值，失败与终态同事务写入且遵循 owner 和类型 | [事务写入](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/db/src/repository_tests.rs#L1185)、[新一项成功时不复用错误值](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/backend/src/workflow/run/retry_composite_tests.rs#L93) | Partial |
| 脚本已完整采集的 stdout、stderr 与 exitCode 可读，缺失值与 Agent／脚本业务输出保持未赋值 | [脚本失败变量和诊断](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/db/src/repository_tests.rs#L1185) | Partial |
| 成功及失败两种路径均可汇合，Aggregator 不等待被钝化的边，并保持既有候选优先级 | [两路汇合及跨项隔离](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/backend/src/workflow/run/retry_composite_tests.rs#L118)、[多个候选均赋值时按声明顺序选取](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/application/src/workflow_run/engine/aggregator_tests.rs#L712) | Covered |

**决策依据**：[节点级失败路由 D2、D4][adr]及[变量聚合](variable-aggregator.md)。

## Containers Settle The Item Or Round After The Failure Branch

**风险**：把成员已吸收的失败提前计为容器失败，或遗漏失败分支自身的错误。

**前置状态与触发**：在 foreach 或 while 中，由成员触发失败路由。分别验证路径补足容器所需输出、
缺少结算值，以及失败路径上再遇未捕获失败。

**必须成立**：foreach 的收集值有效且该项没有未捕获失败时，该项成功且不计入 `failed_count`；结算失败才按
`fail` 或 `continue` 策略记账。while 以本轮应有的 feedback、until 或 outputs 结果结算，
沿用轮次预算和 `loopExit` 规则。轮内诊断变量保持作用域隔离。

**禁止结果**：成员一进入 `FailedHandled` 就结束容器、将过期轮结果用于新轮，或吞掉容器结算错误。

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| foreach 在兜底产出有效且无未捕获失败时成功；缺值，或已有收集值但另一活动路径存在未捕获失败时，按两种容器策略结算 | [两种缺值结算策略](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/backend/src/workflow/run/retry_composite_tests.rs#L65)、[混合成功与兜底项](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/backend/src/workflow/run/retry_composite_tests.rs#L118) | Partial |
| foreach 开始新一项时，同事务清理区域成员旧变量并绑定新的 `item`、`index`，区域外变量仍可用 | [成功项不复用上一项错误值](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/backend/src/workflow/run/retry_composite_tests.rs#L93)、[成功项不复用上一项兜底输出](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/backend/src/workflow/run/retry_composite_tests.rs#L118) | Partial |
| while 在失败分支恢复后可继续或早退，计入既定预算；缺值、类型错误和未捕获失败仍按轮规则失败 | — | Missing |

**决策依据**：[节点级失败路由 D3][adr]、[迭代节点](iteration-node.md)和[while-Loop](while-loop.md)。

## Local Recalculation Retires Both Candidate Branches

**风险**：局部调试切换分支后复用旧选路或变量，导致错误的下游输出。

**前置状态与触发**：选择启用 `failBranch` 的节点重新执行，使结果从成功变为已处理失败，再从
已处理失败变回成功。单独验证上游保留了 `FailedHandled` 节点的重算。

**必须成立**：预览包含两条路径可能受影响的下游；修订生效时，旧尝试、选路和变量按影响范围失效。
新尝试落盘后只激活实际终态对应的路径。保留节点继续按其有效持久状态投影。

**禁止结果**：沿用旧尝试的错误变量或业务变量，或切换分支时重复派发范围外的兄弟节点。

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 成败双向切支均清理旧路径及变量，在新修订下只调度活动路径 | — | Missing |
| 范围外保留的已处理失败终态仍正确投影，独立兄弟不重跑 | [保留终态投影](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/application/src/workflow_run/engine/branch_projection.rs#L298) | Partial |
| 切换发布快照时，保留的 `FailedHandled` 行须保留失败路由及沿用错误值的兼容声明，实际清除的行及撤销的错误值可豁免对应检查；详见下列快照切换用例 | — | Missing |

**决策依据**：[节点级失败路由 D5][adr]、[快照切换续跑 D1][snapshot-resume-adr]及[运行内局部调试](debug-from-selected-execution.md)。

## Snapshot Resume Validates Retained Handled Failures

**风险**：错误豁免使保留的失败终态失去选路或错误值声明；过严的门禁拒绝可完整清除的旧尝试。

**前置状态与触发**：运行含 `FailedHandled` 行及已赋值错误变量的容器，以目标 v3 快照续跑。分别让恢复计划重跑容器、保留含旧行的有效前缀，并改变目标节点的失败路由及错误变量声明。

**必须成立**：预览与提交采用相同规划规则。实际保留的失败行仍能投影 `fail` 边，沿用的错误值具有兼容声明。只有提交实际软删除的行和撤销的错误值可豁免对应检查。清除后的旧尝试、变量、账本和选路不再参与调度。

**禁止结果**：按容器成员身份直接豁免；把保留行误判为待清除；沿用声明缺失或类型变化的错误值；放宽其他快照兼容性门禁。

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 目标 v3 图关闭成员失败路由，容器重跑实际软删除旧行并撤销错误值时，预览允许且提交后旧尝试、错误值、账本和选路均不参与调度 | [清除 foreach 单元](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/backend/src/workflow/run/retry_composite_tests.rs#L94) | Partial |
| 相同目标图保留该行时，预览与提交均拒绝；沿用错误值的声明缺失或类型变化时也拒绝，原快照、修订和变量仍可读 | [预览拒绝移除保留行的失败路由](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/backend/src/workflow/run/retry_edge_tests.rs#L93)、[规划时拒绝移除路由，兼容图保留错误值](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/application/src/workflow_run/engine/snapshot_switch.rs#L357) | Partial |
| 保留行具有失败路由及兼容声明时，切换后按持久终态走失败路径，读取切换前已赋值的错误值 | [保留失败行、变量及实际失败路径](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/backend/src/workflow/run/retry_edge_tests.rs#L93) | Partial |
| 预览豁免集合分别受提交实际清除行及撤销值的约束，覆盖作用域关闭、局部调试保留前缀和容器重放；其他快照兼容性检查继续生效 | [保留调试 foreach 前缀](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/backend/src/workflow/run/debug_tests/foreach/boundaries/cross_container.rs#L7) | Partial |

**决策依据**：[快照切换续跑 D1][snapshot-resume-adr]。

## Snapshot Switch And Resume Commit One Consistent State

**风险**：切换与清除分开提交留下无法按目标快照投影的状态，或过时的预检 payload 覆盖更新后的运行状态。

**前置状态与触发**：完成快照切换预检后续跑，分别让预检依据保持一致、在提交前变化，或在数据库事务内注入修订写入与清除失败。

**必须成立**：同一事务校验预检依据，并提交快照、修订、有效行、变量、作用域、容器账本、分支投影、待重放状态及可调度状态。依据变化时重新规划并验证或拒绝；调度只在提交后启动。事务失败保留原数据库状态；此前已进行的工作区回滚仍遵循 `pre_rollback_checkpoint` 恢复边界。

**禁止结果**：中间快照绑定状态持久可见；过时 payload 覆盖并发修改；事务失败后启动新调度。

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 成功切换时快照、修订、行、变量、作用域、容器账本、选路、待重放和运行状态同事务生效，新调度读取提交后的有效状态 | [发布快照切换和失败节点续跑](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L243) | Partial |
| 预检后改变运行状态或栅栏、源或目标快照和修订或配置基线、变量池 revision 或 payload、有效行与作用域或恢复状态、历史失败行时，过时计划不能提交或启动调度 | [运行、快照、修订和 payload 变化](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L433) | Partial |
| 注入清除或修订写入失败，数据库各项状态保持提交前一致，工作区回滚仍可通过既有 checkpoint 恢复 | [清除 foreach 旧行失败回滚](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/backend/src/workflow/run/retry_composite_tests.rs#L148)、[基线写入失败回滚](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L410) | Partial |

**决策依据**：[快照切换续跑 D2][snapshot-resume-adr]。

## Downgrade Never Reinterprets A Handled Failure

**风险**：旧版用空图覆盖草稿、启动清理改写运行历史、忽略失败策略或误解新终态。回退成功后的残留迁移记录
也会使旧版无法再次启动。

**前置状态与触发**：在新版编辑、发布、运行和导出含 `failBranch` 的图，覆盖平面图、容器内成员、文件导入、
`.orax` 与 Marketplace。分别以仅含在用 v3 草稿、仅含在用 v3 发布版本、仅含在用 v3 运行快照的数据库
启动迁移前的旧二进制，随后在新版重开。另以用户在升级前自行制作的备份和按 D5 清理后的数据库进行回退。

**必须成立**：编辑器保存含 `failBranch` 的图时写 v3，关闭最后一个策略并移除出边后写回原格式。
发布保留草稿文档，运行保留绑定的快照。含任意 `FailedHandled` 行（包括已软删除行）的运行只能切换到实际存储为 v3 的冻结快照。旧版在读取工作流及启动清理前被任一在用的 v3 图拦住，
闸门记录、草稿和运行状态保留。目标版本兼容时，用户可恢复升级前备份，或清理全部在用 v3 图后回退。

**禁止结果**：旧版用空图覆盖草稿、在回退被拒绝时改写运行、静默忽略失败策略、改写新状态或错误续算。
放行后库中不得残留占位迁移记录或临时触发器。

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 编辑器保存与文件导入按内容派生格式。关闭最后一个策略并移除出边后写回原格式。发布原样复制草稿，运行绑定的既有快照保持原格式 | [v3 保存派生和回退格式](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/packages/workflow-runtime/src/graph-codec.test.ts#L31) | Partial |
| 文件、.orax 和 Marketplace 的 v3 文档保留根级交换元数据。根级描述优先，扩展字段不影响执行。无策略的 v3 包可原样存储、发布和运行，也会被闸门识别。编辑器再次保存该草稿时写回原格式 | [v3 交换封装保真](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/packages/app-shell/src/features/workflow-editor/workflow-skill-replacement.test.ts#L176) | Partial |
| 旧版拒绝导入和执行 v3 平面图及 v3 容器图，零派发。新版拒绝旧格式中的 `failBranch`、带根级图数组或缺少内层图的 v3 | [v3 解包与错误格式拒绝](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/application/src/workflow_run/engine/execution_document/tests.rs#L7) | Partial |
| 新版独立校验图文档 v3 与 Agent 配置 v5，往返持久化和传输 `FailedHandled`，保留旧状态的读写能力 | [已处理失败落盘并读回](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/db/src/repository_tests.rs#L1185) | Partial |
| 仅有在用的 v3 草稿、发布版本或冻结运行快照时，各自足以拦住回退，包括 v3 与非法 JSON 并存的情况。闸门记录和工作流数据保留，新版仍可打开 | [旧迁移目录上的拒绝与重新打开](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/db/src/migration/schema/schema_v0034.rs#L39) | Partial |
| 节点行可解码、存在待清理的 `Running` 尝试时，闸门先于旧版启动清理拦住回退，运行状态保持原样。将不可解析的冻结图直接交给旧版清理时，持久化的失败结果可独立复现 | — | Missing |
| 从仍有激活 v3 发布版本和引用运行的库开始，保存原格式，发布并激活兼容版本，删除引用运行再删除 v3 版本（或若父工作流已软删，删除最后一个引用 v3 快照的归档运行时同事务回收孤儿 v3 快照，见 [workflow-delete-read-only-run-archive.md](workflow-delete-read-only-run-archive.md)）。只剩软删除 v3 行时闸门放行，非法 JSON 也不会使版本检查抛错 | [软删除后回退](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/db/src/migration/schema/schema_v0034.rs#L39) | Partial |
| 放行后 `migrations` 无占位行，执行连接无检查产生的临时表或触发器，关闭后再次启动旧版成功 | [回退无残留并以旧目录重开](https://github.com/ora-space/desktop/blob/f1173daad0b4b5d170f8a0efe5e38443f1fdc9e5/crates/db/src/migration/schema/schema_v0034.rs#L39) | Partial |
| 脚本配置的检查与 v3 闸门使用独立的持久化迁移，任一步失败都会停止后续回退。已成功回退的较新迁移可在新版打开时重新应用 | — | Missing |
| 目标冻结快照为非 v3 时，存在本次将清除或此前已软删除的 `FailedHandled` 行的运行，预览与提交均拒绝改绑；无历史失败行的运行仍可按既有兼容门禁切换，在用 v3 快照仍能拦住旧版 | [将清除的 foreach 失败行仍触发格式门禁](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/backend/src/workflow/run/retry_composite_tests.rs#L94)、[含历史软删除失败行的格式门禁](https://github.com/ora-space/desktop/blob/2e89dc83f402aa87295be9acda0af1593bc1ff7c/crates/backend/src/workflow/run/retry_edge_tests.rs#L93) | Partial |
| 用户自行制作的升级前备份可由对应旧版恢复，原 v3 数据仍可从保留的新版数据库打开 | — | Missing |
| 在旧版读者边界测试中，仅读取运行级的摘要仍可返回。遇到 `FailedHandled` 的节点读取和续算失败，reconcile 跳过受影响运行 | — | Missing |

**决策依据**：[节点级失败路由 D5][adr]及[快照切换续跑 D1][snapshot-resume-adr]。

[adr]: ../../../../decisions/desktop/core/workflow/20261208-node-failure-routing.md
[snapshot-resume-adr]: ../../../../decisions/desktop/core/workflow/20261217-snapshot-resume-handled-failures.md
