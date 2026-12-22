# 运行时形态与完成回报

三种执行形态共享同一个回报入口与同一把 per-run 串行门。本文件守住锁内安全、session 归属与
回报幂等。

## Swift Runtimes Perform No IO Under The Run Lock

### 风险

快执行器若在 per-run 排他锁内执行 IO 或无界等待（一次 30 秒的 HTTP 调用），该 run 的全部
调度被冻结，其他节点的完成回调排队阻塞。

### 前置状态

- 一个含多个并发在途节点的 run。
- 某快执行器节点（Start/Condition/Output/聚合）进入调度波。

### 触发

快执行器执行。

### 必须成立

- 执行在锁内同步完成，无任何网络、文件或进程 IO，工作量有界。
- 需要 IO 的节点形态必须以异步执行器实现（`dispatch` 立即返回）。

### 禁止结果

- 快执行器发起网络请求、文件读写或子进程调用。
- 异步执行器持有 per-run 排他锁跨越任何等待。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
|---|---|---|
| 快执行器实现无 IO 的静态或测试约束 | 两层约束：(1) `SwiftNodeRuntime` trait 设计约束——`complete_running` 只接收内存态 `SwiftCompletion`（node-run 行、变量池、run 输入），不向实现递入任何仓库句柄或异步能力，杜绝"顺手"IO；(2) 可执行源码约束 `ora_application::workflow_run::engine::tests::node_runtime_module_performs_no_io_or_waiting`——扫描 node_runtime 模块全部源文件（含未来新增的运行时文件），断言无 `std::fs`/`std::net`/`std::process`/`std::thread`/`tokio`/`block_on`/`sleep`/持久化句柄等 IO 与等待原语。签名不构成静态保证（Rust 无法阻止实现自行调用 std 的 IO），该保证由源码扫描测试承担；有界工作量仍属评审义务 | `Verified` |

### 决策依据

[节点运行时编排决策](../../../../decisions/desktop/core/workflow/0-node-runtime-orchestration.md)
不变量 3 与 D2 表格。

## Only The Agent Runtime Owns Sessions

### 风险

若非 Agent 运行时创建并绑定 session，Theater 的会话列表、`find_node_run_by_session_id` 寻址
与 HITL 路径会把不持有 ACP 会话的节点误当交互节点。

### 前置状态

任意节点形态的 node-run 行被查询。

### 触发

运行时 dispatch 与完成。

### 必须成立

- 只有 Agent 运行时创建 session 并经 `bind_node_run_session` 绑定。
- 其他运行时（聚合、Code、HTTP、远程、迭代）的 `workflow_node_runs.session_id` 保持 NULL。

### 禁止结果

- 非会话节点持有 session_id。
- 迭代运行时为驱动区域而创建会话（区域内的 Agent 轮次各自由 Agent 运行时创建）。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
|---|---|---|
| 非 Agent 运行时的 node-run 行 session_id 为 NULL | `ora_backend::workflow::run::engine::tests::control_node_runs_keep_their_session_id_null`（start→condition→output 全部快执行器完成的 run，所有 node-run 的 session_id 为 NULL） | `Verified` |
| 迭代节点行（含各轮区域行）session_id 为 NULL | `ora_backend::workflow::run::iteration_tests::serial_foreach_executes_every_round_and_exposes_the_ledger`（三轮 run 的全部 node-run 行逐一断言 session_id 为 NULL） | `Verified` |

### 决策依据

同上决策不变量 8 与 D2 末段；迭代运行时继承该约束，驱动区域不经会话。

## Late And Duplicate Completion Reports Are Idempotent No Ops

### 风险

异步执行器完成与 run 取消、人工完成竞态时，晚到的回调若被接受会复活已终态的节点或重复写
入变量池。

### 前置状态

- 某 node-run 已因取消或重复回报进入终态。
- 同一 node-run 的第二个完成回报到达。

### 触发

sink 收到晚到/重复回报。

### 必须成立

- 仓库幂等拒绝：`NotRunning`/`NotFound` 结果成为 no-op，不产生任何状态或变量池写入。
- 该行为对全部运行时形态一致（含未来的异步执行器）。

### 禁止结果

- 晚到回报改写终态节点的 output 或变量池。
- 重复回报使 `current_nodes` 锚点二次变更。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
|---|---|---|
| 晚到/重复完成回报被幂等拒绝 | `ora_backend::workflow::run::engine::tests::duplicate_completion_reports_are_idempotent_no_ops`（第二次 complete_node 无状态变更、无失效事件；既有 operations 测试 `concurrent_completions_commit_once_and_leave_the_session_read_only` 亦覆盖并发完成仅提交一次） | `Verified` |

### 决策依据

同上决策 D2 与既有 `WorkflowRunCallback` 串行化契约。

## Agent Startup Must Not Admit A Prompt After Cancellation

### 风险

Agent 尚在等待监管者就绪或等待 `session/new` 返回时，工作流可能被取消、调试重算或 Loop break
终止。旧尝试若在终态提交后才绑定会话并发送 prompt，会在用户已经离开的运行中继续调用外部模型或修改文件。

