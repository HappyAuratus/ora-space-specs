# 运行时交付物清单核心用例

本文件是[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md)的核心用例。ADR 当前为 `approved`，实现尚未开始：下列验证义务的直接证据状态均为 `Missing`（不引用未合并实现），实现落地后按固定 commit 回填 `Covered`/`Partial`/`Missing`。本文件按业务风险覆盖配置与版本、清单项与规模、宿主声明、封存修订、人工确认与并发、持久化与投影边界、完成门禁、force/auto-accept/首轮收窄、任务判定与 `mustChange` 降级、卡片分支与恢复、能力迁移与范围排除。

## Runtime Checklist Configuration Version Gate And Editor Boundaries Stay Closed

### 风险

低版本客户端静默丢弃 `checklist` 或漏改逐版本枚举比较，导致「清单 + 判定」或「清单 + 交接」无法保存/导入或配置被绕过；`end_turn`、容器成员或非交互节点带着清单通过校验；编辑器在删除最后静态文件、关闭交互或切换到 `end_turn` 时丢失或留下非法清单；旧版 Desktop 打开 v10 图或已停靠 v10 运行行时静默恢复。

### 前置状态

- 根级平图交互式 Agent 节点分别携带 `completion.checklist: true`、仅静态 `files`、`files + checklist: true`、`failureBlock`、`handoff: true`、`autoAcceptAgentCompletion` 等组合，覆盖 `completionSignal: "agent"`/`"end_turn"`/缺省与 `schemaVersion: 3..=10`；
- `foreach`/`while` 容器成员分别不带清单并写 `schemaVersion: 10`、携带清单；非交互节点与自动 Agent 节点尝试启用清单；
- 非法配置：`checklist: false`/`null`/非布尔、未知子字段、空 `completion: {}`、`criteria`；
- 最高支持 9 的旧端基线与磁盘上已停靠的 v10 运行样本。

### 触发

图保存与解析、编辑器开关与版本选择、`workflow-mock` 校验、`workflow-transfer` 导入导出、graph codec 往返；旧端选择 v10 图或启动清理已停靠 v10 运行。

### 必须成立

- 启用清单要求 `completion.checklist: true`、`agentConfig.schemaVersion: 10`、根级平图、`interactive: true`、显式 `completionSignal: "agent"`；`files` 可省略但 `files` 与 `checklist: true` 至少其一；`checklist` 仅接受布尔 `true`；`criteria` 继续拒绝；
- 容器成员写 `schemaVersion: 10` 但不带 `checklist` 仍然合法；容器成员、`end_turn`/缺省策略、非交互节点启用清单一律拒绝；
- v10 是 v9 的超集，v4–v9 字段在 v10 下保持原语义；v10 与判定或交接同时启用可保存、导入并执行；
- TypeScript 侧逐版本枚举改为最低版本比较（`validation.ts`、`workflow-transfer.ts`）且 `workflowAgentConfigVersion` 最先判断清单再返回 `10`；
- 编辑器三处修正：删除最后一个静态文件时保留 `completion.checklist: true`；关闭「交互」时同步移除 `checklist`（必要时清理 `completion`）；切换到 `end_turn` 时像 `failureBlock` 一样拦截/禁用（先关闭清单），关闭清单按最低能力版本规则回落；中英文提示同步；
- v3–v9 旧图行为不变；旧端显式拒绝 v10 图，打开已停靠 v10 运行按 `InvalidPending`/`FailRun` 失败关闭并保全证据；
- Rust、TS、mock、transfer、codec 与编辑器一致。

### 禁止结果

- `checklist: false`/`null`/非布尔或未知子字段被接受或静默归一化；容器、`end_turn` 或非交互节点带清单通过校验；容器成员写 v10 但不带清单被误拒；
- 编辑器丢失清单或留下非法清单；旧端静默剥离字段执行 v10；TS 漏改版本比较导致清单与判定/交接组合无法保存或导入。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| Rust/TS/mock/transfer/codec 接受 v10 门槛、`checklist: true` 合法形状与 `files` 可选至少其一，拒绝 `end_turn`/容器/非交互/`false`/`null`/非布尔/未知子字段，容器写 v10 不带清单合法 | 尚未实现，无直接证据 | `Missing` |
| v10 与判定或交接同时启用可保存/导入并执行；TS 改最低版本比较且 `workflowAgentConfigVersion` 先判清单 | 尚未实现，无直接证据 | `Missing` |
| 编辑器三处修正、开关作用范围、版本回落与双语禁用提示 | 尚未实现，无直接证据 | `Missing` |
| v3–v9 旧图行为不变；旧端拒绝 v10 图并失败关闭已停靠 v10 运行 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D1、D5.8、D8.5、D9.4、不变量 2、19。

## Runtime Checklist Items Path Boundaries And Whole List 4096 Cap Stay Deterministic

### 风险

非法路径、重复 `path`、空 items 或超大/无字面量模式让 Agent 绕过确认、撤回清单或把 Git 忽略目录送入摘要与判定 payload；一个超限项掩盖其他项真实文件缺失；非法声明部分生效或覆盖此前合法声明；请求体超出 64 KiB 导致未定义行为。

### 前置状态

- 合法清单项覆盖 `path` 与 `mustChange` 缺省/显式值、`description` 边界、最小 glob（`*`、`**`、`?`）、与静态 `completion.files` 同路径或不同路径共存；
- 非法输入：空 items、第 33 项、超 512 字节路径、绝对路径/`..`/`.`/反斜杠/控制字符/保留名/盘符/`[]`/`{}`/`!` 取反、无字面量段模式（`**`、`*`、`**/*`）、重复 `path`、显式 `null` `mustChange`、未知字段、空/超长/控制字符 `description`；
- 规模样本：整份清单匹配路径去重后恰好 4096 与 4097 个文件；一个合法含字面量段的宽模式（如 `reports/**`）匹配量过大导致整份清单超限，而另一项确实不存在；多个项合计超过 4096 但每项都小于 4096；启用 `failureBlock` 与静态 files 并存；
- 请求体样本：`description` 含大量 emoji 转义导致整体超过 64 KiB。

### 触发

调用 `ora_declare_workflow_checklist`、图校验与编辑器保存、完成门禁与任务判定观察。

### 必须成立

