# 会话分支谱系与快照核心用例（M1）

本文件依据[会话分支与历史编辑决策](../../../../../decisions/desktop/core/agent/session/20261225-session-branching-and-history-edit.md)（`implemented`）D1–D3 维护验证义务。代表性证据固定于 desktop 合并提交 `45601b53acdfb249b1c81c0738fb43093adf1852`（对应 [desktop#1142](https://github.com/ora-space/desktop/pull/1142) 与 [desktop#1149](https://github.com/ora-space/desktop/pull/1149)）；已覆盖路径与尚缺缺口按 `Covered`/`Partial`/`Missing` 如实记录。

## Branches Persist Separate Cutoff And Lineage Anchors And Independent Snapshots

- 风险：若谱系锚点与快照截取点共用一个 `fork_from_seq`，连续编辑时若被编辑消息之前刚切换过 Agent（`AgentSwitched` 被剥离导致子会话首条新消息 `seq` 前移）会截进旧替换消息形成两条提问，若前缀有坏行尾补 `Gap`（子会话首条新消息 `seq` 后移）会截掉 `Gap` 伪装完整，且后端锚点校验会误拒合法编辑；若从 `parent_session_id` 而非当前打开会话复制快照，也会截错来源；若用临时 `ChatTurn.id`，跨重启或「发完马上编辑」会产生错位截取；若复制父 `Meta`、`AgentSwitched` 或 `HandoffDelivered`，会污染绑定诊断投影并复用父 `agent_session_id`；若子会话写 `Meta` 的 `session_id`/`workspace_id` 不是自身，绑定诊断与原生会话归属判定会失败；若编辑多块用户消息取非首条记录 `seq`，会残留第 k 轮部分内容；若轮后分叉取 `TurnEnded.seq` 而非 `+1`，会漏掉或错切边界。
- 前置状态：普通聊天源码会话 S（含多轮对话，含文本、内联图片、工具调用、thought、计划、既有 `AgentSwitched` 与 `HandoffDelivered`），SQLite `sessions` 表含旧会话与新迁移列，绑定诊断查询与原生会话浏览器可用。另准备两个连续编辑偏移场景：① 在 A 中，被编辑消息之前有 `AgentSwitched`（占 `seq = 4`），被编辑消息在 `seq = 5`，由 A 编辑得到 B；② 在 A 中，前缀存在损坏行，复制到 B 时在尾部补 `Gap`（`seq = 4`），B 的首条替换消息在 `seq = 5`。
- 触发：分别通过「编辑第 k 轮多块用户消息（k > 1 与 k = 1）」「从第 k 轮完整回答后创建分支」创建子会话 B1 与 B2；对场景 ①、② 分别在 B 中再次编辑其首条替换消息创建 C；执行历史回放、绑定诊断查询并检查子会话 JSONL 文件与 SQLite 列。
- 必须成立：
  - B1 的 `fork_kind = 'edit'`、`fork_from_seq`（谱系锚点）等于第 k 轮用户消息在原产生会话中首条 `UserMessageChunk` 记录的 `seq`（取最小块编号），`cutoff_seq`（快照截取点）等于当前打开会话文件中该首条记录的 `seq`，继承前缀严格从**当前打开的会话**只包含 `seq < cutoff_seq`；B2 的 `fork_kind = 'after_turn'`、`fork_from_seq = TurnEnded.seq + 1`、`cutoff_seq = 当前会话 TurnEnded.seq + 1`，继承前缀包含第 k 轮全部记录且不遗漏本轮内容。
  - 编辑第 1 轮（k = 1）时继承前缀为空，`fork_from_seq` 与 `cutoff_seq` 仍记录第 1 轮用户消息首条记录 `seq`，保留谱系列与版本组关系。
  - 场景 ① 连续编辑 A→B→C：C 的谱系锚点 `fork_from_seq = 5`（沿用 A 中位置，与 B 同组），快照截取点 `cutoff_seq = 4`（B 当前文件首条替换消息）；C 从 B 复制 `seq < 4`，**不得**复制 B 的旧替换消息（`seq = 4`），C 中只有一条提问，后端提交校验通过；B 的来源区间为 `[1, 4)` 归属 A，不覆盖 B 自己 `seq = 4` 的消息；从 B 的该轮之后再分叉，新分支中 `seq = 4` 归属 B。
  - 场景 ② 连续编辑 A→B→C：C 的谱系锚点 `fork_from_seq = 4`，快照截取点 `cutoff_seq = 5`（B 当前文件首条替换消息）；C 从 B 复制 `seq < 5`，**必须**保留 B 中 `seq = 4` 的 `Gap`，不得截掉；后端提交校验通过。
  - 子会话 JSONL 首条为 `seq: 0` 的 `Meta`，`schemaVersion = 2`，`session_id`/`workspace_id` 为子会话自身，`agent_session_id` 为新 provider 会话 id（不复用父 `agent_session_id`）。
  - 前缀复制保留原 `seq` 与原始 `Update`（含工具输入输出、thought、plan、内联图片）、`TurnEnded`、`PromptRetried` 与既有 `Gap`；排除全部父 `Meta`、`AgentSwitched` 与 `HandoffDelivered`。
  - 稳定锚点契约与现有事件对齐：`LoadSessionEvent` 的 `TurnEnded` 与 `SessionUpdate` 的 `seq: Option<u32>` 均为可选字段，历史回放的 `TurnEnded` 必带；实时路径 `PromptSessionEvent` 不为用户消息发 `SessionUpdate`（前端自行绘制并跳过 Agent 回显的 `user_message_chunk`），而是由 `PromptAccepted { turn_id, user_message_seq, handoff_settled }` 提供用户消息首条 `seq`、由 `Completed` 的 `turn_ended_seq` 提供轮次结束 `seq`，选项/命令/用量等未写历史的 `SessionUpdate` 不带 `seq`；没有拿到实时锚点（未收到 `PromptAccepted`、以错误结束或事件未带 `seq`）时，前端先重载会话历史并按 D3.1 校验候选锚点，连续同文本或纯图片且无锚点的失败消息存在错配限制；`ChatTurn.userMessageSeq`（及 `turnEndedSeq`）在刚发送消息后可立即用于编辑/分叉；提交请求时后端在当前打开会话校验 `cutoff_seq` 与边界、核验谱系锚点，不以 `fork_from_seq` 比对当前文件。
  - 完整无 `Gap` 的子会话绑定诊断返回 `Readable`，仅含子会话自身初始绑定段（无父绑定泄漏）；含既有或尾补 `Gap` 的子会话仍可正常回放与续写，绑定诊断返回 `Incomplete`；`SCHEMA_VERSION` 保持 `2`，不新增 `HistoryRecord` 变体，既有非分支会话行为不变。
  - 工作流节点会话、定时运行会话与只读原生会话浏览器不能触发分支创建。
- 禁止结果：复制父 `Meta`/`AgentSwitched`/`HandoffDelivered` 进入子文件；复用父 `agent_session_id`；混用谱系锚点与快照截取点导致带进旧替换消息、截掉 `Gap` 或校验误拒；从 `parent_session_id` 而非当前打开会话复制快照；`cutoff_seq` 落在第 k 轮内部；编辑 k=1 时尝试复制父前缀或写错锚点；用 `ChatTurn.id` 代替 `seq` 作锚点；为不写历史的会话元更新强设必填 `seq` 或伪发用户消息 `SessionUpdate`；`SCHEMA_VERSION` 被抬高或新增 `HistoryRecord` 变体；含 `Gap` 的快照被错误断言为 `Readable`。
- 决策依据：会话分支与历史编辑决策 D1.2–D1.3、D2、D3，不变量 2、3、4。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证编辑（k > 1 与 k = 1）与轮后分叉的 `fork_from_seq`/`cutoff_seq` 分离与排他边界；验证场景 ①（剥离 `AgentSwitched` 后再次编辑不复制旧替换消息）与场景 ②（尾补 `Gap` 后再次编辑保留 `Gap`）且后端校验通过；验证子快照从当前打开会话复制、自身 `Meta`、保留 `Update`/`TurnEnded`/`PromptRetried`/`Gap` 并剥离父 `Meta`/`AgentSwitched`/`HandoffDelivered`、不复用父 `agent_session_id`。 | `Partial` | [锚点边界校验](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/history/src/branch_tests.rs#L126)；[快照剥离父绑定与子 Meta](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/history/src/branch_tests.rs#L156)；[连续编辑与继承前缀编辑谱系](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L373)；[谱系与来源区间持久化](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/db/src/repository_tests.rs#L403)。尚缺场景 ①/② 的端到端用例，以及快照保留 `PromptRetried`/工具/thought/内联图片载荷的直接断言 |
| 验证 `LoadSessionEvent` 可选 `seq`（历史回放的 `TurnEnded` 必带）与实时路径 `PromptAccepted.user_message_seq`、`Completed.turn_ended_seq` 两个锚点；验证选项/命令/用量等未写历史更新无 `seq`、无用户消息 `SessionUpdate`；验证未收到 `PromptAccepted`、以错误结束或历史写入失败时重新加载历史取得锚点；验证刚发送消息可立即编辑且 `SCHEMA_VERSION == 2`。 | `Partial` | [loadSession 记录稳定 seq 锚点](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/chat/tests/session-branch.test.ts#L25)；[sendMessage 报告 PromptAccepted 并保存 seq 锚点](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/chat/tests/session-branch.test.ts#L66)；[无锚点失败消息重载历史并按轮次边界保守拒绝](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2704)；[父 Meta 兼容 schema 1 并写子 Meta schema 2](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L741)。尚缺未写历史更新不带 `seq`、不为用户消息发送 `SessionUpdate`、历史写入失败不带 `seq` 及刚发送消息立即编辑的直接断言。连续同文本或纯图片的无锚点失败消息可能错配（D3.1） |
| 验证完整快照绑定诊断 `Readable`、含 `Gap` 快照仍可回放/续写但绑定诊断为 `Incomplete`；验证工作流/定时/原生会话浏览器不能触发分支。 | `Partial` | [含 Gap 历史绑定投影为 Incomplete](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/backend/src/session/binding_anomaly_tests.rs#L40)；[foreign/corrupt 历史为 Incomplete](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/backend/src/session/binding_tests.rs#L129)；[缺失有效 Meta 失败关闭](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/backend/src/session/binding_tests.rs#L363)；[session_owner 区分 standalone 与工作流会话](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/db/src/repository_tests.rs#L645)。尚缺由分支快照（完整/含既有或尾补 `Gap`）直接调用绑定诊断的端到端断言，以及工作流/定时/原生会话调用 `branchSession` 被拒绝的直接用例 |

## Consecutive Edits And Cross Generation Prefix Attribution Form Sibling Groups

- 风险：若连续编辑同一条消息把新分支挂在上一次编辑结果下（A→B→C 中 C 挂 B），`< 2 / 3 >` 无法把兄弟排在一起；若跨代编辑或继承前缀里的轮后分叉直接挂到当前子分支而非最初产生该消息/轮次的会话，版本组和锚点归属会错乱；若普通分支新增首条消息与编辑替换消息无法区分，同 `fork_from_seq` 时会被错误归为同组；若父会话删除后丢失来源区间地图或计数/组标题不当，版本计数错误或分支列表消失。
- 前置状态：普通聊天根会话 A（含多轮，指定第 j 轮与第 k 轮）；由 A 编辑第 k 轮得到 B，再编辑 B 的首条替换消息得到 C；另从 A 编辑第 k 轮得到 B'（同组兄弟）；另从当前分支 B 的继承前缀中：① 编辑原属 A 的第 j 轮消息得到 D；② 从原属 A 的第 j 轮后创建普通分支 N'（`after_turn`）；另从 A 第 k−1 轮后创建普通分支 N（其 `fork_from_seq` 可能与编辑第 k 轮的 `fork_from_seq` 相同）；随后软删除 A。
- 触发：分别创建 B、C、B'、N、D、N'，查询 `sessions` 谱系列、`session_source_ranges` 及 UI 版本组分组/计数；删除 A 后在 B/D 中再次编辑前缀消息并检查侧边栏分组与计数。
- 必须成立：
  - B、C、B' 拥有相同 `root_session_id = A`、相同 `parent_session_id = A`、相同谱系锚点 `fork_from_seq`、`fork_kind = 'edit'`，归为同一兄弟版本组；对话顶部切换器在 A 存在时将 A 算作第 1 版，A 删除后按存活兄弟分支从 1 计数并标记来源已删除。分支在侧边栏仍可访问，侧边栏的显示差异见 D8.1。
  - 编辑 B 继承前缀里的第 j 轮消息得到 D：D 的 `parent_session_id = A`（最初产生第 j 轮消息的会话）、谱系锚点 `fork_from_seq` 为第 j 轮用户消息在 A 中的原首条记录 `seq`、快照截取点 `cutoff_seq` 为当前打开 B 文件中该消息首条 `seq`，`session_source_ranges` 保留归属区间。
  - 在 B 继承前缀中从第 j 轮后创建普通分支 N'：`parent_session_id = A`（最初产生第 j 轮的会话）、`fork_from_seq = 第 j 轮 TurnEnded.seq + 1`、`cutoff_seq = 当前打开 B 文件中该轮 TurnEnded.seq + 1`，`fork_kind = 'after_turn'`。
  - 普通分支 N 与编辑分支 B 即使 `fork_from_seq` 相同，也分别归入 `fork_kind = 'after_turn'` 与 `'edit'` 两个不同组，不混列。
  - 软删除 A 后，`session_source_ranges` 不级联删除，D、B、N' 等子会话仍能通过映射定位原产生会话 A 及锚点，并能继续从 B 的前缀创建新的编辑分支，同时标记来源 A 已删除。
  - 历史 `sessions` 迁移后旧普通会话 `root_session_id` 为 `NULL` 时按 `COALESCE(root_session_id, id)` 归一为自身根会话，不报错。
- 禁止结果：A→B→C 形成链式父子而非兄弟组；普通分支与编辑分支混为同一版本组；删除父会话导致 `session_source_ranges` 级联清空或子会话无法定位/切换或计数错乱；跨代编辑与继承前缀轮后分叉挂错会话导致版本组断裂。
- 决策依据：会话分支与历史编辑决策 D1.4–D1.5，不变量 5、6。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证连续编辑 A→B→C 与 B' 共享分组键归为同组，并验证顶部切换器在 A 存在/删除后的版本计数（原消息第 1 版、删除后存活兄弟重新计数），以及侧边栏组仍可访问。 | `Partial` | [连续编辑共享根/父/谱系锚点](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L373)；[兄弟版本分组与原会话第 1 版/删除后重计数](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/chat/branch-helpers.test.ts#L52)；[侧边栏折叠与孤支可见](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/chat/branch-helpers.test.ts#L174)。尚缺侧边栏与版本切换器组件的直接界面断言。重计数证据只覆盖顶部切换器的计算函数，侧边栏徽标的已知差异见 D8.1 |
| 验证继承前缀编辑 D 与继承前缀轮后分叉 N' 均按 `session_source_ranges` 归属最初产生会话、正确填写 `fork_from_seq`/`cutoff_seq`、区分 `edit` 与 `after_turn`；验证删除 A 后前缀定位与再次编辑仍成功；验证旧会话 `root_session_id = NULL` 兼容归一。 | `Partial` | [继承前缀编辑归属原产生会话](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L373)；[来源区间归属解析](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/history/src/branch_tests.rs#L386)；[父会话软删除后子会话与来源区间保留](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/db/src/repository_tests.rs#L403)；[v0039 迁移带旧会话行升级与约束校验](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/db/src/migration/schema/schema_v0039.rs#L45)。尚缺继承前缀轮后分叉归属原产生会话、删除 A 后再次编辑前缀，以及旧会话 `root_session_id = NULL` 读取/分组兼容的直接断言 |

## Damaged Prefix Appends Tail Gap Without Overwriting Existing Seq

- 风险：若坏行补 `Gap` 时占用前缀已有 `seq`，`order_lines` 同 `seq` 只保留最后写入的一条，会覆盖真实记录；若识别首条新消息假设 `seq == fork_from_seq` 或 `seq == cutoff_seq`，在补 `Gap` 或剥离空洞导致序号偏移时会认错首条消息；若含 `Gap` 的快照被错误视为 `Readable`，会与流式绑定投影 D1 及原生会话恢复失败关闭规则矛盾；若整体不可读或截取点无法确定仍放行创建，会产出损坏或错位分支。
- 前置状态：源会话历史前缀含无法解码的损坏行（且含既有 `Gap` 记录与已知 `seq` 的真实记录）；另准备一份整体损坏无法读取的源文件、一份缺失有效 `Meta` 或 `cutoff_seq` 不匹配（指向不存在/非用户消息边界）的请求；并准备从该含 `Gap` 的分支再派生子分支、以及删除父会话的场景。
- 触发：创建分支复制含损坏行的前缀；对整体不可读/无效截取点源会话发起创建；从含 `Gap` 的分支再次创建子分支并删除父会话；检查子会话历史回放、续写、绑定诊断与转写缺口提示。
- 必须成立：
  - 既有 `Gap` 保留原 `seq`；损坏行在前缀复制完成后追加一条 `Gap`，其 `seq = max_copied_seq + 1`，不覆盖任何已复制或既有记录。
  - 子会话回放在该 `Gap` 处发出 `HistoryNotice`，转写文本明确标注历史缺失；不伪装连续完整。
  - 含既有或尾补 `Gap` 的子会话仍可正常回放、续写并可继续派生子分支，但绑定诊断返回 `Incomplete`（不返回 `Readable`）；按原生会话浏览器决策 D5，任一会话归属不完整时所有原生会话恢复命令均失败关闭；即使删除父会话，该 `Incomplete` 状态仍保留在子会话。
  - 子会话首条新用户消息由写入器分配下一个 `seq`，不强制等于 `fork_from_seq` 或 `cutoff_seq`；系统结合 `fork_kind` 与前缀结束位置 `prefix_end_seq`（含尾补 `Gap` 的最大 `seq`）之后的记录正确识别首条新消息。
  - 整体不可读、缺失有效 `Meta` 或 `cutoff_seq` 无法确定/不匹配时拒绝创建，并清理任何临时文件，不创建会话行。
- 禁止结果：`Gap` 复用已有 `seq` 覆盖真实 `Update`/`TurnEnded`；假设 `first_new_seq == fork_from_seq` 或 `== cutoff_seq` 导致首条消息误判；含 `Gap` 快照被误判为 `Readable` 或原生会话恢复被放行；损坏历史被静默截断为「完整」；整体不可读/无效截取点仍创建分支。
- 决策依据：会话分支与历史编辑决策 D2.1–D2.4、D3.3，不变量 4。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证坏行尾补 `Gap` 的 `seq = max_copied_seq + 1` 不覆盖已有记录；验证含 `Gap` 子会话回放、续写、再次派生均正常，且绑定诊断返回 `Incomplete`、按原生浏览器决策 D5 所有原生会话恢复命令失败关闭、删除父会话后仍保持 `Incomplete`；验证转写与回放 `HistoryNotice` 缺口标注、首条新消息按 `prefix_end_seq` 正确识别；验证整体不可读/缺失 `Meta`/无效 `cutoff_seq` 拒绝创建并清理。 | `Partial` | [坏行尾补 Gap 不覆盖已有 seq 并追加来源区间](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/history/src/branch_tests.rs#L316)；[含 Gap 历史绑定诊断 Incomplete](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/backend/src/session/binding_anomaly_tests.rs#L40)；[缺失/错误 Meta 等历史拒绝创建](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L630)。尚缺含 `Gap` 子会话回放 `HistoryNotice`、续写并再次派生、原生恢复失败关闭与删父后保持 `Incomplete`，以及首条新消息按 `prefix_end_seq` 识别的直接断言；无效 `cutoff_seq` 拒绝仅在历史层校验用例覆盖 |

## Deleting Parent Does Not Cascade Or Break Independent Child Snapshot

- 风险：若子分支读取或回放依赖父会话 JSONL，或删除父会话级联软删/移除子会话，删除父会话后子分支会断链、历史丢失或无法继续对话。
- 前置状态：由根会话 A 创建子分支 B 与 C（B 为编辑分支，C 为轮后分支）；另准备一个含 `Gap` 的子分支；随后通过正常删除流程删除 A（软删除 `sessions` 并移除 A 的 JSONL 文件）。
- 触发：删除 A 后分别打开 B/C 进行历史回放、继续追加新轮次、查看绑定诊断与侧边栏分组。
- 必须成立：
  - A 的删除不级联删除 B/C 的 `sessions` 行，也不影响 B/C 的 JSONL 文件。
  - B/C 历史文件完整独立可读，继续发消息在 B/C 各自历史中正常追加；完整无 `Gap` 子分支绑定诊断保持 `Readable`，含 `Gap` 子分支保持 `Incomplete`。
  - B/C 的 `parent_session_id` 仍指向 A，UI 标记来源 A「已删除」并禁用跳转到 A，但 B 与 C 之间（及剩余兄弟之间）仍可正常切换；侧边栏按存活兄弟重新计数并由最早创建的存活分支兜底组标题，分支不从列表消失。
  - `session_source_ranges` 保留原映射，父删除后仍可定位原产生会话。
- 禁止结果：删除父会话级联删除子会话或其历史文件；子分支断链无法回放/续写；因来源已删导致整个版本组不可用、分支从侧边栏消失或跳转产生死链。
- 决策依据：会话分支与历史编辑决策 D1.4、D2.5、D8.1–D8.2，不变量 5。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证删除父会话 A 后 B/C（含含 `Gap` 子分支）仍独立可读、可续写、谱系与来源区间保留、侧边栏不消失且仅禁用跳父子，剩余兄弟可正常切换。 | `Partial` | [谱系/来源区间回读与软删除父不级联](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/db/src/repository_tests.rs#L403)；[子快照独立剥离父绑定](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/history/src/branch_tests.rs#L156)；[侧边栏孤支保留与折叠](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/chat/branch-helpers.test.ts#L174)。尚缺删除父 JSONL 文件后子分支回放/续写、含 `Gap` 子分支删父后的绑定状态，以及 UI 标记「来源已删除」、禁用跳父但剩余兄弟可切换的直接断言 |
