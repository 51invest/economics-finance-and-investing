---
lang: zh-CN
title: 投资与资本形成
slug: investment-and-capital-formation
summary: >-
  资本形成指按总投资口径对生产性资产的获得减处置，包括固定资本形成、存货和贵重物品；只有净资本形成才等于资本存量的净增加。国民核算中的投资按固定投资、存货变动与贵重物品净获得计，净投资还要扣除折旧，因此总投资为正不代表资本存量一定增加。
---

## 定义

**资本形成**（capital formation）指按总投资口径对生产性资产的获得减处置，包括固定资本形成、存货和贵重物品[2]；其中物质资本包括厂房、设备、道路等基础设施——OpenStax 教科书把物质资本逐字写为 "The category of physical capital includes the plant and equipment that firms use as well as things like roads (also called infrastructure)."[1]。扣除折旧后的净资本形成才等于资本存量的净增加。国民核算把**投资**（gross capital formation）定义为固定投资、存货变动与贵重物品净获得之和[2]；**折旧**（depreciation）是资本在使用中损耗的价值，**净投资**等于总投资减去折旧 [3]。按这一生产性资产定义，购买股票、债券等金融资产不形成新资本，不计入这里的投资 [2]。

## 直觉

企业花 100 万元买一台设备，预计使用 10 年。若按直线法每年折旧 10 万元，第 1 年总投资 100 万元、净投资 90 万元；第 2 年不买新设备，总投资为 0，净投资为 -10 万元，资本存量反而减少。总投资记录“买了多少”，净投资记录“资本存量净增加了多少”，两者不能混为一谈。本例用企业直线折旧，是业务会计口径而不是国民核算口径：BEA 词汇表逐字区分 "In business accounting, depreciation is generally measured at historical cost, whereas in the NIPAs, the economic measure of depreciation, “consumption of fixed capital,” is measured at current cost."[4]。

## 正式表达

`I_总 = I_固定 + Δ存货 + V`；

`I_净 = I_总 - D`；

`K_t = K_{t-1} + I_净`；

`资本形成率 = I_总 ÷ GDP × 100%` [2]。

其中 D 为折旧，K 为资本存量，V 为贵重物品净获得。存货变动可正可负；折旧是对资本消耗的估计——BEA 手册脚注 1 逐字把这两项统计写作 "estimates of the stocks and depreciation of fixed assets"[3]，并把固定资本消耗定义为 "consumption of fixed capital (CFC), which is a measure of capital used up in production"[3]。不同资产和不同口径的折旧假设会改变净投资与资本存量的水平：业务会计与 NIPAs 的成本基准不同（见直觉段 [4]），跨口径数字不可直接比较。世界银行口径的资本形成总额，在固定资本形成和存货之外还计入贵重物品的获得减处置 [2]，对应公式中的 V。

## 适用条件

1. **投资是流量，资本是存量。** 只有持续多年投资，资本存量才会显著提高。
2. **只计生产性资产的获得减处置，金融资产不计入。** 世界银行口径逐字为 "Gross capital formation includes acquisitions less disposals of produced assets for purposes of fixed capital formation, inventories or valuables."[2]——按该定义，股票、债券等金融资产不属于生产性资产，旧资产转手则按获得与处置相抵；这两点都是本文对上述逐字句的理解，该页本身不讨论金融资产与二手交易。BEA 私人固定投资口径另列 "net transactions in used assets"[3] 一项，指旧资产在生产单位之间转手的净额，与本文所说的新生产资本品不是一回事。
3. **存货变动可正可负。** 非计划存货上升可能反映需求不足，而不是投资意愿增强。
4. **折旧是估计值。** 净投资和资本存量依赖折旧假设，跨口径数字不可直接比较。
5. **名义值需平减。** 比较不同时期的投资应使用投资品价格指数。
6. **资本形成不等于增长。** 人力资本与技术是经济增长的另一些组成部分 [1]；配置效率与制度同样影响产出。

## 例子与计算

假设某企业期初资本存量 4,000 万元，本年购买设备 500 万元，折旧 380 万元，存货变动与贵重物品净获得均为零。净投资为 `500 - 380 = 120` 万元，期末资本存量为 `4,000 + 120 = 4,120` 万元。资本形成率要用经济体总量，不能拿单个企业的投资除以全国的 GDP：假设某小型经济体全年总投资 500 万元、当年 GDP 10,000 万元，资本形成率为 `500 ÷ 10,000 × 100% = 5%`。以上均为教学假设，不是统计数据。

