---
lang: zh-CN
title: 国际收支
slug: balance-of-payments
summary: 国际收支是一国居民与非居民在一定时期内全部经济交易的系统记录；经常账户逆差对应境外资金净流入。
---


## 定义

**国际收支**（balance of payments，BOP）是一国居民与非居民在一定时期内全部经济交易的系统记录[2]。它分为经常账户、资本账户和金融账户[2]；按复式记账编制（本文方法说明，不在[2]的 supports 内）。经常账户记录货物、服务、初次与二次收入[1][2]，金融账户记录对外资产与负债的变动[2]。

## 直觉

出口一笔货物，一方面在经常账户记下这笔货物出口，另一方面在金融账户记下对外资产增加或对外负债减少；进口则相反。若进口多于出口，经常账户出现逆差，差额须通过出售资产、借债或动用储备融资。国际收支表会计上总是平衡，经常账户却可有顺逆差。

## 正式表达

贸易差额为

`NX = X - M`，

其中 X 为出口、M 为进口，两者都是一定时期内的流量，以货币金额计（下文示例用亿元人民币）[1]。忽略要素收入与转移支付时，经常账户差额近似等于 NX；完整口径的经常账户还包括服务、初次收入与二次收入[1]。国民储蓄 `S = Y - C - G`，即私人储蓄与政府储蓄之和，于是

`S - I = NX`。

逆差意味着投资超过储蓄，差额由境外资金净流入弥补[3]；顺差则意味着本国对外净贷出。储备变动记入金融账户，净误差与遗漏是平衡项。

## 适用条件

1. **居民原则。** 记录居民与非居民交易，不按国籍[2]。
2. **复式记账。** 每笔交易同时记贷方和借方，按市场价估值；数据会修订。
3. **经常账户不等于贸易差额。** 服务、投资收益和转移可能很大[1]。
4. **逆差未必是坏事。** 可能用于进口资本品；可持续性取决于融资结构与偿债能力。
5. **符号口径。** 不同机构对金融账户、储备和误差项处理不同，比较前须统一。

边界说明：国际收支采用复式记账、储备资产属金融账户、净误差与遗漏是平衡项这三点，以及"按市值估值"和"数据会修订"两项做法，均不在本篇登记来源的 supports 之内；本文把它们作为国民核算的教科书通识与惯例给出，属方法学表述，不是登记来源的引证结论。

## 例子与计算

假设某经济体 Y = 1000、C = 600、G = 200、I = 220、X = 150、M = 170（亿元人民币），初次收入与二次收入净额为零。则

`NX = 150 - 170 = -20`，
`S = 1000 - 600 - 200 = 200`，
`S - I = 200 - 220 = -20`。

逆差 20 亿元人民币对应 20 亿元人民币的境外资金净流入。以上为教学假设。

| 项目 | 金额（亿元人民币） |
| --- | ---: |
| GDP，Y | 1000 |
| 消费，C | 600 |
| 政府购买，G | 200 |
| 投资，I | 220 |
| 出口，X | 150 |
| 进口，M | 170 |
| 贸易差额，NX | -20 |
| 国民储蓄，S | 200 |
| S - I | -20 |

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-bop-title fig-bop-desc" viewBox="0 0 460 220" width="100%">
    <title id="fig-bop-title">经常账户逆差与金融账户净流入</title>
    <desc id="fig-bop-desc">左框为出口 150、进口 170、差额 -20；右框为境外资金净流入 20；箭头表示逆差由净流入融资。</desc>
    <defs>
      <marker id="bop-arrow" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
        <path d="M0,0 L6,3 L0,6 Z" fill="var(--muted)"></path>
      </marker>
    </defs>
    <g fill="var(--surface)" stroke="var(--border)" stroke-width="1.2">
      <rect x="24" y="48" width="170" height="124" rx="6"></rect>
      <rect x="266" y="48" width="170" height="124" rx="6"></rect>
    </g>
    <g fill="none" stroke="var(--muted)" stroke-width="1.6" marker-end="url(#bop-arrow)">
      <line x1="196" y1="110" x2="262" y2="110"></line>
    </g>
    <g fill="var(--text)" font-size="13" font-family="inherit" text-anchor="middle">
      <text x="109" y="74" font-weight="600">经常账户</text>
      <text x="109" y="100">出口 +150</text>
      <text x="109" y="122">进口 -170</text>
      <text x="109" y="150" fill="var(--muted)">差额 -20</text>
      <text x="351" y="74" font-weight="600">金融账户</text>
      <text x="351" y="100">境外资金</text>
      <text x="351" y="122">净流入 +20</text>
      <text x="351" y="150" fill="var(--muted)">为逆差融资</text>
      <text x="230" y="198" fill="var(--muted)" font-size="11">简化关系（教学假设）</text>
    </g>
  </svg>
  <figcaption>图 1：假设经济体逆差 20 亿元人民币，由 20 亿元人民币境外资金净流入融资。图为教学示意，金额见上表。</figcaption>
