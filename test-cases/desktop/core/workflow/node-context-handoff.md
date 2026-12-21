# 工作流节点间上下文交接

本文件是[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md)（`implemented`）的核心测试用例。证据按 `ora-space/desktop#1076` 的最终实现回填：`Covered` 表示有直接测试，`Partial` 表示只覆盖部分路径，缺口写在证据列。第二期契约见[第二期决策](../../../../decisions/desktop/core/workflow/20261221-handoff-records-and-loop-feedback.md)（`proposed`），不在本文件范围。

## Optional Handoff Configuration And Strict Version Gate

### 风险

低版本图静默丢弃 `handoff` 字段、非 Agent 节点接受该字段、显式 `false` 绕过版本门禁，或编辑器降版本后损坏已有配置。

### 前置状态

- 构造自动与交互式 Agent 节点分别携带 `handoff: true`、`handoff: false`、`handoff: null`、非布尔值及缺省字段的图；
- 分别使用 `agentConfig.schemaVersion` 缺失、3、4、5、6；版本 6 同时携带 `completion`、`completionSignal`、`autoAcceptAgentCompletion`、`failureBlock` 等旧字段；
- 构造非 Agent 节点携带 `handoff` 字段，以及未升版本（3–5）却附加 `handoff: true` 的图。

### 触发

保存图、导入/交换校验、启动解析、编辑器切换开关与移除字段。

### 必须成立

- `handoff` 缺省表示关闭且不提升版本；版本 6 下 `handoff: false` 合法关闭、`handoff: true` 合法开启（仅 Agent 节点），`null` 或非布尔值是校验错误；
- `schemaVersion < 6` 或缺失版本时，出现任何 `handoff` 键（含显式 `false`、`null` 或非布尔值）都在 Rust 图解析、TypeScript `workflow-mock` 与导入/交换校验被一致拒绝，不按关闭静默忽略；
- 版本 6 下既有 v4/v5 字段继续按原语义合法；`handoff: true` 只出现在 Agent 节点；
- 编辑器在存在 `handoff: true` 时写版本 6，关闭并移除字段后按既有规则回落到所需最低版本；
- 合法编码的版本 6 图被旧版 Desktop、Cloud 与 `v2-server` 通过版本门禁显式拒绝；新版校验拒绝未升版本却附加 `handoff` 的旧版本图，不依赖旧客户端对未知字段的处理。

### 禁止结果

低版本或非 Agent 节点接受 `handoff`；显式 `false` 绕过版本门禁；旧版静默剥离版本 6 字段后继续执行；编辑器关闭开关留下半残对象或错误版本。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 版本 6 下 `handoff` 布尔形状、Agent 节点限制与旧字段超集兼容 | Rust `handoff_requires_version_6_and_belongs_to_agent_nodes`、`handoff_declares_a_bounded_string_variable_only_when_enabled`；workflow-mock `accepts booleans at version 6 and rejects non-booleans`、`keeps v4/v5 fields valid at version 6 and rejects handoff on non-Agent nodes` | `Covered` |
| `schemaVersion < 6` 或缺失版本拒绝任何 `handoff` 键（含 `false`/`null`/非布尔）且三端校验一致 | Rust `handoff_requires_version_6_and_belongs_to_agent_nodes`（版本 3/4/5、缺失版本与 `false`/`null`/非布尔）；workflow-mock `requires version 6 for any present handoff key including false and null`；workflow-transfer 表驱动用例「handoff without version 6」「a non-boolean handoff」 | `Covered` |
| 旧客户端版本 6 门禁与编辑器版本升降级正确 | 编辑器 `defaults off and writes schemaVersion 6 when enabled`、`removes the field and falls back to the required version when disabled`、`keeps version 6 on a handoff node when the interactive completion policy changes`、`keeps version 6 on a node that still carries handoff: false`；workflow-mock `selects version 6 for handoff and falls back to older requirements`、`keeps version 6 while a node still carries a handoff key`。旧版 Desktop/Cloud/`v2-server` 的拒绝未做旧二进制实测，仅由既有版本门禁约束 | `Partial` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D1.1、2、D1.6、不变量 2、验收义务 2。

## Disabled Handoff Adds No Tools Or Submission Instructions

### 风险

未开启 `handoff` 的节点被注入交接工具或提交指令、声明了 `{node}.handoff`，或回归测试把默认生效的 D4 客观事实与 D5 出处说明误判为失败。

### 前置状态

- 版本 3/4/5 的既有工作流图与关闭 `handoff`（含缺省与版本 6 显式 `false`）的 Agent 节点；
- 节点引用上游 `.output` 且存在直接前驱；同时准备未开启节点的 `.structured_output` 与结构化解析场景。

### 触发

派发节点、组装提示词、渲染变量模板、读取变量目录与完成节点。

