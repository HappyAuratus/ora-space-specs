# 循环内交互式 Agent 核心用例

本文件记录[循环内交互式 Agent 决策](../../../../decisions/desktop/core/workflow/20261222-scoped-interactive-agent-completion.md)的核心验证义务。ADR 当前为 `implemented`。代表性证据固定于 Desktop 合并提交 `61b8fcb96c196ccac33a5b1596e331f9dcd5d211`，证据状态与剩余缺口见各项义务。

## Scoped Interactive Configuration And Version Gate Must Fail Closed

### 风险

低版本客户端静默丢弃循环内交互配置或 `failureBlock` 导致行为退化；编辑器、`workflow-mock`、codec/transfer 与 Rust 图校验不一致；`autoAcceptAgentCompletion` 在解析期放宽既有 `>= 4` 门槛或编辑器在非 `interactive && agent` 下写出该字段；旧 `while` 交互图升级后被破坏或旧端打开新版 `v9` 运行时静默恢复。

### 前置状态

- `foreach` 与 `while` 外层区域内的交互式 Agent 节点，分别组合 `completionSignal: "end_turn"` / `"agent"` / 缺省、`failureBlock`、`autoAcceptAgentCompletion`、`handoff: true`、`completion.files`；
- 历史图样本：缺省或 `schemaVersion: 3..=8` 的 `foreach`/`while` 交互图，以及 `4..=8` 非交互或 `end_turn` 下携带 `autoAcceptAgentCompletion` 的历史图；
- 根级 `v5`/`v7`、容器自动 `v8` 与新版 `v9` 图，以及最高支持 `v8` 的旧端基线。

### 触发

编辑器开启/关闭区域内 `interactive` 与 `failureBlock`、切换 `completionSignal`、保存草稿、导入导出（codec/transfer）、mock 校验、启动解析与旧端打开磁盘上已停靠的 `v9` 运行。

### 必须成立

- `foreach`/`while` 区域内允许 `interactive: true`：未开 `failureBlock` 时允许 `"agent"` 与默认/显式 `"end_turn"`；开启 `failureBlock` 时须显式 `completionSignal: "agent"` 且 `criteria` 合法（1–4000 字符、拒绝未知字段），`handoff: true` 与 `completion.files` 正交组合；
- `autoAcceptAgentCompletion: true` 仅在 `interactive: true && completionSignal: "agent"` 下生效；编辑器与新写入归一化为仅在该组合下写入该字段（切回 `end_turn` 或关闭交互时不写出）；解析期保留既有布尔校验及字段出现时 `schemaVersion >= 4` 门槛，继续兼容 `4..=8` 的非交互或 `end_turn` 合法历史图（运行时视为不适用）；
- `agentConfig.schemaVersion` 扩展为缺省或 `3..=9`：`foreach` + `interactive: true`（无论是否启用 `failureBlock`）与 `while` + `interactive: true` + `failureBlock` 一律要求 `>= 9`（缺省或 `3..=8` 拒绝）；历史 `while` + `interactive: true`（无 `failureBlock`、缺省或 `3..=8`）解析期继续兼容，编辑保存时自动升至 `9`；关闭相关能力按既有最低能力版本规则回退；
- 编辑器开启 `failureBlock` 时若原为 `end_turn` 自动切为 `"agent"` 并提示，关闭时只移除 `failureBlock`、保留 `"agent"`；
- Rust 校验、编辑器、codec/transfer 与 `workflow-mock` 形状与门禁一致；旧端（`v8`）拒绝所有 `v9` 图，打开已停靠 `v9` 运行时因图不可解析按 `InvalidPending`/`FailRun` 失败关闭并保全证据；`sessions.host_capabilities` 沿用既有三成员集合，无新增数据库 schema 迁移。

### 禁止结果

