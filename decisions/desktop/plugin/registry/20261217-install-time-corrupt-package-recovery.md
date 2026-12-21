---
status: implemented
---

# 插件安装恢复隔离已确认的坏包，并按版本撤销失败提交

> 历史决策：D6 和不变量 6 的全局变更串行边界已由[完整标识集合互斥决策](20261218-plugin-mutation-admission.md)修改。

Desktop 使用同一套包校验区分可用、确定无效、版本不支持与暂时不可读。重装在新包下载并校验通过后，隔离已确认损坏且阻挡安装或发现的存量版本。有效目标已存在时可直接隔离遮蔽它的坏版本并复用目标，恢复流程保留暂时不可读或 `resolver` 不受支持的包。新装提交后的失败按本次写入的版本撤销。卸载在安装快照和 Skill 投影收敛后通知订阅方。

当前状态为 `implemented`，覆盖插件安装存储、生命周期及集合包对账与卸载。核心用例逐项记录直接证据及其覆盖范围。现有安装树和所有权日志无需迁移。安装、更新和导入解析配置的数据根用于文件系统包含及原子移动检查，返回的包路径、版本凭据及路径诊断沿用配置根的原始表示，兼容符号链接与 Windows 短路径。恢复由显式安装或卸载触发，宿主启动只清扫已隔离目录。

## 继承与修改

| 前序决策 | 本文影响 |
| --- | --- |
| [插件清单根决策](../manifest/0-versioned-dual-form-manifest.md) D1 | 继承 `resolver` 表达宿主兼容性的语义。发现与安装期把不受支持的 `resolver` 归为版本不支持，不归入确定损坏。 |
| [安装期包内清单校验](20260922-install-time-package-validation.md) D1–D6、D7、D8 | 继承包内校验、身份一致性和 staging 提交。修改 D7 的短路条件，保留有效同版本的 `AlreadyInstalled`，处理阻挡安装的存量坏包，补齐 D8 留出的恢复边界。 |
| [包含子项的插件展示来源插件](20261216-contained-item-source-presentation.md) | 继承来源展示与所有权标签语义。 |
| [不可读包的 Skill 可用性](../category/skill/20261211-unknown-availability-for-unreadable-packages.md) | 继承不可读时保留投影和数据的边界，复用该证据区分。 |
| [集合包安装事务回滚](../extension-pack/20260916-pack-install-transactional-rollback.md) D2、不变量 3 | 修改回滚粒度，在同一卸载生命周期中撤销本次版本，包括已提交但尚未入快照的成员及已经完成安装收尾的前序成员。继承逆序、首错停止和残余记账。 |
| [Pack 安装对 skipped 市场 Workflow 成员补导入](../category/workflow/20261216-pack-skipped-workflow-reimport.md) D1、不变量 8 | 继承集合包安装完成后的工作流文档读取失败只报错、不回滚已安装 Pack、成员与所有权登记的边界；本决策 D4 的工作流文档读取失败回滚仅限单插件安装与本地导入。 |
| [集合包重启对账](../extension-pack/20260916-pack-restart-reconciliation.md) D1 | 三个确定状态保持封闭。证据不可读或命中 `UnsupportedResolver` 时不映射到 `Missing`，对账保持只读。 |
| [集合包卸载所有权](../extension-pack/20260916-pack-uninstall-ownership.md) D1、不变量 4 | 收紧 `already_missing` 的证据要求，释放关系前刷新快照并清理 Skill 投影，完成后通知。该分支继续遵守对包目录零文件操作的约束。 |

## 决策

### D1 发现与安装共享包校验及四类证据

| 证据 | 含义 |
| --- | --- |
| 安装根或版本目录不存在（含版本目录已清空的空 `<ns>/<name>` 目录），或验证确认必要条目缺失、类型错误、清单无效或路径与身份不符 | 可以判定缺失或确定无效。 |
| 清单 `resolver` 高于或不属于当前宿主支持范围（`UnsupportedResolver`） | 版本不支持。自动发现及 D2 恢复保留该目录；显式卸载与更新的正常清退分别遵循 D3 和 D5。 |
| 文件系统操作返回非 `NotFound` 的 I/O 错误 | 暂时无法判定。保留原始类别，包括根目录、条目、清单及内容校验阶段的错误。 |
| 完成目录身份、清单及内容校验 | 版本有效。 |