| 项目 | 数值 |
| --- | ---: |
| 期初资本存量 | 4,000 万元 |
| 总投资 | 500 万元 |
| 折旧 | 380 万元 |
| 净投资 | 120 万元 |
| 期末资本存量 | 4,120 万元 |

上表为企业口径；资本形成率 5% 属于上文假设的小型经济体。

<figure>
  <svg role="img" aria-labelledby="fig-cap2-title fig-cap2-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-cap2-title">总投资、折旧与资本存量变化</title>
    <desc id="fig-cap2-desc">中央方框表示资本存量，期初四千万元、期末四千一百二十万元。左侧流入箭头标注总投资五百万元，右侧流出箭头标注折旧三百八十万元。本例存货变动与贵重物品净获得为零。方框下方写明净投资等于五百减三百八十，为一百二十万元。</desc>
    <rect x="165" y="72" width="140" height="58" fill="var(--accent)" opacity="0.32"></rect>
    <line x1="70" y1="101" x2="155" y2="101" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="155,93 165,101 155,109" fill="var(--muted)"></polygon>
    <line x1="305" y1="101" x2="380" y2="101" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="372,93 380,101 372,109" fill="var(--muted)"></polygon>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">单位：万元（教学假设）</text>
      <text x="178" y="96">资本存量</text>
      <text x="172" y="112">期初 4,000</text>
      <text x="172" y="126">期末 4,120</text>
      <text x="72" y="88">总投资 +500</text>
      <text x="308" y="88">折旧 −380</text>
      <text x="70" y="160">净投资 = 500 − 380 = 120，期末存量 = 4,000 + 120 = 4,120</text>
      <text x="70" y="180">总投资与折旧是期间流量，资本存量是某一时点的存量</text>
    </g>
  </svg>
  <figcaption>图 1：资本形成示意——总投资 500 万元（流入）减去折旧 380 万元（流出）得净投资 120 万元，期初资本存量 4,000 万元因此升到期末 4,120 万元；本例存货变动与贵重物品净获得均为零。方框与箭头为示意图，不带比例尺度；金额为教学假设。</figcaption>
</figure>

## 常见误解

**买股票就是投资。** 在国民核算中，购买已有金融资产不形成资本，只有新生产的资本品才计入投资 [2]。

**总投资下降，资本存量一定下降。** 只要总投资高于折旧，净投资仍为正，资本存量继续增加。

**买房都算投资。** 新建住宅计入住宅投资——BEA 手册逐字写道 "In the NIPAs, the construction of a new house (excluding the value of the unimproved land) is treated as an investment"[3]；二手房交易只是所有权转移。

**投资率越高，增长越快。** 投资效率、配置方式和配套条件决定回报，低效项目可能拖累增长。

### 决策单：资本形成、固定投资、折旧 怎么放进同一张表

这张单子不为《投资与资本形成》复述定义，而是把“资本形成”“固定投资”“折旧”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，资本形成的哪一种变化会让折旧改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住资本形成的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和固定投资的边界在哪里？“买股票就是投资”这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写固定投资与折旧的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-016｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-016｜最后写反证。若资本形成上升而折旧没有按预期变化，可能是固定投资被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-016｜再把制度放回来。资本形成不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-016｜如果只能保留一行，就保留折旧的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-016｜这张单子不是一次性作业。每读到一个新数字，就回到“资本形成”或“折旧”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-016｜存档时把《投资与资本形成》的“资本形成”与“折旧”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-016｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 边界算例：总投资为正，净资本形成可以为零

期初资本存量 4,000 万元，本年购买设备 500 万元；若折旧 380 万元，净投资 120 万元，期末 4,120 万元，资本形成率（假设 GDP 10,000 万元）为 5%。若折旧升到 500 万元，净投资为 0，期末仍 4,000 万元，但总投资仍是 500 万元、资本形成率仍是 5%。一个口径说“投资很多”，另一个口径说“资本存量没有增加”。

