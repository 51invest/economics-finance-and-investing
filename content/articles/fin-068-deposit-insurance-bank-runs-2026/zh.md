---
lang: zh-CN
title: "存款保险、挤兑与最后贷款人：协调失败、道德风险与处置"
slug: deposit-insurance-bank-runs-2026
summary: "用协调博弈解释银行挤兑，比较存款保险、最后贷款人与资本监管的作用、代价和制度边界。"
---

## 定义

银行把短期存款负债与长期、非流动贷款资产相匹配，这种期限转换提高了资金配置效率，也制造了挤兑可能：若足够多存款人同时提款，即使资产长期稳健，银行也会因流动性不足而被迫贱卖资产。挤兑是典型的协调失败，而非单纯的基本面崩溃 [1][2]。

存款保险通过承诺小额存款人在银行倒闭时获得赔付，降低普通储户挤兑的激励；最后贷款人则在银行仍有偿付能力但缺流动性时提供抵押贷款，防止火售与传染。二者针对不同失灵：前者解决储户协调问题，后者解决市场流动性失灵 [2][3][5]。 [1][2]

## 直觉

把银行想成一座共用蓄水池：大家同时打开水龙头，池子再满也会见底；存款保险像给每位普通住户一份取水保证，最后贷款人像在抽水机故障时临时接入备用管道。 [2][3]

## 正式表达

银行资产负债表可以写成：资产 $A$ = 存款 $D$ + 资本 $E$。当资产因挤兑被迫折价出售，损失先由 $E$ 吸收；若 $E$ 耗尽则存款人受损。以本文教学指数（基准 100、较低 72、较高 130、压力 58）只用于演示“资产折价如何侵蚀资本缓冲”，不代表任何真实银行数据 [1][3]。 [3][4]

把本文的核心关系写成条件式：$R = B(1+r)$。其中 $B$ 是基准状态，$r$ 是相对变化，$R$ 是变化后的结果；在本文的教学算例中，较低情景为 72，基准为 100，较高情景为 130，压力情景为 58，单位均为指数点。这些数字只用于演示如何代入、比较和复算，不代表实测数据。

## 适用条件

制度有效需要边界：保险限额与覆盖范围要清晰，保费与风险相挂钩以缓和道德风险；最后贷款人要区分流动性不足与资不抵债，要求合格抵押品并接受处置框架约束；监管资本、压力测试与早期纠正机制必须同步，否则“保储户”容易滑向“保股东与管理层” [4][5]。 [4][5]

上述表达只在定义一致、单位一致、样本覆盖目标对象的条件下成立。如果统计范围改变、基期调整或制度约束变化，直接比较两个结果会把口径差异误读成行为变化。条件不满足时，应把确定结论降级为条件判断，写明“在何口径、何时期、何对象上成立”，并补充对照或稳健性检查；超出登记来源覆盖范围的推演只作为待检验假设。

还需要注意，政策或市场变化往往同时影响多个变量：若把同期发生的其他冲击误当作本文机制的结果，估计就会偏大；若只挑选支持结论的样本或时期，结论则可能无法复现。稳健做法是同时报告基准情形、替代设定与失败条件，并让读者能够沿着来源、定义、数据与计算步骤逐项复核，而不是只记住一个看似精确的结论。

## 例子与计算

沿用同一组教学假设：基准 100、较低 72、较高 130、压力 58，单位为指数点。先确认这组数字与图 1、图 2、图 3 的标注一致，再逐项复算：较高情景相对基准的差值为 130 − 100 = 30 指数点，百分比变化为 (30 ÷ 100) × 100% ≈ 30.0%；压力情景相对基准的差值为 58 − 100 = -42 指数点，百分比变化约为 -42.0%。

| 情景 | 数值（指数点） | 相对基准的差值 | 相对基准的百分比 |
| --- | --- | --- | --- |
| 较低 | 72 | -28 | -28.0% |
| 基准 | 100 | 0 | 0.0% |
| 较高 | 130 | 30 | 30.0% |
| 压力 | 58 | -42 | -42.0% |

计算练习的重点不是背下四个结果，而是理解每一步为什么这样设：$B$ 是基准，$r$ 是相对变化，$R$ 是结果。改变其中一个条件时，要先说明改的是定义、样本还是制度环境，再判断数字变化是否仍可比较。

## 常见误解

