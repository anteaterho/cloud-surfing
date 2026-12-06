# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Cloud Surfing: real-time volumetric clouds in the browser. The entire app is **one file, `index.html`** (WebGL 2 + Web Audio, no libraries, no build step, no package manager, no tests in the repo). `media/` holds README assets only; nothing in it is loaded by the app. Live demo is served from GitHub Pages (`aureliengmz.github.io/cloud-surfing`).

## Running

Open `index.html` directly in a browser, or serve the folder statically (e.g. `python -m http.server`). Requires WebGL 2 plus `EXT_color_buffer_float` or `EXT_color_buffer_half_float`. Shader compile errors are thrown from `sh()` and show in the browser console.

Useful URL parameters for development and reproducing a frame (`Q` / `qn()` near the top of the main script):
- `?q=high|medium|low` force quality (disables auto); `?hour=`, `?cov=`, `?alt=`, `?x=`, `?z=`, `?yaw=`, `?pitch=`, `?wind=`, `?t=`, `?scale=`
- `?v=<view code>` reproduces a frame from the code shown bottom-left (`x… z… a… y… p… h… c… w… t… <tier> s… WxH`)
- `?shot` deterministic single-frame mode (dt fixed, `preserveDrawingBuffer`, UI hidden, no rAF loop)
- `?gi=0..3` ground (0 procedural, 1–3 NASA crops); `?layers=1` stacked alto-layer clouds (beta); `?map` shows the weather map
- Many shader tuning knobs are read via `qn('name', default)` inside the frame loop (`f0`, `b0`, `mb`, `g0`, …); grep `qn('` to find them.
- `D` key toggles the performance overlay.

## Editing the file safely

`index.html` is ~740 KB but only ~3,400 lines because a few lines are huge base64 blobs. **Never print or read these lines whole**; grep with `cut -c1-200` or read with offsets that skip them:
- line ~9: apple-touch-icon; ~15: inline web-app manifest; ~95: embedded title font; ~213–215: credit badges
- line ~2835: `const GIMG = [...]` — the NASA Blue Marble ground images (~378 KB on one line)

Preferences live in `localStorage` under `clouds.*` (and `cloudAudio*`). A guard script near line 242 wipes all of them once when `clouds.prefsVer` differs from the current value; bump that string when changing default prefs in an incompatible way.

## Architecture (top to bottom of `index.html`)

1. **Head / CSS / DOM** — loading screen, settings popovers (`#ui`, gear `bGear` → `pAll`), HUD, credit, break-reminder card.
2. **`CloudAudio` script (~244–1139)** — self-contained IIFE exposing `window.CloudAudio`. Its header comment documents the public API (`init`, `setMode`, `setMusic`, `setVolumes`, `update({speedKmh, altM, inCloud01, …})`, `state`). `createEngine(ctx, opts)` builds everything: shared decorrelated noise buffer, master chain (HPF → compressor → limiter → soft clip), per-mode "instances" (`makeWind`, `makeWings`, `makePlane`, `makeJet`, storm/thunder) and generative music (`makeMusic`, FDN reverb). All parameter changes go through `setTargetAtTime` to avoid clicks. The renderer only talks to it via `SA.update(...)` each frame.
3. **Renderer script (~1140–3419)**, `'use strict'`, globals shared via `RT`:
   - **GLSL as JS template strings**, composed by concatenation: `HEAD` (version/precision), `CRF`, `NOISE`, `ATMO` (atmosphere/sky), then `FS_*` programs. Clouds exist in **two parallel variants**: `CLOUD_COMMON` / `FS_CLOUD` / `FS_SKIP0` / `FS_SKIPD` (with stacked layers) and `CLOUD_COMMON0` / `FS_CLOUD0` / `FS_SKIP00` / `FS_SKIPD0` (default, no layers). `LAYERS` picks one at load time, and switching it reloads the page. **Cloud shape/lighting changes usually need to be made in both variants.** `FS_CLOUD*` are functions of `STEPS`.
   - **GL helpers** (`sh`, `prog`, `tex2D`, `fbo`, `use`, `bind`, `draw`): every pass is a fullscreen triangle; `prog()` auto-collects uniforms into `P.u`, and `bind()` silently skips samplers the shader doesn't use.
   - **Startup bakes**: 3D noise textures (`bake3D` → `tShape`, `tDetail`, `tDet`), weather map (`FS_WEATHER` → `tWeather`), transmittance and multi-scatter LUTs (`tTrans`, `tMS`), plus the empty-space skip pyramid (`buildSkip(cov)`, rebuilt when coverage changes).
   - **Quality**: `TIERS` (mobile/laptop/desktop rows) interpolated by a continuous level `qv` 0..2.5 via `trAt()`; in Auto mode the frame loop adjusts `qv` from measured frame time. Cloud pass runs in a reduced-resolution buffer (`CW×CH`) sized by a megapixel budget (details below).
   - **Frame loop `step(now)`**, per frame: input/camera (`S` state, `basis()`, `celestial(hour)`) → sky LUT → cloud ray-march (`PCloud`, MRT `fCur`) → temporal reprojection/accumulation (`PTemp`, ping-pong `tHist`) → composite with ground/sky (`PComp`, `FS_COMPOSITE`, image ground behind `#if GIMG`) → bloom down/up chain → auto-exposure meter → `PFinal` tonemap. A 1-pixel async PBO readback of the cloud buffer feeds the "in cloud" value to the audio.
   - **UI/state**: `S` holds position/time/coverage/speed; `PRESETS` are the "Places"; `syncUI()` pushes state to controls; break reminder (`BRK`, `brk*`), first-run invite card, `selfCheck()` / `RT.gcheck()` validate rendering (ground image failure falls back to procedural ground).