- 清单项为 `{path, mustChange?, description?}`，共 1–32 项；至少 1 项，空 items 被拒绝，Agent 不能撤回成空清单；`path` 唯一、非空、≤512 UTF-8 字节并符合最小路径/glob 集合；拒绝没有任何字面量段的模式；`mustChange` 缺省为 `false`、显式 `null` 拒绝；`description` 去首尾空白后 1–200 Unicode 标量纯文本；与静态 `completion.files` 可共存；
- 非法 item、未知字段、重复 `path`、超出 64 KiB 请求体都使整次声明被拒绝，不部分接受、不静默归一化、不覆盖该 attempt 此前合法声明；
- 在计算内容摘要前先对整份清单的匹配路径去重计数，去重后合计上限为 **4096**（不按项配额）；未超限时各匹配项照常判存在与变更；
- 超过 4096 时按项处理：每一项存在性仍照常检查（有匹配即存在，无匹配仍报 `checklist_item_missing`）；被完整枚举并取得摘要的项照常判断；只有未完整枚举/超限项的 `mustChange` 判无法判定（`file_check_unavailable` warning 并写入 `observation.undecidablePaths`）；`mustChange: false` 项存在性不受影响；
- 启用 `failureBlock` 时清单侧超限或未完整枚举使 `declaredFiles` 合并观察整体不完整并 fail-closed 为 `task_verdict_expired`；静态 `completion.files` 自身 blockers 独立计算，不因合并观察超限而改变。

### 禁止结果

- 空清单或第 33 项被接受；无字面量段模式匹配 `node_modules` 等 Git 忽略目录并进入摘要/判定 payload；按项 4096 导致 32 项合计十几万路径；
- 一个超限项使其他项真实缺失被放过或不再报 `checklist_item_missing`；因超限把存在性误判为缺失或把未完整枚举项 `mustChange` 误判为已变更/未变更；静态 files blockers 被合并观察超限连带改变；
- 非法声明部分生效或覆盖此前合法声明；超 64 KiB 请求体被截断或部分接受。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 清单项形状、1–32、不能撤回为空、路径 ≤512B 与最小 glob、拒绝无字面量段模式/重复/未知/显式 null、`description` 1–200 纯文本、与静态 files 共存 | 尚未实现，无直接证据 | `Missing` |
| 非法声明与超 64 KiB 请求体整体拒绝且不覆盖此前合法声明；非法工具调用不覆盖最后合法声明 | 尚未实现，无直接证据 | `Missing` |
| 整份清单去重合计 4096 上限（先计数后摘要）；超限按项处理：其他项存在性照常检查、未完整枚举项仅 `mustChange` 降级 warning 记入 `observation.undecidablePaths`、完整枚举项照常判变更；`declaredFiles` 合并观察不完整整体过期；静态 files blockers 独立 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D2、D6.2、D7.3、不变量 3、4。

## Checklist Host Capability Endpoint Tokens And Instructions Stay Isolated

### 风险

声明工具泄露到普通会话或插件 MCP 白名单；清单 token 与完成/判定/交接 token 混用、旧 token 覆盖新回合；工具被当作完成信号或改变 `completion.ready`；不支持 HTTP MCP 的 Agent 被伪装成功；重启恢复丢失声明工具导致新回合无法声明。

### 前置状态

- 根级交互式启用清单节点分别组合 `handoff: true`、`failureBlock`、`completionSignal: "agent"`、`autoAcceptAgentCompletion`；自动节点与非清单节点；
- 端点 `/mcp/{token}`、`/mcp/verdict/{token}`、`/mcp/handoff/{token}` 与新 `/mcp/checklist/{token}` 同时可用；会话持久化与重启懒恢复场景；
- 同一 attempt 多次合法调用、非法参数/错误 token、跨工具 token、跨节点 token、重发/续轮/取消/离开 `Pending`/`Running`/`loopExit`/调试撤回后的迟到调用；
- `http_mcp_supported == false` 的 Agent 与宿主 MCP 初始化/注入失败场景。

### 触发

创建或懒恢复会话、物理发送 prompt 与重发、调用 `ora_declare_workflow_checklist`、park 封存、取消/调试撤回、读取指令块。

### 必须成立

- `SessionHostCapabilities` 四成员固定顺序 `workflow_completion,workflow_handoff,workflow_task_verdict,workflow_checklist`，空集 `'none'`；启用清单的交互式节点能力集合含 `workflow_completion` 与 `workflow_checklist`（按需含 `workflow_task_verdict`/`workflow_handoff`）；`RuntimeOnly` 自动会话持久 `'none'`；
- `SessionMcpHost::for_capabilities`/`supports_capability`/`with_host_servers`、`bootstrap`（`ora-workflow-checklist`）、`start.rs` 启动可用性校验与 `view_for_session` 单成员/组合视图接入新成员；重启懒恢复后新回合仍能声明；
- `/mcp/checklist/{server_token}` 只暴露 `ora_declare_workflow_checklist`，与其他三端点隔离；请求体 64 KiB 与 10 秒预算沿用；
- 工具请求 `{attemptToken, items}`，成功 `{accepted: true, declarationId}`，失败 `isError: true` 与稳定原因；同 attempt 最后合法生效、同内容幂等返回同一 `declarationId`、非法调用不覆盖此前合法声明；工具不分配 `revision`；基础设施注入失败按运行期故障处理而非伪装已声明；
- 每次物理发送签发 checklist 专用 per-attempt token，绑定 `(nodeRunId, attemptId)`，与完成/判定/交接 token 独立互不通用；重发/续轮先撤销再签发；旧/迟到/跨节点调用返回 `stale_attempt`/`not_awaiting` 且不改变状态；封存与撤销同串行锁；
- 每轮 host-only 指令附当前已封存清单与确认状态（`current` 路径/摘要、`revision`/digest、确认状态或旧确认失效），要求无变化不重复声明并告知上一轮被丢弃的声明未生效；指令块不进入用户 prompt、转写、`SessionMcpSelection::Explicit`、冻结图 `mcps`、插件白名单或 `outputContract`；
- 不因 `http_mcp_supported == false` 改变注入决策或伪装成功；不支持 HTTP MCP 的 Agent 表现为未声明并停在 `checklist_missing`。

### 禁止结果

- 清单工具出现在插件 MCP 白名单或普通会话；四类 token 混用或旧 token 覆盖新状态；工具置完成信号、完成节点或改变 `completion.ready`；
- 指令块写入用户 prompt 或对话转写；不支持 HTTP MCP 时被记为已声明；重启后已启用节点丢失声明能力。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 能力成员选择与持久化（含判定/交接组合）、`RuntimeOnly` 仍 `'none'`、`bootstrap`/`view_for_session`/`supports_capability`/`start.rs` 恢复接入 | 尚未实现，无直接证据 | `Missing` |
| `/mcp/checklist/{token}` 端点隔离、工具契约与幂等/非法不覆盖、per-attempt token 轮换撤销与旧/迟到/跨节点拒绝、封存撤销同锁、基础设施失败不伪装 | 尚未实现，无直接证据 | `Missing` |
| 指令块内容（当前清单与确认状态、无变化不重复声明、丢弃声明未生效）、仅 host-only 注入、不进入插件白名单/转写/`outputContract`、`http_mcp_supported == false` 行为 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D3、D8.1、不变量 5、6。

