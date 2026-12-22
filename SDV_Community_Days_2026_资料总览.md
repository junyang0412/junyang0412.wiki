<!-- source: SDV平台/SDV_Community_Days_2026/SDV_Community_Days_2026_资料总览.md -->

← [[Home]] · [[分类 · SDV平台]]

---

---
title: Eclipse SDV Community Days / Meetups 2026 资料总览
created: 2026-12-11
tags:
  - SDV
  - Eclipse SDV
  - S-CORE
  - AIDV
  - 售前素材
  - 会议资料
source: SDV_Community_Days_2026 目录下 26 份 PDF 讲义（Munich Community Days 12-02~03 / Sunnyvale 11-05 / Seoul 12-02 / 通用材料）
related: "[[全球SDV项目生态地图]]"
---

# Eclipse SDV Community Days / Meetups 2026 资料总览

> 一句话结论：26 份讲义共同指向一个转折点——**S-CORE 1.0 把 Eclipse SDV 从"code first 的开源实验"推到"可量产决策的稳定基线"**，全行业的重心随之从"写代码"转向 **证据、审计、意图层（intent）与 Agent 护栏**。对自研 vECU 售前，最值得引用的不是某个项目名，而是这批材料反复出现的四个词：**controlled coexistence / proof over code / MCP context / virtual validation**。

> 三个会场：**Munich Community Day Q4**（2026-12-02~03，Accenture 主办）、**Sunnyvale US Meetup**（2026-11-05）、**Seoul Korea Meetup**（2026-12-02，LG 主办）。多数讲义跨会场复用。

## 1. 逐篇速览（26 份）

