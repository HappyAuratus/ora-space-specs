# 正式版发布前的检查核心用例

依据[发正式版前由 CI 检查日志已合入 main，且每个主线提交都有交代](../../../decisions/desktop/release-notes/20261224-release-checks-and-commit-coverage.md)。
下文的 D 编号和不变量编号都指这篇 ADR。ADR 为 `implemented`。
证据固定在 desktop 提交 [`a9a2a4a1`](https://github.com/ora-space/desktop/commit/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1)，路径相对 desktop 仓库根目录，行号指 `Deno.test` 的起始行。
30 项义务中 22 项 `Covered`、6 项 `Partial`、2 项 `Missing`。`desktop-build` 工作流还没有实际发版验证。

| 不变量 | 用例 | 状态 |
|---|---|---|
| 1、2、4、5、7 | [Stable Releases Build Only From Main With Complete History](#stable-releases-build-only-from-main-with-complete-history) | Partial |
| 3、4、5、6 | [Every Main Commit Is Accounted For Before A Release](#every-main-commit-is-accounted-for-before-a-release) | Partial |
| 8 | [The Release Draft Shows The Notes As Written](#the-release-draft-shows-the-notes-as-written) | Partial |

## Stable Releases Build Only From Main With Complete History

### 风险

日志只提交在 tag 上时，`main` 缺少这一版的日志，之后所有版本的历史里都看不到它。检查误伤预发布或测试构建，则会挡住日常工作。

### 前置状态

`main` 上有多个正式版的 tag 和日志。可以分别制造：tag 指向主线之外的提交；tag 指向已合并 PR 分支上的提交；手动发布时
同名 tag 指向另一个主线提交；手动发布时 `tag` 写成 `0.10.0`、`v0.10.0+yellow` 或留空；缺少 v0.7.0 之后某个
正式版的日志。

### 触发

推送正式版 tag、推送预发布 tag、手动运行并发布、手动运行但不发布、本地打包、打黄区包。

### 必须成立

- 上述每种问题单独出现时，正式版的发布在构建之前失败，不产出安装包，也不创建或修改 Release 草稿。
- 提交在 `main` 第一父链上、tag 指向它，而且历史日志齐全时，这两项通过。
- 预发布 tag、不发布的手动运行、本地打包和黄区包不做这些检查；带 `--tag` 的打包仍按根决策检查日志文件。

### 禁止结果

- 已合并 PR 分支上的提交因为是 `main` 的祖先而通过。
- 从一个提交构建的安装包，挂到指向另一个提交的 tag 上，包括构建期间才推送的 tag。
- 不规范的 tag 跳过检查，仍产出正式版本号的安装包。
- 检查需要访问 GitHub 接口，或把本地打包也纳入检查。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 主线之外的提交和 PR 分支上的提交都被拒绝 | [`scripts/release-checks.test.ts:308`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L308) `a stable release needs a mainline commit and its tag` | `Covered` |
| 手动发布时，tag 与实际构建的提交不一致被拒绝 | [`scripts/release-checks.test.ts:308`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L308) `a stable release needs a mainline commit and its tag` | `Covered` |
| 构建期间同名 tag 被推到别的提交时，不创建草稿也不上传 | [`scripts/release-draft.test.ts:159`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-draft.test.ts#L159) `a tag pushed elsewhere during the build stops the save`；远端 tag 的解析见 [`scripts/release-draft.test.ts:176`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-draft.test.ts#L176) `the remote tag is resolved to its commit` | `Covered` |
| tag 不存在时，先在构建的提交上创建再存草稿；创建时被别人抢先推到别的提交，就不创建草稿也不上传 | [`scripts/release-draft.test.ts:99`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-draft.test.ts#L99) `a missing tag is created before the draft`；[`scripts/release-draft.test.ts:113`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-draft.test.ts#L113) `a tag that wins the race decides whether to go on` | `Covered` |
| 手动发布时，不规范的 tag 被拒绝 | [`scripts/release-checks.test.ts:387`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L387) `only canonical release tags are accepted`：只验证解析函数，发布前检查用它解析 tag；没有从手动发布入口验证 | `Partial` |
| 手动发布没有填 tag 时被拒绝 | [`scripts/release-checks.test.ts:387`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L387) `only canonical release tags are accepted`：空字符串被解析函数拒绝；工作流脚本里的判断没有自动测试 | `Partial` |
| 缺少任一应有的历史日志时被拒绝 | [`scripts/release-checks.test.ts:333`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L333) `a stable release needs the notes of every tag since v0.7.0` | `Covered` |
| 检查失败时不构建、不创建或修改草稿 | 尚无：由 `desktop-build.yml` 的任务依赖和条件保证，没有实际触发过 | `Missing` |
| 预发布 tag 和不发布的手动运行不受影响 | [`scripts/release-checks.test.ts:308`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L308) `a stable release needs a mainline commit and its tag`：预发布 tag 直接通过。不发布的手动运行跳过检查由工作流条件决定，没有测试 | `Partial` |
| 本地打包和黄区包不受影响 | 尚无：打包脚本不调用这些检查，没有专门的测试 | `Missing` |
| 主线和历史日志的检查只用本地 git 和仓库文件 | [`scripts/release-checks.test.ts:308`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L308) `a stable release needs a mainline commit and its tag`：在没有远端的临时仓库里运行 | `Covered` |

### 决策依据

ADR D1，不变量 1、2、4、5、7。

## Every Main Commit Is Accounted For Before A Release

### 风险

日志有文件、格式也对，但漏掉了大部分改动；或者日志 PR 之后又合入的改动没有人核对。

### 前置状态

上一个正式版之后，`main` 有 merge 合入、squash 合入、直接推送的提交，以及只改 `release-notes/` 的提交。清单可以分别制造：漏掉中间或
末尾的一个提交、清单为空、重复一个提交、列出范围外的提交、`through` 缺失或早于 PR 的分叉点、`entries` 为空数组或超出日志条数、`entries` 和
`omit` 都有或都没有、原因为空或只有空白。另有一个上一版 tag 在 `main` 第一父链之外的历史，与 v0.9.0 相同。

### 触发

提交待发布版本的日志 PR；提交回填 v0.9.0 及更早版本的 PR；更正已发布版本的日志；日志分支分出后到打开 PR 前、送审后、
日志 PR 合并后，`main` 各合入一项改动，然后发布正式版；
在本地列出未交代的提交。

### 必须成立

- 上述每种清单问题单独出现时，待发布版本的 PR 检查不通过，并指出是哪个提交或哪一项。
- 除“`through` 早于分叉点”只在 PR 上判断外，同样的问题进入 `main` 后，发布前检查也不通过。
- 日志分支已同步到的 `main` 里，末尾的提交漏写时，PR 检查就不通过，不留到发布前。
- 分支从 B 分出、C（改了 `release-notes/` 之外的文件）随后合入而分支没有再同步时，不论 C 在打开 PR 之前还是之后合入，`through` 为 B 且没有列出 C 的清单都通过 PR 检查，但没有
  补上 C 就发布时，发布前检查不通过；分支同步到 C 之后，PR 检查也不通过。
- 上一版 tag 在第一父链之外时，范围从该 tag 已包含的最后一个主线提交之后开始；v0.9.0 的 tag 不动，下一版仍可通过。
- 回填 v0.9.0 及更早版本的日志不要求清单；更正高于 v0.9.0 的已发布版本时，只检查清单格式和序号。
- 没有 PR 号的提交同样要交代。
- 只改 `release-notes/` 的提交不要求列出；同时改了其他文件的要列出。合并提交按相对第一父提交的变更判断，结果与 squash 合入相同。
- 本地命令列出的提交与 CI 判定缺少的一致。

### 禁止结果

- 有提交没有交代，正式版仍开始构建。
- 清单被当成日志读取，或进入安装包、`latest.json`、Release 正文。
- 检查自动改写日志或清单。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| PR 检查：每种清单问题都失败并指明位置，包括空清单、空 `entries` 和漏掉末尾的提交 | [`scripts/release-checks.test.ts:162`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L162) `a list that does not match main fails both checks`；字段问题见 [`scripts/release-checks.test.ts:441`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L441) `a coverage list with … is rejected` | `Covered` |
| PR 检查：`through` 早于分叉点时失败；分支同步到新的提交后，漏掉它也失败 | [`scripts/release-checks.test.ts:192`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L192) `a pull request answers for the main it has synced, a release for all` | `Covered` |
| 分支分出后、打开 PR 前或送审后合入的提交不使 PR 检查失败，没有补上时发布前检查失败 | [`scripts/release-checks.test.ts:192`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L192) `a pull request answers for the main it has synced, a release for all` | `Covered` |
| PR 检查：待发布、已发布、v0.9.0 及更早三类版本各按规则处理 | [`scripts/release-checks.test.ts:294`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L294) `published and older versions keep their range closed`；待发布版本见 [`scripts/release-checks.test.ts:126`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L126) `a covered version passes both checks` | `Covered` |
| PR 检查只用本地 git 和仓库文件 | [`scripts/release-checks.test.ts:126`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L126) `a covered version passes both checks`：在没有远端的临时仓库里运行 | `Covered` |
| 发布前检查：每种清单问题都失败并指明位置，包括空清单和空 `entries` | [`scripts/release-checks.test.ts:162`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L162) `a list that does not match main fails both checks`；字段问题见 [`scripts/release-checks.test.ts:441`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L441) `a coverage list with … is rejected` | `Covered` |
| 发布前检查：`through` 之后合入、没有交代的改动被拦下，只改 `release-notes/` 的放行 | [`scripts/release-checks.test.ts:192`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L192) `a pull request answers for the main it has synced, a release for all`；[`scripts/release-checks.test.ts:126`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L126) `a covered version passes both checks` | `Covered` |
| 发布前检查只用本地 git 和仓库文件 | [`scripts/release-checks.test.ts:126`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L126) `a covered version passes both checks`：在没有远端的临时仓库里运行 | `Covered` |
| merge、squash、直接推送三种合入方式都要交代；合并提交是否只改日志，按第一父提交判断 | [`scripts/release-checks.test.ts:278`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L278) `only commits that change nothing but notes are exempt`；[`scripts/release-checks.test.ts:126`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L126) `a covered version passes both checks` | `Covered` |
| 上一版 tag 在第一父链之外时范围正确，v0.9.0 之后的下一版可以通过 | [`scripts/release-checks.test.ts:126`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L126) `a covered version passes both checks`：v0.9.0 的 tag 在主线之外 | `Covered` |
| 本地命令与 CI 使用同一套规则 | [`scripts/release-checks.test.ts:126`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L126) `a covered version passes both checks`：补全清单前列出全部提交，补全后为空；清单提前列出 `through` 之后的提交时，两处结论一致，见 [`scripts/release-checks.test.ts:235`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L235) `a commit listed after through is open everywhere` | `Covered` |
| 清单不进入安装包、`latest.json` 和 Release 正文 | [`scripts/release-checks.test.ts:126`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L126) `a covered version passes both checks`：内置日志和更新清单；Release 正文见 [`scripts/release-body.test.ts:10`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-body.test.ts#L10) `the Release text lists every entry by language and category`。只验证各自的数据来源，没有检查实际的安装包和 Release | `Partial` |

归类是否正确、原因是否成立没有自动检查，由 AI 核对和 PR 审核负责，不登记为证据。

### 决策依据

ADR D2、D3，不变量 3–6。

## The Release Draft Shows The Notes As Written

### 风险

Release 正文为空或与应用内日志不一致；日志里的字符被当成 Markdown，显示走样、生成链接或提醒到无关的人。

### 前置状态

本版日志包含多个分类，有的分类没有条目；条目里有 `@`、`#`、反引号、方括号、尖括号、网址等字符。

### 触发

正式版的发布工作流创建 Release 草稿。

### 必须成立

- 正文包含本版日志的全部条目，中文在前、英文在后，按重要、新功能、改进、修复分组，没有条目的分组不出现。
- 渲染后的文字与日志一致。
- Release 保持草稿状态，由人公开。
- 正文只在新建草稿时写入。重跑工作流只替换安装包，不论 Release 是否已公开，正文都不变。
- 重跑时，草稿若来自别的提交，工作流失败，草稿保持原样。
- 转义后的正文超过 GitHub 的长度上限时，不构建，而不是截断。

### 禁止结果

- 正文出现日志里没有的内容，或出现核对清单。
- 日志内容生成链接、标题、图片或对用户的提醒。
- 工作流自动公开 Release。

### 验证义务与证据

| 验证义务 | 直接证据 | 状态 |
|---|---|---|
| 全部条目按语言和分类出现，空分组不出现 | [`scripts/release-body.test.ts:10`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-body.test.ts#L10) `the Release text lists every entry by language and category` | `Covered` |
| 特殊字符原样显示，不生成链接或提醒 | [`scripts/release-body.test.ts:105`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-body.test.ts#L105) `GitHub shows … as written`：断言转义结果。GitHub 的实际渲染是实现时人工核对的，没有自动测试 | `Partial` |
| 正文过长、GitHub 无法完整显示时，PR 检查和构建前检查都拒绝 | [`scripts/release-checks.test.ts:255`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-checks.test.ts#L255) `notes whose Release text would be cut fail both checks` | `Covered` |
| Release 公开后重跑，正文不变；查询时还是草稿、写入前才公开的也一样 | [`scripts/release-draft.test.ts:128`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-draft.test.ts#L128) `a rerun never writes the text of an existing Release`：写入命令都不带正文 | `Covered` |
| 还是草稿时重跑，只替换安装包，正文不变 | [`scripts/release-draft.test.ts:128`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-draft.test.ts#L128) `a rerun never writes the text of an existing Release` | `Covered` |
| 草稿来自别的提交时拒绝复用，草稿保持原样 | [`scripts/release-draft.test.ts:144`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-draft.test.ts#L144) `a draft of another commit is left as it was` | `Covered` |
| 工作流只创建草稿 | [`scripts/release-draft.test.ts:79`](https://github.com/ora-space/desktop/blob/a9a2a4a1a3bc663ebd2edb24cb270602c1776fe1/scripts/release-draft.test.ts#L79) `a new draft gets its text, its commit and every package`：创建命令带 `--draft`；没有实际触发过工作流 | `Partial` |

### 决策依据

ADR D4，不变量 8。
