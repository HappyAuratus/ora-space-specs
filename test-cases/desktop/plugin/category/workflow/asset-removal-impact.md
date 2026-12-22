# 工作流资产移除影响检查

决策依据：[统一工作流资产移除影响检查](../../../../../decisions/desktop/plugin/category/workflow/20261218-asset-removal-impact.md)（`implemented`）。

## Asset Removal Must Identify Workflows By Actual Removal Targets

### 风险

移除前遗漏 Agent 或本地 Skill 依赖会让用户在下一次执行时才发现故障。Pack 如果按原始清单判断，
也会把此次保留的成员误标为受影响。

### 前置状态

- 草稿和发布快照绑定不同的 Agent/MCP 插件及启用的本地或插件 Skill。
- 本地 Skill 与插件 Skill 同名，存在精确 ID、裸名称和本地引用；另有禁用的 Skill 绑定。
- Pack 有实际移除、保留和已缺失成员，并存在来源副本。

### 触发

分别打开单插件、Pack、本地可用或不可用 Skill 的移除确认界面。

### 必须成立

- 静态影响列出草稿和发布图中绑定待移除 Agent/MCP ID 的工作流及节点。
- 本地或插件 Skill 按 Catalog ID 移除，并比较解析前后是否变为缺失，禁用绑定不计入。
- Pack 只计算实际移除成员，来源副本保留提示仍可显示。
- 无法读取的图明确提示；确认文案说明 Agent 节点创建 Session 时失败、缺少已选 MCP/Skill 在启动派发前被拒绝。

### 禁止结果

