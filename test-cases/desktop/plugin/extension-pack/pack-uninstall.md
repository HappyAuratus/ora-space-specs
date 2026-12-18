# Extension Pack：所有权感知卸载核心用例

对应决策：[Pack 卸载所有权决策](../../../../decisions/desktop/plugin/extension-pack/20260916-pack-uninstall-ownership.md)
的不变量 1–7。

前置状态：pack 已安装且所有权日志已记录；对账反映安装树的当前事实。

## Packing uninstall removes managed members and clears the journal

- **风险**：卸载若不按所有权回收，要么删除用户资产，要么留下孤儿包目录与失效日志。
- **触发**：对包含两个 managed 成员的 pack（均为 `ExpectedAndPresent`）执行 pack 卸载。
- **必须成立**：
  - 两个成员的包目录均被删除；
  - 卸载响应携带 pack 的 canonical id；
  - 所有权日志（根记录与成员关系）全部清除。
- **禁止结果**：任一成员目录残留；日志行或根记录残留。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 两个 managed 成员被删除且日志清空 | `crates/backend/src/plugin/operations/install_tests.rs` `pack_uninstall_removes_every_managed_member_and_clears_the_journal` | Covered |
- **决策依据**：卸载决策 D1、D2、D3。

## A pre-existing member survives the pack uninstall

- **风险**：`pre_existing` 成员若被 pack 卸载回收，用户在 pack 之前安装的插件将被破坏。
- **触发**：预安装一个成员后安装 pack，再按默认选择执行 pack 卸载。
- **必须成立**：
  - 预安装成员的包目录保持原版本不变；
  - managed 成员正常移除；
  - 关系释放后日志清空。
- **禁止结果**：预安装成员被删除或版本被改动。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 预装成员保留、managed 成员移除、日志清空 | `crates/backend/src/plugin/operations/install_tests.rs` `pack_uninstall_preserves_a_pre_existing_member` | Covered |
- **决策依据**：卸载决策 D2、不变量 2。

## An independently upgraded managed member survives the pack uninstall

- **风险**：`managed_by_pack` 成员被用户独立升级后若仍被回收，用户主动选择的版本将被
  降级删除。
- **触发**：pack 安装后独立升级一个成员到新版本，再按默认选择执行 pack 卸载。
- **必须成立**：
  - 升级后的成员包目录默认保持不变（分类为 `VersionChanged` → 保留）；未共享且具备回收资格时，允许用户显式勾选一并移除；
  - 未漂移的 managed 成员正常移除；
  - 日志清空。
- **禁止结果**：未经用户显式勾选即删除独立升级的成员，或将其降级。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 默认不勾选时升级成员保留、未漂移成员移除、日志清空 | `crates/backend/src/plugin/operations/install_tests.rs` `pack_uninstall_preserves_an_independently_upgraded_member` | Covered |
- **决策依据**：对账决策 D2 的边界在卸载中的落地、卸载决策不变量 3，以及[共享保护与可选移除 ADR](../../../../decisions/desktop/plugin/extension-pack/20261217-pack-uninstall-shared-protection-and-optional-removal.md) D4。

## An already-missing managed member does not fail the uninstall

- **风险**：成员已被外部删除时，若卸载对其报错或重装，pack 卸载将无法完成。
- **触发**：安装 pack 后外部删除一个成员的包目录，再按默认选择执行 pack 卸载。
- **必须成立**：
  - 缺失成员不产生文件操作，关系直接释放；
  - 其余成员照常移除，卸载成功完成。
- **禁止结果**：缺失成员导致卸载失败；缺失成员触发重装。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 缺失成员不阻塞卸载且关系释放 | `crates/backend/src/plugin/operations/install_tests.rs` `pack_uninstall_completes_when_a_managed_member_is_already_missing` | Covered |
- **决策依据**：卸载决策 D1（already_missing 桶）、不变量 4。

## A mixed pack removes only the eligible member

- **风险**：混合场景下若计划或执行错位，preserve 桶可能被误删，remove 桶可能被误留。
- **触发**：pack 同时含 `managed + ExpectedAndPresent`、`pre_existing`、
  `managed + VersionChanged` 三种成员，执行 pack 卸载。
- **必须成立**：
  - 仅 managed 且未漂移的成员被移除；
  - 预装成员与独立升级成员全部保留；
  - 日志清空。
- **禁止结果**：任何桶错位导致的误删或误留。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 三成员混合场景只移除 eligible 成员 | `crates/backend/src/plugin/operations/install_tests.rs` `pack_uninstall_removes_only_the_eligible_member_in_a_mixed_pack` | Covered |
- **决策依据**：卸载决策 D1、不变量 2、3。