常见误解是以为存款保险消除了所有挤兑风险，或以为最后贷款人可以无限兜底。未保险存款、批发融资、非银机构与跨境银行仍可能挤兑；真正的制度设计要在防止恐慌、约束道德风险与让失败机构有序退出之间取得平衡。 [1][5]

纠正误解的办法不是增加更多断言，而是把证据分层：来源原文直接支持什么、公式在什么假设下成立、教学算例演示了什么、作者推演了什么。围绕「银行挤兑」「存款保险」与「最后贷款人」，任何一个环节被混在一起，都应先拆开再讨论；若来源只覆盖定义而没有覆盖当前数据，就补充新的可核查材料，而不是用更复杂的措辞掩盖证据缺口。

复核《存款保险、挤兑与最后贷款人：协调失败、道德风险与处置》时，建议把每一步写成可检查的问题：定义是否与登记来源一致？数字的单位、基期与分母是什么？机制链条中哪一环只是作者推演？如果换一个样本、时期或制度环境，结论是否仍成立？登记来源也可能更新或修订，引用时应保留访问日期与版本；对于超出五条来源覆盖范围的判断，应明确写成待检验假设，而不是用“研究表明”一笔带过。

## 关联

- 建议连读：FIN-030（金融稳定）。

## 图解

下面三张图分别检查存款保险、挤兑与最后贷款人：协调失败、道德风险与处置的机制、对照与数值复核；图内数字为同一组教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="fin-068-zh-1-title fin-068-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-068-zh-1-title">存款保险、挤兑与最后贷款人：协调失败、道德风险与处置 图 1</title>
    <desc id="fin-068-zh-1-desc">图 1：机制链示意（起点—机制—传导—结果）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</desc>
    <rect x="24" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.25"/><text x="67" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">起点</text><text x="67" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">72</text><line x1="110" y1="125" x2="146" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="146" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.42"/><text x="189" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">机制</text><text x="189" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><line x1="232" y1="125" x2="268" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="268" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.6"/><text x="311" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">传导</text><text x="311" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">130</text><line x1="354" y1="125" x2="390" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="390" y="96" width="50" height="58" rx="8" fill="var(--border)" opacity="0.5"/><text x="415" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">结果</text><text x="415" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">58</text><text x="230" y="188" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">起点 72 → 机制 100 → 传导 130 → 结果 58</text>
  </svg>
  <figcaption>图 1：机制链示意（起点—机制—传导—结果）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-068-zh-2-title fin-068-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-068-zh-2-title">存款保险、挤兑与最后贷款人：协调失败、道德风险与处置 图 2</title>
    <desc id="fin-068-zh-2-desc">图 2：情景对照（较低、基准、较高与压力）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</desc>
    <text x="26" y="84" font-size="10" fill="var(--text)" font-family="inherit">情景一 72</text><rect x="150" y="72" width="121" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="275" y="86" font-size="10" fill="var(--muted)" font-family="inherit">72 指数点</text><text x="26" y="128" font-size="10" fill="var(--text)" font-family="inherit">基准 100</text><rect x="150" y="116" width="168" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="322" y="130" font-size="10" fill="var(--muted)" font-family="inherit">100 指数点</text><text x="26" y="172" font-size="10" fill="var(--text)" font-family="inherit">情景二 130</text><rect x="150" y="160" width="218" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="372" y="174" font-size="10" fill="var(--muted)" font-family="inherit">130 指数点</text><text x="26" y="216" font-size="10" fill="var(--text)" font-family="inherit">压力 58</text><rect x="150" y="204" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="251" y="218" font-size="10" fill="var(--muted)" font-family="inherit">58 指数点</text><text x="230" y="264" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：情景对照（较低、基准、较高与压力）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-068-zh-3-title fin-068-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-068-zh-3-title">存款保险、挤兑与最后贷款人：协调失败、道德风险与处置 图 3</title>
    <desc id="fin-068-zh-3-desc">图 3：教学算例的数值复核（四个情景）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</desc>
    <line x1="36" y1="220" x2="424" y2="220" stroke="var(--border)" stroke-width="1"/><rect x="60" y="144" width="50" height="76" rx="4" fill="var(--accent)" opacity="0.72"/><text x="85" y="136" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">72</text><text x="85" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">情景一 72</text><rect x="152" y="115" width="50" height="105" rx="4" fill="var(--accent)" opacity="0.72"/><text x="177" y="107" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="177" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100</text><rect x="244" y="84" width="50" height="136" rx="4" fill="var(--accent)" opacity="0.72"/><text x="269" y="76" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">130</text><text x="269" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">情景二 130</text><rect x="336" y="159" width="50" height="61" rx="4" fill="var(--accent)" opacity="0.72"/><text x="361" y="151" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">58</text><text x="361" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">压力 58</text><text x="230" y="268" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">复核顺序：定义 → 单位 → 情景 → 来源</text>
  </svg>
  <figcaption>图 3：教学算例的数值复核（四个情景）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

