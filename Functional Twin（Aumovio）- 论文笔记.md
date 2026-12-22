<!-- source: 数据闭环/分布式HIL_SIL/SIL/VECU/devCON/Functional Twin（Aumovio）- 论文笔记.md -->

← [[Home]] · [[分类 · 数据闭环]]

---

---
tags: [vECU, SIL, 板级仿真, DVCon, L3L4, FunctionalTwin, Continental]
source: "Functional Twin: A Framework for Reusability of Virtual Realtime Systems, Aumovio (Continental), 2025-06, 22p"
pdf: "Functional-Twin-A-Framework-for-Reusability-ofVirtual-Realtime-Systems（L3_L4的混合架构）.pdf"
created: 2026-11-19
---

# Functional Twin（Aumovio / Continental）论文笔记

**作者**：Sacha Loitz / Torsten Hermann / Martin Hruschka（@aumovio.com），2025-06，22 页幻灯片
**产品化**：Virtual ECU Peripheral Creator —— Part of Continental's virtual SDV Composer
**标准锚点**：ProSTEP iViP《Smart Systems Engineering: Standardization of V-ECUs》(2020) 的 L0–L4 分级

## 一句话定位

**板级胶水层**：应用软件原样跑在 L3/L4 仿真器里、plant 模型原样跑，中间用一块"以引脚为唯一接口、以线束描述为语义、以 DAG 数据流定序、零时序为默认"的虚拟 PCB 把两边接起来。解决 L3/L4 内部表征不同、但对外都只有引脚这个缝。

## 关键论证：为什么板级外设不需要精确模型（80% 的依据）

1. PCB 外设速度远低于 µC（peripheral is on lower speed than µC）
2. 精确可观测性被通信协议封装隐藏（如 SPI 从设备内部时序对外不可见）
→ 「对嵌入式软件集成测试，通用外设模式即可适用」——L3 和 L4 共用同一套外设模型

## 接口契约

- **引脚三元组**：name / direction / signal type
- **signal type 词表**：逻辑量（LOW / HIGH / **HIGH-Z** 三态）、PWM（占空比）、SPI（消息式，支持菊花链）、Volt/Ampere（浮点模拟量）
- **组合逻辑用信号运算显式表达**：`IN = AND(OUT1, NOT(OUT2))`——电气环路（I²C 开漏线与）被折叠成逻辑门节点，**数字抽象优先**
- **接线要求 DAG**（有向无环图）——组合环路从建模规范上构造性排除
- 全部配置在 **config.json**（外设实例化 + 接线关系）

## 架构分层（与 OtaExecutor 虚表同构）

```
┌─ Virtualization tool adapter layer ── 每个仿真工具写一次的通用层
├─ vPCB wiring layer ────────────────── 接线求值引擎（DAG + 边界变量 + 固定顺序）
├─ Configuration layer ──────────────── config.json
└─ Virtual Peripheral Core ──────────── 每种外设类型一个 C++ 核心（eFuse / AND / OR / 菊花链 / 分压…）
```

"one peripheral core implementation into all virtualization tools"——核心写一次，换工具只换 adapter。
测试工具对接：**FMU/FMI + Vector SIL Kit**。PoC 双端：L4 SystemC（tlm_ft_spi_bus）+ L3 工具，同一外设核心。

## 产品化路线（最有商业启发）

Visio/DrawIO 画 HW 块图 → 自动生成 HW/SW interface json + PCB info json + vPeri info json → **cfg json 自动配置** → 进 Project/CI 的自动化虚拟 ECU。
→ **框架不是卖点，从硬件设计工件到虚拟板的自动生成才是**。竞对不是 VirtMCU/PAVE360，而是 Continental 这条线。

## 开放问题

1. tick 驱动伪同步（SoC tick / plant 步长边界重算）未提及
2. 边界变量录制回放（确定性回归基建）未提及
3. "80%" 无按 bug 类型分桶数据；时序型 bug（看门狗、RTC、阈值中断、中断交错）数据流语义命中率≈0

## 对我们的启示

- 缝选在引脚级是 L3/L4 的最大公约数；"冻结两端、owns the middle" 与 OTA 两层接口纪律同构
- 零延迟 + 固定顺序 = 确定性回放，边界变量天然是全量录制探针
- "速度差 + 协议封装"两条结构性理由可直接进售前话术（与 PAVE360 精度预算、OTA 可恢复错误三段处理拼成完整叙事）
- 我们讲 L3/L4 应显式引用 ProSTEP iViP 分级，避免自造词汇

## 相关笔记

- [[SIL Kit 联邦仿真性能（DVCon 2025）- 论文笔记]] —— Aumovio adapter 层对接的就是 SIL Kit，该文是其调参手册
