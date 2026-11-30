# 插件来源展示与市场标签

依据[已实现的插件来源展示决策](../../../../decisions/desktop/plugin/registry/20261127-plugin-origin-presentation.md)。
证据取自 desktop main 合入实现后的提交 `9aa152f3`；Rust 证据写作 `crate::module::tests::函数名`，前端证据写作
测试文件路径加用例名。
[身份与 namespace 用例](identity-and-namespace.md)的证据保持各自范围，不推导本文新义务。

## Plugin Origin Is a Plugin-Level Attribute Carried by Every Origin-Bearing Response

### 风险

来源由 namespace 判定，语义是“首次引入该插件的来源”，不是当前市场源配置。如果实现按当前源列表判定，
或让前端从 namespace、plugin ID 推断，市场源被删除、禁用后来源会漂移，同一插件在不同界面显示不同来源；
如果来源挂在 Skill 上，同一插件的两个 Skill 有机会显示不同来源。本地 Skill 不属于任何插件，误归入插件
来源会让用户以为卸载某个插件能移除它。

### 前置状态

- 已安装插件覆盖三类 namespace：`official`（官方市场）、`local`（本地导入的 `.orax`）、派生 namespace
  （第三方市场）。
- 存在用户本地 Skill（`SkillSource::Local`）与各插件提供的 Skill。
- 市场列表含官方源与第三方源的条目。

### 触发

返回 `Skill`、`SkillDetails`、`InstalledPlugin`、`AvailablePlugin` 的各查询：Skill 列表与详情、已安装
插件列表及扫描、激活和停止响应、市场列表和索引同步响应。

### 必须成立

- `local` 判为本地包，`official` 判为官方，其余 namespace 判为第三方市场；判定只看 namespace，不看当前
  市场源配置。
- 插件提供的 Skill 与所属插件来源相同；本地 Skill 仍由 `SkillSource::Local` 表达，不是 `PluginOrigin`
  的变体。
- 所有上述响应都由后端填好 `origin`，复用同一套来源判定与标签规则。
- `AvailablePlugin` 只出现官方与第三方市场两类；顶层 `source_url` 保留，继续用于搜索。

### 禁止结果

- 市场源被删除、禁用或插件在当前市场里找不到时，已安装插件的来源改变。
- 前端从 namespace 或 plugin ID 推断来源，或显示原始 namespace。
- 同一插件的两个 Skill 来源不同；`AvailablePlugin` 出现本地包。

### 验证义务与证据

| 义务 | 所需直接证据 | 状态 |
|---|---|---|
| 保留与绑定的 namespace 按四类判定，第三方带 URL 与标签 | `ora_domain::plugin_origin::tests::classifies_reserved_and_bound_namespaces`；已安装列表同时含官方、已绑定派生与未绑定派生插件：`ora_plugin_lifecycle::tests::lists_installed_plugins_with_their_origins` | `Covered` |
| 插件 Skill 继承所属插件的来源 | `ora_application::skill::tests::listed_plugin_skills_inherit_their_plugins_marketplace_origin`；Skill 详情：`ora_backend::plugin_origins::tests::skill_details_carry_the_plugin_origin` | `Covered` |
| 市场条目装配 origin，顶层 `source_url` 保留 | `ora_backend::plugin::listing::tests::labels_a_third_party_listing_against_its_namesakes` 同时断言 `source_url` 与 `origin` | `Covered` |
| origin 的前后端序列化形状固定（kind 判别、camelCase 字段） | `ora_contracts::plugin::origin::tests::serializes_with_a_kind_tag_and_camel_case_fields`；`ora_contracts::skill::tests::serializes_plugin_skill_source_with_origin` | `Covered` |
| 扫描、激活/停止、索引同步等其余响应同样装配 origin | 激活与停止：`ora_plugin_lifecycle::tests::activate_and_stop_carry_the_derived_namespace_origin`；索引同步：`ora_backend::plugin_origins::tests::sync_available_projects_the_derived_namespace_origin`；扫描响应与列表共用投影，`ora_plugin_lifecycle::tests::package_discovered_after_startup_is_available` 按完整对象断言含 `origin` 的扫描响应 | `Covered` |
| 前端只渲染后端 origin，三处界面不显示 namespace | `/` 菜单：`packages/app-shell/src/features/chat/chat-view.test.tsx` `tells namesake Skills apart by their origin tags in the slash menu`；技能页：`packages/app-shell/src/features/settings/atoms-settings.test.tsx` `labels every Skill with its origin and opens a plugin Skill's plugin from the tag`（断言页面无摘要后缀）；市场卡片：`packages/app-shell/src/features/settings/plugins-settings.test.tsx` `labels each marketplace card with its source and tells a fork apart`。`/` 菜单用例只断言来源标签，未断言不显示 namespace | `Partial` |

