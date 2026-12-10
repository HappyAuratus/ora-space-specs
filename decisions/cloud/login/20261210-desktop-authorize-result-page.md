---
status: approved
---

# Desktop 授权结果页：不要求网页会话，只读显示名，「打开 Ora」只唤起窗口

desktop 登录时，回环地址在换令牌落定后把浏览器 `302` 到 Cloud 的结果页
`/desktop/authorize/done?result=signed-in|cancelled|failed`，见
[desktop 登录体验](../../desktop/cloud-connection/20261209-login-result-page-default-server-and-account-display.md)（下称“desktop 后续 ADR”）D2。
本文规定 Cloud 一侧怎么渲染这张页，以及页面上指向 `ora://open` 的按钮；按
[desktop Cloud 连接第一版](../../desktop/cloud-connection/20261121-first-version-loopback-login-and-host-held-token.md) 的规定，恢复暂停的 deep link 要在
`cloud/login` 与 `desktop/cloud-connection` 两侧各写后续 ADR，本文是 `cloud/login` 这一侧。

本 ADR 为 `approved`：owner 2026-12-10 在 ora-space/circus#1868 与 desktop 后续 ADR 一起批准，对应事项是 ora-space/circus#1867；owner 同意注册
`ora://open`，范围只限唤起主窗口。核心用例见 [登录与会话](../../../test-cases/cloud/login/login-and-sessions.md) 的 “The Desktop Sign-In Result Page Needs No Session And Changes Nothing”。它是 [登录与会话根决策](0-idaas-or-email-login-with-shared-web-and-desktop-sessions.md)（下称“A6”）
D6 的后续，只新增一个网页路由，不改 A6 D6 的确认页、一次性授权码、换令牌和令牌规则。读取的版本为 cloud `09a0bdf6`。

- **涉及**：cloud 的 `frontend-v2/`（新路由与页面）。
- **不涉及**：`v2-server/` 的接口与存储；`/api/v1/me` 不变（头像另议，见 desktop 后续 ADR“头像”）。

## 决策

### D1：结果页不要求网页会话

- `/desktop/authorize/done` 不放在 `SessionGate` 下：没有网页会话的用户也能直接看到结果，不会被先要求登录。现有确认页 `/desktop/authorize`
  仍要求会话（A6 D6）。
- 页面只发只读请求、不签发任何东西：`result=signed-in` 时读一次 `GET /api/v1/me`，有会话就显示显示名；`401` 或请求失败时不显示显示名，也不跳登录页。
  `cancelled`、`failed` 不发请求。
- 显示内容：

  | `result` | 标题 | 正文 |
  | --- | --- | --- |
  | `signed-in` | 已登录 Ora desktop | 有显示名：“desktop 已以「显示名」的身份连上 <Cloud 主机名>”；没有：“desktop 已连上 <Cloud 主机名>” |
  | `cancelled` | 已取消 | desktop 没有登录 |
  | `failed`，或缺省、其他值 | 没有完成 | 请回到 Ora 重试 |

  三种结果都写“回到 Ora 即可，可以关闭这个页面”。Cloud 主机名取页面自己的 origin。

为什么不要求会话：用户取消或失败之后，再要求登录才能读到“没有完成”没有意义；成功时会话本来就在（刚在确认页点过「允许」），读不到显示名也只是少一行字。

`result` 是任何人都能拼出来的参数，所以页面只把它当成文案选择：不据此写入、不调用会改变状态的接口，伪造它最多显示一句不实的话，desktop 的真实状态以 desktop 为准。

### D2：「打开 Ora」只指向 `ora://open`，容忍协议没注册

- 只有 `result=signed-in` 时显示「打开 Ora」按钮，它是指向固定地址 `ora://open` 的普通链接，不带任何参数，不自动跳转。
- 协议没注册时（如没有做桌面集成的 AppImage、开发版），点了没有反应或浏览器提示无法打开；页面不检测、不报错，正文里“回到 Ora 即可”照样成立。
- 页面不用 `ora://` 传任何东西：授权码与令牌只走 A6 D6 的回环地址与换令牌接口。

为什么不自动跳 `ora://open`：浏览器会立刻弹出“要打开 Ora 吗？”，没有注册协议时还会出现报错或空白；让用户自己点，弹窗有上下文，失败也不打扰。

## 不变量

1. 结果页不签发、不修改任何东西，只读 `GET /api/v1/me`。
2. 结果页不要求网页会话；没有会话时不跳登录页。
3. 结果页和 `ora://open` 链接里都没有授权码、令牌或账号信息。
4. A6 D6 的确认页、授权码与令牌规则不变。

## 落地顺序

与 desktop 后续 ADR 一起：已批准为 `approved` 并补了核心用例；frontend-v2 实现后，由落地运行改为 `implemented` 并登记证据。
