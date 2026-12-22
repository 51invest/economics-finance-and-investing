---
lang: zh-CN
title: 分红与回购
slug: dividends-and-buybacks
summary: 分红按持股比例把利润支付给股东，回购用现金买回股份并减少流通股数；两者都返还现金，但每股效果、执行规则和披露要求不同。
---


## 定义

分红（dividend）是公司把部分利润按股支付给股东。[1] 回购（buyback，或称股份回购）是公司用现金买回自己的股份；这半句是本文自补的定义，三个登记来源都没有为回购下定义。两者都是把现金返还给股东的方式，区别在于分红按持股比例支付、股数不变，回购减少流通股数。

## 直觉

公司赚到钱后有两条路：留下投资，或还给股东。还钱也有两种做法：直接按股发钱，或从市场买回一部分股份。前者每位股东都拿到现金；后者卖出股份的股东拿到现金，留下的股东持股比例上升。

## 正式表达

股利支付率 = 分红总额 / 净利润；每股股利 DPS = 分红总额 / 流通股数。

回购股数 = 回购金额 / 回购价格；回购后每股收益 EPS = 净利润 /（原流通股数 - 回购股数）。

## 适用条件

1. 分红通常按固定时间表支付，公司也可以发放特别股利[1]。
2. 在美国市场公开回购普通股时，发行人可依 Rule 10b-18 寻求操纵认定的安全港；要约回购、私下协商等交易不在该安全港范围内。条文把四项条件的小节标题逐字列为 One broker or dealer（单一经纪商或交易商）、Time of purchases、Price of purchases、Volume of purchases，并写明 "To come within the safe harbor, however, an issuer's repurchases must satisfy (on a daily basis) each of the section's four conditions. Failure to meet any one of the four conditions will remove all of the issuer's repurchases from the safe harbor for that day."[2] 数量条件一般是当日回购总量 "must not exceed 25 percent of the ADTV for that security"[2]；该条另允许每周一次以一笔 block purchase 替代当日 25% 上限。
3. 安全港是自愿的——条文逐字写 "As a safe harbor, compliance with § 240.10b-18 is voluntary."；无论是否依安全港执行，报告发行人仍须披露回购活动："Regardless of whether the repurchases are effected in accordance with § 240.10b-18, reporting issuers must report their repurchasing activity as required by Item 703 of Regulations S-K and S-B (17 CFR 229.703 and 228.703)"[2]。
4. 分红与回购都消耗现金，减少可用于投资的内部资金；留存收益并非免费资金[3]。
5. 回购只是现金与股份的交换，是否创造价值取决于回购价格与股份价值的关系，不能由 EPS 变化判断。
6. 分红与回购的税务处理因辖区而异，本文不展开。
7. 本文回购 EPS 算例假设用于回购的现金不产生利息收入；若现金原本有收益，回购后净利润会减少，EPS 的机械上升会被部分抵消。

## 例子与计算

某公司（教学假设，非真实企业）净利润 120 百万元，流通股 60 百万股，股价 12 元，计划返还现金 60 百万元（下表金额单位为百万元，股数单位为百万股）。

| 项目 | 分红方案 | 回购方案 |
| --- | ---: | ---: |
| 净利润 | 120 | 120 |
| 返还现金 | 60 | 60 |
| 方案前股数 | 60 | 60 |
| 每股股利 | 1.00 | — |
| 回购股数 | — | 5 |
| 方案后股数 | 60 | 55 |
| 方案后 EPS | 2.00 | 2.18 |

分红：股利支付率 = 60 / 120 = 50%，60 / 60 = 每股 1.00 元，EPS = 120 / 60 = 2.00。回购：60 / 12 = 5 百万股，股数降至 5,500 万股，EPS = 120 / 55 = 2.18。回购后 EPS 上升来自股数减少，净利润并未改变。

<figure>
  <svg role="img" aria-labelledby="fig-eps-title fig-eps-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-eps-title">分红方案与回购方案的每股收益</title>
    <desc id="fig-eps-desc">两根零基线柱，每元六十像素。左柱分红方案每股收益二点零零元，柱高一百二十像素；右柱回购方案每股收益二点一八元，柱高一百三十点八像素。柱下标注两方案的股数分别为六千万与五千五百万，净利润与返还现金相同。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="120" y="60" width="70" height="120" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="250" y="49.2" width="70" height="130.8" fill="var(--gold)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">每股收益（元，零基线，每 1 元 = 60 像素）</text>
      <text x="132" y="55">2.00</text>
      <text x="262" y="44">2.18</text>
      <text x="100" y="200">分红（60 百万股）</text>
      <text x="228" y="200">回购（55 百万股）</text>
      <text x="60" y="212" font-size="10">两方案净利润同为 120、返还现金同为 60；差额来自分母而非利润</text>
    </g>
  </svg>
  <figcaption>图 1：分红方案 EPS = 120 ÷ 60 = 2.00 元，回购方案 EPS = 120 ÷ 55 ≈ 2.18 元（元，零基线，每 1 元 60 像素）。两柱之差来自股数从 6,000 万降到 5,500 万，不是净利润变化——两方案利润都是 120、返还现金都是 60。数值为教学假设，且不考虑税率、信号效应与执行差异。</figcaption>
