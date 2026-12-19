# Hills OS 平台与内存研究（01）：x86-64 启动、Limine、特权级与地址空间

- **研究日期**：2026-12-19
- **范围**：Hills OS 的 x86-64 / UEFI / QEMU q35 + OVMF / Limine 启动链；Limine 协议能提供与不能提供的内容；CPU 特权级、GDT/TSS/IDT、异常与中断、系统调用入口；分页、地址空间、W^X/NX/SMEP/SMAP、物理内存与内核堆。不展开文件系统、设备驱动、IPC 语义与调度策略。
- **资料状态**：2026-12-19 联网检索并阅读一手资料；版本敏感信息可能变化。Limine 以 protocol trunk（Base Revision 6）和 Limine v12.12.0（2026-12-16）为准；UEFI 2.11（当前最新）；Intel SDM version 093（页面更新 2026-12-17）；Linux 文档 7.4.0-rc7。uefi.org 与 wiki.osdev.org 对自动抓取返回 403，因此 UEFI 正文用 UEFI Forum 官方规范源码仓库核对，OSDev 页面用其内容镜像核对；正文仍给官方地址。
- **标注约定**：**[事实]** 指规范、官方文档或官方源码直接陈述；**[建议]** 是基于事实的工程推论、尚未在 Hills OS 验证；**[未验证]** 是本次没有构建、运行或实测的事项。
- **边界**：本次研究没有编译或运行 Hills OS，也没有修改实现文件；所有 M0/M1 验收项都是待执行计划，不是已完成结果。现有设计基线见 [03 · 启动与平台](../design/03-boot-and-platform.md) 与 [04 · 内存管理](../design/04-memory-management.md)。

## 1. 问题背景

Hills OS 暂定从零构建、面向学习与工程实践的操作系统：x86-64、UEFI、QEMU q35 + OVMF、Limine、Rust 内核、能力微内核 + 用户态服务。这个组合把固件交互、ELF 装载和最初的 page table 建立交给 Limine，但**没有**替内核建立异常入口、地址空间隔离、物理帧分配器或系统调用能力。

需要回答四个问题：哪些机制可以让 Limine 可靠地提供；哪些必须由 Hills 内核在入口后自己接管；这些接管动作的最小正确顺序与可验证标准是什么；以及为“学习 UEFI/启动”而自写 bootloader 是否值得。本文同时对现有设计文档中与规范不一致的表述给出核对意见。

## 2. 关键结论摘要

1. **Limine 是以最小启动成本到达可观测内核的合理选择。** Limine 既是 bootloader 也是 Limine protocol 的 reference implementation；协议当前为 Base Revision 6（0–5 已 deprecated），内核须在 `≥ 0xffffffff80000000` 的高半区。**[建议]** M0–M2 固定 Limine 版本并请求 Base Revision 6，同时检查 tag 是否被接受；不要消费 trunk。
2. **Limine 不是安全边界，也不是内核初始化器。** 入口时 `IF=0`、IDT/TSS 未建立、GDT 在 bootloader-reclaimable 内存；HHDM 映射是 supervisor **RWX**；W^X、NX、SMEP/SMAP、异常入口和系统调用全部由内核负责。
3. **HHDM 是内核访问物理内存的启动期窗口，不是内核堆。** 其基址由 Limine 选择且可能随机化，必须通过 HHDM request 获取；Base Revision 6 下它只映射特定 memory map 类型，不覆盖 `RESERVED`/`BAD_MEMORY`，也不覆盖任意 MMIO。
4. **必须尽早用自建页表替换 Limine 页表后再回收 bootloader 内存。** Limine 的页表、GDT、入口栈、响应结构和 module 描述符都位于 `BOOTLOADER_RECLAIMABLE`；读取并复制响应、自建 GDT/TSS/IDT、切换 CR3，是释放该区域的先决条件。
5. **`syscall` 不切换栈。** 必须用 `SWAPGS` + per-CPU 数据加载内核栈、保存用户 RSP；`SYSRET` 对非 canonical RCX 会触发 #GP。TSS.RSP0 只服务经由 IDT 的权限切换，不能替代 syscall 的栈切换。
6. **W^X 依赖页表策略与 WP/NX，不依赖 bootloader 善意。** 需要保持 `CR0.WP=1`、`EFER.NXE=1`，按段设置 `RX`/`R`/`RW+NX`，把 HHDM、栈、堆、MMIO 标为 NX；SMEP/SMAP 在 CPUID 支持时开启，用户拷贝显式 `stac`/`clac`。
7. **物理内存与内核堆是两套独立机制。** 帧分配器只从 Limine 的 `USABLE`（以及满足条件后的 reclaimable）取帧；内核堆是内核高半区由帧支持的虚拟区域。不要从 HHDM 切一块当堆；响应容器在复制前不能释放。
8. **自写 UEFI stub 是学习项目，不是当前关键路径。** 它能提供完全控制和学习价值，但要重做 PE/COFF 装载、GOP、GetMemoryMap/ExitBootServices 竞态、ELF、页表、ACPI/RSDP 与签名；在 M0–M2 阶段应优先使用 Limine，把自写 stub 留作独立 spike。`bootloader` crate 是实验性 Rust 方案，和教程耦合更深，不作为首选。

## 3. x86-64 启动链与 UEFI 角色

### 3.1 复位到 Limine

