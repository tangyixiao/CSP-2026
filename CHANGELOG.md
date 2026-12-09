# Changelog / 更新记录

Dates use **Asia/Shanghai (UTC+8)**. Website/docs updates and archive-material changes are recorded separately. This initial history indexes every merged PR through [the documentation baseline](https://github.com/tangyixiao/CSP-2026/commit/0e528e1b44c7afed73fd4524859ad7e844ed1ad7) and the published archive release, as checked on 2026-11-12. Source-authentication scope remains in [SOURCES.md](SOURCES.md).

日期采用北京时间。网站改版、说明更新与归档资料入库分别记录；网站功能变化不代表归档发布包已经更新。未合并的草稿不计入已发布记录；资料核验进度见[核验表](docs/verification-progress.md#papers)。本次文档增补建立 FAQ、核验表、校验指南和维护导航；之后的版本应在相应日期续写。

## 2026-12-09

### 网站、文档与维护 / Website, documentation and maintenance

- Publish the [J-group long-form piece](docs/j-group-2026-round2-zh-CN.md) on CSP-J 2026 Round 2 submissions, and its [evidence record](docs/source-records/j-group-materials-20261209.md). The piece reads the four J problems against the official statement (copied verbatim into an archived submission) and the 180 official test-data pairs. The central finding is that the long answer tables circulating in `card` are the answers to samples 3–6 rather than to any test point: their keys are the sample inputs, two of the four keys match no official test point at all, and no table equals any official answer file. It also counts the 70 files over the 100 KiB source limit, the 12.5 million comment characters, and the four base64 fragments that reassemble into a truncated copy of the statement PDF. / 发布 J 组专题长文与证据档：以归档内逐字抄下的官方题面与 180 对官方测试数据为基准。核心结论是 `card` 里流传的四张长答案表是样例 3–6 的答案而不是任何测试点的答案 —— 键是样例输入的 `(n, m)`，四个键里两个不撞任何官方测试点，31 个长表族无一与官方答案文件相同；另统计超 100 KiB 源码上限的 70 份文件、1,245 万注释字符，以及四段 base64 拼出的一份残卷题面 PDF。

## 2026-11-26

### 网站、文档与维护 / Website, documentation and maintenance

- [PR #72](https://github.com/tangyixiao/CSP-2026/pull/72): publish the [S-group long-form piece](docs/s-group-2026-round2-zh-CN.md) on CSP-S 2026 Round 2 submissions, and its [evidence record](docs/source-records/s-group-materials-20261124.md). The piece reads four S problems against the official statement (extracted from an archived PDF) and the 180 official test-data pairs, separating sample answers from test-point answers. It also adds a chapter counting hostile language in comments (289 files, 1,033 lines, classified by target) and comparing those files with the candidates who copied the exam rules into their comments. / 发布 S 组专题长文与证据档：以归档内 PDF 提取的官方题面与 180 对官方测试数据为基准，把样例答案与测试点答案分开陈述；另加一章统计注释里的暴戾语言（289 份文件、1,033 行，按指向分类），并与抄了考场规则的选手文件做交叉对照。

## 2026-11-22

### 网站、文档与维护 / Website, documentation and maintenance

- Publish the [Round 2 certificate notice](https://noi.cn/xw/2026-11-19/949286.shtml) on the homepage, results page and news list. Mark the expired Round 1 notice as historical. / 首页、成绩页及相关新闻同步第二轮证书公告，第一轮已截止的公告移入历史。
- Document the [Hebei source checks](docs/source-records/hebei-20261107.md), [Zhejiang J/S package comparison](docs/source-records/zhejiang-package-comparison-20261122.md) and [official test data verification](docs/official-test-data-verification.md). / 补充河北来源页、浙江 J/S 供包比对和官方测试数据校验索引。

## 2026-11-21

### 网站、文档与维护 / Website, documentation and maintenance

- [PR #68](https://github.com/tangyixiao/CSP-2026/pull/68): sample discover entries dynamically from the catalog with scope filters and refresh, and expand/collapse the remaining root regions with dynamic labels. / 发现视图改为按范围随机抽取阅读建议并支持换一批，根首页其余地区卡片可展开收起并动态显示数量。

## 2026-11-13

### 归档资料 / Archive materials

- [PR #57](https://github.com/tangyixiao/CSP-2026/pull/57): replace both Round 2 Gym adaptations with unchanged 13-page contest-layout PDFs, retaining covers, rules and file I/O; label Round 1 references and missing originals. / 第二轮 J/S 更换为各 13 页原赛版式 PDF；第一轮参考副本与原版缺口分别标注。

## 2026-11-12

### 网站、文档与维护 / Website, documentation and maintenance

- [PR #66](https://github.com/tangyixiao/CSP-2026/pull/66): shared scoped random/reader navigation and direct search-hit focus in complete folders. / 统一随机与阅读范围，支持命中文件定位。
- [PR #65](https://github.com/tangyixiao/CSP-2026/pull/65): task-based usage copy, explicit formatter actions and actionable failure messages. / 按任务整理文案、明确格式化动作和失败提示。
- [PR #64](https://github.com/tangyixiao/CSP-2026/pull/64): compact nationwide browse indexes, one Appearance menu and revised Chinese/English copy. / 精简全国汇总索引、统一外观入口并梳理中英文文案。
- [PR #63](https://github.com/tangyixiao/CSP-2026/pull/63): clarify that both 13-page Round 2 contest-layout PDFs are already obtained and await publication. / 第二轮原赛版已取得，发布进度单独记录。
- [PR #62](https://github.com/tangyixiao/CSP-2026/pull/62): add folded FAQ, verification/collection progress, dated history, checksum examples and maintainer navigation. / 补充本次五项文档。
- [PR #61](https://github.com/tangyixiao/CSP-2026/pull/61): Sync bilingual READMEs with the published branding and reader behavior
- [PR #60](https://github.com/tangyixiao/CSP-2026/pull/60): Unify site branding, navigation and J/S task filters

## 2026-11-11

### 网站、文档与维护 / Website, documentation and maintenance

- [PR #59](https://github.com/tangyixiao/CSP-2026/pull/59): Add content-aware previews, hex viewing, and editable formatter settings
- [PR #58](https://github.com/tangyixiao/CSP-2026/pull/58): Browse complete contestant folders across nationwide and province scopes
- [PR #56](https://github.com/tangyixiao/CSP-2026/pull/56): Add bilingual README artwork, paper PDFs, and all-region image previews

## 2026-11-10

### 网站、文档与维护 / Website, documentation and maintenance

- [PR #55](https://github.com/tangyixiao/CSP-2026/pull/55): Replace the actual homepage and align NOI and Classic Plus appearances
- [PR #54](https://github.com/tangyixiao/CSP-2026/pull/54): Implement the approved illustrated archive browser
- [PR #53](https://github.com/tangyixiao/CSP-2026/pull/53): Add national archive browsing, optional reader views, and provenance

## 2026-11-08

### 网站、文档与维护 / Website, documentation and maintenance

- [PR #52](https://github.com/tangyixiao/CSP-2026/pull/52): fix: download large files through CORS-enabled Raw endpoints
- [PR #51](https://github.com/tangyixiao/CSP-2026/pull/51): feat: add bilingual Pages preview and archive downloads
- [PR #45](https://github.com/tangyixiao/CSP-2026/pull/45): docs: index Qinghai Junior and Senior archives

### 归档资料与发布 / Archive materials and releases

- [archive-2026-11-08](https://github.com/tangyixiao/CSP-2026/releases/tag/archive-2026-11-08): publish 29 region ZIPs, `SHA256SUMS` and `release-index.json`. / 发布 29 个地区 ZIP、校验清单和发布索引。
- [PR #50](https://github.com/tangyixiao/CSP-2026/pull/50): archive(cq): add 2611 Junior contestant files
- [PR #49](https://github.com/tangyixiao/CSP-2026/pull/49): archive(cq): add 2470 Senior contestant files
- [PR #48](https://github.com/tangyixiao/CSP-2026/pull/48): archive: preserve 22 original source-named binary submissions
- [PR #47](https://github.com/tangyixiao/CSP-2026/pull/47): archive(ah): restore 11 missing Senior contestant files
- [PR #46](https://github.com/tangyixiao/CSP-2026/pull/46): content: supplement attributed Luogu similarity materials
- [PR #44](https://github.com/tangyixiao/CSP-2026/pull/44): archive: add Qinghai Senior contestant sources
- [PR #43](https://github.com/tangyixiao/CSP-2026/pull/43): archive: add Qinghai Junior contestant sources
- [PR #42](https://github.com/tangyixiao/CSP-2026/pull/42): Add Hainan CSP-J 2026 contestant sources

## 2026-11-07

### 网站、文档与维护 / Website, documentation and maintenance

- [PR #41](https://github.com/tangyixiao/CSP-2026/pull/41): Simplify the code workbench with reusable Primer components
- [PR #40](https://github.com/tangyixiao/CSP-2026/pull/40): Add a source browser, Monaco comparisons, and GitHub-login comments
- [PR #39](https://github.com/tangyixiao/CSP-2026/pull/39): Remove an unsupported Shandong coverage qualifier
- [PR #38](https://github.com/tangyixiao/CSP-2026/pull/38): Index the Hebei source archives
- [PR #35](https://github.com/tangyixiao/CSP-2026/pull/35): Use English names for repository metadata paths
- [PR #30](https://github.com/tangyixiao/CSP-2026/pull/30): Update the index after pending archive PRs

### 归档资料与发布 / Archive materials and releases

- [PR #37](https://github.com/tangyixiao/CSP-2026/pull/37): Archive Hebei CSP-S 2026 source files
- [PR #36](https://github.com/tangyixiao/CSP-2026/pull/36): Archive Hebei CSP-J 2026 source files
- [PR #34](https://github.com/tangyixiao/CSP-2026/pull/34): Add SH J contestant source code
- [PR #33](https://github.com/tangyixiao/CSP-2026/pull/33): Add Sichuan CSP-J 2026 contestant sources
- [PR #32](https://github.com/tangyixiao/CSP-2026/pull/32): Add Liaoning CSP-J 2026 contestant sources
- [PR #31](https://github.com/tangyixiao/CSP-2026/pull/31): Add Yunnan CSP-J 2026 contestant sources
- [PR #29](https://github.com/tangyixiao/CSP-2026/pull/29): Restore missing contestant source files
- [PR #28](https://github.com/tangyixiao/CSP-2026/pull/28): Add AH J contestant source code
- [PR #27](https://github.com/tangyixiao/CSP-2026/pull/27): Add SD J contestant source code
- [PR #26](https://github.com/tangyixiao/CSP-2026/pull/26): Add SX J contestant source code
- [PR #25](https://github.com/tangyixiao/CSP-2026/pull/25): Add JX J contestant source code
- [PR #24](https://github.com/tangyixiao/CSP-2026/pull/24): Add HI S contestant source code
- [PR #23](https://github.com/tangyixiao/CSP-2026/pull/23): Add GD S contestant source code
- [PR #22](https://github.com/tangyixiao/CSP-2026/pull/22): Add GD J contestant source code
- [PR #21](https://github.com/tangyixiao/CSP-2026/pull/21): Add Inner Mongolia CSP-S 2026 contestant sources
- [PR #20](https://github.com/tangyixiao/CSP-2026/pull/20): Add Inner Mongolia CSP-J 2026 contestant sources
- [PR #19](https://github.com/tangyixiao/CSP-2026/pull/19): Add Heilongjiang CSP-S 2026 contestant sources
- [PR #18](https://github.com/tangyixiao/CSP-2026/pull/18): Add Heilongjiang CSP-J 2026 contestant sources
- [PR #17](https://github.com/tangyixiao/CSP-2026/pull/17): Add Xinjiang CSP-S 2026 contestant sources
- [PR #16](https://github.com/tangyixiao/CSP-2026/pull/16): Add Xinjiang CSP-J 2026 contestant sources
- [PR #15](https://github.com/tangyixiao/CSP-2026/pull/15): Add Jilin CSP-S 2026 contestant sources
- [PR #14](https://github.com/tangyixiao/CSP-2026/pull/14): Add Jilin CSP-J 2026 contestant sources
- [PR #13](https://github.com/tangyixiao/CSP-2026/pull/13): Add Shanghai CSP-S 2026 contestant sources
- [PR #12](https://github.com/tangyixiao/CSP-2026/pull/12): Add Fujian CSP-S 2026 contestant sources
- [PR #11](https://github.com/tangyixiao/CSP-2026/pull/11): Add Fujian CSP-J 2026 contestant sources
- [PR #10](https://github.com/tangyixiao/CSP-2026/pull/10): Add Gansu CSP-S 2026 contestant sources
- [PR #9](https://github.com/tangyixiao/CSP-2026/pull/9): Add Gansu CSP-J 2026 contestant sources
- [PR #8](https://github.com/tangyixiao/CSP-2026/pull/8): Add Shanxi CSP-S 2026 contestant sources
- [PR #7](https://github.com/tangyixiao/CSP-2026/pull/7): Add Jiangxi CSP-S 2026 contestant sources
- [PR #6](https://github.com/tangyixiao/CSP-2026/pull/6): Add Yunnan CSP-S 2026 contestant sources
- [PR #5](https://github.com/tangyixiao/CSP-2026/pull/5): Archive Guizhou CSP-S contestant sources
- [PR #4](https://github.com/tangyixiao/CSP-2026/pull/4): Archive Guizhou CSP-J contestant sources
- [PR #3](https://github.com/tangyixiao/CSP-2026/pull/3): Archive Beijing CSP-J contestant sources
- [PR #2](https://github.com/tangyixiao/CSP-2026/pull/2): Flatten contestant code directories
- [PR #1](https://github.com/tangyixiao/CSP-2026/pull/1): Import Guangxi Senior contestant files

