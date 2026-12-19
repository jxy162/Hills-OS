# ADR-0004 · Rust nightly（固定日期）与 M0 工具链

- **状态：** Baseline（Phase 0 设计基线）
- **日期：** 2026-12-19
- **相关：** [工具链研究](../research/04-toolchain-testing-debugging.md) · [08 · 测试与运维](../design/08-testing-and-operations.md) · [09 · 路线图](../design/09-roadmap.md)

## 背景

内核与用户态需要一个能提供内存/并发安全、可做底层控制、并有足够 OS 开发生态的语言。C/C++ 的 OS 教程、ABI 与调试经验更成熟；Rust 的 ownership/类型系统能消除大量安全代码中的内存错误，并把必须人工审计的 `unsafe`（MMIO、页表、上下文切换、DMA）集中到小块；但 Rust 的底层特性仍依赖 nightly，ABI 不稳定，工具链/教程也会漂移。

当前开发主机是 Windows，且没有安装 C/Rust/QEMU 工具链；M0 需要可复现的工具链与 CI。

## 决定

- 内核与用户态主要使用 **Rust**（edition 2024；`no_std` 内核；少量 `global_asm!`/汇编用于入口与上下文切换）；不引入 C/C++ 作为 M0 的必要依赖。
- 内核和用户态工具链以**带日期的 nightly** 锁定在 `rust-toolchain.toml`；`Cargo.lock` 提交；升级作为独立变更并跑完整测试。nightly 特性只按锁定编译器与 Unstable Book 核实后使用，不追新。
- **M0 使用内置 `x86_64-unknown-none` target，不自定义 target JSON、不使用 `-Z build-std`**：该 target 无 `std`、默认 kernel code model、无 red zone、关闭 MMX/SSE（soft-float）、panic=abort，且默认链接器为随 Rust 分发的 `rust-lld`；M0 不需要 C 编译器来链接内核，也不使用 `alloc`。
- 若 M1+ 确实需要自定义 target 或 `build-std`，再以单独的 ADR 引入，并把不稳定选项集中到 xtask/`.cargo/config.toml`，不得散落。
- 主开发环境：**WSL2 Ubuntu 24.04**（或等价 Linux 容器）；CI：`ubuntu-24.04` + QEMU **TCG**。原生 Windows（MSVC + WHPX）作为备选，不进入验收门禁。
- 依赖策略：M0 只引入 `limine` crate（精确锁定并实测配对）；新增第三方依赖需说明用途、审 `build.rs`/`unsafe`、记录许可证与版本。工具链/Limine/OVMF/QEMU 版本写入构建清单。

## 备选方案与取舍

| 方案 | 优点 | 不选的原因 |
|---|---|---|
| C + GNU 工具链 | OSDev/Linux/xv6 资料最多；ABI 稳定 | 内存安全依赖纪律；错误更难在编译期隔离；与希望探索的 Rust 内核生态不符 |
| C++ | 生态成熟；可做零成本抽象 | freestanding 下要裁剪异常/RTTI，复杂度高；安全性仍依赖纪律 |
| Rust stable + C 入口 | 稳定工具链 | 内核所需特性（如 `abi_x86_interrupt`、custom test frameworks）仍依赖 nightly；M0 无法用 stable 完成 IDT 等 |
| 自定义 target / `build-std`（M0） | 完全控制目标特性 | 版本敏感、增加 M0 工具链风险；内置 target 已覆盖 M0 需求 |
| 原生 Windows 主环境 | 不用 WSL | rustup 需 MSVC 工具/SDK、QEMU/OVMF/xorriso/GDB 安装分散；WHPX 有已知限制；Linux 容器可复现性更好 |

## 后果

**接受：** nightly 与 Rust 底层特性的版本依赖；需要固定日期、组件与锁文件；WSL2/容器环境；Rust ABI 不稳定，跨边界必须 `repr(C)`/显式约定；LLVM 工具与部分 crate 行为可能漂移。

**获得：** 内存安全默认值、优秀的零成本抽象/类型系统、`unsafe` 局部化、统一的工具链（rustup/rust-lld）、容易在 Linux CI 复现。

**风险：** nightly 回归/组件缺失（如 `llvm-tools` 名称）、Cargo 产物目录结构变化（Rust 1.100+）、Limine crate/模板不匹配、Cargo 裸 `test` 按裸机 target 失败。缓解：日期锁定、`--locked`、xtask 用 JSON 消息定位产物、host 测试显式 `--target x86_64-unknown-linux-gnu`、M0 冒烟与清单。

## 验证与复核

- M0：固定 nightly 下 `cargo build --locked` 产出高半区 ELF；`rustup show`/`rustc -Vv`/所有版本进 manifest；WSL2 干净环境 + CI 连续两次通过；`cargo xtask test-host` 有真实测试。
- 引入任何自定义 target/`build-std`/C 代码/新系统依赖时重新评估本 ADR。
- 每次升级 nightly 或 Limine 相关依赖跑完整启动测试并记录。
