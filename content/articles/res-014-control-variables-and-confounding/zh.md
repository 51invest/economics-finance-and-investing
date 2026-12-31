---
lang: zh-CN
title: 控制变量与混杂
slug: control-variables-and-confounding
summary: 控制变量用于阻断混杂路径，而不是把所有可得变量都放进回归；简单相关在调整混杂后会减弱，但调整本身也可能引入新偏差。
---


## 研究问题

一个假设的 72 个月样本：基金月度超额收益 y、标准化投资者情绪指数 x、市场月度超额收益 z。简单回归显示 x 与 y 正相关。问题：加入 z 后，x 的系数还剩多少？z 是混杂变量、中介变量还是其他结构？本文说明控制变量的选择逻辑和证据边界。所有数值为教学假设，不是真实市场数据。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 样本量 n | 72 |
| y 均值 / 标准差 | 0.70% / 0.77 百分点 |
| x 均值 / 标准差 | 0 / 1.00 |
| z 均值 / 标准差 | 0.55% / 4.00 百分点 |
| x 与 z 的相关 | 0.60 |
| 简单回归 x 斜率 | 0.45（SE 0.075） |
| 多元回归 x 斜率 | 0.10（SE 0.062） |
| 多元回归 z 斜率 | 0.146（SE 0.0156） |
| R² | 0.34 → 0.71 |

x 为标准化情绪指数（无量纲），z 为市场超额收益；数据为假设的月度观测，非真实数据。这组数字来自一个可复算的设定：真实模型为 `y = 0.10·x + 0.146·z + u`，其中 `u` 的标准差 0.41 百分点，`corr(x,z)=0.60`；由此得 `y` 的标准差 0.77 百分点，`R²=0.71`。把 `y` 单独对 `x` 回归会得到斜率 `0.10 + 0.146 × 2.40 = 0.45`，这正是"遗漏混杂"后的偏误量。标准误用总体近似式给出：简单回归 `SE(b)=s_e/(s_x·√(n-2))`，多元回归 `SE=s_e/(s_x·√(n-3)·√(1-corr(x,z)²))`；表内数值已四舍五入，用抽样数据复算会有约 0.01 的出入。

## 方法与假设

简单回归为 y = a + b x；多元回归为 y = a + b x + c z。混杂指多个因素对结果的影响无法分开；两个变量之间有关联，并不意味着一个导致另一个（OpenStax 1.2）。若 z 同时影响 x 和 y，且不是 x 的结果，则 z 是混杂变量，遗漏它会使 b 有偏。遗漏变量偏差近似为 c × δ，其中 c 是多元回归里 z 的系数，δ 是把混杂对被解释变量回归、即 `z = d + δ·x + e` 得到的斜率（在标准差口径下 δ = corr(x,z)·s_z/s_x）。控制变量应阻断后门路径，而不是任意加入：控制中介变量会拿走部分目标效应，控制对撞变量会引入新偏差。线性、独立、同方差和正确函数形式仍是前提。设计实验时，区组也可以把干扰因素控制住（NIST 5.3.3.2）。

## 结果

简单回归：b = 0.45（SE 0.075，t = 6.00，95% 区间 0.30 至 0.60），R² = 0.34。

多元回归：b = 0.10（SE 0.062，t = 1.61，p ≈ 0.11，95% 区间 -0.02 至 0.22），c = 0.146（SE 0.0156，t = 9.36），R² = 0.71。两个回归的被解释变量都是基金月度超额收益（百分点）；b 按 x 每 1 个标准差计价，c 按 z 每 1 个百分点计价。

`corr(x,z)=0.60` 给出 δ = 0.60 × 4.00 / 1.00 = 2.40，于是遗漏变量偏差 c × δ = 0.146 × 2.40 = 0.35，恰为 0.45 - 0.10 的差异。加入 z 后，x 的关联从 0.45 降到 0.10 且不再显著。一个合理读法是：简单回归中的大部分关联来自市场暴露，而不是情绪独立的效应。但“合理”不等于“已证明”。

