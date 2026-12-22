---
lang: zh-CN
title: 外部性、庇古税与总量控制：价格工具何时有效
slug: externalities-pigouvian-taxes-and-cap-and-trade
summary: 外部性让私人成本漏掉社会成本，庇古税用价格把损害装回决策，总量控制则直接限制排放数量。两种工具都能纠正过度生产，但价格确定性与数量确定性不能同时保证；损害测度、泄漏和交易成本决定它们何时有效。
---

> 读完这一篇，你能用边际外部损害给庇古税定一个起点，比较税收与可交易许可证在不确定下的差别，并判断“给污染定价”在哪些情形下反而失效。

## 定义

**外部性**（externality）指一项活动对第三方造成成本或收益，却没有通过价格结算。负外部性让私人边际成本低于社会边际成本，市场因此生产过多[1]。**庇古税**（Pigouvian tax）是按单位外部损害征收的矫正税，目标是让私人成本重新包含社会成本。**总量控制与交易**（cap-and-trade）先设定排放上限，再让受管制主体交易许可证；价格由稀缺程度决定，而不是由税务机关直接设定[2]。

本文把“价格工具”指为两类：一是直接给损害定价的税，二是通过许可证数量间接定价的排放权。两者都不是“让企业多交钱”这么简单，它们改变的是边际决策：多生产一单位，企业要多承担多少社会成本。

## 直觉

一家工厂每年排放 10 万吨二氧化碳，每吨造成 40 元损害，但排放本身不花钱。工厂只看到燃料、设备和人工，看不到这 400 万元外部损害，于是产量和排放都高于社会最优。

如果政府按每吨 40 元征税，工厂每多排一吨就多付 40 元。它有三种选择：少排、换工艺、继续排并交税。只要减排成本低于 40 元，减排就比交税便宜；高于 40 元，交税更便宜。税率把“社会愿意为少一吨损害付多少钱”变成企业的边际价格。

总量控制走另一条路：政府直接发 6 万吨许可证，工厂只能排放这么多。许可证不够时，减排成本低的工厂先减，成本高的工厂买许可证。许可证价格最后会落在“完成最后一吨减排要花多少钱”附近[2]。税先定价格、数量由企业反应决定；上限先定数量、价格由市场竞价决定。

## 正式表达

设私人边际成本为 `MPC`，边际外部损害为 `MEC`，社会边际成本为：

`MSC = MPC + MEC`

没有矫正时，企业按 `MPC = 价格` 决策，产量高于 `MSC = 价格` 时的社会最优产量。庇古税 `t` 的最优起点是目标产量处的边际外部损害：

`t* = MEC(Q*)`

如果边际损害随排放上升，`t*` 不是固定常数；用一个固定税率只在某一目标区间内接近最优。总量控制把 `Q` 直接限制在 `Q_cap`，许可证价格 `p` 在竞争性市场中接近边际减排成本：

`p ≈ MAC(Q_cap)`

其中 `MAC` 是边际减排成本。税收收入为 `t × Q`，许可证拍卖收入为 `p × Q_cap`；如果许可证免费发放，收入归持有者而不是政府，但数量约束仍然存在。损害估计本身也不是唯一数字：EPA 的说明显示，社会成本取决于贴现率、损害函数和排放情景[3]。

不确定性下有一个关键区别：如果边际损害比边际减排成本更陡，数量工具更接近最优；如果边际减排成本更陡，价格工具更接近最优。这就是价格工具与数量工具不能互相替代的原因，也是“先算损害还是先算成本”的实践分歧。

## 适用条件

1. **损害能被测度并按单位表达。** 庇古税要求知道每吨污染的大致边际损害；如果损害是阈值型、非线性的，固定税率可能严重偏离。
2. **边际损害相对稳定。** 税率一旦设定，企业会按它调整；损害随地点、时段、暴露人群变化很大时，统一税率会错配。
3. **排放点可界定、可计量。** 点源排放适合税收或许可证；农业面源、交通拥堵等非点源，计量和执法成本可能高于收益。
4. **泄漏可控。** 如果高污染生产转移到未管制地区，全球排放未必下降；边境调节、覆盖范围和跨区协议决定政策是否真的减少总损害。
5. **交易成本不吞掉节省。** 许可证市场需要登记、核查、处罚和二级市场；参与主体太少时，市场势力会压低或抬高价格。
6. **收入使用有交代。** 税收或拍卖收入可以降低其他扭曲税、直接返还或用于治理；不同的使用方式改变分配结果，但不改变边际减排激励。

