# ADR-0002 · 使用 Limine（Base Revision 6）启动

- **状态：** Baseline（Phase 0 设计基线）
- **日期：** 2026-12-19
- **相关：** [03 · 启动与平台](../design/03-boot-and-platform.md) · [工具链研究](../research/04-toolchain-testing-debugging.md)

## 背景

内核运行前需要固件初始化、长模式切换、页表、内存映射、模块装载与把控制权交给高半区内核。自写 bootloader 能完全掌控启动链，但对一个以学习 OS 机制为主的项目，会消耗大量精力在固件/UEFI 细节上，并增加 M0 的失败面。Limine 是活跃维护的 Limine 协议参考实现，支持 UEFI、x86-64、高半区内核、HHDM、内存映射、模块、RSDP 等信息；Base Revision 6 是研究时的当前基线（0–5 已 deprecated）。

## 决定

- 使用 **Limine**（官方 release，锁定版本与 SHA-256）与 **Limine Boot Protocol Base Revision 6**；不自行编写 bootloader，不在 v0.x 支持 Legacy BIOS 作为验收路径。
- 内核为非可重定位 ELF，链接在 ≥ `0xffffffff80000000` 的高半区；通过 Limine 请求获取 HHDM、内存映射、模块、可执行地址、RSDP、时间/熵等所需信息。
- 内核入口后尽早建立自己的 GDT/TSS/IDT/页表，并在复制所需信息后回收 bootloader-reclaimable 内存；长期运行不依赖 Limine 的页表或 GDT。
- `init` 与 initrd 作为 Limine 模块传入。内核只对启动镜像做最小 bootstrap ELF 装载（生产镜像只有 `init`；M2 测试构建可包含测试任务模块）；M3 起其余服务由用户态 loader 装载。
- 引导器版本、协议基线与响应行为在 M0 实测锁定；`limine` crate 与 Limine bootloader 成对验证，不追随模板中的旧版本或 `latest` 下载。

## 备选方案与取舍

| 方案 | 优点 | 不选的原因 |
|---|---|---|
| GRUB / Multiboot2 | 生态成熟、资料多 | 高半区与物理内存布局偏向传统；Multiboot2 的内存/页表信息有限；更偏 BIOS 时代教程 |
| `bootloader` crate（rust-osdev） | Rust 生态、文档多 | 设计取向/维护状态与 Limine 不同；Limine 的协议与特性（HHDM、模块、ACPI 指针等）更直接匹配目标 |
| 自写 UEFI stub + loader | 学习启动全链路、掌握控制权 | 需要 UEFI 协议、ELF 加载、页表与内存管理，足以成为独立大项目；会淹没 OS 核心学习目标；可作为 v1.0 后的扩展 |
| 仅 BIOS/GRUB | 旧教程直接 | 与目标 UEFI 环境不符，且不能覆盖现代固件 |

## 后果

**接受：** 启动信任根包含固件 + Limine；需要遵守 Limine 协议细节（请求标记、响应生命周期、HHDM 基址可变、GDT 在可回收内存等）；需要固定 bootloader 版本并处理协议/工具链漂移。

**获得：** M0 聚焦串口/入口/内存摘要；Limine 提供成熟的长模式、HHDM、模块与硬件信息；把“启动链”留作后续可选学习课题。

**风险：** Limine 更新/协议变化可能破坏兼容；模板可能过时。缓解：锁定 release、记录 SHA-256/版本、M0 冒烟、使用与 `limine` crate 0.6.x 成对实测的版本，禁止 `latest`。

## 验证与复核

- M0：QEMU/OVMF 启动，日志打印 Base Revision（期望 6）、bootloader 版本、HHDM、内存映射摘要；`limine` crate 的 `BaseRevision::is_supported()` 为真。
- M1：用自建页表接管并回收 bootloader 内存；确认没有遗留对 Limine GDT/页表的依赖。
- 若以后需要 Secure Boot/度量启动或自写 loader，先在本 ADR 上新增/取代决定。