<figure>
  <svg role="img" aria-labelledby="fig-att-title fig-att-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-att-title">控制前后 x 对 y 的斜率</title>
    <desc id="fig-att-desc">横轴为标准化情绪指数 x，范围负二点二到二点二；纵轴为基金月度超额收益（每月百分点，范围负零点五到二）。实线为简单回归，截距零点七零、斜率零点四五；虚线为控制市场收益 z 并取其均值后的拟合线，截距零点六一九七、斜率零点一零。两条虚线分别标出 x 等于零与 y 等于零。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="60" y1="30" x2="60" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="220" y1="30" x2="220" y2="180" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <line x1="60" y1="150" x2="380" y2="150" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <line x1="60" y1="167.4" x2="380" y2="48.6" stroke="var(--accent)" stroke-width="2.5"></line>
    <line x1="60" y1="126" x2="380" y2="99.6" stroke="var(--gold)" stroke-width="2.5" stroke-dasharray="7 4"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="22">y（百分点 / 月，范围 −0.5 至 2.0）</text>
      <text x="196" y="42" fill="var(--accent)">简单回归 ŷ = 0.70 + 0.45x</text>
      <text x="236" y="92" fill="var(--gold)">控制 z 后 ŷ = 0.6197 + 0.10x</text>
      <text x="64" y="198">x = −2.2</text>
      <text x="214" y="198">0</text>
      <text x="356" y="198">+2.2</text>
    </g>
  </svg>
  <figcaption>图 1：同一份教学数据上的两条线——简单回归斜率 0.45，控制市场收益 z（固定在其均值 0.55%）后斜率 0.10。控制线的截距 0.70 − 0.146 × 0.55 = 0.6197。图中只画由正文系数唯一确定的直线，没有散点，因为 72 个月的观测值未给出。数值为教学假设。</figcaption>
</figure>

图 1 的两条线说明控制前后斜率变了；图 2 把“为什么”画成一条后门路径：z 同时影响 x 和 y，不控制它，x 与 y 的关联会混入市场暴露；控制 z 后，斜率从 0.45 降到 0.10。

## 图解：后门路径

<figure id="figure-backdoor-dag">
  <svg role="img" aria-labelledby="fig-dag-title fig-dag-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-dag-title">市场收益 z 同时影响情绪 x 与基金收益 y</title>
    <desc id="fig-dag-desc">三个节点：上方市场收益 z，左下标准化情绪 x，右下基金月度超额收益 y。z 有两条金色虚线箭头分别指向 x 和 y，形成后门路径 x 从 z 到 y；x 到 y 有一条实线箭头。控制 z 后，x 的系数从 0.45 降到 0.10。</desc>
    <defs>
      <marker id="fig-dag-gold" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="var(--gold)"/></marker>
      <marker id="fig-dag-accent" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent)"/></marker>
    </defs>
    <g font-family="inherit">
      <rect x="140" y="44" width="100" height="46" rx="9" fill="var(--surface-2)" stroke="var(--gold)"/>
      <rect x="10" y="160" width="110" height="46" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <rect x="260" y="160" width="110" height="46" rx="9" fill="var(--surface-2)" stroke="var(--accent)"/>
      <g text-anchor="middle">
        <text x="190" y="64" font-size="11.8" font-weight="650" fill="var(--text)">市场收益 z</text>
        <text x="190" y="80" font-size="9.8" fill="var(--secondary)">同时影响 x 与 y</text>
        <text x="65" y="180" font-size="11.8" font-weight="650" fill="var(--text)">情绪 x</text>
        <text x="65" y="196" font-size="9.8" fill="var(--secondary)">标准化指数</text>
        <text x="315" y="180" font-size="11.8" font-weight="650" fill="var(--text)">基金收益 y</text>
        <text x="315" y="196" font-size="9.8" fill="var(--secondary)">月度超额收益</text>
      </g>
      <line x1="150" y1="90" x2="85" y2="156" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#fig-dag-gold)"/>
      <line x1="230" y1="90" x2="295" y2="156" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#fig-dag-gold)"/>
      <line x1="120" y1="183" x2="254" y2="183" stroke="var(--accent)" stroke-width="2.2" marker-end="url(#fig-dag-accent)"/>
      <text x="190" y="142" font-size="10.2" font-weight="650" fill="var(--gold)" text-anchor="middle">后门路径</text>
      <text x="10" y="244" font-size="11.2" fill="var(--accent)">控制 z 后：x 的系数 0.45 → 0.10</text>
      <text x="10" y="266" font-size="10.2" fill="var(--muted)">金色虚线 = 后门路径；控制 z 阻断它。</text>
      <text x="10" y="286" font-size="10.2" fill="var(--secondary)">控制中介变量会拿走目标效应；控制对撞变量会引入新偏差。</text>
    </g>
  </svg>
  <figcaption>图 2：z 同时影响 x 和 y，形成后门路径 x ← z → y；控制 z 阻断这条路径，x 的系数从 0.45 降到 0.10。图中箭头是用于说明的假设结构，不是已证明的因果；数值为教学假设。</figcaption>