反转条件是“资产价格与折旧口径变化”：若 500 万元中有 100 万元只是替换损坏设备，净投资只有 20 万元；若把研发支出资本化，净资本形成又会不同。边界在于，总投资记录“获得减处置”，净投资才接近资本存量的净变化；用总投资判断产能扩张，会把替换投资当成新增产能。

以上数字均为教学假设，不是企业报表。

资本形成还要看投资的结构与效率。同样 500 万元，用于设备、建筑还是软件，对产能和折旧的影响不同；若投资集中在低回报项目，资本形成率上升也可能伴随生产率下降。判断投资是否可持续，要把数量、结构和回报率一起看。

## 关联

- 继续读：消费投资与周期：“消费储蓄”与“资本形成”的进阶专题（ECO-080）、经济周期与产出缺口：潜在产出、粘性价格与政策时滞（ECO-086）。
- 先修：GDP 与国民经济核算（ECO-011）、消费与储蓄（ECO-015）。
- 进一步阅读：增长与生产率（ECO-017）、资本成本（FIN-016）。
- 相关口径：名义值与实际值（ECO-012）、存量与流量（RES-002）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">投资与资本形成：机制链</title>
    <desc id="fig-batch-chain-desc">投资与资本形成 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">投资与资本形成：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资本形成指按总投资口</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">径对生产性资产的获得…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资本形成指按总投资</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">口径对生产性资产的</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">获得减处置，包括固</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定资本形成、存货和</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">贵重物品；只有净资…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：资本形成（capit</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">al formation）指按…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：资本形成（cap</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ital formation）</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指按总投资口径对生</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产性资产的获得减处</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">置，包括固定资本形…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某企业期初资本存</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">量 4,000 万元，本年…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某企业期初资本</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">存量 4,000</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">万元，本年购买设备</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 500 万元，折旧</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">380 万元，存货变动…</text>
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
  <figcaption>图 2：投资与资本形成的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">投资与资本形成：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">投资与资本形成：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资是流量，资本是存量。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">买股票就是投资。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：投资与资本形成的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">投资与资本形成：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">投资与资本形成：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资本形成指按总投资口径对</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">生产性资产的获得减处置…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资是流量，资本是存量。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">买股票就是投资。</text>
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
  <figcaption>图 4：投资与资本形成的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-016-gfcf-total-5-zh-t wbf-eco-016-gfcf-total-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-016-gfcf-total-5-zh-t">资本形成总额占 GDP 比重：五国（1970—2024）</title>
