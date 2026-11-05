# 本地开发 · Development

网站是纯静态的：`public/` 就是发布目录，原生 JavaScript，没有框架和构建步骤。工具脚本用 Deno 和 Node，目录爬虫用 Python，桌面版用 Tauri 2，账号服务是一个 Cloudflare Worker + D1。

A static site: `public/` is what gets published, plain JavaScript with no framework or build step. Tooling uses Deno and Node, the crawler Python, the desktop app Tauri 2, and accounts a single Cloudflare Worker with D1.

## 开始 · Getting started

```bash
git clone https://github.com/FelixJiashengFu/chem-research-molastria.git
cd chem-research-molastria
deno run --allow-net --allow-read tools/serve.ts 8830   # 打开 http://localhost:8830
```

也可以直接在 GitHub Codespaces 打开（已配置 `.devcontainer`，装好 Node、Deno、Python 和测试用的 Chrome）：[codespaces.new/FelixJiashengFu/chem-research-molastria](https://codespaces.new/FelixJiashengFu/chem-research-molastria)

Or open it in Codespaces; the dev container installs Node, Deno, Python and the test Chrome.

## 目录 · Layout

```text
public/               发布目录，推到 main 就上线
  index.html, app.js  统一搜索；search-terms.js 是中英术语表
  shared-nav.*        顶栏（所有页面共用）
  i18n.js, i18n/en.js 运行时中译英与英文词典（生成）
  ai/                 AI 助手与服务商接入
  atlas/              资源导航、说明讲解手册（guides-en.js 是英文版）、Agent 工程
  hub/                论文与社区；network.* + net-engine.js 是网状查询
  lab/ meta/ train/   AI 实验室、Meta × 化学、训练 Agent
  radar/ qchem/       预印本雷达、量子化学（app/ 从独立项目复制，不要手改）
  pro/ pay/ download/ 价格页、账号页、收款配置、下载页
deploy/               账号服务（Cloudflare Worker + D1）
desktop/              Tauri 2 桌面版
i18n/en.json          英文译文源文件，可以手改
maintenance/          Python 爬虫与合并脚本
tools/                构建、翻译、数据和测试脚本
docs/                 结构、操作手册、决定记录、路线图
```

## 常用命令 · Commands

```bash
node --test tools/lab-test.mjs              # 实验室逻辑测试
node --test tools/net-test.mjs              # 网状查询引擎测试（用真实目录快照）
deno run --allow-read tools/account-test.ts # 账号服务接口测试
npm ci --prefix tools/e2e                   # 浏览器测试依赖，首次装一次
node tools/e2e/run.mjs                      # 浏览器端到端测试（假支付、假邮件、假 AI，免费）
node tools/e2e/live.mjs                     # 线上只读检查
deno run --allow-read --allow-write tools/i18n-extract.ts                              # 抽取新的界面文字
deno run --allow-read --allow-write --allow-net --allow-env tools/i18n-translate.ts    # DeepSeek 补译并生成 public/i18n/en.js
deno run --allow-read --allow-write tools/build-seo.ts                                 # 静态讲解页、资源目录与 sitemap
python maintenance/refresh_data.py          # 手动刷新目录（平时每周四自动运行）
```

## 上线 · Shipping

| 改了哪里 | 怎么上线 |
| --- | --- |
| `public/`、`i18n/`、`tools/` | 推到 `main`。`pages.yml` 跑测试、生成静态页和 sitemap，发布到 molastria.com |
| `deploy/` | 推送不会部署，要运行 wrangler；改表结构先迁移数据库 |
| `desktop/`，或让桌面版拿到新网页 | 推送 `desktop-v0.1.x` 标签。`desktop.yml` 构建 Windows 和 macOS 安装包、签名更新文件、发布 `latest.json`，已安装的应用会提示更新 |

## 约定 · Conventions

- **中文是源语言。** 界面文字直接写中文，改完运行 `i18n-extract` 和 `i18n-translate`；手改的英文译文不会被覆盖。论文标题、论坛帖、AI 回答这类数据不翻译。
- **生成的文件不手改：** `public/i18n/en.js`、`public/radar/app/`、`public/qchem/app/`、`public/hub/data.*`、`public/merged-data.*`。
- 写代码前先看同目录的现有写法，照着写；页面脚本用 `<script defer>`。
- 颜色用 `shared-nav.css` 的 CSS 变量，浅色和深色都要看。
- 用户偏好只存 `localStorage`，读写包在 `try/catch` 里。
- 新功能在 `tools/e2e/run.mjs` 里加一条检查。
- 仓库是公开的，真实密钥永远不进仓库。

更完整的说明在仓库的 [`CLAUDE.md`](https://github.com/FelixJiashengFu/chem-research-molastria/blob/main/CLAUDE.md) 和 [`docs/`](https://github.com/FelixJiashengFu/chem-research-molastria/tree/main/docs)：结构（ARCHITECTURE）、操作手册（RUNBOOK）、决定记录（DECISIONS）、路线图（ROADMAP）。

Chinese is the source language of the interface (English comes from `i18n-extract` + `i18n-translate`); generated files are never edited by hand; follow the style of neighbouring files; use the shared CSS variables; add an e2e check for each feature; never commit real keys. Full notes live in `CLAUDE.md` and `docs/`.
