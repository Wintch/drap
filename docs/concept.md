# drap: project guide

| | |
|---|---|
| **Purpose** | Define what drap is, record what has been researched and tested, and list what is still open. |
| **Audience** | Contributors, testers and anyone evaluating the project. |
| **Status** | Research and prototyping. The engine base is not decided. |
| **Data freshness** | Hardware tests: September 2026. Upstream activity: 2026-09-17. Browser evaluation: 2026-11-26. |

## Contents

1. [Vision](#1-vision)
2. [Current status](#2-current-status)
3. [Project history](#3-project-history)
4. [Engines and licenses](#4-engines-and-licenses)
5. [Choosing the engine base](#5-choosing-the-engine-base)
6. [VR](#6-vr)
7. [Rendering](#7-rendering)
8. [Assets and licensing](#8-assets-and-licensing)
9. [Build and test notes](#9-build-and-test-notes)
10. [Tooling and community](#10-tooling-and-community)
11. [Browser-first option](#11-browser-first-option)
12. [Later phases](#12-later-phases)

[Upstream watch](#upstream-watch-2026-09-17)

---

## 1. Vision

drap is an agile VR shooter built around **minimal latency**, following John Carmack's priority: less latency and better performance per pixel before visual effects. It reopens a project from 2012-2016 and is meant to be opened to outside testers and contributors.

### Principles

| Principle | Rule |
|---|---|
| Frame rate | **90 Hz minimum.** An engine or feature that cannot hold it is not suitable for VR. |
| Priority | Latency over visual fidelity. |
| Openness | Open-source engine, no proprietary dependencies. The best of any released engine can be used if its license allows it. |
| Loyalty | To the free, low-latency spirit of the original project, not to a particular engine's code. |
| Content | Graphics assets are AI-generated, so asset production is not considered the bottleneck. |

### Game modes

| Mode | Description |
|---|---|
| Co-op VR | 2-4 players, wave defense against AI. |
| Deathmatch VR | PvP on small arena maps. |

Both are small-scale, so the netcode requirements are far smaller than those of a large combined-arms game.

### References

| Reference | What it sets the bar for |
|---|---|
| [Propagation VR](https://www.propagation-vr.com/) (Unreal Engine) | Gameplay feel: horror wave shooter, 2-player co-op, realistic ammo and reload handling, subway station setting. It has no PvP mode. |
| *Bodycam* (2024, Unreal Engine 5) | Look only: realistic light response and exposure, filmic post-processing, handheld-camera feel. Its technology (Lumen, Nanite) conflicts with the 90 Hz rule and is not a target. |
| BioShock, the *Half-Life: Alyx* combat mod, an unreleased game in the style of *ILL* | Tone. |

---

## 2. Current status

### What runs today

All results were measured on the test rig: HP Reverb G2, Linux, Monado, NVIDIA RTX 3060 Ti.

| Engine | Runs with real content | VR layer | Tested in headset |
|---|---|---|---|
| Quake3VR / Trinity VR | Yes (Quake III demo) | Native OpenXR, working | **Yes.** Playable at a confirmed 90 Hz |
| RBDOOM-3-BFG | Yes (owned BFG Edition) | On the unmerged `openvr5` branch | Attempted. No image reaches the headset |
| The Dark Mod | Yes (its own free assets) | Stale fork only (`thedarkmodvr`, 2022) | No |
| Prey2006 | Yes (official demo) | None on desktop | No |
| OpenJK | Yes (official demo) | None | No |

### Open issues

| # | Issue | Where the fix belongs |
|---|---|---|
| 1 | RBDOOM-3-BFG VR: the headset shows only backlight while the desktop mirror renders correctly ([details](#63-rbdoom-3-bfg-vr-openvr5)) | xrizer or Monado |
| 2 | Floor calibration reports the headset about 10 m above the floor | `reverb-g2` (Monado/WMR driver) |
| 3 | Trinity VR multiplayer connection fails; not investigated | Trinity VR |
| 4 | Part of the original asset base is derived from retail Doom 3 ([details](#8-assets-and-licensing)) | drap |

### Next steps

1. Update and rebuild Monado, which includes an upstream fix in the projection-layer path (see [Upstream watch](#upstream-watch-2026-09-17)), then retest RBDOOM-3-BFG VR.
2. If the panel is still black, run with `RUST_LOG=xrizer=trace` to see whether each frame submits a non-empty projection layer.
3. Fix the floor calibration in `reverb-g2`.
4. Investigate the Trinity VR multiplayer failure.

The related project `reverb-g2` brings the HP Reverb G2 to Linux and provides the Monado and xrizer stack used in these tests.

---

## 3. Project history

The original drap (2012-2016) was a Doom 3 based project with VR as its intent. No VR work was done at the time.

| Repository | Content |
|---|---|
| `Wintch/dhewm3` | Fork of `dhewm/dhewm3`: 11 commits of its own (resolution, autorun and cvar fixes), 709 behind upstream. |
| `Wintch/d3-base-assets` | Fork of `DanielGibson/d3-base-assets`, extended into a playable multiplayer base. |
| `Wintch/drap` | SDK and compiled builds. |

---

## 4. Engines and licenses

### 4.1 License map

**Usable as code (GPL)**

| Source | Releases |
|---|---|
| id Software ([official GitHub organization](https://github.com/id-Software)) | Wolfenstein 3D, DOOM, Quake, Quake II, Quake III Arena, RTCW (SP and MP), Wolfenstein: Enemy Territory, DOOM 3, DOOM 3 BFG Edition, plus Quake tools and GtkRadiant |
| Raven Software (GPLv2, released 2013) | Jedi Outcast and Jedi Academy, maintained as `JACoders/OpenJK` |

The newest engine id has released is **idTech4** (DOOM 3 and BFG Edition, GPLv3). idTech5 and later were never released.

**Restricted or unavailable**

| Game or engine | Status |
|---|---|
| Quake 4, Prey (2006) | The engine code underneath is GPLv3, but the game-logic SDK is under a restrictive EULA ([see below](#42-quake-4-and-prey-sdk-license)). |
| Heavy Metal: F.A.K.K.², American McGee's Alice | Restrictive EULA. Ritual licensed a February 1999 snapshot of the Quake III code, which was never released under GPL. Design reference only. |
| Enemy Territory: Quake Wars | Never released. Only unofficial reverse engineering exists (`jmarshall23/ETQW`), legally unclear. Not to be confused with *Wolfenstein: Enemy Territory*, which is GPL. |
| Soldier of Fortune, Soldier of Fortune II | Never released. `ensiform/SOF2MPSDK` is an unofficial reconstruction. |
| Kingpin | Source reported lost. Only a restricted SDK mirror exists. |
| GoldSrc (Half-Life) | Never released. |
| IW engine (Call of Duty) | Never released. "OpenIW" is an unofficial re-implementation. |

### 4.2 Quake 4 and Prey SDK license

Read from the license text shipped with the SDK (`EULA.Development Kit.rtf`, found in `themuffinator/openQ4-GameLibs` and `themuffinator/OpenPrey-GameLibs`):

- Mods "shall operate only with [QUAKE 4/PREY] (but not any demo, test, or other version)", so the full retail game is required.
- Non-commercial only: "shall not rent, sell, lease, lend, offer on a pay-per-play basis, or otherwise commercially exploit or commercially distribute".
- No standalone redistribution, no reverse engineering of the SDK, automatic termination on breach.

**Consequence:** anything built on the SDK-derived game layer (openQ4, Prey2006, PreyVR) cannot become a standalone or commercial product.

### 4.3 idTech4 forks

| | RBDOOM-3-BFG | The Dark Mod (2.14, March 2026) | DIII4A / idTech4A++ |
|---|---|---|---|
| Maintainer | RobertBeckebans | TDM team (also behind DarkRadiant) | glKarin (`com.n0n3m4.diii4a`) |
| Renderer | Vulkan and DX12 through NVRHI | OpenGL | OpenGL ES 2.0/3.0, mobile first |
| PBR (roughness and metalness) | Yes, verified in source | No, verified in source | Offered as a mode (not verified in source) |
| Ambient occlusion | SSAO | SSAO, including subviews and mirrors | No dedicated pass found |
| Parallax occlusion mapping | **No** | **Yes** (added in 2.14) | Not confirmed |
| Mapping tools | TrenchBroom support and standalone BSP compiler | DarkRadiant | None |
| VR | Unmerged branches (OpenVR) | Stale fork | None |
| Years of development | About 13 | About 22 | About 10, focused on ports |

**Reading of the table**

- **Most modern renderer:** RBDOOM-3-BFG. It is the only one with Vulkan.
- **Most features accumulated:** The Dark Mod. It is the best source to port from, especially its parallax occlusion mapping. `fholger/thedarkmod` already ports RBDOOM-3-BFG rendering work into TDM and can serve as a translation guide in the opposite direction.
- **Broadest game compatibility:** DIII4A, which runs many idTech3 and idTech4 games from one codebase, but has no Vulkan and no VR.

**Other forks of interest**

| Fork | Why it matters |
|---|---|
| `dhewm/dhewm3` | Reference desktop port of the original DOOM 3 (OpenGL). |
| `Stradex/librecoop` | Adds co-op multiplayer to dhewm3, directly relevant to the co-op mode. |
| `themuffinator/OpenQ4` | Active Quake 4 port on GPL idTech4 code, experimental Vulkan. |
| `FriskTheFallenHuman/Prey2006` | Active desktop Prey port with real MegaTexture source. |
| `MadDeCoDeR/Classic-RBDOOM-3-BFG` | Runs classic DOOM inside the BFG engine, with extra shadow, HDR and anti-aliasing work. |
| `klaussilveira/chocolate-doom3-bfg` | Preservation-focused BFG port. |

Not worth pursuing: vkDOOM3 (archived 2023), fhDOOM, TEKUUM-D3, burektech2.

### 4.4 idTech3 family and what each game contributed

| Game | License | Contribution |
|---|---|---|
| Quake III Arena (1999) | GPL | Client prediction and snapshot interpolation, the model the genre still uses. |
| Return to Castle Wolfenstein (2001) | GPL | Objective-based squad multiplayer; stealth and alertness AI. |
| Wolfenstein: Enemy Territory (2003) | GPL | Class-based objective multiplayer. Its community fork ETLegacy and its mod and anti-cheat tools are a working example of keeping an old game alive. |
| Jedi Outcast and Jedi Academy (2002-2003) | GPL | Ghoul2 skeletal models with dismemberment and attachments; physics-driven melee. |
| Soldier of Fortune I and II | Not released | Origin of the GHOUL system. Ghoul2 is available legally through the Jedi games. |
| F.A.K.K.² (2000) | Restricted | Third-person melee on an arena-shooter engine. |
| American McGee's Alice (2000) | Restricted | Art direction and atmosphere. |

**The Quake III lineage in VR:** `ioquake3` (base community port), `RippeR37/q3vr` (PCVR over OpenXR), `ernie/trinity-vr` (same lineage, very active) and `Team-Beef-Studios/ioq3quest` (Quest).

### 4.5 Engines outside the id family

**Godot** (MIT license)

- For: native OpenXR 1.1, XR work funded by Meta, close collaboration with Valve including Steam Frame support, Vulkan renderer, built-in multiplayer (ENet).
- Against: XR focus is mobile and standalone; sustained 90 Hz in a fast PC shooter is unmeasured; ray tracing is only starting; no comparable competitive netcode history.
- Open question: whether its "frame synthesis" is true asynchronous reprojection.

Godot is kept as a source to port from when needed, not as the core.

**LithTech (Monolith)**

- LithTech 1.0 (Shogo, Blood 2): only the game code was released, never the engine.
- LithTech Jupiter EX (F.E.A.R.): source circulates since about 2009, described by community mirrors as a GPL release. The license text has not been verified, no assets are included, some games in the tree do not compile, and there is no modern renderer. Not pursued.

---

## 5. Choosing the engine base

### 5.1 The 60 Hz problem in idTech4

idTech4 ties game logic (input, physics, script timers) to a fixed 60 Hz tic (`USERCMD_MSEC`). In dhewm3, raising it has remained unsolved for years:

| Pull request | Approach and state |
|---|---|
| #297 (2020) | Draft; its author says it is far from mergeable. |
| #584 (2024) | Closed: black screens and broken network protocol. |
| #585 (2024-2026) | Draft: unstable physics above about 85 fps, breaks saves and multiplayer. |
| [#771](https://github.com/dhewm/dhewm3/pull/771) | Open: keeps the 60 Hz simulation and interpolates rendering up to the display rate. The right design, but a crash is still being investigated (2026-09-17). |

### 5.2 Why Quake III reaches 90 Hz without changes

The Quake III client renders on its own free-running clock (`cg.frametime = cg.time - cg.oldTime`), independent of the server tick (`sv_fps`, historically 20-40 Hz). Prediction and interpolation were designed in 1999 for competitive play, and VR camera updates benefit from the same design.

### 5.3 Two ways to get modern rendering at 90 Hz

| Option | Cost |
|---|---|
| Bring modern rendering to Quake III | High. Trinity VR's Vulkan renderer still uses 1999 lighting (baked light grid), with no normal mapping, parallax or SSAO. It needs a complete per-pixel pipeline, including tangent data the models never had. |
| Raise the simulation rate in RBDOOM-3-BFG | Lower. The modern renderer exists, and `com_engineHz` drives a fixed-timestep loop that id built for the 2012 BFG Edition. Multiplayer selects 120 Hz when `com_engineHz` is 90 or higher. |

### 5.4 Verified: RBDOOM-3-BFG runs at 120 Hz

With `com_engineHz 120` and vsync off (`r_swapInterval 0`), a real level ran at a measured 120 fps. With vsync on, it is capped by the display (60 Hz on the test monitor).

This was a flat-screen test. Whether a VR camera on this loop behaves as cleanly as Trinity VR is still to be proven.

### 5.5 Candidates

| Candidate | Strengths | Weaknesses |
|---|---|---|
| **RBDOOM-3-BFG** (leading) | Vulkan and DX12, PBR, verified 120 Hz, active mainline, possible path to ray tracing | VR is unmerged, OpenVR based and not yet working on the test rig |
| dhewm3 / Doom3Quest | VR proven on Quest | OpenGL only, tic rate unsolved |
| openQ4 | Active, experimental Vulkan | Less mature renderer, restricted SDK layer |
| Quake3VR / Trinity VR | Works today at 90 Hz | 1999 rendering |

The two modes do not require the same engine. A reasonable split is idTech4 for co-op (AI, level scripting, atmosphere) and the Quake III lineage for deathmatch (netcode, working PvP VR).

---

## 6. VR

### 6.1 Community references

| Project | Base | State |
|---|---|---|
| Doom3Quest (Team-Beef-Studios) | dhewm3 lineage through `d3wasm-multithread`; original DOOM 3 data only, **not** BFG Edition | Active. OpenXR build for Quest and Pico. Android only. Frame drops at 90 Hz on Quest 2 according to its own documentation. |
| PreyVR (Team-Beef-Studios) | Prey 2006 | Android only. |
| RTCWQuest (Team-Beef-Studios) | RTCW | Android only. |
| Fully Possessed (`KozGit/DOOM-3-BFG-VR`) | DOOM 3 BFG | OpenVR and Oculus, Windows first, last activity 2023. Source of the VR layer reused by the Quest ports. |
| RBDOOM-3-BFG `openvr*` branches | BFG Edition | OpenVR; newest branch `openvr5` untouched since 2025-09-13. |
| `DR-89/fear-vr` | F.E.A.R. 1.08 mod | Native OpenXR, real per-eye stereo, MIT. Requires the retail game. Windows only; last release 2026-08-04. |

Doom3Quest and RBDOOM-3-BFG share no code: they come from two separate GPL releases. The Quest ports are useful as design references (inverse kinematics, locomotion, comfort options) more than as reusable code.

**Background:** John Carmack demonstrated a head-tracked DOOM 3 BFG build in 2012. That code was not part of the GPL release, and official VR support was later cancelled.

### 6.2 Trinity VR on Linux with Monado

**Result:** playable in the headset at 90 Hz (2026-09-15).

**Fix required.** `VR_Vulkan_CreateInstance` (`code/vrvk/vr_vk.c`) added a Vulkan surface extension only on Windows, so the desktop mirror window crashed on Linux. A `__linux__` branch that requests `VK_KHR_xlib_surface` or `VK_KHR_wayland_surface` solves it. An engine-only build is enough (`-DBUILD_GAME_LIBRARIES=OFF`).

**Frame timing** from the game's own log (`vr_frameTimingLog 1`), stable after level load:

```
VR timing: 91 frames, period 11.11ms, avg 11.11ms, max 11.15ms, long(>1.5x) 0
```

Monado logged repeated `Fake pacer fell behind` warnings during the first run.

**Height calibration.** The runtime reports the headset at about 10.35 m above the floor. The game code is correct; the input is wrong. Temporary workaround: `vr_heightAdjust -8.65`.

**Pending:** multiplayer connection failed. Possible causes, not verified: the locally modified build version (`v1.1.2-dirty`) or the missing `trinity-tracker` setup.

**Upstream `q3vr` 1.0** does not work on this setup: it defaults to OpenGL and Monado rejects the GLX binding. Both releases bundle the free Quake III demo data.

### 6.3 RBDOOM-3-BFG VR (`openvr5`)

No SteamVR is needed: xrizer, an OpenVR-to-OpenXR layer, connects the game to Monado. The headset is detected, the OpenXR session reaches `FOCUSED` and the VR shaders load.

**Build fixes**

- The `neo/extern/openvr` submodule is referenced but missing: clone `ValveSoftware/openvr` into that path.
- Shaders are written to `mod_vr/renderprogs2` in the source tree: symlink it next to the binary.

**Launch**

Start Monado first with the `reverb-g2` script (`jack-in-wayland.sh up 1 3dof`, or `6dof`), then:

```bash
DISPLAY=:0 XAUTHORITY=<session Xauthority> \
LD_LIBRARY_PATH=<OpenXR-SDK-Source>/build/src/loader \
XR_RUNTIME_JSON=<monado>/build/openxr_monado-dev.json \
IPC_IGNORE_VERSION=1 ./RBDoomVR +set vr_enable 1 +set com_showFPS 1
```

**Solved: crash on the first frame.** xrizer panicked with `wait_image must be called before release_image`. `FrameController::new()` (`src/compositor.rs`) built the swapchain without acquiring an image, unlike `recreate_swapchain()`. Calling `acquire_swapchain_image()` in `new()` fixes it. Upstream xrizer has since fixed the same crash ([PR 431](https://github.com/Supreeeme/xrizer/pull/431), merged 2026-10-11): update xrizer instead of patching it (build with `cargo xbuild --release`). The upstream fix has not been tested with this setup.

**Open: black panel.** The desktop mirror shows correct head-tracked gameplay, but the headset shows only backlight.

| Checked | Finding |
|---|---|
| Desktop mirror working | Proves only the game side: it is a presentation path independent of the headset submission. |
| Windowed fallback in Monado | Ruled out: direct mode and a 4320x2160 at 90 Hz surface are confirmed in the log. |
| Rendering suspended or Vulkan errors | None found. |
| Stale compositor state | Ruled out: same result after a full Monado restart. |

**Leads:** Monado reports `Fake pacer fell behind` on essentially every frame, which suggests presents never complete. Alternatively, xrizer's `end_frame()` may submit no layers, depending on the OpenXR `shouldRender` flag.

---

## 7. Rendering

### 7.1 Feature goals

| Feature | State in the candidates |
|---|---|
| Normal mapping | Present in every idTech4 candidate (introduced by DOOM 3). Absent in idTech3. |
| Ambient occlusion | RBDOOM-3-BFG and The Dark Mod. |
| PBR | RBDOOM-3-BFG: GGX Cook-Torrance, image-based lighting, deferred G-buffer (`BRDF.inc.hlsl`, `gbuffer.ps.hlsl`). |
| Parallax occlusion mapping | The Dark Mod. To be ported to RBDOOM-3-BFG. |
| Global illumination | RBDOOM-3-BFG: baked at build time. |

**Realistic lighting target:** baked global illumination, PBR materials, SSAO and parallax occlusion mapping. Fully dynamic global illumination in the style of Lumen is out of scope for the first version. Low-frequency light probes or screen-space GI are possible additions.

### 7.2 Ray tracing

No idTech4 fork implements real-time ray tracing. RBDOOM-3-BFG's move to NVRHI is the only prepared path. NVIDIA's Q2RTX is a hardware ray tracing reference, but it is based on Quake II and has its own license. The Quake 4 ray tracing material published at `q4rt.de` appears to be offline baked lighting.

### 7.3 MegaTexture

| Source | What it offers |
|---|---|
| Prey2006 | Working implementation (`neo/renderer/MegaTexture.cpp` and `.h`), used for planet surfaces and portal worlds. The best starting point. |
| RBDOOM-3-BFG | Only early groundwork (`BinaryImage.h`). |
| `wzhijiang/libvt` | Independent virtual texturing implementation. |

The full streaming system of idTech5 was never released.

---

## 8. Assets and licensing

### 8.1 The original asset base

`Wintch/d3-base-assets` holds 864 files: 13 meshes and 200 animations, 149 sounds and 11 sound shaders, 359 textures, 8 particle files, deathmatch maps (`dm1`, `dm4`, `dm5`, `dm6`), fonts and an intro video. The upstream repository it forked is a skeleton of 98 files (about 1.74 MB) under WTFPLv2, with some public domain textures.

### 8.2 What must be replaced before release

| Path | Problem |
|---|---|
| `base/script/*` | 3599 lines of game logic derived from retail DOOM 3; none exist in the free upstream base. `COPYING.txt` does not mention it. |
| `base/def/weapon_*.def` | Stock retail definitions. |
| `base/glprogs/*`, `base/fonts/*`, `base/models/md5/*` | Flagged in `COPYING.txt` as possibly covered by the DOOM 3 EULA. |

Maps, textures, sounds and particles are treated as drap's own work. Weapon models are credited to the "Weapon Ops for Doom 3" addon by bladeghost, stated to be public domain (not verified).

The weapon logic has to be rewritten anyway for motion-controller aiming, reloading and throwing.

### 8.3 Demo content for local testing

| Demo | Works with | Redistribution |
|---|---|---|
| Quake III Arena | Trinity VR, q3vr | Allowed by its own `DEMO_LICENSE.txt`. |
| Prey | Prey2006 | **Not allowed.** Local testing only. |
| Jedi Academy | OpenJK | License not reviewed. Local testing only. |
| DOOM 3 (2004) | dhewm3 (not RBDOOM-3-BFG, which needs BFG Edition data) | License not reviewed. Local testing only. |

Retail data such as DOOM 3: BFG Edition (Steam app 208200, listed under "DOOM 3") is for local testing by its owner and never enters the repository.

---

## 9. Build and test notes

### 9.1 Per engine

**RBDOOM-3-BFG**

- Packages: `ispc libncurses-dev libopenal-dev libsdl2-dev libavcodec-dev libavformat-dev libavutil-dev libswscale-dev zlib1g-dev`.
- DXC is not packaged in Debian: download Microsoft's Linux release and put `dxc` on `PATH` (`-DDXC_CUSTOM_PATH` alone is not enough).
- Build shaders separately: `cmake --build . --target Shaders`.
- Shaders are written to `<source>/base/renderprogs2`: make `base/` a real folder with links to the game data plus a link to `renderprogs2`.

**The Dark Mod**

- Dependencies come from Conan in a virtual environment. Packages: `subversion mesa-common-dev xorg-dev libglu1-mesa-dev`.
- Create the sibling `../darkmod` directory before building, or CMake creates it as a file and the build deletes the binary.
- Assets (about 5 GB) come from `tdm_installer --unattended`, which still needs a display.

**Prey2006**

- `./cmake_linux.sh gcc release` then `ninja`; builds client and dedicated server.
- Demo data: copy `demo00.pk4` to `output/linux/base/`.

**OpenJK**

- `cmake -DCMAKE_BUILD_TYPE=Release ..` and `make`.
- Copy the built `.so` files from `code/` and `codemp/` to the build root.
- For the demo: `+set ui_menuFiles ui/demo_menus.txt`, and place `ui/demo_ingame.txt` from the pk3 as `Demo/ui/ingame.txt`. Start with `+devmap t3_rift`.

### 9.2 Extracting old demo installers

| Installer | Steps |
|---|---|
| Prey (InstallShield inside the executable) | `iss_extract x Prey.exe data1.cab data1.hdr data2.cab`, then `unshield x data1.hdr`. |
| Jedi Academy | `cabextract`, then `unshield`. |

### 9.3 Remote testing on Wayland

- Over SSH, set `DISPLAY` and `XAUTHORITY` to the running desktop session, or SDL falls back to an offscreen driver.
- `xdotool` input is silently discarded by the compositor. Use a virtual `uinput` device (for example Python `evdev`) with access to `/dev/uinput`.
- A log is not proof of what the headset shows: every VR result is confirmed by a person wearing it.

---

## 10. Tooling and community

| Tool | Role |
|---|---|
| [DarkRadiant](https://github.com/codereader/DarkRadiant) | Maintained idTech4 map editor. |
| [modwiki.dhewm3.org](https://modwiki.dhewm3.org) | Living mirror of the original id developer documentation. |
| `dmap`, `aas` | BSP and AI navigation compilers, part of the released engine source. |

Building and documenting mapping tools is part of the project's goal, not only a means to it.

---

## 11. Browser-first option

**Proposal:** clients run entirely in the browser; the cloud hosts master servers (server lists) and, if needed, dedicated servers. The trigger was [*Saltline*](https://huggingface.co/blog/aiddroid/how-saltline-ai-game-was-built-with-claude-fable), a browser FPS built by an AI model.

**What Saltline shows:** a playable single-player browser shooter (Three.js, WebGL2, one file of about 1.4 MB, procedural content) can be generated quickly. It has no VR and no networking, and its public mirror has no license, so it is not a code base.

**For**

- Precedent in the id lineage: QuakeJS and Q3JS run ioquake3 in the browser with dedicated servers.
- Dedicated servers avoid the NAT traversal that peer-to-peer requires.
- Easy access ("click and play") and a good fit for AI-assisted iteration.

**Against**

- **No WebXR on Linux.** Chromium supports OpenXR only on Windows and Android, and Firefox never shipped WebXR. The only route is the `mrxz/webxr-linux` patch.
- The browser controls frame pacing and adds compositor and garbage-collection pauses.
- Procedural content trades download size for GPU load, the scarce resource in stereo at 90 Hz.
- WebSocket runs over TCP, so one lost packet stalls the rest. Game traffic needs WebTransport datagrams or an unreliable WebRTC data channel.

**Assessment:** risky as the main platform while the target is Linux PC VR; useful as a small experiment and as an accessibility layer.

**Proposed experiment:** a minimal Three.js WebXR room (one weapon, a few props), measured on Quest Browser (does it hold 90 Hz?) and on Linux with the patched Chromium (does it start?). If Linux fails, whether to move the test target is a project decision.

---

## 12. Later phases

These do not block the engine decision.

- An **MCP server** on top of the engine (console and asset pipeline) to iterate on maps and assets with AI tools.
- **AI-generated** textures, models and maps.
- A **combined-arms mode** in the style of Battlefield Vietnam, after the core VR game works. The netcode would be built on the chosen engine, using Splash Damage's public talks as design reference.

---

## Upstream watch (2026-09-17)

| Project | Activity |
|---|---|
| Monado | Very active. MR !2993 (merged 2026-09-16) fixes out-of-bounds sampling of projection layers in the compute compositor. It may be related to the black panel; not confirmed. |
| Trinity VR | Active, commits on 2026-09-16. |
| xrizer (`Supreeeme/xrizer`, checked 2026-12-14) | Active. [PR 431](https://github.com/Supreeeme/xrizer/pull/431), merged 2026-10-11, fixes the first-frame swapchain crash. `The-personified-devil/xrizer` is an inactive fork. |
| RBDOOM-3-BFG | Active mainline, no VR work merged. |
| dhewm3 PR #771 | Open, under review. |
| `fear-vr` | Quiet since 2026-08-04. |
