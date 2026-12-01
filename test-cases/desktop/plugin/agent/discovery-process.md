# 发现进程的等待、清理与隔离

决策依据：[Agent 插件发现契约](../../../../decisions/desktop/plugin/agent/0-discovery-contract.md)（`implemented`）。证据取自 desktop `39268e7e`、OpenCode 插件 `25b8468` 与 CodeAgent 插件 `42a797e`；插件用例跑在假 ACP 对端上，真实 Agent 的实测只用于确定等待上限，不作为证据。“按声明决定是否删除”一行另引 OpenCode 插件 `2e250b9` 与 CodeAgent 插件 `32f6b75`；“目录为空时不带字段”一行另引 OpenCode 插件 `ecef51d` 与 CodeAgent 插件 `89f0734`。“各种结局下进程都已结束”一行取自 desktop `52b04e8f`、OpenCode 插件 `2e250b9` 与 CodeAgent 插件 `32f6b75`。

## Waiting For Commands Must Stay Within The Cap And The Cleanup Reserve

### 风险

等待没有上限会拖慢界面；占用清理时间会在 Agent 历史里留下本可删除的会话；命令没到就判失败，会连模型一起丢掉。

### 前置状态

- 使用可控时钟。一次发现有总预算和清理预留；插件可以调低等待上限。
- Agent 分别：在 `session/new` 响应之前上报；响应之后上报；先后上报两次；不上报；另一个会话先上报；`session/new` 在预算末尾才响应。

### 触发

分别发起需要命令和不需要命令的发现。

### 必须成立

- 等待从收到 `session/new` 响应起算，只认属于该临时会话的第一条上报；响应之前到达的同样算数，收到立即继续。
- 等待不超过契约常量；插件的值只能调低，高于契约上限的值不生效。
- 等待截止于“上限”与“总预算减去清理预留”中较早的一个。
- 不需要命令时不等待。
- 到上限时模型照常返回，命令为 `None`。

### 禁止结果

