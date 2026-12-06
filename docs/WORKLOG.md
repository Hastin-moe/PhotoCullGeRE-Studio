# PhotocullGeRE for Windows — Engineering Worklog

Summary of Windows port engineering milestones, automated verification results, and current status.

---

## Milestone W1.1 Audit & Core Integration (`2026-12-06`)

Full report: [MODIFICATION_REPORT_2026-12-06.md](MODIFICATION_REPORT_2026-12-06.md)

| Verification Target | Test Command / Scope | Result | Key Evidence |
| --- | --- | :-: | --- |
| **Fused NVRTC CUDA Export Kernels** | 9 `gere_fused_*` kernels (`clang++ -std=c++17 -Wall -Wextra -Werror` + compiled parity) | **`9/9 PASS`** | `94.1–109.9 dB` vs CPU `render.py`, `109.4–148.1 dB` vs Apple Metal (including Leica `11874/11672/11141` circular vignette, `33³` tetrahedral LUT, 2-phase clarity, transient-OOM recovery) |
| **960px Concurrent CUDA YuNet** | `test_win_cuda_and_yunet.py` + real ONNX `face_detection_yunet_2023mar.onnx` | **`4/4 PASS`** | `960px` aspect-preserving 32-aligned input (`0.0 px` delta vs `FaceDetectorYN`), VRAM-adaptive `1–4` lazy session pool, deadlock-safe `release_sessions()` |
| **Windows Probe & MemoryBroker Fixes** | `test_win_audit_fixes.py` + core regression suites (9 files) + `check_i18n.py` | **`53/53 PASS`** | Fault-isolated GPU/RAM/CPU Win32 probes, 64-bit `HANDLE` signatures, `NORMAL/WARN/CRITICAL` `vm_pressure`, `0` i18n issues across 5 languages × 1,114 keys |
| **Film Lab (`win-cuda-port`) ICC Fix** | `tests/run.py` + `tests/run.py --real` | **`30/30` + `54/54 PASS`** | `_quartz_thumbnail()` restricted to RAW/HEIC; JPEG/PNG/TIFF preserve linear-light scaling & embedded/Adobe RGB ICC |

---

## Baseline Verification Matrix (`2026-12-02` · Milestone W1)

| Verification Target | Test Command / Scope | Result | Key Evidence |
| --- | --- | :-: | --- |
| **Windows Dev & CUDA 12.9 Env** | `verify_win_env.py` | **`8/8 PASS`** | CPython `3.13.18`, `uv 0.13.10`, `Git 2.56.1`, `lensfunpy` 948/1304, `spektrafilm` 28 profiles, `CuPy RawKernel + cuFFT`, `ORT CUDAExecutionProvider` |
| **Host Compatibility Layer (`win_host_compat`)** | `test_win_compat.py` | **`14/14 PASS`** | Exact `8P+16E` affinity masks, `W3` tier, `max Δ = 2.07e-6` (`f32`) / `8.93e-6` (`u16`), `4K u8 10.78 ms`, Win32 volume labels, DCIM zero-write guard |
| **Edge WebView2 Desktop Host** | `win_desktop --selftest` | **`6/6 PASS`** | `pywebview 3.4`, Edge WebView2 `158.0.4370.45`, CUDA color engine, ORT CUDA, imaging stack |
| **Film Lab Independent Selftest** | `python -m photo_cull_film --selftest` | **`8/8 PASS`** | RTX 4090 `backend=cuda`, `spektrafilm 0.3.4`, RAW chroma NR kernel, `lensfunpy`, end-to-end pure silver-halide render |
| **Film Lab Stub & Color-Science Suite** | `tests/run.py` | **`30/30 PASS`** | Includes `444/422/420` JPEG/HEIF subsampling, Adobe-copyright sRGB ICC non-misclassification, 8-bit TIFF no-double-gamma, Palette PNG, CMYK JPEG, ProPhoto round-trip |
| **Film Lab Full `--real` RTX 4090 Suite** | `tests/run.py --real` | **`53/53 PASS`** | Zero failures, zero skips across all CUDA kernels, `cuFFT` diffusion, Display P3/Adobe RGB parity, Viewer disk cache |
| **Protocol v1.1 Dual-Process E2E Handoff** | `test_e2e_film_handoff.py` | **`PASS`** | Silent `CREATE_NO_WINDOW` launch → live `/ping` (`backend=cuda`, `memory_mb=224`) & `/api/perf` (`64 GB`) |
| **Non-AI Multi-Camera Benchmark** | `bench_win_suite.py` (913 originals / 23.49 GB) | **`PASS`** | Culling `29.02 photos/s`; 60.4 MP `.DNG` CUDA export `102.41 ms`; 60.4 MP spectral film `4.22 s`; 50 MP `.JPG` inspect `0.32 ms` |

---

## Next Stage Roadmap (Milestone W2)

1. Merge `win_host_compat/` modules into the private main application source repository (`Photo-cull-GeRE-for-win-srs`).
2. Wire `onnxruntime-gpu` (`CUDAExecutionProvider`) face/eye detection replacement for `apple_vision.py`.
3. Add platform-aware shortcut hints (`Ctrl` vs `⌘`) to the unified frontend `web/`.
4. Build standalone Windows distribution packages (`PhotocullGeRE.exe` + independent GPLv3 `PhotoCullFilm.exe` under Mere Aggregation) and publish the first Windows Pre-A GitHub Release.
