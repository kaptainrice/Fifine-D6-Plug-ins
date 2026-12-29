# Meld Studio Controller for FIFINE D6

A custom plugin that integrates the **FIFINE D6 (AmpliGame) Control Deck** with **Meld Studio** via Meld's local `QWebChannel` WebSocket API (`127.0.0.1:13376`).

## Features

- **Switch Scene:** Switch the active scene in Meld Studio (with live scene dropdown in the Property Inspector).
- **Toggle Track Mute:** Mute or unmute individual audio tracks (with live track dropdown).
- **Toggle Stream:** Start or stop streaming (`Stream` / `LIVE` state sync).
- **Toggle Record:** Start or stop recording (`Record` / `REC` state sync).
- **Live Status Banner:** Shows connection status to Meld Studio directly inside FIFINE Control Deck's settings panel.
- **Auto-Reconnect & Logging:** Automatically reconnects if Meld Studio or Control Deck restarts, and writes diagnostic logs to `meld-plugin.log`.

## Prerequisites

- **Windows 10/11** (or macOS 12+ using `run.sh`)
- **FIFINE Control Deck** (v2.9 or newer)
- **Meld Studio** with the **WebChannel Server** enabled in settings

## Installation (Windows)

1. Download the latest release `.zip` and **extract it** to a normal folder (do not run from inside the zip preview).
2. Double-click **`install-windows.bat`**.
   - Closes FIFINE Control Deck if it's running.
   - Copies the plugin to `%APPDATA%\HotSpot\StreamDock\plugins\com.custom.meldstudio.sdPlugin`.
   - Downloads Qt's `qwebchannel.js` client into `plugin\qwebchannel.js`.
   - Checks that port `13376` is listening.
3. Open **Meld Studio** (make sure WebChannel is turned on).
4. Reopen **FIFINE Control Deck**.
5. Find the **Meld Studio** category in the sidebar and drag actions onto your D6 keys.

> **Note on `launch.exe`:** If you are building from source instead of downloading a release that already includes `launch.exe`, you will need to compile `launcher.c` on Windows:
> ```powershell
> gcc .\launcher.c -o .\launch.exe
> ```
> FIFINE Control Deck requires a native executable (`launch.exe`) at `CodePathWin` and will not execute `.js` or `.bat` files directly.

## Troubleshooting

- **Actions show "Not connected to Meld Studio":**
  - Verify Meld Studio is running and listening on port `13376`:
    ```powershell
    netstat -ano | findstr 13376
    ```
  - Check if another app (such as Streamer.bot) is holding an active connection to `127.0.0.1:13376`.
  - Inspect `%APPDATA%\HotSpot\StreamDock\plugins\com.custom.meldstudio.sdPlugin\meld-plugin.log` for the exact error.
- **Windows SmartScreen / Antivirus Warning:**
  - If you distribute a pre-compiled `launch.exe`, Windows may flag it because it is self-compiled and unsigned. Users who prefer to build it themselves can inspect and compile `launcher.c`.

## Project Structure

```text
com.custom.meldstudio.sdPlugin/
├── icons/                  # Action and category icons
├── pi/
│   └── index.html          # Property Inspector UI & connection status banner
├── plugin/
│   ├── index.js            # WebSocket / QWebChannel bridge
│   └── qwebchannel.js      # Downloaded during install
├── install-windows.bat     # One-click Windows installer
├── launcher.c              # Source for the native Windows launcher
├── launch.exe              # Compiled launcher (required by Control Deck)
├── manifest.json           # StreamDock / FIFINE plugin manifest
├── package.json            # Node dependencies (ws)
└── run.sh                  # macOS launcher script