### 必须成立

- 未开启节点不注入 `ora_submit_node_handoff` 或交接提交指令、不签发交接 token、不声明 `{node}.handoff`，引用按 `Undeclared` 报错；
- `.output`、`.structured_output`、结构化输出解析与完成门禁与升级前一致；编辑器关闭开关移除字段；
- D4 的系统客观事实与 D5 的出处说明仍按默认规则生效，不因 `handoff` 关闭而关闭；
- 版本 3/4/5 旧图语义不变。

### 禁止结果

关闭 `handoff` 后出现交接工具/指令/变量声明；或把 D4/D5 的默认行为误判为兼容性回归而移除。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 关闭 `handoff` 不注入工具/指令、不声明变量、`.output` 与解析不变 | `handoff_declares_a_bounded_string_variable_only_when_enabled`（关闭时引用报 `Undeclared`）、`previous_handoff_for_dispatch_requires_current_node_handoff`、既有 `.output`/结构化输出/完成门禁回归；未开启节点不注入工具与指令缺直接断言（执行器按 `config.handoff` 分支签发，E2E 只覆盖开启节点） | `Partial` |
| D4 客观事实与 D5 出处说明对未开启节点仍默认生效 | `workflow_context_names_topology_without_implicit_agent_authored_content`、`workflow_context_excludes_all_node_outputs`、`workflow_context_adds_facts_only_for_direct_predecessors_through_conditions`（未开启 `handoff` 的默认节点）、`wraps_cross_node_placeholders_and_leaves_non_node_sources_unwrapped` | `Covered` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D1.3、5、兼容边界、不变量 1、验收义务 1。

## Host Handoff Mcp Endpoint And Attempt Token Seal

### 风险

交接工具泄露到普通会话或完成/判定端点、污染插件 MCP 白名单，或旧 token/非法调用覆盖已接受提交；不支持 HTTP MCP 的 Agent 被误计入缺失。

### 前置状态

- 自动与交互式 Agent 节点分别处于未开启 `handoff`、开启且 Agent 连接声明 `http_mcp_supported: true`、开启且声明 `false`、宿主 MCP 初始化失败四种场景；
- 同一 attempt 内存在合法调用、参数非法/未知 token 调用，以及结算/取消后的迟到调用；存在多次合法调用与物理发送重发。

### 触发

启动节点会话、注入指令、调用 `/mcp/handoff/{token}` 的 `tools/list` 与 `tools/call`、重发与结算/取消 attempt。

### 必须成立

- `/mcp/handoff/{token}` 只暴露 `ora_submit_node_handoff`，与 `/mcp/{token}`、`/mcp/verdict/{token}` 互不暴露；不进入冻结图 `mcps`、`SessionMcpSelection::Explicit` 或插件 MCP 白名单；
- 四个字段均必填、去空白非空，未知字段拒绝；非法参数、未知/过期 token、`not_awaiting`、超硬上限或落盘失败返回错误且不覆盖此前已接受的合法提交；同一 attempt 多次合法调用以最后一次为准；
- 每次物理发送轮换 token 并清空挂起提交，重发后旧 token 失效（`stale_attempt`）；结算时原子封存最后合法提交并撤销 token，迟到调用被拒；
- 自动节点可同时获得判定与交接两个独立端点；Agent 声明 `http_mcp_supported == false` 时不注入交接工具/指令并记录 `unsupported`，不计为 `missing`；
- 宿主 MCP 启动或注入失败按运行期基础设施错误走自动重试/失败，不伪装为缺失。

### 禁止结果

向未开启节点或普通会话暴露交接工具；非法/过期调用改写已接受提交；旧发送的迟到提交进入新 attempt；不支持 HTTP MCP 或宿主故障被统计为 Agent 漏交。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 端点隔离、工具参数校验与 `tools/list` 隔离 | `handoff_endpoint_lists_only_the_handoff_tool_and_accepts_a_submission`、`validates_each_section_after_trimming_whitespace`、`invalid_arguments_and_spill_failures_keep_the_accepted_submission` | `Covered` |
| per-attempt token 轮换、重发失效、非法调用不覆盖与结算封存撤销 | `token_rotation_clears_pending_and_rejects_stale_or_late_calls`、`attempt_handle_rotates_on_each_send_and_seals_once`、`completion_writes_the_handoff_variable_and_failure_keeps_the_payload_record`、E2E `interactive_handoff_stays_submittable_through_human_turns_and_writes_the_variable` | `Covered` |
| `http_mcp_supported == false` 不注入并记 `unsupported`；宿主注入失败按基础设施错误 | `host_servers_drop_the_handoff_endpoint_without_http_mcp`（`session/new`、`session/load` 与 MCP 刷新共用过滤入口）；`unsupported` 的实际写入路径与宿主 MCP 初始化/注入失败按基础设施错误的执行器路径无专用直接测试 | `Partial` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D2.1–3、D2.4、不变量 4、5、验收义务 3。

