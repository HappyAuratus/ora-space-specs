# 同轮引导核心用例

依据[向当前尝试追加文本](../../../../../decisions/desktop/core/agent/session/20261231-session-steering.md)。

## Only The Accepted Attempt Can Receive Steering

**风险**为消息进入其他连接、会话或重试。让两个会话共享 Agent，各启动一轮，分别令连接重建、静默重试、权限等待、停止与引导提交交错。对缺失、伪真和明确为真的能力各执行一次。

仅经验证且显式协商成功的普通会话在接受后可提交。旧令牌在物理尝试变化后失效。重复消息不产生第二次调用。不得从型号、插件名、历史回放推断能力。

| 验证义务（D1、D2） | 状态 | 证据与缺口 |
|---|---|---|
| 协商、版本限制与重连 | Partial | [正式版本与显式能力](https://github.com/ora-space/desktop/blob/a623120402352993d6c5c679be8d52c2b53ce284/crates/agent-runtime/src/connection/startup.rs#L381)。缺同一界面重连到不支持版本后的入口回归。 |
| 目标、互斥与重复提交 | Partial | [重试令牌失效](https://github.com/ora-space/desktop/blob/a623120402352993d6c5c679be8d52c2b53ce284/crates/agent-runtime/src/steering.rs#L48)、[过期目标、冲突文本、重复调用与出站次数](https://github.com/ora-space/desktop/blob/a623120402352993d6c5c679be8d52c2b53ce284/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L12)、[显式引导和 Enter 排队分离](https://github.com/ora-space/desktop/blob/a623120402352993d6c5c679be8d52c2b53ce284/packages/app-shell/src/features/chat/chat-view.test.tsx#L1783)。缺共享连接的跨会话、工作流和权限等待组合测试。 |

## Steering Never Starts A Turn

**风险**为原轮已结束却新开一轮，或停止使用户误判投递。向长回复追加改变下一步输出的短指令，再分别模拟空闲、晚回执、错误、意外新轮、断线与超时。

注入前后只有一次原提示和一个终态，输出可受影响且无需取消。明确拒绝保留原文。结果未知时暂停队列并隔离当前会话旧绑定，其他会话持续工作，不重发原提示或引导，不自动排队。等待期间仍可执行权限答复和停止。超过 15 秒未回执不得为此打断仍在工作的原轮。意外开启新轮时立即撤销旧路由。

| 验证义务（D2、D3） | 状态 | 证据与缺口 |
|---|---|---|
| 实际注入与空闲拒绝 | Partial | [关联请求、空闲拒绝与回执分类](https://github.com/ora-space/desktop/blob/a623120402352993d6c5c679be8d52c2b53ce284/crates/acp/src/tests.rs#L570)。真实 Codex ACP 2.18.0 和 Claude Agent ACP 0.89.0、0.113.0、0.120.1 的同轮改写已人工验证，缺逐版本自动化端到端回归。 |
| 竞态、取消与隔离 | Partial | [原轮先结束后停止或卸载](https://github.com/ora-space/desktop/blob/a623120402352993d6c5c679be8d52c2b53ce284/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L12)、[等待回执不重置期限](https://github.com/ora-space/desktop/blob/a623120402352993d6c5c679be8d52c2b53ce284/crates/agent-runtime/src/prompt_policy_tests/steering_tests.rs#L147)、[队列等待和暂停](https://github.com/ora-space/desktop/blob/a623120402352993d6c5c679be8d52c2b53ce284/packages/chat/tests/steering.test.ts#L16)。缺共享连接断线后模型恢复及邻接会话继续工作的联合断言。 |

## Recover Exactly One Steering Record

**风险**为记录重复、丢失或进入错误分支。分别在收到回执、写历史和清理本地待核对文本之间崩溃。让原轮先返回并在恢复后创建分支。

只有历史已持久确认的引导可以清理。成功记录先于轮终态，重放和分支均只展示一次。同名不同尝试不得冲销。无确认记录时恢复为待核对，不重投、不覆盖新稿。旧历史仍能打开。

| 验证义务（D3、D4） | 状态 | 证据与缺口 |
|---|---|---|
| 持久化顺序、崩溃对账与分支 | Partial | [分支顺序与编辑边界](https://github.com/ora-space/desktop/blob/a623120402352993d6c5c679be8d52c2b53ce284/crates/history/src/branch_tests.rs#L560)、[待核对文本重启恢复和记录失败](https://github.com/ora-space/desktop/blob/a623120402352993d6c5c679be8d52c2b53ce284/packages/chat/tests/steering.test.ts#L16)。缺持久化各阶段崩溃注入、已写入记录重放对账和适配器回显去重的联合验证。 |
