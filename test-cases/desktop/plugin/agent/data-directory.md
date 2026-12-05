# Agent 插件数据目录路径透传与受限写权限

决策依据：[Agent 插件在 Desktop 启动时注入 `ORA_PLUGIN_DATA_DIR` 并仅对该目录授予 Deno 写权限](../../../../decisions/desktop/plugin/agent/20261204-agent-plugin-data-directory.md)（`implemented`）。代表性证据取自 `ora-space/desktop` PR [#911](https://github.com/ora-space/desktop/pull/911)（commit `689e30ca`，Linux 与 `windows-2022` CI 均已通过）。

## Desktop Agent Launch Must Inject Canonical Data Dir And Scoped Write Grant

### 风险

若 `ORA_PLUGIN_DATA_DIR` 与 `--allow-write` 未从同一规范化目录派生（例如数据根经过符号链接，或 Windows 保留 `\\?\` 扩展前缀导致子 CLI 兼容失败），插件直接按变量值写入会被 Deno 拒绝或子 CLI 报错；若含逗号的数据目录未做双逗号转义，Deno 会把路径拆成前缀路径导致写权限越界或启动失败；若在路径无法规范化时降级为无限制 `--allow-write`，插件 Deno 代码可能误写目录外文件且无法随卸载清理。

### 前置状态

- Desktop 宿主启用 Agent 插件数据目录直写能力（`AllowWrite`）。
- 分别存在：普通数据根目录、经符号链接指向真实目录的数据根目录、Windows 普通绝对路径、包含逗号的目录路径，以及环境提供者或宿主继承环境中预设同名键 `ORA_PLUGIN_DATA_DIR`（含不同大小写变体）的场景。

### 触发

Desktop 宿主启动已安装的 Agent 插件；插件进程读取 `ORA_PLUGIN_DATA_DIR`，分别尝试向该变量指向的目录内写文件、向该目录之外的兄弟路径写文件，以及从数据目录外的源文件向数据目录内创建硬链接（`Deno.link`）。

### 必须成立

- 启动前 `<data-dir>/plugins/data/<namespace>/<name>/` 已存在，且插件收到的 `ORA_PLUGIN_DATA_DIR` 与 `--allow-write` 从同一规范化目录派生（Windows 上变量值不含 `\\?\` 扩展前缀）。
- 宿主注入的 `ORA_PLUGIN_DATA_DIR` 覆盖环境提供者与宿主继承环境中的同名键。
- 无论数据根是普通路径还是经符号链接解析，插件直接按 `ORA_PLUGIN_DATA_DIR` 在目录内建子目录并写文件均成功。
- 插件 Deno 代码直接使用数据目录之外的路径写文件被 Deno 拒绝（`NotCapable` / `PermissionDenied`）；数据目录内指向目录外的符号链接可能被写穿，见 D2。
- 直接使用数据目录之外的源路径创建硬链接（`Deno.link`）时，即使在同一卷上仍被 Deno 拒绝（`NotCapable`）。
- 含逗号的数据目录路径经双逗号 `,,` 转义后正常启动，插件可在该目录内写入，而逗号前的前缀目录与目录外写入均被 Deno 拒绝；数据目录无法规范化时启动直接失败，不降级为无路径限制的 `--allow-write`。

### 禁止结果

- `ORA_PLUGIN_DATA_DIR` 指向未解析的符号链接别名或携带 Windows `\\?\` 前缀。
- 环境提供者或宿主继承环境中的 `ORA_PLUGIN_DATA_DIR` 覆盖宿主数据目录。
- 插件 Deno 代码直接使用数据目录之外的路径成功写入（包括含逗号路径被拆分后的前缀目录）；数据目录内指向目录外的符号链接情况见 D2。
- 无法规范化的路径退化为无路径限制的 `--allow-write`。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| Desktop 启动 Agent 插件时从同一规范化目录派生 `ORA_PLUGIN_DATA_DIR`（Windows 无 `\\?\`）与 `--allow-write`，且覆盖 provider/继承同名键 | [`tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/tests.rs) 的 `activation_launches_the_plugin_and_publishes_each_transition`、[`permissions.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/permissions.rs) 的 `agent_plugins_get_broad_permissions_and_optional_data_dir_write` 与 [`environment_tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/environment_tests.rs) 的 `real_agent_receives_ora_plugin_data_dir_and_scoped_write_permission`（验证 `ConflictingDataDirProvider` 覆盖与无 `\\?\` 前缀；待补在父进程预设继承同名键下 Desktop 覆盖的独立子进程用例） | `Partial` |
| 数据根经符号链接解析及 Windows 普通路径下，插件直接按 `ORA_PLUGIN_DATA_DIR` 写入目录内成功 | [`environment_tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/environment_tests.rs) 的 `real_agent_writes_through_ora_plugin_data_dir_when_data_root_is_symlinked`（Unix 符号链接数据根）与 `real_agent_receives_ora_plugin_data_dir_and_scoped_write_permission`（Windows 普通路径与 Linux 均通过） | `Covered` |
| 插件 Deno 代码直接使用数据目录外的路径写入时被拒绝（`NotCapable` / `PermissionDenied`），直接使用数据目录外的源路径创建硬链接时也被拒绝。数据目录内指向目录外的符号链接可能被写穿，见 D2 | [`environment_tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/environment_tests.rs) 的 `real_agent_receives_ora_plugin_data_dir_and_scoped_write_permission`（断言直接向目录外写入和直接从目录外源路径执行 `Deno.linkSync` 均被拒绝） | `Covered` |
| 含逗号的数据目录通过 `,,` 转义为单个 Deno 写权限项。插件启动后直接按 `ORA_PLUGIN_DATA_DIR` 写入，文件出现在真实数据目录内，逗号前缀目录及其他目录外路径的写入均被 Deno 拒绝 | [`permissions.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/permissions.rs) 的 `escapes_commas_in_scoped_paths` 与 [`environment_tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/environment_tests.rs) 的 `real_agent_writes_into_comma_data_dir_and_denies_split_prefix_and_outside` | `Covered` |
| 数据目录无法规范化时启动失败，不降级为无路径限制的 `--allow-write` | [`permissions.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/permissions.rs) 的 `rejects_paths_that_do_not_exist` 验证权限渲染返回 `PermissionFlagError::Canonicalize`；待补 launcher 级缺失目录启动失败的端到端用例 | `Partial` |

