---
status: approved
---

# 交互式 Agent 节点任务未达标时阻塞工作流：复用任务判定工具、完成门禁 blocker 与会话内续修

交互式（HITL）Agent 节点在 `completionSignal: agent` 的有效完成信号绑定本轮之后，只要本轮没有其它 blocker，用户确认或自动接受即可推进下游；开启 `failureBlock` 后，Agent 必须在同一 attempt 内对照自然语言成功标准提交任务判定，判定失败、缺失，或判定通过后产出物被改动而判定过期时，本轮新增完成门禁 blocker（`task_verdict_failed` / `task_verdict_missing` / `task_verdict_expired`），节点停在 `Pending` 等待参与，不自动完成、不派发下游。用户可以在同一会话里补充提示继续下一轮（新 attempt、新 token、重新判定），或用显式 `force` 二次确认放行并留下审计。

本决策**只覆盖外层平图的交互式 Agent 节点**，并要求同时显式配置 `completionSignal: agent`；`foreach` / `while` 容器内、`end_turn` 遗留节点、自动（非交互式）Agent 节点与 Cloud 执行端不在本决策范围内，自动节点已由[自动 Agent 节点任务未达标时阻塞工作流](20261216-agent-task-verdict-blocking.md)（`implemented`，下称 自动节点 ADR）覆盖。本 ADR 状态为 `approved`，记录评审收敛后的最终方案；核心测试用例见[交互式 Agent 节点任务未达标核心用例](../../../../test-cases/desktop/core/workflow/interactive-agent-task-verdict-blocking.md)，尚未实现的行为如实标 `Missing`，桌面实现与落地运行按验收义务回填证据并推进状态。

- **涉及**：`ora-application` 图模型与校验（`failureBlock` 放开交互式节点、版本 7）；`ora-domain` `SessionHostCapabilities` 可组合集合新增成员 `workflow_task_verdict` 与数据库迁移；`ora-backend` 交互式回合的判定工具注入、park 封存与产出物绑定、完成门禁与过期复核、自动接受拦截、停靠分类、通知、局部调试；`ora-contracts` blocker 与错误投影；`packages/workflow-mock` / `workflow-runtime` / `app-shell` 编辑器与运行页；双语文档。
- **兼容边界**：
  - **版本门禁**：`agentConfig.schemaVersion: 7`，v7 为 v6 的超集；携带 `failureBlock` 的交互式节点要求 `schemaVersion >= 7`（自动节点 `failureBlock` 仍要求 `>= 5`）；旧版 Desktop 不支持 7 以上版本，按既有版本门禁显式拒绝（fail-closed），不静默剥离 `failureBlock`。
  - **版本次序**：`agentConfig.schemaVersion: 6` 已由[节点间交接说明](20261221-node-context-handoff.md)（下称 交接说明 ADR）的 `handoff` 占用。v7 必须在 v6 的产品实现合并到 Desktop main 之后才落地；本决策的桌面实现 PR 不得先于 v6 合并。若落地时已有其它决策占用了更高版本，本决策取落地时的下一个可用版本号顺延，并同步修订本 ADR 的版本号与版本门槛。v6 产品落地前本决策只能停留在用例与实现准备阶段，不对外宣称 v7 已可运行。
  - **持久化能力**：宿主能力是交接说明 ADR D2.4 定义的可组合集合，本决策加入成员 `workflow_task_verdict`；新迁移扩展 `sessions.host_capabilities` 的 `CHECK` 约束接受三个成员的全部子集，降级迁移把任何含 `workflow_task_verdict` 的组合一律映射为 `'none'`（旧二进制不注入任何宿主工具、节点不可普通完成，fail-closed）。
  - 不迁移历史运行记录，不追溯改变升级前已冻结的图或已停靠节点。

## 继承与修改

继承[节点运行时编排](0-node-runtime-orchestration.md)、[交互式节点完成契约](20261021-interactive-node-completion.md)（下称 完成契约 ADR）、[交互式节点产出物声明](20261023-interactive-deliverable-contract.md)、[首轮确认与异常停靠](20261102-first-turn-confirmation.md)（下称 首轮确认 ADR）、[交互式节点显式完成信号](20261110-agent-completion-signal.md)（下称 完成信号 ADR）、[交互式节点按最终尝试产出恢复](20261118-interactive-retry-output.md)、[局部调试与停稳栅栏](20261124-debug-from-selected-execution.md)、[自动 Agent 节点任务未达标时阻塞工作流](20261216-agent-task-verdict-blocking.md)（下称 自动节点 ADR）、[节点间交接说明](20261221-node-context-handoff.md)（下称 交接说明 ADR）与[桌面注意力事实与通知](../../notification/0-attention-facts-and-click-to-navigate-toasts.md)（下称 通知根决策）。

