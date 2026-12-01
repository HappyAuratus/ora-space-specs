# Native Session 核心测试用例

本目录镜像 native-session 决策领域；[只读本地原生会话浏览器根决策](../../../../../decisions/desktop/core/agent/native-session/0-read-only-native-session-browser.md)
（`approved`）的验证义务见 [read-only-native-session-browser.md](read-only-native-session-browser.md)。

| 用例文件 | 风险面 |
| --- | --- |
| [read-only-native-session-browser.md](read-only-native-session-browser.md) | 只读与零副作用、harness 故障隔离、Ora 自建会话识别与续聊保护、资源硬上限降级、恢复命令 Shell 安全、WAL 快照隔离 |

实现由 [desktop#895](https://github.com/ora-space/desktop/pull/895) 承接（尚未合并）；按协议，引用未合并代码的证据在 ADR 转 `implemented` 的落地运行中回填，
本文件当前各义务均为 `Missing`。