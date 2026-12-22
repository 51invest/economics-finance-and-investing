---
lang: zh-CN
title: 选择投资基准
slug: choosing-an-investment-benchmark
summary: 先按目标与可投资范围选参照系，再统一收益、费用与频率口径；示例数字均为假设，市场指数本身不能直接投资。
---

## 问题与输出

基准回答两个问题：组合承担的风险是否与计划一致，结果相对于什么算好。输入是投资目标与约束、组合持仓、候选指数的编制方法；输出是一份基准说明，写清覆盖市场、编制规则、权重方式、再平衡频率、计价比口径和变更规则。它是一把事先定好的尺子，不是涨跌结论。

## 输入与数据要求

- 投资目标、期限、流动性要求与风险承受能力（见 INV-001）；
- 组合持仓、权重、币种与估值时点；
- 候选指数的编制方法文件及其版本日期；
- 收益口径：价格指数或含股息的总收益指数；
- 费用与费率，以及跟踪产品的跟踪差；
- 比较频率与样本区间，至少覆盖一个再平衡周期；
- 数据来源、许可和取数日期。

## 假设

示例假设：同币种、同一自然年；组合年费率 0.60%，从毛收益中扣除；基准代理为费率 0.20%、跟踪差 -0.15% 的指数基金；不计税费；示例收益均为价格口径，不计现金股息；收益为教学假设。

## 步骤

1. **先写目标，再选基准。** 基准应覆盖组合实际暴露的市场与风险，而不是过去上涨最多的指数。
2. **读编制方法。** 记录样本空间、纳入条件、权重方式、权重上限和再平衡频率。
3. **找可投资代理。** 指数不可直接投资（见 MKT-005），只能用基金或衍生品跟踪，须计入费用与跟踪差。
4. **统一口径。** 币种、期间、频率、价格或总收益、费前或费后必须一致。
5. **计算相对差。** `excess = (1 + r_p) / (1 + r_b) - 1`，并记录月度相对收益的标准差作为跟踪误差。
6. **事前写下更换基准的条件。** 业绩落后本身不构成理由。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-004-chain-title fig-inv-004-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-004-chain-title">INV-004：三段判断链</title>
    <desc id="fig-inv-004-chain-desc">写目标：期限、风险与可投范围；统一口径：币种、费用、频率；定更换：事前写清更换条件</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">写目标</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">期限、风险与可投范围</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">统一口径</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">币种、费用、频率</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">定更换</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">事前写清更换条件</text>
  </svg>
  <figcaption>图 1：INV-004的三段判断链——写目标 → 统一口径 → 定更换。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 示例

假设组合毛收益 8.2%，净收益 `8.2%-0.60% = 7.6%`；基准指数价格收益 7.5%；代理基金净收益 `7.5%-0.20%-0.15% = 7.15%`。

- 与代理基金比：`1.076 / 1.0715 - 1 = 0.42%`；
- 直接与指数比：`1.076 / 1.075 - 1 = 0.09%`。

两种口径相差约 0.33 个百分点。若漏记 0.30 个百分点的交易成本，7.6% 会被高估为 7.9%，与代理基金比的结果变成 `1.079 / 1.0715 - 1 = 0.70%`。口径比数字重要（本文判断）。

## 结果解读

基准是尺子，换尺子会改结论。指数与投资基准的基础定义见 MKT-005；SEC 指出，You cannot invest directly in a market index, but because index funds track a market index they provide an indirect investment option. 且指数基金 "An index fund may underperform its index because of fees and expenses, trading costs, and tracking error." [1]。 编制方法决定暴露（本文判断）：Nasdaq-100 按 "is designed to measure the performance of 100 of the largest Nasdaq-listed non-financial companies. The Index employs a modified market capitalization weighting scheme." 编制，12 月年度重构（含再平衡）、3、6、9 月再平衡；集中度分两层——公司层面在 "If any company's initial weight exceeds 24%" 后把单一公司权重压到不超过 20%，并把超过 4.5% 的公司合计权重在达到 48% 时压到 40%；证券层面则先 15%→14%，再在五大证券合计 "40% or greater" 时降到 38.5% [2]。 FTSE Russell 的 Russell 美国指数按市值段与风格模块化编制，子指数归入 Russell 3000，可作业绩基准，并自 2026 年起改为半年度重构 [3]。比较前先确认成分、权重与再平衡规则一致。

## 失败条件

- 基准与组合不匹配，例如小盘组合对标大盘指数；
- 用价格指数对比含股息的组合，或反过来；
- 用费前指数对比费后组合，漏掉交易成本与税费；
- 业绩落后后更换基准，或只展示最好的那个基准；
- 样本期短于一个再平衡周期，或频率混用；
- 忽略编制变更，例如 Russell 美国指数 2026 年改为半年度重构；
- 把跟踪误差解释为选股能力。

## 验证

1. 换一个口径相近的基准重算，看结论是否稳定。
2. 用总收益口径重算，检查股息影响。
3. 检查样本是否覆盖至少一次重构和一次再平衡。
4. 请第二人按同一数据复算。

