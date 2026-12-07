---
status: approved
---

# 权威 Token 账本双源幂等记账，遥测接收整批原子校验

部门服务端以 PostgreSQL 为权威 Token 账本：网关按单次请求记私有模型用量，插件按会话轮次差分记公司模型用量，两个来源互不覆盖；写入在记账行的 `user_account` 范围内按幂等键与插件轮次双重幂等，重传绝不重复记账；计费汇总与私有双源对账由存储层提供；两个遥测 HTTP 入口都接收批量报文（用量与审计事件），整批原子校验、非法整批拒绝。

本根 ADR 为 `approved`（owner 评审拍板），定义 `ora-space/dept-llm-gateway` 的 `internal/store/` 与 `internal/telemetry/` 契约。路由与 SLA 由[路由根 ADR](../routing/0-streaming-proxy-and-sla-routing.md) 承担，本 ADR 只继承其「账本写入不阻塞转发与策略发布」的时序边界，不重复路由决策。鉴权、身份绑定与调用方允许的来源由装配层落实（D7）。账本为新仓库新表，不承担既有数据迁移义务；`company_billing_api` 与 `sso` 是预留扩展位，不是当前承诺。

消费方：网关与熔断状态机（`UsageLedgerWriter`、`EventWriter`）、插件 `telemetry.ts` 与主动拨测 `prober`（`/v1/telemetry/*` 与 `is_probe` 写账）。报文契约以 owner 裁定为准；网关实现与插件遥测按本 ADR 的 `approved` 定稿对齐。

## D1 双源账本与计费口径

`token_usage_ledger` 一行是一次用量记账：

| 字段组 | 契约 |
|---|---|
| 来源 | `source ∈ {gateway, plugin, company_billing_api}`；`provider_bucket ∈ {private, company}`；`identity_source ∈ {worker_id, sso, username, git_email, machine_id}`，缺省 `worker_id`；插件如实上报实际使用的身份来源，降级链回退时不冒充 `worker_id` |
| 身份 | `user_account`（必填，由服务端按调用方规则绑定，D7；`identity_source='worker_id'` 时为工号，其余来源为对应身份值）、`department`；插件记录另必须携带 `session_id` 与 `turn_id`（D2） |
| 模型 | `model_id` 必填非空，分模型报表依赖它；`stop_reason` 不入账本，报文携带按未知字段拒绝（D6） |
| 用量 | `input / output / cached_read / cached_write / reasoning_tokens` 五项非负分量；`total_tokens` 由五项生成，调用方一般不传总量，携带时必须等于五项之和 |
| 事实区分 | `usage_missing=true` 表示未观测到 usage，此时五项必须为零；与上游明确报告零 token 是两条不同事实 |
| 观测 | `is_probe`、`http_status`、`ttft_ms`、`duration_ms`；后三者取 0 表示未测量，落库 NULL |
| 凭据 | 只存 `credential_fingerprint`（不可逆短指纹，D5），任何接口不接收 `Authorization` 原值 |
| 时间 | `occurred_at` 必填；`recorded_at` 由数据库生成 |

计费口径固定为：

- 私有模型：`source='gateway' AND provider_bucket='private' AND is_probe=FALSE`。
- 公司模型：`source='plugin' AND provider_bucket='company'`。

网关是私有模型的权威观测点，插件差分是公司模型的记账来源；插件上报的私有记录不进计费，只用于双源对账（D4）。拨测流量不是员工用量，入库但计费剔除。口径写死在存储层，调用方不能自带口径，避免两套汇总静默分叉。汇总仍按 `user_account` 分组；`identity_source` 非 `worker_id` 的行保留来源标记，可按真实身份来源审计、排查未登录 W3 账号的使用。

为什么加第五项 `reasoning_tokens`：含推理 token 的模型返回 `total > 四项之和`，按四项核对会把合法上报判成 `400`；推理分量单列并计入总量，调用方一般省略 `total_tokens`，由存储层按五项生成。

## D2 幂等写入与插件轮次契约