</figure>

## 稳健性

下列各项的数值同样是教学假设，用于说明该做哪些检查，不能由上文的设定推出。

- 加入 z 的两期滞后，x 系数 0.08（SE 0.10），仍不显著。
- 使用 HAC 稳健标准误，x 的 SE 约 0.10，结论不变。
- 前后两半样本的 x 系数为 0.12 和 0.07，均不显著，区间变宽。
- 改用另一种情绪指标，x 系数 0.11（SE 0.09）。
- 若 z 是 x 的中介，控制 z 会低估总效应；若 z 是 x 的结果或对撞变量，控制反而引入偏差。仅凭数据无法完全区分这些结构，需要制度知识和时间顺序。

## 局限

观察性设计不能证明因果：不能随机分配时，组间除了解释变量还会有其他差异；随机分配把潜在差异大致均衡地分到各组，实验才能把处理效应与这些因素分开（OpenStax 1.4）。中介、对撞与后门路径按因果推断的通行术语使用，属于本文自己的方法学表述；本文登记的三条来源只覆盖混杂定义、随机分配与区组设计，不覆盖这两类错误控制。z 可能有测量误差，也可能遗漏规模、风格、费用等其他混杂；函数形式可能错误；72 个月只覆盖有限市场环境。控制变量不是越多越好，错误控制会制造偏差。本文数值为假设，不能据此评价真实基金或策略。

## 复现

1. 明确 y、x、z 的时间顺序、定义和单位。
2. 先跑简单回归，记录系数、SE 和 R²。
3. 画 x 与 z、y 与 z 的散点图，判断 z 是否同时影响两者。
4. 加入 z，比较系数变化；报告辅助回归 δ 和偏差方向。
5. 做稳健标准误、子样本和替代口径检查。
6. 明确写出不能排除的混杂。

```text
short: y ~ x
long:  y ~ x + z
aux:   z ~ x          # δ = 辅助回归中 x 的斜率
bias ≈ coef(x in long) * δ
       = 遗漏变量偏差（相对 short 中 x 的斜率）
```

## 结论强度

样本中 x 与 y 的简单关联为 0.45；控制市场收益 z 后降到 0.10 且不显著。这支持“简单关联大部分由市场暴露混杂”的解释，但不证明 x 没有因果作用，也不证明 z 是唯一混杂。结论是条件关联，不是因果效应。

<!-- kp-supplement:start -->
## 知识点精读

### 因果图

**定义**：因果图是用节点和箭头表示变量间因果关系的图，常见有向无环图（DAG）。

**机制**：DAG 帮助识别混杂、碰撞和中介，指导控制变量选择；后门准则和前端准则可判断可识别性。

**例子**：例如教育→收入，能力→教育和收入，能力是混杂，需控制；若控制毕业后职业这一中介，会挡住部分效应。

**边界**：因果图不是事实；箭头方向依赖领域知识和假设，未观测变量和反馈回路会限制识别，图错了控制策略也会错。

### 混杂

**定义**：混杂是第三变量同时影响处理和治疗结果，使观察到的关联混入非因果成分。

**机制**：混杂造成虚假或夸大的效应；随机化、匹配、回归控制和工具变量可缓解，但需知道混杂因素。

