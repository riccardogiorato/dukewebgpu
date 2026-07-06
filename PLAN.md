# dukewebgpu — Porting Raze (Duke Nukem 3D / Build Engine) to WebGPU + WebAssembly

> **What this is:** A research project to port [Raze](https://github.com/ZDoom/Raze) (the modern Build-Engine port: Duke Nukem 3D, Blood, Shadow Warrior, etc.) so it runs **natively in the browser** via **WebGPU + WebAssembly** — no DOSBox emulation.
>
> **Who executes this plan:** an AI agent using **Computer Use** + a Together code model (e.g. **Kimi-K2.7-Code**). Each phase has a hard verification gate; do **not** move to the next phase until the current one's Definition of Done is met and committed.

---

## North-star UX (the goal)

```
git clone …/dukewebgpu.git && cd dukewebgpu
bun run dev
```

→ builds (or reuses) the WASM module, starts a local dev server, **opens the browser**, downloads/inlines the shareware game data, and drops you into **Duke Nukem 3D running on WebGPU**. You can move (WASD + mouse), look around, fire, hear audio, and enemies react. That is the acceptance bar.

For **development** we bundle (or fetch) the **freely-redistributable Duke Nukem 3D shareware** `DUKE3D.GRP`, so `bun run dev` needs **zero user setup**. Users who own the full game can drop their own `DUKE3D.GRP` in for the full experience. Proper deployment/packaging is a later concern — this phase is "make it run."

---

## Architecture cheat-sheet (read this before touching code)

These are verified facts about the repo (Raze `master`, commit `76fe82f5e`).

### The render-backend abstraction is the whole game
Raze inherits GZDoom's multi-backend design. `source/common/rendering/` contains:

```
hwrenderer/   ← SHARED, backend-agnostic renderer (lights, level mesh, sky, sprites, post-fx, 2D HUD).
                 REUSES UNCHANGED. This is ~80% of the renderer.
gl/           ← OpenGL backend        (don't port)
gles/         ← OpenGL ES backend     (closest to WebGL2 — our Phase-1 stepping stone)
vulkan/       ← Vulkan backend       (OUR SKELETON — copy & adapt to WebGPU)
```

- Abstract interface: `source/common/rendering/v_video.h` → `class DFrameBuffer { virtual FRenderState* RenderState() … }`
- Backend contract: a subclass of `SystemBaseFrameBuffer` overriding `Update()`, `BeginFrame()`, `PrecacheMaterial()`, `UpdatePalette()`, `SetTextureFilterMode()`, `PostProcessScene()`, `AmbientOccludeScene()`, `InitLightmap()`, etc. (see `vulkan/system/vk_renderdevice.h`)
- Backend-neutral state enums in `source/common/rendering/hwrenderer/data/hw_renderstate.h` (`ECull`, `EDepthFunc`, `EDrawType`, `EClearTarget`, `EAlphaFunc`, `EStencilOp`…). Your WebGPU backend translates these to `wgpu` calls.

### Where the backend is selected
`source/common/platform/posix/sdl/sdlglvideo.cpp`, `SDLVideo::CreateFrameBuffer()` (≈ line 382–409):

```cpp
#ifdef HAVE_VULKAN
    fb = new VulkanRenderDevice(nullptr, vid_fullscreen, surface);
#endif
```

Our WebGPU port adds the parallel branch:

```cpp
#ifdef HAVE_WEBGPU
    fb = new WebGPURenderDevice(...);
#endif
```

### Vulkan backend = line-by-line porting template
`source/common/rendering/vulkan/` has 20 files in 4 subfolders. Map them to WebGPU 1:1:

| Vulkan file | WebGPU target | Notes |
|---|---|---|
| `system/vk_renderdevice.{h,cpp}` | `system/wgpu_renderdevice.{h,cpp}` | `VulkanRenderDevice` → `WebGPURenderDevice`. The big one. |
| `system/vk_commandbuffer.{h,cpp}` | `system/wgpu_commandbuffer.{h,cpp}` | WebGPU command encoders ≈ Vulkan command buffers. |
| `system/vk_buffer.{h,cpp}` / `vk_hwbuffer.{h,cpp}` | `system/wgpu_buffer.*` / `wgpu_hwbuffer.*` | Buffer + uniform/stream buffers. |
| `textures/vk_hwtexture.{h,cpp}` | `textures/wgpu_hwtexture.{h,cpp}` | Texture creation/upload. |
| `textures/vk_samplers.{h,cpp}` | `textures/wgpu_samplers.{h,cpp}` | Samplers map almost identically. |
| `textures/vk_framebuffer.{h,cpp}` / `vk_renderbuffers.*` | `textures/wgpu_framebuffer.*` / `wgpu_renderbuffers.*` | Render targets. |
| `textures/vk_imagetransition.*` | `textures/wgpu_imagetransition.*` | WebGPU does barriers implicitly on copy; thin stub initially. |
| `renderer/vk_renderpass.{h,cpp}` | `renderer/wgpu_renderpass.{h,cpp}` | Render passes / pipelines. |
| `renderer/vk_renderstate.{h,cpp}` | `renderer/wgpu_renderstate.{h,cpp}` | Translates `FRenderState` → WebGPU pipeline/draw. |
| `renderer/vk_descriptorset.{h,cpp}` | `renderer/wgpu_bindgroup.{h,cpp}` | Vulkan descriptor set ≈ WebGPU bind group. |
| `renderer/vk_streambuffer.{h,cpp}` | `renderer/wgpu_streambuffer.{h,cpp}` | Streaming uniform/vertex data. |
| `renderer/vk_postprocess.*` / `vk_pprenderstate.*` | `renderer/wgpu_postprocess.*` | Post-processing chain. |
| `shaders/vk_shader.{h,cpp}` / `vk_ppshader.*` | `shaders/wgpu_shader.{h,cpp}` | Shader compilation — see Shader strategy. |
| `renderer/vk_raytrace.*` | — | Skip / stub for v1 (WebGPU ray-tracing not widely available). |

**Why this works:** WebGPU's API shape (explicit command recording, render passes, pipelines, bind groups, samplers, barriers) is the same family as Vulkan/Metal/D3D12. `vk_*` calls translate to `wgpu_*` calls with the same structure.

### Shader strategy
Raze's Vulkan path already compiles **GLSL → SPIR-V** via bundled glslang. For WebGPU (WGSL) two viable paths — pick **A** first:

- **A (fast path):** Convert Raze's GLSL shaders to **WGSL** offline/preprocess, ship `.wgsl` files. Simplest to debug.
- **B (later):** Runtime **SPIR-V → WGSL** via SPIRV-Cross/Tint (Emscripten can invoke Tint). Keeps the existing glslang→SPIR-V pipeline.

### Dependencies (from `vcpkg.json`)
bzip2, libvpx, openal-soft (optional, `NO_OPENAL`), GTK3 (Linux-only). Bundled: ZVulkan, ZWidget, ZMusic. On web, GTK/Cocoa are excluded; SDL is provided by Emscripten's SDL2 port.

### macOS runtime paths
Config/data dir: `/Library/Application Support/…` (see `source/common/platform/posix/osx/i_specialpaths.mm`). For dev builds we override with `-datadir` / a local working folder.

---

## Legal & asset policy

- **Engine code:** GPL v2 (DN3D source released by 3D Realms 2003; Raze non-Build code GPL v2). Keep the fork GPL.
- **Game data is NOT open source.** The full `DUKE3D.GRP` is © 3D Realms. Users must supply it for the full game.
- **Shareware `DUKE3D.GRP` (Episode 1, ~12 MB) IS freely redistributable.** For this research project we bundle/fetch the shareware GRP for the `bun run dev` experience so it "just works" with zero setup. Document clearly that full-game assets are user-supplied. Never commit a full retail GRP.

---

# Phase 0 — Verify native macOS build & run  *(gate before any web work)*

**Goal:** prove the fork compiles and runs Duke on macOS via the Vulkan backend. This validates the toolchain and the renderer before we add a backend.

### 0.1 Toolchain
```bash
xcode-select --install                 # Xcode Command Line Tools
brew install cmake ninja sdl2 bzip2 libvpx openal-soft zlib
# (optional, reproducible) vcpkg bootstrap matching vcpkg.json builtin-baseline
```

### 0.2 Configure + build (Vulkan backend, no GLES to reduce deps)
```bash
cd /Users/riccardogiorato/Desktop/github/dukewebgpu
cmake -B build -S . -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DHAVE_VULKAN=ON -DHAVE_GLES2=OFF \
  -DNO_OPENAL=OFF
cmake --build build -j
```
Note the actual binary name emitted (likely `build/raze` or `build/Raze`); record it below once known.

### 0.3 Get shareware data + run
```bash
# Duke Nukem 3D shareware v1.3 — freely redistributable
# Place DUKE3D.GRP + DUKE.RTS into a working dir:
mkdir -p ~/duke3d-data && cp /path/to/DUKE3D.GRP ~/duke3d-data/
./build/raze -datadir ~/duke3d-data -configdir ~/duke3d-data
```

### 0.4 Definition of Done (Phase 0) — verify with Computer Use
- [ ] `cmake --build` completes with **zero errors** (warnings OK).
- [ ] Binary launches the **Raze launcher / game selection** window (screenshot).
- [ ] Duke Nukem 3D is selectable.
- [ ] A level **loads and renders** (screenshot of Hollywood Holocaust or shareware E1L1).
- [ ] **WASD moves, mouse looks, left-click fires** the pistol; weapon sprite + muzzle flash visible.
- [ ] Audio plays (music + SFX).
- [ ] No crash for ≥ 60 s of play.
- [ ] **Commit:** `git commit -m "Phase 0: verified native macOS Vulkan build + run"` (record binary name + exact CMake flags below).

> If `master` is mid-refactor and won't build, pin to the last known-good commit (or `1.11.x-work`) temporarily, note the SHA here, and revisit `master` once green.

---

# Phase 1 — Emscripten/WASM scaffold, boot to menu via WebGL2  *(gate before WebGPU)*

**Goal:** get Raze compiling to **WebAssembly** and booting to the **menu** in a browser using the existing **GLES backend → WebGL2**. This proves the WASM toolchain and platform layer *before* we write a single line of WebGPU code. (WebGPU is a separate backend; we de-risk WASM first.)

### 1.1 Install Emscripten
```bash
git clone https://github.com/emscripten-core/emsdk.git ~/emsdk
~/emsdk/emsdk install latest && ~/emsdk/emsdk activate latest
source ~/emsdk/emsdk_env.sh   # every shell that builds
emcc --version
```

### 1.2 Create an Emscripten platform + CMake toolchain
- New file `cmake/emscripten.cmake` — sets `CMAKE_SYSTEM_NAME=Emscripten`, the compiler to `emcc/em++`, and Web-friendly options.
- Add a `source/common/platform/emscripten/` platform layer (or reuse `posix/sdl/` with Emscripten's SDL2 port). Emscripten provides SDL2 via `-sUSE_SDL=2`. **Exclude Cocoa** entirely on web.
- New `source/CMakeLists` branch: `if(EMSCRIPTEN) … HAVE_VULKAN=OFF, HAVE_GLES2=ON, HAVE_WEBGPU=OFF, NO_GTK, dynamic main loop`.
- **Main loop:** Emscripten requires the loop driven by `emscripten_set_main_loop` (no blocking `while`). Wire `i_main.cpp` to call it.

### 1.3 File system / assets on web
- **Dev:** preload the shareware `DUKE3D.GRP` via `--preload-file` into **MEMFS** (fast, zero fetch). `--preload-file ~/duke3d-data/DUKE3D.GRP@/duke3d-data/`.
- **Later:** runtime fetch + **IDBFS** persistence so full-game GRPs work without rebuild.

### 1.4 Build
```bash
emcmake cmake -B build-wasm -S . -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DHAVE_VULKAN=OFF -DHAVE_GLES2=ON -DHAVE_WEBGPU=OFF \
  -DNO_GTK=ON -DNO_OPENAL=ON
emcmake cmake --build build-wasm -j
# produces build-wasm/raze.html / raze.js / raze.wasm
```

### 1.5 Serve + smoke test
```bash
bunx serve build-wasm -l 8080   # or a tiny bun script
# open http://localhost:8080/raze.html
```

### 1.6 Definition of Done (Phase 1) — verify with Computer Use
- [ ] WASM build compiles (log the final binary size).
- [ ] `raze.html` loads in Chrome with **no red console errors** (only expected WebGL2/WebGPU-availability warnings).
- [ ] **Raze launcher/menu renders** in the canvas (screenshot).
- [ ] Duke Nukem 3D selectable; **a level loads** and is visible (WebGL2 path).
- [ ] **Commit:** `Phase 1: WASM build boots to menu via GLES/WebGL2`.

> GLES→WebGL2 is the de-risking milestone, not the destination. If it works, WASM+platform are sound and Phase 2 is "swap the backend."

---

# Phase 2 — WebGPU render backend  *(the core contribution)*

**Goal:** add `source/common/rendering/webgpu/` implementing the same `SystemBaseFrameBuffer` contract as `vulkan/`, and switch the running game from WebGL2 to **WebGPU**.

### 2.1 Wire it up
- CMake: add `option(HAVE_WEBGPU "Enable WebGPU support" ON)`. Add `-DHAVE_WEBGPU` define + the new source files (only under `EMSCRIPTEN`, or guard with the define).
- In `sdlglvideo.cpp` `CreateFrameBuffer()`, add the `#ifdef HAVE_WEBGPU → new WebGPURenderDevice(...)` branch (mirror the Vulkan branch at line ~409).
- Request the WebGPU device from Emscripten: `-sUSE_WEBGPU=1`, include `<webgpu/webgpu.h>`. (Emscripten maps these C calls to `navigator.gpu` in the browser — no Dawn needed at runtime.)

### 2.2 Port the backend (in this dependency order — stop & verify at each)
1. **Device + surface + swapchain** — `wgpu_renderdevice.{h,cpp}` (init from `wgpu::Instance/Adapter/Device/Surface`). Verify: clear screen to a solid color in-browser.
2. **Buffers** — `wgpu_buffer.*`, `wgpu_hwbuffer.*`, `wgpu_streambuffer.*`. Verify: upload a vertex buffer, draw a hardcoded triangle.
3. **Textures + samplers** — `wgpu_hwtexture.*`, `wgpu_samplers.*`, `wgpu_framebuffer.*`, `wgpu_renderbuffers.*`. Verify: a Duke texture (wall art) renders on a quad.
4. **Render pass + pipeline + render state** — `wgpu_renderpass.*`, `wgpu_renderstate.*`, `wgpu_bindgroup.*`. Verify: a full sector/wall draws.
5. **Shaders** — `wgpu_shader.*`, `wgpu_postprocess.*`. Start with hand-converted **WGSL** of Raze's key GLSL shaders (see Shader strategy A).
6. **Post-processing chain** — bloom/tonemap/palette pass.
7. **Skip `vk_raytrace.*`** for v1 (stub it).

### 2.3 Switch the active backend
- Build with `HAVE_WEBGPU=ON, HAVE_GLES2=OFF`. The game now runs the WebGPU backend end-to-end.

### 2.4 Definition of Done (Phase 2) — verify with Computer Use
- [ ] Chrome console shows **WebGPU adapter/device acquired** (log `navigator.gpu`).
- [ ] Game renders the **3D view** via WebGPU (not WebGL2) — confirm via `about:gpu` / a visible `wgpu` draw + a `console.log` on device init.
- [ ] World, sprites, sky, and HUD all visible.
- [ ] **Commit per sub-step** (2.2.1 … 2.2.6); final `Phase 2: WebGPU backend renders the game`.

---

# Phase 3 — The `bun run dev` wrapper + asset pipeline

**Goal:** the north-star UX. One command, opens browser, works with bundled shareware data.

### 3.1 Repo layout
```
dukewebgpu/
  web/
    package.json        # bun scripts: dev, build, build:wasm
    dev-server.ts       # bun dev server (serves /, opens browser)
    index.html          # canvas + loader UI + progress bar
    bootstrap.ts        # fetch/mount GRP into Emscripten FS, init WebGPU, run raze.js
    assets/
      DUKE3D.GRP        # shareware (committed; ~12MB) — OR fetched on first run
  build-wasm/           # emscripten output (gitignored)
```

### 3.2 Asset handling (dev-first)
- **Option A (simplest, recommended):** commit the shareware `DUKE3D.GRP` into `web/assets/`; `bootstrap.ts` fetches it, writes it into Emscripten **IDBFS**, and boots. `bun run dev` → ready to play, zero external downloads.
- **Option B (smaller repo):** first-run fetch from a pinned shareware mirror, cache in IDBFS. Document the URL.
- Full-game path: user drops their `DUKE3D.GRP` into `web/assets/` (or via an upload UI) → same pipeline.

### 3.3 Scripts
```jsonc
// web/package.json
"scripts": {
  "build:wasm": "cd .. && ./web/scripts/build-wasm.sh",
  "dev": "bun run build:wasm && bun run dev-server.ts",
  "dev:fast": "bun run dev-server.ts"   // reuse existing build-wasm/
}
```
- `dev-server.ts`: static-serve `../build-wasm` + `web/`, open `http://localhost:5173` in the default browser automatically (`open` on macOS).
- `bootstrap.ts`: WebGPU capability check (friendly error if unavailable), fetch GRP, `Module({…})` init, hand the `<canvas>` to Emscripten's WebGPU surface.

### 3.4 Definition of Done (Phase 3)
- [ ] Fresh `git clone && bun install && bun run dev` works from a clean checkout (WASM already built or built by the script).
- [ ] A browser tab opens **automatically**.
- [ ] A progress indicator shows GRP loading, then the game starts.
- [ ] **No terminal hand-holding required** — that's the bar.
- [ ] `Phase 3: bun run dev one-command experience`.

---

# Phase 4 — Browser verification matrix  *(the "is it actually a game" checklist)*

This is the acceptance bar the user cares about: **it must feel like a playable game, not a tech demo.** Run this as a **Computer Use automation + manual human check**. Each row: launch Chrome → `http://localhost:5173` → perform → screenshot → pass/fail.

| # | Capability | How to verify | Pass criterion |
|---|---|---|---|
| 1 | Boot | `bun run dev` → tab opens | Menu appears, no console errors |
| 2 | Menu nav | Arrow keys / mouse in launcher | All options reachable |
| 3 | Game load | Start Duke → select episode/level | Level geometry renders (WebGPU) |
| 4 | Movement | **W A S D** | Player translates through level; sectors update |
| 5 | Mouse look | Move mouse (pointer-lock) | View rotates; freelook works |
| 6 | Fire | **Left-click / Ctrl** | Pistol/weapon fires; muzzle flash + sound; ammo decrements |
| 7 | Weapon switch | **1–0 / wheel** | Weapon sprite swaps; shotgun etc. |
| 8 | Enemy reaction | Shoot an enemy | Sprite reacts/dies; blood/death anim |
| 9 | Audio | Music + SFX during play | Both audible; volume cvars work |
| 10 | Interaction | **E / open** on a door | Doors/elevators/switches work |
| 11 | Performance | On-screen FPS / `vid_fps` | ≥ ~30 FPS on a 2020-era Mac (M-series: 60) |
| 12 | Stability | Play 60 s uninterrupted | No crash, no tab hang, no GPU-device-lost |
| 13 | Asset fallback | Remove shareware GRP, drop full GRP | Full game runs |
| 14 | WebGL2-free | Disable WebGL2 in browser flags | Game still runs (pure WebGPU) |

- **Automatable with Computer Use:** 1, 2, 3, 11 (read FPS), 12 (timed), 14 (flag toggle + re-run).
- **Needs a human (subjective "feel"):** 4–10, 13. The agent performs them and screenshots; a human signs off.
- Produce a `web/VERIFICATION.md` with the screenshot of each row + pass/fail + date + agent/model used.

### Phase 4 Definition of Done
- [ ] All 14 rows pass.
- [ ] A short screen recording / GIF of gameplay (move + fire) committed to `web/`.
- [ ] `Phase 4: gameplay verified in-browser (WebGPU)`.

---

# Phase 5 — Polish & "deploy later" notes (not blocking)

- README with build/run instructions + screenshots + the verification GIF.
- Package the WASM build as static assets for any static host (GitHub Pages, Cloudflare Pages). Note: WebGPU + WASM + cross-origin needs correct COOP/COEP headers for threads if you later enable `-sUSE_PTHREADS`.
- Optional: Basis Universal / KTX2 texture compression for faster GRP streaming; IDBFS persistence; full multiplayer (Raze supports netplay) — out of scope for v1.
- Keep tracking `upstream/master`: `git fetch upstream && git rebase upstream/master` on the `webgpu-backend` branch periodically.

---

# AI-agent execution protocol (for the Computer Use + Kimi-K2.7-Code agent)

1. **Work on branch `webgpu-backend`** off `master`. Keep `master` a clean mirror of upstream for easy merges.
2. **One phase at a time.** Do not start Phase N+1 until Phase N's Definition of Done passes and is committed.
3. **Commit granularly** within phases (especially Phase 2's sub-steps). Each commit runnable/incremental.
4. **Screenshot every verification gate** and store under `web/verification/phaseN/`. Verification is not optional — it's the deliverable.
5. **Use Computer Use** for the macOS native run (Phase 0), for launching Chrome against the dev server (Phases 1, 2, 3), and for the automated rows of the Phase-4 matrix.
6. **Record environment facts** here as you discover them: the exact binary name, the exact CMake flags that worked, the Emscripten version, Chrome version, GPU. Future-you (and the next agent) will need them.
7. **Never commit retail game data.** Shareware GRP only.
8. **When blocked** on a phase > 1 day, stop, write a short "BLOCKER" note in this file with what failed + the last good commit, and surface it to the user rather than thrashing.

---

## Status log (fill in as you go)

| Phase | Status | Branch/commit | Notes |
|---|---|---|---|
| 0 — native macOS | ⬜ not started | — | |
| 1 — WASM/WebGL2 menu | ⬜ not started | — | |
| 2 — WebGPU backend | ⬜ not started | — | |
| 3 — `bun run dev` | ⬜ not started | — | |
| 4 — browser verification | ⬜ not started | — | |
| 5 — polish | ⬜ not started | — | |

## Environment facts (record as discovered)
- Machine: Apple **arm64**, macOS **26.5.1** (Build 25F80)
- Toolchain present: **CMake 4.3.4**, **Ninja 1.13.2**, **Homebrew** (at `/opt/homebrew`), **git**, **Xcode CLT** at `/Library/Developer/CommandLineTools`
- Native binary name: _TBD_ (Phase 0 will reveal — likely `build/raze` or `build/Raze`)
- Working CMake flags (macOS): _TBD_
- Emscripten version: _TBD_
- Chrome version: _TBD_
- GPU: _TBD_