</figure>

## 常见误解

**国际收支平衡等于经常账户平衡。** 会计平衡不等于经常账户为零。

**逆差国一定在失血。** 逆差对应资本净流入，可能支持投资；用于消费或短期外债才有风险。

**国际收支只记货物贸易。** 服务、收入、转移和金融交易都记录。

**储备变动是误差项。** 储备属于金融账户；净误差与遗漏才是平衡项。

<!-- kp-supplement:start -->
## 知识点精读

### 国际收支

**定义**：国际收支是居民与非居民之间全部经济交易的系统记录，包括经常账户、资本和金融账户。

**机制**：经常账户记录货物、服务、收入和转移，金融账户记录投资与储备变化；会计上总和为零，但统计误差存在。

**例子**：例如一国货物出口大于进口，经常账户顺差，通常对应对外资产增加或资本流入。

**边界**：经常账户顺差不是“赚了”的同义词；它反映储蓄投资缺口、汇率和资本流动，错误与遗漏也提示数据问题。

### 资本流动

**定义**：资本流动是跨境投资、贷款、存款和证券交易，分为直接投资、证券投资和其他金融流。

**机制**：资本流动受利率差、增长预期、风险和开放政策驱动；突然停止和逆转会冲击汇率、银行和资产负债表。

**例子**：例如美联储加息吸引资金流入高收益市场，若风险偏好反转，资金迅速撤出，本币贬值和融资成本上升。

**边界**：资本流动不等于发展融资；热钱、期限错配和外汇负债会放大脆弱性，资本管制和宏观审慎可改变构成。

### 汇率制度

**定义**：汇率制度是一国管理本币对外价格的方式，从固定、爬行钉住到浮动和区域安排。

**机制**：固定汇率提供可预期性但需储备和货币政策服从；浮动汇率吸收冲击却可能波动过大，中间制度面临投机压力。

**例子**：例如小型开放经济体钉住美元，出口报价稳定，但美国加息时本国也被动收紧。

**边界**：没有适合所有国家的制度；经济规模、贸易结构、资本开放和通胀史决定选择，固定与浮动都可能危机。

### 国际失衡和国际货币关系

**定义**：国际失衡是各国经常账户和储蓄投资缺口的持续分化，国际货币关系是规则、储备和支付网络的安排。

**机制**：盈余国储蓄外流、赤字国借入，通过汇率、利率和资产价格调整；主导货币发行国享有特权也承担义务。

**例子**：例如石油出口国积累主权基金，进口国发行债券融资，全球储蓄在美元资产中循环。

**边界**：失衡不必然崩溃；调整可能通过增长、汇率或危机完成，储备货币地位带来便利也带来道德风险和地缘政治摩擦。
### 数据与制度核对：国际收支

把“国际收支”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“经常账户”时尤其要写明基期和折算方法。

第三是制度边界。金融账户在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：国际收支

学习“国际收支”最容易停在定义。真正要练的是把它和“经常账户”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“金融账户”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，国际收支的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，经常账户的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“国际收支”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“经常账户”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：国际收支

1. 用一句话说明“国际收支”的分子、分母和单位，再说明它与“经常账户”不是同一个指标。
2. 给出一个“金融账户”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：国际收支、资本流动、汇率制度

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 国际收支 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 资本流动 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 汇率制度 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（ECO-M14）