## 复现

基准说明表至少记录：基准名称与版本日期、编制机构、样本空间、权重方式与上限、再平衡日期、收益口径、代理产品与费率、跟踪差、比较频率、更换条件。相对差与跟踪误差按上式计算；缺失月份剔除并记录，不做填充。

### 决策单：投资基准、指数编制方法、跟踪误差 怎么放进同一张表

这张组合单先写约束，不写观点。读《选择投资基准》时先问：组合的负债、期限、税基和可交易范围是什么？“投资基准”和“指数编制方法”在哪个账户、哪一段期限里比较？这是方法文，先把输入、步骤和失败条件写全。

先写投资基准的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写指数编制方法与跟踪误差的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-004｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-004｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，投资基准的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-004｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-004｜如果只能保留一行，就保留跟踪误差的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-004｜这张单子不是一次性作业。每读到一个新数字，就回到“投资基准”或“跟踪误差”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-004｜存档时把《选择投资基准》的“投资基准”与“跟踪误差”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-004｜来源怎么用：完整出处见文末来源。这条来自U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 边界算例：60/40 组合与 50/50 基准，跟踪差异不等于能力

设组合股票 60%、债券 40%，基准股票 50%、债券 50%；股票涨 20%、债券跌 5%，组合收益 0.6×20%+0.4×(-5%)=10%，基准 0.5×20%+0.5×(-5%)=7.5%，组合领先 2.5 个百分点。若把基准换成 60/40，基准收益 10%，组合与基准打平；若基金费 0.5%、基准费 0.1%，净收益差再缩 0.4 个百分点。

反转条件是“基准不可投资或编制规则不同”：若基准含不可持有的资产、税收口径不同，跟踪差异不能直接归因于管理能力。边界在于，基准先定义风险预算，再定义好坏；用涨得多的指数替换原基准，会把选择基准变成事后叙事。

以上数字均为教学假设，不是组合业绩。

基准比较还要看货币、税费和再平衡规则。本币基准与外币基准的收益差可能来自汇率，税前与税后收益差可能来自税率；若组合和基准的再平衡频率不同，风险暴露也会不同。先把这些口径对齐，再判断主动管理是否创造价值。

## 关联

- 必需先修：收益风险与成本的取舍（INV-002）。
- 相关与推荐阅读：写一份投资目标与约束（INV-001）、实际收益与购买力（INV-003）、频率与时间对齐（RES-003）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

选择投资基准，本质是选择“和谁比、比什么、多久比”。宽基指数适合衡量市场 beta，风格指数适合衡量风格暴露，自定义基准适合多资产组合。基准的编制方法、再平衡频率、税收处理和费用都会影响比较结果；用价格指数比较总收益组合，会高估主动管理。基准还应可投资、可复制，否则相对收益没有经济意义。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">选择投资基准：机制链</title>
    <desc id="fig-batch-chain-desc">选择投资基准 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">选择投资基准：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">先按目标与可投资范围</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">选参照系，再统一收益…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先按目标与可投资范</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">围选参照系，再统一</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收益、费用与频率口</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">径；示例数字均为假</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设，市场指数本身不…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：基准回答</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">两个问题：组合承担的…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：基准回</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">答两个问题：组合承</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">担的风险能否与计划</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一致，结果相对于什</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">么算好。输入是投资…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">投资目标、期限、流动</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">性要求与风险承受能力…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资目标、期限、流</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">动性要求与风险承受</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能力（见 INV-001）</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">； 组合持仓、权重</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、币种与估值时点…</text>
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
  <figcaption>图 2：选择投资基准的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">选择投资基准：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">选择投资基准：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基准与组合不匹配，例如小盘组合对</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">标大盘指数； 用价格指数对比含股</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">息的组合，或反过来；</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用费前指数对比费后组合，漏掉交易…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：收益风险与成本的取舍（I</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NV-002）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：选择投资基准的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">选择投资基准：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">选择投资基准：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先按目标与可投资范围选参</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">照系，再统一收益、费用与…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基准与组合不匹配，例如小</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">盘组合对标大盘指数…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：收益风险与成本的取舍（INV-0</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">02）。</text>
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
  <figcaption>图 4：选择投资基准的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **口径差。** 组合净收益 6.4%；指数总收益 6.0%；代理基金费率 0.25%、跟踪差 -0.05%。相对差是多少？
