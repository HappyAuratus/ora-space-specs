---
status: implemented
---

# 普通聊天采用独立会话分支，编辑历史提问保留原对话，首期统一文本重建

普通聊天会话支持「编辑已发送用户消息并重新生成」与「从历史完整轮次后创建分支」两个入口。两个入口都不原地截断原会话，而是从**当前打开的会话**创建一个继承前缀快照的独立 `Ora Session`（会话分支）；原会话历史不可变且仍可继续追加新轮次，子会话独立可读、删除父会话不级联。首期采用方案 A，**所有 Agent（包括将来可能声明原生分叉能力的 Agent）统一按可见历史文本重建上下文**（`fork_mode = transcript_rebuild`），不启用 Agent 原生 `session/fork`，不回滚或隔离工作区文件，也不新增会话内容搜索功能。

本决策处于 `implemented`：M1–M3 主链路已在 desktop#1142 落地，会话分支创建中途崩溃后的启动清理由 desktop#1149 补齐。核心验证义务与代表性证据见 [M1 谱系与快照](../../../../../test-cases/desktop/core/agent/session/session-branch-lineage-and-snapshot.md)、[M2 运行与恢复](../../../../../test-cases/desktop/core/agent/session/session-branch-runtime-and-recovery.md)、[M3 编辑与导航](../../../../../test-cases/desktop/core/agent/session/session-branch-edit-and-navigation.md)；实现边界与已知差异见下文对应决策点及「风险与未解决的问题」。

- **涉及**：`ora-history`（快照复制、剥离规则、`HandoffReason::Branch` 转写与预算收敛）、`ora-agent-runtime`（创建与首轮分离、`PromptAccepted` 信号、分支待交付判定与重启/换绑恢复、运行态互斥）、`ora-db`（`sessions` 谱系列与来源区间表迁移）、`ora-backend`（会话创建/校验/标题锁定/配置继承、异步工作区检查）、`ora-contracts`（`LoadSessionEvent`/`PromptSessionEvent` 的锚点 `seq` 与 `PromptAccepted`、分支元 DTO）、`@ora/chat` 与 `app-shell`（编辑入口、兄弟版本切换、分界条、按会话隔离状态）。
- **兼容边界**：`HistoryRecord` 保持既有 7 个变体、`SCHEMA_VERSION` 保持 `2`，不新增历史记录变体，不改写既有 JSONL；SQLite `sessions` 表通过新增迁移追加可空列与索引，旧普通会话按根会话兼容读取；工作流节点会话、定时运行会话与只读原生会话浏览器不参与会话分支。
- **不涉及**：Agent 原生 `session/fork`（`native_fork`）、文件/工作区回滚或 Git 分支/worktree 隔离、新增会话内容搜索功能。

## 继承与修改

| 前序决策 | 处理 | 当前规则 |
| --- | --- | --- |
| [会话身份、绑定历史与统一诊断](0-session-identity-bindings-and-diagnostics.md) D1–D3 | 继承，扩展 | `Ora Session` 仍是稳定身份，Agent 绑定可变；会话分支创建新的 `Ora Session`，其快照写子会话自身 `Meta` 并剥离父绑定与切换记录，绑定投影只采用子会话自身的绑定记录；完整且通过投影校验的快照返回 `Readable`，含既有或尾补 `Gap` 的快照返回 `Incomplete`（仍可回放与续写，但按原生会话浏览器决策 D5，任一会话归属不完整时所有原生会话恢复命令均失败关闭） |
| [会话选项的唯一来源](20261125-session-options-single-source.md) D1、D3 | 继承，不变 | 模型、mode 等选项只由会话 actor 持有、不落盘；分支只继承 `sessions` 行中的 `agent_cli` 与 `mcp_selection`，模型/mode 仅在来源会话运行且选项有效时尝试继承，否则回退默认并提示 |
| [同 Agent 重建绑定历史记录](20261211-record-rebuilt-binding-in-history.md) D1–D3 | 继承，扩展 | 沿用 `HandoffDelivered` 与 `settles_handoff` 结算语义及 `SCHEMA_VERSION = 2`；新增 `HandoffReason::Branch` 分支转写前言，并把分支待交付判定从仅看 `AgentSwitched` 扩展到会话行分支来源 + 非空前缀（按来源区间判定）+ 无子会话自身生效的 `HandoffDelivered`（每次携带分支转写的轮次若无输出且 `TurnEnded` 带 `failure` 视为未生效；空前缀分支不因分支交付而写 `HandoffDelivered`，后续重建/切换仍按既有规则写入） |
| [长历史流式绑定投影](20261211-streaming-binding-history-projection.md) D1–D4 | 继承，不变 | 流式白名单（`Meta`/`AgentSwitched`/`Gap`）与读取资源上限继续生效；分支快照剔除 `AgentSwitched` 与 `HandoffDelivered`，坏行在前缀末尾补 `Gap`。快照中的既有或补写 `Gap` 仍使绑定投影返回 `Incomplete`；完整且通过投影校验的快照返回 `Readable` |
| [工作流显式选择 MCP](mcp/20260912-workflow-explicit-selection.md) D1、D2、D4 | 继承，不变 | `SessionMcpSelection` 区分 `Automatic` 与 `Explicit`；分支原样继承来源会话的 `mcp_selection`——`Automatic` 按普通聊天规则自动发现，`Explicit` 沿用现有失败关闭规则（缺少或不可用的显式成员即失败，不悄悄剔除缩小、不回退 `Automatic`、不扩大权限） |
| [只读原生会话浏览器根决策](../native-session/0-read-only-native-session-browser.md) D5 | 继承，不变 | 原生会话归属只读消费当前绑定与历史段；子分支建立新的 provider 会话且不复用父 `agent_session_id`，不改变原有归属判定与失败关闭优先顺序 |
| [共享 Agent Runtime 根决策](../../../../node/agent-runtime/0-shared-agent-runtime-crate-hosted-by-node.md) | 继承，扩展 | 沿用 JSONL 兼容边界与 runtime 所有权；为 `LoadSessionEvent`、`PromptSessionEvent` 补充两个稳定锚点（用户消息首条 `seq` 与 `TurnEnded` 的 `seq`）和 `PromptAccepted` 信号，新增分支创建与首轮交付生命周期 |

