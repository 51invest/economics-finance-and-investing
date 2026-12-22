---
lang: zh-CN
title: "巴塞尔资本监管：风险加权资产、杠杆率与顺周期性"
slug: basel-capital-risk-weights-2026
summary: "解释资本充足率、风险加权资产、杠杆率与逆周期缓冲的关系，并分析内部模型、监管套利与顺周期风险。"
---

## 定义

巴塞尔协议以三层资本（核心一级、其他一级与二级）和风险加权资产（RWA）为基础，要求银行按风险调整后的资产持有最低资本，并叠加资本留存缓冲、逆周期缓冲与系统重要性附加资本。其目标是让股东先吸收损失，降低纳税人与储户承担的风险 [1][2]。

风险权重随资产类别与评级而不同：主权、按揭、公司贷款与交易账簿权重各异。内部评级法允许大银行用模型估计违约概率与损失率，可能更精细，也带来模型风险、参数顺周期与风险权重差异；因此监管同时引入杠杆率（一级资本/总敞口）作为不依赖风险权重的底线 [3][5]。 [1][2]

## 直觉

把资本监管想成楼房消防标准：风险加权资本像按房间用途定制的灭火器数量，精确但依赖设计图；杠杆率像不论用途都必须有的消防通道，粗糙却难被绕过。两套工具并用，才能防止“图纸美化”。 [2][3]

## 正式表达

资本充足率可写成 $\text{CAR} = E / RWA$，其中 $E$ 为合格资本，$RWA$ 为风险加权资产；杠杆率写成 $LR = E_{T1} / Exposure$。以本文教学算例，基准 100、较低 80、较高 120、压力 68：若风险权重下调使 RWA 从 100 降到 80，而资本不变，CAR 会机械上升 25.0%；这演示的是分母效应，不是银行实际改善 [1][4]。 [3][4]

把本文的核心关系写成条件式：$R = B(1+r)$。其中 $B$ 是基准状态，$r$ 是相对变化，$R$ 是变化后的结果；在本文的教学算例中，较低情景为 80，基准为 100，较高情景为 120，压力情景为 68，单位均为指数点。这些数字只用于演示如何代入、比较和复算，不代表实测数据。

## 适用条件

适用条件包括：资本定义清晰、风险权重可比、表外项目与衍生品敞口充分计入、监管者有独立处置权。顺周期性来自信用周期与风险权重同向变化：景气时 RWA 下降、资本显得充足，衰退时 RWA 上升、资本被迫收缩信贷；逆周期缓冲与压力测试用于对冲这种放大 [2][5]。 [4][5]

上述表达只在定义一致、单位一致、样本覆盖目标对象的条件下成立。如果统计范围改变、基期调整或制度约束变化，直接比较两个结果会把口径差异误读成行为变化。条件不满足时，应把确定结论降级为条件判断，写明“在何口径、何时期、何对象上成立”，并补充对照或稳健性检查；超出登记来源覆盖范围的推演只作为待检验假设。

还需要注意，政策或市场变化往往同时影响多个变量：若把同期发生的其他冲击误当作本文机制的结果，估计就会偏大；若只挑选支持结论的样本或时期，结论则可能无法复现。稳健做法是同时报告基准情形、替代设定与失败条件，并让读者能够沿着来源、定义、数据与计算步骤逐项复核，而不是只记住一个看似精确的结论。

## 例子与计算

沿用同一组教学假设：基准 100、较低 80、较高 120、压力 68，单位为指数点。先确认这组数字与图 1、图 2、图 3 的标注一致，再逐项复算：较高情景相对基准的差值为 120 − 100 = 20 指数点，百分比变化为 (20 ÷ 100) × 100% ≈ 20.0%；压力情景相对基准的差值为 68 − 100 = -32 指数点，百分比变化约为 -32.0%。

| 情景 | 数值（指数点） | 相对基准的差值 | 相对基准的百分比 |
| --- | --- | --- | --- |
| 较低 | 80 | -20 | -20.0% |
| 基准 | 100 | 0 | 0.0% |
| 较高 | 120 | 20 | 20.0% |
| 压力 | 68 | -32 | -32.0% |

计算练习的重点不是背下四个结果，而是理解每一步为什么这样设：$B$ 是基准，$r$ 是相对变化，$R$ 是结果。改变其中一个条件时，要先说明改的是定义、样本还是制度环境，再判断数字变化是否仍可比较。

