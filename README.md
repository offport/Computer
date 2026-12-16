<h1 align="center">COMPUTER</h1>

<p align="center">
  <b>A command deck for your own websites: live panels around a central emblem.</b><br>
  Put the sites and tools you watch all day side by side on one wide screen, and keep a terminal behind the logo.
</p>

<p align="center">
  <img alt="Version 0.3.0" src="https://img.shields.io/badge/version-0.3.0-35d6f5">
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-35d6f5">
  <img alt="Electron 45" src="https://img.shields.io/badge/Electron-45-35d6f5">
  <img alt="Free to use, all rights reserved" src="https://img.shields.io/badge/licence-free%20to%20use-35d6f5">
</p>

![Computer with the bat signal emblem and the blue Signal theme](docs/screenshots/bat-signal.png)

<p align="center"><i>Bat signal emblem, Signal theme</i></p>

![Computer with the arc reactor emblem, the red Blood theme and the Grid background](docs/screenshots/reactor-blood.png)

<p align="center"><i>Arc reactor emblem, Blood theme, Grid background</i></p>

![Computer with the Fawx emblem, the green Neo theme and the Rain background](docs/screenshots/fawx-neo.png)

<p align="center"><i>Fawx emblem, Neo theme, Rain background</i></p>

![Computer with the DNA emblem, the purple Void theme and the Honeycomb background](docs/screenshots/dna-void.png)

<p align="center"><i>DNA emblem, Void theme, Honeycomb background</i></p>

Everything in the pictures is made-up sample data.

## Contents

