# 常见问题 · FAQ

**刚上线的改动看不到？** · *I don't see a change that just went live.*
GitHub Pages 会让浏览器缓存文件 10 分钟，按 Ctrl+F5（Mac 上 Cmd+Shift+R）强制刷新。桌面版要等下一个版本。
Pages lets browsers cache files for 10 minutes; force-reload. The desktop app gets website changes with its next release.

**怎么看英文版？** · *How do I read it in English?*
点右上角 `EN`，或在网址后加 `?lang=en`。界面全部有英文；说明讲解手册有原生英文版；论文标题、论坛帖等原始内容保留原文。
Click `EN` or add `?lang=en`. The interface and the handbook are in English; source content such as paper titles stays as written.

**我的 AI key 安全吗？** · *Is my AI key safe?*
key 默认只存在当前标签页，勾选“记住”才存进本机浏览器；它由浏览器直接发给你选的服务商，本站不经手，也不保存对话内容。用 Pro 托管额度时不需要自己的 key。
Your key stays in the tab unless you tick "remember" and goes straight to the provider; the site never sees it and keeps no conversations.

**数据多久更新一次？从哪来？** · *How fresh is the data, and where does it come from?*
每周四自动更新，来源和收录边界见 [[数据与每周更新|Data-and-Updates]]。
Every Thursday; see [[Data-and-Updates]].

**网状查询里两个节点连着，是说它们有因果关系吗？** · *Does a link in the network mean causation?*
不是。连线只表示它们在同一条目里一起出现，或者属于同一个目录分类。见 [[网状查询|Network-Query]]。
No. A link means the two appear in the same entry or share a catalogue category.

**我搜的软件在网状查询里找不到？** · *My software is not in the network.*
程序名要在至少两个条目的标题里出现才会成为节点；只出现一次时仍然能全文检索到。也可以在 `public/search-terms.js` 加一组同义词，或提 Issue。
A name becomes a node once it appears in at least two titles; otherwise full-text search still finds it.

**AI 实验室里的数值是真的吗？** · *Are the AI Lab numbers real?*
演示数据里的分子和 RDKit 过滤是真实的，性质数值是合成的，页面上一直标着。真实数值来自你导入的计算结果。
In the demo, molecules and filtering are real and property values are synthetic (always labelled); real values come from results you import.

**桌面版打开时提示不安全？** · *The desktop app shows a security warning.*
安装包暂未做代码签名和 Apple 公证。Windows 点“更多信息 → 仍要运行”；macOS 到“系统设置 → 隐私与安全性”点“仍要打开”。见 [[桌面版|Desktop-App]]。
The installers are not signed yet; see [[Desktop-App]].

**ChemRxiv 为什么不直接抓？** · *Why not crawl ChemRxiv directly?*
ChemRxiv 官网对程序返回 Cloudflare 验证，本站不绕过这类保护，改用 Crossref 的公开元数据。
ChemRxiv challenges automated clients, which the site does not bypass; it uses Crossref's public metadata instead.

**Pro 有什么？多少钱？** · *What does Pro include?*
免费功能对所有人开放。Pro 提供托管 AI 额度、每周精选邮件等，价格和最新内容以 [价格页](https://molastria.com/pro/) 为准。
Everything free stays free; Pro adds a hosted AI quota and the weekly digest. See the [pricing page](https://molastria.com/pro/).

**怎么反馈问题？** · *How do I report a problem?*
到 [Issues](https://github.com/FelixJiashengFu/chem-research-molastria/issues)，写上页面网址、浏览器或桌面版版本、看到了什么。
Open an Issue with the page URL, your browser or app version, and what you saw.
