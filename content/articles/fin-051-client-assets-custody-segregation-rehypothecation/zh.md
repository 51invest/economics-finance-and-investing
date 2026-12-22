---
lang: zh-CN
title: 客户资产托管：隔离、再质押与机构失败
slug: client-assets-custody-segregation-rehypothecation
summary: 客户资产不是机构的自有资产；托管的核心是隔离和可追溯。客户资产如果被混同、再质押或借给对手方，机构倒闭时就会变成普通债权。托管链越长，追索越难。
---


## 定义与直觉

**客户资产**是客户委托机构保管、交易或管理的现金和证券，不是机构的自有资产。**托管**是保管和记录客户资产的服务；**隔离**是把客户资产与机构自有资产、其他客户资产分开；**再质押**是把客户资产作为抵押品再次使用。

隔离的目的不是“防止机构倒闭”，而是“机构倒闭时客户能拿回自己的资产”。如果资产混同，客户就变成普通债权人，和其他债权人排队分配。

托管链通常包括：客户—顾问—经纪商—托管银行—中央证券存管。链条越长，账户控制、对账和法律追索越复杂；跨境托管还涉及当地破产法[1][2]。

## 正式表达与示例

假设客户 A 把 1,000 万元证券交给顾问，顾问转托管给经纪商，经纪商再存于托管银行。若顾问把客户资产与自有资产混同，顾问破产时客户 A 只能申报普通债权，回收率可能只有 40%，拿回 400 万元。

若资产隔离在客户账户，且账户名、受益人记录完整，客户 A 可以主张取回证券，回收率接近 100%，但可能要等破产程序、支付托管费和法律费用。

若经纪商把客户证券再质押给对手方，对手方在经纪商违约时可以处置抵押品；客户 A 的追索要排在对手方之后。再质押越深，客户资产越难追回。以上数字均为教学假设。

## 三个检查

**检查一：账户隔离。** 客户资产是否在独立账户、以客户名义或受益人登记？是否与自有资产分开？

**检查二：再质押授权。** 合同是否允许机构借出、质押或再使用客户资产？授权范围、对手方和替代资产条款是什么？

**检查三：托管链与对账。** 托管银行、子托管和中央存管的账户是否对得上？是否有独立审计和客户对账单？