## Session Host Capabilities Compose And Migrate

### 风险

可组合宿主能力编码无法持久化或重启恢复、自动节点把运行期能力写入数据库、迁移扩展取值遗漏旧行/降级映射，旧版本读取新值时启动失败。

### 前置状态

- 旧版本数据库含 `sessions.host_capabilities` 为 `'none'` 与 `'workflow_completion'` 的会话；
- 需要持久化的交互式组合：`workflow_completion` + `workflow_handoff`、仅 `workflow_handoff`；自动节点同时开启判定与交接但不持久化能力，数据库记 `'none'`；
- 构造升级后再降级的数据库迁移路径。

### 触发

数据库升级迁移、创建/更新 workflow 会话、Desktop 重启后懒恢复会话、执行降级迁移并用旧版本打开数据库。

### 必须成立

- `SessionHostCapabilities` 为可组合集合，规范化编码固定顺序、无空格、逗号分隔，空集为 `none`；数据库 CHECK 允许 `'none'`、`'workflow_completion'`、`'workflow_handoff'`、`'workflow_completion,workflow_handoff'`；
- 升级迁移保持旧行语义与读取；交互式所需组合持久化并在重启懒恢复后恢复对应工具端点；自动节点 `workflow_handoff` 与 `WorkflowTaskVerdict` 仅运行期生效，数据库记 `'none'`；
- 降级迁移把含 `workflow_completion` 的新组合归一为 `'workflow_completion'`，仅 `workflow_handoff` 归一为 `'none'`；旧版本未降级读取未知值或版本 6 图时 fail-closed；
- 迁移编号按合并时 main 最新编号顺延，不改既有迁移。

### 禁止结果

重启后丢失交互式组合能力；自动节点运行期能力写入数据库触发约束；旧版本因新能力值无法升级/启动；降级映射丢失原有完成能力或留下未知值。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 可组合集合编解码、迁移扩展约束与旧行保持 | `session_host_capabilities_compose_and_round_trip`、`upgrade_preserves_old_rows_and_extends_the_check`（真实 SQLite：旧行保留、新组合允许、未知值拒绝） | `Covered` |
| 重启后交互式组合恢复，自动节点能力仅运行期且 DB 记 `'none'` | `session_host_capabilities_compose_and_round_trip`（含 `RuntimeOnly` 的自动集合持久编码为 `none`、交互式组合编码）、既有 E2E `a_restarted_backend_restores_the_completion_tool`（重启恢复 completion）；`workflow_handoff` 组合的真实重启恢复未单独 E2E | `Partial` |
| 降级迁移映射与旧版本读取未知值 fail-closed | `downgrade_maps_new_combinations_to_values_old_builds_understand`、`session_host_capabilities_compose_and_round_trip`（未知编码报错）、`upgrade_preserves_old_rows_and_extends_the_check` | `Covered` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D2.4、不变量 5、验收义务 3。

## Final Attempt Sealing And Blocked Force Release

### 风险

失败/阻塞尝试提前写入变量、阻塞节点强制放行时已合法提交的交接说明被丢弃、阻塞重试丢失交接说明，或交互式新回合/未定型停靠覆盖已封存结果。

### 前置状态

- 自动节点成功、失败、`FailedHandled` 与同时开启 `failureBlock` + `handoff` 后判定失败/缺失停靠 `Pending` 的场景；
- 阻塞节点上存在已封存交接说明与无提交两种候选，分别执行 `completeWorkflowNode(force: true)` 与 `retryBlockedWorkflowNode`；
- 交互式节点已定型回合停靠、新人工回合已定型、以及 provisional/`turn_unknown`/`force` 停靠。

### 触发

尝试结算、任务判定阻塞停靠、强制放行、阻塞后人工重试、交互式新回合 park 与完成。

### 必须成立

- 自动成功结算在同一事务写入 `{node}.handoff` 并保留 checkpoint/file_changes payload；缺失成功时 `payload.handoff.status = "missing"` 且不写变量；
- 失败、`FailedHandled` 或阻塞停靠未放行不写变量；失败尝试保留已封存交接说明于 `payload.handoff` 供重试注入与审计；
- 阻塞停靠时候选交接说明随 `blockedOutcome` 一起持久化；强制放行在同一完成事务写入候选业务输出与 `{node}.handoff`，无提交时保持未赋值，不凭空生成；
- 阻塞人工重试把阻塞行结算为失败时保留其交接说明，新尝试不继承变量，按 D6 注入 `deadEnds`/`assumptions`；最终成功写自己的交接说明；
- 交互式只以最终停靠且已定型尝试写入变量；新已定型回合更新停靠视图，未定型 provisional/`turn_unknown` 丢弃挂起且不覆盖上一已定型引用；`force` 不凭空生成缺失交接说明；下游引用未声明/未赋值按 `Undeclared`/`UnsetVariable` 在下游启动前失败。

