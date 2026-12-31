# Session 核心测试用例

本目录镜像 session 决策领域；会话根决策的验证义务见
[会话身份、绑定历史与统一诊断](identity-bindings-and-diagnostics.md)。

| 用例文件 | 风险面 |
| --- | --- |
| [identity-bindings-and-diagnostics.md](identity-bindings-and-diagnostics.md) | 切换与重复绑定、并发读取、历史降级、未创建状态、重试与循环归属、批量隔离、统一入口及暴露边界 |
| [session-steering.md](session-steering.md) | 引导能力、目标尝试、回执隔离、崩溃恢复与分支 |
| [queued-follow-ups.md](queued-follow-ups.md) | 队列顺序、目标确认、草稿保护、超时与投递恢复 |
| [managed-chat-workspace.md](managed-chat-workspace.md) | 无项目首发、逐次授权、绑定恢复、记录删除与独立交付的文件回收 |

[长历史流式绑定投影决策](../../../../../decisions/desktop/core/agent/session/20261211-streaming-binding-history-projection.md)（`implemented`，代表性证据固定于 desktop `b00c8d79d8a77cd6941f4f748572e9a92f150f11`，对应 [desktop#930](https://github.com/ora-space/desktop/pull/930)）的验证义务：

| 用例文件 | 风险面 |
| --- | --- |
| [streaming-binding-history-projection.md](streaming-binding-history-projection.md) | > 8 MiB 长历史流式绑定投影与读取缓冲高水位、`Update` 同 `seq` 兼容与绑定及跨类型同 `seq` 冲突失败关闭、三层资源上限与扫描期 1 GiB 字节预算及诊断定位、超长行常量内存与线性时间语法校验、进程内 `(path, len, mtime)` 缓存命中可读性核验、失效与回收 |

[同 Agent 重建绑定历史决策](../../../../../decisions/desktop/core/agent/session/20261211-record-rebuilt-binding-in-history.md)（`implemented`，代表性证据固定于 desktop 合并提交 `c050fb4773ee19f98b99e640b2ae912201518d94`，对应 [desktop#931](https://github.com/ora-space/desktop/pull/931)）的验证义务：

| 用例文件 | 风险面 |
| --- | --- |
| [rebuilt-binding-history.md](rebuilt-binding-history.md) | 单次/连续同 Agent 重建与重建后跨 Agent 切换的诊断段与原生会话归属（保留 D5 前提与优先级）、空历史重建仍结算交接并提交绑定、重建历史读取失败不结算不提交、`update_session_binding` 失败保护、跨 Agent 切换后重启再重建单条 `HandoffDelivered` 结算、两行间崩溃安全重交、`render_handoff` 回合内注释与转写前言（含首次重建不归给接收方与 D1.3 `Recorded` 路径保留跨 Agent 前言）、升级前未记录重建兼容 |

[会话选项决策](../../../../../decisions/desktop/core/agent/session/20261125-session-options-single-source.md)（`implemented`，代表性证据固定于 desktop `d35f4d1a`）的验证义务：

| 用例文件 | 风险面 |
| --- | --- |
| [options-source-and-order.md](options-source-and-order.md) | 答复与推送的先后、建立和恢复时的旧推送、重建后的旧绑定、设置的返回、在途设置的收尾 |
| [options-delivery.md](options-delivery.md) | 流开头的选项、广播与查询、取回与流的先后、失去 provider、发起设置的视图 |

[会话分支与历史编辑决策](../../../../../decisions/desktop/core/agent/session/20261225-session-branching-and-history-edit.md)（`implemented`，代表性证据固定于 desktop 合并提交 `45601b53acdfb249b1c81c0738fb43093adf1852`，对应 [desktop#1142](https://github.com/ora-space/desktop/pull/1142) 与 [desktop#1149](https://github.com/ora-space/desktop/pull/1149)）的验证义务：

| 用例文件 | 风险面 |
| --- | --- |
| [session-branch-lineage-and-snapshot.md](session-branch-lineage-and-snapshot.md) | M1：谱系锚点与快照截取点分离（含剥离 `AgentSwitched`/尾补 `Gap` 偏移）、快照剥离/自身 `Meta`、稳定锚点契约（`LoadSessionEvent`/`PromptAccepted`/`Completed.turn_ended_seq`）、连续编辑与跨代前缀编辑/轮后分叉归属及版本计数、坏行尾补 `Gap` 不覆盖已有 `seq` 且绑定诊断 `Incomplete`、删父不级联与独立可读 |
| [session-branch-runtime-and-recovery.md](session-branch-runtime-and-recovery.md) | M2：运行态互斥与双击幂等、创建顺序与首轮分离及 `PromptAccepted`、分支待交付（重启/重建/换绑/空前缀/每次转写轮次无输出失败含连续两次失败）、128 KiB 转写预算（计发送前改写）分级收敛、工作区条件确认与大仓异步限时检查、标题沿用并锁定 |
| [session-branch-edit-and-navigation.md](session-branch-edit-and-navigation.md) | M3：仅用户消息编辑与附件/Skill 回填、`mcp_selection` 原样继承（`Explicit` 失败关闭）且不继承 `host_capabilities`/权限审批、模型/mode 可验证继承与轻量提示、根会话折叠与版本切换/删除后计数与组标题兜底/分界条/来源删除自愈、按 `session_id` 隔离状态与搜索去重预留 |

子领域 MCP 的验证义务保留在 [mcp](mcp/) 下。

子领域 skill 镜像 [Skill 会话清单决策](../../../../../decisions/desktop/core/agent/session/skill/0-skill-catalog-from-storage-paths.md)
（`implemented`，代表性证据固定于 `desktop#827`）：

| 用例文件 | 风险面 |
| --- | --- |
| [skill/catalog-delivery.md](skill/catalog-delivery.md) | 首条全量、读取失败保护、路径增量、记录丢失后重发、清单块位置、Workspace 不写入与发送不等待 |
| [skill/session-setup-and-hosts.md](skill/session-setup-and-hosts.md) | 可读根的能力协商、Node host 为空、旧 `effectResources` 兼容 |
| [skill/workflow-skill-resolution.md](skill/workflow-skill-resolution.md) | 工作流只冻结 skill ID 与调用名、同名裸名 `workflow_skill_ambiguous` 拒绝、派发时精确 ID 解析、缺失时的 Skill 依赖错误 |
| [skill/chat-selected-skill.md](skill/chat-selected-skill.md) | 聊天中选中的 Skill 按 Catalog ID 解析、带序号标记与路径对应、历史保留原文、不可用时拒绝整条消息并保留草稿 |
| [skill/legacy-effect-cleanup.md](skill/legacy-effect-cleanup.md) | 升级时只删除与账本完全匹配的旧受管目录、pre-0025 原子备份与不可逆降级拒绝 |
| [skill/server-side-skill-loading.md](skill/server-side-skill-loading.md) | SSH 项目的清单只含编号、按编号加载完整的服务器副本、加载没有完成时不返回正文也不改用本机路径、只上传 Skill 自己的目录、副本清理；承接[远程项目的 Skill 决策](../../../../../decisions/desktop/core/agent/session/skill/20261222-server-side-skills-for-ssh-workspace.md)（`approved`，代表性证据待实现合并后回填），SSH 远程项目其余用例见 [remote-workspace](../../remote-workspace/README.md) |

[对话入口与编辑版本决策](../../../../../decisions/desktop/core/agent/session/20261226-session-entry-edit-versions.md)（`implemented`，代表性证据固定于 desktop 提交 `e7c75e1a96e1bb7a585ba313448fcad23b934fc5`，对应 [desktop#1211](https://github.com/ora-space/desktop/pull/1211)）的验证义务：

| 用例文件 | 风险面 |
| --- | --- |
| [session-entry-edit-versions.md](session-entry-edit-versions.md) | 嵌套编辑、标题与手动名、旧库归属、分支编号、运行隔离和入口删除恢复 |
