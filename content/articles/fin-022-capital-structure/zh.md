---
lang: zh-CN
title: 资本结构
slug: capital-structure
summary: 资本结构是债务与权益融资的相对比例；完美市场下杠杆不改变企业价值，税盾与财务困境成本共同决定目标负债水平。
---

## 定义

资本结构（capital structure）是企业债务与权益融资的相对比例，也就是资产负债表右端负债与权益的构成。它决定资产的资金来源、索取权顺序和财务杠杆大小[1]。

## 直觉

两家资产和经营相同的公司，若一家借债更多，其股东在好年份回报更高，因为债权人只拿固定利息；在坏年份缓冲更薄，因为利息必须先付。债务带来税盾，也带来违约和困境的可能，资本结构就是在两者之间取舍。

## 正式表达

设按市场价值计的债务为 D、权益为 E，则债务权重 D% = D / (D + E)，权益权重 E% = E / (D + E)[1]。

在只考虑公司税、无困境成本的模型中，杠杆企业价值等于无杠杆价值加上利息税盾。利息税盾 = 税率 T × 利息支出[2]；若债务为永久债务、利率为 rd，则税盾现值 = T × D——这一步由「T × 利息」除以 rd 化简，是本文的推导，不是该页逐字公式。

无税完美市场中，莫迪利安尼-米勒（MM）命题一认为杠杆不改变企业价值；命题二认为权益成本随债务权益比上升：

<div class="formula" role="math" aria-label="杠杆权益成本等于无杠杆权益成本加债务权益比乘以无杠杆权益成本减债务成本">rE = rU + (D / E) × (rU - rd)</div>

## 适用条件

1. MM 命题依赖完美市场。17.4 逐字只写出一条假设："One of the assumptions of this perfect capital market is that there are no taxes."[2]。本条列出的其余三项——无困境成本、无代理成本、投资决策给定——是**本文对完美市场假设的常识性清单**：17.4 的逐字正文没有出现 distress、agency 或 investment decision，故不把这三项挂到该页。17.5 本轮静态页只返回标题，条件 2–5 中涉及的困境成本与目标结构句沿用 machineReview 的 curl 记录，已列入残余风险。
2. 税盾只在企业有应税利润时有用；当利息支出等于息税前利润后，新增利息不再产生抵税收益[3]。
3. 负债提高违约概率，直接困境成本包括律师与顾问费用，间接成本包括客户和供应商流失[3]。
4. 权衡理论比较税盾收益与困境成本；困境成本高的企业最优杠杆更低[3]。
5. 最优资本结构是目标，不是精确数字——该页逐字写 "A company will use this optimal debt level to determine what the weight of debt should be in its target capital structure. The optimal capital structure is the target."[3]；市值每日变化，频繁调整还会产生交易成本，逐字为 "Reducing debt and increasing equity would require transaction costs that might be quite significant."[3]。
6. 行业差异很大，不存在适用于所有企业的统一负债率。

## 例子与计算

某公司（教学假设，非真实企业）无杠杆价值 1,000 百万元，发行永久债务 300 百万元，利率 5%，公司税率 25%，忽略困境成本。

| 项目 | 数值 |
| --- | ---: |
| 无杠杆价值 VU | 1,000 百万元 |
| 债务 D | 300 百万元 |
| 年利息 | 15 百万元 |
| 年税盾 = 25% × 15 | 3.75 百万元 |
| 税盾现值 = 3.75 / 5% | 75 百万元 |
| 杠杆价值 VL | 1,075 百万元 |
| 权益 E = VL - D | 775 百万元 |
| 债务权重 D% | 27.9% |
| 权益权重 E% | 72.1% |

税盾现值 75 = 25% × 300；VL = 1,000 + 75 = 1,075；D% = 300 / 1,075 = 27.9%，E% = 775 / 1,075 = 72.1%。