## Checklist Declarations Seal Only Settled Turns And Canonical Digest With Corrupt Recovery

### 风险

失败/取消/超时/重发/`turn_unknown`/provisional 尝试的声明被错误封存或覆盖既有确认；重复声明因条目换序或描述空白导致确认抖动；`description` 变化被漏检；损坏 `current` 后新声明与坏数据合并；新 nodeRun 继承旧清单或确认。

### 前置状态

- 已启用清单的交互节点，覆盖自动首轮与人类续轮、同一 attempt 多次声明、跨 attempt 重复同内容与修订内容；
- 尝试终态样本：正常 `EndTurn`（有 `turnKey`、非 provisional、非 `turn_unknown`）、失败、取消、超时、流断开、重发、`turn_unknown`、provisional；
- 既有 `deliverableChecklist` 正常、损坏或 `current` 无法解析；重试与调试替换产生新 nodeRun 的场景。

### 触发

任意物理 attempt 调用声明工具；回合结算 park 封存；失败/取消/超时/重发；损坏 payload 下 Agent 重新声明；重试/调试替换新建 nodeRun。

### 必须成立

- 任意 attempt 可声明/修订，首轮指令优先要求声明；同 attempt 以最后一次合法调用为准；v1 只由 Agent 声明/修订、人只确认；
- 只有定型 `EndTurn`（存在 `turnKey`、非 provisional、非 `turn_unknown`）的 attempt 在 park 同一原子事务封存挂起声明；失败/取消/超时/流断开/重发/`turn_unknown`/provisional 丢弃挂起声明，不覆盖此前 `current`/`confirmation`；provisional/`turn_unknown` 等无定型 `turnKey` 的停靠不改写既有 `observation`（有 `current` 且 revision 未变时保留既有观察）；
- `revision` 在 nodeRun 内从 1 单调递增；规范化 items 按 `path` 排序（顺序无业务含义）、`mustChange` 缺省归一为 `false`、`description` 去首尾空白后保留在 digest 中，`digest` 为 SHA-256；
- 同 digest（仅条目换序或描述空白差异）为幂等 no-op，不升 revision、不重写 `current`、不清除已有确认；`description` 内容变化改变 digest，封存为 `revision + 1` 且旧 `confirmation` 保留但失效；
- `current` 记录 `revision`、`declarationId`、`attemptId`、`turnKey`、`declaredAt`、`digest`、`items` 可追溯；
- 既有 `deliverableChecklist`/`current` 损坏无法解析时，新声明封存以 `revision: 1` 整体替换该顶层键（清空 `confirmation`、重建 `observation`），不与坏数据合并；
- 重试、调试替换产生的新 nodeRun 使用新 payload，不继承旧清单与确认；旧行只读。

### 禁止结果

- 未定型或丢弃的尝试写出半截修订或覆盖既有确认；条目换序或描述空白导致 revision 增加或确认失效；`description` 内容变化不触发重新确认；
- 损坏 `current` 被部分合并或保留旧确认；新 nodeRun 继承旧清单或确认。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 任意 attempt 声明/修订；仅定型 `EndTurn` park 同事务封存；失败/取消/超时/流断开/重发/`turn_unknown`/provisional 丢弃挂起且不覆盖既有；provisional/`turn_unknown` 保留既有 `observation` | 尚未实现，无直接证据 | `Missing` |
| 按 `path` 排序进 digest、`description` 保留在 digest；仅换序/空白幂等 no-op；`description` 内容变化生成 `revision + 1` 并使旧确认失效；来源字段可追溯 | 尚未实现，无直接证据 | `Missing` |
| 损坏 `current` 后重新声明整体替换为 `revision: 1` 并清空确认；重试/调试替换的新 nodeRun 不继承清单与确认 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D3.5、D4.1–D4.3、D5.4、D5.7、不变量 6–8。

## Manual Confirmation Binds Revision And Digest With Completion Concurrency Serialized

### 风险

确认按错误版本、错误节点或旧回合生效；确认与完成并发时 `completion_forced` 记「清单未确认」而 payload 已有确认记录；确认损坏的 `confirmation` 无法修复；确认动作意外推进节点、写 `completion_forced` 或改写 `payload.completion`；确认后界面不刷新；确认被塞进完成请求与失败/force/auto 语义纠缠。

### 前置状态

- 交互节点 `Pending` 且 `current` 合法（`confirmation` 缺失、损坏或不匹配/匹配）；`current` 缺失或损坏；节点未启用清单；节点不在 `Pending`、`nodeRunId` 不匹配、调试栅栏命中；
- 完成认领持有 `completing_node_runs` 且 `prepare_completion` 在 gate 外运行；与确认并发交错；
- 修改 `revision`/`digest` 后的陈旧确认；同一 `revision + digest` 重复确认；
- 确认成功后读取运行详情/失效事件。

### 触发

调用独立命令 `confirmWorkflowNodeChecklist`（`{ runId, nodeId, nodeRunId, revision, digest }`）；与完成、继续对话、取消或新回合交错。

### 必须成立

- 命令独立于完成请求；绑定 `nodeRunId + revision + digest`；确认只在 run `Running`、节点 `Pending`、run/node/nodeRun 匹配、活动位置与调试栅栏有效、`current` 合法且版本匹配、且 gate 内未命中 `completing_node_runs` 时生效；
- 并发：若完成已认领（`completing_node_runs` 命中），确认返回 `WorkflowNodeNotAwaitingInput`，不写状态；若确认先提交，完成认领后的 `prepare` 读取新确认，`completion_forced` 不出现「清单未确认」与确认并存；
- 错误：节点未启用清单、非 `Pending`、错 `nodeRunId`、被 fence 或 `completing_node_runs` 命中 → `WorkflowNodeNotAwaitingInput`；`current` 缺失/损坏/非法 → `WorkflowNodeIncomplete` 列 `checklist_missing`；`current` 合法但 `revision`/`digest` 不匹配 → `WorkflowNodeChecklistChanged`（携带 `nodeId`、expected/actual `revision`+`digest`）且不写状态；
- 同一 `revision + digest` 重复确认幂等，不重写确认时间与 `items` 快照；`current` 合法且版本匹配时，即使现有 `confirmation` 缺失、损坏或不匹配也成功，并整体替换 `confirmation`（`by: "human"`、`at` epoch ms、`items` 为确认时 `current.items` 规范化快照，最多 32 项）；
- 确认不推进节点、不写 `completion_forced`、不改 `payload.completion`、不改 `current`/`observation`、不伪造完成；
- 成功返回更新后的运行详情（新 run）并发布既有 run 失效事件，不新增推送通道；与继续/完成/取消/调试撤回并发由 per-run gate 串行裁决。

