---
lang: zh-CN
title: 权责发生制
slug: accrual-accounting
summary: 权责发生制在收入赚取和费用发生的期间确认，而不是在现金收付时确认；它提高期间可比性，但依赖估计，利润与现金流仍可能背离。
---

## 定义

权责发生制（accrual accounting）在收入赚取、费用发生的期间确认，而不等到现金收付。它与收付实现制相对；美国公认会计原则（GAAP）与国际财务报告准则（IFRS）下的财务报表要求使用权责发生制[1]。

## 直觉

12 月完成服务但 1 月才收款，经济成果发生在 12 月；12 月发生工资但 1 月才支付，成本也属于 12 月。权责发生制把交易记在“经济实质发生”的期间，使各期利润可比。代价是需要应计、递延和估计。

## 正式表达

收入在商品或服务提供、赚取时确认；费用在发生或与收入配比时确认。[1][2][3]

应计项目：已赚取或已发生但未收付，如应计收入、应付工资。递延项目：已收付但未赚取或未发生，如预收款项、预付费用。调整分录按收入赚取、费用发生的期间重新归集这些收付，使账目符合权责发生制。

## 适用条件

1. 适用准则：这条约束只针对**采用** GAAP 或 IFRS 的主体，该页逐字写 "However, public or private companies using GAAP or IFRS must prepare their financial statements using the rules of accrual accounting."[1]，并逐字给出口径 "Accrual-basis accounting prescribes that revenues and expenses must be recorded in the accounting period in which they were earned or incurred, no matter when cash receipts or payments occur."[1]。不采用该框架的公司并不被同一句话约束：不公开发行股票的公司逐字被允许 "Companies that do not sell stock publicly can use cash-basis instead of accrual-basis accounting for internal management purposes or because they are exempt from such requirements in agreements such as a bank loan."[1]，现金制本身逐字为 "This method is most commonly used by small businesses that deal primarily in cash transactions."[1]。税务侧也不能一概而论：逐字为 "The Internal Revenue Service requires businesses to report using accrual-basis information when preparing tax returns."，而 "companies with inventory must use accrual-based accounting for income tax purposes, though there are exceptions to the general rule"[1]——即美国税务申报以权责发生制信息为主、有存货者必须用应计口径，但一般规则另有例外。
2. 配比：费用应与相关收入在同一期间确认；无法直接配比的费用在发生期间确认。该页逐字写 "Using the accrual method, we match cash inflows and the outflows required to generate them. We call this the matching principle."[1]，并逐字把两大确认原则归因于应计制："the revenue recognition principle and the expense recognition principle (also known as the matching principle)"[1]。
3. 估计（**本文所列**，非该页主张）：坏账、退货、保修、折旧和减值需要估计，估计变化会影响利润。本站取回的 4.1、4.2、4.3 三页正文（剥标签后）均无 bad debt／uncollectible／warranty／depreciation／impairment／materiality／going concern 词面，因此这份清单不挂来源标记。
4. 重要性（**本文所列**）：金额不重要的项目可以简化处理，但不能用来掩盖重大错报。本站取回的 4.1、4.2、4.3 三页正文（剥标签后）均无 bad debt／uncollectible／warranty／depreciation／impairment／materiality／going concern 词面；页面里出现的 material 只属于许可条款中的"材料"义，不构成重要性原则的表述。
5. 持续经营（**本文所列**）：权责发生制假设企业会继续经营，资产按持续经营基础计量。本站取回的 4.1、4.2、4.3 三页正文（剥标签后）均无 bad debt／uncollectible／warranty／depreciation／impairment／materiality／going concern 词面。
6. 现金流仍要单独看：利润确认早于现金时，应收账款和现金流风险上升。

