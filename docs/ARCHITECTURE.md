# How it works

Playmere is a native Windows program written in Rust. Its window is drawn by Microsoft WebView2 through Tauri 2, with an interface in React and TypeScript.

- **The core** does everything that touches your PC: finding games, launching, tracking, backups, mods, graphics files and readings. It has no interface code, so it is tested on its own.
- **The interface** can call only a fixed list of commands. It has no direct access to files, programs or the network, and its content policy blocks outside scripts.
- **Your data** is an SQLite database plus folders for artwork, backups and mods.

**Finding games.** Each store has a small adapter that reads the store's own records: manifests, the registry or a local catalogue. Unchanged stores are skipped. Nothing scans your whole disk.

**Playtime.** Playmere looks for programs running from a game's folder and ignores launchers and crash reporters. A heartbeat every 30 seconds keeps the time safe if the PC loses power.

**Backups.** Each distinct file is stored once, compressed and named by its BLAKE3 hash, so unchanged files cost nothing and damage is detected.

**Mods.** Archives are unpacked to a private folder. Applying a profile records each file, keeps the original it replaces, and then copies. Everything can be undone.

**Background work.** Readings are taken only while you look at them or play. When idle, Playmere checks running programs every 15 seconds and otherwise waits for Windows to report changes.
