---
lang: zh-CN
title: 对冲的目的与代价
slug: hedging-purpose-and-cost
summary: 用咖啡采购的假设例子说明期货与期权如何锁定价格、放弃部分上行并留下基差风险，并计算保证金、融资、手续费和有效价格。
---


## 问题与输出

对冲用相反或相关的头寸降低特定风险。输出是对冲比例、工具、期限、成本和剩余基差风险；目标是锁定可承受的净敞口，降低现金流波动，而不是消除所有不确定性或提高收益。

## 输入与数据要求

需要现货敞口、价格或久期敏感度、合约规模、到期日、保证金比例、融资利率、手续费和基差历史；基差要按同一品种、地点和质量对齐。示例为假设：3 个月后买入 100 吨咖啡，现价 2,000 元/吨，期货同价，合约 10 吨/手，保证金 10%，融资 3%/年，手续费 50 元。

对冲与投机的区分按 OpenStax：对冲是用于降低风险暴露的风险管理工具，投机则是对未来方向的下注[1]。

## 假设

期货与现货价格高度相关；基差均值回归但不确定；对冲期间不调整现货采购量；不考虑套保会计和税；保证金可随时补足；示例为教学假设，不构成交易建议。

## 步骤

1. 敞口 `100×2,000 = 200,000 元`；合约名义 `10×2,000 = 20,000 元`；合约数 `200,000/20,000 = 10 手`。
2. 买入 10 手期货，保证金 20,000 元；3 个月融资成本 `20,000×3%×0.25 = 150 元`。
3. 若期货与现货都涨到 2,300：现货成本 230,000 元，期货盈利 30,000 元，净成本 200,000 元。
4. 若都跌到 1,700：现货成本 170,000 元，期货亏损 30,000 元，净成本仍为 200,000 元。
5. 若期货涨到 2,300、基差为 +50 元/吨（此处基差 = 现货价 - 期货价），则现货成本 235,000 元；加手续费 50 元与融资 150 元（共 200 元），净成本 `235,000-30,000+200 = 205,200 元`，有效价格 2,052 元/吨。
6. 若改用执行价 2,000 元/吨的期权，权利金为名义额的 3% 即 6,000 元，最高有效买入价约 2,060 元/吨，但保留价格下跌的好处，且没有追加保证金。
7. 记录对冲比例、到期展期和基差变化。

期货一侧的机制同样按 OpenStax：合约约定按今天锁定的价格在未来交易资产，交易所要求缴纳保证金并按每日盯市结算，以降低对手方风险[2]。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-020-chain-title fig-inv-020-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-020-chain-title">INV-020：三段判断链</title>
    <desc id="fig-inv-020-chain-desc">算敞口：采购量乘以单价；基差：现货价减期货价；期权：权利金换保护，保留上行</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">算敞口</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">采购量乘以单价</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">基差</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">现货价减期货价</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">期权</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">权利金换保护，保留上行</text>
  </svg>
  <figcaption>图 1：INV-020的三段判断链——算敞口 → 基差 → 期权。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 结果解读

期货把价格锁定在 2,000 元附近，代价是放弃下跌带来的好处，并承担保证金、融资、手续费和基差。对冲比例 1.0 只对冲价格风险，不对冲数量、质量、对手方和流动性风险。基差 +50 元/吨使有效买入价升至 2,052 元，说明“锁价”锁的是期货价加基差，不是现货绝对价。套期保值比率应按敞口敏感度匹配，而不是按数量机械匹配；期权保留价格下跌的好处，但权利金更高 [3]。成本应与风险降低幅度比较。

## 失败条件

- 敞口或敏感度测算错误；
- 过度对冲或对冲不足；
- 基差扩大且未预留缓冲；
- 保证金不足被迫平仓；
- 展期成本上升、流动性下降；
- 未考虑保证金占用的机会成本；
- 场外合约的对手方违约 [3]；
- 会计和税处理错误；
- 把对冲当成方向性投机；
- 对冲了本可通过分散化消除的风险。

## 验证

比较对冲前后损益；回测基差；做 ±15% 价格情景；计算对冲有效性；压力测试保证金；检查合约流动性、展期价差以及工具与现货的到期、币种和质量匹配。

## 复现

`合约数 = 敞口/合约名义`；`净成本 = 现货成本 - 期货损益 + 费用`；`有效价格 = 净成本/数量`。示例：`10 = 200,000/20,000`；`205,200/100 = 2,052`。

<!-- kp-supplement:start -->
## 知识点精读

### 风险敞口

