---
lang: zh-CN
title: "交割物流：库容、运费与仓单"
slug: delivery-logistics-storage-freight-warrants
summary: "本文把“交割”“库容”“仓单”放在同一条判断链上，先统一口径，再谈机制和边界。"
---

## 问题与结论

“交割物流：库容、运费与仓单”看似一个技术细节，实际决定了一个更大的判断：我们究竟在比较同一件事，还是把不同口径的数字放在一起。本文把“交割”作为入口，穿过“库容”和“仓单”，最后落到一个可复核的结论。结论不是“越大越好”或“越稳越好”，而是：只有在单位、时间和制度边界一致时，这个指标才能用于比较。

先把结论写成三行：第一行是方向，第二行是条件，第三行是反证。三行写不出来，说明概念还没有被定义清楚，后面的数据只会放大混乱。

## 定义与边界

“交割”至少有三种常见定义：存量、流量和比率。存量看某一时点的余额，流量看一段时间的变动，比率把两者相除。分母不同，结论就不同；把存量增长率当流量增长，是最常见的错误之一。[1]

“库容”把定义带进制度。谁被纳入统计、谁被排除，取决于法律、监管和会计规则。跨国比较前，先确认样本受同一规则约束；否则看到的差异可能只是制度差异。[2]

“仓单”则决定边界。指标在正常区间内有效，在极端区间可能失效；把极端样本删掉，会高估稳定性，把极端样本当成常态，会低估风险。[3]

## 机制链

第一条链是“交割 → 库容”。前者改变后者的可观察值，但中间可能隔着估值、时点和统计修订，不能一步跳到结论。

第二条链是“库容 → 仓单”。制度把指标变成激励：同样的数字，在不同规则下对应不同的行为。

第三条链是反馈。行为改变后，指标本身会被重新定义或重新采集，形成“指标—行为—指标”的回路。忽略回路，会把内生变化当成外生冲击。

第四条链是边界。任一环节超出适用范围，整条链都要降级为情景分析。

## 数据与口径

先统一单位：水平值是名义还是实际，比率的分母是什么，指数以哪一年为基期。再把时间对齐：年度、季度和月度不能直接拼接，季调与非季调需要说明转换方法。[4]

再做修订检查。初值、修正值和终值可能给出不同方向；用终值回测当时决策，会引入未来信息。最后做独立复算：换一个来源，确认数量级和方向是否仍一致。

四项检查不需要复杂模型，只需要把每个数字的“分母、基期、时点、来源”写在表里。写不出来，就不要把它放进结论。

## 证据等级

关于“交割”的证据至少分四层。第一层是法律、监管规则和统计定义，它回答“什么被计入、什么被排除”。第二层是同口径的数据，回答“数量和方向是多少”。第三层是学术研究或官方评估，回答“机制是否被识别”。第四层是案例叙述，回答“在具体条件下怎样发生”。

四层不能互相替代。规则清楚不等于数量成立，数量成立不等于因果成立，案例生动也不等于可外推。写作时把每一句判断挂到其中一层，读者才能知道该信到什么程度。

如果两层证据冲突，先检查口径，再检查时点，最后才讨论解释。多数冲突不是“谁对谁错”，而是两个数字回答了不同问题。

## 时间线与制度时点

“库容”的变化往往不是均匀发生的。规则生效、统计口径调整、市场结构变化，都会形成断点。把断点前后的数据直接连成一条平滑曲线，会把制度变化伪装成趋势。

在《交割物流：库容、运费与仓单》中，处理时间线至少要做三件事：标出规则生效日，标出数据首次可得的日期，标出修订发生的日期。三个日期不一致时，用“当时能看到什么”而不是“事后知道了什么”来做决策复盘。

对“仓单”尤其如此。极端事件之后，监管和披露规则通常会改变，用事件后的参数去模拟事件前，会系统性低估或高估冲击。时间线不是背景装饰，它是识别策略的一部分。

