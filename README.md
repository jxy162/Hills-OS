<p align="center">
  <img src="docs/assets/hills-os-banner.svg" alt="Hills OS — An operating system built one hill at a time. Design baseline 0.1." width="100%">
</p>

# Hills OS

**An operating system built one hill at a time.**  
Hills OS 是一个从零构建、以学习和工程实践为目的的 64 位操作系统：小型**能力微内核** + 用户态服务，先跑在 QEMU/OVMF 上，用可重复的测试把从固件到 shell 的每一步走通。

> [!IMPORTANT]
> **当前状态：Phase 0 · 研究与设计基线 0.1（2026-12-19）。**  
> 仓库目前**只有设计文档、研究笔记、ADR 与路线图，没有任何内核/用户态实现代码**，也没有可运行的镜像或已通过的测试。下一个里程碑是 **M0「初见」**（工具链 + 启动 + 自动验收）。所有计划与未实现项都以文档中的状态为准。

## 为什么做这个项目

- **从零到 shell，一步一个山丘。** 把大目标拆成 M0–M7 八个可运行、可演示、可验收的里程碑；每一座山丘都要能启动、能测试、能讲清楚。
- **真实的能力边界。** 文件系统、设备驱动、控制台等在用户态；内核只保留地址空间、线程/调度、同步 IPC、通知、能力和必要的平台机制。权限不是“登录后全都有”，而是显式、可衰减、可转移的能力。
- **公开地学习。** 5 篇联网研究笔记、ADR、威胁模型、学习路径与参考资料和设计一起公开；事实、推论、未验证项分开标注。
- **诚实的安全边界。** Rust 降低一类错误，不消灭漏洞；M5 的用户态驱动在 IOMMU 落地前仍是受信组件；不是生产级系统，也不假装是。

## 设计一览

