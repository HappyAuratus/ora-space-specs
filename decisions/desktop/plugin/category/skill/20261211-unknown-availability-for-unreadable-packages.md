---
status: implemented
---

# Skill 包读不了时可用性为 Unknown，Unavailable 只表示已确认缺失或失效

包目录或 `SKILL.md` 因 I/O 无法判定时，Catalog 行的 availability 改为新的 `Unknown`；`Unavailable` 收窄为“已确认缺失或失效”。`unknown` 行不进入恢复流程，本地 Skill 的同名写操作拒绝覆盖读不了的包，用户显式删除不受限。本 ADR 修改 [Skill 插件：以静态多 Skill 包动态提供 Catalog Skill](0-static-skill-package.md) 的 D6，并决定 [Skill 按存储路径以会话清单交给 Agent](../../../core/agent/session/skill/0-skill-catalog-from-storage-paths.md) 留下的“包目录不可读的细粒度区分”。

实现是 desktop#932（运行 ora-space/circus#1631，parent ora-space/circus#1533），核心用例的代表性证据固定于各链接提交（实现提交 [`7627b2d2`](https://github.com/ora-space/desktop/commit/7627b2d203f33caedc2513869e8d4cf1d360a15f)；直接测试补齐已随 [desktop#1100](https://github.com/ora-space/desktop/pull/1100) 合并到 desktop `main`，合并提交 [`34da7ee8`](https://github.com/ora-space/desktop/commit/34da7ee8b3841568086423dd3139fe0d1c41fdb0)）。涉及 desktop 的 Skill 存储端口、Catalog 可用性契约 `SkillAvailability`、技能列表与设置页、启动对账、会话 Skill 清单。本 ADR 不承担迁移义务：没有数据库 schema 或磁盘布局变化。导入预检的按候选降级与提交 fail-closed 由 [desktop#962](https://github.com/ora-space/desktop/pull/962)（运行 ora-space/circus#2009，修复 ora-space/circus#1921，合并提交 [`cc9d9f65f`](https://github.com/ora-space/desktop/commit/cc9d9f65fa5b896e1f7b4951f4f6d8372b6045f9)）补齐：契约 `SkillImportCandidateStatus` 新增 `unreadable`，预检不再因为一个读失败的同名包让整次导入失败。启动对账清理未入库残留目录时单个目录删除失败会中止整次对账，这一旧行为早于本 ADR，由 [desktop#960](https://github.com/ora-space/desktop/pull/960)（合并提交 [`355de9c5e`](https://github.com/ora-space/desktop/commit/355de9c5e626657cd63d58aeab1d66beabfcc8eb)）修复：删除失败的残留目录逐项告警并保留尚未删除的内容，其余残留照常清理，下次启动按同一判定重试删除；这与 D4「其余 leftover 照常清理」和不变量 4 的方向一致。最终实现与本文一致，没有偏离。

## 背景

存储端口用 `Path::is_file()` 判断 manifest 是否存在，而 `is_file()` 在 metadata 出错时返回 `false`，于是“读不了”（权限收回、离线占位符、网络盘断开）和“不存在”都变成 `Ok(None)`。下游按“不存在”行动：

- 会话 Skill 清单把已告知的 Skill 宣告移除，恢复可读后再宣告新增，Agent 侧无法区分这和真的删除；
- 技能列表与设置页把读取失败显示成“不可用”，用户据此重新上传或重建；
- 启动对账把未入库的正式目录当作 leftover 删除；
- 新建、导入、更新按“不存在”继续，可能覆盖一个仍然完整的包。

这些动作都建立在“包确实没了”这一前提上，而 I/O 错误证明不了这个前提。

## 继承与修改

| 前序决策 | 处理 |
| --- | --- |
| `0-static-skill-package.md` D1–D5：插件身份、浅层包布局、manifest 字段、无进程、Catalog ID | 继承，不变 |
| `0-static-skill-package.md` D6：availability 来自 package，文件缺失、不可读或失效时返回 `Unavailable` | 修改：`Unavailable` 只表示已确认缺失或失效；I/O 无法判定返回 `Unknown`；`unknown` 行不进入恢复流程，同名写操作拒绝覆盖读不了的包（新建与更新在入口报错，导入按候选降级并在提交阶段 fail-closed） |
| `0-static-skill-package.md` D7：生命周期同步与孤儿 projection | 继承，不变 |
| `20261016-secret-settings-and-startup-environment.md` D1–D4：配置声明、启动快照、变量名、重启生效 | 继承，不变；配置交付与 package 可用性无关 |
| `0-skill-catalog-from-storage-paths.md` D4：单个条目读取失败记入 `unreadable_paths` | 继承，并扩展到包目录本身不可读 |
| `0-skill-catalog-from-storage-paths.md` 未解决问题“包目录不可读的细粒度区分” | 由本 ADR 决定 |

