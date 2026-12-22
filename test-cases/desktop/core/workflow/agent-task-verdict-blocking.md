# 自动 Agent 节点任务未达标时阻塞工作流

本文件是[自动 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261216-agent-task-verdict-blocking.md)的核心用例。代表性自动化证据以各次 Desktop main 的合并提交与测试定义行号为固定源码依据。

各项验证义务的证据与尚未验证的边界见下表。第一节的交互式及容器拒绝规则与对应证据记录 v5 历史门禁；后续已批准的交互式规则和区域内自动节点门禁分别见[交互式任务判定用例](interactive-agent-task-verdict-blocking.md)和[区域内任务判定用例](scoped-agent-task-verdict-blocking.md)。后者另承接合法根级等待重启后恢复独立就绪工作的新增义务及历史阻塞候选回滚归属。

## Failure Block Configuration Schema And Scope Gate

### 风险

低版本客户端静默丢弃 `failureBlock` 导致门禁失效，或在暂不支持的交互式节点与复合容器内配置 `failureBlock` 破坏既有状态机边界。

### 前置状态

- 构造外层平图自动 Agent 节点、交互式 Agent 节点（`interactive: true`）以及 `foreach` / `while` 容器内自动 Agent 节点；
- 分别构造携带 `failureBlock` 但 `agentConfig.schemaVersion < 5` 的图、携带空或超长 `criteria` 的图，以及同时包含 v4 字段与 `schemaVersion: 5` 的图。

### 触发

图保存、导入校验、启动解析与编辑器切换开关。

### 必须成立

- 未配置 `failureBlock`（含缺省或 `failureBlock: null`）的自动节点保持既有行为与版本号，不受版本门槛约束，也不触发任何新门禁；
- `criteria` 去首尾空白为空或超过 4000 字符、`schemaVersion < 5` 却携带非空 `failureBlock`、`interactive: true` 与 `failureBlock` 组合、以及 `foreach`/`while` 容器内携带 `failureBlock` 均在图校验阶段被显式拒绝；
- `agentConfig.schemaVersion` 按超集兼容校验：既有 v4 字段在 `schemaVersion: 5` 下继续合法；
- 关闭开关时直接移除 `failureBlock` 字段，不持久化 `{ enabled: false }` 等半残对象。

### 禁止结果

