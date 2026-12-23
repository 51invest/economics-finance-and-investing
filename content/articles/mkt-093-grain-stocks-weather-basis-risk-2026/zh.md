---
lang: zh-CN
title: "谷物库存、天气冲击与基差风险：从田间到交割库"
slug: grain-stocks-weather-basis-risk-2026
summary: "农产品期货价格与产地现货价格之间隔着品质、运输、仓储和交割规则，基差把这些差异折算进去。"
---

## 定义

农产品期货价格与产地现货价格之间隔着品质、运输、仓储和交割规则，基差把这些差异折算进去。本文用天气冲击与库存消费比说明价格传导路径，并解释为何农场主和食品企业套保后仍承担基差风险。

本文重点考察「谷物库存」「基差风险」与「天气冲击」展开之间的相互牵动。库存消费比是判断价格脆弱性的常用指标：库存偏低时，同一减产冲击会被放大为更大价格波动；但库存数据有统计误差和国别储备口径差异，需结合产量与贸易流判断。 [1][2]

## 直觉

谷物价格对天气特别敏感，因为库存缓冲薄、消费又相对刚性。主产区减产时，库存消费比下降，价格必须涨到让部分饲料和工业需求退出；不同产地基差反映运输和当地供需，套保效果好坏也取决于基差怎么走。所以分析粮价，要从天气看到库存，再看到基差。

## 正式表达

把本文关系写成条件函数可记为：套保效果 = F（天气冲击，库存消费比，产地基差；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 高库存/基准/低库存减产/运输受阻（92/84/100/58 谷物价格指数点）只用于演示这一关系，不是实测数据。

## 适用条件

谷物互有替代但饲料配方和贸易政策限制替代弹性；天气模型和长期气候变化关系存在不确定性，不能把一次天气事件直接外推为长期趋势。

天气冲击通过单产、收获时间和品质影响供应，也在物流与保险层面改变地区基差；运输瓶颈和仓储紧张能把主产区的丰产与消费区的短缺同时呈现。 [2][3]

## 例子与计算

假设谷物期货价格指数以 100 为高位情景：库存消费比偏高时，相同天气冲击影响有限，指数为 92；基准为 84；库存偏低叠加主产区减产时指数升至 100；若运输受阻或交割库容不足，产地现货与期货基差扩大，套保者即使方向做对仍可能因基差走阔受损。价格涨幅与基差变动是两个不同的风险来源。

| 情景 | 数值（谷物价格指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 高库存 | 92 | +8 | 9.5% |
| 基准 | 84 | 0 | 0.0% |
| 低库存减产 | 100 | +16 | 19.0% |
| 运输受阻 | 58 | -26 | -31.0% |

以基准（84 谷物价格指数点）为参照，低库存减产为 100，差值为 100 − 84 = +16（谷物价格指数点），相对变化为 (+16 ÷ 84) × 100% = 19.0%；运输受阻为 58，相对基准差值为 58 − 84 = -26（谷物价格指数点），相对变化为 (-26 ÷ 84) × 100% = -31.0%。农产品套保不能只看期货价格，还要匹配交割库、品质等级和产地运输基差；库存消费比低时天气冲击被放大，但基差风险仍取决于交割条件。

《谷物库存、天气冲击与基差风险：从田间到交割库》表中的数值和百分比是在谷物价格指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把期货价格上涨直接等同于农场主收入同比例上升，或忽略交割品级与地区基差。

套保者用期货或期权替代价格风险，却把基差、保证金追缴、交割品级和产量不确定性留给自己；基差在收获季、交割月和政策变化前后会明显波动。 [4][5]

## 关联

- 先修：MKT-001（资产与工具的区别）；关联阅读：MKT-015（谷物油籽与农业供需）、MKT-016（软商品与畜牧产品）。

## 图解