### 禁止结果

失败或被吸收失败尝试写变量；阻塞强制放行丢失合法提交；阻塞重试丢交接说明；未定型新回合覆盖上一已定型封存内容；`force` 编造内容。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 自动成功同一事务写变量，失败/`FailedHandled`/缺失不写变量 | `completion_writes_the_handoff_variable_and_failure_keeps_the_payload_record`（成功写 `agent.handoff`、缺失与失败不写且失败行保留 `payload.handoff`）；`FailedHandled` 未单独断言 | `Partial` |
| 阻塞停靠保存候选，强制放行同一事务写入变量，无提交不编造 | `force_release_preserves_a_submitted_candidate_handoff`、`force_release_without_candidate_handoff_adds_nothing`、`task_verdict_retry_replaces_only_the_blocked_attempt`（阻塞停靠持久已封存候选交接说明）；`task_verdict_retry_replaces_only_the_blocked_attempt` 的载荷是测试手工构造的，没有经过执行器停靠路径；`force_release_*` 只检查补丁内容，没有检查变量写入 | `Partial` |
| 阻塞后人工重试保留交接说明并供 D6 注入新尝试 | `task_verdict_retry_replaces_only_the_blocked_attempt`（失败行保留 `payload.handoff` 与 `file_changes_status`）、`previous_handoff_for_injection_reads_submitted_sections_and_spill_path`；缺阻塞重试到新尝试实际注入的派发层断言 | `Partial` |
| 交互式最终已定型尝试规则、未定型丢弃保留旧引用与下游错误码 | `handoff_observations_preserve_each_turn_and_update_idempotently`、`a_later_parked_turn_clears_the_previous_turns_handoff_fields`（已定型回合更新停靠视图）、`cancelled_and_provisional_handoffs_carry_exclusion_reasons`（排除原因）、`handoff_declares_a_bounded_string_variable_only_when_enabled`（模板求值的 `Undeclared`/`UnsetVariable`）、E2E `interactive_handoff_stays_submittable_through_human_turns_and_writes_the_variable`（已定型人工回合可提交并在完成时写变量）；缺未定型回合丢弃挂起提交并保留上一已定型引用的直接断言 | `Partial` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D1.4、D2.5、D6.1、不变量 3、6、验收义务 4、10。

## Spill Files Are Independent And Lifecycle Bound

### 风险

后续回合或同一 attempt 的后续提交覆盖已封存落盘文件，导致旧引用读到未封存内容；超限被静默截断、产生虚假指针或落盘进入工作区影响 Git/回滚。

### 前置状态

- 规范文本长度分别为 1500、1501、10000、10001 字符的提交；落盘写入失败的场景；
- 同一 attempt 多次合法落盘提交，以及先落盘后改为 ≤1500 字符内联提交；
- 交互式第一回合落盘并封存，第二回合提交落盘后在封存前中断（provisional/`turn_unknown`）；另构造已封存引用、未引用孤儿文件与运行删除场景。

### 触发

调用宿主工具提交、重发/新回合提交、封存/完成、运行删除与启动孤儿清理。

### 必须成立

- ≤1500 字符内联完整规范文本且不产生文件；1501–10000 字符写独立文件并返回含绝对路径的短指针，指针 ≤1500 字符且不截断正文；>10000 或落盘失败返回错误、不写文件、不产生虚假指针且不覆盖此前合法提交；
- 每次被接受的落盘提交写入按 run/node_run/submission 唯一的新文件；未封存的候选不更新持久引用，封存时才把 `payload.handoff.spillPath` 与变量指针更新到胜出提交；
- 交互式第一回合已封存落盘引用在第二回合临时提交或中断时内容不变，仍可读到第一回合原文；
- 同一 attempt 先落盘后改为内联时，封存只保留内联结果、清除 `spillPath`，旧落盘文件不再被引用；
- 落盘文件逐字等于规范文本，位于 Desktop 托管运行数据区，不出现在工作区 `file_changes`、`git status`、检查点或回滚中；运行删除与启动孤儿清理回收未被任何持久引用保留的文件并保留仍被引用（含已封存/已定型记录）的文件。

### 禁止结果

