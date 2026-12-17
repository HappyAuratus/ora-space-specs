# Desktop 工作流按执行位置调试

决策依据为[按选中的执行继续](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md)。每节标出适用条款。跨包验证从同一运行页选择、预览、确认，再重开详情。用持久事实判断哪些结果有效，用记录输入和调用 ID 的可控 Agent 核对真实派发次数。表中 `Covered` 表示有直接证据，`Partial` 表示已有证据仅覆盖部分义务，`Missing` 表示尚未登记直接证据。

## Editing the third item must preserve the ordered prefix

### 风险

将 UI 的第 3 项错认成索引 3，或仅按成员定义匹配，会重复执行有效前缀。

### 前置状态与触发

冻结 [a,b,c,d,e]；前两项已结算，旧 Agent 在第三项 c 挂起。选中该尝试，让成员给项值加 new-。

### 必须成立

旧、新尝试均读到 c；同一容器执行从 index=2 起沿用新配置，汇总按原序各一项。

### 禁止结果

前两项重复调用，或晚到的旧 c 覆盖新项账。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 预览定位 it1/index=2/f3；预览前后调用记录、账本一致。确认后旧、新尝试各收到 c，五项累计调用 [1,1,2,1,1]。 | [Windows 运行页实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7232830857)固定第三项输入，核对索引和五项调用计数；尚缺预览前后账本不变的独立断言。 | Partial |
| 释放旧尝试的迟到回报，重开详情。有效 output 为 [a,b,new-c,new-d,new-e]；entries 按原序共五条、失败数 0，旧尝试仍可回看。 | [Windows 运行页实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7232830857)核对五条有序有效记录；晚到回调由独立 Agent 用例验证，尚缺同一 foreach 运行的组合证据。 | Partial |
| 全部五项成功后再回选第 3 项，累计调用 [1,1,2,2,2]。第 3–5 项的旧账与旧汇总退出当前投影。用重复项值复测，索引仍能区分两项。 | [运行页验收](https://github.com/ora-space/circus/issues/1531#issuecomment-7232240782)覆盖从历史第 3 项续跑及持久历史；尚缺重复项值变体。 | Partial |
| 先在第 4 项修改提示词，再回到第 2 项改同一字段。以第 2 项的新值执行第 2–5 项，旧第 4 项覆盖仍只在历史中可查。 | — | Missing |
| 独立修改两个字段：先于第 4 项改模型，再回第 2 项改提示词。检查实际派发的配置：第 1 项保留原值，第 2–3 项用新提示词和原模型，第 4–5 项同时用新提示词和新模型。 | — | Missing |

### 决策依据

[按选中的执行继续，D1、D3、D5](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md)

## Rerouting a condition must withdraw the old branch from the join

### 风险

A 的旧变量残留会让优先读 A 的汇合忽略 B 的新输出。

### 前置状态与触发

Start.flag=true，A 为原 IF、B 为 ELSE，J 依序读取 A、B。旧 J 已读 a，独立 S 已完成。将 c1 的比较值改为 false。

### 必须成立

新选路与变量一同生效。J 读取 b，旧 A 可回看。

### 禁止结果

沿用旧 J、从当前变量池读到 a，或重新派发独立 S。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 预览保留 Start、S，列出旧分支、A、J 的失效范围。确认后当前 A 未赋值，J 只收到 b，旧 a 仍可查历史。Start/S/A/B 累计各一次，Condition/J 各两次。 | [Windows 运行页实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7232830857)核对 Start、独立分支及两条分支各调用一次，汇合由 A_ONLY 更新为 B_ONLY；未完整登记预览失效清单和旧输入回查。 | Partial |
| 改为旧 J 的消费者仍在执行时确认。先停稳旧消费者，新尝试仅接收 b；独立 S 若仍在途，只提交原尝试一次。 | — | Missing |

### 决策依据

[按选中的执行继续，D2、D3、D5](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md)

## Resuming a while member must use the selected round

### 风险

错用前后轮输入会改变反馈与退出时机。

### 前置状态与触发

第 1–3 轮分别读取 S0、S1、S2。挂起第 3 轮旧尝试，修改提示词，再分别触发条件退出、继续循环、显式 LoopExit。

### 必须成立

第 3 轮从本轮已提交的入口恢复，后续只按新反馈和退出结果推进。

### 禁止结果

借用旧第 4 轮、使用旧反馈，或在显式 LoopExit 后启动下一轮。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 新尝试定位到 round=3，亦收到 S2；前两轮与本轮有效前置保留。三轮累计调用 [1,1,2]，外层只读 DONE，第 4 轮零派发。 | [Windows 运行页实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7232830857)核对 S0、S1、S2、S2 四次调用以及 DONE，且没有第 4 轮。 | Covered |
| 若旧执行已完成到第 4 轮，从第 3 轮改为提前退出后，旧第 4 轮、旧导出和旧下游仍可审计，均退出当前计算。 | — | Missing |
| 令第 3 轮新结果为 NEXT，退出条件不成立。新第 4 轮恰好一次读 NEXT，不能复用旧第 4 轮的输入。 | — | Missing |
| 令修改后的成员走到显式 LoopExit。按原退出协议停稳轮内兄弟并发布本轮导出，零次求值下一轮反馈、零次启动第 4 轮。 | — | Missing |

### 决策依据

[按选中的执行继续，D1、D4](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md)

## Changing a container must rebuild it from its entry

### 风险

旧成员覆盖按原执行及位置生效；映射到新输入会污染新容器。

### 前置状态与触发

在 it1 第 3 项改成员，再选 it1 将源改为 [e,c]。另从顶层上游调试触发容器重建；用 Loop 对照入口初值。

### 必须成立

新容器从入口取值，预览所示成员配置与实际派发一致，旧执行可回看。

### 禁止结果

用旧账凑新汇总，将旧成员覆盖带入直接或上游触发的重建。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 第二次确认前，预览列出要重建的旧账与导出，显示新容器成员的有效提示词为原样返回 item。确认后两个新调用分别收到 e、c，输出 [e,c]。历史完整保留 it1 的成员覆盖、五项账本及旧导出。 | [运行页验收](https://github.com/ora-space/circus/issues/1531#issuecomment-7232240782)覆盖 Iteration 容器更换来源、有效汇总和重开；尚缺第二次预览成员配置与旧账的组合断言。 | Partial |
| 只改收集选择器或错误策略也从第 1 项重建；容器外已提交的上游和独立工作均只执行一次，下游只消费新汇总。 | — | Missing |
| 选择 Loop 把上限 5 改为 2，退出条件持续为假。用初值开启新第 1 轮并按原上限策略终止，无第 3 轮；只改反馈或退出条件时，同样从入口建立新轮池和导出。 | [运行页验收](https://github.com/ora-space/circus/issues/1531#issuecomment-7232240782)覆盖 Loop 容器从入口重建；其他反馈或退出条件变体未逐项登记。 | Partial |
| 修改顶层生产者，使其下游容器必须重建。核对新容器身份、入口预览及实际成员配置，旧容器的成员覆盖只在原执行历史里。 | — | Missing |

### 决策依据

[按选中的执行继续，D1、D3、D4](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md)

## A ready unstarted node must enter normal scheduling

### 风险

给未派发目标伪造执行 ID，或绕过依赖，会导致重复派发。

### 前置状态与触发

Running 的 P 中 Start 已提交 hello。“已就绪、尚无行”是瞬时状态。测试在 Start 的提交完成后、调度器首次认领 X 前设置可释放的屏障；在屏障处打开表单，使用 D1 的 pendingTarget；另准备已登记执行行的退避重试。

### 必须成立

逻辑位置在首次正常派发时才绑定真实尝试；已有退避行用 nodeRunId。

### 禁止结果

预览时写节点行、无前置就派发，或把已有退避行当作空位置。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 表单提交 rootP/rootP/X；预览不创建执行行。确认后释放屏障，由普通就绪门首次派发，恰好一个真实尝试绑定新修订并收到 hello。 | [Desktop main 实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7270727897)核对逻辑位置、零预览执行行、确认后的唯一实际尝试和 hello 输入。 | Covered |
| 分别缺少 Start 的输入、缺少可唯一识别成员的作用域。前者报告缺少的前置值，后者指出缺少的位置字段。两者均无可确认凭据、无派发。 | — | Missing |
| 在抢先派发变体，预览后先释放屏障并等 X 建行，再确认返回 stale_preview，原尝试继续，额外修订和调用均为零。未启动的 Pending 运行使用原编辑/启动入口。 | [Desktop main 实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7270727897)证实过期拒绝、无修订和额外派发；未同时验证 Pending 运行入口。 | Partial |
| 退避已登记的重试按有效 nodeRunId 预览，不能再用 pendingTarget 重复认领。逻辑位置首次正常派发后，从历史的原操作和位置可查到同一实际 nodeRunId。 | [Desktop main 实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7270727897)证实首次派发回执关联实际尝试；退避行选点未在该实机路径验证。 | Partial |

### 决策依据

[按选中的执行继续，D1、D2、D5、D6](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md)

## Debug history must survive a database downgrade round trip

### 风险

旧版跨过 `0026` 会移除调试数据。若仍有无法证明已停稳的尝试，放行会解除保护共享工作区的栅栏。重升时混用两个阶段的配置，会改变历史输入的解释或使有效尝试无法再预览。

### 前置状态与触发

用达到 `0030` 的文件库记录调试修订、回执和输入，向 `0025` 降级后重升。分别覆盖降级拒绝、可证明安全的停稳清单、中间版本留下新记录或受理待续办确认，以及 `0025` 切换发布快照。

### 必须成立

降级按已保存的停稳证据放行。重升后能查询两个阶段的历史，后续派发使用正确的生效配置，仍有效的尝试可重新预览。

### 禁止结果

证据不足时丢失栅栏，旧预览重新获得确认资格，跨界中断的调试操作重新派发，或未生效的确认覆盖有效配置。

### 验证义务与证据

证据使用真实文件库、生产迁移目录及恢复入口。停稳路径以持久证据验收，未启动外部 Agent。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 空清单与未派发的持久化退避可放行。证据不足时拒绝跨界，原操作、栅栏和输入可读。新版处理并释放后旧版可重试。 | [无待停稳尝试的往返](https://github.com/ora-space/desktop/blob/e2b48fff37286ccfa5444a9848dfdcd21781938a/crates/db/src/workflow_debug/archive_tests.rs#L46)和[退避、拒绝及重试](https://github.com/ora-space/desktop/blob/e2b48fff37286ccfa5444a9848dfdcd21781938a/crates/db/src/workflow_debug/archive_tests.rs#L391)。 | Covered |
| 降级在 `0026` 被拒后，新版重开时保留仍有效的终态调试续派范围和原结算依据。 | [拒绝后的终态续派验证](https://github.com/ora-space/desktop/blob/e2b48fff37286ccfa5444a9848dfdcd21781938a/crates/db/src/workflow_debug/archive_recovery_tests.rs#L254)。 | Covered |
| 两次往返后，回执、尝试配置和记录输入仍可读，旧预览及跨界中断操作失效。中间版本重建调试数据后，须经 `0030` 才能再次跨界。复用请求 ID 或内容 ID 时，两代记录及其输入仍可区分。 | [重复往返](https://github.com/ora-space/desktop/blob/e2b48fff37286ccfa5444a9848dfdcd21781938a/crates/db/src/workflow_debug/archive_tests.rs#L46)和[中间版本写入](https://github.com/ora-space/desktop/blob/e2b48fff37286ccfa5444a9848dfdcd21781938a/crates/db/src/workflow_debug/archive_tests.rs#L242)。 | Covered |
| 中间版本生效的修订决定其后续配置。`0025` 即使切回原快照且无归档修订，也建立新基线，旧尝试可查历史。 | [中间版本生效修订](https://github.com/ora-space/desktop/blob/e2b48fff37286ccfa5444a9848dfdcd21781938a/crates/db/src/workflow_debug/archive_tests.rs#L242)和[无归档修订的快照往返](https://github.com/ora-space/desktop/blob/e2b48fff37286ccfa5444a9848dfdcd21781938a/crates/db/src/workflow_debug/archive_recovery_tests.rs#L407)。 | Covered |
| 中间版本已受理的首次确认按原预览续办。Foreach 成功续办时保留前缀的预览资格和独立重试输入。停稳失败、取消或投影拒绝时保留归档配置。 | [生产 Foreach 投影](https://github.com/ora-space/desktop/blob/e2b48fff37286ccfa5444a9848dfdcd21781938a/crates/backend/src/workflow/run/debug_tests/foreach/archive.rs#L58)、[前缀和输入来源](https://github.com/ora-space/desktop/blob/e2b48fff37286ccfa5444a9848dfdcd21781938a/crates/backend/src/workflow/run/debug_tests/foreach/archive.rs#L183)及[未生效的续办](https://github.com/ora-space/desktop/blob/e2b48fff37286ccfa5444a9848dfdcd21781938a/crates/db/src/workflow_debug/archive_recovery_tests.rs#L150)。 | Covered |

### 决策依据

[按选中的执行继续，D1、D5、D6、D7](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md)

## A top level edit must be private to its run and preserve history

### 风险

运行内调试可能误开整个终态运行、污染其他运行或将旧补丁带入新快照。

### 前置状态与触发

两个 run 绑定同一快照。在其中一个根 Agent X 上先改模型，再改提示词。在 Failed、Cancelled 和 Succeeded 的运行里复测；另从普通恢复入口切换兼容快照。

### 必须成立

修订和生效范围可追溯。终态 run 仅在用户确认的调度边界内执行，最终状态由全部当前事实决定。

### 禁止结果

范围外已取消的行复活、独立未派发位置被启动、只按局部成功就宣告全 run 成功，或切换后重放旧补丁。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| X 的三次尝试分别显示原配置、新模型、新模型加新提示词；父修订依次为 0、1。上游和独立分支只执行一次，下游读取最新 X。 | — | Missing |
| 按请求键重查能找回各操作；失效尝试可查实际配置及替代关系。另一 run 和发布快照保有原配置。取消编辑时修订、调用数均不增加。 | — | Missing |
| 分别从 Running（含 AwaitingInput）、Failed、Cancelled、Succeeded 选择证据齐备的目标，均可预览确认；已终结 run 在同一 ID 下继续。 | — | Missing |
| 分别设置范围外 Failed、Cancelled 的终态行；确认及范围内结算后再次查行，其状态和尝试 ID 均保留。 | — | Missing |
| 范围外放置一个从未派发且依赖已齐的独立节点。终态 run 调试全过程该节点调用数为零，也没有创建执行行。 | — | Missing |
| 从 Failed 和 Cancelled 分别调试，记下原原因。若仍有必需位置无有效成功结果，即使选中范围全部成功，最终状态与原因均等于调试前；所有必需位置均有效成功的对照组才结算为 Succeeded。 | `desktop/crates/backend/src/workflow/run/debug_tests/lifecycle.rs` 中的 `self_failed_stop_then_terminal_edit_uses_fresh_baseline` 直接断言局部成功后恢复原 Failed 状态和错误，未覆盖原 Cancelled 状态。 | Partial |
| 从终态发起调试，令确认范围内的新失败最终传播到 run。核对 run 以新错误进入 Failed，调试前的终态及原因仍可从操作历史查询。 | — | Missing |
| 令根级节点失败后，在途独立兄弟成功，其就绪后继从未建行。修复目标范围后已无有效失败或取消的执行行。核对范围外后继仍为零行、零派发，最终 run 仍为 Failed，原错误可读。 | — | Missing |
| 先使顶层 X 的新提示词生效，令该 X 的某次尝试失败后走普通失败恢复。恢复沿用当前有效修订及其提示词，仍按原选点和工作区策略派发。 | — | Missing |
| 同一 run 同时有顶层模型修订和旧容器第 3 项起的成员覆盖。整次运行重启后根 ID 更新，顶层仍用新模型，新容器各项按入口成员配置执行。旧根的覆盖及尝试可从历史查询。 | — | Missing |
| 快照切换前展示“运行内修改将不再生效”。成功切换产生以新快照为基线的新修订，实际配置取新快照、旧补丁可查历史、旧预览过期。切换不兼容快照时原基线和修订均保持。 | — | Missing |

### 决策依据

[按选中的执行继续，D1、D2、D6](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md)

## Confirmation must fence retries and survive restart

### 风险

确认、取消、启动清理或迟到回报争用同一次执行，可能多派发或将旧轮记入当前账本。

### 前置状态与触发

挂起一个旧 Agent 和延迟重试，另留独立在途兄弟及它写入的文件。分别交错预览、自行结束、确认、整 run 取消和进程重启。

### 必须成立

认领先验证读集并封住受影响范围。旧请求可重查；停稳失败可解释；重启按持久操作和最新取消事实恢复。

### 禁止结果

启动清理越过栅栏写失败账、释放栅栏后按旧配置自发重派，或以晚到停稳回报复活已取消的 run。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 目标输入、未赋值状态或受影响尝试集合变化时，旧预览返回 stale_preview，零停止、零修订。仅独立兄弟推进且读集相同，原预览可确认。 | — | Missing |
| 同键同凭据双击只受理一次，同键异凭据报冲突；并发确认最多一个生效。客户端断连或漏收通知后读回同一操作与阶段。 | [运行页验收](https://github.com/ora-space/circus/issues/1531#issuecomment-7232240782)记录重复提交只派发一次；[合并后组件复测](https://github.com/ora-space/circus/issues/1453#issuecomment-7266177287)覆盖丢失回执后按原键重查。尚缺异凭据与并发场景的完整组合证据。 | Partial |
| 无法证明在途外部写入已隔离时，记录 stop_failed、具体尝试和实际停止结果，受影响范围零新修订、零新派发。兄弟仍可提交。解除阻塞后新凭据与新键才能再试。 | [Desktop main 实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7270727897)核对失败回执、未停稳尝试和独立分支提交；尚缺解除后重新确认的组合证据。 | Partial |
| 在停稳中及生效后尚未派发时分别重启 Desktop 进程。持久操作最多生效一次；显式释放旧回报、重试或人工确认，记录其到达，新变量和下游调用数均不受影响。 | [Desktop main 实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7270727897)与[合并后真实进程重启](https://github.com/ora-space/circus/issues/1453#issuecomment-7272342213)覆盖两个实际进程重启时点；[Windows 运行页实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7232830857)单独验证晚到旧 Agent。尚未在同一次重启中组合旧回报、重试和人工确认。 | Partial |
| 确认前能看到文件保留和外部动作可能重复的提示；重开后仍可读兄弟已写入的文件。 | — | Missing |
| 仍有 stopping 或栅栏未释放的 stop_failed 时，以另一请求键确认返回 debug_operation_active；原键同凭据仍返回原操作。待停稳尝试在预览后自行结束，即使尝试 ID 相同也报 stale_preview，零停止、零新修订。 | — | Missing |
| 对 stopping 和未释放的 stop_failed 分别调用普通失败恢复、整次运行重启和兼容快照切换。均返回 debug_operation_active；零派发，根、绑定快照和有效修订均保持。栅栏释放后回到各入口自身的状态门禁。 | — | Missing |
| stop_failed 返回原因与未停稳尝试 ID。解除阻塞时已停止工作按真实结果留在旧修订的 Cancelled/Failed，自动重派次数为零；适用的普通失败恢复或新预览仍可用。 | — | Missing |
| 在栅栏内旧 foreach/while 尝试中断时启动，普通清理零次写当前账本或结算该轮，run 不因该旧尝试转为 interrupted_by_restart。核验失败时操作返回 stop_failed。applied 后尚未认领的位置在可调度的 run 中自动续派一次。 | — | Missing |
| 另在 applied 后新修订的 while 尝试已认领、刚开始执行时中断进程。普通启动清理按 while D6 结算 interrupted_by_restart；调试协调器零次重复派发。与尚未认领的变体分别核对尝试 ID 和实际调用数。 | — | Missing |
| 受理后、生效前或生效后尚未派发时中断进程，同时栅栏外有独立工作在途：启动先清理栅栏外工作，run 以 interrupted_by_restart 失败；已生效操作重开、尚未派发的轮/项不被结算为失败。修订及其对作废结果的撤回在普通失败恢复（或使 run 重新执行的调试确认）的派发之前执行：所选轮/项按新修订重跑，任何派发都读不到已退役尝试的输出。没有在途工作时，修订生效并续派，原 Succeeded 的 run 不被改写为 Failed。 | — | Missing |
| 对原来 Running 的 run，分别在 stopping、未释放的 stop_failed 期间取消。先提交取消时 run 为 Cancelled，stopping 回执变为 stop_failed、reason=run_cancelled；原已失败的回执保留首次失败原因。刷新或重启后额外派发数为零。 | — | Missing |
| 从带原错误 E 的 Failed run 调试，在停稳屏障处读取 run 和操作，重启 Desktop 进程：run 仍为 Failed/E，操作仍可被续办。在生效前取消只放弃本次调试，回执 stop_failed/run_cancelled，run 仍为 Failed/E；放行迟到的停稳结果，零新修订、零派发。从原 Cancelled 或 Succeeded 运行放弃调试时，也保持对应终态和原记录。 | — | Missing |
| 从相同 Failed/E 初态放行停稳，核对一个事务的提交前后：Failed/stopping/旧修订 → Running/applied/新修订。提交后再取消整 run，结果为 Cancelled，生效修订可查且剩余位置零派发。 | — | Missing |
| 新交互尝试已停靠后再交旧页面的普通或强制完成。尝试凭据陈旧或旧请求无法证明归属时拒绝，后继零派发。 | — | Missing |
| 分别在普通运行和调试运行提交人工完成请求。新客户端用页面所见 nodeRunId 匹配当前尝试后再验原有回合门禁；旧客户端省略该字段仅在可唯一证明归属时通过，旧标识、归属有歧义或证据不足时均拒绝。 | — | Missing |

### 决策依据

[按选中的执行继续，D5、D6](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md)

## Missing provenance and invalid patches must block precise resume

### 风险

把最后一次池值当作历史输入，或向缺失字段写 replace，会让预览承诺不可重放的计算。

### 前置状态与触发

存量 run 仅保留最后一项池值。用完整历史另测越界变量、无效模型、嵌套数组源及不属于此 run 的目标。

### 必须成立

错误能定位到缺失证据、选择位置或字段。只有可证明的新入口才允许独立预览。

### 禁止结果

伪造历史输入、把缺失叶子当作 replace 新建，或自动扩大执行范围。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 分别返回具体缺失事实或字段路径，无可确认凭据、无修订、无派发。缺少关联的历史行返回未知修订和未知配置，不能以当前快照倒填。 | — | Missing |
| 若另有容器入口证据，须选入口、重新预览全部影响并确认后才重算。入口也缺证据时给出原因。 | — | Missing |
| 普通失败恢复继续按原容器粒度及其原有工作区选项执行，运行内调试保留现场文件。分别从两个入口观察状态与结果。 | [Desktop main 实测](https://github.com/ora-space/circus/issues/1453#issuecomment-7270727897)验证普通失败恢复的页面入口、原快照和输出；尚缺容器及工作区选项的实机组合。 | Partial |
| 分别选已删除的 run、父工作流已软删的归档 run、整次重启前根下的历史尝试、已有未释放栅栏的 run。四者均无可提交凭据；父工作流已软删的归档 run 返回 `workflow_run_workflow_deleted`（见 [workflow-delete-read-only-run-archive.md](workflow-delete-read-only-run-archive.md)），最后一种返回 `debug_operation_active`。 | — | Missing |
| 按同一规则规范化旧配置。已存在叶子可 replace，规范化后仍缺少的路径返回字段错误；失败后零修订、零派发。 | — | Missing |
| 运行页只列声明为数组的根变量；直接提交嵌套数组路径也返回 iteratorSelector 字段错误。 | — | Missing |
| Loop 的新退出条件引用尚未生成的本轮成员输出时，合法作用域与类型可通过预览，实际求值读新轮结果。 | — | Missing |
| 用允许未赋值的 Condition 比较预览，记录该选择器未赋值；确认前使其获得有效值。旧凭据返回 stale_preview，无停稳、修订或派发。 | — | Missing |

### 决策依据

[按选中的执行继续，D1、D2、D5、D6](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md)
