# TypeScript — 代码品味规则

## 数据建模

- **联合类型（discriminated union）** 优于字符串枚举手写分发：
  ```typescript
  type Shape =
    | { kind: "circle"; radius: number }
    | { kind: "rect"; width: number; height: number };
  ```
- **`interface`** 用于可能要扩展的对象形状，**`type`** 用于联合、
  交叉和复杂类型。
- **branded type** 做类型安全的原始值：
  ```typescript
  type UserId = string & { __brand: "UserId" };
  ```

## 抽象 — 数组方法优先于循环

不好的：

```typescript
function getAdults(people: Person[]): string[] {
  const result: string[] = [];
  for (let i = 0; i < people.length; i++) {
    if (people[i].age >= 18) {
      result.push(people[i].name);
    }
  }
  return result;
}
```

好的：

```typescript
function getAdults(people: Person[]): string[] {
  return people.filter((p) => p.age >= 18).map((p) => p.name);
}
```

## 常用方法

- `map`、`filter`、`flatMap`、`reduce` 优先于循环。
- `find`、`some`、`every`、`includes` 优先于手写检查。
- `sort((a, b) => ...)` 带显式比较函数。
- `groupBy` 不在标准库里——用 `Map.groupBy`（ES2024+）或工具库。
- `Promise.all`、`Promise.allSettled` 处理并发。
- 只有需要提前 `break` 时才用 `for...of`（这是唯一合理的情况）。

## 类型纪律

- **永远不要用 `any`**。真不确定时用 `unknown`。尽量用精确类型。
- 用泛型做复用：`<T>(items: T[]): T[]`。
- 函数参数用 `readonly` 标记不被修改的数组/对象。
- `as const` 做字面量类型。
- switch 穷尽检查：
  ```typescript
  function area(shape: Shape): number {
    switch (shape.kind) {
      case "circle":
        return Math.PI * shape.radius ** 2;
      case "rect":
        return shape.width * shape.height;
      default:
        const _exhaustive: never = shape;
        return _exhaustive;
    }
  }
  ```

## 空安全

- `??`（nullish coalescing）优于 `||`（`||` 会把 `''` 和 `0` 当假值）。
- `?.`（可选链）优于手动 `&&` 链条。
- 用 `??` 给默认值，而不是 `if (x == null)` 分支。

## 不可变性

- `const` 优先于 `let`。
- 属性用 `readonly`，数组用 `ReadonlyArray<T>` / `readonly T[]`。
- 展开运算符做不可变更新：`{ ...obj, key: newValue }`。
- 深更新用 Structured Clone 或不可变库。

## 字符串模板

```typescript
`你好, ${name}!`; // 不是 "你好, " + name + "!"
```

## 常见模式

### 路线规划（Kotlin 版类比到 TS）

```typescript
function routesFrom(
  segments: Segment[],
  from: Station,
  to: Station,
  visited: Set<Station> = new Set(),
): Route[] {
  if (from === to) return [new Route([])];
  return segments
    .filter((s) => s.from === from && !visited.has(s.to))
    .flatMap((s) =>
      routesFrom(segments, s.to, to, new Set([...visited, from])).map(
        (r) => new Route([s, ...r.segments]),
      ),
    );
}
```

### 搜索引擎排名

```typescript
private rank(urls: URL[]): SearchResult[] {
  return Object.entries(
    urls.reduce<Record<string, number>>((acc, url) => {
      acc[url.href] = (acc[url.href] ?? 0) + 1;
      return acc;
    }, {})
  ).map(([href, count]) => new SearchResult(new URL(href), count))
   .sort((a, b) => b.numRefs - a.numRefs);
}
```

## 扣分项

- 该用精确类型却用 `any`。
- 该用数组方法却写命令式 `for` 循环。
- 该用 `const` 却用 `let`。
- 用 `==` 而不是 `===`。
- 该用 `?.` / `??` 却手写空值检查。
- 公开函数缺少返回类型标注。
- 字符串拼接而不是模板字面量。
- 参数不修改却没标 `readonly`。
