# 桌面版 · Desktop app

**下载：** [molastria.com/download/](https://molastria.com/download/) · [全部版本与更新说明 Releases](https://github.com/FelixJiashengFu/chem-research-molastria/releases)

完整的资源目录、说明讲解手册、网状查询、AI 实验室和训练指南装进一个应用，断网也能查目录和读讲解。免费。

The whole catalogue, handbook, network, AI Lab and training guide in one app; the catalogue and handbook work offline. Free.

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

每次启动都会检查新版本，有更新时右下角提示“立即更新”：下载、校验签名、安装并重启。更新文件用项目自己的密钥签名。网站的改动要等下一个桌面版本才会进到桌面版里。

The app checks for updates at every launch, verifies the signature, installs and restarts. Website changes reach the desktop app with its next release.

## 桌面版多出来的 · What only the desktop app does

- **在本机运行 UMA**（Meta × 化学页）：用你电脑上的 Python 跑几何优化、构象搜索、分子动力学和绝热 IP/EA，结果可以导入 AI 实验室。应用会自动找 Python（`py -0p`、PATH、python.org 和 conda 的安装位置），也可以手动填路径。准备工作：
  1. `pip install fairchem-core rdkit`
  2. 到 [huggingface.co/facebook/UMA](https://huggingface.co/facebook/UMA) 申请模型访问（FAIR Chemistry License）
  3. `huggingface-cli login`

  页面只把经过校验的参数（SMILES、任务、模型）交给应用，要运行的脚本编译在应用里。
- **连接本机模型**：AI 助手设置里选“其他兼容接口”，填 `http://localhost:11434/v1`（Ollama）或 vLLM 地址，不受浏览器跨域限制。
- 外部链接在系统浏览器里打开。

Run UMA locally with your own Python (install `fairchem-core rdkit`, request access to `facebook/UMA` on Hugging Face, log in), and connect to a local Ollama or vLLM without browser cross-origin limits.
