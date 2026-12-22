<!-- source: 售前/DaVinci Configurator 6 交互手册 - L3 派生链上游与售前要点.md -->

← [[Home]] · [[分类 · 售前]]

---

---
tags: [售前, vECU, SIL, L3派生, AUTOSAR, DaVinci, ARXML, 资产复用, 工具链, 笔记]
source: "UserManual_InteractionWithCfg6.pdf · Vector Informatik · V1.03.00 | 2026-09-02 · 60 页"
related:
  - "[[P13 标准接口与资产复用 - 客户追问预案]]"
  - "[[售前 Q&A 总预案 - vECU SIL 仿真测试系统]]"
  - "[[AD 栈分析（Ullrich 2026 IEEE Access）- 论文笔记]]"
created: 2026-12-03
---

# DaVinci Configurator 6 交互手册 — L3 派生链上游与售前要点

**一句话定位**：这份手册管的是「上游第一公里」——OEM 的 ECU Extract（ARXML）+ DaVinci 工程，怎么变成可编译的 SWC 设计 + RTE 配置，再喂给 vVIRTUALtarget 编译成 L3 vECU 二进制（DLL/SO）。它不直接是产品卖点，而是客户问「我的 DaVinci 工程能不能直接进你的 SIL」时的专业弹药。

**来源**：`UserManual_InteractionWithCfg6.pdf`（Vector，V1.03.00，2026-09-02）。提取文本 117 KB，138 张图片未纳入（流程图/截图细节缺失，页码以下述正文为准）。

---

## 一、在 vECU L3 派生链中的位置

```
OEM ECU Extract (ARXML)
        │  derive-ecuc（dvcfg-b）
        ▼
DaVinci Configurator Classic 6  ──  BSW 配置 / Structured Extract
        │  交互（本文主题：Input File Processing，ch.4.4）
        ▼
DaVinci Developer Classic  ──  SWC 设计（Load & Extend / Copy & Patch）
        │  生成实现模板 + RTE 配置
        ▼
目标代码编译 → L3 vECU 二进制（Windows DLL / Linux SO）
        │  VMODULE 引用（ch. VMODULE 笔记）
        ▼
CANoe / SIL 环境（BSW Emulation 或 Integration 用例）
```

手册覆盖的就是中间「CFG6 ↔ Developer Classic」这一段，核心章节：
- ch.4.4 Input File Processing（两种 approach）
- ch.5 Example Workflows（from scratch / update 的 CLI 步骤）
- ch.6.4 Workspace Conversion to Load & Extend
- ch.6.7 Synchronization / ch.6.8 Automated Interaction Workflows
- ch.7 FAQ（4 个 RTE 迁移错误）

---

## 二、两种交互方式：分水岭是「数据真源在哪里」

CFG5 只有一种方式（OEM 输入可编辑、复制进 workspace）。CFG6 起分两种，**命名已改名**（p.20–24）：

| 维度 | Load & Extend（原 Extendable External）| Copy & Patch（原 Import-based Update）|
|---|---|---|
| OEM input 地位 | **contract，只读** | 可编辑 |
| 数据真源 | OEM input（single source of truth）| Developer workspace |
| 模型加载 | **完整加载** OEM input 全部内容 | 只持久化 Developer 能处理的部分，**可能丢失模型对象** |
| 允许的改动 | **只能扩展**（如加端口），不可改/删模型对象 | 可改/删/加（同 CFG5 旧工作流）|
| 改 OEM 内容 | **pre-shift**：在 derive-ecuc 之前的 ARXML 层改 | GUI 直接改 |
| 性能 | 好（去掉内部模型更新）| 差（导入机制耗时）|
| 副产物 | 只读对象被扩展时生成 `*_Split` 文件 | 无 split 文件 |
| 识别标志 | ifp/harmonizedExtract 引用 `*Communication.arxml`；有 `conversionartifacts/` 目录；有 `<EcuExtract>_*_Split` 工作区文件 | ifp 引用 `EcuExtract.arxml`；无上述两者 |
| Vector 立场 | ✅ 新方向（推荐）| 兼容旧工作流 |

**关键原文**（p.20）：Load & Extend 把 OEM input 视为 contract，修改 pre-shift 到 ARXML 层，遵循 single source of truth。Expert Knowledge 明确：OEM input 是 strict requirement（只读），SWC 设计只能扩展。

