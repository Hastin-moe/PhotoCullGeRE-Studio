# GeRE-Studio-Win（Windows 11 + NVIDIA CUDA 版文件與基準樞紐）

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**GeRE-Studio-Win**（原 `Photo-cull-GeRE-for-win-release`）是 **[`GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio)** 面向 **Windows 11（`x86_64`）+ NVIDIA CUDA（RTX）+ Microsoft Edge WebView2** 平台的原生架構文件、多機身真實原片基準報告與過渡發佈倉庫。

底層採用 **Win32 大小核精確排程（`W0–W3`）**、**9 組與主程式 100% 色彩對齊的融合 NVRTC CUDA C 匯出核心**、**ONNX Runtime CUDA 960px 並行人臉/人眼偵測池**與 **Edge WebView2 `RGBA16F` 即時暗房**，同時完整保留五語介面（`zh-CN / zh-TW / en / ja / ko`）、記憶卡 `DCIM` 100% 零寫入保護，以及與獨立光譜膠片暗房 **[`GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film)**（GPLv3）的跨程序隔離協定。

## 實機驗證重點（i9-13900KF + RTX 4090）

- **多機身選片吞吐**：913 張真實原片（23.49 GB：徠卡 M11、索尼 α1 II、松下等）全鏈路篩選僅 **`31.46 s`（`29.02 張/秒`）**。
- **融合 NVRTC CUDA 全解析度匯出**：徠卡 60.4MP `.DNG` **`102.41 ms`**（`uint8`）/ **`151.28 ms`**（`uint16`），與主程式 CPU / Apple Metal 精度達 **`94–148 dB`**。
- **CUDA 光譜膠片管線**：`54/54` `--real` 對齊測試全數通過，60.4MP `.DNG` 完整光譜匯出 **`4.22 s`**。
- **免裝 CUDA Toolkit**：環境內建 CUDA 12.9 執行期 DLL；無 NVIDIA 顯示卡時自動平滑退回多核心 CPU。

## 家族倉庫與文件導覽

- 公開總樞紐：[`GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio) · **Windows 公開倉：[`GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win)** *(本倉)*
- 私有原始碼：[`GeRE-Studio-Core`](https://github.com/Hastin-moe/GeRE-Studio-Core) · [`GeRE-Studio-Win-Core`](https://github.com/Hastin-moe/GeRE-Studio-Win-Core)
- 獨立膠片暗房（GPLv3）：[`GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film) · 舊外掛封存：[`GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)
- [倉庫說明](仓库说明.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [多機身基準 (`docs/BENCHMARK_WIN.md`)](docs/BENCHMARK_WIN.md) · [2026-12-06 審查報告 (`docs/MODIFICATION_REPORT_2026-12-06.md`)](docs/MODIFICATION_REPORT_2026-12-06.md) · [CHANGELOG.md](CHANGELOG.md)

## 授權條款

專有軟體（`Copyright (c) 2026 Hastin-moe. All rights reserved.`，見 [LICENSE](LICENSE)）。獨立膠片暗房以 **GPL-3.0-or-later** 授權並保持嚴格程序隔離。
