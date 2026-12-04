---
status: implemented
---

# Timeout 策略按未决工具的 kind 计时：execute 暂停、非委托的其余工具改用 10 分钟静默窗口，重发前等待 Agent 收敛

`timeout` 静默策略不再把 `pending` 工具当作“只续期一次”的普通活动。`PromptLiveness` 按本次尝试中未结束的父工具
选择计时方式：有工具 `in_progress` 时暂停（现状）；否则有 `kind = execute` 的 `pending` 工具时同样暂停；否则有 `kind`
既不是 `execute` 也不是 `think` 的 `pending` 工具时使用 10 分钟的未决工具静默窗口，任何有意义的活动都把它重新计满；
其余情况（没有未决工具，或只有 `pending` 的 `think` 委托）仍使用 45/60/90/120 秒的基础窗口，委托由
[`20261118`](20261118-codeagent-subagent-update-channel.md) D6 的子代理帧续期，规则不变。计时方式切换时，从触发切换的
事件起重新计满新窗口。看门狗到期后的取消与重发流程保留，只在 Agent 以 `Cancelled` 回应原请求之后、写出重发的
`session/prompt` 之前增加 2 秒收敛等待；等待期间若仍收到归属于被取消那次尝试的回合帧，不重发，本轮以独立的失败原因
`agent_not_stopped` 结束，桌面聊天显示与超时不同的专用说明。超时告警增加窗口类型与未决工具 kind 统计，仍不记录工具标题或
参数。

本文处于 `implemented`：desktop 的 `ora-agent-runtime`（计时选择、收敛等待与重发）、`ora-history` 的 `TurnFailureCode`、
公共错误契约、桌面聊天的错误文案与 `docs/agents/agent-runtime.md` 中英文版本已按本文实现。批准前补做的两项取证（CodeAgent
的 Bash 默认超时、CodeAgent 回应 `Cancelled` 后是否仍在执行原尝试）结果登记在 D2 与“风险与本决策未解决的问题”。只改变 `timeout`
策略，普通聊天与未配置的工作流节点都使用它；工作流的有限 `wait` 与 `unbounded` 不变。不改变 ACP 传输、
`PromptSessionEvent` / `LoadSessionEvent` 与 JSONL schema v2（`failure.code` 的新值按
[`20261124`](../protocol/20261124-turn-failure-reason-distinct-from-cancel.md) D4 由旧读者当作 `internal` 读取），不迁移历史。
本 ADR 不决定是否取消自动重发，也不处理 Agent 不执行 `session/cancel` 时停止按钮的升级（见“本决策未解决的问题”）。

## 问题与证据

### 现行规则在两个阶段误判

工具调用在 ACP 上有两段静默，现行规则都按 45 秒处理：

| 阶段 | Agent 在做什么 | ACP 上能看到什么 | 时长性质 |
| --- | --- | --- | --- |
| 参数生成 | 模型逐 token 生成工具参数（`Write` 的整份文件内容就是参数） | 一条 `tool_call(status: pending)`，`rawInput` 常为空，之后无帧 | 有界：受单次调用输出 token 上限约束 |
| 工具执行 | Agent 进程执行命令、写盘或请求外部服务 | 规范要求 `in_progress`；部分 Agent 不发，停在 `pending` | 无界：e2e、构建可运行数十分钟 |

ACP 规范对 `pending` 的定义正是“工具尚未开始运行，因为输入仍在流式生成或正在等待授权”。现行
`PromptLiveness` 对一个工具第一次出现的 `pending` 只把窗口重新计满一次，之后不再续期，也不暂停；只有
`in_progress` 暂停计时。因此：

- 任何 Agent 在参数生成阶段静默超过 45 秒（大文件 `Write`）都会被取消；
- 不发 `in_progress` 的 Agent（所采 CodeAgent 版本、Gemini CLI）在执行阶段静默超过 45 秒也会被取消。

### 实测

| 序列 | 来源 | 时间线 | 结论 |
| --- | --- | --- | --- |
| CodeAgent 写大文件 | Ora 0.7.0 用户会话 JSONL（CodeAgent 插件版本未记录） | `Write` `pending`、`kind: edit`、`rawInput: {}` 于 09:51:26.360；45.06 秒后 `promptRetried`；重发后约 65 ms 收到正文 `[Session Error] Request was aborted.` 与 `end_turn` | 参数生成阶段被误判 |
| CodeAgent 运行 60 秒的 bash 循环 | 同一会话 | `Terminal` `pending`、`kind: execute`、`rawInput: {}` 于 09:49:06.906，与上一条思考同刻；45.27 秒后 `promptRetried`；同一工具随后以 `failed` 结束，标题此时才变为完整命令；重发后 90 ms 收到同样的 `Request was aborted.` | 执行阶段被误判；命令约 250 字符，参数生成只占数秒 |
| OpenCode 写 28 KB 文件 | 直连 `opencode acp`（2.4.2，模型 `deepseek-v4-flash`），不经 Ora | `pending`、`rawInput: {}` 于 5.05 秒；静默 79.4 秒；84.42 秒 `in_progress`，`rawInput` 28,820 字符；30 ms 后 `completed`；本轮输出 5,738 token | 静默全部是参数生成，写盘 30 ms；按 Ora 现行规则会在 50 秒处取消 |
| OpenCode 运行 70 秒命令 | 同上 | 3.85 秒 `in_progress`，静默 70.1 秒后 `completed` | 发 `in_progress` 的 Agent 在执行阶段不受影响 |
| 手动停止后立即发新消息 | 用户在 Ora 中复现 CodeAgent bash 循环 | 停止后 1 秒内发出新消息，正常回答 | 同一 provider 会话在 `Cancelled` 之后可继续使用，失败只出现在毫秒级的自动重发上 |

