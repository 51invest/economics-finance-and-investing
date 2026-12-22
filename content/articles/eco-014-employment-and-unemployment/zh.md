---
lang: zh-CN
title: 就业与失业
slug: employment-and-unemployment
summary: 失业率衡量失业人数占劳动力的比例，分母是劳动力而不是总人口；它不反映退出劳动力的人，也不反映工时不足。
---

## 定义

**就业者**指正在从事有酬工作的人 [1]；**失业者**指没有工作、可以工作并正在积极寻找工作的人 [1][3]；两者之和构成**劳动力** [1]。既没有工作也不积极找工作的人属于**非劳动力**。**失业率**是失业人数占劳动力的百分比，**劳动参与率**是劳动力占成年人口的百分比 [1]。

## 直觉

假设成年人口 100 人：60 人就业，4 人失业，36 人非劳动力。劳动力为 64 人，失业率为 `4 ÷ 64 × 100% = 6.25%`，劳动参与率为 `64 ÷ 100 × 100% = 64%`。分母是劳动力而不是总人口，这是失业率最容易被误解的地方。全职学生和退休者通常不在劳动力中，不计为失业。

## 正式表达

`劳动力 = 就业人数 + 失业人数`，人数以“人”为单位 [1]；

`失业率 = 失业人数 ÷ 劳动力 × 100%`，以百分比计，分母是劳动力 [1]；

`劳动参与率 = 劳动力 ÷ 成年人口 × 100%`，以百分比计，分母是调查口径下的成年人口 [1]。

长期看，失业率围绕**自然失业率**波动 [2]。自然失业率由**摩擦性失业**（换工作、人与岗位匹配需要时间）和**结构性失业**（技能与岗位需求不匹配）构成 [2]。实际失业率与自然失业率之差通常称为**周期性失业**，它与总需求的短期波动有关；实际低于自然时，这一差值为负 [2]。

## 适用条件

1. **统计口径。** 只有在调查期内没有工作、可以工作并积极寻找工作的人，才计为失业 [1][3]。
2. **气馁劳动者。** 长期找不到工作而停止寻找的人退出劳动力，失业率会低估闲置程度 [1]。
3. **工时不足。** 希望全职却只能兼职的人计为就业，失业率不反映这种不足 [1]。
4. **不可直接跨国比较。** 各国调查问题、覆盖范围和模型估计口径不同，世界银行指标采用 ILO 口径 [3]。
5. **自然失业率是估计值。** 它随人口结构、制度和匹配效率变化，无法直接观测 [2]。

边界说明：本篇不为“成年人口”设定特定年龄阈值——不同调查与组织对成年人口和“可以工作”的口径不同，引用具体数值前须按其定义核对； discouraged workers（气馁劳动者）、工时不足，以及摩擦性／结构性／自然／周期性失业的分类在本篇作为教科书通识使用，登记来源的 supports 文本未逐条覆盖。以上属方法学与命名约定，不是登记来源的引证结论。

## 例子与计算

沿用上例：就业 60 人、失业 4 人、非劳动力 36 人，劳动力为 `60 + 4 = 64` 人，失业率为 `4 ÷ 64 × 100% = 6.25%`，参与率为 `64 ÷ 100 × 100% = 64%`。若摩擦性失业率为 3%、结构性失业率为 2%（两者与实际失业率一样，都以劳动力为分母、以百分比计），自然失业率为两者之和 5%；实际失业率高出自然失业率 `6.25% - 5% = 1.25` 个百分点，这一差值可视为周期性失业。以上数字均为教学假设，不是统计数据。

| 项目 | 数值（人数或百分比） |
| --- | ---: |
| 成年人口 | 100 人 |
| 就业 | 60 人 |
| 失业 | 4 人 |
| 非劳动力 | 36 人 |
| 劳动力 | 64 人 |
| 失业率 | 6.25% |
| 劳动参与率 | 64% |