读取 `assets/`、读取 `SKILL.md`、解析 Hook 可执行文件路径和检查元数据时，都保留权限拒绝或共享冲突等 I/O 证据。发现层的 `InvalidManifest` 只表达确定无效，不再混入 `UnsupportedResolver` 或 I/O 错误。

不可读与 `UnsupportedResolver` 均向调用方返回独立的公开错误码与可本地化说明，不再落入笼统内部错误。遇到不可读时，受保护的集合包卸载规划与安装恢复返回可重试错误，保留目录、日志关系及 Skill 投影，确保文件短暂被占用后仍可按原版本恢复。

### D2 重装在下载校验后、提交前，仅隔离已确认阻挡的坏版本

安装器以 D1 的同一口径检查已存在的目标版本和会遮蔽目标的更高版本。需要提交新包时，隔离动作放在**新包下载/解压并完成包内校验通过之后、原子提交目标目录之前**执行，确保下载或校验失败时不提前改动安装树；复用已校验的存量目标时遵循以下规则：

- 有效同版本无遮挡时返回明确的 `AlreadyInstalled` 公开错误；集合包对完整成员维持幂等复用。若有效目标已存在且被确认坏的更高版本遮蔽，仅隔离该坏版本，不重复下载，复用原目标并完成快照和投影收尾；有效的中间版本也保留，由发现层选用。集合包保持既有成员所有权。
- 有效高版本保留，沿用已有的版本选择行为。
- 检查存量版本时命中 `UnsupportedResolver` 即失败并说明当前宿主版本不支持该清单格式，不移走目录。
- 检查存量版本时命中不可读，即返回独立的不可读公开错误，允许重试，不移走目录。
- 仅当目标版本或更高遮蔽版本**确定无效**时，才进入隔离；绝不清理非版本目录文件。

安装存储以同文件系统的原子重命名将坏版本移至 `<data>/plugins/.corrupt-staging/<unique-id>`。隔离区位于 `installed/` 之外。移动失败时停止安装，移动失败的源目录保持原样；若此前已成功隔离其他坏版本，它们继续留在隔离区。隔离后提交本身失败时，按原安装契约回收本次 staging，已确认损坏的隔离项不搬回 `installed/`，避免重试再次受阻。

提交成功后由安装存储尽力删除本次隔离项。Desktop 经 `PluginApi::open` 在开放变更入口前调用同一存储层清扫历史隔离项。清扫失败记录告警并保留该项供下次重试，安装结果按原提交结果报告。集合包安装失败反馈显示具体的本地化错误原因。

### D3 卸载按证据清理投影与快照，完成后发布事件

对账仍只针对日志成员。可判定时返回 `ExpectedAndPresent`、`VersionChanged` 或 `Missing`（空的 `<ns>/<name>` 目录归为缺失）。存在 D1 的不可读或 `UnsupportedResolver` 证据时不映射到 `Missing`，且不阻塞无关读取：

- `list_pack_installations` 保留并展示该成员及其账本版本，将对账结果显示为「无法判定」，并区分「暂时不可读」和「当前宿主版本不支持」的原因。其余成员正常展示。两类证据均不得映射到 `Missing`，也不改变 Skill 投影或日志关系。
- 集合包卸载规划仅在持有回收资格的成员（当前为 `managed_by_pack`，共享保护 ADR 落地后含 `adopted`）命中不可读或 `UnsupportedResolver` 时失败并附带成员 ID：不可读返回可重试错误；`UnsupportedResolver` 说明当前宿主版本不支持该清单格式且**不提示「重试」**（用户出口为升级 Desktop 或显式单插件卸载该成员）。`pre_existing` 成员在任何状态下都保留，其不可读或 `UnsupportedResolver` 不阻断集合包卸载。
- 满足所有权条件且已确认缺失或确定无效的成员才进入 `already_missing`。执行该分支时刷新安装快照（移除已缺失成员）并清理成员 Skill 投影，两项均成功后才释放对应日志行。任一步骤失败时保留该成员关系并停止本次卸载，供重试继续处理。成功时在释放关系后发布 `plugin_status_changed`；若快照发生变化，即使后续步骤失败，也在投影清理尝试结束后发布事件。磁盘包目录由独立的显式卸载或 D2 恢复处理。

