# Haskell — 代码品味规则

## 命名规范

- 变量名必须表意。`a`、`b` 几乎永远不合适（除非题目明确说可以用）。
  多态变量可以用 `x`。列表变量加 `s` 后缀（例如 `xs`、`kvs`、`cmds`）。
- 辅助函数命名：
  - `'` 后缀（如 `expand'`）：仅用于给主函数传默认参数。
  - `loop` 或 `go`：仅用于尾递归内循环。
  - **`helper` 或 `aux` 严禁使用** — 看到了直接扣分。
- 变量名要体现角色：密码学的代码里 `key`、`iv`、`cipher`、`message` 不能混。

## 模式匹配 vs 守卫 vs if-then-else

- **字面量模式匹配优先**：`geometricSeries a 1 n = ...` 而不是 `| r == 1`。
  能用模式匹配却用守卫要扣分。
- **守卫优先于 if-then-else**：守卫更干净。能用守卫却写 if-then-else 要扣分。
- **多个构造器用同个输入**：用 `case` 而不是守卫。
- **不在守卫里写 `==`**：用模式匹配。例如 `gcd m 0 = m` 而不是 `| n == 0 = m`。

## Record 语法

- 多字段的 product type 优先用 record 语法：
  ```haskell
  data LSystem = LSystem { angle :: Float, axiom :: [Char], rules :: Rules Char }
  ```
  而不是手写访问函数。能 record 却手写模式匹配的扣分。

## 高阶函数

- **列表推导式或 map/filter 优先于递归**。标准遍历模式有 HoF 存在时
  手写递归要扣分。
- **`concatMap`** 优先于 `concat . map`（或至少指出来）。
- **`foldr` / `foldl'`** 优先于显式尾递归加累加器。GHC 会融合 fold —
  手写一个 `foldr` **不会**比 map+filter 快。
- **`iterate`** 用于反复应用函数：`expand rs cs n = iterate (expandOne rs) cs !! n`。
- **`scanl`** 用于累加扫描（阶乘等）。
- **`zipWith`** 用于并行合并列表。
- **`take` + `length`** 用于取子串（ngrams），不要手写。
- **`group` + `sort`** 用于词频统计：先 `sort` 再 `group` 把相同元素聚在一起。

## 库函数

- **`nubOrd`** 优先于 `nub`（O(n log n) vs O(n²)）。
- **`sortOn`** 优先于 `sortBy (compare \`on\` f)`。
- **`words`** 优先于手写按空格分割。
- **`intercalate`** / **`intersperse`** 用于拼接。
- **`mapMaybe`**：当你需要 `filter` 再 `map` 时合适（但只有当谓词和变换
  共享计算时才真的更快，否则反而慢）。
- **`fromJust`** 仅在前提条件保证 `Just` 时才用。否则用 `maybe` 或模式匹配。

## 魔法数字

- 永远不要用原始 ASCII 值：用 `ord 'a'` 而不是 `97`。
- 提取命名常量：`maxLetterIndex = 26` 而不是裸写 `26`。
- 多个函数共用常量要放在共享位置（`where` 或顶层），不要每个函数写一遍。
- 用注释解释魔法数字比不写好，但命名绑定更好。

## Where / Let

- **`where` 优先于 `let...in`**：共享定义放在子句末尾。
- 提取重复计算：不要两次调用递归 case。
- 辅助函数放在父函数**内部**，而不是顶层暴露。
- `eval` 等函数中用到的 Map 应放在顶层或外层 `where`，而不是写在各 case 里
  （否则每次调用都重新分配）。

## 重复代码

- 重复的表达式要扣分（比如 `cbcEncrypt` 里 `c` 写两遍）。
- 多余的基础情况要扣分（比如列表推导已经处理了空列表，还写 `lookUp _ [] = []`）。
- 能用模式匹配拆开 pair 的用 `fst`/`snd` 要扣分。`computeCoeffs`：
  用 `(u', v')` 模式匹配，不要 `fst`/`snd`。

## Point-Free

- 一层组合很优雅：`expand = expandDefs . getKeywordDefs . lines`。
- 过度 point-free 不好：`(sum .) . take` 就是烂风格。给中间结果起名字。
- `snd . splitText "\n"` 可以，只有一层。

## Typeclass 实例

