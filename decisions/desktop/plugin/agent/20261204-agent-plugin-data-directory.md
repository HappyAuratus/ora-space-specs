---
status: approved
---

# Agent 插件在 Desktop 启动时注入 `ORA_PLUGIN_DATA_DIR` 并仅对该目录授予 Deno 写权限

Desktop 启动 Agent 插件前，宿主通过 `PluginDataDirectories::ensure` 创建或确认该插件的自有数据目录（`<data-dir>/plugins/data/<namespace>/<name>/`），向插件进程注入环境变量 `ORA_PLUGIN_DATA_DIR=<该目录的绝对路径>`，并**仅对该目录**追加 `DenoPermission::AllowWrite`。这一变更只面向 Desktop 宿主的 Agent 插件：Workbench 等其他插件类型维持原权限集合不变，Node 宿主本次关闭该能力，不追加该写权限并从最终进程环境排除 `ORA_PLUGIN_DATA_DIR`。

本 ADR 当前状态为 `approved`，已按评审反馈收敛边界与不变量，并在镜像目录 [Agent 插件数据目录核心测试用例](../../../../test-cases/desktop/plugin/agent/data-directory.md) 补充了对应的核心验证义务（待实现 PR 合并后登记代表性证据并推进为 `implemented`）。

- **涉及**：`ora-plugin-lifecycle`（`PluginLifecycleConfig`、`launch.rs`、`permissions.rs`、`runtime.rs`）、`ora-plugin-runtime`（进程环境清理）、Desktop 宿主装配（`crates/backend/src/plugin.rs`）、Node 宿主装配（`apps/ora-node/src/session/driver.rs`），以及需要落盘托管配置或流式队列的 Agent 插件。
- **兼容边界**：新 Desktop 配旧 Agent 插件完全兼容（旧插件忽略新增的 `ORA_PLUGIN_DATA_DIR` 与目录写权限）；新 Agent 插件若在旧 Desktop 或 Node 上运行，会观察到 `ORA_PLUGIN_DATA_DIR` 缺失，由插件按自身契约决定退化或报错，宿主不提供隐式回退路径。无持久化格式变更，不涉及数据迁移。
- **不涉及**：收紧 Agent 插件既有权限集合（`--allow-run` / `--allow-read` / `--allow-env` / `--allow-net`）、改动 `ora/storage/*` 协议与字节上限、改动 Workbench 或其他非 Agent 插件权限，以及补齐全品类 `desktop/plugin/lifecycle` 根决策。

## 背景

Agent 插件在驱动子 CLI 进程时，存在两类 `ora/storage/*` 无法满足的落盘需求：

1. **向子 CLI 透传隔离配置目录绝对路径**：例如为子 CLI 设置配置目录环境变量，并直接在该目录维护托管配置文件与同步后的凭据副本；`ora/storage/*` 只暴露逻辑相对路径，不暴露宿主机绝对路径。
2. **流式追加与超限文件写入**：例如离线遥测或事件队列的按行追加与滚动裁剪；`ora/storage/*` 每次写入都经 Base64 JSON-RPC 整文件覆盖，且受单文件字节上限（`MAX_STORAGE_FILE_BYTES`）约束。

与此同时，Desktop 的 `crates/plugin-lifecycle/src/permissions.rs` 中 `agent_permissions()` 当前仅授予 `--allow-run`、`--allow-read`、`--allow-env`、`--allow-net`，未授予 `--allow-write`（尽管 `DenoPermission::AllowWrite(PathBuf)` 与 `--allow-write=<canonical>` 渲染逻辑已存在）。在 `--no-prompt` 下，Agent 插件自身的 Deno 代码即使尝试写自有数据目录或系统临时目录也会直接报 `PermissionDenied`。

## 继承与修改

本决策挂在已实现的 [Agent 插件发现契约根决策](0-discovery-contract.md) 下，补充 Agent 插件的进程启动数据目录与写权限契约；不修改发现方法、缓存或兼容规则。与前序决策的关系如下：

