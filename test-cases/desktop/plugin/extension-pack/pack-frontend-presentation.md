# Extension Pack：前端呈现核心用例

对应决策：[Pack 前端呈现决策](../../../../decisions/desktop/plugin/extension-pack/20260916-pack-frontend-presentation.md)
及[安装状态与补齐决策](../../../../decisions/desktop/plugin/extension-pack/20261229-pack-install-status-and-additions.md)，固定入口规则以后者为准。

前置状态：pack 已通过所有权感知编排安装（或安装失败），宿主设置页渲染插件市场与已装
集合包列表。

## The marketplace projects pack cards with their members and an install entry

- **风险**：将编排兼容性当作安装状态会误导用户。成员清单缺失，用户无法理解集合包的内容。
- **触发**：渲染包含 pack 列表的 marketplace 发现网格。
- **必须成立**：
  - pack 卡片携带 `Pack` 徽标与成员清单（来自 `packMembers` 展示字段）；
  - 兼容性投影为可安装（安装走编排），按安装记录选择操作；
  - 隐藏成员不出现在任何卡片或成员清单中。
- **禁止结果**：仅因没有发布资产禁用集合包；隐藏成员出现在卡片上。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 兼容性投影为可安装 | `e2e/tests/plugin_marketplace.rs` `marketplace_plugin_full_lifecycle_walkthrough`（断言 `Compatible`） | Covered |
  | 成员清单与徽标渲染 | `packages/app-shell/src/features/settings/plugins-settings.test.tsx` pack 徽标与成员行断言 | Covered |
- **决策依据**：呈现决策 D1 及[安装状态与补齐决策](../../../../decisions/desktop/plugin/extension-pack/20261229-pack-install-status-and-additions.md) D1。

## Pack cards and details choose the same action from journal state

- **风险**：空缓存或异源记录可能导致误装，独立升级可能反复触发无效修复。
- **前置状态**：同一市场快照，分别准备查询中、查询失败、无匹配、可补齐、成员异常和正常日志。
- **触发**：打开卡片及详情，在查询失败后恢复服务并重试。
- **必须成立**：按 D1 顺序取首个匹配状态。查询错误覆盖旧快照，重试只读取记录。完整 ID 或规范化源不符时可安装。有更新优先于成员异常。空成员、缺失、暂时不可读或宿主不支持时提示检查。正常或仅版本变化时显示已安装。后两种状态均允许重装。
- **禁止结果**：查询未知时提供安装、重装或更新，因独立升级报警，或从市场清单重写日志。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 六种状态的优先级及卡片和详情一致性 | `packages/app-shell/src/features/settings/plugins-settings.test.tsx` 的 `restores a recorded pack on reopening settings and offers reinstall from its detail page` 与 `tops up a pack from its %s using install and clears the update after refresh (market failure: %s)` 覆盖已安装与更新入口，未逐项验证所有状态组合 | Partial |
  | 完整 ID 匹配但来源不符时仍可安装 | `packages/app-shell/src/features/settings/plugins-settings.test.tsx` 的 `ignores a pack record from another source` | Covered |
  | 失败压过缓存，重试恢复且不触发安装 | `packages/app-shell/src/features/settings/plugins-settings.test.tsx` 的 `does not offer a fresh download when pack refresh fails after installation` 和 `retries the pack query after a journal failure without installing`，未直接断言重试前后的安装调用次数 | Partial |
  | 来源关闭时仍可重试读取集合包列表 | `packages/app-shell/src/features/settings/plugins-settings.test.tsx` 的 `retries the journal without a marketplace card when its source is disabled` | Covered |
  | 独立升级不报警，空日志可重装 | `packages/app-shell/src/features/settings/plugins-settings.test.tsx` 的 `keeps independently upgraded members installed without asking for repair` 和 `allows repair of a pack with an empty journal` | Covered |
- **决策依据**：[安装状态与补齐决策](../../../../decisions/desktop/plugin/extension-pack/20261229-pack-install-status-and-additions.md) D1、不变量 1、2、4。

## Pack updates fill only applicable additions after full preflight

- **风险**：比较版本号或直接按声明差集判定，会漏报同版本新增成员或提示无法执行的更新。
- **前置状态**：同源已装集合包，同版本增加普通、隐藏或 Agent 专属成员，另有独立安装的高版本成员。
- **触发**：同步并重读缓存，分别在卡片、详情执行更新，分别模拟市场刷新成功和失败，再重启。
- **必须成立**：完整声明预检通过，且至少一个未登记成员适用并需要下载才提示更新。复用安装流程，补齐后提示消失，市场刷新失败时也不得复用过期更新标记，独立版本保留。
- **禁止结果**：仅凭版本变化、已登记成员缺失、已独立安装或本机不适用而提示更新。整包预检失败时仍提示，或缓存查询创建绑定。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 缓存与同步对同源、同版本新增、隐藏及 Agent 门控判断一致 | `crates/backend/src/plugin/operations/install_tests/pack_additions.rs` 的 `additions_follow_agent_preflight_and_survive_restart` 覆盖缓存路径，缺少同步路径对照 | Partial |
  | 整包预检拒绝、平台不适用及仅历史缺失不提示 | `crates/backend/src/plugin/operations/install_tests/pack_additions.rs` 的 `missing_journaled_member_is_repair_only` 覆盖历史缺失，尚缺整包及平台预检拒绝时市场不提示的直接断言 | Partial |
  | 独立安装不误报且保留版本 | `crates/backend/src/plugin/operations/install_tests/pack_additions.rs` 的 `additions_skip_existing_members_and_preserve_versions` | Covered |
  | 两个入口补齐后提示消失，重启保持结果 | `packages/app-shell/src/features/settings/plugins-settings.test.tsx` 的 `tops up a pack from its %s using install and clears the update after refresh (market failure: %s)` 与 `crates/backend/src/plugin/operations/install_tests/pack_additions.rs` 的 `additions_follow_agent_preflight_and_survive_restart` | Covered |
  | 读取缓存不新建源绑定 | `crates/backend/src/marketplace_sources.rs` 的 `cached_source_only_reads_existing_bindings` 验证底层查询不创建绑定，尚缺市场缓存列表入口断言 | Partial |