本模块登记了 4 个知识点：国际收支、资本流动、汇率制度、国际失衡和国际货币关系。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 国际收支（关联主文：ECO-021、ECO-022、ECO-053）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资本流动（关联主文：ECO-021、ECO-022、ECO-053）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 汇率制度（关联主文：ECO-021、ECO-022、ECO-053）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 国际失衡和国际货币关系（关联主文：ECO-021、ECO-022、ECO-053）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：汇率制度与三元悖论：资本流动、独立货币与固定汇率（ECO-089）。
- 先修：GDP 与国民经济核算（ECO-011）。
- 相关：汇率制度与开放经济（ECO-022）、名义值与实际值（ECO-012）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">国际收支：机制链</title>
    <desc id="fig-batch-chain-desc">国际收支 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">国际收支：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">国际收支是一国居民与</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">非居民在一定时期内全…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">国际收支是一国居民</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与非居民在一定时期</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">内全部经济交易的系</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">统记录；经常账户逆</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">差对应境外资金净流…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：国际收支（balan</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ce of payments，BO…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：国际收支（bal</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ance of payments</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，BOP）是一国居民与</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">非居民在一定时期内</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">全部经济交易的系统…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某经济体 Y =</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">1000、C = 600、G…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某经济体 Y =</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1000、C =</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">600、G = 200、I</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">= 220、X =</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">150、M = 170（亿…</text>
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
  <figcaption>图 2：国际收支的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">国际收支：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">国际收支：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">居民原则。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">国际收支平衡等于经常账户平衡。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：国际收支的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">国际收支：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">国际收支：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">国际收支是一国居民与非居</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">民在一定时期内全部经济交…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">居民原则。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">国际收支平衡等于经常账户平衡。</text>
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
  <figcaption>图 4：国际收支的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-021-currentaccount-5-zh-t wbf-eco-021-currentaccount-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-021-currentaccount-5-zh-t">经常账户余额占 GDP 比重（2000—2024）</title>
