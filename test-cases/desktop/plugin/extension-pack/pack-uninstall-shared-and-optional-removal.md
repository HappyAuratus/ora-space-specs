# Extension Pack：共享成员保护、`adopted` 移交、已升级成员可选移除与独立卸载契约核心用例

对应决策：[Pack 卸载共享成员引用保护、`adopted` 移交、已升级成员可选移除与独立卸载契约](../../../../decisions/desktop/plugin/extension-pack/20261217-pack-uninstall-shared-protection-and-optional-removal.md)（`implemented`）。

本文件记录多集合包共享成员引用保护、`adopted` 移交与迁移降级、严格限定的 `VersionChanged` 可选移除、独立 Pack 卸载契约与计划缓存重取的长期验证义务。

## Shared Member Must Be Preserved And Adopted Ownership Handed Off Atomically

### 风险

多集合包共享同一成员时，若卸载先安装的 Pack 不检查其他 Pack 的日志引用，会直接删除仍在被其他 Pack 依赖的插件；若移交所有权时直接改写 `managed_by_pack` 或非原子更新，会污染历史来源事实或导致回收资格丢失。

### 前置状态

- Pack A 先安装并创建成员 `S1`（`managed_by_pack`、`version_at_install = 1.0.0`）。
- Pack B（`created_at` 较早）与 Pack C（`created_at` 较晚）后安装并复用 `S1`（均为 `pre_existing`、`version_at_install = 1.0.0`），磁盘版本仍为 `1.0.0`。

### 触发

先卸载 Pack A；随后依次卸载 Pack C 与 Pack B。另有变体：Pack A 卸载前 `S1` 已被用户独立升级为 `2.0.0`。

### 必须成立

- 卸载 Pack A 时，计划将 `S1` 归入 `preserve(SharedByOtherPack)`，不删除 `S1` 包目录。
- 释放 Pack A 对 `S1` 的日志行与将 Pack B（`created_at` 最早、版本一致）的日志行更新为 `adopted` 在同一 SQLite 事务内原子完成；Pack B 的 `version_at_install` 不被改写；Pack C 保持 `pre_existing`。
- 卸载 Pack C 时 `S1` 仍被 Pack B 引用而保留；最后卸载 Pack B 时，由于 Pack B 持有 `adopted` 且无其他 Pack 引用且版本未漂移，`S1` 被干净回收。
- 若 `S1` 在卸载 Pack A 前已 `VersionChanged`，则只释放 Pack A 日志行，**不**向 Pack B 移交 `adopted`。

- 共享且有回收资格的成员确认缺失、空目录或确定损坏时，归 already_missing，刷新快照并清理 Skill 投影后释放本行；不修改磁盘、不移交、其余 Pack 行仍在。之后卸载其余 Pack，仍无孤儿投影。
- 共享且有回收资格的成员暂时不可读时，规划返回附成员 ID 的可重试错误；UnsupportedResolver 返回版本不支持错误且不提示重试；目录、投影与所有日志保留。解除故障后可重新规划。

### 禁止结果

