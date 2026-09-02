# FPGA开发

# 硬件资源总概

## 一、PS 和 PL 总概

### 1.1 PS（Processing System，处理系统）

**PS 是 SoC FPGA 芯片中集成的“硬核处理器系统”**，通常在芯片出厂时已经固定，用户无法修改其内部结构。

典型组成：

* CPU：ARM Cortex-A9 / A53 / R5 等
* 存储控制器：DDR、OCM
* 外设：UART、ETH、USB、SD、I2C、SPI
* 中断控制器、定时器

> 本质：**一个完整的 MCU / CPU 系统**

---

### 1.2 PL（Programmable Logic，可编程逻辑）

**PL 是 FPGA 的可编程硬件逻辑部分**，由 LUT、FF、BRAM、DSP 等资源组成。

PL 中可以实现：

* Verilog / VHDL 自定义逻辑
* 各类 IP 核（FIFO、DMA、AXI 外设）
* 硬件加速器（DSP / AI / CNN）

> 本质：**可并行运行的硬件电路**

---

### 1.3 PS 与 PL 的核心区别

| 对比维度 | PS               | PL             |
| ---- | ---------------- | -------------- |
| 实现方式 | 硬核（芯片内固定）        | 可编程逻辑          |
| 开发语言 | C / C++ / Python | Verilog / VHDL |
| 执行方式 | 顺序执行             | 并行执行           |
| 延迟   | 高                | 极低             |
| 适合任务 | 控制、调度、系统管理       | 高速计算、实时处理      |

---

### 1.4 典型 SoC FPGA 架构（以 Zynq 为例）

```
┌──────────────┐        ┌─────────────────────┐
│      PS      │  AXI   │         PL          │
│              ├────────►  自定义逻辑 / IP    │
│  ARM CPU     │        │  加速器 / 外设       │
│  DDR / 外设  │        │                     │
└──────────────┘        └─────────────────────┘
```

说明：

* PS 和 PL 通过 **AXI 总线** 互联
* PS 负责系统控制
* PL 负责高速并行处理

---

### 1.5 PS 与 PL 的通信方式

#### 1. AXI-Lite

* 低速
* 用于寄存器配置
* PS → PL 控制

#### 2. AXI-Stream

* 无地址
* 高速数据流
* 常用于视频 / AI

#### 3. AXI-Full / HP

* 大数据传输
* 通常配合 DMA

#### 4. 中断

* PL → PS 事件通知

---

## 二、PL（Programmable Logic，可编程逻辑）部分

### 2.1 PL 的定义与定位

**PL（Programmable Logic）** 是 FPGA 或 SoC FPGA 中的 **可编程硬件逻辑区域**，由大量可配置的硬件资源组成，用户可以通过 **Verilog / VHDL** 描述电路结构，并下载到芯片中运行。

**本质特征**：

* 并行硬件
* 时钟驱动
* 实时响应
* 结构可定制

> PL ≠ 软件执行环境，而是“电路本身”。

---

### 2.2 PL 的资源构成总览（核心框架）

```
PL（Programmable Logic）
├─ 逻辑资源
│   ├─ LUT（Look-Up Table）
│   ├─ FF（Flip-Flop）
│   └─ Carry Chain（进位链）
├─ 存储资源
│   ├─ BRAM（Block RAM）
│   ├─ 分布式 RAM（LUT RAM）
│   └─ UltraRAM（部分高端器件）
├─ 运算资源
│   └─ DSP Slice
├─ 结构与组织资源
│   ├─ CLB / Slice
│   └─ Routing（互连）
├─ 时钟与复位资源
│   ├─ Global Clock Network
│   ├─ PLL / MMCM
│   └─ Clock Enable / Reset
├─ IO 与接口资源
│   ├─ IOB / IO Bank
│   ├─ IDELAY / ODELAY
│   └─ 高速收发器（GT）
└─ 专用硬核 / 专用模块
    ├─ DDR PHY / Controller
    ├─ PCIe / Ethernet Hard IP
    └─ XADC 等
```

