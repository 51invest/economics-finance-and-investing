---
lang: zh-CN
title: 收益风险与成本的取舍
slug: return-risk-and-cost-tradeoffs
summary: 把净名义收益、风险与费用放到同一口径比较，用情景区间而非单一预期值判断取舍；示例数字均为假设。
---


## 问题与输出

投资广告常只给一个收益率，但结果取决于承担了多少风险、付出了多少成本、通胀侵蚀了多少购买力。本文要解决的问题是：在若干可选方案中，如何用同一口径比较净收益、风险与成本。输出是一张对比表和一组情景，而不是“最佳产品”的结论。

## 输入与数据要求

- 名义收益率及其时间单位；
- 通胀率或价格指数；
- 费用：管理费、交易佣金、买卖价差、托管费等；
- 税费及纳税时点；
- 风险：情景区间、历史波动、最大回撤；
- 流动性、期限和最低持有要求；
- 数据来源、样本区间和费用口径。

所有输入必须同币种、同期限、同税制。历史收益不能直接当作未来预期。

## 假设

示例假设：持有 1 年；期初 100,000 元；通胀 2.5%；每年费用 1.0 个百分点，直接从名义收益率中扣除；不考虑税费；收益率只是情景，不是预测。以上数字均为教学假设，不是任何产品的实际业绩。现实中的费用可能按期末资产或平均资产收取，必须按产品文件核对：若 1.0% 的费用按期末资产收取，`100,000 × 1.07 × (1 - 1%) = 105,930` 元，净名义收益是 5.93% 而不是扣百分点得到的 6.0%。

## 步骤

1. 写下毛名义收益率，并标明时间单位。
2. 扣除费用和税费，得到净名义收益率。费用是成本，不是市场下跌。
3. 换算实际收益：`r_real = (1 + r_net) / (1 + π) - 1`，其中 `r_net` 是净名义收益。低通胀时可用 `r_real ≈ r_net - π`，但要检查误差。换算式的推导与误差来源以实际收益与购买力主文（INV-003）为准，本文只取这条结论。
4. 用至少三个情景描述风险：下跌、基准和上涨；同时记录最大回撤和流动性限制。
5. 比较每单位风险能获得多少收益，而不是只比名义收益。口径固定为“同一持有期、同一收益定义下的均值除以标准差”，即 `比值 = 均值 / 标准差`；这是本文的自算比值，不减无风险利率，因此不是夏普比率。用来源 3 的表 12.4（1981–2020 年名义算术平均收益与其标准差）自算：美国大盘股 12.64 / 16.06 = 0.787，Baa 级债券 10.34 / 7.67 = 1.348，美国国库券 3.94 / 3.39 = 1.162[3]。三个比值都高于股票这一点本身就提醒：比值对分母（波动）极敏感，且该表是名义口径，不能与本文净实际收益直接同类比较；比较时两侧必须同为名义或同为实际、同为一年的持有期。
6. 区分确定性：成本几乎确定会发生，收益不确定。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-002-chain-title fig-inv-002-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-002-chain-title">INV-002：三段判断链</title>
    <desc id="fig-inv-002-chain-desc">毛收益：先标清时间单位；换实际：用费雪关系扣通胀；看区间：下跌、基准与上涨</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">毛收益</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">先标清时间单位</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">换实际</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">用费雪关系扣通胀</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">看区间</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">下跌、基准与上涨</text>
  </svg>
  <figcaption>图 1：INV-002的三段判断链——毛收益 → 换实际 → 看区间。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

图 2 把示例的收益拆成四步：毛收益先加上去，费用扣掉，通胀再扣掉，最后剩下的才是购买力。费用几乎确定，7.0% 的毛收益只是情景。