- [What it does](#what-it-does)
- [Widgets](#widgets)
- [Looks](#looks)
- [Install](#install)
- [Keys](#keys)
- [Privacy and security](#privacy-and-security)
- [Credits](#credits)
- [Licence](#licence)
- [Problems and ideas](#problems-and-ideas)

## What it does

- **Panels.** Any website, a local HTML file, or a built-in widget becomes a panel. Panels sit in columns to the left and right of the emblem; drag a divider to resize, drag a title to move, press ✕ to close and Ctrl+Z to bring it back.
- **Screens.** Each tab is its own deck with its own panels and its own look. Sites on a hidden screen stay alive, or go to sleep after a while to free memory and wake where you left them.
- **The emblem.** It always sits in the middle of the window. Click it and it comes apart into a terminal; click again and it reassembles.
- **Search bar.** Type an address to open it, or anything else to search. Switch it to "ask" and the question goes to the AI service you chose, in its own page.
- **Command bar.** Ctrl+K finds any panel, screen, widget or setting by name.
- **Browsing comforts.** Per-panel address field, find in page, zoom, phone view, mute, auto-reload, "match this screen's theme", tracker blocking, separate sign-in profiles, and incognito screens that forget everything when closed.
- **Starter screens.** Home, Security, Developer, Home lab and Study layouts to begin from, or a blank one.
- **Backup.** The whole layout exports to one file and imports on another computer.
- **Remote view.** Optional, off by default: a read-only page of your deck for your phone, over HTTPS with a password.

## Widgets

Add one from **Edit → +**, or from the command bar. Each widget only asks for fresh data while it can be seen.

| Widget | What it shows | Where the data comes from |
|---|---|---|
| **Weather** | Now, the next hours and the week ahead, for your place or a city you choose. The temperature also shows in the top bar. | Open-Meteo; your place from ipwho.is unless you set a city |
| **System** | Processor load per thread, memory, disks, network speed, graphics card and uptime. | This computer |
| **World clock** | The time here and in up to eight cities. | This computer |
| **Network** | This computer's addresses, tunnels marked, and the address the internet sees. | This computer; ipwho.is for the public address |
| **Markets** | A watchlist of up to twelve symbols with price, day change and a small chart. | Yahoo Finance |
| **Telegram** | A chat with your own bot: send and receive text, attach files, paste a screenshot. | Telegram Bot API, with your bot token |
| **Notes** | A board of sticky notes in four tints; drag to reorder. | Kept in your layout |
| **Markdown notes** | Several documents per panel with write, split and read views, task lists and a toolbar. | Kept in your layout |
| **To-do list** | Tasks with due dates; reorder by dragging or Alt+Up/Down, order by date, hide finished ones. | Kept in your layout |
| **Whiteboard** | Boxes, circles, arrows, pen, text and six icons in two colours; select several, undo and redo, save as PNG, PDF or a draw.io file. | Kept in your layout |
| **Top processes** | The ten busiest programs by processor or memory. Read only. | This computer |
| **Files** | A small file manager: browse, filter, sort, rename, copy, move to the bin, new folder. Drag a file onto the Telegram panel to send it. Nothing is ever written over. | This computer |

**Duck.ai chat** is also in the add list. It is DuckDuckGo's own chat page opened as a panel, not a widget of this app.

## Looks

Every screen chooses its own look from the **Look** button:

| Setting | Choices |
|---|---|
| Theme | Signal (blue), Blood (red), Neo (green), Void (purple), each with an optional accent colour of your own |
| Emblem | Bat signal, Arc reactor, DNA, Fawx, or your own picture |
| Background | Network, Rain, Grid, Honeycomb, Plain |
| Motion | Calm, Full, None |

With motion on, the emblem moves by itself: the bat's wings ripple and a shock runs through them; the reactor's light circles the coils, its core beats and a surge goes out through it. A launch graphic plays at start and a short one on each screen switch. Motion "None", or the system's reduced-motion setting, turns all of it off.

## Install

Windows 11, 64-bit (Windows 10 should work but has not been tried).

1. Download `Computer-Setup-0.3.0.exe` from the [latest release](https://github.com/offport/Computer/releases/latest).
2. Run it. You can choose where it installs; no administrator rights are needed.

The installer is not code-signed, so Windows SmartScreen shows "Windows protected your PC" the first time. Click **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check the download first:

```
Get-FileHash .\Computer-Setup-0.3.0.exe
```

Your layout and settings live in `%APPDATA%\Computer`. Installing a newer version over an older one keeps them, and uninstalling the app does not remove them.

## Keys

| Key | Does |
|---|---|
| Ctrl+K | Command bar |
| Ctrl+E | Search bar |
| Ctrl+1 … 9 | Switch screen |
| Alt+← / Alt+→ | Step one column |
| Alt+Home | Back to the emblem |
| Ctrl+` | Terminal |
| Ctrl+L / Ctrl+F | Address / find, in the panel you are in |
| Ctrl+Z | Undo a layout change |
| F11 | Full screen |
| Esc | Leave a filled panel or close a menu |

## Privacy and security

- **No account, no telemetry.** An empty deck sends nothing at all. A widget talks only to its own service (the table above is the complete list), and requests carry no cookie, referrer, computer name or user name.
- **Websites are kept in their box.** A site in a panel runs sandboxed with no access to the app, to Node or to your files, and cannot navigate the app window or open new ones.
- **The terminal is off** until you turn it on, and turning it on is confirmed in a system dialog. It runs with your own rights.
- **Remote view is off** until you set a password. It is HTTPS only, read-only, locks out after repeated wrong passwords, and never shows incognito screens or the terminal.
- **Secrets stay local.** The Telegram token and the remote password hash are kept in the data folder, and are left out of backups.
- **Tracker blocking** uses the bundled [StevenBlack hosts list](https://github.com/StevenBlack/hosts) and can be turned off per site.

Each of these is checked by an automated test before every release.

## Credits

Built with [Electron](https://www.electronjs.org), [xterm.js](https://xtermjs.org) and [node-pty](https://github.com/microsoft/node-pty). Fonts: Orbitron, Rajdhani and Share Tech Mono, under the SIL Open Font License.

## Licence

Free to use, all rights reserved. See [LICENSE](LICENSE). The source code is not published; this repository holds the releases.

Computer is not made, endorsed or sponsored by, and has no connection with, DC Comics, Marvel, Warner Bros. or The Walt Disney Company. The emblems are the author's own drawings.

## Problems and ideas

Open an [issue](https://github.com/offport/Computer/issues).
