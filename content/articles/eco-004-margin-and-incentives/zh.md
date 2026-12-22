---
lang: zh-CN
title: 边际与激励
slug: margin-and-incentives
summary: 边际决策比较再多做一单位的收益与成本，激励则通过改变这两个量来改变行为。
---

## 定义

**边际**（margin）指再增加或减少一单位所带来的变化。**边际分析**（marginal analysis）比较多做一单位带来的额外收益与额外成本；**激励**（incentive）是改变这两个量、从而改变行为的条件。OpenStax《Principles of Economics 3e》把多数选择概括为考察“多选一点或少选一点”的收益与成本[1]。

## 直觉

面包店已经租好店面，房租不随当天产量变化。开店是否值得已经定了；现在要决定的是“今天多烤一炉是否值得”：多卖一炉多收 30 元，多烤一炉多花多少面粉、电费和临时工时。多花的少于多收的就值得做。面粉涨价抬高多烤一炉的成本，补贴抬高多卖一炉的收益，两者都在改变激励，却不改变已经付出的房租。

## 正式表达

- 边际收益 `MB = 总收益变化 ÷ 数量变化`
- 边际成本 `MC = 总成本变化 ÷ 数量变化`
- 决策规则：`MB > MC` 时增加数量，`MB < MC` 时减少数量，`MB = MC` 时停止调整。

单位是“元/单位”，离散情形用相邻两档之差。规则只比较变化量，因此固定成本不进入。激励可以通过价格、税收、补贴、规则或默认选项改变 MB 或 MC。以美国联邦所得税为例，美国国税局（IRS）说明更高税率只适用于进入新税率档的那部分收入[2]，这正是“边际税率”的含义。

## 适用条件

1. **投入可变。** 讨论期内该投入可以调整；完全固定的投入没有边际量。
2. **可以按单位比较。** 产量、工时等可细分；不可分的大项目应比较整体方案。
3. **其他条件不变。** MB 与 MC 在给定价格和技术下成立；规模扩大后 MC 通常上升。（这是本文的一般性表述，本篇登记的来源没有给出该判断，故不挂引用标记。）
4. **激励会引起反应，也会被规避。** 行为变化可能来自其他因素，也可能只是形式上达标。

## 例子与计算

假设每炉面包售价 30 元且不随销量变化，表中边际成本与边际收益单位均为元/炉（教学假设）：

| 炉次 | 边际成本 | 边际收益 | 该炉利润 | 累计利润 |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 12 | 30 | 18 | 18 |
| 2 | 18 | 30 | 12 | 30 |
| 3 | 24 | 30 | 6 | 36 |
| 4 | 31 | 30 | -1 | 35 |
| 5 | 40 | 30 | -10 | 25 |

第 4 炉边际成本 31 元高于边际收益 30 元，最优产量是 3 炉，利润为 18 + 12 + 6 = 36 元。若每炉补贴 5 元，边际收益变为 35 元：第 4 炉（31 元）值得生产，第 5 炉（40 元）仍不值得，产量升到 4 炉，利润为 35 + 4 × 5 = 55 元。同一张成本表，激励一变，决策就变。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-mc-title fig-mc-desc" viewBox="0 0 440 260" width="100%">
    <title id="fig-mc-title">阶梯状边际成本与水平边际收益</title>
    <desc id="fig-mc-desc">横轴为每天炉数，纵轴为每炉的元数。边际成本逐炉上升，依次为 12、18、24、31、40 元；边际收益是 30 元的水平线。第四炉的边际成本超过边际收益，最优产量为三炉。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="70" y1="210" x2="400" y2="210"></line>
      <line x1="70" y1="40" x2="70" y2="210"></line>
    </g>
    <line x1="90" y1="108" x2="365" y2="108" stroke="var(--accent)" stroke-width="2" stroke-dasharray="5 4"></line>
    <path d="M90 169 H140 V149 H190 V128 H240 V105 H290 V74 H340" fill="none" stroke="var(--gold)" stroke-width="2.5"></path>
    <circle cx="240" cy="108" r="4" fill="var(--text)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="50" y="112">30</text>
      <text x="46" y="54">元</text>
      <text x="262" y="100" fill="var(--accent)">边际收益 30</text>
      <text x="286" y="66" fill="var(--gold)">边际成本</text>
      <text x="232" y="226">3</text>
      <text x="62" y="226">0</text>
      <text x="352" y="226">炉数/天</text>
      <text x="212" y="98">最优</text>
    </g>
  </svg>
  <figcaption>图 1：边际成本超过边际收益时停止扩张。图是教学模型，不是真实面包店数据；数值见上表。</figcaption>
</figure>

## 常见误解

**边际等于平均。** 前三炉平均成本 18 元，第四炉却要 31 元；按平均值决策会多生产。

