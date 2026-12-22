---
lang: zh-CN
title: 经济周期
slug: business-cycle
summary: 经济周期是总体经济活动在扩张与收缩之间的交替；衰退从峰到谷，扩张从谷到峰，日期多在事后确定。
---

## 定义

**经济周期**（business cycle）是总体经济活动在扩张与收缩之间的交替。**衰退**（recession）是实际 GDP 的显著下降；**萧条**（depression）是特别漫长且严重的衰退 [1]。**峰**（peak）是衰退开始前的最高点，**谷**（trough）是复苏开始前的最低点；衰退从峰到谷，扩张从谷到峰 [1]。

## 直觉

经济不会沿直线增长。需求冲击、供给冲击、金融条件变化和政策调整会扩散到收入、就业与投资，使产出围绕潜在水平上下波动。衰退时企业减少生产和招聘，失业上升；扩张时相反。周期长度和深度并不固定，历史平均不能当作时间表。

## 正式表达

`g_t = (Y_t ÷ Y_{t-1} - 1) × 100%`，其中 `Y_t` 为剔除价格变化后的实际 GDP，按该统计自身的货币单位计，是一段时期的流量（货币/年）；`g_t` 的单位是 %/年。

`产出缺口 = (Y - Y*) ÷ Y* × 100%`，`Y*` 为潜在产出（估计值）；分母是潜在产出而非实际产出，缺口为负表示实际低于潜在。

衰退幅度 = `Y_谷 ÷ Y_峰 - 1`；回到前峰所需涨幅 = `Y_峰 ÷ Y_谷 - 1`。两者分母不同，所以绝对值不相等。

美国国家经济研究局（NBER）是跟踪美国经济周期的私人研究机构，公布峰与谷日期 [1]；官方结束日期之后，衰退的影响仍可能持续。

## 适用条件

1. **实际 GDP 会被修订。** 初次估计不是最终值 [2]，连续两个季度下降也不自动等于正式衰退；日期由研究机构事后确定。
2. **潜在产出不可直接观测。** 产出缺口依赖模型与估计，事后修订会改变结论。
3. **周期不规则。** 扩张与衰退的长度、幅度不同，不能用固定周期预测下一次转折。
4. **总量掩盖差异。** 全国 GDP 可能上升，而某些地区、行业或家庭仍在收缩。
5. **增长放缓不等于衰退。** 增速下降仍是正增长；衰退要求活动水平显著下降。

边界说明：潜在产出与产出缺口、"连续两个季度负增长即衰退"的经验规则、NBER 的多指标判定，以及"股市通常先于实体经济转折"四点，均不在登记来源的 supports 之内（OpenStax 19.3 复核确认不含 output gap 与 two-quarters 表述）；本文把它们作为教科书通识与经验惯例给出，属方法学表述，不是登记来源的引证结论。

## 例子与计算

假设某经济体实际 GDP 为同一口径的不变价教学假设值（指数形式，第 1 年 = 100，不换算任何币种；只用它的比值算增速与缺口）：

| 年份 | 实际 GDP（教学假设指数） | 同比增速 | 阶段 |
| --- | ---: | ---: | --- |
| 第 1 年 | 100.0 | — | 扩张 |
| 第 2 年 | 102.0 | +2.00% | 峰 |
| 第 3 年 | 100.5 | -1.47% | 谷 |
| 第 4 年 | 101.5 | +1.00% | 复苏 |
| 第 5 年 | 104.0 | +2.46% | 扩张 |

第 3 年衰退幅度为 `100.5 ÷ 102.0 - 1 ≈ -1.47%`；回到第 2 年峰值需要 `102.0 ÷ 100.5 - 1 ≈ +1.49%`。若第 3 年潜在产出为 103.0（同一指数口径），产出缺口为 `(100.5 - 103.0) ÷ 103.0 ≈ -2.43%`。表中同比增速按上一年值计算，四舍五入到小数点后两位；以上均为教学假设，不是统计数据。

## 图表

