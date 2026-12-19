# 02 · 内核架构、IPC、能力模型与调度研究笔记

> **研究日期：** 2026-12-19（Asia/Shanghai）；所有来源均于当日检索、阅读。  
> **范围：** 宏内核/微内核/混合/外核证据与权衡；最小内核边界；Task/Thread/AddressSpace/CSpace 对象模型；capability 语义；同步 IPC、Notification、共享内存与大消息；调度（RR、优先级、时间片、SMP 初步）；syscall ABI、root task/init 与服务发现；Hills OS 的对象、调用与 M2/M3/M6+ 取舍。  
> **资料状态：** 优先官方手册/官方文档与原始论文：seL4 Reference Manual v17.0.0（2026-10-30）、seL4 White Paper、seL4 性能页（2026-12-18 生成）、Microkit 手册、Liedtke 1995 与 Härtig 等 1997 原文、OSTEP v1.10、Linux 内核文档、xv6-riscv 书稿、Fuchsia/Redox 官方文档、Rust OSDev Book。Liedtke 1993 只核对到 ACM 摘要（全文页 403）；Redox/Fuchsia 个别页面自带“可能过期”声明（见 §10）。  
> **读法：** 来源事实就地给链接；称“Hills 建议/推论”的是设计判断，`[假设]` 表示待原型与基准验证。性能数字均来自原文环境，**不是** Hills OS 实测，不能直接横比；本文是研究结论，与 [02 · 架构总览](../design/02-architecture.md)、[04 · 内存管理](../design/04-memory-management.md) 对齐，不声称任何已实现能力。

## 0. 结论速览

1. **微内核路线成立，但收益有条件。** 小 TCB + 用户态服务有真实证据（seL4 约 10 kSLOC C、形式验证、L4Linux 约 5–10% 宏基准代价）；性能取决于 IPC 设计与负载，不是“微内核天然快”；“服务从哪来、API 太底层”的代价同样真实。
2. **`Realm` + 内核堆是对 seL4 Untyped/retype 的合理简化。** 换来实现可读性，代价是内核分配器与配额进入 TCB；前提是**先配额、后分配**、内核堆有上限、IPC 快路径不分配。Hills 路线与 [架构 §4](../design/02-architecture.md) / [内存 §5.4](../design/04-memory-management.md) 一致。
3. **对象模型：** v0.x 保持 `Task = AddressSpace + CSpace + 资源记账`、每 Task 一个内部 `Thread`（不是用户可创建对象）；`Realm`、`MemoryObject`、`Endpoint`、`Notification`、一次性 `Reply` 齐全；Thread cap、多线程 Task、`SchedulingContext` 全部推迟。
4. **能力语义：** 每类对象一小组权限位（Endpoint `SEND/RECV/GRANT`；Notification `SIGNAL/WAIT`；MemoryObject `MAP/WRITE/EXECUTE/GRANT`）；badge 只能“未加→加一次”，不可重铸；`cap_revoke` 删派生后代，**不等于撤销已建立映射**（与 04 §5.4 一致）。
5. **IPC：** Endpoint 用无缓冲 rendezvous，`call`/`reply`/`reply_recv` + 一次性 reply 能力；Notification 是 64 位信号字；≤4 个 machine word 内联，大块走 `MemoryObject`；M3 不做保存 reply、cap unwrapping、超时、缓冲 channel。
6. **调度：** M2–M5 单核、同优先级、时间片轮转最合适；优先级/实时/优先级继承/MCS 全部 M6+；内核单核不可抢占（短关中断临界区），长操作要有界或分段；SMP 在 M6 重新设计锁与 TLB shootdown。
7. **ABI：** `syscall` 单入口 + 极少 `invoke(handle, op, …)` / `cap_*` / `yield` / `exit`；句柄不透明 `u64`（槽位+代际），先验证类型/权限/代际；BootInfo 带版本；内核不提供 `read`/`write`/`open`/`fork`。
8. **服务与发现：** M2 只有 `init`；M3 `console`；M4 `vfs`/`shell`/`procmgr`；M5 用户态驱动；M3–M4 **不设独立名字服务**，由 `init` 静态发端点，名字→能力查找放到更晚的用户态 registry。

## 1. 架构谱系：证据、代价与对 Hills 的含义

