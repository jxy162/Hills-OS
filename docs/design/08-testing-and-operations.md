# 08 · 测试与运维

> **状态：** Phase 0 设计基线 0.1 · 2026-12-19  
> **范围：** 测试分层、QEMU 启动验收、调试、CI、可复现构建与交付流程  
> **相关文档：** [09 · 路线图](09-roadmap.md) · [04 · 内存管理](04-memory-management.md) · [工具链研究](../research/04-toolchain-testing-debugging.md)

## 1. 原则

1. **每个里程碑都必须可运行、可观察、可验证。** “代码写完”不等于完成；必须有演示与自动测试。
2. **以 QEMU/OVMF 为第一验收环境。** 真实硬件支持是后续工作，不以“在我的机器上能启动”替代自动环境。
3. **串口是稳定的测试接口。** 机器可读标记 + 退出状态 + 主机超时三者结合，不能只靠人工看屏幕。
4. **负向路径与正向路径同等重要。** 拒绝非法参数、捕获故障、报告错误的能力，才是隔离的证明。
5. **在干净环境中复现。** 固定工具链、引导器、固件与依赖；CI 构建并启动同一个镜像。
6. **测试应指出缺口。** 没测到的安全/正确性声明要降级为“设计目标”，不得写进验收通过。
7. **当前状态：** 仓库处于 Phase 0，尚未实现构建脚本或测试；本文中的命令、文件名与标记是目标约定，M0 落地后会回写实际用法，并按实测结果确认。

## 2. 测试分层

与 [工具链研究](../research/04-toolchain-testing-debugging.md) 的 L0–L3 分层一致；安全/负向测试贯穿各层，不是最后才补的“测试阶段”。

| 层级 | 运行位置 | 覆盖内容 | 何时开始 |
|---|---|---|---|
| **L0 宿主端单元测试** | 开发机/CI，`cargo test`（显式 host target） | 纯逻辑：地址运算、ELF/ext2/tar 解析、ABI 编解码、协议、buddy 算法、BootInfo/内存 map 解析 | M0 |
| **L1 guest 内组件测试** | QEMU 中的内核自测 / 用户态服务测试任务 | 帧分配器、页表、异常、对象/能力表、调度不变量；IPC、VFS/ramfs、loader、块服务、ext2 | M1 起（M2 先覆盖 Ring 3/调度；M3 起覆盖服务） |
| **L2 整机启动/集成测试** | 主机测试驱动器 + QEMU/OVMF | 冷启动到里程碑标记；串口断言；退出状态；超时；重启持久化 | M0 |
| **L3 手动/长时/专项测试** | GDB、KVM/WHPX（可选）、压力循环、模糊测试、真实硬件（后期） | 单步/断点、SMP 并发压力、Fuzz 语料、硬件验证 | 各里程碑补充；M7 系统化 |

### 2.1 L0：宿主端单元测试

- 不需要启动内核的纯数据结构与算法尽量做成可在宿主测试的库：`hills-abi`、`hills-elf`、ext2/tar 结构计算、IPC 编解码、buddy 算法等。
- 显式使用 host target（例如 `--target x86_64-unknown-linux-gnu`），由 `cargo xtask test-host`（M0 固定名称）封装；不能把裸 `cargo test --workspace` 当作 host 测试——若默认 target 是 `x86_64-unknown-none`，它会按裸机目标构建并失败。内核二进制设 `test = false`/`bench = false`。
- 测试内容包括正常样例、边界长度、畸形输入、整数溢出、循环引用；可结合固定随机种子的属性测试（新增依赖需评审）。不允许“0 个测试的绿色”。
- 单元测试不能代替启动测试，反之亦然。

### 2.2 L1：guest 内组件测试

**内核自测（boot-time selftest 或 `custom_test_frameworks`）**

- 通过构建特性/启动模式启用只读或受限的测试内核；测试结果写入串口，并以固定汇总行/退出码结束。`x86_64-unknown-none` 不支持直接运行普通 Rust 测试集；M1 固定采用 `custom_test_frameworks` 或等价的最小自建 harness（不要引入重量级测试框架）。
- 初始内容：
  - M1：帧分配/释放/合并/连续块/耗尽；页表映射/权限/解映射/TLB；异常处理与 guard page；内存保留/回收记账；堆分配与 OOM。
  - M2：对象创建/查找/销毁/代际句柄；调度器入队/出队/阻塞/唤醒不变量；用户故障隔离。
  - M3：能力 copy/mint/revoke 的引用计数与派生上限；Endpoint/Notification 队列不变量；退出清理；配额边界。
  - M6：每 CPU 状态、锁不变量、TLB shootdown 计数——在并发压力下断言。