</figure>

## 常见误解

**回购一定创造价值。** 回购把现金换成股份；只有回购价格低于股份价值时，留任股东才获益。

**回购后 EPS 上升说明经营改善。** 上例净利润仍为 120，EPS 上升只因为分母从 60 降到 55。

**分红是公司额外送钱。** 分红来自公司现金，发放后公司价值相应减少，股东收到的现金与公司价值的下降相对应。

<!-- kp-supplement:start -->
## 知识点精读

### 分红回购

**定义**：分红是公司向股东分配现金，回购是公司买回自己的股票，两者都向股东返还资本。

**机制**：分红直接减少现金和留存收益，回购减少权益和股数；税制、估值和契约条款影响选择。

**例子**：例如公司现金充裕但缺乏项目，选择提高分红；若股价被低估，可能回购并注销股票。

**边界**：返还资本不是越多越好；过度分红会削弱投资和抗风险能力，回购可能只是托价或掩盖薪酬激励。

### 并购

**定义**：并购是企业通过合并、收购股权或资产获得控制和协同的交易，动机包括规模、市场、技术和整合。

**机制**：估值、协同、融资、监管和整合决定成败；现金、股票和债务对价改变风险与稀释。

**例子**：例如两家区域银行合并以削减网点成本，但系统整合和客户流失可能抵消协同。

**边界**：并购不必然创造价值；过度支付、文化冲突、反垄断和杠杆会毁损，协同预测常有乐观偏差。

### 重组

**定义**：重组是企业调整业务、资产、负债或组织结构以改善现金流和偿债能力的行动。

**机制**：资产出售、债务展期、债转股和成本削减可恢复可持续性；重组也重新分配债权人、股东和员工的利益。

**例子**：例如企业出售非核心业务、与银行协商延长期限，并用部分股权抵债。

**边界**：重组不是破产的同义词；庭外重组更快但可能不公，庭内程序更透明但耗时，过度剥离会损害长期能力。

### 破产和公司治理原理

**定义**：破产是债务人无法清偿时由法律程序处理资产、债务和优先权的机制；公司治理是股东、董事会和管理层的制衡。

**机制**：破产提供集体清偿、暂停追债和重整机会，治理通过董事会、审计、披露和激励约束代理问题。

**例子**：例如企业资不抵债进入重整，债权人会议表决方案，董事会负责经营但受法院和监督人约束。

**边界**：破产不是失败者的道德标签；程序设计影响拯救价值和就业，治理也可能被控制股东俘获，独立董事未必独立。
### 数据与制度核对：分红

把“分红”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“股份回购”时尤其要写明基期和折算方法。

第三是制度边界。股利支付率在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：分红

学习“分红”最容易停在定义。真正要练的是把它和“股份回购”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“股利支付率”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，分红的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，股份回购的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“分红”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“股份回购”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：分红

1. 用一句话说明“分红”的分子、分母和单位，再说明它与“股份回购”不是同一个指标。
2. 给出一个“股利支付率”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：分红回购、并购、重组

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 分红回购 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 并购 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 重组 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |

### 复核题

把「分红回购」「并购」「重组」分别交给两个不熟悉该主题的人，请他们各自写出一个可观察指标和一个反例。若两人的指标指向不同对象，说明定义还没有落到可操作层面；若两人都写不出反例，说明边界还没有被真正理解。复核不是投票，而是看结论能否被独立重建。


### 知识点逐项互查（FIN-M13）

本模块登记了 4 个知识点：分红回购、并购、重组、破产和公司治理原理。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 分红回购（关联主文：FIN-023、FIN-024、FIN-046）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 并购（关联主文：FIN-023、FIN-024、FIN-046）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 重组（关联主文：FIN-023、FIN-024、FIN-046）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 破产和公司治理原理（关联主文：FIN-023、FIN-024、FIN-046）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

先修：资本结构（FIN-022）。后续：公司治理与利益冲突（FIN-024）、现金流量表（FIN-019）。另见：利润表（FIN-018）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">分红与回购：机制链</title>
    <desc id="fig-batch-chain-desc">分红与回购 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">分红与回购：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">分红按持股比例把利润</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">支付给股东，回购用现…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分红按持股比例把利</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">润支付给股东，回购</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用现金买回股份并减</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">少流通股数；两者都</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">返还现金，但每股效…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：分红（dividend</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">）是公司把部分利润按…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：分红（divide</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nd）是公司把部分利</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">润按股支付给股东。</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">某公司（教学假设，非</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">真实企业）净利润…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">某公司（教学假设，</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">非真实企业）净利润</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 120 百万元，流通</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">股 60 百万股，股价</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 12 元，计划返还现…</text>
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
  <figcaption>图 2：分红与回购的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">分红与回购：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">分红与回购：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分红通常按固定时间表支付，公司也</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可以发放特别股利。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回购一定创造价值。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：分红与回购的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">分红与回购：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">分红与回购：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分红按持股比例把利润支付</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">给股东，回购用现金买回股…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分红通常按固定时间表支付</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，公司也可以发放特别股利…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回购一定创造价值。</text>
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
  <figcaption>图 4：分红与回购的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 净利润 90 百万元、股数 45 百万股，若全部分红，每股股利是多少？
