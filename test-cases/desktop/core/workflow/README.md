# Workflow 核心测试用例

本目录是工作流编排领域的 reviewer 风险导航图，与
[决策目录](../../../../decisions/desktop/core/workflow) 镜像。

架构边界和不变量来自
[节点运行时编排决策](../../../../decisions/desktop/core/workflow/0-node-runtime-orchestration.md)；首个
复合运行时（迭代节点）的落地承诺见
[迭代节点决策](../../../../decisions/desktop/core/workflow/20260915-iteration-composite-runtime.md)。
while 的独立轮池、上限两策略和早退见[while-Loop 决策](../../../../decisions/desktop/core/workflow/20261013-while-loop-with-durable-round-scopes.md)。
Agent 长任务的冻结配置及会话隔离见[静默策略决策](../../../../decisions/desktop/core/workflow/20261008-prompt-inactivity-policy.md)，当前计时、续期和到期规则见
[工作流有限与无限等待决策](../../../../decisions/desktop/core/workflow/20261123-workflow-agent-wait-limit.md)。
交互式节点的完成门禁、park 快照与 force 见
[交互式节点完成契约](../../../../decisions/desktop/core/workflow/20261021-interactive-node-completion.md)；
节点产出物声明（`completion.files`）见
[交互式节点产出物声明](../../../../decisions/desktop/core/workflow/20261023-interactive-deliverable-contract.md)；
运行时交付物清单（`completion.checklist`、宿主声明、人工确认与完成验收）见
[运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md)。

自动重试后的交付窗口与后继调度见[最终尝试产出决策](../../../../decisions/desktop/core/workflow/20261118-interactive-retry-output.md)。
自动 Agent 节点的自然语言判定阻塞、独立宿主 MCP 工具、复用停靠与原语重试见[自动 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261216-agent-task-verdict-blocking.md)；
交互式 Agent 节点的任务判定阻塞、可组合宿主能力与产出物过期复核见[交互式 Agent 节点任务未达标时阻塞工作流决策](../../../../decisions/desktop/core/workflow/20261221-interactive-agent-task-verdict-blocking.md)；
循环内交互式 Agent 的配置版本门禁、共享执行位置准入、同会话续修、容器结算与跨重启恢复见[循环内交互式 Agent 决策](../../../../decisions/desktop/core/workflow/20261222-scoped-interactive-agent-completion.md)。
工作流删除的活跃门禁、历史终态运行只读归档与孤儿快照同事务回收见[Desktop 工作流删除与历史运行解耦决策](../../../../decisions/desktop/core/workflow/20261217-workflow-delete-read-only-run-archive.md)。

## 阅读与维护规则

- 核心用例按业务风险组织，不按单元测试、集成测试或 crate 组织。
- 一个核心用例可以由纯状态测试、repository 测试和跨 adapter 测试共同证明。
- 只有在测试失败会直接说明某项验证义务不成立时，才把该测试列为代表性证据。
- 文件路径与用例标题共同构成稳定引用；代表性测试可以在 doc comment 中引用它们。

## 当前状态

节点运行时重构、区域机制与第一个 foreach 迭代复合运行时均已实现并验证：引擎核心经运行时注册表
分发，轮次与账本由持久化事实重算，编辑器通过显式复合区域入口维护成员图，运行视图按轮投影。
while-Loop 已实现独立轮池、上限两策略与早退清理；普通执行轮在重启时失败，显式 resume 重开第一轮。
循环内自动 Agent 任务判定阻塞使用实际执行位置共享停靠、重试、恢复与结算；直接证据和未覆盖的组合场景见[区域内任务判定用例](scoped-agent-task-verdict-blocking.md)。循环内交互式 Agent（第二阶段）ADR 已转为 `implemented`，核心验证义务与当前直接证据（含剩余缺口）见[循环内交互式 Agent 用例](scoped-interactive-agent-completion.md)。运行时交付物清单决策已转为 `approved`（实现尚未开始），核心验证义务与初始证据状态见[运行时交付物清单用例](runtime-deliverable-checklist.md)。证据状态按各文件中的验证义务持续维护。

