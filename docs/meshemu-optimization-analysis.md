# Mesh-shader emulation and PascalVODKA performance — analysis

**Branch:** `cursor/meshemu-analysis` (based on `cursor/upstream-v075-merge-2834`)  
**Scope:** Analysis only — no runtime changes in this branch.  
**AI assistance:** Cursor Cloud Agent · Grok · codebase read-through and this document.

Legend: **Verified** = directly supported by source or shipped third-party docs in-tree. **Hypothesis** = plausible from architecture but not measured on hardware in this environment.

---

## 1. How mesh emulation works end-to-end

### 1.1 Two layers: meshemu proxy (`d3d12.dll`) and VODKA (`larp-gpu`)

| Layer | Role | Verified location |
|--------|------|-------------------|
| **meshemu proxy** | Intercepts D3D12; spoofs mesh-shader tier; converts mesh shaders offline; translates each `DispatchMesh` / indirect mesh into GPU work | `third-party/meshemu/meshemu/README.md`; binary at `third-party/meshemu/d3d12.dll` |
| **VODKA / PascalVODKA** | Translates console command lists; records real D3D12 on the proxied device; adds corner-batch path for indirect mesh | `crates/larp-gpu/src/meshemu.rs`, `draw.rs`, `list.rs` |

**Verified:** The proxy loads before the layer (`meshemu.rs` module docs): Windows searches the exe directory first, so `d3d12.dll` beside `vodka.exe` wraps the system/Agility runtime and preserves Agility exports.

**Verified:** Without the proxy, `host.rs` / `pipeline/host.rs` refuse mesh pipelines when `mesh_shader_support()` is false — the world does not draw.

With the proxy, `CheckFeatureSupport` reports mesh tier ≥ 1 and SM 6.6 (**Hypothesis:** same spoof path as FF7 Rebirth patch README; not re-disassembled here).

### 1.2 Offline / precache conversion (`meshemu-conv.exe`)

**Verified** (`third-party/meshemu/meshemu/README.md`, CHANGELOG):

- **Fast path (majority):** DXIL rewrite so the mesh shader runs as a **vertex shader**; a small **compute** variant writes **triangle indices** only.
- **Precache:** On first launch / game update, mesh shaders are read from the title pak and converted in parallel (`meshemu\precache`; ~3,344 shaders cited upstream).
- **Per-pipeline path:** Shaders with groupshared, per-primitive outputs, or certain MS/PS pairs convert when the game first creates the pipeline.
- **Pascal / no native fp16:** Rewrites 16-bit typed-buffer loads to 32-bit (`meshemu-conv --lower16`); separate `precache\lower16` on such GPUs.
- **Cache:** `meshemu\cache` / `*.cs10/.vs10/.meta10` format.
- **Tooling:** Rust `meshemu-conv.exe` + `dxcompiler.dll` (no Python at runtime). Reference: `convert.py` in upstream repo (not vendored as source here).

