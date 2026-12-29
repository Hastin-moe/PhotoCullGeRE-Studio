# PhotoCullGeRE Studio（僅 Windows 11 · 高功耗 NVIDIA 工作站文件與基準樞紐）

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**PhotoCullGeRE Studio**（原 `GeRE-Studio-Win`）是 **PhotoCull 家族高功耗桌面層（`> 140W`）** 面向 **Windows 11（`x86_64`）+ NVIDIA RTX CUDA（推薦 `RTX 4080 / 5070 Ti+` · `≥ 16 GB VRAM`）+ Microsoft Edge WebView2** 平台的唯一公開文件、多機身真實原片基準報告與發佈倉庫（macOS Studio 路線已取消，輕薄筆電 `≤ 140W` 雙端由獨立並行專案 [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) 承擔）。

> **全生態唯讀總規劃與編年史**：[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)

底層採用 **Win32 大小核精確排程（`W0–W3`）**、**9 組 100% 色彩對齊的融合 NVRTC CUDA C 匯出核心**、**ONNX Runtime CUDA 960px 並行人臉/人眼偵測池**與 **Edge WebView2 `RGBA16F` 即時暗房**，同時保留五語介面、記憶卡 `DCIM` 100% 零寫入保護、行動端 [`PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) 的 `Schema 2` 單向入站接力，以及與獨立開源光譜膠片暗房 **`GeRE-Film 2.0`** *(GPL-3.0-or-later，待驗收後公開)* 的嚴格跨程序隔離協定。

## 實機驗證重點（i9-13900KF + RTX 4090）

- **多機身選片吞吐**：913 張真實原片（23.49 GB：徠卡 M11、索尼 α1 II、松下等）全鏈路篩選僅 **`31.46 s`（`29.02 張/秒`）**。
- **融合 NVRTC CUDA 全解析度匯出**：徠卡 60.4MP `.DNG` **`102.41 ms`**（`uint8`）/ **`151.28 ms`**（`uint16`），與主程式 CPU / Apple Metal 精度達 **`94–148 dB`**。
- **CUDA 光譜膠片管線**：`54/54` `--real` 對齊測試全數通過，60.4MP `.DNG` 完整光譜匯出 **`4.22 s`**。
- **免裝 CUDA Toolkit**：環境內建 CUDA 12.8 / 12.9 執行期 DLL；無 NVIDIA 顯示卡時自動平滑退回多核心 CPU。

## 生態公開倉庫與文件導覽

- 全生態唯讀總規劃：[`PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · **高功耗桌面公開倉：[`PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)** *(本倉)*
- 行動端公測門戶：[`PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) · 低功耗雙端桌面：[`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) · 人像企劃：[`portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance)
- 獨立膠片暗房（GPLv3）：**`GeRE-Film`** *(待雙端驗收後公開)*；私有核心源碼與退役舊倉均已私有歸檔。
- [倉庫說明](仓库说明.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [多機身基準 (`docs/BENCHMARK_WIN.md`)](docs/BENCHMARK_WIN.md) · [2026-12-06 審查報告 (`docs/MODIFICATION_REPORT_2026-12-06.md`)](docs/MODIFICATION_REPORT_2026-12-06.md) · [CHANGELOG.md](CHANGELOG.md)

## 授權條款

專有軟體（`Copyright (c) 2026 Hastin-moe. All rights reserved.`，見 [LICENSE](LICENSE)）。獨立膠片暗房以 **GPL-3.0-or-later** 授權並保持嚴格程序隔離。