**定义**：风险敞口是组合对市场、利率、信用、汇率、商品、流动性和因子的敏感度。

**机制**：敞口可用 beta、久期、信用利差、VaR 和因子回归衡量；显性和隐性敞口共同决定损失。

**例子**：例如股票组合 beta 1.2，市场跌 10% 预期跌约 12%，另有行业和汇率敞口。

**边界**：敞口不是单一数字；非线性、相关性和尾部会使实际损失偏离，模型也可能漏掉隐藏风险。

### 工具选择

**定义**：风险管理工具包括现金、期货、期权、互换、ETF 和结构性产品，用于对冲、保险或分散。

**机制**：工具的选择取决于风险类型、期限、流动性、成本和基差；期货线性、期权有凸性、互换定制。

**例子**：例如用股指期货对冲市场 beta，用期权对冲尾部，用外汇远期对冲汇率。

**边界**：工具不是越复杂越好；基差、对手方、保证金和条款风险会造成对冲失败，流动性差的工具在压力下无法调整。

### 对冲误差

**定义**：对冲误差是对冲后剩余的风险或对冲效果与目标的偏离，来自基差、相关性、期限和建模错误。

**机制**：对冲比率、工具选择和动态调整决定误差；不完全对冲可能保留方向观点或引入新风险。

**例子**：例如用行业 ETF 对冲个股，成分不同导致跟踪误差，个股特有风险仍在。

**边界**：对冲不是消除风险；基差扩大、相关性断裂和对手方违约会造成损失，过度对冲也会增加成本和流动性风险。

### 情景

**定义**：风险情景是对利率、增长、通胀、信用、汇率或极端事件的假设组合，用于估算损失和资本需求。

**机制**：情景可历史、假设或压力测试；相关性、反馈和流动性在压力下改变，需覆盖尾部。

**例子**：例如利率上升 200 个基点、房价下跌 20%、失业率上升 5 个百分点的组合压力测试。

**边界**：情景不是预测；假设主观、尾部可能更极端，模型可能低估反馈和流动性，情景覆盖不足会漏掉新型风险。

### 流动性和尾部风险

**定义**：流动性风险是无法及时变现或融资的风险，尾部风险是极端但概率低的损失。

**机制**：流动性在压力下恶化，尾部事件相关性上升、杠杆被迫平仓；VaR 等常态模型常低估尾部。

**例子**：例如危机中债券基金赎回激增，被迫折价卖出，损失远超平常波动。

**边界**：流动性不是常态；平时深度可能在压力下消失，尾部模型也可能因历史样本不足而低估，保险和对冲有基差和对手方风险。
### 数据与制度核对：对冲

把“对冲”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“基差风险”时尤其要写明基期和折算方法。

第三是制度边界。期货在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：对冲

学习“对冲”最容易停在定义。真正要练的是把它和“基差风险”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“期货”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，对冲的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，基差风险的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“对冲”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“基差风险”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：对冲

1. 用一句话说明“对冲”的分子、分母和单位，再说明它与“基差风险”不是同一个指标。
2. 给出一个“期货”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：风险敞口、工具选择、对冲误差

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 风险敞口 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 工具选择 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 对冲误差 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（INV-M12）

本模块登记了 5 个知识点：风险敞口、工具选择、对冲误差、情景、流动性和尾部风险。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 风险敞口（关联主文：INV-020、INV-032、INV-041）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 工具选择（关联主文：INV-020、INV-032、INV-041）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 对冲误差（关联主文：INV-020、INV-032、INV-041）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 情景（关联主文：INV-020、INV-032、INV-041）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 流动性和尾部风险（关联主文：INV-020、INV-032、INV-041）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：对冲比率：方差最小、基差与尾部保护的取舍（INV-041）、对冲与压力：“风险敞口”与“工具选择”的进阶专题（INV-060）、尾部对冲的成本与取舍：期权保险、趋势策略与现金缓冲（INV-074）。
- 必需先修：分散化与共同风险（INV-017）。
- 相关与推荐阅读：分散化与共同风险（INV-017）、资产配置与风险预算（INV-018）、一价定律与无套利（FIN-014）、资产定价模型入门（FIN-015）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">对冲的目的与代价：机制链</title>
    <desc id="fig-batch-chain-desc">对冲的目的与代价 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">对冲的目的与代价：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用咖啡采购的假设例子</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">说明期货与期权如何锁…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用咖啡采购的假设例</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">子说明期货与期权如</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">何锁定价格、放弃部</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分上行并留下基差风</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">险，并计算保证金、…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：对冲用相</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">反或相关的头寸降低特…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：对冲用</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相反或相关的头寸降</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">低特定风险。输出是</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">对冲比例、工具、期</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">限、成本和剩余基差…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需要现货敞口、价格或</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">久期敏感度、合约规模…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需要现货敞口、价格</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">或久期敏感度、合约</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">规模、到期日、保证</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金比例、融资利率、</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">手续费和基差历史…</text>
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
  <figcaption>图 2：对冲的目的与代价的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">对冲的目的与代价：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">对冲的目的与代价：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">敞口或敏感度测算错误；</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">过度对冲或对冲不足；</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基差扩大且未预留缓冲；</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">保证金不足被迫平仓…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：分散化与共同风险（INV-0</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">17）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：对冲的目的与代价的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">对冲的目的与代价：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">对冲的目的与代价：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用咖啡采购的假设例子说明</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期货与期权如何锁定价格、…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">敞口或敏感度测算错误；</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">过度对冲或对冲不足…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：分散化与共同风险（INV-017）</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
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
  <figcaption>图 4：对冲的目的与代价的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **计算。** 需要几手期货？
