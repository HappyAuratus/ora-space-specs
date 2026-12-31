# 无项目普通聊天核心用例

决策依据为[托管聊天工作区 ADR](../../../../../decisions/desktop/core/agent/session/20261230-managed-chat-workspace.md)。D1–D6 的代表性测试固定到 Desktop 对应的主线提交。
`Covered` 仅指对应义务已有直接证据，`Partial` 列出未验证的范围或已知不满足的行为，`Missing` 表示缺少直接证据。D7 独立验收。

## Draft scope stays explicit until first send

- 风险为借用最近项目会泄露附件或覆盖草稿。
- 前置状态为零项目、未配置 Agent，另备同名项目草稿和折叠的长历史。
- 触发条件为新建、返回配置、添加和移除项目，搜索隐藏聊天后清空。
- 必须成立的行为是普通草稿无项目占位，切换保留原文与光标，首发后归属只读。
- 禁止结果包括自动发送、失效项目降为普通聊天、流式输出抢焦点。
- 决策依据见 D1。

| 验证义务 | 证据 |
| --- | --- |
| 键盘与输入法验证全局新建、项目行另开、输入框切换和跨范围附件复核，重启缺图须提示 | Partial · [零项目草稿](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L1085)与[仅附 PDF 时重启补选](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L822)。缺输入法、跨范围附件复核和光标位置联测 |
| 混排只占三组，定位旧组、清空搜索恢复位置，无项目展示全部，读屏和放大下仍可操作 | Partial · [三组混排与隐藏组搜索](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L549)。缺清空后位置、读屏和放大验证 |

## First send survives navigation without replay

- 风险为回执丢失可能重复执行工具。
- 前置状态为草稿已落盘，真实 Agent 可记录工具副作用。
- 触发条件为在连接、创建、受理和回执之间切页、明确停止、崩溃重启或并发重试。
- 必须成立的行为是切走继续，明确停止才取消，重启按原关联核对，迟到响应只归原会话。
- 禁止结果包括把未知当未发送、重建目录或向新选中项目重派。
- 决策依据见 D1、D2。

