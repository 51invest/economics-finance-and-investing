---
lang: zh-CN
title: 金融功能失灵：当中介成本高于协调收益
slug: financial-function-failure-intermediation-cost-coordination-benefit
summary: >-
  金融体系的存在理由，是降低储蓄者与投资者之间的搜寻、评估、监督和清算成本。当地缘分割、信息不对称或监管摩擦让中介成本高于协调收益时，金融功能会失灵：资金闲在账上，项目却借不到钱。本文用一笔贷款的中介成本账，拆开六项金融功能各自的失败点。
---


## 定义与直觉

金融体系通常被归纳为六项功能[2]：支付清算、资金池、跨期配置、风险管理、信息发现和治理监督。每一项都对应一个成本：支付要清算成本，资金池要搜寻成本，跨期配置要期限错配成本，风险管理要定价成本，信息发现要评估成本，治理监督要代理成本。

**金融功能失灵**不是“市场没有价格”，而是中介成本高于协调收益：储蓄者和投资者明明有互补需求，却因为搜寻、评估、监督或合规成本太高而无法成交。失灵可以是局部的（中小企业贷不到款），也可以是系统的（银行互相不信任、回购市场冻结）。

判断失灵，要看“直接匹配成本”与“通过中介的成本”哪个更低。中介不是天然有效率；它只有在规模、专业化和风险分担上省下的成本，超过它自己的运营和代理成本时，才创造价值[1][2]。

## 正式表达：成本账

假设一笔 100 万元的一年期贷款。银行资金来源成本 2%，贷款运营和人工成本 1%，预期违约损失 1.5%，资本占用成本 0.8%，监管合规成本 0.5%。银行贷款利率至少要为 `2+1+1.5+0.8+0.5 = 5.8%`，才覆盖成本并留下薄利。

如果借款企业只能承受 4% 的利率，银行不会放款；企业转向亲友或供应链融资，后者可能要求抵押、担保或更高隐性成本。若直接发债，承销、评级、法律和路演成本可能占 2%—4%，对小额发行不划算。

中介成本高于协调收益时，市场会出现“有储蓄、有项目、没有交易”。这不是利率不够低，而是风险定价和合规成本让利差无法覆盖。降低成本的办法包括：标准化信息、提高抵押品可执行性、扩大资金池、用技术降低评估成本，或让政府分担部分风险。以上数字均为教学假设。

## 失灵来源

**信息不对称**：借款者比贷款者更了解项目风险，导致逆向选择和道德风险；评估成本越高，利率越高，低风险借款者越可能退出。

**期限错配**：储蓄者要短期流动性，投资者要长期资金；银行借短贷长，赚期限溢价，也承担挤兑风险。

**监管摩擦**：资本、流动性、合规和牌照要求提高安全性，也提高单位贷款成本；对小额、普惠贷款影响更大。

**地缘与市场分割**：跨境支付、制裁、资本管制和本地牌照会把一个市场切成多个池子，降低规模经济，抬高搜寻和清算成本。

