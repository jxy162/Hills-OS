# ADR-0007 · 存储与驱动：initrd/ramfs → ext2 + 用户态 virtio-blk

- **状态：** Baseline（Phase 0 设计基线）
- **日期：** 2026-12-19
- **相关：** [06 · 文件系统与设备](../design/06-filesystems-and-devices.md) · [安全模型](../design/07-security-model.md) · [存储研究](../research/03-storage-filesystems-drivers.md)

## 背景

M4 需要一个可用的文件系统与用户态环境；M5 需要真实持久化与设备驱动。选项包括：在内存中先做 ramfs；持久化可用 FAT32（互操作好、权限弱）、ext2（结构简单、工具多、无日志）或自定义 FS（可围绕能力/崩溃一致性设计但开发量大）；驱动可以先用内核态简易驱动（快）或用户态 virtio（符合微内核目标、需要 MMIO/IRQ/DMA 能力）。当前以 QEMU/virtio 为验收环境，真实硬件支持延后。

## 决定

- **启动文件系统：** M4 用 **USTAR initrd → ramfs** 作为只读种子与可写内存根；不实现内核内文件系统，VFS 为用户态服务，文件句柄按客户端连接范围（badge）管理。
- **持久化：** M5 选择 **ext2**，挂载 `/data`；先只读后读写；支持受控子集（4 KiB 块为基线、普通文件/目录、直接+间接块；拒绝未知/不兼容 feature）；无 journaling、无校验和、先同步写入/clean 标记，异常断电不保证强一致。自定义 FS、ext4、FAT32 均不在 v0.x；FAT32 仅作为未来交换盘候选。
- **驱动：** M5 实现**用户态现代 virtio-blk-pci 驱动** + 块服务；内核不包含 virtio/ext2 逻辑。使用 split virtqueue（若 M5 实验有充分理由再改）、仅现代 PCI 接口；首版允许轮询，但里程碑内必须至少验证真实中断路径（`IrqHandler` + Notification），否则需变更 ADR 并明确记录。 
- **设备资源：** M3 为 console 引入最小 `IoRegion`（COM1 端口；通过内核受限端口读写）；M5 将 `IoRegion` 扩展到 MMIO，新增 `IrqHandler`；DMA 内存来自 Realm 的连续 `MemoryObject`，首版用驱动自有 bounce buffer，不 pin 任意客户端页。
- **DMA 隔离：** M5 在无 IOMMU 下把驱动作为受信组件；文档/威胁模型必须显著声明“DMA 可绕过 CPU 内存隔离”；M7 引入每设备 DMA domain / IOMMU 后再宣称 DMA 隔离。M5 接口为 IOVA 抽象留位。
- **PCI/资源：** M5 最小化：从 ACPI MCFG 得到 ECAM，枚举并匹配测试约定的 virtio-blk 设备；不实现通用 PCI/热插拔框架；`devmgr` 可先由 init 兼任。

## 备选方案与取舍

| 方案 | 优点 | 不选的原因 |
|---|---|---|
| 内核态驱动 + 内核 FS | 快速可用，简单 | 违背微内核边界；扩大 TCB；本项目要学习用户态服务/驱动 |
| FAT32 首先 | 外部工具/交换方便；结构相对简单 | 权限/链接弱；名字/碎片细节多；不够贴近 Unix 文件系统教学；ext2 的工具/资料足够 |
| 自研 CoW/日志 FS | 可定制、崩溃一致性好玩 | 与 virtio、VFS、用户态驱动叠加会超出 M5；首个持久化目标应可控 |
| ext2（选择） | 结构/文档/工具齐全；读写路径可教学；`e2fsck` 交叉验证 | 无 journal/校验和；写路径需严格限制；不能宣传掉电可靠 |
| M5 内核驱动 vs 用户态驱动 | 内核驱动更省 DMA/IRQ 能力设计 | 选择用户态驱动以验证微内核边界；接受 M5 DMA 受信缺口与复杂度 |
| M5 仅轮询 vs 中断 | 轮询简单、调试直接 | 只做轮询会让 `IrqHandler`/中断路径长期未验证；里程碑内需接入至少一个真实中断 |

## 后果

**接受：** M5 范围大（PCI/virtio/块服务/ext2/IRQ/DMA）；ext2 崩溃一致性与文件权限弱；单主体 VFS（能调用 VFS 的客户端可访问文件）；DMA 驱动在 IOMMU 前受信；M3 console 需要用端口能力过渡。

**获得：** 内核保持无 FS/驱动的边界；用户态可完成真实文件读写；用标准工具/镜像交叉验证；为 M7 IOMMU 预留接口。

**风险：** virtio 初始化/队列顺序、MMIO 缓存属性、DMA 地址/屏障、ext2 写坏、坏镜像解析、interrupt 共享。缓解：先只读、bounce buffer、有限特性子集、`e2fsck -fn` 测试、MMIO 包装与评审、M5 前专项 ADR/实验。

## 验证与复核

- M4：initrd→ramfs 读写、VFS 路径/句柄/缓冲负向测试；无内核文件系统调用。
- M5：QEMU 上用户态 virtio-blk 块读写；写文件→sync→重启→读回；`e2fsck -fn` 干净；坏镜像/不支持 feature 拒绝；中断路径测试；安全声明与测试矩阵更新。
- M5 前复核 ext2 特性子集、virtio split/中断选择与 DMA 接口；M7 前复核 IOMMU 范围。
