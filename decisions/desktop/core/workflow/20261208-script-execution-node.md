---
status: proposed
---

# 工作流脚本运行节点：统一 `script` 节点、本机受控进程执行与失败分支契约

Desktop 端工作流新增 `NodeType::Script`（wire kind `"script"`），参考 Dify Code 节点的统一节点体验，在单个节点内切换语义化语言运行时（首版支持 `python`、`javascript`、`bash`、`powershell`）并同时支持内联脚本（`inline`）与工作区脚本文件（`workspaceFile`）。引擎通过 `ScriptLanguageAdapter` 与 `ScriptExecutionBackend` 两层抽象解耦语言协议与执行载体；首版交付基于 `crates/process` 的 `LocalProcessBackend`，在当前工作区本机直接执行（不引入容器或 WASM 沙箱），允许脚本读写工作区文件、通过独立 JSON 通道回传结构化输出并过引擎 Schema 校验，同时支持节点级自动重试与 `failBranch` 失败分支。

本决策当前为 `proposed`（提案评审阶段），尚不构成已实现的系统承诺；核心测试用例将在评审通过转为 `approved` 后补充至 `test-cases/desktop/core/workflow/script-node.md`。影响面涵盖 `crates/application`、`crates/backend`、`crates/contracts`、`crates/domain` 与 `packages/app-shell`（工作流编辑器与运行页）。既有 8 类节点与存量工作流图保持完全兼容；本决策不承诺 Cloud 端执行器实现、容器/微虚拟机沙箱或向所有节点泛化 `failBranch`。

## 继承与修改

| 前序决策 | 处理 | 本决策边界 |
| --- | --- | --- |
| [节点运行时编排](0-node-runtime-orchestration.md) D1/D2/D6 | 继承 | `script` 注册为 `AsyncNodeRuntime`，不跨越 per-run 调度锁执行 I/O；不创建或绑定 Agent ACP session（遵循不变量 8）；变量写入经声明 owner 与类型校验。 |
| [节点运行时编排](0-node-runtime-orchestration.md) D5 | 扩展 | 在保留原有失败传播语义的前提下，仅对 `script` 节点新增 `errorStrategy = "failBranch"`：重试耗尽后按已处理失败激活 `fail` 分支并跳过默认成功分支，不使 run 失败。 |
| [foreach 迭代](20260915-iteration-composite-runtime.md) / [while-Loop](20261013-while-loop-with-durable-round-scopes.md) | 继承 | `script` 节点可作为复合区域成员执行，遵守区域变量隔离、轮次作用域、重启恢复与取消边界。 |
| [运行内局部调试](20261124-debug-from-selected-execution.md) D2/D5 | 扩展 | `script` 节点纳入运行内调试白名单（允许修改脚本内容/参数/超时与重试配置后预览并局部重算），停稳栅栏须证明旧脚本进程树已终止。 |
| [Workflow 插件包格式](../../plugin/category/workflow/0-workflow-package-format.md) D1/D4 | 继承 | 工作流文档保持纯文本、平台无关；`script` 节点仅序列化语义化 `runtime` 与相对路径，不持久化本机解释器绝对路径。 |

## 决策

### D1：统一 `script` 节点类型、语义化运行时与双脚本来源

工作流图新增唯一节点类型 `NodeType::Script`（`workflow_node_runs.node_type = "script"`，React Flow `data.kind = "script"`），通过 `data.scriptConfig` 描述配置：

- **语义化 `runtime`**：首版支持 `python`、`javascript`（由本机 Node.js 执行）、`bash`、`powershell`。同一工作流图在不同操作系统间共享时使用统一语义名，由宿主适配器解析本机可执行文件。
- **脚本来源 `source`**（二选一）：
  - `inline`：节点内联脚本文本，非空且受最大长度限制（默认上限 256 KiB）。
  - `workspaceFile`：相对当前工作区根目录的文件路径（规范化后禁止绝对路径、禁止 `..` 逃逸、禁止符号链接指向工作区外），可选附带参数数组 `args`。
- **为什么统一节点而不拆分为 Code 与 Shell**：参考 Dify 的单一节点心智，用户按语言切换即可同时覆盖结构化数据变换（Python/JavaScript）与工作区命令编排（Bash/PowerShell），减少节点目录碎片化，并让前端编辑器、变量绑定、试跑、重试与失败分支共享同一份协议。

### D2：注册为 `AsyncNodeRuntime` 与三层解耦架构

`script` 节点必须注册为 `RegisteredNodeRuntime::Async`，与调度锁隔离，并通过两层可扩展抽象实现：