---

### 2.3 逻辑资源（PL 的基础）

#### 1. LUT（Look up table 查找表）

**作用**：

* 实现组合逻辑
* 可配置为 ROM / 分布式 RAM / 移位寄存器

**特点**：

* FPGA 的最小组合逻辑单元
* 常见为 6-input LUT

---

#### 2. FF（Flip Flop 触发器）

**作用**：

* 存储状态
* 构成寄存器、流水线

**特点**：

* 与 LUT 紧密耦合
* 决定时序性能

---

#### 3. Carry Chain（进位链）

**作用**：

* 快速实现加法器、计数器、比较器

**意义**：

* 显著降低延迟
* 节省 LUT

---

### 2.4 存储资源

#### 4. BRAM（Block RAM）

**作用**：

* 大容量存储（IMEM / DMEM / FIFO / Cache）

**特点**：

* 固定大小（如 18Kb / 36Kb）
* 支持双端口

---

#### 5. 分布式 RAM（LUT RAM）

**作用**：

* 小容量高速 RAM

**适合场景**：

* FIFO
* 寄存器堆
* Cache Tag

---

#### 6. UltraRAM（部分器件）

**特点**：

* 超大容量
* 面向高端应用（AI / 视频）

---

### 2.5 运算资源

#### 7. DSP Slice

**作用**：

* 乘法
* MAC（乘加）
* 累加

**特点**：

* 高性能
* 低功耗
* AI / DSP 核心资源

---

### 2.6 结构与组织资源

#### 8. CLB（Configurable Logic Block）

**定义**：

* FPGA 中承载 LUT、FF 的物理逻辑单元

**说明**：

* CLB 不是独立资源类别
* 是逻辑资源的组织形式

---

#### 9. Routing（互连资源）

**作用**：

* 连接所有逻辑、存储、DSP 单元

**意义**：

* 决定布局布线是否成功
* 影响时序和可实现性

---

### 2.7 时钟与复位资源（性能关键）

#### 10. Clock Network

* 全局时钟
* 低 skew

#### 11. PLL / MMCM

* 倍频 / 分频
* 相位调整
* 抖动抑制

---

### 2.8 IO 与接口资源

#### 12. IOB（IO Block）

**作用**：

* FPGA 对外接口

**支持**：

* LVCMOS / LVDS
* DDR IO

---

#### 13. 高速收发器（GT）

**作用**：

* SerDes

**应用**：

* PCIe
* SATA
* 高速以太网

---

### 2.9 专用硬核 / 专用模块

**特点**：

* 位于 PL 区域
* 非 LUT 实现
* 性能高、资源占用低

示例：

* DDR 控制器
* PCIe Hard IP
* Ethernet MAC

---

### 2.10 PL 的设计特性总结

| 特性  | 说明        |
| --- | --------- |
| 并行性 | 所有逻辑同时运行  |
| 实时性 | 时钟到即响应    |
| 可定制 | 架构完全由用户决定 |
| 高性能 | 适合加速与实时计算 |

---

## 三、PS（Processing System 处理系统）部分

### 3.1 PS 的定义与定位

**PS（Processing System）** 是 SoC FPGA 芯片中 **预集成的硬核处理系统**，由 CPU、存储控制器和大量片上外设组成。

**核心特点**：

* 硬核实现（出厂固定）
* 运行软件（C / C++ / OS）
* 负责系统控制与管理

> 可以把 PS 看成：
> **“一颗完整的 MCU / 应用处理器，被集成进 FPGA 芯片中”**

---

### 3.2 PS 的资源构成总览（框架）