- 失败以明确标记 + 非零退出结束；若失败发生在无法安全继续的状态（如页表/调度器损坏），先打印原因再停机。

**用户态协议/服务测试**

- 测试任务由 init/测试 harness 启动，通过真实 IPC/VFS 协议访问服务，结果汇总为串口结果行；复用 `hills-rt` 与 `hills-proto`，不绕过协议做白盒修改。
- 覆盖：能力转移与拒绝、权限衰减、服务退出/重启、阻塞语义（明确无内核超时）、共享缓冲读写、目录遍历、进程退出回收。
- 测试任务失败不得破坏内核（它本身也受同一隔离规则约束）。预期故障使用独立测试任务/镜像隔离，避免把一个测试的 panic 当作整个 harness 的通过。

### 2.3 L2：QEMU 启动集成测试（核心验收）

**目标：** 在主机上执行一条命令，在干净环境中构建镜像并启动 QEMU/OVMF，自动判定里程碑是否通过，并保留串口与 QEMU 日志用于诊断。

**规划流程（M0 已验证后固定）：**

1. 构建内核、用户态、initrd 与可启动镜像（M0 使用 Limine UEFI 镜像与 OVMF；产物名称如 `build/hillsos.iso` 由 M0 固定）。
2. 启动 QEMU：`-machine q35 -accel tcg -display none -no-reboot`，OVMF CODE/VARS 或单文件 `-bios`（按锁定版本确定），`-serial file:build/serial.log`，测试构建附加 `-device isa-debug-exit,iobase=0xf4,iosize=0x04`；如需要诊断，启用 `-d int,cpu_reset,guest_errors -D build/qemu.log`。**不要**同时使用 `-no-shutdown`（会让自动退出失效）。
3. 等待串口出现固定标记并监控进程退出与总超时（初始 60 s，按 TCG 实测调整）。M5 附加构建目录内可丢弃的虚拟磁盘镜像。
4. 判定（M0 约定的初始契约，具体以 M0 文档为准）：
   - **通过：** QEMU 进程退出码为 33（guest 向 `isa-debug-exit` 写 `0x10`，QEMU 计算 `(v << 1) | 1`），串口出现 `HILLSOS:BOOT_BEGIN`、`HILLSOS:BOOT_OK` 与测试汇总 `HILLSOS:TEST_RESULT fail=0`（含测试的里程碑），**且**没有 `HILLSOS:PANIC`；
   - **失败：** 非预期退出码、超时、缺少任一标记、出现 `HILLSOS:PANIC`/`HILLSOS:TEST_FAIL`、或非预期重启；
   - 任何失败都保存完整串口日志、QEMU 命令、镜像/提交版本、环境与版本清单；CI 上传失败产物。
5. 测试结束后清理 QEMU 进程与临时磁盘；只写构建目录内的镜像，不使用真实磁盘或用户数据。

**约定（M0 固定）：**

- 使用显式前缀（如 `HILLSOS:`）与机器可解析行，不依赖颜色/时间戳/模糊文本；串口日志稳定保存。
- 退出码与串口标记不互相替代：`isa-debug-exit` 仅有 QEMU 提供，成功码是奇数 33（永远得不到 0）；bootloader 起不来或内核死循环时 QEMU 不会自己退出，因此**必须**有主机超时。避免 `-no-shutdown`/暂停 shutdown 动作。
- 负向用例必须存在：panic 注入 → 出现 `HILLSOS:PANIC`、退出码非 33（例如 35）、runner 非 0；hang 注入 → 被超时杀死、runner 非 0；坏镜像/坏配置 → 超时或失败并保留日志。三者都不能假通过。
- `isa-debug-exit` 只存在于测试构建；生产内核不包含该端口写入。测试模式/构建特性在手册中说明。
- 每次启动打印版本/阶段行（bootloader、内核、init、服务），便于定位“卡在哪一步”。

### 2.4 L3：安全、鲁棒性与长时测试

