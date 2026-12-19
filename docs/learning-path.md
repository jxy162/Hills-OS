# Hills OS 学习路径

> **版本：** 2026-12-19 · Phase 0 配套材料  
> **目标：** 用“读一小段 → 做一个小实验 → 写一条不变量/失败模式 → 用测试验证”的循环，逐步获得实现和验证 Hills OS 所需的知识。不是“先读完所有书再开始”。  
> **详细版：** 见 [05 · 先例、安全与学习研究](research/05-prior-art-security-and-learning.md) §5；每个里程碑的交付/验收见 [09 · 路线图](design/09-roadmap.md)。

## 1. 已完成的首轮联网学习（2026-12-19）

Phase 0 已围绕以下主题检索并阅读官方文档/论文，写成 5 篇带来源的研究笔记：

| 研究笔记 | 回答的问题 | 对设计的直接影响 |
|---|---|---|
| [01 · 平台、启动与内存](research/01-platform-boot-and-memory.md) | UEFI/Limine 如何交接？x86-64 特权、分页、物理内存要注意什么？ | 选 x86-64 + OVMF + Limine Base Revision 6；自建页表；HHDM 动态偏移；W^X/NX |
| [02 · 内核架构、IPC 与调度](research/02-kernel-architecture-ipc-scheduling.md) | 微内核是否值得？能力/IPC/调度怎样简化而不失边界？ | 能力微内核 + Realm；Endpoint/Reply/Notification；单核轮转；小内联消息 + MemoryObject |
| [03 · 存储、文件系统与驱动](research/03-storage-filesystems-drivers.md) | 先做什么文件系统？用户态驱动如何获得设备资源、DMA 风险在哪？ | USTAR initrd → ramfs；ext2 `/data`；现代 virtio-blk 用户态驱动；M5 无 IOMMU 的 DMA 缺口显式声明 |
| [04 · 工具链、测试与调试](research/04-toolchain-testing-debugging.md) | 如何在 Windows 上稳定开发 Rust 内核并用 QEMU 自动验收？ | WSL2 Ubuntu 24.04；内置 `x86_64-unknown-none`；QEMU TCG + `isa-debug-exit` + 串口标记 + 超时；版本全部锁定 |
| [05 · 先例、安全与学习](research/05-prior-art-security-and-learning.md) | xv6/seL4/Linux 等能借什么、不能借什么？威胁模型与学习顺序？ | 小 TCB、最小权限是真功夫；威胁模型先写“不保护什么”；加固分阶段 |

**首轮得到的三条重要认识**

1. **微内核不是免费的安全或性能。** 它把复杂度转移到 IPC、启动与用户态服务；如果 `init` 或驱动仍持大权，边界就只是 API 形状。必须靠最小能力清单、撤销/泄漏测试与 IOMMU 等逐项兑现。
2. **Rust 只消除一部分错误。** `unsafe`、页表/MMIO、整数与竞态、DMA、侧信道仍需要设计、审查和测试。`unsafe` 必须局部化并写明契约。
3. **学习操作系统要先建立可验证的闭环。** 一个能自动启动、断言、失败留证的 QEMU 流程，比“手工看到一行字”更能支撑后续所有里程碑。

这些是 Phase 0 的调研结论，不是 Hills OS 已有功能的声明。

## 2. 资料怎么用

