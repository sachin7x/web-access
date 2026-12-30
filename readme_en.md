<div align="right"> 
<details> 
<summary>🌐 Language</summary> 
<div> 
<div align="center"> 
<a href="https://openaitx.github.io/view.html?user=eze-is&project=web-access&lang=en">English</a> 
| <a href="https://openaitx.github.io/view.html?user=eze-is&project=web-access&lang=zh-CN">Simplified Chinese</a> 
| <a href="https://openaitx.github.io/view.html?user=eze-is&project=web-access&lang=zh-TW">Traditional Chinese</a> 
| <a href="https://openaitx.github.io/view.html?user=eze-is&project=web-access&lang=ja">Japanese</a> 
| <a href="https://openaitx.github.io/view.html?user=eze-is&project=web-access&lang=ko">한국어</a> 
| <a href="https://openaitx.github.io/view.html?user=eze-is&project=web-access&lang=fr">Français</a> 
| <a href="https://openaitx.github.io/view.html?user=eze-is&project=web-access&lang=de">Deutsch</a> 
| <a href="https://openaitx.github.io/view.html?user=eze-is&project=web-access&lang=es">Español</a> 
| <a href="https://openaitx.github.io/view.html?user=eze-is&project=web-access&lang=pt">Português</a> 
| <a href="https://openaitx.github.io/view.html?user=eze-is&project=web-access&lang=ru">Русский</a> 
</div> 
</div> 
</details>
</div>

<img width="879" height="376" alt="image" src="https://github.com/user-attachments/assets/a87fd816-a0b5-4264-b01c-9466eae90723" />

<p align="center">
<b>Equip your AI Agent with comprehensive web-access capabilities.</b><br/>
<a href="https://web-access.eze.is">🌐 Official Website</a> · <a href="https://mp.weixin.qq.com/s/rps5YVB6TchT9npAaIWKCw">📖 Design Details</a> · <a href="#installation">⚡ Quick Installation</a>
</p>

Standard web-access features (like basic WebSearch or WebFetch) often lack sophisticated orchestration strategies and browser automation capabilities. This Agent Skill fills that gap by providing: **web-access strategy, CDP-based browser automation, and a persistent knowledge base of site-specific behaviors.** It is compatible with any Agent that supports `SKILL.md` (e.g., Claude Code, Cursor, Gemini CLI, Codex CLI, etc.).

