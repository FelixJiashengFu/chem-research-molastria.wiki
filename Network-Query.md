# 网状查询 · Network query

**打开：** [molastria.com/hub/network.html](https://molastria.com/hub/network.html) · 例子：[Shermo](https://molastria.com/hub/network.html?q=Shermo) · [静电势](https://molastria.com/hub/network.html?q=%E9%9D%99%E7%94%B5%E5%8A%BF) · [ORCA](https://molastria.com/hub/network.html?q=ORCA)

输入一个词，看它连着什么。你查的词放在网的中心，第一圈是和它关系最紧的软件、方法与概念，第二圈是它们各自的近邻，再往外是相关条目和来源。点任何节点，网就换成以它为中心。

Type a term and see what it connects to. Your term sits in the centre, the closest software, methods and concepts form the first ring, their own neighbours the second, then the matching entries and their sources. Click any node to recentre.

## 怎么用 · How to use it

| 操作 Action | 效果 Effect |
| --- | --- |
| 在搜索框输入 | 边打字边出建议，标出类型（软件、程序与方法、概念……）和相关条目数；最后一项永远是“全文检索” |
| 回车 / 点“查询” | 以第一条建议或你输入的词为中心展开 |
| 单击节点 | 以它为中心；点小圆点（条目）则在右侧列表中定位 |
| 悬停 | 看节点说明、类型和条目数 |
| 拖动 / 滚轮 / 双击空白 | 挪动节点 / 缩放 / 复位视图 |
| 浏览器后退键、“← 上一步” | 回到上一个中心；搜索框下方的“路径”也能跳回 |
| 右侧芯片 | “关系最紧”“同类”和每张卡片下的概念都能点，效果和点节点一样 |
| 来源、类型筛选 | 只看某个来源或某种条目（教程、论坛帖、论文……） |

**分享链接：** `?q=词` 以这个词为中心，`?src=来源` 看某个来源的全部条目，例如 `network.html?q=Shermo`、`network.html?src=sobereva`。

Typing shows suggestions with kind and entry count; Enter or a click recentres; the browser Back button returns to the previous centre. Share a view with `?q=term` or `?src=source`.

## 例子 · Examples

- **Shermo**：只在 Sobereva 博客和计算化学公社里出现的程序，也是一个节点。中心是 Shermo，周围是“配分函数”“热力学”，关联延伸里是讲小虚频热力学量、G4(MP2)-6X 等热化学的文章。
- **静电势 / electrostatic potential**：中英同义，打开的是同一个中心，周围有 RESP、CM5、原子电荷、电荷转移、VMD 等。
- **Gaussain**：拼错也认得，页面会写明“按「Gaussian」查询，你输入的是「Gaussain」”。
- **Multiwf**：前缀会自动补全成 Multiwfn。
- **锂电池 电解液**：不是一个节点时做全文检索，再用命中条目里的概念织网。

## 这张网是怎么算的 · How the network is computed

全部在浏览器里、打开页面时从 2,600 多条目录和 24 个来源现算（普通电脑上约半秒），所以每周四目录更新后，节点和连线也跟着更新。代码在 [`public/hub/net-engine.js`](https://github.com/FelixJiashengFu/chem-research-molastria/blob/main/public/hub/net-engine.js)，没有用图形库。

**节点（约 480 个），五类：**

1. 目录里的软件与数据库（带官网和简介）。
2. 标题里至少出现在两个条目中的程序、方法和体系名，如 Shermo、IGMH、sobEDA、C18；排除站长随笔、期刊缩写和普通英文词。
3. 中英术语表（[`public/search-terms.js`](https://github.com/FelixJiashengFu/chem-research-molastria/blob/main/public/search-terms.js)）里的每一组概念，如 静电势 = electrostatic potential = ESP。
4. 主题标签。
5. 资源分类。

讲解手册的 20 章也作为条目参与。

**连线：** 两个节点在同一条目里一起出现就连线。出现在标题和标签里算 3 分，摘要和正文里算 1 分，按余弦相似度归一化，所以一个到处都有的词不会和谁都连。太宽泛的词（如“教程”“软件”）权重打折；同一个东西的不同写法（DFT 与 密度泛函）不算关系。目录里的软件还会带出同类软件（虚线）。

**查询：** 依次尝试精确名称、别名、中英同义词、前缀补全和拼写近似（编辑距离 1，长词 2）；都不中就做全文检索，按标题 > 标签 > 摘要打分，再用命中条目里的节点织网。同一篇文章的博客原文和论坛镜像合并成一条结果。

**关联延伸：** 讲关系最紧的几个概念、但没有直接提到中心词的条目，按关系强度排序，作为延伸阅读。

## 边界 · Limits

- 连线表示“在同一条目里一起出现”或目录归属，**不代表科学因果关系**。
- 条目只有标题、短摘要和原文链接，全文请回原站。
- 关联延伸是按关系强度推荐的阅读，不保证每条都提到你查的词。
- 想让某个词被认出来，可以在 `search-terms.js` 里加一组同义词（欢迎提 Issue）。

Links mean "appears in the same entry" or catalogue membership, not causation. Entries carry only titles, short excerpts and links. To teach the network a synonym, add a group to `search-terms.js`.
