---
status: implemented
---

# 循环内交互式 Agent：复用会话和完成门禁，按活动项或轮结算

允许 Desktop 外层 `foreach`（Iteration）与 `while`（Loop）的区域成员使用既有交互式（HITL）Agent 完成协议，包括同一会话续修、显式完成信号、首轮确认、人工确认、自动接受、声明文件门禁、可选 `failureBlock` 任务判定阻塞、可选 `handoff` 交接说明与显式 `force` 审计。所有交互动作统一受当前有效执行位置守卫约束，结果仍由所属容器的既有事务提交并推进调度。区域内合法交互等待是正常的未结算状态，不会被容器当作失败项或中断轮次。

本决策已转为 `implemented`，核心验证义务与当前直接证据维护于 [循环内交互式 Agent 核心用例](../../../../test-cases/desktop/core/workflow/scoped-interactive-agent-completion.md)。范围覆盖 Desktop 图校验与配置版本、共享执行位置准入、停靠/终态清理与竞态补偿、完成门禁与判定续修、跨进程重启恢复、局部调试/回滚/版本接管兼容、运行页投影与通知定位、编辑器/codec/transfer/mock 与中英文产品文档。Cloud 对等、嵌套容器、并行 `foreach`、批量确认、独立 judge 模型及 `end_turn` 模式下的任务判定不在本决策范围内，留待各自后续决策。

## 继承与修改

| 前序决策 | 处理 | 本决策规则 |
| --- | --- | --- |
| [节点运行时编排](0-node-runtime-orchestration.md) D1、D2、D5、D7 | 继承 | 复用节点运行时注册表、per-run 串行门与提交后失效事件；区域仍为外层黑盒，每个作用域仍为 DAG。 |
| [foreach 迭代](20260915-iteration-composite-runtime.md) D2–D7 | 修改并继承 | 取消首版对区域内 `interactive: true` 的禁止；保持串行逐项结算、按项账本、`fail`/`continue` 错误策略与已完成前缀隔离。 |
| [while 轮次作用域](20261013-while-loop-with-durable-round-scopes.md) D1、D2、D5、D6 | 修改并继承 | 活动轮内合法交互等待（含普通交互与交互任务判定）跨重启保留；轮次变量池、同时 feedback、上限两策略、`loopExit` 清理及普通执行中断失败边界不变。 |
| [交互式节点完成契约](20261021-interactive-node-completion.md) D1–D8 | 扩展 | 同一 `EndTurn` 门禁、park 快照、`prepare`/`revalidate`、`turn_unknown` 处理及 `force` 审计（含保留 raw output、覆盖 `structured_invalid`）适用于区域成员。 |
| [产出物声明](20261023-interactive-deliverable-contract.md)、[首轮确认](20261102-first-turn-confirmation.md)、[显式完成信号](20261110-agent-completion-signal.md)、[最终尝试产出](20261118-interactive-retry-output.md) | 继承 | 声明文件判定、首轮显式确认、独立 `ora_complete_workflow_step` 工具与最终尝试产出窗口均直接复用，不建容器专用协议。 |
| [节点级失败路由](20261208-node-failure-routing.md) D1–D3 | 继承，明确范围 | 交互等待、未确认及语义判定阻塞不触发 `failBranch` 或容器错误策略；真正的执行期失败按既有策略传播。 |
| [自动节点任务判定](20261216-agent-task-verdict-blocking.md)、[交互式任务判定](20261221-interactive-agent-task-verdict-blocking.md) | 扩展 | 区域内交互式 Agent 可同时启用 `failureBlock`（须显式 `completionSignal: "agent"`），复用三成员可组合宿主能力、独立端点、判定三态、产出物绑定与过期复核、`autoAcceptAgentCompletion` 拦截与同会话续修。 |
| [循环内自动 Agent 任务判定](20261222-scoped-agent-task-verdict-blocking.md) D1–D6 | 继承并扩展 | 抽取共享活动执行位置准入，扩展停靠失效补偿、同项失败/早退清理与启动稳定等待识别；自动节点仍保留其候选快照、原语重试与自动 `force` 必须满足输出契约的独立约束。 |
| [节点间交接说明](20261221-node-context-handoff.md) D2–D5 | 继承 | 交接工具与按回合封存可与区域交互式 `failureBlock` 共存，仅随合法完成或 `force` 提交至所属作用域。 |
| [局部调试](20261124-debug-from-selected-execution.md)、[共同派发范围](20261219-debug-dispatch-scope.md)、[只读归档](20261217-workflow-delete-read-only-run-archive.md)、[共享工作树准入](20261220-shared-worktree-admission.md)、[回滚前字节保真](20261221-pre-rollback-checkpoint-byte-fidelity.md) | 继承 | 复用有效修订图、停稳栅栏、共享工作树独占准入、文件证据保真与归档只读拒绝；被撤回/淘汰行失去交互资格。 |
| [桌面注意力事实与通知](../../notification/0-attention-facts-and-click-to-navigate-toasts.md) | 继承 | `AttentionRequired` 绑定原 `nodeRunId`，遵循既定去重与隐私契约。 |

