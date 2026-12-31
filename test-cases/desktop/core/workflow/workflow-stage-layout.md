# Desktop 工作流阶段布局与进度核心用例

场景分别依据[阶段布局决策][adr]与[阶段折叠决策][fold]。原阶段布局证据固定于 Desktop `a39e9c3f3`，折叠测试固定于 Desktop `98a760659`。人工验收单独标明。

## Parallel Stages Retain Independent Attention Targets

### 风险

单一状态掩盖并行等待。

### 前置状态与触发

两个阶段各有一个运行节点和一个人工等待节点，用户聚焦其中一组时收到进度更新。

### 必须成立

两组各显示运行 1、人工等待 1，四个入口分别定位到对应节点。

### 禁止结果

一组更新覆盖另一组计数或抢走当前视角。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 并行计数 | Missing | 暂无 |
| 四个定位入口和焦点保持 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D3、D4，验收 1。

## Handled Failures And Cancellations Never Count As Success

### 风险

异常被成功数掩盖。

### 前置状态与触发

同一位置的三个成员分别进入已处理失败、重试等待和取消，读取阶段汇总。

### 必须成立

成功 0/3，已结算 2。三类状态均可查。

### 禁止结果

阶段显示成功完成，或把重试等待算成已结算。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 成功及结算计数 | Partial | [stage-progress 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L60) 区分成功、取消、重试与跳过，未直接覆盖已处理失败。 |
| 三类状态的独立可见性 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D4、D5，验收 2。

## While Routing Stays Within The Selected Round

### 风险

同一节点不同轮的事实串用。

### 前置状态与触发

第一轮选 A，第二轮选 B。用户回看第一轮时第三轮启动。

### 必须成立

各轮按对应 scopeId 和 roundIndex 判定跳过。历史停留第一轮，实时汇总跟进第三轮。

### 禁止结果

以最新轮覆盖历史，或仅凭画布 inactive 推断跳过。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 按轮隔离路由事实 | Missing | 暂无 |
| 历史选择与实时进度独立 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D4–D6，验收 3。

## Mixed Scopes Preserve Ungrouped Navigation

### 风险

容器和内部成员重复计数。

### 前置状态与触发

同一阶段横跨根图、foreach 两项和 while 两轮，另有未分组节点。查看阶段导航，再从运行画布点击该未分组节点。

### 必须成立

容器只在外层出现一次，成员逐项逐轮列出，可从画布定位未分组节点。

### 禁止结果

显示跨位置统一比例或画布无法定位未分组节点。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 跨位置计数与比例抑制 | Partial | [stage-progress 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L102) 外层与不同项独立，均不合算比例。未验证混合循环轮次。 |
| 未分组定位 | Partial | [未归组子节点](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L213) 验证点击未归组节点和孤立节点可以定位，未同时覆盖混合执行位置。 |

### 决策依据

[阶段布局决策][adr] D3–D5，验收 4。

## Unsettled Routes Remain In The Denominator

### 风险

把未决路由误作跳过会虚报完成。

### 前置状态与触发

并列空阶段、全部确定跳过的阶段和有两个未启动成员的根阶段。为根阶段结算路由，排除一个成员的所有入口。另设对照组，两个成员均未启动，其中一个为双输入汇合点，只排除一路，另一路仍可达。另查尚未建立的轮，并在独立运行中分别于选路前取消或触发上游终止性失败。

### 必须成立

前两者显示「无节点」「已跳过」且无比例。根阶段从「尚未确定」0/2 到「未开始」0/1；选路前取消或失败时保留比例和结算计数，显示终止原因，隐藏「未开始」与「尚未确定」。对照组中汇合点仍计入分母，不计为确定跳过，进度保持 0/2。未建立的轮无比例。选路前终止则显示取消或失败原因，成功进度保持 0/2，两个未启动成员均不计入已结算或确定跳过。

### 禁止结果

有其他可达输入时扣除汇合点，显示零分母比例，或终止后仍显示「尚未确定」「未开始」。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 空组与全跳过区分 | Missing | 暂无 |
| 未决到已决的分母变化及汇合点保护 | Partial | [未决](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L86)、[可达汇合点](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L60)、[逐项分母](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L216) 分别覆盖未决保留、可达保护和选路后单项 1/1，未直接覆盖完整转换。 |
| 缺位置时隐藏比例 | Covered | [stage-progress 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L124) 有效尝试尚无轮次时不显示比例。 |
| 终止原因优先于启动前提示，未决路由不扣减分母 | Covered | [stage-progress 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L86) 及[阶段弹窗](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L508) 验证取消和失败时保留 0/2、已结算 0，隐藏启动前提示。 |