| 用途 | 主要资料 | 使用建议 |
|---|---|---|
| **概念** | [OSTEP（Operating Systems: Three Easy Pieces）](https://pages.cs.wisc.edu/~remzi/OSTEP/) | 虚拟化章节（进程、调度、地址空间、分页）先读；并发与持久化按里程碑回看。每章配合习题/小实验，不追求通读 |
| **机制** | [xv6 book（RISC-V）](https://pdos.csail.mit.edu/6.828/2025/xv6/book-riscv-rev5.pdf) 与 [MIT 6.1810](https://pdos.csail.mit.edu/6.828/2025/schedule.html) labs | 精读 ch1–4；ch5+ 按需。**它是 C/RISC-V/POSIX 风格宏内核**：借机制和教学节奏，不搬代码/ABI，也不把“全 root”当安全模型 |
| **Rust 裸机** | [Writing an OS in Rust（Rust OSDev）](https://os.phil-opp.com/) | 从 freestanding binary → minimal kernel → testing → exceptions → paging → heap。它用自己的 bootloader 与工具链，和 Hills 的 Limine 不同：学概念、别抄版本/crate |
| **规范** | [Intel SDM](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)、AMD APM、[Limine 协议](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)、[Virtio 1.3](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)、[UEFI](https://uefi.org/specs/UEFI/2.11/)、[ACPI](https://uefi.org/specs/ACPI/6.5/) | **按问题查读**：CR4 位 → 页表项 → 异常/中断 → SYSCALL → virtqueue。记录卷/章/日期；与教程冲突时以规范和实测为准 |
| **安全** | [Saltzer & Schroeder (1975)](https://doi.org/10.1109/PROC.1975.9939)、[seL4 White Paper](https://sel4.systems/About/whitepaper.html)、[seL4 Proof Assumptions](https://sel4.systems/Verification/assumptions.html)、Linux [self-protection](https://docs.kernel.org/security/self-protection.html)/[PTI](https://docs.kernel.org/arch/x86/pti.html)/[Spectre](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html)/[IOMMU](https://docs.kernel.org/arch/x86/iommu.html)、[KSPP](https://kspp.github.io/) | 读“假设与局限”，不仅读机制；区分结构性控制（W^X、SMEP/SMAP、IOMMU）、统计性缓解（canary、KASLR）与形式保证 |
| **社区/延伸** | [OSDev Wiki](https://wiki.osdev.org/)、[Rustonomicon](https://doc.rust-lang.org/nomicon/intro.html)、[RustSec](https://rustsec.org/) | OSDev 本次受 403 限制，仅作索引、不作事实依据；社区内容需与规范/源码交叉核对 |

完整来源清单见 [references.md](references.md)。安全相关阅读贯穿各阶段：M2 前读 SMEP/SMAP；M3 前读 Saltzer 与 seL4 的能力章节/假设；M5 前读 IOMMU 文档与 DMA 边界；M7 前读 KPTI/Spectre/KSPP 与威胁模型。

## 3. 推荐顺序

### 第 0 步 · 预备（概念与动手的桥）

- 读 OSTEP 的进程、调度、地址空间、分页章节；读 xv6 book ch1–3。
- 练习：手算一次 4 级页表 walk；用 Rust/C 写一个“给定 CR3 与 VA，输出物理地址与权限”的小工具（宿主端即可）；给 xv6 的 `vm.c`/`proc.c` 的关键路径写注释笔记。
- 目标：能不看书画出“进程、地址空间、页表、trap”的关系，并解释为什么需要内核态。

### 第 1 步 · Rust 裸机热身（独立 scratch）

- 跟随 Rust OSDev 前 8–10 篇（freestanding binary、minimal kernel、testing、CPU exceptions、double faults、interrupts、paging、heap），在 **单独的实验目录** 里完成。
- 目标：亲手经历 `no_std`、链接脚本、入口、异常与分页；理解 `unsafe` 边界。
- 注意：它的 bootloader/crate 版本与 Hills 不同；不把实验代码直接复制进 Hills，也不把教程中的旧命令当作 Hills 工具链的最终选择。
- 同时可按 [工具链研究 §10](research/04-toolchain-testing-debugging.md) 准备 WSL2 环境（Ubuntu 24.04、QEMU、OVMF、rustup 固定 nightly）。

### 第 2 步 · 按 M0 → M7 推进

每个里程碑先写“不变量 + 失败模式 + 验收”，再做实现，最后回写文档；不要跳过失败路径。

| 阶段 | 最小阅读 | 独立小练习 | 对应 Hills 产出/验收 |
|---|---|---|---|
| **M0 初见** | Rust OSDev 的 freestanding/minimal/testing；Limine 协议；[03](design/03-boot-and-platform.md) | `no_std` 程序经 Limine 启动；串口输出启动摘要；自动退出与失败诊断 | 可复现构建、QEMU/OVMF 启动、串口 `BOOT_BEGIN`/`BOOT_OK`、CI 冒烟 |
| **M1 山脚** | OSTEP 分页/内存；xv6 ch3；SDM Vol.3A paging；Rust OSDev Paging/Heap | 独立页表映射器；NX/W^X/guard page 负向测试；帧分配器 | 自建 GDT/IDT、APIC 定时器、物理帧/堆、页表保护、自测 |
| **M2 越界** | xv6 ch2/4；6.1810 syscall/traps labs；SDM（SYSCALL/SYSRET、SMEP/SMAP）；Rust OSDev CPU Exceptions | syscall roundtrip；用户指针校验；用户异常只杀任务；读 CR4 位 | Task/Thread、Ring 3、调度、最小能力、syscall、`init` 启动 |
| **M3 回声** | seL4 白皮书 ch4、Manual 的 Endpoint/Reply/Notification；xv6 锁/调度；OSTEP 并发章节 | 独立 ping-pong IPC；cap mint/revoke 负向用例；一次 Reply 与 PeerGone；badge 不可重铸 | Endpoint/Notification、能力转移、用户态 console、init 内最小 loader |
| **M4 营地** | OSTEP 持久化与文件系统章节；xv6 ch10；6.1810 fs lab | ramfs 单元测试；路径解析边界；独立 ELF loader 拒绝畸形镜像 | VFS/ramfs、通用 loader/procmgr、shell、进程回收 |
| **M5 石阶** | OSTEP 持久化；xv6 ch6/ch10；Virtio 1.3（split virtqueue、PCI）；Linux IOMMU 文档 | 用户态 virtio-blk 队列（先轮询后中断）；ext2 坏镜像；IOMMU 笔记 | 用户态驱动、块服务、ext2 `/data`、重启持久化、`e2fsck` |
| **M6 群峰** | OSTEP 并发；xv6 锁/调度；SDM 的 APIC/IPI/内存序章节 | TLB shootdown 小实验；并发分配/IPC/退出压测；单核假设审计 | SMP、每 CPU、IPI/TLB shootdown、并发正确性 |
| **M7 山脊** | Linux self-protection/PTI/Spectre/IOMMU、KSPP、seL4 assumptions、Saltzer & Schroeder、Rustonomicon | 解析器 fuzz；KPTI 开销；KASLR 熵源；IOMMU 故障注入；`unsafe` 审计 | 安全加固、威胁模型收口、测试/文档、v1.0 |

练习都在独立 scratch 或测试构建中做；不要为练习把 POSIX 语义、RISC-V 汇编或通用 bootloader 引入 Hills 主线。每个阶段的具体验收标准见 [09 · 路线图](design/09-roadmap.md)。

## 4. 每个里程碑的学习循环

1. **读**（少量）：只读当前问题需要的章节/规范节，记录来源与日期。
2. **写不变量**：先把“绝不能发生什么”和失败路径写下来（例如用户故障不得 panic 内核、W^X 拒绝、无 GRANT 不能转移）。
3. **做最小实验**：在 scratch 或单独测试中验证一个技术点；不要一开始集成所有东西。
4. **实现与负向测试**：正向演示 + 失败注入/非法输入必须有；测试通过再宣布完成。
5. **回写**：更新设计/ADR/研究笔记；记录未验证项和已知限制。

## 5. 自检问题

学完一轮后，尝试不看文档回答（答案线索在设计/研究文档中）：

- 为什么 xv6 的“所有进程 root”不能作为 Hills 的安全模型？Hills 用什么替代？
- 一次 `invoke` 从 Ring 3 进入内核后要经过哪些检查？`cap_mint` 为什么只能减权？`cap_revoke` 为什么不能自动撤回已映射内存？
- W^X 与 SMEP/SMAP 分别防什么？为什么它们不是 Spectre/Meltdown 的通用解？KPTI 只解决哪一类？
- 为什么 M5 的“用户态 virtio-blk 驱动”在 IOMMU 之前不是隔离边界？哪些表述因此不能说？
- Limine 给了什么、没给什么？为什么内核还要重建 GDT/IDT/页表？HHDM 为什么不能写死？
- M6 的 SMP 会推翻哪些单核假设（TOCTOU、TLB、锁）？为什么 M6 不是安全加固？
- 当前威胁模型明确“不保护”哪些？要改变其中一条，需要什么证据或 ADR？
- 你的测试怎么证明“坏输入没有破坏内核”，而不只是“好输入能跑”？

## 6. 下一步（M0 开始前）

1. 按 [工具链研究 §10](research/04-toolchain-testing-debugging.md) 在 WSL2 Ubuntu 24.04 准备 Rust nightly、QEMU、OVMF、xorriso/mtools、GDB 等；核对组件名与版本。
2. 完成 Rust OSDev 的 freestanding binary / minimal kernel / testing 小练习（独立目录）。
3. 读 [09 · 路线图](design/09-roadmap.md) 的 M0 交付/验收与 [ADR-0004](adr/0004-language-and-toolchain.md)；把工具链与命令固定后开始 M0。
4. 有疑问或决定改变时，先开 issue/ADR；不要在实现中悄悄偏离设计基线。

> 本文件是学习路线与资料导航，不是课程成绩或已掌握知识的声明。所有源码/命令以实际实现时锁定的版本为准。
