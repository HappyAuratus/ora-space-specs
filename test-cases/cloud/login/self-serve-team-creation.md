# 自助建团队：开关、创建即管理员、至少一个管理员、找回与预设

依据 [自助建团队](../../../decisions/cloud/login/20261201-self-serve-team-creation.md)（`implemented`）。下文的 D 编号与不变量编号都指
这篇决策。证据按 cloud `4ef8d11d` 登记；路径相对 cloud 仓库根目录，`v2-server/internal/store/` 的测试需要
`TEST_DATABASE_URL`。

## Any Signed-In User Creates A Team And Becomes Its Owner

- 风险：建出的团队没有管理员或缺初始内容；建团队要求已有成员身份，没有团队的人仍然什么都做不了；重试建出两个团队。
- 前置状态：开关打开；一个不属于任何团队的已登录账号；另一个已属于团队 X 的账号。
- 触发：两人各自新建团队；同一个 `Idempotency-Key` 重试（含并发重试）；同一个键换名称；创建者退出该团队后用原键重试；
  初始化中途失败；名称为空白；名称与已有团队相同。
- 必须成立：建出团队，调用者在同一事务里成为 `owner`，团队带默认协作空间和内置 Agent；第一人还没领过 starter skill，在新团队
  里领到，第二人已在 X 领过，新团队里不再发放；第二人同时属于
  X 和新团队；同键重试（含并发）返回同一个团队；换名称返回 `409 idempotency_conflict`；退出后重试返回 `409 team_left`，不建团队、
  不返回该团队信息；中途失败什么都不留下，之后同键重试能建出；空白名称被拒绝；重名照常建出。
- 禁止结果：没有管理员或缺初始内容的团队；同键重试建出第二个团队；退出后重试重新加入或看到该团队；重名导致失败或透露已有团队；
  同一账号第二次领 starter skill。
- 验证义务与证据：**Partial**
  - 创建即管理员、初始内容、starter skill 按账号一次、重名与多团队：`v2-server/internal/store/teams_test.go` 的
    `TestCreateTeamMakesTheCreatorItsOwner`、`TestConcurrentTeamCreationSeedsStarterSkillsOnce`；HTTP 层见
    `v2-server/internal/server/teams_test.go` 的 `TestCreateTeamOverHTTP`（含空白名称 `400 invalid_name`）。
  - 幂等：`v2-server/internal/store/teams_test.go` 的 `TestCreateTeamIsIdempotentPerKey`（含同键换名称返回 `ErrKeyReused`、键按人区分）、
    `TestConcurrentRetriesOfOneKeyCreateOneTeam`。
  - 退出后重试：`v2-server/internal/store/teams_test.go` 的 `TestReplayAfterLeavingTheCreatedTeam`；HTTP 层 `409 team_left` 见 `v2-server/internal/server/teams_test.go` 的
    `TestReplayAfterLeavingIsTeamLeft`。
  - 中途失败不留痕：`v2-server/internal/store/teams_test.go` 的 `TestCreateTeamLeavesNothingWhenInitializationFails`（提交时才失败，断言团队、成员关系、
    空间、Agent、幂等记录都不存在，之后同键重试建出一次）。
  - 前端带幂等键、结果未知时用原键重试：`frontend-v2/src/app/teams/teams.test.tsx` 的
    `retries an unanswered creation with the same name and key, and a refused one with a new key`、
    `keeps the name and key for a retry when creation times out`。
  - 缺口：同键换名称只在 store 层断言 `ErrKeyReused`，没有 HTTP 用例断言它映射为 `409 idempotency_conflict`。
- 决策依据：D1、D6、D7，不变量 1、2、6。

## The Self-Serve Switch Closes Every Team-Creation Route

- 风险：运维关掉开关后仍有接口能建团队；开关写错值时按某个默认值启动。
- 前置状态：分别以不设、`true`、`false` 和非法值设置 `V2_SELF_SERVE_TEAMS` 启动，部署版和开发版各一次。
- 触发：启动；读取前端用于显示入口的开关值；调用新建团队接口。
- 必须成立：不设时视为 `true`；非法值拒绝启动；`false` 时新建团队返回 `403 self_serve_teams_disabled`，前端不显示入口，已有团队
  不受影响；两种登录方式行为一致。