集合包卸载回收资格成立且确认为可回收的成员时，和显式单插件卸载一样移除整个 `<ns>/<name>` 目录；发现层选中的最高版本决定成员是否可读及支持，较低残留版本无需逐个判定。

显式单插件卸载以规范插件 ID 定位安装根，不受 D1 不可读判定与 `UnsupportedResolver` 判定阻断（为长期不可读或版本不支持的包保留人工退出路径），且不强依赖内存快照命中：

- 无论内存快照是否命中，若确认 `<ns>/<name>` 根目录为 `NotFound` 或已为空目录，视为包目录已移除（不返回 `UninstallStaging`），继续按 `data_disposition` 处理私有数据/日志、更新内存快照并清理残留 Skill 投影。
- 若磁盘仍有包目录，在卸载前先处理同 ID 的待停止句柄（见 D5），再按 `data_disposition` 走现有卸载链。
- 刷新快照不得在持有该插件 `operation` 锁期间调用全量 `scan_plugins`（防止与 `scan_plugins` 逐项加锁自锁），应在释放 `operation` 锁后扫描，或在持锁期间仅更新当前插件的局部快照。
- `plugin_status_changed` 在 Skill 投影清理尝试完成后发布；即使 Skill 清理返回错误，因包目录或快照已变化，仍须在返回错误前发布该事件，避免其他窗口停留在旧的已安装列表。

### D4 安装失败只撤销本次版本

集合包安装、单个市场安装和本地 `.orax` 导入在版本目录提交后立即登记该版本，覆盖 `finalize_new_install` 以及单插件安装/本地导入在提交后、发布成功快照前读取贡献工作流文档的失败，避免返回错误却留下已装包导致重试命中 `AlreadyInstalled`。

撤销按指定版本调用同一卸载生命周期，顺序为处理同 ID 待停止句柄并关闭或停止该版本的资源、原子移出版本目录、更新快照（遵守 D3 的锁序约束）、清理或恢复 Skill 投影、发布 `plugin_status_changed`。回滚途中抑制该成员的提前通知。尚未进入快照的版本依然可以按路径撤销。

仅当安装前插件安装根和私有数据及日志目录均不存在，且撤销后没有存活版本时，才清理本次创建的空根，并按 `Delete` 处置本次数据和日志。其余情况采用 `Retain`。存在存活版本时按回滚后扫描结果恢复其 Skill 投影；存活版本的证据暂时不可读或版本不支持时，保留回滚前的 Skill 投影，等待后续发现。例如已有 1.0.0 时导入 1.1.0 失败，回滚只撤销 1.1.0，并恢复 1.0.0 的快照与投影。

集合包继续按创建逆序撤销，首个回滚失败即停，按现有规则记录仍安装的残余成员，保留原始失败及回滚错误。集合包安装和安装回滚沿用既有 Hook 边界。

### D5 更新与扫描独立收敛，待停止句柄可真实重试

`update` 已提交的版本切换保持生效，不回滚。用户显式更新成功提交目标版本后，更低版本（含不可读或 `resolver` 不受支持的版本）可按正常更新流程清退。旧版本清理失败时记录带插件身份的告警并继续完成安装收尾；若其他步骤成功，更新返回成功，上层继续 Hook `init`。Skill 投影同步失败仍刷新快照，再按原契约报告该失败。

