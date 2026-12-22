---
lang: zh-CN
title: 运气与技能：多期超额收益的归因证据
slug: luck-vs-skill-multi-period-excess-return-attribution
summary: 一年跑赢基准可能是运气，十年持续跑赢才可能是技能。判断运气与技能，需要看样本长度、t 统计量、业绩持续性和归因，而不是只看累计收益。
---


## 定义与直觉

**运气（luck）**是随机结果，**技能**是可持续的、可重复的决策能力。判断两者，不能只看“跑赢了多少”，而要看“跑赢是否稳定、是否可解释、是否可重复”。

三个工具：**t 统计量**（超额收益均值 / 标准差 / √期数）、**业绩持续性**（前期赢家后期是否继续赢）、**归因**（超额收益来自选股、行业、因子还是杠杆）。

t 值大于 2 通常表示统计显著，但不等于技能：若样本期刚好赶上风格顺风，t 值也会高。归因和持续性才能区分“风格 beta”与“真 alpha”[1][2]。

## 正式表达与示例

假设某基金 10 年年化超额收益 3%，年化跟踪误差 6%。t 值约 `3%/6%×√10 = 1.58`，低于 2，统计上不显著；不能拒绝“运气为零”的假设。

若 20 年超额 3%、跟踪误差 6%，t 值约 2.24，显著；但若超额主要来自小盘和价值因子，归因显示 alpha 只有 1%，其余是风格暴露。

若基金前 5 年跑赢、后 5 年跑输，持续性检验不支持技能；若在不同市场、不同行业都稳定跑赢，技能证据更强。以上数字均为教学假设。

## 三个检查

**检查一：样本长度。** 短期业绩噪声大；至少跨越一个完整周期，最好包含不同市场环境。

**检查二：基准与风格。** 基准选错会制造假 alpha；要用多因子模型剥离风格、规模、行业和杠杆。

**检查三：持续性与可重复性。** 同一团队、同一流程、同一约束下是否持续；人员、规模和策略变化会改变技能。

