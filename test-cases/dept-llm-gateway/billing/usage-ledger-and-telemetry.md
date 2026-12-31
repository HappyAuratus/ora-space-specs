# 权威 Token 账本与遥测核心用例

决策依据为[账本与遥测根 ADR](../../../decisions/dept-llm-gateway/billing/0-usage-ledger-and-telemetry.md)和[私有用量持久化决策](../../../decisions/dept-llm-gateway/billing/20261214-durable-private-usage.md)。各项证据链接固定到验证过的提交。生产入口证书签发、用户身份供应与真实终端联调由接入验收承接。

## Idempotent Writes Never Double Count Within An Authenticated Identity

风险是重传双记账、跨员工幂等键互相吞并，或批量逐条结果标反。预置已存在的插件轮次，向存储层重放同键、换键与跨工号的批次。

| 验证义务 | 证据 |
|---|---|
| 同一工号同一幂等键重传返回 duplicate，不产生第二行；同一工号同一 `(session_id, turn_id)` 换幂等键重传同样返回 duplicate。 | Covered：[`TestRecordUsageIsIdempotentByKey`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L70)、[`TestPluginTurnIsIdempotentAcrossKeys`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L89) |
| 两个不同工号使用相同幂等键、相同会话轮次分别写入，两行都插入，互不冲突。 | Covered：[`TestIdempotencyIsScopedToUserAccount`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L121) |
| 批内两种唯一约束交叉命中（换键重传旧轮次 + 同键新轮次）时，逐条结果按实际插入行的完整身份（工号 + 幂等键 + 来源 + 会话 + 轮次）映射，不把重传标成 inserted、新轮次标成 duplicate；批内同身份重复只有第一条算插入。 | Covered：[`TestBatchCrossConstraintOutcomes`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L299)、[`TestBatchReportsPerRecordOutcome`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L159) |
| 内部事件队列饱和时，事件丢弃与私有满槽拒绝分别计数，策略仍可读取。 | Covered · [事件队列满、私有满槽及管理口分类](https://github.com/ora-space/dept-llm-gateway/blob/bd66b203e7c4d9091aa87c6891955126d99d099e/cmd/gateway/accounting_test.go#L263)。 |
| 存储层向调用方返回写入错误，私有用量临时失败按原键重试。 | Partial · [断库与积压恢复、逐笔对账及失败计数](https://github.com/ora-space/dept-llm-gateway/blob/bd66b203e7c4d9091aa87c6891955126d99d099e/cmd/gateway/accounting_gap_test.go#L57)。缺真实事件写入错误与日志的组合断言。 |
| 管理口在服务期间分类累计写入失败和事件丢弃，未登记的组合归入固定类别。 | Covered · [管理口分类及累计值](https://github.com/ora-space/dept-llm-gateway/blob/bd66b203e7c4d9091aa87c6891955126d99d099e/cmd/gateway/accounting_integration_test.go#L91)、[未登记组合的零值和归并](https://github.com/ora-space/dept-llm-gateway/blob/bd66b203e7c4d9091aa87c6891955126d99d099e/internal/metrics/metrics_test.go#L111)。 |
| 同一类别的前四次失败只在第 1、2、4 次记录累计值。 | Covered · [队列关闭后四次拒绝与三条日志](https://github.com/ora-space/dept-llm-gateway/blob/bd66b203e7c4d9091aa87c6891955126d99d099e/cmd/gateway/accounting_integration_test.go#L91)。 |
| 内部事件队列与私有槽位均满时，拨测用量仍独立直写。 | Partial · [直接调用拨测存储适配器](https://github.com/ora-space/dept-llm-gateway/blob/bd66b203e7c4d9091aa87c6891955126d99d099e/cmd/gateway/accounting_test.go#L263)。未从实际拨测器触发完整链路。 |
| 内部事件队列饱和或写入失败后不自动补写，关停排空 5 秒后取消剩余工作并等待工作协程退出。 | Missing · 缺事件写入失败后不补写、五秒到期取消及等待退出顺序的直接断言。 |

依据根 ADR D2、不变量 1、4、9 及[私有用量持久化决策](../../../decisions/dept-llm-gateway/billing/20261214-durable-private-usage.md)。

## Private Requests Reserve Capacity Before Forwarding

风险是上游已经消费而网关没有空间记账。启用账本和可信入口，在可写、槽满、磁盘故障及持久化重试期间分别发起私有请求，记录上游调用数及本地同步顺序。

| 验证义务 | 证据 |
|---|---|
| 预写并同步预留成功才允许转发。槽满或预写失败返回 503 `private_usage_capacity_unavailable`，上游调用数为零，拒绝按原因累计。 | Partial · [预留耗尽前端拒绝与其他入口隔离](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_test.go#L82)、[持久化失败闸门及拒绝计数](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L238)。未直接验证预写同步先于上游首字节和预写失败时上游零调用。 |
| 在途与待确认记录均计入占用率。放弃空预留释放槽位，关停时拒绝预留。拨测、策略查询及遥测不占私有槽位。 | Partial · [空预留与停止准入](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L198)、[预留耗尽前端拒绝与其他入口隔离](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_test.go#L82)、[持久化失败闸门及拒绝计数](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L238)。[满槽时直接调用拨测存储适配器](https://github.com/ora-space/dept-llm-gateway/blob/bd66b203e7c4d9091aa87c6891955126d99d099e/cmd/gateway/accounting_test.go#L263)，缺从实际拨测器触发的组合断言。 |
| 结束或中断时先同步已观测的计费字段，未观测与显式零用量可区分。完成写入失败时保留预留、暂停新请求，存储恢复后放行。 | Partial · [断库与积压逐笔恢复、对账和重放](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/accounting_gap_test.go#L56)、[持久化失败闸门及拒绝计数](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L238)、[全零清理、满额回放与损坏隔离](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L33)。缺中断流的同步顺序和明确零用量的对照。 |

依据[私有用量持久化决策](../../../decisions/dept-llm-gateway/billing/20261214-durable-private-usage.md) D1、D2，不变量 1、3。

## Private Replays Confirm Original Billing Facts

风险是提交确认丢失导致重复收费，或插件占键导致错误清理。让数据库中断、写入积压或确认丢失，恢复并重启，分别预置匹配与冲突行。

| 验证义务 | 证据 |
|---|---|
| 逐笔恢复原工号、请求 ID、幂等键、发生时间、部门、模型、五项用量及缺失标记。重启不回放指纹、状态码和时延。 | Partial · [重启保留计费事实并排除非计费观测](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_test.go#L24)、[全零清理、满额回放与损坏隔离](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L33)、[断库与积压逐笔恢复、对账和重放](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/accounting_gap_test.go#L56)。缺同一次重启对五项非零分量及全部时延字段的直接核对。 |
| 只在插入成功或同键网关非拨测私有行的全部计费事实一致时清理。查证读取失败保留重试，不得误隔离、删除或改键。 | Covered · [提交后失去确认的重启判重](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_test.go#L113)、[跨来源及计费字段冲突保留原件](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L308)、[查证读取失败保留原件并重试](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_fault_test.go#L167)。 |
| 插件占键、拨测占键或任何计费事实不一致时保留隔离原件并告警。私有插件行仅对账，重放不重复计费。 | Covered · [跨来源及计费字段冲突保留原件](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L308)、[两条隔离路径的失败、恢复及告警](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_fault_test.go#L93)、[断库与积压逐笔恢复、对账和重放](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/accounting_gap_test.go#L56)。 |

依据[私有用量持久化决策](../../../decisions/dept-llm-gateway/billing/20261214-durable-private-usage.md) D2、D4，不变量 2、3、6。

## Quarantine Preserves Evidence And Distinguishes Storage Failures

风险是坏记录长期占槽或读盘失败被误当作坏数据。混合合法行、撕裂文件、缺字段和总量溢出的记录，分别在恢复和运行时注入 I/O 与隔离失败。

| 验证义务 | 证据 |
|---|---|
| 状态码或时延越界记为未测量。永久非法或损坏记录按原文件名隔离成功后释放容量并继续处理其他行。 | Covered · [越界观测和溢出隔离](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L167)、[真实上游 HTTP 600 与单槽复用](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/accounting_gap_test.go#L232)、[全零清理、满额回放与损坏隔离](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L33)。 |
| 仅成功隔离发出 critical 日志并按原因计数。恢复结束有隔离文件则告警，提醒不重复计数。 | Covered · [两条隔离路径的失败、恢复及告警](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_fault_test.go#L93)、[本次恢复新增隔离件仅提醒一次](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_test.go#L166)、[全零清理、满额回放与损坏隔离](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L33)。 |
| 恢复读盘或隔离失败时拒绝启动并保留原件。运行时隔离失败保留槽位、暂停新私有请求并采样记录重试失败，临时读错不隔离。 | Partial · [恢复读取与隔离权限失败](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_fault_test.go#L30)、[两条隔离路径的失败、恢复及告警](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_fault_test.go#L93)、[写库读错与损坏分类](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_fault_test.go#L251)。缺长时间连续失败时日志采样频次及写库读到坏记录后隔离又失败的直接断言。 |
| 运行中隔离失败时，执行隔离的写库协程暂停消费后续记录。隔离成功后，该协程恢复处理。 | Missing · 现有用例验证了新请求被拒绝和恢复后释放槽位，尚未直接验证同一协程处理后续记录的顺序。 |

依据[私有用量持久化决策](../../../decisions/dept-llm-gateway/billing/20261214-durable-private-usage.md) D3、D4，不变量 4。

## Event Queue Drops Only New Events Under Pressure

风险是把事件丢弃策略误用于私有用量，或关停后继续写库。暂停事件写入，填满等待队列，再提交可区别的新事件和一笔私有用量，触发关停。

| 验证义务 | 证据 |
|---|---|
| 只丢弃新事件并计数，不淘汰已等待的事件。事件写入失败记日志且不自动补写，私有用量仍按原键恢复。 | Partial · [事件丢弃分类及私有准入](https://github.com/ora-space/dept-llm-gateway/blob/bd66b203e7c4d9091aa87c6891955126d99d099e/cmd/gateway/accounting_test.go#L263)、[断库与积压逐笔恢复、对账和重放](https://github.com/ora-space/dept-llm-gateway/blob/bd66b203e7c4d9091aa87c6891955126d99d099e/cmd/gateway/accounting_gap_test.go#L57)。未验证事件新旧顺序及失败事件不再重试。 |
| 关停共用 5 秒排空期限，到期取消事件写入并等待协程退出，私有未确认文件仍留在卷上。 | Partial · [关停保留未确认原件](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_fault_test.go#L293)、[提交后失去确认的重启判重](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_test.go#L113)。未验证事件与用量共用五秒期限及事件协程退出顺序。 |

依据[私有用量持久化决策](../../../decisions/dept-llm-gateway/billing/20261214-durable-private-usage.md) D2、不变量 5 及计费根 ADR D2。

## Volume And Backlog Gate Ledger Startup

风险是挂载丢失后在空目录接流量或恢复时阻塞。预先设置独占持久卷，分别移除标记、并发打开、预置全零预留及恰满或超额的待写记录。

| 验证义务 | 证据 |
|---|---|
| 配置或挂载标记缺失、卷被占用时拒绝启动。不得自动创建缺失的卷父目录。 | Partial · [配置及可信入口](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/run_test.go#L74)、[卷标记和缺失父目录](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L288)、[同卷互斥](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_test.go#L24)。缺卷被占用时整个网关退出的直接断言。数据库初始化见下方冷启动用例。 |
| 只回放本实例卷。清除全零预留且不计入积压。有效积压等于容量可启动，超过容量明确失败并保留原件，不得挂死。 | Partial · [全零清理、满额回放与损坏隔离](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L33)、[超额启动失败并保留积压](https://github.com/ora-space/dept-llm-gateway/blob/e0aa52e9aaad72294785dee0a90771d2bdfea7aa/cmd/gateway/spool_recovery_test.go#L133)。缺多实例独立卷之间的回放隔离断言。 |
| 满载恢复耗时与至少 24 小时正常请求量在目标卷上验证，缩容和回滚前确认占用率为零并核查隔离目录。 | Missing · 目标持久卷上的真实日请求量、满载恢复时长及缩容回滚演练尚无直接证据。 |

依据[私有用量持久化决策](../../../decisions/dept-llm-gateway/billing/20261214-durable-private-usage.md) D2、D5，不变量 1、3。

## Plugin Turn Identifiers Reject Empty And Whitespace Only Values

风险是缺轮次标识的插件行绕过轮次唯一约束，换键重传双记账；或两层空白口径不一致放行纯空白标识。对每个列出的空白码点分别构造仅含该码点的 `session_id` 或 `turn_id`。

| 验证义务 | 证据 |
|---|---|
| 缺失、空串与纯空白的 `session_id`/`turn_id` 插件行被存储校验按字段拒绝；绕过存储校验直接写库时，数据库 `CHECK` 约束以同口径拒绝。 | Covered：[`TestPluginTurnIdentifiersAreRequired`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L424) |
| 对 ASCII 空白、U+0085、U+00A0、U+1680、U+2000–U+200A、U+2028、U+2029、U+202F、U+205F、U+3000 的每个码点，仅含该码点的标识在存储校验与数据库约束两层都被拒绝（数据库运行于 `LC_CTYPE=C` 也不放行）。 | Covered：[`TestPluginTurnIdentifiersAreRequired`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L424) |
| `(user_account, session_id, turn_id)` 部分唯一索引覆盖全部插件行。 | Covered：[`TestPluginTurnIsIdempotentAcrossKeys`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L89)、[`TestIdempotencyIsScopedToUserAccount`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L121) |

依据 D2、不变量 2。

## Invalid Records Reject The Whole Batch Before SQL

风险是超范围值到 SQL 才失败，整批被报成可重试的 `503`，客户端无限重传永远无法入库的批次。构造超出存储范围与违反字段契约的记录混入合法批次。

| 验证义务 | 证据 |
|---|---|
| 五项分量非负且总和不超过 `BIGINT` 上界；`ttft_ms`/`duration_ms` 超出 `[0, 2147483647]`、`http_status` 超出 100–599（0 除外）、指纹不匹配 `^[0-9a-f]{8,64}$` 的记录在写库前被拒绝。 | Covered：[`TestBatchRejectsOutOfRangeValues`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L367)、[`TestUsageRecordValidation`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_validate_test.go#L11) |
| 任一条记录违反字段契约时整批零写入。协议和权限检查通过后，HTTP 层以 `400 invalid_record` 的 `index/field/reason` 定位首条记录错误。写入故障映射为可重试的 `503`。 | Covered：[`TestTelemetryRejectsInvalidBatchesAgainstRealLedger`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_integration_test.go#L204)、[`TestUsageReportsFirstInvalidRecordOnly`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L590)、[`TestUsageReportsStoreFailureAsUnavailable`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L634) |
| `usage_missing=true` 的记录五项分量必须为零，否则拒绝；`usage_missing` 与明确零 token 在库中可区分。 | Covered：[`TestMissingUsageIsDistinctFromZeroUsage`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_test.go#L218)、[`TestUsageRecordValidation`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_validate_test.go#L11) |
| 协议检查通过后，用量入口按记录顺序检查整批可解码的来源与拨测权限，后条越权会先于前条字段错误返回 `403 forbidden`。权限检查通过后才按记录顺序报告首条记录的解码或字段错误（`400 invalid_record`）。 | Covered：[`TestPluginPermissionPrecedesRecordErrors`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L514)、[`TestTelemetryLocatesRecordDecodeErrors`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L403)、[`TestUsageReportsFirstInvalidRecordOnly`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L590) |
| 事件入口按记录顺序处理，单条先检查值解码错误，再拒绝插件写入内部事件类型（`403 forbidden_event_kind`），最后校验字段。 | Partial：[`TestEventReportsEarlierValidationErrorBeforeDecodeError`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L666) 验证按记录顺序，[实际服务的插件事件权限](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/run_test.go#L21) 验证内部事件类型返回 403。尚缺同条同时存在解码、权限或字段错误时的优先级断言及错误码断言。 |
| 启用账本时，数据库编码须为 `UTF8`，其他编码在运行迁移前拒绝启动。 | Partial：[`TestOpenLedgerRejectsNonUTF8`](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/run_test.go#L161) 在配置 `TEST_NON_UTF8_DATABASE_URL` 后验证启动拒绝。默认跳过，尚缺对未运行迁移的直接断言。 |

依据 D1、D3、不变量 3、6。

## Billing Scopes Are Fixed And Probe Free

风险是拨测或插件私有记录混入计费，或调用方自带口径造成两套汇总分叉。预置网关私有、插件公司、插件私有与拨测记录，调用存储层汇总与对账。

| 验证义务 | 证据 |
|---|---|
| 私有计费只含 `source='gateway' AND provider_bucket='private' AND is_probe=FALSE`；公司计费只含 `source='plugin' AND provider_bucket='company'`；插件私有记录不进计费，只用于对账。口径由存储层固定，调用方不能自带口径。 | Covered：[`TestSummarySeparatesPrivateAndCompanyByUserAndDepartment`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/summary_test.go#L33)、[`TestProbeRecordsAreStoredButExcludedFromBilling`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/summary_test.go#L9) |
| 对账输入在分组前限定 `source IN ('gateway','plugin') AND is_probe=FALSE`：真实上报零 token 的工号两侧为零仍出现在差额表；区间内只有拨测记录的账号不出现。只出现在一侧的工号也返回，另一侧为零。 | Covered：[`TestReconcilePrivateUsageShowsBothSources`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/summary_test.go#L91)、[`TestReconcileExcludesProbeOnlyAccounts`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/summary_test.go#L126) |
| 插件行的 `user_account` 取入口认证工号，`identity_source` 保留插件本地身份来源用于审计，汇总仍按 `user_account` 分组。 | Covered：[`TestTrustedIngressWiresTelemetryAndModelAccounting`](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/accounting_test.go#L66)、[`TestSummaryByUserAndDepartmentAndModel`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/summary_test.go#L148) |
| 对流式和非流式网关响应及拨测响应，已包含在 `prompt_tokens` 的缓存命中只计入缓存读分量。验证网关账本的五项分量与总量。 | Covered：[流式与非流式网关写入](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/accounting_test.go#L66)、[拨测写入](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/internal/prober/prober_test.go#L71) |
| 网关与拨测从输出扣除已单列的推理分量，推理分量最多计至 `completion_tokens`。网关使用配置的私有模型 ID 写账。 | Partial：[流式与非流式网关写入](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/accounting_test.go#L66) 断言输出扣减、推理分量、总量与配置模型。尚缺拨测含推理分量及推理分量大于 completion 的直接证据。 |
| 缓存命中大于 prompt 时，网关与拨测的输入分量下限为零。 | Missing：现有缓存命中测试只覆盖 prompt 大于缓存命中的输入。 |

依据 D1、D4、不变量 5。

## Aggregation And Reconciliation Stay Exact Beyond Int64

风险是同组合法记录累加超出 int64 让整次查询失败或丢掉其他分组。预置单条接近 `BIGINT` 上限的记录与正常分组，调用汇总与 `ReconcilePrivateUsage`。

| 验证义务 | 证据 |
|---|---|
| 汇总区间左闭右开 `[From, To)`，两端必填；按 `user_account`、`department` 分组输出五项分量、总量与记账条数，另按 `user_account × model_id`、`department × model_id` 输出分模型报表。 | Covered：[`TestUsageReportsUseHalfOpenTimeRange`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/summary_test.go#L212)、[`TestUsageFilterValidation`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/summary_validate_test.go#L9)、[`TestSummaryByUserAndDepartmentAndModel`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/summary_test.go#L148) |
| 五项分量、总量与 `TotalDiff` 用精确十进制类型承载，累加可超出 int64 上下界不截断；单一分组越界不让整次查询失败或丢掉其他正常分组。 | Covered：[`TestSummaryHandlesAggregateBeyondInt64`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/summary_overflow_test.go#L13)、[`TestReconcileHandlesTotalsBeyondInt64`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/summary_overflow_test.go#L65) |

依据 D4、不变量 10。

## Audit Events Reject Credential Fields And Non Object Detail

风险是凭据随 JSONB 持久化造成泄露面，或显式 `null` 绕过对象契约。构造各层级（含数组内对象）携带凭据字段名的事件与形状非法的 `detail`。

| 验证义务 | 证据 |
|---|---|
| `detail` 任何层级命中凭据字段名（大小写不敏感）即整条事件拒绝、零入库；请求头等结构化数据放进对象数组同样被拦截。 | Covered：[`TestEventRejectsCredentialDetail`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/event_test.go#L98)、[`TestTelemetryRejectsInvalidBatchesAgainstRealLedger`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_integration_test.go#L204) |
| 显式 `detail: null`（含空白包裹）按 `detail` 字段返回 `400 invalid_record`、零入库；省略 `detail` 落库为 SQL NULL。 | Covered：[`TestRecordEventBatchAndDetailNullHandling`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/event_test.go#L49)、[`TestTelemetryAgainstRealLedger`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_integration_test.go#L64) |
| 事件幂等范围为 `(写入方身份, idempotency_key)`，写入方身份由服务端绑定；重复返回 duplicate 不报错，不同写入方的相同键互不冲突。 | Covered：[`TestRecordEventIsIdempotentPerWriter`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/event_test.go#L12)、[`TestEventAcceptsBatchAndDeduplicates`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L649)、[拒绝伪造写入方字段](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L696)、[`TestRunLedgerIngress`](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/run_test.go#L21) |
| 服务端日志不记录 `detail` 原文，只记录 `event_kind`、幂等键与拒绝原因。自由文本（如 `detail.message`）的脱敏由事件产生方在上报前完成。 | Partial：[`TestEventDecodeRejectionLogAgainstRealLedger`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_integration_test.go#L168)、[`TestEventRejectsBadBatchesUnknownFieldsAndDoesNotLogDetail`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L696)。[模型标识脱敏](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L149)与[冲突证据脱敏](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L198)覆盖 `usage_unclassified` 上报路径，仍缺其他遥测事件自由文本的上报端直接证据。 |
| 事件详情容器深度、数值字面量长度和指数取值受限，非法 UTF-8、NUL 与孤立代理项在写入前拒绝。 | Covered：[`TestNormalizeDetailRejectsInvalidJSONB`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/event_validate_test.go#L93)、[`TestNormalizeDetailAcceptsJSONBBoundaries`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/event_validate_test.go#L129) |
| `usage_unclassified` 只读查询按发生时间的左闭右开区间统计已去重事件，区分当前报告与旧队列迁移原因，未知或缺失原因归为 `other`，结果仅含分类与计数。 | Missing：现有装配测试验证事件入库，未执行只读查询。 |

依据 D5、D7、不变量 7。

## Telemetry Endpoints Enforce The Batch JSON Contract

风险是非法报文触达写入层、两入口口径分叉，或超限与格式非法的返回码随实现顺序漂移。向两个入口投放边界报文。

| 验证义务 | 证据 |
|---|---|
| 两个入口都接收 `records` 1–100 条；整批原子校验，任一条非法整批拒绝，字段错误按 D3 返回 `index/field/reason`；合法批次单事务幂等入库，返回 `accepted`/`duplicated` 计数。空批返回 `empty_batch`，超 100 条返回 `batch_too_large`。 | Covered：[`TestTelemetryAgainstRealLedger`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_integration_test.go#L64)、[`TestTelemetryRejectsInvalidBatchesAgainstRealLedger`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_integration_test.go#L204)、[`TestUsageRejectsOversizedBatch`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L549)、[`TestEventRejectsBadBatchesUnknownFieldsAndDoesNotLogDetail`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L696) |
| 字段 `snake_case`，两个入口拒绝各自报文中的未知字段；用量记录可选 `total_tokens` 且必须等于五项分量之和，事件携带 `total_tokens` 或任一入口携带 `stop_reason` 按未知字段拒绝。 | Covered：[`TestUsageRejectsBadRequests`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L337)、[`TestEventRejectsBadBatchesUnknownFieldsAndDoesNotLogDetail`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L696)、[`TestUsageRecordValidation`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/store/usage_validate_test.go#L11) |
| 1 MiB 上限内请求体必须是单个 JSON 对象：顶层非对象（`null`、数组、标量、空体）返回 `400 invalid_json`，尾随内容返回 `400`，都不触达写入层；通过调用方校验后，超过 1 MiB 返回 `413`，不因报文形状改判 `400`。 | Covered：[`TestRejectsNonObjectTopLevelJSON`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L764)、[`TestEventRejectsTrailingContent`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L807)、[`TestTelemetryRejectsInvalidObjectKeys`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L369)、[`TestRejectsOversizedBodyRegardlessOfShape`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L572)、[`TestTelemetryChecksCallerBeforeBodyLimit`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L196) |
| 存储故障返回 `503 store_unavailable`，客户端重传不双记账。 | Covered：[`TestUsageReportsStoreFailureAsUnavailable`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L634)、[`TestEventRejectsBadBatchesUnknownFieldsAndDoesNotLogDetail`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L696)、[`TestTelemetryAgainstRealLedger`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_integration_test.go#L64) |
| 请求体读取前先处理调用方校验。可信入口身份头无效时不注入身份，处理器按缺少认证身份返回 `401 unauthorized`。直接注入非法调用方上下文时返回 `503 invalid_caller_context`。通过检查后才实行 1 MiB 请求体上限。内部调用方的部门属性不参与校验。 | Partial：[`TestTelemetryRejectsInvalidCallerContext`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L143)、[`TestTelemetryChecksCallerBeforeBodyLimit`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L196)、[`TestTelemetryAgainstRealLedger`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_integration_test.go#L64)。已有证据覆盖缺少身份与上下文校验，尚缺可信入口收到非法工号或部门头后的直接断言。 |

依据 D6、不变量 8。

## Clients Dead Letter Only Invalid Records And Local Capacity Overflows

默认模式在原环境内补传仍遵循本节。部门托管须先按[原登记及入口结果](department-usage-attribution.md#telemetry-rejections-preserve-original-batches)决定是否可重试。
暂停或隔离不等于删除或判定记录无效。

风险是客户端把可修复错误当永久失败丢弃记录造成静默丢账、把永久非法记录无限重传，或在长时间离线触发本地容量裁剪时让常规事件/迁移审计把可计费用量挤入死信。以插件队列对照各类服务端响应与本地超限场景。

| 验证义务 | 证据 |
|---|---|
| 服务端错误响应中只有 `400 invalid_record` 允许隔离记录：`index` 指出的那一条移入本地死信（落盘、计数、写日志，不再发送），其余记录照常重发；重发后再收到 `invalid_record` 时按新的第一条处理。 | Covered：[`按 index 隔离、落盘、计数、告警并重发余下记录`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2044)、[`连续收到拒绝时逐条隔离`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2429) |
| `invalid_json`/`empty_batch` 保留队列并告警，不丢弃；`batch_too_large` 与 `413` 拆小批重发；`401`、`403`、`404`、`408`、`429`、`5xx` 保留并重试。 | Partial：[`invalid_json` 与 `empty_batch` 告警、保留并重发](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2545)、[`batch_too_large` 与 `413` 拆批并完整投递](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2609)、[`404`、`408`、`429`、`500`、`503` 落盘保留并在恢复后重发](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1996)。参数化用例尚缺 `401`、`403`。 |
| 待发队列总容量超限时，按「用量记录 → 其他常规事件 → 旧队列迁移审计」三趟从高到低分配预算（每趟从新到旧保留、从旧到新移入本地死信），低优先级记录可使用高优先级保留后剩下的容量。 | Covered：[`迁移审计和常规事件先于用量淘汰`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1362)、[`按队列顺序写入死信并保留较新的用量`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1429)、[`较旧用量放不下时，迁移审计仍可使用剩余容量`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1782) |
| 单条自身超过本地容量上限的记录无论属于哪一类均单独移入本地死信，不截断同类更旧且可容纳的记录。恰好等于上限的单条记录仍可入队和重载。 | Covered：直接验证了[`超限用量`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1429)、[`超限常规事件`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1872)与[`恰好等于上限`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1282)、[单条迁移审计超限时保留同类旧记录](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/a1abb686014684211b7dbbff5c37883f4efb9bf5/tests/telemetry_test.ts#L2885)。 |
| 死信文件已满时，允许直接丢弃本应移入死信的记录，不再追加写入死信文件，但必须计数、记日志。 | Covered：[`死信文件满后保留原内容并对丢弃项计数、告警`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L2488) |
| 死信路径不可写且待发队列超过 `2 × maxQueueBytes` 硬上限时，允许直接丢弃超限记录并计数、记日志，按「旧队列迁移审计 → 其他常规事件 → 用量记录」三趟淘汰（每趟从旧到新），单条自身超过硬上限则单独淘汰。 | Covered：直接验证了[`硬上限与恢复时汇报累计丢弃数`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/a1abb686014684211b7dbbff5c37883f4efb9bf5/tests/telemetry_test.ts#L2238)、[`迁移审计和常规事件先于用量淘汰`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/a1abb686014684211b7dbbff5c37883f4efb9bf5/tests/telemetry_test.ts#L2357)以及[`单条超过硬上限时不淘汰同类较旧记录`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/a1abb686014684211b7dbbff5c37883f4efb9bf5/tests/telemetry_test.ts#L2401)、[多条用量合计超限按旧到新淘汰并在重启后汇报](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/a1abb686014684211b7dbbff5c37883f4efb9bf5/tests/telemetry_test.ts#L2903)、[死信检查阻塞时同步裁剪且恢复后不重复计数](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/a1abb686014684211b7dbbff5c37883f4efb9bf5/tests/telemetry_test.ts#L2944)、[迁移审计同类从旧到新淘汰](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/a1abb686014684211b7dbbff5c37883f4efb9bf5/tests/telemetry_test.ts#L3012)、[并发上传成功不抵消无关丢弃数](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/a1abb686014684211b7dbbff5c37883f4efb9bf5/tests/telemetry_test.ts#L3032)。 |
| 启动时加载旧队列，其容量原本未超过上限，但迁移审计使队列临时超限。迁移和裁剪完成后，原本在容量上限内的可计费用量仍留在待发队列，不进入本地死信。 | Covered：`codeagent-agent-ora-plugin` [`c99b153`](https://github.com/ora-space/codeagent-agent-ora-plugin/commit/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6) `tests/telemetry_test.ts` 的 [`telemetry replays both legacy records when migration expands a full queue`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1051)、[`legacy queue: second startup replays billable usage and migrated audit after going offline`](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/c99b153a6d7ef9dbe8cc3e73e2f5227e07248de6/tests/telemetry_test.ts#L1537)、[满队列短凭据和缺失来源重启后保持用量与审计回放一致](https://github.com/ora-space/codeagent-agent-ora-plugin/blob/362e650befebf5aa6c2787f2c792944073f730d6/tests/telemetry_test.ts#L1573) |

依据 D6、不变量 11。

## Telemetry Identity Is Server Bound And Restricted By Caller

本节的入口认证工号适用于默认模式。部门托管按[登记绑定统计身份](department-usage-attribution.md#enrollment-binds-usage-without-granting-authority)，
继续执行相同的入口连接与插件角色限制。

风险是客户端自报他人工号、插件误带 `is_probe` 制造虚假双源差额，或鉴权未落地时入口对外可达。在装配层以不同调用方身份调用遥测入口。

| 验证义务 | 证据 |
|---|---|
| 插件调用方的 `user_account`、`department` 由服务端按其已认证身份绑定；经授权的内部调用方（网关、拨测）写入其观测到的员工账号或拨测账号，去重范围跟随这个 `user_account`；客户端自报值不被信任。 | Covered：[`TestTrustedIngressWiresTelemetryAndModelAccounting`](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/accounting_test.go#L66)、[`TestProbeAndEventAccounting`](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/accounting_test.go#L205)、[`TestPluginCallerIdentityIsServerBoundAndRestricted`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L243)、[`TestTelemetryAgainstRealLedger`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_integration_test.go#L64) |
| 只有经授权的内部调用方可以写 `source='gateway'` 或设置 `is_probe`；插件调用方只能以 `source='plugin'` 上报，其他来源或拨测标记被遥测处理器拒绝。 | Covered：[`TestTrustedIngressWiresTelemetryAndModelAccounting`](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/accounting_test.go#L66)、[`TestPluginCallerIdentityIsServerBoundAndRestricted`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L243)、[`TestPluginPermissionPrecedesRecordErrors`](https://github.com/ora-space/dept-llm-gateway/blob/3eb93df4fc31acffa1ea2581a72f26ce8de72592/internal/telemetry/handler_test.go#L514) |
| 未启用或没有可信入口时，遥测入口不对外开放。 | Covered：[实际服务拒绝无证书和外部 CA，并保护遥测](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/run_test.go#L21)、[关闭账本时遥测路径返回 404](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/run_test.go#L141) |
| 插件角色提交 `sla_transition` 或 `auth_error` 返回 403。认证插件的常规事件按可信入口绑定写入方身份。 | Covered：[实际服务拒绝两类内部事件并断言入库的 `writer_identity`](https://github.com/ora-space/dept-llm-gateway/blob/6094df6a09dfb293fb9414371d31a1d43ad3a7b9/cmd/gateway/run_test.go#L21) |
| 可信入口不得签发 `dept-llm-gateway`、`dept-prober` 或配置的拨测账号。 | Missing：实际服务测试覆盖证书与身份头边界。保留身份的签发约束需由可信入口联调验证。 |

依据 D7。

## Ledger Cold Start Gates Traffic Until Recovery

依据[账本冷启动决策](../../../decisions/dept-llm-gateway/billing/20261221-ledger-cold-start.md) D1、D2。
在独占卷为空或已有未确认记录时启动账本网关，在连接、编码检查和迁移期间分别中断数据库。
过早引流会产生无法入账的请求，错误退出会使暂时故障需要人工恢复。验证恢复前的响应、上游次数、
恢复后的账本与卷内容，逐条核对原幂等键，禁止丢失或重复计费。

| 验证义务 | 证据 |
| --- | --- |
| 未就绪时存活 200，就绪及指标 503。合法业务 503，保留身份、路径校验，无上游调用，恢复后可以正常服务。 | Covered · [受限监听与恢复](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/run_test.go#L77)，覆盖模型列表、策略、推理与遥测的 503 和 `Retry-After`，核对身份、路径和上游次数。 |
| 等待期间积压原件保持不变。恢复后同键、同工号、同用量仅入账一次再释放文件。 | Covered · [满槽积压回放与逐笔核对](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/run_test.go#L77)、[写账确认前保留原件](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/spool_test.go#L185)。 |
| 编码检查或迁移途中断线、等锁超时后重新初始化，已提交项不重复执行。 | Partial · [编码与迁移断线](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/startup_test.go#L49)、[迁移锁超时](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/startup_test.go#L84)、[超时自动回滚](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/startup_test.go#L144)、[重复迁移](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/internal/store/migrate_test.go#L8)。尚缺提交成功但应答丢失后跳过已提交项的直接断言。 |
| 密码错误、库不存在、连接数已满及服务启动或关闭时重试，诊断不暴露驱动原文。 | Partial · [SQLSTATE 分类与脱敏](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/startup_test.go#L128)。尚缺真实凭据错误和数据库启停时日志随故障类别切换的断言。 |
| 连接串不可解析或编码非 UTF8 时明确失败。 | Covered · [无效连接参数](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/run_test.go#L618)、[非 UTF8 数据库](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/run_test.go#L424)。 |
| 迁移 SQL 明确失败或权限不足时退出，禁止开放业务。 | Covered · [迁移表不兼容及真实迁移权限不足](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/run_test.go#L77)，验证退出、零转发和保留积压原件。 |
| 重试退避期间关停可中断。 | Covered · [退避期间取消](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/run_test.go#L587)。 |
| 透明模式直接提供原有转发服务。 | Partial · [透明入口转发](https://github.com/ora-space/dept-llm-gateway/blob/5767b3912a765dc3049023281abc759ca4c498f8/cmd/gateway/run_test.go#L398)。尚缺监听刚开始时首个请求的并发断言。 |
| 主备同时就绪时，只有人工选定的活动实例收到业务流量。 | Missing · 需在主备部署环境验证人工选定唯一活动实例后的实际流量。 |