| 维度 | Phase 0 设计基线 |
|---|---|
| 系统名 / 仓库 | **Hills OS**；GitHub 仓库为 [`Hills-OS`](https://github.com/jxy162/Hills-OS)（GitHub 仓库名不允许空格） |
| 目标平台 | x86-64、UEFI；首个验收环境 QEMU `q35` + OVMF，QEMU TCG 为 CI 基线 |
| 内核架构 | 能力微内核（capability-based microkernel）；`Realm` + 内核帧分配器/堆替代 Untyped/retype |
| 用户态 | 独立服务：`init` → `console`（M3）→ `vfs`/shell/`procmgr`（M4）→ `virtio-blk`（M5） |
| 实现语言 | Rust（固定日期 nightly；内核 `no_std`）+ 极少量汇编；M0 使用内置 `x86_64-unknown-none`、`rust-lld` |
| 启动 | UEFI → Limine Base Revision 6 → 高半区内核；不先自写 bootloader |
| ABI | Hills 自有能力式 ABI；ELF64 静态可执行文件；**不兼容 POSIX/Linux** |
| IPC | Endpoint 无缓冲 rendezvous、一次性 Reply、64 位 Notification；每条消息 4×u64 内联、最多 1 个能力；大块数据经 `MemoryObject` |
| 调度 | M2–M5 单核、同优先级时间片轮转；M6 引入 SMP（先正确性）；不做实时保证 |
| 存储 | USTAR initrd → ramfs；M5 纯 ext2 挂 `/data`（先只读→读写；无 journal，同步写穿）；现代 virtio-blk 用户态驱动 |
| 安全 | W^X/NX、Ring 3、能力检查、SMEP/SMAP（M1 基础/M2 完整验证）；KPTI、IOMMU/DMA domain、KASLR 等在 M7 评估/落地 |
| 工具链 | WSL2 Ubuntu 24.04（主环境）、QEMU + OVMF、GDB、`cargo xtask`（规划入口）；CI 为 `ubuntu-24.04` + QEMU TCG |

完整决定与取舍见 [ADR 索引](docs/adr/README.md) 与 [设计文档总览](docs/design/README.md)。

## 从这里开始

**第一次来？** 按这个顺序读：

1. [01 · 愿景与范围](docs/design/01-vision-and-scope.md) — 为什么做、做到哪里、明确不做什么。
2. [02 · 架构总览](docs/design/02-architecture.md) — 系统长什么样、谁在 TCB、一个请求如何穿过服务。
3. [09 · 路线图与里程碑](docs/design/09-roadmap.md) — M0–M7 的目标、交付和验收标准。
4. [学习路径](docs/learning-path.md) — 推荐读什么、做什么练习、如何映射到里程碑。

**按兴趣深入：**

| 想了解 | 文档 |
|---|---|
| 系统结构与不变量 | [02 · 架构总览](docs/design/02-architecture.md) |
| 启动、Limine、x86-64、地址布局 | [03 · 启动与平台](docs/design/03-boot-and-platform.md) |
| 物理帧、`MemoryObject`、页表、保护 | [04 · 内存管理](docs/design/04-memory-management.md) |
| Task/Thread、能力和 IPC | [05 · 任务、IPC 与能力](docs/design/05-tasks-ipc-capabilities.md) |
| VFS、ramfs、ext2、GPT、virtio-blk、DMA | [06 · 文件系统与设备](docs/design/06-filesystems-and-devices.md) |
| 威胁模型、Rust `unsafe`、分阶段加固 | [07 · 安全模型](docs/design/07-security-model.md) |
| 测试分层、QEMU 自动验收、CI、调试 | [08 · 测试与运维](docs/design/08-testing-and-operations.md) |
| 还没决定/需要复核的事 | [10 · 开放问题](docs/design/10-open-questions.md) |
| 决策的原因与被放弃的方案 | [ADR 索引](docs/adr/README.md) |
| 联网研究的过程、证据与局限 | [研究笔记总览](docs/research/README.md) |
| 全部来源 | [参考资料](docs/references.md) |

## 路线图速览

```text
Phase 0  研究与设计基线 0.1          ✅ 已完成（2026-12-19，仅文档）
   │
M0  初见 · First Light               可复现构建 + QEMU/OVMF 启动 + 串口 + CI 冒烟
M1  山脚 · Foundation                异常/中断/timer + 物理帧/堆 + 自建页表 + W^X/NX
M2  越界 · Ring Three                Task/Thread + 调度 + Ring 3 + syscall + 基础能力
M3  回声 · Voices                    Endpoint/Reply/Notification + 能力转移 + 用户态 console
M4  营地 · Camp                      initrd/ramfs/VFS + 用户态 loader/procmgr + shell
M5  石阶 · Stone Steps               用户态 virtio-blk + GPT/ext2 + 重启持久化
M6  群峰 · Many Peaks                SMP + 每 CPU + IPI/TLB shootdown + 并发正确性
M7  山脊 · Ridge                     安全加固（KPTI/IOMMU/KASLR 等）+ 审计 → v1.0
```

**版本对应：** v0.1 = M0–M4；v0.2 = M5–M6；v1.0 = M7。具体交付、验收与“明确不做”的事项见 [09 · 路线图](docs/design/09-roadmap.md)。体量/时间不设承诺；每一步先过上一座山丘的验收。

## 当前仓库里有什么

**实际存在（Phase 0）：**

```text
README.md                本文件
SECURITY.md              安全边界、漏洞报告方式
CONTRIBUTING.md          设计优先的贡献流程
LICENSE                  尚未添加（见“许可证”）
docs/
  assets/                横幅 SVG
  design/                01–10 设计文档 + 索引
  research/              README + 5 篇联网研究笔记
  adr/                   ADR 索引 + ADR-0001…0008
  learning-path.md       学习路线与练习
  references.md          精选参考资料
```

**规划中（M0 起逐步出现；目前不存在）：**

```text
Cargo.toml / rust-toolchain.toml / Cargo.lock
kernel/hills-kernel/      微内核：arch / mm / object / ipc / sched / platform
crates/hills-abi/         syscall 号、错误码、ABI 类型（no_std）
crates/hills-rt/          用户态 syscall/能力/IPC 运行时
crates/hills-proto/       用户态服务协议与编解码
crates/hills-elf/         用户态 ELF 解析
userland/hills-init/      根任务
userland/hills-console/   控制台服务
userland/hills-vfs/       VFS + ramfs + ext2 后端
userland/hills-virtio-blk/ 用户态块驱动/块服务
userland/hills-shell/     shell
boot/                     Limine 配置、initrd 清单、镜像布局
tools/xtask/              构建 / 镜像 / QEMU / 测试入口
```

目录与工具链细节以 [02 §9](docs/design/02-architecture.md) 和 [08](docs/design/08-testing-and-operations.md) 为准；M0 会创建真实文件并回写 README，而不是把“规划”留在现在时。

## 现在如何参与

- **读和提 issue：** 设计问题、来源纠错、对取舍的反驳都欢迎；请指明相关文档/章节与理由。未决事项见 [10 · 开放问题](docs/design/10-open-questions.md)。
- **设计先行：** 想改架构/安全/ABI，请先开 issue 或写 ADR；不要只用代码 PR 改变边界。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。
- **安全报告：** 请通过 GitHub Security Advisories **私下**报告，不要先公开 issue；当前仅是教学项目，不提供赏金或时限承诺。见 [SECURITY.md](SECURITY.md)。
- **代码贡献：** **暂不接受**。原因见下节“许可证”；LICENSE 决定并补齐流程后才开放代码 PR。

## 许可证（尚未决定）

本仓库目前**没有添加 LICENSE 文件**。在选择许可证之前，仓库内容不附带任何使用许可（默认保留所有权利）。许可证选择是 [Q-001](docs/design/10-open-questions.md) 的 **P0 待决项**，会在 M0 前确定；在此之前欢迎阅读、引用链接和提 issue，但请不要把代码/文档直接复制进你的项目或提交代码 PR。

## 诚实声明

- **今天这里没有操作系统实现。** 只有设计、研究和路线图；没有镜像、没有测试通过记录、没有性能数据。
- **不是生产级系统，也不以生产安全为目标。** v0.x/v1.0 的威胁模型、阶段性缺口（如 M5 的 DMA/IOMMU 缺口、VFS 单主体、无 IPC 超时）在 [07 · 安全模型](docs/design/07-security-model.md) 中写明；未实现项不会出现在“特性”里。
- **文档会演进。** 设计基线 0.1 是 Phase 0 的提案基线；改变需要 ADR/路线图更新并同步测试与安全声明。所有研究日期与来源访问日期为 **2026-12-19**。
- **仓库名说明：** 系统规范名是 **Hills OS**；GitHub 仓库名用 `Hills-OS`，因为仓库名不能包含空格。代码/服务前缀用 `hills` / `hills-*`。

---

<p align="center"><sub>Hills OS · Phase 0 design baseline 0.1 · 2026-12-19 · <em>One hill at a time.</em></sub></p>
