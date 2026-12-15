---
status: implemented
---

# 诊断导出反馈：透出可恢复失败原因、区分成功提示并提供路径定位与耗时中提示

本地诊断导出在失败时改为经请求生命周期记录宿主日志，并向前端返回结构化错误码，使常见可恢复失败（保存到 Ora 受保护目录、目标路径正被其他写入占用、已有导出正在进行、目标目录不可用或权限/磁盘空间不足、会话不可导出）直接给出可操作的本地化提示，其余失败附带 `requestId` 便于对照宿主日志排查；导出成功时区分「日志包」与「会话诊断包」文案、展示保存路径，并在宿主支持文件定位时提供「在文件夹中显示」快捷入口；导出耗时超过短阈值时展示进行中提示，缓解大包导出时用户误判为卡死的问题。这是对 [本地诊断导出根决策](0-local-diagnostic-export.md) D1、D4 和「风险」一节的补充与修改，其余导出内容、白名单、流式写入、原子发布与告知边界不变。

本文为 `implemented`：对应实现与测试已随 `ora-space/desktop#947` 完成。相对 `approved` 决策有一处实现期偏离，已记录在 D1：集成共享目标路径写入锁（`export_write_locks`）并在 D1 错误码表新增 `diagnostic_export_destination_busy`。

- **涉及**：`ora-contracts` 的公共错误码、`apps/desktop/src-tauri` 的诊断导出命令（请求生命周期与错误分类）、`apps/desktop/web` 的平台适配器，以及 `packages/app-shell` 的导出 hook、toast 反馈与文案。
- **不涉及**：导出包内文件白名单、ZIP64 流式写入与原子发布机制、D3 的告知内容与脱敏策略、插件日志单个下载（`download_plugin_log`）、导出中途取消与实时进度协议，以及全局文件选择框锁的生命周期（由独立 bug 修复，不改变本决策边界）。
- **不承担的迁移**：无持久数据格式变更，`manifest.json` 保持 `format: 1` 不变。

## 继承与修改

继承 [本地诊断导出根决策](0-local-diagnostic-export.md) 的全部导出范围、白名单、可信根与链接拒绝、不脱敏先告知、临时文件原子发布、单次并发槽、流式无上限写入与 `manifest.json` 约定。本决策只修改以下四项：

| 前序约定 | 处理 |
|---|---|
| D1「完成后提示成功或失败」与共用单一成功文案 | 修改：成功提示区分「日志包」与「会话诊断包」，展示保存路径，并在宿主支持文件管理器定位时提供「在文件夹中显示」操作 |
| D4 与「风险」中「导出失败只告诉用户失败，原因不写进日志也不展示给用户」 | 修改：导出命令接入请求生命周期记录宿主日志，并通过公共错误契约向前端透出可恢复失败原因；其余失败附带 `requestId` |
| D1/D4「导出期间按钮不可用」且无过程提示 | 修改：保留按钮禁用与单次并发槽；导出耗时超过短阈值时额外展示进行中提示，完成后替换为结果提示。中途取消与实时进度仍留给后续决策 |
| D2 白名单与可信根、D3 告知与脱敏、D4 失败关闭与原子发布、D5 流式无上限、D6 路径归属 | 继承，不变 |

## 决策

### D1：导出命令接入请求生命周期，并按可恢复原因返回结构化契约错误

`export_logs` 与 `export_session_diagnostics` 改为通过请求生命周期（`RequestLifecycle`）执行，并返回 `ContractError`（`CommandError`）：

- 每次进入宿主导出命令的请求分配唯一 `requestId`，无论成功或失败都经 `RequestLifecycle` 提交完成事件（实际落盘受宿主运行时日志级别和日志写入结果约束）；失败时日志保留完整错误链以便与前端提示中的 `requestId` 对应，但**不得在宿主日志中记录用户保存位置的绝对路径**（遵循 `docs/core/logging.md`，例如避免把 `tempfile` 的 `PathError` 所带路径写入日志）或其他敏感内容。
- 面向前端的错误分类只暴露受控的稳定错误码（不把 Rust 原始英文错误文本直接展示给用户，也不要求前端对错误字符串做模式匹配）：