### Load & Extend 深读
- **split 文件**：对象文件只读时扩展会生成带 `_Split` 后缀的文件，自动纳入 Developer 内部文件结构。
- **不需要额外动作**：derive-ecuc 执行后 OEM input 自动出现在 Developer（仅需 reload workspace）。
- ** Expert Knowledge**：源自 Interface Agreement 概念——把 OEM input 当严格需求。

### Copy & Patch 深读
- 靠 `dvdevc project update` 把 ECU Extract 导入 workspace（`--communication-file`、`--import-mode-preset-for-created-objects`、`--no-use-uuids` 等选项）。
- **导出 Communication.arxml 时诊断数据一并导出**（exporter 名叫 communication，但通信+诊断都出）——诊断 extract 变了也要更新 Communication.arxml。
- 为避免对象重复：Developer workspace 里已导入的 SWC design，不要再让 CFG6 从 ECU Extract 二次加载；改用 `dvcfg-b export run --exporter communication` 导出通信/诊断数据，加入 `ifp/harmonizedExtract` 列表。

---

## 三、两种方式的转换（ch.4.4.4 / 6.4）

**可双向转换，但不推荐频繁切换**——工作模式应一次选定。命令（`dvdevc`，位于 Developer 安装目录 `./Bin`）：

```
dvdevc project convert --workspace-path <workspace> [--extract-file <arxml>]
  [--disable-uuids] [--analysis-only] [--backup-path <dir>] [--no-backup]
  [--format <copypatch|loadextend>]
```

**Copy & Patch → Load & Extend**（转换必要性）：
- 从 CFG5 迁移来的 workspace 与 Load & Extend 不兼容，必须用前需转换。
- 前提：先在 CFG6 里执行一次 input file processing（检查 `ifp/harmonizedExtract` 首项是 `EcuExtract.arxml`，不是 `*Communication.arxml`）。
- 转换逻辑：workspace 与 extract 比对——相同元素直接删；有差异的元素细查，可忽略的差异（见 ch.6.4.3 filter）也删；**有冲突的从 workspace 移除但保留差异到 patch.arxml**。
- 产物（`./conversionartifacts/`）：`conversion.log`（执行过程 + 差异元素）、`export.arxml`（差异+扩展，用于找回被删的增强）、`patch.arxml`（仅冲突，用于回溯源头）、`backup/`（可回滚）。
- **Filter 白名单**（vious import 造成的假差异，忽略）：AdminData:DocRevision 日期、CompuScale:Desc、ARObject:Timestamp、UsesEndToEndProtection 默认值。
- 4.18 SP1 及更早：root composition 的 `.dvg` 图形文件会被删，需手动从 backup 拷回；4.18 SP2 起自动恢复。

**Load & Extend → Copy & Patch**：
- Developer < 4.19：用转换时的 backup 还原（仅适合 workspace 尚未大改），或跑 Vector 提供的脚本。
- Developer ≥ 4.19：`dvdevc project convert --format copypatch`。
- 手工等价步骤：ifp 里把 EcuExtract 换成 communication file → 删 DCF 里所有 `_split.arxml` 引用 → 用 EcuExtract 更新 workspace → 删 Default.arxml → 导入 split 文件 → 删 split 文件。

---

## 四、Structure Extract 革命 + 4 个 RTE 迁移错误（ch.7）

CFG5 用 **Flat Extract**（拍平模型，隐藏 composition/delegation port 的不一致），CFG6 改用 **Structured Extract**（保留完整层次）。同步也随之简化：两边互读对方 SWC 设计模型，**CFG6 的同步只剩「重新加载模型」**，省掉生成 Flat Extract 的时间（ch.6.7）。

迁移后暴露 4 个 RTE 错误——**手册反复强调：不是迁移引入新错误，是暴露了原先被拍平隐藏的不一致**：

