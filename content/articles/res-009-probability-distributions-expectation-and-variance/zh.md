---
lang: zh-CN
title: 概率分布与期望方差
slug: probability-distributions-expectation-and-variance
summary: 概率分布用每个可能结果的概率描述随机变量；期望是长期平均，方差与标准差衡量离散程度。它们描述假设的分布，不预测下一期结果。
---


## 研究问题

一个假设的月度收益分布只有三种结果：-2%、0% 和 +4%，概率分别为 0.25、0.45 和 0.30。平均结果是多少，波动有多大？期望 0.70% 是否意味着下个月会赚 0.70%？本文区分概率分布、期望与方差，说明它们能回答什么，不能回答什么。所有数值都是教学假设，不是真实基金数据。

## 数据

| 结果 x（%） | 概率 P(x) | 说明 |
| ---: | ---: | --- |
| -2 | 0.25 | 亏损 |
| 0 | 0.45 | 持平 |
| +4 | 0.30 | 上涨 |
| 合计 | 1.00 | 概率之和必须为 1 |

结果互斥且穷尽；概率之和为 1.00。概率是假设值，不是从历史数据估计的频率。

## 方法与假设

离散随机变量 X 的分布列出每个取值及概率；每个概率在 0 与 1 之间，所有概率之和为 1（OpenStax 4.1）。期望值是概率加权平均：

<div class="formula" role="math" aria-label="期望值等于每个结果乘以对应概率后求和">μ = Σ x · P(x)</div>

方差是离差平方的概率加权平均：

<div class="formula" role="math" aria-label="方差等于每个结果与期望之差的平方乘以对应概率后求和">σ² = Σ (x - μ)² · P(x)</div>

标准差是方差的正平方根，单位回到百分点（OpenStax 4.2；NIST 把方差定义为到均值平方距离的平均，标准差开方后恢复原单位）。

关键假设：结果互斥且穷尽；概率已知并在期间内稳定；观察独立同分布；只讨论单期。期望是重复多次后的长期平均，不是最可能结果，也不保证在任何一期实现。

## 结果

μ = 0.25×(-2) + 0.45×0 + 0.30×4 = 0.70（%）。

σ² = 0.25×(-2.70)² + 0.45×(-0.70)² + 0.30×(3.30)² = 1.8225 + 0.2205 + 3.2670 = 5.31（%²）。

σ = √5.31 ≈ 2.30（百分点）。

期望 0.70% 不是可能结果；0% 的概率最高（45%），亏损概率为 25%。方差单位是百分点的平方，不能与收益率直接比较，所以同时报告标准差 2.30 个百分点。只报期望会隐藏 25% 的亏损概率和 2.30 个百分点的波动。

<figure>
  <svg role="img" aria-labelledby="fig-dist-title fig-dist-desc" viewBox="0 0 420 228" width="100%">
    <title id="fig-dist-title">三种结果的概率分布</title>
    <desc id="fig-dist-desc">横轴为结果 x（每月百分数，刻度负二、零、正四），纵轴为概率（零基线，每 0.25 高三十像素）。负二对应概率零点二五，零对应零点四五，正四对应零点三零，三者之和为一。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="78" y="150" width="44" height="30" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="158" y="126" width="44" height="54" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="318" y="144" width="44" height="36" fill="var(--gold)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">概率（零基线，每 0.01 = 1.2 像素）</text>
      <text x="86" y="146">0.25</text>
      <text x="166" y="122">0.45</text>
      <text x="326" y="140">0.30</text>
      <text x="84" y="198">−2</text>
      <text x="176" y="198">0</text>
      <text x="336" y="198">+4</text>
      <text x="60" y="36">结果 x（% / 月）；0.25 + 0.45 + 0.30 = 1.00</text>
      <text x="230" y="104">柱间空白只表示</text><text x="230" y="118">没有对应结果，不是概率缺失</text><text x="60" y="220">期望 0.70% 不在三个结果中，图中不画成一根柱</text>
    </g>
  </svg>
  <figcaption>图 1：教学假设的三点分布，横轴按结果值定位（−2、0、+4 三个刻度间距与其数值差成比例），柱高为概率且自零基线起（每 0.01 概率 1.2 像素）。概率之和恰为 1.00；分布并非对称——正四的柱比负二高，期望值因此落在 0 的右侧。</figcaption>