| 错误码 | 触发条件 | 用户可见提示方向 |
|---|---|---|
| `diagnostic_export_destination_protected` | 目标路径或其父目录（经规范化解析）落在 Ora 受保护目录（app 数据目录、`~/.ora/plugins`、`~/.ora/cache`）内，包括开始前校验与发布前复检 | 说明不能保存到 Ora 内部目录，请换一个保存位置重试 |
| `diagnostic_export_destination_busy` | 共享 `export_write_locks` 已被同进程内另一项写入（诊断导出、插件日志下载或工作流导出）占用同一目标路径 | 说明目标文件正在被其他写入占用，请等待完成或更换保存位置 |
| `diagnostic_export_in_progress` | 单次导出并发槽已被占用 | 说明已有诊断导出正在进行，请等待完成 |
| `diagnostic_export_destination_unavailable` | 目标路径缺少文件名，或父目录不存在 / 非目录 / 目标已变为目录等因非权限原因无法解析（包括开始前校验与发布前复检） | 说明保存位置不可用，请检查目标文件夹后重试 |
| `diagnostic_export_permission_denied` | 父目录因权限不足（`PermissionDenied`）无法解析（包括开始前校验与发布前复检），或创建临时文件、写入、发布目标文件时遇到权限不足（排除受保护目录拒绝）或只读文件系统（`ReadOnlyFilesystem` / `EROFS` / `ERROR_WRITE_PROTECT`） | 说明没有该目录的写入权限，请更换保存位置或检查权限 |
| `diagnostic_export_storage_full` | 写入临时文件或发布时磁盘空间不足（`StorageFull` / `ENOSPC` / `ERROR_DISK_FULL`）或配额超限（`QuotaExceeded` / `EDQUOT`） | 说明磁盘空间不足，请清理空间或换到其他磁盘 |
| `diagnostic_export_session_unavailable` | 会话 ID 格式无效或对应会话不存在 | 说明当前会话不可导出 |
| `internal_error` | 上述之外的导出失败（如条目开始写入后读错/提前 EOF、任务异常等） | 通用失败提示并附带 `requestId`，用户可结合宿主日志排查 |

**相对 `approved` 决策的偏离（目标路径写入锁与 `diagnostic_export_destination_busy`）**：`ora-space/desktop#950` 在诊断导出、插件日志下载与工作流导出之间引入共享的 `export_write_locks`，避免同进程内多个导出或下载任务并发写入同一目标路径（含符号链接归并后的同一目标文件）导致临时文件覆盖或竞态。诊断导出在 `span.in_scope` 内以 `write_locks.with_lock(&destination, ...)` 包住从首次目的地校验到 `persist` 的全过程。锁冲突（`PathWriteLockError::Busy`）既不属于内部故障，也不同于仅限诊断导出单槽占用的 `diagnostic_export_in_progress`，因此新增 `ErrorClassification::Conflict` 与稳定错误码 `diagnostic_export_destination_busy`（同步更新 `ora-contracts`、前端 DTO/schema 与中英文文案）；同时不将含绝对路径的 `PathWriteLockError` 直接挂为错误源，继续守住「宿主日志不含用户保存位置绝对路径」的不变量。

**为什么接入 `RequestLifecycle` 与公共错误契约**：Desktop 宿主的其他原生命令（如 `open_location`、`install_desktop_update`）已经使用 `RequestLifecycle` + `CommandError` + `localizeContractError`。沿用同一套契约边界保证两点：错误码定义在单一事实来源（`ora-contracts`），前后端不会各自维护平行映射；且宿主日志自动获得结构化失败记录与 `requestId`，补齐根决策「风险」中"原因不写进日志"的缺口。未到达宿主的本地交互失败（如保存对话框锁冲突或对话框插件异常）不产生 `requestId`，由前端展示通用导出失败提示。

