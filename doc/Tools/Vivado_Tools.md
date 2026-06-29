# Xilinx（现 AMD）的FPGA开发

##  一、Vivado 工具链总概

Vivado 是 Xilinx（AMD）为 FPGA 与 SoC（如 Zynq、Versal 等）设计提供的**完整开发环境**。
它的工具链涵盖了从 **硬件电路设计 → 高层次综合 (HLS) → 系统软件开发 → 仿真验证 → 文档浏览** 的全过程。

---

### 1.1. **Vivado Design Suite**

**主要功能：**
FPGA 硬件设计的核心工具，用于 RTL 级开发（Verilog / VHDL），包括：

* **逻辑综合 (Synthesis)**：把 HDL 转成门级网表。
* **实现 (Implementation)**：布局布线、时序约束检查。
* **比特流生成 (Bitstream Generation)**：生成 `.bit` 或 `.bin` 文件，烧录到 FPGA。
* **IP Integrator**：图形化搭建系统（例如 Zynq SoC 的 PS+PL 架构）。
* **仿真与调试**：内置仿真器、ILA 调试。

> 生成的结果文件包括：
> * `.bit`（FPGA 配置文件）
> * `.hdf` / `.xsa`（系统描述文件，供 Vitis 使用）

---

### 1.2. **Vitis**

**主要功能：**
Vitis 是 **软件与系统级开发平台**，专为 Zynq / Versal 等嵌入式 SoC FPGA 设计。

* 支持 **C/C++、Python、OpenCL** 应用开发；
* 使用 Vivado 生成的 **硬件平台文件 (.xsa)**；
* 提供 **驱动程序与 BSP（Board Support Package）**；
* 可生成并部署可执行程序到 ARM 处理器上（PS 端）；
* 适合嵌入式 Linux 或裸机（Bare-metal）应用开发。

简而言之：

> Vivado 做硬件 
> Vitis 做软件

---

### 1.3. **Vitis HLS (High-Level Synthesis)**

**主要功能：**
高层次综合工具，用于把 **C/C++ 或 SystemC** 转换成可综合的 RTL（Verilog/VHDL）。

特点：

* 支持 **算法级加速设计**；
* 自动插入流水线、并行化、接口协议（AXI 等）；
* 输出 IP 核，可导入到 Vivado 进行集成；
* 常用于加速计算模块（如图像处理、AI 推理）。

举例：

> 你写一个 C 函数实现矩阵乘法 → Vitis HLS 自动转成硬件模块（IP） → Vivado 集成到设计中。

---

### 1.4. **Model Composer**

**主要功能：**
在 **MATLAB/Simulink** 环境中进行基于模型的 FPGA 设计。

* 图形化建模，不需直接写 HDL；
* 可与 Vitis HLS / Vivado 连接；
* 一键生成 FPGA 硬件模块；
* 支持与 MATLAB 数据流直接交互（仿真非常方便）。

适合人群：

> 习惯 Simulink 流程的算法开发人员（例如信号处理、控制系统）。

---

### 1.5. **DocNav (Documentation Navigator)**

**主要功能：**
官方的 **文档导航工具**。

* 提供所有 AMD/Xilinx 工具的官方文档、用户指南、应用笔记；
* 支持离线与在线模式；
* 内置搜索、分类导航，非常适合查 Vivado/Vitis 的 UG（User Guide）编号文档。

📌 举例：

> 想查 “Vivado Constraints User Guide” → 打开 DocNav → 搜索 “UG903”。

---

### 1.6 工具链关系总结

| 工具                 | 作用层次    | 输入          | 输出              | 主要用途         |
| ------------------ | ------- | ----------- | --------------- | ------------ |
| **Vivado**         | 硬件设计    | HDL / IP    | Bitstream / XSA | 设计 FPGA 硬件系统 |
| **Vitis**          | 软件开发    | XSA 平台      | 可执行文件 (ELF)     | 编写并运行应用程序    |
| **Vitis HLS**      | 算法级硬件设计 | C/C++       | IP (RTL)        | 把算法转为硬件模块    |
| **Model Composer** | 模型级硬件设计 | Simulink 模型 | IP / HDL        | 图形化 FPGA 设计  |
| **DocNav**         | 文档浏览    | -           | -               | 查看官方技术资料     |

---

## 二、 Xilinx（AMD）的器件库介绍

### 2.1 成熟工艺：7系列（28nm）

7系列是Xilinx在28nm节点推出的统一架构FPGA，采用台积电HKMG工艺，相比前代45nm/40nm器件，功耗降低50%，性价比大幅提升。全系列共享统一的设计工具（Vivado），可无缝迁移。

**子系列（从低到高）：**

| 系列 | 定位 | 逻辑单元（LC） | 典型应用 |
|------|------|----------------|----------|
| **Spartan-7** | 成本优化 | 6K - 102K | I/O扩展、传感器桥接、马达控制 |
| **Artix-7** | 性能/功耗平衡 | 16K - 215K | 软件无线电（SDR）、医疗成像、航空电子 |
| **Kintex-7** | 高性能/性价比 | 65K - 478K | LTE基带、广播摄像机、工业视觉 |
| **Virtex-7** | 最高性能 | 285K - 1,955K | 400G OTN、ASIC原型验证、大规模仿真 |

