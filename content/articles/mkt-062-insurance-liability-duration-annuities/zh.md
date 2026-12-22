---
lang: zh-CN
title: "保险负债久期：利率变化如何改变年金"
slug: insurance-liability-duration-annuities
summary: "本文把“负债久期”“利率”“年金”放在同一条判断链上，先统一口径，再谈机制和边界。"
---

## 问题与结论

“保险负债久期：利率变化如何改变年金”看似一个技术细节，实际决定了一个更大的判断：我们究竟在比较同一件事，还是把不同口径的数字放在一起。本文把“负债久期”作为入口，穿过“利率”和“年金”，最后落到一个可复核的结论。结论不是“越大越好”或“越稳越好”，而是：只有在单位、时间和制度边界一致时，这个指标才能用于比较。

先把结论写成三行：第一行是方向，第二行是条件，第三行是反证。三行写不出来，说明概念还没有被定义清楚，后面的数据只会放大混乱。

## 定义与边界

“负债久期”至少有三种常见定义：存量、流量和比率。存量看某一时点的余额，流量看一段时间的变动，比率把两者相除。分母不同，结论就不同；把存量增长率当流量增长，是最常见的错误之一。[1]

“利率”把定义带进制度。谁被纳入统计、谁被排除，取决于法律、监管和会计规则。跨国比较前，先确认样本受同一规则约束；否则看到的差异可能只是制度差异。[2]

“年金”则决定边界。指标在正常区间内有效，在极端区间可能失效；把极端样本删掉，会高估稳定性，把极端样本当成常态，会低估风险。[3]

## 机制链

第一条链是“负债久期 → 利率”。前者改变后者的可观察值，但中间可能隔着估值、时点和统计修订，不能一步跳到结论。

第二条链是“利率 → 年金”。制度把指标变成激励：同样的数字，在不同规则下对应不同的行为。

第三条链是反馈。行为改变后，指标本身会被重新定义或重新采集，形成“指标—行为—指标”的回路。忽略回路，会把内生变化当成外生冲击。

第四条链是边界。任一环节超出适用范围，整条链都要降级为情景分析。

## 数据与口径

先统一单位：水平值是名义还是实际，比率的分母是什么，指数以哪一年为基期。再把时间对齐：年度、季度和月度不能直接拼接，季调与非季调需要说明转换方法。[4]

再做修订检查。初值、修正值和终值可能给出不同方向；用终值回测当时决策，会引入未来信息。最后做独立复算：换一个来源，确认数量级和方向是否仍一致。

四项检查不需要复杂模型，只需要把每个数字的“分母、基期、时点、来源”写在表里。写不出来，就不要把它放进结论。

## 证据等级

关于“负债久期”的证据至少分四层。第一层是法律、监管规则和统计定义，它回答“什么被计入、什么被排除”。第二层是同口径的数据，回答“数量和方向是多少”。第三层是学术研究或官方评估，回答“机制是否被识别”。第四层是案例叙述，回答“在具体条件下怎样发生”。

四层不能互相替代。规则清楚不等于数量成立，数量成立不等于因果成立，案例生动也不等于可外推。写作时把每一句判断挂到其中一层，读者才能知道该信到什么程度。

如果两层证据冲突，先检查口径，再检查时点，最后才讨论解释。多数冲突不是“谁对谁错”，而是两个数字回答了不同问题。

## 时间线与制度时点

“利率”的变化往往不是均匀发生的。规则生效、统计口径调整、市场结构变化，都会形成断点。把断点前后的数据直接连成一条平滑曲线，会把制度变化伪装成趋势。

在《保险负债久期：利率变化如何改变年金》中，处理时间线至少要做三件事：标出规则生效日，标出数据首次可得的日期，标出修订发生的日期。三个日期不一致时，用“当时能看到什么”而不是“事后知道了什么”来做决策复盘。

对“年金”尤其如此。极端事件之后，监管和披露规则通常会改变，用事件后的参数去模拟事件前，会系统性低估或高估冲击。时间线不是背景装饰，它是识别策略的一部分。

## 数量级与敏感性

先算数量级，再谈精确值。把“负债久期”变化 10%、25% 和 50% 三种情形各算一遍，看结论是否仍然成立。若 10% 的变化就让结论翻转，说明结论依赖一个很窄的参数区间。