2. **不可直接投资。** 为什么不能把组合收益直接和指数点位涨幅比较？
3. **换尺子。** 什么情况下应该更换基准？
4. 用本文的框架说明「投资基准」与「指数编制方法」之间的因果链，并给出一个可观察指标。
5. 结合《选择投资基准》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **概念迁移。** 把《选择投资基准》中“投资基准”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
7. **证据分级。** 从《选择投资基准》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
8. **来源复核（高阶）。** 在《选择投资基准》中，核心来源[1]《Investor Bulletin: Index Funds》（Investor.gov (U.S. Securities and Excha…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：收益风险与成本的取舍（INV-002）。请结合《选择投资基准》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《选择投资基准》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《选择投资基准》的图 1：INV-004：三段判断链。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 代理净收益 `6.0%-0.25%-0.05% = 5.70%`；相对差 `1.064 / 1.057 - 1 = 0.66%`。若直接与指数比则为 `1.064 / 1.06 - 1 = 0.38%`。

**2.** 指数不可直接投资；基金有费用与跟踪差，组合还有交易成本和税费。

**3.** 目标、约束或可投资范围发生实质变化，且条件事先写在基准说明里。短期落后不构成理由。

**8.** 参考答案：来源[1]为 Investor.gov (U.S. Securities and Exchange Commission) 的《Investor Bulletin: Index Funds》（https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-26，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：收益风险与成本的取舍（INV-002）。结合本文的核心内容：先按目标与可投资范围选参照系，再统一收益、费用与频率口径；示例数字均为假设，市场指数本身不能直接投资。 作答时还应写出边界或反例：设组合股票 60%、债券 40%，基准股票 50%、债券 50%；股票涨 20%、债券跌 5%，组合收益 0.6×20%+0.4×(-5%)=10%，基准 0.5×20%+0.5×(-5%)=7.5%，组合领先 2.5 个百分点。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：先按目标与可投资范围选参照系，再统一收益、费用与频率口径；示例数字均为假设，市场指数本身不能直接投资。 边界或前提：设组合股票 60%、债券 40%，基准股票 50%、债券 50%；股票涨 20%、债券跌 5%，组合收益 0.6×20%+0.4×(-5%)=10%，基准 0.5×20%+0.5×(-5%)=7.5%，组合领先 2.5 个百分点。

**11.** 参考答案：图 1「INV-004：三段判断链」。图注：图 1：INV-004的三段判断链——写目标 → 统一口径 → 定更换。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。

</details>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Investor.gov (U.S. Securities and Exchange Commission) | 逐字：A market index measures the performance of a “basket” of securities (like stocks or bonds)…（原文把 basket 加了引号）与 You cannot invest directly in a market index, but because index funds track a market index they provide an indirect investment option. 加权方式两句：In a market-cap-weighted index, securities with a higher market capitalization value account for a greater share of the overall value of the index. 与 Some market indexes, such as the Dow Jones Industrial Average, are “price-weighted.” 落后原因一句：An index fund may underperform its index because of fees and expenses, trading costs, and tracking error.。注意页面用词是 trading costs（交易成本），不是 transaction costs。 |
| [2] Nasdaq, Inc. | 逐字（NDX 方法文件）：指数定义 "is designed to measure the performance of 100 of the largest Nasdaq-listed non-financial companies. The Index employs a modified market capitalization weighting scheme."；年度事件 "An Annual Reconstitution & Rebalance is conducted in December"，季度 "A Rebalance is conducted in March, June, and September."。集中度分两层，不可混写：公司层面（Company-Level Weighting Constraints）"If any company's initial weight exceeds 24%" 后 "Stage 1: The weights are adjusted such that no company's weight exceeds 20%."，其 Stage 2 针对权重超过 4.5% 的公司合计达到 48% 时压到 40%；证券层面（Security-Level Weighting Constraints）"Stage 1: If any security's initial weight exceeds 15%, then the weights are adjusted such that no security's weight exceeds 14%." 且 "If their sum is 40% or greater, then that group of securities will have its aggregate weight adjusted down to 38.5%."，并把五大之外证券的权重上限压到 4.4% 或第五大权重中的较小者。 |
| [3] FTSE Russell (LSEG) | Russell 美国指数按市值段与投资风格模块化编制，全部子指数归入 Russell 3000，并可用作业绩基准；FTSE Russell 已宣布自 2026 年起把重构由年度改为半年度。 |
| [4] OpenStax | 用于核对本文关于「投资基准」与「指数编制方法」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Energy imports, net (% of energy use)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, DFID to Sierra Leone (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, Belgium to Vietnam (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, Denmark to Zambia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, Sida to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-004-01"></div>

## 来源

1. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. “Investor Bulletin: Index Funds.” Investor.gov. <https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-26>（访问日期：2026-10-30）
2. Nasdaq, Inc. “Nasdaq-100 Index Methodology (NDX).” <https://indexes.nasdaq.com/docs/Methodology_NDX.pdf>（访问日期：2026-10-30）
3. FTSE Russell. “Russell US Indexes.” （来源条款要求事先书面许可才可外链，故此处不设超链接；URL 记录在来源元数据中）（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *Energy imports, net (% of energy use) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.IMP.CONS.ZS>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, DFID to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_SLE.TOTA.AID.DFID>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, Belgium to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_VNM.TOTA.AID.BEL>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, Denmark to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_ZMB.TOTA.AID.DNK>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, Sida to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_AFG.TOTA.AID.SIDA>（访问日期：2026-12-19）
