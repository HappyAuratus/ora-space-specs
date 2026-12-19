---
status: implemented
---

# Pack 安装对已跳过的市场 Workflow 成员做周期内补导入，不复活已删副本

Desktop 从市场安装 Pack 且没有失败回滚（`failed.is_none()`）时，本次新装的
`InstallOutcome::PackInstalled.members` 照旧按 `MarketplaceImportOperation::Install` 处理工作流文档、开启新安装
周期；`InstallOutcome::PackInstalled.skipped` 中属于市场来源的 `kind = "workflow"` 成员改为按周期内
`MarketplaceImportOperation::Retry` 重判：没有来源记录或此前失败未落终态的路径补导入，`conflict_skipped` 按
当前存活工作流重判，副本存活保持 `SkippedProcessed`，用户已删除的副本保持 `SkippedDeletedCopy`、绝不复活。
前端对 `skipped` 成员的结果只在产生 `Imported` / `SkippedConflict` / `Failed` 时并入现有安装导入报告与
warning Toast；只产生 `SkippedProcessed` 时保持静默；没有任何新导入且只剩 `SkippedDeletedCopy` 时在成功
提示中明确说明恢复方法。影响面限于 Desktop 市场 Pack 安装的 Workflow 文档导入与设置界面呈现。

本决策为 `implemented`。D1、D2 与不变量 1–9 已随 [desktop#968](https://github.com/ora-space/desktop/pull/968)（合并提交 [`f64477bf`](https://github.com/ora-space/desktop/commit/f64477bf8d3d79f38c5d0cfa94cda99d945cafb5)）在 Desktop 落地，双语的 workflow 插件包文档同步补写了 Pack 跳过成员重判的说明，其非 UTF-8 `failed` 措辞与本地 `.orax` 导入在非 `InvalidData` 读取错误下整次失败的回归用例已由 [desktop#1008](https://github.com/ora-space/desktop/pull/1008)（合并提交 [`12ce01a6`](https://github.com/ora-space/desktop/commit/12ce01a67419c650cfb77615f5c14b4f5d178934)）补齐（见 D1）；核心用例见[Workflow 插件包与文档导入](../../../../../test-cases/desktop/plugin/category/workflow/workflow-package-and-import.md)。
范围包括 Desktop 后端的 Pack 安装与市场工作流导入，以及设置界面的 Pack 安装结果呈现；不改写 Pack 的成员
安装、跳过与回滚语义，也不改变单插件安装、升级、卡片重试、卸载和本地 `.orax` 导入的行为。Cloud 沿用自己的
[资产导入规则](../../../../cloud/plugin-marketplace/20261016-workflow-plugin-assets.md)。
现有 `workflow_document_imports` 来源记录直接适用，无需迁移、启动扫描或按名称回填；跨版本遗留的无记录
路径只在用户再次安装 Pack 时按本文补导入。本决策不承担 `InstalledPacksSection` 成员列表跳转
`PluginManager` 的交互补齐。导入结果的宿主日志记录已由现有宿主日志能力提供，本决策不改变其字段、级别与
脱敏规则，只要求被跳过成员的补导结果同样进入该日志（见 D1）。

## 背景

本决策之前，Pack 安装只为本次实际安装成功的 `members` 采集工作流文档；已经在装的成员进入 `skipped`，本次
不读取其文档。这留下两类用户可见的缺口：

- **跨版本遗留**：用户在尚无 `workflow_document_imports` 来源表的旧版本装过含 workflow 成员的 Pack，
  升级后回到市场反复点击 Pack「安装」，成员都已安装、全部返回 `skipped`，工作流零导入，前端仍弹出
  绿色成功提示。
- **新版本内的恢复缺口**：首次安装 Pack 时，成员文档可能因同名冲突记为 `conflict_skipped`，或因单文档
  读取、解析失败而没有终态记录；用户清理同名工作流或修复条件后，直觉是回到市场再点一次 Pack「安装」，
  但全员 `skipped` 时补导不会发生。

在本决策之前，补导入口只有已安装成员卡片上的「重试导入未导入的文档」，而 Pack 详情页的成员列表不可点击，用户
必须理解 Pack 与成员插件是两个安装单位才能找到入口。前置修复已经把非 UTF-8 文档降为单文档 `Failed`、
可重试，不再因一份内容损坏的文档让整次 Pack 安装失败；因此把文档扫描范围扩大到 `skipped` 成员不会因
**内容错误**连坐，但真正的 IO 读取错误仍沿用既有内部错误边界（见 D1 与「风险与兼容性」）。

## 继承与修改

| 前序约定 | 本文处理 |
| --- | --- |
| [Workflow 插件类别根决策](0-workflow-package-format.md) D2–D6：固定浅层文档布局、发现阶段不解析文档、逐文档独立创建并发布首个快照、副本是用户数据、`workflows.namespace` 恒为 `local` | 继承，不变：补导只读取 `skipped` 成员已安装包内的 `assets/workflows/*.json`，按同一套解析、发布与来源规则处理 |
| [Extension Pack 根决策](../../extension-pack/0-extension-pack.md) D5–D7：成员在 pack 所属源内解析；已安装任意版本的成员跳过、不下载不升级、既有版本不变；成员安装失败回滚本次创建的成员；pack 与成员所有权分开持久化（[Pack 安装所有权决策](../../extension-pack/20260916-pack-installation-ownership.md)） | 继承，不变：`skipped` 成员仍不重新下载、不改变既有版本，Pack 安装的成员跳过、回滚与所有权记录语义不变；本决策只在 Pack 安装成功且未失败回滚后，对其 Workflow 文档执行补导入 |
| [市场工作流导入](20261109-marketplace-workflow-import.md) D1：Pack 按 `InstallOutcome::PackInstalled.members` 的成员各自身份处理文档，未成功安装的成员不创建副本；升级只增不改、一份文档失败不阻断其余文档 | **修改**：Pack 安装未失败回滚时，除 `members` 照旧按 `Install` 处理外，`skipped` 中市场来源的 Workflow 成员按其自身身份按周期内 `Retry` 补导入；安装失败回滚时不补导；`local/` 命名空间严格排除（本文 D1） |
| 同上 D2：来源键由 canonical Plugin ID 与包内路径构成，终态记录跨版本、卸载重装和用户删除保留 | 继承，不变：补导沿用同一来源键、无终态记录的失败可重试、已删除副本记录保留与不按名称推断来源（本文 D1） |
| 同上 D3：显式重试与升级使用同一套来源判定，副本、首个已发布快照与来源记录以读到的前状态为条件原子提交 | 继承，不变：Pack 的 `skipped` 成员补导直接复用 `MarketplaceImportOperation::Retry` 的判定与提交规则，不另写一套判定（本文 D1） |
| 同上 D4（经 `20261124` D3 修改后）：安装与重试的逐文档结果、导入报告弹窗、未交付非成功样式 | **修改**：`skipped` 成员的文档结果并入同一 `InstallPluginResponse.workflows`；其 `SkippedProcessed` 保持静默，`Imported` / `SkippedConflict` / `Failed` 按现有安装报告与 warning Toast 规则呈现；无新导入且只剩 `SkippedDeletedCopy` 时改用「卸载对应成员再重装」的明确提示（本文 D2） |
| [市场工作流冲突恢复](20261124-marketplace-workflow-conflict-recovery.md) D1：安装周期划分——Pack 仅 `InstallOutcome::PackInstalled.members` 中本次实际安装成功的 Workflow 成员进入新周期；按前状态、当前存活与同名状态判定结果的表格 | **修改**：Pack 成功安装时，`skipped` 中市场来源的 Workflow 成员不进入新周期，改按周期内 `Retry` 判定：无记录补导入；`conflict_skipped` 按当前存活工作流重判，冲突已清则导入、仍冲突返回 `SkippedConflict`；`imported` 且副本存活返回 `SkippedProcessed`；`imported` 且副本已删除返回 `SkippedDeletedCopy`、绝不复活。`members` 继续走 `Install` 并开启新周期（本文 D1） |
| 同上 D2：来源转换以读到的前状态为条件、并发重判与并发同名回滚为 `SkippedConflict` | 继承，不变：`skipped` 成员补导由同一 `Retry` 处理器逐文档执行，条件写入、重判上限与原子提交继续适用（本文 D1） |
| 同上 D3：安装/卡片重试任意 `SkippedConflict` 打开「未导入」报告弹窗，含 `Imported` / `Failed` 打开报告，未交付非成功样式，已删除副本中性呈现及恢复文案 | **修改**：Pack 安装中 `skipped` 成员的结果并入同一规则：`Imported` / `Failed` / `SkippedConflict` 按安装触发（`install`）规则参加报告与 warning Toast，已知冲突标记只按前状态计算、不改变安装触发打开报告的规则；其 `SkippedProcessed` 静默；其 `SkippedDeletedCopy` 不单独打开报告、不改变成功样式，全员跳过且只剩已删副本时改用明确的恢复提示（本文 D2） |
| 同上不变量 1–5 | 20261124 不变量 1、2、4 继承，不变；不变量 3 的升级/卡片重试部分继承，不变，其「成功市场安装按当前存活状态决定是否重新尝试」的 Pack 判定由本文不变量 2、4 修改；不变量 5 继承，不变（安装触发的报告规则见该文 D3，本决策 D2 沿用） |
| [工作流 Skill 绑定改存 Catalog ID](20261126-workflow-skill-binding-by-catalog-id.md) D1–D4：编辑器新绑定写 Catalog ID、依赖报告与卸载检查按运行时解析判定、导出写 `plugin:` 形式并互认参数 | 继承，不变：本决策不改工作流图、Skill 绑定、依赖报告判定与卸载检查；被跳过成员的导入报告继续使用该文的 Skill 判定与处理入口 |

## 决策

### D1：Pack 安装未失败回滚时，`skipped` 市场 Workflow 成员走周期内 `Retry`

**触发与分区。** 依据 `InstallOutcome::PackInstalled { members, skipped, failed }` 分区处理：

1. `failed.is_none()` 时：
   - `members`（本次新装成员）照旧走 `MarketplaceImportOperation::Install`，开启新的安装周期；
   - `skipped` 中属于市场来源的 `kind = "workflow"` 成员走 `MarketplaceImportOperation::Retry`，不开启新周期。
2. `failed.is_some()`（成员安装失败、Pack 安装已回滚）时：不扫描 `skipped` 成员的文档，不做任何补导；
   `members` 的既有处理保持不变（含回滚未完成而保留的残留成员也不借失败安装触发跳过成员的补导）。

**处理资格。** 只处理同时满足以下条件的 `skipped` 成员：

- 已安装包清单的 `kind = "workflow"`；非 workflow 成员不产生文档结果。
- 成员的 canonical Plugin ID 绑定市场源命名空间：`official` 是保留命名空间，其余市场源命名空间由源
  canonical URL 派生；仅严格排除保留的 `local` 命名空间（不能按保留命名空间集合整体排除，否则会误伤
  `official` 源）。本地 `.orax` 导入的插件位于 `local/` 命名空间、不写 `workflow_document_imports`；即使它
  出现在 `skipped` 中也不读取文档、不补导、不写来源记录。本地导入继续沿用显式逐文档导入与同名失败规则。

每个被判定文档的来源身份是成员自己的 canonical Plugin ID 与包内路径，来源键
`(source_namespace, identifier, document_path)` 不变；不能用 Pack 身份替代成员身份。成员间、文档间彼此
独立：一份文档的内容或导入失败（`Failed`）不阻断同成员其他文档或其他成员，也不让已成功的 Pack 安装失败
或回滚成员；真正的 IO 读取错误按下面的内部错误边界处理。

**`Retry` 判定结果。** 判定的来源记录与前状态语义与卡片重试、升级使用的 `Retry` 完全相同：

| 前状态（来源记录 + 当前副本） | 补导结果 | 来源记录变化 |
| --- | --- | --- |
| 无记录（旧版遗留或此前失败未落终态） | 尝试导入：成功返回 `Imported`；同名冲突返回 `SkippedConflict`（携带当前阻塞工作流名，`known_conflict = false`）；其他失败返回 `Failed` | 成功写 `imported`；同名写 `conflict_skipped`；其他失败不写终态记录，仍可重试 |
| `conflict_skipped` | 先解析内容、再按当前存活工作流重判：冲突已清除则导入并返回 `Imported`；仍同名则保留冲突记录并返回 `SkippedConflict`（当前阻塞名；前状态是冲突记录，故 `known_conflict = true`）；内容错误或后续非同名导入失败则返回 `Failed`，保留冲突记录与重试资格 | 导入成功改写为 `imported`；仍冲突或失败保持 `conflict_skipped` |
| `imported`，副本存活（含已改名、编辑） | `SkippedProcessed`，不重复导入、不覆盖、不改名 | 保持 `imported` 与副本关联 |
| `imported`，副本已删除（不存在或 `is_deleted = 1`） | `SkippedDeletedCopy`，绝不复活用户已删副本 | 保持 `imported` 记录与删除事实 |

补导结果与 `members` 的导入结果一起返回在同一次 `InstallPluginResponse.workflows` 中，每项带成员
canonical Plugin ID 与包内路径，由调用方和前端按成员归因；`SkippedProcessed` 与 `SkippedDeletedCopy` 也如实
返回、不在后端按展示规则过滤。结果顺序固定为 `members` 的文档在前、`skipped` 成员的补导结果在后：成员
之间按 `PackInstalled.members` / `PackInstalled.skipped` 的列表顺序，成员内按文档文件名稳定排序（沿用根决策
D2 的文件名排序规则）。处理顺序与结果顺序一致：先处理 `members` 再处理 `skipped`；两边存在同名文档时，
新装成员的文档先按 `Install` 导入，被跳过成员的同名文档随后按 `Retry` 对当前工作流库重判（通常返回
`SkippedConflict`），不存在被跳过成员先于新装成员占用名称的路径。两批结果同样进入宿主导入日志：与新装成员
共用同一次安装操作的逐文档日志与操作级摘要，被跳过成员的补导结果不被略过。来源转换以读到的前状态为条件
提交，并发重判、并发同名回滚为 `SkippedConflict` 等规则沿用 `20261124` D2，不在 Pack 补导里另写判定。

文档读取沿用与新装成员相同的包内文档读取路径与错误分类，两类错误分开处理：

- **内容或导入错误**（无效 JSON、图不可执行、非 UTF-8 等）：周期内 `Retry` 对无记录或已有
  `conflict_skipped` 记录的文档先解析内容，再按文档名重判同名冲突。解析失败或后续导入发生非同名失败时，
  逐文档返回 `Failed`，保留原来源状态（无记录或 `conflict_skipped`）与重试资格，同批其他文档和成员继续
  处理，不阻断，也不使成功的 Pack 安装失败；副本存活或已删除的路径不进入导入尝试，仍按上表返回
  `SkippedProcessed` / `SkippedDeletedCopy`。
- **真正的 IO 读取错误**（例如数据目录不可用）：按核心用例
  [`Discovering A Workflow Package Must Not Parse Its Documents`](../../../../../test-cases/desktop/plugin/category/workflow/workflow-package-and-import.md#discovering-a-workflow-package-must-not-parse-its-documents)
  的约定，读取一份文档失败是内部错误，而不是该文档的内容错误；它不进入 `MarketplaceWorkflowOutcome` 的
  `Failed`，而是沿用新装成员同一内部错误边界，让文档读取步骤返回错误、本次 `install_plugin` 调用返回
  `Err`。

读取范围扩到 `skipped` 成员带来一个新增失败面：文档读取发生在 Pack 安装与所有权登记已提交之后
（`finish_pack_install` 先完成成员安装并写入运行记录，之后才读取文档并经由 `installed_package_response` 导入）。因此
被跳过成员的文档遇到真正的 IO 读取错误时，已成功安装的 Pack、其成员与所有权登记保持不变，但本次
`install_plugin` 响应报错，而不是返回成功摘要或逐文档结果。两批文档都在导入开始前读取：新装成员与被跳过
成员的文档全部读取成功后才开始逐文档导入，所以被跳过成员读取失败时，本次新装成员的文档同样不会导入；
之后用户重装 Pack 时，这些成员已算 `skipped`，按 `Retry` 处理——无记录路径可以补导入，但此前已删除的副本
不会恢复，需要卸载该成员再重装才能恢复。本决策选择**沿用新装成员的同一内部错误边界**，不为补导路径单独
逐文档降级：

- 读取路径与错误分类只应有一套；同一个「数据目录不可用」事实不应让新装成员与被跳过成员得到两种结果
  类型。
- 逐文档降级需要为 IO 错误新增结果语义（是否可重试、是否计入未交付与报告、是否写来源记录），超出本决策
  范围，也应同时适用于新装成员与被跳过成员。
- 内部错误发生在安装提交之后是本决策之前就已存在的边界（新装成员的文档读取已在同一位置）；本决策不改
  安装提交与文档读取的先后顺序，也不回滚已安装成员与所有权登记。

该边界的回归用例（`pack_reinstall_propagates_a_real_io_error_from_a_skipped_member_document`）与双语文档中的
对应说明已随本次实现落地。双语文档另由 [desktop#1008](https://github.com/ora-space/desktop/pull/1008) 把非
UTF-8 文档的 `failed` 措辞限定为实际尝试导入该文档的路径，与 D1「副本存活或已删除时不返回 `Failed`」一致；
同次改动新增回归用例 `workflow_document_directory_read_error_fails_the_whole_install`，验证本地 `.orax` 导入遇到
非 `InvalidData` 的文档读取错误时，整次导入返回内部错误，并撤回本次提交的插件版本。Pack 安装遇到同类错误时，
`install_plugin` 返回 `Err`，已提交的 Pack、成员与所有权登记保留。若将来决定把真正的 IO 读取错误降级为逐文档
结果，须另开决策并同时覆盖新装成员与被跳过成员。

为什么这样选：把「Pack 安装周期」与「同周期内未交付文档的补齐」解耦。`members` 是新安装，仍按
`Install` 开启新周期；`skipped` 成员仍是原来那个已安装周期，只是借用户再次安装 Pack 的动作，对该周期内
尚未交付的文档重跑一次已有的 `Retry` 判定。它直接兑现「再点一次 Pack 安装就能补齐」的直觉，同时守住
两条红线：不复活用户已删除的副本（`Retry` 维持 `ImportedDeleted`），不触碰本地 `.orax` 与 `local/` 插件。
复用已有 `Retry` 处理器，不需要新的状态机、记录类型或数据迁移。代价是成功的 Pack 安装会多读取一次
`skipped` 中市场 workflow 成员的文档，响应也会新增这些成员的文档结果；前端需要按 `PackInstalled.skipped`
的成员 ID 区分被跳过成员的结果并应用 D2 的呈现规则；真正的 IO 读取错误会按上面的内部错误边界让本次安装
调用报错（见「风险与兼容性」）。

### D2：前端区分静默、现有安装报告与已删副本提示

`InstallPluginResponse.workflows` 中来自 `skipped` 成员的结果按以下规则呈现；市场卡片与 Pack 详情页两个
Pack 安装入口使用同一份响应与同一套规则，不各写一套判定：

1. **只有 `SkippedProcessed` 时保持静默。** 被跳过成员的 `SkippedProcessed`（副本仍存活）不进入文档摘要、
   不打开报告、不改变成功样式，也不触发 warning Toast；Pack 安装成功提示保持现有成员新装/跳过计数摘要，
   不制造额外噪音。
2. **`Imported` / `SkippedConflict` / `Failed` 并入现有安装规则。** 这些结果按「安装」触发与本次新装成员的
   文档结果同等参与现有报告与 Toast 规则：返回含 `Imported` 或 `Failed`，或含任意 `SkippedConflict`（包括
   前状态为 `conflict_skipped` 的已知冲突，`known_conflict` 不改变安装触发是否打开报告）时，打开逐工作流
   依赖报告弹窗并列入对应分组；整批没有任何 `Imported` 且存在 `Failed` 或冲突时，使用未交付非成功样式
   （warning Toast）；有 `Imported` 时保持成功样式并附导入摘要。被跳过成员的 `SkippedProcessed` 不计入摘要
   （本次新装成员的 `SkippedProcessed` 沿用现有安装摘要规则）。
3. **`SkippedDeletedCopy` 中性呈现与明确恢复提示。** 被跳过成员的已删副本不是失败也不是冲突，不单独打开
   报告弹窗、不改变成功样式；它的恢复路径是卸载对应成员后重新安装（成功重装会为该成员开启新周期并恢复
   已删副本），而不是卡片重试或升级。当本次 Pack 安装没有任何 `Imported`、没有任何 `SkippedConflict` 或
   `Failed`，且存在至少一份来自被跳过成员的 `SkippedDeletedCopy` 时（典型为全员 `skipped`、无新导入且
   只有已删副本，其余为静默的 `SkippedProcessed`），在成功提示中明确提示「已跳过成员的工作流副本已被删除，如需恢复请先卸载对应成员再重装」。同批存在其他可操作结果时，成功提示的摘要计数与报告弹窗中对被跳过成员的已删副本也使用同一恢复指引（副本已删除，如需恢复请先卸载对应成员再重装；摘要可写作「N 份被跳过成员的副本已删除，需卸载对应成员再重装」），不沿用普通安装/卡片重试的「副本已删除，卸载后重装可恢复」。

为什么这样选：用户主动点击 Pack「安装」是在要求交付文档，因此冲突或失败属于当下的可操作信息，按安装
触发弹报告与 warning 样式，而不是像自动升级那样把已知冲突当作中性计数；副本仍存活是正常状态，重述
「此前已处理」只会制造弹窗和摘要噪音；副本已删除是用户自己的选择，不改成功样式，但必须给出与普通安装
和卡片重试不同的恢复路径，避免只显示模糊的「集合包安装完成」。

## 不变量

1. 只有 `InstallOutcome::PackInstalled` 且 `failed` 为 `None` 时，才对 `skipped` 中市场来源的 Workflow 成员
   补导；安装失败或回滚时不读取、不导入任何 `skipped` 成员文档。
2. 只有本次 `members` 开启新安装周期；`skipped` 成员始终按周期内 `Retry` 判定，不进入新周期。
3. 补导以成员自身 canonical Plugin ID 作为来源身份，不把文档记到 Pack 名下；来源键与终态记录规则
   保持不变。
4. 被跳过成员的已删除副本永不复活（返回 `SkippedDeletedCopy`）；存活副本永不重复创建、不覆盖、不改名
   （返回 `SkippedProcessed`）。
5. `conflict_skipped` 按当前存活工作流重判：冲突清除则导入并改写为 `imported`，仍同名则保留
   `conflict_skipped` 并返回带当前阻塞工作流名的 `SkippedConflict`。
6. `local/` 命名空间的插件与本地 `.orax` 导入路径不参与补导、不产生市场来源记录，本地导入的同名失败
   行为不变。
7. 被跳过成员的文档内容与导入失败逐文档独立：单份文档返回 `Failed` 不阻断其他文档或其他成员，不使已
   成功的 Pack 安装失败，也不回滚成员。
8. 真正的 IO 读取错误是内部错误而不是逐文档 `Failed`：沿用新装成员同一文档读取路径与错误边界，已安装
   的 Pack、成员与所有权登记不回滚，但本次 `install_plugin` 调用返回 `Err`；两批文档都读完才开始导入，
   因此本次新装成员的文档也不导入，之后重装 Pack 时这些成员按 `skipped` 的 `Retry` 处理、已删除副本不复活。
9. 前端对被跳过成员只产生 `SkippedProcessed` 时保持静默；`Imported` / `SkippedConflict` / `Failed` 沿用现有
   安装导入报告与 warning Toast 规则；没有新导入且只剩 `SkippedDeletedCopy` 时明确给出「卸载对应成员
   再重装」的恢复提示。

## 为什么不是这些替代方案

本决策即 Pack 安装 skipped 成员补导入已拍板的**方案 B**（在 Pack 安装路径内对 skipped 市场 workflow 成员
做周期内补导，而不是只补前端跳转或启动时全量回填）；以下为考虑过但未采用的方案及代价：

| 方案 | 取舍与否决理由 |
| --- | --- |
| 方案 A：后端不动，只补前端跳转和中性提示，让用户去成员卡片重试 | 改动面最小、不修订 ADR；但用户回到市场再点 Pack「安装」依然零导入，仍需理解 Pack 与成员是两个安装单位并多步跳转，不解决直觉缺口。 |
| 方案 C：升级后启动时自动扫描已装 Pack 并全量回填 | 一次补齐；但违背 `20261109` / `20261124` 显式不承担启动时全量回填的边界与根决策 D3「发现阶段不解析文档」，有误伤本地 `.orax` 的风险；`Backend::open` 阶段没有 UI 反馈，撞冲突只能静默写 `conflict_skipped`，后续还会被 `known_conflict` 压掉提示，形成二次黑盒。 |
| 对 `skipped` 成员同样走 `Install`，把重装 Pack 视为所有成员进入新周期 | 规则统一、复用安装入口；但会复活用户已删除的副本，违背 `20261124`「不复活 `ImportedDeleted`」的红线。成功重装仍只在用户卸载对应成员后才为该成员开启新周期。 |
| 只补导无记录与冲突路径，前端保持现状 | 后端能补齐大部分场景；但已删副本会被混进普通安装摘要或看起来像新导入/失败，全员 `skipped` 且只剩已删副本时仍只有模糊的「集合包安装完成」，用户不知道如何恢复。 |
| 为 Pack 安装另写一套补导流程或新状态机，不复用 `MarketplaceImportOperation::Retry` | 可针对 Pack 定制；但会产生第二套来源判定与状态转换，容易与升级、卡片重试漂移，并引入新记录类型与迁移负担。 |
| 补导路径把真正的 IO 读取错误降级为逐文档结果，新装成员仍整次失败 | 可让被跳过成员的文档 IO 错误不打断安装响应；但同一「数据目录不可用」事实会对新装与被跳过成员产生两种结果类型，需要为 IO 错误新增是否可重试、是否计入报告等结果语义，也覆盖不了新装成员已有的内部错误边界。本决策选择统一沿用内部错误边界（D1）。 |

## 风险与兼容性

- **既有数据无需迁移**：来源表结构、来源键与记录状态均不变；旧版本遗留的无记录路径在下一次成功 Pack 安装
  时按 `Retry` 补导入，与首次升级补导入使用同一规则，不按名称推断来源。
- **读取范围扩大与 IO 内部错误**：成功 Pack 安装现在会读取 `skipped` 中市场 workflow 成员的文档。内容错误
  （含非 UTF-8）只让单份文档返回 `Failed` 并保持可重试，不影响安装结果；真正的 IO 读取错误按核心用例
  「读取一份文档失败（数据目录不可用）是内部错误，而不是该文档的内容错误」的约定，沿用新装成员同一内部
  错误边界：读取发生在 Pack 安装与所有权登记提交之后，已安装 Pack、成员与所有权登记保留，但本次
  `install_plugin` 调用返回 `Err`。这是读取范围扩到 `skipped` 成员后新增的失败面，取舍与后续承接见 D1。
- **响应变大与前端归因**：`InstallPluginResponse.workflows` 可能包含被跳过成员的逐文档结果；调用方以
  `PackInstalled.skipped` 的成员 ID 区分来源并套用 D2，不能把被跳过成员的 `SkippedProcessed` 当作需要展示的
  文档摘要，也不能把 `SkippedDeletedCopy` 当作失败或「此前已处理」。
- **并发与部分失败**：补导复用 `Retry` 的条件提交与最多三次重判上限；单成员文档的内容或导入失败不影响
  其他成员或安装结果；真正的 IO 读取错误按上面的内部错误边界使本次调用报错，但同样不回滚成员所有权
  登记。Pack 安装提交成功之后才处理文档，文档结果不改变成员所有权登记。

## 本决策未解决的问题

- `InstalledPacksSection` 成员列表点击跳转 `PluginManager` 的 UX 补齐不属于本决策，由独立事项承接。
- 用户不再次安装 Pack、也不主动重试时，旧版遗留的无记录路径不会自动补齐；启动或升级时的自动全量回填
  仍被本决策与 `20261109` / `20261124` 排除，若将来需要须另开决策。
- 真正的 IO 读取错误沿用现有内部错误边界：已安装的 Pack 与所有权登记保留，但本次安装响应报错；本决策
  不为补导路径单独降级为逐文档结果。该边界对新装与被跳过成员统一，回归用例与双语文档中的 IO 错误说明已随本
  决策实现落地，双语文档的非 UTF-8 `failed` 措辞与本地 `.orax` 导入整次失败的回归用例由 [desktop#1008](https://github.com/ora-space/desktop/pull/1008) 补齐（见 D1）。若将来改为逐文档降级，须另开决策并
  同时覆盖新装成员与被跳过成员。

## 落地与验收

D1、D2 与不变量 1–9 已随 [desktop#968](https://github.com/ora-space/desktop/pull/968)（合并提交 [`f64477bf`](https://github.com/ora-space/desktop/commit/f64477bf8d3d79f38c5d0cfa94cda99d945cafb5)）在 Desktop 落地，双语的 workflow 插件包文档 `docs/plugins/workflow-packages.md` / `.zh.md` 已同步补写 Pack 跳过成员重判的说明；非 UTF-8 `failed` 措辞与本地 `.orax` 导入在非 `InvalidData` 读取错误下整次失败的回归用例由 [desktop#1008](https://github.com/ora-space/desktop/pull/1008)（合并提交 [`12ce01a6`](https://github.com/ora-space/desktop/commit/12ce01a67419c650cfb77615f5c14b4f5d178934)）补齐。核心用例与证据见[Workflow 插件包与文档导入](../../../../../test-cases/desktop/plugin/category/workflow/workflow-package-and-import.md) 的 [`Reinstalling A Pack Reimports Skipped Marketplace Members Within Their Cycle`](../../../../../test-cases/desktop/plugin/category/workflow/workflow-package-and-import.md#reinstalling-a-pack-reimports-skipped-marketplace-members-within-their-cycle)。

验收条件（与决策结论一致）：

- 跨版本遗留（旧版装的 Pack，升级后重装）：无记录文档补导入成功；
- 同名冲突清理后重装 Pack：`conflict_skipped` 重判并导入；仍冲突时返回 `SkippedConflict` 并弹导入报告；
- 用户已删副本（`ImportedDeleted`）重装 Pack 不复活；全员 `skipped`、无新导入且仅有 `SkippedDeletedCopy`
  时给出明确提示「已跳过成员的工作流副本已被删除，如需恢复请先卸载对应成员再重装」；
- 本地 `.orax` / `local/` 成员不受影响；
- 安装失败回滚（`failed` 非 `None`）时不做任何补导；
- 被跳过成员文档的内容错误只让实际尝试导入的该文档 `Failed`，存活或已删除副本仍返回 `SkippedProcessed` /
  `SkippedDeletedCopy`；真正的 IO 读取错误沿用新装成员同一内部错误边界（已安装 Pack、成员与所有权登记
  保留，本次 `install_plugin` 返回 `Err`，本次新装成员的文档也不导入）；
- 处理顺序为先 `members` 后 `skipped`，两边同名文档由新装成员优先导入；被跳过成员的补导结果与新装成员结果
  一并进入宿主导入日志。