**发布前复检与错误分类的保留**：根决策 D4 要求在 ZIP 写完、原子改名替换目标之前再次校验目标。复检必须沿用开始前校验的错误分类：目标或父目录落入受保护目录返回 `diagnostic_export_destination_protected`，父目录因权限不足无法解析返回 `diagnostic_export_permission_denied`，目标缺少文件名或父目录不存在 / 因非权限原因不可解析返回 `diagnostic_export_destination_unavailable`。不得因内部统一包装成 `io::ErrorKind::PermissionDenied` 而丢失原始分类。

### D2：成功反馈区分包类型、展示保存路径并提供文件管理器定位

- 平台能力 `DiagnosticLogsCapability` 的 `exportLogs()` 与 `exportSessionDiagnostics(sessionId)` 在导出成功后返回用户选定的保存路径（`string`）；用户取消保存对话框时返回 `null`，仍保持静默不提示。
  - 返回的只是用户刚在系统保存对话框中亲自选定的路径，不暴露任何 Ora 私有数据目录路径，不违背根决策 D6「前端不接触数据目录」的约束。
- 前端成功提示（toast）按入口区分标题文案：
  - 日志包：「日志包已导出。」/ `Log package exported.`
  - 会话诊断包：「诊断包已导出。」/ `Diagnostic package exported.`
- 成功提示的副文本（`description`）在所有平台均展示实际保存路径。
- 宿主是否在文件管理器中支持文件定位由宿主 adapter 在 `LocationActionsCapability` 上通过显式能力位 `canRevealInFileManager?: boolean` 声明，前端业务层（`app-shell`）只依据该能力位决定是否展示定位按钮，不通过 `windowControls` 或 UA 推断操作系统：
  - 当 `locationActions?.canRevealInFileManager === true` 时，成功提示附带操作按钮「在文件夹中显示」/ `Show in folder`，点击后调用 `locationActions.open("explorer", savedPath)`。Windows 上由现有 `open_location` 以 `explorer /select,` 定位选中导出文件（不启动默认关联程序打开 zip）。
  - Linux 上 `open_location` 当前不支持文件定位，宿主 adapter 将 `canRevealInFileManager` 声明为 `false`，成功提示仅展示保存路径，不提供永远失败的定位按钮。
  - 在支持定位的宿主上点击「在文件夹中显示」失败时，前端展示专门的定位失败提示（引导用户按导出路径手动打开并在副文本保留 `savedPath`，而非通用契约错误提示），且不改变导出已成功的结果。

### D3：大包导出展示延时进行中提示，暂不引入中途取消与实时进度协议

- 导出请求发出后（即用户确认保存路径、进入打包阶段），若在短阈值（约 1.5 秒）内尚未完成，前端展示一条持续的进行中提示（loading toast），告知用户正在打包诊断文件、日志较大时可能需要一些时间。
- 导出在阈值内完成时，不闪烁进行中提示，直接展示成功或失败结果；超过阈值后展示的进行中提示，在导出结束时就地更新（或关闭并替换）为对应的成功或失败 toast。
- 仍保持按钮禁用与单次并发槽，不新增中途取消按钮和跨层实时字节进度事件。

**为什么暂不做中途取消与实时进度**：插件日志轮转与磁盘额度（`ora-space/circus#1783`）落地后会直接约束单包最坏体量；引入取消与进度需要扩展 `ora-utils::archive::ZipExport` 的同步复制循环、新增 Tauri 取消命令与事件通道，并定义取消后的提示与清理语义，复杂度远超当前体验闭环。延时 loading 提示在零协议成本下解决了"耗时较长时用户误以为卡死"的核心痛点；若后续实际使用中大包取消仍是刚需，再另行起草 ADR 决定取消语义。

## 不变量

