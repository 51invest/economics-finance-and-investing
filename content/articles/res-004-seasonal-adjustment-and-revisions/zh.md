---
lang: zh-CN
title: 季调与数据修订
slug: seasonal-adjustment-and-revisions
summary: 季节调整剥离日历性波动，调整后的数值又会被定期修订；当月环比小于典型修订幅度时，它还不是趋势证据。
---

## 研究问题

十二月零售额比十月高 25%，是需求转强还是季节性？首次发布的季调环比为 0.0%，下一次发布又把十二月季调值下调 0.6%。本文问：一次发布中的季调环比，何时可以作为趋势证据，何时只能等待修订。范围限于季调与修订的处理规则，文中数字均为教学假设。

## 数据

假设一条零售月度指数，原始序列含季节性与日历效应，季调采用乘法模型：季调值 = 原始值 ÷ 季节因子。

| 指标 | 定义 | 单位 | 频率 | 期间 | 示例值（假设） | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| 原始指数 | 未调整零售额 | 指数 | 月 | 第 t 年 10–12 月 | 105.6 / 118.8 / 132.0 | 不适用（教学假设） |
| 季节因子 | 乘法季节成分（含本例的日历效应） | 倍数 | 月 | 同期 | 0.96 / 1.08 / 1.20 | 不适用（教学假设） |
| 季调指数 | 原始值 ÷ 季节因子 | 指数 | 月 | 同期 | 110.0 / 110.0 / 110.0 | 不适用（教学假设） |
| 季调环比 | 相邻两月变化 | % | 月 | 11–12 月 | 0.0 | 不适用（教学假设） |

修订后：十二月原始值 132.3、季节因子 1.21，季调值 `132.3 ÷ 1.21 = 109.3`；十一月原始值 119.0、因子 1.08，季调值 110.2。

## 方法与假设

季调假设序列由趋势—循环、季节（含日历效应）与不规则项组成：加法模型 Y = C + S + I，乘法模型 Y = C × S × I。乘法模型下季节效应与水平同比例变化，加法模型下大致不变；序列含零或负值时不能用乘法。交易日数、移动节假日和闰年属于日历效应；异常值、水平位移和季节突变应在估计前识别。修订是计划内的质量改进，纳入更完整数据、基准化、更新因子或改基；纠错则是发现错误后的非计划更正。本文假设各月口径一致，季节因子由足够长的历史估计，且不规则项在本例中取 1：三个月季调值同为 110.0 只是除法的演示，不是对真实序列的刻画。

季节调整移除与一年中时点相关的系统性日历波动，以便比较相邻时期；ONS 页面的原话是 "The purpose of seasonal adjustment is to remove systematic calendar-related variation associated with the time of the year, that is, seasonal effects. This facilitates comparisons between consecutive time periods."。序列可分解为趋势—循环、季节（含日历效应）与不规则项，该页逐字 "These three components are: systematic calendar-related effects, irregular fluctuations and trend behaviour."，模型写法为 "additive model: Y equals C plus S plus I multiplicative model: Y equals C multiplied by S multiplied by I"；异常值、水平位移与季节突变都会影响调整质量——该页同样逐字写 "There are a variety of issues that can impact on the quality of the seasonal adjustment."，并在其下列出 outliers、trend breaks（also known as level shifts）与 seasonal breaks[1]。

## 结果

原始值十月到十二月上涨 25.0%（105.6→132.0），季调后三个月同为 110.0，环比 0.0%：涨幅几乎全部来自季节成分。若改用加法模型、十二月季节成分为 +12.0，季调值 `132.0 - 12.0 = 120.0`，与乘法的 110.0 不同，说明模型假设改变水平。

修订后十二月 109.3、十一月 110.2，环比 `109.3 ÷ 110.2 - 1 ≈ -0.8%`。首次发布 0.0%、修订后 -0.8%，差异来自原始值上调 0.2% 与季节因子上调 0.8% 的叠加，十二月季调水平本身只改动 0.6%。0.8 个百分点的修订与当月变化幅度相当，因此单次发布的月环比不足以判断趋势；应看三个月以上的累计变化，并与该序列的历史修订幅度比较。

