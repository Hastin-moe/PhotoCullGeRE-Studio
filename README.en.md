# PhotoCullGeRE Studio — Windows 11 High-Power NVIDIA Workstation Docs & Benchmarks

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md)

**`PhotoCullGeRE Studio`** (formerly `GeRE-Studio-Win`) is the **Windows 11-only (`x86_64`) · high-power (`> 140W`, targeting `RTX 4080 / RTX 5070 Ti+` with `≥ 16 GB VRAM`) NVIDIA CUDA + Edge WebView2** documentation, multi-camera benchmark, and release hub in the PhotoCull ecosystem (macOS Studio was discontinued on `2026-12-28`; low-power `≤ 140W` Windows + macOS laptops are served by the independent parallel project [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)).

> **Master Roadmap & Chronicle (`M0–M6`)**: See **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** for the full 5-language architecture plan, `Wave W2.0 / W2.5` NVIDIA + local VLM roadmap, and `Protocol v1.1+`.

It preserves the single-port local gateway, zero-chroma CIE $L^*$ UI, 5-language localization (`zh-CN`, `zh-TW`, `en`, `ja`, `ko`), `DCIM` 100% zero-write card protection, one-way inbound `Schema 2` mobile handoff from [`PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE), and strict `Protocol v1.1+` process isolation for standalone **`GeRE-Film 2.0`** *(GPL-3.0-or-later, upcoming public release)* — powered natively on Windows by **Win32 P/E-core scheduling (`W0–W3`)**, **9 fused NVRTC CUDA C export kernels**, **960px concurrent ONNX Runtime CUDA YuNet**, and **Microsoft Edge WebView2**.

- **Repository Guide**: [仓库说明.md](仓库说明.md) · [REPO_GUIDE.md](REPO_GUIDE.md)
- **Architecture Whitepaper**: [ARCHITECTURE.md](ARCHITECTURE.md)
- **Multi-Camera Real-Media Benchmarks**: [docs/BENCHMARK_WIN.md](docs/BENCHMARK_WIN.md)
- **2026-12-06 Audit & Modification Report**: [docs/MODIFICATION_REPORT_2026-12-06.md](docs/MODIFICATION_REPORT_2026-12-06.md)
- **Porting Guide & Film CUDA Docs**: [docs/PORTING_GUIDE.md](docs/PORTING_GUIDE.md) · [docs/FILM_LAB_CUDA.md](docs/FILM_LAB_CUDA.md) · [CHANGELOG.md](CHANGELOG.md)

---

## Verified Hardware Highlights (i9-13900KF + RTX 4090)

1. **Multi-Camera Local Culling**: 913 real RAW/JPG originals (`23.49 GB`: Leica M11, Sony α1 II, Panasonic + 20 videos) culled in **`31.46 s` (`29.02 photos/s`)**; `960px` dynamic 32-aligned CUDA YuNet session pool matches OpenCV `FaceDetectorYN` with **`0.0 px` deviation**.
2. **Fused NVRTC CUDA Darkroom Export**: 60.4 MP Leica `.DNG` exported in **`102.41 ms`** (`uint8`, `590 MP/s`) / **`151.28 ms`** (`uint16`), matching CPU (`94–109 dB`) and Apple Metal (`109–148 dB`) across vignette, tone, RGB curves, 33³ tetrahedral LUTs, clarity, and B&W.
3. **CUDA Spectral Film Lab (`GeRE-Film`)**: `54/54` `--real` parity tests passed; 60.4 MP `.DNG` full spectral export in **`4.22 s`**; self-contained CUDA 12.8 / 12.9 runtime DLLs require **no standalone CUDA Toolkit**, with clean CPU fallback on non-NVIDIA PCs (`Milestone W1.2` offline 21/21 green; pending fresh RTX 4090 Day 3 receipt).

---

## Streamlined Public Ecosystem Repositories

| Repository | Role | Visibility | License |
| :--- | :--- | :---: | :---: |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** | **5-language read-only master roadmap, `Protocol v1.1+` & `M0–M6` chronicle** | Public (Read-Only) | Docs CC BY 4.0 |
| **[`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)** *(this repo)* | **Windows 11-only high-power (`> 140W` RTX) workstation docs, benchmarks & releases** | Public | Proprietary |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | Portable mobile (`3W–15W` iPadOS / iPhone Pro + Android) beta portal & Pages | Public | Proprietary / CC BY 4.0 |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | Independent parallel low-power (`≤ 140W` Win + macOS) desktop showcase | Public | Proprietary (docs) |
| **`GeRE-Film`** *(upcoming public release)* | Standalone Spectral Film Darkroom Studio (Mac Metal + Win CUDA, strictly GPLv3-isolated) | Upcoming Public | **GPL-3.0-or-later** |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | Offline 4-language portrait shoot planner (`0.4.0`) | Public | Companion Tool |

> Private source repositories (`PhotoCullGeRE-Studio-Core`) and retired repositories (`GeRE-Studio`, `GeRE-Studio-Core`, `GeRE-Changelog`, `GeRE-Film-Legacy`) are privately archived and intentionally unlinked publicly.

## License

Proprietary (`Copyright (c) 2026 Hastin-moe. All rights reserved.` — see [LICENSE](LICENSE)), sharing early conceptual lineage with [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE). Companion Film Lab (`GeRE-Film`, powered by [`spektrafilm`](https://github.com/andreavolpato/spektrafilm)) is licensed independently under **GPL-3.0-or-later** with strict process and packaging isolation.