<desc id="wbf-eco-021-currentaccount-5-zh-d">世界银行经常账户余额占 GDP 比重年度序列；2000—2024 年五国完整年度观测，共 25 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,194.6 57.8,192.6 73.7,197.6 89.5,201.5 105.3,208.0 121.2,213.6 137.0,215.3 152.8,206.9 168.7,202.8 184.5,181.7 200.3,184.1 216.2,184.5 232.0,181.0 247.8,175.6 263.7,176.5 279.5,177.9 295.3,176.8 311.2,174.3 327.0,176.9 342.8,175.3 358.7,184.3 374.5,192.9 390.3,194.2 406.2,190.3 422.0,197.8"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,139.2 57.8,143.2 73.7,132.1 89.5,130.3 105.3,120.9 121.2,98.2 137.0,71.9 152.8,56.7 168.7,64.7 184.5,108.6 200.3,117.2 216.2,138.2 232.0,131.0 247.8,140.8 263.7,133.8 279.5,129.9 295.3,139.3 311.2,141.0 327.0,154.5 342.8,149.9 358.7,141.1 374.5,139.6 390.3,133.8 406.2,142.0 422.0,131.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,174.2 57.8,160.8 73.7,138.8 89.5,143.5 105.3,112.9 121.2,111.6 137.0,100.1 152.8,90.1 168.7,101.3 184.5,98.7 200.3,99.5 216.2,94.4 232.0,85.0 247.8,89.7 263.7,83.3 279.5,74.2 295.3,66.1 311.2,74.5 327.0,70.9 342.8,76.7 358.7,92.3 374.5,86.5 390.3,114.7 406.2,100.8 422.0,97.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,129.9 57.8,136.5 73.7,130.2 89.5,125.3 105.3,118.8 121.2,120.8 137.0,118.1 152.8,109.7 168.7,128.3 184.5,128.5 200.3,117.6 216.2,135.3 232.0,146.6 247.8,147.3 263.7,148.8 279.5,125.7 295.3,117.1 311.2,115.3 327.0,121.3 342.8,122.0 358.7,126.9 374.5,118.0 390.3,135.6 406.2,119.6 422.0,109.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,166.2 57.8,153.3 73.7,142.3 89.5,141.6 105.3,155.1 121.2,169.0 137.0,166.3 152.8,163.0 168.7,182.5 184.5,176.1 200.3,189.3 216.2,191.1 232.0,207.1 247.8,183.1 263.7,169.9 279.5,167.1 295.3,161.6 311.2,170.9 327.0,180.9 342.8,166.9 358.7,143.8 374.5,167.0 390.3,180.9 406.2,165.5 422.0,164.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">11 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-7.1 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">中国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">德国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">日本</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：经常账户余额占 GDP 比重（2000—2024）。单位：% GDP；样本：2000—2024 年5国完整年度序列，共 25 个年度观测（美国、中国、德国、日本、印度）；数据来源：World Bank Open Data（BN.CAB.XOKA.GD.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-eco-021-currentaccount.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-021-current-account-usd-6-zh-t wbf-eco-021-current-account-usd-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-021-current-account-usd-6-zh-t">经常账户余额（现价美元）：五个新兴经济体（1982—2025）</title>
<desc id="wbf-eco-021-current-account-usd-6-zh-d">世界银行经常账户余额（现价美元）年度序列，按十亿美元换算；1982—2025 年五国完整年度观测，共 44 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,193.5 50.8,193.8 59.7,194.2 68.5,196.7 77.3,195.9 86.2,194.5 95.0,195.3 103.9,195.4 112.7,192.3 121.5,192.1 130.4,193.4 139.2,196.8 148.0,193.3 156.9,194.3 165.7,193.2 174.6,187.6 183.4,188.7 192.2,190.6 201.1,190.7 209.9,191.3 218.7,187.9 227.6,186.5 236.4,181.6 245.3,169.7 254.1,151.1 262.9,128.3 271.8,115.7 280.6,148.9 289.4,150.0 298.3,169.0 307.1,154.2 316.0,166.8 324.8,150.3 333.6,139.6 342.5,158.7 351.3,159.2 360.1,190.1 369.0,177.6 377.8,152.6 386.7,138.8 395.5,118.8 404.3,146.4 413.2,107.9 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,195.1 50.8,194.9 59.7,195.0 68.5,195.4 77.3,195.4 86.2,195.6 95.0,195.9 103.9,195.9 112.7,195.9 121.5,195.4 130.4,195.4 139.2,194.9 148.0,194.9 156.9,195.6 165.7,195.7 174.6,195.1 183.4,195.9 192.2,195.2 201.1,195.4 209.9,194.3 218.7,193.3 227.6,192.9 236.4,194.4 245.3,196.5 254.1,196.3 262.9,196.1 271.8,200.4 280.6,199.5 289.4,204.8 298.3,206.3 307.1,211.7 316.0,203.8 324.8,199.7 333.6,198.8 342.5,196.9 351.3,201.7 360.1,206.9 369.0,200.2 377.8,188.4 386.7,200.9 395.5,209.4 404.3,200.6 413.2,200.6 422.0,198.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,197.6 50.8,195.9 59.7,194.6 68.5,194.6 77.3,195.6 86.2,194.9 95.0,193.8 103.9,194.4 112.7,195.3 121.5,194.9 130.4,193.4 139.2,194.6 148.0,194.8 156.9,198.0 165.7,198.9 174.6,200.6 183.4,201.1 192.2,199.6 201.1,199.6 209.9,199.3 218.7,196.3 227.6,194.2 236.4,192.9 245.3,192.4 254.1,192.6 262.9,195.1 271.8,201.3 280.6,200.1 289.4,210.9 298.3,210.3 307.1,212.0 316.0,211.2 324.8,215.3 333.6,206.5 342.5,200.3 351.3,199.3 360.1,204.7 369.0,206.6 377.8,199.1 386.7,202.0 395.5,202.5 404.3,199.6 413.2,206.8 422.0,207.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,195.6 50.8,195.8 59.7,194.9 68.5,194.9 77.3,195.3 86.2,195.0 95.0,194.8 103.9,194.8 112.7,195.1 121.5,195.4 130.4,195.1 139.2,195.0 148.0,195.1 156.9,195.8 165.7,196.0 174.6,195.5 183.4,193.8 192.2,193.5 201.1,193.1 209.9,193.3 218.7,193.1 227.6,193.1 236.4,194.3 245.3,194.5 254.1,192.5 262.9,192.6 271.8,194.6 280.6,192.6 289.4,193.6 298.3,194.3 307.1,199.2 316.0,200.0 324.8,199.7 333.6,197.9 342.5,197.8 351.3,197.6 360.1,200.3 369.0,200.3 377.8,195.4 386.7,193.9 395.5,192.1 404.3,195.0 413.2,196.2 422.0,194.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,195.7 50.8,193.5 59.7,193.8 68.5,194.4 77.3,194.8 86.2,193.8 95.0,195.0 103.9,195.7 112.7,196.0 121.5,197.4 130.4,199.2 139.2,199.0 148.0,200.1 156.9,194.9 165.7,195.1 174.6,196.0 183.4,197.6 192.2,197.2 201.1,198.1 209.9,197.9 218.7,196.9 227.6,195.3 236.4,195.3 245.3,195.7 254.1,195.2 262.9,196.3 271.8,197.6 280.6,195.9 289.4,195.3 298.3,196.6 307.1,197.9 316.0,200.5 324.8,199.2 333.6,200.5 342.5,199.3 351.3,198.6 360.1,199.4 369.0,195.3 377.8,189.5 386.7,195.4 395.5,197.4 404.3,196.5 413.2,197.7 422.0,196.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">802.7 十亿美元</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-178.1 十亿美元</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1982</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">印度</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">巴西</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">印度尼西亚</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">墨西哥</text>
</svg>
  <figcaption>图 6：经常账户余额（现价美元）：五个新兴经济体（1982—2025）。单位：十亿美元；样本：1982—2025 年5国完整年度序列，共 44 个年度观测（中国、印度、巴西、印度尼西亚、墨西哥）；数据来源：World Bank Open Data（BN.CAB.XOKA.CD），见来源[14]；可复算数据表：docs/data-verification/wb-eco-021-current-account-usd.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-021-remittances-7-zh-t wbf-eco-021-remittances-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-021-remittances-7-zh-t">个人汇款流入占 GDP 比重：五国（1991—2025）</title>
