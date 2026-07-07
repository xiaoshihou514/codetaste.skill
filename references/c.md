# C — 代码品味规则

## 内存安全与所有权

- **检查 `malloc`/`calloc`/`realloc` 返回值是否为 NULL** — 这是必须的，
  没有例外。
- **谁分配谁释放**。用 Valgrind/ASan 查泄漏。
- **注释说清楚所有权**："调用者需要 free 返回的指针"。
- **`sizeof(T)` 不是魔法数字**：`malloc(n * sizeof(int))` 而不是
  `malloc(n * 4)`。
- 类型安全的分配写法：`ptr = malloc(n * sizeof(*ptr))`，这样改类型
  时不用改分配代码。
- 避免 double-free、use-after-free 和野指针。

## 类型与常量

- **`size_t` 用于大小和下标**，不用 `int`。`sizeof` 返回 `size_t`
  （无符号）— 和有符号 `int` 比较会出问题。
- **`const` 正确性**：不修改的参数标记 `const`。
  `const int *p`（指向的数据只读）vs `int *const p`（指针本身只读）。
- **`bool`（来自 `stdbool.h`）** 优于 `int` 做布尔值。
- **命名常量**：整数常量优先用 `enum` 而不是 `#define`（有类型、
  调试器可见）。`#define` 只用于编译开关和极简的值常量。
- **`static`** 用于文件内部函数和变量（避免污染命名空间）。

## 宏安全

- **宏参数和整个表达式都要加括号**：
  ```c
  #define TWICE(x) ((x) * 2)   // 不是 x * 2，也不是 (x) * 2
  ```
- 多语句宏用 `do { ... } while(0)`：
  ```c
  #define P(X) do { printf("%d", (X)); } while(0)
  ```
  末尾故意不加分号 — 调用者写 `P(n);`。
- **非平凡逻辑优先用函数而不是宏**。宏没有类型，不好调试。
- **每个头文件都要有 include guard**：
  ```c
  #ifndef MY_LIB_H
  #define MY_LIB_H
  /* ... */
  #endif
  ```

## 指针

- **C 惯例 `*` 靠近变量名**：`int *p;` 不是 `int* p;`（因为
  `int* a, b;` 有歧义）。
- **函数指针用 `typedef`** 提高可读性：
  ```c
  typedef bool list_less_func(const struct list_elem *a,
                              const struct list_elem *b,
                              void *aux);
  ```
- 数组下标 `a[i]` 优于 `*(a + i)`，除非底层代码里指针算术本身就
  是自然的抽象。
- 用 `&`（取地址）和 `*`（解引用），不要用奇技淫巧。

## 编译纪律

- **永远开警告编译**：
  ```bash
  gcc -Wall -Wextra -Werror main.c
  ```
- 开发时用 **sanitizer**：
  - `-fsanitize=address`（ASan）— 越界、释放后使用、泄漏
  - `-fsanitize=undefined`（UBSan）— 整数溢出、未对齐访问
  - `-fsanitize=thread`（TSan）— 数据竞争
- **警告就是 bug。修掉它。** 永远不要忽略编译器警告。

## 优先级与括号

- **非平凡表达式加显式括号**。C 的优先级规则很多是历史遗留：
  - `&` 和 `|` 优先级低于 `==`（历史原因）
  - 位运算 vs 逻辑运算：用 `&&`/`||` 做布尔，`&`/`|` 仅做位运算
- **不要装高手**觉得括号多余。括号能防 bug。（1990 年 AT&T 大崩溃
  就是 `break` 在嵌套 `if`/`switch` 里放错位置导致的。）

## 结构与布局

- **函数短小专注**，一个函数只做一件事。
- **变量在首次使用附近声明**，不堆在函数开头。
- **最小作用域**：循环变量在 `for` 初始化里声明（C99+）。
- 避免 `break` 出现在嵌套的 `if`/`switch` 里——它只跳出最内层
  `switch`，不是 `if`。1990 年 AT&T 电话网瘫痪 9 小时就是这个原因。
- **注释说明 "为什么"**，不说"是什么"（代码本身就说明了是什么）。
- **别在源文件里留注释掉的旧代码**。