| # | 文件 / 演讲者 | 主题层 | 一句话要点 | 售前价值 |
|---|---|---|---|---|
| 0 | `0.-SGallian_opening.pdf` / Sara Gallian（Eclipse SDV 项目总监） | 治理 | 4 年、55 成员、30+ 项目；MoU 32 家；2026 贡献者 1,198（+26%）、review 12,164（+75%）；发布 **S-CORE Verified** 兼容程序与 2027 九项旗舰行动 | ★★★ 给出行业规模与"从 repo 到 road"的年度节奏 |
| 1 | `1.-FROM-OPEN-SOURCE-TO-THE-VEHICLE.pdf` / MBTI | 方法论 | S-CORE 1.0 = 起点不是终点；五步链 CODE→EVIDENCE→DISTRIBUTION→VEHICLE→LIFECYCLE；**No Big Bang. Controlled coexistence**；四步迁移 LEARN→EVALUATE→COEXIST→NOMINATE&SCALE | ★★★ 受控共存话术的最完整出处 |
| 4 | `4.-Benjamin-Lippelt_...KuksaUpdate...pdf` / ETAS | 信号抽象 | Kuksa Databroker 用 VSS 吸收 CAN/SOME-IP/DDS 变体；v2 API 与 **JASPAR Yoriito VISS v1** 双栈；S-CORE `mw::com` Provider；LA 实测 ~190µs avg / ~296µs p99（SA8650P/QNX8） | ★★★ 服务语义落到信号总线的现成对标 |
| 7 | `7.-Gunther-Bauer_...OpenSOVD_ZF.pdf` / ZF | 工具链 | Hephaestus 统一 Bazel/Yocto/CMake 各自为政的工具链，四层 + AI；MVP1 三试点（OpenSOVD 完成）；`rules_bdeg` 让 CMake 项目消费 Bazel 模块；一码三构建 Cargo/Bazel/CMake | ★★ 工程效率与治理的具体机制 |
| 9 | `9.-Maurice-Sebastian_DXC_...S-CORE...pdf` / DXC Luxoft | 系统集成 | 单 SoC 上 L4 AD + cluster 容器 + Android IVI VM + Type-1 hypervisor；向 IVI 与 MCU（OpenBSW）扩展；**blueprint / acid test** 而非 demo；boot-to-app CI | ★★★ 与 VTD→QEMU→Android 架构直接对标 |
| 11 | `11.-Michael-Wolf_...AI-Agent-Powered_SW_Engineering...pdf` / MBTI | 意图层 | **Agents made code cheap. Intent is the new bottleneck**；需求即 guarantee；ontology 五条边界（判断/策略/执行/证据/接受）；**docMate**：violation baseline + CI merge gate + JSONL over MCP；三阶段 InnerSource→AI4SDV→Open | ★★★ docMate 技术问题第一次讲透 |
| 12 | `12.-Markus-Schu_SCORE...pdf` / Accenture | 安全审计 | 8 轮 exida 审计（#9 2027-02）；34,973 单测通过、行覆盖 52.5–89.9%；23 条 ASIL B 需求仅 4 条有链接集成测试；**We deliver evidence, you qualify**（非 SEooC）；AI harness：Generate→Contain→Check→Sign off | ★★★ S-CORE 成熟度的最硬核数据 |
| — | `2026-11-...TRATON-ONE-OS...pdf` / TRATON R&D | 商用车 | 商用车改变 SDV 方程（uptime/长寿命/多变体）；TOOS API 三层；四软件栈共存；12 个 Eclipse 项目雷达；五项 S-CORE 诉求 | ★★★ 已单独补入《欧洲 SDV 项目地图》2.1 |
| — | `Bringing-Eclipse-ThreadX...XMotiv-M3.pdf` / SiliconAuto | MCU | XMotiv M3：160MHz Cortex-M33 DCLS、ASIL-B、HSM/TrustZone；ThreadX/FreeRTOS 双 RTOS；完整安全生命周期（ provisioning→secure boot→OTA→EOL） | ★★ MCU 侧芯片与 RTOS 选型素材 |
| — | `Compile-Your-Mapping (KUKAS).pdf` / ivis | 映射 DSL | **VSS defines WHAT. Nobody defines HOW**；VLL（VSS Logic Language）Rust 风格 DSL 写 CAN→VSS 映射，编译期 codegen 而非车端解释；非一对一案例：四轮平均/决策表/EBA 状态+比较 | ★★★ 与 Open SDV 车窗实现例是同一命题 |
| — | `Eclipse-SDV-Community-Meetup-Korea...Inseong-Park.pdf` / LG | 区域 | 口号 **Collaborate on the foundation. Differentiate through AI**；LG 在 embedded/EXAONE/automotive 三线开源；车端 AI vs 云 AI | ★★ 韩国 SDV 生态入口 |
| — | `Eclipse-SDV-open-source-for-the-non-competitive-layers...pdf` / Ansgar Lindwedel | 治理 | Make? Buy? 第三选项 **Integrate and collaborate**；value line 之上竞争；EU 项目→Eclipse 贡献成熟度量表；Solo/Single-vendor/Open-collaboration 三种"开源"辨析 | ★★★ 回答客户"为什么要开源"的完整论证 |
| — | `Evolution-of-SDV-Software-Platforms.pdf` / 高민大学 郑贵敏 | 学术/路线 | E/E 从分布式→域集中→中央计算；AURIX 3D、Thor 2000 TOPS ASIL-D、Pleos CODA ECU −66%；中国 CAAM-SDV API 已上车 20+ 车型；**SDV→DDV→AIDV**；韩国 M.AX 联盟 ~70 家、495 亿韩元 | ★★★ 中国/韩国对照与 AIDV 演进叙事 |
| — | `Expanding-Open-Collaboration-around-the-Astemo-SDV-Platform.pdf` / Astemo | 函数卸载 | IoV Platform 的 Collection→Analysis→Creation→Development→Update 循环；**Function Offloading**（硬实时不可卸载，软实时/非实时可）；AVP 用 CARLA + vECU 做虚拟验证；工程量 477.5h→358.5h(K8s)→**287h(PICCOLO)** | ★★★ vECU 虚拟验证 + 明确 ROI 数字 |
| — | `Exploring-Deterministic-and-Resilient-Execution-for-SDV_.pdf` / DENSO × LG | 确定性执行 | ADAS 必须 predictable by design / observable at runtime / connected to recovery；LF/Xronos 逻辑时间 + Timpani 时序监控 + Pullpiri 资源恢复；故障注入 10ms→>100ms→恢复 ~10ms | ★★★ 与 vECU 时序/失效注入测试直接对标 |
| — | `From-Open-Source-to-Real-Vehicles.pdf` / LG Chulhee Lee | 韩国国家项目 | 2026–2029 LG 主导政府项目；Align（S-CORE 1.0 + Adaptive AUTOSAR）→Validate（台架/虚拟/实车）→Contribute（SOME/IP 回捐 S-CORE） | ★★ 开放协同的"三步闭环"范例 |
| — | `From-SDV-to-AIDV-Expanding-S-CORE-for-AI-Enabled-Vehicles (AIDV).pdf` / LG DK Jung | AIDV | LG SOME/IP 贡献细节（2.1× 吞吐、CPU −25~31%、RAM −33~45%）；洗车场景 Agent；**MCP tools/list → tools/call → Kuksa.val v2 gRPC → CloudEvents 1.0 → MCP notify**；提议成立 AIDV Foundation WG | ★★★ MCP 协议栈落地到车端控制的完整样例 |
| — | `Introducing-Yoriito-Architecture-Roadmap-and-Collaboration.pdf` / JASPAR | 日本 API | JASPAR 206 家企业；Yoriito 2026-04 开源、v0.2.0、1,000+ API、37 万行、Apache-2.0；Access/Signal API + Kura（Rust VISS server）+ PAL；**bottom-up（Yoriito）vs top-down（OSDVI）** | ★★★ 补齐日本路线与 Open SDV 的官方对照 |
| — | `Maite-Eclipse_SDV_Slides-brian_MB（SDV-LVL）.pdf` / Omdia | 成熟度分级 | Omdia n=559：**80% 最关键的 SDV 能力尚未部署**；64% 呼吁标准化定义；Digital Vehicle Maturity Framework **L0–L7**（Fixed→Connected→Updatable→Upgradable→Software Platform→Ecosystem→Intelligent→Federated）；2027 CES 发布白皮书 | ★★★ 售前可直接借用的分级叙事 |
| — | `Max-US-2026-Presentation（USE BLOCKS）.pdf` / Max Pabinger | 商业化 | **PMF twice**：社区爱（300K 月下载）≠有人付费；四种尝试三座墓碑（会员/咨询/资助项目），只有 open core + AI 奏效；20% coding / 80% proof；**Audi 一改 15 工件**；S-CORE+ 的 PMF 之问 | ★★★ 已单独细读；AI 时代护城河商业论证 |
| — | `OpenBSW_Eclipse_Community_Day_Talk_Nov_2026-final.pdf` / Accenture | MCU BSW | 456 commits、250 PR；C++17 MCU BSW（FreeRTOS/ThreadX/Zephyr）；DoCAN/UDS/DoIP/SOME-IP/核间中间件；上层 AutosarLayer（ICC1）+ **Automate 文本化 ARXML** + Agent 演示 | ★★★ code-first 替代 configuration-first 的证据 |
| — | `Pete-...Rust-Agents-and-Your-Vehicle-Staff...pdf` / Pete LeVasseur | Rust/安全 | Android 中 Rust 内存安全漏洞密度低 **1000×**、回滚率低 ~4×；uProtocol 可插拔编码/传输 + iceoryx2 零拷贝； canscan 案例：跳过 UTF-8 校验仅省 2.2% 却引入 unsound；**先自己画图再让 Agent 写** | ★★★ "Agent 生成必须被审查"的绝佳案例 |
| — | `Sara-202611-SunnyvaleMeetup-US-SGallian.pdf` / Sara Gallian | 治理/经济 | Berylls 模型：生命周期成本 **−20~40%**、开发适配 **+10~20%**，窗口 24–36 个月；价值线 **compete above, collaborate below**；S-CORE Verified 六原则；Enclave/PanEval/VAMUS；2027 计划 | ★★★ 开源商业决策的量化依据 |
| — | `Tim-Cummins_Hackathon_Project_Review.pdf` / Cummins 等 | Hackathon | **SPIRE + Regorus** 替代车载 OAuth：运行时证明（镜像签名）→短期 SVID→本地策略 ALLOW/DENY；无云端往返、抗断连；语义化 workload identity | ★★ 车载零信任与 MCP 授权借鉴 |
| — | `Virtual-Engineering-Workbench.pdf` / AWS | 云开发环境 | VEW 10 客户 5000+ 用户；ramp-up −95%、效率 +30%；hub/spoke 架构、Cedar 策略、MCP gateway；S-CORE 一键 Workbench（7 可组合组件 + lockfile + SBOM） | ★★★ 与 Remote HIL Farm 云仿真平台直接对标 |
| — | `ssam-eclipse.pdf` / Hyundai Mobis | 容器运行时 | MoSS 的 ECU 容器框架：单 daemon + 预构建签名包 + dm-verity 每读校验；**首次启动 0.42s vs Docker 28.6s（>10×）**、十应用 0.69s；sandbox 随签名包交付 | ★★★ 已补入项目地图 2.2 |

