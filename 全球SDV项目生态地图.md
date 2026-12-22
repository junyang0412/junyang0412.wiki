<!-- source: SDV平台/全球SDV项目生态地图.md -->

← [[Home]] · [[分类 · SDV平台]]

---

---
title: 全球 SDV 项目生态地图
created: 2026-11-30
tags:
  - SDV
  - 全球生态
  - 售前素材
  - 标准演进
  - vECU
source: 公开项目页面、GitHub、论文与本地 PDF 资料调研
related: "[[SDV平台软件综述]]"
---

# 全球 SDV 项目生态地图

> 一句话结论：全球在**标准协调 → 硬件抽象 → AI 原生工程 → 持续安全认证 → 仿真验证 → 商业平台**六条线同步推进——欧洲以 Eclipse SDV / EU 项目群为主轴，日本走 Open SDV Initiative + JASPAR Yoriito 两条互补的 Vehicle API 路线，韩国（LG / Hyundai Mobis / Astemo / 国民大学）以 AIDV、容器运行时与**编排三件套（Pullpiri 空间 / Timpani 时间 / Kuksa 数据）**快速切入，Tier 1（Schaeffler / TRATON）把 S-CORE 往"系统级可靠性 / 容错"推进，AWS 等云厂商从工程环境层补位。对自研 vECU 售前而言，这些项目既是对标对象，也是"对齐全球标准演进"的话语体系来源。
>
> 商业平台层提示：Vector（CANoe/CANape 供应商）与 Determion 等传统工具/工程厂商正把既有工具链存量入口向 AI-native 工程平台**上探**，与 AI4SDV 的开放平台路线争夺同一层——这是售前必须准备的差异化议题。
>
> 阅读提示：本笔记正文按"欧洲为主轴 + 其他区域对照"组织。

## 1. 全景一览

