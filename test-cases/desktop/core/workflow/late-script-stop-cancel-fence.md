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
| 单脚本真实迟到退出后，公开续跑、恢复、重启入口可重新受理；运行详情不再报告停止未确认 | [单脚本 StopUnconfirmed 后真实退出、详情解封、同一回滚请求重试、显式恢复、公开重启和续跑及派发完成](https://github.com/ora-space/desktop/blob/fce1b17bf92e84bd6e89319bdb7f9c28c3530360/crates/backend/src/workflow/run/late_cancel_tests/combinations.rs#L66)、[单脚本详情门禁消失且可删除](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L496)、[运行详情自动轮询](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/packages/app-shell/src/features/workflow-run/workflow-run-workspace.test.tsx#L2293) | `Covered` |
| 两个脚本分别确认，全部退出才解除 | [两个脚本分次退出及另一个 run](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L246) | `Covered` |
| 超时后、StopFailed 锁存前已退出，且首次清理后才允许解除 | [公开取消已提交 Stopping，驱动报告失败并撤登记后真实进程树退出，run gate 内保持同一代次 Stopping 直到首次结算](https://github.com/ora-space/desktop/blob/fce1b17bf92e84bd6e89319bdb7f9c28c3530360/crates/backend/src/workflow/run/late_cancel_tests/combinations.rs#L192)、[结算时读取已关闭信号中保留的退出事实](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/cancel_fences.rs#L374) | `Covered` |
| 重复取消终态 run 不替换代次、不清除 fence | [真实公开重复取消前后直接比较代次 UUID](https://github.com/ora-space/desktop/blob/fce1b17bf92e84bd6e89319bdb7f9c28c3530360/crates/backend/src/workflow/run/late_cancel_tests/combinations.rs#L257)、[信号关闭后重复取消仍拒绝重启](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L521) | `Covered` |

决策依据：D1–D2，不变量 1–5。

## Unknown Or Stale Evidence Never Releases A Fence

- 前置：已终态运行仍有停止失败 fence；另一运行拥有独立 fence；可在第一代真实停稳后启动第二代取消。
- 触发：进程仍活、驱动登记消失、future 完成、信号关闭、旧代回调及其他运行证据。
- 必须成立：只有对应尝试实际退出证据可结算；每代最多一个后台等待者，结束与代次、fence 或应用生命周期一致；旧代及其他运行的证据不解除当前 fence。
- 禁止结果：超时兜底放行、把信号关闭或 DB 终态视作退出。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 进程存活且登记撤下、驱动结束或通知关闭时仍拒绝受 fence 约束的操作 | [真实进程树和关闭通知](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L521)、[撤下驱动事实](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/script/tests.rs#L1248)、[驱动无证据消失](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/script/tests.rs#L1271) | `Covered` |
| 公开重启后第二次取消使用独立尝试与代次，旧退出事实和其他 run 不解除该代 | [旧 fence 未解除期间公开重启拒绝，解除后真实重启并第二次公开取消、不同尝试及代次、旧事实仍为真且新 fence 保持、另一个 run 隔离](https://github.com/ora-space/desktop/blob/fce1b17bf92e84bd6e89319bdb7f9c28c3530360/crates/backend/src/workflow/run/late_cancel_tests/combinations.rs#L257) | `Covered` |
| 已取得证据且等待 run gate 的旧回调不得解除较新的 StopFailed | [持有实际 run gate 时旧回调已取得证据，替换后等待者最终身份检查保护新 StopFailed](https://github.com/ora-space/desktop/blob/fce1b17bf92e84bd6e89319bdb7f9c28c3530360/crates/backend/src/workflow/run/operations/cancel_fences.rs#L312)。公开入口的旧 fence 阻止重启直至旧回调完成结算；该替换交错由 fence 内部受控竞争验证，真实公开二次取消由上一条验证。 | `Covered` |
| 同代重复结算最多一个等待者，fence 被替换或解除后旧等待者退出 | [同代仅一个等待者、替换后退出](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/cancel_fences.rs#L265)、[owner 关闭](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/cancel_fences.rs#L354)、[旧回调最终身份检查](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/cancel_fences.rs#L302) | `Covered` |

决策依据：D1–D2，不变量 1–3。

## Physical Worktree And Run Fence Remain Independent

- 前置：共享实际工作树上有普通取消的脚本、另一个 run 或尚未停稳 Agent。
- 触发：脚本全体晚到退出而工作树仍被其他持有者占用；另轮工作树资格释放但普通取消停稳证据仍不全。
- 必须成立：单 run fence 解除后，工作树独占依然拒绝被其他持有者占用的回滚/恢复；工作树独立释放也不放行仍有 fence 的续跑或调试。允许的删除仍按归档和运行身份规则受理。解除 fence 只改变准入及提示。
- 禁止结果：解除任一门禁隐式释放另一门禁，改文件、创建 checkpoint、修改运行业务状态或重新派发。

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 两个方向的独立门禁在真实共享工作树和公开恢复、续跑、调试、删除入口有效 | [同一真实 checkout 的迟到脚本及尚未停稳 Agent 分别阻挡同一有效回滚请求，两个脚本 fence 解除且 holder 只剩 Agent 时仍拒绝，ACP 终结后实际回滚及显式恢复](https://github.com/ora-space/desktop/blob/fce1b17bf92e84bd6e89319bdb7f9c28c3530360/crates/backend/src/session/binding_plugin_tests.rs#L498)、[单脚本 run 的真实迟到停稳、同一有效确认请求独占重试及公开调试预览](https://github.com/ora-space/desktop/blob/fce1b17bf92e84bd6e89319bdb7f9c28c3530360/crates/backend/src/workflow/run/late_cancel_tests/combinations.rs#L66)、[取消前有效调试提交在 StopUnconfirmed 拒绝，真实停稳后旧预览按正常过期规则拒绝，新有效预览提交 Applied 并实际派发完成](https://github.com/ora-space/desktop/blob/fce1b17bf92e84bd6e89319bdb7f9c28c3530360/crates/backend/src/workflow/run/late_cancel_tests/combinations.rs#L142)、[物理独占已可受理而 StopFailed 仍拒绝 restart/resume/debug](https://github.com/ora-space/desktop/blob/fce1b17bf92e84bd6e89319bdb7f9c28c3530360/crates/backend/src/workflow/run/script_engine_tests.rs#L609)、[续跑及恢复受调试 fence 拒绝，恢复受普通取消 fence 拒绝](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/operations/debug_fence_tests.rs#L154)、[另一真实 run 占用时公开恢复拒绝，解除后续跑与删除](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L246) | `Covered` |
| 自动解除 fence 不改文件、不建 checkpoint、不派发，运行状态不变 | [比较实际详情、文件字节及全部 Git refs，确认没有旧请求派发](https://github.com/ora-space/desktop/blob/ad8eb7a30f2c2c75699de0179668f9867a4cb80d/crates/backend/src/workflow/run/late_cancel_tests.rs#L246) | `Covered` |

决策依据：D2，不变量 4–5。
