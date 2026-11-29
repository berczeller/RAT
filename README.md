<div align="center">

<img src="assets/rat.svg" alt="RAT" width="128" />

# RAT (Radical Advanced Tools)

![Decky Loader](https://img.shields.io/badge/Decky%20Loader-plugin-ff8fa3?style=flat-square)
![SteamOS](https://img.shields.io/badge/SteamOS-Game%20Mode-1a9fff?style=flat-square)
![GPUs](https://img.shields.io/badge/GPU-AMD%20%7C%20NVIDIA%20%7C%20Intel-86dc8f?style=flat-square)
![Version](https://img.shields.io/github/v/release/berczeller/RAT?style=flat-square&label=version&color=ffc36b)
![License](https://img.shields.io/badge/license-BSD--3--Clause-6fd6a0?style=flat-square)

</div>

---

SteamOS can run DLSS on AMD, frame generation and real HDR in most games, but getting there meant Desktop Mode, DLLs dropped into game folders by hand and launch options I had to remember to undo. RAT does it from Game Mode with the controller, one game at a time, and records every file it touches so removing something puts the game back as it was. It never modifies SteamOS and needs no root.

> [!WARNING]
> Don't use injectors, ReShade's add-on build or RenoDX in online games with anti-cheat. RAT warns you when it spots anti-cheat, but it won't stop you.

## Features

### Injectors

| Injector | What it does | GPUs | Proton |
|---|---|---|---|
| [d4r](https://github.com/countervolts/d4r) | Runs NVIDIA's DLSS 3 / 4 / 4.5 networks on AMD. Frame generation goes through RAT's FG fallback. | AMD RDNA3, RDNA4 | GE-Proton11-3 |
| [HelixSR](https://github.com/lonewolf0622/HelixSR) | Runs the DLSS Model E network as D3D12 compute shaders (FSR 3.1 drop-in or HelixSR Scaler). RAT sticks to the 1.x releases. | AMD RDNA1+, Steam Deck included; NVIDIA / Intel experimental | any current Proton |
| [OptiScaler](https://github.com/optiscaler/OptiScaler) | Swaps DLSS / FSR / XeSS inputs for DLSS, FSR 4, FSR 3.1, FSR 2 or XeSS, and adds frame generation. | any | GE-Proton 11, Proton-CachyOS, Proton Experimental |

GPU and Proton columns follow each author's own notes.

- Installs, updates and removes injectors from their official GitHub releases, plus forks from a link or a `.zip` / `.7z` with **+ ADD FORK**.
- Native DLSS where the GPU runs it, or spoofed DLSS answered with FSR or XeSS.
- Upscalers include DLSS 4 / 4.5, DLSS 3 CNN, FSR 4, FSR 3.1, FSR 2.2, XeSS and HelixSR Model E, or *None* to pause injection without uninstalling.
- Launch options are merged with yours (`gamemoderun`, `mangohud` and your own stay), and the recommended Proton is one button away.
- Injectors copied by hand are detected and can be wiped with **Remove & wipe**.
- Per-game profiles you can copy, export, import or apply to another game.

### Tuning

- The TUNE tab edits `OptiScaler.ini`, `d4r.ini`, `helixsr.ini` and `fakenvapi.ini` with controls built from the authors' own comments.
- Edits are written line by line, so comments, order and line endings stay as the authors wrote them.

### Frame generation

| Method | Use it when | In the game |
|---|---|---|
| OptiFG → FSR FG | The game has no FG of its own. Start here. | Pick DLSS / FSR / XeSS as the upscaler, leave game FG off. |
| Game FSR 3.1 FG → FSR FG | The game ships FSR 3.1 frame generation. | Turn on the game's FSR FG. |
| Game DLSS FG → FSR FG | The game ships DLSS Frame Generation. | Reflex on, then DLSS FG on. |
| Game DLSS FG → FSR FG (Nvngx) | Same, but the previous one stutters. | Reflex on, then DLSS FG on. |
| Game DLSS FG → Nukem's dlssg-to-fsr3 | You prefer Nukem's pacing (you supply its DLL). | Reflex on, then DLSS FG on. |
| OptiFG → XeFG | Intel Arc, or you want to compare pacing. | Pick an upscaler, leave game FG off. |
| Game XeFG → FSR FG | The game ships XeSS frame generation. | Turn on the game's XeSS FG. |

- The *Game DLSS FG* methods on AMD and Intel need DXGI and Streamline spoofing and fakenvapi. NVIDIA needs nothing extra.
- A base framerate cap before FG for flatter frame times (half your refresh rate with 2× FG).
- **Latency & Anti-Lag** shows only the reducer that runs on your setup (Reflex, Vulkan Anti-Lag, LatencyFlex or XeLL) and applies the recommended settings.
- On d4r, the **FG fallback** card adds the OptiScaler FG libraries d4r leaves out, without replacing anything d4r ships.

### HDR and ReShade

- RenoDX mods matched to the game, community forks, auto profiles by engine or a custom mod, installed with ReShade's add-on build next to the game's real executable.
- Auto-configuration reads the mod's notes, the engine, the graphics API and the game's own settings to avoid black screens, and sets the HDR launch variables while the mod is installed.
- Every numeric RenoDX setting as a slider or toggle, saved to and loaded from `.ini`.
- Official ReShade builds, shaders from ReShade's official list, presets and per-effect parameters that apply live in the running game.
- **Compositor mode** runs one effect through gamescope without injection, for Vulkan games.

### Files and downloads

- Everything added to a game folder is recorded in a `.rat` folder next to the `.exe`, with backups of replaced files, and Uninstall restores the game.
- Outside game folders, RAT writes to Decky's `settings/RAT` and `data/RAT`, `~/RAT` and `~/.local/share/gamescope/reshade`.
- Downloads happen only when you use a feature: injector and fork GitHub releases, reshade.me, ReShade's shader list, renodx.com and RenoDX's GitHub, and Mozilla's Firefox 62.0.3 installer for a pinned `d3dcompiler_47.dll`.
- Launch options and Proton versions go through the running Steam client, never by editing Steam's files.

## Requirements

- SteamOS in Game Mode, or any Linux distro running Steam with [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader).
- A GPU your injector supports. RAT reads it and tells you before installing anything.
- The Proton build the injector's author recommends. Get GE-Proton or Proton-CachyOS with ProtonUp-Qt or Wine Cellar in Desktop Mode.
- Internet access for downloads.
- For HDR, an HDR display with HDR turned on in SteamOS (Settings → Display).

Developed on an AMD Radeon RX 9070 XT (MINISFORUM BD775i SE, Ryzen 7 7745HX) driving an LG C2 at 4K 120 Hz on stable SteamOS.

## Install

1. Install [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader).
2. Download `RAT-1.1.0.zip` from [Releases](https://github.com/berczeller/RAT/releases/latest) and copy it to the device. `SHA256SUMS.txt` next to it has its checksum.
3. In Game Mode, open **Decky → Settings → General**, enable **Developer mode**, then pick the zip in **Developer → Install plugin from ZIP file**.
4. Open the Quick Access menu (**···**) and pick **RAT (Radical Advanced Tools)**.

> [!NOTE]
> Decky needs the built zip (it contains `RAT/dist/index.js`). GitHub's "Source code" archives won't load.

## Usage

1. Pick the game (the running one is preselected).
2. On **UPSCALE**, pick an add-on, a mode and an upscaler, press **Inject**, and apply the launch options if RAT asks.
3. On **FG**, pick a method and a base framerate cap, press **Use recommended latency settings**, then **Save .ini**.
4. Start the game and select the upscaler (and FG, if the method needs it) in its own menu. The tips under each setting say what to pick.

## Troubleshooting

| Problem | Try this |
|---|---|
| OptiScaler's menu (Insert) never shows. | Set **Injection DLL name** to `winmm.dll` or `version.dll`, then Reinstall. |
| DLSS doesn't show up in the game on AMD / Intel. | Use a spoofed mode or turn on **Force NVAPI**. With d4r, use GE-Proton11-3. |
| The first d4r start freezes for a minute. | Normal: DLSS kernels compile once and are cached in `~/.cache/d4r`. |
| HelixSR's network build fails at the Compile step. | It downloads NVIDIA's DLSS files once, so check the network and free space and press Inject again. An older working build keeps being used. |
| Status says "files missing". | A game update or file verification replaced the injector. Press **Repair**. |
| An FG method says FILES MISSING with d4r. | Add that group in the **FG fallback** card. |
| FG fallback can't find the files. | Get online once, download OptiScaler on the Upscale tab, or import an OptiScaler 0.9.x archive with **+ Add fork**. |
| The DLSS FG toggle stays greyed out on AMD / Intel. | Install fakenvapi, keep DXGI and Streamline spoofing on, and enable Reflex in the game. |
| FG feels laggy or paces badly. | Press **Use recommended latency settings**, cap at half your refresh rate, and try **Preserve Swapchain Image Count**. |
| HDR settings show "paused". | ReShade is off on the ReShade fold, and RenoDX runs inside ReShade. |
| Native HDR is gone after removing ReShade or RenoDX. | Add `PROTON_ENABLE_HDR=1` (and `DXVK_HDR=1` on DX11 / DXVK) back once; RAT keeps them from then on. |
| Black screen with RenoDX. | Press **Re-detect & apply** (or **Reset to detected configuration**), switch the game to Windowed Fullscreen, and check the warnings. |
| RenoDX or ReShade loads but not the other. | Press **Reinstall HDR** to re-link both next to the real executable. |
| ReShade doesn't load. | Pick ReShade 6.7.3 and reinstall. Vulkan games need Compositor mode. |
| ReShade's overlay key does nothing (d4r, OptiScaler). | Check **Running now**. If ReShade isn't loaded, close the game and press **Reinstall ReShade**. |
| A ReShade change doesn't show in game. | If the toast says "next start", another preset was loaded at launch or the virtual keyboard isn't available. |
| OptiScaler says XeFG requires disabling motion vectors. | On Unreal, save the method again and restart the game. Elsewhere, use FSR or XeSS as the in-game upscaler. |
| HDR looks washed out or dark. | Turn HDR on in SteamOS, set peak brightness to your display's, and check the mod's notes. |
| Saved settings were reset. | OptiScaler's own overlay rewrote `OptiScaler.ini`. Use TUNE, or Reinstall. |

Logs go to Decky's plugin log, and **View .ini files & logs** on the Upscale tab shows the injector's and ReShade's files.

## Known limits

- d4r runs native DLSS only, with no spoofed modes.
- RAT doesn't download Nukem's dlssg-to-fsr3; drop its DLL next to the game's `.exe` yourself.
- RenoDX and ReShade's DLL proxy can't load in Vulkan games under Proton. Compositor mode works there, with one effect and no depth buffer.
- Shader parameters come from the shader's annotations, so uniforms ReShade drives itself (timers, keys, depth) and hidden ones aren't listed.
- Launch detection, the banner and the boot HUD rely on Steam client events in Game Mode. Non-Steam games are matched by folder and get no boot HUD.
- HelixSR 2.x isn't used: its setup pulls NVIDIA's whole driver package and stalls without a game folder, so RAT stays on 1.x and clears any stored 2.x copy.
- The base framerate cap needs an OptiScaler build with `[Framerate] FramerateLimit` (0.9 and newer).

## Credits

**Author:** Tom Berczeller

**Downloaded at runtime from their official sources, under their own licenses:**

- [d4r](https://github.com/countervolts/d4r) by countervolts.
- [HelixSR](https://github.com/lonewolf0622/HelixSR) by lonewolf0622 (Lone Wolf).
- [OptiScaler](https://github.com/optiscaler/OptiScaler) by cdozdil and the OptiScaler contributors (also the source of d4r's FG fallback libraries).
- [ReShade](https://reshade.me) by crosire, and the shader packages on ReShade's official list by their authors.
- [RenoDX](https://github.com/clshortfuse/renodx) by Carlos Lopez Jr. (clshortfuse) and the RenoDX mod authors.
- fakenvapi, Nukem's dlssg-to-fsr3 and DLSS Enabler are recognised so they can be configured or removed; credit to their authors.

**Bundled or built with:**

- Icon: [Rat Vector SVG Icon (30)](https://www.svgrepo.com/svg/417294/rat) by [Thiago](https://www.svgrepo.com/author/Thiago/), from [SVG Repo](https://www.svgrepo.com/), under the [CC Attribution License](https://www.svgrepo.com/page/licensing/#CC%20Attribution). `assets/rat.svg` is the unmodified file; the sidebar icon (`src/icon.tsx`) recolours it to the theme and crops it to the rat.
- [7-Zip](https://www.7-zip.org/) by Igor Pavlov (`bin/7zz`).
- [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader) and its plugin template by Steam Deck Homebrew.
- [react-icons](https://github.com/react-icons/react-icons) (Feather icons).

## License

RAT is released under the [BSD 3-Clause License](LICENSE), © 2026 Tom Berczeller, based on the Decky plugin template (BSD 3-Clause, © Steam Deck Homebrew).

The icon (CC Attribution) and `bin/7zz` (GNU LGPL with the unRAR restriction, see `bin/7zz-License.txt`) keep their own licenses; see [Credits](#credits).

Nothing RAT downloads is part of this repository, and each keeps its own license: d4r is GPL-3.0 and bundles NVIDIA files under NVIDIA's terms; OptiScaler is GPL-3.0 and bundles AMD FidelityFX and Intel XeSS under their licenses; HelixSR uses the HelixSR Freeware License; ReShade is BSD-3-Clause and is downloaded from reshade.me as its author asks; RenoDX is MIT.

## Disclaimer

RAT (Radical Advanced Tools) is an independent, unofficial project, not affiliated with, endorsed by or sponsored by AMD, Valve, NVIDIA or Intel, nor by the authors of d4r, HelixSR, OptiScaler, ReShade or RenoDX.

- AMD, Radeon, FSR and FidelityFX are trademarks of Advanced Micro Devices, Inc. NVIDIA, DLSS and Reflex are trademarks of NVIDIA Corporation. Intel, XeSS and XeLL are trademarks of Intel Corporation. Steam and SteamOS are trademarks of Valve Corporation. They're used here only to describe compatibility.
- Injecting DLLs, ReShade's add-on build and RenoDX can break games and get accounts banned (see the warning at the top).
- Remove & wipe deletes files in game folders. It only deletes what it can identify as injector files, but keep "Verify game files in Steam" in mind.
- Use at your own risk. The software is provided "as is", without warranty of any kind.
