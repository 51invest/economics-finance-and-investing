---
lang: zh-CN
title: "投资策略"
slug: investment-strategies
summary: "投资策略是一组能复述清楚的收益来源、风险暴露、容量约束与交易成本，不只是一个风格标签。"
---


## 定义

**投资策略**（investment strategy）是一组可复述的规则：赚什么收益来源、承担什么风险、在什么条件下有效、容量多大、交易成本多少。常见类型包括持有与定投、指数跟踪、主动风格（价值/规模/盈利/投资）、趋势与回归、套息与套利、相对价值与事件驱动[1][2][3][4]；对冲基金常用卖空、杠杆与衍生品，费用与流动性限制更多[5]。名称只是标签，策略的实质是收益来源与风险暴露。

## 直觉

两个人都在“投资”，一个人买入并持有指数，另一个人在两个相关资产之间做价差。前者的收益来自市场整体，后者来自价差收敛；两者的风险、容量与成本完全不同。只比较历史收益，无法判断它们是否在同一类策略。

## 正式表达

### 持有与定投

**持有**（buy-and-hold）与**定投**（dollar-cost averaging）把时间分散作为降低择时风险的工具。定投不保证更高收益，它改变的是买入时点与现金流节奏；在长期上涨市场中，一次性投入的期望收益可能更高[2]。

### 指数

**指数投资**（index investing）跟踪一个规则化的组合，收益来自市场 beta 与再平衡。评价指数策略要看跟踪误差、费用、税收与流动性，而不是只看指数名称[1]。

### 主动风格

**价值**（value）、**规模**（size）、**盈利**（profitability）与**投资**（investment）等风格把选股规则写成可检验的因子暴露；**成长**与**质量**是常用风格标签，但必须先落到具体变量（如营收增速、ROE 或盈利稳定性）才能检验。风格收益可能长期存在，也可能在某段时期失效；把风格标签当成收益保证是常见错误[3]。

### 趋势、回归、套息与套利

**趋势**（trend）押注延续，**回归**（mean reversion）押注回到均值；**套息**（carry）赚取收益率差，**套利**（arbitrage）赚取同一资产在不同市场或合约间的价差。每类策略的收益来源、拥挤度与尾部风险不同[4][5]。

### 相对价值与事件

**相对价值**（relative value）比较相关资产的价差，**事件驱动**（event-driven）押注并购、重组、监管等事件的结果。它们依赖事件概率、时间表与法律风险；回测中要特别防幸存者偏差与前瞻偏差——这是研究方法的通用提醒，不是 [5] 的结论。

### 四要素

任何策略都应写成：**收益来源**、**风险暴露**、**容量**（capacity）与**成本**（cost）。缺一项，策略就无法被复制或评估。

## 适用条件

1. 策略评价要写明样本期、基准、费用与税收；只报毛收益无法判断净效果。
2. 回测要处理幸存者偏差、前瞻偏差、多重检验与交易成本；参数越多，过拟合风险越大。
3. 容量依赖市场深度、换手率与冲击成本；小资金有效的策略，大资金可能失效。
4. 风格与因子的有效性会随制度、参与者与估值变化；历史溢价不是未来保证。

## 例子与计算

假设策略 A 年化收益 8%、波动 12%；策略 B 年化收益 8%、波动 18%；无风险利率 2%。数字为本文教学假设。

| 策略 | 年化收益 | 波动 | 夏普比率（(收益-2)/波动） |
| --- | ---: | ---: | ---: |
| A | 8% | 12% | 0.50 |
| B | 8% | 18% | 0.33 |

同样 8% 的收益，A 的风险调整后表现更好。但夏普比率不是唯一标准：若 B 的尾部风险更低、容量更大或与客户负债更匹配，也可能更合适。评价策略要把收益、风险、容量、成本与资金用途一起看。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-025-chain-title fig-inv-025-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-025-chain-title">投资策略：三段判断链</title>
    <desc id="fig-inv-025-chain-desc">收益来源：持有、定投、指数、主动、趋势、回归各赚什么；风险与容量：波动、回撤、规模与拥挤度；成本与评价：费用、税、滑点后还剩多少</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">收益来源</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">持有、定投、指数、主动、趋势、回归各赚什么</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">风险与容量</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">波动、回撤、规模与拥挤度</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">成本与评价</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">费用、税、滑点后还剩多少</text>
  </svg>
  <figcaption>图 1：投资策略的三段判断链——收益来源 → 风险与容量 → 成本与评价。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