**代表性技术——堆叠硅互联（SSI，Stacked Silicon Interconnect）：**
为解决单芯片良率和面积限制，Virtex-7高端型号（如V2000T）将多片FPGA die通过无源硅中介层（Interposer）互联，提供上万路由走线，实现“虚拟单片”体验。

---

### 2.2 先进工艺：UltraScale / UltraScale+ 架构（20nm/16nm）

UltraScale是7系列之后的新一代架构，核心改进是重新设计的CLB和路由结构，大幅提升设计收敛速度和资源利用率。

#### 2.2.1 UltraScale（20nm）**
- 定位：从中端到高端的纯FPGA
- 子系列：Kintex UltraScale、Virtex UltraScale
- 特点：
  - 第二代SSI技术（支持更多die互联）
  - 增强型DSP48E2 Slice（支持27x18乘法器和96位累加）
  - 首次引入功耗优化布线算法

#### 2.2.2 UltraScale+（16nm，台积电FinFET）**
- 定位：UltraScale的工艺增强版，覆盖从FPGA到异构SoC
- 纯FPGA子系列：
  - **Kintex UltraScale+**：高性价比，适合100G网络、视频处理
  - **Virtex UltraScale+**：旗舰FPGA，支持HBM集成、600G+网络、大型ASIC原型
- 关键技术：
  - **HBM（高带宽存储器）集成**：部分Virtex UltraScale+型号直接在封装内集成HBM2，提供最高460 GB/s带宽，大幅简化PCB设计
  - **第三代SSI**：支持有源/无源中介层混合互联

---

### 2.3 集成处理器的异构平台

Xilinx的SoC系列在FPGA架构内硬核集成ARM处理器，实现“软件可编程+硬件可重构”的异构计算。

#### **2.3.1 Zynq-7000（28nm）**
- 架构：双核ARM Cortex-A9（处理系统，PS） + Artix/Kintex级FPGA（可编程逻辑，PL）
- 特点：
  - PS与PL通过AXI高速总线互联（理论带宽超100 Gb/s）
  - 可独立运行Linux或裸机程序，PL作为硬件加速器
- 典型应用：电机控制、ADAS初代方案、工控网关

#### **2.3.2 Zynq UltraScale+ MPSoC（16nm）**
- 架构：四核A53 + 双核R5实时处理 + Mali GPU + 视频编解码器 + FPGA
- 关键特性：
  - **异构多处理**：A53跑Linux/应用，R5跑实时控制/安全任务
  - **功能安全**：支持ISO 26262 ASIL-C/D级设计
  - **功耗管理**：多电源域，可按场景动态切换
- 典型应用：L2+自动驾驶域控、工业实时以太网、嵌入式计算

#### **2.3.3 Zynq UltraScale+ RFSoC（16nm）**
- 架构：在MPSoC基础上，用RF-ADC/RF-DAC硬核替代传统模拟前端
- 关键特性：
  - 直接RF采样（最高5 GSPS），省去外置数据转换器
  - 支持Sub-6GHz和毫米波频段
- 典型应用：5G远端射频单元、相控阵雷达、卫星通信

---

### 2.4 下一代平台：Versal ACAP（7nm及更先进）

Versal是首款自适应计算加速平台（ACAP），采用台积电7nm工艺，架构从“FPGA为主”转变为三引擎异构。

#### 2.4.1 核心架构

| 引擎类型 | 功能 | 代表单元 |
|---------|------|---------|
| **AI引擎** | 大规模向量/DL推理 | VLIW SIMD处理器阵列 |
| **标量引擎** | 应用处理与控制 | ARM A72 + R5F |
| **自适应引擎** | 可编程逻辑 | 传统FPGA资源 + 高级连接 |

#### 2.4.2 主要系列

- **Versal Prime**：通用型，广泛适用于多种应用
- **Versal AI Core**：强化AI引擎数量，面向云端推理、视频智能分析
- **Versal AI Edge**：低功耗AI推理，面向自动驾驶、嵌入式视觉
- **Versal HBM**：集成HBM2e，面向高带宽存储需求

#### 2.4.3 关键特性
- **片上网络（NoC）**：全芯片级高速互联，解决传统FPGA布线瓶颈
- **可编程I/O**：支持PCIe Gen5、CCIX、112G PAM4收发器
- **软件可编程性**：首次明确面向软件和数据科学家，支持高阶综合和框架（Vitis AI）

---

> **附：Xilinx（AMD）器件系列演进简表**
> 
> | 代际 | 工艺节点 | 纯FPGA | 异构SoC | 革命性技术 |
> |------|---------|--------|---------|-----------|
> | 7系列 | 28nm | S/A/K/V-7 | Zynq-7000 | SSI、统一架构 |
> | UltraScale | 20nm | K/V-US | — | 第二代SSI、增强DSP |
> | UltraScale+ | 16nm | K/V-US+ | MPSoC / RFSoC | HBM集成、FinFET |
> | Versal | 7nm | (自适应引擎) | 全系列ACAP | AI引擎、NoC |

---

# Vitis





# Vitis HLS