扫描停止已移除或无效插件的运行实例失败时，照常更新安装快照并记录告警。生命周期按运行实例独立保存待停止句柄，从活动管理状态中移出旧实例，每次扫描开始以及卸载/回滚同 ID 插件前均尝试清理：

- 运行时停止与宿主子进程清理（`DenoPluginRuntime::stop` 与 `PluginProcessHost::kill_all`）必须支持**按次真实重试**，不得永久缓存第一次失败结果或永久锁死失败标记；已确认退出的子进程移出跟踪集合，仅在确认主进程与所有宿主派生子进程树全部退出后返回成功并移出待停止列表。
- 卸载或回滚同 ID 插件时，若该 ID 仍有未退出的待停止句柄且重试仍失败，返回错误并中止删除目录或日志，防止旧进程继续占用文件。
- 同一插件 ID 的重新安装建立独立实例，旧实例的停止结果仅影响其自己的待停止记录。

### D6 公开变更入口串行

`Plugins` 层的一把变更锁覆盖单插件安装、更新、导入和卸载，集合包安装和卸载，以及 `initialize_hook`。锁覆盖计划、挂起、执行、恢复及其中的 Hook 调用。并发请求立即返回 `plugin_operation_busy`，释放后可重试；前端展示明确的本地化忙碌提示（在细粒度锁事项落地前替代原按插件 ID 并发的交互预期）。持锁公开入口调用内部执行路径，内部路径沿用调用方的锁保护。这样并发操作无法在当前变更写入日志或恢复资源之前插入。

## 为什么选择这些边界

| 替代方案 | 取舍 |
| --- | --- |
| 看到目录就拒绝安装 | 规则简单，已确认损坏的存量目录会让插件长期无法重装。 |
| 发现失败（含不可读或 `UnsupportedResolver`）即隔离 | 可以覆盖更多异常目录，但会因杀软占用降级有效版本，或让旧版宿主误删新版包。 |
| 下载前先隔离旧坏包 | 实现略直白，但下载或校验失败会提前破坏原安装树状态。 |
| 缓存首次 `stop()` 失败结果 | 实现简单，但后续 `scan` 永远拿到同一个错误，待停止列表无法清空。 |
| 安装回滚复用整插件删除 | 复用入口方便，可能移除早前安装版本和用户数据。指定版本的卸载链保留已有资产并统一刷新投影。 |
| 先发事件，再维护投影 | 事件发布较早，收到通知的窗口可能立即重读到旧行。 |
| 变更冲突时排队 | 调用方省去立即重试，长时间 Hook 会让后续操作无明确开始时间。立即返回让冲突可见。 |

## 不变量

1. 自动发现、安装恢复与集合包对账保留暂时无法读取或 `resolver` 不受支持的版本及其投影、日志；显式单插件卸载和正常更新清退遵循 D3、D5。持有回收资格的成员不可读（返回可重试错误）或 `resolver` 不受支持（返回版本不支持错误且不提示重试）时均阻断集合包卸载，`pre_existing` 成员不阻断。
2. 恢复仅隔离已证明无效且阻挡此次安装或发现的版本；新包必须下载并校验通过，复用的有效目标则须先完成存量校验。启动清扫只处理隔离区中的历史项。
3. `already_missing` 只刷新快照、更新 Skill 投影和所有权日志，成员的磁盘包保持原状。
4. 安装回滚只影响本次提交的版本，已有版本和历史私有数据受保护；收尾失败，以及单插件安装与本地导入提交后、发布成功快照前的工作流文档读取失败，均触发回滚。回滚成功后不留下本次安装的半成品；失败时保留原始错误与回滚错误，集合包按实际仍安装的版本记录残余成员。集合包安装完成后的工作流文档读取失败仍按 [20261216-pack-skipped-workflow-reimport.md](../category/workflow/20261216-pack-skipped-workflow-reimport.md) D1 与不变量 8 处理。
5. 卸载和回滚的状态通知在相应投影清理尝试后发出，即使投影清理失败也不漏发。待停止的旧实例支持真实重试并与同 ID 新实例独立。
6. 所有公开变更在同一串行边界内执行，竞争请求在执行副作用之前收到 `plugin_operation_busy` 并向用户展示本地化提示。