### 禁止结果

- 确认落到错误节点、旧修订、非 `Pending` 或被 fence 的尝试；完成认领后仍写入确认导致审计矛盾；损坏的 `confirmation` 阻止确认；
- 确认推进节点、写 `completion_forced`、改写 `payload.completion` 或混入 `CompleteWorkflowNodeRequest`；重复确认重写时间/快照；成功不刷新界面。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 绑定与准入：`nodeRunId + revision + digest`、Pending/位置/fence/`completing_node_runs`；各错误返回（`NotAwaitingInput`/`WorkflowNodeIncomplete` `checklist_missing`/`ChecklistChanged`）；幂等与不改快照/不推进/不写 forced；损坏 `confirmation` 可整体替换；`items` 快照 ≤32；成功返回新 run 并发布失效事件 | 尚未实现，无直接证据 | `Missing` |
| 与完成并发：完成认领后确认被拒；确认先提交则完成读到新确认且审计无矛盾；与继续/取消/调试并发串行 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D4.4–D4.6、D6.4、不变量 9。

## Checklist Payload Observation And Projection Boundaries Fail Closed

### 风险

清单状态写进 `payload.completion` 破坏快照权威；确认改写快照导致等待/恢复/投影连带失败；停靠时的不可判定项只存去重字符串 warning 导致卡片无法逐项展示；`observation` 混入 `current` 破坏同 digest 幂等；投影错误推导为已确认或重新扫描 workspace。

### 前置状态

- 节点运行 `payload` 含 `deliverableChecklist` 的 `current`、`confirmation`（含 `items` 快照）与 `observation { revision, turnKey, undecidablePaths }`；
- 停靠时存在基线缺失/损坏、`Declared` 基线未覆盖、Git 忽略文件、`.gitignore` 运行中变化或超 4096 上限等不可判定项；`observation.revision` 与 `current.revision` 相同或不一致；
- `payload.completion` 保留本回合停靠事实；升版前旧节点无 `deliverableChecklist`；重启/重试/调试替换场景；
- 缺失、损坏、非法或旧 `deliverableChecklist` 读取投影。

### 触发

发起/完成回合 park 封存或沿用有效 `current`、完成前新增不可判定项、人工确认、重启、投影读取（`GetWorkflowRun`）、卡片渲染。

### 必须成立

- 权威数据在顶层 `payload.deliverableChecklist`，不放进 `payload.completion`、不写 workspace 文件、不新建 SQLite 表；`payload.completion` 只表达本回合停靠事实且不被确认改写；`prepare_completion`/`complete` 为唯一提交权威；
- `observation { revision, turnKey, undecidablePaths }` 与 `current` 并列，记录最近一次停靠观察（`revision` 对应 `current.revision`、`turnKey` 为该停靠回合、`undecidablePaths` 为无法验证是否变更的清单项原始 `path` 声明）；只有带定型 `turnKey` 的停靠（封存新声明或沿用有效 `current`）随同一事务重写；provisional/`turn_unknown` 等无定型 `turnKey` 的停靠不清空、不改写既有 `observation`（若 `current` 合法且 revision 未变），无既有 `observation` 时没有有效观察；不放进 `current`、不参与 digest、不影响确认；通用 `file_check_unavailable` warning 可保留，逐项展示以 `observation.undecidablePaths` 且 `observation.revision == current.revision` 为准；
- 有效确认当且仅当 `current` 完整合法、`confirmation` 结构合法且 revision 与 digest 同时匹配；旧修订 `confirmation` 保留展示但失效；
- JSON merge patch 原子性：封存/确认写完整对象或显式 `null` 清理；无新声明或回合未定型不清空既有 `current`/`confirmation`；带定型 `turnKey` 且沿用有效 `current` 的停靠仍重写 `observation`，provisional/`turn_unknown` 保留既有观察；
- 重启保留 `current`/`confirmation`/`observation`；内存 token 与挂起声明不跨进程；重试/调试替换的新 nodeRun 不继承旧清单与确认；
- 投影只读 payload，不读历史、不扫 workspace、不读 `taskVerdict` 模型输出；`completion.ready` 定义不变；`checklist` 状态边界按《Missing Invalid And Unconfirmed Boundaries With Corrupt Confirmation Recovery Stay Closed》用例；投影据 `confirmation.items` 与 `current.items` 展示增/删/改并展示当前修订的 `undecidablePaths`；缺失/损坏/非法绝不推导 `confirmed`。

### 禁止结果

- 清单或确认写入 `payload.completion`；`observation` 写入 `current` 或参与 digest 导致同内容变 revision；只保留去重 warning 无法知道具体项；
- 投影读历史/扫 workspace；损坏 payload 被读成 `confirmed`；重启丢失 `current`/`confirmation`/`observation`；新 nodeRun 继承旧清单。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 顶层 `payload.deliverableChecklist` 与 `payload.completion` 分离；有效确认条件；重启保留三项；新 nodeRun 不继承；JSON merge patch 原子性与旧字段保留 | 尚未实现，无直接证据 | `Missing` |
| `observation` 与 `current` 并列、带定型 `turnKey` 的停靠同事务重写（含沿用 `current`）、provisional/`turn_unknown` 保留既有观察、不进 `current`/digest/确认、按当前 revision 在确认清单前逐项展示；通用 warning 保留 | 尚未实现，无直接证据 | `Missing` |
| 投影只读 payload、不扫 workspace、`completion.ready` 原语义不变、fail-closed 不推导 `confirmed`、确认 items diff 与增删改展示 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D5.1–D5.7、D6.3、D9.1、不变量 10、11。

## Missing Invalid And Unconfirmed Boundaries With Corrupt Confirmation Recovery Stay Closed

### 风险

`missing`/`invalid`/`unconfirmed` 边界重叠：`current` 合法但 `confirmation` 损坏被投影为 `invalid`，卡片主操作变成「继续」而非「确认清单」，Agent 再声明同内容又是 no-op，用户无法重新确认只能 force；`current` 损坏时被误当作 `unconfirmed` 或跳过项校验；完成门禁与投影状态不一致。

### 前置状态

- `deliverableChecklist` 不存在 / 存在但无 `current` / `current` 无法解析或字段非法 / `current` 合法且 `confirmation` 缺失、损坏、结构非法、旧 revision 或 digest 不匹配 / `current` 与合法 `confirmation` 匹配；
- 损坏 `confirmation` 下用户点击确认；Agent 以相同内容重新声明；完成门禁检查同一 payload。

### 触发

