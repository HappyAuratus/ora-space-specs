# 工作流 Skill 绑定的身份、依赖判定与导出

决策依据：[工作流 Skill 绑定改存 Catalog ID](../../../../../decisions/desktop/plugin/category/workflow/20261126-workflow-skill-binding-by-catalog-id.md)
（desktop 范围 `implemented`）。证据固定在 desktop#847 的合并提交
[`bb31a1b3`](https://github.com/ora-space/desktop/commit/bb31a1b3e3746cd481abc7f192bbbb6573e973ce)。
下列 `Covered` 仅表示该行完整义务有直接测试断言；`Partial` 后明确保留跨入口、持久化或集成覆盖缺口。
cloud 侧适配及证据由独立的 cloud 决策和用例承接。

`local:<名称>` 引用的导出、解析、替换与内容摘要依据
[导出工作流时本地 Skill 写成 `local:<名称>`](../../../../../decisions/desktop/plugin/category/workflow/20261216-portable-local-skill-reference.md)（desktop 范围
`implemented`）。证据大多固定在 desktop 提交
[`231b54cb`](https://github.com/ora-space/desktop/commit/231b54cb9d2624df1b3efcedfb544f4948ca81c8)。“改写草稿并发布新版本”
共用操作的证据固定在两处：后端在 desktop#986 的合并提交
[`777e914e`](https://github.com/ora-space/desktop/commit/777e914ead811af265d0ae920d811e30d72862b7)；导入结果窗口改用它之后的前端在
desktop#994 的提交 [`0f23fbd3`](https://github.com/ora-space/desktop/commit/0f23fbd30fddb5db9d654494ee1bf2d6560d32d6)。

## Editor Must Bind New Skill Selections By Catalog ID

### 风险

编辑器如果继续写 Skill 名称，同名的本地 Skill 和插件 Skill 只能写出同一个裸名称，用户无法指定来源，启动被
`workflow_skill_ambiguous` 拒绝；之后安装一个同名插件，原本能运行的工作流也会突然被拒。反过来，如果编辑器
顺手改写已有绑定，或把 UUID 当名称展示，用户会看到无法理解的值，或在不知情时换掉了来源。

### 前置状态

- Catalog 中有本地 Skill `review` 和插件 `<namespace>/<identifier>` 提供的同名 Skill `review`，以及只有一个
  来源的 Skill `lint`。
- 一张已有工作流图的 Agent 节点绑定裸名称 `lint`，另一个节点绑定 `ns:name` 历史写法。

### 触发

1. 在 Agent 节点的 Skill 选择器中分别选择两个 `review`。
2. 打开已有工作流图，不改动其绑定后保存；再在同一节点重新选择 `lint`。
3. 在已绑定裸名称 `lint` 的节点里再添加 `lint` 的精确 Catalog ID。
4. 在同一张图里绑定两个不同 Skill，它们的调用名归一化后相同。

### 必须成立

- 选择器列出所有 Available Skill，同名条目并列并标出来源（「本地」，或含插件显示名的插件来源）；选中后写入的
  `binding.skillId` 是 Catalog ID：本地写 UUID，插件写 `plugin:<canonical-plugin-id>:<canonical-skill-name>`。
- 已有的裸名称、`ns:name` 和插件 ID 引用在保存时不被改写；只有用户重新选择后才变成 Catalog ID。
- 绑定按解析结果显示名称和来源。解析不到时标为缺失：裸名称、`ns:name` 等旧引用显示原始引用值，`local:<名称>`
  显示名称和「本地」来源。
- 节点内去重按解析后的 Catalog ID：裸名称唯一解析到某个 Skill 时，再添加它的精确 ID 被视为重复。
- 参与执行节点中的启用 Skill 调用名冲突在节点配置中提示，不阻止保存；备用节点不触发冲突提示。

### 禁止结果

- 同名 Skill 只能写出同一个值，或选择器只显示其中一个。
- 打开或保存图时批量把裸名称迁移为 Catalog ID。
- 把 UUID 或 `plugin:` ID 当作 Skill 名称直接显示。
- 因调用名冲突拒绝保存。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 选择器按来源区分同名 Skill，写入对应的 Catalog ID | [同名来源选择](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-inspector.test.tsx#L920) 断言插件 ID 写入；[编辑器添加并保存 Skill](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L1970) 断言本地 UUID 落入草稿 | `Covered` |
| 已有裸名称、`ns:name` 与插件 ID 引用在保存时原样保留，重新选择后才写入 Catalog ID | [保留 legacy:review](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-inspector.test.tsx#L920)；[保存时保留旧裸名](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L1970)。尚无插件 ID 引用保存、移除后重选及重新打开的完整断言 | `Partial` |
| 绑定展示按解析结果显示名称和来源，旧引用解析不到时显示原值并标缺失（`local:` 引用的展示见「Local References Must Resolve Only To The Local Skill Library」） | [解析后的本地名称与来源](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-inspector.test.tsx#L920)；[缺失旧引用显示原值及未安装](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L1970)；[运行配置显示本地名称与简介](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-run/run-act-inspector.test.tsx#L242) | `Covered` |
| 节点内按解析后的 Catalog ID 去重 | [旧引用解析到的本地 ID 不再出现在可添加菜单中](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-inspector.test.tsx#L920) | `Covered` |
| 调用名冲突只提示、不阻止保存 | [不同执行 Skill 的同调用名提示仍允许 onUpdate](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-inspector.test.tsx#L966)；[备用节点不误报](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-inspector.test.tsx#L1015)。尚无冲突图实际自动保存与重开断言 | `Partial` |

### 决策依据

- [工作流 Skill 绑定改存 Catalog ID](../../../../../decisions/desktop/plugin/category/workflow/20261126-workflow-skill-binding-by-catalog-id.md)
  D1 与不变量 1。

## Workflow Skill Dependency Status Must Match Launch Preflight

### 风险

依赖报告、运行页和启动预检如果用两套规则，报告会把启动必被拒绝的工作流显示为「已安装」，或把能启动的
工作流报成缺失：同名多候选被当作已安装、大小写不同被当作缺失、精确 ID 失效后被同名 Skill「补上」、
不可用 Skill 只给提示级警告。禁用的绑定计入横幅，又会让用户去修一个不影响启动的依赖。

### 前置状态

- 一份工作流（本地 `.orax`、市场安装、升级或重试导入）包含以下启用的绑定：存在且可用的 Catalog ID、
  已软删除记录的 Catalog ID、不对应任何记录的 `plugin:` 引用、大小写与目录不同的唯一裸名称、匹配本地和
  插件两条记录的裸名称、只匹配一条不可用记录的裸名称、只贡献一个 Skill 的插件的插件 ID 引用、贡献多个
  Skill 的插件的插件 ID 引用。
- 另有一个禁用的绑定，其引用值缺失。

### 触发

1. 将前置状态中的启用绑定拆成独立工作流样例，每个样例只启用其中一个绑定，并保留禁用的缺失绑定。
2. 对每个样例检查导入依赖报告和对应工作流快照的运行页节点配置，并对同一份图执行启动预检。若样例无法创建新运行，用已有运行夹具检查运行页。
3. 另用只含禁用缺失绑定的样例，确认明细仍显示缺失、横幅不报阻断，且启动预检不因该绑定失败。

### 必须成立

- 每个绑定按「精确 ID（含软删除）→ `plugin:` 前缀 → `local:` 前缀 → 插件 ID 引用 → 裸名称或 `ns:name` 的最后
  一段」的顺序解析；名称匹配 ASCII 大小写不敏感。
- 匹配范围是未删除的记录（含不可用）：裸名称和 `ns:name` 匹配全部来源；`local:` 只查本地库，只有同名插件 Skill 时仍报
  `missing`。
- 状态映射：可用记录为 `installed`；不可用记录为 `unavailable`；无记录为 `missing`；多条候选为 `ambiguous`。
  后三者都按「启动会被拒绝」呈现并计入阻断。
- 处理入口：`unavailable` 去查看 Skill；`missing` 去安装，`plugin:` 引用与插件 ID 引用按其中的插件 ID 搜索
  市场，`local:` 引用改为选择替换或去导入本地 Skill；`ambiguous` 去编辑器指定 Skill，导入预览阶段只给文字说明。
- 报告横幅只统计启用的绑定，禁用绑定照常列出状态；报告说明检查针对全局 Skill 目录。
- 对每个启用绑定，报告和运行页给出的「能否启动」与启动预检的结论一致（同一组样例同时约束前端判定与后端
  预检）。
- 「未导入」条目不参与依赖判定（继承冲突恢复决策）。

### 禁止结果

- 匹配到多条记录的裸名称或插件 ID 引用被报为 `installed`。
- 已删除的精确 ID 或 `plugin:` 引用回落到同名 Skill 并报为 `installed`。
- `unavailable` 只作为不阻断的提示。
- 禁用绑定计入阻断横幅。
- 报告与启动预检对同一绑定给出相反结论。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 除 `local:` 外，前端解析顺序、大小写不敏感与「含不可用候选」规则与后端解析器一致（共享样例；`local:` 分支见「Local References Must Resolve Only To The Local Skill Library」） | [前端共享样例](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-skill-reference.test.ts#L23) 与 [后端共享样例](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/crates/backend/src/workflow/run/prerequisites/tests.rs#L557)；[软删除 ID 不回落](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-skill-reference.test.ts#L32) 与 [删除/卸载 ID 不回落](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/crates/backend/src/workflow/run/prerequisites/tests.rs#L266) | `Covered` |
| 除 `local:` 外，四种状态的映射、阻断呈现与处理入口（含按插件 ID 搜索市场） | [不可用与歧义计入阻断](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/workflow-import-report.test.ts#L393)；[缺失依赖安装入口](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1418)；[不可用 Skill 设置入口](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1844)；[歧义编辑器导航及保存失败保留报告](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L4237)；[插件 ID 搜索词](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-skill-reference.test.ts#L41)。尚无 plugin: 缺失值从报告实际跳转市场的完整断言 | `Partial` |
| 不可用 Skill 计入阻断横幅，不可用 MCP 保持提示级 | [实际报告阻断与 Skill 设置入口](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1844)；[MCP 提示横幅](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1780)；[预览按启用项区分 Skill 阻断与 MCP 提示](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L2948) | `Covered` |
| 只有启用绑定计入横幅；报告说明针对全局 Skill 目录 | [禁用项保留明细而不计入阻断](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/workflow-import-report.test.ts#L363)；[预览排除禁用 Skill](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L2948)；[真实报告横幅及全局范围说明](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L4214) | `Covered` |
| 本地 `.orax` 与市场安装、升级、重试共用同一判定，运行页展示使用同一结果 | [本地包报告](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1255)、[市场安装](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1902)、[市场升级](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L1993)、[卡片重试](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L3812)；[运行页可用本地 Skill](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-run/run-act-inspector.test.tsx#L242)。尚无所有状态逐一跨这些入口与运行页比对的集成样例 | `Partial` |

### 决策依据

- [工作流 Skill 绑定改存 Catalog ID](../../../../../decisions/desktop/plugin/category/workflow/20261126-workflow-skill-binding-by-catalog-id.md)
  D2 与不变量 2–5。
- [市场工作流冲突恢复](../../../../../decisions/desktop/plugin/category/workflow/20261124-marketplace-workflow-conflict-recovery.md)：
  「未导入」条目不参与依赖判定。

## Plugin ID References Must Resolve To The Plugin's Only Skill Or Be Ambiguous

### 风险

cloud v2 写出的工作流用 `<namespace>/<identifier>` 引用整个 Skill 插件。desktop 如果把它当裸名称，导入后
一定解析为缺失；如果在插件贡献多个 Skill 时任选一个，节点会静默用错 Skill；如果插件未安装时回落到同名
Skill，又会执行错误的说明。

### 前置状态

- 插件 A 只贡献一个 Skill，插件 B 贡献两个 Skill，插件 C 未安装；本地另有一个名称与 `<identifier>` 相同的 Skill。
- 使用独立的工作流样例，分别只启用 A、B、C 的插件 ID 引用或一个 `ns:name` 历史写法（含 `/` 和 `:`）。历史写法的名称后缀对应一个唯一可用的 Skill。

### 触发

分别对各样例检查依赖报告，并验证创建运行与切换快照的 `resume`。对能解析的样例检查冻结记录。验证 `start`、`restart` 对图引用的解析时，使用没有冻结 `catalog_skill_id` 的历史运行，并将运行置于相应命令会重新调度的状态。

### 必须成立

- 恰好含一个 `/`、不含 `:` 的引用按插件 ID 引用处理：匹配 `namespace` 等于该插件 ID 的全部未删除记录（含不可用）。
- A 的引用解析到它唯一的 Skill，冻结记录的 `catalog_skill_id` 是该 Skill 的 Catalog ID。
- B 的引用在创建运行、切换快照，以及历史运行的 `start`、`restart` 时以 `workflow_skill_ambiguous` 拒绝，候选是 B 的全部 Skill；依赖报告判为 `ambiguous`。
- C 的引用以 `workflow_skill_not_found` 拒绝，依赖报告判为 `missing`，不回落到同名本地 Skill。
- 含 `:` 的历史写法仍按最后一个冒号后的名称解析，不当作插件 ID 引用。

### 禁止结果

- 插件 ID 引用被当作裸名称匹配。
- 多 Skill 插件的插件 ID 引用静默选中其中一个。
- 插件缺失时回落到与 `<identifier>` 同名的 Skill。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 单 Skill 插件的插件 ID 引用解析并冻结为该 Skill 的 Catalog ID | [唯一插件 ID 图引用返回带 catalog_skill_id 的冻结 receipt](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/crates/backend/src/workflow/run/prerequisites/tests.rs#L446) | `Covered` |
| 多 Skill 插件的插件 ID 引用在创建运行、切换快照与历史运行的 `start`、`restart` 时以 `workflow_skill_ambiguous` 拒绝 | [共享样例](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/crates/backend/src/workflow/run/prerequisites/tests.rs#L557) 直接验证解析器拒绝 multi 插件引用；尚无该引用逐一经过创建、resume、start、restart 的直接断言 | `Partial` |
| 未安装插件的插件 ID 引用报缺失且不回落同名 | [official/lint 共享样例](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/crates/backend/src/workflow/run/prerequisites/tests.rs#L557)：本地 lint 存在仍返回缺失；[前端同一样例](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-skill-reference.test.ts#L23) | `Covered` |
| 含 `:` 的 `ns:name` 写法不被识别为插件 ID 引用 | [official/multi:lint 共享样例](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/crates/backend/src/workflow/run/prerequisites/tests.rs#L557) 与 [前端同一样例](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-skill-reference.test.ts#L23) 都解析到本地 lint | `Covered` |

### 决策依据

- [工作流 Skill 绑定改存 Catalog ID](../../../../../decisions/desktop/plugin/category/workflow/20261126-workflow-skill-binding-by-catalog-id.md)
  D4 第 5 条与不变量 3、4。
- [Skill 按存储路径以会话清单交给 Agent](../../../../../decisions/desktop/core/agent/session/skill/0-skill-catalog-from-storage-paths.md)
  D8：冻结、预检与不回落规则。

## Uninstall Check Must Compare Skill Resolution Before And After Removal

### 风险

按「插件条目名等于引用值」判断卸载影响会同时漏报和误报：按精确 ID 或 `plugin:` 前缀绑定的引用卸载后一定
失败，却因引用值不是名称而不被列出；同名本地 Skill 仍在时，卸载插件反而解除了歧义，却被列为会失败。

### 前置状态

- 待卸载插件 P 提供 Skill `lint` 和 `review`；本地另有 Skill `lint` 和 `review`；另一插件 Q 也提供 `review`。
- 另一个待测试的插件 S 只提供一个可用的 Skill `audit`。
- 工作流草稿或已发布快照中的绑定包括：P 的 `plugin:` 引用、P 与 S 的插件 ID 引用、在本地与 P 之间歧义的裸名称
  `lint`、在本地、P、Q 之间歧义的裸名称 `review`、与 P 和 S 无关的绑定。

### 触发

从四个卸载入口之一，分别对 P 和 S 触发独立的卸载前影响检查。

### 必须成立

- 每个启用的 Skill 绑定分别以当前目录和「去掉本次待卸载插件全部 Skill 后的目录」按依赖判定规则解析。
- P 的 `plugin:` 引用和 S 的插件 ID 引用在各自的检查中，卸载前唯一解析到待卸载插件的 Skill，卸载后缺失，
  因此列为受影响并警告「启动这些工作流时会因缺少 Skill 被拒绝」。
- P 的插件 ID 引用在卸载前匹配 P 的两个 Skill、为歧义，卸载后缺失，也列为受影响：此时无法再靠指定来源解除歧义。
- 卸载 P 时，卸载前歧义、卸载后唯一解析到本地 Skill 的绑定（`lint`）不列为会失败，可作为信息提示将改用的来源。
- 卸载 P 时，卸载前后都歧义的绑定（`review`）不因本次卸载新增影响；与本次待卸载插件无关的绑定不列出。
- 上述卸载前后比较只针对启用的 Skill 绑定。禁用绑定不计入启动影响，也不会单独使其节点标题出现在警告中。只警告、不阻止，扫描范围与加载期间禁用确认等规则不变；MCP 仍按插件 ID 匹配。

### 禁止结果

- 按精确 ID 绑定 P、或按插件 ID 引用绑定 S 的工作流不被列出。
- 卸载前歧义、卸载后缺失的绑定被漏报。
- 卸载解除歧义的绑定被列为会失败。
- 警告仍写「运行到引用该插件的节点时会失败」。
- 因被引用而阻止卸载。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 精确 ID、`plugin:` 与插件 ID 引用在卸载后缺失时列为受影响 | [精确插件 ID、历史后缀与插件 ID 引用的前后解析比较](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L513) | `Covered` |
| 卸载前歧义、卸载后缺失时列为受影响 | [multi Skill 插件 ID 引用卸载后缺失](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L513) | `Covered` |
| 卸载解除歧义时不列为会失败；前后都歧义时不新增影响 | [本地与插件同名 lint 卸载后唯一时不列出](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L513)；[卸载前后均歧义时不新增影响](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L630) | `Covered` |
| 警告文案改为启动会被拒绝，仍只警告不阻止 | [卸载警告及确认后仍执行卸载](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L2202)；尚无「启动会被拒绝」完整文案的直接断言 | `Partial` |
| 禁用 Skill 绑定不计入启动影响，也不单独带出节点标题 | [禁用 Skill 不报启动影响且排除其节点标题](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L558) | `Covered` |
| 备用非 Agent 节点的残留 Skill 配置不导致 Agent 节点的依赖漏报 | [Agent 节点的依赖与备用 Output 残留配置共存](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L596) | `Covered` |

### 决策依据

- [工作流 Skill 绑定改存 Catalog ID](../../../../../decisions/desktop/plugin/category/workflow/20261126-workflow-skill-binding-by-catalog-id.md)
  D3 与不变量 6。
- [市场自动导入后续决策](../../../../../decisions/desktop/plugin/category/workflow/20261109-marketplace-workflow-import.md)
  D4：卸载入口、扫描范围与只警告不阻止。

## Workflow Export Must Replace Local Skill IDs And Keep Plugin References

### 风险

图里存的是本机 UUID 和 `plugin:` ID。导出如果原样写出 UUID，目标机器一定解析不到；如果只写裸名称，作者选的是
本地 Skill 这一点就丢了，目标机器另有同名插件 Skill 时启动被拒；如果把插件 Skill 转回名称，目标机器有同名 Skill
时变成歧义，缺插件时也提示不出要装哪个；如果导出时改写了本机图，用户的绑定会被悄悄换掉。

### 前置状态

- 工作流节点绑定：本地 Skill 的 UUID、已软删除本地 Skill 的 UUID、插件 Skill 的 `plugin:` ID、裸名称、
  `ns:name`、插件 ID 引用、`local:` 引用、一个本机目录里没有记录的 UUID 形式的值。
- 另有一个节点同时绑定本地 Skill 的 UUID（禁用）和指向同一 Skill 的 `local:` 引用（启用）。

### 触发

导出该工作流，再在另一台缺少该插件、另有同名本地 Skill 的机器上导入。

### 必须成立

- 本机本地 Skill 记录（含软删除）的 UUID 导出为 `local:<该记录的名称>`；没有对应记录的值原样导出。
- `plugin:` ID、裸名称、`ns:name`、插件 ID 引用与已有的 `local:` 引用原样导出。
- 同一节点内导出后相同的引用合并为一条，保留首项的位置，任一条启用则启用。
- 本机图里的绑定在导出前后不变。
- 用户没有确认替换时，目标机器导入后原样保存引用，`plugin:` 引用报 `missing` 并按插件 ID 提示安装，不回落到同名本地 Skill。

### 禁止结果

- 导出文件含本机 Skill 记录的 UUID。
- 本地 Skill 被导出为裸名称，或插件 Skill 被导出为裸名称。
- 导出改写本机图。
- 没有用户确认，导入时改写引用值。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 本机 Skill 的 UUID（含软删除记录）导出为 `local:<名称>` | [UUID、软删除记录与其他引用的导出矩阵](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L506)；[真实目录响应保留软删除名称](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/crates/backend/src/skill/package_tests.rs#L55) | `Covered` |
| 导出后相同的引用在节点内合并 | [本地 ID 与已有的 local: 引用合并为一条](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L528) | `Covered` |
| 其他引用原样导出 | [导出矩阵，含图里已有的 `local:` 引用](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L506)；[草稿与已发布实际写出的文件](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L4509) | `Covered` |
| 导出不改写本机图 | [导出前后完整图相等](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L506) | `Covered` |
| 导出再导入后插件 Skill 来源保留，缺插件时按插件 ID 提示安装 | [导出保留 plugin: 引用](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L456)、[安装查询使用插件 ID](https://github.com/ora-space/desktop/blob/bb31a1b3e3746cd481abc7f192bbbb6573e973ce/packages/app-shell/src/features/workflow-editor/workflow-skill-reference.test.ts#L41) 仅分段覆盖；尚无导出文件在另一目录状态下导入并跳转安装的完整断言 | `Partial` |

### 决策依据

- [工作流 Skill 绑定改存 Catalog ID](../../../../../decisions/desktop/plugin/category/workflow/20261126-workflow-skill-binding-by-catalog-id.md)
  D4 第 1–4 条与不变量 7、8。
- [导出工作流时本地 Skill 写成 `local:<名称>`](../../../../../decisions/desktop/plugin/category/workflow/20261216-portable-local-skill-reference.md)
  D1 与不变量 1。

## Local References Must Resolve Only To The Local Skill Library

### 风险

`local:<名称>` 表示作者选的是本地 Skill。解析时如果当作裸名称，接收方同时有本地和插件 Skill 就会歧义；如果在
本地没有或不可用时改用同名插件 Skill，工作流会运行作者没有选过的内容，用户却不知情。

### 前置状态

- 分别准备以下目录：本地与插件有同名可用 Skill；只有同名插件 Skill；本地同名 Skill 不可用或无法读取，另有可用的
  同名插件 Skill；本地同名 Skill 已软删除，另有可用的同名插件 Skill。
- 工作流节点启用 `local:<名称>`，另有大小写不同、名称为空、名称含 `/` 或 `:` 的样例。
- 另有一个节点同时以 `local:<名称>` 和本地 UUID 启用同一个 Skill。
- 另有一个升级前创建的运行，冻结记录把 `local:<名称>` 指向插件 Skill 的 Catalog ID；升级后本地已有同名可用 Skill。

### 触发

1. 对每个样例检查导入依赖报告、编辑器、运行页和卸载插件前的影响检查，再创建运行。
2. 恢复升级前创建的那个运行。

### 必须成立

- 本地有可用的同名记录时使用它，名称按 ASCII 大小写不敏感比较，冻结记录保存它的 Catalog ID。
- 本地记录不可用或无法读取时，照实报告该状态并拒绝启动。
- 本地没有记录、记录已软删除或名称不合法时，报 `missing`，启动以 `workflow_skill_not_found` 拒绝。
- 界面显示名称和“本地”来源，缺失时也是如此。
- 同一节点的多条引用指向同一个 Skill 时只交付一次，不算调用名冲突。
- 已创建的运行按冻结的 Catalog ID 恢复，不按新规则重新绑定：升级前冻结到插件 Skill 的，恢复后仍使用它。

### 禁止结果

- `local:` 引用解析到插件 Skill，或被报为 `ambiguous`。
- 界面或启动错误直接显示 `local:<名称>`。
- 卸载插件时，把只用 `local:` 引用的工作流列为受影响。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 前端与后端按同一组样例把 `local:` 引用只解析到本地库 | [后端共享样例](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/crates/backend/src/workflow/run/prerequisites/tests.rs#L562)、[前端同一样例](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-skill-reference.test.ts#L29) | `Covered` |
| 本地记录不可用、已软删除或名称不合法时不改用插件 Skill | [软删除记录](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/crates/backend/src/workflow/run/prerequisites/tests.rs#L266)；[共享样例中的不可用与不合法名称](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/crates/backend/src/workflow/run/prerequisites/tests.rs#L562)。尚缺两种直接断言：本地 Skill 不可用、同时有同名可用的插件 Skill；`local:` 引用命中读取失败（`unknown`）的本地记录 | `Partial` |
| 同一节点内指向同一 Skill 的引用只交付一次 | [本地 ID 与 local: 引用派发为一条](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/crates/backend/src/workflow/run/executor.rs#L1043) | `Covered` |
| 编辑器、依赖报告和启动错误显示名称与“本地”来源 | [未解析的本地 Skill 显示名称与来源](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-skill-reference.test.ts#L96)；[启动错误](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/i18n/contract-error.test.ts#L194)。依赖报告没有直接断言完整的显示文字 | `Partial` |
| 只用 `local:` 引用的工作流不受卸载同名插件影响 | [共享样例只验证 `local:` 引用不解析到插件 Skill](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-skill-reference.test.ts#L29)。尚无直接断言覆盖卸载影响检查 | `Partial` |
| 恢复升级前把 `local:` 引用冻结到插件 Skill 的运行时，仍使用冻结的 Catalog ID | 尚无直接断言 | `Missing` |

### 决策依据

- [导出工作流时本地 Skill 写成 `local:<名称>`](../../../../../decisions/desktop/plugin/category/workflow/20261216-portable-local-skill-reference.md)
  D2 与不变量 2、3、8、9。

## Replacing A Missing Local Skill Must Be Confirmed And Cover The Whole Workflow

### 风险

本地缺少 Skill 时，自动换成同名插件 Skill 会让用户不知情地运行别的内容；要求逐个节点重选，节点多时又难以完成。
替换还会改写图：处理不当会漏掉节点、把用户没写完的改动一起发布，或与打开着的编辑器互相覆盖。

### 前置状态

- 工作流有多个节点以 `local:<名称>` 绑定同一个 Skill，包含大小写不同的写法和禁用的绑定；本地没有它。
- 分别准备一个、多个和没有同名可用插件 Skill 的目录。
- 从导入结果窗口替换时，分别准备草稿与已发布版本一致、只有顶层 `viewport` 不同、草稿有未发布改动、编辑器正打开该工作流且有未保存改动的状态。

### 触发

1. 分别从导入预览、导入结果窗口和编辑器节点确认替换。
2. 确认前，让本地 Skill 恢复可用，或让所选插件 Skill 被卸载。
3. 在导入结果窗口替换的写入期间操作编辑器；同时替换同一次导入的两个工作流；让另一个窗口在此期间只平移画布、
   保存其他改动或发布同一个工作流；让发布失败。
4. 在编辑器确认替换后，目录重新读取完成前打开版本预览。

### 必须成立

- 只有一个候选时默认选中，有多个时由用户选择，没有时给出导入本地 Skill 的入口。
- 一次确认改写这份工作流中指向该 Skill 的全部 `local:` 引用，启用状态不变；节点内重复的合并，任一条启用则启用。
- 确认时重新解析；原引用已不缺失或所选候选已不可用时，不写入。
- 导入预览中的替换与创建一起生效；导入结果窗口的替换更新草稿并发布新版本；编辑器的替换只改草稿，撤销一次全部恢复。
- 从导入结果窗口替换时，草稿更新和新版本发布同时成功，或同时不生效。
- 当前发布的仍是预期快照，且草稿与它内容相同或只有顶层 `viewport` 不同时，允许替换，并保留草稿当前的视口。
- 当前发布的快照已变化，或草稿有其他内容差异时，返回冲突，不更新也不发布，引导去编辑器。
- 改写只改匹配绑定的引用，其他字段的值不变，包括超出 64 位的整数和高精度小数。
- 编辑器打开着该工作流时，先保存未保存的改动；写入期间不接受编辑，写完加载新草稿。每个工作流分别保护。

### 禁止结果

- 没有用户确认就改写引用。
- 改写已发布的版本，或发布用户草稿中的其他改动。
- 用户的编辑与替换结果互相覆盖。
- 提示替换成功，草稿却没有保存替换结果。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 候选的列出与默认选择，没有候选时的入口 | [只列出同名可用的插件 Skill](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-skill-replacement.test.ts#L42)；[单个预选、多个不选](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-skill-replacement.test.ts#L71)；[编辑器中的导入入口](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L5004) | `Covered` |
| 一次确认覆盖全部引用，包括大小写不同和禁用的绑定，并合并重复 | [改写所有节点与写法](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-skill-replacement.test.ts#L112)；[合并已有的绑定](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-skill-replacement.test.ts#L139)；[导入结果窗口把每种写法都交给共用操作](https://github.com/ora-space/desktop/blob/0f23fbd30fddb5db9d654494ee1bf2d6560d32d6/packages/app-shell/src/features/workflow-editor/workflow-skill-replacement.test.ts#L163)；[共用操作合并本次改写产生的重复绑定](https://github.com/ora-space/desktop/blob/777e914ead811af265d0ae920d811e30d72862b7/crates/application/src/workflow/skill_rewrite.rs#L398) | `Covered` |
| 确认时重新解析，状态变化后不写入 | [导入结果窗口发现候选消失后不写入](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5895)；[校验函数在本地 Skill 恢复可用后拒绝原替换计划](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-skill-replacement.test.ts#L90)；[复查目录期间打开版本预览，返回草稿后仍可替换](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L5031)；[共用操作拒绝不可用的候选](https://github.com/ora-space/desktop/blob/777e914ead811af265d0ae920d811e30d72862b7/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L335)。尚缺本地 Skill 恢复可用后，从入口确认替换仍不写入的直接断言 | `Partial` |
| 三个入口各自的写入、发布与撤销行为 | [导入预览](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L4792)；[导入结果窗口更新草稿并发布](https://github.com/ora-space/desktop/blob/0f23fbd30fddb5db9d654494ee1bf2d6560d32d6/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5774)；[导入结果窗口只调用共用操作](https://github.com/ora-space/desktop/blob/0f23fbd30fddb5db9d654494ee1bf2d6560d32d6/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5821)；[草稿有未发布改动](https://github.com/ora-space/desktop/blob/0f23fbd30fddb5db9d654494ee1bf2d6560d32d6/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5871)；[编辑器一步撤销](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L5108)。尚缺导入预览首次发布的快照已替换引用，以及编辑器替换时不发布新版本的直接断言 | `Partial` |
| 改写草稿与发布在同一个事务内完成，任一步失败都不生效；发布快照变化，或草稿在忽略顶层 `viewport` 后仍有差异时，返回冲突且不写入 | [成功时草稿与新快照一致、旧快照不变](https://github.com/ora-space/desktop/blob/777e914ead811af265d0ae920d811e30d72862b7/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L239)；[后端拒绝不可用候选和预检失败，草稿有未发布改动时返回冲突且保留草稿和当前发布快照](https://github.com/ora-space/desktop/blob/777e914ead811af265d0ae920d811e30d72862b7/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L335)；[导入结果窗口在后端拒绝时不写入](https://github.com/ora-space/desktop/blob/0f23fbd30fddb5db9d654494ee1bf2d6560d32d6/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5976)；[草稿有未发布改动时引导去编辑器](https://github.com/ora-space/desktop/blob/0f23fbd30fddb5db9d654494ee1bf2d6560d32d6/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5871)。尚缺直接断言，覆盖候选不可用或预检失败后草稿不变、预期快照已不是当前发布版本时返回冲突、v3 草稿仅有 `graph.viewport` 差异时返回冲突且不写入，以及事务中途写入失败时整体回滚 | `Partial` |
| 发布快照未变、草稿只有顶层 `viewport` 不同时替换成功，更新后的草稿和新发布的快照都保留替换前草稿的 `viewport` | [后端忽略顶层 `viewport` 差异后发布](https://github.com/ora-space/desktop/blob/777e914ead811af265d0ae920d811e30d72862b7/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L239)；[基线比较忽略顶层 `viewport`、字段顺序和格式差异](https://github.com/ora-space/desktop/blob/777e914ead811af265d0ae920d811e30d72862b7/crates/application/src/workflow/skill_rewrite.rs#L371)；[使用内存后端时，导入结果窗口替换后保留移动后的视口](https://github.com/ora-space/desktop/blob/0f23fbd30fddb5db9d654494ee1bf2d6560d32d6/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5912)。尚缺真实后端保存的草稿和新快照均保留替换前草稿视口的直接断言 | `Partial` |
| 改写不改变其他字段的值，包括超出 64 位的整数和高精度小数 | [改写保留数字原文](https://github.com/ora-space/desktop/blob/777e914ead811af265d0ae920d811e30d72862b7/crates/application/src/workflow/skill_rewrite.rs#L398)；[发布的新快照保留超出 64 位的整数和高精度小数](https://github.com/ora-space/desktop/blob/777e914ead811af265d0ae920d811e30d72862b7/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L239)；[前端不自己写图，只调用共用操作](https://github.com/ora-space/desktop/blob/0f23fbd30fddb5db9d654494ee1bf2d6560d32d6/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5821) | `Covered` |
| 导入结果窗口只要求所选插件 Skill 可用，其他引用可以继续缺失 | [后端 `new_references_only` 在有其他缺失和歧义绑定时照常发布](https://github.com/ora-space/desktop/blob/777e914ead811af265d0ae920d811e30d72862b7/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L513)；[导入结果窗口在另一个本地 Skill 保持缺失时发布](https://github.com/ora-space/desktop/blob/0f23fbd30fddb5db9d654494ee1bf2d6560d32d6/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5953) | `Covered` |
| 替换与打开着的编辑器不互相覆盖，多个工作流分别保护 | [写入期间不接受编辑](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L4937)；[其他工作流仍可编辑](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L4985)；[编辑器保存失败时不写入](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5967)。尚缺以下场景的直接断言：同时替换同一次导入的两个工作流；另一个窗口在替换期间只平移画布、保存其他改动或发布同一个工作流 | `Partial` |

### 决策依据

- [导出工作流时本地 Skill 写成 `local:<名称>`](../../../../../decisions/desktop/plugin/category/workflow/20261216-portable-local-skill-reference.md)
  D3 与不变量 4、5、6。

## Local Skill Digest Must Only Remind And Stay Stable Across Machines

### 风险

文件只带名称，接收方同名的本地 Skill 内容可能不同。两端的计算稍有差异，就会把相同的内容报为不同；如果摘要
影响启动，用户改过自己的 Skill 后工作流就不能用了。

### 前置状态

- 固定样例目录，包含 CRLF 文本、二进制文件、非 ASCII 路径和应忽略的系统文件；样例摘要由独立实现算出。
- 另有含符号链接、特殊文件、非 UTF-8 文件名，以及路径规范化后相同的目录。
- 接收方的同名本地 Skill 分别与作者的相同、不同、不可用。

### 触发

导出使用该 Skill 的工作流，再在接收方从导入预览和导入结果窗口查看依赖报告，并启动。

### 必须成立

- 导出文件顶层的 `skillDigests` 以 `local:<名称>` 为键记录摘要；不能生成摘要的不写，不阻止导出。
- 相同内容在不同系统上得到相同摘要，不受 CRLF、文件名的 Unicode 形式和系统文件影响。
- 摘要不同时提示“本地的内容和作者的不同”，状态仍是 `installed`，不计入阻断，启动照常。
- 没有摘要、算法前缀不认识或本机计算失败时，不提示也不报错。

### 禁止结果

- 摘要影响解析、预检或冻结结果。
- 改变计算规则而不更换算法前缀。
- 提示声称哪一方的版本更新。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 摘要与独立算出的固定样例一致 | [固定样例](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/crates/utils/src/directory/content_digest/tests.rs#L48)；[忽略系统文件与换行差异](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/crates/utils/src/directory/content_digest/tests.rs#L54)。尚未在真实的 Windows、macOS、Linux 之间比对 | `Partial` |
| 导出文件顶层的 `skillDigests` 以 `local:<名称>` 为键记录摘要 | [草稿与已发布版本实际写出的摘要](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L4509) | `Covered` |
| 不能稳定表示的目录不生成摘要，也不阻止导出 | [链接（仅 Unix）](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/crates/utils/src/directory/content_digest/tests.rs#L101)；[规范化后重名（仅 Linux）](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/crates/utils/src/directory/content_digest/tests.rs#L116)；[不可用的包没有摘要](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/crates/backend/src/skill/package_tests.rs#L93)；[已删除 Skill 省略摘要且文件仍写出](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L4589)；[超过导入上限时省略](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L621)。尚缺以下直接断言：特殊文件和非 UTF-8 文件名不生成摘要；目录因含链接、规范化后重名或读取失败而算不出摘要时，导出仍写出文件 | `Partial` |
| 两个导入入口只在内容不同时提醒，且不计入阻断 | [导入预览的三种情况](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L4855)；[导入结果窗口在摘要不同时提醒且不显示阻断横幅](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L5995)；[不认识的摘要格式不参与比较](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/workflow-skill-digest.test.ts#L14)；[重新读取失败时撤下提醒](https://github.com/ora-space/desktop/blob/231b54cb9d2624df1b3efcedfb544f4948ca81c8/packages/app-shell/src/features/workflow-editor/use-local-skill-digests.test.tsx#L26)。尚缺导入结果窗口在摘要相同或无法比较时不提醒的直接断言 | `Partial` |

### 决策依据

- [导出工作流时本地 Skill 写成 `local:<名称>`](../../../../../decisions/desktop/plugin/category/workflow/20261216-portable-local-skill-reference.md)
  D4 与不变量 7。

## Skill Archive Import Must Converge Plugin Name Collisions And Reject Stale Commits

### 风险

用户导入 Skill 压缩包时若未感知已安装插件的同名 Skill，会无预警落盘重复的本地副本并立即触发旧工作流裸名称歧义；预检与提交之间若插件安装、内容或重命名目标发生变化而未拦截，则会静默覆盖或制造未预期的同名冲突。

### 前置状态

- 导入压缩包包含仅与插件同名的多个候选、同时与本地库和插件同名的候选，以及原为 `Ready` 的候选。比对样本覆盖摘要一致、内容不同、摘要计算失败，以及多个可用插件同名且只有其中一个摘要一致。
- 准备在预检后、提交前发生的并发变化：新安装与 `Ready` 候选同名的插件、变更已识别插件的内容或安装状态、以及占用重命名目标新名称。

### 触发

1. 执行 Skill 压缩包导入预检，分别查看「与本地库同名冲突」区与「仅与已安装插件同名」区的展示、默认决定和批量操作。
2. 对插件同名候选分别选择跳过、仍导入为本地副本、以及另存为新名称（含非法名称、跨本地/同批次/插件大小写不敏感重名）并提交；尝试提交缺少决定的请求。
3. 在预检后制造上述三类漂移，再提交原导入会话。

### 必须成立

- 本地冲突区保持不预选、不自动覆盖且批量操作仅作用于本地冲突项；同时命中本地与插件的候选归入本地冲突区并附轻提示；仅插件同名候选在独立分区展示。
- 仅插件同名区达到两项时提供本区批量操作，执行后本地冲突项的决定不变。
- 至少一个可用同名插件 Skill 的摘要一致时默认勾选跳过，界面说明匹配到的插件。所有比对均不同或无法计算时默认推荐跳过，提供跳过 / 仍导入为本地副本 / 重命名导入三选一。
- 重命名导入校验 `parse_manifest` 合法性与跨本地/同批次/已安装插件的大小写不敏感唯一性，落盘时最小侵入重写 `SKILL.md` frontmatter 的 `name:`。
- 候选缺少所属分区要求的决定时，后端返回 `DecisionMissing`。同时命中本地与插件时，提交本地冲突区的 `Overwrite` 或 `Skip` 即满足决定要求，并沿用本地冲突校验。
- commit 阶段仅插件同名候选的同名状态或摘要变化、`Ready` 候选被新装同名插件命中、或重命名新名称已被占用时，该候选返回 `StaleConflict` 且不写入目录记录。同批次其他候选照常处理。

### 禁止结果

- 摘要计算失败被误判为内容一致。
- 同时命中本地与插件的候选出现两套冲突操作按钮。
- 预检与提交之间发生漂移仍静默落盘。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 本地冲突区与仅插件同名区分区、同时命中归入本地冲突区并附轻提示 | [双重同名归本地区](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/application/src/skill_import/tests.rs#L1874)；[独立分区与匹配插件展示](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L1577) | `Covered` |
| 两个冲突区的批量操作各自只作用于本区 | [插件批量操作隔离](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L1577)；[本地批量操作](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L1260)。尚缺两区同时存在时，本地批量操作保留插件同名项决定的直接断言 | `Partial` |
| 摘要一致时默认勾选跳过并说明匹配插件，含多个同名插件中仅一个一致的情况；无匹配时默认推荐跳过并提供三选一 | [逐插件摘要及显式决定](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/application/src/skill_import/tests.rs#L1654)；[匹配插件展示](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L1577)；[默认跳过](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L1630)。尚缺摘要计算失败时界面默认行为的直接证据 | `Partial` |
| 仅要求所属分区的决定，缺少时报 `DecisionMissing`；双重同名沿用本地冲突校验 | [缺少决定](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/application/src/skill_import/tests.rs#L643)；[插件同名显式决定](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/application/src/skill_import/tests.rs#L1654)；[双重同名](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/application/src/skill_import/tests.rs#L1874) | `Covered` |
| 重命名导入合法性与跨源大小写不敏感查重，落盘重写 `SKILL.md` `name:` | [重命名与查重](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/application/src/skill_import/tests.rs#L1909)；[BOM 正文保留](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/application/src/skill_import/tests.rs#L2005)；[已安装名称查重](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L1644)。尚缺非法名称和跨源大小写变体全部路径的直接断言 | `Partial` |
| commit 阶段覆盖三类漂移，只有发生漂移的候选返回 `StaleConflict` 且不写入目录记录 | [三类漂移及独立候选](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/application/src/skill_import/tests.rs#L1803)；[包提升后名称抢占](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/application/src/skill_import/tests.rs#L1715)；[恢复失败回滚后并发编辑保存生效](https://github.com/ora-space/desktop/blob/10b57de6e7d46d3beb1d8f5d52df1bb7c85ff1a1/crates/application/src/skill_import/tests.rs#L2041)。验证恢复候选返回 `StaleConflict`、其他候选成功且编辑保存等待回滚结束，最终目录记录及包内容保留用户修改。尚缺仅可用性变化的直接验证 | `Partial` |

### 决策依据

- [跨来源同名 Skill 导入智能收敛与工作流裸名称歧义一键消歧](../../../../../decisions/desktop/plugin/category/workflow/20261217-skill-import-convergence-and-workflow-disambiguation.md)
  D2 与不变量 2、3。

## Workflow Bare Name Disambiguation Must Resolve The Whole Graph And Publish Atomically

### 风险

工作流包含多个裸名称歧义时，只报第一个歧义会迫使用户反复弹窗或逐节点修改；消歧改写若允许选中不可用候选、遗漏同组写法、改动图内其他数字、跳过发布前完整 Skill 预检，或在草稿有未发布改动时自动发版，会破坏运行确定性与快照基线。

### 前置状态

- 工作流可执行图包含多个存在裸名称歧义的 Skill 引用，覆盖大小写变体和历史 `ns:name`。图中另有禁用绑定、精确绑定（`local:`、`plugin:`、Catalog ID）和独立解析的 `<ns>/<id>` 引用。
- 候选同时包含 `available`、`unavailable` 和 `unknown` 状态。
- 分别准备只有多 Skill 插件的 `<ns>/<id>` 歧义、该歧义与可处理的裸名称歧义共存、以及某个裸名称歧义组没有 `available` 候选的图。均使用当前已发布快照，草稿与之相同。
- 分别准备：新建运行且目标为当前已发布快照（草稿一致或仅顶层 `viewport` 不同）、历史快照、续跑、草稿有未发布改动、改写后图仍存在缺失/不可用或调用名冲突、以及发布成功但后续启动失败的状态。

### 触发

1. 从工作流运行入口新建运行，分别检查启动预检错误，以及运行入口展示的弹窗或编辑器引导。
2. 选择本地或插件 `available` 候选并确认一键消歧发布后启动；在历史快照、续跑或草稿存在未发布改动时触发消歧。
3. 在确认前让所选候选失效，或让改写后的图触发缺失/不可用/调用名冲突，或让另一窗口修改草稿/发布新版本。
4. 让改写发布事务成功但后续启动失败，再触发重试启动。

### 必须成立

- 启动预检仍在首个歧义处拒绝，返回单个节点的 `workflow_skill_ambiguous { nodeId, nodeTitle, skillRef, candidates }`。运行入口收到错误后另做整图解析，收集全部裸名称歧义，按 ASCII 大小写不敏感规范化名称分组（历史 `ns:name` 落入名称匹配时按末段归组）。`<ns>/<id>` 独立解析，不参与批量改写。
- 遇到多 Skill 插件的 `<ns>/<id>` 歧义或任一组没有 `available` 候选时，说明原因并引导去编辑器定位对应节点，草稿和已发布快照均保持原样。
- 仅允许选择 `available` 候选（`unavailable` / `unknown` 仅只读展示）；选本地写入 `local:<名称>`，选插件写入 `plugin:<id>:<name>`。
- 本入口列全同组全部旧引用（含大小写变体、历史 `ns:name` 与禁用绑定）交给共用改写发布操作，保留启用状态并合并同节点重复绑定，不改动图内其他数字（含超 64 位整数与高精度小数）。
- 仅新建运行、目标为当前已发布快照且草稿除顶层 `viewport` 外无差异时自动改写发布；历史快照、续跑或草稿有未发布改动时拦截并引导去编辑器。
- 发布前重新解析所选候选并对改写后的图执行与启动相同的完整 Skill 预检（含歧义、缺失/不可用、调用名冲突），任一不通过或基线冲突时均不写入、不发布。
- 事务成功后失效草稿缓存、通知已打开编辑器重新加载，并显式以新快照 ID 启动；发布成功但启动失败时保留新版本，重试使用新快照 ID 且不重复发版。

### 禁止结果

- 允许选中 `unavailable` 或 `unknown` 候选，或将本地选择改写为本机 UUID。
- 改写 `<ns>/<id>` 或改动图内超 64 位整数/高精度小数。
- 仅有 `<ns>/<id>` 歧义时弹出空弹窗，或在一种歧义无法处理时只改写并发布其余组。
- 未通过完整 Skill 预检、存在基线冲突或草稿有未发布改动时仍写入或发布新版本。
- 发布成功但启动失败后重试再次发布重复版本。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 启动预检在首个歧义处返回既有的单节点错误，再由运行入口单独解析整图 | [创建、启动和快照切换单节点错误](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/backend/src/workflow/run/operations/precheck_tests.rs#L930)；[收到预检错误后检查整图](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-run/workflow-skill-disambiguation-dialog.test.tsx#L81) | `Covered` |
| 整图一次性收集全部裸名称歧义并按规则分组，`ns:name` 归组、`<ns>/<id>` 独立且不参与改写 | [整图分组、历史引用与禁用绑定](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L111)；[二次检查歧义消失后使用原快照](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-run/workflow-skill-disambiguation-dialog.test.tsx#L326) | `Covered` |
| `<ns>/<id>` 歧义单独出现或与裸名称歧义共存、以及某组没有可用候选时，说明原因并定位节点，不弹窗、不改写、不发布 | [混合歧义整图定位](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-run/workflow-skill-disambiguation-dialog.test.tsx#L400)；[无可用候选](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-run/workflow-skill-disambiguation-dialog.test.tsx#L477)；[编辑器选中仍存在节点](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L676)。尚缺只有多 Skill 插件歧义的独立界面断言 | `Partial` |
| 仅可选 `available` 候选，本地写 `local:<名称>`、插件写 `plugin:<id>:<name>` | [禁用不可用候选](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-run/workflow-skill-disambiguation-dialog.test.tsx#L81)；[本地和插件目标格式](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L111)；[大写插件名称使用规范 ID](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L452)。尚缺 unknown 候选独立断言 | `Partial` |
| 列全同组旧引用调用共用事务改写并合并重复绑定，不改动图内其他数字 | [完整旧引用](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L111)；[整组映射提交](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-run/workflow-skill-disambiguation-dialog.test.tsx#L81)；[原子发布及数字保留](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L239)；[合并重复绑定并保留启用状态](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/application/src/workflow/skill_rewrite.rs#L398) | `Covered` |
| 自动发版前置条件（新建/当前快照/仅忽略顶层 `viewport`）与历史快照/续跑/未发布草稿的编辑器引导。续跑定位合并预检节点 ID 与目标快照检查返回的节点 ID，并去重 | [未发布草稿引导](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-run/workflow-skill-disambiguation-dialog.test.tsx#L264)；[续跑检查所选快照并去重定位节点](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-run/resume-run-dialog.test.tsx#L127)；[临时展开不改保存值](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L627)；[顶层视口差异](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L239)。尚缺历史快照、v3 内层视口差异，以及整图检查成功但结果遗漏预检节点时仍保留该节点的直接断言 | `Partial` |
| 发布前重查候选与完整 Skill 预检（歧义、缺失/不可用、调用名冲突），失败或基线冲突时原子回滚不写入不发布 | [候选、预检和基线失败](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/crates/backend/src/workflow/run/prerequisites/disambiguation_tests.rs#L335)。尚缺事务中间失败整体回滚及每类预检失败独立断言 | `Partial` |
| 成功后草稿缓存失效、编辑器重载并显式以新快照 ID 启动；发布成功但启动失败时保留新版本且重试不重复发版 | [编辑器协调及新快照重试](https://github.com/ora-space/desktop/blob/b73e3b5a3e4b91f0215a1fbaa3b2585499972500/packages/app-shell/src/features/workflow-run/workflow-skill-disambiguation-dialog.test.tsx#L81)。尚缺真实后端与多窗口联动的直接断言 | `Partial` |

### 决策依据

- [跨来源同名 Skill 导入智能收敛与工作流裸名称歧义一键消歧](../../../../../decisions/desktop/plugin/category/workflow/20261217-skill-import-convergence-and-workflow-disambiguation.md)
  D1、D3、D4 与不变量 1、4、5、6、7、8。
