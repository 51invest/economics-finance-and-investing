---
lang: zh-CN
title: "数学基础"
slug: mathematical-foundations
summary: "研究用的数学，是把问题写成函数、约束和可计算步骤，并知道近似什么时候失效；它不只是公式堆。"
---


## 问题

**数学基础**（mathematical foundations）要解决的问题是：怎样把一个经济或金融问题写成函数、约束与可计算步骤，并知道近似何时成立、数值求解何时失败。它是一种建模语言，不只是公式堆；同一个问题用比率、对数或微分表达，会得到不同的直觉与误差。

## 输入

**输入**（inputs）包括变量定义、单位、时间尺度、数据范围与精度要求。先写清“增长率是同比还是环比”“价格是名义还是实际”“收益是算术还是几何”，再选择数学工具。输入口径错，后面的推导再漂亮也没有意义。

## 假设

**假设**（assumptions）包括函数形式、连续性、可微性、线性化范围、独立性与数值收敛条件。常见近似有：小变化下用一阶微分代替实际变化；增长率用对数差近似；大样本用正态近似。每个近似都有适用区间，超出区间误差会迅速放大[3]。

## 步骤

**步骤**（steps）可以归为四组：写问题（变量、单位、关系或目标、约束）；选表示（比率、对数、微分）；求解（解析或数值，并检查收敛）；查边界（定义域、误差、稳定性与敏感性）[4][5]。

例如，一个增长问题可以写成：期末值 = 期初值 × (1 + g)^n；取对数后变为 ln(期末/期初) = n × ln(1 + g)。当 g 较小时，ln(1+g) ≈ g，于是“年增长 g、持续 n 年”的累计对数增长约为 n×g。这个近似在 g=7%、n=10 时仍然较准，但在 g=30% 时会明显低估。

### 一个可算例

设期初为 100，年增长 7%，共 10 年。精确终值是 100×1.07^10≈196.72；累计对数增长为 10×ln(1.07)≈0.6766，折回倍数 e^0.6766≈1.9672，与精确值几乎一致。若用 10×0.07=0.70 近似，e^0.70≈2.0138，会高估约 4.7 个百分点。增长越高，线性近似越差：

| 年增长 g | ln(1+g) | 线性近似 g | 误差 g−ln(1+g) | 相对 ln(1+g) 的误差 |
| --- | --- | --- | --- | --- |
| 5% | 0.04879 | 0.05000 | 0.00121 | 2.5% |
| 7% | 0.06766 | 0.07000 | 0.00234 | 3.5% |
| 10% | 0.09531 | 0.10000 | 0.00469 | 4.9% |
| 20% | 0.18232 | 0.20000 | 0.01768 | 9.7% |
| 30% | 0.26236 | 0.30000 | 0.03764 | 14.3% |

这张表说明：小增长时线性近似够用，30% 这样的增长就不能拿 g 直接替代 ln(1+g)。数值为教学假设，可用计算器复算。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-res-025-chain-title fig-res-025-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-res-025-chain-title">数学基础：三段判断链</title>
    <desc id="fig-res-025-chain-desc">写问题：目标、变量与约束；求解：解析解或数值近似；查边界：定义域、误差与稳定性</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">写问题</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">目标、变量与约束</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">求解</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">解析解或数值近似</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">查边界</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">定义域、误差与稳定性</text>
  </svg>
  <figcaption>图 1：数学基础的三段判断链——写问题 → 求解 → 查边界。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 结果解读

**结果解读**（interpreting results）要区分水平、增长率与弹性：水平变化依赖单位，增长率要对基期，弹性是无单位的比例。数值解要报告收敛标准、迭代次数与误差；优化结果要说明是局部还是全局最优，约束是否 binding[4][5]。

## 失败条件

**失败条件**（failure conditions）包括：函数在定义域内不连续或不可微；线性化超出有效区间；矩阵奇异或条件数过大；优化陷入局部最优；数值迭代不收敛；单位不一致导致量纲错误。失败常常源于模型假设与数据条件不匹配，而不是“算错了”[4][5]。

## 复现与验证

**复现与验证**（reproduction）要求保存代码、数据、参数与随机种子；用解析解、已知特例或蒙特卡洛交叉检验数值结果。敏感性分析要改变关键参数与初值，报告结果范围而不是单点数字[1][2][3][4][5]。