- **[事实]** UEFI 2.11 的启动模型是：固件初始化平台后，Boot Manager 按启动项加载并执行 UEFI image；OS loader 是一类 UEFI application，可用 firmware 的 boot services 访问设备与内存。x64 入口由 `EFI_IMAGE_ENTRY_POINT` 定义，参数 `EFI_HANDLE ImageHandle` 与 `EFI_SYSTEM_TABLE *SystemTable`，调用约定遵循 UEFI x64 binding（RCX/RDX/R8/R9 整数参数、shadow space、调用前 16 字节对齐）。（[UEFI 2.11 §2.3.4/§4.1](https://uefi.org/specs/UEFI/2.11/)、[官方源码](https://github.com/UEFI/UEFI-Specification-Release/blob/main/source/02_Overview.rst)）
- **[事实]** Limine 的 UEFI 产物是合法 EFI application：`BOOTX64.EFI` 复制到 FAT ESP 的 `/EFI/BOOT`，即可由固件按启动项加载；它读取 FAT12/16/32 或 ISO9660 上的 `limine.conf`，再加载 kernel 与 modules。UEFI 下 `limine-bios.sys` 不需要；hybrid ISO/BIOS 仅是可选路径。（[Limine USAGE](https://github.com/Limine-Bootloader/limine/blob/trunk/USAGE.md)、[README](https://github.com/Limine-Bootloader/limine)）
- **[事实]** OVMF 是 edk2 的 QEMU UEFI 固件；推荐用 `-pflash` 提供可变 NVRAM，`-bios` 只部分模拟 UEFI variables 且可能在重启后丢失；Secure Boot 需要 `-D SECURE_BOOT_ENABLE` 构建并用 pflash。QEMU `q35` 是 QEMU 的 ICH9/PCIe 机器类型；Limine Rust template 的 x86-64 UEFI 运行目标使用 `-M q35` + `ovmf-code-x86_64.fd` pflash。（[OVMF README](https://github.com/tianocore/edk2/blob/master/OvmfPkg/README)、[Q35](https://wiki.qemu.org/Features/Q35)、[template GNUmakefile](https://github.com/jasondyoungberg/limine-rust-template/blob/trunk/GNUmakefile)）
- **[建议]** Hills 的 M0 链路只走 `OVMF → BOOTX64.EFI → hills-kernel`；把 OVMF 版本/构建配置、Limine 版本、`limine.conf` 和镜像布局纳入版本控制。不要同时支持 BIOS、PXE 或 Secure Boot，先确保一条可重复的 UEFI 路径。

### 3.2 UEFI x64 的 Boot Services 环境

- **[事实]** UEFI 2.11 规定 x64 boot-services 环境为：long mode 的 64-bit 子模式；paging 开启；UEFI memory map 定义的地址空间 identity mapped（某些区可能缺 W/X/R 属性）；flat selectors；中断默认开启（但除 timer 外不提供中断服务，驱动同步轮询）；至少 128 KiB 栈且 16 字节对齐；DF 清零，其余 flag 未定义；调用 `ExitBootServices` 后 boot services 不可用，runtime services 仍可能可用。（[UEFI 2.11 §2.3.4](https://github.com/UEFI/UEFI-Specification-Release/blob/main/source/02_Overview.rst)）
- **[事实]** `GetMemoryMap` 返回当前 map 的副本和 `MapKey`；`ExitBootServices(ImageHandle, MapKey)` 必须传入最新 key。规范明确：若 key 错误返回 `EFI_INVALID_PARAMETER`，必须重新 `GetMemoryMap` 再调用；在第一次 `ExitBootServices` 之后不应再调用除 memory allocation 之外的 boot service。成功后 loader 拥有可用内存；`EfiLoaderCode/EfiLoaderData/EfiBootServicesCode/EfiBootServicesData` 可视为空闲，`EfiRuntimeServicesCode/Data` 必须保留。（[UEFI 2.11 §7.2 `GetMemoryMap`、§7.4.6 `ExitBootServices`](https://github.com/UEFI/UEFI-Specification-Release/blob/main/source/07_Services_Boot_Services.rst)）
- **[事实]** `GetMemoryMap` 的 descriptor 大小由 `DescriptorSize` 返回，可能大于当前结构体；buffer 太小时返回 `EFI_BUFFER_TOO_SMALL`，并且新分配 buffer 可能继续改变 map，因此实现应多留余量并按 `DescriptorSize` 迭代。UEFI 内 memory map 由固件拥有，直接调用 boot services 期间只能使用自己显式分配的内存。（同上）
- **[事实]** UEFI runtime services 在 `ExitBootServices` 后若要以虚拟地址调用，需由 OS loader 用 `SetVirtualAddressMap` 为所有 runtime range 提供虚拟地址；此调用只能成功一次，且须在物理映射下调用。Limine 不替内核做这一步。**[建议]** 按现有 Hills 设计，v0.x 不使用 UEFI Runtime Services，用 ACPI reset/shutdown 或 QEMU 退出替代。
- **[建议]** 若未来自写 stub：把 `GetMemoryMap → ExitBootServices` 实现为“短重试循环”，期间不做其它会改变 map 的分配；不要依赖固定 descriptor 大小（`EFI_MEMORY_DESCRIPTOR` 可变长）；进入内核前把 `EFI_SYSTEM_TABLE`/runtime 信息复制到 kernel-owned 内存。

### 3.3 Limine 在 UEFI 链中的责任边界

- **[事实]** Limine 负责：读配置、从受支持文件系统加载 ELF kernel/modules、建立高半区映射与 HHDM、读取需要的固件信息（RSDP/SMBIOS/EFI system table 等）、设置初始 CPU/APIC 状态、必要时启动 AP、退出 boot services、跳转到 kernel entry。（[Limine Protocol](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)、[USAGE](https://github.com/Limine-Bootloader/limine/blob/trunk/USAGE.md)）
- **[事实]** Limine 不替内核安装 IDT/TSS、不提供中断处理/调度/物理分配器/堆，也不调用 `SetVirtualAddressMap`；它只交出一个仍处于“bootloader 初始环境”的长模式内核。`IF=0` 时内核可以安全地做早期初始化，直到自己的 IDT/TSS 准备好。（同上；见 §4.3）

## 4. Limine Boot Protocol：能提供什么、不能提供什么

### 4.1 Request/response、Base Revision 与 linker 约定

- **[事实]** 协议采用嵌入式 request/response：kernel 在镜像中放置 request 结构，bootloader 填写 response；所有未特别注明的非空指针都带 HHDM offset。响应及关联数据位于 `BOOTLOADER_RECLAIMABLE` 内存。Base Revision 0–5 已 deprecated，当前最高为 6；请求 revision 通过 3 个 64-bit 的 Base Revision tag 表达，若 bootloader 不支持请求的 revision，它可能在较低 revision 下启动且保留 tag 第三项非零，因此 kernel 必须检查 `[2] == 0`（`LIMINE_BASE_REVISION_SUPPORTED`）。（[Protocol §Base Revisions/General Notes](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)）
- **[事实]** Base Revision ≥ 2 时 request delimiters（start/end marker，8 字节对齐）必须被尊重；Base Revision 0 的 `.limine_reqs` section 查找已废弃。Rust template 使用 `.requests_start_marker`、`.requests`、`.requests_end_marker` 三个 linker section，并要求 `#[used]` + linker `KEEP`；若 request 被链接器丢弃或落在 marker 外，bootloader 不会响应。（Protocol；[template linker script](https://github.com/jasondyoungberg/limine-rust-template/blob/trunk/kernel/linker-x86_64.ld)）
- **[事实]** 协议没有强制可执行文件格式，但强烈推荐 ELF；仅支持 64-bit little-endian 机器。Limine v12.12.0 是 2026-12-16 的最新 release；社区 `limine` Rust crate 0.6.5 的 `BaseRevision::MAX_SUPPORTED = 6`；Limine Rust template 的 `kernel/Cargo.toml` 目前仍写 `limine = "0.5"`，直接沿用会与 Base Revision 6 不一致，必须升级并重测。**[未验证]** 该组合在当前工具链上的实际编译/启动。
- **[建议]** 把 request 做成小型 `boot` 模块：`BaseRevision`、`BootloaderInfo`、`FirmwareType`、`PagingMode`、`HHDM`、`Memmap`、`ExecutableAddress`、`Modules`、`RSDP`、`StackSize`；M0 先不请求 MP、Framebuffer、Entropy。所有 request 只放在 marker 之间，用 `readelf -S`、linker map 等自检确认 `.requests` 存在。

### 4.2 提供的能力与不能提供的能力

| 需求 | Limine 提供 | Hills 内核仍须负责 |
|---|---|---|
| 内核 ELF 装载与高半区映射 | 按 ELF `PT_LOAD` 权限映射，entry=`RIP`；非 relocatable 可执行文件须自行链接到 `≥ 0xffffffff80000000` | 校验自己的链接边界；按段重建映射；替换页表 |
| HHDM | 返回 `offset`；按 memory map 区域映射（Rev 6 含 Usable、Bootloader-reclaimable、Executable/Modules、Framebuffer、Reserved-mapped、ACPI-reclaimable、ACPI-NVS），WB 除 framebuffer 外，**supervisor RWX** | 读取 offset，不写死；最终映射改为 RW+NX；不要用它访问未映射的 `RESERVED`/MMIO |
| 物理内存布局 | `limine_memmap_response`：排序的条目与 type；usable/reclaimable 4 KiB 对齐；Useable 不与其它项重叠 | 帧分配器、预留区、回收顺序、清零、并发与统计 |
| 模块（init/initrd） | `limine_file`：`address`（HHDM 虚拟）、size、path、string、对齐/归属；只负责装载，不解析格式 | 解析 ELF/tar、校验边界/权限、复制响应、决定模块角色 |
| Framebuffer | `framebuffer`（address、width/height、pitch、bpp、masks、可选 EDID、modes、rotation）；Rev 6 下 HHDM 中 WC | 仅用于显示；处理 pitch/色深/rotation；不做设备驱动 |
| ACPI | `RSDP` request；Rev ≥4 时 ACPI tables 有映射；Rev 6 返回虚拟地址 | ACPI table 解析（XSDT、MADT、FADT 等）；`ACPI_RECLAIMABLE` 的回收时机 |
| 初始 CPU/平台状态 | GDT（基础段）、64-bit long mode、paging、APIC/PIC/IOMMU 的初始清理、`rsp` 启动栈、可选 MP | 自建 GDT/TSS/IDT、IST、syscall MSR、LAPIC timer、per-CPU 数据、用户态 |
| W^X / SMEP / SMAP | 不提供；`PT_LOAD` 权限只影响内核自身映射 | 页表权限策略、WP/NX、SMEP/SMAP、用户内存访问审计 |
| 内存分配/堆 | 不提供 | 物理帧分配器、内核堆、页表页、guard page |
| 进程/用户态/init | 不提供 | 用户页表、ELF loader、权限/能力空间、iretq、syscall ABI |

- **[事实]** 特别容易误用的两点：`LIMINE_MEMMAP_EXECUTABLE_AND_MODULES` 与 `FRAMEBUFFER` 条目只是示意，不能用来取 kernel/module/framebuffer 的地址；必须分别使用 `ExecutableAddress`/`Module`/`Framebuffer` feature。（[Protocol §Memory Map](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)）
- **[事实]** 模块的 `limine_file.address` 在实际 Limine 实现中是 `phys + direct_map_offset`（`reported_addr()` 给所有响应指针加 HHDM offset），符合协议“默认指针已加 HHDM”的约定；路径、字符串、响应容器同样在 HHDM/bootloader-reclaimable 中。HHDM 映射本身可写，模块页没有硬件只读保护；**[建议]** 内核应把模块作为只读输入，不能把“来自 module”当作已认证数据。（[Protocol](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)、[limine.c `get_file`/`reported_addr`](https://github.com/Limine-Bootloader/limine/blob/trunk/common/protos/limine.c)）
- **[事实]** 只有 request 中包含 MP feature 时，Limine 才会启动并 park AP；AP 可通过原子写 `limine_mp_info.goto_address`（release 或更强语义）释放，入口参数为指向自身 `limine_mp_info` 的指针（RDI），栈大小遵循 `StackSize`；BSP 的 `goto_address` 为 NULL，且入口时 `extra_argument` 等字段已定义。M0 不请求 MP，则只有 BSP 被使用。（[Protocol §MP](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)）
- **[建议]** HHDM 只用来做 `phys → virt` 访问：读页表、写页表、读模块、走到 `RSDP`/ACPI 表、访问 framebuffer。不要从 HHDM 区域分配内核堆对象；不要在 HHDM 上执行代码；不要把 `hhdm_offset + 任意物理地址` 当万能等式，先确认该物理范围属于 Limine 已映射的 memory map 类型。

### 4.3 x86-64 入口状态（Base Revision 6 / 5+）

- **[事实]** `RIP` 为 ELF entry；`CS=0x28`、`DS/ES/SS/FS/GS=0x30`，指向 64-bit code/data descriptor；GDT 在 bootloader-reclaimable 内存，至少含 null、16/32/64-bit code/data 项；除 `rsp` 外的通用寄存器为 0，`rsp` 另行指向启动栈。`rsp` 指向 bootloader-reclaimable 中至少 64 KiB 的栈顶部（可用 `StackSize` 请求加大），栈上已压入一个无效返回地址 0。（[Protocol §Machine State at Entry](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)）
- **[事实]** `IF=0`、`VM=0`、`DF=0`，其余 RFLAGS 未定义；Rev ≥5 时 `RFLAGS=0x2`。`CR0` 的 PE/ET/WP/PG 与 `CR4.PAE` 已置位；`EFER.LME/LMA` 已置位，NX 可用时 `EFER.NXE=1`；`LA57` 仅在请求且可用时启用。Rev ≥5 还保证其余 CR0/CR4/EFER 位清零；TR base=0/limit=0（无 TSS）；LDTR=NULL；IDTR base=0/limit=0（无有效 IDT）。（同上）
- **[事实]** 传统 PIC 的 IRQ 已全部屏蔽；I/O APIC 固定/Lowest Priority 项已屏蔽（Rev ≥5 还屏蔽 NMI/ExtINT）；Rev ≥5 禁用 Intel VT-d 与 AMD-Vi，LAPIC 已在各 CPU 上初始化（enabled、SVR=0x1FF、TPR=0，Fixed/Lowest/NMI/ExtINT 类型 LVT 已屏蔽）；`IF=0` 直到内核自己 `sti`。（同上）
- **[建议]** 入口汇编不要依赖 GDT/stack 常驻：第一步切到自己的 16 字节对齐栈（可先放 `.bss` 的 `boot_stack`），保存 `rsp`/启动信息，再调用 Rust；不要立刻 `sti`。M0 至少打印入口 `CS/SS/RFLAGS`、HHDM、memmap 摘要与 GDT/IDTR 状态，证明假设成立；然后在 M1 建立自己的 GDT/TSS/IDT 后才使用中断。

### 4.4 协议版本差异（对 x86-64 移植最关键的部分）

| Base Revision | 关键变化（对内核的影响） |
|---|---|
| 0 | 无 tag 时的默认；支持 `.limine_reqs`；有 identity map；HHDM 覆盖所有 memory map 区域；0–0x1000 永不用作 usable。 |
| 1 | 移除 `.limine_reqs` 与 identity map；HHDM 不再映射 `Reserved`/`Bad memory`。 |
| 2 | request delimiters 存在时必须遵守，而不再是 hint。 |
| 3 | HHDM 变为 restrictive（仅 Usable、Bootloader-reclaimable、Executable/Modules、Framebuffer）；移除默认 4 GiB 直接映射；0–0x1000 可标记 usable；`RSDP` 仅此版返回物理地址；SMBIOS/EFI system table 在 3/4 返回物理地址。 |
| 4 | HHDM 额外映射 Reserved-mapped、ACPI-reclaimable、ACPI-NVS；新增 `LIMINE_MEMMAP_RESERVED_MAPPED`；ACPI 表保证映射；`RSDP` 恢复虚拟地址。 |
| 5 | SMBIOS/EFI system table 恢复虚拟地址；EFI Runtime code/data 改为 Reserved-mapped；EFI system table 及其引用数据被映射；x86-64 控制寄存器、TR/IDTR、LAPIC、IOMMU 状态更严格定义。 |
| 6 | 主要改变 aarch64/riscv64/loongarch64 的入口状态；**x86-64 入口承诺沿用 Rev 5**；规范当前最高版本。 |

- **[建议]** Hills 只针对 Base Revision 6（x86-64 的关键保证来自 5+）；不写兼容 0–4 的 fallback。若 `BaseRevision::is_supported()` 为 false，直接打印实际 loaded revision 与 bootloader version 并停机；不要“凑合启动”。

## 5. 特权级、GDT/TSS/IDT、异常/中断与系统调用

### 5.1 保护环与 GDT

- **[事实]** x86-64 支持 CPL 0–3 四个特权环，OS 通常只用 Ring 0（内核）与 Ring 3（用户）；CPL 决定当前特权级，DPL/RPL 在访问检查中约束段与门。64-bit code descriptor 用 `L=1, D=0`，DPL=0/3；64-bit 模式下 CS/DS/ES/SS 的 base 被强制为 0、limit 不检查，FS/GS base 可由 MSR 设置（Limine 入口将其置 0）。（[Intel SDM Vol.1 §6.4/Vol.3A §3.4](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)、[OSDev Global Descriptor Table](https://wiki.osdev.org/Global_Descriptor_Table)）
- **[事实]** 长模式不再支持硬件任务切换，但 TSS 仍然必要：64-bit TSS descriptor 是 16 字节（`LTR` 装载并置 busy），TSS 保存 `RSP0/RSP1/RSP2`、7 个 IST 指针及 I/O permission bitmap；从低特权级通过 IDT 进入高特权级时 CPU 从 TSS 取新栈。（[Intel SDM Vol.3A §7.14.4–7.14.5、§10.2.3/§10.7](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)、[OSDev Task State Segment](https://wiki.osdev.org/Task_State_Segment)）
- **[事实]** 64-bit IDT 每项 16 字节、共 256 项；gate 含 target RIP、selector、P、DPL、type（interrupt/trap gate）和 5-bit IST index。中断门自动清 `IF`，trap gate 不清；经 IDT 进入时 CPU 压入至少 `SS:RSP,RFLAGS,CS:RIP`（64-bit 帧），有 error code 的异常额外压 error code；gate 的 IST index 非零时无条件切换到该 IST 栈，否则仅在 CPL 变化时从 TSS 取 `RSP0`；64-bit 模式下压栈宽度固定为 8 字节，并在压入前把 RSP 对齐到 16 字节。IRETQ 恢复该帧。（[Intel SDM Vol.3A §7.14](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)）
- **[建议]** M1 的 GDT 可用固定布局作为起点：`0x00` null；`0x08` kernel code (DPL0)；`0x10` kernel data (DPL0)；`0x18` user data (DPL3)；`0x20` user code (DPL3)；`0x28/0x30` 16-byte TSS descriptor。对应 `IA32_STAR = (0x10 << 48) | (0x08 << 32)`：SYSCALL 后 CS=0x08、SS=0x10；64-bit SYSRET 后 CS=0x23、SS=0x1b。必须用实际 CPU/模拟器测试该布局，并由 M1 自检验证 GDT/IDT/TSS 装载成功。
- **[建议]** 每个 CPU 一份 TSS 与 GS base；TSS.RSP0 指向当前线程内核栈顶（在上下文切换时更新），`#DF`/NMI/`#MC` 使用独立 IST 栈（`#DB`/`#GP` 可按需）；IDT 安装全 256 项并置于只读内核数据区；TSS I/O bitmap 不授予用户端口访问。不要把 TSS 放在会被回收的 Limine 内存中。

### 5.2 SYSCALL/SYSRET 路径（与中断路径分开）

- **[事实]** `SYSCALL` 在 64-bit 模式下：`RCX ← 下一条 RIP`、`RIP ← IA32_LSTAR`、`R11 ← RFLAGS`、`RFLAGS ← RFLAGS & ~IA32_FMASK`；`CS=STAR[47:32] & ~3`、`SS=STAR[47:32]+8`（强制 RPL0），描述符缓存用固定值；**不保存 RSP、不切换栈**。`SYSRET`：`RIP ← RCX`、`RFLAGS ← (R11 & 0x3C7FD7) | 2`；64-bit 返回时 `CS=(STAR[63:48]+16)|3`、`SS=(STAR[63:48]+8)|3`、**不修改 RSP**；RCX 非 canonical 时产生 #GP。需要 `IA32_EFER.SCE=1`；`IA32_LSTAR` 由 WRMSR 保证 canonical。（[Intel SDM Vol.2B `SYSCALL`/`SYSRET`](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)）
- **[事实]** `SWAPGS` 在 64-bit 模式下交换 `GS.base` 与 `IA32_KERNEL_GS_BASE`，供 syscall 入口取得内核数据结构；只能在 CPL0 使用。SYSCALL 入口没有内核栈，所以常规方案是：`swapgs` → 从 per-CPU 数据取内核入口栈/`current` → 保存用户 RSP 与 registers → 进入 Rust 分发；返回前恢复并 `swapgs`。NMI/异常可能落在 `swapgs` 与栈切换之间，因此 NMI/#DF/#MC 必须有 IST；M1 必须针对此路径做压力测试。（SDM Vol.2B `SWAPGS`；Vol.3A §7.14.5；[OSDev System Calls](https://wiki.osdev.org/System_Calls)）
- **[建议]** `IA32_FMASK` 至少清 `IF`、`TF`、`DF`、`AC`、`NT`、`IOPL`：`AC` 必须清，否则用户可通过 RFLAGS.AC 绕过 SMAP；`IF` 清保证入口不被中断。kernel syscall 入口保存 `RCX/R11`（被 SYSCALL 破坏）与用户 RSP；使用 `swapgs` 的前提是每个 CPU 的 GS base 已正确初始化，且从内核态 trap 不重复 swapgs。
- **[建议]** 返回用户前检查 `RCX`/`RSP` 的 canonical 与范围，并为 `#GP` 保留可用 IST 栈；不要在加载用户 RSP 后还允许普通中断（先清 IF，最后 SYSRET）；遵循 SDM 对“恢复用户 RSP 到 SYSRET 之间”的 NMI/#GP 建议。M1 先以 `int 0x80`（DPL=3 的 interrupt gate，硬件自动经 TSS.RSP0 切栈）做 ring3 过渡测试是可行的备选，但正式 ABI 应只保留一种；推荐最终用 `syscall/sysret`，不长期维护两套 ABI。
- **[建议]** ABI 可暂定 `rax`=syscall 号、`rdi/rsi/rdx/r10/r8/r9`=参数、`rax`=返回值，但必须注意 `rcx`/`r11` 被 SYSCALL 强制破坏，不能作为参数/返回；最终寄存器约定放到 `hills-abi` 冻结。用户指针必须先做 canonical/范围/映射检查，再经 `copy_from_user`/`copy_to_user`；SMAP 开启时用 `stac`/`clac` 包住受控拷贝。

## 6. 分页、地址空间、W^X、NX、SMEP/SMAP

- **[事实]** 4-level paging 条件：`CR0.PG=1`、`CR4.PAE=1`、`EFER.LME=1`、`CR4.LA57=0`；页表层为 PML4→PDPT→PD→PT，索引各 9 位，偏移 12 位；支持 4 KiB、2 MiB、1 GiB 页；48-bit 线性地址（最多 256 TiB）映射到最多 52-bit 物理地址。5-level 将线性地址扩展到 57 位，需要 CPU 支持 `LA57`；Hills M0/M1 明确不使用。（[Intel SDM Vol.3A §5.5](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)、[OSDev Setting Up Long Mode](https://wiki.osdev.org/Setting_Up_Long_Mode)）
- **[事实]** 页表项 bit 63 是 XD（execute-disable）；只有 `IA32_EFER.NXE=1` 时有效，否则是保留位；`CR0.WP=1` 使 supervisor 也不能写只读页（`CR0.WP=0` 时 Ring0 可写任意只读线性地址）。`CR4.SMEP`（CPUID.07H.00H:EBX[7]）禁止 supervisor 从 user-accessible 页取指；`CR4.SMAP`（CPUID.07H.00H:EBX[20]）禁止 supervisor 访问 user-accessible 数据，除非 `EFLAGS.AC=1`（可用 `stac`/`clac`）。（[Intel SDM Vol.3A §5.1.3/§5.1.4/§5.5](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)）
- **[事实]** Limine 在初始页表中把 kernel `PT_LOAD` 按 `PF_X/PF_W` 映射（read 总是允许），**但 HHDM 所在映射是 supervisor RWX**；它在 base revision ≥3 起不再默认 identity map 整个低 4 GiB。因此入口时并不满足 W^X 的直接映射要求。（[Protocol §Memory Layout at Entry/Caching](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)）
- **[建议]** Hills v0 的页保护策略至少如下（`S` 表示 U/S=0，`U` 表示 U/S=1）：kernel text `S,RX`；rodata `S,R,NX`；data/BSS、栈、heap `S,RW,NX`；HHDM `S,RW,NX`；framebuffer `S,RW,NX,WC`；MMIO 按设备 `UC/WC` 且 `S,NX`；用户 code `U,RX`（不写）、用户 data/heap/stack `U,RW,NX`；null 页与 guard 页不映射。所有 kernel 页 `U/S=0`；所有用户页 `U/S=1`；用户映射拒绝 `W+X`。
- **[建议]** M1 在自建页表中重做 HHDM：保留可达路径与正确物理映射，**设置 XD=1（NX）**，保留 RW，按设计文档初始 4 KiB 粒度（之后可测 2 MiB 大页）；对所有 kernel 数据/栈/堆同样 NX；确保 `CR0.WP` 保持 1、`EFER.NXE` 保持 1；在 CPUID 支持时开启 `CR4.SMEP` 与 `CR4.SMAP`（M2 前完成，M2 验证负向测试）。[未验证：QEMU CPU model 是否暴露这些位。]
- **[建议]** 每个任务一份 PML4；内核高半区顶层项在任务间共享（Ring3 无权访问），用户低半区独立；切换任务写 CR3 并做 TLB 失效（M6 之前单核；SMP 后需 shootdown/PCID 评估）。KPTI 预留为 M7 前后的后续设计，不进入 M0–M2；但地址布局要允许以后“用户 PML4 移除大部分内核映射”。（与 design/03 §4/§5 一致）
- **[建议]** SMAP 开启后，内核直接解引用用户指针会被 #PF 捕获；所有 `copy_from_user/copy_to_user` 必须先验证地址、长度、canonical、映射与权限，再 `stac`；`clac` 后绝不遗留 AC=1。用户页故障必须和内核故障分流（M2 前先统一 panic；M2 起用户故障终止任务）。[设计基线：design/04 §4.3/§7]

## 7. 物理内存与内核堆

- **[事实]** Limine memory map 的 type：`USABLE=0`、`RESERVED=1`、`ACPI_RECLAIMABLE=2`、`ACPI_NVS=3`、`BAD_MEMORY=4`、`BOOTLOADER_RECLAIMABLE=5`、`EXECUTABLE_AND_MODULES=6`、`FRAMEBUFFER=7`、`RESERVED_MAPPED=8`。条目按 base 排序；usable/bootloader-reclaimable 4 KiB 对齐且不与其它条目重叠；其它条目可能不对齐、可能重叠；Base Revision ≤2 时 0–0x1000 永不 usable；Base Revision ≥4 时 ACPI tables 保证落在 ACPI-reclaimable/ACPI-NVS/Reserved-mapped 区。（[Protocol §Memory Map](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)）
- **[事实]** Base Revision 6 下，HHDM 仅映射 Usable、Bootloader-reclaimable、Executable/Modules、Framebuffer、Reserved-mapped、ACPI-reclaimable、ACPI-NVS（不映射 Reserved/Bad memory）；所以“HHDM = 所有物理内存”不成立；“HHDM 可访问所有 RAM/固件区域”也不成立。HHDM 每次启动的 base 由 bootloader 决定，可能随机化；Limine CONFIG 的 `randomise_hhdm_base` 默认跟随 KASLR，而 KASLR 默认关闭。（[Protocol](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)、[CONFIG.md](https://github.com/Limine-Bootloader/limine/blob/trunk/CONFIG.md)）
- **[建议]** 初始帧分配器只把 `USABLE` 且不落入 kernel/module/启动信息/PageTable 的帧交给分配器；随后按顺序回收：先复制 boot info/响应/module 描述符到 kernel-owned 内存，再加载自建 GDT/TSS/IDT，再构建并切换自建页表，再回收 bootloader-reclaimable；`ACPI_RECLAIMABLE` 在 ACPI/MADT 等表解析完且无悬挂指针后才回收；`ACPI_NVS`、`RESERVED`、`BAD_MEMORY`、`FRAMEBUFFER` 永不作为普通帧；`RESERVED_MAPPED` 永不普通分配。即便 Rev ≥3 允许 0–0x1000 为 usable，也建议永久保留 page 0 以捕获 null deref。
- **[建议]** 04 文档已选择 buddy allocator（按 2 的幂次、阶 0=4 KiB、多区域、可合并）。研究结论与之兼容：数据结构必须支持多段 RAM、单帧与连续分配、清零、统计和溢出检查；M1 可先用更小的 bitmap 实现暴露同一接口，但最终 buddy 的元数据/最大阶/预留、double-free 检测需在 M1 自测。不要从 HHDM 直接切一块作为 heap；内核 heap 应在内核高半区的独立虚拟区，由帧分配器按需供给。
- **[建议]** 内核堆初版采用“页分配 + 空闲块链表”，M2 起对常用内核对象（capability、task、endpoint、page-table 元数据）加类型化 slab；堆必须有上限、统计、失败返回 `OutOfMemory`（用户请求触发的分配不能 panic），中断上下文不分配内存。Rust 侧启用 `alloc` 时需要 `#[global_allocator]`；OOM 行为、`alloc_error_handler` 和 `#[panic_handler]` 必须显式定义。Rust OSDev 的 heap/allocator 教程可作实现参考，但其 `bootloader` crate 的 `BootInfo`/`physical_memory_offset` 与 Limine 的 request/response 不同，不能直接照搬类型或启动代码。（[Rust OSDev Heap Allocation](https://os.phil-opp.com/heap-allocation/)、[Paging Implementation](https://os.phil-opp.com/paging-implementation/)）
- **[建议]** 为早期页表切换，在 `.bss` 中放固定大小、4 KiB 对齐的临时 PML4/PDPT/PD/PT 数组（M1 用），避免“还没有分配器就要分配页表页”的循环；分配器可用后，新页表页从帧分配器取得并清零。自建 GDT/TSS/IDT、入口栈、IST 栈、临时页表都必须在切换到新 CR3 前位于新映射中或静态可见的位置。

## 8. 启动流程建议：从复位到 init 用户态

| 阶段 | 执行者 | 必须发生的事 | 退出条件 |
|---|---|---|---|
| 0 复位/固件 | OVMF | UEFI 初始化；Boot Manager 加载 ESP 上的 `\EFI\BOOT\BOOTX64.EFI`（Limine） | 进入 Limine |
| 1 Load | Limine | 读 `limine.conf`，加载 kernel/modules，建页表/HHDM，读取 RSDP（按需 SMBIOS/EFI 表），退出 boot services | 跳转 kernel entry，`IF=0` |
| 2 入口 | Hills asm | 切自有栈，清零 BSS，保存启动参数，初始化 COM1，调用 `kmain` | 串口可输出，无堆分配 |
| 3 M0 | Hills kernel | 校验 Base Revision/EFI64/4-level；读 HHDM、memmap、Executable Address、模块；打印摘要与 CPUID；记录 HHDM 基址与 candidate kernel dynamic region | 可重复日志与自动退出；不触发异常 |
| 4 M1 内存/特权 | Hills kernel | 自建 GDT/TSS/IDT/IST；帧分配器；自建页表并切 CR3；复制响应后回收 bootloader 区；堆；W^X/NX；APIC/timer；异常自测 | 异常可控；帧/堆自测；W^X 负向测试通过 |
| 5 M1 syscall | Hills kernel | per-CPU GS、`IA32_STAR/LSTAR/FMASK`、`EFER.SCE`；ring3 过渡与 syscall 往返；`swapgs`/user stack 路径 | ring3 可受控进入/返回；非法 RIP/RSP 不 triple fault |
| 6 M2 init | Hills kernel + bootstrap loader | 从 `init` module 读 ELF64（ET_EXEC、静态）；建独立 PML4、用户段/栈/guard、能力空间；`iretq` | init 在 Ring 3 打出首条日志 |
| 7 启动完成 | init | init 用初始能力建立 root service manager / 其他服务；内核不再调用 UEFI runtime services | 首个能力服务/IPC 可用（M3+ 判定） |

- **[建议]** Limine 只负责装载 `init` 模块的原始字节；**不要**让 Limine 直接执行用户 ELF，也不要将 `init` 放在 HHDM 中直接运行。内核 bootstrap ELF loader 应校验 ELF64/ET_EXEC/静态/无 `PT_INTERP`、段范围与对齐，按 `RX/R/RW+NX` 映射后 `iretq`。M2 之前无需实现通用 ELF loader；M4 之后由用户态 procmgr/loader 接手（与 design/03 §3.4 一致）。
- **[建议]** 参考执行顺序：先 M0 的“入口观测量 + 串口日志 + panic 路径”，再 M1 的 GDT/TSS/IDT/IST、帧分配器、页表重建与 APIC timer；不要先写 heap 或用户态。M0 不请求 MP/Framebuffer/Entropy；M1 只以 BSP 为主，MP 请求留到 M6 前再启用（当前 Limine 源码中只有存在 MP request 才会启动 AP，见 §4 参考来源）。
- **[未验证]** 上述顺序是推荐方案，并未在 Hills OS 上实际执行；M0 的“自动退出”机制、串口断言文本、M1 的 APIC timer 与测试框架以 [08 · 测试与运维](../design/08-testing-and-operations.md) 为准。

## 9. 替代方案比较：Limine vs 自写 UEFI stub vs `bootloader` crate

| 方案 | 优点 | 代价与风险 | 结论 |
|---|---|---|---|
| **Limine（当前）** | reference implementation；UEFI+BIOS；FAT/ISO9660；ELF 装载、高半区映射、HHDM、帧缓冲、RSDP/SMBIOS/EFI 表、AP 启动（需 MP request）、Secure Boot 支持；协议文档化；release 活跃 | 外部依赖与协议 revision 演进；HHDM RWX；不替内核做 IDT/TSS/堆/进程；HHDM 基址随机化；需要处理 bootloader-reclaimable 生命周期 | **M0–M2 首选**；固定 release 与 Base Revision 6，不消费 trunk；把 Limine 类型封闭到 `boot` 模块 |
| **自写 UEFI stub** | 完全控制；可以按需设计地址布局、内存映射、measured boot；学习 UEFI/长模式的最佳材料；无 Limine 协议依赖 | 要重做 PE/COFF entry、GOP、GetMemoryMap/ExitBootServices 重试与 key 竞态、ELF loader、页表/HHDM、RSDP、KASLR、Secure Boot 签名；安全敏感、进度风险高 | **不建议 M0–M2 采用**；若“学习 UEFI/启动”是核心目标，作为独立 spike/后续里程碑，先不阻塞内核主线 |
| **`bootloader` crate** | 纯 Rust、BIOS+UEFI 均支持；`bootloader_api` 的 `entry_point!` 类型检查、BootInfo 提供 framebuffer/memory map/offset；与 Rust OSDev 教程衔接好 | 官方自述为 experimental；x86-64 专用；要求 nightly + llvm-tools；UEFI 启动需 APIC 而非 legacy PIC；版本/API 迁移（0.9→0.11）成本；教程 `BootInfo` 与 Limine 协议不同；安全和能力由项目自行设计 | **不作为首选**；仅在“必须全 Rust 启动链且接受 nightly/实验性”时评估；不能因为教程现成而低估 Limine 的成熟度 |

- **[事实]** `bootloader` crate 当前 0.11.17，README 明确称 “An experimental x86_64 bootloader that works on both BIOS and UEFI systems”，要求 nightly 与 `llvm-tools-preview`；使用 `bootloader_api` 与 `entry_point!`。（[rust-osdev/bootloader](https://github.com/rust-osdev/bootloader)、[docs.rs](https://docs.rs/bootloader/0.11.17/)）
- **[建议]** 目前设计基线已选 Limine + 不自行编写 bootloader（design/03 §1），本研究支持该选择；若未来要把“从零实现 UEFI 启动”纳入学习目标，可把自写 stub 作为独立实验分支，复用内核的 `boot_info` 接口，不让它改变内核 ABI。

## 10. 对 Hills OS 的决策建议

### 10.1 建议冻结的 M0/M1 设计选择

- **平台**：x86-64、4-level paging（48-bit VA）、UEFI + QEMU q35 + OVMF；M0/M1 不启用 LA57、不承诺 BIOS、不启用 SMP/AP。与 design/03 §1 一致。
- **Limine**：固定 v12.12.0 或项目内自带的同一 release；请求 Base Revision 6；请求 `PagingMode=4LVL`、`FirmwareType`、`BootloaderInfo`、`HHDM`、`MemoryMap`、`ExecutableAddress`、`Modules`、`RSDP`、`StackSize`；M0 不请求 MP/Framebuffer/Entropy；不启用 KASLR（`kaslr=no`，保持可重复；后续 M7 再评估）。
- **内核镜像**：非 PIE、静态链接到 `0xffffffff80000000`；`-C relocation-model=static`；`x86_64-unknown-none`；text / rodata / data+bss 分属不同 `PT_LOAD`，页对齐；Limine request 放 `.requests` 段并 `KEEP`。Rust template 可用作 linker script 起点，但必须将其 `limine` 依赖从 `0.5` 升级/替换并验证。
- **启动顺序**：`_start` 先切自有栈并初始化 COM1；不分配堆、不使用浮点；然后才 `kmain`。入口时 `IF=0`，在 IDT/TSS 就绪前不得 `sti`。
- **页表**：M0 只读观测并记录 Limine 页表行为；M1 用自建页表替换：kernel text RX，rodata R，data/BSS/stack/heap RW+NX，HHDM RW+NX；保留 `CR0.WP=1`、`EFER.NXE=1`；CPU 支持时开启 SMEP/SMAP。**不要假设 HHDM 是 W^X。**
- **特权级与入口**：自建 GDT/TSS/IDT/IST；TSS.RSP0 用于 IDT 权限切换，SYSCALL 用 `swapgs` + per-CPU 内核栈；最终 ABI 使用 `syscall/sysret`；`int 0x80` 仅可作为 ring3 过渡实验，不长期保留双 ABI。
- **内存**：帧分配器按 design/04 的 buddy 方向；初始只分配 `USABLE`；page 0 永久保留；响应/模块/GDT/页表复制并切换后才回收 `BOOTLOADER_RECLAIMABLE`；ACPI-reclaimable 解析后回收；ACPI-NVS/Reserved/Reserved-mapped/Bad Memory 不分配。heap 为独立内核虚拟区，不在 HHDM 内。
- **init**：作为 Limine module 传入；内核用受限 bootstrap ELF loader 装载，独立用户 PML4，权限 RX/R/RW+NX，栈带 guard；用户态最小权限与初始能力；不要调用 UEFI Runtime Services。与 design/03 §3.4 一致。

### 10.2 建议的内核地址布局（M0 记录、M1 冻结）

| 区域 | 虚拟地址/选择规则 | 权限/说明 |
|---|---|---|
| 用户空间 | 低半区 canonical（`0x0000_0000_0000_0000` 起；布局由 ELF loader 定）；保留 null 页与用户栈 guard | 每任务独立 PML4；`U/S=1`；code `RX`，data/stack/heap `RW+NX`；具体上界与 VMA 由 design/04 定 |
| non-canonical hole | `0x0000_8000_0000_0000`–`0xffff_7fff_ffff_ffff` | 永不映射；用户指针必须 canonical 检查 |
| 内核镜像 | `0xffff_ffff_8000_0000` 起，按链接脚本符号；2 MiB 对齐；预留区在 M1 冻结 | 非 PIE 链接；text `S,RX`；rodata `S,R`；data/BSS `S,RW,NX`；实际 physical base 用 `ExecutableAddress` |
| HHDM | `hhdm_offset` 来自 `HHDM_REQUEST`；范围为 `[hhdm_offset, hhdm_offset + mapped_phys_max)`，**不写死** | 初始 Limine 映射为 RWX；M1 改 `S,RW,NX`；只用已映射的物理区；可用 2 MiB 大页（按设计基线先 4 KiB，优化前测量） |
| 内核动态区（stack/heap/对象） | 启动时从未被 image 与 HHDM 占用的高半区空隙中选择，1 GiB 对齐；M0 日志记录，M1 冻结常量 | `S,RW,NX`；guard page；每 CPU 入口栈/IST 在 M1 固定分配；由页表映射、帧分配器供给 |
| 设备 MMIO | 高半区独立窗口（M5 起），不通过 HHDM | `S,RW,NX`；按设备 `UC/WC`；每设备独立映射与审计 |
| Framebuffer | 直接使用 `limine_framebuffer.address`（HHDM，WC）或后续显式同属性映射 | 不作为普通 heap/RAM；处理 pitch/bpp/rotation；M0 仅串口，显示以后做 |

- **[建议]** 由于 HHDM 基址可能随机且范围随 RAM 大小变化，**内核动态区的常量不能独立于 HHDM 先写死**。M0 启动时计算并打印 `hhdm_offset`、`hhdm_end`、kernel image end、候选 dynamic base；M1 断言不与 image/HHDM 相交后再冻结。若要求固定布局（便于测试），选择“禁用 KASLR”且把动态区放在高位并加启动断言，而不是假设 Limine 默认地址。

### 10.3 M0 / M1 验收清单（建议追加到 design/08）

- **M0（只读观测，不开中断；以串口为唯一验收界面）**：
  - ① OVMF/q35 冷启动可加载 Limine 并进入 `kmain`。
  - ② 打印 bootloader name/version、Base Revision（请求 6 且被接受）、FirmwareType=EFI64、PagingMode=4LVL。
  - ③ 打印 `hhdm_offset`、memmap 各类型计数与首尾范围、ExecutableAddress（physical/virtual base）、module count/size、RSDP 地址、CPUID 的 NX/SMEP/SMAP/LA57 位。
  - ④ 对 memmap 不变量做断言（排序、usable/reclaimable 对齐、不重叠、0 页保留）。
  - ⑤ 读 HHDM 验证至少一个 usable 页的 `virt=phys+hhdm_offset`（只读，不写 reserved）。
  - ⑥ 记录入口 `CS/SS/RFLAGS/CR0/CR4/EFER` 与 GDT/IDT 状态，确认 `IF=0`、IDT 无效、GDT 在 reclaimable 区。
  - ⑦ panic 路径有诊断并按 08 的自动退出机制退出。
- **M1（内存与特权级底座）**：
  - ① 自建 GDT/TSS/IDT/IST 装载成功；`#DE/#BP/#PF/#GP/#DF` 可控触发并打印 error code/CR2/RIP/RSP，不 triple fault。
  - ② 帧分配器分配/释放/合并/跨区域/耗尽/清零自测，保留区计数正确。
  - ③ 自建页表切换 CR3 成功，内核继续执行；W^X 负向测试：写 text/rodata 触发 #PF、执行 data/stack/HHDM 触发 #PF。
  - ④ HHDM 映射为 `RW+NX` 且不再 RWX；`CR0.WP`、`EFER.NXE` 断言；SMEP/SMAP 按 CPUID 开启并做负向/`stac` 正向测试。
  - ⑤ boot info/模块/GDT 等复制完成后才回收 `BOOTLOADER_RECLAIMABLE`，回收后运行自测确认无崩溃。
  - ⑥ 内核堆 `Vec` 增长/对齐/耗尽/中断安全自测。
  - ⑦ APIC timer tick 与异常框架工作（design/03 M1 要求）。
  - ⑧ syscall 入口的基础往返：`IA32_STAR/LSTAR/FMASK`、`swapgs`、用户 RSP/RIP 保存恢复；非法 RCX/RSP 不会把内核带到不可恢复状态（可留 M2 完全完成，但 M1 至少验证 MSR 写入与一次往返）。
- **M2 入口条件（摘要）**：init 在 Ring 3 运行；用户故障只终止任务；SMEP/SMAP 若支持则已开启（详见 design/03 §8）。本研究的建议是：M1 先把“内存与异常底座”做稳，M2 再冻结 syscall ABI 与 init 装载细节。

## 11. 风险、未验证事项与需主代理裁决

### 11.1 风险与未验证清单

- **[未验证]** 当前工具链（Windows 开发机、Rust toolchain、Limine v12.12.0、`limine` crate 0.6.5、OVMF 版本）能否直接编译/启动；Limine Rust template 仍 pin `limine = "0.5"`，升级到 0.6.x 后 marker/section 名与类型是否变化需实测。
- **[未验证]** QEMU 默认 CPU model 是否暴露 NX/SMEP/SMAP/LA57；`-cpu max`/host 与 TCG/KVM 行为不同。M0 应打印 CPUID，M1 按探测结果启用并记录降级；不能假设 `qemu64` 具备 SMEP/SMAP。
- **[未验证]** HHDM 基址与范围在 KASLR、不同内存大小、不同 Limine 配置下的实际值；M1 动态区选择算法与断言需要实测。Limine `randomise_hhdm_base` 默认跟随 KASLR，KASLR 默认关闭，但**协议不保证**。
- **[未验证]** OVMF pflash 变量存储、OVMF 构建版本/Build 与 Secure Boot 配置；`-bios` 与 `-pflash` 行为不同；真实机器 UEFI 行为尚未验证（design/03 计划 M7 前后）。
- **[未验证]** 实际 Limine response 在 bootloader-reclaimable 中的页面分布、模块范围与 memmap 重叠/边界情形（尤其是较大内存、内存空洞、保留区）；回收顺序与自测在 QEMU 多种 `-m` 配置下需要覆盖。
- **[未验证]** SYSCALL/SYSRET + `swapgs` 的边界竞态（NMI、#DF、#GP、非 canonical RCX、用户 RSP）；M1/M2 必须做压力测试与故障注入；entry `swapgs` 与 IST 交互是最高风险的手写汇编。
- **[未验证]** `INVLPG`/CR3 切换/PCID/TLB shootdown 在 M1 的正确性；M6 SMP 后必须重新审查单核假设。当前仅实现单核验收。
- **[未验证]** 帧分配器 buddy 在跨区域、连续块、耗尽、double-free 与并发下的行为；04 文档的强制清零与配额要求需要 M1/M2 测试验证。
- **[未验证]** framebuffer 的 bpp/pitch/rotation 和 OVMF GOP 的实际格式；M0 按 design/03 仅用串口，避免在显示细节上提前依赖。
- **[未验证]** ACPI 表解析（XSDT/MADT/FADT）与 shutdown/reset 路径；Limine 只给 RSDP，MADT 解析和 APIC 配置需 M1/M5 实测；不要过早回收 ACPI-reclaimable。
- **[未验证]** 后续/未设计：Secure Boot、measured boot、TPM、KASLR/ASLR、KPTI、SMAP 之外的用户指针保护、CET/shadow stack、5-level paging、真实硬件支持均不在 v0.x 基线，需后续 ADR；Limine 对 Secure Boot 有支持，但要求签名与 config hash/enrolled hashes，不能当成默认开启。
- **[未验证]** UEFI Runtime Services 的事实风险：Limine 已 `ExitBootServices`，kernel 不能调用 boot services；若未来要调用 runtime，必须自行保留 runtime regions 并正确 `SetVirtualAddressMap`，复杂度高。当前设计选择 v0.x 不调用，应坚持。

### 11.2 与现有设计基线的冲突点 / 需主代理裁决

- **最大冲突：学习目标 vs Limine 的“黑盒”**。design/03 已选 Limine、不自行编写 bootloader；这与“学习 UEFI/启动”存在张力。需裁决：是否另立一个自写 UEFI stub spike（不阻塞内核主线），以及是否愿意接受 Limine 的协议 revision/依赖风险。本研究的结论是 M0–M2 不应自写 stub。
- **HHDM 语义的表述需收紧**：design/03 §3.2 写“HHDM：访问所有物理内存和模块的统一直接映射”。按 Base Revision 6，HHDM 只映射特定 memory map 类型（不映射 `RESERVED`/`BAD_MEMORY`，MMIO 不能依赖它），且入口时是 RWX。建议将“所有物理内存”改为“Limine 已映射的 RAM/ACPI/framebuffer 区”，并明确 M1 要改成 RW+NX。design/03 §5 已正确写为 RW+NX，但 §3.2 的“所有物理内存”字样需统一。
- **TSS.RSP0 与 SYSCALL 的表述需统一**：design/03 §6.2 正确说明 `syscall` 不自动切栈、需 `swapgs`/per-CPU 数据；design/04 §3.4 写“用户态进入内核时通过 TSS.RSP0 切换到对应线程的内核栈”。这对经由 IDT 的中断/异常成立，但对 `syscall` **不成立**。建议统一为：IDT 入口用 TSS.RSP0/IST；SYSCALL 入口用 `swapgs` + per-CPU 入口栈；TSS.RSP0 在上下文切换时更新。若后续实现依赖 04 的表述，可能造成 syscall 入口使用错误栈。
- **SMEP/SMAP 的启用时点**：design/03 §3.3 说在进入 Ring 3 前完成，§8 的 M2 验收要求已启用并验证；design/04 §1/§2.3 则把开启时点放在 M1/M2 到进入 Ring 3 前。建议冻结为“M1 启用（若 CPUID 支持）并做负向自测；M2 再加入用户故障分流与完整负向测试”。否则容易在 M2 才发现入口路径未覆盖。
- **单核/APIC 的范围**：design/03 §1 说 M0–M5 仅 BSP，§3.3 又要求 M1 初始化 LAPIC/屏蔽 8259/设置 timer；Limine 在 Rev ≥5 已屏蔽 legacy PIC 并初始化 LAPIC（但 LVT 多被屏蔽）。需确认 M1 是否必须自建 LAPIC timer（M1 验收已写 tick，倾向必须），以及是否重复执行 PIC/APIC 初始化；建议 M1 至少验证 LAPIC 初始状态并完成 timer 配置，无需重复 8259 屏蔽（可断言其已屏蔽）。
- **Rust `limine` 绑定与 template 的版本**：template 仍 pin `limine = "0.5"`，而协议已到 Base Revision 6、crate 已到 0.6.5；若团队按模板起步，需裁决是升级模板依赖、写自己的 thin binding，还是固定 0.5（不建议）。另需裁决是否接受社区 crate（非 Limine 官方协议仓库）作为长期依赖。
- **内核页表初始粒度 / 大页**：design/03 §5 要求初始以 4 KiB 为基本粒度，大页仅在测量后使用；而 Limine 自身可能使用大页映射 HHDM。M1 自建页表时需决定 HHDM 是否先 4 KiB、逐区映射（实现简单但页表内存开销大）或直接 2 MiB（更快）；这是性能/复杂度的取舍，建议 M1 按设计基线 4 KiB 起步，测量后再优化。
- **帧分配器实现**：design/04 选 buddy；本研究的 M1 验收只要求可验证的多区域/单帧/连续/清零/耗尽语义。若时间紧，可先 bitmap 后 buddy，但需保证接口和测试标准不被简化；请主代理决定 M1 是否必须 buddy 或允许里程碑内替换实现。

## 12. 参考资料

> 以下来源均于 **2026-12-19** 访问。版本敏感信息（release、协议 revision、工具链）可能变化；精确常量/API 请以对应版本源码和 `limine.h` 为准。

1. [The Limine Boot Protocol — PROTOCOL.md (trunk, Base Revision 6)](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md) — 访问 2026-12-19；§Base Revisions、§Memory Layout at Entry、§Machine State at Entry、§HHDM/Memory Map/Module/RSDP/Stack/MP；并参考 [limine.h](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/include/limine.h)。
2. [Limine — README / USAGE / CONFIG / FAQ](https://github.com/Limine-Bootloader/limine) — 访问 2026-12-19；UEFI `BOOTX64.EFI`、文件系统、`limine.conf` 的 `kaslr`/`randomise_hhdm_base`/`paging_mode`、Secure Boot/Measured Boot 说明；[v12.12.0 release](https://github.com/Limine-Bootloader/limine/releases/tag/v12.12.0)。
3. [Limine source — `common/protos/limine.c` / `common/mm/vmm.h` / `common/mm/vmm.c`](https://github.com/Limine-Bootloader/limine/blob/trunk/common/protos/limine.c) — 访问 2026-12-19；`reported_addr()`（response/module address 加 HHDM offset）、HHDM 默认/随机化、`get_file` 的模块地址行为。
4. [Limine Rust Template — jasondyoungberg/limine-rust-template](https://github.com/jasondyoungberg/limine-rust-template) — 访问 2026-12-19；x86-64 linker script、`.requests*` 段与 `KEEP`、`-C relocation-model=static`、`limine = "0.5"` 当前 pin、QEMU `-M q35` + OVMF pflash 目标。
5. [`limine` crate 0.6.5 — docs.rs](https://docs.rs/limine/latest/limine/) — 访问 2026-12-19；`BaseRevision::MAX_SUPPORTED = 6`，社区 Rust bindings（非协议规范本体）。
6. [UEFI Specification, Release 2.11](https://uefi.org/specs/UEFI/2.11/) — 访问 2026-12-19；§2.3.4 x64 Platforms、§4 EFI System Table/entry、§7.2 GetMemoryMap、§7.4.6 ExitBootServices、§8.4 SetVirtualAddressMap；正文以 UEFI Forum 官方源码 [UEFI-Specification-Release `source/02_Overview.rst`](https://github.com/UEFI/UEFI-Specification-Release/blob/main/source/02_Overview.rst)、[`07_Services_Boot_Services.rst`](https://github.com/UEFI/UEFI-Specification-Release/blob/main/source/07_Services_Boot_Services.rst)、[`08_Services_Runtime_Services.rst`](https://github.com/UEFI/UEFI-Specification-Release/blob/main/source/08_Services_Runtime_Services.rst) 核对。
7. [Intel® 64 and IA-32 Architectures Software Developer's Manual — version 093](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)（[combined PDF](https://cdrdv2.intel.com/v1/dl/getContent/671200)）— 访问 2026-12-19；Vol.2B `SYSCALL`/`SYSRET`/`SWAPGS`；Vol.3A §5.1.3–5.1.4（WP/NXE/SMEP/SMAP/CPUID）、§5.5（4/5-level paging）、§7.14（64-bit IDT/IST）、§10.2.3/§10.7（64-bit TSS）。
8. [OVMF README — tianocore/edk2](https://github.com/tianocore/edk2/blob/master/OvmfPkg/README) — 访问 2026-12-19；QEMU `-pflash` vs `-bios`、UEFI variables、Secure Boot 构建要求。
9. [QEMU Wiki — Features/Q35](https://wiki.qemu.org/Features/Q35) — 访问 2026-12-19；Q35/ICH9、PCIe 与传统平台差异。
10. [OSDev Wiki — Setting Up Long Mode](https://wiki.osdev.org/Setting_Up_Long_Mode) — 访问 2026-12-19；long mode 检测、4-level paging、PML4/PDPT/PD/PT、EFER.LME/CR4.PAE/CR0.PG 顺序。
11. [OSDev Wiki — Global Descriptor Table](https://wiki.osdev.org/Global_Descriptor_Table)、[Interrupt Descriptor Table](https://wiki.osdev.org/Interrupt_Descriptor_Table)、[Task State Segment](https://wiki.osdev.org/Task_State_Segment)、[System Calls](https://wiki.osdev.org/System_Calls) — 访问 2026-12-19；64-bit GDT/IDT/TSS 布局、syscall 栈/swapgs 讨论（与 SDM 不一致处以 SDM 为准）。
12. [OSDev Wiki — Page Frame Allocation](https://wiki.osdev.org/Page_Frame_Allocation) — 访问 2026-12-19；帧分配器与内存 map 的入门背景。
13. [OSTEP — Paging: Introduction (Ch.18)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf)、[TLBs (Ch.19)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-tlbs.pdf)、[Free-Space Management (Ch.17)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-freespace.pdf)、[Address Spaces (Ch.13)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf) — 访问 2026-12-19；page/frame、page table、TLB、free list、internal/external fragmentation 的概念基础。
14. [Writing an OS in Rust — Heap Allocation](https://os.phil-opp.com/heap-allocation/)、[Paging Implementation](https://os.phil-opp.com/paging-implementation/) — 访问 2026-12-19；`no_std` + `alloc` + `GlobalAlloc`、offset-based page-table 访问、HHDM 类似物的教程实现；该系列使用 `bootloader` crate，非 Limine，不可照搬其 `BootInfo`。
15. [Linux kernel docs — x86_64 Memory Management](https://docs.kernel.org/arch/x86/x86_64/mm.html)、[Kernel Stacks](https://docs.kernel.org/arch/x86/kernel-stacks.html) — 访问 2026-12-19；4-level 高半区/用户区布局、direct map、IST 栈（DF/NMI/DB/MCE）与 per-CPU 栈设计参考；Hills 不应照抄 Linux 常量。
16. [rust-osdev/bootloader — README](https://github.com/rust-osdev/bootloader) / [docs.rs 0.11.17](https://docs.rs/bootloader/0.11.17/) — 访问 2026-12-19；experimental x86-64 bootloader、BIOS+UEFI、nightly/llvm-tools、`bootloader_api::entry_point!`。
17. [Hills OS design/03 — 启动与平台](../design/03-boot-and-platform.md)、[design/04 — 内存管理](../design/04-memory-management.md) — 访问 2026-12-19；本文件对齐的现有设计基线（非外部权威，仅用于指出差异）。