机构失败时，客户资产的追索取决于法律结构、账户记录和资产是否还在托管链中；不是所有“客户资产”都受同等保护[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-client-assets-custody-segregation-rehypothecation-1-title fig-client-assets-custody-segregation-rehypothecation-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-client-assets-custody-segregation-rehypothecation-1-title">托管链与追索</title>
<desc id="fig-client-assets-custody-segregation-rehypothecation-1-desc">五步：客户、顾问、经纪商、托管银行、中央存管。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">客户资产托管链</text>
<text x="24" y="54" font-size="11" text-anchor="start">客户、顾问、经纪商、托管银行、中央存管五步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">客户</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">委托</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">顾问</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">管理</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">经纪商</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">交易</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">托管银行</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">保管</text>
<rect x="502" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="557" y="140" font-size="12" text-anchor="middle">中央存管</text>
<text x="557" y="184" font-size="12" text-anchor="middle" font-weight="700">登记</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="491" y1="160" x2="501" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：托管链与追索；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-client-assets-custody-segregation-rehypothecation-2-title fig-client-assets-custody-segregation-rehypothecation-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-client-assets-custody-segregation-rehypothecation-2-title">客户资产回收率</title>
<desc id="fig-client-assets-custody-segregation-rehypothecation-2-desc">两种法律结构下的回收率对比。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">隔离与混同的回收率</text>
<text x="24" y="54" font-size="11" text-anchor="start">隔离接近 100%；混同约 40%。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">隔离</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">100%</text>
<text x="20" y="145" font-size="12">混同</text>
<rect x="178" y="126" width="144" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">40%</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：%。</text>
</g>
</svg>
<figcaption>图 2：客户资产回收率；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-client-assets-custody-segregation-rehypothecation-3-title fig-client-assets-custody-segregation-rehypothecation-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-client-assets-custody-segregation-rehypothecation-3-title">客户资产的二维矩阵</title>
<desc id="fig-client-assets-custody-segregation-rehypothecation-3-desc">两轴：隔离程度、再质押深度；四象限对应安全、承压、可控和危险。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">隔离程度与再质押深度的四类状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">高隔离、低再质押最安全；低隔离、高再质押最危险。</text>
<text x="40" y="68" font-size="11">隔离高</text>
<text x="40" y="286" font-size="11">隔离低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">再质押浅</text>
<text x="500" y="314" font-size="11" text-anchor="middle">再质押深</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">安全</text>
<text x="108" y="130" font-size="11" text-anchor="start">高隔离、浅质押</text>
<text x="108" y="170" font-size="11" font-weight="700">可追索</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">承压</text>
<text x="350" y="130" font-size="11" text-anchor="start">高隔离、深质押</text>
<text x="350" y="170" font-size="11" font-weight="700">排后</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">可控</text>
<text x="108" y="244" font-size="11" text-anchor="start">低隔离、浅质押</text>
<text x="108" y="284" font-size="11" font-weight="700">普通债权</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">危险</text>
<text x="350" y="244" font-size="11" text-anchor="start">低隔离、深质押</text>
<text x="350" y="284" font-size="11" font-weight="700">难追回</text>
</g>
</svg>
<figcaption>图 3：客户资产的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把客户、顾问、经纪商、托管银行和中央存管串成一条托管链；图 2 比较隔离与混同下的回收率；图 3 用“隔离程度—再质押深度”两轴划出四类客户资产状态。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：隔离不等于保险。** 隔离保护客户所有权，但不保证资产价值；市场风险仍由客户承担。

**边界二：现金与证券规则不同。** 客户现金可能被存入银行并受存款保险额度限制；证券托管规则与现金不同。

**边界三：跨境托管受当地法律约束。** 子托管所在地的破产法、外汇管制和资产冻结会影响追索。

**误解一：大机构托管更安全。** 规模大不代表隔离好；托管链、再质押和审计质量才是关键。

**误解二：客户资产一定在机构资产负债表上。** 隔离资产不应计入机构自有资产；混同或再质押会改变法律地位。

## 深化：法律所有权、混同与再质押

**客户资产的核心不是“放在哪个账户”，而是“法律上归谁”**。在托管安排中，客户仍是资产的所有人，托管人只是保管人；若托管人破产，客户资产不应进入破产财产。但这个结论取决于当地法律、账户结构和合同条款，不能想当然。

** segregated 与 omnibus 的差别**：单独账户把每个客户的资产分开，破产时容易识别；混同账户把多个客户的资产放在一起，破产时需要用记录分配，若记录不全，客户可能按比例受偿，甚至被当成一般债权。机构客户常用混同账户降低成本，但要对账和记录提出更高要求。

**再质押（rehypothecation）** 是托管人或经纪商把客户资产再借出去、再抵押。它提高市场流动性，也让客户资产暴露于对手方风险。合同通常设定再质押比例上限（如 140% 超额抵押），但压力时抵押品价值下跌，客户可能无法及时取回。

**雷曼和 MF Global 的教训**：客户资产在破产时可能被冻结数年，客户只能拿到部分赔偿；混同、再质押和跨境法律差异让追索更复杂。选择托管人时，要看破产隔离的法律意见、账户结构、再质押政策和保险安排。

**运营控制**要看：每日对账、独立托管、资产标识、公司行为处理、现金扫除和跨境转移。控制失效时，客户资产可能被误用或延迟返还。

**监管**：客户资产通常要求隔离、不得与自有资产混同、定期报告和独立审计；再质押要披露、限额和客户同意。跨境托管还要看当地监管是否承认客户资产优先权。

**常见误用**：把“托管人很大”当成“资产安全”，忽略破产隔离；把“账户上有余额”当成“法律上归客户”，忽略混同和再质押；把“监管牌照”当成“资产保险”，忽略跨境法律差异。

**最后**，客户资产保护是法律、运营和合同的三重安排。投资者要问：资产在谁的账上、法律上归谁、能不能被再质押、破产时怎么分配。四个问题答不清，托管风险就没有被真正管理。

## 压力情景：托管人倒闭时怎么办

**情景一，托管人破产**：客户资产若法律上隔离、记录完整，应能较快返还或转移到新托管人；若混同或记录缺失，客户可能按比例受偿，甚至被当成一般债权。返还时间可能数月到数年。

**情景二，再质押对手方违约**：客户资产被借给对手方，对手方破产时，客户只能作为担保债权人排队；若抵押品价值不足，可能只能拿回部分。合同里的再质押上限和超额抵押决定损失大小。

**情景三，跨境托管**：资产在另一司法辖区，破产程序、优先权和资产冻结规则不同；客户可能需要当地律师、耗时更长。选择跨境托管时，要确认当地法律是否承认客户资产优先权。

**应对清单**：保留账户结构和资产记录、要求独立托管和对账、限制再质押、购买保险、准备备用托管人、定期演练转移。客户资产保护不是合同签字就结束，而是持续运营。

**尽调问题**：资产在谁的账上？法律上归谁？能否再质押？破产时怎么分配？四个问题答不清，托管风险就没有被真正管理。

## 要点回顾

- 客户资产保护的核心是法律所有权，不是账户位置；破产隔离取决于当地法律和合同。
- 单独账户易于识别和返还；混同账户依赖记录分配，记录缺失时客户可能按比例受偿。
- 再质押提高流动性，也让客户资产暴露于对手方风险；上限和超额抵押决定损失大小。
- 雷曼和 MF Global 说明客户资产可能被冻结数年，跨境托管更复杂。
- 运营控制包括每日对账、独立托管、资产标识、公司行为和跨境转移。
- 尽调四问：资产在谁账上、法律归谁、能否再质押、破产怎么分配。

## 反证条件

客户资产保护的结论依赖法律隔离是否有效：

1. **隔离在法律上可执行。** 若客户资产在破产时真正优先、不被混同，托管保护成立。
2. **再质押已披露。** 若再质押、抵押和转融通被充分披露并定价，风险可被承担。
3. **托管人是系统重要机构。** 若托管人太大不能倒，处置框架和过渡银行安排决定客户资产能否快速转移。
4. **跨境托管。** 若资产在多个辖区，破产法和资产冻结会影响返还速度。

**实践含义：** 客户资产保护要看法律隔离、再质押披露和托管人处置框架；合同写明“隔离”不等于破产时能快速取回。

**数据附注：** 检查账户名称、法律管辖和再质押授权；主账户与子账户的隔离程度不同。

**范围说明：** 压力测试要覆盖托管人破产、跨境冻结和再质押链；合同隔离只是第一层，实际取回还取决于处置速度和资产位置。

**最后：** 法律上的所有权不等于及时取回；处置速度、资产位置和再质押链决定实际回收。

**核对：** 依赖隔离条款前，先走一遍破产瀑布和资产所在地。

<figure>
  <svg role="img" aria-labelledby="fin-051-zh-fig4-title fin-051-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-051-zh-fig4-title">边界条件判断卡</title>
    <desc id="fin-051-zh-fig4-desc">四个条件分别检查客户资产、托管与再质押、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">客户资产</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">托管与再质押</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查客户资产、托管与再质押、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

## 练习

1. 区分客户资产与自有资产。
2. 客户资产 1,000 万元、混同后回收率 40%，拿回多少？
3. 隔离账户下回收率接近多少？
4. 再质押如何改变客户资产的追索顺序？
5. 托管链越长，追索为什么越难？
6. 客户现金与证券的规则有何不同？
7. 判断：大机构托管一定更安全吗？说明理由。
8. 单独账户与混同账户在破产分配上有什么差别？
9. 再质押为什么提高流动性，却增加客户资产风险？
10. 托管人破产时，混同账户为什么比单独账户更难返还？
11. 再质押对手方违约时，客户按什么顺序受偿？
12. 为什么客户资产保护取决于法律所有权，而不是账户位置？
13. 混同账户在记录不完整时，客户为什么可能按比例受偿？
14. **来源对比。** 比较来源[1]《17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
15. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《客户资产托管：隔离、再质押与机构失败》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
16. **来源复核（高阶）。** 在《客户资产托管：隔离、再质押与机构失败》中，核心来源[1]《17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment adv…》（U.S. Government Publishing Office, Elec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
17. **跨文综合（高阶）。** 本文「关联」指出：先修 FIN-035；对照 FIN-036；相邻 FIN-050、FIN-049。请结合《客户资产托管：隔离、再质押与机构失败》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**16.** 参考答案：来源[1]为 U.S. Government Publishing Office, Electronic Code of Federal Regulations 的《17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers》（https://www.ecfr.gov/current/title-17/chapter-II/part-275/subpart-A/section-275.206(4)-2，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**17.** 参考答案：先修 FIN-035；对照 FIN-036；相邻 FIN-050、FIN-049。结合本文的核心内容：客户资产是客户委托机构保管、交易或管理的现金和证券，不是机构的自有资产。 作答时还应写出边界或反例：边界一：隔离不等于保险。 隔离保护客户所有权，但不保证资产价值；市场风险仍由客户承担。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 FIN-035；对照 FIN-036；相邻 FIN-050、FIN-049。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-051-01"></div>

<div data-photo="PH-FIN-051-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Government Publishing Office, Electronic Code of Federal Regulations | 支持投资顾问客户资金与证券托管规则。 |
| [2] U.S. Securities and Exchange Commission | 支持托管规则问答、账户与审计要求。 |
| [3] U.S. Securities and Exchange Commission | 支持受托义务、利益冲突与客户资产保护。 |
| [4] Financial Stability Board | 支持加密资产托管、隔离与跨境监管。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Computer, communications and other services (% of commercial service exports)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“1107000:TRANSPORT”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“110710:PURCHASE OF VEHICLES”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“1107100:PURCHASE OF VEHICLES”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“110800:COMMUNICATION”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission, *17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers*. U.S. Government Publishing Office, Electronic Code of Federal Regulations, accessed 2026-10-30. <https://www.ecfr.gov/current/title-17/chapter-II/part-275/subpart-A/section-275.206(4)-2>
2. U.S. Securities and Exchange Commission, Division of Investment Management, *Staff Responses to Questions About the Custody Rule*. U.S. Securities and Exchange Commission, accessed 2026-11-03. <https://www.sec.gov/divisions/investment/custody_faq_030510.htm>
3. U.S. Securities and Exchange Commission, *Information for Newly-Registered Investment Advisers*. U.S. Securities and Exchange Commission, accessed 2026-11-21. <https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/investment-advisers>
4. Financial Stability Board, *Regulation, Supervision and Oversight of Crypto-Asset Activities and Markets*. Financial Stability Board, accessed 2026-11-21. <https://fsb.org/wp-content/uploads/P111022-3.pdf>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Computer, communications and other services (% of commercial service exports) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/TX.VAL.OTHR.ZS.WT>（访问日期：2026-12-19）
8. World Bank. *1107000:TRANSPORT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1107000>（访问日期：2026-12-19）
9. World Bank. *110710:PURCHASE OF VEHICLES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110710>（访问日期：2026-12-19）
10. World Bank. *1107100:PURCHASE OF VEHICLES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1107100>（访问日期：2026-12-19）
11. World Bank. *110800:COMMUNICATION — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110800>（访问日期：2026-12-19）
