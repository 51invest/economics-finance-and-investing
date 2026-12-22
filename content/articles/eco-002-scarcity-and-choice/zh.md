---
lang: zh-CN
title: 稀缺与选择
slug: scarcity-and-choice
summary: 稀缺指想要的多于可得到的，因此必须选择；生产可能性边界把这种取舍变成一条可计算、可比较的边界。
---


## 定义

**稀缺**（scarcity）指人们对商品、服务和资源的需求超过可得到的数量[1]。它不等于暂时缺货，也不等于贫穷，而是任何社会都面对的条件：时间、土地、劳动、资本与技术知识都有限。

因为稀缺，选择不可避免；每次选择都放弃其他选项，被放弃的最佳选项的价值就是**机会成本**（opportunity cost），完整讨论见 ECO-003。

## 直觉

一个农民只有一块地：小麦种得多，玉米就种得少。一个学生只有一个晚上：复习数学或复习英语。一个国家只有有限的医生和病床：平时多留备用能力，疫情时更从容，但平时成本更高。

稀缺也不等于“东西很少”。空气在零价格下可得到的量超过人们想要的量，通常不稀缺；当维持清洁空气需要成本时，它就有了经济意义上的稀缺。

## 正式表达

**生产可能性边界**（production possibilities frontier，PPF）表示在给定资源、技术和时期内可以生产的两种产出的组合：边界上资源被充分且有效利用，边界内还有改进空间，边界外在现有条件下不可实现[2]。

设两种产出为 x 与 y（单位：万件，1 个单位 = 10,000 件），一条假设的边界为：

<div class="formula" role="math" aria-label="y 等于一百减去零点零一乘以 x 的平方">y = 100 - 0.01x²，0 ≤ x ≤ 100</div>

多生产 1 单位 x 的机会成本要分清两种算法：按离散差额算是 y(x) − y(x+1) = 0.02x + 0.01 单位 y（例如 x = 20 时为 0.41），而导数近似 dy/dx = 0.02x 在同一处给出 0.40；两者都随 x 上升，这就是**机会成本递增**：资源并非完全可替换，越转向 x，越要动用原本更适合生产 y 的资源[2]。下文表格按每段 20 单位计平均，即段内 (y(a) − y(b))/(b − a)，得到 0.2、0.6、1.0、1.4、1.8，与逐单位数值不同口径，不可混用。

对单个家庭，本文用标准记号写出预算约束 p_x·x + p_y·y ≤ m：x、y 为两种物品的数量，p_x、p_y 为各自价格，m 为可用于这两项的预算。这是本文的记号约定，本篇所引三条来源都没有写出这一不等式，因此它不作为引用主张；边界斜率 -p_x/p_y 表示以 y 计的一单位 x 的机会成本，相对价格变化改变斜率，收入变化平移边界（同为本文表述）。

## 适用条件

1. **稀缺不同于短缺。** 短缺是特定价格下的市场现象，可能来自价格管制或临时断供；稀缺是资源与欲望的普遍关系。
2. **边界依赖假设。** 资源、技术或时期改变，边界就移动；它是模型，不是统计估计。官方对潜在产出的估计亦然：FRED 说明实际潜在 GDP 是国会预算办公室对资本和劳动力资源高度利用时产出的估计[3]。
3. **两类产出被当作同质。** 现实产品种类极多，二产品模型只保留“取舍”机制。
4. **有效率不等于公平。** 边界上每点都生产有效率，选哪一点涉及分配与价值判断。
5. **稀缺不指定分配方式。** 价格、排队、配给、抽签和惯例都能分配稀缺资源。

## 例子与计算

x = 20 时 y = 96，x = 40 时 y = 84：多生产 20 单位 x 放弃 12 单位 y，平均每单位 0.6 单位 y；从 x = 80 增到 100，平均每单位放弃 1.8 单位 y，是前者的三倍。

图 1 中 A（20，96）、B（40，84）在边界上，C（40，60）在边界内，D（80，60）在边界外。C 表示资源未被充分或有效利用；D 只能靠技术进步或资源增加才可实现。

## 延伸判读