## 核心测试用例

- 集合包卸载（[`pack-uninstall.md`](../../../../test-cases/desktop/plugin/extension-pack/pack-uninstall.md)）：
  - [An already-missing managed member is reconciled before notification](../../../../test-cases/desktop/plugin/extension-pack/pack-uninstall.md#an-already-missing-managed-member-is-reconciled-before-notification)
  - [An unreadable or unsupported-resolver managed member blocks uninstall planning without cleanup](../../../../test-cases/desktop/plugin/extension-pack/pack-uninstall.md#an-unreadable-or-unsupported-resolver-managed-member-blocks-uninstall-planning-without-cleanup)
  - [Explicit uninstall clears orphaned skills before notification](../../../../test-cases/desktop/plugin/extension-pack/pack-uninstall.md#explicit-uninstall-clears-orphaned-skills-before-notification)
- 安装版本级回滚（[`pack-rollback.md`](../../../../test-cases/desktop/plugin/extension-pack/pack-rollback.md)）：
  - [Rollback retracts the committed version and restores the surviving projection](../../../../test-cases/desktop/plugin/extension-pack/pack-rollback.md#rollback-retracts-the-committed-version-and-restores-the-surviving-projection)
- 集合包对账（[`pack-reconciliation.md`](../../../../test-cases/desktop/plugin/extension-pack/pack-reconciliation.md)）：
  - [Reconciliation distinguishes absent or invalid from unreadable and unsupported-resolver](../../../../test-cases/desktop/plugin/extension-pack/pack-reconciliation.md#reconciliation-distinguishes-absent-or-invalid-from-unreadable-and-unsupported-resolver)
- 安装期恢复、更新收敛、待停止句柄重试与并发锁（[`install-time-package-validation.md`](../../../../test-cases/desktop/plugin/registry/install-time-package-validation.md)）：
  - [Reinstall quarantines only proven corrupt blocking versions](../../../../test-cases/desktop/plugin/registry/install-time-package-validation.md#reinstall-quarantines-only-proven-corrupt-blocking-versions)
  - [Failed recovery can be retried and startup sweeps only quarantine](../../../../test-cases/desktop/plugin/registry/install-time-package-validation.md#failed-recovery-can-be-retried-and-startup-sweeps-only-quarantine)
  - [Update converges after cleanup or projection failures](../../../../test-cases/desktop/plugin/registry/install-time-package-validation.md#update-converges-after-cleanup-or-projection-failures)
  - [A scan retries stopped runtimes independently of a reinstall](../../../../test-cases/desktop/plugin/registry/install-time-package-validation.md#a-scan-retries-stopped-runtimes-independently-of-a-reinstall)
  - [Plugin mutations reject concurrent entry before side effects](../../../../test-cases/desktop/plugin/registry/install-time-package-validation.md#plugin-mutations-reject-concurrent-entry-before-side-effects)

## 验收范围

现有的安装期校验、集合包卸载、回滚、对账核心用例继续作为对应行为的入口。上述新增用例覆盖坏版本在提交前隔离与重试、`UnsupportedResolver` 与非 `NotFound` I/O 错误、`already_missing` 的快照/投影/磁盘边界、快照命中但目录已缺失的显式卸载、版本级回滚顺序（含单插件安装/本地导入提交后读取工作流文档失败，以及集合包不回滚边界）、更新与扫描的部分失败、真实 `DenoPluginRuntime` / `PluginProcessHost` 的待停止句柄重试与同 ID 卸载前置清理，以及并发入口、Hook 与前端忙碌提示的锁范围。全量 Skill 投影差集清理、细粒度锁、Windows 重命名退避和卸载弹窗计划重新获取分别由各自事项承接。
