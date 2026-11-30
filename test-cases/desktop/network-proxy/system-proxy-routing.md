# Desktop 代理核心用例

决策依据为 [Desktop 代理根决策](../../../decisions/desktop/network-proxy/0-follow-system-proxy-for-desktop-egress.md)。证据状态按每项验证义务记录。原生证据链接保留受测平台、构建和验收限制。

## Saved Proxy Preferences Survive Upgrade And Downgrade

风险是升级覆盖手动设置、降级使用意外配置，或读取错误被写回为默认值。

前置状态包括旧版有手动配置、旧版无配置、新版持有未知模式、配置存储读取失败。触发升级启动、切换模式、重启及可兼容降级。

| 验证义务 | 证据 |
| --- | --- |
| 旧版无设置时生效为 System，有手动设置时沿用 Manual；读取失败或未知模式会报错，原值保持。 | Covered。SQLite 测试覆盖[默认、沿用和切换](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/db/src/repository/user_config.rs#L177)及[未知模式保留](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/db/src/repository/user_config.rs#L294)。[失败读写验收](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/backend/src/settings/tests.rs#L339)覆盖不可读配置的显式恢复。 |
| 降级期间清空手动代理后，重新升级时恢复 System；未知模式可以由用户明确保存新模式或清空。 | Partial。[Windows 降级往返](https://github.com/ora-space/circus/issues/1556#issuecomment-7209378995)验证清空后重新升级恢复 System。[后台设置测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/backend/src/settings/tests.rs#L339)覆盖显式保存恢复，未知模式经真实设置页清空仍缺直接证据。 |
| 保存 Manual 时模式和手动配置原子提交；失败不留下部分更改，重启只读取已提交配置。 | Covered。[SQLite 原子写入](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/db/src/repository/user_config.rs#L258)验证失败不写入半套配置，[设置重开测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/backend/src/settings/tests.rs#L192)验证拒绝后原值保留。 |
| 切到 System 或 Direct 后保留手动值并持久化选择，切回可复用；兼容旧版忽略模式并继续读取原手动配置。 | Covered。[SQLite 模式切换](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/db/src/repository/user_config.rs#L177)验证手动值保留且在非 Manual 时不参与有效配置。[降级验收](https://github.com/ora-space/circus/issues/1556#issuecomment-7209378995)复用了旧版读到的手动配置。 |
| 显式 System 或 Direct 下，闲置手动端点的无效 JSON 不阻塞有效设置读取或请求选路，且原值不被覆盖。 | Partial。[后台设置测试](https://github.com/ora-space/desktop/blob/3276c5a2d09c0676ba238fafb16cdb2baa6b06c3/crates/backend/src/settings/tests.rs#L339-L434)验证两种模式均可从持久化设置读取并保留端点原值。Linux 在隔离的非 GNOME 子进程中设置 `https_proxy`，对同一非回环 HTTPS 目标断言 System 选中指定环境代理、Direct 直连。Windows 验证两种模式的设置恢复和 Direct 直连，System 由 WinHTTP 选路且不读取代理环境变量，该分支在闲置端点损坏时的选路仍缺直接证据。 |

依据 D1。禁止把失败读作缺失，或因切换模式删除已保存的手动配置。

## System Proxy Resolution Distinguishes Direct Unavailable And Failure

风险是系统规定直连时被转到环境代理，或代理配置有误时流量被静默改走直连。

在 Windows 和 Linux 正式包环境分别配置系统静态代理、绕过列表、仅 PAC、失效代理及冲突的环境代理，触发更新检查。Linux 分别验证 AppImage 和 deb。

| 验证义务 | 证据 |
| --- | --- |
| Windows System 只使用当前用户 WinHTTP 静态配置，忽略环境代理；系统未配置或目标绕过时直连。 | Partial。[正式签名 NSIS 验收 ①②](https://github.com/ora-space/circus/issues/1642)覆盖默认无静态代理、当前用户静态配置和绕过列表。与非空环境代理冲突的正式包场景缺直接证据。 |
| Linux 在 GNOME 桌面直接读取静态设置，系统要求直连时不回退；非 GNOME、缺少代理 schema 或仅有内存后端时，按目标协议读取环境代理并遵守 `ALL_PROXY` 回退和 `NO_PROXY` 绕过规则。 | Partial。[Linux 包验收](https://github.com/ora-space/circus/issues/1556#issuecomment-7231962891)覆盖 deb 的 GNOME keyfile 后端与 AppImage 的 memory 后端及环境代理。真实 GNOME/dconf 会话为 Missing。上述包验收未覆盖非 GNOME 和缺少 schema 的入口。绕过规则的选路回归由 [#1638](https://github.com/ora-space/circus/issues/1638) 跟进。 |
| Windows 默认仅开启自动检测时直连，设置页提示不运行 WPAD；只有显式 PAC 地址时报告不支持。Linux 可用静态后端处于自动模式时报告不支持。解析失败或已选代理无法连接时保留失败。回环始终直连。 | Partial。[正式签名 NSIS 验收 ①②](https://github.com/ora-space/circus/issues/1642)覆盖仅自动检测、显式 PAC、代理不可用和回环。[Linux GSettings 测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/utils/src/http/host_proxy/linux.rs#L128)覆盖自动模式错误。真实 GNOME/dconf 会话和 Windows 设置页 WPAD 文案的直接验收仍缺。 |

依据 D2。使用能观察实际请求的代理和直连端点确认路由；只验证配置字符串不足以证明正式包行为。

## Windows HTTPS Goes Direct With An HTTP Only Proxy Entry

风险是 HTTPS 被误送到仅供 HTTP 使用的代理。Windows 选择 System 模式，当前用户的静态配置有 `http=`，无 `https=`、无不带协议前缀的通用条目。对未命中绕过规则的非回环 HTTPS 目标触发连接检查。

| 验证义务 | 证据 |
| --- | --- |
| HTTPS 走直连，连接检查报告 `route: direct`。HTTP 专用端点不应收到 HTTPS 代理请求。 | Partial。[Windows 正式包验收](https://github.com/ora-space/circus/issues/1642)在 `http=…;socks=…` 且缺少 `https=` 和通用条目时观察到 `route: direct`，该场景未单独记录 HTTP 代理端流量。 |
| 加入通用条目后，HTTPS 走通用代理。再加入 `https=` 后，HTTPS 改走显式条目。 | Partial。[Windows 静态代理测试](https://github.com/ora-space/desktop/blob/097bbaaa522a6bee6f57a7ad1c3c3cfe36972d68/crates/utils/src/http/host_proxy/windows.rs#L79)覆盖从分协议条目选中显式 HTTPS 端点，尚缺这组优先级的组合证据。 |

依据 [D2](../../../decisions/desktop/network-proxy/0-follow-system-proxy-for-desktop-egress.md#d2-跟随系统按目标解析)。

## GNOME HTTPS Falls Back To The HTTP Proxy When Its Host Is Empty

风险是缺少 HTTPS 主机时绕过已配置的 HTTP 代理。GNOME 选择 System 模式，GIO 可读取持久后端，系统代理为手动模式，HTTPS 主机为空，HTTP 和 SOCKS 主机各自指向有效且可观察的代理。对未命中绕过规则的非回环 HTTPS 目标触发连接检查。

| 验证义务 | 证据 |
| --- | --- |
| HTTPS 使用 HTTP 代理，连接检查报告系统代理。HTTP 和 SOCKS 同时存在时，禁止改用 SOCKS 或直连。 | Partial。[GNOME GSettings 测试](https://github.com/ora-space/desktop/blob/097bbaaa522a6bee6f57a7ad1c3c3cfe36972d68/crates/utils/src/http/host_proxy/linux.rs#L165)断言 HTTPS 主机为空时读取 HTTP 端点。持久后端上 HTTP 与 SOCKS 同时配置时的实际请求仍缺直接证据。 |
| 填入有效 HTTPS 主机后，HTTPS 优先走该端点。 | Partial。同一 GSettings 测试断言显式 HTTPS 端点优先于 HTTP，尚缺实际请求证据。 |
| 清空 HTTPS 和 HTTP 主机且保留有效 SOCKS 配置时，HTTPS 走 SOCKS 代理。 | Missing。现有 GSettings 测试未配置 SOCKS，尚缺该分支的直接选路和请求证据。 |
| 保留有效 HTTPS 端点，将已填写主机的 SOCKS 端口改为 `0` 后，连接检查报告配置错误，不向 HTTPS 代理或目标发出请求。 | Missing。现有 GSettings 测试覆盖无效 HTTPS 端口，但未验证有效 HTTPS 端点与无效 SOCKS 端点同时存在时的行为。 |

依据 [D2](../../../decisions/desktop/network-proxy/0-follow-system-proxy-for-desktop-egress.md#d2-跟随系统按目标解析)。

## Updater Applies The Route To Manifest And Package

风险是更新检查成功但安装包或重定向使用错误路由，或路由改造影响包验证。

测试发布端点返回清单和带签名安装包，包含跨目标跳转且目标命中不同路由；分别用有效与无效签名触发检查和下载。

| 验证义务 | 证据 |
| --- | --- |
| 清单、安装包及其允许的重定向按实际目标使用同一策略，观察到的路由分别符合预期。 | Covered。[正式签名 NSIS 验收 ①②](https://github.com/ora-space/circus/issues/1642)观察到 GitHub 清单和安装包的首跳绕过代理，跨目标跳转后按实际目标走代理。[更新传输测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/apps/desktop/src-tauri/src/update/service.rs#L272)覆盖重定向到回环后改为直连。 |
| 签名不通过时拒绝安装，即使代理下载成功。 | Covered。[正式签名 NSIS 验收 ③](https://github.com/ora-space/circus/issues/1642)以有效签名作对照，覆盖篡改包、错误签名、空签名和不同密钥。请求完成后无效包仍被拒绝，安装版本不变。 |

依据 D2–D3。禁止把初始目标的代理固定到所有后续目标。

## Marketplace Source Policy Isolates Direct Traffic

风险是损坏的全局代理设置阻塞显式直连的源，或包下载和 Git 同步采用不同策略。

配置开启代理与关闭代理的两个源，并依次提供手动代理、系统无配置和损坏配置，触发 Git 同步及插件安装，包括 pack 成员与 S3 下载。

| 验证义务 | 证据 |
| --- | --- |
| 关闭代理的源不读取或解析宿主代理设置，忽略环境及 Git 代理并直连；同批另一源的代理配置失败不阻塞它。 | Partial。[市场端到端测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/e2e/tests/plugin_marketplace.rs#L961)覆盖同批代理源失败与直连源可用，[Git 直连测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/backend/src/proxy.rs#L257)覆盖忽略 Git 代理。环境及 Git 代理同时存在时的 Git 与包下载组合仍缺直接证据。 |
| 开启代理的源跟随宿主模式，系统未配置或绕过时直连，出错时报告失败；Git 和下载都符合源策略。 | Partial。[手动代理验收](https://github.com/ora-space/circus/issues/1635)观察到 Git 与包下载实际经过已保存代理。[Git 测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/backend/src/proxy.rs#L297)覆盖系统无代理时的初始跳转。包下载与 Git 选路失败均无直连流量的回归由 [#1638](https://github.com/ora-space/circus/issues/1638) 跟进。 |
| 允许的跳转按新目标选路，不能逐跳选路时报告拒绝，跳转也不能扩大源站凭据的转发范围。 | Partial。[宿主下载逐跳测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/utils/src/http/tests.rs#L342)覆盖重定向时重新选路。市场 pack/S3 入口与源站凭据范围的联合场景缺直接证据。 |

依据 D2–D3。使用可观察代理和目标区分直连、代理及未发请求。

## Proxy Check Reports Route And Authentication Failures

风险是把直连响应或 HTTP 407 误报成代理可用，或者在提示中暴露手动凭据。

从设置页测试未保存的有效手动配置、系统和直连模式，再对返回 407 的代理发起更新和市场请求。

| 验证义务 | 证据 |
| --- | --- |
| 测试报告实际路由且不保存草稿，分别显示系统、环境、手动和直连。 | Partial。[设置验收 ④](https://github.com/ora-space/circus/issues/1556#issuecomment-7209378995)观察到手动代理实际请求、路由报告一致且草稿未落库。[连接检查测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/apps/desktop/src-tauri/src/network_proxy/tests.rs#L187)覆盖跳转后的报告。尚缺设置页四种结果的完整原生证据。 |
| 测试、更新和市场均将代理 407 报告为代理认证失败；不会误报连通、尝试 Windows 集成代理认证、回退直连或显示凭据。 | Partial。[连接检查](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/apps/desktop/src-tauri/src/network_proxy/tests.rs#L271)、[更新传输](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/apps/desktop/src-tauri/src/update/service.rs#L354)和[市场 Git 同步](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/e2e/tests/plugin_marketplace.rs#L1109)有 407 错误分类证据。[市场包下载](https://github.com/ora-space/desktop/blob/3276c5a2d09c0676ba238fafb16cdb2baa6b06c3/e2e/tests/plugin_marketplace.rs#L1184-L1208)在测试代理返回 407 后等待安装结果，并断言公开错误为 `ProxyAuthenticationFailed`。集成认证、回退直连和凭据脱敏在各路径上的完整断言仍缺。 |

依据 D2、D4。应同时观测请求及可见提示。
