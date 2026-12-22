# Hook 插件：集合包卸载 `deinit` 清理核心用例

对应决策：[Hook 成员在集合包卸载时执行 `deinit` 清理闭环](../../../../../decisions/desktop/plugin/category/hook/20261217-hook-deinit-on-pack-uninstall.md)（`implemented`）。

本文件记录包含 Hook 成员的集合包在卸载时进行逐成员披露、按成员 ID、安装版本、可执行文件及完整有序参数绑定授权、删包前执行 `deinit`、经「部分完成」outcome 返回逐成员结果及重试不重复执行已释放 Hook 的长期验证义务。

## Pack Uninstall Must Run Deinit For Authorized Hook Members Before Removing Packages

### 风险

若集合包卸载直接删除 Hook 包目录而不执行 `deinit`，Agent 配置文件将永久残留指向已删除二进制的悬空 Hook；若不绑定具体成员 ID 授权，计划变化后可能越权执行未向用户披露的 Hook。

### 前置状态

- 集合包 Pack A 包含声明了 `lifecycle.deinit` 的待移除 Hook 成员 `H1`、未声明 `deinit` 的 Hook 成员 `H2`、以及因被其他 Pack 引用而保留的 Hook 成员 `H3`。
- 另有场景：Pack A 包含 `VersionChanged` 且声明 `deinit` 的 Hook 成员 `H4`。

### 触发

用户在 `PackUninstallConfirm` 确认卸载 Pack A（带完整 `acknowledged_hooks`）；另外测试勾选 `H4` 时的联动、以及传入缺失或不匹配 `acknowledged_hooks` 的请求，包含确认后版本、可执行路径或完整参数变化的场景。

### 必须成立

- `PackUninstallPlan` 携带 `H1`、`H2`、`H4` 的 Hook/`deinit` 披露信息；弹窗按需逐个列出待执行 `deinit` 的成员，无阻塞额外勾选框，点击「卸载集合包」即授权；勾选 `H4` 时清单动态纳入 `H4`。
- 对未声明 `deinit` 的 `H2`，即使待移除集合中不存在任何声明 `deinit` 的 Hook 成员（弹窗隐藏待执行命令清单），弹窗仍逐个提示 `H2` 写入的 Agent 配置将保留。
- 对 `H1`（及勾选时的 `H4`），后端在删除包目录**之前**（可执行文件仍在原位并复校 containment 通过）执行 `deinit`，再删除包目录并释放日志。
- 对未声明 `deinit` 的 `H2` 与被保留的 `H3`，不执行任何命令；pack 安装与安装回滚维持不执行 `init`/`deinit`。
- 请求中的 `acknowledged_hooks` 与后端持锁重算的待执行 `deinit` 完整披露集合（成员 ID、安装版本、可执行文件及有序参数）不一致时，拒绝执行并返回 typed 错误「计划已变化」，不执行任何 `deinit` 或删包。

### 禁止结果

