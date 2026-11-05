# 数据与每周更新 · Data & updates

## 来源 · Sources

| 来源 Source | 收什么 What it contributes | 条目 Entries* |
| --- | --- | ---: |
| Sobereva 博客 | 量子化学、波函数分析、Multiwfn 等深度教程 | 762 |
| 计算化学公社 | 论坛帖（经 Sobereva 博文目录交叉收录，见下） | 299 |
| ChemDB Atlas | 人工整理的数据库与研究资源目录（187 条，16 类） | 167 |
| CCL 计算化学列表 | 邮件列表与资源索引 | 99 |
| X-MOL 学术平台 | 学科频道与平台工具入口 | 65 |
| arXiv 化学物理 | 最新预印本 | 50 |
| ChemRxiv 计算化学 | 最新预印本（经 Crossref，见下） | 50 |
| 最新期刊论文 · Crossref | 计算化学期刊的新论文 | 46 |
| GitHub 开源项目 | 计算化学开源仓库 | 40 |
| 官方软件与数据库 | 软件和数据库官网 | 29 |

\* 2026-11-05 快照的数字。同一网址出现在多个来源时会合并成一条，所以合计（约 1,600 条）小于各来源相加。 · *Counts from the 2026-11-05 snapshot; the same URL from several sources is merged, so the total is smaller than the sum.*

## 每周四自动更新 · Weekly refresh

GitHub Actions 每周四 13:00 UTC（北京时间 21:00）运行 [`refresh-data.yml`](https://github.com/FelixJiashengFu/chem-research-molastria/blob/main/.github/workflows/refresh-data.yml)：

1. `maintenance/` 里的 Python 爬虫抓取各来源，与 Atlas 目录合并、去重。
2. `tools/hub-chemrxiv.ts` 通过 Crossref 补上 ChemRxiv 计算化学预印本。
3. `tools/check-catalogue.mjs` 检查新快照：总数比上周少 15% 以上、任何一个来源变成 0 条、或者 ChemRxiv 缺失，都会让这次更新失败，网站继续用上周的数据。
4. 通过检查后提交快照并发布网站。

网状查询、统一搜索和各页的数字都从快照现算，所以不用另外维护。

Every Thursday at 13:00 UTC the crawler runs on GitHub Actions, ChemRxiv is added through Crossref, and a guard rejects a snapshot that shrinks by more than 15%, loses a source or lacks ChemRxiv; in that case last week's data stays live.

## 收录边界 · What is and is not stored

- 只收标题、短摘要和原文链接；全文、更新日期与使用许可以原站为准。
- **计算化学公社**原站对程序有人机验证，所以论坛帖经 Sobereva 官方博文目录交叉引用收录，不直接抓取。
- **ChemRxiv** 官网对程序返回 Cloudflare 验证，本站不绕过，改用 Crossref 的公开数据（前缀 10.26434），按关键词筛出计算化学相关的预印本。
- Atlas 目录可以列出需要订阅或注册的数据库入口，这不表示本站抓取了它们的内容。
- 预印本雷达是实时检索，不进快照。

Only titles, short excerpts and links are kept. Sites that challenge automated clients are not bypassed: the forum is indexed through Sobereva's cross-reference list, and ChemRxiv comes from Crossref's public data.

## 想加一个来源？ · Suggesting a source

在 [Issues](https://github.com/FelixJiashengFu/chem-research-molastria/issues) 里写上网址、它能提供什么、是否有公开接口或 RSS。

Open an Issue with the URL, what it offers, and whether it has a public API or feed.
