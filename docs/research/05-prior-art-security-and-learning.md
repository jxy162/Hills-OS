# 05 · 先例、安全模型与学习路径

> **研究日期：** 2026-12-19（Asia/Shanghai）。  
> **研究范围：** 先例（xv6、Linux、seL4、Redox、SerenityOS、Fuchsia、Genode）；OS 安全原则；Hills OS 的威胁模型、分阶段安全基线与加固路线；学习资料与 M0–M7 映射。不涉及许可证、法律意见或具体 ABI。  
> **资料状态：** 关键事实均来自当日抓取并实际阅读的官方/一手页面与规范（§7），优先于二手总结；版本敏感信息在文中标注：Linux 文档页 7.4.0-rc7；seL4 whitepaper Rev. 1.4.1（2026-07-17）、Manual 17.0.0（2026-10-30）、性能页生成于 2026-12-18；Intel SDM 版本 093（页面 2026-12-17 更新）。  
> **已知访问限制：** MIT 的 Saltzer & Schroeder 原页返回 403 → 正文读自 UVa 课程镜像，书目信息经 Crossref 核验；OSDev Wiki 被 Cloudflare 403 → 仅列为社区延伸资料，不作事实依据；Fuchsia 官方页与 SerenityOS README 因 `web_fetch` 超时/中断改由主机 HTTP 拉取后本地阅读；xv6 book 为 PDF，下载后本地阅读。  
> **标记：** `[F]` 来源事实（就近 URL）；`[R]` 本文件推论/建议；`[U]` 未验证假设或待实测项。  
> **里程碑口径：** 按 [09 · 路线图](../design/09-roadmap.md) 的 M0–M7 名称（初见 / 山脚 / 越界 / 回声 / 营地 / 石阶 / 群峰 / 山脊）；**M6 只表示 SMP，不是安全加固**；安全加固主要落在 M1（W^X/NX）、M2（SMEP/SMAP）与 M7（KPTI、IOMMU/DMA、KASLR/ASLR、fuzzing、stack 保护等）。  
> **相关：** [01 · 愿景与范围](../design/01-vision-and-scope.md) · [02 · 架构总览](../design/02-architecture.md) · [03 · 启动与平台](../design/03-boot-and-platform.md) · [04 · 内存管理](../design/04-memory-management.md) · [05 · 任务、IPC 与能力](../design/05-tasks-ipc-capabilities.md) · [06 · 文件系统与设备](../design/06-filesystems-and-devices.md) · [07 · 安全模型](../design/07-security-model.md) · [09 · 路线图](../design/09-roadmap.md)。本文件是研究笔记，不是 ADR；冲突时以设计文档与 ADR 为准。

## 0. 结论摘要