- 卸载 Pack A 时物理删除仍被 Pack B/C 引用的 `S1`。
- 将 Pack B 的所有权改写为 `managed_by_pack`，或同时将多个 Pack 更新为 `adopted`。
- 对 `VersionChanged` 或 `pre_existing` 成员触发所有权移交。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 共享成员在卸载计划中以 `SharedByOtherPack` 最高优先级保留，不触发物理卸载 | [pack_uninstall_hands_off_shared_reclamation_to_a_surviving_pack](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8500)；[shared_upgraded_skill_preserves_preexisting_relationship](https://github.com/ora-space/desktop/blob/55901c2bd76122187876bffd28ff6473fb99a839/crates/backend/src/plugin/operations/install_tests/shared_pack_regression.rs#L113) 验证独立升级后源 Pack 与 `pre_existing` 共享 Pack 均以 `SharedByOtherPack` 保留，且实际卸载不删包；[shared_skill_adoption_prefers_earliest_reference_then_reclaims](https://github.com/ora-space/desktop/blob/dabf10186543730259320fc8f726319ac80f28e2/crates/backend/src/plugin/operations/install_tests/shared_pack_regression.rs#L11) 直接断言未漂移的 `pre_existing` 共享成员计划为 `SharedByOtherPack`、状态为 `ExpectedAndPresent`，最终由最后一个接管 Pack 回收 | `Covered` |
| 满足移交条件时按 `created_at` 升序（同值按 `pack_id` 字典序）唯一选中版本一致的候选 Pack，与释放源 Pack 行在同一 SQLite 事务内更新为 `adopted` | [shared_release_adopts_one_matching_reference_and_preserves_history](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/db/src/repository/pack_installation.rs#L364)；覆盖版本筛选、同时间的 `pack_id` 排序及事务回滚；[shared_skill_adoption_prefers_earliest_reference_then_reclaims](https://github.com/ora-space/desktop/blob/55901c2bd76122187876bffd28ff6473fb99a839/crates/backend/src/plugin/operations/install_tests/shared_pack_regression.rs#L11) 经 Pack 卸载入口确认不同 `created_at` 的合格候选优先选择最早记录，即使较晚候选的 ID 字典序更靠前 | `Covered` |
| 最后一个持有 `adopted` 且版本未漂移的 Pack 卸载时回收该共享成员 | [pack_uninstall_hands_off_shared_reclamation_to_a_surviving_pack](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8500) | `Covered` |
| 共享且有回收资格的缺失或确定无效成员进入 already_missing，在零文件操作下清理投影、释放本行且不移交；其余 Pack 关系不变；前端不声称缺失成员及其 Skills 仍存在 | [pack_uninstall_completes_when_a_managed_member_is_already_missing](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L1991)；[pack_uninstall_distinguishes_unsupported_from_confirmed_invalid](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L2088)；[pack_uninstall_shared_invalid_member_releases_only_source](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L2135)；共享且确定无效的组合已直接验证；[shared_missing_skill_releases_only_source_across_restart](https://github.com/ora-space/desktop/blob/55901c2bd76122187876bffd28ff6473fb99a839/crates/backend/src/plugin/operations/install_tests/shared_pack_regression.rs#L223) 验证实际包缺失时仅释放源 Pack、不移交、清空 Skill 投影，重新打开 SQLite 与 host 后其他 Pack 关系仍一致并可续卸；前端缺失提示证据仍待补 | `Partial` |
| 共享且有回收资格的不可读或版本不支持成员阻断计划并保留全部状态，区分错误及重试提示 | [pack_uninstall_retries_after_a_member_manifest_becomes_readable](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L2212)（Windows 专用）；[pack_uninstall_distinguishes_unsupported_from_confirmed_invalid](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L2088)；[pack_uninstall_shared_invalid_member_releases_only_source](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L2135)；共享且 resolver 不支持的组合已直接验证；[shared_unreadable_skill_can_retry_and_adopt](https://github.com/ora-space/desktop/blob/55901c2bd76122187876bffd28ff6473fb99a839/crates/backend/src/plugin/operations/install_tests/shared_pack_regression.rs#L290)（Windows 专用）以真实独占 manifest 验证计划与卸载均返回 `pack_member_unreadable`、两 Pack 和 Skill 投影不变，解除占用并重开 SQLite 与 host 后正常卸载和接管；前端重试提示仍待补 | `Partial` |
| 源 Pack 为 `pre_existing`、成员已 `VersionChanged` 或其他 Pack 已有 `managed_by_pack`/`adopted` 时不触发移交 | [shared_release_adopts_one_matching_reference_and_preserves_history](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/db/src/repository/pack_installation.rs#L364)；[pack_uninstall_preserves_a_pre_existing_member](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L1912)；[pack_uninstall_preserves_an_independently_upgraded_member](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L1951)；[shared_upgraded_skill_preserves_preexisting_relationship](https://github.com/ora-space/desktop/blob/55901c2bd76122187876bffd28ff6473fb99a839/crates/backend/src/plugin/operations/install_tests/shared_pack_regression.rs#L113) 验证源 Pack 的版本已漂移时不移交，[shared_skill_adoption_prefers_earliest_reference_then_reclaims](https://github.com/ora-space/desktop/blob/55901c2bd76122187876bffd28ff6473fb99a839/crates/backend/src/plugin/operations/install_tests/shared_pack_regression.rs#L11) 验证卸载 `pre_existing` 源 Pack 时保留既有接管关系。[shared_restored_skill_does_not_adopt_when_another_pack_owns_it](https://github.com/ora-space/desktop/blob/dabf10186543730259320fc8f726319ac80f28e2/crates/backend/src/plugin/operations/install_tests/shared_pack_regression.rs#L130) 经实际外部删包与另一 Pack 重装形成两个 `managed_by_pack`，直接断言源和 `pre_existing` 候选版本匹配时拒绝重复移交，并在实际独立升级至 2.0.0 后重验所有权与磁盘保留；[shared_restored_skill_does_not_adopt_when_another_pack_adopted_it](https://github.com/ora-space/desktop/blob/dabf10186543730259320fc8f726319ac80f28e2/crates/backend/src/plugin/operations/install_tests/shared_pack_regression.rs#L188) 经相同的真实缺失恢复路径验证已有 `adopted` 时亦拒绝重复移交，两个幸存引用记录保持一致。仍缺 `pre_existing` 源 Pack 在无其他回收所有者且有同版本 `pre_existing` 候选时不触发移交的直接证据 | `Partial` |

### 决策依据

- 决策 D1、D2、D3，不变量 1、3、4。

## Ownership Migration Must Preserve Existing Rows And Downgrade Adopted Safely

### 风险

`pack_installation_member.ownership` 在 `schema_v0014` 上带有 `CHECK (ownership IN ('managed_by_pack', 'pre_existing'))` 约束。若迁移未重建表则写入 `'adopted'` 直接失败；若降级迁移未把 `'adopted'` 映射回 `'pre_existing'`，旧版本宿主读表或约束校验将直接失败。

### 前置状态

- 数据库已应用到 `schema_v0014` 并包含 `managed_by_pack` 与 `pre_existing` 成员记录。

### 触发

执行升级迁移后写入一条 `ownership = 'adopted'` 的记录，随后执行降级迁移。

### 必须成立

- 升级迁移完整保留原有 `pack_installation` 与 `pack_installation_member` 行，并允许写入 `'adopted'`。
- 降级迁移将 `'adopted'` 行映射回 `'pre_existing'`，同时保持既有 `managed_by_pack` 与 `pre_existing` 行不变且满足旧 `CHECK` 约束。

### 禁止结果

- 升级迁移丢失既有行或外键级联删除关系。
- 降级迁移保留 `'adopted'` 值导致 `CHECK` 约束失败或旧版本读取报错。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 升级迁移通过重建表扩展 `CHECK` 约束并保留既有数据，支持写入 `'adopted'` | [ownership_migration_preserves_rows_and_downgrades_adopted](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/db/src/migration/schema/schema_v0036.rs#L53) | `Covered` |
| 降级迁移将 `'adopted'` 映射回 `'pre_existing'` 且不破坏其他行 | [ownership_migration_preserves_rows_and_downgrades_adopted](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/db/src/migration/schema/schema_v0036.rs#L53) | `Covered` |

### 决策依据

- 决策 D2，不变量 4。

## Only Owned Unshared VersionChanged Members May Be Optionally Removed

### 风险

若把 `pre_existing` 或仍被其他 Pack 引用的成员放进可选移除列表，用户一次勾选就会误删自有插件或打坏其他 Pack；若勾选移除成员未纳入 Agent 挂起、工作流影响提示或数据处置控制，会造成配置数据误删或运行中 Agent 崩溃。

### 前置状态

- Pack A 包含三类保留成员：`M1`（`managed_by_pack`、`VersionChanged`、未共享）、`M2`（`pre_existing`、`VersionChanged`、未共享）、`M3`（`managed_by_pack`、`VersionChanged`、被 Pack B 共享）。

### 触发

打开 Pack A 卸载确认弹窗，勾选移除 `M1`（并测试切换「保留配置数据」开关）后提交卸载；另外构造恶意或陈旧请求将 `M2` / `M3` 放进 `force_remove_member_ids`。

### 必须成立

- 弹窗仅当存在符合条件的 `preserve(VersionChanged)` 成员时才显示可选移除区，且列表中仅包含 `M1`，不包含 `M2` 与 `M3`。
- 弹窗按当前勾选结果展示保留与移除提示：对确认存在的最终保留成员明确提示「该成员及其提供的 Skills 将保留」；勾选 `M1` 后将其显示为待移除，取消勾选后恢复保留提示。
- 勾选 `M1` 后，工作流影响提示与 Hook `deinit` 清单动态纳入 `M1`；后端执行卸载前将 `M1` 纳入 `suspend_plugin_agent` 挂起列表，并按请求中的 `force_remove_data_disposition` 处理其数据目录。
- 后端拒绝任何包含 `M2`（`pre_existing`）或 `M3`（`SharedByOtherPack`）的 `force_remove_member_ids` 请求。

### 禁止结果

- `pre_existing` 或 `SharedByOtherPack` 成员出现在可选移除 UI 或被后端允许强制移除。
- 无可勾选成员时弹窗仍显示多余的勾选区。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 仅未共享且 `ownership ∈ {managed_by_pack, adopted}` 的 `VersionChanged` 成员可被勾选移除，且支持独立数据处置 | [pack_uninstall_forced_upgrade_preserves_requested_configuration](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8773)；[discloses and confirms only selected upgraded Hook members](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/pack-uninstall-confirm.test.tsx#L21)；缺 adopted 且 VersionChanged 的可选移除组合证据 | `Partial` |
| 后端拒绝将 `pre_existing` 或 `SharedByOtherPack` 成员放入 `force_remove_member_ids` | [pack_uninstall_forced_upgrade_preserves_requested_configuration](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8773)；[confirmation_requires_current_removal_and_hook_sets](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/pack_uninstall.rs#L418)；[shared_upgraded_skill_preserves_preexisting_relationship](https://github.com/ora-space/desktop/blob/55901c2bd76122187876bffd28ff6473fb99a839/crates/backend/src/plugin/operations/install_tests/shared_pack_regression.rs#L113) 验证生产 Pack 卸载入口拒绝强制移除共享升级成员，文件及两 Pack 日志保持不变 | `Covered` |
| 勾选 `VersionChanged` 成员时，后端挂起对应 Agent，前端动态联动工作流影响提示与按需渐进披露 | [discloses and confirms only selected upgraded Hook members](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/pack-uninstall-confirm.test.tsx#L21)；[names the workflows a Pack uninstall would break](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L3454)；缺同一勾选驱动工作流提示与后端 Agent 挂起的直接证据 | `Partial` |

### 决策依据

- 决策 D1、D4，不变量 1、2。

## Pack Uninstall Must Use Dedicated Contract With Partial Completion And Plan Conflict Re-fetch

### 风险

若卸载弹窗复用 30 秒缓存的旧计划，或中途某个成员卸载失败时直接返回 `Err` 丢弃已执行结果，用户会在 30 秒内重开弹窗时被后端计划校验反复拒绝，且已删成员的 Hook `deinit` 失败信息永久丢失。

### 前置状态

- Pack A 正在准备卸载；全局 `QueryClient` 保持 30 秒 `staleTime`。
- 场景 1：弹窗拉取计划后，后台磁盘或日志状态发生变化（如某成员被升级或新增其他 Pack 引用）。
- 场景 2：Pack A 包含成员 `M1`（成功删除）与 `M2`（物理删除失败）。

### 触发

- 场景 1：点击确认卸载提交基于旧计划的请求；或中途失败后 30 秒内再次打开 `PackUninstallConfirm`。
- 场景 2：执行独立 Pack 卸载请求，在 `M2` 处触发删除失败。
- 场景 3：打开弹窗时计划查询接口报错。
- 场景 4：提交确认时相关插件或集合包正被其他变更占用，收到 `plugin_operation_busy`。

### 必须成立

- 场景 1：后端持锁重算发现计划不一致，拒绝执行任何删除/日志修改并返回 typed 错误「计划已变化」；前端弹窗收到该 typed 错误后自动重取最新计划；打开弹窗时强制重取最新计划，不复用 30 秒旧缓存。
- 场景 2：后端维持「删一个、释放一个」（`M1` 已释放、`M2` 及根记录保留），并通过「部分完成」outcome 返回已移除成员、逐成员 `deinit` 摘要及 `failed` 成员信息，而非直接以 `Err` 丢弃前序结果；前端卸载完成后失效计划缓存，且因 `failed` 存在**不得**显示为卸载成功，必须明确呈现失败成员 `M2` 及其原因，并说明集合包仍在、可以重试。
- 场景 3：弹窗加载计划失败时展示明确错误与重试按钮，点击可重新拉取。
- 场景 4：无执行副作用，弹窗保持选择并提示稍后重试，不能按「计划已变化」自动重取。
- 单插件 `UninstallPluginRequest` 入口传入 `pack_id` 时被后端拒绝，不得绕过计划快照与 Hook 授权校验执行集合包卸载。

### 禁止结果

- 计划不一致时仍继续执行部分删除或修改日志。
- 中途失败后 30 秒内重开弹窗命中旧缓存。
- 任一成员卸载失败导致前序已执行的 `deinit` 摘要丢失。
- 响应包含 `failed` 成员时，前端仍提示卸载成功或隐瞒失败成员与原因。
- 通过旧单插件 `UninstallPluginRequest` 入口成功卸载集合包。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 后端持锁重算与用户确认快照不一致时拒绝执行并返回 typed 错误「计划已变化」，无副作用 | [confirmation_requires_current_removal_and_hook_sets](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/pack_uninstall.rs#L418)；[pack_uninstall_reports_failed_deinit_for_an_authorized_uninitialized_hook](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8573) | `Covered` |
| 单插件 `UninstallPluginRequest` 入口拒绝 `pack_id` | [pack_uninstall_forced_upgrade_preserves_requested_configuration](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8773) | `Covered` |
| 中途成员卸载失败时通过独立 Pack 卸载「部分完成」outcome 返回已移除/失败成员与逐成员 `deinit` 摘要，并保留失败成员与根日志 | [pack_uninstall_retains_deinit_report_after_later_removal_failure](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L8843)（Windows 专用）；[pack_uninstall_continues_after_directory_contention](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/crates/backend/src/plugin/operations/install_tests.rs#L1807)（Windows 专用） | `Covered` |
| 响应包含 `failed` 时前端不得显示为卸载成功，明确呈现失败成员与原因并说明集合包仍在、可重试 | [keeps failed Hook cleanup details until the user closes the global feedback](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/pack-uninstall-confirm.test.tsx#L148)；[retains the Hook restart reminder after a later member fails](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/pack-uninstall-confirm.test.tsx#L198)；覆盖部分失败提示与失败原因，缺失败成员及集合包仍可重试的直接断言 | `Partial` |
| busy 在变更副作用前返回，弹窗提示稍后重试并保留选择，不按计划冲突自动重取 | [handles %s without losing the user's confirmation dialog](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L6591)；后端 `pack_mutation_claim_covers_every_journal_member_and_shared_install` 直接拒绝重叠成员并保留目录与日志；[pack_hook_timeout_continues_without_touching_shared_hook](https://github.com/ora-space/desktop/blob/87bdd568ffe1cb03eacfddbe9eaacbb9632fa868/crates/backend/src/plugin/operations/install_tests/pack_hook_regression.rs#L241) 验证取消源 Pack 的首次卸载后可重试。源 Pack 重试进入 `deinit` 时，另一共享 Pack 的卸载请求返回 `plugin_operation_busy`，其日志及共享 Hook 可执行文件均保留，随后源 Pack 完成卸载；前端验证保持弹窗和不重取计划，缺忙碌提示与可选移除勾选保留断言 | `Partial` |
| 打开弹窗强制重取计划、卸载后失效缓存、收到「计划已变化」typed 错误自动重取、加载失败提供重试按钮 | [blocks a cached Pack uninstall plan during online refresh with no active uninstall](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1329)；[handles %s without losing the user's confirmation dialog](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L6591)；[shows a Pack uninstall plan error and keeps confirmation disabled](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1129)；缺计划加载失败点击重试与卸载后失效直接组合证据 | `Partial` |

### 决策依据

- 决策 D3、D5、D6，不变量 6、7、8、9。

## Adopted Ownership Must Show Takeover Badge Without Altering Pack Origin Attribution

### 风险

若把 `adopted` 视同 `managed_by_pack` 渲染「由集合包带入」，会把接手 Pack 错标为原始带入来源；若已装集合包区不区分 `adopted` 与 `pre_existing`，用户无法理解为何卸载该集合包时会回收该成员。

### 前置状态

- Pack B 对成员 `S1` 的所有权日志已由 `pre_existing` 移交更新为 `adopted`。

### 触发

在 Desktop 设置页查看「已安装插件」列表与「已装集合包」区。

### 必须成立

- 已安装插件列表中，`S1` **不**显示「由 Pack B 带入」来源文字（「由集合包带入」仅认 `managed_by_pack`）。
- 已装集合包区中，Pack B 下的 `S1` 显示「接管」徽标以区分 `managed_by_pack` 与 `pre_existing`。

### 禁止结果

- `adopted` 成员在已安装插件列表或子项来源中被标注为由接手 Pack 原始带入。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 已安装插件列表的「由集合包带入」来源仅认 `managed_by_pack`，忽略 `adopted` | [attributes installed plugins to the Pack that brought them in, excluding %s](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L911) | `Covered` |
| 已装集合包区对 `adopted` 成员展示「接管」徽标 | [attributes installed plugins to the Pack that brought them in, excluding %s](https://github.com/ora-space/desktop/blob/2180cff4077bcffd03205dc04caf39ec46107b8e/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L911) | `Covered` |

### 决策依据

- 决策 D2，不变量 5；继承 `20261216-contained-item-source-presentation.md` D4.1 与不变量 5。
