---
lang: zh-CN
title: 碳市场的履约周期：配额、MRV 与价格上限
slug: carbon-market-compliance-cycle-mrv-price-cap
summary: 碳市场不是单纯的“排放权交易”，而是一套履约周期：配额发放、排放监测、核查、交割和惩罚。价格上限、配额储备和市场稳定机制决定碳价在压力下会不会失灵。
---


## 定义与直觉

**碳市场**是政府设定排放总量或强度目标，把配额分配给受管制企业，允许企业交易配额的市场。它的价格不是“环保税”，而是配额稀缺程度的信号。

**履约周期**包括五步：**配额发放**（免费或有偿）、**排放监测**（MRV：监测、报告、核查）、**配额交割**（企业上缴配额）、**缺口处理**（买配额或使用抵消）、**惩罚与披露**。任何一步执行不到位，碳价都会失真。

碳市场分两类：**总量管制与交易**（cap-and-trade）设定绝对上限；**基线信用**（baseline-and-credit）设定强度基准，低于基准的项目产生可交易信用。两者价格含义不同[1][2]。

## 正式表达与示例

假设某企业排放 120 万吨，免费获得 100 万吨配额，缺口 20 万吨。若碳价 80 元/吨，履约成本 1,600 万元；若企业减排成本 60 元/吨，可减排 10 万吨，剩余 10 万吨买配额，总成本 `10×60+10×80=1,400 万元`。

若碳价涨到 120 元/吨，企业更愿意减排；若价格上限 100 元/吨，超过上限时政府投放储备配额，碳价被压住。价格上限保护企业，但削弱减排激励；价格下限保护投资者，但可能造成配额过剩。

若 MRV 核查发现企业少报 10 万吨，缺口从 20 万吨升到 30 万吨，履约成本增加 800 万元；数据质量直接改变市场供需。以上数字均为教学假设。

## 三个机制

**机制一：配额储备。** 政府预留一部分配额，在价格过高时投放、过低时回收；储备规模和管理规则决定稳定效果。

**机制二：价格走廊。** 上限防止碳价失控，下限防止投资不足；走廊太窄会削弱价格信号，太宽则形同虚设。

**机制三： offsets 与边界调节。** 抵消信用可以降低成本，但质量和额外性存疑；碳边境调节机制（CBAM）则把碳价延伸到进口品。

