---
status: proposed
---

# Agent 节点任务失败时阻塞工作流：独立宿主判定工具与确定性阻塞重试

当前工作流中的自动（非交互式）Agent 节点只要回合正常结束并满足输出格式（`Text` / `Structured`）就会自动推进下游；交互式 Agent 节点在开启 `autoAcceptAgentCompletion` 或人工未逐行核对时，同样可能把未达到任务预期目标的结果放行到后续节点。本决策在 `agentConfig` 中引入可选的 `failureBlock` 配置（有则开启、无则关闭，仅存自然语言判定标准），并将**语义判定**与**工作流引擎状态控制**彻底解耦：由宿主为节点注入独立的 loopback HTTP MCP 工具 `ora_report_task_verdict`（携带 per-attempt token），Agent 在完成任务后依据自然语言标准自评并回报结构化判定结果；若主回合正常结束但模型偶发漏调判定工具，引擎先在同会话静默补问最多 1 次（仅判定不重做任务），仍缺失再按 Fail-Closed 阻塞；工作流引擎在 attempt 结算后按统一的 `taskVerdict` 快照模型执行确定性的放行、阻塞（复用持久化 `Pending` 状态，不新增数据库枚举）、失败反馈与节点级恢复（自动节点支持基于原会话「继续修复」与开新会话「重新执行」，并提供二次确认的「人工确认并继续（`force`）」逃生门；交互式节点将判定失败汇入完成门禁并拦截 `autoAcceptAgentCompletion` 自动放行）。

