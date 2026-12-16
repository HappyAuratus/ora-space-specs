# 提醒形态与点击导航

决策依据：[桌面通知根决策](../../../decisions/desktop/notification/0-attention-facts-and-click-to-navigate-toasts.md) D4、D5、D8；
运行结束事实见[工作流运行结束提醒](../../../decisions/desktop/notification/20261214-workflow-run-end-attention.md) D3、D4。
根决策已落地，证据指向 ora-space/desktop `main` 提交 `92c3b32d`（ora-space/desktop#956 的合并提交）和 ora-space/desktop#938 的安装包实测记录；运行结束相关的证据指向 `98ca0b54`（ora-space/desktop#959 的合并提交）。
点击相关的义务只能用 NSIS 安装包验证。

## Presentation Must Follow Main Window Focus

- 风险：按 `document.visibilityState` 判断，Ora 被别的窗口遮挡时只发应用内 toast，用户看不到；前台时仍弹系统通知打扰用户；
  正看着目标会话时重复提醒；同一事实重复提醒或同一目标堆积多条通知；把"正看着目标时不提醒"套到定时任务，用户看着运行历史时
  漏掉新的失败。
- 前置状态：主窗口分别处于失焦但可见（被遮挡）、最小化、前台但在看别的视图、前台且正看着目标会话或节点、前台且正看着某个运行
  （选中该运行、没有面板盖住运行视图）、前台且正看着某定时任务的运行历史；某运行已有节点等待参与的系统通知和待补入口。
- 触发：收到聊天、工作流 `AttentionRequired` 或定时任务通知事实，包括同一 `key` 重复投递、同一目标的连续事实、同一运行先失败
  后（恢复再）成功的两次运行结束，以及该运行结束时它仍有节点等待参与的通知。
- 必须成立：失焦（含被遮挡）和最小化时发系统通知并排入待补入口；前台但不看目标时发应用内 toast；前台且正看着聊天或工作流目标时
  不提醒；正看着某个运行时不为它的运行结束提醒，补发待补入口时同样跳过，判断只按 `run_id`；定时任务事实在前台时总是发应用内
  toast，即使正看着该任务的运行历史；同一 `key` 只提醒一次（以前端记住的最近 1,000 个 `key` 为限）；同一目标的新系统通知、应用内 toast 和待补入口替换旧的；
  运行结束按 `run_id` 替换（`Tag` 不含 `failed`），与该运行节点等待参与的通知互不替换，运行结束后节点通知不撤回、待补入口不清理。
- 禁止结果：主窗口在前台时发系统通知；被遮挡时只发应用内 toast；定时任务通知因正看着目标被静默；同一目标同时存在两条系统通知；
  同一运行同时存在两条运行结束通知；运行结束通知替换或撤回该运行的节点通知；"正看着运行"因 `failed` 不同而判断不同。
- 决策依据：根决策 D4、D5、D8，不变量 4、5；运行结束提醒 D3、D4，不变量 4、6、8。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 焦点三态分别得到系统通知、应用内 toast、不提醒，焦点取自宿主窗口而非可见性 | `app_shell::state.notifications.reminder-presenter.test`（前台未看目标、正看着目标、失焦三条）、`app_shell::state.data.scheduled-task-events.test`（`treats a covered window as not in the foreground even though the page stays visible`）、`desktop::web.tauri-platform-adapter.test`（主窗口焦点转发） | `Covered` |
| 正看着定时任务运行历史时，新的开始、失败、超时、`missed` 仍发应用内 toast | `app_shell::state.data.scheduled-task-events.test`（`still announces a failure while the user is looking at that task's history`）、`app_shell::state.notifications.reminder-presenter.test`（`stays silent while looking at a chat or workflow target, but not for scheduled tasks`）；开始、`missed` 没有各自的测试 | `Partial` |
| 同一 `key` 在最近 1,000 个之内只提醒一次；同一目标替换（系统通知经 `Tag`/`Group`，应用内经目标） | `app_shell::state.notifications.reminder-presenter.test`（`reminds once per key`、`remembers the newest 1000 keys, so only an older key can remind again`、`replaces a target's pending entry with its newest one`）、`ora_desktop::desktop_toast::tests::a_target_maps_to_one_short_tag`、`app_shell::state.data.scheduled-task-startup-surface.test`（`leaves the newest fact of a task as its reminder`） | `Covered` |
| 正看着运行时不为它的结束提醒，补发时跳过；只按 `run_id` 判断 | `app_shell::state.notifications.attention-reminders.test`（`stays silent about a run's end in any view of that run, unless a pane covers it`）、`app_shell::state.notifications.reminder-presenter.test`（`skips pending entries the user is already looking at when focus returns`） | `Covered` |
| 同一运行两次结束按运行替换，`Tag` 不含 `failed`；与该运行的节点等待参与通知和待补入口并存、不撤回 | `app_shell::state.notifications.attention-reminders.test`（`replaces an earlier end of the same run and leaves its node reminder in place`）、`ora_desktop::desktop_toast::tests::a_target_maps_to_one_short_tag` | `Covered` |
| 安装包上同一目标连续两次事实只在通知中心留一条 | ora-space/desktop#938 的安装包实测记录（同一会话两条通知只留较新的一条） | `Covered` |

