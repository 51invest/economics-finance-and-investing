---
lang: zh-CN
title: 绩效评价与归因
slug: performance-evaluation-and-attribution
summary: 用一组假设的股票/债券组合，把 8.7% 的组合收益与 6.8% 的基准收益比较，扣除 0.60% 费用后分解配置、选择与交互效应，并说明一年样本为何不足以证明能力。
---


## 问题与输出

绩效评价回答“结果是否达到目标、是否承担了相应风险”；归因回答“超额收益来自配置、选择还是交互”。输出是净收益、相对基准的超额收益、风险调整指标、归因分解和不确定性说明，不是对管理人的总体评判。

## 输入与数据要求

需要组合与基准的同期收益、期初权重、费用、现金流和样本长度。收益频率应一致，权重应为同一时点，基准须可投资且风格匹配。示例为假设的一年期、12 个月观测：组合股票/债券 70/30，基准 60/40；股票组合收益 12%、基准 10%；债券组合 1%、基准 2%；年费 0.60%；跟踪误差 4%。

业绩呈现的口径按 CFA Institute 的 GIPS：以时间加权总收益报告组合业绩、按 composite 汇总并作出必要披露，目标是公平呈现与充分披露[1]。

## 假设

收益为毛收益，费用按年 0.60% 近似直接从超额收益中扣减；无期间现金流，或已用时间加权收益消除现金流影响；单币种、无税；权重在期初确定；显著性检验假设月度超额独立同分布；所有数字为教学假设。

## 步骤

1. 组合收益 `0.7×12% + 0.3×1% = 8.7%`；基准 `0.6×10% + 0.4×2% = 6.8%`；毛超额 `1.9` 个百分点。
2. 扣费：净超额约 `1.9%-0.60% = 1.30` 个百分点。
3. 配置效应 `Σ(w_p-w_b)×r_b = 0.1×10% + (-0.1)×2% = 0.8` 个百分点。
4. 选择效应 `Σw_b×(r_p-r_b) = 0.6×2% + 0.4×(-1%) = 0.8` 个百分点。
5. 交互效应 `Σ(w_p-w_b)×(r_p-r_b) = 0.1×2% + (-0.1)×(-1%) = 0.3` 个百分点；三项合计 `1.9`，与毛超额一致。
6. 风险调整：信息比率 `1.30%/4% = 0.33`。
7. 显著性：月均超额 `1.30%/12 = 0.108%`，月跟踪误差 `4%/√12 = 1.15%`，两者之比 `0.108%/1.15% ≈ 0.09` 是月均信息比，再乘 `√12` 得 `t ≈ 0.33`，不能拒绝“无技能”。

组合层面的算法按 OpenStax：组合收益是各资产收益的加权平均，组合波动率取决于权重、各资产波动率与相关性[2]。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-021-chain-title fig-inv-021-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-021-chain-title">INV-021：三段判断链</title>
    <desc id="fig-inv-021-chain-desc">毛超额：组合收益减基准；归因：配置、选择与交互；显著性：信息比率与 t 值</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">毛超额</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">组合收益减基准</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">归因</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">配置、选择与交互</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">显著性</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">信息比率与 t 值</text>
  </svg>
  <figcaption>图 1：INV-021的三段判断链——毛超额 → 归因 → 显著性。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 图解：1.9 个百分点，拆成三块