```
PS（Processing System）
├─ 处理器资源
│   ├─ 应用处理器（APU）
│   └─ 实时处理器（RPU，部分器件）
├─ 存储与存储控制
│   ├─ DDR Controller
│   ├─ OCM（片上存储）
│   ├─ Cache（L1 / L2）
|   └─ SD Controller / QSPI Controller / eMMC Controller 
├─ 片上外设
│   ├─ UART / SPI / I2C
│   ├─ Ethernet / USB / SD /
│   └─ GPIO / CAN
├─ 中断与定时
│   ├─ GIC
│   └─ Timers / Watchdog
├─ 系统与安全资源
│   ├─ BootROM
│   ├─ TrustZone / Secure Boot
│   └─ Reset / Clock Control
├─ PS–PL 接口资源
│   ├─ AXI GP / HP / ACP
│   └─ 中断接口
└─ 电源与时钟管理
    ├─ PLL
    └─ Power Domains
```

---

### 3.3 处理器资源（PS 的核心）

#### 1. 应用处理器（APU）

* ARM Cortex-A 系列（A9 / A53 / A72）
* 支持 MMU
* 可运行 Linux / Android

用途：

* 操作系统
* 网络通信
* 文件系统
* 高层业务逻辑

---

#### 2. 实时处理器（RPU，部分器件）

* ARM Cortex-R5 / R52
* 无 MMU（或轻量）
* 硬实时

用途：

* 实时控制
* 安全监控
* 协处理任务

---

### 3.4 存储与存储控制资源

#### 3. DDR 控制器

* 连接外部 DDR3 / DDR4 / LPDDR
* 高带宽
* 硬核实现

---

#### 4. OCM（On-Chip Memory）

* 片上 SRAM
* 容量较小
* 延迟低

常用于：

* 启动代码
* 关键数据

#### 5. 其它存储控制器

| 名称                 | 在哪        | 性质   |
| ------------------ | --------- | ---- |
| QSPI Controller    | **PS 内部** | 硬核外设 |
| SD/eMMC Controller | **PS 内部** | 硬核外设 |
| NAND Controller    | **PS 内部** | 硬核外设 |
| DDR Controller     | **PS 内部** | 硬核外设 |


---

#### 5. Cache 体系

* L1 Cache（指令 / 数据）
* L2 Cache（共享）

作用：

* 提升 CPU 性能

---

### 3.5 片上外设资源（非常丰富）

#### 6. 通用通信外设

* UART
* SPI
* I2C
* GPIO

---

#### 7. 高级外设

* Ethernet MAC
* USB OTG
* SD / eMMC
* CAN

> PS 外设 ≈ 高性能 MCU + 应用处理器

---

### 3.6 中断与定时资源

#### 8. 中断控制器（GIC）

* 管理 PS 内部中断
* 接收 PL 侧中断

---

#### 9. 定时器 / 看门狗

* System Timer
* Private Timer
* Watchdog

---

### 3.7 系统与安全资源

#### 10. BootROM

* 上电即执行
* 固定在芯片内

功能：

* 选择启动介质
* 加载 FSBL

---

#### 11. 安全机制（部分器件）

* Secure Boot
* TrustZone
* AES / RSA 加密

---

### 3.8 PS–PL 接口资源（协同关键）

#### 12. AXI 接口类型

| 接口      | 方向         | 用途        |
| ------- | ---------- | --------- |
| AXI GP  | PS → PL    | 控制寄存器     |
| AXI HP  | PL → DDR   | 高速数据      |
| AXI ACP | PL ↔ Cache | Cache 一致性 |

---

#### 13. PS–PL 中断

* PL 触发
* PS 响应

---

### 3.9 电源与时钟管理

#### 14. PS PLL / Clock Control

* CPU 时钟
* 外设时钟

#### 15. 电源域管理

* 支持低功耗
* 模块级控制

---

### 3.10 PS 与 PL 的分工总结

| 项目   | PS      | PL      |
| ---- | ------- | ------- |
| 处理方式 | 顺序执行    | 并行执行    |
| 开发方式 | 软件      | 硬件      |
| 典型任务 | 控制 / OS | 加速 / 实时 |

---

## 四、AXI

### 4.1 AXI 是什么？

**AXI（Advanced eXtensible Interface）** 是 ARM 提出的 **AMBA 总线规范之一**，是一种 **高性能、可扩展、面向 SoC 的片上总线协议**。

