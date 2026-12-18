# 工作流续跑依赖范围

## Resume Must Validate Every Potential Dispatch Dependency

### 风险

对已经保留的历史节点检查依赖会使执行恢复不可用。遗漏仍可能派发的节点则会令其他节点产生副作用之后才暴露已知的环境缺失。

### 前置状态与触发

构造失败或取消的运行，分别保留和切换发布快照后续跑。图中同时有已完成的节点、失败节点、尚未执行的后继、条件分支与复合成员；其中配置需要脚本解释器、Skill 或 MCP。

### 必须成立

- 保留完成行且不会重新激活的节点独占的缺失依赖允许续跑。仍可能派发的节点缺失任意三类依赖时，在回滚和派发前返回对应错误，运行和快照保持原状态。
- 重新执行的 Loop、foreach 的待重放后续项、调试结果待撤销的节点和失败路径尚未执行的下游均纳入检查。未进入的已确定非活动路径及完整保留的复合单元无需重查。
- 换快照使用目标图和恢复计划，启动和重启仍检查整图。

### 禁止结果

因确定不会派发的历史节点缺依赖而拒绝续跑；因仅检查当前就绪节点漏掉以后可能派发的节点；缺依赖时先回滚或派发。

### 验证义务与证据

| 义务 | 主线证据或缺口 | 状态 |
| --- | --- | --- |
| 同快照和换快照，分别验证已完成及待派发节点缺少解释器、Skill、MCP 的行为 | [同/换快照三类依赖](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/crates/backend/src/workflow/run/operations/precheck_tests.rs#L1260)、[真实 Agent 保留 MCP 前驱](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/e2e/tests/desktop/core/session/tests/workflow_mcp.rs#L722) | `Covered` |
| 保留分支与复合单元，重新进入的复合执行与待重放范围得到一致判定 | [完整保留与重进入复合单元](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/crates/application/src/workflow_run/engine/region.rs#L332)、[保留 foreach 前缀](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/crates/backend/src/workflow/run/debug_tests/foreach/boundaries/cross_container.rs#L7)、[确定非活动路径](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/crates/application/src/workflow_run/engine/region.rs#L366)、[旧版 Condition 决策兼容读取](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/crates/application/src/workflow_run/engine/region.rs#L404) | `Partial` |
| 预检和提交使用同一套恢复规划。预检依据或可能派发集合发生变化时，回滚前后均须拒绝提交，不启动调度。已回滚的文件可按既有 checkpoint 协议恢复 | [同/换快照派发范围扩大拒绝](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L474)、[回滚后依据过时与 checkpoint 实际恢复](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L654)。尚缺派发范围缩小时拒绝提交的直接证据 | `Partial` |
| 目标切换仅新增历史节点引用时可暂不冻结，后续完整重启或局部调试真正重跑前补齐精确冻结，已有精确 ID 不回退同名 | [同/换快照依赖与延迟绑定](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/crates/backend/src/workflow/run/operations/precheck_tests.rs#L1260)、[调试确认延迟绑定](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/crates/backend/src/workflow/run/debug_tests.rs#L1109)、[修订原子冻结与失败回滚](https://github.com/ora-space/desktop/blob/5302f3e530d60e7a7d8ee7bf9050a15bc7945380/crates/db/src/workflow_debug/tests.rs#L1537) | `Partial` |

### 决策依据

[工作流续跑按仍可能派发的节点检查依赖](../../../../decisions/desktop/core/workflow/20261218-resume-dependency-preflight-scope.md) D1、D2。