按实测速度（约 72 token/秒），10 分钟约 4.3 万 token，已超过常见模型单次调用的输出上限；执行阶段则没有这样的上界。

### `kind` 是 ACP 标准字段

`ToolKind` 由 ACP schema 定义（`read`、`edit`、`delete`、`move`、`search`、`execute`、`think`、`fetch`、
`switch_mode`、`other`，缺省为 `other`），由 Agent 在 `tool_call` / `tool_call_update` 中声明。各实现对本决策
相关工具的映射一致：

| 工具 | OpenCode | claude-code-acp | Gemini CLI | CodeAgent（实测） |
| --- | --- | --- | --- | --- |
| Shell / Bash | `execute` | `execute` | `execute` | `execute` |
| Write / Edit | `edit` | `edit` | `edit` | `edit` |
| 子代理委托 | `think` | `think` | — | `think`（`Task`） |
| MCP 工具 | `other` | `other` | `other` | 未采到 |

### 业界做法

Codex、OpenCode、Gemini CLI、Zed 与 Claude Code 都没有“ACP 或客户端静默 N 秒即取消整轮”的机制。静默由能看到真实
状态的层处理：Agent 内的模型流空闲超时（Codex 300 秒、Gemini CLI 5 分钟、OpenCode 响应头 5 分钟与数据块间 15 分钟），
到期后重试单次模型请求；工具执行超时归执行层（Codex 默认 10 秒并杀进程组、OpenCode 2 分钟后转后台、Gemini CLI
无输出 5 分钟中止），结果交还模型，本轮继续；Zed 作为 ACP 客户端不对 `session/prompt` 计时。Ora 位于 ACP 之外，
只能看到 Agent 过滤后的摘要，静默不等于内部停滞。

## 继承与修改

承接本目录前序[会话尝试的进程带环境标记](20261120-attempt-mark-in-session-stop-evidence.md)，与其停止纳管规则
无交集，继承不变。本决策修改以下前序约定：