### 决策依据

D1、D2 规则 1–3；不变量 1、2。来源语义继承来源派生 Namespace 决策 D3（首次引入该插件的来源）。

## Marketplace Labels Are Computed at Query Time and Unique Within the Comparison Set

### 风险

标签是用户区分不同来源同名插件的唯一手段。比较集合必须是全部绑定加默认 marketplace 的 canonical URL：
少了已删除源的绑定，两个已安装插件可能撞标签；少了默认源，官方市场的 fork 只显示 `marketplace`，和“官方”
放在一起看不出是谁的 fork。计算若理解 URL 结构、错位比较或撞名不回落，同样会让两个来源显示相同标签。

### 前置状态

比较集合为绑定表全部绑定的 canonical URL 加默认 marketplace 的 canonical URL；D3 例表的每一行是一组输入。

### 触发

后端在查询时对比较集合计算标签。

### 必须成立

- 仓库名唯一时直接取最后一段：`github.com/acme/awesome-plugins` → `awesome-plugins`。
- 同名 fork 用相邻段区分：`github.com/acme/marketplace`、`github.com/obsismc/marketplace` →
  `acme/marketplace`、`obsismc/marketplace`。
- 默认源 fork 行：默认源 `github.com/ora-space/marketplace` 与 `github.com/obsismc/marketplace` 并存时，
  fork 显示 `obsismc/marketplace`；默认源自身仍显示“官方”，不产生第三方标签。
- 同路径不同 host 带出 host：`github.com/acme/tools`、`gitlab.com/acme/tools` →
  `github.com/…/tools`、`gitlab.com/…/tools`。
- 非默认端口参与比较：`git.example.com:8443/scm/infra/registry`、`git.example.com/scm/infra/registry` →
  `git.example.com:8443/…/registry`、`git.example.com/…/registry`。
- 无单个区分段时回落完整 URL：`github.com/a/x/m`、`github.com/a/y/m`、`github.com/b/x/m` →
  `github.com/a/x/m`、`y/m`、`b/…/m`。
- 规则 5：不同位置选中的同名段渲染成相同文本时整组回落：`github.com/p/x/a/m`、`github.com/x/b/a/m`、
  `github.com/q/b/c/m` 前两个按规则 2 都得 `x/…/m`，整组回落为各自的完整 URL。
- 平台字面量照样显示：`dev.azure.com/contoso/a/_git/registry`、`dev.azure.com/contoso/a/scm/registry` →
  `_git/registry`、`scm/registry`。
- 段数不同的 URL 按从末尾对齐的位置比较；本来源在某位置没有段时跳过该位置继续往前。

### 禁止结果

- 同一比较集合内两个来源的显示标签相同。
- 把某一段解释为组织、项目或平台字面量而跳过或特殊处理。
- 默认源产生第三方标签，或其 canonical URL 缺席比较集合。
- 标签写入任何表或缓存。

### 验证义务与证据

| 义务 | 所需直接证据 | 状态 |
|---|---|---|
| 唯一仓库名取最后一段 | `ora_utils::url::repository_label::tests::a_unique_name_is_the_whole_label` | `Covered` |
| 同名 fork 按相邻段区分 | `ora_utils::url::repository_label::tests::forks_are_told_apart_by_the_adjacent_segment` | `Covered` |
| 默认源 fork 行：fork 显示 `obsismc/marketplace`，默认源自身“官方” | 计算：`ora_utils::url::repository_label::tests::the_default_marketplace_disambiguates_its_lone_fork`；默认源只补入比较集合、自身仍为官方：`ora_domain::plugin_origin::tests::a_lone_official_fork_is_labelled_against_the_default_marketplace`；市场列表：`ora_backend::plugin::listing::tests::labels_a_lone_official_fork_against_the_default_marketplace` | `Covered` |
| 同路径不同 host 带出 host | `ora_utils::url::repository_label::tests::the_same_path_on_two_hosts_shows_the_host` | `Covered` |
| 非默认端口保留在标签中 | `ora_utils::url::repository_label::tests::a_self_hosted_port_is_kept_in_the_label` | `Covered` |
| 无单个区分段回落完整 URL（规则 4） | `ora_utils::url::repository_label::tests::crossing_differences_fall_back_to_the_full_url` | `Covered` |
| 显示文本撞名整组回落（规则 5） | `ora_utils::url::repository_label::tests::colliding_labels_send_the_whole_group_to_full_urls` 用例表中的反例，且不影响其他名称组 | `Covered` |
| 平台字面量按普通段比较、照样显示 | `ora_utils::url::repository_label::tests::azure_projects_are_told_apart_without_parsing_git_literals`：`_git` 作为第一个不同段时原样显示 | `Covered` |
| 不同深度按末尾对齐，本来源缺段的位置跳过 | `ora_utils::url::repository_label::tests::gitlab_subgroups_of_different_depths_are_aligned_from_the_end`；`ora_utils::url::repository_label::tests::a_rival_missing_a_segment_is_different_from_one_that_has_it`（对手缺段视为不同；本来源缺段时跳过，最终回落完整 URL） | `Covered` |