## 常见误解

常见误解是把资本充足率提高等同于“银行钱变少不能放贷”，或把内部模型当成精确物理测量。资本是融资结构与风险缓冲，不是现金储备；风险权重可能被监管套利、模型低估或资产证券化转移，因此需要杠杆率、流动性指标与并表监管配合。 [1][5]

纠正误解的办法不是增加更多断言，而是把证据分层：来源原文直接支持什么、公式在什么假设下成立、教学算例演示了什么、作者推演了什么。围绕「风险加权资产」「资本充足率」与「顺周期性」，任何一个环节被混在一起，都应先拆开再讨论；若来源只覆盖定义而没有覆盖当前数据，就补充新的可核查材料，而不是用更复杂的措辞掩盖证据缺口。

复核《巴塞尔资本监管：风险加权资产、杠杆率与顺周期性》时，建议把每一步写成可检查的问题：定义是否与登记来源一致？数字的单位、基期与分母是什么？机制链条中哪一环只是作者推演？如果换一个样本、时期或制度环境，结论是否仍成立？登记来源也可能更新或修订，引用时应保留访问日期与版本；对于超出五条来源覆盖范围的判断，应明确写成待检验假设，而不是用“研究表明”一笔带过。

## 关联

- 建议连读：FIN-030（金融稳定）。

## 图解

下面三张图分别检查巴塞尔资本监管：风险加权资产、杠杆率与顺周期性的机制、对照与数值复核；图内数字为同一组教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="fin-069-zh-1-title fin-069-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-069-zh-1-title">巴塞尔资本监管：风险加权资产、杠杆率与顺周期性 图 1</title>
    <desc id="fin-069-zh-1-desc">图 1：机制链示意（起点—机制—传导—结果）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</desc>
    <rect x="24" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.25"/><text x="67" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">起点</text><text x="67" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">80</text><line x1="110" y1="125" x2="146" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="146" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.42"/><text x="189" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">机制</text><text x="189" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><line x1="232" y1="125" x2="268" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="268" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.6"/><text x="311" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">传导</text><text x="311" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">120</text><line x1="354" y1="125" x2="390" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="390" y="96" width="50" height="58" rx="8" fill="var(--border)" opacity="0.5"/><text x="415" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">结果</text><text x="415" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text><text x="230" y="188" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">起点 80 → 机制 100 → 传导 120 → 结果 68</text>
  </svg>
  <figcaption>图 1：机制链示意（起点—机制—传导—结果）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-069-zh-2-title fin-069-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-069-zh-2-title">巴塞尔资本监管：风险加权资产、杠杆率与顺周期性 图 2</title>
    <desc id="fin-069-zh-2-desc">图 2：情景对照（较低、基准、较高与压力）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</desc>
    <text x="26" y="84" font-size="10" fill="var(--text)" font-family="inherit">情景一 80</text><rect x="150" y="72" width="145" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="299" y="86" font-size="10" fill="var(--muted)" font-family="inherit">80 指数点</text><text x="26" y="128" font-size="10" fill="var(--text)" font-family="inherit">基准 100</text><rect x="150" y="116" width="182" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="336" y="130" font-size="10" fill="var(--muted)" font-family="inherit">100 指数点</text><text x="26" y="172" font-size="10" fill="var(--text)" font-family="inherit">情景二 120</text><rect x="150" y="160" width="218" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="372" y="174" font-size="10" fill="var(--muted)" font-family="inherit">120 指数点</text><text x="26" y="216" font-size="10" fill="var(--text)" font-family="inherit">压力 68</text><rect x="150" y="204" width="124" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="278" y="218" font-size="10" fill="var(--muted)" font-family="inherit">68 指数点</text><text x="230" y="264" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：情景对照（较低、基准、较高与压力）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-069-zh-3-title fin-069-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-069-zh-3-title">巴塞尔资本监管：风险加权资产、杠杆率与顺周期性 图 3</title>
    <desc id="fin-069-zh-3-desc">图 3：教学算例的数值复核（四个情景）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</desc>
    <line x1="36" y1="220" x2="424" y2="220" stroke="var(--border)" stroke-width="1"/><rect x="60" y="129" width="50" height="91" rx="4" fill="var(--accent)" opacity="0.72"/><text x="85" y="121" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">80</text><text x="85" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">情景一 80</text><rect x="152" y="106" width="50" height="114" rx="4" fill="var(--accent)" opacity="0.72"/><text x="177" y="98" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="177" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100</text><rect x="244" y="84" width="50" height="136" rx="4" fill="var(--accent)" opacity="0.72"/><text x="269" y="76" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">120</text><text x="269" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">情景二 120</text><rect x="336" y="143" width="50" height="77" rx="4" fill="var(--accent)" opacity="0.72"/><text x="361" y="135" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text><text x="361" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">压力 68</text><text x="230" y="268" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">复核顺序：定义 → 单位 → 情景 → 来源</text>
  </svg>
  <figcaption>图 3：教学算例的数值复核（四个情景）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