读取投影、点击确认清单、Agent 重新声明、普通完成/force 门禁。

### 必须成立

- 没有该键或没有 `current` = `missing`；`current` 存在但无法解析或不合法 = `invalid`；**只要 `current` 合法，`confirmation` 缺失、损坏、结构非法或 revision/digest 不匹配一律为 `unconfirmed`**；`current` 与合法 `confirmation` 匹配为 `confirmed`；
- 完成门禁：`missing`/`invalid` → `checklist_missing`；`unconfirmed` → `checklist_confirmation_pending`（并同时按 D6.2 检查 items）；`confirmed` 不再加 `checklist_confirmation_pending`；
- 损坏的 `confirmation` 通过重新确认整体替换，成功后投影为 `confirmed`，不落入 `invalid` 阻塞确认；相同内容重新声明为 no-op 不阻止用户通过确认恢复；
- 投影和完成门禁对同一 payload 的状态判定一致；缺失/损坏/非法绝不推导 `confirmed`；`missing`/`invalid` 返回可读 fail-closed 提示。

### 禁止结果

- `current` 合法但 `confirmation` 损坏被归入 `invalid` 致卡片只给「继续」且无法重新确认；`missing` 与 `invalid` 混淆；损坏 `current` 被当作 `unconfirmed` 或跳过项校验；投影与门禁状态相反。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 四态边界（无键/无 current=`missing`；current 非法=`invalid`；current 合法且 confirmation 缺失/损坏/非法/不匹配=`unconfirmed`；匹配=`confirmed`）及完成门禁 blocker 映射一致 | 尚未实现，无直接证据 | `Missing` |
| 损坏 `confirmation` 时投影为 `unconfirmed`，卡片提供「确认清单」，确认整体替换成功并恢复 `confirmed`；同内容重声明 no-op 不阻碍恢复 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D5.3、D6.2、D9.2、不变量 11。

## Completion Gate Checks Items For Unconfirmed Revisions And Joins Existing Blockers

### 风险

未确认时不检查 items，用户先被未确认拒绝、确认后再被文件缺失拒绝一次，且 force 审计漏掉已缺失项；清单 blockers 写回停靠快照使补齐文件后仍被陈旧 blocker 挡住；确认字段被误当作解除清单 blockers；与静态 files/判定/输出契约并存时来源混淆或顺序错乱；warning 仅在点击完成时算出导致用户未见 warning 就被完成/拒绝。

### 前置状态

- 启用清单且 `current` 合法、已确认或未确认；items 覆盖存在与缺失、`mustChange` 变更/未变更/不可判定；与静态 `completion.files` 同路径或不同路径并存；
- 节点同时启用 `failureBlock`、`outputContract`、`turn_unconfirmed`/`agent_confirmation_pending`；`force` 与 `confirmInitialTurn`/`confirmAgentCompletion` 组合；
- 停靠时存在不可判定项（基线缺失/Git 忽略/超 4096），完成前补齐或改变文件后重试。

### 触发

调用普通完成、带确认字段完成、`force`、自动接受；park 封存计算 `observation`；补齐/改动文件后重试。

### 必须成立

- 校验顺序保持状态 → turn key → digest → blockers；清单检查在 `prepare_completion` 与静态 files 并列，清单 blockers 排在静态 files 之后并与快照/输出契约/静态 files/判定 blockers 共存；
- 四个 blocker kind 为 `checklist_missing`、`checklist_confirmation_pending`、`checklist_item_missing`、`checklist_item_unchanged`；后两者 `params.path` 保留原始声明，不复用 `file_missing`/`file_unchanged`；四个 blockers 只在完成时计算并作为 live blockers 返回，不写入 `payload.completion` 停靠快照；
- `current` 合法时**无论是否确认都检查 items**：未确认追加 `checklist_confirmation_pending` 并同时列出项 blockers；项检查只增加 blocker，不会让未确认清单通过验收；缺失项 → `checklist_item_missing`，`mustChange: true` 可判定未变更 → `checklist_item_unchanged`，不可判定/观察不完整 → `file_check_unavailable` warning 并记入 `observation.undecidablePaths`；
- `confirmInitialTurn`/`confirmAgentCompletion`/清单确认都不解除清单 blockers；清单确认也不解除其他 blockers；普通完成在有效 blocker 非空且无 `force` 时返回 `WorkflowNodeIncomplete` 列出完整 blockers；补齐后重试成功；
- 停靠时计算 `observation` 与通用 warning 并在卡片「确认清单」前逐项可见；完成前新发现的不可判定项随 guarded `Pending` 修复与最终完成事务更新 `observation`/warnings；停靠观察不替代完成时现场重判。

### 禁止结果

- 未确认清单被放行，或未确认时隐藏项 blockers 导致确认后二次拒绝/force 审计漏项；把清单 blockers 写入停靠快照；`confirmInitialTurn`/`confirmAgentCompletion` 解除清单 blockers；
- 清单与静态 files 复用同 kind 导致来源不可辨；清单检查绕过 `completion.ready` 为真时被跳过；停靠时未计算不可判定项导致用户确认前看不到 warning。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 4 个 blocker kinds 与原始 `params.path`、不复用静态 files kind、live blockers 不写快照；顺序与共存；confirm 字段不解除清单 blockers；补齐重试成功 | 尚未实现，无直接证据 | `Missing` |
| `current` 合法时无论是否确认都检查 items，未确认同时列出 `checklist_confirmation_pending` 与项 blockers，未确认清单不会通过；项检查只增加 blocker | 尚未实现，无直接证据 | `Missing` |
| 停靠时 `observation`/warning 计算与展示；完成前新发现 warning 随最终事务更新；不可判定/观察不完整按 D7 降级 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D6.1–D6.3、D5.2、D7.5、不变量 12、17。

## Checklist Force Auto Accept And Narrowed Opening Turn Rules Respect Boundaries

### 风险

`force` 覆盖清单 blockers 时误写或伪造清单确认；`autoAcceptAgentCompletion` 自动确认清单或用户确认后重新触发自动接受；首轮 `confirmInitialTurn + force` 例外被错误泛化到未启用清单节点，或对只剩 `agent_confirmation_pending` 的请求放行；首轮有信号且清单未声明/未确认时无 force 入口形成卡死。

### 前置状态

- 启用清单且已确认/未确认/缺失；已确认但清单项缺失/未变更被拒；
- `autoAcceptAgentCompletion: true` 且 park 后被清单 blockers 拒绝；被拒后用户确认清单；清单已确认且后续回合同 digest 无改动；
- 首轮停靠（`turn_unconfirmed`）分别组合：有/无信号、`agent_confirmation_pending`、`agent_signal_pending`、`checklist_missing`/`checklist_confirmation_pending`/`checklist_item_*`、判定/静态文件 blocker；未启用清单节点的首轮有信号只缺静态文件。

