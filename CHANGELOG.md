# Changelog

[Português](CHANGELOG.pt-BR.md)

Versions follow [Semantic Versioning](https://semver.org).

## 1.12.1 - 2026-12-26

### Fixed
- Network adapter: one button fixes every setting and the adapter restarts only once, instead of once per setting.
- The network adapter card could disappear right after a change, while the connection was still coming back.

## 1.12.0 - 2026-12-25

First version published on GitHub.

### Added
- If the app is killed during a benchmark, your settings are restored right away instead of the next time it opens.
- The package comes with `SHA256SUMS.txt`, and its dependencies are checked for known vulnerabilities.

### Changed
- "Undo" always goes back to your own settings, even if the app was closed between two changes, and does not mix Steam accounts.

### Security
- DLLs placed next to the `.exe` are ignored.
- PresentMon runs from a folder only administrators can write to.
- Windows tools no longer receive the user's environment variables or PowerShell modules.
- Steam, the browser and folders open without administrator rights.

## 1.11.0 - 2026-12-25 (not published)

### Added
- 95% interval on every bar, and the "uncertain" result.
- Options that are clearly slower, or the same, stop being measured early: about 23% fewer measurements in simulations.
- Standard Windows accounts, PCs with more than 64 threads, Modern Standby power plans and read-only video files.

### Changed
- Options are compared within each round, which removes the PC's drift. In simulations, 3 rounds find a 5% gain in 88% of the runs.
- Warm-ups already done are skipped, and the Windows tab opens in milliseconds.
- Benchmarks paused in 1.10.0 can't be resumed.

### Fixed
- "Check again" did not read the PC again.
- The resolution test disappeared if the monitor was off when the app opened.
- Confirming a combination with only Windows or driver settings failed.
- Resuming after a power cut could lose one measurement.

## 1.10.0 - 2026-12-09

- FACEIT servers in the network test; NVIDIA and AMD driver settings; CS2 priority test.

## 1.9.0 - 2026-12-07

- Network tab: ping, jitter, loss, bufferbloat and route to Valve's servers.

## 1.8.0 - 2026-12-07

- Windows tab and Windows tests.

## Earlier

- 1.4 to 1.7: stop and resume, longer scene, new look, resolutions read from the monitor.
- 1.3.0: first version with a change history.