<figure>
  <svg role="img" aria-labelledby="fig-lab-title fig-lab-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-lab-title">成年人口分为就业、失业与非劳动力</title>
    <desc id="fig-lab-desc">一条代表一百人的水平堆叠条：就业六十人占前段，失业四人占中段极窄的一段，非劳动力三十六人占后段。前两段合起来标注为劳动力六十四人。</desc>
    <line x1="60" y1="140" x2="380" y2="140" stroke="var(--border)" stroke-width="2"></line>
    <rect x="60" y="80" width="192" height="44" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="252" y="80" width="12.8" height="44" fill="var(--gold)"></rect>
    <rect x="264.8" y="80" width="115.2" height="44" fill="var(--accent)" opacity="0.3"></rect>
    <line x1="60" y1="66" x2="264.8" y2="66" stroke="var(--muted)" stroke-width="1.5"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">成年人口 = 100 人（教学假设，每 1 人 3.2 像素）</text>
      <text x="72" y="106">就业 60</text>
      <text x="216" y="58">劳动力 64</text>
      <text x="270" y="106">非劳动力 36</text>
      <text x="246" y="170">失业 4（金色段）</text>
      <text x="60" y="190">失业率 = 4 ÷ 64 = 6.25%；劳动参与率 = 64 ÷ 100 = 64%</text>
    </g>
  </svg>
  <figcaption>图 1：100 名成年人分为就业 60、失业 4 与非劳动力 36，前两段构成劳动力 64。段长严格按每人 3.2 像素绘制，因此 4 人的失业段几乎不可见——这正是失业率的分母是劳动力而不是全体人口时会出现的情形。人数为教学假设。</figcaption>
</figure>

## 常见误解

**没有工作就是失业。** 只有可以工作并正在积极寻找的人才计为失业，否则属于非劳动力 [1][3]。

**失业率下降说明就业改善。** 也可能是失业者停止寻找、退出劳动力，使分母缩小 [1]。

**失业率可以降到零。** 摩擦性和结构性失业长期存在，自然失业率大于零 [2]。

**各国失业率可以直接比较。** 定义、调查方式和覆盖范围不同，数字不可直接并列 [3]。

### 决策单：失业率、劳动力、劳动参与率 怎么放进同一张表

这张单子不为《就业与失业》复述定义，而是把“失业率”“劳动力”“劳动参与率”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，失业率的哪一种变化会让劳动参与率改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住失业率的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和劳动力的边界在哪里？“没有工作就是失业”这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写劳动力与劳动参与率的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-014｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-014｜最后写反证。若失业率上升而劳动参与率没有按预期变化，可能是劳动力被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-014｜再把制度放回来。失业率不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-014｜如果只能保留一行，就保留劳动参与率的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-014｜这张单子不是一次性作业。每读到一个新数字，就回到“失业率”或“劳动参与率”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-014｜存档时把《就业与失业》的“失业率”与“劳动参与率”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-014｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 边界算例：退出劳动力的人会不会让失业率下降

成年人口 100 人，就业 60 人、失业 4 人、非劳动力 36 人，失业率为 4 ÷ 64 = 6.25%，参与率为 64%。若 2 名失业者放弃找工作、退出劳动力，就业和失业变为 60 和 2，劳动力 62，失业率降到 3.23%，参与率降到 62%；失业率下降不是因为有 2 人找到了工作，而是因为分母缩小。若这 2 人重新进入劳动力并仍在找工作，失业率升到 6 ÷ 66 = 9.09%。

反转条件是“退出是暂时的”：如果退出者只是短暂观望，随后重新入职，当前的低失业率会被后续数据修正。边界在于，U-3 只数“正在找且找不到”的人，U-6 还会把因经济原因做兼职的人和 marginally attached 纳入；拿 U-3 下降解释劳动力市场全面改善，会把“退出”写成“就业改善”。

以上数字均为教学假设，不是统计数据。

## 关联

- 先修：GDP 与国民经济核算（ECO-011）。
- 进一步阅读：数据单位与统计口径（RES-001）、宏观情景分析（INV-006）。
- 术语表把“失业率”的定义主文指向本文；其分母口径（劳动力，不是总人口）见上文“直觉”。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

