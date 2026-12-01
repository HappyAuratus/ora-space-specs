# 发现方法与新旧版本兼容

决策依据：[Agent 插件发现契约](../../../../decisions/desktop/plugin/agent/0-discovery-contract.md)（`implemented`）。证据取自 desktop `39268e7e`、OpenCode 插件 `25b8468` 与 CodeAgent 插件 `42a797e`；插件用例跑在假 ACP 对端上，真实 Agent 的实测只用于确定等待上限，不作为证据。“没有等到上报、退出、关闭时模型仍返回”一行另引 OpenCode 插件 `ecef51d` 与 CodeAgent 插件 `89f0734`；“三种值经协议和公共契约到前端不变”一行另引 desktop `ff679b77`。“发现失败不使 Agent 不可用”一行取自 desktop `52b04e8f`。

## Discovery Must Call Exactly One Of The Two Methods

### 风险

兼容期内新旧方法名并存。契约检查要求错了方法，或一次发现两个都调用，会让 Agent 不可用，或为一次展示起两个 Agent 进程。

### 前置状态

- 四种插件：只注册 `agent/list_models`；只注册 `agent/discover`；两者都注册；两者都没有。
- 另有一个插件注册了 `agent/discover` 但该方法返回错误。

### 触发

Desktop 完成各插件的契约检查，再各发起一次需要命令的发现。Node 用同一份契约检查加载同样的插件。

### 必须成立

- 至少有一个方法的插件通过契约检查；两者都没有的契约不完整，Agent 不可用。
- 注册了 `agent/discover` 时只调用它；只有 `agent/list_models` 时调用后者，命令为 `None`。
- `agent/discover` 失败时这次发现失败，Agent 仍可用，后续发现可以重试。
- Desktop 与 Node 的契约检查结论相同，Node 不调用发现。

### 禁止结果

- 一次发现中两个方法都被调用，或失败后退回 `agent/list_models`。
- 一次发现失败使 Agent 变为不可用。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 四种注册组合的契约检查结论 | [`tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/plugin_agent/tests.rs) 的 `accepts_either_discovery_method`、`rejects_a_registration_missing_control_methods`（两者都没有时错误点名 `agent/discover`）；[`connection.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/connection.rs) 的 `gives_up_on_a_plugin_that_cannot_serve_the_contract`（契约不完整是不重试的启动失败） | `Covered` |
| 每次发现只调用一个方法，失败不退回 | [`discovery_tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery_tests.rs) 的 `the_new_method_is_called_alone_when_registered`、`an_older_plugin_is_asked_by_the_models_only_name`、`a_failure_does_not_fall_back_to_the_old_method` | `Covered` |
| 发现失败不使 Agent 不可用 | [`discovery_lifecycle.rs`](https://github.com/ora-space/desktop/blob/52b04e8f/crates/agent-runtime/src/skill_catalog_runtime_tests/discovery_lifecycle.rs) 的 `a_failed_discovery_leaves_the_agent_usable_for_the_next`（发现报错后 Agent 仍就绪且没有重新启动，下一次发现成功，还能进行对话） | `Covered` |
| Node 使用同一份契约检查 | 没有 Node 层用例；Node 经 `AgentRuntimeManager` 走同一个契约检查，这一点只来自阅读代码。缺：Node 加载只有新方法、两者都有、两者都没有的插件，结论与 Desktop 相同，且不发发现请求 | `Partial` |

### 决策依据

- D1 第 4 点、D4、D7 第 5 点。
- 不变量 1、3、10。

## Every Old And New Combination Must Still List Models

### 风险

Desktop 与插件分别升级。任一方向上模型发现断掉，用户就选不了模型。

### 前置状态

- 支持本契约之前的 Desktop 版本与支持之后的版本。
- 支持本契约之前的插件与用新 SDK 构建的插件，后者只实现一个 `discover()`。

### 触发

四种组合各列一次模型。

### 必须成立

- 四种组合都返回模型。
- 旧 Desktop 调用新插件的 `agent/list_models` 时，SDK 以不需要命令、没有 Skill 输入的方式调用 `discover()`，不等待命令，只返回模型。
- 旧 Desktop 接受插件注册多余的方法；这一点用真实旧版本验证。

### 禁止结果

- 新 Desktop 因插件缺少 `agent/discover` 而把旧插件判为不可用。
- 旧 Desktop 为用不到的命令等待。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 新 Desktop 配旧插件列出模型，命令为 `None` | [`discovery_tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery_tests.rs) 的 `an_older_plugin_is_asked_by_the_models_only_name`（需要命令时也只得到模型，命令为 `None`）；[`tests.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/plugin_agent/tests.rs) 的 `accepts_either_discovery_method` | `Covered` |
| 旧 Desktop 配新插件列出模型且不等待命令 | [`agent.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/plugin-sdk/tests/agent.test.ts) 的 `serves the whole agent contract over one run loop`（`agent/list_models` 以不需要命令、没有 Skill 输入调用 `discover()`，只返回模型）；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `a models-only discovery neither waits for nor returns commands`、`a quick models-only probe whose delete hangs answers within the cleanup reserve`。以原始请求模拟旧 Desktop，没有经过真实旧 Desktop 的握手（见风险“旧 Desktop 与多出的方法”） | `Partial` |
| 真实旧版本 Desktop 接受同时注册两个方法的插件 | 没有用真实旧版本验证 | `Missing` |

