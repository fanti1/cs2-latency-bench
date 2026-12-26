# Security

[Português](SECURITY.pt-BR.md)

## Reporting a problem

Open an issue without the technical details and ask for a private channel. Only the latest release gets fixes.

## What the app does and does not do

- **It never reads or writes the game's memory** and injects nothing into it. It uses the game's own config files, an offline official map, the drivers' official settings APIs, and Intel's PresentMon, which listens to Windows' own frame events (ETW).
- **It runs as administrator** because PresentMon needs it. So that no other program can take advantage of that:
  - PresentMon runs from a new folder that only administrators can write to, and that copy is the one verified. Updates must carry Intel's signature.
  - DLLs requested by name only come from the Windows folder, never from the folder of the `.exe`.
  - Windows tools start by their full path and without the user's environment variables.
  - Steam, the browser and folders open as the regular user, without administrator rights.
- **Everything a benchmark changes is saved to disk first** and restored at the end, on stop, on error, and if the app is killed. After a power cut, it is restored the next time the app opens.
- **No telemetry.** The app connects to GitHub (PresentMon updates) and, only when you run the network test, to the servers being measured.

## Known limits

- The `.exe` has no code-signing certificate, so Windows SmartScreen may warn. Check the download against `SHA256SUMS.txt`.
- The whole app is elevated, including its window. The window only loads files embedded in the app, never websites.
