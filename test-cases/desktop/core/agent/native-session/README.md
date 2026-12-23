# Native Session 核心测试用例

本目录镜像 native-session 决策领域；[只读本地原生会话浏览器根决策](../../../../../decisions/desktop/core/agent/native-session/0-read-only-native-session-browser.md)
（`implemented`）的验证义务见 [read-only-native-session-browser.md](read-only-native-session-browser.md)；
[有界转录预算、缓存与快照复用决策](../../../../../decisions/desktop/core/agent/native-session/20261216-transcript-budget-cache-and-snapshot-reuse.md)
（`implemented`）的验证义务见 [transcript-budget-cache-and-snapshot-reuse.md](transcript-budget-cache-and-snapshot-reuse.md)，
其中被该决策修改的 D3/D6 义务已同步到 read-only 用例并回填直接证据。

| 用例文件 | 风险面 |
| --- | --- |
| [read-only-native-session-browser.md](read-only-native-session-browser.md) | 只读与零副作用、harness 故障隔离、CodeAgentCLI 真机记录形态解析、Ora 自建会话识别（含真插件 id 前提核验、未核验映射整 harness 失败关闭）与续聊保护、不完整/未知归属投影失败关闭、资源硬上限与列表扫描预算降级、外部图片零请求、恢复命令 Shell 安全、WAL 快照隔离 |
| [transcript-budget-cache-and-snapshot-reuse.md](transcript-budget-cache-and-snapshot-reuse.md) | 多文件转录 128 MiB 会话总预算与 mtime 取舍、截断标记与代际、JSONL 转录缓存 128 MiB 上限 / LRU / 主动过期与命中一致性（含 CodeAgentCLI 旁车标签）、OpenCode 快照指纹复用与失效、快照上限 / 过期 / 退出与启动清扫、快照根与文件仅当前用户可访问 |

实现由 [desktop#895](https://github.com/ora-space/desktop/pull/895) 交付（合并提交 `f2e660d3`），证据固定在该提交；
CodeAgentCLI 纳入由 [desktop#941](https://github.com/ora-space/desktop/pull/941) 交付（合并提交 `5ebe9f7d1ec9c836f0218181f759ee0c0a7a434e`），相关证据固定在该提交；
CodeAgentCLI 并发追加截断标记修复与证据补齐由 [desktop#1112](https://github.com/ora-space/desktop/pull/1112) 交付（合并提交 `6f8d637a71f5b57a15eda8dca678c8a9b79aab7c`），相关证据固定在该提交；
真插件 id 前提核验（含重启 → load/resume → 再对话一轮）的真机证据固定在 circus 运行 issue 的评论里。

## 证据状态汇总

22 个核心用例、54 项验证义务：50 项 `Covered`、4 项 `Partial`、0 项 `Missing`。
[有界转录预算、缓存与快照复用决策](../../../../../decisions/desktop/core/agent/native-session/20261216-transcript-budget-cache-and-snapshot-reuse.md)（`implemented`）核心用例的 26 项义务已回填直接证据（23 项 `Covered`、3 项 `Partial`：启动清扫失败路径、生命周期与正常退出两行的 Desktop 宿主退出接线），read-only 用例中按该决策新增或拆分的「快照隔离、复用与清理」和「拒绝结果不写入缓存」义务均已回填直接证据并标 `Covered`。
`Partial` 的缺口见各证据栏说明（只读义务的显式观测范围、启动清扫失败时的告警与启动后读取行为无直接测试、生命周期与正常退出两行的 Desktop `RunEvent::Exit` → `NativeSessions::shutdown` 宿主退出接线无直接测试）。
原 `Missing` 义务「适配器改写 id 且没有经核验的映射时，该 harness 一律拒绝恢复命令」已由 CodeAgentCLI 整 harness 失败关闭
及其后端/e2e 断言覆盖（desktop#941，合并提交 `5ebe9f7d1ec9c836f0218181f759ee0c0a7a434e`，见用例「Binding ids equal native store ids for every registered harness」）。
CodeAgentCLI 对应的官方插件 `official/ora-space.codeagent`（0.7.1）的 ACP id ↔ 存储 id 映射未核验，`codeagentcli` 维持整 harness 失败关闭、不登记映射；
适配器升级后仍须重跑真插件核验用于发现 id 不一致。若将来完成核验并登记 id 映射，须用真实插件重跑创建/重启续聊核验，
并直接调用后端验证 Ora 自建会话的恢复命令被拒绝、符合恢复条件的外部会话仍可生成命令。
