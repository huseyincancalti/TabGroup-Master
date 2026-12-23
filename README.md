<div align="center">

<img src="docs/logo.png" alt="TabGroup Master logo" width="110" />

# TabGroup Master

**A local workspace for saving, organizing, and restoring browser tab groups.**

[![Chrome MV3](https://img.shields.io/badge/Chrome-MV3-4285F4?logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3)

`Chrome · Edge · Brave · Vivaldi` · `v1.1.0`

</div>

TabGroup Master adds folders, a side panel, restore controls, and backup options for browser tab groups. It can keep saved groups outside Chrome's native tab-group system, and it stores extension data in the browser rather than a TabGroup Master server.

<div align="center">

**[Install](#install)** · **[Quick start](#quick-start)** · **[Features](#features)** · **[Screenshots](#screenshots)** · **[Privacy](#privacy)** · **[Architecture and build](#architecture-and-build)** · **[License](#license)**

<br>

<img src="docs/screenshots/tabgroup-workspace.png" alt="Nested tab group workspace" />

</div>

## Install

1. Download the latest [release](https://github.com/huseyincancalti/TabGroup-Master/releases) and unzip it, or use **Code → Download ZIP**.
2. Open `chrome://extensions/` and enable **Developer mode**.
3. Click **Load unpacked** and select the unzipped folder.
4. Click the toolbar icon to open the side panel.

No `.exe`, account, or setup is required for the extension.

### Optional: one-click import and file backup

The optional native host unlocks importing closed or saved groups and off-profile file backup. It needs **Python 3**, runs once, and does not require admin rights.

| Operating system | Run once |
|---|---|
| Windows | `NativeHost\install.bat` |
| macOS | `NativeHost/install.command` |
| Linux | `NativeHost/install.sh` |

Then fully restart the browser and select **Import from Chrome**.

Without Python, open Dashboard → **Settings → Import** and select a copy of the profile's `Sync Data/LevelDB` folder. The extension parses it in the browser without an install.

## Quick start

1. Open the toolbar icon to use the side panel.
2. Use **Ctrl+Shift+G** to save the current window as a group. While the window stays open, changes continue to be tracked automatically.
3. Open the Dashboard to organize groups into folders, search, import, back up, or restore them.
4. Reopen saved groups from the side panel when needed.

## Features

- **Nested folders:** Drag groups into nested folders in the workspace.
- **Free Mode (default):** Opens saved groups in their own window, outside Chrome's native group system; it does not add saved groups to the bookmarks bar.
- **Frozen tabs (default):** Restores tabs as lightweight local placeholders that navigate to the real page when selected.
- **Import from Chrome:** Imports saved or closed groups by profile with an explicit picker; browser profiles are not mixed.
- **Save shortcut:** `Ctrl+Shift+G` snapshots the current window as a group and keeps tracking changes while it remains open.
- **Cleanup:** Find unnamed or empty groups and merge duplicates, with one-click Undo.
- **Search:** Searches titles and tab URLs with accent- and case-insensitive matching, including Turkish `ç-c`, `ı-i`, and `ş-s`, with live highlighting.
- **Backups:** A local file outside the browser profile, a `chrome.storage.sync` copy, and a portable JSON export. Large backups are chunked under Chrome's 1 MB native-messaging limit.
- **Side panel:** View active groups, open or close saved groups, search, and capture the current window.
- **Dashboard:** Overview, folder workspace, cleanup, import, backup/restore, behavior settings, and connection diagnostics.

## Screenshots

<img src="docs/screenshots/tabgroup-yanyana.png" alt="TabGroup Master side panel beside a browser page" />
Review saved groups from the side panel beside a browser page.

<img src="docs/screenshots/tabgroup-cleanup.png" alt="Tab group cleanup tools" />
Find and clean up unnamed, empty, or duplicate groups.

<details>
<summary>More screenshots</summary>

<img src="docs/screenshots/tabgroup-inbox.png" alt="Tab group inbox" />
Review groups captured from the browser.

<img src="docs/screenshots/tabgroup-overview.png" alt="TabGroup Master overview" />
See an overview of saved tab groups.

<img src="docs/screenshots/tabgroup-settings.png" alt="TabGroup Master settings" />
Configure import and backup options.

<img src="docs/screenshots/tabgroup-sidepanel.png" alt="TabGroup Master side panel" />
Access saved groups from the browser side panel.

</details>

## Privacy

The extension uses `chrome.storage.local` for local data. The optional native host is a Python script that reads only the profile folders you select and writes backups to your machine. There is no TabGroup Master backend, telemetry, or account.

The optional sync copy uses `chrome.storage.sync`. Free Mode keeps groups out of Chrome's native group system. The native host is optional and is only needed for importing closed or saved groups and off-profile file backup.

The Chrome import reads saved or closed tab groups from the browser's LevelDB data. The extension escapes user-supplied text before rendering and only makes `http(s)`, `ftp`, and `mailto` links clickable.

## Architecture and build

TabGroup Master is a Manifest V3 browser extension with an optional native messaging host.

**Project layout**

```text
manifest.json        — MV3 config, commands, icons
background.js         — service worker: store, reconcile, backups, native bridge
sidepanel.*           — the daily-use side panel
dashboard.*           — the full workspace / cleanup / settings UI
suspended.*           — the frozen-tab placeholder page
lib/chrome_import.js  — pure-JS LevelDB/Snappy/protobuf importer
NativeHost/           — optional Python host (import + off-profile file backup)
```

Chrome stores closed and saved groups in a LevelDB database using an internal protobuf format (`saved_tab_group-dt-`). TabGroup Master includes two readers: a Python native host and a JavaScript LevelDB, Snappy, and protobuf parser that runs in the browser without dependencies.

The off-profile file backup is separate from the browser profile, so it survives profile resets. The sync copy can survive sign-outs, and the portable JSON export is user-controlled.

## Support

Report a bug or suggest an idea through [GitHub Issues](https://github.com/huseyincancalti/TabGroup-Master/issues), or contact the developer:

- [Hüseyin Can Çaltı](https://github.com/huseyincancalti)
- [karakedidub@gmail.com](mailto:karakedidub@gmail.com)

## License

MIT: see [LICENSE](LICENSE).

<div align="center">

**[karakedidub.com](https://karakedidub.com)**

</div>