| 层次 | 职责 | 扩展方式 |
| --- | --- | --- |
| 节点协议层（`application/workflow_run/engine`） | 图解析、静态变量校验、`scriptConfig` 校验、重试调度、分支投影、变量写入与运行状态提交 | 一次定型，不随新增语言或后端修改 |
| 语言适配器层（`ScriptLanguageAdapter`） | 解释器探测与版本检测、输入序列化注入、函数型 wrapper 构造、输出读取与跨平台 UTF-8 编码配置 | 新增语言（如 TypeScript/Deno/Ruby）仅新增适配器注册 |
| 执行后端层（`ScriptExecutionBackend`） | 进程启动、`cwd` 绑定、环境变量构造、超时与取消时的进程树强杀、`stdout`/`stderr` 分流与截断 | 首版实现 `LocalProcessBackend`；未来可扩展容器/沙箱/远端后端 |

### D3：输入注入与数据/日志双通道输出契约

为避免用户的 `print` / `console.log` / `echo` 调试日志破坏 JSON 结构化解析，**结构化输出通道与标准输出日志通道必须分离**：

1. **输入变量绑定**：`scriptConfig.inputs` 显式声明 `{ name, selector }` 列表，复用 `VariableSelector` 与 `WorkflowVariablePool` 在 parse 期校验来源存在、作用域可见与类型合法。
   - **函数型运行时（`python`、`javascript`）**：宿主生成临时入口 wrapper，从宿主写入的只读输入文件 `ORA_INPUTS_FILE`（UTF-8 JSON）读取字典/对象，调用用户定义的 `main(inputs)`（JavaScript 支持同步或 `async function main(inputs)`）。
   - **命令型运行时（`bash`、`powershell`）**：宿主注入环境变量 `ORA_INPUTS_FILE`（JSON 文件路径），并将标量输入以 `ORA_INPUT_<UPPER_NAME>` 形式注入环境（超长或复杂对象引导通过 `ORA_INPUTS_FILE` 读取）。
2. **输出契约与校验**：
   - **系统内建只读输出**（所有 `script` 节点自动声明）：`{id}.stdout`（string）、`{id}.stderr`（string）、`{id}.exitCode`（number）。当启用 `failBranch` 时额外声明 `{id}.errorType`（string）与 `{id}.errorMessage`（string）。
   - **声明式业务输出（`scriptConfig.outputs`）**：参考 Dify，用户声明输出变量名与类型（复用引擎支持的 `string`、`number`、`boolean`、`object`、`array` Schema 子集）。
   - **回传方式**：函数型 wrapper 自动把 `main(inputs)` 返回的对象序列化写入宿主预创建的临时结果文件 `ORA_OUTPUT_FILE`；命令型脚本可通过写入 `$ORA_OUTPUT_FILE`（UTF-8 JSON 对象）回传结构化结果；若命令型脚本未写 `ORA_OUTPUT_FILE` 但声明了业务输出，且 `stdout` 整体为合法 JSON 对象，引擎允许回退解析 `stdout` 一次（仅限纯 JSON，不做模糊文本提取）。
   - **强校验**：回传 JSON 统一经引擎 `structured_output` 校验器核对类型、必填字段与嵌套深度/长度上限；校验不通过时节点按 `ScriptOutputSchemaMismatch` 失败。

最小语义示例（Python 内联脚本）：

```python
def main(inputs: dict) -> dict:
    items = inputs.get("items", [])
    print(f"processing {len(items)} items")  # 仅进入 stdout 日志，不污染输出
    return {"count": len(items), "summary": ",".join(str(x) for x in items)}
```

### D4：`LocalProcessBackend` 本机执行的安全与资源护栏

首版在当前工作区本机直接执行（无容器/沙箱），必须满足以下不可绕过的运行时护栏：

1. **工作目录边界**：进程 `cwd` 默认为当前工作流运行的 workspace 根目录；支持配置相对子目录 `workingDir`，parse 期与执行前均校验规范路径位于 workspace 内（防 `..` 与符号链接越界）。脚本允许按本机权限读写工作区文件，文件变更沿用运行工作区既有语义。
2. **进程树管控与超时回收**：所有脚本进程经 `crates/process`（`TokioProcessSpawner` / `ManagedProcess`）启动并纳入进程树归属。`timeoutMs` 默认 60,000 ms，可配置范围 `1,000..=3,600,000` ms；超时、运行取消或调试停稳时必须强杀整个进程树并等待退出确认，防止后台子进程残留。
3. **环境变量白名单**：默认仅继承操作系统运行解释器所需的最小基础环境变量（如 `PATH`、`HOME`/`USERPROFILE`、`TEMP`/`TMP`、`LANG`/`LC_ALL`、`SYSTEMROOT`、`COMSPEC` 及编码强制变量 `PYTHONUTF8=1`），**不透传**宿主进程内部持有的云端 Token、API Key 等敏感环境变量。节点可通过 `scriptConfig.env` 显式追加自定义键值对。
4. **输出体积与临时文件清理**：`stdout` 与 `stderr` 各自截断上限默认 1 MiB（截断时明确标记），`ORA_OUTPUT_FILE` 解析上限默认 4 MiB；临时 wrapper 与输入/输出文件在每次尝试结束（无论成功、失败或取消）后清理。
5. **跨平台编码**：Windows 下 Python 强制 `PYTHONUTF8=1`、PowerShell 注入 `[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)` 并以 `-NoProfile -NonInteractive -ExecutionPolicy Bypass` 启动，避免 GBK 乱码与用户 Profile 污染。

