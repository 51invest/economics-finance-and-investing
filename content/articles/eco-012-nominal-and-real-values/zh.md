---
lang: zh-CN
title: 名义值与实际值
slug: nominal-and-real-values
summary: 名义值按当期价格计算，实际值用价格指数剔除通胀；只有实际值才适合比较不同时期的数量变化。
---

## 定义

**名义值**（nominal value）按当期价格计算；**实际值**（real value）用价格指数调整通胀后计算，反映数量或购买力的变化。两者关系为

`实际值 = 名义值 ÷ (价格指数 ÷ 100)` [1]。

GDP 平减指数是名义 GDP 与实际 GDP 之比乘以 100 [1]。价格指数以某个基年为 100，表示当期价格相对基期的水平。同一名义 GDP 在不同年份不可直接比较；只有剥离价格变化后，才能比较实际产出 [3]；比较购买力应使用与消费篮子匹配的价格指数。

## 直觉

月薪从 5,000 元升到 5,250 元，名义增长 5%；同期 CPI 从 100 升到 107，物价上涨 7%。实际工资为 `5,250 ÷ 1.07 ≈ 4,906.54` 元，同比下降约 1.87%。名义数字变大，能买到的东西却变少。价格指数衡量的是一篮子商品的价格水平，而不是某一件商品的价格；判断收入、产出或资产价值是否真的增长，必须区分价格变化和数量变化。

## 正式表达

`实际值_t = 名义值_t ÷ (P_t ÷ 100)`，其中 P_t 为当期价格指数。

`GDP 平减指数 = (名义 GDP ÷ 实际 GDP) × 100`。

通胀率为 `π_t = (P_t ÷ P_{t-1} - 1) × 100%`；实际增长率为 `g_t = (实际值_t ÷ 实际值_{t-1} - 1) × 100%`。基年指数为 100。换基年会改变实际值的水平，但通常不改变其增长率。实际利率近似等于名义利率减通胀率。

## 适用条件

1. **指数口径匹配。** CPI 对应居民消费篮子，GDP 平减指数对应全部国内最终产出，不能混用 [2]。
2. **基年与权重。** 基年会更新，篮子权重和链式加权影响结果。
3. **质量与新商品。** 质量提升、新商品和替代行为可能使指数高估生活成本上升。
4. **相对价格变化。** 统一用总指数平减会掩盖各部门价格差异。
5. **实际值是估计。** 不同指数得到不同实际值，没有唯一答案。

边界说明：“实际利率≈名义利率−通胀率”以及 CPI 可能高估通胀两点不在登记来源的 supports 之内；正文使用的“GDP 平减指数”对应登记来源的表述是 GDP 价格指数，本文按同一指标的不同译名处理，不把它当作来源对该词的原文表述。以上属教科书通识与命名约定，不是登记来源的引证结论。

## 例子与计算

假设第 1 年名义 GDP 为 1,200 亿元，第 2 年为 1,500 亿元；GDP 平减指数分别为 100 和 125。

第 1 年实际 GDP 为 1,200 亿元；第 2 年为 `1,500 ÷ 1.25 = 1,200` 亿元。名义增长 `1,500 ÷ 1,200 - 1 = 25%`，实际增长为 0%。若改用 CPI 而非平减指数，结果可能不同。以上均为教学假设。

