# 研究笔记与综合

> **研究日期：** 2026-12-19（Asia/Shanghai）  
> **状态：** Phase 0 成果；所有笔记是联网检索与阅读的产物，不包含 Hills OS 的实现或运行结果。  
> **配套设计：** [设计文档总览](../design/README.md) · [架构决策记录](../adr/README.md) · [参考资料](../references.md) · [学习路径](../learning-path.md)

## 1. 我们如何研究

Phase 0 采用“**问题 → 权威资料 → 笔记 → 设计决定 → 待验证清单**”的流程：

1. 把“要做一个从零开始的 x86-64/Rust/能力微内核操作系统”拆成五组问题：平台/启动/内存、内核/IPC/调度、存储/驱动、工具链/测试、先例/安全/学习。
2. 每组先 `web_search` 找线索，再用 `web_fetch`/官方源码实际阅读关键页面。**优先规范、官方手册、原始论文、官方文档与源码**；教程/社区页面只作入门或交叉验证。
3. 笔记中区分**来源事实**、**对 Hills 的建议/推论**、**未验证假设**；精确事实尽量就近附可访问 URL。
4. 把研究结论收敛为设计基线（[design/](../design/README.md)）与 ADR（[adr/](../adr/README.md)）；凡是研究阶段无法实测的内容，进入 [开放问题](../design/10-open-questions.md) 或各里程碑的验收/待验证清单。
5. 后续里程碑要回头核对版本敏感内容；研究笔记不是“已验证配方”。

**访问限制（如实记录）：** OSDev Wiki 与 uefi.org 的部分页面在本次自动抓取时返回 403，部分内容通过官方规范源码/存档镜像核对；xv6 书为 PDF；个别来源（如 Liedtke 1993）只读到摘要；MT 的 Saltzer & Schroeder 原页 403，正文经课程镜像与 DOI/Crossref 核验。详细说明在各笔记文首。

**没有做的事：** 没有安装/运行 Rust、QEMU、OVMF、e2fsprogs 或 e2fsck；没有编译任何 Hills OS 代码；没有做独立性能测量；seL4 等的性能数字是来源方自测；没有对来源做系统综述式穷尽。所有具体版本/命令/寄存器值须在对应里程碑按锁定版本复核。

> **阅读提示：** 研究笔记中的“待裁决 / 建议 / 未验证”反映的是研究当时的状态；最终采用的决定以 [设计文档](../design/README.md) 与 [ADR](../adr/README.md) 为准，下一节列出研究结论如何被采纳或收窄。

## 2. 五篇研究笔记

| # | 笔记 | 核心问题 | 关键结论（对设计的输入） |
|---|---|---|---|
| 01 | [平台、启动与内存](01-platform-boot-and-memory.md) | UEFI/Limine 能提供什么？x86-64 特权/分页/内存还要自己做什么？ | Limine 只负责装载与初始环境；HHDM 是 RWX 且只映射特定区域、基址可变；需自建 GDT/TSS/IDT/IST、页表、帧分配器；`syscall` 不切栈；HHDM 改成 RW+NX；M1 基础开启 SMEP/SMAP；保留 page 0；ACPI/回收顺序 |
| 02 | [内核架构、IPC 与调度](02-kernel-architecture-ipc-scheduling.md) | 微内核是否成立？能力、Endpoint/Reply/Notification、调度如何做到“够用而不失控”？ | 能力微内核可行但 IPC/启动/服务成本真实；`Realm`+内核堆替代 Untyped；对象/权限/撤销边界；无缓冲 rendezvous、一次性 Reply、64 位通知字；每条消息 4 word 内联 + 最多 1 个能力；单核同优先级轮转；M3–M4 静态装配服务、不做独立名字服务；大量“先别做”清单 |
| 03 | [存储、文件系统与驱动](03-storage-filesystems-drivers.md) | 初始文件系统/驱动怎么做，DMA 风险如何诚实处理？ | USTAR initrd → ramfs；M5 纯 ext2 `/data`（只读→读写；4 KiB/rev1；无 journal）；modern virtio-blk（`0x1AF4:0x1042`）、split queue、单请求、bounce buffer；GPT 归块服务；无 IOMMU 时用户态驱动仍是 TCB；FSYNC→`T_FLUSH` 契约 |
| 04 | [工具链、测试与调试](04-toolchain-testing-debugging.md) | Windows 主机如何稳定构建/调试 Rust 内核与自动验收？ | WSL2 Ubuntu 24.04；固定日期 nightly；M0 用内置 `x86_64-unknown-none`、`rust-lld`、无 `build-std`/`alloc`；Limine 版本/crate 配对锁定；QEMU TCG + OVMF + `isa-debug-exit`（33 成功/35 失败）+ 串口标记 + 超时 + 负向用例；L0–L3 测试分层；CI `ubuntu-24.04`；GDB/QEMU 具体用法与安全注意 |
| 05 | [先例、安全与学习](05-prior-art-security-and-learning.md) | xv6/seL4/Linux/Redox/SerenityOS/Fuchsia/Genode 各借什么？威胁模型、加固顺序、学习路径？ | xv6 全 root 不是安全基线；seL4 证明的假设与边界；Rust 只消除一类错误；能力是机制、最小权限是策略；威胁模型先写“不保护什么”；加固顺序 M1 W^X/NX（含 WP）→ M2 SMEP/SMAP + 指针校验 → M3 能力完整中介 → M5 显式 DMA 缺口 → M6 SMP 正确性 → M7 KPTI/IOMMU/KASLR 等；学习按依赖推进 |

