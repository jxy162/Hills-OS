# 02 · 架构总览

> **状态：** Phase 0 设计基线 0.1 · 2026-12-19  
> **定位：** 系统级结构与不变量；接口细节见 [05 · 任务、IPC 与能力](05-tasks-ipc-capabilities.md)  
> **相关决定：** [ADR-0003 内核架构](../adr/0003-kernel-architecture.md) · [ADR-0006 能力与资源模型](../adr/0006-capability-and-resource-model.md)

## 1. 架构摘要

Hills OS 采用**能力微内核（capability-based microkernel）**：内核只保留“没有它就无法安全地隔离与复用硬件”的机制，文件系统、设备驱动、控制台和启动后的进程管理都作为用户态服务运行。用户态服务之间、客户端与服务之间通过同步 IPC 通信，所有跨任务资源访问都必须持有相应能力。

设计同时承认工程现实：微内核增加启动引导、IPC、能力管理和用户态驱动的复杂度。因此我们采用“**从第一天就按微内核边界设计，但按里程碑逐项获得微内核能力**”的路线——M0/M1 先把内核和内存基础做对，M2 进入 Ring 3，M3 才引入 IPC 和服务，M4 才有用户态 shell，M5 才有用户态驱动与持久化。

这不是“把宏内核改个名字”：内核中不会隐藏一个文件系统、网络栈或通用驱动框架。任何希望进入内核的子系统都必须回答“为什么它不能留在用户态”。

## 2. 系统地图

```mermaid
flowchart TB
    subgraph USER["用户态 · Ring 3"]
        INIT["init<br/>根任务 / 启动策略"]
        CONSOLE["console 服务<br/>串口 / 终端"]
        VFS["vfs 服务<br/>路径与文件句柄"]
        BLK["virtio-blk 驱动<br/>用户态"]
        SHELL["shell / 用户程序"]
        INIT --> CONSOLE
        INIT --> VFS
        INIT --> SHELL
        VFS --> BLK
        SHELL --> CONSOLE
        SHELL --> VFS
    end

    subgraph KERNEL["内核 · Ring 0 —— 最小可信机制"]
        CAP["能力空间 / 对象表"]
        IPC["Endpoint / Notification / Reply"]
        TASK["Task / Thread / 轮转调度"]
        MEM["地址空间 / 页表 / MemoryObject"]
        PHYS["物理帧分配器 / 内核堆"]
        PLAT["CPU 陷阱入口 / 中断 / 定时器"]
    end

    subgraph BOOT["启动链（启动后不参与运行期策略）"]
        FW["UEFI 固件"] --> LIMINE["Limine 引导器"] --> KIMAGE["hills-kernel + init 模块"]
    end

    USER -->|"syscall: invoke / cap_* / yield / exit"| KERNEL
    KERNEL -->|"受能力约束的映射、通知、调度"| USER
    KIMAGE --> KERNEL
    PLAT --> HW["x86-64 CPU / APIC / 设备"]
```

图里的 `console`、`vfs`、`virtio-blk` 是目标形态；`init` 也承担一部分尚未拆出的启动与加载职责。具体到每个里程碑交付哪些组件，以 [09 · 路线图](09-roadmap.md) 为准。M2 阶段还没有用户态 `console` 服务，`init` 暂时通过内核的 boot console 能力输出（见 §6.3）。

## 3. 信任边界与职责

### 3.1 信任假设

- **启动时信任：** 固件、Limine、内核镜像和随镜像分发的 init/initrd 被视为启动信任根。M0–M7 不实现 Secure Boot、度量启动或恶意固件防护。
- **运行期 TCB：** 内核 + `init`（以及 `init` 未拆分前加载的服务）。内核的 bug 会影响整个系统；`init` 被攻破等价于用户态失守。
- **隔离目标：** 在 TCB 正确的前提下，一个无特权任务的任意系统调用、IPC 消息、用户指针或文件输入，不得读写其他任务的私有内存、伪造能力或破坏内核。
- 用户态驱动在 IOMMU 落地前拥有 DMA 能力，属于阶段性受信组件；完整说明见 [07 · 安全模型](07-security-model.md)。