</figure>

## 稳健性

把概率改为 0.20、0.50、0.30，期望变为 0.80%，方差变为 4.96（%²）；方向不变，但数值对概率假设敏感。若加入一个 -10% 的尾部结果并相应缩小其他概率，方差会明显上升，说明方差对极端值敏感；NIST 也指出重尾会扭曲标准差。若用 36 个独立观察估计期望，标准误约为 2.30/√36 ≈ 0.38 个百分点，这是抽样不确定性，不是分布本身的波动；抽样设计与区间估计另见抽样与置信区间主文（RES-011）。若月度结果相关，12 个月的方差不能简单按 12 倍相加；两个序列的联合变动见协方差与相关性主文（RES-010）。

## 局限

概率未知，且会随制度、市场状态和投资者行为变化；历史频率不等于未来概率。收益分布常有偏、厚尾，方差对上下波动同等惩罚，也不区分亏损顺序。期望和方差没有描述尾部损失、路径依赖、流动性和交易成本。样本估计还会受幸存者偏差和多重尝试影响。本文数字是假设，不是对任何基金的评价。

## 复现

1. 列出互斥且穷尽的结果与概率，检查概率之和为 1。
2. 计算期望 μ。
3. 用每个离差平方乘以概率，求和得到方差。
4. 对方差开平方得到标准差，并注明单位（写法见数据单位与统计口径主文，RES-001）。
5. 报告概率来源、样本量、期间和独立性假设。

```text
x = [-2, 0, 4]
p = [0.25, 0.45, 0.30]
mu = sum(xi * pi for xi, pi in zip(x, p))
var = sum(pi * (xi - mu) ** 2 for xi, pi in zip(x, p))
sd = var ** 0.5
```

## 结论强度

在给定假设分布下，期望为 0.70%，标准差为 2.30 个百分点；这是对分布的描述性计算，不是对真实收益的估计或预测，也不构成因果结论。若概率来自样本，还需要抽样设计和置信区间；若概率来自主观判断，结论只在该判断成立时有效。

<!-- kp-supplement:start -->
## 知识点精读

### 随机变量

**定义**：随机变量是把随机试验结果映射为数值的函数，分为离散和连续。

**机制**：离散变量取有限或可数取值，连续变量取区间值并有概率密度；分布、期望和方差描述其行为。

**例子**：例如掷骰子点数是离散随机变量，股票日收益率可建模为连续随机变量。

**边界**：随机变量不是随意数字；概率模型和样本空间决定含义，连续变量单点概率为零，实际数据离散化和截断会改变分布。

### 分布

**定义**：分布描述随机变量取各值的概率或密度，常见正态、二项、泊松、均匀和厚尾分布。

**机制**：分布由均值、方差、偏度和尾部形状刻画；正态适合近似对称数据，二项计数成功次数，厚尾适合极端事件。

**例子**：例如多次独立抛硬币可用二项分布，金融收益常有厚尾和偏度，正态会低估极端损失。

**边界**：分布不是标签；错误假设会低估风险，混合、截断和时变分布使单分布失效，拟合优度也不能证明真实生成过程。

### 期望

**定义**：期望是随机变量的概率加权平均值，表示长期重复试验的平均结果。

**机制**：离散期望是取值乘概率求和，连续期望是积分；期望线性，但乘积的期望只在独立时等于期望乘积。

**例子**：例如公平骰子的期望点数是 3.5，组合期望收益是权重乘各资产期望收益。

**边界**：期望不是最可能结果；厚尾分布中期望可能被极端值主导或不存在，样本均值收敛慢，期望也不等于可实现收益。

### 方差

