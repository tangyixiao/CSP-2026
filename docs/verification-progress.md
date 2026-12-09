# 资料核验与征集进度 / Verification and collection progress

最近更新为 **2026-12-09（Asia/Shanghai）**，本次新增 J 组专题长文与证据档；2026-11-26 的 S 组专题、2026-11-22 那批复核的河北、浙江和官方测试数据记录继续有效。第二轮 PDF 的核对记录见 [PR #57](https://github.com/tangyixiao/CSP-2026/pull/57)，其余地区条目沿用 2026-11-12 的核对记录。

The **2026-12-09 (Asia/Shanghai)** update adds the J-group long-form piece and its evidence record; the 2026-11-26 S-group piece, the 2026-11-22 Hebei, Zhejiang and official test-data checks still stand. The Round 2 PDF record remains dated 2026-11-13, and the other regional entries retain their 2026-11-12 checks.

状态口径 / Status definitions:

- **已收录 / Present**：仓库保存了该副本或目录。
- **副本／资料包核对 / Copy or supplied-package check**：记录了哈希、页数、清单或文件比对；具体范围见证据。
- **官方发布来源核验 / Official-source verification**：核实官方原始发布入口与该文件的对应关系。
- **候选未上线 / Draft candidate**：仍在未合并分支，不属于当前正式资料。

<a id="papers"></a>

## 试题 PDF / Paper PDFs

| 材料 / Material | 当前版本 / Edition | 已记录发布入口 / Recorded entry | 校验记录 / Check record | 核验状态 / Status | 待补材料 / Needed |
| --- | --- | --- | --- | --- | --- |
| 第一轮 J / Round 1 J | 第三方公开副本，9 页 / third-party copy, 9 pages | [Very2](https://very2.cn/?id=88) | [`j1` 元数据 / metadata](../papers/sources.json)、[SHA256SUMS](../papers/SHA256SUMS) | 下载副本信息已记录；官方发布源未认证 / Copy recorded; official origin unauthenticated | 第一轮原版与官方附件入口 / Round 1 original and official attachment entry |
| 第一轮 S / Round 1 S | 社区排印版含答案，14 页 / community typeset copy with answers, 14 pages | [AKCode / CSP First Round](https://www.cspfirstround.com/papers/csp-s-2026/round-1) | [`s1` 元数据 / metadata](../papers/sources.json)、[SHA256SUMS](../papers/SHA256SUMS) | 下载副本信息已记录；官方发布源未认证 / Copy recorded; official origin unauthenticated | 第一轮原版与官方附件入口 / Round 1 original and official attachment entry |
| 第二轮 J / Round 2 J | 原赛版式，13 页，文件输入输出 / contest layout, 13 pages, file I/O | 选手资料包对应副本；官方原始入口待补 / Contestant-distributed copy; direct official entry needed | [`j2` 元数据 / metadata](../papers/sources.json)、[SHA256SUMS](../papers/SHA256SUMS) | 原排版与供包对应核对已有记录 / Layout and package correspondence checked | 官方原始附件入口 / Direct official attachment entry |
| 第二轮 S / Round 2 S | 原赛版式，13 页，文件输入输出 / contest layout, 13 pages, file I/O | 选手资料包对应副本；官方原始入口待补 / Contestant-distributed copy; direct official entry needed | [`s2` 元数据 / metadata](../papers/sources.json)、[SHA256SUMS](../papers/SHA256SUMS) | 原排版与供包对应核对已有记录 / Layout and package correspondence checked | 官方原始附件入口 / Direct official attachment entry |

四份清单记录的 `officialOriginAuthenticated` 均为 `false`。第二轮已采用原赛版式和文件输入输出。文件大小、页数、SHA-256 和供包核对证据见 [sources.json](../papers/sources.json)。

All four manifest entries set `officialOriginAuthenticated` to `false`. Round 2 preserves the contest layout and file I/O. The manifest records file identity and package-comparison evidence.

### 第二轮原赛版：已接入资料页 / Round 2 contest-layout files: available in the library

第二轮 J/S 的原赛版文件**已经取得**，各 13 页，供包中对应 PDF 的核对已有记录。文件本身已齐备。当前流程状态如下：

| 环节 / Stage | 状态 / Status | 记录 / Record |
| --- | --- | --- |
| 文件取得 / Acquisition | 已取得 / Obtained | [J：13 页原赛版 / J contest-layout PDF](https://github.com/tangyixiao/CSP-2026/blob/8dcabd96dc2878d7cd52ca6bd788d91efd3d15bb/papers/round-2/csp-j-2026.pdf)、[S：13 页原赛版 / S contest-layout PDF](https://github.com/tangyixiao/CSP-2026/blob/8dcabd96dc2878d7cd52ca6bd788d91efd3d15bb/papers/round-2/csp-s-2026.pdf) |
| 供包对应核对 / Supplied-package correspondence | 已有核对记录 / Checks recorded | [PR #57 的比对范围与记录 / Comparison scope and record](https://github.com/tangyixiao/CSP-2026/pull/57) |
| 资料页接入 / Library integration | 试题阅读和下载入口均采用 13 页原赛版式副本 / Reading and download entries use the 13-page contest-layout copies | [PR #57](https://github.com/tangyixiao/CSP-2026/pull/57)；部署结果见该 PR 的检查记录 / Deployment results are recorded in the PR checks |
| 官方原始发布入口 / Direct official publication entry | 待补 / Needed | 文件取得及供包对应核对不等同于官方来源认证 / Acquisition and supplied-package correspondence are separate from official-source authentication |

Both 13-page Round 2 J/S contest-layout files are available in the paper library, with recorded correspondence checks against contestant-distributed PDFs. Direct official publication evidence is still needed.

<a id="regions"></a>

## 地区材料与官方数据 / Regional materials and official data

| 材料 / Material | 已记录入口 / Entry | 校验记录与状态 / Recorded checks and status | 待补材料 / Needed |
| --- | --- | --- | --- |
| 浙江 J/S / Zhejiang | [官方网页记录 / Publication record](../ZJ/sources/web-sources.md)、[J/S 供包比对 / Package comparison](source-records/zhejiang-package-comparison-20261122.md) | 原包大小和 MD5 与发布记录一致，16,863 个文件的路径和字节均已核对 / Both ZIP sizes and MD5 values and all 16,863 archived paths and blobs matched | 本轮供包比对已完成 / Package comparison complete |
| 河北 J/S / Hebei | [独立地区来源页 / Regional source record](source-records/hebei-20261107.md) | 供包、随附 MD5 和两组导入数据已经汇总，12,392 个入库路径及其 Git 对象已复核 / Supplied packages, MD5 lists and import counts are documented, with 12,392 archived paths and their blobs rechecked | 原始公开发布入口 / Original public distribution entry |
| 海南 J / Hainan | [地区记录](../HI/sources/j-archive.md) | 供包及内部 MD5 记录；未升级为独立官方认证 / Supplied package/internal MD5 record, without independent official authentication | 独立官方发布证据 / Independent official publication evidence |
| 重庆 J/S / Chongqing | [J 记录](../CQ/sources/j-archive.md)、[S 记录](../CQ/sources/s-archive.md) | 聚合供包及文件比对范围已记录 / Supplied aggregate package and comparison scope recorded | 原分发来源的独立证据 / Independent original-distributor evidence |
| 青海 J/S / Qinghai | [J 记录](../QH/sources/j-archive.md)、[S 记录](../QH/sources/s-archive.md) | 社区供包已记录；没有独立官方 MD5 清单 / Community attachment recorded; no independent official MD5 listing | 官方入口或独立清单 / Official entry or independent manifest |
| 广西 S / Guangxi | [来源索引](../SOURCES.md#contestant-files-and-official-material) | 已记录与本地提供包比对；原分发来源未独立核验 / Local supplied-package comparison recorded; original distributor unverified | 可追溯来源记录 / Traceable original source |
| 其他已收录地区 / Other present regions | [来源索引](../SOURCES.md) | 各地区的官方来源与核验记录待集中汇总 / Directory presence and consolidated source authentication have different scopes | 按地区、组别补来源与核验记录 / Region/group-specific source and check records |
| J/S 官方测试数据 / Official test data | [统一获取与校验索引 / Download and verification index](official-test-data-verification.md) | 两组官方附件、原包 SHA-256 和文件级清单已汇总，360 个输入与答案文件已复核 / Official links, ZIP digests and manifests are indexed, with all 360 inputs and answers rechecked | 本轮索引已完成 / Index complete |
| S 组专题长文与证据档 / S-group long-form piece and evidence record | [长文 / Long-form piece](s-group-2026-round2-zh-CN.md)、[证据档 / Evidence record](source-records/s-group-materials-20261124.md) | 逐条断言落到文件路径、物理行号与 blob；官方题面由归档内 PDF 提取，官方 180 对测试数据参与比对；「样本 vs 测试点」三层关系与已撤回判断均记录 / Every claim is located by path, line and blob; the official statement is extracted from an archived PDF and the 180 official test-data pairs are used as ground truth, with the sample-versus-test-point relationship and retracted claims recorded | 无（结论范围内的边界已写在第 9 节）/ None within the stated scope; limits are listed in §9 |
| J 组专题长文与证据档 / J-group long-form piece and evidence record | [长文 / Long-form piece](j-group-2026-round2-zh-CN.md)、[证据档 / Evidence record](source-records/j-group-materials-20261209.md) | 逐条断言落到文件路径、物理行号与 blob；官方题面取自归档内一份逐字抄下的提交，官方 180 对测试数据参与比对；四张长答案表判定为样例答案的证据链与三处已纠正事实均记录 / Every claim is located by path, line and blob; the official statement is taken from an archived verbatim copy and the 180 official test-data pairs are used as ground truth, with the evidence chain that identifies four long tables as sample answers and three corrected facts recorded | 无（结论范围内的边界已写在第 10 节）/ None within the stated scope; limits are listed in §10 |

<a id="collection"></a>

## 征集清单 / Collection requests

- **宁夏、香港、澳门 J/S**：核对当天的 58 个组别目录中没有 `NX-J/S`、`HK-J/S`、`MO-J/S`。请提供原始发布入口或可追溯供包及 SHA-256。 / Ningxia, Hong Kong and Macao J/S were absent from the 58-group catalog checked that day; provide a publication entry or traceable supplied package with SHA-256.
- **第一轮 J/S 原版 PDF 与官方发布入口**。 / Round 1 J/S original PDFs and official publication entries.
- **第二轮官方原始附件入口**：J/S 各 13 页原赛版文件已取得，供包对应核对已有记录；此处征集的是官方来源证据，发布记录见 PR #57。 / Round 2 direct official attachment entries: both 13-page files are already obtained with recorded package correspondence; this request is for official-origin evidence, with publication tracked in PR #57.
- **已有地区的独立来源页、官方清单与核验记录**；保持原目录、文件名、字节与版本差异。 / Independent regional records, official manifests and comparison evidence; retain original paths, names, bytes and differing versions.

提交材料请按 [CONTRIBUTING.md](../CONTRIBUTING.md) 说明提供地区／组别、发布入口或供包来源、版本、哈希和已完成检查；公开报告中不要包含密码或凭据。 / Follow the contribution guide with region/group, origin, revision, hashes and completed checks; keep passwords and credentials out of public reports.

维护本表时同步 [SOURCES.md](../SOURCES.md)、[试题说明](../papers/README.md) 与中英文 README 的摘要。 / Keep the source index, paper guide and bilingual README summaries aligned when this status changes.