2. **计算。** 价格跌到 1,700 元时，净成本是多少？
3. **判断。** 基差 +50 元/吨如何影响有效价格？
4. 用 100 字说明《对冲的目的与代价》里的核心指标，必须写出分母和单位。
5. 把“对冲”与“基差风险”各写成一个可观察变量，并指出二者的时间差。
6. 给“期货”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《对冲的目的与代价》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《对冲的目的与代价》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《对冲的目的与代价》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **证据分级。** 从《对冲的目的与代价》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
11. **反事实演算。** 从《对冲的目的与代价》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《对冲的目的与代价》中，核心来源[1]《Principles of Finance, 20.1 The Importance of Risk Management》（OpenStax, Rice University）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：分散化与共同风险（INV-017）。请结合《对冲的目的与代价》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 10 手。 依据：例子：例如股票组合 beta 1.2，市场跌 10% 预期跌约 12%，另有行业和汇率敞口。

**2.** `170,000 + 30,000 = 200,000 元`（未计费用）。

**3.** 有效价格升至约 2,052 元/吨，含 50 元基差和 2 元费用。

**12.** 参考答案：来源[1]为 OpenStax, Rice University 的《Principles of Finance, 20.1 The Importance of Risk Management》（https://openstax.org/books/principles-finance/pages/20-1-the-importance-of-risk-management，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：分散化与共同风险（INV-017）。结合本文的核心内容：例子：例如股票组合 beta 1.2，市场跌 10% 预期跌约 12%，另有行业和汇率敞口。 作答时还应写出边界或反例：例子：例如股票组合 beta 1.2，市场跌 10% 预期跌约 12%，另有行业和汇率敞口。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-020-01"></div>

<div data-photo="PH-INV-020-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax, Rice University | 该节把对冲定义为降低风险暴露的风险管理工具，把投机定义为对未来的方向性下注，并区分二者。 |
| [2] OpenStax, Rice University | 该节说明期货合约按今天锁定的价格在未来交易资产，交易所要求保证金并每日盯市，以降低对手方风险。 |
| [3] OpenStax, Rice University | 该节说明远期合约是双方定制、存在对手方风险的合约；期权买方支付权利金，获得权利而非义务，可用于对冲价格风险。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to total education, DANIDA to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, BEI to Albania (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, AFD to Burkina Faso (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, BADEA to Côte d'Ivoire (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Julie Dahlquist and Rainford Knight. “Principles of Finance, 20.1 The Importance of Risk Management.” OpenStax. <https://openstax.org/books/principles-finance/pages/20-1-the-importance-of-risk-management>（访问日期：2026-10-30）
2. Julie Dahlquist and Rainford Knight. “Principles of Finance, 20.2 Commodity Price Risk.” OpenStax. <https://openstax.org/books/principles-finance/pages/20-2-commodity-price-risk>（访问日期：2026-10-30）
3. Julie Dahlquist and Rainford Knight. “Principles of Finance, 20.3 Exchange Rates and Risk.” OpenStax. <https://openstax.org/books/principles-finance/pages/20-3-exchange-rates-and-risk>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to total education, DANIDA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_AFG.TOTA.AID.DANIDA>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, BEI to Albania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_ALB.TOTA.AID.BEI>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, AFD to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_BFA.TOTA.AID.AFD>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, BADEA to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_CIV.TOTA.AID.BADEA>（访问日期：2026-12-19）
