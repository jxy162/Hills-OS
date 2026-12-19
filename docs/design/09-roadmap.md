# 09 · 路线图与里程碑

> **状态：** Phase 0 设计基线 0.1 · 2026-12-19  
> **说明：** 本文件是计划，不是完成报告。除 Phase 0 外，以下里程碑均**尚未实现**。  
> **相关文档：** [01 · 愿景与范围](01-vision-and-scope.md) · [02 · 架构](02-architecture.md) · [08 · 测试与运维](08-testing-and-operations.md) · [10 · 开放问题](10-open-questions.md)

## 1. 路线图逻辑

Hills OS 用八个里程碑（M0–M7）把“从零到 v1.0”拆成可验收的小山丘。每个里程碑都要求：**能启动/运行、能演示、自动测试通过、文档更新**。里程碑之间以能力依赖排序，不按日历承诺日期。

```text
Phase 0（已完成）        研究与设计基线、ADR、学习资料、public 仓库
     │
     ▼
M0  初见 · First Light   可复现构建 + QEMU/OVMF 启动 + 串口启动日志 + CI 冒烟
     ▼
M1  山脚 · Foundation    CPU 异常/中断/定时器 + 物理内存/堆 + 自建页表/NX/W^X
     ▼
M2  越界 · Ring Three    Task/Thread + 轮转调度 + Ring 3 + syscall + 基础能力
     ▼
M3  回声 · Voices        Endpoint/Reply/Notification + 能力转移 + 用户态 console
     ▼
M4  营地 · Camp          用户态 loader/procmgr + initrd/ramfs/VFS + shell
     ▼
M5  石阶 · Stone Steps   virtio-blk 用户态驱动 + 块服务 + GPT/ext2 + 持久化
     ▼
M6  群峰 · Many Peaks    SMP + 每 CPU + IPI/TLB shootdown + 并发正确性
     ▼
M7  山脊 · Ridge         安全加固（KPTI/IOMMU/KASLR 等）+ 审计/发布 → v1.0
```

**版本对应：** v0.1 = M0–M4；v0.2 = M5–M6；v1.0 = M7。

**体量提示（不是时间承诺）：** M0 较小；M1–M3 是“把内核骨架做对”的阶段；M4–M6 每个都是较大的系统集成阶段；M7 是收口与加固。对单人学习节奏而言，M2、M4、M5、M6 都可能需要跨数周甚至更久；在任何阶段，先保证上一座山丘的验收，再开始下一座。

## 2. Phase 0 · 研究与设计（当前状态）

**目标：** 在写第一行内核代码之前，把方向、边界、资料与验收标准想清楚，并留下可公开审阅的基线。

**已完成（2026-12-19）**

- 联网调研与 5 篇研究笔记：[启动/平台/内存](../research/01-platform-boot-and-memory.md)、[内核/IPC/调度](../research/02-kernel-architecture-ipc-scheduling.md)、[存储/文件系统/驱动](../research/03-storage-filesystems-drivers.md)、[工具链/测试/调试](../research/04-toolchain-testing-debugging.md)、[先例/安全/学习](../research/05-prior-art-security-and-learning.md)；
- 设计基线与 ADR：架构、启动、内存、任务/能力/IPC、文件系统/设备、安全、测试、路线图与本文件；
- [学习路径](../learning-path.md)、[参考资料](../references.md)；
- 公开仓库 `jxy162/Hills-OS` 与上述文档。

**验收：** 文档互相一致；关键决定有 ADR 与备选方案；事实有来源；没有把计划说成已实现；仓库公开可读。

**不包含：** 任何内核/用户态代码、构建脚本、QEMU 运行结果。仓库中的“目录/命令/文件名”是目标约定，不是当前事实。

## 3. 里程碑总表