稀缺与选择是一体两面：资源有限才有选择，选择才有机会成本。生产可能性边界把“能生产什么”画成一条曲线，边界内的点是没有充分利用，边界上的点代表当前技术下的极限；选择多一点武器，就少一点黄油。边界本身会随技术和资源变化移动，也会被制度限制。用边界解释选择时，要说明是技术约束、时间约束还是制度约束，不能把“做不到”都归给稀缺。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-ppf-title fig-ppf-desc" viewBox="0 0 420 260" width="100%">
    <title id="fig-ppf-title">假设的生产可能性边界</title>
    <desc id="fig-ppf-desc">横轴为产出 x，纵轴为产出 y，均以万件计、从零到一百。一条向外凸的曲线从纵轴一百降到横轴一百，表示边界。点 A 为二十与九十六，点 B 为四十与八十四，都在边界上；点 C 为四十与六十，在边界内；点 D 为八十与六十，在边界外。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="210" x2="380" y2="210"></line>
      <line x1="60" y1="30" x2="60" y2="210"></line>
      <line x1="60" y1="165" x2="380" y2="165" stroke-dasharray="3 4"></line>
      <line x1="60" y1="120" x2="380" y2="120" stroke-dasharray="3 4"></line>
      <line x1="60" y1="75" x2="380" y2="75" stroke-dasharray="3 4"></line>
      <line x1="140" y1="30" x2="140" y2="210" stroke-dasharray="3 4"></line>
      <line x1="220" y1="30" x2="220" y2="210" stroke-dasharray="3 4"></line>
      <line x1="300" y1="30" x2="300" y2="210" stroke-dasharray="3 4"></line>
    </g>
    <path d="M60,30 Q220,30 380,210" fill="none" stroke="var(--accent)" stroke-width="2.5"></path>
    <circle cx="124" cy="37" r="4" fill="var(--accent)"></circle>
    <circle cx="188" cy="59" r="4" fill="var(--accent)"></circle>
    <circle cx="188" cy="102" r="4" fill="var(--gold)"></circle>
    <circle cx="316" cy="102" r="4" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="52" y="225">0</text>
      <text x="132" y="225">25</text>
      <text x="212" y="225">50</text>
      <text x="292" y="225">75</text>
      <text x="372" y="225">100</text>
      <text x="168" y="245">产出 x（万件）</text>
      <text x="18" y="125" transform="rotate(-90 18 125)">产出 y（万件）</text>
      <text x="132" y="52">A（20，96）</text>
      <text x="196" y="74">B（40，84）</text>
      <text x="196" y="118">C（40，60）</text>
      <text x="296" y="92">D（80，60）</text>
    </g>
  </svg>
  <figcaption>图 1：假设的生产可能性边界 y = 100 - 0.01x²。A、B 在边界上，C 在边界内，D 在边界外。曲线是教学模型，不是任何国家的统计数据。</figcaption>
</figure>

数据表（每段指从上一列增加 20 单位 x）：

| x（万件） | 0 | 20 | 40 | 60 | 80 | 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| y（万件） | 100 | 96 | 84 | 64 | 36 | 0 |
| 每段平均机会成本（单位 y） | — | 0.2 | 0.6 | 1.0 | 1.4 | 1.8 |

## 常见误解

**稀缺就是短缺或贫穷。** 短缺是价格或供给的短期现象，贫穷是收入水平；富裕社会同样面对稀缺。

**零价格的东西不稀缺。** 免费但需排队或限量的东西仍然稀缺，只是用时间而非价格分配。

**边界内的点说明资源没用完。** 也可能是配置错误或技术低效；边界本身也取决于假设。

**机会成本就是花掉的钱。** 机会成本按放弃的次优用途计价，见 ECO-003。

### 决策单：稀缺、选择、生产可能性边界 怎么放进同一张表

这张单子不为《稀缺与选择》复述定义，而是把“稀缺”“选择”“生产可能性边界”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，稀缺的哪一种变化会让生产可能性边界改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住稀缺的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和选择的边界在哪里？“稀缺就是短缺或贫穷”这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写选择与生产可能性边界的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-002｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-002｜最后写反证。若稀缺上升而生产可能性边界没有按预期变化，可能是选择被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-002｜再把制度放回来。稀缺不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-002｜如果只能保留一行，就保留生产可能性边界的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-002｜这张单子不是一次性作业。每读到一个新数字，就回到“稀缺”或“生产可能性边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-002｜存档时把《稀缺与选择》的“稀缺”与“生产可能性边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-002｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 边界算例：边界内的点不一定是“浪费”

