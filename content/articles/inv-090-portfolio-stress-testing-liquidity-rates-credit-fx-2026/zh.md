---
lang: zh-CN
title: "组合压力测试：流动性、利率、信用与汇率联动"
slug: portfolio-stress-testing-liquidity-rates-credit-fx-2026
summary: "常规波动率模型容易低估危机中的相关性上升和流动性枯竭。"
---

## 定义

常规波动率模型容易低估危机中的相关性上升和流动性枯竭。本文说明如何设计联合压力情景，让利率、信用利差、汇率、商品和赎回同时作用，并检查保证金与抵押品约束。

本文重点考察「组合压力测试」「流动性冲击」与「风险联动」展开之间的相互牵动。压力测试不是预测单一坏天气，而是设定一组逻辑一致的最坏情景：利率曲线移动、信用利差扩大、汇率贬值、波动率上升和交易量下降同时发生，检验组合损失与资本充足。 [1][2]

## 直觉

把利率上升、信用利差走阔、汇率贬值分开做压力测试，往往会低估真实损失，因为这些冲击常常一起发生。国内利率上升吸引资本、推高本币，却打压出口和商品价格；反过来，外债占比高的企业在汇率贬值时保证金追缴、流动性收紧，被迫抛售资产。组合承受力要看联合冲击和流动性，而不只是单因子敏感度。

## 正式表达

把本文关系写成条件函数可记为：组合损失 = F（利率与信用冲击，汇率与商品联动，流动性与赎回；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 单因子压力/基准/联合压力/保证金追缴（82/70/100/48 组合韧性指数点）只用于演示这一关系，不是实测数据。

## 适用条件

压力情景的严重程度与发生概率没有唯一答案；历史事件不能涵盖新风险，模型参数和相关性在制度变化时失效，需要专家判断与反向压力测试补充。

流动性维度包括资产折价、赎回速度、保证金追加和抵押品折扣变化；杠杆头寸在压力中可能被迫平仓，使损失非线性放大，单纯加总静态头寸会低估风险。 [2][3]

## 例子与计算

常规波动率模型常低估危机中的相关性上升。若只做单一利率冲击，组合韧性指数为 82；基准为 70；当利率上行、信用利差扩大、汇率贬值与赎回同时发生、但流动性缓冲充足时，联合压力测试指数为 100；若保证金追缴迫使在低点出售资产，指数降到 48。压力测试要设定逻辑一致的情景，并检查抵押品与保证金约束。

| 情景 | 数值（组合韧性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 单因子压力 | 82 | +12 | 17.1% |
| 基准 | 70 | 0 | 0.0% |
| 联合压力 | 100 | +30 | 42.9% |
| 保证金追缴 | 48 | -22 | -31.4% |

以基准（70 组合韧性指数点）为参照，联合压力为 100，差值为 100 − 70 = +30（组合韧性指数点），相对变化为 (+30 ÷ 70) × 100% = 42.9%；保证金追缴为 48，相对基准差值为 48 − 70 = -22（组合韧性指数点），相对变化为 (-22 ÷ 70) × 100% = -31.4%。组合压力测试要把利率、信用、汇率、商品和流动性放在同一联合情景中，并用保证金与赎回约束检验真实可承受损失；单因子冲击不足以代表危机。

《组合压力测试：流动性、利率、信用与汇率联动》表中的数值和百分比是在组合韧性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

只做单一资产跌幅测试而忽略 funding 和抵押品联动，或把压力测试通过当作危机安全证明。

测试结果要转化为仓位上限、对冲比例、现金缓冲和应急预案，并定期复盘假设；监管压力测试提供参照，但组合自己的负债、币种和持有人行为才是校准重点。 [4][5]

## 关联

- 先修：INV-001（写一份投资目标与约束）；关联阅读：INV-020（对冲的目的与代价）、INV-032（对冲与压力：保护的成本）。

## 图解

