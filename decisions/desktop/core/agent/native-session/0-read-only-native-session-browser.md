---
status: implemented
---

# Desktop 以独立只读边界浏览本机多 Agent 原生会话

> 历史决策：D5 中「沿用会话域已有的每份历史 8 MiB 读取上限」已由[长历史流式绑定投影](../session/20261211-streaming-binding-history-projection.md)（`implemented`）修改：归属投影改用流式逐行投影（1 MiB 单行缓冲、8 MiB 匹配绑定记录总量、1 GiB 异常文件保护上限，超长行以常量内存语法校验后才跳过）及进程内 `(path, len, mtime)` 只读缓存，单个超过 8 MiB 对话正文的历史不再触发全局失败关闭。D1–D4、D6 与其余失败关闭规则不变。

> 历史决策：D3 中「每次读取各取私有快照，连接释放即清理」与 D6 中「单个 JSONL 文件的转录读取字节数 64 MiB，取文件末尾窗口」的限制（含 Claude Code 与 CodeAgentCLI 主文件和子代理文件各自独立套用 64 MiB 尾窗的规则）已由[有界转录预算、缓存与快照复用](20261216-transcript-budget-cache-and-snapshot-reuse.md)（`implemented`）修改：保留单文件 64 MiB 尾窗，并为 Claude Code 与 CodeAgentCLI 的多文件会话新增 128 MiB 会话总预算（主文件优先，子代理按源文件 mtime 从新到旧保留、只丢弃更旧文件）；新增 JSONL 转录缓存（Claude Code、CodeAgentCLI、Pi Agent；128 MiB 源字节上限、LRU、30 秒空闲 + 120 秒绝对上限主动过期）；OpenCode 非空 WAL 快照改为按含 DB/WAL 修改时间的完整指纹在同一进程内短期复用（256 MiB / 4 份上限、15 秒空闲 + 60 秒绝对上限主动过期，快照位于当前用户应用缓存目录下的 Ora 专属子树且目录与文件仅当前用户可读），在指纹失效、淘汰、过期、正常退出时删除并在下次启动清扫非正常退出残留。其余 D1–D6 承诺不变。

Desktop 在不修改外部文件、不启动外部 Agent 进程、不收编为 Ora 会话的前提下，直接只读扫描本机已安装的
AI 编程 Agent 原生存储目录，提供统一的会话列表、格式化对话阅读与「复制原 Agent CLI 继续会话命令」能力。
支持已在真机完成只读扫描验证的 `claude_code`、`opencode`、`pi`、`codeagentcli` 四个 harness；
CodeAgentCLI 于 2026-12-14 在 CodeAgentCLI `1.2615.02.05`（Windows）真机核验后按 D2 的开放契约追加
（circus#1726，desktop#941），不改变本决策的边界。