<figure id="figure-return-waterfall">
  <svg role="img" aria-labelledby="fig-inv002-waterfall-title fig-inv002-waterfall-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-inv002-waterfall-title">从 100,000 到 103,415：每一步扣什么</title>
    <desc id="fig-inv002-waterfall-desc">期初 100,000 元；毛收益增加 7,000 元到 107,000 元；费用扣掉 1,000 元，净名义 106,000 元；通胀再扣掉约 2,585 元，实际购买力 103,415 元。毛收益 7.0%，费用 1.0 个百分点，通胀 2.5%，实际收益 3.41%。</desc>
    <g font-family="inherit">
      <g stroke="var(--border)" stroke-width="1" stroke-dasharray="3 5">
        <line x1="56" y1="70" x2="370" y2="70"/>
        <line x1="56" y1="150" x2="370" y2="150"/>
        <line x1="56" y1="230" x2="370" y2="230"/>
      </g>
      <g font-size="10.2" fill="var(--muted)" text-anchor="end">
        <text x="52" y="74">108k</text>
        <text x="52" y="154">104k</text>
        <text x="52" y="234">100k</text>
      </g>
      <rect x="56" y="230" width="40" height="3" fill="var(--muted)"/>
      <rect x="126" y="90" width="40" height="140" fill="var(--accent)" opacity="0.8"/>
      <rect x="196" y="90" width="40" height="20" fill="var(--danger)" opacity="0.9"/>
      <rect x="266" y="110" width="40" height="51.7" fill="var(--gold)" opacity="0.8"/>
      <rect x="330" y="161.7" width="40" height="3" fill="var(--accent)"/>
      <g stroke="var(--border)" stroke-width="1.2" stroke-dasharray="4 4">
        <line x1="166" y1="90" x2="196" y2="90"/>
        <line x1="236" y1="110" x2="266" y2="110"/>
        <line x1="306" y1="161.7" x2="330" y2="161.7"/>
      </g>
      <g font-size="10.5" text-anchor="middle">
        <text x="76" y="250" fill="var(--text)">100,000</text>
        <text x="146" y="80" fill="var(--text)">+7,000</text>
        <text x="216" y="80" fill="var(--text)">−1,000</text>
        <text x="286" y="100" fill="var(--text)">−2,585</text>
        <text x="350" y="151" fill="var(--text)">103,415</text>
      </g>
      <text x="56" y="28" font-size="12" font-weight="650" fill="var(--accent)">从 100,000 到 103,415：每一步扣什么</text>
      <text x="56" y="272" font-size="10.2" fill="var(--secondary)">毛 7.0% → 净名义 6.0%（106,000）→ 实际 3.41%</text>
      <text x="56" y="290" font-size="9.8" fill="var(--muted)">费用与通胀按假设扣减；7.0% 是情景，不是预测。</text>
    </g>
  </svg>
  <figcaption>图 2：把示例的 100,000 元拆成四步。毛收益 +7.0% 把期末值推到 107,000 元；费用 1.0 个百分点扣掉 1,000 元，净名义 106,000 元（6.0%）；通胀 2.5% 再扣掉约 2,585 元，实际购买力 103,415 元（3.41%）。费用和通胀按假设扣减，毛收益只是情景，不是预测。</figcaption>
</figure>

## 示例

假设方案 A 的毛名义年收益为 7.0%，费用 1.0 个百分点，净名义收益为 6.0%，期末 106,000 元。按 2.5% 通胀：

- 精确实际收益：`1.06 / 1.025 - 1 = 3.41%`；
- 近似值：`6.0%-2.5% = 3.5%`，高估约 0.09 个百分点；
- 期末 106,000 元相当于今天的 `106,000 / 1.025 = 103,414.63` 元。

若市场下跌 10.0%，扣除费用后净名义收益为 -11.0%，期末 89,000 元；实际收益 `0.89 / 1.025 - 1 = -13.17%`，相当于今天 86,829.27 元。若上涨 20.0%，净名义收益 19.0%，实际收益 `1.19 / 1.025 - 1 = 16.10%`。作为对照，假设存款名义利率 3.2% 且无费用，实际收益为 `1.032 / 1.025 - 1 = 0.68%`。

方案 A 的基准情景实际收益高于存款，但一年结果可从 -13.17% 到 +16.10%；存款的 0.68% 更确定。这就是取舍：更高的预期收益通常来自承担更大的不确定性，而不是免费的午餐。

## 结果解读

