# Python — 代码品味规则

## 抽象 — 内置功能优先于手写循环

不好的：

```python
def get_adults(people):
    result = []
    for p in people:
        if p.age >= 18:
            result.append(p.name)
    return result
```

好的：

```python
def get_adults(people):
    return [p.name for p in people if p.age >= 18]
```

当谓词/变换比较复杂值得起名字时，也可以用 `filter`/`map`。

## 推导式

- 简单情况用列表推导式优于 `map`/`filter` + lambda。
- 字典推导式优于手写构建字典。
- 生成器表达式 `(x for x in items)` 优于创建中间列表。

## 命名

- 函数和变量：`snake_case`。类：`PascalCase`。
- 布尔谓词：`is_*`、`has_*`。
- 名字要表意。单字母仅在 trivial 推导式（`x for x in xs`）和数学
  代码（`i`、`j`、`n`、`x`、`y`）中允许。

## 类型标注

- 公开 API 函数要加类型标注。它是编译器（mypy/pyright）能检查的文档。
- `Optional[T]` / `T | None` 优于隐式 None。
- `Protocol` 做结构子类型（带安全性的鸭子类型）。
- `@dataclass` 用于数据容器，而不是手写 `__init__`。

## 不可变性与副作用

- 固定序列用 `tuple` 优于 `list`。
- 不会变的 set 用 `frozenset`。
- 避免可变默认参数：`def f(x=[]):` 是经典 bug。
- 优先返回新集合而不是原地修改。

## 地道写法

- `enumerate` 优于 `range(len(...))`。
- `zip` 用于并行迭代。
- `str.join` 拼接字符串：`", ".join(items)`。
- `with` 管理资源（文件、锁）。
- `any`、`all`、`sum`、`max`、`min` 带 key 函数优于手写。
- `itertools.groupby`、`itertools.chain`、`itertools.product` 等。
- f-string：`f"你好, {name}!"` 优于 `"你好, " + name + "!"` 或
  `%` 格式化。

## 错误处理

- `try`/`except` 优于 `if` 检查（"请求原谅比请求许可容易"）。
- 用具体异常类型，不要裸 `except:`。
- `with` 上下文管理器做清理。

## 扣分项

- 该用推导式/内置函数却手写 `for` 循环+下标。
- 可变默认参数。
- `== None` / `!= None` 而不是 `is None` / `is not None`。
- 公开函数缺少类型标注。
- 裸 `except:`（会连 `KeyboardInterrupt`、`SystemExit` 一起抓）。
- 性能关键的 dataclass 没用 `__slots__`。
- 重新发明 `itertools` / `functools` / `collections` 已有的功能。