## 3. 跨报告综合：研究如何改变设计

研究不是装饰；下列决定直接由证据/取舍推动（细节见 ADR）：

1. **启动与平台（ADR-0001/0002，03）**
   - 采用 Limine Base Revision 6 与 UEFI/QEMU 先行；不先自写 bootloader。
   - 从 01 研究收紧：HHDM 不是“所有物理内存”，入口为 RWX 且只覆盖特定 memory map 类型；M1 必须自建页表并改成 RW+NX。
   - 从 01 研究补齐：`syscall` 用 `swapgs`+per-CPU 入口栈（不是 TSS.RSP0）；IDT 入口才用 TSS.RSP0/IST；M1 开启 SMEP/SMAP 基础自测，M2 做完整负向验证；Limine 已屏蔽旧 PIC/初始化 LAPIC，M1 核验并配置 timer。
   - 明确 `PagingMode=4LVL`、FirmwareType/StackSize、KASLR 关闭到 M7 再评估；内核动态区不写死、需避开 HHDM。

2. **内核对象、能力与 IPC（ADR-0003/0006，05）**
   - 保留能力微内核与 `Realm` 路线，不实现 Untyped/retype 或多级 CNode；接受内核分配器/配额进入 TCB。
   - 采纳“**4 个 u64 内联 + 每条消息最多 1 个能力**”（研究建议由 8×u64/4 cap 收窄；降低原子能力转移与协议复杂度；大块数据由 MemoryObject 承载）。`recv`/`call` 预留接收槽。
   - M3 `cap_revoke` 先覆盖 Endpoint/Notification/Realm 等控制型对象，设派生上限并测延迟；MemoryObject 撤销不追溯映射；Task exit 兜底。
   - badge 只能未加→加一次，不能重铸；扩权返回 `NoAccess`；M3–M4 用 `init` 静态分发 Endpoint，不设独立名字服务。
   - 调度器 M2–M5 单核同优先级轮转；M6 先 SMP 正确性；优先级/MCS/多线程服务作为 M6+ 评估项，不提前加入。

3. **存储、设备与 DMA（ADR-0007，06）**
   - M4 initrd 用 USTAR（基本格式；256 字符路径上限；拒绝 `..`/绝对路径/设备节点）；VFS 解析归档并建 ramfs；内核不解析归档。
   - M5 选纯 ext2 子集，先只读再读写；无 journal；同步写穿；`FSYNC` 必须经 `T_FLUSH` 成功；dirty 只读/拒绝写并交 host e2fsck；不做 guest 自动修复。
   - **GPT 归块服务**：块服务校验主 GPT 并签发分区 `BlockHandle`；驱动只认整盘 LBA，ext2 只见分区。
   - 现代 virtio-blk（`0x1AF4:0x1042`）、split queue、单队列/单请求/bounce buffer、仅协商已实现 features；`FLUSH`/`VIRTIO_F_ACCESS_PLATFORM` 等按研究结论处理。
   - **DMA 内存 ABI**：`Realm` 在专项权限/配额下创建 `CONTIGUOUS | DMA` 的 `MemoryObject`；仅受信服务取得 `DmaAddr`（M5=PA，M7=IOVA），普通对象不能查询物理地址；释放前先停 DMA/复位设备。
   - **IRQ**：内核负责 MSI-X/向量编程和 EOI，驱动只 `bind_notification`；M5 至少一次真实中断完成请求；INTx/共享线需验证，不假设。
   - **路径预算**：短路径内联，长路径经 `BytesRef`/`MemoryObject`；总路径 4096 B、单段 255 B。M5 增加 `rename` 并采用打开对象 `Busy` 语义；VFS 单线程串行、块 I/O 时仅阻塞自身。
   - 无 IOMMU 的 M5 驱动列为受信组件；M7 再引入 IOMMU/DMA domain（Intel VT-d、AMD-Vi 或 virtio-iommu 评估）。