下面三幅图依次给出《组合压力测试：流动性、利率、信用与汇率联动》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组组合韧性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="inv-090-zh-1-title inv-090-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-090-zh-1-title">组合压力测试：流动性、利率、信用与汇率联动 图 1</title>
    <desc id="inv-090-zh-1-desc">图 1 展示《组合压力测试：流动性、利率、信用与汇率联动》的机制链：利率与信用冲击、汇率与商品联动、流动性与赎回、组合损失；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">利率与信用冲击</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">汇率与商品联动</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">流动性与赎回</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">组合损失</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">利率与信用冲击 → 汇率与商品联动 → 流动性与赎回 → 组合损失</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「利率与信用冲击」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-090-zh-2-title inv-090-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-090-zh-2-title">组合压力测试：流动性、利率、信用与汇率联动 图 2</title>
    <desc id="inv-090-zh-2-desc">图 2 为《组合压力测试：流动性、利率、信用与汇率联动》教学算例的情景对照：单因子压力 82、基准 70、联合压力 100、保证金追缴 48，单位 组合韧性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">单因子压力</text>
    <rect x="180" y="68" width="139" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="325" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">82</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="119" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="305" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">70</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">联合压力</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">保证金追缴</text>
    <rect x="180" y="200" width="82" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="268" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（82 / 70 / 100 / 48）。单位：组合韧性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-090-zh-3-title inv-090-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-090-zh-3-title">组合压力测试：流动性、利率、信用与汇率联动 图 3</title>
    <desc id="inv-090-zh-3-desc">图 3 复核《组合压力测试：流动性、利率、信用与汇率联动》教学算例的四个情景数值：单因子压力 82、基准 70、联合压力 100、保证金追缴 48，基准 70，单位 组合韧性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="102" width="56" height="118" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="95" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">82</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">单因子压力</text>
    <rect x="145" y="129" width="56" height="91" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="122" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">70</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">联合压力</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">保证金追缴</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 70；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 70）。单位：组合韧性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「利率与信用冲击」到「组合损失」的关系写成条件链。若只看到「利率与信用冲击」改善就断言「组合损失」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「单因子压力」与「联合压力」两种情景：汇率与商品联动和流动性与赎回分别如何变化，进而把组合损失推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（联合压力）。** 本文算例给出单因子压力 82、基准 70、联合压力 100、保证金追缴 48（单位：组合韧性指数点）。计算联合压力相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（保证金追缴）。** 计算保证金追缴 48 与单因子压力 82 的差值和倍数（倍数保留两位小数），再计算保证金追缴相对基准 70 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是Board of Governors of the Federal Reserve System的《2026 Stress Test Scenarios》。它能为本文关于「利率与信用冲击」或「汇率与商品联动」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 82、70、100、48（单因子压力、基准、联合压力、保证金追缴；单位：组合韧性指数点）。这些数字属于什么证据类型？如果一份报告写“保证金追缴情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“组合压力测试要把利率、信用、汇率、商品和流动性放在同一联合情景中，并用保证金与赎回约束检验真实可承受损失；单因子冲击不足以代表危机。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 INV-020《对冲的目的与代价》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「汇率与商品联动→流动性与赎回」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「组合损失」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“组合压力测试要把利率、信用、汇率、商品和流动性放在同一联合情景中，并用保证金与赎回约束检验真实可承受损失；单因子冲击不足以代表危机。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景保证金追缴（48 组合韧性指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「利率与信用冲击」→「汇率与商品联动」→「流动性与赎回」→「组合损失」；若「汇率与商品联动」或「流动性与赎回」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「单因子压力」情景下，汇率与商品联动与流动性与赎回的组合使组合损失为 82（组合韧性指数点）；在「联合压力」情景下二者改善，组合损失升至 100。若汇率与商品联动被外部制度或价格因素抵消，或流动性与赎回无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 100 − 70 = +30（组合韧性指数点）；相对变化 (+30 ÷ 70) × 100% = 42.9%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 82 = -34（组合韧性指数点）；倍数 48 ÷ 82 ≈ 0.59；相对基准 (48 − 70) ÷ 70 × 100% = -31.4%。四个情景中最低的是保证金追缴（48），最高的是联合压力（100）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「利率与信用冲击」「汇率与商品联动」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「流动性与赎回」到「组合损失」的因果链，教学算例 70 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 70 与偏离，不是官方统计或预测。应改为“按组合韧性指数点口径构造的教学情景：保证金追缴取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（组合损失）；②单位（组合韧性指数点）与基准情景（基准，基准值 70）；③四个情景标签及取值（单因子压力、基准、联合压力、保证金追缴）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「利率与信用冲击」之外的外部冲击同时改变了「汇率与商品联动」与「组合损失」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「流动性与赎回」的度量失真。可检验含义：控制外部冲击或更换数据口径后，组合损失的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「汇率与商品联动」和「流动性与赎回」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的组合韧性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「汇率与商品联动」的运作方式是否相同；②「流动性与赎回」的约束、成本或制度条件是否可比；③组合韧性指数点等统计口径与基准（70）是否一致。条件假设示例：若上述三项条件成立，则“组合压力测试要把利率、信用、汇率、商品和流动性放在同一联合情景中，并用保证金与赎回约束检验真实可承受损失；单因子冲击不足以代表危机。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（组合韧性指数点）、基准（基准，基准值 70）与四个情景标签；③独立复算差值和百分比（如 100 − 70 = +30，42.9%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] 2026 Stress Test Scenarios（Board of Governors of the Federal Reserve System） | 核对「利率与信用冲击」与「汇率与商品联动」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Beginners' Guide to Asset Allocation, Diversification, and Rebalancing（U.S. Securities and Exchange Commission） | 核对「汇率与商品联动」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Asset Allocation and Diversification（FINRA） | 核对「流动性与赎回」到「组合损失」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] BIS statistics（BIS） | 提供「组合损失」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] World Economic Outlook (WEO) Database: Assumptions and Data Conventions（International Monetary Fund） | 补充「利率与信用冲击」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《组合压力测试：流动性、利率、信用与汇率联动》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-INV-032-01"></div>

## 来源

1. Board of Governors of the Federal Reserve System. *2026 Stress Test Scenarios*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm>（访问日期：2026-12-22）
2. U.S. Securities and Exchange Commission. *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*. U.S. Securities and Exchange Commission. <https://www.sec.gov/investor/pubs/assetallocation.htm>（访问日期：2026-12-22）
3. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification>（访问日期：2026-12-22）
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-12-22）
5. International Monetary Fund. *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*. International Monetary Fund. <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions>（访问日期：2026-12-22）
