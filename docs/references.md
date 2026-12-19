# 参考资料

> **资料访问日期：** 2026-12-19（Asia/Shanghai），除非另有说明。  
> **说明：** 本页是精选索引；每篇研究笔记末尾都有更完整的来源、访问限制与版本注记。规范与工具会演进，精确字段/版本/命令实施时以锁定版本为准。

## 1. 怎么读这些资料

- **先概念、后机制、再规范。** 先用 OSTEP/xv6 建立“为什么”，再用 Rust OSDev 做裸机热身，最后按具体问题查 Intel SDM/Virtio/UEFI 等规范。
- **规范优先于教程。** 遇到冲突时以规范/当前 CPU 文档和可重复实验为准，并记录版本与日期。
- **注意来源的语境。** 性能数字（如 seL4 自测、L4Linux 基准）不是 Hills OS 的实测；xv6 是 C/RISC-V/宏内核教学系统；Rust OSDev 使用自己的 bootloader；OSDev Wiki 本次因 403 未纳入事实依据。
- **区分事实、推论与待验证。** 研究笔记中用 `[F]`/`[R]`/`[U]` 或“事实/建议/未验证”标注；设计文档中的计划不是已实现能力。

## 2. 操作系统概念与教学先例

| 资料 | 用途 | 链接 |
|---|---|---|
| OSTEP（Operating Systems: Three Easy Pieces）v1.10 | 进程、调度、虚拟内存、并发、持久化的主教材；免费在线 | <https://pages.cs.wisc.edu/~remzi/OSTEP/> |
| OSTEP · CPU Scheduling | RR/MLFQ 与调度权衡 | <https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf> |
| xv6 book（RISC-V, rev5） | 一个小型 OS 的完整机制；Hills 借鉴教学结构，不照搬实现/ABI | <https://pdos.csail.mit.edu/6.828/2025/xv6/book-riscv-rev5.pdf> |
| MIT 6.1810 Fall 2025 | xv6 labs 与课程顺序（syscall、pgtbl、traps、cow、lock、fs、mmap 等） | <https://pdos.csail.mit.edu/6.828/2025/schedule.html> |
| xv6 源码（RISC-V） | 对照阅读 trap、页表、调度、sleep/wakeup、文件系统 | <https://github.com/mit-pdos/xv6-riscv> |
| Rust OSDev（Writing an OS in Rust） | x86-64 Rust 裸机教程（freestanding、minimal kernel、testing、exceptions、paging、heap） | <https://os.phil-opp.com/> |

## 3. 内核架构、能力与安全

| 资料 | 用途 | 链接 |
|---|---|---|
| seL4 Reference Manual（v17.0.0，2026-10-30） | 能力、Endpoint、Reply、Notification、CNode、调度等原语；M3 设计对照 | <https://sel4.systems/Info/Docs/seL4-manual-latest.pdf> |
| seL4 White Paper | 微内核动机、性能/验证主张、服务生态与代价；**注意 vendor/团队自述属性** | <https://sel4.systems/About/whitepaper.html> |
| seL4 Proof Assumptions | 形式验证依赖的硬件/启动代码/DMA/时间信道等假设；用于写 Hills 的“不保护”清单 | <https://sel4.systems/Verification/assumptions.html> |
| seL4 Performance | `sel4bench` 自测数据（特定配置/硬件；非独立评测） | <https://sel4.systems/performance.html> |
| Liedtke, *On µ-Kernel Construction* (SOSP 1995) | 微内核最小化原则的经典论述 | <https://os.itec.kit.edu/deutsch/65_1029.php> |
| Härtig et al., *The Performance of µ-Kernel-Based Systems* (SOSP 1997) | L4Linux 的系统级性能证据（5–10% 代价的原始语境） | <https://os.inf.tu-dresden.de/pubs/sosp97/> |
| Saltzer & Schroeder, *The Protection of Information in Computer Systems* (1975) | 保护原则八条；设计评审的共同语言 | DOI <https://doi.org/10.1109/PROC.1975.9939>；[UVa 镜像](https://people.cs.vt.edu/~kafura/cs6204/Readings/Context-Problems/ProtectionOfInformationInComputerSystems.htm) |
| Linux Kernel Self-Protection | W^X、SMEP/SMAP、PTI、KASLR、canary 等分类与威胁口径 | <https://docs.kernel.org/security/self-protection.html> |
| Linux PTI | KPTI/页表隔离的动机、实现与开销 | <https://docs.kernel.org/arch/x86/pti.html> |
| Linux Spectre 文档 | 微架构侧信道的边界：无“覆盖全部向量”保证 | <https://docs.kernel.org/admin-guide/hw-vuln/spectre.html> |
| Linux x86 IOMMU | DMA remapping、IOVA 与 IOMMU 机制；M7 设计入口 | <https://docs.kernel.org/arch/x86/iommu.html> |
| KSPP | 内核自我保护项目与默认防御理念 | <https://kspp.github.io/> |
| Redox security | Rust 微内核的先例与诚实的 WIP/unsafe 说明 | <https://doc.redox-os.org/book/security.html> |
| SerenityOS Mitigations(7) | x86-64 加固项清单示例（SMEP/SMAP/UMIP/KASLR 等） | <https://man.serenityos.org/man7/Mitigations.html> |
| Fuchsia capabilities | 组件间能力路由/最小权限的工业案例 | <https://fuchsia.dev/fuchsia-src/concepts/components/v2/capabilities> |
| Genode General Overview | 能力、层级式资源委派与 TCB 视角 | <https://genode.org/documentation/general-overview> |

