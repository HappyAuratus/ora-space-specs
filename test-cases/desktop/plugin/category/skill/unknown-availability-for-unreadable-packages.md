# Skill 包不可读时的可用性

决策依据：[Skill 包读不了时可用性为 Unknown](../../../../../decisions/desktop/plugin/category/skill/20261211-unknown-availability-for-unreadable-packages.md)（`implemented`）。

以下验证义务对应 desktop#932（运行 ora-space/circus#1631，head 提交 [`7627b2d2`](https://github.com/ora-space/desktop/commit/7627b2d203f33caedc2513869e8d4cf1d360a15f)）的实现；缺失的直接测试证据已随 [desktop#1100](https://github.com/ora-space/desktop/pull/1100) 合并到 desktop `main`（合并提交 [`34da7ee8`](https://github.com/ora-space/desktop/commit/34da7ee8b3841568086423dd3139fe0d1c41fdb0)），证据版本以各链接固定的提交为准。

## Unreadable Packages Must Read As Unknown Instead Of Absent

### 风险

存储端口把 metadata 出错折叠成“不存在”时，权限收回、离线占位符、断开网络盘这类“读不了”会和“包没了”混为一谈；下游据此宣告移除、删除目录或覆盖一个可能仍然完整的包。

### 前置状态

- 本地 Skill 的包目录或根 `SKILL.md` 因权限、占位符或 I/O 错误无法检查或无法读取。
- 同一 Catalog 中另有可读的 Skill 行。
- 另有一个包目录位置被普通文件占住、一个根 `SKILL.md` 是同名目录的包。

### 触发

存储端口读取 manifest，技能列表与设置页据此派生 availability。

### 必须成立

- metadata 返回 `NotFound` 或 `NotADirectory` 时，存储端口返回 `Ok(None)`（不存在）。
- metadata 成功但 `SKILL.md` 不是普通文件时，存储端口返回 `Ok(None)`，且不尝试读取字节。
- metadata 的其他错误，以及进入字节读取阶段后的任何错误（包括 `NotFound`），一律上抛，不折叠成 `Ok(None)`。
- 读失败的那一行 availability 为 `Unknown` 并告警；列表其余行照常返回，整表不失败。
- 设置页把 `unknown` 渲染为“读取失败”，不计入不可用计数，重读列表即重试。

### 禁止结果

