# 需要用户处理事实的发布

决策依据：[桌面通知根决策](../../../decisions/desktop/notification/0-attention-facts-and-click-to-navigate-toasts.md) D1–D3；
运行结束事实见[工作流运行结束提醒](../../../decisions/desktop/notification/20261214-workflow-run-end-attention.md) D1、D2。
根决策已落地，证据指向 ora-space/desktop `main` 提交 `92c3b32d`（ora-space/desktop#956 的合并提交）；运行结束相关的证据指向 `98ca0b54`（ora-space/desktop#959 的合并提交）。

## Only Ordinary Chat Turns Must Publish Turn Attention

- 风险：工作流节点或定时任务自己的会话也发布聊天回合事实，一个节点回合收到两条提醒，或对随后自动继续的回合误报；
  用户主动停止也被提醒；失败的回合因 `stopReason` 是 `Cancelled` 被漏掉。
- 前置状态：存在普通聊天会话、工作流节点会话（`workflow_node_runs.session_id` 可查，或仍在未发布工作流会话集合中）和定时任务
  运行会话（`scheduled_runs.session_id` 可查）。
- 触发：各会话的回合以 `EndTurn`、`MaxTokens`、`MaxTurnRequests`、`Refusal`、带 `failure` 的 `Cancelled`、`CallerCancel` 和
  `SessionEnd` 结束，Desktop 的 `RuntimeEvents::record_settled` 收到 `TurnEnded`。
- 必须成立：只有普通聊天会话发布 `AttentionRequired`；`EndTurn` → `TurnCompleted`，`MaxTokens` / `MaxTurnRequests` → `TurnTruncated`，
  `Refusal` → `TurnRefused`，带 `failure` → `TurnFailed`；不带 `failure` 的 `Cancelled` 不发布；`key` 由会话 id 和该 `TurnEnded` 行序号
  组成，同一回合重复投递时相同。
- 禁止结果：工作流节点会话或定时任务会话发布聊天回合事实；用户停止或会话结束触发提醒；会话行上新增归属字段。
- 决策依据：D2、D3，不变量 1、2。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 每种回合结果映射到正确的 `AttentionKind`，不带 `failure` 的 `Cancelled` 不发布 | `ora_backend::agent_runtime::events_tests::maps_each_turn_outcome_to_its_attention_kind` | `Covered` |
| 工作流节点会话（已登记和未发布两种）与定时任务会话的回合不发布 | `ora_backend::agent_runtime::events_tests::only_ordinary_chat_sessions_publish_turn_attention`、`ora_backend::agent_runtime::events_tests::an_unknown_unpublished_set_suppresses_turn_attention` | `Covered` |
| 同一回合重复投递时 `key` 相同，不同回合不同 | `ora_backend::agent_runtime::events_tests::repeated_delivery_of_one_turn_keeps_its_key` | `Covered` |

## Only Real Node Parks Must Publish Node Attention

- 风险：恢复路径或即将自动接受的停靠也发提醒，用户点进去发现节点已完成；自动接受失败后节点停在 `Pending` 却没有提醒。
- 前置状态：交互式 Agent 节点的回合结束；部分节点符合[完成信号 ADR](../../../decisions/desktop/core/workflow/20261110-agent-completion-signal.md)
  D4 的自动接受条件；部分节点以 `abnormal` 停靠；用户发起的回合未能开始（启动提示失败）时，`restore_human_turn` 把节点改回 `Pending`。
- 触发：`WorkflowRunTransitions::park_node_run` 返回 `Advanced`，或自动接受失败，或恢复路径运行。
- 必须成立：普通停靠发布 `NodeAwaitingInput`，`parkKind = abnormal` 发布 `NodeParkedAbnormally`；符合自动接受条件的停靠不发布，
  自动接受失败、节点保持 `Pending` 时补发一次；恢复路径不发布；`key` 由 `node_run_id` 和停靠它的
  回合的结束序号组成，没有已结算回合时用提交时间。