| 前序约定 | 处理 | 当前规则 |
| --- | --- | --- |
| 自动节点 ADR D1：`interactive: true` 与 `failureBlock` 同时出现被图校验拒绝；交互式自然语言验收留给后续交互式决策 | 修改 | 放开 `interactive: true` + `failureBlock`，但要求该交互式节点显式写 `completionSignal: "agent"` 且 `agentConfig.schemaVersion >= 7`；自动节点 `failureBlock` 的 v5 门槛与既有形状不变 |
| 自动节点 ADR D1 / D2：携带 `failureBlock` 的自动节点使用仅运行期生效的 `SessionHostCapabilities::WorkflowTaskVerdict`（DB 记 `'none'`） | 继承并扩展 | 自动节点保持运行期生效不变，DB 仍记 `'none'`；本决策在交接说明 ADR D2.4 的可组合能力集合中新增成员 `workflow_task_verdict`（自动节点的运行期判定能力即该成员）；交互式节点跨重启会经 `session/load` 懒恢复，需持久化含该成员与 `workflow_completion` 的组合能力（见 D2） |
| 交接说明 ADR D1 / D2：`handoff` 占用 `agentConfig.schemaVersion: 6`，v6 为前一版本超集；`SessionHostCapabilities` 为可组合集合，成员为 `workflow_completion`、`workflow_handoff`，规范编码固定顺序、无空格、逗号分隔、空集 `'none'` | 继承并扩展 | 集合新增成员 `workflow_task_verdict`，固定顺序为 `workflow_completion`、`workflow_handoff`、`workflow_task_verdict`；数据库 `CHECK` 接受三个成员的全部子集。v7 是 v6 的超集，v4/v5/v6 字段在 v7 下继续按原语义合法；v7 必须在 v6 产品落地之后使用，顺序变化时按落地时下一个可用版本号顺延并同步本 ADR |
| 交接说明 ADR D2.4 降级规则：含 `workflow_completion` 的组合归一为 `'workflow_completion'`，其余新组合归一为 `'none'` | **修改** | 含 `workflow_task_verdict` 的组合一律降级为 `'none'`（即使同时含 `workflow_completion` 或 `workflow_handoff`）；不含该成员时沿用交接说明 ADR 的降级映射。理由：旧二进制不认识判定工具，保留 `workflow_completion` 会让受判定保护的节点失去判定端点却仍可被普通确认放行（fail-open）；统一降为 `'none'` 使旧二进制无宿主工具、不可完成（fail-closed），版本门禁拒绝 v7 图作为第一道防线 |
| 完成信号 ADR D1：宿主完成工具仅对 interactive agent-policy 节点注入，per-attempt token 绑定到发起 attempt | 扩展 | 配置了 `failureBlock` 的交互式 agent-policy 节点同时获得独立宿主判定端点 `/mcp/verdict/{server_token}` 与 `ora_report_task_verdict`；开启 `handoff` 时同一会话还获得 `/mcp/handoff/{server_token}`。各工具在同一 attempt 内各自签发 per-attempt token，随宿主块同时下发，互不进入插件 MCP 白名单 |
| 完成契约 ADR D1 / D5、完成信号 ADR D3：`completionSignal: agent` 的完成门禁依次校验状态、turn key、digest、blockers；有有效信号未确认时仅 `agent_confirmation_pending` | 修改 | 配置了 `failureBlock` 的节点在本轮存在有效完成信号时，完成门禁追加判定 blocker：判定失败 `task_verdict_failed`、缺失 `task_verdict_missing`；判定通过后完成时复核产出物绑定，不一致或不可复核为 `task_verdict_expired`；有判定 blocker 时普通完成与 `confirmAgentCompletion` 一律返回 `WorkflowNodeIncomplete`，只有 `force` 可覆盖并写审计 |
| 完成契约 ADR D1 / D5、首轮确认 ADR D3：`force` 覆盖快照 blockers 与 `prepare` 复算的输出契约/文件 blockers；结构化失败时 `force` 保留 raw output、不写 `structured_output` | 继承，不变 | 不新增「输出契约不合法就拒绝 `force`」的限制，不引入自动节点 `blockedOutcome.outputContractSatisfied`；判定 blocker 与输出契约、文件 blocker 同列，可由 `force` 覆盖，审计记录完整有效 blocker 集合 |
| 首轮确认 ADR D1 / D2 / D3、完成信号 ADR D3：`force` 不能单独覆盖 `turn_unconfirmed`；首轮正常结束且无信号时允许同一请求带 `confirmInitialTurn` + `force`；有信号时只允许确认类字段 | 修改 | 在无信号首轮例外之外新增：首轮有有效完成信号，且完成门禁的有效 blocker 集合存在判定类 blocker（`task_verdict_failed` / `task_verdict_missing` / `task_verdict_expired`）时，允许同一请求带 `confirmInitialTurn` + `force`；前者解除 `turn_unconfirmed`，后者覆盖其余 blocker，`requester: "agent"`、保留 `agentSignal`、`confirmation: null`。首轮有信号但不存在判定 blocker 时该组合仍返回 `invalid_request`；无信号回合不追加判定 blocker，既有规则不变 |
| 首轮确认 ADR D4 / 不变量 8：`parkKind = awaiting_user` 只用于 `turn_unconfirmed`、用户主动停止与 provisional | 修改 | 停靠类 blocker 只含参与类（`turn_unconfirmed` / `agent_signal_pending` / `agent_confirmation_pending`）与判定类（`task_verdict_failed` / `task_verdict_missing`）时为 `awaiting_user`；同时含 `structured_invalid`、`output_missing`、`turn_truncated` 等精确 blocker 时仍为 `abnormal`（见 D5） |
| 完成信号 ADR D4：自动接受在本轮 park 后走同一完成门禁 | 继承并明确 | 自动接受同样被判定 blocker（含过期复核）拒绝：节点保持 `Pending`，不重试，不写 `completion_forced`，deferred attention 在确认节点仍等待后按 D5 发布 |
| 自动节点 ADR D3：判定失败优先于 `outputContract` 失败；缺判定 Fail-Closed；不做隐藏补问；`MaxTokens` / `MaxTurnRequests` 视为正常结束并消费判定 | 继承并明确差异 | 交互式节点同样判定优先、缺判定 Fail-Closed、无隐藏补问与隐藏重试；但交互式按既有完成契约把 `MaxTokens` / `MaxTurnRequests` 归为 `turn_truncated` 异常停靠，**不消费判定**，这一点与自动节点 ADR 不同；其余异常停靠（`turn_stopped` / `turn_refused` / `turn_unknown` 等）按既有精确 blocker 处理，不叠加判定 blocker |
| 自动节点 ADR D6 / 通知根决策 D1 / D2：`AttentionKind::NodeTaskBlocked` 只在 `park_node_run` 提交后发出，去重 key `node:{node_run_id}:task_blocked`，不携带失败原文 | 扩展 | 交互式判定阻塞复用 `NodeTaskBlocked` 与「工作流等待参与」开关；去重 key 带回合序号 `node:{node_run_id}:task_blocked:turn{ended_seq}`；载荷仍只含 run/节点目标，不携带 `reason`、`unmetCriteria` 或模型输出；判定类 blocker 与异常 blocker 并存时通知以判定为准（见 D5） |
| 局部调试 ADR D2 / D5：Agent 可编辑路径白名单包含 `/agentConfig/failureBlock/criteria`（仅已开启节点且只允许 `replace`） | 继承并明确 | 同一白名单同样适用于已开启 `failureBlock` 的交互式节点；局部调试软删当前阻塞 `Pending` 行的既有语义不变 |
| 完成信号 ADR D5：卡片动作按「异常 → 首轮 → 信号」的顺序判定 | 扩展 | 存在判定 blocker（停靠快照 `failed` / `missing`，或完成被拒返回 `task_verdict_expired`）时主操作为「继续当前步骤」，次操作为「仍然完成（force，二次确认）」，「确认并完成」不可用；判定通过、未过期且待确认时仍按完成信号 ADR D5 展示「确认并完成」 |