### 决策依据

- D1 第 1–3 点、D2、D3（`Deno.link` 边界）。
- 不变量 1、2、3。

## Non Agent Plugins Must Not Receive Data Dir Env Or Write Grant

### 风险

Workbench 等非 Agent 插件按零权限沙箱模型运行，只能经 `ora/storage/*` 访问数据目录；若 Desktop 的直写开关泄漏到非 Agent 插件或宿主继承环境透传了 `ORA_PLUGIN_DATA_DIR`，将破坏非 Agent 插件的权限隔离边界。

### 前置状态

- Desktop 宿主启用 Agent 插件数据目录直写能力（`AllowWrite`）。
- 宿主进程环境中预设 `ORA_PLUGIN_DATA_DIR`。
- 已安装 Workbench（及 Skill、MCP 等非 Agent 类型）插件。

### 触发

计算非 Agent 插件的启动权限并启动 Workbench 插件进程。

### 必须成立

- 非 Agent 插件的权限集合为空，不包含任何 `--allow-write` 标志。
- 启动请求不启用数据目录直写能力，且最终插件进程环境中不包含 `ORA_PLUGIN_DATA_DIR`（即使宿主进程环境预设了该变量）。

### 禁止结果

- Workbench 或其他非 Agent 插件获得 `--allow-write`。
- 非 Agent 插件进程读到宿主继承或注入的 `ORA_PLUGIN_DATA_DIR`。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| Workbench/Skill/MCP 等非 Agent 插件在 Desktop 启用直写能力时仍为零权限 | [`permissions.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/permissions.rs) 的 `workbench_plugins_get_no_permissions`、`skill_plugins_get_no_permissions`、`mcp_plugins_get_no_permissions` 与 [`tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/tests.rs) 的 `workbench_launch_omits_write_permission_and_env_access` | `Covered` |
| 宿主环境预设 `ORA_PLUGIN_DATA_DIR` 时，直接检查 Workbench 启动路径产生的最终进程环境，确认该键缺失。可用仅为检查环境而授予 `AllowEnv` 的测试夹具，生产启动权限由上一项单独验证 | [`environment_tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/environment_tests.rs) 的 `disabled_and_non_agent_launches_exclude_inherited_ora_plugin_data_dir` 与 `real_disabled_agent_and_non_agent_do_not_receive_data_dir_or_write_access`（`allow_childprocess: false` 分支，枚举 `Deno.env.toObject()` 大小写无关断言）、[`spec.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/process/src/spec.rs) 的 `excludes_inherited_env_matches_exact_keys_case_insensitively` 与 [`tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-runtime/src/tests.rs) 的 `launch_applies_permissions_cwd_and_environment_to_the_process_spec` | `Covered` |

### 决策依据

- D1 第 4 点。
- 不变量 4。

## Node Host Must Exclude Data Dir Env And Write Grant When Disabled

### 风险

Node `SessionWorkload::Separate` 模式下 `config.home_directory` 对 workload 用户不可读写且不存在跨会话持久化插件数据目录。若 Node 启动 Agent 插件时误追加 `--allow-write`，或未排除宿主继承环境与环境提供者中已存在的 `ORA_PLUGIN_DATA_DIR`，插件会误走 Desktop 持久化分支并触发 `EACCES` 或跨会话污染。

### 前置状态

- 宿主显式关闭 Agent 插件数据目录直写能力（`Disabled`，对应 Node 宿主）。
- 启动宿主的父进程环境与环境提供者中均预设 `ORA_PLUGIN_DATA_DIR`。

### 触发

Node 宿主启动 Agent 插件进程，插件检查 `ORA_PLUGIN_DATA_DIR` 并尝试写入数据目录。

### 必须成立

- 启动权限集合不含 `DenoPermission::AllowWrite`。
- 最终插件进程环境中不包含 `ORA_PLUGIN_DATA_DIR`（宿主继承环境与环境提供者中的同名键均被排除）。
- 插件 Deno 代码尝试写入数据目录被拒绝（`NotCapable` / `PermissionDenied`）。

### 禁止结果

- 能力关闭时仍追加 `--allow-write`。
- Node 启动的 Agent 插件继承到父进程或环境提供者中的 `ORA_PLUGIN_DATA_DIR`。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| 能力关闭（Node 宿主）时，启动请求不含 `AllowWrite` 且不请求数据目录注入 | [`permissions.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/permissions.rs) 的 `agent_plugins_get_broad_permissions_and_optional_data_dir_write`（`Disabled` 分支）与 [`tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/tests.rs) 的 `disabled_agent_data_dir_access_omits_write_permission_and_env_access` 验证显式设为 `Disabled` 的共享启动路径。待补 Node 宿主装配的直接证据 | `Partial` |
| 宿主父进程环境预设 `ORA_PLUGIN_DATA_DIR` 时，关闭能力的 Agent 进程内读取为缺失且写入数据目录被拒 | [`environment_tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/environment_tests.rs) 的 `disabled_and_non_agent_launches_exclude_inherited_ora_plugin_data_dir` 与 `real_disabled_agent_and_non_agent_do_not_receive_data_dir_or_write_access` 验证显式传入 `Disabled` 时的真实 Deno 进程行为，覆盖环境提供者和父进程的同名键。待补由 Node 宿主实际装配并启动的直接证据 | `Partial` |