- **非法用户指针矩阵：** NULL、内核地址、非 canonical、首字节合法尾字节越界、长度溢出、只读页写、NX 页执行、guard page。
- **能力矩阵：** 无效句柄、过期代际、错类型、缺权限、无 `GRANT` 转移、越权 mint、badge 重铸、重复回复、服务/客户端中途退出、撤销后语义、CSpace 满/无预留槽。
- **W^X / 权限：** 请求 `W+X` 被拒绝；代码页不可写；内核 rodata 不可写；SMEP/SMAP 触发（支持的 CPU）。
- **损坏输入：** 畸形 ELF、畸形 tar、畸形 ext2（超级块、inode、间接块循环、目录项）、损坏队列/消息长度；在 QEMU 中内核仍应存活，服务可按隔离规则失败；宿主端解析器不得越出测试进程边界。
- **资源耗尽：** Realm 配额用尽、句柄表满、CSpace 满、映射数满、消息/等待队列满、磁盘满；只影响申请者，返回错误，内核仍可响应。
- **模糊测试：** 优先对用户态解析器与协议做结构化 fuzz（M4/M5 之后落地）；语料与崩溃样例纳入回归；M7 系统化并评估 syscall 模糊测试。
- **压力/竞态：** M3 的 IPC ping-pong/多客户端；M6 的 SMP 并发分配、IPC、TLB shootdown 压力循环（QEMU `-smp 2/4`）；每轮有可检测的死锁超时，flaky 视为未完成。
- **GDB/KVM/真实硬件：** 手工或夜间进行，不作为 CI 必过门禁（见 §3、§4）。

## 3. 调试与故障定位

### 3.1 工具与手段

- **串口日志：** 内核早期最可靠输出；panic 输出不依赖堆与中断；用统一前缀与阶段行。
- **panic 诊断：** 消息、文件/行、CPU、异常号/错误码、CR2、RIP/RSP/RFLAGS、可解析的栈回溯；调试构建尽量完整，发布构建保留足够定位信息。不要输出机密数据。
- **GDB：** `-s -S` 启动 QEMU，`rust-gdb build/hills-kernel.elf`（或 `gdb` + 符号）→ `target remote localhost:1234`；在 `kmain` 设断点后继续。TCG 下断点/watchpoint 行为最可控；并行/夜间可用 Unix socket。GDB stub **无认证/加密**，只监听 localhost 或受保护 socket，不暴露到不可信网络，CI 不启用。
- **QEMU 日志：** `-d int,cpu_reset,guest_errors -D build/qemu.log` 抓异常/triple fault/非法设备访问；`-d` 项随版本可能变化，M0 用锁定版本确认；日志只作诊断，不作通过判据。
- **符号化：** 保存内核 ELF 与调试信息；使用 rustup 的 `llvm-tools` 组件（旧文档可能写 `llvm-tools-preview`，以实际 `rustup component list` 为准）或 `cargo-binutils`/`llvm-symbolizer`、`llvm-objdump`、`llvm-nm` 解析 RIP、检查入口/段/`.requests`。
- **调试构建：** 断言、poison、分配跟踪、`debug_assertions`；发布构建不能以性能为由移除安全关键检查；调试特性显式开启并记录，避免调试/发布行为不一致。

### 3.2 故障分类（快速判断）

| 现象 | 首要检查 |
|---|---|
| QEMU 立刻退出/triple fault | 镜像/OVMF 路径；入口栈/段；早期 GDT/IDT；串口初始化；`-no-reboot` + QEMU 异常日志 |
| 有串口日志但在某阶段停住 | 阶段标记；页表切换后代码是否仍映射；中断是否屏蔽；等待的锁/中断/设备响应 |
| 页表相关 `#PF` | CR2、出错 RIP、页表遍历；HHDM 偏移是否来自响应；NX/WP/权限位；新页表是否保留当前执行代码页 |
| 用户态启动即故障 | ELF 段权限/对齐/入口；用户栈与启动信息映射；GDT 用户段；RIP/RSP canonical；SMEP/SMAP 误触发；syscall 返回路径 |
| 计时/调度不工作 | APIC 初始化与屏蔽 PIC；LAPIC 定时器/EOI；中断门与栈；tick 计数；时间片状态 |
| 磁盘 I/O 失败 | 设备发现/能力授予；virtqueue 初始化；DMA 地址/屏障；轮询/中断完成路径；镜像与驱动日志 |
| 测试失败但人工能启动 | 是否 OVMF VARS 被并发共享；超时过短；串口捕获路径；测试构建特性/退出设备；环境差异 |