## 例子与计算

假设某厂年排放 10 万吨二氧化碳，边际外部损害为 40 元/吨。减排选项如下（教学假设）：

| 减排量（万吨） | 边际减排成本（元/吨） | 累计减排成本（万元） |
| ---: | ---: | ---: |
| 0–2 | 20 | 40 |
| 2–4 | 40 | 80 |
| 4–6 | 60 | 120 |
| 6–8 | 90 | 180 |

没有政策时，排放 10 万吨，外部损害为 `40 × 10 万 = 400 万元`，减排成本为 0。

征 40 元/吨的庇古税后，工厂会减排前 4 万吨：前 2 万吨减排成本 20 元低于税，后 2 万吨等于税，继续减排不亏；第 5–6 万吨成本 60 元高于税，工厂宁愿交税。排放降到 6 万吨，缴税 `40 × 6 万 = 240 万元`，减排成本 `20 × 2 万 + 40 × 2 万 = 120 万元`。社会成本是减排成本加外部损害：`120 + 40 × 6 万 = 360 万元`，低于无政策时的 400 万元。

总量控制设上限 6 万吨，边际减排成本落在 40 元/吨，许可证价格约为 40 元；减排量和社会成本与 40 元税相同。若上限收紧到 4 万吨，最后 2 万吨的减排成本是 60 元，许可证价格升到 60 元；减排成本变为 `40 + 80 + 120 = 240 万元`，外部损害 `40 × 4 万 = 160 万元`，社会成本 400 万元。上限过紧，边际减排成本超过边际损害，社会为最后 2 万吨付出了高于损害的价格。

反过来，如果实际上边际损害是 60 元而不是 40 元，40 元税会少减排 2 万吨，而 4 万吨上限刚好接近最优。这个例子说明：谁更接近最优，取决于真实损害曲线和减排成本曲线，而不是工具名称。

