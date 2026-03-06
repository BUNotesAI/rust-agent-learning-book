# expect 的用法与使用场景 (Result::expect)

```mermaid
flowchart TB
    R["Result&lt;T, E&gt;"] -->|"Ok(t)"| OK["返回 T 值"]
    R -->|"Err(e)"| ERR["panic! 并打印 msg + e"]

    OK --> USE["继续使用 T"]
    ERR --> CRASH["程序终止"]

    style R fill:#e8eaf6,stroke:#3f51b5,color:#333
    style OK fill:#e8f5e9,stroke:#4caf50,color:#333
    style ERR fill:#fce4ec,stroke:#e53935,color:#333
    style USE fill:#f5f5f5,stroke:#9e9e9e,color:#333
    style CRASH fill:#f5f5f5,stroke:#9e9e9e,color:#333
    linkStyle default stroke:#999,stroke-width:2px
```

`expect` 的语义就是 **"I expect this should succeed"** — 我预期这里应该成功。如果成功（`Ok`），取出里面的值；如果失败（`Err`），说明发生了你认为不该发生的事，程序带着你给的消息 panic。

这就是为什么 `expect` 在测试代码里读起来特别自然 — 测试本来就是在断言"应该怎样"：

```rust,ignore
let result = parse(input).expect("parsing should succeed");
//                         ^^^^^^^ 就是在说"应该成功"
```

如果你写过 JavaScript 测试，这个语义你一定不陌生 — Chai 和 Jest 的断言用的就是同样的词：

```javascript,ignore
// Chai — should 风格
result.should.equal(42);

// Chai / Jest — expect 风格
expect(result).toBe(42);
```

`expect` 和 `should` 在测试框架里是**同一个语义**。Rust 的 `Result::expect` 用的是完全一样的直觉：我预期这里应该成功。

而如果你写 `expect` 时对 "should" 没有信心，那就说明这里不该用它，而该用 `?` 或 `match` 来处理错误。

## 源码解读

直接看标准库中 `Result::expect` 的实现：

```rust,ignore
pub fn expect(self, msg: &str) -> T
where
    E: fmt::Debug,
{
    match self {
        Ok(t) => t,
        Err(e) => unwrap_failed(msg, &e),
    }
}
```

逐行拆解：

| 代码 | 含义 |
|------|------|
| `self` (非 `&self`) | 消耗 `Result` 的所有权，调用后原值不可再用 |
| `msg: &str` | 你提供的错误上下文，panic 时会打印 |
| `where E: fmt::Debug` | 要求错误类型可以 debug 打印 |
| `Ok(t) => t` | 成功时拆开 `Ok`，返回内部的 `T` |
| `Err(e) => unwrap_failed(msg, &e)` | 失败时调用 `unwrap_failed` 触发 panic |

`unwrap_failed` 的实现也很直接：

```rust,ignore
fn unwrap_failed(msg: &str, error: &dyn fmt::Debug) -> ! {
    panic!("{msg}: {error:?}")
}
```

返回类型 `-> !` 是 Rust 的 **never type**，表示这个函数永远不会正常返回 — 它一定会 panic。

## expect vs unwrap

两者的核心逻辑完全一样，唯一区别是 **panic 消息的可读性**：

```rust
# use std::fs::File;
# fn main() {
// unwrap — panic 消息模糊
// panic: called `Result::unwrap()` on an `Err` value: Os { code: 2, ... }
// let f = File::open("config.toml").unwrap();

// expect — panic 消息说明了「为什么你认为不该失败」
// panic: config.toml 应该存在于项目根目录: Os { code: 2, ... }
// let f = File::open("config.toml").expect("config.toml 应该存在于项目根目录");
# }
```

> [!TIP]
> `expect` 的消息应该写成**肯定句**，解释你的预期，而不是描述错误。
> - ✅ `"config file should exist in project root"`
> - ❌ `"failed to open config file"`
>
> 因为 panic 输出会是：`你的消息: 实际错误`，肯定句读起来更自然。

## 使用场景

### 1. 程序初始化 — 缺了就没法跑

```rust,ignore
use std::env;

let db_url = env::var("DATABASE_URL")
    .expect("DATABASE_URL 环境变量必须设置");

let port: u16 = env::var("PORT")
    .unwrap_or_else(|_| "8080".to_string())
    .parse()
    .expect("PORT 应该是有效的端口号");
```

