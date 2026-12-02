# MUSA 语言与 SDK 详解

> 本文介绍 MUSA 的语言模型、编译工具链、运行时、设备端接口及 S5000 上的 TCE/TME 编程路径。精确 API 和硬件能力以任务指定的 MUSA SDK 4.3.8 CC3.1 为准；网站链接作为可公开访问的参考，随后的版本可能更新。

## 1. MUSA 是什么

**MUSA 是摩尔线程的 GPU 编程平台和并行编程模型。**它包含设备端 C++ 扩展、编译器、运行时/驱动接口、设备库、调试分析工具以及面向特定硬件的编程接口。它让 host 代码分配和调度 GPU 工作，并让 device kernel 在大量线程上执行。[来源：[MUSA 5.2 MUSA 概览](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/what_is_musa/)，[MUSA SDK 资源页](https://developer.mthreads.com/resources/musa-sdk)]

MUSA 的编程语法与 CUDA 风格 C++ 有相似处，但应把相似性理解为开发体验和部分接口模式相近，而非二进制兼容或 API 完全等价。设备架构、内建函数、同步语义、编译选项和库 ABI 都必须查 MUSA 对应版本资料。[来源：[MUSA 5.2 C++ 语言扩展介绍](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/intro_to_musa_cpp)，[MUSA 4.3.x 编程指南](https://docs.mthreads.com/musa-sdk/version-4.3.x/programming_guide/)]

## 2. 语言与执行模型

### 2.1 Host 和 Device 两部分

- **Host 代码**运行在 CPU，负责选择设备、分配/释放设备内存、准备参数、启动 kernel、处理 stream/event 和查询错误。[来源：[MUSA 5.2 编程模型](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/programming_model/)，[本地 `musa_runtime.h`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/musa_runtime.h)]
- **Device 代码**由 GPU 线程执行。MUSA C++ 使用设备函数/kernel 等语言标记和内建变量表达并行计算；具体关键字、限定符和语法应以对应 SDK 的语言扩展章节为准。[来源：[MUSA 5.2 C++ 语言扩展介绍](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/intro_to_musa_cpp)]
- **并行层级**通常由 grid、block/workgroup、thread 组成。线程通过线程块索引、线程索引等内建变量定位数据；block 适合共同处理一个 tile 的线程组，grid 则覆盖整个问题域。[来源：[MUSA 5.2 GPU 并行基础](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/what_is_musa/gpu_parallel_basics)，[MUSA 5.2 编程模型](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/programming_model/)]
- **S5000/MP31 示例按 wave32 组织执行。**这是目标硬件相关事实；编写面向其他 MUSA 架构的代码时，不能把 S5000 的 wave 特性无条件视为所有设备的固定值。[来源：[MUSA 5.2 GPU 并行基础](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/what_is_musa/gpu_parallel_basics)]

### 2.2 并行线程如何协作

线程可通过寄存器保存私有值、通过 shared/local memory 在 block 内共享 tile，并通过适用的 barrier/同步机制建立先后关系。不同 memory space 有不同的作用范围、可见性和生命周期，不能因变量在语法上都是指针，就假定其地址空间与同步语义一致。[来源：[MUSA 5.2 内存层次](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/programming_model/memory_hierarchy)，[MUSA 5.2 编程模型](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/programming_model/)]

## 3. SDK 4.3.8 CC3.1 的组成

用户指定的权威版本是 **MUSA SDK 4.3.8 CC3.1 DEB**。官方资源页列出对应 SDK 下载包，任务说明将它指定为本次 S5000/GEMM 的 authoritative reference；因此以下低层签名、descriptor、barrier 和指令形状应以本地该版本包为最终依据。[来源：[官方 MUSA SDK 资源页](https://developer.mthreads.com/resources/musa-sdk)，[本地任务 `AGENTS.md`](AGENTS.md)]

该发行包内的软件组件包括：

| 组件 | 用途 | 来源 |
|---|---|---|
| MUSA Toolkit（mcc/Clang 工具链） | 编译 MUSA C++ host/device 程序，生成目标 GPU 代码；工具链包含编译器、头文件、库及相关工具。任务说明指出工具链基于 mcc/clang-14。 | [本地任务 `AGENTS.md`](AGENTS.md)，[MUSA SDK 资源页](https://developer.mthreads.com/resources/musa-sdk) |
| MUSA Runtime / Driver API | 设备发现、上下文/内存/stream/event、kernel launch 和运行时管理。头文件入口包括 `musa.h`、`musa_runtime.h`。 | [本地 SDK `musa_runtime.h`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/musa_runtime.h)，[本地任务 `AGENTS.md`](AGENTS.md) |
| `crt/sqmma.h`、`crt/sqmma.hpp` | SQMMA C++ 封装、atom 重载和 accumulator fragment/layout helper。 | [本地 `sqmma.h`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/crt/sqmma.h)，[本地 `sqmma.hpp`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/crt/sqmma.hpp) |
| `BuiltinsMTGPU.def` | 编译器内建函数的声明/参数签名索引，包括 TME、barrier 和 SQMMA 等接口。 | [本地 `BuiltinsMTGPU.def`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/clang/Basic/BuiltinsMTGPU.def) |
| `IntrinsicsMUSA.td` | LLVM 层 MUSA intrinsic 的定义，包括 TME tile load/store/prefetch、async barrier、TCE/SQMMA 指令族。 | [本地 `IntrinsicsMUSA.td`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/llvm/IR/IntrinsicsMUSA.td) |
| 配套组件 | 本任务 SDK 包说明包含 Linux 驱动 3.3.8、muDNN 3.1.8、MCCL 2.1.8、Triton 1.4.7、TileLang 0.1.8。竞赛提交限制依任务说明：提交路径不能依赖 Triton、TileLang 或代做 GEMM 的高层库。 | [本地任务 `AGENTS.md`](AGENTS.md) |

SDK 是一组彼此配套的版本组件。仅更换头文件而不考虑编译器、驱动、运行时可能导致声明存在但不能编译、链接、加载或正确运行；报告实验结果时应记录 SDK、驱动和 GPU 架构版本。[来源：[MUSA SDK 资源页](https://developer.mthreads.com/resources/musa-sdk)，[本地任务 `AGENTS.md`](AGENTS.md)]

## 4. 从源代码到 GPU 执行

典型流程如下：

1. 编写 `.mu` / MUSA C++ 源文件，包含 host 端调度和 device kernel。
2. 使用 `mcc` 解析 C++/MUSA 扩展，执行 host/device 编译、设备架构特化和链接。
3. host 程序通过 Runtime API 选设备、准备内存和 launch 参数。
4. runtime/driver 将 kernel dispatch 到 GPU；设备线程按 grid/block/thread 执行。
5. 程序通过错误查询、同步、事件或 profiler 观察执行状态和耗时。

该流程是编程模型概述，不构成对具体 `mcc` 命令行参数或二进制容器格式的规范；这些细节以安装包中的 compiler/runtime 文档和实际工具 `--help` 为准。[来源：[MUSA 5.2 编程模型](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/programming_model/)，[MUSA SDK 资源页](https://developer.mthreads.com/resources/musa-sdk)，[本地 `musa_runtime.h`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/musa_runtime.h)]

设备端 C++ 是给编译器描述并行工作的语言接口。针对性能敏感代码，需确认编译器是否发出预期指令/布局；源代码里调用了某个模板并不足以证明生成了某种硬件指令。[来源：[本地 `BuiltinsMTGPU.def`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/clang/Basic/BuiltinsMTGPU.def)，[本地 `IntrinsicsMUSA.td`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/llvm/IR/IntrinsicsMUSA.td)]

## 5. S5000 上的高性能编程接口

### 5.1 TCE / SQMMA

MUSA SDK 为矩阵计算提供 TCE 相关接口和 SQMMA atom。SQMMA 将多个线程协作组织成矩阵运算，输入片段通常位于 shared memory，累加片段采用 SDK 规定的 fragment 布局。tile 形状、输入/累加类型、对齐、布局与同步必须匹配 MP31 支持的指令形式。[来源：[MUSA 5.2 Tensor Programming](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/tensor_programming)，[MUSA 5.2 TCE/TME API 参考](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/tce_tme_api_reference)，[本地 `sqmma.h`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/crt/sqmma.h)]

本地 SDK 的内建定义中能找到 MP31 的 `__musa_sqmma_m128n128_mma` 和 `__musa_sqmma_wait` 等接口；builtin 签名说明编译器能识别相应入口，`sqmma.h/.hpp` 则提供更高层的重载和 fragment 辅助。不同 API 层次不应混为一谈：直接 builtin 暴露更低层细节，C++ helper 帮忙表达 atom/layout，但都需要遵守架构支持条件。[来源：[本地 `BuiltinsMTGPU.def`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/clang/Basic/BuiltinsMTGPU.def)，[本地 `sqmma.h`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/crt/sqmma.h)，[本地 `sqmma.hpp`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/crt/sqmma.hpp)]

### 5.2 TME（Tensor Memory Engine）

TME 接口把多维 tensor descriptor 和 tile 坐标用于批量 tile 搬运。典型 GEMM producer 发起 A/B 的异步 load 到 shared-memory stage，consumer 在事务完成后调用 SQMMA，之后复用 stage 或执行 epilogue/store。[来源：[MUSA 5.2 Tensor Programming](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/tensor_programming)，[MUSA 5.2 TCE/TME API 参考](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/tce_tme_api_reference)]

4.3.8 SDK 中能看到 `__musa_tme_ld_tile_3d` 以及 TME load/store/prefetch intrinsic。调用时必须依据该版本定义核对 descriptor 类型、barrier 编号、tile 维度和坐标、swizzle 参数、缓存策略等字段；不可从其他编译器或 NVIDIA TMA API 复制参数布局。[来源：[本地 `BuiltinsMTGPU.def`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/clang/Basic/BuiltinsMTGPU.def)，[本地 `IntrinsicsMUSA.td`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/llvm/IR/IntrinsicsMUSA.td)]

### 5.3 Async barrier 与事务同步

异步 TME 搬运的发起与完成是两个事件。consumer 必须等待对应 transaction barrier 确认足够字节已到达，才能读取 tile；producer 在 stage 被 consumer 使用期间也不能覆盖它。异步 barrier 的初始化、事务字节数登记、arrival/wait、phase 管理应按 4.3.8 API 规范逐项核对。[来源：[MUSA 5.2 Tensor Programming](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/tensor_programming)，[本地 `BuiltinsMTGPU.def`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/clang/Basic/BuiltinsMTGPU.def)，[本地 `IntrinsicsMUSA.td`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/llvm/IR/IntrinsicsMUSA.td)]

一个常见的软件结构是 producer/consumer pipeline：producer 准备下一 tile，consumer 处理当前 tile，通过两个或更多 shared-memory stage 交替实现搬运与计算重叠。实际收益取决于 TME 和 SQMMA 能否并行、线程角色、资源占用与 barrier 开销，不能仅凭“异步”或“多 stage”推断提速。[来源：[MUSA 5.2 Tensor Programming](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/tensor_programming)，[本地研究计划](GEMM/S5000_GEMM_RESEARCH_AND_ITERATION_PLAN.md)]

## 6. 内存空间及常用 Runtime 能力

- **Device/global memory**：设备可见的大容量内存，host 可通过 runtime 管理；kernel 通过指针访问，TME 可以按 descriptor 搬入/搬出 tile。[来源：[MUSA 5.2 内存层次](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/programming_model/memory_hierarchy)，[本地 `musa_runtime.h`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/musa_runtime.h)]
- **Shared/local memory**：线程块协作用的本地存储，常用于 operand staging、layout 转换和中间结果；具体地址空间限定符和动态 shared-memory 启动方式查 C++ 语言指南与 Runtime API。[来源：[MUSA 5.2 内存层次](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/programming_model/memory_hierarchy)，[MUSA 5.2 C++ 扩展](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/intro_to_musa_cpp)]
- **Registers**：每线程快速私有状态；高寄存器使用量通常限制 occupancy。矩阵累加器和延长的 pipeline live range 是 GEMM 中的重要寄存器消耗项。[来源：[MUSA 5.2 内存层次](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/programming_model/memory_hierarchy)，[本地研究计划](GEMM/S5000_GEMM_RESEARCH_AND_ITERATION_PLAN.md)]
- **Runtime 管理对象**：设备、内存分配、stream、event、kernel launch 和错误处理。具体函数签名以 SDK runtime/driver 头文件及配套手册为准。[来源：[本地 `musa_runtime.h`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/musa_runtime.h)，[MUSA SDK 资源页](https://developer.mthreads.com/resources/musa-sdk)]

## 7. 版本与兼容性规则

1. **对 S5000 低层问题，使用任务指定的 4.3.8 CC3.1 SDK 作权威答案。**特别是 builtin 签名、TME descriptor、barrier 事务语义、SQMMA shapes、编译 target 和硬件限制。[来源：[本地任务 `AGENTS.md`](AGENTS.md)，[MUSA SDK 资源页](https://developer.mthreads.com/resources/musa-sdk)]
2. **官方在线 5.2 文档可帮助理解 S5000/MP31 的编程模型，但它与 4.3.8 包不是同一个发布版本。**用其解释概念时，具体代码仍回查 4.3.8 头文件。[来源：[MUSA 5.2 文档](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/)，[MUSA SDK 资源页](https://developer.mthreads.com/resources/musa-sdk)]
3. **4.3.x 旧版硬件架构章节不能自动代表 MP31。**同一个 MUSA 语言体系可以覆盖多代硬件，某个接口在通用文档出现不代表 S5000 的实现参数相同。[来源：[MUSA 4.3.x 硬件架构章节](https://docs.mthreads.com/musa-sdk/version-4.3.x/programming_guide/Chapter02)，[MUSA 5.2 Tensor Programming](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/tensor_programming)]
4. **使用库不等于使用语言。**muDNN、MCCL 等是配套库；低层 MUSA C++ kernel 可直接表达设备计算；比赛约束还可能禁止提交路径依赖某些上层库，必须按具体竞赛 ABI/规则判断。[来源：[本地任务 `AGENTS.md`](AGENTS.md)，[MUSA SDK 资源页](https://developer.mthreads.com/resources/musa-sdk)]
5. **性能结论需要目标设备证据。**API 存在、编译通过、功能正确、性能提升是四个独立判断。提交或发布优化前需分别验证编译、完整正确性和真实设备 timing。[来源：[本地任务 `AGENTS.md`](AGENTS.md)，[本地研究计划](GEMM/S5000_GEMM_RESEARCH_AND_ITERATION_PLAN.md)]

## 8. 本地 SDK 文件导航

| 要查的问题 | 首选文件 | 文件说明 |
|---|---|---|
| Runtime/driver API 声明 | `include/musa.h`、`include/musa_runtime.h` | 运行时和驱动入口的 C/C++ 声明。 |
| SQMMA atom、类型和重载 | `include/crt/sqmma.h` | 编译器内部头文件中的 SQMMA 声明/组合。 |
| SQMMA fragment 布局 helper | `include/crt/sqmma.hpp` | C++ 包装及 accumulator/fragment 相关辅助。 |
| builtin 的精确签名 | `include/clang/Basic/BuiltinsMTGPU.def` | 编译器对 `__musa_*` builtin 的登记和参数形状。 |
| LLVM intrinsic 定义 | `include/llvm/IR/IntrinsicsMUSA.td` | builtin 下层的 IR intrinsic 与指令族映射定义。 |
| S5000 在线编程说明 | 5.2 Tensor Programming、TCE/TME API Reference | 更易读的概念及 S5000 编程流程说明；与本地 4.3.8 代码版本区分。 |

上述路径对应本目录抽取出的 4.3.8 工具链头文件；任务提供的发行 ZIP 路径记录在 [`AGENTS.md`](AGENTS.md)。本机说明中曾提及的旧 `D:\Learning\CARIAD\_musa_sdk_4.3.8\...` 路径不作为本目录已存在文件的证据。[来源：[本地任务 `AGENTS.md`](AGENTS.md)，[本地抽取 SDK 目录](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/)]

## 9. 来源索引

- [官方 MUSA SDK 资源页](https://developer.mthreads.com/resources/musa-sdk)
- [MUSA SDK 5.2 概览](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/what_is_musa/)
- [MUSA SDK 5.2 GPU 并行基础](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/what_is_musa/gpu_parallel_basics)
- [MUSA SDK 5.2 编程模型](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/programming_model/)
- [MUSA SDK 5.2 内存层次](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/programming_model/memory_hierarchy)
- [MUSA SDK 5.2 C++ 语言扩展介绍](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/intro_to_musa_cpp)
- [MUSA SDK 5.2 Tensor Programming](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/tensor_programming)
- [MUSA SDK 5.2 TCE/TME API 参考](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/musa_cpp_syntax/tce_tme_api_reference)
- [MUSA SDK 4.3.x 编程指南](https://docs.mthreads.com/musa-sdk/version-4.3.x/programming_guide/)
- 本地 4.3.8 CC3.1 权威头文件：[`musa_runtime.h`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/musa_runtime.h)、[`sqmma.h`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/crt/sqmma.h)、[`sqmma.hpp`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/crt/sqmma.hpp)、[`BuiltinsMTGPU.def`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/clang/Basic/BuiltinsMTGPU.def)、[`IntrinsicsMUSA.td`](GEMM/_sdk_headers_extract_20261010_01/musa_toolkits_4.3.8/include/llvm/IR/IntrinsicsMUSA.td)