<figure id="figure-attribution-bridge">
  <svg role="img" aria-labelledby="fig-attrib-title fig-attrib-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-attrib-title">从基准 6.8% 到组合 8.7% 的归因阶梯</title>
    <desc id="fig-attrib-desc">基准 6.8%，加配置 0.8、选择 0.8、交互 0.3，得毛收益 8.7%；扣费 0.60 后净收益 8.1%，相对基准净超额 1.30。纵轴从 6.5% 开始。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">从基准 6.8% 到组合 8.7%</text>
    <text x="20" y="43" font-size="9.2" fill="var(--muted)" font-family="inherit">配置 +0.8｜选择 +0.8｜交互 +0.3；合计 +1.9</text>
    <line x1="45" y1="60" x2="45" y2="240" stroke="var(--border)" stroke-width="1"/>
    <g fill="var(--muted)" font-size="8.5" text-anchor="end" font-family="inherit">
      <text x="40" y="244">6.5%</text>
      <text x="40" y="204">7.0</text>
      <text x="40" y="164">7.5</text>
      <text x="40" y="124">8.0</text>
      <text x="40" y="84">8.5</text>
    </g>
    <g stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4">
      <line x1="45" y1="200" x2="270" y2="200"/>
      <line x1="45" y1="160" x2="270" y2="160"/>
      <line x1="45" y1="120" x2="270" y2="120"/>
    </g>
    <rect x="55" y="216" width="50" height="24" fill="var(--muted)" opacity="0.42"/>
    <rect x="105" y="152" width="50" height="64" fill="var(--accent)" opacity="0.72"/>
    <rect x="155" y="88" width="50" height="64" fill="var(--accent)" opacity="0.88"/>
    <rect x="205" y="64" width="50" height="24" fill="var(--gold)" opacity="0.62"/>
    <g font-size="8.8" fill="var(--secondary)" font-family="inherit">
      <text x="80" y="208" text-anchor="middle">基准 6.8%</text>
      <text x="126" y="144" text-anchor="middle">+0.8 配置</text>
      <text x="176" y="80" text-anchor="middle">+0.8 选择</text>
      <text x="226" y="56" text-anchor="middle">+0.3 交互</text>
    </g>
    <text x="262" y="72" font-size="9.5" font-weight="650" fill="var(--text)" font-family="inherit">组合 8.7%</text>
    <text x="20" y="264" font-size="9.2" fill="var(--muted)" font-family="inherit">扣费 0.60 → 净收益 8.1%；相对基准净超额 1.30。</text>
    <text x="20" y="284" font-size="9" fill="var(--muted)" font-family="inherit">信息比率 1.30 / 4 = 0.33；一年样本不足以证明能力。</text>
  </svg>
  <figcaption>图 2：基准 6.8%，配置效应 +0.8、选择效应 +0.8、交互效应 +0.3，合计毛超额 1.9、毛收益 8.7%。扣费 0.60 后净收益 8.1%，相对基准净超额 1.30。纵轴从 6.5% 起；数字为教学假设，归因口径不同会改变拆分。</figcaption>
</figure>

## 结果解读

1.30 个百分点的净超额在一年内与噪声难以区分；0.8 个百分点的配置效应来自超配高收益股票，0.8 个百分点的选择效应来自股票超基准 2 个百分点、债券落后 1 个百分点的净结果，0.3 个百分点来自两者交互。归因是事后分解，不是可重复的能力证明；样本越短、跟踪误差越大，结论越弱。同一组数字换用不同归因口径，会得到不同的配置与选择拆分，因此口径必须事前固定并披露。评价应同时看净收益、风险、风格一致性和规则遵守，而不是只看排名。

## 失败条件

- 基准与组合的风格、币种或期限不匹配；
- 用毛收益评价净结果，忽略费用、税费和滑点；
- 样本过短或经过筛选，存在幸存者偏差；
- 期间权重已变化却仍用期初权重归因；
- 跟踪误差为零或分母为零；
- 隐藏归因残差，或把交互项随意并入某一项；
- 用单年结果推断长期能力。

## 验证

用日频或周频数据重算；换用风格相近的替代基准；检查三项效应加总是否等于超额收益；用滚动窗口和自助法估计区间；比较扣费、扣税后的结果；核对组合与基准的现金流处理。

## 复现

`R_p=Σw_p r_p`；`R_b=Σw_b r_b`；`配置=Σ(w_p-w_b)r_b`；`选择=Σw_b(r_p-r_b)`；`交互=Σ(w_p-w_b)(r_p-r_b)`。示例：`8.7%-6.8%=1.9%`；`1.9%-0.60%=1.30%`；`0.8+0.8+0.3=1.9`。

<!-- kp-supplement:start -->
## 知识点精读

### 基准

**定义**：基准是评价投资组合表现的参照，应匹配投资范围、风险、币种和约束。

**机制**：基准可以是市场指数、同业组、负债或绝对目标；选择影响归因、激励和资金流。

**例子**：例如中国股票基金以沪深 300 为基准，全球组合用本币或对冲后的全球指数。