- 禁止结果：恢复路径重复提醒；自动接受成功的节点被提醒；自动接受失败后没有提醒；为此改动节点状态机或完成门禁。
- 决策依据：D2，不变量 1。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 普通停靠与异常停靠分别发布对应类别 | `ora_backend::workflow::run::transitions::tests::a_committed_park_announces_its_attention_fact`、`ora_backend::workflow::run::transitions::tests::a_park_without_a_settled_turn_is_keyed_by_its_commit` | `Covered` |
| 符合自动接受条件时不发布，自动接受失败时补发一次 | `ora_backend::workflow::run::interactive::auto_accept_attention::tests::a_park_defers_only_when_an_auto_accept_attempt_follows`、`ora_backend::workflow::run::interactive::auto_accept_attention::tests::auto_accept_outcomes_decide_whether_the_deferred_fact_is_announced`、`ora_backend::workflow::run::interactive::auto_accept_attention::tests::an_errored_auto_accept_announces_the_waiting_node_once`、`ora_backend::workflow::run::transitions::tests::a_deferred_fact_is_announced_only_while_its_park_still_waits` | `Covered` |
| `restore_human_turn` 不发布 | `ora_backend::workflow::run::transitions::tests::rejected_parks_and_restores_announce_nothing`（恢复所用的状态转换不发布；没有经 `restore_human_turn` 本身断言） | `Partial` |

## Attention Must Follow The Committed Fact And Carry Only Identity

- 风险：事件先于事务提交发布，点进去看不到对应回合或停靠；事件携带会话标题、失败消息等内容，扩大暴露面；事件丢失被当成故障
  去改写状态。
- 前置状态：回合结束或节点停靠的事务可能失败；应用事件订阅者队列（256 条）可能溢出。
- 触发：历史行或节点状态提交成功、提交失败，或订阅者不在、队列溢出。
- 必须成立：`AttentionRequired` 只在提交成功后发布，提交失败不发布；事件只含 `key`、目标身份和类别；运行结束事实的目标是
  `WorkflowRun { run_id, failed }`，`failed` 只含出错节点的 `node_id` 和 `node_run_id`；事件丢失只少一次提醒。
- 禁止结果：事务回滚后仍发布；事件里出现名称、模型输出、工具参数、命令文本、`TurnFailure.message` 或 `run.error`；为聊天和工作流事实新增持久
  seen 标记或启动补报；事件丢失改变会话、运行或节点的持久事实。
- 决策依据：根决策 D2，不变量 3、9；运行结束提醒 D2，不变量 3。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 回合、停靠和运行终态的事务失败时不发布 | `ora_backend::workflow::run::transitions::tests::rejected_parks_and_restores_announce_nothing`（停靠被拒）；回合历史行写入失败和运行终态的事务回滚尚无直接测试 | `Partial` |
| 事件载荷只有 `key`、目标和类别（整对象比较），含运行成功、可归因与无法归因的运行失败三种 | `ora_contracts::app_event::tests::serializes_attention_facts_with_identity_only`（回合与节点）、`ora_contracts::app_event::tests::serializes_run_end_facts_with_identity_only`（运行结束三种） | `Covered` |
| 订阅者不在或队列溢出时持久事实不变 | 尚无 | `Missing` |

## Run End Must Publish Only When This Transition Ended The Run

- 风险：终态路径各自守卫不同、返回值不报告实际结果，迟到的兄弟节点失败、重复调度或无守卫的 Iteration 结算让同一次结束发两条，
  或改写已结束运行的 `finished_at`；自动重试中的单次失败、用户停止、调试恢复原终态被当成结束提醒；调试协调器的路径不经引擎而被漏掉。
- 前置状态：运行分别经背景 1 的每条路径进入终态：调度收尾成功、节点失败按 `Run` 传播（含 Loop 体内成员失败）、Iteration 按 `fail`
  策略结算、Loop 轮次结算失败、派发门禁拒绝、调试仍在运行的运行时投影被拒（backend 调试协调器）；另有用户取消、自动重试中的单次
  失败、Iteration `continue` 吸收的失败、调试五种结果，以及恢复或重跑后再次结束的运行。
- 触发：各终态转换提交，包括运行已是终态后迟到的同类转换。
- 必须成立：只有本次事务把运行从 `Pending` / `Running` 写成 `Succeeded` 或 `Failed` 时发布一次 `RunSucceeded` / `RunFailed`，由应用层
  运行引擎经运行事件端口发布，调试协调器把结果交给引擎；`fail_owner_row` 带 `run_status IN (Pending, Running)` 守卫；`key` 是运行 id
  加本次终态写入的 `now`，恢复或重跑后再次结束时不同。