- 低版本图静默丢弃 `failureBlock` 后继续执行；或交互节点、复合容器内节点带着 `failureBlock` 通过校验。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| `failureBlock` 字段与 `criteria` 合法性校验（非空、长度上限、关闭移除） | [parses_failure_block_without_downgrading_older_completion_fields](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/application/src/workflow_run/engine/agent_config.rs#L731)（字段、长度与空值）；[persists enabled task criteria and removes the gate without dropping v4 declarations](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/packages/app-shell/src/features/workflow-editor/workflow-agent-completion-fields.test.tsx#L62)（实际开关编辑、输入、移除后的序列化） | `Covered` |
| `agentConfig.schemaVersion: 5` 超集兼容与低版本（`< 5`）携带 `failureBlock` 拒绝 | [parses_failure_block_without_downgrading_older_completion_fields](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/application/src/workflow_run/engine/agent_config.rs#L731)（v5 保留 v4 字段、文件规则和策略；拒 v4 门禁）；[preserves the v4 declarations in v5 and selects v4 when the gate is removed](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/packages/workflow-mock/tests/agent-completion.test.ts#L229)（前端 v5 正规化及回退为 v4）；[requires v5 and an automatic Agent for a task verdict](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/packages/workflow-mock/tests/agent-completion.test.ts#L172)（v4 门禁拒绝）；[v5_interactive_completion_checks_files_and_accepts_human_signal](https://github.com/ora-space/desktop/blob/31c448a7cf9fdb2a942ab66080bac254240790c7/e2e/tests/desktop/core/session/tests/workflow_agent_completion/direct_evidence.rs#L8)（真实 v5 交互运行、文件缺失与未确认信号均返回 typed 门禁错误，补足产出并确认后成功）；[v5_interactive_completion_auto_accepts_human_turn](https://github.com/ora-space/desktop/blob/31c448a7cf9fdb2a942ab66080bac254240790c7/e2e/tests/desktop/core/session/tests/workflow_agent_completion/direct_evidence.rs#L51)（实际人类续轮宿主信号与自动确认）；[v5_interactive_completion_requires_declared_file_change](https://github.com/ora-space/desktop/blob/06b0384d6d634c14d5d3841b942368586dde4178/e2e/tests/desktop/core/session/tests/workflow_agent_completion/direct_evidence.rs#L201)（实际 Git 已跟踪文件未修改时返回精确 FileUnchanged blocker 和路径，修改后正常完成） | `Covered` |
| `interactive: true` 与 `foreach`/`while` 容器内配置 `failureBlock` 在 v5 前后端被拒绝（历史门禁） | [parses_failure_block_without_downgrading_older_completion_fields](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/application/src/workflow_run/engine/agent_config.rs#L731)（交互拒绝）；[task_verdict_rejects_gate_in_loop_and_foreach_members](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/application/src/workflow_run/engine/loop_graph/tests.rs#L32)（后端两类容器）；[requires v5 and an automatic Agent for a task verdict](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/packages/workflow-mock/tests/agent-completion.test.ts#L172)；[preserves the v4 declarations in v5 and selects v4 when the gate is removed](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/packages/workflow-mock/tests/agent-completion.test.ts#L229)（前端 `parentId` / `containerId` 导入校验） | `Covered` |

### 决策依据

[自动 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261216-agent-task-verdict-blocking.md) D1、不变量 1、2。

## Isolated Host Verdict MCP Tool And Attempt Token Seal

### 风险

判定工具泄露到普通会话或未开启 `failureBlock` 的节点、污染插件 MCP 白名单或数据库 `sessions.host_capabilities` 约束，或旧 attempt/非法调用覆盖有效判定。

### 前置状态

- 自动 Agent 节点分别处于未开启 `failureBlock`、开启 `failureBlock` 正常初始化、以及宿主 MCP 初始化失败三种场景；
- 同一 attempt 内存在合法调用、参数非法/错误 token 调用，以及结算或取消后的迟到调用。

### 触发

启动自动节点会话、下发 prompt、调用 `ora_report_task_verdict` 与结算/取消 attempt。

### 必须成立

- 未配置 `failureBlock` 的自动 Agent 节点不注入 `ora_report_task_verdict`、不签发判定 token，行为与升级前完全一致；
- 开启 `failureBlock` 的自动节点会话仅在本次启动的内存 `session_mcp` 视图中以 `SessionHostCapabilities::WorkflowTaskVerdict` 暴露独立端点（仅返回 `ora_report_task_verdict`），持久化 `sessions.host_capabilities` 列保持 `'none'`，不修改 DB `CHECK` 约束；
- `ora_report_task_verdict` 不进入 `SessionMcpSelection::Explicit`，不污染插件 MCP 白名单与用户 `outputContract`；
- 宿主 MCP 初始化或注入失败按运行期基础设施故障报错走自动重试/失败，绝不伪装为 `missing`；
- 同一 attempt 内多次合法调用以最后一次为准；非法参数或错误 token 调用返回错误且不覆盖先前已接受的合法判定；
- attempt 结算、失败或超时时原子封存最终判定并撤销 token；整图取消提交时撤销该运行固定节点集合的 token，事务失败则保留。已取消节点的迟到回报和延迟注册一律拒绝，延迟物理发送不能产生有效 token；响应读取失败仍进入撤销及会话、脚本清理流程。

### 禁止结果

- 向数据库写入触发 `CHECK` 违例或旧二进制解码失败的新 `host_capabilities` 值；宿主 MCP 故障落入 `missing` 阻塞态；或非法/迟到调用篡改已接受判定。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 未配置 `failureBlock` 的自动 Agent 节点不注入 `ora_report_task_verdict` 且不签发判定 token | [task_verdict_host_capability_is_opt_in_and_runtime_only](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L367)（真实 ACP prompt 与 MCP server 日志均无 gate token / endpoint；开启时有） | `Covered` |
| `WorkflowTaskVerdict` 仅运行期生效、独立端点隔离且不持久化进 `sessions.host_capabilities` | [task_verdict_host_capability_is_opt_in_and_runtime_only](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L367)（真实 ACP 及 `sessions.host_capabilities=none`）；[task_verdict_endpoint_lists_only_its_own_tool](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/backend/src/workflow/run/interactive/completion_server.rs#L423)（两端点各列自身工具，互拒错误工具调用） | `Covered` |
| 宿主 MCP 初始化/注入失败 fail-fast 走运行期故障而不伪装为 `missing` | [task_verdict_missing_host_mcp_fails_fast_instead_of_parking](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/backend/src/workflow/run/executor/inactivity_tests.rs#L64)（宿主服务缺失，生产 driver 明确报告 Session 技术失败，经普通重试耗尽失败）；[task_verdict_provider_rejects_host_injection_as_session_failure](https://github.com/ora-space/desktop/blob/006404f265353ab37a7b5e8757acb4fe7df32ac2/e2e/tests/desktop/core/session/tests/workflow_agent_completion/remaining_evidence.rs#L337)（真实 ACP session/new 收到宿主判定工具后注入 provider 拒绝，普通技术重试耗尽、无 prompt 与 missing 停靠） | `Covered` |
| per-attempt token 绑定、多次合法覆盖、非法调用隔离与结算原子封存撤销 | [seals_only_the_latest_valid_verdict_for_the_current_physical_send](https://github.com/ora-space/desktop/blob/d68257c822f55cd5c87402299bef39b69dd75fd1/crates/backend/src/workflow/run/interactive/task_verdict.rs#L207)、[cancellation_retires_only_the_pinned_node_and_blocks_late_registration](https://github.com/ora-space/desktop/blob/d68257c822f55cd5c87402299bef39b69dd75fd1/crates/backend/src/workflow/run/interactive/task_verdict.rs#L247)（结算封存、取消隔离和迟到回报）；[timed_out_task_verdict_tokens_reject_late_mcp_calls](https://github.com/ora-space/desktop/blob/006404f265353ab37a7b5e8757acb4fe7df32ac2/e2e/tests/desktop/core/session/tests/workflow_agent_completion/remaining_evidence.rs#L165)（实际四次超时发送，第二次在途时上一 token 拒绝且当前 token 可被接受，终态四枚均 stale_attempt，最终错误确为无进展超时） | `Covered` |

### 决策依据

[自动 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261216-agent-task-verdict-blocking.md) D2、不变量 1、3、4。

## Verdict Blocking State Machine And Fail Closed Settlement

### 风险

任务未达标或模型漏报判定时下游被静默放行、候选产出提前污染变量池、引擎偷偷发起隐藏补问或自动重试，或阻塞节点误锁独立并行分支。

### 前置状态

- 工作流包含开启 `failureBlock` 的自动 Agent 节点（带下游节点）及独立并行分支；
- 分别构造正常回合（`EndTurn` / `MaxTokens` / `MaxTurnRequests`）下：判定 `passed == false`（含输出契约不满足）、未收到有效判定、判定 `passed == true` 且输出契约通过、判定 `passed == true` 但 `Structured` 输出契约失败。

### 触发

主回合收到 `PromptSessionEvent::Completed` 并进入 attempt 结算。

### 必须成立

- 结算前先停止会话释放进程资源，不追加隐藏收尾自检，也不对语义失败/缺失触发自动重试；
- `passed == false` 优先于 `outputContract` 失败，经 `park_node_run` 原子提交 `Running -> Pending`，写入 `payload.taskVerdict`（`status: "failed"`）与 `payload.blockedOutcome`，不写入下游可见变量池；
- 未收到有效判定按 Fail-Closed 经 `park_node_run` 进入 `Pending`，写入 `status: "missing"` 与 `payload.blockedOutcome`；
- `passed == true` 且输出契约通过时正常 `complete_node` 并派发下游；`passed == true` 但输出契约失败时走既有 `StructuredOutput` 技术失败路径；
- 节点进入阻塞态时，独立并行分支继续运行，`run.status` 保持 `Running`，不触发 `finish_run`。

### 禁止结果

- 缺判定或判定失败时静默推进下游；阻塞态候选产出提前写入变量池；或隐藏补问导致额外费用与输出覆盖。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| `EndTurn`/`MaxTokens`/`MaxTurnRequests` 下 `passed == false` 优先于输出契约失败并进入阻塞态 | [task_verdict_failed_with_invalid_output_cannot_be_forced](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L287)（正常回合）；[task_verdict_blocks_on_max_tokens_and_max_turn_requests](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L327)（另外两种结算原因，判定优先，候选非法且下游不派发） | `Covered` |
| 缺判定 Fail-Closed 进入 `missing` 阻塞态、无隐藏补问、无自动重试且不提前写变量池 | [task_verdict_missing_survives_restart_and_requires_explicit_force](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L109)（开启技术重试仍无历史失败与额外 `session/prompt`；阻塞期间候选变量未写入，重启保留） | `Covered` |
| `passed == true` 下输出契约通过正常推进、失败走 `StructuredOutput` 技术失败，且阻塞不影响并行分支 | [task_verdict_retries_current_node_and_then_runs_downstream](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L38)（通过后派发）；[task_verdict_pass_with_invalid_output_fails_normally](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L504)（合法判定但产出契约不符走 `structured_output`）；[task_verdict_parks_only_the_dependent_branch](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L414)（独立分支成功）；[task_verdict_independent_successor_dispatches_after_gate_parks](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/backend/src/workflow/run/transitions.rs#L625)（明确先停靠，再完成兄弟，其后继行进入 Running 并完成）；[task_verdict_retry_preserves_independent_in_flight_executor_dispatch](https://github.com/ora-space/desktop/blob/006404f265353ab37a7b5e8757acb4fe7df32ac2/crates/backend/src/workflow/run/task_verdict_evidence.rs#L12)（停靠后独立兄弟完成，RecordingExecutor 实际接收后继及兄弟输出变量；后继在途时重试门禁不重复派发或停止） | `Covered` |

### 决策依据

[自动 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261216-agent-task-verdict-blocking.md) D3、不变量 5、6、7。

## Blocked Node Retry Preserves Rollback Chain And Prompt Injection

### 风险

阻塞重试丢失该次尝试修改过的文件导致回滚链静默遗漏、丢失历史失败记录、误重跑上游节点，或忽略 `inject_last_failure` 开关与调试停稳栅栏。

### 前置状态

- 自动 Agent 节点处于 `Pending` 阻塞态，且 `payload.blockedOutcome.fileChanges` 包含文件修改记录；上游节点已 `Succeeded`，存在独立并行分支；
- 分别构造无活跃调试栅栏与存在 `stopping`/`stop_failed` 调试栅栏、以及 `inject_last_failure` 开启与关闭的场景。

### 触发

调用 `retryBlockedWorkflowNode({ runId, nodeRunId, additionalPrompt? })`。

### 必须成立

- 活跃调试栅栏存在时拒绝并返回 `workflow_debug_operation_active`；`nodeRunId` 过期或非阻塞行时返回 `WorkflowNodeNotAwaitingInput` 要求刷新；
- 事务内先以 `TaskVerdictFailed` / `TaskVerdictMissing`（`auto_retry() == false`、`inject_into_prompt() == true`）调用 `persist_failed_node_run` 结算为 `Failed`，并**将 `blockedOutcome.fileChanges` 写入 `NodeFailure.file_changes`（持久化到 `payload.file_changes`）**，随后软删旧行；
- 同一事务内新建全新 `nodeRunId` 的 `Running` 行：重置自动重试预算（`retry = 0`）、将刚软删的旧 `node_run_id` 追加进 `retry_chain` 延续回滚基线；
- 派发新会话时，上次判定失败摘要通过 `previous_failure` 注入并受 run 级 `inject_last_failure` 约束；用户显式输入的 `additionalPrompt` 作为 host-only 注入块独立生效、不受 `inject_last_failure` 抑制；
- 绝不修改上游 `Succeeded` 节点、不撤回上游变量、不中断并行分支；新尝试判定通过后正常推进下游。

### 禁止结果

- 结算为 `Failed` 时漏写 `blockedOutcome.fileChanges` 导致回滚链缺失；直接软删 `Pending` 导致历史失败列表丢失该尝试；或重跑上游已完成节点。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 活跃调试栅栏与过期 `nodeRunId` 拒绝校验 | [task_verdict_missing_survives_restart_and_requires_explicit_force](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L109)（活跃调试栅栏下 retry 返回 WorkflowDebugOperationActive，节点保持 Pending）；[task_verdict_retry_replaces_only_the_blocked_attempt](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/backend/src/workflow/run/operations/blocked_retry.rs#L71)（实际旧 retry ID 仓储返回 None）；[blocked_task_rejects_human_prompt_and_replaced_force_identity](https://github.com/ora-space/desktop/blob/f61172b2d169ea7e1393ce42e81dbaaf1fa9334e/e2e/tests/desktop/core/session/tests/workflow_agent_completion/remaining_evidence.rs#L9)（实际 retry 替换阻塞行后，公开 retryBlockedWorkflowNode 传旧 ID 返回 WorkflowNodeNotAwaitingInput，完整运行快照不变，当前阻塞行仍可正常放行） | `Covered` |
| 单事务先结 `Failed`（携带 `blockedOutcome.fileChanges` 进回滚链）再软删建新行、重置重试预算并延续 `retry_chain` | [task_verdict_retry_replaces_only_the_blocked_attempt](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/backend/src/workflow/run/operations/blocked_retry.rs#L71)（成功路径含结算回滚文件、历史、重试链、旧预算为 2，新行不携带自动重试标记）；[blocked_retry_insert_failure_preserves_attempt_and_retryability](https://github.com/ora-space/desktop/blob/31c448a7cf9fdb2a942ab66080bac254240790c7/e2e/tests/desktop/core/session/tests/workflow_agent_completion/direct_evidence.rs#L99)（真实 SQLite INSERT 故障，旧 Pending 行与整份运行读取快照一致，先前重试链保留；解除故障后可继续重试成功并延续两次尝试） | `Covered` |
| `previous_failure` 受 `inject_last_failure` 控制、`additionalPrompt` 独立注入且上游与并行分支隔离 | [task_verdict_retry_prompt_respects_failure_injection_switch](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L456)（真实 ACP prompt 日志，开关只影响 failure 摘要，补充提示词始终存在）；[task_verdict_retries_current_node_and_then_runs_downstream](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L38)（上游不重跑）；[task_verdict_parks_only_the_dependent_branch](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L414)（独立分支可继续）；[task_verdict_retry_replaces_only_the_blocked_attempt](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/backend/src/workflow/run/operations/blocked_retry.rs#L71)（补充提示词延续到技术重试）；[task_verdict_retry_preserves_independent_in_flight_executor_dispatch](https://github.com/ora-space/desktop/blob/006404f265353ab37a7b5e8757acb4fe7df32ac2/crates/backend/src/workflow/run/task_verdict_evidence.rs#L12)（先停靠再派发独立兄弟的真实后继，重试期间其状态与派发记录一致，后继可独立完成） | `Covered` |

### 决策依据

[自动 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261216-agent-task-verdict-blocking.md) D4.1、不变量 8。

## Force Completion Escape Hatch And Pending Interaction Guards

### 风险

用户通过普通聊天 prompt 或非 `force` 完成绕过阻塞门禁、携带不合法 `Structured` 输出被强制放行导致下游崩溃，或多窗口旧 `force` 请求放行新一轮未复核产出。

### 前置状态

- 自动 Agent 节点处于 `Pending` 阻塞态，分别构造 `blockedOutcome.outputContractSatisfied == true` 与 `false` 两种场景；
- 另构造用户发起重试生成新 `nodeRunId` 后，旧窗口仍持旧 `nodeRunId` 发起 `force` 请求的场景。

### 触发

调用 `begin_human_turn`（发送普通人类 prompt）或 `completeWorkflowNode`。

### 必须成立

- `begin_human_turn` 显式校验 `config.interactive == true`，拒绝一切针对非交互阻塞节点的普通人类 prompt（返回 `node_not_awaiting`）；
- `completeWorkflowNode` 面向阻塞自动节点时要求 `nodeRunId` 必填，并拒绝携带 `confirmInitialTurn: true` 或 `confirmAgentCompletion`（返回 `InvalidRequest`）；
- 非 `force` 完成请求一律拒绝并返回 `WorkflowNodeIncomplete`（列出 `task_verdict_failed` / `task_verdict_missing` blocker）；
- `force == true` 在无活跃调试栅栏、`nodeRunId` 匹配当前阻塞行且 `blockedOutcome.outputContractSatisfied == true` 时，按正常完成语义原子提交候选输出及变量、置节点为 `Succeeded`、写入 `payload.completion_forced` 审计（含对应 blocker），再派发下游；
- `outputContractSatisfied == false` 或 `nodeRunId` 已过期时拒绝 `force`。

### 禁止结果

- 普通 prompt 或非 `force` 请求绕过阻塞门禁；非法结构化输出经 `force` 流入变量池；或过期 `nodeRunId` 放行新一轮尝试。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| `begin_human_turn` 拒绝非交互阻塞节点的普通人类 prompt | [task_verdict_missing_survives_restart_and_requires_explicit_force](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L109)（普通人类 prompt 拒绝）；[blocked_task_rejects_human_prompt_and_replaced_force_identity](https://github.com/ora-space/desktop/blob/006404f265353ab37a7b5e8757acb4fe7df32ac2/e2e/tests/desktop/core/session/tests/workflow_agent_completion/remaining_evidence.rs#L9)（真实已绑定的自动阻塞 attempt 普通人类 prompt 返回 WorkflowNodeNotAwaitingInput，完整运行快照不变） | `Covered` |
| `completeWorkflowNode` 对阻塞自动节点的参数约束（`nodeRunId` 必填、拒 `confirm*`、非 `force` 返回 `WorkflowNodeIncomplete`）与过期 `nodeRunId` 拒绝 | [task_verdict_missing_survives_restart_and_requires_explicit_force](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L109)（缺 nodeRunId、confirm*、非 force 均断言具体错误；无效 nodeRunId 请求也拒绝）；[blocked_task_rejects_human_prompt_and_replaced_force_identity](https://github.com/ora-space/desktop/blob/006404f265353ab37a7b5e8757acb4fe7df32ac2/e2e/tests/desktop/core/session/tests/workflow_agent_completion/remaining_evidence.rs#L9)（被实际替换的旧 ID force 返回 WorkflowNodeNotAwaitingInput，当前阻塞行保持 Pending 并可独立放行） | `Covered` |
| `force` 放行校验 `outputContractSatisfied == true`、原子提交 `blockedOutcome` 与 `completion_forced` 审计 | [task_verdict_missing_survives_restart_and_requires_explicit_force](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L109)（候选输出及对应变量一致提交、审计，恢复下游）；[task_verdict_failed_with_invalid_output_cannot_be_forced](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L287)（无效产出拒绝）；[force_publishes_candidate_variables_status_and_audit_atomically](https://github.com/ora-space/desktop/blob/006404f265353ab37a7b5e8757acb4fe7df32ac2/e2e/tests/desktop/core/session/tests/workflow_agent_completion/remaining_evidence.rs#L100)（SQLite 注入 run 变量、节点状态、候选输出、审计四字段写失败，公开运行快照均完整回滚；独立 WAL 读快照跨提交仍旧，新快照同时可见候选、变量、Succeeded 和审计） | `Covered` |

### 决策依据

[自动 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261216-agent-task-verdict-blocking.md) D4.2、D5、不变量 6、8。

## Restart Recovery Cancellation And Parallel Failure Convergence

### 风险

重启后阻塞态被误判为孤儿失败，或并行在途重启、并行分支失败、阻塞态下取消整次运行时节点与运行状态未正确收敛。

### 前置状态

- 构造四种运行态：① 仅含阻塞自动节点（无其他 `Running` 行）重启；② 含阻塞自动节点与并行 `Running` 行同时重启；③ 运行中另一根作用域并行分支失败导致整图失败；④ 含阻塞自动节点的运行收到整次取消请求。

### 触发

应用重启 reconcile、并行分支失败与 `cancel_run` 取消整次运行。

### 必须成立

- 无其他在途 `Running` 行时，`is_awaiting_input` 识别阻塞自动节点并在重启后保留 `Pending` 阻塞态；
- 启动清理判定整图按 `InterruptedByRestart` 结算时，受影响的阻塞行随整图转为 `Failed`，候选文件变更与 checkpoint 保留，重复 sweep 不重复结算；根作用域并行分支失败导致整图失败时阻塞行同样转为 `Failed`；
- 阻塞态下取消整次运行时，`cancel_run` 同事务将阻塞中的自动节点 `Pending` 行置为 `Cancelled` 并保留 `blockedOutcome.fileChanges` 到 `payload.file_changes`；整图取消提交时撤销固定节点集合的 token，事务失败保留 token，响应读取失败仍执行清理，已取消节点不可迟到注册或回报。
- 当前 `Failed` 或 `Cancelled` 的阻塞行回滚规划在共享工作区存在检查点之后执行或同一毫秒完成的非控制兄弟节点、或存在历史重叠的其他运行时，拒绝危险的按节点回滚和整工作区检查点回滚；软删除其他运行的记录也不能绕过门禁。
- 当前参与回滚的失败或取消行含阻塞 Agent 判定时，恢复单元内部多个候选的规范化同路径若使用不同 checkpoint，且无法从严格非重叠执行区间确定先后，共用回滚规划拒绝按节点回滚，保留工作区内容、运行与节点记录、候选链及派发记录。不同路径、相同 checkpoint 标识或可证明先后的检查点不触发此门禁。
- 整体检查点回滚适用于普通和阻塞失败或取消节点。所选快照必须与各候选具有相同 checkpoint 标识、相同 Git tree，或具备严格先于候选开始的时间证据；已开始但基线无 checkpoint 的候选也要求该时间证据，其中独立的 `Start` / `Condition` / `Output` 非写控制节点免于排序；复合容器没有 checkpoint 时其控制成员仍需参与排序，防止重跑时保留其他成员的旧写入。重试链以首个尝试界定快照时间。无法证明时，预览和实际续跑均拒绝，即使提交旧有效确认也不得修改文件、Git refs/index、运行或节点记录、不得派发；不同路径同样适用整体模式门禁。

### 禁止结果

- 无在途 `Running` 行重启时阻塞行被误杀；或取消整次运行后阻塞行仍停留在 `Pending`。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 无在途 `Running` 行重启时 `is_awaiting_input` 保留阻塞态 | [task_verdict_missing_survives_restart_and_requires_explicit_force](https://github.com/ora-space/desktop/blob/eaac78e72704136d966e9c1657d79290d27cb9a3/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L104)、[orphan_restart_keeps_blocked_agent_without_interrupted_work](https://github.com/ora-space/desktop/blob/ffbc9b14662decc5aca0de562d2155ea0b8349e7/crates/backend/src/workflow/run/retry_rollback_tests.rs#L177)（sweep 前后节点及运行完全一致） | `Covered` |
| 存在并行 `Running` 行时重启，阻塞行随整图转为 `Failed` | [task_verdict_parked_with_interrupted_parallel_node_fails_on_boot](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/backend/src/workflow/run/recovery.rs#L333)（真实 SQLite boot sweep，两行与整图收敛、重复 sweep 幂等） | `Covered` |
| 启动清理判定整图 `InterruptedByRestart` 失败后，阻塞尝试的候选文件变更进入节点文件回滚链，且重复 sweep 无数据或状态漂移 | [orphan_restart_preserves_blocked_agent_candidate_files_for_rollback](https://github.com/ora-space/desktop/blob/ffbc9b14662decc5aca0de562d2155ea0b8349e7/crates/backend/src/workflow/run/retry_rollback_tests.rs#L95)（真实 SQLite、多阻塞行、失败类别、checkpoint、重复 sweep、真实 Git 新增/修改/删除文件按节点恢复） | `Covered` |
| 根作用域并行分支失败导致整图失败时，两种结算顺序下自动节点均随整图转为 `Failed`，候选文件变更写入 `payload.file_changes`，且失败后到达的判定不发阻塞通知 | [task_verdict_parallel_failure_converges_in_both_orders](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/backend/src/workflow/run/transitions.rs#L700) | `Covered` |
| 阻塞态下取消整次运行将阻塞行置为 `Cancelled` | [cancelling_blocked_agent_preserves_candidate_files_for_rollback](https://github.com/ora-space/desktop/blob/fee0c783e5f0caff302870b1070b3f8e0ab75583/crates/backend/src/workflow/run/retry_rollback_tests.rs#L474)、[cancelling_multiple_blocked_agents_preserves_each_attempt](https://github.com/ora-space/desktop/blob/fee0c783e5f0caff302870b1070b3f8e0ab75583/crates/backend/src/workflow/run/retry_rollback_tests.rs#L537)（包括重复取消及多个阻塞行） | `Covered` |
| 正在执行的 attempt 被取消后及时撤销 token | [cancellation_retires_task_verdict_after_successful_transaction](https://github.com/ora-space/desktop/blob/d68257c822f55cd5c87402299bef39b69dd75fd1/crates/backend/src/workflow/run/operations/tests.rs#L1340)、[cancellation_retires_only_the_pinned_node_and_blocks_late_registration](https://github.com/ora-space/desktop/blob/d68257c822f55cd5c87402299bef39b69dd75fd1/crates/backend/src/workflow/run/interactive/task_verdict.rs#L247)（事务失败保留 token、提交后响应读取失败仍撤销、延迟物理发送无法产生有效 token、延迟注册和迟到回报被拒绝、其他节点 token 仍有效） | `Covered` |
| 取消提交后即使响应读取失败，仍执行会话及脚本清理并结算清理栅栏 | [cancellation_retires_task_verdict_after_successful_transaction](https://github.com/ora-space/desktop/blob/d68257c822f55cd5c87402299bef39b69dd75fd1/crates/backend/src/workflow/run/operations/tests.rs#L1340)（直接断言清理栅栏恢复开放；实际会话和脚本进程树停止未直接覆盖） | `Partial` |
| 取消后回滚应包含阻塞尝试的候选文件变更 | [cancelling_blocked_agent_preserves_candidate_files_for_rollback](https://github.com/ora-space/desktop/blob/fee0c783e5f0caff302870b1070b3f8e0ab75583/crates/backend/src/workflow/run/retry_rollback_tests.rs#L474)、[cancelling_multiple_blocked_agents_preserves_each_attempt](https://github.com/ora-space/desktop/blob/fee0c783e5f0caff302870b1070b3f8e0ab75583/crates/backend/src/workflow/run/retry_rollback_tests.rs#L537)（真实工作区新增、修改、删除文件的按节点恢复与多阻塞行文件记录） | `Covered` |
| 取消后存在共享文件归属歧义时，不得回滚成功兄弟节点或其他运行的文件（含其他运行软删除之后） | [cancelled_blocked_agent_cannot_roll_back_successful_sibling_files](https://github.com/ora-space/desktop/blob/fee0c783e5f0caff302870b1070b3f8e0ab75583/crates/backend/src/workflow/run/retry_rollback_tests.rs#L575)、[cancelled_blocked_agent_cannot_roll_back_another_run_in_shared_workspace](https://github.com/ora-space/desktop/blob/fee0c783e5f0caff302870b1070b3f8e0ab75583/crates/backend/src/workflow/run/retry_rollback_tests.rs#L632)、[禁用回滚选项 UI](https://github.com/ora-space/desktop/blob/fee0c783e5f0caff302870b1070b3f8e0ab75583/packages/app-shell/src/features/workflow-run/resume-run-dialog.test.tsx#L231)（预览禁用、执行拒绝、成功文件保留、软删后两模式仍拒绝） | `Covered` |
| 重启失败或根作用域并行失败后，当前 `Failed` 阻塞行也经过归属歧义门禁，保护成功兄弟以及其他运行（含软删除历史）的文件 | [orphan_restart_cannot_roll_back_successful_sibling_files](https://github.com/ora-space/desktop/blob/ffbc9b14662decc5aca0de562d2155ea0b8349e7/crates/backend/src/workflow/run/retry_rollback_tests.rs#L199)、[parallel_failure_cannot_roll_back_successful_sibling_files](https://github.com/ora-space/desktop/blob/ffbc9b14662decc5aca0de562d2155ea0b8349e7/crates/backend/src/workflow/run/retry_rollback_tests.rs#L211)、[orphan_restart_cannot_roll_back_another_run_in_shared_workspace](https://github.com/ora-space/desktop/blob/ffbc9b14662decc5aca0de562d2155ea0b8349e7/crates/backend/src/workflow/run/retry_rollback_tests.rs#L281)（同毫秒成功兄弟、历史运行软删除、两种回滚均拒绝并保留文件） | `Covered` |
| 当前阻塞候选同路径、不同检查点、同毫秒逆序捕获时，预览禁用按节点回滚，共享回滚准备逻辑拒绝且工作区内容、节点及运行记录不变；不同路径对照正常恢复文件 | [overlapping_blocked_checkpoints_refuse_ambiguous_node_file_rollback](https://github.com/ora-space/desktop/blob/b6eacb12f4bd5cd0523f990e7ad9ca67c3cd7078/crates/backend/src/workflow/run/retry_rollback_tests.rs#L177)（真实 Git/SQLite、逆序捕获、重启结算，经 `apply_rollback` 验证拒绝及不同路径恢复） | `Covered` |
| 同毫秒逆序或开始时间不同但执行区间仍重叠、路径重叠时，生产续跑入口拒绝按节点回滚请求并且不派发 | [unordered_parallel_checkpoints_refuse_public_whole_rollback](https://github.com/ora-space/desktop/blob/a92123f292c201e061f3bbd04aab6fad8ec8a0e3/crates/backend/src/workflow/run/whole_checkpoint_order_tests.rs#L55)、[合法整体恢复派发正对照](https://github.com/ora-space/desktop/blob/a92123f292c201e061f3bbd04aab6fad8ec8a0e3/crates/backend/src/workflow/run/whole_checkpoint_order_tests.rs#L307)（真实 Git/SQLite、公开预览使用原有归属歧义原因、携带旧有效按节点确认的公开续跑拒绝；两份被测文件的 bytes、checkpoint refs、暂存条目和公开运行详情不变，所有节点尝试含实际软删历史逐列不变。[实际 Backend executor 入口](https://github.com/ora-space/desktop/blob/a92123f292c201e061f3bbd04aab6fad8ec8a0e3/crates/backend/src/workflow/run/executor.rs#L163) 当前同步调用计数为零，合法整体恢复计数为一且文件恢复原始 bytes） | `Covered` |
| 重叠候选使用相同 checkpoint 标识或可由严格非重叠执行区间证明先后时，该排序门禁允许；同内容不同标识且先后不明时保守拒绝 | [同标识与严格先后正对照](https://github.com/ora-space/desktop/blob/4be105795a9e42b0ad14f5a80c382821065e8bcb/crates/backend/src/workflow/run/rollback_tree_order_tests.rs#L177)、[不同标识同 tree 同毫秒边界](https://github.com/ora-space/desktop/blob/4be105795a9e42b0ad14f5a80c382821065e8bcb/crates/backend/src/workflow/run/rollback_tree_order_tests.rs#L215)（真实 Git/SQLite 共享预览与应用，同标识或严格先后恢复原字节；不同标识同 tree 保守拒绝按节点模式，暂存区及现状保留，整体模式仍恢复原字节） | `Covered` |
| 多个恢复候选的不同检查点无法证明先后时，整体检查点回滚不得恢复中间版本；同毫秒逆序、开始时间不同但区间重叠以及不同路径均拒绝 | [unordered_parallel_checkpoints_refuse_public_whole_rollback](https://github.com/ora-space/desktop/blob/d45a69339fa3838ae495a4b03ba348fe7354b3ba/crates/backend/src/workflow/run/whole_checkpoint_order_tests.rs#L39)、[共享准备层拒绝与不同路径按节点回滚对照](https://github.com/ora-space/desktop/blob/d45a69339fa3838ae495a4b03ba348fe7354b3ba/crates/backend/src/workflow/run/retry_rollback_tests.rs#L177)、[整体回滚禁用原因 UI](https://github.com/ora-space/desktop/blob/d45a69339fa3838ae495a4b03ba348fe7354b3ba/packages/app-shell/src/features/workflow-run/resume-run-dialog.test.tsx#L262)（真实 Git/SQLite，公开预览和携带旧有效确认的续跑拒绝，bytes、refs/index、运行及节点不变；不同路径仍可按节点回滚） | `Covered` |
| 整体检查点回滚拒绝发生在调度前，实际 Backend 不派发恢复执行 | [unordered_parallel_checkpoints_refuse_public_whole_rollback](https://github.com/ora-space/desktop/blob/a92123f292c201e061f3bbd04aab6fad8ec8a0e3/crates/backend/src/workflow/run/whole_checkpoint_order_tests.rs#L55)、[confirmed_public_rollback_reaches_real_dispatcher](https://github.com/ora-space/desktop/blob/a92123f292c201e061f3bbd04aab6fad8ec8a0e3/crates/backend/src/workflow/run/whole_checkpoint_order_tests.rs#L307)（真实 Git/SQLite，四种公开拒绝场景携带先前有效确认，两份被测文件的 bytes、checkpoint refs、暂存条目和公开运行详情不变，全部节点尝试含真实软删历史逐列不变；[真实 WorkflowRunNodeExecutor::dispatch 入口](https://github.com/ora-space/desktop/blob/a92123f292c201e061f3bbd04aab6fad8ec8a0e3/crates/backend/src/workflow/run/executor.rs#L163) 的测试线程计数均为零，合法整体恢复计数恰为一且文件原始 bytes 恢复） | `Covered` |
| 整体检查点回滚允许相同标识、不同标识同 Git tree 或可严格证明最早的快照；后续重试与候选重叠时可用首尝试结束时间证明先后 | [相同标识与严格先后](https://github.com/ora-space/desktop/blob/d45a69339fa3838ae495a4b03ba348fe7354b3ba/crates/backend/src/workflow/run/retry_rollback_tests.rs#L299)、[不同标识同 tree（普通及阻塞取消）](https://github.com/ora-space/desktop/blob/d45a69339fa3838ae495a4b03ba348fe7354b3ba/crates/backend/src/workflow/run/retry_rollback_tests.rs#L373)、[首尝试结束时间](https://github.com/ora-space/desktop/blob/d45a69339fa3838ae495a4b03ba348fe7354b3ba/crates/backend/src/workflow/run/retry_rollback_tests.rs#L476)（真实 Git/SQLite，经规划及 `apply_rollback` 恢复原版本） | `Covered` |
| 已开始但缺失 checkpoint 的候选无法证明顺序时，共享预览返回 `ambiguous_checkpoint_order`，共享应用逻辑拒绝且保留被测文件的内容 | [whole_checkpoint_refuses_unordered_started_candidate_without_checkpoint](https://github.com/ora-space/desktop/blob/d45a69339fa3838ae495a4b03ba348fe7354b3ba/crates/backend/src/workflow/run/retry_rollback_tests.rs#L434)（断言预览原因、`apply_rollback` 返回错误及 `f1.txt` 内容不变） | `Covered` |
| 已开始但缺失 checkpoint 的候选无法证明顺序时，公开续跑拒绝且保留 Git refs/index、运行及节点记录 | [unordered_parallel_checkpoints_refuse_public_whole_rollback](https://github.com/ora-space/desktop/blob/ea606bd2b5161f1d4176c1ee3cae6e5c7107357f/crates/backend/src/workflow/run/whole_checkpoint_order_tests.rs#L68)（真实 Git/SQLite，其余两个已记录 checkpoint 保持严格先后，只撤销缺 checkpoint 写入者的顺序证明。重新预览返回 `ambiguous_checkpoint_order`，携带旧有效确认的公开续跑拒绝，真实 executor 派发计数为零。两份被测文件的字节、全部 Git refs（含真实非 checkpoint tag）、暂存条目、公开运行详情、SQLite `workflow_runs` 原始行全部字段、所有节点尝试含真实软删历史逐列不变） | `Covered` |
| 复合恢复单元与其他候选之间的整体检查点排序，容器处于 `Cancelled` 且有 checkpoint 时使用已记录的容器基线，容器没有 checkpoint 时回退节点基线 | [composite_and_ordinary_checkpoint_order_controls_whole_restore](https://github.com/ora-space/desktop/blob/09d33bd42a9f1b85503bbcba1edcc3befb587419/crates/backend/src/workflow/run/iteration_tests/composite_checkpoint_order.rs#L40)（真实 Git/SQLite 迭代与外层普通 Agent 并行。容器自身 Cancelled 且有记录 checkpoint 的同 tree 与不同 tree 对照，分别经共享应用恢复原 bytes、排序歧义拒绝；无容器 checkpoint 时普通兄弟严格先行可恢复，parked Running owner 下子节点 checkpoint 回退且兄弟开始边界 101→100 后拒绝。两拒绝组均携带旧有效确认调用公开续跑，Git 文件字节、checkpoint refs、暂存条目及 SQLite run/node 记录不变） | `Covered` |
| 复合恢复单元的容器仍为 parked `Running` 且自身有 checkpoint 时，整体检查点排序仍须使用该容器基线 | [composite_and_ordinary_checkpoint_order_controls_whole_restore](https://github.com/ora-space/desktop/blob/f1e75b16f81a543cfa13298b5c2eb25fe860a8f8/crates/backend/src/workflow/run/iteration_tests/composite_checkpoint_order.rs#L43)（真实 Git/SQLite；终态 run 的容器仍为 `Running`，不在失败候选中，失败子节点归属该容器且子 checkpoint 的 tree 不同，直接断言整体选择已记录的容器 OID。普通 Agent 的基线同 tree 时共享应用恢复原始文件字节，异 tree 时公开预览返回 `ambiguous_checkpoint_order`、共享应用拒绝；使用旧确认公开续跑亦拒绝，保留被测文件字节、checkpoint refs、暂存条目和运行/节点记录。该冲突对照恢复普通节点的实际 checkpoint OID 时也改变了确认指纹） | `Covered` |
| 复合恢复单元缺少容器 checkpoint，且其控制成员参与失败恢复时仍须证明先后，防止使用已包含先前容器写入的快照重跑容器 | [missing_composite_checkpoint_keeps_control_member_in_whole_rollback_order](https://github.com/ora-space/desktop/blob/fd5cf3ba30bcb8ade227e0e647806c0da834dad1/crates/backend/src/workflow/run/control_checkpoint_tests.rs#L139)（真实迭代首轮写入、次轮 Condition 失败、外层 Agent 捕获包含旧写入的检查点并失败；公开预览和共享 apply 均拒绝，当前文件保留） | `Covered` |
| 不同 checkpoint 的 Git tree 读取失败且无法证明先后时，整体回滚拒绝；能证明严格先后时允许 | [whole_rollback_tree_lookup_failure_requires_proven_order](https://github.com/ora-space/desktop/blob/4be105795a9e42b0ad14f5a80c382821065e8bcb/crates/backend/src/workflow/run/rollback_tree_order_tests.rs#L106)（真实 Git 不可读取的等价 tree 对照、SQLite；共享预览/规划/apply 在歧义下拒绝且 bytes、暂存区/index、refs、运行与节点记录不变，严格先后正对照允许） | `Covered` |
| 独立非写控制节点无 checkpoint 的并行失败本身不应阻止安全的整体回滚，写入者与未知类型仍须证明先后 | [failed_condition_without_checkpoint_allows_parallel_agent_checkpoint_rollback](https://github.com/ora-space/desktop/blob/fd5cf3ba30bcb8ade227e0e647806c0da834dad1/crates/backend/src/workflow/run/control_checkpoint_tests.rs#L24)（真实引擎 Condition 与 Agent 同波失败、公开预览允许整体模式，真实 Git/SQLite 共享 apply 恢复原 bytes；持久化 Start/Output 类型对照放行，Script/Agent/未知类型无 checkpoint 时拒绝且文件不变） | `Covered` |

### 决策依据

[自动 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261216-agent-task-verdict-blocking.md) D5、不变量 7。

## Debug Editing Whitelist For Failure Block Criteria

### 风险

局部调试越权开启或删除 `failureBlock`，或调试重算错误地将软删的阻塞尝试写入历史失败尝试列表并污染 `previous_failure` 注入。

### 前置状态

- 构造已开启 `failureBlock` 与未开启 `failureBlock` 的自动 Agent 节点，分别处于运行中或阻塞态。

### 触发

经局部调试提交针对 `/agentConfig/failureBlock/criteria` 或 `/agentConfig/failureBlock` 的 patch 并触发局部重算。

### 必须成立

- 局部调试仅允许对已开启 `failureBlock` 的节点 `replace` `/agentConfig/failureBlock/criteria`，拒绝经局部调试开启或删除 `failureBlock`；
- 局部调试触发重算时直接软删当前阻塞 `Pending` 行（不结算为 `Failed`），该次被替换的阻塞尝试不进入历史失败尝试列表，也不触发 `previous_failure` 注入。

### 禁止结果

- 局部调试允许新增或删除 `failureBlock`；或调试重算的阻塞行污染历史失败尝试与 `previous_failure`。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 局部调试 `/agentConfig/failureBlock/criteria` 白名单边界（仅 `replace` 已有路径，不支持开启/删除） | [task_verdict_debug_patch_requires_existing_criteria_leaf](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/db/src/workflow_debug/configuration.rs#L453)（预览与记录重放仅可替换已有 leaf，拒对象开启/删除或不合法类型） | `Covered` |
| 局部调试重算直接软删阻塞 `Pending` 行，不入历史失败列表也不触发 `previous_failure` 注入 | [task_verdict_debug_recompute_retires_park_without_failure_history](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/backend/src/workflow/run/debug_tests.rs#L350)（生产协调器重算、旧行不可再读、没有可注入的历史失败、新 criteria、独立分支不再派发）；[debug_recompute_delivers_no_blocked_attempt_failure_prompt](https://github.com/ora-space/desktop/blob/31c448a7cf9fdb2a942ab66080bac254240790c7/e2e/tests/desktop/core/session/tests/workflow_agent_completion/direct_evidence.rs#L139)（开启失败注入，真实局部重算 ACP prompt 含修订后提示，排除旧判定失败原因和 previous attempt 块） | `Covered` |

### 决策依据

[自动 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261216-agent-task-verdict-blocking.md) D4.3、D6.2。

## Payload Only Projection And Privacy Safe Attention Notification

### 风险

运行视图读取投影触发会话或工作区额外 IO、混淆交互停靠与任务阻塞展示态，或桌面通知泄露失败原文、破坏去重规则与偏好开关边界。

### 前置状态

- 工作流包含因 `taskVerdict` 失败或缺失进入 `Pending` 阻塞态的自动 Agent 节点，并带有非空 `reason`、`unmetCriteria` 与候选输出。

### 触发

`park_node_run` 提交阻塞态触发通知发布，以及前端调用 `GetWorkflowRun` 读取运行投影。

### 必须成立

- `GetWorkflowRun` 仅解析持久化 `payload`，不读会话历史、不做模型调用、不做 workspace 扫描；run 级投影仍为等待处理（`AwaitingInput`），节点级通过 `projectNodeStatus` 投影为 `task_blocked`；
- `AttentionKind::NodeTaskBlocked` 仅在 `park_node_run` 落盘提交后发出，去重 key 为 `node:{node_run_id}:task_blocked`，受「工作流等待参与」开关控制。通知标题为运行名称（不可用时回退为默认标题），正文从冻结图读取用户配置的节点标题；标题缺失、空白或不可读时采用通用阻塞文案。同一运行的多个节点分别通知，点击定位对应节点；通知绝不携带 `reason`、`unmetCriteria` 或模型输出文本。

### 禁止结果

- `GetWorkflowRun` 触发会话/模型/workspace 扫描；阻塞自动节点在节点级被投影为 `awaiting_input`；或桌面通知事实/toast 携带判定失败原文。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| `GetWorkflowRun` 纯 `payload` 投影（run 级 `AwaitingInput` / 节点级 `task_blocked`） | [task_verdict_missing_survives_restart_and_requires_explicit_force](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L109)（历史文件暂不可用时投影一致，阻塞与变量值）；[projects only pending failed or missing task verdicts as task_blocked](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/packages/workflow-runtime/src/run-projection.test.ts#L51)（节点级纯状态派生，运行级保持 awaiting_input）；[blocked_task_projection_survives_missing_workspace_and_agent_catalog](https://github.com/ora-space/desktop/blob/006404f265353ab37a7b5e8757acb4fe7df32ac2/e2e/tests/desktop/core/session/tests/workflow_agent_completion/remaining_evidence.rs#L375)（真实工作区目录暂不可用、agent 定义表查询故障时投影完全一致，实际 ACP 调用记录无变化）；[blocked_task_get_reads_only_run_storage](https://github.com/ora-space/desktop/blob/961767ba5400d50e4c9372830965eca575115983/e2e/tests/desktop/core/session/tests/workflow_agent_completion/io_evidence.rs#L185)（真实阻塞、完成的公开 GetWorkflowRun 只读取允许的 SQLite 表列；共享模型发现尝试计数与 provider/ACP 记录无变化；Linux CI 的 strace 直接断言工作区及会话历史零访问，覆盖失败路径、已打开描述符及 mmap，正对照实际读取、忽略失败与排队发现均可观察；Windows 验证 SQLite 与模型调用） | `Covered` |
| `AttentionKind::NodeTaskBlocked` 经 `park_node_run` 落盘后发布、去重 key `node:{node_run_id}:task_blocked`、受「工作流等待参与」开关控制；按节点命名、回退和导航，无隐私泄露 | [task_verdict_parallel_failure_converges_in_both_orders](https://github.com/ora-space/desktop/blob/eaac78e72704136d966e9c1657d79290d27cb9a3/crates/backend/src/workflow/run/transitions.rs#L625)（通知次数与迟到停靠）；[uses a blocked node's configured name and falls back for blank or missing names](https://github.com/ora-space/desktop/blob/01531d37280ebf177f77019c98c9e9aae3f6feed/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L399)（双语、冻结图有名与缺名回退）；[presents distinct blocked nodes without leaking verdict content and opens the correct node](https://github.com/ora-space/desktop/blob/01531d37280ebf177f77019c98c9e9aae3f6feed/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L448)（同一运行多节点、前端去重、系统通知及导航、隐私）；[silences blocked notifications with the master or workflow-awaiting preference](https://github.com/ora-space/desktop/blob/01531d37280ebf177f77019c98c9e9aae3f6feed/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L541)（总开关与类别偏好）；[task_verdict_parallel_failure_converges_in_both_orders](https://github.com/ora-space/desktop/blob/f224e60f5c80d9d6a8f50a5c17748f01cea20657/crates/backend/src/workflow/run/transitions.rs#L700)（精确后台去重 key、提交后 fact、晚到回报不通知）；[falls back when a blocked node's frozen run detail cannot be read and still navigates](https://github.com/ora-space/desktop/blob/006404f265353ab37a7b5e8757acb4fe7df32ac2/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L448)（整体冻结运行详情读取失败时显示通用标题与文案，目标保持正确节点，恢复读取后实际点击可导航） | `Covered` |

### 决策依据

[自动 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261216-agent-task-verdict-blocking.md) D5、D6、不变量 9、10。