### 决策依据

D3 分段、比较集合、计算规则 1–5 与例表；不变量 3、5。段比较不理解 URL 结构继承来源派生 Namespace 决策 D2。

## All Origin-Bearing Responses Agree on the Label for the Same Source

### 风险

`/` 菜单、技能页、市场卡片与已安装插件列表若各自计算，或读到不同的绑定集合，同一来源会在不同界面显示
不同标签，用户无法把三处的同名插件对应起来。标签若被缓存，新增绑定后不会立即更新。

### 前置状态

同一份绑定集合（加默认 marketplace 的 canonical URL）；同一来源的插件同时出现在 Skill 列表、已安装插件
列表与市场列表中。

### 触发

分别发起各带 `origin` 的查询。

### 必须成立

- 每个响应读取一次全部绑定，补入默认源的 canonical URL，构造一份快照，响应内所有条目用这份快照计算。
- 同一份比较集合下，所有带 `origin` 的响应对同一来源给出相同标签。
- 标签在每次查询时计算：新增绑定后的下一次查询即用新的比较集合，不需要重启。

### 禁止结果

- 同一份比较集合下，同一来源在不同响应中标签不同。
- 响应使用过期快照，或把标签写入表、缓存供后续响应复用。

### 验证义务与证据

| 义务 | 所需直接证据 | 状态 |
|---|---|---|
| 各响应对同一来源装配相同标签 | `ora_backend::plugin_origins::tests::one_binding_set_labels_all_three_lists_alike`：同一份绑定下市场列表、已安装列表与 Skill 列表给出相同 origin | `Covered` |
| 标签不持久化，新增绑定后下一次查询即生效 | `ora_backend::plugin_origins::tests::a_new_namesake_relabels_the_next_query_without_moving_identity`：新增同名源后同一进程的下一次市场与已安装查询即返回新标签 | `Covered` |

### 决策依据

D3 时机与身份边界；不变量 3。

## Missing or Unreadable Bindings Degrade Origin Without Failing the Query

### 风险

绑定表只增不删、安装前必已写入，但损坏状态仍可能出现：某条绑定的 namespace 查不到，或读取绑定表本身
失败。若让一条损坏条目失败整个列表查询，用户看不到任何插件和 Skill；若降级时直接展示 namespace，摘要
后缀会进入界面，违反“不展示 namespace”的文案约束。

### 前置状态

一个派生 namespace 在绑定表中查不到；或绑定表能读出但为空；或读取绑定表本身失败。`official` 与 `local` 的插件不依赖绑定表。

### 触发

返回带 `origin` 条目的查询。

### 必须成立

- 绑定缺失：记录告警，该条目降级为第三方市场，`source_url` 为空，标签取 namespace 的 slug 段（`.` 之前
  的部分）；其余条目不受影响，列表查询不失败。
- 绑定表能读出但为空、仍装有派生 namespace 插件时，同样按绑定缺失处理，每个受影响条目各记录一条告警。
- 绑定表读取失败：只记录一次读取失败告警，本次查询按“不跟踪绑定”的快照计算，所有派生 namespace 都按上述
  规则降级，不再逐条告警，响应不因此失败。
- 没有绑定存储的宿主（Node 会话）使用“不跟踪绑定”的快照，降级不告警。
- `official` 与 `local` 的判定不受绑定缺失或读取失败影响。

### 禁止结果

- 因一条损坏绑定或一次绑定表读取失败而让整个列表查询失败。
- 降级标签显示含摘要后缀的完整 namespace。
- 能读出的空绑定表让派生插件静默降级、不留告警。

### 验证义务与证据

