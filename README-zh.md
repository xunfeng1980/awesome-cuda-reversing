# Awesome CUDA Reversing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

CUDA kernel 逆向、PTX/SASS 分析、CUBIN/fatbin 工具链以及底层 GPU kernel 优化资源列表。

CUDA reversing 处在二进制分析、编译器考古、GPU 性能优化和 AI 系统工程的交界处。这个列表关注一件事：理解 NVIDIA CUDA kernel 编译之后是什么样，以及如何分析真正运行在 GPU 上的代码。

[English](README.md)

## 目录

- [入门](#入门)
- [核心概念](#核心概念)
- [演讲和幻灯片](#演讲和幻灯片)
- [项目和知识库](#项目和知识库)
- [NVIDIA 官方参考](#nvidia-官方参考)
- [反汇编和二进制工具](#反汇编和二进制工具)
- [案例研究](#案例研究)
- [推荐工作流](#推荐工作流)

## 入门

推荐阅读路径：

```text
RE//verse 2026 CUDA 反编译录像和幻灯片
  -> ptxNinja：PTX lifting
  -> SASS King：SASS pattern recognition
  -> MXFP4 kernel 文章：端到端优化案例
```

## 核心概念

### PTX

NVIDIA CUDA device code 的虚拟 ISA 和中间表示。PTX 是文本格式，有官方文档，带类型信息，通常更容易 lift 到中间语言。

### SASS

NVIDIA 原生 GPU 指令集，位于 CUBIN 中，由 GPU 实际执行。SASS 和具体架构绑定，比 PTX 更缺少公开文档。

### CUBIN

CUDA binary object，通常是 ELF 容器，包含 device executable section、metadata、symbol、relocation 和架构相关机器码。

### Fatbinary / fatbin

嵌入 host executable 的 CUDA 容器，可能同时包含面向虚拟 compute target 的 PTX 和面向具体 SM target 的 CUBIN。

### SM architecture

Streaming Multiprocessor 目标架构，例如 `sm_80`、`sm_90a`、`sm_120`、`sm_120a`。

### Warp-level execution

CUDA 代码经常 lower 成 32-lane warp 相关结构，包括 predication、divergence/reconvergence、shuffle、barrier、scoreboard 和 tensor-core 指令。

## 演讲和幻灯片

- [RE//verse 2026: Challenges in Decompilation and RE of CUDA-based Kernels](https://www.youtube.com/watch?v=ns5jFuEdeFg) - Nicolò Altamura 关于 CUDA kernel 逆向、PTX 和初步 SASS 反编译 pipeline 的演讲录像。
- [Challenges in Decompilation and Reverse Engineering of CUDA-based Kernels](https://nicolo.dev/files/pdf/reverse26-cuda-kernels.pdf) - 从逆向视角介绍 CUDA，并给出 PTX 与 SASS 反编译 pipeline。
- [RE//verse 2026 session page](https://reverse-2026.sessionize.com/session/1059205) - 上面 CUDA kernel 反编译演讲的会议页面。

## 项目和知识库

- [ptxNinja](https://github.com/seekbytes/ptxNinja) - 用于探索 PTX kernel 并接入 Binary Ninja 分析流程的插件。
- [SASS King](https://github.com/florianmattana/sass-king) - 系统化 SASS 逆向项目，结合受控 CUDA kernel、原始 SASS evidence、runtime probe 和可复用 audit signature。
- [SASS King pattern library](https://github.com/florianmattana/sass-king/tree/main/patterns) - 命名的 SASS 审计 pattern，包括 warp reduction、tensor-core accumulator chain、LDSM、STSM、async copy pipeline、divergence/reconvergence、spill 和 uniform-register flow。
- [SASS King SM120 instruction glossary](https://github.com/florianmattana/sass-king/blob/main/knowledge/SASS_INSTRUCTIONS_SM120.md) - 基于证据整理的 SM120 / SM120a 指令族清单。
- [ptx-isa-markdown](https://github.com/technillogue/ptx-isa-markdown) - 转换成可搜索 Markdown 的 PTX ISA 文档。

## NVIDIA 官方参考

- [PTX ISA documentation](https://docs.nvidia.com/cuda/parallel-thread-execution/) - 官方 Parallel Thread Execution ISA 参考。
- [CUDA Binary Utilities](https://docs.nvidia.com/cuda/cuda-binary-utilities/index.html) - `cuobjdump`、`nvdisasm`、`cu++filt` 和 `nvprune` 的官方文档。
- [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html) - CUDA execution model、memory hierarchy、synchronization、warp-level primitive 和编程模型参考。
- [CUDA Toolkit Documentation](https://docs.nvidia.com/cuda/) - CUDA compiler、runtime、driver、profiler 和 binary utility 文档入口。

## 反汇编和二进制工具

- [denvdis](https://github.com/redplait/denvdis) - 非官方 NVIDIA SASS disassembler 和 inline patcher，可用于交叉检查 instruction field 和底层 encoding 细节。
- [CuAssembler](https://github.com/gpuocelot/cuasm) - 非官方 SASS assembler，面向 Pascal、Volta、Turing 和 Ampere 时代 CUDA binary。
- [JEB: Reversing Nvidia GPU's SASS code](https://www.pnfsoftware.com/blog/reversing-nvidia-cuda-sass-code/) - 关于 JEB SASS disassembler plugin 的文章，可处理 CUBIN 中的 SASS。
- [CUPTI SASS source mapping tutorial](https://eunomia.dev/others/cupti-tutorial/sass_source_map/) - 使用 CUPTI 提取 SASS 并映射回源码上下文的教程。

## 案例研究

- [I Wrote an MXFP4 Quantization Kernel and Ranked #1 on Tensara](https://florianmattana.com/posts/mxfp4_article/) - 展示 E8M0 scaling、round-to-nearest-even、FP4 packing 等正确性细节如何与 coalesced memory access、warp shuffle 等性能细节交织在一起。
- [SASS King, Part 1: Reading NVIDIA SASS from First Principles](https://florianmattana.com/posts/sass_king/) - 基于受控 kernel 的 SASS 阅读方法入门。
- [SASS King, Part 2: Reading the Compiler's Mind](https://florianmattana.com/posts/sass-king-part-2-reading-the-compiler-mind/) - 从小型 CUDA 实验观察编译器如何生成 SASS pattern。

## 推荐工作流

### PTX-first analysis

当 fatbinary 中保留 PTX，或可以从源码生成 PTX 时，适合这条路线。

```text
CUDA source or fatbin
  -> PTX
  -> ptxNinja / custom PTX parser
  -> CFG, SSA, dataflow
  -> high-level kernel understanding
```

适合理解虚拟 ISA、kernel signature、typed operation、predication、memory space 和源码级意图。

### SASS pattern audit

当目标是生产 CUBIN，或者真实机器码本身很重要时，适合这条路线。

```text
CUBIN or fatbin
  -> cuobjdump / nvdisasm / denvdis
  -> SASS dump
  -> SASS King pattern matching
  -> tensor-core, memory, control-flow, and scheduling interpretation
```

适合识别 GPU 实际执行的结构：tensor-core chain、async copy pipeline、shared-memory staging、warp collective、register spill、predicated exit 和 epilogue。

### PTX plus SASS comparison

适合受控实验和编译器考古。

```text
One controlled CUDA kernel
  -> PTX intent
  -> SASS realization
  -> diff across one changed variable
  -> compiler decision or instruction-pattern hypothesis
```

这条路线把 ptxNinja 风格的 lifting 路线和 SASS King 风格的证据路线连接起来。

## 贡献

欢迎提交 Pull Request。

适合加入的内容包括：

- PTX、SASS、CUBIN、fatbin 或 CUDA binary 分析相关公开工具；
- CUDA kernel reverse engineering 相关论文、演讲、幻灯片或文章；
- 基于 PTX 或 SASS evidence 的 CUDA kernel 优化案例；
- 明确标注目标架构的资料，例如 `sm_80`、`sm_90a`、`sm_120a`；
- 能区分 observation、inference 和 speculation 的资源。

请保持条目简洁，并说明该资源为什么对 CUDA reversing 有帮助。
