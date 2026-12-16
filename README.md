# Aetherfold

**[Download the Windows installer](../../releases/latest)** · Free single-player playtest · Windows 10/11 x64

Every spirit you defeat gives you a life. Then it gets back up, right where it fell, and keeps flying. How many times can you stop the same swarm before it reaches the far side of the garden?

![A wave of petal moths crossing the garden between the three towers](images/Wave.jpg)

## Play your first wave

1. Download **Aetherfold-0.1.0-Win64-Setup.exe** from Releases. Run the installer and choose **Play Aetherfold**. You can open it again from the Start menu.
2. Press **4** and click a gold tile to build a Tempest. Gold tiles give towers 50% extra damage. Watch the blue route bend as you place walls around the numbered gates.
3. Press **Space** to start. Press **C** to fly alongside the moths, then **C** again to see the whole board. Keep at least one life through ten waves.

**Try a pairing.** Place Frostbloom just before Sunspire on a long straight. Frostbloom slows the swarm, and Sunspire hits chilled spirits 35% harder. Between waves you can sell a tower for a full refund.

![Frostbloom and Tempest fire on the same group of moths in follow view](images/Detail.jpg)

## Controls

| Keys | Action |
| --- | --- |
| 1 / 2 / 3 / 4 | Wall / Sunspire / Frostbloom / Tempest |
| Left click / Right click | Place or inspect / Cancel |
| Q / E | Choose an upgrade for the selected tower |
| Z / Delete | Undo / Sell |
| Space / F | Start or pause / Cycle 1×, 2× and 4× speed |
| WASD / Wheel / Home | Pan / Zoom / Reset camera |
| C / H / M | Follow the swarm / Help / Sound |
| Esc | Close a panel, cancel selection or open the menu |

## Before installing

Use a DirectX 12 graphics card with Shader Model 6 support, a mouse and keyboard, and about 1 GB of free space for the installer and game. The game opens in a 1600 × 900 window. Setup includes the Microsoft Visual C++ x64 runtime and may request permission to install it. Unreal Editor is unnecessary.

This early build is unsigned. Windows may show an unknown publisher warning. You can compare the installer against **SHA256SUMS.txt** in the same release with PowerShell.

```powershell
Get-FileHash .\Aetherfold-0.1.0-Win64-Setup.exe -Algorithm SHA256
```

To uninstall, choose **Aetherfold** in Windows Settings under Apps. To report a bug, open an issue with the wave, the towers you placed and what happened.

This repository hosts the playable Windows build and its guide. The installer includes the playtest agreement and third-party notices.