在 FPGA / SoC FPGA 中：

* **PS 与 PL 通信** 用 AXI
* **CPU ↔ 外设 / 加速器** 用 AXI
* **DMA / DDR / 高速数据通路** 用 AXI

> 一句话：**AXI 是 SoC 里“数据和控制流动的高速公路”**

---

#### AMBA家族总结表
| AMBA 代际 | 规范名称            | 英文全称                             | 中文直译       | 性能级别 | 典型用途                |
| ------- | --------------- | -------------------------------- | ---------- | ---- | ------------------- |
| AMBA 2  | **APB**         | Advanced Peripheral Bus          | 高级外设总线     | 低    | UART / GPIO / Timer |
| AMBA 2  | **AHB**         | Advanced High-performance Bus    | 高级高性能总线    | 中    | MCU 外设 / SRAM       |
| AMBA 3  | **AXI3**        | Advanced eXtensible Interface v3 | 高级可扩展接口 v3 | 高    | 早期 SoC 主干           |
| AMBA 4  | **AXI4**        | Advanced eXtensible Interface v4 | 高级可扩展接口 v4 | 高    | SoC / PS–PL         |
| AMBA 4  | **AXI4-Lite**   | AXI4 Lightweight                 | 轻量 AXI4 接口 | 中低   | 寄存器控制               |
| AMBA 4  | **AXI4-Stream** | AXI4 Streaming Interface         | AXI4 流接口   | 高    | 视频 / CNN / DSP      |
| AMBA 5  | **AXI5**        | Advanced eXtensible Interface v5 | 高级可扩展接口 v5 | 很高   | 新一代 SoC             |
| AMBA 5  | **CHI**         | Coherent Hub Interface           | 一致性枢纽接口    | 极高   | 多核 CPU / Cache      |

---

### 4.2 AXI 在 SoC 中的位置

```
CPU / PS
   │
   │  AXI
   ▼
互连（Interconnect / SmartConnect）
   │
   ├── AXI-Lite 外设（寄存器）
   ├── AXI-Full 加速器 / DMA
   └── AXI-Stream 数据通路
```

AXI 本身 **不是一根线**，而是一套 **通信规则 + 信号集合**。

---

### 4.3 AXI 的设计

#### 1. 设计目标
AXI 解决的问题：

* 高带宽
* 低延迟
* 支持并发
* 适合多主多从

关键设计思想：

* **读写分离**
* **地址与数据分离**
* **多通道并行**

---

#### 2. 五个独立通道

AXI 把一次访问拆成 **5 个独立通道**：

| 通道 | 名称             | 作用  |
| -- | -------------- | --- |
| AW | Write Address  | 写地址 |
| W  | Write Data     | 写数据 |
| B  | Write Response | 写响应 |
| AR | Read Address   | 读地址 |
| R  | Read Data      | 读数据 |

> **读和写完全独立、可并行**

---

#### 3. 握手机制（VALID / READY）

所有 AXI 通道都遵循：

```
VALID = 1  → 主设备数据有效
READY = 1  → 从设备准备好接收
VALID & READY = 1 → 传输完成
```

特点：

* 解耦发送方与接收方
* 支持不同速率模块互联

---

#### 4. AXI 的突发传输（Burst）

AXI 支持 **一次地址，多拍数据**：

* Burst Length
* Burst Type（INCR / FIXED / WRAP）

优势：

* 大幅提高 DDR / DMA 效率

---

### 4.4 AXI 的三大常用类型

#### 1️⃣ AXI4-Full（完整 AXI）

**特点**：

* 支持地址 + 数据
* 支持 Burst
* 高带宽

**应用**：

* DDR
* DMA
* 高速加速器

---

#### 2️⃣ AXI4-Lite（轻量 AXI）

**特点**：

* 无 Burst
* 低资源
* 简单寄存器访问

**应用**：

* 外设寄存器
* 控制接口

---

#### 3️⃣ AXI4-Stream（流接口）

**特点**：

