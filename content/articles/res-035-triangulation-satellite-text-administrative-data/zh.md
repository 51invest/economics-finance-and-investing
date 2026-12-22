---
lang: zh-CN
title: 多源测量的三角验证：卫星、文本与行政数据
slug: triangulation-satellite-text-administrative-data
summary: 单一数据源都有盲区：卫星看不到地下经济，文本有选择性偏差，行政数据有申报激励。三角验证不是“多找几个来源”，而是用独立误差结构互相校验，估计真实值的区间。
---


## 研究问题与定义

**三角验证**是用多个独立来源测量同一现象，通过误差结构互补来缩小不确定性。它不等于“多找几个来源”，而是要求来源之间的误差**不相关**。

三类来源的盲区：**卫星**（夜间灯光、作物遥感）覆盖广、频率高，但看不到地下经济、服务活动和收入分配；**文本**（新闻、合同、社交媒体）信息丰富，但有选择性和平台偏差；**行政数据**（税务、社保、登记）覆盖特定人群，但受申报激励和口径变化影响。

三角验证的核心是：如果三个来源都指向同一区间，结论更可信；如果分歧大，要解释分歧，而不是简单平均[1][2]。

## 数据与算例

假设要估计某地区经济活动增长率。卫星灯光估计 4%，文本情绪估计 6%，税务登记估计 3%。三者差异大，不能直接平均为 4.3%。

先查误差：灯光可能受电力普及和价格影响；文本可能受媒体报道偏向；税务登记可能漏掉非正规部门。若灯光与税务覆盖同一正规部门，二者误差相关，不能算独立验证。

若三者独立且分别给出 3%—6% 区间，可以用区间交集和加权中位数报告 4%—5%，并说明不确定性。三角验证的目标不是精确点估计，而是可信区间。以上数字均为教学假设。

## 输入与假设

三角验证需要三类输入：卫星影像（夜间灯光、NDVI、建筑轮廓）、文本语料（新闻、合同、社交平台）和行政记录（税务、社保、工商登记）。每条输入都要带地理编码、时间戳、单位、覆盖范围和采集口径；先把行政区划、企业标识和个人标识对齐，再谈“互相验证”。关键假设有三个：三类来源测量的是同一个经济构造；误差结构彼此独立；报告口径在可比时期内稳定。任何一个假设不成立，三角验证就退化为“多找几个数字”。

## 方法与步骤

**检查一：独立性。** 来源是否共享同一底层数据、同一采集过程或同一利益相关方？共享越多，验证价值越低。

**检查二：覆盖一致性。** 三个来源是否测量同一 population、同一时期、同一定义？口径不同要先对齐。

**检查三：误差方向。** 每个来源的误差是向上还是向下？若都向上，平均会放大偏差；要分别校正。

