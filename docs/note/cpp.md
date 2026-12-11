# CPP

### 类型

- [C23 草案 N3220](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf)
- [C++ 草案 basic.fundamental](https://eel.is/c++draft/basic.fundamental)

| 类型 | 常见字节数 | 说明 |
|--|--|--|
| `char` / `signed char` / `unsigned char` | 1 | 恒为 1 |
| `short` | 2 | |
| `int` | 4 | |
| `long` | 4 / 8 | Windows 恒为 4; Linux/macOS 64 位为 8 |
| `long long` | 8 | |
| `bool` / `_Bool` | 1 | |
| `wchar_t` | 2 / 4 | Windows 2; Linux/macOS 4 |
| `char16_t` / `char32_t` | 2 / 4 | 标准固定宽度 |
| `float` / `double` | 4 / 8 | IEEE-754 binary32 / binary64 |
| `long double` | 8 / 16 | MSVC 为 8; x86 Linux 为 16 (80 位扩展); ARM64 为 16 |
| `size_t` / `ptrdiff_t` / 指针 | 4 / 8 | 随地址宽度 |
| `enum` | 4 | 通常为 `int`, 可显式指定底层类型 |



### 函数

#### 绝对值

* abs(): 整数绝对值
* fabs(): 浮点数绝对值

#### 位运算

* lowbit(): 计算二进制中最低位的1
`#define lowbit(x) ((x)&(-x))`

#### 幂运算

##### 快速模幂运算
```cpp
//: 快速模幂运算 a ^ s mod d
ll quick_mod_pow(ll a, ll s, ll d)
{
    ll res = 1;
    a %= d;
    while (s)
    {
        if (s & 1)
            res = (res * a) % d;
        s >>= 1;
        a = (a * a) % d;
    }
    return res;
}
```


#### gcd最大公约数

- std::gcd()
Add in C++17`<numeric>`

- std::__gcd()
`<algorithm>`特定于libstdc++内部

- 欧几里得算法
```cpp
//: 欧几里得算法求两数 GCD
int ojld_gcd(int a, int b)
{
    while (b != 0)
    {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}
```

- Stein算法
```cpp
//: Stein算法
int binary_gcd(int u, int v)
{
    if (u == 0)
        return v;
    if (v == 0)
        return u;
    int shift = __builtin_ctz(u | v);  // 公共因子 2 的幂次
    u >>= __builtin_ctz(u);            // 移除 u 中的因子 2
    do
    {
        v >>= __builtin_ctz(v);  // 移除 v 中的因子 2
        if (u > v)
            swap(u, v);
        v -= u;
    } while (v != 0);
    return u << shift;
}
```


#### 查找
* lower_bound()`#include <algorithm>`
底层二分,有序查找,返回第一个不小于val的位置
`
template <class ForwardIterator, class T>
ForwardIterator lower_bound (ForwardIterator first, ForwardIterator last,  const T& val);
`
* upper_bound()`#include <algorithm>`
底层二分,有序查找,返回第一个不大于val的位置


#### GCC built-in function
[Web](https://gcc.gnu.org/onlinedocs/gcc/Other-Builtins.html)

* `__builtin_ctz`: 这个函数作用是返回输入数二进制表示从最低位开始(右起)的连续的0的个数；如果传入0则行为未定义。三个函数分别用于unsigned int，unsigned long以及unsigned long long
    - `int __builtin_ctz (unsigned int x)`: Returns the number of trailing 0-bits in x, starting at the least significant bit position. If x is 0, the result is undefined.
    - `int __builtin_ctzl (unsigned long)`: Similar to __builtin_ctz, except the argument type is unsigned long.
    - `int __builtin_ctzll (unsigned long long)`: Similar to __builtin_ctz, except the argument type is unsigned long long.

    ```c
    int __builtin_ctzl(unsigned long x) 
    {
        for (int i = 0; i != 64; ++i)
            if (x >> i & 1) 
                return i;
        return 0;
    }
    ```
    ```c
    int __builtin_ctzl(unsigned long x) 
    {
        int r = 63;
        x &= ~x + 1;
        if (x & 0x00000000FFFFFFFF) r -= 32;
        if (x & 0x0000FFFF0000FFFF) r -= 16;
        if (x & 0x00FF00FF00FF00FF) r -= 8;
        if (x & 0x0F0F0F0F0F0F0F0F) r -= 4;
        if (x & 0x3333333333333333) r -= 2;
        if (x & 0x5555555555555555) r -= 1;
        return r;
    }
    ```



***

### 输出

#### `cout << " \n"[i == 0];`
i == 0时为true,输出"\n";
i != 0时为false,输出" ";

#### 浮点数

##### 位数
* `cout.precision(x)`
.后x位

* `cout << setprecision(x);`
.后x位

##### 格式
* `cout << fixed;`
非科学计数法,定点表示法表示浮点数

## namespace

`::` 开头的名称总是从全局作用域开始解析，不受当前所在命名空间影响.

在类成员函数内部, `::name` 也能用来访问全局的 `name`, 绕过类的成员.

***

## STL(Standard Template Library)

`<algorithm>`
`<deque>`
`<functional>`
`<iterator>`
`<vector>`
`<list>`
`<map>`
`<memory>`
`<numeric>`
`<queue>`
`<set>`
`<stack>`
`<utility>`

### 迭代器`<iterator>`

#### 种类

* 随机访问迭代器
    * std::vector
    * std::deque
    * std::array
- 双向迭代器
    - std::list
    - std::set
    - std::multiset
    - std::map
    - std::mutimap
* 前向迭代器
    * std::forward_lsit
    * std::unordered_set
    * std::unordered_map
    * std::unordered_multiset
    * std::unordered_muiltimap


#### 距离
- std::distance()`<iterator>`: 返回两个迭代器之间的距离
    - 对随机访问迭代器: O(1)首尾迭代器相减
    - 对双向迭代器: O(n)遍历一遍


### `<vector>`

#### std::vector

- emplace_back()
允许在容器尾部直接构造元素,省去了拷贝或移动元素的过程
    
    ```cpp
    vector<pair<int, int>> v;
    v.emplace_back(1, 1);
    ```

- 比较
适用于比较运算符`==`,`!=`,`>=`,`<=`,`>`,`<`
    * 长度不同时
    短vector < 长vector
    * 长度相同时
    基于字典序比较


***


## Standard Library
[Web](https://en.cppreference.com/w/cpp/standard_library)

### `<algorithm>`

#### std::all_of, std::any_of, std::none_of

#### std::copy

#### std::min

#### std::sort

### `<cctype>`
`<ctype.h>` in C standard library

#### std::isalnum
字母或数字则true

#### std::isalpha
字母则true

#### std::isdigit
数字则true


### `<exception>`

#### std::exception
Provides consistent interface to handle errors through the throw expression

### `<fstream>`

#### std::ifstream

#### peek()
字符流下一个

### `<functional>`

#### std::function
通用的多态函数包装器
对C++中现有的可调用实体的一种类型安全的包裹


#### `std::greater<T>`


#### `std::less<T>`


### `<iostream>`

#### `std::cerr`

#### `std::hex`

### `<memory>`

#### `std::make_unique`
C++14
构建unique_ptr指向新对象

#### `std::make_unique_for_overwrite`
C++20

#### std::share_ptr
Added in C++11
智能指针，它通过指针保留对象的共享所有权

#### std::unique_ptr
Added in C++11
智能指针


### `<numeric>`

#### std::gcd()
Added in C++17


### `<stdexcept>`

### std::runtime_error
class, 


### `<tuple>`
Added in C++11


#### std::get<index>()
```cpp
std::tuple<bool, int, std::string> a(true, 0, "qwe");
bool s = std::get<0>(a);
int d = std::get<1>(a);
std::get<0>(a) = false;
```


#### std::ignore
任何值均可赋给而无效果的未指定类型的对象
目的是令 std::tie 在解包 std::tuple 时作为不使用的参数的占位符使用


#### std::make_tuple


#### std::tie()
```cpp
std::tuple<bool, int, std::string> a(true, 0, "qwe");
bool s;
std::tie(s, std::ignore, std::ignore) = a;
```


#### std::tuple
元组,类似结构体
```cpp
template<class... Types>
class tuple;
```
按照索引顺序访问其中的元素
大小在编译时确定，不支持动态添加或移除元素

### `<unordered_map>`

#### std::unordered_map<Key,T,Hash,KeyEqual,Allocator>::count
计算给定键的个数, 即检查是否存在键



### `<utility>`

#### std::move
将左值转化为右值, 可以被右值引用指向
实现移动语义, 避免拷贝, 从而提升性能


### other

#### dynamic_cast
安全地将指针和引用沿继承层次结构向上、向下和横向转换为类
存在开销, 主要用于向下


***


## Third-Party Library

### <gmpxx.h>
GNU Multiple Precision Arithmetic Library (GMP)
大整数算术运算

***

## 语法

### 循环

* `for (auto [i, i] : v){}`
    ```cpp
    vector<pair<int, int>> v;
    for (auto [i, j] : v){}
    //: ||
    for (auto ij : v)
    {
        auto i = ij.first;
        auto j = ij.second;
    }
    ```

### 指令

#### pragma
预处理器指令

### 宏

`#define <tar> [source]`.

#### `##`

用于将左右 token 拼接成一个新 token.

```c
#define qwe_t(a, b) class a##b {}
qwe_t(qwe, asd) //: class qweasd {}
#define qwe_func(a) class qwe##a {}
qwe_func(asd) //: class qweasd {}
```

#### 通过编译参数定义宏

编译器在预处理前把命令行中的宏定义加入符号表, 等价于在源文件开头写 `#define`.

- GCC/Clang: `-D<name>[=<value>]`
    - `-D<name>`: 无值时展开为 `1`, 常用作功能开关.
        ```sh
        g++ -DDEBUG main.cpp
        ```
        等价于 `#define DEBUG 1`, `#ifdef DEBUG` 与 `#if DEBUG` 均可判断.
    - `-D<name>=<value>`: 定义带值的宏.
        ```sh
        g++ -DVERSION=102 main.cpp
        ```
    - `-U<name>`: 取消宏定义, 与 `-D` 按命令行出现的顺序依次生效.
- MSVC: `/D<name>[=<value>]`, `/U<name>`.

注意:

- 字符串值需用 shell 单引号包住整个参数, 让引号保留到预处理阶段:
  `-D'NAME="qwe"'` 等价于 `#define NAME "qwe"`.
- 含空格、`>` 等符号的值同样要加引号, 否则被 shell 当作分词或重定向.
  函数式宏也可以这样注入: `-D'MAX(a,b)=((a)>(b)?(a):(b))'`.
- 避免与源码内的 `#define` 重名, 否则触发重定义警告.

### 类型转换

#### reinterpret_cast

将这部分内存当作另一种类型来看待.

### 枚举

keyword `enum`.

```cpp
enum qwe {};
```

#### 限定作用域

```cpp
enum class qwe{};
enum struct qwe{};
```

两种写法等价.
修饰后, 枚举值需加类型名限定.
```cpp
qwe x = qwe::q;
```
不会污染外围作用域.

强类型, 需进行显式转换.
```cpp
int i = static_cast<int>(qwe::q);
```

### 联合体

keyword `union`.

```cpp
union qwe {
    int i;
    float f;
    char c[4];
};
```

- 所有成员共用同一块内存, 大小取最大成员的字节数, 并按最大对齐补齐.
- 同一时刻只有最后写入的成员是活跃成员; 读非活跃成员在标准中是未定义行为,
  常见实现按位重新解释, 可移植性差.
- 可带构造函数、成员函数和静态成员, 但不能有虚函数、引用成员和基类.
- 匿名联合体 `union { ... };`: 成员直接注入外围作用域.
- 非平凡成员需手动构造/析构 (C++11 起允许非受限联合体).
    ```cpp
    union qwe {
        std::string s;   //: 非平凡成员
        int i;
        qwe() : i(0) {}  //: 构造时需指明活跃成员
        ~qwe() {}        //: s 不会被自动析构
    };
    ```
- C++17 起 `std::variant` 是类型安全的替代.

### 模板

- `template 类型 函数名<模板实参>(参数列表);`: 显示实例化定义.

- `template <class T>`: 模板参数, T 为类型参数.
- `template <int N>`: 非类型模板参数, N 需为编译期常量.

#### 参数包

- `template <Args... args>`: 可变参数模板 (值包).
- `template <class... Args>`: 可变参数模板 (类型包).
- `args...`: 展开参数包.
- `sizeof...(args)`: 返回参数包中元素的个数.

#### 类模板

```cpp
template <class T, int N>
class QWE {};
//: 全特化
template <>
class QWE<float, 1> : public ASD { return 0; };
//: 偏特化
template <int N>
class QWE<float> : public ZXC { return N; };
```

#### 函数模板

```cpp
template <class T, int N>
void qwe(T a) { return N; }
```

### 断言

#### static_assert

C++11 引入. C++17 支持单参数形式.

编译期断言, 在编译阶段检查条件是否成立.
条件需是编译期常量表达式 (`constexpr`).

### 属性

`__attribute__`

#### aligned()

GCC/Clang 提供的扩展属性, 强制指定变量或类型的内存对齐字节数.
```cpp
int x __attribute__((aligned(64)));
//: x 的起始地址为 64 的倍数.
```
C++11 起有标准特性 `alignas()`.
```cpp
alignas(64) int x;
```

### const

- 函数名前: 返回值为const.
- 函数名后: 函数不能修改class的成员.

- `const void* const qwe[];`: qwe 数组中每个元素都是指向 `const void` 的 `const` 指针.
    - 指向数据不可变.
    - 指针本身不可变.

### virtual
虚函数, 位置在函数返回类型前
函数声明中加, 函数实现中不加


### override

重写虚函数, 位置在函数名后
函数声明中加, 函数实现中不加

### static

函数声明中加, 函数实现中不加

### using

C++11 加入.

#### 定义别名

```cpp
using qwe_t = qwe;
```

用法与 `typedef` 类似.

可以用于定义一个指向函数的指针类型.
```cpp
using qwe_t = bool (*)(const QWE& qwe);
using qwe_func = bool (const QWE& qwe);
```

***


## CRTP
Curiously Recurring Template Pattern
奇异递归模板模式