- 去重范围绑定记账行的 `user_account`（绑定规则见 D7：插件行即已认证调用方，经授权的内部调用方行即其观测到的员工或拨测账号），唯一约束为 `(user_account, idempotency_key)`，`idempotency_key` 长度 ≤200；两个员工的相同幂等键互不冲突。写入用不带冲突目标的 `ON CONFLICT DO NOTHING`：幂等键与插件轮次两种唯一约束命中都算重复，重复不是错误。
- 插件记录（`source='plugin'`）必须携带非空且非纯空白的 `session_id` 与 `turn_id`（空串与纯空白同样拒绝）：存储校验按字段拒绝，数据库 `CHECK` 约束以同口径兜底。空白集合两层一致，固定为 Go `unicode.IsSpace` 的码点（ASCII 空白、U+0085、U+00A0、U+1680、U+2000–U+200A、U+2028、U+2029、U+202F、U+205F、U+3000），数据库约束显式列出码点、不依赖库的 locale（`\S` 与 `[[:space:]]` 在 `LC_CTYPE=C` 下不把 U+00A0、U+3000 当作空白），回归用例对每个空白码点分别构造仅含该码点的 `session_id` 或 `turn_id`，断言存储校验与数据库约束均拒绝。`(user_account, session_id, turn_id)` 部分唯一索引覆盖全部插件行，同一员工同一轮换了幂等键重传也不重复记账，不同员工的相同会话轮次互不冲突。
- 批量写入是单条 INSERT 的原子操作。逐条结果按实际插入行的完整身份（工号 + 幂等键 + 来源 + 会话 + 轮次）映射回入参位置；同一身份在批内重复时只有第一条算插入。
- 写入失败原样返回错误给调用方观测，存储层不吞错、不无限重试；账本写入及其失败处理不得阻塞模型转发或路由策略发布（继承路由根 ADR D1）。

为什么轮次标识必填：缺标识的插件行不受轮次唯一约束保护，上报端换键重传就能同一轮记账两次。为什么结果按完整身份映射：批内两种唯一约束交叉命中时，只按幂等键匹配会把结果标反——

| 批内输入（已存在轮次 `(s, t1)`） | 实际行为 | 逐条结果 |
|---|---|---|
| ① 插件 `(key=K, s, t1)` 换键重传 | 轮次约束跳过 | `duplicate` |
| ② 插件 `(key=K, s, t2)` 新轮次 | 真正插入 | `inserted` |

只按幂等键匹配会把 ① 标成 `inserted`、② 标成 `duplicate`。

## D3 写库前校验与存储范围

记录在写库前完成全部字段校验，数据库无法存储的值不得到达 SQL：

- 五项分量非负，且总和不超过 `BIGINT` 上界；`ttft_ms`、`duration_ms` 在 `[0, 2147483647]`（`INTEGER`）内。
- `http_status` 为 100–599，或 0 表示未测量；`credential_fingerprint` 匹配 `^[0-9a-f]{8,64}$`。
- 枚举、必填项与长度按 D1、D2；`usage_missing` 与分量的一致性按 D1。

任一记录非法时整批拒绝、零写入，错误定位第一条非法记录的位置与字段（`record <i>: <field>: <reason>`）。HTTP 层把字段校验失败映射为带 `records[].index/field/reason` 的 `400`；数据库故障映射为可重试的 `503`。

为什么必须在写库前拦截：超范围值到 SQL 才失败时，整批被报成 `503`，客户端会反复重传同一份永远无法入库的批次；按字段拒绝让上报端能修正数据而不是无限重试。

## D4 汇总与私有双源对账