| 项目 | 周期 | 资助 / 协调 | 定位层级 | 核心命题 | 官方地址 |
|---|---|---|---|---|---|
| **CSA FEDERATE** | 2023–2026 | EU / CSA | 标准协调 | SDV 构建块（BB）提案与协调平台 | [项目页](https://www.oulu.fi/en/projects/federate-software-defined-vehicle-support-and-coordination-project) · [BB 仓库](https://github.com/CSA-FEDERATE/Proposed-BuildingBlocks) |
| **Eclipse S-CORE 1.0** | 2024-12→2026-12-15 发布 | Eclipse Foundation（厂商中立） | 标准协调 / 软件底座 | 开放 SDV 软件核心（Safe Open Vehicle Core），C++/Rust，8 轮 exida 审计，从原型走向工业化 | [S-CORE](https://eclipse.dev/score/) · [1.0 里程碑博客](https://eclipsesdv.org/blogs/two-continents-one-community-celebrating-eclipse-s-core-1-0-in-munich-and-seoul/) |
| **Eclipse S-CORE Verified** | 2026 新设，随 1.0 启动 | Eclipse Foundation（Eclipse Automotive） | 标准协调 / 兼容性 | S-CORE 发行版的开放兼容程序：同 API / 同行为 / 可追溯 / 可自跑 / 随版本 / 厂商中立，**reproducible evidence 而非营销宣称**（非认证、非安全评估） | [Sunnyvale 讲义 P19](https://eclipsesdv.org/wp-content/uploads/2026/09/Sara-202611-SunnyvaleMeetup-US-SGallian.pdf) |
| **Eclipse SDV-LVL / Digital Vehicle Maturity Framework** | 2023 起 → 2027 CES 发布白皮书 | Eclipse Foundation / Omdia / SAE ITC | 标准协调 / 成熟度分级 | 数字车成熟度 **L0–L7**（Fixed→Connected→Updatable→Upgradable→Software Platform→Ecosystem→Intelligent→Federated）；Omdia 调查 **80% 关键能力未部署**、64% 呼吁统一 taxonomy | [项目页](https://projects.eclipse.org/projects/automotive.sdv-lvl) |
| **Eclipse Automotive API Framework** | 开发中 | Eclipse Foundation | 标准协调 / 应用层 API | 标准化应用 API 让车辆功能与中间件 / OS 解耦（应用不变、只换生成的 glue code）；面向 **ASIL B（甚至 D）** 的 C++ 接口；量产需集成 S-CORE 或 Vector Adaptive MICROSAR，Open Vehicle API **仅演示** | [标准化文档](https://eclipse-autoapiframework.github.io/autoapiframework/main/doc/standardization/standardization.html) · [Function Adapter](https://eclipse-autoapiframework.github.io/autoapiframework/main/doc/meta_model/meta_model_function_adapter.html) |
| **HAL4SDV** | 2024–2027 | EU / Horizon | 硬件抽象 | 面向欧洲 SDV 的硬件抽象层（HAL），破解供应商锁定；**落地载体之一 = Eclipse Open Vehicle API**（Grant 101139789 资助其开发） | [项目页](https://www.oulu.fi/en/projects/hal4sdv-hardware-abstraction-layer-for-european-software-defined-vehicle-approach) · [ GitLab](https://gitlab.lrz.de/hal4sdv/sensor-integration) |
| **Eclipse Open Vehicle API（VAPI）** | 2025-10 建仓 → 预研中，**无发布日期** | Eclipse Foundation；Chips JU + HAL4SDV(101139789) + Shift2SDV(101194245) 资助 | 标准协调 / 车辆抽象框架（演示向） | C++ / Apache-2.0 车辆抽象框架（信号 + 事件驱动）；README 自述 **pre-investigation**，ROADMAP 明言 no planned release date，M1 才做 ASIL B/QM 分离、M2 才重构三组件；**非量产对标** | [仓库](https://github.com/eclipse-openvehicle-api/openvehicle-api) · [文档](https://eclipse.dev/openvehicle-api/) |
| **Eclipse Hephaestus** | 2026 收归 WG 管理，MVP1 2027-03 | Eclipse Foundation / ZF 主导 | 工具链 / 工程基础设施 | 统一 SDV 项目非差异化工具链（Build / Dev Container / 代码质量 / SBOM），overlay 架构支持部分采用；一码三构建 Cargo / Bazel / CMake；路线含 SIL、Dark Factory | [仓库](https://github.com/eclipse-hephaestus) |
| **AWS Virtual Engineering Workbench（VEW）** | 已上线 | AWS（Apache-2.0，awslabs） | 仿真验证 / 云开发环境 | 自助式可复现工程工作台：hub/spoke 架构、Cedar 策略、MCP gateway；**ramp-up −95% / 效率 +30%**；一键拉起 S-CORE Workbench（7 组件 + lockfile + SBOM） | [仓库](https://github.com/awslabs/virtual-engineering-workbench) |
| **SSAM**（韩国） | 2026-05 开源 | Hyundai Mobis（Apache-2.0，Rust） | 运行时 / 容器 | 资源受限嵌入式环境的容器运行时：静态配置 + dm-verity 持续完整性 + 单文件签名包 | [仓库](https://github.com/mobis-oss/ssam) |
| **Eclipse Pullpiri** | 持续开发（Eclipse Incubating） | Eclipse SDV / LG Electronics 主导（Apache-2.0，Rust+TS） | 运行时 / 空间编排 | 车端服务编排框架（Spacial Orchestration）：按车辆状态/环境/策略激活场景、决定 App 部署到哪个 SoC / 云并分配资源；Manifest 兼容 Kubernetes / BlueChi；不含底层容器生命周期（交 BlueChi / systemd） | [项目页](https://projects.eclipse.org/projects/automotive.pullpiri) · [仓库](https://github.com/eclipse-pullpiri/pullpiri) |
| **Eclipse Timpani** | 提案 2026-02 → Incubating，v1.0 2027 | Eclipse SDV / LG Electronics（Apache-2.0；C→Rust） | 运行时 / 时间编排 | Pullpiri 的实时调度子模块（Temporal Orchestration）：TTA 时间触发 + 4 层分级调度 + eBPF 观测，保证顺序 App 端到端 deadline 与跨 ECU 确定性；deadline miss 时反馈 Pullpiri 重新编排 | [提案](https://eclipsesdv.org/?p=7358/) · [项目页](https://projects.eclipse.org/node/35298) |
| **Eclipse Kuksa** | Incubating，0.6.1（2026-04） | Eclipse SDV（Apache-2.0 / EPL-2.0，Rust） | 运行时 / 车辆数据层 | COVESA VSS 的车端数据编排层：Kuksa Databroker（gRPC，<4MB）统一信号树，Provider 承接 CAN / SOME-IP → 上层 App；"write once, run anywhere" 的车辆数据底座 | [项目页](https://projects.eclipse.org/projects/automotive.kuksa) · [Databroker](https://github.com/eclipse-kuksa/kuksa-databroker) |
| **Eclipse SDV Blueprints / Scenario Workload** | 2026 发布 | Eclipse SDV（可复现参考实现） | 仿真验证 / 集成演示 | 把 Pullpiri + Kuksa + Timpani 组合成可复现 Blueprint：NUC Master/Guest + Arduino（Joystick / Rotary / LED / Buzzer）演示场景编排、资源隔离与时间触发调度对比 | [Blueprints 文档](https://sdv-blueprints.eclipse.dev/docs/scenario-orchestration/resource-isolation/multi_node/nuc_master) |
| **Schaeffler（舍弗勒）容错研究** | 后续研究项目计划 | Schaeffler（Tier 1） | 运行时 / 系统可靠性 | 面向 S-Core 的可靠性架构贡献：整体容错（容器备份关键任务 Fail-Operational）+ 架构评估（质量目标驱动的系统属性分析）；前期研究 HyFAR 用 Hypervisor + SOME/IP 心跳做异构容错 | 讲义截图（Eclipse SDV 2026 Community Days） |
| **Fifty Shades of SDV（编排蓝图）** | 2025-11 建仓，Eclipse SDV 2026 演讲配套 | nacidai（社区，非 Eclipse 官方项目） | 仿真验证 / 编排落地蓝图 | 三层递进可运行蓝图：L1 车端 Ankaios 本地编排 → L2 Symphony 单车 OTA → L3 Symphony Campaigns 车队级金丝雀 OTA；编排生态"分工"：Symphony 元编排 / Muto·Pullpiri 状态管理 / Ankaios·BlueChi 执行引擎 | [仓库](https://github.com/nacidai/ocx-fiftyshades) |
| **Eclipse Symphony** | 2024-01 建仓，持续活跃（push 2026-12） | Eclipse Foundation；Microsoft 发起并捐赠（Go / MIT，52 stars） | 运行时 / 元编排（云端控制面） | 服务编排引擎：技术无关工作流 API，编排多边缘智能服务；原生跑 K8s 也支持单二进制 standalone；兼容 Dapr / MQTT / ONNX / OpenTelemetry / Helm；device registry / update / solution deployment 均可替换——即 Fifty Shades 里的 meta-orchestrator | [仓库](https://github.com/eclipse-symphony/symphony) |
| **Microsoft Adaptive Apps** | 2026-04 建仓（Rust / MIT，7 stars） | Microsoft（非 SDV 项目，云边可移植性参照） | 方法论 / 能力契约（跨层参照） | "Build once, adapt everywhere"：把应用意图/编程模型与环境实现分离，面向 capability contract 而非具体栈；Radius 应用模型 + Dapr sidecar + 6 档 capability portfolio + AI 重构工具。**与车端 Automotive API Framework 同哲学**（应用稳定、平台胶水可换） | [仓库](https://github.com/microsoft/adaptive-apps) |
| **AEP · Agentic Engineering Practices** | 2026-12 新开（写作中，3 stars） | kix-s（社区开放书，非 SDV 项目） | 方法论 / AI 原生工程 | 开放书：AI 时代软件工程、意图与知识产权、Agentic System Reliability、规范驱动开发、上下文工程、Agent 编排/互操作/治理护栏、意图驱动计算——与 useblocks "intent is the new source code" 一脉相承 | [仓库](https://github.com/kix-s/aep) |
| **Shift2SDV** | 2025–2028 | EU | 工程方法 | 未来汽车工程，AI-native SE 与整车开发流程 | [项目页](https://www.oulu.fi/en/projects/shift2sdv-engineering-vehicle-future) |
| **AI4SDV** | 2026-09→2029-08 | Chips JU（Grant 101329675）/ AVL List | AI 工程平台 | 90+ AI 辅助方法与工具，开放可扩展平台，7 个用例 TRL 6–7 | [官网](https://www.ai4sdv.eu/) · [HLRS](https://www.hlrs.de/projects/detail/ai4sdv) |
| **MOD2SDV** | 2026-10→2029-09 | BMWE（德国）/ TrustMotion | 持续安全认证 | 基于 Eclipse S-CORE 的模块化、增量式、持续安全论证 | [FAU](https://sys.cs.fau.de/en?p=10937) · [Siegen](https://www.uni-siegen.de/en/node/14588) · [ABSInt](http://www.absint.de/projects.htm) |
| **SmartCorners** | 2024-01→2026-12 | Horizon Europe（CL5-2023-D5-01-01）/ AVL DiTest | 整车架构与 DT | 轮端角模块（SCS）、AI 模型驱动控制、数字孪生设计方法 | [官网](https://smartcorners.eu/) |
| **docMate** | — | MBTI（奔驰技术）内部 | 需求 / 知识工程 | Brownfield Sphinx-Needs 项目升级为知识中心工程平台 | [MBTI](https://www.mercedes-benz-techinnovation.com/en/) · 无独立公开站 |
| **Oulu M3S** | 持续 | University of Oulu | 学术研究枢纽 | Human-centric AI-native SE，覆盖需求/测试/治理全链 | [研究组页](https://www.oulu.fi/en/research-groups/software-engineering-research-group-m3s) |
| **Determi.AIDE / CORE / FLOW** | 商业化中 | Determion GmbH（亚琛） | 商业平台层 | AI 原生 V 模型工程 + 开源确定性执行 / DDS 底座 | [官网](https://determion.com/solutions) |
| **Vector FLOW** | 已上线（未公布启动日期） | Vector Informatik（VP: Dr. Marcus Eggenberger） | 商业平台层 | 云端工程与运营一体化平台，"Big Loop" 打通车队数据与工程回流，合规内建、支持 1,000 个 Agent | [官网](https://www.vector.com/en/business-unit/vector-flow/) · [交互演示](https://flow.vector.cloud/flow-showcase/) |
| **Confµgami** | 2026-11-17 开源 | Vector Group（Apache-2.0） | 商业平台层 | 配置/定义编辑工具链（`cfu`），编辑器/CLI/CI/Agent 共用一个引擎；**MCP Server 让 Agent 在定义约束内写配置** | [仓库](https://github.com/vectorgrp/confugami) · [手册](https://help.vector.com/confugami/user-manual/index.html) |
| **AXUMO** | 已上线（未公布启动日期） | Vector Informatik | 商业平台层 | Vector 软件平台：Sensor→HPC→Cloud 端到端底座；Code-First / AI as a Principle / 标准化 API / 模块化 | [官网](https://www.vector.com/en/business-unit/software-platform/) · [生态](https://www.vector.com/en/business-unit/intelligent-ecosystem/) |
| **CyberLLM** | 2026– | TUM / arXiv:2608.06651 | 网络安全 Agent | 确定性优先 + LLM 精化 + 守卫执行的汽车网络安全多 Agent 框架 | [论文](https://arxiv.org/abs/2608.06651) · [代码](https://github.com/Jeddou10/CyberLLM) |

> 对照路线（非欧洲）：日本 **Open SDV Initiative**（名古屋大学高田广章，2024/6 宣布、2024/10 启动，约 60 家企业，每半年发布规范）：[Open SDV API 仕様 202609β](../documents/SDV平台/Open%20SDV%20API仕様-202609β.pdf)（778 页）、[车窗控制实现例](../documents/SDV平台/ウィンドウ制御実装例-260327.pdf)（66 页）、[中心主页](https://www.nces.i.nagoya-u.ac.jp/osdvi/index.html)。标准化对接 [JASPAR Yoriito Vehicle API](https://github.com/yoriito/vehicle-api)、COVESA VSS/VISS、中国 CAAM-SDV。两条日本路线互补：**OSDVI 是 top-down**（从第三方服务用例反推所需 Vehicle API：能力 / 调用条件 / 调停 / 访问控制 / 精度更新率）；**JASPAR Yoriito 是 bottom-up**（从车辆信号与 E/E 平台出发，让上层软件在换 OEM / 换平台时不变）——见下方 2.1 的官方对照说明。

## 2. 分层解读

### 2.1 标准协调层
- **FEDERATE**：CSA 主导的 SDV 支撑与协调项目，是构建块（Building Block）提案机制的运行平台。CyberLLM 的多 Agent 汽车安全 BB 即通过 [Issue #128](https://github.com/CSA-FEDERATE/Proposed-BuildingBlocks/issues/128) 提交，标签 BB-SC-TC / BB-CEST，功能簇 Security，2026-10 以 completed 关闭并转 PR。
- **Eclipse S-CORE**：开放的欧洲 SDV 软件架构底座，是 MOD2SDV 的公共基础；HAL4SDV 的抽象接口与之衔接。
- **Open SDV Initiative（日本对照）**：目标是把 Open SDV API 提案给 JASPAR、COVESA。核心方法为「车辆构成记述 + 服务型 API + 高抽象度」，配合事件队列、后胜原则调停、锁机制与风险控制。另有 PoC 模拟器和服务体验仿真环境 MESH。

#### 日本两条 API 路线的官方对照：Yoriito（JASPAR）vs OSDVI
依据 [Introducing Yoriito: Architecture, Roadmap and Collaboration](https://eclipsesdv.org/wp-content/uploads/2026/09/Introducing-Yoriito-Architecture-Roadmap-and-Collaboration.pdf)（JASPAR API WG 议长 Kazuo Tsubouchi，2026-12-02 Seoul）：JASPAR 成立于 2004、206 家企业成员（+44 集团 / +14 高校），7 个 WG、100+ 工程师（35 家企业）参与 API WG。
- **Yoriito 事实**：2026-04 开源、v0.2.0（2026-10），Apache-2.0，**1,000+ API / 37 万行成员贡献代码**，每半年发布。四层架构：**Access API**（高层域操作，under consideration）→ **Signal API**（低层异步 Get/Set/Subscribe，C++，18 域）→ **Kura**（Rust 实现的 VISS v3 server，gRPC + Inspect/Define 扩展）→ **PAL**（OEM/ECU 各自实现的 swap-in point，吸收 CAN/SOME-IP/DDS 差异）。数据流：App→Signal API→Kura→PAL→Vehicle，变更沿 PAL→Kura→Signal API→App 回调回传。质量看板公开（部分仓库 SCA/SBOM 仍为 open item）。COVESA 与 JASPAR 2025-12 签 MoU、2026-03 成立 Joint Group。
- **与 OSDVI 的官方对照**（讲义 P29–30）：
  - **Yoriito = bottom-up**："如何在不同 OEM / 车型 / E/E 平台上提供稳定的通用 Vehicle API？"——复用 COVESA VSS 统一信号，Kura + PAL 吸收车辆差异。
  - **OSDVI = top-down**："车辆应提供什么才能支撑新服务？"——从服务用例反推 API 需求，强调能力、使用条件、调停、访问控制、精度 / 更新率。
  - 两者是**互补而非竞争**：互相引用结果避免重复造 API、规范能对齐就对齐、OSDVI 的用例与需求输入 JASPAR。
- **售前可用**：接口一致性测试要覆盖两侧——服务语义（OSDVI 的调停 / 锁 / 精度约束）与信号抽象（Yoriito 的 VSS 映射 / PAL swap-in），正好对应自研 vECU 在 CAN 上验证 Open SDV 序列号 / 风险回执的能力。

#### 为何开源与 "code first" 在 AI 时代仍然重要
依据 Eclipse Foundation SDV 项目总监 Sara Gallian 2026-10-19 博客 [When code is no longer the scarce thing](https://eclipsesdv.org/blogs/when-code-is-no-longer-the-scarce-thing-open-source-and-code-first-in-the-age-of-ai-driven-code-proliferation/)：

- **Code first 的演进链**：2022 年 Eclipse SDV 以"贡献可运行软件而非规格文档"起步 → Building Blocks → **Eclipse SDV Blueprints**（成组连贯组件）→ **Eclipse S-CORE**（Safe Open Vehicle Core，功能安全 + 高性能 ECU 端到端平台）。FEDERATE 高层会议多次把 S-CORE 举为"code first 在汽车业确实可行"的证明。AI 让代码变便宜是真的，但"代码从来不是目的"——它只是入口与催化剂。
- **AI Agent 无法替代的三件事**：
  1. **安全是过程，不是输出** —— 写代码只占小部分；需求追溯、V&V、证据文档、评审与审计轨迹才是价值主体。AI 能加速局部，但不能成为外部方信任结果的理由。对应新设的 Eclipse Functional Safety Committee 与 [Functional Safety Process](https://www.eclipse.org/projects/effsp/)。
  2. **治理是信任的前提，不是代码的副产品** —— 宽松许可证必要但不充分；厂商中立治理（[SDV WG Charter](https://www.eclipse.org/org/working-groups/sdv/charter/)）让竞争者在非差异化软件上协作且无人独占路线图。这是结构性属性，AI 写不出"被认可的治理"，也契合欧洲技术主权议程。
  3. **社区对齐意图** —— AI 能写代码、起草需求、辅助安全文档，但无法建立竞争者间信任与"什么才重要"的共识。印度首次 SDV meetup（2026-05 班加罗尔）、Hackathon Chapter Four（2026-10-06~08 腓特烈港）都是"并肩构建"的结果，一个 PR 做不到。
- **反讽**：能写可信代码的 LLM 很大程度上训练于开源代码；若"代码免费"的假设让组织停止投资开源，公地不再刷新，Agent 最终会变差而非更强。
- **售前可用**：客户问"AI 都能生成代码，为何还要标准/平台"时，用"安全是过程 / 治理是信任前提 / 社区对齐意图"三层回应，比单纯讲技术规格更有说服力。

#### Eclipse S-CORE 1.0 里程碑（2026-12）
依据 [Two continents, one community: Celebrating Eclipse S-CORE 1.0 in Munich and Seoul](https://eclipsesdv.org/blogs/two-continents-one-community-celebrating-eclipse-s-core-1-0-in-munich-and-seoul/)（2026-12-09）：慕尼黑 Community Days（12-02~03，Accenture 主办，75 现场 + 35 在线）与首尔韩国 Meetup（LG Electronics 主办，130 现场 + 40 在线）直播连线；口号 **"Open by Choice, Safe by Design"**，24 个月协作开发。
- **1.0 事实**：预计 **2026-12-15 发布**，C++ / Rust 双语言，从原型走向工业化（"repo to road"）。**8 轮 exida 外部审计**（对照 ISO 26262 适用部分）+ 更严格的 release gates，公开审计报告随 1.0 发布。OpenSOVD 集成进 1.0（Gateway / Server / Classic Diagnostic Adapter，CDA+server 累计 470+ PR、30 贡献者）；实测 RT-RK 混合关键性仪表盘跑 Linux + QNX，QM 与 ASIL B 分区。
- **量产路径（Markus Rettstatt / MBTI 主题演讲）**："Eat your own dog food"——先集成自己贡献的模块；迁移走 **"controlled coexistence"（遗留技术与 S-CORE 组件受控共存）+ 清晰架构边界**，不指望一夜替换；通过 API / 插件 / 适配器保留差异化、避免整组件 fork。数字主权需要开放核心 + 有竞争力商业生态：特定硬件/OS 的支持发行版、资格认证包、安全响应、**10–15 年维护承诺**。
- **SDV → AIDV（LG 副总裁 DK Jung）**：LG 把生产验证的 SOME/IP 实现贡献给 S-CORE（吞吐 **2×**、延迟 **−50%**）；提议社区共建 AI 车辆编排的通用协议/流程/结构（标准化非差异化基础设施，而非 AI 本身），2027 计划提供 AI foundation model。
- **X-as-Code 工作流（Michael Wolf / MBTI）**：呼应"稀缺的是 intent"——S-CORE / OpenSOVD 已用 **Sphinx-Needs** 元模型连接干系人需求→特性/组件需求→实现→测试（连开发过程本身）；**人审批需求 → Agent 在边界内执行 → 人评估证据并批准结果**。点名 AI4SDV 与 MOD2SDV 为协作入口。
- **可引用金句**：TRATON "Our goal is not to create a new kingdom. Our world is an ecosystem."；Markus Schu "The journey is our destination… it's only a waypoint."

#### TRATON ONE OS：S-CORE 的商用车量产评估（2026-11）
依据 [2026-11 Eclipse SDV Meetup Sunnyvale 讲义](https://eclipsesdv.org/wp-content/uploads/2026/09/2026-11-Eclipse-SDV-Meetup-Sunnyvale-TRATON-ONE-OS-and-Eclipse-Projects.pdf)（TRATON Group R&D，Janakiram Sistla，2026-11-05，12 页）：把上一节的 S-CORE 1.0 社区里程碑落到**商用车量产评估清单**——TRATON 正是 1.0 博客里 "Our world is an ecosystem" 金句的来源。
- **商用车为何改变 SDV 方程**：车队经济性决定软件需求（停机有成本、分阶段更新与安全回滚需适配车队排期）；车辆寿命长于软件周期（安全支持 / 硬件兼容需贯穿多年）；每次任务都增加配置（动力总成 + bodybuilder 设备要求模块化与稳定接口）；价值延伸到车外（车辆数据接入调度 / 维护 / 充电）。成功度量是**更多生产小时 + 更低每公里成本**，而非单车功能数。
- **TOOS 架构**：中央计算上整合自研 / 伙伴 / 开源软件；**TOOS API 统一覆盖实时 / 面向服务 / 云三类负载**，执行方式按功能适配；支持全系统 / 部分 / 单应用更新 + 配置变更。工具链 **Everything as code + GitLab + Bazel + MIL / SIL / HIL + Developer portal + AI enablement**。
- **四软件栈共存**（Zonal 架构，HPC 连接 energy / chassis / cab / propulsion 四区）：Adaptive AUTOSAR on QNX（ASIL B）｜Android 信息娱乐（QM）｜Eclipse SDV on Linux 容器（QM，量产导入准备中）｜Eclipse SDV safety stack（ASIL B PoC，基础 OS 未定）。Eclipse SDV 栈以青色标出，成熟度分层。
- **TOOS API 三层（swap the plug, keep the function）**：**Core**（车辆与平台功能）→ **Inner API**（语言级绑定 `ara::com` / `S-CORE API`）→ **Outer API**（线上 SOME/IP、DDS、gRPC、Zenoh；数据格式 COVESA VSS / Protobuf）。原则："Open APIs at the edges, freedom to swap the implementation underneath – and never at the cost of a start of production."
- **12 个 Eclipse 项目雷达**（评估快照，非量产承诺）：**Very high**（Linux QM 容器骨干）uProtocol / Kuksa / Ankaios——通信 / 车辆数据 / 编排；**High**（随 ASIL B PoC 成熟）S-CORE / OpenSOVD / Symphony——安全中间件 / 诊断 / 边缘到云编排；**Exploring** Velocitas / Open Vehicle API / Connected Services Platform 等。分层映射：云侧 Symphony / CSP；车辆数据与应用 API 层 Kuksa / Velocitas / Open Vehicle API；Inner API 层 S-CORE API + `ara::com`；Outer API 层 uProtocol + SOME/IP / Zenoh / DDS / gRPC；平台功能层 S-CORE + OpenSOVD；编排层 Ankaios + BlueChi；OS 层 Linux（含 Red Hat In-Vehicle OS, QM）与 QNX（ASIL B）。
- **对 S-CORE 1.0 的五项商用车诉求**：稳定版本化 API；可复用安全与安保工作产品（支撑 ASIL B 论证）；长期支持（SOP 后 maintenance / hyper care）；多变体模块化（四品牌一套系统、compose and dispose，不做单体）；商用车用例（uptime / OpenSOVD 诊断 / 车队运营）。评估走 hands-on PoC / pilot：QM 与 ASIL B 属性、Linux + QNX on HPC、单功能到全变体性能、SOP 成熟度与维护故事；参与方式是 PoC + Inner Source / OSPO + 回馈卡车领域知识。
- **六条经验**：开源是构建原则而非副项目 → 先定模块化与 everything as code 再选工具 → 设计决策可追溯 → 路线图绑定每个 SOP → 按组件选型（自研 / 供应商 / 开源）且保留集成能力 → 安全需要证据 → **Ownership beyond launch**。收尾口号 **"Share the foundation, compete on what's on top"**（中间件 / 编排 / 诊断 / 车辆数据共建一次，规格变成可运行代码，把商用车需求带进 Eclipse SDV）。
- **售前对照**：TRATON 的"四软件栈 + 按组件选型 + 底层可替换"与 S-CORE 的 controlled coexistence 完全同构；其 **MIL / SIL / HIL + everything as code** 工具链与自研 vECU 的仿真验证定位直接呼应，"uptime / 长生命周期 / 多品牌变体"议题也贴合国内商用车客户语境。

#### Eclipse S-CORE Verified：兼容性证据程序（2026 新设）
依据 Sara Gallian Sunnyvale 讲义 P19 / Munich opening P10：任何声称基于 S-CORE 的发行版都跑一套**开放、随版本演进的测试套件**，产出"可复现证据而非营销宣称"。六项检查：**Same APIs**（公开 API 对齐上游基线）｜**Same behaviour**（覆盖组件的运行时行为对齐参考实现）｜**Traceable**（交付组件回溯到上游 commit / release tag）｜**Run it yourself**（发行商 / OEM / 集成商 / 学术界都能跑，结果可比）｜**Versioned with S-CORE**（每个 S-CORE 发布对应一个套件版本，从 v1.0 起）｜**Vendor-neutral**（Eclipse Foundation 治理，无单一公司控制裁决）。
- **重要边界**：明确声明"Not a certification or safety assessment – but a compatibility check"——与 S-CORE "We deliver evidence, you qualify"（Markus Schu 讲义）是同一分工逻辑：Eclipse 侧提供可复现证据，责任与认证在采用方。
- **售前可用**：客户问"如何证明你的 vECU / 发行版真的兼容 S-CORE"时，可引用这套"同 API / 同行为 / 可追溯 / 可自跑"的四条判据作为接口一致性验证的话术骨架。

#### Eclipse SDV-LVL / Digital Vehicle Maturity Framework：成熟度分级（2027 CES 发布）
依据 Omdia / Eclipse SDV-LVL 讲义（Maite Bezerra、Martin Schleicher，2026-11）：从"SDV Levels"演进而来，2025 移入 Eclipse Foundation，2026 联合 SAE ITC 扩展为厂商中立的 **Digital Vehicle Maturity Framework**，采用**年度修订**而非多年冻结（64% 受访者要求 6–18 个月内出规范）。
- **L0–L7 分级**：L0 Fixed-Function（出厂固件固定）｜L1 Connected（无线数据与服务）｜L2 Updatable（部分域远程更新）｜L3 Upgradable（整车升级 / 新功能）｜L4 Software Platform（OEM 服务平台解耦应用与硬件）｜L5 Ecosystem Platform（OEM 治理下的第三方生态）｜L6 Intelligent（预判并编排体验）｜L7 Federated（与外部生态自主协作）。注：L5 可因外部依赖过高而 bypass。
- **行业现状数据**（Omdia n=559 / n=641）：**80% 最关键的 SDV 能力尚未部署**（部署仍集中在基础 OTA）；**64% 认为需要标准化 taxonomy**、67%  post-deployment safety、65% AD 软件与 OTA；59% 要求机构整合、55% 寻求中立协调者；规模化障碍已从"技术可行性"转向**组织惯性与集成复杂度**（legacy 为增长最快障碍，+5pt YoY）。
- **售前可用**：用 L0–L7 帮客户定位当前层级与下一阶段投入；自研 vECU 的仿真验证能力主要支撑 **L2→L4**（更新 / 升级 / 软件平台）与 L6 的验证环节，且"80% 关键能力未部署"是提醒客户仍有预算空间的实证。

#### Eclipse Automotive API Framework：应用层 API 标准化与 Function Adapter
依据 [Standardized Application API](https://eclipse-autoapiframework.github.io/autoapiframework/main/doc/standardization/standardization.html) 与 [Function Adapter](https://eclipse-autoapiframework.github.io/autoapiframework/main/doc/meta_model/meta_model_function_adapter.html) 官方文档：这是继 Yoriito（信号层）、Open SDV / OSDVI（服务层）之后的**第三个 API 标准化层次——应用层**，解决车辆功能代码与中间件 / OS 紧耦合的问题。
- **核心命题**："With a standardized application API, application code remains stable. **Only the generated middleware glue code changes per platform.**"——车辆功能保持不变（**re-certifiable**），平台特定的安全机制由**生成器**可靠处理。测试期可跑在 Eclipse Open Vehicle API 上，量产切目标中间件时应用逻辑不动。
- **安全目标**：面向 **ASIL B（甚至 ASIL D）** 的 C++ 应用接口，强调确定性行为、稳健错误传播、严格内存安全（对齐 ISO 26262）；涵盖 safe state transitions、fault containment boundaries、端到端通信完整性、安全关键服务的标准化诊断报告。正寻找伙伴验证安全机制，尤其 portable service definitions / API safety extensions / cross-platform execution models，与 COVESA 对齐。
- **量产路径（重要定位澄清）**：目标必须集成 **S-CORE 或 Vector Adaptive MICROSAR** 才算 production-ready；**Eclipse Open Vehicle API 仅用于演示，不量产**——修正了把它当量产候选的潜在误读（TRATON 雷达中也仅列 Exploring 档）。
  - **VAPI 成熟度佐证**（[仓库](https://github.com/eclipse-openvehicle-api/openvehicle-api) / [ROADMAP](https://github.com/eclipse-openvehicle-api/openvehicle-api/blob/main/ROADMAP.md)）：README 自述 "pre-investigation status"，ROADMAP 明言 "under active development and **does not yet have a planned release date**"；**M1 才引入 ASIL B / QM 分离实例、M2 才重构为三组件**（现在仍要求构建整个代码库），两里程碑完成后才准备首次公开发布。仓库 2025-10 建仓、最后 push 2026-08、**5 stars / 3 forks / 2 贡献者（含 1 bot）/ 0 open issues**。由 **Chips JU + HAL4SDV(101139789) + Shift2SDV(101194245)** 资助——即 HAL4SDV / Shift2SDV 抽象层成果的开源载体，但不构成量产对标。
  - 文档站另列 Simulation / Testing / **FMU**、ISO 26262 Compliance and process enhancements、自动代码生成（`sdv_idl_compiler` / `sdv_packager`）等章节，可持续跟踪其是否兑现为发布能力。
- **Function Adapter（FA）**：桥接车辆功能与中间件的标准化包装层，把 meta model + YAML 抽象规格转成"无论底层中间件是什么都维持既定契约"的可执行实现。五个要点：**Middleware Abstraction**（同一逻辑跑不同 runtime）｜**Static API Contract**（从 meta model 派生的稳定契约，保证接口 / 数据类型 / **调度行为 / 安全语义**一致）｜**Safety and Integrity**｜**Portability**｜**⚠️ Not a Full AUTOSAR Application**——不替代 AUTOSAR Application，只聚焦可移植功能逻辑与信号访问；中间件集成、生命周期、诊断、持久化、安全、部署仍归外围 runtime。
- **信号保护的分层设计**：**完整 E2E 保护由中间件层负责**；应用 ↔ 中间件是本地通信、风险较低，因此用**基于互补信号（complementary signal）的轻量监督**代替完整 E2E，降低性能开销。与 Open SDV 车窗实现例（风险判定在 ECU 侧、序列号 + 回执）形成对照——两者都在**分层边界上重新分配安全责任**，只是切的位置不同（Auto API 切在应用/中间件之间，Open SDV 切在 Vehicle Computer/ECU 之间）。
- **自动代码生成的价值论证**（售前好用）：① 减少人为错误（typo / 错误 API 用法 / 漏掉安全检查）；② 强制安全模式（range checks、timing & deadline monitoring hooks、memory-access restrictions、ASIL exception/path handling）；③ 可追溯与 ISO 26262 合规（需求→设计→代码自动追踪、可复现构建、形式上验证的生成规则）；④ 中间件变化时只更新生成器一次、重新生成所有应用；⑤ 结构可预测 → 静态分析 / 单测 / 工具支持更友好。
- **售前可用**：回应客户"你们是不是要替换现有 AUTOSAR / 中间件"时，可直接引用 "Not a Full AUTOSAR Application" 与"生成器承载安全责任、应用可重新认证"——与 S-CORE 受控共存同姿态；我们的机会在于**验证生成代码的一致性 / 安全契约符合性**。
- **跨领域同构参照：Microsoft Adaptive Apps**（[仓库](https://github.com/microsoft/adaptive-apps)，2026-04 建仓，Rust / MIT，非 SDV 项目）：口号 "Build once, adapt everywhere"，把**应用的意图 / 编程模型**与**环境特定实现**分离，应用面向 capability contract 而非具体基础设施栈；四层 = Radius（平台无关应用模型）+ Dapr（sidecar 编程模型）+ capability portfolios（6 档 min/core/ent × AI）+ AI 重构工具。它与 Auto API Framework 是**同一哲学的两个领域实例**——车端"应用稳定、只换生成的中间件胶水" vs 云边"意图稳定、只换环境 recipe"。可作售前话术的旁证：接口/契约与平台实现解耦是跨行业共识，不是某家的特例。

### 2.2 硬件抽象与运行时层
- **HAL4SDV**：解决"同一应用跨异构硬件"的抽象问题，与自研 vECU 的 QEMU / SOME-IP 虚拟化底座直接对标；和 Determi.CORE（确定性执行）+ Determi.FLOW（轻量 DDS）处在同一架构层。
- **SSAM**（**韩国厂商 Hyundai Mobis / 现代摩比斯**，2026-05 开源，Apache-2.0，Rust）：面向汽车等资源受限嵌入式环境的容器运行时方案，解决"常规 OCI 容器在控制器上性能不足、不满足汽车要求"的问题——快速启动 + **持续运行时完整性校验**。仓库 https://github.com/mobis-oss/ssam
  - 三条设计取舍：**Static configuration**（容器配置在构建时固定并签名，运行时不变）、**Continuous runtime integrity**（Linux **dm-verity** 每次读取校验文件系统块）、**Single-file package**（单一签名可安装单元）。牺牲常规 OCI 灵活性，换启动速度与完整性。
  - 组件：`ssamd`（守护进程：包管理 + 运行时配置 + 执行）、`ssam-wrap`（打包，支持 Docker/OCI 镜像转换）、`ssam`（CLI，经 **gRPC** 通信）；容器以 systemd 服务经 `crun` 运行，符合 OCI Runtime 标准；RSA 2048 签名；资源隔离用 OCI + ext4 project quota；安全加固 seccomp / AppArmor。内核依赖 dm-verity / container / erofs。
  - **关联**：呼应 S-CORE 1.0 里程碑里 LG 的 SDV→AIDV 议题（Tier-1 用自家开源项目回应车端 AI 执行底座）；dm-verity + 签名包 + 静态配置与 CyberLLM / MOD2SDV 的"确定性守卫 + 持续安全"同构。**售前对照**：轻量容器（SSAM）vs 全系统虚拟化（自研 vECU 的 QEMU / Android emulator）——两条技术路线的取舍点。
#### Eclipse SDV 运行时三件套：空间编排（Pullpiri）+ 时间编排（Timpani）+ 数据层（Kuksa）
依据 Eclipse SDV 讲义截图《Orchestration for SDVs》《System Architecture》（Eclipse Foundation 2024，Blueprint Demo 页 14）及官方项目页核实：SDV 的编排被明确拆成**两个正交维度**——**Spatial（Where / 在哪跑）**与 **Temporal（When / 何时跑、是否确定性）**，再加一层统一车辆数据底座。

- **为什么拆两维**：讲义原话——要满足 SDV 的 safety-critical 行为、实时保证、持续更新、fail-operational，"orchestration must be addressed across two technical dimensions: Spatial and Temporal"。
- **Eclipse Pullpiri（空间编排，LG Electronics 主导，Eclipse Incubating，Apache-2.0）**：车端服务编排框架（in-vehicle service orchestrator）。**Deployment**：App 可部署到 SoC1 / SoC2 / Cloud；**Resource Allocation**：分配 CPU / Mem / Net。按车辆状态 / 环境 / 连接设备 / 服务需求激活预定义场景与策略、决定服务切换时刻（start / stop / restart / switching），场景文本定义支持发布后 UX 更新。Manifest 兼容 Kubernetes 与车端 BlueChi；**明确 Out-of-scope**：容器生命周期（launch/stop/delete）、registry 拉取、非容器服务——交给 general container runtime / systemd。
- **Eclipse Timpani（时间编排，LG Electronics，Pullpiri 的实时子模块）**：讲义副标题 "When / Req. for Determinism"——**Execution Time**（顺序 App 端到端 deadline，如倒车告警：测距→计算→发声必须在窗内完成）+ **Dependency**（App1→App2→App3 依赖链）。技术上基于 TTA 时间触发调度（静态 schedule table）、Linux SCHED_FIFO/RR + PREEMPT_RT、**eBPF 非侵入观测**（wakeup latency / execution stats）、Timpani-O（全局桥）+ Timpani-N（节点执行）、gRPC + 声明式 YAML；规划 4 层分级调度（L1 RT Critical ~ L4 Best Effort）与 mixed-criticality。**deadline miss 时反馈 Pullpiri 改部署 / 调资源 / 终止低优先级 App**——两维编排形成闭环。项目定位是填补"开源 + 安全级实时"空白（Apex.OS / TTTech 商业方案贵、ROS2 无 safety 保证）；Creation Review 2026-04-15，v0.5.0 计划 2026-10、v1.0 2027（含 QNX porting 与 NPU/GPU AI 调度）。
- **Eclipse Kuksa（数据层，Eclipse Incubating）**：实现 **COVESA VSS** 的车端数据编排层，核心是 **Kuksa Databroker**（Rust，gRPC，**<4MB** 静态编译，0.6.1 / 2026-04）——把碎片化底层信号（CAN / SOME-IP）翻成统一 VSS 信号树，App 用 gRPC get/set/subscribe；"write once, run anywhere"。被 Red Hat 车规 OS、AGL 采用。
- **可复现 Demo（Eclipse SDV Blueprints / Scenario Workload）**：讲义里的 System Architecture 图即 Blueprint 的多节点演示——**SoC#1 (Master)**：Pullpiri Master（Container）+ Kuksa Databroker + serial-kuksa bridge（Control Serial→Kuksa Client、Scenario Sender），接 Arduino Joystick / Rotary / LED；**SoC#2 (Guest)**：Pullpiri Agent（Binary，经 gRPC 收 "Create and Start Container Option 1 or 2"）+ kuksa-serial bridge（Kuksa Client→Control Serial→`/dev/arduino_buzzer`），Option1 低频蜂鸣 / Option2 高频蜂鸣。控制流：Rotary→Scenario Sender→(`curl`)→Pullpiri Master→(`gRPC`/LAN)→Agent 远端启容器；数据流：Databroker `get/set Value` 贯通两 SoC。Blueprint 还用"CPU 负载升高时普通 sleep(0.5s) 失准、Timpani 调度仍保持 0.5s 周期"直观对比两种调度的确定性差异。
- **售前对照**：这三件套正是自研 vECU 售前的"同层话题"——**编排（部署/资源）→ 数据（VSS 抽象）→ 确定性调度（deadline）**三段都可虚拟验证。可引用讲义金句："编排管正常时怎么放、怎么排，容错管坏了怎么接管"，与下方 Schaeffler 的容错研究拼成完整运行时可靠性图景；demo 的"旋钮触发场景 + CPU 负载注入 + 时序对比"思路可直接映射到 SIL 场景注入。

#### Schaeffler（舍弗勒）面向 S-CORE 的可靠性 / 容错架构贡献
依据 Eclipse SDV 2026 Community Days 讲义截图（Closing Summary、Fail-Operational based on Containers、Multi-ECU Fault Tolerance、HyFAR 前期研究）：Schaeffler 作为 Tier 1，把 S-CORE 生态的关注点从"功能安全认证"扩展到"系统级可靠性验证"。
- **核心论点**："Reliability is a system property, which needs to be addressed at the architectural level."；**S-CORE 只是技术架构的一部分**，服务于可靠性目标而非全部。计划两项架构贡献：**Holistic Fault Tolerance Approach** + **Architecture Evaluation to Examine System Properties**（用质量目标驱动 + 高级分析在架构阶段评估系统属性，讲义金句："With the quality-objective-driven approach and advanced analyses, we can bring forward modern middleware development"）。
- **Fail-Operational（基于容器）**：State 1 默认态 ECU A 跑关键任务、S-CORE ECU 的 ROM 里存"Container with Backup of critical Task"+ 配置；State 2 故障态（`Fault in ECU A`）在 S-CORE ECU 上**新建容器、加载备份并启动**接管。流程三步：备份以容器镜像预存 → 接管时按配置建新容器 → 加载备份启动。**关注指标：Take over time（接管时间）与 real-time readiness（实时就绪性）**。可行性研究比对 **S-CORE only vs S-CORE + AR-Classic?**——又一条"受控共存"证据。
- **Multi-ECU 容错**：ECU A 执行关键功能（如 Battery Thermal Management），ECU B 在 ROM 存备份；ECU A 故障后 ECU B 激活备份接管，使关键任务对 ECU A 故障容错。
- **HyFAR 前期研究（Hypervisor-based Fault Tolerance for Heterogeneous Real-time Systems）**：**ECU A**=µP + Linux + AUTOSAR Adaptive；**ECU B**=µP + AUTOSAR Classic（备份 A 的关键功能）；**ZCU**=AUTOSAR Classic 网关经 **SOME/IP** 控执行器。接管 4 步：① ECU B 用 SOME/IP 周期心跳监测 ECU A → ② 心跳丢失即判故障，令网关丢弃故障 A 的报文并转 **Fail-Silent** → ③ ECU B 启动已存本地的关键功能备份 → ④ 备份连接 ZCU 维持功能。Hypervisor 实现对比 **Type 1（裸机）vs Type 2（托管于 GPOS）**，备份以虚拟机形式存于 SOA-ECU（µP with MMU），接管时建 VM 加载 SIG 软件 + AUTOSAR Classic OS；对照无 MMU 的 SIG-ECU（µC）。
- **售前对照**：Schaeffler 把容错落到**可测量 KPI**——心跳丢失注入 → 测接管时间 / 实时就绪性，正是自研 vECU + SIL/HIL 的强项；容器镜像备份与 SSAM（Hyundai Mobis 容器运行时）形成技术呼应；"S-CORE only vs + AR-Classic"与 TRATON 四软件栈共存同构。可并入话术："从部署、时序到故障接管，全链路可在虚拟环境验证。"

#### Fifty Shades of SDV：编排生态的落地蓝图（Eclipse SDV 2026 演讲配套代码）
依据仓库 [nacidai/ocx-fiftyshades](https://github.com/nacidai/ocx-fiftyshades)（2025-11 建仓，TypeScript，1 star，社区项目非 Eclipse 官方）及 docs/abstract.md、architecture-levels.md、scenario.md 核实。核心命题："编排生态不是碎片化，而是一组分工互补的工具——缺的是地图和食谱（Blueprint）"。
- **Execution Gap**：引 McKinsey——单车 1.5 亿行代码、开发周期 >40 个月；OEM 能构想 SDV 架构却卡在系统协调。解法是 **Blueprint-Driven Strategy**：完整、架构化、可复现的集成范例，让 OEM 能部署、测试、扩展。
- **编排生态分层（与 Pullpiri/Timpani 互补）**：
  - **Meta-orchestrator = Symphony**：云侧统一控制面，Provider 模型抽象异构，自身不执行工作负载，委派给车端 provider。**独立项目佐证**：[Eclipse Symphony](https://github.com/eclipse-symphony/symphony)（2024-01 建仓，**Microsoft 发起并捐赠给 Eclipse**，Go / MIT，52 stars / 41 forks，push 2026-12 仍活跃）——服务编排引擎，技术无关工作流 API；原生跑 K8s，也支持**单二进制 standalone**（车端/边缘无 K8s 场景关键）；兼容 Dapr / MQTT / ONNX / OpenTelemetry / Helm；device registry / device update / solution deployment 均可被自定义实现替换，与"provider 抽象异构"一致。
  - **State managers = Muto / Pullpiri**：领域状态逻辑，把高层车辆语境翻译成激活逻辑（Muto 管 ROS 自主驾驶图，Pullpiri 管系统服务）。
  - **Execution engines = Ankaios / BlueChi**：Ankaios 管 HPC 上的容器化工件；BlueChi 管 systemd 服务，适合安全关键、非容器的确定性功能。
- **三层递进蓝图**：**L1 车端本地编排**（Ankaios + Podman，静态 manifest，5 分钟，无远程/无 OTA）→ **L2 单车远程 OTA**（Symphony 云端 + 车端 agent，Solution/Instance/Target 模型，版本与回滚，10 分钟）→ **L3 车队级 OTA**（Symphony Campaigns + Catalogs，fleet selector、canary 金丝雀发布 + 健康校验 HTTP gate + 失败回滚、并行推送，15 分钟）。
- **混合临界 OTA 蓝图**：Symphony 同时协调 Ankaios 容器与 BlueChi 确定性服务；canary 场景含 HPC 更新 + ECU 固件刷写（`ecu-updater` 作为 Symphony provider，`engine-firmware` 刷到 powertrain ECU）；监控用 Mosquitto(MQTT) → Telegraf → InfluxDB → Grafana。
- **售前对照**：这是"编排落地的可执行证据"——把前面 Pullpiri/Timpani/Kuksa 的抽象能力拼成从单车到车队、含灰度与回滚的完整生命周期。对 vECU 售前：**部署 / 灰度 / 回滚 / 可观测**这条链正是 SIL/HIL 虚拟验证要覆盖的运行时生命周期；可主张"在虚拟环境里先跑通编排与 OTA 策略，再上车"。注意它是社区 blueprint（非 Eclipse 官方项目、规模小），引用时定位为"落地范例"而非"标准"。

- 相关开源：[Eclipse SDV](https://github.com/eclipse-sdv/blueprints)、[polimi-aos-lab/timecrush-poc](https://github.com/polimi-aos-lab/timecrush-poc)。

### 2.3 AI 原生工程与需求追溯层
- **AEP · Agentic Engineering Practices**（[仓库](https://github.com/kix-s/aep)，2026-12 新开、写作中的社区开放书，非 SDV 项目）：系统整理 AI 时代软件工程实践——意图与知识产权、Agentic System Reliability、规范驱动开发（Specification-Driven Development）、上下文工程（Context Engineering）、Agent 编排 / 互操作 / 治理护栏 / 可靠性 / 评测验证、意图驱动计算与自适应架构。与 useblocks "intent is the new source code, intent is the new type system" 一脉相承，可作为"What is AI-native engineering"的方法论索引库；对售前的意义在于提供话术框架（意图层、证据、验证），而非可落地工具。
- **AI4SDV**：55 家机构 / 12 国、8 个工作包。WP1 需求与架构、WP2 方法论（生成式/Agentic/Predictive AI + 形式化方法 + 反幻觉与人反馈）、WP3 实现、WP4 编排与工具链集成（强调为安全关键软件提供"可信证据"）、WP5 七用例验证、WP6 开源生态、WP7 标准化。
- **docMate**（MBTI）：Brownfield Sphinx-Needs 项目不停工升级到知识中心工程平台；AI4SDV 与 MOD2SDV 将基于并扩展该方法。背景是 useblocks 的 X-as-Code / intent layer 路线（需求、代码、测试同仓 Git 版本化）。
- **Determi.AIDE**：AI 原生工程层 + 确定性后端图结构追溯（需求→代码行/测试）；CORE/FLOW 为预认证开源底座；ISO 26262 / MISRA / ReqIF，人工在环。
- **Oulu M3S**：学术侧枢纽，六大方向（AI-native 生命周期、SE 中的 AI Agent、自演进系统、需求/测试/质量、安全安保 V&V 治理、人机协作问责）。

### 2.4 持续安全认证层
- **MOD2SDV**：22 家伙伴（奔驰、BMW、CARIAD、TTTech、Elektrobit、Infineon、Schaeffler 等），TrustMotion 协调。核心是 **Continuous Safety Assurance**：运行数据 + 数字孪生 + 基于仿真的验证 + 模型化安全论证 + 分布式数据身份，实现安全关键模块在全生命周期（含运行阶段）持续认证。ABSInt 贡献 StackAnalyzer / TimeWeaver / Astrée 对 S-CORE 的支持。

### 2.5 仿真验证与整车架构层
- **SmartCorners**：11 伙伴 / 5 国，轮端角模块（in-wheel powertrain）+ 预测性 AI 控制 + 全局热管理。量化目标：0°C 续航 **+20%**、整车成本 **−5%**、开发时间 **−30%**。五项产出含 `DT Methodology of User-centred EV design`。M12 完成概念仿真验证、M18 控制策略可用——仿真前置的范例。
- **CyberLLM**：47 个标注漏洞 + 2 干净对照的 ECU 语料；确定性 Fast 配置检出 34%（精确率 100%），加 LLM 精化 + completeness critic 后覆盖约 70%（recall 0.70、F1 0.83）。架构要点：确定性发现优先合并、HMAC 签名跨会话记忆、escalate-only、Security Guard 四项上下文检查、MCP 风格工具注册表、dry-run 默认。
- **AWS Virtual Engineering Workbench（VEW）**（[Virtual Engineering Workbench 讲义](https://eclipsesdv.org/wp-content/uploads/2026/09/Virtual-Engineering-Workbench.pdf)，awslabs，Apache-2.0）：自助式可复现工程工作台，10 家客户 5,000+ 用户，早期数据 **ramp-up −95% / 效率 +30%**。
  - 架构：**hub/spoke**——hub 账号只放"一个定义"（tools / targets / environments 版本化），spoke 账号按团队 / 项目 / supplier 即时拉起、用完即弃；Cedar 策略做每次 API 调用的授权，DEV/QA/PROD 发布阶段 + 强制组件；**MCP gateway** 让 coding agent / agent fleet 从目录里申请工具与目标。
  - **S-CORE 一键 Workbench**：七个可组合组件（ScoreDcvDesktop / ScoreVsCode / ScoreBazelToolchain / ScoreQemuVirtualTarget / ScoreContainerRuntime / ScoreSbomTooling / ScoreWorkspace）；Bazel 8.8.2 + `known_good.json` 固定所有 module repo + `--lockfile_mode=error` 拒绝漂移；不可变镜像带 content hash。产出 `product_sbom` 与 `build_tools_sbom`——后者是 **tool-qualification 输入，不只是依赖清单**。
  - **售前对照**：与 Remote HIL Farm 的云端虚拟仿真平台是同一类基础设施的不同切入点；"环境即产品、版本化可复现、SBOM 即证据"可直接用于自研 vECU 的交付论证。
- **Eclipse Hephaestus**（[ZF 讲义](https://eclipsesdv.org/wp-content/uploads/2026/09/7.-Gunther-Bauer_20261202-Hephaestus_OpenSOVD_ZF.pdf)，ZF 主导，2026-07 收归 WG 管理）：统一 Eclipse SDV 各项目"各自工具链"的非差异化层——S-CORE 用 Bazel、Leda 用 Yocto/BitBake、Blueprints 每仓一套，导致无法集成。四层：**Build & Dependency Management**（Bazel 起步，抽象到 CMake/Cargo/Python）｜Environment Management & Tool Installation｜Task Runner & Automation｜Development Environment & Enablement，**每层 AI-enabled**。Overlay 架构允许**部分采用**（partial adoption is a first-class use case）。
  - **MVP1**（2027-03）：Dev Container + 代码质量 + SBOM，三试点 OpenSOVD Core 完成 / Auto API Framework 部分 / Open Vehicle API 未开始；`rules_bdeg` 让 CMake 项目消费 Bazel 管理的 C++ 库，OpenSOVD 实现 **Cargo / Bazel / CMake 一码三构建**、同一套质量门。路线 Step3 SIL、Step4 Dark Factory / Agentic Engineering Flow。
  - **售前对照**：Hephaestus 的"SIL + Dark Factory" footsteps 与自研 vECU 的自动化回归方向一致；ZF 把同一流水线 SBOM / 质量报告用作产品网络安全与发布证据，是"验证即证据"的落地样板。

### 2.6 商业平台层
- **Vector FLOW**（Vector Informatik）：定位 The Engineering & Operations Platform，云端贯穿"想法 → 验证发布 → 车队 → 回流"的 **Big Loop**。核心表述："teams and **1,000 agents**，every workflow compliant by design"；痛点判断——拖慢发布的不是开发时间，而是穿越异构工具丛林的路径（接口断裂、数据漂移）。
  - 六大价值：Idea→Fleet 持续集成/验证/部署（每次变更 release-ready）；车队事故/漏洞/现场数据回流工程；**Compliance by Design**（每步确定性、自动化、自带证据，合规后台运行）；人与 Agent 同一护栏基础；单用例起步、无入门费、按量付费；跨团队/公司共享工件。
  - 平台概念：open / modular / ready to scale——自建、Vector 或第三方工具均可作为可复用组件；**不要求替换现有工具**。
  - 售前意义：Vector 手握 CANoe / CANape 存量工具链入口，把 SIL/HIL 验证纳入 Big Loop，与 Determi.AIDE 直接争夺"AI-native 工程 + 合规证据 + 人工在环"这一层。
- **Confµgami**（vectorgrp/confugami，2026-11-17 开源，Apache-2.0）：Vector 的配置与定义编辑工具链，CLI 为 `cfu`。定义文件（`.def.json5`）声明产品可配置的属性/类型/范围/单位/文档；配置文件（`.cfg.json5`）按定义校验、IDE 补全与文档化、跨团队合并。一个引擎 `cfu` 同时服务编辑器、CLI、CI 与 AI Agent。能力：校验、合并导出、带**值来源与未配置必填项**的配置树、Rust/Python 绑定生成、LSP Server（VSCode 实时诊断）、JSON Schema 生成、HTTP 模型服务（SSE 热更新）、TUI。文档 https://help.vector.com/confugami/user-manual/index.html ｜演练场 https://help.vector.com/confugami/playground/ ｜仓库 https://github.com/vectorgrp/confugami
  - **⭐ MCP Server（重点借鉴点）**：把配置能力经 Model Context Protocol 暴露给 LLM Agent，让 Agent 在**定义约束内**编写并校验配置——即"给 Agent 确定性上下文，而非让它猜"的工程化范例。与 CyberLLM 的 MCP 风格工具注册表 + 守卫、Determi.AIDE 的确定性后端是同一思路；也是 Vector FLOW "1,000 agents + compliance by design" 在配置层的具体落点。
  - 路线对照：Vector 走**厂商主导开源**（自家工具开源、Apache-2.0），Eclipse 走**厂商中立治理**；两者都回应"code first / 开源公地"命题，但治理模型不同。
- **AXUMO**（Vector Software Platform for Scaling Innovation）：Vector 软件平台，把软件从**传感器 → 高性能控制单元（HPC）→ 云端**连接成端到端一致底座。三大杠杆：**CONNECT**（跨边界连接降集成成本）、**ALIGN**（共同接口/原则让团队、伙伴、变体对齐）、**SCALE**（跨产品代际扩展而复杂度不同速增长）。六大收益：Device→Cloud 统一底座、扩展无需重建、开放模块化（**不替换既有投资**）、全生命周期一致性、开放生态、Software + Services 打包。
  - 八项原则：**Code-First Approach**（从 Specification First 转向 code-first / as-code）、Developer-Oriented、**AI as a Principle**、Standardized APIs、**Sensor To Cloud**、Modular Architecture、Ecosystem Integration、Interoperability（open by design、无厂商锁定）。
  - 生态定位：AXUMO = Vector Software Ecosystem 的**软件平台层**，与 Engineering & Operations Platform（Vector FLOW）、Engineering Tools、Blueprints、Services 并列，覆盖全生命周期。入口：[AXUMO 页](https://www.vector.com/en/business-unit/software-platform/) ｜ [生态页](https://www.vector.com/en/business-unit/intelligent-ecosystem/) ｜ [SDV 行业页](https://www.vector.com/en/industries/automotive/software-defined-vehicle/) ｜ [产品组合](https://www.vector.com/en/product/#business-unit:software-platform)
  - **对照 1｜Code-First 口号下的路线分歧**：Vector 直接采用 "Code-First"，但语境是**厂商主导的开放平台 + 服务包**；Eclipse SDV 的 "code first" 则是**厂商中立治理下的开源公地**（见 2.1 的 Sara Gallian 博客）。同一术语、不同治理模型——售前场合需分清对方讲的是哪一种。
  - **对照 2｜Sensor → HPC → Cloud 的产业级对标**：AXUMO 描述的部署链正是自研 vECU 的 VTD → Android emulator / QEMU vECU → 云端仿真平台的对标；其"标准化 API + 模块化 + 不替换既有投资"与 HAL4SDV、Vector FLOW 一脉相承。
  - **对照 3｜售前风险："三点成面"**：Vector 正从工具商（CANoe / CANape）→ FLOW（工程运营）→ AXUMO（软件底座）形成全栈覆盖，客户可能预期"一家全包"。对比材料需强调自研 vECU 在**虚拟化底座与场景覆盖深度**上的差异化，而非与平台层正面竞争。
- **Determion（Determi.AIDE / CORE / FLOW）**：同样是商业平台层玩家，差异化在"确定性后端图结构追溯 + 预认证开源底座（CORE/FLOW）+ 不锁定的工具中立格式"；Pilot 路径 Assessment（2–4 周）→ Pilot（8–12 周）→ Team License（2027 起）。

#### 售前话术：不替换存量，走"受控共存"
S-CORE 1.0 的量产路径（见 2.1）与 Vector FLOW / AXUMO、Determion 的主张高度一致——**"不要求替换现有工具/投资"**已是欧洲商业平台层的共识话术：Eclipse 侧叫 "controlled coexistence"（遗留栈与 S-CORE 组件受控共存、清晰架构边界），Vector 侧叫 "open and modular，不替换既有投资"，Determion 侧叫 "工具中立格式、无 vendor lock-in"。
- 对自研 vECU 售前的含义：客户不会因为"要上平台"就推翻现有 CANoe/CANape、QEMU/VTD 资产；应把自研 vECU 定位为**在既有工具链之上补齐虚拟化执行与场景覆盖深度**，与这些平台层形成受控共存而非正面竞争。
- 可引用："正如 Mercedes-Benz Tech Innovation 在 S-CORE 1.0 上强调的 — 迁移通过受控共存与清晰架构边界实现，差异化经 API/插件/适配器保留，避免整组件 fork。"

## 3. 时间轴

```
2023 ── FEDERATE ────────────────────────── 2026
2024 ── SmartCorners ───────────── 2026/12
2024 ── HAL4SDV ────────────────────────── 2027
2025 ── Shift2SDV ──────────────────────── 2028
2026/09 ── AI4SDV ──────────────────────── 2029/08
2026/10 ── MOD2SDV ─────────────────────── 2029/09
2026    ── S-CORE Verified（兼容程序）· Hephaestus（工具链统一）· SDV-LVL（→2027 CES）
        韩国运行时生态：SSAM（Hyundai Mobis 容器运行时）· Pullpiri（LG 空间编排）· Timpani（LG 时间编排，→v1.0 2027）· Kuksa（VSS 数据层）
        Schaeffler：面向 S-CORE 的容错 / 可靠性架构贡献（HyFAR 前期研究）
商业平台层：Determion（商业化中）· Vector FLOW（已上线，日期未公布）· AWS VEW（已上线）
2024/06  日本 Open SDV Initiative 宣布；2024/10 启动；每半年发布规范 → 202609β
2025/12  COVESA–JASPAR MoU → 2026/03 Joint WG；Yoriito 2026/04 开源 → v0.2.0（10月）
         日本两路线：OSDVI top-down（服务用例） ↔ Yoriito bottom-up（信号抽象），互补
```

## 4. 与自研 vECU 售前的映射

| 项目 | 对自研 vECU 的意义 | 可引用话术 |
|---|---|---|
| HAL4SDV | 虚拟化底座 / HAL 的直接对标 | "参考欧洲 HAL4SDV 的抽象层思路，自研 vECU 支持多架构适配" |
| SSAM（韩国 Hyundai Mobis） | 轻量容器运行时的韩国 Tier-1 对照：静态配置 + dm-verity 持续完整性 + 单文件签名包 | "SSAM 以牺牲 OCI 灵活性换启动速度与完整性；自研 vECU 聚焦 QEMU / Android 全系统虚拟化与复杂场景覆盖，两者可按保真度与资源约束取舍" |
| FEDERATE BB | 构建块提案与评审机制 | "对齐 FEDERATE 构建块生态，接口可复用" |
| AI4SDV | 可信证据、工具链编排 | "AI 辅助测试生成 + 证据链，与欧洲主流方向一致" |
| MOD2SDV | 持续安全、数字孪生 + 仿真验证 | "面向运行阶段的持续验证，SIL/HIL 是核心环节" |
| SmartCorners | DT 驱动设计、−30% 开发时间 | "数字孪生前置验证可缩短开发周期的欧洲实证" |
| CyberLLM | MCP 工具注册表 + 守卫执行 | "Agent 调用仿真工具采用确定性护栏，防止误操作" |
| Vector FLOW | 商业平台层的直接竞争/共存对象 | "Vector FLOW 以 Big Loop 贯通工具链与车队；自研 vECU 在虚拟化底座与场景覆盖深度上形成互补，不替换既有 CANoe/CANape" |
| Eclipse S-CORE 1.0 | "受控共存"迁移范式的行业背书 | "正如 S-CORE 量产路径强调 controlled coexistence，自研 vECU 在既有工具链之上补齐虚拟化与场景覆盖，不推翻存量资产" |
| S-CORE Verified | 兼容性证据判据（同 API / 同行为 / 可追溯 / 可自跑） | "可借用 S-CORE Verified 的四条判据证明发行版兼容性；它明确不是认证，责任仍在采用方——与我们的验证定位一致" |
| Eclipse SDV-LVL / Digital Vehicle Framework | 客户成熟度定位工具（L0–L7） | "用 L0–L7 帮客户定位：80% 关键能力尚未部署，自研 vECU 的仿真验证支撑 L2→L4 更新升级与软件平台化" |
| Eclipse Hephaestus | 工具链标准化 + SIL / Dark Factory 路线 | "Hephaestus 走工具链统一与 SIL→Dark Factory；自研 vECU 在虚拟执行与场景覆盖深度上补齐，一码三构建 / SBOM 证据可借鉴" |
| AWS VEW | 云端可复现工程环境（Remote HIL Farm 同类） | "环境即产品、版本化可复现、SBOM 即 tool-qualification 输入——用于论证 vECU 交付的可复现性与证据链" |
| JASPAR Yoriito vs OSDVI | 日本两条 API 路线的官方对照 | "接口测试覆盖服务语义（OSDVI 调停/锁/精度）与信号抽象（Yoriito VSS/PAL）两侧，对应 CAN 上 Open SDV 序列号与风险回执验证" |
| Eclipse Automotive API Framework | 应用层 API 标准化：功能与中间件解耦，生成器承载安全责任 | "Function Adapter 明确不替代 AUTOSAR Application、完整 E2E 归中间件层——我们不替换存量，而是验证生成代码与实际中间件的安全契约符合性" |
| Eclipse Open Vehicle API（VAPI） | 非量产对标（pre-investigation / 无发布日期）；EU 项目落地证据 | "VAPI 仍在预研、M1 才做 ASIL B/QM 分离——不构成竞品，但可作为 HAL4SDV/Shift2SDV 抽象层成果有开源载体的例证，说明欧洲项目不止于论文" |
| Eclipse Pullpiri + Timpani + Kuksa（LG 主导） | 运行时三件套：空间编排（部署到哪/分多少资源）+ 时间编排（端到端 deadline）+ VSS 数据层；与 vECU 同层话题 | "编排管正常时怎么放、怎么排，容错管坏了怎么接管——三段（部署/数据/确定性调度）都能在 vECU 虚拟环境验证；旋钮触发场景 + CPU 负载注入 + 时序对比可直接映射到 SIL 场景注入" |
| Schaeffler（舍弗勒）容错研究 | S-CORE 系统级可靠性：容器/Hypervisor 备份关键任务，SOME/IP 心跳 → Fail-Silent → 接管；KPI 是接管时间/实时就绪性 | "Schaeffler 把关口落到可测量 KPI——心跳丢失注入→测接管时间/实时就绪性，正是 vECU+SIL/HIL 强项；S-CORE only vs +AR-Classic 与 TRATON 四栈共存同构，从部署到时序到故障接管全链路可虚拟验证" |
| Fifty Shades of SDV（编排蓝图） | L1 Ankaios 本地 → L2 Symphony 单车 OTA → L3 车队级金丝雀 OTA + 回滚；分层 Symphony/Muto·Pullpiri/Ankaios·BlueChi | "编排落地的可执行证据——部署/灰度/回滚/可观测这条链正是 vECU 虚拟验证要覆盖的运行时生命周期，可主张先在虚拟环境跑通编排与 OTA 策略再上车；社区 blueprint，作落地范例不作标准" |
| Eclipse Symphony（Microsoft 捐 Eclipse） | 元编排云端控制面，单二进制 standalone + K8s，Provider 抽象异构，device update / solution deployment | "Symphony 的 standalone 模式正好适合 vECU 虚拟环境里的轻量编排验证；Provider 抽象异构与 vECU 屏蔽底层工具链差异的定位一致" |
| Microsoft Adaptive Apps（跨领域参照） | 意图/编程模型与环境实现分离，capability contract + portfolio + 环境 recipe | "与车端 Auto API Framework 同哲学（应用稳定、平台胶水可换）——说明契约与实现解耦是跨行业共识，非某家特例；可用于回应'是否要替换存量'类质疑" |
| TRATON ONE OS | 商用车量产侧的 S-CORE 评估实证；TOOS API 三层与四软件栈共存 | "TRATON 以四软件栈 + 按组件选型 + 底层可替换落地受控共存；其 MIL/SIL/HIL + everything as code 工具链正对应自研 vECU 的仿真验证定位，uptime / 长生命周期 / 多品牌变体议题贴合国内商用车客户" |
| Vector AXUMO | 软件底座层的产业级对标（Sensor→HPC→Cloud） | "对齐其标准化 API 与模块化思路；自研 vECU 聚焦虚拟化执行与场景覆盖深度，不与平台层正面竞争" |
| Determi.AIDE | 商业平台层的另一对标 | "借力 AIDE 提速需求到认证，验证侧仍由自研 vECU 承担" |
| Open SDV API | 服务语义 → 信号总线的适配测试 | "覆盖服务型 API 在 CAN 上的序列号/调停/风险回执测试" |

## 5. 地址速查

- AI4SDV：https://www.ai4sdv.eu/
- MOD2SDV：https://sys.cs.fau.de/en?p=10937 ｜ https://www.uni-siegen.de/en/node/14588 ｜ http://www.absint.de/projects.htm
- FEDERATE：https://www.oulu.fi/en/projects/federate-software-defined-vehicle-support-and-coordination-project ｜ https://github.com/CSA-FEDERATE/Proposed-BuildingBlocks
- Eclipse S-CORE 1.0：https://eclipse.dev/score/ ｜ 里程碑博客 https://eclipsesdv.org/blogs/two-continents-one-community-celebrating-eclipse-s-core-1-0-in-munich-and-seoul/
- Eclipse S-CORE Verified：Sunnyvale 讲义 P19 https://eclipsesdv.org/wp-content/uploads/2026/09/Sara-202611-SunnyvaleMeetup-US-SGallian.pdf
- Eclipse SDV-LVL / Digital Vehicle Framework：https://projects.eclipse.org/projects/automotive.sdv-lvl
- Eclipse Automotive API Framework：标准化 https://eclipse-autoapiframework.github.io/autoapiframework/main/doc/standardization/standardization.html ｜ Function Adapter https://eclipse-autoapiframework.github.io/autoapiframework/main/doc/meta_model/meta_model_function_adapter.html
- Eclipse Open Vehicle API（VAPI）：https://github.com/eclipse-openvehicle-api/openvehicle-api ｜ 文档 https://eclipse.dev/openvehicle-api/ ｜ ROADMAP https://github.com/eclipse-openvehicle-api/openvehicle-api/blob/main/ROADMAP.md
- Eclipse Hephaestus：https://github.com/eclipse-hephaestus ｜ ZF 讲义 https://eclipsesdv.org/wp-content/uploads/2026/09/7.-Gunther-Bauer_20261202-Hephaestus_OpenSOVD_ZF.pdf
- AWS Virtual Engineering Workbench：https://github.com/awslabs/virtual-engineering-workbench ｜ 文档 https://awslabs.github.io/virtual-engineering-workbench/
- JASPAR Yoriito：https://github.com/yoriito/yoriito ｜ 文档 https://docs.yoriito.dev ｜ 架构讲义 https://eclipsesdv.org/wp-content/uploads/2026/09/Introducing-Yoriito-Architecture-Roadmap-and-Collaboration.pdf
- TRATON ONE OS（2026-11 Sunnyvale Meetup 讲义）：https://eclipsesdv.org/wp-content/uploads/2026/09/2026-11-Eclipse-SDV-Meetup-Sunnyvale-TRATON-ONE-OS-and-Eclipse-Projects.pdf
- HAL4SDV：https://www.oulu.fi/en/projects/hal4sdv-hardware-abstraction-layer-for-european-software-defined-vehicle-approach ｜ https://gitlab.lrz.de/hal4sdv/sensor-integration
- SSAM（韩国 Hyundai Mobis）：https://github.com/mobis-oss/ssam
- Eclipse Pullpiri（空间编排，LG）：https://projects.eclipse.org/projects/automotive.pullpiri ｜ https://github.com/eclipse-pullpiri/pullpiri
- Eclipse Timpani（时间编排，LG）：提案 https://eclipsesdv.org/?p=7358/ ｜ 项目页 https://projects.eclipse.org/node/35298
- Eclipse Kuksa（VSS 数据层）：https://projects.eclipse.org/projects/automotive.kuksa ｜ Databroker https://github.com/eclipse-kuksa/kuksa-databroker
- Eclipse SDV Blueprints（Scenario Workload Demo）：https://sdv-blueprints.eclipse.dev/docs/scenario-orchestration/resource-isolation/multi_node/nuc_master
- Schaeffler 容错研究：Eclipse SDV 2026 Community Days 讲义截图（Closing Summary / Fail-Operational / Multi-ECU / HyFAR）
- Fifty Shades of SDV（编排蓝图）：https://github.com/nacidai/ocx-fiftyshades ｜ 文档 https://github.com/nacidai/ocx-fiftyshades/tree/main/docs
- Eclipse Symphony（元编排，Microsoft 捐 Eclipse）：https://github.com/eclipse-symphony/symphony
- Microsoft Adaptive Apps（能力契约/可移植性参照）：https://github.com/microsoft/adaptive-apps
- AEP · Agentic Engineering Practices（AI 原生工程开放书）：https://github.com/kix-s/aep
- Shift2SDV：https://www.oulu.fi/en/projects/shift2sdv-engineering-vehicle-future
- SmartCorners：https://smartcorners.eu/
- Oulu M3S：https://www.oulu.fi/en/research-groups/software-engineering-research-group-m3s
- Determion：https://determion.com/solutions
- Vector FLOW：https://www.vector.com/en/business-unit/vector-flow/ ｜ 交互演示 https://flow.vector.cloud/flow-showcase/
- Confµgami：https://github.com/vectorgrp/confugami ｜ 手册 https://help.vector.com/confugami/user-manual/index.html ｜ 演练场 https://help.vector.com/confugami/playground/
- AXUMO：https://www.vector.com/en/business-unit/software-platform/ ｜ 生态 https://www.vector.com/en/business-unit/intelligent-ecosystem/ ｜ SDV 行业页 https://www.vector.com/en/industries/automotive/software-defined-vehicle/
- CyberLLM：https://arxiv.org/abs/2608.06651 ｜ https://github.com/Jeddou10/CyberLLM
- docMate / MBTI：https://www.mercedes-benz-techinnovation.com/en/ ｜ 背景 https://useblocks.com/
- Open SDV Initiative：https://www.nces.i.nagoya-u.ac.jp/osdvi/index.html ｜ https://github.com/yoriito/vehicle-api

> 核查说明：docMate 无独立公开网站，其引文未检索到公开原文，判断出自非公开材料或演讲材料；公开搜索中的同名 DocMate 项目（docmateai.app、openEuler DocMate、github.com/ItsAbhinavM/DocMate）均与此无关。MOD2SDV 各独立域名均不通，权威信息以参与机构页面为准。