| 里程碑 | 主题 | 一句话目标 | 主要依赖 | 体量估计 |
|---|---|---|---|---|
| **M0** 初见 · First Light | 启动与工程基线 | 在干净环境中一条命令构建，并在 QEMU/OVMF 中看到第一条内核日志 | Phase 0 | 小 |
| **M1** 山脚 · Foundation | CPU 与内存基础 | 自己接管异常、中断、时间与物理/虚拟内存，并证明 W^X/NX 与内存记账正确 | M0 | 中 |
| **M2** 越界 · Ring Three | 用户态与调度 | 进入 Ring 3，建立 Task/Thread 调度、地址空间、最小能力与 syscall 边界 | M1 | 大 |
| **M3** 回声 · Voices | IPC 与能力 | 用能力化的同步 IPC 把内核与用户态服务连接起来；用户态 console 上线 | M2 | 大 |
| **M4** 营地 · Camp | 可用的用户态 | 从 initrd/ramfs 启动服务与程序，拥有 VFS、shell 与进程管理 | M3 | 大 |
| **M5** 石阶 · Stone Steps | 持久化与用户态驱动 | 用户态 virtio-blk 驱动 + ext2，文件跨重启保留 | M4 | 大 |
| **M6** 群峰 · Many Peaks | 多核与并发 | 正确启动 AP、并发运行与 IPC、TLB 一致性经压力验证 | M4/M5 | 大 |
| **M7** 山脊 · Ridge | 安全加固与 v1.0 | 补齐 KPTI/IOMMU/DMA 隔离等，完成审计、文档与发布 | M6 | 中大 |

“主要依赖”是建议顺序，不是严格阻塞；例如 M5 的 virtio 调研或 M6 的锁设计可以提前做原型，但里程碑验收必须在其依赖稳定后进行。

---

## 4. M0 · 初见 · First Light

**目标：** 建立一条可重复的“构建 → 镜像 → 启动 → 观察 → 判定”闭环。它本身不做有野心的 OS 功能，但没有它，后面所有工作都无法可靠验证。

**必须交付**

- Cargo workspace 骨架、固定日期的 Rust nightly 工具链、`rust-toolchain.toml`、`Cargo.lock`；M0 使用内置 `x86_64-unknown-none`（`rust-lld`、无自定义 target/`build-std`/`alloc`，见 [ADR-0004](../adr/0004-language-and-toolchain.md)）；
- 构建/镜像/运行入口（规划为 `cargo xtask build`、`run`、`test`、`test-host`，M0 固定并写入 README）；主环境 WSL2 Ubuntu 24.04，CI 为 `ubuntu-24.04` + QEMU TCG；
- M0 工具链候选（研究时点，须实测后锁定）：Limine v12.12.0 + `limine` crate 0.6.5（社区绑定，需锁定并审来源；不照抄仍 pin 0.5/v10 的旧模板）、Ubuntu 24.04 的 QEMU/OVMF 包；禁止 `latest` 下载；
- Limine 配置、UEFI 可启动镜像构建脚本、QEMU/OVMF 启动脚本（QEMU 以 `q35` + OVMF 为目标，串口输出可被主机测试驱动器读取）；
- 内核入口汇编：建立初始栈、清 BSS、取得 Limine 响应；早期 16550 串口输出；版本/构建信息、Limine 基线与 HHDM/内存映射摘要日志；
- 最小 panic 处理（含位置与基本诊断输出；不依赖堆与中断）；
- 自动退出/测试驱动与第一次 CI 冒烟：计划采用 `isa-debug-exit`（成功退出码 33、失败 35）并同时校验串口标记、退出状态与超时（`HILLSOS:BOOT_BEGIN`、`HILLSOS:BOOT_OK`、`HILLSOS:PANIC` 等；M0 冒烟确认）；固定 QEMU/OVMF 版本或容器镜像；
- README 中可执行的开发环境说明与 M0 已知限制。

**验收（全部满足）**

1. 在一个干净的 Linux/WSL2/容器环境中，按 README 用固定版本依赖完成构建；`cargo xtask test-host` 运行非空的宿主端单元测试；并启动到串口出现约定的启动标记。
2. 无人工交互即可完成：测试驱动器启动 QEMU（显式 `-accel tcg`，串口落到文件），在超时内看到 `HILLSOS:BOOT_BEGIN` 与 `HILLSOS:BOOT_OK`、QEMU 退出码 33，且无 `HILLSOS:PANIC`，则判定成功；缺少标记或超时则失败并保留日志。不得同时传 `-no-shutdown`。
3. CI 在 `ubuntu-24.04` 上运行相同构建与启动测试，连续两次通过；失败时上传串口/QEMU 日志与产物。
4. 负向用例均明确失败且 runner 非 0：panic 注入（`HILLSOS:PANIC`、退出码 35 或非 33）、hang 注入（超时）、坏镜像/坏配置（失败并留日志）——不能卡住或假通过。
5. 启动日志中能看到 Limine 协议基线（期望 6）、HHDM 偏移、内存映射汇总与内核版本；版本全部进入构建清单（rustc/cargo、Limine tag/SHA-256、OVMF/QEMU 等）；无 `latest` 或未记录的环境依赖。
6. 手工验收：QEMU `-s -S` + `rust-gdb` 能在 `kmain` 下断点，继续后仍成功启动；GDB 不进入 CI 门禁。