## 决策

### D1：配置边界、版本门禁与降级兼容

1. **配置组合与 `completionSignal` 边界**
   - `foreach` 与 `while` 外层区域成员均允许配置 `interactive: true`：
     - 未启用 `failureBlock` 时，允许 `completionSignal: "agent"` 与既有默认/显式 `completionSignal: "end_turn"`，完成契约分别沿用外层 `agent` 与 `end_turn` 策略。
     - 启用 `failureBlock: { criteria }`（去首尾空白后 1–4000 字符、拒绝未知字段）时，**必须**显式配置 `completionSignal: "agent"`；`end_turn` 或缺省均拒绝。
     - `autoAcceptAgentCompletion: true` 仅在 `interactive: true && completionSignal: "agent"` 下生效（行为同 D3）；编辑器与新写入归一化为仅在 `interactive: true && completionSignal: "agent"` 时写入该字段。解析期保留既有布尔类型校验及字段出现时 `schemaVersion >= 4` 的门槛，继续兼容非交互或 `end_turn` 下携带该字段的合法历史图（`4..=8`），运行时按既有策略视为不适用。
     - `handoff: true` 与 `completion.files` 可与上述配置正交组合。
   - 编辑器在 `foreach`/`while` 区域内取消对 `interactive` 的禁用，并允许开启 `failureBlock`；在 `end_turn` 节点开启 `failureBlock` 时自动切为 `"agent"` 并显式提示，关闭 `failureBlock` 只移除该字段、保留 `"agent"`。界面同时提示串行人工介入成本以及 `failureBlock`/完成信号依赖宿主 HTTP MCP 能力。

2. **配置版本门禁 `agentConfig.schemaVersion: 9`**
   - 在当前最高支持版本 `8`（循环内自动 Agent `failureBlock`）之上单调递增引入 **`schemaVersion: 9`**，作为 `8` 的超集；解析支持范围扩展为缺省或 `3..=9`（缺省沿用既有不设版本门槛的旧形态，具体能力仍受下述门槛约束）。
   - 根级自动 `failureBlock`（`>= 5`）、根级交互 `failureBlock`（`>= 7`）、容器内自动 `failureBlock`（`>= 8`）的既有门槛保持不变。
   - 编辑器、mock 与导入导出在 `foreach` 或 `while` 内开启 `interactive: true`（无论是否启用 `failureBlock`）时一律序列化为 `schemaVersion: 9`（关闭相关能力后按既有最低能力版本规则回退），确保新版保存的图在旧版 `v8` 客户端上按版本门禁显式拒绝，不静默退化。
   - **解析期门禁**：
     - `foreach` + `interactive: true`（无论是否启用 `failureBlock`）：**一律要求 `schemaVersion >= 9`**（缺省版本或 `3..=8` 一律拒绝，实现按缺省视作 `< 9` 处理）。旧版图校验本就禁止 `foreach` 内出现 `interactive: true`，不存在合法的历史（缺省或 `3..=8`）图；统一要求 `>= 9` 使新能力具备单调版本标识，确保 Desktop、mock、transfer 与外部消费方一致 fail-closed。
     - `while` + `interactive: true` + `failureBlock`：**要求 `schemaVersion >= 9`**（缺省或 `3..=8` 拒绝）且显式 `completionSignal: "agent"`。
     - `while` + `interactive: true`（无 `failureBlock`）：**历史图（缺省或 `schemaVersion: 3..=8`）在解析期继续兼容**，升级后直接运行在本 ADR 的完整执行位置守卫与跨重启恢复契约下（避免破坏升级前已保存的合法 `while` 交互图），编辑保存时自动升至 `9`。

