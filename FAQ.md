# 常见问题 · FAQ

**刚上线的改动看不到？** · *I don't see a change that just went live.*
GitHub Pages 会让浏览器缓存文件 10 分钟，按 Ctrl+F5（Mac 上 Cmd+Shift+R）强制刷新。桌面版要等下一个版本。
Pages lets browsers cache files for 10 minutes; force-reload. The desktop app gets website changes with its next release.

**怎么看英文版？** · *How do I read it in English?*
点右上角 `EN`，或在网址后加 `?lang=en`。界面全部有英文；讲解手册有原生英文版；论文标题、论坛帖等原始内容保留原文。
Click `EN` or add `?lang=en`. The interface and the handbook are in English; source content such as paper titles stays as written.

**我的 AI key 安全吗？** · *Is my AI key safe?*
key 默认只存在当前标签页，勾选“记住”才存进本机浏览器；它由浏览器直接发给你选的服务商，本站不经手，也不保存对话内容。用 Pro 托管额度（DeepSeek V4 Flash）时不需要自己的 key。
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
免费功能对所有人开放。Pro（¥29 / 月或 ¥199 / 年）提供托管 AI 额度（每月 300 次，DeepSeek V4 Flash）、完整的每周精选和邮件推送、模型接口每天 200 次和 ANI-2x；课题组版每席 ¥298 / 年，至少 5 席。价格以 [价格页](https://molastria.com/pro/) 为准。
Everything free stays free; Pro (¥29 / month or ¥199 / year) adds a hosted AI quota (300 a month, DeepSeek V4 Flash), the full Weekly Picks with email, and 200 Model API runs a day including ANI-2x. See the [pricing page](https://molastria.com/pro/).

**模型接口的结果能当 DFT 用吗？** · *Are Model API results as good as DFT?*
不能。它们是机器学习原子间势的预测，适合快速筛选和对比；不少 OMol25 系模型给的电荷态能量差（电离能、电子亲和能）不太可靠，重要的结论请用 DFT 核实。
No. They are machine-learning predictions, good for fast screening and comparison; charge-state energy differences from several OMol25-family models are unreliable, so check important results with DFT.

**能把顶栏的入口换个顺序吗？** · *Can I reorder the header?*
可以。长按任一入口（或 显示 → 调整导航顺序），拖动或用方向键排好；顺序存在这个浏览器里，可以一键恢复默认。
Yes. Long-press any module (or Display → Arrange the navigation) and drag them, or use the arrow keys; the order is saved in this browser and can be reset.

**AI 助手打开时的动画能关吗？** · *Can I turn off the mascot animation?*
可以。在选吉祥物的面板里关掉“进场动画”，或在背景面板关掉“徽标动画”；系统开了“减少动态效果”时也不会播。
Yes: switch it off in the mascot picker or with the logo-animation switch in the background panel; it never plays with reduced motion.

**能在 iPad 或手机上用吗？** · *Does it work on iPad or phones?*
可以直接用网站，也可以添加到主屏幕全屏打开，看过的页面断网也能读。步骤见 [下载页](https://molastria.com/download/)。
Yes, in the browser or added to the Home Screen, where pages you have opened also work offline.

**可以用 MolAstria 的代码做自己的网站吗？** · *Can I reuse the code?*
代码是 MIT 许可，可以；但名称、徽标、品牌视频和六个吉祥物不在 MIT 范围内，请换掉，见 [TRADEMARKS.md](https://github.com/FelixJiashengFu/chem-research-molastria/blob/main/TRADEMARKS.md)。
Yes, under MIT, but replace the name, logo, brand videos and mascots; see TRADEMARKS.md.

**怎么反馈问题？** · *How do I report a problem?*
到 [Issues](https://github.com/FelixJiashengFu/chem-research-molastria/issues)，写上页面网址、浏览器或桌面版版本、看到了什么。
Open an Issue with the page URL, your browser or app version, and what you saw.