### Expr 的 Num / Fractional / Floating

- 用已有的构造器。实例要保持干净。
- 基本结构写好后加**化简规则**：
  ```haskell
  instance Num Expr where
    Val 0 + e = e
    e + Val 0 = e
    Val 0 * e = 0
    e * Val 0 = 0
    Val 1 * e = e
    e * Val 1 = e
    negate (Val n) = Val (negate n)
    ...
  instance Fractional Expr where
    Val 0 / e = 0
    e / Val 1 = e
    ...
  ```
  规则分组整洁：每组运算（negate、+、\*、/）0.5 分。

### Num [a]（无穷级数）

```haskell
instance Num a => Num [a] where
  fromInteger = repeat . fromInteger
  negate = map negate
  (+) = zipWith (+)
  (*) = zipWith (*)
```

## Set 和 Map

### vars（收集变量）

```haskell
vars (Val _) = Set.empty
vars (Id v) = Set.singleton v
vars (Pre _ e) = vars e
vars (Bin _ e1 e2) = Set.union (vars e1) (vars e2)
```

或者用累加参数做到 O(n log n)：

```haskell
vars = go Set.empty where
  go vs (Val _) = vs
  go vs (Id v) = Set.insert v vs
  ...
```

**不要**用列表 + `Set.fromList`（`++` 导致 O(n²)）。

### inTermsOf

```haskell
inTermsOf x f = Set.isSubsetOf (vars f) (Set.singleton x)
```

`Set.null (Set.difference ...)` 也可以。手写模式匹配 Set 是烂代码。

### eval 用 Map

```haskell
eval env (Val n) = n
eval env (Id id) = env ! id
eval env (Pre op e) = (preMap ! op) (eval env e)
eval env (Bin op e1 e2) = (binMap ! op) (eval env e1) (eval env e2)
```

Map 放在顶层或外层 `where` — **不要**每个 case 写一遍（每次调用都要重新创建）。

## Applicative / Monadic 代码

### parsePosition — 用最弱的抽象

最佳：applicative 风格 + 模式匹配技巧：

```haskell
parsePosition s = do
  [s1, s2] <- pure (words s)
  (,) <$> readMaybe s1 <*> readMaybe s2
```

能用 `<*>` 就别用 `>>=`。能用 `fmap`/`<$>` 就别手写模式匹配 Maybe。

### tryMove — 用 guard

```haskell
tryMove p (i, j) (Board n b) = do
  guard (inBounds i && inBounds j)
  let index = i * n + j
  guard (isEmpty (b !! index))
  pure (Board n (replace index (Taken p) b))
```

比 `if ... then Just ... else Nothing` 链条干净。

### Monadic 代码里的 guard

- **`guard`** 用于在 do-notation 里短路检查。
- **Applicative**（`<$>`、`<*>`）优先于 monadic（`>>=`），当效果独立时 —
  用最弱抽象的版本。

### eval 用 Applicative（安全版本）

```haskell
eval :: Applicative t => (String -> t Double) -> Expr -> t Double
eval _ (Val d) = pure d
eval env (Id v) = env v
eval env (Pre op e) = preMap ! op <$> eval env e
eval env (Bin op e1 e2) = binMap ! op <$> eval env e1 <*> eval env e2
```

这适用于 `Maybe`、`Either String`、列表（非确定性）等。不对 functor 做模式
匹配 — 这就是抽象的力量。

### gameOver — any、nubOrd

```haskell
gameOver board = any (any allSame) [cols board, rows board, diags board]
  where
    allSame cs = case nubOrd cs of
      [c] | not (isEmpty c) -> True
      _ -> False
```

## IO

### prettyPrint

```haskell
prettyPrint board = forM_ (rows board) (putStrLn . intersperse ' ' . concatMap show)
```

### untilJustM / prompt 模式

```haskell
untilJustM :: Monad m => m (Maybe a) -> m a
untilJustM mmx = mmx >>= maybe (untilJustM mmx) return

prompt :: String -> (String -> Maybe a) -> IO a
prompt msg validate = untilJustM (validate <$> (putStr msg *> getLine))
```

### playGame

```haskell
playGame board player = do
  prettyPrint board
  board' <- takeTurn board player
  if gameOver board' then do
    prettyPrint board'
    putStrLn ("Player " ++ show player ++ " has won!")
  else playGame board' (swap player)
```

