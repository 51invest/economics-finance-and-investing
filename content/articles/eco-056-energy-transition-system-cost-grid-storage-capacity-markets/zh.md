---
lang: zh-CN
title: 能源转型的系统成本：电网、储能与容量市场
slug: energy-transition-system-cost-grid-storage-capacity-markets
summary: >-
  风电和光伏的度电成本下降，不等于整个电力系统变便宜。间歇性电源需要电网扩容、储能、调峰和容量备用，这些“系统成本”不在组件报价里。本文把
  LCOE、系统成本与容量市场放进同一张账，算一个 60% 可再生能源系统的真实成本。
---


## 定义与直觉

**LCOE**（平准化度电成本）把一座电站的建设、燃料、运维和退役成本折成每度电的成本，用来比较同类电源。它不包括电网扩容、储能、调峰和备用容量，也不包括系统对间歇性的管理成本。

**系统成本**是让整个电力系统可靠运行所需的全部成本：发电、输配电网、储能、调峰机组、容量备用、辅助服务和弃电。LCOE 低的可再生能源，可能因为系统成本高而让总账单更贵；LCOE 高的调峰机组，可能在系统里不可替代。

**容量市场**是为“可用容量”付费，而不是只为发电量付费。它的理由是能量市场在极端稀缺时价格有上限，无法回收备用机组的固定成本；如果没有容量补偿，系统可能缺少足够的可靠容量[1][2]。

## 系统成本账

一个高比例可再生能源系统，至少有五类增量成本：

1. **电网扩容**：输电线路、变电站和配电网升级，把远方风光送到负荷中心。
2. **储能**：电池、抽水蓄能或压缩空气，把午间光伏移到晚间。
3. **调峰与灵活性**：燃气、水电或需求响应，填补风光出力不足的时段。
4. **容量备用**：极端天气和低概率高峰所需的可靠容量。
5. **弃电与 curtailment**：电网或储能不足时，被迫放弃的发电。

这些成本可以互相替代。更多储能可以减少调峰机组，更多电网可以减少弃电，更高需求响应可以减少容量备用。系统成本优化不是选一个“ cheapest” 电源，而是选一组成本最低的组合[3][4]。

## 正式表达与示例

假设一个 100 GW 峰值负荷的系统，目标 60% 电量来自风光。风光 LCOE 为 0.25 元/度，燃气调峰 LCOE 为 0.55 元/度。若只看 LCOE，风光占比越高越便宜。

但系统需要：电网扩容 800 亿元（折 0.03 元/度）、4 小时储能 30 GW（折 0.06 元/度）、调峰机组 20 GW（折 0.04 元/度）、容量备用 15 GW（折 0.02 元/度）。系统成本合计 0.15 元/度，风光组合的总成本从 0.25 升到 0.40 元/度；燃气调峰虽然 LCOE 高，但只承担 20% 电量，系统总成本可能更低。

