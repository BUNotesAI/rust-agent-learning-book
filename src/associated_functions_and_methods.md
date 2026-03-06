# 关联函数 (Associated Function) 与方法 (Method)

```mermaid
flowchart TB
    Type["String 类型"]

    Type -->|"::"| AF["关联函数<br>Associated Function"]
    Type -->|"."| Method["方法<br>Method"]

    AF -->|"不需要已有值"| Example1["String::new()<br>Vec::new()<br>HashMap::new()"]
    Method -->|"需要已有值"| Example2["guess.trim()<br>guess.len()<br>guess.push_str()"]

    style Type fill:#e8dff5,stroke:#7c3aed,color:#333
    style AF fill:#dbeafe,stroke:#2563eb,color:#333
    style Method fill:#dcfce7,stroke:#16a34a,color:#333
    style Example1 fill:#f0f9ff,stroke:#93c5fd,color:#333
    style Example2 fill:#f0fdf4,stroke:#86efac,color:#333

    linkStyle default stroke:#999,stroke-width:2px
```

关联函数可以先简单理解成："挂在类型名上的函数，而不是挂在某个具体值上的函数"。

在这段代码里：

```rust,ignore
let mut guess = String::new();
```

`String::new` 就是一个典型的关联函数。

## 先区分两种"函数"

在 Rust 里，跟类型有关的"函数"大致有两类：

**1. 方法（method）** — 写成 `某个值.函数名()` 的形式：

```rust,ignore
guess.trim();
```

这里是"这个字符串 `guess` 调用自己的 `trim` 方法"。

**2. 关联函数（associated function）** — 写成 `类型名::函数名()` 的形式：

```rust,ignore
String::new()
```

这里不是某个已有的字符串在调用函数，而是"向 `String` 这个类型要一个功能"。

> [!TIP]
> 两者的语法区别：方法用点号 `.`，关联函数用双冒号 `::`，而且前面是类型名。

## 为什么叫"关联函数"？

Rust 允许你在 `impl` 块里给某个类型实现函数：

```rust,ignore
impl String {
    fn new() -> String {
        // ...
    }
}
```

这里 `fn new` 是定义在 `impl String` 里面的，它"关联在 String 这个类型上"，所以叫"关联函数"。

从调用者角度看：

- 它不是自由函数（自由函数的写法是 `fn foo()` 然后直接 `foo()` 调用）；
- 它也不是"某个值的方法"；
- 它是"属于这个类型的函数"，所以调用时写 `String::new()`。

## 关联函数常见用法：构造 / 辅助函数

最常见的关联函数用途就是构造一个该类型的值，或者提供一些与该类型密切相关的工具逻辑。

`String::new()` 的作用就是"创建一个新的空字符串"：

```rust,ignore
let mut guess = String::new();
// 现在 guess 绑定到一个新的、内容为空的 String 实例
```

你会在标准库里看到很多类似的写法：

- `Vec::new()` — 创建一个空的向量
- `HashMap::new()` — 创建一个空的哈希表
- `String::from("hello")` — 从字面量构造一个 String
- `std::time::Duration::from_secs(5)` — 从秒数构造一个 Duration

它们的共同点是：**调用的时候不需要先有一个值，只需要这个"类型"本身。**

## 方法 vs 关联函数：对比一下

用代码直接对比：

```rust,ignore
let mut guess = String::new(); // 关联函数：String::new()
guess.trim();                  // 方法：guess.trim()
```

- `String::new()`：在还没有任何 `String` 值的时候，就可以调用，负责"造一个 String 出来"。
- `guess.trim()`：必须先有一个 `guess: String`，然后在这个具体值上调用方法来做操作。

## 一句话总结

| 类别 | 语法 | 是否需要已有值 | 示例 |
|------|------|---------------|------|
| **方法** | `值.方法()` | 需要 | `guess.trim()` |
| **关联函数** | `类型::函数()` | 不需要 | `String::new()` |

`String::new` 就是 `String` 这个类型上提供的一个"构造空字符串的关联函数"。

---

## Java 的 new 和 Rust 的 new 什么区别？

```mermaid
flowchart TB
    subgraph Java["Java: new 是语言关键字"]
        JNew["new String()"]
        JNew --> JHeap["堆上分配内存"]
        JHeap --> JCtor["调用构造函数"]
        JCtor --> JRef["返回引用<br>由 GC 管理"]
    end

    subgraph Rust["Rust: new 只是普通函数"]
        RNew["String::new()"]
        RNew --> RCall["普通函数调用"]
        RCall --> RVal["返回值<br>由 ownership 管理"]
    end

    style Java fill:#fff3e0,stroke:#e65100,color:#333
    style Rust fill:#e3f2fd,stroke:#1565c0,color:#333
    style JNew fill:#ffe0b2,stroke:#fb8c00,color:#333
    style JHeap fill:#ffe0b2,stroke:#fb8c00,color:#333
    style JCtor fill:#ffe0b2,stroke:#fb8c00,color:#333
    style JRef fill:#ffe0b2,stroke:#fb8c00,color:#333
    style RNew fill:#bbdefb,stroke:#1e88e5,color:#333
    style RCall fill:#bbdefb,stroke:#1e88e5,color:#333
    style RVal fill:#bbdefb,stroke:#1e88e5,color:#333

    linkStyle default stroke:#999,stroke-width:2px
```

