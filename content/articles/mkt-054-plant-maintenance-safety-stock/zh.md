---
lang: zh-CN
title: "装置检修与安全库存：供给冲击的传导"
slug: plant-maintenance-safety-stock
summary: "本文把“装置检修”“安全库存”“供给冲击”放在同一条判断链上，先统一口径，再谈机制和边界。"
---

## 问题与结论

“装置检修与安全库存：供给冲击的传导”看似一个技术细节，实际决定了一个更大的判断：我们究竟在比较同一件事，还是把不同口径的数字放在一起。本文把“装置检修”作为入口，穿过“安全库存”和“供给冲击”，最后落到一个可复核的结论。结论不是“越大越好”或“越稳越好”，而是：只有在单位、时间和制度边界一致时，这个指标才能用于比较。

先把结论写成三行：第一行是方向，第二行是条件，第三行是反证。三行写不出来，说明概念还没有被定义清楚，后面的数据只会放大混乱。

## 定义与边界

“装置检修”至少有三种常见定义：存量、流量和比率。存量看某一时点的余额，流量看一段时间的变动，比率把两者相除。分母不同，结论就不同；把存量增长率当流量增长，是最常见的错误之一。[1]

“安全库存”把定义带进制度。谁被纳入统计、谁被排除，取决于法律、监管和会计规则。跨国比较前，先确认样本受同一规则约束；否则看到的差异可能只是制度差异。[2]

“供给冲击”则决定边界。指标在正常区间内有效，在极端区间可能失效；把极端样本删掉，会高估稳定性，把极端样本当成常态，会低估风险。[3]

## 机制链

第一条链是“装置检修 → 安全库存”。前者改变后者的可观察值，但中间可能隔着估值、时点和统计修订，不能一步跳到结论。

第二条链是“安全库存 → 供给冲击”。制度把指标变成激励：同样的数字，在不同规则下对应不同的行为。

第三条链是反馈。行为改变后，指标本身会被重新定义或重新采集，形成“指标—行为—指标”的回路。忽略回路，会把内生变化当成外生冲击。

第四条链是边界。任一环节超出适用范围，整条链都要降级为情景分析。

## 数据与口径

先统一单位：水平值是名义还是实际，比率的分母是什么，指数以哪一年为基期。再把时间对齐：年度、季度和月度不能直接拼接，季调与非季调需要说明转换方法。[4]

再做修订检查。初值、修正值和终值可能给出不同方向；用终值回测当时决策，会引入未来信息。最后做独立复算：换一个来源，确认数量级和方向是否仍一致。

四项检查不需要复杂模型，只需要把每个数字的“分母、基期、时点、来源”写在表里。写不出来，就不要把它放进结论。

## 证据等级

关于“装置检修”的证据至少分四层。第一层是法律、监管规则和统计定义，它回答“什么被计入、什么被排除”。第二层是同口径的数据，回答“数量和方向是多少”。第三层是学术研究或官方评估，回答“机制是否被识别”。第四层是案例叙述，回答“在具体条件下怎样发生”。

四层不能互相替代。规则清楚不等于数量成立，数量成立不等于因果成立，案例生动也不等于可外推。写作时把每一句判断挂到其中一层，读者才能知道该信到什么程度。

如果两层证据冲突，先检查口径，再检查时点，最后才讨论解释。多数冲突不是“谁对谁错”，而是两个数字回答了不同问题。

## 时间线与制度时点

“安全库存”的变化往往不是均匀发生的。规则生效、统计口径调整、市场结构变化，都会形成断点。把断点前后的数据直接连成一条平滑曲线，会把制度变化伪装成趋势。

在《装置检修与安全库存：供给冲击的传导》中，处理时间线至少要做三件事：标出规则生效日，标出数据首次可得的日期，标出修订发生的日期。三个日期不一致时，用“当时能看到什么”而不是“事后知道了什么”来做决策复盘。

对“供给冲击”尤其如此。极端事件之后，监管和披露规则通常会改变，用事件后的参数去模拟事件前，会系统性低估或高估冲击。时间线不是背景装饰，它是识别策略的一部分。

