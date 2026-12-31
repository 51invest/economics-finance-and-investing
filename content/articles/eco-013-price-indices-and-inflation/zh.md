---
lang: zh-CN
title: 价格指数与通胀
slug: price-indices-and-inflation
summary: 价格指数用固定篮子的成本变化衡量价格水平，通胀率是价格指数的百分比变化；指数水平本身不是通胀率。
---


## 定义

**价格指数**（price index）是同一篮子商品和服务在两个时期的总成本之比，以基期为 100 [1]。**通货膨胀**（inflation）是价格水平的持续上升，用价格指数的百分比变化衡量 [1]。**消费者价格指数**（consumer price index，CPI）按居民消费篮子编制 [1]。世界银行把该指标收进国别可比序列，序列名与汇编方为"Inflation, consumer prices (annual %)"、"International Financial Statistics database, International Monetary Fund (IMF)"（逐字原文见来源 3 的 supports），即**年度同比**的百分数 [3]；本文的 `π_t` 是相对上一期的变化，两者口径不同，引用该序列时须说明它是年率、不能直接与逐期变化混用。篮子与权重的具体做法按辖区而异：教材给出的是美国劳工统计局的口径——用约 7,000 户家庭的消费者支出调查确定代表性篮子 [2]，本文不把它泛化为各国通行做法；权重反映各类支出的相对重要性。

## 直觉

假设一个只含三件商品的篮子：基期总成本 200 元，当期 214 元，则指数为 `214 ÷ 200 × 100 = 107`。这表示价格水平比基期高 7%，而不是“上涨了 107%”。若上一期指数为 105，当期通胀率为 `107 ÷ 105 - 1 ≈ 1.90%`。指数回答“现在比基期贵多少”，通胀率回答“比上一期贵多少”，两者不能混用。

## 正式表达

`I_t = (篮子成本_t ÷ 篮子成本_0) × 100`；`I_t` 是以基期为 100 的指数水平，以“指数点”计，无币种；篮子成本以本文例子的币种（元）计 [1]。

`π_t = (I_t ÷ I_{t-1} - 1) × 100%`；`π_t` 是当期相对上一期的通胀率，以百分比计 [1]。

把名义值折算为以基期价格计的实际值：`实际值 = 名义值 ÷ (I_t ÷ 100)`，实际值与名义值同币种，但按基期价格水平表示。CPI 按消费者支出调查确定的固定权重篮子编制，覆盖居民消费 [2]；GDP 平减指数为 `名义 GDP ÷ 实际 GDP × 100`，覆盖 GDP 各组成部分 [2]。两者口径不同，结果通常也不同。

## 适用条件

1. **篮子要代表目标人群。** 全国平均篮子不代表低收入家庭或老年人的支出结构，同一总指数在不同家庭身上的体验差异很大。
2. **固定权重存在替代偏差。** 消费者会用涨价较少的商品替代涨价商品，固定权重可能高估生活成本上升 [2]。
3. **质量与新商品。** 质量改进和新产品进入篮子有时滞，调整不足时指数偏高 [2]。
4. **指数水平与变化率不同。** 换基期改变指数水平，通常不改变通胀率。
5. **价格并非同向变动。** 总指数是加权平均，它上升时部分商品可能降价 [1]。

## 例子与计算

假设某篮子基期成本 200 元，第 1 年 210 元，第 2 年 214 元。第 1 年指数为 `210 ÷ 200 × 100 = 105`，第 2 年为 `214 ÷ 200 × 100 = 107`。第 1 年通胀率为 `105 ÷ 100 - 1 = 5.00%`，第 2 年为 `107 ÷ 105 - 1 ≈ 1.90%`；相对基期的累计涨幅为 `107 ÷ 100 - 1 = 7%`。表中通胀率均指相对上一期的变化，以百分比计。以上数字均为教学假设，不是统计数据。

| 时期 | 篮子成本（元） | 指数（基期 = 100） | 通胀率（相对上一期） |
| --- | ---: | ---: | ---: |
| 基期 | 200 | 100 | — |
| 第 1 年 | 210 | 105 | 5.00% |
| 第 2 年 | 214 | 107 | 1.90% |