| 错误 | 现象 | 根因 | 解法 |
|---|---|---|---|
| RTE12077 | 未连接端口缺 init value | workspace 里 `/COM/VECTOR/...` 这类扁平连接的引用，Structured Extract 下判为无效 | 若连接存在于 InternalStructuredExtract.arxml → 删无效的；否则在 GUI 重建有效连接 |
| RTE13043 | Invalid base type definition | EcuExtract.arxml 的 SwBaseTypes 无 NativeDeclaration，但加载优先级**高于** PlatformTypes_AR4.arxml，覆盖了正确定义 | 从 OEM input 删 `/AUTOSAR_Platform/BaseTypes` 包，回退到完整定义 |
| RTE40328 | Multiple senders with different comm settings | composition/delegation port 现在完全可见并激活，暴露 init value 不一致 / 空 composition 的多余 sender | 删多余 composition 级 port / 删空 composition / 统一 init value |
| RTE40500 | Multiple operation prototype counterparts | 迁移逻辑为兼容 CFG5 重建 delegation port，产生多条并行通信路径连到同一内部 port | 删重复路径（原文此处截断，待补）|

**售前类比（金句）**：这跟我们「L2 通过 ≠ 真机时序通过」「行为漂移陷阱」是同一条叙事线——**工具升级不制造缺陷，只是把之前被掩盖的不一致诚实地暴露出来**。可作为「为什么需要更严格的验证层」的旁证。

---

## 五、自动化 CLI 链与版本耦合坑

**两条命令行工具**：
- `dvdevc`（DaVinci Developer Classic`：project create / link / update / convert / compare / validate`、`model create-root-design`、`model system-cleanup`。
- `dvcfg-b`（DaVinci Configurator Classic 6）：`project create`、`derive-ecuc`、`update --apply ifp-changes`、`update --rte-config`、`export run --exporter communication`。
- **DaVinci Assistant**（ch.6.8）：编排三类工作流——CFG6 项目迁移（含 workspace 转换）、DaVinci 项目创建、input file update；提升可复现性。

**版本耦合坑（ch.6.2）**：DaVinci Developer Classic **不提供**「工具版本 ↔ workspace/project」的映射信息，CFG6 工程设置里也不含对应 Developer 版本。
- CLI：调用哪个 `dvdevc` 就是哪个版本（工具随版本交付）。
- GUI：默认用最新安装版本打开 `.dcf`；要用特定版本需先开工具再载入工程，或用 batch 脚本指定 `DaVinciDEV.exe` 路径。
- **售前意义**：跟 VMODULE 跨平台复用是同一类「环境可复现性」问题——做 vECU CI 时，从 derive-ecuc → developer update → rte-config 整条上游链都要锁版本、进脚本，不能靠 GUI 默认行为。

---

## 六、对售前的 4 个价值点 + 边界提醒

1. **P13「资产复用」的落地答案**：客户既有 DaVinci 工程能直接进，但要先识别 approach（看 ifp 引用 / conversionartifacts / split 文件）、选对 mode。Load & Extend 的 contract 哲学正好呼应我们「不绑 MICROSAR / 标准开放 / 单一真源」。
2. **环境可复现性**：tool version 不进工程文件，是真实痛点。我们做 vECU CI 时把上游整链脚本化 + 锁版本，就是差异化。
3. **「模型诚实化」话术**：RTE 4 错误 = 升级暴露旧债，不是回归缺陷。直接类比「L2 通过 ≠ 真机通过」「行为漂移陷阱」。
4. **L3 派生链第一公里**：从 OEM input 到 vECU 二进制，上游这段（配置派生）脚本化，就能跟 P14 BSW Emulation 补位方案、P11 确定性调度串成完整故事。

**边界提醒（重要）**：这是 Vector 专有工具链的操作细节，**售前对话里不要主动讲太深**——一则有替 Vector 做广告之嫌，二则暴露我们对特定工具链的依赖。正确用法：客户主动问「我的 DaVinci 工程怎么办 / 迁移后 RTE 报错」时，作为专业储备调用，落到「我们兼容你的既有资产 + 帮你把上游链可复现」这个结论上，不陷进工具操作。

---

## 七、待补 / 未决
- 138 张图片未纳入提取（流程图、Service Mapping 截图等），ch.5 完整 step-by-step 依赖图示，如需 1:1 复刻流程需回看原 PDF。
- RTE40500 解法段落原文截断，待补。
- VTT Sign SUT 原文仍未取得（售前预案中「签名/Secure Boot 验签」部分待实）。