## 决策

### D1：`Unavailable` 表示已确认缺失或失效，`Unknown` 表示 I/O 无法判定

规则：

- `Unavailable`：包目录不存在、根 `SKILL.md` 不存在、`SKILL.md` 不是普通文件（例如同名目录）、manifest 无法解析或超过大小上限。判定是确定的：可以证明包当前不满足可用条件。
- `Unknown`：检查或读取 manifest 的过程中发生 I/O 错误，宿主无法判定包当前状态。

为什么这样选：下游的破坏性或恢复性动作（宣告移除、删除目录、重新上传、同名覆盖）只有在包确实不可用时才成立。把“读不了”单独成一个值，让这些动作只在确定时执行；读不了时保留现状并把判断交还给用户（重试读取）。

兼容边界：`SkillAvailability` 是 desktop 内部契约，新增 `Unknown` 值，不改已有两个值的含义。消费方必须按三值处理，`unknown` 表示读取失败，不能折叠成“不可用”；工作流编辑器与导入提示按“读取失败”展示。导入预检降级的 `unreadable` 候选同样按“读取失败”展示并给出本地化原因，同时命中同名插件时只列出插件名、不给跳过建议。

### D2：`unknown` 行不进入恢复流程，同名写操作拒绝覆盖读不了的包，显式删除不受限

规则（写操作与删除规则只适用于本地 Skill，同名冲突按本地命名空间判定；Plugin Skill 继续遵守根 ADR D6 的只读约束，`Unknown` 不改变其所有权或写权限）：

- 设置页不给 `unknown` 行提供删除、重新上传或编辑入口；重试方式就是重新读取列表。
- 同名的新建、更新在包恢复可读之前一律报错，不用重建的包覆盖可能仍有内容的目录；拒绝发生在写操作的入口（处理请求时判定）。
- 导入按候选处理：预检发现同名包读不了时，把该候选降级为 `unreadable`（原因码 `existing_package_unreadable`）并记录告警，会话其余候选照常返回；该候选不提供覆盖决定，提交时 fail-closed 记为 `failed`（同一原因码），不读写正式包目录与数据库行。
- 导入预检时可读、用户随后明确确认覆盖的包，照确认结果替换：确认阶段不重新读取 manifest（`skill_import/commit.rs` 的 `overwrite_existing` 只复查数据库冲突快照），预检之后才变得不可读的包不在拒绝范围内。本 ADR 不改这一行为。
- 用户显式 `deleteSkill` 即使包不可读也允许：用户的意图就是删掉这个 Skill，不依赖“包确实没了”这个前提。设置页对 `unknown` 行照旧隐藏入口。
- `unavailable` 行的恢复路径不变：同名新建或导入可以恢复该行并保留它的 id。

为什么这样选：`unknown` 只说明读不到，不说明包没了。自动动作与恢复动作（启动对账、会话清单、恢复与重新上传）都建立在“包确实没了”这一前提上，读失败时执行它们等于用一次 I/O 抖动换一次数据丢失；写操作 fail-closed 的代价是包不可读期间用户不能更新这个 Skill，但包恢复可读后写操作照常。显式删除是用户自己的意图，不属于这类前提，所以不受限制。导入按候选降级而不是让整次导入失败，是因为单个包读不了是局部事件，同一次导入里其余候选仍然可以预览和导入；降级之后仍在提交阶段 fail-closed，读不了的包不会被重建的包覆盖。确认阶段仍然不重新读取 manifest：把拒绝承诺扩大到确认阶段会要求实现重新读取 manifest，超出本 ADR 的范围。

### D3：存在性判定的边界

存储端口的 `Ok(None)` 表示没有可供读取的普通 manifest 文件：

- metadata 返回 `NotFound` 或 `NotADirectory`（例如期望是包目录的位置是普通文件）时，返回 `Ok(None)`；
- metadata 成功但确认 `SKILL.md` 不是普通文件（例如同名目录）时，返回 `Ok(None)`，不尝试读取字节；
- metadata 的其他错误一律上抛；进入字节读取阶段后，任何错误（包括 `NotFound`）都上抛。

为什么这样选：`NotADirectory` 的结果是确定的，Windows 上同样的情况已经映射为 `NotFound`；把它当作读失败会让该行在 Linux/macOS 上永远显示“读取失败，请重试”。“不是普通文件”同样是确定的判定，在读字节之前返回 `Ok(None)`，与 D1 把同名 `SKILL.md` 目录判为 `Unavailable` 一致；否则读目录失败会变成 `Unknown`，让原本确定无效的包进不了恢复流程。其余 I/O 错误无法区分“包没了”和“包读不到”，必须上抛；字节读取阶段的 `NotFound` 是 metadata 之后的竞态，同样按读失败处理。