**例子**：例如冰淇淋销量与溺水相关，天气同时影响两者，天气是混杂。

**边界**：混杂不是相关本身；未观测混杂难以控制，控制碰撞或中介会引入新偏差，匹配也可能遗漏重要变量，因果解释需设计支持。

### 随机实验

**定义**：随机实验把处理随机分配给对象，使处理组和对照组在期望上可比，是因果识别的黄金标准。

**机制**：随机化消除可观测和不可观测混杂，平均处理效应可识别；样本量、依从性和外部有效性影响结论。

**例子**：例如随机一半患者用新药、一半用安慰剂，比较结果差异。

**边界**：随机不是万能；不依从、 attrition、伦理和成本限制实验，随机化只保证内部有效，特定样本的结论未必适用其他人群。

### 自然实验

**定义**：自然实验是利用政策变化、地理边界或偶然事件造成的近似随机差异识别因果。

**机制**：自然实验依赖外生冲击和可比性；政策断点、天气、灾害和制度变化常被使用，但需检验冲击是否真的外生。

**例子**：例如某地提高最低工资、邻地不变，可比较就业变化。

**边界**：自然实验不是真实验；外生性常受质疑，处理和政策同时变化，迁移和预期会污染对照，结论依赖具体制度和时期。

### 工具变量

**定义**：工具变量是与处理相关、但与结果误差不直接相关的变量，用于分离处理的因果效应。

**机制**：工具变量需满足相关性（与处理相关）和外生性（只通过处理影响结果）；两阶段最小二乘常用。

**例子**：例如用距离或政策变化作为教育年限的工具，估计教育对收入的效应。

**边界**：工具变量不是随便找相关变量；弱工具、排除限制失败和局部效应会误导，外生性无法完全检验，估计的是特定人群的局部效应。

### 双重差分和断点

**定义**：双重差分比较处理组和对照组在处理前后的变化，断点回归利用阈值两侧的近似随机差异。

**机制**：DID 依赖平行趋势假设，断点依赖阈值附近连续性和无操纵；两者都需检验安慰剂和稳健性。

**例子**：例如某市实施政策，比较该市与相似城市前后变化；高考分数线附近比较录取结果。

**边界**：方法不是自动因果；平行趋势可能不成立，断点两侧可能有操纵和混淆，样本窗口和函数形式影响结果，政策外溢也会污染对照。
### 数据与制度核对：控制变量

把“控制变量”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“混杂”时尤其要写明基期和折算方法。

第三是制度边界。遗漏变量偏差在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：控制变量

学习“控制变量”最容易停在定义。真正要练的是把它和“混杂”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“遗漏变量偏差”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，控制变量的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，混杂的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“控制变量”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“混杂”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：因果图、混杂、随机实验

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 因果图 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 混杂 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 随机实验 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（RES-M07）

本模块登记了 6 个知识点：因果图、混杂、随机实验、自然实验、工具变量、双重差分和断点。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 因果图（关联主文：RES-014、RES-015）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 混杂（关联主文：RES-014、RES-015）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 随机实验（关联主文：RES-014、RES-015）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 自然实验（关联主文：RES-014、RES-015）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 工具变量（关联主文：RES-014、RES-015）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 双重差分和断点（关联主文：RES-014、RES-015）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：工具变量与弱工具：排他性约束、相关性与过度识别（RES-066）、断点回归（RDD）：阈值、带宽与操纵检验（RES-067）、双重差分（DID）：平行趋势、处理时点与异质性效应（RES-068）。
- 必需先修：线性回归入门（RES-013）。
- 相关与推荐阅读：假设检验与实际意义（RES-012）、线性回归入门（RES-013）、因果关系与识别（RES-015）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">控制变量与混杂：机制链</title>
    <desc id="fig-batch-chain-desc">控制变量与混杂 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">控制变量与混杂：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">控制变量用于阻断混杂</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">路径，而不是把所有可…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">控制变量用于阻断混</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">杂路径，而不是把所</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">有可得变量都放进回</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">归；简单相关在调整</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">混杂后会减弱，但调…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设的</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 72 个月样本：基金月…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的 72 个月样本：基</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金月度超额收益</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">y、标准化投资者情</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">绪指数 x、市场月…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 样本量 n | 72</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | y 均值 /</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">标准差 | 0.70%…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">读法：先看问题能否成立，再看机制能否连通，最后看判断会不会越界。</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">若中间一步缺证据，后面的结论只能当假设，不能当事实。</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为结构示意，不是新的数据图；样本为本文论证。</text>
  </svg>
  <figcaption>图 3：控制变量与混杂的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">控制变量与混杂：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">控制变量与混杂：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">观察性设计不能证明因果：不能随机</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分配时，组间除了解释变量还会有其</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">他差异；随机分配把潜在差异大致均</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">衡地分到各组，实验才能把处理效应…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：线性回归入门（RES-013）</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：控制变量与混杂的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">控制变量与混杂：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">控制变量与混杂：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">控制变量用于阻断混杂路径</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，而不是把所有可得变量都…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">观察性设计不能证明因果：</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不能随机分配时，组间除了…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：线性回归入门（RES-013）。</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">检查</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先定义，再比较；不能只看</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名称</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关不等于因果，局部不等于普遍</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为比较示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 5：控制变量与混杂的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 控制变量与混杂变量有什么区别？
