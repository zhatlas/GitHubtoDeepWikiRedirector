# GitHub to DeepWiki Redirector

**English** · [简体中文](README.zh-CN.md)

Open a GitHub repository in DeepWiki with one click. This browser extension adds a floating icon to the bottom-right corner of the repository homepage. Click it to open DeepWiki in a new tab and keep your place on GitHub.

For example, on [github.com/microsoft/vscode](https://github.com/microsoft/vscode), the icon opens [deepwiki.com/microsoft/vscode](https://deepwiki.com/microsoft/vscode).

## Install in Chrome or Edge

1. [Download the source ZIP](https://github.com/zhatlas/GitHubtoDeepWikiRedirector/archive/refs/heads/main.zip) and extract it, or clone the repository.

   ```sh
   git clone https://github.com/zhatlas/GitHubtoDeepWikiRedirector.git
   ```

2. Open `chrome://extensions/` in Chrome or `edge://extensions/` in Microsoft Edge.
3. Enable **Developer mode** and click **Load unpacked**.
4. Select the folder containing [`manifest.json`](manifest.json). Keep that folder in place while the extension is installed.
5. Refresh a GitHub repository homepage and click the **Open in DeepWiki** icon.

The extension uses Manifest V3, JavaScript, and CSS. It requires no build step, dependencies, API key, or separate account. Firefox and Safari are untested.

## Where the icon appears

The extension looks for URLs like `https://github.com/<owner>/<repo>`, with or without a trailing slash. It skips deeper paths such as files, directories, issues, and pull requests. Custom GitHub Enterprise domains are outside its scope.

The script checks the URL alone. Some other two-part paths can match, and query strings or fragments can affect detection. For consistent results, open the repository homepage without extra parameters.

## Permissions and privacy

The content script runs on `https://github.com/*/*` and adds the icon to the page. The manifest exposes [the icon](icons/wiki-icon.png) to GitHub pages and declares no additional permissions. The extension has no analytics, persistent storage, remote code loading, or background service worker.

When you click the icon, the extension changes the hostname to `deepwiki.com` and opens the resulting URL. **DeepWiki receives the repository path and any retained query parameters.** The new tab also retains the URL fragment. The extension logs detection and navigation details in the browser console.

The extension does not upload source code, grant access to private repositories, or generate documentation. DeepWiki determines which repositories are available.

## Updates and troubleshooting

After updating the source files, reload the extension on the browser’s extensions page, then refresh GitHub.

| Problem | What to try |
| --- | --- |
| The icon is missing | Check that the extension is enabled and has access to GitHub. Refresh the repository homepage. |
| The icon opens the previous repository | Refresh the page. When GitHub switches repositories without a full reload, the icon can keep its original destination. |
| No new tab opens | Check the browser’s pop-up settings and developer console. |
| DeepWiki has no page for this repository | Check the owner and repository name. The extension does not check whether DeepWiki has indexed the repository. |

## Development and feedback

[`content.js`](content.js) handles page detection, navigation, and clicks. It also sets inline styles that can override [`style.css`](style.css). After editing, reload the extension and refresh GitHub. Check the icon on repository homepages and subpages, then test navigation between repositories and the browser’s back and forward buttons. There is no automated test suite.

[Report a bug](https://github.com/zhatlas/GitHubtoDeepWikiRedirector/issues) with your browser and extension versions, steps to reproduce, and expected and actual results. Remove private repository names and sensitive parameters from URLs and logs before posting. Pull requests are welcome.

This independent project has no official affiliation with GitHub or DeepWiki. The repository currently has no `LICENSE` file.
