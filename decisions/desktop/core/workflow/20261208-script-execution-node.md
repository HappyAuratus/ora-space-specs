---
status: implemented
---

# 工作流脚本运行节点：统一 `script` 节点、本机受控进程执行与外部导入确认门禁

Desktop 端工作流已实现 `NodeType::Script`（wire kind `"script"`），参考 Dify Code 节点的统一节点体验，在单个节点内切换语义化语言运行时（首版支持 `python`、`javascript`、`bash`、`powershell`）并同时支持内联脚本（`inline`）与工作区脚本文件（`workspaceFile`）。引擎通过 `ScriptLanguageAdapter` 与 `ScriptExecutionBackend` 两层抽象解耦语言协议与执行载体；首版交付基于 `crates/process` 的 `LocalProcessBackend`，在当前工作区本机直接执行（不引入容器或 WASM 沙箱），允许脚本读写工作区文件，通过独立的 `ORA_OUTPUT_FILE` JSON 通道回传结构化输出并过引擎 Schema 校验；来自外部导入（市场或文件导入）或来源缺失且含 `script` 节点的工作流在首次运行前必须向用户展示完整脚本内容、文件路径及执行配置并取得显式确认。首版仅支持节点级自动重试（默认关闭）与默认失败传播，重启中断记为 `interrupted_by_restart` 且不自动重跑。

