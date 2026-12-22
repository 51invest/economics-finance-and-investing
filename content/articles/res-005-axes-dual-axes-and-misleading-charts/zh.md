---
lang: zh-CN
title: 坐标双轴与误导图表
slug: axes-dual-axes-and-misleading-charts
summary: 坐标轴把数值映射成位置；改变轴范围或引入第二纵轴，能在不改动任何数据的情况下凭空造出交叉和同向走势。
---


> 读完这一篇，你能看出截断纵轴和双轴图各自把“变化”或“交叉”放大了多少，并能在同一单位下重画，避免把尺度选择读成经济事实。

## 研究问题

同一组数据，换一张图为什么会得出相反结论？本文用两条假设序列检验：改变纵轴范围、把两条线分别放到左右两个纵轴之后，交叉位置与视觉关系是否改变，以及何时可以把交叉当作信息。范围限于图形的位置编码，不讨论原始数据本身的错误。

## 数据

| 指标 | 定义 | 单位 | 频率 | 期间 | 示例值（假设） | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| 收入 | 月度营业收入 | 亿元 | 月 | 1–6 月 | 100 / 102 / 105 / 107 / 110 / 112 | 不适用（教学假设） |
| 利润率 | 净利润 ÷ 收入 | % | 月 | 1–6 月 | 8.0 / 7.8 / 7.5 / 7.3 / 7.1 / 7.0 | 不适用（教学假设） |

## 方法与假设

一条纵轴把数值映射为位置：`p = (v - min) ÷ (max - min)`，每单位数值对应的高度是 `H ÷ (max - min)`。同一数值在不同轴范围下位置不同，所以斜率和交叉都依赖轴的选择。双纵轴把两条序列分别映射到左右两个尺度，交叉点由数据与两个尺度共同决定，而不是只由数据决定；两轴刻度不同却重叠绘制时，读者无法从交点读出任何数量关系。本文假设读者按刻度读数、两轴均为线性、横轴为同一时间轴。

## 结果

左轴 95–115、右轴 6.5–8.5 时（收入用左轴，利润率用右轴），1 月收入位置 `(100 - 95) ÷ 20 = 0.25`，利润率 `(8.0 - 6.5) ÷ 2 = 0.75`；3 月两者都是 0.50，两线正好在 3 月交叉。

把右轴改为 6.5–8.0，利润率 3 月位置升至 0.67、4 月为 0.53，而收入 4 月为 0.60，交叉移到 3 月末到 4 月初之间（按 3、4 两月观测点之间的直线段读数，约 3.7 月；这只是图形的几何位置，没有新增数据点）。数据完全未变。

截断纵轴同样改变印象：收入从 100 升到 112，涨幅 12%。在 0–120 的轴上，这段变化占高度 10%；在 95–115 的轴上占 60%，同一涨幅看起来陡峭六倍。

若把两条序列都以 1 月 = 100 指数化后放在单一纵轴：收入 100→112，利润率 100→87.5，一升一降，全程不交叉。指数化比较的是相对变化，不是水平。

<figure>
  <svg role="img" aria-labelledby="fig-axis-title fig-axis-desc" viewBox="0 0 440 230" width="100%">
    <title id="fig-axis-title">同一组收入数据在两种纵轴下的观感</title>
    <desc id="fig-axis-desc">左右两个面板画的是完全相同的六个月数据（一百、一百零二、一百零五、一百零七、一百一十、一百一十二亿元）。左面板纵轴从零起算，线条近乎平直；右面板纵轴截断在九十五到一百一十五，同一条线看起来陡峭上升。两面板数据点完全一致。</desc>
    <line x1="60" y1="180" x2="235" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="250" y1="180" x2="425" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="65,80 98,78 131,75 164,73 197,70 230,68" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <polyline points="255,150 286,138 317,120 348,108 379,90 410,78" fill="none" stroke="var(--accent)" stroke-width="2.5" stroke-dasharray="7 4"></polyline>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">月度收入（亿元，同一组数据）</text>
      <text x="65" y="200">左：纵轴 0–120（零基线）</text>
      <text x="255" y="200">右：纵轴 95–115（截断）</text>
      <text x="65" y="222">1 月 100 → 6 月 112，涨幅 12%</text>
      <text x="255" y="222">同样 12%，视觉斜率约为左图六倍</text>
      <text x="60" y="55" fill="var(--gold)">右图斜率是错觉，不是数据变化</text>
    </g>
  </svg>
  <figcaption>图 1：同一个六个月收入序列（100/102/105/107/110/112 亿元，教学假设）在零基线（左）与截断纵轴 95–115（右）下的观感差别。左图每 1 亿元 1 像素、跨度 120 亿元；右图每 1 亿元 6 像素、跨度只有 20 亿元，因此斜率被放大约六倍。结论：数据没变，纵轴范围改变了"看起来的变化大小"；两图都须写明轴范围。</figcaption>