## 常见函数模式（来自扣分表）

### 字符判断

```haskell
isDigit c = c >= '0' && c <= '9'      -- 不是 ord，不是 elem
toUpper c
  | c >= 'a', c <= 'z' = chr (ord 'A' + ord c - ord 'a')
  | otherwise = c                       -- 非字母不能挂
```

### maxOf3

```haskell
maxOf3 x y z = maxOf2 x (maxOf2 y z)   -- 用已有的 maxOf2
```

### gcd

```haskell
gcd m 0 = m                             -- 模式匹配，不是 == 守卫
gcd m n = gcd n (m `mod` n)
```

### modPow

```haskell
modPow n 0 m = 1 `mod` m
modPow n k m
  | even k = modPow (n * n `mod` m) (k `div` 2) m
  | otherwise = modPow n (k - 1) m * n `mod` m
```

不要有多余的基础情况。用守卫而不是 if-then-else。

### splitText

```haskell
splitText delims = foldr splitOn ([], [""])   -- foldr 版显示水平
  where
    splitOn c (ds, words@(w : ws))
      | elem c delims = (c : ds, "" : words)
      | otherwise = (ds, (c : w) : ws)
```

递归版：递归调用放 `where` 里并模式匹配结果，不要用 `head`/`tail`。

### combine

```haskell
combine [] ws = ws
combine (d : ds) (w : ws) = w : [d] : combine ds ws
combine _ [] = error "words must be non-empty"   -- 只一个 [] 基础情况
```

分隔符只写一个基础情况。`foldr` 或 `zipWith` + `concat` 显示高水平。

### expand（宏处理器）

```haskell
expand template = expandDefs . getKeywordDefs . lines
  where
    getKeywordDefs = map (getDef . snd . splitText " ") . filter (not . null)
    getDef (keyword : def) = (keyword, unwords def)
    expandDefs defs = replaceWords defs (uncurry combine (splitText " " template))
```

### parse（L-System）

```haskell
parse = fst . parse' where
  parse' (c:cs) = case c of
    '[' -> let (cmds', cs'') = parse' cs' in (B cmds : cmds', cs'')
    ']' -> ([], cs)
    '+' -> (L : cmds, cs')
    '-' -> (R : cmds, cs')
    'M' -> (F : cmds, cs')
    'N' -> (F : cmds, cs')
    _   -> (cmds, cs')
    where (cmds, cs') = parse' cs
  parse' [] = ([], [])
```

辅助函数放里面，`where` 整洁地取递归结果，不用 `head`/`tail`。

### move（海龟画图）

```haskell
move L turnAngle (position, angle) = (position, angle + turnAngle)
move R turnAngle (position, angle) = (position, angle - turnAngle)
move F turnAngle ((x, y), angle)
  = ((x + cos r, y + sin r), angle)
  where r = degreesToRadians angle
```

`r` 不重复计算。`@` 模式避免重新构造。

### trace（海龟 — difference list 版）

```haskell
trace [] _ = id
trace (B cs : cs') state = trace cs state . trace cs' state
trace (F : cs) state@(p, _) = ((p, p', colour) :) . trace cs state'
  where state'@(p', _) = move F turnAngle state
trace (c : cs) state = trace cs (move c turnAngle state)
```

Difference list 消除了 `(++)`。要有 benchmark 数据支撑才用。

## Benchmark

- 隔离准备工作：`env (pure (expandLSystem canopy 8)) (\cmds -> ...)`
- 用 `!cmds = force (...)` 确保展开时间不计入测量。
- 比较均值时要看方差 — 均值在方差范围内就没有显著差异。
- 只有 benchmark 确认了瓶颈之后再优化。

## 关于性能的思考

- 不要猜，benchmark。
- GHC 会融合 `map` + `filter` + `foldr` — 手写一个 `foldr` **不会**更快，
  还更难读。
- `(++)` 左参数 O(n) — 左结合的链（比如 `trace1`）是 O(n²)。
- 尾递归避免栈溢出，但不一定更快。
- 长度 1 的字符串 `elem` 是 O(n) 而直接比较是 O(1)。
- `length` 会强制遍历整个列表 — 别用它判空。