### 前置状态

- Agent 节点被实际调度，尚未将拥有首个 prompt 的会话发布到节点行。
- 可分别阻塞 provider 建会话、关闭会话及退出响应。

### 触发

在该节点启动时取消整个 run、调试确认替换节点，或从 Loop 中退出。另需覆盖 Loop break 先提交、
整次取消后提交，以及关闭响应迟到或被拒绝的情况。

### 必须成立

- 首个 owning prompt 的绑定与取消共用同一 per-run 串行门；取消先提交时不得出现 `session/prompt`。
- 已交付的建会话请求仍由原 driver 负责清理；关闭确认或原进程退出是停稳证据。
- 未确认隔离时保留相应的恢复门禁，迟到的原代次证据可以解除门禁。
- 节点自身的启动失败及时报告原始失败原因。
- 原 provider 已隔离但本地会话清理暂时失败时，继续重试本地清理并保留原隔离证据。若本地会话已由其他删除操作软删，清理可以幂等结算并释放恢复门禁。

### 禁止结果

- 取消提交后仍向 provider 发出首个 prompt。
- 把删除本地未发布会话或其他代次退出当作原会话停稳。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
|---|---|---|
| 普通取消与调试确认在建会话未完成时阻止旧 prompt | [late_provider_close_releases_the_original_cancel_fence](https://github.com/ora-space/desktop/blob/5deef0fb2d676f355bdea94e6c3ff8aae0e8325c/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L13)、[editing_a_worker_during_session_new_waits_for_isolation](https://github.com/ora-space/desktop/blob/5deef0fb2d676f355bdea94e6c3ff8aae0e8325c/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L356) | Covered |
| Loop break 与整次取消重叠，共用实际启动回执 | [loop_break_stops_a_member_during_session_new](https://github.com/ora-space/desktop/blob/5deef0fb2d676f355bdea94e6c3ff8aae0e8325c/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L454)、[whole_run_cancel_inherits_loop_break_startup_fence](https://github.com/ora-space/desktop/blob/5deef0fb2d676f355bdea94e6c3ff8aae0e8325c/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L460) | Covered |
| 关闭晚到、超时或拒绝时等待原代次确认 | [late_provider_close_releases_the_original_cancel_fence](https://github.com/ora-space/desktop/blob/5deef0fb2d676f355bdea94e6c3ff8aae0e8325c/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L13)、[cancelled_startup_waits_for_exit_after_provider_rejects_cleanup](https://github.com/ora-space/desktop/blob/5deef0fb2d676f355bdea94e6c3ff8aae0e8325c/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L136)、[cancelled_startup_waits_for_exit_after_provider_close_timeout](https://github.com/ora-space/desktop/blob/5deef0fb2d676f355bdea94e6c3ff8aae0e8325c/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L148) | Covered |
| 节点自身启动失败及时报告原始原因 | [setup_failure_is_reported_even_while_provider_cleanup_remains_unconfirmed](https://github.com/ora-space/desktop/blob/aa4afec151567274ecccdc4c95771bdadbb2a428/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L94) 断言模型配置失败后，run 和节点在 provider 停止前进入 `Failed`，原始 `workflow_model_not_found` 分类保留，且未发送 prompt | Covered |
| 节点自身启动失败后，从头重跑、失败恢复及删除 run 或工作流仍等待原代次隔离结果；确认原进程退出后可重跑、归档及删除 | 同一 [setup_failure_is_reported_even_while_provider_cleanup_remains_unconfirmed](https://github.com/ora-space/desktop/blob/aa4afec151567274ecccdc4c95771bdadbb2a428/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L94) 通过公开操作验证四种入口拒绝，原进程真实退出后可重派发新的节点尝试并最终清理归档 | Covered |
| provider 已隔离，但 SQLite 暂时无法删除本地未发布会话时保留证据，待恢复后重试本地清理并解除门禁 | [failed_startup_retries_local_cleanup_after_provider_isolated](https://github.com/ora-space/desktop/blob/aa4afec151567274ecccdc4c95771bdadbb2a428/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L253) 使用真实 SQLite trigger 记录失败尝试，解除触发器后证实本地会话清理完成且旧 provider 关闭请求次数未增加，新的尝试可运行 | Covered |
| 本地会话在清理重试期间已被外部软删时，既有清理能够幂等结算并释放门禁 | [failed_startup_recovers_when_session_is_already_deleted](https://github.com/ora-space/desktop/blob/aa4afec151567274ecccdc4c95771bdadbb2a428/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L259) 直接构造外部软删后的持久行状态，断言重试解除门禁、旧 provider 关闭请求次数不增加、新尝试可正常执行 | Covered |

### 决策依据

[节点运行时编排决策](../../../../decisions/desktop/core/workflow/0-node-runtime-orchestration.md) D2、
[从所选执行开始调试](../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md) D5、
[迟到停止取消门禁](../../../../decisions/desktop/core/workflow/20261221-late-script-stop-cancel-fence.md)。