<figure>
  <svg role="img" aria-labelledby="fig-acc-title fig-acc-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-acc-title">同一笔业务在两个期间的利润与现金</title>
    <desc id="fig-acc-desc">两组零基线柱，每元 0.015 像素。十二月：权责发生制净利润七千元（高一百零五像素），现金净流量为零（无高度）。一月：净利润为零，现金净流量七千元（一百零五像素）。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="75" width="52" height="105" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="152" y="178" width="52" height="2" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="250" y="178" width="52" height="2" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="312" y="75" width="52" height="105" fill="var(--gold)" opacity="0.9"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">元（零基线，每 1 元 = 0.015 像素）</text>
      <text x="96" y="71">7,000</text>
      <text x="158" y="172">0</text>
      <text x="256" y="172">0</text>
      <text x="318" y="71">7,000</text>
      <text x="86" y="200">12 月：净利润 / 现金</text>
      <text x="246" y="200">1 月：净利润 / 现金</text>
      <text x="60" y="36">合计两期均为 7,000，差别只在确认期间</text>
    </g>
  </svg>
  <figcaption>图 1：一笔 12 月确认、1 月收款的销售：净利润 7,000 元落在 12 月，现金 7,000 元落在 1 月，两期合计相同（零基线，每元 0.015 像素；零值用 2 像素基线条示意，不代表真实高度）。金额为教学假设，用于说明利润与现金的期间差，不是任何公司的账。</figcaption>
</figure>

## 例子与计算

教学假设（非真实公司，单位：元）：12 月提供服务 10,000 元，款项 1 月收取；12 月发生工资 3,000 元，1 月支付。

| 期间 | 权责发生制收入 | 权责发生制费用 | 净利润 | 现金净流量 |
| --- | ---: | ---: | ---: | ---: |
| 12 月 | 10,000 | 3,000 | 7,000 | 0 |
| 1 月 | 0 | 0 | 0 | 7,000 |
| 合计 | 10,000 | 3,000 | 7,000 | 7,000 |

12 月确认收入 10,000、工资费用 3,000，净利润 7,000；同时确认应收 10,000 和应付工资 3,000。1 月收到现金、支付工资，冲减应收和应付，不再确认收入或费用。两个月的总利润和总现金流相同，但时间分布不同。

## 常见误解

**权责发生制不涉及现金。** 它仍记录现金收付，只是同时记录应计和递延，使收入费用落在正确期间。

**收到现金就确认收入。** 预收款项在义务履行前是负债，不是收入。

**权责发生制的利润总是更真实。** 它依赖估计和判断，可能被用来提前确认收入或推迟确认费用。

**小企业也必须用权责发生制。** 税务和小企业报告可能有收付实现制选择；公开财务报表通常要求权责发生制。

**利润等于现金流。** 应计项目使两者在短期内背离，长期趋势需要一起看。

### 决策单：权责发生制、收入确认、配比原则 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《权责发生制》时先问：现金流发生在哪一天，谁承担哪一段风险，“权责发生制”和“收入确认”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写权责发生制：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“权责发生制不涉及现金”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写收入确认与配比原则的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-020｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-020｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-020｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-020｜如果只能保留一行，就保留配比原则的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-020｜这张单子不是一次性作业。每读到一个新数字，就回到“权责发生制”或“配比原则”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-020｜存档时把《权责发生制》的“权责发生制”与“配比原则”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-020｜来源怎么用：完整出处见文末来源。这条来自Julie Dahlquist; Rainford Knight，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：权责发生制把 7,000 元利润放在 12 月，现金却在 1 月

12 月确认收入 10,000 元、工资费用 3,000 元，净利润 7,000 元，但现金净流量为 0；1 月收到 10,000 元、支付 3,000 元，现金净流量 7,000 元，利润为 0。若客户在 1 月只付 8,000 元、另 2,000 元形成坏账，12 月利润仍是 7,000 元，但 1 月要确认 2,000 元减值，全年利润降到 5,000 元。

反转条件是“收款很可能且金额可可靠估计”：满足确认条件时，12 月确认收入是合理的；如果对价可变、退货权很大，确认时点和金额都要调整。边界在于，权责发生制不是“提前确认收入”的许可证；它要求配比、可实现性和估计可复核，利润与现金流背离本身不是造假，但需要解释。

以上数字均为教学假设，不是公司账目。

应计与现金的差异还要看资产负债表的变化。收入确认后应收增加，利润上升但现金未到；费用计提后应付增加，利润下降但现金未出。把利润、营运资本和现金三条线连起来，才能判断差异是正常时点错位，还是收入质量或费用低估的信号。

## 关联

