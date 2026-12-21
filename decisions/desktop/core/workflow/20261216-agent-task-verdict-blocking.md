---
status: implemented
---

# 自动 Agent 节点任务未达标时阻塞工作流：独立宿主判定工具、复用停靠与原语重试

Desktop 在 `agentConfig` 中为**自动（非交互式）Agent 节点**引入可选的 `failureBlock` 配置（有则开启、无则关闭，仅存自然语言判定标准），并将**语义判定**与**工作流引擎状态控制**解耦：由宿主为该节点注入独立端点暴露的 loopback HTTP MCP 工具 `ora_report_task_verdict`（携带 per-attempt token），Agent 在完成任务后依据自然语言标准自评并回报结构化判定结果；工作流引擎在 attempt 结算后按判定结果执行确定性控制——判定通过且满足输出契约则正常进入 `Succeeded`；判定失败（`failed`）或未提交判定（`missing`，Fail-Closed，无隐藏补问）则停止会话并复用持久化 `Pending` 状态阻塞下游、持久化候选产出。节点级重试先将阻塞行按新 `NodeFailureKind` 结算为 `Failed`（携带阻塞尝试的 `fileChanges`）再软删建新 attempt，复用历史失败尝试列表、`previous_failure` 注入与回滚链；人工放行复用 `completeWorkflowNode` 的 `force` 路径与 `completion_forced` 审计。

