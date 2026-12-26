# 官方 CodeAgent 工作流中断

依据[写出后中断的失败路由](../../../../decisions/desktop/core/workflow/20261226-codeagent-interruption.md)。

## Treat the first accepted send as the boundary in every attempt

依据 D1。工作流可能已调用外部工具，重复派发会再次产生副作用。分别绑定官方 CodeAgent 和其他 Agent，配置正重试预算，在首次和后续尝试中模拟写出前失败、写出后返回错误、断连、静默重发失败和无终态。

| 验证义务 | 证据 |
| --- | --- |
| 每次尝试都以首次写出为界。只对官方 CodeAgent 写出后中断禁止节点自动重派，不切换目标。其他 Agent 与写出前失败保持原分类 | Missing |
| 长工具执行、有效进展及无界等待不触发新时限。静默策略用尽才结算，重发不能清除已写出事实 | Missing |
| 交互首轮确认取消后停靠原会话，丢失终态则失败。明确的用户停止非交互会话、停止运行和 Loop 退出不激活失败边 | Missing |

## Route an interruption without consuming another attempt

依据 D2。已有图可能依赖旧错误类型。分别启用和禁用失败分支，在有文件变化、已提交交接的情况下让官方 CodeAgent 写出后返回错误，读取运行详情并尝试人工续跑。

| 验证义务 | 证据 |
| --- | --- |
| 正预算下立即沿失败边传递 `agent_interrupted`，不派发正常后继或重试。没有失败边时等待人工续跑 | Missing |
| 保留原错误、来源链、文件观察与已提交交接，仅排除交接遵从率。历史错误值不变 | Missing |
| 结构化输出错误、拒答及未知终止原因沿用原重试规则，不归入中断 | Missing |