失业率的分母是劳动力，不是总人口；退出劳动力队伍会降低失业率，却不代表就业变好。劳动参与率、就业人口比和 U-6 等广义指标要一起看。自然失业率是估算，不是固定常数；结构性错配、技能退化和需求不足可能同时存在。判断政策效果，要看失业持续时间、工资增长和职位空缺，而不是只看一个月的失业率。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">就业与失业：机制链</title>
    <desc id="fig-batch-chain-desc">就业与失业 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">就业与失业：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">失业率衡量失业人数占</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">劳动力的比例，分母是…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">失业率衡量失业人数</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">占劳动力的比例，分</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">母是劳动力而不是总</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人口；它不反映退出</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">劳动力的人，也不反…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：就业者指正在从</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">事有酬工作的人…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：就业者指正在</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">从事有酬工作的人</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；失业者指没有工作</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、可以工作并正在积</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">极寻找工作的人…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">沿用上例：就业 60</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">人、失业 4 人、非劳…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">沿用上例：就业 60</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人、失业 4</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人、非劳动力 36</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人，劳动力为 60 +</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">4 = 64 人，失业率…</text>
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
  <figcaption>图 2：就业与失业的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">就业与失业：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">就业与失业：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">统计口径。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">没有工作就是失业。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：就业与失业的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">就业与失业：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">就业与失业：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">失业率衡量失业人数占劳动</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">力的比例，分母是劳动力而…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">统计口径。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">没有工作就是失业。</text>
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
  <figcaption>图 4：就业与失业的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-014-unemployment-5-zh-t wbf-eco-014-unemployment-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-014-unemployment-5-zh-t">失业率（ILO 模拟估计）：五国（1991—2025）</title>
<desc id="wbf-eco-014-unemployment-5-zh-d">世界银行收录的国际劳工组织模拟估计失业率，占劳动力百分比；1991—2025 年五国完整年度观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 53.2,215.3 64.4,210.8 75.5,207.9 86.7,206.5 97.9,204.8 109.1,203.3 120.2,203.1 131.4,203.0 142.6,202.8 153.8,195.3 164.9,189.1 176.1,184.4 187.3,185.6 198.5,185.2 209.6,186.5 220.8,187.6 232.0,184.2 243.2,182.4 254.4,185.1 265.5,184.8 276.7,184.4 287.9,184.1 299.1,183.7 310.2,183.4 321.4,184.6 332.6,185.9 343.8,188.1 354.9,184.6 366.1,178.5 377.3,184.8 388.5,178.8 399.6,183.1 410.8,184.2 422.0,183.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,153.3 53.2,143.5 64.4,151.9 75.5,162.8 86.7,169.4 97.9,172.2 109.1,178.5 120.2,185.3 131.4,189.4 142.6,192.6 153.8,182.2 164.9,167.5 176.1,164.6 187.3,171.1 198.5,177.3 209.6,183.8 220.8,183.8 232.0,167.5 243.2,118.9 254.4,113.6 265.5,123.2 276.7,135.5 287.9,145.2 299.1,162.1 310.2,174.6 321.4,180.3 332.6,187.5 343.8,193.9 354.9,197.1 366.1,135.7 377.3,173.6 388.5,197.4 399.6,197.6 410.8,192.2 422.0,189.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,174.1 53.2,160.0 64.4,141.0 75.5,126.3 86.7,134.3 97.9,125.0 109.1,110.4 120.2,111.4 131.4,124.5 142.6,137.6 153.8,139.6 164.9,129.7 176.1,111.6 187.3,98.3 198.5,91.8 209.6,104.6 220.8,126.2 232.0,143.4 243.2,138.1 254.4,149.9 265.5,164.9 276.7,173.3 287.9,174.1 299.1,178.8 310.2,183.9 321.4,191.0 332.6,195.6 343.8,201.1 354.9,204.2 366.1,194.2 377.3,198.2 388.5,204.6 399.6,205.5 410.8,200.9 422.0,196.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,141.5 53.2,141.4 64.4,141.2 75.5,142.2 86.7,142.5 97.9,143.0 109.1,142.4 120.2,142.1 131.4,142.3 142.6,142.2 153.8,141.9 164.9,140.9 176.1,141.6 187.3,142.1 198.5,142.8 209.6,142.7 220.8,142.6 232.0,141.7 243.2,141.6 254.4,141.6 265.5,141.9 276.7,141.4 287.9,141.0 299.1,141.3 310.2,141.7 321.4,141.9 332.6,141.7 343.8,141.3 354.9,157.3 366.1,138.4 377.3,159.2 388.5,181.0 399.6,190.1 410.8,190.1 422.0,189.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,152.1 53.2,149.3 64.4,164.1 75.5,156.4 86.7,149.2 97.9,136.0 109.1,122.4 120.2,106.4 131.4,92.7 142.6,96.0 153.8,99.4 164.9,99.5 176.1,92.1 187.3,107.5 198.5,100.7 209.6,112.8 220.8,118.5 232.0,132.7 243.2,116.6 254.4,130.6 265.5,142.4 276.7,147.0 287.9,149.5 299.1,153.9 310.2,128.9 321.4,86.3 332.6,69.4 343.8,75.8 354.9,81.4 366.1,56.7 377.3,64.2 388.5,119.2 399.6,137.2 410.8,153.3 422.0,164.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">14.6 % 劳动力</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.5 % 劳动力</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">德国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">印度</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">巴西</text>
</svg>
  <figcaption>图 5：失业率（ILO 模拟估计）：五国（1991—2025）。单位：% 劳动力；样本：1991—2025 年5国完整年度序列，共 35 个年度观测（中国、美国、德国、印度、巴西）；数据来源：World Bank Open Data（SL.UEM.TOTL.ZS），见来源[3]；可复算数据表：docs/data-verification/wb-eco-014-unemployment.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-014-youth-unemployment-6-zh-t wbf-eco-014-youth-unemployment-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-014-youth-unemployment-6-zh-t">青年失业率（15—24 岁）：五国（1991—2025）</title>
