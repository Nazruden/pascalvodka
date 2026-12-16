# PascalVODKA

**VODKA for NVIDIA GTX 10 (Pascal) cards.** An unofficial fork of [VODKA](https://github.com/skuza-oss/vodka) that carries the GTX 10 support of [pascal-gtx10](https://github.com/cicicitroen/pascal-gtx10): mesh-shader emulation on cards that have no mesh shaders, a live-tunable indirect-light stand-in, clean ray misses, frame generation on any card, and the pack's Pascal-specific fixes.

VODKA (by **skuza**) is a high-performance standalone Windows x64 fork of `larp`, an Xbox Series compatibility layer. It runs the title from a copy you supply and focuses on pushing rendered frame rates, VRAM stability, and effortless PC setup. This fork keeps VODKA's CPU-side work and adds what a GTX 10 card needs to render the title at all. It was built and measured on a **GTX 1080 Ti**.

**This repository and its release ZIP contain no original game files, game code, game assets, saves, caches, or proprietary SDK binaries.** Supply your own copy of the Xbox Series title. The project is independent of the game's developer and publisher. The layer uses replacement HLSL written by hand or adapted from the layer's own shader translation output. See `shaders/replace/README.md` in the source tree.

All documentation in this repository is **English only**.

## Upstream projects

- **VODKA** — the base fork, by skuza and contributors: [skuza-oss/vodka](https://github.com/skuza-oss/vodka)
- **pascal-gtx10** — the GTX 10 pack this fork ports, by cicicitroen and contributors: [cicicitroen/pascal-gtx10](https://github.com/cicicitroen/pascal-gtx10)
- **larp** — the Xbox Series compatibility layer both are built on: [larpcity/larp](https://github.com/larpcity/larp)
- **Current base** — VODKA **v0.7.6** (PascalVODKA 0.9.1 on branch `cursor/upstream-v076-merge-d382`; prior 0.9.0 merge is PR #1). See [CHANGELOG.md](CHANGELOG.md) for what was taken and what was kept.
- **Tracking upstream** — remotes, branches, merge steps and conflict hotspots: [UPSTREAM.md](UPSTREAM.md)

## What this fork adds

- **Mesh-shader emulation (meshemu)**: the pack's mesh-shader conversion, corner batches and skip lists, so a Pascal card can run the title's mesh pipelines through the compute path.
- **Indirect-light stand-in**: a live-tunable ambient light pass (`ambient-live.txt`) that keeps interiors and overcast scenes lit when the card has no ray tracing. Offsets and smoothing are adjustable while the game runs.
- **Clean ray misses and Pascal lowering**: `LARP_RT_MISS` translation, barycentric and 16-bit lowering, and the TEX LAYOUT hang skip for GTX 10 drivers.
- **Lighting on cards without ray tracing**: a device below ray-tracing tier 1.1 makes every substituted ray-tracing site miss by itself, so the passes that write the lighting run instead of being refused (that refusal is what reads as black shadows and blinding emissives). `LARP_SOFT_RT=1` goes further: no site is substituted, each program keeps its BVH walk and the node test runs in software — real GI, reflections and ray-traced shadows, at shader-core cost.
- **Local-light shadows without ray tracing**: the five local-light shadow-ray programs have no translation, so on a card below tier 1.1 they used to be dropped, the shadow mask was never written, and everything near a street lamp, headlight or sign read as fully shadowed (black cars, windows and sky edges at night). Each now ships a *miss form* (`<hash>.compute.miss.dxil`, built with `-D LARP_RT_MISS`) that runs the pass with every shadow ray missing: lights reach the geometry they touch, without ray-traced occlusion. The log shows `with_miss_form=5` and no dropped draws.

- **Native rendering as a choice**: with the upscaler off, the render scale now takes effect (`LARP_RENDER_SCALE=1/1`, `2/3`, `0.5`; `1/1` renders the whole output, where the title's own upscaler always rendered two thirds), and FSR's native mode (`upscaler_mode=1.0`) renders at the output size instead of falling back to two thirds. Both measured on the GTX 1080 Ti at 1920x1080.
- **MVFG frame generation on any card**: the layer's own multi-frame generator (`frame_generator = mvfg`, up to 4x) beside FSR, plus `LARP_FG_TURN_RESET` (degrees) so a fast camera turn shows the real frame instead of a smeared generated one.
- **Pascal stability fixes**: the phone-screen-by-day fix, the far-cascade shadow skip (`GTX10_OMBRES`), the `LARP_LEAVE_OUT` skip list merged into VODKA's, and the Windows system D3D12 runtime selector (`LARP_AGILITY=0`) for cards that crash with the Agility SDK at world entry.
- **Benchmark mode**: `scripts/bench.ps1` measures a repeatable window from the layer's own per-frame log (`LARP_HITCH_MS=1` in a benchmarking profile): base fps, p50/p95/p99, 1% low, max, the frame-time split (prep, GPU wait), and the draw count so two runs can be checked for the same scene. `-Compare a,b` prints the delta and warns when the draw counts differ by more than 10%. It waits for the world before measuring and holds the camera still by alternating W and S.
- **Diagnostics**: `LARP_HITCH_MS` logs every real frame gap over the given milliseconds with where the time went (preparing, GPU wait, copyback, pipelines).
- **Quality-of-life**: an `exposure` setting (`LARP_EXPOSURE`, -2.0 to +2.0 EV), optional full pipeline retention at startup (`LARP_KEEP_GRAPHICS_PIPELINES`, `LARP_KEEP_WORLD_LOAD`), and `LARP_RESERVE_F5` so F5 stays with the Kerosene trainer (on-foot toggle moves to Shift+F6).

### Measured on a GTX 1080 Ti

| Test | Result |
|---|---|
| VODKA + Pascal port vs the LarpCity 1.3.1-rc.2 build, same spot, ~3,400 draws | **32.0 vs 26.9 fps (+19%)** |
| Sustained idle in-world, 3x MVFG | **30.7 real fps**, zero frame gaps of 70 ms or more over 10 minutes |
| Present rate | about 92 presents/s (3 x 30.7), above a 60 Hz display |

Conditions: tuned `settings.ini`, full textures, shadows on, effects high, render scale 0.9 with 4x MVFG, pipeline caches warm. Frame rate depends on the scene, the driver and the card.

## Requirements

- **An NVIDIA GTX 10 (Pascal) card** is the target. Tested here on a **GTX 1080 Ti**; the pack reports a GTX 1080, GTX 1070 Ti and GTX 1070 working, with 6 GB of VRAM or more. RTX cards also work and keep VODKA's own DLSS/Streamline features (including optional **Reflex 2 Frame Warp** when the GPU and runtimes support it). AMD and Intel cards are not supported here: AMD cards often crash in the driver's shader compiler. On AMD, use upstream VODKA's experimental Radeon path or [LarpCity's AMD build](https://github.com/larpcity/larp/releases).
- **Windows 10 1909 or newer** x64 and an x86-64-v3 CPU with AVX2. The layer needs D3D12 enhanced barriers (`D3D12_OPTIONS12`) and `ID3D12Device10`: the package ships the **Agility SDK 1.620.2** in `D3D12\` for that, which is what makes older Windows work. On Windows 11 24H2+ you can also use the system runtime with `LARP_AGILITY=0`. Without either, the layer makes no device (`no D3D12 device; command lists will not run ... 0x887A0004`).
- A Direct3D 12 GPU and driver with Shader Model 6.6, Resource Binding Tier 3 for direct descriptor indexing, and support for 32-lane waves. On Pascal, hardware ray tracing is not used: the fork substitutes misses or software walks instead. Other GPUs, drivers, and the Series X preset may behave differently. [Direct3D 12 descriptor indexing requirements](https://microsoft.github.io/DirectX-Specs/d3d/HLSL_SM_6_6_DynamicResources.html#device-capability).
- The package carries **Microsoft's Agility SDK 1.620.2** in `D3D12\`, which is what provides the enhanced barriers the layer needs on Windows 10 and older Windows 11. Verified on a GTX 1080 Ti (device made, world entered, no removal); the pack's "Agility crashes GTX 10 at world entry" note predates 1.620.2. On Windows 11 24H2+ you can set `LARP_AGILITY=0` to use the system runtime instead. The downloader also offers DLSS, FidelityFX, Streamline, Reflex 2 Frame Warp, and SDL3 for the features you use.

The release already carries **`d3d12.dll`** beside `vodka.exe`, the mesh-shader proxy from the pascal-gtx10 pack (with its `meshemu\` folder: skip lists and the converter it runs). On a GTX 10 card it is required: it converts the title's mesh draws into vertex draws, and without it those draws are dropped. You still fetch the FidelityFX runtime (FSR) yourself with `scripts\get-runtimes.ps1 -Components FSR`.

**Do not copy files from the pascal-gtx10 pack over this folder.** That is a different build layout: it brings its own `larp.exe`, and pasting it in replaces the layer instead of patching it. This package is the patched layer already, with the proxy, its converter and the Agility runtime in the right places.

**Which D3D12 runtime runs is automatic.** With `D3D12\` present the layer asks for the Agility runtime (SDK 620), which is what makes Windows 10 work; the log then says `D3D12 runtime: asking Windows for SDK version 620`. Set `LARP_AGILITY=0` to use Windows' own runtime instead — that needs Windows 11 24H2+, and the log says `no D3D12\D3D12Core.dll beside larp.exe`.

## Quick start

Download `vodka-win64.zip` and `SHA256SUMS.txt` from the latest [release](https://github.com/CheatoOfficial/pascalvodka/releases), compare the hash (`Get-FileHash -Algorithm SHA256 .\vodka-win64.zip`), then extract the ZIP to a writable folder outside your game directory.

**One command does the rest.** Double-click **`Install.cmd`** and paste your game folder when asked, or run:

```powershell
.\Install.cmd "F:\Games\YourGameFolder"
```

It fetches the FSR runtime, checks the package, verifies the game folder, runs the preflight, and launches. Nothing is installed system-wide and no environment variables need setting.

### What it runs

| Script | What it does |
|---|---|
| `Install.cmd` | One-click wrapper for `scripts\install.ps1` |
| `scripts\install.ps1` | The whole sequence: package check → FSR → game folder → preflight → launch |
| `scripts\get-runtimes.ps1` | Downloads FidelityFX (`-Components FSR`), verified by SHA-256 |
| `scripts\import-game.ps1` | Checks the folder holds `game_scarlett_master.exe`, saves it to `game-path.txt` |
| `scripts\check-install.ps1` | Names anything missing and the command that fixes it |
| `Run-Pascal.cmd` | Starts the layer with the tuned Pascal profile (FSR 0.9 → 1728×976, MVFG 4×, far shadows, intro skipped) |

### By hand, if you prefer

```powershell
.\scripts\get-runtimes.ps1 -Components FSR
.\scripts\import-game.ps1 "F:\Games\YourGameFolder"
.\scripts\check-install.ps1
.\Run-Pascal.cmd
```

`import-game.ps1` remembers the folder, so `check-install.ps1` and `Run-Pascal.cmd` take no arguments afterwards.

### First launch

Pipelines compile once (a few minutes, a counter at the top of the screen). Every launch after that is quick.

`Install.cmd` offers to precompile them during setup, so the first launch is instant — it takes 10–30 minutes once and can be skipped with `n`, or run later with `.\scripts\install.ps1 -Precompile`. If something looks wrong, run `.\scripts\check-install.ps1` first; it is the same check `Install.cmd` runs.
### GUI launcher

Keep `vodka-launcher.exe` beside `vodka.exe`. Start on **Play**, choose your game folder and install the recommended files under **Runtimes** (FSR for GTX 10; DLSS, Streamline, and **Reflex 2 Frame Warp** on RTX when you want those features). Use **Repair** for files that fail verification. Set graphics options on **Play** (including **Reflex 2 Frame Warp** and reach when your GPU supports them) and remap keys in **Settings → Controls**. Customize your theme in **Settings → Game & Paths** (synced live to the in-game `F9` HUD, `F10` menu, and pipeline banner via `LARP_OVERLAY_THEME`). Changes save automatically to `settings.ini` and the launcher config. The launcher checks GitHub Releases for SHA-256-verified updates. If the launcher reports a missing Microsoft Edge WebView2 Runtime, install or repair the Evergreen Runtime and reopen it. The `vodka.exe` command line works without WebView2.

To watch the opening videos, turn off **Settings → Game & Paths → Skip Intro Movies** before starting the game.

**Go back to an older version** in **Settings → Game & Paths → Previous versions**. Select an eligible stable release from v0.4.15 onward, then confirm **Install and restart**. Game files, saves and caches stay in place. Use **Check updates** to return to the latest release.

### First-person camera

First-person FOV requires the supported 1.0.2.1 game executable. Open **Settings → Graphics → First-person FOV** or use **F10 → HDR & FX** in the game. Select **Default** to keep the original camera, or choose 70° to 120°. The number is the base horizontal angle on a 16:9 screen. Zoom and camera effects can change the visible angle. **F7** switches camera mode on supported builds.

### HDR

Turn on HDR in Windows, enable **HDR10** in **Settings → Graphics**, then restart the game. Adjust the four sliders there or use **F10 → HDR & FX** for live changes. **Default** keeps the game's own picture settings. Other values override the game's HDR menu each time it applies settings.

- **HDR peak brightness** (`hdr_peak_brightness`) sets the brightest highlights. Match your display's peak brightness. Choose 400 to 2000 nits in steps of 100, or 2500, 3000 or 4000. The game defaults to 1000.
- **HDR black level** (`hdr_black_level`) controls shadow depth. Lower values give deeper blacks.
- **HDR brightness** (`hdr_brightness`) controls overall brightness within the peak limit. Both brightness and black level range from 0 to 100 in steps of 5 and default to 50.
- **HDR HUD brightness** (`hdr_paper_white`) sets the brightness of the HUD, menus and overlays. Choose 80, 100, 120, 150 (default), 180, 203, 250, 300, 400 or 500 nits. Direct `vodka.exe` launches also accept `LARP_HDR_PAPER_WHITE` from 80 to 500. The launcher clears this variable, so use the slider when launching from there.

If the picture starts dim, change an HDR picture value in F10 and change it back. The game normally gets a one-frame black level adjustment shortly after the world appears to refresh its HDR settings. Set `LARP_HDR_REFRESH=0` to disable this startup workaround for troubleshooting.

### Linux launcher

Windows and Linux use the same Tauri launcher. On Linux, install GTK 3 and WebKitGTK 4.1, extract `vodka-linux-x86_64.tar.gz` on a Linux filesystem and run `./vodka-launcher` inside the extracted `vodka` directory. In **System**, choose Proton with umu or an initialized Wine prefix for the Windows runtime, then select **Check setup**. Linux support is experimental. See the [Linux guide](linux/README.md) for dependencies, manual updates and command-line helpers.

### Command line

Open PowerShell in the extracted folder. This example downloads the Direct3D runtime, DLSS, Streamline, MFG-Unlocker (for RTX 20/30/40 DLSS Frame Generation), FidelityFX, and SDL3. Use `-Components D3D12` for the Direct3D runtime alone. The downloader verifies pinned SHA-256 digests and saves upstream license terms beside them.

```powershell
.\scripts\get-runtimes.ps1 -Components D3D12,DLSS,Streamline,MFG,FSR,SDL3
$env:LARP_DLSS_PATH = Join-Path $PWD.Path 'dlss'
$env:LARP_STREAMLINE_DIR = Join-Path $PWD.Path 'streamline'
$env:LARP_MFG_UNLOCKER = Join-Path $PWD.Path 'mfg\MFGUnlocker.dll'
$env:LARP_FSR_PATH = Join-Path $PWD.Path 'fsr'
$env:LARP_RESOLUTION = '1920x1080'
$env:LARP_FRAME_RATE = '60'
.\vodka.exe run 'F:\Games\Xbox Series Title\game_scarlett_master.exe' --execute --console series-s
```

Run `.\vodka.exe config` to see the active data and cache paths. On Windows they default to `%LOCALAPPDATA%\larp\data` and `%LOCALAPPDATA%\larp\cache`. Set `LARP_DATA_DIR` and `LARP_CACHE_DIR` to use other locations outside the source checkout.

### GTX 10 settings

Pick the layer's own frame generator; nothing else is Pascal-specific:

```ini
frame_generator = mvfg
frame_generation = 3x
```

`LARP_FRAME_RATE` pins the rendered rate (for example `20`) so the generated frames land evenly; `LARP_FG_TURN_RESET=8` shows the real frame when the camera turns more than 8 degrees between two real frames. The pack's ambient light stand-in is tuned live in `ambient-live.txt`; `GTX10_OMBRES=far` skips distant cascade shadow draws. `LARP_AGILITY=0` is only for a folder that has an Agility SDK `D3D12\` in it.

On a card without ray tracing (every GTX 10) the layer makes the substituted ray-tracing sites miss by itself, so their passes still run and the ambient stand-in covers what the misses leave. The local-light shadow passes, which have no translation, use the `.miss.dxil` files in `shader-replace\` for the same result; keep them when you update. If night scenes go black around lights, check the log for `passed over` warnings: a missing miss form drops its pass. Keep `ambient-live.txt` at its shipped values (`ambient=6`, `night=0.05`): raising them only hides a missing pass and washes out the day. `LARP_SOFT_RT=1` instead keeps each program's BVH walk and traces it on the shader cores — the real lighting, at a large cost. Pair it with 1280x720 FSR performance, an empty `LARP_SHADER_REPLACE` folder and a cleared `cache\shaders`.

### DLSS 5 Neural Rendering

Neural Rendering is experimental and off by default. It requires native Windows, an active upscaler and a current NVIDIA driver. Use **Get Runtimes** to install the model. GeForce RTX 50 and recognized RTX PRO Blackwell workstation and laptop GPUs require a signed NVIDIA model and confirmation from NGX. GeForce RTX 20/30/40 and recognized RTX A-series and RTX Ada workstation and laptop GPUs prefer the signed model and can use the SHA-256-verified openNR fallback with driver 610.88 or newer. A model number alone, such as RTX 5000, does not identify the architecture.

### Native DLSS Frame Generation on RTX 20/30/40/50 (Built-in MFG-Unlocker)

On NVIDIA RTX GPUs (including RTX 20/30/40 series), the launcher integrates [Universal MFG-Unlocker v1.7.3](https://github.com/dashdogy/MFG-Unlocker) directly alongside NVIDIA Streamline so you get **native DLSS Frame Generation (2×–4×) + NVIDIA Reflex** with much higher visual quality than FSR Frame Generation:

```ini
upscaler = dlss
upscaler_mode = quality
frame_generator = dlss
frame_generation = 2x
reflex = on
```

Game Default (TAAU) uses the game’s own upscaler. At 1920×1080 it renders at 1280×720. Existing `upscaler = off` settings keep this behavior. On Pascal, set the **render scale** (or `LARP_RENDER_SCALE`) to change the title’s own render and resolve sizes on that path (see **GTX 10 settings** above).

`upscaler_mode` takes `native` (full output resolution with DLSS or, on GTX 10, FSR when pools allow), `ultra quality`, `quality`, `balanced`, `performance` or `ultra performance`.

For Series S DLAA, select an output resolution up to 2560×1440, then choose DLSS and Native / DLAA. Auto works if it selects DLSS. Native mode is experimental on Series S and falls back to Quality if the memory checks fail.

With DLSS, FSR or XeSS, Auto selects Quality on Series S and Performance on Series X. Scaled render sizes round to whole 16-pixel tiles to keep reflection buffers aligned: at 1920×1080, Quality renders at 1280×720 and Performance renders at 960×544 on either profile (1920×1088 for Series X Performance at 3840×2160). DLAA uses the exact output resolution. The launcher shows the expected input size beside each mode. Press F9 to see the game’s actual render and output sizes. The separate DLSS model preset changes how DLSS processes the image.

Choose **Performance overlay size** in **Graphics** or **F10 → HDR & FX** to resize the F9 panel from 75% to 200%. The panel shrinks to fit smaller windows. The default is 100%. An explicit `LARP_PANEL_SCALE` value such as `125%` overrides the saved size.

**XeSS frame generation** — Install **Intel XeSS** under **Runtimes**, set **Frame generation** to **2x**, then select **XeSS** as the **Frame generator** on NVIDIA or AMD. Restart the game. You can keep DLSS as your upscaler. This selects Intel’s swap chain and skips MFG Unlocker. It does not load a separate XeSS engine from an external SM86 pack.

FSR is also available for both upscaler and frame generator (`frame_generator = fsr`, `frame_generation = 2x`). The benchmark figures below count native rendered frames with frame generation disabled.

### PC Setup

The launcher's **PC Setup** page (opened once on first start) checks the usual causes of crashes and low frame rates: pagefile, NVIDIA shader cache profile, which GPU runs `vodka.exe` on PCs with two GPUs, hardware-accelerated GPU scheduling, driver version, game files, controller remappers, overlays, RAM and disk space, plus settings for your card's VRAM. **Apply all recommended** fixes them in one go (pagefile and GPU scheduling ask for administrator approval and a restart). Coming from LarpCity? The same page finds your LarpCity saves and imports them, backing up VODKA's own saves first.

### Mods

`.dll` and `.asi` mods in a `mods` folder beside `vodka.exe` load before the game starts (ported from LarpCity). `.asi` files beside ViceHook (`vicehook.dll`) are left to it. `LARP_MODS_DIR` adds another folder, `LARP_NO_MODS=1` turns loading off. Mods run with full access to your PC: only use ones you trust.

### Ultrawide (built-in VI-Ultrawide)

Turn on **Ultrawide** in the launcher's Graphics page (or set `LARP_ULTRAWIDE=1`) to play at your monitor's own resolution: 21:9, 32:9 or any other shape, with the HUD and menus laid out for it and the loading art fitted. It is [VI-Ultrawide](https://github.com/outcome/VI-Ultrawide) by **outcome**, built into `vodka.exe` (no `dxgi.dll` needed). Its options (a fixed `res_x`/`res_y` instead of the monitor's, `fov_scale`, `hud_scale`, `disable_upscaling`, ...) are in `ultrawide\uw-options.ini` beside `vodka.exe`, created on the first start with it on. Off by default; 16:9 players need nothing.

**16:10 monitors:** pick a 16:10 size in the launcher's Resolution list (3840x2400, 2560x1600, 1920x1200, 1680x1050 or 1280x800), or set `LARP_RESOLUTION` to one. The title's own mode list is 16:9 only, so these sizes start VI-Ultrawide's resolution, aspect and UI patches at the size you picked, with or without the Ultrawide toggle. `uw-options.ini` is not used with a 16:10 Resolution; VODKA sizes the back buffers and memory pools for the 16:10 output itself. Going back to a 16:9 size or Auto later is fine: a 16:10 size the game saved is put back to the 16:9 size inside it when the patches are not on.

### Native PC Keyboard & Mouse Controls

VODKA ships with native 1:1 raw mouse aiming, context-aware per-seat driving/boat/aircraft controls, surgical native RAGE actions (`H` headlights, `G` quick throw/detonate, `X` swap camera shoulder, `Ctrl` underwater dive, `RMB` drive-by aim without braking, scroll-wheel weapon switching, 0 ms minigame right-stick detection), PC keyboard key-cap / PlayStation button prompts, and a live in-game **`F10 → Controls`** editor (ported from `CNF-Mouse-Keyboard`, `Night6767/NativeKeyboardandMouse`, `Darner`, and `larpcity/larp`, GPL-3.0-or-later).

> **In-game preset:** Set the title's in-game controller scheme (**Pause → Settings → Controls**) to **`Classic`** (the game's stock default on fresh saves) so `Shift` = Sprint, `Ctrl` = Crouch, `Space` = Jump/Handbrake, `R` = Reload, `Q` = Cover, and PC key-cap prompts match out of the box.

- **Live hotkeys:** `F5` Force On-Foot toggle · `F6` cursor lock/unlock · `F7` First-Person View · `F8` cycle vehicle camera auto-center (`auto` 1.5 s / `off` / `on`) · `[` / `]` live AimSensitivity · `F9` performance HUD · `F10` settings & live Controls · `Alt+Enter` borderless fullscreen toggle.

### Post-Processing & Screen Effects

In **Settings → Graphics → Post-Processing & Screen Effects** (also in `settings.ini` and the in-game `F10` menu), you can toggle:

- **Motion Blur** (`motion_blur`) — camera and object motion blur.
- **Depth of Field** (`depth_of_field` / `LARP_DEPTH_OF_FIELD=0`) — *experimental*; disables depth-of-field blur so everything stays in focus.
- **Vignette** (`vignette` / `LARP_VIGNETTE=0`) — *experimental*; disables final-pass corner darkening (re-translates only the ~13 composite shaders on next launch).
- **Aim & Speed Vignette** (`aim_vignette` / `LARP_AIM_VIGNETTE=0`) — *experimental, build 1.0.2.1*; disables the extra dark vignette and exposure shift while aiming or driving fast.
- **Dark Screen Edges** (`dark_edges` / `LARP_DARK_EDGES=0`) — *experimental, partial*; disables the dark top/bottom/side screen gradients in both the composite and local-exposure grid.
- **Heat Haze** (`heat_haze` / `LARP_HEAT_HAZE=0`) — *experimental*; takes the built-in zero-heat-haze skip path in `PS_EarlyComposite_HeatHaze_*` and `CS_*ApplyDiffusionInScattering_HeatHaze`, removing heat shimmer distortion while keeping sky and atmospheric scattering intact.

All five shader/hook toggles default to **On** (leaving the title's look and full shader cache untouched until toggled off).

## Performance

The figures in this section are upstream **VODKA's** benchmarks on an **RTX 3070**, kept for reference. The GTX 1080 Ti numbers are in [Measured on a GTX 1080 Ti](#measured-on-a-gtx-1080-ti).

Measured on an **RTX 3070 8 GB** + **Ryzen 5 7600 (6C/12T)**, Xbox Series S preset, **1920×1080**, **DLSS Quality (Preset K)**, **Hardware Ray Tracing ON**, **Native / Frame Generation OFF**, 8 subrender workers, warm caches:

### VODKA v0.4.0 vs LarpCity `v1.2.6-rc.2` (Back-to-Back Warm Runs, `-NoCardTimes`)

| Benchmark | **VODKA v0.4.0** | LarpCity `v1.2.6-rc.2` (`06c7b857`) | Gain |
| --- | ---: | ---: | ---: |
| **City — Median (120 s open world)** | **`30.4 fps`** (`33.0 ms`) | `25.4 fps` (`39.4 ms`) | **+19.7%** (`+5.0 fps` / `-6.4 ms`) |
| **City — Matched Draws (`8.4k–9.1k`)** | **`29.8 fps`** | `26.0 fps` | **+14.6%** (`+3.8 fps`) |
| **City — 1% Low (p99 frametime)** | **`23.4 fps`** (`42.8 ms`) | `20.4 fps` (`49.1 ms`) | **+14.7%** (`+3.0 fps`) |
| **City — CPU Frame Prep** | **`3.9 ms`** | `6.3 ms` | **-38.1%** (`-2.4 ms`) |
| **Prologue — Median (best of 2 `rc.2`)** | **`47.0 fps`** | `43.2 fps` | **+8.8%** (`+3.8 fps`) |
| **Prologue — 1% Low (p99 frametime)** | **`36.2 fps`** | `33.0 fps` | **+9.7%** (`+3.2 fps`) |
| **Prologue — Peak VRAM** | **`6,122 MB`** | `6,414 MB` | **-292 MB** |

### Deterministic Prologue Cutscene (Historical Progression, `-NoCardTimes`)

| Metric / Draw Band | Original `cnf` v2 (`ce75e9b`) | **VODKA v0.2.2** | **VODKA v0.3.0 (Fat LTO + PGO)** | Gain vs `cnf` v2 |
| --- | --- | --- | --- | --- |
| **Overall Median FPS** | `40.20 fps` (`25.60 ms`) | `49.70 fps` (`20.10 ms`) | **`49.70 fps`** (`20.10 ms`) | **+23.6%** (`-5.50 ms`) |
| **Overall Mean FPS** | `36.34 fps` | `45.59 fps` | **`47.11 fps`** | **+29.6%** |
| **500–2000 draws** (interior / close-ups) | `43.80 fps` (`23.90 ms`) | `52.50 fps` (`19.10 ms`) | **`55.20 fps`** (`18.10 ms`) | **+26.0%** (`-5.80 ms`) |
| **3000–4500 draws** (heavy outdoor / water) | `27.60 fps` (`36.20 ms`) | `35.90 fps` (`27.80 ms`) | **`38.60 fps`** | **+39.9%** |
| **4500–7000 draws** (peak complexity) | `31.50 fps` (`31.70 ms`) | `35.90 fps` (`27.80 ms`) | **`36.90 fps`** | **+17.1%** |
| **Time to World Entry** | `60.5 s` | `52.4 s` | **`42.4 s`** | **-29.9%** (`-18.1 s`) |
| **Peak VRAM** | `7511 MB` | `7428 MB` | **`6415 MB`** | **-1096 MB** |

### Apples-to-Apples Same-Path `v0.2.2` → `v0.3.0` Progression (`LARP_CARD_TIMES=1`, `-Fast`)

| Build (same binary path & warm cache) | Overall Median | Mean | 1% Low | CPU Prep Median | `500–2000` draws | `3000–4500` draws |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **VODKA v0.2.2** baseline | `38.70 fps` (`26.00 ms`) | `39.67 fps` | `25.40 fps` | `6.20 ms` | `49.50 fps` (`22.00 ms`) | `30.20 fps` |
| **VODKA v0.3.0 (Fat LTO + PGO)** | **`50.00 fps`** (`20.00 ms`) | **`47.14 fps`** | **`33.40 fps`** | **`3.00 ms`** | **`55.70 fps`** (`18.40 ms`) | **`37.60 fps`** |
| **Net `v0.3.0` Gain vs `v0.2.2`** | **+11.30 FPS (+29.2%)** | **+7.47 FPS** | **+8.00 FPS (+31.5%)** | **-3.20 ms (>2×)** | **+6.20 FPS (-3.60 ms)** | **+7.40 FPS (+24.5%)** |

### Open-World City Stress Test (`v0.3.0`, 15 s warmup + 120 s measurement, `-NoCardTimes`, 7000+ draws)

- **Overall:** **`33.00 fps` median** (`30.30 ms`), **`32.96 fps` mean**, **`48.4 s` world entry**, **`5867 MB` peak VRAM** (with NVIDIA DXCache trimmer reclaiming up to **~3.0 GB** of system RAM working set and `sendprep` gaining up to **1.29 ms/frame** of CPU/GPU overlap).
- **By draw band:** `3000–4500`: **`37.70 fps`** · `4500–7000`: **`33.10 fps`** · `7000+`: **`32.00 fps`** (`31.30 ms`).

In addition to Sprints 1–8 (which cut D3D12 command-list submissions from **152.5 to 78 lists/frame** and stripped >28,000 static DXIL instructions while keeping bit-exact unfused `SV_Position` invariance), `v0.3.0` adds Fat LTO + Prologue/City PGO (`x86-64-v3`), `RaytraceVBuffer` release-counter removal & `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES` across 81 compute RT shaders, VRAM `LiveSlab` + `PREFER_FAST_TRACE` DXR acceleration, lock-free descriptor & region hot paths, 8 GB VRAM size-segregated heaps + `ownedslab` + `placeline`, split `sendprep` submissions, the complete **Gimzzy v3.0.0** audio-crackling and RAM/VRAM leak fix pack, and `larp-shader` exact mesh output counts & native f16/interp fixes. See the [changelog](CHANGELOG.md) for full details.

### Offline shader prewarming

To pre-translate shaders into the active `LARP_CACHE_DIR\shaders` cache before launching (also integrated into the GUI launcher):

```powershell
.\vodka.exe prepare-shaders 'F:\Games\Xbox Series Title' --pipelines
```

## Diagnosing long frames

Keep the shader cache when updating. The first launch can take longer while VODKA refreshes the pipeline manifest. It loads previously used pipelines and shadow casters while there is enough free RAM and Windows commit space.

The log reports frame intervals of 65 ms or more after startup. Search for `hitch: frame interval` and `DLSS frame generation: paused`. Times are in milliseconds. The preparation, wait and presentation counters can overlap, so adding them can overstate the delay.

Optional environment variables for troubleshooting are listed below. Restart the game after changing one.

| Variable | Effect |
| --- | --- |
| `LARP_HITCH_MS=100` | Log frames of 100 ms or longer. Set to `0` to disable these reports. |
| `LARP_THIN_PRIORITY=normal` | Restore the previous translator thread priority and Windows power policy. |
| `LARP_THIN_PRIORITY=normal-unthrottled` | Keep translator threads at normal priority while requesting the same Windows power policy as the default demand mode. Use this to test priority inheritance separately from power throttling. |
| `LARP_BG_ECORES=0` | Disable background efficiency-core placement on hybrid CPUs. |
| `LARP_ADAPTIVE_MIP_LIMITS=1` | Experimental. Allow up to four times as many texture requests per frame after two slow frames. Keeps the game's page budget and returns to normal under RAM or VRAM pressure. Off by default. |
| `LARP_IN_WORLD_PIPELINE_WORKERS=2` | Limit pipeline workers after startup to two, capped by the startup worker count. |
| `LARP_LAZY_PIPELINES=1` | Skip replay of the full pipeline list. Compute, bake, cull and previously used graphics pipelines still load at startup. Leave Lazy Pipeline Compilation off for the smoothest first visit to a scene. |
| `LARP_PIPELINE_BANNER=startup` | Show compilation progress only during startup. The launcher's hide option still takes precedence. |
| `LARP_KEEP_GRAPHICS_PIPELINES=base` | Keep extra base pipelines in RAM. `all` adds quad variants. Both can increase startup time and memory use. Extra retention stops below 4 GiB of physical or commit headroom. Leave unset for selective preloading. |
| `LARP_RR_PREWARM_SR=0` | Skip early creation of the fallback upscaler on high-memory GPUs. |
| `LARP_DLSS_KEEP_SR=1` | Keep Super Resolution resident alongside Ray Reconstruction on all GPUs. By default, GPUs under 10 GiB DXGI budget (or with under 1 GiB headroom) release idle Super Resolution after 3 s of clean Ray Reconstruction to avoid duplicate VRAM use, with a 15 s backoff if the game alternates rapidly. Set `=0` to always release on any GPU. |

Scheduling, pipeline retention and long-frame diagnostics incorporate work from [recompdev/Tequila v0.1.0](https://github.com/recompdev/tequila/tree/b1bafc74a939a183e36f98b175cb277c15a50b1f) under the GNU GPL.

## Compatibility and contributions

The GTX 10 path is verified on one card here. Other hardware — older CPUs, AMD Polaris, Intel Arc, mechanical
drives — needs reports from people who own it. Two files say how:

- **[AGENTS.md](AGENTS.md)** — what a report or a port needs: build hash, CPU and AVX2, GPU and driver,
  storage, cache state, steps, redacted logs, and which validation stage the change is at.
- **[ISSUES.md](ISSUES.md)** — the compatibility tracks, the ports in the current batch, and what each one is
  waiting for.

Open a **Hardware compatibility report** to say a configuration works or does not; open a **Port candidate**
to propose a fix taken from another fork. Both accept AI-assisted work — say which tool and model in the
optional field, without account names or keys. Logs and patches are reviewed as text: never attach a game
file or a binary, and never run a command that a report supplies.

A change reaches a release in four stages: **candidate → hardware tested → cross-checked → ready for final
validation**. Only the last one ships, and anything that cannot be tested here stays marked experimental and
attributed to the hardware it was tested on.

## Build from source

Install Rust via rustup, Visual Studio Build Tools with the C++ x64 workload and Windows SDK, and an x64 DirectX Shader Compiler. This checkout specifies its Rust toolchain in `rust-toolchain.toml`. Set `DXC` to select a specific compiler. The launcher also needs Node.js 24, pnpm 11 and WebView2. Install NSIS for the Windows installer.

Run checks from the repository root in PowerShell. The launcher check installs the locked dependencies and builds the web UI before compiling the Tauri tests. These checks do not require game files.

```powershell
.\scripts\check.ps1                   # Runtime and launcher
.\scripts\check.ps1 -Scope Runtime    # Runtime only
.\scripts\check.ps1 -Scope Launcher   # Launcher only
.\scripts\tests\build-release.ps1     # Temporary packaging fixtures
```

Keep Cargo build outputs separate for each checkout. Sharing a target directory between checkouts can reuse stale binaries. Cargo's registry cache can still be shared. Replacement shaders compile with up to four DXC workers. Use `cargo build -j 1` to compile them serially.

To package a clean checkout, run the release script. For a local test build with uncommitted changes, pass `-AllowDirty`.

```powershell
.\scripts\build-release.ps1
```

The script builds `vodka.exe` with `-C target-cpu=x86-64-v3` and bundles it with `vodka-launcher.exe` and the replacement shaders. It writes the portable folder, ZIP, installer and checksums under `dist\`. Use `-SkipInstaller` for a portable build. This also removes any previous installer from `dist\`. Use `-TargetDir` for a dedicated Cargo output directory or `-SkipBuild` to repackage an existing compatible release build. Extract the resulting ZIP outside the checkout and follow the quick start.

## License and credits

VODKA is licensed under **GPL-3.0-or-later**. Third-party source retains its upstream notices. Publish each binary release alongside equivalent access to the complete corresponding source for that exact build at no additional charge, including its build scripts, shader sources, and launcher sources when applicable. See [LICENSE](LICENSE) and [GPLv3 section 6](https://www.gnu.org/licenses/gpl-3.0.html#section6). The full credit chain is also in [CREDITS.md](CREDITS.md).

**PascalVODKA** is an unofficial fork of VODKA maintained by CheatoOfficial and contributors: [CheatoOfficial/pascalvodka](https://github.com/CheatoOfficial/pascalvodka).

- **pascal-gtx10**, by cicicitroen and contributors (GPL-3.0), is the source of this fork's GTX 10 support: the mesh-shader emulation integration, the indirect-light stand-in, clean ray misses, Pascal barycentric/16-bit lowering, the phone-screen fix, the far-cascade shadow option, and the pack launcher. [cicicitroen/pascal-gtx10](https://github.com/cicicitroen/pascal-gtx10).
- **pascal-gtx10's sources**, credited as their licenses require: **meshemu** (the FF7:Rebirth Mesh-Shaderless patch, first written by JamieTheAnything, GPL-3.0) for the mesh-shader emulation; **AMRIATO** (3amriiato) for corner draws, adapter choice, the NaN scrub and the left-out program list; **VIctory-Hydra** (ToLIMan), **beloooo** (VIctory-Belobug-AMD) and **avatarmanz** (VIctory-7900XTX) for the indirect-light stand-in; **darner-nomesh-patch** (cgz12345) for the far-shadows option. Links and commits are in [CREDITS.md](CREDITS.md#where-the-gtx-10-code-comes-from).
- **MVFG**, by Omnicrash ([larpcity/larp#98](https://github.com/larpcity/larp/pull/98)), ported from Swordpdf's [ps5-mvfg](https://github.com/Swordpdf/ps5-mvfg) (GPL-3.0). The camera-turn reset was first written for pascal-gtx10 ([#27](https://github.com/cicicitroen/pascal-gtx10/pull/27)).

- **VIctory**, by Marvisak and contributors, provides the original Xbox Series compatibility layer. [VIctory](https://github.com/Marvisak/VIctory).
- **XCL**, by ivall and contributors, served as a reference for title behavior. The resulting fixes were written in VIctory's code. [XCL](https://github.com/ivall/xcl).
- **[@frizzynero](https://github.com/nerofrizzy)** (GitHub nerofrizzy) contributed the ideas and implementation behind the shader cache write fallback and opt-in sun-shadow tile packing adapted from [Whiskey v0.1.1](https://github.com/nerofrizzy/Whiskey/releases/tag/v0.1.1).
- **[oVolkra](https://github.com/skuza-oss/vodka/pull/991)** corrected the layout of 3D texture mip levels across depth blocks in VODKA and [LarpCity](https://github.com/larpcity/larp/pull/4123).
- **[wh0am-i](https://github.com/skuza-oss/vodka/pull/1314)** contributed the design for retaining warm pipeline lists across configurations.
- **[borxR](https://github.com/skuza-oss/vodka/pull/1324)** contributed save read size checks.
- **[YCX81](https://github.com/skuza-oss/vodka/pull/1327)** contributed launcher diagnostics for fatal missing imports.
- **[CreativeNa](https://github.com/skuza-oss/vodka/issues/1323)** reported a compiler compatibility problem in two replacement shaders.
- **[VGLALALA](https://github.com/VGLALALA/vodka-rdna/pull/63)** identified five pixel shaders for the optional Radeon discard workaround.
- **[geektechniquestudios](https://github.com/larpcity/larp/pull/2998)** developed the fog tile bounds fix, ported to VODKA by **[rinsrevenge](https://github.com/skuza-oss/vodka/pull/404)**.
- **Darner**, by TrustNo1 and contributors, provided mouse and keyboard bindings, 1:1 mouse look, map and menu hooks, and post-processing shader/hook strips (`depth_of_field`, `vignette`, `aim_vignette`, `dark_edges`, originally by way of VIda and ZiZc3's VI-Patch) ported from `v2026.12.04.01`. Darner also provided the benchmark baseline. [Darner](https://git.gtahub.st/TrustNo1/Darner).
- **larp (CNF build)** and its contributors provided the direct source base for this fork. [CNF-larp-GTA-6](https://github.com/roystonfernz21/CNF-larp-GTA-6).
- **Community Enhanced larp** (`gamingwithhomie/larp`) and its contributors provided several ported correctness, stability, performance, and screen-effect toggles (save recovery, indirect-record validation, BC7 dictionary decoding, GPU buffer sync/readback, `Wait32BitValueX` mask, Chapter 1 hang fix, upload deduplication, VRAM/RT/query optimizations, and PR #591 screen-effect wiring). [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp).
- **VI-Ultrawide**, by outcome, provides ultrawide and any-resolution support with a scaled HUD (v0.1.9, built in as `crates/larp-ultrawide`). [outcome/VI-Ultrawide](https://github.com/outcome/VI-Ultrawide).
- **Universal MFG-Unlocker** (`dashdogy/MFG-Unlocker`), downloaded on demand with pinned SHA-256 verification by the launcher and `scripts/get-runtimes.ps1`, unlocks native Streamline DLSS Frame Generation on RTX 20/30/40 GPUs. [dashdogy/MFG-Unlocker](https://github.com/dashdogy/MFG-Unlocker).
- **OceanDrive**, by SpaYco and contributors (GPL-3.0), provided async depth-tested geometry / depth-only / shadow / quad-mask PSO compilation, slow PSO stall diagnostics, Series S native TAAU upscaler fallback, and automatic NVIDIA shader-heap profile setup. [OceanDrive](https://oceanport.site/SpaYco/OceanDrive).
- **Upstream `larpcity/larp`** contributors (GPL-3.0-or-later) provided dozens of ported CPU/GPU/DXR/shader/correctness improvements integrated across `v0.3.0`–`v0.4.0` (including `#930`, `#1017`, `#1092`, `#1127`, `#1140`, `#1400`, `#1403`, `#1418`, `#1432`, `#1436`, `#1437`, `#1444`, `#1447`, `#1459`, `#1465`, `#1477`, `#1526`, `#1549`, `#1585`, `#1640`, `#1679`, `#1684`, `#1700`, `#1712`, `#1713`, `#1716`, `#1717`, `#1719`, `#1735`, `#1755`, `#1769`, `#1774`, `#1818`, `#1820`, `#1837`, `#1860`, `#1864`, `#1874`, `#1965`, `#2458`, `#3096`, `#3121`, `#3145`, `#3251`, `#3531`). [larpcity/larp](https://github.com/larpcity/larp).
- **GIMZZY** (`GimzzyLarpSrcV3.0.0`, GPL-3.0-or-later) provided the audio crackling fix suite (MMCSS `"Pro Audio"` + `THREAD_PRIORITY_TIME_CRITICAL`, x86_64 MXCSR FTZ+DAZ denormal flushing, 60 ms XMA decoded-ahead lead buffer, pooled XMA/Opus buffers, non-blocking refill, 50 ms dry-hold), RAM/VRAM leak & settle-hitch cures (`drivercache` NVIDIA DXCache working-set trimmer, `sweepfree`, `cardwait`, placed-view shape ring & descriptor normalization), GPU overlap/RT improvements (`sendprep`, `placeline`, `cullfirst`, `LARP_RT_FAST_TRACE`), and `larp-shader` passes (`meshexact`, `interphigh`, `f16native`).
- **DropItLikeItsHot** (`RicerBoy/DropItLikeItsHot`, GPL-3.0-or-later), **MiniXS** (`Androtim/MiniXS`, GPL-3.0-or-later), and **Boxon** (`CaullenOmdahl/Boxon`, GPL-3.0-or-later) provided `LARP_FILLED_LEVELS` (`#764`), the `descriptor::remake` / `with_host_or_pending` fixes (`#469`/`#471`), 64-way address-striped `watch.rs` + 4 KiB dirty tracking + 2 MiB `cold_skip` + hybrid `frame.rs` spin-sleep + dynamic MMCSS `"Games"` worker boost (`MiniXS #482`).