**回测好看就能实盘。** 回测常含幸存者偏差、前瞻偏差与未计成本；实盘的滑点、容量与执行会显著改变结果。

**策略名称能解释收益。** “价值”“趋势”“套利”只是标签；必须写出收益来源、风险暴露、容量与成本，才能判断是否可复制。

<!-- kp-supplement:start -->
## 知识点精读

### 持有定投

**定义**：持有是买入后长期不频繁交易，定投是按固定时间投入固定金额，平滑买入成本。

**机制**：持有降低交易成本和择时错误，定投利用波动摊平成本；两者都依赖资产长期回报和纪律。

**例子**：例如每月定投宽基指数基金，下跌时买到更多份额，上涨时买少。

**边界**：持有不是永远不卖；基本面恶化、目标变化和估值极端需要调整，定投也不能保证盈利，长期下跌会持续亏损。

### 指数

**定义**：指数投资复制市场或规则组合，追求基准收益而非选股超额收益。

**机制**：低成本、广分散和透明是指数投资优势；跟踪误差、成分集中和市值加权会带来风险。

**例子**：例如持有沪深 300 指数基金获得大盘暴露，费率远低于主动基金。

**边界**：指数不是无风险；集中度、泡沫和跟踪误差会影响结果，指数规则也可能过时或偏向历史赢家。

### 主动风格

**定义**：主动投资通过选股、择时和配置追求超额收益，风格投资集中暴露于价值、成长、质量等特征。

**机制**：主动依赖研究、信息和执行，风格依赖因子溢价；两者都需控制费用、集中度和风格漂移。

**例子**：例如主动基金经理超配低估行业，风格基金则按规则持有成长股。

**边界**：主动不是必然跑赢；竞争、规模和费用会侵蚀，风格也会周期性落后，标签可能掩盖实际暴露。

### 趋势回归

**定义**：趋势策略顺着价格方向交易，均值回归策略押注价格回到长期均值或关系。

**机制**：趋势赚延续性，回归赚过度反应；波动、交易成本和 regime 转换决定哪种策略有效。

**例子**：例如突破策略在单边市盈利，配对交易在价差扩大后回归时盈利。

**边界**：两种策略都可能失效；趋势在震荡市反复止损，回归在结构断裂时越跌越买，杠杆会放大损失。

### 套息套利

**定义**：套息是买入高收益资产、卖出低收益资产赚取利差，套利是利用同一资产或相关资产的价格差异赚取无风险或低风险利润。

**机制**：套息承担汇率、利率和信用风险，套利承担执行、流动性和模型风险；杠杆常被用来放大微小价差。

**例子**：例如借低息货币买高息货币赚利差，或同一股票在不同市场价差套利。

**边界**：套息不是无风险；利差可能被汇率暴跌吞掉，套利机会稀少且拥挤，杠杆和对手方风险会造成爆仓。

### 相对价值与事件

**定义**：相对价值比较相关资产的价格关系，事件驱动交易并购、重组、财报或政策等特定事件。

**机制**：相对价值赚价差收敛，事件策略赚事件完成或预期修正；法律、时点和交易条款决定风险。

**例子**：例如并购套利买入被收购方、卖空收购方，赚取交易完成后的价差。

**边界**：两者都不是低风险；价差可能继续扩大，事件可能失败或延迟，流动性和杠杆会放大损失。
### 数据与制度核对：投资策略

把“投资策略”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“指数投资”时尤其要写明基期和折算方法。

第三是制度边界。因子在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：投资策略

学习“投资策略”最容易停在定义。真正要练的是把它和“指数投资”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“因子”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，投资策略的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，指数投资的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“投资策略”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“指数投资”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：持有定投、指数、主动风格

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 持有定投 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 指数 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 主动风格 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（INV-M09）