按 `node_run_id` 复用路径覆盖已封存文件；落盘文件进入用户工作区或 Git 元数据；超限截断正文；无提交却出现有效路径指针；清理删除仍被引用的文件。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 1500/1501/10000/10001 边界、落盘失败与指针长度 | `inline_limit_is_stored_verbatim_without_a_file`、`oversized_text_spills_to_an_independent_file_with_a_pointer`、`hard_limit_rejects_without_overwriting_the_previous_submission`、`invalid_arguments_and_spill_failures_keep_the_accepted_submission`、`pointer_text_names_the_path_without_truncating_the_body`、`char_count_counts_scalars` | `Covered` |
| 每次提交独立文件、封存才更新引用、旧回合已封存内容不被后续回合改写或中断影响 | `later_submissions_replace_the_pending_view_and_spill_files_are_unique`、`attempt_handle_rotates_on_each_send_and_seals_once`；跨回合落盘交错与中断未做真实入口测试（交互 E2E 只提交内联） | `Partial` |
| 同 attempt 先落盘后内联清除引用并走孤儿清理 | `later_submissions_replace_the_pending_view_and_spill_files_are_unique`（后交内联清除 `spillPath`）、`orphan_prune_removes_unreferenced_files_and_keeps_live_references` | `Covered` |
| 落盘位置不进入工作树观测，孤儿清理保留引用文件 | `oversized_text_spills_to_an_independent_file_with_a_pointer`（只断言文件位于 sessions 托管目录，未检查 `file_changes` 或 `git status`）、`orphan_prune_removes_unreferenced_files_and_keeps_live_references`（运行删除清理与启动孤儿清理保留引用）、`orphan_cleanup_fails_closed_when_references_are_unreadable` | `Covered` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D2.5、D3.3–6、不变量 6、7、验收义务 5。

## Direct Predecessor Objective Facts Use Complete Observed Diffs

### 风险

重试过的前驱漏报早期改动甚至显示“无改动”、并行分支改动被算到前驱名下却无提示、不可判定空列表被当成无改动，或非执行控制节点被误报为不可判定。

### 前置状态

- 平图含直接前驱与非直接前驱、Condition 透明回溯分支；前驱类型覆盖 Agent（自动/交互式/脚本）、Start、Aggregator、`foreach`/`while` 容器与其他控制节点；
- Agent 节点构造：可判定有改动、可判定无改动、基线缺失/损坏、仅声明文件基线、快照超过 64 MiB 上限或捕获失败、旧行无 `file_changes_status` 但非空/空；
- 重试链场景：第 1 次尝试改 `a.rs` 后失败、第 2 次未改文件而成功；链上某次尝试记录缺失/检查点缺失；检查点成功与 `checkpoint_error`；
- 共享工作树上两个并行分支各改一个文件后汇合；单前驱超过 20 个变更文件。

### 触发

节点结算记录观测事实，下游节点组装提示词读取直接前驱持久事实。

### 必须成立

- 只对直接前驱追加系统事实，Condition 沿入边值透明回溯到最近的非 Condition 前驱；非直接前驱不显示；模型在 `.output`/`.handoff` 自报的变更与派发时重新求差都不出现；
- Start、Aggregator、`foreach`/`while` 容器与其他控制节点不显示文件变更事实，也不显示「改动不可判定」；Script 节点显示自身观测且检查点标「不可用」；
- Agent 节点复用 `chain_baseline` 语义按整条重试链汇总：路径并集、增删行饱和求和、检查点取第一次尝试；链上任一尝试记录缺失/不完整/不可判定时标「记录不完整」并列出已知部分，**不得显示「无改动」**；第 1 次改文件失败、第 2 次未改而成功的下游仍看到 `a.rs` 来自第 1 次的改动；
- `file_changes_status = "recorded"` 仅在完整基线（`BaselineScope::Full`）且当前快照在预算内成功取得时写入，空列表显示「无改动」；基线缺失/仅声明文件（`BaselineScope::Declared`）/任一侧快照超上限或失败/旧行空列表显示「改动不可判定」；旧行非空仍按已记录事实展示；
- 摘要措辞为「该节点执行期间观测到的工作树变化」；同一工作树窗口内存在其他节点/运行并行执行时附「可能包含其他执行的改动」提示，两个并行分支各改一文件汇合时下游可观察到提示；
- 摘要正确显示总文件数、增删行总计、最多 20 个路径与「另有 N 个文件」、检查点短 oid 或不可用标记；未结算前驱不显示事实摘要；
- `workflow_context_*` 测试断言不自动带 Agent 撰写内容但允许系统状态与客观事实。

### 禁止结果