</figure>

<figure id="figure-dual-axis-cross">
  <svg role="img" aria-labelledby="fig-dual-title fig-dual-desc" viewBox="0 0 440 255" width="100%">
    <title id="fig-dual-title">同样两组数据，双纵轴一改，交叉点就移动</title>
    <desc id="fig-dual-desc">左右两个面板画的是同一组收入和利润率数据。左面板收入用左轴九十五到一百一十五，利润率用右轴六点五到八点五，两条线在三月交叉。右面板把利润率右轴收紧为六点五到八点零，线条仍然来自同一组数据，交叉却移到四月前后。</desc>
    <text x="60" y="18" font-size="10.5" fill="var(--muted)">左：收入轴 95–115；利润率轴 6.5–8.5</text>
    <text x="250" y="18" font-size="10.5" fill="var(--muted)">右：收入轴 95–115；利润率轴 6.5–8.0</text>
    <line x1="60" y1="180" x2="220" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="250" y1="180" x2="410" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="60,150 92,138 124,120 156,108 188,90 220,78" fill="none" stroke="var(--accent)" stroke-width="2.2"></polyline>
    <polyline points="60,60 92,72 124,90 156,102 188,114 220,126" fill="none" stroke="var(--gold)" stroke-width="2.2" stroke-dasharray="6 4"></polyline>
    <polyline points="250,150 282,138 314,120 346,108 378,90 410,78" fill="none" stroke="var(--accent)" stroke-width="2.2"></polyline>
    <polyline points="250,40 282,55 314,77 346,91 378,106 410,113" fill="none" stroke="var(--gold)" stroke-width="2.2" stroke-dasharray="6 4"></polyline>
    <circle cx="124" cy="90" r="5" fill="var(--text)"></circle>
    <circle cx="360" cy="99" r="5" fill="var(--text)"></circle>
    <g fill="var(--muted)" font-size="9.5">
      <text x="60" y="200">1 月</text><text x="92" y="200">2 月</text><text x="124" y="200">3 月</text><text x="156" y="200">4 月</text><text x="188" y="200">5 月</text><text x="220" y="200">6 月</text>
      <text x="250" y="200">1 月</text><text x="282" y="200">2 月</text><text x="314" y="200">3 月</text><text x="346" y="200">4 月</text><text x="378" y="200">5 月</text><text x="410" y="200">6 月</text>
      <text x="60" y="230">实线：收入（左轴）；虚线：利润率（右轴）</text>
      <text x="60" y="246">同一组数值，只因右轴范围不同，视觉交叉从 3 月移到 4 月前后。</text>
    </g>
  </svg>
  <figcaption>图 2：同一组收入与利润率数据，分别映射到左右两个纵轴。左图右轴为 6.5–8.5，两线在 3 月交叉；右图只把右轴收紧为 6.5–8.0，交叉就移到 4 月前后。数据没有变，变的是尺度；因此双轴图上的交点不能直接读成经济事件。</figcaption>
</figure>

## 图解：指数化对齐与双轴决策树

前两张图展示截断轴和双轴如何改变观感；下面两张图给出两个替代动作：把不同单位都指数化到同一基准，或在画双轴前先回答“是否真的必须共用一个图框”。