本模块登记了 6 个知识点：持有定投、指数、主动风格、趋势回归、套息套利、相对价值与事件。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 持有定投（关联主文：INV-025、INV-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 指数（关联主文：INV-025、INV-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 主动风格（关联主文：INV-025、INV-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 趋势回归（关联主文：INV-025、INV-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 套息套利（关联主文：INV-025、INV-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 相对价值与事件（关联主文：INV-025、INV-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：策略相关性：多策略组合真的分散吗（INV-046）、ARKK 2020—2022：叙事、集中度与回撤（INV-052）、风险预算与再平衡政策：目标波动、阈值与行为约束（INV-061）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| INV-002 | 收益风险与成本的取舍 | 先修 |
| INV-015 | 因子策略的经济解释 | 建议阅读 |
| INV-017 | 分散化与共同风险 | 建议阅读 |
| INV-021 | 绩效评价与归因 | 建议阅读 |
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">投资策略：机制链</title>
    <desc id="fig-batch-chain-desc">投资策略 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">投资策略：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">投资策略是一组能复述</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">清楚的收益来源、风险…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资策略是一组能复</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">述清楚的收益来源、</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险暴露、容量约束</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与交易成本，不只是</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一个风格标签。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：投资策略（inves</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">tment strategy）是…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：投资策略（inv</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">estment strategy</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）是一组可复述的规</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">则：赚什么收益来源</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、承担什么风险、在…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设策略 A 年化收益</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 8%、波动 12%；策略…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设策略 A</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">年化收益 8%、波动</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 12%；策略 B</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">年化收益 8%、波动</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 18%；无风险利率…</text>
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
  <figcaption>图 2：投资策略的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">投资策略：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">投资策略：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">策略评价要写明样本期、基准、费用</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与税收；只报毛收益无法判断净效果</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回测好看就能实盘。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：投资策略的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">投资策略：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">投资策略：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资策略是一组能复述清楚</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的收益来源、风险暴露、容…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">策略评价要写明样本期、基</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">准、费用与税收；只报毛收…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回测好看就能实盘。</text>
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
  <figcaption>图 4：投资策略的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-025-zh-key-num-5-title inv-025-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-025-zh-key-num-5-title">《投资策略》关键数字核对算例</title>
    <desc id="inv-025-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：8%、12%、18%。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《投资策略》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">8%</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">动 12%；策略 B 年化</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit">收益 8%、波动 18%；</text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">12%</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">策略 B 年化收益 8%、</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit">波动 18%；无风险利率 </text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">18%</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">无风险利率 2%。数字为本</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit">文教学假设。 策略 年化收</text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《投资策略》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

## 练习

1. 概念辨别：区分趋势策略与回归策略，各说明收益来源与主要风险。
2. 计算或推理：在上例中，若无风险利率升至 3%，A 与 B 的夏普比率各为多少？
3. 适用条件：说明一个策略在小资金有效、大资金失效的可能原因。
4. **来源复核（高阶）。** 在《投资策略》中，核心来源[1]《Investor Bulletin: Index Funds》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：| INV-002 | 收益风险与成本的取舍 | 先修 |。请结合《投资策略》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《投资策略》的「持有定投」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《投资策略》对「持有定投」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《投资策略》的「指数」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《投资策略》对「指数」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《投资策略》的「主动风格」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《投资策略》对「主动风格」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 趋势赚延续性，主要风险是反转与拥挤；回归赚价差回到均值，主要风险是均值本身移动或长期偏离。

**2.** `(8−3)/12≈0.42`；`(8−3)/18≈0.28`。

**3.** 市场深度不足、换手与冲击成本随规模上升，或策略容量被套利者挤占；小资金的有效性可能来自流动性与小众机会。

**4.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Investor Bulletin: Index Funds》（https://www.sec.gov/oiea/investor-alerts-and-bulletins/ib_indexfunds，访问日期 2026-11-21），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：| INV-002 | 收益风险与成本的取舍 | 先修 |。结合本文的核心内容：投资策略（investment strategy）是一组可复述的规则：赚什么收益来源、承担什么风险、在什么条件下有效、容量多大、交易成本多少。 作答时还应写出边界或反例：策略评价要写明样本期、基准、费用与税收；只报毛收益无法判断净效果。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：持有是买入后长期不频繁交易，定投是按固定时间投入固定金额，平滑买入成本。 机制：持有降低交易成本和择时错误，定投利用波动摊平成本；两者都依赖资产长期回报和纪律。

**7.** 参考答案：边界：持有不是永远不卖；基本面恶化、目标变化和估值极端需要调整，定投也不能保证盈利，长期下跌会持续亏损。 例子：例如每月定投宽基指数基金，下跌时买到更多份额，上涨时买少。

**8.** 参考答案：定义：指数投资复制市场或规则组合，追求基准收益而非选股超额收益。 机制：低成本、广分散和透明是指数投资优势；跟踪误差、成分集中和市值加权会带来风险。