**Verified:** Packaged paths — `tools\meshemu-conv.exe` and `meshemu\tools\` (`CHANGELOG.md`, `check-install.ps1`).

### 1.3 Runtime draw translation (proxy — design from shipped README)

**Verified** (meshemu README “How it works”, not C++ source in this tree):

Each emulated mesh draw is normally:

1. **Compute “index” pass** — writes index buffer (using converted CS).
2. **Barrier** — UAV → index/input sync.
3. **Indexed draw** — VS is the converted mesh-as-vertex program; root arguments replayed for CS then draw.

Oversized `DispatchMesh` may be **split** into multiple such triplets. `ExecuteIndirect` mesh draws stay **clamped** when group count is only known on GPU.

**Verified** (`meshemu.rs` lines 10–13): Comments state **three serially dependent steps per mesh draw, thousands per frame** — aligns with README, not independently profiled here.

**Verified:** Optional **`meshemu\profile.txt`** enables GPU timings in `meshemu.log` (meshemu README).

**Verified:** Async PSO build after pack commit `00422be9` — conversion/build on **builder thread**, draws dropped until ready; `meshemu\sync-build.txt` restores synchronous behavior (`third-party/meshemu/README.md`, `CHANGELOG.md`).

### 1.4 “Corner” fast path (proxy + VODKA)

For many pipelines the proxy exposes **`MeshemuCorner(pso) → vertex count`**. If non-zero, the mesh dispatch can become **`DrawInstanced(vertices, groups)`** in one step instead of three (**Verified:** `meshemu.rs` `corner()`, `corner.txt` contains `on`).

**Direct** `DispatchMesh`: proxy handles conversion when corner does not apply (**Verified:** `dispatch_mesh` in `draw.rs` calls `list7.DispatchMesh` after VODKA setup).

**Indirect** mesh (`ExecuteIndirect`, single record, no count buffer): proxy cannot infer group count on CPU. **VODKA `Batch`** (`meshemu.rs`):

- Up to **256 jobs** per pass (`JOBS`).
- On batch **open**: records a **compute pass** (embedded HLSL `SOURCE`, `cs_5_1`) that reads indirect args from up to **4** recent GPU copies of arg buffers, writes **draw** indirect records (16-byte `SLOT`) into list scratch.
- **`barriers::clamp_after`** — buffer-scoped barrier (`Wait::ClampAfter`), not a full pipeline flush (**Verified:** `barriers.rs`).
- Corner draws use **draw** command signature while **mesh pipeline remains bound** — patch supplies corner PSO internally (**Verified:** `draw.rs` ~11279–11300).

**Batch lifetime:** Closed when the title may write indirect args or on barriers/copies/dispatches (`corner_ends` in `list.rs`, `corner_close` / `corner_close_if_stores` in `draw.rs`). Stores from bound shaders end the batch.

**Env:** `LARP_MESH_CORNER=0` disables corner path (**Verified:** `meshemu.rs` `ask()`).

### 1.5 VODKA command-list path (what runs on the render thread)

**Verified:**

1. Title records into hooked command list (`list.rs` vtable hooks including `dispatch_mesh` / `dispatch_mesh_x`).
2. `draw::State::dispatch_mesh` — `prepare_for`, optional shadow cull (`far_shadow_mesh`), then **`DispatchMesh(x,1,1)`** on D3D12 (mesh path).
3. `draw::State::indirect` — for `MESH`, corner branch above; else standard indirect mesh path with clamps (`crate::indirect`).
4. **PSO creation:** `pipeline/make.rs` — workers compile translated DXIL; mesh PSOs can be slow under proxy (**Verified:** comment 0.1–2.7 s on GTX 1080). `LARP_ASYNC_MESH` drops draws until ready (non-lasting mesh only).
5. **Caching:** Pipeline blobs on disk (`pipeline/blobs.rs`); meshemu shader cache under `meshemu\`; VODKA shader translation cache (`shader_cache.rs`).

**Skip lists (two systems):**

| Mechanism | Purpose | Verified |
|-----------|---------|----------|
| `meshemu\skip.txt` | Proxy drops draws for listed mesh shader hashes | `third-party/meshemu/meshemu/skip.txt` |
| `LARP_LEAVE_OUT` / `LARP_SKIP_PIPELINES` | VODKA drops pipelines (pack merged heavy mesh) | `pipeline.rs` `skipped_shader` |
| `pascal_left_out` | Two mesh **compute** hashes skipped under patch (GTX 1080 hang) | `meshemu.rs` `PASCAL_HANGS`; requires `patch()` && not `LARP_PASCAL_HANGS=1` |

**Corner batch tuning files:** `corner.txt` (on), `batch.txt` (`64 64` — **Hypothesis:** upstream batch sizing for proxy; not read by VODKA Rust code).

### 1.6 What is *not* in this repository

- Proxy C++ (`proxy.cpp`) and converter Rust source — only binaries + docs (**Verified** tree layout).
- In-game GPU profiling on Pascal — **Hypothesis** sections below.

---

## 2. Where time likely goes

### 2.1 Per frame (steady state, ~3.4k draws — README spot)

| Bucket | Mechanism | Evidence | Pascal note |
|--------|-----------|----------|-------------|
| **A. Meshemu triple-step** | CS index + barrier + VS draw per mesh draw | README + `meshemu.rs` | Dominant cost per upstream P1000 note (~¼–⅓ GPU) |
| **B. Corner / Batch overhead** | Extra CS dispatch + `clamp_after` per batch (≤256 indirect meshes) | `Batch::open` | Amortizes vs 3-step for indirect; still barrier per batch |
| **C. Pixel shading** | Unchanged title cost | `LARP_CARD_TIMES` “other draws” | Still majority after mesh fixed |
| **D. Barriers & UAV sync** | Proxy barriers + VODKA enhanced barriers | `barriers.rs`; title barriers | Pascal lacks mesh HW; emulated path adds sync |
| **E. CPU recording** | Per-draw `prepare_for`, root/descriptor work | `draw.rs`, `tablefill.rs` | Scales with draw count; corner table CPU writes in `Batch::place` |
| **F. GPU memory traffic** | Index buffer RW, 256 MB working buffer (meshemu README) | README | VRAM pressure on 8 GiB cards |
| **G. Queue idle / BETWEEN** | `LARP_CARD_TIMES` between-list gaps | `cardzones.rs` | Serial mesh steps inflate gaps |

**Verified:** `cardzones.rs` splits GPU time into **mesh-shader draws** vs **other draws** via mark names containing `[mesh `.

**Verified:** `LARP_HITCH_MS` logs `prep_ms`, `gpu_wait_ms`, `pso_wait_ms`, `draws` per slow frame (`host.rs`).

### 2.2 First appearance / camera hitch

| Phase | What happens | Verified |
|-------|----------------|----------|
| **Shader conversion** | `meshemu-conv` on worker/builder thread; draws dropped until PSO exists | CHANGELOG 00422be9; `make.rs` async mesh |
| **VODKA translation + PSO** | First use compiles DXIL → driver ISA | `pipeline/make.rs` |
| **Pipeline cache cold** | Blob miss → full compile | `pipeline/blobs.rs` |
| **Precache** | First launch background precache | meshemu README |
| **Stutter budget** | `LARP_ASYNC_MESH`, preload manifest, `LARP_WAIT_PIPELINES=1` | `make.rs`, README bench |

**Hypothesis:** Shader compilation on Pascal is slower than RTX for same DXIL; not measured in CI.

---

## 3. Ranked optimization leads (meshemu / mesh path)

Only items **not already implemented** in-tree and **feasible** from code structure. Gains are **uncertain** without GTX 1080 Ti traces.

### Lead 1 — Increase corner / single-step coverage

| | |
|--|--|
| **What** | Ensure indirect mesh records use `MeshemuCorner` + VODKA `Batch`; extend proxy corner conversions |
| **Where** | Proxy `corner.txt` / converter (upstream); VODKA `draw.rs` indirect MESH branch |
| **Why Pascal** | Removes 2 of 3 GPU steps for covered pipelines |
| **Gain** | **Medium–high** for scenes heavy in indirect mesh (**Hypothesis**) |
| **Effort** | Proxy-heavy; VODKA side mostly done |
| **Risk** | Visual/IB mismatch if corner vertex count wrong |
| **Measure** | Compare `corner draws` log (`meshemu::DRAWN` / `PASSES`); `LARP_CARD_TIMES` mesh vs other; meshemu `profile.txt` |

**Verified:** Path exists; coverage limited by proxy’s `corner.txt` list and `vertices == 0` fallback.

### Lead 2 — Batch more indirect mesh conversions per barrier

| | |
|--|--|
| **What** | Raise `JOBS` (256) or defer `Batch::open` until batch is fuller; fewer `clamp_after` per frame |
| **Where** | `meshemu.rs` `JOBS`, `TABLE`, `Batch::open` |
| **Why Pascal** | Each batch = compute dispatch + buffer barrier |
| **Gain** | **Low–medium** if many small batches (**Hypothesis**) |
| **Effort** | Low in VODKA; must respect scratch size (`indirect_slot`) |
| **Risk** | Arg buffer lifetime if batch spans more writers; `corner_ends` semantics |
| **Measure** | Log `PASSES`/`DRAWN` per frame; ratio passes/indirect mesh draws |

**Verified:** `place` returns `None` when batch full → falls back to 3-step path.

### Lead 3 — Reduce proxy internal barriers (upstream meshemu)

| | |
|--|--|
| **What** | Merge index CS + draw where safe; UAV reuse; split-draw chunking without barrier per chunk |
| **Where** | Proxy `proxy.cpp` (upstream) |
| **Why Pascal** | Serial sync is stated bottleneck |
| **Gain** | **High** if barriers are dominant (**Hypothesis**) |
| **Effort** | High (closed source here) |
| **Risk** | GPU hazards |
| **Measure** | meshemu `profile.txt`; Nsight/RenderDoc on proxy passes |

### Lead 4 — Static / deterministic mesh draw caching

| | |
|--|--|
| **What** | Cache expanded index buffers or final indirect args for static geometry |
| **Where** | Would be proxy or new VODKA pass |
| **Why Pascal** | Avoid repeat CS expansion |
| **Gain** | **Medium** in static views (**Hypothesis**) |
| **Effort** | High — invalidation on skinning/LOD |
| **Risk** | Stale indices |
| **Measure** | Per-PSO draw counts over time; GPU timestamps |

**Verified:** No static mesh draw cache in VODKA or vendored meshemu docs.

### Lead 5 — Meshlet / group culling before expansion

| | |
|--|--|
| **What** | Skip CS+draw when group count is 0 or frustum culled |
| **Where** | Title or proxy pre-pass |
| **Gain** | **Scene-dependent** |
| **Effort** | Very high without title cooperation |
| **Risk** | Cull bugs |

**Verified:** VODKA only clamps oversized counts (`indirect`, `dispatch_mesh` 65535 cap); no frustum cull in mesh emu path.

### Lead 6 — PSO / conversion prewarm

| | |
|--|--|
| **What** | Ship or generate meshemu cache in release; VODKA `install -Precompile`; keep `00422be9` async build |
| **Where** | `scripts/install.ps1`, `meshemu\precache`, `pipeline` preload |
| **Why Pascal** | Removes 60–875 ms stalls (pack note) |
| **Gain** | **High** for hitch; **none** steady FPS |
| **Effort** | Low–medium (ops) |
| **Risk** | Cache invalidation on title update |
| **Measure** | `LARP_HITCH_MS`, `pso_wait_ms`, `meshemu.log` pipeline lines |

**Verified:** Precompile path exists; async mesh build documented.

### Lead 7 — `LARP_ASYNC_MESH` default policy

| | |
|--|--|
| **What** | Default on for Pascal profile vs hitch–pop tradeoff |
| **Where** | `make.rs` `async_mesh` |
| **Gain** | **Latency** not throughput |
| **Effort** | Trivial config |
| **Risk** | Popping geometry |

### Lead 8 — Skip list tuning (quality/perf tradeoff)

| | |
|--|--|
| **What** | Align `skip.txt`, `LARP_LEAVE_OUT`, live skips with scene profiling |
| **Where** | `meshemu/skip.txt`, env |
| **Gain** | **Low–medium** for heavy vegetation (**Hypothesis**) |
| **Risk** | Missing geometry |

**Verified:** Mechanisms exist.

### Lead 9 — Pascal wave / occupancy (meshemu CS)

| | |
|--|--|
| **What** | `MESHEMU_WAVE_READS=all` (`wave-reads-all.txt` comment) in conv |
| **Where** | meshemu converter flags |
| **Gain** | **Unknown** |
| **Effort** | Reconvert shaders |

### Lead 10 — Smaller working buffer / split draws

| | |
|--|--|
| **What** | Already partially in meshemu v0.3.0 split |
| **Where** | Proxy |
| **Gain** | VRAM + cache locality |
| **Effort** | Upstream |

### Discarded (already done or infeasible here)

- VODKA corner `Batch` + scoped `clamp_after` — **done**.
- Agility + List7 `DispatchMesh` — **done**.
- Enhanced barriers — **required**; not removable.
- ExecuteIndirect batching for non-mesh — separate from meshemu.

---

## 4. Measurement plan (GTX 1080 Ti — Ben)

### 4.1 Baseline run (no code changes)

1. **Warm cache:** Play ≥15 min or run `install.ps1 -Precompile`; confirm `meshemu\precache` populated.
2. **Bench profile:** `LARP_HITCH_MS=0` (all frames) or `1` for threshold; use `bench-override.cmd` / `scripts/bench.ps1` (**Verified:** `bench.ps1` parses hitch lines).
3. **Scene:** README ~3,400 draws; bench waits `draws >= 500` and W/S cancel camera drift.
4. **Compare:** `draws` within 10% between A/B runs.

### 4.2 Layer timings

| Tool | Env / artifact | Metrics |
|------|------------------|---------|
| Hitch split | `LARP_HITCH_MS=0` | `dt_ms`, `prep_ms`, `gpu_wait_ms`, `pso_wait_ms`, `draws` |
| GPU by stage | `LARP_CARD_TIMES=1` | mesh vs other draws, dispatches, heaviest 40 |
| Frame cadence | Default 5 s log | fps, draws/frame |
| Meshemu proxy | `meshemu\profile.txt` → `meshemu.log` | Emulated draw GPU times (**Verified** README) |
| Corner stats | Periodic log | `corner draws: passes, drawn, per_pass` (`meshemu.rs`) |
| Debug indirect | `RUST_LOG` / debug lines | `indirect mesh dispatches: largest group...` (`host.rs`) |

**Optional instrumentation (not in this branch):** Per-frame `LARP_MESHEMU_STATS=1` logging direct `DispatchMesh` vs corner counts would tighten Lead 2; would touch `meshemu.rs` + `host.rs` meter only.

### 4.3 Order of experiments

1. Baseline + `LARP_CARD_TIMES` + meshemu `profile.txt`.
2. A/B `LARP_MESH_CORNER=0` → quantify corner value (**risk:** slower).
3. A/B `LARP_ASYNC_MESH=1` during camera spin → `pso_wait_ms`.
4. Upstream proxy experiments (barrier reduction) with same bench tag.
5. VODKA batch sizing experiments on a dev branch.

### 4.4 External tools

- **Nsight Graphics / PIX:** CS index pass + draw duration on Pascal (**Hypothesis:** high CS time).
- **RenderDoc:** Single mesh PSO: 3 passes vs corner 1 pass.

---

## 5. AMD RX Vega 56 (GCN5) — port feasibility

**Target:** RX Vega 56 — FL 12_1, **no** mesh shaders, **no** DXR, pre-RDNA2 AMD driver (`amdxc64`). Same “no mesh” class as Pascal for meshemu; **different** shader compiler and wave topology.

### 5.1 Feature matrix vs Pascal pack

| Feature | PascalVODKA / meshemu | Vega relevance | NVIDIA/Pascal-specific? |
|---------|----------------------|----------------|-------------------------|
| **meshemu `d3d12.dll`** | Required for mesh | **Should apply** — no HW mesh | **Vendor-agnostic** ( DXGI/D3D12 proxy ) |
| **meshemu-conv / fp16 lower** | Pascal lacks native fp16 in places | Vega GCN5 similar fp16 story | **GPU-class**, not NVIDIA-only |
| **VODKA corner `Batch`** | Indirect mesh | Same title path | **Agnostic** |
| **`pascal_left_out` hangs** | TEX LAYOUT on **GTX 1080** | Name is Pascal; logic is `patch() && hash` — **Hypothesis:** may be wrong or unnecessary on AMD | **Pascal-tested**, not Vega |
| **Miss forms `*.miss.dxil`** | RT tier &lt; 1.1 | Vega: tier 0 → substitutes | **Agnostic** (`shader_replace.rs` comments) |
| **Ambient-live stand-in** | No RT builder | Same | **Agnostic** (from AMD-community fork credits) |
| **`LARP_SOFT_RT`** | Software BVH walk | Possible; **Verified:** `rt.rs` warns AMD walks can misbehave | **Agnostic** with AMD risk |
| **MVFG frame gen** | Layer compute | **Agnostic** (`mvfg.rs`) |
| **FSR / FFX RCAS** | Default sharpening | Works on any GPU | **Agnostic** |
| **NVAPI `nvprofile`** | Shader heap bit | **NVIDIA only** | `nvprofile.rs`; skipped non-NVIDIA |
| **Streamline / DLSS / Reflex** | RTX path | N/A on Vega | NVIDIA |
| **`nvidia-od` shadow replacement** | Blackwell driver bug | **NVIDIA only** | `shader_replace.rs` `needs_shadow_od` |
| **`GTX10_OMBRES` / far shadow mesh skip** | Pack tuning | Optional env; not HW-gated | Config |
| **Agility SDK 1.620** | Enhanced barriers | **Required** on Win10 — README | **Agnostic** (`LARP_AGILITY=0` needs Win11 24H2+) |
| **Compiler guard** | Catches `amdxc64` AV | **AMD only**, default on native | `compiler_guard.rs` |
| **`kills_go_on` default** | On for **AMD non-RDNA2** | **Vega: ON by default** | `emit/mod.rs` `kills_go_on_default_for` |
| **Glass prepass skip** | `cad3ecfdcdcf2a7d` | Vega **not** in `glass_safe_device` → **default skip** | `make.rs` |
| **Worker cap** | Max 8 compile jobs on AMD | Applies | `make.rs` |
| **Wave size** | `WaveLaneCountMax` from device | Vega reports **64** — translator uses host max wave, not fixed 32 | **Verified:** `set_host_max_wave`; README “32-lane” is imprecise vs code |

### 5.2 What upstream VODKA already does for AMD (in this fork’s codebase)

**Verified:** This tree **includes** vodka-rdna / LarpCity AMD port logic:

- `set_host_amd`, `set_host_rdna2`, extensive `lower.rs` / `opt.rs` **amdxc64** crash workarounds.
- `rdna2_device()` — Vega PCI IDs (e.g. **0x6860** family) are **not** RDNA2 → pre-RDNA2 AMD policies apply.
- `LARP_COMPILER_GUARD` — SEH around PSO create on **`amdxc64.dll`** only.
- Translation cache keys include AMD + RDNA2 bit (`shader_cache.rs`).

**Verified:** PascalVODKA **README** states fork target is **GTX 10**; **AMD not supported** — points to **upstream VODKA experimental Radeon** or **LarpCity AMD build** for AMD.

**Verified:** Launcher diagnoses **`amdxc64.dll`** crashes (`process/crash.rs`, `diagnose.rs`).

**Hypothesis:** PascalVODKA + meshemu on Vega is **untested**; upstream AMD path without meshemu is the maintained combination.

### 5.3 Likely blockers (ordered)

1. **Driver shader compiler stability** — README + issue history: crashes in `amdxc64` during **translation/PSO**, not only meshemu. Guard logs and skips one fault; does not fix all shaders. **Severity: high.**
2. **Untested interaction meshemu + AMD D3D12** — Proxy validated on Pascal/Volta (meshemu README). **Hypothesis:** May work; VM/emulation not validated here.
3. **`kills_go_on` + non-RDNA2 defaults** — Changes pixel discard behavior vs RDNA2 builds. **Risk: visual**; may be required for stability.
4. **Software RT / ambient** — Without DXR, rely on miss forms + ambient-live; `LARP_SOFT_RT` **Hypothesis:** heavy and risky on GCN.
5. **VRAM** — 8 GiB Vega + meshemu ~256 MB buffer + title; tighter than 1080 Ti 11 GiB.
6. **No NV shader heap fix** — Irrelevant on AMD.

### 5.4 Effort / risk summary (Vega port)

| Workstream | Effort | Risk |
|------------|--------|------|
| “Try stock PascalVODKA zip + meshemu” smoke test | **Low** (hours) | Device loss / compiler crash |
| Fix shader/compiler issues on Vega | **High** (ongoing) | Same class as upstream AMD |
| Tune `kills_go_on`, glass, skips for Vega | **Medium** | Visual regression |
| Meshemu proxy fixes for AMD GPU | **Unknown** (upstream) | Functional |
| Maintain fork vs use LarpCity AMD + meshemu only | **Policy** | Support burden |

### 5.5 Minimal first experiment on Vega PC (analysis only)

**Goal:** Device created, world draws, meshemu loaded — no performance claims.

1. **Install:** PascalVODKA release zip (or this branch build) + title import; ensure `d3d12.dll`, `meshemu\`, `D3D12\` Agility present (`check-install.ps1`).
2. **Do not** copy pascal-gtx10 `larp.exe` over `vodka.exe` (README).
3. **Env (suggested):**
   - Leave **`LARP_COMPILER_GUARD`** enabled (default on AMD).
   - **`LARP_KILLS_GO_ON`**: unset first (pre-RDNA2 default on).
   - **`LARP_RT`**: unset; expect tier 0 — verify log shows miss-form / stand-in paths.
   - **`LARP_MESH_CORNER`**: unset (enabled).
   - Avoid `Run-Pascal.cmd` NVIDIA-centric toggles until baseline works.
4. **Run:** `vodka.exe run ...` ; capture `logs\larp-*.log`, `meshemu\meshemu.log`, `meshemu\convert.log`.
5. **Success criteria (minimal):** Log `mesh shader patch's d3d12.dll ... loaded`; `host device: selected hardware adapter` vendor `0x1002`; draws/frame ≫ menu; no immediate `amdxc64` unhandled exception.
6. **If compiler crash:** Retry with upstream **LarpCity AMD** build + same `d3d12.dll`/meshemu folder only (**Hypothesis:** separates layer vs proxy issues).

**Verified:** `meshemu::patch()` logs whether `MeshemuSkips` export is present.

### 5.6 Meshemu optimizations on Vega

Same leads as §3 apply if mesh emulation runs; **additional** priority:

- Compiler/precache stability before micro-opts.
- **`kills_go_on`** changes alter both VODKA pixels and cache keys — bisect before mesh tuning.

---

## 6. Summary tables

### Top mesh optimization leads (Pascal)

| Rank | Lead | Expected gain | Effort | Risk |
|------|------|---------------|--------|------|
| 1 | Corner / single-step coverage ↑ (proxy) | Medium–high | High (upstream) | Visual |
| 2 | Fewer batches / larger `JOBS` (VODKA) | Low–medium | Low | Lifetime bugs |
| 3 | Proxy barrier fusion | High? | High (upstream) | Hazards |
| 4 | PSO/precache prewarm (ops) | Hitch only | Low | Cache |
| 5 | Skip lists / leave-out tuning | Low–medium | Low | Content |

### Vega 56 port

| | |
|--|--|
| **Meshemu + replacements (agnostic)** | Plausible **in principle**; meshemu not Vega-certified in docs |
| **Main blocker** | **amdxc64** stability + untested combo |
| **Pascal-only** | NVAPI, nvidia-od, Streamline/DLSS, Pascal hang hashes (may not apply) |
| **AMD-specific helpers already in tree** | Compiler guard, kills_go_on, glass skip, worker cap |
| **First step** | Smoke test with logs; compare vs LarpCity AMD + meshemu DLL |

---

## 7. Branches and paths

| Item | Path |
|------|------|
| This document | `docs/meshemu-optimization-analysis.md` |
| Analysis branch | `cursor/meshemu-analysis` |
| Base branch | `cursor/upstream-v075-merge-2834` |

No instrumentation branch was added in this pass (measurement uses existing `LARP_HITCH_MS`, `LARP_CARD_TIMES`, meshemu `profile.txt`, and corner counters).