## 2. 六条主线

### 2.1 治理与经济：开源不再是理念，是采购决策
- Sara Gallian 用 Berylls 模型给出 −20~40% 生命周期成本 / +10~20% 开发速度，但强调"只在基线尚未锁定的 24–36 个月窗口内参与才成立"。
- Lindwedel 的 "Make? Buy? → Integrate and collaborate" 与价值线模型（Solo / Single-vendor / Open-collaboration 三种开源辨析）提供了回答"为什么要开源平台"的完整论证链。
- useblocks 的 PMF twice 是反向约束：开源成功不等于商业成立；真正的付费层在 proof（可追溯/合规/证据），不在 code。

### 2.2 S-CORE 1.0 的硬核真相：证据交付，用户认证
- 8 轮 exida 审计、34,973 单测、23 条 ASIL B 需求仅 4 条有链接集成测试——这些数字让"成熟"变得可验证而非口号。
- "**We deliver evidence, you qualify**"：S-CORE 不是 SEooC，安全责任在用户；S-CORE Verified 只做兼容性检查，不做认证或安全评估。
- 迁移路径统一为 controlled coexistence（MBTI 四步法、TRATON 四软件栈、DXC 的 adapter + clear boundaries）。

### 2.3 意图层：Agent 时代的真正瓶颈
- MBTI：意图→实现的七次转手（intended→requested→accepted→planned→implemented→tested→expectations）每步都需要 proof；需求是 guarantee，是 Agent 的 acceptance boundary。
- Sphinx-Needs 元模型（52 need types / 29 typed link types）+ ontology 五条边界 + docMate 的 violation baseline + MCP 导出，构成机器可读意图的完整工程链。
- useblocks 的 Audi 案例：一个制动响应时间 100→50ms 的改动 ripple 到 3 变体 15 工件，其中 6 个是人工评审常规漏掉的跨域依赖。