重试链只取最新尝试导致漏报或误报无改动；并行改动被断言为前驱独有写入；空/不可判定被显示为无改动；Start 或容器显示「改动不可判定」；截断超过 20 个路径且不告知剩余数量。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 直接前驱/非直接前驱/Condition 透明回溯与模型自报排除 | `workflow_context_adds_facts_only_for_direct_predecessors_through_conditions`、`condition_is_transparent_and_control_nodes_have_no_facts`、`workflow_context_names_topology_without_implicit_agent_authored_content` | `Covered` |
| 各前驱类型边界：Start/Aggregator/容器不显示事实，Script 显示观测且检查点不可用 | `condition_is_transparent_and_control_nodes_have_no_facts`、`script_predecessor_reports_changes_with_unavailable_checkpoint`；只测了 Start、Condition 与 Script，缺 Aggregator、`foreach`/`while` 容器不显示事实的直接断言 | `Partial` |
| 重试链汇总、第一次检查点与不完整标记（含第 1 次改文件失败第 2 次成功场景） | `retry_chain_merges_attempts_and_marks_incomplete_records`、`workflow_context_reads_retry_chain_facts_from_history` | `Covered` |
| `recorded` 空列表为无改动，缺失/仅声明/超上限/旧行为不可判定 | `unavailable_and_legacy_rows_distinguish_undecidable_from_no_changes`、`file_changes_status_requires_a_full_baseline_and_current_snapshot` | `Covered` |
| 并行观测措辞与并行归属提示 | `overlapping_parallel_attempt_adds_the_shared_worktree_hint`、`other_scope_and_other_run_attempts_add_the_hint_only_when_they_overlap`、`shared_worktree_attempts_span_the_workspace_and_exclude_other_workspaces`；派发层接入 `list_shared_worktree_attempts` 缺单测（换回只查当前作用域时单测不会失败） | `Partial` |
| 20 路径上限、总数/增删行统计与检查点标识 | `change_summary_lists_twenty_paths_and_announces_the_rest`，以及 `condition_is_transparent_and_control_nodes_have_no_facts`、`script_predecessor_reports_changes_with_unavailable_checkpoint` 中的检查点断言 | `Covered` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D4、不变量 8、9、验收义务 6。

## Provenance Shell Escapes Titles And Uses Fresh Nonces

### 风险

跨节点内容未包出处、Start/系统事实被误包、标题注入或固定结束标签被正文伪造、行内短值打断原句，或外壳改动变量存储值/求值。

### 前置状态

- Agent 提示词引用其他节点的 `.output`、嵌套 `.structured_output`、`.handoff`、脚本输出、复合/循环暴露变量；另含 Start 输入、全局变量、`sys.*`、D4 系统事实与 D6 重试注入；
- 来源节点标题含引号、尖括号、`&` 与换行；变量值为单行短值（分支名、退出码）与多行长文本；中英文运行 locale。

### 触发

渲染 Agent 提示词变量引用与重试注入、比较变量池存储值与 Condition/脚本输入/局部调试预览。

### 必须成立

- 每个跨节点节点产出占位符与重试注入都被出处外壳包裹，含来源节点 id/title、尝试序号（解析不到时不编造）、复合成员轮次/项、非指令定性；Start 输入、全局变量、`sys.*` 与系统客观事实不包；
- 节点标题/属性被转义，每次渲染生成随机 nonce 并同时写入开闭定界标记；固定静态结束标签无法伪造；
- 单行短值（无换行且 ≤80 字符）使用同含义行内形式，不打断原句；多行或超过阈值使用完整块；两种形式均保留来源与「非指令」定性；
- 变量池存储值、`render_variable_template` 解析/报错、Condition 求值、脚本输入、聚合与结构化输出解析保持原值；出处说明无关闭开关；中英文外壳本地化正确。

### 禁止结果

未包出处或可关闭；标题/值未经转义破坏属性；静态结束标签被正文伪造；行内形式破坏原句或泄漏到变量池/求值；Start 或系统事实被误包。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 所有跨节点变量占位符与重试注入逐条包外壳，例外范围正确 | `wraps_cross_node_placeholders_and_leaves_non_node_sources_unwrapped`、`wraps_nested_structured_outputs_and_handoffs`、`wraps_iteration_and_loop_exposed_variables`、`loop_body_resolves_outer_and_container_owners_against_the_root_graph`、`loop_members_referencing_each_other_are_wrapped`、`retry_handoff_injection_wraps_both_sections_and_keeps_explicit_none`、E2E `assert_provenanced_iteration_value` | `Covered` |
| 标题转义与每次渲染随机 nonce 定界防伪造 | `escapes_titles_and_uses_fresh_matching_nonces` | `Covered` |
| 行内短值形式与多行块选择、中英文文案 | `selects_inline_form_for_short_single_line_values_only`（中文行内短值、英文超长多行块）、`non_agent_sources_use_carried_content_wording`、`retry_handoff_injection_wraps_both_sections_and_keeps_explicit_none` | `Covered` |
| 变量池、Condition、脚本输入、调试预览与结构化解析保持原值 | `wraps_cross_node_placeholders_and_leaves_non_node_sources_unwrapped`（变量池与通用模板渲染保持原值）；Condition、脚本输入、调试预览与结构化解析仅由未改动的求值入口与既有回归覆盖，无专门断言 | `Partial` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D5、不变量 10、11、验收义务 7。

