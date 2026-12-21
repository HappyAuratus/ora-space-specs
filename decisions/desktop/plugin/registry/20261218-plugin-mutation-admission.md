---
status: implemented
---

# 插件与集合包变更按完整标识集合互斥

Desktop 将安装恢复决策中的全局变更锁细化为 `Plugins` 层的标识集合互斥。仅涉及相同插件、相同集合包或共享成员的竞争请求返回 `plugin_operation_busy`，无交集的变更可以并行。集合包操作持有全部相关标识直至所有权日志提交、运行时资源恢复及响应收尾。前端使用相同的冲突范围限制用户操作。

本决策覆盖 Desktop 插件安装、更新、导入、卸载、启停、Hook 初始化及集合包安装和卸载。现有磁盘布局、日志数据与公开错误码无需迁移。集合包共享成员引用保护和 `adopted` 移交的业务规则由[集合包共享成员卸载决策](../extension-pack/20261217-pack-uninstall-shared-protection-and-optional-removal.md)定义，本决策提供其并发隔离边界。

## 继承与修改

| 前序决策 | 本文影响 |
| --- | --- |
| [插件安装恢复](20261217-install-time-corrupt-package-recovery.md) D6、 不变量 6 | 修改串行边界为标识集合有交集的操作；保留竞争立即返回 `plugin_operation_busy`、用户可重试、外层持锁入口与无锁内部执行，以及 plan → suspend → execute → resume 与 Hook 调用全程受保护。 |
| [安装期包内清单校验](20260922-install-time-package-validation.md) D4、不变量 3 | 修改共享缓存清扫边界。每次安装在收尾时清理自己的归档。同一 profile 仅在无在途安装时清扫历史归档和空命名空间目录，索引及下载中的 `.tmp` 文件不受影响。 |
| [集合包根决策](../extension-pack/0-extension-pack.md) | 继承集合包身份独立于成员、安装成员的声明顺序及所有权记录语义。 |
| [集合包安装所有权](../extension-pack/20260916-pack-installation-ownership.md)、[卸载所有权](../extension-pack/20260916-pack-uninstall-ownership.md) | 继承日志来源和成员处理顺序。锁边界覆盖全部成员及集合包标识。 |
| [集合包共享成员卸载决策](../extension-pack/20261217-pack-uninstall-shared-protection-and-optional-removal.md) | 继承共享引用保护、可选移除、计划确认快照和移交事务；完整集合准入保障锁内重算与跨 Pack 日志协调。 |

## D1 一个变更一次性取得完整标识集合

每个公开单插件变更以规范化的 `namespace/identifier` 为 key。集合包安装使用解析出的本次实际清单的集合包自身 ID 和所有声明成员 ID，包括已经安装而跳过的成员及不适用成员。后续安装沿用这一份清单，即使市场索引同时变化也不会换用另一份成员集合。导入先在临时位置解压和验证，再依据该已验证包的实际本地身份取得锁，提交使用同一暂存包。

集合包卸载以其安装所有权日志中的集合包 ID 以及全部成员 ID 为 key，包括计划中的 `remove`、`preserve` 和 `already_missing`。先读取日志，按全局确定顺序对整个去重集合完成一次性准入；成功后重读日志，若出现未取得的成员则释放全部 key，并以新的完整集合重新准入一次。任一次准入遇到 busy，或重新准入后重读日志仍有未取得的成员，均立即返回 `plugin_operation_busy`。在覆盖最新成员集合后才计算卸载计划和挂起运行时。卸载内部执行可重新计算覆盖集合中的计划，实际执行的计划须通过共享成员卸载决策规定的用户确认校验。回收前必须挂起实际要移除的全部成员中尚未挂起的 Agent，范围包括 `remove` 和经校验可按用户选择一并移除的 `force_remove_member_ids`，并在收尾时恢复本次挂起的 Agent。成员间相关共享引用检查和 `adopted` 移交事务必须在该边界内完成。

准入应当原子化，尝试过程不保留部分集合。任何一个 key 被占用则返回既有 busy 错误，所有已取得 key 在操作返回或失败清理完成后释放。互斥位于 `Plugins` 层，在 Installer 与 PluginLifecycle 的内部操作锁之外。内部回滚、Pack 成员处理或 Hook 调用沿用父变更的保护，不再次获取相同 key。无交集的变更各自推进，短暂的共享快照协调和日志数据库事务仍依照其所属模块的锁与事务规则执行。

## D2 集合包操作跨成员完整覆盖生命周期和账本

锁从第一次可能修改安装树、运行时或所有权日志之前开始持有，跨越计划计算、挂起 Agent、文件变更、投影同步、Hook 执行、资源恢复及日志提交。Pack B 安装时已有的共享成员在 B 的日志提交前受相同锁保护，Pack A 的卸载无法在这一窗口执行该成员的引用检查和回收。两个 Pack 同时卸载时即使最终保留同一个成员，也必须持有此成员的 key，使共享检查与回收资格移交不交错。

缓存索引获取、安装包的无副作用解析或暂存验证允许在锁外完成。冲突时没有新的安装目录、所有权日志或运行时副作用，临时准备资源随失败清理。慢速下载与 Hook 运行不能占用无交集标识的准入能力。

