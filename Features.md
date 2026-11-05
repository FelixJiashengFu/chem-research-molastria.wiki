# 功能导览 · Features

顶栏的每个栏目都能直接打开，下面按顶栏顺序介绍。所有页面右上角都能切换中文 / English、浅色 / 深色和背景，也都能打开 AI 助手。

Every section in the header opens directly; they are listed here in header order. Every page can switch language, theme and background, and every page has the AI assistant.

## 统一搜索 · Search — [molastria.com](https://molastria.com/)

1,600 多条去重资源的多关键词检索、筛选、收藏与 CSV 导出。中文术语能搜到英文条目（搜“电解液”也会找到 electrolyte），问句会自动近似匹配；结果少时，页面会引导你去问 AI、查预印本雷达或网状查询。

Multi-keyword search, filters, saved items and CSV export over 1,600+ deduplicated entries. Chinese terms find English entries, questions fall back to fuzzy matching, and a short result list points you to the AI assistant, PreprintRadar and the network.

## 网状查询 · Network — [hub/network.html](https://molastria.com/hub/network.html)

输入一个词，它就是网的中心：周围是关系最紧的软件、方法与概念，再外一圈是它们的近邻、相关条目和来源。点任何节点，网就换成以它为中心。认得同义词、前缀和拼写错误。详见 [[网状查询|Network-Query]]。

Type a term and it becomes the centre of a network of related software, methods, concepts, entries and sources; click any node to recentre. Synonyms, prefixes and misspellings are understood. See [[Network-Query]].

## 讲解手册与数据库 · Handbook & databases — [atlas/](https://molastria.com/atlas/)

- **资源导航**：187 条数据库与研究资源，16 个类别（从综合化合物信息、量子化学基准、晶体材料、生物大分子、药物、光谱，到机器学习数据集、计算软件、量子化学程序、凝聚态第一性原理、波函数分析、课程教材和量子计算）。可搜索、按类筛选、收藏、导出。
- **说明讲解手册**：19 章，中文 / English 可切换，见 [[说明讲解手册|Explainer-Handbook]]。
- **Agent 工程**：chemdb-agent（计算化学 MCP 服务器）的实际能力、本地运行方法和下一步路线。

187 curated resources in 16 categories, the bilingual 19-chapter handbook, and notes on the chemdb-agent MCP server.

## 论文与社区 · Papers & community — [hub/](https://molastria.com/hub/)

各来源的接入状态、内容分布、最新论文与教程快照。 · Source status, content charts, and snapshots of recent papers and tutorials.

## 预印本雷达 · PreprintRadar — [radar/](https://molastria.com/radar/)

同时检索 arXiv、ChemRxiv、bioRxiv 等 12 个预印本平台，按兴趣主题定时推荐，一键导出 PDF。它是独立项目 [PreprintRadar](https://github.com/FelixJiashengFu/PreprintRadar) 的网页版，保留自己的书香风格，跟随本站的深浅色和语言。

Searches 12 preprint servers, recommends by topic on a schedule and exports PDFs. It is the web build of the separate PreprintRadar project.

## AI 实验室 · AI Lab — [lab/](https://molastria.com/lab/)

闭环电解液分子发现工作台：模型提出分子 → RDKit 过滤 → 计算结果 → 可靠性层 → Pareto 前沿与预算 → 候选卡片。详见 [[AI 实验室|AI-Lab]]。

A closed-loop workbench for electrolyte molecule discovery. See [[AI-Lab]].

## Meta × 化学 · Meta × Chemistry — [meta/](https://molastria.com/meta/)

- **Muse Spark 识图**：上传结构图得到 SMILES，RDKit 逐个校验。
- **UMA 脚本生成器**：按分子生成 fairchem + ASE 脚本（几何优化、构象搜索、分子动力学、绝热电离能 / 电子亲和能），结果可导入 AI 实验室；桌面版可以用本机 Python 一键运行。
- **FAIR Chemistry 开放资源目录**：UMA、OMol25、OMat24、OC25、OPoly26 等模型与数据集。

Muse reads structure images into SMILES (checked by RDKit); a UMA script generator writes fairchem + ASE scripts, runnable in one click in the desktop app; a directory of FAIR Chemistry models and datasets.

## 量子化学 · Quantum chemistry — [qchem/](https://molastria.com/qchem/)

在浏览器里算 HF / DFT、MP2、CCSD(T)、FCI、激发态、几何优化与振动频率，VQE 和量子相位估计，以及胶体量子点、石墨烯量子点和硅纳米团簇；每个模块都与 PySCF 逐项对拍。来自独立项目 [QChem Web](https://github.com/FelixJiashengFu/qchem-web)。

Quantum chemistry and quantum dots computed in the browser, each module checked against PySCF; from the separate QChem Web project.

## 训练 Agent · Train an agent — [train/](https://molastria.com/train/)

用开源小模型训练化学研究 Agent：最新小模型与化学专用模型对比（每个模型可展开详细介绍），数据构造、LoRA、GRPO、评测与本地部署代码。

Training a chemistry research agent on an open small model: model comparison, data, LoRA, GRPO, evaluation and deployment code.

## AI 助手 · AI assistant — 每页右上角 · top right of every page

- **问目录（带出处）**：先检索本站目录，再带着出处作答。
- **自由提问**：直接和模型对话。

服务商、key 和托管额度见 [[AI 实验室与 AI 助手|AI-Lab]]。 · "Ask the catalogue" answers with citations from the site; "Open question" talks to the model directly.

## Pro 与下载 · Pro & downloads — [pro/](https://molastria.com/pro/) · [download/](https://molastria.com/download/)

免费功能对所有访客开放。Pro 与课题组版在此之上提供托管 AI 额度（不用自己的 key）、每周精选邮件等，付款走 Stripe 托管结账，网站不接触卡号。桌面版免费下载，见 [[桌面版|Desktop-App]]。

Everything free stays free. Pro and group plans add a hosted AI quota and the weekly digest; payment runs through Stripe's hosted checkout. The desktop app is free.

## 语言与背景 · Language & backgrounds

- 右上角 `EN` / `中` 切换语言，或在网址后加 `?lang=en`。界面全部有英文；论文标题、论坛帖等原始内容保留原文；说明讲解手册的正文有原生英文版。
- 调色板按钮里有 10 种背景：素纸、格物方格、苯环蜂巢、立方晶格、势能面、电子云、分子星图、极光、宣纸、光谱，可调浓淡、开关动态效果，随深浅色自动变色。

Switch with `EN` / `中` or add `?lang=en`; source content such as paper titles stays as written, and the handbook has a native English edition. Ten backgrounds with a strength slider and a motion switch.
