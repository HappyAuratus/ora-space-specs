---
status: approved
---

# Hook 成员在集合包卸载时执行 `deinit` 清理闭环

[`0-hook-plugin-pack.md`](0-hook-plugin-pack.md) 规定批量流程不执行生命周期命令（pack 安装、pack 卸载与安装回滚均不执行 `init`/`deinit`）。与 pack 安装跳过 `init`（事后用户仍可在已安装列表中单独授权初始化）不同，**pack 卸载删除 Hook 包目录后二进制即消失**，跳过 `deinit` 会导致 Agent 配置文件中永久残留指向已删除可执行文件的悬空 Hook，且事后已无法补跑 `deinit`。

本决策针对 pack 卸载这一不可逆删除二进制的场景，放宽 `0-hook-plugin-pack.md` D2 与不变量 12 对 pack 卸载的限制：

1. **适用范围严格限定**：仅对 pack 卸载的待移除 Hook 成员（含被用户勾选一并移除的 `VersionChanged` Hook 成员）在删包目录之前执行 `deinit`；pack 安装与安装回滚仍不执行任何生命周期命令。
2. **显式清单披露、确认按钮即授权、绑定成员 ID**：卸载计划 DTO 携带待移除 Hook 成员及 `deinit` 披露信息；弹窗逐个列出每个待执行 `deinit` 的 Hook 成员，不设阻塞整包卸载的额外勾选框，点击「卸载集合包」确认按钮即授权；独立 pack 卸载请求携带 `acknowledged_hook_member_ids`（不用布尔值），并在后端持锁重算时与实际待执行 Hook 集合核对一致。
3. **逐成员结果返回与全局持久化反馈**：沿用 `deinit` 120 秒超时、256 KiB 捕获 / 4 KiB 呈现截断及失败不阻断卸载的规则；经独立 pack 卸载「部分完成」outcome 逐成员返回 `deinit` 结果摘要（即使中途成员删包失败也不丢弃前序结果），前端在卸载完成后的全局反馈区汇总展示，失败或超时项持久化至用户手动关闭。
4. **`deinit` 幂等义务与重试语义**：明确补足 `0-hook-plugin-pack.md` D6 对 `deinit` 的幂等要求，以支撑删包失败留盘后的重试再次执行。

当前状态为 `approved`：对应架构决策已达成，受影响的核心测试用例已同步登记（验证义务在代码合入前保持 `Missing`）。

承担模块：`crates/contracts`（`PackUninstallPlan` 携带 Hook/`deinit` 披露信息、独立 pack 卸载请求的 `acknowledged_hook_member_ids` 与「部分完成」响应的逐成员 `deinit` 摘要）、`crates/backend`（pack 卸载执行链在删包前调用 `deinitialize_installed_hook` 并采集结果）、`packages/app-shell`（卸载确认弹窗逐个披露 Hook、卸载完成后全局反馈区持久化展示失败/超时输出）。

## 继承与修改