### 触发

显式 `force`（含首轮 `confirmInitialTurn + force`）、自动接受完成、用户确认清单后观察是否自动接受、继续当前步骤进入下一轮再 force。

### 必须成立

- `force` 可覆盖全部四个清单 blockers（明确包含 `checklist_confirmation_pending`）并与判定/静态 files/输出契约 blockers 同列，写完整 `completion_forced` 审计（`by`、实际覆盖完整有效 blocker 集合、信号归属、`requester`、`stop_cause` 等），**绝不写清单确认或伪造 `deliverableChecklist.confirmation`**；有效 blocker 为空时按普通完成、不写空审计；
- `autoAcceptAgentCompletion` 不能自动确认清单；被清单 blockers 拒绝时保持 `Pending`、不重试、不写 `completion_forced`，沿用 deferred attention；被拒后用户确认清单**不会**重新触发自动接受，仍需手动完成；清单已确认且后续回合无改动（同 digest no-op）时自动接受正常完成；`payload.completion.confirmation.by = "auto"` 只用于 agent 完成信号；
- 首轮组合例外**只对启用清单节点**：快照确有 `turn_unconfirmed`，且排除 `turn_unconfirmed` 与 `agent_confirmation_pending` 后仍至少 1 个 blocker（`checklist_confirmation_pending` 点名计入可覆盖）；满足则允许同一请求带 `confirmInitialTurn: true` + `force: true`，`confirmInitialTurn` 解除 `turn_unconfirmed`，`force` 覆盖其余 blockers（含仍存在的 `agent_confirmation_pending` 与清单 blockers），`requester`/`agentSignal`/`confirmation: null` 按可信绑定派生，审计不含被解除的 `turn_unconfirmed`；
- 负例：只剩 `agent_confirmation_pending` 或排除后为空仍 `InvalidRequest`；无 `turn_unconfirmed`、只有 `turn_unconfirmed` 同样拒绝；未启用清单节点行为完全不变（首轮有信号只缺静态文件仍 `InvalidRequest`；静态文件同类问题另开事项）；
- 首轮有信号且无判定 blocker 并非彻底卡死：可「继续当前步骤」进入下一轮再按非首轮规则 force；卡片在清单分支必须提供 force 入口；已确认但清单项被拒后卡片主操作「继续」、次操作 force，拒绝提示在新回合/修订/确认变化或下一次普通完成请求返回时失效/覆盖，并保留普通完成重试入口。

### 禁止结果

- `force` 写确认或有效 blocker 为空仍写空审计；`autoAccept` 自动确认清单、被拒后重试或写审计、用户确认后重新触发自动接受；
- 未启用清单节点因本决策放宽首轮或改变既有 `InvalidRequest`；只剩 `agent_confirmation_pending` 时被放行；首轮清单分支无 force 入口或已确认被拒后无 force 入口。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| `force` 覆盖全部四个清单 blockers（含 `checklist_confirmation_pending`）并完整审计、不写确认、空集合不写审计；已确认被拒后卡片可进入 force | 尚未实现，无直接证据 | `Missing` |
| `autoAcceptAgentCompletion` 不能确认清单；被拒保持 Pending/不重试/不写审计/deferred attention；确认清单不重新触发自动接受需手动完成；清单已确认且后续无改动可自动完成 | 尚未实现，无直接证据 | `Missing` |
| 首轮收窄规则正负例：仅启用清单节点按「排除 `turn_unconfirmed` 与 `agent_confirmation_pending` 后至少一个 blocker」放行，正例覆盖清单各类 blockers、负例只剩 `agent_confirmation_pending`/为空/无 `turn_unconfirmed`/仅 `turn_unconfirmed` 拒绝；未启用清单节点旧行为不变；继续下一轮再 force 与卡片 force 入口可用 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D6.4–D6.6、D9.2、不变量 13–15、18。

## Task Verdict Binding Covers Sealed Checklist Items And MustChange Degrades On Unprovable Baselines

### 风险

停靠时先用旧版清单或先算判定再封存清单，导致 `declaredFiles` 绑定错误；完成复核与封存观察不同源误报或漏报过期；未覆盖/被忽略/忽略规则变化后的旧文件被当作新变更虚假通过或判成未变更阻塞；多匹配 glob 判定错误；不可判定项未落盘供确认前展示；超 4096 上限/观察不完整未整体 fail-closed。

### 前置状态

- 启用 `failureBlock` 与清单，停靠回合同时声明新清单、沿用旧清单或改修订；完成时改动/删除/不可读声明文件；
- 基线：缺失、损坏、`BaselineScope::Full` 与 `Declared`；静态 `completion.files` 匹配或不匹配清单路径；路径被 Git 忽略或启动时被忽略后运行中 `.gitignore` 变化变为可见；
- 多匹配 glob（已有覆盖文件变化、无覆盖文件变化但有未覆盖匹配、全部匹配均在观测域且未变）；二进制、符号链接与逃逸链接；清单侧超 4096 或观察不完整。

### 触发

park 封存与判定绑定、`prepare_completion` 完成复核、停靠时 `observation` 计算、确认同一修订、新回合修订清单、运行中 `.gitignore` 变化。

### 必须成立

- 停靠封存顺序固定：**先封存本轮清单**得到 `current`（无新声明沿用既有），**再用 `current.items` ∪ 静态 `completion.files` 计算 `taskVerdict.declaredFiles`**；观察可合并一次，blockers 按来源分别判定；完成复核同源使用该集合；
- 封存不要求已确认；人工确认同一修订不改变集合、不误报 `task_verdict_expired`；新回合修订产生新快照与新判定，旧绑定作废；旧节点无 `deliverableChecklist` 保持原绑定；
- 任一不一致、不可读、不可规范化或任一侧观察不完整/不可用即 fail-closed `task_verdict_expired`，不得用两侧空集合证明一致；清单 payload 损坏先 `checklist_missing`、`declaredFiles` 侧按不完整过期；
- `mustChange: true` 仅在基线观测域可证明覆盖该路径时判定已变更/未变更；四类无法判定：基线缺失/损坏；`BaselineScope::Declared` 且静态 `completion.files` 不匹配；路径被 Git 忽略且静态 files 不匹配；启动时被忽略且静态 files 不匹配、运行中 `.gitignore`/忽略规则变化后变为可见（需启动时记录忽略范围/规则指纹，否则按无法判定，不能把旧文件当新变更）；
- 四类无法判定记录 `file_check_unavailable` warning 并写入 `observation.undecidablePaths`，停靠时计算并在「确认清单」前逐项展示；存在性仍照常检查；绝不把 `before == None` 当已变更；
- 多匹配 glob：任一已观测且被基线覆盖的匹配文件发生变化即满足 `mustChange`；无已覆盖变化但存在未覆盖匹配 → 无法判定 warning；只有所有匹配均在观测域且均未变才判 `checklist_item_unchanged`；存在性沿用至少一个匹配普通文件；
- 清单侧超过 4096/未完整枚举使 `declaredFiles` 合并观察不完整并整体 `task_verdict_expired`；静态 files blockers 独立；严格 ignored `mustChange` 需写进静态 `completion.files`。