## 数量级与敏感性

先算数量级，再谈精确值。把“装置检修”变化 10%、25% 和 50% 三种情形各算一遍，看结论是否仍然成立。若 10% 的变化就让结论翻转，说明结论依赖一个很窄的参数区间。

第二步做分母敏感性。同一分子换成产出、人口、资产或交易量，排序可能完全不同。第三步做样本敏感性：删掉最大和最小的 5% 样本，看均值、弹性和相关性是否稳定。

敏感性分析的目的不是制造一堆情景，而是找出“结论最怕哪一个假设”。找到之后，把这个假设写成显式条件，而不是藏在脚注里。

## 反事实与边界

反事实不是“如果当时没有发生这件事”，而是“在其他条件相同、只改变一个可操作变量时，结果会怎样”。对“安全库存”而言，可操作变量可能是规则、价格、库存或披露频率，不能同时改三个。

一个合格的反事实要写清：改变了什么，什么保持不变，结果用哪个指标衡量，多长时间内观察。四项缺一项，反事实就会变成故事。

边界则更简单：把“供给冲击”的正常区间、压力区间和极端区间分开。正常区间的结论可以用于日常判断；压力区间只能用于风险提示；极端区间只能用于情景分析，不能当作基准预测。

## 复盘与下一次判断

复盘不是重述结果，而是检查当时的证据链。先看“装置检修”的口径是否在事后被修订，再看“安全库存”的制度是否发生变化，最后看“供给冲击”的边界是否被穿越。

把判断写成可证伪的句子：“如果 A 发生，B 应该在 C 时间内出现；否则原判断不成立。”这样下一次遇到相似情形，才能知道是模型错了，还是条件变了。

复盘记录至少保留三项：当时使用的来源、当时不知道的信息、事后改变判断的理由。三项分开写，能减少事后偏差，也能让同一模块的文章互相校验。

## 决策核对单：装置检修与安全库存：供给冲击的传导

- **对象与口径**：本单服务于《装置检修与安全库存：供给冲击的传导》，围绕 [object Object]、[object Object]、[object Object] 等主题核对概念边界、统计口径与制度背景；先确认指标的单位、分母、基期和适用范围，再进入结论。
- **关键条件**：解释装置检修的定义、单位与分母。；把安全库存放进制度边界。；用供给冲击判断结论何时失效。。这些学习目标对应正文的定义、机制与边界段，核对时应逐条指向具体段落、图表或来源，而不是只记术语。
- **会翻转结论的条件**：若主体范围、时间窗口、价格或制度约束发生变化，正文的方向性结论需要重新检查；把“在什么条件下成立”写在结论旁边，避免把局部经验外推为普遍规律。
- **可复算项与来源引注**：用正文中的算例或图表复算一次关键数量关系，并按 [1] FINRA《Asset Allocation and Diversification》；[2] CFTC《Basics of Futures Trading》；[3] IFRS Foundation《IAS 32 Financial Instruments: Presentation》；[4] EIA《EIA energy data》 核对数字与定义；来源只用于支持其明确覆盖的主张，不能用一条来源替所有段落背书。
- **失败点与残余风险**：若只能找到二手转述、口径不明的图表或无法复算的数字，应把该项标为未核实，必要时收窄表述并回到原始来源核对。

## 三个误判

第一，把“装置检修”当成单一指标。它可能是多个分项的合成，分项变化与总量变化方向相反时，总量会掩盖真实机制。

第二，把“安全库存”的制度差异当成行为差异。规则不同，激励就不同；不先对齐制度，比较的是两个世界。

第三，把“供给冲击”的边界外推。正常区间的相关性、弹性和费率，在危机或极端价格下会改变；外推之前先问样本是否覆盖。

## 应用清单

在《装置检修与安全库存：供给冲击的传导》中，先看这几条：
- 这个数字的主体、时期和单位是什么？
- 分母是产出、人口、资产还是交易量？
- 名义与实际、季调与非季调是否已经统一？
- 制度规则覆盖哪些主体，哪些被排除？
- 哪一个假设一改，结论就翻转？
- 另一个独立来源能否复算数量级？

