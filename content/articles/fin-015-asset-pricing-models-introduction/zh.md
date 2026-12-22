---
lang: zh-CN
title: 资产定价模型入门
slug: asset-pricing-models-introduction
summary: 资产定价模型把系统性风险映射为要求回报，再用该回报贴现现金流；CAPM 是最简单的单因子基准。
---

## 定义

资产定价模型（asset pricing model）把资产的系统性风险映射为预期回报，再用该回报贴现未来现金流——这是本文给出的概括。资本资产定价模型（capital asset pricing model, CAPM）只对系统性风险定价，教科书逐字写作 "The CAPM focuses on systematic risk, rather than a stock’s individual risk, because firm-specific risk can be eliminated through diversification."[3]，本文因此把它当作只含一个风险因子的基准，用 β 衡量资产对市场组合的敏感度；该节对 β 的逐字定义是 "The systematic risk of a particular stock is measured by how much the stock moves with the market. The measure of how much a stock moves with the market is known as its beta."[3]。单个资产自身的风险，教科书逐字为 "This uncertainty about what the return will be is referred to as risk."，其最常用的度量是回报的标准差——"The most commonly used measure of volatility of returns in finance is the standard deviation of the returns."[1]。

## 直觉

两个项目都预期一年后产生 108 元，但一个 β=0.8，另一个 β=1.2。无风险利率 4.0%、市场风险溢价 5.0% 时，前者要求 8.0% 的回报，后者要求 10.0%。今天价值分别为 100.00 元和 98.18 元；同样的未来现金流，系统性风险越高，今天的价格越低。

## 正式表达

CAPM：

<div class="formula" role="math" aria-label="资产预期回报等于无风险利率加贝塔乘以市场预期回报减无风险利率">E[R_i] = R_f + β_i × (E[R_m] - R_f)</div>

β：

<div class="formula" role="math" aria-label="贝塔等于资产回报与市场回报的协方差除以市场回报方差">β_i = Cov(R_i, R_m) / Var(R_m)</div>

上式就是教科书给出的 CAPM 方程，该页文本层写作 "Re=Rf + Beta × (Rm - Rf)"（同一公式被该页的数学标记重复排两次，本文只引其中一次）[3]，变量说明逐字为 "where Re is the expected return of the asset, Rf is the risk-free rate of return, and Rm is the expected return of the market."[3]；该页把下标连排成 Re、Rf、Rm，本文用 `E[R_i]`、`R_f`、`E[R_m]` 表示同一组量。其中 `E[R_i]` 是资产预期回报，`R_f` 是无风险利率，`E[R_m]` 是市场组合预期回报，`E[R_m] - R_f` 即市场风险溢价（market risk premium，记作 MRP）。`Cov`／`Var` 这种 β 写法是**本文给出的定义式**：该节只把 β 定义为随市场变动的程度[3]，全文不出现 covariance／variance 字样。回报与利率按本文期限（一年）以百分比计；β 是两个方差项相除的结果，无量纲；现金流与价格以元计。单期定价：

<div class="formula" role="math" aria-label="当前价格等于下一期预期现金流除以一加要求回报">P_0 = E[CF_1] / (1 + E[R_i])</div>

多期估值把各期预期现金流按相应要求回报贴现；期限不同或风险变化时，不应无条件使用同一个折现率。在均衡下，预期回报与要求回报相等。

## 适用条件

下面三条是**本文列出的 CAPM 假设**，不是 15.3 一节的逐字内容——该节全文不出现 assumption／homogeneous／frictionless／mean-variance 字样（已对整页断言）。要在估值报告或论文里引用假设清单，请另找逐字来源：