<!-- kp-supplement:start -->
## 知识点精读

### 函数

**定义**：函数是把一个输入映射到一个输出的关系，定义域是允许输入，值域是可能输出。

**机制**：线性函数按固定斜率变化，指数函数按固定比例变化，非线性函数可描述饱和、阈值和交互；金融中用于价格、收益和模型关系。

**例子**：例如储蓄按固定利率线性增长，复利按指数增长，需求曲线可能非线性。

**边界**：函数不是因果证明；拟合关系可能虚假、定义域外推危险，分段和跳跃也使单一函数不适用，需结合机制和假设。

### 比例

**定义**：比例是比较两个量的相对大小，百分比是把比例乘以 100，比率常用于标准化不同规模的量。

**机制**：比例可消除规模影响，但分母选择、单位和基期决定含义；人均、负债率和利润率都是比率。

**例子**：例如 GDP 增长 5% 是相对上年的比例，债务/GDP 是存量对流量比率。

**边界**：比例不是绝对量；小基数会放大百分比，分母为零或负无意义，比率也可能掩盖分布和组成变化，不能只看一个比例。

### 对数

**定义**：对数是把乘法关系转为加法关系的变换，常用自然对数和以 10 为底的对数。

**机制**：对数压缩大数、稳定方差，适合增长率和长尾数据；对数差近似百分比变化，对数坐标把等比例变化显示为等距离。

**例子**：例如从 1 到 10 和从 10 到 100 在对数轴上距离相同，都代表十倍。

**边界**：对数不是万能；零和负数无法取对数，近似只在变化小时成立，对数变换也会改变模型解释和误差结构，需谨慎反变换。

### 增长

**定义**：增长是变量随时间增加，常用环比、同比、复合年增长率和指数增长描述。

**机制**：简单增长率按基期计算，CAGR 把多期总增长折成年化，指数增长按固定比例复利；翻倍时间约为 70 除以增长率百分数。

**例子**：例如投资从 100 到 121、两年，CAGR 为 10%；年增 7% 约十年翻倍。

**边界**：增长不是单一数字；基数、通胀、人口和汇率会改变，负增长和波动使 CAGR 失真，外推指数增长常忽略资源约束。

### 微积分

**定义**：微积分研究变化率和累积量，导数是瞬时变化率，积分是连续累积。

**机制**：导数用于边际分析、最优化和灵敏度，积分用于从流量得到存量、从密度得到总量；金融中用于久期、概率和连续复利。

**例子**：例如边际成本是总成本对产量的导数，连续复利是利率的指数累积。

**边界**：微积分不是只适用于平滑函数；跳跃、厚尾和离散数据需其他工具，局部导数也不能推断全局或因果，模型假设很重要。

### 线性代数

**定义**：线性代数研究向量、矩阵、线性变换和方程组，是回归、组合优化和机器学习的计算基础。

**机制**：矩阵乘法表示线性组合，特征值分解和奇异值分解降维，最小二乘用矩阵求解回归系数。

**例子**：例如资产收益矩阵乘以权重向量得到组合收益，协方差矩阵描述风险。

**边界**：线性代数不是模型本身；线性假设可能错误，矩阵奇异和共线性使解不稳定，特征值解释也依赖标准化和领域知识。

### 优化和数值方法

**定义**：优化是在约束下寻找目标函数的最大值或最小值，数值方法用迭代近似求解。

**机制**：梯度下降沿负梯度更新，牛顿法用二阶信息，约束优化用拉格朗日或投影；收敛速度、局部最优和数值稳定性是关键。

**例子**：例如组合优化在风险预算约束下最大化预期收益，用梯度或二次规划求解。

**边界**：优化不是找到真最优；非凸、噪声和约束冲突会产生局部解，过拟合和数值误差也会误导，目标函数写错会优化错误的东西。
### 数据与制度核对：数学基础

把“数学基础”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“对数”时尤其要写明基期和折算方法。

第三是制度边界。微积分在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：数学基础

学习“数学基础”最容易停在定义。真正要练的是把它和“对数”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“微积分”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，数学基础的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，对数的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“数学基础”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“对数”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（RES-M01）

