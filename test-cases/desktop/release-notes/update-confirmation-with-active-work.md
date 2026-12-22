# 更新安装前的工作影响及延后提醒核心用例

依据[Desktop 更新安装确认展示本机工作影响，支持延后并在工作结束时提醒](../../../decisions/desktop/release-notes/20261222-update-confirmation-with-active-work.md)。下文 D 编号及不变量均引用该 ADR。以下证据包括真实运行时、原生安装包及前端回归，未完全覆盖的验证义务标为 `Partial`，并注明尚欠的直接证据。作者人工验收基于 Desktop `8d09f08f` 的隔离签名测试包。Windows NSIS 覆盖混合工作、延后、失败及真实升级，Linux AppImage 覆盖空闲时替换及重启，deb 覆盖手动更新说明。验收包含[文字记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)和[实机截图](https://github.com/ora-space/circus/issues/2342#issuecomment-7938175275)，原始运行日志保存在本地隔离测试目录。最终代码 `9aca5ca63` 另有[最终 Windows 多工作实机复验](https://github.com/ora-space/circus/issues/2342#issuecomment-7938639348)，覆盖多工作区的五项真实工作、窄窗口、中文和英文、导航、按键默认延后及同代名称变化；同一版本完成[最终 Windows 签名升级与并发拒绝复验](https://github.com/ora-space/circus/issues/2342#issuecomment-7939077067)。原有版本确认、清单、安装失败和签名相关证据继续见[更新前的清单日志](manifest-notes-before-update.md)。

| 用例 | 不变量 | 状态 |
| --- | --- | --- |
| [Impact Reflects Local Work Across Workspaces](#impact-reflects-local-work-across-workspaces) | 2 | Partial |
| [Update Discovery And Confirmation Respect Active Work](#update-discovery-and-confirmation-respect-active-work) | 1、2、5 | Partial |
| [Installation Requires Confirmation Of The Same Release And Work](#installation-requires-confirmation-of-the-same-release-and-work) | 3、5 | Partial |
| [Install Admission Fences New Execution While Allowing Settlement](#install-admission-fences-new-execution-while-allowing-settlement) | 4、7 | Partial |
| [Deferring An Update Reminds Once After All Work Ends](#deferring-an-update-reminds-once-after-all-work-ends) | 1、5、6 | Partial |
| [Failed Installation Restores Execution Admission](#failed-installation-restores-execution-admission) | 4、7 | Partial |

## Impact Reflects Local Work Across Workspaces

- 风险：漏掉实际受影响的本机工作，或把空闲会话、远端工作和父子登记重复计入，误导安装确认及延后判断。
- 前置状态：至少两个工作区，包含独立 Agent 回合、已注册但空闲的会话、未启动及已接纳的工作流、本机定时运行、仅启用而未到期的任务、独立远端运行、脚本试跑、恢复操作以及停止未确认的工作。
- 触发：通过 Desktop 实际工作影响入口读取状态，并观察准备、派发、等授权/人工介入、结算及资源收尾等转换。
- 必须成立：宿主登记表覆盖所有本机受影响工作；父项归属按接纳代消重；同一任务换代后身份变化；已知空、非空、未知相互区分；仅看到实际工作区的一份投影不影响整体覆盖。
- 禁止结果：按会话注册状态直接判断活跃、按持久运行行数量计数、把子回合再计一次、把部分查询失败当作空闲、在已接纳至目录准备期间遗漏定时工作；无工作区试跑误阻塞任意工作树独占操作。

| 验证义务 | 直接证据 | 状态 |
| --- | --- | --- |
| 两个工作区的真实 Agent 回合在接纳/执行/授权等待/停稳时的投影，空闲注册会话和已结束历史排除 | [Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)；[真实 ACP 回合及迟到停止](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/session/binding_plugin_tests.rs#L320)。[最终 Windows 多工作实机复验](https://github.com/ora-space/circus/issues/2342#issuecomment-7938639348) 证明三个独立 Agent 跨两个工作区的运行投影。授权等待仍待单独验证。 | `Partial` |
| 工作流 Pending 未启动与人工等待区分，运行中的内部 Agent/脚本归属消重，父运行终态但子票据尚未收尾时保留父项 | [Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)；[真实工作流 Agent 打开/停靠](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/e2e/tests/desktop/core/session/tests/workflow_interactive.rs#L946)；[父子登记与结算](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L53)。 | `Covered` |
| 定时 occurrence 接纳提交前登记、worktree 创建和真实回合之间无空窗，恢复登记先于安装开放，Cloud 归属、未到期和已结算排除 | [真实 occurrence 重放与 backend 重开](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/scheduled_task_runtime_replay_tests.rs#L651)；[离线过期策略](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/scheduled_task_runtime_replay_tests.rs#L808)。Cloud 归属、准备阶段完整投影及恢复失败后的未知状态待直接验证。 | `Partial` |
| 有/无工作区试跑、显式恢复及局部调试对应实际登记，独立无目录登记不影响其他物理独占操作 | [无目录登记及物理独占](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L105)；[真实嵌套 checkout 试跑](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/workflow/run/operations/script_dry_run.rs#L242)；[无工作区试跑](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/workflow/run/operations/script_dry_run.rs#L164)；[已知未解析运行的子回合](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L27)。各调试入口待完整直接验证。 | `Partial` |
| 按稳定身份及真实归属映射名称、状态、导航；缺少名称时提供可识别替代；登记不完整、未知归属报告未知 | [同 ID 新代](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L92)；[未知登记](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L127)；[工作名称、项目、状态](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/pending-update.test.tsx#L80)；[Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)。[最终 Windows 多工作实机复验](https://github.com/ora-space/circus/issues/2342#issuecomment-7938639348) 验证同代改名、两个工作区归属和导航；初次 Windows 实机记录展示无标题会话的 ID。定时 occurrence 运行中改任务定义名称的展示刷新待单独验证。 | `Partial` |

决策依据：D1，不变量 2。

## Update Discovery And Confirmation Respect Active Work

- 风险：自动升级提示打断用户、错误地自动开始安装、用户不知道本机风险或不能操作确认弹窗。
- 前置状态：可用的新版本，分别为无本机影响、多个本机工作、影响未知及 `ManualUpdate` 状态。
- 触发：自动/手动检查，使用主窗口卡片和设置入口查看日志并发起安装确认；通过键盘、条目导航及关闭弹窗操作。
- 必须成立：后台下载和验签可继续且不暂停当前执行；同一安装确认按当前版本与真实影响展示相应界面，非空默认「稍后更新」，在窄窗口/长名单中保持操作可用；未知只能重试或取消；手动更新只有影响概览与外部说明。
- 禁止结果：收起或查看提示就安装、默认 Enter 触发有风险的安装、关闭弹窗创建延后意图、未知按零个处理、外部安装显示应用内安装按钮。

| 验证义务 | 直接证据 | 状态 |
| --- | --- | --- |
| 真正活跃的 Agent/工作流期间检查、下载及查看日志继续执行，主界面卡片不抢占焦点或启动安装 | [Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)；[后台发现](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/settings/settings-dialog-release-notes.test.tsx#L119)。 | `Covered` |
| 从可用的两个入口获取同版本影响并映射四类确认状态，非空默认焦点和键盘不会误安装，取消/关闭不预约提醒 | [非空默认稍后](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/pending-update.test.tsx#L80)；[未知禁止安装](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/pending-update.test.tsx#L192)；[取消](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/pending-update.test.tsx#L259)；[Windows 混合工作与 Linux AppImage 空闲实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)。[最终 Windows 多工作实机复验](https://github.com/ora-space/circus/issues/2342#issuecomment-7938639348) 验证卡片、设置入口与默认 Enter。各入口的全部四类状态组合仍待完整验证。 | `Partial` |
| 实际 Windows 混合工作确认卡片和导航，长列表及窄窗口按钮始终可见，中英文名称与状态正确 | [Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)；[混合工作与默认焦点](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/pending-update.test.tsx#L80)；[分类计数断言](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/pending-update.test.tsx#L114)。[最终 Windows 多工作实机复验](https://github.com/ora-space/circus/issues/2342#issuecomment-7938639348) 验证 800×600 视口、五个条目滚动、双语及真实导航。 | `Covered` |
| 手动更新说明同步影响、未知提示和外部安装边界 | [Linux deb 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)；[手动更新说明](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/settings/settings-dialog-release-notes.test.tsx#L230)。手动渠道非空、未知的实时影响尚待直接证明。 | `Partial` |

决策依据：D1、D2，不变量 1、2、5。

## Installation Requires Confirmation Of The Same Release And Work

- 风险：确认后更换版本、同一会话的新回合或新的一代运行在安装时被旧确认覆盖；同一工作流内部派发反复导致确认无法完成。
- 前置状态：已获取宿主签发的版本及影响确认；分别准备相同、减少、同一代运行内部新尝试、状态未知、新接纳代以及替换的目标包。
- 触发：发出真实安装确认请求，并在更新操作锁等待期间改变版本或活跃工作；重复调用及重启后尝试旧确认。
- 必须成立：宿主核对该版本及可证明已覆盖的用户可见工作接纳身份；同代工作流内部节点变化、等待转运行及已确认工作结束不阻止确认；不同接纳代或未知必须重新查询确认。
- 禁止结果：通过伪造空列表、版本字符串或重复确认启动安装；同 ID 新代误同意；同代内部派发活锁；应用重启后沿用旧授权。

| 验证义务 | 直接证据 | 状态 |
| --- | --- | --- |
| 实际安装命令拒绝撤回/替换版本、未知或未经宿主签发的确认，记录最新状态，未交接安装器 | [版本绑定](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/apps/desktop/src-tauri/src/update/engine_tests.rs#L337)；[撤回后重发](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/apps/desktop/src-tauri/src/update/engine_tests.rs#L422)；[未知不得授权](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L127)；[Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)。 | `Covered` |
| 新回合、其他运行、不同工作流准入代、不同 occurrence 或试跑/独立恢复使用相同名称时仍使确认失效 | [拒绝同名新代](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L92)；[变化影响拒绝交接](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/apps/desktop/src-tauri/src/update/engine_tests.rs#L402)；[Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)。分业务入口的换代组合及前端轮询条目总数不变时的换代待直接验证，宿主代次核对覆盖同 ID 新代。 | `Partial` |
| 已确认工作自然结束、同代运行新节点与等待转运行保持确认有效，接受一次并交接对应版本 | [父子共享确认代](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L53)；[同代界面状态变更继续使用确认](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/pending-update.test.tsx#L163)；[安装精确版本](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/apps/desktop/src-tauri/src/update/engine_tests.rs#L337)。宿主按接纳代核对；前端在条目数减少时重新展示影响并需要用户点击。待直接验证已确认工作自然结束或同代运行从等待转为运行后，实际安装入口仍接受原确认并仅交接一次。 | `Partial` |
| 重复、重放、应用重启旧确认及前端更新影响过程中不会触发未确认安装 | [并发确认禁用](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/pending-update.test.tsx#L365)；[撤回后确认失效](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/apps/desktop/src-tauri/src/update/engine_tests.rs#L422)；[Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)。最终 Windows 复验确认重启后没有残余授权及门禁；重启后的旧 token 原样重放待追加直接证据。 | `Partial` |

决策依据：D2、D3，不变量 3、5。

## Install Admission Fences New Execution While Allowing Settlement

- 风险：最终核对后、真正重启前仍可接纳新的工作；锁定全部登记使已执行工作无法收尾，或强制安装打断文件恢复的临界区。
- 前置状态：已有工作明确确认，控制安装器交接以提供稳定的并发观测点，同时准备各类新执行和已有工作的停止、结算、恢复以及定时到期。
- 触发：让安装取得工作登记表的准入，分别从真实业务入口并发发起新工作及已有工作的下一次派发、取消和收尾；另外让安装与独占文件恢复交错。
- 必须成立：一旦安装准入成功，新的有副作用执行入口或尝试立即受阻，已有工作可继续正常收尾；已进入文件恢复写入/提交临界区时拒绝安装，未开始的恢复不能越过安装准入。若工作先取得接纳，最终核对覆盖它；若安装先取得接纳，工作不能被隐式启动。
- 禁止结果：复用现有父票据绕过新派发门禁、在持登记表互斥锁时执行 IO 或等待已有退出、取消/历史结算因安装门禁卡住、定时运行重复接纳/虚假失败、真实文件恢复写入过程中开始安装。

| 验证义务 | 直接证据 | 状态 |
| --- | --- | --- |
| Agent、工作流启动/续跑/调试、定时 occurrence、编辑试跑在最终核对和安装准入两侧的真实竞争，先取得者决定结果 | [最终 Windows 签名升级与并发拒绝复验](https://github.com/ora-space/circus/issues/2342#issuecomment-7939077067)；[真实 ACP 回合及迟到停止](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/session/binding_plugin_tests.rs#L320)；[实际定时接纳](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/scheduled_task_runtime_replay_tests.rs#L651)；[无目录工作登记](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L105)。各调试/续跑入口竞态及安装期间人工阻塞重试被拒待单独直接验证。 | `Partial` |
| 已取得父工作流票据的后续节点派发与独立 Agent 同回合 provider 重试在安装准入内被拒；不产生新的外部执行副作用 | [安装期间后续节点延后](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/workflow/run/operations/tests.rs#L397)；[取消延后节点](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/workflow/run/operations/tests.rs#L445)；[同回合 provider 重试等待并恢复](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/agent-runtime/src/prompt_policy_tests.rs#L1764)。provider 重发等待期间的取消专项回归仍待补。 | `Partial` |
| 既有工作取消、迟到终结、历史落盘和资源清理能在安装准入期间完成，确认本已有工作时不用等待全部票据退出 | [真实 ACP 回合及迟到停止](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/session/binding_plugin_tests.rs#L320)；[已确认工作可持票进入安装](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L53)；[Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)。待直接验证真实迟到终结、历史落盘及资源清理在安装准入仍生效时完成。 | `Partial` |
| 安装与显式文件恢复/checkpoint 临界区互斥，拒绝分支保持文件与持久状态一致 | [真实 ACP 回合及迟到停止](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/session/binding_plugin_tests.rs#L320)；[已有工作与物理准入](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/worktree_admission/tests.rs#L53)。实际 checkpoint 事务与安装竞争须追加直接证据。 | `Partial` |
| 本机定时任务等待准入后按既有 occurrence 身份/时效接纳，不重复创建 checkout、虚假失败或跳过结束结算 | [真实调度与重放](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/scheduled_task_runtime_replay_tests.rs#L651)；[离线错过时效](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/crates/backend/src/scheduled_task_runtime_replay_tests.rs#L808)。 | `Covered` |

决策依据：D1、D3，不变量 4、7。

## Deferring An Update Reminds Once After All Work Ends

- 风险：每次回合结束都弹提醒、延后导致任务结束自动重启，或重启/忽略/换版时遗漏真实的延后选择。
- 前置状态：可用目标版本、有本机工作、既有按版本忽略记录。另准备持续非空、未知、不同工作结束顺序、出现新工作的宿主影响变化。
- 触发：选择稍后更新、继续工作、工作逐项结束、重复状态事件、更新状态暂时失败、重启并重新查询、忽略或检查到不同目标版本。
- 必须成立：本机偏好记录精确目标版本与等待/已消耗状态，在全部影响首次已知为空且同版仍可安装时一次非模态提醒，设置入口始终可主动访问，状态变化时按版本规则清理或保留。再次显式延后才创建新的提醒机会；曾忽略后的显式延后可重新开启提醒。
- 禁止结果：部分工作结束、未知或暂时检查失败误触发提醒，影响回合或工作流执行；重复事件及窗口重建重复提示；隐式预约安装，任何时候未经用户再次确认目标版本自动重启。

| 验证义务 | 直接证据 | 状态 |
| --- | --- | --- |
| 显式延后收起普通提示、保留设置入口，原执行继续；已忽略版本显式延后可重新开启一次提醒 | [Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)；[按版本延后及忽略](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/ignored-desktop-update.test.ts#L13)；[显式稍后](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/pending-update.test.tsx#L80)。 | `Covered` |
| 多工作先后结束、新工作接纳、人工停靠和未知均不会提前提醒；全部已知空且包可用时只一次 | [Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)；[未知及人工等待至空](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/settings/settings-dialog-release-notes.test.tsx#L179)。[最终 Windows 多工作实机复验](https://github.com/ora-space/circus/issues/2342#issuecomment-7938639348) 验证五项工作全部结束后提醒。新工作接纳插入等待期间的独立验证待补。 | `Partial` |
| 重复检查、窗口重建、重启恢复等待/消费记录、暂时失败不清除意图且不二次提醒；替换/撤回/忽略或已更新版本清理 | [跨未检查启动恢复](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/settings/settings-dialog-release-notes.test.tsx#L179)；[按版本延后及忽略](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/ignored-desktop-update.test.ts#L13)；[Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)。各清理事件组合待直接验证。 | `Partial` |
| 结束提醒后再次开始工作，更新确认实时查询并按当前影响判断；实机无自动安装/restart、无模态抢焦点 | [Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)；[影响变化后重新明确确认](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/workspace/pending-update.test.tsx#L127)；[非模态后台发现](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/settings/settings-dialog-release-notes.test.tsx#L119)。 | `Covered` |

决策依据：D1、D4，不变量 1、5、6。

## Failed Installation Restores Execution Admission

- 风险：安装失败或拒绝后应用继续运行但无法启动工作，或安装成功交接前提前释放准入。
- 前置状态：有明确的目标版本确认及可控的包校验和安装器；真实本机工作入口及到期的定时 occurrence 可并发调用。
- 触发：最终核对被拒、包签名验证失败、安装器拒绝、安装成功交接和新进程启动；期间尝试发送 Agent 回合和启动其他工作。
- 必须成立：失败/拒绝允许正常使用后，恢复所有正常执行资格并保留真实业务状态；正确展示错误或过期确认。成功交接时一直保持安装准入至实际退出，新进程正常恢复/对账原有运行，安装授权与准入均无残留。
- 禁止结果：签名无效仍安装、安装失败永久锁住执行、安装器接管而旧进程提前接纳新工作、安装后隐式重放未获接纳的用户工作。

| 验证义务 | 直接证据 | 状态 |
| --- | --- | --- |
| 确认冲突、最终包验签失败或安装器拒绝均不留下安装准入，实际业务入口再次可接纳 | [Windows 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)；[最终验签](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/apps/desktop/src-tauri/src/update/engine_tests.rs#L372)；[失败释放、成功保留](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/apps/desktop/src-tauri/src/update/engine_tests.rs#L449)；[安装器拒绝](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/apps/desktop/src-tauri/src/update/engine_tests.rs#L493)。 | `Covered` |
| Windows 已签名安装包交接到进程退出全过程维持新工作拒绝；新实例无旧锁/授权且运行恢复与对账按领域规则 | [最终 Windows 签名升级与并发拒绝复验](https://github.com/ora-space/circus/issues/2342#issuecomment-7939077067)；[成功后保留门禁](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/apps/desktop/src-tauri/src/update/engine_tests.rs#L449)。 | `Covered` |
| Linux/AppImage 成功替换及重启保持同一准入生命周期；手动 update 无应用内安装入口 | [Linux AppImage 与 deb 实机记录](https://github.com/ora-space/circus/issues/2342#issuecomment-7937985697)；[成功后将准入交给宿主](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/apps/desktop/src-tauri/src/update/engine_tests.rs#L449)；[手动入口](https://github.com/ora-space/desktop/blob/e25f1d7c6e4d9ad823e13827419096cd44c71d39/packages/app-shell/src/features/settings/settings-dialog-release-notes.test.tsx#L230)。待直接验证 AppImage 安装准入生效后，旧进程退出前的并发启动请求被拒绝。 | `Partial` |

决策依据：D3，不变量 4、7。
