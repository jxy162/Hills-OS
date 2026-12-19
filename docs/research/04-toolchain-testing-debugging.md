# 04 · 工具链、测试与调试研究

> **研究日期：** 2026-12-19 · **范围：** Hills OS 的 M0 工具链与验收；Rust nightly / `no_std` / 自定义 target / `build-std` / 链接；Limine 引导与镜像；QEMU + OVMF 启动、加速与输出；自动化启动测试、GDB 与日志；Windows 主机；可复现构建、CI 与供应链；以及 M1/M2 的测试增量。不含具体内核实现设计。  
> **资料状态：** 联网检索并实际阅读官方文档/源码（日期见上）。**本文所有命令都是设计草案，未在本机执行**——研究时主机仅有 Python/Node/Git/gh，没有 Rust、QEMU、make 或 C 编译器；精确行为须在 M0 冒烟时按锁定版本复核。文中“当时最新”不是推荐锁定值。  
> **标注：** `[事实]` 有来源支撑；`[建议]` 是 Hills OS 的取舍；`[未验证]` 需 M0 实测。

**版本坐标（2026-12-19 检索，仅说明漂移幅度，不作锁定值）：** Rust stable 1.100.1、nightly 文档 1.103.0-nightly；`limine` crate 0.6.5；Limine 文档分支 `v12.x`；Limine 组织链接的 Rust 模板仍写 `limine = "0.5"` + `v10.x-binary` + 未钉日期的 `nightly`；QEMU 上游 11.2.0（2026-12-16 发布），Ubuntu 24.04 的 `qemu-system-x86` 为 `1:8.2.2+ds-0ubuntu1.x`；OVMF 来自 Ubuntu `ovmf` 包。

## 0. 核心结论

1. **主环境用 WSL2 Ubuntu 24.04，CI 用 `ubuntu-24.04` + QEMU TCG。** 原生 Windows（rustup MSVC + WHPX）作备选；GitHub-hosted runner 的嵌套虚拟化不是官方支持能力，不能当门禁。`[建议]`
2. **M0 直接用内置 `x86_64-unknown-none`，不自定义 target JSON、不用 `build-std`。** 该 target 已是 Tier 2、无 `std`、`kernel` code model、无 red zone、默认关闭 MMX/SSE（soft-float）、panic=abort，且默认 linker 是随 Rust 分发的 `rust-lld`——M0 不需要 gcc/clang 链接内核。`[事实]`
3. **自 Rust 1.95（2026-04-16）起，JSON target spec 需要 `-Z unstable-options`；Cargo 对应 `-Z json-target-spec`**（nightly）。`-Z build-std` 同样仅 nightly、需 `rust-src` 且每次 cargo 调用都要带。自定义 target ⇒ 必须把 nightly 钉到日期。`[事实]`
4. **Limine 以 `.requests` + 起止 marker 协商，Base Revision 6 是当前基线；内核 ELF 必须位于高半区 ≥ `0xffffffff80000000`。** `limine` crate 的 `BaseRevision::MAX_SUPPORTED = 6`；crate 与 bootloader 需成对锁版本，入口处 `assert!(BASE_REVISION.is_supported())`。`[事实]`
5. **自动退出用 QEMU `isa-debug-exit`：** guest 写端口值 `v` 后 QEMU 以 `(v << 1) | 1` 退出；约定写 `0x10` → 33 为成功（永远得不到 0）。必须同时校验退出码、串口 marker、无 panic，并加 host 超时与故意失败用例。`[事实]`（细节见 §5）
6. **测试分三层：** host `cargo test`（纯逻辑）→ guest 内 `custom_test_frameworks`（串口 + 退出码）→ 整机 boot 集成（xtask/Python 驱动 QEMU）。`x86_64-unknown-none` 不支持直接运行 Rust 测试套件。`[事实]/[建议]`
7. **版本全部入锁：** `rust-toolchain.toml` + `Cargo.lock` + Limine release tag/SHA-256 + OVMF/QEMU 包版本 + 容器 digest；CI 显式 `-accel tcg`；action 钉完整 commit SHA（或使用新版 workflow dependency lockfile），token 最小权限。`[建议]`
8. **M0 验收 =** 一条命令 build→ISO→QEMU/OVMF 自动启动→串口 BootInfo 摘要→exit 33→runner 0；panic/超时/坏镜像都判红；GDB 能断在 `kmain`；干净环境可重跑；CI 两次连续通过。位级可复现 ISO 推迟到 M1+。

## 1. Rust vs C/C++：取舍