- 投资者风险厌恶、只关心均值与方差，并在同一单期内决策。
- 投资者对预期回报、方差和协方差有相同预期。
- 可无限借贷无风险资产，市场无摩擦，且市场组合包含全部可交易资产。
- CAPM 只对系统性风险定价[3]；特有风险可通过分散化降低，系统性风险不能靠分散化消除，教科书逐字为 "This systematic risk cannot be eliminated through diversification."[2]。
- β 和预期回报不可直接观测，需用历史数据或模型估计，存在抽样误差和稳定性问题。
- CAPM 是基准模型，不是精确预言；多因子模型加入其他风险因子。

## 例子与计算

以下数字均为教学假设；金额以元计，回报为一年期百分比。设 `R_f = 4.0%`、市场风险溢价 `MRP = 5.0%`、预期一年后现金流 `E[CF_1] = 108 元`。

- `β = 0.8`：`E[R] = 4.0% + 0.8 × 5.0% = 8.0%`；`P_0 = 108 元 / 1.08 = 100.00 元`。
- `β = 1.2`：`E[R] = 4.0% + 1.2 × 5.0% = 10.0%`；`P_0 = 108 元 / 1.10 = 98.18 元`。

若两者市价都是 100.00 元，β=1.2 的资产提供 8.0% 的预期回报（`108 元 / 100.00 元 - 1 = 8.0%`），低于 10.0% 的要求回报，按模型其价值应为 98.18 元；在模型假设下，它相对高估。这个结论依赖 β、MRP 和现金流估计，不能当作确定事实，也不构成投资建议。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-sml-title fig-sml-desc" viewBox="0 0 520 300" width="100%">
    <title id="fig-sml-title">证券市场线：要求回报随贝塔上升</title>
    <desc id="fig-sml-desc">横轴为贝塔，纵轴为要求回报；无风险利率 4.0%，市场风险溢价 5.0%，贝塔 0.8 对应 8.0%，贝塔 1.2 对应 10.0%。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="70" y1="30" x2="70" y2="240"></line>
      <line x1="70" y1="240" x2="490" y2="240"></line>
      <line x1="70" y1="187.5" x2="490" y2="187.5" stroke-dasharray="4 4"></line>
      <line x1="70" y1="135" x2="490" y2="135" stroke-dasharray="4 4"></line>
      <line x1="70" y1="82.5" x2="490" y2="82.5" stroke-dasharray="4 4"></line>
      <line x1="70" y1="30" x2="490" y2="30" stroke-dasharray="4 4"></line>
    </g>
    <line x1="70" y1="170" x2="490" y2="38.75" stroke="var(--accent)" stroke-width="2"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="64" y="255">0</text>
      <text x="204" y="255">0.5</text>
      <text x="344" y="255">1.0</text>
      <text x="490" y="255" text-anchor="middle">1.5</text>
      <text x="56" y="244" text-anchor="end">0%</text>
      <text x="56" y="191.5" text-anchor="end">3%</text>
      <text x="56" y="139" text-anchor="end">6%</text>
      <text x="56" y="86.5" text-anchor="end">9%</text>
      <text x="56" y="34" text-anchor="end">12%</text>
      <text x="510" y="255">β</text>
      <text x="70" y="20">要求回报</text>
    </g>
    <circle cx="294" cy="100" r="4" fill="var(--accent)"></circle>
    <circle cx="406" cy="65" r="4" fill="var(--accent)"></circle>
    <g fill="var(--accent)" font-size="11" font-family="inherit">
      <text x="270" y="92">0.8, 8.0%</text>
      <text x="430" y="62">1.2, 10.0%</text>
    </g>
    <text x="78" y="185" fill="var(--muted)" font-size="11" font-family="inherit">4.0%</text>
  </svg>
  <figcaption>图 1：证券市场线，截距为无风险利率 4.0%，斜率为市场风险溢价 5.0%。数据为教学假设，见表 1。</figcaption>
</figure>

表 1：β 与要求回报（教学假设）

| β | 要求回报 |
| ---: | ---: |
| 0.0 | 4.0% |
| 0.8 | 8.0% |
| 1.0 | 9.0% |
| 1.2 | 10.0% |
| 1.5 | 11.5% |

## 常见误解

