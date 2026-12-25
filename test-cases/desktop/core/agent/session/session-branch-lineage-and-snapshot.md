# 会话分支谱系与快照核心用例（M1）

本文件依据[会话分支与历史编辑决策](../../../../../decisions/desktop/core/agent/session/20261225-session-branching-and-history-edit.md)（`approved`）D1–D3 维护验证义务。实现由 [circus#2503](https://github.com/ora-space/circus/issues/2503) 承接，当前尚无实现证据，以下状态均如实标为 `Missing`。

## Branches Persist Exclusive Seq Anchors And Independent Snapshots

- 风险：若锚点不落在持久化 `seq` 或用临时 `ChatTurn.id`，跨重启或「发完马上编辑」会产生错位截取；若复制父 `Meta`、`AgentSwitched` 或 `HandoffDelivered`，会污染绑定诊断投影（将子会话判为 `Incomplete` 或复用父 `agent_session_id`）并误判交接已交付；若子会话写 `Meta` 的 `session_id`/`workspace_id` 不是自身，绑定诊断与原生会话归属判定会失败；若编辑多块用户消息取非首条记录 `seq`，会残留第 k 轮部分内容；若轮后分叉取 `TurnEnded.seq` 而非 `+1`，会漏掉或错切边界。
- 前置状态：普通聊天源码会话 S（含多轮对话，含文本、内联图片、工具调用、thought、既有 `AgentSwitched` 与 `HandoffDelivered`），SQLite `sessions` 表含旧会话与新迁移列，绑定诊断查询与原生会话浏览器可用。
- 触发：分别通过「编辑第 k 轮多块用户消息（k > 1 与 k = 1）」「从第 k 轮完整回答后创建分支」创建子会话 B1 与 B2，执行历史回放、绑定诊断查询并检查子会话 JSONL 文件。
- 必须成立：
  - B1 的 `fork_kind = 'edit'`、`fork_from_seq` 等于第 k 轮用户消息首条 `UserMessageChunk` 记录的 `seq`（取最小块编号），继承前缀严格只包含 `seq < fork_from_seq`；B2 的 `fork_kind = 'after_turn'`、`fork_from_seq = TurnEnded.seq + 1`，继承前缀包含第 k 轮全部记录且不遗漏本轮内容。
  - 编辑第 1 轮（k = 1）时继承前缀为空，`fork_from_seq` 仍记录第 1 轮用户消息首条记录 `seq`，保留谱系列与版本组关系。
  - 子会话 JSONL 首条为 `seq: 0` 的 `Meta`，`schemaVersion = 2`，`session_id`/`workspace_id` 为子会话自身，`agent_session_id` 为新 provider 会话 id（不复用父 `agent_session_id`）。
  - 前缀复制保留原 `seq` 与原始 `Update`（含工具输入输出、thought、plan、内联图片）、`TurnEnded`、`PromptRetried` 与 `Gap`；排除全部父 `Meta`、`AgentSwitched` 与 `HandoffDelivered`。
  - `LoadSessionEvent`（`SessionUpdate`/`TurnEnded`）与 `PromptSessionEvent`（`SessionUpdate`）均带稳定 `seq`，`ChatTurn.userMessageSeq` 在刚发送消息后可立即用于编辑/分叉；提交请求时后端校验会话、锚点与源历史可读性。
  - 子会话绑定诊断返回 `Readable`，仅含子会话自身初始绑定段（无父绑定泄漏）；`SCHEMA_VERSION` 保持 `2`，不新增 `HistoryRecord` 变体，既有非分支会话行为不变。
  - 工作流节点会话、定时运行会话与只读原生会话浏览器不能触发分支创建。
- 禁止结果：复制父 `Meta`/`AgentSwitched`/`HandoffDelivered` 进入子文件；复用父 `agent_session_id`；`fork_from_seq` 落在第 k 轮内部；编辑 k=1 时尝试复制父前缀或写错 `fork_from_seq`；用 `ChatTurn.id` 代替 `seq` 作锚点；`PromptSessionEvent` 缺少刚发送消息的 `seq` 导致编辑需强制重载；`SCHEMA_VERSION` 被抬高或新增 `HistoryRecord` 变体。
- 验证义务与证据：
  - 状态：`Missing`（实现与测试由 [circus#2503](https://github.com/ora-space/circus/issues/2503) 承接）。
  - 代表性证据：无。
- 决策依据：会话分支与历史编辑决策 D1、D2、D3，不变量 2、3、4。

## Consecutive Edits And Cross Generation Prefix Attribution Form Sibling Groups

- 风险：若连续编辑同一条消息把新分支挂在上一次编辑结果下（A→B→C 中 C 挂 B 并复制 B 的 `fork_from_seq`），`< 2 / 3 >` 无法把三个版本排在一起；若跨代编辑继承前缀里的消息直接挂到当前子分支而非最初产生该消息的会话，版本组和锚点归属会错乱；若普通分支新增首条消息与编辑替换消息无法区分，同 `fork_from_seq` 时（例如第 k−1 轮后分叉与新编辑第 k 轮）会被错误归为同组；若父会话删除后丢失来源区间地图，就无法继续定位最初来源。
- 前置状态：普通聊天根会话 A（含多轮）；由 A 编辑第 k 轮得到 B，再编辑 B 的首条替换消息得到 C；另从 A 编辑第 k 轮得到 B'（同组兄弟），以及从 A 第 k−1 轮后创建普通分支 N（其 `fork_from_seq` 可能与编辑第 k 轮的 `fork_from_seq` 相同）；另在 B 的继承前缀中编辑原属 A 的第 j 轮消息得到 D；随后软删除 A。
- 触发：分别创建 B、C、B'、N、D，查询 `sessions` 谱系列、`session_source_ranges` 及 UI 版本组分组；删除 A 后在 B/D 中再次编辑前缀消息。
- 必须成立：
  - B、C、B' 拥有相同 `root_session_id = A`、相同 `parent_session_id = A` 与相同 `fork_from_seq`、`fork_kind = 'edit'`，归为同一兄弟版本组，顺序可显示 `< 2 / 3 >`。
  - 编辑 B 中继承前缀里的第 j 轮消息得到 D：D 的 `parent_session_id = A`（最初产生第 j 轮消息的会话）、`fork_from_seq` 为第 j 轮用户消息原首条记录 `seq`，`session_source_ranges` 保留归属区间。
  - 普通分支 N 与编辑分支 B 即使 `fork_from_seq` 相同，也分别归入 `fork_kind = 'after_turn'` 与 `'edit'` 两个不同组，不混列。
  - 软删除 A 后，`session_source_ranges` 不级联删除，D 与 B 等子会话仍能通过映射定位原产生会话 A 及锚点，并能继续从 B 的前缀创建新的编辑分支，同时标记来源 A 已删除。
  - 历史 `sessions` 迁移后旧普通会话 `root_session_id` 为 `NULL` 时按 `COALESCE(root_session_id, id)` 归一为自身根会话，不报错。
- 禁止结果：A→B→C 形成链式父子而非兄弟组；普通分支与编辑分支混为同一版本组；删除父会话导致 `session_source_ranges` 级联清空或子会话无法定位/切换；跨代编辑挂错到中间分支导致版本组断裂。
- 验证义务与证据：
  - 状态：`Missing`（实现与测试由 [circus#2503](https://github.com/ora-space/circus/issues/2503) 承接）。
  - 代表性证据：无。
- 决策依据：会话分支与历史编辑决策 D1.4–D1.5，不变量 5、6。

## Damaged Prefix Appends Tail Gap Without Overwriting Existing Seq

- 风险：若坏行补 `Gap` 时占用前缀已有 `seq`（例如原行位置未知直接取某已有 seq），`order_lines` 同 `seq` 只保留文件中最后写入的一条，补的 `Gap` 会覆盖真实记录；若识别首条新消息时假设 `seq == fork_from_seq`，在补 `Gap` 或源前缀含剥离空洞导致新消息 `seq` 偏移时会认错首条消息；若整体不可读或锚点无法确定仍放行创建，会产出损坏或错位分支。
- 前置状态：源会话历史前缀含无法解码的损坏行（且含既有 `Gap` 记录与已知 `seq` 的真实记录）；另准备一份整体损坏无法读取的源文件、一份缺失有效 `Meta` 或锚点不匹配（如指向不存在/非用户消息边界）的请求。
- 触发：创建分支复制含损坏行的前缀；对整体不可读/无效锚点源会话发起创建；检查子会话历史回放与转写缺口提示。
- 必须成立：
  - 既有 `Gap` 保留原 `seq`；损坏行在前缀复制完成后追加一条 `Gap`，其 `seq = max_copied_seq + 1`，不覆盖任何已复制或既有记录。
  - 子会话回放在该 `Gap` 处发出 `HistoryNotice`，转写文本明确标注历史缺失；不伪装连续完整。
  - 子会话首条新用户消息由写入器分配下一个 `seq`，不强制等于 `fork_from_seq`；系统结合 `fork_kind` 与前缀之后的位置正确识别首条新消息。
  - 整体不可读、缺失有效 `Meta` 或锚点无法确定/不匹配时拒绝创建，并清理任何临时文件，不创建会话行。
- 禁止结果：`Gap` 复用已有 `seq` 覆盖真实 `Update`/`TurnEnded`；假设 `first_new_seq == fork_from_seq` 导致首条消息误判；损坏历史被静默截断为「完整」；整体不可读/无效锚点仍创建分支。
- 验证义务与证据：
  - 状态：`Missing`（实现与测试由 [circus#2503](https://github.com/ora-space/circus/issues/2503) 承接）。
  - 代表性证据：无。
- 决策依据：会话分支与历史编辑决策 D2.3–D2.4、D3.3，不变量 4。

## Deleting Parent Does Not Cascade Or Break Independent Child Snapshot

- 风险：若子分支读取或回放依赖父会话 JSONL，或删除父会话级联软删/移除子会话，删除父会话后子分支会断链、历史丢失或无法继续对话。
- 前置状态：由根会话 A 创建子分支 B 与 C（B 为编辑分支，C 为轮后分支）；随后通过正常删除流程删除 A（软删除 `sessions` 并移除 A 的 JSONL 文件）。
- 触发：删除 A 后分别打开 B/C 进行历史回放、继续追加新轮次、查看绑定诊断与侧边栏分组。
- 必须成立：
  - A 的删除不级联删除 B/C 的 `sessions` 行，也不影响 B/C 的 JSONL 文件。
  - B/C 历史文件完整独立可读，继续发消息在 B/C 各自历史中正常追加，绑定诊断保持 `Readable`。
  - B/C 的 `parent_session_id` 仍指向 A，UI 标记来源 A「已删除」并禁用跳转到 A，但 B 与 C 之间（及剩余兄弟之间）仍可正常切换。
  - `session_source_ranges` 保留原映射，父删除后仍可定位原产生会话。
- 禁止结果：删除父会话级联删除子会话或其历史文件；子分支断链无法回放/续写；因来源已删导致整个版本组不可用或跳转产生死链。
- 验证义务与证据：
  - 状态：`Missing`（实现与测试由 [circus#2503](https://github.com/ora-space/circus/issues/2503) 承接）。
  - 代表性证据：无。
- 决策依据：会话分支与历史编辑决策 D1.4、D2.5、D8.2，不变量 5。