### D5：失败分类、自动重试与失败分支（`failBranch`）

1. **机械失败分类**：在 `NodeFailureKind` 中为脚本节点新增明确分类，直接决定自动重试与可恢复性提示：

| `NodeFailureKind` | 含义 | 可自动重试 |
| --- | --- | --- |
| `ScriptNonZeroExit` | 进程以非零退出码结束 | 是 |
| `ScriptTimeout` | 超过 `timeoutMs` 被强杀进程树 | 是 |
| `ScriptRuntimeError` | 宿主启动子进程或 I/O 临时故障 | 是 |
| `ScriptInterpreterNotFound` | 本机未找到对应解释器 | 否 |
| `ScriptFileNotFound` | `workspaceFile` 不存在或越界被拒 | 否 |
| `ScriptOutputSchemaMismatch` | 输出非合法 JSON 或违反声明 Schema | 否 |
| `ScriptInvalidConfig` | 节点配置或输入注入非法 | 否 |

2. **自动重试**：复用 `AsyncNodeRuntime::retry_policy()` 与 `retry_scheduler.rs`，`scriptConfig.retry` 沿用 `{ enabled, maxRetries (0..=5), initialDelaySeconds (1..=300) }` 语义，默认 `enabled = false`（与 Agent 默认开启区分，避免无意重复执行带副作用的本地脚本）。
3. **失败策略（`scriptConfig.errorStrategy`）**：
   - `fail`（默认）：重试耗尽后节点记为 `Failed` 并按既有规则向上传播。
   - `failBranch`：图结构允许 `script` 节点存在 `sourceHandle = "fail"` 的出边（默认成功出边为无 handle 或 `"default"`）。当节点重试耗尽且失败原因属于脚本执行失败（非 `Cancelled` / `InterruptedByRestart`）时：
     - 节点在事务内记录已处理失败状态、写入 `{id}.errorType`、`{id}.errorMessage`（及已捕获的 `stdout`/`stderr`/`exitCode`），并将该节点分支决定记录为 `"fail"`；
     - `branch_projection.rs` 激活 `fail` 出边、将默认成功出边标记为 skipped，不触发 run 失败；
     - 下游可通过 `Aggregator` 汇合成功分支与失败分支。
   - 节点执行成功时记录分支决定为 `"default"`，将 `fail` 出边标记为 skipped。

### D6：运行前 Preflight、编辑态单节点试跑与运行内调试

1. **运行前 Preflight**：复用工作流启动前检查机制，静态扫描图中所有 `script` 节点用到的 `runtime` 与 `workspaceFile`，在启动前探测本机解释器可用性与脚本文件存在性；缺失时明确列出缺失节点与解释器名称，避免跑到中途才失败。
2. **编辑态单节点试跑（Dry-Run）**：backend 暴露无持久化的单节点试跑接口（接受 `scriptConfig`、Mock 输入字典与工作区上下文），复用同一套 `ScriptLanguageAdapter` 与 `LocalProcessBackend` 执行，返回 `stdout`、`stderr`、`exitCode`、`durationMs`、`rawOutput`、`validatedOutputs` 与校验错误，前端据此展示对照结果并支持一键将返回结构同步为输出 Schema。
3. **运行内局部调试**：接入 [运行内局部调试](20261124-debug-from-selected-execution.md)，允许在运行页修改 `scriptConfig` 的脚本内容、输入映射、超时与重试参数后预览影响并局部重算；旧尝试仍在执行时，停稳阶段通过进程树强杀确认终止。

### D7：跨端契约预留与兼容性

- 节点 `data.scriptConfig` 仅使用语义化字段（`runtime`、`source`、`inputs`、`outputs`、`timeoutMs`、`workingDir`、`env`、`retry`、`errorStrategy`），并预留可选 `executionProfile` 对象字段供后续沙箱策略或 Cloud 端执行器映射。
- 导入含 `script` 节点的工作流到尚不支持该节点的旧版运行时时，按既有 `NodeType` 校验规则明确拒绝，不静默跳过。