这不是说可再生能源不好，而是说比较要在“同等可靠性”下做。若储能成本下降 40%、电网扩容延迟，系统成本会显著下降。以上数字均为教学假设，不是真实电网数据。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-energy-transition-system-cost-grid-storage-capacity-markets-1-title fig-energy-transition-system-cost-grid-storage-capacity-markets-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-energy-transition-system-cost-grid-storage-capacity-markets-1-title">电力系统的成本链</title>
<desc id="fig-energy-transition-system-cost-grid-storage-capacity-markets-1-desc">五步：发电 LCOE、电网扩容、储能、调峰备用、弃电。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">LCOE 之外的五类系统成本</text>
<text x="24" y="54" font-size="11" text-anchor="start">电网、储能、调峰、备用和弃电共同决定总成本。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">发电 LCOE</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">0.25 元</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">电网</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">+0.03</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">储能</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">+0.06</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">调峰备用</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">+0.06</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">系统总成本</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">0.40 元</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：电力系统的成本链；传导机制示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-energy-transition-system-cost-grid-storage-capacity-markets-2-title fig-energy-transition-system-cost-grid-storage-capacity-markets-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-energy-transition-system-cost-grid-storage-capacity-markets-2-title">电源组合的成本比较</title>
<desc id="fig-energy-transition-system-cost-grid-storage-capacity-markets-2-desc">三种组合：高可再生、高燃气、混合，比较 LCOE 与含系统成本的总成本。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">三种组合的 LCOE 与系统成本</text>
<text x="24" y="54" font-size="11" text-anchor="start">风光 60% 总成本 0.40；燃气 80% 总成本 0.47；混合</text>
<text x="24" y="68" font-size="11" text-anchor="start"> 50% 总成本 0.38。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">高可再生</text>
<rect x="178" y="78" width="144" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">0.40</text>
<text x="20" y="145" font-size="12">高燃气</text>
<rect x="178" y="126" width="169.2" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">0.47</text>
<text x="20" y="193" font-size="12">混合</text>
<rect x="178" y="174" width="136.8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">0.38</text>
<text x="20" y="241" font-size="12">仅LCOE最低</text>
<rect x="178" y="222" width="90" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">0.25</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：元/度。</text>
</g>
</svg>
<figcaption>图 2：3 类电源组合的成本算例；教学假设，单位元/度。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-energy-transition-system-cost-grid-storage-capacity-markets-3-title fig-energy-transition-system-cost-grid-storage-capacity-markets-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-energy-transition-system-cost-grid-storage-capacity-markets-3-title">电力系统的四类风险区</title>
<desc id="fig-energy-transition-system-cost-grid-storage-capacity-markets-3-desc">两轴：可再生占比高低、灵活性充足度高低；四象限对应低风险、储能约束、调峰约束和高风险。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">可再生占比与灵活性充足度</text>
<text x="24" y="54" font-size="11" text-anchor="start">高占比、低灵活性是高风险区；高灵活性可支撑更高占比。</text>
<text x="40" y="68" font-size="11">可再生占比高</text>
<text x="40" y="286" font-size="11">可再生占比低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">灵活性低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">灵活性高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">高风险</text>
<text x="108" y="130" font-size="11" text-anchor="start">高占比、低灵活</text>
<text x="108" y="170" font-size="11" font-weight="700">缺储能/备用</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">储能约束</text>
<text x="350" y="130" font-size="11" text-anchor="start">高占比、高灵活但储能不足</text>
<text x="350" y="170" font-size="11" font-weight="700">长时缺口</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">调峰约束</text>
<text x="108" y="244" font-size="11" text-anchor="start">低占比、低灵活</text>
<text x="108" y="284" font-size="11" font-weight="700">峰值紧张</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">低风险</text>
<text x="350" y="244" font-size="11" text-anchor="start">低占比、高灵活</text>
<text x="350" y="284" font-size="11" font-weight="700">系统充裕</text>
</g>
</svg>
<figcaption>图 3：电力系统的四类风险区；对比分类示意。</figcaption>
</figure>

图 1 把 LCOE 之外的五类系统成本串成一条链；图 2 比较三种电源组合的 LCOE 与系统成本；图 3 用“可再生占比—灵活性充足度”两轴划出四个系统风险区。图中数字均为教学假设。

## 适用条件与边界

**边界一：系统成本高度本地化。** 资源禀赋、电网结构、负荷曲线和跨区输电能力不同，同一个技术在不同地区的系统成本差异很大。

**边界二：容量市场可能过度付费。** 如果容量需求预测偏高、拍卖设计不竞争，容量市场会给备用机组过多报酬；反过来，容量不足会导致停电风险。

**边界三：储能不是万能。** 4 小时电池适合日间转移，不适合季节性缺电；长时储能、氢、水电和需求响应各有适用时间尺度。

**边界四：政策工具会改变相对成本。** 碳价、配额和补贴会改变不同电源的竞争力；比较系统成本时要说明政策口径。

## 常见误解

**误解一：LCOE 低就是系统便宜。** LCOE 只覆盖电站自身，不覆盖电网、储能和备用。

**误解二：可再生能源占比越高越难。** 难度取决于灵活性资源；有足够储能、电网和需求响应时，高占比可以稳定运行。

**误解三：容量市场就是补贴化石燃料。** 容量市场可以中立地购买可靠性，储能、需求响应和可调负荷也能参与；设计不当才会变成化石燃料补贴。

## 深化：系统成本、储能与容量市场

**平准化度电成本（LCOE）不是系统成本**。LCOE 只算发电环节的资本和运营成本，不含并网、备用、储能和消纳成本。风电和光伏的 LCOE 很低，但出力波动需要备用和储能，系统总成本可能高于基荷电源。