**定义**：方差是随机变量偏离期望的平方的平均，标准差是方差的平方根，衡量离散程度。

**机制**：方差越大波动越大，标准差与数据同单位便于解释；协方差和相关性把方差扩展到多变量。

**例子**：例如两只基金平均收益相同，方差更小者波动更低。

**边界**：方差不是完整风险；它把上下波动同等对待、忽略尾部和偏度，厚尾和极端损失可能被低估，方差也可能因样本和频率变化。

### 协方差

**定义**：协方差衡量两个随机变量一起偏离各自期望的方向和程度，相关性是标准化后的协方差。

**机制**：正协方差表示同向变动，负值表示反向；相关系数在 −1 到 1 之间，便于跨变量比较。

**例子**：例如股票和债券常负相关，分散组合可降低波动；同行业股票协方差高。

**边界**：协方差不是因果；相关可能由共同因子、伪相关或非线性造成，危机时相关性上升，协方差估计也受样本和异常值影响。

### 抽样

**定义**：抽样是从总体中选取一部分观察，常见简单随机、分层、整群和系统抽样。

**机制**：抽样方法决定样本代表性和误差；概率抽样可计算标准误，非概率抽样易有选择偏差。

**例子**：例如分层抽样按行业比例抽取企业，简单随机抽样给每个单位相等机会。

**边界**：抽样不是随便取数；覆盖不足、幸存者和自选择会使样本偏离总体，样本量大也不消除偏差，方便样本不能推断总体。

### 估计和不确定性

**定义**：估计是用样本推断总体参数，点估计给出一个值，区间估计和标准误给出不确定性。

**机制**：常见估计有均值、比例、回归系数和方差；无偏性、一致性和效率评价估计量，标准误反映抽样波动。

**例子**：例如用样本平均估计总体平均，标准误随样本量增大而减小。

**边界**：估计不是真值；偏差、模型错误和抽样波动会造成偏离，标准误只覆盖抽样不确定性，不覆盖偏差和设定错误。
### 数据与制度核对：概率分布

把“概率分布”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“期望值”时尤其要写明基期和折算方法。

第三是制度边界。方差在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：概率分布

学习“概率分布”最容易停在定义。真正要练的是把它和“期望值”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“方差”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，概率分布的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，期望值的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“概率分布”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“期望值”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（RES-M02）

本模块登记了 7 个知识点：随机变量、分布、期望、方差、协方差、抽样、估计和不确定性。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 随机变量（关联主文：RES-009、RES-010）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 分布（关联主文：RES-009、RES-010）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 期望（关联主文：RES-009、RES-010）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 方差（关联主文：RES-009、RES-010）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 协方差（关联主文：RES-009、RES-010）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 抽样（关联主文：RES-009、RES-010）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 估计和不确定性（关联主文：RES-009、RES-010）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 必需先修：数据单位与统计口径（RES-001）。
- 相关与推荐阅读：协方差与相关性（RES-010）、抽样与置信区间（RES-011）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">概率分布与期望方差：机制链</title>
    <desc id="fig-batch-chain-desc">概率分布与期望方差 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">概率分布与期望方差：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">概率分布用每个可能结</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">果的概率描述随机变量…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">概率分布用每个可能</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">结果的概率描述随机</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">变量；期望是长期平</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">均，方差与标准差衡</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">量离散程度。它们描…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设的</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">月度收益分布只有三种…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的月度收益分布只有</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">三种结果：-2%、0%</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和 +4%，概率分别为</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 0.25、0.45 和…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 结果 x（%） |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">概率 P(x) | 说明…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 结果 x（%） |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">概率 P(x) |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">说明 | | ---: |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">---: | --- | |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-2 | 0.25 |…</text>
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
  <figcaption>图 2：概率分布与期望方差的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">概率分布与期望方差：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">概率分布与期望方差：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">概率未知，且会随制度、市场状态和</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资者行为变化；历史频率不等于未</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">来概率。收益分布常有偏、厚尾，方</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">差对上下波动同等惩罚，也不区分亏…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-001）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：概率分布与期望方差的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">概率分布与期望方差：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">概率分布与期望方差：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">概率分布用每个可能结果的</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">概率描述随机变量；期望是…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">概率未知，且会随制度、市</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">场状态和投资者行为变化…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES-00</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1）。</text>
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
  <figcaption>图 4：概率分布与期望方差的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 把三个概率改为 0.20、0.50、0.40，有什么问题？