**明确不做：** 自己写 bootloader；完整 IDT/异常框架（M1）；物理帧分配器/堆（M1）；用户态（M2）；持久化。

**风险/注意：** 工具链与引导器版本漂移、OVMF 路径差异、QEMU/Windows 加速差异、自动退出机制的跨平台差异。M0 要把“版本固定 + 单一入口 + CI 复现”当作核心交付，而不是一次性手工跑通。

---

## 5. M1 · 山脚 · Foundation

**目标：** 把内核的 CPU 与内存基础做对：能捕获故障、计时、分配物理页、建立自己的地址空间，并让保护属性可验证。

**必须交付**

- 自建 GDT/TSS/IDT 与异常/中断 trampoline；`#DF`/NMI 使用独立 IST 栈；用户/内核故障路径的区分接口（M2 前可先统一 panic）；
- 核验 Limine 已初始化/屏蔽旧 PIC 的 LAPIC 状态，配置 LAPIC 定时器 tick；最小 ACPI 解析（从 RSDP 找到必要表，如 MADT；M6 前补齐 AP 所需表）；HHDM 与内存映射的正确使用；
- buddy 物理帧分配器（支持连续块、合并、耗尽处理、清零）、内核页直接映射、内核堆；内核栈 guard page；
- 自建页表：内核镜像按段设置 RX/R/RW，HHDM= RW+NX，CR0.WP、NX、W^X 生效；用新页表接管并回收 bootloader 内存；
- M1 启动自测：分配/释放/合并/连续块/耗尽、页表映射与权限、异常/定时器、内存保留/回收记账、清零校验；
- 串口启动摘要与内存统计；CPU 特性检测（NX/SMEP/SMAP/PAT 等）；若支持，M1 开启 SMEP/SMAP 并做基础自测（M2 做完整用户态负向测试）。

**验收（全部满足）**

1. 启动自测通过，串口结果行明确；重复多次结果一致，无 triple fault。
2. 在测试构建中触发断点、页错误等异常，能进入受控处理器、输出诊断并停在已知状态；double fault 走 IST 而非三连故障。
3. LAPIC 定时器 tick 计数稳定增长；中断开启后系统仍可继续执行与打印。
4. 物理帧分配器压力测试后空闲帧计数回到预期；连续块/合并/耗尽行为正确；`MemoryObject` 尚可不存在，但分配器接口可测。
5. 自建页表切换后系统继续运行；NX/WP 负向测试通过（写只读页、执行 NX 页被捕获）；HHDM 不可执行；bootloader 内存回收顺序有测试或显式断言。
6. 代码与文档记录：内核地址布局、内存区保留清单、可调常量；自测纳入 CI。

**明确不做：** Ring 3、Task/Thread 调度、IPC、能力完整模型、文件系统、驱动、SMP。M1 的内核仍是单核、单地址空间启动阶段。

**风险/注意：** 页表重建时丢失当前代码映射；在仍使用 Limine GDT/页表时回收其内存；HHDM 偏移假设错误；APIC/定时器校准错误；内存分配器 double-free 或位图边界错误。对应测试必须早写。

---

## 6. M2 · 越界 · Ring Three

**目标：** 从“内核能跑”跨到“隔离的用户任务能跑”：Task/Thread 模型、调度、Ring 3、syscall 与能力句柄的基础闭环。

**必须交付**

- `Realm`、`Task`、`Thread`、`MemoryObject` 基础对象模型与生命周期；CSpace 与带代际的不透明句柄；基本 `cap_copy`/`cap_mint`/`cap_delete`（`cap_revoke` 可在 M3 完整化）；
- 每个 Task 独立地址空间（独立 PML4 + 共享内核高半区）；内核栈、用户栈、guard page；上下文切换；
- 单核抢占式轮转调度器、idle；时间片由 LAPIC tick 驱动；`yield`/`exit`；
- x86-64 `syscall` 入口：`IA32_STAR`/`IA32_LSTAR`/`IA32_FMASK` 等初始化、`swapgs`/per-CPU 内核栈、用户上下文保存/恢复、canonical 用户范围校验；最小系统调用集合：`invoke`、能力基础操作、`yield`、`exit`；
- `init` 的 bootstrap ELF 装载（仅启动模块）与进入 Ring 3；初始能力（root Realm、initrd、boot console 等）；boot console 临时能力；
- 用户态故障终止任务（不 panic 内核）；用户指针校验基础；SMEP/SMAP（若 CPU 支持）；W^X 强制；
- 测试构建下由内核 bootstrap 装载第二个/多个 Ring 3 测试任务（不通过公共用户态 API）；用于验证抢占、yield、故障隔离与退出清理；
- 文档：ABI 寄存器/错误码/句柄格式、启动信息与初始能力槽位；更新安全/测试矩阵。

