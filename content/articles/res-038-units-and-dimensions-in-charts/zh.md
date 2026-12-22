---
lang: zh-CN
title: "单位与量纲：图表里的尺度陷阱"
slug: units-and-dimensions-in-charts
summary: "本文把“单位”“量纲”“图表尺度”放在同一条判断链上，先统一口径，再谈机制和边界。"
---

## 问题与结论

“单位与量纲：图表里的尺度陷阱”看似一个技术细节，实际决定了一个更大的判断：我们究竟在比较同一件事，还是把不同口径的数字放在一起。本文把“单位”作为入口，穿过“量纲”和“图表尺度”，最后落到一个可复核的结论。结论不是“越大越好”或“越稳越好”，而是：只有在单位、时间和制度边界一致时，这个指标才能用于比较。

先把结论写成三行：第一行是方向，第二行是条件，第三行是反证。三行写不出来，说明概念还没有被定义清楚，后面的数据只会放大混乱。

## 定义与边界

“单位”至少有三种常见定义：存量、流量和比率。存量看某一时点的余额，流量看一段时间的变动，比率把两者相除。分母不同，结论就不同；把存量增长率当流量增长，是最常见的错误之一。[1]

“量纲”把定义带进制度。谁被纳入统计、谁被排除，取决于法律、监管和会计规则。跨国比较前，先确认样本受同一规则约束；否则看到的差异可能只是制度差异。[2]

“图表尺度”则决定边界。指标在正常区间内有效，在极端区间可能失效；把极端样本删掉，会高估稳定性，把极端样本当成常态，会低估风险。[3]

## 机制链

第一条链是“单位 → 量纲”。前者改变后者的可观察值，但中间可能隔着估值、时点和统计修订，不能一步跳到结论。

第二条链是“量纲 → 图表尺度”。制度把指标变成激励：同样的数字，在不同规则下对应不同的行为。

第三条链是反馈。行为改变后，指标本身会被重新定义或重新采集，形成“指标—行为—指标”的回路。忽略回路，会把内生变化当成外生冲击。

第四条链是边界。任一环节超出适用范围，整条链都要降级为情景分析。

## 数据与口径

先统一单位：水平值是名义还是实际，比率的分母是什么，指数以哪一年为基期。再把时间对齐：年度、季度和月度不能直接拼接，季调与非季调需要说明转换方法。[4]

再做修订检查。初值、修正值和终值可能给出不同方向；用终值回测当时决策，会引入未来信息。最后做独立复算：换一个来源，确认数量级和方向是否仍一致。

四项检查不需要复杂模型，只需要把每个数字的“分母、基期、时点、来源”写在表里。写不出来，就不要把它放进结论。

## 证据等级

关于“单位”的证据至少分四层。第一层是法律、监管规则和统计定义，它回答“什么被计入、什么被排除”。第二层是同口径的数据，回答“数量和方向是多少”。第三层是学术研究或官方评估，回答“机制是否被识别”。第四层是案例叙述，回答“在具体条件下怎样发生”。

四层不能互相替代。规则清楚不等于数量成立，数量成立不等于因果成立，案例生动也不等于可外推。写作时把每一句判断挂到其中一层，读者才能知道该信到什么程度。

如果两层证据冲突，先检查口径，再检查时点，最后才讨论解释。多数冲突不是“谁对谁错”，而是两个数字回答了不同问题。

## 时间线与制度时点

“量纲”的变化往往不是均匀发生的。规则生效、统计口径调整、市场结构变化，都会形成断点。把断点前后的数据直接连成一条平滑曲线，会把制度变化伪装成趋势。

在《单位与量纲：图表里的尺度陷阱》中，处理时间线至少要做三件事：标出规则生效日，标出数据首次可得的日期，标出修订发生的日期。三个日期不一致时，用“当时能看到什么”而不是“事后知道了什么”来做决策复盘。

对“图表尺度”尤其如此。极端事件之后，监管和披露规则通常会改变，用事件后的参数去模拟事件前，会系统性低估或高估冲击。时间线不是背景装饰，它是识别策略的一部分。

## 数量级与敏感性

先算数量级，再谈精确值。把“单位”变化 10%、25% 和 50% 三种情形各算一遍，看结论是否仍然成立。若 10% 的变化就让结论翻转，说明结论依赖一个很窄的参数区间。

第二步做分母敏感性。同一分子换成产出、人口、资产或交易量，排序可能完全不同。第三步做样本敏感性：删掉最大和最小的 5% 样本，看均值、弹性和相关性是否稳定。