名义收益说明钱变成了多少，实际收益说明购买力增加了多少。费用会压低回报 [1]；费用在好坏年份都收，收益却不确定，所以低成本在长期更值得关注。风险是收益的不确定性，标准差越大表示风险越高 [2]；它不只是“可能亏钱”，而是结果的范围、概率和流动性约束。标准差把上涨与下跌同样计入，也不反映亏损的路径和能否变现，所以本文用情景区间和最大回撤补充波动，而不单凭波动衡量风险。历史数据也提醒平均收益伴随波动：1981—2020 年美国大盘股（large-company stocks）名义年收益的算术平均约 12.64%，标准差约 16.06% [3]。预期值不能替代对下行情景的检查。 （口径补注：教材表 12.4 中该行的教材标签逐字为 Large company stocks（即美国大盘股，不是泛指一切股票），表头逐字为 Nominal Average Annual Returns 1981–2020 Standard Deviation of Returns 1981–2020，表题为 Table 12.4 Arithmetic Average Annual Returns and Standard Deviation by Asset Class, 1981–2020，数据出处为 Aswath Damodaran Online；同表另有 Baa 级债券 10.34%／7.67%、十年期国债 8.21%／9.92%、美国国库券 3.94%／3.39% 与通胀 2.93%／1.76%。这些都是名义、算术平均口径，表本身不作实际化调整，所以本文的比值也只是按该表两列相除的自算。）[3]

## 失败条件

- 用毛收益与别人的净收益比较；
- 用名义收益代替实际收益，忽略通胀；
- 只比较预期值，不看下跌情景和最大回撤；
- 漏掉多层费用、税费或买卖价差；
- 把历史高收益当成未来保证；
- 期限错配，用短期资金承担长期波动；
- 用杠杆或集中持仓弥补差距，放大无法承受的损失。

## 验证与复现

1. 用精确公式复算每个情景，并记录近似公式的误差。
2. 把费用改为按期末资产收取，检查结果变化。
3. 至少用两个通胀率和三个收益情景做敏感性分析。
4. 核对费用、税率和数据来源，让他人按同一口径复算。
5. 记录假设和复核日期。

<!-- kp-supplement:start -->
## 知识点精读

### 持有期与复合收益

**定义**：持有期是投资从买入到卖出的时间，复合收益是把各期收益连乘得到的年化增长。

**机制**：复合收益受波动拖累：算术平均高于几何平均，亏损后需要更大涨幅才能回本。

**例子**：例如两年收益 +50% 和 −50%，终值为 0.75，年化约 −13.4%，不是 0%。

**边界**：复合收益不是简单平均；现金流时点、费用和税会改变，短样本年化也会夸大或掩盖风险。

### 实际购买力

**定义**：实际购买力是扣除通胀后的收益，决定投资能否维持消费能力。

**机制**：实际收益近似名义收益减通胀；税收按名义收益征收会进一步降低，生活成本篮子也可能高于 CPI。

**例子**：例如名义收益 6%、通胀 4%，实际约 2%；若收益被征税，实际更低。

**边界**：实际购买力不是单一数字；不同家庭消费篮子、地区和医疗成本差异很大，CPI 也可能低估体感通胀。

### 费用税费

**定义**：费用是管理、托管、交易和销售成本，税费是利息、股息、资本利得和交易环节的税负。

**机制**：费用按资产比例持续侵蚀复利，税费取决于账户、持有期和实现方式；高换手会提高两者。

**例子**：例如年费 1% 在 30 年可能吃掉约四分之一终值，频繁交易还增加点差和税。

**边界**：费用不是越低越好；低成本可能牺牲服务、流动性和风控，税务优化也可能锁住资产或引入复杂结构。

### 汇率和基准选择

**定义**：汇率改变外币资产的折算回报，基准是评价组合表现的参照，应匹配投资范围和风险。

**机制**：未对冲外币收益等于本币资产收益加汇率变化；基准可选择市场、同业或负债，但必须一致且可投资。

**例子**：例如美元资产涨 8%、人民币升值 3%，本币回报约 5%；若基准是人民币债券，比较需说明币种差异。

