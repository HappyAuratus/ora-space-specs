# 回滚前 checkpoint 原始文件字节保真

决策依据：[续跑在回滚前验证恢复点的原始文件字节](../../../../decisions/desktop/core/workflow/20261221-pre-rollback-checkpoint-byte-fidelity.md)。用真实 Git、SQLite、公开续跑和显式恢复入口检查回滚、错误、文件内容、索引和运行状态。以下链接为代表性实际产品测试。

## Pre-Rollback Fidelity Must Reject Before Any Write

- 风险：Git clean/checkout 过滤器、换行转换、忽略规则、链接或属性上下文遗漏、改变原始文件字节。
- 前置：已取消或失败的真实 run，生成 checkpoint/nodeFiles 回滚计划，依次放置可还原路径与不可还原路径。覆盖同快照和换快照，有损过滤器、core.autocrlf=true 的 LF/混合换行、被忽略文件、符号链接、多重硬链接、大文件及变化的属性上下文。
- 触发：实际提交回滚确认，准备创建前置 checkpoint 和执行按步写入。
- 必须成立：所有步骤的固定路径在写入前整体验证。失败指出具体路径和原因、无新的有效 checkpoint，已知原文件和索引逐字节保持，运行及节点状态不变、无派发。Keep 可独立继续。确认和身份复核失败同样零写入。
- 禁止结果：边校验边写、按大小跳过、将 filter 后内容等同原始字节、启用未验证候选。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 真实有损过滤器、LF/混合换行及忽略文件拒绝整个回滚；可还原文件先于失败文件仍零写入 | [LF/混合换行](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L167)、[过滤器及忽略文件](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L198)、[换快照](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L464)；去除保真门禁的反例使前两项测试失败 | `Covered` |
| 链接、属性或其他身份/内容不明确时整体拒绝，Keep 可继续 | [真实硬链接与 Keep](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L529)、[未来属性上下文](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L648)、[Windows 属性路径别名](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/recovery.rs#L505)（仅 Windows 分支）、[UI 选择 Keep](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/packages/app-shell/src/features/workflow-run/resume-run-dialog.test.tsx#L287)、[UI 具体路径](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/packages/app-shell/src/features/workflow-run/resume-run-dialog.test.tsx#L327)、[真实符号链接与悬空符号链接拒绝两种回滚并保留 Keep](https://github.com/ora-space/desktop/blob/bf48c1b42d0b7fd8785be51ccbda4dc5e067b2f1/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/admission_evidence.rs#L16)（仅 Unix） | `Covered` |
| 按 `nodeFiles` 实际有序变更的祖先属性验证上下文。未变更的历史有损属性及互不影响的目录属性允许安全回滚。实际生效的有损规则、重复属性写入、未证明的多个祖先组合，以及删除已暂存的属性文件后可能回退到真实索引的情形，均在首次写入前拒绝 | [历史规则、实际规则与跨步骤祖先](https://github.com/ora-space/desktop/blob/8c19c885bffaa1d2b8a5a646cd52c127506347f5/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/ordered_attributes.rs#L74)、[祖先组合与索引 fallback](https://github.com/ora-space/desktop/blob/8c19c885bffaa1d2b8a5a646cd52c127506347f5/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/ordered_attributes.rs#L191)、[独立目录属性正例](https://github.com/ora-space/desktop/blob/8c19c885bffaa1d2b8a5a646cd52c127506347f5/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/ordered_attributes.rs#L229) | `Covered` |
| 80 MiB 有损文件仍拒绝整个回滚，指出失败路径和原因，并允许 Keep 保留原始字节 | [大型文本有损换行拒绝与 Keep](https://github.com/ora-space/desktop/blob/52c6275f07b1f1921bcc05b102220b4d4b3098b5/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/candidate_evidence.rs#L275) | `Covered` |
| 候选创建后、首次写入前外部内容或物理工作树身份变化时零写入，索引、运行及节点状态、实际脚本执行见证计数和旧有效来源保持，未生效候选不能预览 | [候选创建后真实外部改写（两种回滚模式）](https://github.com/ora-space/desktop/blob/aeba61ee5443ebfd6b546a0c5a4df99865819318/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/candidate_evidence.rs#L168)、[候选创建后替换物理目录，文件字节相同](https://github.com/ora-space/desktop/blob/aeba61ee5443ebfd6b546a0c5a4df99865819318/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/candidate_evidence.rs#L305) | `Covered` |
| 可逆 CRLF 文本、二进制、原本不存在和可还原新文件正常回滚 | [可逆 CRLF 与二进制](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L349)、[固定路径范围](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L236)、[原本已删除文件、UTF-16LE 可逆编码与 80 MiB 二进制实际回滚后恢复原始存在状态和字节](https://github.com/ora-space/desktop/blob/52c6275f07b1f1921bcc05b102220b4d4b3098b5/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/candidate_evidence.rs#L179) | `Covered` |
| Linux 真实 Git 2.34.1 与现代 Git 均可完成普通 `checkpoint` 和 `nodeFiles` 回滚、随后显式恢复原始字节。缺少目标树属性能力时，回滚创建原本不存在的 `.gitattributes` 或删除当前生效的 `.gitattributes` 会在创建候选和首次写入前返回实际版本、所需版本及路径。创建场景验证 Keep 可继续，具备能力时可回滚创建该文件，再通过显式恢复还原其不存在状态 | [普通回滚及显式恢复](https://github.com/ora-space/desktop/blob/6ded9aadbd49dd1b16df1b22a0207f4d815a7637/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/old_git.rs#L38)、[原本不存在的属性文件](https://github.com/ora-space/desktop/blob/6ded9aadbd49dd1b16df1b22a0207f4d815a7637/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/old_git.rs#L100)、[回滚删除当前属性文件](https://github.com/ora-space/desktop/blob/6ded9aadbd49dd1b16df1b22a0207f4d815a7637/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L772)、[Linux 真实旧 Git CI](https://github.com/ora-space/desktop/blob/6ded9aadbd49dd1b16df1b22a0207f4d815a7637/.github/workflows/pr-tests.yml#L194) | `Covered` |
| Linux 真实 Git 2.34.1 与现代 Git 中，`nodeFiles` 单次记录的属性路径在回滚前和目标树中均缺失，普通文件可回滚并显式恢复原始字节，有暂存属性规则时回滚内容为 CRLF、无规则时为 LF，属性继续缺失且真实索引保持；同一缺失属性路径多次出现在回滚步骤中仍返回 `AttributeContext`，原文件、索引和运行状态保持 | [单次缺失路径正例（含真实索引 fallback）](https://github.com/ora-space/desktop/blob/e1f2f8868349953e17224e26fd0e7101b0a5945a/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/old_git.rs#L100)、[重复缺失属性路径反例](https://github.com/ora-space/desktop/blob/e1f2f8868349953e17224e26fd0e7101b0a5945a/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/ordered_attributes.rs#L209) | `Covered` |

决策依据：D1、D2、不变量 1–3、6。

## Recovery Source Replaces The Prior Source Atomically

- 风险：新候选验证失败后旧恢复点丢失，或已确认范围外文件被覆盖、删除。
- 前置：真实 run 首次部分回滚拒绝，留下有效来源 A；临时 Git 忽略规则包含未受回滚影响的私有文件。另准备候选 B 的保真失败或发布失败、以及能通过验证的候选 C。
- 触发：再次实际回滚，失败后使用公开预览和恢复入口尝试 A、B；另以 C 完成验证、复核和发布后制造部分回滚失败；改变 .gitignore 后执行显式恢复。
- 必须成立：B 失败时零写入，A 保留原有资格，B 即使知道 oid 也拒绝；C 与已验证固定集合原子取代 A，部分回滚失败返回 C，只恢复集合内路径，计划外私有文件及其他差异保留。重启后范围及资格保持。
- 禁止结果：先废弃旧来源再验证、候选未经生效可访问、从整个 Git 树重新扩大恢复集合。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 旧有效点保留、未生效候选不能预览 | [真实候选与固定范围](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L236)、[候选创建和发布失败](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L572)、[未生效候选拒绝公开预览，旧来源仍可恢复](https://github.com/ora-space/desktop/blob/aeba61ee5443ebfd6b546a0c5a4df99865819318/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/candidate_evidence.rs#L168)、[相同时间的独立恢复点](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/rollback_tests.rs#L328) | `Covered` |
| 恢复执行入口按来源资格拒绝未生效候选，即使持有与候选及当前文件状态匹配的有效确认或旧来源确认 | [候选有效确认和旧来源确认均被实际恢复入口拒绝，精确检查 `WorkflowRunNotResumable`，拒绝后以公开预览正对照核验候选确认](https://github.com/ora-space/desktop/blob/aeba61ee5443ebfd6b546a0c5a4df99865819318/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/candidate_evidence.rs#L81) | `Covered` |
| 新来源验证并生效后发生实际部分回滚失败，错误携带新 oid，旧来源的预览和实际恢复被拒绝，新来源可恢复本次原始状态 | [先删除前一文件，再外部改写后一文件，使用新来源恢复两处](https://github.com/ora-space/desktop/blob/52c6275f07b1f1921bcc05b102220b4d4b3098b5/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/candidate_evidence.rs#L134) | `Covered` |
| 缺失目标文件重建前复核恢复后的属性上下文 | [真实显式恢复及属性复核](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L672) | `Covered` |
| 改写 .gitignore 后计划外文件保持，重启后持久化路径范围保持 | [改变忽略规则及重启恢复](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L236) | `Covered` |
| 直接恢复来源在现代 Git 及 Linux 实际 Git 2.34.1 下正确解析，包括关联工作树；拒绝链式引用，即使最终对象和已确认参数匹配，拒绝异常 loose ref，候选引用删除、改写或读取验证失败保持旧来源，旧 Git 不可执行的历史属性恢复仍保留预览与来源资格 | [公开恢复链式拒绝与正常恢复](https://github.com/ora-space/desktop/blob/6ded9aadbd49dd1b16df1b22a0207f4d815a7637/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/old_git.rs#L38)、[共享 Git 目录与链式引用](https://github.com/ora-space/desktop/blob/6ded9aadbd49dd1b16df1b22a0207f4d815a7637/crates/gitlancer/tests/checkpoint.rs#L39)、[旧 Git 异常 loose ref](https://github.com/ora-space/desktop/blob/6ded9aadbd49dd1b16df1b22a0207f4d815a7637/crates/gitlancer/tests/checkpoint.rs#L104)、[候选失败保持旧来源](https://github.com/ora-space/desktop/blob/6ded9aadbd49dd1b16df1b22a0207f4d815a7637/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L635)、[历史属性恢复](https://github.com/ora-space/desktop/blob/6ded9aadbd49dd1b16df1b22a0207f4d815a7637/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/old_git.rs#L147) | `Covered` |
| Linux 真实 Git 2.34.1 显式恢复会变更属性的历史来源时，在创建 `pre-restore` 快照前返回升级诊断，且不写入工作树 | [历史属性恢复](https://github.com/ora-space/desktop/blob/6ded9aadbd49dd1b16df1b22a0207f4d815a7637/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity/old_git.rs#L147) 验证升级错误及原状态保持，尚未直接验证快照未创建 | `Partial` |

决策依据：D1、D2、不变量 4–6。

## Repeated Path Writes Revalidate The Last Observed State

- 风险：多步 nodeFiles 回滚重复写同一路径时错误拒绝，或覆盖外部夹入的新字节。
- 前置：真实 Git 回滚计划两个步骤覆盖同一路径；初始状态可由新备份再现。设置第一步写入后 barrier。
- 触发：无外部写入时继续第二步；另一轮在第一步后外部改写，再继续第二步。
- 必须成立：第一步对初始确认复核，第二步对第一步写后立即记录的状态复核；正常多步恢复成功；外部修改时立即停止、保留相关文件与运行原状态、返回本次有效恢复点，经重新确认可恢复。
- 禁止结果：第二步仍比较初始状态、重新扩大路径集合、自动覆盖外部修改、返回未验证候选。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 正常两次写同一路径完成，外部介入时停止且返回本次可用来源 | [重复路径正常及外部干预](https://github.com/ora-space/desktop/blob/5717a21d6af4407e19b089961e562b949965d663/crates/backend/src/workflow/run/script_confirmation_tests/backup_fidelity.rs#L368) | `Covered` |

决策依据：D1、D3、不变量 3–5。