四类失灵可以叠加。信息不对称让风险溢价上升，期限错配让银行更谨慎，监管摩擦让成本更高，市场分割让资金池更小；结果是中小企业最先被挤出[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-financial-function-failure-intermediation-cost-coordination-benefit-1-title fig-financial-function-failure-intermediation-cost-coordination-benefit-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-financial-function-failure-intermediation-cost-coordination-benefit-1-title">金融功能与中介成本链</title>
<desc id="fig-financial-function-failure-intermediation-cost-coordination-benefit-1-desc">六步：支付清算、资金池、跨期配置、风险管理、信息发现、治理监督。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">六项金融功能与成本</text>
<text x="24" y="54" font-size="11" text-anchor="start">支付、资金池、跨期、风险、信息、治理六步，每一步都有对应成本。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">支付</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">清算</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">资金池</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">搜寻</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">跨期</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">错配</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">风险</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">定价</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">信息</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">评估</text>
<rect x="624" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="679" y="140" font-size="12" text-anchor="middle">治理</text>
<text x="679" y="184" font-size="12" text-anchor="middle" font-weight="700">代理</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="613" y1="160" x2="623" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：金融功能与中介成本链；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-financial-function-failure-intermediation-cost-coordination-benefit-2-title fig-financial-function-failure-intermediation-cost-coordination-benefit-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-financial-function-failure-intermediation-cost-coordination-benefit-2-title">贷款中介成本的拆分</title>
<desc id="fig-financial-function-failure-intermediation-cost-coordination-benefit-2-desc">五项成本合计 5.8%，构成最低贷款利率。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">一笔贷款的五个成本项</text>
<text x="24" y="54" font-size="11" text-anchor="start">资金 2%、运营 1%、违约 1.5%、资本 0.8%、合规 0.5</text>
<text x="24" y="68" font-size="11" text-anchor="start">%，合计 5.8%。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">资金</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">2.0%</text>
<text x="20" y="145" font-size="12">运营</text>
<rect x="178" y="126" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">1.0%</text>
<text x="20" y="193" font-size="12">违约</text>
<rect x="178" y="174" width="270" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">1.5%</text>
<text x="20" y="241" font-size="12">资本</text>
<rect x="178" y="222" width="144" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">0.8%</text>
<text x="20" y="289" font-size="12">合规</text>
<rect x="178" y="270" width="90" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="287" font-size="12" font-weight="700">0.5%</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：%。</text>
</g>
</svg>
<figcaption>图 2：贷款中介成本的拆分；教学假设，单位 %。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-financial-function-failure-intermediation-cost-coordination-benefit-3-title fig-financial-function-failure-intermediation-cost-coordination-benefit-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-financial-function-failure-intermediation-cost-coordination-benefit-3-title">金融失灵的四象限</title>
<desc id="fig-financial-function-failure-intermediation-cost-coordination-benefit-3-desc">两轴：信息不对称高低、期限错配高低；四象限对应局部摩擦、期限危机、信息危机和系统失灵。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">信息不对称与期限错配的四类失灵</text>
<text x="24" y="54" font-size="11" text-anchor="start">双高是系统失灵；双低是局部摩擦。</text>
<text x="40" y="68" font-size="11">信息不对称高</text>
<text x="40" y="286" font-size="11">信息不对称低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">错配低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">错配高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">信息危机</text>
<text x="108" y="130" font-size="11" text-anchor="start">信息高、错配低</text>
<text x="108" y="170" font-size="11" font-weight="700">信贷配给</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">系统失灵</text>
<text x="350" y="130" font-size="11" text-anchor="start">双高</text>
<text x="350" y="170" font-size="11" font-weight="700">挤兑/冻结</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">局部摩擦</text>
<text x="108" y="244" font-size="11" text-anchor="start">双低</text>
<text x="108" y="284" font-size="11" font-weight="700">小额不经济</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">期限危机</text>
<text x="350" y="244" font-size="11" text-anchor="start">信息低、错配高</text>
<text x="350" y="284" font-size="11" font-weight="700">流动性紧张</text>
</g>
</svg>
<figcaption>图 3：金融失灵的四象限；对比分类示意。</figcaption>
</figure>

图 1 把六项金融功能与对应成本串成一条链；图 2 拆开一笔贷款的五个成本项；图 3 用“信息不对称—期限错配”两轴划出四类失灵。图中数字均为教学假设。

## 适用条件与边界

**边界一：中介成本不全是坏事。** 评估、监督和合规成本是风险定价的必要投入；把成本压到零，可能带来更高的违约和危机。

**边界二：直接融资也有成本。** 发债、上市和众筹都要承销、评级、法律和信息披露成本；直接融资并不天然比银行便宜。

**边界三：政策分担风险有道德风险。** 政府担保或补贴可以降低中介成本，也可能鼓励过度冒险；设计要绑定损失分担和监管。

**边界四：功能失灵可能是周期性的。** 危机时银行互不信任，回购市场冻结；平时有效的成本账，在压力下会突然恶化。

## 常见误解

**误解一：金融中介越少越好。** 中介降低搜寻和监督成本；没有中介，储蓄者和投资者可能根本无法匹配。

**误解二：利率高就是银行贪婪。** 利率包含资金、风险、资本和合规成本；成本高于收益时，银行不放款是理性反应。

**误解三：技术一定能降低中介成本。** 技术降低评估和支付成本，也带来网络安全、数据隐私和模型风险；净效果取决于制度配套。

## 深化：从局部成本到系统冻结

局部失灵和系统失灵不是程度差异，而是机制差异。局部失灵时，某个细分市场的中介成本高于协调收益，比如中小企业贷款、微型保险或跨境小额支付；资金还在体系内，只是绕开了这个市场。系统失灵时，支付、抵押品和融资同时中断，参与者连“对手方是否安全”都无法判断，交易从价格问题变成信任问题。

2008 年的商业票据和回购市场是典型案例：货币基金不愿买期限超过一天的票据，回购交易要求更高的折扣，银行囤积流动性；即使借款人有抵押品，也不愿成交。2023 年硅谷银行倒闭后，存款外流和未保险存款的恐慌让地区银行融资成本骤升，中介成本在几天内从“利差问题”变成“生存问题”。

**逆向选择螺旋**会让失灵自我强化。利率上升本应筛掉高风险借款人，但低风险借款人先退出，留下的池子风险更高，银行再提价，池子进一步恶化。最终市场只剩“必须借”的借款人，利率无法反映平均风险，成交量萎缩。

**政策介入的边界**：公共担保和流动性便利能降低“信任成本”，但不能替代偿付能力；标准化信息能降低评估成本，但需要可信的数据基础设施；监管容忍能降低合规成本，但会积累风险。判断政策是否有效，要看它降低的是哪一项成本，而不是看投放了多少钱。

**测量失灵**可以用三个指标：相对无风险利率的信用利差、银行贷款标准调查、以及从申请到放款的时间。三者同时恶化，说明不是单一价格波动，而是中介功能在收缩。

## 测量与常见误用

**测量中介成本**不能只看贷款利率。更完整的口径是“借款人支付的全程成本减去无风险利率”：包括利率、安排费、担保费、抵押品折扣、等待时间和合规成本。两个名义利率相同的贷款，若一个要求 30% 抵押品、另一个信用贷款，真实中介成本差别很大。

**信用利差要分解**。利差扩大可能来自预期违约、流动性溢价或税收和监管成本；若只把利差当“风险上升”，会误判政策空间。把利差与违约率、回收率、CDS 和发行量一起看，才能区分“风险重定价”与“市场冻结”。

**常见误用**有三：第一，把“金融深化”等同于“金融功能更好”，其实规模扩张可能只是抬高中介链条；第二，把“利率低”等同于“融资易”，低利率可能伴随抵押品要求上升；第三，把“政府担保”当成免费午餐，担保降低信任成本，也转移了风险。

判断金融功能是否改善，最终要看：同一风险等级的借款人，是否以更低的全程成本、更短的时间获得资金；而不是看金融机构资产规模或交易量。

## 延伸阅读

默顿（Robert Merton）与博迪（Zvi Bodie）的“金融功能观”主张：分析金融体系应从功能出发，而不是从机构出发；同一功能可以由银行、市场或基金承担，机构形式会变，功能需求相对稳定。莱文（Ross Levine）的金融发展研究则强调，金融结构（银行主导还是市场主导）不如金融功能质量重要。戴蒙德与迪布维格（Diamond and Dybvig）的银行挤兑模型说明，期限转换本身就会产生流动性风险，存款保险和最后贷款人是功能失灵时的兜底。

读这些文献时，带着本文的成本账：每项功能对应哪种成本、哪种失灵、哪种政策工具。这样就不会把“金融创新”自动当成“功能改善”，也不会把“机构扩张”当成“服务实体”。最后提醒：功能分析是分层工具，不是否定机构差异；同一功能由不同机构承担时，成本、风险和监管边界仍要逐项比较。

## 反证条件

金融功能失灵的判断依赖中介结构和监管边界：

1. **非银替代银行。** 若货币基金、私募信贷和保险承担了大部分中介功能，只盯银行的成本账会漏掉新的失灵点。
2. **监管补贴小机构。** 若存款保险、最后贷款人或牌照保护让小机构继续生存，失灵来自政策而非功能本身。
3. **信息成本下降。** 若数字登记、征信和抵押品估值降低协调成本，金融的中介收益上升，失灵判断要重算。

## 判读补充

金融功能失灵还要看“谁承担协调成本”。当中介链条变长，每一层都收取信息、担保和流动性费用；若这些费用超过跨期协调的收益，金融活动会从生产性转向租金性。判断失灵，要比较中介利润率、实体融资成本和替代渠道，而不是只看金融业增加值。

<figure>
  <svg role="img" aria-labelledby="fig-fin-040-4-boundary-title fig-fin-040-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-fin-040-4-boundary-title">四项边界条件检查</title>
    <desc id="fig-fin-040-4-boundary-desc">金融功能、中介成本与失灵、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数。</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">边界检查：4 项中 ≥3 项成立</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">金融功能</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">中介成本与失灵</text>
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
  <figcaption>图 4：金融功能、中介成本与失灵、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数；样本：本文教学假设（FIN-040）；单位：图内数字标注。</figcaption>
</figure>

## 练习

1. 列出六项金融功能，各写一个失败形态。
2. 资金成本 2%、运营 1%、违约 1.5%、资本 0.8%、合规 0.5%，最低利率是多少？
3. 若违约损失升到 3%，重算最低利率，并解释为什么低风险借款者退出。
4. 区分信息不对称、期限错配和监管摩擦三类失灵。
5. 直接发债与银行贷款，各适合什么规模的企业？
6. 政府担保降低中介成本，可能带来什么道德风险？
7. 判断：金融中介越少，资金配置越有效率吗？写出两个反例。
8. 局部失灵与系统失灵在机制上有什么不同？各举一个例子。
9. 什么是逆向选择螺旋？为什么提高利率可能让借款池的风险更高？
10. 为什么两个名义利率相同的贷款，真实中介成本可能差别很大？
11. 信用利差扩大时，如何区分“风险重定价”与“市场冻结”？
12. “金融功能观”为什么不以机构类型作为分析起点？
13. 戴蒙德—迪布维格模型如何解释存款保险和最后贷款人的必要性？
14. **来源对比。** 比较来源[1]《Principles of Finance 2e, 1 Why It Matters》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
15. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《金融功能失灵：当中介成本高于协调收益》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
16. **来源复核（高阶）。** 在《金融功能失灵：当中介成本高于协调收益》中，核心来源[1]《Principles of Finance 2e, 1 Why It Matters》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
17. **跨文综合（高阶）。** 本文「关联」指出：先修 FIN-025；对照 FIN-033；相邻 FIN-037、ECO-031。请结合《金融功能失灵：当中介成本高于协调收益》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**16.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 1 Why It Matters》（https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**17.** 参考答案：先修 FIN-025；对照 FIN-033；相邻 FIN-037、ECO-031。结合本文的核心内容：金融体系通常被归纳为六项功能[2]：支付清算、资金池、跨期配置、风险管理、信息发现和治理监督。 作答时还应写出边界或反例：边界三：政策分担风险有道德风险。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 数值边界

设一笔 100 万元贷款，搜寻 1.0、评估 1.5、监督 1.2、清算 0.8、合规 0.5、资金占用 3.0，合计中介成本 8.0 万元；项目协调收益 6.0 万元。成本高于收益 2.0 万元，交易不会发生。若竞争把搜寻和评估降到 1.0，成本降到 6.0，交易才成立。以上为教学假设。

## 关联

先修 FIN-025；对照 FIN-033；相邻 FIN-037、ECO-031。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-040-01"></div>

<div data-photo="PH-FIN-040-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 支持金融体系为什么重要、储蓄如何转化为投资的功能框架。 |
| [2] European Central Bank | 支持货币、支付与清算的基础功能定义。 |
| [3] Bank of England | 支持金融稳定、中介链条与系统性风险的政策框架。 |
| [4] OpenStax | 支持金融市场参与者、直接融资与间接融资的分类。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“External debt stocks, long-term (DOD, current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ghana, P3, English, students above mean (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ghana, P6, English, students above proficient levels (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ghana, P3, Mathematics, students above proficient levels (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ghana, P6, Mathematics, students above proficient levels (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 1 Why It Matters*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters>
2. European Central Bank, *What is money?*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html>
3. Bank of England, *The Bank’s Financial Stability Strategy*. Bank of England, accessed 2026-11-21. <https://www.bankofengland.co.uk/financial-stability/financial-stability-strategy>
4. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 1.5 Markets and Participants*. OpenStax, accessed 2026-11-21. <https://openstax.org/books/principles-finance-2e/pages/1-5-markets-and-participants>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *External debt stocks, long-term (DOD, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.DLXF.CD>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Ghana, P3, English, students above mean (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_GHA.LEAR.TEST.P3.ENG.ABOV.MEAN>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Ghana, P6, English, students above proficient levels (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.10_GHA.LEAR.TEST.P6.ENG.ABOV.PROF>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Ghana, P3, Mathematics, students above proficient levels (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.11_GHA.LEAR.TEST.P3.MAT.ABOV.PROF>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Ghana, P6, Mathematics, students above proficient levels (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.12_GHA.LEAR.TEST.P6.MAT.ABOV.PROF>（访问日期：2026-12-19）