| 前序决策与条款 | 本决策 |
| --- | --- |
| [`0-hook-plugin-pack.md`](0-hook-plugin-pack.md) D2（触发点仅绑定单插件操作；pack 安装、pack 卸载与安装回滚均不执行生命周期命令） | **修改**：pack 卸载的待移除 Hook 成员在删包前经明确披露与授权后执行 `deinit`；pack 安装与安装回滚维持不执行 `init`/`deinit` |
| [`0-hook-plugin-pack.md`](0-hook-plugin-pack.md) D4（授权为请求上的显式声明，缺省拒绝；最小执行环境、120s 超时、256 KiB 流捕获） | **继承并细化**：pack 卸载请求用具体的 `acknowledged_hook_member_ids: Vec<String>` 替代布尔开关，未列在授权集合中的 Hook 成员拒绝执行；执行环境、超时与捕获上限完全继承 |
| [`0-hook-plugin-pack.md`](0-hook-plugin-pack.md) D5（卸载确认必须说明会执行 `deinit` 及无 `deinit` 时配置保留） | **继承并扩展**：`PackUninstallConfirm` 在最终待移除集合包含声明 `deinit` 的 Hook 成员时按需逐个列出待执行命令清单，点击「卸载集合包」即授权；无声明 `deinit` 的 Hook 时隐藏待执行命令清单，但只要存在未声明 `deinit` 的待移除 Hook 成员，仍逐个提示其写入的配置将保留 |
| [`0-hook-plugin-pack.md`](0-hook-plugin-pack.md) D6（工具契约仅明确 `init` 必须幂等） | **修改**：明确 **`deinit` 同样必须幂等**，以支撑删包失败留盘重试时安全再次执行 |
| [`0-hook-plugin-pack.md`](0-hook-plugin-pack.md) D8（执行结果放内存与结构化日志，呈现截断 4 KiB，失败不阻断卸载） | **继承并扩展结果通道**：因 pack 卸载后包卡片与单插件卡片均已消失，逐成员 `deinit` 结果经独立 pack 卸载「部分完成」outcome 返回给前端全局反馈区展示（失败/超时持久化直至用户手动关闭），同时保留结构化日志 |
| [`0-hook-plugin-pack.md`](0-hook-plugin-pack.md) 不变量 3（请求显式声明授权、卸载确认说明 `deinit`） | **继承并细化**：pack 卸载授权绑定成员 ID 集合并与后端持锁重算计划核对一致 |
| [`0-hook-plugin-pack.md`](0-hook-plugin-pack.md) 不变量 12（批量流程不执行任何生命周期命令） | **修改**：改为「pack 安装与安装回滚不执行生命周期命令；pack 卸载仅对用户确认清单中待移除且声明 `deinit` 的授权 Hook 成员执行 `deinit`」 |
| [`0-hook-plugin-pack.md`](0-hook-plugin-pack.md) 被否决方案表（保留「安装 pack 时一并执行成员 `init`」的否决） | **继承安装否决，区分卸载**：安装跳过 `init` 可事后逐个补跑，故继续禁止；卸载删包不可逆，故通过逐个列清单 + 成员 ID 绑定授权放行 `deinit` |

## 决策

### D1：放宽范围严格限定在 pack 卸载的待移除 Hook 成员

- 仅对本次 pack 卸载最终将物理删除的 Hook 成员执行 `deinit`，包括：
  - 计划 `remove` 中的 Hook 成员；
  - 用户在卸载确认弹窗中显式勾选一并移除的 `VersionChanged` Hook 成员（与 [`20261217-pack-uninstall-shared-protection-and-optional-removal.md`](../../extension-pack/20261217-pack-uninstall-shared-protection-and-optional-removal.md) D4 联动）。
- **包含从未执行过 `init` 的 Hook 成员**：由于 pack 安装不执行 `init` 且宿主不持久化 Hook 是否初始化过，卸载时的 `deinit` 可能是该包内程序首次运行；只要该待移除 Hook 成员声明了 `lifecycle.deinit` 并经用户确认授权，宿主照常执行 `deinit`。
- `preserve`（含 `SharedByOtherPack`、`PreExisting`、未勾选的 `VersionChanged`）和 `already_missing` 成员不删除包目录，**不**执行 `deinit`。
- 未声明 `lifecycle.deinit` 的 Hook 成员不执行命令，照常卸载包目录并在披露与结果中说明其写入的配置未被撤销（继承 `0-hook-plugin-pack.md` D6、不变量 11）。
- pack 安装与安装回滚维持不执行 `init`/`deinit`。

### D2：计划 DTO 携带 Hook 披露信息，确认按钮即授权并绑定成员 ID 列表

- **计划 DTO 扩展**：`PackUninstallPlan` 为每个待移除及可勾选移除的成员附带 Hook 披露信息（是否为 Hook、是否声明了 `lifecycle.deinit` 及对应展示说明），前端据此无需二次拼装即可按需渲染。
- **按需渐进披露与交互**：
  - 当最终待移除集合中不存在声明 `deinit` 的 Hook 成员时，弹窗隐藏待执行命令清单；只要最终待移除集合中有未声明 `deinit` 的 Hook 成员，弹窗仍逐个提示这些成员写入的 Agent 配置将保留。
  - 当存在声明 `deinit` 的待移除 Hook 成员时，弹窗逐个列出所有待执行 `deinit` 的 Hook 成员及执行说明（提示会以当前用户权限运行包内程序清理 Agent 配置）；用户勾选或取消勾选 `VersionChanged` Hook 成员时，清单与配置保留提示实时同步更新。
  - **不设阻塞整包卸载的额外勾选框**，用户点击「卸载集合包」确认按钮即表示对清单中列出的 Hook 成员授权执行 `deinit`（与单插件卸载交互一致）。
