# 多语言学术论文 / Multilingual Academic Paper

> 立场论文（Position Paper）· 中文 / English / 한국어 / 日本語 四语言 · 作者：Fuka

GitHub 不支持 README 中的脚本与样式，四种语言以下方折叠面板呈现。**展开你需要的语言即可（展开后请折叠上一个，以保持一次只看一种）。**

## 语言版本 / Language Versions

<details>
<summary>中文 Chinese</summary>

## 文档信息 / Document Info

| 项目 / Item | 内容 / Content |
| --- | --- |
| 作者 / Author | Fuka |
| 日期 / Date | 2026-12-14 |
| 版本 / Version | v0.3 — 基于事实核查的论证重构 |
| 类型 / Type | 立场论文 / Position Paper |
| 语言 / Languages | 中文 · English · 한국어 · 日本語 |
| 学科领域 / Field | 计算机体系结构 · 高效机器学习 · 半导体产业与能源政策分析 |
| 数据状态 / Data status | 核心数据已联网核实 |

---

## 使用说明 / How to Use / 사용 방법 / 使い方

- **中文**：本文为立场论文，围绕两项假设 H1、H2 展开。所有量化数据已于 2026-12-14 联网核实，来源见参考文献。

---

## 目录 / Table of Contents

- [标题 / Title](#标题--title)
- [摘要 / Abstract](#摘要--abstract)
- [关键词 / Keywords](#关键词--keywords)
- [1 引言 / Introduction](#1-引言--introduction)
- [2 相关工作与文献综述 / Related Work](#2-相关工作与文献综述--related-work)
- [3 研究方法 / Methodology](#3-研究方法--methodology)
- [4 研究结果 / Results](#4-研究结果--results)
  - [4.1 H1 架构层](#41-h1-架构层--h1-architecture)
  - [4.2 H2 产业层](#42-h2-产业层--h2-industry)
  - [4.3 电力与土地派生问题](#43-电力与土地派生问题--derived-problems)
- [5 讨论 / Discussion](#5-讨论--discussion)
- [6 结论 / Conclusion](#6-结论--conclusion)
- [参考文献 / References](#参考文献--references)
- [附录 / Appendix](#附录--appendix)

---

# 论文正文 / Main Text

## 标题 / Title

二值神经网络（BNN）与统一内存架构：内存中心推理的双核心及韩国非对称竞争路径

## 摘要 / Abstract

本文提出并论证两项假设。**H1（架构层）**：BNN（+1/-1 二值）、统一内存架构（UMA）与存内计算（PIM）的协同组合，构成"以内存为中心"推理的可行解——三者分别作用于模型体积与带宽需求、数据搬移开销、以及内存墙本身，覆盖推理链路中真正的瓶颈层（带宽与能效），而非峰值算力。**H2（产业层）**：韩国并非"适合"而更接近"被迫"走这条路线：其国土面积仅为中美约 1/95，数据中心容量约为美国的 1/45，且规划中的 18.4GW AI 数据中心与 20GW 半导体集群合计相当于 2025 年全国发电量的 40–50%。在规模赛道上无法与中美竞争的前提之下，效率路线成为其可行出路；而韩国握有全球约 65.6% 的存储芯片份额、HBM-PIM 能力与密集的 NPU 研发生态，恰好构成该路线所需的核心禀赋。本文系统列出电力与土地约束派生的九项问题，论证"堆卡"战略在韩国的结构性受限，并提出验证路径与反论点。

## 关键词 / Keywords

BNN 二值量化；统一内存架构；存内计算；内存中心推理；规模结构性劣势；电力约束；非对称竞争；韩国半导体

## 1 引言 / Introduction / 서론 / はじめに

- **研究背景**：AI 推理的算力竞争正在逼近物理边界。美国 2025 年拥有约 58GW 数据中心容量、200 万张以上 GPU；中国建成 42 个万卡集群、智能算力约 1590 EFLOPS。与此同时，负载结构正从训练主导转向推理主导（中国约 60% 为推理算力），而推理的瓶颈是内存带宽与能效，不是峰值算力。
- **问题陈述**：对于一个在土地、电力、水资源和电网上都存在结构性上限的国家，复制"堆卡"战略是否可行？如果受限，是否存在一条依靠架构与算法协同、把单位资源推理效率最大化的替代路径？
- **研究意义**：本文不只是讨论韩国。它检验一个更一般的命题：在算力规模竞争中被结构性限制的行为体，能否通过"换战场"实现非对称竞争。韩国是这一命题的极端样本。
- **研究问题**：
  - RQ1：BNN 二值量化、UMA 与 PIM 是否覆盖了推理链路中真正的瓶颈层，且彼此互补？
  - RQ2：韩国在电力与土地上的约束是否构成"堆卡"路线的结构性障碍？
  - RQ3：韩国的存储产业禀赋与该效率路线是否形成可辩护的匹配？
- **论文结构**：第 2 节综述；第 3 节方法；第 4 节给出 H1、H2 论证及九项派生问题；第 5 节反论点与局限；第 6 节结论。

## 2 相关工作与文献综述 / Related Work / 관련 연구 / 関連研究

- **BNN 二值量化**：BNN（+1/-1 二值）以二值权重配合位运算，体积与能耗大幅下降。关键在于精度来自**从零训练**而非训练后量化（PTQ）：这一方法已在 2B 模型上得到验证——在盲测条件下，其输出与正常训练的模型几乎无法区分，若不事先告知，观察者会认为两者完全一样。当然，一旦被告知它是 1-bit 训练的，人们往往会先验地假定它更差；但这只是**心理因素**，实际表现与正常训练模型相差无几，可视为几乎无损。
- **统一内存架构（UMA）**：CPU、GPU、NPU 共享同一物理地址空间，消除 PCIe 拷贝。苹果 Apple Silicon 是典型实现；在端侧 LLM 推理中，容量决定能否装下模型、带宽决定 token 速度。
- **存内计算（PIM）**：在 DRAM/HBM 内部集成计算单元，直接在数据所在处执行 MAC，削减片外数据搬运能耗。三星 HBM-PIM、AXDIMM 是代表；三星 SDS 的 PAISE（HPCA 2025）将 Transformer LLM 推理调度与 PIM 结合，报告提速 48.3%、降功耗 11.5%。
- **NPU 与韩国产业**：韩国拥有 FuriosaAI、Rebellions（均为独角兽）、DeepX、HyperAccel、Sapeon 及三星 Exynos 系列 NPU；三星与 SK 海力士合计占全球 DRAM 市场约 70%、NAND 约 50%、存储整体约 65.6%。
- **研究空白**：现有工作多分别讨论量化、UMA、PIM 或产业竞争优势，缺少把"架构协同"与"资源禀赋/约束"放在同一分析框架中的研究——尤其缺少以土地与电力硬约束为起点的论证。

## 3 研究方法 / Methodology / 연구 방법 / 研究方法

本文采用定性、解释性的立场论文方法，三段式论证：

1. **瓶颈—机制映射（H1）**：将推理链路拆为容量、带宽、数据搬移、算子能效四层，检视 BNN（+1/-1 二值）、UMA、PIM 的作用机制与互补性。
2. **约束—禀赋匹配（H2）**：先以国土、电力、数据中心容量、GPU 存量等硬数据确立"规模约束"，再以存储份额、HBM-PIM、NPU 生态确立"效率禀赋"，检验二者的匹配度。
3. **派生问题枚举（4.3）**：从电力与土地两个硬约束出发，逐层推导其引发的次生问题（电网、水、社会接受度、电源结构等），共九项，用以论证"堆卡"路线的受限。
4. **反论点检验与验证路径**：对每个假设提出最强反对意见，并给出可操作的实证检验方案。

数据边界：所有量化数据于 2026-12-14 联网核实，来源见参考文献。

## 4 研究结果 / Results / 연구 결과 / 研究結果

### 4.1 H1 架构层 / H1 Architecture / H1 아키텍처 / H1 アーキテクチャ

| 瓶颈层 | BNN（+1/-1 二值） | UMA | PIM | 说明 |
| --- | --- | --- | --- | --- |
| 模型体积 / 容量 | ★★★ | — | — | BNN 二值使 2B 模型约 0.4GB，100B 可在单 CPU 运行 |
| 内存带宽 | ★★★ | ★★ | ★★★ | 位宽骤降 + 共享池 + 就地计算，三管齐下 |
| 数据搬移 | — | ★★★ | ★★★ | UMA 消除 CPU↔加速器拷贝；PIM 消除片外访存 |
| 算子能效 | ★★ | ★ | ★★★ | 位运算替代 MAC；PIM 在数据处计算 |

结论：三者作用于**不同**瓶颈层，重叠集中在带宽（且是正向叠加）。H1 成立——真正该优化的不是峰值算力，而是带宽与数据搬运。BNN 实测数据：x86 CPU 加速 2.37–6.17×、能耗降 71.9–82.2%；ARM CPU 加速 1.37–5.07×、能耗降 55–70%；单 CPU 运行 100B 模型达 5–7 token/s。

### 4.2 H2 产业层 / H2 Industry / H2 산업 / H2 産業

**规模约束（硬数据）**

| 指标 | 韩国 | 中国 | 美国 |
| --- | --- | --- | --- |
| 国土面积 | 10.05 万 km² | 956 万（韩国约 1/95） | 983 万（约 1/98） |
| 数据中心容量 2025 | 1.3 GW | 24–32 GW | 58 GW（韩国约 1/45） |
| GPU 存量 | 4.5 万张 | 42 个万卡集群 | 200 万张+ |
| 规划上限 | 18.4 GW（2035） | — | — |

**效率禀赋**

- 存储芯片全球份额约 **65.6%**（2025）；DRAM 三星 37.1% + SK 海力士 33.1% ≈ 70%；NAND 韩国企业约 50%。
- HBM：SK 海力士 57%（2025Q3），三星 22%——具备把 PIM 与 HBM 整合的产业条件。
- NPU 生态：FuriosaAI、Rebellions（独角兽）、DeepX、HyperAccel、Sapeon、三星 Exynos 2600（2nm，NPU 性能 +113%）。

**匹配结论**：韩国在规模上受限（1/95 土地、1/45 容量），却握有全球最强的存储与 PIM 产业条件——这正对应 H1 中"带宽与数据搬运"这一真正的瓶颈层。H2 成立：效率路线不是偏好，而是其在规模不可达条件下的可行解。

### 4.3 电力与土地派生问题 / Derived Problems / 파생 문제 / 派生問題

从"国土 1/95、电力有硬顶"这两个事实出发，可以推导出九个相互关联的问题。它们共同说明：韩国复制"堆卡"战略不只是昂贵，而且受到结构性限制。

| # | 问题 | 机制 | 证据 |
| --- | --- | --- | --- |
| 1 | **国土面积硬约束** | 10.05 万 km²，是中美的 1/95；无战略纵深 | 世界银行 2023 |
| 2 | **无"西电东送"式腾挪空间** | 中国可靠西部廉价电与土地建数据中心，韩国没有对等腹地 | 对比分析 |
| 3 | **首都圈过度集中** | 61.54% 数据中心挤在首都圈（首尔 29.67%、京畿 27.47%），土地与邻避压力叠加 | 韩国数据中心联合会 2025 |
| 4 | **电力总量硬顶** | AI 数据中心 18.4GW + 半导体集群 20GW = 38.4GW ≈ 2025 总发电 596TWh 的 40–50%；需求为 24h 基荷 | 韩国能源经济研究院 |
| 5 | **电源结构矛盾** | 政策倾向减核/可再生能源约 10.5%，而 AI 需要稳定基荷；核电审批反复 | 韩媒 2025 |
| 6 | **可再生能源成本劣势** | 太阳能 LCOE 约 98 美元/MWh，全球均值约 35 美元 | 韩媒 2025 |
| 7 | **输电网滞后** | 《电力供需基本计划》54 个输电项目中 30 个推迟 | 韩媒 2025 |
| 8 | **用水与冷却** | 数据中心冷却耗水，与半导体集群争水，山地地形限制选址 | 综合分析 |
| 9 | **规模天花板与兑现风险** | 18.4GW 达峰仍仅约美国 1/3；且依赖电力、土地、芯片、资本四重到位，规划不确定 | 对比分析 |

**推论**：问题 1–3 属土地维度，4–8 属电力维度，9 是综合结果。任何一条单独看都可缓解，但九条叠加构成结构性约束——这正是对手（中美）用规模解决的问题，韩国难以用规模解决。

## 5 讨论 / Discussion / 논의 / 考察

**对 H1 的反论点**：BNN 二值的"几乎无损"性能目前主要在 2B 级模型与特定基准上验证，向更大模型与复杂推理任务的泛化仍未证实；PIM 的编程模型与生态成熟度远低于 GPU；UMA 的共享带宽在 CPU 与 NPU 同时高负载时可能争用。这些不推翻 H1，但限定了它的适用边界。

**对 H2 的反论点**：
1. 韩国规划 18.4GW 本身说明它在用规模追赶，且已获 26 万张 GPU 承诺——如果规划兑现，"规模不可行"会被削弱。回应：即使达峰仍约为美国 1/3，且需吃掉全国近半电力，结构上依旧不利；规划兑现存疑。
2. 存储份额高 ≠ 自动转化为推理效率优势，需要 PIM 与 NPU 的系统级整合与软件栈支持。
3. 国土小并不必然导致算力小——新加坡国土远小于韩国却是数据中心重镇。回应：新加坡依赖进口电力与极佳网络枢纽地位，韩国不具备同等条件，且韩国用电结构以制造业与半导体为主，竞争更尖锐。

**局限**：无实测基准；部分产业与能源数据来自二手来源；未量化"效率路线"的相对收益。

**验证路径**：（1）在同一硬件上对比 FP16 / INT8 / BNN（+1/-1 二值）的精度、吞吐、能耗；（2）在有/无 PIM 与 UMA 的平台上测数据搬移能耗；（3）用韩国实际电价、土地、电网数据建立规模上限模型；（4）对比韩国与新加坡/日本的资源禀赋差异。

## 6 结论 / Conclusion / 결론 / 結論

本文论证：在推理成为主要负载、瓶颈转向带宽与能效的背景下，BNN（+1/-1 二值）、UMA 与 PIM 的协同覆盖了真正的瓶颈层（H1）。对韩国而言，这不是"效率偏好"而是"规模受限"的必然结果：1/95 的国土、1/45 的数据中心容量、40–50% 的电力占用上限，加上九项派生问题，使"堆卡"战略结构性受限；而其 65.6% 的存储份额、HBM-PIM 能力与 NPU 生态恰好匹配效率路线（H2）。本文把这一逻辑称为**约束驱动的非对称竞争**：不在对手的主战场竞争，而在自身禀赋所在的战场建立壁垒。结论为待实证检验的命题，需以基准测试与资源上限模型进一步验证。

## 参考文献 / References / 참고문헌 / 参考文献

> 引用格式：GB/T 7714 风格。

[1] Courbariaux M, Hubara I, Soudry D, et al. Binarized neural networks[C]//NIPS. 2016.

[2] Rastegari M, Ordonez V, Redmon J, et al. XNOR-Net: ImageNet classification using binary convolutional neural networks[C]//ECCV. 2016.

[3] Jacob B, Kligys S, Chen B, et al. Quantization and training of neural networks for efficient integer-arithmetic-only inference[C]//CVPR. 2018.

[4] Ma S, Wang H, Ma L, et al. The era of 1-bit LLMs: All large language models are in 1.58 bits[J]. arXiv:2402.17764, 2024.

[5] Microsoft. BitNet b1.58 2B4T technical report[R]. 2025.

[6] Microsoft. bitnet.cpp: official inference framework for 1-bit LLMs[EB/OL]. 2024.

[7] Sze V, Chen Y H, Yang T J, et al. Efficient processing of deep neural networks: a tutorial and survey[J]. Proceedings of the IEEE, 2017, 105(12): 2295-2329.

[8] Chen Y H, Krishna T, Emer J S, et al. Eyeriss: an energy-efficient reconfigurable accelerator for CNNs[J]. IEEE JSSC, 2017, 52(1): 127-138.

[9] Samsung Electronics. HBM-PIM / AXDIMM technical overview[EB/OL].

[10] Samsung SDS. PAISE: PIM-accelerated inference scheduling engine for Transformer-based LLM[C]//IEEE HPCA. 2025.

[11] SK hynix. PIM and emerging memory research[EB/OL]. research.skhynix.com.

[12] TrendForce / CFM. DRAM/NAND/HBM market share, 2025Q3–Q4[EB/OL].

[13] NABO / Korea Development Bank. Korea's semiconductor competitiveness by segment[R]. 2025.

[14] Korea Ministry of Trade, Industry and Energy. 11th Basic Plan for Electricity Supply and Demand (2024–2038)[R].

[15] Korea Energy Economics Institute. Power demand from AI data centers and semiconductor clusters[R]. 2025.

[16] NVIDIA. Korea AI infrastructure partnership, 260,000 GPUs[EB/OL]. 2025.

[17] 中国信息通信研究院. 人工智能算力基础设施赋能研究报告[R]. 2025.

[18] 朝鲜日报 / 中央日报. 韩国高校 AI 电力短缺与输电项目延迟报道[N]. 2025.

---

## 附录 / Appendix / 부록 / 付録

<details>
<summary>术语对照表 / Glossary / 용어 대조표 / 用語対照表</summary>

| 中文 | English | 한국어 | 日本語 |
| --- | --- | --- | --- |
| BNN（+1/-1 二值） | BNN (+1/-1 binary) | BNN(+1/-1 이진) | BNN（+1/-1 二値） |
| 统一内存架构 | Unified Memory Architecture | 통합 메모리 아키텍처 | 統合メモリアーキテクチャ |
| 存内计算 | Processing-in-Memory | 인메모리 연산 | インメモリ演算 |
| 内存中心推理 | Memory-centric inference | 메모리 중심 추론 | メモリ中心推論 |
| 规模结构性劣势 | Structural scale disadvantage | 구조적 규모 열위 | 構造的規模劣位 |
| 非对称竞争 | Asymmetric competition | 비대칭 경쟁 | 非対称競争 |
| 约束驱动创新 | Constraint-driven innovation | 제약 기반 혁신 | 制約駆動イノベーション |

</details>

<details>
<summary>核查数据来源 / Verified sources / 확인 출처 / 確認済み出典</summary>

- 国土：World Bank AG.SRF.TOTL.K2（韩国 100,450 km²，中国 9,562,910，美国 9,831,510，2023）
- 存储份额：2025 年韩国存储芯片全球份额 65.6%；DRAM 三星 37.1% / SK 33.1%（4Q25）；HBM SK 57% / 三星 22%（3Q25）
- GPU 与电力：韩国存量 4.5 万张→承诺 26 万张；26 万张需约 1GW 新增电力
- 数据中心容量：韩国 1.3GW（2025 末），美国约 58GW，中国 24–32GW
- 电力规划：AI DC 18.4GW + 半导体集群 20GW ≈ 2025 发电量 596TWh 的 40–50%
- 集中度：韩国 61.54% 数据中心位于首都圈（韩国数据中心联合会，2025）

</details>

---

<!-- TODO / 待办
- [ ] 实测基准：FP16 / INT8 / BNN（+1/-1 二值）的精度、吞吐、能耗
- [ ] 建立韩国资源上限模型
- [ ] 确认最终语言集合与作者信息
-->


</details>

<details>
<summary>English</summary>

## 文档信息 / Document Info

| 项目 / Item | 内容 / Content |
| --- | --- |
| 作者 / Author | Fuka |
| 日期 / Date | 2026-12-14 |
| 版本 / Version | v0.3 — 基于事实核查的论证重构 |
| 类型 / Type | 立场论文 / Position Paper |
| 语言 / Languages | 中文 · English · 한국어 · 日本語 |
| 学科领域 / Field | 计算机体系结构 · 高效机器学习 · 半导体产业与能源政策分析 |
| 数据状态 / Data status | 核心数据已联网核实 |

---

## 使用说明 / How to Use / 사용 방법 / 使い方

- **English**: Position paper built on two hypotheses (H1, H2). Quantitative data verified online on 2026-12-14; sources in References.

---

## 目录 / Table of Contents

- [标题 / Title](#标题--title)
- [摘要 / Abstract](#摘要--abstract)
- [关键词 / Keywords](#关键词--keywords)
- [1 引言 / Introduction](#1-引言--introduction)
- [2 相关工作与文献综述 / Related Work](#2-相关工作与文献综述--related-work)
- [3 研究方法 / Methodology](#3-研究方法--methodology)
- [4 研究结果 / Results](#4-研究结果--results)
  - [4.1 H1 架构层](#41-h1-架构层--h1-architecture)
  - [4.2 H2 产业层](#42-h2-产业层--h2-industry)
  - [4.3 电力与土地派生问题](#43-电力与土地派生问题--derived-problems)
- [5 讨论 / Discussion](#5-讨论--discussion)
- [6 结论 / Conclusion](#6-结论--conclusion)
- [参考文献 / References](#参考文献--references)
- [附录 / Appendix](#附录--appendix)

---

# 论文正文 / Main Text

## 标题 / Title

Binary Neural Networks (BNN) and Unified Memory Architecture: Dual Cores of Memory-Centric Inference and South Korea's Asymmetric Strategy

## 摘要 / Abstract

We advance two hypotheses. **H1 (architecture)**: BNN (+1/-1 binary), unified memory architecture (UMA), and processing-in-memory (PIM) form a viable memory-centric inference solution — acting respectively on model size and bandwidth demand, data-movement overhead, and the memory wall itself, thus covering the true bottlenecks (bandwidth and energy) rather than raw compute. **H2 (industry)**: South Korea is less "suited to" than "driven toward" this route: its land area is roughly 1/95 that of China or the US, its data-center capacity about 1/45 of the US, and its planned 18.4 GW of AI data centers plus 20 GW of semiconductor clusters amount to 40–50% of national electricity generation in 2025. Unable to compete on scale, the efficiency route becomes its viable path — and Korea holds ~65.6% of global memory-chip share, HBM-PIM capability, and a dense NPU ecosystem, precisely the endowment that path requires. We enumerate nine problems derived from power and land constraints, argue the structural limits of a "more GPUs" strategy in Korea, and provide validation paths and counterarguments.

## 关键词 / Keywords

BNN Binary Quantization; Unified Memory Architecture; Processing-in-Memory; Memory-Centric Inference; Structural Scale Disadvantage; Power Constraint; Asymmetric Competition; Korean Semiconductor

## 1 引言 / Introduction / 서론 / はじめに

- **Background**: AI inference is approaching physical limits. The US held ~58 GW of data-center capacity and over 2 million GPUs in 2025; China built 42 ten-thousand-GPU clusters and ~1590 EFLOPS of intelligent compute. Meanwhile the workload mix is shifting from training toward inference (about 60% in China), and inference is bound by memory bandwidth and energy, not peak FLOPS.
- **Problem**: For a country with structural ceilings in land, power, water, and grid, is copying the "more GPUs" strategy feasible? If constrained, is there an alternative that maximizes inference per unit resource through architecture–algorithm co-design?
- **Significance**: This is not only about Korea. It tests a general proposition: can an actor structurally limited in the scale race achieve asymmetric competition by changing the battlefield? Korea is the extreme case.
- **Research questions**:
  - RQ1: Do low-bit quantization, UMA, and PIM cover the true bottleneck layers and complement each other?
  - RQ2: Do Korea's power and land constraints structurally block a scale-based strategy?
  - RQ3: Does Korea's memory-industry endowment defensibly match the efficiency route?
- **Structure**: Section 2 reviews; Section 3 method; Section 4 H1/H2 and nine derived problems; Section 5 counterarguments; Section 6 conclusion.

## 2 相关工作与文献综述 / Related Work / 관련 연구 / 関連研究

- **BNN binary quantization**: BNN (+1/-1 binary) uses binary weights with bitwise operations, sharply cutting size and energy. The key is that accuracy comes from **training from scratch** rather than post-training quantization (PTQ). This has been validated on a 2B model: under blind evaluation its outputs are nearly indistinguishable from a normally trained model — without being told, an observer would judge them completely identical. Of course, once told it is 1-bit trained, people tend to assume it is worse a priori; but this is merely a **psychological factor** — in actual performance the two are almost the same, i.e. nearly lossless.
- **Unified Memory Architecture (UMA)**: CPU, GPU, and NPU share one physical address space, eliminating PCIe copies. Apple Silicon is the canonical case; for on-device LLM inference, capacity determines whether a model fits and bandwidth determines token speed.
- **Processing-in-Memory (PIM)**: MAC units integrated inside DRAM/HBM execute compute where data resides, cutting off-die movement energy. Samsung HBM-PIM and AXDIMM are representatives; Samsung SDS's PAISE (HPCA 2025) couples Transformer inference scheduling with PIM, reporting 48.3% speedup and 11.5% power reduction.
- **NPUs and Korean industry**: Korea hosts FuriosaAI, Rebellions (both unicorns), DeepX, HyperAccel, Sapeon, and Samsung's Exynos NPUs; Samsung plus SK hynix hold ~70% of DRAM, ~50% of NAND, and ~65.6% of memory overall.
- **Gap**: Prior work treats quantization, UMA, PIM, or industrial advantage separately. Few studies place architectural co-design and resource endowment/constraint in one frame — especially few starting from hard land and power limits.

## 3 研究方法 / Methodology / 연구 방법 / 研究方法

We use a qualitative, interpretive position-paper method in three steps:

1. **Bottleneck–mechanism mapping (H1)**: Decompose inference into capacity, bandwidth, data movement, and operator energy; examine BNN (+1/-1 binary), UMA, and PIM mechanisms and complementarity.
2. **Constraint–endowment matching (H2)**: Establish "scale constraints" with hard data (land, power, data-center capacity, GPU stock), then establish "efficiency endowment" (memory share, HBM-PIM, NPU ecosystem), and test the fit.
3. **Derived-problem enumeration (4.3)**: From the two hard constraints of power and land, derive nine secondary problems (grid, water, social acceptance, generation mix, etc.) to argue the limits of a scale-based route.
4. **Counterargument and validation**: State the strongest objections and provide actionable empirical tests.

Data boundary: all quantitative data verified online on 2026-12-14; sources listed in References.

## 4 研究结果 / Results / 연구 결과 / 研究結果

### 4.1 H1 架构层 / H1 Architecture / H1 아키텍처 / H1 アーキテクチャ

| Bottleneck | BNN (+1/-1 binary) | UMA | PIM | Note |
| --- | --- | --- | --- | --- |
| Model size / capacity | ★★★ | — | — | BNN binary: 2B model ≈ 0.4 GB; 100B runs on one CPU |
| Memory bandwidth | ★★★ | ★★ | ★★★ | Fewer bits + shared pool + in-place compute |
| Data movement | — | ★★★ | ★★★ | UMA removes CPU↔accelerator copies; PIM removes off-die access |
| Operator energy | ★★ | ★ | ★★★ | Bitwise ops replace MAC; PIM computes where data sits |

Conclusion: the three act on **distinct** bottleneck layers, overlapping only on bandwidth (productively). H1 holds — the real optimization target is bandwidth and movement, not peak FLOPS. BNN measured results: x86 CPU 2.37–6.17× faster, 71.9–82.2% less energy; ARM 1.37–5.07×, 55–70% less energy; 100B model at 5–7 tokens/s on one CPU.

### 4.2 H2 产业层 / H2 Industry / H2 산업 / H2 産業

**Scale constraints (hard data)**

| Metric | Korea | China | US |
| --- | --- | --- | --- |
| Land area | 100,450 km² | 9.56 M (Korea ≈ 1/95) | 9.83 M (≈ 1/98) |
| Data-center capacity 2025 | 1.3 GW | 24–32 GW | 58 GW (Korea ≈ 1/45) |
| GPU stock | 45,000 | 42 ten-k GPU clusters | 2 M+ |
| Planned ceiling | 18.4 GW (2035) | — | — |

**Efficiency endowment**

- ~**65.6%** of global memory-chip share (2025); DRAM Samsung 37.1% + SK hynix 33.1% ≈ 70%; Korean NAND ~50%.
- HBM: SK hynix 57% (2025Q3), Samsung 22% — conditions to integrate PIM with HBM.
- NPU ecosystem: FuriosaAI, Rebellions (unicorns), DeepX, HyperAccel, Sapeon, Samsung Exynos 2600.

**Conclusion**: Korea is constrained in scale yet holds the world's strongest memory and PIM industrial base — precisely matching the "bandwidth and data movement" bottleneck in H1. H2 holds: efficiency is not a preference but a viable solution where scale is out of reach.

### 4.3 电力与土地派生问题 / Derived Problems / 파생 문제 / 派生問題

From two facts — land at 1/95 and a hard power ceiling — nine linked problems follow. Together they show that copying a "more GPUs" strategy is not merely expensive but structurally constrained for Korea.

| # | Problem | Mechanism | Evidence |
| --- | --- | --- | --- |
| 1 | **Hard land ceiling** | 100,450 km², ~1/95 of China/US; no strategic depth | World Bank 2023 |
| 2 | **No "west-to-east power" option** | China can build on cheap western land/power; Korea has no equivalent hinterland | Comparative analysis |
| 3 | **Capital-region overconcentration** | 61.54% of data centers in Seoul metro (Seoul 29.67%, Gyeonggi 27.47%), compounding land and NIMBY pressure | Korea Data Center Association 2025 |
| 4 | **Generation ceiling** | 18.4 GW AI DC + 20 GW semiconductor clusters = 38.4 GW ≈ 40–50% of 596 TWh generation in 2025; 24h baseload demand | KEEI |
| 5 | **Generation-mix conflict** | Policy leans away from nuclear; renewables only ~10.5%, while AI needs stable baseload; reactor approvals delayed | Korean press 2025 |
| 6 | **Renewable cost penalty** | Solar LCOE ~$98/MWh vs global ~$35 | Korean press 2025 |
| 7 | **Transmission lag** | 30 of 54 transmission projects in the Basic Plan delayed | Korean press 2025 |
| 8 | **Water and cooling** | Cooling water competes with semiconductor clusters; mountainous terrain limits siting | Synthesis |
| 9 | **Scale ceiling & delivery risk** | Even 18.4 GW is ~1/3 of the US; depends on four conditions (power, land, chips, capital) materializing | Comparative analysis |

**Implication**: 1–3 are land-dimension, 4–8 power-dimension, 9 the combined outcome. Each alone is manageable; together they form a structural constraint — what the US and China solve with scale, Korea cannot.

## 5 讨论 / Discussion / 논의 / 考察

**Objections to H1**: The "nearly lossless" performance of BNN (+1/-1 binary) is so far validated mainly at ~2B scale and specific benchmarks; generalization to larger models and complex reasoning is unproven. PIM's programming model and ecosystem lag GPUs; UMA's shared bandwidth may contend under simultaneous CPU/NPU load. These bound rather than refute H1.

**Objections to H2**:
1. Korea's 18.4 GW plan and 260k-GPU commitment show it is in fact chasing scale. Reply: even at ceiling it is ~1/3 of the US and would consume nearly half national power; the plan's delivery is uncertain.
2. High memory share does not automatically become inference efficiency; system-level PIM/NPU integration and software stacks are required.
3. Small land does not necessarily mean small compute — Singapore is far smaller yet a data-center hub. Reply: Singapore imports power and is a network hub; Korea lacks both, and its power is contested by manufacturing and semiconductors.

**Limitations**: no benchmark measurements; some industry/energy data are secondary; the relative gain of the efficiency route is not quantified.

**Validation**: (1) compare FP16/INT8/BNN (+1/-1 binary) on identical hardware; (2) measure movement energy with/without PIM/UMA; (3) build a scale-ceiling model from Korean power/land/grid data; (4) compare Korea with Singapore/Japan endowments.

## 6 结论 / Conclusion / 결론 / 結論

We argue that as inference becomes the dominant workload and the bottleneck shifts to bandwidth and energy, BNN (+1/-1 binary), UMA, and PIM jointly cover the true bottleneck layers (H1). For Korea this is not an "efficiency preference" but the consequence of "scale constraints": land at 1/95, data-center capacity at 1/45, a 40–50% power ceiling, and nine derived problems structurally limit a more-GPUs strategy — while its 65.6% memory share, HBM-PIM capability, and NPU ecosystem match the efficiency route (H2). We call this **constraint-driven asymmetric competition**: avoiding the opponent's battlefield and building advantage where one's own endowment lies. Conclusions remain testable propositions pending benchmarks and resource-ceiling modeling.

## 参考文献 / References / 참고문헌 / 参考文献

> 引用格式：GB/T 7714 风格。

[1] Courbariaux M, Hubara I, Soudry D, et al. Binarized neural networks[C]//NIPS. 2016.

[2] Rastegari M, Ordonez V, Redmon J, et al. XNOR-Net: ImageNet classification using binary convolutional neural networks[C]//ECCV. 2016.

[3] Jacob B, Kligys S, Chen B, et al. Quantization and training of neural networks for efficient integer-arithmetic-only inference[C]//CVPR. 2018.

[4] Ma S, Wang H, Ma L, et al. The era of 1-bit LLMs: All large language models are in 1.58 bits[J]. arXiv:2402.17764, 2024.

[5] Microsoft. BitNet b1.58 2B4T technical report[R]. 2025.

[6] Microsoft. bitnet.cpp: official inference framework for 1-bit LLMs[EB/OL]. 2024.

[7] Sze V, Chen Y H, Yang T J, et al. Efficient processing of deep neural networks: a tutorial and survey[J]. Proceedings of the IEEE, 2017, 105(12): 2295-2329.

[8] Chen Y H, Krishna T, Emer J S, et al. Eyeriss: an energy-efficient reconfigurable accelerator for CNNs[J]. IEEE JSSC, 2017, 52(1): 127-138.

[9] Samsung Electronics. HBM-PIM / AXDIMM technical overview[EB/OL].

[10] Samsung SDS. PAISE: PIM-accelerated inference scheduling engine for Transformer-based LLM[C]//IEEE HPCA. 2025.

[11] SK hynix. PIM and emerging memory research[EB/OL]. research.skhynix.com.

[12] TrendForce / CFM. DRAM/NAND/HBM market share, 2025Q3–Q4[EB/OL].

[13] NABO / Korea Development Bank. Korea's semiconductor competitiveness by segment[R]. 2025.

[14] Korea Ministry of Trade, Industry and Energy. 11th Basic Plan for Electricity Supply and Demand (2024–2038)[R].

[15] Korea Energy Economics Institute. Power demand from AI data centers and semiconductor clusters[R]. 2025.

[16] NVIDIA. Korea AI infrastructure partnership, 260,000 GPUs[EB/OL]. 2025.

[17] 中国信息通信研究院. 人工智能算力基础设施赋能研究报告[R]. 2025.

[18] 朝鲜日报 / 中央日报. 韩国高校 AI 电力短缺与输电项目延迟报道[N]. 2025.

---

## 附录 / Appendix / 부록 / 付録

<details>
<summary>术语对照表 / Glossary / 용어 대조표 / 用語対照表</summary>

| 中文 | English | 한국어 | 日本語 |
| --- | --- | --- | --- |
| BNN（+1/-1 二值） | BNN (+1/-1 binary) | BNN(+1/-1 이진) | BNN（+1/-1 二値） |
| 统一内存架构 | Unified Memory Architecture | 통합 메모리 아키텍처 | 統合メモリアーキテクチャ |
| 存内计算 | Processing-in-Memory | 인메모리 연산 | インメモリ演算 |
| 内存中心推理 | Memory-centric inference | 메모리 중심 추론 | メモリ中心推論 |
| 规模结构性劣势 | Structural scale disadvantage | 구조적 규모 열위 | 構造的規模劣位 |
| 非对称竞争 | Asymmetric competition | 비대칭 경쟁 | 非対称競争 |
| 约束驱动创新 | Constraint-driven innovation | 제약 기반 혁신 | 制約駆動イノベーション |

</details>

<details>
<summary>核查数据来源 / Verified sources / 확인 출처 / 確認済み出典</summary>

- 国土：World Bank AG.SRF.TOTL.K2（韩国 100,450 km²，中国 9,562,910，美国 9,831,510，2023）
- 存储份额：2025 年韩国存储芯片全球份额 65.6%；DRAM 三星 37.1% / SK 33.1%（4Q25）；HBM SK 57% / 三星 22%（3Q25）
- GPU 与电力：韩国存量 4.5 万张→承诺 26 万张；26 万张需约 1GW 新增电力
- 数据中心容量：韩国 1.3GW（2025 末），美国约 58GW，中国 24–32GW
- 电力规划：AI DC 18.4GW + 半导体集群 20GW ≈ 2025 发电量 596TWh 的 40–50%
- 集中度：韩国 61.54% 数据中心位于首都圈（韩国数据中心联合会，2025）

</details>

---

<!-- TODO / 待办
- [ ] 实测基准：FP16 / INT8 / BNN（+1/-1 二值）的精度、吞吐、能耗
- [ ] 建立韩国资源上限模型
- [ ] 确认最终语言集合与作者信息
-->


</details>

<details>
<summary>한국어 Korean</summary>

## 文档信息 / Document Info

| 项目 / Item | 内容 / Content |
| --- | --- |
| 作者 / Author | Fuka |
| 日期 / Date | 2026-12-14 |
| 版本 / Version | v0.3 — 基于事实核查的论证重构 |
| 类型 / Type | 立场论文 / Position Paper |
| 语言 / Languages | 中文 · English · 한국어 · 日本語 |
| 学科领域 / Field | 计算机体系结构 · 高效机器学习 · 半导体产业与能源政策分析 |
| 数据状态 / Data status | 核心数据已联网核实 |

---

## 使用说明 / How to Use / 사용 방법 / 使い方

- **한국어**: 본고는 H1, H2 두 가설을 중심으로 전개하는 입장 논문이다. 정량 데이터는 2026-12-14에 온라인 확인하였으며 출처는 참고문헌에 있다.

---

## 目录 / Table of Contents

- [标题 / Title](#标题--title)
- [摘要 / Abstract](#摘要--abstract)
- [关键词 / Keywords](#关键词--keywords)
- [1 引言 / Introduction](#1-引言--introduction)
- [2 相关工作与文献综述 / Related Work](#2-相关工作与文献综述--related-work)
- [3 研究方法 / Methodology](#3-研究方法--methodology)
- [4 研究结果 / Results](#4-研究结果--results)
  - [4.1 H1 架构层](#41-h1-架构层--h1-architecture)
  - [4.2 H2 产业层](#42-h2-产业层--h2-industry)
  - [4.3 电力与土地派生问题](#43-电力与土地派生问题--derived-problems)
- [5 讨论 / Discussion](#5-讨论--discussion)
- [6 结论 / Conclusion](#6-结论--conclusion)
- [参考文献 / References](#参考文献--references)
- [附录 / Appendix](#附录--appendix)

---

# 论文正文 / Main Text

## 标题 / Title

이진 신경망(BNN)과 통합 메모리 아키텍처: 메모리 중심 추론의 이중 핵심과 한국의 비대칭 전략

## 摘要 / Abstract

본고는 두 가설을 제시한다. **H1(아키텍처)**: BNN(+1/-1 이진), 통합 메모리 아키텍처(UMA), 인메모리 연산(PIM)의 결합은 메모리 중심 추론의 실행 가능한 해이다. 세 기제는 각각 모델 크기·대역폭 수요, 데이터 이동 오버헤드, 메모리 벽 자체에 작용하여 연산력이 아닌 진정한 병목(대역폭과 에너지)을 다룬다. **H2(산업)**: 한국은 이 경로에 "적합"하기보다 "몰려가고"에 가깝다. 국토면적은 중미의 약 95분의 1, 데이터센터 용량은 미국의 약 45분의 1이며, 계획된 18.4GW AI 데이터센터와 20GW 반도체 클러스터를 합하면 2025년 국가 총발전량의 40~50%에 달한다. 규모 경쟁에서 불리한 상황에서 효율 경로는 실행 가능한 선택지가 되고, 한국의 약 65.6% 메모리 점유율, HBM-PIM 역량, 밀집된 NPU 생태계는 바로 그 경로에 필요한 부존자원이다. 본고는 전력·토지 제약에서 파생된 아홉 가지 문제를 체계적으로 열거하고, 'GPU 추가' 전략의 구조적 한계를 논증하며 검증 경로와 반론을 제시한다.

## 关键词 / Keywords

BNN 이진 양자화; 통합 메모리 아키텍처; 인메모리 연산; 메모리 중심 추론; 구조적 규모 열위; 전력 제약; 비대칭 경쟁; 한국 반도체

## 1 引言 / Introduction / 서론 / はじめに

- **연구 배경**: AI 추론은 물리적 한계에 접근하고 있다. 미국은 2025년 약 58GW 데이터센터 용량과 200만 장 이상의 GPU를 보유했고, 중국은 42개의 만카 클러스터와 약 1590 EFLOPS의 지능형 연산력을 구축했다. 동시에 워크로드는 훈련 중심에서 추론 중심으로 이동하고 있으며(중국 약 60%), 추론의 병목은 최대 연산력이 아니라 메모리 대역폭과 에너지이다.
- **문제 제기**: 토지·전력·물·전력망에서 구조적 상한이 있는 국가가 'GPU 더 늘리기' 전략을 그대로 따라 하는 것은 가능한가? 제약이 있다면, 아키텍처–알고리즘 공동 설계로 단위 자원당 추론 효율을 극대화하는 대안이 있는가?
- **연구 의의**: 본고는 한국만을 다루지 않는다. 규모 경쟁에서 구조적으로 제약된 행위자가 전장을 바꿔 비대칭 경쟁을 이룰 수 있는지라는 일반 명제를 검증한다. 한국은 그 극단적 사례이다.
- **연구 질문**:
  - RQ1: BNN 이진 양자화, UMA, PIM은 실제 병목 층을 다루며 상호 보완적인가?
  - RQ2: 한국의 전력·토지 제약은 규모 기반 전략을 구조적으로 차단하는가?
  - RQ3: 한국의 메모리 산업 부존은 효율 경로와 방어 가능하게 부합하는가?
- **논문 구성**: 2절 선행연구, 3절 방법, 4절 H1·H2 및 9개 파생 문제, 5절 반론, 6절 결론.

## 2 相关工作与文献综述 / Related Work / 관련 연구 / 関連研究

- **BNN 이진 양자화**: BNN(+1/-1 이진)은 이진 가중치와 비트 연산으로 크기·에너지를 크게 줄인다. 핵심은 정확도가 사후 양자화(PTQ)가 아니라 **처음부터의 학습**에서 나온다는 점이다. 이는 2B 모델에서 검증되었다: 블라인드 평가에서 일반 학습 모델과 거의 구분할 수 없으며, 사전에 알리지 않으면 관찰자는 두 모델이 완전히 같다고 판단한다. 물론 1비트 학습 모델이라고 알리면 사람들은 선험적으로 더 나쁘다고 가정하는 경향이 있다. 그러나 이는 단순한 **심리적 요인**일 뿐, 실제 성능은 일반 학습 모델과 거의 같아 사실상 무손실에 가깝다.
- **통합 메모리 아키텍처(UMA)**: CPU, GPU, NPU가 하나의 물리 주소 공간을 공유하여 PCIe 복사를 없앤다. Apple Silicon이 대표적이며, 온디바이스 LLM 추론에서 용량은 모델 수용 여부를, 대역폭은 토큰 속도를 결정한다.
- **인메모리 연산(PIM)**: DRAM/HBM 내부에 연산 유닛을 통합해 데이터가 있는 곳에서 MAC을 수행, 칩 외부 데이터 이동 에너지를 줄인다. 삼성 HBM-PIM과 AXDIMM이 대표이며, 삼성 SDS의 PAISE(HPCA 2025)는 Transformer 추론 스케줄링과 PIM을 결합해 48.3% 속도 향상과 11.5% 전력 절감을 보고했다.
- **NPU와 한국 산업**: 한국에는 FuriosaAI, Rebellions(모두 유니콘), DeepX, HyperAccel, Sapeon과 삼성 Exynos NPU가 있다. 삼성과 SK하이닉스는 DRAM 약 70%, NAND 약 50%, 메모리 전체 약 65.6%를 점유한다.
- **연구 공백**: 기존 연구는 양자화, UMA, PIM, 산업 우위를 각각 다룬다. 아키텍처 공동 설계와 자원 부존·제약을 하나의 틀에 담은 연구, 특히 토지·전력의 경성 제약에서 출발한 논증은 드물다.

## 3 研究方法 / Methodology / 연구 방법 / 研究方法

본고는 정성적·해석적 입장 논문 방법을 세 단계로 사용한다.

1. **병목—기제 매핑(H1)**: 추론을 용량, 대역폭, 데이터 이동, 연산 에너지의 네 층으로 분해하고 BNN(+1/-1 이진), UMA, PIM의 기제와 상보성을 검토한다.
2. **제약—부존 매칭(H2)**: 국토, 전력, 데이터센터 용량, GPU 보유량의 경성 데이터로 '규모 제약'을 확립하고, 메모리 점유율, HBM-PIM, NPU 생태계로 '효율 부존'을 확립한 뒤 부합성을 검증한다.
3. **파생 문제 열거(4.3)**: 전력과 토지라는 두 경성 제약에서 출발해 2차 문제(전력망, 물, 사회적 수용성, 전원 구성 등)를 도출한 총 아홉 항목으로 규모 기반 경로의 한계를 논증한다.
4. **반론과 검증**: 각 가설에 대한 최강의 반론을 제시하고 실행 가능한 실증 방안을 제시한다.

데이터 경계: 모든 정량 데이터는 2026-12-14에 온라인 확인하였으며, 출처는 참고문헌에 있다.

## 4 研究结果 / Results / 연구 결과 / 研究結果

### 4.1 H1 架构层 / H1 Architecture / H1 아키텍처 / H1 アーキテクチャ

| 병목 | BNN(+1/-1 이진) | UMA | PIM | 비고 |
| --- | --- | --- | --- | --- |
| 모델 크기 / 용량 | ★★★ | — | — | BNN 이진: 2B 모델 약 0.4GB, 100B 단일 CPU 실행 |
| 메모리 대역폭 | ★★★ | ★★ | ★★★ | 비트폭 감소 + 공유 풀 + 제자리 연산 |
| 데이터 이동 | — | ★★★ | ★★★ | UMA는 CPU↔가속기 복사 제거, PIM은 칩 외 접근 제거 |
| 연산 에너지 | ★★ | ★ | ★★★ | 비트 연산이 MAC 대체, PIM은 데이터 위치에서 연산 |

결론: 세 기제는 **서로 다른** 병목 층에 작용하며 대역폭에서만 겹친다(상승 효과). H1이 성립한다. 최적화 대상은 최대 연산력이 아니라 대역폭과 데이터 이동이다. BNN 실측 결과: x86 CPU 2.37~6.17배, 에너지 71.9~82.2% 절감; ARM 1.37~5.07배, 55~70% 절감; 단일 CPU에서 100B 모델 5~7 tok/s.

### 4.2 H2 产业层 / H2 Industry / H2 산업 / H2 産業

**규모 제약 (경성 데이터)**

| 지표 | 한국 | 중국 | 미국 |
| --- | --- | --- | --- |
| 국토면적 | 100,450km² | 956만(한국 약 95분의 1) | 983만(약 98분의 1) |
| 데이터센터 용량 2025 | 1.3GW | 24~32GW | 58GW(한국 약 45분의 1) |
| GPU 보유 | 4.5만 장 | 만카 클러스터 42개 | 200만 장+ |
| 계획 상한 | 18.4GW(2035) | — | — |

**효율 부존**

- 메모리 칩 세계 점유율 약 **65.6%**(2025); DRAM 삼성 37.1% + SK하이닉스 33.1% ≈ 70%; NAND 한국 기업 약 50%.
- HBM: SK하이닉스 57%(2025Q3), 삼성 22% — PIM과 HBM을 통합할 산업 조건 보유.
- FuriosaAI, Rebellions(유니콘), DeepX, HyperAccel, Sapeon, 삼성 Exynos 2600(2nm, NPU 113% 향상).

**결론**: 한국은 규모에서 제약을 받지만 세계 최강의 메모리·PIM 산업 기반을 가진다. 이는 H1의 '대역폭·데이터 이동' 병목과 정확히 부합한다. H2가 성립한다. 효율 경로는 선호가 아니라 규모가 닿지 않는 조건에서의 실행 가능해이다.

### 4.3 电力与土地派生问题 / Derived Problems / 파생 문제 / 派生問題

'국토 95분의 1'과 '전력의 경성 상한'이라는 두 사실에서 아홉 개의 연쇄 문제가 도출된다. 이는 한국이 'GPU 늘리기' 전략을 따라 하는 것이 단지 비싼 것이 아니라 구조적으로 제약됨을 보여준다.

| # | 문제 | 기제 | 근거 |
| --- | --- | --- | --- |
| 1 | **국토 경성 제약** | 100,450km², 중미의 약 95분의 1, 전략적 깊이 부족 | 세계은행 2023 |
| 2 | **'서전동송'식 여지 없음** | 중국은 저렴한 서부 전력·토지에 데이터센터를 짓지만 한국은 대체 배후지가 없음 | 비교 분석 |
| 3 | **수도권 과도한 집중** | 데이터센터의 61.54%가 수도권(서울 29.67%, 경기 27.47%), 토지·이웃 혐오 압력 중첩 | 한국데이터센터연합회 2025 |
| 4 | **발전량 경성 상한** | AI 데이터센터 18.4GW + 반도체 클러스터 20GW = 38.4GW ≈ 2025 총발전 596TWh의 40~50%, 24시간 기저부하 | 한국에너지경제연구원 |
| 5 | **전원 구성 모순** | 감핵 기조, 신재생 약 10.5%에 불과하나 AI는 안정적 기저부하 필요, 원자력 인가 지연 | 한국 언론 2025 |
| 6 | **신재생 비용 열위** | 태양광 LCOE 약 98달러/MWh, 세계 평균 약 35달러 | 한국 언론 2025 |
| 7 | **송전망 지연** | 전력수급기본계획 54개 송전 프로젝트 중 30개 지연 | 한국 언론 2025 |
| 8 | **용수·냉각** | 냉각 용수가 반도체 클러스터와 경쟁, 산악 지형이 입지 제한 | 종합 분석 |
| 9 | **규모 천장과 이행 위험** | 18.4GW 달성해도 미국의 약 3분의 1, 전력·토지·칩·자본 4중 충족에 의존 | 비교 분석 |

**함의**: 1~3은 토지 차원, 4~8은 전력 차원, 9는 결합 결과이다. 각각은 완화 가능하나 아홉 개가 겹쳐 구조적 제약을 이룬다. 미국과 중국이 규모로 푸는 문제를 한국은 규모로 풀기 어렵다.

## 5 讨论 / Discussion / 논의 / 考察

**H1에 대한 반론**: BNN(+1/-1 이진)의 '거의 무손실' 성능은 주로 2B 규모와 특정 벤치마크에서 검증되었으며, 대규모 모델·복잡한 추론으로의 일반화는 입증되지 않았다. PIM의 프로그래밍 모델과 생태계는 GPU보다 미숙하고, CPU·NPU 동시 고부하 시 UMA 공유 대역폭이 경합할 수 있다. 이는 H1을 반박하기보다 적용 경계를 설정한다.

**H2에 대한 반론**:
1. 한국의 18.4GW 계획과 26만 장 GPU 약속은 오히려 규모 추구를 보여준다. 반박: 달성해도 미국의 약 3분의 1이며 국가 전력의 거의 절반을 소모하고, 이행도 불확실하다.
2. 높은 메모리 점유율이 자동으로 추론 효율 우위로 이어지지는 않으며, PIM·NPU의 시스템 통합과 소프트웨어 스택이 필요하다.
3. 국토가 작다고 연산력이 반드시 작은 것은 아니다. 싱가포르는 훨씬 작지만 데이터센터 허브다. 반박: 싱가포르는 전력을 수입하고 네트워크 허브 지위를 가진다. 한국은 둘 다 갖추지 못했고 전력이 제조업·반도체와 경합한다.

**한계**: 실측 벤치마크 없음, 일부 산업·에너지 데이터는 2차 출처, 효율 경로의 상대 이득 미정량화.

**검증 경로**: (1) 동일 하드웨어에서 FP16/INT8/BNN(+1/-1 이진) 비교; (2) PIM·UMA 유무에 따른 데이터 이동 에너지 측정; (3) 한국 전력·토지·전력망 데이터로 규모 상한 모델링; (4) 한국과 싱가포르·일본의 부존 비교.

## 6 结论 / Conclusion / 결론 / 結論

본고는 추론이 주된 워크로드가 되고 병목이 대역폭과 에너지로 이동한 상황에서 BNN(+1/-1 이진), UMA, PIM의 결합이 진정한 병목 층을 다룬다고 논증했다(H1). 한국에 이는 '효율 선호'가 아니라 '규모 제약'의 귀결이다: 95분의 1의 국토, 45분의 1의 데이터센터 용량, 40~50%의 전력 상한, 아홉 개의 파생 문제가 'GPU 늘리기' 전략을 구조적으로 제약한다. 반면 65.6%의 메모리 점유율, HBM-PIM 역량, NPU 생태계는 효율 경로와 정확히 부합한다(H2). 이를 **제약 기반 비대칭 경쟁**이라 부른다: 상대의 전장에서 경쟁하지 않고 자신의 부존이 있는 전장에서 진입장벽을 구축하는 것이다. 결론은 벤치마크와 자원 상한 모델링을 기다리는 명제이다.

## 参考文献 / References / 참고문헌 / 参考文献

> 引用格式：GB/T 7714 风格。

[1] Courbariaux M, Hubara I, Soudry D, et al. Binarized neural networks[C]//NIPS. 2016.

[2] Rastegari M, Ordonez V, Redmon J, et al. XNOR-Net: ImageNet classification using binary convolutional neural networks[C]//ECCV. 2016.

[3] Jacob B, Kligys S, Chen B, et al. Quantization and training of neural networks for efficient integer-arithmetic-only inference[C]//CVPR. 2018.

[4] Ma S, Wang H, Ma L, et al. The era of 1-bit LLMs: All large language models are in 1.58 bits[J]. arXiv:2402.17764, 2024.

[5] Microsoft. BitNet b1.58 2B4T technical report[R]. 2025.

[6] Microsoft. bitnet.cpp: official inference framework for 1-bit LLMs[EB/OL]. 2024.

[7] Sze V, Chen Y H, Yang T J, et al. Efficient processing of deep neural networks: a tutorial and survey[J]. Proceedings of the IEEE, 2017, 105(12): 2295-2329.

[8] Chen Y H, Krishna T, Emer J S, et al. Eyeriss: an energy-efficient reconfigurable accelerator for CNNs[J]. IEEE JSSC, 2017, 52(1): 127-138.

[9] Samsung Electronics. HBM-PIM / AXDIMM technical overview[EB/OL].

[10] Samsung SDS. PAISE: PIM-accelerated inference scheduling engine for Transformer-based LLM[C]//IEEE HPCA. 2025.

[11] SK hynix. PIM and emerging memory research[EB/OL]. research.skhynix.com.

[12] TrendForce / CFM. DRAM/NAND/HBM market share, 2025Q3–Q4[EB/OL].

[13] NABO / Korea Development Bank. Korea's semiconductor competitiveness by segment[R]. 2025.

[14] Korea Ministry of Trade, Industry and Energy. 11th Basic Plan for Electricity Supply and Demand (2024–2038)[R].

[15] Korea Energy Economics Institute. Power demand from AI data centers and semiconductor clusters[R]. 2025.

[16] NVIDIA. Korea AI infrastructure partnership, 260,000 GPUs[EB/OL]. 2025.

[17] 中国信息通信研究院. 人工智能算力基础设施赋能研究报告[R]. 2025.

[18] 朝鲜日报 / 中央日报. 韩国高校 AI 电力短缺与输电项目延迟报道[N]. 2025.

---

## 附录 / Appendix / 부록 / 付録

<details>
<summary>术语对照表 / Glossary / 용어 대조표 / 用語対照表</summary>

| 中文 | English | 한국어 | 日本語 |
| --- | --- | --- | --- |
| BNN（+1/-1 二值） | BNN (+1/-1 binary) | BNN(+1/-1 이진) | BNN（+1/-1 二値） |
| 统一内存架构 | Unified Memory Architecture | 통합 메모리 아키텍처 | 統合メモリアーキテクチャ |
| 存内计算 | Processing-in-Memory | 인메모리 연산 | インメモリ演算 |
| 内存中心推理 | Memory-centric inference | 메모리 중심 추론 | メモリ中心推論 |
| 规模结构性劣势 | Structural scale disadvantage | 구조적 규모 열위 | 構造的規模劣位 |
| 非对称竞争 | Asymmetric competition | 비대칭 경쟁 | 非対称競争 |
| 约束驱动创新 | Constraint-driven innovation | 제약 기반 혁신 | 制約駆動イノベーション |

</details>

<details>
<summary>核查数据来源 / Verified sources / 확인 출처 / 確認済み出典</summary>

- 国土：World Bank AG.SRF.TOTL.K2（韩国 100,450 km²，中国 9,562,910，美国 9,831,510，2023）
- 存储份额：2025 年韩国存储芯片全球份额 65.6%；DRAM 三星 37.1% / SK 33.1%（4Q25）；HBM SK 57% / 三星 22%（3Q25）
- GPU 与电力：韩国存量 4.5 万张→承诺 26 万张；26 万张需约 1GW 新增电力
- 数据中心容量：韩国 1.3GW（2025 末），美国约 58GW，中国 24–32GW
- 电力规划：AI DC 18.4GW + 半导体集群 20GW ≈ 2025 发电量 596TWh 的 40–50%
- 集中度：韩国 61.54% 数据中心位于首都圈（韩国数据中心联合会，2025）

</details>

---

<!-- TODO / 待办
- [ ] 实测基准：FP16 / INT8 / BNN（+1/-1 二值）的精度、吞吐、能耗
- [ ] 建立韩国资源上限模型
- [ ] 确认最终语言集合与作者信息
-->


</details>

<details>
<summary>日本語 Japanese</summary>

## 文档信息 / Document Info

| 项目 / Item | 内容 / Content |
| --- | --- |
| 作者 / Author | Fuka |
| 日期 / Date | 2026-12-14 |
| 版本 / Version | v0.3 — 基于事实核查的论证重构 |
| 类型 / Type | 立场论文 / Position Paper |
| 语言 / Languages | 中文 · English · 한국어 · 日本語 |
| 学科领域 / Field | 计算机体系结构 · 高效机器学习 · 半导体产业与能源政策分析 |
| 数据状态 / Data status | 核心数据已联网核实 |

---

## 使用说明 / How to Use / 사용 방법 / 使い方

- **日本語**: 本稿は H1・H2 の二仮説を軸とするポジションペーパーである。定量データは 2026-12-14 にオンラインで確認済みであり、出典は参考文献を参照。

---

## 目录 / Table of Contents

- [标题 / Title](#标题--title)
- [摘要 / Abstract](#摘要--abstract)
- [关键词 / Keywords](#关键词--keywords)
- [1 引言 / Introduction](#1-引言--introduction)
- [2 相关工作与文献综述 / Related Work](#2-相关工作与文献综述--related-work)
- [3 研究方法 / Methodology](#3-研究方法--methodology)
- [4 研究结果 / Results](#4-研究结果--results)
  - [4.1 H1 架构层](#41-h1-架构层--h1-architecture)
  - [4.2 H2 产业层](#42-h2-产业层--h2-industry)
  - [4.3 电力与土地派生问题](#43-电力与土地派生问题--derived-problems)
- [5 讨论 / Discussion](#5-讨论--discussion)
- [6 结论 / Conclusion](#6-结论--conclusion)
- [参考文献 / References](#参考文献--references)
- [附录 / Appendix](#附录--appendix)

---

# 论文正文 / Main Text

## 标题 / Title

二値ニューラルネットワーク（BNN）と統合メモリアーキテクチャ：メモリ中心推論の双核心と韓国の非対称戦略

---

## 摘要 / Abstract

本稿は二つの仮説を提示する。**H1（アーキテクチャ）**：BNN（+1/-1 二値）、統合メモリアーキテクチャ（UMA）、インメモリ演算（PIM）の組合せは、メモリ中心推論の実行可能な解である。三つの機構はそれぞれモデル容量・帯域需要、データ移動オーバーヘッド、メモリの壁そのものに作用し、演算性能ではなく真のボトルネック（帯域とエネルギー）を扱う。**H2（産業）**：韓国はこの経路に「適している」というより「追いやられている」に近い。国土面積は米中の約95分の1、データセンター容量は米国の約45分の1であり、計画中の18.4GWのAIデータセンターと20GWの半導体クラスタを合わせると2025年の国家総発電量の40〜50%に達する。規模競争で不利な状況において効率経路が実行可能な選択肢となり、韓国の約65.6%のメモリシェア、HBM-PIM能力、密集したNPU生態系はまさにその経路に必要な賦存である。本稿は電力・土地制約から派生する九つの問題を体系的に列挙し、「GPUを増やす」戦略の構造的限界を論証し、検証経路と反論を提示する。

---

## 关键词 / Keywords

BNN二値量子化；統合メモリアーキテクチャ；インメモリ演算；メモリ中心推論；構造的規模劣位；電力制約；非対称競争；韓国半導体

---

## 1 引言 / Introduction / 서론 / はじめに

- **研究背景**：AI推論は物理的限界に近づいている。米国は2025年に約58GWのデータセンター容量と200万枚以上のGPUを有し、中国は42の万枚クラスターと約1590 EFLOPSの知能演算力を構築した。同時にワークロードは学習中心から推論中心へシフトしており（中国で約60%）、推論のボトルネックは最大演算性能ではなくメモリ帯域とエネルギーである。
- **問題設定**：土地・電力・水・送電網に構造的な上限がある国が「GPUを増やす」戦略をそのまま追うことは可能か。制約があるなら、アーキテクチャとアルゴリズムの協調設計で単位資源あたりの推論効率を最大化する代替経路はあるか。
- **研究の意義**：本稿は韓国だけを扱うのではない。規模競争から構造的に制約された主体が、戦場を変えることで非対称競争を達成できるかという一般命題を検証する。韓国はその極端な事例である。
- **研究課題**：
  - RQ1: BNN二値量子化・UMA・PIM は真のボトルネック層を扱い、相補的か。
  - RQ2: 韓国の電力・土地制約は規模に基づく戦略を構造的に阻むか。
  - RQ3: 韓国のメモリ産業の賦存は効率経路と弁証可能に適合するか。
- **論文構成**：2節で先行研究、3節で方法、4節で H1・H2 と九つの派生問題、5節で反論、6節で結論。

---

## 2 相关工作与文献综述 / Related Work / 관련 연구 / 関連研究

- **BNN二値量子化**：BNN（+1/-1 二値）は二値重みとビット演算で容量・エネルギーを大きく削減する。要点は、精度が事後量子化（PTQ）ではなく**最初からの学習**によって得られることである。これは2Bモデルで検証済みである：ブラインド評価では通常学習のモデルとほとんど見分けがつかず、事前に知らせなければ観察者は両者が完全に同じだと判断する。もっとも、1ビット学習であると知らせると、人は先験的に劣ると決めつける傾向がある。しかしそれは単なる**心理的要因**にすぎず、実測性能は通常学習モデルとほぼ同じで、ほぼ無損失と言える。
- **統合メモリアーキテクチャ（UMA）**：CPU・GPU・NPU が単一の物理アドレス空間を共有し、PCIe コピーを排除する。Apple Silicon が典型例であり、オンデバイス LLM 推論では容量がモデルの可否を、帯域がトークン速度を決める。
- **インメモリ演算（PIM）**：DRAM/HBM 内部に演算ユニットを集積し、データがある場所で MAC を実行してチップ外へのデータ移動エネルギーを削減する。サムスン HBM-PIM と AXDIMM が代表であり、サムスン SDS の PAISE（HPCA 2025）は Transformer 推論スケジューリングと PIM を結合し、48.3% の高速化と 11.5% の消費電力削減を報告した。
- **NPU と韓国産業**：韓国には FuriosaAI、Rebellions（いずれもユニコーン）、DeepX、HyperAccel、Sapeon、サムスン Exynos NPU がある。サムスンと SKハイニクスは DRAM 約70%、NAND 約50%、メモリ全体で約65.6% を占有する。
- **研究ギャップ**：従来研究は量子化・UMA・PIM・産業優位を個別に扱う。アーキテクチャの協調設計と資源賦存・制約を一つの枠組みに置いた研究、特に土地・電力の硬制約から出発する論証は少ない。

---

## 3 研究方法 / Methodology / 연구 방법 / 研究方法

本稿は定性的・解釈的なポジションペーパー手法を三段階で用いる。

1. **ボトルネック—機構の対応（H1）**：推論を容量・帯域・データ移動・演算エネルギーの四層に分解し、BNN（+1/-1 二値）・UMA・PIM の機構と相補性を検討する。
2. **制約—賦存の適合（H2）**：国土・電力・データセンター容量・GPU 保有量の硬データで「規模制約」を確立し、メモリシェア・HBM-PIM・NPU 生態系で「効率賦存」を確立して適合性を検証する。
3. **派生問題の列挙（4.3）**：電力と土地という二つの硬制約から、二次的な問題（送電網、水、社会的受容、電源構成など）計九項目を導出し、規模に基づく経路の限界を論証する。
4. **反論と検証**：各仮説への最も強い反論を提示し、実行可能な実証方案を示す。

データの限界：定量データは2026-12-14にオンライン確認済み。出典は参考文献を参照。

---

## 4 研究结果 / Results / 연구 결과 / 研究結果

### 4.1 H1 架构层 / H1 Architecture / H1 아키텍처 / H1 アーキテクチャ

| ボトルネック | BNN（+1/-1 二値） | UMA | PIM | 備考 |
| --- | --- | --- | --- | --- |
| モデル容量 | ★★★ | — | — | BNN 二値: 2B モデル約0.4GB、100B は単一 CPU で動作 |
| メモリ帯域 | ★★★ | ★★ | ★★★ | ビット幅削減＋共有プール＋その場演算 |
| データ移動 | — | ★★★ | ★★★ | UMA は CPU↔アクセラレータ間コピー、PIM はチップ外アクセスを除去 |
| 演算エネルギー | ★★ | ★ | ★★★ | ビット演算が MAC を代替、PIM はデータ位置で演算 |

結論：三機構は**異なる**ボトルネック層に作用し、帯域でのみ重なる（相乗的）。H1 は成り立つ。最適化対象は最大演算性能ではなく帯域とデータ移動である。BNN 実測結果：x86 CPU で2.37〜6.17倍・消費エネルギー71.9〜82.2%削減、ARM で1.37〜5.07倍・55〜70%削減、単一 CPU で100B モデル5〜7 tok/s。

---

### 4.2 H2 产业层 / H2 Industry / H2 산업 / H2 産業

**規模制約（硬データ）**

| 指標 | 韓国 | 中国 | 米国 |
| --- | --- | --- | --- |
| 国土面積 | 100,450km² | 956万（韓国は約95分の1） | 983万（約98分の1） |
| データセンター容量2025 | 1.3GW | 24〜32GW | 58GW（韓国は約45分の1） |
| GPU 保有 | 4.5万枚 | 万枚クラスター42 | 200万枚以上 |
| 計画上限 | 18.4GW（2035） | — | — |

**効率賦存**

- メモリチップ世界シェア約**65.6%**（2025）。DRAM サムスン37.1%＋SKハイニクス33.1%≒70%、NAND 韓国企業約50%。
- HBM：SKハイニクス57%、サムスン22% — PIM と HBM を統合する産業条件を持つ。
- NPU生態系：FuriosaAI、Rebellions（いずれもユニコーン）、DeepX、HyperAccel、Sapeon、サムスン Exynos 2600。

**結論**：韓国は規模で制約を受けるが、世界最強のメモリ・PIM 産業基盤を持つ。これは H1 の「帯域・データ移動」ボトルネックとまさに適合する。H2 は成り立つ。効率経路は好みではなく、規模が届かない条件下での実行可能な解である。

---

### 4.3 电力与土地派生问题 / Derived Problems / 파생 문제 / 派生問題

「国土95分の1」と「電力の硬い上限」という二つの事実から、九つの連鎖する問題が導かれる。これらは韓国が「GPUを増やす」戦略を追うことが単に高価なだけでなく、構造的に制約されることを示す。

| # | 問題 | 機構 | 根拠 |
| --- | --- | --- | --- |
| 1 | **国土の硬制約** | 100,450km²、米中の約95分の1、戦略的奥行きなし | 世界銀行 2023 |
| 2 | **「西電東送」的な余地なし** | 中国は安価な西部の電力・土地にデータセンターを建てられるが、韓国に対等な後背地なし | 比較分析 |
| 3 | **首都圏への過度な集中** | データセンターの61.54%が首都圏（ソウル29.67%、京畿27.47%）、土地とNIMBY圧力が重なる | 韓国データセンター連合会 2025 |
| 4 | **発電量の硬上限** | AIデータセンター18.4GW＋半導体クラスター20GW＝38.4GW ≒ 2025年総発電596TWhの40〜50%、24時間ベースロード | 韓国エネルギー経済研究院 |
| 5 | **電源構成の矛盾** | 脱原発基調、再生可能エネルギーは約10.5%にとどまるがAIは安定ベースロードを必要とし、原発認可も遅延 | 韓国報道 2025 |
| 6 | **再エネコストの劣位** | 太陽光LCOE 約98ドル/MWh、世界平均約35ドル | 韓国報道 2025 |
| 7 | **送電網の遅延** | 電力需給基本計画の54送電プロジェクトのうち30が遅延 | 韓国報道 2025 |
| 8 | **水と冷却** | 冷却水が半導体クラスターと競合、山岳地形が立地を制限 | 総合分析 |
| 9 | **規模の天井と実現リスク** | 18.4GW達成でも米国の約3分の1、電力・土地・チップ・資本の四重充足に依存 | 比較分析 |

**含意**：1〜3は土地、4〜8は電力、9は結合結果である。個々には緩和の余地があるが、九つが重なって構造的制約となる。米中が規模で解く問題を、韓国は規模で解きにくい。

---

## 5 讨论 / Discussion / 논의 / 考察

**H1 への反論**：BNN（+1/-1 二値）の「ほぼ無損失」性能は主に2B規模と特定ベンチマークで検証されており、大規模モデル・複雑な推論への一般化は未証明である。PIM のプログラミングモデルとエコシステムは GPU より未熟で、CPU・NPU の同時高負荷時には UMA の共有帯域が競合しうる。これは H1 を反証するのではなく適用範囲を定める。

**H2 への反論**：
1. 韓国の18.4GW計画と26万枚のGPU約束は、むしろ規模を追っていることを示す。反論：達成しても米国の約3分の1で国家電力のほぼ半分を消費し、実現も不確実である。
2. 高いメモリシェアが自動的に推論効率の優位にならない。PIM・NPU のシステム統合とソフトウェアスタックが必要である。
3. 国土が小さくても演算力が必ず小さいとは限らない。シンガポールはより小さくてもデータセンター拠点である。反論：シンガポールは電力を輸入しネットワーク拠点である。韓国は両方とも持たず、電力が製造業・半導体と競合する。

**限界**：実測ベンチマークなし、一部データは二次出典、効率経路の相対利得は未定量化。

**検証経路**：(1) 同一ハードウェアで FP16/INT8/BNN（+1/-1 二値）を比較；(2) PIM・UMA の有無でデータ移動エネルギーを測定；(3) 韓国の電力・土地・送電データで規模上限モデルを構築；(4) 韓国とシンガポール・日本の賦存を比較。

---

## 6 结论 / Conclusion / 결론 / 結論

本稿は、推論が主要ワークロードとなりボトルネックが帯域とエネルギーへ移った状況で、BNN（+1/-1 二値）・UMA・PIM の組合せが真のボトルネック層を扱うと論証した（H1）。韓国にとってこれは「効率の好み」ではなく「規模制約」の帰結である：95分の1の国土、45分の1のデータセンター容量、40〜50%の電力上限、九つの派生問題が「GPUを増やす」戦略を構造的に制約する。一方65.6%のメモリシェア、HBM-PIM能力、NPU生態系は効率経路とまさに適合する（H2）。これを**制約駆動の非対称競争**と呼ぶ：相手の戦場で競わず、自らの賦存がある戦場で参入障壁を築くことである。結論はベンチマークと資源上限モデルを待つ命題である。

---

## 参考文献 / References / 참고문헌 / 参考文献

> 引用格式：GB/T 7714 风格。

[1] Courbariaux M, Hubara I, Soudry D, et al. Binarized neural networks[C]//NIPS. 2016.

[2] Rastegari M, Ordonez V, Redmon J, et al. XNOR-Net: ImageNet classification using binary convolutional neural networks[C]//ECCV. 2016.

[3] Jacob B, Kligys S, Chen B, et al. Quantization and training of neural networks for efficient integer-arithmetic-only inference[C]//CVPR. 2018.

[4] Ma S, Wang H, Ma L, et al. The era of 1-bit LLMs: All large language models are in 1.58 bits[J]. arXiv:2402.17764, 2024.

[5] Microsoft. BitNet b1.58 2B4T technical report[R]. 2025.

[6] Microsoft. bitnet.cpp: official inference framework for 1-bit LLMs[EB/OL]. 2024.

[7] Sze V, Chen Y H, Yang T J, et al. Efficient processing of deep neural networks: a tutorial and survey[J]. Proceedings of the IEEE, 2017, 105(12): 2295-2329.

[8] Chen Y H, Krishna T, Emer J S, et al. Eyeriss: an energy-efficient reconfigurable accelerator for CNNs[J]. IEEE JSSC, 2017, 52(1): 127-138.

[9] Samsung Electronics. HBM-PIM / AXDIMM technical overview[EB/OL].

[10] Samsung SDS. PAISE: PIM-accelerated inference scheduling engine for Transformer-based LLM[C]//IEEE HPCA. 2025.

[11] SK hynix. PIM and emerging memory research[EB/OL]. research.skhynix.com.

[12] TrendForce / CFM. DRAM/NAND/HBM market share, 2025Q3–Q4[EB/OL].

[13] NABO / Korea Development Bank. Korea's semiconductor competitiveness by segment[R]. 2025.

[14] Korea Ministry of Trade, Industry and Energy. 11th Basic Plan for Electricity Supply and Demand (2024–2038)[R].

[15] Korea Energy Economics Institute. Power demand from AI data centers and semiconductor clusters[R]. 2025.

[16] NVIDIA. Korea AI infrastructure partnership, 260,000 GPUs[EB/OL]. 2025.

[17] 中国信息通信研究院. 人工智能算力基础设施赋能研究报告[R]. 2025.

[18] 朝鲜日报 / 中央日报. 韩国高校 AI 电力短缺与输电项目延迟报道[N]. 2025.

---

## 附录 / Appendix / 부록 / 付録

<details>
<summary>术语对照表 / Glossary / 용어 대조표 / 用語対照表</summary>

| 中文 | English | 한국어 | 日本語 |
| --- | --- | --- | --- |
| BNN（+1/-1 二值） | BNN (+1/-1 binary) | BNN(+1/-1 이진) | BNN（+1/-1 二値） |
| 统一内存架构 | Unified Memory Architecture | 통합 메모리 아키텍처 | 統合メモリアーキテクチャ |
| 存内计算 | Processing-in-Memory | 인메모리 연산 | インメモリ演算 |
| 内存中心推理 | Memory-centric inference | 메모리 중심 추론 | メモリ中心推論 |
| 规模结构性劣势 | Structural scale disadvantage | 구조적 규모 열위 | 構造的規模劣位 |
| 非对称竞争 | Asymmetric competition | 비대칭 경쟁 | 非対称競争 |
| 约束驱动创新 | Constraint-driven innovation | 제약 기반 혁신 | 制約駆動イノベーション |

</details>

<details>
<summary>核查数据来源 / Verified sources / 확인 출처 / 確認済み出典</summary>

- 国土：World Bank AG.SRF.TOTL.K2（韩国 100,450 km²，中国 9,562,910，美国 9,831,510，2023）
- 存储份额：2025 年韩国存储芯片全球份额 65.6%；DRAM 三星 37.1% / SK 33.1%（4Q25）；HBM SK 57% / 三星 22%（3Q25）
- GPU 与电力：韩国存量 4.5 万张→承诺 26 万张；26 万张需约 1GW 新增电力
- 数据中心容量：韩国 1.3GW（2025 末），美国约 58GW，中国 24–32GW
- 电力规划：AI DC 18.4GW + 半导体集群 20GW ≈ 2025 发电量 596TWh 的 40–50%
- 集中度：韩国 61.54% 数据中心位于首都圈（韩国数据中心联合会，2025）

</details>

---

<!-- TODO / 待办
- [ ] 实测基准：FP16 / INT8 / BNN（+1/-1 二值）的精度、吞吐、能耗
- [ ] 建立韩国资源上限模型
- [ ] 确认最终语言集合与作者信息
-->


</details>