**边界**：基准不是随意挑低标尺；不匹配会掩盖风险、制造虚假超额收益，基准也可能被操纵或过时。

### 资金时间加权收益

**定义**：时间加权收益剔除现金流时点影响、衡量策略本身，资金加权收益反映投资者实际资金经历。

**机制**：时间加权适合比较管理人，资金加权受投入和赎回时点影响；大额现金流会显著改变资金加权结果。

**例子**：例如基金年化 10%，但投资者在高点买入、低点赎回，资金加权收益可能为负。

**边界**：两种收益不是一回事；只看时间加权会忽略投资者择时，只看资金加权会把投资决策和管理能力混在一起。

### 风险调整

**定义**：风险调整收益把回报与波动、下行、beta 或最大回撤比较，常用夏普、索提诺、信息比率和 Treynor。

**机制**：指标应匹配风险定义和策略；夏普用总波动，索提诺用下行，信息比率用跟踪误差。

**例子**：例如两只基金收益相同，波动更低者夏普更高，风险调整后更优。

**边界**：风险调整不是单一排名；指标依赖样本、频率和尾部，杠杆可提高夏普但增加爆仓风险，高收益也可能来自未计入风险。

### 风格与贡献

**定义**：风格是组合的价值、成长、规模等特征，业绩归因把收益分解为市场、行业、选股、因子和交互效应。

**机制**：归因区分 beta 与 alpha、配置与选择；风格暴露和行业权重决定组合在不同环境的表现。

**例子**：例如组合跑赢基准 3%，归因显示 2% 来自行业超配、1% 来自选股。

**边界**：归因不是精确解释；模型、交叉项和残差会影响，风格暴露可能隐藏，短期业绩也可能由风格 beta 而非技能驱动。

### 运气技能

**定义**：运气是随机或不可重复的结果，技能是可重复的判断、执行和风险管理能力。

**机制**：区分两者需长样本、基准、过程和样本外验证；短期高收益可能来自 beta、风格或运气。

**例子**：例如经理连续两年跑赢，但持仓与热门因子高度重合，可能不是选股技能。

**边界**：业绩不是技能证明；幸存者偏差、回测和短期样本会夸大，运气也会让人过度自信，过程比单次结果更重要。
### 数据与制度核对：绩效评价

把“绩效评价”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“基准”时尤其要写明基期和折算方法。

第三是制度边界。归因分析在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：绩效评价

学习“绩效评价”最容易停在定义。真正要练的是把它和“基准”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“归因分析”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，绩效评价的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，基准的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“绩效评价”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“基准”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：绩效评价

1. 用一句话说明“绩效评价”的分子、分母和单位，再说明它与“基准”不是同一个指标。
2. 给出一个“归因分析”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：基准、资金时间加权收益、风险调整

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 基准 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 资金时间加权收益 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 风险调整 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（INV-M13）

本模块登记了 5 个知识点：基准、资金时间加权收益、风险调整、风格与贡献、运气技能。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 基准（关联主文：INV-021、INV-033、INV-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资金时间加权收益（关联主文：INV-021、INV-033、INV-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 风险调整（关联主文：INV-021、INV-033、INV-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 风格与贡献（关联主文：INV-021、INV-033、INV-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 运气技能（关联主文：INV-021、INV-033、INV-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：业绩归因与基准选择：配置、选择与运气区分（INV-075）、业绩归因：配置、选择与汇率的分离（INV-086）。
- 必需先修：资产配置与风险预算（INV-018）。
- 相关与推荐阅读：选择投资基准（INV-004）、资产配置与风险预算（INV-018）、协方差与相关性（RES-010）、交易执行与滑点（INV-022）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">绩效评价与归因：机制链</title>
    <desc id="fig-batch-chain-desc">绩效评价与归因 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">绩效评价与归因：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用一组假设的股票/债</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">券组合，把 8.7%…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用一组假设的股票/</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债券组合，把 8.7%</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的组合收益与 6.8%</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 的基准收益区分，</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">扣除 0.60%…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：绩效评价</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">回答“结果能否达到目…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：绩效评</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价回答“结果能否达</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">到目标、能否承担了</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相应风险”；归因回</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">答“超额收益来自配…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需要组合与基准的同期</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收益、期初权重、费用…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需要组合与基准的同</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期收益、期初权重、</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">费用、现金流和样本</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">长度。收益频率应一</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">致，权重应为同一时…</text>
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
  <figcaption>图 3：绩效评价与归因的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">绩效评价与归因：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">绩效评价与归因：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基准与组合的风格、币种或期限不匹</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">配； 用毛收益评价净结果，忽略费用</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、税费和滑点； 样本过短或经过筛</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">选，存在幸存者偏差…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：资产配置与风险预算（INV</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-018）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：绩效评价与归因的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">绩效评价与归因：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">绩效评价与归因：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用一组假设的股票/债券组</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">合，把 8.7% 的组合收益与…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基准与组合的风格、币种或</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期限不匹配； 用毛收益评…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：资产配置与风险预算（INV-01</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">8）。</text>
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
  <figcaption>图 5：绩效评价与归因的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **计算。** 组合与基准收益各是多少？
