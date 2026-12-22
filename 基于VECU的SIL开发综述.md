<!-- source: 数据闭环/分布式HIL_SIL/SIL/基于VECU的SIL开发综述.md -->

← [[Home]] · [[分类 · 数据闭环]]

---

仿真软件总结
https://www.shincbm.com/systemc/
vECU总结
https://sc0fvbahuos5.space.minimaxi.com/Detailed_Virtual_ECU_Test_Technical_Analysis.html
网络时间统计工具
[iPerf - The TCP, UDP and SCTP network bandwidth measurement tool](https://iperf.fr/)

离散事件SIL仿真框架（RUST）航天应用
https://github.com/asynchronics/nexosim
rust异步架构
[Tokio](https://github.com/tokio-rs)

iphone虚拟化
https://github.com/Lakr233/vphone-cli

![](attachments-obsidian/img014.png)
整车EE虚拟化策略：1.复杂的L1虚拟化，2中等的L2，3.简单的L3/L4
![](attachments-obsidian/img015.png)
# 虚拟仿真平台

完整SIL平台
https://github.com/Ganesh-gouli/V-DriveTwin-Virtual-ECU-Digital-Twin-ADAS-Software-in-the-Loop-Platform
AWS
https://github.com/awslabs/virtual-engineering-workbench
## Xverse
https://github.com/The-Xverse
https://the-xverse.github.io/xverse-platform/

https://fabro.sh/
https://github.com/jnsagai/s-core_sw_fabric
https://github.com/jnsagai/forge-c
## HELICS
https://github.com/GMLC-TDC/HELICS

## Taktflow-sytem
https://github.com/Taktflow-Systems/taktflow-embedded-production
https://taktflow-systems.com/#portfolio
https://github.com/nhuvaoanh123/taktflow-eclipsesdv-testing

https://github.com/Taktflow-Systems/foxbms-posix
## 商业
### DEP
 充电仿真 silkit
https://devlink.se/products/dep/
https://devlink.se/products/chargelink/
### bertrandt
https://violis.io/en

### Determion
基于AI的虚拟安全验证平台
https://github.com/determion/
# Hypervisor

https://github.com/qualcomm/hexagon-hypervisor
座舱多域融合的背后：Hypervisor 虚拟化隔离与硬件共享技术概述
[[Virtualizing POSIX-Style ECUs for Deterministic SIL Simulation]]

## VirtIO

# Andriod Emulator
RT-RK
https://www.rt-rk.com/accelerating-the-sdv-deploying-modern-sw-concepts-on-state-of-the-art-hw-with-automated-ci-cd-pipelines/
联发科
[AnyLaySys/qemu-gzvm: MediaTek GenieZone Hypervisor for QEMU](https://github.com/AnyLaySys/qemu-gzvm)
https://www.snappautomotive.io/developer-kit
高通
[AnyLaySys/qemu-gunyah: Qualcomm Gunyah Hypervisor for QEMU](https://github.com/AnyLaySys/qemu-gunyah)

meta
在mac os上运行的安卓模拟器
https://github.com/facebookincubator/cuttlefish-wearables
https://github.com/facebookincubator/qemu-wearables

https://github.com/remote-android
https://github.com/nkh-lab/aosp-ncar-manifest
[budtmo/docker-android: Android in docker solution with noVNC supported and video recording](https://github.com/budtmo/docker-android)
https://github.com/budtmo/docker-android
## Remotivelabs
https://github.com/remotivelabs/remotivelabs-android-emulator
https://github.com/remotivelabs/remotivelabs-android-vhal
## Orion-ITI
https://github.com/Orion-ITI
https://github.com/YoussefMostafaMohammed/Common-API-VHAL
## Googel
虚拟机
[google/crosvm: The Chrome OS Virtual Machine Monitor - Mirror of https://chromium.googlesource.com/crosvm/crosvm/](https://github.com/google/crosvm)

https://source.android.com/docs/automotive/sdv/some-ip-integration/deployment?hl=zh-cn
https://github.com/google/aaos-sdv-telemetry-simulator
https://github.com/google-research/android_world
## andriod AI自动化测试
https://github.com/google/artemis

# vECU
https://sc0fvbahuos5.space.minimaxi.com/Detailed_Virtual_ECU_Test_Technical_Analysis.html；
https://www.nuvus.de/
https://www.mirabilisdesign.com/visualsim-for-automotive-system-design/

https://github.com/CEA-LIST/VPSim
RISC-V
https://github.com/gvsoc/gvsoc
https://github.com/eml-eda/messy
https://github.com/PalladioSimulator

 ## 基于vECU的OTA
https://github.com/sakshianwekar/sdv-ota-platform/tree/main
https://github.com/Gaafoor/FOTA-and-Remote-Diagnostics
https://github.com/khoatm98/AUTOSAR_Adaptive_Platform/tree/main

https://pengutronix.de/en/software/rauc.html
https://github.com/barebox/barebox
![](attachments-obsidian/img016.png)
## L4 vECU

波形观测器
https://surfer-project.org/
https://github.com/gtkwave

### PAVE360
https://www.siliconautotech.com/newsroom/siliconauto-adopts-siemens-pave360-to-accelerate-pre-silicon-adas-soc-development-3b3ix
https://blogs.sw.siemens.com/pave360/2025/06/04/siemens-and-arm-work-together-to-build-digital-twin-solutions-for-ai-defined-vehicle/

### 虚拟机Qemu与systemC接口
https://github.com/qualcomm/qbox
https://github.com/snps-virtualprototyping/ocx
https://github.com/fzi-forschungszentrum-informatik/cosim-gen

### Qemu
https://nvdla.org/vp.html
https://virtmcu.com/vs
https://refractsystems.com/

https://github.com/linumiz/qemu-tricore

### SystemC模拟

ocx标准接口
https://github.com/snps-virtualprototyping/ocx

https://github.com/Minres/SystemC-Components
https://github.com/machineware-gmbh/vcml
https://github.com/nbosb/avp64_sw_zephyr/tree/360789397dba4cf6707d96e72812c29616e69042
https://github.com/ics-jku/GUI-VP_Kit

### DBT动态二进制翻译
DBT 这一整族（TCG / tlib / Unicorn）的速度天花板差不多，因为它们共享同一个翻译内核思想；它们的共同上限是**指令精确、非周期精确**。所以如果哪天客户要周期级结论，换哪个 DBT 实现都没用——那不是实现问题，是路线问题，得换到时序 ISS、SystemC TLM 或 RTL 仿真上去
![](attachments-obsidian/img017.png)

#### Miners
https://github.com/Minres/DBT-RISE-Core
https://www.minres.com/developer-resources/
https://github.com/Minres/RISCV-VP

#### QMENU TCG
https://github.com/qualcomm/qbox

https://github.com/YoussefMostafaMohammed/QuantumLog

### 其他
https://github.com/chipsalliance/caliptra-mcu-sw
https://github.com/renode/renode

## L3/L4的关系

1. L3是**编译成主机的二进制**，L4**编译成目标的二进制**
2. L3 是 "Production BSW + **目标编译**"，需要执行引擎；而 "要不要 ISS（Instruction-set simulators）" 本质上是 "**目标编译** vs **宿主编译**" 的路线选择。

| 实现路线           | 代码形态                          | 需要 ISS？            | 代表                                |
| -------------- | ----------------------------- | ------------------ | --------------------------------- |
| **目标编译 + ISS** | 交叉编译的真实 BSW/OS 二进制，由 ISS 执行指令 | **需要**             | VLAB 的 L3、DBT-RISE、ocx-qemu-arm   |
| **宿主编译**       | 把 ECU 软件重新编译到 PC 原生执行         | 不需要（但代码不是 "目标二进制"） | Silver 这类软件级 SiL、dSPACE 的部分 V-ECU |

3. 同一份虚拟外设模型，L3 和 L4 都能复用
- 现状：虚拟 ECU 测试大多从 **L3 起步**，且常退化成 "纯网络测试"（vECU 沦为总线上的流量发生器），无法验证应用 / 系统功能 —— 因为没有完整的 ECU 外设模型。
- 无法获取完整ECU源代码。
- 痛点：商用方案（Synopsys Silver、VLAB Works、Vector vVirtualTarget 等）的 MCAL 抽象**厂商绑定**、I/O 控制要专门开发、不适合更高保真仿真；而一台中等 ECU 约有 **60 个外设、20 个类别**，逐层逐工具重复建模不现实.
- 商业虚拟化工具**开箱即用只支持 "虚拟芯片（vµC）+ 通信接口"**（CAN / 以太网 / LIN），外设侧要么没有、要么厂商绑定。
![](attachments-obsidian/img018.png)
## L4A/L4B

| 维度          | **L4 V-ECU（Target binary）** | **L4-- V-ECU（Simplified binary）**               |
| ----------- | --------------------------- | ----------------------------------------------- |
| 软件栈         | 完整真实交付物，原样跑最终目标二进制          | **简化软件栈**                                       |
| 编译 / 仿真方式   | 目标编译，寄存器接口对接硬件              | 混合：部分**主机编译**（驱动 API 仿真）+ 部分**目标编译**（寄存器接口对接硬件） |
| 能测什么        | 最终交付的完整软件                   | 用目标编译器 + 二进制库 + 真实 OS 交付物，可测**应用、BSW、中间件**      |
| 与真实 ECU 接近度 | 最接近（图上最靠右）                  | 略远（图上在 L4 左下方一点）                                |
| 用例广度        | 更高                          | 略低                                              |
| 速度          | 最慢（作为基线）                    | 较快                                              |
![](attachments-obsidian/img019.png)

## VIRTIO
https://github.com/Bosch-SW/linux-fdvio

## Simics
https://github.com/intel/device-modeling-language

https://github.com/nakane1chome?tab=repositories
 vecu log工具
https://github.com/nakane1chome/cpp-vcd-tracer