本决策处于 `proposed` 状态，面向 [ora-space/circus#2006](https://github.com/ora-space/circus/issues/2006)（运行 [ora-space/circus#2012](https://github.com/ora-space/circus/issues/2012)）评审。影响面包括 `crates/application` 图模型与引擎、`crates/contracts` DTO 与请求契约、`crates/backend` 宿主 MCP server / 执行器 / 重试与通知、`crates/db` 节点重试事务、`packages/workflow-mock` / `packages/workflow-runtime` 以及 `packages/app-shell` 编辑器与运行页；不新增数据库表或状态枚举列，不迁移历史运行记录。含 `failureBlock` 的图升至 `agentConfig.schemaVersion: 5`，旧版 Desktop 与 Cloud（只认 v3）显式拒绝，不静默剥离。本期覆盖外层平图中的自动与交互式 Agent 节点；`foreach` / `while` 复合容器内的任务阻塞、独立外部 Judge LLM 调用（留待 #1158）与 Cloud 端执行不在本决策范围内。

## 继承与修改

继承[节点运行时编排](0-node-runtime-orchestration.md)、[交互式节点完成契约](20261021-interactive-node-completion.md)（下称 #385 ADR）、[交互式节点产出物声明](20261023-interactive-deliverable-contract.md)、[首轮确认与异常停靠](20261102-first-turn-confirmation.md)、[交互式节点显式完成信号](20261110-agent-completion-signal.md)（下称 #427 ADR）、[局部调试与停稳栅栏](20261124-debug-from-selected-execution.md)、[工作流显式选择 MCP](../agent/session/mcp/20260912-workflow-explicit-selection.md) 与[桌面注意力事实与通知](../../notification/0-attention-facts-and-click-to-navigate-toasts.md)。

| 前序约定 | 处理 | 当前规则 |
| --- | --- | --- |
| 根决策 D2/D5：持久化节点状态为 `Pending`/`Running`/`Succeeded`/`Failed`/`Cancelled`，同一 run 变更在 per-run 门与单事务提交 | 继承，并扩展 | 不新增数据库节点状态枚举；自动 Agent 节点任务判定失败/缺失时停靠为 `Pending` 并写入统一的 `payload.taskVerdict`，天然阻塞下游、不阻并行分支、不触发 `finish_run` |
| #385 D1/不变量 14：非交互式 Agent 节点不进入停靠 | 修改 | 开启 `failureBlock` 的自动 Agent 节点在判定失败或补问后仍缺失判定时进入 `Pending` 阻塞态，等待节点级恢复或显式人工放行；未开启 `failureBlock` 的自动节点行为不变 |
| #427 D1/不变量 3：宿主完成 MCP 工具仅注入交互式 `completionSignal: agent` 节点，非交互节点一律不注入 | 扩展 | 宿主 loopback MCP server 扩展独立工具 `ora_report_task_verdict`；对开启 `failureBlock` 的自动与交互式节点均按 per-attempt token 注入该工具；`ora_complete_workflow_step` 的注入与权限边界保持不变 |
| #427 D3/D4 & #385 D5：交互式节点完成门禁与 `autoAcceptAgentCompletion` | 扩展 | 开启 `failureBlock` 的交互式节点在 park 时把统一的 `taskVerdict` 及未通过/缺失状态物化为 `task_verdict_failed` / `task_verdict_missing` blocker；两类 blocker 阻止普通完成与 `autoAcceptAgentCompletion`，可由后续对话达标解除，或由人工显式 `force`（二次确认并留审计）覆盖 |
| 产出物声明 D1/D7 & #427 落地结果 3：`agentConfig.schemaVersion` 边界为 `3` / `4`，Cloud 仅认 `3` | 扩展 | 引入 `failureBlock` 字段并绑定 `agentConfig.schemaVersion: 5`；Desktop 接受缺省/`null`、`3`、`4`、`5`，拒绝 `<3`、`>5` 及低于 `5` 却携带 `failureBlock` 的非法组合；Cloud 继续拒绝非 `3` 版本 |
| 局部调试 D5：有活跃 `stopping` / `stop_failed` 调试栅栏时阻止其他修改入口，人工操作携带 `nodeRunId` | 继承，并扩展 | 新增自动节点阻塞恢复与强制放行操作（`retryBlockedWorkflowNode` / `forceCompleteBlockedWorkflowNode`）必须携带 `nodeRunId` 并在 per-run 门内检查调试栅栏（有活跃栅栏时返回 `workflow_debug_operation_active`） |
| 桌面通知根决策：节点停靠发布 `AttentionRequired`，载荷严禁携带模型输出或失败原文 | 继承，并扩展 | 自动 Agent 节点进入阻塞态后在落盘后发布注意力事实，仅携带节点标识与阻塞类别，不携带 `reason` 或 `unmetCriteria` 文本 |

## 决策

### D1：极简配置形状、`schemaVersion: 5` 与适用边界

在 `agentConfig` 中新增可选对象 `failureBlock`，采用**有则开启、无则关闭**的干净模型（不持久化 `{ enabled: false }` 等半残对象）：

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
  - 编辑器中提供「任务失败时阻塞工作流」开关：关闭开关时直接移除 `failureBlock` 字段（编辑器可在内存保留临时草稿防误触，不写入图），若无其他 v5 依赖则自然保持/恢复 v3/v4，避免关闭开关后残留半残对象导致版本号降级脏状态。
- **版本号与 fail-closed 兼容**：
  - 凡携带非 `null` 的 `failureBlock` 的节点，`agentConfig.schemaVersion` 必须为 `5`。
  - `schemaVersion` 为 `3`、`4` 或缺省/`null` 时出现 `failureBlock` 属于非法组合，解析直接返回图校验错误。
  - 升级至 `schemaVersion: 5` 保证旧版 Desktop 客户端（仅接受 `3`/`4`）打开含阻塞门禁的图时 **fail-closed 显式拒绝**，而非静默忽略；Cloud 调度门禁继续只认 `3`，自动拒绝 v5 图。
- **范围边界（一期）**：
  - 支持外层平图中的**自动（非交互式）Agent 节点**与**交互式（HITL）Agent 节点**。
  - `foreach` 与 `while` 复合容器内的节点暂不支持 `failureBlock`：编辑器 Inspector 中**直接灰显禁用并附一行说明**（不让用户填完点保存才报错），后端图结构校验同步显式拒绝。

### D2：独立宿主 MCP 判定工具、per-attempt token 与单次静默收尾自检

复用 #427 ADR 建立的独立宿主 loopback HTTP MCP server 架构，在不修改插件 MCP 白名单（`SessionMcpSelection::Explicit`）和不侵入用户 `outputContract` 的前提下，新增独立宿主工具：

```text
ora_report_task_verdict({
  "attemptToken": "<per-attempt token>",
  "passed": true | false,
  "reason": "简明的判定结论或失败原因",
  "unmetCriteria": ["未满足的判定条件 1", "..."]
}) -> { "accepted": true, "verdictId": "..." }
```

- **字段规范**：
  - `attemptToken`：必填字符串，由 host 在本次 prompt attempt 发送前生成，绑定 `(sessionId, attemptId)`。
  - `passed`：必填布尔值（`true` 表示任务满足标准，对应语义 `1`；`false` 表示任务未满足标准，对应语义 `0`），由 MCP 工具 Schema 严格校验。
  - `reason`：必填非空字符串（长度上限 2000 字符），说明判定依据或失败原因。
  - `unmetCriteria`：可选字符串数组（最多 20 条，每条上限 500 字符）；缺省规范化为空数组。
- **宿主能力与基础设施故障分离**：
  - `SessionHostCapabilities` 扩展任务判定能力（与 `WorkflowCompletion` 正交组合：自动节点仅开启判定工具；交互式 `end_turn` 节点仅开启判定工具；交互式 `agent` 信号节点同时暴露 `ora_complete_workflow_step` 与 `ora_report_task_verdict`）。
  - 工具仍为 host-owned 能力，不进入冻结图 `mcps` 或 `SessionMcpSelection::Explicit`，不改变「空集合不注入任何插件 MCP」的不变量。
  - **基础设施 fail-fast**：若宿主 loopback MCP server 初始化或向会话注入能力失败，直接按运行期基础设施故障报错，绝不伪装为模型漏调（`missing`）误导用户反复重试。
- **Prompt 注入与单次静默收尾自检（吸收模型偶发漏调）**：
  - 在 `assemble_workflow_prompt` 的 host-only attempt instruction 中注入冻结的 `criteria`、本次 `attemptToken` 与调用指令。
  - **最多 1 次轻量收尾自检**：若主回合正常结束（`EndTurn`）且本 attempt 尚未收到有效 verdict，引擎**不立即打断用户**，而是在关闭/停靠会话前，在同一会话内自动追加一条极短的受限收尾指令（「仅基于刚才的执行结果对照标准调用 `ora_report_task_verdict` 回报判定，禁止再修改文件或重复执行任务」），沿用同一 `attemptToken`，**严格上限 1 次**（该追问回合在会话记录中可见，且不覆盖主回合的业务输出文本）。
  - 若收尾自检后拿到有效 verdict，按其 `passed` 结果正常流转；若仍未收到有效 verdict（如所选模型不支持工具调用），再落入 `status: "missing"` 阻塞态，避免长上下文下偶发漏调造成误卡住。
- **Token 生命周期与多次调用语义**：
  - 每个 prompt attempt 签发独立 token；attempt 结束（结算、失败、取消、超时）、节点离开 `Pending`/`Running` 或会话停止时立即作废，迟到调用返回 `stale_attempt` / `not_awaiting`。
  - 同一 attempt 内多次调用 `ora_report_task_verdict` 允许覆盖更新并生成新 `verdictId`，以该 attempt 结束前**最后一次被接受的调用**为最终判定。

### D3：统一的 `taskVerdict` 快照模型与自动 Agent 节点阻塞状态机

自动节点与交互式节点共享**同一套**结构化判定快照 `taskVerdict`（单一事实来源，前后端共用 DTO 与卡片组件）：

```json
{
  "status": "failed",
  "verdictId": "vd_...",
  "reason": "单元测试 test_auth_refresh 失败，缺少错误码断言",
  "unmetCriteria": ["所有单元测试必须全部通过"],
  "criteriaSnapshot": "所有单元测试必须全部通过，且输出包含变更文件清单与风险说明",
  "attempt": 1,
  "evaluatedAt": "2026-12-16T02:40:00Z"
}
```

- `status` 枚举为 `"passed" | "failed" | "missing"`；当 `status == "missing"` 时，`verdictId` 为 `null`，`reason` 为固定系统键（前端按 i18n 展示「Agent 已完成执行，但未提交结构化判定结果」）。

开启 `failureBlock` 的自动（非交互式）Agent 节点在主回合（及必要时的 1 次收尾自检）结束后，**必须按「判定失败优先于输出契约失败」的顺序结算**，避免 `passed == false` 时因未生成最终结构化 JSON 而误触发 `StructuredOutput` 技术崩溃：

| Attempt 结算条件 | 引擎动作 | 持久化节点状态与快照 | 下游 / 并行分支 / 整图 |
| --- | --- | --- | --- |
| 有效 verdict 且 `passed == false`（无论 `outputContract` 是否满足） | 休眠释放活动会话进程（保留 `sessionId` 供按需 `session/load` 续修），原子提交 `Running -> Pending`，写入 `payload.taskVerdict`（`status: "failed"`） | `Pending` + `payload.taskVerdict` | **阻塞下游**；独立并行分支继续；`run.status` 保持 `Running`（DTO 投影 `AwaitingInput`）；跨重启保留 |
| 正常回合 + 1 次收尾自检后仍无有效 verdict | 休眠释放会话进程，**Fail-Closed** 原子提交 `Running -> Pending`，写入 `payload.taskVerdict`（`status: "missing"`）与输出契约满足标志 | `Pending` + `payload.taskVerdict` | 同上；UI 突出「继续修复 / 重试」与「人工确认并继续（`force`）」逃生门 |
| 正常回合 + 有效 verdict 且 `passed == true` + 输出契约通过 | 正常 `complete_node`，记录 `payload.taskVerdict`（`status: "passed"`） | `Succeeded` | 正常派发下游节点 |
| 正常回合 + 有效 verdict 且 `passed == true` + 输出契约失败（`StructuredOutput`） | 按既有 `StructuredOutput` 技术失败处理（走节点级自动重试，耗尽后 `Failed`） | `Running`（重试等待）或 `Failed` | 防止非法结构化数据流入下游 |
| 宿主 MCP 注入失败、`Refusal`、未知 `StopReason`、静默超时、会话崩溃 | 保持既有自动 Agent 失败路径（走节点级自动重试，耗尽后 `Failed`） | `Running`（重试等待）或 `Failed` | 不伪装成任务语义阻塞 |
| `Cancelled`（用户取消运行） | 按整图取消语义收敛 | `Cancelled` | 立即撤销 token 并结束 |

- **保留 `sessionId` 且不常驻空转进程**：阻塞时释放活跃运行时进程避免长期挂起消耗内存，但持久化绑定 `sessionId` 与完整 transcript；用户选择「继续修复」时通过既有 `session/load` 按需恢复原上下文，跨重启同样可用。
- **不触发自动重试**：语义判定失败不走节点级自动重试，交由用户查看原因后选择续修、重跑或人工放行，避免盲目重复外部副作用与隐性费用。

### D4：交互式 Agent 节点的判定门禁协同与自动放行拦截

开启 `failureBlock` 的交互式（HITL）Agent 节点继续复用既有 `Pending` 停靠与原会话多轮对话机制，将同一份 `taskVerdict` 写入 `payload.taskVerdict` 并汇入 `payload.completion`：

- **停靠结算（park）**：
  - 节点每轮（含自动首轮与人类回合）正常结束时，若未收到 verdict 同样先执行 D2 的最多 1 次轻量收尾自检，随后将最终 `taskVerdict` 写入快照并记录 `failureBlockEnabled: true`。
  - 若本轮没有更精确的异常停靠 blocker（如 `turn_stopped`、`turn_truncated`、`turn_refused`、`turn_unknown`、`structured_invalid`、`output_missing`），则按 `taskVerdict.status` 追加判定 blocker：
    - `"failed"` → 追加 `task_verdict_failed`；
    - `"missing"` → 追加 `task_verdict_missing`；
    - `"passed"` → 不追加判定 blocker。
- **拦截普通完成与 `autoAcceptAgentCompletion`**：
  - `ready` 继续按「blockers 为空且非 provisional」推导，存在 `task_verdict_failed` 或 `task_verdict_missing` 时 `ready = false`。
  - **拦截自动接受**：即使节点配置了 `autoAcceptAgentCompletion: true` 且 Agent 在非首轮调用了 `ora_complete_workflow_step`，只要本轮存在判定 blocker，完成门禁拒绝推进，自动接受不执行，节点保持停靠。
  - **用户修正与 `force` 兜底**：用户在原会话继续发消息修正并回报 `passed: true` 后解除判定 blocker；与 `completion.files` 一致，允许用户在二次确认后通过显式 `force: true` 覆盖判定 blocker 推进（记录 `completion_forced` 审计；首轮若同时存在 `turn_unconfirmed`，遵循 #427 D3 必须同时带 `confirmInitialTurn: true`）。

### D5：自动 Agent 节点的两种节点级恢复路径与人工放行逃生门

为阻塞中的自动 Agent 节点提供**原地继续修复 / 全新重跑**以及**人工确认并继续（`force`）**，均严格绑定 `nodeRunId` 并在 per-run 排他门 + 单 SQLite `Immediate` 事务内校验：

#### 1. 节点级恢复：`retryBlockedWorkflowNode`

```json
{
  "runId": "run-1",
  "nodeRunId": "nr-42",
  "mode": "continue",
  "additionalPrompt": "请先修复 test_auth_refresh 的 mock 路径后再跑单测"
}
```

- `mode` 枚举：
  - `"continue"`（默认，推荐）：**基于原会话上下文继续修复**。事务将当前阻塞行软删（`is_deleted = 1`，保留历史记录），新建下一 attempt 行并继承原 `sessionId`；派发时按需 `session/load` 恢复原会话并发送增量纠偏指令（包含上次未满足条件与用户 `additionalPrompt`，若 `additionalPrompt` 为空则发送标准续修指令）。若原会话不可恢复（例如外部 session 文件丢失），显式返回可识别错误引导用户切 `"restart"`。
  - `"restart"`：**全新重新执行**。软删旧阻塞行、新建下一 attempt 行并启动全新会话，在 `assemble_workflow_prompt` 中注入上次未满足条件与可选 `additionalPrompt`。
- **公共事务约束**：
  1. 若存在活跃调试停稳栅栏（`stopping` / `stop_failed`），返回 `workflow_debug_operation_active`。
  2. 校验 `run.status == Running`、`nodeRunId` 为当前有效阻塞行（`is_deleted == 0 && status == Pending && payload.taskVerdict != null`）且节点为自动 Agent 节点；否则返回冲突错误要求刷新。
  3. **不修改任何上游 `Succeeded` 节点，不撤回上游变量，不中断独立并行分支**。
  4. 提交后发布 `AppEvent::WorkflowRunInvalidated { run_id }` 并直接派发新 attempt；重试判定成功后 `Succeeded` 自动恢复下游，再次失败则再次进入阻塞态。

#### 2. 人工逃生门：`forceCompleteBlockedWorkflowNode`

```json
{
  "runId": "run-1",
  "nodeRunId": "nr-42"
}
```

- 用于用户复核产出后确认任务已达标（特别是 `status: "missing"` 或模型判定过于严苛时），**避免任何情况下卡死工作流**。
- **门禁底线**：在 per-run 门内校验调试栅栏、有效阻塞行及**本 attempt 已满足 `outputContract`**（若 `Structured` 输出本身不合法，拒绝 `force`，防止非法数据结构流入下游导致后续节点崩溃；此时引导用户「继续修复」或「重新执行」）。
- **审计留痕**：同一事务将节点置为 `Succeeded`、写入 `payload.taskBlockForced: { by: "human", forcedStatus: "failed" | "missing", at: ... }`，随后派发下游恢复工作流。

#### 3. 取消与重启语义

- 阻塞态（`Pending` + `taskVerdict`）在 Desktop 重启后由 boot sweep 原样保留，用户重启后仍可选择继续修复、重新执行或 `force` 放行；
- 阻塞态时用户取消整次工作流，节点收敛为 `Cancelled`；
- 恢复派发后尚在 `Running` 期间发生重启，按既有自动 Agent 的 `interrupted_by_restart` 语义处理。

### D6：统一运行投影、注意力通知与前端交互

- **运行投影（纯 `payload` 读取，不读历史/workspace）**：
  - `GetWorkflowRun` 读取统一的 `payload.taskVerdict`，保持 1.5s 轮询零额外 IO。
  - 前端 `run-projection.ts` 对 `status == "pending"` 且带未通过/缺失 `taskVerdict` 的自动节点派生视觉态 `task_blocked`（徽标「任务未达标」/「待确认判定」），与交互式「等待参与」视觉区分。
- **桌面通知（`AttentionRequired`）**：
  - 自动 Agent 节点提交阻塞态落盘后发布 `AttentionRequired` 事实，点击跳转对应运行与节点；严格遵守隐私红线，**严禁携带 `reason`、`unmetCriteria` 或模型输出文本**。
- **前端统一组件与交互**：
  - **编辑器 Inspector**：在顶层 Agent 节点（自动与交互模式均可见）提供简洁开关 + 自然语言判定标准输入框；`foreach`/`while` 容器内节点直接灰显并附一行说明。
  - **运行页统一「任务判定卡片」**（自动与交互节点共用同一组件渲染 `taskVerdict`）：
    - 展示判定状态、失败原因（`reason`）、未满足条件列表（`unmetCriteria`）、判定标准快照与尝试次数；
    - **自动节点阻塞操作区**：主操作「继续修复」（带可选补充提示词输入框，`mode: "continue"`），次操作「重新执行」（`mode: "restart"`）与「人工确认并继续（`force`，二次确认，输出契约不满足时禁用并提示原因）」；
    - **交互节点阻塞操作区**：禁用普通「确认并完成」，主操作引导「继续当前步骤」，次操作保留二次确认「仍然完成（`force`）」。

### D7：与既有契约及后续演进的边界

- **与 `completion.files`（`20261023`）正交**：交互式节点同时配置 `completion.files` 与 `failureBlock` 时，两者各自产出独立 blocker，均须满足才可普通完成或自动接受。
- **与 `completion.criteria` / 独立 Judge（#1158）解耦**：本决策由执行任务的 Agent 自主完成语义判定，不新增外部模型目录或独立凭据；未来 #1158 可作为独立配置共存。
- **与节点级统一失败路由 `failBranch`（#1853）解耦**：`failureBlock` 触发的是「任务语义未达标 → 阻塞等待人工处理」（`Pending`），而非引擎终态 `Failed`，因此**不触发 `failBranch`**；技术性执行故障且自动重试耗尽才走 `Failed` / `failBranch`。

## 不变量

1. 未配置 `failureBlock` 的自动与交互式 Agent 节点行为与升级前完全一致，不注入 `ora_report_task_verdict`，不生成判定 token，不改变 `schemaVersion`。
2. `agentConfig.schemaVersion < 5` 时携带 `failureBlock`、`criteria` 为空或在 `foreach`/`while` 容器内携带 `failureBlock` 均在图校验阶段被拒绝；关闭开关时移除 `failureBlock` 字段，不留半残对象。
3. `ora_report_task_verdict` 是独立宿主能力，不进入 `SessionMcpSelection::Explicit`，不修改插件 MCP 白名单，不污染用户 `outputContract` 或业务输出变量；宿主 MCP 注入失败直接 fail-fast 报错，不伪装为 `missing`。
4. 判定回报严格绑定签发它的 `(sessionId, attemptId)`；跨会话、旧 attempt、已结束/已取消节点的调用一律拒绝，不改变持久状态。
5. 主回合正常结束且漏调判定工具时，引擎最多自动在同会话执行 1 次轻量收尾自检（不覆盖主回合业务输出）；仍缺失时按 Fail-Closed 进入 `missing` 阻塞，绝不静默放行，也不进行无界隐式重试。
6. 结算顺序满足「`passed == false` 优先于 `outputContract` 失败处理」：收到明确失败判定直接进入阻塞态，不因未产出最终结构化 JSON 误报 `StructuredOutput` 技术崩溃；但无论正常推进还是自动节点 `force` 放行，流入下游前均须满足 `outputContract`。
7. 开启 `failureBlock` 的交互式 Agent 节点在存在 `task_verdict_failed` 或 `task_verdict_missing` 时 `ready = false`，普通完成与 `autoAcceptAgentCompletion` 均被拒绝；仅在后续回合回报 `passed == true` 后解除，或经显式二次确认 `force` 覆盖并写入完整 `completion_forced` 审计。
8. 自动 Agent 节点进入阻塞态时不阻塞无依赖的并行分支，不触发 `finish_run`，跨 Desktop 重启保留阻塞态。
9. `retryBlockedWorkflowNode` 与 `forceCompleteBlockedWorkflowNode` 均严格校验 `nodeRunId` 与活跃调试栅栏；恢复操作在单事务内软删旧阻塞行并新建下一 attempt，绝不重跑上游已完成节点或撤回上游变量；`force` 放行必写 `taskBlockForced` 审计。
10. 自动与交互节点共享同一 `taskVerdict` 快照结构；`GetWorkflowRun` 读取投影仅解析持久化 `payload`，不读会话历史、不做模型调用、不做 workspace 扫描；`AttentionRequired` 通知事实仅在落盘后发出且绝不携带 `reason`、`unmetCriteria` 或模型输出文本。

## 为什么不是这些替代方案

按**可靠性、可扩展性、用户易用性**三个维度对比备选方案：

| 维度 / 替代方案 | 可靠性取舍 | 可扩展性取舍 | 用户易用性取舍 | 否决原因 |
| --- | --- | --- | --- | --- |
| **判定通道**：扩展 `outputContract` 或解析自由文本标记 | 模型易漂移、剥离易污染输出，且违背「不解析文本判断意图」红线 | 无法覆盖 `text` 契约或 `additionalProperties: false` Schema | 强迫改结构化输出或输出混杂脏文本 | 宿主 MCP 工具在三维度均显著占优 |
| **判定通道**：强制引入独立 Judge LLM 调用（#1158 方向） | 引入额外外部调用、凭据与超时失败面 | 需配套独立模型目录与计费配置 | 增加每次执行的延迟与隐性 Token 费用 | 留作 #1158 独立演进，不强绑本机制 |
| **状态建模**：新增数据库枚举 `WorkflowNodeStatus::Blocked` | 需修改 DB migration 及全链路调度/取消/恢复/调试/DTO 分支，一致性风险高 | 每增一种等待原因都要膨胀持久化枚举 | UI 体验与 `Pending` + 投影派生态无差异 | 复用 `Pending` + 统一 `payload.taskVerdict` 零迁移且天然满足阻塞/并行/重启不变量 |
| **缺失判定降级**：零补问直接硬卡死（且无 `force` 逃生门） | 虽守住门禁底线，但模型偶发漏调或不支持工具时极易造成“任务做完却死锁卡住” | 难以兼容弱工具调用模型 | 体验极差，用户被迫重跑已完成的步骤 | 采用「最多 1 次同会话静默收尾自检 + `force` 二次确认逃生门」兼顾可靠与顺滑 |
| **缺失判定降级**：完全 Fail-Open 放行 | 模型漏调时未达标产出直接流入下游，违背核心目标 | 中 | 用户误以为有门禁保护却被静默绕过 | 不能牺牲核心门禁可靠性 |
| **自动节点重试**：仅允许开新会话冷重跑，不支持基于原会话继续修复 | 重跑丢失分析上下文，可能破坏已改对的文件 | 无法复用既有 `session/load` 恢复能力 | 慢、烧 Token，违背 Cursor/Claude Code 原地迭代直觉 | 同时提供默认「继续修复（`continue`）」与可选「重新执行（`restart`）」 |
| **版本边界**：留在 `schemaVersion: 4` 或保留 `{ enabled: false }` 半残对象 | 旧 v4 客户端会静默忽略阻塞配置；半残对象易引发前端版本号降级脏状态 | 破坏版本边界自描述性 | 跨版本协作出现静默失效 | 升至 `schemaVersion: 5` 且关闭时直接移除字段 |

## 风险、未决问题与落地顺序

### 风险与缓解

- **同会话收尾自检的额外开销**：仅在主回合正常结束且模型漏调判定工具时触发，严格最多 1 次，且限制仅回报判定不重做任务；正常主动调用工具的回合零额外开销。
- **原会话不可恢复（`"continue"` 模式）**：若外部 provider session 文件缺失或无法 `session/load`，服务端显式返回可识别错误，前端引导用户一键切换为「重新执行（`"restart"`）」。
- **重试的外部副作用**：文件保留在同一 workspace，已发生的外部 API/命令副作用不会自动回滚（与既有自动重试和局部调试一致）；界面在重试区明确提示，鼓励用户通过「继续修复」增量纠偏。
- **OpenCode 进程级 MCP 可见性**：与 #427 一致，撤销后工具名在共享进程内可能仍可见；host server 仅认 token 与绑定，越权调用一律返回 `stale_attempt` / `not_awaiting`。

### 本决策未解决的问题（留待后续 ADR）

- `foreach` / `while` 复合容器内 Agent 节点的任务阻塞、项级重试与轮次结算语义。
- Cloud 端执行支持（需待 Cloud 调度器与 Node 宿主 MCP 通道支持 `schemaVersion: 5` 与 `ora_report_task_verdict` 后另行决策）。

### 落地顺序

1. **阶段 1（本运行：ADR 评审）**：本 ADR 经评审修改并标记为 `approved`，补充 `specs/test-cases/desktop/core/workflow/` 对应核心测试用例。
2. **阶段 2（实现运行：Desktop 后端 + 前端）**：
   - `crates/application` / `packages/workflow-mock` / `workflow-runtime`：落地极简 `failureBlock`、`schemaVersion: 5`、校验与容器灰显边界；
   - `crates/backend` / `crates/db` / `crates/contracts`：扩展宿主 MCP server（`ora_report_task_verdict`）、单次静默收尾自检、`passed == false` 优先结算、统一 `taskVerdict` 快照、`retryBlockedWorkflowNode`（`continue` / `restart`）、`forceCompleteBlockedWorkflowNode`、交互节点判定 blocker 与 `AttentionRequired`；
   - `packages/app-shell`：落地编辑器配置与容器灰显提示、运行页统一「任务判定卡片」与两类节点操作区。
3. **阶段 3（落地运行：ADR 同步）**：实现 PR 合并后，将本 ADR 状态更新为 `implemented`，按最终实现同步正文并在核心测试用例登记直接测试证据。