**边际分析等于忽略成本。** 固定成本不影响“多烤一炉”，却影响是否续租、是否退出。

**激励只指金钱。** 时间成本、声誉、合规要求和默认选项同样改变行为的收益与成本。

**加大激励一定得到预期结果。** 计件工资可能提高产量而牺牲质量；被考核的指标容易被替代性达标。

## 深化：三种“边际”不要混用

实际决策里，“边际”至少有三层，混用会把不同问题算成一笔账。**毛利率**是（收入−直接材料）/收入，回答“每卖一元留多少”；**贡献毛益**是收入−可变成本，回答“多卖一单位能覆盖多少固定成本”；**净边际**再扣销售、管理和资本占用，回答“这单位业务是否真的增加利润”。面包店多烤一炉，面粉和电费是可变成本，房租是固定成本；若用毛利率判断，会高估多烤一炉的价值，因为销售费用和配送成本没有扣。

**激励设计**要对应到正确的边际。给门店按销售额提成，会鼓励打折冲量；按贡献毛益提成，会鼓励控制折扣和退货；按净利润提成，会把总部费用摊到门店，可能抑制本可覆盖固定成本的增量业务。指标越靠近净利润，越能约束全成本，但也越容易让门店放弃“贡献为正、净利为负”的短期订单。

一个常见陷阱是**把平均成本当边际成本**。假设一家工厂产能 100 万件，平均成本 10 元；第 1,000,001 件需要加班和空运，边际成本 18 元。若客户只出 15 元，按平均成本看是赚 5 元，按边际成本看是亏 3 元；正确决策是拒绝，除非它能带来学习曲线或渠道关系等可量化收益。

**激励还会被博弈**。考核产量会牺牲质量，考核毛利会隐藏售后成本，考核客户数会补贴低价值用户。设计时要把“被考核指标”与“最终目标”的差距写清楚，并用抽检、退款率、留存率和长期利润做交叉验证。

**边界**：边际分析适用于可分割的增量决策；整体项目、并购和退出要比较全部成本和全部收益。固定成本在短期不进入边际，但在长期决定是否退出；把两者混在一起，会得出“多做多亏”或“永远不该退出”的极端结论[2]。

### 决策单：边际、边际分析、边际成本 怎么放进同一张表

这张单子不为《边际与激励》复述定义，而是把“边际”“边际分析”“边际成本”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，边际的哪一种变化会让边际成本改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住边际的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和边际分析的边界在哪里？“边际等于平均”这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写边际分析与边际成本的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-004｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-004｜最后写反证。若边际上升而边际成本没有按预期变化，可能是边际分析被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-004｜再把制度放回来。边际不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-004｜如果只能保留一行，就保留边际成本的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-004｜这张单子不是一次性作业。每读到一个新数字，就回到“边际”或“边际成本”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-004｜存档时把《边际与激励》的“边际”与“边际成本”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-004｜来源怎么用：完整出处见文末来源。这条来自International Monetary Fund，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 先修：经济学研究什么（ECO-001）。
- 相关：机会成本与沉没成本（ECO-003）、供给需求与均衡（ECO-005）、需求弹性（ECO-006）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">边际与激励：机制链</title>
    <desc id="fig-batch-chain-desc">边际与激励 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">边际与激励：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">边际决策区分再多做一</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">单位的收益与成本，激…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">边际决策区分再多做</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一单位的收益与成本</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，激励则通过改变这</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">两个量来改变行为。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：边际（margin）</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指再增加或减少一单位…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：边际（margin</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）指再增加或减少一</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位所带来的变化。</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">边际分析（margina</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">l analysis）区分…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设每炉面包售价</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">30 元且不随销量变化…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设每炉面包售价</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">30 元且不随销量变</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">化，表中边际成本与</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">边际收益单位均为元</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">/炉（教学假设）： |…</text>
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
  <figcaption>图 2：边际与激励的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">边际与激励：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">边际与激励：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投入可变。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">边际等于平均。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：边际与激励的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">边际与激励：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">边际与激励：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">边际决策比较再多做一单位</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的收益与成本，激励则通过…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投入可变。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">边际等于平均。</text>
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
  <figcaption>图 4：边际与激励的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别：** 下列哪项属于边际决策？A. 是否续租店面；B. 是否再加班一小时；C. 去年装修花了多少；D. 是否关闭整个门店。
