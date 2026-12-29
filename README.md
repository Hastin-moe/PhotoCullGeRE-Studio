# PhotoCullGeRE Studio（仅 Windows 11 · 高功耗 NVIDIA 工作站文档与基准枢纽）

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**PhotoCullGeRE Studio**（原 `GeRE-Studio-Win`）是 **PhotoCull 家族高功耗桌面层（`> 140W`）** 面向 **Windows 11（`x86_64`）+ NVIDIA RTX CUDA + Microsoft Edge WebView2** 平台的唯一公开文档、多机身实测基准报告与发布枢纽（macOS Studio 路线已于 `2026-12-28` 取消，轻薄本 `≤ 140W` Windows + macOS 双端由独立并行项目 [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) 专职承担）。

> **全生态总规划与编年史**：完整三层功耗定位、`Wave W2.0 / W2.5` 高功耗 NVIDIA 辅助筛选路线、公开协议 `Protocol v1.1+` 与 `M0–M6` 演进思考请直接查阅官方只读总枢纽 **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)**。

本仓保留单端口本地网关、零色偏 CIE $L^*$ 暗房界面、五语本地化（`zh-CN / zh-TW / en / ja / ko`）、相机存储卡 `DCIM` 100% 零写入保护、承接移动端 [`PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) 的 `Schema 2` 单向入站接力，以及与独立开源物理光谱胶片暗房 **`GeRE-Film 2.0`** *(GPL-3.0-or-later，待双端验收后公开)* 的跨进程 `Protocol v1.1+` 100% 物理隔离；底层全面基于 **Win32 大小核精确调度（`W0–W3`）**、**CuPy 融合 NVRTC CUDA C 导出内核**、**ONNX Runtime CUDA 960px 并发人脸/人眼检测池**与 **Edge WebView2 `RGBA16F` 实时暗房**构建。

---

## 底层架构与实机验证表现（i9-13900KF + RTX 4090）

| 子系统 | Windows 11 + NVIDIA CUDA 架构 (`PhotoCullGeRE Studio`) | 实机验证结果 |
| :--- | :--- | :--- |
| **大小核调度与内存门控** | Win32 `GetLogicalProcessorInformationEx` 精确识别 P/E 核掩码（**`W0–W3`**）+ `GlobalMemoryStatusEx` | 913 张多机身真实原片（23.49 GB）全链路技术选片 **`31.46 s`（`29.02 张/秒`）** |
| **人脸与闭眼检测** | **960px 动态 32 对齐 ONNX Runtime CUDA 有界并发 Session 池**（按显存自适应 1–4 路） | 与 OpenCV `FaceDetectorYN` 框/眼点 **`0.0 px` 零偏差**，8 线程并发不串行无死锁 |
| **桌面宿主与实时暗房** | **`pywebview`（Edge WebView2）** + ANGLE WebGL2 `RGBA16F` 着色器（`~1.2 ms`） | 桌面宿主 `6/6` 自检全通，保留 39 款内置 3D LUT 与 sRGB 超色域警告 |
| **全尺寸色彩与 3D LUT 导出** | **9 组 100% 数学对齐的融合 NVRTC CUDA C 内核**（寄存器内一次完成白平衡/暗角/曲线/33³ 四面体 LUT/量化） | 徕卡 60.4MP `.DNG` **`102.41 ms`**（`uint8`）/ **`151.28 ms`**（`uint16`），vs CPU/Metal **`94–148 dB`** |
| **独立光谱胶片暗房 (`GeRE-Film`)** | 统一 `hal/xp.py`（CuPy CUDA + 自定义 `RawKernel` + `cuFFT`，独立进程零源码耦合） | **`54/54` `--real` 对齐测试全通**；60.4MP `.DNG` 光谱全精导出 **`4.22 s`** |
| **存储卡安全与视频归档** | Win32 卷标与卷根双路径识别 `DCIM` 100% 零写入保护 + 同盘硬链接 / 跨盘安全拷贝 `VIDEO/` 归档 | 全仓 AST 静态零 GPLv3 导入校验与 `DCIM` 零写入实测通过（`W1.2` 离线 21/21 全绿，待 RTX 4090 Day 3 新实机回执） |

---

## 系统要求（Windows 目标环境）

- **操作系统**：**仅 Windows 11 64 位**（推荐 Build 22000 及以上，系统自带 Edge WebView2 Runtime）。
- **显卡准入（`> 140W` 高功耗定位）**：面向 `Wave W2.0 / W2.5` NVIDIA 全 GPU 辅助筛选与本地离线 VLM 边车，正式推荐准入 **`NVIDIA RTX 4080` / `RTX 5070 Ti` 及以上等级 GPU（`≥ 16 GB VRAM`）**（驱动 ≥ 560，适配 `CUDA 12.8 / 12.9` 运行时，**无需单独安装庞大 CUDA Toolkit**）；无 N 卡环境保留平滑多核 CPU 自检回退。
- **内存**：最低 16 GB（`W1`）；处理 50–60MP 全画幅 RAW 与本地离线 VLM 推荐 32–64 GB 内存 + ≥ 16 GB 显存（`W2–W3`）。

---

## 全生态精简公开主仓与文档索引

| 仓库 | 定位说明 | 可见性 | 许可协议 |
| :--- | :--- | :---: | :---: |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** | **全生态五语只读总规划、公开协议 `v1.1+` 与 `M0–M6` 编年史总枢** | Public (只读) | 文档 CC BY 4.0 |
| **[`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)** *(本仓库)* | **高功耗桌面层（`> 140W` 仅 Win 11 RTX）公开文档、基准与发布仓** | Public | 专有许可 |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | 随身移动层（`3W–15W` iPadOS / iPhone Pro + Android）公测门户与 Pages | Public | 专有 / CC BY 4.0 |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | 独立并行低功耗双端桌面层（`≤ 140W` Win + macOS 轻薄本）展示仓 | Public | 专有（仅文档） |
| **`GeRE-Film`** *(待双端验收后公开)* | 独立自启动物理光谱胶片暗房（Mac Metal + Win CUDA，100% GPLv3 隔离） | 即将公开 | **GPL-3.0-or-later** |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | 前期离线四语人像拍摄策划指导工具（`0.4.0`） | Public | 独立配套 |

