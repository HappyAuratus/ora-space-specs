---
status: approved
---

# Pack 卸载共享成员引用保护、`adopted` 移交、已升级成员可选移除与独立卸载契约

本决策在 20260916 系列 Extension Pack 决策之上，解决多集合包共享成员被误删、已独立升级的包内成员无法一步清理、以及 Pack 卸载复用单插件契约与陈旧计划缓存导致的体验与一致性缺陷：

1. **共享成员引用保护与 `adopted` 移交**：仍存在且被其他未卸载 Pack 引用的成员最高优先级保留（`SharedByOtherPack`）；待卸载 Pack 原本具备回收资格时，在释放日志的同一 SQLite 事务内按确定顺序将唯一候选 Pack 的日志行从 `pre_existing` 更新为独立取值 `adopted`（不改写 `managed_by_pack` 历史事实）。
2. **已升级成员可选一并移除**：明确披露保留成员及其 Skills 将保留，并仅对 `ownership ∈ {managed_by_pack, adopted}` 且 `VersionChanged` 且未被其他 Pack 引用的成员按需提供可选一并移除与数据处置切换。
3. **独立 Pack 卸载契约、部分完成结果与计划强重取**：Pack 卸载使用独立请求与响应契约（不向 `UninstallPluginRequest` 新增 Pack 专用字段），支持参照 `InstallOutcome::PackInstalled { failed }` 的「部分完成」outcome；请求携带用户确认快照，后端持锁重算不一致时返回 typed 错误「计划已变化」，前端打开弹窗强制重取并在收到冲突错误后自动重取。

当前状态为 `approved`：对应架构决策已达成，受影响的核心测试用例已同步登记（验证义务在代码合入前保持 `Missing`）。

承担模块：`ora-db`（`pack_installation_member` 重建表迁移与跨 Pack 移交事务）、`crates/contracts`（`PackMemberOwnership`、`PackUninstallPreservationReason`、独立 Pack 卸载请求与部分完成 outcome、typed 计划变化错误及计划 DTO）、`crates/backend`（卸载计划、引用保护、锁内计划重算与编排）、`packages/app-shell`（已装集合包区「接管」徽标、卸载确认弹窗渐进披露、部分完成失败呈现与计划缓存强制重取）。

