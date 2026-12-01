---
status: proposed
---

# Desktop 以独立只读边界浏览本机多 Agent 原生会话

Desktop 在不修改外部文件、不启动外部 Agent 进程、不收编为 Ora 会话的前提下，直接只读扫描本机已安装的
AI 编程 Agent（如 Claude Code、OpenCode、Pi Agent、CodeAgentCLI 等）原生存储目录，提供统一的会话列表、
格式化对话阅读与「复制原 Agent CLI 继续会话命令」能力。

本根决策处于 `proposed`，待决策评审通过后转为 `approved` 并补充核心测试用例。本决策与
[Ora 会话身份与诊断根决策](../session/0-session-identity-bindings-and-diagnostics.md) 正交：
前者管理 Ora 自身创建和维护的 `Ora Session` 与 ACP 绑定历史，本决策仅覆盖本机第三方 Agent 私有存储的
只读浏览，不改变 Ora 会话身份、历史存储、ACP 生命周期或 Workspace 归属。

## 问题与约束

用户常在终端或其他编辑器中直接使用多种本地 Agent CLI，产生的历史对话散落在各自私有的本地目录与格式中
（追加写 JSONL、树状 JSONL、WAL 模式 SQLite 等）。当用户回到 Ora Desktop 工作时，往往需要跨工具翻查
历史上下文、查看当时的命令输出与文件改动 Diff，或快速回到对应目录用原 Agent 继续会话。

此类数据完全由外部 Agent 拥有，具有以下硬约束：

1. **外部进程可能并发写入**：用户可能同时在终端运行外部 Agent，Desktop 读取 JSONL 时可能遇到末尾半行，
   读取 SQLite 时数据库可能处于 WAL 模式并正被外部进程持有写锁。
2. **格式与目录演进不可控**：外部 Agent 升级可能引入新表结构或未知块类型；Desktop 必须隔离单项格式不兼容
   或读取失败，不能影响其他 Agent 的展示或导致应用崩溃。
3. **Agent 种类持续增长**：除现有 Claude Code、OpenCode、Pi Agent、CodeAgentCLI 外，后续还可能扩展
   Codex 等更多本地 Agent；协议与 UI 不能靠硬编码固定枚举或顶栏平铺标签扩展。
4. **敏感信息边界**：外部 Agent 配置目录下可能并存凭据文件（如 `.credentials.json`）或无关系统状态；
   只读扫描范围必须限定在会话数据文件本身，不采集凭据文件。