### 3.2 内核负责什么

| 内核职责 | 说明 |
|---|---|
| CPU 平台机制 | GDT/TSS、IDT、异常与中断入口、特权级切换、syscall 入口、CPU 特性启用 |
| 物理内存 | 依据 Limine 内存映射建立帧分配器与内核堆；管理内核对象的生命周期 |
| 地址空间 | 页表、HHDM、用户地址空间、`MemoryObject` 映射与权限、W^X/NX |
| 执行与调度 | `Task`/`Thread` 对象、上下文切换、轮转调度、阻塞/唤醒 |
| 能力 | 能力空间、句柄解析、mint/copy/delete/revoke、IPC 能力转移 |
| IPC | Endpoint 同步消息、Reply 一次性回复、Notification 异步位通知 |
| 中断路由 | 内核处理 CPU 异常与中断控制器；把设备中断转为对驱动 Notification 的 signal |
| 启动引导 | 解析 Limine 响应，加载并启动 `init`（仅 bootstrap），移交 initrd 与初始能力 |

### 3.3 内核不负责什么

- 文件系统（VFS、路径解析、ramfs、ext2）；
- 通用设备驱动（virtio、PCI 设备绑定、块层）、串口控制台服务；
- 进程命名空间、服务发现策略、登录/用户身份、权限策略；
- 网络协议栈、图形界面、包管理；
- 运行时通用 ELF 装载（除启动镜像的最小 bootstrap loader 外；生产镜像只有 `init`，M2 测试构建可包含测试任务模块）。

这些职责属于用户态服务。内核只提供它们所需的机制：内存映射、IPC、能力、通知和调度。

### 3.4 一个请求如何穿过系统

以 M3 之后 shell 向控制台输出为例：

```mermaid
sequenceDiagram
    participant S as shell 任务
    participant K as 内核
    participant C as console 服务
    participant U as 串口硬件
    S->>K: invoke(console_ep, CALL, msg)
    K->>C: 投递消息 + Reply 能力（接收者阻塞/就绪）
    C->>U: 通过获授的 I/O 能力写出数据
    C->>K: invoke(reply_cap, REPLY, ok)
    K-->>S: 解除阻塞，返回回复
```

要点：

- shell 不需要“全局控制台”或内核 `write` 系统调用；它只持有 `console` 端点的 `CALL` 能力。
- 内核不解析“打印文本”这一语义，只负责把消息交给正确的接收者，并按能力规则完成复制/转移。
- console 服务的权威来自 init 授予的 I/O 能力；它不能访问任意设备或其他任务的内存。

## 4. 内核对象模型

对象是能力所指向的内核资源。完整语义见 [05 · 任务、IPC 与能力](05-tasks-ipc-capabilities.md)；这里是架构级清单。

| 对象 | 作用 | 关键操作（语义） |
|---|---|---|
| `Realm` | 资源域；持有内存/对象配额，是内核对象的受控工厂 | 创建子 Realm（配额衰减）、`create_memory_object`、`create_task`、`create_endpoint`、`create_notification` |
| `Task` | 保护域：地址空间 + 能力空间 + 资源记账 | 映射内存、安装能力、启动/终止；创建后初始为挂起状态 |
| `Thread` | 任务内的执行流（寄存器、内核栈、调度状态） | v0.x 每个 Task 一个主线程；调度器内部管理，不单独暴露为用户可创建对象 |
| `MemoryObject` | 可分页共享的内存对象 | 映射到自身或（凭 Task 权限）映射到其他 Task；解除映射；共享给其他任务 |
| `Endpoint` | 同步消息通道 | `send`、`recv`、`call`；可被多个客户端/服务端持有 |
| `Reply` | 一次 `call` 产生的一次性回复能力 | 接收者回复；调用者退出或取消后失效 |
| `Notification` | 64 位异步通知字 | `signal`、`wait`；用于设备中断与异步事件 |
| `IrqHandler`（M5） | 一条中断线与 Notification 的绑定 | `wait`；驱动通过它获知设备中断 |
| `IoRegion`（M3 端口 / M5 MMIO） | 一段 MMIO 或端口 I/O 资源 | M3 用于 COM1 端口；M5 扩展到设备 MMIO 映射 |

