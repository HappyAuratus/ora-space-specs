---
status: proposed
---

# 权威 Token 账本双源幂等记账，遥测接收整批原子校验

部门服务端以 PostgreSQL 为权威 Token 账本：网关按单次请求记私有模型用量，插件按会话轮次差分记公司模型用量，两个来源互不覆盖；写入按幂等键与插件轮次双重幂等，重传绝不重复记账；计费汇总与私有双源对账由存储层提供；两个遥测 HTTP 入口接收用量批次与审计事件，整批原子校验、非法整批拒绝。

本根 ADR 为 `proposed`，定义 `ora-space/dept-llm-gateway` 的 `internal/store/` 与 `internal/telemetry/` 契约。路由与 SLA 由[路由根 ADR](../routing/0-streaming-proxy-and-sla-routing.md) 承担，本 ADR 只继承其「账本写入不阻塞转发与策略发布」的时序边界，不重复路由决策。鉴权、身份绑定与调用方允许的来源由装配层落实（D7）。账本为新仓库新表，不承担既有数据迁移义务；`company_billing_api` 与 `sso` 是预留扩展位，不是当前承诺。

消费方：网关与熔断状态机（`UsageLedgerWriter`、`EventWriter`）、插件 `telemetry.ts` 与主动拨测 `prober`（`/v1/telemetry/*` 与 `is_probe` 写账）。报文契约已由插件轨道在 circus#1791 确认接受。

## D1 双源账本与计费口径

`token_usage_ledger` 一行是一次用量记账：

| 字段组 | 契约 |
|---|---|
| 来源 | `source ∈ {gateway, plugin, company_billing_api}`；`provider_bucket ∈ {private, company}`；`identity_source ∈ {worker_id, sso}`，缺省 `worker_id` |
| 身份 | `user_account`（工号，必填）、`department`；插件记录另必须携带 `session_id` 与 `turn_id`（D2） |
| 用量 | `input / output / cached_read / cached_write` 四项非负分量；`total_tokens` 由四项生成，调用方不传总量，携带总量时必须一致 |
| 事实区分 | `usage_missing=true` 表示未观测到 usage，此时四项必须为零；与上游明确报告零 token 是两条不同事实 |
| 观测 | `is_probe`、`http_status`、`ttft_ms`、`duration_ms`；后三者取 0 表示未测量，落库 NULL |
| 凭据 | 只存 `credential_fingerprint`（不可逆短指纹，D5），任何接口不接收 `Authorization` 原值 |
| 时间 | `occurred_at` 必填；`recorded_at` 由数据库生成 |

计费口径固定为：

- 私有模型：`source='gateway' AND provider_bucket='private' AND is_probe=FALSE`。
- 公司模型：`source='plugin' AND provider_bucket='company'`。

网关是私有模型的权威观测点，插件差分是公司模型的记账来源；插件上报的私有记录不进计费，只用于双源对账（D4）。拨测流量不是员工用量，入库但计费剔除。口径写死在存储层，调用方不能自带口径，避免两套汇总静默分叉。

## D2 幂等写入与插件轮次契约

- `idempotency_key` 全表唯一，长度 ≤200。写入用不带冲突目标的 `ON CONFLICT DO NOTHING`：幂等键与插件轮次两种唯一约束命中都算重复，重复不是错误。
- 插件记录（`source='plugin'`）必须携带非空且非纯空白的 `session_id` 与 `turn_id`（空串与纯空白同样拒绝）：存储校验按字段拒绝，数据库 `CHECK` 约束以同口径兜底。空白集合两层一致，固定为 Go `unicode.IsSpace` 的码点（ASCII 空白、U+0085、U+00A0、U+1680、U+2000–U+200A、U+2028、U+2029、U+202F、U+205F、U+3000），数据库约束显式列出码点、不依赖库的 locale（`\S` 与 `[[:space:]]` 在 `LC_CTYPE=C` 下不把 U+00A0、U+3000 当作空白），回归用例对全部码点逐个断言两层结论一致。`(session_id, turn_id)` 部分唯一索引覆盖全部插件行，同一轮换了幂等键重传也不重复记账。
- 批量写入是单条 INSERT 的原子操作。逐条结果按实际插入行的完整身份（幂等键 + 来源 + 会话 + 轮次）映射回入参位置；同一身份在批内重复时只有第一条算插入。
- 写入失败原样返回错误给调用方观测，存储层不吞错、不无限重试；账本写入及其失败处理不得阻塞模型转发或路由策略发布（继承路由根 ADR D1）。