| 年份 | 名义 GDP（亿元） | 平减指数 | 实际 GDP（亿元） |
| --- | ---: | ---: | ---: |
| 第 1 年 | 1,200 | 100 | 1,200 |
| 第 2 年 | 1,500 | 125 | 1,200 |

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-nominal-title fig-nominal-desc" viewBox="0 0 440 250" width="100%">
    <title id="fig-nominal-title">名义 GDP 与实际 GDP 的比较</title>
    <desc id="fig-nominal-desc">柱状图比较两个假设年份。名义 GDP 从 1,200 亿元升到 1,500 亿元，实际 GDP 两年都是 1,200 亿元；平减指数从 100 升到 125，名义增长全部来自价格。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="70" y1="230" x2="400" y2="230"></line>
      <line x1="70" y1="230" x2="70" y2="50"></line>
      <line x1="70" y1="174" x2="400" y2="174" stroke-dasharray="3 3"></line>
      <line x1="70" y1="118" x2="400" y2="118" stroke-dasharray="3 3"></line>
      <line x1="70" y1="61" x2="400" y2="61" stroke-dasharray="3 3"></line>
    </g>
    <rect x="110" y="95" width="40" height="135" fill="var(--accent)"></rect>
    <rect x="155" y="95" width="40" height="135" fill="var(--gold)"></rect>
    <rect x="250" y="61" width="40" height="169" fill="var(--accent)"></rect>
    <rect x="295" y="95" width="40" height="135" fill="var(--gold)"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="55" y="234">0</text>
      <text x="40" y="178">500</text>
      <text x="34" y="122">1,000</text>
      <text x="34" y="65">1,500</text>
      <text x="130" y="244">第 1 年</text>
      <text x="270" y="244">第 2 年</text>
      <text x="110" y="88" fill="var(--accent)">1,200</text>
      <text x="250" y="54" fill="var(--accent)">1,500</text>
      <text x="155" y="88" fill="var(--gold)">1,200</text>
      <text x="295" y="88" fill="var(--gold)">1,200</text>
      <rect x="300" y="30" width="10" height="10" fill="var(--accent)"></rect>
      <text x="315" y="39">名义</text>
      <rect x="355" y="30" width="10" height="10" fill="var(--gold)"></rect>
      <text x="370" y="39">实际</text>
    </g>
  </svg>
  <figcaption>图 1：名义 GDP 从 1,200 亿元升到 1,500 亿元，但按平减指数 125 计算，实际 GDP 两年均为 1,200 亿元。图为教学假设，不是真实统计数据。</figcaption>
</figure>

## 图解：工资涨 5%，购买力为什么降了

<figure id="figure-real-wage-gap">
  <svg role="img" aria-labelledby="fig-real-wage-title fig-real-wage-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-real-wage-title">名义工资、物价与实际工资的涨幅对比</title>
    <desc id="fig-real-wage-desc">以零线为基准：名义工资从五千涨到五千二百五十，涨幅百分之五；CPI 从一百升到一百零七，涨幅百分之七；实际工资按五千二百五十除以一点零七得四千九百零六点五四，变化为负百分之一点八七。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">工资涨 5%，购买力却降了</text>
    <text x="20" y="43" font-size="9.5" fill="var(--muted)" font-family="inherit">月薪 5,000 → 5,250｜CPI 100 → 107</text>
    <line x1="110" y1="70" x2="110" y2="238" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 4"/>
    <rect x="110" y="92" width="100" height="24" fill="var(--accent)" opacity="0.82"/>
    <rect x="110" y="152" width="140" height="24" fill="var(--gold)" opacity="0.62"/>
    <rect x="72.6" y="212" width="37.4" height="24" fill="var(--down)" opacity="0.72"/>
    <g font-size="9.5" fill="var(--secondary)" font-family="inherit">
      <text x="20" y="84">名义工资 +5.00%</text>
      <text x="20" y="144">物价（CPI）+7.00%</text>
      <text x="20" y="204">实际工资 −1.87%</text>
    </g>
    <g font-size="10" font-weight="600" fill="var(--text)" font-family="inherit">
      <text x="218" y="108">5,250</text>
      <text x="258" y="168">CPI 107</text>
      <text x="120" y="228">4,906.54</text>
    </g>
    <text x="20" y="252" font-size="9.5" fill="var(--muted)" font-family="inherit">实际工资 = 5,250 ÷ 1.07 = 4,906.54；按 5,000 比较，变化 −1.87%。</text>
    <text x="20" y="272" font-size="9.2" fill="var(--muted)" font-family="inherit">名义涨幅 5%，物价涨幅 7%，所以购买力没有跟着名义数字一起上升。</text>
  </svg>
  <figcaption>图 2：月薪 5,000 元升到 5,250 元是名义增长 5%；CPI 从 100 升到 107 是物价上涨 7%。实际工资 5,250 ÷ 1.07 ≈ 4,906.54 元，按基期 5,000 元比较下降约 1.87%。数字为教学假设，不是真实工资或 CPI 数据。</figcaption>