## 决策

### D1：配置形状、严格适用范围与 `schemaVersion: 7`

交互式 Agent 节点复用自动节点已有的 `failureBlock` 配置形状（有则开启、无则关闭，只存自然语言判定标准），不新增字段：

```json
{
  "interactive": true,
  "completionSignal": "agent",
  "schemaVersion": 7,
  "failureBlock": {
    "criteria": "所有单元测试必须全部通过，且输出包含变更文件清单与风险说明"
  }
}
```

- **适用范围**：仅外层平图的交互式（`interactive: true`）Agent 节点。图校验除保留既有校验（`failureBlock` 缺省或 `null` 为关闭；`criteria` 去首尾空白后 1–4000 字符；`foreach`/`while` 容器内拒绝）外，新增：
  - 携带非空 `failureBlock` 的交互式节点**必须显式写 `completionSignal: "agent"`**；缺省或 `end_turn` 一律拒绝。`end_turn` 没有显式完成意图，每次以 `EndTurn` 结束的回合（包括 Agent 向用户提问的回合）都会触发判定，迫使模型对普通问答自评，噪声与误阻塞都不可接受；判定只在存在有效完成信号时消费，因此首期排除 `end_turn`。
  - 携带非空 `failureBlock` 的交互式节点要求 `agentConfig.schemaVersion >= 7`；自动节点仍要求 `>= 5`。
  - 未配置 `failureBlock` 的交互式节点行为、字段和版本门槛保持不变。
- **版本规则**：`agentConfig.schemaVersion` 单调递增，v7 是 v6 的超集；v4/v5/v6 字段在 v7 下继续合法，编辑器按节点所需最高版本取值（`handoff: true` 取 6，交互式 `failureBlock` 取 7），移除字段后按既有规则回落。
- **版本次序**：v7 必须在交接说明 `handoff`（v6）的产品实现合并到 Desktop main 之后才落地；v6 落地前本决策的实现不能合并。若落地时已有其它决策占用了高于 6 的版本，本决策取落地时的下一个可用版本号，并同步修订本 ADR 的版本号、门槛与核心用例。这样保持「新版本是前一版本超集」与后续决策（含记录查询）按「高于 6」取号的约定。
- **编辑器**：交互式 Agent 节点 Inspector 复用自动节点同一套「任务未达标时阻塞工作流」开关与「成功判定标准」输入框；开启时交互节点写 `completionSignal: "agent"` 并取版本 7。**在 `end_turn` 节点上打开开关会把完成策略改为 `agent`，编辑器必须明确提示用户这一变化**（完成需由 Agent 调用完成工具并经人工确认；不能静默切换）。关闭开关只移除 `failureBlock`，**保留 `completionSignal: "agent"` 不自动改回 `end_turn`**。`foreach` / `while` 容器内仍灰显禁用。
- **选择理由**：字段形状与自动节点一致，用户心智、卡片文案、mock/codec 校验共用一套；用版本门槛而不是静默兼容，避免旧版 Desktop 反序列化时丢弃 `failureBlock` 后把未判定回合直接放行。

### D2：可组合宿主能力集合、多端点注入与 per-attempt token

交互式节点跨重启后会被懒恢复继续发 prompt，因此宿主能力必须持久化；交互式 `failureBlock` 需要完成工具与判定工具**同时**可用，节点同时开启 `handoff` 时还要保留交接工具。

- **能力模型与持久化**：`SessionHostCapabilities` 沿用交接说明 ADR D2.4 的可组合集合，本决策新增成员 `workflow_task_verdict`，与 `workflow_completion`、`workflow_handoff` 并列。数据库 `sessions.host_capabilities` 采用规范化集合编码：成员固定顺序 `workflow_completion`、`workflow_handoff`、`workflow_task_verdict`，无空格、逗号分隔，空集仍为 `'none'`；合法取值为三个成员的全部子集：`'none'`、`'workflow_completion'`、`'workflow_handoff'`、`'workflow_task_verdict'`、`'workflow_completion,workflow_handoff'`、`'workflow_handoff,workflow_task_verdict'`、`'workflow_completion,workflow_task_verdict'`、`'workflow_completion,workflow_handoff,workflow_task_verdict'`。新迁移扩展 `CHECK` 约束接受新增取值，不新增表或列；既有 `'none'`、`'workflow_completion'`、`'workflow_handoff'`、`'workflow_completion,workflow_handoff'` 的语义和旧行读取保持不变。**降级迁移**把任何含 `workflow_task_verdict` 的组合归一为 `'none'`；不含该成员时沿用交接说明 ADR D2.4 的映射（含 `workflow_completion` 归一为 `'workflow_completion'`，仅 `workflow_handoff` 归一为 `'none'`）。
- **能力选择**：
  - 交互式 Agent 节点 + `completionSignal: agent` + 开启 `failureBlock` → 集合含 `workflow_completion` 与 `workflow_task_verdict`；若同时 `handoff: true` 则还含 `workflow_handoff`。持久化值为 `'workflow_completion,workflow_task_verdict'` 或 `'workflow_completion,workflow_handoff,workflow_task_verdict'`。
  - 交互式 Agent 节点 + `completionSignal: agent`、未开启 `failureBlock` → 按交接说明 ADR 的既有组合（`'workflow_completion'` 或 `'workflow_completion,workflow_handoff'`，不变）。
  - 自动节点 + `failureBlock` → 运行期集合加入 `workflow_task_verdict`（同时 `handoff: true` 时还含运行期 `workflow_handoff`），不持久化，DB 列仍记 `'none'`，不变。
  - 其余为空集 `'none'`。