> 私有核心源码仓（`PhotoCullGeRE-Studio-Core`）及历史退役仓（`GeRE-Studio`、`GeRE-Studio-Core`、`GeRE-Changelog`、`GeRE-Film-Legacy`）均已私有归档，不在公开文档中挂出私有链接。

- [仓库说明](仓库说明.md) · [Windows 架构白皮书 (`ARCHITECTURE.md`)](ARCHITECTURE.md) · [多机身实测基准 (`docs/BENCHMARK_WIN.md`)](docs/BENCHMARK_WIN.md) · [2026-12-06 审查修改报告 (`docs/MODIFICATION_REPORT_2026-12-06.md`)](docs/MODIFICATION_REPORT_2026-12-06.md) · [移植指南 (`docs/PORTING_GUIDE.md`)](docs/PORTING_GUIDE.md) · [更新日志 (`CHANGELOG.md`)](CHANGELOG.md)

## 许可证与致谢

`PhotoCullGeRE Studio` 主程序文档归属专有软件体系（`Copyright (c) 2026 Hastin-moe. All rights reserved.`，见 [LICENSE](LICENSE)），整体工作流与独立并行项目 [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) 源自同一早期原型。配套独立胶片暗房 **`GeRE-Film`**（基于 Andrea Volpato 的 [spektrafilm](https://github.com/andreavolpato/spektrafilm)）采用 **GPL-3.0-or-later** 独立授权并与主程序保持 100% 物理隔离。