</figure>

## 常见误解

**名义增长等于实际增长。** 只有价格指数不变时才相等。

**实际值总低于名义值。** 只有当价格指数高于 100 时才如此。

**CPI 与 GDP 平减指数相同。** 两者覆盖范围和权重不同。

**用 CPI 调整工资就完全恢复购买力。** 还要看税收、住房和家庭消费篮子。

## 判读清单

实际值比较还要注意“指数基期”陷阱：以不同基期重算，增长率可能变化；链式加权会因产品结构变化而调整权重。做历史比较时，应同时报告名义值、平减指数和实际值，并注明基期；只给一个实际增长率，读者无法判断价格因素被如何处理。


### 决策单：名义值、实际值、价格指数 怎么放进同一张表

这张单子不为《名义值与实际值》复述定义，而是把“名义值”“实际值”“价格指数”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，名义值的哪一种变化会让价格指数改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住名义值的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和实际值的边界在哪里？“名义增长等于实际增长”这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写实际值与价格指数的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-012｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-012｜最后写反证。若名义值上升而价格指数没有按预期变化，可能是实际值被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-012｜再把制度放回来。名义值不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-012｜如果只能保留一行，就保留价格指数的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-012｜这张单子不是一次性作业。每读到一个新数字，就回到“名义值”或“价格指数”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-012｜存档时把《名义值与实际值》的“名义值”与“价格指数”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-012｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 边界算例：同一名义增速，实际增速可以相反

A 地名义 GDP 从 1,200 增至 1,500 亿元，平减指数从 100 升至 125，实际 GDP 仍为 1,200 亿元，实际增速 0%。B 地名义 GDP 从 1,400 增至 1,650 亿元，平减指数从 100 升至 150，实际 GDP 为 1,100 亿元，实际增速为 -21.4%（1,100 ÷ 1,400 - 1）。按名义看 B 地增长 17.9%，按实际看 B 地反而收缩；只用名义增速排名会把 B 地排在 A 地前面，结论正好相反。

反转条件是“价格指数口径不同”：若 A 地用 GDP 平减指数、B 地用 CPI，而 B 地进口价格上涨更快，两个实际值就不能直接比较。边界在于，实际值剔除的是价格变化，不是质量变化；新产品、规格升级和免费服务会让“同一篮子”本身发生变化。

以上数字均为教学假设，指数只用于演示口径。

## 关联

- 先修：GDP 与国民经济核算（ECO-011）。
- 相关：实际收益与购买力（INV-003）、指数化对数与增长率（RES-006）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

名义值与实际值的区别，不是“扣不扣通胀”这么简单，而是“用哪个价格指数、对谁扣”。GDP 平减指数覆盖全部国内产出，CPI 只覆盖居民消费篮子，PPI 覆盖出厂价；同一年的名义增长 8%，用不同平减指数可能得到完全不同的实际增长。比较跨期数据时，还要注意基期、链式加权和产品结构变化。一个可复现的做法是：先明确比较对象，再选匹配的价格指数，最后报告名义值、实际值和所用平减指数三个数，避免只给一个“实际”标签。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">名义值与实际值：机制链</title>
    <desc id="fig-batch-chain-desc">名义值与实际值 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">名义值与实际值：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">名义值按当期价格计算</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">，实际值用价格指数剔…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名义值按当期价格计</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">算，实际值用价格指</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数剔除通胀；只有实</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">际值才适合区分不同</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时期的数量变化。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：名义值（nomina</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">l value）按当期价格…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：名义值（nomin</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">al value）按当期</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格计算；实际值（r</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">eal value）用价格</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数调整通胀后计算…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设第 1 年名义</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 为 1,200…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设第 1 年名义</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 为 1,200</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">亿元，第 2 年为</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1,500 亿元；GDP</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">平减指数分别为…</text>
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
  <figcaption>图 3：名义值与实际值的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">名义值与实际值：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">名义值与实际值：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数口径匹配。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名义增长等于实际增长。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：名义值与实际值的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">名义值与实际值：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">名义值与实际值：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名义值按当期价格计算，实</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">际值用价格指数剔除通胀…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数口径匹配。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名义增长等于实际增长。</text>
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
  <figcaption>图 5：名义值与实际值的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-012-deflator-6-zh-t wbf-eco-012-deflator-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-012-deflator-6-zh-t">GDP 平减指数年变动率：五国（1961—2025）</title>
