---
lang: zh-CN
title: "预注册、复现包与可复现性检查"
slug: preregistration-replication-packages-reproducibility-2026
summary: "可复现研究不仅要求代码能跑，还要求数据、样本规则、计算环境和分析选择全部可追溯。"
---

## 定义

可复现研究不仅要求代码能跑，还要求数据、样本规则、计算环境和分析选择全部可追溯。本文给出一套从预注册到计算环境锁定、从复现包到独立重跑的流程，并区分可复制与可重复。

本文重点考察「预注册」「复现包」与「可复现性」展开之间的相互牵动。预注册在分析前固定研究假设、主要结果、样本排除规则和统计检验，能防止选择性报告和结果导向的模型调整；探索性分析可以保留，但要明确标为探索而非确认。 [1][2]

## 直觉

一个研究能不能被信任，不只看结果是否显著，还要看别人能不能照着做出同样的结论。研究者事先把假设和分析步骤公开注册，能避免看到数据后临时改口径；再提供完整的数据处理代码和复现包，独立研究者换一台电脑就能重跑。软件版本变化、随机种子没记录，都可能让结果复现不出来。

## 正式表达

把本文关系写成条件函数可记为：独立重跑 = F（研究假设，预注册，复现包；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 无预注册/基准/完整复现包/环境漂移（60/76/96/54 可复现性指数点）只用于演示这一关系，不是实测数据。

## 适用条件

商业数据和受隐私保护的数据无法完全公开，可复现性需要以受限访问和审计日志替代；代码版本和环境变化仍可能使长期重跑失败。

复现包应包含原始或可合法分发的数据、清洗脚本、分析代码、变量字典、环境和随机种子；缺少输入数据或版本时，他人即使拿到代码也未必能复现表格和图表。 [2][3]

## 例子与计算

把可复现性拆成假设预先固定、数据与清洗脚本完整、计算环境锁定和独立重跑。若只分享结果表格、没有预注册与代码，指数为 60；基准为 76；当主要结果、样本排除规则、代码与容器环境全部归档并由外部重跑一致时达到 96；若软件包版本漂移或随机种子缺失导致结果变化，指数降到 54。可复制是换数据仍得同结论，可重复是换分析者仍得同结果。

| 情景 | 数值（可复现性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 无预注册 | 60 | -16 | -21.1% |
| 基准 | 76 | 0 | 0.0% |
| 完整复现包 | 96 | +20 | 26.3% |
| 环境漂移 | 54 | -22 | -28.9% |

以基准（76 可复现性指数点）为参照，完整复现包为 96，差值为 96 − 76 = +20（可复现性指数点），相对变化为 (+20 ÷ 76) × 100% = 26.3%；环境漂移为 54，相对基准差值为 54 − 76 = -22（可复现性指数点），相对变化为 (-22 ÷ 76) × 100% = -28.9%。预注册应区分确认性假设与探索性分析；复现包要包含数据字典、排除规则、代码、环境和随机种子，以确保独立研究者可以重跑而不是只阅读结果。

《预注册、复现包与可复现性检查》表中的数值和百分比是在可复现性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把上传代码等同于复现包，或认为同一数据上跑出同样结果就完成了外部重复验证。

独立重跑应在隔离计算环境中从原始数据生成全部结果，并核对数值、样本量和图表；如果因隐私无法共享数据，可提供合成样本、受限访问协议和详细数据处理日志。 [4][5]

## 关联

- 先修：RES-001（数据单位与统计口径）；关联阅读：RES-008（可复现研究流程）、RES-029（数据版本、管道与复现实验）。

## 图解

