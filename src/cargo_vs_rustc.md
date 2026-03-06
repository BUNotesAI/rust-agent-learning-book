# cargo 和 rustc 的区别 (Cargo vs Rustc)

cargo 和 rustc 的关系可以理解成：<mark>cargo 是"项目管理工具"，rustc 是"真正干活的编译器"</mark>。

```mermaid
flowchart TB
    Dev["👤 开发者"] -->|"cargo build / run / test"| Cargo
    Dev -.->|"也可以直接调用（少见）"| Rustc

    Cargo["🔧 cargo<br>构建系统 + 包管理器"]
    Rustc["⚙️ rustc<br>底层编译器"]

    Cargo -->|"解析 Cargo.toml → 下载依赖 → 决定编译参数"| Rustc
    Rustc --> Output["📦 可执行文件 / 库"]

    style Dev fill:#fff9c4,stroke:#f9a825,color:#333
    style Cargo fill:#e3f2fd,stroke:#1565c0,color:#333
    style Rustc fill:#fce4ec,stroke:#c62828,color:#333
    style Output fill:#e8f5e9,stroke:#2e7d32,color:#333
    linkStyle default stroke:#999,stroke-width:2px
```

## rustc 是底层编译器

`rustc` 类似于 C 里的 `gcc` / `clang`，直接把一个或多个 `.rs` 文件编译成可执行文件或库。

比如最原始的方式：

```bash
rustc main.rs
./main   # 直接运行
```

特点是：

- 直接面向单个（或少量）源文件；
- 不帮你管理依赖版本、构建目录等；
- 更接近"裸"编译器，用的人相对少，多数时候是工具链内部在调用它。

> [!NOTE]
> 日常开发中你几乎不会直接用 `rustc`。它主要在工具链内部被 cargo 调用，或者用于编译单个文件的快速实验。

## cargo 是构建系统 + 包管理器

`cargo` 自己不编译代码，它调用 `rustc` 来编译，但在外面帮你做一大堆"工程化"的事情：

- 管理项目结构（`src/` 目录、`Cargo.toml` 等）；
- 管理依赖（`[dependencies]`，从 crates.io 下载第三方库）；
- 管理构建模式（debug / release），输出统一放到 `target/` 目录；
- 提供常用命令：`cargo build`、`cargo run`、`cargo check`、`cargo test`、`cargo doc` 等。

常用命令示例：

| 命令 | 作用 |
|------|------|
| `cargo new hello_cargo` | 创建项目骨架（目录 + Cargo.toml + main.rs + git init） |
| `cargo build` | 构建项目，cargo 解析 `Cargo.toml`，决定编译参数，调用 `rustc`，输出到 `target/debug` |
| `cargo run` | 相当于 `cargo build` + 运行 `target/debug/hello_cargo` |
| `cargo check` | 只做编译检查，不生成可执行文件（<mark>开发时最常用，比 build 快得多</mark>） |

## 实际怎么选用？

> [!TIP]
> 简单判断：只要项目有 `Cargo.toml`，就用 cargo。只有写单文件实验时才考虑直接 `rustc`。

- 写一两个文件、做最基础的尝试，可以直接 `rustc main.rs`。
- 一旦是"正常项目"（有依赖、多文件、要经常改动），就应该用 cargo：
  - 启项目：`cargo new` / `cargo init`
  - 开发时：`cargo check`、`cargo run`
  - 发布时：`cargo build --release`

> [!IMPORTANT]
> **一句话总结**：rustc 是编译器核心；cargo 是围着 rustc 的工程化外壳，用来管理项目和依赖，大部分时候你只直接跟 cargo 打交道。

> **Keywords**: cargo, rustc, compiler, build system, package manager, `Cargo.toml`, `cargo build`, `cargo run`, `cargo check`, crates.io
