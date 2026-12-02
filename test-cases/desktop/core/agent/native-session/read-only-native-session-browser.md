# 只读本地原生会话浏览器核心用例

本文件依据[只读本地原生会话浏览器根决策](../../../../../decisions/desktop/core/agent/native-session/0-read-only-native-session-browser.md)（`approved`）维护验证义务。
实现由 [desktop#895](https://github.com/ora-space/desktop/pull/895) 承接，尚未合并；按协议，运行 1 的 specs PR 不引用未合并代码作为证据，
下表各义务当前均为 `Missing`，直接证据在 ADR 转 `implemented` 的落地运行中按最终实现回填。
`Missing` 表示尚无登记的直接证据，不表示实现不存在。

## Native store scans never write or launch external processes

- 风险：浏览外部历史时写入、加锁或触发外部 Agent 副作用，破坏外部工具的数据所有权。
- 前置状态：本机存在 Claude Code JSONL、OpenCode SQLite（含非空 WAL）、Pi Agent 树状 JSONL 存储；配置目录内放置凭据哨兵文件。
- 触发：执行列表查询与转录读取（含刷新重复查询）。
- 必须成立：查询前后外部存储目录内全部文件逐字节不变，不新增 `-shm`/`-wal` 侧车文件；不启动任何外部 Agent CLI 进程或 ACP 连接；不创建、修改或绑定任何 Ora Session；凭据哨兵文件不被读取。
- 禁止结果：修改/删除/重命名外部文件；主动触发 SQLite checkpoint；在原目录留下快照或锁文件；为发现历史拉起外部进程。
- 决策依据：根决策 D1、D3，不变量 1、2、6。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 三种存储各断言查询前后目录内容深比较不变；观测无外部进程启动与无 Ora 会话写入；凭据哨兵读取被拒绝或不被触碰。 | Missing | 待落地运行回填 |

## Harness failures stay isolated behind dynamic descriptors

- 风险：单个 Agent 存储缺失、损坏或布局演进拖垮整个浏览器，或前端靠硬编码枚举扩展。
- 前置状态：一个 harness 存储缺失（not_installed）、一个布局未知（unsupported_layout）、一个读取失败（read_failed）、一个正常（available）。
- 触发：列表查询。
- 必须成立：`harnesses[]` 逐项返回对应状态与本次返回条数；正常 harness 的列表与转录不受其余失败影响；前端筛选与徽章由 `harnesses[]` 数据驱动，新增 harness 不改前端契约。
- 禁止结果：单项失败清空整个列表或使应用崩溃；把未知布局静默当空列表；前端封闭枚举过滤掉未知 harness。
- 决策依据：根决策 D2，不变量 3。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 四种状态各断言描述符取值与其余 harness 可用性；断言未知布局返回 unsupported_layout 而非空列表；前端以动态描述符渲染未知 harness。 | Missing | 待落地运行回填 |

## Ora-owned native sessions are identified from binding history

- 风险：Ora 自建的原生会话被当成第三方会话，或归属靠目录启发式误判；同名不同源插件的绑定被误归给首批 harness。
- 前置状态：Ora 会话当前绑定指向原生会话 X；另一 Ora 会话历史段含轮换前的旧 id Y（当前绑定已不是 Y）；用户终端会话 Z 恰好运行在 Ora worktree 目录内；Ora 会话 W 运行在普通目录；另有一条来自其他 Marketplace 来源的同名插件绑定（identifier 相同、namespace 不同，未登记），其 `agent_session_id` 恰等于某条外部原生会话 V 的 id。
- 触发：列表查询。
- 必须成立：X 与 Y 均标注 `origin: "ora"` 并显示 Ora 徽章，保留在列表中不隐藏；Z 标注 `origin: "external"`（目录形状不构成归属）；W 的原生会话标注 `origin: "ora"`；归属匹配按完整 `agent_ref`（含 namespace 段；官方 Marketplace 插件为保留的 `official`，其余来源由 URL 派生）到 harness 的登记映射，跨 harness 同 id 不误判；同名不同源的未登记绑定不构成归属，其 id 碰撞不把 V 误标为 `origin: "ora"`（未登记 `agent_ref` 触发的是下方失败关闭用例，而不是归属匹配）。
- 禁止结果：用工作目录启发式判定归属；剥离来源段按裸 identifier 匹配；轮换后的旧 id 漏标；隐藏 Ora 自建会话；识别过程写入绑定历史或启动插件。
- 决策依据：根决策 D5。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 当前绑定、历史段旧 id、worktree 内终端会话、普通目录 Ora 会话四种情形分别断言 origin 取值；同名不同源绑定做反例，断言不被误归；断言识别前后会话仓库与历史文件不变。 | Missing | 待落地运行回填 |

## Binding ids equal native store ids for every registered harness

- 风险：D5 的匹配前提（ACP 插件记下的 id 即 CLI 存储会话 id）不成立时，所有 Ora 自建会话被标成 external 并放行恢复命令，造成双写。
- 前置状态：真实安装官方来源的 Claude Code 与 OpenCode 插件及对应 CLI（非夹具环境）。
- 触发：用真实插件经 Ora 创建会话并至少完成一轮对话，随后只读检查原生存储与浏览器列表。
- 必须成立：每个登记映射的 harness，原生存储里存在 id 等于绑定 `agent_session_id` 的会话（Claude Code 为 JSONL 转录文件名，OpenCode 为会话表主键）；浏览器把该会话标注 `origin: "ora"`。适配器升级后重跑本核验。
- 禁止结果：只用夹具构造的绑定证明该前提；前提不成立时仍登记映射并放行恢复命令（此时须登记经核验的 id 映射，或该 harness 一律拒绝恢复命令）。
- 决策依据：根决策 D5「匹配前提」与「前提不成立时失败关闭」。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 每个登记映射的 harness 各一份真机证据：真实插件经 Ora 创建会话后，原生存储中 id 等于绑定 `agent_session_id` 的会话存在且列表标注 ora；前提不成立的 harness 断言恢复命令一律拒绝。 | Missing | 待落地运行回填 |

## Incomplete or unknown attribution projections fail closed

- 风险：绑定历史读到 8 MiB 上限返回 `Incomplete` 时，「读取成功但没匹配」把 Ora 自建会话标成 external 并放行恢复命令；未登记 `agent_ref` 的绑定可能对应未登记插件写进首批存储的原生会话，同样不得放行；但失败关闭不得扩大到与未登记绑定无 id 碰撞的会话。
- 前置状态：情形一：某 Ora 会话的旧绑定只存在于绑定历史 8 MiB 截断位置之后，当前绑定已变更，原生会话 id 等于该旧绑定；情形二：绑定历史含一条未登记 `agent_ref` 的绑定，原生会话 U 的 id 等于其 `agent_session_id`，另一原生会话 T 的 id 不等于任何未登记绑定的 id；两种情形下其余归属事实均可读。
- 触发：列表查询，并对情形一中的会话、情形二中的 U 与 T 分别请求生成恢复命令（含绕过前端直接调用后端）。
- 必须成立：情形一（`Incomplete`）：未匹配会话不得标 `origin: "external"`（标 `origin: "unknown"`，前端不渲染复制入口），恢复命令生成一律拒绝，直到归属可核验；情形二（未登记 `agent_ref`）：仅 U 标 `origin: "unknown"` 并被拒绝恢复命令，同一环境的 T 仍标 `origin: "external"` 并正常生成恢复命令；该 `agent_ref` 核验登记后按登记结果处理。
- 禁止结果：把「成功读取但没匹配」当作已证明不属于 Ora；截断时放行生成；把未知归属会话标成 external；一条未登记绑定使整个环境所有会话的恢复命令被拒绝。
- 决策依据：根决策 D5「失败关闭（投影失败或不完整）」与「失败关闭（未登记 `agent_ref`，按 id 收窄）」，不变量 7。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 旧绑定只存在于截断位置之后的夹具断言 origin 为 unknown 且后端整体拒绝恢复命令；未登记 `agent_ref` 夹具断言碰撞 id 的会话 U 为 unknown 且被拒绝、同环境不碰撞的会话 T 正常放行；两种情形各断言归属可核验的对照不受影响。 | Missing | 待落地运行回填 |

## Resume commands are never issued for Ora-owned or unverifiable sessions

- 风险：为 Ora 自建会话生成恢复命令后，用户在 CLI 里与 Ora 双写同一会话。
- 前置状态：原生会话 X 可由绑定历史证明属于 Ora；另一请求的归属投影（会话仓库）读取失败；外部会话 Z 归属可核验。
- 触发：分别对 X、投影失败时的任意会话、Z 请求生成恢复命令（含绕过前端直接调用后端，伪造 external 标记）。
- 必须成立：X 的请求被后端拒绝（invalid request），前端对 `origin: "ora"` 不渲染复制入口并提示回 Ora 会话继续；投影失败时恢复命令生成一律拒绝（失败关闭）；Z 正常生成。
- 禁止结果：信任前端传入的归属标记；投影失败时放行生成；为 Ora 自建会话渲染可点击的复制命令。
- 决策依据：根决策 D5，不变量 7。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 后端直接调用断言 Ora 自建与投影失败两种拒绝及外部会话放行；前端断言 ora 行无复制入口且有指引文案。 | Missing | 待落地运行回填 |

## Oversized stores degrade at declared hard limits

- 风险：上千会话或百兆级存储导致无界读取、冷启动卡死或内存耗尽；列表扫描随历史总量无界增长。
- 前置状态：单 harness 超过 2000 条会话；单个 JSONL 转录文件超过 64 MiB；单个 JSONL 会话文件的列表元数据扫描超过 8 MiB 头尾窗口（中段含大量消息）；单 harness 列表扫描总量超过 256 MiB；OpenCode 主库 + WAL 合计超过 256 MiB；客户端请求单页超过 500 条。
- 触发：列表查询、转录读取、快照复制路径与超页请求。
- 必须成立：列表按最近活动倒序保留最新 2000 条，描述符 `truncated: true` 且 `sessionCount` 为实际返回条数，界面提示截断；列表元数据只从头、尾各 4 MiB 窗口读取（均从完整行边界起），跨窗口的计数与用量标为下界（如 `statsTruncated: true`）且界面显示「至少」；总扫描预算耗尽即停止扫描剩余文件，描述符 `truncated: true`；超限 JSONL 转录只读末尾 64 MiB 窗口（从窗口内第一个完整行起读），响应 `truncated: true` 且界面提示仅显示最近部分；超限 SQLite 不复制不打开，该 harness 状态 `read_failed`，其余 harness 正常；超页请求被拒绝（invalid request）。
- 禁止结果：无界读取或整文件大块分配；为列表元数据整文件流式读完；静默丢弃不标截断；把下界计数报成精确总数；超限快照仍复制；实现私自放宽上限。
- 决策依据：根决策 D6，不变量 8。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 六个上限各以超限夹具断言截断/降级取值与其余存储可用性；断言截断与下界标记进入契约与界面提示；断言转录窗口与列表头尾窗口起点均为完整行边界；总预算夹具断言停止扫描且描述符标截断。 | Missing | 待落地运行回填 |

## Transcript rendering never requests external images

- 风险：Desktop 主 WebView 未配置 CSP，转录里的外部 Markdown 图片在打开会话时就向第三方发请求，泄露浏览行为与 IP。
- 前置状态：转录含外部 URL 的 Markdown 图片、指向任意本地路径的图片，以及会话记录内嵌的图片数据。
- 触发：打开会话阅读（不点击任何预览）。
- 必须成立：打开会话不产生任何第三方网络请求；外部 URL 与任意本地路径图片仅显示占位；内嵌图片数据或经宿主校验交付的会话附件可渲染与预览。
- 禁止结果：自动请求外部 URL；按转录指定的任意本地路径加载图片；依赖不存在的 CSP 拦截。
- 决策依据：根决策 D4。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 含外部 URL / 本地路径 / 内嵌数据三类图片的转录夹具，断言打开时无外部请求、占位渲染与内嵌预览可用。 | Missing | 待落地运行回填 |

## Resume commands are shell-safe and validated

- 风险：恢复命令拼接被非法 id 或路径注入，跨 Shell 转义错误导致执行意外命令。
- 前置状态：合法外部会话；含空格与单引号的工作目录；含 Shell 元字符/控制字符的 `nativeSessionId`；未知 harness。
- 触发：分别以 POSIX 与 PowerShell 请求生成恢复命令。
- 必须成立：合法请求生成含目录切换的单行命令，路径按目标 Shell 完整转义（POSIX 单引号闭合转义、PowerShell 单引号翻倍）；非法 id 与未知 harness 被拒绝（invalid request）；宿主不拉起终端或注入按键。
- 禁止结果：未转义拼接；接受含元字符的 id；生成命令后直接执行。
- 决策依据：根决策 D4，不变量 5。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 两种 Shell 各断言转义结果精确字符串；非法 id、空输入、未知 harness 各断言拒绝分类；观测无进程启动。 | Missing | 待落地运行回填 |

## WAL databases are read from private snapshots without touching the original

- 风险：读取正被外部进程写入的 WAL 数据库时加锁、触发 checkpoint 或读到不一致快照。
- 前置状态：OpenCode SQLite 处于 WAL 模式且 WAL 非空（外部写入中）；另一副本无 WAL。
- 触发：列表与转录查询。
- 必须成立：非空 WAL 时主库与 WAL 复制到宿主私有临时目录后只读查询，读完清理快照；原目录文件逐字节不变、无新增侧车文件；无 WAL 时以 `immutable=1` 直接只读打开；快照内能读到 WAL 中的最新会话。
- 禁止结果：在原目录打开可写句柄；触发 checkpoint；快照残留在原目录；读不到 WAL 中已提交数据却声称完整。
- 决策依据：根决策 D3，不变量 1。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 非空 WAL 夹具断言快照路径在私有临时目录、查询后清理、原目录深比较不变；断言 WAL 内新会话出现在结果中；无 WAL 路径断言 immutable 打开。 | Missing | 待落地运行回填 |