本模块登记了 7 个知识点：函数、比例、对数、增长、微积分、线性代数、优化和数值方法。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 函数（关联主文：RES-025、RES-028）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 比例（关联主文：RES-025、RES-028）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 对数（关联主文：RES-025、RES-028）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 增长（关联主文：RES-025、RES-028）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 微积分（关联主文：RES-025、RES-028）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 线性代数（关联主文：RES-025、RES-028）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 优化和数值方法（关联主文：RES-025、RES-028）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：数值稳定性：条件数、矩阵求逆与浮点误差（RES-036）、数学基础：“函数”与“比例”的案例研判（RES-051）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| RES-001 | 数据单位与统计口径 | 先修 |
| RES-006 | 指数化对数与增长率 | 建议阅读 |
| RES-009 | 概率分布与期望方差 | 建议阅读 |
| RES-013 | 线性回归入门 | 建议阅读 |
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">数学基础：机制链</title>
    <desc id="fig-batch-chain-desc">数学基础 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数学基础：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究用的数学，是把问</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">题写成函数、约束和可…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究用的数学，是把</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题写成函数、约束</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和可计算步骤，并知</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">道近似什么时候失效</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；它不只是公式堆。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题：数学基础（mathe</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">matical foundatio…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题：数学基础（mat</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hematical</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">foundations）要解</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">决的问题是：怎样把</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一个经济或金融问题…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">结果解读</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">结果解读（interpret</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ing results）要区分…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">结果解读（interpr</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">eting results）要</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">区分水平、增长率与</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">弹性：水平变化依赖</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位，增长率要对基…</text>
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
  <figcaption>图 2：数学基础的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">数学基础：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数学基础：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">失败条件（failure conditions）</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">包括：函数在定义域内不连续或不可</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">微；线性化超出有效区间；矩阵奇异</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">或条件数过大；优化陷入局部最优…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 知识 ID | 标题 | 关系 | |</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">--- | --- | --- | | RES-001</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 数据单位与统计口径 | 先修 |</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| RES-006 |…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：数学基础的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">数学基础：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数学基础：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究用的数学，是把问题写</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成函数、约束和可计算步骤…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">失败前提（risk prerequi</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">site）包括：函数在定义域…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 知识 ID | 标题 | 关系 | | ---</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | --- | | RES-001 |…</text>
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
  <figcaption>图 4：数学基础的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 概念辨别：说明为什么增长率用对数差近似，而水平变化不能直接相减。
2. 计算或推理：用 ln(1.07)≈0.0677，估算 7% 增长 10 年的累计倍数，并与 1.07^10 比较。
3. 适用条件：举一个线性化近似失效的例子。
4. **来源复核（高阶）。** 在《数学基础》中，核心来源[1]《SI Units》（NIST Physical Measurement Laboratory）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：| RES-001 | 数据单位与统计口径 | 先修 |。请结合《数学基础》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《数学基础》的「函数」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《数学基础》对「函数」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《数学基础》的「比例」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《数学基础》对「比例」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《数学基础》的「对数」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《数学基础》对「对数」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 增长率是比例乘法。对数差 log(y_t/y_{t−1}) 把“先涨 10%、再涨 10%”变成可加的 0.0953+0.0953，而水平差依赖单位和基期，不能跨序列直接相加。

**2.** 10×ln(1.07)≈0.6766，e^0.6766≈1.967，累计增长约 96.7%；1.07^10≈1.967，两者一致。若用 0.70 近似，e^0.70≈2.014，会高估约 4.7 个百分点。

**3.** 30% 的年增长就是反例：ln(1.3)≈0.262，而线性近似用 0.30；十年后 e^3≈20.09 倍，真实 1.3^10≈13.79 倍，误差很大。增长大或函数弯曲强时，应直接用精确式或高阶展开。

**4.** 参考答案：来源[1]为 NIST Physical Measurement Laboratory 的《SI Units》（https://www.nist.gov/pml/owm/metric-si/si-units，访问日期 2026-11-21），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：| RES-001 | 数据单位与统计口径 | 先修 |。结合本文的核心内容：例子：例如储蓄按固定利率线性增长，复利按指数增长，需求曲线可能非线性。 作答时还应写出边界或反例：例子：例如储蓄按固定利率线性增长，复利按指数增长，需求曲线可能非线性。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：函数是把一个输入映射到一个输出的关系，定义域是允许输入，值域是可能输出。 机制：线性函数按固定斜率变化，指数函数按固定比例变化，非线性函数可描述饱和、阈值和交互；金融中用于价格、收益和模型关系。