- 用 `Path::is_file()` 式的“出错即不存在”判定 manifest。
- 读失败的包被报告为已删除或显示成“不可用”。
- 单个包读不了导致整份列表失败。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| `NotFound` 与 `NotADirectory` 判为不存在，其他 metadata 错误上抛 | [`manifest_present`：`NotFound` 判为不存在](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill/storage.rs#L283)、[`NotADirectory` 判为不存在](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill/storage.rs#L290)、[其他 metadata 错误上抛](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill/storage.rs#L299)、[`read_manifest` 包目录不可读报错（Unix）](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill/filesystem_storage.rs#L850)、[路径不可检查报错（Windows）](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill/filesystem_storage.rs#L878)、[`read_package_manifest` 同类用例](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill/filesystem_storage.rs#L938) | `Covered` |
| metadata 成功但 `SKILL.md` 不是普通文件时返回 `Ok(None)` 且不读字节 | [目录 metadata 判为无 manifest](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill/storage.rs#L323)、[`read_manifest` 遇到同名 `SKILL.md` 目录](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill/filesystem_storage.rs#L811)、[`read_package_manifest` 遇到同名 `SKILL.md` 目录](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill/filesystem_storage.rs#L903) | `Covered` |
| 字节读取阶段的错误（含 `NotFound`）上抛为读失败 | [`byte_read_errors_after_regular_metadata_are_read_failures`](https://github.com/ora-space/desktop/blob/34da7ee8b3841568086423dd3139fe0d1c41fdb0/crates/application/src/skill/storage.rs#L353)（`NotFound`、`PermissionDenied` 与其他错误在 metadata 成功后均上抛为读失败；`absent_metadata_skips_the_byte_read` 同时验证 metadata 判为缺失时不读取字节） | `Covered` |
| 列表单项降级为 `Unknown` 并告警，其余行照常返回 | [`list_reports_unknown_for_unreadable_packages_without_failing_the_list`](https://github.com/ora-space/desktop/blob/34da7ee8b3841568086423dd3139fe0d1c41fdb0/crates/application/src/skill/tests.rs#L606)（断言读失败行降级为 `Unknown`、其余行照常返回，并断言告警日志行包含 `WARN` 级别、告警消息、`skill_id` 与 `skill_name`） | `Covered` |
| 设置页把 `unknown` 显示为读取失败，不计入不可用计数，可重读重试 | [设置页读取失败徽标、横幅与重试](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L661) | `Covered` |

### 决策依据

本 ADR D1、D3、D4；不变量 1、4。

## Unreadable Packages Must Survive Startup Reconciliation And The Session Catalog

### 风险

启动对账与会话清单是自动动作：把读失败的包当成缺失，会删除仍然存在的目录，或让 Agent 以为已告知的 Skill 被移除，恢复可读后又宣告新增。

### 前置状态

- 一个已入库的 Skill 包目录不可读；另有一个未入库的正式目录同样不可读。
- 一个 Live Session 已经在首条 prompt 中收到包含该 Skill 的全量清单。

### 触发

应用启动对账；会话发送后续 prompt 时重新读取清单。

### 必须成立

- 启动对账保留读失败的目录与 catalog 行并告警，其余 leftover 照常清理。
- 会话清单把包目录不可读按 `unreadable_paths` 处理：已告知的路径不宣告移除，未告知的路径不新增。
- 其余条目照常注入与更新，整份清单不失败。

### 禁止结果

- 启动对账删除读失败的目录或 catalog 行。
- 会话清单对读失败的包发出移除增量，或固化空基线。
- 单个包读不了导致整次启动对账或整份会话清单失败。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 启动对账保留读失败的已入库目录与 catalog 行并告警 | [`keeps_visible_record_when_its_directory_is_unreadable`](https://github.com/ora-space/desktop/blob/34da7ee8b3841568086423dd3139fe0d1c41fdb0/crates/backend/src/skill_reconciliation.rs#L1017)（Unix）验证已入库目录与 catalog 行保留，并断言告警日志行包含 `WARN` 级别、告警消息、`skill_id` 与 `skill_name` | `Covered` |
| 启动对账保留读失败的未入库目录，其余 leftover 照常清理 | [`keeps_untracked_package_when_its_directory_is_unreadable`](https://github.com/ora-space/desktop/blob/34da7ee8b3841568086423dd3139fe0d1c41fdb0/crates/backend/src/skill_reconciliation.rs#L977)（Unix）验证未入库目录保留、其余 leftover 照常清理，并断言告警日志行包含 `WARN` 级别、告警消息与 `skill_name` | `Covered` |
| 会话清单对不可读的包目录不宣告移除、不新增 | [包目录不可读记入 `unreadable_paths`、其余条目照常](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/backend/src/skill_catalog/tests.rs#L281)、[未知路径既不新增也不移除](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/agent-runtime/src/skill_catalog/tests.rs#L190) | `Covered` |

### 决策依据

本 ADR D4；不变量 2、4、5；继承 [Skill 按存储路径以会话清单交给 Agent](../../../../../decisions/desktop/core/agent/session/skill/0-skill-catalog-from-storage-paths.md) D4。

## Same Name Writes Must Refuse Unreadable Packages At Their Entry Point

### 风险

同名写操作按“不存在”继续时，会用重建的包覆盖一个可能仍有内容的目录；反过来，把拒绝承诺扩大到导入确认阶段，会要求实现重新读取 manifest，超出本 ADR 的范围。

### 前置状态

- 本地命名空间有同名行，且它的包当前不可读。
- 另有一个导入候选：预检时同名包可读，用户随后明确确认覆盖，之后包变得不可读。

### 触发

新建、更新、导入预检，以及导入确认覆盖后的提交。

### 必须成立

- 新建与更新在处理请求时判定包不可读并报错。
- 导入在预检判定同名包不可读并报错。
- 导入确认覆盖后的提交只复查数据库冲突快照，不重新读取 manifest；预检时可读、用户已确认覆盖的包照确认结果替换。
- `unavailable` 行的恢复路径不变：同名新建或导入可以恢复该行并保留它的 id。

### 禁止结果

- 用重建的包覆盖读失败的目录。
- 新建、更新或导入预检已判定同名包不可读，仍继续写入或允许进入覆盖流程。
- 导入预检时同名包可读且用户已明确确认覆盖，提交时仅因预检后 manifest 变得不可读而拒绝覆盖。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 新建与更新在包不可读时报错 | [`create_rejects_unreadable_same_name_package_without_overwriting_it`](https://github.com/ora-space/desktop/blob/34da7ee8b3841568086423dd3139fe0d1c41fdb0/crates/application/src/skill/tests.rs#L676)、[`update_rejects_unreadable_package_without_overwriting_it`](https://github.com/ora-space/desktop/blob/34da7ee8b3841568086423dd3139fe0d1c41fdb0/crates/application/src/skill/tests.rs#L710) 验证报错上抛、未创建 staging，且数据库行与包字节均未被覆盖 | `Covered` |
| 导入预检在同名包不可读时报错 | [`prepare_fails_when_existing_same_name_package_is_unreadable`](https://github.com/ora-space/desktop/blob/34da7ee8b3841568086423dd3139fe0d1c41fdb0/crates/application/src/skill_import/tests.rs#L659) 验证预检返回存储错误，且原有记录数、Skill ID 与 `SKILL.md` 字节保持不变 | `Covered` |
| 确认覆盖的提交不重新读取 manifest，照确认结果替换 | [`overwrite_decision_replaces_package_that_became_unreadable_before_commit`](https://github.com/ora-space/desktop/blob/34da7ee8b3841568086423dd3139fe0d1c41fdb0/crates/application/src/skill_import/tests.rs#L697) 预检时同名包可读、确认前变为不可读，提交仍返回 `Overwritten` 并按确认结果替换包；断言从提交开始到完成后 manifest 读取计数不增加 | `Covered` |
| `unavailable` 行的同名恢复路径不变 | [不可解析的 manifest 判为 `Unavailable`，同名新建恢复该行并保留 id](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill/tests.rs#L661)、[`importing_over_an_unavailable_row_preserves_residual_sibling_files`](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/crates/application/src/skill_import/tests.rs#L1120)（同名导入恢复该行并保留残留兄弟文件） | `Covered` |

### 决策依据

本 ADR D2、D4；不变量 3。

## Explicit Delete Must Stay Allowed For Unreadable Packages

### 风险

把 fail-closed 扩大到用户显式删除，会让用户想删掉的 Skill 一直留在磁盘上：包读不了时既不能通过设置页删除，也被后端拒绝。

### 前置状态

- 一个本地 Skill 的包不可读，列表仍显示上一次的 availability，或已降级为 `unknown`。

### 触发

用户显式调用 `deleteSkill`。

### 必须成立

- 显式删除不读取 manifest 判定可用性，包不可读时仍被接受。
- 设置页对 `unknown` 行照旧隐藏删除、重新上传与编辑入口。

### 禁止结果

- 因包不可读拒绝用户显式删除。
- 设置页给 `unknown` 行提供删除或重新上传入口。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 包不可读时显式 `deleteSkill` 仍被接受 | [`delete_accepts_an_unreadable_package`](https://github.com/ora-space/desktop/blob/34da7ee8b3841568086423dd3139fe0d1c41fdb0/crates/application/src/skill/tests.rs#L740) 验证不可读包上的显式删除成功、行软删除且正式目录移除 | `Covered` |
| 设置页对 `unknown` 行不提供删除、重新上传与编辑入口 | [设置页读取失败行没有编辑与处理入口](https://github.com/ora-space/desktop/blob/7627b2d203f33caedc2513869e8d4cf1d360a15f/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L661) | `Covered` |

### 决策依据

本 ADR D2、D4；不变量 2。