<figure>
  <svg role="img" aria-labelledby="cycle-title cycle-desc" viewBox="0 0 460 240" width="100%">
    <title id="cycle-title">五年实际 GDP 教学假设路径</title>
    <desc id="cycle-desc">折线依次连接第 1 年至第 5 年的实际 GDP 假设值 100.0、102.0、100.5、101.5、104.0，第 2 年是峰，第 3 年是谷；第 3 年的潜在产出假设值 103.0 用虚线空心圈单独标出，位于该年折线点上方。纵轴刻度为 99、101、103、105，起点不是零。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="50" y1="20" x2="50" y2="190"></line>
      <line x1="50" y1="190" x2="430" y2="190"></line>
      <line x1="50" y1="133.3" x2="430" y2="133.3" stroke-dasharray="3 4"></line>
      <line x1="50" y1="76.7" x2="430" y2="76.7" stroke-dasharray="3 4"></line>
      <line x1="50" y1="20" x2="430" y2="20" stroke-dasharray="3 4"></line>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit" text-anchor="end">
      <text x="44" y="194">99</text>
      <text x="44" y="137">101</text>
      <text x="44" y="81">103</text>
      <text x="44" y="24">105</text>
    </g>
    <polyline fill="none" stroke="var(--secondary)" stroke-width="2.2" points="50,161.7 145,105 240,147.5 335,119.2 430,48.3"></polyline>
    <g fill="var(--secondary)">
      <circle cx="50" cy="161.7" r="3.4"></circle>
      <circle cx="145" cy="105" r="3.4"></circle>
      <circle cx="240" cy="147.5" r="3.4"></circle>
      <circle cx="335" cy="119.2" r="3.4"></circle>
      <circle cx="430" cy="48.3" r="3.4"></circle>
    </g>
    <circle cx="240" cy="76.7" r="4.5" fill="none" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="2 2"></circle>
    <g fill="var(--text)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="145" y="88">峰</text>
      <text x="240" y="170">谷</text>
      <text x="240" y="62">潜在产出</text>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="50" y="208">第 1 年</text>
      <text x="145" y="208">第 2 年</text>
      <text x="240" y="208">第 3 年</text>
      <text x="335" y="208">第 4 年</text>
      <text x="430" y="208">第 5 年</text>
      <text x="240" y="229">纵轴自 99 起，不是零基线</text>
    </g>
  </svg>
  <figcaption>图 1：实际 GDP 教学假设路径，第 2 年为峰、第 3 年为谷，虚线圈是第 3 年的潜在产出假设。数值与「例子与计算」的数据表一致，是示意图而非真实统计。</figcaption>
</figure>

## 常见误解

**连续两个季度负增长就是正式衰退。** 这只是常见经验规则，不是唯一标准；正式日期由研究机构综合判断并在事后公布。

**衰退就是萧条。** 萧条是特别漫长且严重的衰退，没有固定的季度门槛。

**GDP 增速低于趋势就是衰退。** 只要仍为正增长，经济在扩张，只是速度较慢。

**股市下跌就是经济衰退。** 股市反映预期与折现率，可能先于或脱离实体活动。

### 决策单：经济周期、衰退、产出缺口 怎么放进同一张表

这张单子不为《经济周期》复述定义，而是把“经济周期”“衰退”“产出缺口”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，经济周期的哪一种变化会让产出缺口改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住经济周期的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和衰退的边界在哪里？“连续两个季度负增长就是正式衰退”这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写衰退与产出缺口的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-018｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-018｜最后写反证。若经济周期上升而产出缺口没有按预期变化，可能是衰退被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-018｜再把制度放回来。经济周期不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-018｜如果只能保留一行，就保留产出缺口的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-018｜这张单子不是一次性作业。每读到一个新数字，就回到“经济周期”或“产出缺口”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-018｜存档时把《经济周期》的“经济周期”与“产出缺口”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-018｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 边界算例：谷底反弹多少才算“恢复”

实际 GDP 指数从 102.0 降到 100.5，衰退幅度 1.47%；回到前峰需要 102.0 ÷ 100.5 - 1 = 1.49%，不是 1.47%。若第 3 年潜在产出为 103.0，产出缺口为 (100.5 - 103.0) ÷ 103.0 = -2.43%；即使之后回到 102.0，也仍低于潜在产出 1 个百分点左右。若把“连续两个季度负增长”当成衰退定义，而修订后只有一个季度负增长，衰退标签会被撤回。

