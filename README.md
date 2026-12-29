<h1 align="center">ClipHarbor</h1>

<p align="center">One click on the toolbar saves the current page's video to <code>~/Downloads</code>, through a small local <code>yt-dlp</code> daemon.</p>

<p align="center">
  <a href="https://github.com/Zahamare/clipharbor"><img src="https://img.shields.io/github/stars/Zahamare/clipharbor?style=social" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/last-commit/Zahamare/clipharbor" alt="Last commit">
  <img src="https://img.shields.io/github/issues/Zahamare/clipharbor" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/Zahamare/clipharbor" alt="Top language">
</p>

ClipHarbor is a Chrome Manifest V3 toolbar extension plus a local Python daemon. When you click the button, the extension reads the URL of the current tab and sends it to a daemon listening on `127.0.0.1`. The daemon hands that URL to [`yt-dlp`](https://github.com/yt-dlp/yt-dlp), which saves the video locally. Nothing is scraped from the page, and no remote server is involved beyond the request `yt-dlp` makes for the video you asked for.

This repository mirrors and continues the work of [Jane-xiaoer/xiaoer-videolab](#provenance-and-credits). See [Provenance and credits](#provenance-and-credits) below.

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Supported sites](#supported-sites)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

1. You open a page with a video (YouTube, Bilibili, Vimeo, and others supported by `yt-dlp`).
2. You click the ClipHarbor button in the browser toolbar.
3. The extension POSTs the current tab's URL to the local daemon at `127.0.0.1:7788`.
4. The daemon runs `yt-dlp` to download the video into `~/Downloads`.
5. A macOS notification reports the finished filename.

The extension only reads `tab.url` when you click it. It does not use content scripts or scrape page contents.

## Features

- **One-click download** from the browser toolbar, no copy-pasting URLs.
- **Local-only design**: the extension talks only to `127.0.0.1`.
- **Background daemon** built on the Python standard library (`http.server`), started automatically at login.
- **macOS** support via `launchd`, and **Windows 10/11** support via a login-start task.
- **Predictable output names**: `~/Downloads/<platform>_<title>_<date>.mp4`, with the default quality capped at 1080p mp4.
- **Activity log** at `~/Library/Logs/xiaoer-videolab.log` on macOS.
- **Popup history panel** with play and open-folder actions, and the ability to cancel a stuck download (documented in the upstream credits).
- **Badge status** on the toolbar icon, showing in-progress, success, and error states.
- **Update helpers** for `yt-dlp` and the installation itself.

## Quick start / Installation

### Requirements

- **macOS** (background service via `launchd`) or **Windows 10/11** (via Task Scheduler).
- A Chromium-based browser such as Chrome, Arc, Edge, Brave, or Dia.
- `yt-dlp` and `ffmpeg`. `ffmpeg` is needed because some sites deliver video and audio as separate streams that must be merged.

### macOS

Install the engine with Homebrew:

```bash
brew install yt-dlp ffmpeg
```

Clone the repository and run the installer:

```bash
git clone https://github.com/Zahamare/clipharbor.git
cd clipharbor
./scripts/install.sh
```

When the install succeeds, the output includes a line like this:

```
✓ Daemon running at http://127.0.0.1:7788
  Log: ~/Library/Logs/xiaoer-videolab.log
```

### Windows

Install the engine with winget:

```powershell
winget install Python.Python.3.11 yt-dlp.yt-dlp ffmpeg
```

Clone the repository (or download it as a ZIP) and run the PowerShell installer:

```powershell
git clone https://github.com/Zahamare/clipharbor.git
cd clipharbor
powershell -ExecutionPolicy Bypass -File scripts\install.ps1
```

The installer registers a login-start task and asks which browser to read cookies from (`edge` or `chrome`).

### Load the browser extension

The extension is not on the Chrome Web Store, so load it manually on every platform:

1. Open `chrome://extensions/` in your browser.
2. Turn on Developer mode.
3. Choose **Load unpacked** and select the `extension/` folder inside the cloned repository.
4. Pin the ClipHarbor button to the toolbar.

## Usage

Open a page with a video, then click the ClipHarbor toolbar button. The file appears in `~/Downloads` when the download finishes.

Maintenance scripts:

| Task | macOS | Windows |
|---|---|---|
| Install | `./scripts/install.sh` | `powershell -ExecutionPolicy Bypass -File scripts\install.ps1` |
| Uninstall | `./scripts/uninstall.sh` | `powershell -ExecutionPolicy Bypass -File scripts\uninstall.ps1` |
| Update | `./scripts/update.sh` | Not listed in the repository tree |
| Auto-update `yt-dlp` | `./scripts/auto-update-ytdlp.sh` | Not listed in the repository tree |

Run these from the root of the cloned repository.

## Supported sites

ClipHarbor uses `yt-dlp`'s extractors, which cover roughly 1800 sites. The upstream project documents these categories:

<details>
<summary>Site support notes (from upstream documentation)</summary>

| Category | Examples |
|---|---|
| Tested and confirmed | YouTube, Vimeo, Bilibili, Douyin, Xiaohongshu |
| Supported through `yt-dlp` | X/Twitter, Ixigua, Instagram, Reddit, Dailymotion, Facebook, TikTok |
| Free content only | Youku, iQiyi (VIP and DRM-protected episodes are not downloadable) |
| Not recommended | Weibo, Zhihu (single-video URLs are often unavailable) |
| Not supported | Kuaishou, Tencent Video, WeChat Channels |

- TikTok and other overseas sites need a network route that can reach them.
- Douyin and Xiaohongshu use an in-page grabber, so click the button while the video is open and playing.
- Content that lives inside apps or requires packet sniffing is outside the scope of this tool.

</details>

## Project structure

```
clipharbor/
├── daemon/
│   ├── server.py                    # Local HTTP daemon on 127.0.0.1:7788
│   ├── native-host.py               # Native messaging host
│   └── com.xiaoer.videolab.json     # Service/config manifest
├── extension/
│   ├── manifest.json                # Chrome MV3 manifest
│   ├── background.js                # Service worker: reads tab URL, sends it to daemon
│   ├── popup.html / popup.js        # Toolbar popup and history panel
│   ├── popup.css
│   └── icon-16.png, icon-48.png, icon-128.png, icon.svg
├── scripts/
│   ├── install.sh / install.ps1     # Installers (macOS / Windows)
│   ├── uninstall.sh / uninstall.ps1
│   ├── update.sh                    # Update helper
│   └── auto-update-ytdlp.sh         # yt-dlp update helper
├── docs/images/                     # Installation screenshots
├── .github/workflows/ci.yml         # CI workflow
├── CHANGELOG.md
├── LICENSE
├── README.md
└── README.zh-CN.md                  # Chinese README
```

The documentation in `docs/images/` includes a guide for loading the extension: [docs/images/README.md](docs/images/README.md).

## Development

The repository has no package manifest. The daemon uses only the Python standard library, and the extension is plain JavaScript loaded unpacked.

```bash
git clone https://github.com/Zahamare/clipharbor.git
cd clipharbor
```

- Daemon code: [daemon/server.py](daemon/server.py) and [daemon/native-host.py](daemon/native-host.py).
- Extension code: [extension/background.js](extension/background.js), [extension/popup.js](extension/popup.js), and [extension/manifest.json](extension/manifest.json).
- After editing the extension, click the reload icon for ClipHarbor on `chrome://extensions/`.
- After editing the daemon, rerun `./scripts/install.sh` (macOS) or `scripts\install.ps1` (Windows) so the service picks up the change.
- CI is defined in [.github/workflows/ci.yml](.github/workflows/ci.yml).

## Contributing

Issues and pull requests are welcome. To propose a change:

```bash
git clone https://github.com/Zahamare/clipharbor.git
cd clipharbor
git checkout -b my-change
# make your edits
git add -A
git commit -m "Describe your change"
git push -u origin my-change
```

Then open a pull request on GitHub from `my-change` into the default branch. Keep changes focused, and update `CHANGELOG.md` when behavior changes. If you change user-facing text, update both `README.md` and `README.zh-CN.md`.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the full text.

## Provenance and credits

- ClipHarbor builds on **[Jane-xiaoer/xiaoer-videolab](https://github.com/Jane-xiaoer/xiaoer-videolab)**, a JavaScript project that is also known as Xiaoer VideoLab. Thanks to its author and to everyone who contributed to it.
- The upstream README credits these contributors: a popup history panel, cancel for stuck downloads, play and open-folder actions, and one-click daemon start; cross-platform Windows support with PowerShell install scripts; and the Windows feature request that started that work.
- This repository's git history has been re-authored under the Zahamare owner. The code and documentation carry over from the upstream project, and the upstream credits above are retained here.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Zahamare/clipharbor"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Zahamare/clipharbor/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Zahamare/clipharbor/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Zahamare/clipharbor star, fork and clone history" src="https://opensourceads.com/api/widget/Zahamare/clipharbor/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Zahamare/clipharbor"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Zahamare/clipharbor/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Zahamare/clipharbor/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Zahamare/clipharbor sponsor" src="https://opensourceads.com/api/widget/Zahamare/clipharbor/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Zahamare/clipharbor/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Zahamare/clipharbor/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Zahamare/clipharbor/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