本根决策处于 `implemented`：实现由 [desktop#895](https://github.com/ora-space/desktop/pull/895) 交付（合并提交 `f2e660d3`），
界面与契约细分由 [desktop#929](https://github.com/ora-space/desktop/pull/929) 交付（合并提交 `573afaef`），
读取层加固由 [desktop#928](https://github.com/ora-space/desktop/pull/928) 交付（合并提交 `2dcfd0a0`，circus#1736），
第 1 轮审查遗留契约与文案项由 [desktop#1040](https://github.com/ora-space/desktop/pull/1040) 交付（合并提交 `4600b62d`，circus#1932），
第 2 轮读取遗留由 [desktop#1039](https://github.com/ora-space/desktop/pull/1039) 交付（合并提交 `d3089569`，circus#1939），
CodeAgentCLI 纳入由 [desktop#941](https://github.com/ora-space/desktop/pull/941) 交付（合并提交 `5ebe9f7d1ec9c836f0218181f759ee0c0a7a434e`，circus#1726 / #1960），
5 项 Partial 证据补齐为 `Covered`、1 项只读扫描 `Partial` 补充证据，以及 CodeAgentCLI 并发追加截断标记修复由 [desktop#1112](https://github.com/ora-space/desktop/pull/1112) 交付（合并提交 `6f8d637a71f5b57a15eda8dca678c8a9b79aab7c`），
核心测试用例按最终实现登记证据。本决策与
[Ora 会话身份与诊断根决策](../session/0-session-identity-bindings-and-diagnostics.md) 正交：
前者管理 Ora 自身创建和维护的 `Ora Session` 与 ACP 绑定历史，本决策仅覆盖本机第三方 Agent 私有存储的
只读浏览，不改变 Ora 会话身份、历史存储、ACP 生命周期或 Workspace 归属；D5 单向消费绑定历史作为
归属事实，不反向写入。

## 问题与约束

用户常在终端或其他编辑器中直接使用多种本地 Agent CLI，产生的历史对话散落在各自私有的本地目录与格式中
（追加写 JSONL、树状 JSONL、WAL 模式 SQLite 等）。当用户回到 Ora Desktop 工作时，往往需要跨工具翻查
历史上下文、查看当时的命令输出与文件改动 Diff，或快速回到对应目录用原 Agent 继续会话。

此类数据完全由外部 Agent 拥有，具有以下硬约束：

1. **外部进程可能并发写入**：用户可能同时在终端运行外部 Agent，Desktop 读取 JSONL 时可能遇到末尾半行，
   读取 SQLite 时数据库可能处于 WAL 模式并正被外部进程持有写锁。
2. **格式与目录演进不可控**：外部 Agent 升级可能引入新表结构或未知块类型；Desktop 必须隔离单项格式不兼容
   或读取失败，不能影响其他 Agent 的展示或导致应用崩溃。
3. **Agent 种类持续增长**：除已纳入的 Claude Code、OpenCode、Pi Agent、CodeAgentCLI 外，后续还可能扩展
   Codex 等更多本地 Agent；协议与 UI 不能靠硬编码固定枚举或顶栏平铺标签扩展。
4. **敏感信息边界**：外部 Agent 配置目录下可能并存凭据文件（如 `.credentials.json`）或无关系统状态；
   只读扫描范围必须限定在会话数据文件本身，不采集凭据文件。
5. **Ora 自建会话混入同一存储**：Desktop 本机启动 Claude Code、OpenCode 时不隔离它们的配置与数据目录，
   Ora Session 底下的原生会话同样写进 `~/.claude` 等目录；官方 CodeAgent 插件在非托管安装下也会把 Ora
   自建会话写进 `~/.cac/projects`。若把这些会话当成第三方会话提供恢复命令，用户会在 CLI 里与 Ora 双写
   同一会话，正是收编方案被否决的那个风险（见 D5）。
6. **本机历史规模不可控**：单个存储可能积累上千会话或百兆级 JSONL / SQLite；浏览能力必须有明确的
   资源硬上限与超限降级，而不是无界读取（见 D6）。

术语沿用[共享词汇表](../../../../../domain/glossary.md#agent-conversation) 中对 `Ora Session` 与
`Agent Session` 的界定；本模块处理的外部历史统一称为 `Native Session`（原生会话）。

## 继承与职责

| 依据 | 继承或新增边界 |
|---|---|
| [Ora 会话身份与诊断根决策](../session/0-session-identity-bindings-and-diagnostics.md) | 保持 `Ora Session` 的稳定身份、历史路径与公开 `Session` 载荷不变；原生会话使用独立命名空间与视图，不混入 Ora 会话列表，也不自动导入/收编为 Ora 会话。D5 只读消费其绑定历史（当前绑定与历史段）作为归属事实 |
| 本 ADR 新增的 Desktop 宿主边界 | 原生会话查询与恢复命令生成通过 Desktop 的 typed contracts 由本机宿主提供，不经 Controller 或 Cloud；前端不直接访问本地文件系统，也不在渲染进程拼接原生路径 |
| [来源派生 Namespace](../../../plugin/registry/20260831-source-derived-namespace.md) | 插件身份为完整 `<namespace>/<identifier>`，namespace 段按 Marketplace 来源确定（默认 Marketplace 短路使用保留的 `official`，其余来源由 URL 派生），不同来源的同名插件是不同插件；D5 的 harness 映射按完整 `agent_ref` 登记，不剥离来源段 |

## D1：严格只读、零进程副作用与零收编边界

原生会话读取严格保持只读：

- 宿主不得创建、修改、重命名或删除外部 Agent 存储目录内的任何文件，不得主动触发 SQLite checkpoint，
  也不得在原目录生成 `-shm` / `-wal` 侧车文件。
- 宿主不得为发现或读取历史而启动任何外部 Agent CLI 进程或 ACP 连接。
- 原生会话与 `Ora Session` 身份彻底隔离：用户不能在 Ora 内直接向原生会话发送消息，也不自动迁移其历史到
  Ora 数据库。
- 每次查询按需发现本机存储，不把已安装 Agent 列表永久缓存到启动期，确保用户在 Desktop 运行期间新安装或
  首次使用某个 Agent 后刷新即可见。

## D2：原生会话身份与开放式多 Agent 描述符契约

每条原生会话以 `(harness, nativeSessionId)` 唯一标识：

- `harness` 为开放稳定字符串标识（当前 `"claude_code"`、`"opencode"`、`"pi"`、`"codeagentcli"`），
  不作为封闭前端枚举硬编码。
- 列表查询同步返回动态 `harnesses[]` 描述符数组，每项包含 `id`、展示名称 `displayName`、本次返回的
  `sessionCount`、可用状态 `status`（`available`、`not_installed`、`unsupported_layout`、`read_failed`）、
  列表截断原因 `truncationReason`（封闭枚举 `none`、`session_cap`、`scan_budget`，`none` 表示未截断；不再另带派生的布尔截断标记；见 D6）。
- 任一存储的布局不受支持或读取失败只反映在其自身描述符状态中，不阻断其他已发现存储的列表与阅读。
- 前端筛选器与来源徽章基于 `harnesses[]` 数据驱动渲染，使后续新增 Agent 只需在后端存储层注册适配器即可
  自动进入列表与筛选菜单。
- **支持范围以真机验证为准**：只纳入已在真实机器上完成只读扫描验证的 harness。当前为 `claude_code`、
  `opencode`、`pi`、`codeagentcli`；`codeagentcli` 于 2026-12-14 在 CodeAgentCLI `1.2615.02.05`（Windows）
  真机核验后按本契约追加（circus#1726，desktop#941），前端与协议无需改动。基于规格文档与合成 fixture
  的验证不构成真机验证，后续新增 harness 不得据此提前纳入。

## D3：不打扰外部 Agent 的只读解析策略

每个适配器按对应 Agent CLI 自身优先级解析数据目录（环境变量优先于默认主目录路径），并隔离外部并发写入：

- **追加写 JSONL（Claude Code 等）**：逐行读取；末尾未换行或解析失败的半行视为写入中状态并跳过。
  流式拆分为多行的同一 `message.id` 按消息归并内容块并对 token usage 去重；区分真实用户输入与工具结果回填；
  混合时区时间戳统一归一化为 UTC 的 RFC 3339，换算越界或 RFC 3339 格式化失败时退回原串（不 panic、不退化为未知时间）；
  排序为全序：缺失与不可解析的时间戳在升序比较里固定排在所有可解析时刻之前，类内按原始字符串定序，
  因此「最新在前」的列表里它们排最后，条数上限触发时最先被丢弃；转录条目同样按归一化时刻排序，缺失与不可解析时间戳固定在其前导类内、不破坏顺序；附属子代理转录按来源合并展示，并跳过压缩/记忆类内部旁路产物。
- **追加写 JSONL（CodeAgentCLI）**：数据目录按 `CODEAGENT3_CONFIG_DIR` 优先、否则 `~/.cac` 解析，其下
  `projects/<转义 cwd>/<session-uuid>.jsonl`；`CODEAGENT3_CONFIG_DIR` 下的存储根究竟是 `projects` 还是
  `.cac/projects` 尚未实测（环境变量存在已由 `codeagent --help` 证实，重定向语义按「未验证」边界保留，
  由 circus#1967 顺带实测），沿用 CLI 文档优先级。目录名是工作目录的有损转义（`[^a-zA-Z0-9]` → `-`），
  不解码，权威 `cwd` 取自记录本身；`file-history-snapshot` 记录含文件备份、可能很大，不得深读。
  同一 `message.id` 的流式块合并为一条转录条目；用量取每个 `message.id` 最后一个带 `usage` 对象的块。
  真机首块用量全 0，后续有效计数即使下降也覆盖前值，缺失或非对象的 `usage` 不擦除计数；无 `id` 的行逐行累计；`_cac_modelId`（完整别名）优先于
  `message.model`（短名），空值不作数。真实用户输入带 `isUserPrompt: true`；工具回填的 `user` 行以顶层
  `toolUseResult` 或 content 全为 `tool_result` 块判别（覆盖子代理转录没有顶层键的形态），不计入消息数、
  转录角色为工具；两者皆无的 user 文本作为无标记输入（首条输入的回退候选，不计入消息数）。首条输入回退
  顺序为「真 prompt > 无标记 user 文本 > `last-prompt`（最后一条胜出）」；标题取 `ai-title.aiTitle`；
  混合偏移（如 `+08:00` 与 `Z`）时间戳归一化为 UTC 后排序。
  子代理转录位于同级 `<session-uuid>/subagents/agent-<agentId>.jsonl`（真机为 `agent-<agentId>.jsonl`，
  不是原型的 `agent-<type>-<hash>.jsonl`），与主文件同构（`isSidechain: true`、`agentId`、`sessionId`
  沿用父会话），不含 init、标题与 `last-prompt`，派发 prompt 无 `isUserPrompt`、工具回填无顶层
  `toolUseResult`。子代理条目按时间戳稳定穿插，以文件 stem 作稳定分组 id（`subagent_of`）；展示标签优先
  使用有界读取的 `.meta.json` 旁车中的非空 `description`，无法取得时回退到文件 stem（desktop#1015）。
  `file-history-snapshot`、
  `system/stop_hook_summary`、`ai-title`、`last-prompt`、`cost-state` 等不成轮次记录显式跳过、不渲染；
  `cost-state` 与 `image` 记录真机无样例，只保留防御性解析、不表述为已验证；`agent-acompact-*` /
  `agent-asession_memory-*` 排除前缀与嵌套子代理（`.meta.json` 的 `nestedAgentDepth > 0`）按防御性/未验证
  边界保留，不表述为已验证。
  超大工具输出在原生存储中外溢到 `<session-uuid>/tool-results/<随机名>.txt`，主 JSONL 的
  `tool_result.content` 仅保留「指针 + 前 2KB 预览」，首期原样渲染预览文本、不解析外溢文件。
- **树状 JSONL（Pi Agent v3）**：解析 `id` / `parentId` 树结构，列表扫描跳过大块工具输出以控制扫描耗时；
  会话身份以会话头记录的 `id` 为权威：文件名 id 与头部不一致时按头部查找，头部查找在列表扫描预算内继续
  （首个可解析对象不是会话头时不放弃）；会话头没有可用 `id` 时继续查找后续头记录中的 `id`；
  列表摘要与头部 id 查找共用最小会话头解析，转录入口复用头部 id 查找；头记录的 `timestamp` 等字段类型异常时
  仍可提取有效字段，摘要分别采用首个非空头部 `id` 和首个非空头部 `cwd`。窗口化列表扫描给出的分支数是整份文件真实分支数的下界：只把尾窗
  （延伸到文件末尾）里未见子节点的条目计为候选叶子，头窗节点可能在中段有子节点、不计入，子节点落在未读
  中段的边缘节点不误计为叶子；摘要记录反序列化失败时回退到最小树字段（`id` / `parentId` / `timestamp`），
  保留仍可提取的父子链接，避免因 `usage.input` 等非树字段异常多计分支。整文件扫描到达文件末尾时报告精确分支数；
  若先耗尽扫描预算，则分支数以下界 1 报告并标记 `statsTruncated: true`。阅读时默认从最新活跃对话叶子回溯主分支，并向界面报告总分支数。转录文件超过 D6 的 64 MiB 窗口时，树只从
  窗口内重建：`parentId` 指向窗口外节点的节点视为其所在分支的根，活动分支从窗口内最新叶子回溯到该根为止，
  不读取窗口外的祖先，响应标 `truncated: true`。
- **WAL SQLite（OpenCode 1.x / 2.x）**：自动探测表结构（兼容 1.x `session`/`message`/`part` 与
  2.x `session_v2`/`session_message`），未知库结构返回 `unsupported_layout` 而非空列表；无 WAL 时以 `immutable=1`
  无锁打开，路径按 SQLite URI 规则百分号编码（只处理 `%`、`?`、`#` 三个保留字符；Windows UNC 编码为
  `file:////server/share/…`，不产生 URI authority）。检测到非空 WAL 时将主库与 WAL 文件复制到宿主私有临时目录快照后只读查询，
  每次读取各取私有快照，连接释放即清理，不在原目录留痕；主库或 WAL 是符号链接、WAL 位置是目录等非普通文件时，
  整个 OpenCode 存储报 `unsupported_layout`，不跳过单个文件、也不静默按无 WAL 打开；快照复制受 D6 的大小上限约束。复制分主库、WAL 两个文件先后进行，期间外部进程可能 checkpoint
  或继续写入：复制前后各取一次源文件指纹（主库尺寸与修改时间、SQLite header 的 change counter 与 version-valid-for、
  WAL 尺寸与修改时间、实际读到的 WAL header 字节数、WAL header 的 magic / checkpoint 序号 / salt-1 / salt-2；
  尺寸与修改时间取自已打开句柄的元数据），读取头部失败按对应文件的 I/O 错误上报、
  不吞错；两次指纹不一致即判定快照不一致（`SnapshotInconsistent`），该次读取按 `read_failed` 失败关闭，不返回可能混合两代数据
  的快照。checkpoint + WAL 重启即使尺寸与 change counter 都不变，也会轮换 WAL 的 checkpoint 序号与 salt，被指纹捕获。
- **路径与凭据安全**：工作目录还原以会话记录内部 `cwd` 字段为准，不反解有损编码目录名；不读取外部配置目录
  中的凭据文件。存储根内的目录遍历以 `symlink_metadata` 判定目录项本身，跳过符号链接与 Windows 目录联接点
  （含 `*.jsonl` 会话文件、子代理目录与文件、Pi 顶层会话文件），不跟随链接读到存储根之外；存储根本身是链接时
  仍会跟随。SQLite 主库与 WAL 在打开前以 `symlink_metadata` 判定，是链接即整库报 `unsupported_layout`（见上条）；
  快照指纹的尺寸与修改时间取自已打开句柄的元数据，不是 `symlink_metadata`。

## D4：只读阅读体验与复制 CLI 恢复命令

- **两栏阅读布局**：进入本地会话视图后，复用左侧可拖拽宽度边栏呈现虚拟滚动的时间分组列表（支持全文/标题/目录
  搜索、多选 Agent 筛选、项目筛选及默认隐藏 0 消息空会话），右侧全宽用于对话阅读并保留宿主窗口控制区。
- **格式化转录**：用户与助手正文复用 Ora Markdown 渲染管线；外部 Agent 注入在用户消息前的 XML 上下文块
  （如 `<available_skills>`、`<system-reminder>`）默认折叠为可展开提示条；连续思考与已配对工具调用归并为
  默认折叠的中性色活动时间线（历史工具非零退出仅以温和状态标记提示，不用整段告警红线覆盖同组思考过程），
  编辑类工具渲染行级 Diff，命令类工具以终端块呈现。内联图片只渲染和预览会话记录内嵌的图片数据，或经宿主校验并交付的会话附件；其他图片仅显示占位，不自动请求外部 URL，也不按转录指定的任意本地路径加载。
  CodeAgentCLI 超大工具输出在原生存储中外溢时仅在转录内保留指针与前 2KB 预览，阅读器原样渲染预览文本、
  不读取外溢文件。Desktop 主 WebView 未配置 CSP，转录是不可信外部输入，渲染管线自身必须保证打开会话不产生任何第三方网络请求。
- **继续对话边界**：继续会话动作由后端校验 `harness` 与 `nativeSessionId` 合法性、并按 D5 确认该会话
  不属于 Ora 且该 harness 未被整 harness 失败关闭后，按目标 Shell（PowerShell 或 POSIX sh/bash/zsh）
  转义路径与参数生成单行恢复命令（`claude --resume <id>`、`opencode --session <id>`、`pi --session <id>`、
  `codeagent --sessions <id>`；CodeAgentCLI 的 `--resume` 是兼容别名，规范写法为 `--sessions`，它在会话原
  工作目录直接恢复、在异目录执行会交互式询问是否切换目录，因此命令仍始终前置目录切换），供用户预览并
  一键复制；工作目录保留首尾空格（POSIX 合法目录字符，不 trim），拒绝空串、控制字符与 Unicode bidi
  控制字符（U+061C、U+200E/F、U+202A–U+202E、U+2066–U+2069）；宿主不直接拉起外部终端或注入按键。
  CodeAgentCLI 在归属映射核验登记前按 D5 一律拒绝生成恢复命令，`codeagent --sessions <id>` 仅保留在渲染层。
- **恢复命令按需获取与拒绝可见**：选中会话不预取恢复命令，打开命令预览、切换 Shell 或点击复制时才请求；
  请求不重试（后端拒绝是确定性结果），取数中或失败时不把旧命令当作有效命令，刷新时清掉各 Shell 的恢复命令
  缓存。`origin: "ora"` 与 `origin: "unknown"` 的会话不发起请求、不渲染入口；后端拒绝时（`invalid_request`、
  `native_session_unsupported_layout`、`native_session_not_found` 等）界面就地显示原因，并同时禁用复制与预览入口。
- **分页与代际标记**：转录按页读取，每页响应带 `generation` 代际标记——Claude Code 与 CodeAgentCLI 为主
  文件与子代理文件的指纹，Pi 为文件指纹加当前活跃叶子 id，OpenCode 为同一快照上的会话级 SQL 指纹。
  Claude Code 与 CodeAgentCLI 的指纹在解析开始之前收取：读取期间追加的内容不改变已返回的代际，取指纹之后
  新增的子代理文件既不进条目也不进 token，下一页按代际漂移处理（CodeAgentCLI 的子代理文件列表与指纹同样
  在解析前收取，主文件或子代理文件增长后下一次读取的代际改变）。
  Pi 的文件指纹同样在解析前收取，但活跃叶子 id 来自本次解析：本次解析读到新追加的叶子并将其选为活跃叶子时，token
  才包含该叶子 id（文件指纹部分仍是读前值）；该条目按分页范围返回，可能留在后续页，下一页同样按代际漂移处理。
  OpenCode 的读取发生在私有快照（或 `immutable=1`
  连接）上，token 由快照内的 SQL 统计构成。2.x 在每页分页查询前以一条聚合查询收取：会话行
  `session_v2.time_updated`，以及该会话对话消息行（过滤 `system`、`idle`、`model-switched`、`synthetic` 类型）的
  `COUNT(*)`、`MAX(seq)` 与 `MAX(time_updated)`。聚合只读取会话行和消息行的窄列，不读取消息正文列 `data`，
  工作量随该会话被扫描的消息行数线性增长（包含为判断类型而扫描后排除的行），与正文体积无关。追加或删除
  对话行改变行数，追加的消息序号超过当前最大值时改变最大序号，会话行更新改变会话修订时间，任一对话行把最大
  修订时间推高（例如更新最新一行）改变该最大值。已知边界：历史消息被原地改写时，即使该行的 `time_updated`
  变化，只要会话修订时间、对话行数、最大序号和最大消息修订时间都仍不变（例如改后的修订时间不超过当前最大
  值），只读这些统计的 token 无法感知该改写。1.x 在读完该会话全部条目后计算。
  同一会话未变时各页代际一致；后续页与第 1 页
  代际不一致时，阅读器丢弃已读各页、重置回第 1 页并提示会话在分页期间被更新；该提示只对应触发重置的那次漂移，
  切换会话或重新打开该会话后不再重复显示。侧栏刷新把转录查询重置回
  第 1 页（`offsetEntries: 0`），不按旧偏移逐页重拉。
- **存储异常可见**：列表顶部按原因分别提示受影响的 Agent——读取失败（`read_failed`）、目录格式不支持
  （`unsupported_layout`）与两种列表截断（D6）。转录与单条记录读取失败按 typed `PublicError` 上报：存储超过
  安全读取上限为 `native_session_store_too_large`，读取期间被写入或含无法解析的数据为
  `native_session_unprocessable`，存储布局不受支持为 `native_session_unsupported_layout`，存储中已找不到该
  会话为 `native_session_not_found`，其余 I/O 与 SQLite 失败仍为内部错误；界面按错误码给出可读文案，
  不退化为通用内部错误。
- **有界渲染**：编辑类工具的行级 Diff 在计算前施加 800 行 / 100,000 字符上限，超限不计算差异、只显示显式
  提示；该上限同样作用于 Ora 主聊天的工具调用块。工具与命令输出、以及普通工具的原始输入默认折叠在有界块内
  （前 400 行 / 64,000 字符），提供按需展开。这些是渲染侧上限，不改变 D6 的读取上限。
- **头部统计口径**：头部 token、费用与分支数统一取列表 `session` 摘要，并按 `statsTruncated` 显示「≥」
  下界标记，不与转录页统计混用。
- **链接与图片白名单**：`data:image/*` 只放行于 `<img src>`，链接 `href` 只放行 `http:`、`https:`、`mailto:`，
  其余一律剥离且不留下空 `href`（省略该属性，避免落回当前页）；被拦截的外部图片只显示占位，占位 `title`
  保留原 URL 文本，不发起请求。

## D5：Ora 自建原生会话的识别与续聊保护

Desktop 本机启动的 Claude Code、OpenCode 不隔离其数据目录，Ora Session 底下的原生会话与用户终端会话
写进同一存储；官方 CodeAgent 插件在非托管安装下也把 Ora 自建会话写进 `~/.cac/projects`。浏览器必须把
两者区分开，且区分以 Ora 已有的绑定事实为准：

- **归属事实来源**：会话域持久化的当前绑定（`agent_ref` + `agent_session_id`）与绑定历史段（含 Agent
  切换、会话轮换后被替换的旧 id）。一条原生会话属于 Ora，当且仅当存在某个 Ora 会话的当前绑定或历史段，
  其 `agent_session_id` 等于该原生会话的 `nativeSessionId`，且其完整 `agent_ref` 登记映射到同一 harness。
  **不使用工作目录启发式**：目录形状既会把用户恰好在 Ora worktree 里开的终端会话误判为 Ora 会话，
  也会漏掉在普通目录里创建的 Ora 会话。
- **映射按完整 `agent_ref` 登记**：登记表的键是完整 `<namespace>/<identifier>`，namespace 段按
  Marketplace 来源确定：一般来源由来源 URL 派生，**默认 Marketplace 短路使用保留的 `official`
  namespace，不走派生**（见[来源派生 Namespace](../../../plugin/registry/20260831-source-derived-namespace.md)
  的 D4 保留 namespace）。
  不同来源的同名插件是不同插件，**不得剥离来源段按裸 identifier 匹配**：另一个来源的同名插件即使写不同的
  存储，其会话也会被误归给 Claude Code 或 OpenCode。确需兼容的来源逐个核验后登记。当前登记的两个完整键：
  `official/ora-space.claude` → `claude_code`、`official/ora-space.opencode` → `opencode`
  （官方插件出自默认 Marketplace，namespace 段是保留的 `official`，不是来源 URL 的派生值）；
  Pi Agent 尚无 Ora 适配插件，映射为空，接入时登记。官方 CodeAgent 插件（`official/ora-space.codeagent`，
  0.7.1）在部门托管模式把 `CODEAGENT3_CONFIG_DIR` 指向插件数据目录下的 `managed-cac`，非托管安装不设该变量、
  把 Ora 自建会话写进 `~/.cac/projects`；其 ACP 会话 id 与存储文件 id 的等价性尚未真机核验（核验时还要
  确认 Ora 记录的完整 `agent_ref` 是 `official/ora-space.codeagent` 还是前端夹具里的
  `ora-space.codeagentcli`），当前不登记映射，按下方整 harness 失败关闭；核验与登记由 circus#1967 承接。
  「不映射任何 harness」也是一种登记，但必须附核验证据（证明其存储与任一已支持 harness 无关）；没有证据的
  `agent_ref` 不登记，按未登记处理。当前登记表只有上述两个映射，没有「不映射任何 harness」的条目；未登记的
  `agent_ref` 按下方「按 id 收窄的失败关闭」处理。
- **匹配前提（逐 harness 写明并核验）**：上述匹配的前提是 Ora 从 ACP 插件记下的会话 id，就是该 CLI
  自己存储里的会话 id。这不是 ACP 协议保证，而是适配器行为，必须逐 harness 写明并用真实插件核验：
  - `claude_code`：官方插件捆绑 `@agentclientprotocol/claude-agent-acp`（当前 0.113.0），其
    `session/new` 生成 UUID 并作为 Agent SDK 的 `options.sessionId` 直接交给 Claude Code CLI，
    CLI 以该 id 命名 JSONL 转录；前提按构造成立，但随适配器版本变化，登记前须按核心用例真机核验。
  - `opencode`：官方插件把 ACP 帧原样转发给捆绑的 OpenCode CLI（当前 2.0.32），ACP 端即 CLI 自身
    实现，`sessionId` 就是其存储里的 `ses_…` id；前提按构造成立，同样须真机核验。
  - `codeagentcli`：官方 CodeAgent 插件（`official/ora-space.codeagent`，0.7.1）在非托管安装下会把 Ora
    自建会话写进浏览器读取的 `~/.cac/projects`；其 ACP 端记录的会话 id 与存储文件名的等价关系尚未用真实
    插件核验（插件 README 的 simulate 输出显示 `ses_…` 形态 id，可能与存储文件名不同），因此当前不登记
    映射，按下方「前提不成立时失败关闭」整 harness 失败关闭，待 circus#1967 真机核验后登记。
  - `pi`：尚无 Ora 适配插件，不存在写入其存储的绑定，映射为空，会话均按 external 处理。
  核验义务：用真实插件经 Ora 创建会话并完成一轮对话，再经 Desktop 重启 → load/resume → 再对话一轮，核对
  原生存储里始终是 id 等于绑定 `agent_session_id` 的同一会话（续聊不另开新会话），并记录插件、适配器与 CLI
  版本（见核心用例）；只用夹具构造的绑定证明不了这一前提。
- **前提不成立时失败关闭**：已有 Ora 适配插件的 harness，其 id 等价前提未核验或不成立（如适配器升级
  引入 id 改写）时，要么为该完整 `agent_ref` 登记经核验的 id 映射，要么该 harness 一律拒绝生成恢复
  命令（失败关闭）；不得按「没匹配到」当作「不属于 Ora」放行。适配器升级后须重跑真插件核验。
  `codeagentcli` 当前适用本条：在 circus#1967 用真实官方插件核验并登记 ACP↔存储 id 映射之前，不能证明
  为 `ora` 的行一律标 `origin: "unknown"`（绝不 `external`，与归属投影是否完整、是否有其他 owned 会话
  无关）；后端在读取存储之前就一律拒绝为该 harness 生成恢复命令（缺失的 id 也返回 `invalid_request`，
  不是 `not_found`），`codeagent --sessions <id>` 的渲染片段只保留在渲染层。核验后若 id 等价或登记经核验
  的映射，才放开归属判定与恢复命令；无法建立映射则维持失败关闭。
- **列表呈现**：Ora 自建的原生会话标注 `origin: "ora"` 并显示 Ora 徽章，**保留在列表中不隐藏**。
  隐藏会让用户以为历史丢失；保留并标注既解释了「为什么这条不能复制恢复命令」，也让用户能回到对应
  Ora 会话继续对话。其余会话在归属可核验且该 harness 未被整 harness 失败关闭时标注 `origin: "external"`；
  整 harness 失败关闭的 harness 中不能证明为 `ora` 的行标 `origin: "unknown"`（见「前提不成立时失败关闭」）。
- **续聊保护**：`origin: "ora"` 的会话不提供恢复命令：后端拒绝为其生成恢复命令（invalid request），
  前端不渲染复制入口，改为提示该会话由 Ora 管理、请在 Ora 会话中继续。校验在后端执行，不信任前端
  传入的归属标记。整 harness 失败关闭的 harness 在后端同样一律拒绝生成恢复命令（见「前提不成立时失败关闭」）。
- **失败关闭（投影失败或不完整）**：归属投影（会话仓库与绑定历史）读取失败或不完整（包括达到 8 MiB
  上限而截断）时，列表仍可展示，但不得把未匹配的会话标注为 `origin: "external"`（改标 `origin: "unknown"`，
  前端同样不渲染复制入口）；此时恢复命令生成一律拒绝，直到归属可核验。没有读到匹配记录不等于已经证明
  会话不属于 Ora。
- **失败关闭（未登记 `agent_ref`，按 id 收窄）**：绑定历史中出现未登记 `agent_ref` 的绑定时，无法证明
  其会话写入哪个 harness 的存储。该绑定只把 `nativeSessionId` 等于其 `agent_session_id` 的原生会话
  （任一 harness）标为 `origin: "unknown"` 并拒绝生成恢复命令，其余会话不受影响。这仍然拦住本规则
  要防的情况：未登记插件写进任一已支持 harness 存储时，留下的原生会话 id 正是 Ora 记下的那个。未登记插件
  改写 id 属于与已登记插件相同的前提风险，由上方「前提不成立时失败关闭」覆盖。不按「历史里出现任何
  未登记 `agent_ref` 就整体拒绝」处理：用户只要用过任何第三方或本地 Agent 插件就会失去全部恢复命令，
  而登记表在 Desktop 后端，用户无法自行解除。该 `agent_ref` 核验登记（映射到某 harness，或显式不映射
  任何 harness）后，其绑定按登记结果处理。
- **只读消费**：识别过程只读取会话仓库与绑定历史文件，沿用会话域已有的每份历史 8 MiB 读取上限，
  达到上限返回的不完整结果（`Incomplete`）按上述失败关闭处理；不写入、不启动插件、不改变任何绑定事实。

## D6：资源硬上限与超限降级

浏览本机历史必须有界。以下上限是系统承诺，实现按上限测试：

| 资源 | 上限 | 超限降级 |
|---|---|---|
| 单 harness 列表条数 | 2000 条，按最近活动倒序保留最新 | 丢弃更旧条目；描述符 `truncationReason: "session_cap"`，`sessionCount` 为实际返回条数；同一次查询同时耗尽扫描预算时只上报 `scan_budget`（扫描预算优先于条数上限）；界面点名受影响的 Agent 并指引用原 Agent CLI 查看更早会话，不承诺在 Ora 内搜索能找回被丢弃条目 |
| 单个 JSONL 文件的转录读取字节数 | 64 MiB；打开时已超限则取文件末尾窗口，从窗口内第一个完整行起读 | 按打开窗口时计算的剩余预算封顶。打开时超限会省略窗口之前的记录并报告 `truncated: true`；读取中耗尽预算时，超出预算的末端记录也不会返回。Claude Code、Pi 与 CodeAgentCLI 的转录在读取中途增长越过预算时保守报告 `truncated: true`；以完整行结尾恰好到达文件末尾、用尽预算且确认没有未读字节时不标截断（末行无换行符的末尾半行恰好填满预算仍标截断）。界面提示转录仅包含部分历史。Pi 根据实际读到的树确定活跃叶子 id。在单文件 64 MiB 尾窗基础上，Claude Code 与 CodeAgentCLI 的多文件会话另受[有界转录预算、缓存与快照复用](20261216-transcript-budget-cache-and-snapshot-reuse.md) D1 的 128 MiB 会话总预算约束：主文件固定优先（至多 64 MiB），子代理按源文件 mtime 从新到旧纳入，预算耗尽只整份丢弃更旧的子代理并标 `truncated: true`，mtime 最新的超大子代理只截尾部窗口。 |
| SQLite 快照复制大小 | 主库 + WAL 合计 256 MiB | 不复制、不打开原库；该 harness 列表状态 `read_failed`，转录读取报同类错误；其余 harness 不受影响 |
| 单页转录条数 | 500 条（默认 200） | 请求超过上限直接拒绝（invalid request） |
| 单个 JSONL 会话文件的列表元数据扫描 | 8 MiB，取文件头、尾各 4 MiB 窗口（均从完整行边界起读）；尾窗起点恰在行首时不跳过该行，尾窗丢弃的前导碎片计入该文件预算 | 标题、首条输入取头窗口，最近活动时间取尾窗口。Claude Code 的创建时间取头窗口，读不到时保持未知；`cwd` 取扫描遇到的第一个非空值，头窗没有时回退到尾窗。Claude Code 的窗口化文件以文件名作 id，`cwd` 未读到则为空；窗口内未解析到完整 JSON 对象，或只读到带字符串 `type` 的 bookkeeping 记录时，保留兜底行；读到完整对象、没有会话信号且没有字符串 `type` 时，按非会话文件跳过。Pi 从已扫描记录中取首个时间戳作为创建时间，头窗没有时可取自尾窗；`cwd` 和权威 id 分别取头窗会话头中的首个非空值，缺少可用头部 id 时沿用文件名推导的 id。CodeAgentCLI 的标题、首条输入（含无标记 user 文本与 `last-prompt` 回退）只取头窗口，尾窗不命名行；`cwd` 与 Claude Code 一样取扫描遇到的第一个非空值，头窗没有时回退到尾窗；预算内完整扫描从每一行取身份（不设固定行数截断）；窗口化文件即使两窗都缺 `cwd` 与创建时间也保留行（文件名 id、`statsTruncated: true`），跨窗口用量只从到达 EOF 的尾窗累计，头窗与预算停扫只登记消息 id 不收集用量。窗口化文件标 `statsTruncated: true`；`cwd` 为空时拒绝生成恢复命令，并在拒绝理由中区分「截断导致目录未知」与「记录确实没有工作目录」，两者都失败关闭；完整扫描的精确性在同一遍读取里由读取器的停止原因（到达 EOF 与预算耗尽）判定，预算恰好用完也保守按下界处理（`statsTruncated: true` 并丢弃临时用量），不做预算外探针读取，8 MiB 文件的摘要读取不超过 8 MiB；尾窗起始碎片的跳过限定在窗口与预算内（所有 JSONL harness 适用），碎片跳过耗尽整个窗口仍未遇到换行即视为 EOF；跨窗口的消息计数与用量只记为下界，契约显式标记（如 `statsTruncated: true`），界面显示「至少」；不得为列表整文件流式读完 |
| 单 harness 单次列表查询的总扫描字节数 | 256 MiB，按文件修改时间倒序扫描 | 每个文件的计费按该文件上限封顶并计入尾窗丢弃的碎片字节；尾窗打开后、读取前的并发追加不能把读取推过该文件的剩余预算；预算耗尽即停止扫描剩余文件，描述符 `truncationReason: "scan_budget"`（条数上限同时触发时仍以本原因上报）；界面点名受影响的 Agent 并说明只扫描了最近修改的文件，更早内容只在原 Agent CLI 可查 |

- 列表扫描同样有界：JSONL 列表元数据只读上表的头尾窗口与总预算，逐行流式、无整文件大块分配；单行读取与
  缓冲分配按剩余预算严格封顶，不越过预算读完跨界整行；尾窗口起点恰在行首时不跳过该完整行；尾窗丢弃的前导
  碎片字节计入单文件预算；尾窗起始碎片的跳过限定在窗口与预算内（所有 JSONL harness，包括 CodeAgentCLI），
  碎片跳过耗尽整个窗口仍未遇到换行即视为 EOF，不再把并发追加的半行当作记录。Claude Code、Pi 与
  CodeAgentCLI 读取时按剩余预算封顶，不再返回超出预算的末端记录。Claude Code、Pi 与 CodeAgentCLI 的
  转录在读取中途增长越过预算时保守报告 `truncated: true`；以完整行结尾恰好到达文件末尾、用尽预算且确认没有未读字节时不标截断（末行无换行符的末尾半行恰好填满预算仍标截断）。完整扫描的精确性在同一遍读取里由读取器的停止原因（到达 EOF 与
  预算耗尽）判定，预算恰好用完也保守按下界处理（`statsTruncated: true` 并丢弃临时用量），不做预算外探针
  读取；8 MiB 文件的摘要读取不超过 8 MiB。已知未钉住的并发计费变异见风险第 5 条与 circus#1939 第 11 项。
  OpenCode 的列表是快照内 SQL 查询，受 256 MiB 快照上限约束，不流式读原库文件。
- 界面根据响应中的状态显示降级提示：列表截断反映在描述符的 `truncationReason` 上（`none` 表示未截断；
  条数上限与扫描预算耗尽分别标记，两者同时触发时只上报 `scan_budget`），转录截断按上表规则通过 `truncated`
  上报（各 harness 一致，界面按响应显示提示），列表统计的下界标记
  反映在条目上，均有界面提示；提示不暗示客户端搜索或筛选能找回被丢弃的条目。
- 上限数值属于本决策的契约；调整上限需要修订本 ADR，不允许实现私自放宽。

## 不变量

1. 任何原生会话查询都不写入、不加锁、不修改外部 Agent 存储目录中的文件。
2. 任何原生会话查询都不启动外部 Agent 进程，也不创建、修改或绑定任何 `Ora Session`。
3. 单个外部存储缺失、损坏或布局不兼容时，其余存储仍可正常列出与阅读，失败状态通过 `harnesses[]` 显式上报。
4. 列表与详情查询不要求前端传递本地绝对文件路径；所有路径解析与边界校验全部收敛在宿主后端。
5. 恢复命令生成拒绝非法/含控制字符的 `nativeSessionId` 及未知 `harness`，并对目标 Shell 路径做完整转义。
6. 扫描过程不读取外部 Agent 配置目录中的凭据文件。
7. Ora 绑定历史（当前绑定或历史段）能证明归属的原生会话，永远不生成恢复命令；归属投影读取失败或
   不完整时恢复命令生成整体失败关闭；未登记 `agent_ref` 的绑定按 id 收窄失败关闭——`nativeSessionId`
   等于其 `agent_session_id` 的原生会话（任一 harness）标 `origin: "unknown"` 并拒绝恢复命令，
   其余会话不受影响。在映射核验登记前，`codeagentcli` 按整 harness 失败关闭：不能证明为 `ora` 的行标
   `origin: "unknown"`（绝不 `external`），恢复命令在后端读取存储之前一律拒绝（缺失 id 也返回
   `invalid_request` 而非 `not_found`）。
8. 列表条数、列表扫描字节数（单文件窗口与单查询总预算）、转录读取字节数、快照复制大小与单页条数不超过
   D6 上限；超限按 D6 声明的方式显式降级，不无界读取。

## 为什么不是这些替代方案

| 方案 | 优势与否决理由 |
|---|---|
| 将外部原生会话导入/收编为 Ora Session | 可复用现有会话树与续聊入口，但打破外部工具与 Ora 的存储所有权边界，引发双写冲突与同步漂移 |
| 直接调用外部 Agent CLI 子进程查询历史 | 少写本地格式解析代码，但启动慢、易触发外部 CLI 副作用/鉴权/自动更新，且多数 CLI 未提供稳定机器可读导出接口 |
| 前端直接读取本地 `~/.claude` 等路径 | 省去后端契约与命令层，但违背宿主边界，无法统一处理 SQLite WAL 快照与路径安全校验 |
| 使用封闭枚举固定支持有限个 Agent | 短期实现简单，但每次新增 Agent 都要改前端枚举与顶栏布局，无法优雅扩展后续 Agent（如 Codex） |
| 点击「继续会话」直接在 Desktop 拉起外部终端 | 少一步粘贴，但跨平台终端选择、环境变量继承与企业受控 CLI 启动语义差异大，首期仅提供可预览、可切换 Shell 的一键复制命令 |
| 用工作目录形状（如 `.ora/worktrees`）启发式识别 Ora 自建会话 | 无需读绑定历史，但既误判用户恰好在 Ora worktree 里开的终端会话，也漏掉普通目录里的 Ora 会话；归属必须以绑定事实为准（D5） |
| 在列表中隐藏 Ora 自建的原生会话 | 列表更「干净」，但用户会以为历史丢失，且无法解释这些会话去了哪里；保留并标注 Ora 徽章、禁用恢复命令更可解释（D5） |
| harness 映射剥离来源段、按裸 identifier 匹配 | 登记简单、不受来源 URL 变化影响，但来源派生命名空间下同名不同源是不同插件，会把别的插件的会话误归给 Claude Code / OpenCode；映射必须按完整 `agent_ref` 登记（D5） |
| 为隔离 Ora 自建会话而给本机 Agent 设置独立数据目录 | 一劳永逸区分存储，但改变既有 Ora 会话的数据位置与升级兼容边界，超出本只读决策范围；如要做由会话域另行决策 |

## 风险和未解决的问题

1. **外部格式演进风险**：第三方 Agent 的 JSONL / SQLite Schema 无向后兼容承诺。需要通过 golden fixture
   锁定关键版本行为，并在遇到未知表结构时稳定返回 `unsupported_layout`。
2. **CodeAgentCLI 已纳入，遗留未验证边界与 D5 映射**：`codeagentcli` 于 2026-12-14 在 CodeAgentCLI
   `1.2615.02.05`（Windows）真机核验后按 D2 开放契约追加（circus#1726，desktop#941，合并提交
   `5ebe9f7d1ec9c836f0218181f759ee0c0a7a434e`），恢复命令为 `codeagent --sessions <id>`（`--resume` 为
   兼容别名；浏览器命令仍前置 `cd <cwd>`）。真机无样例、仅保留防御性处理且不表述为真机已验证的边界：
   `cost-state` / `image` 记录、`agent-acompact-*` / `agent-asession_memory-*` 排除前缀、嵌套子代理
   （`.meta.json` 中 `nestedAgentDepth > 0`）、非 Windows 平台、含空格或中文路径的转义样例；
   `CODEAGENT3_CONFIG_DIR` 下的存储根是 `projects` 还是 `.cac/projects` 尚未实测（环境变量存在已由
   `codeagent --help` 证实），按未验证边界保留并由 circus#1967 顺带实测。D5 归属映射（`official/ora-space.codeagent`
   ACP id ↔ 存储 id）待 circus#1967 真机核验并登记后放开；子代理展示标签优先 `.meta.json` 的 `description`、
   缺失/损坏/空白/超大/符号链接回退文件 stem 已由 circus#1966 交付（desktop#1015，合并提交
   `d7219afe512eea94786508c902fce720abb61daa`；分组保持文件 stem）。
3. **超大历史库的可读性损失**：D6 的硬上限意味着极老或极大的历史在浏览器中不完整（列表截断、转录只有
   末尾窗口、超大 SQLite 拒读）。这是有意的取舍：完整历史仍归外部 Agent 所有，用户可用其原生 CLI 查阅；
   浏览器承诺的是有界、显式降级的浏览，不是全量镜像。
4. **适配器 id 行为漂移**：D5 的匹配前提依赖适配器版本行为（已核验版本：`official/ora-space.claude` 0.4.18 捆绑
   claude-agent-acp 0.113.0 / Claude Code CLI 2.1.331，`official/ora-space.opencode` 0.7.0-opencode2.1 捆绑
   OpenCode CLI 2.0.32；CodeAgentCLI 对应的官方插件 `official/ora-space.codeagent` 0.7.1 的 ACP id ↔ 存储 id
   等价性尚未核验，`codeagentcli` 当前整 harness 失败关闭，待 circus#1967 用真实插件核验后登记映射或维持
   关闭）。适配器升级须重跑核心用例的真插件核验；前提不成立时按 D5 失败关闭，不得静默放行恢复命令。
5. **读取层加固已交付，剩余项各有承接**：界面项已由 circus#1737 交付（desktop#929，合并提交 `573afaef`）：截断
   文案按原因区分并点名受影响的 Agent、恢复命令按需获取与拒绝原因可见、存储异常横幅与 typed 错误文案、分页
   代际标记与刷新重置、Diff 与工具输出上限、头部统计口径。读取层加固已由 circus#1736 交付（运行
   ora-space/circus#1901，desktop#928，合并提交 `2dcfd0a0`）：快照指纹含 DB/WAL 尺寸与修改时间、WAL header magic /
   checkpoint 序号 / salt 与 DB change counter / version-valid-for（checkpoint + WAL 重启可复现拒绝）、头部读取 I/O 错误不吞、
   主库/WAL 为符号链接或非普通 WAL 文件整库报 `unsupported_layout`、Pi 窗口化分支数为整文件分支数的下界
   （只计尾窗未见子节点的条目）、单行读取按剩余预算严格封顶、
   尾窗口起点在行首不丢行、Claude Code 窗口化文件 cwd 回退尾窗且缺身份不静默隐藏、混合时区时间戳归一化为 UTC
   （越界或格式化失败退回原串）且排序为全序、存储根内符号链接与目录联接点跳过、SQLite URI 百分号编码（含 UNC）、
   Pi 身份以会话头 id 为权威、POSIX cwd 保留首尾空格并拒绝 bidi
   控制字符、Claude Code 的 `generation` 从读取前 stamps 推导（Pi 与 OpenCode 的代际构成见 D4）。转录读取总量与缓存、OpenCode 快照复用与清理时机（原第 4、6
   项）改动 D3/D6 承诺，已由[有界转录预算、缓存与快照复用](20261216-transcript-budget-cache-and-snapshot-reuse.md)（`implemented`）承接；其余测试与身份解析缺口已由 circus#1939 交付
   （desktop#1039，合并提交 `d3089569`）：首个 `cwd` 固定、Claude 转录混排时间戳顺序、窗口内无完整记录时保留
   兜底行与截断未知的 `created_at`、恢复拒绝区分截断未知 `cwd` 与真实空 `cwd`、Pi 头部最小解析与无 id 头继续
   查找、Pi 摘要反序列化失败行保留树链接、无 WAL `immutable=1` 钉住、真实 Windows 目录联接点夹具、只读义务显式
   观测（启动探针、Ora Session 与绑定历史不变、凭据哨兵不可读，观测范围见核心用例）、并发追加下严格按剩余预算
   计费；剩余「扫描结束按路径重取文件大小」在外部 Agent 扫描期间删除或改名文件时的竞态由 circus#2309 承接。已知
   的第 1 轮审查遗留契约与文案项（`truncated` 与 `truncationReason` 合并为单一 `truncationReason`、
   `unsupported_layout` 拆出独立 typed 错误与文案、被拒链接省略 `href`、外部图片占位保留原 URL `title`、
   漂移提示只在触发重置时出现）已由 circus#1932 交付（desktop#1040，合并提交 `4600b62d`）。这些加固与遗留都在 D1–D6 的边界内，
   不改变本决策的上限与失败关闭语义。CodeAgentCLI 纳入由 circus#1960 交付（desktop#941，合并提交
   `5ebe9f7d1ec9c836f0218181f759ee0c0a7a434e`）：共享 JSONL 读取器在同一遍判定精确性（到达 EOF 与预算耗尽，
   预算恰好用完保守按下界）、尾窗碎片有界跳过适用于所有 JSONL harness、头窗身份与 `cwd` 尾窗回退、
   CodeAgentCLI 读取器与 D5 整 harness 失败关闭。对抗验证记录：owner 在 `d2d412b4` 上做的 39 个原地变异有
   7 个存活，本轮两个 pin（`plain_user_fallback_outranks_last_prompt_without_genuine_prompt`、
   `windowed_codeagent_without_any_cwd_keeps_the_row`）击杀其中 2 个；在 desktop#941 上其余 5 个未钉住——
   1 个无测试计量的整文件读取，以及 4 个仅在并发追加下才显现差异的列表/转录计费变异。其中 Claude/Pi
   列表尾窗并发追加下的严格 8 MiB 上限由 circus#1939 第 11 项承接（已由 desktop#1039 / 合并提交 `d3089569`
   补测），其余按未钉住如实记录。
6. **本期明确不做**：跨 Agent 会话迁移/导入、在 Ora 内直接续聊外部会话、删除/重命名外部原生会话、Cloud
   远端同步本机原生会话，以及对 Pi Agent 非主分支的树形可视化切换。