| 文件 | 覆盖的风险面 |
| --- | --- |
| [runner-model-fallback.md](runner-model-fallback.md) | 运行者模型选择、重试与实际绑定 |
| [engine-parity.md](engine-parity.md) | 平图兼容；注册表分发及核心扫描范围的静态约束 |
| [region-and-loop.md](region-and-loop.md) | 区域黑盒与结构校验；DAG 不变量；轮次持久化；while 默认上限失败 |
| [while-loop.md](while-loop.md) | 独立轮池、同时 feedback、上限成功/失败、早退清理、恢复和显式 resume |
| [iteration-node.md](iteration-node.md) | 迭代节点启动边界、轮次事务性、错误策略与恢复；显式区域编辑、容器几何、级联删除与 Desktop 真实执行 |
| [stateless-recovery-and-hitl.md](stateless-recovery-and-hitl.md) | foreach 启动恢复；区域 HITL 历史边界与现行用例入口 |
| [runtime-forms.md](runtime-forms.md) | 快执行器锁内无 IO；session 归属；回报幂等 |
| [debug-from-selected-execution.md](debug-from-selected-execution.md) | 成员后缀、切支与未派发目标；终态归约、停稳栅栏、取消与启动清理；普通恢复、整次重启及快照切换的修订基线 |
| [variable-pool-boundary.md](variable-pool-boundary.md) | 一切节点形态经声明 owner 与类型校验写入 |
| [variable-aggregator.md](variable-aggregator.md) | 候选声明门禁、按声明顺序透传首个已赋值值、空值与无匹配失败、分支合流 |
| [invalidation-events.md](invalidation-events.md) | 失效事件不携带工作流状态，重查收敛 |
| [prompt-inactivity.md](prompt-inactivity.md) | 显式无限等待、冻结策略与展示、可归属进展续期、到期收敛与节点结果 |
| [interactive-node-completion.md](interactive-node-completion.md) | 交互式节点完成门禁、park 快照与 turn key、force 审计、cleanup 修复与区域边界 |
| [interactive-retry-output.md](interactive-retry-output.md) | 自动重试的最终输出窗口、重复完成与自动接受门禁、原会话恢复及 force 审计 |
| [interactive-deliverable-contract.md](interactive-deliverable-contract.md) | 产出物声明的文件判定、路径与 glob 边界、基线缺失降级、不支持字段与版本拒绝 |
| [first-turn-confirmation.md](first-turn-confirmation.md) | 首轮自动回合显式确认、异常停靠与等待参与分离、普通确认与 force 审计、旧快照兼容 |
| [node-failure-routing.md](node-failure-routing.md) | 节点能力与图校验、失败选路与重试边界、变量和聚合、容器结算、局部重算和降级兼容 |
| [script-node.md](script-node.md) | 脚本运行节点解析与路径边界、异步无会话约束、双通道 `ORA_OUTPUT_FILE` 校验、外部导入拒绝门禁、本机进程护栏与重启不重跑 |
| [resume-dependency-preflight.md](resume-dependency-preflight.md) | 续跑目标图实际恢复范围、解释器/Skill/MCP 预检、非活动路径与复合重放、过时计划拒绝与 checkpoint 恢复、延迟 Skill 冻结 |
| [resume-rejected-checkpoint-recovery.md](resume-rejected-checkpoint-recovery.md) | 回滚后错误恢复点、代次与来源门禁、归档文件恢复、差异确认与撤销快照 |
| [pre-rollback-checkpoint-byte-fidelity.md](pre-rollback-checkpoint-byte-fidelity.md) | 初次备份原始字节及存在状态、候选来源原子替换、固定恢复范围和多步回滚复核 |
| [failure-resume-script-confirmation.md](failure-resume-script-confirmation.md) | 续跑确认与依赖预检共用派发范围，回滚后正文、旧确认拒绝及实际派发字节边界 |
| [script-node-editor-dry-run.md](script-node-editor-dry-run.md) | 编辑态单节点 Mock 试跑无持久化、来源安全边界与临时工作目录、注册前取消与进程树清理、原始键校验与非破坏性 Schema 同步、过期结果防同步 |
| [agent-task-verdict-blocking.md](agent-task-verdict-blocking.md) | 自动 Agent 节点 `failureBlock` 校验与递增版本门禁、仅运行期宿主判定工具与 token 封存、Fail-Closed 阻塞状态机、回滚链文件变更汇总与原语重试、`force` 放行与 `Pending` 交互隔离、重启/局部调试与阻塞通知投影 |
| [interactive-agent-task-verdict-blocking.md](interactive-agent-task-verdict-blocking.md) | 交互式 Agent 节点 `failureBlock` 校验与 v7 版本次序、三成员可组合宿主能力集合与隔离端点、判定三态与截断/无信号边界、首轮 `confirmInitialTurn` + `force` 放行、产出物绑定与过期复核、`parkKind` 与判定优先通知投影 |
| [scoped-agent-task-verdict-blocking.md](scoped-agent-task-verdict-blocking.md) | 循环内自动 Agent 判定和版本门禁、执行位置重试与 force、项/轮结算、启动恢复与终态证据、历史回滚及原尝试通知定位 |
| [scoped-interactive-agent-completion.md](scoped-interactive-agent-completion.md) | 循环内交互式 Agent 配置与 v9 版本门禁、共享位置准入与会话隔离、完成门禁/判定续修与 force 审计、同项失败/`loopExit` 取消与并发、跨重启恢复及投影/通知/调试定位 |
| [debug-script-configuration.md](debug-script-configuration.md) | 运行内脚本配置白名单补丁与规范化回放、重算范围全组合确认、有效修订门禁与入口字节副本、恢复/重启基线一致性、独立降级闸门拦截与放行后旧版重启 |
| [workflow-delete-read-only-run-archive.md](workflow-delete-read-only-run-archive.md) | 工作流删除门禁（含普通取消）、终态运行只读归档与 `workflow_run_workflow_deleted` 拒绝、共享快照保留与孤儿快照同事务回收、脚本确认与删除的提交顺序、带回滚恢复双重检查、侧栏与详情展示、[旧客户端降级边界](workflow-delete-read-only-run-archive.md#archived-runs-bound-legacy-client-downgrade-support) |
| [shared-worktree-admission.md](shared-worktree-admission.md) | 实际工作树身份、执行共享与恢复独占、文件确认、其他写入口、停稳证据和原子降级 |
| [late-script-stop-cancel-fence.md](late-script-stop-cancel-fence.md) | 普通取消代次、实际脚本停稳证据、两道准入门禁独立及迟到解除 |
| [debug-dispatch-scope.md](debug-dispatch-scope.md) | 局部调试共用可能派发范围、旧分支改道、复合重放、精确 Skill 原子冻结、旧预览兼容 |
| [node-context-handoff.md](node-context-handoff.md) | 交接说明配置与严格版本门禁、宿主工具与能力持久化/降级迁移、最终尝试与阻塞强制放行封存、独立落盘与孤儿清理、直接前驱客观事实（重试链/并行观测/节点类型边界）、出处外壳转义与随机 nonce 定界、重试注入预算、U1 观察口径与界面提示 |
| [runtime-deliverable-checklist.md](runtime-deliverable-checklist.md) | 运行时交付物清单配置与 v10 版本门禁、清单项形状/路径与整份清单 4096 匹配上限、宿主声明工具与 token、封存修订与人工确认并发、payload `observation` 与 `missing`/`invalid`/`unconfirmed` 边界、未确认项检查与完成门禁、`force`/auto-accept/首轮收窄、判定绑定与 `mustChange` 降级、卡片分支与确认 diff、能力迁移降级与范围排除 |
| [codeagent-interruption.md](codeagent-interruption.md) | 官方 CodeAgent 写出后中断分类、失败路由与首发恢复许可 |
| [workflow-replay-guard.md](workflow-replay-guard.md) | 自动尝试链的绑定检查、静默不重发与失效会话重建 |
| [workflow-stage-layout.md](workflow-stage-layout.md) | 阶段布局跨格式往返与外来数据容错、按执行位置统计进度、跳过判定与分母、换快照及历史定位 |

根决策“后果与后续边界”中的预留项（并行迭代、嵌套循环、Code 沙箱、远程子工作流细节）
不登记核心用例：它们尚未构成系统承诺，待各自后续 ADR 批准后随其义务登记。节点级错误策略的
复合区域作用域最小切片（`FailurePropagation`）已随迭代节点决策落地，其用例在
`iteration-node.md`；节点级失败路由的验证义务见上表，代表性实现证据按各项义务登记。