<figure>
  <svg role="img" aria-labelledby="fig-indexed-lines-title fig-indexed-lines-desc" viewBox="0 0 440 250" width="100%">
    <title id="fig-indexed-lines-title">收入与利润率都指数化到 100，同一纵轴看方向</title>
    <desc id="fig-indexed-lines-desc">收入从 100 升到 112（+12%）；利润率从 8.0% 降到 7.0%，指数化后从 100 降到 87.5（−12.5%）。两条线共用 80–115 的指数轴，不再需要左右双轴，也不会产生虚假交点。数据为教学假设。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">都改成“起点=100”，收入 +12%，利润率 −12.5%</text>
    <rect x="60" y="38" width="12" height="10" fill="var(--accent)"/><text x="78" y="47" font-size="9" fill="var(--muted)" font-family="inherit">收入指数</text>
    <rect x="150" y="38" width="12" height="10" fill="var(--gold)"/><text x="168" y="47" font-size="9" fill="var(--muted)" font-family="inherit">利润率指数</text>
    <line x1="50" y1="200" x2="410" y2="200" stroke="var(--border)" stroke-width="1.2"/>
    <line x1="50" y1="80" x2="50" y2="200" stroke="var(--border)" stroke-width="1.2"/>
    <text x="42" y="84" font-size="8" text-anchor="end" fill="var(--muted)" font-family="inherit">115</text>
    <text x="42" y="204" font-size="8" text-anchor="end" fill="var(--muted)" font-family="inherit">80</text>
    <polyline points="50,131.4 120,124.6 190,114.3 260,107.4 330,97.1 400,90.3" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
    <polyline points="50,131.4 120,140 190,149.6 260,158.6 330,167.1 400,174.3" fill="none" stroke="var(--gold)" stroke-width="2.2" stroke-dasharray="4 3"/>
    <g font-family="inherit" font-size="9" fill="var(--muted)" text-anchor="middle">
      <text x="50" y="222">1 月</text><text x="120" y="222">2 月</text><text x="190" y="222">3 月</text><text x="260" y="222">4 月</text><text x="330" y="222">5 月</text><text x="400" y="222">6 月</text>
      <text x="400" y="84" text-anchor="end" fill="var(--accent)">112</text>
      <text x="400" y="188" text-anchor="end" fill="var(--gold)">87.5</text>
    </g>
    <text x="20" y="244" font-size="8.5" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：起点=100 的指数；收入 100→112、利润率 8.0%→7.0% 为教学假设。</text>
  </svg>
  <figcaption>图 3：收入从 100 升到 112（+12%）；利润率从 8.0% 降到 7.0%，指数化后从 100 降到 87.5（−12.5%）。两条线共用 80–115 的指数轴，不再需要左右双轴，也不会产生虚假交点。单位：起点=100 的指数；数据为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-dual-axis-tree-title fig-dual-axis-tree-desc" viewBox="0 0 440 270" width="100%">
    <title id="fig-dual-axis-tree-title">画双轴前的决策树</title>
    <desc id="fig-dual-axis-tree-desc">先问两个序列是否同一单位：是则用单一轴；否则问是否必须同时看共同运动：否则并排小图或分开画；即使必须共用图框，也要标注两个轴、不用交点证明因果或时点。双轴不是默认选项。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">双轴不是默认：先问单位，再问是否必须共框</text>
    <rect x="130" y="44" width="180" height="40" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="220" y="62" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">两个序列是同一单位吗？</text>
    <line x1="220" y1="84" x2="220" y2="102" stroke="var(--border)" stroke-width="1.2"/>
    <text x="220" y="98" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">否</text>
    <rect x="130" y="104" width="180" height="40" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="220" y="122" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">必须同时看共同运动吗？</text>
    <line x1="130" y1="124" x2="70" y2="124" stroke="var(--border)" stroke-width="1.2"/>
    <text x="100" y="118" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">是</text>
    <rect x="20" y="140" width="150" height="54" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="95" y="160" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">单一轴 / 指数化</text>
    <text x="95" y="178" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">同一单位或起点=100</text>
    <line x1="310" y1="124" x2="370" y2="124" stroke="var(--border)" stroke-width="1.2"/>
    <text x="340" y="118" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">否</text>
    <rect x="320" y="140" width="110" height="54" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="375" y="160" font-size="8.5" text-anchor="middle" fill="var(--text)" font-family="inherit">并排小图</text>
    <text x="375" y="178" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">或分开画</text>
    <rect x="80" y="212" width="280" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"/>
    <text x="220" y="230" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">仍要共框：标注两个轴、写明单位与范围</text>
    <text x="220" y="246" font-size="8.2" text-anchor="middle" fill="var(--gold)" font-family="inherit">不把交点读成因果、拐点或买卖信号</text>
    <text x="20" y="266" font-size="8" fill="var(--muted)" font-family="inherit" text-anchor="start">图为判断流程，不是唯一规则；若行业规范要求双轴，仍须给出轴范围与文字摘要。</text>
  </svg>
  <figcaption>图 4：先问两个序列是否同一单位，是则用单一轴；否则问是否必须同时看共同运动，否则并排小图或分开画；即使必须共框，也要标注两个轴、写明单位与范围，不把交点读成因果、拐点或买卖信号。图为判断流程，不是唯一规则。</figcaption>