### 禁止结果

- 先绑定判定后封存清单导致绑定旧版；确认同一修订导致过期；任一侧不完整/空集合被证明一致；
- 被忽略/忽略规则变化后可见的旧文件被判已变更；未覆盖匹配被判已变更/未变更；多匹配只查部分即判未变更；`before == None` 当已变更；不可判定项只留通用 warning 不落 `observation.undecidablePaths` 或确认前不展示。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 先封存清单再以 `current.items` ∪ 静态 files 计算 `declaredFiles`；观察合并一次、blockers 分来源；完成复核同源；确认同一修订不误报过期；新回合覆盖旧绑定；旧节点不变 | 尚未实现，无直接证据 | `Missing` |
| 改动/不可读/不规范化/观察不完整/超 4096 → `task_verdict_expired`；损坏清单先 `checklist_missing`；空集合不证明一致 | 尚未实现，无直接证据 | `Missing` |
| 四类无法判定（含 `.gitignore` 运行中变化/启动忽略范围）、多匹配 glob 规则、存在性仍检查、绝不 `before == None` 当已变更；用真实 ignored/超预算大文件/二进制/符号链接/逃逸链接验证 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D7.1–D7.5、D2.6、不变量 16、17。

## Cards Confirmation Diff And Confirmed Rejection Provide Recovery Paths

### 风险

`requiresAgentConfirmation` 分支照旧显示「确认并完成」且没有 force 按钮；清单已确认但文件缺失被拒后卡片无 force 入口；`missing`/`invalid`/`unconfirmed` 主次操作错误；异常停靠或判定 blocker 被清单分支覆盖；右下角按钮仅凭 `ready`/`requiresAgentConfirmation` 启用；确认后旧「清单未确认」拒绝提示因 identity 不含 revision/确认状态而残留；确认 diff 与不可判定项不可见；存在批量完成入口或前端绕过后端门禁。

### 前置状态

- 启用清单节点停靠覆盖清单 `missing`/`invalid`/`unconfirmed`/`confirmed`；与异常停靠、判定 blockers、首轮确认、`agent_signal_pending`/`agent_confirmation_pending`、`ready` 并存；
- 清单 `confirmed` 且完成被 `checklist_item_missing`/`checklist_item_unchanged` 拒绝；手动补齐文件后重试；
- `confirmation` 含旧 revision 的 `items` 快照需展示增/删/改；`observation.undecidablePaths` 对应当前 revision 或不一致；
- 卡片各按钮、右下角完成按钮、force 对话框、Theater act card、自动接受与直接 API 入口。

### 触发

读取运行投影与卡片、点击继续/确认清单/确认并完成/force/重新完成，确认或修订后观察旧拒绝提示是否清除；手动补齐文件后点击普通完成重试。

### 必须成立

- 清单区块始终展示条目 `path`/`description`/`mustChange`、来源、确认状态/时间、`confirmation.items` 与 `current.items` 的增/删/改 diff、与当前 revision 对应的 `observation.undecidablePaths`（在「确认清单」前逐项可见）与 warning；无声明/损坏展示等待或 fail-closed 提示；
- `missing`/`invalid`：主操作「继续」，次操作 force，不显示「确认并完成」，右下角普通完成禁用；`unconfirmed`（含损坏 `confirmation`）：主操作「确认清单」（绑定当前 revision+digest，成功后整体替换修复并刷新为已确认、清除旧未确认提示），次操作 force，不显示「确认并完成」，右下角禁用，继续对话仍可用输入框；
- `confirmed`：恢复既有首轮/信号/ready 分支；普通完成重试入口保持可用（右下角普通完成按钮或明确的「重新完成」操作，在 `confirmed` 且既有门禁允许时可用），手动补齐文件后点击重试即可成功；若完成因清单项 blockers 被拒，主操作改为「继续」、次操作 force，这次拒绝提示只在新回合、清单修订、确认状态变化或**下一次普通完成请求返回后**失效/覆盖（文件补齐本身不改变投影 identity）；
- 优先级：异常停靠 > 判定 blocker > 清单 `missing`/`invalid`/`unconfirmed` > 首轮确认与 agent 信号确认/等待信号 > `ready` 普通完成；异常/判定分支仍展示清单状态、warning 与确认动作；清单区块确认不改变异常/判定阻断；
- 完成入口清单：卡片各分支按钮、右下角完成按钮、force 对话框、`autoAcceptAgentCompletion`、直接 API；没有批量完成入口；自动接受与直接 API 由后端门禁兜底；前端所有入口不得仅凭 `completion.ready` 或 `requiresAgentConfirmation` 启用普通完成，启用清单节点还须 `checklist.status === "confirmed"`；
- force 对话框按被覆盖的清单 blockers 说明后果与留痕；首轮停靠仍携带 `confirmInitialTurn: true`；不因输出契约不满足而禁用 force；
- 拒绝提示 identity 纳入 `current.revision`、`current.digest` 与确认匹配状态/`checklist.status`（或确认成功后清除 rejection）；旧提示的失效/覆盖只来自新回合、新修订、确认成功或下一次普通完成请求返回，文件补齐本身不改变 identity。

### 禁止结果

- `requiresAgentConfirmation` 或 `confirmed` 被清单项拒绝后没有 force/重新完成入口；`unconfirmed` 显示「确认并完成」或损坏 confirmation 只能 force；异常/判定被清单分支覆盖；右下角按钮在清单未确认/缺失/损坏时仍可点；
- 确认后旧拒绝提示残留；只提示「清单已更新」不展示 diff；不展示当前修订的 `undecidablePaths`；出现批量完成入口或前端绕过后端门禁。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 卡片清单区块与 diff/`undecidablePaths` 展示；`missing`/`invalid`/`unconfirmed`/`confirmed` 分支主次操作；`confirmed` 被清单项拒绝后主操作继续、次操作 force，拒绝提示在新回合/修订/确认变化或下一次普通完成请求返回时失效/覆盖，并始终保留普通完成重试入口（右下角普通完成或「重新完成」） | 尚未实现，无直接证据 | `Missing` |
| 与异常停靠/判定/首轮/信号并存的优先级；右下角按钮条件；force 对话框说明；拒绝提示 identity 含 revision/确认状态；无批量完成入口；自动接受与直接 API 后端兜底 | 尚未实现，无直接证据 | `Missing` |
| 编辑器与卡片 e2e：确认后刷新、补齐文件后点击普通完成重试、拒绝提示在新回合/修订/确认变化/下一次普通完成返回后清除、删除最后静态文件/关闭交互/切换 `end_turn` 修正 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D6.4、D9.1–D9.2、不变量 13、18。