## A Clicked Toast Must Navigate Without A Redundant In-App Toast

- 风险：宿主先聚焦后发导航事件，前端先处理焦点事件，为被点击的目标补出一条多余的应用内 toast 再跳转；导航失败后入口被删，
  用户无法重试；工作流编辑器草稿保存失败、离开守卫拒绝导航时，触发导航的 toast 已经关闭，提醒就此丢失；回调无限累积占用资源。
- 前置状态：主窗口失焦或最小化，已有若干系统通知及对应待补入口，其中一条是被点击的目标；被点击的目标可能已被删除；工作流编辑器
  可能打开且草稿保存会失败；同时保留回调的 toast 达到 32 条。
- 触发：用户点击仍在屏幕上的 toast（`Activated`）或应用内 toast 的"查看"，或关闭系统通知（`Dismissed`），或第 33 条 toast 显示。
- 必须成立：宿主先发带 `key` 和目标的导航事件，前端把对应待补入口标记为"正在导航"，之后宿主才取消最小化并请求焦点；随后的焦点
  事件只补出其他入口；前端先经设置页自己的关闭流程，再经 `leaveWorkflowEditor()`，
  每次等待后重新检查，然后打开目标会话，或选中目标运行并聚焦目标节点；运行成功的提醒打开运行结果，运行失败的提醒
  打开 `failed` 指向的节点执行及其 Loop 或 Iteration 轮次，`node_run_id` 已被软删除时按 `node_id` 打开节点的当前状态，定义快照里没有该节点
  或无法归因时打开运行结果，这些退回都算导航成功；导航成功移除入口；导航
  失败（目标已删除、查询失败、用户保留设置页、离开守卫拒绝、等待期间又点了另一条通知）时取消标记、保留入口并以应用内 toast 重新呈现；离开守卫拒绝时编辑器和草稿留在原处；toast 被点击、
  关闭、替换或发送失败时释放回调；超过 32 条时新 toast 照常显示但不注册回调。
- 禁止结果：点击后先出现被点击目标的应用内 toast；导航失败时入口消失或不再呈现；离开守卫拒绝或用户保留设置页后仍切换视图；保留回调的 toast
  超过 32 条；超过上限时不显示通知。
- 决策依据：根决策 D4、D5，不变量 7、8；运行结束提醒 D3，不变量 5。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 宿主在请求焦点前发出导航事件（事件顺序） | `ora_desktop::desktop_toast::activation::tests::a_click_sends_the_navigation_before_focusing_the_window` | `Covered` |
| 点击后不为被点击目标补出应用内 toast，其他待补入口照常补出 | `app_shell::state.notifications.reminder-presenter.test`（`opens a clicked system notification's target without a second toast on refocus`）、`app_shell::app-shell-notifications.test`（`shows a fact as a navigable notification and opens its target when it is clicked`） | `Covered` |
| 导航到会话、导航到运行并聚焦节点（循环体内为所指轮次）；目标已删除或查询失败时入口保留并重新呈现 | `app_shell::state.notifications.attention-reminders.test`（`opens the session in its task and the run in its project, closing covering panes`、`opens a node only through the editor's leave flow, reading the run fresh`、`ties a loop member's reminder to the round it waits in, read fresh`、`does not navigate when the editor refuses to be left or the target is gone`）、`app_shell::state.notifications.reminder-presenter.test`（`shows the toast again when a clicked notification cannot open its target`） | `Covered` |
| 运行结束的点击落点：成功到结果；失败到出错执行及其 Loop / Iteration 轮次；旧执行被软删除时按节点、节点不存在或无法归因时到结果，均算导航成功 | `app_shell::state.notifications.attention-reminders.test`（`opens the result, or the execution that ended the run in the round it ran in`）、`app_shell::features.workflow-run.workflow-run-workspace.test`（`opens an iteration member in the round a reminder names, then the result over that pin`，含已打开的舞台选过旧轮次时回到最新轮）、`app_shell::features.workflow-run.run-theater-loop.test`（`returns a loop to its default round when a reminder names none, once per request`）、`workflow_runtime::run-projection.test`（`names the node and container round of an execution, and nothing once it was replaced`） | `Covered` |
| 工作流编辑器拒绝离开或运行已被删除时不导航，运行结束的入口保留 | `app_shell::state.notifications.attention-reminders.test`（`keeps a run-end reminder when the editor refuses to be left or the run is deleted`） | `Covered` |
| 安装包上运行成功与运行失败各点击一次，分别直达结果和出错节点 | ora-space/desktop#959 的安装包实测记录：Ora 最小化时手动点击系统通知，成功的直达运行结果，失败的直达出错节点 | `Covered` |
| 离开守卫拒绝时（系统通知点击和应用内 toast "查看"两种来源）不切换视图，入口取消标记、保留并重新呈现 | `app_shell::state.notifications.attention-reminders.test`（`does not navigate when the editor refuses to be left or the target is gone`）、`app_shell::state.notifications.reminder-presenter.test`（`keeps the toast when its navigation fails or throws, and closes it once it succeeds`、`shows the toast again when a clicked notification cannot open its target`） | `Covered` |
| 设置页开着时先经它的提示关闭；用户保留设置页、等待设置页答复期间目标被删，或等待期间又点了另一条通知、重新打开设置页时不导航 | `app_shell::state.stores.leave-for-target.test`、`app_shell::state.notifications.attention-reminders.test`（`closes Settings through its own prompt first, and does not navigate when the user keeps it`）、`app_shell::features.settings.settings-dialog.test`（提示的每种答复） | `Covered` |
| 回调在点击、关闭、替换、发送失败时释放；第 33 条不注册回调但照常显示 | `ora_desktop::desktop_toast::registry::tests::exactly_32_toasts_hold_callbacks_at_the_same_time`、`…::a_tag_beyond_the_bound_gets_no_slot_until_one_is_released`、`…::a_confirmed_replacement_lets_go_of_the_toast_it_replaced`、`…::a_replacement_that_is_never_shown_hands_the_slot_back`（登记簿）；WinRT 回调接到登记簿没有自动测试，无回调 toast 照常显示见 ora-space/desktop#938 的安装包实测记录 | `Partial` |
| 安装包上点击屏幕上的 toast 带回最小化或被遮挡的主窗口并直达目标 | ora-space/desktop#938 的安装包实测记录（聊天两种窗口状态；节点一种） | `Covered` |