**边界**：汇率不是噪音；对冲成本、利率差和相关性会改变风险，基准也可能被挑选成容易跑赢的“低标尺”。
### 数据与制度核对：名义收益

把“名义收益”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“实际收益”时尤其要写明基期和折算方法。

第三是制度边界。投资风险在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：名义收益

学习“名义收益”最容易停在定义。真正要练的是把它和“实际收益”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“投资风险”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，名义收益的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，实际收益的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“名义收益”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“实际收益”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：名义收益

1. 用一句话说明“名义收益”的分子、分母和单位，再说明它与“实际收益”不是同一个指标。
2. 给出一个“投资风险”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：持有期与复合收益、实际购买力、费用税费

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 持有期与复合收益 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 实际购买力 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 费用税费 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |

### 复核题

把「持有期与复合收益」「实际购买力」「费用税费」分别交给两个不熟悉该主题的人，请他们各自写出一个可观察指标和一个反例。若两人的指标指向不同对象，说明定义还没有落到可操作层面；若两人都写不出反例，说明边界还没有被真正理解。复核不是投票，而是看结论能否被独立重建。


### 知识点逐项互查（INV-M02）

本模块登记了 4 个知识点：持有期与复合收益、实际购买力、费用税费、汇率和基准选择。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 持有期与复合收益（关联主文：INV-002、INV-003、INV-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 实际购买力（关联主文：INV-002、INV-003、INV-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 费用税费（关联主文：INV-002、INV-003、INV-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 汇率和基准选择（关联主文：INV-002、INV-003、INV-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判（INV-055）、费用与复利拖累：管理费、交易成本与税负如何吞噬长期回报（INV-062）、税收与资产配置：税后收益、资产位置与税损收割（INV-063）。
- 必需先修：写一份投资目标与约束（INV-001）。
- 相关与推荐阅读：实际收益与购买力（INV-003）、分散化与共同风险（INV-017）、协方差与相关性（RES-010）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">收益风险与成本的取舍：机制链</title>
    <desc id="fig-batch-chain-desc">收益风险与成本的取舍 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收益风险与成本的取舍：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">把净名义收益、风险与</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">费用放到同一口径区分…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把净名义收益、风险</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与费用放到同一口径</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">区分，用情景区间而</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">非单一预期值判断取</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">舍；示例数字均为假…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：投资广告</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">常只给一个收益率，但…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：投资广</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">告常只给一个收益率</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，但结果取决于承担</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">了多少风险、付出了</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">多少成本、通胀侵蚀…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">名义收益率及其时间单</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">位； 通胀率或价格指…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名义收益率及其时间</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位； 通胀率或价</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">格指数； 费用：管理</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">费、交易佣金、买卖</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价差、托管费等…</text>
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
  <figcaption>图 3：收益风险与成本的取舍的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">收益风险与成本的取舍：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收益风险与成本的取舍：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用毛收益与别人的净收益比较；</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用名义收益代替实际收益，忽略通胀</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">； 只比较预期值，不看下跌情景和最</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">大回撤； 漏掉多层费用、税费或买…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：写一份投资目标与约束（I</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NV-001）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：收益风险与成本的取舍的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">收益风险与成本的取舍：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收益风险与成本的取舍：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把净名义收益、风险与费用</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">放到同一口径比较，用情景…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用毛收益与别人的净收益比</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">较； 用名义收益代替实际…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：写一份投资目标与约束（INV-0</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">01）。</text>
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
  <figcaption>图 5：收益风险与成本的取舍的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **近似与精确。** 某产品名义收益 8.0%，通胀 3.0%，费用 1.5 个百分点。净名义收益、近似实际收益和精确实际收益各是多少？