* 无地址
* 连续数据流
* 高吞吐

**常用信号**：

* TVALID
* TREADY
* TDATA
* TLAST

**应用**：

* 视频
* CNN 数据流
* DSP Pipeline

---

### 4.5 AXI 主从设备（Master / Slave）与互联

#### 1. Master / Slave
| 角色     | 含义              |
| ------ | --------------- |
| Master | 发起访问（CPU / DMA） |
| Slave  | 响应访问（外设 / 存储）   |

在 Zynq 中：

* PS CPU：AXI Master
* PL 外设：AXI Slave

---

#### 2. AXI Interconnect（互连）

作用：

* 多 Master ↔ 多 Slave
* 仲裁 / 地址映射 / 数据转发

Xilinx 中常见：

* AXI Interconnect
* SmartConnect

---

### 4.6 AXI 与 PS–PL 的关系（你最关心的）

| 接口       | 方向      | 类型          |
| -------- | ------- | ----------- |
| PS → PL  | AXI GP  | Lite / Full |
| PL → DDR | AXI HP  | Full        |
| Cache 一致 | AXI ACP | Full        |

---

## 五、常见 FPGA 不同层次型号的资源配置

### 5.1 “资源配置层次”分类总概

FPGA 厂商型号众多，在**资源配置呈现明显的层次化规律**，工程上通常按：

* 教学 / 入门级
* 中低端通用型
* 中高端性能型
* 高端 / SoC FPGA

来分类

---

### 5.2 FPGA 资源总览

| 大类     | 典型资源                  |
| ------ | --------------------- |
| 逻辑资源   | LUT、FF、Logic Cell     |
| 存储资源   | BRAM、URAM（部分高端）       |
| 计算资源   | DSP Slice             |
| 时钟资源   | PLL、MMCM、Clock Buffer |
| I/O 资源 | GPIO、LVDS、SerDes      |
| 系统资源   | AXI、NoC、硬核控制器（SoC）    |

---

### 5.3 不同层次 FPGA 资源配置对比表

#### 1️⃣ 教学 / 入门级 FPGA（低端）

| 项目                | 典型配置范围            |
| ----------------- | ----------------- |
| LUT / Logic Cells | 几千 ~ 2 万          |
| FF                | 与 LUT 同量级         |
| BRAM              | 少量（几十 KB ~ 几百 KB） |
| DSP               | 0 ~ 少量（< 40）      |
| PLL               | 1 ~ 2             |
| 高速接口              | ❌                 |
| 典型应用              | 教学、基础实验、软核 MCU    |

示例：

* Xilinx Spartan-6 / Artix-7（小型号）
* Intel Cyclone IV / V（低配）

---

#### 2️⃣ 中低端通用 FPGA（主流工程）

| 项目         | 典型配置范围          |
| ---------- | --------------- |
| LUT        | 2 万 ~ 20 万      |
| FF         | 与 LUT 接近        |
| BRAM       | 几百 KB ~ 数 MB    |
| DSP        | 数十 ~ 数百         |
| PLL / MMCM | 多个              |
| 高速串行       | 少量（6–12 Gbps）   |
| 典型应用       | 工业控制、图像处理、AI 边缘 |

示例：

* Xilinx Artix-7 / Kintex-7（低型号）
* Intel Cyclone 10 / Arria 10（低配）

---

#### 3️⃣ 中高端性能型 FPGA

| 项目        | 典型配置范围        |
| --------- | ------------- |
| LUT       | 20 万 ~ 100 万+ |
| FF        | 与 LUT 同量级     |
| BRAM      | 数 MB ~ 十几 MB  |
| URAM      | ✔（部分）         |
| DSP       | 数百 ~ 数千       |
| 高速 SerDes | 10–28 Gbps    |
| 典型应用      | 通信、雷达、AI 加速   |

示例：

* Xilinx Kintex UltraScale
* Intel Arria 10 / Agilex（低配）

---

#### 4️⃣ 高端 FPGA / SoC FPGA