术语见[共享词汇表](../../../../../domain/glossary.md#agent-conversation)。

## 决策

### D1：首期范围、两个入口与 SQLite 谱系模型

1. **首期范围**：仅适用于普通聊天（Standalone `Ora Session`）。明确排除工作流节点会话（`WorkflowNode`）、定时运行会话（`ScheduledRun`）与只读原生会话浏览器（`Native Session`）。首期所有 Agent 均使用文本重建（方案 A），不探测也不优先尝试 `session/fork`。
2. **两个用户入口、谱系锚点与快照截取点分离**：
   - **谱系锚点 `fork_from_seq`**：表示该待编辑消息（或轮后分叉轮次）**最初产生的会话**中的位置，用于兄弟版本组归属与跨代定位，创建后不可变。
     - 编辑入口取该用户消息在**原产生会话**中首条记录的 `seq`（用户消息含多个内容块时取最小编号的第一块 `UserMessageChunk` 的 `seq`）；
     - 轮后分叉入口取该轮 `TurnEnded.seq + 1`（`TurnEnded` 在该轮全部记录之后分配 `seq`）。
   - **快照截取点 `cutoff_seq`**：表示在用户**当前打开的会话**历史文件中截取继承前缀的排他上界（取 `seq < cutoff_seq`）。快照复制与后端提交校验**一律使用 `cutoff_seq`**，而不是 `fork_from_seq`；来源区间只覆盖实际继承的记录，按 `prefix_end_seq` 截断（见 D1.4）。
     - 编辑第 `k` 轮：`cutoff_seq` 取当前打开会话文件中，被编辑用户消息首条记录（多块取最小块编号的第一块 `UserMessageChunk`）的 `seq`，从而排除第 `k` 轮全部记录。第 1 轮（`k = 1`）编辑时前缀为空（空前缀，见 D4/D5）。
     - 从历史轮次后创建分支（`fork_kind = 'after_turn'`）：保留前 `k` 轮（含第 `k` 轮）作为继承前缀，不自动发送 prompt。`cutoff_seq` 取当前打开会话文件中该轮 `TurnEnded.seq + 1`，必然包含本轮全部内容且不漏项。
   - **快照来源**：快照始终从**当前打开的会话**读取并复制，不从 `parent_session_id` 复制。当在当前打开的分支会话中再次编辑其首条替换消息（如 A→B→C）或继承前缀中的消息时，`cutoff_seq`（当前文件位置）与 `fork_from_seq`（原产生会话中的谱系锚点）可能因父快照剥离 `AgentSwitched` 或尾补 `Gap` 而不同；必须分开记录并各自校验，不能混用。
   - **子快照前缀结束位置 `prefix_end_seq`**：子会话历史中所有继承记录（含尾补 `Gap`）的最大 `seq`（由 `session_source_ranges` 最大 `end_seq - 1` 得出，没有区间时为 `0`），用于识别首条新消息，不假设 `first_new_seq == fork_from_seq` 或 `== cutoff_seq`。
   - 两个入口均保留原会话历史不可变、不截断；原会话与子分支均可继续追加新轮次。分支沿用当前工作区，不复制或回滚文件（见 D7）。
3. **持久化落在 SQLite `sessions` 表**：新增迁移按 main 最新迁移号顺延，向 `sessions` 表追加以下可空列（工作流与定时会话保持 `NULL`）：
   - `root_session_id TEXT NULL`：谱系根会话 id。新建与迁移的普通会话当前保持 `NULL`，由读取方按空值或自身 `id` 归一为自身根；子分支写入并复制根会话 `id`。
   - `parent_session_id TEXT NULL`：直接父/来源会话 id（即原产生该消息的会话；软外键，不设 `ON DELETE CASCADE`，删除父会话不级联删除子会话）。
   - `fork_from_seq INTEGER NULL`：**谱系锚点**（原产生会话中的位置），用于兄弟版本分组与跨代定位，创建后不可变。
   - `cutoff_seq INTEGER NULL`：**快照截取点**（当前打开会话文件中的排他上界 `seq < cutoff_seq`），用于快照复制、提交校验与审计回溯，创建后不可变。
   - `fork_mode TEXT NULL`：首期固定 `'transcript_rebuild'`，预留 `'native_fork'` 枚举，创建后不可变。
   - `fork_kind TEXT NULL`：`'edit'` 或 `'after_turn'`，明确区分**编辑替换消息**与**普通分支新增首条消息**；创建后不可变。
   - 新增索引：`idx_sessions_root(workspace_id, root_session_id, updated_at, id)` 支持侧边栏按根会话折叠查询；`idx_sessions_sibling(root_session_id, parent_session_id, fork_from_seq, fork_kind, created_at, id)` 支持兄弟版本组快速枚举。
4. **独立来源区间表 `session_source_ranges`**：保存每个子会话中保留的 `seq` 区间最初由哪个会话产生，字段为 `(child_session_id, start_seq, end_seq, source_session_id)`，`end_seq` 为排他上界，主索引 `(child_session_id, start_seq)`。创建子会话时，区间只覆盖实际继承的记录，即 `[1, prefix_end_seq + 1)`：先把**当前打开会话**的来源区间裁剪到该范围后复制到子会话，其余部分（含尾补 `Gap`）补记为 `source_session_id = 当前打开会话 id`。不得把上界写成 `cutoff_seq`：剥离记录后，子会话自己的首条新消息可能占用小于 `cutoff_seq` 的 `seq`，否则会被误记为来源会话产生。`prefix_end_seq` 由该表最大 `end_seq - 1` 得出，没有区间时为 `0`。来源会话被删除后，子会话仍通过该表定位每条消息最初归属，不依赖父文件存活；同时以该表判断继承前缀是否为空（该会话是否有区间记录），不按子会话当前历史判断。
5. **兄弟版本组、跨代归属与版本计数**：
   - 兄弟版本组键为 `(root_session_id, parent_session_id, fork_from_seq, fork_kind)`，其中 `fork_from_seq` 是谱系锚点。
   - 在 A 中编辑第 `k` 轮得到 B；在 B 中继续编辑**首条替换消息**得到 C（A → B → C）时：C 的谱系锚点 `fork_from_seq` 沿用最初产生该消息的 A 中的位置（`parent_session_id = A`），快照截取点 `cutoff_seq` 取 B 当前文件中该首条替换消息的 `seq`，快照从当前打开的 B 文件复制 `seq < cutoff_seq`。B、C 共享同一分组键，归为同一兄弟版本组。
   - 在分支的继承前缀中编辑第 `j` 轮消息得到 D 时：按 `session_source_ranges` 归属到最初产生第 `j` 轮消息的会话作为 `parent_session_id`，谱系锚点 `fork_from_seq` 取该消息在原产生会话中的首条记录 `seq`；快照截取点 `cutoff_seq` 取当前打开分支文件中该消息首条记录的 `seq`。即使原产生会话已被删除，仍可从当前分支的独立快照与来源区间确定锚点并创建新编辑分支，保留谱系定位。
   - 在分支的继承前缀中从第 `j` 轮后创建普通分支（`after_turn`）时：同样按 `session_source_ranges` 归属到最初产生该轮的会话作为 `parent_session_id`，谱系锚点 `fork_from_seq` 取该轮 `TurnEnded.seq + 1`，快照截取点 `cutoff_seq` 取当前打开分支文件中该轮 `TurnEnded.seq + 1`。
   - **版本计数**：当原会话 A 存在时，A 中原消息本身视为该组第 1 版（原消息存于原会话，不存分支列），共享分组键的兄弟分支 B、C 依次为第 2、3 版，切换器显示 `< 2 / 3 >`；原会话 A 被删除后，组内只按存活的兄弟分支重新从 1 编号显示（如 B、C 显示 `< 1 / 2 >`）并标明原来源已删除。
   - 同一谱系锚点上「第 `k−1` 轮后新消息（`after_turn`）」与「编辑第 `k` 轮替换消息（`edit`）」可能同值，由 `fork_kind` 严格区分，不混入同一版本组。

为什么：稳定锚点必须是后端持久化、跨重启不变的 `HistoryLine.seq`，前端 `ChatTurn.id` 只是临时视图 id；把谱系锚点与当前快照截取点分离，避免连续编辑在剥离 `AgentSwitched` 或尾补 `Gap` 后截错边界或校验失败；将谱系落到 `sessions` 表与独立来源区间表，既能按根会话高效折叠侧边栏、按版本组切换，又能在父会话删除后保留消息来源定位，且无须新增 `HistoryRecord` 变体或抬高 `SCHEMA_VERSION`。

### D2：本地快照独立可读，剥离父绑定并在前缀末尾补 Gap

1. **子会话自身 `Meta`**：子会话历史文件写在自己的 `session_id` 路径下，首条记录为 `seq: 0` 的 `Meta(SessionMeta)`，字段 `schemaVersion = 2`、`session_id = 子会话 id`、`workspace_id = 子会话 workspace_id`、`agentRef`/`agentSessionId` 为新分支初始绑定（由 `session/new` 返回后写入，见 D5.1）、`cwd` 为当前工作区目录。满足绑定诊断为 `Readable` 的身份校验前提（[长历史流式绑定投影](20261211-streaming-binding-history-projection.md) 与 `scan.rs` 要求 `seq: 0` 的 `Meta` 与本会话 id、workspace 一致）。源会话历史首行 `Meta` 须位于 `seq: 0` 且会话 id、workspace 与源会话一致，并兼容既有 schema 1 与当前 schema 2（子 `Meta` 统一写 `schemaVersion = 2`）；缺失、位置错误或不匹配时按 `SessionHistoryDegraded` 拒绝创建。**完整且不含 `Gap` 的快照绑定诊断投影为 `Readable`；若前缀含既有 `Gap` 或尾补 `Gap`，子文件仍可正常回放与续写，但绑定诊断按流式投影 D1 返回 `Incomplete`**（后果见「风险与未解决的问题」）。
2. **前缀复制内容**：读取**当前打开会话**历史中 `seq < cutoff_seq` 的**原始记录**并保留原 `seq` 与原 `at`：
   - 保留全部 `Update`（含工具输入输出、`AgentThoughtChunk`、`Plan`、内联图片等完整回放载荷）、`TurnEnded`、`PromptRetried` 与既有 `Gap`。
   - 排除源 `Meta`、全部 `AgentSwitched`（跨 Agent 与同 Agent 重建均不复制）以及全部 `HandoffDelivered`。子会话不得复用父 `agent_session_id`，也不得让父绑定/交付记录进入子会话诊断段或误判分支已交付。
3. **坏行与 `Gap` 位置**：
   - 源前缀中既有的 `Gap` 原样保留其原 `seq`。
   - 若源前缀历史存在无法解码的损坏行（`HistoryIntegrity::Damaged`），在复制完所有可解码前缀记录后，于前缀末尾追加一条 `HistoryRecord::Gap { reason }`，其 `seq = max_copied_seq + 1`（若前缀无复制记录且无 `Meta` 之外内容，则取 `1`）。**绝不占用或覆盖已有 `seq`**：读取端 `order_lines` 对同一 `seq` 只保留文件中最后写入的一条，若 `Gap` 复用已有 `seq` 会覆盖真实内容；放在 `max_copied_seq + 1` 既不与已有复制记录冲突，又位于所有继承记录之后、子会话新记录之前。
   - 由此，子会话首条新用户消息的 `seq`（写入器从 `max_seq + 1` 起分配）可能小于、等于或大于 `fork_from_seq` 与 `cutoff_seq`（尤其当前缀有坏行补 `Gap` 或源前缀含被剥离记录留下的空洞时）。识别首条新消息不得假设 `first_new_seq == fork_from_seq` 或 `== cutoff_seq`，应结合 `fork_kind` 与子历史中前缀结束位置 `prefix_end_seq`（所有继承记录含尾补 `Gap` 的最大 `seq`）之后的记录确定。
4. **拒绝条件**：源历史整体不可读、缺少有效 `Meta`、`cutoff_seq` 在当前打开会话中无法确定或不等于预期边界（被编辑消息首条记录 `seq`，或该轮 `TurnEnded.seq + 1`）、谱系锚点无法确定、或源会话不存在/非普通聊天，一律拒绝创建，不留下半成品文件或会话行。
5. **独立性**：子会话历史文件完全自包含，不动态引用父文件；读取、回放、转写和删除父会话均不依赖父文件存在。删除父会话仅将父行软删除并删除父 JSONL，不级联删除子会话及其快照；UI 按 D8 标记来源已删除。

为什么：直接拷贝剥离绑定/切换元数据的纯内容快照，避免多级分叉时链式跨文件读取与父删除断链问题；保留原始 `Update`（含工具输入输出与 thought）保证本地 UI 回放完整，而发给 Agent 的上下文另走 D4 转写过滤，两者职责分离。

### D3：稳定锚点契约（回放与实时）、版本校验与首条消息区分

1. **只承诺两个稳定锚点（用户消息首条 `seq` 与 `TurnEnded` 的 `seq`）**：
   - **历史加载（`LoadSessionEvent`）**：`LoadSessionEvent::TurnEnded` 新增可选 `seq: Option<u32>`：历史回放必带，取该 `TurnEnded` 记录的 `HistoryLine.seq`；跟随进行中的轮次时，只有 `TurnEnded` 已写入历史才带；`LoadSessionEvent::SessionUpdate` 新增可选 `seq: Option<u32>`（历史回放记录取 `HistoryLine.seq`，不写历史的会话元更新不附带）。
   - **实时路径（`PromptSessionEvent`）**：用户消息由前端本地先绘制，后端不为用户消息发送 `PromptSessionEvent::SessionUpdate`（Agent 回显的 `user_message_chunk` 会被前端跳过）。实时路径只通过专门字段提供两个锚点：
     - `PromptSessionEvent::PromptAccepted { turn_id, user_message_seq: Option<u32>, handoff_settled }` 在后端写入用户 prompt 成功时携带首条 `UserMessageChunk` 记录 `seq`（`user_message_seq`），确保「发完马上编辑/分叉」也能拿到稳定锚点；未记录 prompt 或写入失败时省略该字段；
     - `PromptSessionEvent::Completed` 携带可选 `turn_ended_seq: Option<u32>`，作为该轮 `TurnEnded` 的稳定 `seq`（实时路径的唯一来源）；历史写入失败、没有写成 `TurnEnded` 时不带。
     - `PromptSessionEvent::SessionUpdate` 如携带 `seq` 亦为可选字段：仅来自已落盘历史行的更新附带；会话选项、可用命令、用量等未写历史（`assembler.rs` 返回空）的更新没有 `seq`。
   - **没有拿到实时锚点时**：用户 prompt 在发送之前就已写入历史，发送失败也会写入 `TurnEnded`，所以未收到 `PromptAccepted` 不代表未落盘。凡是未收到 `PromptAccepted`、轮次以错误结束或事件未带 `seq` 的，前端在允许编辑该轮或对其轮后分叉前，须重新加载会话历史（走 `LoadSessionEvent`）取得该轮用户消息首条 `seq` 与 `TurnEnded.seq`；实现中重载后仅在稳定锚点无冲突且消息内容与相邻轮次边界一致、能唯一确认同一轮时才继续，找不到目标、重载失败或无法唯一确认时提示锚点不可用并拒绝编辑或分叉，不回退末轮或仅按数组位置猜测。用户取消也以 `Completed` 结束，带有 `turn_ended_seq` 时可直接使用。
   - `@ora/chat` 的 `ChatTurn` 增加 `userMessageSeq?: number`、`turnEndedSeq?: number` 及谱系展示字段（如 `parentSessionId`、`forkFromSeq`、`cutoffSeq`、`forkKind`、`sourceSessionId`），前端提交编辑或轮后分叉时使用稳定锚点，不再使用临时 `ChatTurn.id`。
2. **提交时后端校验**：创建分支请求在**当前打开会话**锁/actor 协调边界内再次核验：
   - 源会话存在、未删除且为普通聊天会话；
   - `cutoff_seq` 确实等于当前打开会话中第 `k` 轮用户消息首条 `UserMessageChunk` 记录的 `seq`（编辑），或第 `k` 轮 `TurnEnded.seq + 1`（轮后分叉，且该轮已存在 `TurnEnded`）；
   - 谱系锚点 `fork_from_seq` 与 `parent_session_id`：若操作对象是当前会话的首条替换消息或继承前缀中来自其他会话的记录，通过 `session_source_ranges` 核验/沿用其原产生会话与谱系锚点；不能拿 `fork_from_seq` 去比当前打开会话文件中的 `cutoff_seq`；
   - 源历史仍可确定该截取点且整体可读；校验失败即拒绝，不创建会话。
3. **首条消息区分**：`fork_kind = 'edit'` 表示子会话首条用户消息是对原第 `k` 轮提问的替换；`fork_kind = 'after_turn'` 表示子会话首条用户消息是第 `k` 轮回答之后的新增提问。两者在前端导航、分界条标注与版本组切换中分别呈现；识别子会话首条新消息时以子历史中位于前缀（含补的 `Gap`，即 `seq > prefix_end_seq`）之后的记录为准，不假设 `seq == fork_from_seq` 或 `seq == cutoff_seq`。

为什么：`LoadSessionEvent` 和 `PromptSessionEvent` 是两个独立实时/回放路径，只补其一会让「刚发完就编辑」失效；但两个 `SessionUpdate` 都承载不写历史的会话元更新，不能设必填 `seq`，也不能假设后端会为用户消息发 `SessionUpdate`；锚点提交时后端复核避免陈旧前端视图或并发写入导致错位截取。

### D4：本地快照与发给 Agent 的转写分离，分支转写与附件规则

1. **转写与快照分离**：快照（D2）保留原始 `Update`（含工具输入输出、thought、plan）供本地 UI 完整回放与诊断；发给 Agent 的转写仅用于子分支携带分支转写的轮次前缀块。
2. **转写内容与前言**：扩展 `ora-history` 的 `render_handoff`，增加 `HandoffReason::Branch`：
   - 前言明确说明它是会话分支的历史资料（`<ora_session_handoff>` 包裹），只包含允许的可见内容，并明确提示：**当前工作区可能已包含分叉点之后原会话轮次产生的改动，请以磁盘实际文件现状为准**；后续 Agent 操作仍可能修改文件。
   - 仅转写允许可见文本（用户消息文本、助手回复文本）、工具调用的名称与结果状态（沿用 `describe_status` 与 `TurnEnded` 的取消/拒绝/截断说明）、非文本附件占位符（`[image]`、`[audio]`、`[resource link: uri]`、`[embedded resource]` 等）。
   - **不转写**工具原始输入输出、`AgentThoughtChunk`（thought）、`Plan`、权限请求、配置选项、可用命令、隐藏系统上下文或注入的 Skill 清单原文。历史中 `Gap` 在转写中明确标注此处缺失内容，不伪装连续。
   - 空前缀编辑（如编辑第 1 轮，或来源区间表明无继承前缀）**不注入** `<ora_session_handoff>` 块，直接作为干净新会话发送。
3. **编辑对象附件处理**：
   - 被编辑用户消息原有内联图片（历史中 base64 `image` 块）默认带回编辑器，用户可增删；不再复用父会话的附件授权。
   - 若原图或附件因历史缺失、格式损坏或文件不可读而无法还原，编辑器给出明确提示并以占位说明降级，不静默丢失也不伪造原图。
   - 其他引用型附件（`resource link` / 本地文件）在失效时同样提示并降级为占位说明。

为什么：可见文本重建无法恢复隐藏系统上下文、工具状态、缓存或外部副作用；将快照与转写分离既保证 UI 历史完整，又避免把私密工具载荷/thought/权限泄露给新 Agent 或撑爆上下文；明确提示工作区可能已前进，缓解「不回滚文件导致时间线错觉」的高危风险。

### D5：创建与首轮分离、请求接受信号与重启/换绑恢复语义

1. **创建与首轮分离与创建顺序**：
   - **创建阶段**按顺序包含：① 校验源会话、运行态互斥与锚点（`cutoff_seq` / `fork_from_seq`）；② 调用 `session/new` 建立新 provider 会话并获得新 `agent_session_id`；③ 按 `cutoff_seq` 从当前打开会话流式复制前缀并写入子会话快照（首条 `seq: 0` `Meta` 写入该 `agent_session_id`，后接剥离后的前缀记录及可能的尾补 `Gap`）；④ 写入 `session_source_ranges`（只覆盖实际继承的记录，见 D1.4）；⑤ 写入 SQLite 子会话行（含谱系列与锁定标题）。`Meta` 中的 `agentSessionId` 必须等 `session/new` 返回后才能写入，故排在 `session/new` 之后。
   - 创建阶段**不发送 prompt**；失败、超时或取消时按 D7 原子清理，不留失败草稿。
   - **单独分叉（`after_turn`）**：创建完成即保留并切换视图，不发送 prompt。
   - **转写交付**：两个入口均在子分支**每一次携带分支转写的轮次**发送时交付分支转写（空前缀除外）。
2. **请求接受信号（`PromptAccepted`）**：
   - 现有 `PromptSessionEvent::TurnStarted` 在 prompt 记录与发送之前发出，**不得**作为请求接受点。
   - 新增 `PromptSessionEvent::PromptAccepted { turn_id, user_message_seq, handoff_settled }`，仅在 `send_prompt_request` 成功（ACP `session/prompt` 请求帧已交给传输层，与 `actor_prompt.rs` 现有可观察交付点一致）时发出。未收到 `PromptAccepted` 前，前端视为仍在提交中。
3. **分支待交付判定覆盖所有入口**：
   - 对非空前缀分支（以 `session_source_ranges` 判断继承前缀非空，不按子会话当前历史判断），判定条件为：会话行有分支来源（`parent_session_id` 非空）且继承前缀非空，且子会话自身历史中尚未有生效的 `HandoffDelivered`。
   - **每一次携带分支转写的轮次**都适用交付判定，不只首轮：若某次轮次接受后写入的 `HandoffDelivered` 之后，该轮以 `TurnEnded` 带 `failure` 且无输出（`saw_output == false`）结束，则该次 `HandoffDelivered` 视为未生效（见第 6 条）；若连续两次或多次携带分支转写的轮次均以此类无输出失败结束，后续这些 `HandoffDelivered` 均不视为有效，重启后或下一次发送仍处于待交付状态，不得把第二条当作有效交付。
   - 在该生效 `HandoffDelivered` 之前，以下所有入口都必须按分支转写规则处理（使用分支转写前言并受 D6 字节上限约束）：重启恢复（`open_recorder` / `actor_for`）、同 Agent 重建（`rebuild_prompt`）、普通 prompt（`prompt_for_agent`），以及**交付前切换 Agent**（`switch_session_agent` 即使写入 `AgentSwitched` 供绑定诊断记录，转写原因仍保持 `Branch`，不得误用普通跨 Agent 前言或绕过 D6 上限）。交付之后，后续切换 Agent 或同 Agent 重建按既有跨 Agent/重建规则独立处理（见风险条目）。
   - 空前缀分支（`session_source_ranges` 无继承前缀记录）：直接开干净会话，不注入交接块，**不因分支交付而写 `HandoffDelivered`**；重启恢复时也不依赖 `HandoffDelivered` 判定首条消息已送达。若空前缀分支之后发生同 Agent 重建或跨 Agent 切换，仍按既有规则（[同 Agent 重建绑定历史记录](20261211-record-rebuilt-binding-in-history.md) D1 等）写入恰好一条 `HandoffDelivered`。
4. **重启补交且不重复**：
   - 已记录生效的子会话 `HandoffDelivered` 时，重启与后续 prompt **不得**重复注入转写。
   - 若进程在请求已被接受、但 `HandoffDelivered` 写入盘前崩溃，重启后下一条 prompt 会再次携带转写（安全方向，沿用现有实现有意接受的重复，不漏上下文）；验收表述限定为「已记录生效 `HandoffDelivered` 时不重复」。
   - 交付不明（如发送后尚未确认接受或落盘前崩溃）时，**禁止自动重发用户的 prompt**，也**禁止自动删除分支**；持久化已记录的记录与轮次状态保留，由用户决定后续操作（继续或手动删除）。
5. **视图切换时机**：
   - 单独分叉：创建完成后切换视图。
   - 编辑并重新生成：以**请求被接受**（收到 `PromptAccepted`）作为「成功」与切换视图的界定点。接受前明确失败、超时或取消：清理新分支、不切换视图，原编辑框原样恢复用户编辑后的文字和附件；接受后即使首轮失败或用户取消，也切换视图并保留新分支，按普通失败/取消轮次处理，避免丢失可能已发生的副作用记录。首轮接受结果不明或前段失败时，前端调用 `discardUnacceptedBranch` 由后端在会话锁内确认尚未接受任何 prompt 且无自身历史活动后才软删除并恢复编辑框；后端无法确认未发送时保留分支（按 D5.4）。
6. **接受后 Agent 报错且无输出**：
   - **定义**：该轮以 `TurnEnded` 带 `failure` 且没有任何输出（`saw_output == false`，即该轮 `UserMessageChunk` 与 `TurnEnded` 之间没有任何 `AgentMessageChunk`/`ToolCall`/`AgentThoughtChunk` 更新）结束。**用户取消不算失败**（不使 `HandoffDelivered` 失效）。
   - 若某次**携带分支转写的轮次**在 `PromptAccepted` 后以此类失败结束，该次 `HandoffDelivered` 视为未生效，分支重新处于待交付状态；该规则适用于每一次携带分支转写的轮次，连续多次此类失败后重启仍保持待交付。下一次发送仍按分支转写规则并重新应用 D6 预算/收敛，若仍超限则在发送前阻止并保留输入、建议从更早轮次分叉。直到某次携带分支转写的轮次正常结束或产生输出（不满足上述失败条件）且 `HandoffDelivered` 生效，再结算交付。
7. **分支标题锁定**：分支创建时沿用来源会话（`parent_session_id` 或直接来源会话）已持久化的 `title`（若为空则保持为空），并以锁定状态启动标题获取（`TitleAcquisition::locked()`），防止 Agent 根据带 `<ora_session_handoff>` 转写的首条 prompt 生成或覆盖标题；用户仍可手动重命名。

为什么：把创建与首轮拆开并引入后端 `PromptAccepted` 信号，彻底消除「`TurnStarted` 提前、交付不明时误删或误切换」的歧义；分支待交付条件落到会话行、来源区间与子会话自身历史，既兼容 `SCHEMA_VERSION = 2`，又覆盖重启、同 Agent 重建、连续无输出失败和交付前换绑所有入口；无输出错误的错误方向是多一次上下文而非永久沉默，因此安全地重入待交付。

### D6：分支转写固定 UTF-8 字节硬限与自动分级收敛

1. **适用范围**：预算只限制分支转写（`HandoffReason::Branch`）。普通跨 Agent 切换与同 Agent 重建的既有转写行为不变。
2. **固定硬限**：首期以 **128 KiB（131,072 UTF-8 字节）** 作为分支转写单块硬上限，度量对象为**实际发给 Agent 的最终文本**——完整的 `<ora_session_handoff> ... </ora_session_handoff>` 文本块（含前言、收敛说明与所有回合渲染）。收敛时**计入发送前的文本改写**（例如 `actor_prompt.rs` 的 `quote_handoff_skill_mentions` 把历史中的 `$review` 等引用扩写为 `[skill: review]`），并在发送前对改写后的最终文本再次校验字节数。不依赖首次请求前可能不存在的 `UsageUpdate`；若当时有可靠已知的模型上下文容量来源，只允许在此上限基础上进一步收紧，不得放宽。
3. **优先级与分级收敛（禁止静默截断）**：
   - **优先保留最近完整轮次**：从分叉点向前依次纳入最近的完整轮次（完整可见文本 + 工具名称与结果状态）。
   - **结构化摘要收敛（较早轮次）**：剩余预算不足以容纳更早完整轮次时，按可解释、确定性规则收敛：
     1. 保留较早期轮次的用户消息前缀（按固定单轮上限如 512 UTF-8 字节、在 UTF-8 字符边界截断并标明省略），工具调用仅保留名称与结果状态摘要，省略的助手正文标注 `[earlier assistant response omitted]`。
     2. 若仍超出预算，把更早若干连续轮次折叠为一条范围声明（如 `Turns X–Y omitted by branch transcript budget`），仅保留最近完整轮次。
   - **透明展示**：转写前言与转写正文中明确写明收敛规则、完整保留/摘要/省略的回合范围，禁止无提示静默截断。实现边界：分界条当前只提示继承前缀与来源，暂未单独展开收敛/遗漏回合明细；用户可从转写正文与收敛说明获知范围，该 UI 细化留待后续处理。
   - **仍超限则发送前阻止**：若保留分叉点最近必要轮次（及前言/分界必要内容）经发送前改写后仍超过 128 KiB 硬限，发送前阻止请求，不发送超限 prompt，保留编辑框文字和附件，并提示用户「从更早轮次分叉以减少继承前缀」或精简内容。
4. **字节估算与性能**：按 UTF-8 字节长度精确计算，截断只在合法 UTF-8 字符边界进行；快照拷贝与转写收敛在后台线程流式处理，不阻塞前端渲染与滚动（见 D7）。

为什么：首期无法在首条请求前拿到 `UsageUpdate` 精确容量，固定字节硬限提供确定、可测试的护栏；以最终改写后的整块字节数计预算避免估算偏差与发送前扩写顶穿上限；分级收敛在超大/长对话中保留近端上下文而不是直接拒绝全部靠后编辑，同时用显式范围声明避免静默截断误导 Agent。

### D7：运行态互斥、失败恢复、异步工作区检查与超大仓性能

1. **运行态禁止分叉与防重**：
   - 源会话处于流式回合、存在未决权限请求或未决用户提问、正在取消结算，或非普通聊天会话时，禁止编辑与分叉；UI 禁用入口，后端在会话锁/actor 内再核验并互斥。
   - 防重与幂等：UI 提交按钮进入 pending 防重复点击；后端对同一源会话的在途创建互斥，连续双击至多创建一个分支，重复请求不产生重复会话。
2. **失败与取消矩阵**：

| 阶段 | 失败 / 超时 / 取消行为 | 留痕 |
| --- | --- | --- |
| 创建阶段（`session/new`、快照、来源区间、会话行） | 原子清理临时文件、未提交/半成品会话行与可释放资源；不切换视图；对确认未生效的瞬时错误（网络抖动、ACP 初始化临时失败）做有界自动重试（最多 2 次短退避），确定性错误不重试 | 无失败草稿、无幽灵分支 |
| 单独分叉完成 | 直接保留分支并切换视图 | 会话行、快照、来源区间、锁定标题 |
| 编辑重发：接受前明确失败/取消 | 清理新分支，不切换视图；原编辑框原样恢复文字和附件 | 原会话不变，提示错误 |
| 编辑重发：接受后失败/取消 | 切换视图并保留分支，按普通失败/取消轮次记录 `TurnEnded` | 保留副作用记录，不删分支 |
| 交付不明（发送中/接受后未落 `HandoffDelivered` 前崩溃） | 保留已记录状态；**禁止自动重发用户 prompt 或自动删除**；恢复后按 D5 规则继续 | 保留用户消息与持久记录，交用户决定 |
| 中途关窗或切换会话 | 安全取消或完成当前创建；迟到响应按 `session_id` 丢弃，不污染其他会话 | 不串台、不丢原草稿 |
| 创建前崩溃（已写 `.jsonl.pending` 但会话行尚未提交） | 启动时清理派生的 `.jsonl.tmp` 暂存文件；仅当 `<session-id>.jsonl.pending` 存在且会话无可见行时删除 `.jsonl` 与标记；已提交会话的遗留标记只删标记；无标记历史不删；读取会话失败时 fail closed；单文件删除失败继续扫描并保留标记待下次重试 | 无残留幽灵快照/标记；数据库丢失或恢复旧备份时不误删已提交历史 |

实现边界：会话分支创建先写 `<session-id>.jsonl.pending` 标记，提交会话行后清除。启动清理只覆盖派生历史路径下可识别的本地未提交产物；以下两种崩溃窗口不清理——① `session/new` 已建立 provider 会话后崩溃，Agent 侧可能残留未使用的 provider 会话；② 编辑重发在会话行提交后、替换消息写入前崩溃，会留下尚无新消息的子分支行，用户可继续使用或按正常删除流程删除。已软删除会话的残留历史不由启动清理删除（仅影响磁盘占用），仍由正常删除路径处理。

3. **工作区状态提示（一次确认）**：
   - 首期分支沿用当前工作区，**不修改 Git 分支、不回滚文件、不改数据库业务数据或外部服务**。
   - 满足以下任一条件时，在创建前给出一次明确确认（不每次强弹窗）：① 当前工作区为 Git 仓库且存在未提交改动（dirty）；② 分叉点之后的源历史中存在工具调用。非 Git 工作区没有 dirty 状态，只按分叉点后是否有工具调用判断。
   - 确认内容明确告知：创建分支不会回滚当前工作区文件，Agent 将在当前文件状态上继续，后续工具操作可能继续改动文件。
4. **超大仓性能与异步检查**：
   - 工作区 dirty 检查**禁止**在 UI 主线程或同步路径做全仓扫描；必须在后台异步执行并带超时保护（超时上限 2 秒）。检查超时或不可判定时，状态标为「工作区状态未知」并如实提示/确认，绝不静默按干净放行。
   - 检查路径采用轻量快速路径（如限定额度/忽略大体积构建与未跟踪目录），不因十万级文件 monorepo 阻塞 UI。
   - 历史快照拷贝、风险探测与转写收敛在后端异步任务中执行，前端 UI 主线程不做同步 IO，不阻塞消息渲染、滚动与输入；实现中风险探测使用 `spawn_blocking` 并在 2 秒超时内返回，当前快照前缀为整体读取写入（未按行分块流式），大文件场景以异步边界隔离 UI。
   - 并发创建同一源会话时复用/合并进行中的检查与互斥锁，离开页面或取消后释放。

为什么：不回滚工作区是首期取舍，必须按条件一次性确认并在转写里提示 Agent 以磁盘现状为准；超大仓禁止同步扫仓是硬性能红线，超时标「未知」避免把不确定伪装成安全；把失败矩阵按接受点切分既保证不丢副作用记录，又保证无失败草稿。

### D8：导航、兄弟版本切换、视觉分界与按会话隔离

1. **侧边栏折叠组织与根会话删除兜底**：
   - 普通聊天列表按 `root_session_id` 将子分支折叠在根会话下，不把每次编辑平铺为顶级会话；显示兄弟版本数量与当前版本（如 `< 2 / 3 >`）。
   - **版本计数**：原会话存在时，原会话中的原消息算第 1 版，加上共享分组键的兄弟分支一起计数（如 A、B、C 显示 `< 2 / 3 >`）；原会话被软删除后，仅按存活兄弟分支从 1 重新计数（如 B、C 显示 `< 1 / 2 >`），并标记「来源已删除」。
   - **根会话删除后的组标题**：根会话被删除后，折叠组不得从侧边栏消失，由该组最早创建的存活兄弟分支担任折叠组标题，并标明「来源已删除」。
   - 普通分支（`after_turn`）与编辑分支（`edit`）按 `fork_kind` 分别归组展示，不混淆。
2. **分叉点导航**：
   - 分叉点可左右切换同组兄弟版本（`< 2 / 3 >`）并显示跳转到父/来源会话的入口。实现边界：版本切换器只在分支会话顶部显示，原会话本身不显示兄弟版本切换器；从分支回到第 1 版通过侧边栏原会话入口。
   - 来源会话已删除（软删除）时，标记「来源已删除」并禁用跳转到父级；同组剩余兄弟版本仍可正常切换，不出现死链或空白。
3. **视觉分界**：聊天区在继承前缀与当前分支新轮次之间显示分界条，标明继承范围（来源会话、前几轮或收敛/遗漏提示）与当前分支起点。
4. **状态严格按 `session_id` 隔离**：未发送草稿、附件、滚动位置、模型/mode 配置显示、MCP 选择、流式运行态、未决权限/提问、错误与诊断状态均按 `session_id` 隔离存储与更新；切换分支不串台、不丢失原会话草稿。
5. **搜索去重（将来适用）**：当前 `desktop` main 没有会话内容搜索功能，首期不新增搜索功能、不作为首期验收前提。预留规则：将来引入会话内容搜索时，对兄弟分支共享的继承前缀按 `session_source_ranges` 的 `(source_session_id, seq)` / `root_session_id` 归并去重，只展示一次并挂出各版本入口。

为什么：侧边栏平铺会严重污染会话列表；按根会话折叠与分叉点左右切换既能表达版本关系又保留跳转路径；来源删除自愈和按会话隔离是避免死链与串台的必要护栏。

### D9：配置继承与编辑防呆

1. **可验证配置继承**：
   - 从来源会话行继承 `agent_cli` 与 `mcp_selection`：
     - `agent_cli`：若对应插件当前不可用，创建前提示用户选择可用 Agent 或按失败处理，不伪造不可用绑定。
     - `mcp_selection`：**原样继承**，不修改、不回退默认。`Automatic` 按普通聊天规则自动发现当前合格插件；`Explicit` 集合沿用现有失败关闭规则（缺少、声明无效、配置不完整或 Agent 能力不足的显式成员时明确失败关闭），**不得回退到 `Automatic`、不得静默剔除成员缩小集合、不得扩大权限**（[工作流显式选择 MCP](mcp/20260912-workflow-explicit-selection.md) D1、D2）。
   - **权限边界**：分支不继承来源会话的 `host_capabilities`（普通聊天保持 `none`，不带入工作流完成/交接工具）、历史权限审批结果、自动放行策略或附件授权；运行期权限审批按新会话正常流程触发。
   - 模型与 mode 等会话选项仅由运行中会话 actor 持有、不落盘：仅当来源会话运行中且其选项仍有效时尝试继承；来源会话已停止或选项无效时使用目标 Agent 默认值，并轻量提示（非模态打断）。
   - Skill 按消息选择、历史文本不保存 Catalog ID（仅有如 `[skill N: name]` 文本标记）：编辑旧消息时**不按名称猜测** Skill，明确提示用户重新选择 Skill；未重新选择前不把旧名称当成有效 Catalog ID 提交。
2. **编辑防呆**：
   - 仅普通聊天的用户消息可编辑；助手消息、工作流节点与只读原生会话浏览器不可编辑。
   - 拒绝空提交与无变化提交（文本与附件均未变化时直接拦截，不发请求）。
   - 已被流式/未决交互锁定时禁用入口并说明原因。
   - 失效配置按各自规则处理：模型/mode 选项失效或来源会话已停止时回退目标 Agent 默认并轻量提示；`mcp_selection` 原样继承（`Automatic` 自动发现，`Explicit` 失败关闭）；Skill 提示重选；附件路径失效优先用本地缓存，缺失则降级为占位说明。以上均不强弹窗打断。

为什么：只继承能验证的事实（会话行字段、运行中会话选项），避免把已失效的模型或按同名猜错的 Skill 静默带入新分支；MCP 原样继承并沿用 `Explicit` 失败关闭，确保不回退到 `Automatic` 扩大权限或悄悄缩小显式白名单；Skill 历史无 Catalog ID 时提示重选是唯一不误导用户的方案。

## 不变量

1. 首期仅普通聊天支持会话分支；所有 Agent 统一按可见历史文本重建（`fork_mode = transcript_rebuild`），不探测或优先使用原生 `session/fork`。
2. 两个入口均创建独立 `Ora Session`；原会话历史不可变、不截断且可继续追加；子分支继承前缀从**当前打开的会话**严格取 `seq < cutoff_seq`，不从 `parent_session_id` 复制。
3. 谱系锚点 `fork_from_seq`（原产生会话位置，用于兄弟分组）与快照截取点 `cutoff_seq`（当前打开会话位置）分离；编辑截取点为当前会话第 `k` 轮用户消息首条记录 `seq`，轮后分叉截取点为当前会话第 `k` 轮 `TurnEnded.seq + 1`；只承诺用户消息首条 `seq` 与 `TurnEnded` 的 `seq` 两个稳定锚点（`LoadSessionEvent` 的 `SessionUpdate` 与 `TurnEnded` 均为可选 `seq`，历史回放的 `TurnEnded` 必带；实时路径经 `PromptAccepted.user_message_seq` 与 `Completed.turn_ended_seq`，无用户消息 `SessionUpdate`），不依赖临时 `ChatTurn.id`。
4. 子会话快照以自身 `seq: 0` `Meta` 开头（`agent_session_id` 由 `session/new` 返回后写入），保留原 `seq` 复制 `Update`/`TurnEnded`/`PromptRetried`/`Gap`，剥离父 `Meta`/`AgentSwitched`/`HandoffDelivered`，不复用父 `agent_session_id`；坏行补 `Gap` 位于 `max_copied_seq + 1`，绝不覆盖已有 `seq`；首条新消息不假设 `seq == fork_from_seq` 或 `== cutoff_seq`；完整无缺口快照绑定诊断 `Readable`，含既有或尾补 `Gap` 的快照为 `Incomplete`（仍可回放与续写；按原生会话浏览器决策 D5，任一会话归属不完整时所有原生会话恢复命令均失败关闭）。
5. 子会话历史文件完全独立可读，删除父会话不级联删除子会话；来源区间保留在 `session_source_ranges`，父删除后仍可定位原产生会话并标记已删除。
6. 连续编辑同一条首条替换消息（A→B→C）沿用同一谱系锚点 `fork_from_seq` 与 `parent_session_id` 归为兄弟版本组，同时以当前打开会话文件的 `cutoff_seq` 截取；原会话存在时原消息算第 1 版，原会话删除后仅按存活兄弟重新计数；继承前缀中的编辑与轮后分叉均归属最初产生该消息/轮次的会话；`fork_kind` 区分普通分支新增消息与编辑替换消息。
7. 发给 Agent 的转写与本地快照分离：仅含允许可见文本、工具名与状态、附件占位与缺口说明，不含工具原始输入输出、thought、plan、权限或隐藏上下文；明确提示工作区可能已有后续改动；空前缀不注入交接块。
8. 创建与首轮分离；单独分叉不发送 prompt；`TurnStarted` 不作接受点，新增 `PromptAccepted` 信号标识请求已接受；编辑重发以请求接受为成功与切换视图的界点，接受前失败清理并恢复编辑框，接受后失败保留分支。
9. 非空前缀（按 `session_source_ranges` 判断）分支在子会话生效的 `HandoffDelivered` 落盘前，重启恢复、同 Agent 重建、普通发送及交付前换绑一律按分支转写规则处理；每次携带分支转写的轮次若以 `TurnEnded` 带 `failure` 且无输出结束均视为未生效（用户取消不算失败，多次连续失败后重启仍待交付）；空前缀分支不因分支交付而写 `HandoffDelivered`（后续重建/切换按既有规则写入）；已记录生效 `HandoffDelivered` 时不重复注入；交付不明时禁止自动重发用户 prompt 或自动删除。
10. 分支转写单块以发送前改写完的最终文本计量，UTF-8 字节硬限 128 KiB，优先保留近期完整轮次，较早内容按可解释规则收敛并透明展示范围与遗漏，禁止静默截断，仍超限则发送前阻止并保留输入。
11. 源会话流式/未决权限/提问/取消中禁止分叉；后端互斥与防重；工作区 dirty 或分叉点后有工具调用时一次确认且明确不回滚；非 Git 只按工具调用；dirty 检查后台异步限时（≤ 2 秒），超时标未知并提示，不在 UI 同步扫仓。
12. 侧边栏按根会话折叠兄弟版本并显示数量/当前版本与左右切换，原会话删除后按存活兄弟重新计数并由存活分支兜底组标题；来源已删标记并禁用跳转且其余兄弟可切换；分界条标明继承范围；草稿/滚动/配置/运行态按 `session_id` 隔离；搜索去重为将来功能预留，首期不新增搜索。
13. 分支沿用来源会话持久化标题并锁定，避免 Agent 按转写内容改写标题；配置原样继承 `agent_cli` 与 `mcp_selection`（`Automatic` 自动发现，`Explicit` 失败关闭，不回退默认不扩权），不继承 `host_capabilities` 与历史权限审批；模型/mode 仅运行中有效时尝试继承；Skill 不按名称猜测而提示重选。

## 为什么不是这些替代方案

| 方案 | 优势与否决理由 |
| --- | --- |
| 原地截断并重写父会话 JSONL | 不增加会话数；但破坏原会话不可变历史与既有追加式记录，跨重启/崩溃与诊断投影不可靠，也无法保留原路径继续对话 |
| 子会话动态引用父 JSONL，不拷贝快照 | 省磁盘空间；但删除父会话即断链、多级分叉需要链式读取且性能差；采用独立内容快照 + 来源区间表，删除父不级联 |
| 唯一 `fork_from_seq` 兼作谱系锚点与快照截取点 | 少一个列；但剥离 `AgentSwitched` 或尾补 `Gap` 后再次编辑会截错边界（带进旧替换消息或截掉 `Gap`）且校验误拒；分开记录谱系锚点与当前会话截取点 |
| 优先或启用 Agent 原生 `session/fork` | Codex 上游适配已有游标能力；但 Desktop 锁定 ACP schema 1.6.0 未启用 `unstable_session_fork`，请求无 `cursorId`，且不能为所有 Agent 保证精确轮次映射；首期统一文本重建，原生 fork 留后续验证 |
| 首期同步隔离 Git worktree / 滚动文件回滚 | 避免时间线错觉；但工作区隔离与代码恢复复杂、影响用户手改文件与外部副作用语义，列为二期独立决策；首期用条件一次确认 + 转写提示缓解 |
| 新增 `HistoryRecord` 变体或抬高 `SCHEMA_VERSION` | 可在 JSONL 直接记录分支关系；但 `HistoryRecord` 无未知变体兜底且 `SCHEMA_VERSION = 2` 与原生会话浏览器失败关闭强耦合，会破坏旧版读取；改落 SQLite `sessions` 列与独立来源区间表 |
| 含 `Gap` 快照伪装 `Readable` 或静默剔除 `Gap` | 看似通过绑定诊断；但违背流式绑定投影 D1 与原生浏览器失败关闭边界，向用户隐瞒历史缺口；保留 `Gap` 并如实判 `Incomplete` |
| 用 `ChatTurn.id` 或 `TurnStarted` 作锚点/接受点 | 无需改契约；但 `ChatTurn.id` 是前端临时 id 不可跨重启，`TurnStarted` 在发送前发出无法区分是否接受；使用持久化 `seq` 与 `PromptAccepted` |
| MCP 显式集合失效时剔除或回退默认 | 减少失败打断；但回退 `Automatic` 会注入全部已安装 MCP 扩大权限，剔除成员违背 `Explicit` 失败关闭规则；原样继承并沿用失败关闭 |
| 转写超限直接拒绝，或按 `UsageUpdate` 动态算预算 | 直接拒绝把重选分叉点的负担甩给用户；`UsageUpdate` 首条请求前不存在；采用固定 128 KiB 硬限 + 自动分级收敛 + 透明说明 + 仍超限阻止 |
| 转写超限静默截断最早轮次 | 实现简单；但导致 Agent 与 UI 对继承范围认知不一致且无故丢失上下文；禁止静默截断，必须显式范围声明 |
| 每次编辑/分叉都平铺为顶级会话 | 列表实现简单；但连续修改会严重污染侧边栏且难以比较版本；采用根会话折叠与 `< 2 / 3 >` 版本切换 |
| 历史按名称匹配 Skill 恢复 | 表面方便；但同名 Skill 可来自不同来源且历史无 Catalog ID，按名猜测会执行错误指令；提示用户重选 |

## 风险与未解决的问题

1. **工作区不回滚的时间线错觉**：首期不恢复文件，分叉后磁盘可能已含后续改动；依赖创建前条件确认、转写明确提示与 UI 分界条降低误解，彻底解决留给二期工作区隔离/回滚决策。
2. **交付窗口内重复交付**：请求已接受但 `HandoffDelivered` 落盘前崩溃时，重启后下一条 prompt 可能再带一次转写（安全方向，有意接受）；交付不明时禁止自动重发用户 prompt，需用户手动确认后续动作。
3. **含 `Gap` 快照的绑定诊断后果**：按流式绑定投影 D1，含既有或尾补 `Gap` 的子快照绑定诊断为 `Incomplete`（并非 `Readable`）；按原生会话浏览器决策 D5，任一会话归属不完整时，**所有**原生会话的恢复命令都会被拒绝（不只影响这一个会话）；从有缺口的会话创建分支会将该状态带到新会话，即使删除父会话后仍然存在。完整无缺口快照才通过 `Readable`。
4. **交付后重建/切换的转写不再受 D6 上限约束**：分支转写交付生效后，后续同 Agent 重建或跨 Agent 切换走既有完整转写路径，不受 D6 128 KiB 上限约束；被收敛过的长分支在后续重建或切换时可能因此超出上下文限制。首期接受该限制，留待后续评估。
5. **字节预算与真实 token 差异**：128 KiB UTF-8 字节硬限是近似护栏而非精确 tokenizer；对不同模型可能偏松或偏紧，已知模型容量只能进一步收紧；超大单轮仍可能在发送前被阻止并要求从更早轮次分叉。
6. **未纳入首期**：原生分叉（`native_fork`）需验证 ACP 游标协商、绑定与精确轮次映射；工作区隔离与文件/代码回滚另行决策（考虑增量保护快照、冲突预览、保留手改与可撤销恢复）；会话内容搜索去重仅在将来搜索功能落地时适用。
7. **迁移编号顺延**：桌面 SQLite 迁移在实现合并前按 `main` 最新迁移编号顺延，不预占号段。
8. **D7.2 启动清理未覆盖的崩溃窗口**：见 D7.2 实现边界——`session/new` 后崩溃可能在 Agent 侧残留未使用的 provider 会话；编辑重发在会话行提交后、替换消息写入前崩溃会留下尚无新消息的子分支。已软删除会话的残留历史也不会被启动清理回收（只影响磁盘占用）。
9. **UI 未单独展开转写收敛明细**：见 D6.3 实现边界——分支转写正文与前言已包含完整/摘要/省略回合范围，分界条当前只提示继承前缀与来源，未单独展示收敛明细，留待后续 UI 细化。

## 落地顺序与验收

落地实现已在 Desktop 完成（desktop#1142 主链路、desktop#1149 D7.2 启动清理），按以下三个可独立验收的阶段划分职责；每阶段保持既有非分支会话行为、原会话历史与工作流/定时运行不变。核心验证义务与代表性证据见：

- M1 谱系与快照：[session-branch-lineage-and-snapshot.md](../../../../../test-cases/desktop/core/agent/session/session-branch-lineage-and-snapshot.md)
- M2 运行与恢复：[session-branch-runtime-and-recovery.md](../../../../../test-cases/desktop/core/agent/session/session-branch-runtime-and-recovery.md)
- M3 编辑与导航：[session-branch-edit-and-navigation.md](../../../../../test-cases/desktop/core/agent/session/session-branch-edit-and-navigation.md)

| 里程碑 | 范围 | 完成条件 |
| --- | --- | --- |
| M1 谱系与快照 | SQLite `sessions` 列（`fork_from_seq` / `cutoff_seq` 等）与 `session_source_ranges` 迁移；稳定锚点契约（`LoadSessionEvent` 的 `TurnEnded`/`SessionUpdate` 可选 `seq`，历史回放 `TurnEnded` 必带；实时 `PromptAccepted.user_message_seq` / `Completed.turn_ended_seq`）；快照从当前打开会话按 `cutoff_seq` 复制、自身 `Meta`、剥离父绑定/切换/交付、坏行尾补 `Gap`、拒绝不可读/无效截取点；版本组、版本计数、继承前缀编辑/轮后分叉归属、删父不级联 | 首轮、轮后、连续改同一条（含剥离 `AgentSwitched` 与补 `Gap` 偏移）、跨代编辑/轮后分叉前缀、删除父级、坏行与绑定诊断（含 `Gap` 判 `Incomplete`）全部可独立验证；`SCHEMA_VERSION = 2` 不变 |
| M2 运行与恢复 | 运行态互斥与双击防重；异步限时工作区检查与条件确认；`session/new` → 快照 → 来源区间 → 会话行的创建顺序、`PromptAccepted` 信号与创建/首轮分离；分支转写 `HandoffReason::Branch` 与改写后最终文本 128 KiB 预算分级收敛；接受前后失败/取消/崩溃恢复、重启补交、交付前换绑、连续无输出失败重入待交付；标题沿用并锁定；超大仓后台流式处理 | 并发、双击、关窗、创建/创建前中断清理、接受前后失败、重启不重复补交、连续两次无输出失败后重启仍待交付、超限收敛与阻止（含 `quote_handoff_skill_mentions` 临界改写）、标题锁定、大仓无同步扫仓延迟、工作区不回滚与未知提示全部可独立验证 |
| M3 编辑与导航 | 用户消息编辑入口与 `ComposerEditor` 挂载、原内联图片默认回填与降级、Skill 提示重选、模型/运行中选项继承、`agent_cli`/`mcp_selection` 原样继承（`Explicit` 失败关闭）、不继承 `host_capabilities` 与权限审批；侧边栏根会话折叠与 `< 2 / 3 >` 切换、根会话删除后计数与组标题兜底、分叉点跳转与来源删除自愈；视觉分界条；草稿/滚动/配置/运行态按 `session_id` 隔离 | 版本切换、原会话续写、配置与草稿隔离、MCP 显式失败关闭与权限不扩大、附件与 Skill、来源分界、来源删除自愈、搜索去重规则说明（当前无搜索不验收实现）全部可独立验证 |
