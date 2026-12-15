# 桌面通知核心测试用例

本目录是 Desktop 桌面通知的 reviewer 风险导航图，与
[决策目录](../../../decisions/desktop/notification) 镜像。系统承诺来自
[桌面通知根决策](../../../decisions/desktop/notification/0-attention-facts-and-click-to-navigate-toasts.md)和在其上新增运行结束事实的
[工作流运行结束提醒](../../../decisions/desktop/notification/20261214-workflow-run-end-attention.md)。

## 阅读与维护规则

- 用例按"事实是否发布""提醒以什么形态出现""点击后能否回到目标""通知里能写什么"组织，不按 crate 或页面组织。
- 两份决策均为 `approved`，所有验证义务当前都是 `Missing`；实现 PR 合入后由落地运行改为 `Partial` 或 `Covered`。实现 PR 补上直接测试后再改为 `Partial` 或 `Covered`。
- 点击导航和通知中心路径只能在 NSIS 安装包上验证；开发构建没有注册的应用身份，其行为不能作为证据。
- 定时任务"提醒哪些事实"的义务仍在[定时任务通知用例](../core/scheduled-task/history-notifications-and-residency.md#notifications-must-reflect-persisted-run-facts)；
  本目录只登记它与聊天、工作流共用的形态与导航规则。

| 文件 | 覆盖的风险面 |
| --- | --- |
| [attention-facts.md](attention-facts.md) | 哪些回合和节点停靠发布事实、会话归属排除、先落盘后发布、事件只带身份；运行结束只在本次转换结束运行时发布、启动清扫排除、出错节点执行归因 |
| [presentation-and-navigation.md](presentation-and-navigation.md) | 焦点三态、去重与替换、有界待补队列、点击先标记再聚焦、回调上限、通知中心路径；正看着运行、按运行替换与节点通知并存、运行结束的点击落点 |
| [content-and-preferences.md](content-and-preferences.md) | 通知内容不暴露模型输出（含运行失败消息）、四个开关只影响聊天与工作流 |
