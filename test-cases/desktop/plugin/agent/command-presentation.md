# 命令的来源、优先级与展示

决策依据：[Agent 插件发现契约](../../../../decisions/desktop/plugin/agent/0-discovery-contract.md)（`implemented`）。证据取自 desktop `39268e7e`、OpenCode 插件 `25b8468` 与 CodeAgent 插件 `42a797e`；插件用例跑在假 ACP 对端上，真实 Agent 的实测只用于确定等待上限，不作为证据。“非法条目逐条丢弃”一行另引 desktop `ff679b77`；“`info` 及以上级别不含完整列表”一行另引 OpenCode 插件 `ecef51d` 与 CodeAgent 插件 `89f0734`。

## Session Reported Commands Must Win Over Discovered Ones

### 风险

发现结果可能缺少 MCP 命令或已经过期。它若盖过会话上报，或切换 Agent 后仍展示旧 Agent 的命令，用户会选到不能用的命令。

### 前置状态

- 会话分别：没有上报；实时上报非空；实时上报空列表；只在 setup 得到空列表。
- 发现结果非空。另有一个待执行的 Agent 切换，目标 Agent 有自己的发现结果。

### 触发

打开命令菜单；再选择另一个 Agent 但不发送；再取消选择。

### 必须成立

- 没有待执行的切换且会话已上报（含实时上报的空列表）时，只用会话的列表。
- 会话没有上报，或只在 setup 得到空列表时，用发现结果。
- 存在待执行的切换时，用目标 Agent 的发现结果；取消后恢复。
- 发现结果不写入会话历史，不随会话持久化。

### 禁止结果

- 会话上报空列表后仍展示发现结果。
- 待切换期间展示当前 Agent 的会话列表。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 会话上报优先，包括实时空列表 | [`use-discovered-commands.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/use-discovered-commands.test.tsx) 的 `are neither shown nor asked for while %s`；[`store.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/chat/tests/store.test.ts) 的 `a live empty report replaces the commands the agent offered before`；[`workspace-view.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/workspace/workspace-view.test.tsx) 的 `shows a reopened session what its agent offers until the session reports for itself`（实时空列表之后发现的命令离开菜单） | `Covered` |
| setup 空列表按没有上报处理 | [`store.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/chat/tests/store.test.ts) 的 `a new session that collected no commands during setup stays unknown until its turn ends` 与 `stopping during an agent move drops the outgoing agent's commands for ${JSON.stringify(expected)}`（setup 的 `[]` 得到 `null`）；[`use-discovered-commands.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/use-discovered-commands.test.tsx) 的 `stand in for a report the session has not made`（`null` 时展示发现结果） | `Covered` |
| 待切换期间使用目标 Agent 的发现结果 | [`use-discovered-commands.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/use-discovered-commands.test.tsx) 的 `describe the incoming agent while a move is pending, whatever was reported`（会话已上报也用目标 Agent 的结果，取消后恢复）；[`chat-view.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/chat-view.test.tsx) 的 `shows discovered commands without judging typed ones by them` | `Covered` |
| 发现结果不持久化 | [`workspace-view.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/workspace/workspace-view.test.tsx) 的 `shows a reopened session what its agent offers until the session reports for itself` 证明展示发现结果时会话的 `availableCommands` 仍为 `null`；没有用例证明后端不把发现结果写入会话历史或持久化 | `Partial` |

### 决策依据

- D7 第 1、2、4 点与边界。
- 不变量 6、7。

## Unsupported Hints Must Follow The Sending Agents Own Session Report

### 风险

发现不带 MCP，会话已有的列表又可能属于切换前的 Agent。用错来源会把可用的命令标成不支持。

### 前置状态

- 当前 Agent 的会话已上报 `/a`；发现结果只有 `/b`。
- 目标 Agent 的发现结果有 `/c`。

### 触发

分别在会话未上报、已上报、待执行切换时，输入 `/a`、`/b`、`/c` 和不存在的命令。

### 必须成立

- 前端保留命令列表的来源和所属 Agent。
- 只有没有待执行的切换、当前发送目标自己的会话已上报、且列表中没有该命令时，才提示不支持。

### 禁止结果

- 因发现结果中没有该命令而提示不支持。
- 待执行切换时提示不支持。
- 会话未上报时提示不支持。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 会话未上报时不提示 | [`chat-view.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/chat-view.test.tsx) 的 `explains a catalog the Agent has not reported instead of calling a command unsupported`；[`workspace-view.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/workspace/workspace-view.test.tsx) 的 `explains a reopened session's unreported commands until its first turn brings them` | `Covered` |
| 命令只在发现结果之外时不提示 | [`chat-view.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/chat-view.test.tsx) 的 `shows discovered commands without judging typed ones by them`；[`workspace-view.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/workspace/workspace-view.test.tsx) 的 `shows a reopened session what its agent offers until the session reports for itself` | `Covered` |
| 待切换期间不提示 | [`chat-view.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/chat-view.test.tsx) 的 `shows discovered commands without judging typed ones by them`（会话已上报旧列表、同时有发现结果时不提示）；[`use-discovered-commands.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/use-discovered-commands.test.tsx) 的 `describe the incoming agent while a move is pending, whatever was reported`（待切换时给出发现结果）。两层分别覆盖，没有端到端用例 | `Covered` |