## 数量级与敏感性

先算数量级，再谈精确值。把“交割”变化 10%、25% 和 50% 三种情形各算一遍，看结论是否仍然成立。若 10% 的变化就让结论翻转，说明结论依赖一个很窄的参数区间。

第二步做分母敏感性。同一分子换成产出、人口、资产或交易量，排序可能完全不同。第三步做样本敏感性：删掉最大和最小的 5% 样本，看均值、弹性和相关性是否稳定。

敏感性分析的目的不是制造一堆情景，而是找出“结论最怕哪一个假设”。找到之后，把这个假设写成显式条件，而不是藏在脚注里。

## 反事实与边界

反事实不是“如果当时没有发生这件事”，而是“在其他条件相同、只改变一个可操作变量时，结果会怎样”。对“库容”而言，可操作变量可能是规则、价格、库存或披露频率，不能同时改三个。

一个合格的反事实要写清：改变了什么，什么保持不变，结果用哪个指标衡量，多长时间内观察。四项缺一项，反事实就会变成故事。

边界则更简单：把“仓单”的正常区间、压力区间和极端区间分开。正常区间的结论可以用于日常判断；压力区间只能用于风险提示；极端区间只能用于情景分析，不能当作基准预测。

## 复盘与下一次判断

复盘不是重述结果，而是检查当时的证据链。先看“交割”的口径是否在事后被修订，再看“库容”的制度是否发生变化，最后看“仓单”的边界是否被穿越。

把判断写成可证伪的句子：“如果 A 发生，B 应该在 C 时间内出现；否则原判断不成立。”这样下一次遇到相似情形，才能知道是模型错了，还是条件变了。

复盘记录至少保留三项：当时使用的来源、当时不知道的信息、事后改变判断的理由。三项分开写，能减少事后偏差，也能让同一模块的文章互相校验。

## 决策核对单：交割物流：库容、运费与仓单

- **对象与口径**：本单服务于《交割物流：库容、运费与仓单》，围绕 [object Object]、[object Object]、[object Object] 等主题核对概念边界、统计口径与制度背景；先确认指标的单位、分母、基期和适用范围，再进入结论。
- **关键条件**：解释交割的定义、单位与分母。；把库容放进制度边界。；用仓单判断结论何时失效。。这些学习目标对应正文的定义、机制与边界段，核对时应逐条指向具体段落、图表或来源，而不是只记术语。
- **会翻转结论的条件**：若主体范围、时间窗口、价格或制度约束发生变化，正文的方向性结论需要重新检查；把“在什么条件下成立”写在结论旁边，避免把局部经验外推为普遍规律。
- **可复算项与来源引注**：用正文中的算例或图表复算一次关键数量关系，并按 [1] FINRA《Asset Allocation and Diversification》；[2] CFTC《Basics of Futures Trading》；[3] IFRS Foundation《IAS 32 Financial Instruments: Presentation》；[4] EIA《EIA energy data》 核对数字与定义；来源只用于支持其明确覆盖的主张，不能用一条来源替所有段落背书。
- **失败点与残余风险**：若只能找到二手转述、口径不明的图表或无法复算的数字，应把该项标为未核实，必要时收窄表述并回到原始来源核对。

## 三个误判

第一，把“交割”当成单一指标。它可能是多个分项的合成，分项变化与总量变化方向相反时，总量会掩盖真实机制。

第二，把“库容”的制度差异当成行为差异。规则不同，激励就不同；不先对齐制度，比较的是两个世界。

第三，把“仓单”的边界外推。正常区间的相关性、弹性和费率，在危机或极端价格下会改变；外推之前先问样本是否覆盖。

## 应用清单

在《交割物流：库容、运费与仓单》中，先看这几条：
- 这个数字的主体、时期和单位是什么？
- 分母是产出、人口、资产还是交易量？
- 名义与实际、季调与非季调是否已经统一？
- 制度规则覆盖哪些主体，哪些被排除？
- 哪一个假设一改，结论就翻转？
- 另一个独立来源能否复算数量级？