先修：资产负债权益等式（FIN-017）、利润表（FIN-018）。后续：现金流量表（FIN-019）、盈利质量分析（INV-008）。另见：资本成本（FIN-016）。
- 背景资料：[5] IFRS Foundation，只用于核对概念来源与制度口径，不替代正文数字。
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

权责发生制的价值在于把收入与为它发生的成本放进同一期间，而不是看现金何时收付。收入确认要求商品或服务已交付、金额可可靠计量；配比原则要求把存货成本、折旧和 warranty 费用与收入匹配。应计项目因此是“时间差”的记录：应收账款、预收、应付和递延收入都会改变利润与现金的对应关系。判断应计质量，要看它是否会在未来反转、是否有真实交易支撑。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">权责发生制：机制链</title>
    <desc id="fig-batch-chain-desc">权责发生制 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">权责发生制：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">权责发生制在收入赚取</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">和费用发生的期间确认…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权责发生制在收入赚</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">取和费用发生的期间</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">确认，而不是在现金</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收付时确认；它提高</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期间可比性，但依赖…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：权责发生制（acc</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">rual accounting）在…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：权责发生制（a</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ccrual accountin</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">g）在收入赚取、费</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用发生的期间确认，</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">而不等到现金收付。…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">教学假设（非真实公司</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">，单位：元）：12…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">教学假设（非真实公</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">司，单位：元）：12</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">月提供服务 10,000</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 元，款项 1</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">月收取；12…</text>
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
  <figcaption>图 2：权责发生制的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">权责发生制：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">权责发生制：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">适用准则：这条约束只针对采用</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GAAP 或 IFRS 的主体，该页逐字写</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> &quot;However, public or</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">private companies using…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权责发生制不涉及现金。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：权责发生制的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">权责发生制：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">权责发生制：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权责发生制在收入赚取和费</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用发生的期间确认，而不是…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">适用准则：这条约束只针对</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">采用 GAAP 或 IFRS…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权责发生制不涉及现金。</text>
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
  <figcaption>图 4：权责发生制的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 权责发生制下，收入在什么时候确认？
2. **计算。** 12 月赚取收入 50,000 元，收到 40,000 元；发生费用 30,000 元，支付 25,000 元。权责发生制净利润和现金净流量各是多少？
3. **适用条件。** 公司赊销增长很快但不计提坏账准备，可能高估什么？应补充什么信息？
4. 用本文的框架说明「权责发生制」与「收入确认」之间的因果链，并给出一个可观察指标。
5. 结合《权责发生制》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **反事实演算。** 从《权责发生制》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
7. 结合《权责发生制》：**图表解读。** 观察图 1“图示”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
8. **来源复核（高阶）。** 在《权责发生制》中，核心来源[1]《Principles of Finance 2e, 4.1 Cash versus Accrual Accounting》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：资产负债权益等式（FIN-017）、利润表（FIN-018）。后续：现金流量表（FIN-019）、盈利质量分析（INV-008）。另见：资本成本（FIN-016）。请结合《权责发生制》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《权责发生制》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《权责发生制》的图 1：同一笔业务在两个期间的利润与现金。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 在商品或服务提供、收入赚取的期间确认，不以收款为准。

**2.** 权责发生制净利润 = 50,000 - 30,000 = 20,000；现金净流量 = 40,000 - 25,000 = 15,000。

**3.** 可能高估收入、净利润和应收账款；应评估客户信用、账龄和坏账准备，并结合经营现金流判断回款质量。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 4.1 Cash versus Accrual Accounting》（https://openstax.org/books/principles-finance-2e/pages/4-1-cash-versus-accrual-accounting，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：资产负债权益等式（FIN-017）、利润表（FIN-018）。后续：现金流量表（FIN-019）、盈利质量分析（INV-008）。另见：资本成本（FIN-016）。结合本文的核心内容：权责发生制（accrual accounting）在收入赚取、费用发生的期间确认，而不等到现金收付。 作答时还应写出边界或反例：适用准则：这条约束只针对采用 GAAP 或 IFRS 的主体，该页逐字写 "However, public or private companies using GAAP or IFRS must prepare their financial statements using the rules of accrual accounting."[1]，并逐字给出口径 "Acc… 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：权责发生制（accrual accounting）在收入赚取、费用发生的期间确认，而不等到现金收付。 边界或前提：适用准则：这条约束只针对采用 GAAP 或 IFRS 的主体，该页逐字写 "However, public or private companies using GAAP or IFRS must prepare their financial statements using the rules of accrual accounting."[1]，并逐字给出口径 "Acc…