敏感性分析的目的不是制造一堆情景，而是找出“结论最怕哪一个假设”。找到之后，把这个假设写成显式条件，而不是藏在脚注里。

## 反事实与边界

反事实不是“如果当时没有发生这件事”，而是“在其他条件相同、只改变一个可操作变量时，结果会怎样”。对“量纲”而言，可操作变量可能是规则、价格、库存或披露频率，不能同时改三个。

一个合格的反事实要写清：改变了什么，什么保持不变，结果用哪个指标衡量，多长时间内观察。四项缺一项，反事实就会变成故事。

边界则更简单：把“图表尺度”的正常区间、压力区间和极端区间分开。正常区间的结论可以用于日常判断；压力区间只能用于风险提示；极端区间只能用于情景分析，不能当作基准预测。

## 复盘与下一次判断

复盘不是重述结果，而是检查当时的证据链。先看“单位”的口径是否在事后被修订，再看“量纲”的制度是否发生变化，最后看“图表尺度”的边界是否被穿越。

把判断写成可证伪的句子：“如果 A 发生，B 应该在 C 时间内出现；否则原判断不成立。”这样下一次遇到相似情形，才能知道是模型错了，还是条件变了。

复盘记录至少保留三项：当时使用的来源、当时不知道的信息、事后改变判断的理由。三项分开写，能减少事后偏差，也能让同一模块的文章互相校验。

## 决策核对单：单位与量纲：图表里的尺度陷阱

- **对象与口径**：本单服务于《单位与量纲：图表里的尺度陷阱》，围绕 [object Object]、[object Object]、[object Object] 等主题核对概念边界、统计口径与制度背景；先确认指标的单位、分母、基期和适用范围，再进入结论。
- **关键条件**：解释单位的定义、单位与分母。；把量纲放进制度边界。；用图表尺度判断结论何时失效。。这些学习目标对应正文的定义、机制与边界段，核对时应逐条指向具体段落、图表或来源，而不是只记术语。
- **会翻转结论的条件**：若主体范围、时间窗口、价格或制度约束发生变化，正文的方向性结论需要重新检查；把“在什么条件下成立”写在结论旁边，避免把局部经验外推为普遍规律。
- **可复算项与来源引注**：用正文中的算例或图表复算一次关键数量关系，并按 [1] NIST Physical Measurement Laboratory《SI Units》；[2] Office for National Statistics (UK)《Seasonal adjustment》；[3] NIST《Engineering Statistics Handbook》；[4] OECD《OECD data》 核对数字与定义；来源只用于支持其明确覆盖的主张，不能用一条来源替所有段落背书。
- **失败点与残余风险**：若只能找到二手转述、口径不明的图表或无法复算的数字，应把该项标为未核实，必要时收窄表述并回到原始来源核对。

## 三个误判

第一，把“单位”当成单一指标。它可能是多个分项的合成，分项变化与总量变化方向相反时，总量会掩盖真实机制。

第二，把“量纲”的制度差异当成行为差异。规则不同，激励就不同；不先对齐制度，比较的是两个世界。

第三，把“图表尺度”的边界外推。正常区间的相关性、弹性和费率，在危机或极端价格下会改变；外推之前先问样本是否覆盖。

## 应用清单

在《单位与量纲：图表里的尺度陷阱》中，先看这几条：
- 这个数字的主体、时期和单位是什么？
- 分母是产出、人口、资产还是交易量？
- 名义与实际、季调与非季调是否已经统一？
- 制度规则覆盖哪些主体，哪些被排除？
- 哪一个假设一改，结论就翻转？
- 另一个独立来源能否复算数量级？

清单用于把概念变成可执行判断，不用于替代思考。每一条都要留下证据位置，否则只是口号。

## 与其他文章的接口

在《单位与量纲：图表里的尺度陷阱》中，先看这几条：
- 回到模块母文，确认本文只回答一个相邻侧面。
- 与统计口径文章连读，先统一单位与基期。
- 与识别方法文章连读，区分描述、相关与因果。
- 与案例文章连读，用具体事件检验本文的边界。

接口写进笔记，比单独记住结论更有用：同一模块的知识点应该能互相校验。

## 关联

- 建议连读：RES-005、RES-006。

## 图表