本决策由 owner 拍板批准（[决策 #1844](https://github.com/ora-space/circus/issues/1844)），经 `ora-space/desktop#922` 完成实现并已同步为 `implemented`，对应核心验证义务与代表性证据维护于[脚本运行节点核心用例](../../../../test-cases/desktop/core/workflow/script-node.md)。影响面涵盖 `crates/application`、`crates/contracts`、`crates/db`、`crates/domain`、`crates/process`、`crates/backend` 与 `packages/app-shell`（工作流编辑器与运行页）。既有 8 类节点与存量工作流图保持完全兼容；本决策不承诺 `failBranch` 失败分支（由 [#1849](https://github.com/ora-space/circus/issues/1849) 统一决策）、编辑态单节点试跑（由 [#1850](https://github.com/ora-space/circus/issues/1850) 承接）、运行内调试编辑 `scriptConfig`（由 [#1855](https://github.com/ora-space/circus/issues/1855) 承接）、Cloud 端执行器或容器/WASM 沙箱。

## 继承与修改

| 前序决策 | 处理 | 本决策边界 |
| --- | --- | --- |
| [节点运行时编排](0-node-runtime-orchestration.md) D1/D2/D5/D6 | 继承 | `script` 注册为 `AsyncNodeRuntime`，不跨越 per-run 调度锁执行 I/O；不创建或绑定 Agent ACP session（不变量 8）；变量写入经声明 owner 与类型校验；失败沿用既有默认失败传播，不引入特例分支路由。 |
| [foreach 迭代](20260915-iteration-composite-runtime.md) / [while-Loop](20261013-while-loop-with-durable-round-scopes.md) | 继承 | `script` 节点可作为复合区域成员执行，遵守区域变量隔离、轮次作用域、重启恢复与取消边界。 |
| [运行内局部调试](20261124-debug-from-selected-execution.md) D2/D5 | 继承 | 一期不将 `scriptConfig` 纳入运行内调试编辑白名单（移至 [#1855](https://github.com/ora-space/circus/issues/1855) 承接）；但保留脚本尝试的统一停止路径（按每次尝试注册取消句柄，停止后等待整个进程树含后代进程退出），供运行取消、Loop Exit 与调试停稳共用。上游触发的局部调试重算波及 `script` 节点时仍受外部导入门禁约束；停稳栅栏无法确认后代退出则保持关闭；栅栏内旧脚本尝试遇重启由调试协调器按 D5.5 接管，且绝不自动重跑已认领过的脚本尝试（旧修订认领记录不阻止新修订首次派发）。 |
| [Workflow 插件包格式](../../plugin/category/workflow/0-workflow-package-format.md) D1/D4 | 继承 | 工作流文档保持纯文本、平台无关；`script` 节点仅序列化语义化 `runtime` 与相对路径，不持久化本机解释器绝对路径。 |

## 决策

### D1：统一 `script` 节点类型、语义化运行时与双脚本来源

工作流图新增唯一节点类型 `NodeType::Script`（`workflow_node_runs.node_type = "script"`，React Flow `data.kind = "script"`），通过 `data.scriptConfig` 描述配置：

- **语义化 `runtime`**：首版支持 `python`、`javascript`（由本机 Node.js 执行）、`bash`、`powershell`。同一工作流图在不同操作系统间共享时使用统一语义名，由宿主适配器解析本机可执行文件。
- **脚本来源 `source`**（二选一）：
  - `inline`：节点内联脚本文本，非空且受最大长度限制（默认上限 256 KiB）。
  - `workspaceFile`：相对当前工作区根目录的文件路径（规范化后禁止绝对路径、禁止 `..` 逃逸、禁止符号链接指向工作区外），可选附带参数数组 `args`。
- **为什么统一节点而不拆分为 Code 与 Shell**：参考 Dify 的单一节点心智，用户按语言切换即可同时覆盖结构化数据变换（Python/JavaScript）与工作区命令编排（Bash/PowerShell），减少节点目录碎片化，并让前端编辑器、变量绑定、重试与运行视图共享同一份协议。

### D2：注册为 `AsyncNodeRuntime` 与三层解耦架构

`script` 节点必须注册为 `RegisteredNodeRuntime::Async`，与调度锁隔离，并通过两层可扩展抽象实现：

| 层次 | 职责 | 扩展方式 |
| --- | --- | --- |
| 节点协议层（`application/workflow_run/engine`） | 图解析、静态变量校验、`scriptConfig` 校验、重试调度、变量写入与运行状态提交 | 一次定型，不随新增语言或后端修改 |
| 语言适配器层（`ScriptLanguageAdapter`） | 解释器探测、输入序列化注入、函数型 wrapper 构造、输出读取与跨平台 UTF-8 编码配置 | 新增语言（如 TypeScript/Deno/Ruby）仅新增适配器注册 |
| 执行后端层（`ScriptExecutionBackend`） | 进程启动、`cwd` 绑定、环境变量构造、超时与取消时的进程树强杀、`stdout`/`stderr` 分流与截断 | 首版实现 `LocalProcessBackend`；未来可扩展容器/沙箱/远端后端 |

### D3：输入注入与严格分离的数据/日志双通道输出契约

为避免用户的 `print` / `console.log` / `echo` 调试日志破坏 JSON 结构化解析，**结构化输出通道与标准输出日志通道必须严格分离**：

1. **输入变量绑定**：`scriptConfig.inputs` 显式声明 `{ name, variableSelector }` 列表，复用 `VariableSelector` 与 `WorkflowVariablePool` 校验来源存在、作用域可见与类型合法。
   - **函数型运行时（`python`、`javascript`）**：宿主生成临时入口 wrapper，从宿主写入的只读输入文件 `ORA_INPUTS_FILE`（UTF-8 JSON）读取字典/对象，调用用户定义的 `main(inputs)`（JavaScript 支持同步或 `async function main(inputs)`）。
   - **命令型运行时（`bash`、`powershell`）**：宿主注入环境变量 `ORA_INPUTS_FILE`（JSON 文件路径），并将标量输入以 `ORA_INPUT_<UPPER_NAME>` 形式注入环境（超长或复杂对象通过 `ORA_INPUTS_FILE` 读取）。
2. **输出契约与强校验（只认 `ORA_OUTPUT_FILE`，不做 `stdout` 回退）**：
   - **系统内建只读输出**（所有 `script` 节点自动声明）：`{id}.stdout`（string）、`{id}.stderr`（string）、`{id}.exitCode`（number）。
   - **声明式业务输出（`scriptConfig.outputs`）**：用户声明输出变量名与类型（复用引擎支持的 `string`、`number`、`boolean`、`object`、`array` Schema 子集），禁止与系统保留名冲突。
   - **唯一结构化通道**：函数型 wrapper 自动把 `main(inputs)` 返回的对象序列化写入宿主预创建的临时结果文件 `ORA_OUTPUT_FILE`；声明了业务输出的命令型脚本必须主动将 UTF-8 JSON 对象写入 `$ORA_OUTPUT_FILE`，**未声明业务输出时允许不写（以退出码 0 结束即视为成功）**。**不做 `stdout` JSON 回退解析**——若节点声明了业务输出但未写入 `ORA_OUTPUT_FILE`，统一按 `ScriptOutputSchemaMismatch` 失败。
   - **强校验**：回传 JSON 统一经引擎 `structured_output` 校验器核对类型与必填字段；校验不通过时节点按 `ScriptOutputSchemaMismatch` 失败。

### D4：`LocalProcessBackend` 本机执行护栏与外部导入工作流确认门禁

首版在当前工作区本机直接执行（无容器/沙箱），必须满足以下不可绕过的运行时与安全护栏：

1. **外部导入工作流首次运行确认门禁与可信来源持久化（硬要求）**：
   - **可信来源持久化**：由宿主在导入入口写入并持久保存工作流的导入来源记录（市场插件导入与本地文件导入均记为外部导入），不得仅存于导入瞬间的临时字段或依赖可被编辑的工作流 JSON 属性。
   - **缺失不放行（fail-closed）**：运行门禁查不到来源记录时，**不得**当作本地新建，一律按受门禁约束处理。
   - **副本继承规则**：同一工作流**发布**（publish）的新快照继承原工作流的导入来源；**复制**（duplicate）外部导入工作流得到的副本继承其外部导入来源，防止通过复制绕过门禁；**再导出**（re-export）的文档不携带可信免检标记，重新导入到任意实例时统一由宿主写入文件导入来源并受门禁约束。
   - **覆盖运行入口**：门禁覆盖正式运行（手动启动、失败恢复与整次运行重启）以及运行内局部调试重算。定时任务尚无工作流目标，确认与校验由 [#1895](https://github.com/ora-space/circus/issues/1895) 承接。
   - **交互式确认**：外部导入或来源缺失的工作流包含 `script` 节点时，宿主展示全部脚本的完整正文及执行配置，文件脚本同时展示路径。文件必须可完整预览（有效 UTF-8，最多 64 KiB）；未确认、无法完整预览或确认存储不可用时拒绝运行。工作流删除时同步清理其确认记录。
   - **确认绑定脚本内容与执行配置**：确认绑定工作流、节点、完整输入绑定、脚本内容与执行配置（包括 `runtime`、`args`、`workingDir`、`env`、超时、重试和 `executionProfile`）。预览正文与指纹使用同一份字节。每次文件脚本派发时，宿主比对一次从实际执行工作区读取的文件快照，并把同一份字节作为私有临时副本交给解释器；`ORA_SCRIPT_PATH` 提供原文件路径。内容或配置有变化时必须重新确认。
   - **解释器与工具环境限制**：确认与派发都会拒绝非本地工作流声明的代码加载、用户配置目录与凭据钩子类环境变量（共享拒绝名单定义于 `ora-application`），包括解释器/进程加载变量（`BASH_ENV`、`ENV`、`SHELLOPTS`、`BASHOPTS`、`PS4`、`BASH_FUNC_*`、`NODE_*`、`PYTHON*`、`__PYVENV_LAUNCHER__`、`PSEXECUTIONPOLICYPREFERENCE`、`PSMODULEPATH`、`PERL5OPT`、`PERL5LIB`、`LD_*`、`DYLD_*`、`GCONV_PATH`、`GLIBC_TUNABLES`、`PATH`、`PATHEXT`、`COMSPEC`、`SYSTEMROOT`、`WINDIR`、`DOTNET_*`、`COMPLUS_*`、`CORECLR_*`、`COR_*`、`OPENSSL_CONF`、`OPENSSL_MODULES`、`OPENSSL_ENGINES`）、用户目录/配置变量（`HOME`、`USERPROFILE`、`APPDATA`、`LOCALAPPDATA`、`XDG_*`）、Git 与凭据钩子变量（`GIT_*`、`*_ASKPASS`）以及宿主保留的三个运行时变量（`ORA_SCRIPT_PATH`、`ORA_INPUTS_FILE`、`ORA_OUTPUT_FILE`）；非本地工作流的 Python 启动时附带 `-I -X utf8`（忽略 `PYTHON*` 环境变量、禁用用户 `site-packages` 与脚本目录搜索路径并启用 UTF-8 模式），本地工作流保持原样启动。确认覆盖入口脚本；它运行时主动加载的其他文件可独立变化。
   - **已知限制（其余工具级环境变量）**：除上述内置拒绝名单外，其余第三方 CLI 或工具特定的配置环境变量（如 `NPM_CONFIG_*`、`CURL_HOME`、`DOCKER_CONFIG` 等）不在首版拒绝名单内，记为已知限制。
   - **已知限制（文件脚本私有副本与相对导入）**：非本地工作流的 `workspaceFile` 在派发时执行写入临时目录的私有副本而非原路径文件；依赖脚本所在目录解析相对导入、相邻模块或模块类型（如 Node.js 按临时目录向上查找 `package.json` 判定 CommonJS/ESM）的脚本会因此失效，`ORA_SCRIPT_PATH` 仅向脚本提供原路径信息。
   - **已知限制（文件编码与大小上限）**：非本地工作流的 `workspaceFile` 必须为有效 UTF-8 且不超过 64 KiB 才能完整预览、确认与执行；超过 64 KiB 或非 UTF-8 编码的文件（包括 Windows PowerShell 默认保存的 UTF-16 脚本）无法确认与运行。
   - **已知限制（上游生成脚本）**：非本地工作流的上游节点生成的文件无法提前确认；上游改写文件后的字节与已确认内容不匹配时，派发拒绝执行。运行中的调度轮次不反复读取其他文件节点的脚本。
   - **已知限制（跨工作流粘贴）**：来源记录按工作流维度持久化，画布内跨工作流粘贴可以把导入工作流中的脚本节点带进 `local` 工作流；首版不追踪单节点级别的跨工作流粘贴来源，记为已知限制。
2. **工作目录边界**：进程 `cwd` 默认为当前工作流运行的 workspace 根目录；支持配置相对子目录 `workingDir`，parse 期校验静态路径格式，节点派发执行前校验规范路径位于 workspace 内（防 `..` 与符号链接越界）。脚本允许按本机权限读写工作区文件，文件变更沿用运行工作区既有 diff 语义。
3. **进程树管控、禁止常驻后台进程、取消句柄与超时回收**：所有脚本进程经 `crates/process`（`TokioProcessSpawner` / `ManagedProcess`）启动并纳入进程组（Unix process group）或 Job（Windows Job Object）。`timeoutMs` 默认 60,000 ms，可配置范围 `1,000..=3,600,000` ms。
   - **按每次尝试注册取消句柄**：每次脚本尝试派发时向引擎注册独立的取消句柄；运行取消、Loop Exit 与调试停稳均通过该停止路径触发强杀并等待整个进程树（含后代进程）退出。
   - **不允许留下常驻后台进程**：每次尝试结束（无论**成功、失败、超时还是取消**）都必须杀掉整个进程组或 Job，并在本次尝试的期限内等待 `stdout`/`stderr` 管道关闭，不允许脚本留下常驻后台进程。
   - **后代退出确认与停稳栅栏**：`crates/process` 与 `LocalProcessBackend` 持续保留进程树归属直到确认整个进程树（含所有后代进程）退出；无法确认退出时向上暴露为不可自动重试的 `ScriptStopUnconfirmed`。**在确认后代进程全部退出前不得派发自动重试或运行内局部调试重算，无法确认时必须保持停稳栅栏关闭**（调试操作按 `stop_failed` 保留栅栏，取消与重启/续跑/调试在 `stopping` 与 `stop_failed` 期间保持阻断，重试不得派发新尝试），防止残留后台子进程并发读写工作区。
   - **已知限制（本机进程树回收边界）**：
     - 在 Unix 平台上，后代进程主动调用 `setsid` 可以逃出当前进程组；
     - 在 Windows 上，进程先启动、后放进私有 Job，这段时间里派生的后代会逃出回收范围；
     - 在不回收孤儿进程的环境里，僵尸后代会让节点报 `ScriptStopUnconfirmed`。
4. **环境变量白名单**：基于 `ProcessEnvironment::Empty` 仅显式注入操作系统运行解释器所需的最小基础环境变量（如 `PATH`、`HOME`/`USERPROFILE`、`TEMP`/`TMP`、`LANG`/`LC_ALL`、`SYSTEMROOT`、`COMSPEC` 及编码强制变量 `PYTHONUTF8=1`），**不透传**宿主进程内部持有的云端 Token、API Key 等敏感环境变量。节点可通过 `scriptConfig.env` 显式追加自定义键值对。
5. **输出体积与临时文件清理**：`stdout` 与 `stderr` 各自截断上限默认 1 MiB（截断时明确标记），`ORA_OUTPUT_FILE` 解析上限默认 4 MiB；临时 wrapper 与输入/输出文件在每次尝试结束（无论成功、失败或取消）后清理。
6. **跨平台编码与路径规范**：本地工作流下 Python 强制设置 `PYTHONUTF8=1` / `PYTHONIOENCODING=utf-8`，非本地工作流改以 `-I -X utf8` 启动（在隔离 `PYTHON*` 环境变量与用户 `site-packages` 的同时启用 UTF-8 模式）；PowerShell 注入 UTF-8 控制台编码并以 `-NoProfile -NonInteractive -ExecutionPolicy Bypass` 启动；规范化路径向外部解释器传递前剥离 Windows `\\?\` 路径前缀。

### D5：失败分类、自动重试与重启不重跑语义

1. **机械失败分类**：在 `NodeFailureKind` 中为脚本节点新增明确分类，直接决定自动重试与可恢复性提示：

| `NodeFailureKind` | 含义 | 可自动重试 |
| --- | --- | --- |
| `ScriptNonZeroExit` | 进程以非零退出码结束 | 是 |
| `ScriptTimeout` | 超过 `timeoutMs` 被强杀进程树 | 是 |
| `ScriptRuntimeError` | 宿主启动子进程或 I/O 临时故障 | 是 |
| `ScriptInterpreterNotFound` | 本机未找到对应解释器 | 否 |
| `ScriptFileNotFound` | `workspaceFile` 或 `workingDir` 不存在或越界被拒 | 否 |
| `ScriptOutputSchemaMismatch` | 声明了业务输出但未写入 `ORA_OUTPUT_FILE`、输出非合法 JSON 或违反声明 Schema（未声明业务输出且以 0 退出时不写 `ORA_OUTPUT_FILE` 算成功） | 否 |
| `ScriptInvalidConfig` | 节点配置或输入注入非法 | 否 |
| `ScriptStopUnconfirmed` | 停止或收尾阶段无法确认脚本进程树（含后代）已退出 | 否 |
| `ScriptOriginBlocked` | 外部导入或来源缺失的脚本工作流被安全确认门禁拒绝执行 | 否 |

2. **自动重试与默认失败传播**：复用 `AsyncNodeRuntime::retry_policy()` 与 `retry_scheduler.rs`，`scriptConfig.retry` 沿用 `{ enabled, maxRetries (0..=5), initialDelaySeconds (1..=300) }` 语义，默认 `enabled = false`（与 Agent 默认开启区分，避免无意重复执行带副作用的本地脚本）。重试耗尽或遇到不可重试错误时，沿用引擎既有默认失败传播语义（外层失败使 run 失败；foreach `continue` 区域按区域策略吸收）。
3. **重启语义（中断不重跑、已排重试照常执行与调试栅栏归属）**：
   - **调试栅栏之外的普通运行中断**：脚本在执行过程中若 Desktop 进程重启，启动清理按既有语义将该节点尝试记为 `interrupted_by_restart`（并结算其所在运行/作用域），**绝不自动重跑**——因为脚本可能已产生外部或工作区副作用，自动重跑会引发不可预期的重复执行。用户需人工确认后再走恢复或重启入口。
   - **重启前已排好的重试照常执行**：若前一次脚本尝试已经完整结束并失败，且因用户主动开启了 `scriptConfig.retry` 已进入等待重试状态，随后发生 Desktop 重启，重启后该**已排好的重试仍照常执行**——因为前一次尝试已经结束且重试由用户显式开启，与“重启中断的运行中尝试绝不自动重跑”明确区分。
   - **调试栅栏内遇到重启**：与 [运行内局部调试](20261124-debug-from-selected-execution.md) D5.5 保持一致，Desktop 启动时先读取未结束的调试操作及其持久栅栏。普通启动清理**只处理栅栏之外的工作**，不得将栅栏内处于 `stopping` 的旧脚本尝试及其所属轮/项结算为失败或写入当前账本，而由**调试协调器**接管核验。若重启后无法证明旧脚本及其后代进程已终止，调试协调器将操作记为 `stop_failed` 并保持栅栏关闭（零新修订、零新派发）；即使旧尝试可证明已终止，**被中断的旧脚本尝试绝不自动重跑**。若已生效的新修订下有脚本尝试在重启前已认领又被中断，则走普通启动清理记为 `interrupted_by_restart`，调试协调器不得再认领或自动重跑同一位置。对已生效且 run 仍可调度的操作，已确认范围内在新修订下尚未认领的位置按 D5.5 规则续派，并仍须满足外部导入门禁。**旧修订的认领记录不阻止新修订下的首次派发。**

### D6：运行前 Preflight、派发前校验与脚本尝试停止路径

1. **运行前 Preflight 与节点派发前最终校验**：
   - 在工作流启动前检查阶段，静态扫描图中所有 `script` 节点（含 Loop 子图）：
     - 核对外部导入工作流确认门禁（D4 第 1 条），不满足时阻断启动；
     - 校验 `workspaceFile` 与 `workingDir` 的静态路径格式（绝对路径、`..` 穿越等非法格式阻断启动）；
     - 探测所需 `runtime` 解释器在本机是否可执行，缺失时阻断启动；
     - 本地工作流中当前尚未存在的 `workspaceFile` 仅作为非阻断提示，以允许上游节点生成文件。非本地工作流仍须符合 D4 第 1 条的确认规则。
   - `workspaceFile` 与 `workingDir` 最终的文件存在性及符号链接/工作区边界校验在对应 `script` 节点**派发前**执行；本地脚本文件不存在或越界时按 `ScriptFileNotFound` 失败。非本地文件脚本无法验证确认时按 `ScriptOriginBlocked` 失败。两者均不自动重试。
2. **脚本尝试停止路径保留在一期；运行内调试编辑 `scriptConfig` 移出一期**：
   - **一期保留停止路径**：每次脚本尝试派发时向引擎注册独立的取消句柄，停止后强杀整个进程组/Job 并等待进程树（含后代进程）退出确认；**取消运行、Loop Exit 与运行内局部调试的停稳栅栏**均依赖该停止路径。旧尝试仍在执行时，若无法确认进程树退出，调试停稳必须保持栅栏关闭（`stop_failed`），不得派发重算。
   - **编辑 `scriptConfig` 移出一期**：在运行页编辑 `scriptConfig` 后预览并局部重算不纳入本 ADR 一期承诺，另开 [#1855](https://github.com/ora-space/circus/issues/1855) 承接（当上游其他节点触发局部调试重算波及下游 `script` 节点时，仍受 D4 第 1 条外部导入门禁、本停止路径与 D5.5 重启接管边界约束）。

### D7：跨端契约预留与兼容性

- 节点 `data.scriptConfig` 仅使用语义化字段（`runtime`、`source`、`inputs`、`outputs`、`timeoutMs`、`workingDir`、`env`、`retry`），并预留可选 `executionProfile` 对象字段供后续沙箱策略或 Cloud 端执行器映射。
- 导入含 `script` 节点的工作流到尚不支持该节点的旧版运行时时，按既有 `NodeType` 校验规则明确拒绝，不静默跳过。

## 为什么不是这些替代方案

| 替代方案 | 优势 | 否决理由 |
| --- | --- | --- |
| 拆分为 `Code` 与 `Shell` 两类节点（n8n 风格） | 纯数据变换与命令行语义边界天然分离 | 增加节点类型、前端组件、图校验与文档维护面；通过统一 `script` 节点内区分函数型/命令型适配器即可清晰覆盖两类场景。 |
| 首版强制使用 Docker/Podman 容器隔离 | 强文件与网络隔离，接近云端多租户安全模型 | Desktop 用户（尤其 Windows/内网环境）安装和维护容器运行时门槛过高，且与“直接操作当前工作区文件与本机工具链提效”的核心诉求冲突。 |
| 首版内置 Pyodide/QuickJS/WASM 沙箱 | 无需宿主安装解释器，安全边界好 | 无法执行 Bash/PowerShell 与本机 CLI，无法使用原生 Python C 扩展与项目本地 venv，覆盖面不足。 |
| 未写 `ORA_OUTPUT_FILE` 时回退解析 `stdout` JSON | 少写一行重定向代码 | 任何一句调试日志或库警告都会静默改变解析结果，破坏数据/日志双通道分离原则。 |
| 仅为 `script` 节点单开 `failBranch` 失败分支 | 首版直接具备脚本容错分支 | 修改的是根 ADR D5 的失败传播与分支投影语义，单开特例会导致后续全节点泛化返工；改由 [#1849](https://github.com/ora-space/circus/issues/1849) 统一决策。 |
| 重启后自动重跑中断中的脚本节点 | 减少人工介入 | 本地脚本可能带有文件修改、外部请求等非幂等副作用，自动重跑会引发重复副作用；必须记为 `interrupted_by_restart` 由人工决定是否恢复。 |

## 不变量

1. `script` 节点始终作为 `AsyncNodeRuntime` 执行，不跨越 per-run 调度锁执行 I/O，不创建或绑定 Agent session。
2. `workspaceFile` 与 `workingDir` 规范化后必须位于当前运行的工作区目录内，禁止路径穿越或符号链接逃逸。
3. 宿主必须持久保存可信的工作流导入来源（覆盖市场导入与文件导入；发布与复制继承外部来源，再导出不带免检标记）；查不到来源记录时不得当作本地新建。来自外部导入或来源缺失且包含 `script` 节点的工作流，在正式运行、运行内局部调试重算与定时任务触发前，必须向用户展示脚本正文、文件路径及执行配置并取得显式确认。确认绑定实际要执行的脚本内容和执行配置；内容或配置发生变化时，旧确认绝不能放行变更后的新脚本或新配置，必须重新确认（定时任务尚无工作流目标，由 [#1895](https://github.com/ora-space/circus/issues/1895) 承接）。
4. 结构化输出只认 `ORA_OUTPUT_FILE`，绝不做 `stdout` JSON 回退；声明了业务输出但未写入 `ORA_OUTPUT_FILE` 或违反 Schema 时必须按 `ScriptOutputSchemaMismatch` 失败；未声明业务输出的节点以退出码 0 结束且不写 `ORA_OUTPUT_FILE` 时算成功。
5. 每次脚本尝试派发时必须注册独立取消句柄（支撑运行取消、Loop Exit 与调试停稳）；每次尝试结束（无论成功、失败、超时或取消）都必须杀掉整个进程组/Job、在尝试期限内等管道关闭、确认进程树退出并清理临时 wrapper 与 I/O 文件，不允许留下常驻后台进程（Unix `setsid` 逃逸、Windows 进程启动至加入私有 Job 窗口期内派生后代逃逸，以及不回收孤儿进程环境中僵尸后代触发 `ScriptStopUnconfirmed` 为已知限制）。在确认后代进程退出前不得派发重试或调试重算，无法确认时保持停稳栅栏关闭。
6. 默认不向脚本子进程透传宿主敏感环境变量；仅传递最小白名单基础环境与节点显式声明的 `env`。非本地工作流的声明受 D4 第 1 条的解释器环境限制。
7. 配置/定义类与安全门禁/停稳未确认类失败（解释器缺失、文件不存在、Schema 不匹配、配置非法、`ScriptStopUnconfirmed`、`ScriptOriginBlocked`）绝不触发自动重试；Desktop 重启中断的运行中脚本尝试绝不自动重跑（栅栏外由普通启动清理记为 `interrupted_by_restart`，调试栅栏内由调试协调器按 `20261124-debug-from-selected-execution.md` D5.5 接管核验，无法证明后代退出时保持 `stop_failed` 栅栏关闭，且旧修订的认领记录不阻止新修订下的首次派发）；但失败后已进入等待的显式重试在 Desktop 重启后照常执行。
8. 持久化到工作流定义的 `scriptConfig` 不包含本机解释器绝对路径，保持跨平台与 workflow 包可移植性。

## 本决策未解决的问题

- **预检缺少解释器的带参数专用错误码**：首版预检已阻断缺少解释器的启动，但前端仍以通用启动失败文案展示；改为携带节点与解释器参数的专用错误码由 [#1866](https://github.com/ora-space/circus/issues/1866) 承接。
- **工作流定时触发的确认**：配置时取得显式确认、触发时校验，由 [#1895](https://github.com/ora-space/circus/issues/1895) 承接。
- **调试提交的确认时序**：先读取幂等回执，再在运行锁内核对新提交的确认，由 [#1896](https://github.com/ora-space/circus/issues/1896) 承接。
- **回滚续跑的确认对象**：按回滚计划审阅并确认将恢复的脚本，由 [#1897](https://github.com/ora-space/circus/issues/1897) 承接。
- **节点级统一失败路由（`failBranch`）**：由 [#1849](https://github.com/ora-space/circus/issues/1849) 面向全工作流节点统一决策。
- **编辑态单节点 Mock 试跑（Dry-Run）与输出 Schema 同步**：由 [#1850](https://github.com/ora-space/circus/issues/1850) 独立承接。
- **运行内局部调试编辑 `scriptConfig`**：移出本 ADR 一期范围，由 [#1855](https://github.com/ora-space/circus/issues/1855) 独立承接。
- **容器/沙箱 `ScriptExecutionBackend` 实现与 Cloud 端脚本执行器**：超出首版 Desktop 本机执行范围，由后续沙箱/Cloud ADR 承接。
- **包依赖自动安装（如 `uv` / `pip` / `npm` 运行时拉包）**：涉及离线内网与缓存治理，首版复用本机/项目已有环境，不在节点内隐式联网装包。