**能力（capability）** = 对某个对象的、带有权限子集与可选 badge 的不可伪造引用。用户态看到的是不透明 `u64` 句柄；句柄包含槽位与代际信息，不能猜测或伪造。对象权限按类型定义（如 Endpoint 的 `SEND`/`RECV`/`GRANT`，MemoryObject 的 `MAP`/`WRITE`/`EXECUTE`/`GRANT`）。`cap_mint` 只能衰减权限，不能扩权；转移能力需要 `GRANT`。派生能力的撤销由 `cap_revoke` 管理，具体边界在 M3 固定。

**为什么有 `Realm`。** seL4 用 Untyped 内存 + retype 让用户态管理内核对象内存；这很优雅，但对首个可运行版本的门槛较高。Hills OS 选择更小的步骤：内核保留物理帧分配器，用户态通过带配额的 `Realm` 能力请求创建对象。代价是内核分配器成为 TCB 的一部分，且不如 Untyped 模型那样能提供强隔离的确定性；换来的是更直接的资源记账和更少的启动样板。这是 [ADR-0006](../adr/0006-capability-and-resource-model.md) 明确接受的取舍。

## 5. 执行模型与调度

- **抢占点在用户态。** 内核在单个 CPU 上不可被异步抢占；系统调用在明确位置阻塞（等 IPC、等通知、主动 yield），长时间操作必须可分段或放到用户态服务。此约束从 M2 开始，直到有证据表明需要内核抢占。
- **调度策略（v0.x）：** 所有就绪线程处于同一优先级，采用**时间片轮转（round-robin）**；LAPIC 定时器产生 tick，耗尽时间片的线程回到队尾；阻塞线程离开就绪队列，唤醒后进入队尾；没有其他可运行线程时运行 idle 线程。时间片、tick 频率作为可调常量在 M2 固定并以测试覆盖。
- **暂不做：** 优先级调度、实时保证、优先级继承/捐赠、每 CPU 调度域、负载均衡。M6 的 SMP 工作先保证正确性，再评估调度策略；在需要优先级之前，不声称提供延迟保证。
- **阻塞语义：** `Endpoint.recv`/`call`、`Notification.wait` 等可阻塞；`send` 在接收者接收前阻塞（rendezvous）。内核在阻塞时切换到下一个可运行线程，唤醒时按轮转规则排队。
- **内核同步（单核阶段）：** 只使用“关中断 + 极短临界区”；禁止在持锁或缺页等阻塞点睡眠。SMP 的锁策略留给 M6 的专项设计，不提前套用复杂的无锁结构。
- **故障隔离：** 用户态异常（#PF、#GP、非法指令等）在确认来源为 Ring 3 后终止该任务并释放其资源，不触发内核 panic；内核自身的不变量破坏必须 panic 并打印诊断（寄存器、错误码、符号位置），而不是带着破坏状态继续运行。故障详细信息如何向上层报告，在 M4 进程管理协议中确定。

## 6. 边界接口

### 6.1 系统调用（用户态 → 内核）

首版采用**极少系统调用 + 对象操作**的思路，目标形态：

| 调用 | 作用 |
|---|---|
| `invoke(handle, op, args...)` | 对能力所指向对象执行操作；按对象类型分派 |
| `cap_copy` / `cap_mint` / `cap_delete` / `cap_revoke` | 管理当前任务能力空间 |
| `yield` | 主动让出 CPU 给其他就绪线程 |
| `exit(code)` | 结束当前任务；释放其资源并唤醒/终止等待者 |

