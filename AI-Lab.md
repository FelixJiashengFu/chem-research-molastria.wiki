# AI 实验室与 AI 助手 · AI Lab & assistant

## AI 实验室 · AI Lab — [molastria.com/lab/](https://molastria.com/lab/)

按《Closed-Loop AI Scientist: A Ten-Day Plan for Electrolyte Molecule Discovery》的六步闭环实现：

1. **提出** — Muse Wonder 或 DeepSeek 以 JSON 给出 SMILES 与设计理由；提示词自动带上当前 Pareto 前沿、上一轮被过滤的分子和被 DFT 推翻的判断。
2. **RDKit 过滤** — 浏览器里的 RDKit.js 检查元素（C/H/O/F，可放宽 N/S/P/B）、不超过 20 个重原子、危险基团、合成复杂度、InChIKey 去重，以及与 9 个种子溶剂的相似度。
3. **计算结果** — 生成 rowan-python 脚本（Tier 1 UMA / Tier 2 氧化还原电位 / Tier 3 ωB97M-V，先用 `is_draft=True` 和 `dispatch_info()` 估价），导入 CSV / JSON 结果。
4. **可靠性层** — 先验误差、UMA-S/M 分歧、适用域、与参考集的距离、Rowan 警告，并可以用已完成的 DFT 校准。
5. **前沿与预算** — IP–EA Pareto 前沿逐轮回放、超体积曲线，在每轮 credits 预算内挑出最值得做 DFT 的候选（存疑的优先送去 DFT 核实）。
6. **候选卡片** — 结构图、三级结果、DFT 确认或推翻、PubChem 新颖性，导出 Markdown 报告与 CSV。

**演示数据：** “载入演示数据”里的分子和过滤是真实的，性质数值是标注清楚的合成值。

**局限：** 电位工作流的溶剂固定为乙腈，只适合相对排序；忽略阴离子与电极界面；不考虑黏度、闪点等宏观性质；合成复杂度是启发式近似。

Six steps: the model proposes molecules, RDKit filters them, scripts produce tiered results, a reliability layer flags doubtful ones, the Pareto front and budget pick DFT candidates, and candidate cards are exported. Demo values are synthetic and labelled as such.

## AI 助手 · AI assistant

每页右上角都有。 · On every page, top right.

- **问目录（带出处）**：先检索本站目录，回答里带出处链接。
- **自由提问**：直接和模型对话。
- 窗口可以拖宽，双击边缘恢复。

## 接入模型 · Connecting a model

在 AI 助手的设置里选择：

| 服务商卡片 | 说明 |
| --- | --- |
| **DeepSeek** | `https://api.deepseek.com`，如 `deepseek-flash`、`deepseek-v4-pro` |
| **Meta Muse** | `https://api.meta.ai/v1`，如 `muse-spark-1.3`、`muse-wonder-1.0` |
| **其他兼容接口** | 任何兼容 OpenAI 接口的服务；填好地址和 key 后可以“获取模型列表”。也可以连本机的 Ollama（`http://localhost:11434/v1`），桌面版里不受浏览器跨域限制 |

- **key 放在哪：** 默认只存在当前标签页，关掉就没了；勾选“记住”才存进本机浏览器。key 由浏览器直接发给服务商，本站不经手、不保存对话。
- **托管额度：** Pro 和课题组版可以不用自己的 key，直接用站点额度（每席每月 300 次，关键词提取这类短调用另算，失败的调用退回）。

Pick DeepSeek, Meta Muse or any OpenAI-compatible endpoint (including a local Ollama). Your key stays in the current tab unless you tick "remember" and goes straight from your browser to the provider. Pro plans include a hosted quota of 300 calls per seat per month.