> Highly Recommended: [Web Access: A Skill to Maximize Your Agent's Web and Browser Capabilities](https://mp.weixin.qq.com/s/rps5YVB6TchT9npAaIWKCw). This article covers the development details of the Web-Access Skill and the design philosophy behind such Agent Skills—helping you learn how to build your own versatile, high-potential Skills.


> [!IMPORTANT]
> **Before upgrading from an older version to v2.6, please send the following message to your Agent** (starting with v2.6, browser preferences and site-specific knowledge are stored in `~/.web-access/`; since `npx skills update` will delete the old directory, you must migrate your data first to avoid losing it):
>
> ```text
> I am upgrading web-access to v2.6. Please migrate your data before upgrading: locate the installation directory of your current `web-access` skill, copy the `config.env` file from it to `~/.web-access/config.env`, and copy the entire `references/site-patterns/` directory (including all subdirectories) to `~/.web-access/site-patterns/` (on Windows, `~` refers to `%USERPROFILE%`). Ensure that you do not overwrite any existing files. Once the files have been successfully copied, proceed with the upgrade as instructed at https://github.com/eze-is/web-access. After the upgrade, run `check-deps.mjs` to verify that your browser configurations and site-specific settings remain intact.
> ```
>
> If you installed the software using Git or the Claude Code plugin, the migration will happen automatically during the upgrade; however, following these steps manually is equally safe (as it only involves copying files without overwriting any). For further details, please refer to [references/migration-2.6.md](references/migration-2.6.md). ---

## v2.6.0 Capabilities

| Capability | Description |
|------|------|
| Automated Web Tool Selection | Dynamically selects from WebSearch, WebFetch, `curl`, Jina, or CDP based on the specific scenario; tools can be combined as needed. |
| CDP Proxy Browser Interaction | Connects directly to your everyday browser (Chrome, Edge, Brave, Arc, Dia, or any other Chromium-based browser). It inherits your existing login sessions and supports dynamic pages, interactive operations, and video frame extraction. |
| Clicks & `iframe` Handling | Includes `/click` (JS-based click), `/clickAt` (native CDP mouse events), `/clickXY` (coordinate-based clicking—works within cross-site `iframe`s without requiring the tab to be active), and `/setFiles` (file uploads). Use `/frames` + `/eval?frame=` to access and read the content of cross-site `iframe`s. |
| Local Browser History/Bookmark Search | The `find-url.mjs` utility searches across Chrome and Edge for URLs—including internal systems not indexed on the public web or pages previously visited by the user—with sorting options for keywords, time windows, and visit frequency. |
| Parallel Execution (Divide and Conquer) | For multi-target tasks, the system dispatches sub-agents to execute in parallel, sharing a single proxy while maintaining tab-level isolation. |
| Site-Specific Knowledge Base | Stores operational insights (URL patterns, platform characteristics, known pitfalls) indexed by domain, allowing for reuse across sessions. |
| Media Extraction | Directly retrieves image/video URLs from the DOM, or captures and analyzes frames from videos at any specific timestamp. |

**v2.6.0 Update:**
- **Important for Upgrades:** User data has been moved to `~/.web-access/`. Browser preferences and site-specific knowledge are no longer stored within the "Skill" directory, ensuring they remain intact during future upgrades. If you are upgrading from an older version using `npx skills`, please follow the instructions in [`references/migration-2.6.md`](references/migration-2.6.md) to create a backup **before** proceeding with the upgrade. Your existing Git and Claude Code plugin installations will be migrated automatically.
- **Compatible with any Chromium-based browser** — You can now specify the path to your browser's user data directory in the `WEB_ACCESS_BROWSER` setting. This allows for the use of browsers such as Brave, Arc, Dia, Vivaldi, and Opera. The previous values—`chrome` and `edge`—remain fully supported. During initial configuration, the Agent identifies browsers by examining the top-level folder names within the application data directory. It then uses `browser-probe.mjs` to probe only the identified folders for confirmation (an approach inspired by #173; thanks to @zhangweijian97).
- **Cross-site iframes** — `GET /frames` lists the iframes on a page, while `/eval?frame=<frameId>` allows for execution within them. `GET /clickXY` performs a genuine click at specific coordinates, enabling interaction with cross-site iframes without bringing the browser tab to the foreground.
- **Removed scanning of fixed ports** (such as 9222). The `browser.id` field in the `/health` endpoint now reflects the actual file path of the data directory.
- **Fixes** — Resolved issues where `proxy-maintenance.mjs stop/restart` would report errors for active services or fail to launch new instances upon restart; corrected false positives during concurrent maintenance; fixed crashes caused by encountering directories without sufficient permissions; and ensured user preferences are preserved when retrying failed migrations.

<details><summary>v2.5.4 Updates</summary>

- **Fixed race condition causing blank new tabs** — The `/new` command now creates an `about:blank` page and completes the CDP attachment before initiating navigation, preventing the browser's initial blank document from being misidentified as the target page.
- **Target content readiness contract** — Successful navigation or a `readyState` of "complete" does not necessarily signify that a task is finished. The system now continues to monitor the page when encountering verification screens, login redirects, or asynchronous rendering, until the target content appears or it is confirmed that progress is blocked.
- **Secure transmission of full URLs** — Starting with v2.5.2, the `/new` and `/navigate` commands transmit URLs via the POST request body, ensuring that `&` characters in query parameters are not incorrectly parsed or split.
</details>

<details><summary>v2.5.2 Updates</summary>

- **Microsoft Edge support** — The CDP Proxy is no longer restricted to Chrome. It now includes support for Microsoft Edge (as well as other Chromium-based browsers, such as Chrome Canary, all integrated via a unified auto-discovery mechanism).
</details> Simply check "Allow remote debugging for this browser instance" at `edge://inspect/#remote-debugging`.
- **Persistent Browser Preferences** — Added `config.env` (ignored by Git; created from a template upon first run). Use `WEB_ACCESS_BROWSER` to set a default browser. If multiple browsers have their toggles enabled, the Agent will prompt you to specify your preference. You can also override this for a single session using `--browser <chrome|edge>`.
- **No Silent Fallbacks** — If your preferred or specified browser is not running or its toggle is disabled, the system will throw an explicit error with clear troubleshooting steps, rather than silently connecting to a different browser. Once a successful connection is established, the browser ID is "pinned" to prevent it from changing during the session.
- **Edge Support for `find-url`** — Local bookmark and history searches now scan both Chrome and Edge by default. You can restrict the search to a single browser using `--browser <chrome|edge>`.
</details>

<details><summary>v2.5.0 Update</summary>

- **Local Chrome Resource Search** — Added `scripts/find-url.mjs`, which allows you to locate URLs from your local Chrome bookmarks and history based on keywords, timeframes, or access frequency. Use cases include: finding internal organizational systems (e.g., "our XX platform"—targets not indexed on the public web), retrieving previously visited pages whose addresses you’ve forgotten, or reviewing frequently visited websites. (Thanks to @MVPGFC for suggesting these scenarios in #60.)
</details>

<details><summary>v2.4.3 Update</summary>