3. **持久化能力与旧端降级**
   - 现有 `sessions.host_capabilities` 已支持 `{workflow_completion, workflow_handoff, workflow_task_verdict}` 全部 8 个子集（规范编码无空格、逗号分隔、空集 `'none'`），**本决策无需新增数据库 schema 迁移或新增宿主能力枚举值**。
   - 降级与旧客户端边界：
     - 旧版 Desktop（最高支持 `v8`）拒绝所有 `schemaVersion: 9` 图，不允许剥离字段执行；
     - `foreach` 含 `interactive: true` 在旧版无论版本（含缺省）均被图校验拒绝；
     - 旧版 Desktop 打开磁盘上已停靠的新版 `v9` 运行时，启动清理因冻结图无法解析且存在 `Pending`/`Running` 行而走 `InvalidPending`/`FailRun` 失败关闭路径，保全候选与文件证据；
     - 历史 `while`（缺省或 `3..=8`）交互式节点在旧版启动清理中不被 `loops_only_waiting` 识别为稳定等待，仍按 `interrupted_by_restart` 失败关闭。
   - 不迁移历史运行记录，不追溯修改升级前已冻结的图。

### D2：共享活动执行位置准入与一份会话身份

1. **抽取共享执行位置守卫**
   - 将现有仅面向自动 `BlockedTaskVerdict` 的执行位置校验拆分为两层：
     - **共享层 `active_execution_position`**：在 `effective_graph`（优先读取该尝试已生效的局部调试修订图，否则读取冻结图）与当前持久事实之上，验证：
       1. `workflow_runs` 为 `Running`、工作流未删除（只读归档拒绝写入）；
       2. 根级：处于 root scope、`iteration IS NULL`、无容器 owner；
       3. `foreach`：处于 root scope、`parent_loop_node_run_id IS NULL`、节点为合法区域成员、`iteration IS NOT NULL` 且等于该区域尚未入账的当前 `MAX(iteration)`、存在匹配该尝试调试代次（`container_attempt`）的 `Running` owner；**推进类动作（建立/保留停靠、继续发送、完成确认与 `force`）还要求同项无有效未处理 `Failed` 成员**（已在途 `Running` 兄弟仍按既有规则自然排空结算）；**「停止当前回合」不要求同项无未处理 `Failed`**，在 per-run gate 内按 `Session` 找到当前节点行，复核运行未结束、活动位置、调试栅栏以及请求携带的目标尝试 `nodeRunId`（见 D2.2）；停止后的回合结束仍按 D3.1 失效补偿结算为 `Cancelled` 并保全证据，避免注定丢弃的在途交互 Agent 继续写入共享工作树；
       4. `while`：存在 `parent_loop_node_run_id`、`iteration IS NULL`、节点属于对应 Loop body、`scope.status == Running`、`state.exit` 为空、根作用域下对应父 Loop 行处于 `Running`。
     - **语义层**：
       - 自动任务阻塞准入（沿用既有语义）：`!interactive && failure_block_criteria.is_some()` + `BlockedTaskVerdict` + `BlockedTaskOutcome` + `active_execution_position`；
       - 交互等待准入（本决策新增）：`interactive` + `active_execution_position`（以及恢复和执行期动作所需的 `session_id IS NOT NULL` 归属校验）。
   - 若冻结图不可读（例如局部失败传播判定无法解析 `foreach` 冻结图），必须失败关闭至整图失败（沿用已合入主线的保守回退语义），不得返回错误后让节点或容器滞留 `Running`/`Pending`。