**系统成本**包括：发电、输电、配电、备用容量、储能、调峰和弃电。新能源占比越高，系统成本越从“电量成本”转向“容量成本”和“灵活性成本”。比较电源时，要用系统 LCOE 或“价值/成本比”，而不是单机 LCOE。

**储能的经济性**取决于价差、循环寿命和容量成本。日内价差大、弃电多、辅助服务价格高的市场，储能收益好；价差小、容量成本高的市场，储能只能靠容量补偿。储能不是“免费调峰”，它也有损耗和衰减。

**容量市场**为“可调度容量”付费，防止只有能量市场时投资不足。设计难点是：如何定义可用容量、如何处理新能源的置信容量、如何避免过度支付。能量市场加容量市场，还是单一稀缺定价，取决于市场结构和可靠性偏好。

**电网与审批**是常被忽略的瓶颈。输电线路、并网排队和土地许可决定新能源能否送出；电网投资周期长，若不同步，发电建好了也送不出去。

**常见误用**：用 LCOE 比较可调度性不同的电源；把储能当成无损；忽略电网和消纳成本。能源转型的成本要按系统算，不能按单机算。

## 案例：鸭子曲线与容量市场

**加州“鸭子曲线”** 是新能源高渗透的典型：中午光伏出力高、净负荷低，傍晚光伏退坡、居民用电上升，净负荷快速爬坡。系统需要更多灵活性资源：储能、需求响应、快速启停机组和跨区输电。只增加光伏不增加灵活性，会导致中午弃电、傍晚缺电。

**德州**采用能量市场加稀缺定价，依赖价格尖峰激励可调度容量；**英国**采用容量市场，为可靠容量付费。两种模式都能维持可靠性，但分配风险和投资激励不同：稀缺定价让用户暴露于高价，容量市场让用户支付固定容量费。

**储能收益**要看三块：能量套利（低买高卖）、辅助服务（调频、备用）、容量补偿。只有能量套利时，价差小的市场很难收回投资；容量市场或长期合同能降低融资成本。

**结论**：能源转型的政策组合要同时处理发电、电网、储能和需求侧，不能用单一 LCOE 或单一市场设计判断成败。

## 系统成本判读清单

评估能源转型的系统成本，先把“发电便宜”与“用电可靠”分开，再逐项核对：

1. **成本口径含不含电网和储能？** 只比较平准化发电成本（LCOE）会漏掉输配、调峰和备用容量；系统成本要看完整资产组合。
2. **容量价值由谁支付？** 能量市场、容量市场、战略储备和需求响应各承担一部分；没有容量价格，尖峰时段会缺投资。
3. **储能赚的是哪一段价差？** 日内套利、辅助服务和容量补偿的收益结构不同；只靠峰谷价差的项目对政策变化很敏感。
4. **电网拥堵发生在哪里？** 输电走廊、并网排队和地方反对决定项目能否落地；资源好不等于送得出去。
5. **政策工具是否会互相打架？** 补贴、碳价、容量市场和优先调度叠加时，可能过度建设或压低灵活资源收益。
6. **谁承担转型的分布成本？** 电价、税收、就业和社区补偿的分配，决定项目能否获得持续政治支持。

系统成本不是一张单价的表，而是一组资产、合约和备用能力的组合账。

## 反证条件

系统成本的判断依赖技术成本和电网条件，以下变化会改变结论：

1. **储能成本下降快于预期。** 若长时储能和需求响应成本大幅下降，系统成本会低于静态估算。
2. **输电瓶颈持续。** 若并网排队和走廊建设滞后，便宜发电无法送达，系统成本被拥堵抬高。
3. **容量市场过度支付。** 若容量机制奖励现有机组而非新增灵活资源，成本上升而可靠性不升。
4. **需求灵活性被低估。** 若工业负荷、电动车和热泵能大规模错峰，尖峰容量需求下降。
5. **政策叠加。** 若补贴、碳价和优先调度同时鼓励同一种资源，会出现过度建设或价格信号失灵。

系统成本不是静态的 LCOE 加总，而是技术学习、电网约束、容量机制和需求弹性的联合结果。

## 反证条件（续）

还有一项：**系统成本的分摊期。** 若电网和储能投资用 30 年摊销、发电资产用 15 年，比较不同技术的总成本时要统一资本成本和寿命，否则会系统性偏向短寿命资产。

