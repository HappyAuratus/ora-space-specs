---
status: proposed
---

# 工作流脚本节点编辑态单节点 Mock 试跑与输出 Schema 同步

Desktop 工作流编辑器为 `script` 节点新增无持久化的单节点 Mock 试跑（Dry-Run）与输出 Schema 一键同步能力：作者在 `ScriptNodeDetails` 面板中无需保存工作流或运行整条工作流，即可提供 JSON 形态的 Mock 输入、可选绑定一个目标工作区并直接试跑当前脚本配置，即时查看 `stdout`、`stderr`、`exitCode`、耗时、`ORA_OUTPUT_FILE` 原始 JSON 结果以及与声明 `outputs` 的逐字段 Schema 对照，并可将返回对象的可同步顶层字段一键同步为节点的 `scriptConfig.outputs`。后端在 `workflowRun` 命名空间与 `WorkflowRuns` 领域句柄上提供 `dryRunScript` 与 `cancelScriptDryRun` 两个 unary 操作，复用既有 `ScriptLanguageAdapter` 与 `LocalProcessBackend` 执行与安全护栏，严格不写入数据库、不触发自动重试、不创建 Agent 会话。

本决策处于 `proposed` 阶段，基于已落地的[脚本运行节点决策](20261208-script-execution-node.md)扩展编辑态体验，承接 [circus #1850](https://github.com/ora-space/circus/issues/1850)。影响面涵盖 `crates/application`、`crates/contracts`、`crates/backend`、`xtask`、`apps/desktop/src-tauri` 与 `packages/app-shell`（工作流编辑器）。既有工作流图格式、持久化表结构与正式运行语义保持完全兼容，本 ADR 不引入任何数据库迁移，也不承担多节点子图试跑、Agent/Tool 节点试跑、外部导入工作流首次运行交互式确认（由 [#1869](https://github.com/ora-space/circus/issues/1869) 承接）或运行内局部调试编辑 `scriptConfig`（由 [#1855](https://github.com/ora-space/circus/issues/1855) 承接）。

## 继承与修改

| 前序决策 | 处理 | 本决策边界 |
| --- | --- | --- |
| [脚本运行节点](20261208-script-execution-node.md) D1/D2/D3 | 继承 | 复用统一 `script` 节点配置、四类语义化 `runtime`、`ScriptLanguageAdapter`、`LocalProcessBackend` 以及严格分离的 `ORA_INPUTS_FILE` / `ORA_OUTPUT_FILE` 双通道输出契约，不做 `stdout` JSON 回退。 |
| [脚本运行节点](20261208-script-execution-node.md) D4（本机执行护栏） | 继承并补充编辑态工作区规则 | 环境变量白名单、工作区路径边界、超时范围（`1,000..=3,600,000` ms）、`stdout`/`stderr` 1 MiB 截断、`ORA_OUTPUT_FILE` 4 MiB 上限、进程树强杀与临时目录清理全部原样复用；新增编辑态未绑定工作区时的临时沙箱 `cwd` 规则（D2）。 |
| [脚本运行节点](20261208-script-execution-node.md) D4 第 1 条（外部导入确认门禁） | 保持边界不变 | 正式运行、运行内局部调试重算与定时任务的外部导入工作流 fail-closed 门禁不变。编辑态单节点试跑是在代码面板查看该节点完整配置后由用户显式点击触发的无持久化操作，不依赖整图运行门禁，且绝不自动执行（D2）。 |
| [脚本运行节点](20261208-script-execution-node.md) D5（重试与重启） | 继承 | 试跑仅执行单次尝试，忽略 `scriptConfig.retry`；无持久化记录，不参与重启恢复。 |

## 决策

### D1：在 `workflowRun` 命名空间提供无持久化的试跑与取消契约

新增两个属于 `workflowRun` 命名空间的 unary 契约操作，由 `WorkflowRuns` 领域句柄直接拥有（复用其已持有的 `AgentRuntimeManager` 与脚本执行基础设施，不在 `WorkflowApi` 或根 `Backend` 重复组合）：

1. **`dryRunWorkflowScript`（客户端 `workflowRun.dryRunScript`）**：
   - 请求 `DryRunWorkflowScriptRequest`：
     - `dryRunId: Option<String>`：前端可选生成的唯一试跑标识，用于关联取消请求；省略时由后端生成。
     - `workspaceId: Option<String>`：可选的目标工作区 ID。
     - `scriptConfig: String`：节点当前编辑态 `scriptConfig` 的 JSON 序列化文本（允许未保存草稿直接试跑）。
     - `mockInputs: String`：Mock 输入的 JSON 对象文本（`{ "<inputName>": <jsonValue> }`）。
   - 响应 `DryRunWorkflowScriptResponse`：
     - `status`：`"succeeded" | "schema_mismatch" | "failed" | "timed_out" | "cancelled"`。
     - `failureKind: Option<String>`、`failureMessage: Option<String>`：沿用既有 `NodeFailureKind` 语义（如 `script_non_zero_exit`、`script_timeout`、`script_interpreter_not_found`、`script_file_not_found`、`script_output_schema_mismatch`、`script_invalid_config`、`script_stop_unconfirmed`、`script_runtime_error`）。
     - `stdout`、`stderr`、`stdoutTruncated`、`stderrTruncated`、`exitCode: Option<i32>`、`durationMs`。
     - `rawOutput: Option<String>`：从 `ORA_OUTPUT_FILE` 解析出的原始合法 JSON 对象文本。**即使声明的 Schema 校验失败，只要脚本以 0 退出并写出了合法 JSON 对象，`rawOutput` 仍原样返回**，使前端可展示实际输出并支持一键同步 Schema。
     - `schemaValidation`：包含总体状态（`"not_declared" | "valid" | "invalid"`）、总体错误信息，以及逐字段对照列表 `fields`（声明字段的 `matched` / `missing` / `type_mismatch` 状态与额外返回字段的 `extra` 状态、推导类型与可同步标志）。
2. **`cancelWorkflowScriptDryRun`（客户端 `workflowRun.cancelScriptDryRun`）**：
   - 请求 `CancelWorkflowScriptDryRunRequest { dryRunId }`，响应 `CancelWorkflowScriptDryRunResponse { cancelled: bool }`。
   - 后端维护独立的 `ScriptDryRunRegistry`（与正式运行的 `ScriptAttemptRegistry` 隔离，避免影响正式运行的取消与调试栅栏），取消时触发对应 `CancellationToken` 并等待进程树退出确认。

**为什么挂在 `workflowRun` 而不是 `workflow`**：`WorkflowApi` 只负责工作流定义与快照的纯 CRUD，不持有 `AgentRuntimeManager` 或进程执行器；`WorkflowRuns` 已拥有脚本执行器、工作区 cwd 解析与取消基础设施。将其归属 `WorkflowRuns` 可保持单一组合路径与最小依赖面。

### D2：无持久化、工作区隔离与外部导入门禁边界

1. **严格无持久化**：试跑绝不写入 `workflow_runs`、`workflow_node_runs` 或任何调度表，不创建或绑定 Agent session，不触发自动重试，也不写入工作区 diff 快照。
2. **工作区边界规则**：
   - 传入 `workspaceId` 时，经 `AgentRuntimeManager::workspace_cwd` 解析工作区根目录，`workingDir` 与 `workspaceFile` 沿用 `20261208-script-execution-node.md` D4 的规范路径校验（禁止绝对路径、`..` 穿越与符号链接逃逸）。
   - 未传 `workspaceId` 时：
     - 若 `source` 为 `inline` 且 `workingDir` 为空，后端在本次试跑专属的临时目录内创建独立沙箱子目录作为 `cwd` 执行，试跑结束时随临时目录一并清理，不接触宿主其他目录；
     - 若 `source` 为 `workspaceFile` 或配置了非空 `workingDir`，必须指定 `workspaceId`，否则直接以 `script_invalid_config` 拒绝执行。
3. **本机进程护栏完全复用**：通过 `LocalProcessBackend` 启动子进程并纳入进程组 / Job Object，遵守相同的环境变量白名单、超时限制、1 MiB `stdout`/`stderr` 截断、4 MiB `ORA_OUTPUT_FILE` 上限，并在成功、失败、超时或取消结束时强杀整个进程树并清理临时目录。
4. **与外部导入门禁（#1869）的边界**：编辑态单节点试跑仅由用户在检查器面板查看该节点完整脚本与配置后主动点击「试跑」按钮触发，系统绝不自动执行。它不修改正式运行、运行内局部调试或定时任务的外部导入门禁，也不依赖 `#1869` 尚未交付的整图确认存储。

### D3：编辑态配置解析与 Mock 输入校验

- 在 `ora-application` 提供 `parse_script_config_for_dry_run`，与正式运行 `parse_script_config` 共用 `runtime`、`source`、`outputs`、`timeoutMs`、`workingDir`、`env` 校验逻辑，避免两套平行校验漂移。
- 唯一允许放宽的项是 `inputs` 的 `variableSelector` 绑定：编辑态作者常在尚未连线或未绑定上游变量前先编写并试跑脚本，因此试跑不要求 `scriptConfig.inputs` 中已配置有效的 `variableSelector`，运行时输入完全取自请求中的 `mockInputs` JSON 对象。
- `mockInputs` 必须解析为合法 JSON 对象（非数组、非标量、非语法错误），否则在启动子进程前直接返回 `status = "failed"`、`failureKind = "script_invalid_config"`。

### D4：Schema 对照与输出变量一键同步规则

后端在读取 `ORA_OUTPUT_FILE` 成功后，复用既有 `validate_against_schema` 作为 Schema 合法性的唯一事实来源，并生成逐字段对照结果供前端渲染与一键同步：

1. **字段状态分类**：
   - `matched`：已声明的输出字段存在于 `rawOutput` 中且满足声明类型（复用引擎 `workflow_value_matches_type`）。
   - `missing`：已声明的输出字段在 `rawOutput` 中缺失。
   - `type_mismatch`：已声明的输出字段存在，但值不满足声明类型（同时返回推导类型 `inferredType`）。
   - `extra`：`rawOutput` 中出现但尚未在 `scriptConfig.outputs` 中声明的顶层字段（附带 `inferredType` 与 `syncable`）。
2. **单一类型推导规则**（由后端计算并通过响应返回，前端不维护第二套推导逻辑）：

| JSON 值形态 | 推导 `WorkflowVariableValueType` |
| --- | --- |
| `string` | `string` |
| `boolean` | `boolean` |
| `number`（整数或浮点） | `number`（若已有声明为 `integer` 且当前值为整数，则保留匹配） |
| `object`（非数组） | `object` |
| `null` | `any` |
| 空数组 `[]` | `array[any]` |
| 全为 `string` 的非空数组 | `array[string]` |
| 全为 `number` 的非空数组 | `array[number]` |
| 全为 `object` 的非空数组 | `array[object]` |
| 其他混合或嵌套数组 | `array[any]` |

3. **保留名与合法标识符保护**：与 `parse_outputs` 共用同一份标识符校验与保留名表（`output`、`stdout`、`stderr`、`exitCode`、`structured_output`）。不符合合法标识符或命中保留名的 `extra` 字段标记为 `syncable = false` 并给出原因，一键同步时自动跳过并在面板提示，保证同步结果总能通过图解析校验。
4. **一键同步语义**：点击「同步返回字段到输出变量定义」后，仅更新内存中的节点编辑草稿（经 `onUpdate` 走既有编辑器草稿流，可手动微调或放弃）：按 `rawOutput` 中的可同步顶层字段集合对齐 `scriptConfig.outputs`——保留既有可同步字段的顺序并修正其不匹配类型，追加新增可同步字段，移除本次未返回的旧声明字段。

### D5：编辑器 `ScriptNodeDetails` 交互与生命周期

在 `ScriptNodeDetails` 面板中新增「Mock 试跑」区块：

- **Mock 输入编辑**：默认根据 `scriptConfig.inputs` 的参数名生成初始 JSON 对象模板（如 `{ "arg_1": "" }`），允许自由编辑 JSON 文本并提供「重置模板」操作；仅在当前节点草稿态内存中保持，不持久化到工作流图。
- **工作区选择**：提供可选工作区下拉框（默认「无工作区（临时沙箱）」；当 `source.kind = "workspaceFile"` 或填写了 `workingDir` 且未选工作区时提示需先选择工作区并禁用或拦截执行）。
- **执行与取消生命周期**：点击「试跑」发起 `workflowRun.dryRunScript`，进行中显示「停止」按钮以调用 `workflowRun.cancelScriptDryRun`；当用户切换选中节点或关闭/卸载检查器面板时，前端必须主动取消进行中的试跑并忽略过期的异步返回，避免跨节点污染结果展示。
- **结果对照与同步**：分块展示状态徽标、`exitCode`、`durationMs`、`stdout`、`stderr`（含截断提示）、`ORA_OUTPUT_FILE` 原始 JSON 与 Schema 逐字段对照表；当存在至少一个可同步字段时展示「同步返回字段到输出变量定义」按钮。

## 为什么不是这些替代方案

| 替代方案 | 优势 | 否决理由 |
| --- | --- | --- |
| 在前端用浏览器 JS/Pyodide 直接模拟执行脚本 | 无需新增后端契约 | 无法执行本机 Python 环境、Node.js、Bash/PowerShell 与工作区文件，与正式运行行为割裂，违背“验证真实脚本逻辑与输出契约”的目标。 |
| 复用正式 `createWorkflowRun` / `startWorkflowRun` 构造临时单节点工作流执行 | 无需新增试跑处理器 | 会污染 SQLite 运行历史、触发工作流运行事件与外部导入/保存前置依赖，无法做到“未保存草稿即刻无持久化试跑”。 |
| Schema 校验失败时沿用 `execute_script_once` 直接返回 `Err` 且丢弃 `raw_output` | 复用现成函数签名零改动 | 用户最需要“一键同步输出 Schema”的场景恰恰是脚本已返回新字段导致 Schema 不匹配之时；丢弃 `raw_output` 会让对照展示与一键同步失效。 |
| 在前端独立实现 JSON 类型推导与保留名过滤 | 响应 DTO 更薄 | 会与后端 `parse_outputs` / `workflow_value_matches_type` 形成两套平行规则，后续扩展类型或保留名时必然漂移，违背单一事实来源原则。 |
| 推导整数时一律输出 `integer` 而非 `number` | 类型更窄 | 一次样本恰好返回整数（如 `score: 1`）时，后续真实数据返回 `1.5` 会触发 `ScriptOutputSchemaMismatch`；默认推导 `number` 更符合编辑态快速建模预期，用户仍可手动收窄为 `integer`。 |

## 不变量

1. 单节点 Mock 试跑严格无持久化：不写入 `workflow_runs` / `workflow_node_runs`，不触发自动重试，不创建或绑定 Agent session。
2. 试跑执行路径必须复用 `ScriptLanguageAdapter` 与 `LocalProcessBackend`，遵守与正式运行完全一致的环境变量白名单、`timeoutMs` 范围、`stdout`/`stderr` 与 `ORA_OUTPUT_FILE` 体积上限、进程树强杀与临时文件清理护栏。
3. 未指定 `workspaceId` 时，仅允许 `inline` 且 `workingDir` 为空的脚本在试跑专属临时沙箱目录中执行；`workspaceFile` 或非空 `workingDir` 必须绑定有效 `workspaceId` 并通过工作区边界校验。
4. 试跑仍严格遵守 `ORA_OUTPUT_FILE` 单一结构化输出通道，绝不做 `stdout` JSON 回退；即使声明的 Schema 校验失败，只要 `ORA_OUTPUT_FILE` 包含合法 JSON 对象，响应仍必须返回 `rawOutput` 与逐字段对照结果。
5. 一键同步生成的 `scriptConfig.outputs` 绝不包含系统保留名或非法标识符，且同步后的声明与当次试跑的 `rawOutput` 必定通过 `validate_against_schema`。
6. 取消试跑或切换/卸载编辑面板必须触发后端取消并清理子进程树，过期试跑响应不得覆写其他节点的面板状态。

## 本决策未解决的问题

- **多节点子图试跑与非脚本节点（Agent/Tool/Condition）单节点试跑**：涉及上游变量传递与外部模型/工具副作用，超出 `#1850` 范围。
- **Mock 输入样例持久化到工作流定义或本地用户偏好**：首版仅在编辑会话内存中保留，避免污染可移植工作流文档格式。
- **交互式 stdin 输入与流式实时 stdout 推送**：首版采用 unary 试跑返回完整截断输出，满足短脚本快速验证。

## 落地顺序

1. **运行 1（ADR 评审）**：提交本 `proposed` ADR 供 owner 评审；评审通过后同步修改并转为 `approved`，补齐 `test-cases/desktop/core/workflow/` 对应核心测试用例。
2. **运行 2（Desktop 实现）**：
   - 在 `ora-application` 抽出编辑态脚本配置解析与 Schema 字段对照/类型推导；
   - 在 `ora-contracts`、`xtask`、`apps/desktop/src-tauri` 与 `ora-backend` 落地 `dryRunWorkflowScript` / `cancelWorkflowScriptDryRun` 与 `ScriptDryRunRegistry`，补齐后端单测与集成测试；
   - 在 `packages/app-shell` 的 `ScriptNodeDetails` 实现 Mock 试跑、工作区选择、停止取消、结果对照与一键同步输出 Schema，补齐 clean-stderr 前端组件测试。
3. **运行 3（ADR 落地）**：Desktop PR review 通过后将本 ADR 同步为 `implemented` 并登记核心用例证据。