清单用于把概念变成可执行判断，不用于替代思考。每一条都要留下证据位置，否则只是口号。

## 与其他文章的接口

在《装置检修与安全库存：供给冲击的传导》中，先看这几条：
- 回到模块母文，确认本文只回答一个相邻侧面。
- 与统计口径文章连读，先统一单位与基期。
- 与识别方法文章连读，区分描述、相关与因果。
- 与案例文章连读，用具体事件检验本文的边界。

接口写进笔记，比单独记住结论更有用：同一模块的知识点应该能互相校验。

## 关联

- 建议连读：MKT-025、MKT-029。

## 图表

<figure>
  <svg role="img" aria-labelledby="mkt-054-zh-1-title mkt-054-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-054-zh-1-title">概念关系图</title>
    <desc id="mkt-054-zh-1-desc">装置检修、安全库存、供给冲击与结论的关系。</desc>
    <rect x="24" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="80" font-size="10" font-weight="700" fill="var(--accent)">环节 1</text>
    <foreignObject x="32" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">装置检修</div></foreignObject>
    <rect x="242" y="62" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="80" font-size="10" font-weight="700" fill="var(--accent)">环节 2</text>
    <foreignObject x="250" y="88" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">安全库存</div></foreignObject>
    <rect x="24" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="186" font-size="10" font-weight="700" fill="var(--accent)">环节 3</text>
    <foreignObject x="32" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">供给冲击</div></foreignObject>
    <rect x="242" y="168" width="194" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="186" font-size="10" font-weight="700" fill="var(--accent)">环节 4</text>
    <foreignObject x="250" y="194" width="178" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">判断结论</div></foreignObject>
  </svg>
  <figcaption>图 1：概念关系图。 四个环节按教学顺序排列，不是唯一路径。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-054-zh-2-title mkt-054-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-054-zh-2-title">机制链</title>
    <desc id="mkt-054-zh-2-desc">装置检修、安全库存、供给冲击依次传导。</desc>
    <rect x="18" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="25" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">装置检修</div></foreignObject>
    <rect x="128" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="135" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">安全库存</div></foreignObject>
    <rect x="238" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="245" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">供给冲击</div></foreignObject>
    <rect x="348" y="92" width="98" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="355" y="100" width="84" height="52"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">边界</div></foreignObject>
  </svg>
  <figcaption>图 2：机制链。 箭头表示教学传导顺序。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-054-zh-3-title mkt-054-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-054-zh-3-title">数据核对表</title>
    <desc id="mkt-054-zh-3-desc">单位、基期、时点、来源四项核对。</desc>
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
  <svg role="img" aria-labelledby="mkt-054-zh-4-title mkt-054-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-054-zh-4-title">结论可用性矩阵</title>
    <desc id="mkt-054-zh-4-desc">口径与制度两组条件。</desc>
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
  <svg role="img" aria-labelledby="mkt-054-zh-key-num-5-title mkt-054-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-054-zh-key-num-5-title">《装置检修与安全库存：供给冲击的传导》关键数字核对算例</title>
    <desc id="mkt-054-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：10%、25%、50%。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《装置检修与安全库存：供给冲击的传导》关键数字核对算例</text>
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
  <figcaption>图 5：《装置检修与安全库存：供给冲击的传导》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="psb2-mkt-054-zinc-6-zh-t psb2-mkt-054-zinc-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="psb2-mkt-054-zinc-6-zh-t">世界银行大宗商品价格：锌（2000—2026）</title>