| 项目        | 典型配置范围         |
| --------- | -------------- |
| LUT       | 数十万 ~ 百万级      |
| FF        | 百万级            |
| BRAM      | 十几 MB          |
| URAM      | ✔ 大量           |
| DSP       | 上千             |
| 硬核 CPU    | ARM Cortex-A/R |
| DDR 控制器   | ✔              |
| 高速 SerDes | 28–112 Gbps    |
| 典型应用      | 数据中心、5G、自动驾驶   |

示例：

* Zynq-7000 / Zynq UltraScale+
* Intel Agilex SoC

---

### 5.4 存储资源随层次的变化规律

| 层次  | 片上存储特征            |
| --- | ----------------- |
| 低端  | 少量 BRAM           |
| 中端  | BRAM 为主           |
| 高端  | BRAM + URAM       |
| SoC | BRAM + URAM + DDR |

---

### 5.5 DSP 资源随层次变化

* 低端：几乎不用 DSP
* 中端：DSP 是性能核心
* 高端：DSP + AI 专用单元

---

### 5.6 总结

逻辑规模看 LUT，性能看 DSP，缓存看 BRAM/URAM，系统复杂度看是否带 PS。

---

# PL资源

## 逻辑
## 一、LUT

## 二、FF

## 存储

## 三、BRAM

## 四、UltraRAM(URAM)

## 五、LUT RAM 

## 四、DSP 

## 运算


## 五、

---

# PS资源




---

# 开发总概
## 一、FPGA开发流程

---

## 二、项目文件结构
### 2.1 Design Source

### 2.2 Constraints

### 2.3 Simulation Source

### 2.4 Utility Source

---

# FPGA开发总概

## 一、FPGA开发流程

### 完整开发步骤（标准设计流程）

```
需求分析 → 模块划分 → RTL编码 → 功能仿真 → 逻辑综合 
→ 布局布线 → 时序仿真 → 生成比特流 → 下载验证
```

### 1. **设计输入（Design Entry）**
- **方式**：硬件描述语言（Verilog/VHDL）、原理图、IP核
- **工具**：Vivado文本编辑器 / Notepad++ / VS Code
- **产出**：`.v` / `.vhd` 设计源文件

### 2. **功能仿真（RTL Simulation）**
- **目的**：验证逻辑功能是否正确（无延时）
- **工具**：Vivado Simulator / ModelSim / Questa
- **测试手段**：编写Testbench（`_tb`文件）
- **查看波形**：确认时序行为符合预期

### 3. **逻辑综合（Synthesis）**
- **作用**：将RTL代码映射为门级网表（与具体器件无关→相关）
- **关键约束**：时钟周期、I/O延迟、false path等
- **综合策略**：面积优化 / 速度优化 / 时序优化
- **输出**：`.edf` / `.dcp` 网表文件

### 4. **布局布线（Place & Route, P&R）**
- **布局**：将逻辑单元放到FPGA内部特定位置
- **布线**：连接各逻辑单元的信号路径
- **物理约束**：管脚分配（`set_property PACKAGE_PIN`）、位置约束（`LOC`）
- **产出**：`.ncd`（布局信息） + `.par`（布线信息）

### 5. **时序仿真与静态时序分析（STA）**
- **时序仿真**：带布线延迟的验证（慢，仅抽检）
- **STA**：全面检查建立时间/保持时间是否违例
- **报告**：`timing_summary`（查看WNS、TNS、WHS等）

### 6. **生成比特流（Bitstream Generation）**
- **文件**：`.bit`（配置FPGA）
- **附加**：`.ltx`（调试探针文件，与ILA配合）

### 7. **下载与硬件调试**
- **方式**：JTAG / QSPI Flash / BPI Flash
- **调试工具**：Vivado Hardware Manager + ILA（集成逻辑分析仪）
- **验证**：板级上电实测

---

## 二、Vivado项目文件结构

### 项目整体目录（典型布局）