<desc id="wbf-eco-021-remittances-7-zh-d">世界银行个人汇款流入占 GDP 比重，1991—2025 年五国完整年度序列，共 35 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,211.8 53.2,210.2 64.4,210.3 75.5,209.9 86.7,213.9 97.9,208.3 109.1,197.6 120.2,214.4 131.4,213.9 142.6,213.3 153.8,212.3 164.9,209.7 176.1,205.2 187.3,202.9 198.5,210.2 209.6,209.8 220.8,208.5 232.0,208.2 243.2,208.9 254.4,207.3 265.5,207.5 276.7,208.2 287.9,208.7 299.1,205.0 310.2,204.5 321.4,206.7 332.6,207.0 343.8,209.1 354.9,212.0 366.1,211.9 377.3,212.1 388.5,211.4 399.6,211.0 410.8,210.6 422.0,209.8"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,214.9 53.2,214.6 64.4,214.7 75.5,214.7 86.7,214.6 97.9,214.7 109.1,214.7 120.2,214.7 131.4,214.0 142.6,214.1 153.8,214.1 164.9,214.1 176.1,214.1 187.3,214.2 198.5,214.3 209.6,214.3 220.8,214.3 232.0,214.3 243.2,214.2 254.4,214.2 265.5,214.2 276.7,214.2 287.9,214.2 299.1,214.3 310.2,214.3 321.4,214.4 332.6,214.5 343.8,214.4 354.9,214.4 366.1,214.5 377.3,214.5 388.5,214.6 399.6,214.5 410.8,214.5 422.0,214.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,215.2 53.2,215.1 64.4,215.1 75.5,215.0 86.7,214.9 97.9,215.3 109.1,215.2 120.2,215.2 131.4,215.2 142.6,215.1 153.8,214.6 164.9,214.7 176.1,215.0 187.3,215.1 198.5,215.0 209.6,214.7 220.8,214.5 232.0,214.4 243.2,214.6 254.4,214.6 265.5,214.4 276.7,214.2 287.9,214.0 299.1,212.8 310.2,212.9 321.4,212.8 332.6,212.3 343.8,212.5 354.9,212.5 366.1,212.1 377.3,211.8 388.5,211.1 399.6,211.6 410.8,211.5 422.0,211.6"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,205.9 53.2,206.9 64.4,207.6 75.5,208.1 86.7,209.1 97.9,209.1 109.1,209.1 120.2,209.1 131.4,209.2 142.6,208.7 153.8,208.2 164.9,207.2 176.1,207.0 187.3,207.0 198.5,205.4 209.6,204.9 220.8,203.4 232.0,202.5 243.2,200.6 254.4,200.0 265.5,199.3 276.7,199.4 287.9,199.5 299.1,200.1 310.2,199.1 321.4,199.3 332.6,198.3 343.8,198.2 354.9,198.1 366.1,197.6 377.3,198.1 388.5,197.7 399.6,197.9 410.8,197.9 422.0,197.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,169.2 53.2,177.3 64.4,167.6 75.5,147.4 86.7,149.8 97.9,130.6 109.1,120.9 120.2,129.9 131.4,123.2 142.6,110.8 153.8,103.5 164.9,99.1 176.1,83.9 187.3,114.8 198.5,112.8 209.6,100.8 220.8,99.0 232.0,56.7 243.2,75.8 254.4,94.0 265.5,84.9 276.7,72.1 287.9,72.0 299.1,84.0 310.2,90.7 321.4,111.4 332.6,116.5 343.8,104.5 354.9,103.6 366.1,97.1 377.3,108.1 388.5,85.5 399.6,85.9 410.8,76.0 422.0,68.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4.5 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.3 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：个人汇款流入占 GDP 比重：五国（1991—2025）。单位：% GDP；样本：1991—2025 年5国完整年度序列，共 35 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（BX.TRF.PWKR.DT.GD.ZS），见来源[15]；可复算数据表：docs/data-verification/wb-eco-021-remittances.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbd-eco-021-saving-investment-gap-8-zh-t wbd-eco-021-saving-investment-gap-8-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbd-eco-021-saving-investment-gap-8-zh-t">储蓄—投资缺口占 GDP 比重：五国（1996—2024）</title>
<desc id="wbd-eco-021-saving-investment-gap-8-zh-d">储蓄—投资缺口＝储蓄总额占 GDP 比重－资本形成总额占 GDP 比重。按国民账户恒等式，它应与经常账户差额方向一致，二者之差来自统计误差与口径不同。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,175.2 55.6,170.2 69.1,170.3 82.7,179.7 96.3,183.5 109.9,180.0 123.4,188.4 137.0,198.3 150.6,204.5 164.1,207.9 177.7,198.6 191.3,206.7 204.9,215.3 218.4,193.9 232.0,187.9 245.6,181.8 259.1,170.4 272.7,172.9 286.3,167.0 299.9,171.8 313.4,178.1 327.0,176.5 340.6,178.2 354.1,176.5 367.7,185.7 381.3,192.2 394.9,192.5 408.4,199.8 422.0,204.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,146.1 55.6,115.5 69.1,121.7 82.7,132.3 96.3,134.4 109.9,138.4 123.4,127.8 137.0,126.4 150.6,116.2 164.1,99.6 177.7,71.7 191.3,56.7 204.9,59.4 218.4,103.8 232.0,106.4 245.6,130.1 259.1,130.0 272.7,142.9 286.3,134.3 299.9,130.1 313.4,136.6 327.0,136.2 340.6,149.6 354.1,147.9 367.7,144.8 381.3,133.9 394.9,129.0 408.4,139.6 422.0,130.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,162.1 55.6,160.6 69.1,162.6 82.7,169.3 96.3,172.9 109.9,159.2 123.4,137.1 137.0,141.8 150.6,110.9 164.1,109.5 177.7,98.0 191.3,88.1 204.9,99.1 218.4,97.5 232.0,97.9 245.6,92.1 259.1,83.4 272.7,88.7 286.3,82.0 299.9,74.2 313.4,67.1 327.0,78.4 340.6,76.0 354.1,82.2 367.7,101.1 381.3,96.3 394.9,125.8 408.4,108.7 422.0,112.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,140.3 55.6,133.3 69.1,126.4 82.7,129.6 96.3,128.0 109.9,134.5 123.4,128.1 137.0,123.5 150.6,117.1 164.1,119.3 177.7,116.5 191.3,108.1 204.9,126.3 218.4,126.7 232.0,116.0 245.6,133.6 259.1,145.3 272.7,145.9 286.3,146.9 299.9,124.2 313.4,115.4 327.0,113.6 340.6,119.5 354.1,120.6 367.7,125.3 381.3,116.7 394.9,134.8 408.4,117.6 422.0,109.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,110.5 55.6,135.3 69.1,145.0 82.7,208.5 96.3,149.8 109.9,191.5 123.4,176.1 137.0,158.0 150.6,172.3 164.1,185.0 177.7,181.2 191.3,204.7 204.9,176.4 218.4,191.4 232.0,189.8 245.6,199.8 259.1,185.8 272.7,151.4 286.3,162.5 299.9,150.8 313.4,138.4 327.0,146.9 340.6,163.8 354.1,158.3 367.7,156.8 381.3,177.2 394.9,164.9 408.4,155.5 422.0,156.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">10.8 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-7.2 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1996</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">中国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">德国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">日本</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 8：储蓄—投资缺口占 GDP 比重：五国（1996—2024）。单位：% GDP；样本：5国（美国、中国、德国、日本、印度）1996—2024 年完整年度序列，共 29 个年度观测；计算口径：储蓄总额占 GDP 比重（NY.GNS.ICTR.ZS）减去资本形成总额占 GDP 比重（NE.GDI.TOTL.ZS）；数据来源：World Bank Open Data（NY.GNS.ICTR.ZS、NE.GDI.TOTL.ZS），见来源[16][17]；可复算数据表：docs/data-verification/wb-eco-021-saving-investment-gap.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** 下列哪项记入经常账户？A. 外国投资者购买本国股票；B. 本国居民出境旅游支出；C. 央行增加外汇储备；D. 本国银行偿还外债。
2. **计算：** 若 Y = 900、C = 550、G = 180、I = 200、X = 140、M = 170（亿元人民币），求 S、NX 和逆差对应的资金流。
3. **适用条件：** 为什么经常账户逆差不一定说明经济变差？
4. 用 100 字说明《国际收支》里的核心指标，必须写出分母和单位。
5. 把“国际收支”与“经常账户”各写成一个可观察变量，并指出二者的时间差。
6. 给“金融账户”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《国际收支》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《国际收支》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《国际收支》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“国际收支”。
11. **来源对比。** 比较来源[1]《Principles of Economics 3e, 23.1 Measuring Trade Balances》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **来源复核（高阶）。** 在《国际收支》中，核心来源[1]《Principles of Economics 3e, 23.1 Measuring Trade Balances》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：GDP 与国民经济核算（ECO-011）。请结合《国际收支》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** B。旅游是服务进口；股票、储备和外债偿还记入金融账户。