- 禁止结果：运行状态未实际改变时发布；`Cancelled`、自动重试中的单次失败、`continue` 吸收、调试恢复原终态、调试已结束的运行时投影
  被拒发布运行结束事实；迟到的结算改写已结束运行的 `finished_at`；在各仓储函数里各自发布。
- 决策依据：运行结束提醒 D1、D2，不变量 1、2。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 背景 1 每条路径真正结束运行时发布一次对应类别，含调试协调器路径 | `ora_backend::workflow::run::run_end_tests::a_finishing_run_announces_one_success_at_its_finish_time`、`ora_backend::workflow::run::run_end_tests::a_node_failure_announces_one_end_naming_the_failed_attempt`、`ora_backend::workflow::run::run_end_tests::the_dispatch_gate_refusal_announces_a_failure_without_a_node`、`ora_backend::workflow::run::run_end_tests::loop_failures_name_the_member_or_the_loop_itself`、`ora_backend::workflow::run::run_end_tests::an_iteration_fail_policy_names_the_failed_member`、`ora_backend::workflow::run::run_end_tests::terminal_paths::a_swift_node_failure_names_that_node`、`ora_backend::workflow::run::run_end_tests::terminal_paths::a_refused_attempt_names_that_attempt`、`ora_backend::workflow::run::run_end_tests::terminal_paths::a_replayed_failed_round_names_the_iteration`、`ora_backend::workflow::run::debug_tests::foreach::boundaries::run_end::a_projection_rejected_on_a_running_run_announces_one_failure` | `Covered` |
| 运行已是终态时迟到的同类转换不发布，`fail_owner_row` 不改写已结束运行 | `ora_backend::workflow::run::run_end_tests::a_late_sibling_after_the_run_ended_announces_nothing`、`ora_backend::workflow::run::run_end_tests::a_late_iteration_settlement_never_rewrites_an_ended_run` | `Covered` |
| 取消、重试中的单次失败、`continue` 吸收、调试恢复原终态、调试已结束的运行时投影被拒不发布 | `ora_backend::workflow::run::run_end_tests::cancelling_announces_nothing`、`ora_backend::workflow::run::run_end_tests::an_automatically_retried_failure_announces_nothing`、`ora_backend::workflow::run::run_end_tests::an_absorbed_iteration_failure_announces_only_the_final_success`、`ora_backend::workflow::run::debug_tests::run_end::restoring_the_prior_outcome_after_a_debug_announces_nothing`、`ora_backend::workflow::run::debug_tests::foreach::boundaries::run_end::a_projection_rejected_after_the_run_ended_announces_nothing_more` | `Covered` |
| 调试范围内失败、仍在运行时投影被拒、范围内全部成功各发布一次 | `ora_backend::workflow::run::debug_tests::run_end::a_reopened_terminal_run_announces_only_its_new_end`、`ora_backend::workflow::run::debug_tests::foreach::boundaries::run_end::a_projection_rejected_on_a_running_run_announces_one_failure` | `Covered` |
| 恢复或重跑后再次结束时 `key` 不同，同一次结束重复投递时相同 | `ora_backend::workflow::run::run_end_tests::every_end_after_a_resume_is_announced_with_its_own_key`（恢复与重复投递；重跑没有单独的测试） | `Partial` |

## Run Ends Committed By The Boot Sweep Must Not Notify

- 风险：重启后 Ora 一打开就弹出"运行失败"或"运行已完成"，违背"离线补报不在本期"；按失败类别排除漏掉 Iteration 吸收中断后由对账
  结算出的失败（不带 `InterruptedByRestart`）和对账直接收尾的成功；按时间窗口推断来源，把启动后真正新产生的结束也吞掉。
- 前置状态：上次退出时有仍在生成的运行，其中一个的中断节点都在仍在运行的 Iteration 内；一个运行已无剩余工作只待收尾；一个调试
  操作停在 stopping；另有对账后重新派发、之后才结束的运行。
- 触发：Desktop 启动，`run_workflow_run_boot_sweep`（含启动对账和 `recover_stopping`）同步执行，随后重新派发的工作结束。
- 必须成立：整个启动清扫里提交的终态（清扫判为失败、Iteration 结算出的失败、对账收尾的成功、`recover_stopping` 的投影被拒）照常
  提交但不发布运行结束事实；来源由清扫持有的引擎视图携带，覆盖清扫内的每次调用；清扫之后由重新派发的工作产生的结束照常发布。