<desc id="wbf-eco-014-youth-unemployment-6-zh-d">世界银行收录的国际劳工组织模拟估计青年失业率，1991—2025 年五国完整年度序列，共 35 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,210.4 53.2,209.9 64.4,205.0 75.5,201.4 86.7,199.3 97.9,196.9 109.1,194.7 120.2,194.0 131.4,193.3 142.6,192.8 153.8,184.6 164.9,178.0 176.1,173.0 187.3,174.4 198.5,173.9 209.6,175.1 220.8,175.9 232.0,171.7 243.2,169.3 254.4,171.6 265.5,170.5 276.7,169.2 287.9,168.1 299.1,166.7 310.2,165.5 321.4,166.3 332.6,167.3 343.8,172.7 354.9,165.5 366.1,151.5 377.3,153.3 388.5,137.2 399.6,130.8 410.8,134.5 422.0,129.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,145.4 53.2,139.7 64.4,146.0 75.5,152.2 86.7,154.8 97.9,155.5 109.1,160.2 120.2,167.3 131.4,171.1 142.6,175.5 153.8,166.8 164.9,156.6 176.1,153.6 187.3,157.6 198.5,161.5 209.6,167.3 220.8,167.0 232.0,150.7 243.2,117.0 254.4,111.0 265.5,118.7 276.7,126.2 287.9,130.9 299.1,146.1 310.2,158.7 321.4,167.3 332.6,175.8 343.8,180.2 354.9,181.9 366.1,135.6 377.3,172.4 388.5,183.8 399.6,184.9 410.8,178.0 422.0,175.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,209.7 53.2,210.4 64.4,205.1 75.5,202.6 86.7,198.1 97.9,193.5 109.1,194.1 120.2,186.4 131.4,175.3 142.6,175.9 153.8,173.2 164.9,169.9 176.1,168.9 187.3,173.4 198.5,179.5 209.6,182.4 220.8,185.5 232.0,189.4 243.2,176.0 254.4,174.2 265.5,182.2 276.7,182.9 287.9,193.0 299.1,196.6 310.2,202.5 321.4,205.0 332.6,208.6 343.8,215.3 354.9,213.4 366.1,208.1 377.3,207.9 388.5,209.9 399.6,212.1 410.8,213.4 422.0,213.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,202.2 53.2,198.9 64.4,186.9 75.5,177.7 86.7,181.2 97.9,173.0 109.1,165.6 120.2,171.8 131.4,178.3 142.6,180.7 153.8,186.1 164.9,175.4 176.1,163.1 187.3,149.1 198.5,131.5 209.6,146.2 220.8,157.4 232.0,163.7 243.2,161.0 254.4,167.4 265.5,178.0 276.7,183.7 287.9,185.8 299.1,187.3 310.2,189.3 321.4,191.1 332.6,193.3 343.8,197.2 354.9,199.8 366.1,185.5 377.3,194.0 388.5,198.4 399.6,198.6 410.8,194.5 422.0,192.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,98.0 53.2,97.5 64.4,96.8 75.5,97.4 86.7,97.9 97.9,98.5 109.1,98.0 120.2,97.7 131.4,98.0 142.6,97.9 153.8,96.3 164.9,93.9 176.1,93.3 187.3,92.3 198.5,91.4 209.6,88.9 220.8,86.1 232.0,82.2 243.2,79.0 254.4,75.9 265.5,73.5 276.7,70.0 287.9,67.6 299.1,65.9 310.2,64.1 321.4,62.2 332.6,59.6 343.8,56.7 354.9,78.4 366.1,66.2 377.3,93.5 388.5,115.4 399.6,130.6 410.8,129.5 422.0,127.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">27.8 % 劳动力（15—24 岁）</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.9 % 劳动力（15—24 岁）</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：青年失业率（15—24 岁）：五国（1991—2025）。单位：% 劳动力（15—24 岁）；样本：1991—2025 年5国完整年度序列，共 35 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SL.UEM.1524.ZS），见来源[12]；可复算数据表：docs/data-verification/wb-eco-014-youth-unemployment.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-014-female-unemployment-7-zh-t wbf-eco-014-female-unemployment-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-014-female-unemployment-7-zh-t">女性失业率：五国（1991—2025）</title>
<desc id="wbf-eco-014-female-unemployment-7-zh-d">世界银行收录的国际劳工组织模拟估计女性失业率，1991—2025 年五国完整年度序列，共 35 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 53.2,215.3 64.4,210.3 75.5,207.1 86.7,205.5 97.9,203.7 109.1,202.0 120.2,201.8 131.4,201.7 142.6,201.5 153.8,193.1 164.9,186.3 176.1,181.1 187.3,182.5 198.5,182.0 209.6,183.4 220.8,184.7 232.0,181.0 243.2,179.0 254.4,181.9 265.5,181.6 276.7,181.2 287.9,180.8 299.1,180.4 310.2,180.0 321.4,181.4 332.6,182.8 343.8,185.3 354.9,181.4 366.1,174.6 377.3,181.5 388.5,174.8 399.6,179.6 410.8,180.9 422.0,180.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,138.6 53.2,127.1 64.4,134.8 75.5,144.0 86.7,150.8 97.9,154.4 109.1,161.5 120.2,169.6 131.4,174.6 142.6,178.9 153.8,169.1 164.9,151.9 176.1,151.1 187.3,155.7 198.5,161.1 209.6,169.5 220.8,171.8 232.0,155.4 243.2,108.4 254.4,98.5 265.5,101.1 276.7,111.2 287.9,125.9 299.1,143.9 310.2,159.7 321.4,166.6 332.6,175.2 343.8,183.6 354.9,187.7 366.1,102.9 377.3,159.1 388.5,187.6 399.6,190.5 410.8,182.2 422.0,177.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,212.4 53.2,212.1 64.4,204.1 75.5,199.1 86.7,193.9 97.9,191.0 109.1,192.0 120.2,181.1 131.4,172.4 142.6,171.7 153.8,167.6 164.9,160.7 176.1,164.9 187.3,173.2 198.5,176.8 209.6,182.0 220.8,184.9 232.0,183.3 243.2,166.7 254.4,169.9 265.5,178.0 276.7,179.8 287.9,186.3 299.1,192.0 310.2,196.9 321.4,201.5 332.6,204.9 343.8,212.3 354.9,213.4 366.1,206.9 377.3,207.0 388.5,210.1 399.6,210.6 410.8,210.3 422.0,211.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,135.3 53.2,104.8 64.4,85.4 75.5,67.7 86.7,80.0 97.9,80.7 109.1,63.0 120.2,65.7 131.4,87.2 142.6,104.4 153.8,113.2 164.9,105.4 176.1,86.3 187.3,72.1 198.5,56.7 209.6,68.6 220.8,95.4 232.0,114.2 243.2,118.4 254.4,134.3 265.5,150.2 276.7,158.8 287.9,163.0 299.1,169.4 310.2,177.0 321.4,185.6 332.6,192.9 343.8,200.3 354.9,203.5 366.1,189.8 377.3,196.0 388.5,200.8 399.6,201.1 410.8,196.2 422.0,191.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,114.6 53.2,114.4 64.4,114.2 75.5,115.3 86.7,115.7 97.9,116.2 109.1,115.6 120.2,115.3 131.4,115.5 142.6,115.4 153.8,115.1 164.9,114.0 176.1,114.7 187.3,115.3 198.5,116.0 209.6,116.0 220.8,115.8 232.0,114.8 243.2,114.6 254.4,114.7 265.5,115.0 276.7,114.5 287.9,114.0 299.1,114.3 310.2,114.7 321.4,115.0 332.6,114.8 343.8,114.4 354.9,143.7 366.1,131.6 377.3,155.8 388.5,170.2 399.6,179.7 410.8,179.1 422.0,178.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">11.7 % 女性劳动力</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.4 % 女性劳动力</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：女性失业率：五国（1991—2025）。单位：% 女性劳动力；样本：1991—2025 年5国完整年度序列，共 35 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SL.UEM.TOTL.FE.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-eco-014-female-unemployment.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbd-eco-014-youth-total-ratio-8-zh-t wbd-eco-014-youth-total-ratio-8-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbd-eco-014-youth-total-ratio-8-zh-t">青年失业率相对总体失业率的倍数：五国（1991—2025）</title>
<desc id="wbd-eco-014-youth-total-ratio-8-zh-d">青年失业率除以总体失业率，数值高于 1 表示青年失业率高于总体；两项序列均为 ILO 模型估计（modeled ILO estimate）。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,165.4 53.2,163.9 64.4,162.1 75.5,160.1 86.7,158.1 97.9,156.3 109.1,154.8 120.2,153.4 131.4,152.1 142.6,151.2 153.8,150.9 164.9,150.9 176.1,151.0 187.3,151.0 198.5,151.0 209.6,150.7 220.8,149.9 232.0,149.1 243.2,148.3 254.4,147.3 265.5,145.9 276.7,144.6 287.9,143.1 299.1,141.7 310.2,140.1 321.4,138.9 332.6,138.1 343.8,143.0 354.9,137.6 366.1,127.2 377.3,116.3 388.5,104.0 399.6,82.6 410.8,85.6 422.0,77.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,157.4 53.2,161.8 64.4,159.6 75.5,153.8 86.7,147.9 97.9,144.5 109.1,140.7 120.2,139.3 131.4,137.5 142.6,138.6 153.8,144.5 164.9,153.1 176.1,153.1 187.3,149.3 198.5,144.9 209.6,142.4 220.8,141.9 232.0,145.2 243.2,162.6 254.4,161.8 265.5,160.5 276.7,156.1 287.9,150.5 299.1,146.9 310.2,145.3 321.4,148.7 332.6,149.9 343.8,145.0 354.9,140.9 366.1,165.0 377.3,167.0 388.5,144.4 399.6,146.3 410.8,144.5 422.0,144.1"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,147.3 53.2,155.7 64.4,156.0 75.5,162.9 86.7,160.2 97.9,157.2 109.1,158.2 120.2,162.4 131.4,157.3 142.6,160.0 153.8,161.5 164.9,164.0 176.1,159.8 187.3,155.4 198.5,159.0 209.6,157.7 220.8,155.3 232.0,166.2 243.2,166.8 254.4,164.7 265.5,166.1 276.7,162.7 287.9,174.1 299.1,170.2 310.2,178.0 321.4,176.9 332.6,177.0 343.8,185.2 354.9,174.7 366.1,175.2 377.3,174.6 388.5,173.5 399.6,179.8 410.8,180.4 422.0,179.4"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,210.2 53.2,215.3 64.4,212.2 75.5,210.7 86.7,210.1 97.9,207.1 109.1,207.7 120.2,212.2 131.4,212.0 142.6,207.8 153.8,212.1 164.9,207.0 176.1,205.1 187.3,200.5 198.5,191.0 209.6,195.3 220.8,192.5 232.0,186.9 243.2,188.0 254.4,185.6 265.5,184.6 276.7,183.8 287.9,186.0 299.1,182.8 310.2,179.5 321.4,171.9 332.6,168.3 343.8,165.6 354.9,164.8 366.1,155.2 377.3,164.7 388.5,160.6 399.6,158.8 410.8,159.8 422.0,165.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,121.0 53.2,120.6 64.4,120.2 75.5,119.4 86.7,119.5 97.9,119.4 109.1,119.7 120.2,119.8 131.4,119.8 142.6,119.9 153.8,118.6 164.9,117.6 176.1,115.9 187.3,114.2 198.5,112.3 209.6,109.8 220.8,107.1 232.0,104.5 243.2,101.4 254.4,98.1 265.5,95.1 276.7,92.3 287.9,90.6 299.1,88.4 310.2,85.9 321.4,83.5 332.6,81.3 343.8,78.9 354.9,71.9 366.1,93.3 377.3,86.4 388.5,63.4 399.6,60.0 410.8,58.0 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4 倍</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.7 倍</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 8：青年失业率相对总体失业率的倍数：五国（1991—2025）。单位：倍；样本：5国（中国、美国、日本、德国、印度）1991—2025 年完整年度序列，共 35 个年度观测；计算口径：青年失业率（SL.UEM.1524.ZS，15—24 岁）除以总体失业率（SL.UEM.TOTL.ZS）；数据来源：World Bank Open Data（SL.UEM.1524.ZS、SL.UEM.TOTL.ZS），见来源[12][3]；可复算数据表：docs/data-verification/wb-eco-014-youth-total-ratio.csv；两项序列均为 ILO 模型估计。</figcaption>
</figure>

