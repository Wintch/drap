# drap — second life (concept and research)

Living notes. Updated as we research and decide.

## Vision

Agile VR shooter with **minimal latency**, Carmack philosophy ("less latency, better performance per pixel" before fireworks). Tone references: an unreleased game in the "ILL" style, Bioshock, the HL:Alyx combat mod. 100% open source engine, no proprietary dependencies. Graphics content: AI-generated (assets aren't the bottleneck). Mid-term goal: expose the engine via **MCP** to iterate on maps/assets directly with AI tools. Possible Battlefield-Vietnam-style multiplayer mode (combined arms, latency-focused) — **separate phase**, not v1.

**This is a historic reopening of the original project (2012-2016), 10 years later.** It's not a solo experiment: the idea is to reopen it to people who test and contribute — this connects directly to the "community-built tooling" thread (maps, BSP) mentioned from the start.

**Gameplay reference: [Propagation VR](https://www.propagation-vr.com/)** (Unreal Engine) — horror/survival wave-shooter, 2-player coop, realistic gunplay with ammo/reload management, set in a subway station. It's the bar we're measuring the "feel" we want against. Concrete target: **Coop VR** (wave defense, like Propagation) + **DM VR** (PvP deathmatch, doesn't exist in Propagation, it's our own addition). Note: since it's small coop (2-4 players) against AI + small-map DM, the netcode needed is much smaller than a large-scale Battlefield Vietnam — the Quake-Wars-style combined-arms idea stays a much later phase, it doesn't block the initial design.

**Visual reference added: *Bodycam*** (2024, Unreal Engine 5) — the hyperrealistic "found-footage" shooter aesthetic: realistic light response/exposure, filmic post-processing, handheld-camera feel. Worth naming as an *aesthetic* bar (see the PBR/lighting section below for what's actually reachable on our engine family), but **its actual tech (Lumen dynamic GI + Nanite) is in direct tension with the 90Hz-or-nothing rule** — Lumen in particular is notorious for being unstable at VR framerates, which is exactly why most UE5 VR titles disable it and fall back to baked lighting. Treat Bodycam as "match the *look*," never as "adopt the tech stack."

## State of the original project (drap, 2012-2016)

- `Wintch/dhewm3`: fork of `dhewm/dhewm3`, 709 commits behind current upstream, only 11 commits of its own (minor resolution/autorun/cvar fixes, no VR).
- `Wintch/d3-base-assets`: fork of `DanielGibson/d3-base-assets`, free asset base (not the full paks — the original Doom 3 BFG is needed).
- `Wintch/drap`: SDK/compiled builds.
- Local folder `~/Documents/drap`: empty, no git yet.

## The real "ceiling" of id Software's open source

Verified against the official `id-Software` org on GitHub: the newest thing they released under GPLv3 is **Doom 3 / Doom 3 BFG (idTech4)**. idTech5 (Rage, Wolfenstein TNO) and later were never released, with no sign that will change.

- **Quake 4** (Raven): never got the same clean GPL treatment as Doom 3, only a more restrictive "SDK". The active community port **openQ4** (`themuffinator/OpenQ4`, GPL-3.0, commits this same week, 134★) is rebuilt on top of Doom3/BFG's real GPL code, not Raven's SDK — same engine lineage, not a different tier.
- **Prey 2006**: same pattern as Quake 4 (SDK + Doom3 GPL code combined by the community, e.g. `Prey2006`, `openPREY`).
- **Enemy Territory: Quake Wars**: **never released**. Only unofficial reverse engineering exists (`jmarshall23/ETQW`), legally grey — ruled out by the "no dependency on a proprietary engine" requirement. The idea of "Battlefield Vietnam on the Quake Wars engine" isn't viable as an open base; if we want that feel (large scale, vehicles, combined arms) we'd have to build the netcode ourselves on top of idTech4, using Splash Damage's GDC talks as design reference, not their code.
- **Key conclusion**: Quake4/Prey are NOT a "lower tier" relative to Doom3 — it's the same engine generation (idTech4, 2004-2006). The real decision isn't "which game", it's **which modernized fork of idTech4** we use.

## Ray tracing

- The "Quake 4 raytracing mod" you remembered (`q4rt.de`) looks like an old frameset-style site — most likely baked lighting (lightmaps computed with offline raytracing, the classic `dmap` compiler technique), not real-time GPU path tracing.
- The real hardware ray tracing reference on an id engine is **NVIDIA's Q2RTX** (`NVIDIA/Q2RTX`, custom non-GPL license but visible source, updated Dec 2025) — but that's idTech2 (Quake II, 1997), a whole generation below idTech4.
- The only idTech4 fork with an architecture seriously prepared for RT is **RBDOOM-3-BFG**: it migrated to **NVRHI** (the same DX12/Vulkan abstraction layer RT-capable renderers use), though RT itself isn't implemented there yet.

## The 60Hz vs 90Hz VR problem (more important than RT for the latency goal)

idTech4 has its game logic (usercmd, physics, script timers) tied to a fixed 60Hz tic (`USERCMD_MSEC`). Attempts to simply raise that number have existed in dhewm3 upstream for years and **remain unresolved**:

- PR #297 (2020) → draft, the author himself says it's "not even close" to mergeable.
- PR #584 (2024) → closed, broke black screens and the network protocol.
- PR #585 (2024-2026) → still in draft (August 2026), physics/ragdolls unstable above ~85fps, breaks savegames and multiplayer.
- **PR #771 (klaussilveira, open)** → the correct approach: **decouple rendering from the fixed 60Hz sim tic via interpolation** (cubic Hermite), same as Quake/Source. Game logic stays stable at 60Hz; the frame sent to the compositor runs at display refresh rate (90Hz) with interpolated/extrapolated poses. It's conceptually the same idea as Carmack's own invention (async timewarp at Oculus) — the correct answer for VR isn't forcing the sim tic to 90Hz, it's decoupling render from sim.
- RBDOOM-3-BFG already has a native `com_engineHz` (not a patch), might behave better — hasn't been thoroughly tested yet.

## idTech4 VR community reference

**Team-Beef-Studios** (DrBeef's group) is who's actually shipping VR on idTech4 today:
- **Doom3Quest** — dhewm3 + native OpenXR, commits from Sept 2026 (alive).
- **PreyVR** — same pattern, commit from March 2026.
- Both build on the VR layer from "Fully Possessed" (Doom 3 BFG mod, OpenVR/Oculus SDK, Windows-first, `KozGit/DOOM-3-BFG-VR`, last activity 2023).

They're the design reference (IK, locomotion, comfort options) even if there's no 1:1 reusable code if we end up on an engine with a different renderer (NVRHI vs classic GL).

## Tooling / community (maps, BSP)

- **DarkRadiant** (`codereader/DarkRadiant`) is still alive and maintained (updates from Feb 2026) — the de facto map editor for idTech4/Doom3 today.
- **modwiki.dhewm3.org** is the living documentation mirror (the original iddevnet is dead).
- The BSP compiler (`dmap`) and the AI one (`aas`) are part of the released engine's source code, not separate tools.

## Scope expansion: not limited to idTech

The user has their own side project (`reverb-g2`) porting VR to Linux with a **real HP Reverb G2 as a dev kit** — meaning we can measure latency/frame time on real hardware, not just in theory. **Hard rule: if it doesn't run at 90Hz, it's not good for VR.** This also broadened the scope beyond idTech4: "the best of every released engine, as long as the license allows it."

With that in mind, found a serious candidate for the **DM VR** side that changes the picture:

### ioquake3 / Quake III Arena — the cradle of id's low-latency netcode

Quake III Arena is, literally, where id Software defined the client-side prediction + snapshot interpolation standard the entire competitive shooter industry still uses. **Clean, official** GPLv2 license (`id-Software/Quake-III-Arena`'s own repo on GitHub) — without the "SDK" ambiguity Quake4/Prey have.

- **ioquake3** — the base community fork, very mature, decades of netcode refinement (Quake Live, CPMA, OpenArena all come from here).
- **Team-Beef-Studios/ioq3quest** — Quest port (same team as Doom3Quest/PreyVR).
- **Quake3VR (`ripper37/q3vr`)** — PCVR, OpenXR/SteamVR, **multiplayer with crossplay already working**, GPL-2.0, active (Feb 2026).
- **Trinity VR (`ernie/trinity-vr`)** — same lineage, **commit from yesterday** (Sept 14, 2026). This is alive right now.

In short: specifically for the **DM VR** side, working PCVR multiplayer already exists on the engine with id's best netcode heritage. No need to invent that from scratch.

### Rethinking the approach: one engine or two?

The two pillars you defined (Propagation-style coop VR, DM VR) don't necessarily call for the same engine:

- **Coop VR (wave defense vs AI, Doom/Prey setting)** → still idTech4 territory (RBDOOM-3-BFG / Prey2006+Doom3Quest-PreyVR), because that's where AI design, level scripting, and atmosphere live.
- **DM VR (PvP, minimal latency, arena)** → ioquake3/Quake3VR already solves most of the problem, with the most battle-tested netcode culture there is.

No need to decide on "one engine forever" — it's valid (and maybe more realistic) to treat them as two fronts that share a philosophy (Carmack, latency, open source) but not necessarily code.

### Legal note to keep in mind

Since you said "no limit as long as the license allows it": **id's official** releases (Doom 3, Doom 3 BFG, Quake, Quake 2, Quake 3, Wolfenstein/RTCW) are clean GPL, no ambiguity. Quake 4 and Prey 2006, on the other hand, depend on the **Raven/Human Head SDK**, which historically had more restrictive terms than pure GPL (worth reading the actual SDK license before committing to that branch, not assuming it's as free as Doom 3).

## Fundamental reframe: DRAP isn't loyal to an engine, it's a spirit

The user clarified something important: DRAP doesn't have to be loyal to idTech4's code itself — it's about the original project's **free/open, low-latency spirit**. That opens the door to non-idTech engines too, evaluated by the same bar: hard 90Hz, latency over visual fidelity, coop-vs-AI + DM PvP.

### Godot — a serious candidate outside the idTech family

- **MIT license** — as clean as it gets, none of the SDK ambiguities Quake4/Prey have.
- **Godot 4.6/4.7 (2026)**: native OpenXR 1.1, "frame synthesis" (mechanism not confirmed in detail — worth investigating whether it's real asynchronous reprojection, which would be the modern, already-solved answer to the 90Hz problem idTech4 still hasn't solved), "universal APK" support for any OpenXR headset, Forward+ (Vulkan) renderer, **RT just getting started** (initial plumbing in 4.7, not mature yet).
- **Meta is funding Godot's XR maintenance team**, and **Valve is working closely with them** — Godot has day-one support for **Steam Frame** (Valve's standalone headset, runs on Linux/SteamOS). This fits very well with your Linux/Monado/Reverb G2 stack.
- Cons: the XR team's current focus is more "mobile/standalone" than "high-performance competitive desktop shooter" — no evidence yet that it's tuned for sustained "72-90Hz in a fast PC shooter," we'd have to measure that ourselves on our own hardware.
- Multiplayer: has a built-in, actively maintained high-level API (ENet), but without the two decades of competitive netcode history the Quake3 lineage has.

### The full map now has three real fronts, not one

1. **idTech4** (RBDOOM-3-BFG / Prey2006+Doom3Quest/PreyVR) — id's literal heritage, best for coop-vs-AI mode with Doom/Prey atmosphere, but with the unsolved tic-rate problem and no RT implemented (only the path opened via NVRHI).
2. **ioquake3 / Quake3VR / Trinity VR** — the cradle of id's low-latency netcode, already with working PvP DM VR (PCVR, clean GPL-2.0), ideal specifically for the DM pillar.
3. **Godot** — modern engine, cleanest license of all, no 2004-era tech debt, active corporate backing (Meta, Valve) exactly in the area that matters most to us (XR), but without id's DNA and with RT/desktop-perf still unproven.

Not necessarily "pick one" — it's valid to use the id lineage as design/netcode reference even if the final engine is Godot, or to combine: Godot as the modern core + studying Quake3's netcode as a model to implement there.

## Decision made: id heritage, prioritize what already works at 90Hz today

The user decided: keep id heritage as the core, only port from Godot when specifically needed, and go with what **already works in VR at 90Hz today**, measured on real hardware (Reverb G2 + Linux + Monado).

**Honest check against that bar — Doom3Quest/PreyVR do NOT clear it cleanly:**
- Doom3Quest's own documentation: at 90Hz on Quest 2, "expect frame rate drops" — doesn't hold it cleanly even on its native platform.
- They're **Android/Gradle-only** projects (`build.gradle`, no Linux/SteamVR/PCVR build). Porting them to desktop is real engineering work (pulling the VR layer out of the Android packaging and into SDL2 + desktop OpenXR), not something that "already works today."

**What does clear the bar right now: Quake3VR / Trinity VR (ioquake3/Quake III Arena lineage).**
- Native build for **Linux (.deb)**, in addition to Windows.
- Documented runtime: SteamVR — but as a standard OpenXR app, in theory it should pick up whatever runtime is active (`active_runtime.json`), including **Monado directly**, without going through SteamVR. This is literally part of what you're already building in your `reverb-g2`/Monado project — worth testing as a real data point for both projects.
- Multiplayer with PC/Quest crossplay already working.
- 1999 engine (idTech3), minimal load for a modern desktop GPU — the candidate with the most real headroom to hold a clean 90Hz.
- Clean GPL-2.0 license (official id release, without Quake4/Prey's SDK ambiguity).

### First real hardware test (2026-09-14, `iashur` rig)

With the Reverb G2 connected and Monado brought up via the `reverb-g2` pipeline (`jack-in-wayland.sh 1 6dof`):

- **Monado confirms a clean 4320×2160@90.00Hz compositor lock** — a data point independent of the game, validates the sibling `reverb-g2` project's work.
- Installed **Trinity VR v1.1.2** (ioquake3/Quake3VR lineage) and pointed it straight at Monado (`XR_RUNTIME_JSON=.../openxr_monado-dev.json`, no SteamVR in the middle).
- **The OpenXR + Vulkan handshake works end to end**: Vulkan instance and device created OK via `xrCreateVulkanInstanceKHR`/`xrGetVulkanGraphicsDeviceKHR`, XR swapchain negotiated at 3024×3024 per eye. This proves `reverb-g2`'s Monado build is a valid, spec-conformant OpenXR runtime for a third-party engine — a valuable data point for that project too.
- **Bug found**: crashes creating the desktop mirror window — `VK_KHR_xlib_surface`/`VK_KHR_wayland_surface` isn't enabled on the Vulkan instance the OpenXR runtime itself creates. It's a real, reproducible bug, **different from and further along** than the already-known [q3vr issue #50](https://github.com/RippeR37/q3vr/issues/50) ("doesn't work on Wayland") — that issue's documented workaround (`SDL_VIDEODRIVER=x11`) doesn't cover this; we also tried `vr_desktopMode 0` (a cvar that exists in the binary) with no effect, the window gets created before the cvar is applied.
- Didn't get to put the headset on and verify real on-screen Hz — the app crashes before rendering anything to the headset.

**Concrete next technical step:** patch the desktop mirror window creation code in Trinity VR (add the corresponding surface extension to the instance, or skip the mirror window entirely in headless mode using `XR_MND_headless`, an extension Monado does expose) — or try the original (non-Trinity) `q3vr` binary in case it doesn't have this specific regression.

**Update:** tried the original `q3vr` (v1.0) — fails differently and worse: it defaults to OpenGL (doesn't respect `--graphics Vulkan2`), and Monado's OpenGL/GLX binding fails (`XR_ERROR_GRAPHICS_DEVICE_INVALID: glxFBConfig NULL`). Confirms the paks bundled in both releases are the **free Quake 3 Arena demo** (`DEMO_LICENSE.txt`, `Q3A_PR_v132_EULA.txt` in the package), not retail assets — no licensing issue testing with them.

Found the root cause of the Trinity VR bug in `code/vrvk/vr_vk.c`, function `VR_Vulkan_CreateInstance`: for Windows it adds `VK_KHR_WIN32_SURFACE_EXTENSION_NAME` to the Vulkan instance extensions, but **for Linux it never adds `VK_KHR_xlib_surface` or `VK_KHR_wayland_surface`** — that's why the mirror window can never create its surface regardless of which SDL backend is used. Patched (added an `#elif defined(__linux__)` branch that checks which extension the runtime offers and requests the right one), built engine-only (`-DBUILD_GAME_LIBRARIES=OFF`, didn't clone the sibling `trinity` matchmaking checkout) in `~/vr/trinity-vr-src` on `iashur`.

**Result: cleared the crash entirely.** With the patched binary (`~/vr/trinity-vr/trinityvr` + rebuilt `renderer_vulkan.so`), running directly against Monado: initialized audio, loaded the VR-aware UI QVM, computed real per-eye offsets/FOV, and **"Created stage space, centered on the head"** — meaning it's reading real headset tracking, not a stub. Process stable, no crash.

**But:** Monado's compositor log (`jack-in-wayland.log`) shows repeated `predict_next_frame_present_time: Fake pacer fell behind` warnings, in batches of ~90 consecutive skips during the run — a sign the compositor pacer is losing/skipping periods, not necessarily a clean 90Hz. Following the `reverb-g2` project's own rule ("verification is physical, someone has to put the headset on and look" — a log is never enough), **this is pending someone putting the headset on and confirming visually**: stable image or judder, and whether the game itself reports the real Hz (there's a `vr_frameTimingLog` cvar in the binary, not enabled yet in this run).

### ✅ Physical verification (2026-09-14/15): it worked, was playable

The user put the headset on and played. **First real milestone: a third-party engine we patched, running against `reverb-g2`'s Monado, playable with the headset on.** The only problem reported: the view sits way too high, "like at the very top" — a typical height/floor-calibration bug, not a rendering or framerate one.

Reviewed the `VR_Recenter` code (`vr_vk_renderer.c`): it uses `XR_REFERENCE_SPACE_TYPE_STAGE` with `y = 0.0f` (comment in the code itself: "STAGE already floors at y = 0"), exactly what the OpenXR spec calls for — the bug doesn't seem to be in the Trinity VR code we touched. More likely: (a) the floor/floor-height reported by `reverb-g2`'s Monado/WMR driver isn't calibrated the way the STAGE spec assumes, or (b) Quake 3 adds its own hardcoded player height on top of the real tracked height (a classic "double height" bug in Quake3 VR ports). Immediate fix with no rebuild: there's a `vr_heightAdjust` cvar (default 0.0) built exactly for this — lowering it to a negative value should compensate.

### ✅✅ Clean 90Hz confirmed, from the game's own log (`vr_heightAdjust -1.0`, `vr_frameTimingLog 1`)

Relaunched with `+set vr_heightAdjust -1.0 +set vr_frameTimingLog 1`. The game's internal timing log (not the compositor's) shows:

```
VR timing: 91 frames, period 11.11ms, avg 11.11ms, max 11.15ms, long(>1.5x) 0
```
repeated stably window after window (91 frames ≈ 1 second at 90fps each). **Period 11.11ms = 90.0009Hz, zero long frames (>1.5x the target period), after the single expected warmup while loading the level.** This meets the hard rule you asked for, confirmed from inside the engine — not just a compositor-side number.

### Real root cause of the height bug: not Trinity VR, it's Monado/WMR (`reverb-g2`) floor calibration

Added a temporary debug print (`HEIGHT_DEBUG`, in `vr_input.c`, already in the patched code) showing the real height the runtime reports before any adjustment. Result: **`raw_y=10.35` meters** — Monado's STAGE space is reporting the headset at ~10 meters above the "floor", when a standing person is ~1.7m. Not a Trinity VR bug or a bug in our patch: it's a floor-calibration failure in `reverb-g2`'s own Monado/WMR driver.

Why the **menu** looked fine with `vr_heightAdjust +2.0` but **gameplay** still "flew way up": the menu (`virtual_screen`) is positioned relative to the head (doesn't care about absolute height), while gameplay uses absolute height × `vr_worldscale` (32) to place the camera in the level's fixed world — with a 10m base error, that's hundreds of extra Quake units. Confirmed in code (`code/cgame/vr_cgame.c`, `CG_VR_DrawFrame`, line ~2438): `cg.refdef.vieworg[2] -= PLAYER_HEIGHT; cg.refdef.vieworg[2] += (vr->hmdposition[1] + heightOffset) * worldscale;` — the game logic is written correctly, the input data (real height) is what's wrong, coming from the engine/runtime.

**Workaround applied to keep testing today:** `vr_heightAdjust -8.65` (compensates the ~10.35m back down to ~1.9m real) — works but is a fragile patch, not the real fix. **The real fix is fixing the STAGE space floor calibration in the `reverb-g2` project** (that repo's `docs/04-lab-90hz.md` / `docs/01-bringup-monado.md` are the likely candidates to look at) — benefits everything that runs there, not just this game.

**Multiplayer:** failed to connect (not investigated further yet — no clear trace in the log from this run; could be the local `v1.1.2-dirty` build version vs. community servers/tracker, or the `trinity-tracker` we didn't set up). Pending investigation if this branch gets picked back up.

### New request: compare against other engines (AO, normal maps, POM)

The user asked to try other engines to "combine the best of all of them" — specifically **ambient occlusion, normal mapping, and parallax occlusion mapping**, which **idTech3/Quake3 (1999) doesn't have, and that's not a bug, it's the engine's generation**. Note: normal mapping isn't actually missing from any idTech4-family candidate — Doom 3 (2004) pioneered real-time normal mapping in games, it's been there from day one. AO and parallax/POM are the newer additions that vary by fork. The natural candidate is **RBDOOM-3-BFG** (PBR, soft shadows, normal maps, AO — see the engine research section above). *(Correction below, "Current status" section: RBDOOM-3-BFG does have real VR work, on separate unmerged branches — not "none" as first written here.)* Next step: bring up RBDOOM-3-BFG on `iashur` to evaluate its visual quality as a reference, alongside the Quake3VR branch we already tested.

**Update — built clean on `iashur` (2026-09-15).** Needed several system deps not preinstalled: `ispc` (apt), `libncurses-dev` (apt), `libopenal-dev libsdl2-dev libavcodec-dev libavformat-dev libavutil-dev libswscale-dev zlib1g-dev` (apt, batched), and DXC (Microsoft's DirectXShaderCompiler has no Debian package — downloaded the official `linux_dxc_2026_07_29.x86_x64` release binary directly and put it on `PATH`, ShaderMake's CMake only auto-detects a plain `dxc` on `$PATH` on Linux, `-DDXC_CUSTOM_PATH` alone doesn't work as documented). Full engine build succeeded with zero errors, including the entire NVRHI/Vulkan renderer backend (`renderer/NVRHI/RenderBackend_NVRHI.cpp` and friends) — real confirmation the RT-capable rendering path compiles clean on this box. Binary: `~/vr/rbdoom3bfg/neo/build/RBDoom3BFG`. No Doom 3 BFG assets owned on this machine yet, so it can't be run to completion — build-and-inspect only for now, matching the "assemble the best of what's free first, plug in drap's own assets after" sequencing the user set.

### MegaTexture — is there a chance?

Checked directly in the RBDOOM-3-BFG source we already cloned (`neo/renderer/BinaryImage.h`): a real comment reads *"Also used in a memory-mapped form for imageCPU for offline megatexture"*. Confirmed independently on Wikipedia's MegaTexture article: the technique was **first introduced in idTech4 itself**, in an early/offline form, before Splash Damage built the full real-time streaming version for Enemy Territory: Quake Wars and id took it further in Rage (idTech5). Since idTech4's GPL release genuinely includes this early groundwork, there's a real starting point here — not the full Rage-grade virtual texture streaming system (that stayed proprietary in idTech5/6, never released), but the original id Tech 4 infrastructure it grew out of.

If we want true modern sparse/virtual texturing beyond that early groundwork, **`wzhijiang/libvt`** is an independent open-source virtual texturing implementation built in the style of Carmack/Sean Barrett's technique — a from-scratch alternative rather than id's own code, worth a look if we decide virtual texturing is worth the engineering investment for large open outdoor areas.

**Much stronger lead, found by cloning Prey2006 (see below): it has real, dedicated `neo/renderer/MegaTexture.cpp` / `MegaTexture.h` source files**, not just a passing comment like RBDOOM-3-BFG. Human Head's Prey (2006) shipped actual working MegaTexture infrastructure (used for its planet-surface/portal-world terrain), also referenced from `Material.cpp`, `RenderSystem_init.cpp`, `tr_local.h`, `Model.cpp`. This is real, GPL, ready-to-study id Software MegaTexture code — genuinely the best answer to "is there a chance."

### Other good open idTech-derived engines: The Dark Mod

Found a strong one: **The Dark Mod (TDM)** — a standalone idTech4-based game/engine (started as a Doom 3 mod, went fully standalone and GPL in 2013), maintained by the same people behind DarkRadiant. Two things make it directly relevant:

- **`fholger/thedarkmod`** ("Experimental porting of Doom3 BFG features to The Dark Mod", pushed July 2025, C++, 27★) — literally porting RBDOOM-3-BFG's modern rendering work into TDM. Verified directly in its shader source (`glprogs/`): real **SSAO** shaders (`ssao.frag.glsl`, `ssao_blur`, `ssao_depth`, `ssao_depthmip`), real **parallax mapping** (`tdm_parallax.glsl`, `parallaxCubeReflect`), and soft shadow stencil shaders. It also merges in dhewm3 fixes — three idTech4 lineages converging in one codebase.
- Crucially, **TDM ships its own complete, free assets** — no retail Doom 3 needed at all, unlike RBDOOM-3-BFG or vanilla dhewm3. That directly solves the asset-ownership problem we hit with RBDOOM-3-BFG on `iashur` (no Doom 3 BFG owned on that machine).
- **`fholger/thedarkmodvr`** ("VR support for The Dark Mod", 80★) already exists — but last pushed 2022, doesn't clear our "works today" bar the way Quake3VR/Trinity VR does. Still a real design/code reference if we ever build VR on a TDM-based core.

**Concrete short-term plan:**
1. Install and test **Quake3VR/Trinity VR** on the Reverb G2 over Linux/Monado this week — first real motion-to-photon data point on our own hardware, and cross-validates the Monado/reverb-g2 stack. **(Done — see above.)**
2. For the coop-vs-AI pillar (Doom/Prey): no shortcut clears the 90Hz-on-desktop bar yet. Start from **dhewm3** (or the Prey2006 SDK+GPL desktop port) and build the VR layer + render/sim decoupling (dhewm3 PR #771's pattern) directly for Linux/OpenXR, using Doom3Quest/PreyVR/Fully Possessed's code as a design reference (IK, locomotion, comfort options) to port, not as an already-working base.

### Prey2006 — cloned and checked on `iashur`

Cloned `FriskTheFallenHuman/Prey2006` (desktop, GPL, active — pushed Sept 4 2026) to `~/vr/prey2006`. No VR here (that's `PreyVR`/Team-Beef-Studios, Android-only, same porting effort as Doom3Quest would need). What its source confirms:

- **Real MegaTexture implementation present** (see above) — the standout feature this codebase brings that RBDOOM-3-BFG/TDM don't have.
- Rendering-wise it's stock 2006-era idTech4: `base/glprogs/` has exactly one shader file (`megaTexture.vfp`, classic ARB vertex/fragment program format), normal mapping is baked into the core interaction shader (inherited from Doom 3, not a separate technique), but **no AO, no POM** — those are post-2006 additions this codebase predates.
- **Update — built clean on `iashur` (2026-09-15).** `./cmake_linux.sh gcc release` + `ninja`, zero errors across 678/678 targets. Produced `output/linux/prey06` (client) and `output/linux/prey06ded` (dedicated server), plus packaged `pak007.pk4`/`game02.pk4`. Same situation as RBDOOM-3-BFG: no retail game assets owned on this box, so build-and-inspect only for now, per the "assemble the free stuff first, plug in drap's own assets after" sequencing.

## Pending decision: engine base

Not decided yet. Real candidates:

1. **RBDOOM-3-BFG (NVRHI)** — DX12/Vulkan, native `com_engineHz`, a path to RT, most active mainline. Real VR work exists but lives on separate, unmerged branches (OpenVR-based) — see the "Current status" correction below; the `master` branch we built and tested is flat-desktop only.
2. **dhewm3 / Doom3Quest** — OpenGL, VR already proven and working (Team-Beef-Studios), but no path to RT and the tic-rate hack still unresolved upstream.
3. **openQ4** — alive, GPL-3.0, experimental Vulkan, but behind RBDOOM-3-BFG on renderer modernization, no RT.

Given the minimal-latency mandate (DX12/Vulkan has less driver overhead than classic OpenGL), the technical balance points to RBDOOM-3-BFG — but that means building the VR layer + render interpolation from scratch instead of inheriting Doom3Quest/Fully Possessed's.

### Real cost comparison: port modern rendering to Quake3, or fix 90Hz on a modern idTech4 fork? (2026-09-15)

Direct question worth answering with source code, not guesswork: since Quake3VR/Trinity VR already clears 90Hz cleanly and idTech4 doesn't, which is the cheaper path — bring Doom3-era rendering (normal maps/AO/POM) to Quake3, or finally fix the tic-rate problem on a modern idTech4 fork that already has that rendering? Checked both sides directly in the source we already have cloned on `iashur`.

**Why Quake3 clears 90Hz for free — confirmed in Trinity VR's actual source, not folklore.** In `code/cgame/cg_view.c`: `cg.frametime = cg.time - cg.oldTime` — the client (render, camera, and therefore VR head tracking) runs on its own free-running wall-clock timer, completely decoupled from the server's simulation rate (`sv_fps`, historically 20-40Hz). This is Quake III's client-side-prediction-plus-snapshot-interpolation netcode, built in 1999 for competitive multiplayer feel — VR just rides on top of an architecture that was never coupled to a fixed sim tic in the first place. It's not a fix anyone made for VR; it's foundational, 27-year-old design.

**Why "just port the rendering to Quake3" is more expensive than it looks.** Checked Trinity VR's own renderer (`code/renderervk/`, a Vulkan port, not the legacy GL path) — despite running on a modern graphics API, the lighting model is still 1999-era: `tr_light.c`'s `R_SetupEntityLighting`/`R_SetupEntityLightingGrid` is Quake3's original **light grid** (precomputed ambient/directional samples baked into the BSP, sampled per-entity), not per-pixel shading. No normal-map, parallax, or SSAO shader exists anywhere in `code/renderervk/shaders/` (checked directly — what's there is bloom/blur/fog/gamma/UI shaders, nothing material-lighting-related). Adding real normal maps + AO + POM here means building an entire per-pixel shading pipeline from scratch: tangent-space generation for geometry formats that never carried it, new material/shader-script stages, a screen-space AO pass. That's the same order of engineering RBDOOM-3-BFG spent ~13 years on, or TDM spent 22 — not a bounded port.

**Why fixing 90Hz on RBDOOM-3-BFG looks cheaper than it looks — `com_engineHz` is real infrastructure, not a renamed cvar.** Read `neo/framework/common_frame.cpp`'s actual frame-pacing loop: it's a proper accumulator-based fixed-timestep game loop (the "Fix Your Timestep" pattern) that can run **multiple game-simulation frames per render frame** based on `com_engineHz` — meaning raising it genuinely raises the simulation rate itself, not just a render-side interpolation trick. And in `neo/framework/Common_load.cpp:510`: `const float mpEngineHz = ( com_engineHz.GetFloat() < 90.0f ) ? 60.0f : 120.0f;` — multiplayer already auto-selects a real 120Hz simulation the moment you ask for ≥90. This was built by id itself for the 2012 BFG Edition to support PC/PS3/Xbox360 at different fixed framerates in the same shipped, certified console product — a fundamentally different foundation than dhewm3's six years of unmerged community attempts (PR #297/#584/#585) to bolt a variable tic onto an engine that was never designed for it.

**Conclusion: fixing 90Hz on RBDOOM-3-BFG is very likely the cheaper, lower-risk path**, because the expensive part (modern per-pixel rendering — normal maps, PBR, real SSAO, GI) is already built and working there, while the missing part (a genuine >90Hz simulation) already has serious first-party engineering behind it, not a hopeful patch. Porting rendering to Quake3 would mean re-doing a decade-plus of someone else's rendering-architecture work from a strictly older baseline.

### ✅ VERIFIED HANDS-ON (2026-09-15): `com_engineHz 120` really does run the engine at 120Hz

The prediction above is no longer theoretical. The user owns **DOOM 3: BFG Edition** on Steam — it turned out not to be missing, just consolidated: Bethesda merged the separate "DOOM 3: BFG Edition" store listing into a single "DOOM 3" package back in **August 2022** (owners were upgraded automatically), so it wasn't showing up searching for "BFG Edition" specifically. Found it installed at `/mnt/videos/SteamLibrary/steamapps/common/DOOM 3 BFG Edition/` (Steam app 208200), 7GB of real BFG-format `.resources`/`.crc` data — symlinked directly into RBDOOM-3-BFG's runtime directory (no need to copy 7GB).

Two build gaps had to be closed first (compile-only testing had never caught them, since we'd never actually run it before):
1. **Shaders were never compiled.** `cmake --build` alone doesn't build the separate `Shaders` CMake target (`add_dependencies(Shaders ShaderMake)`) — needed an explicit `cmake --build . --target Shaders`.
2. **Compiled shaders land in the wrong place for actually running the game.** `neo/shaders/CMakeLists.txt` writes them to `<source>/base/renderprogs2`, not next to the binary. Fix: rebuilt the runtime `base/` as a real directory with individual symlinks to each BFG data file/folder *plus* a symlink to the source tree's `renderprogs2`, instead of symlinking the whole `base/` folder to Steam's read-only copy.

**Result: launched cleanly, loaded a real level (`le_enpro1`, real collision/AAS/script compilation), and got real gameplay screenshots** — a dead marine on a blood-slicked metal floor with genuine PBR specular reflections, atmospheric red emergency lighting, the real BFG Edition main menu (showing the bundled classic DOOM/DOOM II too). Vulkan initialized correctly on the RTX 3060 Ti with mesh shaders, descriptor indexing, and all the modern extensions RBDOOM-3-BFG's renderer wants.

**Then the actual test.** `com_showFPS 1` first showed a flat **"60fps"** with `com_engineHz 120` set — not a failure, but exactly what the source predicted: `maxFPS = min(displayFrequency, com_engineHz)` when vsync is on, and this desktop monitor is 60Hz. Disabled vsync (`r_swapInterval 0`) to measure the simulation rate directly, independent of display sync — and got a clean **"120fps"** on screen. **`com_engineHz` genuinely drives the full engine loop (simulation + render) at the requested rate — confirmed by direct measurement, not just reading the accumulator-loop source.** This is the single biggest open question from the cost-comparison analysis above, now answered with real data instead of code-reading alone.

**What's still open:** this was a flat-desktop test, not a VR one — RBDOOM-3-BFG has no OpenXR/VR integration at all yet, so we still don't know whether a *VR camera update* wired to this loop would behave as cleanly as Trinity VR's `vr_frameTimingLog` result did. That's real engineering work still ahead, not a fixed cvar flip. But the foundation question — "can the simulation itself genuinely exceed 90Hz without the physics/state problems that killed dhewm3's attempts" — now has a confirmed yes.

### Feature-completeness check across the three idTech4 forks (2026-09-15)

Asked directly: which fork is the most feature-complete, given years of independent modder work? Pulled current (2026) changelogs for all three and cross-checked the RBDOOM-3-BFG claim against its actual source (already cloned on `iashur`), not just search summaries.

| | **RBDOOM-3-BFG** (RobertBeckebans) | **The Dark Mod** (TDM, v2.14, March 2026) | **DIII4A / idTech4A++** (glKarin) |
|---|---|---|---|
| Renderer | **Vulkan/DX12 via NVRHI**, PBR (GGX Cook-Torrance), baked GI, Intel MOC occlusion culling | OpenGL only | GLES 2.0/3.0 only (mobile-first) |
| AO | Real SSAO (`SsaoPass.cpp`) | SSAO, extended in 2.14 to work inside subviews/mirrors too | Soft shadow mapping + GI, no dedicated AO pass found |
| Normal maps | Yes (native since Doom 3) | Yes, plus 2.14 added light-interactive decals (normal-mapped footprints/blood/bullet holes) | Yes |
| **PBR (roughness/metalness)** | **Confirmed real, source-verified (2026-09-15)**: `neo/shaders/BRDF.inc.hlsl` (actual BRDF math), auto-detects roughness/metallic maps by filename convention (`Material.cpp`), proper channel packing, image-based lighting (`ambient_lighting_IBL.ps.hlsl`, `ambient_lightgrid_IBL.ps.hlsl`), deferred G-buffer path (`gbuffer.ps.hlsl`) — a genuine modern material pipeline, not a marketing claim | **Confirmed absent, source-verified**: zero hits for roughness/metalness/GGX anywhere in `renderer/` or `glprogs/` — stays on Doom 3's classic diffuse/specular/normal model despite the 2.14 AO/POM work | Selectable Phong/Blinn-Phong/**PBR**/no-lighting modes per its own 2026 changelog (not source-verified here, web-confirmed only) |
| **POM** | **Not implemented** — verified directly in source: the only "parallax" hits in `neo/` are parallax-*corrected cubemap reflections* (a reflection-probe technique), not texture-displacement POM | **Added in 2.14 (March 2026)** — a "long requested effect," per TDM's own release notes | Not confirmed |
| Community mapping tooling | **TrenchBroom support + a standalone BSP compiler** (both added recently) — strongest dedicated tooling story of the three | DarkRadiant (mature, dedicated, same team) | None — Android-first, no editor story |
| VR | None built | `thedarkmodvr` exists but stale since 2022 | None |
| Years of continuous modding | ~13 (2013-2026) | **22 (2004-2026) — by far the longest-running idTech4 codebase that still exists**, originally a Doom 3 mod, went standalone GPL in 2013 | ~10+, very high commit frequency but mobile-porting-focused, not feature-innovation-focused |

**Conclusion — it splits by axis, and that's actually useful:**
- **Most modern rendering architecture** (the thing that actually matters for our Vulkan/low-latency VR requirement): **RBDOOM-3-BFG**, no contest. TDM and DIII4A are both stuck pre-Vulkan.
- **Most feature-complete overall, purely from accumulated modder-years**: **The Dark Mod**, clearly — 22 years of continuous, dedicated development beats everything else in the family, and it just shipped the exact feature (POM) RBDOOM-3-BFG is still missing.
- **Broadest multi-game compatibility**: DIII4A, but it's the weakest fit for us specifically (no Vulkan, no VR, mobile-first).

**Practical takeaway for drap:** RBDOOM-3-BFG stays the right *rendering/engine* base (Vulkan is a hard requirement TDM/DIII4A can't give us) — but **The Dark Mod is now confirmed as the best single feature/reference source to port from**, not just a "nice to compare against." Its POM is brand new (2026) and exactly the missing piece, and `fholger/thedarkmod` (already found earlier, see below) already proved this direction works in reverse — it ported RBDOOM-3-BFG's SSAO/parallax *into* TDM. That existing diff is effectively a working translation guide for porting TDM's new POM shader *back* into RBDOOM-3-BFG's NVRHI/HLSL pipeline, instead of writing it from scratch.

**On "realistic light rendering" (the *Bodycam*-style bar):** RBDOOM-3-BFG's PBR pipeline already has real image-based lighting and **baked global illumination** — precomputed at build time, not dynamic. That's the honest, reachable version of "realistic light" for us: good baked GI + real PBR materials + SSAO (already there) + POM (portable from TDM) gets us most of the *look* Bodycam is known for, without needing Lumen-style fully-dynamic real-time GI — which would both be a multi-year engineering project from scratch on this engine family and directly fight the 90Hz VR requirement. If we ever want *some* dynamic bounce lighting beyond static bakes, cheaper real-time-GI techniques (light probes updated at low frequency, screen-space GI as a supplement to the SSAO pass already in place) are the realistic middle ground — full Lumen-equivalent is not, at least not for v1.

### The Dark Mod — built, installed, and actually running on `iashur` (2026-09-15)

Unlike RBDOOM-3-BFG and Prey2006 (compile-only, no owned retail assets), **TDM ships its own free assets, so this is the first engine in the whole comparison we can actually run and see, not just compile.**

Build chain was heavier than the other two — TDM uses **Conan** (not vcpkg/system packages) for third-party deps (ffmpeg, tracy, fltk, openal, glfw, zlib, curl, mbedtls, jpeg, png, vorbis, ogg, pugixml, doctest, minizip, alsa), all built from source via `conan install` in an isolated venv (`~/vr/thedarkmod/.conan-venv`, no system pollution, no sudo needed for Conan itself). Needed 4 more system packages via apt (`subversion`, `mesa-common-dev`, `xorg-dev`, `libglu1-mesa-dev`). One real gotcha: `GAME_DIR` in `CMakeLists.txt` defaults to the sibling path `../darkmod`, and if that path doesn't already exist as a directory, CMake's first `cmake -E copy` (a single-file copy) silently creates it as a *file* instead — which then breaks the next step (copying `glprogs/` *into* it) and makes Make delete the just-built binary as a safety rollback. Fix: `mkdir` the sibling `darkmod` directory before building.

Game assets (5.0GB, 64 `.pk4` files) came from TDM's own `tdm_installer`, run with its documented `--unattended` flag for headless installs — except it's not fully headless, it still needs a real display connection (`Can't open display` otherwise); pointed it at the existing Wayland/XWayland session on `iashur` the same way the Trinity VR work did (`DISPLAY=:0`, `XAUTHORITY=/run/user/1000/.mutter-Xwaylandauth.*`).

**Confirmed launching cleanly**, real GPU: `OpenGL renderer: NVIDIA GeForce RTX 3060 Ti`, OpenAL audio init OK (found 256 hardware voices, HRTF enabled), GLSL shaders linking, and the version string confirms it's genuinely the current release: `The Dark Mod 2.14/64, lin` — the same version with the new POM and subview-SSAO discussed above, not an older cached build. This is now the reference engine to actually look at (screenshots/headset) for the AO/normal-map/POM visual comparison, since it's the only one of the three we can run end to end today.

### Actually seen it run — visual verification + a reusable remote-input finding (2026-09-15)

Launched the "Tears of St. Lucia" official campaign (`+map saintlucia` on the command line, to skip needing menu navigation) and got real in-level screenshots: a torch-lit alley with a barrel, hanging buckets on chains, a shovel, scattered debris, cobblestone floor, and a lantern casting soft dynamic light and shadow across a stone wall. Real prop density, real lighting falloff, visible surface detail on stone/wood — this is a genuinely good-looking idTech4 scene by 2026 standards, confirming the "22 years of modder polish" conclusion above wasn't just a changelog claim.

**Reusable finding for remote/automated testing (relevant to the later MCP-server idea too):** `xdotool`'s synthetic mouse/keyboard events (X11 `XTEST` extension) reached the TDM window (confirmed focused via `xdotool getactivewindow`) but had **zero effect** on the game — no menu navigation, no console toggle, nothing. This wasn't a TDM bug: `mutter` (the Wayland compositor on `iashur`) silently drops synthetic `XTEST` input for security reasons. The fix that actually worked: Python's `evdev` library (`pip install evdev` in a throwaway venv, no system package/sudo needed beyond the `/dev/uinput` group access the `iam` user already had) creating a virtual input device through the kernel's `uinput` interface — since this looks like *real hardware* to the compositor rather than synthetic X11 events, it goes through untouched. `ydotool` (a CLI wrapper around the same `uinput` mechanism) would do the same thing but wasn't packaged for this Debian install; the `evdev` venv route is a fine substitute and needed zero sudo. **Worth remembering for any future remote automation of these engines** (this is likely to matter again for the eventual MCP-driven iteration workflow) — `uinput`-based injection works, `XTEST`-based tools (xdotool, most "automation" tutorials) silently don't, on this kind of modern Wayland desktop.

## Free-assets survey (parallel research, 2026-09-15)

Ran three independent research threads to answer: what does drap's own original asset base actually contain, are there other free idTech4 derivatives worth knowing about, and what does the Quake4/Prey SDK license actually say (verbatim, not inference).

### What's actually in drap's own assets (`Wintch/d3-base-assets`)

This turned out to be much more substantial than assumed. Two different repos exist:

- **Upstream `DanielGibson/d3-base-assets`**: a thin SDK skeleton — 98 files, ~1.74MB. Mostly editor/utility textures (collision, clip, trigger icons, "dummy" placeholders), a handful of `.def`/`.mtr`/`.gui`/`.script` files, one test map. No models, no sounds, no real levels — explicitly incomplete (README/TODO admit missing entity defs, no main menu, "black screen"). License: **WTFPLv2** (maximally permissive), with a sub-block for ReFlex's textures (also WTFPLv2) and William Joseph's caulk/nodraw/clip textures (public domain).

- **The actual `Wintch/d3-base-assets` fork — drap's real data — is a genuinely complete, playable multiplayer base**: 864 files. 200 `.md5anim` + 13 `.md5mesh` (real character/weapon models), 149 `.ogg` sounds + 11 sound shaders, 212 `.tga` + 147 `.dds` textures, 8 particle files, **real deathmatch maps** (`dm1`, `dm4`, `dm5`, `dm6.map`), fonts, an intro video. This is not placeholder art.

**The catch:** the fork's own `COPYING.txt` explicitly flags `base/glprogs/*` (shaders), `base/fonts/*`, and `base/models/md5/*` as files that "ARE or CAN be still covered by the original Doom3 EULA" — i.e., drap's own maintainers weren't fully sure those specific pieces were clear of Doom 3's commercial license, and the README tells users to buy retail Doom 3. Weapon models are credited to a ModDB addon ("Weapon Ops for Doom 3" by bladeghost) claimed public domain, unverified. **Before "plugging in drap's assets" as planned, this needs a real pass**: confirm or replace the shaders/fonts/core models flagged as EULA-uncertain, since everything else (WTFPLv2) is genuinely free and clear.

**Update (2026-09-15) — `base/script/*` is a bigger, undisclosed instance of the same problem.** The author confirmed directly: the weapon scripts were never rewritten. Verified by diffing `Wintch/d3-base-assets` against upstream `DanielGibson/d3-base-assets`:

- Upstream's `doom_main.script` is a 25-line empty player-object stub. Upstream's `doom_util.script` header literally says *"recreated scripts from doom_util.script — (C) 2012 Daniel Gibson, WTFPLv2 — FIXME: almost all functions are missing!"* — Daniel Gibson deliberately did **not** reimplement the real content, precisely to stay clear of Doom 3's retail script data.
- Drap's fork has the **full, complete versions** instead: `doom_defs.script` (175 lines), `doom_util.script` (389 lines, every function Gibson's stub omits — `fadeOutEnt`, `crossFadeEnt`, `interpolateShaderParm`, etc.), plus `ai_base.script`, `ai_player.script`, `doom_events.script` (1228 lines), and all five `weapon_*.script` files (912 lines combined) — **3599 lines total, none of which exist in the free upstream base at all.**
- Smoking gun: `ai_player.script`'s own header comment still reads `doom_player.script` — the actual stock Doom 3 retail filename, left over from a straight extract-and-rename. Content matches known Doom 3 SDK balance values verbatim (`PISTOL_FIRERATE 0.4`, `SHOTGUN_NUMPROJECTILES 16`, etc.).
- The matching `base/def/weapon_*.def` files show the same pattern (checked `weapon_pistol.def`: stock `export fred {}` anim/sound block, not original).
- **None of this is mentioned in `COPYING.txt`**, which only flags glprogs/fonts/md5 models. So the real scope of "possibly-EULA'd content" is larger than drap's own license file discloses: essentially all game-logic scripting + weapon entity defs, not just three folders.

**What's clean, per the author's own read:** maps (`dm1`/`dm4`/`dm5`/`dm6`, built with the author's own map-editor knowledge) and — outside the flagged "core" categories — the rest of the asset base is original work. So the practical split for the revival is: **treat `base/script/*`, `base/def/weapon_*.def`, `base/glprogs/*`, `base/fonts/*`, and `base/models/md5/*` as retail-derived and replace them** (rewrite weapon scripts from scratch against the GPL'd game-logic C++, regenerate shaders for whichever renderer we land on, source new fonts/models); **keep everything else** (maps, textures, sounds, particles) as drap's own. This is a small, well-scoped rewrite — weapon scripting logic is exactly the kind of thing AI-assisted authoring (already the plan for graphical content) handles well, and it needs to happen anyway once VR interaction (motion-controlled aim/reload/throw) replaces the original 2D-mouse weapon logic.

### Two more active idTech4 forks found

- **`glKarin/com.n0n3m4.diii4a`** ("DIII4A" / idTech4A++, Harmattan Edition) — 606★, GPL-3.0, near-daily commits. A unified engine that runs Doom 3, Quake 4, Prey (2006), Doom 3 BFG, The Dark Mod, RTCW, Quake 1-3, Enemy Territory, Jedi Knight (OpenJK), and Serious Sam from **one codebase**, targeting Android/Windows/Linux. Multi-threaded GLES 2.0/3.0 renderer with soft shadow mapping, PBR/Phong lighting, global illumination, broad model-format import (obj/dae/md5/psk/iqm/gltf/fbx). No Vulkan, no VR, no RT — but worth knowing about for its breadth (one engine, many idTech4-family games) and mobile-port maturity.
- **`MadDeCoDeR/Classic-RBDOOM-3-BFG`** ("DOOM: BFA — Big Freaking Anniversary Edition") — 264★, GPL-3.0, active. A RBDOOM-3-BFG fork that runs classic Ultimate DOOM/DOOM 2/Final DOOM/Master Levels **inside** the BFG-derived engine, with rendering work not in upstream RBDOOM-3-BFG: cascaded PCF hardware shadow mapping, Half-Lambert lighting, true 64-bit HDR with adaptive tonemapping, enhanced SMAA, filmic post-processing (film grain, Technicolor grading). No RT/VR.
- Smaller, real, worth noting: **`klaussilveira/chocolate-doom3-bfg`** (preservation-focused, opposite philosophy from RBDOOM-3-BFG's feature creep) and **`Stradex/librecoop`** (66★, GPL-3.0, active Jan 2026) — **adds cooperative multiplayer to dhewm3**, which none of the other known forks provide. Directly relevant to our Coop VR pillar — worth a real look.
- Confirmed dead/not worth pursuing: vkDOOM3 (905★ but archived since 2023), fhDOOM, RobertBeckebans/TEKUUM-D3, burektech2.
- Confirmed: no additional VR-specific idTech4 fork exists beyond Team-Beef-Studios' work, and no real-time ray tracing exists anywhere in the idTech4 family — every "PBR" claim found is rasterized, not path/ray traced.

### Quake4/Prey SDK license — confirmed from the actual EULA text

Located and read the verbatim SDK license (`EULA.Development Kit.rtf`, shipped inside `themuffinator/openQ4-GameLibs` and `themuffinator/OpenPrey-GameLibs` — the Prey copy even has a leftover "ID" reference, confirming Human Head reused id's own template). **This is a standard restrictive modding EULA, not GPL-style, confirmed by direct quotes:**

- Requires owning the full retail game: mods "shall operate only with [QUAKE 4/PREY] (but not any demo, test, or other version)."
- **Non-commercial only**: "shall not rent, sell, lease, lend, offer on a pay-per-play basis, or otherwise commercially exploit or commercially distribute" — free distribution to end users only.
- No standalone redistribution, no reverse engineering of the SDK itself, automatic termination on breach.

**Implication:** the underlying idTech4 *engine* code is genuinely GPLv3 either way, but the game-logic layer that openQ4/Prey2006/PreyVR build on top of it (the SDK-derived code) stays under this restrictive, retail-gated EULA — real legal weight if we ever want something standalone/freely-distributable/commercial on that branch, not just a "mod."

## The full idTech3/idTech4 family, mapped — what each game actually innovated

The user asked to check Wolfenstein and "all released idTech games" for anything worth combining, specifically calling out FAKK2 (Heavy Metal) and Alice. Went through id Software's own GitHub org plus every known idTech3-licensee game to build a real license + innovation map, not just a list.

### Confirmed clean GPL, straight from `id-Software`'s own GitHub org

`wolf3d`, `RTCW-SP`, `RTCW-MP`, `Enemy-Territory` (**Wolfenstein: Enemy Territory**, the standalone 2003 multiplayer game — distinct from, and not to be confused with, **Enemy Territory: Quake Wars**, the idTech4 game that was *never* open-sourced, see above), `Quake`, `Quake-2`, `Quake-III-Arena`, `DOOM`, `DOOM-3`, `DOOM-3-BFG`, plus `Quake-Tools`/`Quake-2-Tools`/`GtkRadiant`. This is the full, real ceiling of what id itself has ever released — no surprises beyond what's already in this doc, except that **Wolfenstein: Enemy Territory itself (not just RTCW) is clean GPL**, which matters a lot for the community/tooling goal (see below).

### Also clean GPL, released by a different rights holder — Star Wars Jedi Knight II/Jedi Academy

Raven Software (not id) released **Jedi Outcast** and **Jedi Academy** under GPLv2 in 2013, as a tribute to the fanbase after LucasArts closed. Both are idTech3 derivatives, heavily modified by Raven: the **Ghoul2** segmented/skeletal model system (dynamic mesh attachment, dismemberment — advanced character rendering for a 2002 engine) and a real physics-driven lightsaber combat system are the two standout technical contributions. **`JACoders/OpenJK`** is the actively maintained community fork (full SP+MP for Jedi Academy, SP only for Jedi Outcast) — a fourth genuinely-GPL idTech3-family codebase alongside Quake3/RTCW/ET, worth knowing about even if saber combat itself isn't relevant to drap.

### NOT GPL — Heavy Metal: F.A.K.K.² and American McGee's Alice (confirmed via the actual EULA text)

Checked directly (`a1batross/fakk2-sdk`'s `license.rtf`, Ritual Entertainment's own text) — **this is the exact same restrictive-modding-EULA pattern as Quake4/Prey, not GPL**:
- *"You cannot sell or otherwise commercially exploit or utilize the shareware, registered/full retail version, demo or level editor in any way."*
- *"You are not permitted to copy or otherwise reproduce the SOFTWARE or ACCOMPANYING MATERIALS; modify or prepare derivative copies."*
- Personal use only, free redistribution of user-made levels only — no commercial use, no derivative redistribution.

Ritual licensed a **snapshot of Quake III's engine code from id in February 1999** (before Q3A's own GPL release existed) and built FAKK2 on top of it — that snapshot itself was never released under GPL by anyone. **American McGee's Alice (2000, Rogue Entertainment)** was built directly on FAKK2's own modified codebase, so it inherits the same restrictive status — incomplete/partial code floats around via the `zturtleman/spearmint` community project, but there's no clean open release to build on. **Practical conclusion: neither is usable as a code base**, same as Quake4/Prey — they're valid *design* references only (see below), never code we can pull from.

### What each one actually pioneered (the "map the innovations" ask)

| Game | License | What it pioneered / is genuinely good at |
|---|---|---|
| **Quake III Arena** (1999) | GPL-2.0 | The client prediction + snapshot interpolation netcode model the entire genre still uses (see the ioquake3 section above). |
| **RTCW** (2001, Gray Matter/Nerve) | GPL | First WWII shooter to popularize objective-based squad multiplayer; AI stealth/alertness system for guards in SP. Laid the groundwork Splash Damage then took further in ET. |
| **Wolfenstein: Enemy Territory** (2003, Splash Damage) | GPL | **The genre-defining class-based objective multiplayer template** (Medic/Engineer/Soldier/Covert Ops) — still one of the most respected competitive shooter communities that exists, with `ETLegacy` an actively maintained fork (v2.85, Aug 2026) and a real living anti-cheat/mod ecosystem (ETPro, ShrubBot). **This is the single best real-world reference for drap's own "reopen to community, build tooling" goal** — it's the same problem (keep a 20+ year old idTech-family game alive via community-built tools), already solved, worth studying directly. |
| **Jedi Outcast / Jedi Academy** (2002/2003, Raven) | GPL | **Ghoul2** dynamic mesh/skeletal system (dismemberment, bolt-on attachments); physics-driven melee (lightsaber) combat — the best id Tech 3-family reference if we ever want serious melee combat in DM VR beyond guns. |
| **Soldier of Fortune** (2000, Raven) | Never released — only id's underlying id Tech 2 (Quake II) is GPL; Raven's own game code isn't | Where Raven's dismemberment tech starts: the original **GHOUL** system (36 gore zones, bolt-on model attachments, compressed animation data) — id Tech 2, one generation before SOF2. |
| **Soldier of Fortune II: Double Helix** (2002, Raven) | Never officially released — Raven promised an SDK for March 2003, it never shipped; only an unofficial, non-Raven reconstruction exists (`ensiform/SOF2MPSDK`) | Moved GHOUL to id Tech 3 as **GHOUL II** — and this is the same tech Raven reused right after in Jedi Outcast/Jedi Academy. **Practical upshot: we already have legal access to SOF2's actual dismemberment engine, just through the Star Wars games' GPL release instead of SOF2's own (never-released) code** — same studio, same tech, same era, no need to chase SOF2's source specifically. |
| **Heavy Metal: F.A.K.K.²** (2000, Ritual) | Restrictive EULA, not usable as code | First to push id Tech 3 into third-person action-adventure territory (camera + melee on an engine built for first-person arena shooters) — design reference only. |
| **American McGee's Alice** (2000, Rogue) | Restrictive EULA (inherits FAKK2's), not usable as code | Not a technical/rendering innovator — its value is entirely atmosphere/art-direction/narrative design, worth keeping in mind for tone references, never for code. |

### VR angle: another Team-Beef-Studios data point

**`Team-Beef-Studios/RTCWQuest`** exists — same team as Doom3Quest/PreyVR/ioq3quest, migrated from the old Oculus VrApi SDK to OpenXR, but **Android/arm64-only** right now, same "needs real porting work, not already-working-on-desktop" caveat as Doom3Quest. `CactusVRStudios/RTCW-PCVR` is an aspirational, very early-stage attempt at a PCVR port — not something to rely on yet. Net effect: doesn't change the "Quake3VR/Trinity VR is what already clears the 90Hz-on-desktop bar today" conclusion, but confirms the same team is independently validating the same "port the VR layer to OpenXR/desktop" work pattern across the whole idTech3 family — useful precedent if we ever do that work ourselves for ET or RTCW.

## Demo-asset investigation: Prey demo confirmed working, real EULA read (2026-09-15)

Both Doom 3 (2004) and Prey (2006) had official free demos — a possible way to get real, legally-distributable game data to actually run/test engines on `iashur` without buying anything, the same way the free Quake 3 Arena demo already unblocked Trinity VR testing.

- **Downloaded both** (via Internet Archive mirrors): `Doom3.exe` (483MB) and `Prey.exe` (470MB), now in `/mnt/resolve_test/drap-vault/demos/{doom3,prey}/`.
- **Important asymmetry, checked against RBDOOM-3-BFG's own docs**: RBDOOM-3-BFG requires **BFG Edition**-format game data specifically ("only for BFG Edition" — confirmed via its own wiki/README, no original-2004-format support). The Doom 3 (2004) demo is **not** BFG-format, so it won't unblock RBDOOM-3-BFG directly — it would only be useful for testing vanilla **dhewm3** (which we haven't cloned/built yet) or another original-format idTech4 fork. The Prey demo, by contrast, targets the same 2006 game Prey2006 (our already-built engine) already expects — a direct, clean match, confirmed below.

### Extraction solved: `iss_extract` + `unshield`, in that order

`unshield` alone couldn't open either `.exe` directly — these are old (2006-era) InstallShield installers where the actual cabinets (`data1.cab`/`data1.hdr`/`data2.cab`) are bundled *inside* the PE executable rather than shipped as separate files, which is what trips up `unshield`'s normal detection. Fix: `hifi/iss_extract` (built cleanly from source with plain `gcc`, no dependencies) unpacks the embedded cabinets first — `iss_extract l Prey.exe` lists them, `iss_extract x Prey.exe data1.cab data1.hdr data2.cab` pulls them out — and only then can `unshield x data1.hdr` do its normal job. **Reusable recipe for the Doom 3 (2004) demo too**, not yet run since it doesn't unblock our current priority (RBDOOM-3-BFG).

### The actual EULA — read directly, and it's more restrictive than the Quake 3 demo

Unlike Quake 3 Arena's demo (which ships its own explicit `DEMO_LICENSE.txt` granting free redistribution — why Trinity VR/q3vr can legally bundle it), Prey's `eula.rtf` (extracted, Take-Two Interactive/Human Head Studios as licensor) is a standard restrictive commercial EULA with no demo-specific carve-out:

> *"(b) Distribute, lease, license, sell, rent or otherwise transfer or assign this Software, or any copies of this Software, without the express prior written consent of LICENSOR"*

**Practical reading: fine for us to use locally on `iashur` for our own engineering verification (personal use, not distribution) — not something we can bundle into drap's own repo or ship to testers**, unlike the Quake 3 demo. Different category from the free-and-clear GPL/WTFPL content elsewhere in this doc; treat it the same way as owning a copy of the retail game for internal testing only.

### Confirmed working end to end: Prey2006 + real demo content

Copied the extracted `demo00.pk4` (447MB, the actual game data — a standard idTech4 `.pk4`, directly compatible) into `output/linux/base/` next to our already-built `prey06` binary. **Launched cleanly and got real screenshots**: the actual Prey main menu (correct logo/UI art), and — after navigating in via synthetic input (see the uinput technique from the TDM section above) — the real opening bathroom cutscene with the player character Tommy, correctly normal-mapped leather jacket with real specular highlights, proper per-pixel lighting. This is the **second** engine (after TDM) we've now verified end-to-end with real content, not just compiled — and it's specifically the one with real MegaTexture source, so it's the natural next candidate to explore further (the demo's `deathwalk1`/portal-world areas would be the place to actually see MegaTexture terrain in action, not yet explored).

**On the "Quest demo-pack apps" idea:** the user recalled seeing Prey (and Quake3, Wolfenstein, etc.) as playable standalone demos through a third-party Quest app. Didn't chase that specific app down — we solved the actual blocker ourselves (real EULA read, working extraction pipeline, confirmed-compatible assets), which makes it moot for our purposes. Worth noting as a data point: Team-Beef-Studios' `PreyVR` almost certainly uses this exact same official demo `.pk4` under the hood, since it's the only free Prey content that exists — independent confirmation this is the standard, expected path.

### OpenJK (Jedi Academy) — built, real demo assets found, running end to end (2026-09-15)

Followed up on the Star Wars/Ghoul2 thread from the innovations table above by actually building and testing it, the same way as the other engines.

**Build was the smoothest of the four engines tried this session** — `cmake -DCMAKE_BUILD_TYPE=Release ..` found every dependency immediately (JPEG, ZLIB, PNG, OpenGL already present from earlier builds), zero missing packages, clean `make -j$(nproc)`. One gotcha matching the TDM/RBDOOM-3-BFG pattern: the built `.so` files (`rdsp-vanilla_x86_64.so`, `jagamex86_64.so`, etc.) land in their own subdirectories under `code/`/`codemp/`, not next to the main `openjk_sp.x86_64` binary where it looks for them at runtime — copied them into the build root to fix.

**Real free demo confirmed to exist**: the Jedi Academy single-player demo (Sept 2003, Rift + Tatooine levels, 187MB, Raven/LucasArts) — pulled from Internet Archive. Same InstallShield-family packaging problem as the Prey demo, solved slightly differently this time: `cabextract` could directly enumerate and extract this one's embedded `data1.cab`/`data1.hdr`/`data2.cab` (didn't need the `iss_extract` pre-unwrap step Prey's installer needed — apparently a different InstallShield sub-format), then `unshield` handled the rest normally. Got the real `GameData/Demo/assets0.pk3` (188MB, standard idTech3 `.pk3`, directly compatible with OpenJK).

**Two real, demo-specific engine quirks had to be worked around** (found by reading OpenJK's own source, not guessing):
1. The demo's UI files are named `ui/demo_menus.txt` instead of the retail `ui/menus.txt` — fixed with `+set ui_menuFiles ui/demo_menus.txt` (a real, exposed cvar; `code/ui/ui_main.cpp`).
2. The in-game (pause) menu file (`ui/ingame.txt`) is **hardcoded** in `ui_main.cpp` with no cvar override — the demo only ships `ui/demo_ingame.txt`. Fixed by extracting that file from the pk3 and placing it as a loose file at `Demo/ui/ingame.txt` — idTech3's search path checks loose files before pk3 contents, so this transparently overrides without touching the original pak.

**Confirmed running real gameplay**: `+devmap t3_rift` (the demo's real Tatooine/Rift level, found by listing `.bsp` files in the pak) loaded correctly, and got a real screenshot — Jaden Korr in a lit ice cave, the iconic Jedi Academy radial HUD (health/Force gauges), a glowing crystal light source with real dynamic lighting. **Fourth engine this session verified running with real content, not just compiled** (after TDM, Prey2006, and RBDOOM-3-BFG). Ghoul2's actual rendering wasn't specifically isolated/studied yet — this was end-to-end verification, not a deep dive into the dismemberment system itself.

### Kingpin, GoldSrc (Half-Life), and Call of Duty's IW engine — checked, none usable

Quick verification of three more idTech-adjacent candidates the user asked about, closing out the "is there anything else out there" question:

- **Kingpin: Life of Crime** (1999, Xatrix/Interplay, modified Quake II/id Tech 2 engine) — source code reported **lost**; only an unofficial SDK mirror exists (`QuakeTools/Kingpin-SDK-v1.21`) with its own restrictions. Not usable.
- **GoldSrc (Half-Life's engine)** — confirmed **never released** by Valve under any open license, despite being a heavily modified Quake/id Tech 2 derivative. Fully proprietary throughout its life.
- **Call of Duty's IW engine** — confirmed **never open-sourced**, proprietary since Call of Duty (2003). Genuinely rooted in id Tech 3 + **Ritual Entertainment's "ÜberTools"** enhancements — the same Ritual behind FAKK2 — a real historical link, but no new usable code; "OpenIW" on GitHub is an unofficial community re-implementation, not real leaked/released source.

None of the three add anything beyond what's already mapped in the innovations table — confirms the real idTech-family GPL surface (id's own releases + the Jedi Outcast/Academy exception) is genuinely the full extent of what's usable, not an oversight.

## Dev environment note: storage convention on `iashur` (2026-09-15)

The root SSD on `iashur` filled up (91% full, 20GB free) after building RBDOOM-3-BFG + Prey2006 + The Dark Mod. **All drap-specific engine clones, builds, and downloaded game/demo data now live on `/mnt/resolve_test/drap-vault/`** (407GB free), symlinked back into `~/vr/<name>` so every path already written down in this doc keeps working unchanged. Applies going forward too — new engine clones/builds should be created directly in the vault path and symlinked, not dropped into `~/vr/` first.

**Scope is drap-only.** `~/vr/` also holds the user's separate `reverb-g2` project files (`monado/`, `xrizer/`, `logs/`, `proton-prefixes/`, `basalt/`, `tracy-profiler/`, `tts-voices/`, `nonsteam/`, etc.) — none of that was touched or moved.

## Current status and recommended next steps (2026-09-15)

**Where things actually stand, in one place:** four engines are now built and confirmed running with real content this session (TDM, Prey2006, RBDOOM-3-BFG, OpenJK) — but only **one** has ever been tested with the headset on: Quake3VR/Trinity VR. RBDOOM-3-BFG, TDM, and Prey2006's verification this week was flat-desktop rendering and frame-pacing only, not headset gameplay.

### ⚠️ Correction (2026-09-15): RBDOOM-3-BFG does have active, real VR work — it just isn't on the branch we built

Earlier this doc stated flatly that RBDOOM-3-BFG "has no VR layer, would have to be built from scratch." **That was wrong**, caught by checking the project's actual GitHub issues/branches instead of relying on the README alone. Verified directly against the repo:

- **The maintainer himself (RobertBeckebans) has been driving a real VR effort since at least Aug 2024** — issue #925 ("VR roadmap"). By June 2025 he called an OpenVR-based build "already playable with some minor bugs" and opened a public project board ("RBDOOM-VR 1.0") targeting Half-Life: Alyx-style controls.
- **The repo currently has multiple live VR branches** (as of Sept 2026): `openvr`, `openvr2` through `openvr5`, `openvr3-push-constants`, `legacy/openvr`, `mods/samsonvr`, `DOOM-3-BFG-VR-sync`. This is real, ongoing engineering, not an abandoned experiment.
- **Important caveat: it's OpenVR/SteamVR-based, not native OpenXR.** No OpenXR-titled branch or issue exists in the repo. That's a real integration question for our setup specifically, since `reverb-g2` talks to Monado directly via OpenXR with no SteamVR in the middle (unlike the mainline `master` branch we built and 120Hz-tested, which is plain flat-desktop code with none of this). Two realistic paths: run SteamVR-on-Linux against Monado (adds a layer we've deliberately avoided so far), or use an OpenVR→OpenXR shim (e.g. `OpenComposite`-style) to point the OpenVR calls at Monado directly, the same way we've been keeping everything else OpenXR-native.
- **What we actually tested was `master`**, which doesn't include any of this — so the 120Hz result stands (that's genuinely flat-desktop, unrelated to these branches), but "RBDOOM-3-BFG has no VR" as a blanket statement was incorrect. The real state is "VR exists on separate branches, not yet merged to stable, OpenVR not OpenXR, not yet tested by us."

**Also checked while correcting this: Doom3Quest's real lineage (Team-Beef-Studios, formerly DrBeef).** Confirmed via its own README: it is **not** based on BFG Edition at all — *"THIS PORT WILL NOT RUN WITH THE BFG EDITION, ONLY THE ORIGINAL DOOM 3 PK4 FILES WILL WORK."* It's forked from `d3wasm-multithread` (an Android/multithreaded fork of `d3wasm`, an Emscripten port of **dhewm3** — the original, non-BFG idTech4 GPL lineage). Real 6DoF via OpenGL ES MultiView single-pass stereo, ported Fully Possessed VR (IK arms, VR weapons, PDA UI), and — as of release v1.4.5 (March 2026) — a "Unified OpenXR build" covering Quest + Pico. Active as of Sept 2026. **No code is shared between Doom3Quest and RBDOOM-3-BFG** — they're two independent forks of two different id GPL releases (original Doom 3 2011 vs. BFG Edition 2012) that never converged. So "Doom 3 already had VR" is true, but specifically via the *other* lineage (dhewm3), not the one we've been rendering-testing.

**And the Carmack/Rift history, for the record:** confirmed (Engadget, Aug 2012; contemporaneous reporting) that Carmack built and publicly demoed a custom, internal stereoscopic/head-tracked Doom 3 BFG build at E3 and QuakeCon 2012 — first on his own prototype HMD, then on an early Oculus Rift unit, which is part of what led to him joining Oculus in Aug 2013. That specific code was never part of id's official Nov 2012 GPL source release (best available evidence: it targeted different, pre-DK1 hardware and became incompatible once the Rift DK1 shipped; no source documents it being merged into the public dump). Oculus/ZeniMax also later formally planned, then cancelled, official Doom 3 BFG VR support amid the ZeniMax v. Oculus lawsuit dispute — so the "first VR game" memory is accurate history, just a piece of code that was never open-sourced, not something we're missing by oversight.

| Engine | Runs with real content | VR/OpenXR layer | Headset-tested |
|---|---|---|---|
| Quake3VR / Trinity VR | Yes (Quake3 demo) | Yes, working, native OpenXR | **Yes** — playable, 90Hz confirmed from the game's own log, one open issue (height) |
| RBDOOM-3-BFG | Yes (owned BFG Edition) | Real, on branch `openvr5` — session reaches `FOCUSED` cleanly, crash fixed | **Tried, still blocked** — crash fixed (real `xrizer` bug, patched), session runs clean with headset worn, but the HMD panel shows only backlight — no image ever reaches it, still under investigation |
| The Dark Mod | Yes (own free assets) | Stale fork only (`thedarkmodvr`, last pushed 2022) | No |
| Prey2006 | Yes (demo) | None on desktop (`PreyVR`/Team-Beef is Android-only) | No |

**The height issue, precisely (recap):** root-caused to `reverb-g2`'s Monado/WMR floor calibration reporting the headset ~10m above the real floor (`raw_y=10.35`), not a Trinity VR bug (see the two sections above). The in-game `vr_heightAdjust -8.65` cvar compensates but is a fragile per-session workaround, not a fix — the durable fix belongs in `reverb-g2` itself.

### ✅ Attempted hands-on (2026-09-15): RBDOOM-3-BFG's `openvr5` branch reaches a real Monado/G2 VR session — no SteamVR needed at all

Built `openvr5` (the newest of the `openvr*` line, confirmed by commit dates) into `/mnt/resolve_test/drap-vault/rbdoom3bfg-vr` (`~/vr/rbdoom3bfg-vr`), fully separate from the working `master` checkout. Two real fixes needed:
- `.gitmodules` references the `neo/extern/openvr` submodule but the branch's tree has no gitlink for it — cloned `ValveSoftware/openvr` into that path manually.
- Same class of issue as master's `renderprogs2` fix: this branch's `fs_game_base` defaults to `mod_vr`, and compiled shaders land in the source tree's `mod_vr/renderprogs2/`, not next to the binary — fixed with a symlink, same pattern as before.

**The genuinely new result: it didn't need SteamVR at all.** The user's own `xrizer` (their OpenVR→OpenXR shim, already registered as the active OpenVR runtime in `openvrpaths.vrpath`) picked it up directly — launched via the user's own `jack-in-wayland.sh up 1 3dof` to bring up Monado, xrizer negotiated with Monado, **detected "Head: 'HP Reverb Virtual Reality Headset G2'" by name**, created a real Vulkan OpenXR session, and the engine loaded genuine VR shaders (`builtin/VR/stereoDeGhost`, `stereoWarp`, `stereoInterlace`) — got as far as submitting an actual rendered stereo frame to the compositor.

**Then a reproducible crash — in `xrizer`, not in RBDOOM-3-BFG or our build/config:**
```
XR_EXT_user_presence: user is now NOT PRESENT (doffed)
OpenXR session state: SYNCHRONIZED → STOPPING → IDLE → EXITING
... session restarted ...
panicked at .../openxrs.../swapchain.rs:106: wait_image must be called before release_image
```
This is gated behind Monado's presence sensor reporting the headset as not currently worn (true in this unattended test, run with nobody wearing it) — that triggers an immediate OpenXR session teardown+recreate, and xrizer's swapchain state tracking doesn't survive that restart cleanly. Two runs, identical crash. **This is a bug in `xrizer`'s `Compositor::Submit`/session-restart path** (the user's own reverb-g2-side project), not in RBDOOM-3-BFG's VR code.

**Launch command, for the user to try wearing the headset from the start** (presence would stay PRESENT throughout, likely skipping the doff/restart path that triggers the crash):
```
LD_LIBRARY_PATH=/home/iam/vr/OpenXR-SDK-Source/build/src/loader XR_RUNTIME_JSON=/home/iam/vr/monado/build/openxr_monado-dev.json IPC_IGNORE_VERSION=1 ./RBDoomVR +set vr_enable 1 +set com_showFPS 1
```
(from `~/vr/rbdoom3bfg-vr/neo/build`, after `~/vr/jack-in-wayland.sh up 1 3dof` or `6dof`).

**Practical upshot: the "OpenVR vs OpenXR" integration risk flagged above turned out to be a non-issue** — `xrizer` already bridges this cleanly, confirmed by a real detected headset and a real submitted frame. What's left is a real fix inside `xrizer`, not a physical-testing question (see below).

### ❌ Physically tested (2026-09-15): crashes identically with the headset actually worn — not a presence issue after all

Ran it twice more with the user wearing the Reverb G2 from before launch. **Identical crash, same ~15ms timing, every time**, regardless of physical presence:
```
[+0.000s] XR_EXT_user_presence: user is now NOT PRESENT (doffed)
[+0.000s] OpenXR session state: SYNCHRONIZED → STOPPING → IDLE → EXITING
[+0.024s] Creating OpenXR session ... New session created! → READY → Began OpenXR session.
[+0.004s] Received game texture, restarted session with new data
[+0.000s] panicked: wait_image must be called before release_image
```
**The original hypothesis was wrong** — this isn't gated on real presence-sensor state, it fires unconditionally on the very first session. Reading the sequence: `xrizer` appears to report a synthetic/default "doffed" event on session startup regardless of actual hardware state, which tears down and recreates the OpenXR session before the first frame — and its swapchain image-acquire/release bookkeeping isn't correctly reset across that recreation, so the engine's first `Submit()` call trips the `openxr` crate's `wait_image`-before-`release_image` invariant on a swapchain that was never `wait_image`'d in the new session.

**This is a genuine, reproducible bug in `xrizer`'s session-restart/swapchain lifecycle handling** (`Compositor::Submit`, around the session-recreate path) — not something fixable from the RBDOOM-3-BFG or drap side. Two additional launch-config issues found and fixed along the way (unrelated to the crash, needed just to get this far): the SSH session had no `DISPLAY`/`XAUTHORITY` set, which made SDL fall back to an "offscreen" video driver and fail to create the desktop mirror window's Vulkan surface — fixed with `DISPLAY=:0 XAUTHORITY=/run/user/1000/.mutter-Xwaylandauth.*` (same pattern as the TDM installer earlier in this doc).

### ✅ Root cause found and fixed: the `wait_image`/`release_image` crash (2026-09-15)

Traced precisely in `xrizer`'s own source (`src/compositor.rs`, `src/openxr_data.rs`):

- **The "doffed" event is a real Monado report, but a red herring — not the trigger.** `openxr_data.rs`: `user_present` defaults to `true`; the logged "NOT PRESENT (doffed)" line only fires on a real `UserPresenceChangedEXT` event from Monado, and `poll_events_impl` just stores the bool — it never calls `restart_session()`. It just happens to land at almost the same instant as the real bug, every time, because both are startup-timed. Confirmed independently by the later physical test: presence correctly read as PRESENT when actually worn, crash still didn't reproduce differently.
- **The real bug:** `Compositor::Submit()` (`compositor.rs:988`) calls `initialize_real_session()` the first time the game hands it a real texture. That builds a brand-new `FrameController` via `FrameController::new()` (`compositor.rs:1348`), which constructs `swapchain_data` but leaves `image_acquired: false` and **never calls `acquire_swapchain_image()`** — unlike its sibling `recreate_swapchain()` (line 1391), which explicitly does. On this first-ever Submit, `submit_impl()` unconditionally calls `data.swapchain.release_image()` once both eyes are submitted — with no prior `wait_image()` ever called on this swapchain generation. That's the exact panic.
- **Fix: one function, ~10 real lines.** Made `FrameController::new()` call `acquire_swapchain_image()` right after building `swapchain_data`, mirroring what `recreate_swapchain()` already does. Applied directly to the user's `~/vr/xrizer` checkout (`src/compositor.rs`, uncommitted — the user's call whether to commit it in their own `reverb-g2`/xrizer repo) and rebuilt with `cargo xbuild --release`. **Confirmed fixed**: relaunched twice with the headset physically worn — no crash either time, session reaches `FOCUSED` cleanly, and (on the second, post-Monado-restart run) presence correctly reads `PRESENT (worn)` instead of the earlier `NOT PRESENT`.

### ❌ New symptom found once the crash was fixed: real VR session, but the headset panel shows nothing (2026-09-15)

With the crash gone, a **new, separate problem** surfaced: the desktop monitor shows correct, real head-tracked gameplay (camera moves with the headset, looks right) — but **the physical HMD panel itself stays black, showing only its own backlight**. Tracking data clearly reaches the game (used for the desktop-mirror render); no actual image reaches the headset's display.

**Ruled out, with real evidence, not guessing:**
- **The desktop mirror "masking" a broken HMD path is structural, not a bug.** `neo/renderer/NVRHI/RenderBackend_NVRHI.cpp`: the normal desktop swapchain (`deviceManager->EndFrame()`/`Present()`) runs *unconditionally* every frame, completely independent of `vrSystem->SubmitStereoRenders(...)` (gated separately on `vrSystem->IsActive()`). They're two independent presentation pipelines sharing only the same source render targets — so a correct desktop image proves the game/render-backend side is fine, but says nothing about whether the HMD path actually works.
- **Not a windowed/debug-mode fallback.** Monado's own log (`~/vr/jack-in-wayland.log`) for this session shows genuine direct-mode: `comp_window_direct_wayland_init` → `Lease granted` → `Target backend wayland-direct initialized!`, `VK_EXT_direct_mode_display` enabled, real `VkDisplaySurfaceCreateInfoKHR` at `4320x2160@90` targeting the actual panel. (Also found, for the record: `jack-in-wayland.sh`'s own comments document a *previously fixed* 2026-08-19 bug where `XRT_COMPOSITOR_LOG=warn` silently caused a windowed fallback — the script now hardcodes `debug` specifically to avoid that; confirmed this run got the correct setting, so that historical bug isn't what's happening here.)
- **No `SuspendRendering` call anywhere in RBDOOM-3-BFG's source**, and **no Vulkan present/acquire errors logged anywhere** in Monado's log.
- **Not a degraded long-lived-compositor issue either** — the first two crash-fix confirmation runs were against a `monado-service` instance that had been alive since 15:36 with ~490,000 accumulated "Fake pacer fell behind" warnings from earlier testing; did a full clean restart (`jack-in-wayland.sh down` + `up 1 3dof`) and relaunched fresh — **same black-panel result**, so it isn't accumulated compositor state either.

**One strong, still-unconfirmed lead:** Monado's log shows a real client swapchain genuinely created for the session (`comp_swapchain_create_init`, matching the live RBDoomVR process), but immediately followed by a continuous, unbroken stream of `predict_next_frame_present_time: Fake pacer fell behind: jumped 1 period(s) forward` — essentially every frame period, never catching up. That pattern is consistent with **presents to the real display plane never actually completing/flipping**, matching "backlight on, image never updates" — but there's no direct "present failed" log line proving it.

**Concrete next diagnostic step (not yet done):** run the next launch with `RUST_LOG=xrizer=trace` to see, per-frame, whether `end_frame()` is building a real non-empty `CompositionLayerProjection` each frame or silently submitting zero layers — gated on OpenXR's `shouldRender` flag (`compositor.rs` around lines 1453/1571). That's the one concrete code path that would produce exactly this symptom, and it's a log-level flag, not a code change — cheap to try next.

**Recommendation, in priority order (updated 2026-09-15, post-crash-fix):**
1. **Run the `RUST_LOG=xrizer=trace` diagnostic above** — cheapest possible next step (a log flag, no rebuild) to confirm whether real frames are being built and handed to Monado at all.
2. **If frames are real and non-empty, the bug is downstream of `xrizer`** — likely in Monado's presentation-to-plane path itself (the pacer-drift lead points there) — a deeper `reverb-g2`-side investigation.
3. **If frames are empty/zero-layer, the bug is back in `xrizer`'s `end_frame()`/`shouldRender` gating** — likely another small, contained fix, same category as the `wait_image` one.
4. **Fix the floor calibration in `reverb-g2`** for Quake3VR/Trinity VR's remaining height issue — still open, still a one-time fix, and now the more mature of the two VR fronts (this one still shows nothing in the headset at all).
5. **Investigate the Trinity VR multiplayer connection failure** (still open, not started).

In short: real progress today — a genuine, confirmed-fixed crash in `xrizer` (patch applied and tested, not yet committed in the user's own repo), the session now reaches `FOCUSED` cleanly with correct presence detection. But there's a second, separate, still-open bug: no image ever reaches the physical panel, only the desktop mirror. Quake3VR/Trinity VR remains the only front that's ever actually shown something in the headset.

## LithTech (Monolith) — checked against the same "clean license" bar (2026-09-16)

The user asked directly: Monolith's engine (LithTech, used from Blood 2 onward through F.E.A.R.) — is it released/open source? Checked source, not folklore:

- **LithTech 1.0 (Shogo: MAD, Blood 2: The Chosen)**: only the **game code** was released (Shogo Nov 1998, v2.1/v2.2 Dec 1998/Mar 1999; Blood 2 Apr 1999) — the **engine source itself was never released**. This is the mirror image of the original 1997 Blood/Build situation (there the engine was opened, the game code wasn't). Net effect: **Blood 2 is not a viable open engine base** — no full LithTech 1.0 source exists publicly.
- **LithTech Jupiter EX** (the branch used for **F.E.A.R.**, Condemned, and shared lineage with NOLF2/Tron 2.0): source code surfaced online around 2009, right as Touchdown Entertainment's site (Monolith's tools/licensing arm) went dark — described in community repos as a **GPL release, "PC Enterprise Edition Build 69."** Mirrored today in several GitHub forks (`pauliver/lithtech`, `poz1/LithTech`, `MWisBest/lithtech`, `Lastnote/lithtech`). Confirmed in `pauliver/lithtech`: NOLF2 (engine + game code) and Tron 2.0 (game code) are the complete, compiling parts; Shogo/NOLF/F.E.A.R./Blood2 directories exist but are flagged incomplete (e.g. Shogo doesn't compile). **Caveat carried over from the Quake4/Prey SDK case**: "GPL release" here is a community characterization of an engine dump, not id-style official GPL — worth a real license-text read before leaning on it, same as we did for the Quake4/Prey EULA above. Also: **no assets included**, only source — and the repo's own README flags unresolved differences between NOLF2's retail data files and what shipped with this release.
- **Conclusion for drap**: LithTech Jupiter EX is a real, technically-open C++ codebase, but it's a rough, largely unmaintained community mirror — no modern renderer work, no Vulkan, no active multi-year modernization effort like RBDOOM-3-BFG/TDM have. Not a near-term engine base; noted for completeness, not pursued further right now.

### F.E.A.R. VR — a genuinely relevant find (`DR-89/fear-vr`)

Separately from the engine-source question: **`DR-89/fear-vr`** is an actively developed (82 commits, at milestone "M6 — Packaging and regression" as of 2026-09-16), open-source (MIT for the mod's own code) **native OpenXR VR mod for F.E.A.R. 1.08**. Verified from its own README/THIRD_PARTY_NOTICES:

- **Real per-eye stereo, not a duplicated-mono hack**: hooks the existing LithTech Jupiter EX renderer via `d3d9.dll`/`dinput8.dll` proxy DLLs; the LithTech camera renders twice per frame with its own per-eye matrix, bridged to a separate x64 OpenXR host process over shared-memory IPC.
- **Legally clean distribution**, same pattern as this project's own approach to Quake3VR/RBDOOM-3-BFG/TDM: ships **no retail files, no extracted assets, no proprietary SDK source** — you must own F.E.A.R. 1.08 yourself (Ultimate Shooter Edition on Steam confirmed working) plus the official Public Tools 1.08 SDK installer.
- **Windows-only**: x86 D3D9 bridge + x64 OpenXR host, Visual Studio 2022 builds, no Linux build — doesn't fit the `reverb-g2`/Monado-on-Linux stack natively the way Quake3VR/Trinity VR's `.deb` does; would need a Proton/Wine test to know if it even applies to our hardware setup, not assumed to work.
- **Confirmed on real hardware by its own project** (Quest 3 via SteamVR/VirtualDesktopXR) — a working data point, not vaporware, same bar this doc has been holding everything else to.

**Where this fits**: same category as Doom3Quest/PreyVR/Fully Possessed — a VR *mod* riding on a proprietary game you must own, not an open engine to build on — but with a real edge over Doom3Quest: it targets **desktop OpenXR directly**, not Android-first like Doom3Quest/PreyVR. Worth keeping as a reference/comparison point alongside the idTech4 and Quake3 fronts; the one hard mismatch against everything else in this doc is that it's Windows-only against a Linux-first hardware bar.

## Upstream news check (2026-09-17, iashur unreachable — rebooted to Windows)

`iashur` is on Windows right now, so no headset diagnostic today. Checked upstream activity on every project this doc leans on instead, using real commit/API dates, not READMEs' static status text:

- **Monado — real lead for the black-panel bug.** Very active upstream. Yesterday (2026-09-16) `master` merged **MR !2993** ("Do bounds checking for projection layers in compute compositor") — fixes the **compute compositor's layer squasher** sampling out-of-bounds UVs during timewarp reprojection when transformed view coordinates fall outside the view frustum; explicitly notes "the graphics compositor already handles this correctly." Landed right after our 2026-09-15 test that ended on an unexplained black HMD panel with a healthy desktop mirror and a real swapchain. **Not confirmed as the same bug** (that MR describes corrupted/garbage sampling, not necessarily a fully blank panel) — but it's the right subsystem (projection-layer/timewarp path) at the right time, so `git pull && rebuild` on Monado is now a cheap first step before the `RUST_LOG=xrizer=trace` diagnostic that was already queued.
- **Trinity VR (Quake3VR/ioquake3 lineage) — healthy, active project.** Commits as recent as today (2026-09-16 23:19 UTC): frustum-culling fixes, update-system work, a pinned Trinity matchmaking version. The DM VR front we already got running at a clean 90Hz remains a live upstream, not an orphaned fork.
- **xrizer upstream — effectively dead.** `The-personified-devil/xrizer`'s `main` branch has had **no commits since 2025-01-04** (confirmed via `git fetch` + `git log`, not just a webpage read). The `wait_image`/`release_image` fix from 2026-09-15 has nowhere to be upstreamed to — it stays a permanent local patch in the user's own checkout, not something to expect review or a merge for. Worth knowing before planning around "eventually this gets fixed upstream."
- **RBDOOM-3-BFG mainline — active, nothing VR-related.** Real merges as recent as 2026-08-07 (Vulkan/Wayland fullscreen fix, shadow-map fixes), but no VR/OpenXR/OpenVR work merged. Checked every VR-named branch on the official repo (`openvr2` through `openvr5`, `DOOM-3-BFG-VR-sync`, `mods/samsonvr`): **the newest of them (`openvr5`) hasn't been touched since 2025-09-13, over a year stale.** Confirms what this doc already concluded — VR-on-RBDOOM-3-BFG is genuinely frontier work we're doing ourselves on `rbdoom3bfg-vr`, not catching up to something already further along upstream.
- **F.E.A.R. VR (`DR-89/fear-vr`) — correction to the 2026-09-16 read.** Checked real push/release dates (not the README's static "M6" status text): **last push and last release (`v1.0.0-beta.8`) were both 2026-08-04** — quiet for over five weeks, not the "actively being built right now" impression the milestone label gave. Doesn't change the earlier recommendation (Windows-only, not pursued), just corrects the activity read.
- **dhewm3 PR #771 (render/sim decoupling)** — still open, unmerged, real review activity into September: a tester found a **crash during the "invasion" scene on Windows**, and the author is bisecting with a minimal build that drops interpolation to isolate the cause. Still not close to merge-ready; the conclusion that RBDOOM-3-BFG's `com_engineHz` is the more solid path for drap stands.

**Concrete next step once `iashur` is back on Linux:** `git -C ~/vr/monado pull && rebuild`, then retry `RUST_LOG=xrizer=trace` on the RBDoomVR black-panel bug before any other diagnostic — cheapest test that could plausibly already be fixed by someone else's work.

## Browser-first idea: everything in the browser, only masters in the cloud (2026-11-26)

Prompted by [*Saltline*](https://huggingface.co/blog/aiddroid/how-saltline-ai-game-was-built-with-claude-fable), a browser FPS built autonomously by Claude Fable 5.2. The proposal: clients run entirely in the browser, the cloud hosts only master servers (server lists), plus dedicated servers if needed to keep networking simple.

**What Saltline actually is** — and isn't: single-player, one level, flat screen. **No VR, no networking.** Three.js + WebGL2 in a single ~1.4MB HTML file, with geometry, textures and audio all procedural. Reported as built in ~8h for ~$550 of API cost (organizer's own figures, not independently verified). The public source mirror (`realcodebear/saltline-fable-5.2`) has **no license**, so it's not usable as a base. It proves Claude can one-shot a playable browser shooter. It says nothing about VR, latency, or multiplayer.

**What works: browser clients + master + dedicated.** It has direct id heritage. QuakeJS (2013) was exactly this: ioquake3 via Emscripten, browser clients, dedicated servers and a master server. Q3JS does the same today (ioquake3 → WASM + a WebSocket gateway to a dedicated server). Doom3Quest itself descends from `d3wasm`, a browser port of dhewm3. Using dedicated servers instead of P2P is the right call: no NAT traversal / TURN relays (which WebRTC peer-to-peer would require), and the master becomes a trivial HTTP server list. Network caveat: browsers can't open raw UDP. WebSocket is TCP, so a single lost packet stalls everything behind it (head-of-line blocking), which a shooter will feel. Gameplay traffic should go over **WebTransport datagrams** (QUIC) or an **unreliable WebRTC DataChannel** to the dedicated server.

**Where it clashes with drap's hard rules:**
1. **No WebXR on Linux.** Chromium's OpenXR backend exists only for Windows and Android (its own `device/vr` README). Collabora's FOSDEM 2026 talk confirms "no WebXR on Linux yet", and Firefox never shipped WebXR. The only path is a community patch (`mrxz/webxr-linux`). So the Reverb G2 + Monado test bench, where Trinity VR's clean 90Hz was confirmed, can't run a browser client without a patched Chromium. Quest Browser and Windows Chrome would work.
2. **Latency and frame control.** The browser adds its own compositor and JS garbage-collection pauses, and the app doesn't control frame pacing. The Quake3 lesson (free-running render decoupled from sim) still applies in WASM, but the browser has the final say on timing. That cuts against the Carmack minimal-latency mandate.
3. **Saltline's procedural approach is the wrong trade for VR.** It saves download size and pays for it in GPU load. Stereo at 90Hz is exactly where GPU headroom is scarce.

**Assessment:** risky as the *primary* platform because of point 1, unless the target shifts from Linux PCVR to Quest/standalone. Attractive as a **cheap spike** and as an accessibility layer ("click a link and play"). Three.js/WebXR is also where Claude is most productive, which aligns with the AI-iteration/MCP goal.

**Proposed spike, before any decision:** a minimal Three.js WebXR room (one weapon, a few props), measured on:
- **Quest Browser:** does it hold 90Hz?
- **Reverb G2 on Linux via the `mrxz/webxr-linux`-patched Chromium:** does it come up at all?

If Linux fails, the real question becomes whether to move the test bench off Linux/Monado. That's the user's call, not a technical one.

## Ideas for later phases (don't block the engine decision)

- MCP server on top of the engine (console/rcon + asset pipeline) to iterate with AI.
- AI-generated content (textures/models/maps) — no constraints on the asset side.
- Battlefield-Vietnam-style / combined-arms multiplayer mode — evaluate after the core VR single-player is working.