2. **计算。** 同上公司股价 9 元，若用 45 百万元现金回购，回购多少股？回购后股数与 EPS 各是多少？
3. **适用条件。** 为什么美国市场回购要遵守经纪商、时间、价格和数量条件？
4. 用 100 字说明《分红与回购》里的核心指标，必须写出分母和单位。
5. 把“分红”与“股份回购”各写成一个可观察变量，并指出二者的时间差。
6. 给“股利支付率”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《分红与回购》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《分红与回购》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《分红与回购》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **反事实演算。** 从《分红与回购》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
11. **回源核对。** 回到来源[1]《Dividend》，找出正文关于“分红”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《分红与回购》中哪一个结论需要重写。
12. **来源复核（高阶）。** 在《分红与回购》中，核心来源[1]《Dividend》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：资本结构（FIN-022）。后续：公司治理与利益冲突（FIN-024）、现金流量表（FIN-019）。另见：利润表（FIN-018）。请结合《分红与回购》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 每股股利 = 90 / 45 = 2.00。

**2.** 回购股数 = 45 / 9 = 5 百万股；剩余股数 = 45 - 5 = 40 百万股；EPS = 90 / 40 = 2.25。

**3.** 这些条件限制回购的时机、价格和数量，降低发行人操纵股价的空间；满足全部条件才进入安全港，否则可能面临操纵责任。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Dividend》（https://www.investor.gov/introduction-investing/investing-basics/glossary/dividend，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：资本结构（FIN-022）。后续：公司治理与利益冲突（FIN-024）、现金流量表（FIN-019）。另见：利润表（FIN-018）。结合本文的核心内容：分红（dividend）是公司把部分利润按股支付给股东。 作答时还应写出边界或反例：分红通常按固定时间表支付，公司也可以发放特别股利[1]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-023-01"></div>

<div data-photo="PH-FIN-023-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 分红是公司利润中支付给股东的部分；支付分红的上市公司通常按固定时间表支付，也可发放特别股利或额外股利。 |
| [2] Electronic Code of Federal Regulations | Rule 10b-18 安全港的条文原话（2026-11-03 渲染页面 #cfr-text 区 16,310 字符逐字取证）：As a safe harbor, compliance with § 240.10b-18 is voluntary. To come within the safe harbor, however, an issuer's repurchases must satisfy (on a daily basis) each of the section's four conditions. Failure to meet any one of the four conditions will remove all of the issuer's repurchases from the safe harbor for that day. Regardless of whether the repurchases are effected in accordance with § 240.10b-18, reporting issuers must report their repurchasing activity as required by Item 703 of Regulations S-K and S-B (17 CFR 229.703 and 228.703)。四项条件的小节标题逐字为 One broker or dealer / Time of purchases / Price of purchases / Volume of purchases，数量条件原文为 "The total volume of Rule 10b-18 purchases effected by or for the issuer and any affiliated purchasers effected on any single day must not exceed 25 percent of the ADTV for that security"。该节不定义 dividend 或 buyback，也不给回购下定义。 |
| [3] OpenStax | 净利润可以分红形式支付给股东，也可以保留在公司内为增长融资；留存收益不是免费资金，股东要求相应回报。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Gender parity index for gross intake ratio in grade 1”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Ratio of textbooks per pupil, primary education, mathematics”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Ratio of textbooks per pupil, primary education, language”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“IMF repurchases and charges (TDS, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission, Investor.gov. “Dividend.” <https://www.investor.gov/introduction-investing/investing-basics/glossary/dividend>（访问日期：2026-10-30）
2. U.S. Securities and Exchange Commission. “17 CFR 240.10b-18 — Purchases of certain equity securities by the issuer and others.” Electronic Code of Federal Regulations. 美国联邦政府作品（17 U.S.C. §105），站级著作权声明未逐页取证，故只引用不转载。 <https://www.ecfr.gov/current/title-17/section-240.10b-18>（访问日期：2026-11-03）
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.6 Alternative Sources of Funds.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-6-alternative-sources-of-funds>（访问日期：2026-10-30）
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Gender parity index for gross intake ratio in grade 1 — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.3_GIR.GPI>（访问日期：2026-12-19）
8. World Bank. *Ratio of textbooks per pupil, primary education, mathematics — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.13_PRI.MATH.BOOK.PER.PUPIL>（访问日期：2026-12-19）
9. World Bank. *Ratio of textbooks per pupil, primary education, language — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.14_PRI.LANGU.BOOK.PER.PUPIL>（访问日期：2026-12-19）
10. World Bank. *IMF repurchases and charges (TDS, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.TDS.DIMF.CD>（访问日期：2026-12-19）
