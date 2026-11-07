# AI 实验室与 AI 助手 · AI Lab & assistant

## AI 实验室 · AI Lab — [molastria.com/lab/](https://molastria.com/lab/)

按《Closed-Loop AI Scientist: A Ten-Day Plan for Electrolyte Molecule Discovery》的六步闭环实现：

1. **提出** — Muse Wonder 或 DeepSeek 以 JSON 给出 SMILES 与设计理由；提示词自动带上当前 Pareto 前沿、上一轮被过滤的分子和被 DFT 推翻的判断。
2. **RDKit 过滤** — 浏览器里的 RDKit.js 检查元素（C/H/O/F，可放宽 N/S/P/B）、不超过 20 个重原子、危险基团、合成复杂度、InChIKey 去重，以及与 9 个种子溶剂的相似度。
3. **计算结果** — 生成 rowan-python 脚本（Tier 1 UMA / Tier 2 氧化还原电位 / Tier 3 ωB97M-V，先用 `is_draft=True` 和 `dispatch_info()` 估价），导入 CSV / JSON 结果。
4. **可靠性层** — 先验误差、UMA-S/M 分歧、适用域、与参考集的距离、Rowan 警告，并可以用已完成的 DFT 校准。
5. **前沿与预算** — IP–EA Pareto 前沿逐轮回放、超体积曲线，在每轮 credits 预算内挑出最值得做 DFT 的候选（存疑的优先送去 DFT 核实）。
6. **候选卡片** — 结构图、三级结果、DFT 确认或推翻、PubChem 新颖性，导出 Markdown 报告与 CSV。

**演示数据：** “载入演示数据”里的分子和过滤是真实的，性质数值是标注清楚的合成值。演示说明可以关掉，状态栏里会一直留着“合成演示数据”标记，点它重新打开说明。

**局限：** 电位工作流的溶剂固定为乙腈，只适合相对排序；忽略阴离子与电极界面；不考虑黏度、闪点等宏观性质；合成复杂度是启发式近似。

Six steps: the model proposes molecules, RDKit filters them, scripts produce tiered results, a reliability layer flags doubtful ones, the Pareto front and budget pick DFT candidates, and candidate cards are exported. Demo values are synthetic: the note can be closed, but a 合成演示数据 (synthetic demo data) pill stays in the status row.

## AI 助手 · AI assistant

每页右上角都有。 · On every page, top right.

- **问目录（带出处）**：先检索本站目录，回答里带出处链接。
- **自由提问**：直接和模型对话。
- 标题旁可以直接切换服务商和模型；面板左边缘可以拖宽，双击恢复默认。

### 六个吉祥物 · Six mascots

点面板顶部的头像，选一位陪你做研究的伙伴（存在本机浏览器里）：

| 吉祥物 | Mascot | 说明 |
| --- | --- | --- |
| 星环 | Astra | 经典款，就是 MolAstria 的徽标 · the classic, the logo itself |
| 苯苯 | Benzo | 苯环 · a benzene ring |
| 小电子 | Electra | 原子 · an atom |
| 烧瓶 | Flasky | 实验 · the lab |
| 水分子 | Aqua | H₂O |
| 猫头鹰博士 | Dr. Owl | 博学 · the scholar |

面板从关到开时，吉祥物会跳进来、转一圈、摆个姿势（约 5 秒，纯 CSS，桌面版里也能播）。点击或按任意键跳过；在选吉祥物的面板里可以关掉“进场动画”，背景面板的“徽标动画”开关和系统的“减少动态效果”也会关掉它。回答末尾有手写体的 MolAstria 签名。

Click the face at the top of the panel to pick one of six mascots: Astra (the classic), Benzo, Electra, Flasky, Aqua and Dr. Owl. When the panel opens, the mascot hops in, spins and poses for about five seconds (CSS only, so it plays in the desktop app too); click or press any key to skip, or turn it off in the picker, with the logo-animation switch or with reduced motion. Answers are signed MolAstria in script.

The provider and model can be switched next to the title; drag the left edge to widen the panel, double-click to reset.

## 接入模型 · Connecting a model

在 AI 助手的设置里选择：

| 服务商卡片 | 说明 |
| --- | --- |
| **DeepSeek** | `https://api.deepseek.com`，`deepseek-flash`（V4.1 Flash，快速）、`deepseek-v4-pro`（V4 Pro，深度推理） |
| **Meta Muse** | `https://api.meta.ai/v1`，`muse-spark-1.3`（通用，能看图）、`muse-wonder-1.0`（化学家）、`muse-spark-1.2` |
| **其他兼容接口** | 任何兼容 OpenAI 接口的服务；填好地址和 key 后可以“获取模型列表”。也可以连本机的 Ollama（`http://localhost:11434/v1`），桌面版里不受浏览器跨域限制 |

- **key 放在哪：** 默认只存在当前标签页，关掉就没了；勾选“记住”才存进本机浏览器。key 由浏览器直接发给服务商，本站不经手、不保存对话。
- **托管额度：** 登录 Pro 或课题组版后，模型菜单里多一个不用 key 的“MolAstria Pro”，每席每月 300 次（关键词提取这类短调用另算，失败的调用退回）。托管额度现在只用 **DeepSeek V4 Flash**；旧页面或旧设置里选了 V4 Pro 的请求也由 Flash 回答、按 Flash 计。想用 V4 Pro 或 Muse，请填自己的 key。

Pick DeepSeek, Meta Muse or any OpenAI-compatible endpoint (including a local Ollama). Your key stays in the current tab unless you tick "remember" and goes straight from your browser to the provider. Pro plans add a keyless "MolAstria Pro" option with 300 calls per seat per month, served by DeepSeek V4 Flash only; for V4 Pro or Muse, use your own key.