</figure>

## 稳健性

改用对数轴时，相同百分比变化对应相同高度，可避免高基数看起来变化更大，但对数轴和基期 = 100 都要求全部取值为正；把基期换成 6 月 = 100，方向不变；更稳妥的替代是拆成上下两个共享横轴的面板，各自保留单一纵轴；用增长率代替水平，收入增速为 +2.0%、+2.9%、+1.9%、+2.8%、+1.8%。利润率本身已经是百分比，它的“增速” -2.5%、-3.8%、-2.7%、-2.7%、-1.4% 是这个百分比自身的相对变化，不是百分点差值，读者容易误读，实务上更常用百分点变化。两组方向相反但幅度不同。若结论随轴范围改变，改变的就是图形，不是数据。站内变换约束与此一致：docs/03-data-and-technology.md 规定“价格和正值指数可以按区间起点设为一百；起点为零或负值时不允许该变换”，且利率类序列使用原始百分点、基点变化或明确标准化，不对零负利率直接做基期一百或同比增长。因此上文把利润率重基为 100 并算它的“增速”，只是误导手法的演示，不是本站推荐的画法。

组数与组宽本身是一种选择：OpenStax 说明直方图横轴标注数据本身、纵轴标注频数或相对频数，条形或组数需要挑选，常见做法是 5 到 15 组[3]。

## 局限

图形解读受读者习惯与配色影响，本文只讨论位置与尺度。双轴并非总是错误：单位不同且确实需要同时展示时可以保留，但必须标明两个单位、说明范围依据，并避免把交叉读成事件。截断纵轴对折线图有时可接受，对柱状图会破坏以长度表示数值的编码。本文数字为假设，也不能据此推断制图者的意图。本站的既定裁定优先于一般做法：验证图不采用双轴，不同量纲一律拆成上下两个共享横轴的面板，同量纲才允许共用纵轴或按起点指数化（见 HANDOFF 的预览图画法约定）。本文对双轴的几何分析只说明它如何制造被误读的交点，不构成在站内图表中使用双轴的许可。

分组（class）可由使用者任意设定或按规则设定，纵轴为频数、横轴为被测量变量，因此直方图能显示中心、离散度、偏度、异常值与多峰——这是 NIST/SEMATECH 手册给出的口径[2]。

## 复现

记录数据表、每个轴的 min 与 max、是否指数化或取对数、绘图代码与版本；用 `p` 公式重算关键点位置；报告交叉发生在哪个区间，而不是只说“两线交叉”。

## 结论强度

以上是描述性结论：轴的选择改变图形，交叉位置同时取决于数据与尺度，不能据此判断谁领先、是否存在因果或相关。可以说某图在特定轴范围下出现交叉；不能说该交叉代表经济事件。

散点图把 Y 放在纵轴、X 放在横轴以显示两个变量之间的关系，但没有任何统计程序能据此证明因果；NIST/SEMATECH 手册的这条界限同样适用于本文的双轴图[1]。范围声明：本文关于轴映射、截断轴、对数轴与双轴的判断，是教学几何推导；三条来源只支撑散点图坐标约定和直方图的定义与分箱，不替这些制图判断背书。

<!-- kp-supplement:start -->
## 知识点精读

### 坐标

**定义**：坐标是图表中把数值映射到位置和刻度的系统，常见笛卡尔坐标、时间轴和分类轴。

**机制**：坐标轴范围、起点和刻度间隔决定视觉斜率；截断坐标会放大或压缩变化，零点和负值处理也影响解读。

**例子**：例如同一价格序列用不同坐标范围显示，视觉波动可能截然不同。

**边界**：坐标不是中性背景；截断、非零起点和不等刻度会误导，时间轴不规则和数据点密度也会影响感知，需标注单位和范围。

### 双轴

**定义**：双轴是在同一图上用左右两个不同刻度的纵轴表示两组量，常用于比较不同单位或规模。

**机制**：双轴可显示相关性但刻度选择可制造或掩盖关系；轴对齐、颜色和标签决定可读性。