**验收（全部满足）**

1. `init` 在 Ring 3 运行并通过 boot console 输出可识别日志；内核日志确认用户态来源与入口。
2. 测试构建中至少两个 Ring 3 任务通过 `yield`/时间片轮转交替运行；无限循环任务会被 tick 抢占。
3. 任务越界访问、非法指令、写只读/执行 NX 页时：仅该任务终止，内核和其他任务继续运行并打印诊断；任务退出后资源/配额计数回到预期。
4. 无效/过期/错误类型句柄、越权操作被拒绝；用户程序不能访问内核地址或执行特权指令。
5. W^X 负向测试、用户指针边界测试、SMEP/SMAP 负向测试（支持时）通过。
6. 测试可一键运行并通过 CI；串口结果行稳定。

**明确不做：** Endpoint 同步 IPC 与用户态服务通信（M3）；通用用户态 ELF 装载器与 VFS（M3/M4）；磁盘；SMP。M2 的测试任务装载是内核 bootstrap 行为，不应成为用户态可调用的“内核 exec”接口。

**风险/注意：** 上下文切换与 syscall 入口的栈/寄存器细节；SMEP/SMAP 与换栈顺序；用户页表与内核映射共享；调度器竞态与中断屏蔽；bootstrap loader 攻击面。M2 之前/期间应完成 ABI 草案与一次 `unsafe` 评审。

---

## 7. M3 · 回声 · Voices

**目标：** 让任务之间通过能力化 IPC 协作，并把内核的 boot console 替换为用户态 console 服务。

**必须交付**

- `Endpoint`、`Reply`、`Notification`：`send`/`recv`/`call`/`reply`；同步 rendezvous、FIFO 等待队列、badge；消息内联上限与能力槽上限；大块数据经 `MemoryObject` 共享；
- 能力经 IPC 转移（校验 `GRANT`、预留目标槽、原子交付/失败）、权限衰减、badge 只能从无到有一次；`cap_revoke` 在 M3 覆盖 Endpoint/Notification/Realm 等控制型对象并测试派生上限；阻塞/退出/销毁时唤醒等待者；
- Notification 64 位语义、单等待者；`IoRegion`（COM1 端口范围）与受限端口读写路径；用户态 `console` 服务（独立任务），通过 `init` 启动；
- **`init` 内的最小用户态 ELF 装载器：** 从 initrd/启动模块读取 `console` 与测试程序 ELF，使用 `Realm`/`Task`/`MemoryObject` 能力创建任务、映射、安装初始能力并启动；M4 再发展为通用 `procmgr`；
- boot console 退役（默认不再向普通任务提供；测试构建可保留诊断开关）；init 删除直接串口能力，把串口仅交给 console 服务；
- 能力与 IPC 的安全测试矩阵（越权、无 GRANT、重复回复、中途退出、CSpace 满、撤销后语义等）；更新 ABI 文档（Endpoint 操作、消息布局、能力操作）。

**验收（全部满足）**

1. 两个用户任务完成同步 ping-pong 与 `call`/`reply`；服务端能区分多个客户端（badge）；客户端只拿到 `SEND` 能力，服务端只持有 `RECV` 能力也能工作。
2. `init` 通过最小用户态 loader 启动独立的 `console` 服务；`init`/测试任务通过 console 端点输出，串口日志来自 console 服务而非内核代理；boot console 不再出现在正常路径。
3. 能力转移/衰减/撤销（M3 范围）的正向与负向测试通过；无 `GRANT` 不能转移、badge 不能重铸；接收者 CSpace 满/能力非法时没有半安装状态；撤销/删除后旧句柄失败且对象引用计数正确；MemoryObject 的撤销不回溯映射这一边界被测试/文档确认。
4. 客户端或服务端在阻塞调用中退出：对端在有限时间内收到错误并被唤醒，无悬挂线程、无 UAF；重复 Reply、伪造 Reply 被拒绝。
5. 大块数据共享经 `MemoryObject` 正确完成；消息/IPC 压力测试（多客户端、多次往返）通过且无资源泄漏。
6. 全部测试在 CI 中重复通过；文档与已知限制更新。