- 等待后续上报，或采用其他会话的上报。
- 等待占用清理预留。
- 断言具体的等待数值，使下调上限必须改用例。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 响应前、响应后到达的上报都算，其他会话的不算 | [OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `a report that arrives before session/new answers counts`、`commands are the probe session's first report, in the agent's order`、`the wait lasts for a report that comes a little after the answer`、`only the probe session's own report counts`、`of two reports for the probe session, the first one wins`；[`discovery.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/plugin-sdk/tests/discovery.test.ts) 的 `takes a report that already arrived even with no time left`。插件用例跑在假 ACP 对端上 | `Covered` |
| 等待不超过契约常量，插件不能调高 | [`discovery.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/plugin-sdk/tests/discovery.test.ts) 的 `waits no longer than the cap, which a plugin can only lower`（以契约常量断言，调高无效、调低生效） | `Covered` |
| 预算末尾的等待让出清理预留 | [`discovery.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/plugin-sdk/tests/discovery.test.ts) 的 `leaves the cleanup reserve without being asked to`、`takes the earlier of the host's deadline and the plugin's own`；[`agent.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/plugin-sdk/tests/agent.test.ts) 的 `gives discover the host's deadline, before which cleanup keeps its time`；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `an agent that reports no commands is told apart from one that reports none`（截止时间只剩清理预留时不等待，模型照常返回） | `Covered` |
| 不需要命令时不等待 | [`discovery_tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery_tests.rs) 的 `the_new_method_is_called_alone_when_registered`（只取模型时发 `includeCommands: false`）；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `a models-only discovery neither waits for nor returns commands` 只断言没有命令。缺：断言只取模型的发现不等满上限的计时用例 | `Partial` |

### 决策依据

- D1 第 3 点、D3 第 2–5 点。
- 不变量 3、4、13。

## Cleanup Must Not Lose Results Or Leave A Process

### 风险

清理卡住时丢掉已读到的结果，或只删会话不结束进程，会让一次展示失败，或累积 Agent 进程。

### 前置状态

- Agent 分别声明和没有声明支持 `session/delete`。
- 删除请求分别成功、报错、超时；进程不响应关闭。
- 发现已经读到模型，并分别读到和没有读到命令。

### 触发

发现进入清理。

### 必须成立

- 读取命令之后才清理；声明支持时尽力删除临时会话。
- 无论删除结果如何，最后结束进程。
- 清理超时或失败不影响已经读到的模型和命令。

### 禁止结果

- 没有声明支持时发送 `session/delete`。
- 清理失败使发现失败，或把命令改为 `None`。
- 发现结束后留下 Agent 进程。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 按声明决定是否删除 | [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `the probe declares the capability that reveals a model selector`（未声明时不发 `session/delete`）与 `a probe session whose delete ${outcome} is still answered for, and the process ended`；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 的 `OpenCode's probe session is deleted; when the delete ${outcome} the answer is still in time and the process ended once`。未声明时不发送：[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/2e250b9/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/32f6b75/tests/main_test.ts) 的 `when %s, nothing is deleted and the probe process is ended once` | `Covered` |
| 删除失败、超时都仍返回已读到的结果 | [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `a probe session whose delete ${outcome} is still answered for, and the process ended`；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 的 `OpenCode's probe session is deleted; when the delete ${outcome} the answer is still in time and the process ended once`；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `a quick models-only probe whose delete hangs answers within the cleanup reserve` | `Covered` |
| 各种结局下进程都已结束 | 删除成功、报错、超时见上一行的用例（断言进程恰好结束一次）。[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/2e250b9/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/32f6b75/tests/main_test.ts) 的 `when %s, discovery fails and the probe process is ended once`（`initialize`、`session/new` 超时，`session/new` 报错）、`when %s, nothing is deleted and the probe process is ended once`（未声明删除、应答没有 `sessionId`）、`a probe process that does not exit is still told to end once, and the answer does not wait for it`。以上插件用例证明各结局下发出了结束请求。宿主的结束请求会终止整个进程树：[`childprocess_tests.rs`](https://github.com/ora-space/desktop/blob/52b04e8f/crates/plugin-lifecycle/src/childprocess_tests.rs) 的 `kill_terminates_the_process_which_then_stops_being_tracked`、[`process.rs`](https://github.com/ora-space/desktop/blob/52b04e8f/crates/process/tests/process.rs) 的 `kill_terminates_descendants_started_by_the_child`。缺：断言发现返回后探测进程树已经退出（插件用例只到结束请求为止，宿主用例在 `kill` 返回后另行等待退出）；宿主的结束请求本身挂起的情况没有用例 | `Partial` |

### 决策依据

- D3 第 5 点。
- 不变量 5、13。

## Discovery Must Not Touch Sessions Or Shared Connections

### 风险

发现若复用 Ora 的连接或当作会话处理，会触发会话启动 hook、启动 MCP、写入历史或挡住会话删除。

### 前置状态

- Ora 正在与同一 Agent 进行一个 turn。
- Workspace 配置了 MCP server，并有一个尚未发过消息的 Ora Session。

### 触发

对同一 Agent 和 Workspace 发起需要命令的发现。

### 必须成立

- 使用独立的一次性进程和临时 ACP 会话，`mcpServers` 为空。
- 进行中的 turn 和现有连接不受影响。
- 不创建 Ora Session 或绑定、不写历史，打开会话仍不连接 Agent，会话的生命周期状态不变。

### 禁止结果

- 在共享连接上发送 `session/new`。
- 启动任何 MCP server，或因展示命令而连接会话的 Agent。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 发现使用独立进程，不向共享连接发请求 | [`discovery_tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery_tests.rs) 的 `the_new_method_is_called_alone_when_registered`（插件只收到一个 `agent/discover`，没有 `agent/acp` 帧，但没有进行中的会话）；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的缓存用例按次数断言每次发现起自己的进程。缺：有进行中的 turn 时发现，断言共享连接上没有 `session/new`、turn 不受影响 | `Partial` |
| 发现的 `session/new` 不带 MCP | [OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `the probe session gets the session's Skills and no MCP servers`（`mcpServers: []`）；[`discovery_tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery_tests.rs) 的 `the_new_method_is_called_alone_when_registered` | `Covered` |
| Ora Session、绑定、历史与状态不变 | [`session.rs`](https://github.com/ora-space/desktop/blob/39268e7e/e2e/tests/desktop/core/session.rs) 的 `model_discovery_passes_the_workspace_directory_and_creates_no_session` 只证明只取模型的发现在空库上不创建会话。缺：需要命令的发现、已有未发消息的会话、绑定、历史和生命周期状态的断言 | `Partial` |

### 决策依据

- D3 第 1、6 点，D7 第 4 点。
- 不变量 5、7。

## Discovery Must Use The Same Skill Input As Session Setup

### 风险

只传可读根，或由插件自己推断，发现会系统性地缺少会话里会有的命令；不支持额外目录的 Agent 若因此失败，连模型也列不出。

### 前置状态

- 有 Skill 可读根和 Available Skill 目录；另有一个没有 Available Skill 的 Workspace。
- Agent 分别声明和没有声明额外可读目录能力。

### 触发

对同一 Workspace 各做一次会话 setup 和一次需要命令的发现；再做一次不需要命令的发现。

### 必须成立

- 需要命令时，两处 `session/new` 的 Skill 可读根和 `_meta` Skill 目录出自同一个构造，值相同，由 Desktop 给出。
- 额外可读目录只在 Agent 声明能力时发送，缺少能力不使发现失败。
- Skill 目录为空时不带该字段。
- 不需要命令时可以省略 Skill 输入和修订号，模型不受影响。

### 禁止结果

- 发现只传可读根，不传 Skill 目录。
- 插件自己推断 Skill 输入。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 发现与会话 setup 的 Skill 输入相等 | [`skill_catalog_runtime_tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/skill_catalog_runtime_tests.rs) 的 `discovery_is_given_the_skills_a_session_set_up_now_would_get`；[`tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/skill_catalog/tests.rs) 的 `discovery_is_given_what_session_setup_carries`；[`discovery.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/plugin-sdk/tests/discovery.test.ts) 的 `sets a probe session up with the Skills a session would be given`；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `the probe session gets the session's Skills and no MCP servers` | `Covered` |
| 没有能力时不发送且发现成功 | [OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `the probe session gets the session's Skills and no MCP servers`（未声明能力时不带 `additionalDirectories`，发现成功）；[`discovery.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/plugin-sdk/tests/discovery.test.ts) 的 `sets a probe session up with the Skills a session would be given` | `Covered` |
| 目录为空时不带字段 | [`discovery.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/plugin-sdk/tests/discovery.test.ts) 的 `sets a probe session up with the Skills a session would be given`（空目录得到 `{}`）；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/ecef51d/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/89f0734/tests/main_test.ts) 的 `a probe for an empty Skill catalog carries no _meta` | `Covered` |
| 不需要命令时省略 Skill 输入仍返回模型 | [`discovery_tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery_tests.rs) 的 `the_new_method_is_called_alone_when_registered`；[`skill_catalog_runtime_tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/skill_catalog_runtime_tests.rs) 的 `discovery_is_given_the_skills_a_session_set_up_now_would_get`；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `models come from the probe session's model config option` | `Covered` |

### 决策依据

- D1 第 3 点、D5。
- 不变量 8。
