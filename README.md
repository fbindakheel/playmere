<p align="center"><img src="docs/logo.png" width="96" alt="Playmere logo"></p>
<h1 align="center">Playmere</h1>
<p align="center"><b>All your games. One place.</b><br>A gaming hub for Windows with save backups, mod profiles and playtime.</p>
<p align="center">
<a href="https://github.com/fbindakheel/playmere/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/fbindakheel/playmere?include_prereleases&label=release"></a>
<img alt="Windows 10 and 11, 64-bit" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4">
<img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
</p>

![Home](docs/screenshots/home.jpg)

*Screenshots show the real app with made-up games.*

## Download
### [Download for Windows — Recommended Setup](https://github.com/fbindakheel/playmere/releases/download/v0.1.0-beta.1/Playmere-Setup-x64.exe)
Best for most people. 5.5 MB, no administrator rights needed.

| Other downloads | |
|---|---|
| [MSI Installer](https://github.com/fbindakheel/playmere/releases/download/v0.1.0-beta.1/Playmere-x64.msi) | For managed PCs. 7.5 MB, needs administrator rights. |
| [Portable Edition](https://github.com/fbindakheel/playmere/releases/download/v0.1.0-beta.1/Playmere-Portable-x64.zip) | Unzip and run. 7.4 MB, data stays in its folder. |
| [SHA256 Checksums](https://github.com/fbindakheel/playmere/releases/download/v0.1.0-beta.1/SHA256SUMS.txt) | To check your download. |

These links work once the first beta is on the [releases page](https://github.com/fbindakheel/playmere/releases).

The beta is **not code-signed**, so Windows SmartScreen may warn you. [Installation](docs/INSTALLATION.md) explains the message and how to check your download.

> **This is a beta.** Backups, mods and graphics changes pass automated tests but have had little use with real games. Keep a separate copy of saves you cannot afford to lose.

## What it does
- **Library.** Finds installed games, with search, filters, favorites and collections. You can add any program yourself.
- **Playtime.** Starts games and records time from the game's own process.
- **Save backups.** Backs up saves after you play, checks each backup, and makes a safety copy before restoring.
- **Mod profiles.** Installs `.zip` and `.7z` mods, shows conflicts, and puts the original files back when you switch them off.
- **Graphics profiles.** Previews, applies and undoes settings for Unreal Engine games, Counter-Strike 2, Cyberpunk 2077 and The Witcher 3.
- **Performance.** Live hardware readings and recorded sessions you can compare. Frame rates need Intel's PresentMon.
- **Statistics.** Activity calendar, trends and a yearly recap.

| | |
|---|---|
| ![Library](docs/screenshots/library.jpg) | ![Game page](docs/screenshots/game.jpg) |
| ![Save backups](docs/screenshots/saves.jpg) | ![Mods](docs/screenshots/mods.jpg) |
| ![Performance](docs/screenshots/perf.jpg) | ![Statistics](docs/screenshots/statistics.jpg) |

## Stores
| Store | Checked with real installs |
|---|---|
| Steam, Xbox, Ubisoft Connect, Rockstar, Battle.net | Yes, on one PC |
| Epic, GOG, EA, Amazon | Not yet, only with reproduced data |

## Requirements
64-bit Windows 11, or Windows 10 version 1809 or later, with Microsoft WebView2 (included in Windows 11). GPU temperature, power and clock need an NVIDIA card.

## Speed
Measured with this release on an i7-14700K with an RTX 4080 and 50 installed games: 0.46 seconds to start, and no measurable CPU use when idle. **Memory use is 512 MB, far above the 150 MB goal, and the very first start on a new PC can take several seconds.** [Benchmarks](docs/BENCHMARKS.md) has the method and the results that are less flattering.

## Privacy and safety
No account, ads or tracking. Your library stays on your PC. Playmere does not touch anti-cheat, DRM or store logins. See [Privacy](PRIVACY.md) and [Security](SECURITY.md).

## Next
Lower memory use, more testing with real saves and mods, checks of the remaining stores, then code signing and signed automatic updates. No dates are promised.

## Questions
**Is it free?** This beta is free to use.

**Is it open source?** No. The source code is private and all rights are reserved, so it cannot be built from this page. See the [license](LICENSE.txt).

**Can it get me banned?** Playmere does not touch anti-cheat, but playing online with modified files can. Use the *Vanilla* mod profile online.

**I used Nexus Gaming Hub. Is this the same app?** Yes, with a new name. See [updating](docs/INSTALLATION.md#updating); your library, settings and backups stay.

**Is it connected to Nexus Mods or a game store?** No.

## Help
Start with [Troubleshooting](docs/TROUBLESHOOTING.md). For a bug or an idea, [open an issue](https://github.com/fbindakheel/playmere/issues/new/choose). For a security problem, [report it privately](SECURITY.md).

[User guide](docs/USER_GUIDE.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Known limitations](docs/KNOWN_LIMITATIONS.md) · [How it works](docs/ARCHITECTURE.md) · [Changelog](CHANGELOG.md) · [Report a problem](https://github.com/fbindakheel/playmere/issues) · [Contributing](CONTRIBUTING.md)

Built with Tauri, Rust, React, TypeScript and SQLite. © 2026 fbindakheel.