为什么轮次标识必填：缺标识的插件行不受轮次唯一约束保护，上报端换键重传就能同一轮记账两次。为什么结果按完整身份映射：批内两种唯一约束交叉命中时，只按幂等键匹配会把结果标反——

| 批内输入（已存在轮次 `(s, t1)`） | 实际行为 | 逐条结果 |
|---|---|---|
| ① 插件 `(key=K, s, t1)` 换键重传 | 轮次约束跳过 | `duplicate` |
| ② 插件 `(key=K, s, t2)` 新轮次 | 真正插入 | `inserted` |

只按幂等键匹配会把 ① 标成 `inserted`、② 标成 `duplicate`。

## D3 写库前校验与存储范围

记录在写库前完成全部字段校验，数据库无法存储的值不得到达 SQL：

- 四项分量非负，且总和不超过 `BIGINT` 上界；`ttft_ms`、`duration_ms` 在 `[0, 2147483647]`（`INTEGER`）内。
- `http_status` 为 100–599，或 0 表示未测量；`credential_fingerprint` 匹配 `^[0-9a-f]{8,64}$`。
- 枚举、必填项与长度按 D1、D2；`usage_missing` 与分量的一致性按 D1。

任一记录非法时整批拒绝、零写入，错误定位第一条非法记录的位置与字段（`record <i>: <field>: <reason>`）。HTTP 层把字段校验失败映射为带 `records[].index/field/reason` 的 `400`；数据库故障映射为可重试的 `503`。

为什么必须在写库前拦截：超范围值到 SQL 才失败时，整批被报成 `503`，客户端会反复重传同一份永远无法入库的批次；按字段拒绝让上报端能修正数据而不是无限重试。

## D4 汇总与私有双源对账

- 汇总区间左闭右开 `[From, To)`，两端必填；按 `user_account`、`department` 分别分组，输出四项分量、总量与记账条数。
- 汇总的四项分量、总量与对账差额用可超出 int64 的精确十进制类型（`TokenCount`）承载：单条记录可达 `BIGINT` 上限，同组合法记录累加会超出 int64；`SUM(bigint)` 的 numeric 结果按精确十进制读回，不截断到 int64，单一分组越界不会让整次查询失败或丢掉其他正常分组。
- `ReconcilePrivateUsage` 按工号并列网关与插件的私有记录，`TotalDiff = 网关总量 − 插件总量`（精确差额，可超出 int64 上下界）：正值提示插件漏报，负值提示多报。只出现在一侧的工号也返回，另一侧为零。
- 对账输入在分组前限定 `source IN ('gateway','plugin') AND is_probe=FALSE`：真实上报零 Token 的工号保留（两侧为零也是有效对账事实），区间内只有拨测记录的账号不出现。
- 拨测写账口径：`SourceGateway` / `BucketPrivate` / `IsProbe=true`，`user_account` 用可配置的系统监控账号占位值（如 `dept-prober`，非真实员工工号）；指纹取监控专用 Key 的 SHA-256 小写十六进制前 16 位。

为什么前置剔除而不是只在聚合里过滤：只过滤聚合时，拨测专用账号会以两侧全零出现在员工对账差额表里，制造不存在的对账对象。

## D5 审计事件与凭据拒绝

`sla_and_audit_events` 一行是一条 SLA 状态切换或审计事件：`event_kind` 由产生事件的轨道命名（熔断切换、降级、401、客户端网络异常、命令拦截等），存储层不写死清单；`from_state`/`to_state ∈ {HEALTHY, DEGRADED, HALF_OPEN}`；`detail` 为 JSONB；按 `idempotency_key` 幂等，重复返回 duplicate 不报错。

`detail` 必须是 JSON 对象，并逐层拒绝凭据字段名（`authorization`、`api_key`、`apikey`、`access_token`、`accesstoken`、`password`，大小写不敏感）：对象与数组都递归遍历，任何层级命中即整条事件拒绝、不入库。请求头等结构化数据放进对象数组时同样被拦截。显式传入的 `detail: null`（含空白包裹）不是 JSON 对象：按 `detail` 字段返回 `400 invalid_record`，事件零入库；省略 `detail` 保留既有行为，落库为 SQL NULL。

凭据原值不进入账本、事件或日志；跨来源关联只靠不可逆短指纹。审计的价值在于可追溯，而不在于复现凭据。

## D6 遥测 HTTP 契约

| 入口 | 契约 |
|---|---|
| `POST /v1/telemetry/usage` | `records` 1–100 条；整批原子校验，非法整批拒绝并返回逐条 `index/field/reason`；合法批次单事务幂等入库，返回 `accepted`/`duplicated` 计数 |
| `POST /v1/telemetry/event` | 单条事件幂等入库，返回同一计数结构 |

