# GitHub to DeepWiki Redirector

**在 GitHub 仓库首页，一键打开对应的 DeepWiki 页面。**

A lightweight Manifest V3 browser extension that adds a floating DeepWiki launcher to GitHub repository homepages.

[中文说明](#中文说明) · [English](#english) · [下载源码](https://github.com/zhatlas/GitHubtoDeepWikiRedirector/archive/refs/heads/main.zip) · [反馈问题](https://github.com/zhatlas/GitHubtoDeepWikiRedirector/issues)

## 中文说明

### 功能

- **一键访问**：点击页面右下角的 DeepWiki 图标，在新标签页打开对应地址，保留当前 GitHub 页面。
- **轻量实现**：原生 JavaScript + CSS，无第三方运行时依赖，无需构建。
- **悬浮入口**：图标固定在右下角，悬停显示 `Open in DeepWiki` 并轻微放大。
- **页面变化检测**：通过 `MutationObserver` 与 `popstate` 重新检查地址，尝试在 GitHub 站内导航后更新图标；当前限制见下文。

例如，打开仓库首页并点击图标：

| 当前 GitHub 地址 | 新标签页中的目标地址 |
| --- | --- |
| `https://github.com/microsoft/vscode` | `https://deepwiki.com/microsoft/vscode` |
| `https://github.com/facebook/react/` | `https://deepwiki.com/facebook/react/` |

扩展只负责打开地址，不会自动离开 GitHub，也不会生成文档或检查该仓库是否已被 DeepWiki 收录。

### 安装

以下为桌面版 Chrome / Microsoft Edge 的本地加载方式。其他 Chromium 浏览器可参考其扩展管理页面；Firefox 与 Safari 尚未验证。

1. 获取源码，任选一种方式：
   - [下载 ZIP](https://github.com/zhatlas/GitHubtoDeepWikiRedirector/archive/refs/heads/main.zip) 并解压。
   - 使用 Git：

     ```bash
     git clone https://github.com/zhatlas/GitHubtoDeepWikiRedirector.git
     ```

2. 在浏览器地址栏打开扩展管理页面：
   - Chrome：`chrome://extensions/`
   - Edge：`edge://extensions/`
3. 开启「开发者模式」。
4. 点击「加载已解压的扩展程序」（Load unpacked），选择**直接包含 `manifest.json` 的项目目录**，不要选择 ZIP 文件或 `icons` 子目录。
5. 确认扩展已启用，重新加载已经打开的 GitHub 仓库页面。

无需运行 `npm install` 或任何打包命令。请保留本地项目目录，浏览器会从该目录加载扩展。

### 使用

1. 打开 `https://github.com/<owner>/<repo>` 形式的仓库首页。
2. 点击右下角的 DeepWiki 图标。
3. 在新标签页查看目标页面；页面是否可用取决于 DeepWiki 对该仓库的支持与收录情况。

这是**网页内的悬浮图标**。当前没有浏览器工具栏弹出面板、设置页或快捷键。

### 适用范围与已知限制

以下说明基于当前 `manifest.json` 中的 1.1 版本：

| 场景 | 当前行为 |
| --- | --- |
| `github.com/owner/repo`，包括末尾带 `/` | 目标使用场景：显示悬浮图标 |
| 文件、目录、Issues、Pull requests 等更深层路径 | 不显示图标；请先返回仓库首页 |
| GitHub 个人主页、站点首页 | 不属于仓库首页使用场景 |
| GitHub Enterprise 自定义域名 | 不在内容脚本匹配范围内 |
| 查询参数或 URL 锚点 | 当前直接用正则匹配完整 URL，边界行为不稳定；建议使用不带参数和锚点的仓库首页 |
| 私有仓库或尚未被 DeepWiki 收录的仓库 | 扩展不检查访问权限或收录状态，也不上传源码或替用户授权 DeepWiki |

页面识别依据是 URL 格式，不会验证页面是否确实为仓库，因此某些同样具有两段路径的非仓库页面也可能出现图标。

**站内导航限制：** 如果 GitHub 在不整页刷新的情况下从仓库 A 首页直接切换到仓库 B 首页，已有图标可能仍使用创建时保存的 A 地址。安装扩展后从其他 GitHub 页面跳转进入仓库时，也可能需要刷新才能注入脚本。遇到图标缺失或目标不正确时，先完整刷新当前仓库首页。

### 权限与数据处理

当前实现：

- 内容脚本匹配 `https://github.com/*/*`，可在匹配的 GitHub 页面中运行并操作 DOM；是否显示图标由脚本进一步判断。
- 仅将 `icons/wiki-icon.png` 作为可供 GitHub 页面访问的扩展资源。
- 未声明额外的 `permissions` 或 `host_permissions`，没有后台 service worker。
- 不包含分析统计、远程代码加载、账号登录、API Key 配置或持久化存储逻辑。
- 读取当前页面 URL，在点击时将主机名替换为 `deepwiki.com` 并打开新标签页；对于被匹配接受的 URL，路径、查询参数和锚点不会主动清理。
- 点击后浏览器会向 DeepWiki 发起正常网页访问，目标地址可能包含仓库名称和原 URL 中保留的参数。DeepWiki 自身的数据处理由该服务负责。
- 会在浏览器开发者工具控制台输出页面检测与跳转信息。

### 更新与排查

**更新本地安装：**

1. 在项目目录执行 `git pull`，或将最新 ZIP 解压后更新本地文件。
2. 在浏览器扩展管理页面点击该扩展的「重新加载」。
3. 刷新 GitHub 页面。若移动了项目目录，需要重新加载对应目录。

| 问题 | 建议 |
| --- | --- |
| 右下角没有图标 | 确认扩展已启用、允许访问 GitHub，并使用不带参数的仓库首页；安装或更新后刷新页面 |
| 点击后仍打开上一个仓库 | 完整刷新当前页面，避开上述站内导航限制 |
| 点击后没有新标签页 | 检查浏览器是否拦截了弹出窗口，并查看开发者工具控制台错误 |
| DeepWiki 页面不可用 | 核对仓库路径；扩展不会检查或创建 DeepWiki 文档 |
| 修改 CSS 后没有预期效果 | `content.js` 也设置了内联样式；应同时检查对应样式赋值，并重新加载扩展与页面 |

### 项目结构与开发

| 文件 | 作用 |
| --- | --- |
| [`manifest.json`](manifest.json) | Manifest V3 配置、内容脚本匹配规则和图标资源声明 |
| [`content.js`](content.js) | 页面判断、图标创建、点击跳转及导航变化监听 |
| [`style.css`](style.css) | 悬浮图标外观与悬停效果 |
| [`icons/`](icons/) | 浏览器扩展图标及页面内 DeepWiki 图标 |

直接编辑源码，然后在扩展管理页面重新加载，并刷新 GitHub 页面即可调试。

提交改动前建议手动检查：仓库首页与末尾斜杠地址、子页面上的图标隐藏、点击目标、刷新后的行为，以及站内导航和浏览器前进/后退。仓库当前没有构建脚本或自动化测试套件。

欢迎通过 [Issues](https://github.com/zhatlas/GitHubtoDeepWikiRedirector/issues) 反馈问题，或提交 Pull Request。问题报告请包含浏览器版本、扩展版本、复现步骤、预期与实际结果；附上 URL 或日志前请移除私人仓库信息和敏感参数。

### 项目说明

本项目是独立的导航辅助工具，并非 GitHub 或 DeepWiki 官方扩展。仓库目前未提供 `LICENSE` 文件。

## English

### What it does

GitHub to DeepWiki Redirector adds a floating icon to the bottom-right corner of a GitHub repository homepage. Click it to open the corresponding `deepwiki.com/<owner>/<repo>` URL in a new tab while keeping GitHub open.

It uses vanilla JavaScript and CSS with Manifest V3. No build step, API key, or extension-specific account is required. It does not generate documentation or verify that a repository is available on DeepWiki.

### Install and use

1. [Download and extract the source ZIP](https://github.com/zhatlas/GitHubtoDeepWikiRedirector/archive/refs/heads/main.zip), or clone this repository.
2. Open `chrome://extensions/` in Chrome or `edge://extensions/` in Microsoft Edge.
3. Enable **Developer mode**, choose **Load unpacked**, and select the directory containing `manifest.json`.
4. Reload an open GitHub repository homepage.
5. Click the floating **Open in DeepWiki** icon.

Keep the source directory in place. After updating the files, reload the extension from the extensions page and refresh GitHub. Firefox and Safari have not been verified.

### Scope and limitations

- Intended for `https://github.com/<owner>/<repo>`, with an optional trailing slash. File, directory, issue, and pull request subpages are excluded.
- Custom GitHub Enterprise domains are outside the content-script match pattern.
- Detection uses a regular expression against the full URL, not repository metadata. Some non-repository paths may match; query strings and fragments have edge cases. Prefer a clean repository homepage URL.
- During GitHub navigation without a full page reload, an existing icon may retain the previous repository's destination. Refresh the current repository homepage if the icon is missing or opens the wrong target.
- Availability of documentation, including access to private repositories, depends on DeepWiki. This extension does not upload source code or grant DeepWiki repository access.

### Permissions and privacy

The content script runs on `https://github.com/*/*` and modifies the page DOM. The manifest declares no additional `permissions` or `host_permissions`, and the source contains no analytics, remote code loading, background service worker, or persistent storage.

Clicking the icon opens a normal browser request to DeepWiki. The hostname is replaced while the accepted URL's path, query string, and fragment are retained; repository names and retained query parameters may therefore be included in the destination URL. The extension also logs detection and navigation details to the browser console.

### Development and feedback

Edit [`content.js`](content.js), [`style.css`](style.css), or [`manifest.json`](manifest.json), then reload the extension and GitHub. Note that `content.js` also assigns inline styles. There is currently no build pipeline or automated test suite.

Bug reports and pull requests are welcome via [GitHub Issues](https://github.com/zhatlas/GitHubtoDeepWikiRedirector/issues) and Pull Requests. Include reproduction steps and browser/extension versions, and redact sensitive URLs or logs.

This is an independent navigation utility, not an official GitHub or DeepWiki extension. No `LICENSE` file is currently provided.