三角验证还要记录数据版本、清洗规则和不确定性；可复现性比“多源”更重要[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-triangulation-satellite-text-administrative-data-1-title fig-triangulation-satellite-text-administrative-data-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-triangulation-satellite-text-administrative-data-1-title">从多源到区间</title>
<desc id="fig-triangulation-satellite-text-administrative-data-1-desc">四步：卫星、文本、行政数据、区间估计。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">多源三角验证链</text>
<text x="24" y="54" font-size="11" text-anchor="start">卫星、文本、行政数据、区间估计四步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">卫星</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">灯光 4%</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">文本</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">情绪 6%</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">行政</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">登记 3%</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">区间</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">4%—5%</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：从多源到区间；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-triangulation-satellite-text-administrative-data-2-title fig-triangulation-satellite-text-administrative-data-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-triangulation-satellite-text-administrative-data-2-title">多源估计对比</title>
<desc id="fig-triangulation-satellite-text-administrative-data-2-desc">三个来源的点估计与总体区间。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">三个来源的估计与区间</text>
<text x="24" y="54" font-size="11" text-anchor="start">卫星 4%、文本 6%、行政 3%；区间 3%—6%。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">卫星</text>
<rect x="178" y="78" width="240" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">4%</text>
<text x="20" y="145" font-size="12">文本</text>
<rect x="178" y="126" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">6%</text>
<text x="20" y="193" font-size="12">行政</text>
<rect x="178" y="174" width="180" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">3%</text>
<text x="20" y="241" font-size="12">上界</text>
<rect x="178" y="222" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">6%</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：%。</text>
</g>
</svg>
<figcaption>图 2：多源估计对比；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-triangulation-satellite-text-administrative-data-3-title fig-triangulation-satellite-text-administrative-data-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-triangulation-satellite-text-administrative-data-3-title">多源组合的二维矩阵</title>
<desc id="fig-triangulation-satellite-text-administrative-data-3-desc">两轴：独立性、覆盖一致性；四象限对应强验证、弱验证、口径冲突和伪验证。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">独立性与覆盖一致性的四类多源组合</text>
<text x="24" y="54" font-size="11" text-anchor="start">独立、覆盖一致最可信；共享来源、覆盖不一致最不可信。</text>
<text x="40" y="68" font-size="11">独立</text>
<text x="40" y="286" font-size="11">共享来源</text>
<text x="110" y="314" font-size="11" text-anchor="middle">覆盖不一致</text>
<text x="500" y="314" font-size="11" text-anchor="middle">覆盖一致</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">口径冲突</text>
<text x="108" y="130" font-size="11" text-anchor="start">独立、覆盖不一致</text>
<text x="108" y="170" font-size="11" font-weight="700">先对齐</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">强验证</text>
<text x="350" y="130" font-size="11" text-anchor="start">独立、覆盖一致</text>
<text x="350" y="170" font-size="11" font-weight="700">可信</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">伪验证</text>
<text x="108" y="244" font-size="11" text-anchor="start">共享、覆盖不一致</text>
<text x="108" y="284" font-size="11" font-weight="700">不可信</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">弱验证</text>
<text x="350" y="244" font-size="11" text-anchor="start">共享、覆盖一致</text>
<text x="350" y="284" font-size="11" font-weight="700">参考</text>
</g>
</svg>
<figcaption>图 3：多源组合的二维矩阵；分类示意。</figcaption>
</figure>

图 1 把卫星、文本、行政数据和区间估计串成验证链；图 2 比较三个来源的估计与区间；图 3 用“独立性—覆盖一致性”两轴划出四类多源组合。图中数字均为教学假设。

## 失败条件与边界

**边界一：多源不等于独立。** 如果三个来源都引用同一份统计，它们不是独立验证；要看采集过程。

**边界二：卫星不是万能。** 灯光和遥感能测活动和土地变化，但测不了收入分配、服务质量和制度；要与其他来源结合。

**边界三：文本有叙事偏差。** 新闻和社交媒体受平台、语言和事件影响；不能把热度当成事实。

**误解一：三个来源平均就是三角验证。** 平均会掩盖分歧；要先检查独立性和误差方向。

**误解二：行政数据最准确。** 行政数据覆盖特定人群，漏报和申报激励会导致系统性偏差；它不是真值。

## 结果解读：三角验证、卫星数据与行政数据

**三角验证不是“多找几个数据源”**，而是用相互独立的测量验证同一构念。卫星影像、文本、行政记录和调查各有误差，且误差来源不同；若三者指向同一结论，可信度更高，若分歧，要解释为什么。

**卫星数据**的优势是覆盖广、频率高、可回溯；劣势是分辨率、云层、算法和地面真值。夜间灯光、作物 NDVI、建筑足迹、船舶 AIS 都需要校准；灯光与经济活动的关系非线性，不能直接当 GDP。

**文本数据**（新闻、财报、社交媒体）能捕捉预期和情绪，但受平台选择、语言、审查和算法影响；词频不等于经济变量，需要人工标注、主题模型和外部验证。

**行政数据**（税务、社保、海关、登记）覆盖全、定义清楚，但可能滞后、口径变化、访问受限；行政记录与调查的定义差异会导致不可比。

**匹配与隐私**：微观匹配需要个体标识，受隐私法限制；差分隐私、聚合和合成数据可以降低风险，但会损失精度。

**三角验证的设计**：先明确构念和误差结构，再选独立数据源；若数据源相关（同一调查衍生），不能算独立验证。

**测量**：覆盖率、频率、误差、口径一致性、匹配率。单一数据源的精度不等于整体可信度。

**常见误用**：把卫星灯光当 GDP、把词频当情绪、把行政数据当无误差、把相关数据源当独立验证。

**最后**，三角验证的价值是“误差不相关”；若误差同源，再多数据也只是重复同一个偏差。

## 复现与检查清单

复现清单至少包含：数据版本与下载日期、影像云量和预处理参数、文本抓取关键词与去重规则、行政数据的申报口径和修订版本、地理和时间对齐方法、缺失值处理、区间合成规则，以及不确定性来源。代码要能从原始文件重跑出同一张区间表；若某一步依赖人工判断，写明判断规则和复核人。复现不是追求完全相同的点估计，而是让读者能检查每个来源怎样进入最终区间。

## 多源判读清单

拿到一组“多源验证”的结论，先问五项：

1. **来源真的独立吗？** 共享底层数据、同一采集机构或同一利益相关方，会让“多源”变成同一误差的多次复制。
2. **测量的是同一个构念吗？** 灯光、文本情绪和税务登记可能分别代理活动、信心和正规部门；口径不对齐，交集没有意义。
3. **误差方向是否已知？** 每个来源偏高还是偏低、在什么条件下偏；都偏高时平均会放大偏差。
4. **区间如何合成？** 交集、加权中位数和贝叶斯更新各有假设；要报告不确定性来源和权重。
5. **能否复现？** 数据版本、清洗规则、地理对齐和代码是否公开；不能复现的多源只是多个故事。

三角验证的价值在于“独立误差互相校验”，不是“来源数量多”。

## 反证条件

三角验证的结论依赖独立性和口径：

1. **来源共享底层数据。** 若卫星、文本和行政数据都来自同一采集系统或同一机构，误差高度相关，验证价值下降。
2. **构念不对齐。** 若灯光代理活动、文本代理情绪、税务代理正规部门，三者测的不是同一件事，交集无意义。
3. **误差方向未知。** 若三个来源都系统性偏高，平均会放大偏差，而不是缩小。
4. **区间合成假设错误。** 若把独立来源的区间直接平均，忽略权重和相关性，不确定性被低估。
5. **无法复现。** 若数据版本、清洗规则和代码不公开，多源结论只是多个故事。

**实践含义：** 多源验证要先证独立、再证同构、最后合成区间；来源数量不等于信息量，独立误差才值钱。

**数据附注：** 报告每个来源的缺失率、覆盖率和误差方向；缺失不是随机时，区间合成会偏。

**范围说明：** 按群体报告缺失率和覆盖率；总体缺失率会掩盖小地区和高收入群体的偏差。

**最后：** 按群体报告缺失率；总体缺失率会掩盖小地区和高收入群体的偏差。

## 练习

1. 说明卫星、文本和行政数据各自的盲区。
2. 三个来源估计 4%、6%、3%，可以直接平均吗？
3. 若灯光与税务同源，为什么不能算独立验证？
4. 如何用区间交集报告结果？
5. 三角验证的三个检查是什么？
6. 行政数据为什么不是真值？
7. 判断：来源越多，结论越可信吗？说明理由。
8. 为什么卫星灯光不能直接当作 GDP？
9. 三角验证中，什么情况下多个数据源不算独立？
10. **反事实演算。** 从《多源测量的三角验证：卫星、文本与行政数据》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《多源测量的三角验证：卫星、文本与行政数据》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **来源复核（高阶）。** 在《多源测量的三角验证：卫星、文本与行政数据》中，核心来源[1]《Data-Driven Innovation: Big Data for Growth and Well-Being》（OECD Publishing, 2015）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修 RES-004；对照 RES-010；相邻 RES-031、ECO-025。请结合《多源测量的三角验证：卫星、文本与行政数据》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 OECD Publishing, 2015 的《Data-Driven Innovation: Big Data for Growth and Well-Being》（https://www.oecd-ilibrary.org/content/dam/oecd/en/publications/reports/2015/10/data-driven-innovation_g1g503d8/9789264229358-en.pdf，访问日期 2026-11-21），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修 RES-004；对照 RES-010；相邻 RES-031、ECO-025。结合本文的核心内容：单一数据源都有盲区：卫星看不到地下经济，文本有选择性偏差，行政数据有申报激励。 作答时还应写出边界或反例：单一数据源都有盲区：卫星看不到地下经济，文本有选择性偏差，行政数据有申报激励。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 延伸阅读：卫星、文本与行政数据研究

**卫星经济学**：Henderson 等用夜间灯光验证 GDP 和城市化；Chen 与 Nordhaus 用灯光校准区域产出；作物 NDVI、船舶 AIS 和建筑足迹被用于贸易、活动和基础设施研究。

**文本即数据**：Gentzkow、Kelly 和 Taddy 综述了文本在经济学中的应用；词频、主题模型和嵌入要配合人工验证，不能直接把“情绪”当变量。

**行政数据**：Chetty 等用税务记录研究流动性、社区和代际流动；行政数据的优势是全样本，劣势是定义、访问和隐私。

**三角验证**：混合方法研究强调“误差独立”和“构念一致”；多源数据要报告区间、分歧和解释，而不是简单平均。

**阅读建议**：先读一篇卫星、一篇文本、一篇行政数据的经典应用，再设计自己的三角验证；重点是误差结构，不是数据数量。

## 本章要点

- 三角验证要求误差独立，不是数据源越多越好。
- 卫星数据覆盖广但受分辨率、云层、算法和地面真值限制。
- 文本数据受平台、语言、审查和算法影响，词频不等于变量。
- 行政数据覆盖全但可能滞后、口径变化、访问受限。
- 报告区间、分歧和解释，比简单平均更可信。

<figure>
  <svg role="img" aria-labelledby="res-035-zh-fig4-title res-035-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-035-zh-fig4-title">边界条件判断卡</title>
    <desc id="res-035-zh-fig4-desc">四个条件分别检查多源测量、三角验证、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">多源测量</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">三角验证</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查多源测量、三角验证、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

### 决策单：多源测量、三角验证、制度边界 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《多源测量的三角验证：卫星、文本与行政数据》时，把“多源测量”“三角验证”“制度边界”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是方法文，先把输入、步骤和失败条件写全。

先写多源测量的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和三角验证是不是同一层次。

接着写三角验证与制度边界的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-035｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-035｜最后写反证：若换样本、换时期或换度量，制度边界消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-035｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-035｜如果只能保留一行，就保留制度边界的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-035｜这张单子不是一次性作业。每读到一个新数字，就回到“多源测量”或“制度边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-035｜存档时把《多源测量的三角验证：卫星、文本与行政数据》的“多源测量”与“制度边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-035｜来源怎么用：完整出处见文末来源。这条来自National Institute of Standards and Technology，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 关联

先修 RES-004；对照 RES-010；相邻 RES-031、ECO-025。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OECD Publishing, 2015 | 支持大数据、数据驱动创新与测量机会。 |
| [2] World Bank | 支持土地、产权与地理信息的测量问题。 |
| [3] Board of Governors of the Federal Reserve System | 支持家庭财富、收入与调查抽样方法。 |
| [4] OpenStax | 支持收入不平等测量、口径与局限。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Child employment in services, male (% of male economically active children ages 7-14)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CE2, Mathematics, under minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, success rate (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CM2, Mathematics, under minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment at the end of secondary (BAC) in Guinea, success rate (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-035-01"></div>

## 来源

1. OECD, *Data-Driven Innovation: Big Data for Growth and Well-Being*. OECD Publishing, 2015, accessed 2026-11-21. <https://www.oecd-ilibrary.org/content/dam/oecd/en/publications/reports/2015/10/data-driven-innovation_g1g503d8/9789264229358-en.pdf>
2. Klaus Deininger; World Bank, *Land Policies for Growth and Poverty Reduction*. World Bank, accessed 2026-11-23. <https://openknowledge.worldbank.org/server/api/core/bitstreams/e2a263a5-307c-563e-b431-51a42583d446/content>
3. Board of Governors of the Federal Reserve System, *Survey of Consumer Finances (SCF)*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/econres/scfindex.htm>
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 15.4 Income Inequality: Measurement and Causes*. OpenStax, accessed 2026-11-03. <https://openstax.org/books/principles-economics-3e/pages/15-4-income-inequality-measurement-and-causes>
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Child employment in services, male (% of male economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.SRV.0714.MA.ZS>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Niger, CE2, Mathematics, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.23_NER.LEAR.TEST.CE2.MATH.UNDERMIN>（访问日期：2026-12-19）
9. World Bank. *National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, success rate (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.24_GIN.LEAR.TEST.BEPC.SUCC>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Niger, CM2, Mathematics, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.24_NER.LEAR.TEST.CM2.MATH.UNDERMIN>（访问日期：2026-12-19）
11. World Bank. *National assessment at the end of secondary (BAC) in Guinea, success rate (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.25_GIN.LEAR.TEST.BAC.SUCC>（访问日期：2026-12-19）