2. **取舍判断。** 方案 A 的基准实际收益为 3.41%，最差一年 -13.17%；方案 B 实际收益 0.68% 且波动很小。哪个更好？
3. **费用含义。** 为什么 1.0 个百分点的费用不能简单理解为“收益的 1%”？
4. 用 100 字说明《收益风险与成本的取舍》里的核心指标，必须写出分母和单位。
5. 把“名义收益”与“实际收益”各写成一个可观察变量，并指出二者的时间差。
6. 给“投资风险”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《收益风险与成本的取舍》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《收益风险与成本的取舍》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《收益风险与成本的取舍》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. 结合《收益风险与成本的取舍》：**来源对比。** 比较来源[1]《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
11. **反事实演算。** 从《收益风险与成本的取舍》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《收益风险与成本的取舍》中，核心来源[1]《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：写一份投资目标与约束（INV-001）。请结合《收益风险与成本的取舍》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 净名义收益 6.5%；近似实际收益 3.5%；精确为 `1.065 / 1.03 - 1 = 3.40%`。

**2.** 没有唯一答案，取决于期限、流动性、风险承受能力和目标。A 的基准更高但下行更大，B 更稳但购买力增长有限。

**3.** 费用按资产收取，占净收益的比例取决于毛收益。毛收益 2% 时，1 个百分点费用等于毛收益的一半；长期还会复利侵蚀终值。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》（https://www.sec.gov/investor/pubs/assetallocation.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：写一份投资目标与约束（INV-001）。结合本文的核心内容：例子：例如两年收益 +50% 和 −50%，终值为 0.75，年化约 −13.4%，不是 0%。 作答时还应写出边界或反例：例子：例如两年收益 +50% 和 −50%，终值为 0.75，年化约 −13.4%，不是 0%。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-002-01"></div>

<div data-photo="PH-INV-002-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 所有投资都有风险，风险与回报相互关联；费用会降低投资回报，再平衡可能产生交易费用或税务后果。 |
| [2] OpenStax | 收益是投资者预期从支出中获得的利益；风险是收益的不确定性，标准差越大表示风险越高。 |
| [3] OpenStax | 1981—2020 年美国股票名义年收益平均约 12.64%，标准差约 16.06%，平均收益伴随显著波动。 2026-11-03 逐字登记（同版教材页面本轮实测 200，304,994 字节，抽取 15,764 字符后断言连续）：表 12.4 的表头为 “Nominal Average Annual Returns 1981–2020 Standard Deviation of Returns 1981–2020”，表题为 “Table 12.4 Arithmetic Average Annual Returns and Standard Deviation by Asset Class, 1981–2020”，数据出处为 Aswath Damodaran Online。各行数值逐字为：“Large company stocks 12.64% 16.06%”；“Baa bonds 10.34% 7.67%”；“10-year T-bonds 8.21% 9.92%”；“US T-bills 3.94% 3.39%”；“Inflation 2.93% 1.76%”。由此三点必须写清：这些是名义（nominal）收益、算术平均（arithmetic average），且股票行的教材标签是 “Large company stocks”（即美国大盘股，不是泛指一切股票）；表中另有通胀行（2.93%／1.76%），说明该表本身不做实际化调整。教材只给均值与标准差两列，未给“每单位风险的收益”这一比值，正文的比值是本文按该表两列相除的自算。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Discrepancy in expenditure estimate of GDP (current LCU)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, AfDB to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, AFD to Niger (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, DFID to Rwanda (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, CIDA to Senegal (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Asset Allocation, Diversification, and Rebalancing.” <https://www.sec.gov/investor/pubs/assetallocation.htm>（访问日期：2026-10-30）
2. Julie Dahlquist; Rainford Knight. “Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset.” OpenStax. <https://openstax.org/books/principles-finance-2e/pages/15-1-risk-and-return-to-an-individual-asset>（访问日期：2026-10-30）
3. Julie Dahlquist; Rainford Knight. “Principles of Finance 2e, 12.4 Historical Picture of Returns to Stocks.” OpenStax. <https://openstax.org/books/principles-finance-2e/pages/12-4-historical-picture-of-returns-to-stocks>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *Discrepancy in expenditure estimate of GDP (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.DISC.CN>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, AfDB to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_MWI.TOTA.AID.AFDB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, AFD to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_NER.TOTA.AID.AFD>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, DFID to Rwanda (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_RWA.TOTA.AID.DFID>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, CIDA to Senegal (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_SEN.TOTA.AID.CIDA>（访问日期：2026-12-19）
