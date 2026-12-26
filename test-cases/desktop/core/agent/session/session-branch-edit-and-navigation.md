# 会话分支编辑与导航核心用例（M3）

本文件依据[会话分支与历史编辑决策](../../../../../decisions/desktop/core/agent/session/20261225-session-branching-and-history-edit.md)（`implemented`）D4、D8、D9 维护验证义务。代表性证据固定于 desktop 合并提交 `45601b53acdfb249b1c81c0738fb43093adf1852`（对应 [desktop#1142](https://github.com/ora-space/desktop/pull/1142) 与 [desktop#1149](https://github.com/ora-space/desktop/pull/1149)）；已覆盖路径与尚缺缺口按 `Covered`/`Partial`/`Missing` 如实记录。

## Edit Entry Enforces User Message Only Validation Attachment Restore And Skill Re Pick

- 风险：若允许编辑助手消息、工作流节点或原生会话，会破坏不可变语义；若空提交或无变化提交仍创建分支，会污染侧边栏与历史；若编辑旧消息时丢失原内联图片、错误继承原授权，或按名称猜测历史 Skill（历史无 Catalog ID，同名 Skill 可来自不同来源），会误导用户或让 Agent 执行错误 Skill。
- 前置状态：普通聊天会话中含：① 带内联 base64 图片与文本的用户消息；② 仅助手消息、空文本与图片被移除的边界；③ 带 `[skill N: name]` 文本标记且存在同名多来源 Skill 的历史用户消息；④ 图片数据损坏或附件不可读的历史用户消息；另准备工作流节点会话与只读原生会话浏览器视图。
- 触发：在前述场景点击用户消息编辑入口，修改/不修改文本与附件后提交，检查编辑器回填、校验拦截、请求载荷与错误提示。
- 必须成立：
  - 仅普通聊天会话的用户消息显示并可进入编辑模式（挂载 `ComposerEditor`）；助手消息、工作流节点与只读原生浏览器无编辑入口或后端拒绝。
  - 空提交与内容/附件均未变化的提交被拦截，不发起创建请求。
  - 原内联图片默认带回编辑器，用户可增删；缺失/损坏/不可读附件给出明确提示并降级为占位说明，不静默丢失，不继承原附件授权。
  - 历史消息中的 Skill 标记不按名称猜测还原；界面提示用户重新选择 Skill，提交不把旧名称当成有效 Catalog ID。内联编辑器没有 Skill 选择入口，本次重发无法重选。
- 禁止结果：助手消息/工作流/原生浏览器可编辑；空或无变化提交创建分支；丢原内联图片或继承授权；附件失效静默丢弃；按同名自动绑定错误 Skill。
- 决策依据：会话分支与历史编辑决策 D4.3、D9.2，不变量 1、13。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证仅普通聊天用户消息可编辑、空/无变化拦截、原内联图片回填与失效降级不继承授权、Skill 不按名猜而提示重选。 | `Partial` | [空/无变化检测与内容块拼装](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/chat/branch-helpers.test.ts#L113)；[不可还原文件附件检测](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/chat/branch-helpers.test.ts#L145)；[无锚点失败消息按需重载并保守拒绝](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L2704)。尚缺仅普通聊天用户消息可编辑（助手/工作流/原生浏览器无入口或后端拒绝）、内联图片默认回填与损坏降级不继承授权、Skill 重选提示的组件断言（`InlineMessageEditor` 无直接测试）。Skill 选择入口未实现（D9.1）。无锚点同文本或纯图片失败消息的错配限制见 D3.1 |

## Branch Config Inheritance Keeps Mcp Selection And Drops Privileged Capabilities

- 风险：若分支不继承配置，改一句话会导致 Agent/MCP/模型全部重置；若 `mcp_selection` 在显式成员不可用时回退到默认 `Automatic` 或静默剔除成员，会扩大权限或违背现有失败关闭规则；若把会话选项当作已落盘或把历史 Skill 按名误认，会与实际能力不符；若分支错误继承 `host_capabilities`、历史权限审批结果、自动放行策略或附件授权，会扩大权限边界。
- 前置状态：源会话配置分别覆盖：① `sessions` 行有可用 `agent_cli` 与 `Automatic`；② `sessions` 行有 `Explicit` `mcp_selection` 且成员均可用；③ `Explicit` 集合中含已卸载/不可用/配置不完整的插件成员；④ `agent_cli` 对应插件不可用；⑤ 源会话运行中且模型/mode 选项有效；⑥ 源会话已停止（无运行中选项）；⑦ 源会话带 `host_capabilities`（或来自工作流上下文）及历史权限审批/自动放行/附件授权；⑧ 编辑旧消息带 Skill 文本标记且存在同名/失效 Skill。
- 触发：分别创建分支并检查新会话初始 `agent_cli`/`mcp_selection`/模型/mode、`host_capabilities`、权限审批行为与 UI 提示。
- 必须成立：
  - `mcp_selection` 从源会话行**原样继承**：`Automatic` 按普通聊天自动发现当前合格插件；`Explicit` 沿用现有失败关闭规则，缺少/不可用/配置不完整或能力不足的显式成员时明确失败关闭，不得剔除成员缩小集合、不得回退 `Automatic`、不扩大权限。
  - 不继承源会话的 `host_capabilities`（普通聊天保持 `none`，不带入工作流完成/交接工具）、历史权限审批结果、自动放行策略或附件授权；运行期权限审批按新会话正常流程触发。
  - `agent_cli` 不可用时创建前提示选择可用 Agent 或按失败处理，不伪造不可用绑定。
  - 模型与 mode 仅在源会话运行中且选项有效时尝试继承；源会话已停止或选项无效时使用目标 Agent 默认值并轻量提示。
  - Skill 不按名称猜测，提示用户重新选择。
  - 模型/mode 失效提示与 Skill 重选提示均为轻量非模态，不强制模态弹窗打断；MCP 显式集合失败按失败关闭提示，不回退默认。
- 禁止结果：分支重置可用配置；显式 MCP 集合失效时回退 `Automatic` 或悄悄剔除成员；继承 `host_capabilities`、历史权限审批或自动放行策略；父会话停止时伪造继承模型/mode；按名称匹配历史 Skill；失效配置以强阻塞模态弹窗打断编辑。
- 决策依据：会话分支与历史编辑决策 D9.1–D9.2，不变量 13；[工作流显式选择 MCP](../../../../../decisions/desktop/core/agent/session/mcp/20260912-workflow-explicit-selection.md) D1、D2。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证 `mcp_selection` 原样继承（`Automatic` 自动发现，`Explicit` 正常解析或在缺成员/不可用时失败关闭，不回退默认不缩权）；验证不继承 `host_capabilities`、历史权限审批结果与自动放行规则；验证 `agent_cli` 不可用提示/失败、运行中模型/mode 继承与停止回退、Skill 提示重选且轻量提示。 | `Partial` | [显式 MCP 缺成员/不完整失败关闭，自动模式忽略不完整](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/backend/src/session_setup/mcp/selection_tests.rs#L85)；[子会话显式 mcp_selection 持久化回读](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/crates/db/src/repository_tests.rs#L403)。尚缺分支创建直接继承 `mcp_selection`、不继承 `host_capabilities`/历史权限审批/自动放行/附件授权、`agent_cli` 不可用失败、运行中模型/mode 继承与停止回退、轻量提示的直接用例。内联 Skill 重选未实现 |

## Navigation Groups Siblings Under Root With Version Switcher Boundary And Deleted Source Self Healing

- 风险：若每次编辑都平铺为顶级会话，侧边栏会被刷屏；若版本计数未说明原会话消息与删除后计数、或根会话删除后不知由谁当组标题，会导致计数错乱或分支从列表消失；若无法在分叉点左右切换版本或跳父级，用户难以比较分支；若来源父会话删除后留下死链或禁用剩余兄弟切换，分支导航会不可用；若无视觉分界条与收敛说明，用户与 Agent 对继承范围认知不一致；若普通分支与编辑分支混入同一版本切换器，切换语义会混淆。
- 前置状态：根会话 A 下存在多次连续编辑分支（B、C）、普通轮后分支（N）以及从不同锚点创建的分支；另准备将 A 软删除的场景，及一个发生转写分级收敛的分支。
- 触发：查看侧边栏、打开根会话 A 与各子分支 B/C/N，使用 `< 2 / 3 >` 左右切换、点击跳父级；删除 A 后再次查看与切换；检查分界条标识的是本地继承历史。
- 必须成立：
  - 侧边栏按 `root_session_id` 将子分支折叠在根会话下，显示兄弟版本数量与当前版本（如 `< 2 / 3 >`），不将每次编辑平铺为顶级会话；A 存在时原消息算第 1 版，加上兄弟分支共同计数。
  - 同组兄弟按 `fork_kind` 区分：`edit` 组与 `after_turn` 组不混列；分叉点可左右切换兄弟并跳转父/来源会话。
  - 来源会话 A 已删除时标记「来源会话已删除」并禁用跳转。对话顶部切换器按同组存活兄弟从 1 计数且仍可切换。侧边栏保留存活分支并用其中一条兜底显示，徽标不按存活版本重算（D8.1）。
  - 聊天区的分界条标明继承前缀及新轮次的起点。修改原会话不改变已有快照。用户可见的收敛范围说明未实现，转写省略范围仅发给 Agent（D6.3、D8.3）。
- 禁止结果：编辑分支平铺顶级会话；普通分支与编辑分支混在同一切换器；来源删除后整组不可切换、分支从列表消失或点击跳转报错/死链；对话顶部切换器将已删除的来源计入版本；缺少视觉分界条。
- 决策依据：会话分支与历史编辑决策 D8.1–D8.3，不变量 12。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证根会话折叠与 `< 2 / 3 >` 版本切换、原会话第 1 版计数与对话顶部删除后存活兄弟重计数及侧边栏组标题兜底、`edit`/`after_turn` 分组分离、来源删除禁用跳父但剩余兄弟可切换、本地继承前缀的分界条。 | `Partial` | [顶部切换器使用的版本计算函数：原会话第 1 版与删除后重计数](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/chat/branch-helpers.test.ts#L52)；[侧边栏父级分组、按分叉点分组与孤支兜底](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/chat/branch-helpers.test.ts#L174)；[半开来源区间继承轮次计数](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/chat/branch-helpers.test.ts#L89)。尚缺分支条/分支组组件直接测试（版本切换、跳父/来源删除禁用跳转、分界条），以及根会话删除后组标题兜底与 `edit`/`after_turn` 分组的界面断言。版本重计数证据只覆盖顶部切换器的计算函数；侧边栏计数有 D8.1 所述限制。用户可见的收敛范围说明未实现 |

## Drafts Scroll Config And Runtime State Isolate By Session Id

- 风险：若草稿、滚动位置、配置显示、运行态或未决权限/提问按全局或组件局部共享，切换分支或并行运行两个分支时会串台、丢草稿或把权限弹窗带到错误分支；原会话若被只读锁定或截断则无法继续另一条路径；若首期缺少搜索却纳入搜索去重验收会导致无法验收。
- 前置状态：根会话 A 与其子分支 B、C；在 A 中输入未发送草稿并滚动到历史中部，在 B 中处于流式回合或未决权限/提问，同时打开 C 并显示不同配置状态；另在 A 中继续追加新轮次。
- 触发：在 A/B/C 间来回切换，发送原会话新消息，切换视图或重开应用后观察草稿、滚动、配置与运行态。
- 必须成立：
  - 未发送草稿、附件、滚动位置、模型/mode 与 MCP 配置显示、流式运行态、未决权限/提问、错误与诊断均严格按 `session_id` 隔离；切换分支不串台、不丢各会话草稿。
  - 原会话 A 在创建分支后历史不可变、不被截断，仍可正常继续追加新轮次。
  - 当前 desktop main 无会话内容搜索功能，首期不要求搜索实现；文档与 UI 明确搜索去重仅在将来有搜索时适用：按 `session_source_ranges` 的 `(source_session_id, seq)` / `root_session_id` 归并共享前缀并挂出版本入口。
- 禁止结果：切换分支导致草稿/滚动/配置/运行态串台或丢失；创建分支后原会话被只读锁死或历史被截断；把首期不存在的搜索功能当作必验阻塞项。
- 决策依据：会话分支与历史编辑决策 D1.2、D8.4–D8.5，不变量 2、12。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 验证按 `session_id` 隔离草稿/滚动/配置/运行态与未决交互，原会话创建分支后仍可不可变回放并继续追加；明确搜索去重为将来适用范围。 | `Partial` | [按 session 移除会话状态](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/chat/tests/session-branch.test.ts#L110)；[切换会话保留未发送草稿](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/chat/chat-view.test.tsx#L1480)；[切换会话隔离已暂存图片](https://github.com/ora-space/desktop/blob/45601b53acdfb249b1c81c0738fb43093adf1852/packages/app-shell/src/features/chat/chat-view.test.tsx#L1655)。尚缺分支间切换时滚动位置、模型/mode/MCP 配置显示、运行态与未决交互隔离，原会话创建分支后继续追加新轮次并不可变回放，以及搜索去重预留的直接断言 |