- **端点与工具隔离**：复用现有宿主 loopback MCP server，按能力集合成员的并集注入独立路由：`/mcp/{server_token}` 只暴露 `ora_complete_workflow_step`，`/mcp/verdict/{server_token}` 只暴露 `ora_report_task_verdict`，`/mcp/handoff/{server_token}` 只暴露 `ora_submit_node_handoff`。每个端点只列出自己成员对应的工具；工具不进入 `SessionMcpSelection::Explicit`、冻结图 `mcps` 或插件 MCP 白名单，不污染用户 `outputContract`。
- **多 token 与指令注入**：每次物理发送前，宿主为本次发送可用的每个宿主工具分别签发绑定同一 `(nodeRunId, attemptId)` 的 per-attempt token（完成、判定、交接各自独立、互不通用）；重发时全部撤销并重新签发。同一个宿主持有注入块里同时给出 `criteria`、各自 token 与调用要求（完成后对照标准调用 `ora_report_task_verdict`，完成意图调用 `ora_complete_workflow_step`；开启交接时按交接说明 ADR 给出提交要求），不写入对话转写，不改用户保存的 prompt。
- **契约**：`ora_report_task_verdict` 的请求与响应沿用自动节点 ADR 形状：`attemptToken` 必填、`passed` 必填布尔、`reason` 必填非空（1–2000 字符）、`unmetCriteria` 可选字符串数组（至多 20 条、每条至多 500 字符）；同一 attempt 内多次合法调用以最后一次被接受的为准，非法参数或错误 token 的调用返回错误且不覆盖此前已接受的合法判定。
- **封存与撤销**：park 时在锁内原子封存本 attempt 的最终判定及产出物绑定（D3）并撤销该 attempt 的全部宿主 token；attempt 失败、超时、取消、节点离开 `Pending`/`Running`、运行取消或 Session 停止后，迟到调用一律返回 `stale_attempt` / `not_awaiting`。整图取消与判定回报、attempt 注册由同一判定存储锁串行化，取消提交成功后撤销相关 token，事务失败则保留；响应读取失败仍进入既有撤销与清理流程。
- **基础设施故障**：宿主 MCP 初始化或注入失败按运行期技术故障处理（沿用交互式异常停靠或会话失败路径），绝不伪装为判定 `missing`。
- **不支持 HTTP MCP 的 Agent**：不做事前能力探测，也不因 `http_mcp_supported == false` 改变注入决策。这类 Agent 同样调不到完成工具、没有有效完成信号，按完成信号 ADR D3 / D7 停在 `agent_signal_pending`（首轮叠加 `turn_unconfirmed`），不进入判定分支，不产生 `task_verdict_missing`。`task_verdict_missing` 只表示「提交了有效完成信号，但没有合法判定」。用户可继续对话或按既有首轮/非首轮规则 `force` 放行。

### D3：完成意图触发判定、绑定产出物与过期规则

判定只在**本轮有有效完成意图**时被消费：即本 attempt 的 `ora_complete_workflow_step` 被接受并绑定到刚结算的 turn，且回合以 `EndTurn` 正常结束。

| 本轮结算结果 | 快照 `taskVerdict` | 完成门禁 blocker | 下游与通知 |
| --- | --- | --- | --- |
| 回合正常结束（仅 `EndTurn`）+ 有效信号 + 本 attempt 最终判定 `passed: true` | `status: "passed"`，含 verdictId、reason、unmetCriteria、criteriaSnapshot、evaluatedAt、turnKey 与产出物绑定（`outputDigest`、`declaredFiles`） | park 时不新增判定 blocker；完成时复核绑定：一致则不新增，不一致或不可复核追加 live blocker `task_verdict_expired` | 绑定一致时按既有门禁：人工确认或自动接受后完成并派发下游；Inspector 展示可折叠的「判定已通过」摘要 |
| 回合正常结束 + 有效信号 + 最终判定 `passed: false` | `status: "failed"`，含 verdictId、reason、unmetCriteria、criteriaSnapshot、evaluatedAt、turnKey 与产出物绑定 | `task_verdict_failed`（与既有 blocker 并列，例如同时有 `agent_confirmation_pending`，首轮还有 `turn_unconfirmed`） | 节点保持 `Pending`；普通完成、`confirmAgentCompletion` 与自动接受全部被拒，下游不派发；展示 `reason` 与逐条 `unmetCriteria` |
| 回合正常结束 + 有效信号 + 未收到合法判定 | `status: "missing"`（无 verdictId，`reason` 为固定系统键，含 turnKey） | `task_verdict_missing` | 同上，Fail-Closed；无隐藏补问、无隐藏重试 |
| 回合正常结束但无有效完成信号（Agent 提问、未调用完成工具） | 不写入（判定未消费）；即使 Agent 提交过 `passed: false`，本次判定的 `reason`、`unmetCriteria` 等一并丢弃，不持久化、不展示，也不能被后续回合复用 | 不新增；仍为既有 `agent_signal_pending`（首轮叠加 `turn_unconfirmed`） | 按普通等待处理，既有等参与/首轮停靠语义不变，不发布任务阻塞通知 |
| 异常停靠（用户停止、无进展超时、流断开、会话崩溃、截断 `MaxTokens` / `MaxTurnRequests`、拒绝、turn 未知） | 不写入（判定未消费） | 不新增；保持既有 `turn_stopped` / `turn_truncated` / `turn_refused` / `turn_unknown` | 既有异常停靠与卡片动作不变；截断不消费判定，与自动节点 ADR 将 `MaxTokens` / `MaxTurnRequests` 视为正常结束不同 |
| 已封存判定，但 `outputContract` / `completion.files` / digest 校验失败 | 仍记录本轮判定与产出物绑定 | 既有结构化或文件 blocker 照常生效 | 判定通过不绕过既有产出物与输出契约门禁 |

- **判定优先**：`passed: false` 与 `outputContract` 失败并存时，展示与拒绝原因优先给出 `task_verdict_failed`；`force` 放行沿用交互式完成契约现有语义——可覆盖 `structured_invalid` 等可覆盖 blocker，结构化失败时保留 raw output、不写 `structured_output`，不新增「输出契约不合法就拒绝 `force`」的限制，也不引入自动节点的 `blockedOutcome.outputContractSatisfied` 字段。
- **绑定与过期**：被接受的判定（`passed` / `failed`）在封存时同时绑定三项事实，并随 `payload.completion.taskVerdict` 持久化：
  1. `turnKey`：必须等于结算 turn 的 `{ userSeq, endedSeq }`；
  2. `outputDigest`：结算回合最终助手文本的 SHA-256，与快照 `outputDigest` 同一事实；`taskVerdict.outputDigest` 与快照不一致视为判定过期，快照与重算文本不一致仍按既有 `WorkflowNodeOutputChanged` 拒绝；
  3. `declaredFiles`：对冻结图 `completion.files` 每条声明，在本轮结算封存时对工作区做一次完整观察后记录：匹配的规范相对路径集合、每个路径的存在性与内容摘要，并区分「可靠不存在」与「观测失败」；未声明 `completion.files` 时该部分为空。
  完成时（`prepare`）复用声明文件扫描的同一 owner、与既有 `declared_file_blockers` 共用同一次完整观察重新采集并逐项复核：路径集合、存在性、内容摘要任一不一致，或任一侧观察不完整/不可用（例如读取失败、快照超预算导致证据缺口），即判定过期——不得用两侧都不完整或两个空集合证明一致。过期只对 `passed` 判定产生新的 live blocker `task_verdict_expired`：它不写入快照（`taskVerdict.status` 保留 park 时的事实 `passed`），普通完成、`confirmAgentCompletion` 与 `confirmInitialTurn` 均不能放行，用户可继续当前步骤让新回合重新判定，或用 `force` 放行。`failed` / `missing` 判定自身的 blocker 已阻断完成，不另加过期 blocker。未在 `completion.files` 声明的文件不纳入绑定、不检测（见风险一节）。
