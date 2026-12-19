# Hills OS 设计文档总览

> **状态：** Phase 0 设计基线 0.1 · 2026-12-19  
> **提醒：** 当前仓库处于 Phase 0，只有文档，没有实现代码或测试结果。文档描述的是目标设计、边界与验收计划。

## 阅读顺序

**新读者：** [01 · 愿景与范围](01-vision-and-scope.md) → [02 · 架构总览](02-architecture.md) → [09 · 路线图](09-roadmap.md) → [学习路径](../learning-path.md)。

**审阅者：** 先看 [07 · 安全模型](07-security-model.md) 与 [10 · 开放问题](10-open-questions.md)，再看 ADR 与各子系统文档。

## 文档地图

| 文档 | 内容 | 重点读者 |
|---|---|---|
| [01 · 愿景与范围](01-vision-and-scope.md) | 定位、目标 G1–G7、非目标、设计原则、版本成功标准 | 所有人 |
| [02 · 架构总览](02-architecture.md) | 系统地图、信任边界、内核对象、调度/启动/接口总览、代码结构、不变量 | 所有人 |
| [03 · 启动与平台](03-boot-and-platform.md) | x86-64/UEFI/Limine 启动流程、早期初始化、地址布局、分页、中断/syscall 入口 | 内核/平台开发 |
| [04 · 内存管理](04-memory-management.md) | 物理帧/内核堆、`MemoryObject`、页表与保护、共享/释放/撤销、DMA 预览 | 内核/内存 |
| [05 · 任务、IPC 与能力](05-tasks-ipc-capabilities.md) | Task/Thread、句柄与能力、Endpoint/Reply/Notification、syscall ABI 方向、启动能力 | 内核/IPC/用户态 |
| [06 · 文件系统与设备](06-filesystems-and-devices.md) | 用户态 VFS/ramfs/ext2、initrd、GPT/块服务、virtio-blk、DMA/IOMMU 边界、串口/IoRegion | 存储/驱动/服务 |
| [07 · 安全模型](07-security-model.md) | 保护/不保护清单、威胁分析、TCB、Rust `unsafe` 规则、分阶段加固 | 所有人（尤其审阅者） |
| [08 · 测试与运维](08-testing-and-operations.md) | 测试分层 L0–L3、QEMU 自动验收契约、调试、CI、可复现构建、发布流程 | 开发/CI |
| [09 · 路线图](09-roadmap.md) | M0–M7 目标/交付/验收/明确不做、风险登记、检查点 | 所有人 |
| [10 · 开放问题](10-open-questions.md) | P0–P3 待决事项、当前假设、如何关闭问题 | 所有人（尤其维护者） |

## 决策与证据

- [ADR 索引](../adr/README.md)：为什么做这些架构选择，考虑了哪些备选方案。
- [研究笔记总览](../research/README.md)：5 篇联网研究、主要证据、研究如何改变设计、局限。
- [参考资料](../references.md)：按主题精选来源。
- [学习路径](../learning-path.md)：资料顺序、练习与 M0–M7 映射。
- [项目根 README](../../README.md)：项目入口与当前状态。

## 状态标记约定

- **Phase 0 / 设计基线**：研究与设计已经写成；没有实现。
- **M0–M7**：计划中的里程碑；未完成前不在 README 中写成“已支持”。
- **事实 / 建议 / 未验证**：研究笔记用 `[F]`/`[R]`/`[U]` 或“事实/建议/未验证”标注；设计文档中的规范性内容是决策，不是已实现事实。
- **Baseline ADR**：Phase 0 采用的设计决定；实施前按 ADR 指定里程碑复核。重大变化需新 ADR。

## 文档维护规则

1. 设计文档与 ADR 冲突时：以更新的 ADR 为准，并在合并前同步设计文档。
2. 改动任何 ABI、安全边界、里程碑验收或已承诺行为：更新对应文档、ADR、测试矩阵与 README 状态；安全相关同步 `SECURITY.md`。
3. 研究结论过期或来源链接失效：更新 [研究笔记](../research/README.md) / [参考资料](../references.md)，不要静默改变设计依据。
4. 当前状态描述必须与实际一致：没有代码就不写“可运行”，没有测过就不写“已验证”。
5. 文档中的计划/命令名（如 `cargo xtask`、`HILLSOS:BOOT_OK`）是 M0 要落地的目标约定；M0 完成后回写实际用法。