**7.** 参考答案：边界：函数不是因果证明；拟合关系可能虚假、定义域外推危险，分段和跳跃也使单一函数不适用，需结合机制和假设。 例子：例如储蓄按固定利率线性增长，复利按指数增长，需求曲线可能非线性。

**8.** 参考答案：定义：比例是比较两个量的相对大小，百分比是把比例乘以 100，比率常用于标准化不同规模的量。 机制：比例可消除规模影响，但分母选择、单位和基期决定含义；人均、负债率和利润率都是比率。

**9.** 参考答案：边界：比例不是绝对量；小基数会放大百分比，分母为零或负无意义，比率也可能掩盖分布和组成变化，不能只看一个比例。 例子：例如 GDP 增长 5% 是相对上年的比例，债务/GDP 是存量对流量比率。

**10.** 参考答案：定义：对数是把乘法关系转为加法关系的变换，常用自然对数和以 10 为底的对数。 机制：对数压缩大数、稳定方差，适合增长率和长尾数据；对数差近似百分比变化，对数坐标把等比例变化显示为等距离。

**11.** 参考答案：边界：对数不是万能；零和负数无法取对数，近似只在变化小时成立，对数变换也会改变模型解释和误差结构，需谨慎反变换。 例子：例如从 1 到 10 和从 10 到 100 在对数轴上距离相同，都代表十倍。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-025-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] NIST Physical Measurement Laboratory | NIST 的 SI 单位页面给出七个基本单位及其定义与导出单位规则；量纲一致性要求单位与运算匹配。本文用其支持单位、量纲与输入口径。 |
| [2] National Institute of Standards and Technology | DLMF 4.2 给出对数定义、换底、乘积/商/幂规则与常用近似；对数把乘法转成加法，可用于增长率与累计增长。本文用其支持对数差与增长率近似。 |
| [3] OpenStax, Rice University | 线性近似用切线 L(x)=f(a)+f'(a)(x-a) 在点 a 附近代替函数，微分 dy=f'(a)dx 估计小变化；近似误差随离 a 的距离与曲率增大，超出局部区间可能失效。本文用其支持一阶线性化与误差范围。 |
| [4] Cambridge University Press, 2020 | 该书覆盖线性代数、解析几何、矩阵分解、向量微积分、概率与优化；优化部分讨论梯度下降、凸性、约束与收敛条件；数值计算强调条件数与稳定性。本文用其支持矩阵、优化与收敛/条件数。 |
| [5] SciPy documentation | SciPy optimize 提供无约束/约束最小化、局部与全局优化、最小二乘与根求解；结果对象报告迭代次数、收敛状态与容忍度；局部最优与初值、算法和约束设置有关。本文用其支持数值求解、约束与收敛检验。 |
| [6] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in higher level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CE2, Mathematics, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Georgia, grade 9, Language, students in highest level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CM2, Mathematics, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. https://www.nist.gov/pml/owm/metric-si/si-units（访问日期：2026-10-30）
2. National Institute of Standards and Technology. *NIST Digital Library of Mathematical Functions, 4.2 Logarithm*. National Institute of Standards and Technology. https://dlmf.nist.gov/4.2（访问日期：2026-10-30）
3. OpenStax. *Calculus Volume 1, 4.2 Linear Approximations and Differentials*. OpenStax, Rice University. https://openstax.org/books/calculus-volume-1/pages/4-2-linear-approximations-and-differentials（访问日期：2026-11-21）
4. Marc Peter Deisenroth, A. Aldo Faisal and Cheng Soon Ong. *Mathematics for Machine Learning*. Cambridge University Press, 2020. https://mml-book.github.io/book/mml-book.pdf（访问日期：2026-11-21）
5. SciPy. *Optimization (scipy.optimize)*. SciPy documentation. https://docs.scipy.org/doc/scipy/reference/optimize.html（访问日期：2026-11-21）
7. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
8. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in higher level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.17_GEO.LEAR.TEST.9.MAT.HIGH>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Niger, CE2, Mathematics, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.17_NER.LEAR.TEST.CE2.MATH.OPTIM>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Language, students in highest level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.18_GEO.LEAR.TEST.9.LAG.HIGHEST>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Niger, CM2, Mathematics, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.18_NER.LEAR.TEST.CM2.MATH.OPTIM>（访问日期：2026-12-19）
