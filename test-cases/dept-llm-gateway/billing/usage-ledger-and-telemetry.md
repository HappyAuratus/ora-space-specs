# 权威 Token 账本与遥测核心用例

决策依据为[账本与遥测根 ADR](../../../decisions/dept-llm-gateway/billing/0-usage-ledger-and-telemetry.md)。服务端实现 PR（`dept-llm-gateway#1`）相关义务暂为 `Missing`；插件客户端错误响应、本地容量裁剪、启动迁移保护与两条直接丢弃兜底路径的证据已按 `ora-space/codeagent-agent-ora-plugin` [`c99b153`](https://github.com/ora-space/codeagent-agent-ora-plugin/commit/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6) 如实登记为 `Covered` / `Partial`（账本 ADR 整体保持 `approved`）。

## Idempotent Writes Never Double Count Within An Authenticated Identity

风险是重传双记账、跨员工幂等键互相吞并，或批量逐条结果标反。预置已存在的插件轮次，向存储层重放同键、换键与跨工号的批次。

| 验证义务 | 证据 |
|---|---|
| 同一工号同一幂等键重传返回 duplicate，不产生第二行；同一工号同一 `(session_id, turn_id)` 换幂等键重传同样返回 duplicate。 | Missing |
| 两个不同工号使用相同幂等键、相同会话轮次分别写入，两行都插入，互不冲突。 | Missing |
| 批内两种唯一约束交叉命中（换键重传旧轮次 + 同键新轮次）时，逐条结果按实际插入行的完整身份（工号 + 幂等键 + 来源 + 会话 + 轮次）映射，不把重传标成 inserted、新轮次标成 duplicate；批内同身份重复只有第一条算插入。 | Missing |
| 写入失败原样返回错误，存储层不吞错、不无限重试；账本写入失败不阻塞模型转发与策略发布。 | Missing |

依据 D2、不变量 1、4、9。

## Plugin Turn Identifiers Reject Empty And Whitespace Only Values

风险是缺轮次标识的插件行绕过轮次唯一约束，换键重传双记账；或两层空白口径不一致放行纯空白标识。对每个列出的空白码点分别构造仅含该码点的 `session_id` 或 `turn_id`。

| 验证义务 | 证据 |
|---|---|
| 缺失、空串与纯空白的 `session_id`/`turn_id` 插件行被存储校验按字段拒绝；绕过存储校验直接写库时，数据库 `CHECK` 约束以同口径拒绝。 | Missing |
| 对 ASCII 空白、U+0085、U+00A0、U+1680、U+2000–U+200A、U+2028、U+2029、U+202F、U+205F、U+3000 的每个码点，仅含该码点的标识在存储校验与数据库约束两层都被拒绝（数据库运行于 `LC_CTYPE=C` 也不放行）。 | Missing |
| `(user_account, session_id, turn_id)` 部分唯一索引覆盖全部插件行。 | Missing |

依据 D2、不变量 2。

## Invalid Records Reject The Whole Batch Before SQL

风险是超范围值到 SQL 才失败，整批被报成可重试的 `503`，客户端无限重传永远无法入库的批次。构造超出存储范围与违反字段契约的记录混入合法批次。

| 验证义务 | 证据 |
|---|---|
| 五项分量非负且总和不超过 `BIGINT` 上界；`ttft_ms`/`duration_ms` 超出 `[0, 2147483647]`、`http_status` 超出 100–599（0 除外）、指纹不匹配 `^[0-9a-f]{8,64}$` 的记录在写库前被拒绝。 | Missing |
| 任一条非法时整批零写入，错误只定位第一条非法记录的 `index/field/reason`；HTTP 层返回 `400` 而不是 `503`。数据库故障才映射为可重试的 `503`。 | Missing |
| `usage_missing=true` 的记录五项分量必须为零，否则拒绝；`usage_missing` 与明确零 token 在库中可区分。 | Missing |

依据 D1、D3、不变量 3、6。

## Billing Scopes Are Fixed And Probe Free

风险是拨测或插件私有记录混入计费，或调用方自带口径造成两套汇总分叉。预置网关私有、插件公司、插件私有与拨测记录，调用存储层汇总与对账。

| 验证义务 | 证据 |
|---|---|
| 私有计费只含 `source='gateway' AND provider_bucket='private' AND is_probe=FALSE`；公司计费只含 `source='plugin' AND provider_bucket='company'`；插件私有记录不进计费，只用于对账。口径由存储层固定，调用方不能自带口径。 | Missing |
| 对账输入在分组前限定 `source IN ('gateway','plugin') AND is_probe=FALSE`：真实上报零 token 的工号两侧为零仍出现在差额表；区间内只有拨测记录的账号不出现。只出现在一侧的工号也返回，另一侧为零。 | Missing |
| `identity_source` 非 `worker_id` 的行保留来源标记，汇总仍按 `user_account` 分组。 | Missing |

依据 D1、D4、不变量 5。

## Aggregation And Reconciliation Stay Exact Beyond Int64

风险是同组合法记录累加超出 int64 让整次查询失败或丢掉其他分组。预置单条接近 `BIGINT` 上限的记录与正常分组，调用汇总与 `ReconcilePrivateUsage`。

| 验证义务 | 证据 |
|---|---|
| 汇总区间左闭右开 `[From, To)`，两端必填；按 `user_account`、`department` 分组输出五项分量、总量与记账条数，另按 `user_account × model_id`、`department × model_id` 输出分模型报表。 | Missing |
| 五项分量、总量与 `TotalDiff` 用精确十进制类型承载，累加可超出 int64 上下界不截断；单一分组越界不让整次查询失败或丢掉其他正常分组。 | Missing |

依据 D4、不变量 10。

## Audit Events Reject Credential Fields And Non Object Detail

风险是凭据随 JSONB 持久化造成泄露面，或显式 `null` 绕过对象契约。构造各层级（含数组内对象）携带凭据字段名的事件与形状非法的 `detail`。

| 验证义务 | 证据 |
|---|---|
| `detail` 任何层级命中凭据字段名（大小写不敏感）即整条事件拒绝、零入库；请求头等结构化数据放进对象数组同样被拦截。 | Missing |
| 显式 `detail: null`（含空白包裹）按 `detail` 字段返回 `400 invalid_record`、零入库；省略 `detail` 落库为 SQL NULL。 | Missing |
| 事件幂等范围为 `(写入方身份, idempotency_key)`，写入方身份由服务端绑定；重复返回 duplicate 不报错，不同写入方的相同键互不冲突。 | Missing |
| 服务端日志不记录 `detail` 原文，只记录 `event_kind`、幂等键与拒绝原因。自由文本（如 `detail.message`）的脱敏由事件产生方在上报前完成。 | Missing |

依据 D5、D7、不变量 7。

## Telemetry Endpoints Enforce The Batch JSON Contract

风险是非法报文触达写入层、两入口口径分叉，或超限与格式非法的返回码随实现顺序漂移。向两个入口投放边界报文。

| 验证义务 | 证据 |
|---|---|
| 两个入口都接收 `records` 1–100 条；整批原子校验，任一条非法整批拒绝并按 D3 返回第一条非法记录的 `index/field/reason`；合法批次单事务幂等入库，返回 `accepted`/`duplicated` 计数。空批返回 `empty_batch`，超 100 条返回 `batch_too_large`。 | Missing |
| 字段 `snake_case`，两个入口拒绝各自报文中的未知字段；用量记录可选 `total_tokens` 且必须等于五项分量之和，事件携带 `total_tokens` 或任一入口携带 `stop_reason` 按未知字段拒绝。 | Missing |
| 1 MiB 上限内请求体必须是单个 JSON 对象：顶层非对象（`null`、数组、标量、空体）返回 `400 invalid_json`，尾随内容返回 `400`，都不触达写入层；超过 1 MiB 一律 `413`，不因报文形状改判 `400`。 | Missing |
| 存储故障返回 `503 store_unavailable`，客户端重传不双记账。 | Missing |

依据 D6、不变量 8。

## Clients Dead Letter Only Invalid Records And Local Capacity Overflows

风险是客户端把可修复错误当永久失败丢弃记录造成静默丢账、把永久非法记录无限重传，或在长时间离线触发本地容量裁剪时让常规事件/迁移审计把可计费用量挤入死信。以插件队列对照各类服务端响应与本地超限场景。

| 验证义务 | 证据 |
|---|---|
| 服务端错误响应中只有 `400 invalid_record` 允许隔离记录：`index` 指出的那一条移入本地死信（落盘、计数、写日志，不再发送），其余记录照常重发；重发后再收到 `invalid_record` 时按新的第一条处理。 | Covered：[`按 index 隔离、落盘、计数、告警并重发余下记录`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2044)、[`连续收到拒绝时逐条隔离`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2429) |
| `invalid_json`/`empty_batch` 保留队列并告警，不丢弃；`batch_too_large` 与 `413` 拆小批重发；`404`、`408`、`429`、`5xx` 保留并重试。 | Covered：[`invalid_json` 与 `empty_batch` 告警、保留并重发](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2545)、[`batch_too_large` 与 `413` 拆批并完整投递](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2609)、[`404`、`408`、`429`、`500`、`503` 落盘保留并在恢复后重发](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1996) |
| 待发队列总容量超限时，按「用量记录 → 其他常规事件 → 旧队列迁移审计」三趟从高到低分配预算（每趟从新到旧保留、从旧到新移入本地死信），低优先级记录可使用高优先级保留后剩下的容量。 | Covered：[`迁移审计和常规事件先于用量淘汰`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1362)、[`按队列顺序写入死信并保留较新的用量`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1429)、[`较旧用量放不下时，迁移审计仍可使用剩余容量`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1782) |
| 单条自身超过本地容量上限的记录无论属于哪一类均单独移入本地死信，不截断同类更旧且可容纳的记录。恰好等于上限的单条记录仍可入队和重载。 | Partial：直接验证了[`超限用量`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1429)、[`超限常规事件`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1872)与[`恰好等于上限`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1282)，未直接验证单条超限的迁移审计。 |
| 死信文件已满时，允许直接丢弃本应移入死信的记录，不再追加写入死信文件，但必须计数、记日志。 | Covered：[`死信文件满后保留原内容并对丢弃项计数、告警`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2488) |
| 死信路径不可写且待发队列超过 `2 × maxQueueBytes` 硬上限时，允许直接丢弃超限记录并计数、记日志，按「旧队列迁移审计 → 其他常规事件 → 用量记录」三趟淘汰（每趟从旧到新），单条自身超过硬上限则单独淘汰。 | Partial：直接验证了[`硬上限与恢复时汇报累计丢弃数`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2238)、[`迁移审计和常规事件先于用量淘汰`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2357)以及[`单条超过硬上限时不淘汰同类较旧记录`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2401)，未直接验证多条用量合计超限时从旧到新淘汰。 |
| 启动时加载旧队列，其容量原本未超过上限，但迁移审计使队列临时超限。迁移和裁剪完成后，原本在容量上限内的可计费用量仍留在待发队列，不进入本地死信。 | Covered：`codeagent-agent-ora-plugin` [`c99b153`](https://github.com/ora-space/codeagent-agent-ora-plugin/commit/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6) `tests/telemetry_test.ts` 的 [`telemetry replays both legacy records when migration expands a full queue`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1051)、[`legacy queue: second startup replays billable usage and migrated audit after going offline`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1537) |

依据 D6、不变量 11。

## Telemetry Identity Is Server Bound And Restricted By Caller

风险是客户端自报他人工号、插件误带 `is_probe` 制造虚假双源差额，或鉴权未落地时入口对外可达。在装配层以不同调用方身份调用遥测入口。

| 验证义务 | 证据 |
|---|---|
| 插件调用方的 `user_account`、`department` 由服务端按其已认证身份绑定；经授权的内部调用方（网关、拨测）写入其观测到的员工账号或拨测账号，去重范围跟随这个 `user_account`；客户端自报值不被信任。 | Missing |
| 只有经授权的内部调用方可以写 `source='gateway'` 或设置 `is_probe`；插件调用方只能以 `source='plugin'` 上报，其他来源或拨测标记被装配层拒绝。 | Missing |
| 鉴权落地前，遥测入口不对外开放。 | Missing |

依据 D7。