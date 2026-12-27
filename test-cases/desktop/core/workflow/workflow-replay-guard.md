# 工作流 Agent 自动重放保护

依据[自动重试边界](../../../../decisions/desktop/core/workflow/20261226-workflow-replay-guard.md)。

## Reject ambiguous automatic attempts

依据 D1、D3。在默认旧图、禁用、零预算和显式预算下分别注入启动失败、提交绑定后写出前失败、写入后断连和错误回复，检查真实发送次数与失败分支。

| 验证义务 | 证据 |
| --- | --- |
| 未绑定的可重试启动失败按预算退避，后一次尝试才发送；旧图沿用默认预算，禁用与零预算不派发重试 | Covered。以假 ACP 注入[启动失败](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/e2e/tests/desktop/core/session/tests/workflow_retry.rs#L282)，首轮无会话绑定，第二轮只发送一次。另有[真实退避计时器](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/crates/backend/src/workflow/run/retry_timer_tests.rs#L92)和[预算与开关判断](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/crates/application/src/workflow_run/engine/retry.rs#L596)。[旧图默认预算的本地端到端验证](https://github.com/ora-space/circus/issues/2594#issuecomment-8107654131)覆盖省略重试配置、首次准备失败、等待至少 10 秒后只发送一次。[禁用与零预算的本地端到端对照](https://github.com/ora-space/circus/issues/2594#issuecomment-8108705737)确认首次准备失败后没有等待重试或发送 prompt。 |
| 前序绑定、缺失或归属不符的历史阻止派发；损坏等待保留可核实的原失败与失败边，无法核实则明确失败 | Covered。[截断的绑定历史](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/crates/backend/src/workflow/run/retry_edge_tests.rs#L123)无法获得新预算。[损坏等待回归](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/crates/backend/src/workflow/run/retry_edge_tests.rs#L773-L992)直接检查派发次数、重复唤醒、原始错误链、单次失败边，以及缺失或不相符的前序。 |
| 绑定后在明确写出前失败、写入后断连、静默或输出不符时均不重派 | Covered。[静默写入](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/e2e/tests/desktop/core/session/tests/abnormal_first_turn.rs#L225)以正预算核对单次发送、单次写入、无自动重派。[输出不符](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/e2e/tests/desktop/core/session/tests/workflow_retry.rs#L342)保留结构化输出错误且只发送一次。隔离环境中[Desktop c6171e543 的真实 Codex ACP 实测](https://github.com/ora-space/circus/issues/2551#issuecomment-8088380540)提供写后静默的对照。[写入后断连的本地端到端验证](https://github.com/ora-space/circus/issues/2594#issuecomment-8111098650)在正重试预算下核对一次发送、一次写入和禁止自动重派。[绑定后首次写出失败的本地端到端对照](https://github.com/ora-space/circus/issues/2594#issuecomment-8111994939)在相同正预算下，正常会话仅收到一次 prompt，关闭输入管道的会话仍有绑定、未收到 prompt，工作流直接失败且没有再次创建会话。 |
| 详情保留原始错误、失败尝试与手动恢复入口，绑定后提示操作可能已执行 | Partial。[运行详情组件](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/packages/app-shell/src/features/workflow-run/run-act-inspector-retry.test.tsx#L343-L418)直验防重提示，另验[错误之后展示历史尝试](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/packages/app-shell/src/features/workflow-run/run-act-inspector-retry.test.tsx#L591)。尚缺同一次绑定故障下从实际错误投影进入手动恢复的界面回归。 |
| 人工重试阻塞任务开启新预算但保留回滚链；各轮预算和尝试编号独立 | Partial。[阻塞节点人工重试](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L41)验证新节点尝试、旧失败可查、下游继续。[循环回归](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/crates/backend/src/workflow/run/retry_composite_tests.rs#L669)核对逐轮预算和尝试编号；尚缺在同一次人工重试中同时验证未绑定启动失败使用新预算、旧尝试仍可回滚。 |
| 取消或重启后，已等待的 Agent 重试不会被旧计时器再次派发 | Covered。[真实计时器回归](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/crates/backend/src/workflow/run/retry_timer_tests.rs#L140-L202)在取消和启动清理后越过原截止时间，均无额外派发。 |

## Keep workflow silence and recovery separate

依据 D2。使用可控时钟、假提供方及恢复后的交互会话，分别观察请求日志、权限和工具事件。

| 验证义务 | 证据 |
| --- | --- |
| 默认单窗口 315 秒，静默不重发，首轮和交互追问分别结算 | Covered。[首轮静默写入](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/e2e/tests/desktop/core/session/tests/abnormal_first_turn.rs#L225)核对 310 秒仍运行，越过 315 秒后一次发送即失败。[交互追问](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/e2e/tests/desktop/core/session/tests/abnormal_human_turn.rs#L156)核对只发送一次并异常停靠。[Desktop c6171e543 的隔离实测](https://github.com/ora-space/circus/issues/2551#issuecomment-8088380540)记录工具帧被丢弃时，实际静默 315.046 秒才取消。[交互追问默认窗口的本地端到端验证](https://github.com/ora-space/circus/issues/2594#issuecomment-8112010580)在 314 秒时未取消，推进至 316 秒后仅一次发送、一次取消，原会话以 `prompt_timed_out` 异常停靠且无法直接完成。 |
| 运行中工具暂停静默计时；wait 以连续 30 分钟无进展为上限，unbounded 无静默期限；普通聊天保留自身策略 | Partial。[工作流 wait](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/e2e/tests/desktop/core/session/tests/abnormal_first_turn.rs#L268-L320)以可控时钟核对 30 分钟失败和单次发送。[运行时对照](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/crates/agent-runtime/src/prompt_policy_tests.rs#L695)覆盖无限静默等待和普通会话超时重试；[待执行工具](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/crates/agent-runtime/src/prompt_policy_tests/pending_tool_liveness.rs#L139-L224)覆盖不同工具的静默边界。尚缺工作流循环与交互追问配置下的完整计时对照。 |
| 首次发送前可重建；成功加载后只有明确失效、无活动且允许重试时才重建一次 | Partial。[交互恢复回归](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/e2e/tests/desktop/core/session/tests/workflow_interactive.rs#L450-L635)覆盖加载被拒后的恢复、明确会话失效时只重建一次，以及关闭开关时请求只发一次。[普通错误](https://github.com/ora-space/desktop/blob/a4b965410af33c8ff3acf68543865e89d6464fbc/e2e/tests/desktop/core/session/tests/workflow_interactive.rs#L701)保留原错误且不重建。尚缺同一工作流恢复入口对工具、权限、输出与零预算的逐项对照。 |
| 禁用或零预算不向插件授权自动恢复；明确许可的原会话恢复不能扩展为宿主重派 | Missing。插件内部恢复按独立协议验收。本页的宿主测试不用于证明插件行为。 |