## 练习

1. **概念辨别：** 一名全职学生没有工作也不找工作，属于哪一类？
2. **计算：** 就业 90 人、失业 10 人、非劳动力 50 人，且这三类人构成全部成年人口。求失业率与劳动参与率。
3. **适用条件：** 为什么失业率下降可能并不代表劳动力市场改善？
4. 用本文的框架说明「失业率」与「劳动力」之间的因果链，并给出一个可观察指标。
5. 结合《就业与失业》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **概念迁移。** 把《就业与失业》中“失业率”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
7. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“失业率”相关来源是否真的支持原句，一项查反事实是否可证伪。
8. **来源复核（高阶）。** 在《就业与失业》中，核心来源[1]《Principles of Economics 3e, 21.1 How Economists Define and Compute Unemployment Rate》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：GDP 与国民经济核算（ECO-011）。请结合《就业与失业》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《就业与失业》的核心概念，并写出一个前提条件或适用边界。
11. **条件判断。** 《就业与失业》「适用条件」第 1 条是：统计口径。 只有在调查期内没有工作、可以工作并积极寻找工作的人，才计为失业 [1][3]。 请说明它为什么必要，并举出一个不满足它时的反例或后果。

<details>
<summary>参考答案</summary>

**1.** 非劳动力。失业要求可以工作并正在积极寻找 [1]。

