# Repository Guide (`PhotoCullGeRE-Studio`)

This public repository stores **documentation, architecture whitepapers, Windows multi-camera benchmarks, porting guides, and future Windows Release binaries** for **`PhotoCullGeRE Studio`** (Windows 11-only high-power NVIDIA workstation, formerly `GeRE-Studio-Win`).

## Ecosystem Repository Separation (`2026-12-29` Streamlined Architecture)

| Repository | Visibility | Purpose |
| --- | :-: | --- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** | Public (Read-Only) | Single 5-language master roadmap, open `Protocol v1.1+`, and `M0–M6` ecosystem chronicle. |
| **[`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)** *(this repo)* | Public | Public-facing Windows 11 high-power NVIDIA documentation, architecture whitepaper, real-hardware RTX benchmark reports, porting notes, and future Windows Release archives. Contains **zero proprietary source code**, **zero GPLv3 code**, and **zero secrets/passcodes**. |
| `PhotoCullGeRE-Studio-Core` *(private Windows source repo)* | Private | Windows host compatibility layer (`win_host_compat/`), CUDA / TensorRT / Rust bridge source code, benchmark harnesses, and packaging specs. |
| **[`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE)** | Public | Portable mobile (`3W–15W` iPadOS / iPhone Pro + Android) beta portal, GitHub Pages, privacy policy, and signed Android APK. |
| **[`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)** | Public | Independent parallel low-power (`≤ 140W` Windows + macOS) desktop architecture & verification showcase. |
| `GeRE-Film` *(upcoming public release)* | GPL-3.0-or-later | Standalone desktop Spectral Film Lab (Mac Metal + Win CUDA), strictly process-isolated via `Protocol v1.1+`. |

## Directory Overview

| Path | Description |
| --- | --- |
| `README.md` | Windows edition overview, Mac vs. Windows architecture comparison, and milestone status |
| `ARCHITECTURE.md` | Windows 11 hybrid P/E-core, CuPy CUDA, Edge WebView2, and Protocol v1.1 architecture whitepaper |
| `CHANGELOG.md` | Windows development milestones, verified metrics, and audited color-science fixes |
| `LICENSE` | Proprietary license notice and GPLv3 Mere Aggregation boundary statement |
| `docs/BENCHMARK_WIN.md` | Full non-AI multi-camera benchmark report (913 originals / 23.49 GB across Leica, Sony, Panasonic) |
| `docs/FILM_LAB_CUDA.md` | Companion `Photo-cull-GeRE-film` Windows + CUDA port architecture, 53/53 `--real` parity, and audited 4:4:4/4:2:2/4:2:0 color pipeline |
| `docs/PORTING_GUIDE.md` | Complete macOS → Windows subsystem porting map and file-level modification breakdown |
| `docs/WORKLOG.md` | Windows engineering worklog, test verification matrix, and re-run checklist |