## 练习

1. **概念辨析。** 用两句话分别界定「银行挤兑」与「存款保险」，并说明为什么文中还要引入「最后贷款人」作为边界条件。
2. **机制链条。** 按“条件—机制—结果—边界”四步，写出「银行挤兑」经「存款保险」传导到「最后贷款人」的链条，并补充一个可能让链条中断的反证条件。
3. **数值复算（较高情景）。** 本文教学算例给出基准 100、较低 72、较高 130、压力 58（单位：指数点）。计算较高情景相对基准的差值与百分比变化（保留一位小数），并说明能否称为“实测增长”。
4. **数值复算（压力情景）。** 计算压力情景 58 与较低情景 72 的差值与倍数（保留两位小数），再计算压力情景相对基准的百分比变化（保留一位小数）。
5. **来源职责。** 来源[1]《Principles of Finance》在本文中承担什么功能？能否仅凭它直接证明所有因果或历史判断？
6. **图表核对。** 对照图 2 与图 3 中的 72、100、130、58，说明这些数字的证据类型，并说明如何纠正“压力情景是预测值”的说法。
7. **口径清单。** 要复核本文任一关键数字，至少应记录哪四项口径信息？再写出文中已明确的一项证据限制。
8. **替代解释。** 围绕「存款保险」，列出两个可能让表面关系消失或反转的替代解释，并为每个解释写一条可检验含义。
9. **关联对读。** 把本文与相关文章（FIN-030）对读时，如果一篇按名义值讨论、另一篇按实际值讨论，比较前必须做哪一步换算？为什么不能直接比较？
10. **迁移边界。** 把本文关于「最后贷款人」的结论迁移到另一个制度环境前，至少应核对哪三项条件？把原结论改写为一条带条件的待检验假设。
11. **复核流程。** 为本文设计一个从原始材料到图表的最小复核流程（至少四步），并指出哪一步最容易把教学算例误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 「银行挤兑」确定对象与口径，「存款保险」连接条件与结果，「最后贷款人」限定适用边界；三者不可互换（4 分）。常见错误：把前两者当同义词。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
2. **参考答案：** 条件变化 → 通过「存款保险」改变激励、价格或信息 → 出现方向性结果 → 由「最后贷款人」限定范围；反证条件需具体指出哪一环可能失效（5 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
3. **参考答案：** 差值 130 − 100 = 30 指数点；百分比 (30 ÷ 100) × 100% ≈ 30.0%。这是教学假设，不是实测增长（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
4. **参考答案：** 差值 58 − 72 = -14 指数点；倍数 58 ÷ 72 ≈ 0.81；相对基准 (58 − 100) ÷ 100 × 100% ≈ -42.0%（4 分）。 **评分要点：** 要点完整、区分来源事实与教学假设。 **常见错误：** 把教学算例写成实测数据，或忽略口径与边界。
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
| [1] Principles of Finance（OpenStax, Rice University） | 用于核对「银行挤兑」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [2] Banking Panics of 1930–31（Federal Reserve History） | 用于核对「存款保险」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [3] FDIC: Historical Timeline（FDIC） | 用于核对「最后贷款人」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [4] History of the Federal Reserve System（Federal Reserve Board） | 用于核对「银行挤兑」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |
| [5] BIS statistics（BIS） | 用于核对「存款保险」相关的定义、统计口径或历史背景；不代表对全文所有结论的背书。 |

以上来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-ECO-051-02"></div>

## 来源

1. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters>（访问日期：2026-12-22）
2. Federal Reserve History. *Banking Panics of 1930–31*. Federal Reserve History. <https://www.federalreservehistory.org/essays/banking-panics-1930-31>（访问日期：2026-12-22）
3. Federal Deposit Insurance Corporation. *FDIC: Historical Timeline*. FDIC. <https://www.fdic.gov/about/history/>（访问日期：2026-12-22）
4. Board of Governors of the Federal Reserve System. *History of the Federal Reserve System*. Federal Reserve Board. <https://www.federalreserve.gov/aboutthefed/history.htm>（访问日期：2026-12-22）
5. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-12-22）