**2.** 劳动力为 `90 + 10 = 100` 人，成年人口为 `90 + 10 + 50 = 150` 人；失业率为 `10 ÷ 100 × 100% = 10%`；参与率为 `100 ÷ 150 × 100% ≈ 66.67%`。

**3.** 失业者可能停止寻找而退出劳动力，分子和分母同时下降；人口结构变化也会改变参与率，因此需要结合就业人数和参与率判断。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 21.1 How Economists Define and Compute Unemployment Rate》（https://openstax.org/books/principles-economics-3e/pages/21-1-how-economists-define-and-compute-unemployment-rate，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：GDP 与国民经济核算（ECO-011）。结合本文的核心内容：就业者指正在从事有酬工作的人 [1]；失业者指没有工作、可以工作并正在积极寻找工作的人 [1][3]；两者之和构成劳动力 [1]。 作答时还应写出边界或反例：统计口径。 只有在调查期内没有工作、可以工作并积极寻找工作的人，才计为失业 [1][3]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：就业者指正在从事有酬工作的人 [1]；失业者指没有工作、可以工作并正在积极寻找工作的人 [1][3]；两者之和构成劳动力 [1]。 边界或前提：统计口径。 只有在调查期内没有工作、可以工作并积极寻找工作的人，才计为失业 [1][3]。

