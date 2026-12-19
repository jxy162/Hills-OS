# 03 · 启动与平台

> **状态：** Phase 0 设计基线 0.1 · 2026-12-19  
> **范围：** x86-64 / UEFI 启动路径、Limine 交接、早期初始化、地址布局、CPU 与中断基础  
> **相关文档：** [04 · 内存管理](04-memory-management.md) · [08 · 测试与运维](08-testing-and-operations.md) · [平台研究](../research/01-platform-boot-and-memory.md)

## 1. 目标平台与前提

| 项目 | v0.x 基线 | 说明 |
|---|---|---|
| 架构 | x86-64（AMD64），4 级分页 | v0.x 不启用 5 级分页（LA57），不承诺多架构 |
| 固件 | UEFI；QEMU `q35` + OVMF | 真实 UEFI 机器在 M7 前后单独验证；不要求 Legacy BIOS |
| 引导器 | Limine，遵循 Base Revision 6 | 版本实施时固定；不自行编写 bootloader |
| 处理器 | 支持 x86-64、NX 的虚拟/真实 CPU | SMEP/SMAP 等按 CPUID 检测，缺失时给出明确降级与日志 |
| 内存 | 以 Limine 内存映射为准 | 开发与测试用固定 QEMU 内存规格；不假设物理地址连续性；M0/M1 关闭 KASLR 以保持可重复，M7 再评估 |
| 中断控制器 | 本地 APIC + I/O APIC；M0–M5 仅 BSP | Limine Base Revision 5+ 已屏蔽传统 8259 PIC 并初始化 LAPIC（LVT 多为屏蔽）；内核核验状态并配置 timer，不重复走旧 PIC 路径 |
| 时间 | LAPIC 定时器产生调度 tick；独立时钟源提供时间 | 初始时间/日历可由 Limine Date at Boot 提供 |
| 固件运行期服务 | **不使用** UEFI Runtime Services | Limine 已退出 Boot Services；v0.x 不调用 SetVirtualAddressMap 等接口 |