## A failed member uninstall keeps the journal and a retry completes

- **风险**：成员卸载中途失败若清空日志，剩余关系的历史事实丢失；若继续处理后续成员，
  失败定位与重试语义都会模糊。目录短暂占用也可能造成不必要的半卸载，旧计划可能误导用户再次确认。
- **触发**：在 Windows 单插件卸载中持有日志文件句柄，分别覆盖短时释放与持续占用；另安装包含三个可回收成员的集合包，使卸载顺序中的第二个成员因日志目录持续占用而失败，观察后续成员未被处理，解除占用后再次卸载。前端覆盖失败后在线重取挂起、恢复刷新或因断网暂停的情况，并独立验证无在途卸载时的缓存计划刷新。
- **必须成立**：
  - Windows 暂存目录重命名遇到短暂占用时有界退避，句柄及时释放即可继续完成卸载；持续占用时有界返回并回滚失败成员已经暂存的目录；
  - 首个成员在失败前已被移除并保持移除，失败成员的包、日志目录、所有权关系及 pack 根记录保留；失败即停止，后续可回收成员保持原状；
  - 实际暂存 rename 持续占用时，部分完成 outcome 的 `failed` 携带失败成员及 `plugin_uninstall_directory_occupied` 错误码，保留路径及底层 OS 错误的诊断链；其他暂存错误保持原分类；
  - 解除占用后，重试基于存活日志重新生成计划，只处理剩余成员，最终移除剩余包和日志目录并清空所有权日志；
  - 前端说明占用及从断点继续的办法，失败后刷新剩余成员计划；计划刷新或暂停时禁止确认，暂停时明确提示等待网络恢复。