## 4. 构建、运行与 CI

### 4.1 开发环境与入口（M0 固定）

- **主环境：** WSL2 Ubuntu 24.04（或同版本 Linux 容器）。安装 QEMU、OVMF、镜像打包工具、GDB 与 Rust nightly（具体包名/版本在 M0 文档固定）；原生 Windows + rustup MSVC + WHPX 作为备选，不作为门禁。源码在 WSL 访问 `/mnt/d` 可能很慢；建议在 Linux 文件系统内 clone/构建，或把 Cargo 目标目录放到 Linux 文件系统。
- **工具链：** 仓库根 `rust-toolchain.toml` 固定带日期 nightly、组件与 `x86_64-unknown-none`；提交 `Cargo.lock`；CI/构建用 `--locked`。M0 使用内置 target、`rust-lld`、无 `build-std`/自定义 target、无 `alloc`（见 [ADR-0004](../adr/0004-language-and-toolchain.md)）。
- **统一入口：** 目标为 `cargo xtask build/run/test/test-host` 或等价薄脚本；M0 固定并写入 README。Cargo 1.100+ 更改了中间产物目录布局，xtask 通过 Cargo JSON 消息定位产物或验证固定路径后快速失败，不照抄旧模板的 `find target/...`。
- **版本固定与清单：** `rust-toolchain.toml`、`Cargo.lock`、Limine release tag + SHA-256、OVMF/QEMU/GDB/xorriso/mtools 版本或容器摘要；每次构建写 `build/manifest.txt`（rustc/cargo、tools、git rev、产物 SHA-256、依赖树等）。禁止 `latest` 下载。
- **产物：** 内核 ELF/符号、init 与用户态 ELF、initrd、可启动镜像、测试用磁盘镜像、串口/QEMU 日志、版本清单；位于 `build/` 并加入 `.gitignore`，不把大二进制提交进仓库。发布产物由脚本生成。

### 4.2 GitHub Actions（M0 起）

- **触发：** push 与 pull request；文档-only 变更可跳过重构建（路径过滤不能误跳过必要检查）。
- **作业（初始规划）：**
  1. `fmt`/`clippy`（固定工具链下）；
  2. `cargo xtask test-host` 宿主端单元测试（显式 host target）；
  3. 构建内核/用户态/镜像（`--locked`）；
  4. 自动启动测试：`ubuntu-24.04` + QEMU **显式 `-accel tcg`**（不依赖 GitHub-hosted runner 的嵌套虚拟化/KVM；运行期限 20 分钟、步骤超时按实测）；
  5. 失败/始终上传串口日志、QEMU 日志、ELF/ISO 与版本清单；成功也按策略保留必要日志。
- **约束：** `permissions: { contents: read }` 起步；只用必要 action（`actions/checkout`、`actions/upload-artifact` 等），优先使用 workflow dependency lockfile 或钉完整 commit SHA（tag 可移动）；不使用 `pull_request_target`、不向不受信任 PR 暴露 secrets；不启用 gdbstub；缓存只缓存 `~/.cargo/registry` 等安全目录，key 包含 `Cargo.lock`/工具链，不把缓存当唯一构建证据。CI 不持有发布密钥。
- **TCG 与超时：** CI 必过门禁在显式 TCG 下运行，`/dev/kvm` 可用与否不影响判定；超时与并行度按实测设定。KVM/WHPX 是可选的本地/夜间加速，不是正确性前提。

### 4.3 发布与变更管理

- 版本对应：v0.1 = M0–M4；v0.2 = M5–M6；v1.0 = M7；`Cargo.toml` 与发布标签保持一致。
- 每个发布说明包含：范围、运行环境、测试结果、已知缺口（链接安全模型/开放问题）、获取/构建方式；没有实现的功能不列在支持特性中。
- 破坏 `hills-abi`、IPC 协议或磁盘格式的改动：升版本、写迁移/不兼容说明、更新文档与测试；不能靠“应该兼容”口头保证。
- 提交/PR 模板（M0 起）包含：影响的里程碑/不变量、测试证据、文档/ADR 更新、安全影响。设计变更先改文档/ADR，再改代码。
- 文档与代码同仓库；发布标签包含文档快照；README 当前状态与实际一致。

