# 局部调试共同派发范围

## Debug Confirmation Must Use One Potential Dispatch Scope

### 风险

用户改道时废弃路径的依赖会阻断可执行的新路径；遗漏未知条件、后续 foreach 项或待重放成员会在运行产生副作用后暴露缺失依赖。旧预览及意外派发也可能使精确身份边界失效。

### 前置状态与触发

构造可调试的当前快照根级 Condition、foreach 成员和 Loop 成员，完成真实局部调试预览及确认。快照切换场景中，在历史执行节点配置尚未冻结的 Skill，待调试目标须在当前快照下有可调试的执行记录。换快照前执行且被保留的 Condition 不能作为预览目标。另构造内联脚本缺失确认或解释器、旧预览、过时读集及已受理请求的恢复场景。

### 必须成立

- 已预测改道时，明确废弃旧分支的缺失 Skill 或脚本确认不阻断新分支；新分支和可达交汇节点仍需要确认。受理后的运行级脚本门禁沿有效预测排除废弃分支，真实决策产生后沿实时分支投影；重新选择脚本或整次重启时校验对应范围。
- 根级 Condition 的用户全局变量满足稳定性证明时允许确定改道；证明或读集失效时保守保留两路或拒绝过时预览，即使当前条件求值仍相同。独立 Loop 轮次池的命名空间不阻断根级证明。
- 无预测时保守覆盖完整下游；重建 Loop、foreach 后续项与 while 后续轮（均包括目标前的成员）及保留 owner 的 foreach/while 待重放位置均检查缺失依赖。
- Skill 与脚本确认使用同一份持久规划。有效脚本配置按实际位置和修订断点枚举。
- 保留 foreach owner 的来源数组缩短后，运行级脚本门禁仍校验已开始且未结算的最高越界项的待派发脚本；只剩该项时跳过其中已结算的保留脚本，撤回的脚本继续确认，逐尝试精确指纹门禁照常生效。
- 确认拒绝无新操作及修订；已解析精确 Skill 与修订原子保存。集合外意外派发的启用但未冻结 Skill 在执行前拒绝。
- 待确认旧预览缺少集合返回 StalePreview。父工作流存在时，已受理操作按原凭据幂等回读和恢复。父工作流删除后，调试预览、脚本材料查询与提交均拒绝，归档拒绝优先于提交幂等回读，历史查询可读。

### 禁止结果

废弃旧分支阻塞确定可执行的改道；遗漏后续项或待重放位置；缺依赖仍认领或产生部分冻结；意外派发临时选择同名 Skill；旧预览自动回退为 fence 与 schedule 并集。

### 验证义务与证据

