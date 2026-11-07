# 桌面版 · Desktop app

**下载：** [molastria.com/download/](https://molastria.com/download/) · [全部版本与更新说明 Releases](https://github.com/FelixJiashengFu/chem-research-molastria/releases)

整个网站（资源目录、讲解手册、网状查询、期刊、科学大模型、AI 实验室、游乐场等）装进一个应用，断网也能查目录和读讲解；需要联网的功能（AI 助手、模型接口、预印本雷达、每周精选）照常可用。免费。当前版本 **0.1.18**（2026-11-07）。

The whole site (catalogue, handbook, network, journals, science models, AI Lab, playground and more) in one app; the catalogue and handbook work offline, and online features (AI assistant, Model API, PreprintRadar, Weekly Picks) work as usual. Free. Current version **0.1.18** (2026-11-07).

| 系统 | 文件 | 要求 |
| --- | --- | --- |
| Windows | `MolAstria-Windows-x64-setup.exe` | Windows 10 / 11，64 位 |
| macOS | `MolAstria-macOS-universal.dmg` | macOS 11 及以上，Apple 芯片与 Intel 通用 |
| 任何浏览器 | `MolAstria-offline.html` | 离线单文件版，一个 HTML 文件 |

## 第一次打开 · First launch

- **Windows：** 安装包暂未做代码签名，可能提示“Windows 已保护你的电脑”，点 **更多信息 → 仍要运行**。应用装在当前用户目录，不需要管理员权限；Windows 10 缺少 WebView2 时会自动下载。
- **macOS：** 应用暂未经过 Apple 公证。把 MolAstria 拖进“应用程序”；第一次打开若提示无法验证开发者，到 **系统设置 → 隐私与安全性**，在页面下方点 **仍要打开**。

The installers are not code-signed yet: on Windows choose More info → Run anyway; on macOS allow it under System Settings → Privacy & Security.

## 自动更新 · Updates

每次启动都会检查新版本，有更新时右下角提示“立即更新”：下载、校验签名、安装并重启。更新文件用项目自己的密钥签名。桌面版内置的是打包时的网页，所以网站的改动要等下一个桌面版本才会进到桌面版里。只有正式的版本标签才会成为 Latest 版本。

The app checks for updates at every launch, verifies the signature, installs and restarts. It ships the website as it was when built, so website changes reach the desktop app with its next release.

## 0.1.18 新增 · New in 0.1.18

- 网页里的通知（例如预印本雷达的定时推荐）变成系统通知。
- Mac 上可以打印（讲解手册的“打印当前章节”等会打开系统打印窗口，WKWebView 自己不打印）。
- AI 助手的吉祥物进场动画在桌面版里也能播。
- 带上网站最新的内容：每周精选、导航排序、六个吉祥物、28 个平台的预印本雷达。

Page notifications (such as PreprintRadar alerts) become system notifications; printing works on Mac; the mascot entrance plays in the app; and the app carries the latest site: Weekly Picks, header arrangement, six mascots and the 28-server radar.

视频导览不打包进应用（会让安装包大十几倍），请在网站上看：[molastria.com/watch/](https://molastria.com/watch/)。 · The video tour is not bundled (it would make the installers 16–17 times larger); watch it on the website.

## 桌面版多出来的 · What only the desktop app does

- **在本机运行 UMA**（Meta × 化学页）：用你电脑上的 Python 跑几何优化、构象搜索、分子动力学和绝热 IP/EA，结果可以导入 AI 实验室。应用会自动找 Python（`py -0p`、PATH、python.org 和 conda 的安装位置），也可以手动填路径。准备工作：
  1. `pip install fairchem-core rdkit`
  2. 到 [huggingface.co/facebook/UMA](https://huggingface.co/facebook/UMA) 申请模型访问（FAIR Chemistry License）
  3. `huggingface-cli login`

  页面只把经过校验的参数（SMILES、任务、模型）交给应用，要运行的脚本编译在应用里。
- **连接本机模型**：AI 助手设置里选“其他兼容接口”，填 `http://localhost:11434/v1`（Ollama）或 vLLM 地址，不受浏览器跨域限制。
- **系统保存窗口**：页面里的下载（CSV、报告、脚本等）都走系统的“另存为”窗口。
- **系统通知**：预印本雷达等页面的通知交给系统通知中心。
- **缩放**：显示设置里的界面缩放用应用自己的缩放，也可以用 Ctrl / ⌘ 加 `=`、`−`、`0`。
- 外部链接在系统浏览器里打开。

Run UMA locally with your own Python (install `fairchem-core rdkit`, request access to `facebook/UMA` on Hugging Face, log in), connect to a local Ollama or vLLM without browser cross-origin limits, save downloads through the system Save dialog, get system notifications, and zoom with Ctrl / ⌘ and `=` `−` `0`.

## 平板和手机 · Tablets and phones

没有 iPad / iPhone / 安卓的应用，但可以把网站添加到主屏幕：全屏打开，看过的页面断网也能读。步骤在 [下载页](https://molastria.com/download/)；在平板上，网页左下角的浮窗会变成“添加到主屏幕”。

There is no mobile app, but the site can be added to the Home Screen on iPad, iPhone and Android: it opens full screen and pages you have visited work offline. Steps are on the download page.