<figure>
  <svg role="img" aria-labelledby="fig-idx-title fig-idx-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-idx-title">基期等于一百的价格指数柱状图</title>
    <desc id="fig-idx-desc">三根零基线柱：基期指数一百，第一年一百零五，第二年一百零七。柱高与指数严格成比例。相邻两期通胀率分别为百分之五点零零与一点九零。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="34.5" width="60" height="145.5" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="190" y="27.3" width="60" height="152.7" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="290" y="24.4" width="60" height="155.6" fill="var(--accent)" opacity="0.9"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="16">指数（基期 = 100）</text>
      <text x="112" y="30">100</text>
      <text x="212" y="23">105</text>
      <text x="312" y="20">107</text>
      <text x="160" y="60">+5.00%</text>
      <text x="262" y="60">+1.90%</text>
      <text x="98" y="200">基期</text>
      <text x="196" y="200">第 1 年</text>
      <text x="296" y="200">第 2 年</text>
    </g>
  </svg>
  <figcaption>图 1：把篮子成本 200、210、214 元重基为&quot;基期 = 100&quot;的指数得 100、105、107，相邻两期的通胀率为 +5.00% 与 +1.90%。柱从 0 起算，高度与指数严格成比例；金额为教学假设，不是任何真实指数。</figcaption>
</figure>

## 常见误解

**指数 107 表示物价上涨 107%。** 它表示相对基期上涨 7% [1]。

**通胀率下降就是物价下降。** 通胀率从 5% 降到 2% 仍是物价上涨，只是速度放慢；物价持续下降叫通缩。

**CPI 上涨说明所有商品都涨价。** 指数是加权平均，个别商品可能降价。

**一个指数可以平减所有变量。** 覆盖范围和权重不同，应按对象选择指数。

<!-- kp-supplement:start -->
## 知识点精读

### 工资物价

**定义**：工资是劳动报酬，物价是商品服务价格水平；两者通过成本、需求和预期相互传导。

**机制**：工资上涨若快于生产率会推高单位劳动成本，企业可能提价；物价上涨又通过生活成本谈判反馈到工资。

**例子**：例如餐厅因最低工资上调而提高菜价，若顾客减少，工资到物价的传导会被需求削弱。

**边界**：工资物价螺旋不是必然；议价能力、生产率、进口价格和货币政策决定传导强度，实际工资还取决于通胀。

### 失业

**定义**：失业是有劳动能力、正在找工作但没有工作的人的状态，失业率是失业者占劳动力的比例。

**机制**：摩擦性失业来自匹配和流动，结构性失业来自技能与岗位错配，周期性失业来自需求不足。

**例子**：例如工厂自动化后，装配工若缺少新技能，可能长期失业，即使附近有物流岗位空缺。

**边界**：失业统计可能漏掉灰心劳动者和零工时者；失业率低也可能伴随低质量就业，不能只看一个指标。

### 通胀预期

**定义**：通胀预期是家庭、企业和市场对未来价格涨幅的判断，会进入工资、定价和金融合约。

**机制**：预期通过提前购买、工资指数化和利率定价自我实现；央行沟通、规则和可信度影响锚定程度。

**例子**：例如企业预计明年成本涨 5%，会把涨价写进合同，实际通胀因此更接近预期。

**边界**：预期不可直接观测；调查、市场盈亏平衡通胀和模型各有噪声，家庭与市场预期也可能脱节。

### 菲利普斯曲线

**定义**：菲利普斯曲线描述失业率与工资或物价通胀之间的短期负相关关系。

**机制**：预期通胀和供给冲击会移动曲线；长期若预期充分调整，失业回到自然率，通胀与失业的替代关系减弱。

**例子**：例如需求过热压低失业，企业加薪抢人，通胀上升；央行收紧后失业回升、通胀放缓。

**边界**：曲线不是稳定定律；全球化、能源冲击、生产率和货币政策制度会改变斜率，实证版本对样本和口径敏感。

### 通缩与滞胀

**定义**：通缩是总体价格持续下降，滞胀是增长停滞或失业高企与通胀并存的反常组合。

**机制**：通缩提高实际债务负担、推迟消费并可能形成螺旋；滞胀多由供给冲击、工资指数化和宽松政策叠加造成。

**例子**：例如能源价格暴涨推高成本，产出下降而物价上涨，形成滞胀；需求崩溃则可能带来通缩。

**边界**：通缩不总是坏事，技术降价可带来良性通缩；滞胀也不能简单归因于单一政策，需区分供给与需求冲击。
### 数据与制度核对：价格指数