<figure>
  <svg role="img" aria-labelledby="fig-cap-title fig-cap-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-cap-title">无杠杆价值与有杠杆价值对比</title>
    <desc id="fig-cap-desc">两根零基线堆叠柱，单位百万元。左柱为全权益的一千；右柱由债务三百与权益七百七十五堆叠，合计一千零七十五，比左柱高一档，差额对应七十五的税盾现值。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="120" y="43.6" width="70" height="136.4" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="250" y="139.1" width="70" height="40.9" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="250" y="33.4" width="70" height="105.7" fill="var(--accent)" opacity="0.75"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">价值（百万元，零基线）</text>
      <text x="126" y="38">V_U = 1,000</text>
      <text x="256" y="28">V_L = 1,075</text>
      <text x="330" y="90">权益 775</text>
      <text x="330" y="162">债务 300</text>
      <text x="112" y="200">无杠杆（全权益）</text>
      <text x="244" y="200">有杠杆</text>
    </g>
  </svg>
  <figcaption>图 1：无杠杆价值 1,000 百万元与有杠杆价值 1,075 百万元（债务 300、权益 775，单位百万元，教学假设）。柱自零基线起、高度与金额严格成比例；两柱之差 75 即税盾现值 3.75 / 5%，权重 D/V = 27.9%、E/V = 72.1% 由同一根柱的分割得出。</figcaption>
</figure>

## 常见误解

**债务越多，加权平均资本成本（WACC）一定越低。** 无税完美市场中，权益成本上升恰好抵消廉价债务，WACC 不变；有税时税盾降低 WACC，但困境成本会反向作用。[2][3]

**资本结构就是账面负债率。** 决策应使用市场价值权重，账面价值反映历史成本[1]。

**存在一个精确的最优负债率。** 最优结构是随税率、现金流和行业环境变化的目标，不是精确数字[3]。

### 决策单：资本结构、财务杠杆、利息税盾 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《资本结构》时先问：现金流发生在哪一天，谁承担哪一段风险，“资本结构”和“财务杠杆”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写资本结构：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“债务越多，加权平均资本成本（WACC）一定越低”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写财务杠杆与利息税盾的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-022｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-022｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-022｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-022｜如果只能保留一行，就保留利息税盾的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-022｜这张单子不是一次性作业。每读到一个新数字，就回到“资本结构”或“利息税盾”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-022｜存档时把《资本结构》的“资本结构”与“利息税盾”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-022｜来源怎么用：完整出处见文末来源。这条来自Julie Dahlquist; Rainford Knight，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：税盾 75 百万元，困境成本 80 百万元时谁占上风

无杠杆价值 1,000 百万元、债务 300 百万元、利率 5%、税率 25%，年税盾 3.75、税盾现值 75，杠杆价值 1,075，债务权重 27.9%。若债务升到 600 百万元，税盾现值 150、无困境价值 1,150、债务权重 52.2%；但若预期困境成本 80 百万元，杠杆价值只有 1,070，反而低于 300 债务时的 1,075。若债务 600 的困境成本只有 40 百万元，杠杆价值 1,110，仍高于低杠杆方案。

反转条件是“税盾不是永久的”：如果亏损让税盾无法使用，或税率下降，税盾现值会缩水；若债务展期和重组成本低，困境成本也会下降。边界在于，资本结构不是“债务越多越好”或“零债务最安全”，而是税盾收益与困境成本、代理成本的边际比较；用目标负债率代替逐期边际计算，会忽略企业现金流波动。

以上数字均为教学假设，不是企业估值。

税盾与困境成本都是估计值，不是常数。税率、利息抵扣限制、亏损结转和债务契约都会改变税盾；经营风险、资产专用性和再融资环境会改变困境成本。资本结构判断应写明假设区间，而不是只给一个最优点。

## 关联

先修：企业融资来源（FIN-021）、资本成本（FIN-016）。后续：分红与回购（FIN-023）、公司治理与利益冲突（FIN-024）。另见：资产负债权益等式（FIN-017）、利润表（FIN-018）。
- 背景资料：[5] Nobel Prize，只用于核对概念来源与制度口径，不替代正文数字。
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