**例子**：例如GDP 与失业率单位不同，可用双轴展示趋势，但刻度可让两者看起来同步或背离。

**边界**：双轴不是默认选择；刻度操纵会误导，读者易误读交叉点，关系比较应用同一标准化或分面，双轴需明确标注和谨慎使用。

### 指数化

**定义**：指数化是把序列重新以某个基期为 100 或 1，便于比较不同规模序列的相对变化。

**机制**：指数化保留增长率但丢失绝对水平；基期选择、链式和同比会影响结果，不同序列需同基期。

**例子**：例如把两只股票都设为起点 100，可比较累计涨幅而非价格高低。

**边界**：指数化不是原始数据；基期操纵可夸大差异，绝对规模和波动被隐藏，分红、汇率和成分变化也可能使指数不可比。

### 对数

**定义**：对数坐标按比例而非绝对差显示数值，等距离代表相同百分比变化。

**机制**：对数轴适合长期增长、跨数量级和厚尾数据；零和负值无法显示，读者可能误读绝对差距。

**例子**：例如股票从 10 到 20 与 100 到 200 在对数轴上距离相同。

**边界**：对数不是默认；它压缩大值、改变视觉斜率，普通读者可能低估绝对变化，零值和极端值处理也受限，需明确标注。

### 分面

**定义**：分面是把数据按类别拆成多个同尺度小图，便于比较组间模式而不受双轴干扰。

**机制**：分面共享坐标或独立坐标影响可比性；小多图适合类别多、趋势比较和避免过度叠加。

**例子**：例如按国家分面展示通胀，能看出共同趋势和局部差异。

**边界**：分面不是简单切图；类别过多会碎片化，独立坐标会掩盖绝对差异，样本少的组噪声大，分面选择也可能隐藏总体模式。

### 散点

**定义**：散点图用两个坐标轴展示观测点的联合分布，可揭示相关性、聚类、异常和非线性。

**机制**：点的大小、透明度和拟合线可增加信息；过度绘制会遮挡，相关系数不能替代视觉模式。

**例子**：例如收入与消费的散点可显示非线性饱和和离群点。

**边界**：散点不是因果图；相关可能由第三变量造成，坐标轴截断和点密度会误导，拟合线也可能过度解读噪声。

### 热力

**定义**：热力图用颜色表示矩阵中数值大小，常用于相关性、地理、时间和分组比较。

**机制**：颜色刻度、分组顺序和缺失值处理决定解读；顺序聚类可揭示模式，但也会制造视觉分组。

**例子**：例如相关系数矩阵热力图显示资产联动，颜色深浅代表相关强弱。

**边界**：热力不是精确读数；色盲、打印和刻度选择会造成误读，聚类顺序可操纵，颜色也不适合精确比较，需附数值和清晰图例。

### 分布

**定义**：分布图展示数值的频率、密度、分位数或尾部，常见直方图、箱线图、密度图和 Q-Q 图。

**机制**：箱线图显示中位数和四分位，直方图显示频率，密度图平滑分布；尾部和多峰需专门检查。

**例子**：例如收益分布直方图可显示厚尾和偏度，箱线图可比较组间中位数和离散度。

**边界**：分布图不是只看平均；分箱、平滑和坐标会改变形状，箱线图隐藏多峰，平均值可能掩盖尾部和子群差异。

### 误导图表与无障碍

**定义**：误导图表通过截断坐标、 cherry-picking、错误比例、双轴和缺失基线扭曲结论；无障碍是让色盲、低视力和不同设备用户可读。

**机制**：误导常来自坐标操纵、图形面积与数值不符、选择性时间范围和因果暗示；无障碍需高对比、颜色冗余、文本替代和可缩放。

**例子**：例如截断纵轴让微小差异看起来巨大，红绿对比对色盲不友好。

**边界**：图表不是装饰；误导可能是有意或无意，无障碍也不是附加项，颜色 alone、动态图和低对比会排除用户，需从设计阶段处理。
### 数据与制度核对：坐标轴

把“坐标轴”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“双纵轴”时尤其要写明基期和折算方法。

第三是制度边界。视觉编码在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：坐标轴

学习“坐标轴”最容易停在定义。真正要练的是把它和“双纵轴”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“视觉编码”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，坐标轴的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，双纵轴的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“坐标轴”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“双纵轴”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

## 关联