<figure>
  <svg role="img" aria-labelledby="eco-056-zh-fig4-title eco-056-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-056-zh-fig4-title">边界条件判断卡</title>
    <desc id="eco-056-zh-fig4-desc">四个条件分别检查能源转型、电网、储能与容量市场、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">能源转型</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">电网、储能与容量市场</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查能源转型、电网、储能与容量市场、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-056-renewable-electricity-5-zh-t wbf-eco-056-renewable-electricity-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-056-renewable-electricity-5-zh-t">可再生能源发电量占比：五国（1990—2021）</title>
<desc id="wbf-eco-056-renewable-electricity-5-zh-d">世界银行可再生能源发电量占总发电量比重，1990—2021 年五国完整年度序列，共 32 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,149.6 54.3,157.0 66.5,160.4 78.8,158.3 91.0,158.5 103.3,154.2 115.5,160.5 127.8,160.7 140.1,158.6 152.3,163.8 164.6,164.0 176.8,155.2 189.1,160.3 201.4,170.1 213.6,165.6 225.9,165.8 238.1,168.1 250.4,169.2 262.6,160.2 274.9,159.5 287.2,155.8 299.4,163.2 311.7,150.8 323.9,150.7 336.2,143.4 348.5,136.5 360.7,132.0 373.0,132.0 385.2,129.1 397.5,125.0 409.7,120.3 422.0,119.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,183.6 54.3,186.6 66.5,189.8 78.8,187.6 91.0,190.4 103.3,186.5 115.5,183.5 127.8,185.8 140.1,191.0 152.3,193.0 164.6,193.8 176.8,199.0 189.1,192.3 201.4,191.2 213.6,192.2 225.9,192.6 238.1,190.0 250.4,193.4 262.6,191.0 274.9,186.3 287.2,186.9 299.4,179.0 311.7,180.1 323.9,177.7 336.2,176.4 348.5,175.4 360.7,169.2 373.0,161.5 385.2,162.0 397.5,159.0 409.7,151.5 422.0,150.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,184.4 54.3,182.0 66.5,188.4 78.8,183.6 91.0,196.7 103.3,191.1 115.5,192.2 127.8,189.5 140.1,188.9 152.3,191.5 164.6,188.2 176.8,188.6 189.1,189.8 201.4,184.6 213.6,185.7 225.9,190.8 238.1,187.0 250.4,192.0 262.6,191.3 274.9,190.5 287.2,190.5 299.4,187.3 311.7,188.9 323.9,186.0 336.2,180.3 348.5,173.3 360.7,171.4 373.0,165.7 385.2,162.4 397.5,156.6 409.7,150.1 422.0,147.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,214.1 54.3,215.3 66.5,213.3 78.8,212.4 91.0,210.4 103.3,208.9 115.5,209.1 127.8,211.4 140.1,210.3 152.3,207.6 164.6,201.1 176.8,199.8 189.1,195.4 201.4,195.3 213.6,188.1 225.9,184.4 238.1,180.2 250.4,170.2 262.6,167.8 274.9,162.5 287.2,160.2 299.4,146.7 311.7,137.0 323.9,133.1 336.2,125.2 348.5,113.0 360.7,113.1 373.0,97.9 385.2,91.7 397.5,72.9 409.7,56.7 422.0,75.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,133.1 54.3,139.5 66.5,147.3 78.8,151.9 91.0,145.5 103.3,160.7 115.5,166.4 127.8,165.5 140.1,162.9 152.3,168.2 164.6,173.9 176.8,175.5 189.1,178.6 201.4,183.5 213.6,178.3 225.9,172.6 238.1,166.5 250.4,163.0 262.6,162.1 274.9,168.8 287.2,170.4 299.4,169.0 311.7,165.4 323.9,169.0 336.2,166.9 348.5,170.6 360.7,175.5 373.0,173.4 385.2,170.2 397.5,163.3 409.7,152.1 422.0,154.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">48.2 % 发电量</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.2 % 发电量</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：可再生能源发电量占比：五国（1990—2021）。单位：% 发电量；样本：1990—2021 年5国完整年度序列，共 32 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（EG.ELC.RNEW.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-eco-056-renewable-electricity.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-056-td-losses-6-zh-t wbf-eco-056-td-losses-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-056-td-losses-6-zh-t">输配电损耗率：五国（1990—2024）</title>
<desc id="wbf-eco-056-td-losses-6-zh-d">世界银行电力输配损耗占发电量比重，1990—2024 年五国完整年度序列，共 35 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,187.1 53.2,185.9 64.4,185.7 75.5,184.8 86.7,190.6 97.9,184.8 109.1,186.4 120.2,186.9 131.4,188.5 142.6,187.4 153.8,187.7 164.9,187.2 176.1,186.7 187.3,189.5 198.5,190.4 209.6,188.2 220.8,190.2 232.0,191.4 243.2,192.1 254.4,192.7 265.5,192.5 276.7,194.8 287.9,194.3 299.1,194.5 310.2,197.2 321.4,198.5 332.6,199.5 343.8,200.6 354.9,201.0 366.1,202.5 377.3,204.2 388.5,206.5 399.6,208.7 410.8,210.1 422.0,210.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,173.8 53.2,187.3 64.4,185.8 75.5,184.7 86.7,187.5 97.9,187.4 109.1,188.0 120.2,193.9 131.4,193.3 142.6,195.2 153.8,195.2 164.9,202.9 176.1,192.2 187.3,195.7 198.5,190.9 209.6,191.5 220.8,192.0 232.0,192.3 243.2,195.3 254.4,191.8 265.5,192.9 276.7,194.0 287.9,192.4 299.1,193.5 310.2,195.5 321.4,195.1 332.6,195.6 343.8,197.3 354.9,199.2 366.1,199.8 377.3,200.9 388.5,201.2 399.6,201.8 410.8,203.4 422.0,201.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,201.1 53.2,200.6 64.4,200.7 75.5,201.1 86.7,201.6 97.9,201.6 109.1,202.8 120.2,201.6 131.4,201.3 142.6,202.0 153.8,202.8 164.9,203.3 176.1,201.3 187.3,201.0 198.5,202.2 209.6,203.1 220.8,203.3 232.0,203.6 243.2,202.6 254.4,202.6 265.5,205.0 276.7,203.9 287.9,205.6 299.1,203.3 310.2,205.0 321.4,206.2 332.6,203.6 343.8,206.6 354.9,203.9 366.1,203.7 377.3,201.9 388.5,201.0 399.6,204.6 410.8,200.0 422.0,201.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,203.5 53.2,213.9 64.4,215.3 75.5,210.0 86.7,203.2 97.9,200.9 109.1,201.5 120.2,205.4 131.4,203.1 142.6,204.1 153.8,193.7 164.9,195.2 176.1,201.1 187.3,202.6 198.5,201.7 209.6,200.9 220.8,202.6 232.0,201.7 243.2,201.0 254.4,204.0 265.5,206.5 276.7,204.9 287.9,205.7 299.1,206.2 310.2,206.1 321.4,205.5 332.6,205.4 343.8,204.4 354.9,204.2 366.1,202.0 377.3,201.1 388.5,202.3 399.6,201.9 410.8,199.6 422.0,198.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,111.7 53.2,112.1 64.4,117.9 75.5,119.4 86.7,120.6 97.9,115.0 109.1,103.7 120.2,102.7 131.4,94.2 142.6,72.0 153.8,62.8 164.9,56.7 176.1,66.5 187.3,65.6 198.5,72.8 209.6,76.2 220.8,85.6 232.0,91.0 243.2,100.7 254.4,100.9 265.5,108.7 276.7,110.7 287.9,114.5 299.1,115.8 310.2,122.5 321.4,122.4 332.6,124.5 343.8,125.8 354.9,128.1 366.1,130.3 377.3,122.5 388.5,129.0 399.6,139.3 410.8,140.6 422.0,141.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">30.8 % 发电量</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.2 % 发电量</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：输配电损耗率：五国（1990—2024）。单位：% 发电量；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（EG.ELC.LOSS.ZS），见来源[14]；可复算数据表：docs/data-verification/wb-eco-056-td-losses.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-056-electricity-access-7-zh-t wbf-eco-056-electricity-access-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-056-electricity-access-7-zh-t">电力普及率：五国（2000—2024）</title>
<desc id="wbf-eco-056-electricity-access-7-zh-d">世界银行获得电力供应人口占总人口比重，2000—2024 年五国完整年度序列，共 25 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,69.9 57.8,68.7 73.7,67.9 89.5,67.1 105.3,65.9 121.2,65.1 137.0,63.9 152.8,62.7 168.7,61.5 184.5,60.3 200.3,57.9 216.2,57.1 232.0,57.1 247.8,56.7 263.7,56.7 279.5,56.7 295.3,56.7 311.2,56.7 327.0,56.7 342.8,56.7 358.7,56.7 374.5,56.7 390.3,56.7 406.2,56.7 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,56.7 57.8,56.7 73.7,56.7 89.5,56.7 105.3,56.7 121.2,56.7 137.0,56.7 152.8,56.7 168.7,56.7 184.5,56.7 200.3,56.7 216.2,56.7 232.0,56.7 247.8,56.7 263.7,56.7 279.5,56.7 295.3,56.7 311.2,56.7 327.0,56.7 342.8,56.7 358.7,56.7 374.5,56.7 390.3,56.7 406.2,56.7 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,56.7 57.8,56.7 73.7,56.7 89.5,56.7 105.3,56.7 121.2,56.7 137.0,56.7 152.8,56.7 168.7,56.7 184.5,56.7 200.3,56.7 216.2,56.7 232.0,56.7 247.8,56.7 263.7,56.7 279.5,56.7 295.3,56.7 311.2,56.7 327.0,56.7 342.8,56.7 358.7,56.7 374.5,56.7 390.3,56.7 406.2,56.7 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,56.7 57.8,56.7 73.7,56.7 89.5,56.7 105.3,56.7 121.2,56.7 137.0,56.7 152.8,56.7 168.7,56.7 184.5,56.7 200.3,56.7 216.2,56.7 232.0,56.7 247.8,56.7 263.7,56.7 279.5,56.7 295.3,56.7 311.2,56.7 327.0,56.7 342.8,56.7 358.7,56.7 374.5,56.7 390.3,56.7 406.2,56.7 422.0,56.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 57.8,208.5 73.7,207.3 89.5,194.9 105.3,198.9 121.2,181.3 137.0,184.9 152.8,167.4 168.7,160.2 184.5,156.6 200.3,151.4 216.2,138.6 232.0,137.0 247.8,124.2 263.7,116.2 279.5,104.6 295.3,98.2 311.2,89.5 327.0,73.9 342.8,73.1 358.7,70.7 374.5,58.3 390.3,59.9 406.2,58.7 422.0,57.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">103.2 % 人口</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">57.1 % 人口</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：电力普及率：五国（2000—2024）。单位：% 人口；样本：2000—2024 年5国完整年度序列，共 25 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（EG.ELC.ACCS.ZS），见来源[15]；可复算数据表：docs/data-verification/wb-eco-056-electricity-access.csv。</figcaption>
</figure>