- 汇总区间左闭右开 `[From, To)`，两端必填；按 `user_account`、`department` 分别分组，输出五项分量、总量与记账条数；另按 `user_account × model_id`、`department × model_id` 分组输出分模型报表（部门验收要求按工号与部门输出分模型用量）。
- 汇总的五项分量、总量与对账差额用可超出 int64 的精确十进制类型（`TokenCount`）承载：单条记录可达 `BIGINT` 上限，同组合法记录累加会超出 int64；`SUM(bigint)` 的 numeric 结果按精确十进制读回，不截断到 int64，单一分组越界不会让整次查询失败或丢掉其他正常分组。
- `ReconcilePrivateUsage` 按工号并列网关与插件的私有记录，`TotalDiff = 网关总量 − 插件总量`（精确差额，可超出 int64 上下界）：正值提示插件漏报，负值提示多报。只出现在一侧的工号也返回，另一侧为零。
- 对账输入在分组前限定 `source IN ('gateway','plugin') AND is_probe=FALSE`：真实上报零 Token 的工号保留（两侧为零也是有效对账事实），区间内只有拨测记录的账号不出现。
- 拨测写账口径：`SourceGateway` / `BucketPrivate` / `IsProbe=true`，`user_account` 用可配置的系统监控账号占位值（如 `dept-prober`，非真实员工工号）；指纹取监控专用 Key 的 SHA-256 小写十六进制前 16 位。

为什么前置剔除而不是只在聚合里过滤：只过滤聚合时，拨测专用账号会以两侧全零出现在员工对账差额表里，制造不存在的对账对象。

## D5 审计事件与凭据拒绝

`sla_and_audit_events` 一行是一条 SLA 状态切换或审计事件：`event_kind` 由产生事件的轨道命名（熔断切换、降级、401、客户端网络异常、命令拦截等），存储层不写死清单；`from_state`/`to_state ∈ {HEALTHY, DEGRADED, HALF_OPEN}`；`detail` 为 JSONB；幂等范围绑定已认证的写入方身份（D7）：`(写入方身份, idempotency_key)` 唯一，重复返回 duplicate 不报错；写入方身份由服务端绑定（插件调用方即其工号，内部调用方为其服务账号），与事件涉及员工的 `user_account` 字段不混用。

`detail` 必须是 JSON 对象，并逐层拒绝凭据字段名（`authorization`、`api_key`、`apikey`、`access_token`、`accesstoken`、`password`，大小写不敏感）：对象与数组都递归遍历，任何层级命中即整条事件拒绝、不入库。请求头等结构化数据放进对象数组时同样被拦截。显式传入的 `detail: null`（含空白包裹）不是 JSON 对象：按 `detail` 字段返回 `400 invalid_record`，事件零入库；省略 `detail` 保留既有行为，落库为 SQL NULL。

凭据原值不进入账本、事件或日志；跨来源关联只靠不可逆短指纹。审计的价值在于可追溯，而不在于复现凭据。

字段名检查覆盖不了自由文本取值里的凭据（如 `detail.message` 携带上游错误原文）：自由文本的脱敏责任在事件产生方，上报前必须去除凭据并截断外部错误文本；存储层不承诺识别自由文本内容中的凭据。服务端日志不记录 `detail` 原文，只记录 `event_kind`、幂等键与拒绝原因。

## D6 遥测 HTTP 契约

| 入口 | 契约 |
|---|---|
| `POST /v1/telemetry/usage` | `records` 1–100 条；整批原子校验，任一条非法时整批拒绝，并按 D3 返回第一条非法记录的 `index/field/reason`；合法批次单事务幂等入库，返回 `accepted`/`duplicated` 计数 |
| `POST /v1/telemetry/event` | `records` 1–100 条事件；校验与拒绝规则同上，合法批次单事务幂等入库，返回同一计数结构。插件离线同样排队事件，事件入口不做单条口径 |

两个入口共同遵守：

- 字段 `snake_case`；两个入口拒绝各自报文中的未知字段。`POST /v1/telemetry/usage` 的 `records` 元素可选携带 `total_tokens`，携带时必须等于五项分量之和；事件报文没有 token 分量，携带 `total_tokens` 按未知字段拒绝。`stop_reason` 不入账本，两个入口都不接收。
- 在 1 MiB 请求体上限内，请求体必须是单个 JSON 对象：顶层非对象报文（`null`、数组、标量、空体）返回 `400 invalid_json` 且不触达写入层；顶层对象解码后必须已到 EOF，任何尾随内容（含多余闭合分隔符）返回 `400` 且不触达写入层。超过上限的请求一律 `413`，不因报文形状改判 `400`。
- 请求体上限 1 MiB，超限 `413`；字段非法 `400`（`invalid_record`/`invalid_json`/`empty_batch`/`batch_too_large`）；存储故障 `503`（`store_unavailable`），客户端可重传，幂等保证不双记账。
- 挂载方式为 `NewHandler(...).Register(mux)`，由装配轨道在 `cmd/server/` 装配；本契约不启动 HTTP Server。