2. 为什么控制中介变量会改变目标效应？
3. 如果 z 是对撞变量，控制它会怎样？
4. 用 100 字说明《控制变量与混杂》里的核心指标，必须写出分母和单位。
5. 把“控制变量”与“混杂”各写成一个可观察变量，并指出二者的时间差。
6. 给“遗漏变量偏差”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《控制变量与混杂》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《控制变量与混杂》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《控制变量与混杂》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“控制变量”。
11. **回源核对。** 回到来源[1]《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》，找出正文关于“控制变量”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《控制变量与混杂》中哪一个结论需要重写。
12. **来源复核（高阶）。** 在《控制变量与混杂》中，核心来源[1]《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：线性回归入门（RES-013）。请结合《控制变量与混杂》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 混杂变量同时影响处理与结果，是需要在设计中或回归中阻断的第三条路径；控制变量是为此目的加入模型的变量，不是任何可得变量。

**2.** 中介位于处理到结果的因果链条上；控制它会拿走一部分本应计入总效应的变化，估计的是直接效应而非总效应。

**3.** 控制对撞变量会打开原本关闭的路径，可能引入选择偏差，使系数偏离目标。

**12.** 参考答案：来源[1]为 OpenStax 的《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》（https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：线性回归入门（RES-013）。结合本文的核心内容：例子：例如教育→收入，能力→教育和收入，能力是混杂，需控制；若控制毕业后职业这一中介，会挡住部分效应。 作答时还应写出边界或反例：例子：例如教育→收入，能力→教育和收入，能力是混杂，需控制；若控制毕业后职业这一中介，会挡住部分效应。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-014-01"></div>

<div data-photo="PH-RES-014-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 混杂指多个因素对响应的影响无法分开；两个变量之间存在关系并不意味着一个导致另一个。 |
| [2] OpenStax | 潜变量会干扰研究；随机分配使潜在差异大致均衡地分布到各组；对照组和安慰剂有助于分离处理效应；实验可以支持因果结论。 |
| [3] National Institute of Standards and Technology | 区组通过把干扰因素保持恒定或限制在齐性区组内来控制干扰因素，从而降低实验误差。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to basic education, New Zealand to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, Italian Cooperation to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, AUSAID to Cambodia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, WFP to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “1.2 Data, Sampling, and Variation in Data and Sampling.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling>（访问日期：2026-10-30）
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “1.4 Experimental Design and Ethics.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-4-experimental-design-and-ethics>（访问日期：2026-10-30）
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “5.3.3.2 Randomized block designs.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pri/section3/pri332.htm>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to basic education, New Zealand to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_AFG.BAS.AID.NZL>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, Italian Cooperation to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_ETH.BAS.AID.ITA>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, AUSAID to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_KHM.BAS.AID.USAID>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, WFP to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_LAO.BAS.AID.WFP>（访问日期：2026-12-19）