清单用于把概念变成可执行判断，不用于替代思考。每一条都要留下证据位置，否则只是口号。

## 与其他文章的接口

在《交割物流：库容、运费与仓单》中，先看这几条：
- 回到模块母文，确认本文只回答一个相邻侧面。
- 与统计口径文章连读，先统一单位与基期。
- 与识别方法文章连读，区分描述、相关与因果。
- 与案例文章连读，用具体事件检验本文的边界。

接口写进笔记，比单独记住结论更有用：同一模块的知识点应该能互相校验。

## 关联

- 建议连读：MKT-018、MKT-031。

## 图表

<figure>
  <svg role="img" aria-labelledby="mkt-057-zh-1-title mkt-057-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-057-zh-1-title">概念关系图</title>
    <desc id="mkt-057-zh-1-desc">交割、库容、仓单与结论的关系。</desc>
    <rect x="24" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="80" font-size="10" font-weight="700" fill="var(--accent)">环节 1</text>
    <foreignObject x="32" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">交割</div></foreignObject>
    <rect x="242" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="80" font-size="10" font-weight="700" fill="var(--accent)">环节 2</text>
    <foreignObject x="250" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">库容</div></foreignObject>
    <rect x="24" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="186" font-size="10" font-weight="700" fill="var(--accent)">环节 3</text>
    <foreignObject x="32" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">仓单</div></foreignObject>
    <rect x="242" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="186" font-size="10" font-weight="700" fill="var(--accent)">环节 4</text>
    <foreignObject x="250" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">判断结论</div></foreignObject>
  </svg>
  <figcaption>图 1：概念关系图。 四个环节按教学顺序排列，不是唯一路径。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-057-zh-2-title mkt-057-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-057-zh-2-title">机制链</title>
    <desc id="mkt-057-zh-2-desc">交割、库容、仓单依次传导。</desc>
    <rect x="18" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="25" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">交割</div></foreignObject>
    <rect x="128" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="135" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">库容</div></foreignObject>
    <rect x="238" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="245" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">仓单</div></foreignObject>
    <rect x="348" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="355" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">边界</div></foreignObject>
  </svg>
  <figcaption>图 2：机制链。 箭头表示教学传导顺序。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-057-zh-3-title mkt-057-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-057-zh-3-title">数据核对表</title>
    <desc id="mkt-057-zh-3-desc">单位、基期、时点、来源四项核对。</desc>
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
  <svg role="img" aria-labelledby="mkt-057-zh-4-title mkt-057-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-057-zh-4-title">结论可用性矩阵</title>
    <desc id="mkt-057-zh-4-desc">口径与制度两组条件。</desc>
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
  <svg role="img" aria-labelledby="mkt-057-zh-key-num-5-title mkt-057-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-057-zh-key-num-5-title">《交割物流：库容、运费与仓单》关键数字核对算例</title>
    <desc id="mkt-057-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：10%、25%、50%。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《交割物流：库容、运费与仓单》关键数字核对算例</text>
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
  <figcaption>图 5：《交割物流：库容、运费与仓单》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="psb2-mkt-057-iron-ore-6-zh-t psb2-mkt-057-iron-ore-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="psb2-mkt-057-iron-ore-6-zh-t">世界银行大宗商品价格：铁矿石现货（2000—2026）</title>
