# 架构决策记录（ADR）

> **状态：** Phase 0 设计基线 0.1 · 2026-12-19

本目录记录会影响多个模块、较难回滚或涉及安全边界的技术决定。每篇 ADR 说明背景、决定、备选方案、后果和验证方式。设计文档描述“现在怎么设计”，ADR 说明“为什么这样决定、放弃了什么”。

## 状态约定

- **Baseline（Phase 0）**：作为设计基线 0.1 采用；实施前在该 ADR 指定的里程碑复核。若需改变，新增/修订 ADR，不直接改结论。
- **Superseded**：被更新的 ADR 取代，保留历史链接。

## 索引

| ID | 决定 | 主要影响 | 状态 |
|---|---|---|---|
| [ADR-0001](0001-target-platform.md) | 首个目标平台：x86-64 + UEFI，QEMU `q35` + OVMF 为验收环境 | 启动、内存、设备、测试环境 | Baseline |
| [ADR-0002](0002-boot-path.md) | 使用 Limine（Base Revision 6）启动；不自写 bootloader | 启动流程、镜像、版本锁定 | Baseline |
| [ADR-0003](0003-kernel-architecture.md) | 能力微内核 + 用户态服务；按里程碑逐步交付 | 全系统结构、TCB、里程碑 | Baseline |
| [ADR-0004](0004-language-and-toolchain.md) | Rust nightly（固定日期），M0 用内置 `x86_64-unknown-none`；WSL2/TCG 优先 | 内核/用户态语言、构建、CI | Baseline |
| [ADR-0005](0005-native-abi.md) | Hills 自有 ABI；ELF64 静态程序；不做 POSIX 兼容 | syscall、loader、用户态生态 | Baseline |
| [ADR-0006](0006-capability-and-resource-model.md) | 用 `Realm` 配额 + 内核分配器替代 Untyped/retype；最小能力对象集与初始 IPC 边界 | 对象、能力、IPC、配额 | Baseline |
| [ADR-0007](0007-storage-and-drivers.md) | initrd/ramfs → ext2 `/data`；现代 virtio-blk 用户态驱动；IOMMU 前驱动受信 | 存储、文件系统、驱动、DMA 安全 | Baseline |
| [ADR-0008](0008-scheduling-and-smp.md) | M2–M5 单核同优先级轮转；M6 先做 SMP 正确性，不预设优先级策略 | 调度、时间片、SMP | Baseline |

## 模板

```markdown
# ADR-XXXX · 标题

- **状态：** Baseline / Superseded
- **日期：** YYYY-MM-DD
- **相关：** ...

## 背景
要解决的问题、约束和已知证据。

## 决定
一句话决定 + 必要的边界。

## 备选方案与取舍
考虑过什么、为什么不选。

## 后果
接受的代价、风险、后续触发条件。

## 验证与复核
何时/如何证明这个决定仍然成立；什么条件下需要新 ADR。
```

## 变更规则

1. 重大决定先写 ADR（或同步修改现有 ADR 的 Status/Context），再改代码和设计文档。
2. ADR 只追加历史，不静默改写已接受结论；需要修改时新增 ADR 并链接取代关系。
3. ADR 不代替测试：每个决定在对应里程碑有可验证的检查点；未验证项要写明。
4. 涉及安全边界或 TCB 的修改，同时更新 [07 · 安全模型](../design/07-security-model.md) 与 `SECURITY.md`。