本决策已在 Desktop 落地，对应核心测试用例见[自动 Agent 节点任务阻塞用例](../../../../test-cases/desktop/core/workflow/agent-task-verdict-blocking.md)。影响面包括 `crates/application` 图模型与校验、`crates/domain` 宿主能力枚举、`crates/contracts` DTO 与请求契约、`crates/backend` 宿主 MCP server / 执行器 / 启动恢复 / 交互边界校验 / 通知、`crates/db` 阻塞重试事务与局部调试白名单、`packages/workflow-mock` / `packages/workflow-runtime` 以及 `packages/app-shell` 编辑器与运行页；不新增数据库表、列或迁移，不迁移历史运行记录。`agentConfig.schemaVersion` 单调递增且新版本为前一版本的超集；含 `failureBlock` 的图固定使用 `agentConfig.schemaVersion: 5`，旧版 Desktop 与 Cloud（v3 / Cloud v2-server v3–v4）显式拒绝，不静默剥离。本期**仅覆盖外层平图中的自动（非交互式）Agent 节点**；交互式（HITL）Agent 节点的自然语言验收留待 [ora-space/circus#1158](https://github.com/ora-space/circus/issues/1158) 或另立 ADR，`foreach` / `while` 复合容器内的任务阻塞与 Cloud 端执行不在本决策范围内。

## 继承与修改

继承[节点运行时编排](0-node-runtime-orchestration.md)、[交互式节点完成契约](20261021-interactive-node-completion.md)（下称 交互式完成 ADR）、[交互式节点产出物声明](20261023-interactive-deliverable-contract.md)、[首轮确认与异常停靠](20261102-first-turn-confirmation.md)、[交互式节点显式完成信号](20261110-agent-completion-signal.md)（下称 显式完成信号 ADR）、[交互式节点按最终尝试产出恢复](20261118-interactive-retry-output.md)、[工作流 Agent 等待策略](20261123-workflow-agent-wait-limit.md)、[局部调试与停稳栅栏](20261124-debug-from-selected-execution.md)、[工作流显式选择 MCP](../agent/session/mcp/20260912-workflow-explicit-selection.md)、[桌面注意力事实与通知](../../notification/0-attention-facts-and-click-to-navigate-toasts.md) 与[工作流运行结束通知](../../notification/20261214-workflow-run-end-attention.md)。

| 前序约定 | 处理 | 当前规则 |
| --- | --- | --- |
| 交互式完成 ADR D1 / D8 / 不变量 14、16：非交互式 Agent 节点不进入停靠；`Pending` 仅由交互式节点产生并跨重启保留 | 修改 | 开启 `failureBlock` 的自动 Agent 节点在判定失败或缺失判定时进入 `Pending` 阻塞态，并在重启无其他在途 `Running` 行时保留阻塞态；未开启 `failureBlock` 的自动节点行为不变 |
| 启动清理与孤儿运行收敛（`is_awaiting_input` 只认 `interactive`、`fail_orphaned_run` 有在途行时连带失败所有 `Pending`） | 修改与澄清 | `is_awaiting_input` 扩展识别携带阻塞 `taskVerdict` 的自动 Agent `Pending` 行；当同 run 有其他并行 `Running` 行在途时，沿用 `fail_orphaned_run` 语义将阻塞行随整图置为 `Failed`（可经失败恢复续跑），见 D5 |
| `begin_human_turn` / `prepare_completion` / 前端 `projectNodeStatus` 默认 `Pending` 即交互节点 | 修改 | `begin_human_turn` 增加显式 `interactive == true` 校验，拒绝普通聊天 prompt 绕过阻塞重试；`prepare_completion` 允许 `force: true`（且 `nodeRunId` 必填、不含 `confirmInitialTurn` / `confirmAgentCompletion`）命中阻塞自动节点，非 `force` 返回 `WorkflowNodeIncomplete`；前端 run 级仍显示为等待处理，节点级对阻塞自动节点派生 `task_blocked` |
| 显式完成信号 ADR D1 / 不变量 3：宿主完成 MCP 工具仅注入交互式 `completionSignal: agent` 节点，非交互节点不注入 | 扩展 | `SessionHostCapabilities` 新增仅运行期生效的枚举成员 `WorkflowTaskVerdict`（不持久化进 `sessions.host_capabilities`，库列仍记 `'none'`），在宿主 loopback MCP server 拆出独立端点仅暴露 `ora_report_task_verdict`；仅对开启 `failureBlock` 的自动节点注入，不改变 `ora_complete_workflow_step` 与插件 MCP 白名单边界 |
| 产出物声明 D1 / D7 & 显式完成信号 ADR 落地结果 3：`agentConfig.schemaVersion` 边界为 `3` / `4`，v4 字段要求版本恰好等于 `4` | 扩展 | `agentConfig.schemaVersion` 单调递增，每个新版本为前一版本的超集；引入 `failureBlock` 并固定使用 `agentConfig.schemaVersion: 5`；v4 字段接受 `schemaVersion >= 4`，携带 `failureBlock` 要求 `schemaVersion >= 5` |
| 节点重试链（`workflow_run_engine/retry.rs`）：`retry_chain` 仅串联上次人工操作以来的自动重试尝试 | 修改 | 阻塞自动节点的人工重试（`retryBlockedWorkflowNode`）延续既有 `retry_chain`（追加刚软删的旧 `node_run_id`）而不重置链，使整条回滚链仍完整覆盖首次执行前的 pre-node checkpoint |
| 交互式回合产出恢复（`20261118`）与 Agent 等待策略（`20261123`） | 继承，不变 | 自动节点继续按既有静默超时与 `wait` 限制运行；静默超时耗尽按技术失败走自动重试，不进入任务阻塞态；交互式回合重试语义不受影响 |
| 局部调试（`20261124`）D2 / D5：Agent 可编辑路径白名单为 `/agentConfig/prompt`、`/agentConfig/executor/modelId`；活跃停稳栅栏阻止其他修改入口 | 扩展 | 仅对已开启 `failureBlock` 的节点开放 `/agentConfig/failureBlock/criteria` 的 `replace` 编辑（不支持开启或删除 `failureBlock`）；阻塞重试与 `force` 放行均携带 `nodeRunId` 并在运行门内检查活跃调试栅栏 |
| 桌面通知根决策 D1 / D2 / D5 / D7 / 不变量 1 & 运行结束通知（`20261214`） | 修改与扩展 | 纳入自动 Agent 节点阻塞停靠事实，新增 `AttentionKind::NodeTaskBlocked`，经 `park_node_run` 落盘后发布，归入现有「工作流等待参与」偏好开关，严禁携带失败原文；修改根决策 D2 去重 key 规则（本类事实不含回合结束序号，改用 `node:{node_run_id}:task_blocked`）；运行终态通知规则不变 |

## 决策

### D1：极简配置形状、递增 `schemaVersion` 与严格适用范围

在 `agentConfig` 中新增可选对象 `failureBlock`，采用**有则开启、无则关闭**的模型（不持久化 `{ enabled: false }` 等半残对象）：

```json
{
  "schemaVersion": 5,
  "failureBlock": {
    "criteria": "所有单元测试必须全部通过，且输出包含变更文件清单与风险说明"
  }
}
```

- **开启与校验**：
  - `failureBlock` 缺省或 `null` 表示关闭，节点行为与既有完全一致。
  - `failureBlock` 存在时，`criteria` 必须为去首尾空白后非空的字符串，长度上限 4000 字符；为空或超长在图校验与导入校验阶段直接拒绝。
  - 编辑器开关文案为**「任务未达标时阻塞工作流」**、输入框为**「成功判定标准」**（带示例 placeholder）。关闭开关时直接移除 `failureBlock` 字段（编辑器可在内存保留临时草稿防误触，不写入图），若无其他高版本字段则自然保持/恢复既有版本号。
- **适用范围（仅自动 Agent 节点、外层平图）**：
  - 本决策**只覆盖外层平图中的自动（非交互式）Agent 节点**。
  - 图校验明确拒绝 `interactive: true` 与 `failureBlock` 同时出现；编辑器开启交互模式时清空/禁用 `failureBlock`，交互式节点的自然语言验收留待 [ora-space/circus#1158](https://github.com/ora-space/circus/issues/1158) 或另立 ADR。
  - `foreach` 与 `while` 复合容器内的节点暂不支持 `failureBlock`：编辑器 Inspector 中直接灰显禁用并附一行说明，后端图结构校验同步显式拒绝。
- **版本号递增规则与跨端兼容**：
  - **升版本依据**：既有 `WireAgentConfig` 未加 `deny_unknown_fields`，若停留在 v4，旧版 Desktop 客户端反序列化时会静默丢弃 `failureBlock`，导致本应受门禁保护的节点直接放行下游。因此必须递增 `agentConfig.schemaVersion` 保证旧客户端 fail-closed 显式拒绝。
  - **单调递增与超集关系**：`agentConfig.schemaVersion` 单调递增，每个新版本都是前一版本的超集。既有 v4 字段（`completion`、`completionSignal`、`autoAcceptAgentCompletion`）的校验改为要求 `schemaVersion >= 4`，携带非空 `failureBlock` 要求 `schemaVersion >= 5`（`failureBlock: null` 等同缺省，不受版本门槛约束）。
  - **与 `ora-space/specs#445`（`ora-space/circus#1853` `failBranch`）的版本关系与交互语义**：`ora-space/specs#445` 以图文档外层 `schemaVersion: 3` 门禁 `failBranch`，不占用 `agentConfig.schemaVersion`；本 ADR 固定使用 `agentConfig.schemaVersion: 5`，之后其它需要 `agentConfig` 版本门禁的 ADR 取下一个号。当 `failureBlock` 与 `failBranch` 同时配置在同一自动 Agent 节点时，语义判定未达标进入 `Pending` 阻塞态，不触发 `FailedHandled` / `failBranch`；仅执行期技术故障且自动重试耗尽才走 `FailedHandled` / `failBranch`。
  - **与 Cloud 门禁边界**：正式 Cloud 调度继续只接受 v3；Cloud `v2-server` 当前接受 v3/v4，导入或执行更高版本图时同样显式拒绝（fail-closed），不静默剥离 `failureBlock`。

### D2：独立宿主 MCP 端点与 `ora_report_task_verdict` 工具

复用 显式完成信号 ADR 的宿主 loopback HTTP MCP server 架构，在不修改插件 MCP 白名单（`SessionMcpSelection::Explicit`）和不侵入用户 `outputContract` 的前提下，为自动 Agent 节点提供独立判定工具：

- **宿主能力与端点拆分（不持久化 `WorkflowTaskVerdict`）**：
  - `SessionHostCapabilities` 新增成员 `WorkflowTaskVerdict`，**仅用于本次会话创建时的内存 `session_mcp` 视图路由，不写入数据库 `sessions.host_capabilities` 列**（持久化列仍写 `'none'`）。原因：自动 Agent 节点的会话是一次性回合，结束即停止，绝不会像交互式节点那样在重启后经 `actor_for` 懒恢复继续发 prompt（`begin_human_turn` 亦显式拒绝非交互节点，重试则新建全新会话）。不持久化该能力可避免修改 `sessions.host_capabilities` 的 `CHECK (host_capabilities IN ('none', 'workflow_completion'))` 约束与新增迁移，旧版二进制解码零报错，且即使极端情况下尝试懒恢复历史会话也会自然降级为无宿主工具（fail-closed）。
  - 宿主 MCP server 拆出独立路由端点（例如 `/mcp/verdict/{server_token}`），其 `tools/list` 仅返回 `ora_report_task_verdict`，原有 `/mcp/{server_token}` 保持仅返回 `ora_complete_workflow_step`，按能力隔离可见工具。
  - 工具仍为 host-owned 能力，不进入冻结图 `mcps` 或 `SessionMcpSelection::Explicit`。
  - **基础设施 fail-fast**：若宿主 MCP server 初始化或注入失败，按运行期基础设施故障直接报错走自动重试/失败，绝不伪装为模型未提交判定（`missing`）。
- **工具契约**：

```text
ora_report_task_verdict({
  "attemptToken": "<per-attempt token>",
  "passed": true | false,
  "reason": "简明的判定结论或失败原因",
  "unmetCriteria": ["未满足的判定条件 1", "..."]
}) -> { "accepted": true, "verdictId": "..." }
```

  - `attemptToken`：必填字符串，由 host 在每次物理 prompt 发送前生成，绑定 `(nodeRunId, attemptId)`；与既有 `AgentSignalStore` 一致，每次物理发送撤销旧 token 并签发新 token。
  - `passed`：必填布尔值（`true` 表示达标，对应语义 `1`；`false` 表示未达标，对应语义 `0`）。
  - `reason`：必填非空字符串（上限 2000 字符）。
  - `unmetCriteria`：可选字符串数组（最多 20 条，每条上限 500 字符），缺省规范化为空数组。
- **Prompt 注入与无隐藏补问**：
  - 通过 host-only 注入块向本轮 attempt 注入冻结的 `criteria`、本次 `attemptToken` 及工具调用要求（不修改用户保存的 prompt）。
  - **不做隐藏收尾自检**：回合正常结束但未收到有效判定时，引擎不偷偷追加第二轮模型调用，直接按 Fail-Closed 进入 `missing` 阻塞态，避免隐藏费用、token 语义冲突以及输出覆盖问题。
- **原子封存与非法调用隔离**：
  - 同一 attempt 内允许多次合法调用 `ora_report_task_verdict` 覆盖更新并生成新 `verdictId`，以结算前**最后一次被接受的合法调用**为准。
  - 参数校验失败或 token 无效的非法调用返回错误，**绝不覆盖**同一 attempt 此前已被接受的合法判定。
  - attempt 结算（或失败、超时）时在锁内**原子封存**最终判定并立即撤销 token，之后到达的调用一律返回 `stale_attempt` / `not_awaiting`。
  - 整图取消时，在运行排他 gate 内固定本次运行的节点行集合；判定回报、attempt 注册与取消状态提交由同一判定存储锁串行化。取消事务成功提交即撤销这些节点的 token，事务失败则保留原 token。延迟注册须在锁内确认同一 `nodeRunId` 仍为 `Running`，已撤销 attempt 的延迟物理发送不能产生有效 token。取消响应读取及会话、脚本清理在提交后执行，响应读取失败也须进入既有清理流程及栅栏结算；其他运行节点的 token 不受撤销影响。
- **不支持 HTTP MCP 的 Agent**：
  - 宿主无条件以 HTTP MCP 注入该工具；与 显式完成信号 ADR D7 一致，不在编辑或发布期做静态能力探测拦截，接受不支持 HTTP MCP 的 Agent 会落入 `missing` 阻塞态的后果，用户可通过 D4 的 `force` 逃生门放行（文档与编辑器提示明确说明）。

### D3：自动 Agent 节点阻塞状态机与候选产出持久化

开启 `failureBlock` 的自动 Agent 节点在收到主回合 `PromptSessionEvent::Completed` 后，先停止会话（`stop_session` 释放进程资源）、计算 `file_changes` 与 `outputContract` 校验结果，再按「**判定失败优先于输出契约失败**」的顺序决定状态迁移。沿用既有自动节点完成分支（`executor/payload.rs`），下表中的「正常回合」统一覆盖 `StopReason::EndTurn`、`StopReason::MaxTokens` 与 `StopReason::MaxTurnRequests` 三种完成停止原因（三者均进入 verdict 判定与输出契约校验）：

| Attempt 结算条件 | 引擎动作 | 持久化节点状态与快照 | 下游 / 并行分支 / 整图 |
| --- | --- | --- | --- |
| 有效 verdict 且 `passed == false`（无论 `outputContract` 是否满足） | 经 `WorkflowRunTransitions::park_node_run` 原子提交 `Running -> Pending`，写入 `payload.taskVerdict`（`status: "failed"`）与 `payload.blockedOutcome` | `Pending` + `taskVerdict` + `blockedOutcome` | **阻塞下游**；独立并行分支继续；`run.status` 保持 `Running`（DTO 投影 `AwaitingInput`）；发布通知 |
| 正常回合结束 + 未收到有效 verdict | **Fail-Closed**：经 `park_node_run` 原子提交 `Running -> Pending`，写入 `payload.taskVerdict`（`status: "missing"`）与 `payload.blockedOutcome` | `Pending` + `taskVerdict` + `blockedOutcome` | 同上；绝不静默放行，UI 提供重试与 `force` 放行 |
| 正常回合 + 有效 verdict 且 `passed == true` + 输出契约通过 | 正常 `complete_node`，记录 `payload.taskVerdict`（`status: "passed"`） | `Succeeded` | 正常派发下游节点 |
| 正常回合 + 有效 verdict 且 `passed == true` + 输出契约失败（`StructuredOutput`） | 按既有 `StructuredOutput` 技术失败处理（走自动重试，耗尽后 `Failed`） | `Running`（重试等待）或 `Failed` | 防止非法结构化数据流入下游 |
| 宿主 MCP 注入失败、`Refusal`、未知 `StopReason`、静默超时、会话崩溃 | 保持既有自动 Agent 失败路径（走自动重试，耗尽后 `Failed`） | `Running`（重试等待）或 `Failed` | 不伪装成任务语义阻塞 |
| `Cancelled`（用户取消运行） | 按整图取消语义收敛 | `Cancelled` | 取消并结束；节点 token 在取消事务提交后立即撤销 |

`payload.taskVerdict` 快照结构（时间戳沿用既有毫秒整数）：

```json
{
  "status": "failed",
  "verdictId": "vd_...",
  "reason": "单元测试 test_auth_refresh 失败，缺少错误码断言",
  "unmetCriteria": ["所有单元测试必须全部通过"],
  "criteriaSnapshot": "所有单元测试必须全部通过，且输出包含变更文件清单与风险说明",
  "evaluatedAt": 1765852800000
}
```

- `status` 枚举为 `"passed" | "failed" | "missing"`；`status == "missing"` 时不包含 `verdictId`，`reason` 为固定系统键。
- **候选产出持久化（`payload.blockedOutcome`）**：阻塞停靠时在同事务持久化主回合锁定的候选业务输出（`output`、`structuredOutput`、`fileChanges`、`outputContractSatisfied`、`outputContractError`），**不提前写入下游可见的变量池**。这样前端可直接零额外 IO 判断 `force` 是否可用，跨重启后人工放行也能按正常完成语义把合法产出确定性地提交到变量池。
- **不触发自动重试**：语义判定失败/缺失属于业务未达标而非技术故障，不触发节点级自动重试。

### D4：复用现有原语实现节点级重试、人工放行与局部调试

为避免另造平行历史、注入和审计机制，节点级重试与人工放行均直接复用现有原语，并严格校验 `nodeRunId` 与活跃调试停稳栅栏（`workflow_debug_operation_active`）：

#### 1. 节点级重试：`retryBlockedWorkflowNode`（复用失败结算、历史尝试与回滚链）

```json
{
  "runId": "run-1",
  "nodeRunId": "nr-42",
  "additionalPrompt": "请先修复 test_auth_refresh 的 mock 路径后再跑单测"
}
```

- **事务前置校验（per-run 排他门内单事务）**：
  1. 活跃调试停稳栅栏（`stopping` / `stop_failed`）存在时返回 `workflow_debug_operation_active`。
  2. 校验 `run.status == Running`、`nodeRunId` 指向当前未删除阻塞行（`status == Pending`、非交互自动 Agent 节点、存在 `payload.taskVerdict` 且 `status` 为 `failed` 或 `missing`）；否则返回 `WorkflowNodeNotAwaitingInput` 要求刷新。
  3. `additionalPrompt` 可选（去首尾空白后为空视为未提供；长度上限 4000 字符）。
- **先结 `Failed` 再软删建新行（复用现有三套原语）**：
  1. 新增两个 `NodeFailureKind`：`TaskVerdictFailed` 与 `TaskVerdictMissing`（`auto_retry() == false`、`inject_into_prompt() == true`）。
  2. 在同一事务内，先对当前阻塞行调用 `persist_failed_node_run`（写入对应 `NodeFailureKind`、结构化失败摘要，并**一并写入 `payload.blockedOutcome.fileChanges` 到 `NodeFailure.file_changes`**，置为 `Failed`），再将其软删（`is_deleted = 1`）。这样该次阻塞尝试既**天然出现在 Inspector 的历史失败尝试列表（`list_failed_attempts` 只查 `is_deleted = 1 AND status = Failed`）**，也能被回滚链（`rollback/chain.rs` 从 `payload.file_changes` 汇总）完整收录，不会静默漏掉阻塞尝试改过的文件。
  3. 同一事务内新建下一条 `node_run` 行（`status = Running`，全新 `nodeRunId`，继承 `scope_id` / `input`）：
     - **重置自动重试预算**：人工发起的重试视为新一轮人工干预尝试，若新尝试随后遇到技术故障，享有完整的节点自动重试预算（`retry = 0` 重新计数）。
     - **延续既有 `retry_chain` 基线**：将刚软删的旧 `node_run_id` 追加进新行的 `retry_chain`（修改既有“仅串联上次人工操作以来的自动重试”约定），确保整条回滚链仍完整覆盖该节点首次执行前的 pre-node checkpoint，不丢失工作区回滚能力。
     - **失败上下文与补充指令注入**：将用户可选的 `additionalPrompt` 写入新行 `payload`；派发新会话时，沿用 `last_failure.rs` 的 `previous_failure` 注入上次判定失败原因——该部分**继续受 run 级开关 `inject_last_failure` 约束**（关闭时不注入上次失败摘要），而用户本次显式输入的 `additionalPrompt` 作为独立 host-only 注入块始终生效、不受 `inject_last_failure` 抑制。
  4. **上游与并行隔离**：绝不修改任何上游 `Succeeded` 节点、不撤回上游变量、不中断独立并行分支。提交后发布 `WorkflowRunInvalidated` 并派发新 attempt；新 attempt 判定通过即进入 `Succeeded` 并自动派发下游恢复工作流。

#### 2. 人工放行逃生门：复用 `completeWorkflowNode` 的 `force` 路径

- 阻塞中的自动 Agent 节点不另建独立放行端点，直接复用现有 `completeWorkflowNode({ runId, nodeId, nodeRunId, force: true })`：
  - **请求参数约束**：面向阻塞自动节点时，`nodeRunId` **必填**，且显式拒绝携带 `confirmInitialTurn: true` 或 `confirmAgentCompletion`（返回 `InvalidRequest`）。
  - **非 `force` 拒绝**：非 `force`（`force != true`）的普通完成请求对阻塞自动节点一律拒绝，返回 `WorkflowNodeIncomplete`（列出对应 `task_verdict_failed` 或 `task_verdict_missing` blocker）。
  - **审计 blocker 契约**：在 `WorkflowNodeCompletionBlockerKind` 中新增 `task_verdict_failed` 与 `task_verdict_missing`，作为仅出现在阻塞拒绝错误与 `payload.completion_forced` 审计里的 blocker 种类。
  - **`force == true` 校验与提交**：`prepare_completion` 在 per-run 门内校验：无活跃调试栅栏、`nodeRunId` 指向当前有效阻塞行、`payload.blockedOutcome.outputContractSatisfied == true`（若 `Structured` 输出不合法则拒绝 `force`，防止非法数据结构导致下游崩溃）。同一事务内按正常节点完成语义将 `payload.blockedOutcome` 的候选输出及对应变量提交至变量池、置节点为 `Succeeded`、复用 `payload.completion_forced` 审计（记录 `by: "human"`、`blockers: ["task_verdict_failed" | "task_verdict_missing"]`），提交后派发下游恢复工作流。
  - 因每次重试都会软删旧行并生成全新 `nodeRunId`，多窗口下针对旧阻塞尝试的过期 `force` 请求会被 `nodeRunId` 校验直接拒绝，无需额外阻塞版本号。

#### 3. 局部调试联动（扩展 `20261124` D2）

- 沿用 `20261124` D2「`replace` 只能修改已存在路径」的规则，将 `/agentConfig/failureBlock/criteria` 纳入 Agent 节点局部调试可编辑路径白名单：仅允许修改已开启 `failureBlock` 的节点上已有的 `criteria`，**不允许经局部调试开启或删除 `failureBlock`**；本 ADR 不引入子对象替换或删除语义（该部分留给 `ora-space/specs#449` 定义）。
- 局部调试触发重算时，沿用既有调试策略将当前阻塞中的 `Pending` 行直接软删（不结算为 `Failed`），因此该次被调试替换掉的阻塞尝试不进入历史失败尝试列表，也不会触发 `previous_failure` 注入。

### D5：逐项修正「`Pending` 必为交互节点」代码假设、重启恢复与并行失败边界

复用 `Pending` 状态必须显式收口现有代码中所有「`Pending` 只来自交互节点」的假设：

| 现有代码位置与假设 | 新规则 |
| --- | --- |
| `interactive/session.rs`（`begin_human_turn`）：只查 `Pending` 和 `session_id`，未校验 `interactive` | 增加显式 `config.interactive == true` 校验；非交互阻塞节点的会话拒绝一切普通人类 `prompt`（返回 `node_not_awaiting`），杜绝绕过重试校验 |
| `interactive/completion.rs`（`prepare_completion`）：注释与代码要求 `Pending` 必须 `interactive == true` | 显式分流：允许 `force == true`（要求 `nodeRunId` 必填且不含 `confirmInitialTurn` / `confirmAgentCompletion`）命中阻塞中的自动节点并走 `payload.blockedOutcome` 校验提交；非 `force` 请求一律返回 `WorkflowNodeIncomplete` |
| `workflow/run/engine.rs`（`is_awaiting_input`）：要求 `status == Pending && session_id.is_some() && interactive == true` | 扩展识别：`status == Pending && node_type == "agent" && !interactive && failureBlock 已开启 && payload.taskVerdict 为 failed/missing` 同样视为合法停靠（不要求 `session_id.is_some()`） |
| `workflow_run_engine/failure_detail.rs`（`fail_orphaned_run`）：启动清理判定整图中断失败时连带失败 `Pending` 行 | **扩展此行为**：无其他在途 `Running` 行时，重启后保留阻塞自动节点为 `Pending`；当启动清理判定整图按 `InterruptedByRestart` 失败时，`fail_orphaned_run` 在同一事务将受影响的阻塞 Agent 行置为 `Failed` 并将候选文件变更写入 `payload.file_changes`，保留原有 failure kind、checkpoint 与候选快照，用户可经 `resumeWorkflowRunFromFailure` 恢复。迭代容器可接管的在途工作沿用既有恢复语义。 |
| 根作用域并行分支失败（`scoped_node::fail`） | 兄弟分支导致整图失败时，同一事务调用 `settle_blocked_agents` 将已阻塞的自动节点结算为 `Failed` 并保留候选文件变更。若兄弟分支先失败、判定后到，`park_node_run` 在同一事务直接结算为 `Failed`，不发布阻塞通知 |
| `workflow_run_engine/cancel.rs`（`cancel_run`）：取消运行时批量取消 `status IN (0, 1)` 行 | **扩展此行为**：阻塞态下取消整次运行时，`cancel_run` 在同一事务将阻塞中的自动节点 `Pending` 行置为 `Cancelled`，并将候选文件变更写入 `payload.file_changes`，保留 checkpoint 与候选快照（取消提交与该运行 token 撤销串行化，见 D2）。共享工作区差异无法可靠划分文件归属时，回滚规划拒绝按节点回滚；其他运行的历史执行重叠（包括软删除记录）也禁止整体检查点回滚。 |
| `workflow/run/rollback.rs`（`plan_rollback`）：阻塞行候选变更来自共享工作区快照 | 当前参与回滚的 `Failed` 或 `Cancelled` 自动 Agent 行携带未达标或缺失判定时，若恢复单元外的兄弟节点于检查点之后执行，或同一 workspace 其他运行的历史执行与之重叠（包括软删除的运行），预览与实际执行均禁止按节点回滚和整体检查点回滚。非控制兄弟节点在检查点同一毫秒完成，亦视为有归属歧义，避免时间分辨率不足引发错误恢复。 |
| `workflow/run/rollback/ordering.rs`：恢复单元内多个候选可能包含相同文件，节点开始时间或行 ID 不保证异步检查点捕获先后 | 任一参与回滚的当前 `Failed` 或 `Cancelled` 自动 Agent 行携带未达标或缺失判定时，预览与执行共用的规划检查所有回滚候选之间的路径重叠。规范化后同路径的任意一对候选，若检查点标识不同，且任一方的当前行结束时间均无法证明严格早于另一方的基线开始时间，则拒绝按节点回滚并保留工作区及运行记录。重试链以首个尝试的开始时间和 checkpoint 为基线。不同路径不受此门禁。 |
| `workflow/run/rollback/ordering.rs`：整体检查点回滚恢复整个工作区，候选文件路径是否重叠不能用于证明检查点顺序 | 对参与恢复的普通或阻塞 `Failed` / `Cancelled` 节点，checkpoint 提交标识相同，或两个 Git tree 可读取且相同，即视为与所选快照等价。对于其余已开始或持有 checkpoint 的候选，等价候选中最早的已知结束时间必须严格早于该候选的开始时间。重试链使用首尝试的开始时间、checkpoint 和结束时间。复合恢复单元有已记录的容器 checkpoint 时使用容器基线，否则使用节点基线。已开始但没有 checkpoint 的候选同样需要时序证明；独立执行且不写工作区的 `Start` / `Condition` / `Output` 控制节点无需证明。属于复合恢复单元的控制成员在容器缺少 checkpoint 时仍参与排序，因为整个容器将被重跑、其他成员可能已经写入文件。从未开始且无 checkpoint 的行无需证明。Git tree 读取失败时，仍可使用相同提交标识或严格时序证明。预览和实际续跑均使用该门禁，无法证明安全顺序时以 `ambiguous_checkpoint_order` 禁用整体模式，保留工作区和运行记录，旧确认凭据不能绕过重新规划。 |
| `packages/workflow-runtime/src/run-projection.ts`（`projectNodeStatus`）：无条件把 `pending` 映射为 `awaiting_input` | run 级仍显示为等待处理（`AwaitingInput`）；节点级当 `status === "pending"` 且存在未通过/缺失 `taskVerdict`（非交互节点）时，投影为独立展示态 `task_blocked`；交互节点保持 `awaiting_input` |
| **旧版本二进制降级** | 旧版 Desktop 不认识 `agentConfig.schemaVersion: 5`：无其他在途 `Running` 行时，旧版启动清理跳过该 run，run 停留在 `Running`、阻塞行停留在 `Pending`；只要同一 run 里还有其他 `Running` 行，旧版启动清理在解析不了冻结图时即按 `FailRun` 让整个 run 失败（`workflow/run/recovery.rs`），两种情况下都绝不会静默放行 |

### D6：桌面通知（`AttentionRequired`）与运行页前端展示

#### 1. 桌面通知扩展（修改通知根决策 D1 / D2 / D5 / D7 / 不变量 1）

- **D1 / 不变量 1**：将自动 Agent 节点因任务判定未通过或缺失而进入 `Pending` 阻塞态纳入 `AttentionRequired` 事实范围。
- **D2（事件、枚举与去重 key）**：
  - 新增 `AttentionKind::NodeTaskBlocked`（与交互式 `NodeAwaitingInput` / `NodeParkedAbnormally` 清晰区分）。
  - 统一经 `WorkflowRunTransitions::park_node_run` 提交停靠结果。提交后仅当返回 `Advanced` 且节点仍为 `Pending` 时发布阻塞通知。
  - `target` 复用 `AttentionTarget::WorkflowNode { run_id, node_id }`；**修改通知根决策 D2 去重 key 规则**：由于自动阻塞节点无多轮回合结束序号且每次重试均生成新 `node_run_id`，本类事实的去重 `key` 取 `node:{node_run_id}:task_blocked`（不沿用「`node_run_id` + 回合结束序号」格式）。
- **D5（Windows toast 文案与隐私红线）**：
  - 标题为工作流运行名称（不可用时使用默认标题）；正文使用包含冻结图内用户配置节点标题的阻塞文案，标题为空白、缺失或不可读取时使用通用阻塞文案；`Tag` / `Group` 沿用节点目标稳定摘要与事实类别。
  - 严禁在通知事实或系统 toast 中携带 `reason`、`unmetCriteria` 或模型输出文本。
- **D7（偏好开关）**：归入现有子分类开关 `"工作流等待参与"`（总开关 `"聊天与工作流提醒"`），不新增额外开关。

#### 2. 前端展示（纯 payload 投影）

- `GetWorkflowRun` 仅从持久化 `payload` 读取 `taskVerdict` 与 `blockedOutcome.outputContractSatisfied`，不读会话历史、不做模型调用、不做 workspace 扫描。
- **run 级与节点级区分**：run 级仍显示为等待处理（`AwaitingInput`），节点级通过 `projectNodeStatus` 区分为 `task_blocked`。
- **成功可观测（Trust UI）**：自动节点判定 `status == "passed"` 完成后，在右侧 Inspector 展示可折叠的绿色「判定已通过」摘要（含 `reason` 与 `criteriaSnapshot`）。
- **阻塞交互卡片**：展示失败原因（`reason`）、逐条 Checklist 形式的 `unmetCriteria`、判定标准快照与历史失败尝试列表（注：经局部调试直接软删重算的阻塞尝试不结算为 `Failed`，故不出现在历史失败尝试列表也不触发 `previous_failure` 注入）；主操作提供「重新执行节点」（附可选「补充提示词」输入框），次操作提供二次确认的「人工确认并继续（`force`）」（若 `outputContractSatisfied == false` 则禁用并提示原因）。

## 不变量

1. 未配置 `failureBlock` 的自动 Agent 节点行为与升级前完全一致，不注入 `ora_report_task_verdict`，不生成判定 token，不改变 `schemaVersion`。
2. `agentConfig.schemaVersion` 单调递增且每个新版本为前一版本的超集；`schemaVersion < 5` 时携带非空 `failureBlock`（`failureBlock: null` 等同缺省，不受版本门槛约束）、`criteria` 为空、`interactive: true` 与 `failureBlock` 组合，以及在 `foreach`/`while` 容器内携带 `failureBlock`，均在图校验阶段被拒绝；关闭开关时直接移除 `failureBlock` 字段。
3. `ora_report_task_verdict` 经独立宿主 MCP 端点暴露，由仅运行期生效的 `SessionHostCapabilities::WorkflowTaskVerdict` 授权（不持久化进 `sessions.host_capabilities`，不修改 DB `CHECK` 约束），不进入 `SessionMcpSelection::Explicit`，不修改插件 MCP 白名单，不污染用户 `outputContract` 或业务输出变量；宿主 MCP 注入失败直接按运行期故障报错，不伪装为 `missing`。
4. 判定回报严格绑定单次物理发送签发的 `(nodeRunId, attemptId)` token；跨节点、旧 attempt、已封存或撤销的 attempt 调用一律拒绝；非法调用不覆盖此前已接受的合法判定；结算时原子封存最终判定并撤销 token。整图取消提交后立即撤销固定节点集合的 token，事务失败保留 token；响应读取失败不影响撤销和清理，已取消节点不得延迟注册。
5. 开启 `failureBlock` 的自动 Agent 节点不做隐藏补问或隐藏自动重试；正常回合（`EndTurn` / `MaxTokens` / `MaxTurnRequests`）收到 `passed == false` 优先于 `outputContract` 失败处理并进入阻塞态，缺判定按 Fail-Closed 进入 `missing` 阻塞态，均持久化 `payload.blockedOutcome` 且不提前写入变量池。
6. 无论正常推进还是人工 `force` 放行，流入下游前均须满足 `outputContract`；自动节点阻塞态时 `begin_human_turn` 一律拒绝普通人类聊天 prompt，`prepare_completion` 要求 `nodeRunId` 必填、拒绝 `confirmInitialTurn` / `confirmAgentCompletion`（返回 `InvalidRequest`），非 `force` 一律返回 `WorkflowNodeIncomplete`。
7. 自动 Agent 节点进入阻塞态时不阻塞无依赖的并行分支，不触发 `finish_run`；当同 run 无其他在途 `Running` 行时，重启后保留阻塞态；当启动清理判定整图 `InterruptedByRestart` 时，受影响的阻塞行转为 `Failed` 并保留候选文件变更及 checkpoint，重复启动清理不重复结算。根作用域并行分支失败导致整图失败时，`scoped_node::fail` 同事务调用 `settle_blocked_agents` 结算已阻塞行，晚到的判定由 `park_node_run` 直接结算为 `Failed` 且不发布阻塞通知；阻塞态下取消整次运行时，阻塞行随整图置为 `Cancelled` 并保留候选文件变更及 checkpoint。当前 `Failed` 或 `Cancelled` 的阻塞行回滚预览与执行共用归属安全门禁，避免撤销同检查点时间或之后执行的成功非控制并行分支或同工作区其他运行（含已软删除运行）的文件。整体检查点回滚对普通和阻塞失败或取消的恢复候选共用最早快照门禁，无法证明安全顺序时拒绝修改文件与恢复状态，旧确认不可绕过。
8. `retryBlockedWorkflowNode` 与 `completeWorkflowNode(force)` 均严格校验 `nodeRunId` 与活跃调试栅栏；重试在单事务内先将旧阻塞行以 `TaskVerdictFailed` / `TaskVerdictMissing` 结算为 `Failed`（携带 `blockedOutcome.fileChanges` 写入 `payload.file_changes` 以保回滚链完整）再软删建新行（重置自动重试预算、延续 `retry_chain` 基线、复用受 `inject_last_failure` 控制的 `previous_failure` 注入并独立注入 `additionalPrompt`），绝不重跑上游已完成节点或撤回上游变量；`force` 放行按正常完成语义提交 `blockedOutcome` 并写 `completion_forced` 审计。
9. `GetWorkflowRun` 读取投影仅解析持久化 `payload`，不读会话历史、不做模型调用、不做 workspace 扫描。
10. `AttentionKind::NodeTaskBlocked` 仅在 `park_node_run` 落盘提交后发出，去重 key 为 `node:{node_run_id}:task_blocked`，受「工作流等待参与」开关控制，且绝不携带 `reason`、`unmetCriteria` 或模型输出文本。

## 为什么不是这些替代方案

按**可靠性、可扩展性、用户易用性**三个维度对比备选方案：

| 维度 / 替代方案 | 可靠性取舍 | 可扩展性取舍 | 用户易用性取舍 | 否决原因 |
| --- | --- | --- | --- | --- |
| **重试与放行方案 A**：把阻塞自动节点转为交互式停靠语义（复用多轮聊天与 `continue` 续修） | `begin_human_turn`、自动重试软删、`session/load` 失败回滚、双 `node_run` 共享 `session_id` 均会引入复杂竞态与状态不一致 | 自动与交互两套状态机深度纠缠，后续演化风险高 | 虽支持原会话续修，但一旦会话丢失或遇技术重试容易卡在中间态 | 先结 `Failed` 软删建新行 + 复用 `completeWorkflowNode(force)` 复用现有原语，简洁且零并发漏洞 |
| **重试与放行方案 B**：直接复用 `20261124` 局部调试触发重试 | 局部调试明确拒绝空 patch（`Reason::EmptyPatch`），无法支持“不改配置直接重跑” | 每次重试都会无意义递增运行修订号并触发停稳栅栏全流程 | 交互步骤重（预览 → 确认），不符合单步快速重试直觉 | 局部调试仅用于「修改 `criteria` 等配置后重算」，直接重试由轻量原语承担 |
| **重试与放行方案 C**：另起两套全新状态与独立端点（软删 `Pending` + 新增 `forceCompleteBlockedWorkflowNode`） | 软删的 `Pending` 行无法进入 `list_failed_attempts` 历史列表，且与 `completion_forced` 审计分裂 | 维护两套历史尝试、两套注入与两套强制放行代码 | Inspector 历史与既有失败尝试割裂 | 复用 `Failed` 结算、`previous_failure` 注入与 `completeWorkflowNode(force)` 保持单一事实来源 |
| **判定通道**：扩展 `outputContract` 或解析自由文本标记 | 模型易漂移、剥离易污染输出，违背「不解析文本判断意图」红线 | 无法覆盖 `text` 契约或 `additionalProperties: false` Schema | 强迫改结构化输出或输出混杂脏文本 | 独立宿主 MCP 工具在三维度均显著占优 |
| **缺判定处理**：触发“单次静默收尾自检” | 违背“无隐藏重试/收费”原则，与「每次发送撤销旧 token」及「输出取最后一条消息」冲突 | 引入额外超时与输出覆盖边界 | 隐藏延迟与费用不透明 | 已有 `force` 逃生门与重试入口，缺判定直接阻塞最透明可靠 |
| **状态建模**：新增数据库枚举 `WorkflowNodeStatus::Blocked` | 需修改 DB migration 及全链路状态机，漏改边缘分支风险高 | 每增一种等待原因都要膨胀底层枚举 | 与 `Pending` + `task_blocked` 投影在 UI 上无差异 | 复用 `Pending` 零迁移，且已逐项收口所有 `Pending` 交互假设 |
| **范围**：在本 ADR 同时纳入交互式节点（原 D4） | 替 [ora-space/circus#1158](https://github.com/ora-space/circus/issues/1158) 提前锁死判定模型来源与降级规则，且与 `completion.criteria` 概念重叠 | 导致 `SessionHostCapabilities` 组合膨胀与双工具顺序耦合 | 交互节点上出现两套验收标准入口 | 拆出交互式节点，交由 `ora-space/circus#1158` 或后续独立 ADR 推进 |
| **版本边界**：留在 `schemaVersion: 4` | `WireAgentConfig` 无 `deny_unknown_fields`，旧版 Desktop 会静默丢弃 `failureBlock` | 破坏版本边界自描述性 | 跨版本协作出现静默门禁失效 | 递增 `agentConfig.schemaVersion`（超集兼容）保证旧客户端 fail-closed |

## 风险与未决问题

### 风险与缓解

- **同会话自评的局限（Self-Bias 与先报后改）**：执行任务的 Agent 在同一上下文末尾自评可能偏宽松；此外由于判定走宿主 HTTP 通道而普通工具走 ACP 事件流，两者无全局顺序保证，理论上存在模型先报 `passed: true` 再改文件且未重报的可能。缓解：要求输出结构化 `reason` 与 `unmetCriteria`，判定通过后也在 Inspector 保留可读摘要供人工复核；将独立上下文 Verifier 留作后续演进。
- **不支持 HTTP MCP 的 Agent**：会持续落入 `missing` 阻塞态。缓解：编辑器与文档明确提示依赖工具调用能力，运行页保留二次确认的 `force` 放行逃生门。
- **重试的外部副作用**：重试重启新会话并在同一 workspace 执行，已发生的外部 API/命令副作用不会自动回滚；延续 `retry_chain` 保证整图失败恢复时仍可按需回滚工作区文件，界面明确提示。
- **OpenCode 进程级 MCP 可见性**：与 显式完成信号 ADR 一致，撤销后工具名在共享进程内可能仍可见；host server 仅认 token 与绑定，越权调用一律返回 `stale_attempt` / `not_awaiting`。

### 本决策未解决的问题（留待后续 ADR）

- 交互式（HITL）Agent 节点的自然语言验收与判定机制（由 [ora-space/circus#1158](https://github.com/ora-space/circus/issues/1158) 或后续独立 ADR 统一决定）。
- 独立干净上下文 Verifier Subagent、外部 Judge 模型或确定性命令 Hook（如未来扩展 `failureBlock.evaluator`）。
- `foreach` / `while` 复合容器内 Agent 节点的任务阻塞、项级重试与轮次结算语义。
- Cloud 端及 Cloud `v2-server` 对 `schemaVersion: 5` 与 `ora_report_task_verdict` 的执行支持。

### 已知实现边界

核心阻塞、重试及放行机制已验证。当前实现的已知边界如下。

- 判定存储目前使用所有运行共用的同步锁；取消事务及注册时的 SQLite 状态检查等待可能短暂延迟其他运行的判定回报或同一宿主 MCP 接收循环上的请求。后续可评估按运行隔离锁粒度和 I/O 等待。
- 当前回滚归属门禁识别参与回滚的当前阻塞行。人工重试后旧阻塞尝试的候选差异进入 `retry_chain`、新尝试以普通失败结算时，旧候选归属尚未单独检查，留待共享工作区归属的通用方案处理。
- 不同 Git checkpoint 提交标识可能对应相同 tree 内容；当前重叠候选排序门禁仅比较已记录的 checkpoint 标识，不读取 Git tree 比较内容，无法证明先后时可能保守拒绝按节点回滚。
- 整体检查点回滚按相同 checkpoint 标识、相同 Git tree 或严格时间证据判断安全的最早快照，无法证明时拒绝。
- 缺失判定快照省略 verdictId，读取方按无判定标识处理。

核心用例逐项记录直接证据与尚未验证的边界。