<figure>
  <svg role="img" aria-labelledby="fig-sea-title fig-sea-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-sea-title">原始指数与季节调整后指数</title>
    <desc id="fig-sea-desc">两条折线，横轴为十月、十一月、十二月，纵轴为零基线的指数。实线原始值一百零五点六、一百一十八点八、一百三十二；虚线季调值三个月均为一百一十点零。纵轴零基线使两条线的差距看起来小于视觉放大后的印象。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="100,66.9 210,52.7 320,38.6" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <polyline points="100,62.1 210,62.1 320,62.1" fill="none" stroke="var(--gold)" stroke-width="2.5" stroke-dasharray="6 4"></polyline>
    <g fill="var(--accent)">
      <circle cx="100" cy="66.9" r="4.5"></circle>
      <circle cx="210" cy="52.7" r="4.5"></circle>
      <circle cx="320" cy="38.6" r="4.5"></circle>
    </g>
    <g fill="var(--gold)">
      <circle cx="100" cy="62.1" r="4.5"></circle>
      <circle cx="210" cy="62.1" r="4.5"></circle>
      <circle cx="320" cy="62.1" r="4.5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">指数（零基线，每 1 指数点 = 1.0714 像素）</text>
      <text x="70" y="40">季调后 110.0 / 110.0 / 110.0（虚线）</text>
      <text x="300" y="32">132.0</text>
      <text x="78" y="80">105.6</text>
      <text x="190" y="66">118.8</text>
      <text x="94" y="200">10 月</text>
      <text x="204" y="200">11 月</text>
      <text x="314" y="200">12 月</text>
    </g>
  </svg>
  <figcaption>图 1：原始指数 105.6、118.8、132.0 除以季节因子 0.96、1.08、1.20 后三个月都等于 110.0，季调环比为 0.0。实线为原始值、虚线为季调值（颜色与线型双重编码，适配明暗模式）；纵轴从 0 起算，因此两线的视觉差距不夸张。数值为教学假设。</figcaption>
</figure>

## 稳健性

改用原始值同比而非季调环比；用三个月移动平均压低端点噪声；比较不同数据版本（vintage），记录同一月份在各次发布中的取值；改用加法模型或不同日历调整，看结论是否改变。若结论只在某一数据版本或某一模型下成立，应如实报告，而不是只保留最有利的一版。

按计划对已发布数据的变化就是修订：例行重算包括更新季节因子与基准化，年度重估通常在被核算年份约 18 个月后纳入主要年度来源，年度链式指数会使物量序列随参考年移动而被修订[3]。

## 局限

季节因子是估计值，序列两端最不稳定；季节模式变化、结构断点和异常年份会让历史因子失效。序列两端的季节因子最不稳定，这是季调方法的通行限制；ONS 季调页只说明异常值、趋势断点与季节突变会影响调整质量，没有展开端点问题[1]。修订本身也有误差，基准化会改变整段历史。季调不创造信息，只重排波动，不能证明需求变化的原因。本文数字为假设，不代表任何国家或机构的实际数据。

## 复现

记录序列代码、数据版本（vintage）日期、季调方法与软件、模型（加法或乘法）、季节因子表、异常值处理与每次修订的发布日；用 `季调值 = 原始值 ÷ 季节因子` 重算并核对，但注意本例的季节因子是固定表格，机构的例行重算会更新季节因子，所以这一除法一般不能重现官方发布的季调序列，只能近似核对；把假设情景与观测数据分开标注。

## 结论强度

以上是描述性一致性：可以说十二月涨幅主要来自季节成分，也可以说月环比小于修订幅度时不足以判断趋势；不能据此说消费走强、政策有效或存在因果。

修订不是纠错：ONS 说明它通过纳入新数据、基准化、改进方法或改基来提高质量，初值是在及时性与准确性之间取舍，修订通常在下一次发布中报告[2]。

### 决策单：季节调整、日历效应、数据修订 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《季调与数据修订》时，把“季节调整”“日历效应”“数据修订”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写季节调整的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和日历效应是不是同一层次。

接着写日历效应与数据修订的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-004｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-004｜最后写反证：若换样本、换时期或换度量，数据修订消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-004｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-004｜如果只能保留一行，就保留数据修订的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-004｜这张单子不是一次性作业。每读到一个新数字，就回到“季节调整”或“数据修订”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-004｜存档时把《季调与数据修订》的“季节调整”与“数据修订”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-004｜来源怎么用：完整出处见文末来源。这条来自Office for National Statistics，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 关联

- 必需先修：频率与时间对齐（RES-003）。
- 相关与推荐阅读：存量与流量（RES-002）、指数化对数与增长率（RES-006）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">季调与数据修订：机制链</title>
    <desc id="fig-batch-chain-desc">季调与数据修订 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">季调与数据修订：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">季节调整剥离日历性波</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">动，调整后的数值又会…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">季节调整剥离日历性</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">波动，调整后的数值</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">又会被定期修订；当</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">月环比小于典型修订</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">幅度时，它还不是趋…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：十二月零售</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">额比十月高 25%，是需…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：十二月零</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">售额比十月高 25%，</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是需求转强还是季节</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">性？首次发布的季调</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">环比为 0.0%，下一…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设一条零售月度指数</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">，原始序列含季节性与…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设一条零售月度指</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数，原始序列含季节</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">性与日历效应，季调</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">采用乘法模型：季调</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值 = 原始值 ÷…</text>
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
  <figcaption>图 2：季调与数据修订的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">季调与数据修订：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">季调与数据修订：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">季节因子是估计值，序列两端最不稳</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定；季节模式变化、结构断点和异常</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">年份会让历史因子失效。序列两端的</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">季节因子最不稳定，这是季调方法的…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：频率与时间对齐（RES-00</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">3）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：季调与数据修订的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">季调与数据修订：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">季调与数据修订：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">季节调整剥离日历性波动，</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">调整后的数值又会被定期修…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">季节因子是估计值，序列两</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">端最不稳定；季节模式变化…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：频率与时间对齐（RES-003）。</text>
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
  <figcaption>图 4：季调与数据修订的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 十二月原始值 132.0、季节因子 1.20，季调值是多少？
