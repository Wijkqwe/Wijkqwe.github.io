# clang

[Clang Release Notes](https://clang.llvm.org/docs/ReleaseNotes.html)
[Clang Compiler User’s Manual](https://clang.llvm.org/docs/UsersManual.html)

## argument

[Clang command line argument reference](https://clang.llvm.org/docs/ClangCommandLineReference.html)

- `-O0`: 无优化.
- `-O1`: 基础优化.
- `-O2`: 标准优化.
- `-O3`: 激进优化.

- 无相关选项: 预处理 + 编译 + 汇编 + 链接, 输出可执行文件.
- `-E`: 预处理
- `-S`: 预处理 + 编译, 输出 `.s` 汇编文件.
  > 未指定目标时输出 `clang` 默认目标, 可通过 `clang -v` 查看.
- `-c`: 预处理 + 编译 + 汇编, 输出 `.o` 目标文件.

- `-emit-llvm`: 输出 LLVM IR. 需与阶段控制选项结合使用.
    - `-S -emit-llvm`: `.ll` 文本格式.
    - `-c -emit-llvm`: `.bc` 二进制格式.

- `-I[ ]<path>`: 指定头文件搜索路径.
- `-l[ ]<name>`: 指定需要链接的库 `lib<name>`.
- `-L[ ]<path>`: 指定额外的库的搜索路径.

- `-save-temps`: 保留中间文件.
- `-std=<>`: 指定 C++ 版本.
- `-target <>`:
  > https://clang.llvm.org/docs/CrossCompilation.html#target-triple

- `-mllvm <arg>`: 将参数送入 LLVM 库.
    - `--print-after-all`: 每个 Pass 执行后输出 IR.
- `-Xclang <前端选项>`: 将选项传递给 clang 的前端(`-cc1` 调用).
  每次只传递一个选项.
    - `-disable-O0-optnone`: `clang -O0` 默认会给函数加上 `optnone` 属性,
      导致 `llc -O2` 仍然跳过所有优化 Pass.
    - `-ast-dump`: 输出 AST, 链接时报错.
    - `-target-sdk-version=<ver>`: 指定 SDK 版本. 通常仅在 macos 上有用.
- `-Xarch_device <arg>`: 在异构编译中, 将参数传递给设备端编译工具链, 而不影响主机端.
    - `-nostdlibinc`: 禁止搜索标准系统头文件目录.

