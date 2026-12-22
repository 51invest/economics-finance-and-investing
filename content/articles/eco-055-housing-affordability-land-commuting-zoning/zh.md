---
lang: zh-CN
title: 住房可负担性：土地、通勤与分区
slug: housing-affordability-land-commuting-zoning
summary: >-
  住房可负担性不是单一的房价收入比，而是土地供给、分区密度、通勤成本和地方财政四本账的合成结果。本文把“可开发土地—容积率—通勤半径—可负担区间”串成一条链，说明为什么同样的收入在城市不同位置对应完全不同的住房选择。
---


## 定义与直觉

**住房可负担性（housing affordability）**通常用“房价收入比”或“租金收入比”衡量，但这两个指标只描述结果，不解释原因。同样 8 倍的房价收入比，可能来自土地稀缺、分区限制、通勤成本、建筑成本或低利率；政策药方完全不同。

把可负担性拆成四本账：**土地账**（可开发土地有多少、产权是否清楚）、**密度账**（容积率和建筑限高允许建多少）、**通勤账**（住得远是否能用交通换价格）、**财政账**（地方基础设施和公共服务如何筹资）。四本账合在一起，才决定一个收入群体能买或租到什么位置、什么面积[1][2]。

## 供给链

一个新区的住房供给上限可以写成：`Q = L × coverage × FAR / unit_size`。`L` 是可开发土地，`coverage` 是建筑覆盖率，`FAR` 是容积率，`unit_size` 是户均面积。

假设可开发土地 100 公顷，覆盖率 60%，容积率 2.0，户均 90 平方米：`Q = 100×10,000×0.6×2.0/90 ≈ 13,333` 套。若分区把容积率压到 1.0，供给降到 6,667 套；若户均面积降到 70 平方米，供给升到 17,143 套。供给弹性不是抽象概念，它由这三个参数决定。

需求侧看收入、利率和通勤成本。家庭每月可承受的住房支出约为收入的 30%—40%；若通勤每月多花 800 元、耗时多 1 小时，家庭愿意为靠近就业中心支付的溢价就会上升。土地供给不足时，溢价变成房价；交通改善时，溢价可能被通勤成本抵消。

## 正式表达与示例

假设一个城市新增 5,000 户需求，新区只能供 3,600 套（100 公顷、覆盖率 60%、容积率 1.2、户均 100 平方米）。缺口 1,400 套。

若政府把容积率从 1.2 提到 1.8，供给升到 5,400 套，缺口消失；但基础设施容量、学校学位和道路拥堵需要同步扩容，否则新增住户会把成本转成拥堵。若改为需求侧补贴，每户补贴 20 万元，总补贴 10 亿元，短期内提高支付能力，但不增加供给，价格可能被推高；补贴的受益者取决于谁先拿到资格。

若把地铁通勤时间从 60 分钟降到 30 分钟，外围住房的有效价格下降，部分需求从中心区外溢；但地铁建设成本需要财政或土地增值捕获来覆盖。以上数字均为教学假设。

## 财政与分配

住房供给不仅是建筑问题，也是财政问题。地方政府如果依赖土地出让收入，会把土地当成资产经营：少供地可以维持地价，多供地则压低地价、减少当期收入。这个激励与“降低房价”目标相反。

替代财源包括财产税、基础设施配套费、土地增值捕获和一般转移支付。财产税把地方收入与存量住房价值绑定，激励政府改善服务和基础设施；基础设施费让新增住户承担扩容成本；土地增值捕获让公共投资带来的地价上涨部分回流公共部门。

分配上，新增供给会压低租金和房价，受益者包括租户和首次购房者；受损者包括持有多个房产的家庭和依赖土地财政的部门。政策要识别受损者并设计过渡安排，而不是假设“建得越多，所有人越受益”。

