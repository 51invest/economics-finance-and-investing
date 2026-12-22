---
lang: zh-CN
title: "预测评估：适当评分规则、基线与概率校准"
slug: forecast-evaluation-scoring-rules-2026
summary: "介绍适当评分规则、概率校准、基线模型与滚动样本外评估，说明为何准确率不足以评价概率预测。"
---

## 定义

预测评估要同时看区分度（能否排序或判断方向）、校准度（说 70% 发生时是否约七成实现）与经济价值（在决策与成本下的收益）。只看命中率或均方误差，可能奖励极端预测或忽略概率分布，因此概率预测应使用适当评分规则 [1][2]。

适当评分规则在真实概率被报告时达到最优期望分数，例如 Brier 分数（二分类概率）与对数损失；连续变量可用分位数损失与区间覆盖率。基线模型应先于复杂模型：随机游走、历史均值、季节性朴素预测与简单线性模型往往难以击败，未跑基线的高精度不可信 [2][4]。 [1][2]

## 直觉

把预测评估想成天气预报：只报“明天会下雨”不够，还要看它说“70% 概率”时是否真的约七成下雨，以及城市是否应据此带伞或取消户外活动；评分规则就是同时衡量概率准确性与决策价值的尺子。 [2][3]

## 正式表达

Brier 分数写成 $BS = \frac{1}{N} \sum_{t=1}^N (p_t - o_t)^2$，其中 $p_t$ 为预测概率，$o_t \in \{0,1\}$ 为实际是否发生；分数越低越好，且真实概率 $p_t$ 是最优报告。若两个模型一个总报 50%，另一个在 100 次中 70 次报 70%、30 次报 30% 且校准良好，后者的 Brier 分数更低；具体数值取决于结果，不能只凭平均概率判断 [1][3][5]。 [3][4]

把本文的核心关系写成条件式：$R = B(1+r)$。其中 $B$ 是基准状态，$r$ 是相对变化，$R$ 是变化后的结果；在本文的教学算例中，较低情景为 88，基准为 100，较高情景为 112，压力情景为 78，单位均为指数点。这些数字只用于演示如何代入、比较和复算，不代表实测数据。

## 适用条件

适用条件包括：评估期与训练期分离、无前视与幸存者偏差、概率定义与事件边界清晰、样本量足够、交易或决策成本纳入。若数据存在结构突变、发布修订或选择偏差，样本外表现会漂移；应使用滚动窗口、多折时间序列验证与概率校准图，并记录基准与失败案例 [2][4]。 [4][5]

上述表达只在定义一致、单位一致、样本覆盖目标对象的条件下成立。如果统计范围改变、基期调整或制度约束变化，直接比较两个结果会把口径差异误读成行为变化。条件不满足时，应把确定结论降级为条件判断，写明“在何口径、何时期、何对象上成立”，并补充对照或稳健性检查；超出登记来源覆盖范围的推演只作为待检验假设。

还需要注意，政策或市场变化往往同时影响多个变量：若把同期发生的其他冲击误当作本文机制的结果，估计就会偏大；若只挑选支持结论的样本或时期，结论则可能无法复现。稳健做法是同时报告基准情形、替代设定与失败条件，并让读者能够沿着来源、定义、数据与计算步骤逐项复核，而不是只记住一个看似精确的结论。

## 例子与计算

沿用同一组教学假设：基准 100、较低 88、较高 112、压力 78，单位为指数点。先确认这组数字与图 1、图 2、图 3 的标注一致，再逐项复算：较高情景相对基准的差值为 112 − 100 = 12 指数点，百分比变化为 (12 ÷ 100) × 100% ≈ 12.0%；压力情景相对基准的差值为 78 − 100 = -22 指数点，百分比变化约为 -22.0%。

| 情景 | 数值（指数点） | 相对基准的差值 | 相对基准的百分比 |
| --- | --- | --- | --- |
| 较低 | 88 | -12 | -12.0% |
| 基准 | 100 | 0 | 0.0% |
| 较高 | 112 | 12 | 12.0% |
| 压力 | 78 | -22 | -22.0% |

计算练习的重点不是背下四个结果，而是理解每一步为什么这样设：$B$ 是基准，$r$ 是相对变化，$R$ 是结果。改变其中一个条件时，要先说明改的是定义、样本还是制度环境，再判断数字变化是否仍可比较。

## 常见误解

常见误解是把“方向对”当作好预测，忽略幅度与概率；另一个误解是只看一次回测的均值而忽略尾部、机制切换与校准。概率预测应报告校准曲线、区间覆盖、评分规则与基线差异，并说明模型在什么条件下失效。 [1][5]