<desc id="psb2-mkt-054-zinc-6-zh-d">世界银行大宗商品价格：锌（2000—2026），世界银行 Pink Sheet 月度名义美元价格序列。</desc>
<line x1="48" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="48" y1="44" x2="48" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="48.0,196.6 49.2,200.3 50.3,199.3 51.5,198.8 52.7,197.6 53.8,199.3 55.0,198.5 56.2,197.0 57.4,194.7 58.5,200.2 59.7,201.8 60.9,201.8 62.0,202.9 63.2,203.5 64.4,204.2 65.5,205.7 66.7,207.1 67.9,208.9 69.0,210.8 70.2,211.8 71.4,213.1 72.5,214.7 73.7,214.2 74.9,215.0 76.0,213.4 77.2,214.3 78.4,212.2 79.6,212.7 80.7,214.4 81.9,214.5 83.1,213.3 84.2,215.3 85.4,215.0 86.6,215.0 87.7,214.6 88.9,213.1 90.1,213.9 91.2,213.7 92.4,213.4 93.6,215.0 94.8,214.1 95.9,213.4 97.1,211.8 98.3,212.3 99.4,212.3 100.6,208.8 101.8,208.1 102.9,205.3 104.1,203.6 105.3,200.6 106.4,199.8 107.6,202.9 108.8,203.2 109.9,203.5 111.1,204.9 112.3,205.4 113.5,205.5 114.6,201.6 115.8,200.2 117.0,196.6 118.1,193.7 119.3,190.2 120.5,188.2 121.6,191.4 122.8,193.8 124.0,192.4 125.1,196.0 126.3,191.5 127.5,187.1 128.6,183.2 129.8,177.9 131.0,168.7 132.2,157.1 133.3,151.5 134.5,142.9 135.7,113.9 136.8,93.1 138.0,107.8 139.2,102.9 140.3,102.6 141.5,100.2 142.7,81.9 143.8,57.7 145.0,56.7 146.2,83.5 147.3,104.2 148.5,105.9 149.7,93.5 150.9,81.6 152.0,91.5 153.2,93.9 154.4,106.7 155.5,122.8 156.7,118.7 157.9,137.5 159.0,145.7 160.2,146.3 161.4,142.0 162.5,138.8 163.7,149.6 164.9,153.1 166.0,165.6 167.2,167.4 168.4,173.0 169.6,172.5 170.7,191.3 171.9,197.7 173.1,200.0 174.2,196.3 175.4,199.5 176.6,195.0 177.7,187.9 178.9,183.4 180.1,180.2 181.2,179.3 182.4,168.7 183.6,166.0 184.7,157.9 185.9,152.6 187.1,144.7 188.3,142.2 189.4,154.2 190.6,149.1 191.8,145.1 192.9,162.4 194.1,172.2 195.3,167.8 196.4,159.1 197.6,154.5 198.8,144.9 199.9,148.3 201.1,148.8 202.3,144.9 203.4,140.8 204.6,146.2 205.8,145.3 206.9,153.8 208.1,150.9 209.3,143.7 210.5,152.3 211.6,157.8 212.8,166.6 214.0,163.8 215.1,165.1 216.3,161.8 217.5,158.5 218.6,159.4 219.8,160.9 221.0,163.8 222.1,167.1 223.3,167.6 224.5,168.9 225.7,160.6 226.8,165.2 228.0,164.8 229.2,159.3 230.3,159.6 231.5,155.4 232.7,164.2 233.8,167.3 235.0,168.3 236.2,168.0 237.3,168.0 238.5,165.4 239.7,167.6 240.8,166.0 242.0,166.8 243.2,162.1 244.3,159.4 245.5,159.5 246.7,160.7 247.9,159.8 249.0,158.4 250.2,155.5 251.4,147.5 252.5,146.8 253.7,148.2 254.9,149.0 256.0,150.0 257.2,153.4 258.4,156.1 259.5,156.8 260.7,159.7 261.9,151.8 263.0,148.8 264.2,157.4 265.4,161.0 266.6,169.3 267.7,173.2 268.9,173.0 270.1,179.1 271.2,181.5 272.4,181.8 273.6,173.6 274.7,169.6 275.9,167.3 277.1,166.7 278.2,159.9 279.4,153.1 280.6,148.9 281.8,148.3 282.9,147.5 284.1,136.5 285.3,132.2 286.4,130.0 287.6,124.3 288.8,127.3 289.9,134.3 291.1,135.4 292.3,136.2 293.4,126.9 294.6,118.5 295.8,112.6 296.9,106.1 298.1,107.7 299.3,109.1 300.5,98.5 301.6,94.5 302.8,106.0 304.0,109.5 305.1,115.0 306.3,113.8 307.5,132.6 308.6,138.8 309.8,142.1 311.0,131.8 312.1,135.2 313.3,134.3 314.5,136.3 315.6,130.3 316.8,124.1 318.0,120.5 319.1,128.8 320.3,134.9 321.5,141.6 322.7,149.2 323.8,146.6 325.0,141.4 326.2,142.6 327.3,149.2 328.5,145.7 329.7,156.1 330.8,165.2 332.0,165.2 333.2,162.1 334.3,159.9 335.5,153.3 336.7,143.2 337.9,141.8 339.0,141.9 340.2,131.9 341.4,127.2 342.5,130.4 343.7,128.7 344.9,126.7 346.0,125.0 347.2,119.1 348.4,119.7 349.5,119.9 350.7,118.2 351.9,116.1 353.0,102.0 354.2,104.1 355.4,100.3 356.6,91.6 357.7,90.7 358.9,75.9 360.1,58.6 361.2,85.1 362.4,90.3 363.6,113.1 364.7,92.1 365.9,112.2 367.1,119.1 368.2,120.3 369.4,112.0 370.6,104.2 371.7,111.8 372.9,119.1 374.1,127.7 375.3,140.4 376.4,144.7 377.6,143.4 378.8,143.4 379.9,139.5 381.1,141.5 382.3,137.4 383.4,139.2 384.6,138.7 385.8,145.4 386.9,141.0 388.1,129.2 389.3,119.4 390.4,125.9 391.6,127.3 392.8,130.0 393.9,124.7 395.1,113.0 396.3,117.5 397.5,116.2 398.6,125.5 399.8,126.3 401.0,122.4 402.1,134.0 403.3,133.1 404.5,132.6 405.6,127.9 406.8,126.8 408.0,120.5 409.1,111.0 410.3,110.0 411.5,110.3 412.6,108.4 413.8,103.6 415.0,109.7 416.2,101.8 417.3,96.7 418.5,94.3 419.7,91.6 420.8,79.7 422.0,73.3"/>
<text x="48" y="34" font-size="9" fill="var(--muted)" font-family="inherit">4698 美元/吨</text>
<text x="48" y="242" font-size="9" fill="var(--muted)" font-family="inherit">455.4 美元/吨</text>
<text x="48" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="54" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">锌月度名义价格</text>
</svg>
  <figcaption>图 6：世界银行大宗商品价格：锌（2000—2026）。单位：美元/吨；样本：2000-01 至 2026-09 的 321 个月度名义美元价格观测；数据来源：World Bank Commodity Price Data（The Pink Sheet），见来源[11]；可复算数据表：docs/data-verification/wb-commodity-prices-2000-2026.csv。</figcaption>