Limine 协议明确：可执行文件段被映射到高半区（≥ `0xffffffff80000000`），按 ELF `PT_LOAD` 权限映射；HHDM 基址由引导器选择，**可能随启动变化**，必须从 `HHDM` 响应读取；入口时 IDT 处于未定义状态，GDT 位于 bootloader-reclaimable 内存；`IF`、`VM`、`DF` 清零。参考 [Limine Boot Protocol（Base Revision 6）](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md) 与 [UEFI 规范](https://uefi.org/specs/UEFI/2.11/)。这些前提直接决定了 §3 的初始化顺序。

## 2. 启动全景

```mermaid
flowchart LR
    A["UEFI 固件<br/>OVMF"] --> B["Limine<br/>读取配置、加载内核与模块"]
    B --> C["进入 hills-kernel<br/>长模式、高半区、HHDM"]
    C --> D["早期汇编入口<br/>栈 / BSS / 启动信息"]
    D --> E["早期串口 + 启动日志<br/>验证 Limine 响应"]
    E --> F["CPU 基础<br/>GDT / TSS / IDT / APIC"]
    F --> G["内存<br/>帧分配器 / 页表 / 堆"]
    G --> H["对象与调度器<br/>root Realm / init Task"]
    H --> I["加载 init ELF<br/>映射 / 栈 / 初始能力"]
    I --> J["Ring 3：init"]
```

**分工原则：** Limine 负责从固件到“可执行文件已在长模式运行”的引导；内核从自己的入口开始接管。Limine 的页表、GDT、内存信息都是**启动期临时设施**，内核必须尽早换成自己的版本，不能长期依赖 bootloader 的内存。

## 3. 详细启动流程

### 3.1 UEFI → Limine → 内核入口

1. UEFI 固件从可启动镜像加载 Limine；Limine 读取配置，加载 `hills-kernel`、作为 Limine module 的 `init` 与 initrd，完成必要的固件调用后退出 Boot Services。
2. Limine 建立初始页表：将内核按 ELF 段映射到高半区，建立 HHDM，并把内存映射、模块、RSDP 等响应放在 bootloader-reclaimable 内存中。
3. 控制权交给内核 ELF 入口。入口环境遵循 Limine 的 System V ABI（不含 FP/SIMD）；此时 `IF=0`，IDT 未定义，不能假定中断可用或浮点可用。
4. 内核入口汇编先建立自己的初始栈、清零 BSS、保存/引用启动参数，再进入 Rust 的 `kmain`。入口路径不进行堆分配，不使用浮点。

> 详细寄存器状态与响应布局以 [Limine 协议](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md) 为准。所有启动期结构都由 `limine` crate 的类型或 `hills-abi` 中的镜像类型表示；不要复制未经验证的常量到代码中。

### 3.2 内核请求的 Limine 信息

发起 Limine 请求的最小集合按里程碑递增：

| 信息 | 用途 | 阶段 |
|---|---|---|
| Base Revision / Bootloader Info | 确认协议基线，记录引导器版本以便诊断 | M0 |
| HHDM | 访问 Limine 已映射的 RAM/ACPI/framebuffer 区的直接映射；基址从响应读取，**不是所有物理内存** | M0 |
| Memory Map | 建立帧分配器、区分可用与保留区域 | M0/M1 |
| Executable Address | 知道内核物理/虚拟装载范围，用于保留和页表重建 | M0/M1 |
| Modules | 找到 `init` ELF 与 initrd，核验其边界 | M0/M2 |
| Firmware Type / Paging Mode / Stack Size | 确认 EFI64、4-level paging 与启动栈大小（`StackSize` 可按需请求） | M0 |
| RSDP | 解析 ACPI：MADT、MCFG 等 | M1/M5 |
| TSC Frequency / Date at Boot | 时间基准与启动时间（best-effort） | M1 |
| Framebuffer | 后续早期显示；M0 仅用串口 | 以后 |
| Entropy | 为以后栈保护/KASLR 提供启动种子；不当作高质量随机源 | M7 前后 |

**硬性规则：**

- 只使用已明确请求并得到响应的特性；缺失响应时按能力降级或 fail-stop，不读取随机地址。
- 复制内存映射、模块描述、响应指针等内容到内核自有存储后，才能回收 bootloader-reclaimable 区域。
- HHDM 基址只能来自响应；禁止硬编码为某个常见偏移。
- 模块和内核镜像的地址/长度都必须做溢出与范围校验后使用。

### 3.3 早期内核初始化顺序

目标顺序如下；任一步骤失败都应输出可定位的诊断并停机，而不是继续使用未初始化的状态。

1. **早期串口与日志。** 初始化 COM1 的 16550 兼容串口（QEMU `-serial stdio` 的默认路径），提供轮询写出的早期日志。此时不使用中断。日志是 M0 的唯一验收界面。
2. **确认 Limine 基线并复制启动信息。** 检查 Base Revision tag 是否受支持；读取 HHDM、内存映射、模块、可执行地址。将需要长期使用的数据复制到内核自有区域，或将其内存范围标记为“暂不可回收”。
3. **建立自己的 GDT / TSS。** 入口时 Limine 的 GDT 在 bootloader-reclaimable 内存中，且只有基础代码/数据段。内核创建新的 GDT（内核代码/数据、用户代码/数据、TSS）、TSS（RSP0 内核栈、IST 用于 `#DF`/NMI）并在加载后重新加载段寄存器；在 GDT/TSS 就绪前不得回收相应内存。
4. **IDT 与异常/中断框架。** 安装 256 项 IDT；为 CPU 异常和 IRQ 写汇编 trampoline；捕获 `#DF` 使用独立 IST 栈；在 Rust 中处理并打印错误码、出错 RIP/RSP、CR2 等诊断。把“用户态故障 → 终止任务”和“内核故障 → panic”分开（M2 前先统一 panic，M2 区分）。
5. **CPU 特性与 CPU 平台。** 用 CPUID 检测 NX、SMEP、SMAP、PAT 等；启用 NX（若尚未启用）；核验 Limine 已初始化并屏蔽旧 PIC 的 LAPIC 状态，设置自己的 LAPIC 定时器与中断向量分配规则（不重复启用 8259 PIC）。SMEP/SMAP 若 CPU 支持，在 M1 完成基础开启与自测，M2 进入 Ring 3 前复核并加入用户态负向测试；不支持时打印明确降级。M0 若只需要串口，可先不启用定时器，但 M1 必须进入定时中断状态。
6. **物理内存管理。** 从内存映射中扣除内核镜像、模块、启动信息、帧分配器自身、ACPI、framebuffer、MMIO 等区域，建立帧分配器；随后建立内核堆（见 [04 · 内存管理](04-memory-management.md)）。
7. **内核页表重建。** 在自有页面中建立新的页表：内核镜像按段设置 `RX`/`R`/`RW`、`NX`；HHDM 设为 `RW + NX`（设备 MMIO 不通过 HHDM 直接访问；framebuffer 缓存属性按协议单独处理）；不再保留不必要的低地址 identity map。Limine 入口时 HHDM 是 supervisor RWX，重建后必须变成 RW+NX 并验证。切换到新地址空间并验证内核仍可执行，再回收 bootloader 页表所在区域。
8. **对象系统与调度器。** 初始化能力表/对象表、root `Realm`、`Task`/`Thread`、轮转调度器、定时器 tick 与 idle。
9. **启动 `init`。** 从标记为 `init` 的 Limine 模块读取 ELF；运行 bootstrap loader（见 §3.4）；创建 `init` 的地址空间、能力空间与启动信息页；授予初始能力；创建主线程并进入 Ring 3。M2 测试构建也可以由同一 bootstrap 路径装载额外的测试任务模块，但生产镜像只启动 `init`。

> **安全注意：** 在启用 Ring 3 前，内核应完成 SMEP/SMAP 等基础隔离配置（如果 CPU 支持），避免用户态代码在缺少保护的情况下运行；M1 做基础开启/自测，M2 做完整负向测试。SMEP/SMAP 的精确启用时点与回退策略见 [07 · 安全模型](07-security-model.md)。

### 3.4 `init` 的 bootstrap 装载

首个用户态任务不能依赖尚不存在的用户态 loader，因此内核保留一个**范围严格受限**的 bootstrap ELF loader：

- 只接受 ELF64、小端、`ET_EXEC`、x86-64、静态链接（无 `PT_INTERP`、不处理重定位）的启动镜像（生产镜像只有 `init`；M2 测试构建可包含测试任务）；镜像由构建系统生成并通过 Limine 模块传入，属于启动信任根的一部分。
- 校验 ELF 头、程序头表、段范围与对齐，拒绝重叠/越界的 `PT_LOAD`；只映射可读/可写/可执行权限合法的段；设置 `W^X`；用户栈单独分配并保留 guard page。
- 把 `initrd`（原始字节或只读 `MemoryObject`）与启动信息交给 `init`；启动信息中记录 ABI 版本、initrd 大小/句柄、初始能力槽含义。
- 内核**不**在启动后接受任意的“加载 ELF”请求。M3 起，`init` 内的最小用户态 loader 使用 `Realm`/`Task`/`MemoryObject` 能力装载 `console` 与测试程序；M4 把它发展为通用 loader/procmgr，负责其余程序的 ELF 校验、映射与启动。这条边界在 [05 · 任务、IPC 与能力](05-tasks-ipc-capabilities.md) 中详细说明。

如果 bootstrap loader 变得难以审计，备选方案是把 `init` 做成由构建期生成的固定布局镜像（不进入内核解析 ELF）；该备选不改变本阶段接口语义，留待 M2 实施时评估。

### 3.5 进入用户态与启动完成

- 用 `iretq`（M2 初始实现）或受控的返回路径恢复用户 RIP/RSP/RFLAGS 和段选择子；`CS` 必须指向 Ring 3 代码段，`SS` 指向用户数据段。
- 用户态入口遵守 `hills-abi` 约定的寄存器和栈对齐；`init` 从启动信息中取得初始能力句柄。
- 当 `init` 成功运行并把首条用户态日志写入控制台/启动控制台时，M2 的启动验收通过。M3 之后“启动完成”的判定改为 `init` 拉起服务并启动 shell；具体输出标记见 [08 · 测试与运维](08-testing-and-operations.md)。

## 4. 地址空间布局

```text
0x0000_0000_0000_0000  ┌────────────────────────────────────────────┐
                       │ 未映射页（空指针保护）                      │
0x0000_0000_0010_0000  ├────────────────────────────────────────────┤
                       │ 用户态地址空间（每 Task 独立）              │
                       │   ELF 映像 / MemoryObject 映射             │
                       │   用户栈（向低地址增长） / guard page       │
0x0000_7fff_ffff_ffff  └────────────────────────────────────────────┘  ← 4 级分页用户上界
0xffff_8000_0000_0000  ┌────────────────────────────────────────────┐
                       │ 内核高半区（所有任务共享的映射）            │
                       │   HHDM：基址由 Limine 返回，不写死          │
                       │   内核镜像（链接于 ≥ 0xffffffff80000000）   │
                       │   内核动态区：内核栈、堆、对象、页表页      │
0xffff_ffff_ffff_ffff  └────────────────────────────────────────────┘
```

**约束与说明**

- 采用 4 级分页（48 位虚拟地址）；用户态只使用低半区，内核只使用高半区。用户地址必须通过 canonical 检查和范围检查才能交给内核处理。
- M0/M1 启动配置显式关闭 KASLR/随机化（保持地址可复现）；这是测试基线，M7 再评估 KASLR/ASLR，不改变用户 ABI。
- 内核镜像由链接脚本放在 `0xffff_ffff_8000_0000` 及以上的高半区，符合 Limine 对非可重定位可执行文件的要求；实际段边界由链接脚本符号给出，代码不另写魔数。
- HHDM 覆盖由 Limine 映射的物理区域，其基址随机/可变；内核必须通过响应获得基址。内核动态映射区（内核栈、堆、对象存储等）在 M1 初始化时根据 HHDM 与地址空间占用选出，记录在启动日志中，不假定固定地址。
- 用户态首版不启用 ASLR，布局可重复以便测试；ELF loader 为每个任务创建独立页表根。M7 评估 KASLR/ASLR。
- 每个任务的内核高半区**共享同一套内核映射**。M7 引入 KPTI 时，用户页表会移除大部分内核映射，仅在陷阱入口切换；这是后续变更，不影响用户地址布局的 ABI。

## 5. 分页、缓存与保护

- **页大小：** 初始以 4 KiB 为基本映射粒度；大页（2 MiB）只在有测量依据后作为内核映射优化，不改变接口。
- **权限：** 内核 text = `RX`（不使用 W+X 的段）；rodata = `R + NX`；data/BSS/内核栈/堆 = `RW + NX`（栈按需加 guard page）；HHDM = `RW + NX`；设备 MMIO = 按设备要求设置缓存属性（如 UC/WC）且 `NX`。
- **W^X：** 用户映射不得同时可写、可执行。需要 JIT 的场景不在 v0.x 范围内；可写内存若要变可执行，必须通过显式、可审计的 `MemoryObject` 权限变化，不能原地“既写又执行”。
- **缓存属性：** x86-64 的 PAT 可用于区分 WB/UC/WC 等；MMIO 必须显式映射，不能依赖 HHDM 的默认 WB 映射访问设备寄存器。Limine 已对 framebuffer 做 WC 处理，内核 HHDM 使用时要遵循协议缓存约定。
- **页表隔离：** 每个用户任务有独立 PML4；内核 PML4 项在所有任务间一致。切换任务时更新 CR3；单核阶段仅在上下文切换时切换，M6 起需要 TLB shootdown 与 PCID 评估。
- **无效访问：** 没有 demand paging 时，未映射地址访问触发 `#PF`；用户态指针越界在内核 `copy_from_user` 路径中先检查，失败返回错误，不把异常带进内核。

关于页表数据结构、物理帧分配器与 `MemoryObject` 的具体设计，见 [04 · 内存管理](04-memory-management.md)。

## 6. 中断、异常与系统调用入口

### 6.1 异常与中断

- 向量 0–31 保留给 CPU 异常；外部中断、LAPIC 定时器、IPI 与 MSI-X 使用其余向量。具体编号在 `arch/x86_64` 中集中定义，不在业务代码里散落。
- 每个异常/中断入口由汇编 trampoline 保存必要寄存器并切换到内核栈（从用户态进入时使用 TSS.RSP0；`#DF` 与 NMI 使用 IST）；之后调用统一的 Rust 分发函数。
- 中断顶半部（top half）只做最小工作：确认来源、必要时 EOI、向绑定到该中断的 `Notification` 发送位信号，然后返回。设备寄存器的确认与数据搬运由用户态驱动完成；这避免把驱动逻辑塞进中断上下文。
- 内核态异常意味着不变量破坏：打印足够诊断后 panic/halt。用户态异常由内核终止该任务并把退出原因交给进程管理路径处理；其他任务不受影响。
- 中断与内核临界区：单核阶段用短时间关中断保护调度器/对象表等关键结构；临界区不得阻塞。M6 的 SMP 设计必须重新审查并替换这些假设，不能直接沿用。

### 6.2 系统调用入口

- 使用 `syscall` 指令进入；在 MSR 中配置入口地址、段选择子和用户 RFLAGS 掩码（如 `IA32_STAR`、`IA32_LSTAR`、`IA32_FMASK`、`EFER.SCE`；以 Intel SDM / AMD APM 为准）。x86-64 的 `syscall` 不自动切换栈，入口必须经 `swapgs`/per-CPU 数据切到内核栈，并保存用户 RSP/RIP/标志。
- 入口先验证用户 RIP/RSP 的 canonical 与范围，再进入 Rust 分发；返回路径必须确保用户端重新获得正确的 GS 与寄存器。
- 初始系统调用集合见 [02 · 架构 §6.1](02-architecture.md)。精确的寄存器约定与错误码在 M2 的 ABI 文档中冻结；用户态只通过 `hills-rt` / `hills-abi` 使用，不直接内联汇编散落各处。
- 中断门与系统调用入口的栈对齐、红区（red zone）与浮点/SIMD 状态处理必须在 M2 设计实测。内核目标不使用浮点/SIMD；用户态浮点上下文是否支持留给后续版本，避免在陷阱路径中隐含未保存的状态。

### 6.3 调试与崩溃路径

- 内核 panic 输出到串口：panic 消息、位置、CPU、异常/错误码、CR2（若适用）、RIP/RSP、栈回溯（符号化工具支持见 [08 · 测试与运维](08-testing-and-operations.md)）。
- QEMU 调试时可配合 GDB stub、QEMU 异常日志和 `info registers`/`info mem`；串口日志是自动化测试的稳定接口。
- 早期日志使用简单行格式（例如 `[hills] stage=...`），方便 CI 断言；正式结构化日志格式在 M1 固定并保持向后兼容到 v1.0。

## 7. 平台相关边界与未来扩展

- 架构相关代码放在 `kernel/hills-kernel/src/arch/x86_64/`；内存管理、对象与调度器通过少量 trait/接口使用它。v0.x 只有一个实现，不为了“通用性”过早抽象多架构。
- ACPI 解析尽量后置：M1 只需从 RSDP 找到必要表（如 MADT）为定时器/中断服务；M5 的 PCI ECAM（MCFG）供用户态 devmgr 与驱动使用。复杂 AML 解释器不在路线图内。
- SMP、framebuffer、真实硬件支持分别留给 M6/M7 之后的专项设计与 ADR，不在本阶段伪装成已解决。
- 真实硬件上的 UEFI 启动（无 Limine 的可用磁盘时）可以通过制作 UEFI 可启动镜像覆盖；确认硬件支持列表后再写入发布声明。

## 8. 启动验收要点

| 阶段 | 可观察结果 | 失败即不通过 |
|---|---|---|
| M0 | QEMU/OVMF 启动；串口打印内核版本、Limine 基线/HHDM/内存映射摘要；panic 路径有诊断；自动退出 | 需要人工按键、无日志、静默重启、映射信息缺失 |
| M1 | 自建 GDT/IDT；异常测试可控；APIC 定时器 tick；帧分配/堆自测；新页表 W^X/NX 验证 | 异常触发 triple fault；回收仍被使用的 bootloader 内存；用户报告不可信 |
| M2 | `init` 在 Ring 3 运行；`yield`/`exit`/最小 `invoke` 工作；用户故障只终止任务；SMEP/SMAP 启用（若支持） | 用户异常导致内核 panic；W^X 被绕过；启动后无法回收 init 以外任务 |

具体命令、串口断言文本与 CI 矩阵见 [08 · 测试与运维](08-testing-and-operations.md) 与 [09 · 路线图](09-roadmap.md)。