把“价格指数”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“通货膨胀”时尤其要写明基期和折算方法。

第三是制度边界。消费者价格指数在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：价格指数

学习“价格指数”最容易停在定义。真正要练的是把它和“通货膨胀”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“消费者价格指数”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，价格指数的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，通货膨胀的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“价格指数”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“通货膨胀”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：工资物价、失业、通胀预期

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 工资物价 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 失业 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 通胀预期 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（ECO-M10）

本模块登记了 5 个知识点：工资物价、失业、通胀预期、菲利普斯曲线、通缩与滞胀。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 工资物价（关联主文：ECO-013、ECO-014、ECO-050）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 失业（关联主文：ECO-013、ECO-014、ECO-050）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 通胀预期（关联主文：ECO-013、ECO-014、ECO-050）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 菲利普斯曲线（关联主文：ECO-013、ECO-014、ECO-050）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 通缩与滞胀（关联主文：ECO-013、ECO-014、ECO-050）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：通胀预期与政策信誉：锚定、指数化与工资—价格螺旋（ECO-081）。
- 先修：GDP 与国民经济核算（ECO-011）、名义值与实际值（ECO-012）。
- 进一步阅读：实际收益与购买力（INV-003）、指数化对数与增长率（RES-006）。
- 术语表把“消费者价格指数（CPI）”的定义主文指向本文；指数水平与通胀率的区分见上文“常见误解”。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">价格指数与通胀：机制链</title>
    <desc id="fig-batch-chain-desc">价格指数与通胀 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">价格指数与通胀：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">价格指数用固定篮子的</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成本变化衡量价格水平…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格指数用固定篮子</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的成本变化衡量价格</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">水平，通胀率是价格</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数的百分比变化；</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数水平本身不是通…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：价格指数（price</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> index）是同一篮子商…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：价格指数（pri</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ce index）是同一</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">篮子商品和服务在两</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个时期的总成本之比</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，以基期为 100…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某篮子基期成本</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">200 元，第 1 年…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某篮子基期成本</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 200 元，第 1 年</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">210 元，第 2 年</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">214 元。第 1</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">年指数为 210 ÷…</text>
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
  <figcaption>图 2：价格指数与通胀的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">价格指数与通胀：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">价格指数与通胀：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">篮子要代表目标人群。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数 107 表示物价上涨 107%。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：价格指数与通胀的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">价格指数与通胀：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">价格指数与通胀：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格指数用固定篮子的成本</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">变化衡量价格水平，通胀率…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">篮子要代表目标人群。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数 107 表示物价上涨 107%。</text>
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
  <figcaption>图 4：价格指数与通胀的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-eco-013-ecbhicp-5-zh-t df-eco-013-ecbhicp-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="df-eco-013-ecbhicp-5-zh-t">欧元区 HICP 同比通胀率（1997—2025）</title>