4. **工具链、测试与运维（ADR-0004，08/09）**
   - WSL2 Ubuntu 24.04 + QEMU TCG 为验收环境；M0 用内置 `x86_64-unknown-none`、`rust-lld`、不自定义 target/`build-std`、不用 `alloc`；固定日期 nightly、`Cargo.lock`、Limine release/SHA-256、OVMF/QEMU 版本清单。
   - 自动退出契约：`isa-debug-exit`（写 0x10 → exit 33；0x11 → 35），必须同时校验出口码 + 串口 `HILLSOS:BOOT_OK` + 测试汇总 + 无 `HILLSOS:PANIC` + 超时；负向用例（panic/hang/坏镜像）必须为红；不可与 `-no-shutdown` 同用。
   - L0 宿主单测（显式 host target，由 `xtask test-host` 封装）→ L1 guest 组件 → L2 QEMU 整机 → L3 手动/长时；`custom_test_frameworks`/等价 selftest；GDB `-s -S`、`-d int,cpu_reset,guest_errors` 等作为诊断。
   - CI 用 `ubuntu-24.04`、最小 `permissions`、action 钉 SHA、显式 TCG，不依赖嵌套虚拟化；M0 验收含 panic/hang/坏镜像负向用例、GDB 断点验收与连续两次 CI 绿灯。
   - 版本敏感项（Limine crate 0.6.5 与 Limine v12.x、`isa-debug-exit` 退出行为、OVMF pflash、Cargo 1.100+ 目录布局）全部标注为 M0 待验证。

5. **安全与学习（07/学习路径）**
   - 威胁模型采用“保护/不保护”双栏；明确 M5 前 DMA 缺口、single-principal VFS、无 IPC 超时、无常驻优先级等边界；不把计划当保证。
   - 加固顺序：M1 W^X/NX/WP/guard/零页 + SMEP/SMAP 基础；M2 完整负向测试；M3 能力完整中介；M5 驱动最小授权并显式 DMA 缺口；M6 SMP 正确性；M7 KPTI/IOMMU/KASLR 评估/fuzz/stack 保护。
   - 学习路径按 M0–M7 映射阅读/练习；xv6 仅借教学结构，Rust OSDev 不照搬 bootloader，规范按需查读。

## 4. 研究局限与后续验证

- **所有实现细节都未经 Hills OS 实测。** 研究中的命令、寄存器布局、QEMU 参数、virtio feature 组合、ext2 feature 列表、MCFG/ECAM 范围等都要在 M0/M1/M5 按锁定版本验证。
- **版本漂移：** Rust nightly、`limine` crate、Limine bootloader、QEMU/OVMF、e2fsprogs、seL4/Intel SDM/Linux 文档都在演进；笔记文首和参考资料有日期/版本，设计文档尽量不写死版本，实施时以清单为准。
- **性能：** 未做基准。seL4/L4Linux 等数字来自原文特定环境，不是 Hills OS 的目标或实测；微内核 IPC/调度/撤销延迟须在 M3/M6 测量。
- **证据质量：** seL4 白皮书与性能数据有作者/项目自测属性；部分来源只读到摘要；OSDev/UEFI 部分页面 403 后用镜像/官方源码；这些限制已记在笔记中。
- **工程可行性：** 计划是否能在单人学习节奏下完成、哪些里程碑会超时，需在 M0–M2 得到实际反馈；若路线需改变，按 ADR/路线图流程处理，不静默改口。
- **待验证清单：** 见各笔记的“风险/未验证/需裁决”小节与 [10 · 开放问题](../design/10-open-questions.md)；M0 开始前优先关闭 Q-001（License）、Q-002（工具链）、Q-003（自动退出/串口）。

## 5. 进一步阅读

- [学习路径](../learning-path.md)：按阶段读什么、做什么练习。
- [参考资料](../references.md)：按主题的精选来源索引。
- [ADR 索引](../adr/README.md)：研究如何落到不可随意漂移的决定。
- [09 · 路线图](../design/09-roadmap.md)：每个决定的验证安排。
