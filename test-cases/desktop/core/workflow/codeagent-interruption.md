# 官方 CodeAgent 工作流中断

依据[写出后中断的失败路由](../../../../decisions/desktop/core/workflow/20261226-codeagent-interruption.md)。

## Treat the first accepted send as the boundary in every attempt

依据 D1。工作流可能已调用外部工具，重复派发会再次产生副作用。分别绑定官方 CodeAgent 和其他 Agent，配置正重试预算，在首次和后续尝试中模拟写出前失败、写出后返回错误、断连、静默到期和无终态。

| 验证义务 | 证据 |
| --- | --- |
| 每次尝试都以首次写出为界。仅官方 CodeAgent 写出后中断使用 agent_interrupted，禁止节点自动重派，不切换目标。其他 Agent 与写出前失败保持原分类 | Partial · [分类边界](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/crates/backend/src/workflow/run/executor/session.rs#L157)、[满队列写出标记](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/crates/agent-runtime/src/actor_prompt/acceptance.rs#L68)，缺后续尝试的端到端对照 |
| 工具执行期间，默认 `timeout` 暂停计时，`wait` 继续计时并仅按有效进展续期，`unbounded` 无静默期限。静默到期不重发 | Partial · [静默只发一次](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/e2e/tests/desktop/core/session/tests/abnormal_first_turn/codeagent.rs#L23)，缺三种工具活动计时的同场对照 |
| 交互首轮及时确认取消后停靠原会话。等待到期后才收到清理取消回执时仍结算中断并走已配置的失败边 | Partial · [交互取消停靠](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/e2e/tests/desktop/core/session/tests/abnormal_first_turn/codeagent.rs#L71)，未覆盖清理回执与到期竞态 |
| 最后一条更新占满队列时，在已排队的更新之后交付成功终态或原错误 | Covered · [成功终态只交付一次](https://github.com/ora-space/desktop/blob/39621c67802688b269556c5d3e3fa0c38e2897d6/crates/agent-runtime/src/restored_sessions/set_config_tests.rs#L1402)、[保留原错误](https://github.com/ora-space/desktop/blob/39621c67802688b269556c5d3e3fa0c38e2897d6/crates/agent-runtime/src/restored_sessions/set_config_tests.rs#L1259) |
| 已写出交互首轮请求后，消费者持续落后导致途中更新投递失败，提前取消且没有终态时按中断走失败边 | Missing · 缺少从途中投递失败到工作流失败路由的直接验证 |
| 正预算下非交互提供方返回 `Cancelled` 时走失败边且不重派。明确的用户停止非交互会话、停止运行和 Loop 退出不激活失败边 | Partial · [提供方取消与停止运行](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/e2e/tests/desktop/core/session/tests/abnormal_first_turn/codeagent.rs#L105)、[用户停止会话](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/crates/backend/src/workflow/run/retry_edge_tests.rs#L166)，缺 Loop 退出竞态 |

## Route an interruption without consuming another attempt

依据 D2。已有图可能依赖旧错误类型。分别启用和禁用失败分支，在有文件变化、已提交交接的情况下让官方 CodeAgent 写出后返回错误，读取运行详情并尝试人工续跑。

| 验证义务 | 证据 |
| --- | --- |
| 正预算下立即沿失败边传递 `agent_interrupted`，不派发正常后继或重试。没有失败边时对照运行失败待续跑和容器吸收失败后继续的结果 | Partial · [失败路由](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/e2e/tests/desktop/core/session/tests/abnormal_first_turn/codeagent.rs#L105)、[无失败边续跑](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/e2e/tests/desktop/core/session/tests/abnormal_first_turn/codeagent.rs#L176)，缺容器吸收对照 |
| 保留原错误、来源链、文件观察与已提交交接，仅排除交接遵从率。历史错误值不变 | Partial · [错误来源链](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/e2e/tests/desktop/core/session/tests/abnormal_first_turn/codeagent.rs#L105)，缺文件观察、历史及交接联合验证 |
| 结构化输出错误、拒答及未知终止原因在非交互节点保留分类且绑定后不重派，在交互首轮停靠并展示阻塞项，均不归入无终态中断 | Partial · [结构化输出不重派](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/e2e/tests/desktop/core/session/tests/workflow_retry.rs#L342)，缺官方插件拒答和未知终态对照 |
| 非交互首发许可不跨人工续跑或同轮续跑复用，新一轮或整次重启可重新授权 | Covered · [人工续跑](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/e2e/tests/desktop/core/session/tests/abnormal_first_turn/codeagent.rs#L176)、[轮次与重启](https://github.com/ora-space/desktop/blob/7d637f6a35a4f5097dbe8d481c102fac70e9ec3a/e2e/tests/desktop/core/session/tests/abnormal_first_turn/codeagent.rs#L213) |