2. **计算：** 沿用上表，若每炉补贴为 3 元，最优产量与利润是多少？
3. **适用条件：** 为什么固定成本不影响“多烤一炉”的决策，却可能影响是否开店？
4. **深化：** 某订单售价 15 元、平均成本 10 元、边际成本 18 元，是否接单？说明两种口径的差异。
5. **深化：** 门店按销售额提成可能怎样改变行为？改用贡献毛益提成会改善什么，又可能忽略什么？
6. **来源复核（高阶）。** 在《边际与激励》中，核心来源[1]《Principles of Economics 3e, 2.1 How Individuals Make Choices Based on Their Budget…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
7. **跨文综合（高阶）。** 本文「关联」指出：先修：经济学研究什么（ECO-001）。请结合《边际与激励》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
8. **概念自测。** 用 2—3 句话解释《边际与激励》的核心概念，并写出一个前提条件或适用边界。
9. **条件判断。** 《边际与激励》「适用条件」第 1 条是：投入可变。 讨论期内该投入可以调整；完全固定的投入没有边际量。 请说明它为什么必要，并举出一个不满足它时的反例或后果。
10. **条件判断。** 《边际与激励》「适用条件」第 2 条是：可以按单位比较。 产量、工时等可细分；不可分的大项目应比较整体方案。 请说明它为什么必要，并举出一个不满足它时的反例或后果。
11. **条件判断。** 《边际与激励》「适用条件」第 3 条是：其他条件不变。 MB 与 MC 在给定价格和技术下成立；规模扩大后 MC 通常上升。（这是本文的一般性表述，本篇登记的来源没有给出该判断，故不挂引用标记。） 请说明它为什么必要，并举出一个不满足它时的反例或后果。

<details>
<summary>参考答案</summary>

**1.** B。A、C、D 涉及整体存续或历史支出，不是“再多一单位”的比较。

**2.** 边际收益为 33 元：第 4 炉成本 31 元仍值得，第 5 炉 40 元不值得，产量为 4 炉。利润 35 + 4 × 3 = 47 元。

**3.** 固定成本不随产量变化，因此不改变多烤一炉的额外成本；但开店与否要比较全部成本与全部收益，固定成本必须计入。

**4.** 不接。按平均成本看赚 5 元，按边际成本看亏 3 元；增量决策应使用边际成本，除非有可量化的学习曲线或渠道收益。

**5.** 按销售额提成会鼓励打折冲量、忽视退货和售后；按贡献毛益提成会鼓励控制折扣和可变成本，但仍可能忽略固定成本分摊和长期品牌影响。

**6.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 2.1 How Individuals Make Choices Based on Their Budget Constraint》（https://openstax.org/books/principles-economics-3e/pages/2-1-how-individuals-make-choices-based-on-their-budget-constraint，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**7.** 参考答案：先修：经济学研究什么（ECO-001）。结合本文的核心内容：边际（margin）指再增加或减少一单位所带来的变化。 作答时还应写出边界或反例：投入可变。 讨论期内该投入可以调整；完全固定的投入没有边际量。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**8.** 参考答案：边际（margin）指再增加或减少一单位所带来的变化。 边界或前提：投入可变。 讨论期内该投入可以调整；完全固定的投入没有边际量。

**9.** 参考答案：投入可变。 讨论期内该投入可以调整；完全固定的投入没有边际量。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

**10.** 参考答案：可以按单位比较。 产量、工时等可细分；不可分的大项目应比较整体方案。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

**11.** 参考答案：其他条件不变。 MB 与 MC 在给定价格和技术下成立；规模扩大后 MC 通常上升。（这是本文的一般性表述，本篇登记的来源没有给出该判断，故不挂引用标记。） 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[3][4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-004-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 多数选择涉及边际分析，即考察“多选一点或少选一点”的收益与成本。 |
| [2] Internal Revenue Service, United States | 更高的税率只适用于进入新税率档的那部分收入，即税率按边际收入分档适用。 |
| [3] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [4] OECD | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Official Moderate Poverty Rate-National”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Poverty Headcount ($4 a day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Vulnerable ($4-10 a day) Headcount”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Poverty Gap ($1.90 a day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Self-Employed-Bottom 40 Percent (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “2.1 How Individuals Make Choices Based on Their Budget Constraint.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/2-1-how-individuals-make-choices-based-on-their-budget-constraint>（访问日期：2026-10-30）
2. Internal Revenue Service. “Federal income tax rates and brackets.” 许可：U.S. Government work。 <https://www.irs.gov/filing/federal-income-tax-rates-and-brackets>（访问日期：2026-10-30）
3. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
4. OECD. *GDP and spending*. OECD. <https://www.oecd.org/en/topics/sub-issues/gdp-and-spending.html>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Official Moderate Poverty Rate-National — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.HCount.Ofcl>（访问日期：2026-12-19）
8. World Bank. *Poverty Headcount ($4 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.HCount.Poor4uds>（访问日期：2026-12-19）
9. World Bank. *Vulnerable ($4-10 a day) Headcount — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.HCount.Vul4to10>（访问日期：2026-12-19）
10. World Bank. *Poverty Gap ($1.90 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PGap.1.90usd>（访问日期：2026-12-19）
11. World Bank. *Self-Employed-Bottom 40 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.SelfEmp.B40>（访问日期：2026-12-19）