2. **分解。** 配置、选择、交互效应各为多少？
3. **判断。** 能否根据 1.30 个百分点的净超额认定管理能力？
4. 用 100 字说明《绩效评价与归因》里的核心指标，必须写出分母和单位。
5. 把“绩效评价”与“基准”各写成一个可观察变量，并指出二者的时间差。
6. 给“归因分析”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《绩效评价与归因》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《绩效评价与归因》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《绩效评价与归因》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **回源核对。** 回到来源[1]《Global Investment Performance Standards (GIPS)》，找出正文关于“绩效评价”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《绩效评价与归因》中哪一个结论需要重写。
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“绩效评价”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **来源复核（高阶）。** 在《绩效评价与归因》中，核心来源[1]《Global Investment Performance Standards (GIPS)》（CFA Institute）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：资产配置与风险预算（INV-018）。请结合《绩效评价与归因》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** `8.7%` 与 `6.8%`。

**2.** 配置 `0.8`、选择 `0.8`、交互 `0.3` 个百分点，合计 `1.9`。

**3.** 不能；只有一年且 `t≈0.33`，也未考虑风格漂移与多重检验。

**12.** 参考答案：来源[1]为 CFA Institute 的《Global Investment Performance Standards (GIPS)》（https://rpc.cfainstitute.org/gips-standards，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：资产配置与风险预算（INV-018）。结合本文的核心内容：例子：例如中国股票基金以沪深 300 为基准，全球组合用本币或对冲后的全球指数。 作答时还应写出边界或反例：例子：例如中国股票基金以沪深 300 为基准，全球组合用本币或对冲后的全球指数。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[3][4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-021-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] CFA Institute | GIPS 要求以时间加权总收益呈现组合业绩、按 composite 汇总并作出必要披露，目标是公平呈现与充分披露。 |
| [2] OpenStax, Rice University | 该节说明组合收益是各资产收益的加权平均，组合波动率取决于权重、各资产波动率和相关性。 |
| [3] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [4] CFA Institute | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Logistics performance index: Ease of arranging competitively priced shipments (1=low to 5=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Logistics performance index: Competence and quality of logistics services (1=low to 5=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Logistics performance index: Overall (1=low to 5=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Logistics performance index: Ability to track and trace consignments (1=low to 5=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. CFA Institute. “Global Investment Performance Standards (GIPS).” <https://rpc.cfainstitute.org/gips-standards>（访问日期：2026-10-30）
2. Julie Dahlquist and Rainford Knight. “Principles of Finance, 15.2 Risk and Return to Multiple Assets.” OpenStax. <https://openstax.org/books/principles-finance/pages/15-2-risk-and-return-to-multiple-assets>（访问日期：2026-10-30）
3. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
4. CFA Institute. *Research and standards*. CFA Institute. <https://www.cfainstitute.org/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *Logistics performance index: Ease of arranging competitively priced shipments (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.ITRN.XQ>（访问日期：2026-12-19）
8. World Bank. *Logistics performance index: Competence and quality of logistics services (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.LOGS.XQ>（访问日期：2026-12-19）
9. World Bank. *Logistics performance index: Overall (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.OVRL.XQ>（访问日期：2026-12-19）
10. World Bank. *Logistics performance index: Ability to track and trace consignments (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.TRAC.XQ>（访问日期：2026-12-19）