<desc id="df-eco-013-ecbhicp-5-zh-d">欧元区消费者价格协调指数同比序列，1997-01 至 2025-12，共 348 个月度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,178.5 43.1,181.3 44.2,184.2 45.3,188.4 46.4,187.0 47.5,187.0 48.6,185.6 49.7,182.7 50.8,184.2 51.9,185.6 53.0,184.2 54.0,185.6 55.1,191.2 56.2,191.2 57.3,191.2 58.4,187.0 59.5,188.4 60.6,188.4 61.7,188.4 62.8,191.2 63.9,192.7 65.0,194.1 66.1,195.5 67.2,195.5 68.3,195.5 69.4,196.9 70.5,194.1 71.6,191.2 72.7,194.1 73.8,194.1 74.9,192.7 75.9,191.2 77.0,189.8 78.1,188.4 79.2,185.6 80.3,182.7 81.4,179.9 82.5,179.9 83.6,178.5 84.7,182.7 85.8,181.3 86.9,177.1 88.0,177.1 89.1,178.5 90.2,172.8 91.3,172.8 92.4,171.4 93.5,171.4 94.6,178.5 95.7,178.5 96.8,175.7 97.9,168.6 98.9,162.9 100.0,165.7 101.1,171.4 102.2,174.2 103.3,175.7 104.4,175.7 105.5,178.5 106.6,177.1 107.7,170.0 108.8,171.4 109.9,171.4 111.0,172.8 112.1,177.1 113.2,179.9 114.3,178.5 115.4,177.1 116.5,177.1 117.6,174.2 118.7,174.2 119.8,174.2 120.8,177.1 121.9,172.8 123.0,172.8 124.1,177.1 125.2,181.3 126.3,178.5 127.4,179.9 128.5,178.5 129.6,177.1 130.7,178.5 131.8,175.7 132.9,178.5 134.0,181.3 135.1,184.2 136.2,182.7 137.3,177.1 138.4,171.4 139.5,172.8 140.6,174.2 141.7,172.8 142.7,177.1 143.8,172.8 144.9,175.7 146.0,174.2 147.1,179.9 148.2,177.1 149.3,175.7 150.4,177.1 151.5,178.5 152.6,178.5 153.7,177.1 154.8,175.7 155.9,170.0 157.0,171.4 158.1,174.2 159.2,174.2 160.3,172.8 161.4,172.8 162.5,175.7 163.6,172.8 164.7,171.4 165.7,171.4 166.8,172.8 167.9,174.2 169.0,181.3 170.1,184.2 171.2,181.3 172.3,179.9 173.4,181.3 174.5,181.3 175.6,179.9 176.7,179.9 177.8,179.9 178.9,179.9 180.0,181.3 181.1,182.7 182.2,177.1 183.3,171.4 184.4,162.9 185.5,162.9 186.6,161.5 187.6,160.1 188.7,155.8 189.8,160.1 190.9,154.4 192.0,151.6 193.1,148.7 194.2,153.0 195.3,155.8 196.4,161.5 197.5,177.1 198.6,184.2 199.7,191.2 200.8,189.8 201.9,198.3 203.0,198.3 204.1,206.8 205.2,208.2 206.3,215.3 207.4,209.6 208.5,211.1 209.6,208.2 210.6,199.7 211.7,194.1 212.8,194.1 213.9,195.5 215.0,184.2 216.1,184.2 217.2,182.7 218.3,185.6 219.4,182.7 220.5,184.2 221.6,179.9 222.7,179.9 223.8,179.9 224.9,175.7 226.0,174.2 227.1,172.8 228.2,168.6 229.3,167.2 230.4,168.6 231.5,168.6 232.5,170.0 233.6,171.4 234.7,164.3 235.8,164.3 236.9,164.3 238.0,167.2 239.1,168.6 240.2,168.6 241.3,168.6 242.4,170.0 243.5,172.8 244.6,172.8 245.7,172.8 246.8,170.0 247.9,170.0 249.0,171.4 250.1,175.7 251.2,175.7 252.3,178.5 253.4,179.9 254.4,182.7 255.5,189.8 256.6,187.0 257.7,184.2 258.8,184.2 259.9,188.4 261.0,191.2 262.1,196.9 263.2,194.1 264.3,195.5 265.4,195.5 266.5,196.9 267.6,199.7 268.7,196.9 269.8,199.7 270.9,199.7 272.0,201.1 273.1,201.1 274.2,202.6 275.3,201.1 276.4,202.6 277.4,209.6 278.5,215.3 279.6,211.1 280.7,208.2 281.8,204.0 282.9,198.3 284.0,199.7 285.1,199.7 286.2,201.1 287.3,204.0 288.4,201.1 289.5,205.4 290.6,202.6 291.7,202.6 292.8,208.2 293.9,206.8 295.0,211.1 296.1,208.2 297.2,206.8 298.3,204.0 299.3,204.0 300.4,201.1 301.5,199.7 302.6,198.3 303.7,191.2 304.8,182.7 305.9,178.5 307.0,185.6 308.1,179.9 309.2,187.0 310.3,188.4 311.4,188.4 312.5,185.6 313.6,184.2 314.7,187.0 315.8,185.6 316.9,188.4 318.0,188.4 319.1,191.2 320.2,187.0 321.3,189.8 322.3,178.5 323.4,178.5 324.5,175.7 325.6,177.1 326.7,177.1 327.8,174.2 328.9,179.9 330.0,185.6 331.1,187.0 332.2,185.6 333.3,187.0 334.4,182.7 335.5,189.8 336.6,188.4 337.7,192.7 338.8,192.7 339.9,195.5 341.0,196.9 342.1,192.7 343.2,188.4 344.2,187.0 345.3,189.8 346.4,196.9 347.5,202.6 348.6,205.4 349.7,202.6 350.8,201.1 351.9,209.6 353.0,211.1 354.1,211.1 355.2,211.1 356.3,211.1 357.4,194.1 358.5,194.1 359.6,188.4 360.7,184.2 361.8,178.5 362.9,179.9 364.0,175.7 365.1,164.3 366.1,158.7 367.2,148.7 368.3,137.4 369.4,136.0 370.5,134.6 371.6,123.3 372.7,102.0 373.8,102.0 374.9,92.1 376.0,85.0 377.1,80.8 378.2,77.9 379.3,66.6 380.4,56.7 381.5,63.8 382.6,76.5 383.7,85.0 384.8,86.4 385.9,109.1 387.0,107.7 388.1,120.4 389.1,128.9 390.2,131.8 391.3,133.2 392.4,145.9 393.5,165.7 394.6,172.8 395.7,165.7 396.8,167.2 397.9,170.0 399.0,172.8 400.1,172.8 401.2,170.0 402.3,171.4 403.4,170.0 404.5,175.7 405.6,182.7 406.7,178.5 407.8,175.7 408.9,172.8 410.0,171.4 411.0,174.2 412.1,175.7 413.2,175.7 414.3,179.9 415.4,178.5 416.5,178.5 417.6,178.5 418.7,175.7 419.8,177.1 420.9,177.1 422.0,179.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">11.5 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-1.5 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1997</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
</svg>
  <figcaption>图 5：欧元区 HICP 同比通胀率。单位：%；样本：1997-01 至 2025-12 的 348 个月度观测；数据来源：European Central Bank HICP，见来源[7]；可复算数据表：data/raw/ecb/hicp.csv。</figcaption>
