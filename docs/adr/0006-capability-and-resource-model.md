# ADR-0006 · 能力与资源模型：Realm + 内核分配器

- **状态：** Baseline（Phase 0 设计基线）
- **日期：** 2026-12-19
- **相关：** [02 · 架构总览](../design/02-architecture.md) · [04 · 内存管理](../design/04-memory-management.md) · [05 · 任务、IPC 与能力](../design/05-tasks-ipc-capabilities.md) · [内核研究](../research/02-kernel-architecture-ipc-scheduling.md)

## 背景

能力微内核要求：对象访问只通过不可伪造、可衰减、可转移的能力；内核不提供 ambient 的名字/句柄入口。seL4 用 Untyped 内存 + retype 把内核对象内存的管理交给用户态，获得强隔离/可预测性，但要求用户态分配器、多级 CSpace 与复杂启动样板。Hills OS 是教学/工程实践项目，优先可读、可测、能逐步实现；需要在“能力的严格性”与“工程门槛”之间取一个明确立场。

## 决定

1. **对象模型：** `Task`（保护域 = 地址空间 + CSpace + 配额 + 主 Thread）、内部 `Thread`（v0.x 每 Task 一个，不作为用户能力对象）、`MemoryObject`、`Endpoint`、`Reply`、`Notification`、`Realm`；M3 起 `IoRegion`（端口；M5 MMIO），M5 起 `IrqHandler`。地址空间和 CSpace 是 Task 的组成部分，不是单独暴露的能力对象。
2. **用 `Realm` 配额 + 内核帧分配器/内核堆替代 Untyped/retype：** `Realm` 是可按位衰减的工厂能力（创建 MemoryObject/Task/Endpoint/Notification/子 Realm）；内核负责实际分配与记账。用户不能直接管理任意物理帧。
3. **护栏：** 先检查配额后分配；失败可回滚；帧数、对象数、Task、CSpace 槽位、内核元数据都纳入预算；内核堆有硬上限并保留启动/紧急池；IPC 快路径/阻塞路径与清理路径不依赖可能失败的内存分配；每 Task CSpace 首版固定上限（如 256 槽，具体 ABI 固定），满则 `NoSlot`；句柄为**槽位 + 代际**的不透明 `u64`。
4. **权限按对象类型分命名空间：** Endpoint `SEND/RECV/GRANT`；Notification `SIGNAL/WAIT`；MemoryObject `MAP/WRITE/EXECUTE/GRANT`；Task `CONTROL/MAP/GRANT`；Realm 创建/派生权限；`Reply` 为一次性能力。`cap_mint` 只能保持/减少权限；仅 Endpoint/Notification 可从未带 badge 加一次 badge，不能重铸；请求扩权返回 `NoAccess`。`GRANT` 控制能否随 IPC 转移能力。
5. **撤销边界（M3）：** `cap_revoke` 删除派生后代，不删自身；M3 首次覆盖 Endpoint/Notification/Realm 等控制型对象并设数量/深度上限与最坏延迟测试；MemoryObject 撤销不追溯既有映射；Task 退出/Realm 回收兜底。首版不实现可撤销映射、派生森林的增量/分段撤销（除非测试证明必要）。
6. **IPC 初始形态：** 无缓冲 rendezvous Endpoint；一次性 Reply 能力；Notification 64 位信号字（单等待者）；每条消息最多 4 个 u64 内联 + 1 个能力；大块数据经 `MemoryObject` 共享；能力转移先全量校验、原子提交；不做缓冲 channel、持久 Reply、`SaveCaller`、超时、取消。
7. **服务装配：** M3–M4 不设独立名字服务，由 `init` 静态分发 Endpoint（最小权限）；`init` 启动服务后删除不再需要的能力；用户态 registry 以后按需引入并受能力约束。

## 备选方案与取舍

| 方案 | 优点 | 不选的原因 |
|---|---|---|
| seL4 完整模型（Untyped、多级 CNode、GrantReply、MCS、增量撤销） | 成熟、强隔离、有形式验证经验 | M2–M5 的实现/学习成本过高；与首个可运行系统目标不匹配 |
| 直接物理地址/内核分配无配额 | 最简单 | 无法防资源耗尽；违背最小权限；能力模型退化为标签 |
| 每任务多级 CSpace、Thread 作为能力 | 更灵活 | 早期没有需求；显著增加查找、撤销与 ABI 复杂度 |
| Realm + 内核分配器（选择） | 较易实现、可读、记账直观；保留能力边界 | 内核分配器/配额成为 TCB；需要认真做配额与失败回滚；不是形式验证级保证 |

## 后果

- **接受：** 内核分配器/配额 bug 可能影响全系统或造成 DoS；对象/引用计数/撤销实现复杂；首版 IPC 能力/消息上限可能不够用；服务发现靠静态装配，服务多时 `init` 变复杂。
- **获得：** 更短路径到可运行系统；统一的配额与失败语义；能力语义清晰；避免 CNode/Untyped 的启动样板。
- **升级触发：** M6+ 若出现真实多线程/优先级/实时需求，再以 ADR 评估 Thread 能力/Reply 对象/MCS；若撤销延迟或配额不够用，按测试结果调整上限或分段实现；若静态装配难维护，再评估用户态 registry。

## 验证与复核

- M2：对象创建/销毁/句柄代际/CSpace 满/权限检查；Realm 最小配额（至少帧、对象、Task、槽位）与 OOM 回滚。
- M3：`cap_revoke` 范围/上限/最坏延迟；IPC 失败语义（PeerGone、等待者退出、服务退出）；能力转移原子性；badge 不可重铸。
- M5：连续 DMA 内存对象与 Realm 配额；M6 需要重新审查所有单核/配额/锁假设。
- 任何改变对象/权限/撤销/IPC 边界的提案都需更新此 ADR 与 05 文档。