| 义务 | 所需直接证据 | 状态 |
|---|---|---|
| 绑定缺失降级为 slug 标签、`source_url` 为空 | `ora_domain::plugin_origin::tests::an_unbound_namespace_degrades_to_its_slug`；`ora_domain::plugin_origin::tests::resolve_or_degrade_warns_when_a_bound_catalog_misses_a_namespace`；已安装列表中未绑定插件与其他条目并存：`ora_plugin_lifecycle::tests::lists_installed_plugins_with_their_origins` | `Covered` |
| 能读出的空绑定表对每个派生插件告警 | `ora_domain::plugin_origin::tests::resolve_or_degrade_warns_for_a_tracked_but_empty_catalog`；`ora_backend::plugin_origins::tests::an_empty_readable_binding_table_warns_for_each_derived_plugin`（三个列表各告警一次） | `Covered` |
| 绑定表读取失败时全部派生 namespace 降级、告警一次、响应不失败 | `ora_backend::plugin_origins::tests::a_binding_read_failure_degrades_every_list_and_warns` 证明全部降级、响应不失败且出现读取失败告警；告警用 `.any()` 断言，未证明每次查询只告警一次 | `Partial` |
| 不跟踪绑定的宿主降级不告警 | `ora_domain::plugin_origin::tests::resolve_or_degrade_is_quiet_for_an_untracked_catalog` | `Covered` |

### 决策依据

D2 规则 4、5；不变量 8。

## Adding a Same-Name Source Changes Labels but Never Plugin Identity

### 风险

标签依赖整个比较集合，新增同名来源会让已有标签变长。如果标签参与身份匹配或被持久化，新增来源会破坏已有
匹配；如果前端在市场源变更（含多步操作后一步失败回滚）后不失效查询，用户会一直看到旧标签，误以为消歧没有
生效。删除市场源后绑定仍在，标签不应变回去。

### 前置状态

一个第三方源已绑定并安装了插件；随后新增另一个仓库名相同的源，或删除一个市场源（绑定仍在）。

### 触发

市场源添加、编辑或删除操作结束后，再次查询 Skill 列表、已安装插件列表、市场列表与市场源列表。

### 必须成立

- 新增同名来源后，已有来源的标签从 `marketplace` 变为 `acme/marketplace` 一类的消歧形式；namespace、
  Canonical Plugin ID、安装目录与 `skills` 行不变。
- 删除市场源不让标签变回去，因为绑定还在。
- 未通过校验的市场源编辑不写入绑定，不改变任何来源的标签。校验通过后写配置失败时，已写入的绑定不回滚，前端靠查询失效刷新标签。
- 市场源操作结束后无论成功还是失败，前端都让 Skill 列表、已安装插件列表、市场列表和市场源列表的查询失效；
  不重启即可看到消歧后的标签。
- 任何匹配、存储和日志继续用 namespace 或 Canonical Plugin ID，不用标签。

### 禁止结果

- 标签参与身份匹配，或被持久化后与当前比较集合不一致。
- 新增绑定改写已有 namespace；删除市场源后标签回退。
- 多步操作后一步失败回滚配置后，前端仍显示未刷新的旧标签。

### 验证义务与证据

| 义务 | 所需直接证据 | 状态 |
|---|---|---|
| 新增同名来源后标签变化而 namespace 与 Canonical Plugin ID 不变 | `ora_backend::plugin_origins::tests::a_new_namesake_relabels_the_next_query_without_moving_identity` | `Covered` |
| 删除市场源后标签不回退 | 删除后绑定保留并被重新添加复用：`ora_backend::marketplace_sources::tests::reuses_one_binding_across_equivalent_urls_and_re_adds`；列出全部绑定：`ora_db::repository::source_namespace::tests::lists_every_binding_once_in_url_order`。尚无在删除源后再次查询标签的直接用例 | `Partial` |
| 未通过校验的编辑不留下绑定、标签不变 | `ora_backend::marketplace_sources::tests::a_failed_edit_leaves_bindings_and_labels_unchanged` | `Covered` |
| 市场源变更（含失败）后查询失效、不重启看到新标签 | `packages/app-shell/src/state/data/plugin-lifecycle.test.ts` `relabels every origin-bearing list after a marketplace source change`；`packages/app-shell/src/state/hooks/use-marketplace-sources.test.tsx` `invalidates origin queries when the add's credential step fails`、`invalidates origin queries when an update fails`。这些用例只断言查询缓存被置为失效，未覆盖删除路径，也未断言界面刷新后显示新标签 | `Partial` |

### 决策依据

D3 时机与身份边界、D5 规则 4、5；不变量 3、4、9。来源语义继承来源派生 Namespace 决策 D3。