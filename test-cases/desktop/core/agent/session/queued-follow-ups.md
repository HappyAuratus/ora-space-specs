# 普通会话排队核心用例

依据[按会话串行排队决策](../../../../../decisions/desktop/core/agent/session/20261231-queued-follow-ups.md)。
自动化证据固定到 [Desktop 实现](https://github.com/ora-space/desktop/pull/1259) 合并版本，人工验证与自动化缺口单独说明。

## First Send Preserves Both Inputs

**风险**：首发失败覆盖新稿，或不完整的引用被作为普通文本发送。

**前置状态与触发**：发送 A，在建立会话期间输入 B，分别触发成功、失败、停止和离开。会话建立后保留新稿，分别让 A 在接收确认前遇到明确拒绝或断线，以及在接收后失败。
尝试中文选词、换行、连续回车、混合附件、超限和写入失败。

**必须成立**：首发挂到会话后才允许排队。草稿移交一次，保留 B。停止、离开或建立失败时可另存首发。项目聊天建好会话后，若 A 报错时尚未收到接收确认且已有新稿，A 连同原始文档另存为独立草稿，新稿留在原会话。无项目聊天明确拒绝 A 且已有新稿时，发送新稿成功后原稿和文档仍在独立草稿中。首发投递未知时只核对，不自动补发。只在入队落盘成功后清空已提交的快照，写入期间的新输入保留。

**禁止结果**：吞掉候选词、拆发附件、重复提交、覆盖新稿或恢复到其他会话。

| 验证义务（D1、D3） | 状态 | 证据与缺口 |
|---|---|---|
| 交接成功和失败分支均保留两份输入 | Partial | [草稿移交后由用户提交一次，投递后保留更新的草稿](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L1583)、[两份纯文档草稿分开恢复](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2374)、[会话建立后首发在接收确认前遇到拒绝或断线](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L1930)。缺建立期间停止与建立失败的竞态测试，以及接收后报错时两份输入各自去向的断言。 |
| 无项目聊天首发与目录恢复 | Partial | [首发拒绝后发送新稿、未知时暂停和恢复目录后确认新目标](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L1093)、[首发模型核对](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L673)。缺真实目录替换后的重启回归。 |
| 输入法、复杂内容、条数和总预算、存储失败 | Partial | [输入法和拒绝保留](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/app-shell/src/features/chat/chat-view.test.tsx#L1783)、[引用和单条超限](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L113)、[写入失败](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L175)。每会话 20 条及中英文合计 1 MiB 边界仅有人工验证，未入库。缺限额与混合附件组合的自动化回归。 |

## Only Clean Turns Advance The Original Queue

**风险**：中止后误执行或投给错误目标。

**前置状态与触发**：两个会话各有活动轮和两条待发消息。切走、编辑并返回，修改目标，分别产生正常结束、
拒绝、截断、取消、超时、进程退出和无终态断流。让停止与正常结束竞态，到达权限等待时尝试排队。

**必须成立**：只有 D2 所有条件同时成立才按原顺序发送一条。暂停时回车追加队尾，编辑稿保留至保存或取消。
接续被拒时保留上一轮提醒，已接受后不重复提醒。

**禁止结果**：跟随流推进、停止后接续、错投新版本、绕过待处理权限、跨会话串发或静默插队。

| 验证义务（D1、D2） | 状态 | 证据与缺口 |
|---|---|---|
| 逐适配器验证中止或失败不报告正常结束 | Partial | [正式版本范围](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/crates/agent-runtime/src/connection/startup.rs#L238)。人工验证（未入库）覆盖 Codex 2.18.0、Claude 0.89.0、0.113.0、0.120.1 的正常、失败和取消。Codex 2.1.1 误报正常，已排除。缺后续版本自动化实测。 |
| 未决授权、结构化提问或引导回执期间仅入队，不能投递 | Missing | 缺少保持授权、提问和引导未决再解除的队列专项断言。 |
| 待切换 Agent 和待附着模型先确认后生效 | Partial | [切换失败保留](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L275)、[恢复原模型](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L304)、[未确认模型禁止出站](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/crates/agent-runtime/src/prompt_policy_tests.rs#L1980)、[切页后旧模型意图结算](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/app-shell/src/features/chat/model-selector.test.tsx#L343)、[重叠选择成功、失败及断连的两种回执顺序](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/app-shell/src/features/chat/model-selector.test.tsx#L525)、[清理旧意图时保留在途选择](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/app-shell/src/features/chat/model-selector.test.tsx#L565)。缺覆盖切换成功到实际出站的整链路断言。 |
| 双会话隔离、停止竞态、暂停顺序和目标确认 | Partial | [隔离与顺序](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L68)、[停止竞态](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L113)、[暂停与确认](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L227)。缺两会话同时流式回复期间来回切换的集成测试。 |
| 通知等待下一轮接收结果 | Partial | [接续接受、拒绝和不支持](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L242)。缺真实系统通知与焦点变化的联测。 |

## Interrupted Delivery Requires Reconciliation

**风险**：重复执行带副作用的任务，或删除失败后待发文字丢失。

**前置状态与触发**：从队首认领，分别在投递中写入失败、请求刚发出、明确忙拒绝、接收后静默超时和成功后重启。
连续点击继续，尝试取消、失败和成功删除多版本入口、任务及项目。

**必须成立**：投递中写入失败不发请求。明确未接收回队首，其他不明结果单列核对。重启全部暂停。
删除前统计全部受影响会话，成功后仅清理对应队列。

**禁止结果**：接收不明时自动重发、运行时自行重试已接受项、恢复后自动执行、取消删除却丢队列。

| 验证义务（D2、D3） | 状态 | 证据与缺口 |
|---|---|---|
| 写入顺序、忙拒绝、崩溃窗口和手动核对 | Partial | [崩溃恢复](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L137)、[入队写入失败](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L175)、[忙拒绝后保留队首并暂停](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L186)、[认领写入失败时零出站](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L206)。缺真实进程崩溃的端到端测试。 |
| 已接受或状态不明时宿主不重复发送 | Partial | [静默超时只发送一次](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/crates/agent-runtime/src/prompt_policy_tests.rs#L2003)、[加载后接受再报错不重建重发](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/crates/agent-runtime/src/restored_sessions/rebuilt_binding_tests.rs#L1270)、[接受后报错转待核对](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/chat/tests/follow-ups.test.ts#L186)。缺已投递队首无终态断流后不重发的独立断言。 |
| 版本组与级联删除计数和清理边界 | Partial | [项目删除合计两条并保留第三个会话](https://github.com/ora-space/desktop/blob/6beefb63ea74cca50a63a763aae25a4ef4033210/packages/app-shell/src/features/workspace/workspace-dialogs.test.tsx#L540)。尚缺取消、失败和多版本组的专项回归测试。 |