兼容性边界：新增数据库迁移须通过重建表扩展 `pack_installation_member.ownership` 的 `CHECK` 约束；降级迁移必须将 `'adopted'` 映射回 `'pre_existing'`，避免旧版本读取整表报错。本决策不承担对旧版客户端的协议兼容，锁的粒度由[插件安装恢复 ADR D6](../registry/20261217-install-time-corrupt-package-recovery.md#d6-公开变更入口串行)定义，本契约依赖完整操作保护边界。

## 继承与修改

| 前序决策与条款 | 本决策 |
| --- | --- |
| [`0-extension-pack.md`](0-extension-pack.md) D7（只回收未被用户改变的成员）与不变量 12（仅回收 `managed_by_pack` 且 `ExpectedAndPresent`；`VersionChanged` 永远保留） | **修改**：回收资格扩展为 `ownership ∈ {managed_by_pack, adopted}` 且未被其他 Pack 引用；未共享且 `ownership ∈ {managed_by_pack, adopted}` 的 `VersionChanged` 成员允许经用户显式勾选后一并移除；仍存在的共享成员最高优先级保留 |
| [插件安装恢复 ADR](../registry/20261217-install-time-corrupt-package-recovery.md) D1、D3、D6、不变量 1、3、6 | **修改**：继承不可读与不支持版本的区分、确定缺失时零文件操作并先清理投影后释放日志，以及公开变更持锁和 busy 错误；回收资格扩展至 adopted，共享且确定缺失的有回收资格成员也执行对账清理。 |
| [`20260916-pack-installation-ownership.md`](20260916-pack-installation-ownership.md) D1（`ownership` 仅 `managed_by_pack` / `pre_existing` 两值） | **修改**：新增独立取值 `adopted` 表示在共享成员移交时接手回收资格；`managed_by_pack` 仍保持「该安装行为创建了成员」的不可改写历史语义 |
| [`20260916-pack-uninstall-ownership.md`](20260916-pack-uninstall-ownership.md) D1（`preserve` 仅 `pre_existing` / `version_changed`） | **修改**：新增最高优先级保留原因 `SharedByOtherPack`；计划 DTO 同步携带待移除成员（含可选移除成员）的 Hook 与 `deinit` 披露信息（与 Hook 卸载 ADR 协同） |
| [`20260916-pack-uninstall-ownership.md`](20260916-pack-uninstall-ownership.md) D2（成员回收复用单插件卸载链；数据处置统一沿用 pack 参数） | **修改**：Pack 卸载入口改为独立请求与响应契约；被用户勾选一并移除的 `VersionChanged` 成员支持单独指定数据处置（默认沿用 Pack 处置，可切换为 `retain`）；成员物理卸载仍复用既有单插件卸载链与 `suspend_plugin_agent` 挂起（含勾选成员） |
| [`20260916-pack-uninstall-ownership.md`](20260916-pack-uninstall-ownership.md) D3（日志逐关系释放，根记录在全部关系释放后删除） | **修改**：被删除成员严格维持「删一个、释放一个」；共享成员在满足移交条件时，将「释放当前 Pack 日志行 + 将接手 Pack 日志行更新为 `adopted`」合并在同一 SQLite 事务内原子提交 |
| [`20260916-pack-uninstall-ownership.md`](20260916-pack-uninstall-ownership.md) 不变量 2（`pre_existing` 在任何状态下保留） | **继承，不变**：`pre_existing` 成员无论版本是否漂移均严禁进入可选移除列表 |
| [`20260916-pack-uninstall-ownership.md`](20260916-pack-uninstall-ownership.md) 不变量 3（`VersionChanged` 永远保留） | **修改**：仅默认保留；未共享且 `ownership ∈ {managed_by_pack, adopted}` 的 `VersionChanged` 成员允许用户显式勾选后一并移除 |
| [`20260916-pack-frontend-presentation.md`](20260916-pack-frontend-presentation.md) D3（卸载确认按三桶呈现计划）与不变量 4（呈现的桶与后端计划一致） | **修改**：按当前勾选结果展示保留和移除提示（最终保留的成员明确提示「该成员及其提供的 Skills 将保留」，勾选移除的成员切换为待移除显示）；仅存在可勾选 `VersionChanged` 成员时渐进披露可选移除区并动态联动工作流影响与 Hook 披露；打开弹窗强制重取计划，收到「计划已变化」错误自动重取，加载失败提供重试按钮；确认后走独立 Pack 卸载契约并校验快照一致 |
| [`20260916-pack-frontend-presentation.md`](20260916-pack-frontend-presentation.md) D4（已装集合包区呈现成员状态与所有权） | **修改**：`adopted` 所有权在已装集合包区加「接管」徽标 |
| [`20261216-contained-item-source-presentation.md`](../registry/20261216-contained-item-source-presentation.md) D4.1 与不变量 5（仅 `managed_by_pack` 标注「由集合包带入」） | **继承，不变**：`adopted` 不触发「由集合包带入」来源标注，避免将接手 Pack 错标为原始带入来源 |

## 决策

### D1：保留原因按 `SharedByOtherPack > PreExisting > VersionChanged` 严格分级

计算 `pack_uninstall_plan` 时，先查询同一 `member_id` 是否仍存在于其他未卸载 Pack 的 `pack_installation_member` 记录中，先判定磁盘证据，再按以下优先级归桶：

- 有回收资格（`managed_by_pack` 或 `adopted`）的成员暂时不可读时返回带成员 ID 的可重试错误；命中 `UnsupportedResolver` 时返回带成员 ID 的版本不支持错误且不提示重试。即使被其他 Pack 引用也不归桶、不释放关系、不移交，保持目录与 Skill 投影。仅有 `pre_existing` 关系的成员沿用恢复 ADR 的非阻断保留规则。
- 有回收资格的成员确认缺失或确定无效时，含共享成员，进入 `already_missing`：刷新安装快照、清理 Skill 投影、成功后释放本 Pack 的日志行并通知；不触碰目录、不移交、不释放其他 Pack 的关系。清理失败保留当前行供重试。

1. **`SharedByOtherPack`（最高优先级）**：成员确认存在且仍被至少一个其他未卸载 Pack 的日志引用时，无论其在本 Pack 中的所有权或版本是否漂移，一律归入 `preserve(SharedByOtherPack)`，不执行物理卸载，且严禁进入可选移除列表。共享的 `pre_existing` 成员无法确认存在（缺失、不可读或版本不支持）时进入 `preserve(PreExisting)`，仅释放本 Pack 行，不执行投影清理或移交；展示应反映已知证据，不声称缺失成员仍存在。
2. **`PreExisting`（次高优先级）**：未满足上一项且 `ownership == pre_existing` 时，无论对账状态如何，一律归入 `preserve(PreExisting)`，严禁进入可选移除列表。
3. **`VersionChanged`**：仅未被其他 Pack 引用、且 `ownership ∈ {managed_by_pack, adopted}`、且对账为 `VersionChanged` 的成员归入 `preserve(VersionChanged)`，具备可选一并移除资格。
4. **`remove` / `already_missing`**：未被其他 Pack 引用、且 `ownership ∈ {managed_by_pack, adopted}` 时，`ExpectedAndPresent` 归入 `remove`，`Missing` 归入 `already_missing`。

为什么这样选：引用保护必须压过用户可选移除，否则卸载 Pack A 时勾选移除一个被 Pack B 依赖的已升级成员会直接打坏 Pack B；而 `pre_existing` 代表用户自有插件，无论版本如何变化都不能被集合包顺手移除。

### D2：引入独立所有权取值 `adopted`、安全数据库迁移、确定性接手规则与展示定案

`PackMemberOwnership` 扩展为三值：`managed_by_pack | pre_existing | adopted`。

- **语义边界**：`managed_by_pack` 维持不可改写的历史事实语义；`adopted` 表示该 Pack 原本以 `pre_existing` 复用该成员，并在拥有回收资格的另一 Pack 卸载时接手回收资格。`adopted` 在本 Pack 卸载时与 `managed_by_pack` 具备同等回收资格（未共享且 `ExpectedAndPresent` 自动回收；未共享且 `VersionChanged` 可选一并移除）。
- **数据库迁移与降级安全**：`pack_installation_member.ownership` 列在 `schema_v0014` 中定义了 `CHECK (ownership IN ('managed_by_pack', 'pre_existing'))`，不能直接写入 `'adopted'`。必须通过 SQLite 重建表迁移将 `CHECK` 约束扩展为 `('managed_by_pack', 'pre_existing', 'adopted')`；对应的降级迁移在重建旧表前必须将所有 `'adopted'` 行映射回 `'pre_existing'`，防止旧版本读取到非法枚举值导致整表报错。
- **移交前置条件与唯一接手者选择**：
  - 仅当共享成员 `S1` 在待卸载 Pack A 中满足可回收条件（`ownership ∈ {managed_by_pack, adopted}` 且对账为 `ExpectedAndPresent`）并因其他 Pack 引用转为 `SharedByOtherPack` 时触发移交；若 `S1` 在 A 中为 `pre_existing` 或已 `VersionChanged`，仅释放 A 的日志行，不触发移交。
  - 若其余引用 `S1` 的未卸载 Pack 中已存在 `managed_by_pack` 或 `adopted`，无需重复移交；
  - 否则从其余记录为 `pre_existing` 且 `version_at_install` 与当前磁盘版本一致的未卸载 Pack 中，按 **`pack_installation_member.created_at` 升序（相同时按 `pack_id` 字典序）** 选出唯一接手 Pack，将其对 `S1` 的日志行更新为 `adopted`（不改写其 `version_at_install`），其余 Pack 保持 `pre_existing` 不变。
  - 若无版本一致的候选 Pack，则不移交。因此「全部引用 Pack 卸载后不留孤儿插件」是常见路径下的结果收益，**不作为系统不变量**。
- **前端展示定案**：已安装插件列表中的「由集合包带入」来源文字仍**仅认 `managed_by_pack`**（继承 `20261216-contained-item-source-presentation.md` D4.1 和不变量 5），不把接手 Pack 错标为原始带入来源；`adopted` **仅在已装集合包区**对该成员加「接管」徽标，解释为何该 Pack 卸载时将负责回收该成员。

### D3：维持「删一个、释放一个」，原子事务仅覆盖共享成员的跨 Pack 移交

- **被删除成员**：严格维持 `20260916-pack-uninstall-ownership.md` D3 的「删一个、释放一个」——每完成一个成员的物理卸载立即删除该成员的日志行；若某成员物理卸载失败，立即停止后续成员，失败成员及其后的日志行与根 `pack_installation` 行均保留。绝不把全部成员物理卸载放进完成后的单一日志清理事务，否则中途失败后用户若独立重装了已删成员，重试卸载会按残留旧日志再次误删。
- **共享成员移交**：对需要移交所有权的共享成员 `S1`，「删除 Pack A 对 `S1` 的日志行 + 将接手 Pack B 对 `S1` 的日志行更新为 `adopted`」必须在同一个 SQLite 事务内原子提交，防止进程崩溃导致回收资格凭空丢失或出现双 `adopted`。
- **根记录**：根 `pack_installation` 行仍在全部成员日志行释放完成后删除。

### D4：严格限定范围的 `VersionChanged` 可选一并移除与动态联动

- `PackUninstallConfirm` 弹窗按当前勾选结果展示保留和移除提示：对确定存在的最终保留成员明确提示「该成员及其提供的 Skills 将保留」；对缺失或无法判定的 pre_existing 成员展示对应证据状态，不声称成员和 Skills 仍存在；勾选一并移除某 `VersionChanged` 成员后，将其显示为待移除，取消勾选后恢复保留提示。
- **按需渐进披露**：仅当计划中存在 `preserve(VersionChanged)`（经 D1 已严格限定为 `ownership ∈ {managed_by_pack, adopted}` 且未共享）成员时，才渲染「同时卸载已独立升级的集合包成员」可勾选区；无此类成员时不增加任何多余控件。
- **数据处置**：被勾选一并移除的 `VersionChanged` 成员默认沿用 Pack 卸载的数据处置，并在该勾选区提供「保留已独立升级成员的配置数据」切换开关（由独立 Pack 卸载请求显式传递），避免误删用户独立升级后调整过的配置数据。
- **动态联动**：用户勾选或取消勾选 `VersionChanged` 成员时，前端工作流卸载影响分析（`useWorkflowUninstallImpact`）的待移除列表以及 Hook `deinit` 披露清单必须同步动态更新；后端执行前调用 `suspend_plugin_agent` 必须同时挂起 `plan.remove` 与被勾选移除的 `VersionChanged` 成员。

### D5：Pack 卸载使用独立契约与「部分完成」outcome

- **独立请求契约与旧入口收口**：不再复用 `UninstallPluginRequest` 并在其中堆叠 Pack 专用字段（否则单插件卸载和 Pack 卸载各携带一组无意义字段）。改造后，单插件 `UninstallPluginRequest` 入口必须拒绝 `pack_id`，防止调用方绕过计划快照与 Hook 授权校验。新增独立的 Pack 卸载请求契约，显式携带：
  - `pack_id` 与默认 `data_disposition`；
  - `expected_remove_member_ids`（用户确认的自动移除成员集合）；
  - `force_remove_member_ids`（用户勾选一并移除的 `VersionChanged` 成员集合）及 `force_remove_data_disposition`；
  - `acknowledged_hook_member_ids`（用户确认授权执行 `deinit` 的 Hook 成员集合，见 Hook 卸载 ADR）。
- **「部分完成」响应 outcome 与前端失败呈现**：不再在任一成员卸载失败时直接返回 `Err`（否则前序已删除 Hook 成员的 `deinit` 失败或超时结果会随错误一起丢失，而包已删除、前端已无卡片可展示）。Pack 卸载响应改为参照 `InstallOutcome::PackInstalled { failed }` 的「部分完成」结构：返回 `pack_id`、已移除成员、已保留成员（含移交情况）、已缺失成员、逐成员的 Hook `deinit` 执行摘要，以及可选的 `failed`（记录中途失败的成员 ID 与错误码/原因）。当响应包含 `failed` 时，前端**不得**将其显示为卸载成功，必须明确呈现失败成员及原因，并告知用户该集合包尚未完成卸载、仍在已装集合包列表中且可排查后重试。

### D6：并发锁依赖、计划快照一致性校验与前端缓存强制重取

- **并发锁依赖**：本决策依赖[插件安装恢复 ADR](../registry/20261217-install-time-corrupt-package-recovery.md) D6 的 `Plugins` 层变更保护。细粒度准入演进时，新独立 Pack 卸载入口取得 `pack_id` 和日志全部成员（含 remove、preserve、already_missing）的完整 key 集合；锁内重读日志确认覆盖集合，覆盖计划重算、Agent 挂起、共享检查、adopted 移交、Hook 清理及日志提交。
- **后端锁内重算与 typed 冲突错误**：后端获取外层锁后基于最新磁盘与数据库状态重新计算卸载计划，并与请求携带的 `expected_remove_member_ids`、`force_remove_member_ids`（核验其仍满足未共享且 `ownership ∈ {managed_by_pack, adopted}` 且 `VersionChanged`）及 `acknowledged_hook_member_ids` 逐一核对。任一项不一致时，立即拒绝执行并返回 **typed 错误（「计划已变化」）**，不执行任何删除或日志变更。
- **前端计划缓存失效与自动重取**：全局 `QueryClient` 的 `staleTime` 为 30 秒，若计划查询不覆盖该值且卸载后不失效，中途失败后 30 秒内重开弹窗会命中陈旧缓存并被后端反复拒绝。因此规定：
  1. 打开 `PackUninstallConfirm` 弹窗时**强制重取**最新计划（不复用 30 秒旧缓存），且每次 Pack 卸载结束（无论完全成功还是部分失败）后立即失效计划查询缓存；
  2. 弹窗提交卸载后若收到后端 typed 错误「计划已变化」，自动重取最新计划并提示用户基于新计划重新确认；
  3. 收到 `plugin_operation_busy` 时保持弹窗与用户选择，提示相关变更正在进行、稍后重试；忙碌错误发生在取得执行资格前，不等同于「计划已变化」，不触发冲突自动重取。
  4. 计划查询加载失败时，弹窗内提供明确的**重试按钮**。

## 为什么不是这些替代方案

| 方案 | 否决理由 |
| --- | --- |
| 仅引用保护（`SharedByOtherPack`），不引入 `adopted` 移交 | 先装 A 再装 B，卸载 A 再卸载 B 后，共享成员永远留在系统里需手动清理；常见路径下无法完整回收 Pack 带来的成员 |
| 直接把接手 Pack B 的日志行改写为 `managed_by_pack` | 篡改了 `20260916-pack-installation-ownership.md` D1「记录安装行为历史事实」的语义，并导致来源展示把 Pack B 错标为原始带入来源 |
| 不提供 `VersionChanged` 可选一并移除（仅文字提示保留） | 用户想彻底清干净集合包时必须跳去插件管理页逐个二次卸载，体验割裂；通过严格限定范围与数据处置开关可在不触碰 `pre_existing` 底线的前提下解决 |
| 把新字段直接加进 `UninstallPluginRequest` 并沿用 `Result<UninstallPluginResponse, BackendError>` | 单插件卸载与 Pack 卸载互带无意义字段；成员中途失败直接返回 `Err` 会丢弃已执行的 Hook `deinit` 失败/超时结果 |
| 把整包卸载的全部物理删除与日志释放包在最后一次大事务里 | 中途失败后已删成员仍留在日志中，若用户期间独立重装了该成员，后续重试会按陈旧日志误删用户重装的插件 |

## 不变量

1. 共享成员不得被物理卸载或进入可选移除列表；有回收资格的共享成员确定缺失时按 already_missing 清理投影并释放本行，暂时不可读或版本不支持时阻断规划，均不移交。
2. `pre_existing` 成员在任何对账状态下均被保留，严禁进入可选移除列表。
3. `managed_by_pack` 永不因其他 Pack 卸载而被改写或伪造；接手回收资格必须记录为独立的 `adopted` 值，且仅在 `ownership ∈ {managed_by_pack, adopted}` 且 `ExpectedAndPresent` 的待卸载 Pack 释放共享成员时触发。
4. 同一共享成员的「释放当前 Pack 日志行 + 更新唯一接手 Pack 为 `adopted`」必须在同一 SQLite 事务内原子完成；降级迁移必须将 `'adopted'` 映射回 `'pre_existing'`。
5. 已安装插件列表的「由集合包带入」来源文字仅认 `managed_by_pack`；`adopted` 仅在已装集合包区以「接管」徽标区分呈现。
6. 被删除成员严格维持「删一个、释放一个」；失败成员保留日志行与根记录。
7. Pack 卸载使用独立请求与响应契约，单插件 `UninstallPluginRequest` 入口拒绝 `pack_id`；中途成员卸载失败时，前序已执行的逐成员 Hook `deinit` 结果仍随「部分完成」outcome 返回，不被丢弃；当响应包含 `failed` 时，前端不得显示为卸载成功，必须指出失败成员与原因，并说明集合包仍在、可以重试。
8. 后端持锁重算的待移除集合、可选移除成员资格或需授权 Hook 集合与用户确认快照不一致时，必须拒绝执行并返回 typed 错误「计划已变化」，不产生任何磁盘或日志副作用。
9. 打开 `PackUninstallConfirm` 弹窗时必须强制重取最新计划；收到「计划已变化」typed 错误时自动重取；加载失败时提供重试入口；busy 提示稍后重试，与计划变化区分。

## 本决策未解决的问题

- **细粒度插件/集合包锁与前端按钮互斥**：锁准入实现与前端 `usePluginOperationStore` 互斥由[插件安装恢复 ADR](../registry/20261217-install-time-corrupt-package-recovery.md) D6 维护，本决策遵循其完整持锁范围。
- **技能页「查看来源插件」对隐藏/本地导入/源已移除插件的跳转落空**：属于 `20261127-plugin-origin-presentation.md` D5.2 的实现缺陷，另行修复。
- **Windows 文件占用导致的 `rename` 退避重试与占用错误码**：留给专门的 Windows 卸载鲁棒性任务。

## 落地顺序

1. **存储与契约层**：新增 `pack_installation_member` 重建表迁移（含 `'adopted'` 升降级测试）；扩展 `PackMemberOwnership`、`PackUninstallPreservationReason`、计划 DTO、独立 Pack 卸载请求与「部分完成」outcome 及 typed「计划已变化」错误并重新生成前端 TS 类型。完成条件：迁移升降级与契约序列化单测通过。
2. **后端编排与校验层**：实现共享成员引用保护与 `adopted` 唯一接手者原子事务、锁内计划重算与快照一致性校验、旧单插件卸载入口拒绝 `pack_id`、`VersionChanged` 可选一并移除（含独立数据处置与 `suspend_plugin_agent` 挂起）及「部分完成」结果组装。完成条件：覆盖全部新不变量的后端集成测试通过。
3. **前端弹窗与呈现层**：已装集合包区加「接管」徽标、保持「由集合包带入」仅认 `managed_by_pack`；改造 `PackUninstallConfirm` 强制重取、加载失败重试、按当前勾选动态更新保留/移除提示、渐进披露可选移除区与联动、「计划已变化」自动重取，以及部分完成 `failed` 呈现（不得显示为卸载成功，展示失败成员与原因并提示集合包仍在可重试）。完成条件：前端组件测试与端到端行为验证通过。

## 核心测试用例

- [Shared Member Must Be Preserved And Adopted Ownership Handed Off Atomically](../../../../test-cases/desktop/plugin/extension-pack/pack-uninstall-shared-and-optional-removal.md#shared-member-must-be-preserved-and-adopted-ownership-handed-off-atomically)
- [Ownership Migration Must Preserve Existing Rows And Downgrade Adopted Safely](../../../../test-cases/desktop/plugin/extension-pack/pack-uninstall-shared-and-optional-removal.md#ownership-migration-must-preserve-existing-rows-and-downgrade-adopted-safely)
- [Only Owned Unshared VersionChanged Members May Be Optionally Removed](../../../../test-cases/desktop/plugin/extension-pack/pack-uninstall-shared-and-optional-removal.md#only-owned-unshared-versionchanged-members-may-be-optionally-removed)
- [Pack Uninstall Must Use Dedicated Contract With Partial Completion And Plan Conflict Re-fetch](../../../../test-cases/desktop/plugin/extension-pack/pack-uninstall-shared-and-optional-removal.md#pack-uninstall-must-use-dedicated-contract-with-partial-completion-and-plan-conflict-re-fetch)
- [Adopted Ownership Must Show Takeover Badge Without Altering Pack Origin Attribution](../../../../test-cases/desktop/plugin/extension-pack/pack-uninstall-shared-and-optional-removal.md#adopted-ownership-must-show-takeover-badge-without-altering-pack-origin-attribution)