- 用显示名代替资产身份，或用当前草稿遮蔽已发布快照的依赖。
- 将保留成员、禁用 Skill 或卸载后解除歧义的绑定误认为缺失。
- 因存在依赖而强制禁止用户确认移除。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| Agent 插件 ID 匹配、草稿与发布快照合并去重 | [已发布快照的 Agent ID](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L126)、[草稿与快照节点合并去重](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L239) | `Covered` |
| 本地与插件 Skill 按 Catalog ID 及现有解析规则识别影响 | [精确 ID、裸名称与插件引用](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L560)、[禁用绑定排除](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L605)、[仍有歧义的绑定](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/workflow-dependency-impact.test.ts#L677)、[本地 Skill 按精确 ID 删除时的静态警告](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L159)。删除本地 Skill 后 `local:<名称>` 引用变为缺失的场景缺少直接证据 | `Partial` |
| Pack 实际移除成员与保留副本的边界 | [仅显示实际移除成员的依赖与保留副本](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L3298)；已缺失及可选移除成员边界缺少直接断言 | `Partial` |
| 所有确认入口显示正确的依赖警告及失败时机 | [管理页卸载](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L2486)、[详情页卸载](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L2561)、[Pack 卸载](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L3034)、[技能页插件卸载](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L386)、[本地 Skill 删除](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L159)；所有入口各资产失败时机无完整直接断言 | `Partial` |

### 决策依据

上述 ADR D1、D3。

## Active Run Impact Must Use Its Frozen Bindings And Allow Explicit Removal

### 风险

若按工作流最新草稿或当前同名 Skill 来源判断，仍依赖旧资产的运行可能无警告地被中断，或后续节点失败。

### 前置状态

- 多个工作区有未开始的 Pending、Running、等待输入和终态运行。
- 旧运行冻结了插件 Skill Catalog ID，工作流随后发布新版本，并安装同名本地 Skill。
- 活跃运行还包含 Agent、MCP 和本地 Skill 的绑定；部分图或兼容回执可能无法读取。

### 触发

打开各项资产移除确认；等待检查、改变 Pack 移除目标，或在弹窗打开期间改变运行状态。

### 必须成立

- 查询持久化 Pending/Running（含 AwaitingInput），以运行冻结图和 Skill 回执匹配，列出运行及节点。
- 同名来源不替换已冻结 ID，旧回执按兼容解析，解析失败明确为未知。
- 终态和软删除运行不作为活跃运行返回；已确认的影响和未知影响可同时显示。
- 活跃运行强提示优先显示，检查期间禁用确认，完成后允许确认或取消，即使发现影响或检查失败。

### 禁止结果

- 将终态运行描述成正在被中断，或把尚未开始但已冻结的运行漏掉。
- 扫描失败时静默呈现无依赖，或把预检当作资产移除与工作流调度的排他锁。

### 验证义务与证据

| 验证义务 | 代表性证据 | 状态 |
| --- | --- | --- |
| 后端按自身快照、冻结 Skill ID、插件 ID 匹配，覆盖本地 Skill/MCP/Agent | [冻结快照及 Skill 身份](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/crates/backend/src/workflow/run/operations/precheck_tests.rs#L47)、[规范 Agent ID](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/crates/backend/src/workflow/run/operations/precheck_tests.rs#L109)、[MCP 与本地 Skill](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/crates/backend/src/workflow/run/operations/precheck_tests.rs#L154) | `Covered` |
| Pending、Running、AwaitingInput、终态和软删除范围 | [Pending 与 Cancelled](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/crates/backend/src/workflow/run/operations/precheck_tests.rs#L47)、[Running](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/crates/backend/src/workflow/run/operations/precheck_tests.rs#L154)；AwaitingInput、其他终态和软删除缺少直接测试 | `Partial` |
| 未知影响保留已确认警告，旧回执兼容，不回落已冻结 ID | [损坏 payload 与已确认影响](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/crates/backend/src/workflow/run/operations/precheck_tests.rs#L109)、[同名替代来源不回落](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/crates/backend/src/workflow/run/operations/precheck_tests.rs#L47)；无旧回执兼容路径的直接断言 | `Partial` |
| 单插件、Pack、删除本地 Skill 确认显示活跃运行，检查完成后保留继续入口 | [Pack 活跃运行提示](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L3298)、[本地 Skill 活跃提示及确认入口](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/atoms-settings.test.tsx#L159)、[目录失败仍可明确确认](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/plugins-settings.test.tsx#L2806)；单插件活跃运行缺少直接界面测试 | `Partial` |
| 运行状态或实际移除目标发生变化时刷新检查 | [运行查询失效后刷新并保留已确认警告](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/use-workflow-uninstall-impact.test.ts#L65)、[精确删除目标](https://github.com/ora-space/desktop/blob/13116e0ac6a2dda9a7291d2dbf45f062e4228d2f/packages/app-shell/src/features/settings/use-workflow-uninstall-impact.test.ts#L41)；目标切换与实际运行事件缺少直接测试 | `Partial` |
| 活跃运行冻结插件 Skill 时允许显式卸载；取消前、取消后及 ACP 取消收尾期间移除来源均可回收 Catalog，同名本地 Skill 不替代冻结身份，重装原来源后可重启 | [skill_uninstall_before_cancel_recovers_then_archives](https://github.com/ora-space/desktop/blob/18c0d14d5c0df4d0a91088609094188ab960834f/e2e/tests/desktop/core/session/tests/workflow_asset_lifecycle.rs#L320)、[skill_cancel_before_uninstall_recovers_then_archives](https://github.com/ora-space/desktop/blob/18c0d14d5c0df4d0a91088609094188ab960834f/e2e/tests/desktop/core/session/tests/workflow_asset_lifecycle.rs#L326)、[skill_cancel_and_uninstall_concurrently_recover_then_archive](https://github.com/ora-space/desktop/blob/18c0d14d5c0df4d0a91088609094188ab960834f/e2e/tests/desktop/core/session/tests/workflow_asset_lifecycle.rs#L332)、[unavailable_plugin_skill_uninstalls_during_workflow_cancel](https://github.com/ora-space/desktop/blob/18c0d14d5c0df4d0a91088609094188ab960834f/e2e/tests/desktop/core/session/tests/workflow_asset_lifecycle.rs#L338)；并发用例在 ACP 取消响应暂停时验证卸载前后均为 `cancel_teardown=Stopping`，缺失文件用例验证 `Unavailable` 目录项可通过卸载来源移除 | `Covered` |

### 决策依据

上述 ADR D2、D3。
