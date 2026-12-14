---
status: implemented
---

# 同 Agent 重建绑定提交后复用 AgentSwitched 与 HandoffDelivered 写入历史

当运行时因 `session/load` 不支持、加载失败或陈旧恢复重试而在同一 Agent 下重建 provider 会话，并在首条结算交接的 prompt 被接受后提交新绑定（`commit_rebuilt_binding`）时（该 prompt 不一定携带转写，例如没有可转写历史的空历史，见 D1.1），仅在 `sessions` 行更新成功后，向会话历史 JSONL 追加 `AgentSwitched { from: agent_ref, to: agent_ref, agent_session_id }`，并紧接着写入恰好一条 `HandoffDelivered { agent_session_id }`。跨 Agent 切换后未发 prompt 即重启再触发重建的路径（原欠账为 `Recorded`）同样只写一条 `HandoffDelivered`，顺带消除无前驱绑定段的悬空交付记录。

本决策处于 `implemented`：依据 [circus#1907](https://github.com/ora-space/circus/issues/1907) owner 结论（方案 B）定稿为 `approved`（[specs#415](https://github.com/ora-space/specs/pull/415)），由 [circus#1914](https://github.com/ora-space/circus/issues/1914) 运行 2 在 `ora-space/desktop` 实现（[desktop#931](https://github.com/ora-space/desktop/pull/931)，经 owner 两轮检视通过），运行 3 按最终实现同步本 ADR 并回填[核心用例](../../../../../test-cases/desktop/core/agent/session/rebuilt-binding-history.md)的固定提交直接证据。

- **涉及**：`ora-agent-runtime`（`attach.rs` 重建提交与 `actor_prompt.rs` 交接结算）、`ora-history`（`handoff.rs` 交接原因与同 Agent 重建转写表述、`record.rs` 注释）、会话诊断与原生会话归属的回归验证，以及 `docs/agents/session-history*.md`、`docs/agents/agent-runtime{,.zh}.md`、`crates/history/README.md`。
- **兼容边界**：`SCHEMA_VERSION` 保持 `2`，不新增 `HistoryRecord` 变体，不改写既有 JSONL，不新增数据库表或迁移；升级前因多次重建或重建后切换而已丢失的旧绑定不追补、不伪造；既有绑定投影与[长历史流式绑定投影](20261211-streaming-binding-history-projection.md)的白名单（`Meta`、`AgentSwitched`、`Gap`）无需协议改动即可直接处理。
- **不涉及**：不改变 `session/load` 触发重建的条件、不改变崩溃窗口内未落盘绑定的既有降级语义、不改变前端诊断面板结构（前端不按 `agentSwitched` 特殊渲染）。

## 背景

在现有实现中，持久化绑定有 3 处生产写入口：建会话时写 `Meta`、跨 Agent 切换时写 `AgentSwitched`，而同 Agent 重建（`commit_rebuilt_binding`）仅调用 `update_session_binding` 覆盖 `sessions` 当前行、不写历史 JSONL。

单次重建后，初始 ID 仍在 `Meta`、新 ID 在 `sessions` 当前行，尚未丢 ID，但诊断面板会把当前段长期显示为时间未知的 `live` 段。一旦同一会话经历**连续两次及以上同 Agent 重建**，或**重建后再做跨 Agent 切换**，被覆盖掉的中间 `agent_session_id` 会从 SQLite 与 JSONL 中彻底消失：

1. [原生会话浏览器根决策](../native-session/0-read-only-native-session-browser.md) D5 明确将「含 Agent 切换、会话轮换后被替换的旧 id」列为 Ora 归属事实；缺失中间旧 ID 会导致归属投影仍返回 `Readable` / `complete = true`，从而将该 Ora 自建原生会话误标为 `origin: "external"` 并放行 CLI 恢复命令。
2. [会话身份、绑定历史与统一诊断根决策](0-session-identity-bindings-and-diagnostics.md) D2 接受的是崩溃窗口里从未落盘的绑定缺口，而同 Agent 重建是正常运行时路径，不应持续制造历史缺口。
3. 当会话先跨 Agent 切换（写 `AgentSwitched(A→B, id-2)`，欠账 `Recorded`）、未发 prompt 即重启、首条 prompt 因 `session/load(id-2)` 失败而重建为 `B/id-3` 时，现状会在 JSONL 中写出无前驱绑定段的悬空 `HandoffDelivered(id-3)`。

## 继承与修改

| 前序决策 | 处理 | 当前规则 |
| --- | --- | --- |
| [会话身份、绑定历史与统一诊断](0-session-identity-bindings-and-diagnostics.md) D1 | 继承，不变 | Ora 会话身份稳定；相同插件在不同时间再次绑定保留为独立段，不按插件或 ID 合并 |
| 同上 D2（`AgentSwitched` 语义与绑定历史来源） | **修改** | 改为本 ADR D1、D2：`AgentSwitched` 从仅记录跨 Agent 切换扩展到同 Agent 重建（`from == to`）；同 Agent 重建提交成功后落盘为带记录时间的历史段，不再仅存于 `sessions` 当前行。崩溃窗口未落盘与升级前已丢失的旧绑定仍不伪造、不追补，由 `live` 段表达已知当前事实 |
| 同上 D3–D5 与「不新建绑定持久化账本」 | 继承，不变 | 专用查询、暴露边界、诊断面板与工作流索引不变；继续以 JSONL 与 `sessions` 行为唯一事实来源 |
| [长历史流式绑定投影](20261211-streaming-binding-history-projection.md) D1–D4 | 继承，不变 | 流式白名单（`Meta`/`AgentSwitched`/`Gap`）与 `last.agent_ref == switch.from` 链校验直接覆盖 `from == to`；D4「进程内缓存只存历史文件解析结果、当前绑定与 `live` 段每次从 `sessions` 行读取」保持不变，继续兜底崩溃窗口与升级前遗留会话 |
| [原生会话浏览器根决策](../native-session/0-read-only-native-session-browser.md) D5 | 继承，不变 | 归属投影继续单向只读消费当前绑定与历史段；本决策补齐同 Agent 重建轮换出的旧 ID 并纳入 D5 归属事实，沿用 D5 现有前提与优先级（已由登记绑定证明的判 `origin: "ora"`，未登记绑定按 `nativeSessionId` 收窄阻止恢复并对未由其他登记绑定证明的标 `origin: "unknown"`） |
| [共享 Agent Runtime 根决策](../../../../node/agent-runtime/0-shared-agent-runtime-crate-hosted-by-node.md)（JSONL 格式兼容边界） | 继承，不变 | `SCHEMA_VERSION` 保持 `2`，不新增 `HistoryRecord` 变体，不改写本地文件布局 |

术语见[共享词汇表](../../../../../domain/glossary.md#agent-conversation)。

## 决策

### D1：在 `update_session_binding` 成功后追加 `AgentSwitched { from == to }` 与恰好一条 `HandoffDelivered`

1. **提交前提与写入顺序**：同 Agent 重建后的绑定仍延迟至**首条结算交接的 prompt**（`AgentPrompt.settles_handoff == true`）被 provider 接受时提交，**不以「是否携带转写」为前提**：现有实现里 `rebuild_prompt` 与 `prompt_for_agent` 在 `render_handoff` 返回 `None`（没有可转写的历史，例如会话从未发过 prompt）时仍返回 `settles_handoff: true` 且 `prefix_len: 0`，这类 prompt 被接受同样结算交接并提交重建绑定；只有历史读取失败（`rebuild_prompt` 返回 `None`、`prompt_for_agent` 返回 `settles_handoff: false`）时本条 prompt 不结算、绑定不提交。提交时先执行 `update_session_binding` 更新 SQLite `sessions` 行；**仅当数据库更新成功后**，按序向会话历史 JSONL 追加：
   - 第一条：`HistoryRecord::AgentSwitched(AgentSwitch { from: agent_ref, to: agent_ref, agent_session_id })`；
   - 第二条：紧接着写入**恰好一条** `HistoryRecord::HandoffDelivered { agent_session_id }`。
2. **写库失败不写历史**：若 `update_session_binding` 返回错误，不得追加 `AgentSwitched` 或 `HandoffDelivered`，维持既有行为（重建绑定留在内存中，并保留清理守卫），避免 JSONL 记载数据库从未提交的绑定。
3. **跨 Agent 切换后重启再重建（原欠账 `Recorded`）**：当会话在跨 Agent 切换后尚未交付转写即重启，并在首条 prompt 时触发同 Agent 重建（原 `HandoffDebt::Recorded`）时，提交重建绑定先追加 `AgentSwitched { from: B, to: B, agent_session_id: id-3 }`，随后**只写一条** `HandoffDelivered { agent_session_id: id-3 }`（不分别因重建与原 `Recorded` 欠账写两条）。该交付记录同时结清本轮重建与前序跨 Agent 切换的交接欠账，并消除无前驱绑定段的悬空 `HandoffDelivered`。
4. **JSONL 写入失败与两行间崩溃的安全方向**：
   - 追加 `AgentSwitched` 或 `HandoffDelivered` 失败时，沿用既有历史降级规则（`settle_record` 标记 `HistoryState::Degraded`，当前已接受的回合继续完成，后续 prompt 阻断直至恢复历史并写 `Gap`）。
   - 若进程恰好在写入 `AgentSwitched` 之后、写入 `HandoffDelivered` 之前崩溃（或第二行写入失败），JSONL 尾部会保留未配对的 `AgentSwitched`。重启后 `binding_needs_handoff` 将判定仍欠交接（返回 `true`），使下条 prompt 安全地多注入一次历史转写并在接受后补写 `HandoffDelivered`，而不是静默漏掉上下文。
   - 若进程在 `update_session_binding` 成功之后、写入 `AgentSwitched` 之前崩溃，则 SQLite 持有新绑定而 JSONL 尚未记录，沿用会话根 ADR D2 的 `live` 段兜底语义。

为什么：`binding_needs_handoff` 通过逆序扫描「最近一条 `AgentSwitched` 与 `HandoffDelivered` 谁更晚」判定是否欠交接。如果重建只写 `AgentSwitched` 而不写 `HandoffDelivered`，重启后会把已交付转写的重建会话误判为未交付；而配对写一条 `HandoffDelivered` 既保证正常路径下新旧版本的 `binding_needs_handoff` 均为 `false`，又在两行间崩溃时自动落在「多注入一次转写」的安全方向上。

### D2：复用既有 `AgentSwitched`（`from == to`），保持 `SCHEMA_VERSION = 2` 与向后兼容

1. **格式不变**：复用既有 `HistoryRecord::AgentSwitched(AgentSwitch)` 变体，`from` 与 `to` 均写入当前完整 `AgentRef`，`agent_session_id` 写入重建后的新 provider session id；`SCHEMA_VERSION` 维持 `2`，不引入新的 `HistoryRecord` 变体。
2. **投影链与历史兼容**：
   - `crates/backend/src/session/bindings.rs` 的链校验只要求前一段的 `agent_ref == switch.from`，天然接受 `from == to`，将其投影为独立历史段（保留各自 `seq` 与记录时间 `at`，不与前一段合并）。
   - 升级前已经历过未记录重建的历史文件（例如 `Meta(A, id-1)`，SQLite 曾先后覆盖为未记录的 `A/id-2`，升级后再重建为 `A/id-3` 并写入 `AgentSwitched(A→A, id-3)`），其最后已验证历史段仍为 `A == switch.from`，链校验继续返回 `Readable`。
   - 升级前已因覆盖而丢失的旧 ID 不追补、不伪造；`ora-history` 既有读取端、回放端、Node Thread 透传及长历史流式白名单均零破坏兼容。

为什么：`HistoryRecord` 使用 `#[serde(tag = "type")]` 且无未知变体兜底，引入新变体无论是否提升 `SCHEMA_VERSION` 都会破坏旧版读取或与「不改写既有 v2 `Meta`」冲突；复用 `AgentSwitched` 在零 schema 变更的前提下满足全部诊断与 D5 归属需求。

### D3：`render_handoff` 区分同 Agent 重建与跨 Agent 切换的转写表述（前言与回合内注释）

当 `ora-history` 的 `render_handoff` / `collect_turns` 构造交接转写文本时，同 Agent 重建与跨 Agent 切换必须给出不同表述。回合内注释与转写前言是两个独立的表述点，依据各自独立：

1. **回合内注释（D3.1）**：`collect_turns` 遇到 `AgentSwitched` 时，`from == to` **不得**生成「对话从 Agent X 切换到 Agent X（`The conversation moved from X to X at this point.`）」这类误导性注释，改为准确说明同一 Agent 在此处重建了 provider 会话（`The provider session was rebuilt under <agent> at this point.`）；跨 Agent 切换（`from != to`）仍保持原有切换提示。

   为什么：回合内注释逐段陈述「历史记录里这里发生了什么」，只依据该条 `AgentSwitched` 记录本身。`from == to` 记录的事实是同 Agent 重建而非 Agent 变更，「moved from X to X」向接收转写的 Agent 陈述了错误事实，会让它误解会话归属；注释不涉及本次交付的原因，也不需要调用方额外告知。

2. **转写前言（D3.2）**：前言按调用方传入的交接原因（`HandoffReason`）选择，区分两类交接：
   - **普通跨 Agent 切换与 D1.3 `Recorded` 路径**（`HandoffReason::CrossAgentSwitch`）：保留跨 Agent 前言「`This conversation was previously handled by a different coding agent`」，并按 `previous_agent`（最近一条 `AgentSwitched.from`，否则 `Meta.agent_ref`）附上产出方。特别是 D1.3 的组合路径（会话先从 A 切到 B，交付前重启，再触发同 Agent 重建 B→B），未结清的交接欠账仍来自跨 Agent 切换、转写记录的是 A 的工作，B→B 只说明本次 provider 会话被重建，**这条路径仍保留跨 Agent 的前言**，不得把 A 的工作归给接收方 B。
   - **非跨 Agent 欠账的同 Agent 重建**（`HandoffReason::SameAgentRebuild`，例如首次或后续 `Ephemeral` 重建、陈旧 `session/load` 重试重建，或 D1.4 未配对 `AgentSwitched { from == to }` 崩溃重启恢复）：**不得**声称对话由「另一个不同的 coding agent（`previously handled by a different coding agent`）」处理，也**不得**把整份转写归给接收方（早期已结清的跨 Agent 回合可能仍在同一份转写里）；前言只说明当前 provider 会话已重建、下面是此前的对话记录（`The current provider session was rebuilt.`）。
   - **原因由调用方告知，不由历史推断**：同 Agent 重建的转写在本次 `AgentSwitched { from == to }` 写入之前渲染（重建 prompt 按提交前的 `durable_bytes` 截止读取历史），历史里还没有本次重建记录（且历史中也可能留有更早之前已结清的跨 Agent `AgentSwitched`），仅凭历史中的 `AgentSwitched` 或其 `from` 与接收方是否相同来推断必然误判。`ora-history` 提供 `pending_handoff_reason`：最后一条 `HandoffDelivered` 之后仍有未结清 `from != to` 切换的为跨 Agent 交接（即使其后还有未配对的同 Agent 重建），其余未配对 `from == to` 的为同 Agent 重建；运行时按欠账类型传入原因（`Ephemeral` 重建为同 Agent 重建，`Recorded` 欠账沿用其记录的交接原因）。

   为什么：前言声明的是「这份转写是谁的工作、为何交给你」，依据是本次交接的原因而不是历史里的某条记录。同 Agent 重建时「previously handled by a different coding agent」是错误事实；而若在重建前言里笼统把整份转写归给接收方，又会在 D1.3（A 切到 B 后交付前重启再重建 B→B）或历史含更早已结清跨 Agent 切换时把别人的工作错归给当前 Agent。只修 D3.1 的回合内注释不能替代本条：接收方仍会读到错误前言（`actor_prompt.rs` 结算交接处的注释也把「前言声明工作属于另一个 Agent」当作不重复注入的理由）。

## 不变量

1. 同 Agent 重建仅在首条结算交接的 prompt（`settles_handoff == true`）被接受且 `update_session_binding` 持久化成功后才向 JSONL 追加 `AgentSwitched { from == to }` 与恰好一条 `HandoffDelivered`；重建所需的历史读取失败时，本条 prompt 不结算交接，SQLite 仍指向旧绑定，JSONL 不追加本次重建的 `AgentSwitched` 与 `HandoffDelivered`；数据库更新失败时两者亦不写入。
2. 单次同 Agent 重建、连续两次及以上同 Agent 重建、同 Agent 重建后再跨 Agent 切换三种路径下，诊断面板均展示完整的有序绑定段；原生会话浏览器继续按[原生会话浏览器根决策](../native-session/0-read-only-native-session-browser.md) D5 的前提与现有优先级判定归属：已由登记映射到同一 harness 且核验过 id 等价前提的绑定证明的原生会话（含每个被替换的旧绑定与当前绑定）判为 `origin: "ora"` 并拒绝恢复命令；未登记 `agent_ref` 的绑定按 D5「按 id 收窄的失败关闭」只阻止 `nativeSessionId` 等于其 `agent_session_id` 的原生会话（任一 harness）生成恢复命令，其中没有别的已登记绑定证明归属为 `ora` 的标为 `origin: "unknown"`，已由其他登记绑定证明为 `ora` 的会话仍保持 `origin: "ora"`，均不因补写历史而放行。
3. 跨 Agent 切换后未发 prompt 即重启再触发同 Agent 重建时，JSONL 写入 `AgentSwitched { from == to }` 后紧跟恰好一条 `HandoffDelivered`，既不留下无前驱绑定段的悬空 `HandoffDelivered`，也不重复写入两条 `HandoffDelivered`。
4. `AgentSwitched` 与 `HandoffDelivered` 之间发生崩溃或第二行写失败时，重启后 `binding_needs_handoff` 返回 `true`，下一次 prompt 安全多注入一次转写而不漏交历史上下文。
5. `SCHEMA_VERSION` 保持 `2`，不新增 `HistoryRecord` 变体，不改写既有 JSONL，不追补升级前已丢失的旧绑定；升级前已发生未记录重建的历史在升级后继续重建仍保持 `Readable`。
6. `render_handoff` 在非跨 Agent 欠账的同 Agent 重建时不得声称对话由另一个不同的 Agent 处理：回合内注释不输出「从同一 Agent 切换到同一 Agent」，转写前言只说明当前 provider 会话已重建、下面是此前的对话记录，既不写「`previously handled by a different coding agent`」，也不把整份转写归给接收方；该要求覆盖历史中已有重建记录、历史中还没有本次重建记录（转写在本次 `AgentSwitched { from == to }` 写入之前渲染）以及 D1.4 未配对 `AgentSwitched { from == to }` 崩溃重启恢复。跨 Agent 切换（`from != to`）以及 D1.3 组合路径（A 切到 B、交付前重启、重建 B→B，转写记录的是 A 的工作）仍保留跨 Agent 前言（`from != to` 回合内仍保留切换提示）。

## 为什么不是这些替代方案

| 方案 | 优势与否决理由 |
| --- | --- |
| 保持不补写（方案 A） | 零代码改动、零额外写盘；但与原生会话根 ADR D5 将「会话轮换后被替换的旧 id」列为归属事实相冲突，连续重建或重建后跨 Agent 切换会把中间旧 ID 静默误标为 `external` 并放行恢复命令；同 Agent 重建属于正常运行时路径，不应归为 D2 的崩溃窗口缺口 |
| 新增独立 `HistoryRecord` 变体如 `BindingRebuilt`（方案 C） | 与 `AgentSwitched` 语义彻底分离、无需配对 `HandoffDelivered`；但 `HistoryRecord` 无未知变体兜底，不升版本会导致旧版反序列化失败（`Damaged` / `Incomplete` 触发原生浏览器全局失败关闭），升 `SCHEMA_VERSION = 3` 又无法改写既有 v2 `Meta` 且需同步改造多处校验与流式白名单，兼容性代价过高 |
| 只写 `AgentSwitched { from == to }`，改由 `binding_needs_handoff` 忽略 `from == to` | 少写一行 `HandoffDelivered`；但旧版二进制读取该文件仍会将未配对 `AgentSwitched` 判为欠 handoff，且在「跨 Agent 切换后重启再重建」路径下若不写 `HandoffDelivered` 无法结清前序 `AgentSwitched(A→B)` 的交接欠账 |

## 风险和未解决的问题

1. **升级前历史缺口不可追补**：在本决策生效之前已因连续重建或重建后切换而被覆盖丢失的旧 `agent_session_id` 无法从既有存储恢复，按 D2 保持现状不伪造。
2. **写库与写盘之间的崩溃窗口**：若进程在 `update_session_binding` 提交成功之后、追加 `AgentSwitched` 之前崩溃，该次重建的绑定仍仅存在于 `sessions` 当前行（诊断面板显示为 `live` 段），属于会话根 ADR D2 已接受的崩溃窗口边界。owner 在 [circus#1914](https://github.com/ora-space/circus/issues/1914) 第 1 轮检视结论中确认该窗口不阻塞实现（沿用 D1.4 与本条的既有兜底），是否进一步收口与写入端残行一起在 [circus#1915](https://github.com/ora-space/circus/issues/1915) 评估。
3. **历史写入端的残行拼接（非本决策引入）**：写入端直接在文件尾追加整行，第二行（`HandoffDelivered`）只写入一部分时，下一次追加会与残行拼成一行无效 JSON，读取端按 `Damaged` 丢弃该行，残行与新记录一起丢失；这与 `ora-space/desktop#930` 审查里的撕裂行问题同源。该问题由写入端原有行为导致，不由本 ADR 引入，本 ADR 不改变写入端行为；由 [circus#1915](https://github.com/ora-space/circus/issues/1915) 跟踪。

## 落地顺序

本 ADR 由 [circus#1907](https://github.com/ora-space/circus/issues/1907) 的三个运行交付，核心验证义务与证据见[同 Agent 重建绑定历史核心用例](../../../../../test-cases/desktop/core/agent/session/rebuilt-binding-history.md)：

1. **运行 1（ADR 与核心用例）**：本 ADR 经评审合并为 `approved`（[specs#415](https://github.com/ora-space/specs/pull/415)，[circus#1913](https://github.com/ora-space/circus/issues/1913)），在会话根 ADR 标题下补充 `> 历史决策：` 指针，并登记核心用例（初始证据状态 `Missing`）。
2. **运行 2（Desktop 实现）**：在 `ora-space/desktop` 实现 `commit_rebuilt_binding` / `actor_prompt` 补写逻辑与 `render_handoff` 按 `HandoffReason` 区分的同 Agent 重建表述，补齐核心测试并同步 `docs/agents/session-history.md`、`docs/agents/session-history.zh.md`、`docs/agents/agent-runtime{,.zh}.md` 与 `crates/history/README.md`（[desktop#931](https://github.com/ora-space/desktop/pull/931)，[circus#1914](https://github.com/ora-space/circus/issues/1914)）。合并排在 `ora-space/desktop#930`（长历史流式绑定投影）之后，已在其进程内缓存测试上复核兼容性。
3. **运行 3（Specs 落地）**：本 ADR 转为 `implemented`，按最终实现同步正文（`HandoffReason` 由调用方传入、`pending_handoff_reason` 的判定规则、回合内注释与转写前言的依据分开表述），回填 `rebuilt-binding-history.md` 的固定提交直接证据，并同步会话根 ADR 指针与流式投影 ADR 中对本边界的旧表述。合并顺序：先合产品 PR `desktop#931`，再合本 specs PR；证据已固定于 `desktop#931` 的合并提交 `c050fb47`（owner 两轮检视通过的 head 为 `7d2e03ae`，证据文件在两者上内容完全一致）。