- `foreach` 缺省或 `3..=8` 交互图通过解析；`autoAcceptAgentCompletion` 接受缺省或 `schemaVersion: 3` 的图；编辑器切到 `end_turn` 仍写入 `autoAcceptAgentCompletion: false`；旧端静默剥离字段执行 `v9` 图；为本能力新增非必要数据库迁移。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V01 `foreach`/`while` 交互与 `end_turn`/`agent`/`failureBlock`/`handoff`/`completion.files` 合法组合及非法配置拒绝，Rust、编辑器、codec/transfer、mock 一致 | [Rust 两容器交互门禁](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/application/src/workflow_run/engine/loop_graph/tests.rs#L107)；[Iteration 区域允许交互节点](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/application/src/workflow_run/engine/iteration.rs#L534)；[mock Loop 区域作用域识别](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/workflow-mock/src/validation.test.ts#L6)；[transfer v9 导入导出门禁](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L346)；[编辑器区域内交互配置](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/features/workflow-editor/workflow-agent-inactivity-field.test.tsx#L172)、[重试区隐藏与交互允许](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/features/workflow-editor/workflow-agent-retry-fields.test.tsx#L592)。缺编辑器区域内开启/关闭 `failureBlock` 自动切换 `completionSignal` 与 `handoff`/`completion.files` 组合前端测试，以及 mock 针对 `foreach` 交互与 `failureBlock` 非法组合的整图覆盖。 | `Partial` |
| V02 `autoAcceptAgentCompletion` 编辑器归一化（仅 `interactive && agent` 写入，切回 `end_turn` 不写入）与解析期保留布尔校验、`schemaVersion >= 4` 门槛及 `4..=8` 非交互/`end_turn` 历史图兼容 | [解析期 v4 门槛与历史图兼容](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/application/src/workflow_run/engine/loop_graph/tests.rs#L107)；[根级 v4 门槛](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/application/src/workflow_run/engine/agent_config.rs#L766)；[根级编辑器启用自动接受时写入 v4、agent 策略和开关](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/features/workflow-editor/workflow-agent-completion-fields.test.tsx#L259)。缺 Rust 解析器拒绝非布尔值、区域内编辑器归一化及切回 `end_turn` 移除该字段的直接测试。 | `Partial` |
| V03 `schemaVersion: 9` 版本门禁：`foreach` 交互缺省/`3..=8` 拒绝、`while` 交互+`failureBlock` 缺省/`3..=8` 拒绝、历史 `while` 无 `failureBlock`（缺省或 `3..=8`）兼容及编辑保存升 `9`、关闭回退与根级 `v5`/`v7`/容器自动 `v8` 回归 | [Rust v9 门禁与历史 while 兼容](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/application/src/workflow_run/engine/loop_graph/tests.rs#L107)；[容器自动 v8 回归](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/application/src/workflow_run/engine/loop_graph/tests.rs#L32)；[根级 v5 回归](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/application/src/workflow_run/engine/agent_config.rs#L813)、[根级 v7 交互门禁](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/application/src/workflow_run/engine/agent_config.rs#L885)；[transfer v9 门禁与历史 while 兼容](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L346)、[v8 往返回归](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L415)。缺编辑保存后关闭交互能力按最低版本规则回退的直接编辑器往返测试。 | `Partial` |
| V04 旧版 Desktop（`v8`）拒绝 `v9` 图与打开已停靠 `v9` 运行失败关闭并保全证据；复用现有 `sessions.host_capabilities` 且无新增 DB 迁移 | [未知/过高版本拒绝](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/application/src/workflow_run/engine/agent_config.rs#L900)；实现提交复用既有 `sessions.host_capabilities` 三成员集合且无新增数据库迁移。缺真实旧版 `v8` 二进制拒绝 `v9` 图及打开已停靠 `v9` 运行按 `InvalidPending`/`FailRun` 失败关闭并保全证据的直接验证。 | `Partial` |

### 决策依据

[循环内交互式 Agent 决策](../../../../decisions/desktop/core/workflow/20261222-scoped-interactive-agent-completion.md) D1、不变量 2。

## Scoped Interactive Position Guard And Session Identity Must Stay Isolated

### 风险

客户端或迟到请求绕过执行位置校验，操作旧项、旧轮或已归档/失效尝试；同 `nodeId` 跨项或跨轮复用可写 `Session` 污染上下文或变量池；交互等待被容器误结算为失败或提前推进下一项/下一轮。

### 前置状态

- `foreach` 多项输入（含已完成前缀、当前项前驱与下游、`fail`/`continue` 两策略）与 `while` 多轮运行（含 carried values、同时 `feedback`、`until`、上限策略与 `outputs`），各含交互式 Agent 成员；
- 存在已完成的旧项/旧轮、当前活动尝试、以及已归档（工作流已删除）或局部调试栅栏中的运行。

### 触发

首次进入区域交互节点、在 `Pending` 等待中保持、依次完成多项/多轮、以及携带旧 `nodeRunId`/旧 `roundIndex`/旧 `scope_id`/已归档运行的写入口请求（`prepare_completion`、`revalidate_completion`、completion claim、继续发送、停止当前回合、`park_node_run`）。

### 必须成立

- 共享位置守卫 `active_execution_position` 在 `effective_graph` 与持久事实之上校验：运行为 `Running`、工作流未删除、`foreach` 为当前未入账 `MAX(iteration)` 且 owner 尝试匹配（推进类动作还要求同项无未处理 `Failed` 兄弟）、`while` 为活动 `Running` scope 且 `exit` 为空、父 Loop 为 `Running`；
- 每次进入区域节点创建独立 `node_run_id` 与绑定 `Session`；同 `nodeId` 的其他项、轮、修订、尝试及撤回行不得复用当前可写会话，终态或失效位置的历史会话只读；
- 交互推进入口沿用既有 `runId`/`nodeRunId`/`Session` 接口并在 per-run gate / SQLite 事务内复核共享位置准入、调试栅栏与尝试身份，不信任客户端推导的 `scope_id`/`iteration`；停止入口在 per-run gate 内按 `Session` 复核当前节点行、调试栅栏、活动停止位置及请求携带的目标尝试 `nodeRunId`（不匹配或对非工作流会话携带时拒绝），并在运行时按当前物理回合 `turnId` 过滤迟到停止（不带 `turnId` 时停止当前活动回合，不带 `nodeRunId` 时不核对目标尝试，看门狗自动重发沿用同一 `turnId`）；
- `foreach` 合法交互等待不写入失败账本、不被 `errorStrategy: continue` 吸收、不提前提交下游/收集输出；合法完成或 `force` 后按原 `item`/`index` 推进同项后继，全项必要节点结算后恰好记账一次并进入下一项；
- `while` 合法交互等待保持活动 round scope 变量池不变；本轮必要节点合法完成后才计算同时 `feedback`、`until`、上限与 `outputs`，不重复创建下一轮或污染新轮。

### 禁止结果

- 跨项或跨轮复用可写 `Session`；等待期间提前推进下一项/下一轮或写失败账本；旧项、旧轮、失效修订或已归档运行的写请求产生副作用。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V05 `foreach` 连续多项真实会话隔离、已完成前缀与 `item`/`index` 保留、等待不触发 `fail`/`continue` 且不提前写下游/账本，完成后按原作用域推进并恰好记账一次 | [foreach 失败项最后在途回合补偿与恢复推进下一项](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L692)；[foreach 位置守卫与同项失败取消](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L181)。缺 `foreach` 连续多项正常交互完成（含首轮 `AwaitingInput` 后推进、跨项独立真实会话、已完成前缀与下游变量收集）的端到端组合验证。 | `Partial` |
| V06 `while` 活动轮 `Session` 与 `scope_id` 绑定、`feedback`/`until`/上限/`outputs` 仅在本轮合法完成后计算、下一轮独立且不污染新轮 | 尚无 `while` 容器交互多轮正常完成、同时 `feedback`/`until`/上限/`outputs` 结算与跨轮 `Session` 隔离的直接行为测试。 | `Missing` |
| V07 推进入口（`prepare_completion`、`revalidate_completion`、completion claim、继续发送、`park_node_run`）在 per-run gate / 事务内复核 `active_execution_position`、尝试身份与只读归档/调试栅栏，拒绝旧项/旧轮/旧 `scope_id` 操作；停止入口按 `Session` 复核当前节点行、调试栅栏、`active_stop_position` 及目标尝试 `nodeRunId`，运行时按当前物理回合 `turnId` 过滤迟到停止（不带 `turnId` 停止当前活动回合、不带 `nodeRunId` 不核对目标尝试、看门狗自动重发沿用同一 `turnId`） | [foreach 位置守卫与停止准入](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L181)；[prepare_completion 活动位置校验](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L449)；[上游修订后 while 已停靠成员的认领、准备、复核、完成与续修全部被拒](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/operations/tests/completion_identity.rs#L217)；[while 第二轮完成须指明当前尝试](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/loop_resume_tests.rs#L176)；[停止请求目标 nodeRunId 准入拒绝与匹配放行](https://github.com/ora-space/desktop/blob/798ae2594e348043217878c1359bf4b337ee4561/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L181)；[运行时按 turn_id 过滤旧回合停止与 load follower TurnStarted](https://github.com/ora-space/desktop/blob/798ae2594e348043217878c1359bf4b337ee4561/crates/agent-runtime/src/prompt_policy_tests.rs#L758)、[看门狗等待阶段按 turn_id 过滤停止](https://github.com/ora-space/desktop/blob/798ae2594e348043217878c1359bf4b337ee4561/crates/agent-runtime/src/prompt_policy_tests/wait_stops.rs#L202)；[chat store 跟踪 activeTurnId 与前端停止请求携带 nodeRunId/turnId](https://github.com/ora-space/desktop/blob/798ae2594e348043217878c1359bf4b337ee4561/packages/chat/tests/store.test.ts#L2927)、[RunNodeSessionChat 停止请求参数断言](https://github.com/ora-space/desktop/blob/798ae2594e348043217878c1359bf4b337ee4561/packages/app-shell/src/features/workflow-run/run-node-session-chat.test.tsx#L644)。缺只读归档、旧项/旧轮/旧 `scope_id` 的完整拒绝矩阵，以及上述入口在 `foreach` 中的对应测试。 | `Partial` |
| V08 终态、被撤回或已失效位置的区域交互历史会话保持只读，不与新项/新轮/新尝试共享可写会话 | [上游修订后 while 已停靠成员的认领、准备、复核、完成与续修全部被拒](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/operations/tests/completion_identity.rs#L217)，且被撤回尝试的记录保持不变。缺终态项/轮的历史会话只读、`foreach` 对应场景，以及新项/新轮/新尝试各自建立独立 `Session` 的直接测试。 | `Partial` |

### 决策依据

[循环内交互式 Agent 决策](../../../../decisions/desktop/core/workflow/20261222-scoped-interactive-agent-completion.md) D2、D3.3、不变量 1、2、6。

## Scoped Completion Gate Verdict Binding And Audited Force Must Match Root Contract

### 风险

区域内交互式 Agent 绕过完成门禁、判定三态或声明文件过期复核；同会话续修未轮换三类 token 导致迟到回报覆盖新回合判定；自动接受被拒后状态与提醒不一致；交互 `force` 在 `structured_invalid` 下偏离外层交互契约或丢失审计。

### 前置状态

- `foreach` 与 `while` 区域内启用交互式完成协议的 Agent（覆盖普通交互与同时启用 `failureBlock`、`completion.files`、`handoff: true`、`autoAcceptAgentCompletion: true`）；
- 具备真实 HTTP MCP 端点 `/mcp/{token}`、`/mcp/verdict/{token}`、`/mcp/handoff/{token}`，以及不支持 HTTP MCP 的 Agent 场景。

### 触发

正常 `EndTurn` 搭配有效完成信号（判定通过、失败、缺失）、无信号或异常回合、声明文件修改或不可读、用户在同一 `nodeRunId`/`Session` 补充提示续修、自动接受认领、普通确认、首轮确认以及显式 `force`（含 `structured_invalid`）。

### 必须成立

- 每次物理发送签发绑定 `(nodeRunId, attemptId)` 的三类独立 per-attempt token，互不通用；同一 `nodeRunId` 与 `Session` 续修发起新物理发送前撤销旧 token 并重签，不创建替换节点行；park 原子封存 `turnKey`、`outputDigest`、`declaredFiles` 完整内容摘要并撤销内存 token；迟到/非法/旧 token 调用返回 `stale_attempt`/`not_awaiting`，不覆盖新回合判定；
- 仅正常 `EndTurn`、非 provisional、无 `TurnUnknown` 且携带匹配 `turnKey` 的显式完成信号时消费本回合判定；无信号或异常回合不消费判定且不生成 `task_verdict_missing`；不支持 HTTP MCP 的 Agent 保持既有无信号等待语义；
- `task_verdict_failed`、`task_verdict_missing`、`task_verdict_expired`（`outputDigest` 或 `completion.files` 观察不一致/不可读/不完整时 fail-closed）阻断普通完成与自动接受；`confirmInitialTurn` 与信号确认不消除判定 blocker；
- `autoAcceptAgentCompletion` 走同一完成认领与 `active_execution_position` 复核：门禁拒绝且该行仍处于同一次 `Pending` 停靠且位置有效时保持等待并发布一次 `AttentionRequired`；若停靠已取消、替换或位置已失效则沿用已提交状态且不发布提醒；
- 显式 `force` 需二次确认并完整记录覆盖的 blockers、信号归属与首轮组合；交互 `force` 在 `structured_invalid` 下保留 raw output、不写 `structured_output` 并合法推进 scoped 下游；
- 可选 `handoff` 按回合隔离封存，仅随合法完成或 `force` 提交至所属作用域。

### 禁止结果

- 判定失败、缺失或过期被普通确认或自动接受放行；旧 token 覆盖新回合判定或复活已停止作用域；同会话续修误建替换节点行；自动接受在已取消/失效停靠上补发提醒；交互 `force` 因 `structured_invalid` 被拒或写入脏 `structured_output`。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V09 `foreach` 与 `while` 各自覆盖判定通过、失败、缺失、无信号、异常回合与不支持 HTTP MCP 的停靠快照及 blocker | 尚无 `foreach`/`while` 区域内经真实 HTTP MCP 端点覆盖判定通过/失败/缺失、无信号、异常回合及不支持 HTTP MCP 的直接组合测试（首轮 `AwaitingInput` 后推进亦无测试守住）。 | `Missing` |
| V10 声明文件修改、增删或读取失败/观察不完整时 fail-closed 返回 `task_verdict_expired`，且首轮确认与信号确认均不能消除判定 blocker | 尚无区域内声明文件变更/不可读触发 `task_verdict_expired` 与首轮/信号确认不可消除判定 blocker 的直接组合测试。 | `Missing` |
| V11 `autoAcceptAgentCompletion` 被拒后，同一次有效 `Pending` 停靠保持等待并发布一次 `AttentionRequired`；停靠已取消/替换或位置失效时沿用已提交状态且不发布提醒 | 尚无区域内 `autoAcceptAgentCompletion` 门禁被拒后有效停靠发布一次提醒、失效停靠静默的直接组合测试。 | `Missing` |
| V12 同一 `nodeRunId` 与 `Session` 补充提示续修开启新物理回合、重新判定，三类 per-attempt token 隔离与轮换，非法/迟到回报返回 `stale_attempt` 不覆盖新判定 | 尚无区域内同 `nodeRunId`/`Session` 续修重签三类 per-attempt token 及旧 token 返回 `stale_attempt` 的直接组合测试。 | `Missing` |
| V13 区域内显式 `force` 二次确认与完整审计（覆盖 blockers、信号归属、首轮组合），以及 `structured_invalid` 下保留 raw output、不写 `structured_output` 并合法推进 scoped 下游 | 尚无区域内显式 `force` 完整审计与 `structured_invalid` 保留 raw output 推进 scoped 下游的直接组合测试。 | `Missing` |
| V14 区域内交互式 `failureBlock` 与 `handoff: true` 共存，交接说明按回合隔离封存并仅随合法完成或 `force` 提交至所属作用域 | 尚无区域内交互式 `failureBlock` 与 `handoff: true` 共存及按回合隔离封存的直接组合测试。 | `Missing` |

### 决策依据

[循环内交互式 Agent 决策](../../../../decisions/desktop/core/workflow/20261222-scoped-interactive-agent-completion.md) D2.2、D3.2、不变量 3。

## Container Failure Loop Exit And Concurrent Actions Must Cancel Stale Waiting

### 风险

容器同项失败、`while` 同轮致命失败或 `loopExit` 提交后留下孤立可操作 `Pending` 交互行；已失败项内的在途交互回合无法停止而继续写入共享工作树；`loopExit` 未等清理回执提前发布输出或漏撤 `handoff` token；并发点击导致重复结算；冻结图不可读时节点滞留。

### 前置状态

- `foreach` 当前项或 `while` 活动轮内存在交互式 Agent（含已 `Pending` 或在途 `Running`），同时存在并行兄弟（可失败、完成或触发 `loopExit`）及外层独立就绪分支；
- 构造停靠提交与同项失败/`loopExit`/整图取消/调试撤回交错、完成与继续/停止/重复点击竞争、以及冻结图不可读场景。

### 触发

同项兄弟未处理 `Failed`、用户对失败项内仍在途的交互回合发起停止、`while` 同轮致命失败或 `loopExit` 提交（含异步清理成功与失败）、停靠或晚到回合结束与终态交错、并发交互动作。

### 必须成立

- 停靠提交时若运行已 `Failed`、`foreach` 当前项已存在未处理 `Failed` 兄弟、`while` 活动轮非 `Running`/已记录 `exit` 或尝试已被取消/调试撤回，同事务结算为 `Cancelled`、保全 `file_changes` 与观测快照，不留下孤立 `Pending`、不写变量池、不制造虚假 `BlockedTaskVerdict`；晚到回合结束不得复活已终态行；
- `foreach` 当前项发生未处理 `Failed` 时，同事务取消该项内全部 `Pending` 交互节点（无论是否启用 `failureBlock`）并保全证据，事务提交后撤销受影响尝试的完成信号、判定与 `handoff` 内存 token；仍在途的交互 `Running` 兄弟允许用户「停止当前回合」（不要求同项无未处理 `Failed`），停止后按失效补偿收口为 `Cancelled` 并保全证据，待在途兄弟自然排空后按 `fail`/`continue` 恰好记账一次；
- `while` `loopExit` 提交时，同事务持久化退出意图、冻结退出输出、取消同轮内全部 `status IN (0, 1)`（含 `Pending` 交互等待与 `Running` 兄弟）并保全证据；事务提交后撤销三类内存 token（迟到调用以已提交行状态为准）；随后异步停稳在途会话与回合驱动，收到清理成功回执后才发布冻结输出，清理失败则失败关闭；
- 容器内沿用既有调度波次边界：`foreach` 存在在途 `Running`/`Pending` 成员时保持现行 `plan_advance` 等待下一次 advance（不新派发同项其他就绪节点）；`while` 同轮可继续派发无依赖独立就绪节点与可达 `loopExit`；外层独立就绪分支继续执行；
- 并发完成/继续/停止/取消/调试/重复点击经 per-run gate 与事务裁决最多一方成功，账本与轮次切换恰好一次；冻结图不可读时保守失败关闭至整图失败，不滞留 `Running`/`Pending`。

### 禁止结果

- 失败项或已退出轮留下可继续/可完成的 `Pending` 行；已终态行被晚到回合复活；`foreach` 失败项拒绝停止在途交互回合；`loopExit` 跳过清理回执直接发布输出或漏撤 `handoff` token；冻结图不可读导致节点永久挂起。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V15 停靠与终态/同项失败/`loopExit`/调试撤回交错时按失效补偿同事务收口为 `Cancelled` 并保全证据，晚到回合不复活已终态行 | [foreach 失败项在途交互回合经停靠补偿收口为 Cancelled](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L692)；[foreach 同项失败下停靠失效补偿](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L181)。缺停靠与 `while` `loopExit`、整图终态、调试撤回交错及晚到回合不得复活已终态行的直接测试。 | `Partial` |
| V16 `foreach` 同项未处理失败同事务取消全部 `Pending` 交互行、提交后撤销三类 token，允许停止失败项内在途交互回合并收口为 `Cancelled`，排空后按 `fail`/`continue` 一次记账 | [foreach 同项失败取消 Pending 交互行与允许停止在途回合](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L181)；[失败项最后在途回合补偿与恢复后按 continue 一次记账并推进下一项](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L692)。缺 `fail_node` 提交后撤销三类内存 token 调用点的直接断言，以及 `errorStrategy: fail` 排空收口的直接测试。 | `Partial` |
| V17 `while` 同轮致命失败及 `loopExit` 同事务取消受影响行、提交后撤销三类 token，异步清理成功回执后发布冻结输出、清理失败则失败关闭 | [loopExit 撤销函数撤销完成、判定与 handoff 三类内存 token](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/executor/loop_exit.rs#L412)。仅直接测试 `revoke_cancelled_attempt_tokens` 函数本身；缺 `loopExit` 提交后调用点（删掉调用点不会导致测试失败）、`while` 同轮致命失败取消容器交互行，以及异步清理成功回执发布冻结输出与清理失败收口的直接测试。 | `Partial` |
| V18 并发完成/继续/停止/取消/调试/重复点击幂等裁决；外层独立分支与 `while` 同轮独立就绪节点继续派发、`foreach` 保持现行 `plan_advance` 波次边界 | 尚无区域交互并发写入口竞争裁决及外层/同轮独立分支与 `foreach` 波次边界的直接组合测试。 | `Missing` |
| V19 冻结图不可读时保守失败关闭至整图失败，不滞留 `Running`/`Pending` | [启动清扫冻结图损坏失败关闭且不留 Running/Pending](https://github.com/ora-space/desktop/blob/e870aaccc918cdec0c35a727234a450439ee18c5/crates/backend/src/workflow/run/scoped_interactive_evidence_tests.rs#L728)；[foreach 在线兄弟失败时冻结图损坏失败关闭并保留各节点证据](https://github.com/ora-space/desktop/blob/eaf9999c9eb5b3743c821a617dce0db2c7bd3016/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L296)；[迟到失败守卫与已终态运行不覆盖语义](https://github.com/ora-space/desktop/blob/eaf9999c9eb5b3743c821a617dce0db2c7bd3016/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L439)。缺 `while` 容器在线路径冻结图损坏时兄弟失败收口的直接组合测试。 | `Partial` |

### 决策依据

[循环内交互式 Agent 决策](../../../../decisions/desktop/core/workflow/20261222-scoped-interactive-agent-completion.md) D2.1、D3.1、D3.3、不变量 2、4。

## Boot Recovery Must Preserve Only Proven Scoped Interactive Waiting

### 风险

重启时 `while` 合法交互等待被误按 `interrupted_by_restart` 失败关闭，或 `loops_only_waiting` 放宽过头导致普通 `Running` 中断与损坏快照/缺失 `Session` 的 `Pending` 永久滞留；重启后恢复了旧内存 token 或破坏 `foreach` 波次边界。

### 前置状态

- 持久化处于合法 `Pending` 停靠的 `foreach` 当前项与 `while` 活动轮交互节点（含普通交互与启用 `failureBlock`），同时构造外层独立就绪分支、`while` 同轮独立就绪节点、`foreach` 同项未派发就绪节点；
- 异常与并存样本：同项/同轮存在普通 `Running` 兄弟、`sessions` 缺失或已删除、`payload.completion` 快照缺失或损坏、位置已失效、脚本退避等待、已提交 `loopExit` 清理未完成。

### 触发

进程崩溃并重启（含重复重启），执行 boot sweep 与 reconcile，重启后用户在保留的交互节点读取历史、继续发送或完成。

### 必须成立

- boot sweep 与 reconcile 共用同一稳定等待判定：容器内交互式 `Pending` 行仅在有效图可解析且声明 `interactive: true`、`active_execution_position` 成立、`session_id IS NOT NULL` 且对应未删除 `sessions` 归属匹配、`payload.completion` 快照存在且可解析时保留；
- `loops_only_waiting` 识别活动 `while` 轮内的合法容器交互等待（与自动 `BlockedTaskVerdict`、已调度脚本重试定时器并列），在不存在其他实际执行中的 `Running` 兄弟时保留父 Loop owner 与活动轮；
- 内存中的完成信号、判定与 `handoff` token 均不跨进程恢复；重启保留原项/轮身份、已结算前驱、会话历史、已封存快照与 `declaredFiles` 绑定，继续发送开启新物理回合并重签 token；
- 重启后不阻塞外层独立就绪分支与 `while` 同轮独立就绪节点派发；`foreach` 沿用现行波次边界，存在稳定等待时不新派发同项其他就绪节点；已提交 `loopExit` 继续重放未完成清理；
- `foreach` 同项普通 `Running` 兄弟中断按当前项失败吸收并触发同项失败清理；`while` 同轮普通 `Running` 兄弟中断按整图失败关闭且不留无主 `Pending`；缺失/损坏 `Session`、快照、不可解析图或失效位置的容器交互等待一律失败关闭并记录可定位原因。

### 禁止结果

- 合法 `while` 交互等待重启后被误杀；损坏快照或缺失 `Session` 的容器交互行静默新建会话或永久等待；重启后旧 token 仍可提交；重启在 `foreach` 稳定等待期间越过波次边界派发同项新节点。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V20 `foreach` 与 `while` 合法容器交互停靠跨进程重启（含重复重启）保留项/轮身份、`Session`、快照与绑定，内存三类 token 失效且继续发送重签新 token | [while 合法交互停靠 boot sweep 保留](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L263)；[根级交互等待在 Failed 运行保留回归](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L945)。当前为同进程 boot sweep 测例；缺 `foreach` 容器交互重启保留、真实跨进程（含重复重启）后内存三类 token 失效及继续发送重签新 token 的直接验证。 | `Partial` |
| V21 重启后继续派发外层独立就绪分支与 `while` 同轮独立就绪节点、`foreach` 保持现行波次边界，并与脚本退避等待、已提交 `loopExit` 清理恢复共存 | 尚无容器交互重启后外层/`while` 独立分支派发、`foreach` 波次边界以及与脚本退避/已提交 `loopExit` 共存的直接组合测试。 | `Missing` |
| V22 `foreach` 同项普通 `Running` 兄弟中断吸收为项失败并取消同项 `Pending` 交互行保全证据；`while` 同轮普通 `Running` 兄弟中断整图失败关闭且不留无主 `Pending` | [while 同轮 Running 兄弟中断后 boot sweep 将运行标为 Failed](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L321)。缺 `while` 无残留 `Pending` 的直接断言，以及 `foreach` 同项中断后取消交互行并保全证据的直接测试。 | `Partial` |
| V23 缺失/删除 `Session`、缺失/损坏 `completion` 快照、图不可解析或位置失效的容器交互等待在 boot sweep 与 reconcile 均失败关闭且不静默新建会话 | [while 容器交互损坏快照及已删除会话在 boot sweep 中失败关闭](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L263)；[reconcile 的稳定等待筛选排除损坏快照](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/scoped_interactive_tests.rs#L385)。缺 `foreach` 对应损坏样本、图不可解析、位置失效，以及 reconcile 最终失败收口且不静默新建会话的直接测试。 | `Partial` |

### 决策依据

[循环内交互式 Agent 决策](../../../../decisions/desktop/core/workflow/20261222-scoped-interactive-agent-completion.md) D4.1、D4.2、不变量 5。

## Scoped Projection Notifications And Debug Rollback Must Target The Exact Attempt

### 风险

运行页无法区分当前等待的项/轮或多交互兄弟；过期通知凭 `nodeId` 误跳到新项或新轮导致误操作；通知泄露候选或失败原文；被局部调试撤回或快照切换淘汰的尝试仍可交互或重开已结算项/轮。

### 前置状态

- `foreach` 与 `while` 运行处于单节点或多交互兄弟同时等待，含普通交互与判定失败/缺失/过期；
- 已发布 `AttentionRequired` 通知后，原尝试已结算、被替换或位置失效；
- 运行执行局部调试重算、快照版本切换与回滚。

### 触发

打开运行页查看容器摘要与多兄弟入口、触发继续/二次确认 `force`、点击有效或过期通知、在局部调试撤回或快照切换后对旧尝试发起继续/停止/完成并观察新尝试与恢复。

### 必须成立

- 沿用运行页节点卡片、对话窗与完成动作，区域导航与成员详情面包屑展示 `foreach` 当前项与总项数，顶层路径栏的容器按钮只展示成员数与总项数，轮次切换仅在已开始项间导航；后端在同一 SQLite 读事务快照内按当前活跃 `foreach` 容器尝试实际生效的修订图解析 `iteratorSelector`（无修订时使用冻结快照），并通过运行详情的 `iterationTotalItems` 按容器投影数组长度；前端优先使用该容器有效投影值，仅旧宿主省略整个 `iterationTotalItems` 字段时回退冻结快照 `iteratorSelector` 解析，新宿主返回该字段但缺少该容器有效值时不回退旧数组、沿用已开始项数（不设置 `totalItems`）；展示总数取可用数组长度与已开始项数的较大值，无可用数组长度时展示已开始项数；局部调试换源续跑切至不同长度数组后，路径栏、区域导航与成员详情面包屑同步展示修订总数；运行页展示 `while` 活动轮/上限、等待成员的 Agent 名称、精确 `nodeRunId` 与等待原因/blocker 摘要；同一项/轮多个交互兄弟同时等待时提供各自独立的定位与介入入口；
- 判定失败/缺失/过期主操作为「继续当前步骤」，显式 `force` 使用二次确认与完整审计；历史项/轮与被替换尝试只读可查；
- `AttentionRequired` 按 `nodeRunId` 与回合通知规则去重、仅在有效等待提交后发布、遵守隐私契约（不携带候选原文）；通知携带 `runId`/`nodeId`/`nodeRunId`，打开时复核原尝试位置与有效性，过期或失效点击回退至该尝试的只读历史或运行概览，绝不凭 `nodeId` 跳转至新项/新轮/新尝试；
- 被局部调试撤回或快照切换淘汰的尝试拒绝继续、停止与完成，既有证据与会话只读保全；新调试尝试按生效修订图与共享工作树独占准入建立独立 `Session`，恢复不重开已结算项或已提交轮次。

### 禁止结果

- 容器 `Running` 遮蔽内部交互等待；多兄弟共用入口导致错点；过期通知按 `nodeId` 跳转到新项/新轮；通知正文泄露候选或判定原文；被调试撤回的行仍可继续/完成或覆盖前任证据。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| V24 `foreach` 容器导航及成员详情面包屑展示所选项与总数，顶层路径栏的容器按钮只展示成员数与总项数；后端在同一 SQLite 读事务快照内按当前活跃 `foreach` 容器尝试实际生效的修订图解析 `iteratorSelector`（无修订时使用冻结快照），并通过 `iterationTotalItems` 按容器投影数组长度；前端优先使用该容器有效投影值，仅旧宿主省略整个 `iterationTotalItems` 字段时回退冻结快照 `iteratorSelector` 解析，新宿主返回该字段但缺少该容器有效值时不回退旧数组、沿用已开始项数（不设置 `totalItems`）；展示总数取可用数组长度与已开始项数的较大值，无可用数组长度时展示已开始项数；局部调试换源续跑切至不同长度数组后，路径栏、区域导航与成员详情面包屑同步展示修订总数，导航仅限已开始项。运行页展示 `while` 轮/上限、Agent 名称、精确 `nodeRunId` 与 blocker 摘要，多交互兄弟同时等待时提供独立入口，历史项/轮只读 | [foreach 多交互兄弟带精确 nodeRunId 独立按钮与聚焦](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/features/workflow-run/run-theater-region-navigator.test.tsx#L209)；[while 活动轮多交互兄弟带精确 nodeRunId 独立按钮与聚焦](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/features/workflow-run/run-theater-region-navigator.test.tsx#L253)；[buildDisplayRun 解析直接与嵌套 iteratorSelector，缺值、非数组或非法路径时不填 totalItems](https://github.com/ora-space/desktop/blob/78085b70da3ab7c962b8962b0d3f4a6db3e48d22/packages/app-shell/src/state/data/workflow-runs.test.ts#L261)；[缺省 totalItems 时区域导航按已开始项数显示第 2/3 轮](https://github.com/ora-space/desktop/blob/78085b70da3ab7c962b8962b0d3f4a6db3e48d22/packages/app-shell/src/features/workflow-run/run-theater-path-rail.test.tsx#L96)；[foreach 区域摘要与轮次按钮展示输入总项数](https://github.com/ora-space/desktop/blob/78085b70da3ab7c962b8962b0d3f4a6db3e48d22/packages/app-shell/src/features/workflow-run/run-theater-region-navigator.test.tsx#L299)；[顶层路径栏容器按钮与区域导航的总数不低于已开始项数](https://github.com/ora-space/desktop/blob/78085b70da3ab7c962b8962b0d3f4a6db3e48d22/packages/app-shell/src/features/workflow-run/run-theater-path-rail.test.tsx#L282)；[RunTheater 区域导航与成员详情面包屑展示相同总数，轮次菜单仅列已开始项](https://github.com/ora-space/desktop/blob/78085b70da3ab7c962b8962b0d3f4a6db3e48d22/packages/app-shell/src/features/workflow-run/run-theater-region-context.test.tsx#L56)；[后端调试换源续跑前后 iterationTotalItems 由 5 投影为 2](https://github.com/ora-space/desktop/blob/1c0a8bb1847d2397b3f9970c95f89df3186482f8/crates/backend/src/workflow/run/debug_tests/foreach.rs#L556)；[buildDisplayRun 优先采用后端 iterationTotalItems 并保留旧宿主冻结快照回退](https://github.com/ora-space/desktop/blob/1c0a8bb1847d2397b3f9970c95f89df3186482f8/packages/app-shell/src/state/data/workflow-runs.test.ts#L330)；[RunTheater 换源续跑后路径栏、区域导航与成员详情面包屑均展示修订总数](https://github.com/ora-space/desktop/blob/1c0a8bb1847d2397b3f9970c95f89df3186482f8/packages/app-shell/src/features/workflow-run/run-theater-region-context.test.tsx#L178)；[后端 get_run_detail 读事务快照并发续跑仍返回修订 total 2](https://github.com/ora-space/desktop/blob/cf66b92bc51b212fb25aeb58e4bb5f79b575319c/crates/backend/src/workflow/run/debug_tests/foreach.rs#L659)；[新宿主缺容器条目时不回退冻结快照旧数组](https://github.com/ora-space/desktop/blob/cf66b92bc51b212fb25aeb58e4bb5f79b575319c/packages/app-shell/src/state/data/workflow-runs.test.ts#L357)。缺从输入未产出或非数组到三个入口回退展示的组合验证，以及运行页完整投影（`while` 上限、blocker 摘要、二次确认 `force` 与历史项/轮只读视图）的集成测试。 | `Partial` |
| V25 `AttentionRequired` 按 `nodeRunId` 去重、不携带候选原文，打开时核对原尝试有效性，过期或失效点击回退该尝试只读历史或运行概览而不按 `nodeId` 跳转新项/新轮 | [node_awaiting_input 绑定 nodeRunId 及过期尝试回退概览](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L1264)；[task_blocked 按 nodeRunId 去重](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L559)、[不泄露判定正文](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L614)。缺 `node_parked_abnormally` 绑定 `nodeRunId` 过期回退及 `foreach`/`while` 跨项/跨轮真实通知去重与跳转的直接组合测试。 | `Partial` |
| V26 局部调试撤回或快照切换淘汰的尝试拒绝继续、停止与完成，前任证据与会话只读保全，新调试尝试按生效修订图与共享工作树准入建立独立 `Session` | [上游修订后 while 已停靠成员的认领、准备、复核、完成与续修全部被拒](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/operations/tests/completion_identity.rs#L217)，覆盖停稳中、停稳失败与已生效三个阶段，且被撤回尝试的记录保持不变；[上游修订撤回 while 已停靠成员并关闭其作用域](https://github.com/ora-space/desktop/blob/61b8fcb96c196ccac33a5b1596e331f9dcd5d211/crates/backend/src/workflow/run/debug_tests.rs#L833)。缺 `foreach` 对应场景、快照切换淘汰、拒绝停止，以及新尝试按修订图与共享工作树准入建立独立 `Session` 的直接测试；`prepare_completion` 是否读取修订图也没有测试守住。 | `Partial` |
| V27 局部调试与回滚恢复遵守共同派发范围、停稳栅栏与字节保真，不重开已结算 `foreach` 项或已提交 `while` 轮次 | 尚无容器交互场景下局部调试与回滚恢复遵守共同派发范围、停稳栅栏、字节保真且不重开已结算项/轮的直接组合测试。 | `Missing` |

### 决策依据

[循环内交互式 Agent 决策](../../../../decisions/desktop/core/workflow/20261222-scoped-interactive-agent-completion.md) D4.3、D5、不变量 1、6；[桌面注意力事实与通知](../../../../decisions/desktop/notification/0-attention-facts-and-click-to-navigate-toasts.md)。
