---
status: proposed
---

# Agent 节点任务失败时阻塞工作流：独立宿主判定工具与确定性阻塞重试

当前工作流中的自动（非交互式）Agent 节点只要回合正常结束并满足输出格式（`Text` / `Structured`）就会自动推进下游；交互式 Agent 节点在开启 `autoAcceptAgentCompletion` 或人工未逐行核对时，同样可能把未达到任务预期目标的结果放行到后续节点。本决策在 `agentConfig` 中引入可选的 `failureBlock` 配置（开关 + 自然语言判定标准），并将**语义判定**与**工作流引擎状态控制**彻底解耦：由宿主为节点注入独立的 loopback HTTP MCP 工具 `ora_report_task_verdict`（携带 per-attempt token），Agent 在完成任务后依据自然语言标准自评并回报结构化判定结果；工作流引擎在 attempt 结算后按判定结果执行确定性的放行、阻塞（复用持久化 `Pending` 状态，不新增数据库枚举）、失败反馈与节点级重试恢复。自动与交互式 Agent 节点共享同一套配置与判定工具契约，自动节点阻塞后支持直接重跑或补充提示词重跑当前节点，交互式节点阻塞后将判定失败汇入完成门禁并拦截 `autoAcceptAgentCompletion` 自动放行。

本决策处于 `proposed` 状态，面向 [ora-space/circus#2006](https://github.com/ora-space/circus/issues/2006)（运行 [ora-space/circus#2012](https://github.com/ora-space/circus/issues/2012)）评审。影响面包括 `crates/application` 图模型与引擎、`crates/contracts` DTO 与请求契约、`crates/backend` 宿主 MCP server / 执行器 / 重试与通知、`crates/db` 节点重试事务、`packages/workflow-mock` / `packages/workflow-runtime` 以及 `packages/app-shell` 编辑器与运行页；不新增数据库表或状态枚举列，不迁移历史运行记录。含 `failureBlock` 的图升至 `agentConfig.schemaVersion: 5`，旧版 Desktop 与 Cloud（只认 v3）显式拒绝，不静默剥离。本期覆盖外层平图中的自动与交互式 Agent 节点；`foreach` / `while` 复合容器内的任务阻塞、独立外部 Judge LLM 调用（留待 #1158）与 Cloud 端执行不在本决策范围内。

## 继承与修改

继承[节点运行时编排](0-node-runtime-orchestration.md)、[交互式节点完成契约](20261021-interactive-node-completion.md)（下称 #385 ADR）、[交互式节点产出物声明](20261023-interactive-deliverable-contract.md)、[首轮确认与异常停靠](20261102-first-turn-confirmation.md)、[交互式节点显式完成信号](20261110-agent-completion-signal.md)（下称 #427 ADR）、[局部调试与停稳栅栏](20261124-debug-from-selected-execution.md)、[工作流显式选择 MCP](../agent/session/mcp/20260912-workflow-explicit-selection.md) 与[桌面注意力事实与通知](../../notification/0-attention-facts-and-click-to-navigate-toasts.md)。

| 前序约定 | 处理 | 当前规则 |
| --- | --- | --- |
| 根决策 D2/D5：持久化节点状态为 `Pending`/`Running`/`Succeeded`/`Failed`/`Cancelled`，同一 run 变更在 per-run 门与单事务提交 | 继承，并扩展 | 不新增数据库节点状态枚举；自动 Agent 节点任务判定失败/缺失时停靠为 `Pending` 并写入 `payload.taskBlock`，天然阻塞下游、不阻并行分支、不触发 `finish_run` |
| #385 D1/不变量 14：非交互式 Agent 节点不进入停靠 | 修改 | 开启 `failureBlock` 的自动 Agent 节点在判定失败或缺失判定结果时进入 `Pending` 阻塞态，等待显式节点重试；未开启 `failureBlock` 的自动节点行为不变 |
| #427 D1/不变量 3：宿主完成 MCP 工具仅注入交互式 `completionSignal: agent` 节点，非交互节点一律不注入 | 扩展 | 宿主 loopback MCP server 扩展独立工具 `ora_report_task_verdict`；对开启 `failureBlock` 的自动与交互式节点均按 per-attempt token 注入该工具；`ora_complete_workflow_step` 的注入与权限边界保持不变 |
| #427 D3/D4 & #385 D5：交互式节点完成门禁与 `autoAcceptAgentCompletion` | 扩展 | 开启 `failureBlock` 的交互式节点在 park 时把未通过/缺失判定物化为 `task_verdict_failed` / `task_verdict_missing` blocker；两类 blocker 阻止普通完成与 `autoAcceptAgentCompletion`，可由后续对话达标解除，或由人工显式 `force`（二次确认并留审计）覆盖 |
| 产出物声明 D1/D7 & #427 落地结果 3：`agentConfig.schemaVersion` 边界为 `3` / `4`，Cloud 仅认 `3` | 扩展 | 引入 `failureBlock` 字段并绑定 `agentConfig.schemaVersion: 5`；Desktop 接受缺省/`null`、`3`、`4`、`5`，拒绝 `<3`、`>5` 及低于 `5` 却携带 `failureBlock` 的非法组合；Cloud 继续拒绝非 `3` 版本 |
| 局部调试 D5：有活跃 `stopping` / `stop_failed` 调试栅栏时阻止其他修改入口，人工操作携带 `nodeRunId` | 继承，并扩展 | 新增 `retryBlockedWorkflowNode` 必须携带 `nodeRunId` 并在 per-run 门内检查调试栅栏（有活跃栅栏时返回 `workflow_debug_operation_active`） |
| 桌面通知根决策：节点停靠发布 `AttentionRequired`，载荷严禁携带模型输出或失败原文 | 继承，并扩展 | 自动 Agent 节点进入 `taskBlock` 阻塞态后在落盘后发布注意力事实，仅携带节点标识与阻塞类别，不携带 `reason` 或 `unmetCriteria` 文本 |

## 决策

### D1：配置形状、`schemaVersion: 5` 与适用边界

在 `agentConfig` 中新增可选对象 `failureBlock`：

```json
{
  "schemaVersion": 5,
  "failureBlock": {
    "enabled": true,
    "criteria": "所有单元测试必须全部通过，且输出包含变更文件清单与风险说明"
  }
}
```

- **开启与校验**：
  - `failureBlock` 缺省、`null` 或 `enabled: false` 表示关闭，节点行为与既有完全一致。
  - `failureBlock.enabled == true` 时，`criteria` 必须为去首尾空白后非空的字符串，长度上限 4000 字符；为空或超长在图校验与导入校验阶段直接拒绝。
  - 编辑器关闭开关时清空 `failureBlock`（或仅保留未配置态），避免残留无效配置迫使图保持高版本。
- **版本号与 fail-closed 兼容**：
  - 凡携带非 `null` 的 `failureBlock`（即使 `enabled: false` 或配置完整）的节点，`agentConfig.schemaVersion` 必须为 `5`。
  - `schemaVersion` 为 `3`、`4` 或缺省/`null` 时出现 `failureBlock` 属于非法组合，解析直接返回图校验错误。
  - 选择升级至 `schemaVersion: 5` 而非留在 `4`，是为了保证旧版 Desktop 客户端（仅接受 `3`/`4`）打开含阻塞门禁的图时 **fail-closed 显式拒绝**，而不是静默忽略未知字段导致未达标产出直接流入下游；Cloud 调度门禁继续只认 `3`，自动拒绝 v5 图。
- **范围边界（一期）**：
  - 支持外层平图中的**自动（非交互式）Agent 节点**与**交互式（HITL）Agent 节点**。
  - `foreach` 与 `while` 复合容器内的节点若开启 `failureBlock`，在图结构校验阶段明确拒绝（避免首期引入容器轮次账本阻塞与恢复的复杂语义，留待后续 ADR 扩展）。

### D2：独立宿主 MCP 判定工具与 per-attempt token 绑定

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
  - `passed`：必填布尔值（`true` 表示任务满足标准，对应语义 `1`；`false` 表示任务未满足标准，对应语义 `0`）。不接受模糊字符串，由 MCP 工具 Schema 在入口层严格校验。
  - `reason`：必填非空字符串（长度上限 2000 字符，超长在接收端截断或拒绝校验），说明判定依据或失败原因。
  - `unmetCriteria`：可选字符串数组（最多 20 条，每条上限 500 字符）；当 `passed == false` 时建议/要求提供未满足条目列表，缺省规范化为空数组。
- **宿主能力与权限隔离**：
  - `SessionHostCapabilities` 扩展任务判定能力（与 `WorkflowCompletion` 正交组合：自动节点仅开启判定工具；交互式 `end_turn` 节点仅开启判定工具；交互式 `agent` 信号节点同时暴露 `ora_complete_workflow_step` 与 `ora_report_task_verdict`）。
  - 工具仍为 host-owned 能力，不进入冻结图 `mcps` 或 `SessionMcpSelection::Explicit`，不改变「空集合不注入任何插件 MCP」的既有不变量。
  - 与 `ora_complete_workflow_step` 保持职责解耦：前者表达「流程完成意图」，后者表达「对照自然语言标准的语义判定结果」，互不替代。
- **Prompt 注入**：
  - 在 `assemble_workflow_prompt` 的 host-only attempt instruction（不污染用户保存的 prompt 配置）中注入：冻结的 `criteria` 文本、本 attempt 的 `attemptToken` 以及明确指令（完成任务后对照标准自评并调用 `ora_report_task_verdict`）。
- **Token 生命周期与多次调用语义**：
  - 每个 prompt attempt 签发独立 token；attempt 结束（结算、失败、取消、超时）、节点离开 `Pending`/`Running` 或会话停止时立即作废，迟到调用返回 `stale_attempt` / `not_awaiting`。
  - 同一 attempt 内多次调用 `ora_report_task_verdict` 允许覆盖更新并生成新 `verdictId`（以该 attempt 结束前**最后一次被接受的调用**为最终判定，允许 Agent 在发现疏漏并补救后重新汇报 `passed: true`）。
  - attempt 因崩溃、超时或取消异常中止时，丢弃未结算的判定记录。

### D3：自动 Agent 节点的结算与 `Pending` + `payload.taskBlock` 阻塞状态机

开启 `failureBlock` 的自动（非交互式）Agent 节点在收到 `PromptSessionEvent::Completed` 后，先按既有流程停止会话（`stop_session`，释放进程资源）、计算 `file_changes` 与 `outputContract`，再依据本 attempt 的判定结果决定引擎状态转换：

| Attempt 结算条件 | 引擎动作 | 持久化节点状态与快照 | 下游 / 并行分支 / 整图 |
| --- | --- | --- | --- |
| `EndTurn`（或既有允许完成原因）+ 输出契约通过 + 有效 verdict 且 `passed == true` | 正常 `complete_node`，并在输出元数据记录本次 `verdict` | `Succeeded` | 正常派发下游节点 |
| 正常回合结束 + 有效 verdict 且 `passed == false` | 原子提交 `Running -> Pending`，写入 `payload.taskBlock`（`kind: "verdict_failed"`） | `Pending` + `payload.taskBlock` | **阻塞下游**；独立并行分支继续；`run.status` 保持 `Running`（DTO 投影 `AwaitingInput`）；跨重启保留 |
| 正常回合结束 + 本 attempt 未收到有效 verdict | **Fail-Closed**：原子提交 `Running -> Pending`，写入 `payload.taskBlock`（`kind: "verdict_missing"`） | `Pending` + `payload.taskBlock` | 同上，绝不静默当成成功放行 |
| 输出契约失败（`StructuredOutput`）、`Refusal`、未知 `StopReason`、静默超时、会话崩溃 | 保持既有自动 Agent 失败路径：先走节点级自动重试（若配置），耗尽后 `Failed` | `Running`（重试等待）或 `Failed` | 不进入 `taskBlock`；与技术执行故障语义分离 |
| `Cancelled`（用户取消运行） | 按整图取消语义收敛 | `Cancelled` | 立即撤销 token 并结束 |

`payload.taskBlock` 快照结构：

```json
{
  "kind": "verdict_failed",
  "verdictId": "vd_...",
  "passed": false,
  "reason": "单元测试 test_auth_refresh 失败，缺少错误码断言",
  "unmetCriteria": ["所有单元测试必须全部通过"],
  "criteriaSnapshot": "所有单元测试必须全部通过，且输出包含变更文件清单与风险说明",
  "attempt": 1,
  "blockedAt": "2026-12-16T02:40:00Z"
}
```

- 当 `kind == "verdict_missing"` 时，`verdictId` 为 `null`、`passed` 为 `null`、`reason` 为固定的系统提示键（前端按 i18n 展示「Agent 未提交任务判定结果」）。
- **为何在阻塞时停止会话（`stop_session`）**：自动节点阻塞后用户可能数小时或跨重启后才点击重试；立即释放 Agent 进程避免僵尸会话与内存泄漏，同时保留完整 transcript 供用户审阅，重试时新建干净会话并注入失败摘要与补充提示词。
- **为何不触发自动重试**：语义判定失败意味着模型按当前指令已经执行完毕但产出未达预期，盲目自动重跑易造成重复副作用与隐性 Token 消耗；交给用户审阅失败原因后决定直接重试或补充指引更可靠。

### D4：交互式 Agent 节点的判定门禁协同与自动放行拦截

开启 `failureBlock` 的交互式（HITL）Agent 节点继续复用既有 `Pending` 停靠与原会话多轮对话机制，将任务判定结果作为独立维度汇入 `payload.completion`：

- **停靠结算（park）**：
  - 节点每轮（含自动首轮与人类回合）正常结束并写入 `payload.completion` 时，绑定刚结算 attempt 的最新 verdict，写入 `payload.completion.taskVerdict`（`{ verdictId, passed, reason, unmetCriteria, reportedAt }`，缺失时为 `null`）与 `payload.completion.failureBlockEnabled: true`。
  - 若本轮没有更精确的异常停靠 blocker（如 `turn_stopped`、`turn_truncated`、`turn_refused`、`turn_unknown`、`structured_invalid`、`output_missing`），则按 verdict 状态追加判定 blocker：
    - `passed == false` → 追加 `task_verdict_failed`；
    - 无有效 verdict → 追加 `task_verdict_missing`；
    - `passed == true` → 不追加判定 blocker。
  - 带有 `task_verdict_failed` 或 `task_verdict_missing` 的停靠，`parkKind` 仍保持 `awaiting_user`（因为等待用户继续对话修正），但投影层显式暴露判定状态供卡片高亮失败原因与未满足条件。
- **拦截普通完成与 `autoAcceptAgentCompletion`**：
  - `ready` 继续按「blockers 为空且非 provisional」推导，因此存在 `task_verdict_failed` 或 `task_verdict_missing` 时，`ready = false`。
  - **拦截自动接受**：即使节点配置了 `autoAcceptAgentCompletion: true` 且 Agent 在非首轮调用了 `ora_complete_workflow_step`，只要本轮存在 `task_verdict_failed` 或 `task_verdict_missing`，完成门禁拒绝推进，自动接受不执行，节点保持停靠。
  - **用户修正与恢复**：用户在原会话继续发消息（开启新人类回合），Agent 修正任务并再次调用 `ora_report_task_verdict({ passed: true, ... })`；本轮 park 后判定 blocker 自动清除，按原有确认或 `autoAcceptAgentCompletion` 流程推进下游。
  - **`force` 兜底边界**：与 `completion.files` 门禁一致，`task_verdict_failed` / `task_verdict_missing` 允许用户在二次确认后通过显式 `force: true` 覆盖推进（记录 `completion_forced` 审计，包含实际覆盖的判定 blocker；首轮若同时存在 `turn_unconfirmed`，遵循 #427 D3 必须同时带 `confirmInitialTurn: true`）。

### D5：自动 Agent 节点的节点级重试与工作流恢复

为阻塞中的自动 Agent 节点新增显式操作接口 `retryBlockedWorkflowNode`：

```json
{
  "runId": "run-1",
  "nodeRunId": "nr-42",
  "additionalPrompt": "请先运行 cargo test -p auth 定位失败用例后再修复"
}
```

- **事务前置校验（per-run 排他门 + 单 SQLite `Immediate` 事务）**：
  1. 若存在活跃的调试停稳栅栏（`stopping` / `stop_failed`），返回 `workflow_debug_operation_active`。
  2. 校验 `run.status == Running`。
  3. 校验 `nodeRunId` 指向当前有效行（`is_deleted == 0`），且 `status == Pending`、存在 `payload.taskBlock`、对应节点为非交互式 Agent 节点；若行已变更或已重试，返回状态冲突错误要求前端刷新。
  4. `additionalPrompt` 为可选字符串（去首尾空白后为空视为未提供；长度上限 4000 字符）。
- **状态迁移与上游隔离**：
  1. 将当前阻塞行标记软删（`is_deleted = 1`），完整保留其 `payload.taskBlock` 与历史会话链接，供 Inspector 历史尝试区追溯。
  2. 在同一事务内新建下一条 attempt 行（`attempt = prev.attempt + 1`，继承 `scope_id`、`input`、`retry_chain` 基线），置为 `status = Running`，在 `payload` 写入 `retryContext`（记录上次阻塞的 `reason`、`unmetCriteria`、`kind` 及本次 `additionalPrompt`）。
  3. **不修改任何上游 `Succeeded` 节点，不撤回上游变量，不中断独立并行分支**。
  4. 事务提交后发布 `AppEvent::WorkflowRunInvalidated { run_id }`，随后直接派发新 attempt。
- **新 attempt 执行与工作流恢复**：
  - `drive_agent_node` 启动全新会话，在 `assemble_workflow_prompt` 中自动注入「上次任务判定未通过的原因与未满足条件」以及用户的 `additionalPrompt`（若有），并签发新的 `attemptToken`。
  - 新 attempt 判定为 `passed == true` 时正常 `complete_node` → `Succeeded`，调度器重算 DAG 并派发下游节点，**工作流自动恢复**；再次失败则再次进入 `Pending` + `payload.taskBlock`，可继续循环重试。
- **取消与重启语义**：
  - 阻塞态（`Pending` + `taskBlock`）在 Desktop 重启后由 boot sweep 原样保留，用户重启后可继续查看失败详情并重试；
  - 阻塞态时用户取消整次工作流，节点按取消语义收敛为 `Cancelled`；
  - 重试已派发但尚在 `Running` 期间发生重启，按既有自动 Agent 的 `interrupted_by_restart` 语义处理。

### D6：运行投影、注意力通知与前端交互

- **运行投影（纯 `payload` 读取，不读历史/workspace）**：
  - `GetWorkflowRun` 读取 `payload.taskBlock`（自动节点）与 `payload.completion.taskVerdict`（交互节点），保持 1.5s 轮询零额外 IO。
  - 前端 `run-projection.ts` 对 `status == "pending"` 且带 `taskBlock` 的自动节点派生独立展示态 `task_blocked`（徽标「任务未达标」/「等待判定」），与交互式「等待参与」视觉区分。
- **桌面通知（`AttentionRequired`）**：
  - 自动 Agent 节点提交 `Running -> Pending`（写入 `taskBlock`）落盘后，发布 `AttentionRequired` 事实，提示用户该节点阻塞需要处理；点击通知跳转至该运行与对应节点。
  - 严格遵守通知隐私红线：通知事实与系统 toast 仅携带运行/节点标识与阻塞类型，**严禁携带 `reason`、`unmetCriteria` 或模型输出文本**。
- **前端界面**：
  - **编辑器 Inspector**：在 Agent 节点配置区（自动与交互模式均可见）提供「任务失败时阻塞工作流」开关与自然语言「判定标准」文本框；开启时自动维护 `schemaVersion: 5`。
  - **运行页卡片与右侧 Inspector**：
    - 自动节点阻塞态：展示失败原因（`reason`）、未满足条件列表（`unmetCriteria`）、判定标准快照与当前尝试次数；提供「直接重试」按钮以及可选的「补充提示词后重试」输入框；历史尝试区展示历次阻塞详情。
    - 交互节点阻塞态：在步骤卡片上明确展示判定失败原因与未满足条件，禁用普通「确认并完成」入口，主操作引导「继续当前步骤」，次操作保留需二次确认的「仍然完成（`force`）」。

### D7：与既有契约及后续演进的边界

- **与 `completion.files`（`20261023`）正交**：交互式节点同时配置 `completion.files` 与 `failureBlock` 时，两者各自产出独立 blocker（文件门禁在 `prepare` 门外实时计算，判定门禁在 park 时绑定 attempt verdict），均须满足才可普通完成或自动接受。
- **与 `completion.criteria` / 独立 Judge（#1158）解耦**：本决策由执行任务的 Agent 自主完成语义判定，不新增外部模型调用、独立凭据或额外计费；若未来 #1158 引入独立 Judge 模型，可作为独立配置共存，不互相替代。
- **与节点级统一失败路由 `failBranch`（#1853）解耦**：`failureBlock` 触发的是「任务语义未达标 → 阻塞等待人工重试」（节点停在 `Pending`），而非引擎终态 `Failed`，因此**不触发 `failBranch`**；只有技术性执行故障且自动重试耗尽时才走 `Failed` / `failBranch`。

## 不变量

1. 未开启 `failureBlock` 的自动与交互式 Agent 节点行为与升级前完全一致，不注入 `ora_report_task_verdict`，不生成判定 token，不改变 `schemaVersion`。
2. `agentConfig.schemaVersion < 5` 时携带 `failureBlock` 或在 `foreach`/`while` 容器内开启 `failureBlock` 均在图校验阶段被拒绝；未开启时允许保持 `schemaVersion: 3 | 4`。
3. `ora_report_task_verdict` 是独立宿主能力，不进入 `SessionMcpSelection::Explicit`，不修改插件 MCP 白名单，不污染用户 `outputContract` 或业务输出变量。
4. 判定回报严格绑定签发它的 `(sessionId, attemptId)`；跨会话、旧 attempt、已结束/已取消节点的调用一律拒绝，不改变持久状态。
5. 开启 `failureBlock` 的自动 Agent 节点只有在当前 attempt 收到有效 `passed == true` 且满足输出契约时才可进入 `Succeeded`；`passed == false` 或缺失判定（`verdict_missing`）一律进入 `Pending` + `payload.taskBlock` 阻塞下游，绝不静默放行。
6. 开启 `failureBlock` 的交互式 Agent 节点在存在 `task_verdict_failed` 或 `task_verdict_missing` 时 `ready = false`，普通完成与 `autoAcceptAgentCompletion` 均被拒绝；仅在后续回合回报 `passed == true` 后解除，或经显式二次确认 `force` 覆盖并写入完整 `completion_forced` 审计。
7. 自动 Agent 节点进入 `taskBlock` 阻塞态时不阻塞无依赖的并行分支，不触发 `finish_run`，跨 Desktop 重启保留阻塞态。
8. `retryBlockedWorkflowNode` 仅作用于当前有效的阻塞 attempt（校验 `nodeRunId` 与调试栅栏），在单事务内软删旧阻塞行并新建下一 attempt，绝不重跑上游已完成节点或撤回上游变量。
9. `GetWorkflowRun` 读取投影仅解析持久化 `payload`，不读会话历史、不做模型调用、不做 workspace 扫描。
10. 阻塞态发布的 `AttentionRequired` 通知事实仅在状态落盘后发出，且绝不携带 `reason`、`unmetCriteria` 或模型输出文本。

## 为什么不是这些替代方案

按**可靠性、可扩展性、用户易用性**三个维度对比备选方案：

| 维度 / 替代方案 | 可靠性取舍 | 可扩展性取舍 | 用户易用性取舍 | 否决原因 |
| --- | --- | --- | --- | --- |
| **判定通道**：扩展 `outputContract` 在用户 JSON Schema 注入保留字段 | 依赖模型遵守合并 Schema，剥离失败易污染下游变量 | 无法覆盖 `text` 契约节点，与用户 `additionalProperties: false` 冲突 | 强迫用户改用结构化输出 | 破坏业务输出与语义判定的解耦 |
| **判定通道**：解析 Assistant 自由文本标记（如 `1`/`0`） | 模型易漏写、漂移或正文误命中，违背既有「不解析文本判断意图」红线 | 难以稳定承载结构化 `unmetCriteria` 数组 | 业务输出混杂控制文本 | 可靠性与可解释性均低于宿主 MCP 工具 |
| **判定通道**：强制引入独立 Judge LLM 调用（#1158 方向） | 增加外部调用点，引入额外超时/凭据/限流失败面 | 需配套独立模型目录与计费配置，超出本需求范围 | 增加每次执行的延迟与隐性 Token 费用 | 留作 #1158 独立演进，不强绑到本机制 |
| **状态建模**：新增数据库枚举 `WorkflowNodeStatus::Blocked` | 需修改 DB migration 及全链路调度/取消/恢复/调试/DTO 分支，状态不一致风险高 | 未来每增一种等待原因都要膨胀底层枚举 | 与 `Pending` + 投影派生态在 UI 上无差异 | 复用 `Pending` + `payload.taskBlock` 零迁移且天然满足阻塞/并行/重启不变量 |
| **交互协同**：将 verdict 合并进 `ora_complete_workflow_step` | Agent 仅在自认完成时才调完成工具，无法在中途或 `end_turn` 模式显式报告失败 | 强耦合 `completionSignal: agent`，无法复用到自动节点与 `end_turn` 交互节点 | 自动与交互节点判定语义割裂 | 独立 `ora_report_task_verdict` 统一双模式且不破坏 #427 既有契约 |
| **缺失判定降级**：Fail-Open 放行或隐式自动重跑 1 次 | Fail-Open 会让未达标产出静默流入下游；隐式重跑带来重复外部副作用与隐性费用 | 隐式重跑与节点 `retry` 策略耦合混乱 | 用户无法确认保护是否生效或为何多跑一轮 | Fail-Closed 阻塞（`verdict_missing`）最可靠且成本透明 |
| **版本边界**：留在 `schemaVersion: 4` 不升版本 | 旧版 Desktop v4 客户端会静默忽略 `failureBlock`，把阻塞节点当普通节点直接放行 | 破坏 v4 字段集合的自描述边界 | 跨版本协同时出现难以排查的静默失效 | 升至 `schemaVersion: 5` 保证旧客户端 fail-closed 显式拒绝 |

## 风险、未决问题与落地顺序

### 风险与缓解

- **不支持工具调用的 Agent / 漏调工具**：可能持续触发 `verdict_missing` 阻塞。缓解：UI 明确区分 `verdict_missing` 与 `verdict_failed`，提示原因；交互式节点保留 `force` 二次确认出口，自动节点允许通过局部调试修改配置或重试。
- **自动节点重试的外部副作用**：重试启动新会话重新执行，文件保留在同一 workspace，已发生的外部 API/命令副作用不会自动回滚（与既有自动重试与局部调试一致）。缓解：在阻塞重试区提示工作区文件保留语义，允许用户通过补充提示词指示 Agent 基于当前工作区增量修复。
- **OpenCode 进程级 MCP 可见性**：与 #427 一致，撤销后工具名在共享进程内可能仍可见；host server 仅认 token 与绑定，越权调用一律返回 `stale_attempt` / `not_awaiting`。

### 本决策未解决的问题（留待后续 ADR）

- `foreach` / `while` 复合容器内 Agent 节点的任务阻塞、项级重试与轮次结算语义。
- 自动 Agent 节点阻塞态是否需要像交互式节点一样提供「跳过阻塞强制继续（`force`）」出口（本期自动节点严格要求达标后恢复，或由用户使用既有局部调试修改节点配置）。
- Cloud 端执行支持（需待 Cloud 调度器与 Node 宿主 MCP 通道支持 `schemaVersion: 5` 与 `ora_report_task_verdict` 后另行决策）。

### 落地顺序

1. **阶段 1（本运行：ADR 评审）**：本 ADR 经评审修改并标记为 `approved`，补充 `specs/test-cases/desktop/core/workflow/` 对应核心测试用例。
2. **阶段 2（实现运行：Desktop 后端 + 前端）**：
   - `crates/application` / `packages/workflow-mock` / `workflow-runtime`：落地 `failureBlock`、`schemaVersion: 5`、校验与导出导入兼容；
   - `crates/backend` / `crates/db` / `crates/contracts`：扩展宿主 MCP server（`ora_report_task_verdict`）、自动节点阻塞停靠、交互节点判定 blocker 与自动接受拦截、`retryBlockedWorkflowNode` 与 `AttentionRequired`；
   - `packages/app-shell`：落地编辑器 Inspector 配置项、运行页 `task_blocked` 投影、失败详情展示与节点级重试（含可选补充提示词）。
3. **阶段 3（落地运行：ADR 同步）**：实现 PR 合并后，将本 ADR 状态更新为 `implemented`，按最终实现同步正文并在核心测试用例登记直接测试证据。