- **新回合覆盖旧判定**：新回合开始时上一轮快照与绑定被新 park 快照覆盖，旧判定与新绑定不能复用；同一节点 `Pending -> Running -> Pending` 多次停靠，每次判定与绑定只属于本轮。
- **快照持久化**：`taskVerdict` 写入交互式节点的完成快照（`payload.completion.taskVerdict`），`GetWorkflowRun` 只读持久化 payload 投影，不读会话历史、不做模型调用、不扫描工作区；过期复核只发生在完成入口。
- **重试即新回合**：交互式节点不新增独立的重试端点，也不软删节点行；用户在会话中「继续当前步骤」并附补充提示，下一回合重新签发 token、重新判定并重新封存绑定。判定失败或过期后，首轮已确认或已通过的既有 blocker 规则保持不变，只有判定 blocker 由本轮判定与绑定重算。

### D4：完成门禁、自动接受与人工放行

- **新增 blocker 种类**：`CompletionBlockerKind` 与 `WorkflowNodeCompletionBlockerKind` 复用自动节点 ADR 已引入的 `task_verdict_failed` / `task_verdict_missing`（同一对外名称与错误投影），并新增 `task_verdict_expired`。
- **普通完成与确认**：`prepare_completion` 按快照重新校验 turn key、digest、blockers，并复核判定绑定。有判定 blocker（停靠时的失败/缺失，或复核出的过期）时普通完成返回 `WorkflowNodeIncomplete` 并列出完整 blockers；`confirmAgentCompletion` 只能解除 `agent_confirmation_pending`，不能解除判定 blocker；`confirmInitialTurn` 只能解除 `turn_unconfirmed`，同样不能解除判定 blocker。
- **`force` 放行**：显式 `force: true` 可覆盖判定 blocker（失败、缺失、过期）以及同轮的其它可覆盖 blocker，按既有语义写 `payload.completion_forced`（`by: "human"`、实际覆盖的完整有效 blocker 集合、`stop_cause` 等）：有有效信号时保留 `agentSignal`、`confirmation: null`，`requester` 仍由服务端按可信绑定派生为 `"agent"`；无信号时为 `"human"`。`force` 沿用交互式现有输出契约语义，不要求输出契约合法，前端也不因输出契约不满足而禁用「仍然完成」。二次确认对话框沿用既有交互。
- **首轮有信号且判定未达标时的放行**：首轮有有效完成信号、判定失败/缺失/过期时，快照同时有 `turn_unconfirmed` 与判定 blocker。此时允许同一完成请求同时带 `confirmInitialTurn: true` 与 `force: true`：`confirmInitialTurn` 解除 `turn_unconfirmed`，`force` 覆盖其余 blocker（含 `agent_confirmation_pending` 与判定 blocker）；完成后 `requester: "agent"`，保留 `agentSignal`，`confirmation: null`，`completion_forced` 记录实际覆盖的完整有效 blocker 集合（不含被确认解除的 `turn_unconfirmed`）与 `stop_cause`。该组合只在确有 `turn_unconfirmed`、存在有效信号且至少有一个剩余 blocker（其中包含判定类 blocker）时成立，否则返回 `invalid_request`；首轮有信号但判定通过且未过期时仍只能走确认类字段，不能用 `force` 代替确认。首轮无信号时的 `confirmInitialTurn` + `force` 既有规则不变（无完成信号，不会产生判定 blocker）。实现上，claim 阶段的 `validate_first_turn_force_confirmation` 对配置了 `failureBlock`、存在 `turn_unconfirmed` 且有有效信号的首轮请求放行到 `prepare`，因为过期只能在 `prepare` 复核得出；最终是否存在判定 blocker 由 `prepare` 的有效 blocker 集合决定。
- **自动接受拦截**：`autoAcceptAgentCompletion: true` 时，自动接受仍在本轮 park 后走同一门禁；门禁因判定 blocker（含过期复核）拒绝则保持 `Pending`、不重试、不写 `completion_forced`，park 的 deferred attention 在确认节点仍等待后按 D5 发布。
- **卡片动作**：存在判定 blocker 时（停靠快照 `task_verdict_failed` / `task_verdict_missing`，或完成请求被拒返回 `task_verdict_expired`），主操作为「继续当前步骤」（可附补充提示），次操作为「仍然完成（force，二次确认）」；「确认并完成」在判定 blocker 存在时不展示为可用动作。判定通过、绑定一致且待确认时仍按完成信号 ADR D5 展示「确认并完成」；首轮确认与信号确认同时发送的既有行为不变。

### D5：停靠类别、通知优先级、投影与兼容边界