2. **一份会话、一套操作入口**
   - 首次进入区域节点时按实际生效图与所属作用域变量池创建独立 `node_run_id` 与绑定 `Session`；`foreach` 位置由 owner 尝试、root scope、项账本与 `iteration` 确定；`while` 由 owner 尝试与活动 `scope_id` 确定（`roundIndex` 仅用于展示）。同 `nodeId` 的其他项、轮、修订、尝试及调试撤回行均不得复用当前可写会话。
   - 沿用既有 `runId` / `nodeRunId` / `Session` 操作接口（继续发送、停止当前回合、完成确认、自动接受、`force`），不新增容器专用会话协议或宿主端点；客户端不负责推导或指定 `scope_id` / `iteration`。
   - **全部交互式写入口**（`prepare_completion`、`revalidate_completion`、completion claim、继续发送、`park_node_run`）均须在既有 per-run gate / SQLite 事务内复核共享位置准入、调试栅栏与尝试身份。
   - **停止请求的目标尝试与回合绑定**：停止接口（`CancelSessionPromptRequest`）携带可选的 `nodeRunId` 与 `turnId`，将停止绑定到目标尝试与当前物理回合，避免旧回合或旧尝试的迟到停止请求误中同一会话的新回合或新尝试：
     - 后端准入在 per-run gate 内按 `Session` 找到当前节点行，复核活动位置与调试栅栏；请求携带 `nodeRunId` 时必须与当前节点行一致，针对非工作流会话携带 `nodeRunId` 或跨尝试不匹配时直接拒绝；
     - 运行时为每个物理回合生成唯一 `turnId`，通过 `PromptSessionEvent::TurnStarted` / `LoadSessionEvent::TurnStarted` 通知 prompt 拥有者与加载跟流方；停止请求携带的 `turnId` 与当前活动回合不匹配时，在流式主循环、看门狗取消宽限及重发等待阶段均静默忽略；
     - 兼容边界：请求不带 `turnId` 时停止当前活动回合；不带 `nodeRunId` 时仅按 `Session` 与活动位置准入，不核对目标尝试（普通非工作流会话继续支持仅传 `Session`）；看门狗自动重发属于同一回合，沿用同一个 `turnId`，不因重发生成新回合标识。
   - 交互续修在**同一 `nodeRunId` 与同一 `Session`** 上发起新物理发送，不创建替换节点行（区别于自动节点的原语重试）；局部调试或重新派发创建新节点行时取得独立 `Session` 与尝试上下文。终态、被撤回或已失效位置的历史会话保持只读。

### D3：共享停靠、同源完成门禁与容器结算

1. **停靠与失效位置补偿**
   - `park_node_run` 的原子写状态与快照边界扩展到所有交互式节点（含普通交互与启用 `failureBlock` 的交互节点），不再仅限自动 `BlockedTaskVerdict`：
     - 正常回合产生等待、待确认或判定 blocker 时，节点原子从 `Running` 迁至 `Pending` 并写入完整 `completion` 快照（含 `taskVerdict` 与 `handoff` 观测）；容器、依赖边、账本与下游变量值保持未结算。
     - 若停靠提交时发现运行已 `Failed`、`foreach` 当前项已出现未处理 `Failed` 兄弟、`while` 活动轮已非 `Running`/已记录 `exit`、或尝试已被取消/调试撤回，**不得留下孤立 `Pending`**：在同事务内将该行结算为 `Cancelled`，保全已捕获的 `file_changes` 与观测快照，但不授予继续/完成资格、不写变量池、不制造虚假 `BlockedTaskVerdict` 失败原因。
     - 若行在晚到回合结束时已处于 `Cancelled` 或其他终态，不得复活为 `Pending`；仅撤销残留令牌并按既有允许范围保全证据。