- **决策依据**：[安装状态与补齐决策](../../../../decisions/desktop/plugin/extension-pack/20261229-pack-install-status-and-additions.md) D2、D3、不变量 2–4。

## Pack install feedback reports members, skips, failures and rollback diagnostics

- **风险**：pack 安装若只用通用成功提示，用户无法知道哪些成员已装、哪些被跳过、是否
  发生回滚残留——回滚失败残余会成为无人认领的安装。
- **触发**：安装 pack 后观察安装反馈；分别覆盖全部成功、部分跳过、失败+回滚残留。
- **必须成立**：
  - 反馈逐成员呈现：已安装成员数、跳过的已存在成员数、失败成员及其错误码；
  - 回滚失败的残余成员作为补充诊断随原始失败一起呈现，不覆盖原始失败；
  - 反馈文案全部来自 `PackInstalled` 契约事实。
- **禁止结果**：回滚失败覆盖原始失败；反馈丢失任一桶的信息。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 逐成员反馈构造（members/skipped/failed/rollback） | `packages/app-shell/src/features/settings/plugins-settings.test.tsx` `renders structured feedback for a pack install outcome` | Covered |
- **决策依据**：呈现决策 D2、不变量 1。

## The installed-packs section presents journal members with their reconciled states

- **风险**：pack 若被伪造成 InstalledPlugin 混入单插件列表，生命周期操作（配置、更新、
  运行状态）会对不存在的包目录操作；若从当前 marketplace 推导已装 pack，registry 更新
  会污染历史关系。
- **触发**：记录存在 pack 安装时渲染已装集合包区。
- **必须成立**：
  - 已装集合包区独立于单插件已安装列表，数据来自所有权日志 + 对账投影；
  - 逐成员呈现 `ExpectedAndPresent` / `VersionChanged` / `Missing` 状态与所有权；
  - pack 不出现在单插件已安装列表中。
- **禁止结果**：pack 伪装成 InstalledPlugin；集合包区从 installed-plugin 目录取数。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 已装集合包区按日志 + 对账渲染 | `packages/app-shell/src/features/settings/plugins-settings.test.tsx` `renders the installed packs section from the ownership journal` | Covered |
- **决策依据**：呈现决策 D4、不变量 5。

## The pack uninstall confirmation presents the backend plan verbatim

- **风险**：卸载确认若由前端重算取舍，所有权边界即被破坏；呈现与执行的计划不一致会让
  用户确认一个未发生的操作。
- **触发**：对已记录 pack 发起卸载，打开确认对话框。
- **必须成立**：
  - 确认框按后端计划逐桶呈现 `remove` / `preserve`（附结构化原因）/ `already_missing`；当存在可勾选一并移除的 `preserve(VersionChanged)` 成员且用户勾选后，按当前勾选结果将该成员呈现为待移除并更新保留提示、工作流影响与 Hook 披露，不自行改动后端计算的原始归桶资格；
  - 确认后通过独立 Pack 卸载契约提交用户确认的计划快照（含待移除集合、可选移除集合与授权 Hook 集合），由后端持锁重算校验一致后执行（不再调用单插件 `uninstallPlugin(pack_id)`）。
- **禁止结果**：前端自行增删后端计算的原始归桶或开放无资格成员的可选移除；确认框呈现的最终移除/保留集合与实际执行不一致。
- **验证义务与证据**：
  | 义务 | 证据 | 状态 |
  | --- | --- | --- |
  | 勾选可选移除成员后同步更新移除/保留、工作流影响与 Hook 披露，提交独立 Pack 卸载请求的确认快照 | 尚无直接证据 | Missing |
  | 确认框逐桶呈现后端计划 | `packages/app-shell/src/features/settings/plugins-settings.test.tsx` `renders the backend plan buckets in the uninstall confirmation` | Covered |
- **决策依据**：呈现决策 D3、不变量 4，及 [Pack 卸载共享成员引用保护、`adopted` 移交、已升级成员可选移除与独立卸载契约](../../../../decisions/desktop/plugin/extension-pack/20261217-pack-uninstall-shared-protection-and-optional-removal.md) D4–D6。
