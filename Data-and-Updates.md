# 数据与每周更新 · Data & updates

## 来源 · Sources

目录现在有 24 个来源，中文来源和国际来源各占一半左右。 · The catalogue draws on 24 sources, about half Chinese and half international.

### 中文来源 · Chinese sources

| 来源 Source | 收什么 What it contributes | 条目 Entries* |
| --- | --- | ---: |
| Sobereva 博客 | Multiwfn 深度长文、方法论与官方博文目录 | 762 |
| 计算化学公社 | 论坛帖（经 Sobereva 博文目录交叉收录，见下） | 299 |
| X-MOL 学术平台 | 文献追踪、学科频道与学术工具 | 65 |

### 国际来源 · International sources

| 来源 Source | 收什么 What it contributes | 条目 Entries* |
| --- | --- | ---: |
| 最新期刊论文 · Crossref | JCTC、JCIM、JCC、npj Comput. Mater. 等 22 种期刊的新论文；JCP、PCCP、JPC 等综合期刊只收理论与计算类 | 176 |
| arXiv 化学物理 | chem-ph 最新预印本，加上计算物理里讲分子与化学的部分 | 100 |
| CCL 计算化学列表 | 历史最久的邮件列表归档、软件与资源索引 | 99 |
| GROMACS 论坛 | 官方论坛（Discourse 公开接口） | 90 |
| matsci.org 材料模拟论坛 | LAMMPS、OVITO、pymatgen、ASE 等程序的官方论坛 | 86 |
| Matter Modeling Stack Exchange | 材料与分子模拟问答（官方 API，CC BY-SA） | 80 |
| Chemistry Stack Exchange · 计算化学 | computational-chemistry 标签的问答（官方 API，CC BY-SA） | 80 |
| 官方软件与数据库 | 主流软件官网与权威数据库目录（逐站实测可达才收录） | 80 |
| 化学信息学博客 | RDKit 博客、Pat Walters、Noel O'Boyle、ChEMBL 等 | 68 |
| 主流程序发布说明 | xtb、PySCF、Psi4、CP2K、OpenMM、LAMMPS、RDKit、MACE 等 22 个程序的新版本（GitHub API） | 66 |
| Henry Rzepa 博客 | 化学结构、反应机理与计算 | 60 |
| ChemRxiv 计算化学 | 理论与计算化学预印本（经 Crossref，见下） | 50 |
| Computational Chemistry Highlights | 计算化学新论文的精选点评 | 50 |
| Psi4 论坛 | 官方论坛 | 40 |
| Avogadro 论坛 | 官方论坛 | 40 |
| AiiDA 论坛 | 官方论坛 | 40 |
| Molecular Modeling Basics | Jan Jensen 的分子模拟博客 | 40 |
| Psi-k 社区公告 | 欧洲电子结构社区的职位、研讨会与学校 | 40 |
| GitHub 开源项目 | 计算化学开源仓库（按 Star 排序） | 40 |
| MolSSI 新闻与活动 | 新闻、研讨会、培训与职位 | 30 |

### 人工整理 · Curated

| 来源 Source | 收什么 What it contributes | 条目 Entries* |
| --- | --- | ---: |
| ChemDB Atlas | 数据库与研究资源目录（17 类） | 214 |

\* 2026-11-06 快照的数字。同一网址出现在多个来源时会合并成一条，所以合计（2,639 条）小于各来源相加。 · *Counts from the 2026-11-06 snapshot; the same URL from several sources is merged, so the total (2,639) is smaller than the sum.*

## 每周四自动更新 · Weekly refresh

GitHub Actions 每周四 13:00 UTC（北京时间 21:00）运行 [`refresh-data.yml`](https://github.com/FelixJiashengFu/chem-research-molastria/blob/main/.github/workflows/refresh-data.yml)：

1. 先跑爬虫的离线单元测试，再由 `maintenance/` 里的 Python 爬虫抓取各来源，与 Atlas 目录合并、去重。某个来源这周抓不到时，沿用它上周的条目。
2. `tools/hub-chemrxiv.ts` 通过 Crossref 补上 ChemRxiv 计算化学预印本。
3. `tools/check-catalogue.mjs` 检查新快照：总数比上周少 15% 以上、某个来源变成 0 条或消失、ChemRxiv 缺失，或者快照文件大到页面不该加载，都会让这次更新失败，网站继续用上周的数据。
4. `tools/train-models.mjs` 对照 Hugging Face 核对训练 Agent 页的模型链接与下载量。
5. 通过检查后提交快照并发布网站。

网状查询、统一搜索和各页的数字都从快照现算，所以不用另外维护。

Every Thursday at 13:00 UTC the crawler's unit tests run, the sources are crawled (a source that fails keeps last week's entries), ChemRxiv is added through Crossref, and a guard rejects a snapshot that shrinks by more than 15%, loses a source, lacks ChemRxiv or grows too large; in that case last week's data stays live. The same workflow re-checks the models on the training page against Hugging Face.

## 每周精选 · Weekly Picks

每周一 12:00–20:00 UTC 之间，账号服务从 ChemRxiv、arXiv 化学物理和 JCTC / JCP / PCCP / JPCL 的新论文里挑出约十篇，每篇配一句点评，生成新的一期。概览和前五篇公开在 [digest/](https://molastria.com/digest/) 和首页卡片上，完整一期与邮件推送给 Pro。它不进目录快照。

Every Monday between 12:00 and 20:00 UTC the account service builds a new issue of about ten papers with one-line comments. The overview and first five are public; the full issue and the email are Pro. Weekly Picks is not part of the catalogue snapshot.

## 收录边界 · What is and is not stored

- 只收标题、短摘要和原文链接；全文、更新日期与使用许可以原站为准。Stack Exchange 内容是 CC BY-SA，卡片上带作者与原帖链接。
- **计算化学公社**原站对程序有人机验证，所以论坛帖经 Sobereva 官方博文目录交叉引用收录，不直接抓取。
- **ChemRxiv** 官网对程序返回 Cloudflare 验证，本站不绕过，改用 Crossref 的公开数据（前缀 10.26434），按关键词筛出计算化学相关的预印本。
- 国际来源都走官方 API、RSS 或 Discourse 的公开 JSON 接口。
- Atlas 目录可以列出需要订阅或注册的数据库入口，这不表示本站抓取了它们的内容。
- 预印本雷达是实时检索，不进快照。

Only titles, short excerpts and links are kept (Stack Exchange content is CC BY-SA and credited on each card). Sites that challenge automated clients are not bypassed: the forum is indexed through Sobereva's cross-reference list, and ChemRxiv comes from Crossref's public data. International sources use official APIs, RSS or Discourse's public JSON.

## 想加一个来源？ · Suggesting a source

在 [Issues](https://github.com/FelixJiashengFu/chem-research-molastria/issues) 里写上网址、它能提供什么、是否有公开接口或 RSS。

Open an Issue with the URL, what it offers, and whether it has a public API or feed.