## 5. 可观察性与运行规范

- **日志级别：** error/warn/info/debug；早期默认 info，debug 通过构建/启动参数开启。每条日志有阶段与来源模块（`kernel/mm`、`init`、`vfs` 等）。
- **不要用日志当同步。** 日志顺序不是并发正确性的证明；关键路径用断言/测试。
- **计数器：** 内存分配/释放、对象数量、IPC 消息数、调度次数、页表映射、磁盘 I/O 等基础计数在调试构建中可读，用于发现泄漏；不承诺生产级可观测性平台。
- **失败即证据：** panic/断言/测试失败保存日志与机器状态；不自动重启后继续。QEMU 测试用 `-no-reboot` 暴露故障。
- **测试数据与磁盘：** 只用构建目录里的镜像；QEMU 不绑定真实磁盘、不直通宿主设备（M7 的真实硬件实验单独设计）。
- **当前仓库状态：** Phase 0 只有文档；上述 CI、命令、镜像与测试在 M0 起才会存在。本文件在实现时同步更新并链接真实文件。

## 6. 里程碑验收矩阵

| 里程碑 | 必须通过 | 关键负向/边界测试 |
|---|---|---|
| M0 | 固定工具链构建；QEMU/OVMF 冷启动；串口 `BOOT_BEGIN`/版本/`BOOT_OK`；exit 33；自动 runner 0；CI 连续两次通过；GDB 断点验收 | panic 注入 → exit 35/`HILLSOS:PANIC`/runner 非 0；hang 注入 → 超时；坏镜像/坏配置 → 失败且留日志；host 单测非空 |
| M1 | 帧分配/堆/页表/异常/定时器自测；启动日志；内存保留/回收记账正确 | 触发 `#PF`/`#BP` 不 triple fault；NX 生效；guard page；新页表切换后仍可运行；OOM 可回滚 |
| M2 | Ring 3 `init`；`yield`/`exit`/最小 `invoke`；调度切换；SMEP/SMAP（若支持） | 用户页故障只杀任务；非法句柄/参数；W^X 拒绝；不能访问内核页 |
| M3 | ping-pong、`call`/`reply`、Notification、能力传递/衰减/撤销（限控制型对象）、用户态 console（init 内最小 loader 启动） | 越权/无 GRANT/badge 重铸/重复回复/客户端或服务中途退出/无空槽；无悬挂线程 |
| M4 | initrd→ramfs；VFS 路径/读写/readdir；通用用户态 loader/procmgr；shell；进程回收 | `..` 逃逸、超长路径、句柄归属、共享缓冲越界、坏 ELF、进程崩溃回收 |
| M5 | virtio-blk 块读写；ext2 只读→读写；重启后文件存在；`e2fsck -fn` 干净；至少一次真实中断块请求 | 损坏镜像/不支持 feature/磁盘满/非法队列；不误挂载脏文件系统；无 IOMMU 声明；无永久挂起 |
| M6 | SMP 多核启动、每 CPU、IPI、TLB shootdown、并发 IPC/分配压力测试重复通过 | 并发竞态/死锁超时；锁顺序；不依赖单核假设；TLB 跨核失效验证 |
| M7 | KPTI、IOMMU/DMA 隔离、KASLR 等各项按 ADR 验收；模糊测试/审计结果；文档复核 | 未授予 IOVA 的 DMA 被拒；KPTI 切换正确；逐项列出未覆盖缺口 |

具体演示与验收标准见 [09 · 路线图](09-roadmap.md)。本矩阵是检查表，不是已经通过的测试报告。

## 7. 待定问题

- M0 工具链/命令、自动退出设备、OVMF CODE+VARS 与镜像打包方式、串口捕获的最终确认（[工具链研究](../research/04-toolchain-testing-debugging.md) 与 M0 ADR）；
- CI 上 QEMU TCG 的时间预算与超时值；是否需要自托管 runner/KVM（不作为门禁前提）；
- M1 内核自测采用 `custom_test_frameworks` 还是等价 selftest runner；
- 模糊测试工具、语料管理与 CI 频率；覆盖率如何度量（宿主端较易，裸机较难；不追求无意义数字）；
- 调试器集成、符号化脚本与 panic 回溯的最终实现；
- 位级可复现是否要求；M0 只要求输入可追溯与行为一致，M1+ 再评估 ELF/ISO 哈希对比。
