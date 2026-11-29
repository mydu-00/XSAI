# XSAI 核外向量扩展

[English](README.md)

[XSAI（香山·香炉峰）](https://github.com/OpenXiangShan/XSAI) 是基于香山昆明湖 V2 核心的 RISC-V 处理器，面向通用计算与 AI 推理。本分支在 CUTE 矩阵单元之外增加了核外向量单元（EVU）：CUTE 负责矩阵乘加，EVU 负责归约、归一化和低精度格式转换等向量运算。

## 处理器架构

| 组成 | 职责 |
| --- | --- |
| 昆明湖 V2 控制核 | 执行程序，译码矩阵和 EVU 指令，并协调加速器与标量代码之间的同步。 |
| CUTE 矩阵单元 | 加载矩阵分块，执行矩阵乘加，将结果写回内存。 |
| 核外向量单元（EVU） | 使用独立于核内 RVV 的寄存器堆执行长向量指令。默认配置有 32 个 4,096 位向量寄存器，数据通路宽 512 位。 |
| 高带宽二级缓存（HBL2） | 为加速器提供读写内存的通路。CUTE 与 EVU 通过内存交换张量。 |

## 编程模型

C 程序通过 [EVU 指令接口](software/evu/include/evu_intrinsics.h)设置向量长度，把数据载入 EVU 寄存器，在寄存器中完成计算，再把结果写回内存。标量代码需要等待前面的 EVU 工作完成时，调用 `EVU_SYNC()`。

以 RMSNorm 为例，EVU 对一行数据逐元素求平方，再归约求和，用于计算归一化因子。进行 NVFP4 量化时，`xv.block.amax` 求每组 16 个数的绝对值最大值，`xv.block.pack` 则按给定因子缩放 16 个 FP32 数，并将它们打包为 8 字节。[软件示例](software/evu/)还包括在线 Softmax，以及 BF16、FP8 和 FP4 相关的格式转换。

## 仓库内容

| 源码入口 | 内容 |
| --- | --- |
| [XSTile.scala](src/main/scala/xiangshan/XSTile.scala) | 处理器核、加速器和缓存之间的连接 |
| [EVU 硬件](src/main/scala/xiangshan/evu/) | 指令定义、向量执行、寄存器堆和访存单元 |
| [CUTE](CUTE) · [XSAICache](XSAICache) | 矩阵单元与缓存子系统 |
| [EVU 软件](software/evu/) · [DiffTest](difftest) | 编程接口、裸机负载与差分验证 |

XSAI 由香山团队开发，项目采用[木兰宽松许可证，第 2 版](LICENSE)。

版权所有 © 2020–2025 中国科学院计算技术研究所；© 2021–2025 北京开源芯片研究院；© 2020–2022 鹏城实验室。
