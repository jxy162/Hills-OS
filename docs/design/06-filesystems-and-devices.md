# 06 · 文件系统与设备

> **状态：** Phase 0 设计基线 0.1 · 2026-12-19  
> **范围：** 用户态 VFS、ramfs、ext2、initrd、virtio-blk、PCI 与 DMA，以及 M3 的串口 I/O 边界  
> **相关文档：** [02 · 架构总览](02-architecture.md) · [05 · 任务、IPC 与能力](05-tasks-ipc-capabilities.md) · [07 · 安全模型](07-security-model.md) · [存储研究](../research/03-storage-filesystems-drivers.md)

## 1. 设计立场

文件系统与设备驱动是用户态服务，不是内核子系统。内核只负责授予它们所需的内存、MMIO/端口、IRQ 与 DMA 资源能力，并保护任务之间的边界。这样做的收益是：

- 文件系统解析器和驱动中的 bug 默认只影响对应服务，不会直接改写内核内存；
- 协议与实现可独立演进，内核 ABI 不需要为每种文件系统或设备变化；
- 学习者可以在用户态完整实现一个 FS 或驱动，而不必修改微内核的核心。

代价同样明确：服务间通信与资源分发更复杂，依赖链更长，且 **M5 的用户态驱动在没有 IOMMU 时仍可 DMA 访问全机物理内存**。本文件在相应位置标明这些边界，不把“用户态”自动等同于“安全隔离已完成”。

## 2. 分层与数据流

```mermaid
flowchart TB
    APP["shell / 用户程序"] -->|"VFS 协议：句柄 + 共享缓冲"| VFS["vfs 服务<br/>路径解析 / 挂载 / 文件句柄"]
    VFS --> RAMFS["ramfs（初始根）"]
    VFS --> EXT2["ext2 后端"]
    EXT2 -->|"块协议：LBA + MemoryObject"| BLK["virtio-blk 驱动服务"]
    BLK -->|"MMIO 映射 + IRQ 通知 + DMA"| DEV["QEMU virtio-blk-pci"]
    INIT["init"] -->|"启动 / 能力授予"| VFS
    INIT -->|"启动 / 能力授予"| BLK
    VFS -->|"读取 /data 下文件"| EXT2
```

一句话概括请求路径：

- **内存文件系统：** shell → VFS（ramfs）→ 回复；没有块设备参与。
- **持久化文件：** shell → VFS → ext2 后端 → 块服务（virtio-blk）→ 设备 → 原路返回。
- **设备资源：** `init`/`devmgr` 从平台能力中把 BAR、IRQ、DMA 配额派生给驱动；驱动与 VFS 之间只有块协议端点，不直接访问对方内存。

各个服务是独立任务还是同一二进制内的模块，由里程碑实现决定；设计边界以**能力与协议**为准，而不是以进程数量为准。v0.x 为了降低启动复杂度，允许 `vfs` 把 ramfs 与 ext2 后端编在同一服务中；`virtio-blk` 应是单独任务，以验证非内核驱动的隔离路径。

## 3. 启动镜像与 initrd

### 3.1 构建产物与 Limine 模块