## Retry Injects Previous Handoff Dead Ends And Assumptions

### 风险

重试重复走死路、注入未受 `inject_last_failure` 控制、落盘长正文挤爆提示词或静默截断、记录字段与实际注入不一致。

### 前置状态

- 同一节点上次失败尝试（含自动重试耗尽、阻塞后人工重试）已封存内联交接说明与落盘交接说明；
- `deadEnds`/`assumptions` 为“无”、内联合计 ≤1500 字符、落盘正文两段合计 >1500 字符；另构造落盘路径缺失；
- `run.payload.inject_last_failure` 开启与关闭，上次未提交或节点未开启。

### 触发

派发新尝试，渲染 `previous_failure` 与交接说明注入并记录 payload。

### 必须成立

- 开启注入且上次失败尝试有已封存交接说明时，新尝试注入 `deadEnds` 与 `assumptions` 并包 D5 出处外壳（标明上一次尝试序号）；“无”如实注入；
- 两段正文合计 ≤1500 字符时完整注入；超过 1500 字符时不截断正文，改为注入带 `spillPath` 绝对路径的简短指针块并包外壳；路径缺失时如实说明未注入正文，不阻塞重试；
- `inject_last_failure` 关闭时既有失败信息与交接说明两段都不注入；上次未提交或节点未开启时不追加且不阻塞；
- 渲染结果写入 `payload.injected_failure_context`，`payload.error_detail.injects_previous_failure` 与实际注入一致；阻塞后人工重试按失败行保留的封存交接说明注入。

### 禁止结果

忽略注入开关；只注入部分字段或无来源外壳；超预算时截断正文或整段静默丢失；payload 记录与原文字段不一致；阻塞重试丢失注入。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 内联交接说明注入 `deadEnds`/`assumptions` 并包外壳，“无”保留 | `retry_handoff_injection_wraps_both_sections_and_keeps_explicit_none`、`previous_handoff_for_injection_reads_submitted_sections_and_spill_path` | `Covered` |
| 1500 字符预算与超预算落盘路径指针块、不截断正文 | `retry_handoff_injection_uses_a_pointer_block_over_budget`（1000+501 字符转指针块、缺路径如实说明、不截断正文） | `Covered` |
| `inject_last_failure`、未提交/未开启边界与 payload 记录一致 | `previous_handoff_for_injection_reads_submitted_sections_and_spill_path`（开关关闭、`missing`/`unsupported` 返回 `None`）、`previous_handoff_for_dispatch_requires_current_node_handoff`、`completion_writes_the_handoff_variable_and_failure_keeps_the_payload_record`（失败行的 `injects_previous_failure`）；缺派发层断言，普通自动重试与阻塞重试都未断言实际交接注入与新尝试 `payload.injected_failure_context` 记录一致 | `Partial` |
| 阻塞后人工重试路径注入 | `task_verdict_retry_replaces_only_the_blocked_attempt`（阻塞失败行保留交接说明）、`retry_handoff_injection_wraps_both_sections_and_keeps_explicit_none`；缺阻塞重试后新尝试实际注入的派发层断言 | `Partial` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D6、不变量 12、验收义务 8、10。

## U1 Observations Exclude Non Samples And Preserve Turns

### 风险

交互式新回合覆盖早期样本、完成重复计数、取消/崩溃/不支持 HTTP MCP 被算作 Agent 没交，导致 U1 遵从率失真，或缺失改变节点状态/自动改默认值。

### 前置状态

- 开启 `handoff` 的自动与交互式节点：交互式连续两个已定型回合分别 `submitted` 与 `missing` 后完成，另构造同一尝试重复结算与自动重试；
- Agent 连接声明 `http_mcp_supported: false`；用户取消、会话崩溃/`turn_unknown`、宿主 MCP 初始化失败；多 Agent 类型分桶。

### 触发

每次尝试结算记录观察、节点完成、从本地数据汇总 U1。

### 必须成立

- 每次结算按稳定尝试身份幂等记录一条观察（状态 `submitted`/`missing`/`unsupported`、`agentCli`、尝试身份、存储方式、字符数、落盘路径等）；交互式多回合保留逐尝试样本，早期 `submitted` 不被后续 `missing` 覆盖，完成复用最终停靠样本不重复计数；
- `http_mcp_supported == false` 记 `unsupported`，不计入 `missing` 或分母；用户取消、崩溃/`turn_unknown`、宿主 MCP 基础设施故障不计入分母并可记排除原因；
- 遵从率 = `submitted / (submitted + missing)`，按冻结 `executor.agent_cli`（`claude_code`/OpenCode/插件 Agent）分桶，可从本地数据库/诊断输出汇总；`unsupported` 单列；
- 缺失不改变节点状态、不新增完成 blocker、不影响下游调度（下游引用时才报错）；数据只留本地，无远程遥测；默认开启不因数据自动改变。