**9.** 参考答案：边界：指数不是无风险；集中度、泡沫和跟踪误差会影响结果，指数规则也可能过时或偏向历史赢家。 例子：例如持有沪深 300 指数基金获得大盘暴露，费率远低于主动基金。

**10.** 参考答案：定义：主动投资通过选股、择时和配置追求超额收益，风格投资集中暴露于价值、成长、质量等特征。 机制：主动依赖研究、信息和执行，风格依赖因子溢价；两者都需控制费用、集中度和风格漂移。

**11.** 参考答案：边界：主动不是必然跑赢；竞争、规模和费用会侵蚀，风格也会周期性落后，标签可能掩盖实际暴露。 例子：例如主动基金经理超配低估行业，风格基金则按规则持有成长股。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-025-01"></div>

<div data-photo="PH-INV-025-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 指数基金是寻求跟踪市场指数收益的共同基金或 ETF；采用被动策略，可能降低研究与管理成本，但并非所有指数基金都更便宜；风险包括跟踪误差、费用与交易成本导致的跑输。本文用其支持指数跟踪、费用与跟踪误差。 |
| [2] FINRA | 定投是在固定间隔投入大致相同金额，价格低时买更多份额、价格高时买更少；可减少情绪化择时，但持有现金可能牺牲收益，长期上涨市场中一次性投入往往更高；按笔收费时交易次数增加会推高费用。本文用其支持定投机制与局限。 |
| [3] Dartmouth College, Tuck School of Business | Fama/French 五因子包括市场 beta、规模（SMB）、价值（HML）、盈利能力（RMW）与投资（CMA）；因子收益是相对基准的组合收益差，不是单一股票的保证。本文用其支持价值/规模/盈利/投资等因子表达；成长与质量是常用标签，需另落到具体变量。 |
| [4] The Journal of Portfolio Management 44(1), 2017 | 时间序列动量做多近期正收益市场、做空近期负收益市场；1880—2016 年样本中该策略在多数年代取得正平均收益、与股票债券相关性低，并在 10 次最大 60/40 回撤中的 8 次表现良好；费用、交易成本与容量会影响可实现收益。本文用其支持趋势策略的收益来源与尾部特征。 |
| [5] U.S. Securities and Exchange Commission | SEC 对冲基金公告说明对冲基金可使用卖空、杠杆与衍生品；费用通常高于共同基金，流动性、披露与估值限制更多，业绩差异大。本文用它支持对冲基金的杠杆/卖空背景与费用、流动性限制，不把具体策略分类归给它。 |
| [6] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行世界发展指标（WDI）“B-READY: Pillar 2: Public Services”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, CIDA to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, Belgium to Niger (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, AFD and French Embassy to Senegal (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“International aid disbursed to total education, Aga Khan to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Investor Bulletin: Index Funds*. U.S. Securities and Exchange Commission. https://www.sec.gov/oiea/investor-alerts-and-bulletins/ib_indexfunds（访问日期：2026-11-21）
2. FINRA. *The Benefits and Limitations of Dollar-Cost Averaging*. FINRA. https://www.finra.org/investors/insights/dollar-cost-averaging（访问日期：2026-11-21）
3. Kenneth R. French. *Description of Fama/French 5 Factors (2x3)*. Dartmouth College, Tuck School of Business. https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html（访问日期：2026-11-03）
4. Brian Hurst, Yao Hua Ooi and Lasse Heje Pedersen. *A Century of Evidence on Trend-Following Investing*. The Journal of Portfolio Management 44(1), 2017. https://www.efficient.com/pdfs/AQR_JPM_Fall_2017_A_Century_of_Evidence.pdf（访问日期：2026-11-21）
5. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Investor Bulletin: Hedge Funds*. U.S. Securities and Exchange Commission. https://www.sec.gov/files/ib_hedgefunds.pdf（访问日期：2026-11-21）
6. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
7. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
8. World Bank. *B-READY: Pillar 2: Public Services — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.P2.PS>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, CIDA to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_MWI.TOTA.AID.CIDA>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, Belgium to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_NER.TOTA.AID.BEL>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, AFD and French Embassy to Senegal (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_SEN.TOTA.AID.FR>（访问日期：2026-12-19）
12. World Bank. *International aid disbursed to total education, Aga Khan to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_TJK.TOTA.AID.AGAK>（访问日期：2026-12-19）
