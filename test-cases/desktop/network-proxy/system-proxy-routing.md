# Desktop 代理核心用例

决策依据为 [Desktop 代理根决策](../../../decisions/desktop/network-proxy/0-follow-system-proxy-for-desktop-egress.md)。证据状态按每项验证义务记录。原生证据链接保留受测平台、构建和验收限制。

## Saved Proxy Preferences Survive Upgrade And Downgrade

风险是升级覆盖手动设置、降级使用意外配置，或读取错误被写回为默认值。

前置状态包括旧版有手动配置、旧版无配置、新版持有未知模式、配置存储读取失败。触发升级启动、切换模式、重启及可兼容降级。

| 验证义务 | 证据 |
| --- | --- |
| 旧版无设置时生效为 System，有手动设置时沿用 Manual；读取失败或未知模式会报错，原值保持。 | Covered。SQLite 测试覆盖[默认、沿用和切换](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/db/src/repository/user_config.rs#L177)及[未知模式保留](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/db/src/repository/user_config.rs#L294)。[失败读写验收](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/backend/src/settings/tests.rs#L339)覆盖不可读配置的显式恢复。 |
| 降级期间清空手动代理后，重新升级时恢复 System；未知模式可以由用户明确保存新模式或清空。 | Covered。[Windows 降级往返](https://github.com/ora-space/circus/issues/1556#issuecomment-7209378995)验证清空后重新升级恢复 System。[后台设置测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/backend/src/settings/tests.rs#L339)覆盖显式保存恢复。[Windows 安装包设置页验收](https://github.com/ora-space/circus/issues/1699#issuecomment-7274414305)从未知模式的读取错误进入替换流程，清空后恢复 System，且两个偏好行均已删除。 |
| 保存 Manual 时模式和手动配置原子提交；失败不留下部分更改，重启只读取已提交配置。 | Covered。[SQLite 原子写入](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/db/src/repository/user_config.rs#L258)验证失败不写入半套配置，[设置重开测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/backend/src/settings/tests.rs#L192)验证拒绝后原值保留。 |
| 切到 System 或 Direct 后保留手动值并持久化选择，切回可复用；兼容旧版忽略模式并继续读取原手动配置。 | Covered。[SQLite 模式切换](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/db/src/repository/user_config.rs#L177)验证手动值保留且在非 Manual 时不参与有效配置。[降级验收](https://github.com/ora-space/circus/issues/1556#issuecomment-7209378995)复用了旧版读到的手动配置。 |
| 显式 System 或 Direct 下，闲置手动端点的无效 JSON 不阻塞有效设置读取或请求选路，且原值不被覆盖。 | Covered。[后台设置测试](https://github.com/ora-space/desktop/blob/3276c5a2d09c0676ba238fafb16cdb2baa6b06c3/crates/backend/src/settings/tests.rs#L339-L434)验证两种模式均可从持久化设置读取并保留端点原值。Linux 在隔离的非 GNOME 子进程中设置 `https_proxy`，对同一非回环 HTTPS 目标断言 System 选中指定环境代理、Direct 直连。Windows 验证两种模式的设置读取、原值保留及 Direct 选路。[Windows 后台原生配置测试](https://github.com/ora-space/desktop/blob/8c6ade51b9fee2b873a3c4d6ffff3619fd9f972d/crates/backend/src/settings/tests.rs#L339)读取本机 WinHTTP，验证损坏端点下的 System 策略保留 WinHTTP 端点，[隔离 Windows 正式包请求矩阵](https://github.com/ora-space/circus/issues/1711#issuecomment-7298164088) 观察到保存 System 且闲置端点损坏时，正式更新检查仅连接 WinHTTP 指定的 HTTPS 代理，两条 SQLite 代理偏好原值均未变化。 |

依据 D1。禁止把失败读作缺失，或因切换模式删除已保存的手动配置。

## System Proxy Resolution Distinguishes Direct Unavailable And Failure

风险是系统规定直连时被转到环境代理，或代理配置有误时流量被静默改走直连。

在 Windows 和 Linux 正式包环境分别配置系统静态代理、绕过列表、仅 PAC、失效代理及冲突的环境代理，触发更新检查。Linux 分别验证 AppImage 和 deb。

| 验证义务 | 证据 |
| --- | --- |
| Windows System 只使用当前用户 WinHTTP 静态配置，忽略环境代理；系统未配置或目标绕过时直连。 | Covered。[正式签名 NSIS 验收 ①②](https://github.com/ora-space/circus/issues/1642)覆盖默认无静态代理、当前用户静态配置和绕过列表。[Windows 后台原生配置测试](https://github.com/ora-space/desktop/blob/8c6ade51b9fee2b873a3c4d6ffff3619fd9f972d/crates/backend/src/settings/tests.rs#L339)在进程配置了冲突环境代理时，读取到 WinHTTP 端点。[隔离 Windows 正式包请求矩阵](https://github.com/ora-space/circus/issues/1711#issuecomment-7298164088) 在冲突环境代理始终可连接的条件下，验证静态代理命中、仅自动检测直连及目标绕过直连，且正式更新检查只连接其选中的路由。 |
| Linux 在 GNOME 桌面直接读取静态设置，系统要求直连时不回退；非 GNOME、缺少代理 schema 或仅有内存后端时，按目标协议读取环境代理并遵守 `ALL_PROXY` 回退和 `NO_PROXY` 绕过规则。 | Covered。[Linux 包验收](https://github.com/ora-space/circus/issues/1556#issuecomment-7231962891)覆盖 deb 的 GNOME keyfile 后端与 AppImage 的 memory 后端及环境代理。[GNOME Shell 与持久 dconf 的安装包验收](https://github.com/ora-space/circus/issues/1699#issuecomment-7274765524)观察到系统要求直连时，更新检查只连接目标，即使环境代理有值。deb 与 AppImage 均验证非 GNOME 标识下使用环境代理及 `NO_PROXY` 绕过，deb 另验证缺少系统代理 schema 且无协议专用变量时命中 `ALL_PROXY`。受测 AppImage 自带该 schema。[环境回退入口测试](https://github.com/ora-space/desktop/blob/8c6ade51b9fee2b873a3c4d6ffff3619fd9f972d/crates/utils/src/http/host_proxy/linux.rs#L92)覆盖非 GNOME、缺少 schema 和 memory 后端。[绕过规则选路回归](https://github.com/ora-space/desktop/blob/8c6ade51b9fee2b873a3c4d6ffff3619fd9f972d/crates/utils/src/http/host_proxy.rs#L314)覆盖命中直连和未命中使用代理。 |
| Windows 默认仅开启自动检测时直连，设置页提示不运行 WPAD；只有显式 PAC 地址时报告不支持。Linux 可用静态后端处于自动模式时报告不支持。解析失败或已选代理无法连接时保留失败。回环始终直连。 | Covered。[正式签名 NSIS 验收 ①②](https://github.com/ora-space/circus/issues/1642)覆盖仅自动检测、显式 PAC、代理不可用和回环。[Linux GSettings 测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/utils/src/http/host_proxy/linux.rs#L128)覆盖自动模式错误。[Windows 安装包设置页验收](https://github.com/ora-space/circus/issues/1699#issuecomment-7274414305)直接观察到 WPAD 提示。[GNOME Shell 与持久 dconf 的安装包验收](https://github.com/ora-space/circus/issues/1699#issuecomment-7274765524)观察到自动模式报告 PAC/WPAD 不受支持，更新检查未连接代理或目标。 [GNOME 正式 deb 设置页验收](https://github.com/ora-space/circus/issues/1741#issuecomment-7336876232)观察到自动模式、无效 SOCKS 端口和选中代理不可达均报告对应失败，未回退到其他代理或直连。 |

依据 D2。使用能观察实际请求的代理和直连端点确认路由；只验证配置字符串不足以证明正式包行为。

## Windows HTTPS Goes Direct With An HTTP Only Proxy Entry

风险是 HTTPS 被误送到仅供 HTTP 使用的代理。Windows 选择 System 模式，当前用户的静态配置有 `http=`，无 `https=`、无不带协议前缀的通用条目。对未命中绕过规则的非回环 HTTPS 目标触发连接检查。

| 验证义务 | 证据 |
| --- | --- |
| HTTPS 走直连，连接检查报告 `route: direct`。HTTP 专用端点不应收到 HTTPS 代理请求。 | Covered。[Windows 正式包验收](https://github.com/ora-space/circus/issues/1642)在 `http=…;socks=…` 且缺少 `https=` 和通用条目时观察到 `route: direct`，[隔离 Windows 正式包请求矩阵](https://github.com/ora-space/circus/issues/1711#issuecomment-7298164088) 在仅配置 HTTP 且环境代理有值时，观察到只有非回环目标收到 HTTPS 握手。 |
| 加入通用条目后，HTTPS 走通用代理。再加入 `https=` 后，HTTPS 改走显式条目。 | Covered。[Windows 静态代理测试](https://github.com/ora-space/desktop/blob/097bbaaa522a6bee6f57a7ad1c3c3cfe36972d68/crates/utils/src/http/host_proxy/windows.rs#L79)覆盖从分协议条目选中显式 HTTPS 端点。[组合优先级测试](https://github.com/ora-space/desktop/blob/8c6ade51b9fee2b873a3c4d6ffff3619fd9f972d/crates/utils/src/http/host_proxy/windows.rs#L80)验证仅 HTTP 时直连、通用代理生效和显式 HTTPS 优先，并断言无效 HTTPS 端点报错。[隔离 Windows 正式包请求矩阵](https://github.com/ora-space/circus/issues/1711#issuecomment-7298164088) 分别观测到通用项与显式 HTTPS 项独占 CONNECT。混用时 WinHTTP 会展开通用项，保留显式 HTTPS 项的优先级。 |

依据 [D2](../../../decisions/desktop/network-proxy/0-follow-system-proxy-for-desktop-egress.md#d2-跟随系统按目标解析)。

## GNOME HTTPS Falls Back To The HTTP Proxy When Its Host Is Empty

风险是缺少 HTTPS 主机时绕过已配置的 HTTP 代理。GNOME 选择 System 模式，GIO 可读取持久后端，系统代理为手动模式，HTTPS 主机为空，HTTP 和 SOCKS 主机各自指向有效且可观察的代理。对未命中绕过规则的非回环 HTTPS 目标触发连接检查。

| 验证义务 | 证据 |
| --- | --- |
| HTTPS 使用 HTTP 代理，连接检查报告系统代理。HTTP 和 SOCKS 同时存在时，禁止改用 SOCKS 或直连。 | Covered。[GNOME GSettings 测试](https://github.com/ora-space/desktop/blob/097bbaaa522a6bee6f57a7ad1c3c3cfe36972d68/crates/utils/src/http/host_proxy/linux.rs#L165)断言 HTTPS 主机为空时读取 HTTP 端点。[GNOME Shell 与持久 dconf 的安装包验收](https://github.com/ora-space/circus/issues/1699#issuecomment-7274765524)在 HTTP 与 SOCKS 均配置的场景观察到更新检查仅向 HTTP 代理发 CONNECT。 [GNOME 正式 deb 设置页验收](https://github.com/ora-space/circus/issues/1741#issuecomment-7336876232)在同一配置下显示系统代理和 HTTP 204，只有 HTTP 代理收到 CONNECT 和 GET。 |
| 填入有效 HTTPS 主机后，HTTPS 优先走该端点。 | Covered。同一 GSettings 测试断言显式 HTTPS 端点优先于 HTTP。[GNOME Shell 与持久 dconf 的安装包验收](https://github.com/ora-space/circus/issues/1699#issuecomment-7274765524)观察到更新检查只向 HTTPS 条目指定的代理发 CONNECT。 [GNOME 正式 deb 设置页验收](https://github.com/ora-space/circus/issues/1741#issuecomment-7336876232)显示系统代理和 HTTP 204，只有显式 HTTPS 条目的代理收到 CONNECT 和 GET。 |
| 清空 HTTPS 和 HTTP 主机且保留有效 SOCKS 配置时，HTTPS 走 SOCKS 代理。 | Covered。[GNOME Shell 与持久 dconf 的安装包验收](https://github.com/ora-space/circus/issues/1699#issuecomment-7274765524)在清空两个 HTTP 系列主机后观察到更新检查对 SOCKS 代理发起以实际 HTTPS 主机为目标的请求。 [GNOME 正式 deb 设置页验收](https://github.com/ora-space/circus/issues/1741#issuecomment-7336876232)显示系统代理和 HTTP 204，只有 SOCKS5 代理收到目标地址和 GET。 |
| 保留有效 HTTPS 端点，将已填写主机的 SOCKS 端口改为 `0` 后，连接检查报告配置错误，不向 HTTPS 代理或目标发出请求。 | Covered。[GNOME Shell 与持久 dconf 的安装包验收](https://github.com/ora-space/circus/issues/1699#issuecomment-7274765524)观察到更新检查报告无效 SOCKS 端口，且当次检查没有连接任何测试监听器。 [GNOME 正式 deb 设置页验收](https://github.com/ora-space/circus/issues/1741#issuecomment-7336876232)报告无效的 GNOME SOCKS 端口。所有代理和可达的直连目标均未收到请求。 |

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
| 关闭代理的源不读取或解析宿主代理设置，忽略环境及 Git 代理并直连；同批另一源的代理配置失败不阻塞它。 | Covered。[市场端到端测试第 3b 步](https://github.com/ora-space/desktop/blob/30b80c8788dbcbd5b0eca23b77660a6904d495d6/e2e/tests/plugin_marketplace.rs#L1006-L1041)验证代理配置损坏时，同批只有启用代理的源失败，显式直连源仍刷新到新版本。[Git 直连测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/backend/src/proxy.rs#L257)覆盖忽略 Git 代理。[直连市场源与 Pack 联合测试](https://github.com/ora-space/desktop/blob/fc7d615f0057d466b3308478b94af171acfdf612/e2e/tests/plugin_marketplace/source_proxy.rs#L24)同时配置环境及 Git 代理，验证同步和签名下载到达各自源站，两个代理均无连接。[Pack 测试夹具](https://github.com/ora-space/desktop/blob/30b80c8788dbcbd5b0eca23b77660a6904d495d6/e2e/tests/plugin_marketplace/source_proxy.rs#L43-L57)为生产 Git 子进程隔离全局和系统配置。 |
| 开启代理的源跟随宿主模式，系统未配置或绕过时直连，出错时报告失败；Git 和下载都符合源策略。 | Covered。[手动代理验收](https://github.com/ora-space/circus/issues/1635)观察到 Git 与包下载实际经过已保存代理。[Git 测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/backend/src/proxy.rs#L297)覆盖系统无代理时的初始跳转。[市场端到端回归](https://github.com/ora-space/desktop/blob/8c6ade51b9fee2b873a3c4d6ffff3619fd9f972d/e2e/tests/plugin_marketplace.rs#L754)断言选路失败时 Git 与下载均报告失败，直连监听器均未收到连接。 [市场 System 端到端测试](https://github.com/ora-space/desktop/blob/0b832507d674478f0d0168912a15021e36bad501/e2e/tests/plugin_marketplace/source_proxy.rs#L60-L231)在隔离的非 GNOME Linux 环境中，开启代理的市场源在 System 无环境代理或命中 `no_proxy` 时，Git 同步和签名包请求均直达各自的 HTTPS 源站。两组均未使用 Git 配置的代理，命中绕过时环境代理也未收到连接。将 `no_proxy` 改成不匹配的值后，同一个环境代理收到两条路径的 CONNECT，两个源站均收到对应请求。 |
| 允许的跳转按新目标选路，不能逐跳选路时报告拒绝，跳转也不能扩大源站凭据的转发范围。 | Covered。[宿主下载逐跳测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/crates/utils/src/http/tests.rs#L342)覆盖重定向时重新选路。[签名下载回归](https://github.com/ora-space/desktop/blob/8c6ade51b9fee2b873a3c4d6ffff3619fd9f972d/crates/utils/src/http/tests.rs#L690)观察到 S3 原站收到签名，302 目标没有收到连接。[Git 跳转回归](https://github.com/ora-space/desktop/blob/fc7d615f0057d466b3308478b94af171acfdf612/crates/backend/src/proxy.rs#L383)验证代理选路无法逐跳重算时拒绝跳转。[Pack 与 S3 联合测试](https://github.com/ora-space/desktop/blob/fc7d615f0057d466b3308478b94af171acfdf612/e2e/tests/plugin_marketplace/source_proxy.rs#L24)从真实 Pack 安装入口观察到签名仅发到 S3 源站，302 目标未收到连接。 |

依据 D2–D3。使用可观察代理和目标区分直连、代理及未发请求。

## Proxy Check Reports Route And Authentication Failures

风险是把直连响应或 HTTP 407 误报成代理可用，或者在提示中暴露手动凭据。

从设置页测试未保存的有效手动配置、系统和直连模式，再对返回 407 的代理发起更新和市场请求。

| 验证义务 | 证据 |
| --- | --- |
| 测试报告实际路由且不保存草稿，分别显示系统、环境、手动和直连。 | Covered。[设置验收 ④](https://github.com/ora-space/circus/issues/1556#issuecomment-7209378995)观察到手动代理实际请求、路由报告一致且草稿未落库。[连接检查测试](https://github.com/ora-space/desktop/blob/0585acdbdee07c6ff80d62d8bdcddaeac4859cc8/apps/desktop/src-tauri/src/network_proxy/tests.rs#L187)覆盖跳转后的报告。[设置页回归](https://github.com/ora-space/desktop/blob/8c6ade51b9fee2b873a3c4d6ffff3619fd9f972d/packages/app-shell/src/features/settings/proxy-settings.test.tsx#L863)覆盖四种返回路由的展示及草稿不保存。[Windows 安装包设置命令验收](https://github.com/ora-space/circus/issues/1699#issuecomment-7274414305)覆盖 Manual 和 Direct 的实际请求，[Linux 安装包设置页验收](https://github.com/ora-space/circus/issues/1706#issuecomment-7297276880)对照四种路由的实际请求和页面通知，并核对 Manual 与 Direct 验证前后的 SQLite 代理偏好一致。 |
| 测试、更新和市场均将代理 407 报告为代理认证失败；不会误报连通、尝试 Windows 集成代理认证、回退直连或显示凭据。 | Covered。[连接检查](https://github.com/ora-space/desktop/blob/62408518377206dd7026c40d34744e12097c204e/apps/desktop/src-tauri/src/network_proxy/tests.rs#L318-L408)覆盖 HTTP 代理请求与 HTTPS CONNECT，使用手动凭据时发送 Basic，无凭据时首个 CONNECT 无认证头，并报告不含凭据的代理认证失败。[市场 Git 同步与包下载](https://github.com/ora-space/desktop/blob/7d6084f565c06a8451d2cdc0415d53ef297ea756/e2e/tests/plugin_marketplace/source_proxy.rs#L225-L389)分别通过生产入口验证有凭据时首个 CONNECT 恰好携带预期的 Basic 认证头、无凭据时不带认证头，两种配置均报告不含凭据的代理认证失败。[旧版 Git/cURL 文案回归](https://github.com/ora-space/desktop/blob/0b832507d674478f0d0168912a15021e36bad501/crates/backend/src/proxy.rs#L403-L409)断言旧版 CONNECT 407 文案仍归类为代理认证失败。连接检查、[市场代理观察器](https://github.com/ora-space/desktop/blob/7d6084f565c06a8451d2cdc0415d53ef297ea756/e2e/tests/plugin_marketplace/source_proxy.rs#L441-L511)和[更新器代理观察器](https://github.com/ora-space/desktop/blob/0b832507d674478f0d0168912a15021e36bad501/apps/desktop/src-tauri/src/update/service.rs#L996-L1028)在同一次 407 中提供 Negotiate、NTLM 和 Basic。[更新清单](https://github.com/ora-space/desktop/blob/0b832507d674478f0d0168912a15021e36bad501/apps/desktop/src-tauri/src/update/service.rs#L711-L757)和[更新包下载](https://github.com/ora-space/desktop/blob/0b832507d674478f0d0168912a15021e36bad501/apps/desktop/src-tauri/src/update/service.rs#L1053-L1108)都验证有凭据和无凭据时首个 CONNECT 的认证头，以及不含凭据或查询参数的 407 失败诊断。从发出 407 到操作结束后 150 毫秒，原连接无后续数据、代理无新连接、源站无直连。[Windows 定向回归](https://github.com/ora-space/desktop/actions/runs/46833392155/job/143295808755)在该 PR 的测试合并版本上，连接检查、市场传输、有凭据更新包下载、无凭据更新包下载及涵盖两种凭据配置的更新清单各通过 1 项，市场父进程确认子进程恰好通过 1 项，该子进程覆盖两种凭据配置。Desktop #891 评审时将 Git 的 `http.proxyAuthMethod` 改为 `anyauth`，仅运行 Linux 的用例仍通过。Windows 定向作业提供了该平台收到集成认证挑战后的连接观测。[隔离 Windows 正式包请求矩阵](https://github.com/ora-space/circus/issues/1711#issuecomment-7298164088)验证更新清单收到同样的挑战后报告 407，唯一的 CONNECT 未发送认证头，且无重试或直连。|

依据 D2、D4。应同时观测请求及可见提示。
