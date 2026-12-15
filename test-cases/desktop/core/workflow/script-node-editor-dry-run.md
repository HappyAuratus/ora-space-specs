# 脚本节点编辑态单节点 Mock 试跑与输出 Schema 同步

本文件维护[工作流脚本节点编辑态单节点 Mock 试跑与输出 Schema 同步决策][decision]的核心验证义务。决策已进入 `implemented` 阶段，当前代表性直接证据指向 `ora-space/desktop#926` head `364e4aa6`（待 `#926` 合入 `main` 后更新为 `main` 提交）。

## Dry Run Is Strictly Non Persistent And Relaxes Only Unbound Input Selectors

### 风险

若编辑态单节点试跑向 SQLite 写入运行记录、触发自动重试或创建 Agent session，会污染正式运行历史与调度状态；若对尚未连线的草稿节点强制校验 `inputs.variableSelector`，会阻塞编辑态快速试跑；若接受非 JSON 对象的 `mockInputs`，又会把畸形数据传入脚本进程。

### 前置状态与触发

用户在编辑器中打开 `script` 节点（草稿可未保存，且 `inputs` 允许尚未绑定上游 `variableSelector`），提供 `mockInputs` 并触发 `workflowRun.dryRunScript`。

### 必须成立

- 试跑绝不向 `workflow_runs`、`workflow_node_runs` 或任何调度/会话表写入记录，不创建或绑定 Agent session，也不触发自动重试（即使配置了 `scriptConfig.retry`）。
- 试跑复用正式运行的 `runtime`、`source`、`outputs`、`timeoutMs`、`workingDir` 与 `env` 校验逻辑，仅放宽 `inputs` 的 `variableSelector` 绑定要求，运行时输入完全取自 `mockInputs`。
- 非法 JSON 或非 JSON 对象形态的 `mockInputs`（如数组、标量、语法错误）在启动子进程前直接返回 `status = "failed"`、`failureKind = "script_invalid_config"`。

### 禁止结果