## Checklist Capability Migration Downgrade And Legacy Package Boundaries Hold

### 风险

降级迁移保留 `workflow_completion` 让旧二进制无清单工具却可普通确认放行（fail-open）；`sessions.host_capabilities` `CHECK` 未扩为四成员 16 子集导致合法组合写入失败；`workflow_records` 先或后合入时成员顺序/子集数/迁移编号冲突；`RuntimeOnly` 自动会话错误持久化清单能力；旧二进制打开 v10 图或已停靠 v10 运行未失败关闭；重启懒恢复丢失能力。

### 前置状态

- `sessions.host_capabilities` 既有 8 个子集与新增含 `workflow_checklist` 的 8 个子集（含与 `workflow_completion`/`workflow_handoff`/`workflow_task_verdict` 组合）；
- 自动 Agent 会话与交互式启用清单会话；bootstrap / agent-runtime 启动与 `view_for_session` 恢复路径；
- 最高支持 9 的旧端与磁盘上已停靠的 v10 运行样本；
- `workflow_records` 先合入或后合入的两种顺序假设。

### 触发

数据库迁移 up/down、创建/恢复会话、启动可用性校验、旧端解析 v10 图与启动清理、与 `workflow_records` 协调合并。

### 必须成立

- 四成员规范顺序 `workflow_completion,workflow_handoff,workflow_task_verdict,workflow_checklist`，无空格逗号分隔，空集 `'none'`；`CHECK` 接受全部 16 子集，既有取值语义不变，不新增表/列；新迁移按 main 最新为 `0040`；
- 降级迁移任何含 `workflow_checklist` 的组合（含与其余成员组合）一律归一为 `'none'`；不含时沿用交互判定 ADR D2 映射；迁移带 up/down 测试；
- `RuntimeOnly` 自动会话仍持久 `'none'`；会话创建/懒恢复/`bootstrap`（`ora-workflow-checklist`）/`view_for_session`/`supports_capability`/`start.rs` 正确注入 checklist 工具；
- 与 `workflow_records` 遵循先合入原则：先合入 main 者占 `v10`/`0040`/下一个能力位置，后合入者顺延；分别合入时后合入者在下一个迁移扩为 5 成员 32 子集并重排降级 `CASE`，同 PR 才共用迁移；本 ADR 含 `workflow_checklist` → `'none'` 保持不变；
- 旧端拒绝 v10 图、已停靠 v10 运行按 `InvalidPending`/`FailRun` 失败关闭并保全候选与文件证据；不迁移历史运行；未启用清单节点恢复与能力持久化不变。

### 禁止结果

- 含 `workflow_checklist` 的组合降级后保留 `workflow_completion` 等（fail-open）；降级后旧行读取失败或旧值语义被改写；`CHECK` 漏掉子集或写入未知值；
- `RuntimeOnly` 自动会话持久化清单或其它能力；旧端静默运行 v10 或丢弃候选；`workflow_records` 与本 ADR 抢同一迁移/版本/成员位置而无协调。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 四成员固定顺序 16 子集 `CHECK`；迁移 up/down；含 `workflow_checklist` 组合降级 `'none'` 与既有映射组合；不新增表/列；`RuntimeOnly` 仍 `'none'` | 尚未实现，无直接证据 | `Missing` |
| `bootstrap`/`view_for_session`/`supports_capability`/`start.rs` 恢复接入；与 `workflow_records` 先合入先占号协调及 5 成员 32 子集重排 | 尚未实现，无直接证据 | `Missing` |
| 旧端拒绝 v10 与已停靠 v10 运行 `InvalidPending`/`FailRun` 失败关闭并保全证据；未启用节点恢复不变 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) D3.2、D8、不变量 19。

## Scope Exclusions And Unchanged Behaviors Stay Intact

### 风险

实现阶段扩大范围引入 criteria/模型判定、非文件产出物、人工编辑/完整修订历史、容器内清单或跨运行遥测；未启用清单节点（含旧图、旧快照、已停靠节点）因新增工具、payload 读取、blocker 或版本门槛发生行为变化；首轮组合规则被错误泛化到未启用清单节点。

### 前置状态

- 未启用清单的节点：v3–v9 旧图、旧快照、升级前已停靠节点、无 `checklist` 的 v10 图；分别覆盖静态 `completion.files`、完成信号、首轮确认、判定、handoff、force、恢复路径；
- 明确排除范围样本：criteria/模型判定、非文件产出物、人工编辑条目、完整修订历史/审计表、`Loop`/`Iteration` 容器内清单、跨运行遵从率遥测。

### 触发

实现验证时的全量既有回归与新增配置/端点/投影检查。

### 必须成立

- 不做 criteria/自然语言模型判定、非文件产出物验收、人工编辑清单条目、完整修订历史/审计表、`Loop`/`Iteration` 容器内清单、跨运行声明遵从率统计/遥测；
- 未启用清单节点不注入清单端点/工具/指令/token、不读取 `deliverableChecklist`、不新增 blockers、不提升 `schemaVersion`、既有 `completion.ready` 与首轮 `confirmInitialTurn + force` 等规则完全不变；
- 旧图与旧快照行为不变，不迁移历史运行；首轮收窄仅启用清单节点生效，未启用清单节点（含首轮有信号只缺静态文件）保持原行为。

### 禁止结果

- 未启用清单节点出现额外工具、payload 读取、blocker 或版本要求；首轮组合规则被泛化到未启用清单节点；实现新增 criteria/模型判定、非文件产出物、容器内支持、人工编辑入口或遥测管线。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 排除项不被实现：无 criteria/模型判定、非文件产出物、人工编辑/完整历史、容器内清单、跨运行遥测 | 尚未实现，无直接证据 | `Missing` |
| 未启用清单节点全部既有行为（`completion.files`、完成信号、首轮确认与组合规则、判定、handoff、force、恢复）与旧图/旧快照不变 | 尚未实现，无直接证据 | `Missing` |

### 决策依据

[交互式节点运行时交付物清单决策](../../../../decisions/desktop/core/workflow/20261225-runtime-deliverable-checklist.md) 不变量 1、D8.6、D9.6、D1 与 D6.6 的范围边界。