2. **同源完成门禁、判定、文件绑定与 `force`**
   - 复用 `/mcp/{token}`（`ora_complete_workflow_step`）、`/mcp/verdict/{token}`（`ora_report_task_verdict`）、`/mcp/handoff/{token}`（`ora_submit_node_handoff`）三个独立端点；每次物理发送签发绑定 `(nodeRunId, attemptId)` 的独立 per-attempt token，互不通用；重发/续修先撤销旧 token 再签发新 token；park 原子封存本回合 `turnKey`、`outputDigest`、`declaredFiles` 完整内容摘要并撤销全部内存 token。
   - 启用 `failureBlock` 时，仅正常 `EndTurn`、非 provisional、无 `TurnUnknown` 且携带匹配 `turnKey` 的显式完成信号时消费本回合判定；无信号或异常回合不消费判定，也不生成 `task_verdict_missing`（继续按 `agent_signal_pending` 或回合异常 blocker 停靠并清空上一回合判定摘要）。
   - `task_verdict_failed`、`task_verdict_missing`、`task_verdict_expired`（`outputDigest` 或 `completion.files` 观察不一致/不可读/不完整时 fail-closed）阻断普通完成与自动接受。`confirmInitialTurn` 与信号确认仅消除各自 blocker，不消除任何判定 blocker。
   - `autoAcceptAgentCompletion` 走同一完成认领与 `active_execution_position` 复核。若完成门禁拒绝，且该行仍处于同一次 `Pending` 停靠且 `active_execution_position` 仍有效，则保持等待并发布一次 `AttentionRequired` 提醒（沿用既有 `publish_deferred_attention` 复核）；若该停靠已被取消、替换或位置已失效，则沿用已提交状态，不发布该提醒。
   - 显式 `force` 需要二次确认，审计完整记录实际覆盖的 blockers、信号归属与首轮组合；**交互 `force` 沿用外层交互契约，允许 `structured_invalid` 时保留 raw output、不写 `structured_output` 并合法推进 scoped 下游**（自动节点 `force` 仍要求候选满足输出契约）。
   - 迟到/非法/旧 token 的宿主工具调用返回 `stale_attempt` / `not_awaiting`，不能覆盖新回合判定或复活已停止作用域；不支持 HTTP MCP 的 Agent 保持既有无信号等待语义。

3. **容器结算、同项失败与 `while` `loopExit` 竞争**
   - `foreach`：
     - 保持串行迭代、已完成项前缀、同项前驱与原 `item`/`index`；`Pending` 交互等待不写入失败账本、不被 `errorStrategy: continue` 吸收为失败项、不提前向后继或收集器提交输出。
     - 当当前项内任意兄弟发生未处理 `Failed` 时，同事务撤销该项内**全部** `Pending` 交互节点（无论是否启用 `failureBlock`）并置为 `Cancelled`、保全 `file_changes` 与只读会话历史；事务提交后撤销受影响尝试的完成信号、判定与 `handoff` 内存 token（迟到调用以已提交的持久行状态为准）；已在途 `Running` 兄弟自然排空（期间仍允许用户按 D2.1 停止该在途回合）后按 `fail`/`continue` 一次记账。
     - 交互节点合法完成或 `force` 后，输出先封存至所属位置，随后由普通 `foreach` advance 推进同项后继，全项必要节点结算后才记账、收集输出并进入下一项。
   - `while`：
     - 交互等待保持活动 round scope 变量池不变；只有本轮必要节点合法完成后才计算同时 `feedback`、`until`、上限（`fail`/`succeed`）与 `outputs`，禁止重复创建下一轮或旧轮值污染新轮。
     - `loopExit` 提交时，在同一事务内持久化退出意图、冻结退出输出、取消同轮内全部 `status IN (0, 1)`（含 `Pending` 交互等待与 `Running` 兄弟）并保全候选文件证据。退出意图事务一经提交，这些尝试的完成信号、判定与 `handoff` token 即失去提交资格（内存 token 在事务提交后撤销，迟到调用以已提交的持久行状态为准）；随后按既有异步清理流程停稳在途会话与回合驱动，收到清理成功回执后才发布冻结的退出输出，清理失败则失败关闭、重启继续重放未完成清理。独立可达的 `loopExit` 与致命兄弟失败优先收口。
   - 并发与幂等：
     - 同一项/轮中已同时派发的多个独立交互兄弟可分别以各自 `nodeRunId` 等待与完成；外层独立就绪分支继续执行。容器内沿用既有调度波次边界：`foreach` 存在在途 `Running`/`Pending` 成员时保持现行 `plan_advance` 等待下一次 advance（不新派发同项其他就绪节点，已在途兄弟自然排空）；`while` 同轮可继续派发无依赖的独立就绪节点与可达 `loopExit`。
     - 完成认领、继续发送、取消、早退、调试停稳、重复点击均经既有 per-run gate / 事务按已提交事实裁决，最多一方成功；另一方按陈旧尝试拒绝，账本与轮次切换恰好一次。