<desc id="psb2-mkt-057-iron-ore-6-zh-d">世界银行大宗商品价格：铁矿石现货（2000—2026），世界银行 Pink Sheet 月度名义美元价格序列。</desc>
<line x1="48" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="48" y1="44" x2="48" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="48.0,215.3 49.2,215.3 50.3,215.3 51.5,215.3 52.7,215.3 53.8,215.3 55.0,215.3 56.2,215.3 57.4,215.3 58.5,215.3 59.7,215.3 60.9,215.3 62.0,214.3 63.2,214.3 64.4,214.3 65.5,214.3 66.7,214.3 67.9,214.3 69.0,214.3 70.2,214.3 71.4,214.3 72.5,214.3 73.7,214.3 74.9,214.3 76.0,214.9 77.2,214.9 78.4,214.9 79.6,214.9 80.7,214.9 81.9,214.9 83.1,214.9 84.2,214.9 85.4,214.9 86.6,214.9 87.7,214.9 88.9,214.9 90.1,212.6 91.2,212.6 92.4,212.6 93.6,212.6 94.8,212.6 95.9,212.6 97.1,212.6 98.3,212.6 99.4,212.6 100.6,212.6 101.8,212.6 102.9,212.6 104.1,207.5 105.3,207.5 106.4,207.5 107.6,207.5 108.8,207.5 109.9,207.5 111.1,207.5 112.3,207.5 113.5,207.5 114.6,207.5 115.8,207.5 117.0,207.5 118.1,184.4 119.3,184.4 120.5,184.4 121.6,184.4 122.8,184.4 124.0,184.4 125.1,184.4 126.3,184.4 127.5,184.4 128.6,184.4 129.8,184.4 131.0,184.4 132.2,182.5 133.3,184.2 134.5,182.9 135.7,182.4 136.8,182.4 138.0,180.7 139.2,179.7 140.3,180.3 141.5,180.1 142.7,178.6 143.8,177.1 145.0,177.1 146.2,173.1 147.3,169.2 148.5,164.2 149.7,161.9 150.9,152.8 152.0,151.7 153.2,149.2 154.4,135.7 155.5,112.8 156.7,96.3 157.9,73.2 159.0,77.5 160.2,74.6 161.4,80.9 162.5,71.5 163.7,72.4 164.9,75.0 166.0,82.8 167.2,85.7 168.4,87.2 169.6,120.6 170.7,164.1 171.9,184.4 173.1,180.1 174.2,178.0 175.4,175.3 176.6,185.1 177.7,188.8 178.9,186.3 180.1,178.6 181.2,168.1 182.4,156.4 183.6,171.0 184.7,165.7 185.9,155.1 187.1,150.1 188.3,132.5 189.4,131.0 190.6,120.5 191.8,92.5 192.9,102.0 194.1,117.2 195.3,131.9 196.4,115.7 197.6,119.8 198.8,113.0 199.9,106.5 201.1,100.5 202.3,86.8 203.4,79.9 204.6,95.1 205.8,86.7 206.9,88.6 208.1,93.9 209.3,92.1 210.5,88.2 211.6,88.5 212.8,111.4 214.0,124.1 215.1,123.4 216.3,120.0 217.5,119.9 218.6,116.3 219.8,113.8 221.0,123.2 222.1,124.8 223.3,130.6 224.5,148.1 225.7,154.9 226.8,142.5 228.0,137.0 229.2,130.1 230.3,111.3 231.5,107.8 232.7,120.4 233.8,122.5 235.0,133.9 236.2,141.8 237.3,131.2 238.5,122.8 239.7,125.2 240.8,126.6 242.0,123.4 243.2,123.9 244.3,130.4 245.5,136.2 246.7,144.4 247.9,142.0 249.0,153.9 250.2,160.7 251.4,157.8 252.5,160.8 253.7,169.5 254.9,170.6 256.0,176.9 257.2,181.5 258.4,181.6 259.5,186.3 260.7,190.3 261.9,195.2 263.0,188.4 264.2,186.4 265.4,195.1 266.6,191.9 267.7,191.2 268.9,194.5 270.1,199.8 271.2,205.3 272.4,204.1 273.6,199.9 274.7,191.9 275.9,187.9 277.1,192.8 278.2,195.5 279.4,191.0 280.6,187.9 281.8,190.5 282.9,189.4 284.1,177.4 285.3,171.6 286.4,171.2 287.6,163.5 288.8,165.0 289.9,179.9 291.1,186.6 292.3,190.8 293.4,182.1 294.6,174.9 295.8,178.8 296.9,187.2 298.1,185.1 299.3,178.1 300.5,174.7 301.6,173.7 302.8,179.8 304.0,183.7 305.1,183.4 306.3,184.4 307.5,184.7 308.6,182.5 309.8,181.5 311.0,177.2 312.1,177.3 313.3,180.8 314.5,174.8 315.6,164.5 316.8,166.0 318.0,159.8 319.1,154.3 320.3,146.9 321.5,137.2 322.7,160.4 323.8,160.4 325.0,164.3 326.2,167.3 327.3,160.7 328.5,158.0 329.7,165.0 330.8,163.9 332.0,167.5 333.2,159.8 334.3,151.6 335.5,147.2 336.7,136.4 337.9,134.1 339.0,137.5 340.2,133.6 341.4,107.1 342.5,95.0 343.7,99.9 344.9,96.2 346.0,86.3 347.2,62.4 348.4,56.7 349.5,56.9 350.7,101.3 351.9,133.5 353.0,134.9 354.2,157.7 355.4,139.9 356.6,126.7 357.7,117.9 358.9,109.9 360.1,110.6 361.2,127.8 362.4,128.2 363.6,147.1 364.7,146.9 365.9,154.6 367.1,160.8 368.2,160.2 369.4,144.4 370.6,135.5 371.7,130.9 372.9,130.2 374.1,139.6 375.3,150.0 376.4,142.9 377.6,142.2 378.8,145.7 379.9,136.5 381.1,138.2 382.3,127.9 383.4,122.8 384.6,123.9 385.8,133.6 386.9,146.1 388.1,143.5 389.3,138.3 390.4,148.1 391.6,148.6 392.8,154.5 393.9,160.6 395.1,153.3 396.3,154.0 397.5,152.6 398.6,154.8 399.8,150.1 401.0,154.4 402.1,156.9 403.3,157.0 404.5,161.0 405.6,156.8 406.8,154.7 408.0,151.6 409.1,151.5 410.3,152.3 411.5,150.5 412.6,149.8 413.8,155.5 415.0,150.6 416.2,149.2 417.3,147.1 418.5,153.8 419.7,156.0 420.8,157.6 422.0,156.4"/>
<text x="48" y="34" font-size="9" fill="var(--muted)" font-family="inherit">229.2 美元/吨</text>
<text x="48" y="242" font-size="9" fill="var(--muted)" font-family="inherit">14 美元/吨</text>
<text x="48" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="54" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">铁矿石现货（cfr）</text>
</svg>
  <figcaption>图 6：世界银行大宗商品价格：铁矿石现货（2000—2026）。单位：美元/吨；样本：2000-01 至 2026-09 的 321 个月度名义美元价格观测；数据来源：World Bank Commodity Price Data（The Pink Sheet），见来源[12]；可复算数据表：docs/data-verification/wb-commodity-prices-2000-2026.csv。</figcaption>
