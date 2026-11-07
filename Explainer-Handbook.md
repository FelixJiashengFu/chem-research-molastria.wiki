# 讲解手册 · Explainer Handbook

**打开：** [molastria.com/manual/](https://molastria.com/manual/) · English: [molastria.com/manual/?lang=en](https://molastria.com/manual/?lang=en) · 静态版（给搜索引擎）：[molastria.com/guide/](https://molastria.com/guide/)

一本分层地图式的讲解：查身份、查结构、查计算数据、查基准、找软件是五件不同的事。手册逐类拆解每个资源的用途与边界，并附上 chemdb-agent 的实测接入结果——哪些已经能被程序调用，哪些只是登记在册。

A layered guide to where chemical data lives: looking up an identity, a structure, computed data or a benchmark, and finding software, are five different jobs. Each category is reviewed for what its resources are good for and where they stop, with tested integration notes from chemdb-agent.

手册有自己的阅读器页面（顶栏“讲解手册”）：左边目录，右上方中英切换，可以打印当前章节，底部有上一章 / 下一章。旧地址 `atlas/#guide/…` 会自动跳到新页面。

The handbook has its own reader (Handbook in the header): contents on the left, a language switch, print, and previous / next. Old `atlas/#guide/…` links redirect to it.

## 中文 / English

- 阅读器右上方有 **中文 | English** 切换，正文、目录和章节进度一起切换。
- 默认跟随全站语言：英文站（`?lang=en` 或右上角 `EN`）打开就是英文版。
- 读者选过的语言会记住；切换全站语言时，手册跟着重新跟随全站。
- 英文版每章标题下的小字是中文原标题，方便对照。
- 英文版放在 [`public/atlas/guides-en.js`](https://github.com/FelixJiashengFu/chem-research-molastria/blob/main/public/atlas/guides-en.js)，结构与中文版逐标签一致，可以直接改；中文正文在 [`public/atlas/content.js`](https://github.com/FelixJiashengFu/chem-research-molastria/blob/main/public/atlas/content.js)。

The reader has a 中文 | English switch; it follows the site language until you pick one, and remembers your pick. Under each English chapter title is the original Chinese title.

## 目录 · Chapters

| # | 中文 | English |
| --- | --- | --- |
| 01 | 封面与阅读地图 | Cover & reading map |
| 02 | 三分钟导读 | Three-minute overview |
| 03 | 全景与分层逻辑 | The big picture: layers |
| 04 | 01 · 综合化合物与化学信息 | 01 · Compounds & chemical information |
| 05 | 02 · 量子化学基准与参数 | 02 · Quantum chemistry benchmarks & parameters |
| 06 | 03 · 材料与晶体：计算库 | 03 · Materials & crystals: computed databases |
| 07 | 03 · 材料与晶体：实验库 | 03 · Materials & crystals: experimental databases |
| 08 | 04 · 生物大分子结构 | 04 · Biomacromolecular structures |
| 09 | 05 · 药物与化学空间 | 05 · Drugs & chemical space |
| 10 | 06–07 · 代谢与反应通路 | 06–07 · Metabolites & reaction pathways |
| 11 | 08 · 光谱与波谱 | 08 · Spectroscopy |
| 12 | 09 · 机器学习：分子与催化 | 09 · Machine learning: molecules & catalysis |
| 13 | 09 · 机器学习：材料与工具 | 09 · Machine learning: materials & tools |
| 14 | 17 · 科学语言模型与多模态 | 17 · Scientific language & multimodal models |
| 15 | 10 · 软件：量化与动力学 | 10 · Software: quantum chemistry & dynamics |
| 16 | 10 · 软件：分析与工作流 | 10 · Software: analysis & workflows |
| 17 | 11 · 社区与中文入口 | 11 · Communities & Chinese-language portals |
| 18 | 接入实况与边界 | What is wired in, and the limits |
| 19 | 细读质疑与使用提醒 | Critical reading & caveats |
| 20 | 关键术语与附录 | Glossary & appendix |

章节链接形如 `manual/#p08-cat05`，可以直接分享。 · Chapter links such as `manual/#p08-cat05` can be shared.

## 说明 · Notes

- 大部分章节是按原材料写成的，当时目录有 103 条、11 个类别，所以封面和正文里的数字是 103。资源导航后来扩充到 214 条、17 类：第 17 类（科学领域语言模型与多模态基础模型）有了自己的一章（第 14 章），另外 5 个量子类别（量子化学程序、凝聚态第一性原理、波函数分析、课程教材、量子计算）暂时还没有对应章节。
- 讲解是独立评述，不是原文改写；链接核验日期与接入测试日期都写在各章里。
- 每章都可以“打印当前章节”。

Most chapters were written against the original 103-entry, 11-category booklet, so the numbers inside say 103. The catalogue now has 214 entries in 17 categories: category 17 (scientific language and multimodal models) has its own chapter (14), while the five quantum categories have no chapters yet.