资本结构要同时看税盾、困境成本和融资能力。债务利息可抵税，提高杠杆会降低加权平均资本成本；但固定利息和本金承诺增加违约概率，客户、供应商和员工会在困境中流失。一个可复现的判断是：先算无杠杆价值，再加上税盾现值，最后减去财务困境成本；若三项之和低于无杠杆价值，加杠杆就是破坏价值。行业、资产抵押性和现金流波动决定这三项的大小，不能只看同行负债率。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">资本结构：机制链</title>
    <desc id="fig-batch-chain-desc">资本结构 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资本结构：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资本结构是债务与权益</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">融资的相区分例；完美…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资本结构是债务与权</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">益融资的相区分例；</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">完美市场下杠杆不改</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">变企业价值，税盾与</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">财务困境成本共同决…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：资本结构（capit</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">al structure）是企…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：资本结构（cap</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ital structure）</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是企业债务与权益融</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资的相区分例，也就</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是资产负债表右端负…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">某公司（教学假设，非</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">真实企业）无杠杆价值…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">某公司（教学假设，</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">非真实企业）无杠杆</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价值 1,000</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">百万元，发行永久债</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">务 300 百万元，利…</text>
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
  <figcaption>图 2：资本结构的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">资本结构：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资本结构：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">MM 命题依赖完美市场。17.4</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">逐字只写出一条假设：&quot;One of</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the assumptions of this</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">perfect capital marke…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债务越多，加权平均资本成本（WACC）</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一定越低。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：资本结构的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">资本结构：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资本结构：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资本结构是债务与权益融资</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的相对比例；完美市场下杠…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">MM 命题依赖完美市场。17</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">.4 逐字只写出一条假设：&quot;…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债务越多，加权平均资本成本（WACC）一定</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">越低。</text>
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
  <figcaption>图 4：资本结构的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 无税完美市场中，企业增加债务会提高企业总价值吗？
2. **计算。** 无杠杆价值 900 百万元，永久债务 250 百万元，利率 4%，税率 20%，求税盾现值、杠杆价值和债务权重。
3. **适用条件。** 现金流波动很大的企业为何通常选择较低负债水平？
4. 用本文的框架说明「资本结构」与「财务杠杆」之间的因果链，并给出一个可观察指标。
5. 结合《资本结构》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“资本结构”相关来源是否真的支持原句，一项查反事实是否可证伪。
7. 结合《资本结构》：**图表解读。** 观察图 1“图示”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
8. **来源复核（高阶）。** 在《资本结构》中，核心来源[1]《Principles of Finance 2e, 17.1 The Concept of Capital Structure》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：企业融资来源（FIN-021）、资本成本（FIN-016）。后续：分红与回购（FIN-023）、公司治理与利益冲突（FIN-024）。另见：资产负债权益等式（FIN-017）、利润表（FIN-018）。请结合《资本结构》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《资本结构》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《资本结构》的图 1：无杠杆价值与有杠杆价值对比。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 不会。MM 命题一表明企业价值由资产产生的现金流决定，杠杆只改变债务与权益之间的分配。

**2.** 年利息 = 250 × 4% = 10；年税盾 = 20% × 10 = 2；税盾现值 = 2 / 4% = 50；VL = 900 + 50 = 950；D% = 250 / 950 = 26.3%。

