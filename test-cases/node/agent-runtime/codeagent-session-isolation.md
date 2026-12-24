# CodeAgent 会话隔离与恢复

各用例依据 [CodeAgent 会话隔离 ADR](../../../decisions/node/agent-runtime/20261221-codeagent-session-isolation.md)。证据区分真机验收、进程替身和单实例测试。独占模式下的结果只适用于启用该模式的构建。

## Late Requests Cannot Disrupt Another Session

- 风险为乙本轮或下一轮被误取消或误切换。
- 前置状态为甲已取消，乙正在请求私有模型。
- 触发条件为甲后发的辅助请求进入代理并返回 504，分别允许和禁止降级。
- 必须成立的行为是乙两轮实际命中私有上游且正常完成。
- 禁止结果包括乙收到取消、断流、切换或重发，即使最终完成也算失败。
- 决策依据为 D2。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Covered | [Windows 独占验收包 4ed9699 双 CLI 对照](https://github.com/ora-space/circus/issues/2285#issuecomment-7935733994)及[源码对应 a47a029 的独占构建复验](https://github.com/ora-space/circus/issues/2285#issuecomment-7941451654)。互换角色，分别允许和禁止降级。取消方 CLI 自发的辅助请求在对方私有请求在途时收到 504，对方当前轮及下一轮均命中模拟私有上游并正常结束，未观察到取消、断流、切换或重发。允许组仅核对本地降级决定，不证明 W3 调用成功 |
| Missing | 默认发行包启用独占模式后，用该包在真机复验双向迟到 504，分别允许和禁止降级，核对另一会话两轮均命中私有上游且无取消、断流、切换或重发 |
| Partial | [双路由回归](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/session-processes_test.ts#L233) 用进程替身区分甲迟到的 504 和乙自身的 504，未覆盖真机双向矩阵 |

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
| Partial | [双 CLI 禁止降级对照](https://github.com/ora-space/circus/issues/2285#issuecomment-7935733994) 对受保护方自身注入单次 504，两个方向都观察到取消。探针观察耗时不等同于取消写出和上游中止的分段计时 |
| Missing | 双进程逐类故障核对两处 30 秒时限、断流及授权后的切换与重发，核对另一会话无恢复动作 |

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
| Partial | [两套独立路由与模拟 CLI](https://github.com/ora-space/circus/issues/2292#issuecomment-7907612987) 验证仅故障方本地降级，服务端切至 company 并主动刷新后两方均选公司模型 |
| Missing | 真实双进程跨轮核对实际模型、计数和刷新前后时序 |

## Session Reload Reuses The Live Generation

- 风险为 MCP 刷新或重附着被误拒，以及换号后列表泄露其他账号的会话。
- 前置状态为管理进程已协商，存在存量会话。
- 触发条件为列会话、新建、首次加载、恢复及并发重复加载。
- 必须成立的行为是列表只展示当前账号归属校验通过的已发布映射并去重，首次绑定重放协商，刷新在同一进程完成，失效后先回收再替换。
- 禁止结果包括重复占位、管理进程接收 prompt 或未隔离的 fork。
- 决策依据为 D1。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | [桌面入口与进程替身](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/desktop-sessions_test.ts#L185) 验证拒绝 fork、同会话加载不额外创建进程，以及列表结果 |
| Missing | 真机核对能力声明、并发加载时的进程身份、协商及替换顺序 |
| Missing | 独占列表分页及换号期间只显示当前账号有效映射。核对首次提示、迟到响应、删除、同 ID 不同工作区及回落 ACP。已停止的会话不得从管理端旧行补取标题，未知及异账号行不得透出。SDK 不支持列表不能作为过滤证据 |

## Child Failure Cannot Redirect Replies

- 风险为权限串线或崩溃扩大。
- 前置状态为两个 CLI 同时以相同 ID 请求权限。
- 触发条件为乱序答复、甲崩溃、旧代次迟到答复和后续 prompt。
- 必须成立的行为是双向请求各回原处，乙完成，甲原轮明确失败，新轮先恢复原身份。
- 禁止结果包括插件退出、跨代次投递、原轮重发或恢复失败仍发送。
- 决策依据为 D1。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 进程替身覆盖[权限请求 ID 相同](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/session-processes_test.ts#L86)及[崩溃后拒绝旧回复、另一会话正常完成](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/session-processes_test.ts#L107) |
| Missing | 真机双向 ID 冲突与子进程退出组合，分别验证恢复成功与失败时的身份及投递顺序 |

## Session Slots Are Released Only After Exit

- 风险为名额泄漏或超额运行。
- 前置状态为总容量含独立管理进程，工作名额已满。
- 触发条件为新建、取消、重复关闭、启动失败、退出超时及重试。
- 必须成立的行为是插件声明并处理 close，满额时仅按 D3 释放合格会话，未启用或无候选时提示停止会话。确认退出后只归还一次，无子进程的失败立即释放。
- 禁止结果包括取消单轮释放名额、退出超时提前复用、超限共享或释放不合格的会话。
- 决策依据为 D1、D3。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 进程替身验证[退出超时保留名额](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/session-processes_test.ts#L151)、[创建失败归还名额](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/session-processes_test.ts#L171)及[重开时并发关闭共享清理结果](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/desktop-sessions_test.ts#L503-L515) |
| Missing | 实测启动峰值、稳态与并发上限，核对退出、名额及平台清理 |

## Idle Release Protects Ongoing Work

- 风险为空闲判断错误，中断工作或在容量附近反复冷启动。
- 前置状态为隔离构建显式启用自动释放，管理进程独立，工作会话含不同空闲时长、不可恢复会话和仍有后台工作的会话。
- 触发条件为空闲跨过 2 小时，或满额时新增及唤醒并发。分别在选中后、开始终止前和开始终止后发送新消息。
- 必须成立的行为是按 D3 核验归属及最近一轮持久化，满额时仅选空闲至少 5 分钟且最久未用的合格会话。没有候选时拒绝新增。终止前有新操作就放弃释放，终止后先等清理确认再唤醒。
- 禁止结果包括释放管理进程、打断后台子代理或命令、在无法识别后台工作的传输上启用回收、挤掉忙碌会话或超额分配。
- 决策依据为 D1、D3。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 真实 CLI 验证超时、最短空闲边界、候选顺序、并发抢占、无候选拒绝和终止前后的新操作 |
| Missing | 按传输核实后台子代理、后台命令、工具、权限、代理流及故障恢复保护，含无法识别时关闭回收 |
| Missing | 核对最后一轮未落盘、历史损坏、映射失效时不释放及退出失败时不复用 |

## Parked Sessions Wake With Their Context

- 风险为恢复错误身份、丢失设置或后台刷新造成批量唤醒。
- 前置状态为原账号在同一工作区成功修改模式并完成一轮，随后释放会话进程。
- 触发条件为反复自动刷新 MCP，再发消息或修改设置，并注入加载失败、设置恢复失败、取消、换号和显式关闭。
- 必须成立的行为是后台刷新只更新恢复参数，不改变空闲时钟、不占名额。唤醒核对原会话及最新上下文，应用最新 MCP，先恢复最后生效的用户设置再执行新操作一次。失败保留历史，允许重试。
- 禁止结果包括重放历史或工具、空白替代、重置用户设置后继续发送、错误归属、计量重复或漏计。
- 决策依据为 D1、D3。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 真实 CLI 核对消息与设置两条唤醒路径、恢复顺序、错误拒绝、取消和重试 |
| Missing | 新建后未做过显式加载的会话也能按初始工作区、原 ID 和最新 MCP 配置恢复 |
| Missing | 唤醒加载未返回时显式关闭，再放行迟到的成功结果。绑定不重新发布、原操作不提交，再次使用须显式加载 |
| Missing | 同一已释放会话分别触发自动刷新和显式重载，前者只更新配置，后者恢复上下文后才回应成功 |
| Missing | Desktop 多会话 MCP 刷新不批量唤醒、不挤占、不延长空闲时间，唤醒使用最新参数 |
| Missing | 对账验证跨代用量延续、重新累计及未知来源，核实旧凭据迟到写回不会覆盖新代次 |

## Session History Survives Directory Isolation

- 风险为旧记录丢失或跨用户读取。
- 前置状态为旧目录有同工作区多份记录。用同一份已证实可迁移的原始快照建立两个均无映射的独立副本。首次导入只改变当前 W3 登录，其余条件相同。
- 触发条件为首次导入、途中崩溃、重启、关闭及显式删除。
- 必须成立的行为是只导入对应记录，验证身份后发布映射，失败保留原件，重启复用，关闭保留历史。异账号或证据不足时必须在复制或启动导入进程前明确拒绝，原件逐字节不变且不发布映射。
- 禁止结果包括路径逃逸、复制凭据、旧副本覆盖新记录或删除后复活。
- 决策依据为 D3。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Missing | 以受控样本核实原件来源版本和字段语义，未知版本不得凭原生字段迁移。两条路径均拒绝同名回落身份、工作区编码碰撞、证据冲突或校验期间换号 |
| Missing | 若启用共享目录新会话的插件归属凭据，验证成功返回前写入、同账号可用、异账号拒绝、旧记录不补签、替换及实例重建后拒绝、删除时失效。未经证实的候选字段不同不能单独否定有效凭据，已确认的创建工号冲突则必须拒绝 |
| Partial | 临时目录验证[按会话导入且保留原件](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/session-storage_test.ts#L90)、[拒绝错误身份后不发布映射](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/session-storage_test.ts#L121)和[中断删除后续清理](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/session-storage_test.ts#L249) |
| Partial | [Windows 真机首次导入](https://github.com/ora-space/circus/issues/2285#issuecomment-7941451654) 中，CLI 在临时目录新建的记录首行有会话 ID 和工作区，缺少顶层账号，后续也没有三项同时匹配的记录。插件明确拒绝导入，未启动导入进程，原件不变。[归属拒绝用例](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/a47a029cf172b1691bb085d9cf8172568349c8e0/tests/desktop-sessions_test.ts#L318-L373) 另覆盖同名回落身份、错误工作区和记录冲突 |
| Missing | 可信原账号证据齐备的真实存量记录在同账号下成功迁移并由 CLI 重载，另验证附件保留与迁移中崩溃后的恢复 |
| Missing | 以同账号可迁移的同一份真实存量快照为对照，在尚无映射且其余条件相同的副本上只换用与可信原账号不同的 W3 账号。首次导入须在复制任何文件或启动导入进程之前明确拒绝，原件逐字节不变且不发布映射 |

## Credentials Belong To One Process Generation

- 风险为凭据轮换导致串线。
- 前置状态为两进程使用不同设置和 bearer。
- 触发条件为分别续期 W3、轮换和撤销本机身份。
- 必须成立的行为是请求唯一绑定有效代次，旧凭据失效时协调刷新或拒绝。
- 禁止结果包括覆盖其他配置、接受无效身份或借用他人凭据。
- 决策依据为 D2。

| 证据状态 | 验证义务与证据 |
| --- | --- |
| Partial | 本地夹具验证[配置目录分离、旧 bearer 撤销](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/session-storage_test.ts#L56)及[旧续期结果不回滚新凭据](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/ce35f1754adfe1964ab35c50e611c79d82b18f07/tests/session-storage_test.ts#L267) |
| Partial | [Windows 真机与模拟凭据](https://github.com/ora-space/circus/issues/2285#issuecomment-7941451654) 验证独占 CLI 从 A 换至 B 再换至 C，个人账号保持 A 或跟进至 B 时，后续进程配置与策略请求身份均符合预期，个人文件不被插件改写。另见[连续换号回归](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/a47a029cf172b1691bb085d9cf8172568349c8e0/tests/desktop-sessions_test.ts#L836-L934) |
| Missing | 真实 W3 并发续期、凭据选择与旧令牌重放，若共用端口还需验证分流 |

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
