# 交互式 Agent 节点任务未达标时阻塞工作流

本文件是[交互式 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261221-interactive-agent-task-verdict-blocking.md)的核心用例。ADR 为 `implemented`。桌面代表性证据固定到 [实际主线合并版本 ec13c791f](https://github.com/ora-space/desktop/commit/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046)。证据状态按各验证义务的直接覆盖范围登记，旧客户端与 Cloud 版本门禁只核对源码。

## Interactive Verdict Configuration And Version Order Gate

### 风险

低版本客户端静默丢弃 `failureBlock` 导致未判定回合被放行；`end_turn` 遗留节点或复合容器内配置交互式 `failureBlock` 破坏既有完成语义；v7 在 v6 产品落地前提前占用版本，破坏「新版本是前一版本超集」与按序取号；编辑器静默改变完成策略。

### 前置状态

- 外层平图交互式 Agent 节点（`interactive: true`），分别构造 `completionSignal: "agent"`、`"end_turn"` 与缺省三种策略；
- 分别携带 `failureBlock` 与不携带的节点；携带空或超长 `criteria` 的图；
- `foreach` / `while` 容器内的交互式与自动 Agent 节点；
- 同时包含 v4/v5/v6 字段（`completion`、`completionSignal`、`autoAcceptAgentCompletion`、`failureBlock`、`handoff` 组合）并设 `schemaVersion: 7` 的图；
- 交接说明 v6 产品实现尚未合并到 Desktop main 的基线与已合并 v6 的基线。

### 触发

图保存、导入/交换校验、启动解析；编辑器在交互式节点上切换「任务未达标时阻塞工作流」开关与「成功判定标准」输入；提交携带交互式 `failureBlock` 的图。

### 必须成立

- 未配置 `failureBlock`（缺省或 `null`）的交互式节点行为、版本号与停靠类别不变，不受新版本门槛约束；
- 携带非空 `failureBlock` 的交互式节点必须显式 `completionSignal: "agent"`：`end_turn` 或缺失策略被拒绝；
- 携带非空 `failureBlock` 的交互式节点要求 `agentConfig.schemaVersion >= 7`；`schemaVersion < 7` 被拒绝；自动节点 `failureBlock` 仍允许 `>= 5`；
- `criteria` 去首尾空白后为空或超过 4000 字符、`failureBlock` 带未知字段、位于 `foreach` / `while` 容器内均被拒绝；
- `schemaVersion: 7` 下既有 v4/v5/v6 字段继续按原语义合法，含 `handoff: true` 与 `failureBlock` 的节点同时有效；v7 在交接说明 v6 产品实现合并到 Desktop main 之后放开；
- 编辑器复用自动节点文案；在 `end_turn` 节点打开开关会写 `completionSignal: "agent"` 与版本 7，并明确提示完成策略已改为 `agent`；关闭开关只移除 `failureBlock`，保留 `completionSignal: "agent"` 不自动改回 `end_turn`；容器内灰显禁用；
- 旧版 Desktop（最高支持 v5 或 v6）、正式 Cloud 与 `v2-server` 按既有版本门禁拒绝合法的 v7 图（fail-closed）；Rust 校验、`workflow-mock`、`workflow-runtime`、导入/交换校验与序列化一致。

### 禁止结果

- 低版本或旧客户端静默丢弃 `failureBlock` 后继续执行；`end_turn` 或容器内节点带着 `failureBlock` 通过校验；关闭开关后静默把完成策略改回 `end_turn`；在 v6 未落地时先合并 v7 实现或发出 v7 图。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 交互式 `failureBlock` 配置形状、`criteria` 合法性（非空、长度上限、拒绝未知字段）、仅 `completionSignal: agent` 允许、容器内拒绝 | [interactive_verdict_requires_v7_and_agent_signal](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/application/src/workflow_run/engine/agent_config.rs#L857)；[requires v7 and an explicit agent signal for interactive task verdicts](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/workflow-mock/tests/agent-completion.test.ts#L204)；仅直接覆盖信号与版本矩阵，容器、criteria 各边界沿用共享校验，未同时组合全部输入 | `Partial` |
| `agentConfig.schemaVersion: 7` 超集兼容（v4/v5/v6 字段与 `handoff` 共存）、交互式要求 `>= 7`、自动节点仍 `>= 5`、低版本拒绝 | [interactive_verdict_requires_v7_and_agent_signal](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/application/src/workflow_run/engine/agent_config.rs#L857)；[parses_failure_block_without_downgrading_older_completion_fields](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/application/src/workflow_run/engine/agent_config.rs#L785)；[requires v7 and an explicit agent signal for interactive task verdicts](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/workflow-mock/tests/agent-completion.test.ts#L204)；[interactive_verdict_real_mcp_tokens_are_isolated_and_cancelled_together](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L263) | `Covered` |
| 版本次序：v6 产品落地后才放开 v7，实际版本与 ADR 一致 | [v6 产品 #1076](https://github.com/ora-space/desktop/pull/1076) 先合入 48814a5a7；[v7 产品 #1078](https://github.com/ora-space/desktop/pull/1078) 后合入 ec13c791f；实际占用版本 7 | `Covered` |
| 编辑器开关提示完成策略切换、开启写 `agent` + 版本 7、关闭只移除 `failureBlock` 并保留 `agent`、版本回落；mock / runtime / 导入交换校验与 Rust 一致 | [enables interactive verdicts with an explicit agent signal and preserves handoff on removal](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/app-shell/src/features/workflow-editor/workflow-agent-completion-fields.test.tsx#L94)；[requires v7 and an explicit agent signal for interactive task verdicts](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/workflow-mock/tests/agent-completion.test.ts#L204)；[interactive_verdict_requires_v7_and_agent_signal](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/application/src/workflow_run/engine/agent_config.rs#L857)；编辑器与图校验有直接证据，未独立覆盖所有导入/交换与 runtime 的组合 | `Partial` |
| 旧版 Desktop、Cloud 与 `v2-server` 拒绝 v7 图（fail-closed） | [v6 Desktop 基线](https://github.com/ora-space/desktop/blob/48814a5a7e29991dcd86bb3da6daa6eefc4e260f/crates/application/src/workflow_run/engine/agent_config.rs)；[Cloud](https://github.com/ora-space/cloud/blob/8e7943eeb18f95b54a21829a1e545fd1220df7c6/internal/core/workflow_graph.go)、[v2-server](https://github.com/ora-space/cloud/blob/8e7943eeb18f95b54a21829a1e545fd1220df7c6/v2-server/internal/workflow/completion.go) 版本门禁源码，未重编旧客户端或执行 Cloud | `Partial` |

### 决策依据

[交互式 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261221-interactive-agent-task-verdict-blocking.md) D1、不变量 1、2、10。`foreach`/`while` 容器内交互式 Agent 及其 `failureBlock` 已由后续[循环内交互式 Agent 决策](../../../../decisions/desktop/core/workflow/20261222-scoped-interactive-agent-completion.md)（`v9`、`implemented`）承接，核心验证义务见[循环内交互式 Agent 用例](scoped-interactive-agent-completion.md)；本用例保持 v7 根级交互门禁的既有边界。

## Composable Host Capability Set And Isolated Verdict Endpoints

### 风险

单值能力覆盖 `workflow_completion` 或 `workflow_handoff`，同一节点同时开启 `handoff` 与 `failureBlock` 时丢失工具；降级迁移保留 `workflow_completion` 使旧二进制在没有判定端点时可普通完成（fail-open）；判定工具泄露到普通会话或污染插件 MCP 白名单；不同工具的 token 混用或旧 token 覆盖新尝试；不支持 HTTP MCP 的 Agent 被误记为 `task_verdict_missing`。

### 前置状态

- 交互式 Agent 节点分别处于：未开 `failureBlock` 且未开 `handoff`、开 `failureBlock` 未开 `handoff`、同时开 `failureBlock` 与 `handoff`、开 `handoff` 未开 `failureBlock`；
- 自动 Agent 节点开启 `failureBlock`（含同时开启 `handoff`）；
- `sessions.host_capabilities` 既有旧行取值为 `'none'`、`'workflow_completion'`、`'workflow_handoff'`、`'workflow_completion,workflow_handoff'`；
- 连接声明 `http_mcp_supported == false` 的 Agent，以及宿主 MCP 初始化/注入失败的场景；
- 同一 attempt 内合法调用、非法参数/错误 token、跨工具 token 调用，以及结算/取消后的迟到调用。

### 触发

创建或懒恢复交互式会话、下发 prompt 物理发送与重发、调用 `ora_report_task_verdict` / `ora_complete_workflow_step` / `ora_submit_node_handoff`、park 封存、取消运行、数据库迁移与降级迁移。

### 必须成立

- `SessionHostCapabilities` 是三成员（`workflow_completion`、`workflow_handoff`、`workflow_task_verdict`）的可组合集合；规范编码固定顺序、无空格、逗号分隔、空集 `'none'`；数据库 `CHECK` 接受全部八个合法取值，既有四种取值语义与旧行读取不变；
- 交互式开启 `failureBlock` 的会话持久化 `'workflow_completion,workflow_task_verdict'`（同时 `handoff: true` 时 `'workflow_completion,workflow_handoff,workflow_task_verdict'`），重启懒恢复后仍同时注入完成与判定（及交接）工具；
- 自动节点开启 `failureBlock` 只把 `workflow_task_verdict` 加入运行期内存视图，DB 列仍记 `'none'`；交互式未开 `failureBlock` 的组合保持交接说明 ADR 的既有取值；
- 三个端点 `/mcp/{token}`、`/mcp/verdict/{token}`、`/mcp/handoff/{token}` 各自 `tools/list` 只含本成员工具，互不暴露；工具不进入 `SessionMcpSelection::Explicit`、冻结图 `mcps`、插件 MCP 白名单或用户 `outputContract`；
- 每次物理发送分别为可用宿主工具签发绑定同一 `(nodeRunId, attemptId)` 的独立 per-attempt token，互不通用；重发撤销并重签；park 时原子封存最终判定与绑定并撤销全部 token；迟到、旧 attempt、已取消或离开 `Pending`/`Running` 的调用返回 `stale_attempt` / `not_awaiting`，不覆盖已接受判定；
- 取消与判定回报、attempt 注册由同一判定存储锁串行化，取消事务提交后撤销 token，失败则保留；
- 宿主 MCP 初始化或注入失败按运行期基础设施故障处理，不伪装为 `missing`；
- 降级迁移：任何含 `workflow_task_verdict` 的组合归一为 `'none'`；不含该成员时沿用交接说明 ADR 的映射（含 `workflow_completion` → `'workflow_completion'`，仅 `workflow_handoff` → `'none'`）；旧二进制读到未经降级的未知取值时 fail-closed；
- 不支持 HTTP MCP 的 Agent 不做事前能力探测；没有有效完成信号，停在 `agent_signal_pending`（首轮叠加 `turn_unconfirmed`），不进入判定分支、不产生 `task_verdict_missing`。

### 禁止结果

- 数据库写入触发 `CHECK` 违例或旧二进制解码失败的取值；同一节点同时开启 `handoff` 与 `failureBlock` 时任一工具丢失；跨工具 token 被接受；旧/迟到调用篡改已接受判定；降级后保留完成能力导致判定被绕过；不支持 HTTP MCP 的 Agent 落在 `task_verdict_missing`。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 可组合集合规范编码、迁移 `CHECK` 接受三成员全部子集、旧行读取不变 | [session_host_capabilities_compose_and_round_trip](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/domain/src/tests.rs#L395)；[all_capability_sets_round_trip_and_verdict_downgrade_fails_closed](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/db/src/migration/schema/schema_v0038.rs#L79) | `Covered` |
| 交互式 `workflow_completion,workflow_task_verdict` 与 `workflow_completion,workflow_handoff,workflow_task_verdict` 持久化、重启恢复后三类端点均可用；自动节点仍不持久化（DB `'none'`） | [interactive_verdict_declared_file_change_expires_after_restart](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L165)；[task_verdict_host_capability_is_opt_in_and_runtime_only](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L370) | `Covered` |
| 三端点各只列自身工具、互拒错误工具调用，且不进入 `Explicit` / 插件白名单 / `outputContract` | [interactive_verdict_real_mcp_tokens_are_isolated_and_cancelled_together](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L263)；[task_verdict_host_capability_is_opt_in_and_runtime_only](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/task_verdict.rs#L370)；端点隔离直接覆盖；未逐一验证所有外部选择与输出契约排除路径 | `Partial` |
| 判定、完成、交接 token 独立签发/轮换/封存/撤销；非法、旧 attempt、跨工具、取消与迟到调用均拒绝且不覆盖 | [interactive_verdict_real_mcp_tokens_are_isolated_and_cancelled_together](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L263)；[combined_instruction_renews_both_tools_together](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/interactive/task_verdict.rs#L579)；[seals_only_the_latest_valid_verdict_for_the_current_physical_send](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/interactive/task_verdict.rs#L633)；[cancellation_retires_task_verdict_after_successful_transaction](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/operations/tests.rs#L1340) | `Covered` |
| 宿主 MCP 初始化/注入失败走运行期故障；`http_mcp_supported == false` 停在 `agent_signal_pending` 而非 `task_verdict_missing` | [interactive_verdict_only_consumes_a_normally_ended_signaled_turn](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L109)；[task_verdict_provider_rejects_host_injection_as_session_failure](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/remaining_evidence.rs#L363)；不支持 HTTP MCP 的交互路径实测，注入失败由共用宿主测试证明较低层规则 | `Partial` |
| 降级迁移：含 `workflow_task_verdict` 一律 `'none'`，其余按交接说明映射；旧二进制未知取值 fail-closed | [all_capability_sets_round_trip_and_verdict_downgrade_fails_closed](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/db/src/migration/schema/schema_v0038.rs#L79)；降级全部八种取值有直接证据；未运行旧版二进制解码 | `Partial` |

### 决策依据

[交互式 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261221-interactive-agent-task-verdict-blocking.md) D2、不变量 3、4、10；[节点间交接说明](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D2.4。

## Verdict Consumption Blockers And Fail Closed Gate

### 风险

缺判定或判定失败时节点被普通确认或自动接受放行；没有完成信号（含只报了 `passed: false` 的普通问答）被误判为未达标阻塞或通知；截断被误当正常结束消费判定；判定通过绕过输出契约或文件门禁；首轮有信号且判定未达标时没有合法放行请求。

### 前置状态

- 开启 `failureBlock` 且 `completionSignal: "agent"` 的交互式节点，带下游节点与独立并行分支；
- 分别构造 `EndTurn` 正常结束 + 有效完成信号下的最终判定 `passed: true` / `passed: false` / 无合法判定；
- `EndTurn` 但无完成信号（Agent 提问、只提交了 `passed: false`、不支持工具调用）；`MaxTokens` / `MaxTurnRequests` 截断、`Cancelled`、`Refusal`、未知 stop reason 等异常停靠；
- 判定 `passed: false` 与 `Structured` 输出契约失败、`completion.files` 缺失或未变更并存；`passed: true` 与输出/文件校验失败并存；
- 节点配置 `autoAcceptAgentCompletion: true` 与 `false`；首轮有信号且判定失败/缺失，以及首轮有信号但判定通过。

### 触发

交互式回合正常结束并 park；人类完成请求（普通完成、`confirmAgentCompletion`、`confirmInitialTurn`、显式 `force`、首轮 `confirmInitialTurn` + `force`）；自动接受在 park 后的内部完成尝试。

### 必须成立

- 判定只在有效完成信号绑定本轮且回合以 `EndTurn` 正常结束时消费：`passed: true` 且绑定一致时不新增判定 blocker，按既有门禁确认或自动接受后完成并展示判定摘要；`passed: false` → `task_verdict_failed`；未收到合法判定 → `task_verdict_missing`（Fail-Closed，无隐藏补问、无隐藏重试）；
- 无完成信号回合不追加判定 blocker：仍为 `agent_signal_pending`（首轮叠加 `turn_unconfirmed`），按普通等待处理、不发任务阻塞通知；此时即使 Agent 提交过 `passed: false`，其 `reason`、`unmetCriteria` 也被丢弃，不持久化、不展示、不被后续回合复用；
- 异常停靠（含 `MaxTokens` / `MaxTurnRequests` 的 `turn_truncated`）不消费判定、不写入 `taskVerdict`，保持既有异常 blocker 与卡片动作；这一点与自动节点不同；
- 已封存判定但输出契约、文件或 digest 校验失败时既有 blocker 照常生效，判定通过不绕过；
- 判定 blocker（失败、缺失、过期）不能被普通完成、`confirmAgentCompletion` 或 `confirmInitialTurn` 解除；`WorkflowNodeIncomplete` 列出完整有效 blockers；
- `autoAcceptAgentCompletion: true` 时自动接受仍走同一门禁，被判定 blocker 拒绝后保持 `Pending`、不重试、不写 `completion_forced`；
- `force` 放行：覆盖判定 blocker 与其它可覆盖 blocker，写完整 `completion_forced`（`by: "human"`、实际覆盖的完整有效 blocker 集合、`stop_cause`）；有信号时保留 `agentSignal`、`confirmation: null`、`requester: "agent"`；无信号时为 `requester: "human"`；`force` 不要求输出契约合法，结构化失败时保留 raw output、不写 `structured_output`，下游引用按变量缺失报错；
- 首轮有有效信号且有效 blocker 集合含判定 blocker 时，同一请求带 `confirmInitialTurn: true` 与 `force: true` 成立：`confirmInitialTurn` 解除 `turn_unconfirmed`，`force` 覆盖 `agent_confirmation_pending` 与判定 blocker，审计记录覆盖的 blockers（不含 `turn_unconfirmed`）与 `stop_cause`，`confirmation: null`、保留 `agentSignal`、`requester: "agent"`；
- 首轮有信号但判定通过且未过期（无判定 blocker）时，`confirmInitialTurn` + `force` 返回 `invalid_request`；首轮无信号时的 `confirmInitialTurn` + `force` 既有语义不变；首轮只带 `force` 仍被 `turn_unconfirmed` 拒绝。

### 禁止结果

- 缺判定或判定失败时静默完成或自动接受并派发下游；无完成信号的 `passed: false` 被持久化、展示或触发阻塞通知；截断回合消费判定；判定通过绕过输出契约/文件门禁；首轮有信号且判定未达标时没有任何合法放行请求，或 `force` 因输出契约被拒；首轮有信号且判定通过时用 `force` 代替人工确认。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| `EndTurn` + 有效信号下 `passed: true` / `false` / 缺失三态的 park 快照、blocker、`Pending` 停靠与下游不派发；无隐藏补问/重试 | [interactive_verdict_failure_continues_the_same_session_and_auto_accepts_a_pass](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L47)；[interactive_verdict_missing_first_turn_requires_audited_force](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L79)；[局部调试时的 prompt 次数](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L393) 直接覆盖失败判定；判定缺失是否发生隐藏补问尚无直接断言 | `Partial` |
| 无完成信号（含只报 `passed: false`）按普通等待、不阻塞不通知且判定原因丢弃；`MaxTokens` / `MaxTurnRequests` 截断为 `turn_truncated` 不消费判定 | [interactive_verdict_only_consumes_a_normally_ended_signaled_turn](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L109)；直接验证不消费与停靠 blocker，未单独断言普通问答通知总数 | `Partial` |
| 判定失败与 `Structured` 输出失败、文件 blocker 并存；判定通过不绕过输出/文件门禁 | [interactive_verdict_force_covers_structured_invalid_with_a_failed_report](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L227)；[interactive_verdict_pass_does_not_override_output_or_file_gate](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L526)；判定失败与结构化输出不合法并存有直接证据，文件 blocker 仅测试与通过判定并存，未验证判定失败与文件 blocker 并存 | `Partial` |
| 普通完成、`confirmAgentCompletion`、`confirmInitialTurn` 均不能解除判定 blocker；自动接受被拒保持 `Pending`、不重试、不写 `completion_forced` | [interactive_verdict_failure_continues_the_same_session_and_auto_accepts_a_pass](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L47)；[interactive_verdict_missing_first_turn_requires_audited_force](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L79)；[interactive_verdict_expired_force_records_live_blocker](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L494)；正常确认和内部自动接受有实测，未逐项独立断言所有请求形状与无重试审计 | `Partial` |
| `force` 覆盖判定 blocker 与 `structured_invalid`：raw output 保留、不写 `structured_output`、完整 `completion_forced` 审计与 requester/confirmation/agentSignal 形状 | [interactive_verdict_force_covers_structured_invalid_with_a_failed_report](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L227)；[interactive_verdict_missing_first_turn_requires_audited_force](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L79)；[interactive_verdict_expired_force_records_live_blocker](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L494) | `Covered` |
| 首轮有信号且判定未达标时 `confirmInitialTurn` + `force` 放行并写审计；首轮有信号但无判定 blocker 时返回 `invalid_request`；首轮无信号既有规则不变 | [interactive_verdict_missing_first_turn_requires_audited_force](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L79)；[interactive_verdict_pass_does_not_override_output_or_file_gate](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L526)；首轮判定缺失与普通门禁直接实测；[重启用例的首轮组合放行](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L181) 只断言有效首轮判定拒绝组合请求，未断言 invalid_request 或每一种无信号组合 | `Partial` |

### 决策依据

[交互式 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261221-interactive-agent-task-verdict-blocking.md) D3、D4、不变量 5–7；[交互式节点显式完成信号](../../../../decisions/desktop/core/workflow/20261110-agent-completion-signal.md) D3–D6；[首轮确认与异常停靠](../../../../decisions/desktop/core/workflow/20261102-first-turn-confirmation.md) D2–D5。

## Verdict Binding To Output And Declared Artifacts Expires On Drift

### 风险

判定通过后、确认前用户手工改动产出物，旧通过判定仍放行新内容；声明文件观察不完整或读取失败被当成一致；过期结果被普通确认绕过。

### 前置状态

- 开启 `failureBlock` 的交互式节点，`passed: true` 判定在本轮 park 封存；
- 分别声明 `completion.files`（含忽略文件、通配匹配、`mustChange`）与不声明任何文件；
- 封存后分别发生：助手文本变化（`turnKey` 不变）、声明文件内容被修改、声明匹配路径被新增或删除、声明文件被删除、观察因读取失败、不可规范路径或摘要确实缺失而不完整、声明文件未变化；
- 未声明文件在判定通过后被改动。

### 触发

park 时封存判定绑定；人类完成请求与自动接受进入 `prepare_completion` 复核产出物绑定；用户继续当前步骤开启新回合。

### 必须成立

- 被接受的判定（`passed` / `failed`）封存时同时记录 `turnKey`、`outputDigest` 与 `declaredFiles`（`completion.files` 每条声明在结算时的完整观察：匹配规范相对路径集合、每路径存在性与内容摘要，区分可靠不存在与观测失败），随 `payload.completion.taskVerdict` 持久化；
- 完成时与既有 `declared_file_blockers` 共用同一次完整观察复核：路径集合、存在性、内容摘要任一不一致，或任一侧观察不完整/不可用，即判定过期，追加 live blocker `task_verdict_expired`；
- 过期 blocker 不写入快照，`taskVerdict.status` 保留 `passed`；`taskVerdict.outputDigest` 与快照不一致视为过期，快照与重算助手文本不一致仍返回既有 `WorkflowNodeOutputChanged`；
- `task_verdict_expired` 阻止普通完成、`confirmAgentCompletion` 与 `confirmInitialTurn`，返回 `WorkflowNodeIncomplete` 并列出过期 blocker；用户可继续当前步骤让新回合重新判定，或用 `force` 放行并写 `completion_forced` 审计；
- 绑定一致时正常按既有门禁确认或自动接受；未声明 `completion.files` 时只绑定 `outputDigest`，未声明文件的改动不影响判定；
- 新回合的 park 覆盖旧快照与旧绑定，旧判定与旧绑定不能复用；`failed` / `missing` 判定不另加过期 blocker。

### 禁止结果

- 判定通过后声明文件被改动、增删或观察失败，普通确认仍成功放行；用两个空集合或两侧不完整观察证明一致；把过期状态写回快照覆盖 park 事实 `passed`；未声明文件的改动被宣称为已检测。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 封存记录 `turnKey`、`outputDigest` 与声明文件完整观察（路径、存在性、摘要、可靠缺失与观测失败区分），并持久化到 `payload.completion.taskVerdict` | [interactive_verdict_declared_file_change_expires_after_restart](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L165)；[interactive_verdict_requires_the_same_turn_output_and_complete_files](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/interactive/task_verdict.rs#L520)；[declared_observation_binds_paths_and_bytes_independently_of_cache_representation](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/worktree.rs#L1086) | `Covered` |
| 完成复核：声明文件内容改动、路径增删、文件删除均返回 `task_verdict_expired` 并拒绝普通确认与信号确认 | [interactive_verdict_declared_file_change_expires_after_restart](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L165)；[interactive_verdict_replaces_declared_paths_and_clears_old_report](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L411) | `Covered` |
| 观察不完整/不可用（读取失败、不可规范路径或摘要缺失）时 fail-closed 为过期；只有内联预算不足但摘要完整时不因此过期 | [interactive_verdict_requires_the_same_turn_output_and_complete_files](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/interactive/task_verdict.rs#L520)；[declared_observation_distinguishes_absence_from_failed_git_scan](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/worktree.rs#L1017)；[declared_capture_bounds_total_inline_text_and_digests_overflow](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/worktree.rs#L972)；[verdict_observation_rejects_a_nonportable_matched_filename](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/worktree.rs#L1036)；已覆盖缺失观察时的过期判定，以及扫描失败、不可规范路径和预算溢出的观察层行为；缺少实际文件读取失败及预算溢出贯穿完成入口的直接断言 | `Partial` |
| `taskVerdict.outputDigest` 与快照不一致视为过期；快照与重算文本不一致仍为 `WorkflowNodeOutputChanged` | [interactive_verdict_requires_the_same_turn_output_and_complete_files](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/interactive/task_verdict.rs#L520)；[forcing_a_rewritten_output_still_reports_the_conflict](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/interactive/completion_tests.rs#L674) | `Covered` |
| 过期后继续当前步骤的新回合重新判定并重新绑定，旧绑定不复用；`force` 可放行并写完整审计 | [interactive_verdict_replaces_declared_paths_and_clears_old_report](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L411)；[interactive_verdict_expired_force_records_live_blocker](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L494)；[interactive_verdict_failure_continues_the_same_session_and_auto_accepts_a_pass](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L47) | `Covered` |
| 未声明文件改动不影响判定，`passed` 判定与 `outputContract` / 文件 blocker 并存时既有门禁不被绕过 | [interactive_verdict_replaces_declared_paths_and_clears_old_report](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L411)；[interactive_verdict_pass_does_not_override_output_or_file_gate](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L526) | `Covered` |

### 决策依据

[交互式 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261221-interactive-agent-task-verdict-blocking.md) D3、D4、不变量 6、7；[交互式节点完成契约](../../../../decisions/desktop/core/workflow/20261021-interactive-node-completion.md) D5；[交互式节点产出物声明](../../../../decisions/desktop/core/workflow/20261023-interactive-deliverable-contract.md) D2–D4。

## Park Kind Notification Projection And Recovery

### 风险

判定 blocker 被归成异常停靠或通知类别发错；多轮共用 `node_run_id` 导致通知被旧回合去重吞掉或泄露失败原文；投影误把自动节点重试入口用于交互节点；重启丢失判定与绑定、token 未失效；局部调试重算沿用旧判定。

### 前置状态

- 交互式节点分别停在：仅判定失败/缺失（与 `agent_confirmation_pending`、首轮 `turn_unconfirmed` 并存）、判定失败与 `structured_invalid` 并存、判定通过待确认、判定过期后完成被拒；
- 同一节点多轮 `Pending -> Running -> Pending`，`ended_seq` 不同；
- 节点开启 `autoAcceptAgentCompletion: true` 且有判定 blocker 或过期；
- Desktop 重启后恢复该节点；局部调试替换 `criteria` 后重算；
- 运行页与步骤卡片读取投影。

### 触发

park 提交后的通知发布与自动接受 deferred attention 补发；`GetWorkflowRun` 读取投影；继续当前步骤开启新回合；重启恢复；局部调试替换 `criteria`。

### 必须成立

- `parkKind`：快照 blockers 只含参与类（`turn_unconfirmed` / `agent_signal_pending` / `agent_confirmation_pending`）与判定类（`task_verdict_failed` / `task_verdict_missing`）时为 `awaiting_user`；同时含 `structured_invalid`、`output_missing`、`turn_truncated` 等精确 blocker 时为 `abnormal`；`task_verdict_expired` 不参与停靠时的 `parkKind`；
- 通知：park 快照 `taskVerdict.status` 为 `failed` / `missing` 时无论 `parkKind` 为何都发布 `AttentionKind::NodeTaskBlocked`；否则按既有 `parkKind` 映射；去重 key 为 `node:{node_run_id}:task_blocked:turn{ended_seq}`，归入「工作流等待参与」开关，载荷只含 run/节点目标，不携带 `reason`、`unmetCriteria` 或模型输出；
- 自动接受被判定 blocker（含过期）拒绝后，deferred attention 在确认节点仍 `Pending` 时按 park 快照补发且与 park 事实同一去重 key；
- 前端投影：run 级 `AwaitingInput`；节点级 `Pending` 且快照 `taskVerdict.status` 为 `failed` / `missing` 时投影为 `task_blocked`，展示原因、逐条 Checklist 未满足条件、判定标准快照及「继续当前步骤 / 仍然完成」；`passed` 展示可折叠「判定已通过」摘要；判定缺失与失败文案区分；`task_verdict_expired` 使用双语说明；投影不读会话历史、不扫描工作区；
- 卡片动作：判定 blocker 存在时主操作「继续当前步骤」，次操作「仍然完成（force，二次确认）」，「确认并完成」不可用；不为输出契约不满足禁用 `force`；判定通过且未过期待确认时仍展示「确认并完成」；判定与精确 blocker 并存时卡片展示两者，判定失败、缺失和过期的二次确认文案分别说明真实状态与强制放行留痕，结构化输出不合法时提示下游引用可能失败；
- 重启后快照、判定与绑定保留可投影，内存 token 全部失效，继续对话的新回合重新签发并判定；
- 局部调试替换 `criteria` 按既有语义软删当前停靠行重算，新回合使用新标准与新的产出物绑定，被替换的旧回合不结算为失败、不进入判定历史；
- 旧客户端因版本门禁不运行 v7 图；未知 blocker kind 一律按阻塞处理、不读成 ready。

### 禁止结果

- 判定阻塞被展示或通知成异常停靠；判定与异常 blocker 并存时发出异常通知而非 `NodeTaskBlocked`；通知包含失败原因、未满足条件或模型输出；多轮通知 key 冲突导致后续回合被去重；重启后丢失判定/绑定或旧 token 仍可提交；局部调试重算沿用上一轮判定。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| `parkKind`：参与类+判定类为 `awaiting_user`，并存 `structured_invalid` 等精确 blocker 为 `abnormal` | [opening_turn_missing_verdict_parks_and_announces_the_exact_turn](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/executor/first_turn_park.rs#L235)；[interactive_verdict_force_covers_structured_invalid_with_a_failed_report](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L227) | `Covered` |
| 通知以判定为准发布 `NodeTaskBlocked`，key 带回合序号、归属开关正确、不携带失败原文/未满足条件/模型输出；自动接受被拒后补发同一事实 | [opening_turn_missing_verdict_parks_and_announces_the_exact_turn](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/executor/first_turn_park.rs#L235)；[verdict_attention_is_keyed_per_turn_and_deferred_without_report_text](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/interactive/auto_accept_attention.rs#L193)；[presents distinct blocked nodes without leaking verdict content and opens the correct node](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L474)；[silences blocked notifications with the master or workflow-awaiting preference](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L567) | `Covered` |
| 投影 `task_blocked` 与 `passed` 摘要、判定缺失/失败/过期双语文案；卡片动作与后端可执行条件一致 | [projects an interactive verdict from the settled completion snapshot](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/app-shell/src/state/data/workflow-runs.test.ts#L456)；[keeps the interactive verdict blocked turn in the same chat and requires explicit force](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/app-shell/src/features/workflow-run/run-node-session-chat.test.tsx#L1292)；[switches a passed verdict to continue or audited force when live verification expires](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/app-shell/src/features/workflow-run/run-node-session-chat.test.tsx#L1342)；[shows independent output blockers and their consequences before forcing a later failed verdict](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/app-shell/src/features/workflow-run/run-node-session-chat.test.tsx#L1399)；[explains a missing verdict and its forced completion in English](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/app-shell/src/features/workflow-run/run-node-session-chat.test.tsx#L1448) | `Covered` |
| 重启后快照、判定与绑定保留，内存 token 失效，新回合重新签发并判定；旧判定不复用 | [interactive_verdict_declared_file_change_expires_after_restart](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L165)；[interactive_verdict_real_mcp_tokens_are_isolated_and_cancelled_together](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L263)；[interactive_verdict_failure_continues_the_same_session_and_auto_accepts_a_pass](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L47)；重启恢复和新回合更新直接覆盖，未在重启后单独重放重启前 token | `Partial` |
| 局部调试替换 `criteria` 软删重算、新标准重新判定，旧回合不结算失败且不改写历史 | [interactive_verdict_debug_recomputes_with_revised_criteria](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/e2e/tests/desktop/core/session/tests/workflow_agent_completion/interactive_task_verdict.rs#L329) | `Covered` |
| 未知 blocker kind 按阻塞处理；旧客户端与 Cloud fail-closed | [keeps blockers blocking and normalizes an unknown future blocker](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/packages/app-shell/src/state/data/workflow-runs.test.ts#L551)；[v6 Desktop 基线](https://github.com/ora-space/desktop/blob/48814a5a7e29991dcd86bb3da6daa6eefc4e260f/crates/application/src/workflow_run/engine/agent_config.rs)；[Cloud](https://github.com/ora-space/cloud/blob/8e7943eeb18f95b54a21829a1e545fd1220df7c6/internal/core/workflow_graph.go)、[v2-server](https://github.com/ora-space/cloud/blob/8e7943eeb18f95b54a21829a1e545fd1220df7c6/v2-server/internal/workflow/completion.go) 版本门禁源码，未重编旧客户端或执行 Cloud | `Partial` |

### 决策依据

[交互式 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261221-interactive-agent-task-verdict-blocking.md) D4、D5、不变量 8、9；[桌面注意力事实与通知](../../../../decisions/desktop/notification/0-attention-facts-and-click-to-navigate-toasts.md) D1–D2、D5、D7；[首轮确认与异常停靠](../../../../decisions/desktop/core/workflow/20261102-first-turn-confirmation.md) D4–D5。