</figure>
<figure>
  <svg role="img" aria-labelledby="df-eco-013-biscpi-6-zh-t df-eco-013-biscpi-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="df-eco-013-biscpi-6-zh-t">中国、英国、日本与美国 CPI 同比（2021—2026）</title>
<desc id="df-eco-013-biscpi-6-zh-d">四个经济体的长期 CPI 月度同比序列，2021-01 至 2026-09（剔除 2025-10 美国缺值）。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,203.7 47.7,206.4 53.3,197.2 59.0,189.3 64.7,181.3 70.4,185.3 76.0,189.2 81.7,193.2 87.4,195.8 93.0,182.7 98.7,169.5 104.4,182.7 110.1,190.5 115.7,190.5 121.4,183.9 127.1,174.7 132.7,174.6 138.4,168.3 144.1,165.7 149.8,168.3 155.4,164.4 161.1,173.5 166.8,180.0 172.4,177.4 178.1,173.6 183.8,187.8 189.5,191.7 195.1,199.5 200.8,198.2 206.5,200.8 212.1,204.7 217.8,199.5 223.5,200.8 229.2,203.4 234.8,207.3 240.5,204.7 246.2,211.2 251.9,191.7 257.5,199.5 263.2,196.9 268.9,196.9 274.5,198.2 280.2,194.3 285.9,193.0 291.6,195.6 297.2,196.9 302.9,198.2 308.6,199.5 314.2,194.3 319.9,209.9 325.6,202.1 331.3,202.1 336.9,202.1 342.6,199.5 348.3,200.8 353.9,206.0 359.6,204.7 365.3,191.7 371.0,190.4 376.6,198.2 382.3,183.9 388.0,187.8 393.6,185.2 399.3,185.2 405.0,187.8 410.7,194.3 416.3,190.4 422.0,189.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,191.2 47.7,194.8 53.3,191.2 59.0,181.6 64.7,173.3 70.4,168.5 76.0,174.6 81.7,158.9 87.4,161.5 93.0,147.2 98.7,134.0 104.4,130.6 110.1,130.5 115.7,121.0 121.4,109.3 127.1,84.0 132.7,83.5 138.4,78.2 144.1,70.1 149.8,73.3 155.4,69.0 161.1,56.7 166.8,62.4 172.4,64.2 178.1,70.8 183.8,65.0 189.5,69.9 195.1,88.2 200.8,87.9 206.5,97.3 212.1,111.7 217.8,114.2 223.5,114.7 229.2,141.1 234.8,149.5 240.5,149.7 246.2,148.4 251.9,156.1 257.5,159.5 263.2,169.9 268.9,175.1 274.5,175.1 280.2,172.0 285.9,171.1 291.6,179.1 297.2,171.3 302.9,167.3 308.6,167.4 314.2,162.3 319.9,164.5 325.6,166.6 331.3,155.1 336.9,157.1 342.6,154.3 348.3,150.3 353.9,152.4 359.6,151.4 365.3,158.5 371.0,157.7 376.6,161.5 382.3,161.6 388.0,158.0 393.6,164.1 399.3,163.2 405.0,167.1 410.7,164.3 416.3,160.7 422.0,156.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,209.5 47.7,208.0 53.3,206.6 59.0,215.3 64.7,211.0 70.4,206.6 76.0,203.7 81.7,205.2 87.4,197.9 93.0,199.3 98.7,193.5 104.4,190.5 110.1,195.0 115.7,187.7 121.4,184.8 127.1,168.5 132.7,168.6 138.4,170.1 144.1,167.3 149.8,162.9 155.4,161.6 161.1,152.8 166.8,151.4 172.4,148.5 178.1,144.2 183.8,158.9 189.5,157.6 195.1,156.4 200.8,159.4 206.5,158.0 212.1,158.1 217.8,159.7 223.5,161.3 229.2,157.3 234.8,163.0 240.5,167.3 246.2,173.0 251.9,164.4 257.5,166.0 263.2,167.6 268.9,164.8 274.5,164.9 280.2,165.0 285.9,161.0 291.6,167.9 297.2,170.9 302.9,162.7 308.6,153.1 314.2,149.1 319.9,154.5 325.6,154.7 331.3,153.5 336.9,153.7 342.6,156.4 348.3,159.3 353.9,163.5 359.6,163.4 365.3,165.1 371.0,174.5 376.6,181.2 382.3,183.7 388.0,182.5 393.6,183.9 399.3,181.3 405.0,178.7 410.7,176.1 416.3,176.2 422.0,173.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,182.6 47.7,179.0 53.3,166.8 59.0,146.8 64.7,135.9 70.4,130.7 76.0,131.1 81.7,132.6 87.4,130.8 93.0,120.0 98.7,112.3 104.4,109.4 110.1,103.6 115.7,98.5 121.4,89.8 127.1,93.5 132.7,89.3 138.4,83.1 144.1,90.0 149.8,93.4 155.4,94.2 161.1,100.2 166.8,108.4 172.4,116.9 178.1,117.5 183.8,122.4 189.5,136.0 195.1,136.7 200.8,148.2 206.5,162.2 212.1,159.5 217.8,153.2 223.5,152.7 229.2,158.7 234.8,160.0 240.5,157.2 246.2,160.6 251.9,159.8 257.5,155.6 263.2,157.2 268.9,158.3 274.5,162.2 280.2,163.2 285.9,167.9 291.6,169.1 297.2,167.0 302.9,165.1 308.6,163.3 314.2,161.8 319.9,164.1 325.6,169.7 331.3,170.8 336.9,170.2 342.6,166.1 348.3,165.7 353.9,162.9 359.6,161.7 365.3,165.3 371.0,166.0 376.6,169.8 382.3,169.4 388.0,158.5 393.6,151.3 399.3,145.6 405.0,154.9 410.7,157.1 416.3,156.7 422.0,152.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">12.1 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.1 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2021</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="138" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">英国</text>
<text x="228" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="318" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">美国</text>
</svg>
  <figcaption>图 6：中国、英国、日本与美国 CPI 同比。单位：%；样本：2021-01 至 2026-09 剔除 2025-10 美国缺值后的 68 个共同月份；数据来源：BIS long CPI 统计（月度同比口径），见来源[8]；可复算数据表：data/raw/bis/long-cpi.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** 指数从 120 升到 126，通胀率是多少？