以上均为教学假设，不是真实企业或真实碳市场数据。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-ext-mech-title fig-ext-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-ext-mech-title">外部性从私人成本漏损到政策矫正的机制</title>
    <desc id="fig-ext-mech-desc">工厂排放 10 万吨，每吨外部损害 40 元，私人账本漏掉 400 万元；庇古税 40 元/吨或许可证上限 6 万吨把边际损害装回决策，排放降到 6 万吨。图为教学示意，不是真实企业数据。</desc>
    <rect x="16" y="52" width="124" height="96" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="76" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">排放 10 万吨</text>
    <text x="30" y="98" font-size="10" fill="var(--muted)" font-family="inherit">燃料、设备、人工</text>
    <text x="30" y="118" font-size="10" fill="var(--muted)" font-family="inherit">私人成本看不到损害</text>
    <rect x="168" y="52" width="124" height="96" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="182" y="76" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">外部损害 400 万元</text>
    <text x="182" y="98" font-size="10" fill="var(--muted)" font-family="inherit">40 元/吨 × 10 万吨</text>
    <text x="182" y="118" font-size="10" fill="var(--muted)" font-family="inherit">第三方承担，不进价格</text>
    <rect x="320" y="52" width="124" height="96" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="334" y="76" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">产量与排放偏高</text>
    <text x="334" y="98" font-size="10" fill="var(--muted)" font-family="inherit">社会边际成本 &gt; 私人</text>
    <text x="334" y="118" font-size="10" fill="var(--muted)" font-family="inherit">市场均衡不是社会最优</text>
    <line x1="140" y1="100" x2="168" y2="100" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="292" y1="100" x2="320" y2="100" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="16" y="182" width="428" height="52" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="30" y="204" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">矫正：税 40 元/吨，或上限 6 万吨</text>
    <text x="30" y="224" font-size="10" fill="var(--muted)" font-family="inherit">企业每多排一吨，必须多付 40 元或少一吨许可证</text>
    <rect x="16" y="250" width="428" height="36" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="30" y="273" font-size="10.5" fill="var(--accent)" font-family="inherit">结果：排放 6 万吨；减排成本 120 万元 + 外部损害 240 万元 = 社会成本 360 万元</text>
  </svg>
  <figcaption>图 1：外部性的机制链。私人账本漏掉 400 万元外部损害，税或上限把边际损害装回企业决策，排放从 10 万吨降到 6 万吨。数值为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-ext-mac-title fig-ext-mac-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-ext-mac-title">边际减排成本阶梯与 40 元庇古税</title>
    <desc id="fig-ext-mac-desc">四段减排成本分别为 20、40、60、90 元/吨，每段 2 万吨；40 元税率接受前两段共 4 万吨减排，排放降到 6 万吨。图为教学算例，不是真实减排成本数据。</desc>
    <line x1="90" y1="236" x2="420" y2="236" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="90" y1="236" x2="90" y2="38" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="100" y="196" width="64" height="40" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="176" y="156" width="64" height="80" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="252" y="116" width="64" height="120" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="328" y="66" width="64" height="170" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <line x1="90" y1="156" x2="420" y2="156" stroke="var(--gold)" stroke-width="2"></line>
    <text x="426" y="160" font-size="10" fill="var(--gold)" font-family="inherit" text-anchor="end">税 40 元</text>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="132" y="188">20 元</text>
      <text x="208" y="148">40 元</text>
      <text x="284" y="108">60 元</text>
      <text x="360" y="58">90 元</text>
      <text x="132" y="256">0–2 万吨</text>
      <text x="208" y="256">2–4 万吨</text>
      <text x="284" y="256">4–6 万吨</text>
      <text x="360" y="256">6–8 万吨</text>
    </g>
    <text x="92" y="30" font-size="10.5" fill="var(--muted)" font-family="inherit">减排成本（元/吨）</text>
    <text x="32" y="150" font-size="10" fill="var(--accent)" font-family="inherit">税下减排</text>
    <text x="32" y="166" font-size="10" fill="var(--muted)" font-family="inherit">4 万吨</text>
  </svg>
  <figcaption>图 2：40 元税只接受成本低于或等于 40 元的减排段，共减排 4 万吨；成本 60 和 90 元的后两段继续交税更便宜。数值为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-ext-compare-title fig-ext-compare-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-ext-compare-title">庇古税与总量控制的五个比较维度</title>
    <desc id="fig-ext-compare-desc">庇古税固定价格、数量随反应变化，收入归政府；总量控制固定数量、价格由市场决定，拍卖收入归政府或免费发放给企业。两者在不确定、分配和交易成本上不同。图为教学对照，不是政策建议。</desc>
    <rect x="16" y="44" width="208" height="236" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="236" y="44" width="208" height="236" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="30" y="68" font-size="12" font-weight="650" fill="var(--accent)" font-family="inherit">庇古税</text>
    <text x="250" y="68" font-size="12" font-weight="650" fill="var(--accent)" font-family="inherit">总量控制</text>
    <g fill="var(--text)" font-size="10" font-family="inherit">
      <text x="30" y="96">价格确定</text><text x="250" y="96">数量确定</text>
      <text x="30" y="126">数量随企业反应变化</text><text x="250" y="126">价格随稀缺程度变化</text>
      <text x="30" y="156">税收归政府</text><text x="250" y="156">拍卖归政府，免费发放归企业</text>
      <text x="30" y="186">适合损害较稳定</text><text x="250" y="186">适合上限较确定</text>
      <text x="30" y="216">调整税率有政治成本</text><text x="250" y="216">配额分配有政治成本</text>
      <text x="30" y="246">价格下限可设，但难保数量</text><text x="250" y="246">价格上限可设，但难保交付</text>
    </g>
    <text x="16" y="24" font-size="10.5" fill="var(--muted)" font-family="inherit">同一个目标：让边际损害进入企业决策；差别在价格与数量哪个先被固定。</text>
  </svg>
  <figcaption>图 3：税与上限的对照。税先固定价格、数量由反应决定；上限先固定数量、价格由市场决定。两者都能把边际损害内部化，但价格确定性和数量确定性不可同时保证。教学对照，不是政策建议。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-ext-boundary-title fig-ext-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-ext-boundary-title">给外部性定价前要过的五道检查</title>
    <desc id="fig-ext-boundary-desc">依次检查损害能否按单位测度、边际损害是否稳定、排放点能否计量、是否发生泄漏、交易与执法成本是否可控。任何一项不通过，价格工具都可能把名义减排变成账面游戏。图为教学示意。</desc>
    <rect x="16" y="40" width="428" height="44" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="67" font-size="10.5" fill="var(--text)" font-family="inherit">1. 损害能按单位测度吗？不能 → 先做损害评估，不要急着定价</text>
    <rect x="16" y="94" width="428" height="44" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="121" font-size="10.5" fill="var(--text)" font-family="inherit">2. 边际损害稳定吗？不稳定 → 分区、分时或阈值型工具</text>
    <rect x="16" y="148" width="428" height="44" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="175" font-size="10.5" fill="var(--text)" font-family="inherit">3. 排放点可计量吗？面源 → 监控、投入品税或共同治理</text>
    <rect x="16" y="202" width="428" height="44" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="229" font-size="10.5" fill="var(--text)" font-family="inherit">4. 会泄漏到未管制地区吗？会 → 边境调节或更宽覆盖</text>
    <rect x="16" y="256" width="428" height="44" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="30" y="283" font-size="10.5" fill="var(--text)" font-family="inherit">5. 交易与执法成本可控吗？不可控 → 简化工具或直接监管</text>
  </svg>
  <figcaption>图 4：价格工具的适用边界。损害测度、边际稳定性、排放点计量、泄漏和交易成本五项都要过；这是教学检查表，不是政策模板。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-038-pm25-5-zh-t wbf-eco-038-pm25-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-038-pm25-5-zh-t">PM2.5 年均暴露浓度：五国（1990—2023）</title>
