# PhotoCullGeRE Studio（Windows 11 専用・高電力 NVIDIA ワークステーション）

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md)

**PhotoCullGeRE Studio**（旧 `GeRE-Studio-Win`）は、PhotoCull エコシステムの高電力デスクトップ層（`> 140W`・Windows 11 `x86_64` 専用・`RTX 4080 / 5070 Ti+` `≥ 16 GB VRAM` 推奨）向け設計ドキュメント、実写ベンチマーク、公開リリースハブです（macOS Studio は終了し、`≤ 140W` 省電力 Win/macOS は独立並行プロジェクト [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) が担います）。

Win32 P/E コアスケジューリング（`W0–W3`）、**9 種の融合 NVRTC CUDA C 書き出しカーネル**、**960px 並列 ONNX Runtime CUDA YuNet 瞳検出プール**、Edge WebView2 `RGBA16F` 暗室を採用しつつ、5 言語対応・`DCIM` 100% ゼロ書き込み保護・モバイル [`PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) からの `Schema 2` 片方向受信・独立 GPLv3 フィルム暗室 **`GeRE-Film 2.0`** *（公開準備中）* とのプロセス分離を維持しています。

## 実機検証ハイライト（i9-13900KF + RTX 4090）

- **マルチカメラ高速セレクト**：実写 913 枚（23.49 GB）を **`31.46 s`（`29.02 枚/秒`）** で処理。
- **融合 NVRTC CUDA フル解像度書き出し**：Leica 60.4MP `.DNG` を **`102.41 ms`**（`uint8`）／**`151.28 ms`**（`uint16`）で書き出し（Apple Metal 比精度 `109–148 dB`）。
- **CUDA 分光フィルム現像**：`54/54` `--real` テスト全通過、60.4MP `.DNG` 分光書き出し **`4.22 s`**（CUDA Toolkit 別途導入不要、非 NVIDIA 環境は自動で CPU へフォールバック）。

- [リポジトリ案内 (`仓库说明.md`)](仓库说明.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [実写ベンチマーク (`docs/BENCHMARK_WIN.md`)](docs/BENCHMARK_WIN.md) · [2026-12-06 監査修正報告 (`docs/MODIFICATION_REPORT_2026-12-06.md`)](docs/MODIFICATION_REPORT_2026-12-06.md) · 総合ロードマップ：[`PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · モバイル：[`PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) · 省電力デスクトップ：[`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)

## ライセンス

プロプライエタリ（`Copyright (c) 2026 Hastin-moe. All rights reserved.`、[LICENSE](LICENSE)）。フィルム暗室（`GeRE-Film`）は **GPL-3.0-or-later** 独立プログラムです。