### 决策依据

- D7 第 3 点。
- 不变量 11。

## Agent Command Text Must Be Treated As Untrusted

### 风险

命令文本常取自仓库文件，在用户没有发起会话时就自动展示。解释其中的标记、不限长度，或因一条坏数据丢掉整份结果，会带来注入、卡顿或列不出模型。

### 前置状态

- 发现结果和会话上报分别包含：标记、链接和控制字符；空名称、含空白、控制或格式字符（包括 ZWNJ、ZWJ）的名称、超过 128 bytes 的名称。
- 含 `:`、`-`、`_`、`.` 和非 ASCII 字母的合法名称。
- 501 条命令；超长的描述和输入提示，上限处落在多字节字符中间。

### 触发

展示两种来源的命令，并选择其中一条。

### 必须成立

- 名称、描述和输入提示只按纯文本展示；选择命令只填入输入框；界面标明来自 Agent，与 Ora 管理的 Skill 区分。
- 按 Agent 的顺序保留前 500 条，Desktop 日志记一次 `warn`，只记数量和 Agent。
- 非法或超过 128 bytes 的名称逐条丢弃，其余条目和模型不受影响；列出的合法字符都接受。
- 描述超过 4096 bytes 在字符边界截断并加省略号；输入提示超过 256 bytes 在字符边界截断。
- 两种来源规则相同，会话交付的内容不因展示限制改变。

### 禁止结果

- 解释标记或链接，或因展示而执行命令。
- 拒绝带插件前缀的名称。
- 截断产生无效的 UTF-8。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 纯文本展示，选择只填入输入框 | [`chat-view.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/chat-view.test.tsx) 的 `filters available commands and inserts the keyboard selection without executing it`（选择只填入输入框、不发送）与 `shows discovered commands without judging typed ones by them`（标明来自 Agent）。缺：名称、描述、提示中含标记、链接、控制字符时按原文展示的用例；选择发现结果中的命令的用例 | `Partial` |
| 条数、名称、描述、输入提示的上限，以及多字节边界 | [`agent-commands.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/agent-commands.test.ts) 的 `keeps the agent's order and stops at the limit`、`drops an unusable name alone`、`cuts descriptions and hints on a character boundary`、`leaves text at the limit alone, including characters outside the BMP`；[`discovery.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery.rs) 的 `a_report_beyond_the_limit_warns_with_counts_only`、`a_discovery_beyond_the_limit_is_recorded_and_not_cut`（超限的 `warn` 只记数量和 Agent） | `Covered` |
| 非法条目逐条丢弃，带插件前缀的名称保留 | [`agent-commands.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/agent-commands.test.ts) 的 `drops an unusable name alone`（保留 `developer-test-agent:generate-dt-files`、`a_b.c`、`命令`，逐条丢弃空名称、空白、控制字符、U+202E、U+200B 与超长名称）；[`agent.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/plugin-protocol/src/agent.rs) 的 `malformed_commands_are_dropped_one_by_one`（坏条目不影响模型和其余命令）；[`agent-commands.test.ts`](https://github.com/ora-space/desktop/blob/ff679b77/packages/app-shell/src/features/chat/agent-commands.test.ts) 的 `drops an unusable name alone` 含 ZWNJ、ZWJ | `Covered` |
| 两种来源展示规则相同，会话交付不变 | [`chat-view.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/chat-view.test.tsx) 的 `calls no reported command unsupported because the menu leaves it out`（会话上报的 501 条只在展示时截断，判断仍用完整列表）；[`discovery.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery.rs) 的 `a_discovery_beyond_the_limit_is_recorded_and_not_cut`；[`command_limit_tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/restored_sessions/command_limit_tests.rs) 的 `a_session_records_each_excess_once`、`a_rebuilt_session_records_each_excess_of_its_replacement_once`。名称和文本的限制只在 `presentableCommands` 上测过，两种来源共用它，但没有用例让发现结果带坏名称或超长文本经过输入框 | `Partial` |

### 决策依据

- D8 第 1–4 点。
- 不变量 12。

## Info Logs Must Not Contain Full Command Or Skill Lists

### 风险

命令和 Skill 目录列表可能很长，且包含仓库内容。写进默认级别的日志会长期留存。

### 前置状态

- 发现返回多条命令，输入带多个 Skill 目录。

### 触发

以 `info` 级别完成发现，并触发一次条数超限；检查插件日志和 Desktop 日志。

### 必须成立

- 插件日志在 `info` 及以上级别只记数量等摘要；条数超限的 `warn` 在 Desktop 日志，只记数量和 Agent。
- 工作目录、Skill 路径等本机绝对路径可以出现。

### 禁止结果

- `info` 及以上级别出现完整的命令列表或 Skill 目录列表。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| `info` 及以上级别不含完整列表 | 插件侧：[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/ecef51d/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/89f0734/tests/main_test.ts) 的 `logs at info and above carry neither the command list nor the Skill directories`。Desktop 侧超限的 `warn` 只记数量和 Agent：[`discovery.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery.rs) 的 `a_report_beyond_the_limit_warns_with_counts_only` | `Covered` |

### 决策依据

- D8 第 5 点。
