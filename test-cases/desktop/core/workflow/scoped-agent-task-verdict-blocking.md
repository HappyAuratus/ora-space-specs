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
| V01 真实编辑器、codec/transfer、发布/启动与 mock 的合法形状一致 | [v8 编辑/关闭回退](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/features/workflow-editor/workflow-agent-completion-fields.test.tsx#L94)；[两容器图门禁](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/application/src/workflow_run/engine/loop_graph/tests.rs#L32)；[mock 根级 v5 正规化、区域版本门禁与回退](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/workflow-mock/tests/agent-completion.test.ts#L260)；[真实 foreach v8 启动](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L213)。缺 mock 整图接受启用 `failureBlock` 的合法 foreach/while v8 配置、循环 v8 codec/transfer 正向往返与连续编辑发布启动。 | `Partial` |
| V02 旧配置、新版本门禁、旧客户端显式拒绝和根级 v5/v7 回归 | [低版本与区域交互拒绝](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/application/src/workflow_run/engine/loop_graph/tests.rs#L32)；[根级 v7 交互门禁](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/application/src/workflow_run/engine/agent_config.rs#L863)；[未知版本拒绝及 v8 解析](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/application/src/workflow_run/engine/agent_config.rs#L878)。缺旧二进制显式拒绝的直接验证。 | `Partial` |
| V32 旧版二进制打开已停靠区域运行失败关闭，候选证据保全；升级后按既有失败恢复契约处理 | 尚无直接行为证据。需要使用真实低版本 Desktop 打开 v8 稳定停靠数据并验证保全、升级及续跑。 | `Missing` |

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
| V03 foreach/while 使用同一宿主协议和候选快照验证 verdict 通过、失败和缺失；非法回报及重试后用旧尝试 token 的迟到回报均被拒绝，当前判定保持原值 | [foreach 真实宿主通过、失败与旧 token/非法报文拒绝](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L213)；[while 同契约](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L218)；[两容器 missing 及再次停靠](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L223)。缺两类容器经真实宿主写入的 `blockedOutcome` 候选快照直接断言。 | `Partial` |
| V04 语义失败与技术失败/输出契约/failBranch 分流且候选隔离 | [missing 隔离技术重试预算和候选](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L223)；[失败候选与后继隔离](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L213)；[根级通过但非法输出路径](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L507)；[foreach 普通失败路由](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_composite_tests.rs#L65)。缺容器判定与技术失败、非法输出和 failBranch 联合验证。 | `Partial` |
| V05 不依赖该节点的活动分支按既有调度策略推进 | [根级停靠后独立分支继续](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/transitions.rs#L696)；[根级阻塞只影响依赖分支](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L417)。缺两容器内合法阻塞与独立已就绪分支、同项在途兄弟的实际调度组合。 | `Partial` |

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
| V06 foreach/while 直接和附提示重试，保留当前未结算位置及新 token | [foreach 附提示重试与新 token](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L213)；[while 附提示重试与新 token、原 scope 保留](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L218)；[两容器直接重试保持项或轮位置](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L223)。缺两类容器直接重试时新旧 token 不同的断言。 | `Partial` |
| V07 再次阻塞与随后技术自动重试保留链、预算与提示 | [再次停靠不消费技术预算](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L223)；[人工重试后技术重试保留提示和链](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/operations/blocked_retry.rs#L82)。缺区域内再次阻塞之后接续技术自动重试的组合。 | `Partial` |
| V08 合法 force、输出契约不合法拒绝及完整审计 | [foreach 合法 force 和审计](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L213)；[while 合法 force 和审计](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L218)；[根级非法业务输出拒绝 force](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L290)。缺区域内非法输出 force 及完整审计值。 | `Partial` |
| V09 重试/force 并发、旧点击、失效 owner/scope/归档与调试栅栏拒绝 | [陈旧 force 与 token](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L213)；[已提交退出意图拒绝 retry/force](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3370)；[陈旧位置与同项失败拒绝重试](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3171)。缺区域双重试、重试与 force 并发，以及归档与调试栅栏组合。 | `Partial` |
| V10 提交后派发失败收口，不滞留无执行者 Running | 尚无人工阻塞重试提交成功后派发失败的直接证据；普通技术自动重试派发失败用例不足以证明此入口。 | `Missing` |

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
| V11 fail/continue 下阻塞不结算、前缀和同项已完成成员保留 | [continue 策略下按项阻塞和前项保留](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L213)；[同一项身份与停靠资格](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3171)。缺 fail 策略下第二项账本未结算及同项已完成节点与分支事实的联合断言。 | `Partial` |
| V12 释放后当前项恰好一次收集、后续项推进及旧值隔离 | [两项依序推进并成功](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L213)；[普通迭代账本](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/iteration_tests.rs#L155)。缺阻塞释放后具体收集值、重复回报只记一次及旧值隔离组合。 | `Partial` |
| V13 同项未处理失败前后两种顺序、取消停靠保全证据、普通 Running 排空后 fail/continue；无收集目标与越界已开始项按原策略结算 | [同项失败与判定先后、陈旧重试拒绝](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3171)；[外部失败后普通成员排空](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3601)；[普通失败收集规则](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_composite_tests.rs#L449)；[越界已开始项](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/debug_tests/foreach/boundaries/parallel.rs#L186)。缺带候选的 fail/continue 完整账本、同项在途兄弟自然排空及证据与越界联合验证。 | `Partial` |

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
| V14 while 保留已完成轮与活动 scope，重试/force 后正常反馈推进 | [首轮重试、次轮 force 与 scope 保留](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L218)。缺带分支事实的第二轮重试及 carried values、feedback、命名输出的明确断言。 | `Partial` |
| V15 最后一轮等待不触发上限，重复回报仅一次结算及导出 | [最后一轮先等人工 force 后成功](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L218)；[普通轮上限重启与重复回调](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/loop_limit_tests.rs#L35)；[两种普通上限策略](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/loop_limit_tests.rs#L125)。缺最后一轮合法阻塞时 fail 策略及重复回报只导出一次组合。 | `Partial` |
| V16 loopExit 与等待并存时撤销阻塞、冻结合法输出并完成清理 | [while 阻塞重试与退出意图的候选保全](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3313)；[普通退出冻结输出及不求反馈](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/loop_exit_tests.rs#L70)；[退出清理恢复](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/loop_exit_tests.rs#L104)。缺区域阻塞与冻结退出输出和清理完成联合验证。 | `Partial` |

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
| V17 foreach 停靠跨重启/重复重启，保留项及账本并可重试；根级自动阻塞或交互等待时独立已就绪分支继续且旧尝试不重发 | [同一进程内重开后端，foreach 第二项原位置保留并 force](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L213)；[根级等待恢复独立就绪分支](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/engine.rs#L532)。缺 foreach 跨进程恢复及重复启动、账本内容和重启后人工重试，以及根级交互等待组合。 | `Partial` |
| V18 while 停靠跨重启/重复重启，保留活动 scope、按既有调度推进无依赖就绪节点并可重试 | [同一进程内重开后端，while 第二轮原 scope 保留](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/scoped_task_verdict.rs#L218)；[重复 sweep/reconcile 原轮保持](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/engine.rs#L592)。缺跨进程恢复、活动轮内独立就绪工作恢复派发及重启后主动 retry。 | `Partial` |
| V19 foreach 同项普通中断 + 阻塞原子取消并保全候选，无需人工释放，fail/continue 恰好一次收口 | [同项失败两种顺序，停靠取消与重试拒绝](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3171)；[普通 foreach 中断 continue](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/recovery.rs#L477)；[普通 foreach 中断 fail](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/recovery.rs#L617)。缺启动中断与实际候选证据、合法停靠及两策略一次结算的组合。 | `Partial` |
| V20 while/外层真实 Running 中断失败并保全阻塞证据，原 resume 语义 | [while 普通成员中断、整图失败及候选保全](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/engine.rs#L641)；[外层普通中断/重复 sweep 与阻塞证据](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/recovery.rs#L423)；[普通显式 resume 首轮重开](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/loop_resume_tests.rs#L217)。缺 while 阻塞与普通中断之后实际执行 resume 的组合。 | `Partial` |
| V21 与脚本退避、debug fence/重放、pending loopExit 共存的恢复 | [while 阻塞与 loopExit](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3313)；[exit 意图下陈旧 Pending 拒绝](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3370)；[任务判定的局部调试撤回](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/debug_tests.rs#L350)；[普通脚本重试等待启动恢复](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/script_engine_tests.rs#L1233)。缺合法区域阻塞与脚本、debug fence、pending loopExit 的真实组合重启。 | `Partial` |
| V22 损坏或不属于活动位置的 Pending 收口、崩溃点前后幂等 | [根级非法 Pending-only 重复 sweep 收口](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/recovery.rs#L392)；[exit 意图陈旧 Pending 拒绝](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3370)；[合法 while 等待重复恢复幂等](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/engine.rs#L592)。缺两容器损坏候选/错误归属的启动清理及跨停靠、替换事务崩溃点矩阵。 | `Partial` |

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
| V23 整图取消/外部分支失败在停靠前后两顺序均正确 | [根级并行失败前后顺序](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/transitions.rs#L771)；[取消后迟到回报证据及一次失效广播](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/transitions.rs#L347)；[先停靠后取消保全证据](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L1300)；[while 外层失败后收口](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3464)；[foreach 外层失败后收口](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3601)。缺两容器整图取消/外部失败分别在停靠前后四种组合。 | `Partial` |
| V24 while 同轮失败/loopExit 清理竞争、故障及恢复 | [while 阻塞与 loopExit](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3313)；[已提交 exit 拒绝旧 Pending](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3370)；[普通 exit 清理恢复](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/loop_exit_tests.rs#L104)；[退出清理失败关闭](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/loop_exit_tests.rs#L264)。缺实际区域 verdict 与同轮致命失败、清理故障及恢复竞争组合。 | `Partial` |
| V25 候选文件变更、checkpoint/完整性与迟到回报的安全结算 | [中断后候选文件/checkpoint 与实际恢复](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L95)；[while 非空候选证据](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3313)；[外层失败保全候选](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L3464)；[迟到取消证据无通知无输出](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/transitions.rs#L347)。缺区域内不完整候选证据不提升完整性，以及 checkpoint 与迟到回报组合。 | `Partial` |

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
| V26 foreach/while 当前位置历史和 previous_failure/handoff 隔离，合法重放关联 | [已成功恢复的失败不再次注入](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_review_tests.rs#L72)；[旧轮失败隔离](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_review_tests.rs#L136)；[普通恢复的明确前任关联、未处理 fallback 注入和已处理失败隔离](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_review_tests.rs#L170)；[旧 foreach 未绑定 owner 安全历史](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/db/src/repository_tests.rs#L1864)；[检查器区分旧 owner](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/state/data/workflow-runs-retry.test.ts#L612)。缺 scoped handoff 隔离及显式重放关联的实际注入 E2E。 | `Partial` |
| V27 人工 keep 重试与后续 resume/debug 共享完整 retry_chain | [人工和技术重试链](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/operations/blocked_retry.rs#L82)；[while 已成功替换的旧链参与回滚计划](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L233)；[退役根级候选回滚归属](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L178)。缺区域 keep 实际文件保持与 resume/debug 两入口同链联合验证。 | `Partial` |
| V28 历史阻塞候选及兄弟/其他运行重叠文件安全拒绝和合法回滚 | [容器成功重试链与独立运行归属](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L233)；[真实 Git 重叠拒绝及不重叠回滚](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L369)；[独立兄弟成功文件保全](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L1401)；[共享工作区其他运行文件保全](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/retry_rollback_tests.rs#L1458)。缺 foreach 退役候选的实际回滚、debug 提交守卫直接组合。 | `Partial` |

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
| V30 运行聚合/通知去重、隐私、终态及读投影 | [运行聚合等待](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/features/workflow-run/loop-round-state.test.ts#L120)；[仅有效 Pending 投影](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/workflow-runtime/src/run-projection.test.ts#L51)；[通知去重、隐私及定位](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L528)；[取消后失效广播](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/transitions.rs#L347)；[提交后通知](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/backend/src/workflow/run/transitions.rs#L484)。缺读投影不触发模型或文件扫描的独立负向验证，及现版 attempt 单独去重验证。 | `Partial` |
| V31 根级和未启用 failureBlock 的全量回归 | [根级原位置重试](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L41)；[根级 missing 恢复和 force](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L112)；[根级能力 opt-in](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L370)；[已批准 head `e912ba6e` 的全量 CI（attempt 2）](https://github.com/ora-space/desktop/actions/runs/50976616350)（Linux/Windows Rust、E2E、Tauri；前端偶发失败重跑后通过，ci-ok 成功）。已合并提交 `05e764ff` 与已批准 head 的 27 个引用源码文件完全一致；该次 CI 对应已批准 head；合并提交自身的 main CI 独立运行。 | `Covered` |
| V33 任务阻塞通知绑定原 nodeRunId，迟到/失效及旧通知定位到对应只读历史或运行概览 | [通知原尝试定位](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L488)；[原尝试退役回退概览](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L509)；[终态退役后回退结果](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L534)；[活跃运行退役后回退概览](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L538)；[原 nodeRunId 与旧载荷兼容](https://github.com/ora-space/desktop/blob/05e764ff64db45c634b1a162e94349049f561ae0/crates/contracts/src/app_event.rs#L321)。缺旧循环通知无 nodeRunId 的独立端到端导航验证。 | `Partial` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D1、D4–D6、不变量 5、8。
