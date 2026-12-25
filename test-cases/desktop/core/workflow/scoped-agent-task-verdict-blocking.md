# 循环内自动 Agent 任务判定阻塞核心用例

本文件是[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md)的核心验证义务。ADR 为 `implemented`。直接证据固定于已合并的 Desktop 实现版本，按各项义务分别记录完整、部分或缺失的验证。根级或普通容器用例只作为其实际证明的相邻规则证据，尚缺的区域组合验证在对应行明确列出。

## Scoped Task Verdict Configuration Must Fail Closed Across Versions

### 风险

区域配置被旧端丢弃或 mock 接受但正式执行拒绝。

### 前置状态

外层自动、外层交互、foreach 自动、while 自动四类节点，包含旧图和新图。

### 触发

开启/关闭、编辑草稿、导入导出、发布、启动、兼容快照接管。

### 必须成立

区域自动仅在新版本接受合法 criteria，关闭后按实际剩余能力版本；旧外层 5/7 行为不变；非法空值、低版本、未支持的区域交互或嵌套拒绝。已认识根级候选的低版本 Desktop 打开含稳定区域停靠的运行时，按 interrupted_by_restart 失败关闭，保留证据，升级后按既有失败恢复契约续跑。

### 禁止结果

静默剥离 failureBlock、只在 UI 拒绝或只在 mock 放行。


### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V01 真实编辑器、codec/transfer、发布/启动与 mock 的合法形状一致 | [v8 编辑/关闭回退](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/features/workflow-editor/workflow-agent-completion-fields.test.tsx#L94)；[两容器图门禁](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/application/src/workflow_run/engine/loop_graph/tests.rs#L32)；[mock 根级 v5 正规化与带归属标记的 Agent v8 版本校验](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/packages/workflow-mock/tests/agent-completion.test.ts#L260)；[带归属标记的 Agent v8 配置 transfer 往返](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L346)；[真实 foreach v8 启动](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L239)。缺合法 foreach/while 容器整图的 mock 校验和 transfer 往返，以及真实界面连续编辑、发布到启动的端到端串联。 | `Partial` |
| V02 旧配置、新版本门禁、旧客户端显式拒绝和根级 v5/v7 回归 | [低版本与区域交互拒绝](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/application/src/workflow_run/engine/loop_graph/tests.rs#L32)；[根级 v7 交互门禁](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/application/src/workflow_run/engine/agent_config.rs#L863)；[未知版本拒绝及 v8 解析](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/application/src/workflow_run/engine/agent_config.rs#L878)。缺旧二进制显式拒绝的直接验证。 | `Partial` |
| V32 旧版二进制打开已停靠区域运行失败关闭，候选证据保全；升级后按既有失败恢复契约处理 | [历史 Backend 跨版本降级打开、候选/文件/checkpoint 保全及升级后 Keep resume 恢复（`ignored` 试验，以旧提交 `92344056e` 真实 `Backend::open` 两次读取）](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L438)。未覆盖旧版完整 Desktop shell 且不随单版本 CI 自动运行，按实保留 `Partial`。 | `Partial` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D1、不变量 2、8。

## Scoped Semantic Failure Must Park Without Publishing Candidate Outputs

### 风险

判定与输出、技术执行失败混淆，容器账本或后继消费未达标候选。

### 前置状态

foreach/while 各含一个启用 failureBlock 的自动 Agent、依赖其输出的后继及独立分支。

### 触发

真实 HTTP MCP 判定通过、失败、缺失、非法或陈旧回报，搭配有效/无效业务输出与技术失败。

### 必须成立

每次尝试独立 token；失败/缺失原子 Pending、候选原因和文件变更；通过且合法才正常写入；通过但非法输出、会话超时等沿技术自动重试和 failBranch。

### 禁止结果

候选或 handoff 提前进入池、语义失败消耗技术自动重试、隐藏补问、foreach continue 在合法等待时写失败项。


### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V03 foreach/while 使用同一宿主协议和候选快照验证 verdict 通过、失败和缺失；非法回报及重试后用旧尝试 token 的迟到回报均被拒绝，当前判定保持原值 | [foreach 真实宿主通过、失败、`blockedOutcome` 候选快照断言与旧 token/非法报文拒绝](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L239)；[while 同契约与候选快照断言](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L244)；[两容器 missing、再次停靠及旧 token 拒绝](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L249)。 | `Covered` |
| V04 语义失败与技术失败/输出契约/failBranch 分流且候选隔离 | [两容器失败判定与缺判定不走 failBranch、不耗技术重试且拒绝非法候选 force](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict/failure_paths.rs#L71)；[两容器会话技术失败与通过但非法结构化输出走 failBranch 并在同位置恢复](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict/failure_paths.rs#L144)；[两容器 missing 隔离技术重试预算](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L249)。 | `Covered` |
| V05 不依赖该节点的活动分支按既有调度策略推进 | [foreach/while 停靠后独立就绪分支继续调度完成且不释放依赖后继](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_concurrency_gates.rs#L192)；[根级停靠后独立分支继续](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/transitions.rs#L696)。 | `Covered` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D1、D3、不变量 2、4。

## Retry And Force Must Address The Current Execution Position

### 风险

旧点击、错项错轮或并发动作创建重复尝试、发布错误结果。

### 前置状态

foreach 第 2 项与 while 第 2 轮分别已经稳定阻塞，保留已完成前驱和前一项/轮。

### 触发

直接重试、补充提示重试、再次失败、合法 force、非法输出 force；并发两次重试或重试/force；旧 owner/scope/nodeRunId、归档或调试确认中的请求。

### 必须成立

旧尝试失败结算归档与新尝试原子建立，仅在原位置派发，保留 scope/iteration/同项 input 和历史，新会话/新 token，重置技术预算；force 只提交合法候选及审计，普通完成或聊天不能绕过；陈旧操作失败且无副作用。

### 禁止结果

同一执行位置出现两个有效尝试、从另一项或轮取配置/失败记录、新建 owner 或重跑前驱。


### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V06 foreach/while 直接和附提示重试，保留当前未结算位置及新 token | [foreach 附提示重试、新旧 token 唯一与旧 token `stale_attempt`](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L239)；[while 附提示重试、新 token 与原 scope 保留](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L244)；[两容器直接重试保持项或轮位置且物理 token 独立](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L249)。 | `Covered` |
| V07 再次阻塞与随后技术自动重试保留链、预算与提示 | [两容器先耗尽预算再重复停靠、附提示人工重试后接续技术自动重试（保留链、重置预算与提示注入）](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_verdict_gates_tests.rs#L83)；[人工重试替换隔离单测](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/operations/blocked_retry.rs#L84)。 | `Covered` |
| V08 合法 force、输出契约不合法拒绝及完整审计 | [两容器合法 force 及完整 `completion_forced` 审计对象断言](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_concurrency_gates.rs#L192)；[两容器非法业务输出候选拒绝 force（`WorkflowNodeIncomplete`）](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict/failure_paths.rs#L71)。 | `Covered` |
| V09 重试/force 并发、旧点击、失效 owner/scope/归档与调试栅栏拒绝 | [两容器并发双重试与重试/force 竞争仅放行其一且无重复活动尝试](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_concurrency_gates.rs#L315)；[停止中调试栅栏与归档/删除工作流拒绝 retry 与 force](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_concurrency_gates.rs#L385)；[已提交退出意图拒绝 retry/force](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3370)；[陈旧位置与同项失败拒绝重试](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3171)。 | `Covered` |
| V10 提交后派发失败收口，不滞留无执行者 Running | [foreach 替换提交后冻结图不可读失败关闭无派发](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/retry_composite_tests.rs#L981)；[while 替换提交后轮次不可读失败关闭无派发](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/retry_review_tests.rs#L337)；[while 公开 Backend `AFTER INSERT` 派发故障 E2E 收口与证据保全](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L336)。 | `Covered` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D2、D4、D6、不变量 1–3、5、7。

## Foreach Must Settle The Same Item Exactly Once

### 风险

重试被当作下一项，丢失已有账本或用上一项输出冒充本项。

### 前置状态

三项输入，第一项成功，第二项含并行或 Condition 汇合和收集目标，自动 Agent 阻塞。

### 触发

在 fail/continue 两策略下暂停、重试、force、重复回报，含同项兄弟先完成或被中断、真实失败、收集目标未运行。

### 必须成立

第二项 item/index、owner 和有效前驱保持，账本尚无第二项，候选未写入；合法释放后按实际当前项结构结算，成功或真实失败按既有策略一次处理；同项未处理 Failed 出现时同事务取消停靠尝试、保全候选证据；失败先提交后兄弟迟到判定同样不得重新等待，普通 Running 兄弟自然排空；不重跑第一项；明确保留已开始的越界项及后续合法索引。

### 禁止结果

第二项等待期间开始第三项、误记失败、双账本、收集上一项值、因数组缩短将前序节点改归其他项，或等待人工处理已确定失败的项。


### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V11 fail/continue 下阻塞不结算、前缀和同项已完成成员保留 | [fail/continue 下第二项账本未结算、前项保留与同项 `Condition` 分支决定保留且 `resume` 不越过停靠](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_ledger_round_tests.rs#L113)；[同一项身份与停靠资格](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3171)。 | `Covered` |
| V12 释放后当前项恰好一次收集、后续项推进及旧值隔离 | [fail/continue 阻塞释放后精确收集值、重复回报隔离与后续项推进](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_ledger_round_tests.rs#L113)；[两项依序推进 E2E](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L239)。 | `Covered` |
| V13 同项未处理失败前后两种顺序、取消停靠保全证据、普通 Running 排空后 fail/continue；无收集目标与越界已开始项按原策略结算 | [fail/continue 同项失败取消停靠保全顶层 `file_changes`、在途 `Running` 兄弟排空后一次结算及下游收集目标未运行组合](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_ledger_round_tests.rs#L201)；[同项失败与判定先后、陈旧重试拒绝](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3171)；[越界已开始项](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/debug_tests/foreach/boundaries/parallel.rs#L186)。 | `Covered` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D2–D4、不变量 1、3、4、5。

## While Must Keep The Round State Until Lawful Settlement

### 风险

保留轮次的同时错误重算 feedback 或提前创建下一轮。

### 前置状态

有 carried values、Condition、命名输出和 until 的 while，多轮，同轮自动节点阻塞。

### 触发

在第二轮重试或 force，重复完成；在最后一轮配置两种上限策略；同轮独立分支达到有效 loopExit。

### 必须成立

保持同一个活动 scopeId、roundIndex、轮内变量和分支事实；直到合法结算才同时求 feedback/until，提交下一轮或父输出一次；早退按持久化退出意图冻结合法输出、撤销本轮在途节点。

### 禁止结果

无条件从首轮开始、跨 scope 取候选、提前求上限或重复创建轮；退出后候选写入池。


### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V14 while 保留已完成轮与活动 scope，重试/force 后正常反馈推进 | [while 第二轮重试前后核对结构化 `LoopRoundExecutionState`、分支事实、carried values、feedback 与命名输出](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_ledger_round_tests.rs#L341)；[首轮重试、次轮 force 与 scope 保留 E2E](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L244)。 | `Covered` |
| V15 最后一轮等待不触发上限，重复回报仅一次结算及导出 | [最后一轮停靠后 `resume` 不提前结算、覆盖 fail/succeed 两种上限策略且重复回报仅结算导出一次](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_ledger_round_tests.rs#L463)；[最后一轮先等人工 force 后成功 E2E](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L244)。 | `Covered` |
| V16 loopExit 与等待并存时撤销阻塞、冻结合法输出并完成清理 | [while 阻塞与 `loopExit` 并存撤销停靠、保全顶层 `file_changes`、冻结退出输出并完成清理](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_ledger_round_tests.rs#L549)；[while 阻塞重试与退出意图的候选保全](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3313)。 | `Covered` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D2–D4、不变量 1、3、4、5。

## Boot Recovery Must Preserve Only Proven Parked Positions

### 风险

while owner Running 被误当作仍有进程而整图失败，或使用过宽豁免导致真实执行中断被忽略。

### 前置状态

以真实持久状态停靠的根级和两类容器，含根级或 while 无依赖已就绪工作、关闭程序、普通 Running 兄弟、脚本等待、已受理调试、有效退出意图以及不可解析/归属失效的 Pending。

### 触发

在停靠事务前后、替换事务前后和 owner 结算前后中断进程，重新启动并再次启动；后续主动重试。

### 必须成立

合法停靠和当前位置跨重启保留，恢复不会重发旧会话，按普通调度波继续处理已就绪工作（根级独立、while 活动轮就绪分支，以及 foreach 既有 advance 规则）；foreach 内普通中断成员按当前项失败处理，同事务取消同项阻塞并保全证据，按 fail/continue 结算而无需人工释放；while 或外层普通中断按原整图失败契约收口、普通 resume 从首轮；既有脚本等待/exit/debug 恢复仍生效；无法验证的 Pending 明确失败。

### 禁止结果

凭 owner Running 无差别失败、跳过真实中断、非法 Pending 永久等待、重复启动创建新轮或重新启用旧 token。


### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V17 foreach 停靠跨重启/重复重启，保留项及账本并可重试；根级自动阻塞或交互等待时独立已就绪分支继续且旧尝试不重发 | [foreach 重复 sweep/resume 保留项、账本与派发不变并支持重启后人工重试](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_cancel_tests.rs#L129)；[根级交互等待经 `reconcile_running_workflow_runs` 仅派发独立就绪分支且不重发旧交互尝试](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_termination_tests.rs#L160)；[重开后端保留 foreach 第二项并 force E2E](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L239)；[根级自动阻塞恢复独立就绪分支](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/engine.rs#L532)。 | `Covered` |
| V18 while 停靠跨重启/重复重启，保留活动 scope、按既有调度推进无依赖就绪节点并可重试 | [while 重复 sweep/resume 保留活动轮与派发不变并支持重启后人工重试](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_cancel_tests.rs#L129)；[while 活动轮停靠经 `reconcile_running_workflow_runs` 仅在同 scope 派发独立就绪分支并经 `dispatch_blocked_retry` 收敛](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_termination_tests.rs#L266)；[重开后端保留 while 第二轮 scope E2E](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L244)。 | `Covered` |
| V19 foreach 同项普通中断 + 阻塞原子取消并保全候选，无需人工释放，fail/continue 恰好一次收口 | [foreach fail/continue 下同项停靠与 Running 兄弟启动中断原子取消、保全顶层 `file_changes` 并一次结算](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_cancel_tests.rs#L219)；[同项失败两种顺序，停靠取消与重试拒绝](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3171)。 | `Covered` |
| V20 while/外层真实 Running 中断失败并保全阻塞证据，原 resume 语义 | [while 第 2 轮停靠与 Running 兄弟启动中断失败关闭、保全顶层 `file_changes` 且 `resume_from_failure` 从第 1 轮重开收敛](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_cancel_tests.rs#L281)；[外层普通中断/重复 sweep 与阻塞证据](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/recovery.rs#L423)。 | `Covered` |
| V21 与脚本退避、debug fence/重放、pending loopExit 共存的恢复 | [两容器停靠与计划内脚本退避共存重启恢复](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_boot_coexistence_tests.rs#L221)；[调试重放修订 `failureBlock` 与 `StopFailed` 调试栅栏跨重启保留及拒绝](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_boot_coexistence_tests.rs#L387)；[while 停靠与 pending `loopExit` 经 `run_workflow_run_boot_sweep` 重复重启恢复并重发清理](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_boot_coexistence_tests.rs#L662)。 | `Covered` |
| V22 损坏或不属于活动位置的 Pending 收口、崩溃点前后幂等 | [两容器损坏 Pending 重复 sweep 失败关闭且幂等](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_cancel_tests.rs#L335)；[foreach 已结算项与 while 已关闭旧轮残留 Pending 重复 sweep 失败关闭且快照幂等](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_termination_tests.rs#L397)；[根级非法 Pending-only 重复 sweep 收口](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/recovery.rs#L392)。缺停靠、替换事务前后的崩溃点矩阵验证。 | `Partial` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D5、不变量 1、4–6、8。

## Owner Termination Must Win Over Late Actions And Preserve Candidate Evidence

### 风险

早退、兄弟致命失败、整图取消后仍可重试；候选文件证据因批量终态 SQL 丢失。

### 前置状态

foreach 或 while 有候选文件变更及 checkpoint，兄弟可失败、早退或取消。

### 触发

各顺序下 park/重试/force/取消/失败/loopExit 交错，含迟到 tool 回报、已认领 retry、cleanup 失败及恢复。

### 必须成立

已关闭位置的操作拒绝，晚到回报不能恢复 Pending、输出或通知；真实失败与取消归因按现有传播，阻塞候选文件证据和历史进入其终态；清理失败继续 fail-closed，重复操作幂等。

### 禁止结果

终态留下可操作 Pending、早退后写轮输出、重复通知、把缺失文件证据标成完整。


### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V23 整图取消/外部分支失败在停靠前后两顺序均正确 | [foreach/while 整图取消与外部分支失败在停靠前后四种顺序均正确收口、保全顶层 `file_changes` 证据且拒绝陈旧重试](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_cancel_tests.rs#L370)；[取消后迟到回报证据及一次失效广播](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/transitions.rs#L347)。 | `Covered` |
| V24 while 同轮失败/loopExit 清理竞争、故障及恢复 | [while 同轮兄弟致命失败与 `loopExit` 清理故障 fail-closed、保全顶层 `file_changes`、不发布冻结退出输出、拒绝陈旧重试与重复回调](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_termination_tests.rs#L465)；[撤销停靠后重复启动恢复 `loopExit` 清理，保全候选证据与冻结输出](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_boot_coexistence_tests.rs#L662)。 | `Covered` |
| V25 候选文件变更、checkpoint/完整性与迟到回报的安全结算 | [两容器取消与外层失败（先停靠/后停靠）均保持 `file_changes_status = "unavailable"` 不被提升，迟到停靠经 `WorkflowRunTransitions` 幂等结算、仅广播 1 次失效且无阻塞提醒](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_recovery_termination_tests.rs#L669)；[中断后候选文件/checkpoint 与实际恢复](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L95)。 | `Covered` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D2–D5、不变量 1、4–6。

## History And Recovery Must Use A Single Execution Position

### 风险

while 的 iteration 为 null 导致错轮失败注入；历史阻塞候选通过 retry_chain 进入回滚却遗漏所有权校验。

### 前置状态

foreach 多项、while 多轮，存在前轮失败/成功、当前多次人工/技术重试及局部调试重放；至少一个共享工作树兄弟或其他 run 写入重叠路径。

### 触发

新重试读取 previous_failure/handoff，历史展示，保持文件的正常重试，显式 nodeFiles/checkpoint 回滚预览与提交。

### 必须成立

历史及失败注入归属当前执行位置，跨代次只经明确重放关系或普通恢复的唯一前任 owner 关联。普通恢复的 foreach 仅追溯前任未结算项，while 仅追溯前任同序号的 Failed/Cancelled 轮；实际链保留最早 checkpoint 与文件差异，人工重试不回滚，破坏性回滚按共同准入/保真/归属检查所有受影响候选，含软删阻塞尝试；归属不足拒绝写文件。

### 禁止结果

注入前一项/轮的失败或交接、历史成功掩盖当前轮失败、擦除独立成功节点或其他 run 的修改。


### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V26 foreach/while 当前位置历史和 previous_failure/handoff 隔离，合法重放关联 | [两容器 handoff/失败隔离、`continue` 策略 `resumePredecessorIndex` 限制及拼装提示词注入断言](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_history_rollback_tests.rs#L279)；[已成功恢复的失败不再次注入](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_review_tests.rs#L72)；[旧轮失败隔离](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_review_tests.rs#L136)；[普通恢复的明确前任关联与已处理失败隔离](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_review_tests.rs#L170)；[检查器区分旧 owner](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/state/data/workflow-runs-retry.test.ts#L612)。缺显式调试重放关联的注入验证，以及经过真实执行器的提示词验证。 | `Partial` |
| V27 人工 keep 重试与后续 resume/debug 共享完整 retry_chain | [两容器 keep 重试保持工作树文件、`WorkflowDebugStore::edit_context`/`preview` 与 `plan_rollback` 共享消费同一 `retry_chain`（基线 `first_chk` 与并集文件差异）并真实回滚](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_history_rollback_tests.rs#L465)；[while 已成功替换的旧链参与回滚计划](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L233)。 | `Covered` |
| V28 历史阻塞候选及兄弟/其他运行重叠文件安全拒绝和合法回滚 | [foreach 退役候选不重叠真实 Git 回滚、重叠场景区分原因并实测 `apply_rollback` 双模式拒绝与 `OperationActive` 调试守卫](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_history_rollback_tests.rs#L615)；[`stopping` 调试栅栏拒绝带 `Checkpoint` 回滚恢复并保全文件](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/crates/backend/src/workflow/run/scoped_history_rollback_tests.rs#L813)；[独立兄弟文件保全](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L1401)；[共享工作区其他运行文件保全](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L1458)。 | `Covered` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D2、D4、D6、不变量 3、7。

## Scoped Waiting Must Be Discoverable And The Root Contract Must Remain Stable

### 风险

UI 看见容器 Running 无法导航到阻塞项，或旧提醒针对后来的轮/尝试。

### 前置状态

根级及两容器有合法阻塞，多个并行分支或恢复场景，失败原因和候选输出含敏感文本。

### 触发

读取运行列表、展开/选项或选轮、通知跳转、重试、调查已结束历史和老图。

### 必须成立

位置/尝试可辨认，容器 Running 不遮蔽等待，UI 动作发送所见 nodeRunId；无依赖工作可并存，终态只读；通知携带原 nodeRunId 并提交后去重；已失效提醒打开原尝试只读历史或运行概览，旧通知不猜测项/轮，正文不传候选原文；读投影无模型/工作区扫描。

### 禁止结果

展示已关闭位置为可重试、自动重试语义未达标、破坏旧根级功能。


### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V29 真实 Desktop 编辑—运行—等待—项/轮导航—重试/放行 | [foreach Desktop 后端宿主/API E2E](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L213)；[while Desktop 后端宿主/API E2E](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L218)；[通知定位到原项轮](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L488)。缺真实可视 Desktop 编辑、等待、导航、点击重试和放行完整串联。 | `Partial` |
| V30 运行聚合/通知去重、隐私、终态及读投影 | [运行聚合等待](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/features/workflow-run/loop-round-state.test.ts#L120)；[仅有效 Pending 投影](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/workflow-runtime/src/run-projection.test.ts#L51)；[按 `nodeRunId` 尝试级独立去重](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L559)；[通知隐私及定位](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L614)；[取消后失效广播](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/transitions.rs#L347)；[提交后通知](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/transitions.rs#L484)。缺读投影不触发模型或文件扫描的独立负向验证。 | `Partial` |
| V31 根级和未启用 failureBlock 的全量回归 | [根级原位置重试](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L41)；[根级 missing 恢复和 force](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L112)；[根级能力 opt-in](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L370)；[已批准 head `e912ba6e` 的全量 CI（attempt 2）](https://github.com/ora-space/desktop/actions/runs/50976616350)（Linux/Windows Rust、E2E、Tauri；前端偶发失败重跑后通过，ci-ok 成功）。已合并提交 `05e764ff` 与已批准 head 的 27 个引用源码文件完全一致；该次 CI 对应已批准 head；合并提交自身的 main CI 独立运行。 | `Covered` |
| V33 任务阻塞通知绑定原 nodeRunId，迟到/失效及旧通知定位到对应只读历史或运行概览 | [通知原尝试定位](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L488)；[原尝试退役回退概览](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L509)；[旧循环/迭代通知无 `nodeRunId` 回退运行概览且不猜测项轮](https://github.com/ora-space/desktop/blob/3dbe159eab12046be7c9730f8b1a3ac164b3fc60/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L528)；[终态退役后回退结果](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L534)；[活跃运行退役后回退概览](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L538)；[原 nodeRunId 与旧载荷兼容](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/contracts/src/app_event.rs#L321)。 | `Covered` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D1、D4–D6、不变量 5、8。