- **安全收益（选 Rust 的主因）。** 内核的大类缺陷来自对象生命周期、越界、并发与未校验的用户指针；Rust 的 ownership/借用/类型系统在 safe 子集把这些错误前移到编译期，`unsafe` 把必须人工审计的 MMIO、页表、上下文切换、入口、DMA 集中成小块。但 `unsafe` 并不关闭借用检查，只是额外允许若干操作；内核的 DMA、别名、并发与外部输入仍靠设计、评审与测试（[OSDev: A Freestanding Rust Binary](https://os.phil-opp.com/freestanding-rust-binary/) 也强调用安全抽象封装 `unsafe`）。
- **ABI 与布局成本（事实）。** Rust ABI 没有稳定性保证，类型布局可随每次编译改变；`repr(C)`/`extern "C"` 才给跨边界保证（[Rust Reference: External blocks](https://doc.rust-lang.org/reference/items/external-blocks.html)、[Type layout](https://doc.rust-lang.org/reference/type-layout.html)）。因此入口、Limine 响应、`hills-abi` 结构必须显式 `repr(C)`；不要依赖默认布局或 Rust 内部 ABI。2024 edition 还要求 `unsafe extern "C" { ... }` 及 `#[unsafe(no_mangle)]`/`#[unsafe(link_section = ...)]`（[Edition Guide](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-attributes.html)）。
- **工具链与生态成本。** 内核必需的若干能力仍只在 nightly：`custom_test_frameworks`、`abi_x86_interrupt`、`alloc_error_handler`、`-Z build-std`、自定义 target（`-Z json-target-spec`）。特性名/状态会变（例：JSON target 在 2026 年被重新 gate）；内核侧 crate 规模小、与 bootloader/编译器版本耦合强。`[建议]` 把 nightly 当“锁定依赖”而非“追新”；依赖数量设上限，新增依赖需说明理由并审 `build.rs`。
- **C/C++ 对照。** 工具链/ABI/参考资料/内核调试经验更成熟，C++ 在 freestanding 下也要裁剪 exceptions/RTTI；代价是内存安全更依赖纪律。`[建议]` 核心用 Rust；允许少量 `global_asm!`/汇编与 `extern "C"` 边界；M0 不引入 C/C++ 编译器。未来若要复用 C 驱动，再单独立项并锁工具链与 ABI。
- **不要高估 Rust 的安全收益。** MMIO、页表、IDT、抢占、DMA、未初始化内存都在 `unsafe`/硬件侧；`[建议]` 把 `unsafe` 块写成可审计的小函数并配 safety comment，关键不变量（W^X、能力校验）仍须测试（见 [02 · 架构](../design/02-architecture.md) §10）。

## 2. Rust nightly、`no_std`、target 与链接

**最小骨架（`[建议]`，沿用 [02 · 架构](../design/02-architecture.md) 的 workspace）：** `rust-toolchain.toml`；`.cargo/config.toml`（target-specific `rustflags`，如 `-C relocation-model=static`）；`kernel/hills-kernel/{Cargo.toml, build.rs, linker-x86_64.ld, src/main.rs}`（`#![no_std]`、`#![no_main]`、`#[panic_handler]`、`kmain`、`#[used]` requests）；`crates/hills-abi`（`#[repr(C)]` 启动/ABI 类型）；`tools/xtask`（build/image/QEMU/test）；`boot/limine.conf`。host 可测的纯逻辑另放可独立测试的 crate。

**钉住工具链。** `[建议]` 仓库根提交 `rust-toolchain.toml`，用带日期的 nightly；`rustup show` 验证实际生效版本。示例（日期与组件名在实施时以 `rustup` 实际输出为准）：

```toml
[toolchain]
channel = "nightly-YYYY-MM-DD"
profile = "minimal"
components = ["rust-src", "llvm-tools", "rustfmt", "clippy"]
targets = ["x86_64-unknown-none"]
```

`[事实]` `channel` 支持 `nightly-YYYY-MM-DD`；`components`/`targets` 由 rustup 随 toolchain 安装；rustup 文档建议锁定 nightly 时同时提交 `Cargo.lock`（[rustup Book: Overrides](https://rust-lang.github.io/rustup/overrides.html#the-toolchain-file)）。`rust-src` 只在 `build-std`/自定义 target 时必需，但为 M1 预装可接受。

**M0 首选内置 target。** `[事实]` [`x86_64-unknown-none`](https://doc.rust-lang.org/rustc/platform-support/x86_64-unknown-none.html) 为 Tier 2、无 `std`、无默认 allocator、默认 `kernel` code model、默认关闭 MMX/SSE 等向量/浮点寄存器（soft-float）、无 red zone、panic=abort、输出 ELF；自 Rust 1.62 起由 rustup 提供预编译产物；rustc 文档明确该 target “不支持运行 Rust 测试套件”。[target 规格源码](https://github.com/rust-lang/rust/blob/master/compiler/rustc_target/src/spec/targets/x86_64_unknown_none.rs) 还确认 `linker = "rust-lld"`、`rustc_abi = softfloat` 且禁用一组 SIMD 特性，故 M0 不需要外部 C 链接器。`[建议]` 以 Limine 链接的 Rust 模板 linker script 起步：`ENTRY(kmain)`、`. = 0xffffffff80000000`、`PHDRS` text/rodata/data、按页对齐、`KEEP(*(.requests_start_marker))`/`KEEP(*(.requests))`/`KEEP(*(.requests_end_marker))`、丢弃 `.eh_frame*`/`.note*`；`build.rs` 用 `cargo:rustc-link-arg=-Tlinker-x86_64.ld`，并按模板加 `-C relocation-model=static`（写入 target-specific `rustflags` 以免 CI 与本地漂移；该 target 默认允许 PIE，必须显式核对静态链接）。`[未验证]` 该组合在锁定 nightly 上应读 ELF 段表/入口确认。

**Limine 请求布局。** `[事实]` Limine 在加载镜像中搜索 8 字节对齐的 start/end marker 之间的请求（[limine-protocol](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)）；模板用 `#[used]` + `#[unsafe(link_section = ".requests")]` 放 `BaseRevision`、`FramebufferRequest` 等，marker 放 `.requests_start_marker`/`.requests_end_marker`，并由 linker script `KEEP`；请求还须在会被调用的函数里引用，否则可能被链接器删除。`[建议]` M0 只请求 BaseRevision、BootloaderInfo、HHDM、MemoryMap、ExecutableAddress（对齐 [03 · 启动与平台](../design/03-boot-and-platform.md) §3.2），验收只依赖这些响应 + 串口。

**自定义 target 与 `build-std` 何时引入。** `[事实]` 自定义 target JSON 的属性不稳定、rustc 明确要求“使用自定义 target 时始终钉住编译器”（[rustc Book: Custom Targets](https://doc.rust-lang.org/rustc/targets/custom.html)）；Rust 1.95 起 JSON target 被重新 gate，需要 `-Z unstable-options`，Cargo 提供 `-Z json-target-spec`（[Rust 1.95 release notes](https://doc.rust-lang.org/stable/releases.html)、[Cargo unstable features](https://doc.rust-lang.org/nightly/cargo/reference/unstable.html#build-std)）；OSDev 当前示例在 `.cargo/config.toml` 写 `[unstable] json-target-spec = true`、`build-std = ["core", "compiler_builtins"]`、`build-std-features = ["compiler-builtins-mem"]`（后者提供编译器需要的 `memcpy`/`memset` 等，[OSDev: A Minimal Rust Kernel](https://os.phil-opp.com/minimal-rust-kernel/)）。`build-std` 需要 nightly cargo+rustc、`rustup component add rust-src`，且每个 cargo 调用都要带 `-Z build-std`。`[建议]` M0 不引入；M1 只有确实需要自定义 ABI 或目标特性时才加，并把 `-Zjson-target-spec`/`-Zbuild-std` 收口到 xtask 与 `.cargo/config.toml`，不要散落在 README 命令里。

**panic 与 allocator。** `[事实]` `no_std` 二进制必须自带 `#[panic_handler]`；没有 `std` 时 stack unwinding 不可用，OSDev 用 `[profile.dev]`/`[profile.release]` 的 `panic = "abort"`（`x86_64-unknown-none` 默认已是 abort）；Cargo 默认的 test harness 仍要求 unwind（[Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)）。`[建议]` panic handler 做无分配的串口打印 → 写 `HILLSOS:PANIC` → 写失败退出端口（或 `hlt` 循环），不要“静默 `loop {}`”；`alloc` 在 `x86_64-unknown-none` 上可用但没有默认 allocator，需要 `#[global_allocator]` 和分配失败处理 `#[alloc_error_handler]`（仍是 unstable，[Unstable Book](https://doc.rust-lang.org/unstable-book/language-features/alloc-error-handler.html)）。`[建议]` M0 不用 `alloc`（`Vec`/`Box`/`String` 都不行）；M1 加内核堆时再引入，并给堆设上限、写 OOM 路径测试。

**当前仍需 nightly 的特性（2026-12-19 Unstable Book 事实）：** `custom_test_frameworks`（内核内测试，[条目](https://doc.rust-lang.org/unstable-book/language-features/custom-test-frameworks.html)）、`abi_x86_interrupt`（IDT 的 `extern "x86-interrupt"`，[条目](https://doc.rust-lang.org/unstable-book/language-features/abi-x86-interrupt.html)）、`alloc_error_handler`（有 `alloc` 后，[条目](https://doc.rust-lang.org/unstable-book/language-features/alloc-error-handler.html)）。`[建议]` 把所有 `#![feature(...)]` 集中在 crate 根，升级 nightly 时逐项对照 Unstable Book/release notes；旧教程的特性名不可信，是否仍需要 `#![feature]` 一律以锁定 nightly 的编译器报错和 Unstable Book 为准。

**LLVM 工具。** `[事实]` rustup 组件现名 `llvm-tools`（旧文档与旧工具链常见 `llvm-tools-preview`；[rustup Book: Components](https://rust-lang.github.io/rustup/concepts/components.html) 与 [cargo-binutils README](https://github.com/rust-embedded/cargo-binutils) 均用 `llvm-tools`，实施时以 `rustup component list --installed` 为准）；`cargo-binutils` 不是 Rust 官方项目，只代理 `llvm-objdump`/`llvm-nm`/`llvm-size`/`llvm-objcopy` 等并 demangle，rustup 提醒该组件与工具 CLI 不保证稳定。`[建议]` M0 用它做 ELF/符号/大小检查（`cargo objdump -- --disassemble`、`cargo nm`、`cargo size`），检查结果只作诊断，不把输出格式当 ABI。

## 3. Limine：协议、crate 与镜像

- **定位（事实）。** [Limine README](https://github.com/Limine-Bootloader/Limine/blob/v12.x/README.md)：现代、可移植的 multiprotocol bootloader/boot manager，也是 Limine boot protocol 的参考实现；支持 x86-64 等架构与 UEFI/BIOS、FAT12/16/32 与 ISO9660、MBR/GPT；自 7.x 起使用 SemVer；release 提供 `limine-binary-*` 资产，x86 Windows 的 `limine` host tool 也在二进制发布中。
- **协议（事实）。** [PROTOCOL.md](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)：base revision 0–6，0–5 已 deprecated；可执行文件的段映射到高半区、**≥ `0xffffffff80000000`**（非 relocatable 的内核须自行链接到高半区）；请求以 start/end marker 界定，base revision 2 起 marker 必须被遵守；指针为 64 位并带 HHDM 偏移（另有说明者除外）。`[建议]` Hills 直接锁 Base Revision 6，非 relocatable 静态链接，不使用低半区 relocate/slide。
- **`limine` crate（事实）。** [docs.rs 最新 0.6.5](https://docs.rs/limine/latest/limine/) 提供 entrypoint、memmap、framebuffer、request、file、paging 等模块；[`BaseRevision`](https://docs.rs/limine/latest/limine/struct.BaseRevision.html)：`MAX_SUPPORTED = 6`，`new()` 使用最高支持修订，`is_supported()` 可验证、`actual_revision()` 可观测；未请求时假定 revision 0。crate 与 bootloader 不是同一版本号体系，`[建议]` 成对锁定并做 boot 测试；启动日志打印 bootloader 名称/版本、实际 revision、HHDM、内存 map 摘要。
- **Rust 模板现状（事实，2026-12-19）。** [limine-rust-template](https://github.com/jasondyoungberg/limine-rust-template)（`limine-bootloader/limine-rust-template` 重定向到此；trunk 于 2026-03-16 更新）：`limine = "0.5"`、`channel = "nightly"`（未钉日期）、`v10.x-binary`、`edk2-ovmf-nightly` 由 Makefile 即时 `curl .../latest`；`x86_64-unknown-none` + `RUSTFLAGS="-C relocation-model=static"` + `cargo:rustc-link-arg=-Tlinker-x86_64.ld`；`limine.conf` 为 `timeout: 3`、`protocol: limine`、`kernel_path: boot():/boot/kernel`。`[建议]` 只当可运行参考：它的版本与“latest 下载”**不要照抄**；当前 v12.x 文档、0.6.5 crate 都领先模板，需自行配对验证（`[未验证]`）。模板的 `find target/...` 找二进制方式还受 §9 的 Cargo 目录布局变化影响。
- **镜像组织（官方 USAGE/模板做法，事实）。** UEFI：`BOOT*.EFI` 可拷到 FAT ESP 的 `/EFI/BOOT`；配置查找顺序为 `<EFI app path>/limine.conf`，或 `/EFI/BOOT/limine.conf`（无法确定 EFI app 路径时），随后 `/boot/limine/limine.conf`、`/boot/limine.conf`、`/limine/limine.conf`、`/limine.conf`（[CONFIG.md](https://github.com/Limine-Bootloader/Limine/blob/v12.x/CONFIG.md)）。混合 BIOS/UEFI ISO（[USAGE.md](https://github.com/Limine-Bootloader/Limine/blob/v12.x/USAGE.md)）：把 `limine-uefi-cd.bin`、`limine-bios-cd.bin`、`limine-bios.sys`、`limine.conf`、`EFI/BOOT/BOOTX64.EFI` 与内核放进 root，用 `xorriso -as mkisofs`（`-b <bios-cd>`、`-no-emul-boot -boot-load-size 4 -boot-info-table`、`--efi-boot <uefi-cd>`、`-efi-boot-part --efi-boot-image --protective-msdos-label`）生成 ISO，再 `limine bios-install <iso>`。`[建议]` M0 只需 UEFI 路径：可保留该混合 ISO 命令并用 QEMU/OVMF 以 CD-ROM 启动，或做最简 FAT ESP；自动测试用 `timeout: 0`（CONFIG：为 0 时立即启动选中项、不显示菜单），交互调试另留 `timeout: 3` 版本；`serial: yes` 可让 Limine 自身输出上串口。配置项（`protocol: limine`、`kernel_path`/`path`、`module_path`、`cmdline` 等）一律按锁定版本的 CONFIG.md 书写，不凭记忆。
- **供应链（事实+建议）。** Limine 自 v12 文档支持 Secure Boot（需签名并 enroll 配置哈希）与 opt-in measured boot（TPM）；`[建议]` M0–M2 不启用，但 bootloader 文件必须来自官方 release、带 tag 并做 SHA-256 校验，禁止 `latest`/`git clone` 主分支。OVMF 同样记录包版本或构建来源。

自动测试用的最小 `limine.conf`（字段取自 CONFIG.md/模板；具体路径以实际镜像为准；注释只能单独成行，不能跟在值后面）：

```ini
timeout: 0
serial: yes

/Hills OS
    protocol: limine
    kernel_path: boot():/boot/hills-kernel
```

## 4. QEMU + OVMF：启动、加速与输出

- **版本与固件（事实）。** QEMU 上游最新 11.2.0（2026-12-16，[下载页](https://www.qemu.org/download/)）；Ubuntu 24.04 的 [`qemu-system-x86`](https://packages.ubuntu.com/noble/qemu-system-x86) 为 `1:8.2.2+ds-0ubuntu1.x`，推荐依赖 `ovmf`；Ubuntu `ovmf` 包提供 `/usr/share/OVMF/OVMF_CODE_4M.fd`、`OVMF_VARS_4M.fd`（[文件列表](https://packages.ubuntu.com/noble/amd64/ovmf/filelist)），另有单文件 `/usr/share/ovmf/OVMF.fd`。`[建议]` M0 用发行版包（有安全更新、可记录版本）；需要新版 QEMU 时用固定 digest 的容器或自行构建，并重跑 boot 测试。
- **启动命令草案（`[未验证]`，M0 冒烟项）。**

```bash
# 每轮测试复制一份可写 VARS；不要并行共用同一个 VARS 文件
cp /usr/share/OVMF/OVMF_VARS_4M.fd build/ovmf_vars.fd
qemu-system-x86_64 -machine q35 -m 512M -accel tcg \
  -drive if=pflash,format=raw,unit=0,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
  -drive if=pflash,format=raw,unit=1,file=build/ovmf_vars.fd \
  -cdrom build/hillsos.iso -boot d -display none -no-reboot \
  -serial file:build/serial.log \
  -device isa-debug-exit,iobase=0xf4,iosize=0x04
```

模板的 `run-x86_64` 只挂只读 code pflash（不挂 VARS）；`[未验证]` 该写法在锁定 OVMF 上是否可启动。`[建议]` 采用显式 CODE+VARS 或单文件 `-bios`，选定后在 M0 记录路径与版本。`-device isa-debug-exit` 在 q35 上挂到 ISA bus：q35 的 ICH9 LPC 创建 ISA bus（QEMU 源码 `hw/i386/pc_q35.c`、`hw/isa/lpc_ich9.c`），设备类型存在；`[未验证]` 与 OVMF 的实际组合仍须冒烟确认。

- **加速（事实+建议）。** QEMU 默认使用 TCG（纯模拟）；KVM 在 Linux、WHPX 在 Windows、TCG 跨平台（[QEMU Introduction](https://www.qemu.org/docs/master/system/introduction.html)；[Invocation](https://www.qemu.org/docs/master/system/invocation.html)：`-accel` 默认 tcg，可给多个按序回退）。`[建议]` **CI 和验收基线显式 `-accel tcg`**；开发机 WSL2 若 `/dev/kvm` 可用则加 `-accel kvm` 提速，不可用不影响功能验收；不写任何依赖加速器的代码路径。
- **WHPX（事实）。** QEMU [WHPX 文档](https://www.qemu.org/docs/master/system/whpx.html)：需要 Windows Hypervisor Platform 功能（“启用或关闭 Windows 功能”或 `DISM /online /Enable-Feature /FeatureName:HypervisorPlatform /All`）；x86_64 自 Windows 10 2004 起受测；`-accel whpx`。已知问题：legacy VGA 模式很慢；guest 用 MMX/SSE/AVX 访问 MMIO 不被支持；Windows 10 上 PIC 中断不唤醒 HLT，建议 `-M q35,pic=off` 配 UEFI。`[建议]` 原生 Windows 作备选，WSL2 的 KVM/TCG 是首选；WHPX 的已知限制不属于 M0 验收范围。
- **WSL2 的 KVM（事实+未验证）。** `.wslconfig` 的 `[wsl2] nestedVirtualization` 默认 `true`，启用 WSL2 内再跑 VM，但该键文档注明仅 Windows 11 可用（[Microsoft WSL 高级设置](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)）。进入 WSL 后检查 `/dev/kvm`、`grep -E 'vmx|svm' /proc/cpuinfo`、`qemu-system-x86_64 -accel help`；`[未验证]` 本机是否具备取决于 Windows 版本、BIOS 虚拟化开关与 WSL 版本。
- **输出与显示（事实）。** `-serial dev` 把虚拟串口重定向到 host 字符设备，默认图形模式为 `vc`、非图形模式为 `stdio`；可多次指定，`-serial none` 关闭默认串口；`-display none` 关闭窗口（[QEMU Invocation](https://www.qemu.org/docs/master/system/invocation.html)）。`-no-reboot` 让 guest reboot 变成 QEMU 退出，避免三击故障/坏内核重启死循环；`-no-shutdown` 则让 guest shutdown 时 QEMU 停住而非退出——**不要与 `isa-debug-exit` 同用**。`[建议]` CI 用 `-serial file:` 便于保存/断言；交互用 `-serial stdio`；M0 的唯一验收界面是 COM1，framebuffer 留到后续（[03 · 启动与平台](../design/03-boot-and-platform.md) §3.3）。

## 5. 自动化启动测试与退出机制

- **`isa-debug-exit`（M0 采用）。** `[事实]` OSDev [Testing 一文](https://os.phil-opp.com/testing/)：给 QEMU 传 `-device isa-debug-exit,iobase=0xf4,iosize=0x04`，guest 向该 I/O 端口写入 `value` 会让 QEMU 以 `(value << 1) | 1` 退出；写 `0x10` → 33 作为成功，`0x11` → 35 作为失败（0 会变成 1，无法与 QEMU 自身失败区分；SIGCHLD 语义下 POSIX 只保留低 8 位）。当前 QEMU 源码 [`hw/misc/debugexit.c`](https://github.com/qemu/qemu/blob/master/hw/misc/debugexit.c) 改为 `qemu_system_shutdown_request_with_code(SHUTDOWN_CAUSE_GUEST_SHUTDOWN, (val << 1) | 1)`；[`system/runstate.c`](https://github.com/qemu/qemu/blob/master/system/runstate.c) 在默认 `shutdown=poweroff` 下把 `shutdown_exit_code` 作为进程退出码。**若 `-no-shutdown`/`-action shutdown=pause`，QEMU 会停在 RUN_STATE_SHUTDOWN 而不退出**（[qemu-options](https://github.com/qemu/qemu/blob/master/qemu-options.hx)）。`[未验证]` Ubuntu 24.04 的 QEMU 8.2 与上游 11.2 的退出路径差异，需在 M0 用锁定版本确认。
- **限制（必须写进 runner）。** 仅 QEMU 有此设备，真实硬件/其他 VMM 没有；退出码为奇数，成功不会是 0；bootloader 起不来、配置错或内核死循环时 QEMU 不会自己退出，所以 host 必须有超时；退出码与串口都可能被错误路径“伪造”，必须交叉校验 marker、退出码与 panic 标记，并做负向测试。`[建议]` 退出端口写入只在 `#[cfg(feature = "test-harness")]` 的测试构建中存在，生产内核不包含；`[未验证]` 后续可加 QEMU `pvpanic` 设备 + `-action panic=...` 作第二信号（`-action panic=pause|shutdown|exit-failure|none` 是 QEMU 现有选项），M0 不做。
- **推荐 runner 契约（xtask 或 Python 驱动，`[建议]`）。** 单次 `boot-test`：构造只读镜像 → 起 QEMU（显式 `-accel tcg -display none -no-reboot -serial file:...`，按需 `-D qemu.log -d int,cpu_reset,guest_errors`）→ 等待至超时（如 60 s；超时即杀进程并记失败）→ 读 `serial.log` 与退出码。**通过 ⇔ exit == 33 ∧ 出现 `HILLSOS:BOOT_OK` ∧ 出现测试汇总 `HILLSOS:TEST_RESULT fail=0` ∧ 不出现 `HILLSOS:PANIC`。** 失败时保留 serial/qemu 日志、ISO、kernel ELF 与版本清单。负向用例必须存在：`--inject-panic` 须得 exit=35（或非 33）+ `HILLSOS:PANIC`，`--inject-hang` 须被超时击杀，坏 ISO/坏配置须超时失败；三条都让 runner 返回非 0。日志用显式前缀、机器可解析行（不要依赖颜色/时间戳匹配）。

## 6. 测试分层与 M1/M2 增量

| 层 | 跑在哪 | 做什么 | 判据/频率 |
|---|---|---|---|
| L0 host unit | 开发机 / CI，`tools/xtask test-host`（`cargo test -p <host-testable> --target x86_64-unknown-linux-gnu --locked`） | 不依赖硬件的纯逻辑：buddy/位图、页表索引与地址换算、内存 map 归并、ELF 校验、ABI 编解码 | 秒级；每次 PR 必过 |
| L1 in-guest component | QEMU 测试内核 | `custom_test_frameworks` + `#[test_case]`；串口 `[ok]`/`[failed]`，汇总后写 exit 端口；panic handler 直接失败退出 | 每次 PR；硬件依赖最少 |
| L2 boot/integration | QEMU + OVMF 整机镜像 | 启动里程碑、Limine 响应、异常路径、映射/隔离行为、booting `init` | 每次 PR（TCG）；较慢 |
| L3 手动/夜间 | GDB、KVM、真实硬件（后期） | 单步、竞态压力、硬件兼容 | 夜间/发布前 |

- **`cargo test` 不能直接跑内核 target。** `[事实]` rustc 文档明确 `x86_64-unknown-none` 不支持运行 Rust 测试套件；默认 test harness 依赖 `std`/`test`。`no_std` 内核用 `custom_test_frameworks`：`#![test_runner]` + `#[test_case]` + `#![reexport_test_harness_main = "test_main"]`（[Unstable Book](https://doc.rust-lang.org/unstable-book/language-features/custom-test-frameworks.html)、[OSDev Testing](https://os.phil-opp.com/testing/)）。`[事实]` OSDev 指出 `should_panic` 依赖 unwinding，不适用于 `panic=abort` 的内核，需要自建“预期失败”机制；其做法是把 runner/panic handler 放进库 crate，`main.rs` 与 `tests/*.rs` 各自成为独立可执行文件——对应我们的 L1（组件测试）与 L2（整机测试）。`[建议]` M0 只需 L0+L2；L1 从 M1 开始随异常/内存组件引入。
- **host 单测要显式指定 host target（`[建议]`）。** 若 `.cargo/config.toml` 用 `[build] target = "x86_64-unknown-none"` 设了默认 target，裸 `cargo test --workspace` 会按 bare-metal target 构建测试并失败。host 测试必须 `--target x86_64-unknown-linux-gnu` 且只选 host-testable crate，由 xtask 的 `test-host` 封装，CI 与本地同一条命令；逻辑库可用 `#![cfg_attr(not(test), no_std)]` 让标准 test harness 链接 `std`，内核 bin 保持 `test = false`。
- **`[建议]` 可测试性设计。** 纯逻辑放不依赖硬件的 `no_std` 模块（`hills-abi`、`hills-kernel` 的 `mm::buddy` 等），用 host 单测覆盖；端口 I/O、MSR/CR、APIC、帧来源抽象成小 trait/函数指针，测试里替换为 fake；这样 M1 的 buddy/页表数学不用等 QEMU 就能回归。内核 crate 的 `[[bin]]` 设 `test = false`/`bench = false`（OSDev 建议），避免 `cargo check --all-targets`/rust-analyzer 在 test 模式报 `duplicate lang item panic_impl`。
- **M1 增量（设计对应：GDT/IDT/APIC、帧分配、内核页表与堆）。** host：buddy 分裂/合并/跨区域/耗尽/OOM、对齐与溢出、页表索引、范围校验。L1：GDT/IDT 装载、`int3`/`#UD`/`#PF` 捕获并打印出错 RIP/RSP/CR2、串口格式化、堆 OOM 注入。L2：映射/解除映射与 TLB 刷新、W^X/NX 页故障（写只读代码页、执行 NX 页）、内核栈 guard page、启动摘要（内存统计）；QEMU 日志作失败诊断，不作通过判据。`[建议]`
- **M2 增量（Ring 3、syscall、bootstrap ELF loader、init）。** host：ELF64 头/PHDR 校验（越界、重叠、非法权限、`PT_INTERP` 拒绝）、启动信息 ABI 序列化、错误码映射；L1/L2：`iretq`/`syscall` 往返、用户指针越界→返回错误而非内核 panic、非法 syscall 参数、用户态特权指令→受控终止、地址空间隔离（A 写不到 B）、`init` 装载并输出首条日志作为验收 marker。`[建议]` 预期故障用独立镜像/子测试任务隔离；对参数解析器可做 host 侧 fuzz/属性测试，不把内核整体 fuzz 当 M2 任务。`[未验证]` QEMU `-icount` 之类确定性计时是否值得引入留待 M2 评估。

## 7. GDB、QEMU 日志与串口

- **GDB 远程调试（事实）。** [QEMU GDB usage](https://www.qemu.org/docs/master/system/gdb.html)：`-s` 在 TCP 1234 监听 gdbstub（等价 `-gdb tcp::1234`），`-S` 启动即暂停；`-gdb dev` 可换端口/Unix socket；GDB 侧 `target remote localhost:1234`，`c` 继续；`info reg`、`x/10i $pc`、多核 `info threads` + `set schedule-multiple on`；TCG 宣称无限硬件 breakpoint/watchpoint，其他 accelerator 取决于实现；默认看虚拟地址，物理内存用 `maintenance packet Qqemu.PhyMemMode:1`；并行测试建议 Unix socket（GDB ≥ 9.0）。[GDB 手册: Remote Debugging](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Remote-Debugging.html)。
- **Rust 符号与 pretty printer（建议）。** 工具链自带 `rust-gdb` 包装（`rustup which rust-gdb` 验证，Windows 原生以实测为准），它启动 GDB 并加载 Rust pretty printer；没有它时 `gdb` 仍可用，靠 ELF 的 DWARF 与符号。默认 `dev` profile 的 `debug=true`，直接用 `rust-gdb build/hills-kernel.elf`；调试镜像不要 `strip`。`-S` 会停在固件 reset 向量，可先 `break kmain`/`hbreak *kmain` 再 `continue`，让 OVMF+Limine 跑到内核；`[未验证]` 若 KVM/WHPX 下断点行为不同，改用 TCG 调试。`[建议]` 把可复现的 GDB 命令序列（`-ex` 脚本）写进文档，作为 M0 手工验收项。
- **GDB 安全（事实）。** [QEMU GDB 文档](https://www.qemu.org/docs/master/system/gdb.html)：gdbstub 无认证/加密，连接者可运行 guest 任意代码（TCG 不是安全边界，可能影响 host）；只监听 localhost/受保护 Unix socket，不暴露到不可信网络，CI 不启用 gdbstub。
- **QEMU 日志（事实）。** `-d item1,...` 启用日志项（`-d help` 列当前版本项），`-D logfile` 写文件（默认 stderr）；当前 [`util/log.c`](https://github.com/qemu/qemu/blob/master/util/log.c) 包含 `in_asm`、`out_asm`、`int`、`cpu_reset`、`guest_errors`、`page` 等。`-d int,cpu_reset,guest_errors -D build/qemu.log` 适合抓异常/三击故障/非法设备访问；`-d int`、`-d in_asm` 非常吵，只在需要时打开；`-dfilter` 可按地址过滤。日志是 QEMU/CPU 行为的补充，不是内核控制台，不作为通过判据。`[建议]` 默认失败时开启，通过时关闭。
- **串口（建议）。** M0 内核早期轮询写 COM1（`0x3F8`，16550 兼容 UART；QEMU `-serial stdio` 的默认路径，[OSDev Testing](https://os.phil-opp.com/testing/)），不依赖中断。日志两级：`boot`（版本、Limine revision、HHDM、内存 map 摘要、里程碑）与 `test`（机器可解析的 `HILLSOS:TEST_RESULT`）；panic handler 写 `HILLSOS:PANIC` 后写失败退出码。Limine 自身输出可另开 `serial: yes`，与内核 marker 区分；串口日志由 runner 落盘、CI `if: always()` 上传。

## 8. Windows 主机：WSL2 vs 原生

**推荐：WSL2 + Ubuntu 24.04 LTS 为主环境。** `[建议]`

- **安装与依赖。** 管理员 PowerShell `wsl --install -d Ubuntu-24.04`（[Microsoft WSL 安装文档](https://learn.microsoft.com/en-us/windows/wsl/install)，首次需重启）；随后在 WSL 内 `sudo apt-get install -y build-essential qemu-system-x86 ovmf xorriso mtools gdb python3 curl ca-certificates`，再用 rustup 安装 pinned nightly（Ubuntu 24.04 也可 `apt install rustup`，[rustup 文档](https://rust-lang.github.io/rustup/installation/other.html)）。`build-essential` 的 `cc` 只用于 host 侧 cargo test/xtask 链接，不用于内核本身（内核用 `rust-lld`）。
- **为什么不用原生 Windows 作主路径（事实）。** [rustup 安装文档](https://rust-lang.github.io/rustup/installation/other.html)：Windows 主安装方式 `rustup-init.exe`（MSVC）依赖 Visual Studio 的 C++ 工具与 Windows SDK；GNU 工具链则需 MSYS2。原生还要另装 QEMU（Stefan Weil 构建或 MSYS2）、OVMF 二进制、xorriso、GDB（MSYS2），并启用 Windows Hypervisor Platform（见 §4 WHPX）。WSL2 把这些变成一条 apt 命令，且 Limine 官方脚本/`xorriso` 流程按 POSIX 假设写。
- **WSL2 注意。** `.wslconfig` 位于 `%UserProfile%\.wslconfig`，改动后 `wsl --shutdown` 再进；nestedVirtualization/KVM 检查见 §4，没有就 TCG。`[建议]` 源码可以留在 `D:\project\hillsos`，但 WSL 经 `/mnt/d` 访问 Windows 盘 I/O/inotify 慢、权限与大小写行为不同：在 WSL ext4 里 clone/work，或至少把 `CARGO_TARGET_DIR` 放到 Linux 文件系统；不要让原生 Windows cargo 与 WSL cargo 共用同一个 `target/`。
- **容器（建议）。** 需要完全复现 CI 时用 `ubuntu:24.04@sha256:<digest>` + 固定 apt 包/工具链（CI 同款，显式 `-accel tcg`）；Docker Desktop/WSL2 后端通常无 KVM，容器不是主调试环境，调试仍在 WSL2 + `rust-gdb` 做。`[未验证]` 若宿主安排允许，可把 KVM 设备暴露进容器做可选加速任务。
- **原生 Windows 备选清单（若 WSL 不可用）。** rustup MSVC + VS Build Tools（C++ 工具、Windows SDK）；QEMU Windows 安装包（qemu.weilnetz.de）或 MSYS2 的 `mingw-w64-x86_64-qemu`（[QEMU 下载页](https://www.qemu.org/download/)）；OVMF 固定构建；MSYS2 的 xorriso/mtools/gdb；WHPX 按 §4 启用。全部显式记录版本；CI 仍走 Linux TCG，不依赖 Windows 本地结果。

## 9. 可复现构建、CI 与供应链

- **锁定与记录（建议）。** 提交 `rust-toolchain.toml`（日期 nightly + components + target）、`Cargo.lock`、`.cargo/config.toml`（target/rustflags/`[unstable]` 集中化）；[Cargo Book](https://doc.rust-lang.org/cargo/guide/cargo-toml-vs-cargo-lock.html) 建议提交 `Cargo.lock`，CI 用 `--locked`（lock 缺失或解析会改变时报错）、`--frozen`（=`--locked`+`--offline`，[cargo-build](https://doc.rust-lang.org/cargo/commands/cargo-build.html)）。Limine 用带 tag 的 release 资产并做 SHA-256；OVMF 记 `dpkg-query -W ovmf` 或固定 EDK2 build 哈希；QEMU/GDB/xorriso 记版本；`tools/xtask` 每次构建写 `build/manifest.txt`：`rustc -Vv`、`cargo -V`、QEMU/GDB/xorriso 版本、Limine/OVMF 来源与哈希、依赖树、git rev、产物 SHA-256。需要离线/审计构建时用 [`cargo vendor`](https://doc.rust-lang.org/cargo/commands/cargo-vendor.html) 固化 crates.io/git 依赖（按输出配置 source replacement）；容器用 digest，并记录 apt 包版本（仅 `apt-get install` 不构成版本锁）。
- **位级可复现（M1+ 目标，非 M0 验收）。** `[事实]` [`--remap-path-prefix FROM=TO`](https://doc.rust-lang.org/rustc/remap-source-paths.html) 可移除构建路径，但只是 best-effort，linker 生成的路径不受影响；[`SOURCE_DATE_EPOCH`](https://reproducible-builds.org/specs/source-date-epoch/) 是标准化时间戳，xorriso 支持用它固定 ISO 时间相关字段（见 xorriso 手册的 reproducibility 段）。`[建议]` M0 只要求“输入可追溯 + 两次构建行为一致”；M1 再做两次 clean build 的 ELF/ISO 哈希对比；位级一致还需固定 build-id、ISO 时间、文件 mtime/排序等（`[未验证]` 完整清单）。
- **Cargo 产物定位（事实）。** Rust 1.100.0（2026-11-12）更改了 Cargo 中间产物目录布局，并声明该布局不是稳定接口，建议工具通过 [Cargo JSON 消息](https://doc.rust-lang.org/stable/cargo/reference/external-tools.html#json-messages) 定位产物（[release notes](https://doc.rust-lang.org/stable/releases.html)）。模板 GNUmakefile 的 `find target/...` 方式须在锁定 nightly 上实测；`[建议]` xtask 用 `cargo build --message-format=json-render-diagnostics` 取 `executable`，或至少验证固定最终路径并快速失败。

**CI 草案（GitHub Actions；`<sha>` 是实施时填入的完整 commit SHA，不是事实值）：**

```yaml
name: ci
on: [push, pull_request]
permissions: { contents: read }
concurrency: { group: "ci-${{ github.ref }}", cancel-in-progress: true }
jobs:
  boot-test:
    runs-on: ubuntu-24.04            # 不写 -latest；不用 ubuntu-slim（容器型，低层内核特性受限）
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@<sha>
      - run: rustup show             # 预装 rustup 会读取 rust-toolchain.toml 并安装 pinned nightly
      - run: sudo apt-get update && sudo apt-get install -y qemu-system-x86 ovmf xorriso mtools gdb
      - run: ./tools/xtask test-host    # host target；设了 bare-metal 默认 target 时不能裸跑 cargo test --workspace
      - run: cargo build --release --locked
      - run: ./tools/ci/boot-test.sh # 显式 -accel tcg；校验 serial marker + exit 33 + 超时
      - uses: actions/upload-artifact@<sha>
        if: always()
        with: { name: boot-logs, path: build/logs/ }
```

- **为什么 CI 用 TCG（事实+建议）。** [GitHub 文档](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners)明确：“嵌套虚拟化在使用 runner 时技术上可行，但不受官方支持；任何嵌套 VM 的使用都是实验性的，风险自负，不保证稳定性/性能/兼容性。”[runner 参考](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) 还说明 `ubuntu-slim` 是容器型、低层内核特性不可用。`[建议]` 必过门禁只跑显式 `-accel tcg`，不依赖 `/dev/kvm`（即使某些镜像/日期上可用）；KVM 用自托管或支持 nested-virt 的 runner 作可选作业。固定 `ubuntu-24.04`，记录 runner image 版本；`[未验证]` GitHub 的 workflow dependency lockfile 功能在当前仓库可用性，先在测试仓库验证。
- **CI 安全与供应链（事实+建议）。** [GitHub Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)：给 `GITHUB_TOKEN` 最小权限（`contents: read` 起步）；action 依赖优先用 workflow dependency lockfile，否则钉完整 commit SHA（tag 可移动）；不要对不受信任 PR 用 `pull_request_target`/`workflow_run` 检出代码；不可信输入经环境变量传入而非拼进脚本；公开仓库不要用自托管 runner。`[建议]` 仅用必要 action（`actions/checkout`、`actions/upload-artifact`）并钉 SHA，加 Dependabot / `cargo audit` / `cargo deny` 定期扫描；CI 不授予 secrets、不启 gdbstub；缓存只缓存 `~/.cargo/registry`，key 含 `Cargo.lock`+toolchain+runner（不要缓存 `target/` 作为唯一构建证据）；对 PR 验证用 `pull_request`（不要为了拿 secrets 改用 `pull_request_target`），配合顶层最小 `permissions` 即可跑构建与 boot 测试。

## 10. M0 最小可行工具链与验收标准

**清单（`[建议]`；具体版本在 M0 实施时锁定并写入 `build/manifest.txt`）：**

| 类别 | 组件 | 锁定/说明 |
|---|---|---|
| 主机 | WSL2 Ubuntu 24.04 x86_64 | `build-essential`、`python3`、`gdb`、`qemu-system-x86`、`ovmf`、`xorriso`、`mtools`、`curl`、`ca-certificates`；记录 apt 版本 |
| Rust | rustup + 日期 nightly `rust-toolchain.toml` | components `rust-src`、`llvm-tools`、`rustfmt`、`clippy`（按实际组件名核对）；target `x86_64-unknown-none`；`rustup show` 验证；选一个这些组件均存在的 nightly（components-history） |
| 构建 | Cargo workspace：`kernel/hills-kernel`、`crates/hills-abi`、`tools/xtask` | `edition = "2024"`；`Cargo.lock` 提交；`--locked`；内核 bin `test = false`/`bench = false` |
| 依赖 | `limine` crate（精确锁版本，如 0.6.x） | 起步只加这一个外部依赖；不用 `alloc`/`x86_64`/`uart_16550` 等，需要时逐项评审 |
| 引导 | Limine 官方二进制 release（tag 如 `v12.x` 当时最新） | 从 release 资产取并校验 SHA-256；`BaseRevision` 与 crate 成对实测；不用模板的 `v10.x-binary`/`latest` |
| 镜像 | `limine.conf`（`protocol: limine`、高半区 kernel ELF、`timeout: 0`）+ `BOOTX64.EFI` | 打包方式参照 USAGE/模板并固定；启动日志含 revision/版本 |
| 固件 | Ubuntu `ovmf`（CODE_4M + 每轮复制 VARS，或单文件 `OVMF.fd`） | 固定路径并写入 manifest；不并行共用 VARS |
| 执行 | QEMU `q35`、`-accel tcg`、`-display none`、`-serial file:...`、`-no-reboot` | 显式 `-accel tcg`；`isa-debug-exit` 成功码 33；不传 `-no-shutdown` |
| 测试 | `isa-debug-exit` + COM1 串口 marker + runner 超时 + 负向用例 | xtask/Python 薄封装；不引入第三方测试框架 |
| 调试 | GDB/`rust-gdb` + `-s -S`；`-d int,cpu_reset,guest_errors -D` | 手工验收；不进 CI 门禁 |

**M0 验收清单（DoD，`[建议]`；全部满足才可宣布 M0 完成）：**

1. 全新 WSL2 Ubuntu 24.04 上按文档（或 `tools/xtask bootstrap`）安装成功；`rustup show` 显示锁定 nightly 与组件；`rustc -Vv`、`Cargo.lock` 入库。
2. `cargo build --locked` 产出 `hills-kernel` ELF：64 位 ELF、入口 `kmain`、链接于 ≥ `0xffffffff80000000`、`.requests`/起止 marker 保留（`cargo nm`/`readelf`/`cargo objdump` 可查）、无未解析符号。
3. 一条命令完成镜像构建并在 `qemu-system-x86_64 -machine q35 -accel tcg` + OVMF 下自动启动（`timeout: 0`、`-display none`、`-serial file:`），无需交互。
4. 串口出现 `HILLSOS:BOOT_BEGIN`、Limine 实际 base revision（6）与 bootloader 版本、HHDM 基址、内存 map 摘要、`HILLSOS:BOOT_OK`；QEMU 以 33 退出；runner 返回 0 且在超时内。
5. 负向全为红：panic 注入 → `HILLSOS:PANIC` 且 exit 35（或非 33）、runner 非 0；hang 注入（`loop {}`）→ 超时终止且 runner 非 0；坏 ISO/坏 `limine.conf` → 超时失败且日志保留。
6. `tools/xtask test-host` 的 host 单测全部通过（显式 host target）；M0 至少覆盖 BootInfo/内存 map 解析等纯逻辑，不允许“0 个测试的绿色”。
7. 手工 GDB 验收：`-s -S` 启动 → `rust-gdb build/hills-kernel.elf` → `target remote :1234` → `kmain` 处断下 → `continue` 后仍输出 `HILLSOS:BOOT_OK` 并 exit 33；命令记录进 docs。
8. GitHub Actions `ubuntu-24.04` 上 TCG CI 绿，连续运行两次均绿；artifact 含 kernel ELF、ISO、serial.log、qemu.log、manifest 与版本清单；干净环境（新 WSL2 或容器）可重建。
9. 版本清单归档：Rust nightly 日期与 commit、`Cargo.lock` 精确版本、Limine tag+SHA-256、OVMF 包版本、QEMU/GDB/xorriso 版本、git commit、产物 SHA-256；构建路径无 `latest`/手改/隐式环境。
10. 明确**不做**（M0）：KVM/WHPX 必须可用、framebuffer 文本控制台、allocator/`alloc`、IDT/异常、SMP、真实硬件、位级可复现 ISO、Secure Boot/measured boot——各自在后续里程碑验收。

## 11. 风险与未验证事项

- **本研究未执行任何构建/启动命令**（当前 Windows 主机无 Rust/QEMU）。所有命令、路径、退出码行为须在 M0 冒烟时按锁定版本确认；本文不是“已验证配方”。
- **nightly 日期未选择；组件名需核对。** `rustup` 组件现在是 `llvm-tools` 还是兼容 `llvm-tools-preview`、该日期是否有 `rust-src`/`clippy`/`rustfmt`，以 `rustup component list` 与 components-history 为准。
- **Limine 组合未验证：** crate 0.6.5 与 Limine v12.x 的 Base Revision 6 配对、`BaseRevision::is_supported()` 行为、模板的 linker script/`relocation-model=static` 在锁定 nightly 上是否仍可链接。模板版本落后（0.5 / v10.x-binary / 无日期 nightly / latest OVMF），不可直接照抄。
- **QEMU/OVMF：** q35 + OVMF + `isa-debug-exit` 实际可用性；OVMF CODE-only vs VARS/单文件 `-bios` 的启动与变量行为；QEMU 8.2 与 11.x 的 `debugexit` 退出路径差异；POSIX 8-bit 退出码截断；Windows 进程退出码（原生路径）；`-no-shutdown`/`-action shutdown=pause` 的冲突；`-d` 日志项名称以锁定版本 `-d help` 为准。
- **WSL2/KVM 与 WHPX 未验证：** `/dev/kvm` 取决于 Windows 11、BIOS 虚拟化、WSL 版本；`.wslconfig` 的 `nestedVirtualization` 文档标注仅 Windows 11。若不满足，TCG 仍满足验收，只是慢。
- **Cargo 1.100+ 目录布局变化**可能使模板脚本/硬编码路径失效；用 JSON 消息或验证过的路径。`json-target-spec`/`build-std` 在 2026 年仍变动，日后若引入自定义 target 要重新核对。
- **CI 能力与供应链：** GitHub-hosted KVM/nested-virt 不保证；workflow lockfile 功能可用性待验证；`limine` crate、Limine/Ovmf 二进制与第三方 action 均为供应链面；`cargo audit/deny` 的工具与规则需另行钉版本。
- **安全边界：** gdbstub 无认证；`isa-debug-exit` 仅测试构建；`ovmf`/`limine` 是信任根的一部分；M0 不启用 Secure Boot/measured boot，文档与版本说明中要明示（与 [01 · 愿景与范围](../design/01-vision-and-scope.md) 一致）。

## 12. 参考资料（关键页面均于 2026-12-19 实际打开/读取；按主题分组）

1. **Rust Reference：** [External blocks / ABI](https://doc.rust-lang.org/reference/items/external-blocks.html) · [Type layout](https://doc.rust-lang.org/reference/type-layout.html)
2. **Rust Edition Guide 2024：** [Unsafe extern blocks](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-extern.html) · [Unsafe attributes](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-attributes.html)
3. **rustc Book：** [`x86_64-unknown-none`](https://doc.rust-lang.org/rustc/platform-support/x86_64-unknown-none.html) · [target 规格源码](https://github.com/rust-lang/rust/blob/master/compiler/rustc_target/src/spec/targets/x86_64_unknown_none.rs) · [Custom Targets](https://doc.rust-lang.org/rustc/targets/custom.html) · [Codegen Options](https://doc.rust-lang.org/rustc/codegen-options/index.html) · [Remap source paths](https://doc.rust-lang.org/rustc/remap-source-paths.html)
4. **Cargo Book：** [Unstable Features（build-std / build-std-features / json-target-spec）](https://doc.rust-lang.org/nightly/cargo/reference/unstable.html#build-std) · [cargo build（--locked/--offline/--frozen）](https://doc.rust-lang.org/cargo/commands/cargo-build.html) · [Cargo.toml vs Cargo.lock](https://doc.rust-lang.org/cargo/guide/cargo-toml-vs-cargo-lock.html) · [Profiles](https://doc.rust-lang.org/cargo/reference/profiles.html) · [cargo vendor](https://doc.rust-lang.org/cargo/commands/cargo-vendor.html) · [External tools / JSON messages](https://doc.rust-lang.org/stable/cargo/reference/external-tools.html)
5. **rustup Book：** [Overrides / toolchain file](https://rust-lang.github.io/rustup/overrides.html#the-toolchain-file) · [Components](https://rust-lang.github.io/rustup/concepts/components.html) · [Other installation methods（Windows/MSVC 前置）](https://rust-lang.github.io/rustup/installation/other.html)
6. **Unstable Book：** [custom_test_frameworks](https://doc.rust-lang.org/unstable-book/language-features/custom-test-frameworks.html) · [alloc_error_handler](https://doc.rust-lang.org/unstable-book/language-features/alloc-error-handler.html) · [abi_x86_interrupt](https://doc.rust-lang.org/unstable-book/language-features/abi-x86-interrupt.html)
7. **Rust Release Notes：** [1.95.0（JSON target gate）/ 1.100.0（Cargo 目录布局）等](https://doc.rust-lang.org/stable/releases.html)
8. **Rust OSDev（Writing an OS in Rust）：** [A Freestanding Rust Binary](https://os.phil-opp.com/freestanding-rust-binary/) · [A Minimal Rust Kernel](https://os.phil-opp.com/minimal-rust-kernel/) · [Testing](https://os.phil-opp.com/testing/)
9. **Limine：** [README v12.x](https://github.com/Limine-Bootloader/Limine/blob/v12.x/README.md) · [USAGE.md](https://github.com/Limine-Bootloader/Limine/blob/v12.x/USAGE.md) · [CONFIG.md](https://github.com/Limine-Bootloader/Limine/blob/v12.x/CONFIG.md) · [limine-protocol PROTOCOL.md](https://github.com/Limine-Bootloader/limine-protocol/blob/trunk/PROTOCOL.md)
10. **limine crate / 模板：** [docs.rs/limine 0.6.5](https://docs.rs/limine/latest/limine/) · [BaseRevision](https://docs.rs/limine/latest/limine/struct.BaseRevision.html) · [limine-rust-template](https://github.com/jasondyoungberg/limine-rust-template)
11. **QEMU 文档：** [GDB usage](https://www.qemu.org/docs/master/system/gdb.html) · [Windows Hypervisor Platform](https://www.qemu.org/docs/master/system/whpx.html) · [Introduction（accelerators）](https://www.qemu.org/docs/master/system/introduction.html) · [Invocation（-serial/-d/-D/-no-reboot）](https://www.qemu.org/docs/master/system/invocation.html) · [Download](https://www.qemu.org/download/)
12. **QEMU 源码（master）：** [hw/misc/debugexit.c](https://github.com/qemu/qemu/blob/master/hw/misc/debugexit.c) · [system/runstate.c](https://github.com/qemu/qemu/blob/master/system/runstate.c) · [util/log.c](https://github.com/qemu/qemu/blob/master/util/log.c) · [qemu-options.hx](https://github.com/qemu/qemu/blob/master/qemu-options.hx) · [hw/i386/pc_q35.c](https://github.com/qemu/qemu/blob/master/hw/i386/pc_q35.c) · [hw/isa/lpc_ich9.c](https://github.com/qemu/qemu/blob/master/hw/isa/lpc_ich9.c)
13. **GDB：** [Debugging Remote Programs](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Remote-Debugging.html)
14. **GitHub Actions：** [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) · [GitHub-hosted runners](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners) · [GitHub-hosted runners reference](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) · [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
15. **Microsoft WSL：** [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install) · [Advanced settings（nestedVirtualization）](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)
16. **Ubuntu 包：** [qemu-system-x86 (noble)](https://packages.ubuntu.com/noble/qemu-system-x86) · [ovmf 文件列表 (noble)](https://packages.ubuntu.com/noble/amd64/ovmf/filelist)
17. **其他：** [cargo-binutils](https://github.com/rust-embedded/cargo-binutils) · [SOURCE_DATE_EPOCH 规范](https://reproducible-builds.org/specs/source-date-epoch/) · [xorriso 手册（reproducibility）](https://man.archlinux.org/man/xorriso.1.en)
