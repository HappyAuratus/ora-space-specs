---
status: proposed
---

# Timeout 策略按未决工具的 kind 计时：execute 暂停、其余改用 10 分钟静默窗口，重发前等待 Agent 收敛

`timeout` 静默策略不再把 `pending` 工具当作“只续期一次”的普通活动。`PromptLiveness` 按本次尝试中未结束的父工具
选择计时方式：有工具 `in_progress` 时暂停（现状）；否则有 `kind = execute` 的 `pending` 工具时同样暂停；否则有其他
`pending` 工具时使用 10 分钟的未决工具静默窗口，任何有意义的活动都把它重新计满；没有未决工具时仍使用 45/60/90/120
秒的基础窗口。看门狗到期后的取消与重发流程保留，只在 Agent 以 `Cancelled` 回应原请求之后、写出重发的
`session/prompt` 之前增加 2 秒收敛等待；等待期间若仍收到原尝试的回合帧，不重发，本轮按无进展失败结束。超时告警
增加窗口类型与未决工具 kind 统计，仍不记录工具标题或参数。

本文处于 `proposed`：问题、证据与规则供评审纠偏，尚无实现。涉及 desktop 的 `ora-agent-runtime`
（`prompt_liveness.rs`、`prompt_retry.rs`、`limits.rs`）及 `docs/agents/agent-runtime.md` 中英文版本。只改变
`timeout` 策略，普通聊天与未配置的工作流节点都使用它；工作流的有限 `wait` 与 `unbounded` 不变。不改变 ACP 传输、
`PromptSessionEvent` / `LoadSessionEvent`、JSONL schema v2 与前端契约，不迁移历史。本 ADR 不决定是否取消自动重发，
也不处理 Agent 不执行 `session/cancel` 时停止按钮的升级（见“本决策未解决的问题”）。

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
| [静默策略](../../desktop/core/workflow/20261008-prompt-inactivity-policy.md) D1：`timeout` 沿用首次 45 秒、重试 60/90/120 秒窗口及运行中工具暂停 | 修改：没有未决工具时窗口序列不变；有未决父工具时按本文 D1 选择暂停或未决工具窗口 |
| 同一 ADR D3：真实错误、取消、停止、宽限等终止路径 | 继承，不变 |
| 同一 ADR D4：诊断记录策略、尝试、窗口、静默时长与工具计数，不记录模型内容或工具参数 | 继承并扩展：增加窗口类型与未决工具 kind 统计（D4）；CodeAgent 会把完整命令写进工具标题，因此标题同样不记录 |
| [工作流等待上限](../../desktop/core/workflow/20261123-workflow-agent-wait-limit.md)：有限 `wait` 在工具运行与授权期间持续计时，`unbounded` 无期限，两者都不因静默重发 | 继承，不变：本文规则只作用于 `timeout` |
| [子代理投影](20261020-child-projection-history-and-diagnostics.md) D4：有效子来源的活动与子工具不重置、不暂停父计时 | 继承，不变：投影子工具不参与本文 D1 的未决工具判定，子代理的 `execute` 不会暂停父计时 |
| [CodeAgent 子代理通道](20261118-codeagent-subagent-update-channel.md) D6：父委托未结束时，指向它的子代理帧为父窗口续期但不暂停 | 修改：续期规则不变，续期的长度改为当前适用的窗口。父委托是 `pending` 的 `think` 工具时为 10 分钟。D6.3 接受的“子代理内单个工具超过当次窗口即取消父 prompt”的边界相应从 45 秒放宽到 10 分钟 |
| 自动重发流程（[desktop#568](https://github.com/ora-space/desktop/pull/568)）：到期后 `session/cancel`，在 5 秒宽限内等待原请求以 `Cancelled` 回应，随即在同一 provider 会话上重发，至多 3 次 | 修改时机，不改流程：`Cancelled` 之后增加 D3 的收敛等待与原尝试帧检查；窗口序列、次数、宽限与失败归因不变 |
| 授权等待暂停计时、授权应答重新计满窗口 | 继承，不变 |

## D1：按未决父工具选择计时方式

每次收到有意义的活动、工具状态或 kind 变化时，`PromptLiveness` 按下表从上到下取第一条成立的规则：

| 本次尝试中未结束的父工具 | 计时方式 |
| --- | --- |
| 存在 `in_progress` 的工具 | 暂停（现状） |
| 存在 `pending` 且 `kind = execute` 的工具 | 暂停 |
| 存在其他 `pending` 工具（含 `kind` 缺失按 `other` 处理） | 未决工具窗口：10 分钟，每次有意义的活动重新计满 |
| 没有未决工具 | 基础窗口：按尝试序号取 45/60/90/120 秒（现状） |

- **kind 取值**：取该工具在本次尝试中最后一次声明的 `kind`，`tool_call_update` 改写时以新值为准。
- **工具结束**：最后一个未决或运行中的工具 `completed` / `failed` 时，从该时刻重新计满基础窗口（现状规则）。
- **父工具**：沿用 `20261020` 的有效来源规则，带有效子来源的投影工具不计入；显式清除来源的工具回到父工具。
- **重试**：新尝试清除旧尝试的工具观察（现状）。未决工具窗口不随尝试序号放宽，每次尝试都是 10 分钟。
- **有意义的活动**沿用现有判定，本文不改变哪些帧算活动，只改变活动重新计满的是哪个窗口；会话级通知与
  `usage_update` 不续期（现状）。

为什么按 kind 区分：Ora 只能从 ACP 帧推断阶段，`pending` 本身无法区分“正在生成参数”与“已在执行”。

- `execute` 的参数是一条命令，生成只需数秒；它的 `pending` 静默基本都是执行，而执行时长没有上界，任何固定窗口都会
  误杀合法的长命令（e2e、构建）。暂停是唯一不误杀的选择。
- `edit` 的执行是毫秒级的写盘，`pending` 静默基本都是参数生成。参数生成受输出 token 上限约束，10 分钟足够覆盖，
  同时保留对模型流真正中断的兜底。
- `think`（委托）与 `other` 无法从 kind 判断阶段，取有界的 10 分钟。委托由 D6 的子帧续期覆盖长任务；`other` 的代价
  见“风险”。

`in_progress` 永远优先。按 kind 推断只是为不发 `in_progress` 的 Agent 准备的兜底；Agent 一旦按规范发送
`in_progress`，执行阶段由现有暂停规则覆盖，本表的第 2、3 行只影响参数生成阶段。

与 `20261118` 否决的“为 CodeAgent 放宽首个窗口”的区别：那个方案全局放宽，会掩盖父流在没有任何工具时的静默。本文
只在有未决工具这个可观察的状态下放宽，没有未决工具的静默仍按 45 秒起算。

## D2：execute 暂停后由谁兜底

`execute` 暂停后，Ora 不再从静默判定命令卡死。真正的死循环由以下两层处理：

1. **Agent 自己的工具超时**：业界 Agent 都对命令执行设上限并把超时作为工具结果交还模型。CodeAgent 的 Bash 工具是否有
   默认超时、到期是否杀掉进程树，目前**没有直接证据**：用户会话中模型思考提到“timeout under 600s”，只说明工具定义
   可能有上限 600 秒的参数。需要 CodeAgent 侧确认或实测。
2. **用户手动停止**：始终可用，也是执行阶段唯一由 Ora 保证的兜底。

接受的代价：Agent 自身没有工具超时、命令又真的卡死时，本轮会一直等待到用户停止。相比之下，现行规则会在 45 秒取消
一个合法的长命令并重发，前面的工作全部作废，而 CodeAgent 的重发本身又会失败（D3），代价更高。

## D3：重发前等待 Agent 收敛

到期后的流程保持 `session/cancel` → 等原请求回应 → 仅当回应为 `Cancelled` 且还有剩余尝试时重发。在收到
`Cancelled` 之后、写出重发的 `session/prompt` 之前，增加一段收敛等待：

1. 时长 2 秒，测试可注入。
2. 等待期间用户停止或回合取消到达时，以停止为准，不重发（沿用现有“写出前最后检查回合取消”的规则）。
3. 等待期间若收到本会话的回合帧（会话级通知以外的 `session/update` 或授权请求），说明 Agent 回应 `Cancelled` 后仍在
   执行原尝试。此时不重发，按现有无进展失败路径结束本轮（`no_progress`，应答记为 `cancelled`），并记一条告警。
   这些帧照常作为本轮内容记录与展示，不归入任何重试。
4. 等待结束且没有回合帧时，按现状重发。

为什么需要：现状已经等待 `Cancelled` 回应，但用户会话中 CodeAgent 在回应 `Cancelled` 后，重发在 65–90 ms 内就以
`Request was aborted.` 结束；同一会话中用户手动停止后 1 秒内发出的新消息正常完成。两条路径都复用同一 provider 会话，
差别只在 `Cancelled` 到下一次 `session/prompt` 的间隔。2 秒按手动验证的 1 秒取一倍余量。第 3 条防止 Agent 没有真正
停下时，重发让同一任务在 provider 内并行执行两份，带副作用的工具被执行两次。

## D4：诊断

超时告警（`prompt inactive; cancelling stalled attempt`）在现有字段之外记录：

- 当时的计时方式：`base`、`pending_tool` 或 `paused`（暂停时不会到期，用于后续状态日志）；
- 未决父工具按 kind 的计数，例如 `edit=1`。

不记录工具标题、`rawInput` 或命令。D3 第 3 条的告警记录收敛等待内收到的回合帧数量与类型。

## 不变量

1. `timeout` 策略下，存在 `in_progress` 父工具或 `kind = execute` 的 `pending` 父工具时不会因静默取消本次尝试。
2. 存在其他 `pending` 父工具时，只有连续 10 分钟没有有意义的活动才会到期；该窗口不随尝试序号变化。
3. 没有未决父工具时，窗口序列、重试次数与失败归因与本决策之前一致。
4. 投影子工具不参与未决工具判定；子代理活动只按 `20261118` D6 续期，从不暂停父计时。
5. 自动重发只在 Agent 回应 `Cancelled`、收敛等待结束且等待期间没有收到回合帧之后写出。
6. 有限 `wait` 与 `unbounded` 的行为不受本决策影响。
7. 诊断不记录模型内容、工具标题或工具参数。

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
| `other` 也暂停 | 覆盖长时间运行的 MCP 工具，但 `other` 也是缺省值，覆盖面过宽，会让所有未声明 kind 的工具失去兜底 |

## 风险与本决策未解决的问题

- **`other` 工具在不发 `in_progress` 的 Agent 下仍可能被误杀**：MCP 工具一律为 `other`，执行超过 10 分钟会被取消。
  需要更长等待的场景可选择 `unbounded`；根本解决依赖 Agent 发送 `in_progress`。
- **kind 由 Agent 声明**：把 shell 标为 `other` 的 Agent 会退回 10 分钟窗口，不会比现状更差。
- **残留的 `pending` 工具会让计时长期暂停**：Agent 漏发 `execute` 工具的终态时，本轮剩余时间都不会因静默到期。这与现有
  `in_progress` 漏发终态的风险相同，回合结束时由既有收束规则处理。
- **CodeAgent 的错误以正文返回**：`[Session Error] Request was aborted.` 作为 `agent_message_chunk` 发出，并以
  `end_turn` 结束，在协议上是一次正常完成。Ora 不按文本识别错误；应由 CodeAgent 改为返回 JSON-RPC 错误。
- **CodeAgent 是否在 `Cancelled` 之后继续执行原尝试**：用户会话中，取消 28 分钟后 CodeAgent 描述了一份它声称已写完的
  文件，而 Ora 历史中取消之后没有任何帧（空闲期回合帧按设计被丢弃）。尚待在用户机器上确认该文件是否存在；D3 第 3 条
  只能发现收敛等待内仍在发帧的情况。
- **留给后续决策**：
  - 是否移除自动重发，改为到期即结束本轮并提示用户（与业界一致）；
  - Agent 回应 `Cancelled` 后仍在执行时，停止按钮如何升级（关闭会话或结束 Agent 进程），与
    [取消未确认后迟到更新进入新发送](https://github.com/ora-space/circus/issues/1392)相关；
  - 10 分钟对慢速模型是否足够，需要按真实分布调整。
- **CodeAgent 侧长期契约**：工具开始执行时发送 `in_progress`；`session/cancel` 在内部执行真正停止后再以 `Cancelled`
  回应；失败以 JSON-RPC 错误返回；Bash 工具的默认超时与杀进程树行为需写明。CodeAgent 发送 `in_progress` 后，
  D1 第 2 行对它只覆盖参数生成阶段，无需回退。

## 落地顺序

1. **ADR 评审（`proposed` → `approved`）**：确认 D1 的 kind 划分、10 分钟与 2 秒两个取值，以及 D3 第 3 条的失败语义；
   批准时在 [`session-execution.md`](../../../test-cases/node/agent-runtime/session-execution.md) 补充核心用例。
2. **实现**：desktop 修改 `PromptLiveness` 的计时选择与 `limits.rs` 常量（未决工具窗口、收敛等待均可注入），在
   `prompt_retry.rs` 加收敛等待，更新中英文运行时文档。测试全部注入短时长或使用暂停时钟：OpenCode 写文件序列
   （`pending` 静默后 `in_progress`）不取消；CodeAgent bash 序列（`pending`、`execute`、长静默）不取消；`edit`
   静默超过未决工具窗口时取消；没有工具时静默超过基础窗口时取消；收敛等待后正常重发；等待期间收到回合帧则不重发并
   以无进展失败结束。
3. **落地（`implemented`）**：按最终实现同步本文与核心用例证据。

从实现合入起，`timeout` 策略下长时间的参数生成（10 分钟内）与任意时长的 `execute` 工具不再被静默取消；没有未决工具时
的静默检测、`wait`/`unbounded`、授权等待、手动停止与取消收敛保持不变。