**明确不做：** 通用 VFS/ramfs/shell（M4，但 initrd 解析与最小 loader 已在本阶段出现）；设备 MMIO/IRQ（M5）；持久化；超时/取消；多等待者 Notification。M3 的 console 通过受限端口 I/O 访问 COM1，不引入通用 I/O 框架。

**风险/注意：** 同步 IPC 死锁/唤醒竞态；Reply 生命周期；服务/客户端退出清理；能力撤销与对象释放；最小 loader 的边界校验；`init` 仍是高权限。M3 的验收必须建立在可重复的失败路径测试上。

---

## 8. M4 · 营地 · Camp

**目标：** 系统从“能 IPC 的演示”变成“可以交互使用的用户态小系统”：文件、程序、shell 与进程管理。

**必须交付**

- `vfs` 用户态服务：路径解析、句柄（连接范围）、协议（open/read/write/stat/readdir/create/mkdir/unlink/rename/sync/close）；initrd（USTAR）导入的 ramfs；共享 `MemoryObject` 数据面；单主体访问边界文档化；
- 通用用户态 `procmgr`/loader（由 M3 的 init loader 演化）：从 VFS 读取 ELF、校验并加载、创建 Task、传递参数/能力/标准控制台与 VFS 端点、启动；退出状态/等待/回收；
- `shell`：交互式命令行；通过 console 输入输出（M4 加入串口输入；可先轮询，后续接中断）；基础命令（ls/cat/echo/mkdir/rm/ps 或等价）；能启动用户程序；
- init 启动 console、vfs、shell 的启动顺序与能力分配；移除/注销不必要的调试后门；boot console 不再参与正常路径；
- 进程生命周期/回收测试：退出码、崩溃、子进程回收、文件句柄清理；VFS 路径/句柄/缓冲边界测试；`..` 逃逸与坏 ELF 负向测试；
- 初次整理用户态 ABI/协议版本与开发文档；M4 验收演示脚本与 CI。

**验收（全部满足）**

1. QEMU 启动后自动/交互进入 shell 提示符；可列出 initrd/ramfs 文件并读取内容；通过 shell 创建、写入、重命名/删除（以实际实现命令为准）文件并读回。
2. shell 能请求 `procmgr` 从 VFS 装载并运行一个用户态 ELF，取得参数与退出码；运行结束后资源释放，后续程序可继续运行。
3. 一个用户程序崩溃/退出不影响内核、shell 或 VFS；父任务能取得退出状态；无进程/内存/句柄泄漏（计数器验证）。
4. 非法路径（`..` 越界、超长）、错误句柄/归属、共享缓冲越界、损坏 ELF 被拒绝；VFS 服务不因单个恶意请求破坏内核或泄漏其他任务内存。
5. console 输入/输出在正常路径可用；M4 的启动测试可自动断言关键输出并完成一次运行/退出的端到端流程。
6. 文档记录 VFS 协议、文件句柄归属、单主体限制与已知缺口；CI 通过。

**明确不做：** 持久化文件系统、块设备、virtio、ext2（M5）；多用户/登录；图形界面；异步 I/O/文件锁/mmap。

**风险/注意：** init 职责过大（console/vfs/loader/shell）；VFS 协议与并发请求；用户态 loader 的 ELF 校验；进程退出与阻塞 IPC 的清理；单主体模型被误解为安全隔离。M4 结束时应评审是否把 `procmgr` 独立成服务与拆分 init 权限。

---

## 9. M5 · 石阶 · Stone Steps

**目标：** 把文件真正落到磁盘：用户态 virtio-blk 驱动、块服务、ext2，以及重启后仍然存在的文件。

**必须交付**