客户端对错误的处理边界（插件队列契约）：

- `400 invalid_record`：唯一允许隔离记录的错误。客户端把返回 `index` 指出的那一条移入本地死信（落盘、计数、写日志，不再发送），其余记录照常重发。
- `400 invalid_json` / `empty_batch`：客户端自身缺陷，保留队列并告警，不得丢弃。
- `400 batch_too_large` 与 `413`：拆小批重发。
- `404`、`408`、`429`、`5xx`：保留并重试。

沿用 D3 的「只报第一条非法记录」规则：一次只死信一条，其余重发后若仍有非法记录，再按新的第一条处理。

整批拒绝让重传语义简单：合法批次要么整批确认、要么整批重发，不需要跟踪部分成功状态；只有被 `invalid_record` 明确判为永久无效的那一条进入死信。报文契约以 owner 裁定为准，插件轨道按 `approved` 定稿对齐并实现死信。

## D7 鉴权与身份绑定由装配层落实

遥测入口本身不实现鉴权机制，具体机制由接口接入设计定义（与路由根 ADR D3 对策略端点的处理一致）。但以下原则在本 ADR 写死，由装配层落实：

- `user_account`、`department` 不信任客户端自报值：插件调用方的 `user_account` 就是已认证的调用方本人，由服务端按其认证身份绑定；网关、拨测这类经授权的内部调用方，写入的是它们观测到的员工账号或拨测账号（服务端校验其内部调用方授权），不是内部服务自身的身份。
- 只有经授权的内部调用方可以写 `source='gateway'` 或设置 `is_probe`；插件调用方只能以 `source='plugin'` 上报，装配层拒绝其他调用方提交拨测标记或网关来源，避免私有用量误带 `is_probe` 制造虚假双源差额。
- 幂等键与插件轮次去重都绑定到记账行的 `user_account`（D2 的唯一范围），去重范围跟随这个账号：插件行即已认证调用方，内部调用方行即其观测到的员工或拨测账号；两个员工的相同键或相同会话轮次互不冲突。审计事件的幂等仍绑定已认证的写入方身份（D5）。
- 鉴权落地前，遥测入口不对外开放。

`company_billing_api` 与 `sso` 只预留枚举位与入库能力，实际对接协议、身份绑定与口径由后续 ADR 定义。

## 不变量

1. 同一 `user_account` 下，同一幂等键重传、同一插件轮次换键重传，都不重复记账；不同 `user_account` 的相同幂等键或会话轮次互不冲突。
2. 缺会话或轮次标识（含空串与纯空白）的插件行无法入库：存储校验与数据库约束同口径双层拦截。
3. 批内任一记录非法则整批零写入，错误带记录位置与字段；超出存储范围的值返回 `400` 而不是 `503`。
4. 批量逐条结果与实际插入行一致，包括两种唯一约束交叉命中、批内同键不同轮次的场景。
5. 私有计费只含 `gateway/private/非拨测`，公司计费只含 `plugin/company`；拨测入库但不计费、不参与对账。
6. `usage_missing` 与明确零 token 在库中可区分。
7. 凭据原值不进入账本、事件与日志；`detail` 任何层级（含数组）的凭据字段被拒绝且事件未入库；显式 `detail: null` 按 `detail` 字段拒绝且零入库，省略 `detail` 落库为 SQL NULL。
8. 遥测请求体是单个 JSON 对象；顶层非对象与尾随内容都被拒绝且不触达写入层。
9. 账本写入失败独立可观测，模型转发与策略发布不被阻塞。
10. 汇总与对账对任何合法记录累加都精确（可超出 int64 上下界），单一分组越界不影响其他分组。
11. 客户端只有收到 `400 invalid_record` 才允许把对应记录移入死信；`invalid_json`、`empty_batch`、`batch_too_large`、`413`、`404`、`408`、`429`、`5xx` 都不得丢弃记录。