### 2.4 运行时：从确定性执行到运行时韧性
- DENSO × LG：LF 逻辑时间保证可重复调度，Timpani 外部监控端到端时序，Pullpiri 在超时后迁移 CPU 负载——"correct but too late may no longer be safe"。
- Astemo 的函数卸载把硬实时留在车端、软实时上云，并用 CARLA + vECU 做双重虚拟系统验证。
- SSAM 用静态配置 + 预签名包 + dm-verity 把容器启动压到 0.42s，是"轻量容器"路线的极端代表。

### 2.5 接口与信号：服务语义如何落到 CAN
- ETAS Kuksa：VSS 作为统一抽象，Providers 一次性映射 CAN/SOME-IP/DDS；Yoriito VISS v1 与 Kuksa v2 双 API 栈并存；S-CORE `mw::com` Provider 打通安全侧。
- ivis VLL：VSS 只定义 WHAT，HOW 是灰色地带；用 Rust 风格 DSL 描述多对一映射并编译期生成代码。
- JASPAR Yoriito：bottom-up（从车辆信号抽象）vs Open SDV OSDVI 的 top-down（从服务用例反推 API），两条路线互补。

### 2.6 工程环境：可复现环境成为安全证据的一部分
- AWS VEW：把环境当作版本化产品（recipe→image→catalogue），lockfile 拒绝漂移，SBOM 与构建工具 SBOM 直接作为 tool qualification 输入。
- ZF Hephaestus：统一四层工具链，允许部分采用（overlay architecture），OpenSOVD 一码三构建。
- 这些与 Remote HIL Farm 的"云仿真 + 场景/模型资产库"是同一类基础设施的不同切入点。

## 3. 关键数字速查