持有不相交 key 的操作必须隔离共享资源上的副作用。下载缓存和暂存资源的清理须保护其他在途操作正在使用的归档；安装树的命名空间父目录允许并发创建，清理空目录不得与其他操作的创建或提交冲突；全量快照的读取、构建与发布必须协调，确保旧快照不会重新发布其他操作已撤回的状态。共享资源无法独立安全处理时，保留仅覆盖相应共享段的短全局临界区，慢速下载、解包和 Hook 等独立工作仍可并行。

## D3 前端使用操作所有者与其成员的冲突集合

同一前端操作 store 以集合包为操作所有者，附带本次操作的成员标识，覆盖安装或卸载整个请求及查询刷新。安装依据当前可用的市场清单，将全部声明成员的裸标识与集合包的 `namespace` 组成完整 ID；卸载依据后端所有权日志投影，使用全部已登记成员的完整 ID。市场卡片、详情页、已安装集合包和成员插件的相关操作入口依据对应操作的标识交集禁用，并保留运行中的进度和状态展示。前端还须在提交操作时重新检查准入，处理页面之间的竞争。操作完成或失败后释放该操作的全部标识；其他窗口发起竞争，或前端成员数据缺失、过期时，以后端实际准入为准，并展示既有本地化忙碌提示。

## 替代方案与取舍

| 方案 | 取舍 |
| --- | --- |
| 保留全局变更锁 | 串行边界简单，但慢速下载和 Hook 会阻挡无关插件的变更。 |
| 只锁集合包 ID 与单插件 ID | 无法覆盖两个集合包之间的共享成员，跨集合包日志检查与成员回收可能交错。 |
| 先锁 Pack，再逐个锁成员 | 可以提前取得 Pack 独占权，但遇到另一组交叠成员或批量取锁可能形成循环等待。完整集合原子准入消除部分占有。 |
| 重叠操作排队 | 调用方省去立即重试，长时间下载与 Hook 让请求没有明确开始时间；保留既有 busy 语义。 |

## 不变量

1. 两个公开变更的完整 key 集合有交集时，至多一个执行持久化或运行时副作用；竞争者收到 `plugin_operation_busy`。
2. 无交集的两个变更可同时持有各自 key；失败、取消和返回释放该操作所持的 key，且正在执行的文件提交有持续的锁保护。
3. 集合包安装持有实际清单中全部成员及集合包 key，覆盖跳过成员的所有权日志提交；卸载持有最新日志中全部成员及集合包 key，覆盖分类、共享检查、移交及日志释放。
4. 锁的取得一次性完成，扩展集合时释放并重新取得全体，不存在部分占有、锁序反转或内部自重入。
5. 前端冲突按钮在同一集合包或共享成员请求执行期间禁用，请求结束后恢复；冲突错误保留本地化提示。
6. 持有不相交 key 的操作不会因共享缓存、安装树父目录或快照发布而相互导致失败、删除对方在途产物或重新发布对方已撤回的状态；仅不能独立安全处理的共享段使用短全局临界区。
7. 实际回收的 Agent（含经确认的可选移除成员）均在回收前挂起，本次挂起的 Agent 在收尾时得到恢复；日志重读导致的重新准入最多一次，竞争或再次发现未取得的成员均立即返回 busy。

## 验收范围

- 复用既有安装恢复核心用例的 busy 反馈义务，将原全局竞争场景收窄为标识集合重叠；新增无交集并行、完整集合取得和释放的直接证据。
- 让两个标识无交集且同命名空间的真实远程安装交错执行，覆盖一方清理下载缓存时另一方仍在使用归档，以及双方并发创建父目录的情形。验证两者均成功，最终快照包含两者。另验证两个无交集的本地导入并行成功。
- 让同命名空间、标识无交集的真实安装与卸载交错执行，覆盖卸载清理空父目录与安装创建或提交的竞争，以及两者的快照发布竞争。验证双方均成功，最终快照包含新安装项，已撤回项不会重新出现。
- 使用包含已装复用成员、缺失成员、保留成员、跨 Pack 共享成员的场景覆盖实际持锁范围和所有权账本；与共享卸载契约的实现协同验证移交的串行性，并验证经确认的可选移除 Agent 在实际回收前挂起，收尾时恢复本次挂起的 Agent。另验证可选移除 Agent 已挂起、前序成员回收失败时，卸载返回部分完成结果，仍保留的 Agent 在释放准入前解除本次挂起。
- 从市场卡片、详情、已装集合包及其成员操作验证禁用、提交竞争、完成及错误后恢复。

核心用例见：

- [Plugin mutations reject concurrent entry before side effects](../../../../test-cases/desktop/plugin/registry/install-time-package-validation.md#plugin-mutations-reject-concurrent-entry-before-side-effects)
- [Disjoint Plugin Mutations Must Isolate Shared Resources](../../../../test-cases/desktop/plugin/registry/install-time-package-validation.md#disjoint-plugin-mutations-must-isolate-shared-resources)
- [Pack Mutation Admission Must Cover Every Member Until Cleanup](../../../../test-cases/desktop/plugin/registry/install-time-package-validation.md#pack-mutation-admission-must-cover-every-member-until-cleanup)
- [Plugin Action Entry Points Must Follow The Complete Conflict Set](../../../../test-cases/desktop/plugin/registry/install-time-package-validation.md#plugin-action-entry-points-must-follow-the-complete-conflict-set)