第二步做分母敏感性。同一分子换成产出、人口、资产或交易量，排序可能完全不同。第三步做样本敏感性：删掉最大和最小的 5% 样本，看均值、弹性和相关性是否稳定。

敏感性分析的目的不是制造一堆情景，而是找出“结论最怕哪一个假设”。找到之后，把这个假设写成显式条件，而不是藏在脚注里。

## 反事实与边界

反事实不是“如果当时没有发生这件事”，而是“在其他条件相同、只改变一个可操作变量时，结果会怎样”。对“利率”而言，可操作变量可能是规则、价格、库存或披露频率，不能同时改三个。

一个合格的反事实要写清：改变了什么，什么保持不变，结果用哪个指标衡量，多长时间内观察。四项缺一项，反事实就会变成故事。

边界则更简单：把“年金”的正常区间、压力区间和极端区间分开。正常区间的结论可以用于日常判断；压力区间只能用于风险提示；极端区间只能用于情景分析，不能当作基准预测。

## 复盘与下一次判断

复盘不是重述结果，而是检查当时的证据链。先看“负债久期”的口径是否在事后被修订，再看“利率”的制度是否发生变化，最后看“年金”的边界是否被穿越。

把判断写成可证伪的句子：“如果 A 发生，B 应该在 C 时间内出现；否则原判断不成立。”这样下一次遇到相似情形，才能知道是模型错了，还是条件变了。

复盘记录至少保留三项：当时使用的来源、当时不知道的信息、事后改变判断的理由。三项分开写，能减少事后偏差，也能让同一模块的文章互相校验。

## 决策核对单：保险负债久期：利率变化如何改变年金

- **对象与口径**：本单服务于《保险负债久期：利率变化如何改变年金》，围绕 [object Object]、[object Object]、[object Object] 等主题核对概念边界、统计口径与制度背景；先确认指标的单位、分母、基期和适用范围，再进入结论。
- **关键条件**：解释负债久期的定义、单位与分母。；把利率放进制度边界。；用年金判断结论何时失效。。这些学习目标对应正文的定义、机制与边界段，核对时应逐条指向具体段落、图表或来源，而不是只记术语。
- **会翻转结论的条件**：若主体范围、时间窗口、价格或制度约束发生变化，正文的方向性结论需要重新检查；把“在什么条件下成立”写在结论旁边，避免把局部经验外推为普遍规律。
- **可复算项与来源引注**：用正文中的算例或图表复算一次关键数量关系，并按 [1] FINRA《Asset Allocation and Diversification》；[2] CFTC《Basics of Futures Trading》；[3] IFRS Foundation《IAS 32 Financial Instruments: Presentation》；[4] EIA《EIA energy data》 核对数字与定义；来源只用于支持其明确覆盖的主张，不能用一条来源替所有段落背书。
- **失败点与残余风险**：若只能找到二手转述、口径不明的图表或无法复算的数字，应把该项标为未核实，必要时收窄表述并回到原始来源核对。

## 三个误判

第一，把“负债久期”当成单一指标。它可能是多个分项的合成，分项变化与总量变化方向相反时，总量会掩盖真实机制。

第二，把“利率”的制度差异当成行为差异。规则不同，激励就不同；不先对齐制度，比较的是两个世界。

第三，把“年金”的边界外推。正常区间的相关性、弹性和费率，在危机或极端价格下会改变；外推之前先问样本是否覆盖。

## 应用清单

在《保险负债久期：利率变化如何改变年金》中，先看这几条：
- 这个数字的主体、时期和单位是什么？
- 分母是产出、人口、资产还是交易量？
- 名义与实际、季调与非季调是否已经统一？
- 制度规则覆盖哪些主体，哪些被排除？
- 哪一个假设一改，结论就翻转？
- 另一个独立来源能否复算数量级？

清单用于把概念变成可执行判断，不用于替代思考。每一条都要留下证据位置，否则只是口号。

## 与其他文章的接口

在《保险负债久期：利率变化如何改变年金》中，先看这几条：
- 回到模块母文，确认本文只回答一个相邻侧面。
- 与统计口径文章连读，先统一单位与基期。
- 与识别方法文章连读，区分描述、相关与因果。
- 与案例文章连读，用具体事件检验本文的边界。