## 4. x86-64、固件、启动与内存

| 资料 | 用途 | 链接 |
|---|---|---|
| Intel 64 and IA-32 Architectures SDM | 特权级、GDT/TSS/IDT、异常、分页、CR4（SMEP/SMAP）、SYSCALL/SYSRET、APIC 等最终依据 | <https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html> |
| UEFI Specification 2.11 | UEFI 启动环境、GPT、固件接口 | <https://uefi.org/specs/UEFI/2.11/> |
| ACPI Specification 6.5 | RSDP、MADT、MCFG 等平台表 | <https://uefi.org/specs/ACPI/6.5/> |
| Limine Boot Protocol | 请求/响应、高半区、HHDM、内存映射、模块、RSDP 等（Base Revision 6） | <https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md> |
| Limine README / USAGE / CONFIG（v12.x） | 镜像组织、配置文件、versioned release | <https://github.com/Limine-Bootloader/Limine/blob/v12.x/README.md> · <https://github.com/Limine-Bootloader/Limine/blob/v12.x/USAGE.md> · <https://github.com/Limine-Bootloader/Limine/blob/v12.x/CONFIG.md> |
| `limine` Rust crate | Limine 响应类型与 entrypoint 支持（与 bootloader 成对锁定） | <https://docs.rs/limine/latest/limine/> |
| `x86_64-unknown-none` target | 无 std、kernel code model、无 red zone、soft-float、rust-lld；M0 工具链依据 | <https://doc.rust-lang.org/rustc/platform-support/x86_64-unknown-none.html> |
| Rust target 规格源码 | 核对 target 特性/linker 的最终来源 | <https://github.com/rust-lang/rust/blob/master/compiler/rustc_target/src/spec/targets/x86_64_unknown_none.rs> |
| OSDev Wiki | 社区索引（GDT/IDT/Paging/APIC 等）；本次访问受限，不作事实依据 | <https://wiki.osdev.org/> |

## 5. 存储、文件系统与设备

| 资料 | 用途 | 链接 |
|---|---|---|
| Virtio 1.3 规范（OASIS） | virtio-pci、virtqueue、virtio-blk、feature negotiation 等 | <https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html> |
| Linux ext2 文档 | ext2 块、inode、间接块、目录、dirty/fsck 语义与限制 | <https://www.kernel.org/doc/html/latest/filesystems/ext2.html> |
| e2fsprogs | `mke2fs`/`e2fsck`/`debugfs` 等交叉验证工具 | <https://e2fsprogs.sourceforge.net/> |
| Linux x86 IOMMU | 每设备 DMA remapping/IOVA；M7 目标 | <https://docs.kernel.org/arch/x86/iommu.html> |
| QEMU System Docs | `q35`、OVMF、virtio 设备、串口、GDB、WHPX/KVM | <https://www.qemu.org/docs/master/system/> |

更完整的 virtio/PCI/IOMMU/ext2/GPT 来源见 [03 · 存储、文件系统与驱动研究](research/03-storage-filesystems-drivers.md)。

## 6. 工具链、Rust 与工程实践