下面三幅图依次给出《谷物库存、天气冲击与基差风险：从田间到交割库》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组谷物价格指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="mkt-093-zh-1-title mkt-093-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-093-zh-1-title">谷物库存、天气冲击与基差风险：从田间到交割库 图 1</title>
    <desc id="mkt-093-zh-1-desc">图 1 展示《谷物库存、天气冲击与基差风险：从田间到交割库》的机制链：天气冲击、库存消费比、产地基差、套保效果；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">天气冲击</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">库存消费比</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">产地基差</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">套保效果</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">天气冲击 → 库存消费比 → 产地基差 → 套保效果</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「天气冲击」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-093-zh-2-title mkt-093-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-093-zh-2-title">谷物库存、天气冲击与基差风险：从田间到交割库 图 2</title>
    <desc id="mkt-093-zh-2-desc">图 2 为《谷物库存、天气冲击与基差风险：从田间到交割库》教学算例的情景对照：高库存 92、基准 84、低库存减产 100、运输受阻 58，单位 谷物价格指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">高库存</text>
    <rect x="180" y="68" width="156" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="342" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">92</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="143" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="329" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">84</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">低库存减产</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">运输受阻</text>
    <rect x="180" y="200" width="99" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="285" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">58</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（92 / 84 / 100 / 58）。单位：谷物价格指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-093-zh-3-title mkt-093-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-093-zh-3-title">谷物库存、天气冲击与基差风险：从田间到交割库 图 3</title>
    <desc id="mkt-093-zh-3-desc">图 3 复核《谷物库存、天气冲击与基差风险：从田间到交割库》教学算例的四个情景数值：高库存 92、基准 84、低库存减产 100、运输受阻 58，基准 84，单位 谷物价格指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="83" width="56" height="137" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="76" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">92</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高库存</text>
    <rect x="145" y="106" width="56" height="114" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="99" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">84</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">低库存减产</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">58</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">运输受阻</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 84；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 84）。单位：谷物价格指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「天气冲击」到「套保效果」的关系写成条件链。若只看到「天气冲击」改善就断言「套保效果」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「高库存」与「低库存减产」两种情景：库存消费比和产地基差分别如何变化，进而把套保效果推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（低库存减产）。** 本文算例给出高库存 92、基准 84、低库存减产 100、运输受阻 58（单位：谷物价格指数点）。计算低库存减产相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（运输受阻）。** 计算运输受阻 58 与高库存 92 的差值和倍数（倍数保留两位小数），再计算运输受阻相对基准 84 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是World Bank的《Agriculture production index (1999-2001 = 100) — World Bank Open Data indicator》。它能为本文关于「天气冲击」或「库存消费比」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 92、84、100、58（高库存、基准、低库存减产、运输受阻；单位：谷物价格指数点）。这些数字属于什么证据类型？如果一份报告写“运输受阻情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“农产品套保不能只看期货价格，还要匹配交割库、品质等级和产地运输基差；库存消费比低时天气冲击被放大，但基差风险仍取决于交割条件。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 MKT-015《谷物油籽与农业供需》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「库存消费比→产地基差」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「套保效果」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“农产品套保不能只看期货价格，还要匹配交割库、品质等级和产地运输基差；库存消费比低时天气冲击被放大，但基差风险仍取决于交割条件。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景运输受阻（58 谷物价格指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「天气冲击」→「库存消费比」→「产地基差」→「套保效果」；若「库存消费比」或「产地基差」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「高库存」情景下，库存消费比与产地基差的组合使套保效果为 92（谷物价格指数点）；在「低库存减产」情景下二者改善，套保效果升至 100。若库存消费比被外部制度或价格因素抵消，或产地基差无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 100 − 84 = +16（谷物价格指数点）；相对变化 (+16 ÷ 84) × 100% = 19.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 58 − 92 = -34（谷物价格指数点）；倍数 58 ÷ 92 ≈ 0.63；相对基准 (58 − 84) ÷ 84 × 100% = -31.0%。四个情景中最低的是运输受阻（58），最高的是低库存减产（100）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「天气冲击」「库存消费比」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「产地基差」到「套保效果」的因果链，教学算例 84 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 84 与偏离，不是官方统计或预测。应改为“按谷物价格指数点口径构造的教学情景：运输受阻取 58”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（套保效果）；②单位（谷物价格指数点）与基准情景（基准，基准值 84）；③四个情景标签及取值（高库存、基准、低库存减产、运输受阻）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「天气冲击」之外的外部冲击同时改变了「库存消费比」与「套保效果」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「产地基差」的度量失真。可检验含义：控制外部冲击或更换数据口径后，套保效果的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「库存消费比」和「产地基差」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的谷物价格指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「库存消费比」的运作方式是否相同；②「产地基差」的约束、成本或制度条件是否可比；③谷物价格指数点等统计口径与基准（84）是否一致。条件假设示例：若上述三项条件成立，则“农产品套保不能只看期货价格，还要匹配交割库、品质等级和产地运输基差；库存消费比低时天气冲击被放大，但基差风险仍取决于交割条件。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（谷物价格指数点）、基准（基准，基准值 84）与四个情景标签；③独立复算差值和百分比（如 100 − 84 = +16，19.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Agriculture production index (1999-2001 = 100) — World Bank Open Data indicator（World Bank） | 核对「天气冲击」与「库存消费比」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Maize yield (kg per hectare) — World Bank Open Data indicator（World Bank） | 核对「库存消费比」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Commodity and Food Elasticities（USDA Economic Research Service） | 核对「产地基差」到「套保效果」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Basics of Futures Trading（CFTC） | 提供「套保效果」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Commitments of Traders reports（CFTC） | 补充「天气冲击」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《谷物库存、天气冲击与基差风险：从田间到交割库》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-MKT-018-01"></div>

## 来源

1. World Bank. *Agriculture production index (1999-2001 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.PRD.AGRI.XD>（访问日期：2026-12-22）
2. World Bank. *Maize yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.MZE.KG>（访问日期：2026-12-22）
3. USDA Economic Research Service. *Commodity and Food Elasticities*. USDA Economic Research Service. <https://www.ers.usda.gov/data-products/commodity-and-food-elasticities>（访问日期：2026-12-22）
4. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. CFTC. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm>（访问日期：2026-12-22）
5. U.S. Commodity Futures Trading Commission. *Commitments of Traders reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-12-22）