- **请求绑定成员 ID**：独立 pack 卸载请求携带 `acknowledged_hook_member_ids: Vec<String>`，不再使用 `hook_execution_acknowledged: bool`。后端获取外层锁后重新计算计划：若重算得到的待执行 `deinit` Hook 成员集合与 `acknowledged_hook_member_ids` 不一致，立即拒绝执行并返回 typed 错误「计划已变化」，杜绝 TOCTOU 越权执行未向用户披露的 Hook。

### D3：删包前执行 `deinit`，经「部分完成」outcome 返回逐成员结果并在全局反馈区展示

- **执行位置与顺序**：单插件路径中 `deinitialize_installed_hook` 位于 `PluginOperations::uninstall` 而非 `PluginApi::uninstall`。pack 卸载执行链对每个待移除且声明 `deinit` 的 Hook 成员，在删除该成员包目录**之前**（包内可执行文件仍在原位、并重新通过 containment 校验）显式调用 `deinitialize_installed_hook`。
- **超时、截断与失败不阻断**：完全继承 `0-hook-plugin-pack.md` D4/D8——每条 `deinit` 超时 120 秒、stdout/stderr 各捕获上限 256 KiB、呈现截断 4 KiB；`deinit` 失败或超时**不阻断**该成员及后续成员的包目录卸载与日志释放。
- **结果不因中途删包失败而丢失**：结合 [`20261217-pack-uninstall-shared-protection-and-optional-removal.md`](../../extension-pack/20261217-pack-uninstall-shared-protection-and-optional-removal.md) D5，pack 卸载使用独立契约并返回参照 `InstallOutcome::PackInstalled { failed }` 的「部分完成」outcome，逐成员携带已执行的 `deinit` 摘要（成员 ID、状态、退出码、截断输出）。即便后续某成员物理删包失败，前序已执行的 `deinit` 失败或超时摘要也完整随 outcome 返回，不被 `Err` 吞掉。
- **前端全局反馈展示**：因卸载完成后包卡片与单插件卡片均已消失，前端在卸载完成后的全局反馈区域（可关闭的汇总提示 Banner/Toast + 可展开详情）展示结果：
  - 全部 `deinit` 成功时提示用户重启相关 Agent；
  - 存在任一 `deinit` 失败或超时时，**持久化展示**失败成员列表与截断输出（提示可能遗留 Agent 配置需手动检查并重启 Agent），直至用户手动关闭。

### D4：`deinit` 必须幂等，中途失败重试严格跟随「删一个、释放一个」

- **补齐工具契约的 `deinit` 幂等与未初始化安全义务**：`0-hook-plugin-pack.md` D6 此前仅显式要求 `init` 幂等。本决策明确 **`deinit` 同样必须幂等且在从未执行过 `init` 时安全地什么都不做**——无论是 pack 安装后从未初始化即卸载，还是首次 `deinit` 已清理配置但删包失败后重试卸载，执行 `deinit` 都不得破坏用户已有配置，也不应因为配置片段不存在而产生破坏性副作用。
- **中途失败重试语义**：
  - 若 Hook 成员 `H1` 的 `deinit` 已执行且其包目录已成功删除、日志行已按「删一个、释放一个」释放，后续成员失败中断后用户重试卸载时，`H1` 已不在存活日志中，**不会**再次执行 `deinit`。
  - 若 `H1` 执行完 `deinit` 后删除其包目录失败（如 Windows 文件占用），`H1` 仍在磁盘且日志行保留；重试时弹窗基于存活日志强制重取计划并再次向用户披露与授权，鉴于宿主不持久化单次 `deinit` 成功状态且 `deinit` 具备幂等义务，重试时会再次执行 `H1` 的 `deinit`。

## 为什么不是这些替代方案

| 方案 | 否决理由 |
| --- | --- |
| 维持 `0-hook-plugin-pack.md` 原规则（pack 卸载不执行 `deinit`，仅提示用户先手动卸） | 卸载删除包目录后二进制已消失，用户一旦先卸集合包就会留下永久悬空的 Agent Hook 配置且事后无法补跑 `deinit` |
| 弹窗为每个 Hook 成员提供单独勾选框，未勾选的转入 `preserve` 保留 | 用户点击「卸载集合包」后容易误以为已卸载干净却留下未勾选的 Hook 成员，与单插件卸载「确认即授权」交互割裂 |
| 沿用 `hook_execution_acknowledged: bool` 布尔开关 | 布尔值无法绑定用户确认时看到的具体 Hook 成员集合；并发状态变化后存在未披露 Hook 被顺带执行的 TOCTOU 风险 |
| 宿主持久化单次 `deinit` 成功状态以在删包失败重试时跳过 `deinit` | 违背 `0-hook-plugin-pack.md` D8「不持久化执行结果以免与真实外部配置漂移」的原则；要求 `deinit` 幂等即可简洁闭环 |

