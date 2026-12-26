# Tutorial

[Português](tutorial.pt-BR.md) · [Back to the README](../README.md)

From download to your best settings in six steps. The app is in Brazilian Portuguese, so every label below comes with its translation.

## 1. Prepare the PC

- Open Steam and log in. Leave CS2 **closed** and up to date.
- On a laptop, plug in the charger.
- Close browsers, recorders and overlays. The app lists the ones it finds and can close them for you.
- If you use Steam launch options such as `+fps_max` or `-vulkan`, remove them for now. Steam adds them to every measurement. The app warns you when it finds one that interferes.

## 2. Open the app

Extract the `.zip` and run `CS2LatencyBench.exe`. Accept the administrator prompt, which is needed to record the game's frames.

If Windows shows "Windows protected your PC", press *More info* → *Run anyway*. The app has no paid code-signing certificate.

The badge in the top right corner should say **PRONTO** (ready). If it says **PENDENTE** (pending), click it to see what is missing.

## 3. Choose the tests

<img src="images/setup.png" alt="New test screen" width="820">

Each card is one test and shows the options it compares. For a first run, choose **NVIDIA Reflex** (or Anti-Lag on AMD) and **Anti-aliasing**: they are quick and usually matter most.

| On screen | Meaning |
| --- | --- |
| Precisão: Rápida / Normal / Alta | Precision: fast / normal / high. Confirms gains from about 5%, 3% and 2% |
| Tempo · no máximo | Longest it can take. It usually finishes earlier |
| Começar | Start |

## 4. Let it run

<img src="images/running.png" alt="Benchmark running" width="820">

CS2 opens and closes by itself many times. **Do not use the PC.** If you touch the mouse or keyboard, that measurement is thrown away and repeated.

The first launches are not measured: the game compiles shaders, which can take a few minutes after a driver or game update.

**Need the PC?** Press **Parar** (stop) or <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd>, even with the game open. Your settings go back to normal, and what was measured is kept. Next time, press **Retomar** (resume) to continue.

You can't resume if you change CS2's video settings, the graphics driver or Steam's launch options in between, because the comparison would not be fair.

## 5. Read the result

<img src="images/best.png" alt="Best configuration" width="820">

The big number is how much lower your latency gets with the best option. Each line is one change worth making:

| Label | Meaning |
| --- | --- |
| **Confirmado** | Confirmed: the difference is real, not luck |
| **Provável** | Likely: it was faster, but may still be luck. Run again with high precision |
| **Igual** | Same: less than 2% apart, choose what looks better |
| **Incerto** | Uncertain: too close to tell |
| **Atual** | What you use today |

<img src="images/tests.png" alt="Each test" width="820">

In the charts, green to the left is faster than what you use today and red to the right is slower. The thin white line shows where the real difference is, with 95% confidence. A red tag such as `1% LOW −16%` means the option makes the game less smooth.

## 6. Apply it

Press **Aplicar no CS2** (apply to CS2) with the game closed. A backup is made first, and **Desfazer** (undo) brings your own settings back.

## The other tabs

**Rede** (network) takes about a minute and measures ping, jitter and packet loss to the nearest Valve and FACEIT servers. It also shows how much your ping rises when someone uses all the bandwidth (bufferbloat).

<img src="images/network.png" alt="Network test" width="820">

**Windows** shows only settings with a measured effect on games, and says why popular "tweaks" were left out.

<img src="images/windows.png" alt="Windows tab" width="820">

**Histórico** (history) keeps every test and charts your latency over time.

<img src="images/history.png" alt="History" width="820">

## If something goes wrong

| Problem | What to do |
| --- | --- |
| CS2 does not open | Open it once from Steam and check for updates or pop-ups |
| "Cache de shaders da NVIDIA cheio" (shader cache full) | Press **Limpar agora** (clean now). To avoid it, set *Shader Cache Size* to *Unlimited* in the NVIDIA Control Panel |
| Measurements keep repeating | Something is using the mouse or taking focus: close overlays and other apps |
| The app or the PC crashed | Open the app again: it restores your settings and offers to resume |

## Where files are kept

- Results: `Documents\CS2 Latency Bench`
- Backups and preferences: `%LOCALAPPDATA%\CS2LatencyBench`

To uninstall, undo the changes you don't want to keep, then delete the `.exe` and these folders.

<sub>Pictures use demonstration data.</sub>