2. **计算：** 篮子成本从基期的 250 元升到当期的 262.5 元，上一期指数为 102。求当期指数与当期通胀率。
3. **适用条件：** 为什么固定权重 CPI 可能高估生活成本上升？
4. 用 100 字说明《价格指数与通胀》里的核心指标，必须写出分母和单位。
5. 把“价格指数”与“通货膨胀”各写成一个可观察变量，并指出二者的时间差。
6. 给“消费者价格指数”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《价格指数与通胀》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《价格指数与通胀》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《价格指数与通胀》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **反事实演算。** 从《价格指数与通胀》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
11. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“价格指数”的常见误读，用一个反例或数量级估算说明它为什么不成立。
12. **来源复核（高阶）。** 在《价格指数与通胀》中，核心来源[1]《Principles of Economics 3e, 22.1 Tracking Inflation》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：GDP 与国民经济核算（ECO-011）、名义值与实际值（ECO-012）。请结合《价格指数与通胀》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** `126 ÷ 120 - 1 = 5%`。126 是指数水平，不是通胀率。

**2.** 指数为 `262.5 ÷ 250 × 100 = 105`；通胀率为 `105 ÷ 102 - 1 ≈ 2.94%`。

**3.** 消费者会替代涨价商品，新商品进入篮子有时滞，质量改进难以完全计价，因此固定权重可能高估生活成本上升。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 22.1 Tracking Inflation》（https://openstax.org/books/principles-economics-3e/pages/22-1-tracking-inflation，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：GDP 与国民经济核算（ECO-011）、名义值与实际值（ECO-012）。结合本文的核心内容：价格指数（price index）是同一篮子商品和服务在两个时期的总成本之比，以基期为 100 [1]。 作答时还应写出边界或反例：篮子要代表目标人群。 全国平均篮子不代表低收入家庭或老年人的支出结构，同一总指数在不同家庭身上的体验差异很大。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-013-01"></div>