## 不变量

1. pack 安装与安装回滚永不执行任何 Hook 生命周期命令；pack 卸载仅对最终待移除（含用户勾选的 `VersionChanged`）且声明 `lifecycle.deinit` 的授权 Hook 成员在删包前执行 `deinit`。
2. pack 卸载授权必须以具体的 `acknowledged_hook_member_ids` 集合表达，且经后端持锁重算计划核对完全一致；任何未在确认清单中的 Hook 成员不得执行 `deinit`。
3. `deinit` 必须在包目录仍位于原位、包内可执行文件复校通过后执行；每条命令遵守 120 秒超时、256 KiB 捕获上限与 4 KiB 呈现截断；`deinit` 失败或超时不得阻断包目录删除与日志释放。
4. 逐成员 `deinit` 执行摘要必须随 pack 卸载「部分完成」outcome 返回，即使后续成员物理删包失败也不得丢失；前端全局反馈区必须将失败或超时项持久化展示至用户手动关闭。
5. `deinit` 必须幂等且在从未执行过 `init` 时安全无副作用；已成功删包并释放日志的 Hook 成员在后续重试时不得再次执行 `deinit`。

## 本决策未解决的问题

- **Hook 自动重启 Agent 或热加载**：继承 `0-hook-plugin-pack.md` D7，仍以提示用户重启相关 Agent 为生效边界。
- **pack 安装时的 Hook 批量 `init`**：仍维持禁止，用户安装集合包后按需在已安装插件列表中对单个 Hook 单独授权初始化。

## 落地顺序

1. **契约与计划层**：在 `PackUninstallPlan` DTO 中补充 Hook/`deinit` 披露字段，在独立 pack 卸载请求中加入 `acknowledged_hook_member_ids`，在「部分完成」outcome 中加入逐成员 `deinit` 结果摘要并生成 TS 类型。完成条件：契约序列化与计划投影单测通过。
2. **后端执行与校验层**：在 pack 卸载执行链删包前调用 `deinitialize_installed_hook`、汇总逐成员 `deinit` 结果、在锁内校验 `acknowledged_hook_member_ids` 与重算计划一致。完成条件：覆盖正常执行、未授权/计划变化拒绝、失败/超时不阻断及中途删包失败仍返回摘要的集成测试通过。
3. **前端弹窗与全局反馈层**：`PackUninstallConfirm` 按需逐个列出待执行 `deinit` 的 Hook 成员并与勾选 `VersionChanged` 动态联动；卸载完成后在全局反馈区展示汇总结果并对失败/超时项持久化至手动关闭。完成条件：前端组件测试与交互验证通过。

## 核心测试用例

- [Pack Uninstall Must Run Deinit For Authorized Hook Members Before Removing Packages](../../../../../test-cases/desktop/plugin/category/hook/hook-deinit-on-pack-uninstall.md#pack-uninstall-must-run-deinit-for-authorized-hook-members-before-removing-packages)
- [Hook Deinit Failure Or Timeout Must Return Per-Member Results Even On Mid-Run Uninstall Failure](../../../../../test-cases/desktop/plugin/category/hook/hook-deinit-on-pack-uninstall.md#hook-deinit-failure-or-timeout-must-return-per-member-results-even-on-mid-run-uninstall-failure)
- [Retrying A Partially Failed Pack Uninstall Must Not Re-Run Deinit For Released Hooks](../../../../../test-cases/desktop/plugin/category/hook/hook-deinit-on-pack-uninstall.md#retrying-a-partially-failed-pack-uninstall-must-not-re-run-deinit-for-released-hooks)
- [Pack Uninstall Must Safely Run Deinit For Never-Initialized Hook Members](../../../../../test-cases/desktop/plugin/category/hook/hook-deinit-on-pack-uninstall.md#pack-uninstall-must-safely-run-deinit-for-never-initialized-hook-members)