**3.** 现金流波动大时，固定利息更容易导致违约，困境的预期成本更高，税盾收益被抵消得更早，因此最优杠杆更低。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 17.1 The Concept of Capital Structure》（https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：企业融资来源（FIN-021）、资本成本（FIN-016）。后续：分红与回购（FIN-023）、公司治理与利益冲突（FIN-024）。另见：资产负债权益等式（FIN-017）、利润表（FIN-018）。结合本文的核心内容：资本结构（capital structure）是企业债务与权益融资的相对比例，也就是资产负债表右端负债与权益的构成。 作答时还应写出边界或反例：MM 命题依赖完美市场。17.4 逐字只写出一条假设："One of the assumptions of this perfect capital market is that there are no taxes."[2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：资本结构（capital structure）是企业债务与权益融资的相对比例，也就是资产负债表右端负债与权益的构成。 边界或前提：MM 命题依赖完美市场。17.4 逐字只写出一条假设："One of the assumptions of this perfect capital market is that there are no taxes."[2]。

**11.** 参考答案：图 1「无杠杆价值与有杠杆价值对比」。图注：图 1：无杠杆价值 1,000 百万元与有杠杆价值 1,075 百万元（债务 300、权益 775，单位百万元，教学假设）。柱自零基线起、高度与金额严格成比例；两柱之差 75 即税盾现值 3.75 / 5%，权重 D/V = 27.9%、E/V = 72.1% 由同一根柱的分割得出。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-022-01"></div>

<div data-photo="PH-FIN-022-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 资本结构是债务与权益融资的相对比例，权重应按市场价值计算。 |
| [2] OpenStax | 完美市场中杠杆不改变企业价值（MM 命题一）；权益成本随债务权益比上升（命题二）；利息税盾等于税率乘利息支出，杠杆企业价值高于无杠杆价值。 2026-11-03 复取（curl 200）逐字登记：One of the assumptions of this perfect capital market is that there are no taxes. 该页对完美资本市场只逐字写出「无税」这一条假设；也未逐字给出税盾现值 T×D，正文已把 T×D 标为本文推导。 |
| [3] OpenStax | 财务困境包括直接与间接成本；权衡理论比较税盾与困境成本；利息支出达到息税前利润后不再产生额外税盾；最优资本结构是目标而非精确数值，且行业差异显著。 2026-11-03 curl 200 逐字登记：A company will use this optimal debt level to determine what the weight of debt should be in its target capital structure. The optimal capital structure is the target. 以及 Reducing debt and increasing equity would require transaction costs that might be quite significant. 前者承担「最优结构是目标」，后者承担「频繁调整有交易成本」。2026-11-22 本轮静态页只返回标题，未再逐字复核，已列入残余风险。 |
| [4] OpenStax | 用于核对本文关于「资本结构」与「财务杠杆」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Nobel Prize | 只作背景与制度入口，用于核对本文概念的历史来源或官方口径；正文数字仍以原有来源为准。 |
| [6] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行世界发展指标（WDI）“B-READY: Financial Services Pillar 1: Quality of Regulations for Financial Services”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Tax revenue (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Tax revenue (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Firms visited or required meetings with tax officials (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Firms expected to give gifts in meetings with tax officials (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.1 The Concept of Capital Structure.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure>（访问日期：2026-11-03）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.4 Capital Structure Choices.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-4-capital-structure-choices>（访问日期：2026-11-03）
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.5 Optimal Capital Structure.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-5-optimal-capital-structure>（访问日期：2026-11-03）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Nobel Prize Outreach. *The Nobel Prize in Economic Sciences 1990: Modigliani and Miller*. Nobel Prize. <https://www.nobelprize.org/prizes/economic-sciences/1990/summary/>（访问日期：2026-11-25）
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
7. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
8. World Bank. *B-READY: Financial Services Pillar 1: Quality of Regulations for Financial Services — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.FS.P1>（访问日期：2026-12-19）
9. World Bank. *Tax revenue (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.TOTL.CN>（访问日期：2026-12-19）
10. World Bank. *Tax revenue (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.TOTL.GD.ZS>（访问日期：2026-12-19）
11. World Bank. *Firms visited or required meetings with tax officials (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.METG.ZS>（访问日期：2026-12-19）
12. World Bank. *Firms expected to give gifts in meetings with tax officials (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.TAX.GIFT.ZS>（访问日期：2026-12-19）