### D4：各消费方对读不了的包的行为

| 消费方 | 行为 |
| --- | --- |
| 技能列表 | 单项降级为 `unknown` 并告警，其余行照常返回，整表不失败 |
| 设置页 | `unknown` 渲染为“读取失败”，不计入不可用计数，也不进入“丢失→删除/重新上传”流程；重读列表即重试 |
| 启动对账 | 读失败的目录原样保留并告警，其余 leftover 照常清理 |
| 会话 Skill 清单 | 包目录不可读按 `unreadable_paths` 处理：已告知的路径不宣告移除，未告知的路径不新增 |
| 写操作（新建、导入、更新） | 本地 Skill：新建与更新在处理请求时入口报错；导入按候选降级：预检把读失败的同名候选标为 `unreadable`（`existing_package_unreadable`）并告警、其余候选照常返回，提交时该候选 fail-closed 记为 `failed` 且不读写正式包 |
| 用户显式删除（`deleteSkill`） | 本地 Skill：允许，不读取 manifest 判定可用性；设置页对 `unknown` 行隐藏入口 |

为什么这样选：单个包读不了是局部事件，不应让整份列表、整次启动对账或整份会话清单失败；同时也不能把它当作缺失而执行破坏性动作。

## 为什么不是这些替代方案

| 方案 | 取舍 |
| --- | --- |
| 保持 `Unavailable`，只改文案 | 下游仍按“已确认缺失”行动：会话清单宣告移除、启动对账删除目录、写操作覆盖；文案改不掉行为 |
| 读失败时一律按“存在且可用”处理 | 会把已损坏或已删除的包继续交给 Agent，Skill 清单与磁盘状态脱节 |
| 让每个消费方自己重试读取 | 读失败多为环境问题（权限、占位符、网络盘），重试不改变结果；需要的是不误判，而不是更多重试 |
| 用错误码区分而不是新增枚举值 | 列表与设置页要把状态与其他行一起呈现，枚举值是契约里唯一能表达“这一行读不了”的位置 |

## 不变量

1. 存储端口的 `Ok(None)` 只表示没有可供读取的普通 manifest 文件；读不了的包不会被报告为已删除。
2. `unknown` 行不触发任何自动动作或恢复动作：启动对账、会话清单、恢复与重新上传流程都不因它删除、覆盖或恢复。用户显式 `deleteSkill` 不在此列：本地 Skill 允许，Plugin Skill 仍按根 ADR D6 只读拒绝。
3. 本地 Skill 的同名新建、更新在入口判定包不可读时报错；导入按候选拒绝读失败的同名包：预检尝试读取同名正式包的 manifest（`has_usable_package`），读失败时降级为 `unreadable`，不修改正式包和数据库行；提交时记为 `failed`，不读写正式包和数据库行。导入的确认阶段不重新读取 manifest，不在此列。
4. 单个包读不了不影响列表其余行、启动对账其余条目和会话清单其余条目。
5. 会话清单对不可读的包既不宣告移除也不新增。

以上各条只适用于存储端口报告读取错误的情况。Windows 上断开的网络盘若在 metadata 阶段返回 `NotFound`，仍按 `Unavailable` 处理，不受这些保护（见“已知边界与未解决的问题”）。

## 已知边界与未解决的问题

- 本 ADR 的不可读保护只适用于存储端口报告读取错误的情况。Windows 上断开的网络盘若在 metadata 阶段返回 `NotFound`，仍按 `Unavailable` 处理，不受 `Unknown` 的写入与会话清单保护，已告知路径仍可能被宣告移除。存储根本身的可达性检查由 ora-space/circus#1923 跟踪。
- 导入的拒绝分两段：预检把读失败的同名候选降级为 `unreadable`，提交阶段对该候选 fail-closed；预检时可读、用户随后明确确认覆盖的包会照确认结果替换，确认阶段不重新读取 manifest（`skill_import/commit.rs` 的 `overwrite_existing` 只复查数据库冲突快照）。本 ADR 不改这一行为。

## 落地顺序

1. **ADR 评审**：把本 ADR 标为 `approved`，并在 `test-cases/desktop/plugin/category/skill/` 补核心用例（与本 ADR 同一次变更）。
2. **desktop 实现**：按本 ADR 实现 Skill 存储端口、Catalog 可用性契约、技能列表与设置页、启动对账与会话 Skill 清单。
3. **落地同步**：把本 ADR 改为 `implemented`，按最终实现同步正文，并回填核心用例证据（含 `test-cases/desktop/core/agent/session/skill/catalog-delivery.md` 中包目录不可读一行）。

保持不变的行为：包布局、manifest 规则、Catalog 身份、插件生命周期同步、`unavailable` 行的恢复路径。改变的行为：读不了的包不再被当作缺失。
