# PhotoCullGeRE Studio (Windows 11 전용 · 고전력 NVIDIA 워크스테이션)

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어**

**PhotoCullGeRE Studio**(구 `GeRE-Studio-Win`)는 PhotoCull 생태계의 고전력 데스크톱 계층(`> 140W`, Windows 11 `x86_64` 전용, `RTX 4080 / 5070 Ti+` `≥ 16 GB VRAM` 권장) 아키텍처 문서, 실사 벤치마크 및 공개 릴리스 허브입니다(macOS Studio는 종료되었으며 `≤ 140W` 저전력 Win/macOS는 독립 병행 프로젝트 [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)가 담당합니다).

Win32 P/E 코어 스케줄링(`W0–W3`), **9종 융합 NVRTC CUDA C 내보내기 커널**, **960px 병렬 ONNX Runtime CUDA YuNet 검출 풀**, Edge WebView2 `RGBA16F` 암실을 갖추었으며, 5개 국어 UI·`DCIM` 100% 제로 쓰기 보호·모바일 [`PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE)의 `Schema 2` 단방향 인계 수신·독립 GPLv3 분광 필름 암실 **`GeRE-Film 2.0`** *(공개 예정)* 과의 프로세스 분리를 유지합니다.

## 실기 검증 하이라이트 (i9-13900KF + RTX 4090)

- **멀티 카메라 고속 셀렉트**: 실사 원본 913장(23.49 GB) **`31.46 s`(`29.02장/초`)** 처리.
- **융합 NVRTC CUDA 풀 해상도 내보내기**: Leica 60.4MP `.DNG` **`102.41 ms`**(`uint8`) / **`151.28 ms`**(`uint16`), Apple Metal 대비 정밀도 `109–148 dB`.
- **CUDA 분광 필름 현상**: `54/54` `--real` 테스트 전원 통과, 60.4MP `.DNG` 분광 내보내기 **`4.22 s`**(별도 CUDA Toolkit 불필요, 비 NVIDIA PC는 자동 CPU 폴백).

- [저장소 안내 (`仓库说明.md`)](仓库说明.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [실사 벤치마크 (`docs/BENCHMARK_WIN.md`)](docs/BENCHMARK_WIN.md) · [2026-12-06 감사 수정 보고서 (`docs/MODIFICATION_REPORT_2026-12-06.md`)](docs/MODIFICATION_REPORT_2026-12-06.md) · 마스터 로드맵: [`PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · 모바일: [`PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) · 저전력 데스크톱: [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)

## 라이선스

독점 소프트웨어(`Copyright (c) 2026 Hastin-moe. All rights reserved.` — [LICENSE](LICENSE) 참조). 연동 필름 암실(`GeRE-Film`)은 독립된 **GPL-3.0-or-later** 프로그램입니다.