<desc id="wbf-eco-038-pm25-5-zh-d">世界银行 PM2.5 人口加权年均暴露浓度（微克/立方米），1990—2023 年五国完整年度序列，共 34 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,100.1 53.5,100.8 65.0,100.1 76.5,99.4 88.1,98.7 99.6,100.8 111.1,97.3 122.6,96.5 134.1,95.8 145.6,95.1 157.2,93.0 168.7,91.7 180.2,90.4 191.7,91.6 203.2,93.1 214.7,90.3 226.2,78.2 237.8,72.7 249.3,74.5 260.8,78.2 272.3,81.4 283.8,69.3 295.3,82.3 306.8,72.4 318.4,70.0 329.9,79.7 341.4,93.1 352.9,100.0 364.4,114.7 375.9,118.8 387.5,130.0 399.0,135.7 410.5,135.8 422.0,135.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,186.8 53.5,186.7 65.0,187.1 76.5,187.6 88.1,188.0 99.6,187.3 111.1,188.9 122.6,189.4 134.1,189.8 145.6,190.3 157.2,191.3 168.7,193.7 180.2,194.0 191.7,195.0 203.2,197.4 214.7,195.0 226.2,200.1 237.8,202.8 249.3,204.6 260.8,207.6 272.3,207.9 283.8,207.4 295.3,209.7 306.8,210.7 318.4,210.7 329.9,211.9 341.4,214.0 352.9,213.0 364.4,212.8 375.9,214.3 387.5,212.9 399.0,211.3 410.5,213.8 422.0,215.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,197.4 53.5,197.4 65.0,197.4 76.5,197.4 88.1,197.4 99.6,197.5 111.1,197.3 122.6,197.3 134.1,197.3 145.6,197.2 157.2,197.1 168.7,198.0 180.2,198.8 191.7,199.8 203.2,200.4 214.7,199.5 226.2,193.6 237.8,190.0 249.3,191.1 260.8,192.7 272.3,196.8 283.8,196.4 295.3,194.9 306.8,196.2 318.4,193.8 329.9,194.6 341.4,198.3 352.9,198.6 364.4,198.0 375.9,199.3 387.5,201.7 399.0,200.7 410.5,197.9 422.0,201.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,166.2 53.5,166.6 65.0,167.8 76.5,169.0 88.1,170.1 99.6,169.8 111.1,172.5 122.6,173.7 134.1,174.8 145.6,176.0 157.2,177.9 168.7,181.5 180.2,179.4 191.7,177.2 203.2,184.2 214.7,183.2 226.2,187.3 237.8,190.0 249.3,191.2 260.8,188.5 272.3,187.0 283.8,188.2 295.3,196.2 306.8,194.3 318.4,194.7 329.9,198.8 341.4,199.9 352.9,199.6 364.4,198.4 375.9,205.8 387.5,208.6 399.0,205.9 410.5,206.8 422.0,209.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,74.2 53.5,77.5 65.0,77.6 76.5,77.8 88.1,77.9 99.6,84.4 111.1,78.2 122.6,78.3 134.1,78.5 145.6,78.6 157.2,75.6 168.7,76.6 180.2,74.0 191.7,70.0 203.2,75.3 214.7,73.7 226.2,80.4 237.8,79.8 249.3,74.0 260.8,70.8 272.3,72.5 283.8,62.0 295.3,68.4 306.8,70.8 318.4,72.6 329.9,73.4 341.4,63.9 352.9,61.5 364.4,56.7 375.9,66.5 387.5,71.0 399.0,60.1 410.5,75.9 422.0,65.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">60.7 微克/立方米（年均）</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">3 微克/立方米（年均）</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：PM2.5 年均暴露浓度：五国（1990—2023）。单位：微克/立方米（年均）；样本：1990—2023 年5国完整年度序列，共 34 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（EN.ATM.PM25.MC.M3），见来源[13]；可复算数据表：docs/data-verification/wb-eco-038-pm25.csv。</figcaption>
</figure>

