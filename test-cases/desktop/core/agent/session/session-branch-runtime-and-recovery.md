# 会话分支运行与恢复核心用例（M2）

本文件依据[会话分支与历史编辑决策](../../../../../decisions/desktop/core/agent/session/20261225-session-branching-and-history-edit.md)（`implemented`）D4–D7 维护验证义务。代表性证据固定于 desktop 合并提交 `45601b53acdfb249b1c81c0738fb43093adf1852`（对应 [desktop#1142](https://github.com/ora-space/desktop/pull/1142) 与 [desktop#1149](https://github.com/ora-space/desktop/pull/1149)）；已覆盖路径与尚缺缺口按 `Covered`/`Partial`/`Missing` 如实记录。

## Runtime Mutex And Idempotency Prevent Forks During Active Or Interactive Turns

- 风险：若仅在前端隐藏入口而后端不复核，流式回合、未决权限请求或未决提问期间仍可能触发分叉，导致快照截取到半截回合或与运行中状态竞争；连续双击或并发请求可能一次创建多个重复分支；关窗或切换会话中途取消可能污染其他会话状态。
- 前置状态：普通聊天会话 S 分别处于：① 流式回合进行中；② 存在未决权限请求；③ 存在未决用户提问；④ 正在取消结算；另准备空闲源会话连续双击触发编辑/分叉与并发请求、以及创建中途关窗/切换会话。
- 触发：在上述原运行态下调用编辑与分叉接口/点击入口；空闲会话并发提交同一分叉或连续双击；创建中途关闭窗口或切换会话。
- 必须成立：
  - 四种运行态下前端禁用入口，后端在会话锁/actor 内再核验并拒绝创建，不留下会话行或快照文件。
  - 空闲源会话连续双击或并发相同请求时，UI 按钮防重且后端互斥/幂等，至多创建一个分支，不产生重复会话或重复快照。
  - 创建中途关窗或切会话时，当前创建安全取消或完成且释放锁与资源；迟到响应按 `session_id` 丢弃，不写入新选中的会话状态，不丢原草稿。
- 禁止结果：流式、未决权限/提问或取消结算中成功创建分支；双击生成多个分支；关窗/切会话遗留死锁或把结果串入其他会话。
- 决策依据：会话分支与历史编辑决策 D7.1–D7.2，不变量 11。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证四种运行态前后端均拒绝分叉且无残留；验证并发/双击至多创建一个分支；验证中途关窗/切会话释放资源、迟到响应按 `session_id` 丢弃且不丢原草稿。 | `Partial` | [运行中拒绝分支、并发合并至多一个、失败清理与丢弃未接受分支](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L455)。尚缺未决权限/未决提问/取消结算中拒绝分叉、前端禁用入口与双击防重、创建中途关窗/切会话安全取消与迟到响应丢弃的直接断言 |

## Create And First Turn Are Separated With Observable Prompt Acceptance

- 风险：若把创建与首轮揉在一起或把发送前发出的 `TurnStarted` 当作接受点，接受前失败会误留幽灵分支或误切换视图，接受后失败/取消又会误删可能已产生副作用的记录；若创建顺序先写快照 `Meta` 再调 `session/new`，`Meta.agentSessionId` 尚不存在会写入无效值；若所有瞬时错误无界重试或失败留下草稿、创建前崩溃不清理临时产物，会破坏原子性与可恢复性；单独分叉若自动发 prompt 会违背语义。
- 前置状态：普通聊天会话 S（含多轮历史）；可注入故障的 provider 适配层支持：`session/new` 瞬时失败后成功、`session/new` 确定性失败、ACP `session/prompt` 发送前失败、发送成功返回 `PromptAccepted` 后立即返回错误或用户取消；另准备创建中途崩溃遗留的派生暂存文件与带 pending 标记的快照，以及有可见行的带标记快照、无标记的已提交历史、数据库被移走或恢复旧备份、可见会话集合读取失败等启动场景。
- 触发：分别执行「从第 k 轮后创建分支」与「编辑第 k 轮并重新生成」；在创建各阶段注入失败、超时、取消与瞬时错误，并在崩溃或数据库状态变化后启动后端；观察 `PromptSessionEvent`、会话行、子文件写入顺序、视图切换与编辑框状态。
- 必须成立：
  - 创建阶段按序执行：校验锚点 → `session/new` 获取新 `agent_session_id` → 写入子会话快照（首条 `seq: 0` `Meta` 含新 `agent_session_id`）→ 持久化 SQLite 子会话行与来源区间；单独分叉不发送任何 prompt，成功后切换视图并保留，失败则原子清理不留草稿。
  - 编辑重发在创建阶段完成后再发送首轮消息；`TurnStarted` 不用于判定接受，只有收到后端 `PromptAccepted { turn_id, user_message_seq, handoff_settled }` 才视为创建成功并触发切换视图，轮次结束由 `Completed.turn_ended_seq` 给出稳定 `TurnEnded.seq`；不写历史的 `SessionUpdate` 无 `seq`。
  - 接受前明确失败/超时/取消：有 actor 时，只有空闲且尚未接受 prompt 才允许丢弃，即便失败的 prompt 已写入历史。无 actor 时，只有历史可读且无子会话自身活动才允许丢弃。清理后留在原视图并恢复编辑文字和附件。
  - 接受后失败或用户取消：切换视图并保留分支，按普通失败/取消轮次记录 `TurnEnded`，不删除分支。
  - 仅对确认未生效的瞬时错误（如 `session/new` 临时失败）做有界自动重试（最多 2 次短退避）；确定性错误不重试。
  - 启动清理回收派生的暂存文件，以及带 pending 标记且没有可见会话行的未完成快照。
  - 保留有可见会话行的快照及无标记的正式历史。数据库丢失或恢复旧备份后仍保留无标记的已提交历史。可见会话集合读取失败时跳过清理。已提交快照若仍带标记且可见行缺失，适用 D7.2 的已知限制。
- 禁止结果：把 `TurnStarted` 当作请求接受信号；在 `session/new` 返回前写 `Meta` 导致 `agentSessionId` 缺失/错误；单独分叉自动发送 prompt；确认允许丢弃的分支清理后仍残留会话/文件，或接受前失败就切换视图；接受后失败/取消删除分支；编辑框恢复时丢失用户编辑文字或附件；无限重试；启动清理遗漏可识别的中断产物、误删仍有可见会话行的快照或无标记历史，或在读取可见会话集合失败时删除任何产物。
- 决策依据：会话分支与历史编辑决策 D3.1、D5.1–D5.2、D5.5、D7.2，不变量 3、8。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证创建顺序（`session/new` → 含 `agentSessionId` 的 `Meta` 快照 → 持久化会话行与来源区间）及单独分叉不发 prompt；验证 `PromptAccepted`/`Completed.turn_ended_seq` 接受点、接受前清理恢复编辑框、接受后保留分支、有界重试与创建中途崩溃后清理残留。 | `Partial` | [创建失败清理、并发互斥与未接受分支丢弃](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L455)；[创建期间来源绑定变化拒绝](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L567)；[拒绝无效来源 Meta](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L630)；[兼容来源 schema 1](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L741)；[PromptAccepted 与 turnEndedSeq 锚点](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/chat/tests/session-branch.test.ts#L66)；[pending 标记与提交后清除/删除清理](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/history/src/branch_tests.rs#L481)；[启动清理中断分支产物并保留已提交快照](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/backend/src/session_history_tests.rs#L141)。尚缺瞬时 `session/new` 失败后重试成功的直接断言、编辑重发以 `PromptAccepted` 切换视图/接受前恢复编辑框/接受后保留分支的前端流程用例。交付不明与未覆盖的崩溃窗口见 ADR D5.4、D7.2 |
| 验证启动清理保留有可见会话行的快照及无标记历史（含数据库被移走或恢复旧备份后的较新历史），以及可见会话集合读取失败时跳过所有清理。 | `Covered` | [移走数据库后保留无标记历史](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/backend/src/session_history_tests.rs#L263)；[恢复旧数据库后保留较新的无标记历史](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/backend/src/session_history_tests.rs#L295)；[可见会话读取失败时跳过清理](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/backend/src/session_history_tests.rs#L350)；[保留可见及无标记快照，仅回收符合条件的中断产物](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/history/src/cleanup_tests.rs#L30) |

## Branch Handoff Debt Covers Restart Rebuild And Pre Delivery Agent Switch

- 风险：若分支待交付仅靠 `AgentSwitched` 判断，而快照已剥离 `AgentSwitched`，重启、同 Agent 重建、普通 prompt 或交付前切换 Agent 都会漏掉分支转写，导致 Agent 在无前缀上下文下回答；若交付前切换 Agent 误走普通跨 Agent 前言，会错误表述来源并绕过 D6 预算；若空前缀分支误写 `HandoffDelivered` 或因后续需要重建而完全禁止写 `HandoffDelivered`，会混淆干净会话与阻塞重建；若只撤销首轮无输出失败的 `HandoffDelivered`，连续两次无输出失败后重启会把第二次标记当成有效，之后永久缺上文；若哪些结束算失败未定义，会把用户取消误判为失败或把真正失败漏判；若接受后落盘前崩溃重复交付不可预期，或交付不明时自动重发/删除，会导致重复执行或丢副作用记录。
- 前置状态：① 非空前缀分支子会话（无子会话自身生效 `HandoffDelivered`）；② 空前缀编辑第 1 轮分支（来源区间为空）；③ 已记录生效 `HandoffDelivered` 的子分支；④ 请求被接受但写 `HandoffDelivered` 前崩溃的分支；⑤ 接受后 Agent 立即返回错误且 `saw_output == false`（`TurnEnded` 带 `failure`）的分支；⑥ 连续两次携带分支转写均以 `TurnEnded` 带 `failure` 且 `saw_output == false` 结束的分支；⑦ 用户取消但 `TurnEnded` 无 `failure` 的分支；⑧ 交付前切换 Agent 的分支；⑨ 空前缀分支后续发生同 Agent 重建/跨 Agent 切换的分支。
- 触发：分别在重启（`actor_for`/`open_recorder`）、同 Agent 重建（`rebuild_prompt`）、下一轮 prompt（`prompt_for_agent`）、交付前 `switch_session_agent` 下发送消息；检查发给 provider 的实际 `session/prompt` 帧、历史文件与重启行为。
- 必须成立：
  - 非空前缀分支（按 `session_source_ranges` 判断，不按子会话当前历史判断）在子会话自身生效 `HandoffDelivered` 落盘之前：重启恢复、同 Agent 重建、普通发送与交付前切换 Agent 均按分支转写规则处理（`HandoffReason::Branch` 前言、含工作区可能已改动提示、受 D6 字节上限约束）；交付后切换 Agent 或同 Agent 重建按既有跨 Agent/重建规则处理。
  - 交付失效判定适用于**每一次携带分支转写的轮次**，不只首轮：仅当 `TurnEnded` 带 `failure` 且无任何输出（`saw_output == false`，`UserMessageChunk` 与 `TurnEnded` 间无 `AgentMessageChunk`/`ToolCall`/`AgentThoughtChunk` 更新）时，该次 `HandoffDelivered` 视为未生效；**用户取消不算失败**（`TurnEnded` 无 `failure` 时已写入的 `HandoffDelivered` 仍生效）。若连续两次（或多次）携带分支转写的轮次均以无输出失败结束，所有这类 `HandoffDelivered` 均不视为有效；重启后及下一次发送仍按分支转写规则重新交付并校验 D6 预算。直到某次携带分支转写的轮次正常完成或产生输出后，`HandoffDelivered` 生效。
  - 空前缀分支（来源区间无继承前缀）不注入 `<ora_session_handoff>`、**不因分支交付而写 `HandoffDelivered`**，重启后不误判欠转写；若之后发生同 Agent 重建或跨 Agent 切换，仍按既有规则写入恰好一条 `HandoffDelivered`。
  - 已记录生效 `HandoffDelivered` 后，重启与下一条 prompt 不重复注入转写。
  - 若请求已被接受但 `HandoffDelivered` 落盘前崩溃：重启后下一条 prompt 再带一次转写（安全方向，接受该次重复），不静默漏上下文。
  - 交付不明时禁止自动重发用户 prompt，禁止自动删除分支；已持久化的用户消息与记录保留给用户决定。
  - 若某次携带分支转写的轮次接受后无输出失败，该次 `HandoffDelivered` 未生效，重新进入待交付状态；下一次发送按分支转写规则重新校验/收敛预算，仍超限则发送前阻止并提示从更早轮次分叉。
- 禁止结果：重启或同 Agent 重建后非空前缀分支却直接发普通 prompt；交付前换 Agent 使用普通跨 Agent 前言或绕过字节上限；空前缀分支因分支交付写 `HandoffDelivered` 或因后续重组机制被误导为欠分支转写（后续同 Agent 重建/切换仍须按既有规则写 `HandoffDelivered`）；已记录生效 `HandoffDelivered` 仍重复注入；交付不明时自动重发用户 prompt 或自动删除分支；仅撤销首轮失败导致连续两次无输出失败后重启永久缺上文；把用户取消误判为交付失败，或把 `TurnEnded.failure` 误判为已交接。
- 决策依据：会话分支与历史编辑决策 D5.3–D5.6，不变量 9、10。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证非空前缀分支在重启、同 Agent 重建、普通发送与交付前换 Agent 均使用 `HandoffReason::Branch` 并受 D6 约束；验证交付失效判定为 `TurnEnded.failure && !saw_output`（用户取消不算失败）、覆盖每一次携带分支转写的轮次、连续两次无输出失败后重启仍待交付并重发分支转写；验证空前缀不因分支交付写 `HandoffDelivered`（但后续同 Agent 重建/切换按既有规则写入）；验证交付不明不自动重发/删除。 | `Partial` | [重启/交付前换绑/连续无输出失败后仍待交付](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L796)；[交付结算/无输出失败重开/用户取消结算与 damaged 分支](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/history/src/branch_tests.rs#L156)。尚缺同 Agent 重建路径携带分支转写、空前缀分支不因分支交付写 `HandoffDelivered` 及后续重建/切换写一条、交付不明不自动重发/删除的直接断言 |

## Branch Transcript Budget Converges Transparently And Blocks Oversized Sends

- 风险：若分支转写无字节上限，长会话靠后分叉会拼出超大 prompt 导致首字延迟、费用暴涨或上下文超限；若只按渲染结果计量而忽略发送前文本改写（如 `quote_handoff_skill_mentions` 把 `$review` 扩写为 `[skill: review]`），刚好 128 KiB 的块会在发送时超限；若静默截断最早轮次，Agent 无法得知上下文缺失；若截断破坏 UTF-8 多字节字符，文本会损坏；若预算规则误作用到普通跨 Agent 切换或同 Agent 重建，会破坏既有行为变化；若最靠近分叉点的必要内容仍超限时仍发送，则必然失败或超限。
- 前置状态：长会话源码含多轮包含中文/英文/多字节字符、内联图片、工具调用与 thought 的历史；另含带 `$review` 等历史 Skill 引用且渲染接近 128 KiB、经 `quote_handoff_skill_mentions` 改写后超过 128 KiB 的临界用例。分别构造：① 总转写略超 128 KiB 但近端完整轮次可保留；② 近端多轮本身较大需对较早轮次结构收敛；③ 需将更早多轮折叠为范围声明；④ 最近必要轮次单块仍超 128 KiB；⑤ 临界长度历史 Skill 引用改写场景；另准备普通跨 Agent 切换与同 Agent 重建对照场景。
- 触发：分别在分支首条/后续携带分支转写的轮次发送前渲染转写并检查发给 provider 的实际 `session/prompt` 帧前缀块、UI 收敛提示与超限阻止行为；执行普通切换/同 Agent 重建对照。
- 必须成立：
  - 分支转写整块（含 `<ora_session_handoff>` 前言、收敛说明与结束标记）在发送前所有改写完成后（含 `quote_handoff_skill_mentions` 等扩写）的最终 UTF-8 字节数不超过 128 KiB；实际发给 provider 的 ACP 帧中该块字节数亦 ≤ 128 KiB；已知模型容量更小时只收紧不突破。
  - 优先保留分叉点附近最近完整轮次（完整可见文本 + 工具名/状态）；超出预算时对较早轮次执行可解释结构化收敛（保留用户前缀并在 UTF-8 字符边界截断省略、省略助手正文显式标注、工具仅名称/状态），仍超限则折叠更早连续轮次为范围声明（标明省略回合范围）。
  - 转写向 Agent 说明完整保留、摘要收敛与省略的轮次范围。截断不破坏 UTF-8 字符。用户可见的收敛说明未实现，见 M3。
  - 若最靠近分叉点必要轮次经发送前改写后仍超过硬限，发送前阻止请求，保留编辑框文字与附件，并提示从更早轮次分叉或精简内容。
  - 普通跨 Agent 切换与同 Agent 重建的转写行为不受本预算规则影响。
- 禁止结果：分支转写超过 128 KiB 硬限仍发送；仅按渲染文本计量未计入发送前改写导致实际发送的转写块超限；向 Agent 静默截断且无范围说明；UTF-8 字符被截断成乱码；超限时清空用户编辑框或自动发送未经验证的截断转写；改变普通切换/同 Agent 重建转写行为。
- 决策依据：会话分支与历史编辑决策 D6，不变量 10。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证满载/分级收敛与透明范围说明、UTF-8 字符边界安全、超限发送前阻止并保留输入；验证临界历史 Skill 引用经 `quote_handoff_skill_mentions` 改写后实际 ACP `session/prompt` 请求中的转写文本块 ≤ 128 KiB；验证普通跨 Agent 切换与同 Agent 重建不受影响。 | `Partial` | [分级收敛/显式范围/超限拒绝](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/history/src/branch_tests.rs#L406)；[发送前 Skill 改写收敛](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/history/src/branch_tests.rs#L436)；[实际 ACP 请求中的转写文本块 ≤ 128 KiB 且含收敛说明](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L2015)。尚缺多字节 UTF-8 字符边界、超限发送前阻止并保留输入及普通切换/重建对照的直接断言 |

## Workspace Confirmation And Large Repo Background Check Do Not Block UI

- 风险：首期不回滚工作区文件，若分叉点之后原会话改动过文件却不在创建前确认并向 Agent 提示，用户会误以为文件被回滚；若每次无条件强弹窗打断用户体验差；若非 Git 工作区仍尝试判断 dirty 或把 Git dirty 检查放在 UI 同步路径，会在十万级文件 monorepo 上造成数秒卡顿或超时误判；若工作区检查超时被当作干净，会静默漏掉不回滚提示。
- 前置状态：① Git 仓库存在未提交改动（dirty）且分叉点后无工具调用；② Git 仓库干净但分叉点之后存在工具调用；③ 非 Git 工作区，分叉点后有/无工具调用；④ 干净且无后续工具调用；⑤ 十万级文件超大仓（dirty 检查注入超时，返回缓慢）；⑥ 数十 MiB 长历史前缀文件。
- 触发：在上述场景下发起创建普通分支（`after_turn`）与编辑重发，观察确认弹窗、后台任务、UI 响应延迟、超时提示与发给 Agent 的转写提示。
- 必须成立：
  - Git dirty 或分叉点之后存在工具调用时（两者任一），创建前给出一次确认，明确告知文件不会回滚、Agent 在当前文件状态继续且后续工具操作仍可能改动文件；干净且无后续调用时不打断。
  - 非 Git 工作区仅按分叉点后是否含工具调用判断，不尝试读取 Git dirty。
  - dirty 检查在后台异步执行且限时（超时上限 ≤ 2 秒），禁止在 UI 主线程或同步路径扫描工作区；超时或无法判定时标为「工作区状态未知」并如实提示/确认，不按干净放行。
  - 十万级文件大仓下风险检查不阻塞 UI 主线程。快照读写在后端持全局生命周期锁同步处理，大历史会让其他会话的发送、加载和停止等待（D7.4）。
  - 分支转写前言明确提示工作区可能已含后续改动、请以实际文件现状为准。
- 禁止结果：无条件每次强弹窗；非 Git 工作区错误按 dirty 处理或阻塞；UI 线程同步执行全仓 dirty 扫描；超时静默当作干净；不提示不回滚文件；超大仓风险检查阻塞 UI 主线程。
- 决策依据：会话分支与历史编辑决策 D4.2、D7.3–D7.4，不变量 7、11。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证 Git dirty/分叉点后有工具调用的一次确认、非 Git 仅按工具调用、后台限时 ≤2s dirty 检查且超时标「工作区状态未知」、十万级文件大仓风险检查无主线程阻塞。 | `Partial` | [后端风险检查覆盖 NotGit/Clean/Dirty、分叉点后工具调用与一次确认判定](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/agent-runtime/src/restored_sessions/branch_tests.rs#L924)。尚缺 2s 超时/未知状态、十万级文件大仓无主线程阻塞、条件确认对话框与转写工作区提示（`branch-risk-dialog` 无组件测试）的直接证据。快照同步持锁是已知并发限制 |

## Branch Inherits And Locks Source Title

- 风险：分支创建时不沿用来源会话标题，或未以锁定状态启动标题获取，Agent 会根据带 `<ora_session_handoff>` 转写的首条 prompt 生成或覆盖子会话标题；若锁定后连用户手动重命名也禁止，会降低可用性。
- 前置状态：① 来源会话（`parent_session_id` 或直接来源会话）已持久化非空 `title`；② 来源会话 `title` 为空；③ 带分支转写的首条 prompt 会使未锁定标题生成器产出不同标题；④ 子分支创建完成后用户手动重命名。
- 触发：通过编辑与轮后分叉分别创建子分支，发送携带分支转写的首条 prompt，观察子会话初始标题与 `TitleAcquisition::locked()` 行为；随后用户手动重命名。
- 必须成立：
  - 子分支沿用来源会话已持久化的 `title`（为空则保持为空），不以默认或首条 prompt 生成标题。
  - 标题获取以 `TitleAcquisition::locked()` 启动，Agent 首条带 `<ora_session_handoff>` 转写的 prompt 不会生成或覆盖标题。
  - 用户仍可手动重命名并持久化。
- 禁止结果：分支丢失来源标题；锁定失效导致 Agent 根据转写内容自动生成/改写标题；锁定导致用户手动重命名失败。
- 决策依据：会话分支与历史编辑决策 D5.7，不变量 13。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证非空/空来源标题原样沿用、`TitleAcquisition::locked()` 阻止 Agent 按分支转写生成或覆盖标题、用户手动重命名仍可用。 | `Missing` | 无分支路径直接证据（现有 `rename_persists_a_trimmed_title` 只覆盖普通会话重命名），尚缺分支创建沿用来源标题、`TitleAcquisition::locked()` 保护与分支后手动重命名的直接用例 |