- **停靠类别（`parkKind`）**：在既有参与类 blocker（`turn_unconfirmed`、`agent_signal_pending`、`agent_confirmation_pending`）之外，判定类 blocker（`task_verdict_failed`、`task_verdict_missing`）也归入等待参与类：快照 blockers 只含参与类与判定类时为 `awaiting_user`；同时含 `structured_invalid`、`output_missing`、`turn_truncated` 等精确 blocker 时仍为 `abnormal`。`task_verdict_expired` 是 `prepare` 时的 live blocker，不参与停靠时的 `parkKind` 计算。`parkKind` 仍只在 park 与 `prepare` 修复时由唯一函数计算并写入快照。
- **通知**：交互式判定阻塞复用 `AttentionKind::NodeTaskBlocked`，归入「工作流等待参与」开关；去重 key 为 `node:{node_run_id}:task_blocked:turn{ended_seq}`；`target` 为 `AttentionTarget::WorkflowNode { run_id, node_id }`；事实与系统 toast 不携带 `reason`、`unmetCriteria` 或模型输出文本，正文使用冻结图节点标题或通用阻塞文案。**通知优先级以判定为准**：park 产生的快照中 `taskVerdict.status` 为 `failed` 或 `missing` 时，无论 `parkKind` 是 `awaiting_user` 还是 `abnormal`，一律发布 `NodeTaskBlocked`；否则仍按既有 `parkKind` 映射（`Abnormal` → `NodeParkedAbnormally`，`AwaitingUser` 或缺省 → `NodeAwaitingInput`）。判定过期为完成时的 live blocker，停靠快照仍是 `passed`，通知已按 park 快照发布；自动接受被过期复核拒绝时补发的 deferred attention 同样按 park 快照推导类别，过期原因由完成请求返回的 blocker 展示。
- **前端投影**：run 级仍为 `AwaitingInput`；节点级 `projectNodeStatus` 对 `Pending` 且快照 `taskVerdict.status` 为 `failed` / `missing` 的交互式节点投影为 `task_blocked`，展示失败原因、逐条 Checklist 形式的未满足条件、判定标准快照与「继续当前步骤 / 仍然完成」动作；`passed` 时展示可折叠的「判定已通过」摘要（读取投影不扫描工作区，过期只能在完成请求返回后展示）。判定缺失与失败共用「任务未达标」类别，但文案区分「未提交判定」与「判定未通过」。`task_verdict_expired` 使用双语说明，提示产出物在本轮判定后被改动或无法复核，可继续当前步骤重新判定或仍然完成。
- **契约与交换**：`workflow-mock` / `workflow-runtime` 的图类型、导入/交换校验与序列化支持 `schemaVersion: 7` 与交互式 `failureBlock` 校验；`workflow-runtime` 状态投影与 `app-shell` 双语说明（`docs/workflows/workflow-runs.md`、`workflow-runs.zh.md` 及编辑器文案）同步更新；wire 枚举新增 `task_verdict_expired` 为增量，未知 blocker kind 一律按阻塞处理、不读成 ready。
- **Cloud 与旧客户端**：正式 Cloud 与 Cloud `v2-server` 继续拒绝不支持的更高版本图（fail-closed），不开放 Cloud 端执行；旧版 Desktop（最高支持 v5 或 v6）解析 v7 图时按既有版本门禁显式拒绝；不承诺旧解析器拒绝未升版本却私自附加交互式 `failureBlock` 的图，该项由新版校验兜住。
- **范围外**：不引入独立上下文 Verifier / 外部 Judge 模型或确定性命令 Hook（`failureBlock.evaluator` 留后续决策）；不支持 `foreach` / `while` 容器内节点；不支持 `end_turn` 完成策略；不改 Loop/Iteration 的 interactive 语义。

## 不变量

1. 未配置 `failureBlock` 的交互式节点行为与升级前完全一致：不注入判定端点、不签发判定 token、不改变 `schemaVersion`、既有 blocker 与停靠类别不变。
2. 携带 `failureBlock` 的交互式节点必须显式 `completionSignal: agent` 且 `agentConfig.schemaVersion >= 7`；`end_turn` 或缺失信号、容器内、`schemaVersion < 7`、空或超长 `criteria` 均在图校验阶段拒绝；`schemaVersion: 7` 下 v4/v5/v6 字段保持原语义；关闭开关只移除 `failureBlock` 并保留 `completionSignal: agent`；v7 只在 v6 产品实现合并到 Desktop main 之后用于落地，顺序变化时按落地时下一个可用版本号顺延并同步 ADR。
3. `SessionHostCapabilities` 是可组合集合，成员为 `workflow_completion`、`workflow_handoff`、`workflow_task_verdict`；合法持久化取值是三个成员的全部子集（固定顺序、无空格、逗号分隔、空集 `'none'`）；交互式开启 `failureBlock` 的会话持久化 `workflow_completion,workflow_task_verdict` 或 `workflow_completion,workflow_handoff,workflow_task_verdict` 并同时注入完成、判定（及交接）端点；三端点各自只暴露本成员工具；工具不进入 `SessionMcpSelection::Explicit`、插件 MCP 白名单或用户 `outputContract`；自动节点的 `workflow_task_verdict` 与 `workflow_handoff` 仍不持久化（DB `'none'`）。
4. 判定 token 绑定单个物理发送的 `(nodeRunId, attemptId)` 与本次发送，与完成、交接 token 独立且互不通用；同一 attempt 多次合法调用以最后一次为准，非法调用不覆盖；park 时原子封存并撤销全部 token；迟到、旧 attempt、已取消或离开 `Pending`/`Running` 的调用一律拒绝；宿主 MCP 故障按运行期故障处理，不伪装为缺失。
5. 判定只在有效完成信号绑定到本轮且回合以 `EndTurn` 正常结束时被消费：`passed: false` → `task_verdict_failed`，缺失 → `task_verdict_missing`；无完成信号回合（含只提交 `passed: false`）与异常停靠（含 `MaxTokens` / `MaxTurnRequests` 截断）不追加判定 blocker、不发任务阻塞通知，且无信号时的判定原因被丢弃不持久化；判定通过不绕过产出物、输出契约与文件校验。
6. 被接受的判定绑定 `turnKey`、`outputDigest` 与 `completion.files` 声明文件的完整观察（路径集合、存在性、内容摘要，区分可靠缺失与观测失败）；封存时记录，完成时用同一次完整观察复核；任一不一致或任一侧观察不完整/不可用时为 `task_verdict_expired`；未声明的文件不检测；新回合覆盖旧绑定，旧判定与旧绑定不能复用。
7. 有判定 blocker（失败、缺失、过期）时普通完成、`confirmAgentCompletion` 与 `confirmInitialTurn` 均不能解除；自动接受被拒后保持 `Pending`、不重试、不写 `completion_forced`；只有显式 `force` 可放行并写完整 `completion_forced` 审计；`force` 沿用交互式输出契约既有语义（可覆盖 `structured_invalid`，保留 raw output、不写 `structured_output`）。首轮有有效信号且存在判定 blocker 时允许 `confirmInitialTurn` + `force`：前者解除 `turn_unconfirmed`，后者覆盖其余 blocker，`requester: "agent"`、保留 `agentSignal`、`confirmation: null`；无判定 blocker 的首轮有信号请求仍返回 `invalid_request`。
8. 停靠时只含参与类与判定类 blocker 为 `parkKind = awaiting_user`，并存精确 blocker 时为 `abnormal`；park 快照 `taskVerdict.status` 为 `failed` / `missing` 时通知一律为 `AttentionKind::NodeTaskBlocked`（判定优先），去重 key 为 `node:{node_run_id}:task_blocked:turn{ended_seq}`，归入「工作流等待参与」开关，不携带失败原因、未满足条件或模型输出。
9. `taskVerdict` 与产出物绑定随完成快照持久化在 `payload.completion.taskVerdict`；`GetWorkflowRun` 只读持久化 payload 投影，不读历史、不扫描工作区；重启后快照与绑定保留可投影，内存 token 全部失效，新回合重新签发。
10. Cloud、旧客户端按版本门禁 fail-closed；降级迁移把任何含 `workflow_task_verdict` 的组合归一为 `'none'`，不含该成员时沿用交接说明 ADR 的降级映射。