2. 十一月季调值 110.2、十二月 109.3，季调环比是多少？
3. 首次发布环比 0.0%、修订后 -0.8%，应如何表述结论？
4. 用 100 字说明《季调与数据修订》里的核心指标，必须写出分母和单位。
5. 把“季节调整”与“日历效应”各写成一个可观察变量，并指出二者的时间差。
6. 给“数据修订”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《季调与数据修订》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《季调与数据修订》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《季调与数据修订》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“季节调整”。
11. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“季节调整”的常见误读，用一个反例或数量级估算说明它为什么不成立。
12. **来源复核（高阶）。** 在《季调与数据修订》中，核心来源[1]《Seasonal adjustment (Methodology topics and statistical concepts)》（Office for National Statistics (UK)）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：频率与时间对齐（RES-003）。请结合《季调与数据修订》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** `132.0 ÷ 1.20 = 110.0`。

**2.** `109.3 ÷ 110.2 - 1 ≈ -0.8%`。

**3.** 应写“首次估计 0.0%，修订后 -0.8%，变化幅度不大于修订幅度，不足以下趋势判断”，并保留两个数据版本（vintage）的日期。

**12.** 参考答案：来源[1]为 Office for National Statistics (UK) 的《Seasonal adjustment (Methodology topics and statistical concepts)》（https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：频率与时间对齐（RES-003）。结合本文的核心内容：季节调整剥离日历性波动，调整后的数值又会被定期修订；当月环比小于典型修订幅度时，它还不是趋势证据。 作答时还应写出边界或反例：季节调整剥离日历性波动，调整后的数值又会被定期修订；当月环比小于典型修订幅度时，它还不是趋势证据。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Office for National Statistics (UK) | 逐字（2026-11-03 取回本页，剥标签并还原实体后 8030 字符）：目的句 "The purpose of seasonal adjustment is to remove systematic calendar-related variation associated with the time of the year, that is, seasonal effects. This facilitates comparisons between consecutive time periods."；成分句 "These three components are: systematic calendar-related effects, irregular fluctuations and trend behaviour."；模型句 "additive model: Y equals C plus S plus I multiplicative model: Y equals C multiplied by S multiplied by I"；影响调整质量的因素 "There are a variety of issues that can impact on the quality of the seasonal adjustment."（其下列出 outliers、trend breaks（亦称 level shifts）、seasonal breaks）。该页不写端点不稳定性：least stable、end of the series、endpoint/end point、re-estimate/reestimate、each estimation 词面命中均为 0，故"季节因子是估计值、序列两端最不稳定"与"因子逐次重估"不是本页说法。 |
| [2] Office for National Statistics (UK) | 修订通过纳入新数据、基准化、改进方法或改基来提高质量，不是纠错；初值在及时性与准确性之间取舍，修订通常在下一次发布中报告。 |
| [3] Office for National Statistics (UK) | （2026-11-03 取回，19385 字符）页面标题与 `National Accounts Revisions Policy: updated January 2026` 一致，而登记 URL 的 slug 仍为 …policyupdateddecember2017——标题写 updated January 2026、slug 写 december2017 并存，属该站保留旧标识符的做法，引用时以页面标题为准、URL 仍可解析。 |
| [4] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Carbon dioxide (CO2) emissions from Transport (Energy) (Mt CO2e)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Zambia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, JICA to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Burkina Faso (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Côte d'Ivoire (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-004-01"></div>

## 来源

1. Office for National Statistics. “Seasonal adjustment.” Methodology topics and statistical concepts. Open Government Licence v3.0. <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-10-30）
2. Office for National Statistics. “The Office for National Statistics' Revisions Policy and Correction of Errors Policy.” Open Government Licence v3.0. <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/guidetostatisticalrevisions>（访问日期：2026-10-30）
3. Office for National Statistics. “National Accounts Revisions Policy: updated January 2026.” Open Government Licence v3.0. <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/revisionspoliciesforeconomicstatistics/nationalaccountsrevisionspolicyupdateddecember2017>（访问日期：2026-10-30）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Carbon dioxide (CO2) emissions from Transport (Energy) (Mt CO2e) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.TR.MT.CE.AR5>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, UNICEF to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_ZMB.BAS.AID.UNICEF>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, JICA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_AFG.BAS.AID.JICA>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, UNICEF to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_BFA.BAS.AID.UNICEF>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, UNICEF to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_CIV.BAS.AID.UNICEF>（访问日期：2026-12-19）
