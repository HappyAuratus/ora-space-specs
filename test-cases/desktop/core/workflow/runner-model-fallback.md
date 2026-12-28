# 工作流执行器选择与恢复

决策依据为[固定节点模型](../../../../decisions/desktop/core/workflow/20261228-explicit-node-model.md)和[运行者模型选择](../../../../decisions/desktop/core/workflow/20261226-runner-model-fallback.md)中仍适用的显式回退规则。

标为「补充分支」的证据来自尚未合入 Desktop 主线的改动，合入后须用最终提交的固定链接替换。

## Capture the personal preference once at creation

- 风险与前置状态为个人默认 Agent 和 CodeAgent 不同，目录异步返回，上次使用的模型可能已经退役。
- 在普通、循环和迭代中创建节点，切图或取消后再返回目录。成功时按固定节点模型 D1 优先使用同一 Agent 仍提供的记忆值，再取声明默认。都没有时等待手选。无候选时允许恢复重试。
- 禁止静默写首项、占位值、跨 Agent 同名值或重复创建。取消后不得补建。

| 验证义务 | 证据 |
| --- | --- |
| 延迟、取消、重试与单次创建 | Partial。[延迟与切图](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/packages/app-shell/src/features/workflow-editor/workflow-marketplace.test.tsx#L363)、[取消选择](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/packages/app-shell/src/features/workflow-editor/workflow-marketplace.test.tsx#L453)、[工作区读取失败后恢复目录](https://github.com/ora-space/desktop/blob/b8a050def7057fe275c51a7c6024ffb85b69c995/packages/app-shell/src/features/workflow-editor/use-workflow-agent-models.test.tsx#L391)。尚缺取消后目录才返回时不补建、点击创建弹窗的重试后只创建一次的直接断言。 |
| 默认来源、显式改选及刷新后稳定性 | Partial。[个人偏好顺序](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/packages/app-shell/src/features/workflow-editor/new-agent-model.test.ts#L26)、[嵌套节点与手选保持](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/packages/app-shell/src/features/workflow-editor/workflow-marketplace.test.tsx#L490)、[刷新失败的手选列表](https://github.com/ora-space/desktop/blob/b8a050def7057fe275c51a7c6024ffb85b69c995/packages/app-shell/src/features/workflow-editor/use-workflow-agent-models.test.tsx#L229)和[重连后重新发现](https://github.com/ora-space/desktop/blob/b8a050def7057fe275c51a7c6024ffb85b69c995/packages/app-shell/src/features/workflow-editor/use-workflow-agent-models.test.tsx#L361)。记忆模型的优先级只有纯函数证据，尚缺编辑器实际读取该偏好和更改个人偏好后已有节点保持原组合的直接断言。 |
| 首次保存前后撤销重做与重开恢复对应版本 | Covered。[首次保存前后撤销与重做，切图后重新打开](https://github.com/ora-space/desktop/blob/b8a050def7057fe275c51a7c6024ffb85b69c995/packages/app-shell/src/features/workflow-editor/workflow-marketplace.test.tsx#L551) |

## Reject incomplete executors before dispatch

- 风险与前置状态为可用节点与缺配置的嵌套节点混合，开发构建可能曾写入保留值。
- 打开或导入缺失或为 null 的配置和执行器、任一 ID 缺失、为空白或为 `@auto` 的图。切图、编辑其他字段、保存重开时禁止自动补写。
- 按固定节点模型 D3，启动和整次重启检查整图，续跑、重试和局部调试检查本次可能派发的节点。范围内有问题时列全问题节点，所有 Agent 零收件。范围外残缺节点不扩大局部校验范围。

| 验证义务 | 证据 |
| --- | --- |
| 输入可修正、源配置保持和历史只读回看 | Partial。[缺配置和残留标记的取消、保存与重开](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/packages/app-shell/src/features/workflow-editor/workflow-marketplace.test.tsx#L408)、[空配置修正](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L951)。缺少各类残缺输入的历史只读回看矩阵 |
| 全图与恢复路径校验范围和零发送 | Partial。[混合嵌套图全量报错与零收件](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_routing.rs#L97)、[残缺组合](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L60)、[续跑](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/crates/backend/src/workflow/run/operations/precheck_tests.rs#L750)和[停靠尝试保护](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/crates/backend/src/workflow/run/debug_tests.rs#L350)。未逐一验证范围外残缺节点不影响局部执行 |
| 冻结版本不变，修正草稿重新发布后可运行 | Partial。[重建修正图后收件](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_routing.rs#L146)使用独立环境，未直接比对同一数据库内修正前后的冻结版本 |

## Resolve preferences without changing the graph

- 风险与前置状态：同一发布版本在不同机器拥有不同模型，早到的目录可能覆盖作者偏好。
- 同一文件或市场版本分别先打开设置和直接运行。个人默认不同但原组合可用时使用作者选择。再移除、禁用原 Agent 或下架模型，最后恢复原组合。
- 按固定节点模型 D2 比对画布、面板、绑定、实际收件和详情。目录、偏好和限制相同且握手确认可用时，预估与首发一致。预估后改变目录、握手或准入必须重新核对。禁止改写源图、把查询失败当下架或按显示名匹配。
- 官方 CodeAgent 遇到策略、凭据拒绝或原因不明的失败时整链停止，即使仍有可用候选也不得向其发送。

| 验证义务 | 证据 |
| --- | --- |
| 跨用户选择与旧图不变性 | Partial。[运行偏好指向另一可用 Agent 时只有作者所选 Agent 收件（`restart_once`）](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_routing.rs#L17)、[本地 `.orax` 导入后直接运行，草稿与发布图保持原值](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_retry/portable.rs#L72)、[市场安装后按作者所选模型收件，派发与重启均保留原图（`market_binding`）](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_marketplace.rs#L509)。尚缺运行者默认指向另一可用 Agent 时，在同一次派发中直接断言收件 Agent 和模型均为作者选择。 |
| 设置与直接首发一致，目录变化后重新准入 | Partial。[文件导入后预览与直接首发](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_marketplace.rs#L60)、[市场安装与预览后下架](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_marketplace.rs#L509)、[握手拒绝](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L149)、[已安装插件状态未知](https://github.com/ora-space/desktop/blob/b8a050def7057fe275c51a7c6024ffb85b69c995/packages/app-shell/src/features/workflow-editor/local-model-preview.test.ts#L31)。设置页比对只在本地启用 `ORA_CHECK_WORKFLOW_EDITOR=1` 时执行。尚缺同一市场版本打开设置与跳过设置直接首发的对照。 |
| Agent 更新期间暂时缺席时的派发 | Missing。尚无覆盖更新期间和恢复就绪后的直接派发测试。已有复现记录显示无替代候选时立即失败且需要人工续跑。 [复现记录](https://github.com/ora-space/circus/issues/2599) |
| 两层开关和完整 MCP 准入 | Partial。[节点与运行限制](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L167)与[启动及 MCP 准入](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_routing.rs#L17)。尚缺多项 MCP 中只有部分获准时的逐候选收件断言，以及限制为原 Agent 时改用该 Agent 其他可用模型的直接断言。 |
| 托管拒绝终止整个候选链 | Partial。[未知故障时两个候选均零收件](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_routing.rs#L17)。策略与凭据拒绝未分别验证每个候选的收件次数。 |

## Respect the first admitted prompt across retries

- 风险与前置状态：同一节点可能已经调用工具，或在取消时仍有未绑定会话。
- 触发：切换前取消、清理失败、首轮鉴权或额度失败、历史轮有输出后再次失败、人工续跑。
- 按运行者模型选择 D3 和[重试边界](../../../../decisions/desktop/core/workflow/20261226-workflow-replay-guard.md)，清理确认后才允许备用会话，绑定后不自动重派。禁止无证据重放或绕过部门管控。

| 验证义务 | 证据 |
| --- | --- |
| D3 清理隔离与取消竞争 | Partial。[取消后等待退出](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L551)和[改动期间等待隔离](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_debug.rs#L771)。未直接覆盖候选间切换与取消同时发生 |
| 跨尝试锁定和无额外发送 | Covered。[绑定后的切换失败无重试](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/e2e/tests/desktop/core/session/tests/workflow_routing.rs#L70)和[历史截断不重派](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/crates/backend/src/workflow/run/retry_edge_tests.rs#L123) |

## Project the actual binding consistently

- 风险与前置状态：原图与实际模型不同，节点可处于交互、失败或完成状态。
- 触发：绑定提交或被取消拒绝，重复推送切换事件，查询节点、失败诊断、交接和资产影响。
- 必须按 D4 区分请求与实际绑定，保留选择和排除原因。禁止误报被拒绝的会话，禁止通知抢焦点或泄露凭据。

| 验证义务 | 证据 |
| --- | --- |
| 绑定原子性 | Partial。[取消后拒绝绑定](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/crates/db/src/repository_tests.rs#L765)。缺少绑定与路由证据写入同时失败的故障注入 |
| 跨入口投影一致性和旧记录兼容 | Partial。[未绑定详情](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/packages/app-shell/src/features/workflow-run/run-act-inspector.test.tsx#L157)、[实际绑定与资产归属](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/crates/backend/src/workflow/run/operations/precheck_tests.rs#L109)。缺少同一旧记录在交接和失败诊断中的对照 |
| 提示去重与运行隔离 | Covered。[按运行和目标去重](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/packages/app-shell/src/state/hooks/use-app-events.test.ts#L23)与[保留焦点和输入](https://github.com/ora-space/desktop/blob/b002f1bda5fac6e527220c17dca0dfbd6af8c1ac/packages/app-shell/src/state/hooks/workflow-model-notice.test.tsx#L14) |
