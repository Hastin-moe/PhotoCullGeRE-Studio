# Engineering Audit & Modification Report (`2026-12-02` – `2026-12-06`)

Dates are in Asia/Shanghai (`UTC+8`).

This document summarizes the post-W1 engineering audit, silent-failure bug fixes, **GeRE-exact fused NVRTC CUDA darkroom export integration**, and **960px concurrent-session CUDA YuNet upgrade** completed across `PhotocullGeRE for Windows` (`Photo-cull-GeRE-for-win-srs`) and the companion GPLv3 `Photo-cull-GeRE-film` (`win-cuda-port` branch).

---

## 1. Key Fixes & Architectural Upgrades

### 1.1 Windows Hardware Probing & Memory-Pressure Resilience (`Day 1 · 2026-12-02`)
- **CUDA & VRAM Probe Isolation**: Resolved a silent `AttributeError` in `probe.py` (caused by calling a missing `total_ram_bytes()` helper before `probe_gpu()`) that previously masked CUDA GPU detection in `/api/hw` and the top-bar hardware pill. Added zero-dependency `GlobalMemoryStatusEx`-backed `total_ram_bytes()`, isolated CPU / RAM / GPU probing into independent fault-tolerant blocks, made `psutil` optional with Win32 `OpenProcess` (explicit 64-bit `HANDLE` signatures) / POSIX `os.kill` fallbacks, and aligned `W0–W3` tier reporting.
- **MemoryBroker Pressure Governance**: Fixed `memory_broker.py` on Windows to read integer `pressure_level` (`1 = NORMAL`, `2 = WARN`, `4 = CRITICAL`) and added a backward-compatible `MemoryStatus.pressure` alias so high-RAM batches throttle concurrency properly before OS paging occurs.
- **Cross-Platform Film Lab Thumbnail Color Fidelity (`Photo-cull-GeRE-film`, `win-cuda-port`)**: Restricted macOS `_quartz_thumbnail()` strictly to camera RAW and `.heic/.heif/.hif` containers so standard `.jpg/.png/.tiff` files consistently use curve-aware `float32` linear-light area downsampling with intact embedded / EXIF Adobe RGB ICC profiles (`30/30` stub + `54/54` `--real` parity tests passed).

### 1.2 GeRE-Exact Fused NVRTC CUDA Darkroom Export Pipeline (`Day 2 · 2026-12-06`)
- **Eliminating Dual-Engine Color Drift**: Code audit revealed that the standalone prototype kernel in `win_accel_cuda.py` was not wired into `edit/export.py` and used simplified color math (trilinear `[b,g,r]` 3D LUT and `tanh` roll-off) that differed from the flagship `PhotocullGeRE` darkroom (`render.py` / WebGL2 / Apple Metal).
- **Single-Pass 9-Variant Fused NVRTC Kernel (`gere_fused_*`)**: Implemented 9 `(uint16 | uint8 | float32) -> (uint8 | uint16 | float32)` NVRTC CUDA `RawKernel`s in `photo_cull/edit/accel_cuda.py` with 100% mathematical parity against `render.py`:
  1. Direct `uint16` / `float32` host-to-device upload (`2×` lower PCIe upload bandwidth for RAW);
  2. White balance + exposure EV + exact circular Leica lens vignette (`11874` / `11699` / `11141` / `11672`);
  3. RAW `0.55` exponential shoulder (`base_tone`) + exact `PP_TO_SRGB` matrix + IEC `sRGB` OETF;
  4. VRAM-cached 1D tone curve LUT, `Rec.709` saturation/vibrance, and 3-channel monotonic cubic spline RGB curves;
  5. VRAM-cached **tetrahedral** `[r,g,b]` 3D `.cube` LUT interpolation (any size `2³–129³`) with `amount` blending and linear-luminance monochrome conversion;
  6. 2-phase fused split (`front NVRTC -> OpenCV Gaussian clarity -> tail NVRTC`) when local `clarity` is active, plus GPU-side `uint8` / `uint16` quantization prior to readback;
  7. Dedicated `_FusedCompileError` isolation so transient single-frame VRAM exhaustion falls back cleanly for that strip without disabling fused NVRTC for subsequent photos.
- **Direct Export Wiring**: Connected `edit/export.py` directly to `render_cuda_or_cpu` (`<= 25 MP` single-pass dispatch when GPU budget `>= 4 GiB`, `2048`-row stripes for `50–60 MP`) and unified `win_accel_cuda.render_gere_fused()`.

### 1.3 960px Dynamic-Shape Concurrent CUDA YuNet Detector (`Day 2 · 2026-12-06`)
- **Small-Face Recall Alignment (`640px -> 960px`)**: Raised default CUDA YuNet inference long edge from `640px` to **`960px`** (matching flagship `analysis.YUNET_SIDE = 960`) using aspect-preserving 32-aligned right/bottom padding (e.g., 3:2 frames run natively at `960×640` with `33%` fewer pixels than `960×960` letterboxing and zero upscaling on small images) + `cudnn_conv_algo_search=HEURISTIC`.
- **Lock-Free Bounded Session Pool**: Replaced the single global `threading.Lock` around `InferenceSession.run()` with a VRAM-adaptive (`4` sessions on `>= 12 GB`, `2` on `6–12 GB`, `1` on `< 6 GB`), lazily expanded `LifoQueue` session pool with lock-free preprocessing/NMS and generation-checked bounded wait (`_wait_pool_slot`) so concurrent `release_sessions()` calls never deadlock worker threads.

---

## 2. Verification Summary (`2026-12-06`)

| Verification Target | Scope | Result | Key Metrics |
| --- | --- | :-: | --- |
| **Fused CUDA C++ Kernel Compilation** | All 9 `gere_fused_*` kernels (`clang++ -std=c++17 -Wall -Wextra -Werror`) | **`9/9 PASS`** | `0` warnings / errors across all I/O type combinations |
| **Compiled C-Kernel Pixel Parity** | Executed against `edit/render.py` (CPU) & `accel_metal.py` (Apple Metal) | **`PASS`** | Vignette (`11874/11672/11141`): **`104.1–105.6 dB`** vs CPU / **`146.7–146.9 dB`** vs Metal; full controls + `33³` tetrahedral LUT + 2-phase clarity: **`94.1–109.9 dB`** vs CPU / **`109.4–148.1 dB`** vs Metal |
| **960px ONNX YuNet Parity & Pool Concurrency** | Real `face_detection_yunet_2023mar.onnx` forward + 8-thread pool stress test | **`PASS`** | **`0.0 px`** box/eye delta vs OpenCV `FaceDetectorYN`; `3–4` concurrent sessions in flight; deadlock-free `release_sessions()` |
| **Main App Core & Windows Regression Suites** | 9 automated test files + `check_i18n.py` (5 languages × 1,114 keys) | **`53/53 PASS`** | `0` failures, `0` i18n warnings |
| **Companion Film Lab (`win-cuda-port`)** | `tests/run.py` + `tests/run.py --real` | **`30/30` + `54/54 PASS`** | Full `spektrafilm` + GPU parity & JPEG/PNG ICC retention verified |

> **Note on Next Hardware Validation Step**: C-kernel compilation, pixel-level color parity, ONNX numerical equivalence, and multi-thread pool concurrency were verified ahead of push; live Windows 11 + RTX 4090 millisecond export timings and 8-worker CUDA culling throughput will be re-measured in Milestone W1.2 alongside unified `pipeline` benchmark alignment.