## 为什么不是这些替代方案

| 维度 / 替代方案 | 可靠性取舍 | 可扩展性取舍 | 用户易用性取舍 | 否决原因 |
| --- | --- | --- | --- | --- |
| 独立 judge 端点或外部判定模型（`failureBlock.evaluator` / Verifier） | 需要新增凭据、预算、超时和不可用降级，隐藏调用不可见 | 模型与版本冻结、跨 provider 适配成本高 | 多一份配置与费用说明 | 自动节点 ADR 已定同会话自评；独立 judge 属于后续演进，不在本期扩大范围 |
| 解析 assistant 文本或扩展 `outputContract` 判断达标 | 模型易漂移、剥离易污染输出或破坏 `additionalProperties: false` | 不覆盖 `text` 契约 | 强迫改结构化输出 | 与自动节点 ADR 同一否决理由；宿主 MCP 工具是唯一通道 |
| 新增数据库节点状态 `Blocked` 或独立阻塞表 | 需迁移与全链路状态机改动，漏改边缘分支风险高 | 每增等待原因都要膨胀底层枚举 | 与 `Pending` + `task_blocked` 投影无差异 | 交互式节点本就停在 `Pending`，用完成门禁 blocker 表达阻塞，零节点状态迁移 |
| 判定失败后软删建新节点行（照搬自动节点重试） | 交互式会话与多轮上下文无法沿用，`session_id` 唯一归属与回滚链竞态 | 两套历史语义分裂 | 丢掉已有多轮对话与人工上下文 | 交互式天然支持同一会话继续回合，新回合新 token 即重新判定 |
| 新增单值能力 `workflow_completion_verdict`，或把交互式判定能力只放内存不持久化 | 单值会覆盖 `workflow_completion` / `workflow_handoff`，同一节点同时开 `handoff` 与 `failureBlock` 必丢工具；只放内存时重启懒恢复丢失判定端点，节点可被普通确认绕过判定（fail-open） | 单值枚举随工具组合数乘性膨胀 | — | 在交接说明 ADR 的可组合集合中新增成员 `workflow_task_verdict`，持久化含它的组合；旧二进制降级一律 `'none'`，fail-closed |
| 旧二进制降级时把含判定的组合保留为 `workflow_completion` | 旧二进制失去判定端点却仍能普通确认完成，判定保护被静默绕过（fail-open） | 旧版本行为与新版本不一致 | — | 任何含 `workflow_task_verdict` 的组合降级为 `'none'`；这是对交接说明 ADR 降级规则的显式修改 |
| 沿用 `schemaVersion: 5` 或 `6` 并放开交互式 `failureBlock` | 已支持旧版本的 Desktop 不认识该组合，需靠其既有校验拒绝，语义升级无版本标记；复用 6 会与已批准的 `handoff` 冲突 | 版本号不再反映契约边界 | — | 按单调递增规则取下一个版本 7，且必须在 v6 之后落地；旧客户端拒绝高版本，fail-closed |
| 首期也支持 `end_turn` 完成策略 | `end_turn` 没有显式完成意图，Agent 每次提问回合都会触发判定，需要模型对普通问答自评 | 判定触发点从「有完成意图」扩张到每个回合 | 噪声大、误阻塞多，且无合法的「继续」语义 | 首期只支持 `completionSignal: agent`；编辑器打开开关时提示策略将改为 `agent`，关闭后保留 `agent` |
| 判定只绑定 `turnKey`，完成时不复核产出物 | 判定通过后、确认前用户手工改动声明文件，旧通过判定继续放行新内容 | 少一次声明文件观察 | 无需额外等待 | 判定同时绑定 `outputDigest` 与声明文件内容摘要，完成时复核，不一致或不可复核即过期；未声明文件不检测作为已登记风险 |
| 判定失败后阻断用户继续对话 | 用户被卡死只能 force，无法补充提示修复 | — | 差，且与交互式补充提示重试的诉求冲突 | 保留「继续当前步骤」为主操作，失败判定只阻断完成与下游 |
| `force` 要求输出契约合法 | 与交互式完成契约现有语义不一致，需要额外的 `outputContractSatisfied` 概念 | 两套 force 语义并存 | 结构化失败时用户没有逃生门 | 沿用交互式现有语义：`force` 可覆盖 `structured_invalid`，保留 raw output、不写 `structured_output` |

## 风险与未决问题