### 禁止结果

覆盖早期尝试导致 50% 遵从率显示成 0%；完成重复计数；取消/崩溃/不支持写入 `missing`；缺失使节点失败或自动切换默认开启；远程上报。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 按稳定尝试身份记录与交互式多回合保留、完成不重复计数 | `handoff_observations_preserve_each_turn_and_update_idempotently`、`a_later_parked_turn_clears_the_previous_turns_handoff_fields`、E2E `interactive_handoff_stays_submittable_through_human_turns_and_writes_the_variable`（完成前有两条 `handoffObservations`，完成后只检查变量）；缺完成后仍只有原两条观察样本的直接断言 | `Partial` |
| `unsupported` 与取消/崩溃/故障排除口径 | `cancelled_and_provisional_handoffs_carry_exclusion_reasons`、`u1_summary_buckets_by_agent_cli_and_excludes_non_samples`（`unsupported` 与带排除原因的样本不计入遵从率分母）；`unsupported` 的实际写入路径无直接测试 | `Partial` |
| 按 `agent_cli` 分桶汇总与本地存储、无遥测、缺失不改变状态 | `u1_summary_buckets_by_agent_cli_and_excludes_non_samples`、`u1_summary_prefers_interactive_turn_observations`、`a_later_parked_turn_clears_the_previous_turns_handoff_fields`（经真实数据库调用 `u1_summary`）、`completion_writes_the_handoff_variable_and_failure_keeps_the_payload_record`（缺失不写变量且节点完成）；汇总为本地 `#[cfg(test)]` 查询辅助，无生产入口或远程上报 | `Covered` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D7、不变量 13、验收义务 9。

## Inspector And Completion Warning Project Handoff State

### 风险

变量目录错误展示 `handoff`、运行页读取会话历史或展示过时内容；交互式追加回合漏交时无提示导致下游启动才失败。

### 前置状态

- 可见祖先中部分开启/未开启 `handoff`，含外层与复合区域节点；运行页已有内联、落盘与缺失三种持久 payload/变量；
- 交互式节点冻结图下游引用 `{node}.handoff`，最终停靠尝试未提交；另构造下游未引用与已提交场景。

### 触发

打开编辑器变量目录/节点检查器、读取运行页交接页签、交互式完成前投影。

### 必须成立

- 变量目录仅对 `handoff == true` 的可见祖先列出 `handoff`，类型 `string`，沿用祖先可见性规则；
- 节点检查器开关默认关、开启写版本 6、关闭移除字段并回落版本；
- 运行页「交接」页签从持久 `payload.handoff` 与变量值展示四段内容、落盘路径或缺失提示，不读取会话历史；
- 下游引用 `{node}.handoff` 且最终停靠尝试未提交时，交互式完成前显示非阻塞提示「下游引用了交接说明，本轮尚未提交」，可继续对话补交或直接完成；直接完成不改变完成门禁与 `force` 审计，下游启动时仍按 `UnsetVariable` 报错；下游未引用或已提交时不显示该提示。

### 禁止结果

对未开启祖先列出 `handoff`；运行页读取会话历史或展示与持久状态不一致；把缺失提示做成完成 blocker 或改变 `force` 审计。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 变量目录/检查器开关与版本联动 | workflow-mock `declares handoff as a string only for enabled visible ancestors`；编辑器 `defaults off and writes schemaVersion 6 when enabled`、`removes the field and falls back to the required version when disabled`、`keeps version 6 on a handoff node when the interactive completion policy changes`、`keeps version 6 on a node that still carries handoff: false` | `Covered` |
| 运行页交接页签只读持久投影，内联/落盘/缺失展示一致 | `projects submitted inline/spilled handoff facts without reading session history`、`shows a missing hint when the final parked attempt has no handoff payload`、`shows unsupported agents distinctly from missing submissions` | `Covered` |
| 交互式完成前非阻塞缺失提示的触发范围与不阻塞完成 | `detects a prompt placeholder on a transitive downstream node`、`detects selector arrays in condition and script nodes`、`ignores references on upstream or unrelated nodes`、`shows the non-blocking handoff warning when downstream references are pending`、`hides the handoff warning when no downstream reference is pending`；提示组件的测试直接传入布尔值，没有覆盖「已提交则不提示」等判断条件 | `Partial` |

### 决策依据

[节点间交接说明第一期决策](../../../../decisions/desktop/core/workflow/20261221-node-context-handoff.md) D1.6、不变量 1、验收义务 11。
