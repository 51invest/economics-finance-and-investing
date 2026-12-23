---
lang: zh-CN
title: "退休提取与收益顺序风险：从积累到支出的转换"
slug: retirement-decumulation-sequence-returns-risk-2026
summary: "同样平均收益率下，退休初期遭遇下跌对资产寿命的伤害远大于后期下跌，因为提取会锁定损失。"
---

## 定义

同样平均收益率下，退休初期遭遇下跌对资产寿命的伤害远大于后期下跌，因为提取会锁定损失。本文解释支出率、安全提取规则、动态调整和年金化的权衡，并给出考虑通胀与费用的框架。

本文重点考察「退休提取」「收益顺序风险」与「支出率」展开之间的相互牵动。收益顺序风险来自固定实际提取与波动资产的组合：早期回撤后，剩余本金需要更高收益才能补回，但支出仍持续抽走资产，可能造成不可逆的耗竭。 [1][2]

## 直觉

退休提款最怕的不是平均回报低，而是刚退休那几年就遇到大跌。本金已经缩水，还要每年取出生活费和通胀调整，剩下的钱很难再回本，这就是收益顺序风险。初始支出率定得低一些、手头留几年现金缓冲，并在市场大跌时适度减少提款，都能明显降低老本提前耗尽的概率。

## 正式表达

把本文关系写成条件函数可记为：动态调整 = F（初始支出率，早期收益顺序，组合耗竭风险；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 低支出率/基准/缓冲+调整/早期大跌（82/70/96/52 退休收入持续性指数点）只用于演示这一关系，不是实测数据。

## 适用条件

分析依赖寿命、通胀、税费和费用假设；不同国家的养老金、医疗保障和年金市场差异大，不能把单一提取率当作通用答案。

固定支出率规则便于规划，却忽略寿命、费用、税费和收益变化；动态提取、护栏策略和现金缓冲可以在市场下跌时减少提取，但会牺牲部分生活水平并且需要纪律。 [2][3]

## 例子与计算

假设退休组合 100 万元、每年按实际值提取。低支出率 3% 时收入持续性指数为 82；基准提取 4% 为 70；保留现金缓冲并根据市场调整支出或部分年金化时达到 96；若退休前两年市场下跌 30% 仍按原计划提取，指数降到 52。同样的平均收益，早期亏损因持续提款而难以复利修复。

| 情景 | 数值（退休收入持续性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 低支出率 | 82 | +12 | 17.1% |
| 基准 | 70 | 0 | 0.0% |
| 缓冲+调整 | 96 | +26 | 37.1% |
| 早期大跌 | 52 | -18 | -25.7% |

以基准（70 退休收入持续性指数点）为参照，缓冲+调整为 96，差值为 96 − 70 = +26（退休收入持续性指数点），相对变化为 (+26 ÷ 70) × 100% = 37.1%；早期大跌为 52，相对基准差值为 52 − 70 = -18（退休收入持续性指数点），相对变化为 (-18 ÷ 70) × 100% = -25.7%。退休规划要把收益顺序、通胀、费用和提取规则放在同一现金流模型中；动态调整和年金化能降低耗竭概率，但要以可接受的生活水平波动为代价。

《退休提取与收益顺序风险：从积累到支出的转换》表中的数值和百分比是在退休收入持续性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

只看长期平均收益率而忽略退休初期的回撤，或把历史安全提取率当成未来保证。

年金和延迟领取可以提供长寿保险，降低极端长寿风险，但流动性差、信用和通胀是关键成本；退休规划要把社会保障、住房、医疗支出和遗产目标放在同一资产负债表。 [4][5]

## 关联

- 先修：INV-001（写一份投资目标与约束）；关联阅读：INV-024（家庭财富与退休投资规划）、INV-035（家庭资产负债表：人力资本、住房与养老）。

## 图解

