# Benchmarks

Measured 23 December 2026 with version 0.1.0-beta.1 or the build just before it. Unmeasured items are listed as such.

## Real gaming PC
i7-14700K, RTX 4080, 32 GB, Windows 11 Pro, 2560 × 1440 at 280 Hz, other programs open, 50 installed games. Measured with an earlier build (0.1.0), before the last fixes.

| | Goal | Result |
|---|---|---|
| First start with a new library | under 1,500 ms | 939 ms |
| Later starts (two) | under 750 ms | 253 and 272 ms |
| First scan of all stores | | 455 ms |
| CPU when idle (one reading) | under 0.5% | 0.00% |
| Memory, 7 processes added up | under 150 MB | **528 MB, missed** |
| Effect on game frame rate | under 1% | **not measured** |

The memory total counts memory shared between processes more than once. Most of it belongs to WebView2, which draws the window.

## Clean Windows machine
The release files, installed and started on fresh Windows Server 2025 virtual machines (GitHub Actions). Two runs with an empty library.

| | Result |
|---|---|
| Very first start on a new machine | **6.5 and 10.5 seconds** |
| Other starts | 619 to 1,025 ms |
| Memory, 7 processes added up | 330 to 336 MB, of which 106 to 109 MB private |
| Installed size | 16.7 MB |

The slow case was the first program tested on each new machine. We think WebView2's own first-time setup causes it, but have not confirmed that.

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
