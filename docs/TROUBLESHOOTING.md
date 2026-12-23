# Troubleshooting

**A game is missing.** Press Ctrl+R to rescan. Still missing: add its folder in *Settings › Library*, or use *Library › Add game*.

**A tool shows up as a game.** Right-click it and choose *Hide*.

**The same game appears twice.** Select both with Ctrl+click, then *Actions › Merge into one game*.

**Play does nothing or starts the wrong program.** Open the game's *Launch options* and choose the program under *Start with*.

**Playtime is not counted.** Playmere must be open or in the tray. Turn on *Keep running in the tray when closed*.

**No frame rate.** Download PresentMon from [its releases page](https://github.com/GameTechDev/PresentMon/releases), choose it in *Settings › Performance*, add your Windows account to the *Performance Log Users* group, then sign out and in.

**No CPU temperature.** Windows offers no documented way to read it without a kernel driver, and Playmere does not install one.

**A backup says files were in use.** Close the game and its launcher, then back up again.

**The store offers its cloud save after a restore.** Choose the local files, or the restore is undone.

**The window is blank or does not open.** Install the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) from Microsoft. If it still fails, open an issue with the newest file from the `logs` folder.
