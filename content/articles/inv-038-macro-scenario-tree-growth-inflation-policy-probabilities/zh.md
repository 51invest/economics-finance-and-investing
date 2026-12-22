---
lang: zh-CN
title: 宏观情景树：增长、通胀与政策路径的概率账
slug: macro-scenario-tree-growth-inflation-policy-probabilities
summary: 宏观预测不是一个点，而是一棵情景树：增长、通胀和政策各有路径，概率决定组合的期望值和尾部风险。把情景写成树，才能知道“如果错了，错在哪里”。
---


## 定义与直觉

**情景树（scenario tree）**是把宏观结果拆成若干分支的预测工具。第一层是增长（高、中、低），第二层是通胀（高、低），第三层是政策（紧、松），每个分支给出概率和资产反应。

情景树不是“预测未来一定怎样”，而是“如果 A，则 B；如果 C，则 D”。它的价值在于**条件化**：把政策反应、资产相关性和尾部损失放进同一个框架。

构建步骤：确定关键变量、设定分支、给概率、映射资产收益、检查概率和一致性。概率不必精确，但要能排序和加权[1][2]。

## 正式表达与示例

假设三个情景：软着陆（增长 3%、通胀 2.5%、政策中性）概率 50%，组合收益 8%；滞胀（增长 1%、通胀 4%、政策紧）概率 30%，收益 −6%；衰退（增长 −1%、通胀 1%、政策松）概率 20%，收益 −12%。

期望收益 `0.5×8% + 0.3×(−6%) + 0.2×(−12%) = −0.2%`。期望值接近零，但尾部亏损 12%；若组合加了杠杆，尾部损失会放大。

若概率改为 70/20/10，期望收益 2.4%，但滞胀和衰退仍可能造成大幅回撤。情景树要同时看期望值和最坏分支，不能只看加权平均。以上数字均为教学假设。

## 三个检查

**检查一：分支是否覆盖尾部。** 只看软着陆和衰退，漏掉滞胀，会低估政策两难；至少要有增长、通胀、政策三个维度。

**检查二：概率是否一致。** 各分支概率之和为 100%；若超过或不足，说明情景重叠或遗漏。

**检查三：资产映射是否合理。** 同一情景下股债商品的相关性会变；不能假设历史相关性不变。