## 练习

1. 区分 LCOE 与系统成本，各列出三项包含与不包含的内容。
2. 风光 LCOE 0.25、系统成本 0.15，总成本是多少？
3. 若储能成本下降 40%，把储能项从 0.06 降到 0.036，重算总成本。
4. 比较更多储能与更多电网两种方案，各适合什么条件？
5. 容量市场在什么情况下必要？什么情况下可能过度付费？
6. 4 小时电池与长时储能各适合什么时间尺度？
7. 判断：可再生能源占比 60% 一定需要 20 GW 调峰机组吗？写出条件。
8. 为什么风电光伏的 LCOE 低，系统成本却可能更高？
9. 容量市场要解决什么问题？设计难点在哪？
10. 鸭子曲线说明新能源高渗透下系统需要什么资源？
11. 能量市场稀缺定价与容量市场在风险分配上有什么不同？
12. **图表解读。** 观察图 1“电力系统的成本链”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
13. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“能源转型”。
14. **来源复核（高阶）。** 在《能源转型的系统成本：电网、储能与容量市场》中，核心来源[1]《Climate Change 2022: Mitigation of Climate Change, Summary for Policymakers》（Intergovernmental Panel on Climate Chan…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
15. **跨文综合（高阶）。** 本文「关联」指出：先修 ECO-029；对照 ECO-045；相邻 MKT-040、FIN-036。请结合《能源转型的系统成本：电网、储能与容量市场》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**14.** 参考答案：来源[1]为 Intergovernmental Panel on Climate Change 的《Climate Change 2022: Mitigation of Climate Change, Summary for Policymakers》（https://www.ipcc.ch/report/ar6/wg3/chapter/summary-for-policymakers/，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**15.** 参考答案：先修 ECO-029；对照 ECO-045；相邻 MKT-040、FIN-036。结合本文的核心内容：LCOE（平准化度电成本）把一座电站的建设、燃料、运维和退役成本折成每度电的成本，用来比较同类电源。 作答时还应写出边界或反例：边界三：储能不是万能。 4 小时电池适合日间转移，不适合季节性缺电；长时储能、氢、水电和需求响应各有适用时间尺度。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 ECO-029；对照 ECO-045；相邻 MKT-040、FIN-036。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-056-01"></div>

