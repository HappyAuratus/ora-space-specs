# 通知内容与偏好开关

决策依据：[桌面通知根决策](../../../decisions/desktop/notification/0-attention-facts-and-click-to-navigate-toasts.md) D5、D7；
运行结束事实见[工作流运行结束提醒](../../../decisions/desktop/notification/20261214-workflow-run-end-attention.md) D3、D5。
根决策已落地，证据指向 ora-space/desktop `main` 提交 `92c3b32d`（ora-space/desktop#956 的合并提交）；运行结束相关的证据指向 `98ca0b54`（ora-space/desktop#959 的合并提交）。

## Notification Content Must Not Expose Model Output

- 风险：系统通知会出现在锁屏、共享屏幕和通知中心；把 Agent 生成的会话标题、回复片段、工具参数、命令文本或失败消息写进通知，
  会把对话内容带出 Ora。
- 前置状态：会话标题由 Agent 生成且含对话内容；回合以带 `TurnFailure.message` 的失败结束；工作流运行以带 `run.error` 和节点失败
  消息的失败结束，或成功并产生运行结果；工作流运行、节点标题和定时任务名称
  由用户编写；定时任务运行以某个 `failureReason` 失败或以某个原因 `missed`；部分名称解析不到。
- 触发：为聊天回合、节点停靠、运行结束和定时任务事实生成系统通知和应用内 toast 的文案。
- 必须成立：聊天通知标题是项目名称，正文只写事件类型；节点通知标题是工作流运行名称，正文写用户编写的节点标题和事件类型；
  运行结束通知标题是工作流运行名称，成功正文为固定文案，失败正文为出错节点标题加固定文案，无法归因时为固定文案；
  定时任务通知标题是事件类型固定文案，开始通知正文为包含任务名称的固定文案，失败和 `missed` 的正文为任务名称加原因类别固定文案；名称解析不到时用通用文案并照常提醒。
- 禁止结果：通知里出现会话标题、回复内容、工具参数、命令文本、失败消息、`run.error` 或运行结果内容；因名称缺失而不提醒。
- 决策依据：根决策 D5，不变量 3；运行结束提醒 D3，不变量 3。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 每种类别的标题与正文只来自项目名、工作流运行名、节点标题、定时任务名称和固定文案（含原因类别，整对象比较） | `app_shell::state.notifications.attention-reminders.test`（`titles a chat reminder by its project, never by the session title`、`names the run and the node, falling back when the node has no title`、`says how a run ended by names only, never with its error or output`）、`app_shell::state.data.scheduled-task-events.test`（开始、失败、`missed` 的文案） | `Partial` |
| 会话标题和失败消息不出现在任何通知文案里 | `app_shell::state.notifications.attention-reminders.test`（`titles a chat reminder by its project, never by the session title`）、`ora_contracts::app_event::tests::serializes_attention_facts_with_identity_only`（事件不带失败消息） | `Covered` |
| 运行结束三种正文（成功、可归因失败、无法归因失败）不含 `run.error`、节点失败消息或运行结果内容（整对象比较） | `app_shell::state.notifications.attention-reminders.test`（`says how a run ended by names only, never with its error or output`）；覆盖运行错误和输出，尚无带节点失败消息的执行样本 | `Partial` |
| 名称解析不到时用通用文案并照常提醒 | `app_shell::state.notifications.attention-reminders.test`（`still reminds with generic text when names cannot be read`） | `Covered` |

## Preferences Must Silence Only Chat And Workflow Reminders

- 风险：开关在后端过滤，事实对其他订阅者消失；开关被理解为"关闭所有桌面通知"，用户关掉后仍收到定时任务通知，以为设置失效；
  或开关真的关掉了定时任务通知，违背定时任务失败、超时、`missed` 必须通知的承诺。
- 前置状态：首次启动无偏好记录；用户分别关闭"聊天与工作流提醒"、"聊天回合结束"、"工作流等待参与"或"工作流运行结束"。
- 触发：读取设置页、重启 Desktop，以及在各开关组合下收到聊天、工作流和定时任务事实。
- 必须成立：偏好存在 `user_config`，默认全部开启，重启后保持；关闭对应开关后该类别不再提醒，后端仍照常发布事实；任何开关都不影响
  定时任务通知；设置页的分组说明写明定时任务提醒不受这些开关影响。
- 禁止结果：后端因开关不发布事实；前端另存一份偏好；开关关闭定时任务通知；设置页把开关称为"桌面通知"或缺少定时任务说明。
- 决策依据：根决策 D7，不变量 10；运行结束提醒 D5，不变量 7。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 四项偏好（总开关和三个分类）默认开启，经 `user_config` 往返并在重启后保持 | `ora_backend::settings::tests::notification_preferences_default_on_and_persist`（四项，含旧版本存下的值缺少"工作流运行结束"时按开启读取）、`app_shell::features.settings.notification-settings.test`（`saves the run-end category on its own`）；后端重开数据库只验证了关闭聊天分类，关闭运行结束分类后重开仍保持关闭尚无直接测试 | `Partial` |
| 各开关组合下只抑制对应类别的提醒（含"工作流运行结束"只抑制运行结束、总开关抑制三类），事实照常发布 | `app_shell::state.notifications.attention-reminders.test`（`follows the master switch and each category, and reminds when they cannot be read`；总开关和三个分类各关闭一次）；关闭开关后后端仍照常发布事实尚无直接测试 | `Partial` |
| 所有开关关闭时定时任务通知照常；设置页显示不覆盖定时任务的说明 | `app_shell::features.settings.notification-settings.test`（`starts all on and states that scheduled task notifications are not affected`）；定时任务通知的代码路径不读取这些偏好，没有测试在关闭开关后直接断言 | `Partial` |