## 为什么不是这些替代方案

| 替代方案 | 优势 | 否决理由 |
| --- | --- | --- |
| 拆分为 `Code` 与 `Shell` 两类节点（n8n 风格） | 纯数据变换与命令行语义边界天然分离 | 增加节点类型、前端组件、图校验与文档维护面；通过统一 `script` 节点内区分函数型/命令型适配器即可清晰覆盖两类场景。 |
| 首版强制使用 Docker/Podman 容器隔离 | 强文件与网络隔离，接近云端多租户安全模型 | Desktop 用户（尤其 Windows/内网环境）安装和维护容器运行时门槛过高，且与“直接操作当前工作区文件与本机工具链提效”的核心诉求冲突。 |
| 首版内置 Pyodide/QuickJS/WASM 沙箱 | 无需宿主安装解释器，安全边界好 | 无法执行 Bash/PowerShell 与本机 CLI，无法使用原生 Python C 扩展与项目本地 venv，覆盖面远不足以支撑研发提效。 |
| 直接从 `stdout` 解析 JSON 返回值 | 省去临时结果文件管理 | 用户任何 `print`/`echo` 调试语句或第三方库警告都会破坏 JSON 解析，导致极高脆弱性；数据/日志双通道是更稳健的契约。 |
| `script` 节点失败分支延期、等待全节点统一泛化 | 减少本次 `branch_projection` 改动 | 用户在脚本容错编排（对标 Dify）中有明确刚需；复用现有 `condition_decisions` 选路模型可在受控范围内干净落地，且不妨碍未来泛化。 |

## 不变量

1. `script` 节点始终作为 `AsyncNodeRuntime` 执行，不跨越 per-run 调度锁执行 I/O，不创建或绑定 Agent session。
2. `workspaceFile` 与 `workingDir` 规范化后必须位于当前运行的工作区目录内，禁止路径穿越或符号链接逃逸。
3. 结构化输出通道（`ORA_OUTPUT_FILE`）与日志通道（`stdout`/`stderr`）分离；所有声明式业务输出写入变量池前必须通过类型与 Schema 校验。
4. 每次脚本尝试超时、取消或调试停稳时，必须终止其整个进程树并清理临时 wrapper 与 I/O 文件。
5. 默认不向脚本子进程透传宿主敏感环境变量；仅传递最小基础环境与节点显式声明的 `env`。
6. 配置/定义类失败（解释器缺失、文件不存在、Schema 不匹配）绝不触发自动重试；`Cancelled` 与 `InterruptedByRestart` 绝不触发 `failBranch`。
7. 持久化到工作流定义的 `scriptConfig` 不包含本机解释器绝对路径，保持跨平台与 workflow 包可移植性。

## 本决策未解决的问题

- **外部导入工作流的首次执行信任确认弹窗**：涉及市场/外部导入工作流的统一安全策略，留待插件安全与工作流导入信任策略 ADR 统一定义。
- **容器/沙箱 `ScriptExecutionBackend` 实现与 Cloud 端脚本执行器**：超出首版 Desktop 本机执行范围，由后续沙箱/Cloud ADR 承接。
- **向 Agent/其他节点泛化 `failBranch`**：本决策仅固定 `script` 节点的失败分支契约，其他节点的失败路由留待后续泛化 ADR。
- **包依赖自动安装（如 `uv` / `pip` / `npm` 运行时拉包）**：涉及离线内网与缓存治理，首版复用本机/项目已有环境，不在节点内隐式联网装包。

## 落地顺序

1. **阶段 1（本 ADR 评审与核心用例补齐）**：评审并定稿本 ADR 至 `approved`，按最终结论在 `test-cases/desktop/core/workflow/script-node.md` 建立核心验证义务清单。
2. **阶段 2（后端引擎与进程执行层）**：在 `ora-space/desktop` 新增 `NodeType::Script`、图解析与静态校验、`ScriptLanguageAdapter`（Python/JS/Bash/PowerShell）、`LocalProcessBackend`（基于 `crates/process`）、重试与 `failBranch` 分支投影、Preflight 及单节点试跑 API，并补齐单元测试、引擎集成测试与跨平台真进程测试。
3. **阶段 3（前端编辑器与运行页）**：在 `packages/app-shell` 接入 `script` 节点目录、配置抽屉（语言切换、代码编辑器/文件选择器、输入映射、输出 Schema、超时/重试/失败分支配置）、单节点 Mock 试跑与 Schema 同步、运行态日志（`stdout`/`stderr`/`exitCode`）查看与运行内局部调试表单。
4. **阶段 4（ADR 落地同步）**：实现合并后按最终行为同步本 ADR 正文并标记为 `implemented`，在 `script-node.md` 中登记完整测试证据。