- QEMU `q35` + OVMF 下的 PCI ECAM 枚举（由 ACPI MCFG 发现），匹配现代 virtio-blk-pci 设备；`io`/MMIO 资源发现与能力派生；
- 用户态 `virtio-blk` 驱动：现代 virtio PCI 接口、split virtqueue（最终选择在 M5 前确认）、feature negotiation、队列初始化与复位、请求提交/完成、错误处理；DMA 连续 `MemoryObject` 与 DMA 地址接口；M5 首版 bounce buffer；
- 块服务协议（INFO/READ/WRITE/FLUSH）与 `vfs` ext2 后端；**GPT 由块服务解析**并暴露分区 `BlockHandle`（主 GPT 校验；损坏拒绝，不自动修复）；ext2 只读路径 → 读写路径（4 KiB、revision 1、普通文件/目录；direct/single/double 读写、triple 只读）；挂载 `/data`；superblock clean/dirty 状态、同步写穿、`FSYNC`→`BLK.FLUSH` 成功、正常卸载后 host `e2fsck -fn` 干净；
- 受控 DMA 内存 ABI：`Realm` 在专项权限/配额下创建 `CONTIGUOUS | DMA` 的 `MemoryObject`；仅受信服务可取得 `DmaAddr`（M5=PA，M7=IOVA），普通对象不能查询物理地址；释放前必须停 DMA/复位设备；用户态驱动使用 bounce buffer；
- `IrqHandler` + Notification 接入块完成中断（允许先轮询通过，但必须在本里程碑内至少有一次真实中断块请求；目标由内核负责 MSI-X/向量编程与 EOI，驱动 `bind_notification`；若最终只用轮询或采用不同中断方案，需书面 ADR，不能默默省略）；
- 测试：`mke2fs` 预建镜像、QEMU 附加 virtio 磁盘、shell/测试任务写入文件、正常关机、重启读回；`e2fsck -fn` 干净；损坏/不支持 ext2 feature、只读挂载、磁盘满、非法队列消息的负向测试；
- 文档与安全声明：M5 无 IOMMU 的 DMA 缺口显著标注；单主体/无 journaling/崩溃一致性限制；M5 的已知限制清单；CI 运行持久化测试（可分开/条件触发）。

**验收（全部满足）**

1. QEMU 启动进入用户态系统，用户态 `virtio-blk` 驱动（不是内核内驱动；modern `0x1AF4:0x1042`、split queue、单请求）访问虚拟磁盘；块读写/flush 的基础测试通过；GPT 分区 `BlockHandle` 与损坏 GPT 拒绝测试通过。
2. 通过 VFS 在 `/data` 写入带随机内容/嵌套目录的文件，`sync`/正常卸载后重启，再次读取内容一致；宿主 `e2fsck -fn` 返回干净。
3. 只读挂载不修改磁盘；脏/损坏/不支持 feature 的镜像被安全拒绝；写入受限时返回错误且不破坏可检测状态；必要的负向样本进入测试集。
4. 至少一个由设备中断驱动的块请求完成路径被验证（或按 ADR 的明确变更处理）；无永久挂起/内核 panic（在正常和可恢复错误下）。
5. 所有测试可在 CI/本地脚本中重复；M5 的已知安全缺口写入 `SECURITY.md`/威胁模型；文档与实现一致。

**明确不做：** IOMMU/DMA domain（M7）；通用 PCI/设备驱动模型、热插拔、真实硬件磁盘；ext3/ext4 journaling、校验和、自定义 FS；根分区迁移、FAT32；多用户文件权限；零拷贝/页缓存。**M5 绝不宣称“驱动完全隔离”**。

**风险/注意：** virtio 初始化/队列顺序错误、DMA 地址错误、MMIO 缓存属性/屏障、ext2 写入破坏、GPT 细节、脏状态处理、测试数据污染；M5 范围大，可拆为 M5a（块服务/只读 ext2）与 M5b（写路径/持久化/中断）两个内部检查点，但对外仍是一个里程碑验收。

---

## 10. M6 · 群峰 · Many Peaks

**目标：** 从单核正确走向多核正确：让多个 CPU 能安全地运行任务、分配内存与 IPC，而不破坏已有不变量。

**必须交付**

- AP bringup：使用 Limine MP 响应/ACPI MADT 获取 CPU 信息；AP 启动 trampoline；每 CPU 数据区与 GS 基；
- 调度器扩展到每 CPU 运行队列（或经 ADR 的等价设计）与基本负载均衡；至少不要求高级调度策略；保持轮转公平性测试；
- 并发原语：自旋锁/中断安全锁（按需）；对象表、分配器、能力空间、调度器、IPC 等待队列的并发安全；明确锁顺序；
- IPI 与 TLB shootdown；跨 CPU 的 `unmap`/权限变更正确性；AP 的中断路由与定时器；
- 并发测试：多核分配/释放、IPC ping-pong/多客户端、跨核任务退出清理、TLB shootdown 验证、SMP 下 W^X/用户隔离、死锁/超时检测；QEMU `-smp 2/4` 重复运行；
- 文档：SMP 内存模型/锁规则、每 CPU 布局、已知性能边界；单核假设清单清零或注明保留原因。

**验收（全部满足）**

