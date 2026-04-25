<img width="4701" height="796" alt="AK cover - linkedin-company-01" src="https://github.com/user-attachments/assets/83dfd19b-e50c-49ab-b182-d155821c55a2" />


<div align="center">

```
    ___    __ __       ____  _____
   /   |  / //_/      / __ \/ ___/
  / /| | / ,<        / / / /\__ \
 / ___ |/ /| |  _   / /_/ /___/ /
/_/  |_/_/ |_| (_) /_____//____/
```

**Hệ điều hành nhúng mã nguồn mở**

*Chạy trên MCU, Linux, và chip tùy chỉnh — được xây dựng bởi cộng đồng, cho cộng đồng*

[![License](https://img.shields.io/badge/license-Apache--2.0-4f9cf0?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-ARM%20%7C%20RISC--V%20%7C%20Linux-7dd3aa?style=flat-square)](#kiến-trúc)
[![Community](https://img.shields.io/badge/community-open-f0a04f?style=flat-square)](#cộng-đồng)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

</div>

---

## Giới thiệu

**AK-OS** là dự án phi lợi nhuận cộng đồng xây dựng nền tảng firmware mã nguồn mở cho thiết bị nhúng — từ vi điều khiển 32-bit đến hệ thống Linux nhúng công nghiệp. Mục tiêu là tạo ra một hệ sinh thái hoàn chỉnh: kernel, HAL, ví dụ giáo dục, tài liệu tiếng Việt và tiếng Anh, phục vụ cả sinh viên lẫn kỹ sư sản phẩm.

| | |
|---|---|
| **Đa nền tảng** | ARM Cortex-M, RISC-V, Linux/POSIX — cùng một API, nhiều kiến trúc |
| **Kiến trúc module** | Kernel tối giản, bật/tắt từng tính năng qua Kconfig, từ 32 KB Flash đến hệ thống phức tạp |
| **Hoàn toàn mở** | Apache-2.0, không phí bản quyền, không lock-in vendor, cộng đồng kiểm soát hướng phát triển |
| **Hướng đến giáo dục** | Tài liệu từ bước đầu đến nâng cao, labs thực hành, workshop định kỳ |

---

## Kiến trúc

```
┌─────────────────────────────────────────────────────┐
│  L4  Applications                                   │
│       User firmware · Industrial apps · IoT agents  │
├─────────────────────────────────────────────────────┤
│  L3  Components / SDK                               │
│       Network · Filesystem · Crypto · Shell · OTA   │
├─────────────────────────────────────────────────────┤
│  L2  Drivers                                        │
│       Platform-agnostic · chỉ dùng periph API       │
├─────────────────────────────────────────────────────┤
│  L1  HAL / BSP                                      │
│       cpu/ · boards/ · SPI · UART · GPIO · I2C      │
├─────────────────────────────────────────────────────┤
│  L0  AK-OS Kernel                                   │
│       Scheduler · IPC · Threading · Timer · Memory  │
└─────────────────────────────────────────────────────┘
```

---

## Các repository

### Core

| Repository | Mô tả |
|---|---|
| [`ak-os`](ak-os) | Kernel chính: scheduler, IPC, threading, timer, memory management |
| [`ak-os-arch`](ak-os-arch) | Port layer: ARM Cortex-M, RISC-V, Linux/POSIX |
| [`ak-os-drivers`](ak-os-drivers) | Driver framework: platform-agnostic, chỉ dùng periph API |

### HAL / BSP

| Repository | Mô tả |
|---|---|
| [`hal-stm32`](hal-stm32) | HAL cho STM32 family — periph: SPI, UART, GPIO, I2C, ADC |
| [`hal-esp32`](hal-esp32) | HAL cho ESP32/ESP-IDF — bao gồm WiFi abstraction layer |
| [`hal-nrf52`](hal-nrf52) | HAL cho Nordic nRF52 series — BLE support |

### Giáo dục & tài liệu

| Repository | Mô tả |
|---|---|
| [`ak-os-examples`](ak-os-examples) | Ví dụ từ blink đến RTOS tasks, networking — điểm bắt đầu cho người mới |
| [`ak-os-labs`](ak-os-labs) | Bài lab có hướng dẫn từng bước, dùng cho workshop và khóa học |
| [`ak-os-docs`](ak-os-docs) | Tài liệu kỹ thuật đầy đủ (Docusaurus) — tiếng Việt + tiếng Anh |

### Hạ tầng

| Repository | Mô tả |
|---|---|
| [`ak-os-website`](ak-os-website) | Website cộng đồng — landing page, blog, bản đồ contributor |
| [`.github`](.github) | Issue templates, PR templates, CI workflows, CODEOWNERS chung |

---

## Bắt đầu nhanh

**1. Clone và cài toolchain**

```bash
git clone https://github.com/ak-os/ak-os.git
# Cài arm-none-eabi-gcc hoặc riscv64-unknown-elf-gcc
```

**2. Chạy ví dụ đầu tiên (không cần phần cứng)**

```bash
cd ak-os-examples/blink
make BOARD=qemu
make run
```

**3. Đọc tài liệu**

Xem [docs.ak-os.org](https://docs.ak-os.org) — bắt đầu từ mục *Getting Started* hoặc *Porting Guide*.

**4. Tham gia cộng đồng**

Đặt câu hỏi trên [Discord](#) hoặc [GitHub Discussions](../../discussions). Mọi cấp độ đều được chào đón.

---

## Đóng góp

AK-OS chào đón mọi hình thức đóng góp — từ báo lỗi, viết tài liệu, port HAL cho board mới, đến phát triển kernel. Không cần là chuyên gia.

| Hình thức | Hướng dẫn |
|---|---|
| **Báo lỗi** | Mở Issue với template có sẵn, cung cấp board, version, và bước tái hiện |
| **Port board mới** | Đọc [Porting Guide](https://docs.ak-os.org/porting), tạo `hal-<chip>` repo theo chuẩn |
| **Cải thiện tài liệu** | Sửa lỗi typo, dịch thuật, thêm ví dụ — PR vào [`ak-os-docs`](ak-os-docs) |
| **Phát triển core** | Đọc [`CONTRIBUTING.md`](CONTRIBUTING.md), gửi PR, review trong 7 ngày |

Xem [CONTRIBUTING.md](CONTRIBUTING.md) để biết chi tiết về quy trình và tiêu chuẩn code.

---

## Quản trị cộng đồng

AK-OS hoạt động theo mô hình **maintainer-driven open governance** — minh bạch, không phân cấp quá cứng, phù hợp dự án phi lợi nhuận.

**Nhóm bảo trì (Maintainers)**
- Review và merge PR vào nhánh `main`
- Chịu trách nhiệm từng module cụ thể, liệt kê trong [`CODEOWNERS`](.github/CODEOWNERS)
- Họp định kỳ hàng tháng (public meeting, ghi chép công khai)

**Quy trình quyết định**
- Thay đổi nhỏ: PR + 1 maintainer approve
- Thay đổi kiến trúc: RFC mở trên GitHub Discussions, 14 ngày lấy ý kiến cộng đồng
- Quyết định cuối do maintainer team sau khi tổng hợp phản hồi

**Ứng xử cộng đồng**  
Xem [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md). Tóm tắt: tôn trọng mọi cấp độ kinh nghiệm, phản hồi mang tính xây dựng, không phân biệt ngôn ngữ hay quốc gia.

---

## Cộng đồng

| Kênh | Mục đích |
|---|---|
| [Discord](#) | Thảo luận real-time, hỏi đáp kỹ thuật, thông báo release |
| [GitHub Discussions](../../discussions) | RFC, đề xuất kiến trúc, Q&A lưu trữ lâu dài |
| [Mailing list](#) | Thông báo release, bản tin tháng, sự kiện cộng đồng |

---

## Giấy phép

AK-OS được phát hành theo giấy phép [Apache License 2.0](LICENSE).  
Hoàn toàn mã nguồn mở, không phí bản quyền, phù hợp cho cả dự án cá nhân lẫn thương mại.

---

<div align="center">

*AK-OS Community · Phi lợi nhuận · Mã nguồn mở*

[docs.ak-os.org](#) · [Discord](#) · [GitHub Discussions](../../discussions)

</div>