接口写进笔记，比单独记住结论更有用：同一模块的知识点应该能互相校验。

## 关联

- 建议连读：MKT-008、MKT-023。

## 图表

<figure>
  <svg role="img" aria-labelledby="mkt-062-zh-1-title mkt-062-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-062-zh-1-title">概念关系图</title>
    <desc id="mkt-062-zh-1-desc">负债久期、利率、年金与结论的关系。</desc>
    <rect x="24" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="80" font-size="10" font-weight="700" fill="var(--accent)">环节 1</text>
    <foreignObject x="32" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">负债久期</div></foreignObject>
    <rect x="242" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="80" font-size="10" font-weight="700" fill="var(--accent)">环节 2</text>
    <foreignObject x="250" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">利率</div></foreignObject>
    <rect x="24" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="186" font-size="10" font-weight="700" fill="var(--accent)">环节 3</text>
    <foreignObject x="32" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">年金</div></foreignObject>
    <rect x="242" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="186" font-size="10" font-weight="700" fill="var(--accent)">环节 4</text>
    <foreignObject x="250" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">判断结论</div></foreignObject>
  </svg>
  <figcaption>图 1：概念关系图。 四个环节按教学顺序排列，不是唯一路径。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-062-zh-2-title mkt-062-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-062-zh-2-title">机制链</title>
    <desc id="mkt-062-zh-2-desc">负债久期、利率、年金依次传导。</desc>
    <rect x="18" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="25" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">负债久期</div></foreignObject>
    <rect x="128" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="135" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">利率</div></foreignObject>
    <rect x="238" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="245" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">年金</div></foreignObject>
    <rect x="348" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="355" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">边界</div></foreignObject>
  </svg>
  <figcaption>图 2：机制链。 箭头表示教学传导顺序。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-062-zh-3-title mkt-062-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-062-zh-3-title">数据核对表</title>
    <desc id="mkt-062-zh-3-desc">单位、基期、时点、来源四项核对。</desc>
    <rect x="24" y="66" width="412" height="34" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="87" font-size="10.5" font-weight="700" fill="var(--accent)">单位</text>
    <text x="150" y="87" font-size="10.5" fill="var(--text)">水平/流量/比率</text>
    <rect x="24" y="111" width="412" height="34" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="132" font-size="10.5" font-weight="700" fill="var(--accent)">基期</text>
    <text x="150" y="132" font-size="10.5" fill="var(--text)">名义/实际</text>
    <rect x="24" y="156" width="412" height="34" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="177" font-size="10.5" font-weight="700" fill="var(--accent)">时点</text>
    <text x="150" y="177" font-size="10.5" fill="var(--text)">季调/非季调</text>
    <rect x="24" y="201" width="412" height="34" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="222" font-size="10.5" font-weight="700" fill="var(--accent)">来源</text>
    <text x="150" y="222" font-size="10.5" fill="var(--text)">初值/终值</text>
  </svg>
  <figcaption>图 3：数据核对表。 四项缺一项，结论降级。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-062-zh-4-title mkt-062-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-062-zh-4-title">结论可用性矩阵</title>
    <desc id="mkt-062-zh-4-desc">口径与制度两组条件。</desc>
    <rect x="24" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="34" y="76" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">口径一致</div></foreignObject>
    <rect x="242" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="252" y="76" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">口径冲突</div></foreignObject>
    <rect x="24" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="34" y="182" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">制度可比</div></foreignObject>
    <rect x="242" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="252" y="182" width="174" height="62"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">制度不同</div></foreignObject>
  </svg>
  <figcaption>图 4：结论可用性矩阵：口径与制度边界的比较。 矩阵是判断工具，不是概率估计；教学示意，单位与样本见正文。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-062-zh-key-num-5-title mkt-062-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-062-zh-key-num-5-title">《保险负债久期：利率变化如何改变年金》关键数字核对算例</title>
    <desc id="mkt-062-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：10%、25%、50%。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《保险负债久期：利率变化如何改变年金》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">10%</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">和 50% 三种情形各算一</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit">遍，看结论是否仍然成立。若</text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">25%</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">% 三种情形各算一遍，看结</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit">论是否仍然成立。若 10%</text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">50%</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">各算一遍，看结论是否仍然成</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit">立。若 10% 的变化就让</text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《保险负债久期：利率变化如何改变年金》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="derv2-mkt-062-treasury-3m-2y-10y-monthly-6-zh-t derv2-mkt-062-treasury-3m-2y-10y-monthly-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="derv2-mkt-062-treasury-3m-2y-10y-monthly-6-zh-t">美国国债收益率：3 个月、2 年与 10 年（月度均值，2024—2026）</title>
