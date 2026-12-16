---
status: approved
---

# 节点级失败路由以独立终态驱动调度

Desktop 工作流支持节点在执行期失败后沿 `fail` 出边继续。调度从持久终态 `FailedHandled` 重算选路。
[ora-space/circus#1849](https://github.com/ora-space/circus/issues/1849) 已批准这一契约。运行时、图校验和编辑器、
持久化、前端投影及局部调试的实现由 [ora-space/circus#1854](https://github.com/ora-space/circus/issues/1854) 承接。
升级后继续读取既有图和节点状态。启用失败路由的图及含新终态的运行历史各有兼容边界，详见 D5。

## 继承与修改

| 前序决策 | 处理 | 规则 |
| --- | --- | --- |
| [根决策](0-node-runtime-orchestration.md) D1、D2、D3 | 继承 | 注册表派发、串行事务边界和区域隔离适用于失败处理 |
| 根决策 D5 | 修改 | 节点可先吸收符合条件的执行期失败，区域按项或轮结果结算 |
| 根决策 D6 | 修改 | 失败路由有独立的变量写入约定，Aggregator 仍按声明顺序取首个已赋值候选 |
| [脚本运行节点](20261208-script-execution-node.md) D3、D4、D5、D6 | 继承并扩展 | 保留输出校验、安全门禁和重试分类，新增失败路由与系统输出的写入规则 |
| [运行内局部调试](20261124-debug-from-selected-execution.md) D1、D5 | 继承并扩展 | 沿用既有栅栏和修订事务，重跑可失败选路的节点时纳入正常与失败路径 |

## 决策

### D1：按运行时能力开放失败路由

`NodeRuntime` 以注册元数据声明失败路由能力，默认关闭，一期仅 `agent` 和 `script` 声明支持。
`start`、`output`、`condition`、`aggregator`、`loopExit`、`iteration` 和 `loop` 不支持。
容器内部的成员按自身运行时能力判断。调度和 `BranchProjection` 不按节点类型字面量分派。

策略存于节点的 `data.failureStrategy`，与 `data.agentConfig`、`data.scriptConfig` 同级。
枚举只有 `fail` 和 `failBranch`，缺省为 `fail`。编辑器在支持的节点启用 `failBranch` 后公开
`fail` 端口。图校验拒绝未知策略及在不支持的节点上启用 `failBranch`。启用时必须连接至少一条
合法的 `fail` 出边；未启用时禁止连接 `fail` 出边。

### D2：按尝试结果结算并从持久事实投影分支

| 条件 | 节点结果 |
| --- | --- |
| 尝试成功 | `Succeeded`，激活正常出边，钝化 `fail` 出边 |
| 执行期失败，仍有符合当前节点重试策略的机会（两种策略均适用） | 按既有规则重试，失败出边尚未激活 |
| 启用 `failBranch`，执行期失败且没有剩余适用的自动重试 | `FailedHandled`，激活 `fail` 出边，钝化正常出边 |
| 使用 `fail`，执行期失败且没有剩余适用的自动重试 | 依既有规则传播失败 |
| 在节点执行前能判定的配置、定义或门禁错误（两种策略均适用） | 依既有规则拒绝启动或传播失败 |
| 取消或重启中断 | 沿既有 `Cancelled` 或 `interrupted_by_restart` 路径结算，失败出边保持未激活 |

执行期失败包括脚本非零退出、超时、实际产出与 Schema 不匹配，以及 Agent 会话或结构化输出失败。
现有重试分类决定哪些失败可以自动重试。脚本产出不符合 Schema 时可进入失败分支，
该失败仍不可自动重试。节点派发前的配置、定义和安全门禁失败沿既有路径处理。
等待人工处理的状态保持等待语义。

`FailedHandled` 与 `Succeeded`、`Failed`、`Cancelled` 分别持久化。节点终态及对应变量在同一
结算事务提交，调度与运行视图都使用这一事实选路。已吸收的失败不会独自令 run 失败。
活动路径全部正常结算时，run 仍为 `Succeeded`，摘要可以报告已处理失败数。
最终输出回退继续只使用 `Succeeded` 节点。

### D3：作用域按最终结果结算

- `iteration` 内的成员可以先吸收失败。当该项最终产出有效的 `collectSelector` 值，
  且没有未捕获失败，该项成功且不计入 `failed_count`。例如，失败路径可经区域内 Aggregator
  生成收集值。缺少该值或后续路径再次发生未捕获失败时，该项按已有规则失败，适用容器的
  `fail` 或 `continue` 策略。
- `loop` 内同样先按成员终态投影。失败路径可使本轮正常推进或经 `loopExit` 退出。
  本轮按原规则完成适用的 feedback、until 或 outputs 求值，并计入原有轮次预算。
  缺值、类型错误或未捕获的失败按 [while-Loop D3](20261013-while-loop-with-durable-round-scopes.md) 结算。

### D4：失败路由提交错误变量与已采集的脚本系统输出

仅启用 `failBranch` 的节点声明由自身写入的 `{id}.errorType` 和 `{id}.errorMessage`，
类型均为 `string`。启用时，图校验拒绝该节点声明同名业务输出；未启用时沿用既有命名规则。
在 `FailedHandled` 结算时，前者为稳定的机器错误分类，后者为错误摘要。
成功路径保持两者未赋值。失败路由上，Agent 和脚本的业务输出均保持未赋值，
包括失败前生成、但未通过校验的部分结果。

脚本已完整采集的 `stdout`、`stderr`、`exitCode` 可供失败路径按既有类型与采集规则读取。
尚无实际退出码或系统输出时保持相应值未赋值。Aggregator 通过分支投影等待活动入边，
随后按声明顺序读取首个已赋值候选，沿用现有的类型与空值规则。

### D5：局部重算与版本边界

局部调试重跑启用 `failBranch` 的节点时，预览将正常与失败两条路径的下游都纳入影响范围。
生效时通过既有修订事务使范围内的旧尝试、旧变量与旧选路失效，新尝试落盘后按实际终态选路。
范围外保留的 `FailedHandled` 节点仍按其持久终态投影，无需补算标记。

**图配置。** 含 `failBranch` 的图使用工作流图文档 `schemaVersion: 3`。v3 外层只有版本号和 `graph`，
`graph` 内嵌原形状的图文档（含 `nodes`、`edges` 及适用的内层版本号）。保存、导入导出和冻结执行快照
使用同一形状。v3 禁止在外层同时保留 `nodes` 或 `edges`。旧版在进入节点解析前就要求根级 `nodes`、
`edges` 数组，因此旧版导入与执行解析会因缺少这些数组拒绝 v3 图。只增加根级版本号不能拦住旧版平面图解析器。
旧版画布可能把未知形状显示为空图，降级前应备份原始数据，并使用兼容版编辑 v3 草稿。
新版在编辑器加载和调度校验时先验证外层格式，再解析内层图；未封装的旧格式图不得启用 `failBranch`。
移除最后一个 `failBranch` 策略及对应出边后，无需 v3 的图可保存为原有格式。

工作流图外层 `schemaVersion: 3` 与 `agentConfig.schemaVersion` 独立。
[ora-space/specs#442](https://github.com/ora-space/specs/pull/442) 使用 `agentConfig.schemaVersion: 5`
门禁任务判定阻塞 `failureBlock`。仅启用失败路由不改变节点配置版本。自动 Agent 同时开启两者时，图采用
v3 外层封装，`agentConfig` 使用 v5。判定未通过或缺失沿其阻塞契约停在 `Pending`；符合 D2 的技术失败按
重试预算结算，只有没有剩余适用的自动重试时才进入 `FailedHandled`。

**运行历史。** 旧版 SQLite 解码器拒绝 `FailedHandled` 节点行。需要读取该行的运行详情和续算会失败；
运行列表仅查询运行级摘要，仍可读取。启动 reconcile 若无法解析冻结图或解码该运行的节点行，会跳过这次运行。
启动 reconcile 之前，旧版先做启动清理。如果节点行可解码、仍有需清理的 `Running` 尝试，且旧版无法解析 v3
冻结图，清理会将该 run 持久化为失败。重新升级无法撤销该写入。降级应使用升级前备份或兼容数据，并保留未经
旧版启动清理的原始数据。禁止将 `FailedHandled` 改写成 `Succeeded` 或 `Failed`，以免改变选路与失败传播。

## 替代方案

| 方案 | 取舍 |
| --- | --- |
| 复用 `Succeeded` 加标记 | 可沿用原枚举，但所有投影、输出回退与容器结算的读者都要同步读取标记。独立终态保证这些读者从同一事实得出结果 |
| 所有节点开放失败边、或单独为脚本开放 | 前者混淆控制流及容器结算，后者遗漏同样需要处理执行故障的 Agent。能力登记将支持范围放在具体运行时 |
| 失败时写入部分业务输出 | 可能使下游消费未通过校验的值，或让 Aggregator 优先选中残缺数据 |
| 预先保留 `defaultValue` | 会提前固定默认值校验和选路的组合行为，留待需求明确后决定 |

## 验证与后续边界

[核心用例](../../../../test-cases/desktop/core/workflow/node-failure-routing.md)覆盖能力门禁、
触发与终态、输出与聚合、容器、重算及版本兼容。新增节点接入、`defaultValue` 与循环体失败轮重试
由后续决策承接。