<figure>
  <svg role="img" aria-labelledby="res-038-zh-1-title res-038-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-038-zh-1-title">概念关系图</title>
    <desc id="res-038-zh-1-desc">单位、量纲、图表尺度与结论的关系。</desc>
    <rect x="24" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="80" font-size="10" font-weight="700" fill="var(--accent)">环节 1</text>
    <foreignObject x="32" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">单位</div></foreignObject>
    <rect x="242" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="80" font-size="10" font-weight="700" fill="var(--accent)">环节 2</text>
    <foreignObject x="250" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">量纲</div></foreignObject>
    <rect x="24" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="186" font-size="10" font-weight="700" fill="var(--accent)">环节 3</text>
    <foreignObject x="32" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">图表尺度</div></foreignObject>
    <rect x="242" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="186" font-size="10" font-weight="700" fill="var(--accent)">环节 4</text>
    <foreignObject x="250" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">判断结论</div></foreignObject>
  </svg>
  <figcaption>图 1：概念关系图。 四个环节按教学顺序排列，不是唯一路径。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-038-zh-2-title res-038-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-038-zh-2-title">机制链</title>
    <desc id="res-038-zh-2-desc">单位、量纲、图表尺度依次传导。</desc>
    <rect x="18" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="25" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">单位</div></foreignObject>
    <rect x="128" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="135" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">量纲</div></foreignObject>
    <rect x="238" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="245" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">图表尺度</div></foreignObject>
    <rect x="348" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="355" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">边界</div></foreignObject>
  </svg>
  <figcaption>图 2：机制链。 箭头表示教学传导顺序。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-038-zh-3-title res-038-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-038-zh-3-title">数据核对表</title>
    <desc id="res-038-zh-3-desc">单位、基期、时点、来源四项核对。</desc>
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
  <svg role="img" aria-labelledby="res-038-zh-4-title res-038-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-038-zh-4-title">结论可用性矩阵</title>
    <desc id="res-038-zh-4-desc">口径与制度两组条件。</desc>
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
  <svg role="img" aria-labelledby="res-038-zh-key-num-5-title res-038-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-038-zh-key-num-5-title">《单位与量纲：图表里的尺度陷阱》关键数字核对算例</title>
    <desc id="res-038-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：10%、25%、50%。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《单位与量纲：图表里的尺度陷阱》关键数字核对算例</text>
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
  <figcaption>图 5：《单位与量纲：图表里的尺度陷阱》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-res-038-population-6-zh-t wbf-res-038-population-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-res-038-population-6-zh-t">总人口：五国（1960—2025）</title>