## 练习

1. **概念辨析。** 用两句话分别界定「风险加权资产」与「资本充足率」，并说明为什么文中还要引入「顺周期性」作为边界条件。
2. **机制链条。** 按“条件—机制—结果—边界”四步，写出「风险加权资产」经「资本充足率」传导到「顺周期性」的链条，并补充一个可能让链条中断的反证条件。
3. **数值复算（较高情景）。** 本文教学算例给出基准 100、较低 80、较高 120、压力 68（单位：指数点）。计算较高情景相对基准的差值与百分比变化（保留一位小数），并说明能否称为“实测增长”。
4. **数值复算（压力情景）。** 计算压力情景 68 与较低情景 80 的差值与倍数（保留两位小数），再计算压力情景相对基准的百分比变化（保留一位小数）。
5. **来源职责。** 来源[1]《BIS statistics》在本文中承担什么功能？能否仅凭它直接证明所有因果或历史判断？
6. **图表核对。** 对照图 2 与图 3 中的 80、100、120、68，说明这些数字的证据类型，并说明如何纠正“压力情景是预测值”的说法。
7. **口径清单。** 要复核本文任一关键数字，至少应记录哪四项口径信息？再写出文中已明确的一项证据限制。
8. **替代解释。** 围绕「资本充足率」，列出两个可能让表面关系消失或反转的替代解释，并为每个解释写一条可检验含义。
9. **关联对读。** 把本文与相关文章（FIN-030）对读时，如果一篇按名义值讨论、另一篇按实际值讨论，比较前必须做哪一步换算？为什么不能直接比较？
10. **迁移边界。** 把本文关于「顺周期性」的结论迁移到另一个制度环境前，至少应核对哪三项条件？把原结论改写为一条带条件的待检验假设。
11. **复核流程。** 为本文设计一个从原始材料到图表的最小复核流程（至少四步），并指出哪一步最容易把教学算例误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 「风险加权资产」确定对象与口径，「资本充足率」连接条件与结果，「顺周期性」限定适用边界；三者不可互换（4 分）。常见错误：把前两者当同义词。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
2. **参考答案：** 条件变化 → 通过「资本充足率」改变激励、价格或信息 → 出现方向性结果 → 由「顺周期性」限定范围；反证条件需具体指出哪一环可能失效（5 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
3. **参考答案：** 差值 120 − 100 = 20 指数点；百分比 (20 ÷ 100) × 100% ≈ 20.0%。这是教学假设，不是实测增长（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
4. **参考答案：** 差值 68 − 80 = -12 指数点；倍数 68 ÷ 80 ≈ 0.85；相对基准 (68 − 100) ÷ 100 × 100% ≈ -32.0%（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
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
| [1] BIS statistics（BIS） | 用于核对「风险加权资产」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [2] About the BIS: history（BIS） | 用于核对「资本充足率」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [3] Principles of Finance（OpenStax, Rice University） | 用于核对「顺周期性」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [4] The Global Financial Crisis（Federal Reserve History） | 用于核对「风险加权资产」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [5] European Central Bank（ECB） | 用于核对「资本充足率」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |

以上来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-ECO-001-02"></div>

## 来源

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-12-22）
2. Bank for International Settlements. *About the BIS: history*. BIS. <https://www.bis.org/about/history.htm>（访问日期：2026-12-22）
3. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters>（访问日期：2026-12-22）
4. Federal Reserve History. *The Global Financial Crisis*. Federal Reserve History. <https://www.federalreservehistory.org/essays/global-financial-crisis>（访问日期：2026-12-22）
5. European Central Bank. *European Central Bank*. ECB. <https://www.ecb.europa.eu/home/html/index.en.html>（访问日期：2026-12-22）