- 必需先修：数据单位与统计口径（RES-001）。
- 相关与推荐阅读：存量与流量（RES-002）、协方差与相关性（RES-010）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 纵轴为 95–115，数值 107 的位置是多少？
2. 左轴 95–115、右轴 6.5–8.5 时，两线在几月交叉？
3. 为什么指数化之后两线不再交叉？
4. 用 100 字说明《坐标双轴与误导图表》里的核心指标，必须写出分母和单位。
5. 把“坐标轴”与“双纵轴”各写成一个可观察变量，并指出二者的时间差。
6. 给“视觉编码”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《坐标双轴与误导图表》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《坐标双轴与误导图表》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《坐标双轴与误导图表》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《坐标双轴与误导图表》中“坐标轴”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **反事实演算。** 从《坐标双轴与误导图表》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《坐标双轴与误导图表》中，核心来源[1]《NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot》（National Institute of Standards and Tec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：数据单位与统计口径（RES-001）。请结合《坐标双轴与误导图表》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** `(107 - 95) ÷ 20 = 0.60`。

**2.** 3 月：收入 `(105 - 95) ÷ 20 = 0.50`，利润率 `(7.5 - 6.5) ÷ 2 = 0.50`。

**3.** 因为两条序列使用同一单位（1 月 = 100），位置可以直接比较；一升一降不会相交。

**12.** 参考答案：来源[1]为 National Institute of Standards and Technology 的《NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot》（https://www.itl.nist.gov/div898/handbook/eda/section3/eda33q.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：数据单位与统计口径（RES-001）。结合本文的核心内容：例子：例如同一价格序列用不同坐标范围显示，视觉波动可能截然不同。 作答时还应写出边界或反例：例子：例如同一价格序列用不同坐标范围显示，视觉波动可能截然不同。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-005-01"></div>

<div data-photo="PH-RES-005-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] National Institute of Standards and Technology | 散点图把变量 Y 放在纵轴、变量 X 放在横轴，用于显示两个变量之间的关系；散点图能揭示关联，但没有任何统计程序能证明因果。 |
| [2] National Institute of Standards and Technology | 直方图把数据范围分成等宽的组（class），组的划分可由使用者任意设定或按规则设定；纵轴为频数、横轴为被测量变量，显示中心、离散度、偏度、异常值和多峰。 |
| [3] OpenStax | 直方图的横轴标注数据本身、纵轴标注频数或相对频数；条形或组数需要选择，常见为 5 到 15 组。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Statistical performance indicators (SPI): Pillar 1 data use score (scale 0-100)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Adjusted prevalence of persons aged 15 to 24 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 15 to 24 years)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Adjusted prevalence of persons aged 25 to 34 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 25 to 34 years)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Adjusted prevalence of persons aged 35 to 44 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 35 to 44 years)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Adjusted prevalence of persons aged 45 to 54 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 45 to 54 years)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. National Institute of Standards and Technology; SEMATECH. “Scatter Plot.” *NIST/SEMATECH e-Handbook of Statistical Methods*, 1.3.3.26. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33q.htm>（访问日期：2026-10-30）
2. National Institute of Standards and Technology; SEMATECH. “Histogram.” *NIST/SEMATECH e-Handbook of Statistical Methods*, 1.3.3.14. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33e.htm>（访问日期：2026-10-30）
3. Illowsky, B. and Dean, S. “Histograms, Frequency Polygons, and Time Series Graphs.” *Introductory Statistics 2e*, OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/2-2-histograms-frequency-polygons-and-time-series-graphs>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Statistical performance indicators (SPI): Pillar 1 data use score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.PIL1>（访问日期：2026-12-19）
8. World Bank. *Adjusted prevalence of persons aged 15 to 24 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 15 to 24 years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/adj_al_alot_dfcl_seeing_1524>（访问日期：2026-12-19）
9. World Bank. *Adjusted prevalence of persons aged 25 to 34 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 25 to 34 years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/adj_al_alot_dfcl_seeing_2534>（访问日期：2026-12-19）
10. World Bank. *Adjusted prevalence of persons aged 35 to 44 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 35 to 44 years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/adj_al_alot_dfcl_seeing_3544>（访问日期：2026-12-19）
11. World Bank. *Adjusted prevalence of persons aged 45 to 54 years with visual disabilities i.e. at least a lot of functional difficulty (% of persons aged 45 to 54 years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/adj_al_alot_dfcl_seeing_4554>（访问日期：2026-12-19）