- **高 β 一定带来高回报。** 不是。高 β 提高要求回报，而已实现回报仍可能低于预期——教科书逐字为 "However, no investment is a sure thing. The return may not be what the investor was expecting."[1]。
- **CAPM 能给出精确价格。** 不能。它依赖不可观测的预期和市场组合，输入误差会传导到价格。
- **分散化能消除所有风险。** 不能。它降低特有风险，系统性风险仍在[2]。
- **β 是永久不变的常数。** 不是。它随样本期、市场代理和公司杠杆变化。

### 决策单：资产定价、资本资产定价模型、贝塔 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《资产定价模型入门》时先问：现金流发生在哪一天，谁承担哪一段风险，“资产定价”和“资本资产定价模型”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写资产定价：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“高 β 一定带来高回报”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写资本资产定价模型与贝塔的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-015｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-015｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-015｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-015｜如果只能保留一行，就保留贝塔的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-015｜这张单子不是一次性作业。每读到一个新数字，就回到“资产定价”或“贝塔”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-015｜存档时把《资产定价模型入门》的“资产定价”与“贝塔”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-015｜来源怎么用：完整出处见文末来源。这条来自Julie Dahlquist; Rainford Knight，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：β 和市场风险溢价同时变化

文中基准是 R_f = 4.0%、MRP = 5.0%、E[CF_1] = 108 元。β = 1.2 时要求回报 10.0%，现价 108 / 1.10 = 98.18 元；β = 0.8 时要求回报 8.0%，现价 100.00 元。排序很清楚：同样的现金流，高 β 资产价格更低。

把 MRP 从 5.0% 改为 3.0%，β = 1.2 的要求回报变为 4.0% + 1.2 × 3.0% = 7.6%，现价 108 / 1.076 = 100.37 元；β = 0.8 的要求回报为 6.4%，现价 101.50 元。两者都变贵了，但高 β 资产的涨幅更大。若 MRP 升到 7.0%，β = 1.2 的要求回报 12.4%，现价 96.09 元；β = 0.8 的要求回报 9.6%，现价 98.54 元。高 β 资产对 MRP 更敏感。

| MRP | β = 0.8 要求回报 | β = 0.8 价格 | β = 1.2 要求回报 | β = 1.2 价格 |
| ---: | ---: | ---: | ---: | ---: |
| 3.0% | 6.4% | 101.50 | 7.6% | 100.37 |
| 5.0% | 8.0% | 100.00 | 10.0% | 98.18 |
| 7.0% | 9.6% | 98.54 | 12.4% | 96.09 |

边界在于：β 不是永久常数，会随样本窗口、市场代理和公司杠杆变化；MRP 也不是观测值，而是预期。若 β 从 1.2 估成 0.9，要求回报和价格会重排；若用 60 个月窗口估 β，而公司杠杆在窗口内改变，β 会混入财务风险。CAPM 给出的是条件排序，不是精确价格。若输入变化后价格几乎不动，先检查 β 和 MRP 是否被当成常数，而不是宣布模型“很准”。

一个直接的估计窗口检验：用 60 个月和 250 个月分别估 β，若前者 1.2、后者 0.9，仅这一项就会把要求回报从 10.0% 改到 8.0%，现价从 98.18 元改到 100.00 元。差异不是市场变了，而是样本窗口变了；报告应把两个估计都列出，并说明选用哪一个及理由。把两个 β 和两个价格并列，读者才能看到结论的条件性。

## 关联

- 先修：风险溢价（FIN-013）、一价定律与无套利（FIN-014）。
- 应用：资本成本（FIN-016）、分散化与共同风险（INV-017）、相对估值的可比性（INV-010）。
- 另见：收益风险与成本的取舍（INV-002）、债券的权利与现金流（MKT-004）。
- 背景资料：[5] NBER Working Paper 4022，只用于核对概念来源与制度口径，不替代正文数字。
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