## Pending Entries Must Survive Lost Activation Within The Queue Bound

- 风险：通知中心里的点击或无回调 toast 的点击带不回 Ora，用户回到窗口后也找不到入口；队列无上限地增长；ADR 承诺了 Windows
  实际做不到的"点击即回到前台"。
- 前置状态：主窗口失焦期间收到多条不同目标的事实，部分目标重复，总数超过 20 条；部分 toast 已收进通知中心，部分超过回调上限。
- 触发：用户在通知中心点击、点击无回调 toast，或直接切回 Ora 主窗口。
- 必须成立：主窗口重新获得焦点时，仍在队列中的入口以可导航的应用内 toast 出现，已点击打开、正在导航或正看着该聊天或工作流目标的
  除外（运行结束的入口在正看着该运行时跳过）；运行结束的入口按 `run_id` 替换，不替换该运行节点等待参与的入口；同一目标的新入口替换旧入口；超过 20 条时淘汰最旧的一条；"通知中心点击"和"点击无回调 toast"都不导航，
  以安装包实测为准，支持的路径写在根决策 D5。
- 禁止结果：队列超过 20 条；被替换或淘汰的入口仍被补出；没有安装包实测记录就声称通知中心点击能直达或能带回窗口。
- 决策依据：根决策 D4、D5，不变量 6；运行结束提醒 D3、D4，不变量 4、6。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 重获焦点时补出队列中的入口，并跳过已打开、正在导航、正看着的聊天或工作流目标 | `app_shell::state.notifications.reminder-presenter.test`（`sends a system notification while unfocused and shows the entry when focus returns`、`skips pending entries the user is already looking at when focus returns`、`opens a clicked system notification's target without a second toast on refocus`） | `Covered` |
| 同目标替换、超过 20 条淘汰最旧；运行结束入口按运行替换且与该运行的节点入口并存 | `app_shell::state.notifications.reminder-presenter.test`（`replaces a target's pending entry with its newest one`、`keeps at most 20 pending entries, evicting the oldest`）、`app_shell::state.notifications.attention-reminders.test`（`replaces an earlier end of the same run and leaves its node reminder in place`） | `Covered` |
| 提醒过超过 32 个别的目标后，点最早的、仍有回调的 toast 仍打开目标，以最近 1,000 个目标为限 | `app_shell::state.notifications.reminder-presenter.test`（`opens the first target when more than 32 others were notified before its click`、`forgets the oldest click targets beyond 1,000`） | `Covered` |
| 安装包上通知中心点击与无回调 toast 点击的实测记录 | ora-space/desktop#938 的安装包实测记录：两者都不导航，用户回到 Ora 后由应用内入口打开目标；通知中心点击也不带回窗口 | `Covered` |