```
project_name/
├── project_name.xpr          # Vivado项目文件
├── project_name.srcs/        # 所有源文件根目录
├── project_name.cache/       # 编译缓存（可删，不影响功能）
├── project_name.gen/         # 生成文件（IP、综合、实现）
├── project_name.runs/        # 运行结果（综合、布线、bit）
├── project_name.ip_user_files/  # IP用户文件
├── project_name.sim/         # 仿真相关文件
└── project_name.data/        # 调试/数据文件
```

---

### 2.1 设计文件（Design Sources）

**定义**：功能逻辑的硬件描述代码，用于综合实现。

#### 2.1.1 分类

| 类型 | 说明 | 示例 |
|------|------|------|
| **顶层模块** | 项目顶层，例化所有子模块 | `top.v` |
| **子模块** | 分功能单元 | `uart_tx.v`, `fifo.v` |
| **IP核** | 预设计模块（Xilinx IP Catalog） | `clk_wiz_0.xci`（PLL） |

#### 2.1.2 添加方式（GUI + Tcl）

```tcl
# Tcl命令添加设计源文件
add_files -fileset sources_1 ./rtl/top.v ./rtl/uart.v
set_property file_type Verilog [get_files ./rtl/top.v]
```

#### 2.1.3 文件标记
- **`sources_1`**：综合用设计源
- **`constrs_1`**：约束文件集
- **`sim_1`**：仿真用文件集
- **`utils_1`**：辅助工具文件

---

### 2.2 约束文件（Constraints）

**定义**：指定FPGA物理管脚映射、时序要求和电气特性。

#### 2.2.1 约束类型

| 约束类型 | 用途 | XDC示例 |
|----------|------|---------|
| **管脚约束** | 分配物理引脚 | `set_property PACKAGE_PIN Y18 [get_ports clk]` |
| **电平标准** | 设置I/O电压 | `set_property IOSTANDARD LVCMOS33 [get_ports clk]` |
| **时钟约束** | 定义时钟周期 | `create_clock -period 10.0 [get_ports clk]` |
| **输入延迟** | 外部输入时序 | `set_input_delay -clock clk 2.0 [get_ports data_in]` |
| **输出延迟** | 外部输出时序 | `set_output_delay -clock clk 3.0 [get_ports data_out]` |
| **例外约束** | 忽略特定路径 | `set_false_path -from [get_pins ...]` |

#### 2.2.2 文件命名规范
- 管脚约束：`pin_constraints.xdc`
- 时序约束：`timing_constraints.xdc`
- 调试约束：`debug_constraints.xdc`
- *建议分开管理，可读性强*

#### 2.2.3 Tcl操作约束文件
```tcl
# 添加约束文件到项目
add_files -fileset constrs_1 ./constraints/top.xdc

# 读取/更新约束
read_xdc ./constraints/timing.xdc
```

---

### 2.3 仿真文件（Simulation Sources）

**定义**：用于功能验证的Testbench代码和仿真模型。

#### 2.3.1 仿真文件层次

```
sim_1/
├── testbench/          # 顶层测试平台
│   └── tb_top.v
├── models/             # 行为模型（替代IP）
│   └── model_ram.v
├── waveforms/          # 波形配置
│   └── tb_top.wcfg
└── scripts/            # 仿真脚本（do文件）
    └── simulate.do
```

#### 2.3.2 Testbench基本结构
```verilog
module tb_top();
    // 1. 时钟/复位生成
    reg clk = 0;
    always #5 clk = ~clk;  // 100MHz

    // 2. 模块例化
    top uut (
        .clk(clk),
        .rst(rst),
        .tx(tx)
    );

    // 3. 激励信号
    initial begin
        rst = 1;
        #100 rst = 0;
        #500 $finish;
    end

    // 4. 监测输出（可选）
    initial begin
        $monitor("Time=%t, tx=%b", $time, tx);
    end
endmodule
```

#### 2.3.3 仿真设置
- **仿真时间单位**：`timescale 1ns/1ps`
- **仿真模式**：
  - **行为仿真**（RTL）：综合前，最快
  - **综合后仿真**：验证综合结果
  - **布线后仿真**：带物理延迟，最慢

