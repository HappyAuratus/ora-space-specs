# 插件 Registry 核心测试用例

本目录是插件分发与来源派生 Namespace 的 reviewer 风险导航图。它记录需要长期守住的系统承诺，
以及这些承诺是否已有直接、可信的可执行证据；它不是测试函数目录，也不负责登记所有单元测试、
表驱动输入或底层 adapter conformance 测试。

架构边界和不变量来自
[插件分发根决策](../../../../decisions/desktop/plugin/registry/0-registry-distribution.md) 与
[来源派生 Namespace 决策](../../../../decisions/desktop/plugin/registry/20260831-source-derived-namespace.md)，
以及 [Source 级插件包获取决策](../../../../decisions/desktop/plugin/registry/20260904-source-configured-artifact-retrieval.md)。
原 [本地 pack 与隐藏条目索引决策](../../../../decisions/desktop/plugin/registry/20260915-local-pack-installation-and-hidden-listings.md)
已 `superseded`，对应 pack 用例改挂到
[Extension Pack 核心测试用例](../extension-pack/README.md)。
namespace 相关的身份、绑定与去重规则以来源派生 Namespace 决策为准。来源展示与市场标签规则以
[插件来源展示决策](../../../../decisions/desktop/plugin/registry/20261127-plugin-origin-presentation.md)为准，插件内子项的来源文字以
[包含子项的插件展示来源插件](../../../../decisions/desktop/plugin/registry/20261216-contained-item-source-presentation.md)为准。

## 阅读与维护规则

- 核心用例按业务风险组织，不按单元测试、集成测试或 crate 组织。
- 一个核心用例可以由纯类型测试、repository 测试、跨 crate 集成测试与端到端测试共同证明。
- 只有在测试失败会直接说明某项验证义务不成立时，才把该测试列为代表性证据。
- 文件路径与用例标题共同构成稳定引用；代表性测试可以在 doc comment 中引用它们。
- 改变状态、转换条件、副作用顺序、ownership、恢复、持久化或兼容行为时，必须检查相关核心用例
  及其证据状态。

## 证据状态

| 状态 | 含义 |
|---|---|
| `Covered` | 已有测试直接证明完整验证义务。 |
| `Partial` | 已有测试证明部分路径或较低层规则，但尚未证明完整系统承诺。 |
| `Missing` | 尚未找到直接证明该验证义务的代表性测试。 |

`Partial` 和 `Missing` 是对当前证据边界的如实记录，不代表相关实现一定错误。新增测试后应更新
证据表；删除或弱化代表性测试时也必须同步更新。

## 当前基准用例

### [artifact-retrieval.md](artifact-retrieval.md)