- **禁止结果**：失败时删除根记录；失败成员留下半删除的目录；重试从头重装已移除的成员；在旧计划尚未刷新时再次确认卸载。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | Windows 短暂占用自动重试，持续占用有界失败且完整回滚 | [真实 Windows 生命周期测试](https://github.com/ora-space/desktop/blob/06f59023a3e9243c185c6a8b1b76e2d399008d7d/crates/plugin-lifecycle/src/log_directory_tests.rs#L66) `delete_uninstall_fails_and_rolls_back_while_the_log_is_open`、`delete_uninstall_retries_a_transient_log_handle` | Covered |
  | 部分完成 outcome 的 `failed` 携带失败成员及专用公开错误码，诊断链保留日志路径和底层 OS 错误；普通暂存失败维持原类别 | [错误分类测试](https://github.com/ora-space/desktop/blob/06f59023a3e9243c185c6a8b1b76e2d399008d7d/crates/backend/src/error.rs#L620) `maps_uninstall_staging_contention`、[真实 Windows 集合包测试](https://github.com/ora-space/desktop/blob/06f59023a3e9243c185c6a8b1b76e2d399008d7d/crates/backend/src/plugin/operations/install_tests.rs#L1747) `pack_uninstall_continues_after_directory_contention`（现有测试验证旧错误返回，独立 Pack outcome 实现后需替换为直接证据） | Partial |
  | 集合包部分完成 outcome 的 `failed` 包含失败成员 ID | [集合包占用回归](https://github.com/ora-space/desktop/blob/be2b7e47d86c7dbfc936c7cf9b6e781edc143631/crates/backend/src/plugin/operations/install_tests.rs#L1779) `pack_uninstall_continues_after_directory_contention`（仅 Windows，断言旧外层诊断包含失败的中间成员 ID；独立 Pack outcome 实现后需替换为直接断言 `failed` 的证据） | Partial |
  | 失败保留日志和根记录，首成员保持移除，解除占用后只清理剩余成员与日志 | 同一真实 Windows 集合包测试 `pack_uninstall_continues_after_directory_contention` | Covered |
  | 成员卸载失败后立即停止，后续可回收成员的包和所有权关系保持原状 | [同一三成员占用回归](https://github.com/ora-space/desktop/blob/be2b7e47d86c7dbfc936c7cf9b6e781edc143631/crates/backend/src/plugin/operations/install_tests.rs#L1779) `pack_uninstall_continues_after_directory_contention`（仅 Windows；中间成员失败时整份剩余账本、第三成员包目录和日志内容保持，解除占用后续跑清空） | Covered |
  | 前端展示占用和恢复提示，刷新剩余成员计划；断网阻止确认并提示原因，恢复后可继续卸载 | [前端操作回归](https://github.com/ora-space/desktop/blob/06f59023a3e9243c185c6a8b1b76e2d399008d7d/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1053) `reports a Pack uninstall failure and refreshes the retry plan (offline: %s)` 的在线与断网输入 | Covered |
  | 卸载失败后在线刷新期间，即使仍显示旧计划也禁止确认 | [独立确认组件回归](https://github.com/ora-space/desktop/blob/be2b7e47d86c7dbfc936c7cf9b6e781edc143631/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1219) `blocks a cached Pack uninstall plan during online refresh with no active uninstall`（`busy=false` 且无在途 mutation，旧计划请求重取挂起时按钮禁用，刷新后只呈现剩余成员）；另有[半卸载后的在线及断网操作回归](https://github.com/ora-space/desktop/blob/be2b7e47d86c7dbfc936c7cf9b6e781edc143631/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1084) | Covered |
- **决策依据**：卸载决策 D2、D3、不变量 5、6；[Pack 前端呈现决策](../../../../decisions/desktop/plugin/extension-pack/20260916-pack-frontend-presentation.md) D3、不变量 4；[共享保护与可选移除 ADR](../../../../decisions/desktop/plugin/extension-pack/20261217-pack-uninstall-shared-protection-and-optional-removal.md) D5。

## An already-missing managed member is reconciled before notification

- **风险**：当 `managed_by_pack` 成员已被外部删除、留下空 `<ns>/<name>` 目录或因清单确定无效无法被发现时，若 `already_missing` 分支只删日志而不刷新快照、不清理 Skill 投影或不发通知，技能页会残留无法删除的孤儿 Skill；若触碰磁盘目录又会违背不变量 4。
- **触发**：构造集合包中 `managed_by_pack` 成员的磁盘目录缺失、空 `<ns>/<name>` 目录或确定无效清单，数据库仍存在其 Skill 投影；生成卸载计划并执行集合包卸载。另注入投影清理失败，解除故障后重试。
- **必须成立**：
  - 上述状态均进入 `already_missing`；
  - 执行阶段刷新安装快照并清理成员 Skill 投影，两项均成功后释放日志行，再发布 `plugin_status_changed`；
  - 投影清理失败时保留成员日志行并停止卸载。如果快照已变化，投影清理尝试结束后仍发布通知。重试时可从该日志行重新定位并清理残留投影；
  - 成功清理后，接到通知的窗口重查已安装列表与技能列表时，该成员及 Skill 已移除；投影清理失败时仅要求发布快照变化通知，Skill 投影可保留至重试；
  - 确定无效的磁盘目录仍保持原状（零文件操作）。
- **禁止结果**：成功清理或重试完成后仍残留可见 Skill；先发布 `plugin_status_changed` 后清理投影或刷新快照；在 `already_missing` 分支移动或删除坏成员目录。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 缺失、空目录与确定无效成员进入 `already_missing` 并零文件操作 | `crates/backend/src/plugin/operations/install_tests.rs` `pack_uninstall_completes_when_a_managed_member_is_already_missing`、`pack_uninstall_distinguishes_unsupported_from_confirmed_invalid`；空目录缺少直接测试 | Partial |
  | 投影失败保留关系并停止，快照变化时仍发通知，重试成功清理投影并释放关系 | `crates/backend/src/plugin/operations/install_tests.rs` `pack_uninstall_completes_when_a_managed_member_is_already_missing`；失败通知顺序尚缺直接证据 | Partial |
  | 释放关系前刷新快照并清理 Skill 投影，完成后发布 `plugin_status_changed` 且公开查询读到新状态 | `crates/backend/src/plugin/operations/install_tests.rs` `pack_uninstall_completes_when_a_managed_member_is_already_missing`；公开查询收敛已验证，跨窗口通知顺序待验证 | Partial |
- **决策依据**：[插件安装恢复 ADR](../../../../decisions/desktop/plugin/registry/20261217-install-time-corrupt-package-recovery.md) D1、D3、不变量 3；卸载决策不变量 4。

## An unreadable or unsupported-resolver managed member blocks uninstall planning without cleanup

- **风险**：当持有回收资格的成员因权限拒绝/共享冲突等非 `NotFound` I/O 错误暂时不可读，或清单 `resolver` 高于当前宿主版本（`UnsupportedResolver`）时，若错误归入 `already_missing` 会静默清掉用户 Skill 投影和日志；若不报错又会导致日志与集合包根记录卡死无法释放。
- **触发**：分别对 `managed_by_pack` 与 `pre_existing` 成员构造不可读（覆盖清单、`assets/`、`SKILL.md` 与 Hook 路径/元数据访问错误）以及 `UnsupportedResolver`，请求集合包卸载计划和执行卸载，并测试解除占用后重试。
- **必须成立**：
  - 持有回收资格的成员不可读时，计划与卸载返回可重试错误并附带成员 ID；原目录、投影和日志保持原样；解除占用后按可判定版本重新规划；
  - 持有回收资格的成员命中 `UnsupportedResolver` 时，计划与卸载失败并附带成员 ID 说明宿主版本不支持，**不提示「重试」**；原目录、投影和日志保持原样；
  - `pre_existing` 成员在不可读或 `UnsupportedResolver` 时仍被保留，不阻断集合包卸载。
- **禁止结果**：将不可读或 `UnsupportedResolver` 归入 `already_missing`、静默释放关系或清投影；对 `UnsupportedResolver` 给出可重试提示；因 `pre_existing` 成员不可读或版本不支持而阻断集合包卸载。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 持有回收资格的成员不可读时返回带成员 ID 的可重试错误且无副作用，解除后可重试 | `crates/backend/src/plugin/operations/install_tests.rs` `pack_uninstall_retries_after_a_member_manifest_becomes_readable`（Windows，清单共享冲突；其他贡献读取边界待验证） | Partial |
  | 持有回收资格的成员命中 `UnsupportedResolver` 时返回带成员 ID 的版本不支持错误（不提示重试）且无副作用 | `crates/backend/src/plugin/operations/install_tests.rs` `pack_uninstall_distinguishes_unsupported_from_confirmed_invalid`；`packages/app-shell/src/i18n/contract-error.test.ts` `covers every generated public code in Chinese and English with valid interpolation`；未直接断言错误参数及不提示重试 | Partial |
  | `pre_existing` 成员不可读或 `UnsupportedResolver` 不阻断集合包卸载 | 尚无直接证据 | Missing |
- **决策依据**：[插件安装恢复 ADR](../../../../decisions/desktop/plugin/registry/20261217-install-time-corrupt-package-recovery.md) D1、D3、不变量 1。

## Explicit uninstall clears orphaned skills before notification

- **风险**：当插件未进入内存快照、或快照命中但磁盘 `<ns>/<name>` 已被外部删除/为空目录、或包目录长期不可读/命中 `UnsupportedResolver` 时，若显式单插件卸载直接报 `PluginNotFound` / `UninstallStaging` 或被不可读/`UnsupportedResolver` 拒绝，用户将失去唯一的人工清理出口；若先发通知再清 Skill 投影，或持 `operation` 锁调用全量 `scan_plugins`，会造成旧投影闪回或自锁。
- **触发**：在快照未命中（有磁盘残骸或仅剩投影）、快照命中但安装根为 `NotFound`/空目录、以及目录不可读/`UnsupportedResolver` 等情形下，从技能页或插件 API 发起显式单插件卸载（覆盖 `Retain` 与 `Delete`），并注入 `remove_plugin_skills` 失败。
- **必须成立**：
  - 显式单插件卸载不受不可读判定与 `UnsupportedResolver` 判定阻断；
  - 无论快照是否命中、安装根是否已缺失/为空目录，均不报 `PluginNotFound` 或 `UninstallStaging`，按 `data_disposition` 处理残骸与私有数据/日志，刷新快照（不因持 `operation` 锁调全量 `scan_plugins` 自锁）并清理残留 Skill 投影；
  - `plugin_status_changed` 在 `remove_plugin_skills` 尝试完成后发布；即使 `remove_plugin_skills` 返回错误，也在返回错误前发布该事件。
- **禁止结果**：因快照未命中报 `PluginNotFound`；因目录外部缺失报 `UninstallStaging`；被不可读或 `UnsupportedResolver` 阻断显式卸载；在投影清理前发出通知或投影清理失败时漏发通知；刷新快照自锁。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 快照未命中与快照命中但目录已缺失/空目录时显式卸载均能按 `data_disposition` 完成清理并刷新快照 | `crates/plugin-lifecycle/src/log_directory_tests.rs` `uninstall_reconciles_an_externally_removed_package`；空目录和 Backend 孤儿投影入口仍待验证 | Partial |
  | 显式单插件卸载不受不可读与 `UnsupportedResolver` 阻断 | 尚无直接证据 | Missing |
  | `plugin_status_changed` 在 `remove_plugin_skills` 尝试后发布，清理失败时仍发布且不自锁 | `crates/plugin-lifecycle/src/tests.rs` `uninstalls_running_plugin_after_stopping_it`；失败时通知尚缺直接证据 | Partial |
- **决策依据**：[插件安装恢复 ADR](../../../../decisions/desktop/plugin/registry/20261217-install-time-corrupt-package-recovery.md) D3、不变量 5。