写入任何运行/节点/会话持久化记录、触发自动重试、因草稿未绑定 `variableSelector` 拒绝合法试跑，或把非对象形态的 `mockInputs` 送入脚本进程。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 试跑结束后 `workflow_runs`、`workflow_node_runs` 与 Agent session 表零新增记录，且忽略 `scriptConfig.retry` 仅执行单次尝试 | [`dry_run_script_writes_no_tables_and_ignores_retry`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/operations/script_dry_run.rs#L127) | Covered |
| 编辑态配置解析复用正式规则并仅放宽 `inputs` 的 `variableSelector` 绑定；非 JSON 对象或语法错误的 `mockInputs` 在启动子进程前以 `script_invalid_config` 拒绝 | [`dry_run_config_allows_unbound_input_selectors_and_enforces_guardrails`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/application/src/workflow_run/engine/script_dry_run.rs#L189)、[`dry_run_rejects_non_object_mock_inputs`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L480)、[`rejects malformed mock inputs JSON before calling the backend`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/packages/app-shell/src/features/workflow-editor/script-node-details.test.tsx#L279) | Covered |

### 决策依据

[编辑态单节点 Mock 试跑决策 D1、D2、D3][decision] 及不变量 1、2。

## Dry Run Enforces Workflow Origin Boundaries And Temporary Working Directory Rules

### 风险

若试跑不按后端查询的工作流来源区分边界，外部导入工作流可借编辑态试跑绕过首次运行确认门禁，执行面板不可见的 `workspaceFile` 或借节点自定义环境变量带入未确认代码；若未绑定 `workspaceId` 时允许执行 `workspaceFile` 或自定义 `workingDir`，或未复用工作区路径防穿越校验，会导致脚本访问非预期目录。

### 前置状态与触发

调用 `workflowRun.dryRunScript` 携带 `workflowId`（或缺失）、可选 `workspaceId` 与 `scriptConfig`；后端依据存储中的工作流来源（不信任客户端自报）执行校验。

### 必须成立

- `local` 来源工作流允许 `inline` 试跑并透传节点自定义 `scriptConfig.env`。只有 `workflowId` 对应的工作流存在、来源为 `local`，且绑定有效 `workspaceId` 并通过路径校验时，才允许试跑 `workspaceFile`。
- 环境变量门禁仅检查节点配置的 `scriptConfig.env`：宿主白名单注入的 `PATH` 保留；当工作流为外部导入（非 `local`）或来源缺失（未传 `workflowId`、查无记录或来源未知）时：
  - 仅允许 `source.kind = "inline"`；
  - 在启动子进程前拒绝所有节点自定义 `scriptConfig.env`（含节点自定义的 `PATH`），以 `script_invalid_config` 指明试跑入口、全部键名及修正方式，同时复用非 `local` Python `-I` 隔离；
  - 直接拒绝 `source.kind = "workspaceFile"` 并给出明确原因。
- 传入 `workspaceId` 时，`workingDir` 与 `workspaceFile.path` 沿用既有规范路径校验，拒绝绝对路径、`..` 穿越与符号链接越界。
- 未传 `workspaceId` 时，仅允许 `inline` 且 `workingDir` 为空的脚本在本次试跑专属的临时工作目录作为 `cwd` 执行并在结束后清理该目录；`workspaceFile` 或非空 `workingDir` 必须以 `script_invalid_config` 拒绝。

### 禁止结果

外部导入或来源缺失的工作流试跑 `workspaceFile`、携带节点自定义 `scriptConfig.env`（含节点自定义的 `PATH`）启动子进程、误删宿主白名单注入的 `PATH`，或在未传 `workspaceId` 时执行 `workspaceFile` / 非空 `workingDir`，以及工作区路径穿越逃逸。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 外部导入及来源缺失（未传 `workflowId` / 查无记录 / 来源未知）工作流允许 `inline` 试跑并保留宿主注入的 `PATH`，但直接拒绝 `workspaceFile` 与所有节点自定义 `scriptConfig.env`（含节点自定义 `PATH`）且隔离 Python；`local` 来源透传自定义 `env` | [`dry_run_script_resolves_stored_workflow_origin`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/operations/script_dry_run.rs#L83)、[`dry_run_rejects_implicit_code_loading_for_restricted_origins`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L634)、[`dry_run_preserves_host_path_for_restricted_inline_script`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L688)、[`dry_run_passes_custom_env_for_local_workflow`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L748)、[`dry_run_isolates_python_for_restricted_origins`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L794) | Covered |
| `local` 来源工作流在绑定 `workspaceId` 时支持 `workspaceFile` 与 `workingDir` 并执行路径防穿越校验；未传 `workspaceId` 时仅允许 `inline` + 空 `workingDir` 在临时工作目录执行并在结束后清理 | [`dry_run_rejects_workspace_file_without_workspace_id`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L450)、[`dry_run_rejects_blank_id_and_custom_cwd_without_workspace`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L510)、[`dry_run_executes_real_javascript_script_end_to_end`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L843)、[`working_dir_and_workspace_file_reject_escape_and_symlinks_outside_workspace`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/tests.rs#L115)、[`disables running workspaceFile scripts when no workspace is selected`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/packages/app-shell/src/features/workflow-editor/script-node-details.test.tsx#L410) | Covered |

### 决策依据

[编辑态单节点 Mock 试跑决策 D1、D2][decision] 及不变量 2、3、4；[脚本运行节点决策 D4][script-node]。

## Dry Run Cancellation Handles Pre Registration Races And Process Tree Cleanup

### 风险

用户点击试跑后立刻点击停止或切换节点时，取消请求可能先于试跑注册到达后端；若后端仅取消已注册任务，后到的试跑仍会启动子进程。若试跑取消或超时未强杀整个进程树，或与正式运行共享取消注册表，会留下孤儿进程或干扰正式运行的取消与调试栅栏。

### 前置状态与触发

前端预先生成唯一非空 `dryRunId`，发起 `workflowRun.dryRunScript` 并在注册前或运行中调用 `workflowRun.cancelScriptDryRun`；或脚本运行触发超时、正常/异常退出。

### 必须成立

- `dryRunId` 为必填非空字段，空白 ID 在启动前被拒绝。
- `cancelWorkflowScriptDryRun(dryRunId)` 先于对应 `dryRunWorkflowScript(dryRunId)` 注册到达时，后端记录该 ID 为已取消；后到的同 ID 试跑在注册前检测到已取消标记后不得启动子进程，直接返回 `status = "cancelled"`。
- 试跑运行中收到取消、发生超时或结束时，复用 `LocalProcessBackend` 强杀整个进程树并清理临时工作目录，同时遵守 1 MiB `stdout`/`stderr` 截断与 4 MiB `ORA_OUTPUT_FILE` 上限。
- 试跑的 `ScriptDryRunRegistry` 与正式运行的 `ScriptAttemptRegistry` 完全隔离，取消试跑不会影响任何正在运行的正式工作流节点。

### 禁止结果

注册前取消后仍启动脚本子进程、取消或超时后遗留孤儿后代进程或临时目录、接受空 `dryRunId`，或试跑取消波及正式运行尝试。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 空白 `dryRunId` 被拒绝；取消请求先于试跑注册到达时，后到的同 `dryRunId` 试跑不启动子进程并直接返回 `cancelled` | [`dry_run_rejects_blank_id_and_custom_cwd_without_workspace`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L510)、[`dry_run_cancelled_before_registration_never_executes`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L605)、[`dry_run_rejects_expired_requests_after_pruning`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run_registry.rs#L244)、[`dry_run_accepts_fresh_requests_after_clock_rollback`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run_registry.rs#L270) | Covered |
| 运行中取消与超时均通过 `LocalProcessBackend` 终止整个进程树并清理临时工作目录，且 `ScriptDryRunRegistry` 与正式运行互不干扰 | [`dry_run_can_be_cancelled_via_registry`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L548)、[`cancellation_stops_running_script_tree_and_is_not_auto_retried`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/tests.rs#L608)、[`script_timeout_kills_process_and_reports_timeout_kind`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/tests.rs#L766)、[`temp_script_dir_is_cleaned_up_on_drop_and_restricted_on_unix`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/tests.rs#L61) | Covered |

### 决策依据

[编辑态单节点 Mock 试跑决策 D1、D2][decision] 及不变量 2、7。

## Dry Run Schema Diff Validates Raw Keys And Never Deletes Declared Outputs

### 风险

若 Schema 校验失败时丢弃 `rawOutput`，作者无法查看实际输出并修复声明；若像声明解析那样先裁剪 JSON 键再判断可同步，会生成与原始键不匹配的字段导致持续报错；若一键同步自动删除本次样本未返回的已声明字段，会破坏正式运行依赖该字段的下游节点绑定。

### 前置状态与触发

脚本以 0 退出并写出 `ORA_OUTPUT_FILE`（或未写出而在 `stdout` 打印 JSON）；后端执行 `validate_against_schema`、逐字段对照与类型推导，前端据此展示结果并在用户点击时执行一键同步。

### 必须成立

- 试跑严格遵守 `ORA_OUTPUT_FILE` 单一结构化输出通道，绝不将 `stdout` 中的 JSON 作为结构化输出回退。
- 即使声明的 Schema 校验失败（`status = "schema_mismatch"`），只要 `ORA_OUTPUT_FILE` 包含合法 JSON 对象，响应仍必须原样返回 `rawOutput` 及完整的 `schemaValidation.fields`（含 `matched`、`missing`、`type_mismatch`、`extra`、推导类型与 `syncable` 标志）。
- 后端按统一规则推导 `WorkflowVariableValueType`（整数与浮点均推导为 `number`，已有 `integer` 声明匹配整数值时保持 `matched`；空数组或混合数组推导为 `array[any]`；`null` 推导为 `any`）。
- 可同步性检查复用 `parse_outputs` 的标识符规则与保留名表（`output`、`stdout`、`stderr`、`exitCode`、`structured_output`），但直接校验 `rawOutput` 原始键，不裁剪、不重命名；带前后空白、非法标识符或命中保留名的键必须标记 `syncable = false` 并在一键同步时跳过。
- 一键同步仅更新内存草稿：保留既有已声明字段及顺序、修正 `type_mismatch` 字段类型、追加新增的 `syncable = true` 字段，绝不自动删除 `missing` 字段（在面板中标出由作者手动处理）。

### 禁止结果

从 `stdout` 回退解析 JSON 输出、Schema 校验失败时丢弃 `rawOutput`、裁剪或重命名原始键后同步非法/保留字段，或一键同步删除已声明的 `missing` 字段。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 严格坚持 `ORA_OUTPUT_FILE` 双通道无 `stdout` 回退；Schema 不匹配时仍原样返回 `rawOutput`、逐字段状态与单一事实来源类型推导 | [`dry_run_preserves_raw_output_and_field_checks_on_schema_mismatch`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L363)、[`infers_workflow_variable_types_for_all_json_shapes`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/application/src/workflow_run/engine/script_dry_run.rs#L226)、[`workspace_file_strictly_requires_ora_output_file_and_rejects_stdout_json_fallback`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/tests.rs#L218) | Covered |
| 原始键直接校验保留名与合法标识符（含前后空白键不裁剪不重命名），不可同步字段标记 `syncable = false` 并被同步跳过 | [`inspects_matched_missing_mismatch_extra_and_reserved_fields`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/application/src/workflow_run/engine/script_dry_run.rs#L247)、[`dry_run_preserves_raw_output_and_field_checks_on_schema_mismatch`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/crates/backend/src/workflow/run/script/dry_run.rs#L363) | Covered |
| 一键同步只追加新增可同步字段并修正类型不匹配，绝不自动删除本次未返回的已声明 `missing` 字段 | [`runs a single-node mock dry-run, renders schema mismatch details, and syncs syncable outputs`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/packages/app-shell/src/features/workflow-editor/script-node-details.test.tsx#L105) | Covered |

### 决策依据

[编辑态单节点 Mock 试跑决策 D1、D4][decision] 及不变量 5、6。

## Editor Dry Run Discards Stale Responses And Disables Sync When Inputs Change

### 风险

若用户在试跑进行中切换选中节点或关闭面板而不取消并忽略旧响应，旧试跑结果会覆写其他节点的面板状态；若在同节点试跑返回后作者修改了脚本配置、Mock 输入或所选工作区而仍允许点击一键同步，会把基于过期条件的结果写回当前草稿。

### 前置状态与触发

作者在 `ScriptNodeDetails` 中发起单节点 Mock 试跑，随后在返回前切换节点或关闭面板；或在试跑返回结果后，于同一节点修改 `scriptConfig`、Mock 输入或所选工作区。

### 必须成立

- 切换选中节点或关闭/卸载检查器面板时，前端必须以对应 `dryRunId` 调用 `workflowRun.cancelScriptDryRun` 并忽略该过期请求的异步返回，不得污染目标节点的面板状态。
- 仅当当前展示的试跑结果匹配当前节点、当前 `scriptConfig`、当前 Mock 输入与当前所选工作区，且存在至少一个可同步变更（新增可同步字段或可修正的类型不匹配）时，才启用「同步返回字段到输出变量定义」。
- 节点配置、Mock 输入或所选工作区任一项变更后，旧结果仍可查看，但同步按钮必须禁用，直至基于新条件重新试跑。

### 禁止结果

过期试跑响应覆写其他节点的面板状态、切换或卸载面板时漏发取消请求，或基于已过期配置/输入/工作区的旧结果执行一键同步。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 切换选中节点或卸载 `ScriptNodeDetails` 时主动发送对应 `dryRunId` 取消请求并丢弃过期响应，不污染其他节点状态 | [`cancels an in-flight dry-run when unmounting/stopping/switching`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/packages/app-shell/src/features/workflow-editor/script-node-details.test.tsx#L319) | Covered |
| 仅当试跑结果对应当前节点、当前 `scriptConfig`、Mock 输入与所选工作区且存在可同步变更时启用同步按钮；任一条件变更后旧结果仅可查看且禁用同步 | [`runs a single-node mock dry-run, renders schema mismatch details, and syncs syncable outputs`](https://github.com/ora-space/desktop/blob/364e4aa6bb0afc410543dd7718e5a0017f9682cb/packages/app-shell/src/features/workflow-editor/script-node-details.test.tsx#L105) | Covered |

### 决策依据

[编辑态单节点 Mock 试跑决策 D5][decision] 及不变量 6、7。

[decision]: ../../../../decisions/desktop/core/workflow/20261210-script-node-editor-dry-run.md
[script-node]: ../../../../decisions/desktop/core/workflow/20261208-script-execution-node.md