<desc id="wbf-eco-012-deflator-6-zh-d">世界银行 GDP 平减指数年度变动率，1961—2025 年五国完整年度序列，共 65 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,92.5 47.9,191.5 53.9,207.7 59.8,193.2 65.8,185.2 71.7,200.9 77.6,185.5 83.6,181.9 89.5,215.3 95.4,207.8 101.4,186.5 107.3,190.3 113.3,189.5 119.2,189.0 125.1,198.1 131.1,191.4 137.0,183.8 142.9,180.0 148.9,167.6 154.8,166.6 160.8,175.6 166.7,191.7 172.6,183.3 178.6,159.0 184.5,125.0 190.4,160.7 196.4,158.1 202.3,112.8 208.3,135.3 214.2,153.9 220.1,147.5 226.1,137.9 232.0,92.9 237.9,57.8 243.9,102.8 249.8,148.9 255.8,180.2 261.7,196.1 267.6,198.7 273.6,177.2 279.5,176.6 285.4,186.6 291.4,173.7 297.3,145.8 303.3,166.6 309.2,164.9 315.1,139.8 321.1,140.2 327.0,191.4 332.9,146.1 338.9,139.1 344.8,175.3 350.8,176.0 356.7,183.8 362.6,189.9 368.6,181.3 374.5,164.1 380.4,168.5 386.4,182.3 392.3,187.4 398.3,162.0 404.2,178.3 410.1,194.1 416.1,195.7 422.0,196.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,182.1 47.9,182.8 53.9,183.8 59.8,181.1 65.8,178.4 71.7,172.1 77.6,170.5 83.6,162.7 89.5,158.8 95.4,156.9 101.4,158.1 107.3,162.9 113.3,155.5 119.2,132.8 125.1,131.1 131.1,155.3 137.0,150.8 142.9,145.5 148.9,137.3 154.8,132.6 160.8,129.8 166.7,151.0 172.6,165.6 178.6,167.6 184.5,170.4 190.4,177.8 196.4,174.8 202.3,168.1 208.3,165.5 214.2,166.7 220.1,169.0 226.1,176.1 232.0,175.5 237.9,177.0 243.9,177.3 249.8,179.0 255.8,179.7 261.7,183.6 267.6,181.7 273.6,176.2 279.5,176.3 285.4,180.8 291.4,178.1 297.3,173.5 303.3,170.6 309.2,170.9 315.1,173.3 321.1,178.4 327.0,186.8 332.9,183.0 338.9,177.5 344.8,178.8 350.8,179.8 356.7,179.6 362.6,184.8 368.6,184.7 374.5,179.3 380.4,176.0 386.4,180.2 392.3,182.1 398.3,161.4 404.2,145.0 410.1,167.0 416.1,174.8 422.0,172.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,140.6 47.9,163.7 53.9,155.3 59.8,156.5 65.8,157.7 71.7,158.8 77.6,155.4 83.6,159.1 89.5,162.2 95.4,78.7 101.4,158.0 107.3,154.7 113.3,108.9 119.2,56.7 125.1,144.5 131.1,139.2 137.0,147.3 142.9,161.1 148.9,173.1 154.8,155.8 160.8,172.1 166.7,179.7 172.6,184.2 178.6,182.2 184.5,183.1 190.4,180.6 196.4,192.4 202.3,187.6 208.3,177.0 214.2,174.6 220.1,171.4 226.1,179.7 232.0,187.0 237.9,189.0 243.9,194.9 249.8,191.4 255.8,190.3 261.7,192.0 267.6,199.5 273.6,198.6 279.5,197.3 285.4,199.8 291.4,202.2 297.3,198.9 303.3,199.2 309.2,196.9 315.1,197.1 321.1,196.6 327.0,193.8 332.9,203.0 338.9,200.9 344.8,195.9 350.8,191.9 356.7,179.6 362.6,177.4 368.6,187.0 374.5,190.7 380.4,191.6 386.4,185.8 392.3,182.9 398.3,191.1 404.2,186.7 410.1,161.4 416.1,170.2 422.0,168.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,158.2 47.9,165.3 53.9,170.4 59.8,171.2 65.8,166.1 71.7,168.8 77.6,180.6 83.6,177.3 89.5,163.7 95.4,141.6 101.4,141.7 107.3,161.6 113.3,150.2 119.2,143.9 125.1,154.3 131.1,169.5 137.0,170.8 142.9,168.0 148.9,163.2 154.8,155.7 160.8,163.9 166.7,161.3 172.6,172.7 178.6,178.0 184.5,177.1 190.4,171.5 196.4,182.6 202.3,179.9 208.3,172.2 214.2,168.9 220.1,170.9 226.1,156.6 232.0,166.4 237.9,178.3 243.9,179.0 249.8,187.8 255.8,189.9 261.7,186.4 267.6,187.1 273.6,193.0 279.5,181.6 285.4,181.1 291.4,182.3 297.3,183.4 303.3,187.3 309.2,188.0 315.1,178.9 321.1,184.7 327.0,178.0 332.9,186.3 338.9,182.9 344.8,181.5 350.8,178.0 356.7,178.8 362.6,179.7 368.6,182.7 374.5,181.4 380.4,178.8 386.4,178.0 392.3,178.8 398.3,173.4 404.2,151.9 410.1,144.6 416.1,170.8 422.0,171.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,177.0 47.9,162.4 53.9,137.0 59.8,135.7 65.8,137.3 71.7,105.3 77.6,135.3 83.6,175.2 89.5,169.3 95.4,180.7 101.4,156.5 107.3,120.9 113.3,75.9 119.2,83.4 125.1,201.4 131.1,152.3 137.0,154.5 142.9,174.9 148.9,89.4 154.8,116.6 160.8,121.0 166.7,138.6 172.6,135.7 178.6,139.7 184.5,144.4 190.4,147.0 196.4,130.7 202.3,137.7 208.3,136.4 214.2,122.1 220.1,102.2 226.1,133.0 232.0,127.2 237.9,126.5 243.9,132.4 249.8,142.0 255.8,149.1 261.7,139.2 267.6,171.0 273.6,167.3 279.5,170.1 285.4,166.9 291.4,165.9 297.3,153.9 303.3,154.6 309.2,136.7 315.1,146.0 321.1,131.6 327.0,145.4 332.9,123.0 338.9,134.5 344.8,139.7 350.8,150.9 356.7,169.3 362.6,176.1 368.6,169.9 374.5,165.2 380.4,165.8 386.4,175.3 392.3,159.8 398.3,137.0 404.2,172.4 410.1,168.3 416.1,177.7 422.0,186.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">22.8 %/年</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-5.8 %/年</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1961</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：GDP 平减指数年变动率：五国（1961—2025）。单位：%/年；样本：1961—2025 年5国完整年度序列，共 65 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NY.GDP.DEFL.KD.ZG），见来源[7]；可复算数据表：docs/data-verification/wb-eco-012-deflator.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** 下列哪项按当期价格计算？A. 名义 GDP；B. 实际 GDP；C. 不变价 GDP；D. 实际工资。
2. **计算：** 名义工资从 6,000 元升到 6,300 元，CPI 从 100 升到 108。实际工资及其变化率是多少？
3. **适用条件：** 为什么 CPI 可能高估生活成本上升？
4. 用本文的框架说明「名义值」与「实际值」之间的因果链，并给出一个可观察指标。
5. 结合《名义值与实际值》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **概念迁移。** 把《名义值与实际值》中“名义值”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
7. **回源核对。** 回到来源[1]《Principles of Economics 3e, 19.2 Adjusting Nominal Values to Real Values》，找出正文关于“名义值”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《名义值与实际值》中哪一个结论需要重写。
8. **来源复核（高阶）。** 在《名义值与实际值》中，核心来源[1]《Principles of Economics 3e, 19.2 Adjusting Nominal Values to Real Values》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：GDP 与国民经济核算（ECO-011）。请结合《名义值与实际值》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《名义值与实际值》的核心概念，并写出一个前提条件或适用边界。
11. **条件判断。** 《名义值与实际值》「适用条件」第 1 条是：指数口径匹配。 CPI 对应居民消费篮子，GDP 平减指数对应全部国内最终产出，不能混用 [2]。 请说明它为什么必要，并举出一个不满足它时的反例或后果。