| 资料 | 用途 | 链接 |
|---|---|---|
| Rust Reference：External blocks / Type layout | 跨 ABI/FFI 与 `repr(C)` 的规则 | <https://doc.rust-lang.org/reference/items/external-blocks.html> · <https://doc.rust-lang.org/reference/type-layout.html> |
| Rust 2024 Edition Guide：Unsafe attributes / extern | `unsafe extern`、`#[unsafe(no_mangle)]` 等语法 | <https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-attributes.html> |
| Rust Unstable Book | `custom_test_frameworks`、`abi_x86_interrupt`、`alloc_error_handler` 等 | <https://doc.rust-lang.org/unstable-book/> |
| Cargo Book：Build-std / Profiles / Lockfile / JSON messages | 构建、锁定、`--locked`、xtask 通过 JSON 消息定位产物 | <https://doc.rust-lang.org/cargo/> |
| rustup Book：toolchain file / Components | 日期 nightly、组件与 target 安装 | <https://rust-lang.github.io/rustup/overrides.html> |
| rustc Book：Custom Targets / Remap source paths | 自定义 target 的版本敏感性与可复现构建 | <https://doc.rust-lang.org/rustc/targets/custom.html> |
| Rust Release Notes | nightly/stable 变化（如 JSON target gate、Cargo 目录布局） | <https://doc.rust-lang.org/stable/releases.html> |
| Rustonomicon | Unsafe Rust 的契约与审查背景 | <https://doc.rust-lang.org/nomicon/intro.html> |
| QEMU GDB usage | `-s -S`、GDB、物理内存查看、GDB stub 安全边界 | <https://www.qemu.org/docs/master/system/gdb.html> |
| QEMU Invocation | `-accel`、`-serial`、`-no-reboot`、`-d/-D` 等 | <https://www.qemu.org/docs/master/system/invocation.html> |
| QEMU WHPX | Windows 原生加速备选及限制 | <https://www.qemu.org/docs/master/system/whpx.html> |
| GitHub Actions 安全使用 | 最小权限、action 钉 SHA、`pull_request`、依赖锁定 | <https://docs.github.com/en/actions/reference/security/secure-use> |
| GitHub-hosted runners | 为什么 CI 不依赖嵌套虚拟化/KVM | <https://docs.github.com/en/actions/concepts/runners/github-hosted-runners> |
| Microsoft WSL | WSL2 安装与高级设置（nestedVirtualization） | <https://learn.microsoft.com/en-us/windows/wsl/install> · <https://learn.microsoft.com/en-us/windows/wsl/wsl-config> |
| Reproducible Builds：SOURCE_DATE_EPOCH | 时间戳规范化 | <https://reproducible-builds.org/specs/source-date-epoch/> |
| RustSec / Cargo Vet / SLSA | 依赖漏洞、供应链审查与构建来源 | <https://rustsec.org/> · <https://mozilla.github.io/cargo-vet/> · <https://slsa.dev/> |
| OSDev：Testing / Minimal Kernel | QEMU `isa-debug-exit`、`custom_test_frameworks`、Limine 前身教程（注意版本差异） | <https://os.phil-opp.com/testing/> · <https://os.phil-opp.com/minimal-rust-kernel/> |

详细版本坐标、Limine/QEMU/OVMF 组合、自动退出契约与 Windows/WSL2 取舍见 [04 · 工具链、测试与调试研究](research/04-toolchain-testing-debugging.md)。

## 7. 完整来源入口

- [01 · 平台、启动与内存研究](research/01-platform-boot-and-memory.md) — UEFI、Limine、x86-64、分页与内存。
- [02 · 内核架构、IPC 与调度研究](research/02-kernel-architecture-ipc-scheduling.md) — seL4/Liedtke/OSTEP/Linux/xv6、IPC 与调度设计依据。
- [03 · 存储、文件系统与驱动研究](research/03-storage-filesystems-drivers.md) — Virtio、PCI、DMA/IOMMU、ext2 与驱动模型。
- [04 · 工具链、测试与调试研究](research/04-toolchain-testing-debugging.md) — Rust/ Limine/QEMU/OVMF/GDB/CI。
- [05 · 先例、安全与学习研究](research/05-prior-art-security-and-learning.md) — 七个系统、安全原则、加固路线与学习资料。

> 引用时请保留来源名称、版本（若有）与访问日期；若发现链接失效或内容过期，请在 issue/PR 中更新本页与对应研究笔记，而不是悄悄改变设计依据。