## Design rules worth keeping

- **Footprint filtering everywhere.** Every detail source (cloud erosion octaves, `baseShape` mip, ground fbm `gN`, rivers, trees, water slopes) is sampled at the mip of its own scale relative to the pixel footprint, and a detail that falls below a few pixels is replaced by its **mean**, not cut off. This keeps the silhouette stable and is why quality/resolution changes don't pop. New detail should follow the same pattern (`uSO` "on-screen size rule", `gPx`/`gPxW`/`fp`).
- **The close range (< ~2–3.5 km, `nearK` / `gNear`) is the reference look** and is deliberately left unchanged by the far-range code paths; far-range tweaks blend in by distance.
- Code comments record why things changed (artifacts such as "popcorn", "halftone dots", "brown/khaki flanks", "dashed rivers", "concentric ripple rings"). Read the comment before reverting a constant; many values were measured or tuned against user feedback.

## Cloud ray-march (`CLOUD_COMMON0` ~1926, `FS_CLOUD0` ~2162)

- **Layers**: low cloud `BASE` 1400 m – `TOP` 9400 m, cirrus `HI0` 10400 – `HI1` 11300 m; spherical earth `RGM` 6360 km, ray segments from `shell()`. Weather map tiles every 120 km (`WS`); channels: r = deck coverage, g = tower field, b = mid-scale cells, a = cirrus.
- **Density = coverage → shape → erosion**: `lowC`/`lowCw` (deck vs tower, `max` of both; `TW` block adds a height-varying offset lobe copy so towers aren't cylinders) → `baseShape` (two `uShape` scales, contrast re-expanded at high mip) → `conn()` (removes unsupported tower islands) → `erode()` (Worley octaves near, `uDet` fractal field far). `densF` = full density, `densL` = cheap density for light taps.
- **Stepping**: step size from pixel footprint (`uPxA`, `uSt`); empty space skipped by the max-pooled skip pyramid (`skipLeap`, cells 937.5 m·2^m) and by a gradient-bounded margin step; surface located by bisection (up to 8 halvings); after the iteration budget (`uTi.x`) up to 48 coarse steps, cirrus has its own 40. Far rays stop early with a distance-dependent transmittance cut-off (`uCut`).
- **Lighting**: ≤ 6 sun taps (eroded density on the first two near), 4-octave multi-scatter approximation (`MSA`) with dual-HG phase, plus diffusion terms (`uJ[0]`, `uMD`) so shaded sides never go black; ambient = sky LUT × column visibility × crease probe + deck bounce. Uniform arrays `uK[12]` / `uJ[8]` come from `KK` / `JJ` (overridable via `?k0..k11`, `?j0..j7`).
- **Outputs (MRT)**: `oCol = (scattered radiance, transmittance)`, `oDep` = transmittance-weighted depth in km (used for reprojection and by the audio readback). `#ifdef PROBE` swaps the output for counters (iterations, texture fetches counted by `CNT(n)`, dense samples, first dense distance).
- **Profiling**: `await RT.probe()` (browser console) compiles the PROBE variant on first use, runs one full non-interleaved march of the current view next frame and returns per-pixel stats (iterations/fetches/dense mean·p50·p95·max, share of pixels at the iteration budget, fetches per pixel with/without cloud). In `?shot` mode it resolves on the next `step()` call. The cloud-pass uniforms live in `cloudU(P)` inside `step()` so the probe program gets identical inputs; set new cloud uniforms there. Keep `CNT(n)` next to any new texture fetch in the cloud code. Frame-time comparisons in headless Chrome vary ±3 fps run to run; fetch counts don't.
- **`FS_TEMPORAL`**: edge-aware 3×3 filter of the current sample, reprojection by that depth, Catmull-Rom history clamped to mean ± 1.6σ.
- **Interleaved march (`CI`, on by default, `?ci=0` off, always off in `?shot`)**: the march buffer `fCur` is a quarter of the cloud buffer (`QW×QH`); each frame marches one pixel of every 2×2 block (`QSUB[frame & 3]`, uniforms `uQI`/`uQS` in the cloud shaders and `FS_TEMPORAL`). The temporal pass runs at full `CW×CH`: fresh pixels blend as before, the other three keep their reprojected history clamped to the upsampled neighbourhood. ~3× faster cloud pass. Code that reads `fCur` (sound readback, `selfCheck`) must use `QW/QH`, not `CW/CH`.

## Composite and post (`FS_COMPOSITE` ~2439, `FS_FINAL` ~2749)

- Runs at full canvas resolution; the cloud buffer is upsampled with Catmull-Rom clamped to the 2×2 texel range, then `col = col*T + cloud`.
- **Image ground (`#if GIMG`)**: the NASA crop is only a *guide* (always ≥ 1.5 mips blurred: land/sea, biome colour, mountain mask). All visible detail is procedural: ridged fbm relief, rivers along isolines of a 25 km field, lakes, forests, rock/snow by elevation and slope, relief shadows at low sun, GGX water. Cloud shadows on the ground via `gShadow`/`colShadow`. `?gi=0` (or image failure) uses the simpler procedural ground in the `#else` branch.
- Sky side: sun disk, moon (maria layout, aureole), stars; sun/moon glow is occluded by reading cloud transmittance at the sun's screen position.
- Post: `FS_DOWN`/`FS_UP` bloom → `FS_METER` (log-average luminance + brightest region) → `FS_FINAL`: exposure `.33/avg^.8` with highlight-preserving cap at high sun (`uHL`), white balance, vignette, ACES blended 60/40 with a hue-preserving variant, night blue shift, gamma, grain.

## Quality control (`TIERS` ~2877, controller in `step()` ~3310)

- `trAt(qv)` interpolates `it` (64/96/128 iterations), `st`, `fb`, `e`, `lf`, `nt` between the mobile/laptop/desktop rows; `qv` 2..2.5 only raises the cloud-buffer budget `budAt(qv)` (0.15 / 0.35 / 0.6 MP, up to 1.0).
- `resize()`: canvas capped at 2.1 MP (`?maxmp`); cloud buffer scale = √(budget / canvas pixels) in 5 % steps, so cloud cost is independent of window size (`?scale` fixes it).
- **Start-up pick (`qPick`)**: the last 16 warm-up frames run at High and their median interval measures the GPU. ≤ 28 ms (`?qtgt=`) → stays High (fixed); slower → switches to Auto at the level whose cloud-pixel count fits the target (cost ≈ proportional to cloud pixels). Skipped with `?q`, `?qv`, `?scale`, `?shot`, `?autopick=0`, an fps cap, or once the user picks a level (`qUser`). Result in `RT.qpick`.
- Auto targets 30–40 fps: at most one change per 4 s; down −0.12 (−0.3 below 20 fps) after 2 slow windows (> 34 ms), up +0.08 after 3 fast windows (< 22 ms); a failed level is not retried for 60 s; desktop floor `qFloor` = 0.5 unless still < 20 fps there. Disabled during the 48-frame warm-up and in `?shot` / `?scale`.

## Audio engine details (`CloudAudio`)

- One 23.4 s noise buffer shared by all noise layers (random offset, rate drift via OU process → no audible loop). `nrm(target, bw)` sets gains so each filtered layer hits a target RMS. Every change goes through `setTargetAtTime`; per-event envelopes use `setValueCurveAtTime`.
- `update()` smooths inputs and runs a ~30 Hz control tick; `derive()` maps flight state to `D` (`rho` air density, `loud`, `fscale`, `strato`, `gam` climb, `panOff` turn, `night`, `cloud`). In-cloud muffling is the fx-bus lowpass 18 kHz → 1.3 kHz.
- The renderer's `inCloud` (~3373) = (1 − T) × proximity (depth < ~350 m) of the centre pixel, read back asynchronously (PBO + `fenceSync`).
- `makeAir` (11 noise layers) is shared by every mode; `SCENES` (Glider, Fast wind, Night calm, Propeller plane, Airliner, Fighter jet) are modes plus `ch` layer multipliers. `wings` is hidden (`setMode('wings')` only). Storm and thunder are independent of the scene.
- Music: random root, Markov chord walk (`NEXT`), pads + breath + pentatonic bell phrases, 16-line FDN reverb (8 on touch devices); the break chime reuses `makeMusic().phrase`.
- `createEngine(ctx, opts)` also works with an `OfflineAudioContext` (`seed`, `lite`, `destination`, `level()`/`bands()`); the offline tests mentioned in comments are not in this repo.
