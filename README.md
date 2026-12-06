# GeRE-Studio-Win（Windows 11 + NVIDIA CUDA 版文档与基准枢纽）

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**GeRE-Studio-Win**（原 `Photo-cull-GeRE-for-win-release`）是 **[`GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio)** 面向 **Windows 11（`x86_64`）+ NVIDIA CUDA（RTX）+ Microsoft Edge WebView2** 平台的原生架构文档、多机身真实原片基准报告与过渡发布仓库。

与 macOS Apple Silicon 旗舰版共享同一套单端口本地网关、零色偏 CIE $L^*$ 暗房界面、五语本地化（`zh-CN / zh-TW / en / ja / ko`）、相机存储卡 `DCIM` 100% 零写入保护，以及与独立光谱胶片暗房 **[`GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film)**（GPLv3）的跨进程 `Protocol v1.1+` 隔离协议；同时将底层硬件层全面替换为 **Win32 大小核精确调度（`W0–W3`）**、**CuPy 融合 NVRTC CUDA C 导出内核**、**ONNX Runtime CUDA 960px 并发人脸/人眼检测池**与 **Edge WebView2 `RGBA16F` 实时暗房**。

---

## 跨平台底层架构映射与实机验证表现（i9-13900KF + RTX 4090）

| 子系统 | macOS Apple Silicon (`GeRE-Studio`) | Windows 11 + NVIDIA CUDA (`GeRE-Studio-Win`) | 实机验证结果 |
| :--- | :--- | :--- | :--- |
| **大小核调度与内存门控** | `sysctl`（`S0–S3`）+ `pthread` QoS + `vm_pressure` | Win32 `GetLogicalProcessorInformationEx` 精确识别 P/E 核掩码（**`W0–W3`**）+ `GlobalMemoryStatusEx` | 913 张多机身真实原片（23.49 GB）全链路技术选片 **`31.46 s`（`29.02 张/秒`）** |
| **人脸与闭眼检测** | Apple Vision ANE + 960px YuNet 回填 | **960px 动态 32 对齐 ONNX Runtime CUDA 有界并发 Session 池**（按显存自适应 1–4 路） | 与 OpenCV `FaceDetectorYN` 框/眼点 **`0.0 px` 零偏差**，8 线程并发不串行无死锁 |
| **桌面宿主与实时暗房** | `PyObjC` + Apple `WKWebView` | **`pywebview`（Edge WebView2）** + ANGLE WebGL2 `RGBA16F` 着色器（`~1.2 ms`） | 桌面宿主 `6/6` 自检全通，保留 39 款内置 3D LUT 与 sRGB 超色域警告 |
| **全尺寸色彩与 3D LUT 导出** | MLX Metal 分条导出（60.1MP `.DNG` `718.5 ms`） | **9 组与主程序 100% 数学对齐的融合 NVRTC CUDA C 内核**（寄存器内一次完成白平衡/暗角/曲线/33³ 四面体 LUT/量化） | 徕卡 60.4MP `.DNG` **`102.41 ms`**（`uint8`，较 Mac 快 `7.0×`）/ **`151.28 ms`**（`uint16`），vs Metal **`109–148 dB`** |
| **独立光谱胶片暗房 (`GeRE-Film`)** | MLX Metal + CoreImage RAW | 统一 `hal/xp.py`（CuPy CUDA + 自定义 `RawKernel` + `cuFFT`） | **`54/54` `--real` 对齐测试全通**；60.4MP `.DNG` 光谱全精导出 **`4.22 s`** |
| **存储卡安全与视频归档** | APFS `clonefile` + `DCIM` 零写入 | Win32 卷标识别 `DCIM` 100% 零写入保护 + 同盘硬链接 / 跨盘安全拷贝 `VIDEO/` 归档 | 双进程 `Protocol v1.1` CUDA 交接与存储卡零写入实测通过 |

---

## 系统要求（Windows 目标环境）

- **操作系统**：Windows 11 64 位（推荐 Build 22000 及以上，系统自带 Edge WebView2 Runtime）。
- **显卡（推荐）**：NVIDIA GeForce RTX 20 / 30 / 40 / 50 系列（驱动 ≥ 560；运行环境内自带 CUDA 12.9 运行时 DLL，**无需用户单独安装庞大的 CUDA Toolkit**）。无 NVIDIA 显卡的机器自动平滑回退至多核 CPU 管线（`--selftest` 不报错）。
- **内存**：最低 16 GB（`W1`）；处理 50–60MP 全画幅 RAW 推荐 32–64 GB 内存 + ≥ 12 GB 显存（`W2–W3`）。

---

## GeRE-Studio 家族仓库与文档索引

| 仓库 | 定位说明 | 可见性 | 许可协议 |
| :--- | :--- | :---: | :---: |
| [`Hastin-moe/GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio) | 家族跨平台（macOS + Windows）统一文档、架构白皮书与发布总枢纽 | Public | 专有许可 |
| [`Hastin-moe/GeRE-Studio-Core`](https://github.com/Hastin-moe/GeRE-Studio-Core) | 主程序统一跨平台私有核心源码仓 | Private | 专有许可 |
| **[`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win)** *(本仓库)* | **Windows 11 + NVIDIA CUDA 专项文档、多机身基准测试与过渡发布仓** | Public | 专有许可 |
| [`Hastin-moe/GeRE-Studio-Win-Core`](https://github.com/Hastin-moe/GeRE-Studio-Win-Core) | Windows 过渡期私有适配源码仓（逐步并入 `GeRE-Studio-Core`） | Private | 专有许可 |
| [`Hastin-moe/GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film) | 独立自启动物理光谱胶片暗房工作站（Mac Metal + Win CUDA 单仓统一） | Private | **GPL-3.0-or-later** |
| [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) | 早期插件模式公开历史归档仓（含 `win-cuda-port` 历史分支） | Public | **GPL-3.0-or-later** |

- [仓库说明](仓库说明.md) · [Windows 架构白皮书 (`ARCHITECTURE.md`)](ARCHITECTURE.md) · [多机身实测基准 (`docs/BENCHMARK_WIN.md`)](docs/BENCHMARK_WIN.md) · [2026-12-06 审查修改报告 (`docs/MODIFICATION_REPORT_2026-12-06.md`)](docs/MODIFICATION_REPORT_2026-12-06.md) · [移植指南 (`docs/PORTING_GUIDE.md`)](docs/PORTING_GUIDE.md) · [更新日志 (`CHANGELOG.md`)](CHANGELOG.md)

## 许可证与致谢

`GeRE-Studio-Win` 主程序文档归属专有软件体系（`Copyright (c) 2026 Hastin-moe. All rights reserved.`，见 [LICENSE](LICENSE)），整体工作流致敬 [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)。配套独立胶片暗房 [`GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film)（基于 Andrea Volpato 的 [spektrafilm](https://github.com/andreavolpato/spektrafilm)）采用 **GPL-3.0-or-later** 独立授权。