**11.** 参考答案：统计口径。 只有在调查期内没有工作、可以工作并积极寻找工作的人，才计为失业 [1][3]。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-014-01"></div>

<div data-photo="PH-ECO-014-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 就业者是在工作并取得报酬的人；失业者是没有工作、正在积极寻找工作的人；劳动力等于就业人数加失业人数；失业率 = 失业人数 ÷ 劳动力 × 100；参与率 = 劳动力 ÷ 成年人口 × 100。 |
| [2] OpenStax | 自然失业率长期存在，失业率不会降到零；自然失业率包括摩擦性失业与结构性失业。 |
| [3] World Bank | 失业者指处于工作年龄、没有工作、可以工作并正在寻找工作的人；该指标以劳动力百分比表示，来源为 ILO。 |
| [4] OpenStax | 用于核对本文关于「失业率」与「劳动力」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Labor Force Participation Rate (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Labor Force Participation Rate (%)-Bottom 40 Percent”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Labor Force Participation Rate (%)-Top 60 Percent”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Labor Force Participation Rate (%), Male”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Labor force participation rate for ages 15-24, male (%) (national estimate)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国青年失业率的长期水平与波动；青年失业率通常高于总体失业率，分母是青年劳动力而不是青年人口。 |
| [13] 世界银行 | 用于展示五国女性失业率的长期水平；女性失业率不含退出劳动力的人口，不能单独反映女性就业质量或劳动参与变化。 |

## 来源

正文中的 [1][2][3] 对应以下来源。

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "21.1 How Economists Define and Compute Unemployment Rate." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/21-1-how-economists-define-and-compute-unemployment-rate>（访问日期：2026-10-30）
2. 同上书，"21.4 What Causes Changes in Unemployment over the Long Run." <https://openstax.org/books/principles-economics-3e/pages/21-4-what-causes-changes-in-unemployment-over-the-long-run>（访问日期：2026-10-30）
3. World Bank. "Unemployment, total (% of total labor force) (modeled ILO estimate)." <https://data.worldbank.org/indicator/SL.UEM.TOTL.ZS>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *Labor Force Participation Rate (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Labor.All>（访问日期：2026-12-19）
8. World Bank. *Labor Force Participation Rate (%)-Bottom 40 Percent — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Labor.B40>（访问日期：2026-12-19）
9. World Bank. *Labor Force Participation Rate (%)-Top 60 Percent — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Labor.T60>（访问日期：2026-12-19）
10. World Bank. *Labor Force Participation Rate (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Labor.All>（访问日期：2026-12-19）
11. World Bank. *Labor force participation rate for ages 15-24, male (%) (national estimate) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.TLF.ACTI.1524.MA.NE.ZS>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator SL.UEM.1524.ZS: Unemployment, youth total (% of total labor force ages 15-24) (modeled ILO estimate)*. World Bank. <https://data.worldbank.org/indicator/SL.UEM.1524.ZS>（访问日期：2026-12-21）
13. World Bank. *World Bank Open Data indicator SL.UEM.TOTL.FE.ZS: Unemployment, female (% of female labor force) (modeled ILO estimate)*. World Bank. <https://data.worldbank.org/indicator/SL.UEM.TOTL.FE.ZS>（访问日期：2026-12-21）
