# GeRE-Studio-Win — Windows 11 + NVIDIA CUDA Docs, Benchmarks & Releases

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md)

**`GeRE-Studio-Win`** (formerly `Photo-cull-GeRE-for-win-release`) is the **Windows 11 (`x86_64`) + NVIDIA CUDA (RTX) + Edge WebView2** documentation, multi-camera benchmark, and transition release hub under **[`GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio)**.

It preserves the single-port local gateway, zero-chroma CIE $L^*$ UI, 5-language localization (`zh-CN`, `zh-TW`, `en`, `ja`, `ko`), `DCIM` 100% zero-write card protection, and strict `Protocol v1.1+` process isolation for the standalone **[`GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film)** (GPLv3) darkroom — while powering Windows natively with **Win32 P/E-core scheduling (`W0–W3`)**, **9 GeRE-exact fused NVRTC CUDA C export kernels**, **960px concurrent ONNX Runtime CUDA YuNet**, and **Microsoft Edge WebView2**.

- **Repository Guide**: [仓库说明.md](仓库说明.md) · [REPO_GUIDE.md](REPO_GUIDE.md)
- **Architecture Whitepaper**: [ARCHITECTURE.md](ARCHITECTURE.md)
- **Multi-Camera Real-Media Benchmarks**: [docs/BENCHMARK_WIN.md](docs/BENCHMARK_WIN.md)
- **2026-12-06 Audit & Modification Report**: [docs/MODIFICATION_REPORT_2026-12-06.md](docs/MODIFICATION_REPORT_2026-12-06.md)
- **Porting Guide & Film CUDA Docs**: [docs/PORTING_GUIDE.md](docs/PORTING_GUIDE.md) · [docs/FILM_LAB_CUDA.md](docs/FILM_LAB_CUDA.md) · [CHANGELOG.md](CHANGELOG.md)

---

## Verified Hardware Highlights (i9-13900KF + RTX 4090)

1. **Multi-Camera Local Culling**: 913 real RAW/JPG originals (`23.49 GB`: Leica M11, Sony α1 II, Panasonic + 20 videos) culled in **`31.46 s` (`29.02 photos/s`)**; `960px` dynamic 32-aligned CUDA YuNet session pool matches OpenCV `FaceDetectorYN` with **`0.0 px` deviation**.
2. **GeRE-Exact Fused NVRTC CUDA Darkroom Export**: 60.4 MP Leica `.DNG` exported in **`102.41 ms`** (`uint8`, `590 MP/s`) / **`151.28 ms`** (`uint16`), matching CPU (`94–109 dB`) and Apple Metal (`109–148 dB`) across vignette, tone, RGB curves, 33³ tetrahedral LUTs, clarity, and B&W.
3. **CUDA Spectral Film Lab (`GeRE-Film`)**: `54/54` `--real` parity tests passed; 60.4 MP `.DNG` full spectral export in **`4.22 s`**; self-contained CUDA 12.9 runtime DLLs require **no standalone CUDA Toolkit**, with clean CPU fallback on non-NVIDIA PCs.

---

## GeRE-Studio Family Repositories

| Repository | Role | Visibility | License |
| :--- | :--- | :---: | :---: |
| [`Hastin-moe/GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio) | Unified cross-platform (macOS + Windows) hub & whitepapers | Public | Proprietary |
| [`Hastin-moe/GeRE-Studio-Core`](https://github.com/Hastin-moe/GeRE-Studio-Core) | Unified cross-platform main-app private core source | Private | Proprietary |
| **[`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win)** *(this repo)* | **Windows 11 + NVIDIA CUDA docs, multi-camera benchmarks & releases** | Public | Proprietary |
| [`Hastin-moe/GeRE-Studio-Win-Core`](https://github.com/Hastin-moe/GeRE-Studio-Win-Core) | Windows transition private core source (consolidating into `GeRE-Studio-Core`) | Private | Proprietary |
| [`Hastin-moe/GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film) | Standalone Spectral Film Darkroom Studio (Mac Metal + Win CUDA unified) | Private | **GPL-3.0-or-later** |
| [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) | Legacy plugin public archive (former `Photo-cull-GeRE-film`) | Public | **GPL-3.0-or-later** |

## License

Proprietary (`Copyright (c) 2026 Hastin-moe. All rights reserved.` — see [LICENSE](LICENSE)), carrying forward the craft of [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE). Companion Film Lab (`GeRE-Film`, powered by [`spektrafilm`](https://github.com/andreavolpato/spektrafilm)) is licensed independently under **GPL-3.0-or-later**.