#### 2.3.4 Tcl仿真命令
```tcl
# 设置仿真库
set_property source_mgmt_mode All [current_project]

# 运行仿真（特定时间）
launch_simulation -simset sim_1 -mode behavioral

# 添加波形信号
add_force {/tb_top/clk} -radix hex
```

---

### 2.4 工具与脚本文件（Utility Sources）

**定义**：非设计必需但辅助开发的工具文件、脚本、调试配置等。

#### 2.4.1 包含内容

| 类别 | 说明 | 示例文件 |
|------|------|----------|
| **调试探针** | ILA/VIO核配置 | `debug_nets.ltx` |
| **脚本文件** | Tcl自动化脚本 | `build.tcl`, `program.tcl` |
| **IP配置** | IP核参数保存 | `*.xci` |
| **内存初始化** | BRAM/ROM初始数据 | `memory.coe`（COE格式） |
| **仿真波形** | 波形保存配置 | `waveform.wcfg` |
| **项目设置** | 工具选项配置 | `project_settings.xml` |

#### 2.4.2 典型用途示例

**1. 调试探针文件（`debug_nets.ltx`）**
- 用于Hardware Manager连接ILA核
- 不参与综合，仅在下载时关联信号

**2. COE文件（内存初始化）**
```
memory_initialization_radix=16;
memory_initialization_vector=
00, 01, 02, 03, 04, 05, 06, 07,
...
```

**3. Tcl自动化脚本（一键综合+实现+下载）**
```tcl
# build.tcl
reset_project
add_files ./rtl
add_files -fileset constrs_1 ./constr/top.xdc
launch_runs synth_1
wait_on_run synth_1
launch_runs impl_1
wait_on_run impl_1
launch_runs bitstream_1
wait_on_run bitstream_1
open_hardware_manager
connect_hw_server
open_hw_target
write_hw_bitstream -hw_device [lindex [get_hw_devices] 0] ./output/top.bit
```

---

## 三、附加实用内容

### 关键文件类型速查表

| 后缀 | 用途 | 所属分类 |
|------|------|----------|
| `.v` / `.vhd` | RTL设计文件 | Design Sources |
| `.xdc` | 约束文件 | Constraints |
| `.tb` / `_tb.v` | Testbench | Simulation Sources |
| `.xci` | IP核配置文件 | Utility / IP |
| `.coe` | 内存初始化数据 | Utility |
| `.dcp` | 综合/实现检查点 | 中间文件（.runs） |
| `.bit` | 比特流配置文件 | 最终输出 |
| `.ltx` | 调试探针文件 | Utility / 调试 |
| `.wcfg` | 波形配置文件 | Utility / 仿真 |
| `.tcl` | Tcl脚本 | Utility / 脚本 |

### ⚠️ 常见错误与解决

| 错误信息 | 可能原因 | 解决方法 |
|----------|----------|----------|
| `[DRC NSTD-1]` | 未设置I/O电平标准 | 在XDC中补充`IOSTANDARD` |
| `[Timing 38-440]` | 建立时间违例 | 降低时钟频率 / 插入流水线 |
| `[Common 17-55]` | 文件路径错误 | 检查`add_files`路径是否相对/绝对 |
| `[IP_Flow 19-315]` | IP核版本不匹配 | 升级IP或重新生成（`upgrade_ip`） |

### 🛠️ 常用Tcl命令速记

```tcl
# 查看所有文件
report_files

# 查看当前约束
report_compile_order -constraints

# 重置运行
reset_run synth_1
reset_run impl_1

# 生成比特流（不重新实现）
launch_runs bitstream_1 -to_step write_bitstream

# 硬件连接
open_hw_manager
connect_hw_server -url localhost:3121
current_hw_device [lindex [get_hw_devices] 0]
refresh_hw_device [lindex [get_hw_devices] 0]
program_hw_devices [lindex [get_hw_devices] 0] -bitfile ./top.bit
```