### D4：跨进程重启恢复、不可恢复处理与调试/接管

1. **稳定等待判定（boot sweep 与 reconcile 共用同一事实来源）**
   - 根级既有交互式 `Pending` 行保留升级前无快照节点的 `prepare` 一次性物化兼容。
   - **容器内**交互式 `Pending` 行仅在同时满足以下条件时视为稳定等待并跨重启保留：
     1. 尝试对应的有效图可解析且声明 `interactive: true`；
     2. `active_execution_position` 成立（运行中、`foreach` 当前未入账项且无未处理 `Failed` 兄弟，或 `while` 活动 `Running` 轮且 `exit` 为空、父 Loop 为 `Running`）；
     3. `session_id IS NOT NULL`，且对应 `sessions` 记录存在、未删除并归属当前工作流节点（若需 `failureBlock`/`handoff`，能力列仍匹配）；
     4. `payload.completion` 快照存在且结构可解析。
   - `loops_only_waiting` 扩展为：活动 `while` 轮中只要存在上述稳定等待（自动 `BlockedTaskVerdict`、合法容器交互等待、或已调度脚本重试定时器），且**不存在**任何其他实际执行中的 `Running` 兄弟，即保留该 Loop owner 与活动轮次。
   - 内存中的完成信号、判定与 `handoff` token 均不跨进程恢复；重启后保留原项/轮身份、已结算前驱、会话历史、已封存快照及 `declaredFiles` 绑定。用户读取历史与再次发送时开启新物理回合、重新签发 token。
   - 单纯稳定等待不阻塞 `reconcile` 按普通调度波恢复外层独立就绪分支或 `while` 同轮中的独立就绪节点；`foreach` 同项沿用现行波次边界，存在稳定等待时不新派发同项其他就绪节点，待停靠离开后由下一次 `advance` 推进；已提交 `loopExit` 经既有清理恢复继续收口。

2. **普通中断与不可恢复收口**
   - `foreach` 同项内普通 `Running` 兄弟中断：按 `foreach` ADR D2 吸收为该项失败，随即触发同项失败清理（取消该项 `Pending` 交互节点并保全证据，按 `fail`/`continue` 结算）。
   - `while` 同轮内普通 `Running` 兄弟中断：按 `while` ADR D6 失败关闭整次运行，不得留下无主 `Pending` 交互行。
   - 容器交互等待若因 `sessions` 缺失/删除、`completion` 快照损坏/缺失、图不可解析或位置失效而无法恢复，boot sweep 与 reconcile 均**失败关闭**（记录可定位的节点/项/轮与失败原因，不静默新建会话，也不允许从旧快照确认新上下文），并沿用既有失败恢复或局部调试入口处置。

3. **局部调试、版本接管与回滚**
   - 复用既有共同派发范围、停稳栅栏、共享工作树独占准入与字节保真回滚。
   - 被局部调试撤回或快照切换淘汰的尝试失去继续、停止与完成资格，其既有证据与会话只读保全；新调试尝试建立独立 `Session`，恢复不会重开已结算项或已提交轮次。

### D5：运行投影、多待处理 UX 与通知定位