下面三幅图依次给出《退休提取与收益顺序风险：从积累到支出的转换》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组退休收入持续性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="inv-088-zh-1-title inv-088-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-088-zh-1-title">退休提取与收益顺序风险：从积累到支出的转换 图 1</title>
    <desc id="inv-088-zh-1-desc">图 1 展示《退休提取与收益顺序风险：从积累到支出的转换》的机制链：初始支出率、早期收益顺序、组合耗竭风险、动态调整；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">初始支出率</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">早期收益顺序</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">组合耗竭风险</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">动态调整</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">初始支出率 → 早期收益顺序 → 组合耗竭风险 → 动态调整</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「初始支出率」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-088-zh-2-title inv-088-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-088-zh-2-title">退休提取与收益顺序风险：从积累到支出的转换 图 2</title>
    <desc id="inv-088-zh-2-desc">图 2 为《退休提取与收益顺序风险：从积累到支出的转换》教学算例的情景对照：低支出率 82、基准 70、缓冲+调整 96、早期大跌 52，单位 退休收入持续性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">低支出率</text>
    <rect x="180" y="68" width="145" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="331" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">82</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="124" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="310" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">70</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">缓冲+调整</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">早期大跌</text>
    <rect x="180" y="200" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="278" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">52</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（82 / 70 / 96 / 52）。单位：退休收入持续性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-088-zh-3-title inv-088-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-088-zh-3-title">退休提取与收益顺序风险：从积累到支出的转换 图 3</title>
    <desc id="inv-088-zh-3-desc">图 3 复核《退休提取与收益顺序风险：从积累到支出的转换》教学算例的四个情景数值：低支出率 82、基准 70、缓冲+调整 96、早期大跌 52，基准 70，单位 退休收入持续性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="98" width="56" height="122" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="91" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">82</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">低支出率</text>
    <rect x="145" y="131" width="56" height="89" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="124" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">70</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">缓冲+调整</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">52</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">早期大跌</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 70；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 70）。单位：退休收入持续性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「初始支出率」到「动态调整」的关系写成条件链。若只看到「初始支出率」改善就断言「动态调整」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「低支出率」与「缓冲+调整」两种情景：早期收益顺序和组合耗竭风险分别如何变化，进而把动态调整推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（缓冲+调整）。** 本文算例给出低支出率 82、基准 70、缓冲+调整 96、早期大跌 52（单位：退休收入持续性指数点）。计算缓冲+调整相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（早期大跌）。** 计算早期大跌 52 与低支出率 82 的差值和倍数（倍数保留两位小数），再计算早期大跌相对基准 70 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是U.S. Securities and Exchange Commission的《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》。它能为本文关于「初始支出率」或「早期收益顺序」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 82、70、96、52（低支出率、基准、缓冲+调整、早期大跌；单位：退休收入持续性指数点）。这些数字属于什么证据类型？如果一份报告写“早期大跌情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“退休规划要把收益顺序、通胀、费用和提取规则放在同一现金流模型中；动态调整和年金化能降低耗竭概率，但要以可接受的生活水平波动为代价。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 INV-024《家庭财富与退休投资规划》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「早期收益顺序→组合耗竭风险」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「动态调整」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“退休规划要把收益顺序、通胀、费用和提取规则放在同一现金流模型中；动态调整和年金化能降低耗竭概率，但要以可接受的生活水平波动为代价。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景早期大跌（52 退休收入持续性指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「初始支出率」→「早期收益顺序」→「组合耗竭风险」→「动态调整」；若「早期收益顺序」或「组合耗竭风险」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「低支出率」情景下，早期收益顺序与组合耗竭风险的组合使动态调整为 82（退休收入持续性指数点）；在「缓冲+调整」情景下二者改善，动态调整升至 96。若早期收益顺序被外部制度或价格因素抵消，或组合耗竭风险无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 70 = +26（退休收入持续性指数点）；相对变化 (+26 ÷ 70) × 100% = 37.1%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 52 − 82 = -30（退休收入持续性指数点）；倍数 52 ÷ 82 ≈ 0.63；相对基准 (52 − 70) ÷ 70 × 100% = -25.7%。四个情景中最低的是早期大跌（52），最高的是缓冲+调整（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「初始支出率」「早期收益顺序」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「组合耗竭风险」到「动态调整」的因果链，教学算例 70 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 70 与偏离，不是官方统计或预测。应改为“按退休收入持续性指数点口径构造的教学情景：早期大跌取 52”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（动态调整）；②单位（退休收入持续性指数点）与基准情景（基准，基准值 70）；③四个情景标签及取值（低支出率、基准、缓冲+调整、早期大跌）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「初始支出率」之外的外部冲击同时改变了「早期收益顺序」与「动态调整」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「组合耗竭风险」的度量失真。可检验含义：控制外部冲击或更换数据口径后，动态调整的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「早期收益顺序」和「组合耗竭风险」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的退休收入持续性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「早期收益顺序」的运作方式是否相同；②「组合耗竭风险」的约束、成本或制度条件是否可比；③退休收入持续性指数点等统计口径与基准（70）是否一致。条件假设示例：若上述三项条件成立，则“退休规划要把收益顺序、通胀、费用和提取规则放在同一现金流模型中；动态调整和年金化能降低耗竭概率，但要以可接受的生活水平波动为代价。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（退休收入持续性指数点）、基准（基准，基准值 70）与四个情景标签；③独立复算差值和百分比（如 96 − 70 = +26，37.1%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Beginners' Guide to Asset Allocation, Diversification, and Rebalancing（U.S. Securities and Exchange Commission） | 核对「初始支出率」与「早期收益顺序」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Asset Allocation and Diversification（FINRA） | 核对「早期收益顺序」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Treasury Inflation-Protected Securities (TIPS)（U.S. Department of the Treasury） | 核对「组合耗竭风险」到「动态调整」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Federal Reserve data（Federal Reserve） | 提供「动态调整」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] OECD data（OECD） | 补充「初始支出率」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《退休提取与收益顺序风险：从积累到支出的转换》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-INV-003-01"></div>

## 来源

1. U.S. Securities and Exchange Commission. *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*. U.S. Securities and Exchange Commission. <https://www.sec.gov/investor/pubs/assetallocation.htm>（访问日期：2026-12-22）
2. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification>（访问日期：2026-12-22）
3. U.S. Department of the Treasury, Bureau of the Fiscal Service. *Treasury Inflation-Protected Securities (TIPS)*. U.S. Department of the Treasury. <https://www.treasurydirect.gov/marketable-securities/tips/>（访问日期：2026-12-22）
4. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-12-22）
5. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-12-22）
