# Agent 后台进程回收

依据 [Desktop 按环境标记回收 Agent 后台进程](../../../decisions/node/agent-runtime/20261204-reclaim-agent-background-processes-by-environment-mark.md)
（`approved`）。决策尚未实现，下列义务都是 `Missing`。Node 的会话停止与尝试标记仍由
[会话 MCP 刷新与宿主健康用例](session-mcp-lifecycle.md)约束，本文不推导它们。

| 用例 | 对应不变量 |
| --- | --- |
| [A Session Stop Reclaims Only Its Own Session's Background Processes](#a-session-stop-reclaims-only-its-own-sessions-background-processes) | 4、7、12 |
| [Every Registration End Reclaims And A Kept Registration Never Does](#every-registration-end-reclaims-and-a-kept-registration-never-does) | 5 |
| [A Plugin Generation End Reclaims Every Process Still Carrying Its Mark](#a-plugin-generation-end-reclaims-every-process-still-carrying-its-mark) | 1、2、6 |
| [Frozen Processes Always Settle And A Timed Out Reclaim Touches No New Process](#frozen-processes-always-settle-and-a-timed-out-reclaim-touches-no-new-process) | 9、13、14 |
| [A Session Mark Declaration Degrades Safely](#a-session-mark-declaration-degrades-safely) | 3 |
| [A Reclaim Never Changes The Stop Outcome Or Leaks Environment](#a-reclaim-never-changes-the-stop-outcome-or-leaks-environment) | 8、10 |
| [Windows And Node Keep Their Current Behavior](#windows-and-node-keep-their-current-behavior) | 11 |

## A Session Stop Reclaims Only Its Own Session's Background Processes

### 风险

会话停止后 Agent 用 `&`、`nohup`、`setsid` 起的后台进程继续写工作区；或者反过来，误杀共用 CLI 的另一个会话、用户自己终端里
恢复同一个 provider 会话起的命令、Agent CLI 与插件进程本身、上一次运行留下的进程，或者经 `sudo` 换了用户的子进程；PID 复用
时结束了无关进程。

### 前置状态与触发

Linux 上同一插件代 `G` 服务两个会话 S1（`ses_a`）与 S2（`ses_b`），插件声明 `sessionMarkEnv`。S1 起 `cmd &`、`nohup cmd &`、
`setsid` 守护进程和一个清空环境的子进程（父进程仍活着）；S2 起 `cmd &`；另有：不带 `G` 但带 `ses_a` 的进程、S1 登记起点之前
启动且带 `ses_a` 的进程、带标记父进程下属于其他用户的子进程、扫描与发信号之间 PID 被复用的进程。停止 S1。

### 必须成立

- S1 的三个后台进程和经仍活着的父进程认领的清空环境子进程都被结束；
- S2 的进程、不带 `G` 的进程、起点之前的进程、Agent CLI 与插件进程都存活；
- 属于其他用户的子进程不被认领、不被冻结、不收到任何信号，也不经它向下传递认领；
- 每个信号发出前按进程号与启动 tick 复核，被复用的 PID 不收到信号。

### 禁止结果

S1 的后台进程在 `stop_session` 返回后仍存活；任何不满足四个条件且不经同用户父进程链认领的进程收到信号。

### 验证义务与证据

| 义务 | 直接证据与缺口 | 状态 |
| --- | --- | --- |
| 四个条件同时成立才认领，父进程链认领同样限当前用户 | 尚未实现，无直接证据 | Missing |
| 不带当前代 token、起点之前、其他会话的进程存活 | 尚未实现，无直接证据 | Missing |
| PID 复用时不发信号 | 尚未实现，无直接证据 | Missing |
| 真实 OpenCode（插件内置版本）停止会话后 `&`、`nohup`、`setsid` 进程被结束，另一个会话的进程存活 | 尚未实现，无直接证据 | Missing |

### 决策依据

D3、D6，不变量 4、7、12。

## Every Registration End Reclaims And A Kept Registration Never Does

### 风险

宽范围的“登记结束”漏掉某个入口（尤其不经过 `close_provider_session` 的连接丢失），后台进程在会话转为已停止后残留；或者在登记
继续的路径上回收，结束了会话下一轮还要用的开发服务器。

### 前置状态与触发

E15 在登记满额时保留一条空闲会话，触发回收并再次向该会话发送。逐个触发 ADR D3 的 E1–E15，每个入口前会话都起过一个带标记的后台进程。E13 含标题轮询中（`run_title_poll`）的连接丢失；
E14 分别注入附着时 `session/load` 失败、超时（先发 `session/cancel`）、收到权限请求和等待回应时连接丢失，随后重建 provider
会话，另在须保留 provider 身份时注入一次恢复失败（直接返回错误）。E3 分别触发切换 Agent（目标 Agent 先建新登记，再经
`stop_actor` → `Stop` 停掉旧 actor）和管理者直接丢弃 actor（`release`）。另触发一轮正常完成、取消后通道可复用（含静默策略取消后同通道重发）、同通道
MCP 刷新成功、附着中 provider 会话 id 尚未返回时连接丢失。

### 必须成立

- E1–E15 每个入口之后，该登记的后台进程被结束；E12、E14 之后新建的登记以新的起点开始；
- E14 的每种恢复失败（含超时与等待回应时断线）都回收这次恢复的登记：需要重建时回收返回后再发 `session/new`，直接返回错误时同样回收；
- E3 的两条入口都回收旧登记：切换 Agent 在 `Stop` 的收尾里回收，直接丢弃 actor 在 `release` 里回收；
- 不回收的路径上后台进程存活，同通道 MCP 刷新不改变起点；
- 同一代插件上重新附着时，回收返回之前同一会话不开始下一次登记；
- 切换 Agent 时新登记先于旧回收开始，旧回收不结束新 Agent 登记里起的进程（插件代 token 不同）。

### 禁止结果

某个登记结束入口之后后台进程仍存活；登记继续的路径上有进程被结束；切换 Agent 后新 Agent 起的进程被旧回收结束。

### 验证义务与证据

| 义务 | 直接证据与缺口 | 状态 |
| --- | --- | --- |
| E1–E15 每个入口都回收（含 `ConnectionLost`，包括标题轮询中） | 尚未实现，无直接证据 | Missing |
| E15 空闲登记结束后回收其后台进程，再附着时建立新起点 | 会话重新附着用例未验证进程回收 | Missing |
| E14：`session/load` 失败、超时、收到权限请求、等待时断线后回收这次恢复的登记，重建在回收返回后；直接返回错误时同样回收 | 尚未实现，无直接证据 | Missing |
| E3：切换 Agent 经 `stop_actor` → `Stop` 回收，直接丢弃 actor 经 `release` 回收 | 尚未实现，无直接证据 | Missing |
| 一轮完成、可复用的取消与重发、同通道 MCP 刷新不回收 | 尚未实现，无直接证据 | Missing |
| 同一代插件上重新附着时下一次登记在旧回收返回之后开始，E12、E14 的新登记取新起点 | 尚未实现，无直接证据 | Missing |
| 切换 Agent 时新登记先开始，旧回收不认领新 Agent 的进程，两个插件同名变量且 provider 会话 id 相同时也不认领 | 尚未实现，无直接证据 | Missing |

### 决策依据

D3、D5，不变量 5。

## A Plugin Generation End Reclaims Every Process Still Carrying Its Mark

### 风险

没有声明会话变量的 Agent（Claude Code 的 `nohup … &`）在插件停止或退出应用后仍留下进程；插件或环境提供者覆盖、去掉了标记，
直接起的 CLI 没有标记；新一代插件的进程被旧一代的回收结束；退出应用被回收拖住。

### 前置状态与触发

Linux 上 Agent 插件经宿主 `ora/childprocess/spawn` 和自己直接起子进程，子进程再起脱组后台进程；插件在 spawn 请求里传入
`ORA_PLUGIN_PROCESS`，环境提供者与宿主继承环境也带同名键（嵌套时继承值非空）。分别触发插件停止、卸载、升级替换、崩溃退出、
退出应用；另在旧一代回收时已有新一代的进程；退出应用时多个插件各有大量待回收进程。

### 必须成立

- 两条启动路径的后代都带宿主写入的 `ORA_PLUGIN_PROCESS`，宿主值最后生效，嵌套时保留外层 token；
- 每种代结束之后，带这一代 token、启动晚于插件进程的同用户进程都被结束，在原有整树终止之后执行；
- 新一代的进程不被旧一代的回收认领；
- 退出应用时全部插件的回收在 10 秒总预算内结束或放弃，不拖住退出。

### 禁止结果

代结束后带该代 token 的进程存活；插件能让标记消失或改值；新一代进程被结束；退出超出总预算。

### 验证义务与证据

| 义务 | 直接证据与缺口 | 状态 |
| --- | --- | --- |
| 宿主 spawn 与插件直接起的后代都带标记，宿主值覆盖插件、提供者与继承值，嵌套保留外层 | 尚未实现，无直接证据 | Missing |
| 停止、卸载、升级、崩溃、退出应用后都回收这一代的进程 | 尚未实现，无直接证据 | Missing |
| 旧一代回收不认领新一代进程 | 尚未实现，无直接证据 | Missing |
| 退出应用 10 秒总预算 | 尚未实现，无直接证据 | Missing |
| 真实 Claude Code 的 `nohup … &` 在退出应用后不残留 | 尚未实现，无直接证据 | Missing |

### 决策依据

D1、D4，不变量 1、2、6。

## Frozen Processes Always Settle And A Timed Out Reclaim Touches No New Process

### 风险

被冻结的进程因收尾时 pidfd 打不开而一直停在停止态，直到插件退出；回收超时后 worker 仍在扫描，同一会话重新附着后旧扫描认领并
结束新登记刚起的进程；扫描挂住时占住 Tokio 运行时，或已冻结的进程跟着一直停在停止态。

### 前置状态与触发

注入：冻结之后 fd 耗尽；冻结前 pidfd 打不开；认领数超过 256；冻结之后扫描持续阻塞超过 2 秒；回收超过 5 秒截止（含排队等待），
随后同一会话在同一代插件上以 `session/load` 重新附着并起新进程；排队时已过期的回收。

### 必须成立

- 只冻结已取得并保留 pidfd 的进程，保留数至多 256，超出的直接被杀不冻结；
- 每个被冻结的进程在回收结束前被 `SIGKILL`，发送失败时被 `SIGCONT`，任何退出路径（正常、扫描出错、看门狗、截止取消）都不留停止态进程；
- 扫描持续阻塞时，看门狗（`environment_mark/freeze.rs` 的 `kill_within`）在冻结开始后 2 秒内独立结束或恢复已冻结进程，不等扫描返回；
- 截止之后 worker 不再扫描、认领或向新发现的进程发信号，只收尾已冻结的进程；排队时已过期的回收不执行；
- 同一代插件上重新附着时，新登记的进程不被旧回收结束；扫描与信号不在 Tokio 运行时线程上执行。

### 禁止结果

回收结束后仍有被它冻结的进程处于停止态；截止之后有新发现的进程收到信号；新登记的进程被旧回收结束。

### 验证义务与证据

| 义务 | 直接证据与缺口 | 状态 |
| --- | --- | --- |
| 冻结前保留 pidfd，上限 256，超出直接杀 | 尚未实现，无直接证据 | Missing |
| 每条退出路径都结束或恢复已冻结进程 | 尚未实现，无直接证据 | Missing |
| 扫描持续阻塞时看门狗 2 秒内独立结束或恢复已冻结进程 | 尚未实现，无直接证据 | Missing |
| 截止后在 worker 上取消，不触碰新进程，过期的排队回收不执行 | 尚未实现，无直接证据 | Missing |
| 同一代插件上重新附着后旧回收不结束新登记的进程 | 尚未实现，无直接证据 | Missing |

### 决策依据

D3、D6，不变量 9、13、14。

## A Session Mark Declaration Degrades Safely

### 风险

新字段破坏新旧宿主与插件的握手；非法或越界的变量名（`ORA_` 前缀、含 `=`）让宿主按宿主保留变量匹配，或让插件启动失败；非
Agent 插件借字段影响回收。

### 前置状态与触发

新 Desktop 配不带 `sessionMarkEnv` 的旧插件；旧 Desktop 配带字段的新插件；声明非法名、`ORA_` 前缀名；Workbench 插件带字段；
provider 会话 id 为空或含 `:`。

### 必须成立

- 所有配对都能完成握手，插件照常启动；
- 没有声明、非法声明、非 Agent 插件的声明都视为没有声明，会话级回收不生效、写警告，插件级照常；
- id 构不成合法 token 时跳过会话级回收并写警告。

### 禁止结果

握手或插件启动因字段失败；按非法或保留名匹配并结束进程。

### 验证义务与证据

| 义务 | 直接证据与缺口 | 状态 |
| --- | --- | --- |
| 新旧宿主与插件配对握手兼容 | 尚未实现，无直接证据 | Missing |
| 非法名、`ORA_` 前缀、非 Agent 插件的声明被忽略并告警 | 尚未实现，无直接证据 | Missing |
| 非法 provider 会话 id 跳过会话级回收 | 尚未实现，无直接证据 | Missing |

### 决策依据

D2、D3，不变量 3。

## A Reclaim Never Changes The Stop Outcome Or Leaks Environment

### 风险

回收失败让 `stop_session` 报错或会话卡在非停止状态；扫描读到的其他进程环境（可能含凭据）进入日志或诊断包。

### 前置状态与触发

注入 procfs 无法枚举、fd 耗尽、环境不可读、预算到期；被扫描的进程环境里放入可识别的秘密值；导出诊断包。

### 必须成立

- 每种失败下 `stop_session` 都成功，会话记为已停止，只写一条含插件 ID、Ora 会话 ID、进程数与耗时的警告；
- 日志与诊断包里没有任何被扫描进程的环境内容或命令行。

### 禁止结果

回收失败使停止失败、重试或产生 Unknown；秘密值出现在日志或诊断包里。

### 验证义务与证据

| 义务 | 直接证据与缺口 | 状态 |
| --- | --- | --- |
| 回收失败不改变停止结果，只告警 | 尚未实现，无直接证据 | Missing |
| 环境内容与命令行不进入日志与诊断包 | 尚未实现，无直接证据 | Missing |

### 决策依据

D6，不变量 8、10。

## Windows And Node Keep Their Current Behavior

### 风险

Linux 专属的扫描使 Windows 构建失败或改变 Windows 的停止行为；共享 crate 的新接口让 Node 多设一个标记或在会话结束时多做一次
扫描，与尝试标记的停止证据交织。

### 前置状态与触发

Windows 上停止会话与插件；Node 上跑一次会话执行到结束。

### 必须成立

- Windows 构建通过，设置字段与 `ORA_PLUGIN_PROCESS`，但不扫描、不发信号，停止行为与改动前相同；
- Node 不设置 `ORA_PLUGIN_PROCESS`，会话进程回收接口为空实现，尝试标记的停止与证据不变。

### 禁止结果

Windows 构建失败或出现新的信号；Node 的环境多出 `ORA_PLUGIN_PROCESS` 或停止路径行为变化。

### 验证义务与证据

| 义务 | 直接证据与缺口 | 状态 |
| --- | --- | --- |
| Windows 构建通过且不扫描、不发信号 | 尚未实现，无直接证据 | Missing |
| Node 不设置标记、不做会话级回收 | 尚未实现，无直接证据 | Missing |

### 决策依据

D7、D8，不变量 11。
