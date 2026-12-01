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

- 风险：Ora 自建的原生会话被当成第三方会话，或归属靠目录启发式误判。
- 前置状态：Ora 会话当前绑定指向原生会话 X；另一 Ora 会话历史段含轮换前的旧 id Y（当前绑定已不是 Y）；用户终端会话 Z 恰好运行在 Ora worktree 目录内；Ora 会话 W 运行在普通目录。
- 触发：列表查询。
- 必须成立：X 与 Y 均标注 `origin: "ora"` 并显示 Ora 徽章，保留在列表中不隐藏；Z 标注 `origin: "external"`（目录形状不构成归属）；W 的原生会话标注 `origin: "ora"`；归属匹配按 `agent_ref` 到 harness 的登记映射（忽略市场来源前缀），跨 harness 同 id 不误判。
- 禁止结果：用工作目录启发式判定归属；轮换后的旧 id 漏标；隐藏 Ora 自建会话；识别过程写入绑定历史或启动插件。
- 决策依据：根决策 D5。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 当前绑定、历史段旧 id、worktree 内终端会话、普通目录 Ora 会话四种情形分别断言 origin 取值；断言识别前后会话仓库与历史文件不变。 | Missing | 待落地运行回填 |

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

- 风险：上千会话或百兆级存储导致无界读取、冷启动卡死或内存耗尽。
- 前置状态：单 harness 超过 2000 条会话；单个 JSONL 转录文件超过 64 MiB；OpenCode 主库 + WAL 合计超过 256 MiB；客户端请求单页超过 500 条。
- 触发：列表查询、转录读取、快照复制路径与超页请求。
- 必须成立：列表按最近活动倒序保留最新 2000 条，描述符 `truncated: true` 且 `sessionCount` 为实际返回条数，界面提示截断；超限 JSONL 只读末尾 64 MiB 窗口（从窗口内第一个完整行起读），响应 `truncated: true` 且界面提示仅显示最近部分；超限 SQLite 不复制不打开，该 harness 状态 `read_failed`，其余 harness 正常；超页请求被拒绝（invalid request）。
- 禁止结果：无界读取或整文件大块分配；静默丢弃不标截断；超限快照仍复制；实现私自放宽上限。
- 决策依据：根决策 D6，不变量 8。

| 验证义务 | 状态 | 代表性证据 |
| --- | --- | --- |
| 四个上限各以超限夹具断言截断/降级取值与其余存储可用性；断言截断标记进入契约与界面提示；断言窗口起点为完整行边界。 | Missing | 待落地运行回填 |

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