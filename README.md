<div align="center">

<img src="docs/images/banner.png" alt="CS2 Latency Bench" width="100%">

<br><br>

[![Release](https://img.shields.io/badge/release-v1.12.1-f4a51c?style=for-the-badge)](https://github.com/fanti1/cs2-latency-bench/releases/latest)

![Windows 10 | 11](https://img.shields.io/badge/Windows-10_|_11-0078D4?style=flat-square)
![NVIDIA](https://img.shields.io/badge/NVIDIA-supported-76B900?style=flat-square&logo=nvidia&logoColor=white)
![AMD](https://img.shields.io/badge/AMD-supported-ED1C24?style=flat-square&logo=amd&logoColor=white)
![Intel](https://img.shields.io/badge/Intel-supported-0071C5?style=flat-square&logo=intel&logoColor=white)
![No telemetry](https://img.shields.io/badge/telemetry-none-61d98c?style=flat-square)
![Free](https://img.shields.io/badge/price-free-f4a51c?style=flat-square)

**English** · [Português](README.pt-BR.md)

[**Download**](https://github.com/fanti1/cs2-latency-bench/releases/latest) · [Tutorial](docs/tutorial.md) · [How it measures](#how-it-measures) · [FAQ](#faq) · [Changelog](CHANGELOG.md)

</div>

---

CS2 Latency Bench opens Counter-Strike 2, plays the same scripted scene with each setting, measures every frame and tells you which settings give **your PC** the lowest latency. Then it applies them with one click.

Guides tell you what worked on someone else's PC. This measures yours.

> [!NOTE]
> The app's interface is in Brazilian Portuguese. The [tutorial](docs/tutorial.md) translates every button you need.

## Highlights

<table>
<tr>
<td width="33%" valign="top"><h3>🎯 One answer</h3>The best option of each test, how much faster it is, and a button to apply it.</td>
<td width="33%" valign="top"><h3>🔬 Real statistics</h3>Random order, repeated rounds and 95% intervals. If the difference may be luck, it says so.</td>
<td width="33%" valign="top"><h3>⚡ No wasted time</h3>Options that are clearly slower, or the same, stop being measured early.</td>
</tr>
<tr>
<td valign="top"><h3>↩️ Always restores</h3>Your settings are saved before the test and put back afterwards, even if the app is killed.</td>
<td valign="top"><h3>⏸️ Stop and resume</h3><kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd> stops at any moment. Continue later from the same point.</td>
<td valign="top"><h3>🛡️ Hands off the game</h3>Never touches CS2's memory and injects nothing. Runs offline, on official Dust2.</td>
</tr>
</table>

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/images/setup.png" alt="Choosing what to test"><br><sub><b>New test</b>: pick what to compare and press start.</sub></td>
<td width="50%"><img src="docs/images/best.png" alt="Best configuration"><br><sub><b>Best config</b>: what to change and how much you gain.</sub></td>
</tr>
<tr>
<td><img src="docs/images/tests.png" alt="Results of each test"><br><sub><b>Each test</b>: every option against what you use today.</sub></td>
<td><img src="docs/images/running.png" alt="Benchmark running"><br><sub><b>Running</b>: progress and time left.</sub></td>
</tr>
<tr>
<td><img src="docs/images/network.png" alt="Network test"><br><sub><b>Network</b>: ping, jitter and loss to Valve and FACEIT servers.</sub></td>
<td><img src="docs/images/windows.png" alt="Windows settings"><br><sub><b>Windows</b>: only settings with a measured effect.</sub></td>
</tr>
</table>

<sub>Screenshots use demonstration data. Your numbers will be different.</sub>

## Quick start

1. Download the `.zip` from the [latest release](https://github.com/fanti1/cs2-latency-bench/releases/latest) and extract it.
2. Open Steam and log in. Leave CS2 **closed**.
3. Run `CS2LatencyBench.exe` and accept the administrator prompt.
4. Choose the tests, press **Começar** (start) and leave the PC alone until it finishes.
5. Press **Aplicar no CS2** (apply to CS2).

Windows may show a SmartScreen warning because the app has no paid code-signing certificate: *More info* → *Run anyway*. You can check the file against `SHA256SUMS.txt` first.

The [step-by-step tutorial](docs/tutorial.md) has pictures and explains the results.

## What it tests

| Group | Tests |
| --- | --- |
| **Latency** | NVIDIA Reflex or AMD Anti-Lag, V-Sync, FPS limit, graphics API (DirectX 11 or Vulkan) |
| **Image** | Anti-aliasing, shadows, dynamic shadows, textures, texture filtering, shaders, particles, ambient occlusion, parallax, HDR, FSR, player contrast |
| **Display** | Resolutions your monitor supports, fullscreen or borderless, ready-made profiles |
| **Driver** | NVIDIA: Low Latency Mode, power, texture quality, FPS limit. AMD: Anti-Lag, Chill, Boost, Enhanced Sync |
| **Windows** | Power plan, Game Mode, background services, CS2 process priority |

## How it measures

```mermaid
flowchart LR
  A[Back up your settings] --> B[Unmeasured warm-up]
  B --> C[Open CS2 with one option]
  C --> D[39 s scripted scene on Dust2]
  D --> E[Every frame recorded by PresentMon]
  E --> F{Answer clear?}
  F -- no --> C
  F -- yes --> G[Restore and recommend]
```

- **Same scene every time.** Ten scripted bots, smokes, molotovs and grenades, with a camera that follows a fixed path.
- **Latency, not just FPS.** On NVIDIA it uses *PC Latency*. On AMD and Intel, the time from the start of the frame on the CPU to the screen. Average FPS, 1% and 0.1% lows and stutters are measured too.
- **Fair comparison.** Each round measures all options in random order, and options are compared within the round, so a PC that warms up over time does not favor anyone.
- **Honest answers.** t test with Holm correction and 95% intervals. "Same" is only shown when the whole interval is within ±2%.
- **Your input does not spoil it.** If you touch the mouse or keyboard, that measurement is repeated.

| Precision | Rounds | Confirms gains from about |
| --- | --- | --- |
| Rápida (fast) | 3 | 5% |
| Normal | 5 | 3% |
| Alta (high) | 9 | 2% |

<sub>From simulations with the noise measured on a real PC (1.5%), at about 80% detection.</sub>

## Requirements

- Windows 10 or 11, 64-bit
- Steam and CS2, opened at least once
- Any NVIDIA, AMD or Intel graphics card that runs CS2
- Administrator rights, needed by PresentMon

Nothing else to install: PresentMon is inside the app.

## FAQ

<details>
<summary><b>Can I get a VAC ban?</b></summary>

The app does nothing that cheats do: it does not read or write the game's memory and injects nothing. It changes the game's own config files and runs an offline map. Still, only Valve decides about VAC, and no third-party tool can promise anything on its behalf. Details in [SECURITY.md](SECURITY.md).
</details>

<details>
<summary><b>How long does it take?</b></summary>

About 20 minutes for one test at normal precision. The app shows the maximum time before you start and usually finishes earlier.
</details>

<details>
<summary><b>Can I use the PC meanwhile?</b></summary>

No. CS2 opens and closes by itself several times. If you need the PC, press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd>: your settings are restored and you can resume later.
</details>

<details>
<summary><b>What if the power goes out in the middle?</b></summary>

Open the app again. It restores your settings and offers to continue from where it stopped.
</details>

<details>
<summary><b>Does it send data anywhere?</b></summary>

There is no telemetry. The app only contacts GitHub, to update PresentMon, and the servers of the network test when you run it.
</details>

## License

Free to use. The app is not open source: you may run it on your own computers, but not modify or redistribute it. See [LICENSE](LICENSE). Third-party components keep their own licenses, in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Copyright © 2026 fanti1.

<sub>Independent project, not affiliated with or endorsed by Valve, NVIDIA, AMD, Intel or FACEIT. Counter-Strike and Steam are trademarks of Valve Corporation.</sub>
