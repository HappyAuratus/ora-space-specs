# 按市场源默认安装插件

以下用例依据[默认安装决策](../../../../decisions/desktop/plugin/registry/20261230-source-default-installs.md)。每行分别列出需要直接验证的行为和已有证据。下表未注明文件的测试均位于 Desktop 的[默认安装集成测试](https://github.com/ora-space/desktop/blob/e92c89cf8187908f3fea5d15d5ea14b495b40470/crates/backend/src/plugin/operations/install_tests/default_installs.rs)，名称统一省略 `default_installs_` 前缀。

通用区离线测试 `offline_git_refresh_to_worker_and_linked_profile_restart` 使用临时 Git 市场、SQLite、测试授权和同标识的空操作 Agent 包。实际执行 Git 同步、索引重建和后台安装。未连接真实黄区，未验证黄区升级、发行授权与真实仓库的匹配或真实 CodeAgent 包的安装和启动。

## Only fresh authorized listings can install an agent

风险是错误来源的代码自动运行。为两个源发布同标识条目，其中一个源获得本地授权，另一个源只在远端声明。对两者同步并模拟授权源失败。

| 验证义务 | 证据状态 | 证据 |
| --- | --- | --- |
| D1 仅授权仓库、分支和干净检出命中，路径大小写不同不可替代 | Covered | [地址规范化](https://github.com/ora-space/desktop/blob/e92c89cf8187908f3fea5d15d5ea14b495b40470/crates/backend/src/plugin/defaults.rs) `preserve_paths_and_reject_ambiguous_repositories`、`reject_failed_cache_untrusted_source_and_wrong_branch`、`reject_changed_origin_or_modified_checkout` 和 `reject_indirection_inside_registry` |
| D1 只选授权标识的普通 Agent | Covered | `once_then_respects_uninstall_across_reopen` 调用的 `publish` 在授权列表含 `example.skill` 时只选出一个 Agent。离线测试中另有未授权的 `example.agent`，断言唯一候选是 `official/ora-space.codeagent` |
| D2 仅采用成功源最新适用包，局部失败时旧缓存不能触发安装 | Partial | `multiple_sources_and_identifiers_isolate_partial_failure` 与 `reject_failed_cache_untrusted_source_and_wrong_branch` 排除失败源缓存。离线测试在 1.0.0 未授权时无候选，授权后选中 2.0.0。测试包未声明目标平台，缺少索引包与当前平台不兼容时跳过且不回退到历史版本的直接验证 |
| D2 本地同标识、已安装任意版本或异常目录都不得被覆盖或隔离 | Partial | `skip_local_import_before_and_after_explicit_uninstall`、`leave_unrecognized_trees_intact_and_skip_revoked_sources` 验证本地包与未知目录保护。缺跨版本存量和提交中断后空目录的恢复验证 |

## Explicit uninstall survives source and profile changes within one data directory

旧版无记录用户与已主动卸载用户都可能缺包。升级、卸载、重启、删源再加并发布新版本，确保系统不把主动卸载当作待修复的缺失。

| 验证义务 | 证据状态 | 证据 |
| --- | --- | --- |
| D3 已有配置下缺包且无卸载记录时直接补装一次，成功后再同步不重复安装 | Covered | 离线测试先在无授权时同步，再用同一数据目录加授权重开，安装 2.0.0 后重复同步跳过。未用旧版创建的数据目录执行升级 |
| D3 保留数据、删除数据、包已缺失和集合包确认移除均按成功结果记忆，保留成员和回滚不写 | Partial | `once_then_respects_uninstall_across_reopen` 覆盖两种数据处置。离线测试主动卸载并删除数据后重开，选中 3.0.0 仍不安装。`remember_explicit_uninstall_even_when_package_is_missing` 覆盖缺包。缺集合包逐项结算、保留和回滚验证，中断可能提前记录尚未处理的缺失成员 |
| D3 移除前后分别中断，可恢复意愿。手动重装允许，不清除否决。本地同标识否决生效，其他目录独立 | Partial | `recover_pending_intent_on_either_side_of_removal` 构造移除前后两种磁盘状态，`skip_local_import_before_and_after_explicit_uninstall` 验证本地否决。`once_then_respects_uninstall_across_reopen` 验证有否决时仍可手动重装。缺重装后保留否决与跨数据目录隔离验证 |

## Background installation yields to changes during download

风险是旧下载覆盖手动操作或重复下载坏包。在传输中切换来源、执行手动安装或卸载，再分别返回损坏归档和网络错误。

| 验证义务 | 证据状态 | 证据 |
| --- | --- | --- |
| D4 下载期间不占标识，手动操作可正常执行 | Missing | 缺少在 `install_default` 下载进行中对同一标识执行手动操作并验证其成功的测试 |
| D4 进入提交后复核，竞争失败和撤销不得发布暂存结果 | Covered | `discard_staging_when_user_wins_during_transfer` 先直接完成暂存，再在调用 `commit_default` 前编辑分支、删源、卸载、安装或占用标识，断言后台提交让步 |
| D4 传输摘要不匹配及其他临时故障可在下轮成功同步时重试。摘要匹配后确认的包内容错误按完整 ID、版本和发布摘要抑制，发布内容变化后恢复，其他项继续 | Partial | `suppress_verified_invalid_packages_until_digest_changes`、`worker_notifies_once_and_retries_checksum_mismatch` 和[错误分类测试](https://github.com/ora-space/desktop/blob/e92c89cf8187908f3fea5d15d5ea14b495b40470/crates/backend/src/plugin/operations/default_installs.rs) `retry_extraction_io_and_unsupported_resolvers` 覆盖坏包抑制、摘要变化与部分重试。含符号链接、已加密或超出解压大小、条目数或压缩比限制的包可能重复下载，文件占用可能被持久拒绝。缺失败后其他项继续安装的直接验证 |
| D2、D4 成功刷新 Agent 列表且只提示一次，失败无重复弹窗或敏感诊断 | Partial | `worker_notifies_once_and_retries_checksum_mismatch` 和[界面测试](https://github.com/ora-space/desktop/blob/e92c89cf8187908f3fea5d15d5ea14b495b40470/packages/app-shell/src/features/settings/marketplace-auto-sync-bridge.test.tsx) `refreshes installed agents once without ending a concurrent sync` 分层验证成功通知与列表刷新。缺失败时无重复弹窗和诊断脱敏的直接验证 |