### 决策依据

- D4 兼容表与第 3 点、风险“旧 Desktop 与多出的方法”。
- 不变量 4、10。

## Unknown Commands Must Stay Distinct From An Empty List

### 风险

把“不知道”写成“没有”，界面会否认实际存在的命令；把“没有”写成“不知道”，界面会一直提示用户先对话。

### 前置状态

- Agent 分别：上报非空列表；上报空列表；在上限内不上报；不等到上报就退出。
- 调用方分别需要和不需要命令。
- 一条平台冻结模型的路径。

### 触发

对每种情况发起一次发现。

### 必须成立

- 非空上报得到 `Some([...])`，内容和顺序与 Agent 上报一致，不按名称与 Ora Skill 合并。
- 空上报得到 `Some([])`。
- 没有等到上报、进程退出、通道关闭、不需要命令、冻结模型的路径都得到 `None`，模型照常返回。
- 这个区别从插件经宿主传到前端不丢失；`None` 时界面与没有本契约时相同。

### 禁止结果

- 没有收到上报时返回空列表。
- 冻结模型的路径启动发现进程。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 三种命令值各自的来源 | [OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `commands are the probe session's first report, in the agent's order`、`an agent that reports no commands is told apart from one that reports none`、`a models-only discovery neither waits for nor returns commands`；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 的 `a platform route answers its frozen model, without commands or a probe`；[`discovery.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery.rs) 的 `the_public_answer_keeps_unknown_apart_from_empty`。进程退出、通道关闭见下一行 | `Covered` |
| 没有等到上报、退出、关闭时模型仍返回 | [OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/42a797e/tests/main_test.ts) 的 `an agent that reports no commands is told apart from one that reports none` 覆盖没有等到上报；退出和关闭只有低层的 [`discovery.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/plugin-sdk/tests/discovery.test.ts) `keeps an empty report, and treats a failed one as unknown`；[OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/ecef51d/tests/discovery_test.ts) 与 [CodeAgent `main_test.ts`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/89f0734/tests/main_test.ts) 的 `when the probe process %s before reporting, models are still returned`（上报前进程退出、关闭输出） | `Covered` |
| 三种值经协议和公共契约到前端不变 | [`agent.test.ts`](https://github.com/ora-space/desktop/blob/39268e7e/packages/plugin-sdk/tests/agent.test.ts) 的 `keeps unknown commands apart from an empty report`；[`agent.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/plugin-protocol/src/agent.rs) 的 `unknown_commands_stay_distinct_from_an_empty_list`；[`discovery.rs`](https://github.com/ora-space/desktop/blob/39268e7e/crates/agent-runtime/src/discovery.rs) 的 `the_public_answer_keeps_unknown_apart_from_empty`；[`use-discovered-commands.test.tsx`](https://github.com/ora-space/desktop/blob/39268e7e/packages/app-shell/src/features/chat/use-discovered-commands.test.tsx) 的 `stay unknown when the agent reported none to discovery`、`keep an empty list apart from an unknown one`；[`session.rs`](https://github.com/ora-space/desktop/blob/ff679b77/crates/contracts/src/session.rs) 的 `discovery_response_keeps_unknown_commands_apart_from_empty_on_the_wire` | `Covered` |
| 冻结模型的路径不启动发现进程 | [OpenCode `discovery_test.ts`](https://github.com/ora-space/opencode-agent/blob/25b8468/tests/discovery_test.ts) 的 `a platform route answers its frozen model, without commands or a probe`（不起进程，只返回冻结的模型，没有命令）。CodeAgent 没有平台路由 | `Covered` |

### 决策依据

- D1 第 2、3 点，D2，D3 第 4、7 点。
- 不变量 2、3。
