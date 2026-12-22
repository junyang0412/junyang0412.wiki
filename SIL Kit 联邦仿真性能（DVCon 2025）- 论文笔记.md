<!-- source: 数据闭环/分布式HIL_SIL/SIL/VECU/devCON/SIL Kit 联邦仿真性能（DVCon 2025）- 论文笔记.md -->

← [[Home]] · [[分类 · 数据闭环]]

---

---
tags: [vECU, SIL, SILKit, DVCon, 联邦仿真, 时间同步, Vector]
source: "Jakob Engblom (VLAB Works / Cadence), Performance Analysis of Federated Simulations using the Open-Source SIL Kit Library, DVCon Europe 2025, Munich"
pdf: "https://dvcon-proceedings.org/wp-content/uploads/DVConEU_2025_paper_123.pdf"
created: 2026-11-19
---

# SIL Kit 联邦仿真性能（DVCon 2025）论文笔记

**作者**：Jakob Engblom（前 Intel Simics 首席架构师，《Simics 圣经》合著者，现 VLAB Works / Cadence）
**原文**：dvcon-proceedings.org/wp-content/uploads/DVConEU_2025_paper_123.pdf
**实验**：Vector SIL Kit 4.0.55 + 多台 VLAB VDM（4×Cortex-A53，Linux 6.6，virtio 裸以太网帧直传，无中心网络仿真进程）；sync interval 2µs–5ms × time quantum 1µs–1ms，数千次运行

## 一句话结论

**sync interval 比 time quantum 更重要；时序参数"在负载稳定范围内尽量放宽"；最大的坑是表面提速可能只是被测软件改了行为。**

## 量化结论

| # | 结论 | 数据 |
|---|---|---|
| 1 | iperf TCP 吞吐平台期 | sync 10–500µs × quantum 5–50µs，最大 ~6.5 Gbps（虚拟时间口径） |
| 2 | 启动耗时阈值 | sync < 25µs 明显恶化；quantum 对启动几乎无影响 |
| 3 | 纯同步开销 | 2 节点 ≥75µs 时 <10%；**被动成员也拖累每个同步点** |
| 4 | 跨宿主机延迟 | 10ms 延迟 + sync≤100µs = 运行时间指数爆炸（50µs 跑 >1h），CPU 低占用（全在同步点空等）；**虚拟时间语义不受宿主机延迟影响** |
| 5 | 经验法则 | quantum < sync interval；过长有谐振伪影（500µs quantum 吞吐跳变） |
| 6 | ping RTT | 随 sync interval 线性增长；发包时刻向上取整到下一同步点（非精确 2×interval，与 Simics 不同） |

## 最大的坑：软件行为漂移

图 5/图 6 交叉验证发现：runtime 下降对应吞吐下降——**软件"少干活、多等待"，仿真当然早结束**。「The simulator might well be doing nothing useful very quickly.」
→ 性能对比必须同时冻结**软件可见行为证据**（应用层工作量、报文时序、TCP 吞吐），漂移即判无效。对 KPI 评测引擎是方法论级要求。

## 对我们平台的映射

1. **VirtMCU PDES 分析的实证版**："as loosely as possible within the stable range" = lookahead 原则的工程化表述
2. **与 [[Functional Twin（Aumovio）- 论文笔记]] 咬合**：Aumovio adapter 层对接的就是 SIL Kit——本文是那条缝的调参手册（架构 + 参数全套）
3. **云仿真部署红线**：联邦成员同机房；跨广域网不可行（除非 sync 拉到 ms 级，但那改变软件可见行为）；资源调度不能只看 CPU（瓶颈是同步等待）
4. **多速率/确定性**：虚拟时间优先、同步语义与墙钟解耦再次被确认

## 可抄进平台设计的规则

1. 默认参数：sync ≥ 75µs；吞吐敏感取 10–500µs 平台期；quantum 取 sync 的 1/5–1/10
2. 同步域最小化：无关 ECU 不进同一联邦；被动成员计入成本模型
3. 配置校验器：quantum ≈ sync 的整数倍/分数倍时报警（谐振风险）
4. 行为守恒断言：性能对比附软件可见行为基线
5. 部署拓扑约束：宿主机 RTT >1ms 即禁止 <1ms 的 sync 组合
6. 白皮书引用位：Engblom DVCon 2025 + 2018《Temporal Decoupling》

## 相关笔记

- [[Functional Twin（Aumovio）- 论文笔记]]