## 常见误解

**“庇古税一定等于全部外部损害。”** 最优税率等于目标产量处的边际外部损害，不是把总损害平均摊到每一吨。总损害包含存量影响，边际损害只看最后一吨。

**“总量控制一定比税更环保。”** 上限更紧当然排放更少，但过紧会让边际减排成本高于边际损害，社会为最后几吨付出过多。数量工具保证上限，不保证效率。

**“税收收入是额外收益，可以随便花。”** 税收是转移，不是资源；真正成本是减排和损害。收入使用影响分配和其余税负，但不能把转移收入当成社会净收益。

**“许可证免费发放和拍卖等价。”** 对边际减排激励可能等价，但分配差别很大：免费发放把稀缺租金送给现有排放者，拍卖把租金留给公共预算。

**“外部性都能用价格解决。”** 非点源、损害阈值、严重泄漏和高执法成本会让价格工具失灵；此时直接监管、技术标准或公共投资可能更有效。

## 关联

- 与 **ECO-005 需求、供给与市场均衡** 的关系：外部性使社会成本曲线高于私人成本曲线，均衡产量和价格要放在同一张供需图上读。
- 与 **ECO-010 外部性与公共品** 的关系：那一篇讲外部性定义、正负外部性和公共品；这一篇讲负外部性的政策工具、税率与上限的比较。
- 与 **ECO-009 竞争与垄断** 的关系：许可证市场也可能出现市场势力；竞争政策与环保政策要一起看。
- 与 **ECO-029 环境、能源与农业** 的关系：碳定价、能源转型和农业面源污染，是本文工具的具体应用场景。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 概念辨别：庇古税和总量控制分别固定了价格还是数量？哪一个更适合“损害上限绝对不能突破”的场景？
2. 计算：边际损害 30 元/吨，减排选项为 10 元、30 元、50 元各 1 万吨。征 30 元税时企业减排多少？社会成本是多少？
3. 适用条件：某地农业化肥面源污染难以计量，直接按化肥含氮量征税与给每块田发许可证，哪个更可行？说明理由。
4. 用 100 字说明“外部性、庇古税与总量控制：价格工具何时有效”里的核心指标，必须写出分母和单位。
5. 把“外部性与庇古税”与“总量控制与许可证交易”各写成一个可观察变量，并指出二者的时间差。
6. 给“价格工具的适用边界”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《外部性、庇古税与总量控制：价格工具何时有效》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《外部性、庇古税与总量控制：价格工具何时有效》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《外部性、庇古税与总量控制：价格工具何时有效》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《外部性、庇古税与总量控制：价格工具何时有效》中“外部性与庇古税”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“外部性与庇古税”。
12. **来源复核（高阶）。** 在《外部性、庇古税与总量控制：价格工具何时有效》中，核心来源[1]《Principles of Economics 3e, 12.1 The Economics of Pollution》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-005 需求、供给与市场均衡 的关系：外部性使社会成本曲线高于私人成本曲线，均衡产量和价格要放在同一张供需图上读。请结合《外部性、庇古税与总量控制：价格工具何时有效》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 12.1 The Economics of Pollution》（https://openstax.org/books/principles-economics-3e/pages/12-1-the-economics-of-pollution，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 ECO-005 需求、供给与市场均衡 的关系：外部性使社会成本曲线高于私人成本曲线，均衡产量和价格要放在同一张供需图上读。结合本文的核心内容：外部性（externality）指一项活动对第三方造成成本或收益，却没有通过价格结算。 作答时还应写出边界或反例：“税收收入是额外收益，可以随便花。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-038-01"></div>

