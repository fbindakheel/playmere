# Benchmarks

Measured 23 December 2026 with Playmere 0.1.0-beta.1 or a slightly earlier build, as noted. Unmeasured items are listed as such.

## Real gaming PC
i7-14700K, RTX 4080, 32 GB, Windows 11 Pro, 2560 × 1440 at 280 Hz, other programs open, 50 installed games. Measured with the released portable version.

| | Goal | Result |
|---|---|---|
| Start with an existing library | under 750 ms | 462 ms (first start of the new version) |
| Check all stores again | | 127 ms |
| CPU when idle (one reading) | under 0.5% | 0.00% |
| Memory, 7 processes added up | under 150 MB | **512 MB, missed** |
| Effect on game frame rate | under 1% | **not measured** |

An earlier build on the same PC took 939 ms for its first start with a new library, 253 to 536 ms for later starts, and 455 ms for the first scan of 50 games.

The memory total counts memory shared between processes more than once. Most of it belongs to WebView2, which draws the window.

## Clean Windows machine
The Playmere release files, installed and started on a fresh Windows Server 2025 virtual machine (GitHub Actions) with an empty library.

| | Result |
|---|---|
| Very first start on a new machine | **6.4 seconds** (6.5 and 10.5 in two earlier runs) |
| Other starts | 516 to 640 ms |
| CPU when idle | 0.00 to 0.08% |
| Memory, 7 processes added up | 322 to 326 MB, of which 104 to 108 MB private |
| Installed size | 16.7 MB |

The slow case was always the first program tested on a new machine. We think WebView2's own first-time setup causes it, but have not confirmed that.

The last build under the old name and Playmere, measured one after the other on that machine:

| | Before | After |
|---|---|---|
| Starts | 547 to 645 ms | 516 to 601 ms |
| Memory | 323 MB | 324 MB |
| Private memory | 106 MB | 105 MB |

These differences are within normal variation.

## 10,000 games
A Linux development machine with 2 cores and no graphics card. **These are not Windows results.**

| | Goal | Result |
|---|---|---|
| Search, key press to result | under 50 ms | 23 ms median, 44 ms worst |
| Open a visited page | under 100 ms | 39 to 82 ms median |
| Scrolling | 60 FPS | 61 FPS average, slowest 1% of frames 27 ms |
| First scan | | 980 ms |
| Back up 50 MB of unchanged saves | | 7.4 ms |
| Verify a 50 MB backup | | 35 ms |
| Memory | under 150 MB | **572 MB, missed** |

*Settings › About* shows startup time, memory and CPU on your own PC.
