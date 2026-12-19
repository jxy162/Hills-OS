# ADR-0005 · Hills 自有 ABI；不做 POSIX 兼容

- **状态：** Baseline（Phase 0 设计基线）
- **日期：** 2026-12-19
- **相关：** [05 · 任务、IPC 与能力](../design/05-tasks-ipc-capabilities.md) · [01 · 愿景与范围](../design/01-vision-and-scope.md)

## 背景

POSIX/Linux ABI 拥有庞大生态，但把它作为首个 ABI 会把大量资源与设计精力拉向进程模型、文件描述符、信号、fork/exec、权限和兼容性细节，也会与能力模型冲突：POSIX 的名字空间/整数 fd 带有 ambient authority，很难直接映射“所有资源访问都经能力”的设计。Hills OS 的目标是学习 OS 核心机制并建设能力微内核，而非立刻运行现有软件。

## 决定

- 定义 **Hills 自有用户态 ABI**：少量系统调用 + 能力对象操作；不提供通用 `open/read/write/fork/exec` 等 POSIX 调用。
- 用户态可执行文件：**静态 ELF64**（`ET_EXEC`，x86-64，初始不处理动态链接/重定位/`PT_INTERP`）。首个用户态运行时为 Rust `hills-rt`，不提供完整 libc。
- 文件、控制台、进程管理等通过用户态服务协议（Endpoint + 能力）实现，不属于内核 ABI；协议单独版本化。
- ABI 在 M2 前完成第一版冻结并写入 `hills-abi`；M3 的 IPC 扩展使用版本化结构；破坏性改动升 ABI 版本并在文档中说明，不做无限向后兼容承诺。
- 以后可将 POSIX personality 作为用户态兼容层评估，但不在 v0.x/v1.0 承诺，也不让 POSIX 需求主导内核对象模型。

## 备选方案与取舍

| 方案 | 优点 | 不选的原因 |
|---|---|---|
| 以 POSIX/Linux 为 ABI | 可运行现有工具/程序，生态现成 | 与能力模型冲突；范围巨大；会过早陷入兼容性细节，偏离学习/微内核目标 |
| 先做最小 POSIX 子集 | 一些 shell/工具可移植 | 仍引入 fd/路径/进程组等语义；需要 libc；用户态服务协议可能变成第二套 ABI |
| 无 ABI/纯内核实验 | 简单 | 无法形成可复用的用户态与测试；能力模型难以验证 |
| 静态 ELF + 自有 ABI（选择） | 控制面小、边界清晰、适合能力语义；用户态可用 Rust | 不能直接运行既有程序；工具链/运行时需要自建（可用 `x86_64-unknown-none`/Rust 静态 ELF） |

## 后果

**接受：** 现有 Linux 工具和二进制不能直接用；需要自己写 init、console、VFS 客户端、shell、loader；用户态需要独立的 `hills-rt`；ABI 文档必须与代码同步。

**获得：** 对象/能力模型不被 POSIX 名字空间牵制；内核系统调用面小；用户态权限与内核机制更一致；教学重点集中。

**风险：** 用户态生态薄弱，测试工具需要自建；ABI 可能随 M3/M4 发现而调整（通过版本化控制）。如果未来要运行现有程序，需新增兼容层而非悄悄把 POSIX 引入内核。

## 验证与复核

- M2：`hills-abi`/`hills-rt` 有可编译、可测试的最小 ABI；初始槽位/BootInfo 版本校验生效。
- M3/M4：VFS/console 协议只使用 Endpoint/能力与共享内存，不依赖内核 `read/write`；M4 shell 能运行静态 ELF 用户程序。
- v1.0 前不引入 POSIX 兼容；若要引入，单独 ADR 评估范围及与能力模型的关系。