资产定价模型不是“算出未来收益”的公式，而是把收益拆成可补偿的风险。CAPM 用 beta 衡量对市场组合的敏感度，证券市场线把预期收益写成无风险利率加 beta 乘风险溢价。它成立需要市场组合可观测、无摩擦、风险可定价等强假设；现实中 beta 估计会随窗口变化，市场组合也难以完整观测。使用模型时，应报告 beta 的估计区间、风险溢价的来源和模型无法解释的残差，而不是把一条直线当成真理。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">资产定价模型入门：机制链</title>
    <desc id="fig-batch-chain-desc">资产定价模型入门 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资产定价模型入门：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资产定价模型把系统性</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">风险映射为要求回报…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资产定价模型把系统</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">性风险映射为要求回</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">报，再用该回报贴现</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流；CAPM</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是最简单的单因子基…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：资产定价模型（a</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">sset pricing…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：资产定价模型</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">（asset pricing</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">model）把资产的系</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">统性风险映射为预期</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回报，再用该回报贴…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">以下数字均为教学假设</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">；金额以元计，回报为…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">以下数字均为教学假</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设；金额以元计，回</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">报为一年期百分比。</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设 R_f = 4.0%、</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">市场风险溢价 MRP…</text>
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
  <figcaption>图 2：资产定价模型入门的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">资产定价模型入门：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资产定价模型入门：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">下面三条是本文列出的 CAPM</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设，不是 15.3 一节的逐字内容—</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">—该节全文不出现 assumption／hom</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ogeneous／frictionless／…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">高 β 一定带来高回报。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：资产定价模型入门的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">资产定价模型入门：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资产定价模型入门：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资产定价模型把系统性风险</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">映射为要求回报，再用该回…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">下面三条是本文列出的</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CAPM 假设，不是 15.3…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">高 β 一定带来高回报。</text>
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
  <figcaption>图 4：资产定价模型入门的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别。** CAPM 中 β=1.0 的资产，其预期回报应等于什么？
2. **计算。** `R_f = 4.0%`、`MRP = 5.0%`、`β = 0.8`，要求回报是多少？若下一期预期现金流为 108 元，今天价值多少？
3. **适用条件。** 用 CAPM 估算某小盘股要求回报时，为什么不能把结果当作精确值？
4. 用本文的框架说明「资产定价」与「资本资产定价模型」之间的因果链，并给出一个可观察指标。
5. 结合《资产定价模型入门》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **图表解读。** 观察图 1“证券市场线：要求回报随贝塔上升”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
7. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“资产定价”。
8. **来源复核（高阶）。** 在《资产定价模型入门》中，核心来源[1]《Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：风险溢价（FIN-013）、一价定律与无套利（FIN-014）。请结合《资产定价模型入门》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《资产定价模型入门》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《资产定价模型入门》的图 1：证券市场线：要求回报随贝塔上升。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 等于市场组合预期回报，即 `R_f + MRP = 9.0%`。

**2.** 要求回报 8.0%；`108 元 / 1.08 = 100.00 元`。

**3.** β 和市场风险溢价均为估计值，样本期、市场代理、流动性和公司变化会带来误差；应做敏感性分析并考虑多因子模型。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset》（https://openstax.org/books/principles-finance-2e/pages/15-1-risk-and-return-to-an-individual-asset，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：风险溢价（FIN-013）、一价定律与无套利（FIN-014）。结合本文的核心内容：资产定价模型（asset pricing model）把资产的系统性风险映射为预期回报，再用该回报贴现未来现金流——这是本文给出的概括。 作答时还应写出边界或反例：下面三条是本文列出的 CAPM 假设，不是 15.3 一节的逐字内容——该节全文不出现 assumption／homogeneous／frictionless／mean-variance 字样（已对整页断言）。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：资产定价模型（asset pricing model）把资产的系统性风险映射为预期回报，再用该回报贴现未来现金流——这是本文给出的概括。 边界或前提：下面三条是本文列出的 CAPM 假设，不是 15.3 一节的逐字内容——该节全文不出现 assumption／homogeneous／frictionless／mean-variance 字样（已对整页断言）。

