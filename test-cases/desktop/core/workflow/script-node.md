# 脚本运行节点的解析、本机执行、安全门禁与恢复边界

本文件维护[工作流脚本运行节点决策][decision]的核心验证义务。决策已随 `ora-space/desktop#922`（提交 `3ece2cdb`）进入 `implemented` 状态；表中 `Covered` 表示有直接测试证据，`Partial` 表示已有证据仅覆盖部分义务，`Missing` 表示尚未交付或尚缺直接证据。

## Invalid Script Configurations And Path Traversals Are Rejected Before Execution

### 风险

非法的语言标识、缺失或越界的 `workspaceFile` / `workingDir`、与系统保留名冲突的输出字段或超界超时配置若进入调度阶段，会导致运行时崩溃、变量池污染或工作区外文件访问。

### 前置状态与触发

冻结图包含 `script` 节点；执行前解析图并推导变量池目录。

### 必须成立

- 仅接受 `python`、`javascript`、`bash`、`powershell` 四种语义化运行时；拒绝未知运行时与缺失 `scriptConfig`。
- `workspaceFile.path` 与 `workingDir` 必须为工作区相对路径，拒绝绝对路径、`..` 穿越、NUL 字符与符号链接指向工作区外。
- 声明式输出字段不得与系统保留名（`output`、`stdout`、`stderr`、`exitCode`、`structured_output`）重名，不得重复，且类型须为引擎支持类型。
- 节点自动声明 `{id}.stdout`、`{id}.stderr`、`{id}.exitCode` 以及全部业务输出 `{id}.{name}`，writer 归属为该脚本节点自身。

### 禁止结果

接受越界路径、静默忽略非法输出声明，或允许非声明节点写入脚本变量。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 合法 `inline`/`workspaceFile` 配置解析通过并声明完整变量池目录 | `crates/application/src/workflow_run/engine/script_tests.rs::parses_inline_python_script_node_and_declares_pool_variables`、`script_output_schema_validates_all_supported_workflow_variable_types` | Covered |
| 拒绝绝对路径、`..` 路径穿越、符号链接越界、保留输出名与非法超时/重试范围 | `crates/application/src/workflow_run/engine/script_tests.rs::rejects_workspace_path_traversal_and_reserved_output_names`、`rejects_script_inputs_referencing_downstream_undeclared_or_unused_nodes`；`crates/backend/src/workflow/run/script/tests.rs::working_dir_and_workspace_file_reject_escape_and_symlinks_outside_workspace` | Covered |

### 决策依据

[脚本运行节点决策 D1、D3、D4][decision] 及不变量 2、8。

## Script Runtime Executes Asynchronously Without Blocking The Scheduling Gate Or Creating Sessions

### 风险

若脚本节点在同步调度锁内执行 I/O 或错误绑定 Agent session，会阻塞整个 run 的状态推进或破坏 session 归属不变量。

### 前置状态与触发

工作流调度波启动就绪的 `script` 节点并派发给执行器。

### 必须成立

- `NodeType::Script` 注册为 `AsyncNodeRuntime`，`node_runtime` 模块保持零 I/O 与零等待源码约束。
- 脚本节点执行过程中绝不创建或绑定 ACP session。

### 禁止结果

跨越 per-run 调度锁等待子进程，或为脚本节点创建会话记录。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| `node_runtime` 模块静态禁 I/O 约束在注册 `ScriptNodeRuntime` 后依然通过 | `crates/application/src/workflow_run/engine/tests.rs::node_runtime_module_performs_no_io_or_waiting`；`crates/application/src/workflow_run/engine/node_runtime.rs::standard_registry_covers_exactly_the_supported_node_types` | Covered |
| 脚本节点完成与失败均经 `WorkflowRunCallback` 串行重入且 `session_id` 保持为空 | `crates/backend/src/workflow/run/script_engine_tests.rs::engine_end_to_end_executes_script_node_and_persists_variables_to_db` | Covered |

### 决策依据

[脚本运行节点决策 D2][decision] 及不变量 1；[根决策 D2][root]。

## Structured Outputs Use ORA_OUTPUT_FILE Exclusively Without Stdout Fallback

### 风险

若从 `stdout` 回退解析 JSON，任何一条调试打印或第三方库警告都会静默破坏或篡改节点业务输出。

### 前置状态与触发

脚本节点声明了业务输出字段并执行结束（退出码为 0）。

### 必须成立

