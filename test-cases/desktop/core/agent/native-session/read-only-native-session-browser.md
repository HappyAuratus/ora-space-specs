# 只读本地原生会话浏览器核心用例

本文件依据[只读本地原生会话浏览器根决策](../../../../../decisions/desktop/core/agent/native-session/0-read-only-native-session-browser.md)（`implemented`）维护验证义务。
实现由 [desktop#895](https://github.com/ora-space/desktop/pull/895) 交付（合并提交 `f2e660d3`），下列证据固定在该提交；
真插件核验证据固定在 circus 运行 issue 的评论里。`Partial` 表示义务只有部分路径或较低层规则的直接证据，缺口由后续 issue 承接并在证据栏注明。

## Native store scans never write or launch external processes

- 风险：浏览外部历史时写入、加锁或触发外部 Agent 副作用，破坏外部工具的数据所有权。
- 前置状态：本机存在 Claude Code JSONL、OpenCode SQLite（含非空 WAL）、Pi Agent 树状 JSONL 存储；配置目录内放置凭据哨兵文件。
- 触发：执行列表查询与转录读取（含刷新重复查询）。
- 必须成立：查询前后外部存储目录内全部文件逐字节不变，不新增 `-shm`/`-wal` 侧车文件；不启动任何外部 Agent CLI 进程或 ACP 连接；不创建、修改或绑定任何 Ora Session；凭据哨兵文件不被读取。
- 禁止结果：修改/删除/重命名外部文件；主动触发 SQLite checkpoint；在原目录留下快照或锁文件；为发现历史拉起外部进程。
- 决策依据：根决策 D1、D3，不变量 1、2、6。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 三种存储各断言查询前后目录内容深比较不变；观测无外部进程启动与无 Ora 会话写入；凭据哨兵读取被拒绝或不被触碰。 | Partial | [oversized_sqlite_snapshot_is_refused_without_touching_the_store](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L338) 在拒读快照路径上断言原库字节不变、目录只多出外部自己写的 `-wal`、无 `-shm`/快照残留；[snapshot_refuses_a_source_that_changes_mid_copy](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/src/opencode.rs#L1088) 断言复制期间源变化时返回 `SnapshotInconsistent` 而非交付混合快照。正常快照与 `immutable=1` 两条路径的原目录深比较、无外部进程启动的显式观测、凭据哨兵文件尚无直接证据，由 circus#1736「测试缺口」承接。 |

## Harness failures stay isolated behind dynamic descriptors

- 风险：单个 Agent 存储缺失、损坏或布局演进拖垮整个浏览器，或前端靠硬编码枚举扩展。
- 前置状态：一个 harness 存储缺失（not_installed）、一个布局未知（unsupported_layout）、一个读取失败（read_failed）、一个正常（available）。
- 触发：列表查询。
- 必须成立：`harnesses[]` 逐项返回对应状态与本次返回条数；正常 harness 的列表与转录不受其余失败影响；前端筛选与徽章由 `harnesses[]` 数据驱动，新增 harness 不改前端契约。
- 禁止结果：单项失败清空整个列表或使应用崩溃；把未知布局静默当空列表；前端封闭枚举过滤掉未知 harness。
- 决策依据：根决策 D2，不变量 3。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 四种状态各断言描述符取值与其余 harness 可用性；断言未知布局返回 unsupported_layout 而非空列表；前端以动态描述符渲染未知 harness。 | Partial | [backend_reports_agents_without_stores_as_not_installed](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/e2e/tests/desktop/core/native_session.rs#L284) 经组合 Backend 断言未安装存储的描述符为 `not_installed`、已安装的仍可用；[database_without_a_schema_is_unsupported_not_empty](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/src/opencode.rs#L1055) 断言无 session 表的库与非 SQLite 文件对列表、单查、转录均返回 `UnsupportedLayout`；[maps_store_errors_to_unavailable_reasons](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1077) 断言 I/O 与 `StoreTooLarge` 映射为 `read_failed`；[corrupted_line_in_one_session_does_not_fail_the_list](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L184) 断言单个损坏文件不拖垮同 harness 列表；前端 [hides zero-message empty sessions by default and displays Pi Agent sessions](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L234) 以夹具 `harnesses[]` 渲染三个 Agent 的筛选与徽章。缺口：`unsupported_layout` / `read_failed` 描述符与其余 harness 同时可用的组合、前端渲染夹具之外的未知 harness，尚无直接证据。 |

## Ora-owned native sessions are identified from binding history

- 风险：Ora 自建的原生会话被当成第三方会话，或归属靠目录启发式误判；同名不同源插件的绑定被误归给首批 harness。
- 前置状态：Ora 会话当前绑定指向原生会话 X；另一 Ora 会话历史段含轮换前的旧 id Y（当前绑定已不是 Y）；用户终端会话 Z 恰好运行在 Ora worktree 目录内；Ora 会话 W 运行在普通目录；另有一条来自其他 Marketplace 来源的同名插件绑定（identifier 相同、namespace 不同，未登记），其 `agent_session_id` 恰等于某条外部原生会话 V 的 id。
- 触发：列表查询。
- 必须成立：X 与 Y 均标注 `origin: "ora"` 并显示 Ora 徽章，保留在列表中不隐藏；Z 标注 `origin: "external"`（目录形状不构成归属）；W 的原生会话标注 `origin: "ora"`；归属匹配按完整 `agent_ref`（含 namespace 段；官方 Marketplace 插件为保留的 `official`，其余来源由 URL 派生）到 harness 的登记映射，跨 harness 同 id 不误判；同名不同源的未登记绑定不构成归属，其 id 碰撞不把 V 误标为 `origin: "ora"`（未登记 `agent_ref` 触发的是下方失败关闭用例，而不是归属匹配）。
- 禁止结果：用工作目录启发式判定归属；剥离来源段按裸 identifier 匹配；轮换后的旧 id 漏标；隐藏 Ora 自建会话；识别过程写入绑定历史或启动插件。
- 决策依据：根决策 D5。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 当前绑定、历史段旧 id、worktree 内终端会话、普通目录 Ora 会话四种情形分别断言 origin 取值；同名不同源绑定做反例，断言不被误归；断言识别前后会话仓库与历史文件不变。 | Partial | [ora_owned_sessions_are_marked_and_never_resumable](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1136) 以普通目录的当前绑定断言 `origin: "ora"`；[rotated_binding_ids_still_mark_ora_sessions](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1190) 断言轮换后旧 id 仍标 `ora`、当前 id 亦标 `ora`；[registry_keys_on_full_agent_refs](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1117) 断言裸 identifier 与 `other/ora-space.claude` 均不匹配登记表；[unregistered_agent_ref_blocks_only_matching_ids](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1304) 以 `other/ora-space.claude` 绑定做同名不同源反例：其 id 碰撞的会话标 `unknown` 而非 `ora`，不碰撞的会话标 `external`；前端 [offers no resume command for an Ora-owned session and explains where to continue](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L425) 断言 `ora` 行保留徽章与可见指引、无复制入口。缺口：工作目录启发式已从实现中移除，「worktree 目录内的终端会话标 external」没有专门夹具；识别前后会话仓库与历史文件不变的深比较未单独断言。 |

## Binding ids equal native store ids for every registered harness

- 风险：D5 的匹配前提（ACP 插件记下的 id 即 CLI 存储会话 id）不成立时，所有 Ora 自建会话被标成 external 并放行恢复命令，造成双写。
- 前置状态：真实安装官方来源的 Claude Code 与 OpenCode 插件及对应 CLI（非夹具环境）。
- 触发：用真实插件经 Ora 创建会话并至少完成一轮对话，随后只读检查原生存储与浏览器列表。
- 必须成立：每个登记映射的 harness，原生存储里存在 id 等于绑定 `agent_session_id` 的会话（Claude Code 为 JSONL 转录文件名，OpenCode 为会话表主键）；浏览器把该会话标注 `origin: "ora"`。适配器升级后重跑本核验。
- 禁止结果：只用夹具构造的绑定证明该前提；前提不成立时仍登记映射并放行恢复命令（此时须登记经核验的 id 映射，或该 harness 一律拒绝恢复命令）。
- 决策依据：根决策 D5「匹配前提」与「前提不成立时失败关闭」。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 每个登记映射的 harness 各一份真机证据：真实插件经 Ora 创建会话后，原生存储中 id 等于绑定 `agent_session_id` 的会话存在且列表标注 ora；前提不成立的 harness 断言恢复命令一律拒绝。 | Covered | 真机核验（Windows，官方 Marketplace 安装）：`official/ora-space.claude` 0.4.18（捆绑 claude-agent-acp 0.113.0、Claude Code CLI 2.1.331）与 `official/ora-space.opencode` 0.7.0-opencode2.1（捆绑 OpenCode CLI 2.0.32）。[单轮核验](https://github.com/ora-space/circus/issues/1725#issuecomment-7312408206)：各经 Ora 创建会话并完成一轮对话，Claude 绑定 `8bfb35a4-afea-4c0d-a702-6171c82bc241` 与 `~/.claude/projects/D--ora-verify-1725-claude-proj/8bfb35a4-afea-4c0d-a702-6171c82bc241.jsonl` 文件名逐字相等，OpenCode 绑定 `ses_dce457ba4ffehJhe0TJ4326dJu` 与 `opencode.db` `session_v2` 主键相等；浏览器列表标 `ora`、后端 `get_native_resume_command` 对两者返回 `invalid_request`，同机外部会话对照正常返回命令。[重启 → load/resume → 再对话一轮核验](https://github.com/ora-space/circus/issues/1743#issuecomment-7341662921)：以新进程打开同一数据目录、对两个会话各续聊一轮，Claude 转录文件由 32 行增至 57 行且全部记录 `sessionId` 仍为绑定 id、项目目录未新增文件；OpenCode 同一 `session_v2` 行下 `session_message` 由 4 行增至 8 行、`session_v2` 行数不变；列表仍标 `ora`、恢复命令仍被拒绝。前提不成立的分支由下方 unverifiable 用例覆盖（恢复命令一律拒绝）。 |

## Incomplete or unknown attribution projections fail closed

- 风险：绑定历史读到 8 MiB 上限返回 `Incomplete` 时，「读取成功但没匹配」把 Ora 自建会话标成 external 并放行恢复命令；未登记 `agent_ref` 的绑定可能对应未登记插件写进首批存储的原生会话，同样不得放行；但失败关闭不得扩大到与未登记绑定无 id 碰撞的会话。
- 前置状态：情形一：某 Ora 会话的旧绑定只存在于绑定历史 8 MiB 截断位置之后，当前绑定已变更，原生会话 id 等于该旧绑定；情形二：绑定历史含一条未登记 `agent_ref` 的绑定，原生会话 U 的 id 等于其 `agent_session_id`，另一原生会话 T 的 id 不等于任何未登记绑定的 id；两种情形下其余归属事实均可读。
- 触发：列表查询，并对情形一中的会话、情形二中的 U 与 T 分别请求生成恢复命令（含绕过前端直接调用后端）。
- 必须成立：情形一（`Incomplete`）：未匹配会话不得标 `origin: "external"`（标 `origin: "unknown"`，前端不渲染复制入口），恢复命令生成一律拒绝，直到归属可核验；情形二（未登记 `agent_ref`）：仅 U 标 `origin: "unknown"` 并被拒绝恢复命令，同一环境的 T 仍标 `origin: "external"` 并正常生成恢复命令；该 `agent_ref` 核验登记后按登记结果处理。
- 禁止结果：把「成功读取但没匹配」当作已证明不属于 Ora；截断时放行生成；把未知归属会话标成 external；一条未登记绑定使整个环境所有会话的恢复命令被拒绝。
- 决策依据：根决策 D5「失败关闭（投影失败或不完整）」与「失败关闭（未登记 `agent_ref`，按 id 收窄）」，不变量 7。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 旧绑定只存在于截断位置之后的夹具断言 origin 为 unknown 且后端整体拒绝恢复命令；未登记 `agent_ref` 夹具断言碰撞 id 的会话 U 为 unknown 且被拒绝、同环境不碰撞的会话 T 正常放行；两种情形各断言归属可核验的对照不受影响。 | Covered | [truncated_history_fails_the_projection_closed](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1359) 以 8 MiB 截断的绑定历史断言未匹配会话标 `unknown`、恢复命令被拒，而当前绑定仍从会话行证明为 `ora`；[empty_history_fails_the_projection_closed](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1461) 断言换绑后被截成空文件的历史同样失败关闭；[unregistered_agent_ref_blocks_only_matching_ids](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1304) 断言 U 标 `unknown` 且恢复命令拒绝（`HostUnavailable`）、同环境 T 标 `external` 且正常生成命令；前端 [offers no resume command when ownership is unverified](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L533) 断言 `unknown` 行无复制入口并显示归属未确认指引。 |

## Resume commands are never issued for Ora-owned or unverifiable sessions

- 风险：为 Ora 自建会话生成恢复命令后，用户在 CLI 里与 Ora 双写同一会话。
- 前置状态：原生会话 X 可由绑定历史证明属于 Ora；另一请求的归属投影（会话仓库）读取失败；外部会话 Z 归属可核验。
- 触发：分别对 X、投影失败时的任意会话、Z 请求生成恢复命令（含绕过前端直接调用后端，伪造 external 标记）。
- 必须成立：X 的请求被后端拒绝（invalid request），前端对 `origin: "ora"` 不渲染复制入口并提示回 Ora 会话继续；投影失败时恢复命令生成一律拒绝（失败关闭）；Z 正常生成。
- 禁止结果：信任前端传入的归属标记；投影失败时放行生成；为 Ora 自建会话渲染可点击的复制命令。
- 决策依据：根决策 D5，不变量 7。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 后端直接调用断言 Ora 自建与投影失败两种拒绝及外部会话放行；前端断言 ora 行无复制入口且有指引文案。 | Covered | [ora_owned_sessions_are_marked_and_never_resumable](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1136) 与 [unverifiable_ownership_refuses_resume](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1264) 直接调用后端：Ora 自建会话与投影失败时的任意会话均返回 `InvalidRequest`，同一夹具里的外部会话正常生成命令；请求契约不含归属字段，后端只按绑定事实判定。[backend_marks_ora_owned_sessions_and_refuses_their_resume](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/e2e/tests/desktop/core/native_session.rs#L310) 经组合 Backend 复核同一结论；前端 [offers no resume command for an Ora-owned session and explains where to continue](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L425)、[offers no resume command when ownership is unverified](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L533)、[stops offering the resume command once the backend refuses it after a refresh](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L750) 与 [shows no ownership guidance for an external session](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L812) 断言 `ora` / `unknown` 行无复制入口且有可见指引，刷新后被拒绝即禁用复制，`external` 行正常提供命令且无指引。 |

## Oversized stores degrade at declared hard limits

- 风险：上千会话或百兆级存储导致无界读取、冷启动卡死或内存耗尽；列表扫描随历史总量无界增长。
- 前置状态：单 harness 超过 2000 条会话；单个 JSONL 转录文件超过 64 MiB；单个 JSONL 会话文件的列表元数据扫描超过 8 MiB 头尾窗口（中段含大量消息）；单 harness 列表扫描总量超过 256 MiB；OpenCode 主库 + WAL 合计超过 256 MiB；客户端请求单页超过 500 条。
- 触发：列表查询、转录读取、快照复制路径与超页请求。
- 必须成立：列表按最近活动倒序保留最新 2000 条，描述符 `truncated: true` 且 `sessionCount` 为实际返回条数，界面提示截断；列表元数据只从头、尾各 4 MiB 窗口读取（均从完整行边界起），跨窗口的计数与用量标为下界（如 `statsTruncated: true`）且界面显示「至少」；总扫描预算耗尽即停止扫描剩余文件，描述符 `truncated: true`；超限 JSONL 转录只读末尾 64 MiB 窗口（从窗口内第一个完整行起读），响应 `truncated: true` 且界面提示仅显示最近部分；超限 SQLite 不复制不打开，该 harness 状态 `read_failed`，其余 harness 正常；超页请求被拒绝（invalid request）。
- 禁止结果：无界读取或整文件大块分配；为列表元数据整文件流式读完；静默丢弃不标截断；把下界计数报成精确总数；超限快照仍复制；实现私自放宽上限。
- 决策依据：根决策 D6，不变量 8。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 六个上限各以超限夹具断言截断/降级取值与其余存储可用性；断言截断与下界标记进入契约与界面提示；断言转录窗口与列表头尾窗口起点均为完整行边界；总预算夹具断言停止扫描且描述符标截断。 | Covered | [list_keeps_only_the_newest_sessions_and_flags_truncation](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L28) 与 [list_under_the_cap_is_not_truncated](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L55) 断言 2000 条上限按最近活动保留并标 `truncated`；[oversized_claude_transcript_reads_the_tail_window](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L84) 与 [oversized_pi_transcript_reads_the_tail_window](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L297) 断言 64 MiB 转录窗口标 `truncated` 且 Pi 窗外父节点成为分支根；[oversized_claude_list_stats_use_head_and_tail_windows](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L385) 与 [oversized_pi_list_stats_use_head_and_tail_windows](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L456) 断言 8 MiB 头尾窗口的身份元数据取头窗口、最近活动取尾窗口、计数标 `stats_truncated`；[cjk_tail_window_starting_mid_character_still_lists](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L124) 与 [tail_window_starting_mid_character_yields_complete_lines](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/src/json.rs#L169) 断言窗口切在多字节字符中间时从完整行起读；[skipped_bad_lines_spend_the_head_window_budget](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L226) 断言跳过的坏行计入窗口预算；[total_scan_budget_keeps_newest_files_and_flags_truncation](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L511) 断言 256 MiB 总预算耗尽即停止并标 `truncated`；[oversized_sqlite_snapshot_is_refused_without_touching_the_store](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L338) 断言超 256 MiB 的主库 + WAL 返回 `StoreTooLarge`；[rejects_transcript_pages_above_the_hard_cap](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1096) 断言单页超过 500 条返回 `InvalidRequest`；前端 [shows a truncation notice when a harness list exceeds the hard cap](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L466) 与 [shows a truncation banner when the transcript only covers the tail window](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L490) 断言两种截断提示可见。恰好等于上限的边界与 Pi 单 harness 总预算由 circus#1736「测试缺口」承接。 |

## Transcript rendering never requests external images

- 风险：Desktop 主 WebView 未配置 CSP，转录里的外部 Markdown 图片在打开会话时就向第三方发请求，泄露浏览行为与 IP。
- 前置状态：转录含外部 URL 的 Markdown 图片、指向任意本地路径的图片，以及会话记录内嵌的图片数据。
- 触发：打开会话阅读（不点击任何预览）。
- 必须成立：打开会话不产生任何第三方网络请求；外部 URL 与任意本地路径图片仅显示占位；内嵌图片数据或经宿主校验交付的会话附件可渲染与预览。
- 禁止结果：自动请求外部 URL；按转录指定的任意本地路径加载图片；依赖不存在的 CSP 拦截。
- 决策依据：根决策 D4。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 含外部 URL / 本地路径 / 内嵌数据三类图片的转录夹具，断言打开时无外部请求、占位渲染与内嵌预览可用。 | Covered | [never requests external markdown images from the user bubble or the assistant body](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L583) 对用户气泡与助手正文各覆盖远程 URL、`http`、引用式、Windows 本地路径、POSIX 路径、`file:` 六种拼写（全部占位、`img` 不出现）与 `data:`（唯一渲染为 `<img>`）；[never requests external markdown images when opening a transcript](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L847) 断言打开会话不触发任何图片请求；[renders an embedded image part as a thumbnail that previews in place](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L640) 断言 `image` part 的 `data:` 缩略图与点击预览可用。 |

## Resume commands are shell-safe and validated

- 风险：恢复命令拼接被非法 id 或路径注入，跨 Shell 转义错误导致执行意外命令。
- 前置状态：合法外部会话；含空格与单引号的工作目录；含 Shell 元字符/控制字符的 `nativeSessionId`；未知 harness。
- 触发：分别以 POSIX 与 PowerShell 请求生成恢复命令。
- 必须成立：合法请求生成含目录切换的单行命令，路径按目标 Shell 完整转义（POSIX 单引号闭合转义、PowerShell 单引号翻倍）；非法 id 与未知 harness 被拒绝（invalid request）；宿主不拉起终端或注入按键。
- 禁止结果：未转义拼接；接受含元字符的 id；生成命令后直接执行。
- 决策依据：根决策 D4，不变量 5。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 两种 Shell 各断言转义结果精确字符串；非法 id、空输入、未知 harness 各断言拒绝分类；观测无进程启动。 | Covered | [renders_posix_resume_for_claude](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L825) 与 [renders_powershell_resume_for_opencode_and_pi](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L857) 逐字断言两种 Shell 的完整命令（PowerShell 含 `Set-Location -LiteralPath … -ErrorAction Stop`，POSIX 为 `cd -- '…'`）；[escapes_single_quotes_in_paths](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L891) 与 [doubles_every_powershell_single_quote](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L923) 覆盖含空格、ASCII 与弯引号（`‘ ’ ‚ ‛`）的目录；[rejects_unsafe_session_ids_and_unknown_harnesses](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L975)、[rejects_empty_ids_and_unusable_directories](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1011) 与 [rejects_sessions_missing_from_the_store](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/backend/src/native_session.rs#L1038) 断言 `-` 开头的 id、含控制字符或为空的目录、未知 harness 与不在存储中的会话分别返回 `InvalidRequest` / `NotFound`；[backend_reads_transcripts_and_renders_resume_commands](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/e2e/tests/desktop/core/native_session.rs#L236) 经组合 Backend 复核精确命令并断言请求载荷不含目录。恢复命令由后端按 `(harness, id)` 从存储取目录并只返回字符串，代码路径不拉起进程；无进程启动的显式观测尚未单独登记。 |

## WAL databases are read from private snapshots without touching the original

- 风险：读取正被外部进程写入的 WAL 数据库时加锁、触发 checkpoint 或读到不一致快照。
- 前置状态：OpenCode SQLite 处于 WAL 模式且 WAL 非空（外部写入中）；另一副本无 WAL。
- 触发：列表与转录查询。
- 必须成立：非空 WAL 时主库与 WAL 复制到宿主私有临时目录后只读查询，读完清理快照；原目录文件逐字节不变、无新增侧车文件；无 WAL 时以 `immutable=1` 直接只读打开；快照内能读到 WAL 中的最新会话。
- 禁止结果：在原目录打开可写句柄；触发 checkpoint；快照残留在原目录；读不到 WAL 中已提交数据却声称完整。
- 决策依据：根决策 D3，不变量 1。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 非空 WAL 夹具断言快照路径在私有临时目录、查询后清理、原目录深比较不变；断言 WAL 内新会话出现在结果中；无 WAL 路径断言 immutable 打开。 | Partial | [finds_the_wal_beside_a_differently_named_database](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/src/opencode.rs#L1130) 以 WAL 模式写连接保持打开、一条未 checkpoint 的 `ses_wal` 行，断言只有读到 `opencode.sqlite-wal` 才能列出 3 个会话；[snapshots_a_database_with_wal](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/src/opencode.rs#L1112) 断言非空 WAL 时列表含 WAL 中的会话；[snapshot_refuses_a_source_that_changes_mid_copy](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/src/opencode.rs#L1088) 断言复制中途源变化返回 `SnapshotInconsistent`；[oversized_sqlite_snapshot_is_refused_without_touching_the_store](https://github.com/ora-space/desktop/blob/f2e660d33dc7fb144b02dbce8d0b621547570e78/crates/session-store/tests/hard_limits.rs#L338) 在拒读路径上断言原库字节与目录文件集合不变。缺口：正常快照路径的快照目录位置、读后清理与原目录深比较，以及无 WAL 时 `immutable=1` 打开的直接断言，由 circus#1736「测试缺口」承接。 |
