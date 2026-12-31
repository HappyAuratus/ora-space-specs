# 同轮引导核心用例

依据[向当前尝试追加文本](../../../../../decisions/desktop/core/agent/session/20261231-session-steering.md)。

## Only The Accepted Attempt Can Receive Steering

**风险**为消息进入其他连接、会话或重试。让两个会话共享 Agent，各启动一轮，分别令连接重建、静默重试、权限等待、停止与引导提交交错。对缺失、伪真和明确为真的能力各执行一次。

仅经验证且显式协商成功的普通会话在接受后可提交。旧令牌在物理尝试变化后失效。重复消息不产生第二次调用。不得从型号、插件名、历史回放推断能力。

| 验证义务（D1、D2） | 状态 | 证据与缺口 |
|---|---|---|
| 协商、版本限制与重连 | Partial | [正式版本与显式能力](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/connection/startup.rs#L381)。缺同一界面重连到不支持版本后的入口回归。 |
| 目标、互斥与重复提交 | Partial | [重试令牌失效](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/prompt_policy_tests.rs#L1982)、[过期目标与重复提交](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L12)、[工作流与托管授权等待拒绝](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L296)、[引导和 Enter 排队分离](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/packages/app-shell/src/features/chat/chat-view.test.tsx#L1783)。缺共享连接跨会话隔离和单轮 64 条边界的联合验证。 |

## Steering Never Starts A Turn

**风险**为原轮已结束却新开一轮，或停止使用户误判投递。向长回复追加改变下一步输出的短指令，再分别模拟空闲、晚回执、错误、意外新轮、断线与超时。

注入前后只有一次原提示和一个终态，输出可受影响且无需取消。明确拒绝保留原文。结果未知时暂停队列并隔离当前会话旧绑定，其他会话持续工作，不重发原提示或引导，不自动排队。原轮仍活动时可执行权限答复和停止。原轮已结束时，迟到授权应取消，且不能延长回执期限。确定未发送的文本只能由用户选择排队，空闲时转入暂停队列。超过 15 秒未回执不得为此打断仍在工作的原轮。意外开启新轮时立即撤销旧路由。

| 验证义务（D2、D3） | 状态 | 证据与缺口 |
|---|---|---|
| 实际注入与空闲拒绝 | Partial | [模拟回执分类与不回退到新提示](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/acp/src/tests.rs#L570)。[四组真实适配器的同轮输出与注入记录](https://github.com/ora-space/circus/issues/2808#issuecomment-8249635572)中，Claude 0.113.0 一次已接收但输出未匹配，独立重跑通过。缺真实适配器空闲时不开新轮的逐版本自动化证据。 |
| 竞态、取消与隔离 | Partial | [停止](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L12)、[卸载](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L16)、[回执期限](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L147)、[异常新轮与迟到授权](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L242)、[静默不重发](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L272)、[隔离后重建并恢复模型](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L371)、[队列等待和暂停](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/packages/chat/tests/steering.test.ts#L16)。缺原轮仍活动时停止或答复授权、引导超时而原轮继续、原轮未结束时适配器意外开新轮、等待期间断线和共享连接中相邻会话继续工作的断言。 |
| 未发送引导的手动转入 | Partial | [仅按原文和标识恢复，失败保留原文，清理失败重启后拒绝重复转入](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/packages/chat/tests/steering.test.ts#L107)。缺真实存储写入期间进程被终止的回归。 |

## Recover Exactly One Steering Record

**风险**为记录重复、丢失或进入错误分支。分别在收到回执、写历史和清理本地待核对文本之间崩溃。让原轮先返回并在恢复后创建分支。

只有历史已持久确认的引导可以清理。成功记录先于轮终态，重放和分支均只展示一次。同名不同尝试不得冲销。无确认记录时恢复为待核对，不重投、不覆盖新稿。旧历史仍能打开。

| 验证义务（D3、D4） | 状态 | 证据与缺口 |
|---|---|---|
| 持久化顺序、崩溃对账与分支 | Partial | [已构造历史的分支顺序与编辑边界](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/history/src/branch_tests.rs#L560)、[客户端重启恢复和模拟记录失败回执](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/packages/chat/tests/steering.test.ts#L16)、[已连接视图在结束前收到确认记录](https://github.com/ora-space/desktop/blob/95731f5abfdb5f12ae17689ce97c7619e5fd5c9b/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L423)。缺原终态先到时的实际落盘顺序、真实写入失败、各阶段崩溃注入、确认记录重放对账和回显去重验证。 |