<desc id="wbf-res-038-population-6-zh-d">世界银行总人口年度序列，按百万人换算；1960—2025 年五国完整年度观测，共 66 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,147.5 47.8,148.3 53.7,147.7 59.5,145.8 65.4,144.0 71.2,142.1 77.1,139.8 82.9,137.6 88.8,135.3 94.6,132.8 100.5,130.3 106.3,127.7 112.2,125.3 118.0,123.0 123.8,120.9 129.7,119.1 135.5,117.5 141.4,116.0 147.2,114.6 153.1,113.1 158.9,111.7 164.8,110.3 170.6,108.6 176.5,106.9 182.3,105.4 188.2,103.8 194.0,102.0 199.8,100.0 205.7,98.0 211.5,96.1 217.4,94.2 223.2,92.4 229.1,90.8 234.9,89.2 240.8,87.7 246.6,86.2 252.5,84.8 258.3,83.3 264.2,82.0 270.0,80.8 275.8,79.6 281.7,78.6 287.5,77.6 293.4,76.7 299.2,75.8 305.1,75.0 310.9,74.1 316.8,73.3 322.6,72.6 328.5,71.8 334.3,71.1 340.2,70.2 346.0,69.2 351.8,68.2 357.7,67.2 363.5,66.3 369.4,65.4 375.2,64.4 381.1,63.7 386.9,63.1 392.8,62.7 398.6,62.6 404.5,62.6 410.3,62.8 416.2,62.9 422.0,63.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,203.0 47.8,202.7 53.7,202.3 59.5,202.0 65.4,201.7 71.2,201.5 77.1,201.2 82.9,201.0 88.8,200.7 94.6,200.5 100.5,200.2 106.3,199.9 112.2,199.7 118.0,199.4 123.8,199.2 129.7,199.0 135.5,198.8 141.4,198.5 147.2,198.2 153.1,197.9 158.9,197.7 164.8,197.4 170.6,197.2 176.5,197.0 182.3,196.7 188.2,196.5 194.0,196.2 199.8,196.0 205.7,195.7 211.5,195.5 217.4,195.1 223.2,194.8 229.1,194.4 234.9,194.0 240.8,193.6 246.6,193.2 252.5,192.9 258.3,192.5 264.2,192.2 270.0,191.8 275.8,191.4 281.7,191.1 287.5,190.8 293.4,190.5 299.2,190.2 305.1,189.9 310.9,189.6 316.8,189.3 322.6,188.9 328.5,188.6 334.3,188.3 340.2,188.1 346.0,187.8 351.8,187.5 357.7,187.2 363.5,186.9 369.4,186.6 375.2,186.4 381.1,186.2 386.9,186.0 392.8,185.8 398.6,185.7 404.5,185.5 410.3,185.2 416.2,184.8 422.0,184.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,213.0 47.8,212.9 53.7,212.8 59.5,212.7 65.4,212.6 71.2,212.4 77.1,212.3 82.9,212.2 88.8,212.1 94.6,212.0 100.5,211.8 106.3,211.6 112.2,211.4 118.0,211.2 123.8,211.1 129.7,210.9 135.5,210.8 141.4,210.6 147.2,210.5 153.1,210.4 158.9,210.3 164.8,210.2 170.6,210.1 176.5,210.0 182.3,209.9 188.2,209.8 194.0,209.8 199.8,209.7 205.7,209.6 211.5,209.6 217.4,209.5 223.2,209.5 229.1,209.4 234.9,209.4 240.8,209.3 246.6,209.3 252.5,209.3 258.3,209.2 264.2,209.2 270.0,209.2 275.8,209.1 281.7,209.1 287.5,209.1 293.4,209.0 299.2,209.0 305.1,209.0 310.9,209.0 316.8,209.0 322.6,209.0 328.5,209.0 334.3,209.0 340.2,209.0 346.0,209.1 351.8,209.1 357.7,209.1 363.5,209.1 369.4,209.1 375.2,209.1 381.1,209.2 386.9,209.2 392.8,209.2 398.6,209.3 404.5,209.3 410.3,209.4 416.2,209.5 422.0,209.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,215.3 47.8,215.2 53.7,215.2 59.5,215.1 65.4,215.0 71.2,215.0 77.1,214.9 82.9,214.8 88.8,214.8 94.6,214.7 100.5,214.7 106.3,214.7 112.2,214.6 118.0,214.6 123.8,214.6 129.7,214.6 135.5,214.7 141.4,214.7 147.2,214.7 153.1,214.7 158.9,214.7 164.8,214.7 170.6,214.7 176.5,214.7 182.3,214.7 188.2,214.8 194.0,214.8 199.8,214.7 205.7,214.7 211.5,214.6 217.4,214.6 223.2,214.5 229.1,214.4 234.9,214.4 240.8,214.3 246.6,214.3 252.5,214.3 258.3,214.3 264.2,214.3 270.0,214.3 275.8,214.2 281.7,214.2 287.5,214.2 293.4,214.2 299.2,214.2 305.1,214.2 310.9,214.2 316.8,214.2 322.6,214.3 328.5,214.3 334.3,214.3 340.2,214.5 346.0,214.4 351.8,214.4 357.7,214.4 363.5,214.3 369.4,214.2 375.2,214.2 381.1,214.2 386.9,214.1 392.8,214.1 398.6,214.1 404.5,214.1 410.3,214.1 416.2,214.1 422.0,214.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,173.9 47.8,172.7 53.7,171.5 59.5,170.2 65.4,169.0 71.2,167.7 77.1,166.5 82.9,165.3 88.8,164.0 94.6,162.7 100.5,161.4 106.3,160.0 112.2,158.6 118.0,157.1 123.8,155.5 129.7,153.9 135.5,152.2 141.4,150.5 147.2,148.8 153.1,147.1 158.9,145.2 164.8,143.4 170.6,141.5 176.5,139.5 182.3,137.5 188.2,135.5 194.0,133.5 199.8,131.4 205.7,129.3 211.5,127.1 217.4,125.0 223.2,122.8 229.1,120.6 234.9,118.5 240.8,116.3 246.6,114.1 252.5,111.9 258.3,109.7 264.2,107.5 270.0,105.2 275.8,103.0 281.7,100.7 287.5,98.5 293.4,96.3 299.2,94.1 305.1,91.9 310.9,89.9 316.8,87.8 322.6,85.9 328.5,83.9 334.3,81.8 340.2,79.8 346.0,77.8 351.8,75.9 357.7,74.0 363.5,72.2 369.4,70.4 375.2,68.6 381.1,66.9 386.9,65.2 392.8,63.7 398.6,62.4 404.5,61.1 410.3,59.6 416.2,58.2 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">1575 百万人</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-38.5 百万人</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：总人口：五国（1960—2025）。单位：百万人；样本：1960—2025 年5国完整年度序列，共 66 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.POP.TOTL），见来源[12]；可复算数据表：docs/data-verification/wb-res-038-population.csv。</figcaption>
</figure>

## 练习

