# 只读本地原生会话浏览器核心用例

本文件依据[只读本地原生会话浏览器根决策](../../../../../decisions/desktop/core/agent/native-session/0-read-only-native-session-browser.md)（`implemented`）维护验证义务。
实现由 [desktop#895](https://github.com/ora-space/desktop/pull/895) 交付（合并提交 `f2e660d3`），界面与契约细分由
[desktop#929](https://github.com/ora-space/desktop/pull/929) 交付（合并提交 `573afaef`），下列证据固定在 `573afaef`；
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
| 三种存储各断言查询前后目录内容深比较不变；观测无外部进程启动与无 Ora 会话写入；凭据哨兵读取被拒绝或不被触碰。 | Partial | [oversized_sqlite_snapshot_is_refused_without_touching_the_store](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L338) 在拒读快照路径上断言原库字节不变、目录只多出外部自己写的 `-wal`、无 `-shm`/快照残留；[snapshot_refuses_a_source_that_changes_mid_copy](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/opencode.rs#L1110) 断言复制期间源变化时返回 `SnapshotInconsistent` 而非交付混合快照。正常快照与 `immutable=1` 两条路径的原目录深比较、无外部进程启动的显式观测、凭据哨兵文件尚无直接证据，由 circus#1736「测试缺口」承接。 |

## Harness failures stay isolated behind dynamic descriptors

- 风险：单个 Agent 存储缺失、损坏或布局演进拖垮整个浏览器，或前端靠硬编码枚举扩展。
- 前置状态：一个 harness 存储缺失（not_installed）、一个布局未知（unsupported_layout）、一个读取失败（read_failed）、一个正常（available）。
- 触发：列表查询。
- 必须成立：`harnesses[]` 逐项返回对应状态与本次返回条数；正常 harness 的列表与转录不受其余失败影响；前端筛选与徽章由 `harnesses[]` 数据驱动，新增 harness 不改前端契约。
- 禁止结果：单项失败清空整个列表或使应用崩溃；把未知布局静默当空列表；前端封闭枚举过滤掉未知 harness。
- 决策依据：根决策 D2，不变量 3；存储异常可见性与 typed 错误文案依据 D4「存储异常可见」。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 四种状态各断言描述符取值与其余 harness 可用性；断言未知布局返回 unsupported_layout 而非空列表；前端以动态描述符渲染未知 harness。 | Partial | [backend_reports_agents_without_stores_as_not_installed](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/e2e/tests/desktop/core/native_session.rs#L284) 经组合 Backend 断言未安装存储的描述符为 `not_installed`、已安装的仍可用；[database_without_a_schema_is_unsupported_not_empty](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/opencode.rs#L1077) 断言无 session 表的库与非 SQLite 文件对列表、单查、转录均返回 `UnsupportedLayout`；[maps_store_errors_to_unavailable_reasons](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1160) 断言 I/O 与 `StoreTooLarge` 映射为 `read_failed`；[corrupted_line_in_one_session_does_not_fail_the_list](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L184) 断言单个损坏文件不拖垮同 harness 列表；前端 [hides zero-message empty sessions by default, displays Pi Agent sessions, and fetches resume on demand](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L339) 以夹具 `harnesses[]` 渲染三个 Agent 的筛选与徽章；[surfaces read_failed and unsupported_layout stores in top-of-list banners without opening the filter popover](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L632) 断言 `read_failed` 与 `unsupported_layout` 的 Agent 在列表顶部各有横幅、同一列表里 `available` 的 harness 正常展示、未安装的未知 harness 不产生横幅。缺口：后端侧四种状态同时出现的描述符组合仍无直接断言；前端只覆盖 `not_installed` 状态下的未知 harness id。 |
| 存储读取失败按 typed `PublicError` 分类上报，界面按错误码给出可读文案而不退化为通用内部错误。 | Partial | [maps_store_errors_to_unavailable_reasons](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1160) 断言 `StoreTooLarge` → `native_session_store_too_large`、`SnapshotInconsistent` → `native_session_unprocessable`、`UnsupportedLayout` → `native_session_not_found`、I/O → 内部错误；[transcript_carries_generation_and_missing_returns_not_found_public_error](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1203) 断言缺失会话返回 `NativeSessionNotFound`；[public_error_codes_match_serde_tags_for_every_variant](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/contracts/src/error.rs#L1168) 断言三个新增错误的 code 与 serde tag 一致；前端 [displays readable transcript error messages for StoreTooLarge, unprocessable, and not_found](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L685) 断言三类错误各有可读文案且不出现内部错误字样。缺口：`unsupported_layout` 被归入 `native_session_not_found`，文案指向「未找到该会话」而实际是目录格式不支持，由 circus#1932 第 4 项承接。 |

## Ora-owned native sessions are identified from binding history

- 风险：Ora 自建的原生会话被当成第三方会话，或归属靠目录启发式误判；同名不同源插件的绑定被误归给首批 harness。
- 前置状态：Ora 会话当前绑定指向原生会话 X；另一 Ora 会话历史段含轮换前的旧 id Y（当前绑定已不是 Y）；用户终端会话 Z 恰好运行在 Ora worktree 目录内；Ora 会话 W 运行在普通目录；另有一条来自其他 Marketplace 来源的同名插件绑定（identifier 相同、namespace 不同，未登记），其 `agent_session_id` 恰等于某条外部原生会话 V 的 id。
- 触发：列表查询。
- 必须成立：X 与 Y 均标注 `origin: "ora"` 并显示 Ora 徽章，保留在列表中不隐藏；Z 标注 `origin: "external"`（目录形状不构成归属）；W 的原生会话标注 `origin: "ora"`；归属匹配按完整 `agent_ref`（含 namespace 段；官方 Marketplace 插件为保留的 `official`，其余来源由 URL 派生）到 harness 的登记映射，跨 harness 同 id 不误判；同名不同源的未登记绑定不构成归属，其 id 碰撞不把 V 误标为 `origin: "ora"`（未登记 `agent_ref` 触发的是下方失败关闭用例，而不是归属匹配）。
- 禁止结果：用工作目录启发式判定归属；剥离来源段按裸 identifier 匹配；轮换后的旧 id 漏标；隐藏 Ora 自建会话；识别过程写入绑定历史或启动插件。
- 决策依据：根决策 D5。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 当前绑定、历史段旧 id、worktree 内终端会话、普通目录 Ora 会话四种情形分别断言 origin 取值；同名不同源绑定做反例，断言不被误归；断言识别前后会话仓库与历史文件不变。 | Partial | [ora_owned_sessions_are_marked_and_never_resumable](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1280) 以普通目录的当前绑定断言 `origin: "ora"`；[rotated_binding_ids_still_mark_ora_sessions](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1334) 断言轮换后旧 id 仍标 `ora`、当前 id 亦标 `ora`；[registry_keys_on_full_agent_refs](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1261) 断言裸 identifier 与 `other/ora-space.claude` 均不匹配登记表；[unregistered_agent_ref_blocks_only_matching_ids](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1448) 以 `other/ora-space.claude` 绑定做同名不同源反例：其 id 碰撞的会话标 `unknown` 而非 `ora`，不碰撞的会话标 `external`；前端 [marks Ora-owned sessions on the list row and offers neither copy nor preview resume controls](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L530) 断言列表行本身显示 Ora 徽章、详情页保留徽章与可见指引、既不渲染复制也不渲染预览入口且不发起恢复命令请求。缺口：工作目录启发式已从实现中移除，「worktree 目录内的终端会话标 external」没有专门夹具；识别前后会话仓库与历史文件不变的深比较未单独断言。 |

## Binding ids equal native store ids for every registered harness

- 风险：D5 的匹配前提（ACP 插件记下的 id 即 CLI 存储会话 id）不成立时，所有 Ora 自建会话被标成 external 并放行恢复命令，造成双写。
- 前置状态：真实安装官方来源的 Claude Code 与 OpenCode 插件及对应 CLI（非夹具环境）。
- 触发：用真实插件经 Ora 创建会话并完成一轮对话，重启 Desktop 后执行 load/resume 并再对话一轮，分别检查原生存储与浏览器列表。
- 必须成立：每个登记映射的 harness 在创建及续聊后均对应同一个原生会话，其 id 等于绑定 `agent_session_id`（Claude Code 为 JSONL 转录文件名，OpenCode 为会话表主键），浏览器始终标注 `origin: "ora"`，后端拒绝生成恢复命令；续聊不得另开原生会话。记录插件、适配器与 CLI 版本，适配器升级后重跑本核验。
- 禁止结果：只用夹具构造的绑定证明该前提；前提不成立时仍登记映射并放行恢复命令（此时须登记经核验的 id 映射，或该 harness 一律拒绝恢复命令）。
- 决策依据：根决策 D5「匹配前提」与「前提不成立时失败关闭」。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 逐一验证登记映射的 harness 在创建并对话、重启后 load/resume 并再对话一轮后，原生会话 id 始终与绑定一致、未另开会话，列表始终标注 `ora` 且恢复命令被拒绝；记录插件、适配器与 CLI 版本。 | Covered | Windows 官方 Marketplace 真机核验。`official/ora-space.claude` 0.4.18（claude-agent-acp 0.113.0、Claude Code CLI 2.1.331）与 `official/ora-space.opencode` 0.7.0-opencode2.1（直接转发 ACP 给捆绑的 OpenCode CLI 2.0.32）。[单轮核验](https://github.com/ora-space/circus/issues/1725#issuecomment-7312408206) 核对绑定 id 与 Claude 转录文件名、OpenCode 会话主键相等，并验证列表归属及恢复命令拒绝。[重启续聊核验](https://github.com/ora-space/circus/issues/1743#issuecomment-7341662921) 核对 Claude 续写同一个转录文件且 `sessionId` 保持不变、OpenCode 消息追加到同一会话且未新增会话行，列表仍标 `ora` 且恢复命令仍被拒绝。 |
| 适配器改写 id 且没有经核验的映射时，断言该 harness 一律拒绝生成恢复命令。 | Missing | 尚无直接证据。适配器升级后重跑真插件核验用于发现 id 不一致：当前登记表 [`registered_harness`](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L409) 只按完整 `agent_ref` 登记到 harness 并按 id 匹配，没有「拒绝整个 harness」的登记项，id 不一致时未匹配的会话仍标 `external` 并照常生成恢复命令。发现不一致后，若能登记经核验的 id 映射，须直接调用后端验证 Ora 自建会话的恢复命令被拒绝、符合恢复条件的外部会话仍可生成命令；若没有经核验的映射，须登记为拒绝该 harness，并直接调用后端验证该 harness 的恢复命令一律被拒绝。现有投影失败用例只覆盖会话仓库读取失败。 |

## Incomplete or unknown attribution projections fail closed

- 风险：绑定历史投影不可用或不完整（历史缺失或不可读返回 `Unavailable`；为空、损坏或触发会话域现行三层上限返回 `Incomplete`）时，「读取成功但没匹配」把 Ora 自建会话标成 external 并放行恢复命令；未登记 `agent_ref` 的绑定可能对应未登记插件写进首批存储的原生会话，同样不得放行；但失败关闭不得扩大到与未登记绑定无 id 碰撞的会话。
- 前置状态：情形一：某 Ora 会话的旧绑定只存在于绑定历史可核验范围之后（现行实现中为匹配绑定记录总量超过 8 MiB 或文件超过 1 GiB 异常保护上限；改动前为 8 MiB 文件前缀截断），当前绑定已变更，原生会话 id 等于该旧绑定；情形二：绑定历史含一条未登记 `agent_ref` 的绑定，原生会话 U 的 id 等于其 `agent_session_id`，另一原生会话 T 的 id 不等于任何未登记绑定的 id；两种情形下其余归属事实均可读。
- 触发：列表查询，并对情形一中的会话、情形二中的 U 与 T 分别请求生成恢复命令（含绕过前端直接调用后端）。
- 必须成立：情形一（`Incomplete`）：未匹配会话不得标 `origin: "external"`（标 `origin: "unknown"`，前端不渲染复制入口），恢复命令生成一律拒绝，直到归属可核验；情形二（未登记 `agent_ref`）：仅 U 标 `origin: "unknown"` 并被拒绝恢复命令，同一环境的 T 仍标 `origin: "external"` 并正常生成恢复命令；该 `agent_ref` 核验登记后按登记结果处理。
- 禁止结果：把「成功读取但没匹配」当作已证明不属于 Ora；投影不完整时放行生成；把未知归属会话标成 external；一条未登记绑定使整个环境所有会话的恢复命令被拒绝。
- 决策依据：根决策 D5「失败关闭（投影失败或不完整）」与「失败关闭（未登记 `agent_ref`，按 id 收窄）」，不变量 7。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 旧绑定只存在于可核验范围之后的夹具断言 origin 为 unknown 且后端整体拒绝恢复命令；未登记 `agent_ref` 夹具断言碰撞 id 的会话 U 为 unknown 且被拒绝、同环境不碰撞的会话 T 正常放行；两种情形各断言归属可核验的对照不受影响。 | Partial | [truncated_history_fails_the_projection_closed](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1503) 断言旧 id 对应的会话在历史投影不完整后标 `unknown` 且恢复命令被拒（该夹具在改动前触发 8 MiB 文件前缀截断，现行实现中触发的是匹配绑定记录总量上限）。[empty_history_fails_the_projection_closed](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1606) 断言空历史下当前绑定仍标 `ora`，旧 id 与无关外部会话均标 `unknown` 且恢复命令被拒。[unregistered_agent_ref_blocks_only_matching_ids](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1448) 断言 U 标 `unknown` 且恢复命令拒绝（内部分类 `HostUnavailable`，对外 `invalid_request`）、T 标 `external` 且正常生成命令。[前端归属未确认指引](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L776) 断言 `unknown` 行无复制入口并显示指引。缺口：无关外部会话在上限触发时同样被拒的对照已由[长历史流式绑定投影核心用例](../session/streaming-binding-history-projection.md)（desktop `b00c8d79d8a77cd6941f4f748572e9a92f150f11`）直接覆盖；当前绑定仍标 `ora` 的列表对照仍缺，由 circus#1736「测试缺口」承接。 |

## Resume commands are never issued for Ora-owned or unverifiable sessions

- 风险：为 Ora 自建会话生成恢复命令后，用户在 CLI 里与 Ora 双写同一会话。
- 前置状态：原生会话 X 可由绑定历史证明属于 Ora；另一请求的归属投影（会话仓库）读取失败；外部会话 Z 归属可核验。
- 触发：分别对 X、投影失败时的任意会话、Z 请求生成恢复命令（含绕过前端直接调用后端，伪造 external 标记）。
- 必须成立：X 的请求被后端拒绝（invalid request），前端对 `origin: "ora"` 不渲染复制入口并提示回 Ora 会话继续；投影失败时恢复命令生成一律拒绝（失败关闭）；Z 正常生成。
- 禁止结果：信任前端传入的归属标记；投影失败时放行生成；为 Ora 自建会话渲染可点击的复制命令。
- 决策依据：根决策 D5，不变量 7；按需获取与拒绝原因可见依据 D4「恢复命令按需获取与拒绝可见」。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 后端直接调用断言 Ora 自建与投影失败两种拒绝及外部会话放行；前端断言 ora 行无复制入口且有指引文案。 | Covered | [ora_owned_sessions_are_marked_and_never_resumable](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1280) 与 [unverifiable_ownership_refuses_resume](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1408) 直接调用后端：Ora 自建会话的拒绝内部分类是 `InvalidRequest`，归属投影不可核验时的拒绝内部分类是 `HostUnavailable`，两者对外的 `PublicError` 都是 `invalid_request`；同一夹具里的外部会话正常生成命令；请求契约不含归属字段，后端只按绑定事实判定。[backend_marks_ora_owned_sessions_and_refuses_their_resume](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/e2e/tests/desktop/core/native_session.rs#L310) 经组合 Backend 复核同一结论；前端 [marks Ora-owned sessions on the list row and offers neither copy nor preview resume controls](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L530)、[offers no resume command when ownership is unverified](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L776)、[evicts all shell resume caches on refresh, does not retry rejections, and disables both resume buttons](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L1126) 与 [shows no ownership guidance for an external session](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L1436) 断言 `ora` / `unknown` 行无复制入口、有可见指引且不发起恢复命令请求，刷新后被拒绝即同时禁用复制与预览且只请求一次，`external` 行正常提供命令且无指引。 |
| 恢复命令按需获取：选中会话不请求，打开预览、切换 Shell 或点击复制时才请求；后端拒绝时界面就地显示原因（`invalid_request`、`native_session_not_found`）并同时禁用复制与预览入口。 | Covered | [hides zero-message empty sessions by default, displays Pi Agent sessions, and fetches resume on demand](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L339) 断言仅选中会话不发起请求、点击复制才请求一次；[evicts all shell resume caches on refresh, does not retry rejections, and disables both resume buttons](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L1126) 断言打开预览按默认 Shell 请求、切换 Shell 再请求、刷新后当前 Shell（PowerShell）的缓存被清掉、点击复制重新请求且被拒绝时只请求一次并同时禁用复制与预览；[shows a readable not-found rejection reason when a session disappears before resume](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L1223) 断言 `native_session_not_found` 的拒绝原因可见且两个入口都被禁用。遗留：刷新用例先分别取过 POSIX 与 PowerShell 的命令，但刷新后只在 PowerShell 上点击复制，非活跃 Shell（POSIX）的缓存是否也被清掉没有断言，由 circus#1932 第 7 项承接。 |

## Oversized stores degrade at declared hard limits

- 风险：上千会话或百兆级存储导致无界读取、冷启动卡死或内存耗尽；列表扫描随历史总量无界增长。
- 前置状态：单 harness 超过 2000 条会话；单个 JSONL 转录文件超过 64 MiB；单个 JSONL 会话文件的列表元数据扫描超过 8 MiB 头尾窗口（中段含大量消息）；单 harness 列表扫描总量超过 256 MiB；OpenCode 主库 + WAL 合计超过 256 MiB；客户端请求单页超过 500 条。
- 触发：列表查询、转录读取、快照复制路径与超页请求。
- 必须成立：列表按最近活动倒序保留最新 2000 条，描述符 `truncated: true`、`truncationReason: "session_cap"` 且 `sessionCount` 为实际返回条数；总扫描预算耗尽即停止扫描剩余文件，描述符 `truncated: true`、`truncationReason: "scan_budget"`；条数上限与扫描预算同时触发时只上报 `scan_budget`（扫描预算优先于条数上限）；两种截断在界面上按原因分别提示并点名受影响的 Agent，不承诺在 Ora 内搜索能找回被丢弃条目；列表元数据只从头、尾各 4 MiB 窗口读取（均从完整行边界起），跨窗口的计数与用量标为下界（如 `statsTruncated: true`）且界面显示「至少」；超限 JSONL 转录只读末尾 64 MiB 窗口（从窗口内第一个完整行起读），响应 `truncated: true` 且界面提示仅显示最近部分；超限 SQLite 不复制不打开，该 harness 状态 `read_failed`，其余 harness 正常；超页请求被拒绝（invalid request）。
- 禁止结果：无界读取或整文件大块分配；为列表元数据整文件流式读完；静默丢弃不标截断；两种截断原因混用同一条文案；两者同时触发时报 `session_cap`；提示暗示客户端搜索或筛选能找回被丢弃条目；把下界计数报成精确总数；超限快照仍复制；实现私自放宽上限。
- 决策依据：根决策 D6，不变量 8。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 六个上限各以超限夹具断言截断/降级取值与其余存储可用性；断言截断与下界标记进入契约与界面提示；断言转录窗口与列表头尾窗口起点均为完整行边界；总预算夹具断言停止扫描且描述符标截断。 | Partial | [超出列表上限](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L28) 与[低于列表上限](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L55) 验证 2000 条上限的排序、保留和截断。[Claude](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L84) 与 [Pi](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L297) 验证 64 MiB 转录截断及 Pi 窗外父节点处理。[Claude 头尾扫描](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L385) 与 [Pi 头尾扫描](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L456) 验证元数据取值及 `stats_truncated`。[列表的多字节边界](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L124)、[尾窗完整行](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/json.rs#L169) 和[头窗坏行计入预算](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L226) 验证窗口边界。[Claude 总预算测试](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L511) 以注入预算验证停止扫描与存储层截断标记。[SQLite 快照超限](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L338) 返回 `StoreTooLarge`，[转录页超限](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1240) 返回 `InvalidRequest`。[区分两种截断原因并点名 Agent](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L585) 断言 `session_cap` 与 `scan_budget` 各有独立提示、点名全部受影响的 Agent 且不出现搜索或筛选能找回的措辞；[转录截断提示](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L736) 有前端断言；存储层 [cap_list_marks_session_cap_truncation](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/lib.rs#L523) 断言条数上限标 `SessionCap`、未超限为空，[list_sessions_with_budget_reports_scan_budget_reason](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/claude.rs#L883) 与 Pi 的 [lists_and_reads_branched_pi_session](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/pi.rs#L849) 断言预算耗尽标 `ScanBudget`，[serializes_generation_and_truncation_reason_wire_shape](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/contracts/src/native_session.rs#L369) 断言两种原因与代际标记的 wire shape；[头部与列表行的「≥」口径](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L1259) 断言下界标记只出现在 `statsTruncated` 的会话上且与摘要数值一致。缺口：默认 256 MiB 总预算、Pi 总预算、恰好等于上限的边界、超限与其余存储可用性的组合仍缺直接证据，由 circus#1736「测试缺口」承接；后端把存储层截断原因投影到描述符的合并逻辑与 DTO 映射无直接断言（合并发生在 [`NativeStore::list_sessions`](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/lib.rs#L385) 的 `read.truncation_reason.or(capped.truncation_reason)`，存储层原因优先于条数上限），两种截断同时触发时的优先级也没有断言，由 circus#1932 第 7 项承接。 |

## Transcript rendering never requests external images

- 风险：Desktop 主 WebView 未配置 CSP，转录里的外部 Markdown 图片在打开会话时就向第三方发请求，泄露浏览行为与 IP。
- 前置状态：转录含外部 URL 的 Markdown 图片、指向任意本地路径的图片，以及会话记录内嵌的图片数据。
- 触发：打开会话阅读（不点击任何预览）。
- 必须成立：打开会话不产生任何第三方网络请求；外部 URL 与任意本地路径图片仅显示占位；内嵌图片数据或经宿主校验交付的会话附件可渲染与预览。
- 禁止结果：自动请求外部 URL；按转录指定的任意本地路径加载图片；依赖不存在的 CSP 拦截。
- 决策依据：根决策 D4。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 含外部 URL / 本地路径 / 内嵌数据三类图片的转录夹具，断言打开时无外部请求、占位渲染与内嵌预览可用。 | Covered | [never requests external markdown images and strips data: links from href](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L834) 对用户气泡与助手正文各覆盖远程 URL、`http`、引用式、Windows 本地路径、POSIX 路径、`file:` 六种拼写（全部占位）与 `data:image/*`（唯一渲染为 `<img>`），并断言 `data:` 链接的 `href` 被剥离、`https` 链接保留；[allows data:image/* only on <img src> and blocks it on links](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L175) 与 [allows only http, https, and mailto on link href and blocks external img src and dangerous schemes](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L206) 直接断言 URL 转换白名单（`data:text/html`、`javascript:`、`file:` 一律剥离）；[never requests external markdown images when opening a transcript](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L1478) 断言打开会话不触发任何图片请求；[renders an embedded image part as a thumbnail that previews in place](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L904) 断言 `image` part 的 `data:` 缩略图与点击预览可用。遗留：被拒链接仍渲染成 `href=""` 的锚点、外部图片占位丢失原始 URL 的 `title`，由 circus#1932 第 2、3 项承接。 |

## Resume commands are shell-safe and validated

- 风险：恢复命令拼接被非法 id 或路径注入，跨 Shell 转义错误导致执行意外命令。
- 前置状态：合法外部会话；含空格与单引号的工作目录；含 Shell 元字符/控制字符的 `nativeSessionId`；未知 harness。
- 触发：分别以 POSIX 与 PowerShell 请求生成恢复命令。
- 必须成立：合法请求生成含目录切换的单行命令，路径按目标 Shell 完整转义（POSIX 单引号闭合转义、PowerShell 单引号翻倍）；非法 id 与未知 harness 被拒绝（invalid request）；宿主不拉起终端或注入按键。
- 禁止结果：未转义拼接；接受含元字符的 id；生成命令后直接执行。
- 决策依据：根决策 D4，不变量 5。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 两种 Shell 各断言转义结果精确字符串；非法 id、空输入、未知 harness 各断言拒绝分类；观测无进程启动。 | Covered | [renders_posix_resume_for_claude](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L908) 与 [renders_powershell_resume_for_opencode_and_pi](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L940) 逐字断言两种 Shell 的完整命令（PowerShell 含 `Set-Location -LiteralPath … -ErrorAction Stop`，POSIX 为 `cd -- '…'`）；[escapes_single_quotes_in_paths](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L974) 与 [doubles_every_powershell_single_quote](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1006) 覆盖含空格、ASCII 与弯引号（`‘ ’ ‚ ‛`）的目录；[rejects_unsafe_session_ids_and_unknown_harnesses](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1058)、[rejects_empty_ids_and_unusable_directories](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1094) 与 [rejects_sessions_missing_from_the_store](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1121) 断言 `-` 开头的 id、含控制字符或为空的目录、未知 harness 与不在存储中的会话分别返回内部分类 `InvalidRequest` / `NotFound`（对外 `invalid_request` / `native_session_not_found`）；[backend_reads_transcripts_and_renders_resume_commands](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/e2e/tests/desktop/core/native_session.rs#L236) 经组合 Backend 复核精确命令并断言请求载荷不含目录。恢复命令由后端按 `(harness, id)` 从存储取目录并只返回字符串，代码路径不拉起进程；无进程启动的显式观测尚未单独登记。 |

## WAL databases are read from private snapshots without touching the original

- 风险：读取正被外部进程写入的 WAL 数据库时加锁、触发 checkpoint 或读到不一致快照。
- 前置状态：OpenCode SQLite 处于 WAL 模式且 WAL 非空（外部写入中）；另一副本无 WAL。
- 触发：列表与转录查询。
- 必须成立：非空 WAL 时主库与 WAL 复制到宿主私有临时目录后只读查询，读完清理快照；原目录文件逐字节不变、无新增侧车文件；无 WAL 时以 `immutable=1` 直接只读打开；快照内能读到 WAL 中的最新会话。
- 禁止结果：在原目录打开可写句柄；触发 checkpoint；快照残留在原目录；读不到 WAL 中已提交数据却声称完整。
- 决策依据：根决策 D3，不变量 1。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 非空 WAL 夹具断言快照路径在私有临时目录、查询后清理、原目录深比较不变；断言 WAL 内新会话出现在结果中；无 WAL 路径断言以 `immutable=1` 打开。 | Partial | [finds_the_wal_beside_a_differently_named_database](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/opencode.rs#L1152) 保持写连接打开并断言能读到 WAL 中未 checkpoint 的 `ses_wal`。[snapshots_a_database_with_wal](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/opencode.rs#L1134) 放入非空的全零 WAL，断言仍能列出两个已有会话且原目录没有新增 `-shm`。[oversized_sqlite_snapshot_is_refused_without_touching_the_store](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/tests/hard_limits.rs#L338) 在拒读路径断言原库字节与目录文件集合不变。正常快照的目录位置、读后清理、原目录深比较及无 WAL 时的打开模式由 circus#1736 承接。 |
| 快照复制前后源文件指纹变化时拒绝继续查询，列表描述符报告 `read_failed`。 | Partial | [snapshot_refuses_a_source_that_changes_mid_copy](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/opencode.rs#L1110) 在两次复制之间增大主库，断言返回 `SnapshotInconsistent`。后端描述符仍缺直接断言，由 circus#1736「测试缺口」承接。 |

## Transcript paging stays consistent while the store changes

- 风险：偏移分页在尾窗移动、子代理行穿插、Pi 活跃叶子变化时，同一偏移指向不同内容，翻页会漏条目或重复条目；刷新按旧偏移逐页重拉同样如此。
- 前置状态：一个需要多页读取的会话；翻页期间外部 Agent 追加写入（Claude Code 主文件或子代理文件增长、Pi 活跃叶子变化、OpenCode 同会话新增消息、OpenCode 其他会话写入）。
- 触发：加载第 1 页后继续翻页；翻页期间点击侧栏刷新。
- 必须成立：每页响应带 `generation` 代际标记；会话未变时各页代际一致，会话变化时代际改变；后续页与第 1 页代际不一致时，阅读器丢弃已读各页、重置回第 1 页并提示会话在分页期间被更新；刷新把转录查询重置回第 1 页（`offsetEntries: 0`），不按旧偏移逐页重拉。
- 禁止结果：把与实际读取内容不符的代际标记返回给客户端；代际漂移后继续拼接不一致的页；刷新按旧偏移逐页重拉。
- 决策依据：根决策 D4「分页与代际标记」、D3。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 三个 harness 各断言代际标记在会话未变时跨页稳定、在会话变化时改变（Claude Code 为主文件与子代理文件指纹，Pi 为文件指纹加当前活跃叶子 id，OpenCode 为会话级指纹且其他会话的写入不影响本会话）。 | Partial | [transcript_generation_changes_on_main_or_subagent_growth](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/claude.rs#L845) 断言跨页稳定、主文件或子代理文件增长后改变；[lists_and_reads_branched_pi_session](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/pi.rs#L849) 断言代际以当前活跃叶子 id 结尾、追加新分支叶子后改变；[transcript_generation_tracks_only_target_session](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/session-store/src/opencode.rs#L1207) 断言同会话跨页稳定、其他会话写入不影响本会话、本会话新增消息后改变。缺口：OpenCode 1.x 的代际标记无直接断言；Pi 与 Claude 的指纹取自读取之后，可能给旧内容贴上新指纹（circus#1925）；OpenCode 2.x 为生成代际标记每页整段扫描会话正文（circus#1924）；OpenCode 1.x 的代际标记由 circus#1932 第 7 项承接。 |
| 契约与后端响应携带代际标记，缺失会话返回 typed `native_session_not_found`。 | Covered | [serializes_generation_and_truncation_reason_wire_shape](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/contracts/src/native_session.rs#L369) 断言 `generation` 与 `truncationReason` 的 wire shape；[transcript_carries_generation_and_missing_returns_not_found_public_error](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/crates/backend/src/native_session.rs#L1203) 断言响应带非空代际标记、缺失会话返回 `NativeSessionNotFound`。 |
| 前端在代际一致时正常翻页、代际漂移时重置回第 1 页并提示、刷新时重置回第 1 页且不重放旧偏移。 | Covered | [loads subsequent transcript pages normally when generation matches and resets to page 1 on refresh](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L957) 断言代际一致时翻页偏移依次为 0、1，刷新后为 0、1、0 且不重放旧偏移；[resets transcript to page 1 and displays a drift notice when generation changes mid-pagination](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L1031) 断言漂移时重置回第 1 页并显示提示。遗留：重新打开发生过漂移的会话时提示会重复出现，由 circus#1932 第 5 项承接。 |

## Large diffs and tool output stay bounded in the reader

- 风险：编辑类工具的同步行级 Diff 与无界工具输出在 UI 线程上卡死界面，大文件改写时界面冻结数秒。
- 前置状态：一次编辑类工具调用的前后文本合计超过 800 行或 100,000 字符；一次工具或命令输出、或一次普通工具的原始输入超过 400 行或 64,000 字符。
- 触发：打开会话阅读。
- 必须成立：Diff 在计算前施加 800 行 / 100,000 字符上限，超限不计算行内差异并显示显式提示；工具与命令输出、普通工具的原始输入默认折叠在有界块内（前 400 行 / 64,000 字符）并提供按需展开；渲染上限不改变 D6 的读取上限。
- 禁止结果：超限仍同步计算全量差异；无界渲染整段输出或普通工具的原始输入；把渲染上限当作读取上限放宽。
- 决策依据：根决策 D4「有界渲染」。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 超限编辑不计算行内差异并显示提示，恰好等于行数上限时仍计算；未超限时正常渲染；工具与命令输出、普通工具的原始输入默认有界且可按需展开。 | Partial | [skips inline diff calculation when a file edit exceeds the line limit](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-session-activity.test.tsx#L53)、[keeps a diff at the line limit when both sides end with a newline](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-session-activity.test.tsx#L89) 与 [counts rendered lines for the notice when both sides end with a newline](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-session-activity.test.tsx#L122) 断言行数上限两侧的行为；[renders a normal edit diff through the shared bounded DiffView](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-session-activity.test.tsx#L24) 断言未超限时正常渲染；[truncates oversized tool output by default and lets the user expand it on demand](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-session-activity.test.tsx#L153) 断言工具输出默认有界并可展开（夹具用命令类工具的输出）。缺口：普通工具的原始输入与工具输出共用同一个 [`BoundedPre`](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-session-activity.tsx#L82)，但原始输入块的有界渲染没有单独断言，由 circus#1932 第 7 项承接；两个字符上限（Diff 的 100,000 字符与工具输出的 64,000 字符）与「超限时确实不调用 `diffLines`」无直接断言，同样由 circus#1932 第 7 项承接；超限时看不到这次写入的内容，由 circus#1926 承接。 |
| 上限同样作用于 Ora 主聊天的工具调用块。 | Partial | 主聊天与本地会话复用同一个 [`DiffView`](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/chat/diff-view.tsx#L27)（上限常量与超限分支），本地会话侧有上列直接断言；主聊天侧没有专门用例。 |

## Reader state never leaks across sessions or panes

- 风险：快速切换会话时在途响应串到当前会话；无关状态变化让已渲染的轮次全部重渲染；本地会话面板与工作流编辑器、定时任务面板同时打开互相遮挡。
- 前置状态：两个会话的转录与恢复命令请求同时在途；已渲染多轮对话的会话上触发复制 cwd、打开命令预览、加载第 2 页；本地会话面板打开时触发打开运行会话或定时任务历史。
- 触发：快速切换会话；复制 cwd、打开命令预览、加载第 2 页；点击运行会话通知或定时任务历史入口。
- 必须成立：迟到的响应不改变当前选中会话的转录与恢复命令；已渲染的轮次在无关状态变化时不重渲染；打开运行会话或定时任务历史会关闭本地会话面板，工作流编辑器、定时任务与本地会话三个面板至多开一个。
- 禁止结果：把上一个会话的转录或恢复命令显示到当前会话；每次无关状态变化都重解析并重渲染全部轮次；多个会话面板同时打开。
- 决策依据：根决策 D4（本地会话视图占用侧栏的两栏布局）。面板互斥的具体规则未在 specs 单独决策，本用例只登记现有实现证据。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 快速切换会话时在途响应不串到当前会话。 | Partial | [prevents cross-contamination when rapidly switching sessions while requests are in flight](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-sessions-pane.test.tsx#L1351) 断言迟到的另一会话转录不会出现在当前选中的详情页。缺口：切换会话时恢复命令不串味无直接断言，由 circus#1932 第 7 项承接。 |
| 复制 cwd、打开命令预览、加载第 2 页不重渲染已渲染的轮次。 | Covered | [does not re-render memoized turns when copying cwd, opening resume preview, or loading page 2](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/native-sessions/native-session-detail-memo.test.tsx#L68) 断言三类操作后已渲染轮次的 Markdown 渲染次数保持不变，加载第 2 页只渲染新增轮次。 |
| 打开运行会话或定时任务历史会关闭本地会话面板；三个面板至多开一个。 | Covered | [keeps workflow, Scheduled Task, and native sessions panes mutually exclusive](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/state/stores/ui-store.test.ts#L56) 与 [opens the scheduled task pane with a one-shot history deep link and closes other panes](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/state/stores/ui-store.test.ts#L201) 断言面板互斥；[announces a started run with a toast that closes native sessions and navigates to the new session](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/state/data/scheduled-task-events.test.ts#L105) 与 [announces a missed occurrence and deep-links to task history while closing native sessions](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/state/data/scheduled-task-events.test.ts#L254) 断言两条入口都会关闭本地会话面板；[opens Local sessions from the action stack, returns with Back, and suppresses Cmd/Ctrl+N](https://github.com/ora-space/desktop/blob/573afaef579c362c333a97d9c2f763ae3e0a5e5f/packages/app-shell/src/features/workspace/workspace-sidebar.test.tsx#L2223) 断言从侧栏入口打开与返回。 |