### 决策依据

[阶段布局决策][adr] D5，验收 5。

## Draft Edits Preserve Published Stage History

### 风险

历史展示漂移或旧图失效。

### 前置状态与触发

发布并启动后在草稿改名、排序、删除阶段。重开历史并导入不带布局的旧图。

### 必须成立

历史维持原编号、名称和归属。旧图以未分组打开并可执行。

### 禁止结果

从当前草稿重建历史或强制迁移旧图。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 发布快照隔离 | Partial | [历史 Loop 导出](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-transfer.test.ts#L1115) 改写草稿后，导出再导入仍保留快照阶段及归属；未断言历史运行的界面。 |
| 旧图读取与运行 | Partial | [workflow-stages 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-stages.test.ts#L25) 验证旧图不自动生成阶段，未验证执行结果。 |

### 决策依据

[阶段布局决策][adr] D1、D2、D6，验收 6。

## Foreach Cancellation Does Not Mask Another Blocked Item

### 风险

项间误用取消状态导致人工入口丢失。

### 前置状态与触发

允许失败后继续，第 2 项一名成员因兄弟失败被取消，第 3 项一名成员任务阻塞。查看两项。

### 必须成立

第 2 项记录 sibling_failed 取消并计入结算，第 3 项单列 task_blocked 且未结算。

### 禁止结果

以相同 nodeId 覆盖另一项，或跨项传播取消。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 按项保留取消归因与结算 | Partial | [逐项状态](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L102) 验证取消与另一项阻塞分开，未断言取消原因和结算数。 |
| 另一项阻塞与定位 | Partial | [冻结项定位](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L147) 同时展示阻塞等状态并定位选中项，未直接点击被阻塞项。 |

### 决策依据

[阶段布局决策][adr] D4，验收 7。

## Recovery Uses The Effective Snapshot

### 风险

恢复时新旧布局混用。

### 前置状态与触发

同一失败运行分别尝试两份目标快照。第一份保留全部执行节点，仅调整阶段归属；第二份缺少仍有有效运行记录的节点。另对生效快照做调试修订。

### 必须成立

兼容快照提交成功后显示新布局。第二份快照因缺少节点被拒绝，运行仍绑定原快照并显示原布局。调试修订保持布局。

### 禁止结果

提前展示未提交的布局，或在拒绝切换后改变运行绑定。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 快照切换提交边界 | Missing | 暂无 |
| 目标快照缺少仍有有效运行记录的节点时拒绝切换并保持原快照 | Covered | [拒绝移除已成功节点](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/crates/backend/src/workflow/run/snapshot_switch_tests.rs#L292) 验证 node_missing 和原快照绑定。 |
| 调试修订保持布局 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D6，验收 8。

## Legacy Editors Preserve Execution After Saving

### 风险

旧版可能重写为空图。

### 前置状态与触发

在相同执行环境中，用不支持阶段的旧编辑器重存带布局的确定性工作流，再用相同输入执行。

### 必须成立

允许展示布局丢失，节点配置、连线、路由与输出保持一致。

### 禁止结果

因阶段提升文档版本或写回空图。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 旧版保存前后的执行图一致性 | Missing | 暂无 |
| 固定输入的执行结果一致性 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D2，验收 9。

## Foreign Colors And Dangling References Degrade Independently

### 风险

局部展示异常阻断合法工作流。

### 前置状态与触发

导入同时含未知色、有效归属和悬空映射的合法图。执行后修改节点标题触发自动保存，同图复制已归组的节点。预留按默认分配规则即将使用的悬空键（如 `agent-3`），分别在相同初始图上新增节点、复制未归组节点和跨图粘贴节点。删除一个含子节点的容器，最后主动编辑阶段名称并撤销。

### 必须成立

分别提示路径。默认色显示并保留原色键，运行成功。自动保存和同图复制后原有悬空映射仍在，已归组节点的副本继承有效归属。新增节点、未归组节点的副本及跨图粘贴的节点避开悬空键并保持未归组，原悬空映射及路径提示仍在。悬空归属不计入成员和进度分母，仅有悬空归属的阶段显示「无节点」。删除容器仅清理实际移除的容器及子节点归属。主动编辑阶段时明确告知并清理悬空映射，其他有效归属不变。撤销后阶段名称和清理前的映射一起恢复。

### 禁止结果

自动保存静默清理悬空映射、覆盖原色键、清除无关有效归属或拒绝导入。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 路径提示和合法图运行 | Partial | [字段路径](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-stages.test.ts#L54) 校验未知色及悬空引用路径，未覆盖完整运行。 |
| 未知色键保留 | Partial | [workflow-stages 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-stages.test.ts#L54) 保留自定义键并使用蓝色回退，未直接验证发布。 |
| 自动保存与同图复制保留悬空映射 | Partial | [自动保存](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L2303)、[同图复制](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-canvas-graph.test.ts#L71) 验证编辑器自动保存和图层复制，未覆盖编辑器内的同图复制操作。 |
| 删除节点仅清理本次删除节点（含级联子节点）的归属 | Missing | 暂无 |
| 主动编辑阶段时告知并清理悬空映射，有效归属不变，撤销时一起恢复 | Missing | 暂无 |
| 新节点不因同名继承悬空归属 | Partial | [新增和插入](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-canvas-graph.test.ts#L41)、[同图与跨图粘贴](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-canvas-graph.test.ts#L71)、[容器及自动子节点](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-canvas-graph.test.ts#L91) 验证图层分配 ID 时避开悬空键，未覆盖编辑器内的新增与粘贴操作。 |

### 决策依据

[阶段布局决策][adr] D1、D2，验收 10。

## Retry Waiting Excludes Running

### 风险

一次执行被重复计入。

### 前置状态与触发

同一位置的成员从运行进入重试等待，再开始下一次有效尝试。

### 必须成立

运行数与等待数依次为 (1,0)、(0,1)、(1,0)，定义节点只计一次。

### 禁止结果

按最大历史尝试号覆盖当前有效尝试，或重试扩大分母。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 两个计数互斥 | Missing | 暂无 |
| 有效尝试去重 | Partial | [有效循环尝试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L124)、[旧尝试隔离](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-run/stage-progress.test.ts#L243) 仅证明过滤旧循环尝试及过期选路，未覆盖完整重试计数。 |

### 决策依据

[阶段布局决策][adr] D4、D5，验收 11。

## Duplicate Stage IDs Allow Initial Package Publication

### 风险

共用发布处理器误拒外来文档。

### 前置状态与触发

导入执行合法但阶段 ID 重复的包。对照在本端新增相同 ID 的布局并保存。

### 必须成立

导入建稿和首个快照自动发布成功，保留原文、提示重复路径并展示未分组。本端新增重复 ID 被拒。

### 禁止结果

导入时套用本端严格校验，或自动回写空布局。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 外来布局建稿及自动发布 | Missing | 暂无 |
| 原文和路径提示 | Partial | [workflow-stages 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/app-shell/src/features/workflow-editor/workflow-stages.test.ts#L54) 识别重复 ID 的路径，未验证自动发布后的原文。 |
| 本端写入约束 | Missing | 暂无 |

### 决策依据

[阶段布局决策][adr] D2，验收 12。

## Graph Envelope Extensions Survive Format Changes

### 风险

格式转换静默丢失布局或覆盖同名字段。

### 前置状态与触发

平铺图带布局和扩展，启用首个 failBranch，重存 v3，再关闭最后一个 failBranch。另设 v3 内外层同名异值并取消转换。

### 必须成立

布局与图内扩展双向迁移，保持 v3 时保留外层扩展。冲突时写入前提示路径，取消后原文不变。

### 禁止结果

以外层值覆盖内层或自动保存有损转换。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 布局和图内扩展双向迁移 | Covered | [graph-codec 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/workflow-runtime/src/graph-codec.test.ts#L31) 验证平铺图与 v3 的转换和 v3 重存。 |
| 外层扩展保留 | Covered | [graph-codec 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/workflow-runtime/src/graph-codec.test.ts#L31) 验证平铺图与 v3 的转换和 v3 重存。 |
| 冲突提示和取消保护 | Partial | [graph-codec 测试](https://github.com/ora-space/desktop/blob/a39e9c3f353e90b7e52b3f9bdeeddd58a5cfedb5/packages/workflow-runtime/src/graph-codec.test.ts#L31) 序列化拒绝冲突，未核实取消后的原文。 |

### 决策依据

[阶段布局决策][adr] D2，验收 13。

## Stage Folding Preserves Visible Terminals

### 风险

开始和结束节点可能随阶段消失。

### 前置状态与触发

把根图 Start、Output 归入阶段，另留未分组节点，分别打开编辑器与运行总览并切换范围。再用无阶段、空阶段、只有起止成员及无效布局重试。

### 必须成立

编辑器默认全展开，运行默认折叠。起止保留归属且始终独立可见，未分组节点不因阶段折叠消失。无可折叠成员或整图布局无效时沿用原画布。

### 禁止结果

生成空卡、出现无效折叠入口或改写外来布局。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 默认范围与独立端点 | Partial | [运行默认折叠](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L103)验证运行初始范围。[编辑器大图端点（人工验收）](https://github.com/ora-space/circus/issues/2809#issuecomment-8247837534)显示独立输入、输出，未完整核对编辑器初始状态。 |
| 旧图回退和入口隐藏 | Partial | [无可用布局](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/stage-overview-layout.test.ts#L106)验证无布局、空归属、仅端点和重复阶段均不生成总览，未逐一验证界面入口。 |

### 决策依据

[阶段折叠决策][fold] D1、D3。

## Folded Projection Preserves Edge Identity

### 风险

合并阶段会引入环或让用户误判跨段可达性。

### 前置状态与触发

对折叠决策 D3 表中四种图和随机 DAG 重复折叠，覆盖条件、失败出口、多入口、多出口和汇合。查看汇总边并展开阶段。

### 必须成立

各作用域无环，分段稳定，同阶段各段一起展开。每条跨段边唯一映射，方向、真实端点、端口和分支名可查。X → A1 → Y 与 U → A2 → V 共用一张 A 卡，详情分别列出四条原始边。

### 禁止结果

把 X 到 V 或 U 到 Y 当成真实路径，因并行不连通而额外拆卡，或合并时丢失失败出口。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 无环与确定性分段 | Covered | [往返分段](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/workflow-stage-projection.test.ts#L8)验证十节点三段及反序稳定性，[随机 DAG](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/workflow-stage-projection.test.ts#L72)验证无环和跨段边完整性。 |
| 原始端点和分支对应 | Partial | [原始端口](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/workflow-stage-projection.test.ts#L43)验证共用连线的端点和端口，[分支名](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/stage-overview-layout.test.ts#L42)验证标签优先和空白回退，尚缺详情交互的组合验证。 |
| 并行路径共卡且可追溯 | Partial | [分段反例](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/workflow-stage-projection.test.ts#L21)与[跨段映射](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/workflow-stage-projection.test.ts#L72)覆盖投影，未直接验证并行路径在界面逐条追溯。 |

### 决策依据

[阶段折叠决策][fold] D3。

## Stage Focus Temporarily Reveals Container Members

### 风险

容器原有折叠状态遮挡目标，或临时展开污染草稿。

### 前置状态与触发

阶段跨根图、foreach 和 while，保留外框的容器也属于该阶段。仅对 foreach 预先折叠，while 验证作用域边界和计数。对预折叠的 foreach 分别展开阶段、主动定位内部节点，再退出。另测容器及全部成员同段。

### 必须成立

逐层临时展开遮挡目标的祖先，退出恢复原选择。跨作用域只在各自内部合并，外框不计入卡片。整段收起时容器和成员各表示一次。

### 禁止结果

改写容器设置、跨作用域吞并成员、遗漏或重复计数。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 临时展开与恢复 | Partial | [混合 foreach](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/stage-overview-layout.test.ts#L48)验证阶段与定位请求均结束后恢复，未覆盖多层真实窗口交互。 |
| 作用域边界与外框计数 | Partial | [整组和混合外框](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/stage-overview-layout.test.ts#L116)验证成员只计一次、外框不重复计数，未穷尽跨两类容器组合。 |

### 决策依据

[阶段折叠决策][fold] D1、D3、D4。

## Folded Editing Preserves The Source Graph

### 风险

自动保存可能将摘要卡、压缩坐标或临时视口写入真实图。

### 前置状态与触发

记录图、注释、视口和历史，折叠、缩放并修改可见未分组节点的名称，等待自动保存。对照复制、导出、发布、重开以及撤销和重做。

### 必须成立

只有改名产生编辑记录，各出口均取真实图。节点、坐标、边、归属、注释和真实视口保持，撤销重做只影响改名。编辑器小地图跟随投影，全部展开恢复注释和真实布局。

### 禁止结果

折叠改变脏状态、历史回放折叠或保存临时对象。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 保存与各出口一致 | Partial | [自动保存](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L2385)核对真实节点、坐标、归属和边，未核对各复制、导出与发布路径。 |
| 历史和视口隔离 | Partial | [视口保存](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L2385)核对折叠后自动保存仍使用原视口。尚未覆盖临时缩放或平移后的保存，以及完整撤销重做历史。 |
| 小地图和注释恢复 | Missing | 暂无 |

### 决策依据

[阶段折叠决策][fold] D1、D2。

## Folded Editing Rejects Structural Changes

### 风险

属性面板或快捷键可间接删除不可见的边。

### 前置状态与触发

让可见节点的失败出口和条件分支连到折叠阶段。尝试关闭 failBranch、增删条件分支、拖动、粘贴、连线和整理。收起选中节点后按 Delete。

### 必须成立

属性面板、菜单与快捷键在结构变更前提示全部展开，隐藏选择被清除，真实节点、端口和边保持。全部展开后恢复正常编辑。

### 禁止结果

先删边再提示，或删除隐藏节点。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 属性引起的端口和边变更被拦截 | Partial | [端口判定](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/stage-overview-layout.test.ts#L149)覆盖失败出口和条件分支身份，缺少属性面板操作后的边集合断言。 |
| 布局操作和隐藏选择保护 | Partial | [隐藏选择](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/workflow-editor.test.tsx#L2385)验证折叠后 Delete 不删除原节点，未逐项验证布局命令。 |

### 决策依据

[阶段折叠决策][fold] D2。

## Folded Run Opens The Selected Execution Position

### 风险

同一节点的不同项或轮可能误跳到最近执行位置。

### 前置状态与触发

折叠阶段 A，foreach 第 1 项失败、第 3 项等待人工，另有运行中成员。分别从状态入口选择两项，再从详情选择 while 第 2 轮。每次返回总览。另测同阶段两段之间有未决条件的情形，并分别在派发前取消或失败。

### 必须成立

三种状态并列可见。Theater 分别打开第 1 项、第 3 项和第 2 轮，返回恢复原选择与视角。单击阶段按钮或摘要卡只切换范围。
上游段的未开始或成功状态不受下游未决选路影响。取消或失败后，待启动成员仅显示终止原因，已跳过成员保留跳过状态。

### 禁止结果

丢失项号、轮次，或点击卡片直接进入 Theater。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 多状态与逐项定位 | Partial | [指定项](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L250)验证摘要卡定位失败项和等待人工项，并检查导航同时展示失败、运行、等待人工和任务阻塞。尚缺卡片同时呈现全部状态的断言。 |
| 分段选路隔离与终止提示 | Partial | [分段选路](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L640)验证上游未开始或成功与下游未定互不影响。[终止提示](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L698)验证取消或失败后隐藏启动前提示。尚缺同一分段场景下导航与卡片的直接对照，以及终止时保留跳过状态的组合断言。 |
| 指定轮次与往返恢复 | Partial | [总览重挂载](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L151)验证非默认视角与展开阶段恢复，未直接覆盖指定轮次的完整往返。 |

### 决策依据

[阶段折叠决策][fold] D1、D4。

## Stage View Responds Only To Explicit Navigation

### 风险

自动跟随可能抢走视角，或将选择带入别的快照。

### 前置状态与触发

展开 A，执行进入 B 并新增产物。再次点 A，使用 Enter 和空格操作摘要卡，切换运行快照。编辑器切换工作流、预览历史并重新打开。

### 必须成立

运行更新保持 A 和视角，再点 A 恢复总览。收起后焦点返回对应卡，读屏可获取编号、名称、数量与状态。运行换快照恢复默认折叠，编辑器切换后全部展开。

### 禁止结果

自动展开 B 或跨文档保留选择。

### 验证义务与证据

| 验证义务 | 状态 | 直接证据 |
| --- | --- | --- |
| 更新与范围切换 | Partial | [导航切换](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L103)和[明暗主题全展开大图（人工验收）](https://github.com/ora-space/circus/issues/2809#issuecomment-8247837534)覆盖切换及缩放显示，未直接验证执行推进中的全部更新。 |
| 键盘与读屏 | Partial | [焦点恢复](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-run/run-overview-canvas.test.tsx#L103)覆盖跨阶段键盘切换和收起，未实测读屏。 |
| 快照和编辑器生命周期 | Partial | [快照隔离](https://github.com/ora-space/desktop/blob/98a7606598cd539213ccbf6d16e80e98d0581e3c/packages/app-shell/src/features/workflow-editor/stage-overview-layout.test.ts#L169)验证同一快照保留状态，尚缺编辑器完整切换路径。 |

### 决策依据

[阶段折叠决策][fold] D1、D4。

[fold]: ../../../../decisions/desktop/core/workflow/20261231-workflow-stage-folding.md
[adr]: ../../../../decisions/desktop/core/workflow/20261222-workflow-stage-layout.md