仍用 y = 100 - 0.01x²。x = 40 时边界上的 y = 84；若实际组合是 (40, 60)，它比边界少 24 单位 y，落在边界内。这个缺口可以来自三种完全不同的原因：资源没有充分就业、配置效率低、或需求不足导致生产者不愿满负荷生产。只看“点在边界内”，不能判断是哪一种。

先做就业核对。若劳动投入只使用了 90%，那么把就业补到 100% 可能把 y 从 60 提高到接近 84；这时缺口主要是未充分利用资源。若劳动已经充分就业，但企业因为订单不足而闲置产能，那么缺口是需求问题，不是技术效率问题；强行把点推到边界，只会生产出卖不掉的 y。

再看技术变化。若技术进步使边界变为 y = 110 - 0.01x²，x = 40 时边界从 84 升到 94，同样的投入多出 10 单位 y。此时原来在边界上的 (40, 84) 变成边界内；但这不代表原来的生产“浪费”，只是边界移动了。用旧边界评价新产量，会把技术进步误读为效率下降。

| 情景 | x = 40 时的边界 y | 实际 y | 解释 |
| --- | ---: | ---: | --- |
| 初始边界 | 84 | 60 | 资源未充分利用、配置低效或需求不足，需再核对 |
| 劳动就业从 90% 到 100% | 84 | 接近 84 | 缺口主要来自未就业资源 |
| 技术使边界上移 | 94 | 84 | 旧点进入边界内，但这是边界移动，不是浪费 |

边界条件是：边界内不等于无效率，边界外不等于不可能，边界移动不等于行为改变。判断时要同时看投入利用率、需求条件和技术假设；三者不能用一个“效率”标签替代。若把任何边界内的点都写成“资源浪费”，就会把衰退期的需求冲击误诊为供给故障。

## 关联

- 先修：经济学研究什么（ECO-001）。
- 展开：机会成本与沉没成本（ECO-003）、边际与激励（ECO-004）、供给需求与均衡（ECO-005）。
- 经济学分站：[返回经济学分站](../../)
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">稀缺与选择：机制链</title>
    <desc id="fig-batch-chain-desc">稀缺与选择 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺与选择：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺指想要的多于可得</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">到的，因此必须选择…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺指想要的多于可</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">得到的，因此必须选</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">择；生产可能性范围</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把这种取舍变成一条</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可计算、可区分的范…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：稀缺（scarcity</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">）指人们对商品、服务…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：稀缺（scarci</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ty）指人们对商品、</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">服务和资源的需求超</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">过可得到的数量。它</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不等于暂时缺货，也…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">x = 20 时 y =</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">96，x = 40 时 y =…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">x = 20 时 y =</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">96，x = 40 时 y</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">= 84：多生产 20</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位 x 放弃 12</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位 y，平均每单位…</text>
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
  <figcaption>图 2：稀缺与选择的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">稀缺与选择：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺与选择：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺不同于短缺。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺就是短缺或贫穷。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：稀缺与选择的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">稀缺与选择：对象、条件与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺与选择：一张表看对象、条件与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺指想要的多于可得到的</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，因此必须选择；生产可能…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">条件</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺不同于短缺。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺就是短缺或贫穷。</text>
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
  <figcaption>图 4：稀缺与选择的对象、条件与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别：** 下列主要是稀缺还是短缺？A. 台风后叶菜断货两周；B. 无论收入多高，一天只有 24 小时。