### 决策依据

- D4。
- 不变量 5。

## Uninstall Disposition Must Remove Original Data Path And Stage Plugin Written Files

### 风险

Agent 插件直接向 `<data-dir>/plugins/data/<namespace>/<name>/` 写入托管配置与队列文件后，若卸载清理遗漏插件自写文件，会留下孤儿数据；若把卸载成功错误地等同于暂存区已立即从磁盘删净，则会破坏既有“同卷原子暂存 + 暂存树清理失败登记重试”的两阶段契约。

### 前置状态

- 插件数据目录中同时存在宿主创建的 `downloads/` 与插件直接写入的子目录及文件（如 `managed-cac/settings.json`、`telemetry-queue.jsonl`）。
- 分别准备 `PluginDataDisposition::Delete`（正常清理与暂存树清理失败需重试）与 `PluginDataDisposition::Retain` 卸载场景。

### 触发

执行插件卸载（`Delete` 或 `Retain`）。

### 必须成立

- 选择 `Delete` 且卸载提交后，原数据路径 `<data-dir>/plugins/data/<namespace>/<name>/` 立即消失，连同其内的插件自写文件与 `downloads/` 一并移入同卷暂存树。
- 暂存树清理成功时磁盘不再保留这些文件；暂存树清理失败时登记重试，仍报告卸载成功而不破坏已提交结果。
- 暂存阶段失败时尝试回滚，不静默丢失数据。
- 选择 `Retain`（以及插件升级）时，整个数据目录及其内插件自写文件完整保留。

### 禁止结果

- `Delete` 卸载提交后原数据路径仍残留插件自写文件。
- 将暂存树清理失败当作原数据路径未移除，或使卸载提交回退不一致。
- `Retain` 或升级误删插件自写文件。

### 验证义务与证据

| 验证义务 | 代表性证据测试 | 状态 |
| --- | --- | --- |
| `Delete` 卸载提交后原数据路径消失且插件自写文件随同卷暂存树一并移除 | [`tests.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/tests.rs) 的 `uninstall_delete_removes_plugin_written_files_in_data_dir` 与 [`uninstall.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/uninstall.rs) 的 `stages_the_log_tree_with_the_data_tree` 验证 `Delete` 后原路径及预写插件子目录/文件消失；待补真实 Deno 进程写盘后串联卸载的端到端证据 | `Partial` |
| 暂存失败时回滚；卸载提交后暂存树清理失败登记重试且仍报告卸载成功 | [`uninstall.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/uninstall.rs) 的 `rolls_back_installation_and_data_when_staging_logs_fails` 验证暂存日志失败时恢复数据文件；待补提交后清理失败登记重试的证据 | `Partial` |
| `Retain` 卸载（及升级）完整保留数据目录与插件自写文件 | [`uninstall.rs`](https://github.com/ora-space/desktop/blob/689e30ca/crates/plugin-lifecycle/src/uninstall.rs) 的 `stages_the_log_tree_with_the_data_tree` 验证 `Retain` 保留原路径中的数据文件；待补插件自写文件及升级保留的证据 | `Partial` |

### 决策依据

- D3（升级保留与卸载清理）。
- 不变量 6、7。