| 路线 | 代表与机制 | 性能证据（原文） | 隔离 / 可维护性 | 对 Hills |
|---|---|---|---|---|
| 单内核（宏内核） | Linux：驱动、FS、网络与调度同处 Ring 0；xv6 是小型教学单内核。 | 系统调用无需跨地址空间 IPC；但调度/锁/内存策略演化复杂（Linux [CFS 文档](https://docs.kernel.org/scheduler/sched-design-CFS.html) 已称 “making room for EEVDF”）。 | TCB 随功能膨胀，白皮书称 Linux 约 20 MSLOC；驱动 bug 可直接破坏内核；xv6 可读但不提供能力隔离。 | 不作主线；xv6 仅作 trap、上下文切换、sleep/wakeup 的实现参照。 |
| 微内核 | seL4/L4、Fuchsia Zircon、Redox：内核只留地址空间、线程、IPC、能力等机制；驱动/FS 在用户态。 | Liedtke 1993：短消息 100 µs→5 µs；Härtig 1997：L4Linux 宏基准代价约 5–10%；seL4 x86-64 call 约 741–791 cycles（自测）。 | TCB 小、可验证/可隔离；但服务生态要自己建，协议、启动、调试复杂度上升。 | **选定路线**；须自建基准，不能假定快。 |
| 混合 | XNU（[hybrid kernel 自述](https://github.com/apple-oss-distributions/xnu/blob/main/README.md)）= Mach + FreeBSD 组件 + IOKit；部分服务在用户态、部分留在内核。 | 没有统一结论；取决于哪些路径跨界。 | 折中：保留部分内核态性能，TCB 随内核内组件扩大。 | 不选；防止“临时放回内核的驱动/文件系统”变成永久混合化。 |
| 外核 / 库 OS | Exokernel（[论文](https://dl.acm.org/doi/10.1145/224057.224076)；Aegis/ExOS）：内核只安全复用硬件；VM/IPC 由不可信 library OS 实现。 | 1995 论文称原语操作比 Ultrix 快 10–100×；Härtig 1997 测 Alpha 上 PCT 38 vs L4 IPC 45 cycles。 | 极致机制/策略分离、应用可定制；但应用必须自带库 OS，资源回收/保护协议复杂。 | 不选；借鉴“显式共享、机制策略分离”。 |

**来源事实（性能不是定律）。** Liedtke 1993 摘要报告：当时多数 µ-kernel 在 50 MHz 处理器上短消息 IPC 约 100 µs，L3 达到 5 µs（20×）([ACM 摘要](https://dl.acm.org/doi/10.1145/173668.168633))；Härtig 等 1997 在 133 MHz Pentium 上把 Linux 作为 L4 单服务器重跑宏基准：L4Linux 的 AIM 最大吞吐为原生 Linux 的 95%（123 vs 130 jobs/min），编译 Linux server 慢 6–7%，作者总结“典型代价 5%–10%”，而 Mach 衍生的 MkLinux 用户态版本仅 62% 最大吞吐（[SOSP'97 全文](https://os.inf.tu-dresden.de/pubs/sosp97/)）。seL4 官方性能页（sel4bench，`FASTPATH=TRUE`、`HARDWARE=TRUE`、`FAULT=TRUE`）给出 x86-64 3.4 GHz 上 IPC call 791（i7-4770 Haswell，σ=8）/741（i7-6700 Skylake，σ=22）cycles，reply 653/598 cycles，notify 1540/754 cycles，IRQ invoke 1757/1698 cycles（Skylake 两列未含 Meltdown 缓解；[性能页](https://sel4.systems/performance.html)）。这些是自测、同核 IPC 基准，**不是**与 Linux 系统调用的对照；QEMU TCG 也没有可比时序。Hills 应先测自己的 syscall/空 IPC/上下文切换基线，再谈快路径。

**来源事实（隔离与可维护性的双面）。** seL4 手册称内核约 10,000 行 C（随架构与配置变化），白皮书称 Linux 约 20 MSLOC；seL4 有功能正确性及完整性/机密性证明，但作者明确说明证明目前不覆盖 timeliness 与 timing covert channel（[白皮书](https://sel4.systems/About/seL4-whitepaper.pdf)）。其引用的 Biggs et al. 2018 称已知被归类为 critical 的 Linux 被攻破案例中，29% 会被微内核设计完全消除、55% 会被缓解到不再属于 critical——这是作者团队的研究主张，宜标注为 vendor claim。**形式验证 ≠ 实时正确；Rust 内存安全 ≠ 功能或并发正确。** 另一方面，seL4 白皮书直言：微内核的服务“必须来自某处”，驱动/网络栈/文件系统要移植或重写；seL4 API 是“操作系统的汇编语言”，直接构建复杂系统很困难，需要 Microkit/CAmkES/Genode，而 Microkit 要求静态系统描述（[白皮书 §2.2](https://sel4.systems/About/seL4-whitepaper.pdf)、[Microkit 手册](https://docs.sel4.systems/projects/microkit/manual/latest/)）。Redox 自报内核 <40,000 行 Rust、驱动与服务在用户态，但其调度页仍写 Round Robin 并带 “TODO: update to EEVDF”，Fuchsia 启动页亦自称 “may be stale”（[Redox](https://doc.redox-os.org/book/microkernels.html)、[Fuchsia](https://fuchsia.dev/fuchsia-src/concepts/process/everything_between_power_on_and_your_component)）。**文档与实现漂移是服务生态的常态成本；Hills 的 TCB 不只是内核，还包括 `init` 与被授予宽能力的服务。**

## 2. 最小化原则与“什么必须进内核”

**来源事实。** Liedtke 的判断标准是功能性的：一个概念只有在“把它移出内核、允许竞争性实现会阻止系统所需功能”时才可留在内核；他还认为微内核“本质上不可移植，尽管提高了整个系统的可移植性”（[On µ-Kernel Construction](https://os.itec.kit.edu/deutsch/65_1029.php)）。seL4 的机制清单是 TCB/线程、地址空间、Endpoint IPC、Notification、CNode/CSpace、Untyped、IRQ；MCS 才加入 SchedulingContext 与 Reply 对象（[手册 §2](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）。Redox 的表述是“任何能在用户态运行的组件就应该在用户态”（[microkernels 页](https://doc.redox-os.org/book/microkernels.html)）。

**Hills 推论。** 必留内核：页表/地址空间切换与保护、线程上下文与抢占切换、能力检查与派生/撤销元数据、同步 IPC 队列与直接切换所需状态、Notification 信号字、定时器 tick、CPU 异常/中断入口与 IRQ 路由、启动 `init` 的最小 loader。应留用户态：文件系统/路径解析、驱动与设备策略、控制台协议、进程/服务管理、ELF 装载（`init` 以外）、名字与权限策略、网络、POSIX 兼容。[02 §6.3](../design/02-architecture.md) 的“M2 boot console 临时能力→M3 console 服务回收”是正确姿态：例外必须带到期里程碑。

**判定问题（建议写进评审模板）：** (1) 移出内核后，隔离/安全/抢占是否仍可实现？(2) 只是性能理由吗？有测量吗？(3) 能否做成持有明确能力集的用户态服务？(4) 它会扩大哪类攻击面、需要多少内核对象与分配？(5) 是否只是为某个协议的方便，把策略塞进内核？

**Rust 不改变边界。** Rust 能消除安全代码中的许多内存错误；但页表、上下文切换、MMIO、入口汇编仍需 `unsafe`，逻辑错误、权限误用、死锁、计数错误同样存在。Rust OSDev Book 的 minimal kernel 示范了 `no_std`/`no_main`、自定义 `x86_64-unknown-none` target、禁用 red zone/SIMD、在 QEMU 启动，并反复强调把 `unsafe` 封装进小块安全抽象（[Rust OSDev](https://os.phil-opp.com/minimal-rust-kernel/)）。建议延续“小 unsafe 模块 + 不变量注释 + 负向测试”，不把“用 Rust 写的”当作安全论证。

## 3. 对象模型：Task、Thread、AddressSpace、CSpace 与 Realm

**来源事实。** seL4 的 TCB 持有 CSpace 与 VSpace，两者可由多个线程共享；调度单位是线程；CNode 是能力槽表，CSpace 是由 CNode 组成的有向图（[手册 §3, §6.1.1](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）。Fuchsia 的层级是 Job → Process → Thread，句柄表按进程隔离，线程属于进程的地址空间；对象以 Handle+Rights 访问（[Zircon concepts](https://fuchsia.dev/fuchsia-src/concepts/kernel/concepts)）。xv6 更简单：每进程一个地址空间、一个用户线程，每 CPU 一个 scheduler 线程（[sched.tex](https://raw.githubusercontent.com/mit-pdos/xv6-riscv-book/xv6-riscv/sched.tex)）。

**Hills 建议（v0.x，与 02 §4 / 04 对齐）。**

| 概念 | v0.x 归属/职责 | 是否作为能力对象 | 说明 |
|---|---|---|---|
| `Task` | 保护域 = `AddressSpace` + `CSpace` + 配额记账 + 一个主 `Thread` | 是 | 用户可获 `Task` 能力；由 `Realm.create_task` 创建；`CONTROL`/`MAP` 权限 |
| `Thread` | 寄存器上下文、内核栈、调度状态；调度器实体 | 否（内部） | v0.x 每 Task 一个；多线程时再把 Thread 提为对象并加 `CONTROL`；现在不要为它设计 syscall |
| `AddressSpace` | PML4 根 + 映射/页表；由 Task 拥有 | 否 | 跨 Task 映射经 `Task.MAP`；独立的 AddressSpace 能力留到有需求时 |
| `CSpace` | 每 Task 私有能力槽表；`handle = 槽位 + 代际` | 否 | 不共享；能力经 IPC 复制到接收者预留槽；不做多级 CNode 图 |
| `Realm` | 配额与对象工厂：可创建 Task/MemoryObject/Endpoint/Notification/子 Realm | 是 | 替代 seL4 Untyped；按位衰减的工厂权限（见 §4） |
| `MemoryObject` | 页容器（4 KiB 页、可共享、引用计数） | 是 | 物理帧由内核分配器管理；见 [04](../design/04-memory-management.md) |

**为什么不照搬 seL4 的 per-thread CSpace/VSpace。** 把 CSpace 绑定到 Task，能力查找就是“当前 Task 的槽表 + 索引”，不需要 CNode 多级 guard/radix 与跨 CNode 撤销；代价是同一 Task 内线程权限相同、不能把子 CSpace 作为对象授权。seL4 以 CNode 自身作为能力、可共享/派生的灵活性换来了多级查找、CDT 与 `SaveCaller` 等细节；Hills v0.x 明确不需要。`[假设]` 若 M4+ 真出现“同地址空间内不同权限线程”的需求，再拆出 CSpace 或加 per-thread 槽表；提前做会显著扩大 M2/M3。

**Realm/内核堆 vs seL4 Untyped/retype（关键简化）。**

| 维度 | seL4：Untyped + `retype` | Hills：`Realm` 配额 + 内核帧分配器/内核堆 |
|---|---|---|
| 内存权威 | 所有物理内存以 Untyped 能力交 root task；用户 retype 成内核对象或更小 Untyped；内核不动态分配对象内存（[手册 §2.4](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)） | 内核拥有帧分配器与内核堆；用户通过带配额的 Realm 请求对象/内存 |
| 回收/复用 | untyped watermark 分配；需 `CNode_Revoke` 清空子能力后复用；有对齐浪费（教程建议“大对象先分配”）（[Untyped 教程](https://docs.sel4.systems/Tutorials/untyped.html)） | 对象/帧引用计数归零即归还；无 watermark；映射持内部引用 |
| 安全 / DoS | 内核无任意分配上限 → 缩小资源耗尽 DoS；但用户必须写 allocator，启动样板多 | 内核分配器与配额成为 TCB；用户能触发分配失败；配额/记账不严则 DoS 回来 |
| 实现成本 | CDT（所有派生关系）、retype 类型/大小/对齐、多级 CNode 与特例 | Realm 操作；仍要派生树支持 `cap_revoke`、对象表与引用计数 |

**Hills 建议（推论）。** 保留 Realm 路线，不引入 Untyped/retype，也不要半套“用户态物理内存分配器”。理由：Hills 不承诺形式验证/WCET，核心需求是教学可读与可测；Untyped 的严格权威模型收益（可预测内存、抗内核内存耗尽）远大于 M2–M5 所需。**代价必须写进威胁模型：内核分配器属于 TCB，配额/计数 bug 可导致内核 OOM 或跨 Realm 隔离失效。** 加五条护栏：

- 所有用户可触发的对象/帧分配先检查调用者 Realm 配额，失败前不改变状态；内核元数据（对象头、页表页、槽表）也计入全局/Realm 预算。
- Realm 至少记账物理帧、对象数、Task 数、能力槽数；`create_*` 仅由持有相应 Realm 能力者发起；子 Realm 配额不超过父 Realm 的剩余可分配量。
- 内核堆有硬上限；启动期预留紧急池只允许启动路径使用；系统调用路径 OOM 必须回滚并返回错误，不能 panic。
- 快路径与阻塞路径不分配：Endpoint/Notification 等待队列节点在 Thread/对象创建时预分配或使用固定容量队列。
- `cap_revoke` 与 Task exit 的清理不得依赖可能失败的分配；句柄为不透明 `u64`（槽位+代际），槽位重用后旧句柄必须失效，内核绝不把对象指针编码进句柄。首版每 Task 固定槽数（例如 256，ABI 定），满则 `NoSlot`；不做多级 CNode。

## 4. Capability 语义：mint/copy/revoke、badge、最小权限、confused deputy

**来源事实。** seL4 把 capability 定义为“不可伪造、指向特定内核对象并携带访问权限的 token”，访问控制由能力而非主体身份决定；`seL4_CNode_Mint` 可生成权限子集并给 Endpoint/Notification 加盖 badge，`Copy` 保留 badge/guard，`Revoke` 递归删除由该能力派生的所有能力（不删自身），最后一个能力删除时对象销毁（[手册 §2.1, §3.1–3.2](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）。seL4 权限只有 Read/Write/Grant/GrantReply 四种、按对象类型解释；`Grant` 决定能否在 IPC 中发送能力（[§3.1.4](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）。注意 `seL4_Call` 需要 endpoint 具备 `Grant` 或 `GrantReply`，否则调用者被挂起（[§4.2.4](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）——这是 seL4 的细节，Hills 不必复制。

**Hills 权限位草案（推论；按类型分命名空间）。**

| 对象 | 权限位 | 语义与建议 |
|---|---|---|
| `Endpoint` | `SEND`, `RECV`, `GRANT` | `SEND` 允许 send/call；`RECV` 允许 recv；`GRANT` 允许随消息转移能力；不设 `CALL` 位（call 只需 SEND），不照搬 `GRANT_REPLY`（reply 只发给本次调用者，见 §5） |
| `Notification` | `SIGNAL`, `WAIT` | `SIGNAL` 置位/唤醒；`WAIT` 等待并清空；`poll` 复用 `WAIT` |
| `MemoryObject` | `MAP`, `WRITE`, `EXECUTE`, `GRANT` | 与 [04 §2.2](../design/04-memory-management.md) 一致；READ 由映射隐含；`GRANT` 决定能否经 IPC 转移；撤销能力不回溯取消映射 |
| `Task` | `CONTROL`, `MAP` | `CONTROL`：挂起/恢复/终止/设置故障端点；`MAP`：向该 Task 映射 MemoryObject |
| `Realm` | `CREATE_TASK`, `CREATE_MEMORY`, `CREATE_ENDPOINT`, `CREATE_NOTIFICATION`, `CREATE_REALM` | 工厂权限，可按位衰减；配额限制另算 |
| `Reply` | 无独立权限位（一次性） | 由 `call` 产生，只绑定调用者；使用后/调用者退出时失效；M3 不放入 CSpace |

**操作语义（建议）。**

- `cap_copy(dst, src)` 同 Task 内复制，权限与 badge 不变；`cap_mint(dst, src, rights, badge)` 的权限必须是源权限子集；仅 Endpoint/Notification 可在“源未带 badge”时加 badge，**已带 badge 不能改/去/重铸**（否则客户端可伪造其他客户端身份）。seL4 对请求扩权静默降为源权限；Hills 建议直接返回 `NoAccess`（更可读；差异写入 ABI 文档）。
- 跨 Task 授予只能经 IPC：发送端 Endpoint 能力须有 `GRANT`，接收端预先给出空槽；`cap_copy/mint` 只作用于当前 Task 的 CSpace。`cap_delete` 删一个槽、引用归零才销毁对象。
- `cap_revoke` 删除该槽能力的所有“派生后代”（跨 CSpace 也删），不删自身；用每张能力记录的 parent/child 血缘或等价派生森林实现，**不能按槽位号推断**（槽会重用）。`[假设]` 该元数据的空间/时间开销可接受；M3 限定最大派生深度/数量并测试。
- **撤销边界：** M3 先对 Endpoint/Notification/Realm 实现 `cap_revoke`；MemoryObject 撤销只回收能力、不取消现有映射（与 04 §5.4 一致）；Task/其他对象销毁走 Task exit/Realm 清理。seL4 手册同样说明：frame 被映射后，撤销页表能力只会 unmap、不撤销 frame 能力；撤销还可能在删到调用者自己的 TCB/CSpace 时只部分完成（[§3.2](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）。Hills 无 CNode 自引用，可回避后一类特例，但等待队列、Reply 与映射引用仍需专项测试。
- `cap_revoke` 的耗时与派生数成正比；seL4 用 “incremental consistency” 把长撤销切成可被中断、可重启的子操作（[白皮书 §5.1](https://sel4.systems/About/seL4-whitepaper.pdf)）。M3 在单核关中断下撤销，必须设每能力派生数/任务总能力数上限并测最坏延迟；超限返回 `TooMany`，或把分段撤销放到 M4——不要默默接受长关中断。

**最小权限与 confused deputy。** seL4 白皮书的编译器例子：`setuid` 编译器替用户写日志/输出文件，ACL 按“副手是谁”授权，恶意用户可诱导它覆盖无权限的文件；能力模型把对象指称与权限绑定（no designation without authority），调用者必须把输入/输出文件的能力一并传入（[白皮书 §4](https://sel4.systems/About/seL4-whitepaper.pdf)）。对 Hills 的直接规则：内核不提供 `open(path)`、全局 PID 等 ambient 入口；文件/目录、设备、服务端点都必须以能力传递；`init` 给每个服务的初始能力集最小化；`init` 本身是 TCB，不能因为“是启动者”就长期保留全部能力。能力系统也不是银弹：持有宽权限的服务（FS、registry）仍可能是 confused deputy；要细拆权限、按客户端 mint 不同 badge 的 Endpoint（服务用内核交付的 badge 识别客户端，而非消息里的自称 ID），并审查“它是否用自身权限做了调用者无权做的事”。

## 5. 同步 IPC、Notification 与共享内存

**来源事实。** seL4 的 Endpoint 是 rendezvous：没有接收者时 `Send`/`Call` 阻塞，没有发送者时 `Recv` 阻塞；`Call` 原子地 Send + 等 Reply，接收者 TCB 获得一次性 reply capability，`Reply` 唤醒调用者，`ReplyRecv` 合并回复与下一次接收；badge 由 mint 写入 Endpoint 能力并随消息交付；消息标签含 label、长度、extraCaps、capsUnwrapped；前几个 word 走寄存器，其余与 cap 走 IPC buffer；`Call` 快路径要求消息能放进 `FastMessageRegisters`、不传 cap、地址空间有效且无更高优先级可运行线程（[IPC 教程](https://docs.sel4.systems/Tutorials/ipc.html)、[手册 §4](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）。Notification 是 64 位信号字：`Signal` 把 badge 按位 OR 进去并唤醒一个等待者，`Wait` 非零时返回并清零；与共享内存配合用于生产者-消费者和中断（[Notifications 教程](https://docs.sel4.systems/Tutorials/notifications.html)、[手册 §5](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）。

**Hills 操作语义草案（`invoke` 的 op；推论）。**

| 操作 | 建议行为 |
|---|---|
| `send(ep, msg)` | 无接收者则阻塞；与接收者会合后交付并返回（无回复）。 |
| `recv(ep)` | 无发送者则阻塞；返回 `(label, words, badge, reply_cap)`；`reply_cap` 是一次性的。 |
| `call(ep, msg)` | 原子 send + 等 reply；返回回复；由内核生成一次性 reply 能力给接收者。 |
| `reply(reply_cap, msg)` | 只能唤醒对应调用者；reply 能力立即失效；不阻塞。 |
| `reply_recv(reply_cap, ep, msg)` | 先 reply 再 recv，合并且原子；服务循环的常用路径，M3 建议直接提供。 |
| `signal(ntfn)` / `wait(ntfn)` / `poll(ntfn)` | 原子 OR 入 64 位字并唤醒一个等待者 / 等待并清空 / 非阻塞查看。 |

**建议的 M3 边界。** Endpoint 无缓冲、等待队列 FIFO、同一时刻只有一个方向在排队（与 seL4 一致）；首版不做 `try_send`/`try_recv`（M4 可选）、不做带缓冲 channel、不做 `SaveCaller`/持久 Reply 对象、不做通知与 Endpoint 绑定（绑定留给 M6+）。因此 v0.x 是**每线程同时最多一个未完成 call**、服务器单线程串行处理；并发服务以后用多个服务 Task，或 M6+ 引入 reply 对象。`reply_cap` 不能阻塞；调用者死亡/挂起时内核立即销毁它。若服务端未回复就退出，等待的调用者必须被唤醒并得到 `PeerGone`（见下）。

**消息与能力转移。** 建议把 `invoke(handle, op, a0..a3)` 作为寄存器 ABI 上限（handle + op + 4 个 word）：≤4 word 的 label/参数直接传；超过就传 `MemoryObject` 能力 + 偏移/长度（大块数据显式共享，不做任意长度内核拷贝）。带能力转移的调用首版可限制每条消息最多 1 个能力（发送方槽 + 接收方预留槽），多能力/描述符数组等 M4 再扩；不要先造 seL4 式通用 IPC buffer。seL4 的 cap transfer 在接收失败时允许部分转移并提前结束（[手册 §4.2.3](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）；Hills 建议**先全量校验再提交**（源能力有效且权限足够、目标槽为空、无环/配额通过），失败原子返回，避免“转了一半”的协议状态。只有发送方 Endpoint 能力带 `GRANT` 才能转移能力；接收者必须指定槽位。

**共享内存与大消息。** 两个 Task 各自把同一 `MemoryObject` 映射进自己的地址空间；同步用 Notification（如 producer 写完后 `signal`，consumer `wait`）或 Endpoint 的短消息；大块传输只传能力/偏移，不经过内核复制。seL4 教程的 producer-consumer 用不同 badge 位区分多个生产者，正是这种模式（[Notifications 教程](https://docs.sel4.systems/Tutorials/notifications.html)）。提醒：`cap_revoke` 不取消已有映射，映射持内部引用直到 unmap/任务退出（[04 §5.4](../design/04-memory-management.md)）；“把内存能力收回来”需要控制 Task 的服务去 unmap/终止任务，不能在协议里假装已经收回。零拷贝不是默认目标：≤4 word 控件消息直接复制更简单；只在 profiler/基准显示拷贝占比高时再优化。

**死锁、失败与优先级反转。** 同步 `call` 链必须无环：服务处理请求时不要回调客户端，也别在持有用户锁时 `call`；多个资源要固定获取顺序。Microkit 用静态 “call graph 必须 DAG、被调者优先级严格高于调用者” 来约束 protected procedure（[Microkit 手册](https://docs.sel4.systems/projects/microkit/manual/latest/)）；Hills M3 没有静态检查器，至少要把“call 图无环、不跨 call 持锁、reply 有界”写进协议规范与测试。**失败语义必须在 M3 ABI 定死**：调用者等待 reply 时服务退出 → 调用者 `PeerGone`；调用者在服务 reply 前退出 → reply 失效、服务后续 reply 得到 `PeerGone`；排队中的 sender/receiver 所在 Task 退出或 Endpoint 销毁 → 对端被唤醒为 `PeerGone`，队列无悬挂节点；Task exit 清理所有等待关系。M3 不做 IPC 超时；若服务挂死，用户态可用独立的 timer/watchdog 服务以后解决。优先级方面：v0.x 无优先级，不存在优先级反转；M6+ 加入优先级后，高优先级客户端等低优先级服务所持资源会出现反转。Linux 用 rt-mutex 优先级继承（owner 继承 waiter 优先级并沿链传播，解锁后撤销；[RT-mutex 文档](https://docs.kernel.org/locking/rt-mutex.html)）；seL4 则“内核不主动改优先级”，把策略交给用户态（[白皮书 §5.1](https://sel4.systems/About/seL4-whitepaper.pdf)）。Hills 建议 M6+ 先靠协议与静态优先级排序规避，不把内核 PI 作为默认功能；只有真实用例证明需要时，才评估 MCS 式时间预算/捐赠。

## 6. 调度策略：简单、可测、先单核

**来源事实。** OSTEP 把 RR 描述为“运行一个时间片后切换”，时间片必须是 timer interrupt 周期的倍数；太短则切换开销（寄存器/缓存/TLB）吃掉 CPU，太长则响应差；RR 改善 response time 但可能变差 turnaround time（[OSTEP Ch.7](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf)）。MLFQ 通过多级队列、时间配额与周期性 boost 自适应，但引入 starvation、gaming、调参问题（[OSTEP Ch.8](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf)）。xv6 的调度器是每 CPU 一个 scheduler 线程，循环找 `RUNNABLE` 进程，策略就是简单 round robin，没有优先级（[sched.tex](https://raw.githubusercontent.com/mit-pdos/xv6-riscv-book/xv6-riscv/sched.tex)）。seL4 默认是抢占式、tickless、256 级固定优先级（0–255），最高优先级的可运行线程运行，同级按时间片轮转；线程有 Maximum Controlled Priority（MCP），只能把自己的/别人的优先级设到不超过被引用线程的 MCP（[手册 §6.1.6](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）。它另有 MCS 选项：SchedulingContext 以 budget/period 限制 CPU 时间；无 admission test；`budget==period` 视为 round-robin，`budget<period` 用 sporadic server + refills（[MCS 教程](https://docs.sel4.systems/Tutorials/mcs.html)、[手册 §6.1.8](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）。Fuchsia 的 Zircon 调度器是 Fair + Deadline 混合、每 CPU 独立 run queue 与 IPI，按权重/虚拟完成时间排序，Deadline 任务优先，总 deadline demand 超 100% 时预期 miss（[Zircon scheduling](https://fuchsia.dev/fuchsia-src/concepts/kernel/kernel_scheduling)）。

**Hills 建议（M2–M5，与 02 §5 对齐）。** 单核、所有可运行线程同优先级、时间片轮转：LAPIC tick 驱动抢占；时间片耗尽回到同优先级队尾；阻塞线程离开 run queue；被唤醒后进队尾；`yield` 让出剩余片并回尾；无就绪线程跑 idle。内核不可被异步抢占；临界区关中断且必须极短；不使用会阻塞的内核锁。tick/时间片常量在 M2 用可重复测试固定（例如 tick 10 ms、slice 50 ms 的起点只是建议，不是来源事实，也不是 ABI）；QEMU TCG 下先保证正确性，不追求微秒级延迟。**这个选择牺牲的是延迟保证与优先级区分，换来的是可解释、可穷举测试的公平性**；与 01 的非目标（不承诺实时）一致。

**可验证的简单性（建议的测试不变量）。** (1) 任意时刻每个线程至多在一个 run queue 中；(2) `Running → Runnable`、`Running → Blocked`、`Blocked → Runnable` 的状态转换与队列操作原子；(3) tick 只对当前时间片计数，上下文切换后计数正确；(4) `yield`/时间片耗尽都只把线程放回队尾；(5) idle 仅在没有 runnable 时运行；(6) 关中断临界区有界，最长路径（含 `cap_revoke`、Task exit）有测量与上限；(7) 单核无丢失唤醒、无重复入队。xv6 的 sleep/wakeup 用 `sleep_prepare` 避免丢失唤醒，并把进程锁跨 `swtch` 持有来保证状态与上下文一起原子更新（[sleep.tex](https://raw.githubusercontent.com/mit-pdos/xv6-riscv-book/xv6-riscv/sleep.tex)）；Hills 的阻塞/唤醒需要同等级的纪律与测试。

**M6+ 才讨论。** 优先级调度（可借鉴 seL4 的固定优先级 + MCP，不必上 256 级；先评估 32/64 级）；优先级继承（协议/静态优先级优先，内核不默认 PI）；实时/时间隔离（seL4 MCS 的 budget/period、passive server、SC donation、timeout fault 都复杂，且无 admission test；只有明确实时需求才做）；tickless（seL4 是 tickless，但周期 tick 更简单，先不动）；多级反馈（MLFQ/CFS/EEVDF 都超出教学内核需要；Linux CFS 文档已称在向 EEVDF 过渡，[Linux CFS](https://docs.kernel.org/scheduler/sched-design-CFS.html)）。这些是**过度设计预警**：没有负载数据就不引入。

**SMP 初步（M6）。** 单核阶段的所有“关中断即可”假设在 M6 失效：需要 per-CPU 的 current/run queue/kernel stack 槽、AP 启动与 IPI reschedule、TLB shootdown（[03 §6](../design/03-boot-and-platform.md)、[04 §4.1](../design/04-memory-management.md) 已列为 M6 必审）、对象表/能力表的并发协议，以及“不得持自旋锁睡眠/缺页”的规则。建议先以粗粒度锁或全局内核锁换取正确性，测量后再细分；**不要提前设计无锁队列或工作窃取**。Fuchsia 的 per-CPU 队列 + IPI + work stealing 是成熟系统复杂度的证据（[scheduler](https://fuchsia.dev/fuchsia-src/concepts/kernel/kernel_scheduling)），不是 M6 起步线。M6 先做“并行用户任务 + IPC + TLB shootdown 正确性测试”，再评估优先级/调度策略。

## 7. 系统调用 ABI、启动引导与用户态服务

**ABI 建议（推论）。** 只保留一个 `syscall` 入口；用户态参数按 x86-64 惯例经寄存器传递（`syscall` 不自动切栈，入口需 `swapgs`/per-CPU 数据切到内核栈，保存用户 RIP/RSP/RFLAGS；[03 §7](../design/03-boot-and-platform.md) 已定）。系统调用集合与 [02 §6.1](../design/02-architecture.md) 一致：`invoke(handle, op, a0..a3)`、`cap_copy/mint/delete/revoke`、`yield`、`exit`；不提供通用 `read/write/open/fork/exec`。`invoke` 先按 handle 查当前 Task 的 CSpace（代际匹配），再验证对象类型与权限位，最后分派 op；`hills-abi` 冻结 syscall 号、op 号、错误码与消息布局，用户态只通过 `hills-rt` 使用。错误用小整数枚举（如 `BadHandle`, `NoAccess`, `NoSlot`, `WouldBlock`(若引入 try 才需要), `PeerGone`, `OutOfMemory`, `QuotaExceeded`, `InvalidArgument`），不向用户泄漏内核指针。`syscall`/`sysret` 的 canonical 地址、`swapgs` 配对、寄存器清零、red zone 与 FPU/SIMD 状态是 M2 的实测项，不能靠 Rust 编译器兜底。

**`init` 与 BootInfo。** 启动路径按 [03](../design/03-boot-and-platform.md)：Limine 加载内核与 `init` 模块；内核建立 root `Realm` 和 `init` Task，装载 ELF/栈/启动信息，装入初始能力后进 Ring 3。BootInfo 应带 magic、ABI version、size、initrd 句柄（MemoryObject）、启动信息页与初始能力槽表；不匹配就 fail-stop；后续扩展用版本化的尾部字段。`init` 初始持有 root Realm、自身 Task、boot console（M2 过渡）、initrd 只读 MemoryObject 等；`init` 启动完服务后应把用不到的能力还回/关闭，至少不把“root Realm”暴露给所有子服务。**boot console 是临时能力，不是长期 ABI**（02 §6.3）。

**初始服务划分（与 01/02 的里程碑一致）。**

| 阶段 | 用户态服务 | 初始能力（最小集，草案） |
|---|---|---|
| M2 | `init`（唯一） | root Realm、自身 Task、boot console（临时）、initrd MemoryObject、BootInfo 页 |
| M3 | `init` + `console` | console 得串口资源能力（**待裁决**：M5 `IoRegion` 之前以何种能力形式授予；否则暂由 boot console 过渡）与 console Endpoint；`init` 把自己的 Realm 配额分出一份给 console |
| M4 | `vfs`（ramfs 起）、`shell`、`procmgr`/user ELF loader | vfs 得 ramfs MemoryObject 与 vfs Endpoint；shell 得 console + vfs 的 Endpoint；procmgr 得子 Realm 以创建 Task |
| M5 | `virtio-blk`、`blk`、`devmgr` | 驱动得 IoRegion（MMIO/端口）、IrqHandler、受控连续 MemoryObject（DMA）；`blk` 得驱动 Endpoint；资源由 `init`/devmgr 分发 |
| M6+ | 独立 `registry`（可选）、多线程服务、procmgr 完善 | 名字→能力的用户态映射；按命名空间/目录能力把查询结果限制在授权范围 |

**服务发现（建议）。** M3–M4 **不让内核认识名字**：`init` 直接持有各服务的 Endpoint 并把相应能力发给客户端（静态装配）。这与 Microkit 的静态系统描述（PD 之间只能经 channel 间接引用，没有直接引用别的 PD 的入口；[Microkit 手册](https://docs.sel4.systems/projects/microkit/manual/latest/)）一致，也接近 Fuchsia 的 component manager 按声明的 capability routes 装配 namespace（[Connect components](https://fuchsia.dev/fuchsia-src/development/components/connect)）。更晚若需动态发现，增加一个用户态 `registry` 服务：客户端先持有 registry 的 Endpoint 能力（发现本身也被能力授权），registry 只返回调用者有权获得的 Endpoint 副本；不要把 registry 做成一个“全知全能”的 ambient 入口。Redox 的 scheme 路径前缀是另一种把名字留到用户态的样例（[communication](https://doc.redox-os.org/book/communication.html)）；其名字解析与路径前缀路由也说明这层可以完全在用户态。

## 8. Hills OS 对象与调用清单草案

**对象与主要 `invoke` op（与 02 §4 对齐；右四列是建议阶段）。**

| 对象 | 创建 / 销毁 | 主要 op | M2 | M3 | M4–M5 | M6+ |
|---|---|---|---|---|---|---|
| `Realm` | 内核建 root Realm；`create_realm` 派生；引用/配额归零回收 | `create_memory_object`, `create_task`, `create_endpoint`, `create_notification`, `create_realm` | 基本 | 补全 | 配额细分 | — |
| `Task` | `Realm.create_task`；`exit`/`CONTROL` 终止 | `map`, `unmap`, `suspend`, `resume`, `set_fault_endpoint`, `terminate` | `map/unmap`、挂起 | `terminate` | `fault` 报告 | 子任务/多线程扩展 |
| `Thread` | 内部随 Task 创建 | v0.x 无用户 op；将来 `suspend/resume/set_regs` | 内部 | — | — | 若暴露再加 `CONTROL` |
| `MemoryObject` | `Realm.create_memory_object`；最后引用归零归还帧 | `map`（到当前 Task）、`unmap`；跨 Task 用 `Task.map` | 基础 | 共享 | 连续/DMA flags | pager（仅在需要时） |
| `Endpoint` | `Realm.create_endpoint` | `send`, `recv`, `call`；M4 可选 `try_send/try_recv` | — | 核心 | try/优化 | 绑定等 |
| `Reply` | `call` 生成；一次性 | `reply`, `reply_recv` | — | 核心 | — | 持久 Reply/SC donation（若做 MCS） |
| `Notification` | `Realm.create_notification` | `signal`, `wait`, `poll` | — | 核心 | 中断路由 | TCB 绑定（若需要） |
| `IrqHandler` | M5 由内核按 IRQ 资源创建/绑定 Notification | `wait` / `ack`（细节 M5 定） | — | — | 引入 | — |
| `IoRegion` | M5 由平台资源派生；映射 MMIO/端口 | 映射/访问（`Task.map` 或专用 op） | — | — | 引入 | — |

**核心系统调用（非对象 op）。**

| 调用 | 语义 | 阶段 |
|---|---|---|
| `invoke(handle, op, a0..a3)` | 通用对象操作分派；返回状态 + 值；首版把 payload 限制在 4 个 word | M2 |
| `cap_copy` / `cap_mint` / `cap_delete` | 当前 Task 的 CSpace 内复制/衰减+加 badge/删除 | M2 |
| `cap_revoke` | 删派生后代；M3 先覆盖 Endpoint/Notification/Realm | M3 |
| `yield` | 让出剩余时间片，回同优先级队尾 | M2 |
| `exit(code)` | 结束当前 Task，回收资源，等待者 `PeerGone` | M2 |
| （待定）`send/recv/call/reply/reply_recv` | 可作为 `Endpoint`/`Reply` 的 `invoke` op，也可按 02 §6.1 并入 `invoke`；**在 M2 ABI 文档中一次定清，不混用两套入口** | M3 |

**M2 ABI 冻结时必须写清的字段（建议）：** ① `invoke` 的寄存器约定、op 编号空间（按对象类型分段）、错误码与返回值寄存器；② 句柄编码（槽位 + 代际；不透明）与初始能力槽编号；③ IPC 内联 word 数上限、是否允许 1 个 cap 随消息转移、接收端指定槽的规则、`reply_cap` 如何交付；④ BootInfo 结构、magic/version、初始能力清单；⑤ 定时器/时间片常量的可观测性（是否暴露时钟 syscall 或由用户态 timer 服务提供）。这些一旦进入 `hills-abi` 应带版本，M3 的 IPC 若需要改动应升版本而不是悄悄改语义。

## 9. 分阶段引入与“先别做”清单

**M2（Ring 3 + 能力骨架，不做 IPC）。** 完成 root `Realm` + Task + 内部 Thread + MemoryObject + 每 Task CSpace；`invoke` ABI 与句柄代际；`cap_copy/mint/delete`；`yield`/`exit`；`Task.map/unmap`；单核同优先级 RR + tick；用户故障只终止任务；`init` 在 Ring 3 用 boot console 输出。**M2 就引入句柄/能力检查，避免 M3 重写 syscall ABI**；但不要引入 Endpoint/Notification。`[假设]` 此时把 `Realm` 做成最小（root Realm + 帧/对象配额）即可，无须等到 M3 才设计配额模型。

**M3（IPC + 第一批服务）。** 核心顺序：Endpoint 的 send/recv/call/reply/reply_recv → 一次性 reply 与失败语义 → Notification signal/wait/poll → badge + `GRANT` 能力转移 → `cap_revoke`（按 §4 的边界）→ `Realm.create_task` + `init` 启动 `console`。先保证 call/reply、badge、PeerGone 与任务退出清理；cap transfer 与全类型 revoke 可在同一里程碑后半补，但 ABI 预留位置。验收至少包含：跨 Task 隔离负向测试、能力权限衰减测试、badge 不可重铸、等待者退出/服务退出/Endpoint 销毁、调度公平性、无丢失唤醒。**M3 不通过就不加 VFS/shell**。

**M4–M5。** M4：`vfs`（ramfs）、`shell`、用户态 ELF loader/`procmgr`、更多 `invoke` op；仍不加优先级/SMP。M5：`IrqHandler`/`IoRegion`、用户态 virtio-blk 与 `blk`、ext2；`console` 的串口资源能力届时替换 M2/M3 的过渡安排。IPC fastpath、`try_send`、更大消息或 seL4 式 IPC buffer **只在基准显示需要后**再做。

**M6+。** 先 SMP 正确性（per-CPU 调度、IPI、TLB shootdown、锁重审），再评估：优先级/MCP、优先级继承或 MCS（仅在有实时/延迟需求时）、多线程服务与 Thread cap、持久 Reply、可分段 revoke、动态 registry、pager/按需分页。任何一项都要单独 ADR 与测试，不因“seL4 有”就加入。

**过度设计预警（先别做）：** 多级 CNode/guard/radix、把 CNode 作为能力对象、`GrantReply`/cap unwrapping/`CancelBadgedSends`/`SaveCaller`、MCS 的 sporadic refills/passive SC donation/timeout faults、内核内优先级继承、SMP 先于 M6、tickless、按需分页/COW、通用零拷贝、异步名字服务、POSIX/libc 层、CFS/EEVDF/MLFQ、形式验证、可加载内核模块。每项都应回答“哪个里程碑的可验证目标需要它”；答不上就不做。

## 10. 风险、待验证假设与需要裁决的问题

**主要风险与失败模式。**
1. **能力生命周期 / 撤销 bug：** 引用计数、UAF、派生森林、等待队列中对已销毁线程的悬挂指针。seL4 手册的撤销特例说明这不是小问题；必须做随机化对象创建/销毁、并发 IPC 退出压力测试与 `cap_revoke` 后旧句柄测试（[手册 §3.2](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf)）。
2. **长撤销/关中断延迟：** `cap_revoke` 与 Task exit 清理可能 O(派生数)；M3 在单核关中断下执行会让 tick/IRQ 延迟。设上限、测最坏值；不够就 M4 做分段/增量。
3. **Realm 配额与内核堆 DoS：** 若配额只算用户帧、不算内核元数据，或用 `alloc` 临时分配，恶意调用序列可耗尽内核内存；必须“先检查后分配、失败可回滚、内核堆有上限”，并把配额 bug 列入威胁模型。
4. **IPC 阻塞/失败：** 无超时、服务崩溃/挂死会拖住调用者；`PeerGone`/reply 失效/队列清理若不完整会死锁或泄漏。M3 先做失败注入测试再写服务。
5. **死锁与优先级反转：** 同步 call 循环、持锁 call、多个资源顺序不一致都会死锁；用户态服务的死锁内核看不见。优先级加入后，反转是协议/调度策略问题；不要把内核 PI 当作默认解药。
6. **ABI 反复：** `invoke` op 编号、内联 word 上限、cap 转移、reply 交付方式、BootInfo 都可能因 M3 发现不对而改；M2 一次定清并带版本，宁可少而稳定。
7. **x86-64 入口与 unsafe：** `syscall/sysret`、`swapgs` 配对、TSS/IST、canonical 地址、red zone、FPU/SIMD 状态、缺页/双重故障路径；Rust 不会自动兜底。M2 需要独立测试矩阵。
8. **基准失真：** QEMU TCG 的时序不能外推到硬件；seL4 的 cycles 也不能拿来估 Hills。应尽早定义“空 syscall、空 IPC round-trip、context switch、console 吞吐、端到端 shell 命令”的可重复基准；在 M3 前只追求正确性，不追求 fastpath。
9. **服务生态与文档漂移：** Redox/Fuchsia 的“可能过期”提示说明文档很容易与实现脱节；`init` 若长期持有宽能力，微内核的隔离收益会被 TCB 扩大抵消。把 TCB 清单（内核 + init + 各服务实际持有能力）纳入安全文档。

**待验证假设（`[假设]` 汇总）。**

- **H1：** 单核同优先级 RR + tick 足以支撑 M2–M5 的 console/vfs/shell 负载，不因缺少优先级导致明显交互退化。验证：M3/M4 记录 console 延迟、shell 响应、公平性；若需要优先级再评估 M6+。
- **H2：** ≤4 word 内联消息覆盖大多数控制协议；大块用 MemoryObject 不会显著增加协议复杂度。验证：统计 M3–M4 消息 word 分布；若高频超限再考虑 IPC buffer 或更大内联。
- **H3：** Realm 配额 + 内核堆上限能抵御用户触发的资源耗尽 DoS，且不会误伤其他 Realm。验证：配额耗尽、并发 `create_*`、元数据计数、失败回滚压力测试。
- **H4：** 在 M3 的能力数量上限下，`cap_revoke` 与 Task exit 清理的最坏关中断时间可接受。验证：构造最大派生树测量；超过阈值就分段。
- **H5：** 静态由 `init` 发端点足以支撑 M3–M4；不需要独立名字服务。验证：服务数量增长后统计 `init` 能力配置与启动代码；M5+ 若难维护再引入 registry。
- **H6：** 无缓冲 rendezvous + 一次性 reply + Notification 足以实现 console/vfs/驱动控制流；不需要缓冲 channel/`SaveCaller`。验证：协议是否能被单线程服务顺序处理；若需异步完成，评估 reply 对象或 worker Task。
- **H7：** `cap_revoke` 的派生森林与“不回溯取消映射”的语义能被服务作者正确理解和使用。验证：安全测试 + 文档/API 评审；若反复误用，考虑更强但更复杂的撤销映射机制。

**需要主代理裁决的架构问题。**

- **Q1（ABI 形态）** 是否确定 `invoke(handle, op, a0..a3)` 六寄存器 + 内联 ≤4 word，且 IPC 的 send/recv/call/reply 都是 `invoke` op？还是把 send/call/recv 作为独立 syscall 号？二者不要混用；请冻结在 M2 ABI 文档。
- **Q2（M3 console 资源）** M3 的 `console` 服务在 M5 `IoRegion` 之前拿什么能力访问串口（临时内核 I/O 能力？boot console 代办？提前做最小 IoRegion）？[02 §6.3](../design/02-architecture.md) 与 03 M5 规划之间需要一个明确过渡方案。
- **Q3（Realm 配额范围）** `Realm` 在 M2 还是 M3 完整？配额记哪些资源（帧/对象/Task/cap 槽/内核元数据）？能否创建子 Realm、最小配额是多少？这影响内核堆上限与 `create_*` 设计。
- **Q4（`cap_revoke` 的 M3 边界）** 是否同意 M3 只对 Endpoint/Notification/Realm 做 revoke、MemoryObject 不回溯 unmap，且 Task exit 兜底清理？若要求 M3 全对象撤销，需要把派生森林、映射引用与最坏延迟一起设计。
- **Q5（调度路线）** 确认 M2–M5 不做优先级，M6 先 SMP 正确性再评优先级/MCS？如果要在 M4/M5 提前做优先级，必须同时回答 MCP 与优先级反转策略，否则不建议。
- **Q6（Thread 暴露时机）** v0.x 是否坚持“每 Task 一个 Thread、不暴露 Thread 能力”直到有真实多线程服务需求？回复对象/save-caller 是否随 Thread/MCS 一起推迟？
- **Q7（服务发现与初始服务）** M3–M4 是否接受“`init` 静态发端点、不设独立名字服务”？何时/是否需要 registry？`init` 启动后是否要求主动缩小自己的权限集？
- **Q8（回复/能力转移细节）** `recv` 返回的 `reply_cap` 放寄存器还是保留槽？每条消息最多允许转移 1 个能力是否够 M3 服务使用？接收端槽位预先指定还是由内核分配？这些会直接决定 M3 的协议复杂度。

**未验证事项（诚实边界）。** 本文没有实现或基准；所有 Hills 建议均为 Phase 0 设计推论。seL4 性能页是官方自测、特定配置（`FASTPATH=TRUE` 等）与硬件，不是独立评测；白皮书引用的 Mi et al. 2019、Gu et al. 2016、Biggs et al. 2018 未读原文。Liedtke 1993 只核对 ACM 摘要（403 无法取全文）；Liedtke 1995 读了作者主页摘要与 PDF（PDF 提取文本有噪声）；Härtig 1997 读了全文 HTML 的大部分关键段落。Redox 调度页自述待更新为 EEVDF、Fuchsia 启动页自称可能过期；Linux 文档是开发分支 7.4.0-rc7 文档；Rust OSDev 是 2018 起更新的教程，其 `bootloader 0.9`/BIOS 路径不适用于 Hills 的 Limine/UEFI 方案，仅用于目标配置与 unsafe 边界参考。未做任何性能测量；QEMU TCG 下的周期数、tick 延迟、`cap_revoke` 上限都待 M2–M3 实测。

## 11. 参考资料

1. seL4 Foundation. **seL4 Reference Manual v17.0.0**（2026-10-30）— <https://sel4.systems/Info/Docs/seL4-manual-latest.pdf>；入口页 <https://docs.sel4.systems/projects/sel4/manual.html>。
2. seL4 Foundation. **seL4 White Paper** — <https://sel4.systems/About/seL4-whitepaper.pdf>（说明页 <https://sel4.systems/About/whitepaper.html>）。
3. seL4 Foundation. **Performance（sel4bench 数据，2026-12-18 生成）** — <https://sel4.systems/performance.html>。
4. seL4 教程：**Capabilities / IPC / Notifications / Untyped / MCS** — <https://docs.sel4.systems/Tutorials/capabilities.html>、<https://docs.sel4.systems/Tutorials/ipc.html>、<https://docs.sel4.systems/Tutorials/notifications.html>、<https://docs.sel4.systems/Tutorials/untyped.html>、<https://docs.sel4.systems/Tutorials/mcs.html>。
5. seL4 Foundation. **Microkit User Manual（latest）** — <https://docs.sel4.systems/projects/microkit/manual/latest/>。
6. Jochen Liedtke. **Improving IPC by Kernel Design**, SOSP 1993 — <https://dl.acm.org/doi/10.1145/173668.168633>（只读到 ACM 摘要）。
7. Jochen Liedtke. **On µ-Kernel Construction**, SOSP 1995 — <https://os.itec.kit.edu/deutsch/65_1029.php>（PDF：<https://os.itec.kit.edu/deutsch/1030.php>）。
8. Hermann Härtig, Michael Hohmuth, Jochen Liedtke, Sebastian Schönberg, Jean Wolter. **The Performance of µ-Kernel-Based Systems**, SOSP 1997 — <https://os.inf.tu-dresden.de/pubs/sosp97/>。
9. Remzi H. Arpaci-Dusseau, Andrea C. Arpaci-Dusseau. **Operating Systems: Three Easy Pieces, v1.10**：Ch.7 Scheduling: Introduction — <https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf>；Ch.8 MLFQ — <https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf>；Ch.30 Condition Variables — <https://pages.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf>。
10. Linux kernel documentation. **CFS Scheduler** — <https://docs.kernel.org/scheduler/sched-design-CFS.html>；**RT-mutex subsystem with PI support** — <https://docs.kernel.org/locking/rt-mutex.html>。
11. MIT PDOS. **xv6-riscv book**：Scheduling — <https://raw.githubusercontent.com/mit-pdos/xv6-riscv-book/xv6-riscv/sched.tex>；Sleep and wakeup — <https://raw.githubusercontent.com/mit-pdos/xv6-riscv-book/xv6-riscv/sleep.tex>；仓库 <https://github.com/mit-pdos/xv6-riscv-book>。
12. Fuchsia. **Zircon Kernel Concepts** — <https://fuchsia.dev/fuchsia-src/concepts/kernel/concepts>；**Zircon Handles** — <https://fuchsia.dev/fuchsia-src/concepts/kernel/handles>；**Rights** — <https://fuchsia.dev/fuchsia-src/concepts/kernel/rights>；**Zircon scheduler** — <https://fuchsia.dev/fuchsia-src/concepts/kernel/kernel_scheduling>。
13. Fuchsia. **Everything between power on and your component** — <https://fuchsia.dev/fuchsia-src/concepts/process/everything_between_power_on_and_your_component>；**Connect components** — <https://fuchsia.dev/fuchsia-src/development/components/connect>。
14. Redox OS. **The Redox Operating System (book)**：Microkernels — <https://doc.redox-os.org/book/microkernels.html>；Scheduling — <https://doc.redox-os.org/book/scheduling.html>；Communication — <https://doc.redox-os.org/book/communication.html>；Boot Process — <https://doc.redox-os.org/book/boot-process.html>；System Services in User Space — <https://doc.redox-os.org/book/user-space.html>。
15. Philipp Oppermann. **Writing an OS in Rust — A Minimal Rust Kernel** — <https://os.phil-opp.com/minimal-rust-kernel/>。
16. Dawson R. Engler, M. Frans Kaashoek, James O'Toole Jr. **Exokernel: An Operating System Architecture for Application-Level Resource Management**, SOSP 1995 — <https://dl.acm.org/doi/10.1145/224057.224076>；MIT PDF <https://pdos.csail.mit.edu/6.828/2018/readings/engler95exokernel.pdf>。
17. Apple. **XNU README（XNU is a hybrid kernel…）** — <https://github.com/apple-oss-distributions/xnu/blob/main/README.md>。
18. Hills OS 内部基线：[01 · 愿景与范围](../design/01-vision-and-scope.md)；[02 · 架构总览](../design/02-architecture.md)；[03 · 启动与平台](../design/03-boot-and-platform.md)；[04 · 内存管理](../design/04-memory-management.md)。