</figure>

## 练习

1. 用三句话解释“交割”，并举一个不适用的小例子。
2. 把“交割”换算成另一种单位，说明分母变化如何改变结论。
3. 写出“库容”的制度边界，列出两个被排除的主体。
4. 用“仓单”构造一个反例，说明正常区间结论为何失效。
5. 结合《交割物流：库容、运费与仓单》：从文中找一个数字，回到来源核对基期与单位。
6. 结合《交割物流：库容、运费与仓单》：把四项数据核对做成一张表，填上你自己的一个例子。
7. 结合《交割物流：库容、运费与仓单》：如果换一个独立来源，哪一个数量级最可能变化？
8. 结合《交割物流：库容、运费与仓单》：与同模块另一篇主文比较，本文多回答了哪个问题？
9. 结合《交割物流：库容、运费与仓单》：用 200 字向非专业读者解释本文结论，必须包含一个条件。
10. 结合《交割物流：库容、运费与仓单》：列出两个会让本文结论失效的可观察信号。
11. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“交割”的常见误读，用一个反例或数量级估算说明它为什么不成立。
12. 结合《交割物流：库容、运费与仓单》：**图表解读。** 观察图 1“概念关系图”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
13. **来源复核（高阶）。** 在《交割物流：库容、运费与仓单》中，核心来源[1]《Asset Allocation and Diversification》（FINRA）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：建议连读：MKT-018、MKT-031。请结合《交割物流：库容、运费与仓单》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 FINRA 的《Asset Allocation and Diversification》（https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：建议连读：MKT-018、MKT-031。结合本文的核心内容：“交割”至少有三种常见定义：存量、流量和比率。 作答时还应写出边界或反例：“交割”至少有三种常见定义：存量、流量和比率。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-057-01"></div>

