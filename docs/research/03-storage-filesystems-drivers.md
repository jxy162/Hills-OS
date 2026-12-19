# 03 · 存储、文件系统与用户态驱动研究

> **研究日期：** 2026-12-19（以下链接均于该日访问）  
> **范围：** Hills OS（x86-64 / Rust / 能力微内核 / 用户态服务；q35 + OVMF + virtio）的存储栈边界、PCI 枚举、virtio-pci modern、virtio-blk、DMA/IOMMU、用户态驱动能力、块层与 VFS 协议草案、initrd/ramfs、ext2/FAT32/自定义 FS、崩溃一致性、缓存、fsck 与 QEMU 测试。  
> **资料状态：** 以官方规范与内核文档为主：OASIS Virtio 1.3（2023-10-06 CSD01；检索时另见 1.4 草案材料，未作依据）、UEFI 2.11 §5、Linux 文档 7.4.0-rc7、QEMU master 文档（页脚 11.2.50）、e2fsprogs 1.47.4、FAT32 规范 1.03、POSIX ustar、Limine trunk（Base Revision 6）。`wiki.osdev.org` 与 `uefi.org` 的页面在本环境返回 403：OSDev 通过 `web.archive.org` 快照阅读，UEFI 通过官方 GitHub 源码副本阅读；PCI-SIG 规范正文未直接取得（PCI 事实取自 OSDev 与 Linux PCI/ACPI 文档）；Linux 文档站没有 `driver-api/iommu.html`（404），IOMMU 依据为 VFIO、IOMMUFD、DMA-API 与 QEMU 文档。**当前主机没有 QEMU / e2fsprogs / rustc，本文没有执行任何镜像、mkfs 或启动命令**；命令均为文档推导的候选。  
> **标注：** `[事实]` 有来源；`[建议]` 是设计推论/推荐；`[未验证]` 需在固定版本实测；`[待裁决]` 需主代理或设计文档定稿。  
> **设计基线（并行文档，已对照）：** [02 架构](../design/02-architecture.md) · [03 启动](../design/03-boot-and-platform.md) · [04 内存](../design/04-memory-management.md) · [05 IPC/能力](../design/05-tasks-ipc-capabilities.md) · [06 文件系统与设备](../design/06-filesystems-and-devices.md) · [07 安全](../design/07-security-model.md) · [08 测试](../design/08-testing-and-operations.md)。与 06 的差异/缺口集中在 §13。

## 1. 结论（TL;DR）

1. **M4 的边界是“用户态 VFS + 内存树”，不是内核文件系统。** 内核只把 initrd 作为只读 `MemoryObject` 交给 `init`；`vfs` 解析归档并构建 ramfs，提供路径/句柄/挂载表。与 02 §3.3、03 §3.4、05 §6.3、06 §3–4 一致。`[建议]`
2. **M4 initrd 采用 USTAR（POSIX tar）**（06 §3.1 已选）：只启用 USTAR 基本格式，不支持 PAX/GNU 长名；构建期强制 USTAR 的 512 B 头、校验和、name 100 + prefix 155 字节（路径最多 256 字符）限制，禁止 `..`/绝对路径/设备节点。cpio newc 是合理的替代方案，但本文不推翻 06 的 USTAR 选择（见 §8）。`[事实]`+`[建议]`
3. **M5 持久化主选 ext2：先只读，再读写。** FAT32 只作未来交换盘，自研日志/CoW FS 留到 M6+ 单独立项。M5 的 ext2 是**纯 ext2**，4 KiB block 基线、revision 1、普通文件与目录；**无 journal、无校验和**；写路径按 06 §5.3 同步写入，不干净时只读/拒绝写并交给宿主机 `e2fsck`。`[建议]`
4. **块路径：** `devmgr` 通过 q35 的 ECAM 枚举 PCI，匹配 modern virtio-blk（Vendor `0x1AF4`，Device `0x1042`）；`hills-virtio-blk` 是独立用户态任务并暴露块服务；首版 split virtqueue、单队列、单请求、bounce buffer；只协商真正实现的 feature（`VERSION_1`、`RO`、`BLK_SIZE`、`FLUSH`），不协商 MQ/packed/indirect/event_idx/ACCESS_PLATFORM。`[建议]`
5. **没有 IOMMU 时，用户态驱动不是隔离边界。** 它拥有 DMA 能力，能编程设备访问任意客机物理地址；把 DMA 缓冲限制为“内核授予的连续 `MemoryObject`”只是 API/代码层面的约束，不是硬件强制。M5 必须把 `virtio-blk` 列为受信组件（06 §6.4、07 §5），M7 再引入 IOMMU。`[事实]`+`[建议]`
6. **VFS 协议：** 句柄是 VFS 签发的连接内不透明令牌（按客户端 Endpoint badge 识别，06 §4.1），不是内核能力、不跨任务传递；`read/write` 用显式 offset，批量数据走共享 `MemoryObject`；`readdir` 用不透明 cookie；`mount` 仅管理面（启动配置/`init`）；路径相对目录句柄解析，`..` 到根即停。`[建议]`
7. **崩溃一致性要写成契约而不是口号：** `FSYNC`/写穿成功 = 数据+元数据已写入且 `T_FLUSH` 成功；clean unmount 后 `e2fsck -fn` 应干净；异常掉电后 ext2 可损坏，M5 不自动恢复。QEMU 的 host cache 是第二层变量（默认 writeback，guest 必须 flush）。`[事实]`+`[建议]`

## 2. 存储栈分层与 Hills OS 边界

```text
shell / 用户程序
      │ VFS 协议（Endpoint + 内联 32B + MemoryObject 共享缓冲）
      ▼
vfs 服务（hills-vfs，用户态）
      ├─ 命名空间 / 挂载表 / 路径解析 / 文件句柄 / 连接与权限
      ├─ ramfs（M4 起，根文件系统）
      └─ ext2 后端（M5；先模块内边界，不单独起进程）
      │ 块协议（BlockHandle + LBA + MemoryObject）
      ▼
hills-virtio-blk（独立用户态任务；驱动 + 最小块服务）
      │ virtqueue / MMIO / IRQ / DMA
      ▼
QEMU virtio-blk-pci（q35）
```

| 层 | 所在 | 负责 | 不负责 |
|---|---|---|---|
| `vfs` + 后端 | `hills-vfs`（用户态） | 路径、挂载、句柄、ramfs、ext2 结构 | PCI、virtio、DMA、扇区 |
| 块服务 | `hills-virtio-blk` 任务内（M5 不另拆） | 块设备语义：LBA 范围、read/write/flush、GPT 分区过滤 | 文件名、inode、目录、日志 |
| virtio-blk 驱动 | 同上（用户态） | PCI 能力发现、feature 协商、virtqueue、DMA、IRQ | GPT、ext2、缓存策略 |
| `devmgr` | 用户态（M5 最小） | PCI ECAM 枚举、virtio 匹配、把资源能力交给驱动 | 数据路径、文件系统 |
| 内核 | Ring 0 | 能力、IPC、内存；`IoRegion`、`IrqHandler`、`Notification`；ACPI MCFG→ECAM | VFS、文件系统、块层、驱动逻辑 |
| `init` | 用户态根任务 | 启动策略；转交 initrd 与各服务端点/资源能力 | 数据路径 |

- `[事实]` 02 §3.3 把 VFS、ramfs、ext2、通用驱动、块层都放在内核之外；03 §3.4 的内核只做 `init` 的 bootstrap ELF 装载并转交 initrd；05 §4.2（Phase 0 基线，经研究后收窄）采用 4×u64（32 B）内联、最多 1 个能力槽，大块数据用 `MemoryObject`。因此本文协议都是 `hills-proto` 的**用户态约定**，不是 syscall ABI，内核不解释 payload。
- `[建议]` 边界按“协议 + 能力”划，不按进程数划：M5 的 `virtio-blk` 与块服务可以同任务；`ramfs` 与 `ext2` 后端在 `hills-vfs` 内；`init` 只在启动时授权。06 §2 已允许这种组织；进程拆分不阻塞 M5。
- `[建议]` M5 把 ext2 分区挂在 `/data`，根仍是 ramfs；不做 pivot_root，也不从 ext2 启动用户态（06 §3.2、§5.3）。
- `[事实]` 01 G5 要求“块服务、GPT 分区与 ext2 文件系统服务对接 VFS”，但 06 没有展开 GPT 的解析归属；本文建议放在块服务内（§7.1），作为 06 的补充点（§13）。