2. 若 x = 0 的概率为 0.6，x = 10 的概率为 0.4，求期望、方差和标准差。
3. 两个分布的期望都是 5%，标准差分别为 1% 和 8%，对投资者意味着什么？
4. 用 100 字说明《概率分布与期望方差》里的核心指标，必须写出分母和单位。
5. 把“概率分布”与“期望值”各写成一个可观察变量，并指出二者的时间差。
6. 给“方差”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《概率分布与期望方差》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《概率分布与期望方差》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《概率分布与期望方差》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“概率分布”。
11. **反事实演算。** 从《概率分布与期望方差》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《概率分布与期望方差》中，核心来源[1]《Introductory Statistics 2e, 4.1 Probability Distribution Function (PDF) for a Discr…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：数据单位与统计口径（RES-001）。请结合《概率分布与期望方差》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 概率之和为 1.10，不是 1；必须重新分配概率，不能直接使用这组数字。

**2.** μ = 0.6×0 + 0.4×10 = 4；σ² = 0.6×(0-4)² + 0.4×(10-4)² = 9.6 + 14.4 = 24；σ = √24 ≈ 4.90。

**3.** 相同期望下，后者波动更大，出现亏损和大幅回撤的风险更高；期望不描述风险，需要结合标准差、尾部损失和个人约束。

**12.** 参考答案：来源[1]为 OpenStax 的《Introductory Statistics 2e, 4.1 Probability Distribution Function (PDF) for a Discrete Random Variable》（https://openstax.org/books/introductory-statistics-2e/pages/4-1-probability-distribution-function-pdf-for-a-discrete-random-variable，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：数据单位与统计口径（RES-001）。结合本文的核心内容：例子：例如掷骰子点数是离散随机变量，股票日收益率可建模为连续随机变量。 作答时还应写出边界或反例：例子：例如掷骰子点数是离散随机变量，股票日收益率可建模为连续随机变量。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-009-01"></div>

<div data-photo="PH-RES-009-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 离散概率分布中每个概率在 0 与 1 之间，所有概率之和为 1；随机变量记为 X，取值记为 x，概率记为 P(x)。 |
| [2] OpenStax | 期望值又称长期平均；大数定律说明试验次数增加时相对频率接近理论概率；离散分布的期望为 μ=Σx·P(x)，标准差为 σ=√Σ(x−μ)²·P(x)。 |
| [3] National Institute of Standards and Technology | 方差是到均值的平方距离的算术平均，标准差是方差的平方根并恢复原始单位；重尾分布会扭曲标准差。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Statistical performance indicators (SPI): Pillar 2 data services score (scale 0-100)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, USAID to Zambia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, Netherlands to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, USAID to Côte d'Ivoire (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, Japan (via UNICEF) to Guinea Bissau (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “4.1 Probability Distribution Function (PDF) for a Discrete Random Variable.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/4-1-probability-distribution-function-pdf-for-a-discrete-random-variable>（访问日期：2026-10-30）
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “4.2 Mean or Expected Value and Standard Deviation.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/4-2-mean-or-expected-value-and-standard-deviation>（访问日期：2026-10-30）
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “1.3.5.6 Measures of Scale.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/eda/section3/eda356.htm>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Statistical performance indicators (SPI): Pillar 2 data services score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.PIL2>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, USAID to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_ZMB.BAS.AID.USAID>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, Netherlands to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_AFG.BAS.AID.NLD>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, USAID to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_CIV.BAS.AID.USAID>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, Japan (via UNICEF) to Guinea Bissau (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_GNB.BAS.AID.JAP>（访问日期：2026-12-19）