| 前序约定 | 处理 |
| --- | --- |
| [静默策略](../../desktop/core/workflow/20261008-prompt-inactivity-policy.md) D1：`timeout` 沿用首次 45 秒、重试 60/90/120 秒窗口及运行中工具暂停 | 修改：没有未决工具、或只有 `pending` 的 `think` 委托时窗口序列不变；有其他未决父工具时按本文 D1 选择暂停或未决工具窗口 |
| 同一 ADR D3：真实错误、取消、停止、宽限等终止路径 | 继承，不变 |
| 同一 ADR D4：诊断记录策略、尝试、窗口、静默时长与工具计数，不记录模型内容或工具参数 | 继承并扩展：增加窗口类型与未决工具 kind 统计（D4）；CodeAgent 会把完整命令写进工具标题，因此标题同样不记录 |
| [工作流等待上限](../../desktop/core/workflow/20261123-workflow-agent-wait-limit.md)：有限 `wait` 在工具运行与授权期间持续计时，`unbounded` 无期限，两者都不因静默重发 | 继承，不变：本文规则只作用于 `timeout` |
| [子代理投影](20261020-child-projection-history-and-diagnostics.md) D4：有效子来源的活动与子工具不重置、不暂停父计时 | 继承，不变：投影子工具不参与本文 D1 的未决工具判定，子代理的 `execute` 不会暂停父计时 |
| [CodeAgent 子代理通道](20261118-codeagent-subagent-update-channel.md) D6：父委托未结束时，指向它的子代理帧为父窗口续期但不暂停 | 继承，不变：`pending` 的 `think`（委托）工具继续按基础窗口计时，不套 10 分钟窗口，由子代理帧续期；续期把“当前适用的窗口”重新计满，委托单独未决时就是 45/60/90/120 秒，D6.3 接受的边界（子代理内单个工具超过当次窗口且期间没有帧，则取消父 prompt）与卡住的子代理 45 秒即被发现，都与现状相同。未决工具窗口在后续重试里也不放宽（D1） |
| 自动重发流程（[desktop#568](https://github.com/ora-space/desktop/pull/568)）：到期后 `session/cancel`，在 5 秒宽限内等待原请求以 `Cancelled` 回应，随即在同一 provider 会话上重发，至多 3 次 | 修改时机与一个出口，不改流程：`Cancelled` 之后增加 D3 的收敛等待与归属判定，等待内收到归属于被取消尝试的帧则不重发；窗口序列、次数与宽限不变；下一次窗口从重发实际写出时起算（D3） |
| [失败原因决策](../protocol/20261124-turn-failure-reason-distinct-from-cancel.md) D2 的失败码集合、D5 的重发条件 | 修改：D2 新增 `agent_not_stopped`（D3）；D5 “只有 Agent 回 `cancelled` 且还有下一个窗口时才重发”增加一项条件：收敛等待内没有归属于被取消尝试的帧。D5 其余规则不变，`no_progress` 的 `answer: cancelled` 仍只表示重发次数用尽 |
| 同一决策 D7 的终态 detail、D2 的“是否保留会话”判定、`TurnFailureSettled` | 继承，不变：`agent_not_stopped` 的一轮 Agent 已回应 `Cancelled`，是否保留仍按 [`20261124`](../protocol/20261124-turn-failure-reason-distinct-from-cancel.md) D2 与[轮次进程栅栏](../protocol/20261123-turn-process-fence-before-keeping-session.md)判定；没有选择失败后保留的会话，终态 detail 仍是 `agent_turn_failed` |
| 公共错误 `agent_timed_out` 及其文案 | 继承，不变；新增公共错误 `agent_not_stopped`（D3） |
| 授权等待暂停计时、授权应答重新计满窗口 | 继承，不变 |

## D1：按未决父工具选择计时方式

每次收到有意义的活动、工具状态或 kind 变化时，`PromptLiveness` 按下表从上到下取第一条成立的规则：

| 本次尝试中未结束的父工具 | 计时方式 |
| --- | --- |
| 存在 `in_progress` 的工具 | 暂停（现状） |
| 存在 `pending` 且 `kind = execute` 的工具 | 暂停 |
| 存在 `pending` 且 `kind` 既不是 `execute` 也不是 `think` 的工具（含 `kind` 缺失按 `other` 处理） | 未决工具窗口：10 分钟，每次有意义的活动重新计满 |
| 其余：没有未决工具，或未决的只有 `kind = think` 的工具（委托） | 基础窗口：按尝试序号取 45/60/90/120 秒（现状） |

- **kind 取值**：取该工具在本次尝试中最后一次声明的 `kind`，`tool_call_update` 改写时以新值为准。
- **计时方式切换**：从暂停恢复到计时，或在未决工具窗口与基础窗口之间切换时，从触发切换的事件起重新计满新窗口，不沿用
  切换前的截止时间。例如一个 `execute` 与一个 `edit` 同时 `pending`，`execute` 静默运行 12 分钟后结束时，剩下的 `edit`
  从这一刻起获得完整的 10 分钟。最后一个未决或运行中的工具 `completed` / `failed` 时，回到基础窗口并从该时刻起计满
  （现状规则）。
- **父工具**：沿用 `20261020` 的有效来源规则，带有效子来源的投影工具不计入；显式清除来源的工具回到父工具。
- **重试**：新尝试清除旧尝试的工具观察（现状）。未决工具窗口不随尝试序号放宽，每次尝试都是 10 分钟；没有未决工具时，
  基础窗口序列与重试上限保持不变，每次重发都要满足 D3 的条件，提前放弃重发时按 `agent_not_stopped` 归因。
- **委托续期**：子代理帧按 `20261118` D6 把父窗口重新计满。这里的“窗口”是当前适用的那一个：委托单独 `pending` 时是基础
  窗口，`pending` 的 `think` 不会让计时进入暂停或 10 分钟窗口；委托自身发 `in_progress` 时仍按第 1 行暂停，暂停优先于
  续期（D6.3）。委托与其他 `pending` 的非委托工具同时存在时，按第 2、3 行取暂停或 10 分钟窗口，卡住的子代理的发现也随之
  推迟到该窗口；模型在同一轮并行发出委托与长参数的工具调用时才会出现，接受这个边界。
- **有意义的活动**沿用现有判定，本文不改变哪些帧算活动，只改变活动重新计满的是哪个窗口；会话级通知与
  `usage_update` 不续期（现状）。

为什么按 kind 区分：Ora 只能从 ACP 帧推断阶段，`pending` 本身无法区分“正在生成参数”与“已在执行”。

- `execute` 的参数是一条命令，生成只需数秒；它的 `pending` 静默基本都是执行，而执行时长没有上界，任何固定窗口都会
  误杀合法的长命令（e2e、构建）。暂停是唯一不误杀的选择。
- `edit` 的执行是毫秒级的写盘，`pending` 静默基本都是参数生成。参数生成受输出 token 上限约束，10 分钟足够覆盖，
  同时保留对模型流真正中断的兜底。
- `other` 无法从 kind 判断阶段，取有界的 10 分钟；代价见“风险”。
- `think`（委托）不套 10 分钟窗口：委托期间父流本来就静默，续期靠子代理帧（D6）。若给 `pending` 的委托 10 分钟，卡住的
  子代理要 10 分钟才会被发现，而现状 45 秒就能发现；子代理里的长命令是否会被误取消，由 D6.3 的既有边界与 CodeAgent
  侧补发 `in_progress` 解决，不在本文放宽。

`in_progress` 永远优先。按 kind 推断只是为不发 `in_progress` 的 Agent 准备的兜底；Agent 一旦按规范发送
`in_progress`，执行阶段由现有暂停规则覆盖，本表的第 2、3 行只影响参数生成阶段。

与 `20261118` 否决的“为 CodeAgent 放宽首个窗口”的区别：那个方案全局放宽，会掩盖父流在没有任何工具时的静默。本文
只在有未决的非委托工具这个可观察的状态下放宽，没有未决工具、或只有委托的静默仍按 45 秒起算。

## D2：execute 暂停后由谁兜底

`execute` 暂停后，Ora 不再从静默判定命令卡死。真正的死循环由以下两层处理：

1. **Agent 自己的工具超时**：业界 Agent 都对命令执行设上限并把超时作为工具结果交还模型。CodeAgent 的 Bash 有这一层，
   2026-12-03 直连 `codeagentcli --acp` 实测（CLI 1.2615.02.03，`agentInfo.version` 1.2605.00，模型
   `deepseek-v4.1-flash-1017`，手写 ACP 客户端逐帧记录）：
   - 工具定义（抓自请求体的 `tools[]`）有 `timeout` 参数，单位毫秒、上限 600000；工具说明写明默认 120000（2 分钟）；
   - 不带 `timeout` 的约 150 秒命令在约 2 分钟被终止，`tool_call_update` 为 `failed`，结果 `Exit code 143`（`SIGTERM`），
     帧里没有 `in_progress`；
   - 超时后顶层 bash 与 `sleep` 子进程都已消失，进程树被清理；
   - 显式 `timeout: 5000` 被采用，约 5 秒终止；
   - 长 `sleep` 另被 CLI 的预检拦截（`Blocked: sleep 150 …`），那是另一层守卫，不是超时。

   所以 CodeAgent 的前台 Bash 最长约 10 分钟（`timeout` 取上限）就会被它自己终止，`execute` 暂停的最坏情况在 CodeAgent
   上是有界的；`run_in_background` 的命令不在此列。这条只对所测的 CLI 版本成立，其他 Agent 的工具超时不在本文保证范围。
2. **用户手动停止**：始终可用，也是执行阶段唯一由 Ora 保证的兜底。

接受的代价：Agent 自身没有工具超时（或后台命令不受它约束）、命令又真的卡死时，本轮会一直等待到用户停止。相比之下，现行规则会在 45 秒取消
一个合法的长命令并重发，前面的工作全部作废，而 CodeAgent 的重发本身又会失败（D3），代价更高。

## D3：重发前等待 Agent 收敛

到期后的流程保持 `session/cancel` → 等原请求回应 → 仅当回应为 `Cancelled` 且还有剩余尝试时重发。在收到
`Cancelled` 之后、写出重发的 `session/prompt` 之前，增加一段收敛等待：

1. **时长**：2 秒，测试可注入。收到下面第 3 条的阻止重发的帧时立即结束等待，不必等满。只在还有下一次尝试时进入；最后
   一次尝试的取消得到回应后直接以 `no_progress` 失败，不等待。
2. **停止优先**：5 秒取消宽限与收敛等待期间到达的停止都以停止为准，本轮按该停止结束并答复它，不重发：Node 的回合取消、
   聊天的停止、`cancelSessionPrompt`、停止会话，以及宿主丢弃命令句柄。回合取消与它随后排入的停止命令同时可读时，回合取消
   优先，本轮按回合取消结束并标记“取消已生效”。在取消宽限内，首个回合取消的期限替换看门狗的 5 秒期限，聊天的停止和
   `cancelSessionPrompt` 沿用原来的 5 秒期限。取消类停止在适用的期限内等待 Agent 回应，以判定会话能否继续使用；停止会话与
   丢弃命令句柄无需等 Agent 回应，直接结束本轮并隔离通道。期间读到的其他命令保留，待 prompt 循环再次读取
   队列时处理。重发准备好之后、记录重试之前再检查一次停止；记录重试会写历史并回调宿主，写出 `session/prompt` 前再检查一次，
   这两次检查之间到达的停止同样不会让 Agent 收到重发。
3. **哪些帧阻止重发**：只有归属于被取消那次尝试的回合帧，归属沿用 `20261118` D3 的来源规则（与 `PromptLiveness` 同一函数），
   不逐帧另判。它们说明 Agent 回应 `Cancelled` 后仍在执行原尝试：
   - 父帧：按来源规则归属父流的回合更新，即正文、思考、`plan` 与父工具的 `tool_call` / `tool_call_update`。工具增量省略
     子来源命名空间时继承该工具的既有归属，显式清除、无效或冲突的来源退回父流；
   - 授权请求：一律按父帧处理（CodeAgent 子代理的授权请求不带子来源，见 `20261118` 的已知限制）；
   - 按同一规则归属子投影、且外层委托的 `toolCallId` 在被取消的尝试里仍是 `pending` 或 `in_progress` 的帧：委托仍在这次
     尝试中运行。外层委托 ID 不只从帧自带的来源取：子工具第一次带来源出现时，观察要把它的外层委托 ID 与该工具一起记
     下，之后省略来源的增量沿用这个已知的外层委托 ID，不能因为这一帧自己没带来源就当作“缺少外层 ID”而放行重发。观察因此
     记录工具到外层委托的映射，而不只是哪些工具属于子投影。

   不阻止重发的帧：会话级通知（现状，不算回合帧）；外层委托在被取消的尝试里已 `completed` / `failed` 的子投影帧，即已经
   返回回执的后台委托随后发来的更新（`20261118` D6.2：与父尝试的进展无关，照常投递）；归属子投影、但
   拿不到外层委托 ID（来源里没有，工具也没有已知的外层委托），或外层 ID 不属于被取消尝试的帧，因为无法归属。省略来源、
   但该工具已知外层委托的增量不在此列，按上一条沿用已知的外层委托判定。判定用被取消尝试的工具观察，重发写出之前不清除它，写出后随
   新尝试清除（D1）。
4. **等待期间的帧与授权**：收到的 `session/update` 照常作为本轮内容记录与展示，不论是否阻止重发。对迟到的授权请求回复
   `Cancelled`，与取消收敛现有做法一致，不创建待用户处理的授权项；授权请求本身仍算阻止重发的父帧。
5. **没有阻止重发的帧**：等待结束后按现状重发。下一次尝试的基础窗口从重发的 `session/prompt` 实际写出时起算，收敛等待
   不占用该窗口。
6. **有阻止重发的帧**：不重发，本轮以失败结束，`failure` 为独立的原因 `agent_not_stopped`（下文），并记一条告警，
   记录等待内收到的帧的数量与类型（不记内容）。
7. **路由故障**：取消宽限或收敛等待期间事件队列溢出时，本轮按 Ora 自身的溢出失败（`internal`）：取消该尝试，对仍在队列中的
   授权请求回复 `Cancelled`，隔离通道；溢出可能恰好丢掉了本应阻止重发的帧，所以不能据此重发。连接断开或路由丢失时，本轮
   以 `agent_unavailable` 失败，公共错误为 `agent_runtime_unavailable`，与流式期间断开相同，不报 `agent_timed_out`（聊天会把
   它读成重试已耗尽）。两者都不发出重试标记，也不记录 `promptRetried`。最后一次尝试有一处例外，见“风险”。

**`agent_not_stopped` 之后的 provider 会话**：这一轮结束时 Agent 按定义仍在执行原尝试，所以运行时不复用这条 provider
会话的通道。`agent_not_stopped` 与其他看门狗放弃一轮的失败走同一条路径：隔离通道（Agent 声明 `session/close` 时先尝试关闭
provider 会话；关闭是尽力而为，超时或出错都被忽略，隔离照常完成），会话记为已停止，用户的下一次发送经 `session/load` 或交接重新附着，不在原通道上继续。这沿用 desktop 运行时
对看门狗放弃一轮的既有处理，本文把它登记为 `agent_not_stopped` 必须满足的规则，不得为这个失败改成保留通道。Node 一侧：CodeAgent 不在已验证“轮次边界”的清单里，按
[取消决策](../protocol/20261116-cancel-turn-and-keep-session-after-turn-ends.md) D2 不保留会话，静止条件也会拦住，所以
Node 会话在这一轮之后结束，不会把迟到帧带进下一轮。残余风险见“风险”：隔离通道不能让原尝试停下，若 Agent 不声明
`session/close`、关闭失败或超时、`session/load` 又复用同一个 provider 会话 ID，原尝试的迟到帧仍可能到达重新附着的通道。

**失败原因与界面表现**（选“独立的失败原因”，不选“只换终态 detail”或 `no_progress` 加字段）：

- `TurnEnded.failure` 为 `{code: agent_not_stopped, attempts, answer: cancelled}`，`attempts` 是这一轮已写给 Agent 的
  `session/prompt` 次数，`answer` 恒为 `cancelled`。`stop_reason` 仍是 `cancelled`。它不是 `no_progress`：`no_progress`
  说的是看门狗放弃一轮停滞的尝试，而这里 Agent 并没有停滞，是没有停下。
- 运行时的失败错误带新的公共错误 `agent_not_stopped`（分类 `Unprocessable`，与 `agent_timed_out` 相同），标记 Agent 已
  回应，所以 Node 是否保留会话仍按 `20261124` D2 与轮次进程栅栏判定，本文不改变；运行时侧的通道处理见上一段。没有选择失败后保留的会话，终态 detail 仍是
  `agent_turn_failed`。
- 桌面聊天：这一轮显示为失败，沿用现有失败行（警告图标加公共错误对应的文案），文案与超时区分开，不显示“重试已耗尽”
  样式（该样式只对 `agent_timed_out` 出现）。文案由 `errors.agent_not_stopped` 提供，说明三点：没有自动重发、Agent 可能仍在执行、
  用户应先检查再发。中文为“Agent 在取消后仍在继续执行这一轮，没有自动重发。它可能已经修改文件或仍在运行命令，请先检查，
  再重新发送。”；英文为 “The agent kept working after the turn was cancelled, so it was not re-sent automatically. It may
  already have changed files or still be running commands. Check before sending again.”
- Thread 与 Controller：读到 `failure.code = agent_not_stopped` 的 Controller 按同样的三点自行展示；不认识这个码的
  旧 Controller 按 `20261124` D4 把它当作 `internal` 展示，只是文案不如专用说明准确，不影响行为。
- 选独立的失败原因而不是只换终态 detail 的原因：失败后保留会话时没有终态，detail 到不了用户；失败原因随 `TurnEnded` 进入
  历史与 Thread，保留与不保留两种路径都能看到。不选在 `no_progress` 上加字段的原因：旧读者会把它显示成普通超时，正是要
  区分开的东西。

为什么需要等待：现状已经等待 `Cancelled` 回应，但用户会话中 CodeAgent 在回应 `Cancelled` 后，重发在 65–90 ms 内就以
`Request was aborted.` 结束；同一会话中用户手动停止后 1 秒内发出的新消息正常完成。两条路径都复用同一 provider 会话，
差别只在 `Cancelled` 到下一次 `session/prompt` 的间隔。2 秒按手动验证的 1 秒取一倍余量。直连 CodeAgent 的实测与这个取值相容：取消后约 2 秒再发 `session/prompt`，正常完成；
而取消通知刚发出约 100 毫秒、`Cancelled` 回应尚未到达时就写出的新 `session/prompt`，被同一次取消吞掉，直接回 `cancelled`
而没有执行。后一种发生在回应之前，不是本流程的路径（D3 只在收到 `Cancelled` 之后才重发）；`Cancelled` 回应之后立即重发的
下限没有再测，所以 2 秒仍是余量取值，不是实测下限。第 3、6 条防止 Agent 没有真正
停下时，重发让同一任务在 provider 内并行执行两份，带副作用的工具被执行两次。为什么只算归属于被取消尝试的帧：已经返回
回执的后台委托的更新本来就与父尝试的进展无关，随时可能到达；把它们当作“Agent 没停”会让无关的后台输出把本可重发的一轮判成
失败。代价是外层 id 缺失的投影帧也不阻止重发，这类帧若恰好来自仍在执行的原尝试，就落入下文“风险”里 D3 拦不住的那一类。

## D4：诊断

超时告警（`prompt inactive; cancelling stalled attempt`）在现有字段之外记录：

- 当时的计时方式：`base`、`pending_tool` 或 `paused`（暂停时不会到期，用于后续状态日志）；
- 未决父工具按 kind 的计数，例如 `edit=1`；`pending` 的 `think` 也计入，它不影响计时方式，但进入诊断。

不记录工具标题、`rawInput` 或命令。D3 第 6 条的告警记录收敛等待内收到的回合帧数量与类型。

## 不变量

1. `timeout` 策略下，存在 `in_progress` 父工具或 `kind = execute` 的 `pending` 父工具时不会因静默取消本次尝试。
2. 存在 `kind` 既不是 `execute` 也不是 `think` 的 `pending` 父工具、且没有上一条的暂停条件时，只有连续 10 分钟没有有意义
   的活动才会到期；该窗口不随尝试序号变化。
3. 没有未决父工具、或未决的只有 `pending` 的 `think` 委托时，窗口序列、重试次数与失败归因与本决策之前一致；委托的卡住
   仍在基础窗口（首次 45 秒）内被发现。
4. 投影子工具不参与未决工具判定；子代理活动只按 `20261118` D6 续期，从不暂停父计时，续期重新计满的是当前适用的窗口。
5. 计时方式切换时，新窗口从触发切换的事件起完整计满，不沿用切换前的截止时间。
6. 自动重发只在 Agent 回应 `Cancelled`、收敛等待结束且等待期间没有收到归属于被取消尝试的回合帧之后写出；下一次窗口从写出
   时起算。
7. 收敛等待内收到阻止重发的帧时，本轮以 `agent_not_stopped` 结束，不记为 `no_progress`，不显示为超时；等待期间的授权请求
   一律回复 `Cancelled`，不产生待用户处理的授权项。
8. 以 `agent_not_stopped` 结束的一轮之后，desktop 运行时不在原通道上继续：下一次发送经 `session/load` 或交接重新附着。
9. 有限 `wait` 与 `unbounded` 的行为不受本决策影响。
10. 诊断不记录模型内容、工具标题或工具参数。
11. 取消宽限与收敛等待期间到达的停止优先于重发，本轮按该停止结束，Agent 不会收到重发；这期间的事件队列溢出与路由丢失同样
    不重发，分别以 `internal` 与 `agent_unavailable` 结束（最后一次尝试的溢出边界见“风险”）。

## 为什么不是这些替代方案

| 方案 | 未采用原因 |
| --- | --- |
| 所有 `pending` 工具都暂停计时 | 不误杀长命令，这一点优于本方案。但参数生成阶段模型流真的中断时 Ora 再无兜底；该阶段有界，用 10 分钟可以兜底且不误杀 |
| 全局把基础窗口放宽到 10 分钟，或默认改用 `wait` | 没有工具时的静默（模型在第一个 token 前卡住）也要等 10 分钟以上；`20261118` 已否决全局放宽 |
| 按 `rawInput` 是否为空判断阶段 | 非规范约定，各版本不一致：仓库中的 CodeAgent 抓包 `s1_complete` 的 Bash `pending` 带完整命令，用户版本对 Bash 与 Write 都只发 `{}` |
| 按工具名（`Bash`、`Write`）判断 | 工具名是 provider 私有词汇，各家不同；`kind` 是 ACP 标准字段，含义一致 |
| 要求 Agent 发送保活帧 | ACP 没有保活约定，OpenCode 等实现也不发；只能等各 Agent 修改，无法解决当前用户问题 |
| 取消自动重发，到期即结束本轮 | 与业界做法一致，模型请求重试本应由 Agent 负责。本次有意保留重发，先消除误判与重发竞态，是否移除另行决定 |
| 保持现状，只等待 `Cancelled` 回应后立即重发 | 用户会话中重发在 65–90 ms 内失败，自动重发对 CodeAgent 必然无效 |
| 用自适应的安静期（等待直到若干秒无帧）代替固定 2 秒 | 需要再定一个上限，且在 Agent 持续发帧时仍要决定是否重发；固定等待加“期间有帧即不重发”更简单，结论也明确 |
| `think`（委托）也用 10 分钟的未决工具窗口 | 子代理里长时间无帧的单个工具不再被误取消；但卡住的子代理要 10 分钟才被发现，现状 45 秒；owner 结论要求委托保持 `20261118` D6 |
| 收敛等待内收到帧时记为 `no_progress`，只在日志里区分 | 不新增码；但旧读者与桌面聊天都把它显示成普通超时，用户不知道 Agent 可能还在执行 |
| 只给终态 detail 新值，不新增失败原因 | 不改 `TurnFailureCode`；但选择失败后保留的会话没有终态，detail 到不了用户 |
| 收敛等待内任何投影帧（包括已返回回执的后台委托的更新）都阻止重发 | 判定最简单，对归属不确定的帧保守；但无关的后台输出会让本可重发的一轮失败，且 `20261118` D6.2 已明确这类更新与父尝试的进展无关 |
| `other` 也暂停 | 覆盖长时间运行的 MCP 工具，但 `other` 也是缺省值，覆盖面过宽，会让所有未声明 kind 的工具失去兜底 |

## 风险与本决策未解决的问题

- **`other` 工具在不发 `in_progress` 的 Agent 下仍可能被误杀**：MCP 工具一律为 `other`，执行超过 10 分钟会被取消。
  需要更长等待的场景可选择 `unbounded`；根本解决依赖 Agent 发送 `in_progress`。
- **kind 由 Agent 声明**：把 shell 标为 `other` 的 Agent 会退回 10 分钟窗口，不会比现状更差；把委托标为 `think` 之外的 kind
  的 Agent，委托会落入 10 分钟窗口，卡住的发现推迟到 10 分钟。
- **残留的 `pending` 工具会让计时长期暂停**：Agent 漏发 `execute` 工具的终态时，本轮剩余时间都不会因静默到期。这与现有
  `in_progress` 漏发终态的风险相同，回合结束时由既有收束规则处理。
- **D3 拦不住静默继续执行**：D3 只能发现收敛等待内仍在发帧的 Agent。若 CodeAgent 回应 `Cancelled` 后继续执行原尝试，而这
  2 秒内恰好没有任何帧（例如一个长命令仍在运行、一份文件仍在生成），第 3 条看不到任何东西，重发照常发生，原尝试与重发
  在同一 provider 会话里并行，带副作用的工具会被执行两次。本决策不能防止这种情况。用户会话里的现象与此一致：取消 28 分钟
  后 CodeAgent 描述了一份它声称已写完的文件，而 Ora 历史中取消之后没有任何帧（空闲期回合帧按设计被丢弃）。**是否真的发生
  已取证，部分排除**：直连 CodeAgent（版本同 D2）实测，取消必须以通知（不带 id）发送；带 id 的请求会得到
  `-32603 Unknown ext method: session/cancel`，取消不生效，而运行时用的是通知。以通知取消后：
  - 执行阶段（120 秒循环每秒写日志）：约 40 毫秒收到 `cancelled`，之后 3 分钟日志不再增长、进程树消失、没有任何新帧；
  - 参数生成阶段：模型仍在生成参数时取消（约 35 KB 文件），之后 180 秒文件始终不存在、没有新帧；`Write` 刚变成 `pending`、
    `rawInput` 仍为空时取消，之后 120 秒文件同样不存在。

  所以所测版本在这两种取消点上 `Cancelled` 之后确实停下，D3 拦不住的那类情况在这两个点上没有出现。**没有测的情形**：参数已完整
  生成、工具即将执行时取消；用户会话里取消数分钟后文件落盘、以及 28 分钟后描述已写完文件的现象，与这两个已测点都对不上，来源没有
  查明，所以本条风险保留。若再出现，需要 CodeAgent 侧在真正停下后才回应 `Cancelled`，或后续决策升级停止手段。
- **`agent_not_stopped` 之后迟到帧可能混进下一轮**：隔离通道（D3）不能让 Agent 停下。Agent 不声明 `session/close`、
  `session/close` 超时或出错（运行时只尝试关闭，失败被忽略，隔离照常完成，之后的 `session/load` 仍用原 provider 会话
  ID），或 `session/load` 复用同一个 provider 会话时，原尝试仍在发的帧可能到达重新附着的通道，混进用户的下一轮；这与取消未确认后
  迟到更新进入新发送是同一类问题，本决策不能消除，只靠展示文案要求用户先检查再发来降低后果。取证里在 `Cancelled` 之后 120
  秒对同一会话做了 `session/load`：只回放历史（用户消息与已 `failed` 的工具调用），没有原尝试的迟到帧，这个已测场景里没有出现
  混入；因为所测的取消点上 Agent 本来就停下了，这并不证明 Agent 仍在执行时重新附着是安全的，风险保留。
- **Node 的保留判定看不到收敛等待内消费的帧**：CodeAgent 不在已验证“轮次边界”的清单里，Node 不保留会话，不受影响。但一个
  已在清单里的 Agent 若回应 `Cancelled` 后只补发一条正文，D3 在本轮结束前消费并展示了它，Node 事后检查的空闲期流量可能为空，
  会话可能被错误保留。这在清单现状下不会发生，留给后续决策：把 D3 已观察到的回应后回合帧传入静止判定。
- **最后一次尝试的溢出可能按 `no_progress` 结束**：最后一次尝试的取消宽限内，Agent 的 `Cancelled` 回应先于路由溢出入队并
  被读到时，运行时已拿到回应，也没有下一次尝试，不再检查路由的终止控制消息，本轮按 `no_progress`（重试次数用尽）结束，而
  不是 D3 第 7 条的 `internal`。此时仍会隔离通道且不重发。运行时会丢弃剩余事件，已入队但尚未处理的授权请求也收不到
  `Cancelled` 回执。回应已排队时的溢出判定与授权回执留给后续修复。
- **记录重试期间到达的停止留下重试记录**：写出前的第二次停止检查保证这样的停止不会让 Agent 收到重发，但第一次检查之后已
  写入的 `promptRetried` 与已发出的重试标记保留，历史里会多一次没有发生的重试。把停止判定放到传输提交边界、提交成功后再
  发布重试标记，可以消除它，留给后续修复。
- **旧 Controller 的展示**：不认识 `agent_not_stopped` 的 Controller 把它当作 `internal` 展示，文案不准确但行为不变；cloud
  的 Thread 展示与文案需要随后补齐。
- **CodeAgent 的错误以正文返回**：`[Session Error] Request was aborted.` 作为 `agent_message_chunk` 发出，并以
  `end_turn` 结束，在协议上是一次正常完成。Ora 不按文本识别错误；应由 CodeAgent 改为返回 JSON-RPC 错误。
- **留给后续决策**：
  - 是否移除自动重发，改为到期即结束本轮并提示用户（与业界一致）；
  - Agent 回应 `Cancelled` 后仍在执行时，停止按钮如何升级（关闭会话或结束 Agent 进程），与取消未确认后迟到更新进入新发送
    的处理相关；
  - 10 分钟对慢速模型是否足够，需要按真实分布调整。
- **CodeAgent 侧长期契约**：工具开始执行时发送 `in_progress`（实测的 Bash 只有 `pending` 到 `failed`，没有 `in_progress`）；
  `session/cancel` 在内部执行真正停止后再以 `Cancelled` 回应（所测取消点已满足，参数完整后的取消点未测）；失败以 JSON-RPC
  错误返回；Bash 的默认 120 秒、上限 600 秒与杀进程树行为写入它的文档（实测已有，需要成文）。CodeAgent 发送 `in_progress` 后，
  D1 第 2 行对它只覆盖参数生成阶段，无需回退。

## 落地顺序

1. **ADR 评审（`proposed` → `approved`）**：确认 D1 的 kind 划分（含委托保持 D6）、10 分钟与 2 秒两个取值、D3 的归属判定与
   `agent_not_stopped` 的失败语义；D2 与风险里的两项取证已补；批准时在
   [`pending-tool-liveness.md`](../../../test-cases/node/agent-runtime/pending-tool-liveness.md) 补充核心用例，并在
   [失败原因用例](../../../test-cases/node/protocol/turn-failure-reason.md)登记新码，`20261124` 标题下的历史决策提示改为已生效。
2. **实现**：desktop 按 D1–D4 修改计时选择、收敛等待与重发、失败码、公共错误、聊天文案与运行时文档，测试用注入的短时长
   与暂停时钟覆盖核心用例列出的序列。
3. **落地（`implemented`）**：本文与核心用例证据已按最终实现同步；D3 第 2、7 条是实现评审中补全的停止与路由故障规则。

从实现合入起，`timeout` 策略下长时间的参数生成（10 分钟内）与任意时长的 `execute` 工具不再被静默取消；没有未决工具、
或只有委托时的静默检测、`wait`/`unbounded`、授权等待、手动停止与取消收敛保持不变。