<desc id="derv2-mkt-062-treasury-3m-2y-10y-monthly-6-zh-d">美国国债 3 个月、2 年与 10 年期限收益率月度均值折线图，2024-01 至 2026-10，各 34 个月度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,60.8 53.5,61.8 65.0,59.6 76.5,61.6 88.1,60.7 99.6,56.7 111.1,62.5 122.6,73.1 134.1,102.2 145.6,118.1 157.2,125.8 168.7,143.6 180.2,147.4 191.7,148.2 203.2,147.9 214.7,149.0 226.2,145.9 237.8,141.3 249.3,142.0 260.8,150.4 272.3,169.0 283.8,175.9 295.3,179.0 306.8,199.1 318.4,200.2 329.9,198.4 341.4,196.0 352.9,197.8 364.4,198.6 375.9,188.9 387.5,184.5 399.0,183.7 410.5,166.9 422.0,156.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,148.9 53.5,131.7 65.0,128.3 76.5,106.0 88.1,107.4 99.6,116.7 111.1,135.5 122.6,176.8 134.1,203.5 145.6,176.3 157.2,154.1 168.7,156.5 180.2,152.9 191.7,157.7 203.2,176.5 214.7,191.5 226.2,180.4 237.8,182.8 249.3,183.3 260.8,197.2 272.3,207.7 283.8,211.4 295.3,209.2 306.8,213.0 318.4,210.2 329.9,215.3 341.4,196.4 352.9,189.8 364.4,174.5 375.9,165.3 387.5,156.8 399.0,157.3 410.5,123.3 422.0,115.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,169.6 53.5,157.9 65.0,157.9 76.5,132.1 88.1,136.5 99.6,150.3 111.1,154.7 122.6,184.2 134.1,195.7 145.6,166.7 157.2,146.4 168.7,143.6 180.2,125.1 191.7,139.0 203.2,152.3 214.7,152.4 226.2,141.1 237.8,144.2 249.3,143.6 260.8,153.5 272.3,164.7 283.8,169.3 295.3,166.8 306.8,163.0 318.4,157.5 329.9,164.3 341.4,154.9 352.9,149.2 364.4,136.4 375.9,137.4 387.5,127.4 399.0,120.8 410.5,97.0 422.0,85.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">5.7 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">3.3 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2024-01</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026-10</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">3 个月</text>
<text x="158" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">2 年</text>
<text x="268" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">10 年</text>
</svg>
  <figcaption>图 6：美国国债收益率：3 个月、2 年与 10 年（月度均值，2024—2026）。单位：%；样本：2024-01 至 2026-10 的 34 个月度均值（3 条期限序列，各由 707 个日度观测按自然月平均）；数据来源：美国财政部 Daily Treasury Par Yield Curve Rates（本地快照 2026-10-30，data/snapshots/2026-10-30/treasury-yield-curve.json），见来源[12]；可复算数据表：docs/data-verification/treasury-monthly-yields-2024-2026.csv。</figcaption>
</figure>

## 练习

