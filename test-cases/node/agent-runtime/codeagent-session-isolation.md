# CodeAgent 会话隔离与恢复

各用例依据 [CodeAgent 会话隔离 ADR](../../../decisions/node/agent-runtime/20261221-codeagent-session-isolation.md)。证据指向插件测试，单实例测试不证明多进程隔离。

## Late Requests Cannot Disrupt Another Session

- 风险为乙本轮或下一轮被误取消或误切换。
- 前置状态为甲已取消，乙正在请求私有模型。
- 触发条件为甲后发的辅助请求进入代理并返回 504，分别允许和禁止降级。
- 必须成立的行为是乙两轮实际命中私有上游且正常完成。
- 禁止结果包括乙收到取消、断流、切换或重发，即使最终完成也算失败。
- 决策依据为 D2。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 正式包双 CLI 对齐代理入口、故障、ACP 动作与两轮上游记录，再互换角色 |

## Private Failures Still Stop The Affected Turn

- 风险为关闭恢复会掩盖误取消。
- 前置状态为甲乙并发，乙有有效候选。
- 触发条件为乙遇到持续拒连、502、单次 504、首包挂起或首包后停流。
- 必须成立的行为是首包前按 D2 从首次失败请求入场到取消写出及转发中止均不超过 30 秒，首包后按末片起算空闲 30 秒再断流。授权且安全时切换并最多重发一次，禁止时提示。
- 禁止结果包括甲受影响、重试重置计时或工具已执行仍重发。
- 决策依据为 D2。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 单次 504 与工具防重放分别见 [504](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/84e5e7d8104ac9710124733f1213469b67696f76/tests/model-router_test.ts#L1420)、[工具](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/84e5e7d8104ac9710124733f1213469b67696f76/tests/model-router_test.ts#L1608)，仅覆盖单路由行为 |
| Missing | 双进程真机计时、断流与授权矩阵，核对甲无恢复动作 |

## Recovery Uses Only Live Candidates At Ingress

- 风险为迟到故障改变新轮次。
- 前置状态为在读请求体前记录本会话候选或空闲状态。
- 触发条件为慢上传、用户取消后立即重发、重复上报或空闲期间跨过完整私有轮次。
- 必须成立的行为是只恢复入口时存在且仍有效的轮次。持续空闲可刷新策略并在授权后影响本会话下一轮。旧请求晚于新轮入场时记录候选数和实际影响。
- 禁止结果包括后来启动的轮次被补入、重复恢复、空闲被打断仍降级或审计泄露正文。
- 决策依据为 D2。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | [慢上传](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/84e5e7d8104ac9710124733f1213469b67696f76/tests/local-proxy_test.ts#L1145)、[取消后迟到](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/84e5e7d8104ac9710124733f1213469b67696f76/tests/model-router_test.ts#L2690)、[恢复去重](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/84e5e7d8104ac9710124733f1213469b67696f76/tests/model-router_test.ts#L2273)、[空闲中断](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/84e5e7d8104ac9710124733f1213469b67696f76/tests/model-router_test.ts#L2776) 覆盖单实例分支 |
| Missing | 多进程连续空闲、立即重发与审计关联 |

## Only Authoritative Policy Is Shared

- 风险为本地降级泄漏或服务端切换未生效。
- 前置状态为两会话共用服务端策略，允许降级。
- 触发条件为仅甲连续失败，继而服务端切至 company。
- 必须成立的行为是甲独立累计并保持降级，乙保持私有直至新策略生效，之后都选公司模型。
- 禁止结果包括合并失败次数、共享本地保持期限或乙忽略新策略。
- 决策依据为 D2。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 双进程跨轮核对实际模型、计数和刷新前后时序 |

## Session Reload Reuses The Live Generation

- 风险为MCP 刷新或重附着被误拒。
- 前置状态为管理进程已协商，存在存量会话。
- 触发条件为列会话、新建、首次加载、恢复及并发重复加载。
- 必须成立的行为是列表按归属去重，首次绑定重放协商，刷新在同一进程完成，失效后先回收再替换。
- 禁止结果包括重复占位、管理进程接收 prompt 或未隔离的 fork。
- 决策依据为 D1。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 检查能力声明、方法拒绝、进程身份及加载顺序 |

## Child Failure Cannot Redirect Replies

- 风险为权限串线或崩溃扩大。
- 前置状态为两个 CLI 同时以相同 ID 请求权限。
- 触发条件为乱序答复、甲崩溃、旧代次迟到答复和后续 prompt。
- 必须成立的行为是双向请求各回原处，乙完成，甲原轮明确失败，新轮先恢复原身份。
- 禁止结果包括插件退出、跨代次投递、原轮重发或恢复失败仍发送。
- 决策依据为 D1。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 注入双向 ID 冲突和子进程退出，分别验证恢复成功与失败 |

## Session Slots Are Released Only After Exit

- 风险为名额泄漏或超额运行。
- 前置状态为总容量含独立管理进程，工作名额已满。
- 触发条件为新建、取消、重复关闭、启动失败、退出超时及重试。
- 必须成立的行为是插件声明并处理 close，到限提示停止会话，确认退出后只归还一次，无子进程的失败立即释放。
- 禁止结果包括取消单轮释放名额、超时提前复用、超限共享或淘汰。
- 决策依据为 D1、D3。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 实测启动峰值、稳态与并发上限，核对退出、名额及平台清理 |

## Session History Survives Directory Isolation

- 风险为旧记录丢失或跨用户读取。
- 前置状态为旧目录有同工作区多份记录。
- 触发条件为首次导入、途中崩溃、重启、关闭及显式删除。
- 必须成立的行为是只导入对应记录，验证身份后发布映射，失败保留原件，重启复用，关闭保留历史。
- 禁止结果包括路径逃逸、复制凭据、旧副本覆盖新记录或删除后复活。
- 决策依据为 D3。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 文件系统故障注入、跨用户与真实 CLI 重新加载 |

## Credentials Belong To One Process Generation

- 风险为凭据轮换导致串线。
- 前置状态为两进程使用不同设置和 bearer。
- 触发条件为分别续期 W3、轮换和撤销本机身份。
- 必须成立的行为是请求唯一绑定有效代次，旧凭据失效时协调刷新或拒绝。
- 禁止结果包括覆盖其他配置、接受无效身份或借用他人凭据。
- 决策依据为 D2。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 并发续期、旧令牌重放、共用端口时的分流验证 |

## Usage Accounting Survives Process Replacement

- 风险为进程更换后少计或重复计费。
- 前置状态为旧累计 100。
- 触发条件为恢复后首次报告 150 并重复投递。
- 必须成立的行为是延续时只计 50，重置时只计 150，语义不明保留待核对记录。
- 禁止结果包括按大小推断基线或重复记账。
- 决策依据为 D3。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 两种累计语义、未知来源及跨代次幂等对账 |
