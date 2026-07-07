# Kotlin — 代码品味规则

## 领域建模

- **data class** 用于纯数据（编译器自动生成 `equals`、`hashCode`、
  `toString`、`copy`、解构）。
- **sealed class** 用于 ADT / 联合类型。
- 属性尽量用 **`val`** 而不是 `var`。
- 集合优先用 **`listOf`** 而不是 `mutableListOf`。只有性能确有必要
  时才用可变集合（这门课几乎不需要）。

## 抽象 — 函数管道优先于命令式循环

不好的（命令式）：

```kotlin
fun getAdults(people: List<Person>): List<String> {
    val result = mutableListOf<String>()
    for (p in people) {
        if (p.age >= 18) result.add(p.name)
    }
    return result
}
```

好的（管道）：

```kotlin
fun getAdults(people: List<Person>): List<String> =
    people.filter { it.age >= 18 }.map { it.name }
```

## 标准库用法

- `map`、`filter`、`flatMap`、`fold` 优先于手写循环。
- `groupBy`、`associateBy`、`partition` 用于集合拆分。
- `zipWithNext` 用于相邻元素配对（比如路线换乘检测）。
- `sumOf`、`count`、`all`、`any`、`none` 优先于手写累加。
- `sortedBy` / `sortedByDescending` 配合方法引用。
- `first`、`last`、`firstOrNull` 优先于下标访问。

## when 表达式

用 `when` + 智能类型转换代替 if-else 链条：

```kotlin
fun describe(obj: Any): String = when (obj) {
    is String -> "String, 长度 ${obj.length}"
    is Int -> "整数 $obj"
    else -> "未知"
}
```

## 空安全

- `?.` 安全调用、`?:` Elvis 运算符。
- `let` 用于非空作用域。
- `requireNotNull` / `checkNotNull` 用于前置条件。
- 避免 `!!`（强制解包）— 这是坏味道。

## 字符串模板

`"你好, $name!"` 而不是 `"你好, " + name + "!"`
`"结果: ${calculate()}"` 用于表达式。

## 扩展函数

适合封装工具方法：

```kotlin
fun List<Segment>.changes(): List<Station> =
    zipWithNext().filter { (l1, l2) -> l1.line != l2.line }.map { (l1, _) -> l1.to }
```

## 测试命名

用反引号让测试名可读：

```kotlin
@Test fun `可以计算换乘次数`() { ... }
```

## 路线规划模式（来自路线规划 PPT）

```kotlin
fun routesFrom(
    startingPoint: Station,
    destination: Station,
    optimisingFor: (Route) -> Int = Route::duration
): List<Route> =
    routesFrom(startingPoint, destination, alreadyVisited = setOf(startingPoint))
        .filter(Route::allInterchangesOpen)
        .sortedBy(optimisingFor)

private fun routesFrom(
    startingPoint: Station,
    destination: Station,
    alreadyVisited: Set<Station>
): List<Route> {
    if (startingPoint == destination) return nowhereToGo
    val nextSteps = segments
        .filter { seg -> seg.from == startingPoint }
        .filterNot { seg -> seg.to in alreadyVisited }
        .filterNot { seg -> seg.line.isSuspended() }
    return nextSteps.flatMap { seg ->
        routesFrom(seg.to, destination, alreadyVisited + startingPoint)
            .map { r -> Route(listOf(seg) + r.segments) }
    }
}
```

注意：`nowhereToGo = listOf(Route(emptyList()))` 做基础情况，
线路暂停的可变状态被封装在类内部，`filterNot` 用于否定条件。

## 搜索引擎模式（来自 Web Search PPT）

```kotlin
private fun rank(urls: List<URL>): List<SearchResult> =
    urls.groupBy { it }.map { (url, occurrences) ->
        SearchResult(url, occurrences.size)
    }.sortedByDescending(SearchResult::numRefs)
```

## 爬虫模式

- 可变状态（`crawled`、`failures`）可以接受——它在模拟外部世界状态。
- 每次继续前检查 `crawled.size > maxDownloads`。
- try-catch 优雅处理失败并记录失败 URL。
- `dump()` 返回不可变快照。

## 扣分项

- 该用管道却写命令式循环：扣该函数 25% 分数。
- `var` / `mutableListOf` 而 `val` / `listOf` 就够了。
- `!!` 强制解包（除非有文档化的前置条件）。
- 字符串拼接而不是模板。
- 公开 API 缺少类型标注。
- 手写 `groupBy`、`zipWithNext` 等标准库已有功能的。