1. **xv6 提供的是教学骨架，不是安全基线。** [F] xv6 明确不提供用户概念、所有进程都是 root，并假设内核代码 "written by well-meaning and careful programmers, to be bug-free"、硬件按文档工作（[xv6 book](https://pdos.csail.mit.edu/6.828/2025/xv6/book-riscv-rev5.pdf) §1.5、§2.7）。[R] Hills 继承它的"小步可运行 + 源码讲解 + 练习"结构，但 M2 起用能力与最小权限取代"全 root"，不能把 xv6 当安全参照。
2. **seL4 把能力微内核做到可证明，也把假设写得很清楚。** [F] 它证明 functional correctness 及 integrity/confidentiality/availability，但依赖硬件、启动代码、汇编、DMA 与"不覆盖 timing channel"等假设（[assumptions](https://sel4.systems/Verification/assumptions.html)、[whitepaper](https://sel4.systems/About/whitepaper.html)）。[R] Hills 学其 capability 唯一授权路径、rights 衰减/撤销与显式假设，不复制 Untyped/retype（[01 §3](../design/01-vision-and-scope.md)），不承诺形式验证。
3. **Linux 的规模是"不要照搬"的证据，其加固清单是"可以借"的经验。** [F] Linux 文档自述超过 800 万行、每版超过 1000 名贡献者，三个月周期涉及 1000+ 开发者、100+ 公司（[process](https://docs.kernel.org/process/1.Intro.html)）；KSPP 以"最坏情况下无特权本地攻击者可任意读写内核内存"为前提设计默认防御（[self-protection](https://docs.kernel.org/security/self-protection.html)、[KSPP](https://kspp.github.io/)）。[R] Hills 借用"失败安全"的机制分类与威胁口径，不走单体规模与兼容包袱。
4. **Rust 降低一类错误，不提供系统安全。** [F] Redox 官方 security 文档承认仍存在 unsafe Rust，capability/sandbox 仍有 WIP（[Redox security](https://doc.redox-os.org/book/security.html)）；[R] Hills 必须把 `unsafe` 做成有清单、有契约、有审查的小面积，并单独对待 DMA、侧信道、供应链与解析器输入。
5. **能力系统是机制，最小权限是策略。** [F] seL4 的 capability 是"对象引用 + rights"，mint 只能给更小权利；Fuchsia 强调 "no ambient authority"、Genode 用父子树和局部命名委派权限。[R] 如果 init 把大量能力下发，capability 只是包装过的 root；M3–M4 必须交付 per-service 最小能力清单、撤销与泄漏测试。
6. **威胁模型的核心是"明确不保护什么"。** [R] v1.0 的保护承诺（在 TCB 正确前提下）只覆盖 Ring 3 任务/服务之间的内存、能力与 IPC 隔离，以及不可信解析输入的失败安全；物理访问、固件与 Limine 被篡改、硬件错误、微架构侧信道、IOMMU 之前的 DMA、DoS/实时性、供应链整体与生产认证均不在承诺内。
7. **加固顺序：结构性控制先行，统计性控制其次，形式验证最后。** [R] M1 W^X/NX → M2 SMEP/SMAP + 指针校验 + 用户故障隔离 → M3 capability 完整中介 → M5 驱动最小授权（显式标注 DMA 缺口）→ M6 SMP 并发正确性 → M7 KPTI、IOMMU/DMA、KASLR/ASLR 评估、fuzzing。canary 与 KASLR 是统计性防御；形式验证不是 v1.0 的依赖。
8. **学习路径按依赖推进，不按资料厚度推进。** [R] OSTEP 建立概念；xv6 book + 6.1810 labs 建立机制；Rust OSDev Book 完成裸机热身；Intel SDM、seL4 manual、virtio 规范按里程碑查阅；每个阶段配一个可独立完成的小实验，再用负向测试把结论钉住。

## 1. 先例：七个系统，各取一瓢

选择标准是"对 Hills 的一条设计轴有直接证据价值"，不按热度罗列。每条先给 `[F]` 事实，再给 `[R]` 借鉴/避免；判断均以 Hills 的"教学 + 工程实践、x86-64、Rust、能力微内核、v1.0 不做生产级认证"为约束（[01 §3–5](../design/01-vision-and-scope.md)）。

### 1.1 xv6 / MIT 6.1810 —— 教学结构的黄金样本

- [F] xv6 是 MIT 6.1810 的教学 OS（2006 年夏开发，后移植 RISC-V 以服务本科课程）；xv6-riscv book rev5 标注 2025-09-02；2025 秋季实验顺序为 util → syscall → pgtbl → traps → cow → net → lock → fs → mmap（[book](https://pdos.csail.mit.edu/6.828/2025/xv6/book-riscv-rev5.pdf)、[schedule](https://pdos.csail.mit.edu/6.828/2025/schedule.html)、[xv6 page](https://pdos.csail.mit.edu/6.828/2025/xv6.html)）。书的主线是 interfaces → organization → page tables → traps → page faults → interrupts/drivers → locking → scheduling → sleep/wakeup → file system → concurrency revisited。
- [F] xv6 "does not provide a notion of users or of protecting one user from another; in Unix terms, all xv6 processes run as root"；它对内核代码的假设是善意、谨慎、无 bug，对硬件假设"operate as advertised"；也承认很难阻止恶意程序用 CPU、磁盘、进程表等资源把系统耗死（[book](https://pdos.csail.mit.edu/6.828/2025/xv6/book-riscv-rev5.pdf) §1.5、§2.7）。
- [R] 借鉴：小步可运行的里程碑、正文逐章对应源码、每章练习、明确的 "Real world" 边界讨论；把"读一行代码知道为什么"当作一等目标。这与 Hills 的"可理解、可验证、可演进"同向。
- [R] 避免：把"进程隔离 + 无用户"当作完整安全模型；依赖"内核无 bug"假设；没有用户身份、权限、能力或审计；RISC-V 的细节（trampoline、stvec）不能直接照搬到 x86-64；xv6 的宏内核/POSIX 结构不是 Hills 目标。
- [R] 对 Hills：M0–M2 的最小可运行切片、M3 的 IPC 与 M4 的 VFS 都可借 xv6 的讲解顺序；但 M2 起用 Realm/Task/capability 和用户指针校验替代"全 root"。

### 1.2 Linux —— 工程规模与"失败安全"的防御体系

- [F] Linux kernel 文档自述 "over 8 million lines of code and well over 1000 contributors to each release"；典型三个月周期涉及 1000+ 开发者、100+ 公司；它是 monolithic kernel，内核内部 API 不稳定是刻意选择（[process/1.Intro](https://docs.kernel.org/process/1.Intro.html)）。
- [F] KSPP 的目标是让内核 "fail safely, instead of just running safely"，主张保护应默认开启、覆盖所有内核代码；Linux self-protection 文档明确 "in the worst-case scenario, we assume an unprivileged local attacker has arbitrary read and write access to the kernel's memory"（[KSPP](https://kspp.github.io/)、[self-protection](https://docs.kernel.org/security/self-protection.html)）。
- [F] 机制清单：strict kernel RWX（`CONFIG_STRICT_KERNEL_RWX`）；"内核绝不执行用户内存、访问用户内存须有明确预期"（x86 的 SMEP/SMAP）；stack canary 被归为 statistical defense；KASLR 被归为 probabilistic defense；PTI 为 Meltdown 类攻击维护独立用户页表，代价含每进程额外约 4 KiB 的 PGD 与每次进出内核的 CR3 切换（[self-protection](https://docs.kernel.org/security/self-protection.html)、[PTI](https://docs.kernel.org/arch/x86/pti.html)）。
- [F] Linux 对 Spectre v1/v2 的缓解按代码点逐一处理，明确 "there is no guarantee that all possible attack vectors for Spectre variant 1 are covered"；x86 IOMMU 文档给出 DMAR/DRHD、IOVA 与 `dma_map_*` 机制，并指向 Intel VT-d（D51397）/ AMD IOMMU（48882）规范（[Spectre](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html)、[IOMMU](https://docs.kernel.org/arch/x86/iommu.html)）。
- [R] 借鉴：威胁口径、KSPP 的"默认开启/覆盖全部代码"、加固项分类、"允许失败但不允许静默失败"、把信息泄漏与失败路径当作安全缺陷来审。
- [R] 避免：把 Linux 的规模、模块/eBPF/兼容层当作 Hills 的路线或成熟度标准；Hills 是教学型微内核，不追功能对等。
- [R] 对 Hills：M7 的加固矩阵可直接借用 KSPP/Linux 的分类（W^X → SMEP/SMAP → KPTI → KASLR → 信息泄漏收敛 → fuzzing），同时记录"不采用"的项与原因。

### 1.3 seL4 —— 能力微内核与"证明边界"的上限参照

- [F] seL4 自定位为 microkernel + hypervisor，不是完整 OS；capability 是"不可变对象引用 + rights"的封装，"invoking a capability is the one and only way of performing an operation on a system object"，syscall 即 capability invocation；支持 mint（仅可衰减 rights）与 revoke；对象含 Endpoint、Reply、CNode、TCB、Notification、Frame、Untyped 等 10 类（[whitepaper](https://sel4.systems/About/whitepaper.html) ch.4；[proofs](https://sel4.systems/Verification/proofs.html)）。
- [F] 验证范围：functional correctness（C 实现精化抽象规范）+ integrity/confidentiality/availability；对部分架构做 C→binary 的 translation validation，因此在二进制验证覆盖的架构上无需信任编译器和链接器；该页给出的 ARM 例约为 340 行汇编、约 1,200 行启动代码；证明还依赖硬件正确、DMA 设备不越权、虚拟机内存模型等假设；confidentiality 证明排除 covert storage channel，但不覆盖 timing channel（[assumptions](https://sel4.systems/Verification/assumptions.html)、[whitepaper](https://sel4.systems/About/whitepaper.html) ch.3）。
- [F] 性能：官网 2026-12-18 生成的 sel4bench 数据自报 x86-64 `IPC call` 约 741 cycles（i7-6700/Skylake，3.4 GHz，脚注 "without meltdown mitigation"）与 791 cycles（i7-4770/Haswell）；官网称其在关键基准上领先其他微内核 2–10×（[performance](https://sel4.systems/performance.html)）。这些是项目自报，本研究没有独立复测。
- [R] 借鉴：capability 语义（不透明句柄、rights、mint 只能衰减、revocation）、Endpoint/Reply/Notification 原语、"no ambient authority"、把不变量/假设写清楚的方法；[whitepaper](https://sel4.systems/About/whitepaper.html) ch.4 可作为 M3 接口设计的对照材料。
- [R] 避免：复制 Untyped/retype 与完整 CAmkES/Microkit 生态（Hills 已在 [01 §3](../design/01-vision-and-scope.md) 明确不实现 Untyped）；承诺形式验证或"最安全"；把 seL4 的 IPC 数字当作 Hills 性能目标。seL4 的证明不覆盖用户态服务、系统配置与 DMA 设备。
- [R] 对 Hills：以"能力是唯一入口"为不变量（[02 §10](../design/02-architecture.md)），用 seL4 的 assumptions 清单反推自己的"未保护清单"；形式验证用"显式不变量 + 负向测试 + unsafe 审计"做低成本近似。

### 1.4 Redox —— Rust 微内核的工程可行性

- [F] Redox 是 Rust 写的 Unix-like microkernel OS；drivers 与许多系统服务在用户态，资源通过 scheme 暴露；官方 security 页称 namespace/capability 系统由内核实现、部分可移到用户态，sandbox 通过限制 capability 实现，但 "All functionality is forced to occur via file descriptors (WIP)"；同页承认存在 unsafe Rust（[home](https://www.redox-os.org/)、[why](https://doc.redox-os.org/book/why-a-new-os.html)、[security](https://doc.redox-os.org/book/security.html)）。
- [F] 目标包括 POSIX/Linux 源码兼容与 relibc、较 Linux 更小的 attack surface；官网首页显示 Redox OS 0.9.0（[home](https://www.redox-os.org/)）。"驱动可重启/隔离"是设计目标与部分实现状态，不宜当作已验证保证。
- [R] 借鉴：Rust 贯穿 kernel 与 userland 的可行性；drivers in userspace + scheme 风格资源命名；在文档里公开 unsafe 与安全 WIP 的诚实做法。
- [R] 避免：以 POSIX/Linux 兼容和大用户态为目标（会迅速引入 C 代码、历史语义与巨大 TCB）；把"使用 Rust"当作内存安全证明；在 capability 语义未稳定前扩张用户态生态。
- [R] 对 Hills：保持整仓 Rust（少量 asm）与用户态驱动方向；明确 `unsafe` 清单与模块边界；capability 模型先定稿再堆服务。

### 1.5 SerenityOS —— from-scratch 的可读性与"全栈自研"的代价

- [F] SerenityOS 是从零自研的 graphical Unix-like OS（64-bit x86/Arm/RISC-V），自有 kernel、浏览器（含 JS/Wasm）、窗口/系统服务；README 称 "all of the above are right in this repository, no extra dependencies, built from-scratch by us"，另有 300+ ports（[README](https://github.com/SerenityOS/serenity/blob/master/README.md)、[site](https://serenityos.org/)）。
- [F] README 列出的安全特性包括 hardware protections、limited userland capabilities、W^X memory、pledge/unveil、(K)ASLR、OOM-resistance、web-content isolation；[Mitigations(7)](https://man.serenityos.org/man7/Mitigations.html) 详列 SMEP、SMAP、UMIP、pledge、unveil、jails、RELRO、stack protector、post-init read-only、KASLR 等，并给出引入它们的 commit。
- [F] "自举"要分开说：FAQ 表示在 SerenityOS 内编译 ports 虽 "possible"，但需要大量手工工作，目前不是推荐或积极支持的流程（[FAQ](https://github.com/SerenityOS/serenity/blob/master/Documentation/FAQ.md)）；因此本文只把它当 from-scratch 实现样本，不声称它已完全 self-hosting。
- [R] 借鉴：统一可读的代码风格、"hackability"、把 mitigations 集中成 man page 并逐项可追溯；SMEP/SMAP/KASLR 等 x86-64 落地经验。
- [R] 避免：全栈自研的范围（浏览器/JS 引擎/编译器/libc）会吞掉多年时间；大的功能面积本身也是攻击面；Hills 明确不做浏览器、libc、编译器与自举。
- [R] 对 Hills：不追求自研全栈；用"mitigation 清单 + commit/测试可追溯"的方式经营安全基线，把有限精力放在微内核、能力与隔离。

### 1.6 Fuchsia —— 组件模型把"能力"做成系统级协议

- [F] Fuchsia component framework：capability 是"资源访问 + 一组 rights"；组件只能通过 namespace 中可发现的能力与少量 numbered handle 和外界交互；manifest 用 `use` / `offer` / `expose` 声明；运行时必须有从消费者到提供者的有效 route，父组件在定义子组件 sandbox 时起关键作用（[Capabilities](https://fuchsia.dev/fuchsia-src/concepts/components/v2/capabilities)）。
- [F] Fuchsia 的 secure principles 称：Zircon 原语以 object-capability 暴露，应用 "no ambient authority"，软件以 hermetic packages 交付，所有软件（含系统组件）都 sandboxed 并拿最小权限，capability routing 与隔离由 OS 强制（[Secure](https://fuchsia.dev/fuchsia-src/concepts/principles/secure)）。
- [R] 借鉴：显式 route 的 capability 授权、父组件对子沙箱负责、声明式组件清单（可作为 init 配置/服务启动清单的参考）、"无全局名字/无 ambient authority"。
- [R] 避免：整套 FIDL、component framework runtime、包/驱动框架的工程复杂度；Hills 的 v0.x 只需要简单的 init 启动清单与 capability 表，不要引入通用组件运行时。
- [R] 对 Hills：M3–M4 的 console/VFS 服务由 init 显式 offer 端点、内存与设备能力；每个服务"需要什么"写成清单并在启动时校验；命名服务本身也须持 cap，禁止服务从全局名字自取能力。

### 1.7 Genode —— 把"策略"也分解到层级里

- [F] Genode 以 capability-based security、microkernel、least privilege、sandboxing 为核心，并用严格的层级组织来分解策略；它把系统组织成进程树：父进程定义子进程的虚拟环境与资源，子进程只能与直接父进程通信（除非父进程显式给出权限）；不使用全局可见的 PID/文件名/端口名；每个应用有 application-specific TCB（[general overview](https://genode.org/documentation/general-overview)）。
- [F] 该页给出一个 TCB 数量级示例：某签名应用的 TCB 可小于 50,000 行（microkernel ~20 KLOC、framework ~10 KLOC、GUI ~2 KLOC、app ~15 KLOC）；并称典型 L4 微内核小于 20,000 行、典型 Linux 内核 "far more than 500,000 lines"（均为该页估计）。
- [R] 借鉴：把资源/权限沿树委派、父组件做策略、局部命名、按应用计算 TCB；这与 Hills 的 `Realm`（[02 §4](../design/02-architecture.md)）和 init 作为根策略持有者高度同构。
- [R] 避免：过早引入多层资源交易、多 kernel 支持、复杂策略框架；Genode 是框架而非成品 OS，概念负担大。
- [R] 对 Hills：把 `Realm` 设计成"可衰减的配额 + 对象工厂 + 能力分发点"；避免全局服务名；TCB 预算在文档中显式维护。

## 2. 安全原则：经典八条怎样落到能力微内核

[F] Saltzer & Schroeder 的八条设计原则仍是评估能力系统的共同语言。原文为 *The Protection of Information in Computer Systems*，Proc. IEEE 63(9):1278–1308（1975），DOI [10.1109/PROC.1975.9939](https://doi.org/10.1109/PROC.1975.9939)；本次经 [UVa 课程镜像](https://people.cs.vt.edu/~kafura/cs6204/Readings/Context-Problems/ProtectionOfInformationInComputerSystems.htm) 读取全文（MIT 原页当日 403），卷期页码经 [Crossref](https://api.crossref.org/works/10.1109/PROC.1975.9939) 核验。作者自己说这些是经验原则（"In the absence of such methodical techniques, experience has provided some useful principles..."），不是安全证明。

| 原则（原文用词） | 原文要点（摘译） | 对 Hills 的落地 [R] |
|---|---|---|
| Economy of mechanism | "Keep the design as simple and small as possible." 保护机制的错误在正常使用中不易被发现，所以更要小。 | 内核只留能力、IPC、调度、内存与平台机制；不引入 module/eBPF/通用驱动框架；`unsafe` 面积预算化；每个新机制回答"为何不能放用户态"。 |
| Fail-safe defaults | "Base access decisions on permission rather than exclusion." 默认应是无权限，再论证为何允许。 | 新 Task 能力表为空；无 ambient authority；服务默认拒绝；错误路径 fail-closed；句柄缺失/无权限即拒绝。 |
| Complete mediation | "Every access to every object must be checked for authority." 记住的授权须随权限变化更新。 | 每次 `invoke` 重验句柄、代际、rights；不缓存授权；映射、IPC 转移、撤销、退出后都复验；负向测试 stale/forged handle。 |
| Open design | "The design should not be secret." 安全依赖密钥/能力，而非攻击者的无知。 | 代码、威胁模型、已知缺口公开；KASLR 只当统计性防御；欢迎复现与审计；不做"秘密算法"。 |
| Separation of privilege | "a protection mechanism that requires two keys to unlock it" 比单钥匙更稳健，且可拆给不同主体。 | 敏感操作需要多个能力组合（Task 控制 + MemoryObject 映射；VFS 访问 + 块设备写）；服务职责分离；不给单服务全局 I/O。 |
| Least privilege | "Every program and every user ... the least set of privileges necessary to complete the job." | 每服务 per-service 能力清单；`cap_mint` 只能衰减；init 分阶段收缩；驱动只拿所需 MMIO/IRQ/DMA 范围。 |
| Least common mechanism | "Minimize the amount of mechanism common to more than one user and depended on by all users." | 每 Task 独立地址空间；无全局命名空间/全局缓冲；共享内存显式创建；共享内核路径、IPC 与共享变量最小化并审慎。 |
| Psychological acceptability | 人机界面要易用，用户才会正确、自动地使用保护机制。 | 能力 API 清晰、错误可诊断；安全默认 on；用模板/库封装复杂协议；文档和实验让"正确用法"最省力。 |

- [F] 原文另提出 **work factor**（让攻击成本高于攻击者资源）与 **compromise recording**（可靠记录入侵），并指出后者在计算机系统中很难做到（同上）。
- [R] 因此 KASLR/canary 属于 work factor，审计日志属于 compromise recording；它们可增加成本，但不能替代 W^X、SMEP/SMAP、IOMMU 这类结构性控制。v1.0 不承诺 tamper-evident 审计。
- [F] [NIST SP 800-154](https://csrc.nist.gov/pubs/sp/800/154/ipd)（Initial Public Draft，2016）把 threat modeling 定义为对选定数据/系统进行攻击面与防御面的风险评估，并明确它 "not intended to replace existing methodologies"。
- [R] Hills 的威胁模型采用轻量形式：资产 × 对手 × 边界 × "不保护"清单，每里程碑复核；不写百科全书式 STRIDE 清单。最有效的三个检验问题是："默认允许还是默认拒绝？""每次访问都在检查吗？""谁有权授予、谁有权撤销？"

## 3. 威胁模型（研究稿；正式口径见 07）

> 以下与 [07 · 安全模型](../design/07-security-model.md) 及 [02 §3/§10](../design/02-architecture.md)、[03 §4](../design/03-boot-and-platform.md)、[04 §5–6](../design/04-memory-management.md)、[05 §7](../design/05-tasks-ipc-capabilities.md)、[06 §8](../design/06-filesystems-and-devices.md) 对齐；07 是正式口径，本文件是其研究支撑与来源说明。

### 3.1 资产、对手与边界

| 资产 / 边界 | 对手与入口 | 基线保护 / 责任 |
|---|---|---|
| 内核完整性（代码/数据、对象、能力表、页表） | 无特权 Ring 3 任务经 syscall/IPC；有 bug 的服务；M7 前的 DMA；内核自身 bug | 小 TCB；W^X、SMEP/SMAP、用户指针校验、每次 capability 检查；M7 IOMMU。**内核 bug 仍可能全失守**。 |
| 任务私有内存 | 其他任务；内核 bug；DMA；错误映射权限 | 每 Task 独立页表；W^X/NX；能力门槛；共享必须显式 `MemoryObject`；M7 IOMMU。 |
| 能力空间与句柄 | 猜测/伪造/过期句柄；越权 mint/transfer；撤销/退出竞态 | 句柄不可伪造；每次 `invoke` 校验归属/代际/rights；mint 仅衰减；revoke；退出回收。注意 `cap_revoke` 不自动撤回已建立映射（[04 §5.4](../design/04-memory-management.md)）。 |
| IPC 通道与消息 | 恶意客户端/服务端；重放 Reply；超长/畸形负载；阻塞/退出竞态 | Endpoint 只经能力访问；Reply 一次性且不可复制/转移；badge；长度与对齐校验；阻塞者唤醒与回收。 |
| `init` 与 TCB | 任何逃逸或 init 自身 bug；启动策略过宽 | 启动信任根；内核只加载最小 init；`init` 的初始能力按 [05 §6.3](../design/05-tasks-ipc-capabilities.md)；逐里程碑收缩；**init 被攻破等价于用户态失守**。 |
| VFS / 文件系统服务与数据 | 恶意客户端；路径穿越/超长路径；损坏 ext2；服务崩溃 | VFS 端点能力门槛；解析器边界校验；ext2 数据不可信；服务崩溃不 panic 内核；**single-principal：能调 VFS 就能访问其文件，uid/gid/mode 不作授权依据**（[06 §4/§8](../design/06-filesystems-and-devices.md)）。 |
| 用户态驱动 / 设备 | 恶意设备响应/队列；驱动 bug 或被攻破；DMA | 只授予所需 MMIO/IRQ/DMA；驱动崩溃隔离；**M5 无 IOMMU 时驱动是受信组件**；M7 每设备 DMA domain。 |
| 启动链与构建产物 | 物理接触者；被篡改的依赖/工具链 | M0 固定工具链与 Cargo.lock；依赖审阅；启动链（UEFI/Limine/initrd/内核）是信任根，运行期不验证。 |

### 3.2 保护什么（in scope）

- **首要对手模型 [R]：** 一个无特权 Ring 3 任务（有 bug 或恶意）可任意调用 syscall、构造用户指针/句柄/消息；以及一个仅持有被授予能力的用户态服务（有 bug 或被攻破）。在 TCB（内核 + init + 启动链）正确的前提下，它们不能越权。该模型与 Linux KSPP 的"无特权本地攻击者"同向，但攻击面限定在 Hills 的 ABI。
- **任务 → 内核：** 任意 syscall 序列、非法/过期句柄、非 canonical 或溢出的用户指针、恶意 IPC 消息、并发退出，不得破坏内核、泄漏内核地址或提升权限；用户态异常只终止该任务，内核不变量破坏则 fail-stop panic（[02 §5](../design/02-architecture.md)）。
- **任务 ↔ 任务：** 无显式 capability 不得读写对方内存、使用对方对象或服务；每任务独立地址空间；共享内存必须显式 `MemoryObject` 授权；不存在全局可发现的服务名。
- **能力完整性：** 句柄不可猜/不可伪造；`cap_mint` 只能衰减；copy/transfer 满足 rights；派生撤销/任务退出后 stale 句柄失败；不发生 UAF 或引用泄漏。**重要边界：** `cap_revoke` 不使已建立的映射自动消失（映射持内部引用），需要控制方撤销映射/终止任务，或未来引入可撤销映射（[04 §5.4](../design/04-memory-management.md)）。
- **服务隔离：** console、VFS、procmgr 等各拿最小能力；被攻破的 VFS 只暴露其持有的文件/客户端共享缓冲，不自动获得其他任务内存；服务崩溃不 panic 内核。**v0.x 是 single-principal**：VFS 不按用户身份分割文件权限（[06 §4/§8](../design/06-filesystems-and-devices.md)）——不承诺"文件权限安全"。
- **不可信输入：** ELF/initrd、`ext2` 元数据、路径、IPC 负载、virtio queue 与设备响应都按不可信输入解析；失败应返回错误，不应 panic 或越界写；解析器尽量在用户态并做单元/模糊测试（[06 §8](../design/06-filesystems-and-devices.md)）。
- **可用性/隔离：** 用户态故障只终止该任务；资源耗尽不保证，但通过配额/上限降低单任务拖垮全系统的概率。无实时保证、无优先级调度（[02 §5](../design/02-architecture.md)）。

### 3.3 明确不保护（out of scope）

| 威胁 / 属性 | v0.x–v1.0 的边界 | 依据 / 何时再评估 |
|---|---|---|
| 物理攻击（evil maid、内存总线、冷启动、设备拆改） | 不保护；启动链是信任根，无 Secure Boot、measured boot 或内存加密 | [02 §3.1](../design/02-architecture.md)、[03](../design/03-boot-and-platform.md)；v1.0 后另议 |
| 固件 / 引导器 / initrd 被篡改 | 信任 UEFI、Limine、内核镜像、init/initrd；不做签名验证 | 同上；不在 v1.0 认证范围 |
| 硬件错误、恶意 CPU、故障注入 | 不保护；隔离假设依赖硬件按文档工作 | seL4 assumptions 同样假设硬件正确；Hills 不验证硬件 |
| 微架构侧信道（Spectre/Meltdown/L1TF/MDS 等） | 不提供完整保证；M2 的 SMEP/SMAP 与 W^X 不是侧信道防御；M7 KPTI 只针对 Meltdown 类；Spectre 按代码点缓解，无"覆盖所有向量"保证；seL4 也不覆盖 timing channel | Linux [Spectre](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html)、[PTI](https://docs.kernel.org/arch/x86/pti.html)；seL4 [assumptions](https://sel4.systems/Verification/assumptions.html)。QEMU TCG 不复现真实侧信道 |
| DMA 设备 / IOMMU 之前的用户态驱动 | **不隔离**：M5 的 virtio-blk 驱动若可编程 DMA，可访问全机物理内存；必须作为受信组件 | [04 §6](../design/04-memory-management.md)、[06 §6.4](../design/06-filesystems-and-devices.md)；M7 引入 IOMMU/DMA domain 后收窄 |
| DoS / 资源耗尽 / 实时性 | 不保护可用性与实时性；配额与上限只是缓解，不是安全承诺 | [02 §5](../design/02-architecture.md)、[05 §5](../design/05-tasks-ipc-capabilities.md) |
| 被攻破的 TCB | 内核、init、拆分前的重度服务、启动链被攻破 = 系统失守；无 recovery / attestation 承诺 | 威胁模型前提；[02 §3.1](../design/02-architecture.md) |
| 多用户、文件权限、网络、远程 | v1.0 不做多用户/网络；无 remote attack surface 的安全声明；VFS 为 single-principal | [01 §5](../design/01-vision-and-scope.md)、[06 §4/§8](../design/06-filesystems-and-devices.md) |
| 供应链 | 不是内核运行时属性；采用 pin、Cargo.lock、RustSec/cargo-audit、Cargo Vet、SLSA/SSDF 等过程控制；无法保证所有上游依赖与工具链 | [NIST SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final)、[SLSA](https://slsa.dev/)、[RustSec](https://rustsec.org/)、[Cargo Vet](https://mozilla.github.io/cargo-vet/) |
| 形式验证 / 认证 | 不承诺；无 EAL/ISO/DO 认证，不宣称 seL4 级 assurance | [01 §5](../design/01-vision-and-scope.md)；见 §4.3 |

### 3.4 关键假设（[U]，需在 M0/M2/M5/M7 复核）

- [U] **QEMU/OVMF/CPU 特性**：待验证 `q35` + OVMF 在 TCG 与 KVM/WHPX 下 CPUID 是否暴露 NX、SMEP、SMAP（及后续 UMIP）；SMEP/SMAP 缺失时的回退路径与日志尚未实测。
- [U] **IOMMU 模型**：QEMU 的 intel-iommu / virtio-iommu 在目标环境（含 TCG）中的可用性、性能与故障注入方式未实测；M7 前需做小实验。
- [U] **KPTI / KASLR**：KPTI 在 QEMU 上的实际收益与开销未测；KASLR 所需 boot entropy（RDRAND/RDSEED 或 boot seed）在 QEMU/OVMF 上的质量未验证；[03](../design/03-boot-and-platform.md)/[04](../design/04-memory-management.md) 已把 ASLR/KASLR 放到 M7 再评估。
- [U] **seL4 性能数字**：741/791 cycles 是官网自报、未独立复测；不能直接推断 Hills 的 IPC 性能。
- [U] **SerenityOS 自举**：FAQ 表明在 SerenityOS 内编译 ports 很手工、非推荐流程；本文不声称已完全 self-hosting。
- [U] **Rust canary / stack-protector**：未核实当前 Rust 工具链对内核栈保护的支持形态；本文建议不把它当 Rust 内核主防线，若引入 C/asm 再单独测试。
- [U] **init 最小授权集合**：M2 的 init 初始持有 root Realm、initrd、boot console 等大能力（[05 §6.3](../design/05-tasks-ipc-capabilities.md)）；各服务最终的最小能力清单尚未设计（M3/M4 待定），这是"capability 是否真的等于最小权限"的关键验证点。
- [U] **single-principal 边界**：VFS 不按 uid/gid 授权；"能调 VFS 就能访问其文件"必须在威胁模型与 release notes 中明示；ext2 权限字段是否/如何映射到未来能力模型尚未决定。
- [U] **DMA 信任边界**：把 M5 用户态 virtio-blk 当受信组件的接受度、驱动代码量与审查范围待 ADR；IOMMU 之前任何"驱动隔离"表述都不能成立。
- [U] **与 07 的口径同步**：07 已把 KASLR/ASLR、stack 保护、fuzzing 等列为 M7 的评估/交付项（[07 §6](../design/07-security-model.md)、[09 §11](../design/09-roadmap.md)）；canary、UMIP、KASLR 的具体取舍仍需在 M7 前的 ADR 中明确，本文件按"评估"口径表述。
- [U] **OSDev Wiki**：本次访问 403；其社区内容未纳入事实依据；后续可换网络/镜像核读。
- [U] **规范漂移**：Linux 文档是 7.4.0-rc7 开发快照；seL4 文档/手册与 Intel SDM 都可能更新；引用时保留日期与版本。

## 4. 分阶段安全基线与加固路线

- [R] **"基线"的定义：** 某里程碑必须通过的**最小安全测试 + 明确未做清单**；计划不能当作当前保证（[01 §7.8](../design/01-vision-and-scope.md) 的"诚实声明安全边界"）。
- [R] **顺序逻辑：** 先消除整类 bug 的结构性控制（W^X/NX、SMEP/SMAP、指针校验、capability 检查）→ 再隔离大边界（IOMMU、KPTI）→ 最后上统计性/发现性手段（KASLR、canary、fuzzing、formal）。越靠后的项不应挤占前面的实现与测试。
- [R] **M6 是 SMP（群峰），不是安全加固。** 但 SMP 会引入 TOCTOU、内存序、TLB shootdown 等安全相关的正确性问题（[04 §4.3](../design/04-memory-management.md) 明说 M6 前"内核不可抢占"的假设失效），必须在 M6 专门审查。

### 4.1 阶段表（M0–M7）

| 里程碑 | 最小安全基线（必须） | 负向测试 / 验收 |
|---|---|---|
| **M0 初见 · First Light** | 可复现构建；固定工具链与 Cargo.lock；依赖审阅（如 `cargo-audit` / `cargo-deny`）；不在仓库/日志放密钥；明确信任 UEFI/Limine/initrd；建立 `unsafe` 清单起点。**无运行时隔离**。 | 干净环境重建；启动日志固定断言；panic 有诊断；自动退出/冒烟测试通过（[03 §8](../design/03-boot-and-platform.md)）。 |
| **M1 山脚 · Foundation** | W^X/NX：text RX、rodata RO+NX、data/stack/heap RW+NX、HHDM NX；CR0.WP；guard page；帧清零；页表自测；`unsafe` 清单；panic fail-stop。 | 写 RX 页、执行 NX 页、访问 unmapped 页触发预期故障；W^X/NX 自检；分配/释放与随机测试（[04 §7](../design/04-memory-management.md)）。 |
| **M2 越界 · Ring Three** | Ring 3；TSS/IST；syscall 入口；用户指针 canonical/范围/溢出校验；用户 W^X；**SMEP/SMAP（若 CPUID 支持）在进入 Ring 3 前启用**并记录回退；用户故障只杀任务；boot console 为临时能力。 | 用户 #PF/#GP 不 panic；非 canonical/溢出指针被拒；SMEP/SMAP 负向测试（内核不得执行/直接读用户页）；CR4 位与 CPUID 日志；W^X 绕过失败（[03 §8](../design/03-boot-and-platform.md)、[05 §8](../design/05-tasks-ipc-capabilities.md)）。 |
| **M3 回声 · Voices** | 能力完整中介：每次 `invoke` 校验归属/代际/rights；`cap_mint` 仅衰减；copy/transfer/revoke 与一次性 Reply；Endpoint 只经能力访问；console 只获必要能力；IPC 负载长度/对齐校验。 | 伪造/过期句柄；越权 `send`；mint 扩权；重复/伪造 Reply；未持 GRANT 传 cap；CSpace 满的原子失败；revoke 后旧句柄；阻塞者退出竞态；[05 §7](../design/05-tasks-ipc-capabilities.md) 安全案例。 |
| **M4 营地 · Camp** | 用户态 ELF loader/procmgr 校验不可信 ELF；VFS/ramfs 路径与边界校验；每服务最小能力清单；退出回收与 stale handle；资源上限；single-principal 文件语义写入文档。 | 畸形 ELF/路径/长度；服务崩溃不 panic；kill 阻塞任务；跨服务内存访问失败；进程退出后能力/映射/引用无泄漏（[06 §8](../design/06-filesystems-and-devices.md)）。 |
| **M5 石阶 · Stone Steps** | 用户态 virtio-blk 仅获必要 MMIO/IRQ/DMA 能力；ext2 元数据视为不可信；**DMA 缺口显式声明**；驱动崩溃隔离；为 M7 IOVA 抽象留接口；不将 uid/gid/mode 当授权。 | 畸形 ext2/队列描述符不破坏内核；驱动故障不 panic；重启持久化；坏镜像/不支持 feature 被拒；`SECURITY.md`/威胁模型显著声明"无 IOMMU"（[06 §6.4/§8](../design/06-filesystems-and-devices.md)）。 |
| **M6 群峰 · Many Peaks** | SMP 正确性：AP bringup、per-CPU、IPI、TLB shootdown、锁与内存序；复核 TOCTOU 与页表/能力表并发；中断与调度竞态。**不是加固项**。 | 并发 IPC/cap revoke/exit 压力；TLB shootdown 验证；per-CPU 数据无串扰；QEMU SMP（KVM/TCG）重复通过；原单核安全假设逐条复查。 |
| **M7 山脊 · Ridge** | KPTI；每设备 IOMMU/DMA domain；KASLR/ASLR 评估（先测熵源与收益；03/04 定为再评估节点）；fuzzing 与负向矩阵扩大；stack 保护/依赖审计；威胁模型与文档收口；重审 canary/UMIP 等可选项；v1.0 安全声明。 | PTI 映射隔离与开销测量；IOMMU 故障隔离/恶意设备测试；KASLR 多次启动分布；host-side fuzz 解析器；最终安全检查表与已知缺口；无"仅存在于演示"的主路径。 |

### 4.2 加固项逐项：做什么、为什么、何时

- **W^X / NX** — [F] OpenBSD 在 3.3 引入 W^X，6.0 起默认严格强制；Linux 的 strict kernel RWX 要求可执行内存在正常状态下不可写并保护 rodata（[OpenBSD innovations](https://www.openbsd.org/innovations.html)、[self-protection](https://docs.kernel.org/security/self-protection.html)）。[R] Hills 从 M1 就把内核段权限与 guard page 做成可测试不变量，M2 起用户映射禁止 W+X；不引入 JIT 或可写可执行区（[03 §5](../design/03-boot-and-platform.md)）。这是消除整类攻击面的第一位事项。
- **SMEP / SMAP** — [F] Intel SDM Vol. 3A 定义 CR4.SMEP（bit 20）与 CR4.SMAP（bit 21）分别启用 supervisor-mode execution/access prevention，并由 CPUID.07H.00H:EBX 的 SMEP[7]、SMAP[20] 报告支持（[SDM](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) Vol.3A 2-19、2-20 与 5-6）；Linux 将"内核绝不执行用户内存、不得在无明确预期时访问用户内存"列为规则（[self-protection](https://docs.kernel.org/security/self-protection.html)）。[R] 按 [03 §3.3/§8](../design/03-boot-and-platform.md) 与 [04 §2.3](../design/04-memory-management.md) 的当前口径，M2 在进入 Ring 3 前启用（若 CPUID 支持）并做负向测试；SMAP 下用户拷贝只能走 `copy_from_user`/`copy_to_user` 的 STAC/CLAC 窗口。
- **KPTI** — [F] Linux PTI 为 Meltdown 类攻击维护独立用户页表：用户页表只映射进入/退出所需的极小内核数据（IDT、entry/exit 等）；代价包括每进程额外约 4 KiB 的 PGD 与每次进出内核的 CR3 切换（[PTI](https://docs.kernel.org/arch/x86/pti.html)）。[R] 按 [03 §4](../design/03-boot-and-platform.md)，首版共享内核高半区、**M7 引入 KPTI**；它只是 Meltdown 类缓解，不是 Spectre 的通用解，需与 KASLR、分支预测缓解分别评估。
- **IOMMU / DMA 隔离** — [F] Linux x86 IOMMU 文档给出 DMAR/DRHD、IOVA 与 `dma_map_*` 的机制，并指向 Intel VT-d（D51397）/ AMD IOMMU（48882）规范；seL4 证明假设 CPU 与 MMU 是唯一直接访问内存的设备，DMA 设备必须不胡作非为（[IOMMU](https://docs.kernel.org/arch/x86/iommu.html)、[assumptions](https://sel4.systems/Verification/assumptions.html)）。[R] M5 的 virtio-blk 在无 IOMMU 时是受信组件（[06 §6.4](../design/06-filesystems-and-devices.md)）；M7 用每设备 DMA domain 把驱动限制在授予的 IOVA，并在 QEMU 里做故障隔离测试。**只打开内核 `intel_iommu` 不等于隔离完成**——还需要设备 domain 与映射策略。
- **canary** — [F] Linux self-protection 把 stack canary 归为 statistical defense（秘密值可能经信息泄漏被获得），对应 `CONFIG_STACKPROTECTOR`；同页把 KASLR 归为 probabilistic defense（[self-protection](https://docs.kernel.org/security/self-protection.html)）。[R] Rust 已有边界/借用检查，但 `unsafe` 与汇编仍可能打穿；canary 不是 Rust 内核的主防线。若引入 C/asm 或编译器支持可信，再按 Linux/SerenityOS 的经验评估 `-fstack-protector-strong`；即使不启用，也把理由写进决策记录。
- **KASLR** — [F] Linux 在启动时随机化 text/module/stack/dynamic memory 基址（`CONFIG_RANDOMIZE_BASE`），让利用需要先获得信息泄漏；同一页也指出这会提高信息泄漏的价值（[self-protection](https://docs.kernel.org/security/self-protection.html)）。[R] 需要可靠熵源（[03](../design/03-boot-and-platform.md) 提到启动 entropy 的想法）；QEMU TCG 的熵是否足够需实测 [U]；只当 work-factor 提升，不能替代结构性隔离；M7 再评估（[03 §4](../design/03-boot-and-platform.md)、[04 §4.2](../design/04-memory-management.md)）。
- **UMIP / 其他 x86 小项** — [F] UMIP（CR4.UMIP，bit 11）在 CPL>0 时禁止 SGDT/SIDT/SLDT/SMSW/STR，减少内核地址泄漏（[SDM](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) Vol.3A 2-20）；SerenityOS 已启用（[Mitigations(7)](https://man.serenityos.org/man7/Mitigations.html)）。[R] 可在 M7 作为"地址泄漏面收敛"的小项评估；SMEP/SMAP 已覆盖主要执行/数据面。
- **fuzzing / 负向测试** — [R] M7 对用户态解析器（ELF、路径、ext2、IPC 协议、virtio 队列）做 host-side coverage-guided fuzzing + 语料回放；内核入口用定向负向测试与压力测试。明确"fuzzing 提高发现概率，不是 proof"。
- **威胁模型维护** — [R] 每个里程碑结束回答三问：新增了什么攻击面？哪些假设变了？哪些"不保护"项需要改口径？把结果写回 `07-security-model.md` 与 release notes（[01 §7.8](../design/01-vision-and-scope.md)）。

### 4.3 形式验证的边界：为什么不是 v1.0 的依赖

- [F] seL4 的功能正确性证明说的是"C 实现是抽象规范的精化（refinement）"；安全性质的结论限定在 "in a correctly configured system"；部分架构做到 binary translation validation；证明仍依赖硬件、启动代码、汇编、VM 与 DMA 假设；confidentiality 证明不覆盖 timing channel；证明不覆盖用户态服务、配置与系统组合（[whitepaper](https://sel4.systems/About/whitepaper.html) ch.3、[assumptions](https://sel4.systems/Verification/assumptions.html)）。
- [F] seL4 自己的 "What the Proof Implies" 说：在证明假设成立时，functional correctness 可推出没有 buffer overflow、null deref、pointer error、memory leak 等；但同一页也提醒 "does seL4 have zero bugs? Yes, of course, and no, of course not" —— 证明的是代码符合 spec，不是 spec 完美无缺（[implications](https://sel4.systems/Verification/implications.html)）。
- [R] Hills 不把形式验证列为 v1.0 目标（[01 §5](../design/01-vision-and-scope.md)）。替代做法：显式不变量（[02 §10](../design/02-architecture.md)）、`unsafe` 契约与 review、确定性测试 + 负向测试 + M7 fuzzing、每个里程碑的威胁模型复核。
- [R] 若未来要认真做验证，先选"小、稳定、无动态分配"的内核子集与精确 spec，再谈证明；不要先买/写证明流水线，也不要把"有测试"说成"已验证"。
- [R] **Hills 的 assurance 边界：** v1.0 提供的是由工程化测试与公开威胁模型支撑的隔离声明，不是功能正确性证明，也不是生产级安全认证。

### 4.4 对"教学型 + 能力微内核"的现实建议

- [R] **先把"小"当作安全属性，而不是缺陷。** v0.x 保持单核（M6 前）、单地址空间启动阶段（M2 前）、静态链接、无 module/eBPF/通用驱动框架；每个新增内核机制都回答"为什么不能放用户态"。功能克制是最便宜的安全投入。
- [R] **能力模型做到"刚好够用"。** 只保留 Realm/Task/MemoryObject/Endpoint/Reply/Notification 与 cap_copy/mint/delete/revoke；不复制 Untyped/retype、不复制 seL4 ABI；用 Realm 配额替代用户态物理内存管理，接受"内核分配器在 TCB"的代价（[02 §4](../design/02-architecture.md)）。seL4 的 Untyped/retype 很强，但把大量对象管理责任推给用户态资源管理器；Hills 的阶段目标不值得。
- [R] **capability 不是安全策略本身。** init 初始持有大范围能力（[05 §6.3](../design/05-tasks-ipc-capabilities.md)），必须从 M3/M4 起按服务列最小清单（console 只拿串口端点/IoRegion，VFS 只拿文件相关，驱动只拿 MMIO/IRQ/DMA 范围），每删一项有 ADR/测试；否则"能力微内核"只体现在 API 形状上。
- [R] **先做能测的，不做难以兑现的承诺。** M1–M2 的 W^X/NX、SMEP/SMAP、用户指针校验、用户故障隔离必须先有负向测试；M3 的伪造/过期句柄、越权、重复 Reply、退出竞态必须进测试矩阵；M7 的 KPTI/IOMMU/KASLR 每项都要有正/负向测试，不能只在功能列表出现。
- [R] **把不做的写进文档。** 物理攻击、固件/Limine、硬件错误、侧信道、DMA（M7 前）、DoS、供应链、形式验证不在 v1.0 承诺内，写进 [07](../design/07-security-model.md) 与 release notes；发现新缺口先改威胁模型，再改代码。
- [R] **形式验证只当北极星，不当里程碑。** seL4 的证明投入巨大，且仍假设硬件、启动代码、DMA 与时间信道边界；Hills 的教学价值在于可理解与可复现。v1.0 的 assurance = 公开威胁模型 + 可重复测试 + `unsafe` 审查 + 已知缺口清单；若未来做验证，从最小稳定内核子集和精确 spec 开始（§4.3）。

## 5. 学习资料、顺序与 M0–M7 映射

目标不是"读完 OS 书"，而是形成可验证的能力：能解释机制、能改小实验、能把负向测试写出来。资料服务于里程碑；每个阶段"读一小段、做一个小实验、写一条不变量/失败模式"。

### 5.1 资料分层：哪本用来做什么

| 层级 | 核心资料 | 用法 / 定位 | 注意 |
|---|---|---|---|
| 概念 | [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/)（v1.10，2023-11；免费在线章节） | 先读 virtualization（2、4–7、13–20），再按需读 concurrency（26–33）与 persistence（36–42）；含 Peter Reiher 的安全章节（52–57） | 不必按顺序通读；用每章 homework / 小实验验证理解 |
| 机制 | [xv6 book rev5](https://pdos.csail.mit.edu/6.828/2025/xv6/book-riscv-rev5.pdf) + [MIT 6.1810 2025](https://pdos.csail.mit.edu/6.828/2025/schedule.html) labs | 精读 ch1–4（接口、组织、页表、trap/syscall）；ch5–11 按里程碑选读；做 util → syscall → pgtbl → traps → cow → lock → fs → mmap（net 可选） | 是 C / RISC-V / 宏内核 / POSIX 风格；只借机制，不搬代码 |
| Rust 裸机 | [Rust OSDev Book](https://os.phil-opp.com/)（second edition） | freestanding binary → minimal kernel → testing → CPU exceptions → double fault → interrupts → paging → heap → allocator | 它使用自己的 bootloader/toolchain，与 Hills 的 Limine 不同；学概念，别抄版本与 crate |
| 规范 | [Intel SDM](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) Vol.3A；AMD APM；Limine 协议；virtio 规范；seL4 [Manual](https://sel4.systems/Info/Docs/seL4-manual-latest.pdf) | 按"CR4 位 → 页表项 → 异常/中断 → SYSCALL → 队列格式"查读；每次记录"卷/章/页 + 适用范围" | 不从第一页读到最后一页；硬件细节以 SDM/AMD APM 为准 |
| 安全与验证 | [KSPP](https://kspp.github.io/)、Linux [self-protection](https://docs.kernel.org/security/self-protection.html)/[PTI](https://docs.kernel.org/arch/x86/pti.html)/[Spectre](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html)/[IOMMU](https://docs.kernel.org/arch/x86/iommu.html)、seL4 [assumptions](https://sel4.systems/Verification/assumptions.html)、Saltzer & Schroeder（§2）、[NIST SP 800-154](https://csrc.nist.gov/pubs/sp/800/154/ipd) | 读安全章节/论文的"假设与局限"，不是只读机制；M3 前读 Saltzer 第 I 节 + seL4 assumptions；M7 前读 KSPP/PTI/Spectre/IOMMU | 区分"机制、统计性缓解、形式保证"；不要把 vendor 数字当独立结论 |
| 社区/工具 | [OSDev Wiki](https://wiki.osdev.org/)、[Rustonomicon](https://doc.rust-lang.org/nomicon/intro.html)、[RustSec](https://rustsec.org/)、[Cargo Vet](https://mozilla.github.io/cargo-vet/) | OSDev 作为社区索引；Rustonomicon 用于理解 Unsafe Rust 的契约；RustSec/Cargo Vet 用于 M0 以后的依赖治理 | OSDev 当日 web_fetch 403，未作事实依据；社区页面必须与 SDM/AMD APM 交叉验证 |

### 5.2 推荐顺序（按依赖，不按热度）

1. **预备（约 1–2 周）：** OSTEP 2/4/5/6/13/15/18–19 + xv6 ch1–3。练习：手算一个 4-level page-table walk；用 Rust/C 写"给定 CR3 与 VA 输出物理地址/权限"的小程序；读 xv6 `vm.c`、`proc.c` 的关键路径并写注释。目标：能脱稿解释进程、地址空间、页表、trap。
2. **Rust 裸机热身（与 1 并行或随后）：** Rust OSDev Book 前 8–10 篇，独立目录完成；不要直接搬进 Hills。目标：亲手经历 no_std、链接脚本、入口、异常与分页。
3. **按 M0 → M7 推进：** 用 §5.3 表选阅读与小实验；每个里程碑先写"不变量 + 失败模式 + 测试"，再做实现，最后把结论回写设计/研究文档。
4. **安全资料贯穿：** M2 前读 SMEP/SMAP 的 SDM 节与 Linux self-protection；M3 前读 Saltzer 第 I 节与 seL4 ch.4/assumptions；M5 前读 [06 §6.4](../design/06-filesystems-and-devices.md) 与 IOMMU 文档；M6 前读 OSTEP concurrency 与 xv6 锁/调度；M7 前读 KSPP/PTI/Spectre/IOMMU 并回头更新威胁模型。
5. **规范查读法：** 按问题查 SDM（CR4 位 → 页表 → 中断 → SYSCALL），不从头读；记录卷/章/页与日期；规范与教程冲突时以规范/当前 CPU 文档为准并做小实验。
6. **防偏航：** xv6 labs 放独立 scratch 目录；不要将 POSIX 语义、RISC-V 汇编、bootloader crate 带入 Hills；主线只保留 Hills 自己的 ABI 与设计选择。

### 5.3 学习路径 → M0–M7 映射

| 里程碑 | 最小阅读 | 独立小练习 | 对应产出 / 验收 |
|---|---|---|---|
| **预备** | OSTEP 2、4–7、13–20；xv6 ch1–3 | 页表 walker；xv6 `vm.c`/`proc.c` 注释；读一本安全原则（§2） | 能解释"进程/地址空间/页表/trap"；读书笔记 |
| **M0 初见** | Rust OSDev: Freestanding Rust Binary、Minimal Rust Kernel、Testing；xv6 ch2；Limine 协议；[03](../design/03-boot-and-platform.md) | no_std 程序经 Limine 启动；串口输出启动摘要/内存映射；自动退出；失败路径诊断 | [03 §8](../design/03-boot-and-platform.md) M0 行；CI 冒烟 |
| **M1 山脚** | OSTEP 13–20；xv6 ch3；SDM Vol.3A ch5（paging）；Rust OSDev Paging/Heap | 独立页表映射器；NX/W^X/guard page 负向测试；帧分配器/内核堆 | [03 §8](../design/03-boot-and-platform.md) M1 行；[04 §7](../design/04-memory-management.md) 测试 |
| **M2 越界** | xv6 ch2/ch4；6.1810 syscall/traps labs；SDM（SYSCALL/SYSRET、CR4.SMEP/SMAP）；Rust OSDev CPU Exceptions/Double Faults | syscall roundtrip；用户指针校验；用户异常只杀任务；读 CR4 位 | [05 §8](../design/05-tasks-ipc-capabilities.md) M2 行；SMEP/SMAP 负向测试 |
| **M3 回声** | seL4 whitepaper ch4；seL4 manual（Endpoint/Reply/Notification/CNode）；xv6 ch7–9；OSTEP 26–31 | 独立 ping-pong IPC；cap mint/revoke 负向用例；模拟 confused deputy；一次性 Reply | [05 §7/§8](../design/05-tasks-ipc-capabilities.md) 安全案例与 M3 验收 |
| **M4 营地** | OSTEP 39–42；xv6 ch10；6.1810 fs lab；Rust OSDev heap/allocator | ramfs 单元测试；路径解析边界/fuzz；独立 ELF loader 拒绝畸形镜像 | [06 §8](../design/06-filesystems-and-devices.md) VFS/ramfs 测试 |
| **M5 石阶** | OSTEP 36–38、40–42；xv6 ch6、ch10；6.1810 net lab（可选）；virtio 规范（split virtqueue）；Linux x86 IOMMU 文档 | 用户态 virtio-blk 队列（先轮询后中断）；ext2 解析与坏镜像；IOMMU 阅读/设计笔记 | [06 §8](../design/06-filesystems-and-devices.md)；无 IOMMU 声明检查 |
| **M6 群峰** | OSTEP 26–33；xv6 ch7/8/11；6.1810 lock lab；SDM 的 APIC/IPI 相关章节 | TLB shootdown 小实验；并发 cap revoke/exit 压测；per-CPU 数据审查 | M6 设计/压力测试；原单核安全假设逐条复查（[04 §4.3](../design/04-memory-management.md)） |
| **M7 山脊** | Linux self-protection/PTI/Spectre/IOMMU；KSPP；seL4 assumptions；Saltzer & Schroeder；NIST SP 800-154；Rustonomicon（unsafe 审查） | fuzz 路径/ext2/ELF 解析器；KPTI 开销测量；KASLR 熵源/分布；IOMMU 故障注入 | `07-security-model.md`、v1.0 基线、威胁模型收口、最终检查表 |

### 5.4 读完应能回答的问题（自检清单）

- 为什么"所有进程 root"的 xv6 不能作为 Hills 的安全模型？Hills 用什么替代用户/权限模型？
- 一次 `invoke` 从 Ring 3 到内核的完整检查清单是什么？`cap_mint`、`cap_revoke` 与已建立映射的边界在哪里？
- W^X 与 SMEP/SMAP 分别防什么？为什么它们不能防 Spectre/Meltdown？KPTI 又只解决哪一类？
- 为什么 IOMMU 之前"用户态驱动"不是隔离边界？M5 的哪些表述因此不能出现？
- seL4 证明了什么、假设了什么、没有证明什么？为什么 Hills 不把形式验证列为 v1.0 目标？
- 为什么 M6 是 SMP 而不是安全加固？并发给安全假设（TOCTOU、页表、TLB）带来了哪些变化？
- 威胁模型里哪些是"不保护"项？如果明天要改其中一条，需要什么证据或 ADR？

## 6. 未验证事项与开放问题

- [U] **QEMU CPU 特性**：`q35` + OVMF 在 TCG 与 KVM/WHPX 下是否暴露 NX、SMEP、SMAP、UMIP；缺失时的回退与日志未实测。
- [U] **IOMMU 模型**：QEMU intel-iommu / virtio-iommu 的可用性、性能、故障注入方式未实测；M7 前需小实验。
- [U] **KPTI / KASLR**：收益与开销、boot entropy 质量（RDRAND/RDSEED 或 boot seed）均未验证；本文只按 03/04 的 "M7 再评估" 口径。
- [U] **seL4 性能**：官网自报数字未独立复测，不能直接用于 Hills 的性能承诺。
- [U] **SerenityOS 自举**：FAQ 表明在系统内编译 ports 很手工、非推荐流程；本文不声称已完全 self-hosting。
- [U] **Rust canary / stack-protector**：当前工具链对 Rust 内核的可用形式未核实；建议不把它当主防线。
- [U] **init 最小授权集合**：M2 初始能力很宽（[05 §6.3](../design/05-tasks-ipc-capabilities.md)）；各服务的最小清单未定，这是 capability 是否真正最小权限的试金石。
- [U] **single-principal 边界**：VFS 不按 uid/gid 授权；该事实须在威胁模型与 release notes 明示；ext2 权限字段的未来映射未定。
- [U] **DMA 信任边界**：把 M5 用户态 virtio-blk 当受信组件的接受度、驱动代码量与审查范围待 ADR；IOMMU 前"驱动隔离"不成立。
- [U] **M7 加固验收**：KPTI、IOMMU/DMA domain、KASLR/ASLR、stack 保护与 fuzzing 的验收标准、测试环境与取舍（canary、UMIP 等）尚未固定；需在 M7 前通过 ADR 复核范围（[07 §6/§9](../design/07-security-model.md)、[09 §11](../design/09-roadmap.md)）。
- [U] **规范漂移**：Linux 文档为 7.4.0-rc7 开发快照；seL4 文档/手册与 Intel SDM 可能更新；引用应带日期与版本。
- [U] **OSDev Wiki**：本次 403，未纳入事实依据；后续可换网络或镜像核读。

## 7. 参考来源

> 以下链接均于 2026-12-19 实际访问/阅读；版本与访问限制见文首。

1. **xv6 / MIT 6.1810**：xv6 book rev5（2025-09-02）<https://pdos.csail.mit.edu/6.828/2025/xv6/book-riscv-rev5.pdf>；6.1810 Fall 2025 schedule <https://pdos.csail.mit.edu/6.828/2025/schedule.html>；xv6 page <https://pdos.csail.mit.edu/6.828/2025/xv6.html>。
2. **OSTEP**：Operating Systems: Three Easy Pieces, v1.10（2023-11）<https://pages.cs.wisc.edu/~remzi/OSTEP/>。
3. **Linux kernel docs**：Development process <https://docs.kernel.org/process/1.Intro.html>；Kernel Self-Protection <https://docs.kernel.org/security/self-protection.html>；PTI <https://docs.kernel.org/arch/x86/pti.html>；x86 IOMMU <https://docs.kernel.org/arch/x86/iommu.html>；Spectre <https://docs.kernel.org/admin-guide/hw-vuln/spectre.html>；KSPP <https://kspp.github.io/>。
4. **seL4**：What the Proofs Assume <https://sel4.systems/Verification/assumptions.html>；Proofs <https://sel4.systems/Verification/proofs.html>；Proof Implications <https://sel4.systems/Verification/implications.html>；Performance <https://sel4.systems/performance.html>；White Paper <https://sel4.systems/About/whitepaper.html>；Reference Manual 17.0.0（2026-10-30）<https://sel4.systems/Info/Docs/seL4-manual-latest.pdf>。
5. **Redox**：home <https://www.redox-os.org/>；Why a New OS? <https://doc.redox-os.org/book/why-a-new-os.html>；Security <https://doc.redox-os.org/book/security.html>。
6. **SerenityOS**：home <https://serenityos.org/>；README <https://github.com/SerenityOS/serenity/blob/master/README.md>；Mitigations(7) <https://man.serenityos.org/man7/Mitigations.html>；FAQ <https://github.com/SerenityOS/serenity/blob/master/Documentation/FAQ.md>。
7. **Fuchsia**：Capabilities <https://fuchsia.dev/fuchsia-src/concepts/components/v2/capabilities>；Secure principles <https://fuchsia.dev/fuchsia-src/concepts/principles/secure>。
8. **Genode**：General overview <https://genode.org/documentation/general-overview>。
9. **Saltzer & Schroeder (1975)**：DOI <https://doi.org/10.1109/PROC.1975.9939>；UVa 课程镜像 <https://people.cs.vt.edu/~kafura/cs6204/Readings/Context-Problems/ProtectionOfInformationInComputerSystems.htm>；Crossref 元数据 <https://api.crossref.org/works/10.1109/PROC.1975.9939>。
10. **NIST SP 800-154**（Initial Public Draft, 2016）<https://csrc.nist.gov/pubs/sp/800/154/ipd>；**NIST SP 800-218**（SSDF v1.1, 2022）<https://csrc.nist.gov/pubs/sp/800/218/final>。
11. **SLSA**：Supply-chain Levels for Software Artifacts <https://slsa.dev/>。
12. **Intel SDM**：Intel 64 and IA-32 Architectures Software Developer's Manuals（版本 093）<https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html>；本文件查阅 Vol.3A Ch.2（CR4）、Ch.5（Paging）。
13. **OpenBSD Innovations**（W^X 等）<https://www.openbsd.org/innovations.html>。
14. **Writing an OS in Rust**（Philipp Oppermann）<https://os.phil-opp.com/>；**The Rustonomicon** <https://doc.rust-lang.org/nomicon/intro.html>。
15. **RustSec Advisory Database** <https://rustsec.org/>；**Cargo Vet** <https://mozilla.github.io/cargo-vet/>。
16. **OSDev Wiki** <https://wiki.osdev.org/>（本次访问 403；仅列为社区延伸资料，未用作事实依据）。