**11.** 参考答案：图 1「同一笔业务在两个期间的利润与现金」。图注：图 1：一笔 12 月确认、1 月收款的销售：净利润 7,000 元落在 12 月，现金 7,000 元落在 1 月，两期合计相同（零基线，每元 0.015 像素；零值用 2 像素基线条示意，不代表真实高度）。金额为教学假设，用于说明利润与现金的期间差，不是任何公司的账。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-020-01"></div>

<div data-photo="PH-FIN-020-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 本节逐字登记（2026-11-03 curl 200，剥标签正文切片）：适用范围限定句 "However, public or private companies using GAAP or IFRS must prepare their financial statements using the rules of accrual accounting."；应计口径定义 "Accrual-basis accounting prescribes that revenues and expenses must be recorded in the accounting period in which they were earned or incurred, no matter when cash receipts or payments occur."；现金制的常见使用者 "This method is most commonly used by small businesses that deal primarily in cash transactions."；非上市公司可用现金制的逐字表述 "Companies that do not sell stock publicly can use cash-basis instead of accrual-basis accounting for internal management purposes or because they are exempt from such requirements in agreements such as a bank loan."；税务两句 "The Internal Revenue Service requires businesses to report using accrual-basis information when preparing tax returns." 与 "companies with inventory must use accrual-based accounting for income tax purposes, though there are exceptions to the general rule"；配比原则 "Using the accrual method, we match cash inflows and the outflows required to generate them. We call this the matching principle." 与确认原则归属 "the revenue recognition principle and the expense recognition principle (also known as the matching principle)"。因此正文把"GAAP/IFRS 必须权责发生制"收窄为"采用该框架的主体必须"，并保留该页原有的例外与非公开公司可用现金制内部报告这一层。同时按词面实测：该页与 4.2、4.3 三页均无 bad debt／uncollectible／warranty／depreciation／impairment／materiality／going concern，故估计清单、重要性与持续经营三条改为本文所列，不挂来源标记（page 中出现的 material 属许可条款"材料"义）。 |
| [2] OpenStax | 利润表要素为收入、费用、利得和损失；收入减费用等于净利润或净亏损；权责发生制反映交易影响的时间，而不是现金流发生的时间。 |
| [3] OpenStax | 收入在赚取的期间确认；费用是为提供商品或服务而发生的成本，会减少企业价值。 |
| [4] OpenStax | 用于核对本文关于「权责发生制」与「收入确认」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] IFRS Foundation | 只作背景与制度入口，用于核对本文概念的历史来源或官方口径；正文数字仍以原有来源为准。 |
| [6] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Grants and other revenue (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Grants and other revenue (% of revenue)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Social contributions (% of revenue)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Revenue, excluding grants (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “4.1 Cash versus Accrual Accounting.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/4-1-cash-versus-accrual-accounting>（访问日期：2026-11-03）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “4.2 Economic Basis for Accrual Accounting.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/4-2-economic-basis-for-accrual-accounting>（访问日期：2026-11-03）
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “4.3 How Does a Company Recognize a Sale and an Expense?” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/4-3-how-does-a-company-recognize-a-sale-and-an-expense>（访问日期：2026-11-03）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. IFRS Foundation. *IAS 1: Presentation of Financial Statements*. IFRS Foundation. <https://www.ifrs.org/issued-standards/list-of-standards/ias-1-presentation-of-financial-statements/>（访问日期：2026-11-25）
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
7. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
8. World Bank. *Grants and other revenue (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.REV.GOTR.CN>（访问日期：2026-12-19）
9. World Bank. *Grants and other revenue (% of revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.REV.GOTR.ZS>（访问日期：2026-12-19）
10. World Bank. *Social contributions (% of revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.REV.SOCL.ZS>（访问日期：2026-12-19）
11. World Bank. *Revenue, excluding grants (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.REV.XGRT.CN>（访问日期：2026-12-19）