下面三幅图依次给出《预注册、复现包与可复现性检查》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组可复现性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-081-zh-1-title res-081-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-081-zh-1-title">预注册、复现包与可复现性检查 图 1</title>
    <desc id="res-081-zh-1-desc">图 1 展示《预注册、复现包与可复现性检查》的机制链：研究假设、预注册、复现包、独立重跑；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">研究假设</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">预注册</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">复现包</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">独立重跑</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">研究假设 → 预注册 → 复现包 → 独立重跑</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「研究假设」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-081-zh-2-title res-081-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-081-zh-2-title">预注册、复现包与可复现性检查 图 2</title>
    <desc id="res-081-zh-2-desc">图 2 为《预注册、复现包与可复现性检查》教学算例的情景对照：无预注册 60、基准 76、完整复现包 96、环境漂移 54，单位 可复现性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">无预注册</text>
    <rect x="180" y="68" width="106" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="292" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">60</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="135" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="321" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">76</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">完整复现包</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">环境漂移</text>
    <rect x="180" y="200" width="96" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="282" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">54</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（60 / 76 / 96 / 54）。单位：可复现性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-081-zh-3-title res-081-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-081-zh-3-title">预注册、复现包与可复现性检查 图 3</title>
    <desc id="res-081-zh-3-desc">图 3 复核《预注册、复现包与可复现性检查》教学算例的四个情景数值：无预注册 60、基准 76、完整复现包 96、环境漂移 54，基准 76，单位 可复现性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="163" width="56" height="57" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="156" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">60</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">无预注册</text>
    <rect x="145" y="117" width="56" height="103" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="110" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">76</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">完整复现包</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">54</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">环境漂移</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 76；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 76）。单位：可复现性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「研究假设」到「独立重跑」的关系写成条件链。若只看到「研究假设」改善就断言「独立重跑」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「无预注册」与「完整复现包」两种情景：预注册和复现包分别如何变化，进而把独立重跑推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（完整复现包）。** 本文算例给出无预注册 60、基准 76、完整复现包 96、环境漂移 54（单位：可复现性指数点）。计算完整复现包相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（环境漂移）。** 计算环境漂移 54 与无预注册 60 的差值和倍数（倍数保留两位小数），再计算环境漂移相对基准 76 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是NIST的《Engineering Statistics Handbook》。它能为本文关于「研究假设」或「预注册」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 60、76、96、54（无预注册、基准、完整复现包、环境漂移；单位：可复现性指数点）。这些数字属于什么证据类型？如果一份报告写“环境漂移情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“预注册应区分确认性假设与探索性分析；复现包要包含数据字典、排除规则、代码、环境和随机种子，以确保独立研究者可以重跑而不是只阅读结果。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-008《可复现研究流程》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「预注册→复现包」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「独立重跑」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“预注册应区分确认性假设与探索性分析；复现包要包含数据字典、排除规则、代码、环境和随机种子，以确保独立研究者可以重跑而不是只阅读结果。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景环境漂移（54 可复现性指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「研究假设」→「预注册」→「复现包」→「独立重跑」；若「预注册」或「复现包」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「无预注册」情景下，预注册与复现包的组合使独立重跑为 60（可复现性指数点）；在「完整复现包」情景下二者改善，独立重跑升至 96。若预注册被外部制度或价格因素抵消，或复现包无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 76 = +20（可复现性指数点）；相对变化 (+20 ÷ 76) × 100% = 26.3%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 54 − 60 = -6（可复现性指数点）；倍数 54 ÷ 60 ≈ 0.90；相对基准 (54 − 76) ÷ 76 × 100% = -28.9%。四个情景中最低的是环境漂移（54），最高的是完整复现包（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「研究假设」「预注册」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「复现包」到「独立重跑」的因果链，教学算例 76 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 76 与偏离，不是官方统计或预测。应改为“按可复现性指数点口径构造的教学情景：环境漂移取 54”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（独立重跑）；②单位（可复现性指数点）与基准情景（基准，基准值 76）；③四个情景标签及取值（无预注册、基准、完整复现包、环境漂移）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「研究假设」之外的外部冲击同时改变了「预注册」与「独立重跑」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「复现包」的度量失真。可检验含义：控制外部冲击或更换数据口径后，独立重跑的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「预注册」和「复现包」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的可复现性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「预注册」的运作方式是否相同；②「复现包」的约束、成本或制度条件是否可比；③可复现性指数点等统计口径与基准（76）是否一致。条件假设示例：若上述三项条件成立，则“预注册应区分确认性假设与探索性分析；复现包要包含数据字典、排除规则、代码、环境和随机种子，以确保独立研究者可以重跑而不是只阅读结果。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（可复现性指数点）、基准（基准，基准值 76）与四个情景标签；③独立复算差值和百分比（如 96 − 76 = +20，26.3%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Engineering Statistics Handbook（NIST） | 核对「研究假设」与「预注册」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X)（Statistics Canada） | 核对「预注册」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] The Office for National Statistics' Revisions Policy and Correction of Errors Policy（Office for National Statistics (UK)） | 核对「复现包」到「独立重跑」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction（International Monetary Fund） | 提供「独立重跑」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] OECD data（OECD） | 补充「研究假设」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《预注册、复现包与可复现性检查》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。数据工程与复现环境。资料照片（来源页记录年代：2018-08-12）；具体年代与地点以原始来源页为准。

<div data-photo="PH-RES-029-01"></div>

## 来源

1. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-12-22）
2. Statistics Canada. *Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X)*. Statistics Canada. <https://www150.statcan.gc.ca/n1/pub/12-539-x/2009001/benchmarking-etalonnage-eng.htm>（访问日期：2026-12-22）
3. Office for National Statistics. *The Office for National Statistics' Revisions Policy and Correction of Errors Policy*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/guidetostatisticalrevisions>（访问日期：2026-12-22）
4. International Monetary Fund. *Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction*. International Monetary Fund. <https://dsbb.imf.org/sdds/introduction>（访问日期：2026-12-22）
5. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-12-22）