- [Existing Sources Migrate to Direct HTTPS Without Changing Their Identity](artifact-retrieval.md#existing-sources-migrate-to-direct-https-without-changing-their-identity)
- [Retrieval Mode and Release Locator Must Form One Valid Download Source](artifact-retrieval.md#retrieval-mode-and-release-locator-must-form-one-valid-download-source)
- [S3 SigV4 Requests Stay Source-Scoped and Keep Integrity Verification](artifact-retrieval.md#s3-sigv4-requests-stay-source-scoped-and-keep-integrity-verification)
- [Source Editing Must Treat the S3 Credential Pair as Write-Only State](artifact-retrieval.md#source-editing-must-treat-the-s3-credential-pair-as-write-only-state)

### [identity-and-namespace.md](identity-and-namespace.md)

- [Namespace Derivation From a Canonical Source URL Is a Frozen Compatibility Contract](identity-and-namespace.md#namespace-derivation-from-a-canonical-source-url-is-a-frozen-compatibility-contract)
- [A Source's Namespace Binding Survives Deletion and Re-Adding Under an Equivalent URL](identity-and-namespace.md#a-sources-namespace-binding-survives-deletion-and-re-adding-under-an-equivalent-url)
- [Installed Package Namespace Comes From the Install Directory, Never From the Manifest](identity-and-namespace.md#installed-package-namespace-comes-from-the-install-directory-never-from-the-manifest)
- [Same-Identifier Entries From Different Sources Must Coexist Without Shadowing](identity-and-namespace.md#same-identifier-entries-from-different-sources-must-coexist-without-shadowing)
- [Manifest Schema Must Ignore Unknown Fields While Still Rejecting Missing Required Ones](identity-and-namespace.md#manifest-schema-must-ignore-unknown-fields-while-still-rejecting-missing-required-ones)

### [ownership-continuity.md](ownership-continuity.md)

- [Uninstalling a Plugin Must Clear Every Ownership Row Its Full Plugin ID Wrote](ownership-continuity.md#uninstalling-a-plugin-must-clear-every-ownership-row-its-full-plugin-id-wrote)
- [Agent Identity and Session Resolution Must Key Off the Full Canonical Plugin ID](ownership-continuity.md#agent-identity-and-session-resolution-must-key-off-the-full-canonical-plugin-id)
- [A Session Bound to an Unavailable Agent Can Continue After Switching Agents](ownership-continuity.md#a-session-bound-to-an-unavailable-agent-can-continue-after-switching-agents)

### [install-time-package-validation.md](install-time-package-validation.md)

- [Marketplace Install Must Validate the Package's Own Manifest Before Committing](install-time-package-validation.md#marketplace-install-must-validate-the-packages-own-manifest-before-committing)
- [Package Identity Must Match the Listing Before It Is Committed](install-time-package-validation.md#package-identity-must-match-the-listing-before-it-is-committed)
- [Failed Installs Must Leave No Package or Cache Residue](install-time-package-validation.md#failed-installs-must-leave-no-package-or-cache-residue)
- [Same Name and Version From Different Sources Must Not Share a Cache Path](install-time-package-validation.md#same-name-and-version-from-different-sources-must-not-share-a-cache-path)
- [Package Content Failures Must Surface as Actionable Field Errors](install-time-package-validation.md#package-content-failures-must-surface-as-actionable-field-errors)
- [Reinstall quarantines only proven corrupt blocking versions](install-time-package-validation.md#reinstall-quarantines-only-proven-corrupt-blocking-versions)
- [Failed recovery can be retried and startup sweeps only quarantine](install-time-package-validation.md#failed-recovery-can-be-retried-and-startup-sweeps-only-quarantine)
- [Update converges after cleanup or projection failures](install-time-package-validation.md#update-converges-after-cleanup-or-projection-failures)
- [A scan retries stopped runtimes independently of a reinstall](install-time-package-validation.md#a-scan-retries-stopped-runtimes-independently-of-a-reinstall)
- [Plugin mutations reject concurrent entry before side effects](install-time-package-validation.md#plugin-mutations-reject-concurrent-entry-before-side-effects)
- [Disjoint Plugin Mutations Must Isolate Shared Resources](install-time-package-validation.md#disjoint-plugin-mutations-must-isolate-shared-resources)
- [Pack Mutation Admission Must Cover Every Member Until Cleanup](install-time-package-validation.md#pack-mutation-admission-must-cover-every-member-until-cleanup)
- [Plugin Action Entry Points Must Follow The Complete Conflict Set](install-time-package-validation.md#plugin-action-entry-points-must-follow-the-complete-conflict-set)

### [origin-presentation.md](origin-presentation.md)

- [Plugin Origin Is a Plugin-Level Attribute Carried by Every Origin-Bearing Response](origin-presentation.md#plugin-origin-is-a-plugin-level-attribute-carried-by-every-origin-bearing-response)
- [Marketplace Labels Are Computed at Query Time and Unique Within the Comparison Set](origin-presentation.md#marketplace-labels-are-computed-at-query-time-and-unique-within-the-comparison-set)
- [All Origin-Bearing Responses Agree on the Label for the Same Source](origin-presentation.md#all-origin-bearing-responses-agree-on-the-label-for-the-same-source)
- [Missing or Unreadable Bindings Degrade Origin Without Failing the Query](origin-presentation.md#missing-or-unreadable-bindings-degrade-origin-without-failing-the-query)
- [Adding a Same-Name Source Changes Labels but Never Plugin Identity](origin-presentation.md#adding-a-same-name-source-changes-labels-but-never-plugin-identity)

### [contained-item-source-presentation.md](contained-item-source-presentation.md)

- [Skills of Different Plugins Never Share a Source Line](contained-item-source-presentation.md#skills-of-different-plugins-never-share-a-source-line)
- [Cut-Off Names and Sources Remain Readable in Full](contained-item-source-presentation.md#cut-off-names-and-sources-remain-readable-in-full)
- [Pack Attribution Follows the Ownership Journal and Survives Delisting](contained-item-source-presentation.md#pack-attribution-follows-the-ownership-journal-and-survives-delisting)

[按市场源默认安装插件](source-default-installs.md)覆盖来源授权、主动卸载记忆和下载期间的并发保护。
