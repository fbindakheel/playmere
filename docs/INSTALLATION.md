# Installation

**You need** 64-bit Windows 11, or Windows 10 version 1809 or later, and Microsoft WebView2, which Windows 11 includes. The setup program installs WebView2 if it is missing.

| File | Choose it if |
|---|---|
| `Playmere-Setup-x64.exe` | You want the normal installer. No administrator rights needed. |
| `Playmere-x64.msi` | You manage PCs with MSI tools. Installs for all users and needs administrator rights. |
| `Playmere-Portable-x64.zip` | You want no installation. Unzip and run; data stays in its folder. Needs WebView2. |

## The SmartScreen message
The beta is not code-signed. Windows may say it protected your PC. If you downloaded it from this repository and the check below matches, choose *More info*, then *Run anyway*. Otherwise do not run it.

## Check the download
In PowerShell, in your download folder:
```powershell
Get-FileHash .\Playmere-Gaming-Hub-v0.1.0-beta.1-Windows-x64-Setup.exe
```
The value must match the line in `SHA256SUMS.txt` on the release page.

The very first start can take several seconds. Later starts are much faster.

## Updating
Use *Settings › About › Check for updates*, or look at the release page. Close Playmere and run the new installer. For the portable version, replace the files but keep the `data` folder.

### From Nexus Gaming Hub
Playmere is the new name of Nexus Gaming Hub.
- **Setup and MSI:** close the old app, then install Playmere with the same kind of installer you used before. It removes the old version and keeps your library, settings and backups. Pin it to the taskbar again if you had it there.
- **Portable:** unzip Playmere, close the old app, and copy the old `data` folder next to `Playmere.exe`. Delete the old folder once everything looks right.

## Your data
| | Installed | Portable |
|---|---|---|
| Library, settings, artwork, mods, logs | `%LOCALAPPDATA%\app.nexushub.desktop` (the original name, kept so updates find your data) | `data` beside the program |
| Save backups | `backups` inside that folder, unless you chose another | the same |

## Uninstalling
Use *Settings › Apps* in Windows. **Your data, including save backups, stays.** Delete the folder above to remove it. If you use mods, first choose *Vanilla* and *Apply to game* for each modded game, so the original files are put back.