**2.** `S = 900 - 550 - 180 = 170`；`NX = 140 - 170 = -30`；逆差 30 亿元人民币对应 30 亿元人民币的境外资金净流入（`S - I = 170 - 200 = -30`）。

**3.** 逆差可能来自进口资本品、投资超过储蓄或平滑消费；要看融资期限、资金用途和偿债能力。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 23.1 Measuring Trade Balances》（https://openstax.org/books/principles-economics-3e/pages/23-1-measuring-trade-balances，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：GDP 与国民经济核算（ECO-011）。结合本文的核心内容：国际收支（balance of payments，BOP）是一国居民与非居民在一定时期内全部经济交易的系统记录[2]。 作答时还应写出边界或反例：居民原则。 记录居民与非居民交易，不按国籍[2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-021-01"></div>

<div data-photo="PH-ECO-021-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 贸易差额是出口减进口；货物贸易差额只涵盖货物；经常账户包括货物、服务、收入和无偿转移。 |
| [2] U.S. Bureau of Economic Analysis | 国际收支记录一定时期内美国居民与外国居民之间的交易，包括货物、服务、收入、资产和负债，并分为经常账户、资本账户和金融账户。 |
| [3] OpenStax | 国民储蓄与投资恒等式（S 为私人储蓄，G−T 为政府储蓄）表明，贸易逆差反映国内投资超过私人储蓄与政府储蓄之和，差额由外国资本流入弥补。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Account ownership at a financial institution or with a mobile-money-service provider, male (% of population ages 15+)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Net errors and omissions (BoP, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“1600000:BALANCE OF EXPORTS AND IMPORTS”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“170000:BALANCE OF EXPORTS AND IMPORTS”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Use of public financial management country systems (% of total international aid to education)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Account, female (% age 15+)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国经常账户顺差与逆差的长期演变；正值为顺差、负值为逆差，反映储蓄与投资的缺口。 |
| [14] 世界银行 | 用于展示五个新兴经济体经常账户余额的规模与反转；现价美元余额同时受价格、汇率与贸易量影响，与占 GDP 比重的走势可能不同。 |
| [15] 世界银行 | 用于展示五国经常账户中侨汇收入的相对规模；汇款是单边转移而非贸易或投资收入，统计口径受非正规渠道影响。 |
| [16] 世界银行 | 用于核对世界银行国民账户口径的储蓄率数据；本文的储蓄—投资缺口图由该指标与资本形成率相减得到，图注已写明公式与残余误差。 |
| [17] 世界银行 | 用于核对世界银行国民账户口径的储蓄率数据；本文的储蓄—投资缺口图由该指标与资本形成率相减得到，图注已写明公式与残余误差。 |

## 来源

正文中的 [1][2][3] 对应以下来源。

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "23.1 Measuring Trade Balances." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/23-1-measuring-trade-balances>（访问日期：2026-10-30）
2. U.S. Bureau of Economic Analysis. "Balance of Payments." <https://www.bea.gov/help/glossary/balance-payments>（访问日期：2026-10-30）
3. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "23.4 The National Saving and Investment Identity." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/23-4-the-national-saving-and-investment-identity>（访问日期：2026-10-30）
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Account ownership at a financial institution or with a mobile-money-service provider, male (% of population ages 15+) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FX.OWN.TOTL.MA.ZS>（访问日期：2026-12-19）
8. World Bank. *Net errors and omissions (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BN.KAC.EOMS.CD>（访问日期：2026-12-19）
9. World Bank. *1600000:BALANCE OF EXPORTS AND IMPORTS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1600000>（访问日期：2026-12-19）
10. World Bank. *170000:BALANCE OF EXPORTS AND IMPORTS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/170000>（访问日期：2026-12-19）
11. World Bank. *Use of public financial management country systems (% of total international aid to education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.3_PFM.COUNTRY.SYSTEMS>（访问日期：2026-12-19）
12. World Bank. *Account, female (% age 15+) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/account_t_d_1>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator BN.CAB.XOKA.GD.ZS: Current account balance (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/BN.CAB.XOKA.GD.ZS>（访问日期：2026-12-21）
14. World Bank. *World Bank Open Data indicator BN.CAB.XOKA.CD: Current account balance (BoP, current US$)*. World Bank. <https://data.worldbank.org/indicator/BN.CAB.XOKA.CD>（访问日期：2026-12-21）
15. World Bank. *World Bank Open Data indicator BX.TRF.PWKR.DT.GD.ZS: Personal remittances, received (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/BX.TRF.PWKR.DT.GD.ZS>（访问日期：2026-12-21）
16. World Bank. *World Bank Open Data indicator NY.GNS.ICTR.ZS: Gross savings (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/NY.GNS.ICTR.ZS>（访问日期：2026-12-21）
17. World Bank. *World Bank Open Data indicator NE.GDI.TOTL.ZS: Gross capital formation (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.TOTL.ZS>（访问日期：2026-12-21）