| 数字 | 出处 | 含义 |
|---|---|---|
| −20~40% 生命周期成本 / +10~20% 开发速度 | Sara Gallian（Berylls） | 开源中间件的经济性，窗口 24–36 个月 |
| 1,198 贡献者 / 12,164 reviews / 39,984 commits | Sara Gallian opening | 2026 年 Eclipse SDV 活跃度 |
| 32 家 MoU / 55 成员 / 30+ 项目 | Sara Gallian opening | 产业支持面 |
| 8 轮 exida 审计 / 34,973 单测 / 23 条 ASIL B 仅 4 条链接集成测试 | Markus Schu | 1.0 成熟度与仍存在的 gap |
| 52 need types / 29 typed link types | Michael Wolf | S-CORE Sphinx-Needs 元模型 |
| 300K 月下载 / 5M+ 累计 / 10+ 企业客户 | useblocks | 开源 traction vs 商业付费的张力 |
| 20% coding / 80% proof | useblocks | AI 时代价值转移 |
| 1 变更 → 15 工件 / 6 个跨域依赖 | useblocks（Audi） | 变更影响分析样例 |
| 10ms → >100ms → 恢复 ~10ms | DENSO × LG | 运行时韧性故障注入 |
| 2.1× 吞吐 / CPU −25~31% / RAM −33~45% | LG SOME/IP | 回捐 S-CORE 的性能收益 |
| 477.5h → 358.5h → 287h | Astemo | 自研脚本 / K8s / PICCOLO 工程量对比 |
| 0.42s vs Docker 28.6s（首次启动） | SSAM | 轻量容器路线 |
| ~190µs avg / 296µs p99 | ETAS Kuksa | SA8650P/QNX8 延迟实测 |
| −95% ramp-up / +30% 效率 | AWS VEW | 云开发环境收益 |
| 1000× 更低内存安全漏洞密度 | Pete（Google Android） | Rust 的安全论据 |
| 80% 关键能力未部署 / 64% 要求标准定义 | Omdia SDV-LVL | 行业成熟度现状 |

## 4. 对自研 vECU 售前的映射

| 会议证据 | 可引用话术 |
|---|---|
| MBTI 受控共存四步法 | "迁移不推翻存量：LEARN→EVALUATE→COEXIST→NOMINATE，自研 vECU 在既有 CANoe/QEMU/VTD 之上补齐虚拟化与场景覆盖" |
| TRATON 四软件栈 + 按组件选型 | "商用车量产的真实路径是多栈共存 + 底层可替换，不是大一统替换" |
| DENSO 确定性执行 + 运行时韧性 | "自研 vECU 可覆盖时序故障注入、deadline miss 与安全降级验证——correct but too late is not safe" |
| Astemo CARLA + vECU 双虚拟系统 | "函数卸载/场景覆盖的验证成本可用虚拟环境显著降低（工程量 −40%）" |
| ivis VLL + ETAS Kuksa | "服务语义到信号总线的映射（含非一对一决策表/时序）是接口一致性测试的核心对象" |
| AWS VEW / ZF Hephaestus | "可复现环境与 SBOM 是安全证据链的一部分，与 SIL/HIL 平台天然互补" |
| useblocks 15 工件 / 20-80 proof | "AI 让代码变便宜，验证与证据成为瓶颈——这是 vECU 仿真验证的价值锚点" |
| Omdia L0-L7 成熟度 | "用 Digital Vehicle Maturity Framework 帮客户定位当前层级与下一阶段投入" |
| JASPAR Yoriito vs OSDVI | "日本路线 top-down（服务用例）与 bottom-up（信号抽象）互补，接口测试需覆盖两侧" |

## 5. 与已有笔记的关系

- 本文是 **26 份原始讲义的总索引**；逐项目深挖见 [[全球SDV项目生态地图]]。
- 已单独并入项目地图的内容：TRATON ONE OS（2.1）、SSAM（2.2）、useblocks 商业模式（待定）。
- 建议后续补入项目地图的新条目：Eclipse SDV-LVL（标准协调层）、JASPAR Yoriito 与 OSDVI 对照（日本对照路线）、Eclipse S-CORE Verified（2.1）、AWS VEW / Hephaestus（仿真验证与工具链层）。

## 6. 核查说明

- 24 份 PDF 有文本层，直接抽取；`Max-US-2026-Presentation`（useblocks）与 `ssam-eclipse.pdf` 为图片版，按页渲染后视觉阅读，关键数字已逐页核对。
- 3 份讲义（TRATON / useblocks / SSAM）在本次会话中此前已单独细读，本表综合了两次阅读结果。
- 部分讲义为跨会场复用版本（如 Sara Gallian opening 与 Sunnyvale 演讲内容重叠），本表按文件逐一保留，未去重。
