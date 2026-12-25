# Hearthstone Reconnect Plugin for HDT (deprecated)

![Status](https://img.shields.io/badge/status-deprecated-red)
![HDT](https://img.shields.io/badge/HDT-1.56%20to%201.60%20only-orange)
![License](https://img.shields.io/badge/license-MIT-green)

> [!WARNING]
> **This plugin no longer works with current versions of Hearthstone Deck Tracker.** HDT
> [stopped supporting third-party plugins](https://help.hearthsim.net/en/articles/18470784-why-does-hdt-no-longer-support-plugins)
> on November 30, 2026, starting with version 1.61. This repository is no longer maintained.
>
> **Use [HS Reconnector](https://github.com/Nykolyn/hearthstone-reconnect-tool) instead.** It's a
> standalone app that does the same reconnect and doesn't need HDT.
>
> **[⬇ Download HsReconnector.exe](https://github.com/Nykolyn/hearthstone-reconnect-tool/releases/latest/download/HsReconnector.exe)**

[![HS Reconnector main window](https://raw.githubusercontent.com/Nykolyn/hearthstone-reconnect-tool/main/docs/images/hs-reconnector.png)](https://github.com/Nykolyn/hearthstone-reconnect-tool)

## How to switch

1. Close HDT and delete the `MyReconnector` folder from `%AppData%\HearthstoneDeckTracker\Plugins`.
2. [Download HS Reconnector](https://github.com/Nykolyn/hearthstone-reconnect-tool/releases/latest/download/HsReconnector.exe)
   and run it as administrator. There's nothing to install.
3. Press **RECONNECT** or **Ctrl+F12** when combat begins, the same as before.

You can keep using HDT next to it. The app has the same **Ctrl+F12** hotkey, the same fix for the
15-second reconnect delay, and a compact button you can leave over the game. The one thing it doesn't
have is opponent board history, because that relied on HDT's own data.

## What's next

HS Reconnector is the first piece of something bigger. I'm planning a full set of standalone
Hearthstone tools with its own plugin support and many more features, and none of it will depend on
HDT. There's no release date yet. To hear about it, open the
[HS Reconnector repository](https://github.com/Nykolyn/hearthstone-reconnect-tool) and click
**Watch → Custom → Releases**.

If there's a feature or a plugin you miss,
[tell me about it](https://github.com/Nykolyn/hearthstone-reconnect-tool/issues/new).

## For HDT 1.60 and older

Everything below describes the last version of the plugin,
[1.0.1](https://github.com/Nykolyn/hearthstone-reconnect-hdt-plugin/releases/tag/v1.0.1). It stays
here for reference and gets no more updates.

The plugin adds a **RECONNECT button** and a **Ctrl+F12 hotkey** to HDT. One click drops Hearthstone's
connection to the game server, and the client rejoins the match in progress, which skips the
Battlegrounds combat animation.

### Features

| | |
|---|---|
| **RECONNECT overlay button** | Floats over the game during a match and hides in menus. Draggable; its position is saved relative to the game window, so it survives resolution changes. |
| **Global hotkey Ctrl+F12** | Works while Hearthstone has focus. You can turn it off. |
| **HDT menu** | *Plugins → My Reconnector*: show or hide the button, unlock it to drag, toggle the hotkey, *Reconnect now*. |
| **Game-server targeting** | Reads the current game server from Hearthstone's own network log. Battle.net (1119) and web ports (443/80) are never closed. |
| **Fast rejoin** | Adds reverse-DNS stubs to the hosts file automatically, so a reconnect takes well under a second instead of about 15 seconds. |
| **Crash guard** | One shared 4-second cooldown across the button, the hotkey and the menu. Reconnecting twice in quick succession can crash the game. |
| **Opponent board history** | Saves known Battlegrounds opponent boards before reconnecting and restores them only for the same match. |

### Requirements

- Windows 10 or 11
- [Hearthstone Deck Tracker](https://hsreplay.net/downloads/) 1.56 to 1.60 (built against 1.57.12)
- HDT started **as administrator**. Windows only lets an elevated process close another
  process's TCP connection.

### Installation

1. Download `MyReconnectorPlugin-vX.Y.Z.zip` from the
   [latest release](https://github.com/Nykolyn/hearthstone-reconnect-hdt-plugin/releases/latest).
2. In HDT open **Options → Tracker → Plugins → Plugins Folder**, and extract the zip there. You
   end up with `Plugins\MyReconnector\MyReconnectorPlugin.dll`.
3. Restart HDT **as administrator**. To make that permanent: right-click the HDT shortcut →
   *Properties → Compatibility → Run this program as an administrator*.
4. Go to **Options → Tracker → Plugins** and enable **My Reconnector**.

Start a match. The **RECONNECT** button appears over the game, and **Ctrl+F12** works as well.

> To verify the download, compare its hash with `SHA256SUMS.txt` from the same release:
> `Get-FileHash .\MyReconnectorPlugin-vX.Y.Z.zip`

### Usage

- **Skip a Battlegrounds fight:** once combat starts, press the button or Ctrl+F12. The game shows
  *Reconnecting…* and comes back at the end of combat.
- **Move the button:** *Plugins → My Reconnector → Unlock button position*, drag it, then untick
  the option.
- **Log:** everything the plugin does is written to HDT's log with the prefix `My Reconnector:`
  (`%AppData%\HearthstoneDeckTracker\Logs\hdt_log.txt`).
- **Standalone plugin:** BG Build Advisor and other companion plugins are optional. My Reconnector
  preserves opponent boards itself. Build selection belongs to the advisor plugin and needs a
  separate update if it resets on reconnect; see [Reconnect history](docs/reconnect-history.md).

### Troubleshooting

| Symptom | Fix |
|---|---|
| Button shows **RUN HDT AS ADMIN** | Restart HDT as administrator (see Installation, step 3). |
| Plugin missing from the plugin list, or the whole list is empty | HDT 1.61 and newer load no plugins at all. |
| Hotkey shows *(unavailable, in use)* | Another program already registered Ctrl+F12, often the standalone reconnect app. Close it, or use the button. |
| Reconnect works but takes ~15 s | The hosts-file write was blocked, usually by an antivirus. HDT's log says so. Allow it, or run [`tools/prime-dns.ps1`](tools/prime-dns.ps1) as administrator. |
| **No game-server connection, are you in a match?** | You pressed it outside a match. Nothing was closed. |
| Game crashes after several reconnects in one match | A Hearthstone bug. Give it a few seconds between reconnects. |

### How it works

In short, the plugin:

1. finds Hearthstone's game-server address in `GameNetLogger.log`;
2. saves known Battlegrounds opponent boards in memory;
3. closes that one TCP connection through the Windows `SetTcpEntry` API (`DELETE_TCB`);
4. lets Hearthstone rejoin and restores the saved boards after HDT's reset, if the match identity matches.

The full write-up covers HDT's plugin blocklist, why port 1119 must never be closed, and where
the 15-second delay comes from: **[docs/how-it-works.md](docs/how-it-works.md)**.

### What it changes on your PC

The plugin runs with administrator rights, so here is everything it touches:

- **TCP connections**: only the game-server connection owned by `Hearthstone.exe`.
- **hosts file**: a single block marked `# BEGIN HsReconnector` / `# END HsReconnector` with
  stub names under the reserved `.invalid` domain. The original file is backed up once to
  `hosts.hsreconnector.bak`. Undo it with `tools/prime-dns.ps1 -Remove`, or delete the block.
- **Settings**: `%AppData%\MyReconnector\config.txt`, which holds the button position and toggles.

It sends nothing over the network and has no telemetry. It reads Hearthstone's log files and
HDT's in-memory match state. See [SECURITY.md](SECURITY.md).

### Building from source

Requires the [.NET SDK](https://dotnet.microsoft.com/download) (8 or newer) and an installed HDT.

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

`build.ps1` compiles the plugin against the newest HDT in `%LocalAppData%\HearthstoneDeckTracker`,
checks the binary, and installs it into HDT's Plugins folder. Options:

| Flag | Effect |
|---|---|
| `-HdtPath <dir>` | Build against a specific HDT folder, for example an extracted portable HDT. |
| `-SkipInstall` | Build only. |
| `-Package` | Also create the release zip and `SHA256SUMS.txt` in `artifacts\`. |

### Related

- [HS Reconnector](https://github.com/Nykolyn/hearthstone-reconnect-tool): the same reconnect as a
  standalone Windows app, no HDT needed.
- [HDT-Reconnector](https://github.com/haoruan/HDT-Reconnector) and
  [HsReconnectTool](https://github.com/Vaiz/HsReconnectTool) use the same `SetTcpEntry` technique.
- [Hearthstone Deck Tracker](https://github.com/HearthSim/Hearthstone-Deck-Tracker)

## Disclaimer

Use at your own risk. Forcing a disconnect sits in a gray area of Blizzard's Terms of Service.
This project is not affiliated with or endorsed by Blizzard Entertainment or HearthSim.
Hearthstone® is a trademark of Blizzard Entertainment, Inc.

## License

[MIT](LICENSE)
