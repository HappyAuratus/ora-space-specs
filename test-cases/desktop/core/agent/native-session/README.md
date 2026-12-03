# Native Session 核心测试用例

本目录镜像 native-session 决策领域；[只读本地原生会话浏览器根决策](../../../../../decisions/desktop/core/agent/native-session/0-read-only-native-session-browser.md)
（`implemented`）的验证义务见 [read-only-native-session-browser.md](read-only-native-session-browser.md)。

| 用例文件 | 风险面 |
| --- | --- |
| [read-only-native-session-browser.md](read-only-native-session-browser.md) | 只读与零副作用、harness 故障隔离、Ora 自建会话识别（含真插件 id 前提核验）与续聊保护、不完整/未知归属投影失败关闭、资源硬上限与列表扫描预算降级、外部图片零请求、恢复命令 Shell 安全、WAL 快照隔离 |

实现由 [desktop#895](https://github.com/ora-space/desktop/pull/895) 交付（合并提交 `f2e660d3`），证据固定在该提交；
真插件 id 前提核验（含重启 → load/resume → 再对话一轮）的真机证据固定在 circus 运行 issue 的评论里。

## 证据状态汇总

10 个核心用例、12 项验证义务：4 项 `Covered`、7 项 `Partial`、1 项 `Missing`。
`Partial` 的缺口由 circus#1736（读取层加固与测试缺口）与 circus#1737（前端项）承接；
`Missing` 的义务是「适配器改写 id 且没有经核验的映射时，该 harness 一律拒绝恢复命令」。
适配器升级后重跑真插件核验只能发现 id 不一致；发现不一致且没有经核验的映射时，还须改登记
（登记经核验的 id 映射，或登记为拒绝该 harness）并直接调用后端验证该 harness 的恢复命令一律被拒绝，
这部分尚无直接测试证据。