<details>
<summary>参考答案</summary>

**1.** A。其余三项都经过价格指数调整。

**2.** 实际工资为 `6,300 ÷ 1.08 ≈ 5,833.33` 元；变化率为 `5,833.33 ÷ 6,000 - 1 ≈ -2.78%`。

**3.** 消费者会用降价商品替代涨价商品，新商品进入篮子需要时间，质量改进也难以完全计价；这些因素可能使固定篮子指数高估生活成本上升。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 19.2 Adjusting Nominal Values to Real Values》（https://openstax.org/books/principles-economics-3e/pages/19-2-adjusting-nominal-values-to-real-values，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：GDP 与国民经济核算（ECO-011）。结合本文的核心内容：名义值（nominal value）按当期价格计算；实际值（real value）用价格指数调整通胀后计算，反映数量或购买力的变化。 作答时还应写出边界或反例：指数口径匹配。 CPI 对应居民消费篮子，GDP 平减指数对应全部国内最终产出，不能混用 [2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：名义值（nominal value）按当期价格计算；实际值（real value）用价格指数调整通胀后计算，反映数量或购买力的变化。 边界或前提：指数口径匹配。 CPI 对应居民消费篮子，GDP 平减指数对应全部国内最终产出，不能混用 [2]。

**11.** 参考答案：指数口径匹配。 CPI 对应居民消费篮子，GDP 平减指数对应全部国内最终产出，不能混用 [2]。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-012-01"></div>

