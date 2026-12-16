# 本地诊断导出

决策依据：[诊断导出 ADR](../../../decisions/desktop/diagnostics/0-local-diagnostic-export.md)、[诊断导出反馈 ADR](../../../decisions/desktop/diagnostics/20261215-diagnostic-export-feedback.md)。
本文记录长期验证义务及代表性直接测试。`Missing` 表示尚无对应直接证据，不能以相邻测试替代。
本文中的证据链接固定到 desktop 的具体提交：首版诊断导出本体固定在 `35568c32`，Ora 日志泄露的修复固定在已合并的 `69ea6f9f`，将「导出全部日志」迁回「开发者选项」页最上方并同步报错提示跳转目标的 D1/D6 修订固定在 `03886481`，诊断导出反馈与宿主日志改进固定在 `3f02fdc8`（`ora-space/desktop#947` 合并至 `main` 的提交）。
本文不登记所有测试，只列直接证明验证义务的代表性测试，缺口如实标出。

## Export Must Package Only Allowlisted Regular Files

- **风险：** 目录里碰巧存在的文件、符号链接或 junction 把白名单外的内容带进包；枚举之后路径被替换，打开时读到了别的文件；导出方自己拼路径，读到数据目录下的任意文件。
- **前置状态：** `logs/` 里有合法的 `ora.log.<日期>`，也有锁、临时文件和其他名字；插件日志目录里有 `plugin.log`、`plugin.recovered-*.log` 和 writer lock；存在已安装与已卸载（保留数据）的插件；某个符合命名的日志文件是符号链接，或其上级目录是 junction；枚举之后该路径被换成链接。
- **触发：** 用户导出日志包或会话诊断包。
- **必须成立：** 包内只有 manifest、命名完全符合 D2 的 Ora 日志、已安装插件由插件服务给出的 `plugin.log` 和 `plugin.recovered-*.log`，以及诊断包里当前会话的那一个 JSONL；打开时校验实际读取的对象，拒绝链接和 reparse point，被拒绝的来源记入 `skipped`。
- **禁止结果：** 白名单外的文件入包；跟随链接读到数据根以外的内容；已卸载插件的日志入包；writer lock 入包；前端传入路径影响导出范围。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
|---|---|---|
| 目录里的无关文件、lock 和已卸载插件的日志不入包，包内路径与 D2 一致 | Partial | [the_logs_package_holds_only_allowlisted_files_and_lists_what_was_skipped](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L99) 在含 `other.txt`、`plugin.lock`、`notes.txt` 和日期非法的 `ora.log.tomorrow` 的目录上断言包内文件集恰好是 D2 的白名单，并逐字比对 manifest（含 `files` 字节数和 `skipped`）。缺口：已卸载插件的日志目录不在夹具里，"只遍历已安装插件"由代码结构保证，没有直接断言。 |
| 符号链接、junction 和其他 reparse point 被拒绝并记入 `skipped`，枚举后被替换的路径也一样 | Partial | [links_are_refused_at_the_file_and_on_the_way](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L291) 断言文件级和路径中间的符号链接都被拒绝且包里没有内容；[a_linked_source_directory_is_refused_but_a_linked_base_is_not](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L337) 断言可信根本身是链接时放行、其下的链接目录被拒；[a_directory_chain_is_checked_before_listing](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L416) 与 [a_linked_log_directory_is_never_packaged](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L264) 断言被换成链接的日志目录不被枚举，外部文件名不进 manifest，并以 `ora` 和 `plugins/ora/claude/plugin.log` 记入 `skipped`（变异验证：去掉枚举前的目录链检查，该测试变红）；[a_linked_plugin_log_is_skipped_and_its_target_is_never_packaged](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L237)、[a_linked_data_directory_is_still_exported](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L307) 和 [a_linked_plugin_home_still_exports_plugin_logs](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L326) 覆盖链接的插件日志、被重定位的数据目录和插件根；[a_fifo_source_is_skipped_instead_of_blocking](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L378) 断言 FIFO 被跳过而不阻塞。缺口：链接用例只在 Unix 上运行，Windows 的 junction 和 reparse point 没有自动化证据；"枚举之后、打开之前被替换"的竞态没有模拟，属于 ADR 风险一节记录的残留窗口。 |
| 会话 JSONL 只由后端按会话 id 定位，前端不能传路径 | Covered | [exports a session diagnostic package naming only the session to the host](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/web/tauri-platform-adapter.test.ts#L352) 断言前端只把会话 id 和保存路径交给宿主；[export_context_resolves_a_chat_and_refuses_bad_or_unknown_ids](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/backend/src/session/tests.rs#L182) 断言后端按会话 id 解析历史路径，非法或不存在的 id 返回 `InvalidRequest`；[the_session_package_adds_whole_history_lines_and_session_facts](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L158) 断言包内会话文件的路径由会话 id 决定。 |

- **决策依据：** D2、D6，不变量 2。

## A Failed Export Must Leave the Target Unchanged

- **风险：** 导出中途失败后目标路径上留下半个 zip；覆盖已有文件后又失败，用户丢了旧文件；保存路径解析到 Ora 管理的数据目录，把会话历史替换成 zip；并发的第二次导出互相踩临时文件。
- **前置状态：** 目标路径已有同名文件，或指向会话 JSONL 所在目录（含经目录别名到达的路径）；磁盘写满、权限不足或读源文件出错；导出进行中又收到第二个请求；用户取消了保存对话框。
- **触发：** 导出的任一步骤失败，或收到非法的目标与并发请求。
- **必须成立：** 取消对话框时不发起导出、不报错、不产生文件；写入先落在目标目录里不重名的临时文件，全部写完并 flush 后才原子改名；任一步失败都删除临时文件并报告错误，旧目标保持原样；目标落在内部数据目录（含别名）时整个导出失败；第二个并发请求被直接拒绝而不排队。
- **禁止结果：** 目标路径上出现半成品；失败后旧文件被改动或删除；Ora 管理的数据被 zip 覆盖；失败路径残留临时文件（进程被杀死的情况除外，但目标仍无半成品）。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
|---|---|---|
| 写入失败、磁盘写满、源文件读错后目标保持原状且不残留临时文件 | Partial | [an_unfinished_export_never_touches_the_destination](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L90) 断言未完成的导出被丢弃后旧目标不变、目录里没有临时文件；[a_failed_export_leaves_the_existing_destination_alone](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L395) 在第一个条目写完之后让导出失败（重复条目），断言返回条目错误、旧目标内容不变且目录项数量不变；[a_source_that_ends_early_poisons_the_writer](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L218) 断言文件短于记下的长度时 `write_entry` 返回 `UnexpectedEof`，写入器无法完成且目标处没有 zip。缺口：磁盘写满和读到一半的 I/O 错误没有注入，该测试和 [a_failed_entry_blocks_everything_after_it](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L239) 是手动把写入器置为失败状态后断言其后果，"写入出错自动置为失败"只由上面的重复条目用例经 `AddEntryError::Failed` 间接带过。 |
| 覆盖已有目标：成功时替换，失败时旧文件逐字节不变 | Covered | [an_unfinished_export_never_touches_the_destination](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L90) 在同一个用例里先断言放弃时旧文件不变，再断言完成时被新内容替换；[a_failed_export_leaves_the_existing_destination_alone](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L395) 与 [a_rejected_pre_publish_check_leaves_the_existing_destination_alone](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L419) 分别断言写入失败和发布前复检失败时旧文件不变；[a_failed_pre_publish_check_leaves_the_destination_alone](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L394) 在通用写入层断言同一点。 |
| 目标落在内部数据目录或经目录别名到达该目录时导出失败，不产生文件 | Partial | [destinations_inside_the_data_directory_are_refused](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export.rs#L319) 断言数据目录内的目标、指向会话 JSONL 的路径、经目录别名到达的目标、指向数据目录内文件的链接，以及数据目录内指向外部的链接都被拒绝，保存目录不存在也被拒绝；[the_ora_home_protects_plugins_and_cache_but_not_worktrees](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export.rs#L351) 断言 `~/.ora/plugins`、`plugins/logs`、`~/.ora/cache` 被拒绝，`~/.ora/worktrees` 与 `~/.ora` 根放行；[a_rejected_pre_publish_check_leaves_the_existing_destination_alone](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L419) 断言替换前的复检失败时旧目标保持原状。缺口：Windows 管理共享和 UNC 别名、macOS 大小写行为没有验证（见 ADR 风险）；这些测试直接调用 `validate_destination` 或注入一个失败的复检回调，没有测试覆盖宿主在实际路径上真的做了开始前和替换前两次校验。 |
| 并发请求被拒绝，不排队也不影响正在进行的导出；取消保存对话框不产生任何文件和错误 | Covered | [only_one_export_runs_at_a_time](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export.rs#L306) 断言第二个请求被拒绝、第一个结束后槽位释放；[exports all logs through the shared host capability and confirms](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/packages/app-shell/src/features/settings/diagnostic-logs-settings.test.tsx#L25) 断言导出期间按钮不可用、结束后恢复；[stays quiet when the save dialog is dismissed](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/packages/app-shell/src/features/settings/diagnostic-logs-settings.test.tsx#L78) 与 [does not invoke the host when diagnostic log saving is cancelled](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/web/tauri-platform-adapter.test.ts#L401) 断言取消保存对话框不调用宿主、不提示成功或失败。 |

- **决策依据：** D4，不变量 1、3。

## Exporting Live Files Must Snapshot Length and Never Disturb Writers

- **风险：** 导出读到开始复制之后才追加的内容，包里出现写到一半的 JSON 行；截掉插件恢复文件的残缺尾部，丢了它存在的意义；恢复后追加留下的损坏行被悄悄修复或丢弃；导出改动、截断源文件，或阻塞日志和历史的 writer。
- **前置状态：** 会话正在响应，历史 writer 在追加；插件日志 writer 在写；某个 JSONL 文件的最后一行写到一半；历史文件里有一条带换行的坏行（上次进程在一行中间退出，恢复后下一次追加把残缺内容和新记录连成了一行）。
- **触发：** 导出期间源文件继续增长。
- **必须成立：** 每个文件只读到开始复制时记下的长度；JSONL 再截到该长度内的最后一个换行，并在 manifest 里标出已截断；日志文件不按换行截断；坏行原样保留且不在 manifest 里逐行标记；源文件不被改动，writer 不被阻塞；manifest 记录每个文件写入的字节数。
- **禁止结果：** 包里的文件含快照之后追加的字节；JSONL 以半行结尾；恢复文件被截短；坏行被修复或丢弃；导出让 writer 等待或报错。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
|---|---|---|
| 复制期间追加的内容不入包，写入的字节数等于快照长度（日志）或截断后的长度（JSONL） | Covered | [copy_stops_at_the_recorded_length](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L188) 用比记下的长度更长的文件模拟追加，断言只复制记下的长度，源文件短于记下的长度时如实返回读到的字节数而不补齐；[written_entries_round_trip_and_no_temporary_file_remains](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L38) 与 [the_logs_package_holds_only_allowlisted_files_and_lists_what_was_skipped](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L99) 断言写入的字节数等于包内实际内容。没有与真实 writer 并发追加的测试。 |
| JSONL 截到最后一个换行并标出已截断；其中原本完好的行都能解析，原本损坏的行原样保留；插件恢复文件不截断 | Covered | [whole_line_entries_end_at_the_last_newline_and_keep_broken_lines](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L113) 断言整行模式去掉半行尾、保留带换行的坏行、不把无换行的文件变成半行；[the_last_newline_is_found_across_buffer_boundaries](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L203) 覆盖换行跨缓冲区边界；[the_session_package_adds_whole_history_lines_and_session_facts](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L158) 在会话包里断言坏行原样保留、尾行被截掉且 manifest 标出 `truncated`；插件日志以 `AsIs` 写入，[the_logs_package_holds_only_allowlisted_files_and_lists_what_was_skipped](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L99) 里的未换行恢复文件原样入包。 |
| 会话正在响应时导出，源文件内容不变，writer 的追加不被阻塞 | Partial | [copy_stops_at_the_recorded_length](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L188) 证明复制期间源文件追加不影响包内容；导出只以只读方式打开源文件，不改动、不加锁。缺口：没有与真实历史 writer 并发的测试，"writer 不被阻塞"由只读打开保证，尚无直接断言。 |

- **决策依据：** D4，不变量 4、5。

## A Source That Fails Before Its Entry Starts Must Be Skipped but a Started Entry Must Fail the Export

- **风险：** 缺失的文件拖垮整个导出，用户什么也拿不到；或者缺失被悄悄省略，排查方以为包是完整的；条目写了一半遇到读错或提前 EOF 后仅记入 `skipped`，包里留下残缺的条目；无效的会话 id 被掩盖，导出一个不含会话的"诊断包"。
- **前置状态：** 插件还没生成过日志、恢复文件在打包时被删除、文件没有读权限、会话从未发送过 prompt；某个文件在复制中途读错，或在导出期间被缩短到小于记下的长度；会话 id 格式非法或不属于任何会话。
- **触发：** 导出遇到上述任一情况。
- **必须成立：** 条目开始写入之前缺失或读不了的来源记入 `skipped`（含来源和原因），导出继续；条目开始写入之后读错或提前 EOF，整个导出失败、删除临时文件、目标保持原状；会话 id 无效时整个导出失败，不产生文件。
- **禁止结果：** 缺失来源不出现在 `skipped`；条目已开始写入后仍跳过并留下残缺条目；无效的会话 id 产出一个没有会话的诊断包。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
|---|---|---|
| 条目开始前缺失或不可读的来源进入 `skipped` 并写明原因，其余内容照常入包 | Covered | [a_session_without_history_is_skipped_and_the_package_still_publishes](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L197) 断言没有 JSONL 的会话记入 `skipped` 且包照常发布；[a_missing_log_directory_is_skipped](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L218) 断言缺失的日志目录记为 `ora`；[a_plugin_with_only_a_recovered_log_records_the_missing_active_log](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L342) 与 [the_logs_package_holds_only_allowlisted_files_and_lists_what_was_skipped](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L99) 断言活动日志缺失和插件尚未写过日志各自带不同原因；[an_unreadable_plugin_is_skipped_and_the_export_continues](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L368) 断言元数据读不到的插件以 `plugins/<id>` 记入 `skipped`，其余内容照常入包；[unavailable_sources_are_skippable_before_the_entry_starts](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L256) 在通用写入层断言条目开始前的失败不在包里留痕。缺口：没有读权限的文件没有单独用例（权限失败与缺失走同一个 `Unavailable` 分支）。 |
| 复制中途读错或提前 EOF 使整个导出失败，目标不变且无残留临时文件 | Partial | [a_source_that_ends_early_poisons_the_writer](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L218) 断言文件被缩短时 `write_entry` 返回 `UnexpectedEof`、导出无法完成且目标处没有 zip；[a_failed_entry_blocks_everything_after_it](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L239) 断言写入器失败后既不能再加条目也不能完成；[a_failed_export_leaves_the_existing_destination_alone](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L395) 断言条目失败后整包失败、旧目标不变、无残留临时文件。缺口：这两个通用层用例是手动把写入器置为失败状态，读错到整包失败的完整链路没有端到端注入。 |
| 会话 id 非法或不属于任何会话时整个导出失败，不产生文件 | Partial | [export_context_resolves_a_chat_and_refuses_bad_or_unknown_ids](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/backend/src/session/tests.rs#L182) 断言 `../escape`、`a/b`、空串和不存在的会话 id 都返回 `InvalidRequest`。缺口：宿主在这个错误上直接返回、不进入写包，这一步由代码结构保证，没有命令级测试。 |

- **决策依据：** D4，不变量 6、7。

## Session Diagnostics Must Record the Prompt Inactivity Policy the Session Actually Ran Under

- **风险：** 排查方把工作流节点会话的静默都按普通聊天的超时解释，得出错误的结论；确认不了策略时用默认值顶替，掩盖了不确定性。
- **前置状态：** 当前会话分别是：普通聊天；冻结了 `wait` 或 `unbounded` 的工作流节点会话；节点的 `promptInactivity` 缺失或为 `null` 的工作流节点会话；拿不到运行快照而确认不了配置的节点会话。
- **触发：** 用户在会话信息面板导出诊断包。
- **必须成立：** manifest 的 `session.promptInactivity` 依次记为 `timeout`、冻结值、`timeout`、`unknown`；日志包的 manifest 没有 `session` 字段。
- **禁止结果：** 工作流节点会话按版本默认记为 `timeout`（配置明确为 `wait` 或 `unbounded` 时）；确认不了时记成 `timeout` 而不是 `unknown`。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
|---|---|---|
| 四种会话各自得到正确的 `promptInactivity`，确认不了的为 `unknown` | Covered | [an_ordinary_chat_records_timeout](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/backend/src/session/export_context_tests.rs#L38) 断言普通聊天为 `timeout`；[a_frozen_policy_is_recorded_as_it_was_frozen](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/backend/src/session/export_context_tests.rs#L49) 断言冻结的 `wait`、`unbounded`、`timeout` 原样记录；[a_missing_or_null_node_policy_records_timeout](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/backend/src/session/export_context_tests.rs#L68) 断言节点的 `promptInactivity` 缺失或为 `null` 时记为 `timeout`；[an_unreadable_run_snapshot_records_unknown](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/backend/src/session/export_context_tests.rs#L83) 断言损坏的运行快照记为 `unknown`；[the_manifest_names_each_policy_distinctly](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/backend/src/session/export_context_tests.rs#L99) 断言四种取值在 manifest 中互不相同；[the_session_package_adds_whole_history_lines_and_session_facts](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L158) 断言该值写进会话包的 manifest，[the_logs_package_holds_only_allowlisted_files_and_lists_what_was_skipped](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L99) 断言日志包的 manifest 没有 `session` 字段。 |

- **决策依据：** D2，不变量 10。

## Known Ora Log Leaks Must Be Closed Before Export Reaches Users

- **风险：** 导出把用户的代理密码、带 code 或签名的 URL 查询串从日志里交了出去，包括市场下载失败时错误链带出的 URL。
- **前置状态：** `ProxySettings` 带密码；surface 页面的导航、弹窗、下载 URL，以及插件市场下载 URL 带 userinfo、查询串或片段；市场下载失败，错误链里带着（可能经重定向的）签名 URL。
- **触发：** 这些值被格式化进日志，随后用户导出日志包。
- **必须成立：** `ProxySettings` 的 `Debug` 输出不含 `password`；surface 和插件市场的 URL 日志字段只含 scheme、host 和 path，不含 userinfo、查询串和片段；市场下载失败的日志（`DownloadError` 的 `Display` 和展平后的网络错误链）同样不含。
- **禁止结果：** 任一输出或日志字段里出现密码、userinfo、查询串或片段。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
|---|---|---|
| `ProxySettings` 的 `Debug` 隐去 `password` | Covered | [debug_output_never_contains_the_password](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/contracts/src/proxy.rs#L295) 断言带密码的 `ProxySettings` 的 `Debug` 输出不含密码；[debug_output_shows_that_no_password_is_set](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/contracts/src/proxy.rs#L312) 断言没有密码时如实显示未设置。 |
| surface 导航、弹窗、下载和插件市场 URL 的日志字段不含 userinfo、查询串和片段 | Covered | [drops_userinfo_query_and_fragment](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/utils/src/http/log_url.rs#L45)、[keeps_only_the_scheme_of_opaque_urls](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/utils/src/http/log_url.rs#L63)、[redacts_the_origin_wrapped_by_a_blob_url](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/utils/src/http/log_url.rs#L72) 与 [a_nested_blob_url_is_opaque_and_costs_one_parse](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/utils/src/http/log_url.rs#L80) 固定脱敏函数的规则；调用点用带秘密的 URL 作 sentinel 采集日志：[popup_log_lines_never_contain_userinfo_query_or_fragment](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/apps/desktop/src-tauri/src/surface/hooks.rs#L323)、[navigation_log_lines_never_contain_userinfo_query_or_fragment](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/apps/desktop/src-tauri/src/surface/hooks.rs#L412)、[download_log_lines_never_contain_userinfo_query_or_fragment](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/apps/desktop/src-tauri/src/surface/tests.rs#L606) 与 [remote_package_urls_are_logged_without_userinfo_query_or_fragment](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/backend/src/plugin/marketplace.rs#L546)。评审时做过变异验证：把日志字段改回原始 URL 会让对应测试变红。 |
| 市场下载失败的日志（`DownloadError` 的 `Display`、展平后的网络错误链）不含 userinfo、查询串和片段 | Covered | [error_messages_show_urls_without_userinfo_query_or_fragment](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/utils/src/http/tests.rs#L276) 断言四种 `DownloadError` 的消息；[a_refused_connection_does_not_repeat_the_request_url_secrets](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/utils/src/http/tests.rs#L556) 对一次被拒绝的真实连接断言 reqwest 写进消息的 URL 也被去掉（变异验证：去掉 `without_url()` 后该测试变红）；[download_failures_log_the_package_url_without_userinfo_query_or_fragment](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/backend/src/plugin/marketplace_failure_log_tests.rs#L29) 与 [a_failed_status_keeps_the_redacted_url_in_the_chain](https://github.com/ora-space/desktop/blob/69ea6f9ff8bd6a32c5ade079e3aac6ad3c80d031/crates/backend/src/plugin/marketplace_failure_log_tests.rs#L69) 断言安装失败经请求生命周期写出的 `request completed` 行。 |

- **决策依据：** D3，不变量 11。

## Export Must Stream Without Size Limits and Describe Every File

- **风险：** 大文件被整个读进内存；超过 4 GiB 的文件或包写出无效的 zip；manifest 的字节数与包内实际内容不符，排查方无法判断包是否完整。
- **前置状态：** 单个日志或 JSONL 超过 4 GiB，或整包超过 4 GiB；文件内容大于缓冲区。
- **触发：** 导出大文件。
- **必须成立：** 经固定大小缓冲区流式压缩写入，内存占用与文件大小无关；超过 4 GiB 仍是有效的 ZIP64；manifest 的 `files` 记录每个文件写入的字节数，与解压后一致。
- **禁止结果：** 内存随文件大小增长；ZIP64 边界上写出无效 zip；manifest 的字节数与实际不符；因大小而静默截掉内容。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
|---|---|---|
| 写入时内存占用与文件大小无关 | Partial | [the_last_newline_is_found_across_buffer_boundaries](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L203) 用远大于缓冲区的输入证明跨缓冲区的处理正确，复制走固定大小的缓冲区；没有直接断言内存占用不随输入增长。 |
| 超过 4 GiB 的条目和整包写出有效的 ZIP64，解压后内容一致 | Partial | [entries_are_written_with_zip64_headers](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L320) 断言每个条目都带 ZIP64 头，即使条目很小，因此大小未知的条目不会在 4 GiB 边界上出错。缺口：没有真正写出超过 4 GiB 的条目或整包再解压的测试。 |
| manifest 记录的字节数与解压后每个文件一致 | Covered | [written_entries_round_trip_and_no_temporary_file_remains](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/crates/utils/src/archive/zip_export_tests.rs#L38) 断言返回的字节数与解压后的内容一致；[the_logs_package_holds_only_allowlisted_files_and_lists_what_was_skipped](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L99) 逐字比对 manifest 的 `files` 字节数；[the_session_package_adds_whole_history_lines_and_session_facts](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/apps/desktop/src-tauri/src/diagnostic_export/package_tests.rs#L158) 断言截断后的会话文件字节数和 `truncated` 标记。 |

- **决策依据：** D5，不变量 8。

## Export Entries Must Be Available Without Developer Mode and Warn Before Clicking

- **风险：** 遇到问题的普通用户找不到入口；说明文字依赖导出结果，用户点击之前不知道包里有什么；旧的"下载当天日志"入口、命令和文案残留；web 端出现无效按钮。
- **前置状态：** 开发者模式关闭或开启；Desktop 与 web 两种平台；升级后保留期内仍有此前版本写下的日志；存在带 request id 的报错提示。
- **触发：** 用户打开设置页或会话信息面板，或点击报错提示中的「前往导出日志」。
- **必须成立：** 在 Desktop 上无论开发者模式关闭还是开启，设置 → 开发者选项页最上方（开发者模式开关和日志级别之前）的"导出全部日志"（含 D3 敏感信息告知）和会话信息面板里的"导出诊断包"都可见，「数据与隐私」页不再显示日志导出入口；web 端两者都不显示；两个按钮旁的说明在点击前可见，写明会话内容、日志可能包含的内容，以及历史日志仍可能含有未脱敏的凭据；`download_today_log` 命令、`diagnosticLogs.downloadToday` 平台方法、文案和测试已删除，报错提示里的日志入口改为"前往导出日志"，点击后只打开设置 → 开发者选项（直接可见导出区与告知，不直接导出），`download_plugin_log` 保留。
- **禁止结果：** 入口依赖开发者模式；导出区位于开发者模式开关或日志级别下方导致需要向下查找；说明文字只在导出之后出现；旧入口或旧命令残留。
- **验证义务与证据：**

| 验证义务 | 代表性证据 | 状态 |
|---|---|---|
| 开发者模式关闭与开启时 Desktop「导出全部日志」均位于「开发者选项」页最上方，在开发者模式开关和日志级别之前，「数据与隐私」不再显示，web 端隐藏 | Covered | [offers the log export at the top of Developer options without developer mode](https://github.com/ora-space/desktop/blob/03886481749be4d10f05ca786e57884dd180eb76/packages/app-shell/src/features/settings/settings-dialog.test.tsx#L165) 断言开发者模式关闭时导出区与 D3 敏感信息告知位于「开发者选项」页最上方、排在开发者模式开关之前，且「数据与隐私」不再显示导出入口；[keeps the log export above developer mode and log level when developer mode is enabled](https://github.com/ora-space/desktop/blob/03886481749be4d10f05ca786e57884dd180eb76/packages/app-shell/src/features/settings/settings-dialog.test.tsx#L208) 断言开发者模式开启且日志级别控件已渲染时，导出按钮同时排在开发者模式开关和日志级别控件之前；[hides the log export when the host cannot export logs](https://github.com/ora-space/desktop/blob/03886481749be4d10f05ca786e57884dd180eb76/packages/app-shell/src/features/settings/settings-dialog.test.tsx#L325) 与 [renders nothing when the host cannot export diagnostic logs](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/packages/app-shell/src/features/settings/diagnostic-logs-settings.test.tsx#L19) 覆盖无宿主导出能力（web 端）时隐藏。 |
| 开发者模式关闭与开启时 Desktop 会话信息面板的「导出诊断包」均可见，web 端隐藏 | Partial | [exports a diagnostic package for exactly the open session and warns about its contents](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/packages/app-shell/src/features/chat/session-information.test.tsx#L196) 覆盖会话信息面板导出，[offers no export when the host cannot export diagnostics](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/packages/app-shell/src/features/chat/session-information.test.tsx#L236) 覆盖无宿主导出能力时隐藏。缺口：尚无分别在开发者模式关闭和开启时断言会话导出入口可见的直接证据。 |
| 两个入口旁的说明在点击前可见，并包含历史日志可能含未脱敏凭据的提示 | Covered | [tells the user what the package may contain before they export](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/packages/app-shell/src/features/settings/diagnostic-logs-settings.test.tsx#L58) 在点击前断言设置里的说明，并要求中英文都含"未脱敏的凭据、访问令牌或签名"；[exports a diagnostic package for exactly the open session and warns about its contents](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/packages/app-shell/src/features/chat/session-information.test.tsx#L196) 在点击导出之前断言会话说明含完整对话、代码和工具输出、代理地址、内网 IP 与同一条凭据提示（中英文）。 |
| 旧命令、平台方法和文案已删除，报错提示跳转到设置 → 开发者选项且打开后直接可见导出区与告知、不直接导出，单个插件日志下载保留 | Partial | [points an internal-error toast action at the log export settings](https://github.com/ora-space/desktop/blob/03886481749be4d10f05ca786e57884dd180eb76/packages/app-shell/src/i18n/use-contract-error-toast.test.tsx#L21) 断言报错 toast 的「前往导出日志」打开 `developer` 分类；[opens Developer options with the log export visible from the error toast action](https://github.com/ora-space/desktop/blob/03886481749be4d10f05ca786e57884dd180eb76/packages/app-shell/src/features/settings/settings-dialog.test.tsx#L248) 断言点击报错 toast 按钮后打开「开发者选项」页，在开发者模式关闭状态下直接可见导出按钮与 D3 敏感信息告知，且不直接触发导出；[downloads the plugin log through the platform save flow when the host offers it](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/packages/app-shell/src/features/settings/plugin-log-menu.test.tsx#L185) 与 [omits the download item when the host cannot export logs](https://github.com/ora-space/desktop/blob/35568c3251cbfc320d8a149d5987fdf32b715c10/packages/app-shell/src/features/settings/plugin-log-menu.test.tsx#L212) 断言单个插件日志下载保留。缺口：`download_today_log` 命令、`diagnosticLogs.downloadToday` 方法和旧文案的删除没有断言测试，由命令绑定、平台类型和文案同时删除后仍能编译与通过全部测试保证。 |

- **决策依据：** D1、D3、D6，不变量 9。

## Export Failures Must Report Typed Contract Errors and Host Logs Without Leaking Paths

- **风险：** 导出失败时用户只看到笼统的失败提示，不知道是受保护目录、权限不足、磁盘满还是已有导出在进行；发布前复检因包装成 `PermissionDenied` 而丢失受保护目录或目录缺失的原始分类；宿主日志没有 `requestId` 难以对照排查，或日志把用户保存位置的绝对路径写进将被分享的诊断日志里。
- **前置状态：** 导出目标落在 Ora 受保护目录（开始前或打包期间目录被切换/移除）、目标缺少文件名、父目录不存在或因权限不足无法解析、目标目录无写权限或位于只读文件系统、磁盘空间不足或配额超限、已有导出占用并发槽、目标路径被共享写入锁占用、会话 ID 无效或不存在，或导出尚未到达宿主命令就在保存对话框阶段失败。
- **触发：** 用户触发日志包或会话诊断包导出并命中上述任一失败条件。
- **必须成立：** 每次进入宿主导出命令（`export_logs` / `export_session_diagnostics`）的失败都经 `RequestLifecycle` 提交带 `requestId` 的失败事件（实际落盘受运行时日志级别约束），且宿主日志不含用户保存位置的绝对路径；开始前校验与发布前复检按实际原因返回一致的契约错误码（受保护目录 → `diagnostic_export_destination_protected`、父目录权限不足或只读文件系统 → `diagnostic_export_permission_denied`、缺少文件名或父目录不存在/非权限不可解析 → `diagnostic_export_destination_unavailable`）；目标路径被共享写入锁占用 → `diagnostic_export_destination_busy`（`Conflict`）、并发占用 → `diagnostic_export_in_progress`、磁盘空间不足或配额超限 → `diagnostic_export_storage_full`、会话无效/不存在 → `diagnostic_export_session_unavailable`、其余失败 → `internal_error`（附带 `requestId`）；前端只按契约错误码本地化提示，未到达宿主的本地交互失败不产生 `requestId` 并展示通用失败提示。
- **禁止结果：** 发布前复检把受保护目录或目录消失误报为普通权限不足；磁盘满（含 `ZipError::Io` 包装的 `ENOSPC` / `ERROR_DISK_FULL`）或配额超限回退成 `internal_error`；宿主日志记录用户保存位置的绝对路径（含锁冲突与 `tempfile::PathError`）；前端解析或直接展示后端英文原始错误文本。
- **验证义务与证据：**

| 验证义务 | 状态 | 代表性证据 |
|---|---|---|
| 宿主导出命令经 `RequestLifecycle` 提交带 `requestId` 的完成事件（成功与失败），且宿主日志不含用户保存位置的绝对路径 | Partial | [`diagnostic_publish_redacts_a_missing_parent`](https://github.com/ora-space/desktop/blob/e99133f923a230b8454d77b42b74b6be50213af3/apps/desktop/src-tauri/src/diagnostic_export.rs#L624) 通过实际诊断 ZIP 发布入口触发失败，断言 `run_export_command` 提交一条 `request completed` 失败事件，其 `request_id` 与返回的契约错误一致，且事件不含目标路径；[host_error_chain_never_contains_absolute_destination_paths](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export/error.rs#L516) 断言含路径的 `tempfile::PathError` 经脱敏后保留 `ErrorKind` 且不泄露路径；[diagnostic_publish_holds_the_destination_lock](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export.rs#L403) 断言锁冲突错误链也不含目标路径。缺口：成功路径的 `RequestLifecycle` 完成事件尚无直接测试断言。 |
| 开始前校验与发布前复检保持一致的错误分类（受保护目录、父目录权限不足、父目录不存在/缺少文件名），不被内部包装掩盖 | Covered | [publish_package_enforces_initial_and_pre_publish_protected_checks](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export.rs#L561) 断言开始前校验与发布前复检均返回 `diagnostic_export_destination_protected`；[pre_publish_protected_destination_is_not_masked_as_permission_denied](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export/error.rs#L398)、[initial_protected_destination_maps_to_protected_code](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export/error.rs#L489) 与 [archive_io_errors_classify_into_actionable_contract_codes](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export/error.rs#L419) 断言开始前与发布前复检分别保留受保护目录、父目录权限不足/只读文件系统与目标不可用分类。 [`diagnostic_publish_redacts_a_missing_parent`](https://github.com/ora-space/desktop/blob/e99133f923a230b8454d77b42b74b6be50213af3/apps/desktop/src-tauri/src/diagnostic_export.rs#L624)、[`diagnostic_publish_redacts_a_dangling_symlink`](https://github.com/ora-space/desktop/blob/e99133f923a230b8454d77b42b74b6be50213af3/apps/desktop/src-tauri/src/diagnostic_export.rs#L641) 和 [`diagnostic_publish_redacts_a_path_without_a_filename`](https://github.com/ora-space/desktop/blob/e99133f923a230b8454d77b42b74b6be50213af3/apps/desktop/src-tauri/src/diagnostic_export.rs#L659) 通过实际发布入口触发共享锁的目标解析错误，断言均返回 `diagnostic_export_destination_unavailable`。父目录不存在和悬空链接归为 `HostUnavailable`，缺少文件名归为 `InvalidRequest`。三项测试同时断言错误消息、错误链和宿主事件不含目标路径。 |
| 并发占用、目标路径锁冲突、权限不足/只读文件系统、磁盘空间不足/配额超限（含 `ZipExport` 条目写入阶段）、会话不可导出、其他内部错误分别映射到对应契约错误码 | Covered | [only_one_export_runs_at_a_time](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export.rs#L489) 断言单槽并发返回 `diagnostic_export_in_progress`；[diagnostic_publish_holds_the_destination_lock](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export.rs#L403) 断言共享路径锁冲突返回 `Conflict` + `diagnostic_export_destination_busy`；[archive_io_errors_classify_into_actionable_contract_codes](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export/error.rs#L419)、[platform_disk_full_os_code_classifies_as_storage_full](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export/error.rs#L554)、[platform_read_only_os_code_classifies_as_permission_denied](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export/error.rs#L571) 与 [session_errors_distinguish_unavailable_session_from_internal_fault](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/src-tauri/src/diagnostic_export/error.rs#L597) 覆盖各类错误与平台原始 OS 错误码；[write_entry_to_preserves_start_file_storage_full_errors](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/crates/utils/src/archive/zip_export_tests.rs#L507) 断言 `ZipExport` 在 `start_file` 调用点保留 `StorageFull` 错误。 |
| 前端按契约错误码展示本地化提示（`internal_error` 附带 `requestId`），未到达宿主的本地失败走通用失败提示且不直接展示后端英文原文 | Covered | [normalizes contract errors rejected by diagnostic export commands](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/web/tauri-platform-adapter.test.ts#L471) 断言宿主拒绝的契约错误规范化为 `RemoteContractError`；[surfaces localized actionable contract errors for recoverable export failures](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/packages/app-shell/src/state/hooks/use-diagnostic-export.test.tsx#L137) 断言 7 个导出错误码与 `internal_error`（带 `requestId`）均展示本地化提示；[clears the loading timer when an export finishes quickly so no stale loading toast appears](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/packages/app-shell/src/state/hooks/use-diagnostic-export.test.tsx#L326) 覆盖非契约本地失败走通用失败提示。 |

- **决策依据：** [诊断导出反馈 ADR](../../../decisions/desktop/diagnostics/20261215-diagnostic-export-feedback.md) D1，不变量 1、2、3。

## Export Success Must Distinguish Package Kinds, Show Saved Path, and Gate Folder Reveal on Host Support

- **风险：** 日志包与会话诊断包共用模糊文案，用户分不清导出了什么或存到了哪里；在不支持文件管理器定位的宿主（如 Linux）上仍展示「在文件夹中显示」按钮，导致用户每次点击都失败；定位失败后误导用户以为导出本身失败。
- **前置状态：** 能力位 `LocationActionsCapability.canRevealInFileManager` 由宿主 adapter 声明（为 `true`、`false` 或未提供）；用户选择保存路径或取消保存对话框；支持定位的宿主上 `open_location` 成功或失败。
- **触发：** 用户完成或取消日志包/会话诊断包导出，或在成功提示上点击「在文件夹中显示」。
- **必须成立：** 取消保存对话框返回 `null` 且保持静默（无 loading、成功或失败提示）；成功时仅返回用户选定的保存路径（不暴露 Ora 内部目录）；成功提示按入口区分「日志包已导出。」/ `Log package exported.` 与「诊断包已导出。」/ `Diagnostic package exported.`，并在所有平台的副文本展示保存路径；能力位由宿主 adapter 声明，前端仅当 `locationActions?.canRevealInFileManager === true` 时展示「在文件夹中显示」/ `Show in folder` 按钮并调用 `locationActions.open("explorer", savedPath)`；定位失败时展示专门的手动打开提示（副文本保留保存路径）且不撤销导出成功状态。
- **禁止结果：** 取消保存对话框触发任何提示；Linux 等不支持文件定位的宿主上出现永远失败的「在文件夹中显示」按钮；前端业务层（`app-shell`）通过 `windowControls` 或 UA 推断操作系统而非读取宿主 adapter 声明的能力位；返回或展示宿主私有数据目录路径。
- **验证义务与证据：**

| 验证义务 | 状态 | 代表性证据 |
|---|---|---|
| 取消保存对话框返回 `null` 且不弹 loading、成功或失败提示 | Covered | [does not invoke the host when diagnostic log saving is cancelled](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/web/tauri-platform-adapter.test.ts#L550) 断言取消保存返回 `null` 且不调用宿主命令；[never shows a loading toast while the save dialog is open or dismissed](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/packages/app-shell/src/state/hooks/use-diagnostic-export.test.tsx#L259) 断言取消对话框不弹 loading 或成功提示。 |
| 日志包与会话诊断包成功提示标题相互区分，所有平台副文本展示用户选定的保存路径 | Covered | [exports all logs as a ZIP to the native save destination](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/web/tauri-platform-adapter.test.ts#L424) 与 [exports a session diagnostic package naming only the session to the host](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/web/tauri-platform-adapter.test.ts#L447) 断言适配器返回用户选定的保存路径；[distinguishes log package vs session diagnostic package success toasts and reveals the saved file](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/packages/app-shell/src/state/hooks/use-diagnostic-export.test.tsx#L47) 断言两类成功提示标题区分且副文本展示保存路径。 |
| 能力位由宿主 adapter 声明；仅当 `locationActions?.canRevealInFileManager === true` 时展示「在文件夹中显示」并调用 `locationActions.open("explorer", savedPath)`；不支持时不展示按钮但仍展示保存路径 | Covered | [advertises reveal-in-folder support based on host OS capability](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/apps/desktop/web/tauri-platform-adapter.test.ts#L508) 断言宿主 adapter 按平台声明 `canRevealInFileManager`（Linux 为 `false`、Windows 为 `true`）；[distinguishes log package vs session diagnostic package success toasts and reveals the saved file](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/packages/app-shell/src/state/hooks/use-diagnostic-export.test.tsx#L47) 断言支持时展示按钮并调用 `locationActions.open("explorer", savedPath)`；[omits the show-in-folder action while still displaying the saved path when host reveal is unsupported](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/packages/app-shell/src/state/hooks/use-diagnostic-export.test.tsx#L301) 断言不支持时隐藏按钮但保留保存路径。 |
| 支持定位的宿主上点击定位失败时展示专门的手动打开提示（非通用契约错误提示，且副文本保留保存路径），不改变导出成功状态 | Covered | [reports a localized error when revealing the exported file fails](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/packages/app-shell/src/state/hooks/use-diagnostic-export.test.tsx#L98) 断言 `locationActions.open` 失败时弹出专门的手动打开错误提示并在 `description` 保留保存路径。 |

- **决策依据：** [诊断导出反馈 ADR](../../../decisions/desktop/diagnostics/20261215-diagnostic-export-feedback.md) D2，不变量 4、5。

## Slow Exports Must Show a Delayed Progress Toast That Converges on Completion

- **风险：** 大包导出耗时较长时界面毫无反馈，用户误以为卡死；短耗时导出闪烁一闪而过的 loading 提示；导出结束后 loading 计时器未清理或 loading toast 残留，导致界面一直停留在“导出中”。
- **前置状态：** 导出在短阈值（约 1.5 秒）内完成，或超过阈值才完成（最终成功或失败）。
- **触发：** 用户确认保存路径，进入宿主打包阶段。
- **必须成立：** 在阈值内完成时不出现 loading toast，直接展示结果；超过阈值后展示进行中提示，且在导出结束（无论成功或失败）时就地更新或关闭替换为对应终态提示；结束后清除延迟计时器，不残留常驻 loading toast。
- **禁止结果：** 快速导出闪烁 loading toast；导出完成后仍延迟弹出或残留 loading toast；导出失败未复用/关闭已展示的 loading toast。
- **验证义务与证据：**

| 验证义务 | 状态 | 代表性证据 |
|---|---|---|
| 导出在短阈值内完成时不弹出进行中提示，且完成后清除计时器不再延迟触发 | Covered | [clears the loading timer when an export finishes quickly so no stale loading toast appears](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/packages/app-shell/src/state/hooks/use-diagnostic-export.test.tsx#L326) 断言快速成功或失败后推进计时器不触发残留 loading toast。 |
| 导出超过短阈值后展示进行中提示，并在成功或失败结束时收敛为终态提示（复用同一 toast id 或关闭替换），不残留 loading toast | Covered | [shows a delayed loading toast only for slow exports and replaces it on completion](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/packages/app-shell/src/state/hooks/use-diagnostic-export.test.tsx#L205) 与 [replaces the delayed loading toast in place when a slow export fails](https://github.com/ora-space/desktop/blob/3f02fdc8dcd0777f630446f30344a6ba7e0b985b/packages/app-shell/src/state/hooks/use-diagnostic-export.test.tsx#L372) 分别断言慢导出在达到阈值后展示 loading toast，并在成功和失败时复用同一 `id` 就地替换为终态 toast。 |

- **决策依据：** [诊断导出反馈 ADR](../../../decisions/desktop/diagnostics/20261215-diagnostic-export-feedback.md) D3，不变量 6。