<desc id="wbf-eco-016-gfcf-total-5-zh-d">世界银行资本形成总额占 GDP 比重，1970—2024 年五国完整年度序列，共 55 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,131.6 49.0,127.3 56.1,140.6 63.1,131.1 70.1,129.7 77.2,119.5 84.2,129.6 91.3,126.0 98.3,105.3 105.3,112.5 112.4,122.0 119.4,131.2 126.4,136.6 133.5,136.9 140.5,123.2 147.6,97.2 154.6,104.6 161.6,106.9 168.7,97.1 175.7,107.5 182.7,124.5 189.8,116.4 196.8,95.4 203.9,72.2 210.9,90.0 217.9,96.6 225.0,104.0 232.0,115.3 239.0,119.5 246.1,123.7 253.1,127.0 260.1,116.5 267.2,113.5 274.2,94.8 281.3,82.5 288.3,90.6 295.3,93.3 302.4,90.3 309.4,80.7 316.4,64.2 323.5,57.6 330.5,56.7 337.6,59.2 344.6,58.6 351.6,62.0 358.7,76.4 365.7,79.7 372.7,77.4 379.8,73.1 386.8,76.7 393.9,77.3 400.9,76.7 407.9,78.5 415.0,85.3 422.0,88.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,195.0 49.0,192.2 56.1,188.5 63.1,184.3 70.1,187.9 77.2,201.4 84.2,191.6 91.3,183.3 98.3,176.0 105.3,174.4 112.4,184.5 119.4,179.1 126.4,191.4 133.5,190.4 140.5,174.5 147.6,179.6 154.6,182.1 161.6,182.7 168.7,187.2 175.7,188.9 182.7,194.4 189.8,202.3 196.8,202.5 203.9,200.7 210.9,195.8 217.9,195.8 225.0,193.4 232.0,189.5 239.0,186.4 246.1,183.9 253.1,182.4 260.1,190.8 267.2,193.3 274.2,193.2 281.3,188.1 288.3,184.1 295.3,183.2 302.4,188.7 309.4,197.1 316.4,215.3 323.5,210.3 330.5,208.3 337.6,203.2 344.6,200.8 351.6,197.9 358.7,195.0 365.7,198.0 372.7,196.5 379.8,194.2 386.8,193.6 393.9,194.9 400.9,195.1 407.9,191.6 415.0,194.2 422.0,194.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,67.4 49.0,88.1 56.1,89.5 63.1,73.4 70.1,78.2 77.2,106.9 84.2,112.8 91.3,119.1 98.3,118.7 105.3,108.7 112.4,110.3 119.4,116.6 126.4,125.1 133.5,138.6 140.5,138.7 147.6,133.9 154.6,135.9 161.6,133.3 168.7,119.2 175.7,110.6 182.7,105.3 189.8,108.1 196.8,119.1 203.9,126.5 210.9,134.6 217.9,134.4 225.0,127.6 232.0,132.5 239.0,143.3 246.1,151.4 253.1,149.2 260.1,152.8 267.2,162.8 274.2,165.1 281.3,165.8 288.3,163.9 295.3,163.5 302.4,165.0 309.4,164.2 316.4,182.5 323.5,183.0 330.5,178.1 337.6,175.1 344.6,173.0 351.6,167.6 358.7,166.4 365.7,168.2 372.7,166.0 379.8,163.2 386.8,162.1 393.9,164.6 400.9,162.1 407.9,156.6 415.0,159.6 422.0,160.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,129.0 49.0,134.1 56.1,141.0 63.1,148.4 70.1,164.4 77.2,175.9 84.2,169.4 91.3,171.5 98.3,169.8 105.3,158.9 112.4,160.1 119.4,174.9 126.4,183.1 133.5,178.6 140.5,180.0 147.6,183.3 154.6,183.2 161.6,186.5 168.7,182.4 175.7,176.9 182.7,173.6 189.8,168.2 196.8,171.5 203.9,179.8 210.9,177.6 217.9,178.0 225.0,183.6 232.0,183.9 239.0,180.3 246.1,182.0 253.1,180.8 260.1,187.5 267.2,202.0 274.2,205.2 281.3,208.3 288.3,209.9 295.3,203.5 302.4,198.5 309.4,198.0 316.4,214.0 323.5,205.5 330.5,195.9 337.6,205.9 344.6,204.1 351.6,202.3 358.7,205.8 365.7,204.9 372.7,199.6 379.8,194.5 386.8,196.1 393.9,194.3 400.9,189.3 407.9,186.2 415.0,193.0 422.0,197.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,212.9 49.0,207.3 56.1,205.4 63.1,210.1 70.1,188.9 77.2,205.4 84.2,206.1 91.3,196.8 98.3,188.1 105.3,182.9 112.4,205.4 119.4,171.9 126.4,174.3 133.5,197.1 140.5,184.6 147.6,167.0 154.6,169.1 161.6,170.5 168.7,167.9 175.7,164.7 182.7,162.1 189.8,174.3 196.8,161.5 203.9,187.8 210.9,167.8 217.9,152.0 225.0,187.5 232.0,171.2 239.0,175.2 246.1,141.9 253.1,171.3 260.1,147.8 267.2,145.8 274.2,142.6 281.3,118.9 288.3,105.9 295.3,97.2 302.4,80.7 309.4,100.4 316.4,95.7 323.5,92.8 330.5,93.9 337.6,100.8 344.6,124.8 351.6,123.5 358.7,135.5 365.7,146.3 372.7,141.8 379.8,134.2 386.8,146.7 393.9,153.2 400.9,135.5 407.9,123.1 415.0,122.7 422.0,122.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">48.6 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">15.5 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1970</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：资本形成总额占 GDP 比重：五国（1970—2024）。单位：% GDP；样本：1970—2024 年5国完整年度序列，共 55 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NE.GDI.TOTL.ZS），见来源[2]；可复算数据表：docs/data-verification/wb-eco-016-gfcf-total.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** 在二级市场买入股票是否计入 GDP 中的投资？
2. **计算：** 总投资 600 万元、折旧 450 万元、期初资本存量 5,000 万元。求净投资与期末资本存量。
3. **适用条件：** 为什么用总投资率比较不同国家需要谨慎？
4. **来源复核（高阶）。** 在《投资与资本形成》中，核心来源[1]《Principles of Economics 3e, 20.3 Components of Economic Growth》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：先修：GDP 与国民经济核算（ECO-011）、消费与储蓄（ECO-015）。请结合《投资与资本形成》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **概念自测。** 用 2—3 句话解释《投资与资本形成》的核心概念，并写出一个前提条件或适用边界。
7. **条件判断。** 《投资与资本形成》「适用条件」第 1 条是：投资是流量，资本是存量。 只有持续多年投资，资本存量才会显著提高。 请说明它为什么必要，并举出一个不满足它时的反例或后果。
8. **条件判断。** 《投资与资本形成》「适用条件」第 2 条是：只计生产性资产的获得减处置，金融资产不计入。 世界银行口径逐字为 "Gross capital formation includes acquisitions less disposals of produced ass 请说明它为什么必要，并举出一个不满足它时的反例或后果。
9. **条件判断。** 《投资与资本形成》「适用条件」第 3 条是：存货变动可正可负。 非计划存货上升可能反映需求不足，而不是投资意愿增强。 请说明它为什么必要，并举出一个不满足它时的反例或后果。
10. **条件判断。** 《投资与资本形成》「适用条件」第 4 条是：折旧是估计值。 净投资和资本存量依赖折旧假设，跨口径数字不可直接比较。 请说明它为什么必要，并举出一个不满足它时的反例或后果。
11. **条件判断。** 《投资与资本形成》「适用条件」第 5 条是：名义值需平减。 比较不同时期的投资应使用投资品价格指数。 请说明它为什么必要，并举出一个不满足它时的反例或后果。