2. **计算：** 用 y = 100 - 0.01x²，求 x = 50 时的 y，以及从 x = 40 到 50 的平均机会成本。
3. **适用条件：** 为什么边界上的点都有效率，却不都值得选？
4. 用本文的框架说明「稀缺」与「选择」之间的因果链，并给出一个可观察指标。
5. 结合《稀缺与选择》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **概念迁移。** 把《稀缺与选择》中“稀缺”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
7. **来源对比。** 比较来源[1]《Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
8. **来源复核（高阶）。** 在《稀缺与选择》中，核心来源[1]《Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：经济学研究什么（ECO-001）。请结合《稀缺与选择》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《稀缺与选择》的核心概念，并写出一个前提条件或适用边界。
11. **条件判断。** 《稀缺与选择》「适用条件」第 1 条是：稀缺不同于短缺。 短缺是特定价格下的市场现象，可能来自价格管制或临时断供；稀缺是资源与欲望的普遍关系。 请说明它为什么必要，并举出一个不满足它时的反例或后果。

<details>
<summary>参考答案</summary>

**1.** A 是短缺：临时断供与价格调整；B 是稀缺：时间总量固定。

**2.** y = 100 - 0.01 × 2,500 = 75；x 从 40 到 50，y 从 84 降到 75，放弃 9 单位，平均每单位 0.9 单位 y。

**3.** 有效率只说明不能在不减少一种产出时增加另一种；选哪一点取决于如何评价两种产出与分配，属于价值判断。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?》（https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：经济学研究什么（ECO-001）。结合本文的核心内容：稀缺（scarcity）指人们对商品、服务和资源的需求超过可得到的数量[1]。 作答时还应写出边界或反例：稀缺不同于短缺。 短缺是特定价格下的市场现象，可能来自价格管制或临时断供；稀缺是资源与欲望的普遍关系。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：稀缺（scarcity）指人们对商品、服务和资源的需求超过可得到的数量[1]。 边界或前提：稀缺不同于短缺。 短缺是特定价格下的市场现象，可能来自价格管制或临时断供；稀缺是资源与欲望的普遍关系。

**11.** 参考答案：稀缺不同于短缺。 短缺是特定价格下的市场现象，可能来自价格管制或临时断供；稀缺是资源与欲望的普遍关系。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-002-01"></div>

<div data-photo="PH-ECO-002-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 稀缺指对商品、服务和资源的需求超过可得到的数量，因此必须做出选择。 |
| [2] OpenStax | 生产可能性边界表示取舍，边界斜率为机会成本；边际机会成本随产量增加而上升；边界上为生产有效率，边界内低效，边界外不可达。 |
| [3] Federal Reserve Bank of St. Louis (FRED) | 资源充分利用时的产出上限可以用官方估计表示：潜在实际 GDP 是国会预算办公室对资本和劳动力资源高度利用时产出的估计，属于模型估计而非直接观测。 |
| [4] OpenStax | 用于核对本文关于「稀缺」与「选择」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Wood charcoal production quantity (tonnes)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Wood fuel production quantity (CUM, solid volume units)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Land under barley production (hectares)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Land under cereal production (hectares)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Agriculture production index (1999-2001 = 100)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. OpenStax. *Principles of Economics 3e*, “1.1 What Is Economics, and Why Is It Important?” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important>（访问日期：2026-10-30）
2. OpenStax. *Principles of Economics 3e*, “2.2 The Production Possibilities Frontier and Social Choices.” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/2-2-the-production-possibilities-frontier-and-social-choices>（访问日期：2026-10-30）
3. Federal Reserve Bank of St. Louis. “Real Potential Gross Domestic Product (GDPPOT).” FRED series notes. 许可：FRED terms (cite-only, no republication)。 <https://fred.stlouisfed.org/series/GDPPOT>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.2 Microeconomics and Macroeconomics*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-2-microeconomics-and-macroeconomics
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Wood charcoal production quantity (tonnes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.FRST.PROD.CHAR>（访问日期：2026-12-19）
8. World Bank. *Wood fuel production quantity (CUM, solid volume units) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.FRST.PROD.WOOD>（访问日期：2026-12-19）
9. World Bank. *Land under barley production (hectares) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.BLY.HA>（访问日期：2026-12-19）
10. World Bank. *Land under cereal production (hectares) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.CREL.HA>（访问日期：2026-12-19）
11. World Bank. *Agriculture production index (1999-2001 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.PRD.AGRI.XD>（访问日期：2026-12-19）