启动时如果关键配置缺失，直接 panic 是合理的，程序无法继续。

### 2. 逻辑上不可能失败 — 硬编码值

```rust
fn main() {
    let n: i32 = "42".parse().expect("hardcoded value");
    println!("parsed: {n}");

    let addr: std::net::IpAddr = "127.0.0.1".parse().expect("valid IP literal");
    println!("addr: {addr}");
}
```

你作为开发者确信这些值是合法的，`expect` 的消息记录了你的判断依据。

### 3. 原型和快速开发 — 先跑起来再说

```rust,ignore
fn main() {
    let content = std::fs::read_to_string("data.json")
        .expect("read data.json");

    let parsed: serde_json::Value = serde_json::from_str(&content)
        .expect("parse JSON");

    println!("{parsed:#?}");
}
```

快速验证想法时，`expect` 比写完整的错误处理快得多。它的角色类似于 `// TODO: handle error properly` — 先占位让代码跑起来，后续替换为 `?` 操作符。但比 `// TODO` 更好的是：如果你忘了改回来，出错时它会 panic 并告诉你哪里有问题，而不是静默忽略。

### 4. 测试代码 — 失败就是 bug

```rust
#[test]
fn test_parse_config() {
    let config = parse_config("test_config.toml")
        .expect("test config should be valid");
    assert_eq!(config.name, "test");
}

# fn parse_config(_path: &str) -> Result<Config, String> {
#     Ok(Config { name: "test".to_string() })
# }
# struct Config { name: String }
# fn main() {}
```

测试中如果准备数据就失败了，说明测试环境有问题，直接 panic 暴露问题。

## 什么时候不该用 expect

当错误是**可预期的**（用户输入、网络请求、文件操作），应该优雅处理而不是 panic：

```rust
fn main() {
    let user_input = "abc";

    // ❌ 用户输入可能出错，不该 panic
    // let age: i32 = user_input.parse().expect("invalid age");

    // ✅ 用 match 处理
    match user_input.parse::<i32>() {
        Ok(age) => println!("年龄: {age}"),
        Err(_) => println!("请输入有效数字"),
    }
}
```

在有 `main` 返回 `Result` 或使用 `?` 的场景中，向上传播错误是更好的选择：

```rust,ignore
fn read_config() -> Result<String, std::io::Error> {
    // ✅ 用 ? 向上传播，让调用者决定怎么处理
    let content = std::fs::read_to_string("config.toml")?;
    Ok(content)
}
```

## 判断流程

```mermaid
flowchart TB
    START["需要从 Result 取值"] --> Q1{"错误可预期吗？<br>（用户输入/网络/IO）"}
    Q1 -->|"是"| HANDLE["用 ? 或 match 处理"]
    Q1 -->|"否"| Q2{"你确信不会失败吗？<br>（硬编码值/初始化）"}
    Q2 -->|"是"| EXPECT["用 expect 并写明原因"]
    Q2 -->|"不确定"| HANDLE

    style START fill:#e8eaf6,stroke:#3f51b5,color:#333
    style Q1 fill:#fff9c4,stroke:#f9a825,color:#333
    style Q2 fill:#fff9c4,stroke:#f9a825,color:#333
    style HANDLE fill:#e8f5e9,stroke:#4caf50,color:#333
    style EXPECT fill:#fce4ec,stroke:#e53935,color:#333
    linkStyle default stroke:#999,stroke-width:2px
```

> [!IMPORTANT]
> 一个简单的原则：**如果你不能在 `expect` 消息里自信地写出"为什么这里不该失败"，那就不该用 `expect`**。

## Option 上的 expect

`Option<T>` 也有同名方法，行为一致：

```rust
fn main() {
    let numbers = vec![1, 2, 3];

    // Some → 取出值
    let first = numbers.first().expect("vec is not empty");
    println!("first: {first}");

    // None → panic
    let empty: Vec<i32> = vec![];
    // let first = empty.first().expect("vec is not empty");
    // panic: vec is not empty
}
```

> **Keywords**: expect, unwrap, Result, Option, panic, error handling, unwrap_failed, never type
