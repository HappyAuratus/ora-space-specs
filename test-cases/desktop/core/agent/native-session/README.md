# Native Session 核心测试用例

本目录镜像 native-session 决策领域；[只读本地原生会话浏览器根决策](../../../../../decisions/desktop/core/agent/native-session/0-read-only-native-session-browser.md)
（`implemented`）的验证义务见 [read-only-native-session-browser.md](read-only-native-session-browser.md)。

| 用例文件 | 风险面 |
| --- | --- |
| [read-only-native-session-browser.md](read-only-native-session-browser.md) | 只读与零副作用、harness 故障隔离、Ora 自建会话识别（含真插件 id 前提核验）与续聊保护、不完整/未知归属投影失败关闭、资源硬上限与列表扫描预算降级、外部图片零请求、恢复命令 Shell 安全、WAL 快照隔离 |

实现由 [desktop#895](https://github.com/ora-space/desktop/pull/895) 交付（合并提交 `f2e660d3`），证据固定在该提交；
真插件 id 前提核验（含重启 → load/resume → 再对话一轮）的真机证据固定在 circus 运行 issue 的评论里。