- **同会话自评的局限**：Agent 在完成任务后自行对照标准判定，可能偏宽松；独立上下文 Verifier 留作后续。缓解与自动节点 ADR 一致：要求结构化 `reason` 与 `unmetCriteria`，通过判定也在 Inspector 保留可读摘要供人工复核。
- **不支持 HTTP MCP 的 Agent**：会持续停在 `agent_signal_pending`（首轮叠加 `turn_unconfirmed`），不会进入判定分支，也不产生 `task_verdict_missing`；`task_verdict_missing` 只表示提交了有效完成信号但漏交或交不出合法判定。用户可继续对话或按既有首轮/非首轮规则 `force` 放行；编辑器与文档提示依赖工具调用能力。
- **未声明文件不检测（写入风险）**：判定绑定只覆盖结算回合的助手输出摘要与 `completion.files` 声明的文件；未声明的文件在判定通过后被改动不会使判定过期，旧的通过判定仍可能放行这些改动。编辑器与文档提示用户把需要验收的交付文件写进 `completion.files`。
- **声明文件观察的可靠性**：封存与复核必须基于同一次完整观察，区分可靠缺失与观测失败；任一观测不可用或不完整都按过期 fail-closed，不能用两个空集合证明一致。复核与既有 `declared_file_blockers` 共用同一次声明文件观察，避免两套结论分叉。
- **过期只在完成入口复核**：投影只读持久 payload、不扫描工作区，所以节点页在完成请求返回前仍展示「判定已通过」摘要；过期原因通过 `WorkflowNodeIncomplete` 的 `task_verdict_expired` blocker 返回并展示，与既有文件 blocker 的读取边界一致。前端不得在输出契约不满足时禁用 `force`。
- **新增 blocker 对既有条件的前置影响**：判定 blocker 出现时「确认并完成」按钮不可用；条件 allowlist 与卡片状态必须同步校验，避免旧前端尝试确认后收到 `WorkflowNodeIncomplete`。旧客户端因版本门禁不运行 v7 图，不会遇到新 blocker kind；wire 枚举仍按增量更新并保证未知 kind 视为阻塞。
- **版本次序依赖**：v7 必须在交接说明 v6 的产品实现合并到 Desktop main 之后落地；若 v6 延期或落地前已有更高版本被占用，按落地时下一个可用版本号顺延并同步本 ADR。v6 未落地前桌面实现可以并行准备，但不得合并。
- **局部调试替换 `criteria` 后重算**：按局部调试既有语义软删当前停靠行重算，新回合使用新标准重新判定并重新绑定产出物；被替换的旧回合不结算为失败、不进入判定历史，与自动节点一致。
- **重启恢复**：宿主 token 均在内存，重启后失效；已停靠的判定、绑定与失败/缺失状态保留在快照里可投影，继续对话的新回合重新签发并判定。
- **待定项**：独立 judge 模型与费用边界、`foreach`/`while` 容器内交互式节点的判定与阻塞、`end_turn` 完成策略的判定语义、Cloud 执行端对等，均留待后续 ADR。

验收（核心用例已登记，证据按实现情况标注；实现与落地运行按下列义务回填）：

- 未配置 `failureBlock` 的交互节点行为与版本号不变；`interactive + failureBlock` 仅在 `completionSignal: "agent"` 且 `schemaVersion >= 7` 时通过校验，`end_turn`、容器、低版本、空或超长 `criteria` 被拒绝；编辑器在 `end_turn` 节点打开开关时提示策略改为 `agent`、关闭只移除 `failureBlock` 并保留 `agent`；导入/交换校验与 v7 回落一致；v7 在 v6 产品落地之后才落地，顺序变化按下一个可用版本号顺延并同步 ADR。
- 可组合能力集合：三成员全部子集的规范编码与 `CHECK` 约束；交互式组合 `workflow_completion,workflow_task_verdict` 与 `workflow_completion,workflow_handoff,workflow_task_verdict` 持久化并重启恢复；自动节点仍不持久化；三端点各自只列自身工具且互不通用 token；降级迁移把含 `workflow_task_verdict` 的组合归一为 `'none'`，其余沿用交接说明映射。
- 判定三态：`EndTurn` + 有效信号下通过 → 确认/自动接受后正常完成且展示判定摘要；失败 → `task_verdict_failed`、缺失 → `task_verdict_missing`，普通完成/确认/自动接受均被拒且下游不执行；无完成信号（含只报 `passed: false`）按普通等待、不阻塞不通知且判定原因丢弃；`MaxTokens` / `MaxTurnRequests` 截断按 `turn_truncated` 异常停靠、不消费判定。
- 无效、迟到、旧 attempt 的判定调用不覆盖已接受判定；取消与封存后 token 失效；宿主 MCP 注入失败按运行期故障处理；不支持 HTTP MCP 的 Agent 停在 `agent_signal_pending`，不出现 `task_verdict_missing`。
- 判定绑定 `turnKey`、`outputDigest` 与声明文件完整观察：判定通过后改动声明文件内容、增删声明匹配路径、或任一侧观察不可用/不完整时，完成复核返回 `task_verdict_expired` 并拒绝普通确认；复核一致时正常放行；未声明文件改动不影响判定；继续对话补充提示后新回合重新判定，旧绑定不复用；重启后快照与绑定保留、token 失效。
- `force` 放行写完整 `completion_forced` 审计并派发下游：有信号时保留 `agentSignal`、`confirmation: null`、`requester: agent`；`force` 可覆盖 `structured_invalid` 并保留 raw output、不写 `structured_output`；首轮有信号且判定未达标时 `confirmInitialTurn` + `force` 放行并写审计，首轮有信号但判定通过未过期时该组合返回 `invalid_request`。
- 停靠类别：只含参与类与判定类 blocker 时 `awaiting_user`，并存 `structured_invalid` 等精确 blocker 时 `abnormal`；通知以判定为准发 `NodeTaskBlocked`，类别、去重 key（含回合序号）与隐私红线符合；`task_blocked` 投影、卡片动作与双语过期文案；旧客户端、Cloud 与降级迁移 fail-closed。

## 落地顺序

1. **ADR 批准与用例登记**：本 ADR 转为 `approved` 并在 `test-cases/desktop/core/workflow/` 登记核心测试用例；尚未实现的行为证据状态如实标 `Missing`。
2. **前置：交接说明 v6 落地**：交接说明 ADR 的桌面产品实现（`handoff`，v6）先合并到 Desktop main，v7 的超集基线与「新版本按序取号」前提成立。
3. **Desktop 实现**：在 `ora-space/desktop` 实现 D1–D5：交互式 `failureBlock` 校验与版本 7、编辑器开关提示与版本回落；可组合宿主能力集合成员、迁移与降级映射、三端点与独立 per-attempt token；判定消费与阻塞状态机（含截断差异、无信号丢弃原因）；产出物绑定封存与完成复核（`task_verdict_expired`）；`force` 语义与首轮 `confirmInitialTurn` + `force`；自动接受拦截；`parkKind` 与判定优先通知；投影与双语说明；补直接测试，产品 PR 描述写明本 ADR 状态。保持行为：未开启节点的工具、schemaVersion、完成门禁与停靠类别不变；开始改变的行为：开启节点的判定阻塞、过期复核、强制放行审计与通知。
4. **Specs 落地**：实现合并后将本 ADR 按最终实现同步正文与状态 `implemented`，回填核心用例证据与实现偏差记录。
