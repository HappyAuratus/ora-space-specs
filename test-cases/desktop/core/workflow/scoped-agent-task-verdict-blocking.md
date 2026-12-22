# 循环内自动 Agent 任务判定阻塞核心用例

本文件是[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md)的核心验证义务。ADR 为 `approved`。现有根级判定、普通作用域重试、局部调试及容器测试是复用基础；新增组合义务尚待产品直接验证，证据状态如表所示。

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
| V01 真实编辑器、codec/transfer、发布/启动与 mock 的合法形状一致 | 尚无直接行为证据 | `Missing` |
| V02 旧配置、新版本门禁、旧客户端显式拒绝和根级 v5/v7 回归 | 尚无直接行为证据 | `Missing` |
| V32 旧版二进制打开已停靠区域运行失败关闭，候选证据保全；升级后按既有失败恢复契约处理 | 尚无直接行为证据 | `Missing` |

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
| V03 foreach/while 使用同一宿主协议和候选快照验证 verdict 通过、失败和缺失；非法回报及重试后用旧尝试 token 的迟到回报均被拒绝，当前判定保持原值 | 尚无直接行为证据 | `Missing` |
| V04 语义失败与技术失败/输出契约/failBranch 分流且候选隔离 | 尚无直接行为证据 | `Missing` |
| V05 不依赖该节点的活动分支按既有调度策略推进 | 尚无直接行为证据 | `Missing` |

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
| V06 foreach/while 直接和附提示重试，保留当前未结算位置及新 token | 尚无直接行为证据 | `Missing` |
| V07 再次阻塞与随后技术自动重试保留链、预算与提示 | 尚无直接行为证据 | `Missing` |
| V08 合法 force、输出契约不合法拒绝及完整审计 | 尚无直接行为证据 | `Missing` |
| V09 重试/force 并发、旧点击、失效 owner/scope/归档与调试栅栏拒绝 | 尚无直接行为证据 | `Missing` |
| V10 提交后派发失败收口，不滞留无执行者 Running | 尚无直接行为证据 | `Missing` |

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
| V11 fail/continue 下阻塞不结算、前缀和同项已完成成员保留 | 尚无直接行为证据 | `Missing` |
| V12 释放后当前项恰好一次收集、后续项推进及旧值隔离 | 尚无直接行为证据 | `Missing` |
| V13 同项未处理失败前后两种顺序、取消停靠保全证据、普通 Running 排空后 fail/continue；无收集目标与越界已开始项按原策略结算 | 尚无直接行为证据 | `Missing` |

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
| V14 while 保留已完成轮与活动 scope，重试/force 后正常反馈推进 | 尚无直接行为证据 | `Missing` |
| V15 最后一轮等待不触发上限，重复回报仅一次结算及导出 | 尚无直接行为证据 | `Missing` |
| V16 loopExit 与等待并存时撤销阻塞、冻结合法输出并完成清理 | 尚无直接行为证据 | `Missing` |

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
| V17 foreach 停靠跨重启/重复重启，保留项及账本并可重试；根级自动阻塞或交互等待时独立已就绪分支继续且旧尝试不重发 | 尚无直接行为证据 | `Missing` |
| V18 while 停靠跨重启/重复重启，保留活动 scope、按既有调度推进无依赖就绪节点并可重试 | 尚无直接行为证据 | `Missing` |
| V19 foreach 同项普通中断 + 阻塞原子取消并保全候选，无需人工释放，fail/continue 恰好一次收口 | 尚无直接行为证据 | `Missing` |
| V20 while/外层真实 Running 中断失败并保全阻塞证据，原 resume 语义 | 尚无直接行为证据 | `Missing` |
| V21 与脚本退避、debug fence/重放、pending loopExit 共存的恢复 | 尚无直接行为证据 | `Missing` |
| V22 损坏或不属于活动位置的 Pending 收口、崩溃点前后幂等 | 尚无直接行为证据 | `Missing` |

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
| V23 整图取消/外部分支失败在停靠前后两顺序均正确 | 尚无直接行为证据 | `Missing` |
| V24 while 同轮失败/loopExit 清理竞争、故障及恢复 | 尚无直接行为证据 | `Missing` |
| V25 候选文件变更、checkpoint/完整性与迟到回报的安全结算 | 尚无直接行为证据 | `Missing` |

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

历史及失败注入归属当前执行位置，跨代次只经明确重放关系；实际链保留最早 checkpoint 与文件差异，人工重试不回滚，破坏性回滚按共同准入/保真/归属检查所有受影响候选，含软删阻塞尝试；归属不足拒绝写文件。

### 禁止结果

注入前一项/轮的失败或交接、历史成功掩盖当前轮失败、擦除独立成功节点或其他 run 的修改。


### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V26 foreach/while 当前位置历史和 previous_failure/handoff 隔离，合法重放关联 | 尚无直接行为证据 | `Missing` |
| V27 人工 keep 重试与后续 resume/debug 共享完整 retry_chain | 尚无直接行为证据 | `Missing` |
| V28 历史阻塞候选及兄弟/其他运行重叠文件安全拒绝和合法回滚 | 尚无直接行为证据 | `Missing` |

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
| V29 真实 Desktop 编辑—运行—等待—项/轮导航—重试/放行 | 尚无直接行为证据 | `Missing` |
| V30 运行聚合/通知去重、隐私、终态及读投影 | 尚无直接行为证据 | `Missing` |
| V31 根级和未启用 failureBlock 的全量回归 | 尚无直接行为证据 | `Missing` |
| V33 任务阻塞通知绑定原 nodeRunId，迟到/失效及旧通知定位到对应只读历史或运行概览 | 尚无直接行为证据 | `Missing` |

### 决策依据

[循环内自动 Agent 任务判定阻塞决策](../../../../decisions/desktop/core/workflow/20261222-scoped-agent-task-verdict-blocking.md) D1、D4–D6、不变量 5、8。