| 义务 | 主线证据或缺口 | 状态 |
| --- | --- | --- |
| 真实调试确认验证已知改道的旧分支缺 Skill 允许，新分支及交汇节点缺失拒绝；无预测时旧分支缺失也拒绝 | [已知改道与两类交汇](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/debug_tests/reroute.rs#L8)、[未知条件缺 Skill 拒绝](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/debug_tests/reroute.rs#L167)、[历史生产者变更后保留两路](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/debug_tests/reroute.rs#L232) | Covered |
| 稳定用户全局输入的根 Condition 改道排除废弃分支，声明值或命名空间有歧义时保守保留；全局读集变化拒绝旧预览；运行级门禁复核同一证明 | [稳定改道与读集失效](https://github.com/ora-space/desktop/blob/60dcad10e93adc6dab4698c83f5566180ba9283d/crates/backend/src/workflow/run/debug_tests/reroute.rs#L331) 经真实调试预览、确认与调度验证废弃分支缺 Skill 不阻断；fixture 注入不被条件引用的全局值变化，确认旧预览过期、重新预览保守保留两路且缺依赖拒绝。[DB 层运行级证明与 scope 隔离](https://github.com/ora-space/desktop/blob/60dcad10e93adc6dab4698c83f5566180ba9283d/crates/db/src/workflow_debug/script_scope/condition_prediction.rs#L115) 验证候选声明值、额外池条目及根节点 ID 冲突的保守回退、独立 Loop 轮次池同名前缀不阻断稳定预测。 | Covered |
| foreach 后续项、while 后续轮目标前成员、重建 Loop、foreach 与 while 待重放成员缺 Skill 均在认领前拒绝 | [foreach 后续项前缀](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/debug_tests/foreach/boundaries.rs#L396)、[Loop 重建](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/debug_tests.rs#L641)、[停靠 foreach 待重放](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/debug_tests/foreach/boundaries/recovery.rs#L62)、[停靠 while 待重放](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/debug_tests/recovery_races.rs#L372)。while 后续轮目标前成员缺 Skill 的独立真实入口证据仍缺。 | Partial |
| 真实脚本预览和确认跳过确定废弃分支，继续检查共同集合内的全部有效配置 | [真实范围确认与失效回读](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L319)、[真实配置编辑及重试](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L727)、[DB 层 foreach 修订断点与实际项数边界枚举](https://github.com/ora-space/desktop/blob/471ab92813f9e0d55876c761d51fec8003efc8eb/crates/db/src/workflow_debug/script_scope.rs#L841)、[真实 foreach 末项与后续项确认](https://github.com/ora-space/desktop/blob/471ab92813f9e0d55876c761d51fec8003efc8eb/crates/backend/src/workflow/run/debug_tests/foreach/boundaries/recovery.rs#L328)、[真实 foreach 多修订精确源码与指纹确认](https://github.com/ora-space/desktop/blob/aa0812ef822d6dde26944ef7f2fa10e5bf10232f/crates/backend/src/workflow/run/debug_tests/foreach/boundaries.rs#L444)。真实入口验证了末项保留脚本无需确认、后续项的不同有效配置须分别按指纹确认。数组缩短后的边界有 DB 层证据，已有待重放项仍纳入确认范围，已结算的保留脚本仍跳过。while 等其他复合实际位置、调试预览与确认入口对 foreach 来源数组缩短及来源可能重算时保守枚举的直接入口证据仍缺。运行级门禁的来源缩短现有项见下方独立义务。 | Partial |
| 快照恢复保留 foreach owner 时来源变短，运行级门禁仍校验未结算的现有越界项的待派发脚本；本项已结算的保留脚本不再阻断后续节点，逐尝试精确确认有效 | [调试停靠、快照恢复与越界当前项门禁](https://github.com/ora-space/desktop/blob/266c594025523a8c3812113efacaae6b0b371e5a/crates/backend/src/workflow/run/debug_tests/foreach/boundaries/parallel.rs#L186)。真实调试停靠与快照恢复保留第 2 项的成功前缀，新数组长度为 1；fixture 模拟导入来源缺少确认，运行级与逐尝试门禁均拒绝，持久匹配指纹后通过生产门禁实际调度第 2 项。脚本完成后模拟确认记录缺失，运行级枚举为空并完成剩余节点；不启动额外越界项。 | Covered |
| 已受理的根 Condition 改道在真实决策产生前，运行级脚本门禁不让废弃旧分支缺失的内联确认阻断 run；重新选中脚本时拒绝提交直到重新确认，整次重启仍检查全范围 | [真实调试受理与运行门禁回归](https://github.com/ora-space/desktop/blob/c941648ba2a52e0cb951fb0d3ee6ef8ef16fb47b/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L426)。测试通过 fixture 模拟仍存活工作流的历史确认记录缺失，先通过公开入口执行并结算旧分支，再模拟缺失，验证改道成功、重新选择与整次重启拒绝、重新确认后脚本实际执行成功。 [独立修订、预测失效及普通恢复边界](https://github.com/ora-space/desktop/blob/c941648ba2a52e0cb951fb0d3ee6ef8ef16fb47b/crates/db/src/workflow_debug/tests.rs#L1126)验证多个活动收据的作用域、无关脚本保留和失效回退。 | Covered |
| 调试预览的解释器预检跳过确定废弃分支及同一脚本节点已结算且保留的轮/项；共同集合内仍可能派发的位置缺少其有效配置所需的解释器时，预检拒绝 | [确定废弃分支跳过、可能分支缺解释器拒绝](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L483)、[确认阶段再次核对解释器](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L415)、[真实 foreach 末项与后续项解释器隔离](https://github.com/ora-space/desktop/blob/471ab92813f9e0d55876c761d51fec8003efc8eb/crates/backend/src/workflow/run/debug_tests/foreach/boundaries/recovery.rs#L328)、[真实 foreach 保留前缀与多修订解释器复检](https://github.com/ora-space/desktop/blob/aa0812ef822d6dde26944ef7f2fa10e5bf10232f/crates/backend/src/workflow/run/debug_tests/foreach/boundaries.rs#L444)。已通过真实入口验证保留的 foreach 旧脚本不阻断预览、缺少仍可派发位置所需解释器及确认后解释器消失均拒绝；while 已结算且保留轮次的直接入口证据仍缺。 | Partial |
| 持久集合与读集复核，缺字段的旧预览返回 StalePreview，已受理操作仍可幂等回读及恢复 | [旧预览拒绝与旧受理幂等](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/db/src/workflow_debug/tests.rs#L246)、[变更读集拒绝且无副作用](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/debug_tests.rs#L1133)、[真实运行重启恢复](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/debug_tests/lifecycle.rs#L643) | Covered |
| 精确冻结与生效修订原子保存，失败回滚；集合外意外派发未冻结 Skill 时拒绝且不按同名解析 | [确认入口精确身份](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/debug_tests.rs#L1237)、[修订事务失败回滚与精确冻结](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/db/src/workflow_debug/tests.rs#L1580)、[最终派发门禁拒绝集合外未冻结 Skill](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/executor.rs#L1047) | Covered |
| 父工作流归档后预览、脚本材料查询及提交拒绝，归档拒绝优先于幂等回读，归档历史仍可读取 | [真实归档交叉回归](https://github.com/ora-space/desktop/blob/7ad62c6780ab4e852ca3d0e641ae9a253d75e38d/crates/backend/src/workflow/run/operations/debug_script_confirmation_tests.rs#L520)、[只读归档入口验证](https://github.com/ora-space/desktop/blob/36cd2e7b50d976ae0d5032129938e842e88b1b50/crates/backend/src/workflow/run/script_confirmation_tests.rs#L1654)。归档后的原请求幂等重试仍缺直接入口证据。 | Partial |

### 决策依据

[局部调试按共同的可能派发范围冻结 Skill 与确认脚本](../../../../decisions/desktop/core/workflow/20261219-debug-dispatch-scope.md) D1、D2。