- 禁止结果：`false` 时任何 HTTP 接口建出团队。
- 验证义务与证据：**Partial**
  - 取值解析（不设为 `true`，`1`、`yes`、`False`、` true` 被拒绝）：`v2-server/admin_invite_test.go` 的
    `TestSelfServeTeamsSetting`。
  - 部署版经真实启动接线：`v2-server/self_serve_teams_startup_test.go` 的
    `TestSelfServeTeamsFollowTheEnvironmentUnderIDaaS`（`V2_LOGIN=huawei-idaas`，不设、`true`、`false` 三种取值下
    `/auth/providers` 的 `selfServeTeams` 与建团队的 `201` / `403`）。
  - 关闭时接口拒绝且不建出团队：`v2-server/internal/server/teams_test.go` 的 `TestSelfServeTeamsCanBeTurnedOff`；
    前端不显示入口：`frontend-v2/src/app/teams/teams.test.tsx` 的
    `offers no team creation where the server turned it off, and points the email login at its invitations`。
  - 缺口：非法值只在解析层断言，没有经启动入口断言拒绝启动；开关关闭时已有团队照常可用没有直接断言；开发版（`email`）
    没有经真实启动接线的用例，只在 HTTP 层用选项关闭。
- 决策依据：D2，不变量 3。

## A Team Always Keeps At Least One Owner

- 风险：成员退出、降级或移出后团队没有管理员，只能靠部署者介入；并发操作绕过检查。
- 前置状态：团队有两个管理员 A、B 和一个成员 C。
- 触发：A 把 C 提为管理员再降回；B 自己退出；A 试图降级自己、退出或被移出；A、B 同时互相降级或同时退出；非管理员调整角色。
- 必须成立：只剩 A 时，A 的退出、降级和被移出都返回 `409 last_owner` 且不生效；B 退出后成员关系和小队编组结束，历史保留，
  账号仍能登录；两个有效管理员同时互相降级或同时退出时，至多一个操作成功；非管理员不能调整角色。唯一的管理员被停用后，
  普通成员退出返回 `409 last_owner` 且保留成员关系；经找回有了有效管理员后可以退出。
- 禁止结果：退出、降级或移出让团队失去最后一个有效管理员；团队没有有效管理员时仍允许成员退出。
- 验证义务与证据：**Covered**
  - 最后一个管理员不能降级、退出或被移出，互相降级至多一个成功：`v2-server/internal/store/teams_test.go` 的
    `TestTeamAlwaysKeepsAnOwner`；并发的退出、降级互相等待：同一文件的 `TestOwnerChangesWaitForEachOther`（第二个连接持有
    未提交的变更，确认对方在等锁后再提交）。
  - 只计有效管理员、没有有效管理员时谁都不能退出：`v2-server/internal/store/teams_test.go` 的 `TestRecoveredOwnerKeepsTheTeamManaged`、
    `TestNobodyLeavesATeamWithoutAnActiveOwner`。
  - 退出后账号仍能登录、历史保留：`v2-server/internal/store/invite_links_test.go` 的
    `TestRemoveMemberKeepsTheAccountAndTheLastOwner`，`v2-server/internal/server/invite_links_test.go` 的
    `TestRemovedMemberStillSignsInByEmail`。
  - HTTP 层的 `409 last_owner` 与非管理员不能调整角色：`v2-server/internal/server/teams_test.go` 的
    `TestMemberRolesAndLeavingOverHTTP`。
- 决策依据：D3，不变量 4、7。

## An Owner Link Lets A Current Member Take Over Atomically

- 风险：唯一管理员停用后，团队里的人打开找回链接却仍不是管理员；只打开链接就被升权或消耗链接；同一条管理员链接让两人升级；
  普通成员链接被已是成员的人消耗。
