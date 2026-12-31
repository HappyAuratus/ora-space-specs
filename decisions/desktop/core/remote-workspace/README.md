# SSH 远程项目决策

本目录规定 Desktop 项目位于 SSH 服务器上时的行为：Agent 和模型请求留在用户电脑，文件读写、搜索和命令在服务器上执行。
先读根决策，再按需要读各部分。

| 决策 | 范围 |
| --- | --- |
| [根决策](0-ssh-workspace-with-local-agent.md) | 总体边界、不支持的入口、只读文件面板、机器标识、五份决策的整体落地顺序和批准条件 |
| [connection](connection/0-one-ssh-connection-with-fixed-identity.md) | 登录、主机指纹、凭据、连接状态和重连 |
| [executor](executor/0-recorded-operations-on-uploaded-helper.md) | 服务器端执行器、操作记录、断线后核对和清理 |
| [agent-tools](agent-tools/0-host-mcp-tools-and-trusted-card-facts.md) | 提供给 Agent 的远程工具、授权、聊天卡片、项目说明和长命令 |
| [远程项目的 Skill](../agent/session/skill/20261222-server-side-skills-for-ssh-workspace.md) | Skill 的清单、加载和上传；它修改既有的 Skill 交付规则，因此放在 Skill 目录 |

五份决策互相引用，一起批准；各份的状态以其 frontmatter 为准。术语见
[词汇表](../../../../domain/glossary.md#desktop-remote-workspace)。
