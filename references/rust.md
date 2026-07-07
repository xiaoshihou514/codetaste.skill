# Rust — 代码品味规则

## 数据建模

- **带命名字段的 `struct`** 用于 product type。非平凡类型避免 tuple
  struct。
- **带数据的 `enum`** 用于 ADT（Rust 版的 sealed trait）。
- 常见 derive：`#[derive(Debug, Clone, PartialEq, Eq, Hash)]`。
- **newtype 模式**（`struct Meters(f64)`）用零成本抽象做类型安全。
- 优先用 `impl` 块的方法而不是自由函数。

## 抽象 — Iterator 优先于循环

不好的：

```rust
fn get_adults(people: &[Person]) -> Vec<&str> {
    let mut result = Vec::new();
    for p in people {
        if p.age >= 18 {
            result.push(p.name.as_str());
        }
    }
    result
}
```

好的：

```rust
fn get_adults(people: &[Person]) -> Vec<&str> {
    people.iter()
        .filter(|p| p.age >= 18)
        .map(|p| p.name.as_str())
        .collect()
}
```

## Iterator 用法

- `iter()`、`into_iter()`、`iter_mut()` 对应不同的所有权语义。
- `map`、`filter`、`flat_map`、`fold`、`scan` 优先于手写循环。
- `collect()` 转回集合。
- `sum()`、`count()`、`all()`、`any()` 优先于手写累加。
- `zip`、`enumerate` 优先于下标访问。
- `chain`、`cycle` 用于组合 iterator。
- `take`、`skip`、`take_while`、`skip_while` 用于子范围。
- `sorted_by_key`、`sorted_by` 优先于手写排序。

## 模式匹配

- 穷尽时用 `match` + 解构，而不是 `if let` 链条。
- 单臂模式用 `if let`。
- `_` 通配符。`..` 忽略剩余字段。
- `@` 绑定。

## 错误处理

- 用 `Option` 和 `Result` —— 库代码里永远不要 panic。
- `?` 运算符提前传播。
- `.ok()?`、`.ok_or_else(|| ...)?` 做转换。
- 避免 `.unwrap()` —— 它就是 Rust 版的 `fromJust`。
- 用 `map_err` 转换错误类型。
- 自定义错误类型用 `thiserror` 或手写 `Display` + `Error`。

## 所有权与借用

- 函数参数优先用 `&str` 而不是 `&String`。
- 函数参数优先用 `&[T]` 而不是 `&Vec<T>`。
- 需要所有权时 `clone()` 可以接受——注释说明原因。
- 避免 `Rc<RefCell<...>>`，除非真的需要共享可变性。

## 命名约定

- 函数：`snake_case`。类型：`PascalCase`。常量：`SCREAMING_SNAKE`。
- 布尔方法：`is_*`、`has_*`、`contains_*`。
- 转换方法：`into_*`（消耗）、`as_*`（借用）、`to_*`（可能昂贵）。
- 模块组织：一个逻辑单元一个文件。

## 常见模式（跨课程类比）

### 海龟画图 move

```rust
fn apply_command(cmd: Command, turn_angle: f64, (pos, angle): TurtleState) -> TurtleState {
    match cmd {
        Command::L => (pos, angle + turn_angle),
        Command::R => (pos, angle - turn_angle),
        Command::F => {
            let r = angle.to_radians();
            ((pos.0 + r.cos(), pos.1 + r.sin()), angle)
        }
    }
}
```

## 扣分项

- 该用 iterator adapter 却写命令式 `for` 循环+下标。
- 非测试代码里用 `.unwrap()` / `.expect()` 且没有合理解释。
- 用 `as` 做类型转换（用 `From`/`TryFrom` 代替）。
- 该不可变却用 `mut`。
- 函数参数用裸 `String`（应该用 `&str`）。
- 数据类型缺少 `derive` trait。
- 多层 `if let` 嵌套，用 `match` 更清晰。
