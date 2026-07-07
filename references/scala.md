# Scala — 代码品味规则

## 数据建模

- **`case class`** 用于不可变数据（免费获得 `equals`、`hashCode`、
  `toString`、`copy`、模式匹配提取器）。
- **`sealed trait` / `enum`** 用于 ADT / 联合类型。编译器会检查模式
  匹配是否穷尽。
- **`val` 优先**于 `var`。**不可变集合优先**（`scala.collection.immutable`
  下的 `List`、`Vector`、`Map`、`Set`）。

## 模式匹配

- 用 `match` + 提取器，而不是 `isInstanceOf` / `asInstanceOf`。
- sealed 类型上穷尽匹配——编译器会检查。
- lambda 里的 `case`：`collection.map { case (k, v) => ... }`。
- `@` 模式同时绑定和解构。

## 抽象 — 函数式管道优先

```scala
// 不好
def getAdults(people: List[Person]): List[String] = {
  val result = mutable.ListBuffer[String]()
  for (p <- people) { if (p.age >= 18) result += p.name }
  result.toList
}

// 好
def getAdults(people: List[Person]): List[String] =
  people.filter(_.age >= 18).map(_.name)
```

## for 推导式

当可读性确实更好时，用 `for` 而不是嵌套 `map`/`flatMap`/`filter`：

```scala
for {
  x <- maybeX
  y <- maybeY
} yield f(x, y)
```

但简单的 `map`/`filter` 直接调方法更清楚。

## 标准库用法

- `map`、`filter`、`flatMap`、`foldLeft`、`foldRight`
- `collect` 优先于 `filter` + `map`（干净处理偏函数）
- `groupBy`、`partition`、`span`、`splitAt`
- `zipWithIndex`、`zip`、`unzip`
- `sorted` / `sortBy` / `sortWith`
- `mkString` 优先于手写 `StringBuilder`
- `Option`/`Either`/`Try` 而不是 null
- `getOrElse`、`orElse`、`fold` 处理 Option

## 空安全

- 地道 Scala 里永远不用 `null`。用 `Option`。
- Java 互操作：`Option.ofNullable(...)`。
- Scala 没有 `?.` — 用 `map` 处理 Option。

## Typeclass

- Scala 3：`given`/`using` + `trait`。
- Scala 2：`implicit` 参数 + `implicit class` 做扩展方法。
- 适度使用——只在该抽象真值得的时候用。

## 常见模式（课程类比）

### 解析（applicative 风格，类似 WACC/parsley）

```scala
lazy val dbl = some(satisfy(_.isDigit)).map(_.mkString.toDouble)
lazy val atom: Parser[Expr] =
  Id(ident) | Val(dbl) | "(" ~> expr <~ ")"
lazy val factor = chain.prefix(...)(atom)
lazy val term = chain.left1(factor)((Mul from "*") | (Div from "/"))
lazy val expr = chain.left1(term)((Add from "+") | (Sub from "-"))
```

### Applicative 求值

```scala
def eval(env: Map[String, Double], expr: Expr): Option[Double] =
  expr match
    case Val(d)      => Some(d)
    case Id(v)       => env.get(v)
    case Pre(op, e)  => preMap(op).map(_(eval(env, e)))
    case Bin(op, l, r) => (binMap(op), eval(env, l), eval(env, r)) match
      case (Some(f), Some(a), Some(b)) => Some(f(a, b))
      case _ => None
```

## 扣分项

- 该用函数式却用命令式（`while`、`var`、可变集合）。
- `isInstanceOf` / `asInstanceOf` 而不是模式匹配。
- 用 `null`。
- 用 `return`（Scala 是表达式导向——最后一个表达式就是返回值）。
- 公开 API 缺少类型标注。
- 过度使用 implicit（让代码难以理解）。
