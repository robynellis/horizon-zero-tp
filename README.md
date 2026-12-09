# Horizon Zero TP

[Play Paper Wilds in your browser](https://robynellis.github.io/horizon-zero-tp/)

A free, unofficial fan game. Enter the Paper Wilds, scavenge TP, and recover three guardian cores to open the Bulkheaven vault. The current Unreal Engine game runs on the player's GPU using WebGPU and WebAssembly. For the best experience, use a desktop browser with hardware acceleration, a keyboard, and a mouse.

## Compatibility

The same link serves the game on every platform. The browser needs WebGPU, WebAssembly JavaScript Promise Integration (JSPI), shared memory, and OffscreenCanvas.

| Platform | Play status |
| --- | --- |
| macOS | Tested on Apple Silicon. Desktop Chrome passed movement, throwing, and map checks. Safari 27.2 loaded Paper Wilds and rendered past 120 frames. One lighting shader reported a Metal compilation error during the Safari test. |
| Windows 11 | Gameplay confirmed in Microsoft Edge on a physical Alienware PC. |
| Windows 11 ARM in Parallels | Edge 151 and Chrome 159 loaded the game package, but neither could obtain a WebGPU adapter in the tested VM. |
| Linux | May work when the browser and graphics driver expose the required features. Gameplay on Linux has yet to be verified. |
| Phones and tablets | Experimental on iOS, iPadOS, and Android. The project includes virtual joysticks, but some actions use the keyboard or mouse. A full touchscreen play session has yet to be verified. |

## Controls

| Control | Action |
| --- | --- |
| WASD / mouse | Move / look |
| Shift / Space | Sprint / dodge |
| Left click | Throw a roll |
| E / Q | Interact / tornado |
| Tab / V | Full map / minimap |
| M / Esc | Toggle voices / menu |

Releases contain the packaged game. GitHub Actions checks the release checksum and file manifest and publishes the game to GitHub Pages.

[Game and asset credits](https://robynellis.github.io/horizon-zero-tp/credits.txt)
