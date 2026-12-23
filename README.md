# ascii-spiderman-logos

All 14 iconic Spider-Man chest emblems rendered in pure 7-bit ASCII at up to native monitor Hz (60/120+ FPS) inside standalone zero-dependency WebGL2 HTML files.

![Spider-Man Chest Logos in Pure ASCII](preview.jpg)

- **1. Studio Inspector Playground (`index.html`):** [https://deathaunter95.github.io/ascii-spiderman-logos/](https://deathaunter95.github.io/ascii-spiderman-logos/) — Frosted right-hand Inspector sidebar with a 2-column 14-logo selector + **Multi-Select Logo Playlist** (`01 Miles ITSV`–`14 Brand New Day`, custom subsets, or **`Cycle All 14 Logos`**), orthogonal **Logo Scale (`0.40×`–`1.40×`)** & **ASCII Density (`90`–`240`)** controls + editable numeric input boxes, **Cycle Speed**, **Target FPS (`30 / 60 / 120 / Max Hz`) + Live FPS Readout**, **Transition Style** (`Curated Mix`, `CRT Glitch Only`, `Geodesic Whip Only`, `Clean Cut`), **Suit Aura** (`Contoured SDF Aura` vs `Minimal OLED`), **Wallpaper Names** export toggle, **CRT Glitch / Replay FX / Ambient FX / 3D Mouse Tilt & Parallax / Sound FX**, and **100% offline client-side Wallpaper Exporter** (`Export Wallpaper (.zip)` or `Standalone .html`) that bakes your exact settings into `.zip` / `.html` + `INSTRUCTIONS.txt`.
- **2. Live Wallpaper (`wallpaper.html`):** [https://deathaunter95.github.io/ascii-spiderman-logos/wallpaper.html](https://deathaunter95.github.io/ascii-spiderman-logos/wallpaper.html) — Clean zero-overlay `#000000` OLED default (or optional Era & Suit Names HUD via `?hud=1` / Lively Customize) with offline system fallback fonts for **Lively Wallpaper**, **Wallpaper Engine**, **macOS Plash**, and **Android** (`WebLiveWallpaper` / Companion), complete with `LivelyProperties.json` native customization (`logoMode`, `cycleSeconds`, `logoScale`, `asciiDensity`, `bloomIntensity`, `fpsLimit`, `transitionMode`, `suitAura`, `showHud`, `fxEnabled`, `mouseParallax`) and `?logo=...&logos=...&scale=...&density=...&fps=...&hud=1` URL params. See [INSTRUCTIONS.txt](https://deathaunter95.github.io/ascii-spiderman-logos/INSTRUCTIONS.txt).

## PC & Android Live Wallpaper Setup ([INSTRUCTIONS.txt](https://deathaunter95.github.io/ascii-spiderman-logos/INSTRUCTIONS.txt))

`wallpaper.html` fills `16:9`, `21:9`, `4K`, and `9:16` portrait monitors edge-to-edge on pure `#000000` OLED black with dead-center framing and 3D mouse tilt/sheen parallax.

- **Ready-to-Use Default (No Tweaking Needed):** Drag-and-drop [`ascii-spiderman-logos-lively-wallpaper.zip`](ascii-spiderman-logos-lively-wallpaper.zip) straight into **Lively Wallpaper** (or open `wallpaper.html` directly in Wallpaper Engine, macOS Plash, or Android HTML wallpaper apps) to run the default 14-logo experience right out of the box.
- **Custom Pre-Configured Export (Optional):** Tune any logo, playlist, scale, ASCII density, speed, transition style, suit aura, or FX toggle inside `index.html`, then click **`Export Wallpaper (.zip)`** (or **`Standalone .html`**) in the right-hand Inspector sidebar to download a ready-to-install bundle with your exact settings baked in (`wallpaper.html`, `LivelyInfo.json`, `LivelyProperties.json`, `preview.jpg`, `INSTRUCTIONS.txt`). Works offline (`file://`) and online with zero server calls.
- **Wallpaper Engine / Web URL:** Open `wallpaper.html` directly, or lock any logo, custom playlist, scale/density, Target FPS, or Names HUD via URL query params:
  - `wallpaper.html?logos=sm2,black-suit,stark&scale=0.75&density=180&fps=max&hud=1`
  - `wallpaper.html?logo=miles-itsv&scale=0.78&density=160`
  - `wallpaper.html?logo=miles-atsv`
  - `wallpaper.html?logo=symbiote`
  - `wallpaper.html?logo=stark`
  - Supported `?logo=` / `?logos=` slugs: `miles-itsv`, `miles-atsv`, `2099`, `sm1`, `sm2`, `black-suit`, `tasm1`, `tasm2`, `advanced`, `symbiote`, `stark`, `iron-spider`, `final-swing`, `brand-new-day` (or indices `1`–`14`).

## How it works

- **Zero dependencies & `v19` WebGL2 ASCII Shader Engine:** Packed 1024×1024 RGBA emblem silhouettes, Euclidean `v11` soft SDF halos, and adaptive anatomical Dijkstra geodesic distance maps drive 4 signature transitions (**Heavy CRT TV Horizontal Sync-Loss Glitch**, **Geodesic Leg Whip-Snap with live GPU leg-hugging halo**, **Dark Radial Symbiote Overtake**, and **Nanotech Scan Rewrite**).
- **Mipmap-artifact-free `textureGrad` sampling:** Continuous screen-space `dFdx`/`dFdy` derivatives prevent `fract()` boundary mipmap spikes across every ASCII density (`90`–`240`) and viewport resolution.
- **All 14 Spider-Man Chest Logos (Option 2 Order):**
  1. `01` — **Miles Morales** (*Into the Spider-Verse*, 2018) · Velvety obsidian-to-scarlet aerosol spray mist + stepped chromatic echo pops
  2. `02` — **Miles Morales** (*Across the Spider-Verse*, 2023) · Smooth crimson-magenta ↔ electric-cyan prism aura + crackling Venom-Strike bio-electric arcs
  3. `03` — **Spider-Man 2099** (*Miguel O'Hara*, 2023) · Holographic cyber-grid + crimson/cyan laser scan
  4. `04` — **Spider-Man** (*Tobey Maguire*, 2002) · Raised gunmetal-silver bevel + crimson SDF ripple
  5. `05` — **Spider-Man 2** (*Tobey Maguire*, 2004) · Upgraded Raimi chest emblem + steel sheen sweep
  6. `06` — **Spider-Man 3 · Black Suit** (*Tobey Maguire*, 2007) · Solid silver-white arms + writhing dark symbiote outer tendrils
  7. `07` — **The Amazing Spider-Man** (*Andrew Garfield*, 2012) · Sharp vigilante silhouette + adaptive high-thorax geodesic whip
  8. `08` — **The Amazing Spider-Man 2** (*Andrew Garfield*, 2014) · Classic Webb emblem + crimson SDF aura
  9. `09` — **Advanced Suit** (*Insomniac PS4*, 2018) · Crisp white spider on red/blue contoured fabric
  10. `10` — **Symbiote Suit** (*Insomniac PS5*, 2023) · Solid silver-white PS5 emblem + dark symbiote tendril rim
  11. `11` — **Stark Suit** (*Tom Holland*, 2016–17) · Crimson fabric + rotating cyan Stark HUD targeting reticle
  12. `12` — **Iron Spider** (*Tom Holland*, 2018) · Gold/navy nanotech emblem + top-to-bottom hex assembly wave
  13. `13` — **Final Swing** (*Tom Holland*, 2021) · Canon NWH emblem with iridescent blue rim
  14. `14` — **Brand New Day** (*Tom Holland*, 2026) · MCU 2026 emblem

## Controls (`index.html`)

| Input | Action |
| --- | --- |
| Right-hand Inspector Sidebar | Lock any logo (`01`–`14`), click `Cycle All 14 Logos`, type exact `Scale` / `Density` / `Speed`, choose `Transition Style` / `Suit Aura`, or export custom `.zip` / `.html` |
| `1`–`9`, `0`, `Q`–`R` | Lock logos `01`–`09` (`1`–`9`), `10` (`0`), `11`–`14` (`Q`–`R`) |
| `Space` | Toggle between `Cycle` and locking the current logo |
| `Enter` (`Replay FX`) | Replay the active logo's landing animation + sweep |
| `G` (`CRT Glitch`) | Trigger a manual CRT horizontal sync-loss glitch burst |
| `F` (`Ambient FX`) | Toggle outer suit FX (HUD reticle, hex wave, Venom arcs, laser scan, ripples) |
| `Scale` / `Density` / `Speed` | Orthogonal size (`0.40×`–`1.40×`, `+`/`-`), character resolution (`90`–`240`), and cycle speed (`0.50×`–`2.00×`) |
| `←` / `→` | Step to previous / next logo |
| `M` (`Sound FX`) | Toggle optional procedural WebAudio SFX |
| `H` (`Hide UI [H]`) | Hide all UI overlays and center logo full-screen (move mouse to reveal `SHOW UI [H]`) |
| Mouse / Touch | Smooth 3D tilt/parallax + metallic sheen tracking; click/tap canvas to advance to next logo |

## Run locally

No build step and no `npm install`:

```bash
open index.html
```

Or open `index.html` (interactive playground) or `wallpaper.html` (zero-overlay wallpaper) in any WebGL2 browser.

## License & disclaimer

Code licensed under the [MIT License](LICENSE) © 2026 Framekind Labs.

Unofficial fan art created as a shader/creative-coding study; all characters, suits, and spider emblems belong to Marvel, Sony Pictures, Insomniac Games, and their respective creators and publishers.