可以先这样理解：Rust 里的 `String::new()` 是"普通函数调用"，而 Java 里的 `new` 是"语言级别的内置语法"，两者概念层级不一样。

### 1. 语法层级：语法关键字 vs 普通函数

**Java** — `new` 是语言内置的关键字，编译器对它有专门规则（分配对象内存 → 调用构造函数 → 返回引用）：

```java,ignore
String s = new String();
```

**Rust** — `new` 只是一个普通的关联函数，没有特殊语法地位，本质和你自己写的 `MyType::from_xxx()` 一样：

```rust,ignore
let s = String::new();
```

> [!IMPORTANT]
> Rust 没有"new 关键字"，只有"大家爱写一个叫 `new` 的关联函数"这种惯例。

### 2. 谁决定"怎么创建对象"

**Java**：创建过程由 `new` + 构造函数机制统一控制，你只能在类里写构造器：

```java,ignore
class Foo {
    Foo() { ... }          // 构造函数
}
Foo f = new Foo();         // 调用构造函数
```

**Rust**：没有构造函数概念，你随便设计：

```rust,ignore
impl Foo {
    fn new() -> Foo { ... }              // 常见命名习惯
    fn from_bar(bar: Bar) -> Foo { ... } // 另一个"构造器"
    fn with_capacity(n: usize) -> Foo { ... }
}

let a = Foo::new();
let b = Foo::from_bar(bar);
let c = Foo::with_capacity(10);
```

创建逻辑完全由你在关联函数里自定义，语言本身不强制"构造函数"这一套。

### 3. 内存分配模型不同

**Java**：`new` 创建的对象几乎总是在堆上，由 GC 管理。`Foo f` 实际上是指向堆对象的引用。

**Rust**：`let s = ...` 声明的是一个值绑定，这个值本身在栈上。是否用堆、怎么用堆，是类型自己在实现里决定的。

你可以写一个完全不分配堆的类型，也给它写个 `new()`：

```rust
struct Foo {
    x: i32,
}

impl Foo {
    fn new() -> Foo {
        Foo { x: 0 }   // 全在栈上，没有任何堆分配
    }
}

# fn main() {
#     let f = Foo::new();
#     println!("{}", f.x);
# }
```

> [!NOTE]
> Java 的 `new` 基本就意味着"在堆上创建一个对象"；Rust 的 `new()` 只是"返回一个值"，和堆没有必然关系。

### 4. 重载与多种构造方式

**Java**：多个构造器靠"重载"（同名不同参数）：

```java,ignore
class Foo {
    Foo() {}
    Foo(int x) {}
    Foo(String s) {}
}
```

**Rust**：没有函数重载，通过"多个关联函数名"来区分：

```rust,ignore
impl Foo {
    fn new() -> Foo { ... }
    fn from_int(x: i32) -> Foo { ... }
    fn from_str(s: &str) -> Foo { ... }
}
```

或者用 trait（比如 `From<T>`、`TryFrom<T>`）去统一接口。

换句话说：Java 的"多构造函数"是语法层面；Rust 的"多构造方式"是普通函数 API 设计层面。

### 5. 和方法的关系

```java,ignore
// Java
s.length();   // 方法
new String(); // 通过 new + 构造函数创建实例
```

```rust,ignore
// Rust
String::new(); // 关联函数（在类型上）
s.len();       // 方法（在实例上）
```

- Java 的"创建"必须走 `new`；
- Rust 的"创建"只是"某个返回 Self 的函数"，恰好大家喜欢叫 `new()` 并写成关联函数。

### 对比总结

结合你看到的 `let mut guess = String::new();`：

| 维度 | Java `new String()` | Rust `String::new()` |
|------|---------------------|----------------------|
| **语法身份** | 语言关键字 | 普通关联函数 |
| **创建机制** | `new` + 构造函数 | 自由设计的关联函数 |
| **内存分配** | 几乎总在堆上，GC 管理 | 由类型实现决定，ownership 管理 |
| **多种构造** | 构造函数重载 | 多个不同名关联函数 / `From` trait |
| **本质** | 内置语法机制 | 社区约定俗成的命名惯例 |

> **Keywords**: associated function, method, `String::new()`, `impl`, constructor, `new` keyword, Java vs Rust, heap, stack, overloading, `From` trait