**不提供**通用 `read`/`write`/`open`/`fork`/`exec` 系统调用。文件、终端和进程启动都是用户态服务协议；内核接口只谈对象与能力。x86-64 上通过 `syscall` 指令进入内核，内核保存用户上下文、切换到内核栈并校验参数；寄存器约定、错误编码、启动信息结构将在 M2 的 ABI 文档中冻结并写入 `hills-abi`。

### 6.2 用户态协议

服务间协议（控制台、VFS、块服务、进程管理）是**版本化的用户态约定**，不属于内核 ABI：

- 消息以小端 `u64` 标签（tag/opcode）开头；控制消息放入有限的内联负载与能力句柄，大块数据通过 `MemoryObject` 显式共享。
- 协议由独立 crate（如 `hills-proto`）定义消息类型与编解码，服务端与客户端共用；不要求内核理解协议。
- v0.x 的协议版本协商保持简单：建立连接时交换 `(magic, version)`，不兼容即拒绝；不做动态升级。
- 每个服务定义自己的最小能力集合，`init` 只在启动时授予该服务需要的端点、内存与设备能力。

### 6.3 控制台的两阶段安排

- **M2（过渡）：** 内核提供受能力限制的 boot console 能力，让 `init` 能在没有用户态服务时验证 Ring 3 与系统调用。它只用于启动/验收，不属于长期 ABI。
- **M3（目标）：** 用户态 `console` 服务接收 `console` 端点调用，并通过获授的串口资源输出；`init` 和其他任务不再直接依赖 boot console。

这种“临时能力明确标注、到期替换”的做法，是项目处理 bootstrapping 的一贯方式。

## 7. 启动与用户态的职责交接