- 先删除 `H1` 包目录再尝试执行 `deinit`，或跳过授权直接执行 `deinit`。
- 对被保留的 `H3` 执行 `deinit`。
- 未在 `acknowledged_hooks` 中的 Hook 成员或与此前确认声明不同的清理命令被执行。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 计划 DTO 携带 Hook/`deinit` 信息，弹窗按需逐个披露并与勾选 `VersionChanged` 成员动态联动；仅存在未声明 `deinit` 的待移除 Hook 时仍展示配置保留提示 | [discloses and confirms only selected upgraded Hook members](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/pack-uninstall-confirm.test.tsx#L21) | `Covered` |
| 授权的待移除 Hook 成员在包目录删除前执行 `deinit`，保留成员与无 `deinit` 成员不执行 | [pack_uninstall_reports_failed_deinit_for_an_authorized_uninitialized_hook](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8573)；[skips_an_undeclared_deinit](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/hook_lifecycle/tests.rs#L383) 验证生命周期执行器跳过未声明的 `deinit`；[pack_hook_timeout_continues_without_touching_shared_hook](https://github.com/ora-space/desktop/blob/87bdd568ffe1cb03eacfddbe9eaacbb9632fa868/crates/backend/src/plugin/operations/install_tests/pack_hook_regression.rs#L241) 通过独立 Pack 卸载入口与命令 runner 替身验证授权 Hook 删包前执行、共享 Hook 保留且无清理调用。命令进行期间另一共享 Pack 卸载返回 busy，取消后的重试重新执行清理。待移除且未声明 `deinit` 的 Hook 仍缺 Pack 集成证据 | `Partial` |
| `acknowledged_hooks` 与持锁重算集合不一致时拒绝执行并返回 typed 错误「计划已变化」 | [confirmation_requires_current_removal_and_hook_sets](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/pack_uninstall.rs#L418)；[pack_uninstall_reports_failed_deinit_for_an_authorized_uninitialized_hook](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8573) | `Covered` |

### 决策依据

- 决策 D1、D2、D3，不变量 1、2、3。

## Hook Deinit Failure Or Timeout Must Return Per-Member Results Even On Mid-Run Uninstall Failure

### 风险

集合包卸载完成后，包卡片与单插件卡片均已消失；如果 `deinit` 失败/超时阻断卸载，或后续成员物理删包失败直接返回 `Err` 丢弃前序 `deinit` 结果，用户将完全不知道已有 Agent 配置清理失败。

### 前置状态

- 集合包 Pack A 包含待移除 Hook 成员 `H1`（`deinit` 返回非零退出码或超时 120 秒）以及后续成员 `M2`（物理删包正常或物理删包失败）。

### 触发

发起经授权的 pack 卸载请求，分别测试 `M2` 正常卸载与 `M2` 物理删包失败两条路径。

### 必须成立

- `H1` 的 `deinit` 失败或超时不阻断 `H1` 自身及后续成员的包目录卸载与日志释放；输出按 256 KiB 捕获上限与 4 KiB 呈现截断处理，并写入结构化日志。
- 无论 `M2` 卸载成功还是失败，独立 pack 卸载响应均通过「部分完成」outcome 返回 `H1` 的逐成员 `deinit` 结果摘要（成员 ID、状态、退出码、截断输出），不因 `M2` 失败而被 `Err` 丢弃。
- 前端在卸载完成后的全局反馈区域汇总展示结果：存在失败或超时项时持久化展示失败成员与截断输出（提示检查 Agent 配置并重启 Agent），直至用户手动关闭；全部成功时提示重启相关 Agent。

### 禁止结果

- `deinit` 失败或超时导致 `H1` 包目录无法卸载或阻断后续成员。
- `M2` 物理删包失败导致前序 `H1` 的 `deinit` 失败/超时摘要丢失。
- 失败/超时提示自动消失导致用户无法查看诊断输出。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| `deinit` 失败或超时不阻断包卸载与日志释放，并按规定截断输出 | [pack_uninstall_reports_failed_deinit_for_an_authorized_uninitialized_hook](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8573)；[pack_hook_timeout_continues_without_touching_shared_hook](https://github.com/ora-space/desktop/blob/87bdd568ffe1cb03eacfddbe9eaacbb9632fa868/crates/backend/src/plugin/operations/install_tests/pack_hook_regression.rs#L241) 注入超时和超长输出，验证后续卸载及 4 KiB 呈现截断；[real_pack_hook_timeout_kills_child_and_releases_ownership](https://github.com/ora-space/desktop/blob/ac610bf522cf30e5053eb7b2f3019d24d0064fc0/crates/backend/src/plugin/operations/install_tests/pack_hook_regression.rs#L122)（Unix 专用）验证真实子进程超时终止、超时前 stderr 随 Pack 结果返回、包目录和所有权释放；[real_timeout_preserves_captured_stderr](https://github.com/ora-space/desktop/blob/ac610bf522cf30e5053eb7b2f3019d24d0064fc0/crates/backend/src/plugin/hook_lifecycle/runner/tests.rs#L227)（Unix/Windows）验证真实命令超时保留 5000 字节原始 stderr 并生成 4 KiB 截断报告，[bounded_capture_drains_overflow_without_losing_the_prefix](https://github.com/ora-space/desktop/blob/ac610bf522cf30e5053eb7b2f3019d24d0064fc0/crates/backend/src/plugin/hook_lifecycle/runner/tests.rs#L122) 验证 256 KiB 捕获上限、继续排空及截断标志 | `Covered` |
| 后续成员删包失败时，「部分完成」outcome 仍完整带回前序 Hook 成员的 `deinit` 结果摘要 | [pack_uninstall_retains_deinit_report_after_later_removal_failure](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8843)（Windows 专用）验证失败报告及非零退出码；[pack_hook_partial_uninstall_reopens_and_retries_only_retained_member](https://github.com/ora-space/desktop/blob/87bdd568ffe1cb03eacfddbe9eaacbb9632fa868/crates/backend/src/plugin/operations/install_tests/pack_hook_regression.rs#L12)（Windows 专用）注入超时及超长 stderr，在后续成员日志目录实际占用失败时验证报告成员 ID、超时状态、4 KiB 截断输出与截断标志。非零退出情形仍缺成员 ID 和截断输出的直接断言 | `Partial` |
| 前端全局反馈区展示逐成员 `deinit` 汇总，失败/超时项持久化直至用户手动关闭 | [keeps failed Hook cleanup details until the user closes the global feedback](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/pack-uninstall-confirm.test.tsx#L148)；[retains the Hook restart reminder after a later member fails](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/pack-uninstall-confirm.test.tsx#L198)；覆盖成员卸载失败时的清理详情、持久提示和重启提醒，缺 `failed: null` 且仅 Hook 清理失败或超时时的持久提示断言 | `Partial` |

### 决策依据

- 决策 D3，不变量 3、4。

## Retrying A Partially Failed Pack Uninstall Must Not Re-Run Deinit For Released Hooks

### 风险

中途失败后重试集合包卸载时，如果已删除并释放日志的 Hook 仍被重复触发 `deinit` 会报错或产生异常副作用；而若某 Hook 执行完 `deinit` 后删包失败留盘，重试时必须重新确认授权并依托 `deinit` 幂等安全重跑。

### 前置状态

- 场景 1：Pack A 包含 `H1`（Hook，卸载成功并已释放日志行）和 `M2`（物理删包失败，保留日志行与根记录）。
- 场景 2：Pack A 包含 `H1`（Hook，`deinit` 已执行，但删包目录失败，日志行与包目录仍保留）。

### 触发

排除删包障碍后，重新打开弹窗并再次发起 Pack A 卸载。

### 必须成立

- 场景 1：重取的计划中不再包含 `H1`，重试卸载仅处理 `M2`，**不会**再次执行 `H1` 的 `deinit`。
- 场景 2：重取的计划仍包含 `H1` 及其 Hook `deinit` 披露，用户重新确认授权后再次执行幂等 `deinit` 并完成删包与日志清空。

### 禁止结果

- 场景 1 中重试卸载再次调用已释放成员 `H1` 的 `deinit`。
- 场景 2 中跳过重新披露授权直接执行 `H1` 的 `deinit`。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 已删包并释放日志的 Hook 成员在后续重试时不再执行 `deinit` | [pack_uninstall_retains_deinit_report_after_later_removal_failure](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8843)（Windows 专用）；[pack_hook_partial_uninstall_reopens_and_retries_only_retained_member](https://github.com/ora-space/desktop/blob/87bdd568ffe1cb03eacfddbe9eaacbb9632fa868/crates/backend/src/plugin/operations/install_tests/pack_hook_regression.rs#L12)（Windows 专用），解除日志目录占用、重开 SQLite 和 PluginApi 后只卸载存活日志成员，验证 Skill 投影保留至续卸成功且无重复 Hook 调用 | `Covered` |
| `deinit` 已执行但删包失败留盘的 Hook 成员在重试时按最新计划重新确认授权并再次执行 `deinit` | [pack_uninstall_retains_deinit_report_after_later_removal_failure](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8843)（Windows 专用） | `Covered` |

### 决策依据

- 决策 D4，不变量 5。

## Pack Uninstall Must Safely Run Deinit For Never-Initialized Hook Members

### 风险

pack 安装不执行 `init`，且宿主不持久化 Hook 是否初始化过。如果卸载时错误地试图跳过未初始化 Hook，或在 `deinit` 契约上未要求「未 `init` 时安全无副作用」，就会导致行为不可预期或破坏用户已有 Agent 配置。

### 前置状态

- 集合包 Pack A 已安装，包含声明了 `lifecycle.deinit` 的待移除 Hook 成员 `H1`；安装后用户从未对 `H1` 执行过单插件 `init`。

### 触发

用户直接发起 Pack A 卸载，在 `PackUninstallConfirm` 确认包含 `H1` 的 `deinit` 清单后提交卸载。

### 必须成立

- 卸载计划仍将 `H1` 纳入待执行 `deinit` 的 Hook 清单并要求在 `acknowledged_hooks` 中授权。
- 后端在删包前照常对 `H1` 执行 `deinit`；在未 `init` 过的情况下，`deinit` 安全地什么都不做、不破坏用户已有配置，随后正常删除 `H1` 包目录并释放日志。

### 禁止结果

- 因宿主未记录 `init` 状态而绕过披露/授权，或 `deinit` 在未初始化状态下破坏用户配置或阻断卸载。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 从未执行过 `init` 的待移除 Hook 成员在 pack 卸载时同样按授权清单执行 `deinit`，且安全无副作用地完成卸载 | [pack_uninstall_reports_failed_deinit_for_an_authorized_uninitialized_hook](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8573)；宿主触发义务有直接证据，真实第三方命令幂等行为由工具遵守 | `Partial` |

### 决策依据

- 决策 D1、D4，不变量 1、5。
