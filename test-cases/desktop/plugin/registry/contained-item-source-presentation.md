# 包含子项的插件展示来源插件

依据[包含子项的插件展示来源插件](../../../../decisions/desktop/plugin/registry/20261216-contained-item-source-presentation.md)
（`implemented`）。证据取自 desktop main 合入实现后的提交 `5ebd9cff`，写作测试文件路径加用例名，路径省略
`packages/app-shell/src/` 前缀。
来源分类与市场标签的计算由[插件来源展示与市场标签](origin-presentation.md)承接，这里不重复。

## Skills of Different Plugins Never Share a Source Line

### 风险

同名 Skill 只能靠来源文字区分。只写市场时，同一市场的两个插件分不开；只写插件名时，官方插件和它的 fork
分不开；两个插件连显示名和市场都相同时，两段都写仍然分不开。三个选择界面各自拼来源文字，也会让同一个
Skill 在不同界面看起来像两个。用户选错后执行的是另一份说明，界面上看不出来。

### 前置状态

- 已安装插件各带一个同名 Skill：同一市场的两个不同名插件；显示名相同、市场不同的官方插件与 fork；显示名和
  来源标签都相同、identifier 不同的两个插件。
- 另有一个同名的本地 Skill，以及一个查不到已安装记录的插件所提供的 Skill。

### 触发

分别打开聊天 `/` 菜单、设置的技能页、工作流 Agent 节点的 Skill 选择器和已选列表。

### 必须成立

- 插件 Skill 的来源写“插件显示名 · 来源标签”，无论当前有没有重名。
- 显示名和来源标签都相同的已安装插件写成“identifier (显示名)”，其他插件的来源文字不受影响；显示名等于
  identifier 时只写一次。
- 查不到已安装记录时用 plugin ID 的 identifier 段代替显示名。
- 本地 Skill 在 `/` 菜单和技能页写“用户”，在工作流编辑器写“本地”。
- 同一个插件 Skill 在三处的来源文字相同。

### 禁止结果

- 市场标签未降级时，两个不同的已安装插件的 Skill 来源文字相同。
- 来源文字或 tooltip 显示 namespace、Canonical Plugin ID 或摘要后缀。