- `init` 是独立模块，带约定的 tag（例如 Limine 模块字符串 `init`）；内核只识别这个启动镜像并完成最小 ELF 装载（见 [03 · 启动与平台 §3.4](03-boot-and-platform.md#34-init-的-bootstrap-装载)）。
- `initrd` 是另一个模块，采用 **USTAR（POSIX tar）** 格式；M3 先在其中放入 `console` 与测试程序（供 `init` 的最小 loader 使用），M4 扩展到 `vfs`、`shell`、`/etc` 初始配置等。tar 格式简单、现有工具可检查；内核不解析它。
- 启用 USTAR 的规范长度与校验和字段，文档记录 `initrd` 清单与 SHA-256/大小；用户态加载器拒绝越界条目、重复/非法路径和指向归档外的路径（`..`、绝对路径）。
- initrd 是**只读种子**。M4 的 VFS 把其内容读入 ramfs；程序运行后可写 ramfs 文件，但不会回写 tar 镜像。

### 3.2 启动顺序（M4 目标）

1. 内核启动 `init`，把 initrd 作为只读 `MemoryObject` 交给它。
2. `init` 启动 `console` 服务（M3）与 `vfs`（M4）；VFS 解析 initrd，建立 `/` 的 ramfs 目录树。
3. `init` 启动 shell，授予它控制台与 VFS 的 `SEND` 能力；shell 通过服务协议读取程序并请求加载。
4. M5 时，`init`/`devmgr` 启动 `virtio-blk` 驱动与 VFS 的 ext2 后端；VFS 将 `/data` 挂载到持久化分区；根仍可用 ramfs，避免把引导与磁盘写入绑在一起。

> **M3 过渡：** 此时还没有 VFS，`init` 内的最小用户态 loader 需要从启动模块/initrd 中读取 `console` 与测试程序；它只解析自己需要的 ELF/归档条目。M4 起归档解析与 ramfs 导入由 VFS 负责，`init` 只转交只读 `MemoryObject`；内核始终不解析归档或文件系统。

## 4. VFS 服务

### 4.1 对象与权限模型

- VFS 是用户态服务，不依赖内核的“文件对象”能力；文件/目录句柄是 VFS 签发的**不透明用户态令牌**，代表已打开对象及权限（读、写、stat、readdir、truncate 等）。
- **句柄属于连接范围。** 初始版本中，VFS 根据客户端连接（客户端 Endpoint 能力的 badge）识别调用者，句柄只对签发它的客户端有效；把句柄数字发给另一个任务不能直接使用。这避免了猜测令牌和跨客户端混淆。文件句柄的显式转移（pass-file）协议不在 v0.x 范围。
- VFS 只信任“调用者持有 VFS 端点能力”这件事，并据此建立连接。**v0.x 是单主体（single-principal）系统：** 能调用 VFS 的任务可以访问 VFS 提供的文件。ext2 的 uid/gid/mode 字段保留但不作为授权依据；也不实现多用户登录或 POSIX ACL。这是安全边界声明，不是待补的小 bug；身份模型见 [10 · 开放问题](10-open-questions.md)。
- 内核不检查文件权限；VFS 服务是文件访问的完全中介（complete mediation）。因此 VFS 的认证/授权逻辑必须集中、可审阅，不能把决定权散落在客户端。

### 4.2 协议操作（设计基线）

控制消息使用小端 tag + 负载；少量元数据内联，变长路径按预算选择内联或经 `BytesRef`（共享 `MemoryObject`），批量数据也用 `MemoryObject` 共享缓冲，避免把大块数据拷进内核消息。以下为 M4/M5 的目标操作集，wire 格式与 opcode 在实现前写入 `hills-proto` 文档：

| 操作 | 请求 | 响应 | 备注 |
|---|---|---|---|
| `resolve` / `open` | 起始目录句柄（或根）、路径、所需权限 | 文件/目录句柄 + 类型/大小 | 路径解析在 VFS 内进行；拒绝 `..` 逃逸到根之上；限制长度 |
| `read` | 文件句柄、偏移、长度、共享缓冲 `MemoryObject` | 实际读取字节数 | 客户端授予 VFS 对缓冲的写权限；不越过 EOF |
| `write` | 文件句柄、偏移、长度、共享缓冲 `MemoryObject`、是否 sync | 写入字节数 | 客户端授予读权限；按文件的写权限和容量检查 |
| `stat` | 句柄 | 类型、大小、修改时间等 | 时间初期可为粗粒度/占位；不返回内核指针 |
| `readdir` | 目录句柄、共享缓冲 | 条目序列 + 是否结束 | 条目名称使用字节串，约定 UTF-8；最大长度有上限 |
| `create` / `mkdir` / `unlink` | 目录句柄、名字 | 新句柄或状态 | M4 ramfs 支持；M5 ext2 写路径支持，需权限与一致性检查 |
| `rename`（原子地重命名） | 源/目标目录句柄、名字 | 状态 | 仅同一挂载内；M5 支持；已打开对象的 `unlink`/`rename` 采用 `Busy` 简化语义（不是 POSIX 的“删除但已打开仍可读”） |
| `sync` / `close` | 句柄或 VFS 全局 | 状态 | `fsync` 刷出文件数据/元数据；`close` 释放句柄 |
| `mount`（内部/管理） | 后端与挂载点 | 状态 | M5 由启动配置控制，不对普通客户端暴露任意挂载 |

**数据面：** 初始版本的控制消息内联预算为 4×u64，且每条消息最多携带 1 个能力；更大数据由共享 `MemoryObject` 承载。**路径预算：** 单段名称 ≤255 字节、总路径 ≤4096 字节、不含 NUL、建议 UTF-8；短路径可内联，超过内联预算的路径经 `BytesRef`（`MemoryObject`）传递；阈值在 `hills-proto` 冻结时写清。VFS 先把路径从共享缓冲复制到自己的内存再解析，避免客户端在校验后修改（TOCTOU）。VFS 会校验共享缓冲的偏移/长度与自身获得的权限，不在客户端地址空间直接解引用指针。`read`/`write` 可以是同步调用；M4 先不做异步 I/O 或页缓存。若缓冲区权限不足/范围非法，返回错误且不部分写入（设计时尽量把校验放在修改前）。

**语义与限制：** 目录句柄是路径解析的权限边界：路径相对目录句柄解析，`..` 到该范围根即停；VFS 内部按挂载表处理挂载点切换与 `..`。M4/M5 不支持 symlink、硬链接、设备节点、mmap 或文件锁；`unlink`/`rename` 时若对象仍被打开，M5 返回 `Busy`（简化，不实现 POSIX 的打开后仍可用语义）。**并发：** v0.x 每个 Task 一个主线程，VFS 单线程串行处理请求；块 I/O 期间 VFS 自身阻塞，其他任务（如 console）仍可运行，多客户端会等待而不是并发处理——v0.x 不提供并发文件系统吞吐保证。

### 4.3 ramfs（M4）

- ramfs 是 VFS 内的内存目录树，文件内容存放在 VFS 拥有的 `MemoryObject`（或 VFS 堆分配缓冲）中；它不经过块设备。
- 启动时从 initrd 导入初始文件；之后支持创建、读写、删除、目录操作；重启后改动丢失，这是预期行为。
- ramfs 的存储配额来自 VFS 的 `Realm`/服务内部上限；写满时必须返回错误，不能拖垮内核或其他服务。M4 用内存统计与压力测试验证。

## 5. 持久化存储：ext2（M5）

### 5.1 为什么选 ext2

| 方案 | 优点 | 代价 | 结论 |
|---|---|---|---|
| **ext2** | 文档/实现参考多；结构与概念适合教学；有 `mke2fs`/`e2fsck`/`debugfs` 工具可交叉验证；支持目录、inode、间接块等真实文件系统机制 | 无 journaling/校验和；崩溃一致性弱；特性集合需要严格限制 | **M5 首选**：先只读，再读写 |
| FAT32 | 与外部系统交换方便；结构相对简单 | 无 Unix 权限/链接；长文件名与碎片处理细节多；教学上文件系统机制较“浅” | 可选交换盘，不进入 M5 首选 |
| 自研日志/CoW FS | 可围绕能力模型和崩溃一致性设计 | 设计、实现、测试成本高；会把 M5 变成“先写文件系统再写 OS” | 不在 v0.x；M7 后另行评估 |

依据与 ext2 结构资料见 [Linux 内核 ext2 文档](https://www.kernel.org/doc/html/latest/filesystems/ext2.html) 和 [存储研究](../research/03-storage-filesystems-drivers.md)。ext2 的“无 journaling”是已知边界：我们不会把它宣传为可靠持久化存储；M5 通过同步写入、干净卸载检查和离线 `e2fsck` 保证**受控测试路径**的一致性，不保证突然断电后的任意状态。

### 5.2 支持的 ext2 子集（M5 基线）

- 块大小：以 **4 KiB** 为基线（M5 开始时至少支持 4096；是否扩展到 1024/2048 由实现与测试覆盖决定）；
- revision 1 格式；严格校验 superblock 魔数、块大小、inode/块数、组描述符与位图范围；feature 策略：不兼容（INCOMPAT）未知即拒绝，只读兼容（RO_COMPAT）未知则只读，兼容（COMPAT）可忽略；ext3 journal 相关、extents、64bit、metadata checksum 等非 ext2 特性不能用于读写；
- 文件类型：普通文件、目录；M5 不支持符号链接、设备节点、特殊文件；遇到时返回明确错误；
- 间接块：**读写支持 direct、single indirect、double indirect；triple indirect 至少支持只读并测试**；不支持的路径返回明确错误，不能假装支持超过实际能力；
- 目录：线性目录项，名称长度与 inode 编号校验；`readdir` 不返回损坏条目；
- 时间戳：保留/更新必要的 inode 时间字段；精度和时区行为在 M5 明确；
- uid/gid/mode：保留读写，但不用于鉴权（见 §4.1）；不使用扩展属性、ACL。

所有这些都以 `mke2fs -t ext2`（使用受控特性集合）生成的镜像为测试输入，并用 `e2fsck -fn` 交叉验证；不支持的镜像必须被安全拒绝，而不是“尽力而为”地写坏数据。

### 5.3 挂载、写入与崩溃一致性

- 挂载点：M5 把持久化分区挂到 `/data`；根 `/` 保持 ramfs，避免启动即依赖磁盘写入。是否改用 ext2 根分区留给后续。
- **只读优先：** 先实现只读挂载与完整读路径；再实现写路径。写路径完成后默认仍只读挂载，显式配置才读写；写模式要求文件系统处于 clean 状态，否则拒绝读写挂载并提示运行离线 `e2fsck`。
- 写模式：用同步写穿策略（每个操作完成前将相关数据与元数据写入并 flush）；**`FSYNC` 成功必须意味着数据/元数据已发出且最终的 `T_FLUSH`（`FLUSH` 请求）成功**；设备不支持 `FLUSH` 时不得声称 `fsync` 持久。QEMU 默认 host cache 为 writeback，因此 guest 必须正确 flush；M5 至少用 `cache=writeback` 与 `cache=directsync`/`writethrough` 之一对照测试，不能把 guest 侧 flush 当作 host 掉电安全的替代。
- 卸载时把 superblock 标记为 clean，先完成文件系统 sync/flush，再卸载，最后停止/复位设备。若异常断电，下次挂载检测到 dirty 后只读/拒绝写，交由宿主机 `e2fsck` 检查；guest 不自动修复。没有日志，不承诺崩溃一致性；`FSYNC` 成功只覆盖到已提交的 flush，不保证未 fsync 的数据或 host 电源故障。
- 块层没有内核页缓存；VFS/后端可使用简单缓冲，但不应让“缓存命中”成为唯一正确性路径。写后立即验证从设备读回。
- 容量、inode 耗尽、块耗尽、写保护/设备错误必须返回错误并使文件系统保持可检测状态；不要在错误后继续盲目分配。多块元数据更新不是原子的；崩溃测试在副本上 `kill QEMU`，先 `e2fsck -n` 记录，再按需在副本上修复验证。

## 6. 块服务与 virtio-blk（M5）

### 6.1 驱动边界

- `virtio-blk` 是一个用户态任务，暴露块服务 Endpoint（协议设计见 §6.2）；驱动只认整盘 LBA，不解析 GPT/ext2。VFS/ext2 后端通过块协议访问分区，不直接碰 MMIO 或 virtqueue。
- 初始化时，`init`/`devmgr` 为驱动安装：设备 MMIO BAR 的 `IoRegion` 能力、所需 IRQ（若用中断）、以及创建 DMA 缓冲的 Realm 配额/权限。设备发现（M5 最小化）采用 QEMU `q35` 的 PCI ECAM（由 ACPI MCFG 描述）：枚举总线/设备/功能，匹配 virtio-blk 设备；明确只支持测试约定的现代 virtio-pci 设备，不追求通用 PCI 驱动框架。
- **仅实现现代（modern）virtio PCI 接口**：匹配 Vendor `0x1AF4`、modern Device `0x1042`（virtio-blk）；通过 PCI capability list 的 vendor-specific capability 发现 COMMON/NOTIFY/ISR/DEVICE 等结构，不写死 BAR/BDF/偏移。发现 legacy `0x1001` 或缺少现代 capability 时明确失败/跳过，不实现 legacy I/O BAR、transitional 或 packed 路径。来源依据：[Virtio 1.3](https://docs.oasis-open.org/virtio/virtio/v1.3/virtio-v1.3.html) 与 [存储研究](../research/03-storage-filesystems-drivers.md)。
- M5 首版：**split virtqueue、单队列、单请求（深度 1）、bounce buffer**；只协商真正实现的 feature（`VIRTIO_F_VERSION_1` 以及设备提供的 `RO`、`BLK_SIZE`、`FLUSH`；不协商 `MQ`、`DISCARD`、`WRITE_ZEROES`、`ZONED`、`ACCESS_PLATFORM`、indirect/event_idx 等）。队列大小取设备报告值并收窄为 2 的幂（M5 基线 16）；在 `DRIVER_OK` 前完成 feature 协商和 `FEATURES_OK` 读回确认。
- 驱动必须遵循规范中的初始化顺序、内存屏障/通知顺序与设备重置流程；DMA 缓冲来自内核授予的连续 `MemoryObject`（§6.4），驱动只在其自己的 Realm 配额内分配。**M5 首版由驱动自有的 DMA 缓冲做 bounce buffer，在共享缓冲与块数据间拷贝**；不把任意客户端内存直接 pin 给设备。零拷贝路径留待后续优化。

### 6.2 块服务协议与 GPT

- 块协议（`hills-proto` 设计基线；字段/opcode 在 M5 前冻结）：

| 操作 | 语义 |
|---|---|
| `INFO(handle)` | 返回扇区大小（M5 固定 512 B 逻辑扇区）、容量、只读性、是否支持 `FLUSH`、最大传输大小、类型（整盘/分区） |
| `READ(handle, lba, count, buf)` | 从 LBA 读取到共享缓冲；`count*512` 必须等于缓冲长度；越界返回 `OutOfRange` |
| `WRITE(handle, lba, count, buf)` | 写入；只读设备/分区返回 `ReadOnly`；不在未 `FLUSH` 成功时声称持久 |
| `FLUSH(handle)` | 要求设备完成 `T_FLUSH` 并检查 status；错误必须上报，不能吞掉 |

- **GPT 归属：块服务**（不是 virtio 驱动，也不是 ext2 后端）。整盘 attach 时读 LBA1 主 GPT 头，按 [UEFI 2.11 §5](https://uefi.org/specs/UEFI/2.11/05_GUID_Partition_Table_Format.html) 校验签名、主头 CRC32 与分区项数组 CRC32，检查条目大小/数量与范围，为非空分区生成 `BlockHandle{lba_start, lba_count}`；驱动只看 0..capacity−1，ext2 后端只见分区句柄。M5 只信主 GPT，校验失败拒绝分区/挂载，不自动修复；无 GPT 时只暴露整盘。分区号→挂载点由启动配置给出（M5 固定测试镜像，不要求通用自动发现）。
- M5 不实现分区写、备份 GPT 修复或自动挂载；GPT 解析测试与 ext2 测试可分开进行（ext2 可在整盘镜像上先验证）。

### 6.3 中断与轮询

### 6.2 中断与轮询

- 块请求完成可以通过轮询 used ring 或设备中断获知。**允许 M5 先用轮询把块服务做对**（请求完成前驱动可以 `yield`，不能无限霸占 CPU），随后在同一个里程碑接入 `IrqHandler` + Notification：内核顶半部确认中断并 signal，驱动 `wait` 后消费 used ring 并完成请求。
- 目标路径：**内核负责中断向量/MSI-X 表项的分配与编程、路由和 EOI**，驱动只拿到 `IrqHandler` 并 `bind_notification`；M5 需实测 QEMU q35 的 MSI-X 向量数/表项与 OVMF 的 INTx 路由。若采用 INTx，必须确认共享线/电平触发下的确认语义安全，否则不采用。无论哪种路径，M5 验收至少包含一次由真实中断完成的块请求，避免长期停留在轮询路径。
- 无论轮询还是中断，队列的所有权、descriptor 生命周期、used ring 消费与错误恢复都按规范实现并测试。驱动崩溃或超时不能导致 VFS 永久挂起：块服务调用应有明确的失败返回；内核超时/取消机制若尚未实现，需要由 M5 的服务协议给出可接受的失败边界（并记录为已知限制）。

### 6.4 DMA 与 IOMMU 缺口

- 设备通过 GPA/物理地址访问内存。从第一天把设备看到的地址抽象为 `DmaAddr`：M5 无 IOMMU 时它等于物理地址，M7 有 IOMMU 时它是 IOVA；队列/描述符与上层接口不写死 PA。M5 增加受控的 DMA 内存路径：`Realm` 在专项权限/配额下创建带 `CONTIGUOUS | DMA` 标志的 `MemoryObject`，只有持有其 `DMA` 权限/专用 DMA 能力的受信服务才能调用 `dma_addr` 取得 `DmaAddr`；**普通 `MemoryObject` 不能查询物理地址或 DMA 地址**。具体标志/操作在 M5 ABI 冻结。
- **释放顺序：** 必须先停止设备 DMA（复位设备、清 bus master、丢弃/等待在途请求并确认队列静止），再释放 DMA 内存/回收驱动；驱动崩溃时由内核/devmgr 复位设备后再回收，避免设备继续写已释放页。
- **然而在未启用 IOMMU 的平台上，一个拥有 DMA 能力且恶意的驱动可以编程设备访问任意物理内存。** M5 的用户态 `virtio-blk` 驱动必须被作为受信组件对待；它被攻破意味着全机失守。安全文档和版本说明必须显著写出这一点。
- M7 计划引入每设备 DMA domain / IOMMU（Intel VT-d、AMD-Vi，或评估 virtio-iommu；优先在 QEMU 中验证），让驱动只能访问被授予的 IOVA 页面；同时验证 DMA remapping 的故障隔离。IOMMU 隔离还依赖组/拓扑与设备不绕过——不能只把“打开 IOMMU”当成完成。M5 不协商 `VIRTIO_F_ACCESS_PLATFORM`；若设备/环境提供该位，M5 明确报不支持而不是假装已翻译。不要在 M5 假装拥有 IOMMU 保护。

## 7. 设备资源与串口（M3）

- **M3 的串口控制台**：用户态 `console` 服务需要写 COM1（QEMU 默认 `0x3F8` 起）。内核为它提供 `IoRegion` 端口能力；初始实现可以通过内核的受限端口读写操作（`pio_read`/`pio_write`，内核检查范围）完成访问，或使用等价的 I/O 权限机制，具体在 M3 ABI 固定。无论哪种，console 不能访问范围外的端口，内核不解释终端内容。
- **M4 输入**：控制台加入串口输入（轮询或中断），shell 才能交互；输入路径与输出一样走 console 服务，不在内核里实现行编辑。
- **M5 MMIO**：`IoRegion` 扩展为 MMIO 区域，由内核为驱动建立带正确缓存属性、`NX` 的用户映射；设备资源由 `init`/`devmgr` 从平台资源中派生，客户端和服务不共享设备能力。
- **`IrqHandler`**：M5 引入，绑定中断向量与 Notification；内核负责向量/MSI-X 表项编程、路由与 EOI，用户态驱动 `bind_notification`/`wait` 并完成队列消费；共享中断、MSI-X 与 legacy INTx 的取舍在 M5 记录；初始版本不承诺通用中断共享框架。
- 详细 MMIO/缓存/屏障规则以 x86-64 与 Virtio 规范为准；代码评审时要把“普通内存访问”与“设备寄存器访问”区分开（volatile/原子/ fences，Rust 中通过受审的 MMIO 包装实现）。

## 8. 安全与测试

### 8.1 威胁与边界

- **恶意/损坏的文件系统镜像：** 只进入用户态 VFS 解析器；内核不解析 ext2/tar。VFS 必须做边界、溢出、循环和索引校验；即使 VFS 崩溃，也只损失文件服务，不能改写其他任务内存。VFS 被攻破的后果是其拥有的文件/能力（包括通过共享缓冲映射到的客户端内存）——这是服务层信任边界。
- **恶意客户端：** VFS 校验句柄归属、路径、缓冲、权限和大小；客户端不能通过 `..`、超长路径或共享缓冲的偏移/长度访问未授权区域。控制台/块服务同理要校验消息格式和长度。
- **恶意/被攻破的驱动：** 在 M5 无 IOMMU 时，DMA 能力是阶段性大洞；必须受信并最小化代码量。MMIO 与端口能力只授予必要范围。
- **单主体：** 能调用 VFS 的任务可访问其文件；v0.x 不提供多用户隔离，不承诺“文件权限”安全性。
- **完整性：** ext2 无校验和、无 journal；损坏镜像或不正常断电可能造成目录/数据损坏；测试与文档明确说明。运行中的文件访问一致性与 VFS 串行化相关，不是并发文件系统保证。

### 8.2 验收测试

- **VFS/ramfs：** 单元测试或用户态测试覆盖路径解析、`..` 限制、句柄归属、读写边界、`readdir`、创建/删除；通过共享 `MemoryObject` 完成大于内联上限的读写。
- **Block/virtio：** 发现 `0x1AF4:0x1042`、不写死 BDF/BAR；设备初始化、队列复位与单请求收发、容量读取、读写与 flush；错误队列/非法描述符不导致内核损坏；重启后持久化验证。
- **GPT：** 主/备份头、CRC、分区边界、无 GPT、损坏 GPT 的测试；分区 `BlockHandle` 不越界；M5 不自动修复。
- **ext2：** 由 `mke2fs` 生成的镜像；读取预置文件、写入新文件、删除、截断/间接块；`e2fsck -fn` 验证干净；异常断电/脏标志场景只读拒绝；拒绝不支持的 feature 与损坏镜像（模糊/随机样例集）。
- **持久化端到端：** 启动 QEMU → 挂载 `/data` → 通过 shell 写入带随机内容的文件 → `sync` → 正常关机 → 再启动 → 校验内容 → 宿主 `e2fsck -fn`；CI 复现同一流程。
- **无 IOMMU 的声明检查：** 文档与 `SECURITY.md`/威胁模型同步列出该缺口；不能悄悄把 M5 标记为“驱动隔离已完成”。

## 9. 后续与开放问题

- 根文件系统是否最终迁到 ext2、是否支持只读根与 overlay；是否增加 FAT32 交换分区；
- 文件句柄跨任务转移（pass-file）、异步 I/O、内存映射文件、页缓存与零拷贝块 I/O；
- 多用户身份、文件权限与能力/ACL 模型的统一（ext2 uid/gid/mode 的最终地位）；
- 自定义文件系统（日志/CoW）、崩溃一致性与校验和；
- 通用 PCI/驱动模型、设备热插拔、真实硬件存储驱动；
- 中断共享、MSI-X 完整支持、IOMMU 与 DMA domain 的时间表；
- 块服务与 VFS 是否拆分以及服务间协议版本治理。

这些事项在 [10 · 开放问题](10-open-questions.md) 中统一跟踪；未决之前，实现保持当前边界并如实标注。
