# GeRE-Studio-Win（Windows 11 + NVIDIA CUDA ドキュメント＆ベンチマーク）

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md)

**GeRE-Studio-Win**（旧 `Photo-cull-GeRE-for-win-release`）は、**[`GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio)** の **Windows 11（`x86_64`）+ NVIDIA CUDA（RTX）+ Microsoft Edge WebView2** 向け設計ドキュメント、複数カメラ実写ベンチマーク、移行期リリースハブです。

Win32 P/E コアスケジューリング（`W0–W3`）、本体と 100% 色一致する **9 種の融合 NVRTC CUDA C 書き出しカーネル**、**960px 並列 ONNX Runtime CUDA YuNet 瞳検出プール**、および Edge WebView2 `RGBA16F` 暗室を採用しつつ、5 言語対応・`DCIM` カード 100% ゼロ書き込み保護・独立フィルム暗室 [`GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film)（GPLv3）とのプロセス分離を維持しています。

## 実機検証ハイライト（i9-13900KF + RTX 4090）

- **マルチカメラ高速セレクト**：実写 913 枚（23.49 GB）を **`31.46 s`（`29.02 枚/秒`）** で処理。
- **融合 NVRTC CUDA フル解像度書き出し**：Leica 60.4MP `.DNG` を **`102.41 ms`**（`uint8`）／**`151.28 ms`**（`uint16`）で書き出し（Apple Metal 比精度 `109–148 dB`）。
- **CUDA 分光フィルム現像**：`54/54` `--real` テスト全通過、60.4MP `.DNG` 分光書き出し **`4.22 s`**（CUDA Toolkit 別途導入不要、非 NVIDIA 環境は自動で CPU へフォールバック）。

- [リポジトリ案内 (`仓库说明.md`)](仓库说明.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [実写ベンチマーク (`docs/BENCHMARK_WIN.md`)](docs/BENCHMARK_WIN.md) · [2026-12-06 監査修正報告 (`docs/MODIFICATION_REPORT_2026-12-06.md`)](docs/MODIFICATION_REPORT_2026-12-06.md) · 統合ハブ：[`GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio) · 独立フィルム暗室：[`GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film)

## ライセンス

プロプライエタリ（`Copyright (c) 2026 Hastin-moe. All rights reserved.`、[LICENSE](LICENSE)）。フィルム暗室は **GPL-3.0-or-later** 独立プログラムです。
