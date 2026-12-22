# Agent 插件变更的连接代次退休

决策依据：[共享 Agent Runtime 根决策](../../../../decisions/node/agent-runtime/0-shared-agent-runtime-crate-hosted-by-node.md)、
[Pack 卸载所有权](../../../../decisions/desktop/plugin/extension-pack/20260916-pack-uninstall-ownership.md)。

## Plugin Replacement Must Retire The Original Supervisor Before Reconciliation

### 风险

卸载、更新或快速重装时，持有旧连接的会话仍可能存活。旧代次如果恢复启动，或在新版本生效后按同一插件 ID 清理进程，
会导致两个监管者消费同一个 ACP 流，并把新 Agent 误停。

### 前置状态

- 同一 canonical Agent 插件 ID 已有监管者，至少一个会话保留其连接。
- 另一个 Agent 独立连接可用。
- 原监管者的退出可被暂缓，文件包与插件目录可以发生变更。

### 触发

运行中的普通插件卸载、更新、Pack 成员移除与随后重装。原监管者尚未退出时并发触发扫描对账，或取消包变更请求。

### 必须成立

- 原监管者进入退休后，包变更等待该监管者的清理结束；新代次不与仍能按插件身份清理进程的旧代次共存。
- 对账保留正在退出的原监管者，旧会话保留的连接不能因此继续启用新的监管者。
- 请求失败或取消后可重试；迟到退休完成时对账恢复可用连接，不影响无关 Agent。
- 重装后已有 Ora 会话可以走既有重绑契约。工作流取消及归档删除可以正常完成。

### 禁止结果

- 仅释放挂起标记便立即允许两个代次接入同一插件。
- 旧代次清理误停新进程，或出现重复 ACP 响应消费和崩溃循环。
- 原监管者退出结束后仍永久无法对账。

### 验证义务与证据

| 验证义务 | 代表性直接证据 | 状态 |
| --- | --- | --- |
| 退休未完成时并发对账不置换原监管者；释放挂起后仍等待其实际结束，随后自动恢复对账 | [reconciliation_waits_for_retired_owner_even_after_suspension_is_released](https://github.com/ora-space/desktop/blob/ffb66bca0fe5a724377b9ff4769ae378228d1507/crates/agent-runtime/src/connection/admission_tests.rs#L17) | Covered |
| 保持旧 Ora 会话身份，重装后既有会话可按新的监管者恢复，无需应用重启 | [existing_session_recovers_after_plugin_reinstall_with_load](https://github.com/ora-space/desktop/blob/ffb66bca0fe5a724377b9ff4769ae378228d1507/crates/agent-runtime/src/plugin_replacement_tests.rs#L444)、[existing_session_recovers_after_plugin_reinstall_without_load](https://github.com/ora-space/desktop/blob/ffb66bca0fe5a724377b9ff4769ae378228d1507/crates/agent-runtime/src/plugin_replacement_tests.rs#L450) | Covered |
| 实际 Agent 运行、停止、启动、卸载、快速重装并重跑工作流；无关 Agent 保持可用，最终可取消及归档删除 | [active_agent_stop_and_uninstall_can_recover_without_orphaning_the_workflow](https://github.com/ora-space/desktop/blob/18c0d14d5c0df4d0a91088609094188ab960834f/e2e/tests/desktop/core/session/tests/workflow_asset_lifecycle.rs#L376) | Covered |
| 原监管者退休期间，保留已附着会话也拒绝新 prompt 与配置变更 | [attached_actor_refuses_new_prompt_during_supervisor_retirement](https://github.com/ora-space/desktop/blob/956e9b55870b183d49691b7fafb2df304ee64a49/crates/agent-runtime/src/prompt_policy_tests.rs#L386) 直接断言两种入口拒绝且旧 provider 无新帧 | Covered |
| 无市场版本时更新预检保留活跃工作流和 Agent；本地导入同 ID 更高版本后，工作流重启的 prompt 只到达新版 | [active_local_agent_upgrade_uses_only_the_new_package_generation](https://github.com/ora-space/desktop/blob/956e9b55870b183d49691b7fafb2df304ee64a49/e2e/tests/desktop/core/session/tests/local_agent_version.rs#L134) | Covered |
| 活跃 Agent 的本地升级在完成包替换前等待旧 supervisor 退休 | 上述用例验证新版已安装并接收重启后的 prompt；若旧 run 仍在运行，测试会主动取消，未直接断言旧 supervisor 在替换前退出 | Partial |
| MCP 刷新切换监管者时，即使新旧监管者的数字进程代次相同，也不得通过旧 channel 发出 prompt 或 `session/load` | [attached_actor_refuses_channel_from_replaced_supervisor](https://github.com/ora-space/desktop/blob/956e9b55870b183d49691b7fafb2df304ee64a49/crates/agent-runtime/src/prompt_policy_tests.rs#L420)、[mcp_refresh_refuses_load_on_channel_from_replaced_supervisor](https://github.com/ora-space/desktop/blob/956e9b55870b183d49691b7fafb2df304ee64a49/crates/agent-runtime/src/prompt_policy_tests.rs#L426) 触发实际 MCP 刷新置换 owner，覆盖支持与不支持 load 的 provider，断言旧 provider 无帧 | Covered |
| 本地同 ID 升级时调用方在退休期间取消，竞争卸载仍被拒绝；放行后台任务后新版接管，旧包及无关包均无额外 Agent 进程启动 | [abandoned_local_agent_upgrade_keeps_admission_until_replacement](https://github.com/ora-space/desktop/blob/956e9b55870b183d49691b7fafb2df304ee64a49/e2e/tests/desktop/core/session/tests/local_agent_version.rs#L139) 通过实际 `agent/stop` 闸门取消调用，断言 `plugin_operation_busy`，并逐包记录进程启动与 prompt 归属 | Covered |
| 本地同 ID 升级调用方在包提交后、收尾前取消，仍持有变更准入至最终收尾 | 上述用例在退休阶段取消调用并观察后台升级完成，包提交后的单独交错点缺直接断言 | Partial |