情景树还要定期更新：数据、政策和市场定价变化后，概率和分支要重估；否则树会变成过时的叙事[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-macro-scenario-tree-growth-inflation-policy-probabilities-1-title fig-macro-scenario-tree-growth-inflation-policy-probabilities-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-1-title">从增长到资产反应</title>
<desc id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-1-desc">四层：增长、通胀、政策、资产收益。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">宏观情景树</text>
<text x="24" y="54" font-size="11" text-anchor="start">增长、通胀、政策、资产反应四层。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">增长</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">3%/-1%</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">通胀</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">2.5%/4%</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">政策</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">中性/紧</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">资产</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">8%/-12%</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：从增长到资产反应；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-macro-scenario-tree-growth-inflation-policy-probabilities-2-title fig-macro-scenario-tree-growth-inflation-policy-probabilities-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-2-title">概率加权收益</title>
<desc id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-2-desc">三种情景的概率和组合收益。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">三种情景的概率与收益</text>
<text x="24" y="54" font-size="11" text-anchor="start">软着陆 50%/8%；滞胀 30%/−6%；衰退 20%/−12%。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">软着陆</text>
<rect x="178" y="78" width="240" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">8%</text>
<text x="20" y="145" font-size="12">滞胀</text>
<rect x="178" y="126" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">-6%</text>
<text x="20" y="193" font-size="12">衰退</text>
<rect x="178" y="174" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">-12%</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：% 与收益。</text>
</g>
</svg>
<figcaption>图 2：概率加权收益；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-macro-scenario-tree-growth-inflation-policy-probabilities-3-title fig-macro-scenario-tree-growth-inflation-policy-probabilities-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-3-title">宏观状态的二维矩阵</title>
<desc id="fig-macro-scenario-tree-growth-inflation-policy-probabilities-3-desc">两轴：增长高低、通胀高低；四象限对应金发姑娘、过热、滞胀和衰退。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">增长与通胀的四类宏观状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">高增长、低通胀最有利；低增长、高通胀最棘手。</text>
<text x="40" y="68" font-size="11">增长高</text>
<text x="40" y="286" font-size="11">增长低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">通胀低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">通胀高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">金发姑娘</text>
<text x="108" y="130" font-size="11" text-anchor="start">高增长、低通胀</text>
<text x="108" y="170" font-size="11" font-weight="700">风险偏好</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">过热</text>
<text x="350" y="130" font-size="11" text-anchor="start">高增长、高通胀</text>
<text x="350" y="170" font-size="11" font-weight="700">政策紧</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">衰退</text>
<text x="108" y="244" font-size="11" text-anchor="start">低增长、低通胀</text>
<text x="108" y="284" font-size="11" font-weight="700">避险</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">滞胀</text>
<text x="350" y="244" font-size="11" text-anchor="start">低增长、高通胀</text>
<text x="350" y="284" font-size="11" font-weight="700">两难</text>
</g>
</svg>
<figcaption>图 3：宏观状态的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把增长、通胀、政策和资产反应串成情景链；图 2 比较三种情景的概率与收益；图 3 用“增长—通胀”两轴划出四类宏观状态。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：概率不是精确科学。** 宏观概率来自判断和模型，不同机构差异很大；要披露假设和敏感性。

**边界二：情景不是预测。** 情景树描述可能性，不承诺结果；不能把基准情景当成必然。

**边界三：政策反应非线性。** 央行在通胀高时可能超预期收紧，在衰退时可能超预期宽松；分支要包含“政策意外”。

**误解一：情景越多越好。** 太多分支会稀释概率、增加复杂度；抓关键变量和非线性风险更重要。

**误解二：期望收益为正就可以忽略尾部。** 组合的生存取决于最坏情景；杠杆和流动性会放大尾部损失。

## 深化：情景树、条件概率与资产映射

**情景树不是预测，而是把不确定性结构化**。先定两三个关键变量（增长、通胀、政策），再给每个变量三档状态，组合成情景；每个情景要有触发条件、时间窗口和可观察指标，不能只是“乐观/中性/悲观”的标签。

**概率要校准**。主观概率容易过度自信；可以用历史频率、期权隐含分布、分析师分散度和宏观模型做锚，再根据当前信息调整。概率不必精确，但要能比较、能更新。

**条件概率**比无条件概率更有用。增长上行时通胀上行的概率、政策收紧时增长下行的概率，才是资产映射需要的；把变量当成独立，会低估尾部组合。

**资产映射**要写清传导链：增长→盈利→估值→利率→汇率→信用利差。每个情景下，哪些资产受益、哪些受损、哪些非线性；例如滞胀情景下，股债可能同跌，商品和通胀挂钩债券相对占优。

**更新机制**：每月或每季根据数据调整概率，记录“为什么改”；不要因为价格波动改概率，也不要因为叙事改数据。贝叶斯更新要求先验、似然和后验都写清。

**对冲与仓位**：情景概率用于仓位倾斜和尾部对冲，不是全有全无。若某情景概率上升但已被价格反映，仓位不必大幅调整；若概率低但损失大，尾部对冲仍有价值。

**常见误用**：把情景当预测、概率拍脑袋、变量独立、忽略传导时滞、用后见之明改情景。情景树的价值是“提前想清楚”，不是“算准未来”。

**最后**，情景树要与 IPS 的风险预算连接：每个情景的损失不能超过容忍度；若超过，先调整仓位或对冲，再谈观点。

## 情景树复核清单

复核一棵宏观情景树，先看概率和映射是否自洽，而不是看分支画得多漂亮：

1. **分支是否穷尽且互斥？** 增长、通胀和政策的组合要覆盖主要结果；漏掉“低增长+高通胀”会低估尾部。
2. **概率之和是否为 1？** 条件概率要按树结构相乘；直接把各分支概率相加是常见错误。
3. **概率来自哪里？** 历史频率、市场定价、专家判断还是模型；来源不同，校准方法不同。
4. **资产映射是否条件化？** 同一资产在不同情景下的收益不同；要写清利率、信用利差、汇率和商品的反应。
5. **相关性是否随情景变化？** 危机中股债同跌、商品与美元同向；用平静期的相关矩阵会低估组合损失。
6. **政策反应是否内生？** 财政和央行会在增长与通胀之间切换；把政策当成固定分支会漏掉反馈。
7. **是否有可证伪的触发条件？** 每个分支要有关键指标和复核日期；否则情景树会变成故事会。
8. **加权结果如何用？** 期望收益、尾部损失和对冲比率要分别报告；只看均值会忽略路径。

情景树的质量不在分支数量，而在概率校准、条件映射和可更新性。

复核时还要记录“上次更新后的实际结果”：哪个分支发生、概率是否校准、资产映射是否偏离。情景树只有经过事后打分，才会从预测故事变成可改进的工具。

**最小行动：** 为每个分支设一个可观察指标和复核日，按季度更新概率；没有触发条件的分支直接删掉。

**记录：** 每次更新保留旧版本和实际结果，便于校准概率。

**一句话：** 概率要能被事后打分。

**备注：** 旧版本要留档，否则无法校准。

## 反证条件

情景树的有效性依赖概率和映射：

1. **分支概率相关。** 若增长和通胀分支不独立，简单相乘会低估联合概率。
2. **资产反应非线性。** 若期权、信用和流动性在极端情景下非线性，线性映射会错配对冲。
3. **政策 regime 变化。** 若央行或财政规则改变，历史条件概率失效。
4. **尾部缺失。** 若树中没有“低增长+高通胀+信用事件”，期望收益会被高估。

**实践含义：** 情景树的用途是准备而非预测；每个分支都要有触发指标、资产映射和复核日期，否则只是故事会。

**数据附注：** 概率要标注来源和更新日期；资产映射用总回报和同币种，避免汇率和分红混淆。

**范围说明：** 给情景树版本号；概率、分支和资产映射每次更新都要留旧版，否则无法事后校准。

**最后：** 版本控制是校准的一部分；不保留旧概率，就无法判断预测是否进步。

## 练习

1. 构建增长、通胀、政策三层情景树。
2. 50% 概率收益 8%、30% 概率 −6%、20% 概率 −12%，期望收益多少？
3. 若概率改为 70/20/10，期望收益多少？
4. 为什么情景树要覆盖滞胀？
5. 概率之和不为 100% 说明什么？
6. 政策意外如何进入情景树？
7. 判断：期望收益为正就可以忽略尾部吗？说明理由。
8. 情景树中的概率应如何校准，为什么不能只靠主观判断？
9. 滞胀情景下为什么股债可能同跌？
10. **来源对比。** 比较来源[1]《Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“宏观情景”。
12. **来源复核（高阶）。** 在《宏观情景树：增长、通胀与政策路径的概率账》中，核心来源[1]《Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Gro…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修 INV-005；对照 ECO-039；相邻 INV-004、FIN-034。请结合《宏观情景树：增长、通胀与政策路径的概率账》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth》（https://openstax.org/books/principles-finance-2e/pages/18-5-forecasting-cash-flow-and-assessing-the-value-of-growth，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修 INV-005；对照 ECO-039；相邻 INV-004、FIN-034。结合本文的核心内容：情景树（scenario tree）是把宏观结果拆成若干分支的预测工具。 作答时还应写出边界或反例：边界二：情景不是预测。 情景树描述可能性，不承诺结果；不能把基准情景当成必然。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 练习参考答案

1. 增长三档（高/中/低）×通胀三档（高/中/低）×政策三档（松/中/紧），得到 27 个情景；可合并为 6—8 个有经济含义的情景，每个写明触发指标。
2. 期望收益 = 0.5×8% + 0.3×(−6%) + 0.2×(−12%) = 4% − 1.8% − 2.4% = −0.2%。
3. 0.7×8% + 0.2×(−6%) + 0.1×(−12%) = 5.6% − 1.2% − 1.2% = 3.2%。
4. 滞胀是增长下行与通胀上行同时发生，股债可能同跌；不覆盖它，会低估组合的尾部相关性。
5. 概率之和不为 100%，说明情景没有穷尽或存在遗漏状态；应先补齐或把剩余归入“其他”。
6. 政策意外作为独立节点：加息/降息、财政扩张/紧缩、监管变化；给每档概率并写明触发条件。
7. 不能。期望收益为正可能被小概率大损失抵消；要看尾部损失、回撤和风险预算。
8. 用历史频率、期权隐含分布、分析师分散度和宏观模型做锚，再按当前信息调整；纯主观容易过度自信。
9. 滞胀中通胀上行推高利率、压低估值，增长下行压低盈利，股债同时承压；商品和通胀挂钩债券相对占优。

## 本章要点

- 情景树把增长、通胀、政策的不确定性结构化，不是预测。
- 概率要用历史、期权隐含分布和模型校准，并定期更新。
- 条件概率比无条件概率更适合资产映射。
- 每个情景要写传导链、受益/受损资产和尾部损失。
- 情景损失必须落在 IPS 风险预算内，否则先调整仓位。

<figure>
  <svg role="img" aria-labelledby="inv-038-zh-fig4-title inv-038-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="inv-038-zh-fig4-title">边界条件判断卡</title>
    <desc id="inv-038-zh-fig4-desc">四个条件分别检查宏观情景、概率加权、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">宏观情景</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">概率加权</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查宏观情景、概率加权、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

### 决策单：宏观情景、概率加权、制度边界 怎么放进同一张表

这张组合单先写约束，不写观点。读《宏观情景树：增长、通胀与政策路径的概率账》时先问：组合的负债、期限、税基和可交易范围是什么？“宏观情景”和“概率加权”在哪个账户、哪一段期限里比较？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写宏观情景的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写概率加权与制度边界的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-038｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-038｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，宏观情景的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-038｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-038｜如果只能保留一行，就保留制度边界的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-038｜这张单子不是一次性作业。每读到一个新数字，就回到“宏观情景”或“制度边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-038｜存档时把《宏观情景树：增长、通胀与政策路径的概率账》的“宏观情景”与“制度边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-038｜来源怎么用：完整出处见文末来源。这条来自U.S. Securities and Exchange Commission，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 关联

先修 INV-005；对照 ECO-039；相邻 INV-004、FIN-034。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 支持情景预测、现金流与估值分析。 |
| [2] International Monetary Fund | 支持 WEO 假设、数据口径与预测惯例。 |
| [3] Board of Governors of the Federal Reserve System | 支持压力测试情景、严重但可能路径的设计。 |
| [4] Bank for International Settlements | 支持货币政策教训、通胀与政策空间分析。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Expense (current LCU)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“GNI growth (annual %)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Population growth (annual %)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Rural population growth (annual %)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Urban population growth (annual %)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-038-01"></div>

## 来源

1. OpenStax, *Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/18-5-forecasting-cash-flow-and-assessing-the-value-of-growth>
2. International Monetary Fund, *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*. International Monetary Fund, accessed 2026-10-30. <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions>
3. Board of Governors of the Federal Reserve System, *2026 Stress Test Scenarios*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm>
4. Bank for International Settlements, *Annual Economic Report 2024, II. Monetary policy in the 21st century: lessons learned and challenges ahead*. Bank for International Settlements, accessed 2026-11-23. <https://www.bis.org/publications/aer-2024/monetary-policy-21st-century-lessons-learned-challenges-ahead>
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *Expense (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.TOTL.CN>（访问日期：2026-12-19）
8. World Bank. *GNI growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GNP.MKTP.KD.ZG>（访问日期：2026-12-19）
9. World Bank. *Population growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SP.POP.GROW>（访问日期：2026-12-19）
10. World Bank. *Rural population growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SP.RUR.TOTL.ZG>（访问日期：2026-12-19）
11. World Bank. *Urban population growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SP.URB.GROW>（访问日期：2026-12-19）