纠正误解的办法不是增加更多断言，而是把证据分层：来源原文直接支持什么、公式在什么假设下成立、教学算例演示了什么、作者推演了什么。围绕「适当评分规则」「概率校准」与「样本外评估」，任何一个环节被混在一起，都应先拆开再讨论；若来源只覆盖定义而没有覆盖当前数据，就补充新的可核查材料，而不是用更复杂的措辞掩盖证据缺口。

复核《预测评估：适当评分规则、基线与概率校准》时，建议把每一步写成可检查的问题：定义是否与登记来源一致？数字的单位、基期与分母是什么？机制链条中哪一环只是作者推演？如果换一个样本、时期或制度环境，结论是否仍成立？登记来源也可能更新或修订，引用时应保留访问日期与版本；对于超出五条来源覆盖范围的判断，应明确写成待检验假设，而不是用“研究表明”一笔带过。

## 关联

- 建议连读：RES-026（预测与机器学习）。

## 图解

下面三张图分别检查预测评估：适当评分规则、基线与概率校准的机制、对照与数值复核；图内数字为同一组教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-058-zh-1-title res-058-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-058-zh-1-title">预测评估：适当评分规则、基线与概率校准 图 1</title>
    <desc id="res-058-zh-1-desc">图 1：机制链示意（起点—机制—传导—结果）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</desc>
    <rect x="24" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.25"/><text x="67" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">起点</text><text x="67" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">88</text><line x1="110" y1="125" x2="146" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="146" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.42"/><text x="189" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">机制</text><text x="189" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><line x1="232" y1="125" x2="268" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="268" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.6"/><text x="311" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">传导</text><text x="311" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text><line x1="354" y1="125" x2="390" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="390" y="96" width="50" height="58" rx="8" fill="var(--border)" opacity="0.5"/><text x="415" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">结果</text><text x="415" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">78</text><text x="230" y="188" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">起点 88 → 机制 100 → 传导 112 → 结果 78</text>
  </svg>
  <figcaption>图 1：机制链示意（起点—机制—传导—结果）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-058-zh-2-title res-058-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-058-zh-2-title">预测评估：适当评分规则、基线与概率校准 图 2</title>
    <desc id="res-058-zh-2-desc">图 2：情景对照（较低、基准、较高与压力）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</desc>
    <text x="26" y="84" font-size="10" fill="var(--text)" font-family="inherit">情景一 88</text><rect x="150" y="72" width="171" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="325" y="86" font-size="10" fill="var(--muted)" font-family="inherit">88 指数点</text><text x="26" y="128" font-size="10" fill="var(--text)" font-family="inherit">基准 100</text><rect x="150" y="116" width="195" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="349" y="130" font-size="10" fill="var(--muted)" font-family="inherit">100 指数点</text><text x="26" y="172" font-size="10" fill="var(--text)" font-family="inherit">情景二 112</text><rect x="150" y="160" width="218" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="372" y="174" font-size="10" fill="var(--muted)" font-family="inherit">112 指数点</text><text x="26" y="216" font-size="10" fill="var(--text)" font-family="inherit">压力 78</text><rect x="150" y="204" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="306" y="218" font-size="10" fill="var(--muted)" font-family="inherit">78 指数点</text><text x="230" y="264" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：情景对照（较低、基准、较高与压力）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-058-zh-3-title res-058-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-058-zh-3-title">预测评估：适当评分规则、基线与概率校准 图 3</title>
    <desc id="res-058-zh-3-desc">图 3：教学算例的数值复核（四个情景）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</desc>
    <line x1="36" y1="220" x2="424" y2="220" stroke="var(--border)" stroke-width="1"/><rect x="60" y="113" width="50" height="107" rx="4" fill="var(--accent)" opacity="0.72"/><text x="85" y="105" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">88</text><text x="85" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">情景一 88</text><rect x="152" y="98" width="50" height="122" rx="4" fill="var(--accent)" opacity="0.72"/><text x="177" y="90" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="177" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100</text><rect x="244" y="84" width="50" height="136" rx="4" fill="var(--accent)" opacity="0.72"/><text x="269" y="76" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text><text x="269" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">情景二 112</text><rect x="336" y="125" width="50" height="95" rx="4" fill="var(--accent)" opacity="0.72"/><text x="361" y="117" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">78</text><text x="361" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">压力 78</text><text x="230" y="268" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">复核顺序：定义 → 单位 → 情景 → 来源</text>
  </svg>
  <figcaption>图 3：教学算例的数值复核（四个情景）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

## 练习

