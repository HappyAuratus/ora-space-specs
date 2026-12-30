# 共享 ACP 入口的接纳与结算

以下用例依据[共享 ACP 入口决策](../../../decisions/node/agent-runtime/20261229-bound-shared-acp-ingress.md)。小容量夹具验证失败语义，默认容量另用正常负载验收。除另有标注外，下列函数名对应 Desktop `089e07ae` 的代表性测试，可在各 crate 内按名称定位。

## Accepted Updates Form One Ordered Prefix

- 风险在于共享积压失控，或第二次拒绝造成缺帧。
- 前置状态为会话已登记，分别有、无活动轮次。触发时交错普通更新、已知和未知扩展，分别超过条数与字节。
- 必须在首个共享队列前归属，禁止静默淘汰或封口后复开。依据 D1、D3。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 已知扩展计额、未知扩展零占用，跨越旧 FIFO 容量后仍不二次拒绝。`routes_subagent_update_extensions_in_wire_order_through_process_generation`、`running_owner_drains_a_burst_larger_than_its_queue`。仍缺未知扩展额度断言 |
| Partial | 实时、历史和重载逐条同序，活动轮次仅一次失败，无活动轮次只转为 Stopped。`reader_seal_preserves_live_disk_replay_and_neighbor`。仍缺通过入口封口验证空闲会话持久化状态的断言 |
| Covered | 登记预留后、路由发布前达到封口条件，移交已接纳的前缀且只发一次失败。`seal_during_publication_preserves_setup_prefix_and_terminal` |

## Control Frames Respect The Seal

- 风险在于响应被普通更新阻塞，或迟到响应覆盖终态。
- 前置状态为更新恰好用满。触发时在封口前后分别注入响应与权限请求。
- 必须遵守响应围栏，禁止控制消息越过前缀或封口后改判成功。依据 D3、D5。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 满而未封时控制仍可接纳，封后响应只清账，权限回 Cancelled。`unread_permissions_return_capacity_and_cancel_only_their_own_id`。仍缺满额时同时注入两类控制的组合 |
| Partial | 响应条数不足时不发送，单响应及聚合字节超额各使关联请求失败，轮次响应超额还须封口。`response_slots_are_bounded_and_reusable`、`oversized_prompt_preserves_neighbors_and_fifo`。未逐项验证传输层未发送 |
| Partial | 单会话权限条数或字节超额时回 Cancelled 并封口，仅全代不足时只取消本次请求。`permission_bytes_last_until_settlement`、`replaced_permissions_share_the_generation_ceiling`。未逐项验证单会话超额后的线上回复 |

## Borrowers Preserve Other Reservations

- 风险在于高流量会话占用邻居保底。
- 前置状态为多会话共享一代。触发时耗尽共享池，再申请借用和新登记。
- 必须保护保底内会话，禁止驱逐既有前缀。依据 D2。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 借用失败仅封申请者，邻居正常完成，保底预留失败仅拒本次建立或附着。`empty_pool_still_protects_neighbors`、`full_registry_parks_only_the_oldest_empty_idle_route`。分别验证保底和登记，未在同一轮触发 |
| Partial | 空闲时接纳最大合法帧，借用空间不足时仅封发送者。`sealed_lane_keeps_prefix_and_releases_once`、`empty_pool_still_protects_neighbors`。按线上大小计费，未解码整帧 |

## Idle Registration Reclamation Preserves Conversations

- 风险在于长期使用耗尽登记，或回收活动轮次。依据 D2 和 D4。
- 前置状态为同代登记已满，最早登记仍有活动轮次。触发第 129 个对话，延迟空闲会话的关闭答复，分别先读取本地历史、先广播 MCP 变更或先请求重新附着。
- 必须保护进行中的轮次。三种顺序下，本地历史读取和健康邻居的发送都无需等待旧关闭。禁止删除历史、在旧关闭结算前重新附着，以及因无效登记回收邻居。