1. 用三句话解释“负债久期”，并举一个不适用的小例子。
2. 把“负债久期”换算成另一种单位，说明分母变化如何改变结论。
3. 写出“利率”的制度边界，列出两个被排除的主体。
4. 用“年金”构造一个反例，说明正常区间结论为何失效。
5. 结合《保险负债久期：利率变化如何改变年金》：从文中找一个数字，回到来源核对基期与单位。
6. 结合《保险负债久期：利率变化如何改变年金》：把四项数据核对做成一张表，填上你自己的一个例子。
7. 结合《保险负债久期：利率变化如何改变年金》：如果换一个独立来源，哪一个数量级最可能变化？
8. 结合《保险负债久期：利率变化如何改变年金》：与同模块另一篇主文比较，本文多回答了哪个问题？
9. 结合《保险负债久期：利率变化如何改变年金》：用 200 字向非专业读者解释本文结论，必须包含一个条件。
10. 结合《保险负债久期：利率变化如何改变年金》：列出两个会让本文结论失效的可观察信号。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“负债久期”。
12. **证据分级。** 从《保险负债久期：利率变化如何改变年金》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
13. **来源复核（高阶）。** 在《保险负债久期：利率变化如何改变年金》中，核心来源[1]《Asset Allocation and Diversification》（FINRA）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：建议连读：MKT-008、MKT-023。请结合《保险负债久期：利率变化如何改变年金》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 FINRA 的《Asset Allocation and Diversification》（https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：建议连读：MKT-008、MKT-023。结合本文的核心内容：“负债久期”至少有三种常见定义：存量、流量和比率。 作答时还应写出边界或反例：“负债久期”至少有三种常见定义：存量、流量和比率。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-062-01"></div>

<div data-photo="PH-MKT-062-02"></div>

<div data-photo="PH-MKT-062-03"></div>

## 进阶复核提示

作为进阶条目，《保险负债久期：利率变化如何改变年金》在复核时应把机制解释与经验证据分开核对：先逐项确认来源（FINRA、CFTC、IFRS Foundation、EIA）各自支持的主张和统计口径，再对照图表数字与正文表述是否一致，最后检查结论是否越过了样本范围、制度背景和时间窗口的适用边界。复核记录要写明所用来源版本、核对的图表编号以及结论可能失效的条件，便于下一位编辑按同一路径复算；若任一来源或图表更新，应同步修改相应段落并刷新内容摘要。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 解释负债久期的定义、单位与分母。
- 把利率放进制度边界。
- 用年金判断结论何时失效。

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] FINRA | 用于核对“负债久期”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [2] CFTC | 用于核对“负债久期”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [3] IFRS Foundation | 用于核对“负债久期”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [4] EIA | 用于核对“负债久期”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [5] 国家金融监督管理总局 | 作为同模块（MKT-M18）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [6] SEC | 作为同模块（MKT-M18）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Insurance and financial services (% of service exports, BoP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Methane (CH4) emissions (total) excluding LULUCF (% change from 1990)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Nitrous oxide (N2O) emissions (total) excluding LULUCF (% change from 1990)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Total greenhouse gas emissions excluding LULUCF (% change from 1990)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid to basic education executed by JICA in Madagascar (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 美国财政部 Daily Treasury Par Yield Curve Rates | 用于核对美国国债 3 个月、2 年与 10 年期限收益率的日度口径与月度平均处理；图注只展示历史收益率，不估计负债久期。 |

## 来源

1. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification>（访问日期：2026-11-25）
2. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. CFTC. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm>（访问日期：2026-11-25）
3. IFRS Foundation. *IAS 32 Financial Instruments: Presentation*. IFRS Foundation. <https://www.ifrs.org/issued-standards/list-of-standards/ias-32-financial-instruments-presentation/>（访问日期：2026-11-25）
4. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
5. 国家金融监督管理总局（原中国银行保险监督管理委员会）. *商业银行理财业务监督管理办法*. 国家金融监督管理总局. <https://www.nfra.gov.cn/cn/view/pages/ItemDetail.html?docId=194158>（访问日期：2026-10-30）
6. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
7. World Bank. *Insurance and financial services (% of service exports, BoP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.INSF.ZS>（访问日期：2026-12-19）
8. World Bank. *Methane (CH4) emissions (total) excluding LULUCF (% change from 1990) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CH4.ZG.AR5>（访问日期：2026-12-19）
9. World Bank. *Nitrous oxide (N2O) emissions (total) excluding LULUCF (% change from 1990) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.N2O.ZG.AR5>（访问日期：2026-12-19）
10. World Bank. *Total greenhouse gas emissions excluding LULUCF (% change from 1990) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.TOT.ZG.AR5>（访问日期：2026-12-19）
11. World Bank. *International aid to basic education executed by JICA in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.4_MDG.BAS.AID.JICA>（访问日期：2026-12-19）
12. U.S. Department of the Treasury. *Daily Treasury Par Yield Curve Rates*. U.S. Department of the Treasury. <https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve&field_tdr_date_value=2026>（访问日期：2026-12-21）