- 沿用运行页节点卡片、对话窗与完成动作，不引入容器专用会话页面或批量确认事务。
- `foreach` 保持串行迭代；区域导航与成员详情面包屑展示所选项/总项数，顶层路径栏的容器按钮只展示成员数与总项数，轮次切换仅在已开始项间导航。后端在同一 SQLite 读事务快照内按当前活跃 `foreach` 容器尝试实际生效的修订图解析 `iteratorSelector`（无修订时使用冻结快照），并通过运行详情的 `iterationTotalItems` 按容器投影从根变量池解析到的数组长度。前端优先使用该容器的有效投影值；仅当旧宿主省略整个 `iterationTotalItems` 字段时回退冻结快照的 `iteratorSelector` 解析，新宿主返回该字段但该容器缺少有效值时不回退旧数组，沿用已开始项数（不设置 `totalItems`）。展示总数取可用数组长度与已开始项数的较大值，无可用数组长度时展示已开始项数。局部调试「从此位置编辑并续跑」换到长度不同的数组后，路径栏、区域导航与成员详情面包屑均使用修订图投影的长度计算展示总数。
- 运行页清晰展示 `while` 活动轮/上限、等待成员的 Agent 名称、精确 `nodeRunId` 与等待原因/blocker 摘要。同一项/轮有多个交互兄弟同时等待时，提供各自独立的定位与介入入口。
- 判定失败、缺失或过期时，主操作为「继续当前步骤」；显式 `force` 始终使用二次确认与完整审计；历史项/轮与被替换尝试只读可查。
- `AttentionRequired` 按 `nodeRunId` 与回合通知规则去重，仅在有效等待提交后发布。通知携带 `runId`、`nodeId`、`nodeRunId`，打开时重新核对原尝试位置与有效性；过期或失效点击回退至该尝试的只读历史或运行概览，绝不凭 `nodeId` 跳转到新项/新轮/新尝试。通知正文遵守既有隐私契约，不携带候选原文。
- 编辑器、codec/transfer、mock 与中英文产品文档同步更新。

## 不变量

1. 一个可写 `Session` 归属在任意时刻最多对应一个当前有效节点尝试；旧项、旧轮、失效修订或调试撤回行无法写入其后继或变量池。
2. 合法交互等待不产生业务输出，也不生成 `foreach` 失败账本；容器仅在必要节点合法结算后推进一次。
3. 完成信号、首轮确认、文件绑定与过期复核、自动接受、判定三态及 `force` 在根级与区域内使用同一完成门禁；每次物理发送的 token 彼此独立。
4. 取消、`foreach` 同项未处理失败、`while` 同轮致命失败与 `loopExit` 在事务提交时即终止受影响位置的交互等待资格，并在提交后撤销完成信号、判定与 `handoff` 内存 token（迟到调用以已提交的持久行状态为准）；迟到回报只按原尝试允许范围保全证据。`foreach` 失败项中仍允许停止在途交互回合，停止后按失效补偿收口为 `Cancelled`。
5. 跨进程重启仅保留能证明位置、会话归属与快照完整性的稳定等待；普通 `Running` 中断与不可恢复等待一律按既有契约失败关闭。
6. 客户端位置展示不赋予客户端创建或改写执行位置的权力；所有操作由服务端从持久事实重算准入。

## 替代方案与代价

| 方案 | 用户体验 | 状态一致性与测试成本 | 取舍 |
| --- | --- | --- | --- |
| 复用交互生命周期，抽取共享位置守卫，容器各自结算 | 延续现有对话与完成体验，清晰呈现项/轮位置 | 共用门禁与判定测试，仅增量覆盖位置、竞态与重启矩阵 | 推荐 |
| 每次补充提示都替换节点行（自动重试） | 丢失多轮连续上下文，不利于人工审阅 | 需迁移会话、轨迹与回滚链，增加重启重复处理风险 | 放弃 |
| 为 `foreach`/`while` 各自建立专用会话与完成协议 | 可针对单类容器微调 | 三套门禁、token、取消与恢复逻辑易漂移，验证矩阵倍增 | 放弃 |
| 交互等待时暂停整张工作流 | 模型简单，但无关分支无故停滞 | 破坏既有 DAG 并发与已完成前缀保留承诺 | 放弃 |
| 同期引入并行 `foreach` 或批量确认 | 多项人工审阅吞吐更高 | 涉及多活项调度与批量原子确认事务，需独立 UX 与账本决策 | 后置 |
| 解析期拒绝历史 `while`（缺省或 `3..=8`）交互图 | 版本规则字面更短 | 破坏升级前本可解析的 `while` 交互草稿/冻结图，却不增加新版或旧版安全性 | 放弃 |
| 允许 `foreach`（缺省或 `3..=8`）无 `failureBlock` 交互图 | 无实际历史兼容收益 | 削弱新能力单调版本门禁，增加 mock/transfer/外部消费方分叉风险 | 放弃 |

## 验收义务与证据状态

