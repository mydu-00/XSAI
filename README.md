# XSAI with an External Vector Unit

[简体中文](readme.zh-cn.md)

[XSAI](https://github.com/OpenXiangShan/XSAI) is a RISC-V processor built on XiangShan’s Kunminghu V2 core for general-purpose computing and AI inference. This branch adds an External Vector Unit (EVU) alongside the CUTE matrix unit. CUTE computes matrix products; the EVU handles operations such as reductions, normalization and low-precision conversion.

## Architecture

| Component | Role |
| --- | --- |
| Kunminghu V2 core | Runs the program, decodes matrix and EVU instructions, and synchronizes the accelerators with scalar code. |
| CUTE matrix unit | Loads matrix tiles, performs matrix multiply-accumulate operations, and stores the results. |
| External Vector Unit (EVU) | Executes long-vector instructions using its own register file, separate from the core’s RISC-V Vector (RVV) registers. The default EVU configuration has 32 registers of 4,096 bits each and a 512-bit datapath. |
| High-bandwidth L2 cache (HBL2) | Provides the memory path for accelerator loads and stores. CUTE and the EVU exchange tensors through memory. |

## Programming model

A C program can issue EVU instructions through the [intrinsics](software/evu/include/evu_intrinsics.h): it sets the vector length, loads data into EVU registers, computes on those registers, and stores the results. `EVU_SYNC()` waits for earlier EVU work to finish.

For example, RMSNorm reduces a row of squared values to compute its normalization factor. For NVFP4 quantization, `xv.block.amax` finds the maximum absolute value in each 16-element block; `xv.block.pack` scales and packs 16 FP32 values into eight bytes. The [software examples](software/evu/) also cover online softmax and conversions involving BF16, FP8 and FP4.

## Repository overview

| Source | Contents |
| --- | --- |
| [XSTile.scala](src/main/scala/xiangshan/XSTile.scala) | Connections between the core, accelerators and cache |
| [EVU hardware](src/main/scala/xiangshan/evu/) | Instruction definitions, vector execution, register file and memory unit |
| [CUTE](CUTE) · [XSAICache](XSAICache) | Matrix unit and cache subsystem |
| [EVU software](software/evu/) · [DiffTest](difftest) | Programming interface, bare-metal workloads and differential verification |

XSAI is developed by the XiangShan team. The project is licensed under the [Mulan PSL v2](LICENSE).

Copyright © 2020–2025 Institute of Computing Technology, Chinese Academy of Sciences; © 2021–2025 Beijing Institute of Open Source Chip; © 2020–2022 Peng Cheng Laboratory.
