# Security

**Report a vulnerability privately** with [Report a vulnerability](https://github.com/fbindakheel/playmere/security/advisories/new). Please do not open a public issue. Only the newest version receives fixes.

## How the app protects you
- Runs without administrator rights. A game is started as administrator only if you turn that on for it, and Windows still asks.
- Archives and backups are checked for unsafe paths, links and decompression bombs before anything is written.
- Restoring a save verifies the whole backup, copies your current saves, and only then writes.
- Scripts run only after you approve them, and ask again when they change. Mods are never executed by Playmere.
- API keys are kept in Windows Credential Manager and are never logged.
- The tracker asks Windows only for a program's path and start time. It never reads a game's memory.

## Not signed yet
The files are not Authenticode-signed, so Windows cannot confirm who made them and SmartScreen may warn. Download only from this repository's [Releases](https://github.com/fbindakheel/playmere/releases) and [check the SHA-256 value](docs/INSTALLATION.md#check-the-download). Do not turn off SmartScreen or Windows Defender.