1. **概念辨析。** 用两句话分别界定「适当评分规则」与「概率校准」，并说明为什么文中还要引入「样本外评估」作为边界条件。
2. **机制链条。** 按“条件—机制—结果—边界”四步，写出「适当评分规则」经「概率校准」传导到「样本外评估」的链条，并补充一个可能让链条中断的反证条件。
3. **数值复算（较高情景）。** 本文教学算例给出基准 100、较低 88、较高 112、压力 78（单位：指数点）。计算较高情景相对基准的差值与百分比变化（保留一位小数），并说明能否称为“实测增长”。
4. **数值复算（压力情景）。** 计算压力情景 78 与较低情景 88 的差值与倍数（保留两位小数），再计算压力情景相对基准的百分比变化（保留一位小数）。
5. **来源职责。** 来源[1]《Introductory Statistics 2e》在本文中承担什么功能？能否仅凭它直接证明所有因果或历史判断？
6. **图表核对。** 对照图 2 与图 3 中的 88、100、112、78，说明这些数字的证据类型，并说明如何纠正“压力情景是预测值”的说法。
7. **口径清单。** 要复核本文任一关键数字，至少应记录哪四项口径信息？再写出文中已明确的一项证据限制。
8. **替代解释。** 围绕「概率校准」，列出两个可能让表面关系消失或反转的替代解释，并为每个解释写一条可检验含义。
9. **关联对读。** 把本文与相关文章（RES-026）对读时，如果一篇按名义值讨论、另一篇按实际值讨论，比较前必须做哪一步换算？为什么不能直接比较？
10. **迁移边界。** 把本文关于「样本外评估」的结论迁移到另一个制度环境前，至少应核对哪三项条件？把原结论改写为一条带条件的待检验假设。
11. **复核流程。** 为本文设计一个从原始材料到图表的最小复核流程（至少四步），并指出哪一步最容易把教学算例误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 「适当评分规则」确定对象与口径，「概率校准」连接条件与结果，「样本外评估」限定适用边界；三者不可互换（4 分）。常见错误：把前两者当同义词。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
2. **参考答案：** 条件变化 → 通过「概率校准」改变激励、价格或信息 → 出现方向性结果 → 由「样本外评估」限定范围；反证条件需具体指出哪一环可能失效（5 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
3. **参考答案：** 差值 112 − 100 = 12 指数点；百分比 (12 ÷ 100) × 100% ≈ 12.0%。这是教学假设，不是实测增长（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
4. **参考答案：** 差值 78 − 88 = -10 指数点；倍数 78 ÷ 88 ≈ 0.89；相对基准 (78 − 100) ÷ 100 × 100% ≈ -22.0%（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
5. **参考答案：** 来源[1]用于核对定义、统计口径或制度背景，不能单独证明所有因果或历史判断；需要原始数据、反事实与交叉来源（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
6. **参考答案：** 图 2、图 3 的数字属于同一组教学假设（单位：指数点），不是官方统计或预测；应改写为“压力情景下的教学假设”，注明单位与基准（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
7. **参考答案：** 四项口径：单位（指数点）、分母或基期（100）、时间范围与频率、覆盖对象；文中明确限制为教学假设（5 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
8. **参考答案：** 替代解释可以是口径变化或样本选择/反向因果；每个解释配一条可检验含义，例如统一口径后差异缩小、换用外生冲击后结果不稳定（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
9. **参考答案：** 必须把名义值按同一价格指数折算为实际值或统一基期，并写明指数与基期；直接比较会把价格变动误读为数量差异（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
10. **参考答案：** 核对信息可得性、激励约束可比性与规则执行/制度环境三项条件，并改写为“在……条件下，可能……”的待检验假设（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
11. **参考答案：** 最小流程：来源与主张 → 定义/单位/分母 → 重算四个情景 → 对照图注与来源表 → 记录版本；图注与正文标注环节最易出错（5 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Introductory Statistics 2e（OpenStax, Rice University） | 用于核对「适当评分规则」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [2] Gross Domestic Product (GDP)（FRED） | 用于核对「概率校准」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [3] Unemployment Rate (UNRATE)（FRED） | 用于核对「样本外评估」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [4] S&P 500 (SP500)（FRED） | 用于核对「适当评分规则」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [5] NBER Working Papers and History（NBER） | 用于核对「概率校准」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |

以上来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-ECO-029-02"></div>

## 来源

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction>（访问日期：2026-12-22）
2. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP>（访问日期：2026-12-22）
3. Federal Reserve Bank of St. Louis. *Unemployment Rate (UNRATE)*. FRED. <https://fred.stlouisfed.org/series/UNRATE>（访问日期：2026-12-22）
4. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500>（访问日期：2026-12-22）
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/>（访问日期：2026-12-22）