1. UEFI 固件启动 Limine；Limine 按 [Limine 协议](https://github.com/Limine-Bootloader/limine-protocol) 加载内核与模块。
2. 内核入口保存启动信息、建立串口与早期日志、初始化 CPU 与内存、解析 Limine 响应。
3. 内核创建 root `Realm` 和 `init` 的 `Task`，为 `init` 装载 ELF、栈与启动信息，把 initrd 作为只读 `MemoryObject` 交给它，并安装初始能力。
4. 内核进入 Ring 3 运行 `init`。`init` 是用户态的第一个任务，也是初始启动策略持有者。
5. `init` 通过自身持有的资源/能力启动 `console`、`vfs`、shell 等服务；M3 起由 `init` 内的最小用户态 loader 装载 `console` 与测试程序，M4 发展为通用 loader/procmgr，内核不再为运行期任务解析 ELF。

细节（地址布局、Limine 请求、早期初始化顺序）见 [03 · 启动与平台](03-boot-and-platform.md)。

## 8. 目标组件与阶段

| 组件 | 形态 | 主要职责 | 首次出现 |
|---|---|---|---|
| `init` | 用户态 | 根任务；装载并启动控制台/VFS/shell；初始能力分发 | M2（最小） |
| `console` | 用户态服务 | 串口/终端输入输出，后续可接 framebuffer | M3 |
| `vfs` | 用户态服务 | 路径解析、挂载、文件/目录句柄；ramfs 与 ext2 后端 | M4 |
| `procmgr` / user-space ELF loader | 用户态服务（可能先由 init 兼任） | 装载 ELF、创建任务、退出状态回收 | M3（init 内最小 loader）→ M4（通用服务） |
| `virtio-blk` + `blk` 服务 | 用户态驱动/服务 | 虚拟块设备 I/O，供文件系统使用 | M5 |
| `devmgr`（可后置） | 用户态服务 | PCI 枚举、设备与驱动匹配、资源能力分发 | M5 最小化，之后完善 |
| `shell` | 用户态程序 | 交互式命令、调用控制台与 VFS | M4 |
| `hills-rt` | 用户态库 | 系统调用封装、能力管理、IPC 客户端/服务端辅助 | M2 |

这些名字是规划中的 crate/服务名，不表示它们此刻已经存在；仓库直到 M0 才会出现实现代码。

## 9. 代码与依赖结构（规划）

```text
Cargo.toml                 # workspace
rust-toolchain.toml        # 固定 nightly
kernel/hills-kernel/       # 微内核：arch / mm / object / ipc / sched / platform
crates/hills-abi/          # 系统调用号、错误码、消息/启动信息等 ABI 类型（no_std）
crates/hills-rt/           # 用户态运行时：syscall 包装、能力与 IPC 辅助
crates/hills-elf/          # 用户态 ELF 解析/校验（不进入内核，除 bootstrap）
crates/hills-proto/        # 用户态服务协议
userland/hills-init/       # 根任务
userland/hills-console/    # 控制台服务
userland/hills-vfs/        # VFS / ramfs / ext2 前端
userland/hills-virtio-blk/ # 用户态驱动
userland/hills-shell/      # shell
boot/                      # Limine 配置、initrd 清单、镜像布局
tools/xtask/               # 构建、镜像、QEMU 启动、测试驱动
docs/                      # 设计、研究、ADR、学习资料
```

依赖规则：

- `hills-abi` 不依赖内核或用户态 crate，只依赖 `core`（必要时 `alloc` 的独立类型）。
- 内核只依赖 `hills-abi` 与少量经过审查的底层 crate；不依赖任何用户态服务或协议 crate。
- 用户态服务依赖 `hills-rt`、`hills-proto` 和共享库，不依赖内核内部模块。
- 用户态 ELF 装载、文件系统解析、协议编解码都在用户态；内核的 bootstrap ELF loader 仅处理启动镜像（生产镜像只有 `init`；M2 测试构建可包含测试任务模块），并在文档中单独标记。

## 10. 必须始终成立的不变量

1. 用户态代码只能通过 `syscall` 进入内核；特权指令与内核地址不可被 Ring 3 直接访问。
2. 任何基于句柄的内核操作，第一步都是验证句柄属于当前任务、代际匹配且具备所需权限；失败返回错误，不泄漏对象指针。
3. 用户态传入的指针/长度在解引用前完成范围校验；内核绝不直接信任用户地址；存在地址空间变化风险时用内核缓冲区复制。
4. 任何用户态可映射页面都有明确的读/写/执行权限；用户空间不得存在同时可写且可执行的映射（W^X）；内核数据页不可执行。
5. 任务不能凭猜测的句柄访问其他任务的对象；能力只能在权限不增加的前提下复制/mint，并通过显式 `GRANT` 转移。
6. 用户态可触发的错误路径不得 panic 内核；内核的不变量破坏必须 fail-stop。
7. 每个任务退出后，其线程、映射、句柄、ipc 等待关系和配额引用都被回收，不泄漏对象或留下永久阻塞的等待者。
8. 用户态驱动只能访问被授予的 MMIO/端口/IRQ/DMA 资源；在 IOMMU 尚未实现时，此项边界不完整，必须在文档与版本说明中显著声明。

这些不变量中的每一条都应在 M0–M7 中对应至少一个测试或审查项；随着实现推进，在 [测试与运维](08-testing-and-operations.md) 中更新映射。

## 11. 已知边界（Phase 0 视角）

- 没有实现代码；上述行为是设计目标，不是当前系统行为。
- 没有 demand paging、COW、swap 或 overcommit；M1–M5 的 `MemoryObject` 采用显式分配与映射。
- 没有优先级/实时调度；首批调度器是单核轮转。SMP 在 M6 引入。
- 未启用 KPTI、IOMMU、KASLR；SMEP/SMAP 的启用时点见安全文档与路线图。
- `init` 初始持有大范围能力；尚未实现最小权限启动的完整拆分。
- 未定义 POSIX 兼容层、网络、图形或声音子系统。

---

**关联阅读：** [03 · 启动与平台](03-boot-and-platform.md) · [04 · 内存管理](04-memory-management.md) · [05 · 任务、IPC 与能力](05-tasks-ipc-capabilities.md) · [07 · 安全模型](07-security-model.md)