反转条件是“潜在产出也被下修”：如果潜在产出从 103 降到 101，同样的 100.5 对应的缺口只有 -0.5%，政策判断会从“深度衰退”变成“接近正常”。边界在于，周期日期是事后对峰谷的标记，不是实时预测；用同比增速代替峰谷判断，会把趋势放缓和周期收缩混在一起。

以上数字均为教学假设，不是官方统计。

周期判断还要区分“水平”与“速度”。产出回到前峰，不等于产能利用率、就业和信贷也回到前峰；有些指标滞后，有些指标会因结构变化永久下移。把复苏拆成产出、收入、投资和信心四条线，才能避免用一个总数代替整个周期。

周期政策还要看数据修订与发布时滞，实时判断往往比事后复盘更难。

## 关联

先修 ECO-011（GDP 与国民经济核算）与 ECO-014（就业与失业）；继续阅读 ECO-019（货币政策传导）与 ECO-020（财政政策与乘数）。长期趋势见 ECO-017（增长与生产率）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

经济周期不是“涨一段时间就会跌”的机械规律，而是产出、就业、收入和价格围绕潜在水平的共同波动。衰退的起点和终点由统计机构事后判定，实时数据会被修订；产出缺口是估算，不是观测值。判断周期位置，要同时看生产、就业、订单、库存和信用条件，而不是只看一个季度 GDP。政策反应还会改变周期长度，使历史平均失去预测力。 上述制度与定义可对照公开资料 [3][4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">经济周期：机制链</title>
    <desc id="fig-batch-chain-desc">经济周期 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">经济周期：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">经济周期是总体经济活</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">动在扩张与收缩之间的…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经济周期是总体经济</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">活动在扩张与收缩之</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">间的交替；衰退从峰</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">到谷，扩张从谷到峰</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，阶段多在事后确定…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：经济周期（busin</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ess cycle）是总体经…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：经济周期（bus</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">iness cycle）是总</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">体经济活动在扩张与</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收缩之间的交替。衰</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">退（recession）是…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某经济体实际</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 为同一口径的不…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某经济体实际</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 为同一口径的</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不变价教学假设值（</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数形式，第 1 年</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">= 100，不换算任何…</text>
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
  <figcaption>图 2：经济周期的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">经济周期：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">经济周期：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">实际 GDP 会被修订。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">连续两个季度负增长就是正式衰退。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：经济周期的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">经济周期：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">经济周期：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经济周期是总体经济活动在</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">扩张与收缩之间的交替；衰…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">实际 GDP 会被修订。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">连续两个季度负增长就是正式衰退。</text>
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
  <figcaption>图 4：经济周期的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-018-gdpgr-5-zh-t wbf-eco-018-gdpgr-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-018-gdpgr-5-zh-t">实际 GDP 年增长率：五国周期（1990—2024）</title>
<desc id="wbf-eco-018-gdpgr-5-zh-d">世界银行实际 GDP 年增长率年度序列；1990—2024 年五国完整年度观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,154.0 53.2,169.6 64.4,141.2 75.5,147.2 86.7,137.2 97.9,147.7 109.1,139.2 120.2,133.9 131.4,133.6 142.6,131.2 153.8,136.8 164.9,161.3 176.1,155.4 187.3,146.9 198.5,138.6 209.6,141.5 220.8,146.9 232.0,153.1 243.2,167.9 254.4,189.0 265.5,147.6 276.7,156.5 287.9,150.8 299.1,152.2 310.2,149.0 321.4,145.7 332.6,154.5 343.8,149.5 354.9,145.5 366.1,148.5 377.3,185.1 388.5,120.5 399.6,149.0 410.8,145.8 422.0,146.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,138.0 53.2,95.3 64.4,56.7 75.5,59.6 86.7,66.2 97.9,82.4 109.1,90.6 120.2,95.9 131.4,106.7 142.6,108.1 153.8,101.6 164.9,103.5 176.1,96.4 187.3,89.5 198.5,89.3 209.6,79.0 220.8,69.4 232.0,57.8 243.2,93.0 254.4,95.0 265.5,85.7 276.7,94.6 287.9,107.2 299.1,107.8 310.2,110.3 321.4,114.0 332.6,115.7 343.8,114.8 354.9,115.8 366.1,121.2 377.3,150.4 388.5,101.6 399.6,144.2 410.8,126.3 422.0,129.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,127.6 53.2,128.7 64.4,153.0 75.5,176.5 86.7,148.4 97.9,156.9 109.1,160.7 120.2,154.2 131.4,152.3 142.6,152.1 153.8,146.3 164.9,155.9 176.1,170.6 187.3,173.0 198.5,159.6 209.6,161.9 220.8,138.5 232.0,146.1 243.2,161.8 254.4,212.3 265.5,136.3 276.7,139.2 287.9,164.9 299.1,165.1 310.2,151.2 321.4,154.8 332.6,150.9 343.8,146.0 354.9,159.1 366.1,160.3 377.3,200.4 388.5,137.7 399.6,154.1 410.8,176.7 422.0,168.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,130.4 53.2,142.0 64.4,162.1 75.5,172.8 86.7,161.0 97.9,150.4 109.1,144.7 120.2,158.1 131.4,182.7 142.6,171.5 153.8,145.4 164.9,166.5 176.1,168.1 187.3,158.0 198.5,152.2 209.6,154.3 220.8,156.7 232.0,155.2 243.2,177.9 254.4,215.3 265.5,136.3 276.7,170.3 287.9,155.9 299.1,153.1 310.2,161.7 321.4,154.7 332.6,163.3 343.8,156.0 354.9,162.2 366.1,171.2 377.3,202.4 388.5,140.8 399.6,158.3 410.8,163.1 422.0,170.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,202.9 53.2,160.7 64.4,173.0 75.5,130.2 86.7,122.9 97.9,135.7 109.1,151.5 120.2,142.2 131.4,166.1 142.6,165.1 153.8,134.4 164.9,157.9 176.1,144.8 187.3,159.8 198.5,123.6 209.6,143.7 220.8,137.7 232.0,121.2 243.2,128.8 254.4,169.8 265.5,109.8 276.7,137.6 287.9,153.7 299.1,145.2 310.2,164.8 321.4,196.6 332.6,194.5 343.8,158.4 354.9,154.8 366.1,159.2 377.3,194.5 388.5,131.4 399.6,145.1 410.8,143.4 422.0,142.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">15.9 %/年</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-7.6 %/年</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">中国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">德国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">日本</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">巴西</text>
</svg>
  <figcaption>图 5：实际 GDP 年增长率：五国周期（1990—2024）。单位：%/年；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（美国、中国、德国、日本、巴西）；数据来源：World Bank Open Data（NY.GDP.MKTP.KD.ZG），见来源[13]；可复算数据表：docs/data-verification/wb-eco-018-gdpgr.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** 峰、谷、衰退、扩张分别指什么？
2. **计算：** 实际 GDP（同一口径的教学假设指数，无币种换算）从 200 降到 190，再升到 193。求衰退幅度、反弹幅度，以及产出仍比前峰低多少。
3. **适用条件：** 为什么仅凭两个季度的 GDP 初值不足以判定一次衰退？
4. 用本文的框架说明「经济周期」与「衰退」之间的因果链，并给出一个可观察指标。
5. 结合《经济周期》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“经济周期”相关来源是否真的支持原句，一项查反事实是否可证伪。
7. **图表解读。** 观察图 1“五年实际 GDP 教学假设路径”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
8. **来源复核（高阶）。** 在《经济周期》中，核心来源[1]《Principles of Economics 3e, 19.3 Tracking Real GDP over Time》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修 ECO-011（GDP 与国民经济核算）与 ECO-014（就业与失业）；继续阅读 ECO-019（货币政策传导）与 ECO-020（财政政策与乘数）。长期趋势见 ECO-017（增长与生产率）。请结合《经济周期》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《经济周期》的核心概念，并写出一个前提条件或适用边界。
11. **条件判断。** 《经济周期》「适用条件」第 1 条是：实际 GDP 会被修订。 初次估计不是最终值 [2]，连续两个季度下降也不自动等于正式衰退；日期由研究机构事后确定。 请说明它为什么必要，并举出一个不满足它时的反例或后果。

<details>
<summary>参考答案</summary>

**1.** 峰是衰退开始前的最高点；谷是复苏开始前的最低点；衰退从峰到谷；扩张从谷到峰。

**2.** 衰退幅度为 `190 ÷ 200 - 1 = -5.00%`；反弹幅度为 `193 ÷ 190 - 1 ≈ +1.58%`；仍比前峰低 `193 ÷ 200 - 1 = -3.50%`。

**3.** GDP 初值会被修订，且衰退判定还依赖就业等多项指标与事后日期确认；单看两个季度的初值可能误判。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 19.3 Tracking Real GDP over Time》（https://openstax.org/books/principles-economics-3e/pages/19-3-tracking-real-gdp-over-time，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修 ECO-011（GDP 与国民经济核算）与 ECO-014（就业与失业）；继续阅读 ECO-019（货币政策传导）与 ECO-020（财政政策与乘数）。长期趋势见 ECO-017（增长与生产率）。结合本文的核心内容：经济周期（business cycle）是总体经济活动在扩张与收缩之间的交替。 作答时还应写出边界或反例：实际 GDP 会被修订。 初次估计不是最终值 [2]，连续两个季度下降也不自动等于正式衰退；日期由研究机构事后确定。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：经济周期（business cycle）是总体经济活动在扩张与收缩之间的交替。 边界或前提：实际 GDP 会被修订。 初次估计不是最终值 [2]，连续两个季度下降也不自动等于正式衰退；日期由研究机构事后确定。

**11.** 参考答案：实际 GDP 会被修订。 初次估计不是最终值 [2]，连续两个季度下降也不自动等于正式衰退；日期由研究机构事后确定。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-018-01"></div>

<div data-photo="PH-ECO-018-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 显著的实际 GDP 下降称为衰退，特别漫长且严重的衰退称为萧条；峰是衰退开始前的最高点，谷是复苏开始前的最低点；衰退从峰到谷，扩张从谷到峰；NBER 是跟踪美国经济周期的私人研究机构。 |
| [2] U.S. Bureau of Economic Analysis | GDP 是衡量美国经济活动的综合指标，计量最终商品与服务价值且不重复计算中间投入；GDP 变化是观察经济总体健康程度的常用指标；实际 GDP 已剔除价格变化，历史估计会被修订。 |
| [3] OpenStax | 用于核对本文关于「经济周期」与「衰退」的公开定义或制度背景；正文数字仍为教学假设。 |
| [4] OpenStax | 用于核对本文关于「经济周期」与「衰退」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Claims on central government, etc. (% GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Poverty Gap ($1.90 a day)-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Poverty Gap ($2.50 a day)-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Poverty Gap ($4 a day)-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Poverty Gap ($1.90 a day)-Urban”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Poverty gap at $3.00 a day (2021 PPP) (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国增长波动与共同冲击；年度实际增速反映周期与趋势的混合，不直接等于产出缺口。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "19.3 Tracking Real GDP over Time." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/19-3-tracking-real-gdp-over-time>（访问日期：2026-10-30）
2. U.S. Bureau of Economic Analysis. "Gross Domestic Product." <https://www.bea.gov/data/gdp/gross-domestic-product>（访问日期：2026-10-30）
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.2 Microeconomics and Macroeconomics*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-2-microeconomics-and-macroeconomics
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Claims on central government, etc. (% GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FS.AST.CGOV.GD.ZS>（访问日期：2026-12-19）
8. World Bank. *Poverty Gap ($1.90 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PGap.1.90usd>（访问日期：2026-12-19）
9. World Bank. *Poverty Gap ($2.50 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PGap.2.5usd>（访问日期：2026-12-19）
10. World Bank. *Poverty Gap ($4 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PGap.Poor4uds>（访问日期：2026-12-19）
11. World Bank. *Poverty Gap ($1.90 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PGap.1.90usd>（访问日期：2026-12-19）
12. World Bank. *Poverty gap at $3.00 a day (2021 PPP) (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.POV.GAPS>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator NY.GDP.MKTP.KD.ZG: GDP growth (annual %)*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.MKTP.KD.ZG>（访问日期：2026-12-21）