| 验证义务 | 证据 |
| --- | --- |
| 首发期间切到另一草稿，原发送继续且不抢回焦点 | Covered · [后台首发与选择保持](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L552) |
| 分别验证未创建可退稿、已创建未受理复用会话、已受理可找回、未知提示结果待核实 | Partial · [创建、受理与未知状态恢复](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L928)及[明确未入队时退回](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L594)。缺真实进程各崩溃点的自动化覆盖 |
| 回执丢失后，完整历史中的正常 `EndTurn` 可补证受理，即使没有文字回复 | Covered · [持久历史补证后拒绝重放](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/crates/backend/src/session/binding_plugin_tests.rs#L934-L944)及[无文字终态经清单核对后将持久状态从 `unknown` 改为 `accepted`](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/crates/backend/src/session/binding_plugin_tests.rs#L823-L844) |
| 没有消息、只有用户消息、断流、取消、其他非 `EndTurn` 结果或历史残缺时维持待核实 | Partial · [未投递时核对仍为待核实并阻止发送](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/crates/backend/src/session/binding_plugin_tests.rs#L897-L912)。缺仅用户消息、断流、非 `EndTurn` 及残缺历史经后端核对后仍为待核实的直接验证 |
| 无法确认时，用户核对后只放行新消息。已核对状态跨重启保留，旧意图不可再认领 | Covered · [核对后发送新消息](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/session/binding_plugin_tests.rs#L872)及[状态持久化与拒绝重领](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/db/src/managed_chat_tests.rs#L247) |
| 双窗口和丢回执下核对目录身份、会话数、实际投递与工具执行次数，未知时自动重发次数为零 | Partial · [重复首发的实际请求数与工作目录](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/session/binding_plugin_tests.rs#L767)及[回执失败仅重试记账](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L558)。缺双窗口并发和真实工具副作用计数 |

## Managed workspace ownership survives migration

- 风险为放宽外键可能复活已删除项目。
- 前置状态为含项目、工作树、版本、任务和工作流的旧库。
- 触发条件为迁移提交、关闭重开、注入失败，再创建和更新会话。
- 必须成立的行为是保全原 ID、位置、软删除、外键及活动主工作区唯一性，只有托管类型无项目。
- 禁止结果包括失效项目获得权限、托管目录进入项目或任务列表。
- 决策依据见 D2、落地顺序。

| 验证义务 | 证据 |
| --- | --- |
| 真实旧库验证提交重开、失败回滚和托管数据的降级限制 | Covered · [0041 文件库迁移、注入中断、提交重开及拒绝降级](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/db/src/managed_chat_tests.rs#L32) |
| 查询、创建、状态更新、重绑分别拒绝错误归属，托管目录初始化 Git 后仍无项目专属操作 | Partial · [删除项目后拒绝重新归类与分支归属](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/db/src/managed_chat_tests.rs#L309)。缺托管目录内初始化 Git 后的全入口验证 |

## Discovery never allocates chat directories

- 风险为发现缓存串用项目能力。
- 前置状态为多个空稿、不同配置和受污染的发现目录。
- 触发条件为重复发现，再向模型列表不同的真实会话首发。
- 必须成立的行为是隔离配置和能力范围，复用中性空目录，污染时保留并换新，模型失效保留输入。
- 禁止结果包括借用项目配置、将发现目录计入聊天存储或回收。
- 决策依据见 D2、D3。

| 验证义务 | 证据 |
| --- | --- |
| 核对发现进程工作目录及缓存命中，离线可保稿 | Partial · [发现目录污染与隔离](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/managed_chat.rs#L275)、[并发发现](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/managed_chat.rs#L260)。缺离线保稿与缓存命中验证 |
| 预选模型失效时保留输入，须显式重选或确认只读模型。真实会话加载完成且无选项时可确认使用 Agent 默认模型，确认本身不发送 | Partial · [可选模型、无模型配置与加载失败的场景](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L672-L724)及[保稿、确认与再次发送](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L903-L984)。缺两项直接验证。一是 Agent 仅返回当前模型、没有可选值时的显式确认。二是改选其他模型并成功写入配置后用该模型发送 |
| 重连后指定模型失效时不得改用其他模型投递。保留原稿，待用户重新选择后沿用原意图发送 | Partial · [重建后拒绝失效模型，未认领意图、未写入消息或投递](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L462-L518)及[重连后保稿并从 B 改选 C](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L985-L1020)。运行时仅验证重建路径，界面测试模拟拒绝。缺 `session/load` 恢复成功但指定模型已不可用时拒绝投递的验证 |
| 投递前失败后重试仍携带指定模型，重启后先重新确认 | Covered · [重试与重启后的重选](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L869-L901)及[核对最终请求的模型与意图](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L1008-L1020) |
| 并发首发与随机名碰撞下独占创建，核对真实 Agent 工作目录、附件和 MCP 归属 | Partial · [真实插件收到的工作目录](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/session/binding_plugin_tests.rs#L767)。缺随机名碰撞、并发分配及附件和 MCP 联测 |

## Permission belongs to one version and request

- 风险为共享目录导致权限跨版本生效。
- 前置状态为同目录有多个版本和分支，Agent 请求长命令或路径。
- 触发条件为切换权限选择器、切 Agent、开分支、编辑、换目录、重启并提交迟到答复。
- 必须成立的行为是标明会话与版本，完整范围可展开，只允许一次或拒绝，自动模式限当前版本。
- 禁止结果包括代选永久许可、旧窗口答复放行、改变项目和无人值守策略。
- 决策依据见 D3。

| 验证义务 | 证据 |
| --- | --- |
| 逐项核对新上下文恢复每次询问，答复匹配请求、版本和绑定 | Partial · [版本隔离](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L144)、[重建撤销授权](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L364)及[恢复同一绑定](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L462)。缺多窗口迟到答复与全部切换组合 |
| 仅有永久选项时两种模式都只可拒绝且说明原因，拒绝后无受控文件访问 | Partial · [完整命令、路径与禁止永久许可](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/packages/app-shell/src/features/chat/chat-view.test.tsx#L3823)及[自动模式不代选永久许可](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L144)。缺文件访问审计 |

## Waiting for permission pauses silence detection

- 风险为静默重试会重复先前工具副作用。
- 前置状态为本轮已完成一次工具调用，下一次编辑等待授权。
- 触发条件为无独立期限时等待超过十分钟后允许，另测拒绝、停止、失效和授权期限耗尽。
- 必须成立的行为是等待暂停静默计时并保持占用，允许后继续同一轮，期限到只拒绝或取消。
- 禁止结果包括自动重发、提前释放占用或过期答复执行编辑。
- 决策依据见 D3、D4 及[按未决工具类型区分静默期限的 ADR](../../../../../decisions/node/agent-runtime/20261203-pending-tool-liveness-by-kind.md)。

| 验证义务 | 证据 |
| --- | --- |
| 重叠等待不计时。普通答复恢复完整窗口，子代理答复不刷新父时钟且保留剩余时间 | Partial · [推进时钟验证两类授权及重叠等待的计时规则](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_liveness.rs#L860)。缺经实际审批处理路径验证部分答复后仍暂停、最后一项答复后才恢复计时 |
| 推进时钟跨越旧阈值，比较轮次身份及前后两次工具各自执行次数 | Partial · [等待越过编辑阈值仍在原轮](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L66)。缺真实工具前后副作用计数 |
| 逐项验证非许可路径零编辑、零重派，迟到许可无效 | Partial · [拒绝只选有效的一次性拒绝项](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L502)与[停止未确认时等待迟到终态](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L210)。缺授权过期与迟到答复的外部写入验证 |

## Attention targets one pending request

- 风险为按会话去重会漏掉第二次审批。
- 前置状态为折叠组内两个请求，窗口分别在前后台。
- 触发条件为重复上报、点击有效及过期提醒，禁用系统回调。
- 必须成立的行为是同一请求去重，不同请求分别可达，前台抑制系统提醒。
- 禁止结果包括通知泄露内容、跳到其他版本或自动批准。
- 决策依据见 D3、D1。

| 验证义务 | 证据 |
| --- | --- |
| 检查系统标题仅为「Ora · 聊天」，无路径、命令、正文或生成标题，支持回调时直达对应版本 | Partial · [按请求去重且操作范围只留应用内](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/agent_runtime/events_tests.rs#L342)及[通知脱敏与拒绝过期跳转](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L351)。缺操作系统回调实测 |
| 无回调时从应用内入口和侧栏待确认数定位，终结后旧通知不误跳 | Partial · [过期请求不跳到替代请求](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/packages/app-shell/src/state/notifications/attention-reminders.test.ts#L351)。缺无系统回调时从折叠侧栏定位的端到端验证 |

## Workspace use precedes agent handoff

- 风险为会话落库前引用数为零。
- 前置状态为外层 Git 仓库内的托管目录，另有实例竞争独占。
- 触发条件为在启动、分支或换 Agent 交付前后暂停，模拟断流和停止超时。
- 必须成立的行为是取目录前登记 ID，交付前持久标为已用并持物理许可，提交或确认终止后才释放创建占用。
- 禁止结果包括仅凭取消、数据库终态或停止请求成功判定停稳。
- 决策依据见 D4。

| 验证义务 | 证据 |
| --- | --- |
| 同步屏障验证交付到落库间拒绝独占，失败未终止仍受保护，目录缺失仍可按 ID 协调 | Partial · [目录丢失时仍持有 ID 占用](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/managed_chat.rs#L290)及[停止未确认时禁止退出占用](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L210)。缺跨进程交付到落库间的竞争屏障 |
| 分别核对最终响应或 CLI 退出、脚本进程树退出、等待终结和旧实例启动协调 | Partial · [迟到终态](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_reservation.rs#L163)、[提供方退出](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/prompt_reservation.rs#L184)及[旧进程未停稳时拒删](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/session/tests.rs#L223)。缺脚本进程树和等待终结的组合验证 |

## Both recovery paths renew bindings under exclusion

- 风险为目录替换后沿用旧权限或破坏分支历史。
- 前置状态为原聊天及分支共享文件，目录身份改变或确实丢失。
- 触发条件为确认继续使用原位置或创建空目录，期间替换目标、占用或注入事务失败。
- 必须成立的行为是两路都停稳、独占、复核确认身份，失效旧授权、视图及 MCP 缓存。恢复后可直接发送，
  发送时建立新会话，建立失败则不投递。首条消息交接历史，受理后才提交新绑定。
- 禁止结果包括暂不可达或只读即重建、任意重定位、复用旧绑定或重写 JSONL。
- 决策依据见 D5、D4。

| 验证义务 | 证据 |
| --- | --- |
| 两路分别验证前提失败只读，原路径链接或项目冲突拒绝，确认接管后永久禁回收 | Partial · [目录身份变更须重新确认](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/managed_chat.rs#L308)及[占用与过期身份阻止恢复](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/session/tests.rs#L223)。缺联接点、项目冲突与回收排除实测 |
| 丢失时说明影响，原 ID 和活动状态不变，位置与身份原子更新，失败回滚，旧位置永不接管 | Partial · [保留工作区身份和旧位置](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/session/tests.rs#L223)与[位置及失效标记重开](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/db/src/managed_chat_tests.rs#L150)。缺中断回滚和旧路径重新出现时的验证 |
| 目录恢复后，用户可在界面直接发送新消息 | Missing · 缺恢复后直接输入并发送的界面验证。[确认新目标后继续已有队列](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/packages/app-shell/src/features/workspace/workspace-view.test.tsx#L1506-L1528)未验证新消息发送 |
| 发送时跳过旧绑定并建立新会话，建立失败不得投递 | Partial · [旧绑定失效后先建立新会话，再向新会话发送](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L285-L313)。缺 `session/new` 失败时不发出 `session/prompt` 的验证 |
| 目录恢复后首发受理前不提交新绑定 | Partial · [跳过旧绑定并在成功路径提交新绑定](https://github.com/ora-space/desktop/blob/cb81f31b69c28970fe0480e4e5a9c4619f14519d/crates/agent-runtime/src/prompt_policy_tests/managed_permissions.rs#L285)及[通用重建时历史读取失败保留旧绑定](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/agent-runtime/src/restored_sessions/rebuilt_binding_tests.rs#L873)。后者未经过目录恢复。缺目录恢复后新会话已建立但首条请求明确未入队时仍不提交新绑定的验证 |
| 两路验证原聊天和分支可编辑旧消息、再分支，绑定历史完整，切版本不回滚文件 | Missing |

## Record deletion keeps files and independent branches

- 风险为删除入口误伤共享成果。
- 前置状态为有未接受编辑、隐藏版本、独立分支及外部附件。
- 触发条件为首版取消或确认删除，期间改变版本集合或令停止失败。
- 必须成立的行为是一次确认说明保留文件，复核并停止本入口全部版本，失败拒删，成功后分支仍能续聊。
- 禁止结果包括提供回收操作、删外部历史、迟到写入复活记录。
- 决策依据见 D5、D6。

| 验证义务 | 证据 |
| --- | --- |
| 前代进程未确认停止时，单条、整组和未受理编辑的清理均被拒绝 | Covered · [前代持锁、释放和迟到写入](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/session/tests.rs#L223) |
| 核对实际文件、源附件及项目 Git 状态不变，删除后搜索无残留，安全目录可打开 | Partial · [停止失败与分支保留](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/packages/app-shell/src/features/workspace/workspace-dialogs.test.tsx#L613)及[删除后保留原文件和迟到写入](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/session/tests.rs#L223)。缺外部附件、Git 状态、搜索及系统目录入口联测 |
| 重启后存储管理按目录去重，只读列创建时间、最后使用时间、大小和目录入口 | Partial · [删除后目录大小仍可读取](https://github.com/ora-space/desktop/blob/266f30cba136d993a7c3ebf1e3ebb14e7ae3223e/crates/backend/src/session/tests.rs#L223)。缺重启去重、时间字段与只读入口验证 |

## Registration and recycling exclude each other

- 风险为登记期间移动目录会破坏项目。
- 前置状态为项目或工作树目标与待回收目录相同或存在祖孙关系。
- 触发条件为从删除确认和存储管理分别交错执行登记和回收。
- 必须成立的行为是登记先完成则保留，移动先开始则登记等待结束后重新核对身份及可用性。
- 禁止结果包括登记失效路径、沿用解除重叠前的授权。
- 决策依据见 D7（单独交付）。

| 验证义务 | 证据 |
| --- | --- |
| 双向屏障验证两类登记、两入口和三种重叠关系 | Missing |
| 本目录或下级曾登记永久排除，仅上级重叠解除后仍需复核和重新授权 | Missing |

## Recycling requires fresh consent and never replays

- 风险为过期清单或崩溃重试导致不可恢复损失。
- 前置状态为可恢复平台上的独占托管目录含用户文件。
- 触发条件为预览后变更清单、并发删除、提交失败或移动前后中断。
- 必须成立的行为是默认不勾选，独占下事务复核零引用、停用并登记一次性意图，提交后持独占再核身份及清单。
- 禁止结果包括永久删除兜底、启动重放、恢复文件复活记录或许可。
- 决策依据见 D7（单独交付）。

| 验证义务 | 证据 |
| --- | --- |
| 两入口拒绝链接、联接点、身份变化、超限和不可读清单，核对新增文件、数量及大小 | Missing |
| 争用或残留引用时安全删记录仍保留文件且无意图，事务失败不移动 | Missing |
| Windows 和 Linux 实测回收与恢复、不可恢复位置拒绝，重启区分已保留、待核实与已回收终态 | Missing |