一个可检验的推论是：如果一个城市供地增加但房价不降，可能是新增供给集中在高端、通勤配套不足，或需求侧信贷同步扩张。只看供地数量，不能判断可负担性是否改善[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-housing-affordability-land-commuting-zoning-1-title fig-housing-affordability-land-commuting-zoning-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-housing-affordability-land-commuting-zoning-1-title">住房可负担性的供给链</title>
<desc id="fig-housing-affordability-land-commuting-zoning-1-desc">五步链：可开发土地、分区密度、住房供给、通勤成本、可负担区间。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">住房可负担性的四本账</text>
<text x="24" y="54" font-size="11" text-anchor="start">土地、分区、供给、通勤、财政五步合成可负担区间。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">可开发土地</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">100 公顷</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">分区密度</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">FAR 1.2</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">住房供给</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">3600 套</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">通勤成本</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">60 分钟</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">可负担区间</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">收入 30%</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：住房可负担性的供给链；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-housing-affordability-land-commuting-zoning-2-title fig-housing-affordability-land-commuting-zoning-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-housing-affordability-land-commuting-zoning-2-title">容积率与住房供给</title>
<desc id="fig-housing-affordability-land-commuting-zoning-2-desc">同一块 100 公顷土地，三种容积率对应 3,600、5,400、7,200 套。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">三种容积率的供给上限</text>
<text x="24" y="54" font-size="11" text-anchor="start">FAR 1.2 供 3,600 套，1.8 供 5,400 套，2.</text>
<text x="24" y="68" font-size="11" text-anchor="start">4 供 7,200 套。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">FAR 1.2</text>
<rect x="178" y="78" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">3,600</text>
<text x="20" y="145" font-size="12">FAR 1.8</text>
<rect x="178" y="126" width="270" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">5,400</text>
<text x="20" y="193" font-size="12">FAR 2.4</text>
<rect x="178" y="174" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">7,200</text>
<text x="20" y="241" font-size="12">需求</text>
<rect x="178" y="222" width="250" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">5,000</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：套。</text>
</g>
</svg>
<figcaption>图 2：容积率与住房供给；教学假设，单位套。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-housing-affordability-land-commuting-zoning-3-title fig-housing-affordability-land-commuting-zoning-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-housing-affordability-land-commuting-zoning-3-title">城市区域的四象限</title>
<desc id="fig-housing-affordability-land-commuting-zoning-3-desc">两轴：供给弹性高低、通勤成本高低；四象限对应可负担、外围、中心紧张和双约束。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">供给弹性与通勤成本的四类区域</text>
<text x="24" y="54" font-size="11" text-anchor="start">供给弹性高、通勤成本低最可负担；两者都低则价格最紧。</text>
<text x="40" y="68" font-size="11">供给弹性高</text>
<text x="40" y="286" font-size="11">供给弹性低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">通勤成本低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">通勤成本高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">可负担</text>
<text x="108" y="130" font-size="11" text-anchor="start">供给足、通勤便宜</text>
<text x="108" y="170" font-size="11" font-weight="700">外围新区</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">通勤约束</text>
<text x="350" y="130" font-size="11" text-anchor="start">供给足、通勤贵</text>
<text x="350" y="170" font-size="11" font-weight="700">远郊</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">中心紧张</text>
<text x="108" y="244" font-size="11" text-anchor="start">供给紧、通勤便宜</text>
<text x="108" y="284" font-size="11" font-weight="700">核心区</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">双约束</text>
<text x="350" y="244" font-size="11" text-anchor="start">供给紧、通勤贵</text>
<text x="350" y="284" font-size="11" font-weight="700">稀缺地段</text>
</g>
</svg>
<figcaption>图 3：城市区域的四象限；对比分类示意。</figcaption>
</figure>

图 1 把土地、分区、供给、通勤和可负担性串成一条链；图 2 比较三种容积率下的住房供给；图 3 用“供给弹性—通勤成本”两轴划出四类城市区域。图中数字均为教学假设。

## 适用条件与边界

**边界一：土地不是均匀的。** 可开发土地受地形、洪涝、污染和产权纠纷限制；地图上的空地不一定能建。

**边界二：密度有外部成本。** 提高容积率会增加道路、学校、排水和公共空间压力；没有配套的密度可能降低生活质量。

**边界三：通勤有时间预算。** 家庭能接受的通勤时间有限；交通改善会改变城市边界，但也可能诱导更多长距离通勤。

**边界四：财政结构影响供给。** 依赖土地出让收入的地方政府，可能偏好高价地而非大量住房；财产税、基础设施费或土地增值捕获可以改变激励。

## 常见误解

**误解一：房价高就是土地不够。** 土地可能够，但分区、容积率、产权和基础设施限制供给；也可能是需求侧信贷或投资需求推高价格。

**误解二：建得密就一定可负担。** 密度提高供给，但若配套不足、通勤成本上升，实际可负担性未必改善。

**误解三：补贴总能帮到低收入者。** 需求侧补贴在供给不足时可能抬高价格；补贴设计要绑定供给增加或租住选项。

## 深化：供给弹性、通勤与管制归宿

**房价可负担性不是单一价格问题**。它等于房价或租金相对于收入的比例，受收入、供给、利率、通勤成本和人口流入共同影响。只看房价收入比，会忽略通勤时间、住房质量和公共服务。

**供给弹性**决定新增需求会不会变成价格。土地充足、审批快、建设成本低的城市，供给弹性高，人口流入更多转化为新建住房；土地受限、分区严格、审批慢的城市，供给弹性低，需求更多推高价格。

**分区管制的归宿**会转给谁？限制容积率和最小地块，会减少供给、提高房价，受益者是既有房主，受损者是租户和首次购房者；若管制同时保护环境和基础设施，收益也要计入。不能只看“管制有害”或“管制万能”。

**通勤成本**是房价的隐性组成部分。远郊房价低但通勤时间长、交通费高；靠近就业中心的住房贵，但节省时间。可负担性应按“住房+通勤”的总成本衡量，而不是单看房价。

**租金管制**短期保护租户，长期可能减少供给、降低维护、抑制流动；在供给弹性低的城市，效果更复杂。更有效的组合通常是“增加供给+交通基础设施+定向补贴”，而不是单一价格管制。

**测量**：房价收入比、租金收入比、通勤时间、空置率、开工建设量、审批周期。五个指标一起看，才能判断是“供给不足”“收入不足”还是“空间错配”。

**常见误用**：把高房价都归因于投机；把增加供给当成万能；忽略通勤和公共服务。住房政策要同时看供给、需求和空间结构。

## 政策组合与测量

单一工具很难解决住房可负担性。**增加供给**需要土地、审批、建设能力同步；只放土地不放审批，或只批项目不建交通，供给仍上不来。**定向补贴**能帮助低收入家庭，但若供给不增，补贴可能推高租金。**交通投资**能扩大可通勤范围，把远郊纳入就业市场，相当于增加土地供给。

**测量要按总成本**：住房支出加通勤时间价值、交通费和维护费。若远郊房价低 20%，但通勤多 1 小时、交通费多 10%，总成本可能更高。政策评估应看“可负担单元数量”和“通勤可达就业岗位数”，而不是平均房价。

**国际经验**：东京、新加坡、维也纳分别用轨道交通、组屋和 social housing 提高可负担性；共同点是供给和交通配套，而不是单一价格管制。

## 反证条件

住房可负担性的诊断依赖供给和需求的结构，以下变化会推翻政策结论：

1. **土地约束来自地形而非分区。** 若可开发土地被山体、水域或生态红线限制，放松分区对供给影响有限。
2. **通勤补贴替代建房。** 若交通投资能显著扩大可达范围，可负担性可以在不增加本地供给的情况下改善。
3. **建筑生产率停滞。** 若建筑成本因劳动力、材料和审批上升，增加土地供应也难转化为可负担住房。
4. **需求由投资者或外来人口驱动。** 若本地收入不是主要需求来源，房价收入比会低估真实支付能力。
5. **租金管制扭曲供给。** 若管制压低新建和维修激励，短期可负担性改善可能以长期短缺为代价。

可负担性不是单一房价收入比，而是土地、密度、通勤、财政和需求来源五本账的合计数。

## 反证条件（续）

还有一项：**住房存量是否被大量空置或错配。** 若空置房、第二套房和规划错配占存量比重高，增加新建对可负担性的短期影响会被稀释。

**实践含义：** 提高可负担性要同时问土地、密度、通勤和财政四本账；只放松一个环节，供给响应会被其他约束卡住。

**数据附注：** 房价收入比要用可支配收入和税后月供；只用总价和税前收入，会低估真实负担。

**范围说明：** 同时看产权、租期和区位；同样的房价收入比，不同 tenure 和通勤条件下的负担不同。

## 判读补充

住房可负担性还要把“通勤成本”计入价格。核心区房价低并不一定可负担，若通勤时间和交通支出很高，家庭实际预算可能更紧；分区限制减少供给，却也可能保护既有公共服务。判断政策，要比较土地供给、交通投资和分区规则三者对“住房+通勤”总成本的影响。

<figure>
  <svg role="img" aria-labelledby="fig-eco-055-4-boundary-title fig-eco-055-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-eco-055-4-boundary-title">四项边界条件检查</title>
    <desc id="fig-eco-055-4-boundary-desc">住房与土地、通勤、分区与城市空间、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数。</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">边界检查：4 项中 ≥3 项成立</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">住房与土地</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">通勤、分区与城市空间</text>
    <text x="254" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="14" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">03</text>
    <text x="26" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">数据口径</text>
    <text x="26" y="204" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">04</text>
    <text x="254" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">时间窗口</text>
    <text x="254" y="204" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="263" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">计数：0—2 项=假设；3—4 项=可外推</text>
    <text x="14" y="312" font-size="8.6" fill="var(--muted)" font-family="inherit" text-anchor="start">边界条件：3/4 项成立才外推（示意）；样本：本文教学假设；单位：项</text>
</svg>
  <figcaption>图 4：住房与土地、通勤、分区与城市空间、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数；样本：本文教学假设（ECO-055）；单位：图内数字标注。</figcaption>
</figure>

## 练习

1. 把房价收入比拆成土地、密度、通勤、财政四个变量，各写一句。
2. 100 公顷、覆盖率 50%、容积率 2.5、户均 80 平方米，计算供给套数。
3. 若容积率降到 1.5，重算上题供给，并说明缺口。
4. 比较需求侧补贴与容积率放松，哪一种更能增加实际住房供给？
5. 通勤时间缩短 20 分钟，可能如何改变外围住房的有效价格？
6. 地方财政依赖土地出让，会如何影响住房供给偏好？
7. 判断：提高密度一定能降低房价吗？写出两个反例条件。
8. 供给弹性低的城市，新增需求为什么更容易变成价格上涨？
9. 分区管制的收益和成本分别由谁承担？
10. 为什么只增加土地供应而不改善审批和交通，供给可能上不来？
11. 住房可负担性为什么要按“住房+通勤”总成本衡量？
12. **反事实演算。** 从《住房可负担性：土地、通勤与分区》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
13. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“住房与土地”的常见误读，用一个反例或数量级估算说明它为什么不成立。
14. **来源复核（高阶）。** 在《住房可负担性：土地、通勤与分区》中，核心来源[1]《Land Policies for Growth and Poverty Reduction》（World Bank）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
15. **跨文综合（高阶）。** 本文「关联」指出：先修 ECO-028；对照 ECO-044；相邻 ECO-029。请结合《住房可负担性：土地、通勤与分区》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**14.** 参考答案：来源[1]为 World Bank 的《Land Policies for Growth and Poverty Reduction》（https://openknowledge.worldbank.org/server/api/core/bitstreams/e2a263a5-307c-563e-b431-51a42583d446/content，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**15.** 参考答案：先修 ECO-028；对照 ECO-044；相邻 ECO-029。结合本文的核心内容：住房可负担性（housing affordability）通常用“房价收入比”或“租金收入比”衡量，但这两个指标只描述结果，不解释原因。 作答时还应写出边界或反例：边界一：土地不是均匀的。 可开发土地受地形、洪涝、污染和产权纠纷限制；地图上的空地不一定能建。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 ECO-028；对照 ECO-044；相邻 ECO-029。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-055-01"></div>

<div data-photo="PH-ECO-055-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] World Bank | 支持土地产权、土地市场与住房供给的制度框架。 |
| [2] OECD Publishing | 支持城市蔓延、通勤成本与紧凑城市政策的比较。 |
| [3] World Bank Data360 | 支持城市人口、建成区与空间数据口径。 |
| [4] World Bank | 支持集聚、土地密度与区域空间结构的分析框架。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Adjusted savings: net forest depletion (% of GNI)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Persons living in urban areas with adequate housing (% of persons living in urban areas with some degree of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Urban land area where elevation is below 5 meters (sq. km)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Urban land area where elevation is below 5 meters (% of total land area)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Urban land area (sq. km)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Persons aged 30 to 44 years with adequate housing (% of persons aged 30 to 44 years with any degree of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Klaus Deininger; World Bank, *Land Policies for Growth and Poverty Reduction*. World Bank, accessed 2026-11-23. <https://openknowledge.worldbank.org/server/api/core/bitstreams/e2a263a5-307c-563e-b431-51a42583d446/content>
2. OECD, *Rethinking Urban Sprawl: Moving Towards Sustainable Cities*. OECD Publishing, accessed 2026-11-23. <https://doi.org/10.1787/9789264189881-en>
3. World Bank, *Building Productive Cities for an Urbanizing World*. World Bank Data360, accessed 2026-11-21. <https://data360.worldbank.org/en/atlas/urban-development>
4. World Bank, *World Development Report 2009: Reshaping Economic Geography*. World Bank, accessed 2026-11-23. <https://documents.worldbank.org/en/publication/documents-reports/documentdetail/730971468139804495>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Adjusted savings: net forest depletion (% of GNI) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.DFOR.GN.ZS>（访问日期：2026-12-19）
8. World Bank. *Persons living in urban areas with adequate housing (% of persons living in urban areas with some degree of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_some_dfcl_urb>（访问日期：2026-12-19）
9. World Bank. *Urban land area where elevation is below 5 meters (sq. km) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.EL5M.UR.K2>（访问日期：2026-12-19）
10. World Bank. *Urban land area where elevation is below 5 meters (% of total land area) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.EL5M.UR.ZS>（访问日期：2026-12-19）
11. World Bank. *Urban land area (sq. km) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.TOTL.UR.K2>（访问日期：2026-12-19）
12. World Bank. *Persons aged 30 to 44 years with adequate housing (% of persons aged 30 to 44 years with any degree of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_any_dfcl_3044>（访问日期：2026-12-19）