- 禁止结果：启动清扫中提交的任何终态发布运行结束事实；按失败类别或时间窗口判断来源；清扫之后真正新产生的结束被吞掉。
- 决策依据：运行结束提醒 D1、D2，不变量 2。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 清扫判为失败、Iteration 吸收中断后结算的失败、对账收尾的成功、`recover_stopping` 的投影被拒都不发布 | `ora_backend::workflow::run::run_end_tests::the_boot_sweep_announces_no_end_but_post_sweep_work_does`、`ora_backend::workflow::run::run_end_tests::terminal_paths::an_interruption_an_iteration_absorbed_then_failed_on_announces_nothing`、`ora_backend::workflow::run::debug_tests::foreach::boundaries::run_end::a_projection_rejected_by_boot_recovery_announces_nothing`、`ora_backend::workflow::run::run_end_tests::only_a_live_engine_announces_a_handed_over_run_end` | `Covered` |
| 启动清扫之后重新派发的工作结束时照常发布 | `ora_backend::workflow::run::run_end_tests::the_boot_sweep_announces_no_end_but_post_sweep_work_does` | `Covered` |

## A Failed Run Must Name The Node Run That Ended It

- 风险：事后查询"最早的失败行"，指向已被 `continue` 吸收的失败、恢复或调试重开前留下的失败，或被兄弟失败取消的行；同一成员节点
  执行多轮时打开错误的轮次；Loop、Iteration 自身结算失败被强行归因到某个成员；门禁这类无法归因的失败指向任意节点。
- 前置状态：运行分别因普通节点失败、Iteration `fail` 策略下成员失败、Loop 成员失败、Loop 自身结算失败（达到轮次上限、退出判断或
  退出清理失败、下一轮变量绑定失败、轮次状态无效）、Iteration 自身结算失败（collect 目标本轮没运行、账本重放）、派发门禁拒绝、
  调试仍在运行时投影被拒而结束；运行中另有已被吸收的失败行和上一次结束留下的失败行。
- 触发：结束运行的失败转换提交。
- 必须成立：`failed` 由结束运行的那次转换给出：普通节点失败为该节点执行，成员失败为该成员执行（Iteration 由结算计划带出成员执行，不写入持久化账本），
  Loop 或 Iteration 自身结算失败为组合节点自身的执行，门禁和投影被拒时 `failed` 为空。
- 禁止结果：从全运行的失败行里事后挑选；已吸收或此前结束留下的失败、被取消的兄弟行成为出错节点；组合节点自身失败归因到成员。
- 决策依据：运行结束提醒 D2，不变量 3、5。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 普通节点、Iteration 成员、Loop 成员失败时 `failed` 是引起失败的那次执行 | `ora_backend::workflow::run::run_end_tests::a_node_failure_announces_one_end_naming_the_failed_attempt`、`ora_backend::workflow::run::run_end_tests::an_iteration_fail_policy_names_the_failed_member`、`ora_backend::workflow::run::run_end_tests::loop_failures_name_the_member_or_the_loop_itself`、`ora_backend::workflow::run::run_end_tests::terminal_paths::a_loop_body_control_failure_names_that_member` | `Covered` |
| Loop 与 Iteration 自身结算失败时 `failed` 是组合节点自身的执行 | `ora_backend::workflow::run::run_end_tests::loop_failures_name_the_member_or_the_loop_itself`、`ora_backend::workflow::run::run_end_tests::an_iteration_own_failure_names_the_iteration`、`ora_backend::workflow::run::run_end_tests::terminal_paths::a_loop_that_cannot_start_a_round_names_itself`、`ora_backend::workflow::run::run_end_tests::terminal_paths::a_failed_loop_exit_names_the_loop`、`ora_backend::workflow::run::run_end_tests::terminal_paths::a_replayed_failed_round_names_the_iteration` | `Covered` |
| 运行里另有已吸收或此前结束留下的失败行时不被选中；门禁与投影被拒时 `failed` 为空 | `ora_backend::workflow::run::run_end_tests::every_end_after_a_resume_is_announced_with_its_own_key`、`ora_backend::workflow::run::run_end_tests::the_dispatch_gate_refusal_announces_a_failure_without_a_node`、`ora_backend::workflow::run::debug_tests::foreach::boundaries::run_end::a_projection_rejected_on_a_running_run_announces_one_failure`；先有被吸收的失败、随后另一节点失败的运行没有单独的测试 | `Partial` |