<details>
<summary>参考答案</summary>

**1.** 不计入。没有新的资本品被生产，只是资产所有权转移。

**2.** 净投资为 `600 - 450 = 150` 万元；期末资本存量为 `5,000 + 150 = 5,150` 万元。

**3.** 投资品相对价格、折旧口径、资本构成和 GDP 的结构不同；高投资率也可能对应低效项目，因此不能只看比率。

**4.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 20.3 Components of Economic Growth》（https://openstax.org/books/principles-economics-3e/pages/20-3-components-of-economic-growth，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：先修：GDP 与国民经济核算（ECO-011）、消费与储蓄（ECO-015）。结合本文的核心内容：资本形成（capital formation）指按总投资口径对生产性资产的获得减处置，包括固定资本形成、存货和贵重物品[2]；其中物质资本包括厂房、设备、道路等基础设施——OpenStax 教科书把物质资本逐字写为 "The category of physical capital includes the plant and equipment that firms use… 作答时还应写出边界或反例：投资是流量，资本是存量。 只有持续多年投资，资本存量才会显著提高。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：资本形成（capital formation）指按总投资口径对生产性资产的获得减处置，包括固定资本形成、存货和贵重物品[2]；其中物质资本包括厂房、设备、道路等基础设施——OpenStax 教科书把物质资本逐字写为 "The category of physical capital includes the plant and equipment that firms use… 边界或前提：投资是流量，资本是存量。 只有持续多年投资，资本存量才会显著提高。

**7.** 参考答案：投资是流量，资本是存量。 只有持续多年投资，资本存量才会显著提高。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

**8.** 参考答案：只计生产性资产的获得减处置，金融资产不计入。 世界银行口径逐字为 "Gross capital formation includes acquisitions less disposals of produced assets for purposes of fixed capital formation, inventories or valuables."[2]——按该定义，股票、债券等金融资产不属于生产性资产，旧资产转手则按获得与处置相抵；这两点都是本文对上述逐字句的理解，该页本身不讨论金融资产与二手交易。BEA 私人固定投资口径另列 "net transactions in used assets"[3] 一项，指旧资产在生产单位之间转手的净额，与本文所说的新生产资本品不是一回事。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

**9.** 参考答案：存货变动可正可负。 非计划存货上升可能反映需求不足，而不是投资意愿增强。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