1. 每次进入宿主导出命令（`export_logs` / `export_session_diagnostics`）的失败都经 `RequestLifecycle` 提交一次带 `requestId` 的失败事件（实际落盘受宿主运行时日志级别和日志写入结果约束），宿主日志不得包含用户保存位置的绝对路径；前端不再静默吞掉错误原因，未到达宿主的本地交互失败不产生 `requestId`，走前端通用失败提示。
2. 目标路径的开始前校验与发布前复检保持一致的错误分类：受保护目录拒绝稳定返回 `diagnostic_export_destination_protected`，父目录权限不足返回 `diagnostic_export_permission_denied`，缺少文件名或父目录不存在 / 因非权限原因不可解析返回 `diagnostic_export_destination_unavailable`，不会因内部包装为单一 `io::ErrorKind` 而丢失原始分类。
3. 前端只依据契约错误码选择本地化文案，不解析或直接展示后端英文原始错误字符串。
4. 取消保存对话框返回 `null`，不弹进行中提示，也不弹成功或失败提示。
5. 成功提示与入口类型一一对应（日志包 vs 会话诊断包），在所有平台均展示保存路径且仅返回用户选定的目标路径、不泄露任何宿主内部目录；「在文件夹中显示」按钮仅在宿主声明 `canRevealInFileManager === true` 时出现，定位失败时展示专门的手动打开提示且不撤销导出成功状态。
6. 导出在短阈值内完成时不出现多余的进行中提示；超过阈值出现的进行中提示在导出结束（无论成功或失败）后必然收敛为终态提示，不残留常驻 loading toast。

## 为什么不是这些替代方案

| 方案 | 更好的维度及最终取舍 |
|---|---|
| 后端继续返回 `Result<(), String>`，前端按关键词匹配英文报错 | 不改 `ora-contracts`，改动面小；但会把后端文案耦合到前端分支判断，容易因措辞微调失效，且缺少 `RequestLifecycle` 宿主日志与 `requestId`。改为契约错误码更稳健 |
| 直接把 Rust 错误文本展示给用户 | 零额外映射，信息最全；但暴露英文内部细节与宿主路径（可能包含用户名或内部目录），且无法本地化。受控错误码 + 宿主日志兼顾可理解性与可排查性 |
| 在 `diagnostic_export` 本地定义自定义 JSON 错误而非 `PublicError` | 不触及共享契约生成；但在 Desktop 宿主里制造与 `open_location` / `desktop_update` 平行的第二套错误协议，违反单一事实来源 |
| 在所有平台都展示「在文件夹中显示」按钮，失败再报错 | 前端无需判断能力位；但 Linux 上 `open_location` 无条件失败，会给用户呈现永远不可用的按钮。改为由 `LocationActionsCapability.canRevealInFileManager` 显式控制更合理 |
| 一并实现导出中途取消与字节进度条 | 对超大包（GB 级）可控性更强；但跨 `ora-utils`、Tauri 命令/事件和 UI 改动大，且 `ora-space/circus#1783` 尚未落地。先用延时 loading 提示解决“误判卡死”，取消语义留待后续必要时单独决策 |

## 本决策未解决的问题

- **导出中途取消与实时进度**：沿用根决策口径，待插件日志轮转（`ora-space/circus#1783`）落地后视实际包体量再评估是否单独决策。
- **Linux 文件管理器定位**：依赖 `open_location` 自身的 Linux 支持，不在诊断导出中单独实现。

## 风险

- **磁盘满与只读文件系统的跨平台错误码映射**：在部分平台或文件系统（如网络盘、特定 Rust/OS 版本）下，磁盘写满、配额超限或只读文件系统可能表现为非标准 `io::ErrorKind`（未必是 `StorageFull` / `QuotaExceeded` / `ReadOnlyFilesystem`），届时会回退到 `internal_error`（带 `requestId`）而非专门提示；实现层需显式覆盖常见 OS 错误码（Unix `ENOSPC` / `EDQUOT` / `EROFS`、Windows `ERROR_DISK_FULL` / `ERROR_WRITE_PROTECT`）并在测试中验证。

## 落地状态

本决策的 ADR 评审、Desktop 实现（`ora-space/desktop#947`）以及核心测试用例证据与根 ADR 历史指针同步均已落地；其中 `RequestLifecycle` 成功路径完成事件的直接测试缺口已在核心测试用例中如实标为 `Partial`。