- 前置状态：团队唯一的管理员已停用；`admin-invite` 生成了一条管理员链接；另有一条普通成员链接；重名团队存在。
- 触发：用团队 id 运行 `admin-invite`；用重名的名称运行；现有成员 M 只打开管理员链接不确认；M 确认“接任管理员”；另一成员再用
  同一条；两人并发确认；M 打开普通成员链接；确认一条过期的管理员链接。
- 必须成立：按 id 生成链接，重名时按名称被拒绝并列出候选；M 只打开时链接不消费、角色不变，页面提供“接任管理员”；M 确认后在同一
  事务里消费链接并成为管理员；后到者和过期链接被拒绝、角色不变；普通成员链接对已是成员的人不消耗；没有 HTTP 接口能生成管理员链接。
- 禁止结果：打开链接（不确认）就升权或消耗链接；一条管理员链接让两个账号成为管理员；无效链接改变角色；普通成员链接被已是成员的人消耗。
- 验证义务与证据：**Partial**
  - 只打开不消费、确认后接任、用过和过期的链接被拒绝、普通成员链接不被成员消耗：`v2-server/internal/store/teams_test.go` 的
    `TestOwnerLinkLetsAMemberTakeOver`；HTTP 层见 `v2-server/internal/server/teams_test.go` 的 `TestOwnerLinkTakeOverOverHTTP`。
  - 接任撞上并发退出仍以管理员身份加入且只消费一次：`v2-server/internal/store/teams_test.go` 的 `TestOwnerLinkTakeoverSurvivesAConcurrentLeave`。
  - 按 id 指定、`-list`、重名按名称被拒绝并列出候选：`v2-server/admin_invite_test.go` 的 `TestAdminInviteNamesATeamByID`。
  - 前端先确认再接任：`frontend-v2/src/app/teams/teams.test.tsx` 的 `lets a member take over through an owner link after confirming`。
  - 缺口：两人并发确认同一条管理员链接只按顺序断言，没有并发用例；“没有 HTTP 接口能生成管理员链接”没有直接断言。
- 决策依据：D4、D7，不变量 5、9。

## Startup Presets Only Seat An Account The First Time

- 风险：开发版重启后把退出的预设成员拉回团队、把降级的预设管理员恢复权限；去掉名称唯一约束后带预设的启动失败，或预设找错
  同名团队。
- 前置状态：分别准备空库和仍有名称唯一约束、已含演示团队的旧库。空库场景中，`users.json` 预设管理员 P 和两个成员 Q、R。
- 触发：空库首次启动后，P 先把 R 提升为管理员，再由 R 将 P 降为成员，Q 自己退出。随后将演示团队改名、创建一个使用其原名的
  团队，修改 P 的预设显示名，新增预设账号 S，再重启。旧库场景单独执行升级并启动。
- 必须成立：首次启动 P、Q、R 按预设入队。重启后 Q 仍不在团队，P 仍是成员且显示名随预设更新，S 只加入原演示团队。旧库升级后照常
  启动，原演示团队补上稳定标识，已有成员和角色不变。
- 禁止结果：重启撤销退出或角色调整；预设按名称落到别的团队；升级后启动失败。
- 验证义务与证据：**Partial**
  - 预设只在首次写入时入队，再次加载预设时保留退出与角色调整，按稳定标识定位改名后的演示团队：`v2-server/internal/store/teams_test.go` 的
    `TestPresetSeatsAnAccountOnlyOnce`。
  - 旧库迁移：`v2-server/internal/store/migrate_test.go` 的 `TestSelfServeTeamsMigrationUpgradesExistingData`（开发版、部署版、
    未标记三种库，按团队核对名称、角色和演示标识）。
  - 首个预设管理员交接退出后仍能选出接任者并初始化演示项目（新库）：`v2-server/internal/store/teams_test.go` 的 `TestDemoBootstrapMemberOutlivesTheFirstPreset`、`v2-server/demo_test.go` 的
    `TestPrepareDemoKeepsOneRealProjectAcrossRestarts`。
  - 缺口：旧开发库升级后，从服务启动入口加载 `users.json` 并完成演示初始化，尚无直接证据；迁移用例只核对迁移后的数据。
- 决策依据：D3、D7，不变量 8。
