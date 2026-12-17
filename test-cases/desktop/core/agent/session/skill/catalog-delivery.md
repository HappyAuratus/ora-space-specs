# Skill 会话清单的交付、增量与重置

决策依据：[Skill 按存储路径以会话清单交给 Agent](../../../../../../decisions/desktop/core/agent/session/skill/0-skill-catalog-from-storage-paths.md)
（`implemented`），代表性证据固定于 [desktop#827](https://github.com/ora-space/desktop/pull/827) 合并提交
[`9f3ed63f`](https://github.com/ora-space/desktop/commit/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf)；包目录本身不可读一行另固定于
[desktop#932](https://github.com/ora-space/desktop/pull/932) 的 head 提交
[`7627b2d2`](https://github.com/ora-space/desktop/commit/7627b2d203f33caedc2513869e8d4cf1d360a15f)。

## First Prompt Must Carry The Full Catalog Of Available Skills

### 风险

如果首条 prompt 漏掉某个已安装 Skill、混入 Unavailable 的 Catalog 行，或给出的不是 `SKILL.md` 的绝对路径，
Agent 会不知道这个 Skill 存在，或按失效、相对于 `cwd` 的路径读取，Skill 就悄悄不可用。清单顺序不确定还会让相同
输入产生不同 prompt。此外，整份清单或单个 Skill 读取失败时如果当成空清单或不存在处理，会误发移除增量或固化空基线。

### 前置状态

- Skill Catalog 同时有：本地导入的 Available Skill，两个插件分别提供的同名 Available Skill，以及一个 package
  已缺失的 Unavailable Skill。
- 应用数据目录或 Ora 主目录的路径含空格或非 ASCII 字符（Windows 上可能含 `\\?\` verbatim 前缀）。
- 新建一个交互式聊天 Live Session，另有一个工作流节点会话。

### 触发

两个会话各自发送第一条用户 prompt；另在清单查询失败或单个 `SKILL.md` 不可读时发送 prompt。

### 必须成立

- prompt 带一个 `<available_skills>` 清单块，列出全部 Available Skill，每项包含名称、描述和存储位置下 `SKILL.md` 的原生绝对路径，路径保持原样并剥离 Windows `\\?\` 前缀。
- 两个同名 Skill 各自是一个条目，按路径区分。
- 条目按名称的 ASCII 小写排序，名称相同再按路径排序；相同 Catalog 产生相同的清单块。
- 清单块说明 `SKILL.md` 中的相对路径按其所在目录解析。
- 清单在发送时刻读取，而不是在 `session/new` 时读取。
- Catalog 中没有 Available Skill 时，prompt 不带清单块。
- 工作流节点会话使用同一份清单逻辑。
- 整份清单读取失败（如 DB 查询错误）时，本轮跳过清单注入，且不初始化或提交已告知清单；单个条目 `SKILL.md` 读取失败时，将其标为未知（已告知不移除、未告知不新增），其余可读条目照常注入。

### 禁止结果

- Unavailable 的 Catalog 行进入清单。
- 合并、改名或丢弃同名 Skill，或因同名而阻塞会话。
- 呈现 Workspace 相对路径、物化副本路径，或经转义、缩写的路径。
- 把 Skill 正文放进清单块。
- 清单或单条目读取失败时把失败项当成不存在并误发移除或固化空基线。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 首条 prompt 列出全部 Available Skill 的名称、描述与原生 `SKILL.md` 绝对路径（剥离 `\\?\`），排除 Unavailable 行 | [desktop host 解析与排除破损包](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/backend/src/skill_catalog/tests.rs#L30)、[剥离 `\\?\` 前缀](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/backend/src/skill_catalog/tests.rs#L280)、[桌面端 E2E 交付](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82) | `Covered` |
| 同名 Skill 按路径并列，顺序按名称小写再按路径确定 | [`full_catalog_sorts_deterministically_keeps_duplicate_names_and_preserves_native_paths`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog/tests.rs#L38) | `Covered` |
| 含空格或非 ASCII 字符的路径原样呈现 | [`full_catalog_sorts_deterministically_keeps_duplicate_names_and_preserves_native_paths`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog/tests.rs#L38) | `Covered` |
| 清单为空时不带块（发送成功后已告知集合初始化为空） | [`empty_catalog_emits_no_block_and_no_meta`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog/tests.rs#L77)、[`empty_first_turn_emits_delta_on_first_install_and_compaction_resets_to_full_catalog`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1316) | `Covered` |
| 交互式聊天与工作流节点会话的首条 prompt 都带清单 | 交互式桌面 E2E 见 [`skill_catalog.rs`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82)，工作流节点会话见 runtime [`skill_catalog_delivery_deltas_resets_capabilities_and_history_across_live_sessions`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1309)（`start_workflow_node_session`）；工作流桌面端 `workflow_scenarios.rs` 只直接断言 `<required_skills>` | `Partial` |
| 整份清单读取失败跳过本轮且不提交基线；单条目 `SKILL.md` 不可读标为未知且不误发移除 | [DB 读取失败传播](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/backend/src/skill_catalog/tests.rs#L151)、[单条目不可读标未知](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/backend/src/skill_catalog/tests.rs#L179)、[未知路径增量保护](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog/tests.rs#L185)、[runtime 读取失败保持基线](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1326)、[包目录本身不可读标未知](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/backend/src/skill_catalog/tests.rs#L281)（desktop#932，head 提交 [`7627b2d2`](https://github.com/ora-space/desktop/commit/7627b2d203f33caedc2513869e8d4cf1d360a15f)；其余验证义务见 [Skill 包不可读时的可用性](../../../../plugin/category/skill/unknown-availability-for-unreadable-packages.md)） | `Covered` |

### 决策依据

- Skill 会话清单决策 D2、D3、D4：存储位置即交付位置，首条用户 prompt 携带全量清单，以及读取失败保护。
- 不变量 2、3。
- 包目录本身不可读的细粒度区分由 [Skill 包读不了时可用性为 Unknown](../../../../../../decisions/desktop/plugin/category/skill/20261211-unknown-availability-for-unreadable-packages.md) 决定。

## Later Prompts Must Carry Only Path Deltas

### 风险

如果会话中途的安装、卸载、升级不告诉 Agent，它会继续用已删除的路径，或不知道新 Skill。反过来，如果每条 prompt
都重发全量，或者路径没变也发通知，prompt 前缀每轮都在变，Agent 侧的 prompt cache 失效，并白白消耗 token。

### 前置状态

- 一个 Live Session 已经在首条 prompt 中收到全量清单（或空首轮后初始化为空集合）。
- 随后依次发生：安装一个本地 Skill；只改某个本地 Skill 的内容和描述，不改名；把一个插件从 1.0.0 升级到 1.1.0；
  卸载另一个插件；本地 Skill 改名。

### 触发

每次变化后发送下一条用户 prompt；另有一次在没有任何变化的情况下发送。

### 必须成立

- 新增路径：`<available_skills_update>` 增量块列出新增条目的名称、描述和路径。
- 移除路径：增量块列出移除条目的名称和路径，并说明它们已不可用。
- 插件升级与本地 Skill 改名：同一个增量块同时列出旧路径的移除和新路径的新增。
- 路径集合不变（包括只改内容、描述或名称而路径不变）时，prompt 不带任何清单块。
- prompt 请求发给 Agent 之后，已告知清单才更新；prompt 在进入 Agent 前失败时不更新，下一次发送重新比较，增量
  不丢失。
- 首条全量之后各次增量累积得到的路径集合，等于最近一次发送时的当前清单路径集合。

### 禁止结果

- 会话中途重发全量清单。
- 路径不变时发出增量。
- 以 Skill ID 比较，导致插件升级后版本目录变化而没有通知。
- 一次失败的发送吞掉增量，使后续 prompt 不再告知该变化。
- 为了告知 Skill 变化而 reload 会话或重启 Agent。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 新增、移除与升级（同时有移除和新增）分别产生对应的 `<available_skills_update>` 增量块 | [`delta_tracks_path_identity_across_unchanged_add_remove_and_upgrade`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog/tests.rs#L88)、[`skill_catalog_delivery_deltas_resets_capabilities_and_history_across_live_sessions`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1309)、[`empty_first_turn_emits_delta_on_first_install_and_compaction_resets_to_full_catalog`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1316)、[`desktop_session_delivers_storage_path_catalog_deltas_and_leaves_workspace_untouched`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82) | `Covered` |
| 路径集合不变时不带清单块 | [`delta_tracks_path_identity_across_unchanged_add_remove_and_upgrade`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog/tests.rs#L88)、[`desktop_session_delivers_storage_path_catalog_deltas_and_leaves_workspace_untouched`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82) | `Covered` |
| 进入 Agent 前失败的 prompt 不更新已告知清单，下一次发送补发增量 | [`skill_catalog_delivery_deltas_resets_capabilities_and_history_across_live_sessions`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1309)（`commit_admission` 拒绝后下轮补发增量）、[`stale_load_prompt_failure_rebuilds_and_resends_full_catalog`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1662) | `Covered` |
| 多次变化后累积路径集合与当前清单一致 | [`delta_tracks_path_identity_across_unchanged_add_remove_and_upgrade`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog/tests.rs#L88)、[`skill_catalog_delivery_deltas_resets_capabilities_and_history_across_live_sessions`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1309) | `Covered` |

### 决策依据

- Skill 会话清单决策 D2（以 `SKILL.md` 路径为条目身份）、D4（增量）、D7（不 reload、不重启）。
- 不变量 3、4、7。

## Lost Notification Records Must Resend The Full Catalog

### 风险

已告知清单只在内存。Live Session actor 重建后如果仍按增量发送，或 Agent 压缩上下文后清单已不在其中，Agent 手里
就没有可用的 Skill 列表。反过来，如果同一 actor 内为 MCP refresh 做的 `session/load` 也触发重发，会白白打破
prompt cache。

### 前置状态

- 一个 Live Session 已收到全量清单和至少一次增量。
- Agent 支持 `session/load`，OpenCode 父会话通过 `SessionInfoUpdate` 的 `_meta["opencode/compaction"].status == "completed"` 报告上下文压缩（Claude Code 尚无压缩信号，列为已知限制）。

### 触发

分别发生以下情况，之后发送下一条用户 prompt：

1. 应用重启后冷启动 `session/load`；
2. 停止的 Ora Session 再次打开或 provider session rebuild；
3. OpenCode 父会话报告上下文压缩完成（对照 `started`/`failed` 与子会话压缩）；
4. 同一 Live Session 因 MCP 配置变化完成一次 refresh `session/load`（含回放期间出现的压缩事件）。

### 必须成立

- 情况 1–3：下一条用户 prompt 携带当前全量清单，已告知清单从这份全量重新开始；非完成态或子会话压缩不重置。
- 情况 4：已告知清单保留，下一条 prompt 只按 D4 带增量，没有变化时不带块。
- 已告知清单不写入 Ora Session 或 SQLite。

### 禁止结果

- actor 重建后从持久化数据恢复已告知清单并继续发增量。
- OpenCode 父会话报告压缩完成后仍只发增量。
- MCP refresh 的 `session/load` 或回放期间的事件触发全量重发。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 冷启动 `session/load`、停止重开与 rebuild 后，下一条 prompt 带全量 | [`mark_stopped_and_unload_independently_clear_announced_skills`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/actor.rs#L580)、[`stale_load_prompt_failure_rebuilds_and_resends_full_catalog`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1662)、[`restore_and_rebuild_provider_session_independently_clear_announced_skills`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1669)、[`desktop_session_delivers_storage_path_catalog_deltas_and_leaves_workspace_untouched`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82) | `Covered` |
| OpenCode 父会话报告压缩完成后下一条 prompt 带全量（`started`/`failed`/子会话不重置；Claude Code 尚无压缩信号） | [`empty_first_turn_emits_delta_on_first_install_and_compaction_resets_to_full_catalog`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1316) | `Partial` |
| 同一 actor 内的 MCP refresh `session/load`（含回放期间压缩事件）不清空已告知清单 | [`skill_catalog_delivery_deltas_resets_capabilities_and_history_across_live_sessions`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1309)、[`mcp_refresh_replay_compaction_does_not_reset_announced_skills`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1652) | `Covered` |
| 已告知清单不进入 Ora Session 或 SQLite | [`desktop_session_delivers_storage_path_catalog_deltas_and_leaves_workspace_untouched`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82)、[`skill_catalog_delivery_deltas_resets_capabilities_and_history_across_live_sessions`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1309)（停止或冷重启后必重发全量且只回放用户原文，未将已告知集合写入数据库或历史） | `Covered` |

### 决策依据

- Skill 会话清单决策 D4：已告知清单只在内存，以及重置条件与 OpenCode 压缩信号。
- 不变量 5。

## Catalog Blocks Must Follow A Leading Slash Command And Stay Out Of User Input

### 风险

Agent CLI 只在 prompt 以斜杠命令开头时才把它当作命令。清单块如果插在用户输入的 `/命令` 或（当插件声明接入原生 Skill 时）工作流节点前导的
`/调用名` 前面，命令会被当成普通文本。清单块如果显示成用户消息，用户会看到自己没写过的内容。

### 前置状态

- Catalog 有 Available Skill。
- 一个交互式会话的首条用户输入以 `/review` 开头；另一个会话的首条输入是普通文本。
- 当 Agent 插件声明已接入原生 Skill 时，工作流节点的 prompt 以必需 Skill 的前导 `/调用名` 开头（当前尚无插件消费 `_meta["ora/skillDirectories"]`）。
- 已开始的会话之后发生一次 Skill 安装，下一条用户输入以斜杠命令开头。

### 触发

发送上述 prompt，并在会话历史/界面上查看这些会话的消息。

### 必须成立

- 首个文本块以斜杠命令开头时，该块保持在最前，清单块或增量块紧随其后。
- 首个文本块不以斜杠命令开头时，清单块位于用户内容之前。
- 增量块遵循同样的位置规则。
- 界面不把清单块或增量块显示为用户输入的一部分。

### 禁止结果

- 清单块或增量块出现在前导斜杠命令之前。
- 把清单块并入用户输入的文本块，改变用户原文。
- 在用户消息中显示清单内容。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 前导斜杠命令块保持在最前，清单块紧随其后；否则清单块在用户内容之前 | [`catalog_block_follows_leading_slash_command_and_precedes_ordinary_prompt`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog/tests.rs#L275)、[`skill_catalog_delivery_deltas_resets_capabilities_and_history_across_live_sessions`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1309) | `Covered` |
| 声明原生 Skill 时工作流节点前导 `/调用名` 后的块顺序同样成立 | runtime 文本块顺序由 [`skill_catalog_delivery_deltas_resets_capabilities_and_history_across_live_sessions`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1309)（`start_workflow_node_session`）覆盖；尚无声明原生 Skill 的工作流插件端到端用例（待 `ora-space/circus#1511`） | `Partial` |
| 增量块遵循相同位置规则 | [`catalog_block_follows_leading_slash_command_and_precedes_ordinary_prompt`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog/tests.rs#L275)、[`desktop_session_delivers_storage_path_catalog_deltas_and_leaves_workspace_untouched`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82)（Turn 3） | `Covered` |
| 界面不把清单块显示为用户输入 | [`desktop_session_delivers_storage_path_catalog_deltas_and_leaves_workspace_untouched`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82) 与 [`skill_catalog_delivery_deltas_resets_capabilities_and_history_across_live_sessions`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1309) 已证明 `session/load` 回放的用户消息不含清单块；前端消息列表未单测 `<available_skills>` 过滤 | `Partial` |

### 决策依据

- Skill 会话清单决策 D3 规则 1、2，D4 位置规则，D8 第 5 条。
- 不变量 6。

## Skill Delivery Must Not Write Into Workspaces Or Gate Prompts

### 风险

如果新方案仍向 Workspace 写入 Skill 目录、标记或 Git exclude，Windows 上的链接、junction 和句柄问题，以及副本
过期问题都会回来。如果发送仍等待某种 Skill 就绪状态，退役门禁后会话可能永远发不出去。

### 前置状态

- 存在项目 Workspace 与工作流 worktree。
- Skill 依次被导入、更新、改名、卸载，插件被安装、升级、卸载。

### 触发

在这些变化前后和过程中建立会话并发送 prompt。

### 必须成立

- 整个过程中 Workspace 与 worktree 的文件集合不因 Skill 而变化。
- 发送 prompt 不读取任何 Skill 就绪状态，不等待 Skill 同步；前端没有 Skill 同步门禁、冲突横幅或恢复入口。带有选中 Skill 的
  消息在发送前校验选中项，由[聊天中选中的 Skill 交给 Agent](chat-selected-skill.md#an-unusable-pick-must-refuse-the-whole-message)承接。
- Skill 变化不占用 Agent Session Barrier，不重启 Agent，不 reload 任何会话，也不打断进行中的 turn。

### 禁止结果

- 在 Workspace 中创建、复制、链接或修改 Skill 目录、`.ora-managed.json` 或 Git exclude。
- 等待 Skill 同步或就绪而阻止、延迟发送；因消息没有选中的 Skill 的状态拒绝发送。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| Skill 与插件生命周期全过程中 Workspace 文件集合不变 | [`desktop_session_delivers_storage_path_catalog_deltas_and_leaves_workspace_untouched`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82) 覆盖预装插件配合本地 Skill 新建与删除，[`freezes_catalog_bindings_for_local_and_plugin_skills_without_writing_workspace`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/backend/src/workflow/run/prerequisites/tests.rs#L74) 覆盖工作流预检不写 workspace；尚未覆盖会话中途改名、改内容及会话中途安装 / 升级 / 卸载插件 | `Partial` |
| 发送不等待 Skill 同步或就绪，前端不再有 Skill 同步门禁 | 后端与桌面端直接发送且无门禁阻塞见 [`desktop_session_delivers_storage_path_catalog_deltas_and_leaves_workspace_untouched`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82)；前端 composer 未保留专门的 Effect 门禁负向断言 | `Partial` |
| Skill 变化不占用 barrier、不重启 Agent、不 reload 会话 | [`skill_catalog_delivery_deltas_resets_capabilities_and_history_across_live_sessions`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/skill_catalog_runtime_tests.rs#L1309)、[`desktop_session_delivers_storage_path_catalog_deltas_and_leaves_workspace_untouched`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/e2e/tests/desktop/core/session/tests/skill_catalog.rs#L82)、[`mcp_refresh_holds_one_agent_session_barrier_per_agent`](https://github.com/ora-space/desktop/blob/9f3ed63fa3f36701d4d2f8ca25414ea018d779cf/crates/agent-runtime/src/session_setup/barrier.rs#L102)；barrier 侧义务也登记在 [MCP Refresh Must Hold One Agent Session Barrier Per Agent](../mcp/acp-session-setup-delivery.md#mcp-refresh-must-hold-one-agent-session-barrier-per-agent) | `Covered` |

### 决策依据

- Skill 会话清单决策 D1、D2、D7。
- 不变量 1、7；其中选中项的发送前校验由[聊天中选中的 Skill 按 Catalog ID 交给 Agent](../../../../../../decisions/desktop/core/agent/session/skill/20261216-chat-selected-skill.md)修改。
