# 聊天中选中的 Skill 交给 Agent

决策依据：[聊天中选中的 Skill 按 Catalog ID 交给 Agent](../../../../../../decisions/desktop/core/agent/session/skill/20261216-chat-selected-skill.md)
（`implemented`）。证据取自 desktop 提交 `96d8d1aa`（[desktop#969](https://github.com/ora-space/desktop/pull/969) 和
[desktop#973](https://github.com/ora-space/desktop/pull/973)），写作测试文件路径加用例名。真实 Agent 的验证是在合入前
用真实后端和发布版插件做的一次人工检查，没有自动检查守着。
工作流节点自身绑定的 Skill 由[工作流按 skill ID 解析 Skill 存储路径](workflow-skill-resolution.md)承接，这里不重复。

## Picked Skills Must Reach The Agent By Exact Catalog ID

### 风险

用户在 `/` 菜单里已经分清了两个同名 Skill，选择却在发送时丢失或错位，Agent 会静默执行另一份说明，界面上看不出来。
Codex 还会先把正文里的 `$<名称>` 展开成它自己的同名 Skill。

### 前置状态

- 本地导入的 Skill 与插件提供的 Skill 同名，都可用；Agent 自己的 Skill 目录里也有一个同名 Skill。
- 输入框里有从 `/` 菜单选中的标签，另有手打的 `$<名称>`、正文中的同名普通词，以及代码中的 `$<名称>`。

### 触发

1. 选中其中一个后发送；在同一条消息里先后选中两个同名 Skill 后发送。
2. 选中之后升级插件，再发送；切换会话或重启应用，恢复草稿后发送。
3. 发送过程中连接断开，自动重连后重发同一条消息。
4. 在一个 Agent 中选过 Skill 后切换到 Codex，再次选中并发送。

### 必须成立

- 发送请求按正文中的出现顺序，为每次提及携带一个 Catalog ID；草稿恢复和输入框之间的富文本复制保留 ID。
- 后端在接受请求时按精确 Catalog ID 解析，`<selected_skills>` 按顺序列出当前的 `SKILL.md` 绝对路径；插件升级后是新版本的
  路径。
- 发给 Agent 的正文中，选中的提及写成 `[skill <序号>: <名称>]`，与 `<selected_skills>` 中的标记一致。
- 手打的 `$<名称>`、同名普通词和代码中的 `$<名称>` 原样保留。
- 正文缺少标记或顺序不符时，后端拒绝请求。
- 自动重连后的重发携带同样的选择。
- 真实 Agent 执行用户选中的那一个，即使它自己的目录里有同名 Skill。

### 禁止结果

- 解析到同名的另一个 Skill，或标记与路径错位。
- 选中的提及仍以 `$<名称>` 发给 Agent。
- 不带选择的消息出现 `<selected_skills>`，或用户写的正文发生变化。
- 交接给新 Agent 的历史转录再次触发同名 Skill。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 标签保存 Catalog ID，草稿恢复和富文本复制后仍在 | 复制：`packages/app-shell/src/features/editor/composer-editor.test.tsx` `keeps a picked Skill's identity through an HTML copy`；切换会话后恢复草稿：`packages/app-shell/src/features/chat/chat-view.test.tsx` `parks text, image and pick on the conversation they were sent from`。没有断言重启应用后的草稿 | `Partial` |
| 选择按出现顺序进入发送请求，标记只改写带 ID 的提及 | `packages/editor/tests/composer.test.ts` `documentSkillPicks marks only picked mentions and lists them in order`；新会话与已有会话的完整请求：`packages/app-shell/src/features/workspace/workspace-view.test.tsx` `sends the pick from a new chat and from an existing one`；交互节点：`packages/app-shell/src/features/workflow-run/run-node-session-chat.test.tsx` `forwards picked Skills with the marked text and the role's content` | `Covered` |
| 后端按精确 ID 解析当前路径，同名时按顺序对应，升级后用新路径 | `crates/backend/src/session/selected_skills/tests.rs` `namesakes_reach_the_agent_as_their_own_paths_in_mention_order`、`a_pick_follows_its_plugin_to_the_upgraded_version`；Agent 实际收到的内容：`e2e/tests/desktop/core/session/tests/selected_skills.rs` `picked_namesakes_reach_the_agent_by_path_and_stay_out_of_history` | `Covered` |
| 正文没有按顺序带有所选 Skill 的标记时，后端拒绝请求 | `crates/backend/src/session/selected_skills/tests.rs` `refuses_a_prompt_that_does_not_mark_its_picks_in_order` | `Covered` |
| 自动重连后重发携带同样的选择，后端重新解析，重连前插件已升级时使用新路径 | 重发：`packages/chat/tests/store.test.ts` `sends the picked Skills with the prompt and again after a re-attach`；按当前版本解析：`crates/backend/src/session/selected_skills/tests.rs` `a_pick_follows_its_plugin_to_the_upgraded_version`。没有一个用例连起断线、升级和重发 | `Partial` |
| provider 重建后的重试沿用已解析的文本块，即使期间插件升级也不重新解析 | `crates/agent-runtime/src/skill_catalog_runtime_tests.rs` `stale_load_prompt_failure_rebuilds_and_resends_full_catalog` 断言重试原样带上接受时的文本块；期间没有升级插件 | `Partial` |
| 不带选择的消息不追加 `<selected_skills>`，用户正文不变，历史转录仍按 D2 第 5 条改写 | `crates/backend/src/session/selected_skills/tests.rs` `leaves_messages_without_picks_alone`；转录改写见下文 | `Covered` |
| 真实的 Claude Code、Codex、OpenCode 会话执行选中的 Skill，Codex 不误用自己的同名 Skill | 人工检查：三种 Agent 分别选本地的、选插件的、在一条消息里先后选两个，都执行选中的；没有自动化证据 | `Partial` |
| 历史转录中当前清单里的 `$<名称>` 被改写，新消息和其他 `$` 文字不变 | `crates/agent-runtime/src/skill_catalog/tests.rs` `handoff_mentions_of_catalog_skills_are_quoted_and_everything_else_is_untouched`（含代码块）；派发路径：`crates/agent-runtime/src/skill_catalog_runtime_tests.rs` `stale_load_prompt_failure_rebuilds_and_resends_full_catalog` | `Covered` |
| 历史中已有 `$<名称>` 时切换到 Codex，重新选中同名 Skill 后发送，Codex 执行本轮选中的 Skill，不因交接转录误用自己的同名 Skill | 人工检查：从 Claude Code 切到 Codex 后重新选中，3 次都执行选中的；没有自动化证据 | `Partial` |

### 决策依据

D1、D2；不变量 1、2、4、5、6。

## Expanded Skill Paths Must Stay Out Of History

### 风险

路径和标记如果进入历史，用户会在会话里看到自己没写过的内容，插件升级后历史里还留着失效的路径。

### 前置状态

一条带有选中 Skill 的消息；另有一条同时带 `@角色` 的消息。

### 触发

发送后查看当前会话，并重新打开会话。

### 必须成立

- 当前界面和历史中的用户消息都与用户写的正文一致，选中的 Skill 显示为 `$<名称>`。
- 请求已自带用于历史的正文时，以它为准。

### 禁止结果

历史或界面出现 `<selected_skills>`、`[skill <序号>: <名称>]` 或存储路径。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 后端追加的内容只进入发给 Agent 的正文，历史保留原文 | `e2e/tests/desktop/core/session/tests/selected_skills.rs` `picked_namesakes_reach_the_agent_by_path_and_stay_out_of_history`，从重新加载的历史读取用户消息 | `Covered` |
| 界面显示原文，标记只出现在发给 Agent 的内容里 | `packages/app-shell/src/features/workspace/workspace-view.test.tsx` `sends the pick from a new chat and from an existing one` 断言交给历史的正文与发给 Agent 的正文分开；没有断言消息流中渲染的文字 | `Partial` |

### 决策依据

D2 第 4 条；不变量 3。

## An Unusable Pick Must Refuse The Whole Message

### 风险

选中的 Skill 已卸载或损坏时，如果改用同名 Skill 或照常发送，Agent 会执行用户没有选的说明。如果拒绝得太晚，工作流节点
已经接受这一轮输入，状态无法还原；如果草稿没有恢复，用户会丢失输入。

### 前置状态

- 草稿里选中的 Skill 已卸载、包损坏，或因读取失败而无法确认是否可用；另有一个可用的同名 Skill。
- 同一条消息里还选中了另一个可用的 Skill，并附有图片。
- 会话分别是普通聊天，以及正在等待输入的工作流交互节点。

### 触发

发送这条消息；另在拒绝返回之前切换到别的会话。

### 必须成立

- 整条消息以 `selected_skill_unavailable` 拒绝，错误写明名称，以及它是第几个选中的 Skill。
- 拒绝发生在消息到达 Agent 之前，也在工作流节点接受这一轮输入之前，节点状态不变。
- Skill 目录本身读取失败时报告内部错误，不说成 Skill 不可用。
- 正文、图片和标签回到输入框；用户已切到别的会话时，放回原会话的草稿，原会话已有新输入时不覆盖。
  两次首次发送重叠时，各自回到自己创建的会话。

### 禁止结果

- 回落到同名 Skill，或只去掉不可用的那一个后继续发送。
- 交互节点把被拒绝的消息当作已接受。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 已卸载、损坏和无法确认的 Skill 都被拒绝，不回落同名，错误指明是哪一个 | `crates/backend/src/session/selected_skills/tests.rs` `an_unusable_pick_refuses_the_message_instead_of_using_a_namesake` | `Covered` |
| 目录读取失败不报告为 Skill 不可用 | `crates/backend/src/session/selected_skills/tests.rs` `a_failing_catalog_is_not_reported_as_an_unusable_pick` | `Covered` |
| 被拒绝后，等待输入的工作流节点状态不变 | `crates/backend/src/workflow/run/operations/tests.rs` `a_refused_skill_pick_leaves_the_awaiting_node_untouched` | `Covered` |
| 被拒绝后正文、图片和标签恢复，切走会话也能找回，不覆盖新输入 | `packages/app-shell/src/features/chat/chat-view.test.tsx` `sends which namesake Skills were picked and keeps the picks when the send is refused`、`parks text, image and pick on the conversation they were sent from`、`keeps what the user typed there since`、`keeps what the user typed next without leaving`、`parks a first message on the session its send created`，`packages/app-shell/src/features/workspace/workspace-view.test.tsx` `leaves the user where they went when the first message is refused`；交互节点：`packages/app-shell/src/features/workflow-run/run-node-session-chat.test.tsx` `puts the message back when a picked Skill can no longer be used` | `Covered` |
| 两次首次发送重叠时，每条被拒的消息回到自己创建的会话；用户已切回该会话时，直接回到输入框 | `packages/app-shell/src/features/workspace/workspace-view.test.tsx` `returns each refused first message to its own session when two overlap`、`puts a refused message back when the user returned to it after sending elsewhere` | `Covered` |

### 决策依据

D3；不变量 1。
