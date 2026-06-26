# Awesome CUDA Reversing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of resources for CUDA kernel reverse engineering, PTX and SASS analysis, CUBIN/fatbin tooling, and low-level GPU kernel optimization.

CUDA reversing sits between binary analysis, compiler archaeology, GPU performance work, and AI systems engineering. This list focuses on practical material for understanding what NVIDIA CUDA kernels compile into and how to reason about the code that actually runs on the GPU.

[简体中文](README-zh.md)

## Contents

- [Start Here](#start-here)
- [Core Concepts](#core-concepts)
- [Talks and Slides](#talks-and-slides)
- [Projects and Knowledge Bases](#projects-and-knowledge-bases)
- [Official NVIDIA References](#official-nvidia-references)
- [Disassembly and Binary Tooling](#disassembly-and-binary-tooling)
- [Case Studies](#case-studies)
- [Suggested Workflows](#suggested-workflows)

## Start Here

Recommended reading path:

```text
RE//verse 2026 CUDA decompilation recording and slides
  -> ptxNinja for PTX lifting
  -> SASS King for SASS pattern recognition
  -> MXFP4 kernel article for an end-to-end optimization case study
```

## Core Concepts

### PTX

NVIDIA's virtual ISA and intermediate representation for CUDA device code. PTX is text-based, documented, typed, and often easier to lift into an intermediate language.

### SASS

NVIDIA's native GPU instruction set, emitted into CUBINs and executed by the GPU. SASS is architecture-specific and much less documented than PTX.

### CUBIN

CUDA binary object, usually an ELF container with device executable sections, metadata, symbols, relocations, and architecture-specific machine code.

### Fatbinary / fatbin

Container embedded in host executables that may include PTX for virtual compute targets and CUBINs for concrete SM targets.

### SM architecture

Streaming Multiprocessor generation target such as `sm_80`, `sm_90a`, `sm_120`, or `sm_120a`.

### Warp-level execution

CUDA code often lowers into patterns involving 32-lane warps, predication, divergence and reconvergence, shuffle instructions, barriers, scoreboards, and tensor-core instructions.

## Talks and Slides

- [RE//verse 2026: Challenges in Decompilation and RE of CUDA-based Kernels](https://www.youtube.com/watch?v=ns5jFuEdeFg) - Video recording of Nicolò Altamura's talk on CUDA kernel reverse engineering, PTX, and an initial SASS decompilation pipeline.
- [Challenges in Decompilation and Reverse Engineering of CUDA-based Kernels](https://nicolo.dev/files/pdf/reverse26-cuda-kernels.pdf) - Introduces CUDA from a reverse-engineering perspective, then sketches a PTX and SASS decompilation pipeline.
- [RE//verse 2026 session page](https://reverse-2026.sessionize.com/session/1059205) - Conference entry for the CUDA kernel decompilation talk.

## Projects and Knowledge Bases

- [ptxNinja](https://github.com/seekbytes/ptxNinja) - Binary Ninja plugin for exploring PTX kernels and integrating PTX into Binary Ninja analysis workflows.
- [SASS King](https://github.com/florianmattana/sass-king) - Systematic SASS reversing project using controlled CUDA kernels, raw SASS evidence, runtime probes, and reusable audit signatures.
- [SASS King pattern library](https://github.com/florianmattana/sass-king/tree/main/patterns) - Named SASS audit patterns such as warp reductions, tensor-core accumulator chains, LDSM, STSM, async copy pipelines, divergence/reconvergence, spills, and uniform-register flow.
- [SASS King SM120 instruction glossary](https://github.com/florianmattana/sass-king/blob/main/knowledge/SASS_INSTRUCTIONS_SM120.md) - Evidence-backed inventory of observed SM120 / SM120a instruction families.
- [ptx-isa-markdown](https://github.com/technillogue/ptx-isa-markdown) - PTX ISA documentation converted into searchable Markdown.

## Official NVIDIA References

- [PTX ISA documentation](https://docs.nvidia.com/cuda/parallel-thread-execution/) - Official Parallel Thread Execution ISA reference.
- [CUDA Binary Utilities](https://docs.nvidia.com/cuda/cuda-binary-utilities/index.html) - Official documentation for `cuobjdump`, `nvdisasm`, `cu++filt`, and `nvprune`.
- [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html) - CUDA execution model, memory hierarchy, synchronization, warp-level primitives, and programming model reference.
- [CUDA Toolkit Documentation](https://docs.nvidia.com/cuda/) - Entry point for CUDA compiler, runtime, driver, profiler, and binary utility documentation.

## Disassembly and Binary Tooling

- [denvdis](https://github.com/redplait/denvdis) - Unofficial NVIDIA SASS disassembler and inline patcher. Useful for cross-checking instruction fields and low-level encoding details.
- [CuAssembler](https://github.com/gpuocelot/cuasm) - Unofficial SASS assembler for Pascal, Volta, Turing, and Ampere-era CUDA binaries.
- [JEB: Reversing Nvidia GPU's SASS code](https://www.pnfsoftware.com/blog/reversing-nvidia-cuda-sass-code/) - Blog post on a JEB disassembler plugin for SASS code embedded in CUBIN files.
- [CUPTI SASS source mapping tutorial](https://eunomia.dev/others/cupti-tutorial/sass_source_map/) - Tutorial on extracting SASS and mapping it back to source context with CUPTI.

## Case Studies

- [I Wrote an MXFP4 Quantization Kernel and Ranked #1 on Tensara](https://florianmattana.com/posts/mxfp4_article/) - Shows how correctness details such as E8M0 scaling, round-to-nearest-even, and FP4 packing interact with GPU performance details such as coalesced memory access and warp shuffles.
- [SASS King, Part 1: Reading NVIDIA SASS from First Principles](https://florianmattana.com/posts/sass_king/) - Introductory SASS reading methodology based on controlled kernels.
- [SASS King, Part 2: Reading the Compiler's Mind](https://florianmattana.com/posts/sass-king-part-2-reading-the-compiler-mind/) - Compiler-pattern view of SASS generated from small CUDA experiments.

## Suggested Workflows

### PTX-first analysis

Use this when PTX is available in the fatbinary or can be generated from source.

```text
CUDA source or fatbin
  -> PTX
  -> ptxNinja / custom PTX parser
  -> CFG, SSA, dataflow
  -> high-level kernel understanding
```

Good for understanding the virtual ISA, kernel signatures, typed operations, predication, memory spaces, and source-level intent.

### SASS pattern audit

Use this when the target is a production CUBIN or the real machine code matters.

```text
CUBIN or fatbin
  -> cuobjdump / nvdisasm / denvdis
  -> SASS dump
  -> SASS King pattern matching
  -> tensor-core, memory, control-flow, and scheduling interpretation
```

Good for recognizing what the GPU actually executes: tensor-core chains, async copy pipelines, shared-memory staging, warp collectives, register spills, predicated exits, and epilogues.

### PTX plus SASS comparison

Use this for controlled experiments and compiler archaeology.

```text
One controlled CUDA kernel
  -> PTX intent
  -> SASS realization
  -> diff across one changed variable
  -> compiler decision or instruction-pattern hypothesis
```

This connects the ptxNinja-style lifting path with the SASS King-style evidence path.

## Contributing

Pull requests are welcome.

Good additions are:

- public tools for PTX, SASS, CUBIN, fatbin, or CUDA binary analysis;
- papers, talks, slides, or posts about CUDA kernel reverse engineering;
- practical case studies of CUDA kernel optimization from PTX or SASS evidence;
- architecture-specific notes with clear target information such as `sm_80`, `sm_90a`, or `sm_120a`;
- resources that distinguish observed facts from inference and speculation.

Please keep entries concise and include why the resource matters for CUDA reversing.