**10.** 参考答案：折旧是估计值。 净投资和资本存量依赖折旧假设，跨口径数字不可直接比较。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

**11.** 参考答案：名义值需平减。 比较不同时期的投资应使用投资品价格指数。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-016-01"></div>

<div data-photo="PH-ECO-016-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 物质资本、人力资本与技术是经济增长的组成部分；对它们的投资会带来更高的生产率。 2026-11-03 重取整页核对，物质资本逐字为"The category of physical capital includes the plant and equipment that firms use as well as things like roads (also called infrastructure)."，即道路类基础设施计入物质资本；该页不出现 residential／depreciation／inventories 字样，住宅投资与折旧计量不由本来源支撑。 |
| [2] World Bank | 资本形成总额包括为固定资本形成、存货和贵重物品而获得减处置的生产资产，以占 GDP 的百分比表示。 2026-11-03 重取页面，内嵌 sourceNote 逐字为"Gross capital formation includes acquisitions less disposals of produced assets for purposes of fixed capital formation, inventories or valuables."；该页不出现 financial assets／second-hand／used assets 字样，二手资产与金融资产的处理是本文对该逐字定义的理解，不是该页的表述。 |
| [3] U.S. Bureau of Economic Analysis | 私人固定投资包括建筑物、设备和知识产权产品；固定投资按扣除折旧前的总增加额计量，净投资等于总投资减折旧。 2026-11-03 取回 PDF 文本层核对（换行已并为空格）：住宅逐字"In the NIPAs, the construction of a new house (excluding the value of the unimproved land) is treated as an investment"；折旧逐字"For a description of the methodology for BEA's estimates of the stocks and depreciation of fixed assets and of the investment flows used to derive them"（脚注 1）与"consumption of fixed capital (CFC), which is a measure of capital used up in production"；旧资产逐字"The bulk of PFI consists of capital expenditures by private business--including expenditures on new structures, equipment, and intellectual property products; net transactions in used assets"（其中"--"是该 PDF 的破折号写法），即旧资产的净额交易确在私人固定投资之内。本章不出现 infrastructure／straight-line 字样：基础设施一词由 OpenStax 来源支撑，企业直线折旧属业务会计口径。 |
| [4] U.S. Bureau of Economic Analysis | 折旧口径逐字为"In business accounting, depreciation is generally measured at historical cost, whereas in the NIPAs, the economic measure of depreciation, “consumption of fixed capital,” is measured at current cost."，即业务会计按历史成本、NIPAs 按现时成本计量固定资本消耗，两种口径的数值不可直接混用。该页不出现 estimate／straight-line 字样，折旧的估计方法与资产年限不由本来源给出。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Gross fixed capital formation, private sector (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Gross fixed capital formation, private sector (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Gross fixed capital formation (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Gross fixed capital formation (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Fixed telephone subscriptions (per 100 people)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

正文中的 [1][2][3][4] 对应以下来源。

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "20.3 Components of Economic Growth." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/20-3-components-of-economic-growth>（访问日期：2026-10-30）
2. World Bank. "Gross capital formation (% of GDP)." <https://data.worldbank.org/indicator/NE.GDI.TOTL.ZS>（访问日期：2026-10-30）
3. U.S. Bureau of Economic Analysis. "NIPA Handbook: Concepts and Methods of the U.S. National Income and Product Accounts, Chapter 6: Private Fixed Investment." <https://www.bea.gov/resources/methodologies/nipa-handbook/pdf/chapter-06.pdf>（访问日期：2026-10-30）
4. U.S. Bureau of Economic Analysis. "Glossary entry: Depreciation." <https://www.bea.gov/help/glossary/depreciation>（访问日期：2026-11-03）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *Gross fixed capital formation, private sector (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.FPRV.CN>（访问日期：2026-12-19）
8. World Bank. *Gross fixed capital formation, private sector (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.FPRV.ZS>（访问日期：2026-12-19）
9. World Bank. *Gross fixed capital formation (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.FTOT.CD>（访问日期：2026-12-19）
10. World Bank. *Gross fixed capital formation (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.FTOT.CN>（访问日期：2026-12-19）
11. World Bank. *Fixed telephone subscriptions (per 100 people) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IT.MLT.MAIN.P2>（访问日期：2026-12-19）
