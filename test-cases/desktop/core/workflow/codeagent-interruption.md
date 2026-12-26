# 官方 CodeAgent 工作流中断

依据[写出后中断的失败路由](../../../../decisions/desktop/core/workflow/20261226-codeagent-interruption.md)。

## Treat the first accepted send as the boundary in every attempt

依据 D1。工作流可能已调用外部工具，重复派发会再次产生副作用。分别绑定官方 CodeAgent 和其他 Agent，配置正重试预算，在首次和后续尝试中模拟写出前失败、写出后返回错误、断连、静默重发失败和无终态。

| 验证义务 | 证据 |
| --- | --- |
| 每次尝试都以首次写出为界。只对官方 CodeAgent 写出后中断禁止节点自动重派，不切换目标。其他 Agent 与写出前失败保持原分类 | Missing |
| 工具执行期间，默认 `timeout` 暂停计时，`wait` 继续计时并仅按有效进展续期，`unbounded` 无静默期限。重发不清除已写出事实 | Missing |
| 交互首轮及时确认取消后停靠原会话。丢失终态或等待到期后才收到清理取消回执时仍结算中断并走已配置的失败边 | Missing |
| 正预算下非交互提供方返回 `Cancelled` 时走失败边且不重派。明确的用户停止非交互会话、停止运行和 Loop 退出不激活失败边 | Missing |

## Route an interruption without consuming another attempt

依据 D2。已有图可能依赖旧错误类型。分别启用和禁用失败分支，在有文件变化、已提交交接的情况下让官方 CodeAgent 写出后返回错误，读取运行详情并尝试人工续跑。

| 验证义务 | 证据 |
| --- | --- |
| 正预算下立即沿失败边传递 `agent_interrupted`，不派发正常后继或重试。没有失败边时对照运行失败待续跑和容器吸收失败后继续的结果 | Missing |
| 保留原错误、来源链、文件观察与已提交交接，仅排除交接遵从率。历史错误值不变 | Missing |
| 结构化输出错误、拒答及未知终止原因在非交互节点沿用原重试规则，在交互首轮停靠并展示阻塞项，均不归入无终态中断 | Missing |
