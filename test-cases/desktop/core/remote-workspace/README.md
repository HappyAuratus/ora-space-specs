# SSH 远程项目核心测试用例

本目录是 Desktop 项目位于 SSH 服务器上时的 reviewer 风险导航图，与
[决策目录](../../../../decisions/desktop/core/remote-workspace/README.md)镜像：Agent 和模型请求留在用户电脑，文件读写、
搜索和命令在服务器上执行。术语见[词汇表](../../../../domain/glossary.md#desktop-remote-workspace)。

五份决策一起批准，各份的状态以其 frontmatter 为准。先读根决策的用例，再按需要读各部分。

| 决策 | 用例文件 | 覆盖的风险面 |
| --- | --- | --- |
| [根决策](../../../../decisions/desktop/core/remote-workspace/0-ssh-workspace-with-local-agent.md) | [execution-location-binding.md](execution-location-binding.md) | 执行位置绑定、连接不可用时不回退本机、创建前验证、项目身份与机器标识；不支持的入口由后端先拒绝；只读文件面板和 `@` 引用只来自服务器项目 |
| [connection](../../../../decisions/desktop/core/remote-workspace/connection/0-one-ssh-connection-with-fixed-identity.md) | [connection/fingerprint-and-credentials.md](connection/fingerprint-and-credentials.md) | 指纹不符或记录丢失时不发送凭据、修改地址的核对与回退、登录方式不互相替代；凭据只回答目标服务器、被拒绝后停用、密码没有得到判定时停止重连、应答程序不能被替换 |
| 同上 | [connection/connection-lifecycle.md](connection/connection-lifecycle.md) | 多个会话共用一次登录、同一次登录内准备执行器、准备失败与暂时无法接管的区分、自动重连不弹出输入框；删除在用的连接要写明，留下的项目不能再对话，清理与删除的顺序 |
| [executor](../../../../decisions/desktop/core/remote-workspace/executor/0-recorded-operations-on-uploaded-helper.md) | [executor/operation-record-and-recovery.md](executor/operation-record-and-recovery.md) | 各阶段中断后最多执行一次、断线期间不执行也不补发；连接代次切换后旧执行器不能动手；恢复时只核对、不重启也不终止命令，断线期间的停止要求；清理和记录退回不把执行过的操作判为没有执行 |
| 同上 | [executor/command-supervision-and-termination.md](executor/command-supervision-and-termination.md) | 登出清理的检测与被服务器终止的如实记录、监护进程死亡后的结果未知与不误杀；停止一轮和删除会话、项目或连接时终止命令的范围、提示与顺序 |
| 同上 | [executor/file-modification-guard.md](executor/file-modification-guard.md) | 编辑前先读取、整个覆盖前读完全文、哈希核对与并发修改、同名新建、二进制和大小上限、项目目录以外的修改要标明 |
| [agent-tools](../../../../decisions/desktop/core/remote-workspace/agent-tools/0-host-mcp-tools-and-trusted-card-facts.md) | [agent-tools/remote-tool-boundary.md](agent-tools/remote-tool-boundary.md) | 令牌决定服务器、会话之间不能互相等待或停止、每次启动 Agent 换新令牌、令牌不进入历史和日志、不支持 HTTP MCP 时不启动；本机同名文件不被误改、工具的准确名字、`AGENTS.md` 的发送、恶意说明的记录 |
| 同上 | [agent-tools/trusted-operation-cards.md](agent-tools/trusted-operation-cards.md) | 卡片取自 Ora 的执行记录、一个工具调用编号一张卡片、重放与重新打开后的恢复、“本机”和“未执行”的标明 |
| 同上 | [agent-tools/long-command-result-delivery.md](agent-tools/long-command-result-delivery.md) | 长命令返回编号、Ora 自动发起一轮并实时显示、结果回到原会话、同时发起只运行一轮、合并与失败后不丢失；重新打开 Ora 和自动重发后不重复启动命令 |
| 同上 | [agent-tools/disconnect-and-unknown-result.md](agent-tools/disconnect-and-unknown-result.md) | 各连接状态下的工具返回、断线时的写入和命令不执行也不补发、自动恢复后通知与手动恢复后等用户；核对期间和结果未知时先让 Agent 知情再放行、警告卡片 |
| [远程项目的 Skill](../../../../decisions/desktop/core/agent/session/skill/20261222-server-side-skills-for-ssh-workspace.md) | [../agent/session/skill/server-side-skill-loading.md](../agent/session/skill/server-side-skill-loading.md) | 清单只含编号、按编号加载完整的服务器副本、选中的 Skill 不换成同名的另一个、副本清理；加载没有完成时不返回正文，也不改用本机路径；只上传 Skill 自己的目录。该决策修改既有的 Skill 交付规则，用例放在 Skill 目录 |

## 阅读与维护规则

- 核心用例按业务风险组织，不按 crate、测试文件、单元测试或集成测试组织。
- 用例只来自各份决策的决策、不变量、批准门禁和“实现时验收”。决策、状态流转、持久化内容或外部副作用变化时，同步检查对应的
  用例、验证义务和证据状态。
- 只有测试失败会直接说明某项验证义务不成立时，才把它列为代表性证据；没有直接证据时如实保留 `Missing`，不用间接依赖的
  测试填补。
- 根决策、执行器决策和 Agent 工具决策的批准门禁各项，对应到哪条验证义务，写在各用例的“决策依据”里。批准时各项的
  结论记录在这三份决策的“批准门禁”一节，证据表不重复它们。
- 文件路径与英文用例标题共同构成稳定引用，代表性测试可以在 doc comment 中引用它们；重命名或移动前，先更新代码中的
  引用和本索引。
- 验证义务的编号（V01、V02……）在每个文件内连续。

## 当前状态

五份决策为 `approved`，实现尚未合入 Desktop 主干，添加服务器的入口也没有开放。批准门禁各项在批准时的结论记录在决策里，
所依据的测试还没有随实现合入主干，各文件的验证义务因此都是 `Missing`，代表性实现证据待 Desktop
实现合并后在落地运行中回填。批准时还没有结论的门禁项不阻塞批准和合入，改为阻塞开放入口，清单见根决策的
[开放入口之前](../../../../decisions/desktop/core/remote-workspace/0-ssh-workspace-with-local-agent.md#开放入口之前)。

下列内容没有单独登记核心用例，它们的检查留在各份决策的落地顺序和“实现时验收”里：根决策 D5 的信任说明，Agent 工具决策 D2
的授权、D7 的后台任务右侧栏，以及 Ora 发出的消息的显示样式。各份决策“本决策未解决的问题”里的
事项（在文件面板里改动远程文件、远程 Git、跳板机和代理命令、隔离 Agent 的本机工具、服务器上原有的 Skill
等）尚未构成系统承诺，待后续决策批准后随其义务登记。