</figure>

## 练习

1. 用三句话解释“装置检修”，并举一个不适用的小例子。
2. 把“装置检修”换算成另一种单位，说明分母变化如何改变结论。
3. 写出“安全库存”的制度边界，列出两个被排除的主体。
4. 用“供给冲击”构造一个反例，说明正常区间结论为何失效。
5. 结合《装置检修与安全库存：供给冲击的传导》：从文中找一个数字，回到来源核对基期与单位。
6. 结合《装置检修与安全库存：供给冲击的传导》：把四项数据核对做成一张表，填上你自己的一个例子。
7. 结合《装置检修与安全库存：供给冲击的传导》：如果换一个独立来源，哪一个数量级最可能变化？
8. 结合《装置检修与安全库存：供给冲击的传导》：与同模块另一篇主文比较，本文多回答了哪个问题？
9. 结合《装置检修与安全库存：供给冲击的传导》：用 200 字向非专业读者解释本文结论，必须包含一个条件。
10. 结合《装置检修与安全库存：供给冲击的传导》：列出两个会让本文结论失效的可观察信号。
11. 结合《装置检修与安全库存：供给冲击的传导》：**来源对比。** 比较来源[1]《Asset Allocation and Diversification》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“装置检修”相关来源是否真的支持原句，一项查反事实是否可证伪。
13. **来源复核（高阶）。** 在《装置检修与安全库存：供给冲击的传导》中，核心来源[1]《Asset Allocation and Diversification》（FINRA）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：建议连读：MKT-025、MKT-029。请结合《装置检修与安全库存：供给冲击的传导》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 FINRA 的《Asset Allocation and Diversification》（https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：建议连读：MKT-025、MKT-029。结合本文的核心内容：“装置检修”至少有三种常见定义：存量、流量和比率。 作答时还应写出边界或反例：“装置检修”至少有三种常见定义：存量、流量和比率。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-054-01"></div>

