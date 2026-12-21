# 脚本迟到停稳证据解除普通取消门禁

决策依据：[脚本迟到停稳证据解除对应运行的普通取消门禁](../../../../decisions/desktop/core/workflow/20261221-late-script-stop-cancel-fence.md)。

使用真实 SQLite、公开取消、续跑、整次重启、恢复、删除和调试入口以及可控真实脚本进程树。由等待 barrier 控制交错位置，允许驱动结束与底层进程树退出分别发生。记录文件、checkpoint、节点/运行状态、派发数、fence 及运行详情中的停止未确认提示。

## Late Exit Evidence Releases Only Its Own Cancellation

- 前置：普通取消固定真实脚本尝试，首次停止等待超时并进入 StopFailed。
- 触发：脚本真实进程树迟到退出；多脚本分次退出；另设退出发生于首次等待超时之后、StopFailed 锁存之前。
- 必须成立：退出事实可重读，首次原有清理完成后且全体尝试确认才解除；续跑、恢复、重启等可重新受理，重新读取运行详情时提示消失。
- 禁止结果：部分退出或重复取消提前放行；漏掉交接前已发生的真实退出；自动执行旧请求。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 单脚本真实迟到退出后，公开续跑、恢复、重启入口可重新受理；运行详情不再报告停止未确认 | [单脚本迟到退出后详情门禁消失且可删除](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L496)、[首次清理完成前退出后的续跑、恢复和重启](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L385)、[多运行续跑](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L246)、[运行详情自动轮询](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L2293)。尚缺单脚本从 `StopUnconfirmed` 解除后重新受理续跑、恢复和重启的直接验证。 | `Partial` |
| 两个脚本分别确认，全部退出才解除 | [两个脚本分次退出及另一个 run](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L246) | `Covered` |
| 超时后、StopFailed 锁存前已退出，且首次清理后才允许解除 | [实际进程树退出后仍保持 Stopping，直到首次清理完成](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L385)、[结算时读取已关闭信号中保留的退出事实](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/cancel_fences.rs#L374)。尚缺先报告停止超时、再确认真实退出、最后结算 fence 的受控交错。 | `Partial` |
| 重复取消终态 run 不替换代次、不清除 fence | [已终态公开重复取消后门禁保持且仍可由原脚本证据解除](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L246)、[信号关闭后重复取消仍拒绝重启](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L521)。尚缺重复取消前后直接比较 fence 代次的断言。 | `Partial` |

决策依据：D1–D2，不变量 1–5。

## Unknown Or Stale Evidence Never Releases A Fence

- 前置：已终态运行仍有停止失败 fence；另一运行拥有独立 fence；可在第一代真实停稳后启动第二代取消。
- 触发：进程仍活、驱动登记消失、future 完成、信号关闭、旧代回调及其他运行证据。
- 必须成立：只有对应尝试实际退出证据可结算；每代最多一个后台等待者，结束与代次、fence 或应用生命周期一致；旧代及其他运行的证据不解除当前 fence。
- 禁止结果：超时兜底放行、把信号关闭或 DB 终态视作退出。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 进程存活且登记撤下、驱动结束或通知关闭时仍拒绝受 fence 约束的操作 | [真实进程树和关闭通知](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L521)、[撤下驱动事实](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/script/tests.rs#L1248)、[驱动无证据消失](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/script/tests.rs#L1271) | `Covered` |
| 旧回调与重新运行后的新取消交错，其他 run fence 不受影响 | [旧回调已收齐证据且等待 run gate 时，新代次 StopFailed 仍独立](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/cancel_fences.rs#L302)、[两个实际 run 隔离](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L246)、[实际重启](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L385)；尚缺公开重启后第二次取消与旧回调交错的同一端到端用例 | `Partial` |
| 同代重复结算最多一个等待者，fence 被替换或解除后旧等待者退出 | [同代仅一个等待者、替换后退出](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/cancel_fences.rs#L265)、[owner 关闭](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/cancel_fences.rs#L354)、[旧回调最终身份检查](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/cancel_fences.rs#L302) | `Covered` |

决策依据：D1–D2，不变量 1–3。

## Physical Worktree And Run Fence Remain Independent

- 前置：共享实际工作树上有普通取消的脚本、另一个 run 或尚未停稳 Agent。
- 触发：脚本全体晚到退出而工作树仍被其他持有者占用；另轮工作树资格释放但普通取消停稳证据仍不全。
- 必须成立：单 run fence 解除后，工作树独占依然拒绝被其他持有者占用的回滚/恢复；工作树独立释放也不放行仍有 fence 的续跑或调试。允许的删除仍按归档和运行身份规则受理。解除 fence 只改变准入及提示。
- 禁止结果：解除任一门禁隐式释放另一门禁，改文件、创建 checkpoint、修改运行业务状态或重新派发。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 两个方向的独立门禁在真实共享工作树和公开恢复、续跑、调试、删除入口有效 | [其他真实 run 仍占用时公开恢复拒绝，解除后续跑与删除](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L246)、[物理独占已可拿到但 StopFailed 仍拒绝 restart/resume](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/script_engine_tests.rs#L609)、[续跑及恢复受调试 fence 拒绝，恢复受普通取消 fence 拒绝](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/debug_fence_tests.rs#L154)、[普通取消拒绝调试](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/script_engine_tests.rs#L1928)；尚缺同一真实迟到脚本与未停稳 Agent 的组合，以及解除后公开调试的直接交错证据 | `Partial` |
| 自动解除 fence 不改文件、不建 checkpoint、不派发，运行状态不变 | [比较实际详情、文件字节及全部 Git refs，确认没有旧请求派发](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L246) | `Covered` |

决策依据：D2，不变量 4–5。