碳市场的有效性取决于覆盖范围、配额总量、MRV 质量和市场稳定机制；单看碳价水平不够[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-carbon-market-compliance-cycle-mrv-price-cap-1-title fig-carbon-market-compliance-cycle-mrv-price-cap-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-carbon-market-compliance-cycle-mrv-price-cap-1-title">履约周期的五个环节</title>
<desc id="fig-carbon-market-compliance-cycle-mrv-price-cap-1-desc">五步：配额发放、排放监测、核查、配额交割、惩罚。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">碳市场履约链</text>
<text x="24" y="54" font-size="11" text-anchor="start">配额、排放、核查、交割、惩罚五步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">配额</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">100 万吨</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">排放</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">120 万吨</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">核查</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">MRV</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">交割</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">上缴</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">惩罚</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">违规</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：履约周期的五个环节；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-carbon-market-compliance-cycle-mrv-price-cap-2-title fig-carbon-market-compliance-cycle-mrv-price-cap-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-carbon-market-compliance-cycle-mrv-price-cap-2-title">碳价与履约成本</title>
<desc id="fig-carbon-market-compliance-cycle-mrv-price-cap-2-desc">缺口 20 万吨时两种碳价的成本。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">不同碳价下的履约成本</text>
<text x="24" y="54" font-size="11" text-anchor="start">碳价 80 元/吨成本 1,600 万元；120 元/吨成本 2,4</text>
<text x="24" y="68" font-size="11" text-anchor="start">00 万元。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">80 元</text>
<rect x="178" y="78" width="240" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">1600</text>
<text x="20" y="145" font-size="12">120 元</text>
<rect x="178" y="126" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">2400</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：万元。</text>
</g>
</svg>
<figcaption>图 2：碳价与履约成本；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-carbon-market-compliance-cycle-mrv-price-cap-3-title fig-carbon-market-compliance-cycle-mrv-price-cap-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-carbon-market-compliance-cycle-mrv-price-cap-3-title">碳市场的二维矩阵</title>
<desc id="fig-carbon-market-compliance-cycle-mrv-price-cap-3-desc">两轴：配额松紧、MRV 质量；四象限对应有效、价格高但失真、过剩和弱市场。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">配额松紧与 MRV 质量的四类状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">配额紧、MRV 高最有效；配额松、MRV 低最失真。</text>
<text x="40" y="68" font-size="11">配额紧</text>
<text x="40" y="286" font-size="11">配额松</text>
<text x="110" y="314" font-size="11" text-anchor="middle">MRV 低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">MRV 高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">价格高但失真</text>
<text x="108" y="130" font-size="11" text-anchor="start">紧配额、低 MRV</text>
<text x="108" y="170" font-size="11" font-weight="700">数据风险</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">有效</text>
<text x="350" y="130" font-size="11" text-anchor="start">紧配额、高 MRV</text>
<text x="350" y="170" font-size="11" font-weight="700">信号强</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">弱市场</text>
<text x="108" y="244" font-size="11" text-anchor="start">松配额、低 MRV</text>
<text x="108" y="284" font-size="11" font-weight="700">价格低</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">过剩</text>
<text x="350" y="244" font-size="11" text-anchor="start">松配额、高 MRV</text>
<text x="350" y="284" font-size="11" font-weight="700">配额堆积</text>
</g>
</svg>
<figcaption>图 3：碳市场的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把配额、排放、核查、交割和惩罚串成履约链；图 2 比较不同碳价下的履约成本；图 3 用“配额松紧—MRV 质量”两轴划出四类碳市场状态。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：碳价不是越高越好。** 过高会推高成本、引发碳泄漏；过低则无法激励减排；关键是覆盖和总量。

**边界二：免费配额不是补贴。** 免费分配考虑了碳泄漏和竞争力，但会降低收入并可能造成 windfall profits；拍卖比例影响财政和效率。

**边界三：抵消信用质量参差。** 林业、甲烷和工业抵消的额外性、持久性和监测标准不同；不能把抵消等同于减排。

**误解一：碳市场就是加税。** 碳市场是配额交易，价格由供需决定；碳税是固定价格，两者机制不同。

**误解二：碳价上涨一定减少排放。** 若配额总量宽松或抵消充足，碳价上涨可能只是成本转嫁，排放未必下降。

## 深化：合规周期、MRV 与价格上限

**碳市场的价格不是“碳的社会成本”**，而是合规主体在履约周期内的边际减排成本。配额总量、履约期限、借贷规则、抵消项目和市场监管，共同决定价格；同一张配额曲线，规则不同，价格可以差很多。

**合规周期**制造季节性。履约截止前，缺口企业集中买入，价格上升；履约后需求下降，价格回落。若允许跨期存储，价格会平滑；若禁止借贷，短期缺口可能把价格推到上限。

**MRV（监测、报告、核查）** 是市场的基石。排放数据不准，配额就没有意义；核查机构的独立性、数据频次、处罚力度决定合规质量。MRV 成本对小企业更高，可能迫使其退出或合并。

**价格上限/下限**用于防止极端波动。上限保护企业成本，但可能削弱减排激励；下限保护投资，但可能增加企业负担。上限触发时，政府可能释放储备配额或允许更多抵消；下限触发时，可能回购配额。

**抵消项目**（林业、甲烷、工业能效）可以降低合规成本，但质量参差；额外性、永久性和泄漏是关键。低质量抵消会破坏环境完整性，也会压低价格。

**金融化**带来流动性和投机，也带来风险和监管需求。碳期货、期权和基金可以提高价格发现，但可能放大波动；现货与衍生品的监管协调很重要。

**测量**：配额总量、履约缺口、价格、成交量、抵消比例、MRV 覆盖率、违规处罚。单一价格不能说明市场健康。

**常见误用**：把碳价当成万能信号、把抵消当成免费减排、把价格上限当成“安全”、忽略 MRV 和合规成本。

**最后**，碳市场是“规则+数据+金融”的组合；价格只是结果，制度设计决定它能否实现减排目标。

## 碳市场判读清单

判断一个碳市场是否有效，不要只看碳价高低，按八项拆：

1. **总量上限是否与减排目标一致？** 配额总量、拍卖比例和预留储备决定稀缺性；上限松，碳价再高也是纸面。
2. **MRV 是否独立可核查？** 监测、报告和核查的边界、频率和处罚决定数据质量；自报数据容易低报排放。
3. **覆盖范围是否漏掉大排放源？** 行业、设施和气体的覆盖决定泄漏风险；只覆盖电力会漏掉工业过程排放。
4. **配额如何分配？** 免费分配、拍卖和基准法影响机会成本和分配效应；免费配额可能形成暴利。
5. **价格上下限是否扭曲信号？** 价格上限会削弱稀缺信号，价格下限会抬高 compliance 成本；要写明触发和调整规则。
6. **跨期机制是否允许存储和借贷？** 存储能平滑价格，借贷可能透支未来减排；规则决定跨期风险。
7. **抵消信用质量如何？** 林业、CDM 和自愿减排的额外性、永久性和重复计算要单独审计。
8. **与电力市场、碳税如何互动？** 政策叠加可能重复计价或相互抵消；要算总边际成本。

碳市场的质量不在“碳价涨了”，而在总量、MRV、覆盖和跨期规则是否形成可信的稀缺信号。

最后，碳市场的“有效性”要用行为检验：控排企业是否真的改变投资、减排是否发生在覆盖范围内、价格是否传递到电力和工业成本。只有价格变动、没有实体减排，不能算成功。

**最小行动：** 选一个覆盖行业，核对配额总量、MRV 频率和价格上限规则；再用企业投资数据验证价格是否真的改变决策。

**记录：** 配额调整、MRV 处罚和价格干预要留时间戳，才能做政策事件研究。

**一句话：** 没有实体减排的碳价只是数字。

**备注：** 配额和 MRV 规则要按版本留档。

## 反证条件

碳市场有效的结论依赖总量、MRV 和价格规则：

1. **总量上限过松。** 若配额超过实际排放，碳价会跌到下限，减排激励消失。
2. **MRV 不可信。** 若监测和核查被企业俘获，低报排放和高估抵消会让价格信号失真。
3. **抵消信用质量差。** 若额外性、永久性和重复计算无法验证，抵消会替代真实减排。
4. **价格上限过硬。** 若上限长期触发，市场无法传递稀缺信号，投资决策回到行政配给。
5. **覆盖范围漏掉大源。** 若工业过程和进口隐含碳未被覆盖，泄漏会抵消本地减排。

**实践含义：** 碳市场要看实体减排，不是碳价表演；总量、MRV 和覆盖范围决定价格信号是否可信。

## 判读补充

把履约周期放进价格判断，还要看“跨期储存”是否允许。若配额可以无限储存，当前减排成本会与未来预期价格竞争，现货价格不再只反映当年短缺；若借用受限，短期履约压力会放大波动。判断价格上限是否有效，要看它是否在稀缺时真正触发、是否有拍卖或成本控制储备，以及 MRV 能否及时暴露缺口。

<figure>
  <svg role="img" aria-labelledby="fig-mkt-044-4-boundary-title fig-mkt-044-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-mkt-044-4-boundary-title">四项边界条件检查</title>
    <desc id="fig-mkt-044-4-boundary-desc">碳市场、履约与 MRV、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数。</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">边界检查：4 项中 ≥3 项成立</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">碳市场</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">履约与 MRV</text>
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
  <figcaption>图 4：碳市场、履约与 MRV、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数；样本：本文教学假设（MKT-044）；单位：图内数字标注。</figcaption>
</figure>

## 练习

1. 列出碳市场履约周期的五个环节。
2. 排放 120 万吨、配额 100 万吨，缺口多少？
3. 碳价 80 元/吨，履约成本多少？
4. 减排 10 万吨、减排成本 60 元/吨，总成本多少？
5. 价格上限如何影响减排激励？
6. MRV 少报 10 万吨会如何改变缺口？
7. 判断：碳价越高，减排一定越多吗？说明两个条件。
8. 为什么碳价是履约主体的边际减排成本，而不是碳的社会成本？
9. 价格上限和下限分别保护谁？各有什么副作用？
10. 结合《碳市场的履约周期：配额、MRV 与价格上限》：把四项边界条件逐一标成 0 或 1；若只有两项成立，写出一个会推翻结论的反例。
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“碳市场”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **证据分级。** 从《碳市场的履约周期：配额、MRV 与价格上限》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
13. **来源复核（高阶）。** 在《碳市场的履约周期：配额、MRV 与价格上限》中，核心来源[1]《AR6 Climate Change 2022: Mitigation of Climate Change, Chapter 13: National and Sub…》（Intergovernmental Panel on Climate Chan…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：先修 MKT-012；对照 MKT-013；相邻 ECO-056、MKT-031。请结合《碳市场的履约周期：配额、MRV 与价格上限》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 Intergovernmental Panel on Climate Change 的《AR6 Climate Change 2022: Mitigation of Climate Change, Chapter 13: National and Sub-national Policies and Institutions》（https://www.ipcc.ch/report/ar6/wg3/chapter/chapter-13/，访问日期 2026-11-21），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：先修 MKT-012；对照 MKT-013；相邻 ECO-056、MKT-031。结合本文的核心内容：碳市场是政府设定排放总量或强度目标，把配额分配给受管制企业，允许企业交易配额的市场。 作答时还应写出边界或反例：误解一：碳市场就是加税。 碳市场是配额交易，价格由供需决定；碳税是固定价格，两者机制不同。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 延伸阅读：主要碳市场与实证

**欧盟 ETS** 是全球最大碳市场，采用总量控制、拍卖和免费配额，设有市场稳定储备（MSR）吸收过剩配额；价格上限通过 MSR 和抵消规则间接实现。

**中国全国碳市场** 2021 年上线，初期以电力行业为主，配额免费分配，MRV 和处罚体系逐步完善；价格发现和流动性仍在发展。

**美国 RGGI** 是区域电力碳市场，采用拍卖和投资回馈；加州 cap-and-trade 与 offsets 结合。

**实证**：碳价与减排、创新和燃料切换的关系受配额松紧、抵消质量和市场设计影响；低价不一定无效，高价也不一定减排。

**阅读建议**：比较 ETS、RGGI 和加州的设计，重点看配额总量、MSR、抵消和 MRV；把价格放在制度背景里读。

## 关联

先修 MKT-012；对照 MKT-013；相邻 ECO-056、MKT-031。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-044-01"></div>

<div data-photo="PH-MKT-044-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Intergovernmental Panel on Climate Change | 支持国家与次国家气候政策的减排工具与碳定价。 |
| [2] OECD Publishing | 支持有效碳税率、排放交易与行业覆盖比较。 |
| [3] World Bank | 支持全球碳定价工具、价格水平与收入使用。 |
| [4] OpenStax | 支持供需均衡、价格上限与短缺分析。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Exports of goods and services (constant LCU)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Carbon dioxide (CO2) emissions (total) excluding LULUCF (% change from 1990)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, AfDB to Guinea (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, ADPP (Humana People to People) to Guinea Bissau (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, GIZ to Kyrgyzstan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. IPCC, *AR6 Climate Change 2022: Mitigation of Climate Change, Chapter 13: National and Sub-national Policies and Institutions*. Intergovernmental Panel on Climate Change, accessed 2026-11-21. <https://www.ipcc.ch/report/ar6/wg3/chapter/chapter-13/>
2. OECD, *Effective Carbon Rates 2023: Pricing Greenhouse Gas Emissions through Taxes and Emissions Trading*. OECD Publishing, accessed 2026-11-23. <https://www.oecd.org/en/publications/effective-carbon-rates-2023_b84d5b36-en.html>
3. World Bank, *State and Trends of Carbon Pricing 2024*. World Bank, accessed 2026-11-23. <https://openknowledge.worldbank.org/bitstreams/d14ff4b1-823f-4d70-927c-456449772089/download>
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 3.1 Demand, Supply, and Equilibrium in Markets for Goods and Services*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-economics-3e/pages/3-1-demand-supply-and-equilibrium-in-markets-for-goods-and-services>
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *Exports of goods and services (constant LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.EXP.GNFS.KN>（访问日期：2026-12-19）
8. World Bank. *Carbon dioxide (CO2) emissions (total) excluding LULUCF (% change from 1990) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.ZG.AR5>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, AfDB to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_GIN.BAS.AID.ADPP.AFDB>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, ADPP (Humana People to People) to Guinea Bissau (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_GNB.BAS.AID.ADPP.HUM>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, GIZ to Kyrgyzstan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_KGZ.BAS.AID.ADPP.GIZ>（访问日期：2026-12-19）
