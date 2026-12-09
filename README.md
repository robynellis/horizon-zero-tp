# Horizon Zero TP: The Paper Wilds

[Play Horizon Zero TP: The Paper Wilds in your browser](https://robynellis.github.io/horizon-zero-tp/)

A free, unofficial fan game. Enter the Paper Wilds, scavenge TP, and recover three guardian cores to open the Bulkheaven vault. The current Unreal Engine game runs on the player's GPU using WebGPU and WebAssembly. For the best experience, use a desktop browser with hardware acceleration, a keyboard, and a mouse.

## Compatibility

The same link serves the game on every platform. The browser needs WebGPU, WebAssembly JavaScript Promise Integration (JSPI), shared memory, and OffscreenCanvas.

| Platform | Play status |
| --- | --- |
| Windows 11 x86_64 | Gameplay confirmed in Microsoft Edge. |
| Windows 11 ARM | Tested in a Parallels VM. Edge 151 and Chrome 159 loaded the game files, but neither could obtain a WebGPU adapter. Gameplay on native ARM hardware remains unverified. |
| macOS on Apple Silicon | Movement, throwing, and the map worked in Chrome. Safari 27.2 rendered Paper Wilds for over 120 frames, with one lighting shader compilation error. |
| Linux x86_64 | Untested. |
| Linux ARM | Untested. |
| Mobile (iOS, iPadOS, Android) | Touchscreen play is experimental. The game includes virtual joysticks, but some actions require a keyboard or mouse. A full touch-only playthrough remains unverified. |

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