<div data-photo="PH-ECO-038-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 用于核对负外部性、社会成本等于私人成本加外部成本，以及市场产量高于社会最优产量的定义；正文企业数字为教学示例。 |
| [2] OpenStax | 用于核对庇古税、可交易许可证、数量上限与价格工具的区别；正文不把税收收入或免费分配写成社会净收益。 |
| [3] U.S. Environmental Protection Agency | 用于核对社会成本估计依赖贴现率、损害函数和排放情景，不是单一固定数字；正文不把教学税率写成官方社会成本。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“B-READY: International Trade Pillar 1: Quality of Regulations for International Trade”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Taxes on international trade (% of revenue)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Producer Price for Millet (per tonne, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Producer Price for Millet (per tonne, current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Producer Price for Maize (per tonne, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Firms filling taxes electronically (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示空气污染这一典型负外部性的长期水平；人口加权浓度来自卫星与地面监测融合的估计值，不是单个城市或监测站的读数。 |

## 来源

1. OpenStax, *Principles of Economics 3e*, 12.1 The Economics of Pollution. https://openstax.org/books/principles-economics-3e/pages/12-1-the-economics-of-pollution
2. OpenStax, *Principles of Economics 3e*, 12.3 Market-Oriented Environmental Tools. https://openstax.org/books/principles-economics-3e/pages/12-3-market-oriented-environmental-tools
3. U.S. Environmental Protection Agency, *EPA's Report on the Social Cost of Greenhouse Gases: Estimates Incorporating Recent Scientific Advances*. https://www.epa.gov/environmental-economics
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *B-READY: International Trade Pillar 1: Quality of Regulations for International Trade — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.IT.P1>（访问日期：2026-12-19）
8. World Bank. *Taxes on international trade (% of revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.INTT.RV.ZS>（访问日期：2026-12-19）
9. World Bank. *Producer Price for Millet (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.MLT.CD>（访问日期：2026-12-19）
10. World Bank. *Producer Price for Millet (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.MLT.CN>（访问日期：2026-12-19）
11. World Bank. *Producer Price for Maize (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.MZE.CD>（访问日期：2026-12-19）
12. World Bank. *Firms filling taxes electronically (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.TAXE.ZS>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator EN.ATM.PM25.MC.M3: PM2.5 air pollution, mean annual exposure (micrograms per cubic meter)*. World Bank. <https://data.worldbank.org/indicator/EN.ATM.PM25.MC.M3>（访问日期：2026-12-21）