## 为什么不是这些替代方案

| 替代方案 | 否决理由 |
|---|---|
| 逐条接受、部分成功 | 客户端需逐条跟踪状态并重发失败子集，重传语义复杂；整批拒绝 + 幂等让重发整批安全（D6） |
| 只按幂等键幂等 | 插件换键重传同一轮会双记账；轮次唯一约束 + 标识必填堵住该路径（D2） |
| 批量结果只按幂等键映射 | 两种唯一约束交叉命中时逐条结果标反，调用方误判入库状态（D2） |
| 拨测只在聚合 FILTER 剔除 | 只有拨测记录的账号以两侧全零进入对账表；前置剔除保留真实零上报工号（D4） |
| 汇总与差额用 int64 | 单条合法记录可达 BIGINT 上限，同组累加超出 int64 会让整次汇总与对账查询失败并丢掉其他正常分组；精确十进制类型承载累计值（D4） |
| 审计 detail 存凭据原值 | 凭据随 JSONB 持久化造成泄露面；不可逆指纹 + 字段名拒绝满足追溯需求（D5） |
| detail 只靠 map 解码判对象 | `json.Unmarshal` 把显式 `null` 无错解码成 nil map，后续校验全部通过并落库 JSONB null，违反对象契约；先按形状拒绝非对象（D5） |
| camelCase 报文 | 与 Go/SQL 的 snake_case 口径不一致（D6） |
| 事件入口单条上报 | 插件离线同样排队事件，单条入口迫使逐条请求与逐条确认；两入口统一 `records` 批量口径（D6，owner 裁定） |
| `total_tokens` 按四项之和核对 | 含推理 token 的模型 `total > 四项之和`，合法上报被 `400` 拒绝；第五项 `reasoning_tokens` 计入总量（D1） |
| `identity_source` 只有 `worker_id/sso` | 插件降级链的真实来源无法如实上报，未登录 W3 账号的使用不可审计；扩展枚举并保留来源标记（D1） |
| 客户端对所有 `400` 丢弃记录 | `invalid_json`/`empty_batch` 是客户端缺陷，丢弃会静默丢账；只有 `invalid_record` 指出的记录进死信（D6） |
| 账本契约并入路由根 ADR | owner 结论：路由只保留时序边界，账本另立根决策，避免一份 ADR 承担两个领域的评审 |

## 本决策未解决的问题

- `company_billing_api` 的实际对接协议与 `sso` 身份绑定：预留位已可入库，对接时另立 ADR。
- 账本保留期、归档与容量治理：v1 不承诺清理策略，由后续运维决策承接。
- CodeAgent 的输出 token 是否已包含推理 token：真机联调时确认（由插件接入轨道承接）；若已包含，插件上报前须扣除，避免与 `reasoning_tokens` 重复计。
- 装配层鉴权与来源限制的具体机制：由接口接入设计定义（D7）。
- 多实例部署协调：迁移执行器已用 advisory lock 串行，实例级协调由部署设计承接。

## 落地顺序

1. 迁移与存储层：`0001_token_usage_ledger`、`0002_sla_and_audit_events`、幂等写入、写库前校验、汇总与对账。迁移编号按 main 最新编号顺延（新仓库从 `0001` 起）。
2. 遥测入口：两个 Handler 与报文校验，与存储层同一实现 PR（dept-llm-gateway#1）。该 PR 按本 ADR 定稿修订（`reasoning_tokens`、`identity_source` 扩展、事件入口批量、身份范围去重）后才合并。
3. 装配与鉴权、插件 `telemetry.ts` 与 `prober` 接入按各自轨道推进，消费本 ADR 的接缝；插件按定稿对齐报文并实现 `invalid_record` 死信。

阶段 1、2 不改变路由行为；阶段 3 起遥测入口才对外可达，鉴权边界随装配生效。