**11.** 参考答案：图 1「证券市场线：要求回报随贝塔上升」。图注：图 1：证券市场线，截距为无风险利率 4.0%，斜率为市场风险溢价 5.0%。数据为教学假设，见表 1。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-015-01"></div>

<div data-photo="PH-FIN-015-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 单个资产的风险是回报的不确定，逐字为"This uncertainty about what the return will be is referred to as risk."；波动的回报即风险（"In finance, this volatility of returns is considered risk."），其最常用的度量是回报的标准差（"The most commonly used measure of volatility of returns in finance is the standard deviation of the returns."）；已实现回报可能与预期不符（"However, no investment is a sure thing. The return may not be what the investor was expecting."）；企业特有风险（firm-specific risk）在本节单列。本节不讲 CAPM，也不给 β 的协方差／方差形式。 |
| [2] OpenStax | 分散化降低特有风险但无法消除系统性风险，逐字为"This systematic risk cannot be eliminated through diversification."；组合标准差随持股数增加而快速下降，但存在下降不下去的那一部分。本页不出现 homogeneous／frictionless 字样。 |
| [3] OpenStax | CAPM 只对系统性风险定价，逐字为"The CAPM focuses on systematic risk, rather than a stock’s individual risk, because firm-specific risk can be eliminated through diversification."；β 的定义逐字为"The systematic risk of a particular stock is measured by how much the stock moves with the market. The measure of how much a stock moves with the market is known as its beta."；方程在该页文本层写作"Re=Rf + Beta × (Rm - Rf)"（该页的数学标记把同一公式重复排两次，本文只引其中一次），变量说明逐字为"where Re is the expected return of the asset, Rf is the risk-free rate of return, and Rm is the expected return of the market."——该页把下标连排成 Re、Rf、Rm，本文用 `E[R_i]`、`R_f`、`E[R_m]` 表示同一组量。该节不出现 assumption／homogeneous／frictionless／mean-variance／covariance／variance 字样（脚本对整页断言），故既不承载模型假设清单，也不给 β 的协方差／方差形式，也未自称"单因子模型"。 |
| [4] OpenStax | 用于核对本文关于「资产定价」与「资本资产定价模型」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] NBER Working Paper 4022 | 只作背景与制度入口，用于核对本文概念的历史来源或官方口径；正文数字仍以原有来源为准。 |
| [6] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Net capital account (BoP, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Taxes on income, profits and capital gains (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Taxes on income, profits and capital gains (% of revenue)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Taxes on income, profits and capital gains (% of total taxes)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Unemployed-Bottom 40 Percent (%), Female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “15.1 Risk and Return to an Individual Asset.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/15-1-risk-and-return-to-an-individual-asset>（访问日期：2026-10-30）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “15.2 Risk and Return to Multiple Assets.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/15-2-risk-and-return-to-multiple-assets>（访问日期：2026-10-30）
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “15.3 The Capital Asset Pricing Model (CAPM).” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/15-3-the-capital-asset-pricing-model-capm>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Eugene F. Fama and Kenneth R. French. *Common Risk Factors in the Returns on Stocks and Bonds*. NBER Working Paper 4022. <https://www.nber.org/papers/w4022>（访问日期：2026-11-25）
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
7. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
8. World Bank. *Net capital account (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BN.TRF.KOGT.CD>（访问日期：2026-12-19）
9. World Bank. *Taxes on income, profits and capital gains (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.YPKG.CN>（访问日期：2026-12-19）
10. World Bank. *Taxes on income, profits and capital gains (% of revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.YPKG.RV.ZS>（访问日期：2026-12-19）
11. World Bank. *Taxes on income, profits and capital gains (% of total taxes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.YPKG.ZS>（访问日期：2026-12-19）
12. World Bank. *Unemployed-Bottom 40 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Unemp.B40>（访问日期：2026-12-19）
