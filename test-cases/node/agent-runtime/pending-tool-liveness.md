# 未决工具静默窗口与重发前收敛

依据[Timeout 策略按未决工具的 kind 计时](../../../decisions/node/agent-runtime/20261203-pending-tool-liveness-by-kind.md)
（`implemented`）。证据中的测试路径相对 desktop 的 `crates/agent-runtime/src/`，另注明的除外。D1 之前的窗口序列与子代理续期仍受
[`20261118`](../../../decisions/node/agent-runtime/20261118-codeagent-subagent-update-channel.md) 的既有用例约束，
[静默策略用例](../../desktop/core/workflow/prompt-inactivity.md)的证据保持各自范围，本文不推导它们。失败原因的登记见
[失败原因用例](../protocol/turn-failure-reason.md#a-resend-blocked-by-frames-from-the-cancelled-attempt-fails-as-agent-not-stopped)。

| 用例 | 对应不变量 |
| --- | --- |
| [A Pending Tool Chooses The Silence Window By Its Kind](#a-pending-tool-chooses-the-silence-window-by-its-kind) | 1–5、9、10 |
| [A Resend Waits For The Agent To Settle And Only Frames From The Cancelled Attempt Block It](#a-resend-waits-for-the-agent-to-settle-and-only-frames-from-the-cancelled-attempt-block-it) | 6、7、11 |
| [A Turn That Ended As Agent Not Stopped Never Continues On The Old Channel](#a-turn-that-ended-as-agent-not-stopped-never-continues-on-the-old-channel) | 7、8 |

## A Pending Tool Chooses The Silence Window By Its Kind

### 风险

长命令或大参数生成在不发 `in_progress` 的 Agent 下被 45 秒看门狗取消并重发，前面的工作作废；或者反过来，没有任何工具时的
静默、卡住的委托被放宽到 10 分钟才发现；或者计时方式切换时沿用旧截止时间，误取消刚获得完整窗口的工具。

### 前置状态与触发

`timeout` 策略下用暂停时钟和注入的短窗口驱动：CodeAgent 形态的序列（`pending` 的 `execute` 后长静默）；OpenCode 形态
（`pending` 的 `edit` 静默后 `in_progress`）；`edit` 静默超过未决工具窗口；没有工具时静默超过基础窗口；`pending` 的 `think`
委托没有子帧与有子帧；`execute` 与 `edit` 同时 `pending`，`execute` 结束；委托与非委托的 `pending` 工具并存；上述各序列到期时检查超时告警的字段。

### 必须成立

- 存在 `in_progress` 父工具或 `kind = execute` 的 `pending` 父工具时，不会因静默到期；
- 仅有 `kind` 既不是 `execute` 也不是 `think` 的 `pending` 父工具时，只有连续一个未决工具窗口没有有意义活动才到期，任何
  有意义的活动把它重新计满，该窗口不随尝试序号变化；
- 没有未决父工具、或只有 `pending` 的 `think` 委托时，窗口序列与失败归因与改动前一致，委托由子代理帧续期并按当前适用的
  窗口计满；
- `execute` 结束后仍 `pending` 的 `edit` 从该时刻起获得完整的未决工具窗口；
- 投影子工具不参与未决工具判定，从不暂停父计时；有限 `wait` 与 `unbounded` 不受影响；
- 超时告警在现有字段之外记录当时的计时方式（`base`、`pending_tool` 或 `paused`）与未决父工具按 kind 的计数（`pending` 的
  `think` 也计入），不包含工具标题、`rawInput`、命令、参数和模型内容。

### 禁止结果

`pending` 的 `execute` 因静默被取消；`pending` 的 `think` 委托进入 10 分钟窗口；没有工具时静默放宽到未决工具窗口；切换后沿用
旧截止时间；子工具暂停了父计时；超时告警缺少计时方式或 kind 计数，或带出工具标题、参数、命令或模型内容。

### 验证义务与证据

| 义务 | 直接证据与缺口 | 状态 |
| --- | --- | --- |
| `execute` 暂停与 `in_progress` 暂停 | `prompt_liveness.rs` 的 `a_pending_execute_pauses_until_it_ends`、`parallel_running_tools_pause_only_their_own_prompt_window`；经真实路由与暂停时钟的 `prompt_policy_tests/pending_tool_liveness.rs` 中 `a_pending_execute_is_never_cancelled_for_silence`（CodeAgent 形态，静默 30 分钟不取消，以 Agent 自己的回应结束） | Covered |
| 其他 kind 的未决工具使用未决工具窗口，到期与续期 | `prompt_liveness.rs` 的 `a_pending_edit_uses_the_pending_tool_window`、`the_pending_tool_window_is_the_same_on_retries_and_covers_a_missing_kind`；`pending_tool_liveness.rs` 的 `a_pending_edit_streaming_its_arguments_is_not_cancelled_at_45s`（OpenCode 形态）、`a_pending_edit_silent_for_the_whole_pending_tool_window_is_cancelled`（恰在 600 秒取消） | Covered |
| 没有未决工具、只有 `think` 委托时保持基础窗口，子帧续期 | `prompt_liveness.rs` 的 `a_pending_delegation_keeps_the_base_window_unless_another_tool_is_pending`（子帧按 45 秒基础窗口续期，另有 `edit` 未决时才进入未决工具窗口）、`expiry_walks_the_widening_schedule_then_exhausts` | Covered |
| 切换计时方式时新窗口从触发事件起计满 | `prompt_liveness.rs` 的 `switching_timing_modes_starts_the_new_window_at_the_switch`、`a_kind_update_reclassifies_a_pending_tool`、`reclassifying_a_pending_execute_as_an_edit_starts_the_pending_tool_window`、`a_pending_tool_that_becomes_a_projection_returns_to_the_base_window_from_there`、`a_running_tool_that_becomes_a_projection_restarts_the_base_window` | Covered |
| 投影子工具不参与未决工具判定 | `prompt_liveness.rs` 的 `a_projected_child_execute_never_pauses_the_parent` | Covered |
| 超时告警记录计时方式与未决工具 kind 计数，不含工具标题、参数和模型内容 | `prompt_policy_tests.rs` 的 `inactivity_diagnostics_record_the_window_tools_and_cancellation_result`：断言 `timing` 与 `pending_tool_kinds`（`edit=1,think=1`），并用哨兵标题与参数断言它们不出现在日志里 | Covered |

### 决策依据

D1、D2、D4，不变量 1–5、9、10。

## A Resend Waits For The Agent To Settle And Only Frames From The Cancelled Attempt Block It

### 风险

Agent 回应 `Cancelled` 后立即重发，原尝试还在执行，同一任务在同一 provider 会话里并行执行两份，带副作用的工具执行两次；
或者反过来，已返回回执的后台委托的更新、会话级通知把本可重发的一轮判成失败；或者省略来源的子工具增量被当作“缺外层 ID”而
放行重发。

### 前置状态与触发

看门狗到期取消，Agent 回应 `Cancelled`，收敛等待内分别：没有任何帧；收到父正文、`plan`、父工具帧；收到授权请求；收到外层
委托仍 `pending` / `in_progress` 的子投影帧；收到外层委托已 `completed` 的子投影帧；收到会话级通知；收到省略来源的增量，
其工具之前带来源出现、外层委托仍未结束或已结束；收到从未带过来源的工具的增量；回合取消、聊天的停止、`cancelSessionPrompt`、停止会话在 5 秒取消宽限或收敛等待内到达，或在
重发准备与记录重试期间到达；宽限或等待内事件队列溢出、路由丢失。

### 必须成立

- 等待结束后没有阻止重发的帧时才写出重发，下一次窗口从 `session/prompt` 写出时起算，收敛等待不占用它；
- 父帧、授权请求，以及外层委托在被取消尝试里仍未结束的子投影帧阻止重发并结束等待；省略来源的增量沿用该工具已知的外层
  委托，外层仍未结束时阻止，已结束时不阻止；从未带过来源的工具的增量按来源规则归属父流；
- 已返回回执的后台委托的更新与会话级通知不阻止重发，照常记录与展示；
- 等待内的授权请求得到 `Cancelled`，不产生待用户处理的授权项；
- 宽限或等待内到达的停止以停止为准并得到答复，不重发；回合取消与它排入的停止命令同时可读时按回合取消结束；停止会话在
  宽限到期前答复；其他命令保留到之后处理；记录重试期间到达的停止也不会让 Agent 收到重发；
- 宽限或等待内事件队列溢出时以 `internal` 失败并对队列中的授权请求回复 `Cancelled`；路由丢失时以 `agent_unavailable` 失败，
  公共错误为 `agent_runtime_unavailable`；两者都不重发、不发出重试标记。

### 禁止结果

收敛等待内已有阻止重发的帧却仍然重发；省略来源的子工具增量因缺外层 ID 而放行重发；后台委托的更新使本可重发的一轮失败；
收敛等待占用下一次窗口；等待内的授权请求产生待用户处理的授权项；停止之后仍重发；溢出被归因为 Agent 断开，或路由丢失被
显示为超时、重试已耗尽。

### 验证义务与证据

| 义务 | 直接证据与缺口 | 状态 |
| --- | --- | --- |
| 无阻止帧时等待后重发，窗口从写出时起算 | `pending_tool_liveness.rs` 的 `a_quiet_cancel_is_resent_after_the_settle_wait_and_times_the_next_window_from_the_write`；最后一次尝试不进入等待：`the_last_attempt_fails_without_the_settle_wait` | Covered |
| 阻止重发的帧范围，含沿用已知外层委托 | `prompt_liveness.rs` 的 `frames_after_a_cancel_are_attributed_by_the_source_rule`（父帧、`plan`、开放与已返回的委托、省略来源的子增量、清除来源）、`a_sourceless_delta_of_a_never_sourced_tool_belongs_to_the_parent`；`pending_tool_liveness.rs` 的 `frames_of_the_cancelled_attempt_fail_the_turn_as_agent_not_stopped` 逐类断言立即结束、不重发 | Covered |
| 不阻止重发的帧与授权请求回复 | `pending_tool_liveness.rs` 的 `background_and_session_frames_do_not_block_the_resend`；`prompt_policy_tests/wait_stops.rs` 的 `a_delegation_that_returns_while_the_cancel_drains_does_not_block_the_resend`；授权请求得到 `cancelled` 且不产生待处理事件由 `frames_of_the_cancelled_attempt_fail_the_turn_as_agent_not_stopped` 断言 | Covered |
| 宽限与等待内的停止优先 | `wait_stops.rs` 中各在宽限与等待两处执行的 `the_chat_stop_during_the_watchdog_waits_is_never_followed_by_a_resend`、`cancel_session_prompt_during_the_watchdog_waits_ends_as_the_users_stop`、`stop_session_during_the_watchdog_waits_answers_without_a_resend`、`other_commands_read_during_the_watchdog_waits_are_served_afterwards`；只在宽限内的 `cancel_session_prompt_in_the_grace_is_the_users_stop_even_unanswered`、`stop_session_in_the_grace_answers_before_the_grace_expires`；重发准备与记录重试期间的 `a_stop_while_the_resend_is_prepared_leaves_no_retry_behind`、`a_stop_while_the_retry_is_recorded_is_never_followed_by_a_resend`；回合取消：`pending_tool_liveness.rs` 的 `a_turn_cancel_during_the_settle_wait_wins_over_the_resend`、`turn_cancel_tests.rs` 的 `a_turn_cancel_in_the_watchdog_grace_always_owns_the_stop` | Covered |
| 宽限与等待内的溢出与路由丢失 | `wait_stops.rs` 的 `an_event_queue_overflow_during_the_resend_wait_fails_as_internal`（含队列中授权请求的 `cancelled` 回执）、`an_event_queue_overflow_in_the_grace_fails_as_internal`、`a_route_lost_in_the_grace_reports_the_runtime_unavailable`；`restored_sessions/send_failure_tests.rs` 的 `a_plugin_shutdown_before_the_resend_fails_as_agent_unavailable_without_a_retry`。缺口：最后一次尝试的宽限内 `Cancelled` 回应先于溢出被读到时按 `no_progress` 结束，排在回应之后的授权请求也收不到 `Cancelled` 回执（ADR 风险中的已知边界），没有测试，也不满足按 `internal` 结束 | Partial |

### 决策依据

D3，不变量 6、7、11。

## A Turn That Ended As Agent Not Stopped Never Continues On The Old Channel

### 风险

收敛等待内证明 Agent 没有停下之后，下一次发送仍在同一通道上继续，原尝试的迟到帧混进用户的下一轮；或者本轮被显示成普通超时
或“重试已耗尽”，用户不知道 Agent 可能已经修改了文件；或者 Node 把这样的会话保留下来。

### 前置状态与触发

收敛等待内收到阻止重发的帧；Agent 声明与未声明 `session/close`；`session/close` 超时或出错；随后用户再发送一条消息。

### 必须成立

- 本轮以 `failure = {code: agent_not_stopped, attempts, answer: cancelled}` 结束，`stop_reason` 仍是 `cancelled`，不记为
  `no_progress`；并记一条告警，只含等待内帧的数量与类型；
- 通道被隔离、会话记为已停止，Agent 声明 `session/close` 时先尝试关闭，关闭超时或出错不阻止隔离；下一次发送经
  `session/load` 或交接重新附着，不复用原通道；
- 桌面聊天显示失败行与专用文案，不显示“重试已耗尽”样式；Node 侧 CodeAgent 不在已验证“轮次边界”清单内，会话不保留。

### 禁止结果

在原通道上继续下一次发送；失败被记为 `no_progress` 或显示为超时；`session/close` 失败使隔离中断或会话仍记为运行中；告警记录
帧内容。

### 验证义务与证据

| 义务 | 直接证据与缺口 | 状态 |
| --- | --- | --- |
| 失败原因与告警内容 | `pending_tool_liveness.rs` 的 `frames_of_the_cancelled_attempt_fail_the_turn_as_agent_not_stopped`（`failure`、公共错误与分类）、`the_agent_not_stopped_warning_counts_the_frames_by_type_only`（告警只含帧数与类型） | Covered |
| 通道隔离与下一次发送的重新附着，含 `session/close` 失败 | `pending_tool_liveness.rs` 的 `agent_not_stopped_isolates_the_channel_and_the_next_send_reattaches`：`session/close` 出错时隔离照常完成，下一次发送先 `session/load` 再写 prompt。缺口：`session/close` 超时没有直接测试 | Partial |
| 聊天界面专用文案与 Node 不保留会话 | 聊天：desktop `packages/app-shell/src/features/chat/chat-view.test.tsx` 的 “ends a turn the agent kept working on with its own warning, not the retries-exhausted ending”、`packages/chat/tests/store.test.ts` 的 “keeps the retry unexhausted when the agent did not stop after a cancel”。缺口：Node 在 `agent_not_stopped` 之后不保留 CodeAgent 会话没有直接测试，依赖既有“轮次边界”清单规则 | Partial |

### 决策依据

D3，不变量 7、8。