<div data-photo="PH-MKT-057-02"></div>

## 进阶复核提示

作为进阶条目，《交割物流：库容、运费与仓单》在复核时应把机制解释与经验证据分开核对：先逐项确认来源（FINRA、CFTC、IFRS Foundation、EIA）各自支持的主张和统计口径，再对照图表数字与正文表述是否一致，最后检查结论是否越过了样本范围、制度背景和时间窗口的适用边界。复核记录要写明所用来源版本、核对的图表编号以及结论可能失效的条件，便于下一位编辑按同一路径复算；若任一来源或图表更新，应同步修改相应段落并刷新内容摘要。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 解释交割的定义、单位与分母。
- 把库容放进制度边界。
- 用仓单判断结论何时失效。

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] FINRA | 用于核对“交割”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [2] CFTC | 用于核对“交割”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [3] IFRS Foundation | 用于核对“交割”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [4] EIA | 用于核对“交割”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [5] CME Group | 作为同模块（MKT-M13）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [6] ICE Futures U.S. | 作为同模块（MKT-M13）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Air transport, freight (million ton-km)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International tourism, receipts (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International tourism, receipts (% of total exports)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International tourism, receipts for passenger transport items (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International tourism, receipts for travel items (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank Commodity Price Data（The Pink Sheet） | 用于核对铁矿石现货的月度名义美元价格；图注只呈现价格历史，不替代运费、库容或仓单数据。 |

## 来源

1. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification>（访问日期：2026-11-25）
2. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. CFTC. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm>（访问日期：2026-11-25）
3. IFRS Foundation. *IAS 32 Financial Instruments: Presentation*. IFRS Foundation. <https://www.ifrs.org/issued-standards/list-of-standards/ias-32-financial-instruments-presentation/>（访问日期：2026-11-25）
4. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
5. CME Group. *了解保证金相关要求 (Understanding Margin Requirements)*. CME Group. <https://www.cmegroup.cn/education/4934.htm>（访问日期：2026-10-30）
6. Intercontinental Exchange. *US Dollar Index Futures*. ICE Futures U.S.. <https://www.ice.com/products/194/US-Dollar-Index-Futures>（访问日期：2026-10-30）
7. World Bank. *Air transport, freight (million ton-km) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IS.AIR.GOOD.MT.K1>（访问日期：2026-12-19）
8. World Bank. *International tourism, receipts (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ST.INT.RCPT.CD>（访问日期：2026-12-19）
9. World Bank. *International tourism, receipts (% of total exports) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ST.INT.RCPT.XP.ZS>（访问日期：2026-12-19）
10. World Bank. *International tourism, receipts for passenger transport items (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ST.INT.TRNR.CD>（访问日期：2026-12-19）
11. World Bank. *International tourism, receipts for travel items (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ST.INT.TVLR.CD>（访问日期：2026-12-19）
12. World Bank. *World Bank Commodity Price Data (The Pink Sheet), monthly prices in nominal US dollars*. World Bank. <https://www.worldbank.org/en/research/commodity-markets>（访问日期：2026-12-21）