- 宿主写入 `ORA_INPUTS_FILE`（UTF-8 JSON）并向脚本传递 `ORA_OUTPUT_FILE` 路径；用户打印日志仅进入 `stdout`，不污染结构化输出。
- 结构化业务输出只从 `ORA_OUTPUT_FILE` 读取，并强制通过引擎 Schema 校验；仅将声明字段写入变量池。
- 声明了业务输出但未写入 `ORA_OUTPUT_FILE`（即使 `stdout` 恰好输出了合法 JSON 对象），或返回字段类型/必填项不匹配时，必须按 `ScriptOutputSchemaMismatch` 失败。
- 未声明业务输出的脚本节点以退出码 0 结束且未写入 `ORA_OUTPUT_FILE` 时，必须按成功结算（不报 `ScriptOutputSchemaMismatch`）。
- 跨平台（含 Windows 中文 UTF-8）下输入/输出与日志不出现编码损坏。

### 禁止结果

从 `stdout` 回退解析 JSON 作为业务输出、跳过 Schema 校验写入变量池，或将未声明业务输出且退出码为 0 的脚本误判为 `ScriptOutputSchemaMismatch`。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| `stdout` 含调试日志时，`ORA_OUTPUT_FILE` 结构化输出仍正常解析并写入变量池 | `crates/backend/src/workflow/run/script/tests.rs::javascript_inline_separates_stdout_from_structured_json_and_reads_workspace_file`；`crates/backend/src/workflow/run/script_engine_tests.rs::engine_end_to_end_executes_script_node_and_persists_variables_to_db` | Covered |
| 声明业务输出但仅打印 JSON 到 `stdout`、未写 `ORA_OUTPUT_FILE` 时按 `ScriptOutputSchemaMismatch` 失败 | `crates/backend/src/workflow/run/script/tests.rs::workspace_file_strictly_requires_ora_output_file_and_rejects_stdout_json_fallback` | Covered |
| 未声明业务输出的命令型脚本以退出码 0 结束且不写 `ORA_OUTPUT_FILE` 时正常成功 | [command_scripts_succeed_without_declared_outputs_or_output_file](https://github.com/HappyAuratus/desktop/blob/9de83bcd19db5f47d341d2ebe3b1d89f6dcef83d/crates/backend/src/workflow/run/script/tests.rs#L348)（四种命令型脚本，未声明输出且不写文件） | Covered |
| 返回值违反声明类型/必填项时按 `ScriptOutputSchemaMismatch` 失败；Windows 中文 UTF-8 正常往返 | `crates/application/src/workflow_run/engine/script_tests.rs::script_output_schema_validates_all_supported_workflow_variable_types`；`crates/backend/src/workflow/run/script/tests.rs::read_structured_output_strips_utf8_bom_and_enforces_size_limit`、`powershell_default_template_with_utf8_encoding_succeeds_on_windows` | Covered |

### 决策依据

[脚本运行节点决策 D3][decision] 及不变量 4。

## External Imported Workflows With Script Nodes Are Blocked Until Confirmed

### 风险

从市场插件或外部文件导入的工作流可能包含恶意或非预期本地脚本，若未经用户查看脚本内容/路径并显式确认就直接在本机执行，会造成任意本地代码执行风险。

### 前置状态与触发

工作流包含至少一个 `script` 节点，且来源为外部导入（市场插件或本地文件导入）或缺少可信来源记录；通过正式运行（含恢复/重启）或运行内局部调试重算触发执行。Desktop 定时任务当前只有 Prompt 目标，工作流定时扩展已由 [#1895](https://github.com/ora-space/circus/issues/1895) 取消。

### 必须成立

- 宿主持久保存可信的工作流导入来源；来源记录缺失时不得当作本地新建，必须按受门禁约束处理。
- 外部导入工作流经发布（publish）生成的新快照与经复制（duplicate）得到的副本均继承外部导入来源；再导出（re-export）的文档不携带免检标记，重新导入时由宿主写入文件导入来源。
- 外部导入或来源缺失的工作流含 `script` 节点时，首次运行前必须向用户展示完整脚本正文、文件路径和执行配置并取得显式确认。正式运行与运行内局部调试重算遇到缺失或失效的确认时必须拒绝派发并给出明确原因。
- 本地新建（具备可信本地来源记录）或不含 `script` 节点的工作流不受该拒绝门禁阻断。

### 禁止结果

用缺失的确认、缺失的来源记录或其他工作流的确认直接放行脚本执行。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 确认弹窗展示内联脚本正文、文件脚本的路径和正文，以及参数、输入绑定、重试策略等执行配置。用户显式确认后提交所展示的节点指纹 | [展示内容、核对指纹并确认继续](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/packages/app-shell/src/features/workflow-run/script-confirmation-dialog.test.tsx#L34)、[文件缺失时禁用确认](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/packages/app-shell/src/features/workflow-run/script-confirmation-dialog.test.tsx#L158) | Covered |
| 外部导入（市场/文件）或来源缺失的含 `script` 工作流，在正式运行与运行内局部调试重算入口均须有效确认 | [`engine_dispatch_gate_blocks_all_non_local_origins_without_invoking_executor`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_engine_tests.rs#L213)、[`precheck_blocks_non_local_script_workflow_and_allows_missing_workspace_file_hint`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_engine_tests.rs#L1432)、[`dispatch_gate_blocks_retry_loop_and_composite_paths_when_origin_is_non_local`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_engine_tests.rs#L1530)、[`run_level_origin_refusal_records_script_origin_blocked_detail_and_settles_scopes`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_engine_tests.rs#L1649)、[`debug_commit_enforces_script_confirmation_under_run_gate_and_replays_after_invalidation`](https://github.com/ora-space/desktop/blob/4be71a72fc17102dae7b56043b3555f4461a8d62/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L323)、[`debug_confirm_checks_effective_configuration_under_run_gate`](https://github.com/ora-space/desktop/blob/4be71a72fc17102dae7b56043b3555f4461a8d62/crates/backend/src/workflow/run/debug_tests.rs#L908)（覆盖预检、运行内局部调试持锁确认与幂等重放、引擎派发统一门禁；[#1895](https://github.com/ora-space/circus/issues/1895) 已取消 Desktop 定时工作流扩展，当前 [ScheduledTask 契约](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/contracts/src/scheduled_task.rs#L92) 仅以 Prompt 为目标） | Covered |
| 运行取消栅栏生效期间，同键同凭据重放仍返回已受理的调试操作，新请求被拒绝且不新增调试操作 | [`debug_commit_replays_accepted_operation_during_cancel_teardown_while_blocking_new_claims`](https://github.com/ora-space/desktop/blob/4be71a72fc17102dae7b56043b3555f4461a8d62/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L401) | Covered |
| 外部导入工作流经发布新快照或复制得到的副本仍继承外部来源并被门禁拦截 | `crates/backend/src/workflow/run/script_engine_tests.rs::workflow_origin_is_written_on_create_import_and_inherited_by_copy_and_publish`、`origin_combine_migration_backfill_and_package_marketplace_imports_fail_closed` | Covered |
| 外部导入工作流不含 `script` 节点或具备可信本地来源的本地新建工作流正常通过门禁 | [`external_imported_workflows_without_script_nodes_pass_gate_without_confirmation`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L951)；[`engine_end_to_end_executes_script_node_and_persists_variables_to_db`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_engine_tests.rs#L106) | Covered |

### 决策依据

[脚本运行节点决策 D4、D6][decision] 及不变量 3。

## File-Imported Workflows With Script Nodes Remain Blocked After Desktop Restart

### 风险

若文件导入流程仅将 `source_file` 用作临时版本派生参数而未由宿主持久保存导入来源，Desktop 重启后将无法区分文件导入与本地新建工作流，导致外部脚本绕过确认门禁直接执行。

### 前置状态与触发

用户通过本地文件导入一份包含 `script` 节点的工作流，随后重启 Desktop 进程，再通过正式运行或运行内局部调试入口尝试执行该工作流。

### 必须成立

- 文件导入时由宿主持久写入外部导入来源记录，不随进程重启丢失。
- Desktop 重启后，该文件导入工作流（及其发布快照或复制副本）仍须满足同一确认门禁；历史记录缺少来源字段时按受门禁约束处理。

### 禁止结果

Desktop 重启后因来源记录丢失或查不到来源，将文件导入的脚本工作流当作本地新建直接放行。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| Desktop 重启后仍能从宿主持久记录读到该工作流的可信文件导入来源 | `crates/backend/src/workflow/run/script_engine_tests.rs::workflow_origin_is_written_on_create_import_and_inherited_by_copy_and_publish`、`origin_combine_migration_backfill_and_package_marketplace_imports_fail_closed`（持久化到 SQLite 并重新打开验证） | Covered |
| 文件导入含 `script` 节点的工作流在 Desktop 重启后仍需满足确认门禁 | [`workflow_origin_is_written_on_create_import_and_inherited_by_copy_and_publish`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_engine_tests.rs#L280)、[`engine_dispatch_gate_blocks_all_non_local_origins_without_invoking_executor`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_engine_tests.rs#L213) | Covered |
| 来源记录缺失的含 `script` 节点工作流在重启后仍按受门禁约束处理。未取得有效确认时拒绝派发，已有有效确认时可执行 | [`origin_combine_migration_backfill_and_package_marketplace_imports_fail_closed`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_engine_tests.rs#L1295)、[`engine_dispatch_gate_blocks_all_non_local_origins_without_invoking_executor`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_engine_tests.rs#L213)；[`unknown_origin_script_is_rejected_at_dispatch_time`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1255)、[未知来源确认后重启可继续执行](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L145) | Covered |

### 决策依据

[脚本运行节点决策 D4 第 1 条][decision] 及不变量 3。

## Script Confirmation Is Bound To Exact Script Content And Execution Config

### 风险

若确认仅按工作流标识记录“已确认”，用户在确认过原脚本后，若工作流修改了内联脚本、替换或改写了 `workspaceFile` 目标脚本、或调整了 `runtime` / `args` / `workingDir` 等执行配置，旧确认会静默放行未经用户审查的新脚本或新配置。

### 前置状态与触发

外部导入工作流曾对旧版脚本内容与执行配置取得确认；随后脚本内容（`inline` 正文或 `workspaceFile` 目标文件内容/路径）或执行配置发生变更，再次触发运行。

### 必须成立

- 确认记录必须绑定实际要执行的脚本内容和执行配置（含 `env`）。删除工作流时清理其确认记录。
- 非 `local`（含 `unknown`）节点声明自定义 `env` 时，预览、确认、启动与派发均拒绝，并指明节点、全部键名及修正方式。声明为空的节点可在确认后执行。
- 每次外部文件脚本派发都以确认校验通过的快照字节写出私有副本；JavaScript `.js` 私有副本沿用原入口的显式模块模式，清单读取受普通文件、大小与尝试取消和超时约束。
- foreach 成员实际派发时若入口字节与确认不匹配，即使区域策略为 `continue`，成员仍按 `ScriptOriginBlocked` 失败，整次运行结束为 `Failed`。
- 脚本内容或执行配置任一发生变化时，旧确认失效并必须重新向用户展示变更后的脚本与配置并取得确认；未重新确认前必须拒绝执行。

### 禁止结果

沿用旧确认直接放行变更后的脚本内容或执行配置，或让非本地节点使用自定义 `env`。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 确认记录绑定实际待执行的脚本内容与执行配置；内容或配置未变化时按已确认处理 | [`external_and_unknown_script_workflows_confirm_persist_across_restart_and_execute`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L145)、[`workspace_file_confirmation_binds_file_bytes_and_invalidates_on_disk_edit`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L632) | Covered |
| 校验通过的文件快照私有副本保持校验字节，即使原工作区入口在校验后被改写 | [快照后写盘改写再执行](https://github.com/ora-space/desktop/blob/281884bc32757fc7ce055f727a860bbd9ecb545f/crates/backend/src/workflow/run/script/tests.rs#L1179) | Covered |
| JavaScript 私有副本的显式 CommonJS 或 ESM 模式由原入口包作用域决定，独立于临时父包 | [两种模式真实执行](https://github.com/ora-space/desktop/blob/281884bc32757fc7ce055f727a860bbd9ecb545f/crates/backend/src/workflow/run/script/tests.rs#L1179)、[临时父包冲突](https://github.com/ora-space/desktop/blob/281884bc32757fc7ce055f727a860bbd9ecb545f/crates/backend/src/workflow/run/script/tests.rs#L1226) | Covered |
| 候选包清单只读取普通文件，超过上限拒绝，无写端 FIFO 不阻塞，尝试取消或超时不能被清单读取阻塞 | [大小上限](https://github.com/ora-space/desktop/blob/281884bc32757fc7ce055f727a860bbd9ecb545f/crates/utils/src/fs/regular_file.rs#L39)、[FIFO 拒绝](https://github.com/ora-space/desktop/blob/281884bc32757fc7ce055f727a860bbd9ecb545f/crates/utils/src/fs/regular_file.rs#L49)；[清单读取等待期间的真实脚本 attempt](https://github.com/HappyAuratus/desktop/blob/c9fb440f0a20e5a3e2daca62d6d86a6ec061ddbb/crates/backend/src/workflow/run/script/tests.rs#L1299) 确定性占用阻塞线程，验证取消与超时及时返回且脚本未启动。 | Covered |
| 已确认的 foreach 成员入口在上游改写后派发被拒，成员记录 ScriptOriginBlocked，整次运行 Failed，改写字节未执行 | [真实派发拒绝](https://github.com/ora-space/desktop/blob/281884bc32757fc7ce055f727a860bbd9ecb545f/crates/backend/src/workflow/run/script_confirmation_tests.rs#L2041) | Covered |
| 确认指纹包含 `env`，其他配置相同时仅修改自定义环境变量也会改变指纹 | [仅改自定义环境变量会改变指纹](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1003) | Covered |
| 删除工作流后，其已保存的脚本确认记录一并清理；父工作流已软删的归档运行拒绝新的脚本确认写入与执行（返回 `workflow_run_workflow_deleted`，详见 [workflow-delete-read-only-run-archive.md](workflow-delete-read-only-run-archive.md)） | [删除工作流时级联清理、归档拒绝确认与执行](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1745)：真实成功运行归档后，确认记录被清理，仓储拒绝迟到写入，公开预览、确认、启动、重启、续跑及调试均返回已删除错误且归档详情不变。 | Covered |
| 脚本内容或执行配置发生变化后，旧确认失效且未重新确认前拒绝执行 | [`confirmation_invalidates_on_any_code_or_config_mutation_and_does_not_leak_to_copies`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L256)、[`workspace_file_confirmation_binds_file_bytes_and_invalidates_on_disk_edit`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L632) | Covered |
| 无法完整预览的外部文件脚本无法确认与执行 | [`workspace_file_confirmation_binds_file_bytes_and_invalidates_on_disk_edit`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L632)、[`non_utf8_workspace_file_is_rejected_at_preview_confirm_start_and_dispatch`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1361) | Covered |
| 非 `local`（含 `unknown`）节点声明任意自定义 `env` 时，预览、确认、启动和派发均返回 `script_invalid_config`；错误指明节点和全部键名 | [`non_local_custom_env_is_rejected_at_preview_confirm_start_and_dispatch`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1030) | Covered |
| 非 `local` 节点的 `env` 为空时，完成确认后可正常执行 | [`external_and_unknown_script_workflows_confirm_persist_across_restart_and_execute`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L145) | Covered |

### 决策依据

[脚本运行节点决策][decision] D4 第 1、4 条及不变量 3。

## Local Process Backend Enforces Environment Allowlist, Process Tree Cleanup, Cancellation Handle, And Temp Cleanup

### 风险

脚本子进程若继承宿主敏感环境变量、结束后留下常驻后台进程、停止时未能回收整个进程树或泄漏临时文件，会造成凭据泄露、资源耗尽与工作区并发污染。

### 前置状态与触发

`LocalProcessBackend` 启动真实子进程执行脚本（正常成功结束、失败、超时、运行取消、Loop Exit 或上游触发的调试停稳）。

### 必须成立

- 子进程以最小白名单基础环境启动，不继承未在白名单内的宿主环境变量；仅本地工作流节点显式声明的 `env` 注入子进程。非本地 Python 以隔离 UTF-8 模式启动。
- 每次脚本尝试派发时向引擎注册独立取消句柄，供运行取消、Loop Exit 与调试停稳触发停止并等待进程树退出。
- 每次尝试结束（无论成功、失败、超时还是取消）都必须杀掉整个进程组（Unix）或 Job（Windows），并在本次尝试期限内等待 `stdout`/`stderr` 管道关闭，不允许留下常驻后台进程（Unix 上后代调用 `setsid` 逃出进程组记为已知限制）。
- 确认所有后代进程退出前不得派发自动重试或调试重算，无法确认时必须保持停稳栅栏关闭。
- `stdout`/`stderr` 超出上限时截断并标记；临时目录与输入/输出文件在每次尝试结束后清理。
- 启动前 Preflight 拦截缺失解释器与非法静态路径格式，对本地工作流中尚未存在的 `workspaceFile` 仅返回非阻断提示而不拦截工作流启动；最终的文件存在性与路径边界校验在节点派发前执行，缺失或越界时按 `ScriptFileNotFound` 失败。

### 禁止结果

透传宿主敏感变量、在尝试成功或失败结束时遗留常驻后台子进程、在后代进程尚未确认退出前派发重试或调试重算、临时文件滞留磁盘，或因本地工作流的上游尚未生成 `workspaceFile` 而阻断整次工作流启动。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 每次尝试注册独立取消句柄，运行取消、Loop Exit 与调试停稳均通过该停止路径强杀整个进程组/Job 并等待进程树退出；无法确认退出时保持停稳栅栏关闭 | `crates/backend/src/workflow/run/script/tests.rs::cancellation_stops_running_script_tree_and_is_not_auto_retried`、`script_attempt_registry_surfaces_unconfirmed_stop_outcome`、`map_wait_exit_error_returns_non_retryable_tree_termination_unconfirmed`；`crates/process/src/tokio_process.rs::lifecycle_surfaces_tree_drain_timeout_through_wait`；`crates/backend/src/workflow/run/script_engine_tests.rs::real_executor_run_cancel_stops_script_tree_does_not_report_failure_and_fences_restart`、`real_executor_loop_exit_cancels_sibling_script_attempt_promptly`、`real_executor_loop_exit_fails_when_sibling_script_stop_is_unconfirmed`、`real_executor_debug_commit_stops_running_script_and_keeps_fence_on_unconfirmed_stop`、`real_executor_cancel_fence_blocks_restart_resume_and_debug_during_stopping_and_stop_failed`、`debug_commit_checks_cancel_fence_inside_run_gate` | Covered |
| 脚本无论成功、失败、超时还是取消结束，尝试结束时均杀掉整个进程组/Job 并在尝试期限内等管道关闭（不留下常驻后台进程）；临时目录被清理 | `crates/backend/src/workflow/run/script/tests.rs::exiting_script_kills_background_descendants_and_does_not_hang_on_open_pipes`、`script_timeout_kills_process_and_reports_timeout_kind`、`windows_script_spawning_child_immediately_is_cleaned_up_by_job_object`、`temp_script_dir_is_cleaned_up_on_drop_and_restricted_on_unix`、`explicit_env_is_injected_runtime_io_vars_are_protected_and_temp_dir_is_cleaned`、`stdout_exceeding_capture_limit_is_truncated` | Covered |
| 子进程只接收最小白名单环境及运行时注入变量，本地节点的自定义 `env` 仍然生效 | [`build_spec_filters_unlisted_host_env_and_protects_runtime_io_env_vars`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script/tests.rs#L326)、[`explicit_env_is_injected_runtime_io_vars_are_protected_and_temp_dir_is_cleaned`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script/tests.rs#L401)；[`local_script_receives_custom_environment`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1138) | Covered |
| 非本地 Python 的内联与文件脚本以 `-I -X utf8` 启动，本地 Python 仍可使用用户 site-packages | [`python_adapter_isolates_only_non_local_launches_with_flags_before_script_path`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script/tests.rs#L895)；[`python_workflow_origin_controls_user_site_isolation_end_to_end`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1452) | Covered |
| 启动前 Preflight 拦截缺失解释器，但对本地工作流中上游尚未生成的 `workspaceFile` 仅提示不阻断；下游节点派发前执行最终存在性与边界校验，缺失时按 `ScriptFileNotFound` 失败 | [`precheck_blocks_non_local_script_workflow_and_allows_missing_workspace_file_hint`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script_engine_tests.rs#L1432)；[`working_dir_and_workspace_file_reject_escape_and_symlinks_outside_workspace`](https://github.com/ora-space/desktop/blob/8086805aaf8f2497f5726d0a53bbefa555cba134/crates/backend/src/workflow/run/script/tests.rs#L115) | Covered |

### 决策依据

[脚本运行节点决策 D4、D6][decision] 及不变量 5、6。

## Script Retries Exclude Configuration Errors And Restart Interruptions Never Auto-Rerun

### 风险

对配置/定义错误盲目重试会浪费时间且无法自愈；Desktop 重启后自动重跑中断中的脚本会导致非幂等副作用被重复执行；同时不应将用户已显式开启重试且前一次尝试已结束、已进入等待的重试误判为运行中断而丢弃。

### 前置状态与触发

脚本节点失败（可重试错误 vs 配置类错误），脚本运行中发生 Desktop 进程重启，或脚本失败后已进入等待重试状态时发生 Desktop 进程重启。

### 必须成立

- `scriptConfig.retry` 默认关闭；启用后仅对 `ScriptNonZeroExit`、`ScriptTimeout`、`ScriptRuntimeError` 按退避自动重试。
- `ScriptInterpreterNotFound`、`ScriptFileNotFound`、`ScriptOutputSchemaMismatch`、`ScriptInvalidConfig` 绝不触发自动重试。
- Desktop 启动清理遇到调试栅栏之外中断中的 `script` 运行行时，按既有语义记为 `interrupted_by_restart` 且绝不自动重跑。
- 若前一次脚本尝试已经结束并失败，且因用户主动开启重试已进入等待重试状态，Desktop 重启后该已排好的重试仍照常执行。

### 禁止结果

自动重试配置/Schema 错误、重启恢复自动重新派发运行中被中断的脚本尝试，或将重启前已排好的显式重试误丢弃。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 机械失败分类准确区分可自动重试与不可自动重试错误，`retry` 默认关闭 | `crates/application/src/workflow_run/engine/script_tests.rs::script_failure_kinds_classify_retryability_and_restart_is_never_retried`；`crates/backend/src/workflow/run/script_engine_tests.rs::real_executor_unconfirmed_stop_fails_with_script_stop_unconfirmed_and_never_auto_retries` | Covered |
| 调试栅栏之外重启中断的 `script` 节点记为 `interrupted_by_restart` 且不会自动重新派发 | `crates/backend/src/workflow/run/script_engine_tests.rs::restart_sweep_fails_in_flight_script_without_retry_but_resumes_scheduled_script_retry` | Covered |
| 显式开启 `retry` 且失败后已进入等待的重试，在 Desktop 重启后照常执行 | `crates/backend/src/workflow/run/script_engine_tests.rs::restart_sweep_fails_in_flight_script_without_retry_but_resumes_scheduled_script_retry`、`restart_sweep_preserves_scheduled_script_retry_inside_while_loop` | Covered |

### 决策依据

[脚本运行节点决策 D5][decision] 及不变量 7。

## Script Attempts Inside A Debug Fence Follow Debug Coordinator Recovery Without Auto-Rerun

### 风险

若 Desktop 在用户已确认上游触发的局部调试、旧脚本尝试仍处于 `stopping` 栅栏内时发生重启，普通启动清理错误结算该尝试或其所属轮/项会破坏运行内调试的栅栏所有权；而调试续办若在无法证明旧进程树退出时放行或自动重跑已认领的脚本尝试，会引发重复副作用；若错误将旧修订的认领记录计入新修订，又会错误阻塞新修订下的首次派发。

### 前置状态与触发

工作流运行处于未结束的运行内局部调试操作中：旧 `script` 尝试位于持久调试栅栏内（`stopping`），或新修订已生效但尚未认领/已认领 `script` 尝试，此时发生 Desktop 进程重启。

### 必须成立

- 普通启动清理必须跳过调试栅栏内的旧脚本尝试，不得将其所在轮/项结算为失败或写入当前账本；该尝试由调试协调器按[运行内局部调试 D5.5][debug]接管核验。
- 重启后若无法证明旧脚本及其后代进程已终止，调试协调器必须将操作记为 `stop_failed` 并保持栅栏关闭（零新修订、零新派发）。
- 无论旧尝试是否确认终止，被中断的旧脚本尝试绝不自动重跑；新修订下已认领又被重启中断的脚本尝试走普通启动清理记为 `interrupted_by_restart`，调试协调器不得再认领或自动重跑同一位置。
- 对已生效且 run 仍可调度的操作，已确认范围内在新修订下尚未认领的位置按 D5.5 规则续派（仍须满足外部导入门禁）；旧修订的认领记录不阻止新修订下的首次派发。

### 禁止结果

普通启动清理结算栅栏内旧脚本尝试的轮/项、无法证明后代进程退出时释放栅栏、在重启恢复路径中自动重跑任何已认领过的脚本尝试，或因旧修订存在认领记录而阻塞新修订下的首次派发。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| `stopping` 栅栏内的旧脚本尝试遇重启时由调试协调器接管，普通启动清理不结算其轮/项；无法证明后代退出时转 `stop_failed` 并保持栅栏关闭 | `crates/backend/src/workflow/run/script_engine_tests.rs::real_executor_debug_commit_stops_running_script_and_keeps_fence_on_unconfirmed_stop`；[实际脚本认领后的独立后端重启](https://github.com/HappyAuratus/desktop/blob/c9fb440f0a20e5a3e2daca62d6d86a6ec061ddbb/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L1027) 验证持久 stopping 栅栏转 StopFailed、旧脚本行仍受保护、拒绝重启，真实脚本见证仅一次。 | Covered |
| 调试续办与重启恢复绝不自动重跑栅栏内旧脚本尝试或新修订下已认领并中断的脚本尝试 | `crates/backend/src/workflow/run/script_engine_tests.rs::restart_sweep_fails_in_flight_script_without_retry_but_resumes_scheduled_script_retry`；[实际脚本认领后的独立后端重启](https://github.com/HappyAuratus/desktop/blob/c9fb440f0a20e5a3e2daca62d6d86a6ec061ddbb/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L1027) 验证已认领新修订遇重启结算 interrupted_by_restart，旧 attempt 与新 attempt 均不重复派发。 | Covered |
| 旧修订停稳并提交新修订后、新修订下尚未认领前遇重启，若 run 仍可调度且满足外部导入门禁，新修订首次派发不受旧修订认领记录阻塞 | [applied_script_edit_at_boot_uses_effective_revision_gate](https://github.com/ora-space/desktop/blob/ec13c791fcd1d03cb32fba9c5ecb08e5050bb046/crates/backend/src/workflow/run/operations/debug_script_scope_tests.rs#L726)：先完成旧修订真实脚本尝试，并持久化已生效、待派发的新修订；启动独立 Backend 进程，保留确认时执行新脚本并得到新输出，移除确认时运行失败且无新输出。 | Covered |

### 决策依据

[脚本运行节点决策 D4、D5][decision] 及不变量 5、7；[运行内局部调试 D5.5][debug]。

## 四种解释器真实执行验收

Windows Desktop/Tauri 实际界面验收见 [运行记录](https://github.com/ora-space/circus/issues/2332#issuecomment-7934183194)。四种运行时各进行 Mock，外部导入图包含八个脚本位置（各语言 inline 和 workspaceFile），先取消确认，再确认执行；修改失败脚本文件后从失败处续跑要求新字节的确认；最终从头重新运行，十个节点全部成功，结果中的八个值逐项匹配。Windows 11 使用 Python 3.13.14、Node.js 24.15.0、Git Bash 5.3.9、PowerShell 7.6.9。另在仅有 Windows PowerShell 5.1 的 PATH 下完成 UTF-8 BOM 与真实工作流测试，在 WSL Ubuntu 26.04 上复验 Python 3.14.4、Node.js 24.22.0、Bash 5.3.9 和脚本恢复场景。[平台复验记录](https://github.com/ora-space/circus/issues/2332#issuecomment-7934790815)。

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 四种运行时分别执行 inline 和 workspaceFile，Mock、真实输入输出、外部确认和下游输出 | [Python、JavaScript、Bash、PowerShell 真实工作流](https://github.com/HappyAuratus/desktop/blob/9de83bcd19db5f47d341d2ebe3b1d89f6dcef83d/crates/backend/src/workflow/run/script_confirmation_tests/language_acceptance.rs#L161)；[桌面实际验收](https://github.com/ora-space/circus/issues/2332#issuecomment-7934183194) | Covered |
| 四种运行时实际失败、超时、取消，使用正式宿主 reaper 验证结果 | [四语言生命周期](https://github.com/HappyAuratus/desktop/blob/9de83bcd19db5f47d341d2ebe3b1d89f6dcef83d/crates/backend/src/workflow/run/script_confirmation_tests/language_acceptance.rs#L14)（显式宿主测试及默认测试均已执行，并纳入 [Linux/Windows PR CI](https://github.com/HappyAuratus/desktop/blob/c9fb440f0a20e5a3e2daca62d6d86a6ec061ddbb/.github/workflows/pr-tests.yml#L194)） | Covered |
| Windows Git Bash 解析排除 WSL 启动器；宿主 reaper 可同时登记不同 Job 层次的子进程并清理已退出 leader 的剩余后代 | [Windows Bash](https://github.com/HappyAuratus/desktop/blob/9de83bcd19db5f47d341d2ebe3b1d89f6dcef83d/crates/backend/src/workflow/run/script/tests.rs#L39)；[独立 Job 与剩余后代](https://github.com/HappyAuratus/desktop/blob/9de83bcd19db5f47d341d2ebe3b1d89f6dcef83d/apps/ora-reaper/tests/reaper.rs#L51) | Covered |

以上新增验收证据固定到 [Desktop PR #1080](https://github.com/ora-space/desktop/pull/1080) 的候选提交。[最终 Desktop PR CI](https://github.com/ora-space/desktop/actions/runs/50956483603)（提交 900ef80bd）所有检查均通过，包含 Linux 和 Windows 完整 Rust 测试及真实宿主四语言验收。产品 PR 合并后应核对并更新对应 upstream 提交链接。
[decision]: ../../../../decisions/desktop/core/workflow/20261208-script-execution-node.md
[root]: ../../../../decisions/desktop/core/workflow/0-node-runtime-orchestration.md
[debug]: ../../../../decisions/desktop/core/workflow/20261124-debug-from-selected-execution.md