1. 用三句话解释“单位”，并举一个不适用的小例子。
2. 把“单位”换算成另一种单位，说明分母变化如何改变结论。
3. 写出“量纲”的制度边界，列出两个被排除的主体。
4. 用“图表尺度”构造一个反例，说明正常区间结论为何失效。
5. 结合《单位与量纲：图表里的尺度陷阱》：从文中找一个数字，回到来源核对基期与单位。
6. 结合《单位与量纲：图表里的尺度陷阱》：把四项数据核对做成一张表，填上你自己的一个例子。
7. 结合《单位与量纲：图表里的尺度陷阱》：如果换一个独立来源，哪一个数量级最可能变化？
8. 结合《单位与量纲：图表里的尺度陷阱》：与同模块另一篇主文比较，本文多回答了哪个问题？
9. 结合《单位与量纲：图表里的尺度陷阱》：用 200 字向非专业读者解释本文结论，必须包含一个条件。
10. 结合《单位与量纲：图表里的尺度陷阱》：列出两个会让本文结论失效的可观察信号。
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“单位”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **证据分级。** 从《单位与量纲：图表里的尺度陷阱》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
13. **来源复核（高阶）。** 在《单位与量纲：图表里的尺度陷阱》中，核心来源[1]《SI Units》（NIST Physical Measurement Laboratory）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：建议连读：RES-005、RES-006。请结合《单位与量纲：图表里的尺度陷阱》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 NIST Physical Measurement Laboratory 的《SI Units》（https://www.nist.gov/pml/owm/metric-si/si-units，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：建议连读：RES-005、RES-006。结合本文的核心内容：“单位”至少有三种常见定义：存量、流量和比率。 作答时还应写出边界或反例：“单位”至少有三种常见定义：存量、流量和比率。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 进阶复核提示

作为进阶条目，《单位与量纲：图表里的尺度陷阱》在复核时应把机制解释与经验证据分开核对：先逐项确认来源（NIST Physical Measurement Laboratory、Office for National Statistics (UK)、NIST、OECD）各自支持的主张和统计口径，再对照图表数字与正文表述是否一致，最后检查结论是否越过了样本范围、制度背景和时间窗口的适用边界。复核记录要写明所用来源版本、核对的图表编号以及结论可能失效的条件，便于下一位编辑按同一路径复算；若任一来源或图表更新，应同步修改相应段落并刷新内容摘要。

## 延伸核对

延伸核对时，可把《单位与量纲：图表里的尺度陷阱》与推荐阅读（RES-005、RES-006）以及主题标签（[object Object]、[object Object]、[object Object]）下的文章交叉对照，检查同一机制在不同制度环境下是否得到一致表述，并把发现的差异记入复核记录。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 解释单位的定义、单位与分母。
- 把量纲放进制度边界。
- 用图表尺度判断结论何时失效。

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] NIST Physical Measurement Laboratory | 用于核对“单位”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [2] Office for National Statistics (UK) | 用于核对“单位”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [3] NIST | 用于核对“单位”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [4] OECD | 用于核对“单位”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [5] National Institute of Standards and Technology | 作为同模块（RES-M05）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [6] OpenStax | 作为同模块（RES-M05）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Completeness of birth registration, urban (%)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Export unit value index (2015 = 100)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Laos, grade 5, Language (proficiency)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Moldova, grade 4, minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CM2, French (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于说明单位与量纲对图表解读的影响：以人、千人、百万人或十亿人计数会得到完全不同的视觉印象，数值本身并未改变。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-038-01"></div>

## 来源

1. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. <https://www.nist.gov/pml/owm/metric-si/si-units>（访问日期：2026-11-25）
2. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-11-25）
3. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
4. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology; SEMATECH. *NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33q.htm>（访问日期：2026-10-30）
6. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 2.2 Histograms, Frequency Polygons, and Time Series Graphs*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/2-2-histograms-frequency-polygons-and-time-series-graphs>（访问日期：2026-10-30）
7. World Bank. *Completeness of birth registration, urban (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SP.REG.BRTH.UR.ZS>（访问日期：2026-12-19）
8. World Bank. *Export unit value index (2015 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TX.UVI.MRCH.XD.WD>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Laos, grade 5, Language (proficiency) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.3_LAO.LEAR.TEST.5.LANG.PROF>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Moldova, grade 4, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.3_MDA.LEAR.TEST.4.MIN>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Niger, CM2, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.3_NER.LEAR.TEST.CM2.FR.MEAN>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator SP.POP.TOTL: Population, total*. World Bank. <https://data.worldbank.org/indicator/SP.POP.TOTL>（访问日期：2026-12-21）