| 前序决策 | 处理 | 当前规则 |
| --- | --- | --- |
| [Agent 插件发现契约](0-discovery-contract.md) | 继承，不变；补充启动环境与写权限边界 | `agent/discover` 与 `agent/list_models` 的发现、等待、缓存与兼容契约不变；本文仅补充 Agent 插件进程的数据目录路径透传与目录写权限 |
| [共享 Agent runtime](../../../node/agent-runtime/0-shared-agent-runtime-crate-hosted-by-node.md) | 继承，显式区分宿主边界 | Desktop 与 Node 继续共用 `ora-agent-runtime` 与 `ora-plugin-lifecycle`，但数据目录透传与写权限仅在 Desktop 启用，Node 不注入（D4） |
| [插件日志根决策](../logging/0-host-owned-plugin-log.md) | 继承，不变 | 插件日志继续落在独立兄弟树 `<data-dir>/plugins/logs/<namespace>/<name>/`，不在 `ORA_PLUGIN_DATA_DIR` 和 `--allow-write` 覆盖范围内（D3） |
| [已知运行时值脱敏](../logging/20261120-redact-known-runtime-values.md) | 继承，不变 | `ORA_PLUGIN_DATA_DIR` 为本地目录路径，不属于敏感运行时值，不加入日志脱敏注册表（D5） |

## 决策

### D1：Desktop 启动 Agent 插件时注入 `ORA_PLUGIN_DATA_DIR` 并仅对该目录追加 `AllowWrite`

在 Desktop 宿主启动 `PluginContribution::Agent(_)` 进程时：

