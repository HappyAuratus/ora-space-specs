# 脚本运行节点的解析、本机执行、安全门禁与恢复边界

本文件维护[工作流脚本运行节点决策][decision]的核心验证义务。当前处于 `approved` 阶段，待实现 PR 合并后在落地运行中登记固定提交与代表性直接证据。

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
| 合法 `inline`/`workspaceFile` 配置解析通过并声明完整变量池目录 | 待实现 PR 合并后登记 | Missing |
| 拒绝绝对路径、`..` 路径穿越、符号链接越界、保留输出名与非法超时/重试范围 | 待实现 PR 合并后登记 | Missing |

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
| `node_runtime` 模块静态禁 I/O 约束在注册 `ScriptNodeRuntime` 后依然通过 | 待实现 PR 合并后登记 | Missing |
| 脚本节点完成与失败均经 `WorkflowRunCallback` 串行重入且 `session_id` 保持为空 | 待实现 PR 合并后登记 | Missing |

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
- 跨平台（含 Windows 中文 UTF-8）下输入/输出与日志不出现编码损坏。

### 禁止结果

从 `stdout` 回退解析 JSON 作为业务输出，或跳过 Schema 校验写入变量池。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| `stdout` 含调试日志时，`ORA_OUTPUT_FILE` 结构化输出仍正常解析并写入变量池 | 待实现 PR 合并后登记 | Missing |
| 声明业务输出但仅打印 JSON 到 `stdout`、未写 `ORA_OUTPUT_FILE` 时按 `ScriptOutputSchemaMismatch` 失败 | 待实现 PR 合并后登记 | Missing |
| 返回值违反声明类型/必填项时按 `ScriptOutputSchemaMismatch` 失败；Windows 中文 UTF-8 正常往返 | 待实现 PR 合并后登记 | Missing |

### 决策依据

[脚本运行节点决策 D3][decision] 及不变量 4。

## External Imported Workflows With Script Nodes Are Blocked Until Confirmed

### 风险

从市场插件或外部文件导入的工作流可能包含恶意或非预期本地脚本，若未经用户查看脚本内容/路径并显式确认就直接在本机执行，会造成任意本地代码执行风险。

### 前置状态与触发

用户启动或重启一份来源为外部导入（非本地新建）且包含至少一个 `script` 节点的工作流运行。

### 必须成立

- 外部导入工作流含 `script` 节点时，首次运行前必须向用户展示脚本内容或路径并取得显式确认。
- 在确认机制交付前，启动前 Preflight 必须直接拒绝运行此类工作流并给出明确拒绝原因；本地新建工作流不受该拒绝门禁阻断。

### 禁止结果

在缺少用户确认或确认机制尚未实现时，直接放行外部导入工作流中的脚本执行。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 外部导入（市场/文件）工作流含 `script` 节点在确认机制交付前启动被 Preflight 明确拒绝 | 待实现 PR 合并后登记 | Missing |
| 外部导入工作流不含 `script` 节点或本地新建工作流含 `script` 节点正常通过来源门禁 | 待实现 PR 合并后登记 | Missing |

### 决策依据

[脚本运行节点决策 D4、D6][decision] 及不变量 3。

## Local Process Backend Enforces Environment Allowlist, Timeout Tree Kill, And Temp Cleanup

### 风险

脚本子进程若继承宿主敏感环境变量、超时后留下后台子进程或泄漏临时文件，会造成凭据泄露、资源耗尽与工作区污染。

### 前置状态与触发

`LocalProcessBackend` 启动真实子进程执行脚本（正常结束、超时或取消）。

### 必须成立

- 子进程以最小白名单基础环境启动，不继承未在白名单内的宿主环境变量；节点显式声明的 `env` 正确注入。
- 超时或取消时经 `crates/process` 强杀整个进程树并按 `ScriptTimeout` / 取消结算。
- `stdout`/`stderr` 超出上限时截断并标记；临时目录与输入/输出文件在每次尝试结束后清理。
- 启动前 Preflight 探测缺失解释器或缺失 `workspaceFile` 并提前拦截。

### 禁止结果

透传宿主敏感变量、超时后进程树残留，或临时文件滞留磁盘。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 超时脚本被强杀进程树并返回 `ScriptTimeout`；临时目录被清理 | 待实现 PR 合并后登记 | Missing |
| 仅最小白名单与显式 `config.env` 进入子进程环境 | 待实现 PR 合并后登记 | Missing |
| 启动前 Preflight 拦截缺失解释器或缺失 `workspaceFile` | 待实现 PR 合并后登记 | Missing |

### 决策依据

[脚本运行节点决策 D4、D6][decision] 及不变量 5、6。

## Script Retries Exclude Configuration Errors And Restart Interruptions Never Auto-Rerun

### 风险

对配置/定义错误盲目重试会浪费时间且无法自愈；Desktop 重启后自动重跑中断中的脚本会导致非幂等副作用被重复执行。

### 前置状态与触发

脚本节点失败（可重试错误 vs 配置类错误），或脚本运行中发生 Desktop 进程重启。

### 必须成立

- `scriptConfig.retry` 默认关闭；启用后仅对 `ScriptNonZeroExit`、`ScriptTimeout`、`ScriptRuntimeError` 按退避自动重试。
- `ScriptInterpreterNotFound`、`ScriptFileNotFound`、`ScriptOutputSchemaMismatch`、`ScriptInvalidConfig` 绝不触发自动重试。
- Desktop 启动清理遇到中断中的 `script` 运行行时，按既有语义记为 `interrupted_by_restart` 且绝不自动重跑。

### 禁止结果

自动重试配置/Schema 错误，或重启恢复自动重新派发中断的脚本节点。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 机械失败分类准确区分可自动重试与不可自动重试错误，`retry` 默认关闭 | 待实现 PR 合并后登记 | Missing |
| 重启中断的 `script` 节点记为 `interrupted_by_restart` 且不会自动重新派发 | 待实现 PR 合并后登记 | Missing |

### 决策依据

[脚本运行节点决策 D5][decision] 及不变量 7。

[decision]: ../../../../decisions/desktop/core/workflow/20261208-script-execution-node.md
[root]: ../../../../decisions/desktop/core/workflow/0-node-runtime-orchestration.md
