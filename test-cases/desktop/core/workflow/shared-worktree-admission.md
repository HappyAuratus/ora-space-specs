# 共享工作树准入

决策依据：[实际工作树采用共享执行和独占恢复准入](../../../../decisions/desktop/core/workflow/20261220-shared-worktree-admission.md)。采用真实 SQLite、Git 工作树、公开操作和可控执行 barrier；检查文件字节、checkpoint 引用、持久状态、实际派发次数及错误响应。证据与状态按实际验证覆盖维护。

## Actual Worktree Identity Determines Admission

- 风险：路径别名漏掉冲突，或 common-dir 导致独立 checkout 无谓串行。
- 前置状态：两个真实 run，分别使用同一 workspace、不同记录指向同根、子目录、大小写、junction / symlink、同仓库独立并列及嵌套 checkout；另建含仓库的非 Git 父目录。
- 触发：交错启动共享执行、确认恢复、删除或重新绑定目录，在检查点后新建嵌套 checkout。
- 必须成立：同实际根相互排斥破坏性操作；独立 checkout 可以并行；活跃非 Git 父目录与子仓库恢复冲突；新嵌套 checkout 在写入前拒绝或安全跳过；身份变化或不可验证时拒绝破坏性操作；物理目录可确认时允许普通共享执行，无法确认其 Git 身份的持有者保守阻止独占。
- 禁止结果：同根别名绕过许可、删除嵌套 checkout 内文件、部分回滚、对独立 checkout 全局串行。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 同根别名归一及身份变化拒绝 | [物理身份](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/utils/src/path/physical_directory.rs#L118)与 [Windows junction](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/utils/src/path/physical_directory.rs#L158)；[不同 workspace 的真实双 run](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/script_engine_tests.rs#L2521)；[损坏 Git 元数据下共享与独占冲突](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/worktree_admission/tests.rs#L257)；尚缺实际身份替换后的公开入口交错 | `Partial` |
| 并列及嵌套独立 checkout、非 Git 父根冲突 | [独立 checkout 及父根冲突](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/worktree_admission/tests.rs#L42)；尚缺全部组合的双 run | `Partial` |
| 脚本进入另一 checkout 时，派发前取得目标 checkout 的共享资格，持有至进程树停稳 | [实际嵌套 cwd workflow 与试跑](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/operations/script_dry_run.rs#L228)；已验证真实工作流派发与试跑受理、活跃脚本阻止目标 checkout 独占；尚缺目标 checkout 公开恢复请求及脚本停稳后重新受理的同一次交错 | `Partial` |
| 新增嵌套 checkout 安全处理 | [预览后新增嵌套 checkout 零写入](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/gitlancer/tests/checkpoint_confirmation.rs#L656)；尚缺公开回滚入口及检查点后、预览前新建 checkout 的交错 | `Partial` |

决策依据：D1、不变量 1、2。

## Shared Execution And Exclusive Recovery Interleave Safely

- 风险：检查与派发之间竞态，普通执行被不必要阻塞。
- 前置状态：同根真实双 run，分别控制活跃、等待输入、待重试、已受理未派发、取消未停及已获独占未写入；准备不同根作为对照。
- 触发：普通开始、重启、Keep、调试确认、交互继续、自动重试、聊天及 AI 诊断、试跑，与 checkpoint/nodeFiles 和显式恢复双向交错；同时尝试两次恢复。
- 必须成立：共享执行实际重叠；现有计划重试继承资格；独占期间其他共享入口立即返回统一忙错误；同根两请求最多一方独占；拒绝零文件、checkpoint、运行状态及派发副作用；取消仅影响本 run。
- 禁止结果：恢复期间另一执行访问目标根，等待式全局串行，冲突释放后旧请求自动覆盖文件。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 同根实际双 run 重叠、成功取消隔离和不同根并行 | [实际双 script 重叠与取消隔离](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/script_engine_tests.rs#L2515)；[separate-git-dir](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/script_engine_tests.rs#L2526) 与 [submodule](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/script_engine_tests.rs#L2531) 的同根双 run；尚缺不同 checkout 两个实际 run 并行 | `Partial` |
| 共享/独占双向交错及同根双恢复 | [公开恢复 barrier 拒绝另一侧操作](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L785)；[活跃双 run 阻止 checkpoint](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/script_engine_tests.rs#L2515) | `Covered` |
| 各执行入口共享、持久待派发义务不丢失 | [实际脚本和试跑](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/operations/script_dry_run.rs#L228)；[启动恢复持久定时义务](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/db/src/repository/scheduled_run.rs#L777)；[实际聊天 turn 与回滚](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/session/binding_plugin_tests.rs#L287)；尚缺诊断、等待输入和自动重试逐入口交错 | `Partial` |

决策依据：D2、D3、不变量 1–5。

## Confirmation Binds Current File Differences

- 风险：另一运行在预览后写完并已结束，过期确认覆盖其文件。
- 前置状态：带未跟踪新增路径及修改文件的真实 Git 根，已生成 checkpoint/nodeFiles 或显式恢复预览。
- 触发：B 写入并结束释放后，A 提交旧确认；另测 A 重新预览并确认。
- 必须成立：确认覆盖路径和当前内容；在独占内重算不一致时零写入、零运行副作用并要求重新预览；新有效确认可按规则执行，逐路径复核外部编辑行为。
- 禁止结果：用脚本确认替代文件确认、覆盖 B 完成后的字节、删除预览后新增文件。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| checkpoint、nodeFiles 与显式恢复拒绝过期文件确认并支持重试 | [两种续跑过期确认及新确认](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L785)；[显式恢复过期和重试](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L19) | `Covered` |

决策依据：D3、不变量 4、6。

## Ora Mutations And Cleanup Share The Same Admission

- 风险：绕过统一身份的写入口破坏独占，或队列等待妨碍共享执行。
- 前置状态：真实工作树处于共享执行或独占阶段，准备文件面板、Git、AI 诊断、定时任务、worktree 清理和任务删除入口。
- 触发：操作与恢复并发，冲突后再次调度清理或定时任务。
- 必须成立：普通文件面板和 Git 写入短时共享；移动或删除工作树根及其祖先目录须一次取得所有受影响工作树的独占许可；AI 按 turn 共享；清理独占；冲突立即返回或保留后台义务，后续共享不被等待中的清理阻塞；错误含持有者类型、名称、ID、状态且界面可定位。
- 目录反例：嵌套 checkout 有活动执行时，从父工作区删除或移动其祖先目录被拒，原目录、文件字节和工作树身份保持原样；已试拿的其他许可全部释放，停稳后重新受理可成功。
- 禁止结果：独占期间文件/Git 写入，清理冲突丢任务，定时任务因忙被结算失败，排队旧恢复或自动取消他人。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 文件面板、Git、AI 诊断与其他执行入口互斥 | [实际 Git 别名写入](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workspace/git_capability_tests.rs#L201)；[实际脚本和试跑](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/operations/script_dry_run.rs#L228)；尚缺所有文件面板写入和 AI 诊断交错 | `Partial` |
| 活跃嵌套 checkout 拒绝祖先目录移动和删除；多根受理失败无副作用且释放全部本次许可 | [实际嵌套 checkout 目录移动拒绝](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workspace/git_capability_tests.rs#L519)；[祖先和多根协调](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/worktree_admission/tests.rs#L42)；尚缺文件面板删除和所有试拿资格的公开操作验证 | `Partial` |
| 清理、任务删除与定时任务的冲突重试以及无写者等待阻塞 | [实际清理留队并重试](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/git_cleanup/tests.rs#L474)；[定时义务启动恢复](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/db/src/repository/scheduled_run.rs#L777)；尚缺真实定时冲突与任务删除组合 | `Partial` |
| 忙错误持有者详情、导航、重试 | [忙持有者、重新预览和导航](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/packages/app-shell/src/features/workflow-run/rollback-recovery-dialog.test.tsx#L132)；[后端公开冲突](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L785)；尚缺完整前后端联跑 | `Partial` |

决策依据：D2、D4、不变量 1、3、4。

## Release Requires Owner And Generation Specific Evidence

- 风险：过早释放或永久泄漏，旧回调释放新代次，共享资格和独占之间存在空窗。
- 前置状态：受控 Agent turn、真实脚本进程树、数据库等待义务、取消超时、旧代次与重启后的启动清理；准备同/换快照恢复成功以及快照、写入或事务失败。
- 触发：取消、最终 prompt 响应（含 Cancelled）、CLI 退出、脚本树退出、撤销等待义务、进程重启、独占提交后派发。
- 必须成立：按 D4 各类证据释放；取消超时显示停止未确认，最终响应或 CLI 退出自动解除，仍未确认提示重启；在取得 `instance.lock`、完成启动清理和重建义务、确认旧 reaper 清理完成前不开放破坏性准入；成功恢复原子降级共享，失败保留必要 checkpoint 及未停稳资格。
- 重启反例：暂停旧 reaper 清理，让新实例取得 `instance.lock` 并完成数据库启动清理及义务重建，仍拒绝回滚、恢复和清理且零副作用；普通启动和共享执行可继续。旧 reaper 清理完成释放独立锁后，破坏性操作可重新受理。
- 禁止结果：单凭 stop_session 成功、终态或超时释放，旧代次误释放，写入未停提前开放或独占转共享空窗。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| Agent、脚本、等待义务的停稳证据及迟到回调 | [ACP 迟到终结证据](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/acp/src/pending.rs#L148)；[迟到脚本退出](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/admission.rs#L309)；[真实 Agent 迟到 Cancelled 响应前后公开恢复](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/session/binding_plugin_tests.rs#L287)；尚缺 DB 等待义务联跑及脚本执行到占用登记的接线验证 | `Partial` |
| 脚本迟到退出独立释放实际工作树资格；普通取消首次清理完成且该次全部尝试确认后解除本 run fence，证据缺失时 fence 保持 | [物理资格迟到证据](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/admission.rs#L309)；[真实两 run 和脚本树独立门禁](https://github.com/ora-space/desktop/blob/fe6b7c905e1ab16aea16ead3f1cc02ddb8809450/crates/backend/src/workflow/run/late_cancel_tests.rs#L246)；[物理资格独立释放仍拒绝未确认 run](https://github.com/ora-space/desktop/blob/fe6b7c905e1ab16aea16ead3f1cc02ddb8809450/crates/backend/src/workflow/run/script_engine_tests.rs#L609)；普通取消细节见[迟到脚本停稳核心用例](late-script-stop-cancel-fence.md) | `Covered` |
| 重启恢复与未确认用户出路 | [旧代次门禁](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/worktree_admission/tests.rs#L146)；[真实 reaper](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/apps/ora-reaper/tests/reaper.rs#L65)；尚缺完整 Desktop 重启和用户界面验证 | `Partial` |
| 旧 reaper 清理未完成时拒绝破坏性准入，普通共享执行可继续，停稳后重新受理 | [真实旧 reaper 两代清理](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/apps/ora-reaper/tests/reaper.rs#L65)；[共享放行和独占拒绝](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/worktree_admission/tests.rs#L146)；尚缺实际 Desktop 启动清理交错 | `Partial` |
| 续跑降级原子性、失败清理与恢复来源 | [资格原子降级和代次](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/worktree_admission/tests.rs#L184)；[真实 SQLite/Git 恢复交错](https://github.com/ora-space/desktop/blob/21dea7bf3981e4d18b24d94cb8c0c77a57c32098/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L785)；尚缺全部故障注入及提交后调度交错 | `Partial` |

决策依据：D3、D4、不变量 3、5、7。