本 ADR 已转为 `implemented`，核心验证义务与直接证据（含剩余缺口）维护在 [循环内交互式 Agent 核心用例](../../../../test-cases/desktop/core/workflow/scoped-interactive-agent-completion.md)（并同步更新 [目录索引](../../../../test-cases/desktop/core/workflow/README.md)）。核心验证义务围绕以下 10 类风险展开：

| 风险维度 | 必测义务摘要 |
| --- | --- |
| 配置与版本兼容 | `foreach`/`while` 启用 `interactive`（含 `end_turn`/`agent` 与 `failureBlock` 组合）、`autoAcceptAgentCompletion` 编辑器归一化（仅 `interactive && agent` 写入）与历史图解析兼容（保留布尔校验及字段出现时 `schemaVersion >= 4` 门槛，兼容 `4..=8` 非交互/`end_turn` 历史图）、`v9` 版本门禁、`foreach` 缺省/`3..=8` 拒绝、历史 `while`（缺省或 `3..=8`）兼容、旧端 `v8` 拒绝与降级启动失败关闭、codec/transfer/mock 一致性、无新增 DB 迁移 |
| `foreach` 位置与事务 | 连续多项真实会话隔离、已完成前缀与 `item`/`index` 保留、等待不触发 `fail`/`continue`、不提前写入下游/账本、完成后按原作用域推进且仅记账一次 |
| `while` 位置与事务 | 活动轮 `Session` 与 `scope_id` 绑定、`feedback`/`until`/上限/`outputs` 仅在本轮合法完成后计算、下一轮独立、旧 `roundIndex` 或旧 `scope_id` 操作拒绝 |
| 完成门禁与判定 | 两类容器各自覆盖通过、失败、缺失、无信号、异常回合、声明文件修改/不可读过期、首轮与信号确认不可消除判定 blocker、自动接受被拒保留等待并提醒一次 |
| 会话续修与 token | 同一 `nodeRunId` 同一 `Session` 补充提示开启新物理回合、重新判定与新旧 token 隔离、非法/迟到回报返回 `stale_attempt` 不覆盖新判定、携带不匹配 `nodeRunId` 的停止请求被拒绝、携带不匹配 `turnId` 的停止请求在目标尝试准入后被忽略且不影响当前回合、可选 `handoff` 隔离封存 |
| `force` 审计 | 显式二次确认、完整记录覆盖项与信号/首轮组合、交互 `force` 在 `structured_invalid` 下保留 raw output 并合法推进 scoped 下游 |
| 并发与竞态 | 完成与继续/停止/取消/调试/重复点击竞争；独立外层分支继续执行；`foreach` 同项未处理失败允许停止在途交互回合、自动取消 `Pending` 交互行并保全证据；`while` 同轮致命失败及 `loopExit` 取消受影响行、提交后撤销三类 token、经清理回执后发布输出或失败关闭；冻结图不可读时保守整图失败 |
| 重启恢复 | 两容器稳定停靠保留位置、`Session`、回合、快照与绑定；重启后继续派发外层独立就绪分支与 `while` 同轮独立就绪节点且 `foreach` 保持现行波次边界；普通 `Running` 兄弟中断、缺失/损坏 `Session` 或快照、定时脚本等待、已提交 `loopExit` 清理恢复分别正确收口 |
| 投影与通知 | 项/输入总项数（后端在同一读事务快照内按当前容器尝试生效修订图解析 `iteratorSelector`，无修订时使用冻结快照，并通过 `iterationTotalItems` 按容器投影；前端优先使用该容器有效投影值，仅旧宿主省略整个字段时回退冻结快照解析，新宿主缺该容器条目时不回退旧数组、沿用已开始项数；展示总数取可用数组长度与已开始项数的较大值，无可用数组长度时展示已开始项数；顶层路径栏按钮展示成员数与总项数，区域导航与成员详情面包屑展示当前项与总项数，调试换源续跑后同步展示修订总数）/轮/上限/Agent/精确 `nodeRunId`/blocker 可辨认；多兄弟独立入口；`AttentionRequired` 去重、隐私与过期点击回退只读历史或概览；历史会话只读 |
| 调试与回滚 | 被撤回/接管行拒绝继续或完成；按生效修订图与共享工作树准入；前任证据保全、调试新建 `Session`、恢复不重开已结算项 |