<div data-photo="PH-ECO-056-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Intergovernmental Panel on Climate Change | 支持可再生能源、系统整合与减排路径的总体判断。 |
| [2] Intergovernmental Panel on Climate Change | 支持电网、储能、灵活性和政策工具的系统成本讨论。 |
| [3] World Bank | 支持碳定价、配额与电力部门减排的政策背景。 |
| [4] OECD Publishing | 支持有效碳价、税收与排放交易在电力部门的比较。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Adjusted net savings, excluding particulate emission damage (% of GNI)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Renewable energy consumption(% in TFEC)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Renewable energy consumption (TJ)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Renewable energy electricity output (GWh)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Energy intensity level of primary energy (MJ/$2005 PPP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Combustible renewables and waste (% of total energy)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国电力结构转型的长期进度；该口径包含水电，不能区分间歇性电源比例，也不反映系统成本与储能需求。 |
| [14] 世界银行 | 用于展示五国电网输送环节的效率差异；损耗率包含技术损耗与非技术损耗（如窃电），是能源转型系统成本的组成部分之一。 |
| [15] 世界银行 | 用于展示五国电力可及性的长期变化；普及率只表示是否接入，不反映供电可靠性、电价负担或清洁能源比例。 |

## 来源

1. IPCC, *Climate Change 2022: Mitigation of Climate Change, Summary for Policymakers*. Intergovernmental Panel on Climate Change, accessed 2026-11-23. <https://www.ipcc.ch/report/ar6/wg3/chapter/summary-for-policymakers/>
2. IPCC, *AR6 Climate Change 2022: Mitigation of Climate Change, Chapter 13: National and Sub-national Policies and Institutions*. Intergovernmental Panel on Climate Change, accessed 2026-11-21. <https://www.ipcc.ch/report/ar6/wg3/chapter/chapter-13/>
3. World Bank, *State and Trends of Carbon Pricing 2024*. World Bank, accessed 2026-11-23. <https://openknowledge.worldbank.org/bitstreams/d14ff4b1-823f-4d70-927c-456449772089/download>
4. OECD, *Effective Carbon Rates 2023: Pricing Greenhouse Gas Emissions through Taxes and Emissions Trading*. OECD Publishing, accessed 2026-11-23. <https://www.oecd.org/en/publications/effective-carbon-rates-2023_b84d5b36-en.html>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Adjusted net savings, excluding particulate emission damage (% of GNI) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.SVNX.GN.ZS>（访问日期：2026-12-19）
8. World Bank. *Renewable energy consumption(% in TFEC) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.1_SHARE.TOTAL.RE.IN.TFEC>（访问日期：2026-12-19）
9. World Bank. *Renewable energy consumption (TJ) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.1_RE.CONSUMPTION>（访问日期：2026-12-19）
10. World Bank. *Renewable energy electricity output (GWh) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/4.1.2_REN.ELECTRICITY.OUTPUT>（访问日期：2026-12-19）
11. World Bank. *Energy intensity level of primary energy (MJ/$2005 PPP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.1_PRIMARY.ENERGY.INTENSITY>（访问日期：2026-12-19）
12. World Bank. *Combustible renewables and waste (% of total energy) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.USE.CRNW.ZS>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator EG.ELC.RNEW.ZS: Renewable electricity output (% of total electricity output)*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.RNEW.ZS>（访问日期：2026-12-21）
14. World Bank. *World Bank Open Data indicator EG.ELC.LOSS.ZS: Electric power transmission and distribution losses (% of output)*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.LOSS.ZS>（访问日期：2026-12-21）
15. World Bank. *World Bank Open Data indicator EG.ELC.ACCS.ZS: Access to electricity (% of population)*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.ACCS.ZS>（访问日期：2026-12-21）