1. QEMU `-smp 2` 与 `-smp 4`（至少一种多核配置）可启动到 shell/测试模式；AP 全部上线；无启动竞态。
2. 多核并发分配与 IPC 压力循环重复多轮无死锁、无泄漏、无不变量破坏；TLB shootdown 测试证明跨核旧映射失效。
3. 并发任务退出/故障仍只影响自身；用户隔离/权限负向测试在多核下通过。
4. CI 至少运行一个 SMP 配置的启动与并发测试（允许合理的超时与重试策略，但不能靠重试掩盖竞态；持续 flaky 视为未完成）。
5. 文档与测试矩阵更新；性能基线记录（可作为后续调度优化的依据，不在本阶段引入复杂策略）。

**明确不做：** 复杂调度（优先级/实时/EEVDF 等）、NUMA、CPU 热插拔、高性能无锁 IPC、KPTI/IOMMU（M7）。如果 SMP 的锁策略需要重大简化（如临时全局内核锁），必须用 ADR 写清代价与退出计划。

**风险/注意：** 并发 bug 难复现；TLB/缓存一致性；每 CPU 状态初始化遗漏；中断锁死锁；性能压力下暴露的既有单核假设。M6 是 v0.2 的核心风险，应在 M5 期间提前做 AP bringup 最小原型。

---

## 11. M7 · 山脊 · Ridge

**目标：** 收口安全加固、验证与文档，让系统达到可公开发布的 v1.0 基线——仍然不是生产安全系统，但边界清楚、测试可重复、缺口诚实。

**必须交付（按 M7 前的专项 ADR 复核/裁剪）**

- **KPTI**（在支持的 CPU 上）：用户页表移除大部分内核映射，陷阱入口切换；性能与正确性测试；
- **IOMMU/DMA domain**：在 QEMU 支持的平台验证设备 DMA 仅能访问授予的 IOVA；驱动被攻破时不能直接 DMA 其他内存；与 M5 驱动接口对齐；
- **KASLR/ASLR 评估**（是否启用以 ADR 为准）；启动熵源与使用说明；
- 额外的用户态/内核保护：栈 canary/CET（若工具链/硬件支持）、更严格的 `unsafe` 清单、只读 kernel data/rodata 复核、越界/整数审计；
- 模糊测试系统化（ELF/ext2/tar/IPC 协议）；对关键解析器给出 fuzz 结果与回归语料；
- 依赖审计、许可证清单、构建可复现性验证；发布镜像与符号；发布说明与已知缺口；
- 威胁模型复核（M5 的 DMA 缺口是否已关闭、哪些仍未覆盖）；安全测试矩阵全部通过；
- 真实 UEFI 硬件/其他环境的有限验证（范围在 M7 前决定；不是必须覆盖“所有 PC”）；
- 文档与代码一致性的最终审计；`SECURITY.md`、`CONTRIBUTING.md`、README 状态更新。

**验收（全部满足）**

1. KPTI、IOMMU 等每项功能有正的启动/功能测试与负向隔离测试（例如：驱动对未授予 IOVA 的 DMA 被 IOMMU 拒绝，系统不崩溃且记录错误；KPTI 模式下用户/内核切换正确）。
2. 安全测试矩阵、模糊测试回归、负向 IPC/文件/内存测试在 CI 或专门流水线中通过；已知问题有跟踪与披露。
3. 文档、威胁模型、版本说明、已知缺口、测试结果一致；从干净环境可复现构建与启动。
4. 发布 v1.0 镜像/源码标签与符号；仍明确声明非生产用途与范围外威胁。
5. 若某项加固在 M7 期间被证明不现实，必须通过 ADR 调整 v1.0 范围并更新对外声明，不得把未实现项留在特性列表。

**明确不做：** 生产级认证、形式化验证、完整侧信道防护、物理攻击/固件安全、通用硬件支持、网络/GUI（除非另行立项）、稳定 ABI 承诺到二进制兼容级别（v1.0 提供版本化语义与迁移说明，不做无限兼容）。

**风险/注意：** 安全加固引入回归（KPTI 与性能/入口路径；IOMMU 与驱动/DMA 接口）；范围膨胀导致 v1.0 永远无法发布。M7 前必须重新开一次范围评审，允许把部分项移到 v1.x 并如实命名。

---

## 12. 风险登记与应对