<div data-photo="PH-ECO-013-02"></div>

<div data-photo="PH-ECO-013-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 通胀是价格水平的百分比变化；价格指数以基期为 100；CPI 是消费篮子的加权平均，通胀率按 (新值 − 旧值) ÷ 旧值 × 100 计算。 |
| [2] OpenStax | CPI 按消费者支出调查确定的篮子与权重编制；CPI 只覆盖居民消费，GDP 平减指数覆盖全部国内生产（包括投资品），生产者价格指数衡量生产者的投入成本。同页把篮子与权重的来源写成美国程序，逐字："We do this by using the Consumer Expenditure Survey, a national survey of about 7,000 households, which provides detailed information on spending habits."，且本节学习目标限定为"By the end of this section, you will be able to: Use the Consumer Price Index (CPI) to calculate U.S. inflation rates"（即美国 BLS 的 CPI）。该页不声称各国都用支出调查定权重。 |
| [3] World Bank | 该指标以消费者价格指数衡量年通胀率，单位为百分比，数据来源为 IMF。页面标题与出处逐字为"Inflation, consumer prices (annual %) International Financial Statistics database, International Monetary Fund"，并标注"License: CC BY-4.0"，即该序列是**年度同比**的百分数、由 IMF 的金融统计数据库汇编。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] European Central Bank | 用于核对欧元区 HICP 月度同比通胀率序列的统计口径；正文中的教学推演与来源事实分开标注。 |
| [8] Bank for International Settlements | 用于核对四个经济体长期 CPI 月度同比序列的统计口径；正文中的教学推演与来源事实分开标注。 |
| [9] World Bank | 世界银行公开指标“Price level index (GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“GDP (current $)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“GDP growth (annual %)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“GDP (constant 2005 $)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Services, value added (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

正文中的 [1][2][3] 对应以下来源。

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "22.1 Tracking Inflation." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/22-1-tracking-inflation>（访问日期：2026-10-30）
2. 同上书，"22.2 How to Measure Changes in the Cost of Living." <https://openstax.org/books/principles-economics-3e/pages/22-2-how-to-measure-changes-in-the-cost-of-living>（访问日期：2026-10-30）
3. World Bank. "Inflation, consumer prices (annual %)." <https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG>（访问日期：2026-10-30）
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. European Central Bank. *Harmonised Index of Consumer Prices (HICP)*. European Central Bank. <https://www.ecb.europa.eu/stats/macroeconomic_and_sectoral/hicp/html/index.en.html>（访问日期：2026-12-19）
8. Bank for International Settlements. *Consumer price indices (CPIs) - BIS statistics*. Bank for International Settlements. <https://www.bis.org/statistics/cpi.htm>（访问日期：2026-12-19）
9. World Bank. *Price level index (GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/PA.NUS.GDP.PLI>（访问日期：2026-12-19）
10. World Bank. *GDP (current $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.0.GDP_current>（访问日期：2026-12-19）
11. World Bank. *GDP growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.0.GDP_growth>（访问日期：2026-12-19）
12. World Bank. *GDP (constant 2005 $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.0.GDP_usd>（访问日期：2026-12-19）
13. World Bank. *Services, value added (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NV.SRV.TOTL.ZS>（访问日期：2026-12-19）