两个入口共同遵守：

- 字段 `snake_case`；拒绝未知字段；`total_tokens` 可选，携带时必须等于四项分量之和。
- 请求体必须是单个 JSON 对象：顶层非对象报文（`null`、数组、标量、空体）返回 `400 invalid_json` 且不触达写入层；顶层对象解码后必须已到 EOF，任何尾随内容（含多余闭合分隔符）返回 `400` 且不触达写入层。
- 请求体上限 1 MiB，超限 `413`；字段非法 `400`（`invalid_record`/`invalid_json`/`empty_batch`/`batch_too_large`）；存储故障 `503`（`store_unavailable`），客户端可重传，幂等保证不双记账。
- 挂载方式为 `NewHandler(...).Register(mux)`，由装配轨道在 `cmd/server/` 装配；本契约不启动 HTTP Server。

整批拒绝让客户端重传语义简单：队列要么整批确认、要么整批重发，不需要逐条跟踪部分成功状态。该取舍已由插件轨道确认接受。

## D7 鉴权与身份绑定由装配层落实

遥测入口本身不做鉴权。装配层必须按调用方限制允许的写入来源，并把 `user_account`、`department` 绑定到已认证身份：插件调用方只能以 `source='plugin'` 上报自己的工号，不能写入网关私有计费口径或他人工号；网关与拨测的写入来源同理受限。身份要求的具体机制由接口接入设计定义（与路由根 ADR D3 对策略端点的处理一致）。

`company_billing_api` 与 `sso` 只预留枚举位与入库能力，实际对接协议、身份绑定与口径由后续 ADR 定义。

## 不变量

1. 同一幂等键重传、同一插件轮次换键重传，都不重复记账。
2. 缺会话或轮次标识（含空串与纯空白）的插件行无法入库：存储校验与数据库约束同口径双层拦截。
3. 批内任一记录非法则整批零写入，错误带记录位置与字段；超出存储范围的值返回 `400` 而不是 `503`。
4. 批量逐条结果与实际插入行一致，包括两种唯一约束交叉命中、批内同键不同轮次的场景。
5. 私有计费只含 `gateway/private/非拨测`，公司计费只含 `plugin/company`；拨测入库但不计费、不参与对账。
6. `usage_missing` 与明确零 token 在库中可区分。
7. 凭据原值不进入账本、事件与日志；`detail` 任何层级（含数组）的凭据字段被拒绝且事件未入库；显式 `detail: null` 按 `detail` 字段拒绝且零入库，省略 `detail` 落库为 SQL NULL。
8. 遥测请求体是单个 JSON 对象；顶层非对象与尾随内容都被拒绝且不触达写入层。
9. 账本写入失败独立可观测，模型转发与策略发布不被阻塞。
10. 汇总与对账对任何合法记录累加都精确（可超出 int64 上下界），单一分组越界不影响其他分组。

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
| camelCase 报文 | 与 Go/SQL 的 snake_case 口径不一致，插件侧已确认按 snake_case 生成（D6） |
| 账本契约并入路由根 ADR | owner 结论（circus#1791）：路由只保留时序边界，账本另立根决策，避免一份 ADR 承担两个领域的评审 |

## 本决策未解决的问题

- `company_billing_api` 的实际对接协议与 `sso` 身份绑定：预留位已可入库，对接时另立 ADR。
- 账本保留期、归档与容量治理：v1 不承诺清理策略，由后续运维决策承接。
- 装配层鉴权与来源限制的具体机制：由接口接入设计定义（D7）。
- 多实例部署协调：迁移执行器已用 advisory lock 串行，实例级协调由部署设计承接。

## 落地顺序

1. 迁移与存储层：`0001_token_usage_ledger`、`0002_sla_and_audit_events`、幂等写入、写库前校验、汇总与对账。迁移编号按 main 最新编号顺延（新仓库从 `0001` 起）。
2. 遥测入口：两个 Handler 与报文校验，与存储层同一实现 PR（dept-llm-gateway#1，运行 circus#1791）。该 PR 在本 ADR 到 `approved` 之前不合并。
3. 装配与鉴权（circus#1772 线）、插件 `telemetry.ts` 与 `prober` 接入（circus#1770 线）按各自轨道推进，消费本 ADR 的接缝。

阶段 1、2 不改变路由行为；阶段 3 起遥测入口才对外可达，鉴权边界随装配生效。