1. **启动前确保目录存在**：沿用 `PluginDataDirectories::ensure(&plugin_id)`，在构造启动请求前幂等创建 `<data-dir>/plugins/data/<namespace>/<name>/` 及其 `downloads/` 子目录；创建失败则按既有启动失败路径终止启动。
2. **仅对该目录追加写权限**：在 Agent 插件既有权限集合（`--allow-run`、`--allow-read`、`--allow-env`、`--allow-net`）之外，仅追加一条 `DenoPermission::AllowWrite(data_dir)`，经 `to_flag()` 规范化后渲染为 `--allow-write=<canonical-data-dir>`。若规范化路径包含逗号 `,`，按 Deno CLI 权限列表语法转义为双逗号 `,,`，确保含逗号的现有用户主目录仍作为单个目录权限生效且不会拆分成前缀路径泄漏权限；该转义行为依赖 Desktop 打包的 Deno 版本（升级 Deno 前必须重跑含逗号路径的进程级用例，若新版本拒绝该语法则属于失败关闭、不会放宽权限）。若路径无法规范化，启动直接失败，不降级为无路径限制的 `--allow-write`。
3. **环境变量注入与优先级**：从 Deno 写权限所用的同一规范化目录派生 `ORA_PLUGIN_DATA_DIR=<plugin-data-dir>`，避免将经过符号链接的路径别名交给插件（实测 Deno 2.9.5 仅授权真实目录时，经指向同一目录的符号链接路径写入会被拒绝）。Windows 上的变量值使用不带 `\\?\` 扩展路径前缀的普通绝对路径，并在进程级用例中直接用该变量值写入验证。若环境提供者（`ChildProcessEnvironmentProvider`）或宿主继承环境中存在同名键 `ORA_PLUGIN_DATA_DIR`（含大小写变体），宿主注入值必须覆盖它，确保落盘位置由宿主单一决定。
4. **严格按插件类型隔离**：
   - `PluginContribution::Agent(_)`（Desktop 宿主）：注入 `ORA_PLUGIN_DATA_DIR` 并追加 `DenoPermission::AllowWrite(data_dir)`。
   - `PluginContribution::Workbench(_)`：维持零 Deno 权限、不注入进程环境变量并从最终进程环境排除宿主继承的 `ORA_PLUGIN_DATA_DIR`，仍仅通过 `ora/storage/*` 访问自身数据目录。
   - `Webview`、`Skill`、`Mcp`、`Hook`、`Workflow`：无插件进程，不受影响。

### D2：如实定位——该写权限不是安全边界，而是规范落盘位置

Agent 插件为了拉起并驱动外部 Agent CLI，原本就持有 `--allow-run`（以及 `--allow-read`、`--allow-env`、`--allow-net`），其整体权限大致与宿主进程相同：插件拉起任意子进程即可读写磁盘任意路径，因此“不给 Deno 进程 `--allow-write`”原本就不构成安全边界。

本决策追加 `--allow-write=<canonical-data-dir>` 的目的，是**为 Agent 插件的 Deno 代码规定一个明确、可预期、可随插件卸载统一清理的落盘根目录**，避免插件绕道借子进程写磁盘，也减少插件自身 Deno 代码误写数据目录之外文件的风险。本决策不宣称该标志提供了沙箱安全隔离；收紧 Agent 插件整体权限属于独立议题，不在本决策范围。

### D3：目录内归属、与 `ora/storage/*` 的关系及升级/卸载生命周期

`<data-dir>/plugins/data/<namespace>/<name>/` 同时服务于宿主的 `ora/storage/*` 处理器、宿主下载落地以及 Agent 插件经 `ORA_PLUGIN_DATA_DIR` 的直接文件操作。必须明确以下归属与生命周期规则：

- **不受 `ora/storage/*` 字节上限约束**：Agent 插件通过 `ORA_PLUGIN_DATA_DIR` 直接读写的文件绕开 JSON-RPC 存储处理器，不受 `MAX_STORAGE_FILE_BYTES` 单文件上限限制；但通过 `ora/storage/*` 访问时仍遵守既有上限与路径校验。注意 `Deno.link` 要求源路径与目标路径均具备写权限，因此源文件位于自有数据目录之外时（即使在同一卷上）创建硬链接仍会被 Deno 拒绝（`NotCapable`），插件需按自身契约处理失败（例如回退到复制同步）。
- **目录内归属划分**：

| 路径 | 写入方 | 删除/清理方 | 约束说明 |
| --- | --- | --- | --- |
| `downloads/` | 宿主（启动前由 `PluginDataDirectories::ensure` 预创建，surface 层写入） | 宿主（及整目录卸载清理） | 插件仅只读消费，不得将其用作插件私有工作目录，不得写入、覆盖或删除宿主下载文件 |
| `web-profile/`（若存在） | 宿主独占 | 宿主（及整目录卸载清理） | 宿主保留目录（`ora/storage/*` 已隐藏并拒绝访问），插件不得读写或删除 |
| 数据目录下其余路径 | Agent 插件 | Agent 插件（及整目录卸载清理） | 归插件自由维护，建议按用途组织在自有子目录或文件中，避免与 `downloads/`、`web-profile/` 重名 |
| 兄弟树 `plugins/logs/<namespace>/<name>/` | 宿主日志 sink 独占 | 宿主（日志清理/卸载） | 不在 `ORA_PLUGIN_DATA_DIR` 之下，也不在 `--allow-write` 覆盖范围内 |

- **升级保留**：数据目录按插件身份 `<namespace>/<name>` 建路径、不含版本号；插件升级时整个数据目录完整保留。
- **卸载清理**：沿用 `PluginLifecycle` 的 `PluginDataDisposition` 契约。选择 `Delete` 时，宿主在同卷暂存整个 `<data-dir>/plugins/data/<namespace>/<name>/` 数据目录树（包括 `downloads/` 与插件自写文件）；暂存失败时尝试回滚，并报告回滚失败。卸载提交后原数据路径消失，暂存树清理失败时登记重试，仍报告卸载成功。选择 `Retain` 时保留整个数据目录树。

### D4：Node 宿主本次关闭能力，不追加写权限并排除 `ORA_PLUGIN_DATA_DIR`

Desktop（`crates/backend/src/plugin.rs`）与 Node（`apps/ora-node/src/session/driver.rs`）都经 `PluginLifecycle::open` 与 `DenoPluginRuntimeLauncher` 启动 Agent 插件，但两者的运行与隔离模型本质不同：

- Desktop 是单用户持久化宿主，`PluginLifecycleConfig.data_directory` 归当前用户读写，插件数据跨会话持久保存。
- Node 的 `SessionWorkload::Separate` 模式以 root + owner-private umask 管理 `config.home_directory`，其下的 `plugins/data/<namespace>/<name>/` 对实际运行插件的 workload 用户**不可读也不可写**；每个会话通过 `PackageViewLauncher` 与 `SessionEnvironment::with_home` 运行在只读 `package/` 视图与按会话销毁的 `home/` 目录中，不存在跨会话持久化的插件数据目录语义。

若在 `PluginLifecycle` 中无条件把 `config.home_directory/plugins/data/<namespace>/<name>/` 注入给所有宿主，Node `Separate` 模式下的 Agent 插件将拿到一个 workload 用户无法写入的 root 私有路径（运行时报 `EACCES`），且破坏多会话隔离。此外，`ora-plugin-runtime` 启动子进程时会继承宿主环境（此前仅移除 `ORA_SKILL_` 前缀），若启动宿主的环境中已经预设了 `ORA_PLUGIN_DATA_DIR`，仅跳过注入仍会导致 Node 插件误读到该变量。

因此本决策明确：**仅 Desktop 宿主的 Agent 插件启用数据目录透传与受限写权限**。宿主能力由 `PluginLifecycleConfig` 或启动配置显式表达。能力关闭时，启动配置不追加 `DenoPermission::AllowWrite`，并从最终插件进程环境中显式排除 `ORA_PLUGIN_DATA_DIR`（包括宿主继承环境和环境提供者中的同名键）。

### D5：日志脱敏边界

`ORA_PLUGIN_DATA_DIR` 是本地数据目录路径，不属于凭据或令牌。继承 [已知运行时值脱敏](../logging/20261120-redact-known-runtime-values.md)，不将其注册进日志脱敏匹配器。

## 不变量

1. Desktop 启动 Agent 插件前，`<data-dir>/plugins/data/<namespace>/<name>/` 已存在，且 `ORA_PLUGIN_DATA_DIR` 与 `--allow-write` 从同一个规范化目录派生（Windows 上变量值不含 `\\?\` 扩展前缀）；即使数据根经过符号链接，插件直接按变量值写入仍能成功。
2. Desktop 为 Agent 插件渲染的 Deno 写权限标志仅覆盖该插件自身数据目录（`--allow-write=<canonical-data-dir>`）；插件 Deno 代码向该目录之外写入文件仍被 Deno 拒绝（`NotCapable` / `PermissionDenied`）。
3. 宿主注入的 `ORA_PLUGIN_DATA_DIR` 优先于环境提供者及宿主继承环境中的同名键；含逗号的数据目录路径通过双逗号 `,,` 转义为单个权限项（不因逗号拆分泄漏前缀目录写权限），若规范化失败则启动必须失败而不得退化为无路径限制的 `--allow-write`。
4. 非 Agent 插件（包括 Workbench 及所有无进程类型）不获得任何 `--allow-write` 标志，且最终进程环境中不含 `ORA_PLUGIN_DATA_DIR`。
5. Node 宿主启动 Agent 插件时不追加 `DenoPermission::AllowWrite`，并从最终进程环境排除 `ORA_PLUGIN_DATA_DIR`（包括宿主继承环境和环境提供者中的同名键）。
6. `downloads/` 与 `web-profile/` 归宿主写入/拥有；插件日志位于兄弟树 `plugins/logs/`，不被本写权限覆盖。
7. 插件升级时数据目录保留；卸载选择 `Delete` 时，同卷暂存整个 `<data-dir>/plugins/data/<namespace>/<name>/` 目录树（含插件自写文件），卸载提交后原数据路径消失，暂存树清理失败时登记重试。

## 为什么不是这些替代方案

| 替代方案 | 潜在优势 | 否决理由 |
| --- | --- | --- |
| 仅扩展 `ora/storage/info` 返回绝对路径，不给 `--allow-write`，插件经 `ora/storage/write` 写入 | 插件 Deno 进程表面保持无 `--allow-write` | 换不来真正安全隔离（Agent 插件已有 `--allow-run`，子进程本来就能写任意路径）；且无法流式追加大队列文件，受 `MAX_STORAGE_FILE_BYTES` 与 Base64 RPC 限制 |
| 不改 Desktop，插件自行把托管配置和队列写进系统临时目录 | 零改动 Desktop | 无 `--allow-write` 时 Deno 在 `--no-prompt` 下写系统临时目录同样报 `PermissionDenied`；且系统临时目录不随插件卸载清理，前提不成立 |
| Desktop 与 Node 均无条件注入 `<data-dir>/plugins/data/<namespace>/<name>/` | 两端启动逻辑无分支 | Node `Separate` 模式下 `config.home_directory` 对 workload 用户不可读写，直接导致 `EACCES` 并破坏按会话隔离模型（违反不变量 5） |
| 给 Agent 插件授予无路径限制的 `--allow-write` | 无需规范化路径，也无需转义逗号 | 失去规定落盘根目录的约束，插件代码误写目录外文件无提示，且卸载时无法保证清理干净（违反不变量 2） |

## 风险

- **目录内宿主机与插件并发写冲突**：`downloads/` 与插件自写文件共用同一根目录，宿主无法用文件系统权限在单用户 Desktop 上强制阻止插件误删 `downloads/`；依赖 D3 的清晰归属约定与插件自觉隔离自有子目录。
- **路径别名与 Windows 路径边界**：实测 Deno 2.9.5 仅授权规范化真实目录时，经符号链接别名写入会被拒绝；而 `std::fs::canonicalize` 在 Windows 上返回 `\\?\` 前缀路径，直接透传给外部子 CLI 可能引发兼容性问题。实现时必须从同一规范化目录派生 `--allow-write=` 与 `ORA_PLUGIN_DATA_DIR`（Windows 上变量值去掉 `\\?\` 前缀），并在跨平台与符号链接测试中直接按变量值写入验证。
- **跨目录硬链接权限边界**：`Deno.link` 要求源路径与目标路径均具备写权限，从用户配置目录（位于数据目录之外）向 `ORA_PLUGIN_DATA_DIR` 创建硬链接即使在同一卷上也会报 `NotCapable`；插件必须按自身契约处理失败（例如回退到复制同步）。
- **含逗号的数据目录路径**：若未将路径中的逗号转义为 `,,`，Deno 会按逗号拆分权限列表并意外放行逗号前的前缀目录；实现时必须使用 `,,` 转义并在进程级测试中验证目标目录可写、前缀目录与外部目录均被拒绝。该行为依赖 Desktop 打包的 Deno 版本（实测 Desktop 锁定的 Deno 2.9.5 有效，而 Deno 2.9.8 报 `Empty path is not allowed` 导致启动失败，属于失败关闭、不会放宽权限），因此升级 Deno 前必须重跑含逗号路径的进程级用例。

## 本决策未解决的问题

- **Node 按会话提供临时插件数据目录**：若未来需要在 Node 的 `Separate` 模式下为 Agent 插件提供 per-session 可写目录（例如置于会话 `home/` 下并随会话销毁），应另立 ADR 明确路径、生命周期与回收语义。
- **收紧 Agent 插件整体进程权限**：包括限制 `--allow-run` 范围或改由宿主代理外部 CLI，需要独立的运行时安全架构决策，不在本文范围。
- **插件自有数据目录的磁盘配额与自动清理**：直接写入绕开 `ora/storage/*` 单文件上限后，若未来需要对单个插件的目录总大小实施限额或告警，由后续存储治理 ADR 决定。
- **`desktop/plugin/lifecycle` 全品类根决策**：统一记录各类插件的启动、权限与存储总契约，作为独立工作另行补齐。

## 落地顺序

1. **运行 1（本 ADR 评审与核心用例）**：本 ADR 已按评审反馈收敛为 `approved`，并在 [Agent 插件数据目录核心测试用例](../../../../test-cases/desktop/plugin/agent/data-directory.md) 补充覆盖以下 4 项核心验证义务的用例（证据先标 `Missing`）：
   - `ORA_PLUGIN_DATA_DIR` 与 `--allow-write` 从同一规范化目录派生（覆盖符号链接数据根与 Windows 普通路径格式），插件直接用变量值写入成功；
   - 写权限仅覆盖该数据目录，目录外写入仍被 Deno 拒绝；
   - 非 Agent 插件及关闭能力的 Node 宿主不获得写权限，且从最终进程环境排除继承与提供者中的 `ORA_PLUGIN_DATA_DIR`；
   - 插件卸载（`Delete` 模式）提交后原数据路径消失、插件自写文件随同卷暂存树清理（清理失败登记重试），`Retain` 与升级完整保留。
2. **运行 2（Desktop 实现）**：在 `ora-space/desktop` 实现 `PluginLifecycleConfig` 显式开关（Desktop 启用、Node 关闭）、`ORA_PLUGIN_DATA_DIR` 注入与关闭时环境排除、以及 `DenoPermission::AllowWrite(data_dir)` 追加，补齐单元与进程级集成测试。
3. **运行 3（落地同步）**：Desktop PR 合并后，将本 ADR 标记为 `implemented`，按最终实现精简正文并在 `test-cases/desktop/plugin/agent/data-directory.md` 登记代表性测试证据。

本阶段完成后，Desktop 上的 Agent 插件可在自有数据目录内直接落盘，并向子 CLI 透传 `ORA_PLUGIN_DATA_DIR`。`Deno.link` 要求源路径和目标路径均有写权限；源文件位于自有数据目录之外时，即使在同一卷上，插件也需要按自身契约处理硬链接失败，例如回退到复制同步。Workbench 等非 Agent 插件与 Node 宿主行为保持不变。
