# CUDA

[官网教程](https://docs.nvidia.com/cuda/archive/13.2.2/cuda-programming-guide/index.html#1)

## kernel

CUDA C++ 中对“在 GPU 上并行执行的函数”的专有称呼.

- 使用 `__global__` 限定符进行声明.
- 在 device 端执行, 通常在 host 端调用.
- 必须返回 void.

### launch

1. C++ 语法: 调用 kernel 时, 需在函数名和参数列表间插入 `<<<grid, block, sharedMem, stream>>>` 来指定配置.
  ```cpp
  kernel<<<gridDim, blockDim>>>(args...);
  ```
    - grid: grid 内 block 数量, 类型 `dim3` 或 `int`.
    - block: 每个 block 内 thread 数量, 类型 `dim3` 或 `int`.
    - sharedMem: 可选.
    - stream: 可选.
1. Runtime API
1. Driver API

## 线程层次结构

参考 [Thread Hierarchy](https://docs.nvidia.com/cuda/archive/13.2.2/cuda-programming-guide/index.html#thread-hierarchy)、[SIMT Architecture](https://docs.nvidia.com/cuda/archive/13.2.2/cuda-programming-guide/index.html#simt-architecture)、[Thread Block Clusters](https://docs.nvidia.com/cuda/archive/13.2.2/cuda-programming-guide/index.html#thread-block-clusters).

```
Grid
└── Block (共享 shared memory, 可内部同步)
    └── Warp (32 threads, SM 调度执行的基本单位)
        └── Thread (独立寄存器与局部变量)
```

- **Grid**: 一次 kernel launch 产生的全部 thread block.
- **Block**: 线程块, 内部线程共享 shared memory, 可用 `__syncthreads()` 同步; 每 block 最多 1024 个线程.
- **Warp**: block 按 32 个线程划分, SM 实际以 warp 为单位调度执行.
- **Thread**: 最小执行单元.
- **Thread Block Cluster** (SM90+): 由多个 block 组成, 可协同调度并通过 distributed shared memory 互相访问.

### 内置变量

| 变量 | 类型 | 含义 |
| --- | --- | --- |
| `gridDim` | `dim3` | grid 各维 block 数量 |
| `blockIdx` | `uint3` | 当前 block 在 grid 中的索引 |
| `blockDim` | `dim3` | block 各维 thread 数量 |
| `threadIdx` | `uint3` | 当前 thread 在 block 中的索引 |

### 全局索引

一维:

```cpp
int tid = blockIdx.x * blockDim.x + threadIdx.x;
```

二维:

```cpp
int row = blockIdx.y * blockDim.y + threadIdx.y;
int col = blockIdx.x * blockDim.x + threadIdx.x;

if (row < M && col < N) {
  // ...
}
```

`blockDim` 不一定整除问题规模, 因此需要边界检查.

### SIMT

Single Instruction, Multiple Threads:

- 同一 warp 内的线程执行同一条指令, 但处理各自的数据.
- 分支发散时, 不同路径依次串行执行, 不满足路径条件的线程被屏蔽.
- Volta 之后支持 independent thread scheduling, 但性能上仍应尽量避免 warp 内发散.
- block 级同步使用 `__syncthreads()`, warp 级同步使用 `__syncwarp()`; 二者都不能放在可能发散的代码中.

### 调度与资源

- block 由硬件按任意顺序分配到 SM, 执行顺序和完成时间均不保证.
- 一个 SM 可同时驻留多个 block / warp, 实际并发数受寄存器与 shared memory 用量限制.
- shared memory 由 block 内线程共享, 寄存器由 thread 私有; 搬运数据时可由 block 协作使用 `cp.async` 隐藏 global memory 延迟.

## type

### dim3

### uint3

```c
struct {
  unsigned int x;
  unsigned int y;
  unsigned int z;
};
```
## 操作

### 填充元素

```cpp
if (TILE * sizeof(T) <= x) {
  return x / sizeof(T);
}
```
tile 总字节数不超过 x 字节时，将元素数提升到填满的粒度.

### 向上取整

x 向上取整到 tile 的整数倍.
```cpp
x = ((x + tile - 1) / tile) * tile;
```

### block 单次执行

某些操作在一个 block 内仅需执行一次.
```c
if (threadIdx.x == 0) {}
```

## major

```
C[M, N] = A[M, K] * B[K, N]
```
- C:
    - M-major：col-major 列优先存储
    - N-major：row-major 行优先存储
- A：
    - M-major：col-major 列优先存储
    - K-major：row-major 行优先存储
- B：
    - K-major：col-major 列优先存储
    - N-major：row-major 行优先存储

## 宏

### __CUDA_ARCH__

内置预处理器宏.

编译 device 时有定义; host 端无定义.

## 存储层次结构

由快到慢, 容量由小到大:

| 存储 | 作用域 | 位置 | 管理方式 | 特点 |
| --- | --- | --- | --- | --- |
| Register | 单线程私有 | 片上 | 编译器分配 | 延迟最低、容量最小, 分配过多会 spill 到 local |
| Shared Memory | block 内共享 | 片上(每 SM) | 程序员显式管理 | 可作 scratchpad, 需注意 bank conflict |
| L1 Cache | 每 SM | 片上 | 硬件管理 | 缓存 global/local 访存 |
| L2 Cache | 全设备共享 | 片上 | 硬件管理 | 跨 SM 一致, GPU 最后一级缓存 |
| Global Memory | grid 内共享 | 显存(HBM/GDDR) | 程序员管理 | 容量大、延迟高、带宽高 |
| Constant Memory | grid 内只读 | 显存 + 常量缓存 | host 写入 | 同一 warp 读同一地址时可广播 |
| Local Memory | 单线程私有 | 显存 | 编译器分配 | 逻辑私有, 实际位于片外, 常用于寄存器 spill 或动态索引数组 |
| Texture Memory | grid 内只读 | 显存 + 纹理缓存 | host 绑定 | 适合具有空间局部性的只读访问 |

对应限定符:

- `__shared__`: shared memory.
- `__constant__`: constant memory.
- `__device__`: global memory (device 端可读写, host 端通过 API 访问).
- local memory 无显式限定符, 由编译器隐式使用.

越靠近计算核心, 存储越快但容量越小. `cp.async` 流水线的目的就是通过多级 shared memory 缓冲, 隐藏 global memory 的高访问延迟.

## cp.async 流水线

### 异步拷贝

`cp.async` 将数据直接从 global memory 拷贝到 shared memory, 不经过寄存器.

```c
// PTX
cp.async.ca.shared.global [dst], [src], 16;
cp.async.cg.shared.global [dst], [src], 16;
```

- `.ca`: 经 L1 和 L2 缓存, 支持 4/8/16 字节.
- `.cg`: 绕过 L1, 仅缓存到 L2, 只支持 16 字节.
- 16 字节拷贝要求 src 和 dst 均 16 字节对齐, 吞吐也最好.
- 越界时可提供 `src-size`, 实际只拷贝 `src-size` 字节, 其余部分补 0:
  ```c
  cp.async.ca.shared.global [dst], [src], 16, src_size;
  ```

C++ 封装 (`<cuda_pipeline.h>`):

```cpp
__pipeline_memcpy_async(dst_shared, src_global, size, zfill);
__pipeline_commit();
__pipeline_wait_prior(N);
```

### 同步原语

- `cp.async.commit_group`: 将此前发出的异步拷贝归为一组.
- `cp.async.wait_group N`: 等待除最近 N 组外的所有组完成. 允许提交空组以维持组计数.
- 对应的 C++ 接口为 `__pipeline_commit()` 和 `__pipeline_wait_prior(N)`.
- 等待仅保证调用线程自己的拷贝完成; 要让 block 内其他线程看到 shared memory 中的数据, 仍然需要 `__syncthreads()`.

### 多级流水线调度

使用环形缓冲区保存多级 tile:

```cpp
constexpr int STAGES = 3;

__shared__ alignas(16) T smem[STAGES][TILE];

// prologue: 预取前 STAGES - 1 个 tile
for (int s = 0; s < STAGES - 1; ++s) {
  copy_async(smem[s], gmem + s * TILE);
  __pipeline_commit();
}

// mainloop
for (int k = 0; k < K_TILES; ++k) {
  // 等待最早的一组完成, 此时最近 STAGES - 2 组仍可在途
  __pipeline_wait_prior(STAGES - 2);
  __syncthreads();  // 确保所有线程的拷贝都已完成

  compute(smem[k % STAGES]);

  int next = k + STAGES - 1;
  if (next < K_TILES) {
    copy_async(smem[next % STAGES], gmem + next * TILE);
  }
  __pipeline_commit();  // 即使没有新拷贝也提交空组
}

__pipeline_wait_prior(0);
__syncthreads();
```

调度顺序:

1. prologue 先发出 `STAGES - 1` 组拷贝, 填满除当前 stage 外的缓冲.
2. 每次循环先等最老的 stage 到达, 再计算该 stage.
3. 计算完成后复用刚空出的缓冲, 发出后续 tile 的拷贝.
4. `wait_group` 中保留的在途组数应与 stage 数对应, 使拷贝与计算重叠.

### 注意事项

- 整个 block 协作搬运 tile 时, 每个线程负责自己那部分数据, 各线程分别 `commit`/`wait`, 最后用 `__syncthreads()` 汇合.
- 计算完当前 stage 后才能覆盖它; 在复用缓冲前需要 barrier 保证所有线程都已读取完毕.
- 循环末尾即使没有后续 tile, 也要 `commit` 空组, 否则 `wait_prior` 的组计数会错位.
- 尾块或越界 tile 通过 `src-size` 补零处理; 若地址本身可能越界, 需要额外判断以避免非法访问.
- `__syncthreads()` 不能被放在分支中, 需保证 block 内所有线程都会执行.

## Tile IR

面向 tile.

- 以 MLIR dialect 形式定义，同时有稳定的二进制 bytecode 格式。文本 MLIR 形式主要用于调试和编译器开发，不是分发格式。
- CUDA Toolkit 和驱动中提供类似 PTX 的优化编译器，将 Tile IR 降级到具体 GPU 架构。
- 上层语言通过它生成代码，例如 cuTile Python 和 *CUDA Tile C++*。
- 可与现有 CUDA C++ / PTX 模型互操作。

