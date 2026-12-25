---
status: approved
---

# Linux 强纳管使用受控 cgroup v2 子树

> 历史决策：本文 2026-09-18 的现状描述（当前生产路线是 Linux rootless BestEffort）所指的 host、guardian、旧 `process-runtime` 和特权 helper 已随[Node 直接执行 Git 决策](../../../git-execution/0-node-runs-git-directly-with-attempt-locks.md)从 desktop 删除；desktop 现在没有 cgroup 纳管实现，Node 自己的 Git 固定为 Linux `BestEffort`（该决策 D8），不依赖 cgroup。这些现状句只作历史记录保留。本决策状态 `approved` 不变，平台方向与未来 ADR 要求不变。

Linux 在实际具备能力且权限正确的 cgroup v2 子树中运行工作负载，业务代码执行前完成纳管。
封闭启动入口后清理并核实空子树；guardian 位于工作负载子树之外，继续承担记录和收尾责任。

本根决策已于 2026-09-17 获批（`approved`），选择实现方向而不宣称平台验证通过。能力不足时遵循
[保证契约](../guarantees/0-explicit-containment-and-cleanup-evidence.md)拒绝或启动前降级。
不要求所有 Linux 环境具备委派权限，不迁移旧体系的活进程，也不引入资源配额。

批准确认本文的架构选择与不变量；实现和平台验证仍待完成，文末待冻结事项不因批准视为已解决。

## 当前范围与未来 ADR 责任（2026-09-18）

2026-09-18 当时的生产路线是 host／guardian 的 Linux rootless BestEffort，不依赖 cgroup 或 helper；Strong 至今尚未启用。

本 ADR 保留 approved，表示平台方向曾获批准，而不是当前版本交付义务或 implemented。
下文尚未实现的机制、不变量和验收保留为未来 ADR 的设计输入；恢复此路线时，必须在本叶子
追加 ADR，继承已批准方向并明确具体部署、机制、身份与直接证据，再开始宣称平台支持。
不通过删除其全部实质范围把本文标为 implemented。当前最小闭环不等待此路线完成。

## 背景与约束

cgroup 子树提供后代归属及整体清理边界，但迁出权限、创建窗口和 guardian 死亡后的清理仍需
运行体系负责。仅创建 cgroup 或发送 kill 并不能证明旧写入已经结束。

## 决策

### D1：创建时纳管，权限限制迁出

业务代码执行前进入目标子树，不采用先启动再异步迁移。受管工作负载在声明权限与行为范围内
不能迁出。具体创建机制、委派权限及生命周期必须在生产接入前证明。

cgroup 后代继承成员归属，`cgroup.kill` 可清理子树，`cgroup.events` 的 `populated` 表示
子树存活状态；这些是机制依据，不替代 Ora 的纳管与恢复验证。
参见 [Linux cgroup v2 文档](https://docs.kernel.org/admin-guide/cgroup-v2.html)。

### D2：Scope 与 Run 都有可核实清理边界

Guardian 位于其工作负载子树之外。单 Run 清理必须有独立归属和实现，不能用 scope 总组冒充
Run 隔离。停止先封闭相应启动入口，再清理并核实空子树，避免“观察为空后又启动”的窗口。

Guardian 失效后由宿主或恢复流程定位并清理子树；不假定 cgroup 会随 guardian 死亡自动清空。
完整核实之前保持未完成／未知，不依据旧 PID 或缺失回复放行。

### D3：委派方式可替换，能力逐部署核实

可由 systemd 委派子树，运行核心不硬依赖 systemd，也可接收等价部署能力；只管理获委派范围。
参见 [systemd cgroup delegation](https://systemd.io/CGROUP_DELEGATION/)。外部管理器停止宿主时
不得连带清理声明需要继续存续的 guardian，该部署关系必须验证。

容器、SSH、受限 Linux 与 gVisor 逐环境探测。尽力实现尚未冻结，不能直接把 macOS 或普通
Linux 的测试结果视作这些环境的证据。

## 未来启用能力时必须保留的底线

1. 强模式工作负载执行前已纳管，在声明权限范围内不能迁出。
2. 静止证据同时包含封闭入口和目标子树为空，guardian 死亡不单独构成该证据。
3. 单 Run 终止不隐式清空其他 Run，管理不越过委派边界。

## 为什么不是这些替代方案

| 方案 | 取舍 |
|---|---|
| 启动后写入 `cgroup.procs` | 便于接入现有 spawn，但业务可在迁移前派生未纳管后代 |
| 仅使用进程组和 PID 扫描 | 部署要求低，可用于经设计的尽力模式，但不满足这里的强保证 |
| 硬依赖 systemd 管理所有环境 | 委派方式统一，但排除提供等价能力的其他部署 |

## 未来 ADR 的落地与验收输入

先证明创建窗口和权限隔离，再证明 Run／Scope 清理、guardian 强杀及宿主升级时的存续关系。
使用真实后代、后台化和明确强杀点，记录内核与实际委派能力；同时验证受限环境的拒绝／降级。

## 核心测试用例

[风险与验证义务](../../../../../test-cases/node/process/containment/linux/cgroup-ownership-and-cleanup.md)记录本决策的核心用例；
当前直接实现证据为 `Missing`，实现后按验证结果更新。

## 本决策未解决的问题

确切创建机制、单 Run 子树布局、委派回收、外部管理器关系和 Linux 尽力算法仍需冻结。
这些属于平台证明，不能仅以 cgroup API 文档推导 Ora 已支持强纳管。