绑定缺失或读取失败使标签降级为 slug 时，跨市场的同名插件不保证可区分，见
[降级用例](origin-presentation.md#missing-or-unreadable-bindings-degrade-origin-without-failing-the-query)。

### 验证义务与证据

| 义务 | 所需直接证据 | 状态 |
|---|---|---|
| 三处都写插件名和来源标签，且同一 Skill 的文字一致 | `/` 菜单：`features/chat/chat-view.test.tsx` `tells namesake Skills apart by their origin tags in the slash menu`；技能页：`features/settings/atoms-settings.test.tsx` `labels every Skill with its origin and opens a plugin Skill's plugin from the tag`；工作流：`features/workflow-editor/workflow-skill-reference.test.ts` `names the plugin and its marketplace without exposing the namespace`。三处分别断言，没有用同一个 Skill 对比三处文字 | `Partial` |
| 只有显示名和来源标签都相同的插件补 identifier | `state/hooks/use-installed-plugins.test.tsx` `adds identifiers only to plugins whose name and marketplace are both shared` 证明命名规则；没有断言显示名等于 identifier 的情况，也没有在界面上断言补充后的文字 | `Partial` |
| 没有已安装记录时用 identifier 段，不显示 namespace | `/` 菜单与技能页同上两个用例，均断言页面不含摘要后缀；工作流编辑器没有对应断言 | `Partial` |
| 本地 Skill 不写成插件来源 | 第一行的三个用例分别断言“用户”“用户”“本地” | `Covered` |

### 决策依据

D1；不变量 1、4、6。

## Cut-Off Names and Sources Remain Readable in Full

### 风险

插件名和市场标签的长度都不可控。来源与名称争宽度会把名称截断；两段来源作为整体截断会让市场名完全消失，
两行重新变得一样。提示如果在菜单重渲染时关闭，或把长说明截掉，用户仍然看不到全文。

### 前置状态

Skill 名、插件显示名、来源标签和说明都超过所在行的宽度；另有一段较短的来源标签与长插件名搭配。

### 触发

在 `/` 菜单、技能页、市场卡片、已安装插件列表和工作流编辑器的 Skill 列表中查看并悬停这些条目。

### 必须成立

- 名称独占一行，来源在下一行。
- 来源放不下时两段各自截断，较短的一段保持完整。
- 被截断的名称和来源悬停可见全文；没有被截断的普通文字不弹出重复提示。
- `/` 菜单的高亮项变化时提示保持打开；长说明可以在提示内滚动读完，来源始终可见。

### 禁止结果

- 来源占用名称所在行的宽度。
- 同一元素先后弹出两个提示。

### 验证义务与证据

| 义务 | 所需直接证据 | 状态 |
|---|---|---|
| 普通名称和说明只在被截断时提示全文；工作流里分段截断的来源也能悬停查看全文 | `components/overflow-text.test.tsx` `reveals the full text on hover once it is cut off`、`reveals the full text once a part that truncates itself is cut off`、`stays quiet while the whole text is visible` 证明组件的截断判断和全文提示；尚未在工作流 Skill 列表中断言分段来源的悬停全文 | `Partial` |
| 来源标签无论是否截断，tooltip 都先写完整来源，再写说明 | `features/settings/origin-tag.test.tsx` `spells out a marketplace label in the tooltip, where it is never cut off` 证明市场标签先于说明出现；尚未断言带插件名的完整来源及标签截断后的提示 | `Partial` |
| 来源放不下时短的一段保持完整 | 尚无自动化证据；jsdom 不计算宽度，需要真实布局 | `Missing` |
| `/` 菜单提示在重渲染后保持打开，长说明可滚动 | 尚无自动化证据；提示关闭的问题只在真实浏览器里复现 | `Missing` |

### 决策依据

D2、D3；不变量 2、3。

## Pack Attribution Follows the Ownership Journal and Survives Delisting

### 风险

安装集合包时已经存在的插件不归它所有。如果界面按市场里的成员清单推断，会把用户自己装的插件标成集合包带入，
让人误以为卸载集合包会移除它。市场源被移除后，集合包的标题和标签都没有来源可查，两个市场的同名集合包连同
卸载入口会完全一样，用户可能卸错。

### 前置状态

- 所有权日志中一个集合包有 `managed_by_pack` 和 `pre_existing` 两种成员。
- 两个市场各装了一个 identifier 相同的集合包，随后两个市场源都被移除。

### 触发

打开已安装插件列表、集合包区和集合包卸载确认。

### 必须成立

- 只有 `managed_by_pack` 的成员标注来源集合包。
- 集合包名取自市场列表，查不到时只写 `packId` 的 identifier 段。
- 市场列表加载完成后仍查不到的集合包，显示所有权日志记录的 canonical URL；加载完成前不显示。
- 集合包区和卸载确认中，成员写“插件显示名 (identifier)”；两者相同或插件已不在时只写 identifier。

### 禁止结果

- `pre_existing` 成员被标注为由集合包带入，或前端从市场成员清单推断归属。
- 两个市场的同名集合包在集合包区看起来完全相同。
- 集合包名或成员名显示 namespace。

### 验证义务与证据

| 义务 | 所需直接证据 | 状态 |
|---|---|---|
| 归属只取自 `managed_by_pack` | `features/settings/pack-members.test.ts` `attributes a plugin only to a pack that brought it in`；界面：`features/settings/plugins-settings.test.tsx` `attributes installed plugins to the Pack that brought them in` | `Covered` |
| 已下架的同名集合包按日志地址区分 | `features/settings/plugins-settings.test.tsx` `shows the journaled source of installed Packs that are no longer listed` | `Covered` |
| 市场列表加载完成前不显示地址 | 尚无 | `Missing` |
| 成员名与集合包名不显示 namespace | `features/settings/pack-members.test.ts` `names a member by its plugin and never by its namespace` | `Covered` |

### 决策依据

D4；不变量 4、5。所有权边界继承
[Pack 前端呈现](../../../../decisions/desktop/plugin/extension-pack/20260916-pack-frontend-presentation.md)不变量 1。