<div data-photo="PH-MKT-054-02"></div>

<div data-photo="PH-MKT-054-03"></div>

## 进阶复核提示

作为进阶条目，《装置检修与安全库存：供给冲击的传导》在复核时应把机制解释与经验证据分开核对：先逐项确认来源（FINRA、CFTC、IFRS Foundation、EIA）各自支持的主张和统计口径，再对照图表数字与正文表述是否一致，最后检查结论是否越过了样本范围、制度背景和时间窗口的适用边界。复核记录要写明所用来源版本、核对的图表编号以及结论可能失效的条件，便于下一位编辑按同一路径复算；若任一来源或图表更新，应同步修改相应段落并刷新内容摘要。

## 延伸核对

延伸核对时，可把《装置检修与安全库存：供给冲击的传导》与推荐阅读（MKT-025、MKT-029）以及主题标签（[object Object]、[object Object]、[object Object]）下的文章交叉对照，检查同一机制在不同制度环境下是否得到一致表述，并把发现的差异记入复核记录。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 解释装置检修的定义、单位与分母。
- 把安全库存放进制度边界。
- 用供给冲击判断结论何时失效。

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] FINRA | 用于核对“装置检修”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [2] CFTC | 用于核对“装置检修”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [3] IFRS Foundation | 用于核对“装置检修”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [4] EIA | 用于核对“装置检修”涉及的定义、制度或统计口径；正文不把来源未写的内容当作事实。 |
| [5] IEA | 作为同模块（MKT-M09）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [6] World Bank | 作为同模块（MKT-M09）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [7] World Bank | 世界银行公开指标“Plant species (higher), threatened”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Machinery and transport equipment (% of value added in manufacturing)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Adequacy of social safety net programs (% of total welfare of beneficiary households)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Coverage of social safety net programs (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank Commodity Price Data（The Pink Sheet） | 用于核对锌的月度名义美元价格；图注只展示价格历史，不把价格波动当作装置检修或供给冲击的因果估计。 |

## 来源

1. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification>（访问日期：2026-11-25）
2. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. CFTC. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm>（访问日期：2026-11-25）
3. IFRS Foundation. *IAS 32 Financial Instruments: Presentation*. IFRS Foundation. <https://www.ifrs.org/issued-standards/list-of-standards/ias-32-financial-instruments-presentation/>（访问日期：2026-11-25）
4. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
5. International Energy Agency. *The Future of Petrochemicals*. IEA. <https://www.iea.org/reports/the-future-of-petrochemicals>（访问日期：2026-11-21）
6. World Bank. *World Bank Commodities Price Data (The Pink Sheet), October 2026*. World Bank. <https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/related/CMO-Pink-Sheet-October-2026.pdf>（访问日期：2026-11-21）
7. World Bank. *Plant species (higher), threatened — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.HPT.THRD.NO>（访问日期：2026-12-19）
8. World Bank. *Machinery and transport equipment (% of value added in manufacturing) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NV.MNF.MTRN.ZS.UN>（访问日期：2026-12-19）
9. World Bank. *Adequacy of social safety net programs (% of total welfare of beneficiary households) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.adq_pop_tot>（访问日期：2026-12-19）
10. World Bank. *Coverage of social safety net programs (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_pop_tot>（访问日期：2026-12-19）
11. World Bank. *World Bank Commodity Price Data (The Pink Sheet), monthly prices in nominal US dollars*. World Bank. <https://www.worldbank.org/en/research/commodity-markets>（访问日期：2026-12-21）