<div data-photo="PH-ECO-012-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 名义值按当期实际价格计量，实际值经通胀调整；实际 GDP = 名义 GDP ÷ (价格指数 ÷ 100)；GDP 平减指数 = 名义 GDP ÷ 实际 GDP × 100。 |
| [2] U.S. Bureau of Economic Analysis | GDP 价格指数衡量在美国生产的商品和服务所支付价格的变化；GDP 平减指数是与该指数非常接近的价格指标。 |
| [3] World Bank | 按不变价表示的 GDP 已经调整价格变化，用于比较不同时期的实际产出，而不是当期价格下的名义规模。 |
| [4] OpenStax | 用于核对本文关于「名义值」与「实际值」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Inflation, GDP deflator (annual %)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Inflation, GDP deflator: linked series (annual %)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“GDP deflator (base year varies by country)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“GDP deflator: linked series (base year varies by country)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Imports of goods and services (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "19.2 Adjusting Nominal Values to Real Values." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/19-2-adjusting-nominal-values-to-real-values>（访问日期：2026-10-30）
2. U.S. Bureau of Economic Analysis. "Prices & Inflation." <https://www.bea.gov/data/prices-inflation>（访问日期：2026-10-30）
3. World Bank. "GDP (constant 2015 US$)." <https://data.worldbank.org/indicator/NY.GDP.MKTP.KD>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *Inflation, GDP deflator (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.DEFL.KD.ZG>（访问日期：2026-12-19）
8. World Bank. *Inflation, GDP deflator: linked series (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.DEFL.KD.ZG.AD>（访问日期：2026-12-19）
9. World Bank. *GDP deflator (base year varies by country) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.DEFL.ZS>（访问日期：2026-12-19）
10. World Bank. *GDP deflator: linked series (base year varies by country) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.DEFL.ZS.AD>（访问日期：2026-12-19）
11. World Bank. *Imports of goods and services (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.IMP.GNFS.ZS>（访问日期：2026-12-19）