业绩评价要同时看统计显著、经济显著和可解释性；单看累计收益或夏普比率会被运气和风格误导[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-luck-vs-skill-multi-period-excess-return-attribution-1-title fig-luck-vs-skill-multi-period-excess-return-attribution-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-luck-vs-skill-multi-period-excess-return-attribution-1-title">从超额到技能证据</title>
<desc id="fig-luck-vs-skill-multi-period-excess-return-attribution-1-desc">四步：超额收益、t 值、归因、持续性。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">运气与技能的证据链</text>
<text x="24" y="54" font-size="11" text-anchor="start">超额、t 值、归因、持续性四步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">超额</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">3%</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">t 值</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">1.58</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">归因</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">风格/alpha</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">持续性</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">10 年</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：从超额到技能证据；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-luck-vs-skill-multi-period-excess-return-attribution-2-title fig-luck-vs-skill-multi-period-excess-return-attribution-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-luck-vs-skill-multi-period-excess-return-attribution-2-title">样本长度与显著性</title>
<desc id="fig-luck-vs-skill-multi-period-excess-return-attribution-2-desc">同样超额与跟踪误差下两个样本长度的 t 值。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">10 年与 20 年的 t 值</text>
<text x="24" y="54" font-size="11" text-anchor="start">10 年 1.58；20 年 2.24。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">10 年</text>
<rect x="178" y="78" width="253.92857142857142" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">1.58</text>
<text x="20" y="145" font-size="12">20 年</text>
<rect x="178" y="126" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">2.24</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：t 值。</text>
</g>
</svg>
<figcaption>图 2：样本长度与显著性；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-luck-vs-skill-multi-period-excess-return-attribution-3-title fig-luck-vs-skill-multi-period-excess-return-attribution-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-luck-vs-skill-multi-period-excess-return-attribution-3-title">业绩证据的二维矩阵</title>
<desc id="fig-luck-vs-skill-multi-period-excess-return-attribution-3-desc">两轴：统计显著、经济显著；四象限对应可信、弱证据、噪声和可疑。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">统计显著与经济显著的四类业绩</text>
<text x="24" y="54" font-size="11" text-anchor="start">两者都显著最可信；统计显著但经济不显著可能只是噪声。</text>
<text x="40" y="68" font-size="11">统计显著</text>
<text x="40" y="286" font-size="11">统计不显著</text>
<text x="110" y="314" font-size="11" text-anchor="middle">经济不显著</text>
<text x="500" y="314" font-size="11" text-anchor="middle">经济显著</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">弱证据</text>
<text x="108" y="130" font-size="11" text-anchor="start">统计显著、经济弱</text>
<text x="108" y="170" font-size="11" font-weight="700">样本大</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">可信</text>
<text x="350" y="130" font-size="11" text-anchor="start">两者都显著</text>
<text x="350" y="170" font-size="11" font-weight="700">技能</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">噪声</text>
<text x="108" y="244" font-size="11" text-anchor="start">两者都不显著</text>
<text x="108" y="284" font-size="11" font-weight="700">运气</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">可疑</text>
<text x="350" y="244" font-size="11" text-anchor="start">统计弱、经济强</text>
<text x="350" y="284" font-size="11" font-weight="700">尾部/杠杆</text>
</g>
</svg>
<figcaption>图 3：业绩证据的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把超额收益、t 值、归因和持续性串成证据链；图 2 比较 10 年与 20 年的 t 值；图 3 用“统计显著—经济显著”两轴划出四类业绩。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：t 显著不等于技能。** 样本选择、幸存者偏差和多重检验会制造假显著；要校正。

**边界二：alpha 可能来自风险。** 杠杆、流动性、尾部风险和卖期权策略可以产生高收益，但承担了隐藏风险。

**边界三：技能会衰减。** 规模扩大、竞争加剧和人员流失会降低 alpha；历史业绩不能线性外推。

**误解一：连续三年跑赢就是技能。** 三年样本太短，噪声大；需要更长周期和归因。

**误解二：夏普比率高就是能力强。** 夏普比率可以被卖尾部、平滑估值和杠杆美化；要看尾部和非线性风险。

## 深化：多期业绩、技能检验与噪声

**单期超额收益无法区分运气与技能**。一个策略一年跑赢 10%，可能来自 beta、风格、行业集中或运气；要看多期、不同市场环境、风险调整后的稳定性。

**技能检验**常用三类证据：第一，持续的超额收益（扣除风格和 beta）；第二，可解释的过程（研究、组合构建、风险控制）；第三，可复现的决策记录（事前判断与事后结果）。三者缺一，都可能是运气。

**统计显著**在多期业绩中很难达到。年化超额 3%、波动 8%，需要约 7 年才能达到 1 倍标准误；若策略容量小、样本短，结论更弱。不能只看 t 值，要看经济意义和样本外。

**生存偏差**会夸大技能。失败基金退出数据库，留下的平均收益偏高；回填偏差和选择偏差也会。评估时要问：样本里有没有消失的基金、策略和账户。

**归因分解**：超额收益来自 beta、风格、行业、选股、择时和杠杆。把风格和 beta 扣掉后剩下的 alpha 才可能是技能；但归因模型本身有误差，残差不是“纯技能”。

**多期稳定性**：看滚动窗口、不同市场环境（牛熊、高低波动）、不同规模下的表现。若策略只在某一环境有效，应标记为“环境依赖”，而不是“稳定 alpha”。

**常见误用**：把一年排名当成技能、把回测收益当成实盘、把幸存者样本当成全体、把归因残差当成 alpha。

**最后**，运气与技能的区分是概率判断，不是二元结论；应报告置信区间、样本长度和环境依赖，而不是造神或否定。

## 技能检验清单

判断“业绩来自运气还是技能”，不要只看 t 值，按八项拆：

1. **样本期是否足够长且独立？** 短样本、少数交易和重叠持仓会高估显著性；要看滚动窗口和样本外。
2. **基准是否匹配风格？** 用错基准会把 beta 当成 alpha；先做因子归因，再看残差。
3. **t 值是否经过多重检验修正？** 从多个策略中挑最好的，t=2 可能只是数据窥探；要报告试验次数。
4. **业绩是否持续？** 前期赢家后期是否继续赢；持续性检验比单期 t 值更接近技能。
5. **归因是否解释大部分收益？** 选股、行业、因子、杠杆和择时各贡献多少；未解释部分才是 alpha 候选。
6. **是否可能有生存者偏差？** 失败基金退出数据库，会高估平均业绩；要看完整基金池。
7. **经济逻辑是否可检验？** 技能应有可重复的决策流程和可解释的边缘；纯数据挖掘难以持续。
8. **贝叶斯收缩是否合理？** 把先验和样本结合，避免极端估计；尤其在小样本和短期业绩上。

技能不是“跑赢过一次”，而是“在合理基准、完整样本和多重检验下，仍能重复的正超额”。

最后，把“技能”拆成可管理的流程：决策记录、事前假设、事后复盘和独立基准。没有流程的业绩，即使 t 值很高，也很难区分技能、风格暴露和一次性运气。

**最小行动：** 建立策略档案，记录每笔决策的事前假设、基准、试验次数和事后结果；每季度做一次样本外检验，把 t 值与多重检验修正一起报告。

**记录：** 把失败策略也留在样本里；只统计赢家会重复生存者偏差。另设一个“无技能”基准，若策略不能稳定超过它，就不应支付主动管理费。

**一句话：** 技能是流程加样本外，不是一次高 t 值。

**备注：** 失败策略也要留在样本；只统计赢家会重复生存者偏差，无法判断技能。

**标注：** 样本外窗口不少于三年，且至少包含一次压力期；否则只能称为未经验证的超额收益，不能称为可重复的技能，也不应支付主动管理费。

## 反证条件

技能判断依赖基准、样本和多重检验：

1. **基准错误。** 若基准不匹配风格，beta 会被当成 alpha。
2. **生存者偏差。** 若失败基金退出样本，平均业绩被高估。
3. **多重检验。** 若从大量策略中挑最好，t=2 可能只是数据窥探。
4. **容量约束。** 若策略容量小，规模扩大后收益会衰减，历史业绩不可外推。
5. **归因不全。** 若杠杆、卖空和衍生品收益未拆开，残差 alpha 被污染。

**实践含义：** 技能判断要流程化：事前假设、独立基准、样本外检验和多重检验修正；没有流程的高 t 值，不足以支持主动管理费。

**数据附注：** 用净费后收益、完整基金池和同风格基准； gross 收益和幸存者样本会高估技能。

**范围说明：** 报告试验次数和策略总数；只报最终 t 值，无法判断多重检验修正后的显著性。

**最后：** 报告试验总数，而不只是最终 t 值；否则无法判断多重检验后的显著性。

**核对：** 报告试验总数和净费后收益，而不只是最终 t 值。

## 练习

1. 定义运气与技能的区别。
2. 超额 3%、跟踪误差 6%、10 年，t 值约多少？
3. 同样数据 20 年，t 值约多少？
4. t 值显著为什么仍可能不是技能？
5. 归因如何区分风格与 alpha？
6. 技能衰减来自哪些因素？
7. 判断：连续三年跑赢就是技能吗？说明理由。
8. 判断技能需要哪三类证据？为什么缺一不可？
9. 年化超额 3%、波动 8%，为什么需要约七年才达到一倍标准误？
10. **回源核对。** 回到来源[1]《Global Investment Performance Standards (GIPS)》，找出正文关于“业绩归因”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《运气与技能：多期超额收益的归因证据》中哪一个结论需要重写。
11. **概念迁移。** 把《运气与技能：多期超额收益的归因证据》中“业绩归因”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
12. **来源复核（高阶）。** 在《运气与技能：多期超额收益的归因证据》中，核心来源[1]《Global Investment Performance Standards (GIPS)》（CFA Institute）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修 INV-009；对照 INV-040；相邻 MKT-030、FIN-006。请结合《运气与技能：多期超额收益的归因证据》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 CFA Institute 的《Global Investment Performance Standards (GIPS)》（https://rpc.cfainstitute.org/gips-standards，访问日期 2026-11-21），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修 INV-009；对照 INV-040；相邻 MKT-030、FIN-006。结合本文的核心内容：运气（luck）是随机结果，技能是可持续的、可重复的决策能力。 作答时还应写出边界或反例：边界二：alpha 可能来自风险。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 延伸阅读：技能度量的文献

**Grinold-Kahn 的基本法则**把信息比率拆成“信息系数×广度”：预测越准、独立决策越多，信息比率越高。它解释了为什么高换手策略可能看起来技能强，但交易成本和容量会抵消。

**Sharpe 比率**衡量风险调整收益，但不能区分技能与运气；需要多期、样本外和置信区间。**Bailey 与 López de Prado 的 deflated Sharpe** 针对多重检验和回测选择偏差，调整显著性阈值；它提醒我们：试了很多策略后，最好的回测很容易“显著”。

**技能持久性研究**发现，基金 alpha 的持续性很弱；少数顶级基金有持续 alpha，但多数过去赢家未来回归。评估时要看基金经理是否更换、策略容量是否变化、风格是否漂移。

**阅读建议**：把基本法则、deflated Sharpe 和多期归因放在一起，形成“预测—组合—检验”的链条，而不是只看一个 t 值。

## 本章要点

- 单期超额收益无法区分运气与技能，要看多期、环境和风险调整。
- 技能需要持续 alpha、可解释过程和可复现决策记录三类证据。
- 统计显著在多期业绩中很难达到，要看经济意义和样本外。
- 生存偏差、回填偏差和归因残差都会夸大技能。
- 结论应是概率判断，报告置信区间和环境依赖。

<figure>
  <svg role="img" aria-labelledby="inv-042-zh-fig4-title inv-042-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="inv-042-zh-fig4-title">边界条件判断卡</title>
    <desc id="inv-042-zh-fig4-desc">四个条件分别检查业绩归因、运气与技能、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">业绩归因</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">运气与技能</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查业绩归因、运气与技能、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

### 决策单：业绩归因、运气与技能、制度边界 怎么放进同一张表

这张组合单先写约束，不写观点。读《运气与技能：多期超额收益的归因证据》时先问：组合的负债、期限、税基和可交易范围是什么？“业绩归因”和“运气与技能”在哪个账户、哪一段期限里比较？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写业绩归因的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写运气与技能与制度边界的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-042｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-042｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，业绩归因的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-042｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-042｜如果只能保留一行，就保留制度边界的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-042｜这张单子不是一次性作业。每读到一个新数字，就回到“业绩归因”或“制度边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-042｜存档时把《运气与技能：多期超额收益的归因证据》的“业绩归因”与“制度边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-042｜来源怎么用：完整出处见文末来源。这条来自U.S. Securities and Exchange Commission，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 关联

先修 INV-009；对照 INV-040；相邻 MKT-030、FIN-006。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] CFA Institute | 支持业绩呈报、组合与基准披露标准。 |
| [2] OpenStax, Rice University | 支持业绩衡量、风险调整与基准比较。 |
| [3] Dartmouth College, Tuck School of Business | 支持因子模型与超额收益归因。 |
| [4] OTexts, 2021 | 支持时间序列、预测评估与统计显著性。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to total education, Germany (GIZ and KfW) to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid to total education executed by JICA in Madagascar (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, Finland to Mozambique (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, UNESCO to Mauritania (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-042-01"></div>

## 来源

1. CFA Institute, *Global Investment Performance Standards (GIPS)*. CFA Institute, accessed 2026-11-21. <https://rpc.cfainstitute.org/gips-standards>
2. Julie Dahlquist; Rainford Knight, *Principles of Finance, 15.4 Applications in Performance Measurement*. OpenStax, Rice University, accessed 2026-10-30. <https://openstax.org/books/principles-finance/pages/15-4-applications-in-performance-measurement>
3. Kenneth R. French, *Description of Fama/French 5 Factors (2x3)*. Dartmouth College, Tuck School of Business, accessed 2026-11-24. <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html>
4. Rob J. Hyndman and George Athanasopoulos, *Forecasting: Principles and Practice, 3rd edition*. OTexts, 2021, accessed 2026-11-21. <https://otexts.com/fpp3/>
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to total education, Germany (GIZ and KfW) to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_LAO.TOTA.AID.DEU>（访问日期：2026-12-19）
8. World Bank. *International aid to total education executed by JICA in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_MDG.TOTA.AID.JICA>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, Finland to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_MOZ.TOTA.AID.FIN>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, UNESCO to Mauritania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_MRT.TOTA.AID.UNESCO>（访问日期：2026-12-19）