| 风险 | 影响 | 可能性 | 应对/触发信号 |
|---|---|---|---|
| 范围膨胀（想一次做网络/GUI/多用户） | 里程碑长期不验收，学习收益下降 | 高 | 用 [非目标](01-vision-and-scope.md#5-非目标) 与里程碑“明确不做”守住；新功能先写 ADR/路线图变更 |
| Rust nightly/引导器/QEMU 漂移 | 构建忽然失败或行为变化 | 中 | 固定工具链、Limine 协议/版本、QEMU/OVMF；升级单独提交并跑完整测试；保留可复现容器 |
| 微内核启动与 IPC 复杂度 | M2/M3 比预期长，出现“先塞回内核”的诱惑 | 高 | M0/M1/M2 逐步验证；先简单语义后 fastpath；若改架构必须新 ADR；允许推迟优化，不悄悄破坏边界 |
| 内存安全/并发 bug | 内核崩溃、数据破坏、安全边界失守 | 高（尤其 M6） | Rust 安全子集、`unsafe` 评审、不变量自测、压力/模糊测试、先单核后 SMP、每阶段审计单核假设 |
| 无 IOMMU 的 DMA 驱动 | 驱动被攻破即全机失守 | 高（M5 阶段） | 文档/威胁模型显著声明；驱动最小化、受信；M7 尽快上 IOMMU；不在 M5 宣称驱动隔离 |
| virtio/ext2 实现细节错误 | 数据损坏、测试形同虚设 | 中高 | 严格按规范；小步实现（先只读）；`e2fsck`/宿主工具交叉验证；损坏镜像负向测试；不支持的 feature 直接拒绝 |
| 同步 IPC/能力撤销竞态 | 死锁、悬挂、UAF | 中高 | M3 明确语义与测试矩阵；超时仅作测试检测（非安全机制）；M6 并发审计；简化对象生命周期 |
| 无 IPC 超时/取消 | 恶意或故障服务端永久阻塞调用者 | 中 | 在威胁模型声明为可用性边界；协议层避免循环调用；以后评估取消/超时能力，不在 v0.x 临时塞入不可验证机制 |
| 测试依赖人工或结果不稳定 | “完成”不可信、CI 噪声掩盖真实问题 | 中 | 串口标记 + 退出状态 + 超时；每次失败留日志；flaky 测试视为 bug；CI 固定环境 |
| 单人维护/知识集中 | 进度中断、决策丢失 | 中 | 设计文档/ADR/学习路径公开；里程碑小而完整；代码可读性优先；不依赖未记录的口头决定 |
| 许可证/贡献政策未定 | 无法合法复用或接受贡献 | 中 | Phase 0 后尽早决定 License 与贡献条款（见开放问题）；决定前 README 明示状态 |
| 当前机器工具链缺失 | M0 启动慢 | 高（已知） | M0 第一步用 WSL2/容器补齐；先验证最窄工具链（Rust+QEMU+OVMF+镜像工具）；不让环境问题伪装成 OS 问题 |

**里程碑失速的处理：** 如果某阶段持续无法验收，先记录阻塞点与已尝试方案，回到上一个可运行版本；允许缩小范围/拆分里程碑（如 M5a/M5b）或调整顺序，但不得降低安全不变量或把未测功能写成完成。重大路线变化写入 ADR 并更新本文件。

## 13. 关键决策检查点（Gate）

- **M0 前：** 工具链、镜像/引导配置、测试退出方式、仓库命令固定（ADR/M0 文档）。 
- **M2 前：** syscall ABI、句柄格式、启动信息、初始能力槽位、用户地址布局草案冻结（版本 1）；`unsafe` 清单和评审规则。
- **M3 前：** IPC 消息布局、能力语义（含撤销/失败/退出）、Reply 生命周期、最小 loader 边界。
- **M4 前：** VFS 协议、文件句柄归属、进程管理/退出回收、console 输入方案。
- **M5 前：** virtio 传输/队列选择、IRQ 方案、DMA 接口、GPT/ext2 特性子集与崩溃一致性策略；无 IOMMU 的安全声明复核。
- **M6 前：** SMP 锁/调度/TLB 设计 ADR；单核假设审计清单。
- **M7 前：** 安全加固范围与威胁模型复核；是否引入/推迟 KPTI、IOMMU、KASLR 等；v1.0 发布标准。

## 14. 后续候选（v1.0 之后，不承诺）

网络（virtio-net + 用户态网络栈）、framebuffer/GUI、更多文件系统/真实硬件驱动、POSIX 兼容 personality、自举/自托管工具链、ARM64/RISC-V 移植、形式化验证试点。任何一项都需要新的设计文档与资源评估，不因“看起来酷”自动进入路线图。