除单独标注的提交外，以下关闭交错的证据见 [Desktop `243d7b91` 的回收测试](https://github.com/ora-space/desktop/blob/243d7b91d3f4857827eb089c15c3e1e926656dff/crates/agent-runtime/src/prompt_policy_tests/prompt_output_overflow.rs#L663-L1147)。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 只回收合格的最久空闲登记。`full_registry_parks_only_the_oldest_empty_idle_route` 验证空闲顺序、跳过积压、无候选及重复 ID 的拒绝，未单独断言未结请求与进行中轮次各自阻止回收。 |
| Covered | 扣住关闭答复，先读取本地历史，结束在途轮次并向邻居发送，三者完成后再请求重新附着。附着排在关闭结算后。`a_parked_conversation_reattaches_on_next_prompt` |
| Covered | 先广播 MCP 变更，再读取历史并向邻居发送。旧关闭答复前两者都完成，保留提供方身份的宿主（如启用会话生命周期管理的 Node）合并多次变更，答复后无需新发送即可按最新版本重新附着。`parked_close_broadcast_then_history` |
| Covered | 不保留提供方身份的宿主在旧关闭结算后不因广播自动附着，下一次发送才按最新 MCP 版本附着。[Desktop `38ce03fb` 的 `parked_close_desktop_loads_latest_mcp_on_next_send`](https://github.com/ora-space/desktop/blob/38ce03fba12adc1cacfb8a15dea2fd113f82fcb5/crates/agent-runtime/src/prompt_policy_tests/prompt_output_overflow.rs#L885-L1185) 使用该策略的夹具，覆盖关闭答复与超时。加载期间目标不变时，无论是否已广播，均只加载一次。首次恢复和第二次加载期间目标各变化一次且均未广播时，依次加载 3、4、5，版本 5 生效后才发送。逐帧核对 `session/load` 的配置和发送时生效的版本。[Desktop 宿主](https://github.com/ora-space/desktop/blob/62bbc80c3b784caeb3421402078353dc84cdb7cb/crates/backend/src/agent_runtime.rs#L328-L389) 采用[默认策略](https://github.com/ora-space/desktop/blob/62bbc80c3b784caeb3421402078353dc84cdb7cb/crates/agent-runtime/src/host.rs#L199-L201) 由源码核对确认。 |
| Covered | 独立的显式停止场景只登记一个会话，无需满额回收。停止后广播变更，发送前目标再变且尚未广播，按需附着时只加载一次最新配置。[Desktop `62bbc80c` 的 `stopped_desktop_loads_unannounced_mcp_once`](https://github.com/ora-space/desktop/blob/62bbc80c3b784caeb3421402078353dc84cdb7cb/crates/agent-runtime/src/prompt_policy_tests/prompt_output_overflow.rs#L894-L1022) 检查加载顺序与发送时的生效版本。 |
| Covered | 先为被回收会话请求重新附着。该发送等待旧关闭，邻居发送和本地历史读取在答复前完成。`parked_close_direct_prompt` |
| Covered | 先广播（保留提供方身份的宿主）或先请求重新附着时，邻居发送和本地历史读取在旧关闭未结算时完成。旧关闭始终无答复时，超时后仍能重新附着并发送。`parked_close_timeout` |
| Covered | 旧关闭无答复时按 5 秒截止点结算。[Desktop `92becf02` 的 `parked_close_timeout`](https://github.com/ora-space/desktop/blob/92becf02bfebf11e78bb5ba6d647e7fdbc02abb8/crates/agent-runtime/src/prompt_policy_tests/prompt_output_overflow.rs#L663-L884) 分别先广播 MCP 和先请求重新附着。暂停的虚拟时钟从观察到 `session/close` 开始计时，首个 `session/load` 必须恰好在 5 秒时出现，提前或延后均失败。 |
| Covered | 旧关闭答复前停止会话，等待中的发送失败，待刷新工作丢弃，未更新 MCP 版本或发出新帧。`parked_close_stop_retires_waiter_before_reply` |
| Covered | 停止、不指定轮次的取消、删除、替换会话执行者或连接换代后，失效的发送不会交给 Agent。`parked_close_rechecks_ownership_before_readmission` |
| Missing | 释放空闲登记后仍能完整读取原有本地历史。现有测试只确认读取成功，未比对历史内容。 |

## MCP Refresh Before Prompt Admission

- 已附着的空闲会话收到发送请求，加载期间目标配置再次变化。广播可能滞后，按过期通知刷新可能重复加载或用旧配置发送。
- 依据 [Desktop MCP 根决策](../../../decisions/desktop/core/agent/session/mcp/0-acp-session-setup-delivery.md) D3，Desktop 每次刷新成功后须复核当前目标。目标稳定后才可按该配置发送，刷新失败禁止沿用旧配置。保留提供方身份的宿主如何执行最终准入检查，见[会话 MCP 刷新与宿主健康](../../../decisions/node/agent-runtime/20261116-session-mcp-refresh-and-host-health.md) D4。
- 以下测试使用宿主策略夹具，无需回收登记。[连续加载断言](https://github.com/ora-space/desktop/blob/38ce03fba12adc1cacfb8a15dea2fd113f82fcb5/crates/agent-runtime/src/prompt_policy_tests/prompt_output_overflow.rs#L1124-L1185)逐帧检查连续加载的配置和发送前的生效版本。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Covered | [连续变化](https://github.com/ora-space/desktop/blob/38ce03fba12adc1cacfb8a15dea2fd113f82fcb5/crates/agent-runtime/src/prompt_policy_tests/prompt_output_overflow.rs#L938-L950)时，前三次加载答复前均有新的未广播配置。依次加载 3、4、5、6，直到 6 生效才发送。 |
| Covered | [过期通知](https://github.com/ora-space/desktop/blob/38ce03fba12adc1cacfb8a15dea2fd113f82fcb5/crates/agent-runtime/src/prompt_policy_tests/prompt_output_overflow.rs#L952-L1006)场景中，加载 3 时已处理版本 4 的广播，答复前目标静默变为 5 或回到 3。加载顺序分别为 3、5 和仅 3，不重复加载。 |
| Covered | [刷新失败](https://github.com/ora-space/desktop/blob/38ce03fba12adc1cacfb8a15dea2fd113f82fcb5/crates/agent-runtime/src/prompt_policy_tests/prompt_output_overflow.rs#L1046-L1085)时，加载 3 期间目标静默变为 4 再变为 5。跳过 4，加载 5 被拒后返回 MCP 准入错误，不发出 `session/prompt`。 |
| Covered | [保留提供方身份的宿主](https://github.com/ora-space/desktop/blob/38ce03fba12adc1cacfb8a15dea2fd113f82fcb5/crates/agent-runtime/src/prompt_policy_tests/prompt_output_overflow.rs#L1008-L1044)只刷新一次就交给宿主最终检查。目标从 3 静默变为 4，测试回调观察到 3 并拒绝提交，未发出提示。此项只验证交接边界。 |

## Establishment Retains Ownership Until Settlement

- 风险在于旧尾部污染新会话，或新建失败后遗留 provider 会话。
- 前置状态为旧 ID 已失效且多次新建在途。触发时交错尾部、早期选项推送、超额和迟到响应。
- 必须按确认 ID 结算，禁止刷新无关期限或用旧推送回滚配置。依据 D4。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 无在途新建时忽略未知 ID，失效尾部不进缓冲，重新附着后恢复。响应含空或非空配置时以快照为准。`confirmed_replacement_may_reuse_a_retired_id`、`an_empty_answer_replaces_a_snapshot_pushed_before_it`。未同时施加持续尾部流量 |
| Partial | 单 ID 和建立总额分别超限仅影响当前 ID，释放其帧和对应 provider 会话，其余有效前缀保序。`setup_is_scoped_to_its_confirmed_id`、`excess_creation_is_cleanup_only`。仍缺建立总额满时跨进程释放验证 |
| Partial | 种类超限只失败当时在途新建，旧尾部不污染下一批，晚到成功仍由原请求关联释放。`identity_failure_does_not_poison_future_creates`、`late_setup_cleanup_discards_only_the_unclaimed_prefix`。仍缺迟到成功清理与下一批交错的组合 |

## Generation Shutdown Never Waits For Consumers

- 风险在于 stdin 停读造成回收死锁，或进程退出导致丢失已接纳帧。
- 前置状态为两代独立运行，某代写入阻塞。触发必需结算无法入队，另测进程先退出及传输故障。
- 必须先停止接纳并移交 FIFO，再通知断连和回收。禁止等待 actor 或中断其他代。依据 D5。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Covered | 在途写占额度，停读期间读泵继续，必需结算满时触发终结，60 秒内第 4 次失败停止自动重启。`stalled_write_counts_toward_the_terminal_queue_limit`、`required_settlement_overflow_ends_only_the_blocked_generation`、`settlement_saturation_trips_the_desktop_restart_circuit` |
| Partial | 无法关联的异常输入超限时只发送一次终止标记。`unmatched_input_cannot_grow_unchecked` 验证入口，不覆盖整代退出。 |
| Partial | 各终结路径均移交前缀，未封会话各一次 ConnectionLost，唤醒写等待者并结清请求。`generation_shutdown_hands_off_the_prefix_before_disconnect`、`required_settlement_overflow_ends_only_the_blocked_generation`。未枚举所有退出原因 |

## Competing Stops Settle Once

- 风险在于竞争导致重复终态或自动重试。
- 前置状态为活动轮次有在途更新与设置。触发溢出和断连的两种先后次序，另在排空期间取消、超时或令输出溢出。
- 必须保留有效停止原因，禁止补发终态和重发轮次。依据 D3、D5。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 入口溢出记 internal，断连记 agent_unavailable，在途设置失败，先取得路由终止权者生效。`old_credit_and_disconnect_cannot_cross_a_seal`、`reader_seal_preserves_live_disk_replay_and_neighbor`。未覆盖在途配置与断连竞争的全部次序 |
| Partial | 排空中其他有效停止沿既有语义结算一次，取消宽限与收敛等待均不重发。`a_queued_stop_beats_output_overflow_and_preserves_the_prefix`、`an_event_queue_overflow_in_the_grace_fails_as_internal`。仍缺各停止原因与排空的组合 |

## Credits Return To Their Original Generation

- 风险在于额度泄漏或跨代误还。
- 前置状态为各池可耗尽。触发正常消费、拒绝、建立失败、重启和旧凭据延迟释放。
- 必须逐项精确归还，禁止副本免费占用或新账受旧代影响。依据 D6。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | actor 取帧时归还，副本独立计额，每轮结束条数和字节回零且可再次用满。`sealed_lane_keeps_prefix_and_releases_once`、`queued_response_retains_its_wire_credit`。未逐池验证副本及再次用满 |
| Missing | 跨代延迟释放只改变原代账目，读泵最多保留一帧未计额。缺少跨代计数和未计额帧峰值的直接断言 |

## Supported Traffic Completes Without Sealing

- 风险在于正常突发或长会话恢复误触保护。
- 前置状态为采用实测默认值。触发两档未知 ID 与邻居交错流量、多会话持续输出、长历史附着和 MCP 刷新。
- 必须完整正常结束，禁止封口、漏事件、下游溢出或自动重试。依据 D2、D6 及容量落地条件。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 默认额度下记录每会话及全代峰值、驻留时长与私有内存趋势，逐条核对实时、落盘、重载及一次正常终态。`running_owner_drains_a_burst_larger_than_its_queue` 仅验证默认额度下单路 512 条有序更新和正常终态。缺少多路、落盘与重载、驻留时长和内存趋势的组合自动化证据 |
| Partial | 两种 session/load 回放都保留原会话，无因超额导致的重建或停止。`session_load_isolates_subagent_replay_from_live_updates`。未直接验证 MCP 刷新时长历史回放经过入口预算 |