术语沿用[共享词汇表](../../../../../domain/glossary.md#agent-conversation) 中对 `Ora Session` 与
`Agent Session` 的界定；本模块处理的外部历史统一称为 `Native Session`（原生会话）。

## 继承与职责

| 依据 | 继承或新增边界 |
|---|---|
| [Ora 会话身份与诊断根决策](../session/0-session-identity-bindings-and-diagnostics.md) | 保持 `Ora Session` 的稳定身份、历史路径与公开 `Session` 载荷不变；原生会话使用独立命名空间与视图，不混入 Ora 会话列表，也不自动导入/收编为 Ora 会话 |
| [Client-Controller 契约根决策](../../../protocol/0-client-controller-contract.md) | 原生会话查询与恢复命令生成通过 typed contracts 与宿主后端提供；前端不直接访问本地文件系统，也不在渲染进程拼接原生路径 |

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

- `harness` 为开放稳定字符串标识（例如 `"claude_code"`、`"opencode"`、`"pi"`、`"codeagentcli"`），
  不作为封闭前端枚举硬编码。
- 列表查询同步返回动态 `harnesses[]` 描述符数组，每项包含 `id`、展示名称 `displayName`、本次发现的
  `sessionCount` 及可用状态 `status`（`available`、`not_installed`、`unsupported_layout`、`read_failed`）。
- 任一存储的布局不受支持或读取失败只反映在其自身描述符状态中，不阻断其他已发现存储的列表与阅读。
- 前端筛选器与来源徽章基于 `harnesses[]` 数据驱动渲染，使后续新增 Agent 只需在后端存储层注册适配器即可
  自动进入列表与筛选菜单。

## D3：不打扰外部 Agent 的只读解析策略

每个适配器按对应 Agent CLI 自身优先级解析数据目录（环境变量优先于默认主目录路径），并隔离外部并发写入：

- **追加写 JSONL（Claude Code、CodeAgentCLI 等）**：逐行读取；末尾未换行或解析失败的半行视为写入中状态并跳过。
  流式拆分为多行的同一 `message.id` 按消息归并内容块并对 token usage 去重；区分真实用户输入与工具结果回填；
  混合时区时间戳统一归一化为 UTC；附属子代理转录按来源合并展示，并跳过压缩/记忆类内部旁路产物。
- **树状 JSONL（Pi Agent v3）**：解析 `id` / `parentId` 树结构，列表扫描跳过大块工具输出以控制扫描耗时；
  阅读时默认从最新活跃对话叶子回溯主分支，并向界面报告总分支数。
- **WAL SQLite（OpenCode 1.x / 2.x）**：自动探测表结构（兼容 1.x `session`/`message`/`part` 与
  2.x `session_v2`/`session_message`），未知库结构返回 `unsupported_layout` 而非空列表；以 `immutable=1`
  无锁打开，检测到非空 WAL 时将主库与 WAL 文件复制到宿主私有临时目录快照后只读查询，读完即清理快照，不在
  原目录留痕。
- **路径与凭据安全**：工作目录还原以会话记录内部 `cwd` 字段为准，不反解有损编码目录名；不读取外部配置目录
  中的凭据文件。

## D4：只读阅读体验与复制 CLI 恢复命令

- **两栏阅读布局**：进入本地会话视图后，复用左侧可拖拽宽度边栏呈现虚拟滚动的时间分组列表（支持全文/标题/目录
  搜索、多选 Agent 筛选、项目筛选及默认隐藏 0 消息空会话），右侧全宽用于对话阅读并保留宿主窗口控制区。
- **格式化转录**：用户与助手正文复用 Ora Markdown 渲染管线；外部 Agent 注入在用户消息前的 XML 上下文块
  （如 `<available_skills>`、`<system-reminder>`）默认折叠为可展开提示条；连续思考与已配对工具调用归并为
  默认折叠的中性色活动时间线（历史工具非零退出仅以温和状态标记提示，不用整段告警红线覆盖同组思考过程），
  编辑类工具渲染行级 Diff，命令类工具以终端块呈现，内联图片支持点击预览。
- **继续对话边界**：继续会话动作由后端校验 `harness` 与 `nativeSessionId` 合法性后，按目标 Shell（PowerShell
  或 POSIX sh/bash/zsh）转义路径与参数生成单行恢复命令（如 `claude --resume <id>`、`opencode --session <id>`、
  `pi --session <id>`、`cac --resume <id>`），供用户预览并一键复制；宿主不直接拉起外部终端或注入按键。

## 不变量

1. 任何原生会话查询都不写入、不加锁、不修改外部 Agent 存储目录中的文件。
2. 任何原生会话查询都不启动外部 Agent 进程，也不创建、修改或绑定任何 `Ora Session`。
3. 单个外部存储缺失、损坏或布局不兼容时，其余存储仍可正常列出与阅读，失败状态通过 `harnesses[]` 显式上报。
4. 列表与详情查询不要求前端传递本地绝对文件路径；所有路径解析与边界校验全部收敛在宿主后端。
5. 恢复命令生成拒绝非法/含控制字符的 `nativeSessionId` 及未知 `harness`，并对目标 Shell 路径做完整转义。
6. 扫描过程不读取外部 Agent 配置目录中的凭据文件。

## 为什么不是这些替代方案

| 方案 | 优势与否决理由 |
|---|---|
| 将外部原生会话导入/收编为 Ora Session | 可复用现有会话树与续聊入口，但打破外部工具与 Ora 的存储所有权边界，引发双写冲突与同步漂移 |
| 直接调用外部 Agent CLI 子进程查询历史 | 少写本地格式解析代码，但启动慢、易触发外部 CLI 副作用/鉴权/自动更新，且多数 CLI 未提供稳定机器可读导出接口 |
| 前端直接读取本地 `~/.claude` 等路径 | 省去后端契约与命令层，但违背宿主边界，无法统一处理 SQLite WAL 快照与路径安全校验 |
| 使用封闭枚举固定支持 2–3 个 Agent | 短期实现简单，但每次新增 Agent 都要改前端枚举与顶栏布局，无法优雅扩展到 Pi Agent / CodeAgentCLI / Codex |
| 点击「继续会话」直接在 Desktop 拉起外部终端 | 少一步粘贴，但跨平台终端选择、环境变量继承与企业受控 CLI 启动语义差异大，首期仅提供可预览、可切换 Shell 的一键复制命令 |

## 风险和未解决的问题

1. **外部格式演进风险**：第三方 Agent 的 JSONL / SQLite Schema 无向后兼容承诺。需要通过 golden fixture
   锁定关键版本行为，并在遇到未知表结构时稳定返回 `unsupported_layout`。
2. **CodeAgentCLI 真机核验缺口**：`codeagentcli` 适配器当前基于实测格式说明与 golden fixture 编写，尚未在
   安装有真实 CodeAgentCLI 与 `~/.cac` 的机器上完成端到端真机扫描验证，其恢复命令片段 `cac --resume <id>`
   需在决策评审或落地前于真实环境核实。
3. **超大历史库扫描性能**：当单个存储包含上千会话或百兆级 JSONL 时，需要保持无大块分配的轻量列表扫描与
   多线程并行读取，并在后续实现中持续关注冷启动延迟上限。
4. **本期明确不做**：跨 Agent 会话迁移/导入、在 Ora 内直接续聊外部会话、删除/重命名外部原生会话、Cloud
   远端同步本机原生会话，以及对 Pi Agent 非主分支的树形可视化切换。