## 3. PCI 枚举与 virtio-pci（modern）发现

- `[事实]` x86-64 的 PCI 配置空间可经传统机制 #1（I/O 端口 `0xCF8/0xCFC`，256 B/function，32-bit 对齐访问）或 PCIe ECAM（MMIO，基址由 ACPI `MCFG` 或 `_CBA` 给出）访问；OS 通过配置空间读写发现设备、识别并确定 BAR。空槽读回 Vendor ID `0xFFFF`；多功能设备由 Header Type bit 7 标志；PCI-to-PCI bridge 需按 secondary bus 递归扫描。来源：[OSDev PCI 存档](https://web.archive.org/web/2024id_/https://wiki.osdev.org/PCI)、[Linux ACPI PCI host bridges](https://docs.kernel.org/PCI/acpi-info.html)。
- `[建议]` **M5 只走 ECAM**（06 §6.1；03 §3.2 已把 MCFG 列入 M5）：内核解析 ACPI MCFG，派生 ECAM `IoRegion` 给 `devmgr`；不做完整 AML 解释器，不实现 `0xCF8/0xCFC` 路径。`devmgr` 按 MCFG 条目给出的 ECAM 范围枚举 bus/device/function，bridge 递归；**不要写死 BDF 或 BAR 编号**（加一个 QEMU 设备就会变）。`[未验证]` q35+OVMF 的 MCFG 表内容与 ECAM 范围。
- `[事实]` virtio PCI：Vendor ID `0x1AF4`；modern Device ID = `0x1040 + Virtio Device ID`（`0x1040..0x107F`）；virtio-blk 的 Virtio Device ID 为 2 ⇒ modern `0x1042`，transitional block 为 `0x1001`。规范要求驱动匹配 modern ID，也提到 transitional ID；非 transitional 驱动若只找到 legacy 接口应优雅失败。来源：[VIRTIO 1.3 §4.1.2、§5.2.1](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)。
- `[建议]` Hills 只实现 modern：匹配 `0x1AF4:0x1042`；若识别到 `0x1001`（或匹配到但没有 virtio vendor capabilities），记录 “legacy virtio unsupported” 并跳过/失败，不写 legacy I/O BAR、旧 layout 或 transitional 路径（06 §6.1）。
- `[事实]` modern 结构的位置来自 PCI capability list 的 Vendor-Specific Capability（`cap_vndr=0x09`）：`cfg_type` 1=COMMON、2=NOTIFY、3=ISR、4=DEVICE、5=PCI_CFG（8=SHARED_MEMORY、9=VENDOR 本阶段不用）；每个 capability 给出 `bar/offset/length`；NOTIFY 额外带 `notify_off_multiplier`，队列通知地址 = `cap.offset + queue_notify_off * notify_off_multiplier`。同一类型有多个时按规范取第一个可支持的；不得假设 BAR 编号或固定偏移。`[未验证]` QEMU 固定版本的具体 cap 布局。来源：[VIRTIO 1.3 §4.1.4](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)。
- `[建议]` 依赖 OVMF 完成 BAR 分配：`devmgr` 读取（并校验非零/范围）BAR 值，把所需窗口交给内核派生 `IoRegion`；M5 **不做** BAR sizing/重分配（OSDev 的“写全 1 探测大小”是重新分配时的手段）。Linux PCI 文档提醒不要把 config 中的 BAR 原值直接当 CPU 可访问地址，要经资源层映射。
- `[建议]` 初始化设备：置 PCI Command 的 Memory Space 与 Bus Master（Linux PCI 文档的 `pci_set_master()` 即设 bus master 位；具体位号以 PCI 规范/OSDev 表为准），然后执行 virtio 初始化顺序：`device_status=0` 复位并读回 0 → `ACKNOWLEDGE` → `DRIVER` → 读 `device_feature`、写 `driver_feature` 子集（`device_feature_select`/`driver_feature_select`：0 选 bits 0–31，1 选 32–63）→ `FEATURES_OK` 并**读回确认** → 配置队列 → `DRIVER_OK`；`DRIVER_OK` 之前不得通知。来源：[VIRTIO 1.3 §3.1.1](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)、[Linux PCI driver guide](https://docs.kernel.org/PCI/pci.html)。
- `[建议]` MMIO 必须按字段宽度做 volatile、对齐访问（8/16/32-bit；64-bit 可拆两个 32-bit），不能当普通内存整体拷贝；多字段 device config 读取用 `config_generation` 前后比对。来源：[VIRTIO 1.3 §2.5.1、§4.1.3.1、§4.1.4.3](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)。
- `[事实]` MSI-X 与 INTx 两条路径：MSI-X 启用时用 `queue_msix_vector`/`config_msix_vector`（`0xffff` = NO_VECTOR），ISR 不使用；MSI-X 禁用时设备置 ISR 位并触发 INTx，驱动读 ISR 状态（读后清零）：bit0 = 队列进展，bit1 = 配置变化。规范要求驱动处理“同一中断同时表示配置变化和队列进展”，以及 spurious interrupt。`[未验证]` M5 选 MSI-X 还是 INTx：需在固定 QEMU 版本确认设备向量数与内核路由难度；06 §6.3 允许先轮询、再中断，但验收至少要有一次真实中断完成的块请求。

## 4. virtio-blk：队列、描述符、通知与完成

- `[事实]` split virtqueue 为三部分，**每部分各自物理连续**：Descriptor Table（16 B/项，16 对齐）、Available Ring（`6 + 2*Q` B，2 对齐）、Used Ring（`6 + 8*Q` B，4 对齐）；Queue Size 为 2 的幂，最大 32768（split）。描述符 `{addr, len, flags, next}`，`NEXT=1`、`WRITE=2`（设备可写）、`INDIRECT=4`；**设备可读描述符必须排在设备可写描述符之前**；间接描述符仅在协商 `VIRTIO_F_INDIRECT_DESC` 后使用。M5 用 split：Queue Size 取 16（可调小 device 报告的 `queue_size`）；**不**协商 packed、indirect、event_idx。来源：[VIRTIO 1.3 §2.7、§2.7.4.2、§2.7.5](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)。
- `[事实]` 队列配置：`queue_select` 选队列 → 读 `queue_size`（0 表示不存在；可改小为 2 的幂）→ 分配后写 `queue_desc`、`queue_driver`、`queue_device` 三个 64-bit 地址 → 若 MSI-X 启用则写 `queue_msix_vector` 并读回校验 → 写 `queue_enable=1`。来源：[VIRTIO 1.3 §4.1.4.3、§4.1.5.1.3](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)。
- `[事实]` 提交顺序：填描述符链 → 把 head 写入 `avail.ring[avail.idx % Q]` → 合适的内存屏障 → `avail.idx += n` → 屏障 → 若未抑制则通知。未协商 `NOTIFICATION_DATA` 时通知是 **16-bit** 写（不协商 `NOTIF_CONFIG_DATA` 时写队列索引）；我们首版两种都不协商。Used ring 每项 `{id, len}`：`id` 是链 head，`len` 是设备写入字节数；驱动不得假设 `len` 之后的数据有效；要处理“处理 used ring 时漏通知”的竞态与 spurious interrupt。M5 暂不用事件抑制（`avail.flags=0`），保留中断，简单优先。来源：§2.7.13–2.7.14、§4.1.5.2。
- `[事实]` virtio-blk：Virtio Device ID 2，requestq 为 0..N−1；未协商 `MQ` 时 N=1。`capacity` 恒在（512 B 扇区）；`blk_size` 只是最佳 I/O 粒度，不改变协议单位；`size_max`/`seg_max`/`topology` 等字段由对应 feature 决定是否存在，读前必须确认 feature。Feature 位：`RO=5`、`BLK_SIZE=6`、`FLUSH=9`、`CONFIG_WCE=11`、`MQ=12`、`DISCARD=13`、`WRITE_ZEROES=14`、`ZONED=17` 等。来源：[VIRTIO 1.3 §5.2.3–5.2.5](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)。
- `[事实]` 请求结构（非 zoned）：`{type:u32, reserved:u32, sector:u64, data[], status:u8}`；`IN=0`、`OUT=1`、`FLUSH=4`；status：`OK=0`、`IOERR=1`、`UNSUPP=2`；`sector` 以 512 B 为单位；读 data 设备可写、写 data 设备可读、status 恒设备可写。`FLUSH` 无 data。来源：[VIRTIO 1.3 §5.2.6](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)。
- `[建议]` M5 只协商 `VIRTIO_F_VERSION_1` 以及设备提供且我们实现的 `VIRTIO_BLK_F_RO`、`BLK_SIZE`、`FLUSH`（可含 `CONFIG_WCE` 只读用途）；不协商 `MQ`、`DISCARD`、`WRITE_ZEROES`、`ZONED`、`SECURE_ERASE`、`ACCESS_PLATFORM`、`NOTIFICATION_DATA`。一次只发 1 个请求（深度 1），单请求数据 ≤ 64 KiB、一个数据描述符（bounce buffer 连续）；完成由 IRQ 唤醒后扫 used ring；`IOERR/UNSUPP` 映射到块错误并让文件系统转只读/失败。队列深度与上限是 M5 常量，压测后再调。`[未验证]` 固定 QEMU 版本是否提供 `FLUSH`、`blk_size` 值。
- `[事实]` 缓存与 flush：规范把 `FLUSH` 列为 feature bit 9；若既未协商 `CONFIG_WCE` 也未协商 `FLUSH`，驱动可推断 writethrough；若只协商 `FLUSH`，应假定 writeback。QEMU 文档明确：默认 host cache 为 `writeback`，guest 若需持久性必须正确 flush，否则 host 崩溃/掉电可能损坏镜像。故 M5 的 `FSYNC` 必须走完：**写数据/元数据 → `blk.FLUSH` → `T_FLUSH` → 检查 status**；没有 `FLUSH` 的盘不得声称 `fsync` 持久。来源：[VIRTIO 1.3 §5.2.5.1](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)、[QEMU User Documentation](https://www.qemu.org/docs/master/system/qemu-manpage.html)。

## 5. DMA、pin/映射与 IOMMU：必须说明的隔离缺口

- `[事实]` Linux DMA-API 把 DMA 地址 `dma_addr_t` 与 CPU 物理地址分开：有 IOMMU 时 `dma_addr_t` 可能是 IOVA，驱动不能直接当物理地址；`dma_alloc_coherent()` 返回 CPU 虚拟地址 + DMA handle 的共享控制内存；流式 DMA 用 `dma_map_single()/dma_map_sg()`，并在交还设备前后 `dma_sync_*`；`dma_map_sg` 可合并段，映射可能失败（single/page 用 `dma_mapping_error()` 检查，sg 返回 0）；DMA mask 限制设备可寻址范围，IOMMU 或 SWIOTLB bounce buffer 可帮助不满足约束的缓冲区。来源：[Linux DMA-API](https://docs.kernel.org/core-api/dma-api.html)。
- `[事实]` IOMMUFD 的 IOAS 管理 IOVA→内存映射并 pin 用户页；设备只看到 IOVA。VFIO 文档指出：**DMA 是用户态驱动安全中最关键的部分**，VFIO 在 IOMMU 保护下才允许“安全、非特权”的用户态驱动；它还有 `noiommu` 不安全模式（没有物理 IOMMU 保护）。来源：[IOMMUFD](https://docs.kernel.org/userspace-api/iommufd.html)、[VFIO](https://docs.kernel.org/driver-api/vfio.html)。
- `[建议]` **从第一天把“设备看到的地址”抽象成 `DmaAddr`**，协议/API 不写死物理地址：M5 无 IOMMU 时它等于 PA；M7 有 IOMMU 时它是 IOVA，队列布局与上层接口不变。`queue_desc/queue_driver/queue_device` 和描述符 `addr` 都使用这个类型。
- `[建议]` **M5 不 pin 任意用户页**：按 04 §6 与 06 §6.1/6.4，内核在 Realm 配额内分配物理连续的 `MemoryObject`（“连续分配”标志），驱动取得它的 `DmaAddr`；队列 ring 与 bounce buffer 都放这里。块服务把客户端 `MemoryObject` 的数据 copy 进/出 bounce buffer，驱动只对 DMA 区做 DMA。代价是每次 I/O 多一次拷贝，换来不用在 M5 做 pin、scatter-gather、复杂映射。后续零拷贝/IOMMU 映射留到 M6+。
- `[建议]` **释放顺序**：必须先停止设备 DMA（复位设备、清 bus master、丢弃/等待在途请求、确认队列静止），再释放 DMA 内存；驱动任务崩溃时，内核/`devmgr` 先复位并隔离设备，再回收其 DMA 区。Linux PCI 文档强调“先停 DMA 再释放控制数据”，否则可能内存损坏/挂死。来源：[Linux PCI driver guide §1.5.3](https://docs.kernel.org/PCI/pci.html)。
- `[事实]` OASIS 规范：`VIRTIO_F_ACCESS_PLATFORM`（bit 33）表示设备访问内存受限/被翻译（如 IOMMU）；若提供该位，driver SHOULD 接受，并必须配置 IOMMU 或禁用 IOMMU；若未提供，driver 必须只传物理地址。M5 没有 IOMMU 驱动，故**不协商**该位；若固定 QEMU 配置提供它，M5 驱动应明确报不支持并优雅失败，而不是假装已翻译。来源：[VIRTIO 1.3 §6.1](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html)。
- `[建议]` **为什么“给驱动一个 DMA 池能力”在无 IOMMU 时不构成隔离**：设备执行 DMA 用的是描述符里的地址；谁拥有队列和 MMIO，谁就能让设备访问该地址。内核在首次检查后驱动仍可改写描述符（TOCTOU），逐次校验不能把恶意/有 bug 的驱动变成安全边界；即使不恶意，一个错误地址也会写坏内核或其他任务内存。因此 M5 的 `hills-virtio-blk` 必须被列为 **TCB/受信组件**（01 §9、02 §3.1、04 §6、06 §6.4、07 §5 一致），不能宣传为“被能力隔离的普通驱动”。只有 IOMMU（内核拥有 I/O 页表，把 pin 住的页映射成 IOVA；未映射访问 fault）才把“设备可访问的物理页集合”变成硬件强制边界；且 IOMMU 隔离还依赖 IOMMU group 与 PCIe/ACS 拓扑，不是打开 IOMMU 就万事大吉（VFIO 文档）。M5 不实现 IOMMU；M6/M7 作为独立加固里程碑评估（04 §6 列在 M7）。
- `[事实]` QEMU 仿真选项：`-device intel-iommu` 仅 `-machine q35`；`-device virtio-iommu-pci` 支持 q35 (x86_64) 与 ARM `virt`；`-device amd-iommu` 仅 q35。`intel-iommu` 的 `intremap`/`caching-mode`/`aw-bits` 等见 QEMU 手册。06 §6.4 写的是 M7 Intel VT-d/AMD-Vi；QEMU 还提供 virtio-iommu，M6/M7 评估时可一并比较（`virtio-iommu` 见 Virtio 1.3 §5.13）。`[未验证]` vIOMMU 与 virtio-blk 的拓扑、`ACCESS_PLATFORM` 提供情况与性能。

## 6. 用户态驱动如何获得 MMIO、端口、IRQ 与 DMA 能力

| 资源 | 驱动/服务得到 | 内核与 `devmgr` 做什么 | M5 不做什么 |
|---|---|---|---|
| MMIO BAR | 每个必要 BAR 窗口一个 `IoRegion`（`MAP/READ/WRITE`），映射进驱动地址空间，UC/WC 按设备要求且 NX | 内核按 `devmgr` 给出的 BAR 范围派生 `IoRegion`，核对页对齐/范围；映射不经 HHDM | 不把全部 ECAM/全部 MMIO 给普通驱动；不开放任意物理地址映射 |
| PCI 配置/ECAM | 仅 `devmgr` 得到 ECAM `IoRegion`（或等价 `PciBus` 能力） | 内核解析 MCFG 的 ECAM 基址并授予；03 §3.2 已将 MCFG 列在 M5 | 不实现完整 AML；首版不让每个驱动直接扫 ECAM |
| IRQ | `IrqHandler`（`WAIT/GRANT`）+ `Notification`；`bind_notification`（接口 M5 冻结） | 内核分配/编程 MSI-X 向量或启用 INTx、配置路由；顶半部确认/EOI 后 signal；解绑与 EOI 语义按 05 | 最小实现可每设备只用 1 个队列中断；不承诺通用中断共享 |
| DMA | 连续 `MemoryObject`（受 Realm 配额约束）→ 取得 `DmaAddr`；队列与 bounce buffer 都在其中 | 内核分配连续物理页、映射给驱动；无 IOMMU 返回 PA，有 IOMMU 返回 IOVA；回收前停 DMA | 不 pin 任意用户页；不做 per-buffer IOMMU 映射；无 IOMMU 时不声称限制 DMA |
| 端口 I/O | 不授予 | virtio 只用 MMIO；若未来要 PIO，`IoRegion` 用 IOPL/IO bitmap 实现 | 不把 `in/out` 直接给 Ring 3 |
| 设备绑定 | `devmgr` 匹配后把具体设备资源能力转交 `hills-virtio-blk` | 内核校验能力来源；资源由 `init`/`devmgr` 从平台能力派生 | 不做热插拔、SR-IOV、通用驱动框架 |

- `[事实]` 常规 PCI 驱动起手需要：启用设备、请求 MMIO/IOP、设 DMA mask、分配 coherent 控制内存、注册 IRQ，再开 DMA；`pci_set_master()` 设置 bus-master 位。`IoRegion` 映射与 `IrqHandler` 绑定细节在 05 §6.2 仍只给了语义（“具体接口 M5 固定”）。`[待裁决]` `devmgr` 的 ECAM 能力形状、MSI-X 表项由谁写、驱动如何申请 BAR `IoRegion`。
- `[建议]` M5 的 `virtio-blk` 只拿：若干 BAR `IoRegion`、一个 `IrqHandler`+`Notification`、一个连续 DMA `MemoryObject`、块服务 Endpoint。它**不**拿 VFS 端点、其他设备 MMIO、ECAM 或任意物理地址映射。`devmgr` 的 ECAM 能力在 M5 是必要的“受信但最小”权限；M6+ 可把配置空间读写/BAR 申请收进内核 `PciDevice` 对象，`devmgr` 只拿资源句柄（不阻塞 M5）。
- `[建议]` 在 05 的 `MemoryObject` 权限表（当前 `MAP/WRITE/EXECUTE/GRANT`）之外，需要一个受控的“取得 DMA 地址”路径：或给 `MemoryObject` 增加 `CONTIGUOUS/DMA` 标志与仅受信服务可调的操作，或派生独立的 `DmaMapping` 能力。**不要让普通 `MemoryObject` 能力默认能查询物理/DMA 地址**；具体 ABI 需在 M5 设计时冻结（§13）。

## 7. 块层与 VFS 协议草案（`hills-proto` v0，概念草案）

通用约束（05 §4.2、06 §4.2）：内联 32 B + 最多 1 个能力槽；大块数据/变长字符串用 `MemoryObject` + `(offset,len)`；服务端在入口复制或映射后使用；`magic/version` 握手，未知 opcode 返回 `Unsupported`。以下用概念字段，**不冻结字节布局**；最终编码由 `hills-proto` 在 M4 实现前定稿。

### 7.1 块协议（`BlockHandle` 由块服务签发，按连接隔离）

| 操作 | 参数 | 返回 | 语义 |
|---|---|---|---|
| `INFO(h)` | `BlockHandle` | `{sector_size=512, capacity_sectors, read_only, flush_supported, max_xfer_bytes, kind: whole 或 partition, part_index}` | 只读；M5 固定 512 B LBA（与 virtio-blk 协议单位一致） |
| `READ(h,lba,count,buf)` | `lba:u64, count:u32, buf: BufferRef` | 读取字节数 | `count*512` 必须等于 `buf.len`；越界 `OutOfRange`；缓冲为共享 `MemoryObject` |
| `WRITE(h,lba,count,buf)` | 同上 | 写入字节数 | 只读设备返回 `ReadOnly`；写后需 `FLUSH` 才持久 |
| `FLUSH(h)` | — | `()` | 仅 `flush_supported` 时有效；失败必须上报，不能吞掉 |

- `BufferRef = {MemoryObject cap, offset:u32, len:u32}`；M5 单请求 ≤64 KiB、每 handle 串行 1 个 in-flight 请求；写需 `FLUSH` 成功才声称持久。
- `[建议]` **GPT 解析归属**：放块服务（驱动只认 LBA 0..capacity−1；ext2 只见分区 `BlockHandle`）或 VFS 存储模块；本文推荐块服务。整盘 attach 时读 LBA1 主 GPT 头，校验签名、header CRC32、entry array CRC32（UEFI §5），按 `NumberOfPartitionEntries × SizeOfPartitionEntry` 读条目，为每个非空分区生成 `BlockHandle{lba_start,lba_count}`；无 GPT 时只暴露 whole 盘。M5 只信主 GPT，校验失败拒绝分区/挂载，不自动修复；类型 GUID 不作必需条件（可按分区序号选择）。`[未验证]` 分区编号到挂载点的映射由启动配置给出。
- `[事实]` UEFI GPT：LBA0 为 protective MBR，LBA1 为主头，末 LBA 为备份头；分区项大小 `128×2^n`；全零 entry 未使用；主、备份各自带 CRC。来源：[UEFI 2.11 §5](https://uefi.org/specs/UEFI/2.11/05_GUID_Partition_Table_Format.html)。
- 错误：`BadHandle/InvalidArgument/OutOfRange/ReadOnly/NotSupported/IoError`。`IOERR→IoError`、`UNSUPP→NotSupported`；驱动内部超时/无完成时复位设备并使在途请求失败（内核无超时；协议失败边界见 §12、06 §6.3）。

### 7.2 VFS 协议（句柄、操作、挂载、路径）

**句柄模型**（对齐 06 §4.1）：`FileHandle/DirHandle` 是 VFS 在连接建立后签发的**不透明 `u64`**，属于该客户端连接（按 Endpoint badge/连接身份识别），带类型与代际；`0` 无效。**不是内核能力**，不适用 05 §3.4；客户端不能伪造，跨连接不能使用，报 `BadHandle`。`READ/WRITE` 用显式 `offset`（无共享游标；客户端库可自维护）；句柄引用计数由 VFS 维护。v0.x **不做跨任务句柄传递**（pass-file 留待后续）；任务用父任务给的 root/cwd 句柄自行 `OPEN_AT`。

| 操作 | 请求（内联字段 + `BytesRef`/`BufferRef`） | 返回 | 说明 |
|---|---|---|---|
| `OPEN_AT` | `dir_h, flags, mode, path: BytesRef` | `file_h` | 相对目录句柄；flags：`READ/WRITE/CREATE/TRUNC/EXCL/DIRECTORY` |
| `READ` | `file_h, offset:u64, buf:BufferRef` | `n:u32` | 到 EOF 可短读；数据经共享 `MemoryObject` 返回 |
| `WRITE` | `file_h, offset:u64, buf:BufferRef, sync:bool` | `n:u32` | 可扩展文件；`sync=true` 等价 `FSYNC` 语义；不保证持久直到 flush 成功 |
| `STAT` | `h`（文件或目录） | `Stat` | `ino,size,kind,mode,uid,gid,mtime,nlink`；ramfs 未用字段填 0（06 §4.2 允许时间占位） |
| `READDIR` | `dir_h, cookie:u64, buf:BufferRef` | `{next_cookie, len, eof}` | 打包返回 `{ino,kind,name_len,name[]}`；cookie 不透明，`0` 开始；不返回 `.`/`..`（客户端合成） |
| `FSYNC` | `h, flags` | `()` | 文件或目录：写数据/元数据，再 `blk.FLUSH`；错误必须返回 |
| `MKDIR_AT` | `dir_h, mode, path` | `()` | ramfs 与 ext2 后端分别实现 |
| `UNLINK_AT` | `dir_h, path, flags` | `()` | 文件或空目录；M5 若仍有打开句柄可返回 `Busy`（简化，后评估） |
| `RENAME_AT` | `old_dir, old_path, new_dir, new_path` | `()` | 建议项（06 §4.2 未列）；M5 只同一挂载内、不跨 FS |
| `CLOSE` | `h` | `()` | 释放 VFS 引用与资源 |
| `MOUNT` / `UMOUNT` | `target_dir_h, blk_h, fs_type, flags` / `target_dir_h` | `()` | 仅管理面（`init`/启动配置）；`blk_h` 由 VFS 的块服务连接取得；M5 只 ext2、挂载点须为空目录；umount 先 flush 并确认无打开句柄 |

**路径解析（VFS 内）**：路径是不透明字节串（不含 NUL，`/` 分隔，建议 UTF-8）；只相对 `dir_h` 解析，**没有全局 cwd/绝对路径**——进程的 root/cwd 就是它持有的目录句柄。逐组件 lookup；处理 `.`/`..`，`..` 到根停在根（目录句柄即权限范围，06 §4.1）；M4/M5 不支持 symlink、硬链接、设备节点（06 §5.2）；单组件 ≤255 B、总路径 ≤4096 B，越界/非法组件报 `InvalidName/TooLong`。解析前把路径从共享缓冲**复制**进服务端内存（防 TOCTOU）。每组件查挂载表，命中挂载点则切到对应 FS 根；`..` 离开挂载根回到挂载点父目录。`/data` 示例：`init` 把 ext2 分区 `blk_h` 挂到 root 下 `data` 目录。
**`[已采纳]` 路径预算：** 06 §4.2 已明确“短路径内联，超预算路径经 `BytesRef`（`MemoryObject`）传递”；总路径上限 4096 B、单组件 ≤255 B，阈值在 `hills-proto` 冻结时写清（基线：不保证超过内联预算的路径可内联）。
**错误**：`BadHandle, StaleHandle, NotFound, AlreadyExists, NotDir, IsDir, NotEmpty, PermissionDenied, InvalidName, TooLong, NoSpace, IoError, ReadOnly, Busy, NotSupported, NoMemory`（最终编码由 `hills-abi` 冻结）。
**并发与串行化**：M4 可每连接同步处理一个请求；M5 块读可阻塞，VFS 至少应让独立 worker 线程处理轮询/完成，避免卡住其他客户端；每个请求的元数据修改由 FS 后端单写者串行；不支持并发写同一文件的一致性保证（06 §4.2）。`[建议]` 首版不要 async runtime；若多请求并发成为瓶颈，参考 [Rust OSDev 的 Async/Await 教程](https://os.phil-opp.com/) 的 executor 思路再引入。

## 8. 初始 ramfs / initrd：Limine modules 与归档格式

- `[事实]` Limine 协议（trunk，Base Revision 6）：Module 请求返回 `limine_module_response {revision, module_count, modules: limine_file**}`；`limine_file` 含 `address`（≥4 KiB 对齐）、`size`、`path`、`string`、`media_type` 等；指向文件的指针已加 HHDM 偏移；模块独占其覆盖的每个 4 KiB 块。`LIMINE_MEMMAP_EXECUTABLE_AND_MODULES` 仅作示意，**不能**用来定位模块，必须用 Module feature；没有模块时可能没有响应；`LIMINE_INTERNAL_MODULE_COMPRESSED` 只对内部模块且 response revision ≥2 生效，外部模块压缩行为未确认。来源：[Limine PROTOCOL](https://raw.githubusercontent.com/Limine-Bootloader/limine-protocol/trunk/PROTOCOL.md)。
- `[建议]` M4 方案：`init` ELF 与 initrd 各自是 Limine module；内核按 `path`/`string` 识别，校验 `address+size` 不溢出，把 initrd 复制/固定为只读 `MemoryObject` 交给 `init`（03 §3.4、05 §6.3）；内核**不解析归档**。`init` 启动 `vfs`，把该只读对象转交；`vfs` 解析 USTAR 并把目录/文件导入 ramfs。
- `[事实]` USTAR（POSIX `pax` 的 ustar interchange format）：512 B 逻辑记录；`name` 100 B + `prefix` 155 B 拼成路径，最多 256 字符；`chksum` 为头记录所有字节的无符号和（计算时 chksum 字段视作空格）；`magic="ustar\0"`、`version="00"`；末尾两个全零 512 B 记录表示结束；`typeflag` 0/`\0`=普通文件、5=目录、2=符号链接等。`[建议]` 只接受 USTAR 基本格式（普通文件、目录）；不启用 PAX/GNU 长名/稀疏扩展，不跟随 `typeflag=2`；拒绝绝对路径、`..` 组件、重复/非法路径、越界 `size`、目录项顺序错误；构建期由 `xtask` 校验并记录清单与 SHA-256。来源：[POSIX pax (Issue 7, 2018)](https://pubs.opengroup.org/onlinepubs/9699919799.2018edition/utilities/pax.html)。
- `[建议]` **为什么接受 06 的 USTAR 选择**：格式标准、WSL/Linux/Windows 的 tar 工具可人工检查，生成简单，够 M4 使用；代价是 256 字符路径上限与需要自己正确实现 checksum/八进制字段/512 对齐（易测）。cpio（newc）是 Linux initramfs 的选择，其文档明确说 cpio 对内核实现更简单（Linux 选择它而非 tar）——如果 USTAR 的边界妨碍 M4，可改用 `newc`，但**不要**同时支持两套；当前设计基线是 USTAR。来源：[Linux ramfs/rootfs/initramfs](https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html)。
- `[建议]` ramfs：VFS 内的内存树（`Node {kind, mode, size, data: MemoryObject/堆缓冲, children}`）；支持 create/read/write/truncate/mkdir/unlink/rename/readdir；从 initrd 导入初始文件后仍可写（不回写 initrd）；不实现页缓存/swap/tmpfs 配额，但要有服务内内存上限，写满返回错误（06 §4.3）。重启即丢是预期行为。
- `[未验证]` Limine 模块响应/`module_count` 边界、无 module 时的 null、`LIMINE_INTERNAL_MODULE_COMPRESSED` 与外部模块压缩、模块内存类型；以及 USTAR packer 的具体实现（Linux tar / Python tarfile / 自写）与其对长路径的拒绝行为。

## 9. ext2 vs FAT32 vs 自定义文件系统

| 维度 | ext2 | FAT32 | 自定义（log/CoW） |
|---|---|---|---|
| 磁盘结构 | 固定：block groups、位图、inode table、12 直接 + 1/2/3 级间接块；目录即文件 | BPB、两份 FAT、cluster chain、目录项（8.3 + UTF-16 LFN 槽）、FSInfo、备份 boot sector | 自定义；可做 WAL/CoW B-tree 或 log-structured，但设计与验证成本高 |
| POSIX 元数据/权限 | 原生 uid/gid/mode、链接；与 Unix VFS 模型对齐 | 无 uid/gid；Linux vfat 用挂载参数 `uid/gid/umask` 合成；长名 UTF-16LE，8.3 别名 | 由设计决定，需自建权限/能力映射 |
| 崩溃一致性 | **无 journal**；不干净卸载需 `e2fsck`（ext3/4 才引入 jbd2） | 无 journal；有 dirty/备份 boot/FSInfo，但 FSInfo 不一定准确；不干净需 `fsck.vfat` | 可在设计内建校验/日志/CoW，但恢复与测试全靠自己 |
| 工具与生态 | `mke2fs/e2fsck/dumpe2fs/debugfs`；Linux 原生；host 可独立验证 | Windows/Linux 广泛可读；`mkfs.vfat/fsck.vfat`；UEFI ESP 常用格式 | 只有自研工具；host 不能直接验证 |
| 文档化上限 | 4 KiB block：Linux 文档表 file 2048 GB、fs 16384 GB（文档表值，旧） | 单文件最大 `0xFFFFFFFF` B（4 GiB−1）；FAT 表项 28-bit；FAT32 至少 65,525 clusters | 自定 |
| 实现风险 | 中：结构多但固定；边界（目录项跨块、indirect 分配、截断）要仔细测 | 中高：LFN/8.3、两份 FAT、FSInfo、dirty、碎片等兼容细节多 | 高：无外部工具，易失控 |
| Hills 结论 | **M5 主选**：只读→读写；4 KiB、revision 1、纯 ext2 子集 | **不作 root/M5 主 FS**；M6+ 可选只读交换/ESP 读取 | **M6+ 再评估**；先在 VFS/块层稳定后单独 ADR |

- `[建议]` **明确推荐 ext2**：与 Unix-like VFS 的 inode/dentry/file 模型对齐；host e2fsprogs 可独立造/查/修镜像，测试外部可验证；文档多、结构固定，适合教学；不必先实现 extents/journal/htree。06 §5.1 已选同一方向。
- `[建议]` M5 ext2 子集（对齐 06 §5.2）：4 KiB block 基线（1024/2048 后评估）；revision 1；普通文件与目录；不支持 symlink/设备节点/特殊文件；读/写 direct、single、double indirect，triple 至少只读并测试；线性目录项；保留/更新必要时间戳与 uid/gid/mode 但**不用于鉴权**（06 §4.1 单主体）。严格校验 superblock 魔数/块大小/inode 与块数/组描述符/位图范围；拒绝未知 INCOMPAT、对未知 RO_COMPAT 只读、忽略 COMPAT（Linux ext2 文档语义）；遇到 ext3/ext4 的 journal/extents/64bit/metadata_csum 等非 ext2 feature 必须拒绝或只读，绝不“尽力而为”写。
- `[事实]` ext2 结构依据：主 superblock 在偏移 1024 B；block 大小 1024/2048/4096；block groups 含 block/inode bitmap 与 inode table；inode 含 12 个直接块指针 + 单/双/三级间接块；目录是含 name→inode 记录的文件；COMPAT/RO_COMPAT/INCOMPAT 语义；`e2fsck` 在不干净时运行。来源：[Linux ext2 文档](https://docs.kernel.org/filesystems/ext2.html)。
- `[事实]` FAT32 关键约束：FAT 表项实际 28-bit；FAT32 最少 65,525 clusters；单文件最大 `0xFFFFFFFF` B；有 BPB、FSInfo（free count 可不准）、备份 boot sector；长名 UTF-16LE、8.3 别名；无 uid/gid。来源：[Microsoft FAT32 规范 1.03](https://download.microsoft.com/download/1/6/1/161ba512-40e2-4cc9-843a-923143f3456c/fatgen103.doc)、[Linux VFAT 文档](https://docs.kernel.org/filesystems/vfat.html)。所以 FAT32 不作为 v0.x 的 root/主 FS；如果 M6+ 做 ESP/交换盘，先做只读，且只做 FAT 只读子集并完整测试 LFN 边界。
- `[建议]` 自定义 FS：M6+ 再立项；先完成 ext2 读写 + 崩溃测试 + e2fsck 闭环。若做，需同时设计 on-disk 格式、校验/日志/CoW、恢复/fsck 工具、格式版本与测试矩阵，并以 ADR 记录；不在 M5 并行开工。

## 10. 崩溃一致性、缓存、fsck 与测试

**M5 ext2 的崩溃一致性契约（建议冻结为验收口径，对齐 06 §5.3）**
1. `[建议]` 写路径用同步写穿：操作完成返回前，相关数据与元数据已发出并 `FLUSH` 成功；`FSYNC` 成功 ⇒ 该文件/目录此前写入已过 `T_FLUSH`。`FLUSH` 失败或无 `FLUSH` 能力 ⇒ 不得返回成功。
2. `[建议]` clean unmount ⇒ 卸载路径先 FS 层 sync/flush，再卸载，最后停止/复位设备；host `e2fsck -fn` 应干净；重启后文件内容与目录一致。
3. `[建议]` 异常掉电 ⇒ **ext2 无 journal，不承诺自动恢复**。挂载时若 superblock 非 clean，ext2 后端只读/拒绝写，并提示在 host 上 `e2fsck`；guest 不做自动修复；host `e2fsck` 修复后再以读写挂载。`[事实]` `e2fsck` 对无 journal 的 ext2 做全检查；退出码 0=无错、1=已修复、2=已修复需重启、4=有未修复错误（`e2fsck(8)`）。
4. `[建议]` 写入发布说明：多块 metadata 更新非原子；未 `fsync` 的数据可丢；host cache 与 guest cache 叠加；M5 不保证突然掉电后的任意状态。07 §5 已把“ext2 无 journal/校验和”列为已知残余风险。

**缓存策略**
- `[事实]` Linux VFS 的 dcache（不落盘）、inode cache、page cache + writeback 是宏内核方案；writeback 错误必须能在后续 fsync 上报告；ext4 `data=ordered`（默认，仅元数据进 journal、数据先落盘）、`data=journal`、`data=writeback` 说明 journal 也有模式差异（且 `data=journal` 已标记 deprecated）。来源：[Linux VFS](https://docs.kernel.org/filesystems/vfs.html)、[ext4 文档](https://docs.kernel.org/admin-guide/ext4.html)、[ext4 journal](https://docs.kernel.org/filesystems/ext4/journal.html)。
- `[建议]` M5 **不做 page cache**：每个 `READ/WRITE` 经块服务；可做只读 metadata cache（inode/dir block），但任何写立即写穿并同步更新缓存，或首版完全不缓存；只用“缓存命中”不是正确性路径。`WRITE` 成功只代表 VFS 接受；`FSYNC` 报告错误。若将来加 writeback，必须先实现“错误不丢并能向 fsync 报告”。

**fsck、镜像与 QEMU 测试（命令为候选，未在本机执行）**
```bash
# 1) 生成 raw 镜像（QEMU 文档：-f raw；SIZE 支持 M 后缀）
qemu-img create -f raw data.img 64M
# 2) 整盘 ext2 起步（4 KiB block；mke2fs -F 允许普通文件；feature 需用 dumpe2fs -h 核对）
mke2fs -t ext2 -b 4096 -F data.img
# 3) 在既有 QEMU q35/OVMF 启动参数后附加盘（简化形式，qemu 手册记录 if=virtio）：
#      -drive file=data.img,format=raw,if=virtio
#    或 -blockdev driver=file,node-name=disk,filename=data.img
#       -device virtio-blk-pci,drive=disk       （设备名/属性以 -device help 为准）
# 4) 正常关机后检查；崩溃测试用副本，先用 -n，再决定 -f 修复
e2fsck -fn data.img
e2fsck -f data.img
```
- `[事实]` `qemu-img check` 只支持 qcow2/qed/parallels/vhdx/vmdk/vdi 等 QEMU 镜像格式，**不检查 raw 里的 ext2**；ext2 用 `e2fsck`（可作用于包含文件系统的普通文件）。`mke2fs -F` 允许非块设备；`-t ext2 -b 4096` 见 manpage。启动参数见 [04 工具链研究](04-toolchain-testing-debugging.md)（q35/OVMF、`-accel tcg` 等）；QEMU host cache 用 `-drive cache=writeback`（默认）与 `cache=directsync`/`writethrough`（manpage 表）至少对照一次，`-blockdev` 用 `cache.direct/cache.no-flush` 对应。来源：[qemu-img](https://www.qemu.org/docs/master/tools/qemu-img.html)、[mke2fs(8)](https://man7.org/linux/man-pages/man8/mke2fs.8.html)、[e2fsck(8)](https://man7.org/linux/man-pages/man8/e2fsck.8.html)。
- `[未验证]` `mke2fs -t ext2 -b 4096 -F` 实际启用的 feature 列表（用 `dumpe2fs -h` 核对）；若默认启用了我们未实现的 feature，则用 `-O` 限制或扩展实现。GPT 分区上的 ext2 需经 loop 分区/偏移访问才能 `e2fsck`；M5 崩溃测试先用整盘 ext2，GPT 单独做解析测试。
- `[建议]` 崩溃测试：每轮从基线镜像复制；guest 执行带标记写操作；在固定请求计数处**直接 kill QEMU**（不要 guest shutdown）；先 `e2fsck -n` 记录，再在副本上 `e2fsck -f`；重启验证可挂载/读内容；不要对运行中的镜像跑 e2fsck（manpage 警告）。QEMU 进程 kill 只覆盖 guest 视角；host 掉电是第二层风险，须按 QEMU `cache=`/`cache.*` 配置核对 FLUSH 对宿主的效果，不要只凭 guest 侧 FLUSH 声称 host 断电可恢复。

| 阶段 | 最小测试 | 通过标准 |
|---|---|---|
| M4 归档 | USTAR 正常/截断/坏 checksum/长路径/`..`/设备节点 | 拒绝坏输入不 panic；正常归档逐字节一致 |
| M4 VFS | create/read/write/stat/readdir/rename/unlink；根内 `..` 不逃逸 | 过期/跨连接句柄被拒；越界/长路径错误 |
| M5 发现 | q35 + BDF/能力日志；匹配 0x1042；无 virtio caps 的 0x1001 优雅失败 | 不写死 BAR/BDF；资源来自 capability |
| M5 队列 | 复位/初始化、单请求读/写、used ring、spurious IRQ、队列复位 | 无丢失/重复完成；设备复位后无残留 |
| M5 块层 | 容量边界、越界、只读、FLUSH、I/O 错误注入、超时复位 | 错误可传播；不越界；驱动可恢复 |
| M5 ext2 RO | host 镜像读取、目录遍历、坏镜像/恶意目录项 | 内容与 host 一致；坏镜像安全失败 |
| M5 ext2 RW | 创建/写入/改写/删/截断；重启保留；`e2fsck -fn` | clean 后 e2fsck 0；重启后内容一致 |
| M5 崩溃 | 写后 kill QEMU（副本）；e2fsck；重启 | 不干净时只读；修复后可恢复；未 fsync 数据可丢且如实说明 |
| 安全 | 伪造句柄、路径穿越、恶意目录项/整数溢出、坏 USTAR | 拒绝且不崩溃；无越权 |

## 11. 分阶段路线图（M4 / M5 及以后）

| 阶段 | 交付 | 验收（可演示/可自动） | 明确不做 |
|---|---|---|---|
| **M4 内存 FS** | `init` 转交 initrd 只读 `MemoryObject`；`vfs` 解析 USTAR → ramfs；路径/句柄/`OPEN_AT`/`READ`/`WRITE`/`STAT`/`READDIR`/`MKDIR`/`UNLINK`/`RENAME`；挂载表骨架（仅 ramfs）；shell `ls/cat/echo >` | shell 列出/读/写 ramfs 文件并执行程序；重启后文件消失（预期）；归档/路径/坏输入测试通过 | 持久化、块层、ext2、权限模型、POSIX ABI |
| **M5a 块路径** | 内核 MCFG→ECAM `IoRegion`；`devmgr` 枚举/匹配；内核 `IoRegion`/`IrqHandler`/连续 DMA `MemoryObject`；`hills-virtio-blk`（modern）+ 块服务 + raw 盘读/写/FLUSH；无 IOMMU；可先轮询 | q35+OVMF 下发现 0x1042；读 `capacity`、写读回扇区；`FLUSH` 成功；越界/错误注入；至少一次真实 IRQ 完成块请求；驱动退出后设备复位、无残留 DMA | GPT（本阶段可先无）、ext2、缓存、MQ、IOMMU、热插拔 |
| **M5b 只读 ext2** | 块服务 GPT 解析/分区 `BlockHandle`；`vfs` ext2 只读后端；`init` 用 `MOUNT` 把分区挂 `/data` | host 生成的 ext2 上列目录/读文件与 host SHA-256 一致；干净卸载后 `e2fsck -fn` 0；坏镜像/恶意目录项安全失败 | 写、unlink、rename、日志 |
| **M5c 读写 ext2** | ext2 写路径（分配/释放/截断/目录增删/rename）；同步写穿 + `FSYNC`→`blk.FLUSH`；崩溃契约与发布说明 | 重启后文件保留；正常卸载 e2fsck 干净；kill QEMU 后按 §10 只读/修复；ENOSPC 等边界；修复后可再次挂载 | journal/自动修复、ext4 features、跨 FS rename、symlink/ACL |
| **M6+** | 视结果：小型元数据/写回缓存；可选 FAT32 只读；拆分 blk/driver/FS 进程；IOMMU 设计（04 §6 倾向 M7）；自研 FS ADR | 以新 ADR 与测试矩阵为准 | 不在 M5 同时做自研 FS/日志 FS |

## 12. 安全风险与缓解（M5）

| 风险 | 影响 | M5 现状/缓解 | 后续 |
|---|---|---|---|
| 无 IOMMU | 用户态驱动（或其 bug）让设备 DMA 到任意物理地址，破坏内核/其他任务 | **诚实列为 TCB**；驱动最小化、代码评审、QEMU 配置受控；只授予必要 BAR/DMA 区，不做虚假隔离声明（07 §5） | M7 IOMMU/DMA domain（Intel VT-d/AMD-Vi 或 virtio-iommu） |
| 恶意/损坏 ext2 镜像 | 解析器 OOB、整数溢出、死循环、panic | 用户态后端；所有偏移/长度 checked；未知 feature 拒绝；先只读；host fuzz/超时；不让 FS 错误 panic 内核 | 结构化 fuzz 语料、独立 FS 进程 |
| 共享缓冲 TOCTOU | 客户端在校验后改路径/数据 | VFS 入口复制路径；扇区缓冲入队前复制进 DMA bounce；不信任客户端地址 | IOMMU + pin 后零拷贝 |
| 句柄猜测/重放 | 越权访问文件 | 连接内不透明 token + 代际（06 §4.1）；错误统一 `BadHandle`；不跨任务传递 | `DUP_GRANT` 协议设计 |
| flush 语义丢失/错误被吞 | 误以为持久，掉电丢数据 | 未 FLUSH 成功不返回 `FSYNC` 成功；FLUSH 错误上报；QEMU cache 对照测试；文档明确契约 | 写回缓存 + 错误跟踪 |
| 崩溃时元数据不一致 | 目录/位图不一致 | 无 journal；clean 标志；不干净只读；host e2fsck；崩溃测试矩阵 | ext4/journal 或自研日志/CoW FS |
| `devmgr` 持全 ECAM | 被攻破可改所有 PCI 配置 | M5 受信服务；只在启动期使用；最小功能 | 内核 `PciDevice` 能力化 |
| 释放前未停 DMA/设备未复位 | 设备仍写已释放内存 → 内存损坏 | 内核/`devmgr` 先复位设备、清 bus master、丢弃在途请求再回收；驱动退出清理测试 | 热插拔/驱动重启 |
| `used.len`/未初始化缓冲泄漏 | 旧内存内容交给上层/客户端 | DMA 缓冲清零；只按 `used.len` 取有效字节；短读按实际长度；不上送超出 `len` 的数据 | 缓冲区隔离审计 |
| VFS 被攻破 | 其管理的文件/共享缓冲泄露 | 07 §5 列为残余风险；VFS 是单主体文件访问的完全中介；最小化代码与消息校验 | 多用户/更强服务隔离 |

## 13. 待验证事项与需主代理裁决的问题

**待实测/验证（固定版本后逐条打勾）**
1. QEMU 固定版本：`virtio-blk-pci` 的 modern ID 0x1042、`-device help` 属性、MSI-X 向量数、默认 `logical_block_size`/`blk_size`、是否提供 `FLUSH`/`CONFIG_WCE`/`ACCESS_PLATFORM`、`-machine q35` 与 OVMF 参数。
2. q35+OVMF 的 ACPI MCFG 表、ECAM 基址/大小、bus 范围；`devmgr` 的 ECAM 权限形状。
3. QEMU `-blockdev` + `-device virtio-blk-pci,drive=...` 与 `-drive file=data.img,format=raw,if=virtio` 的等价性；`cache=writeback` vs `directsync`；`qemu-img create`/`mke2fs`/`e2fsck` 命令在固定工具链上的输出。
4. `mke2fs -t ext2 -b 4096 -F data.img` 实际启用的 feature（`dumpe2fs -h`），Linux 能否 ro/rw 挂载；当前主机无 e2fsprogs，未执行。
5. Limine Base Revision 6 的实际 module response：`module_count`、`address`/`size` 边界、无 module 时 response、模块内存类型、`LIMINE_INTERNAL_MODULE_COMPRESSED` 与外部模块压缩；USTAR packer 与长路径拒绝行为。
6. USTAR 边界：校验和/八进制字段/512 对齐/尾零块、目录顺序、256 字符路径上限；与 `06 §4.2` 的 VFS 路径上限（建议 4096）不同，initrd 内条目按 USTAR 256 限制。
7. QEMU `virtio-iommu-pci`/`intel-iommu` 能否把 virtio-blk 置于 IOMMU 之后、`ACCESS_PLATFORM` 是否提供、性能；M5 不启用，M6/M7 再测。
8. QEMU 下 `IOERR`/`UNSUPP`、设备 reset/queue reset、FLUSH 行为；真实中断完成首请求；超时/无完成时的失败边界（内核无超时，06 §6.3）。

**需要主代理/设计文档裁决或回写 06 的问题**
1. **GPT 归属（06 缺口）**：01 G5 要求 GPT 分区，06 未展开。建议块服务内解析 GPT 并暴露分区 `BlockHandle`；替代方案是 VFS 存储模块解析。驱动不应解析 GPT。需回写 06 §5/§6。
2. **DMA 内存 ABI（06/05 未定）**：连续 `MemoryObject` 的分配标志与“取得 DMA 地址”的操作是什么？是否新增 `DmaMapping` 能力？谁可调用？建议只给受信服务，普通 `MemoryObject` 不默认带 DMA 地址查询；M5 不做 pin 任意页。
3. **IRQ 路径**：MSI-X 向量/表项由内核还是驱动写？建议内核负责编程与 EOI，驱动只 `bind_notification`。若选 INTx，需确认 q35/OVMF 的 `_PRT` 路由可接受地简单；06 §6.3 允许先轮询，但验收需真实中断。
4. **路径/内联预算（已处理）**：05 采用 32 B 内联、1 个能力槽；06 明确短路径内联、长路径经 `BytesRef`（`MemoryObject`）并保留 4096 B 总路径上限；阈值在 `hills-proto` 冻结时写清。
5. **ext2 权限与单主体**：06 §4.1 已定 v0.x 单主体、uid/gid/mode 保留不鉴权——本文接受；若后续要求“文件权限安全”，需单独立项设计，不要现在悄悄加检查。
6. **`RENAME` 与打开文件语义**：06 §4.2 未列 `RENAME_AT`；建议 M5 支持同挂载 rename（否则 shell 体验残缺），并明确“unlink/rename 已打开对象=返回 Busy 或 POSIX 语义”二选一；M5 倾向 Busy 简化。
7. **ext2 读写验收口径**：是否接受“无 journal + host e2fsck”这套契约（06 §5.3 已倾向接受）？若要求“掉电后 guest 自恢复、无需 host”，则要改为 ext4-subset+jbd2 或自研日志/CoW，M5 工作量显著上升——请明确不做。
8. **initrd 解析者**：06 §3.2 写 `init` 启动 `vfs` 后由 VFS 解析；建议保持；不要为了提前启动而把 USTAR 解析放回内核。若需要 `init` 独立于 VFS 获取文件，则 `init` 自己解析（仍在用户态），内核不解析。

## 14. 参考资料（均访问于 2026-12-19）

1. OASIS，*Virtual I/O Device (VIRTIO) Version 1.3*，2023-10-06 CSD01 — <https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html>（§2.5、§2.7、§3.1、§4.1、§5.2、§6.1）。
2. Linux Kernel Documentation，*Virtio on Linux* — <https://docs.kernel.org/driver-api/virtio/virtio.html>（7.4.0-rc7）。
3. Linux Kernel Documentation，*Dynamic DMA mapping using the generic device* — <https://docs.kernel.org/core-api/dma-api.html>。
4. Linux Kernel Documentation，*VFIO — “Virtual Function I/O”* — <https://docs.kernel.org/driver-api/vfio.html>。
5. Linux Kernel Documentation，*IOMMUFD* — <https://docs.kernel.org/userspace-api/iommufd.html>。
6. Linux Kernel Documentation，*How To Write Linux PCI Drivers* — <https://docs.kernel.org/PCI/pci.html>。
7. Linux Kernel Documentation，*ACPI considerations for PCI host bridges* — <https://docs.kernel.org/PCI/acpi-info.html>。
8. Linux Kernel Documentation，*Overview of the Linux Virtual File System* — <https://docs.kernel.org/filesystems/vfs.html>。
9. Linux Kernel Documentation，*The Second Extended Filesystem* — <https://docs.kernel.org/filesystems/ext2.html>。
10. Linux Kernel Documentation，*ext4 General Information* — <https://docs.kernel.org/admin-guide/ext4.html>。
11. Linux Kernel Documentation，*3.6. Journal (jbd2)* — <https://docs.kernel.org/filesystems/ext4/journal.html>。
12. Linux Kernel Documentation，*Ramfs, rootfs and initramfs* — <https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html>（文档日期 2005-10-17）。
13. Linux Kernel Documentation，*VFAT* — <https://docs.kernel.org/filesystems/vfat.html>。
14. UEFI Forum，*UEFI Specification 2.11, §5 GUID Partition Table (GPT) Disk Layout* — <https://uefi.org/specs/UEFI/2.11/05_GUID_Partition_Table_Format.html>；官方页 403，实际读官方源码副本 <https://raw.githubusercontent.com/UEFI/UEFI-Specification-Release/main/source/05_GUID_Partition_Table_Format.rst>。
15. OSDev Wiki，*PCI* — <https://wiki.osdev.org/PCI>；官方页 403，实际读存档快照 <https://web.archive.org/web/2024id_/https://wiki.osdev.org/PCI>。
16. Limine，*Limine Boot Protocol*（trunk，Base Revision 6）— <https://raw.githubusercontent.com/Limine-Bootloader/limine-protocol/trunk/PROTOCOL.md>。
17. QEMU，*QEMU User Documentation*（master，页脚 11.2.50）— <https://www.qemu.org/docs/master/system/qemu-manpage.html>。
18. QEMU，*QEMU disk image utility*（master）— <https://www.qemu.org/docs/master/tools/qemu-img.html>。
19. QEMU，*VirtIO Devices*（master）— <https://www.qemu.org/docs/master/system/devices/virtio/index.html>。
20. Microsoft，*Microsoft Extensible Firmware Initiative FAT32 File System Specification*，Version 1.03，2000-12-06 — <https://download.microsoft.com/download/1/6/1/161ba512-40e2-4cc9-843a-923143f3456c/fatgen103.doc>（二进制 .doc 提取文本核对）。
21. The Open Group，*POSIX.1-2017 (Issue 7, 2018 edition)，pax — ustar Interchange Format* — <https://pubs.opengroup.org/onlinepubs/9699919799.2018edition/utilities/pax.html>。
22. `mke2fs(8)`、`e2fsck(8)`（e2fsprogs 1.47.4，man7.org，2026-12-13 生成）— <https://man7.org/linux/man-pages/man8/mke2fs.8.html> · <https://man7.org/linux/man-pages/man8/e2fsck.8.html>。
23. Philipp Oppermann，*Writing an OS in Rust*（Rust OSDev）— <https://os.phil-opp.com/>。
