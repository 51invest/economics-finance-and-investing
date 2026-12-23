---
lang: zh-CN
title: "网络溢出与系统性风险测度：连接、中心性与传染"
slug: network-spillovers-systemic-risk-measurement-2026
summary: "金融机构和供应链企业通过信贷、衍生品、支付与贸易相互连接，一个节点的冲击可以沿网络放大。"
---

## 定义

金融机构和供应链企业通过信贷、衍生品、支付与贸易相互连接，一个节点的冲击可以沿网络放大。本文解释连接度、中心性、传染模型和尾部依赖指标，并讨论网络数据的时变性与内生性。

本文重点考察「网络溢出」「系统性风险」与「中心性指标」展开之间的相互牵动。网络的节点和边可以按风险暴露、交易对手或相关性构造，但不同定义会得到不同中心性排序；高连接节点既可能分散风险，也可能成为冲击传播枢纽。 [1][2]

## 直觉

金融危机时，人们才发现银行、基金和清算机构之间有很多看不见的关联：一家机构违约，交易对手收不到钱，可能也要违约，风险沿着网络传下去。连接多可以分散风险，但如果少数节点特别中心，一旦它们出问题，整个系统都会震动。监管要看网络结构和敞口集中度，而不只是单家机构的资本。

## 正式表达

把本文关系写成条件函数可记为：系统性风险 = F（机构连接，网络中心性，冲击传染；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 分散网络/基准/低传染中心/高度中心（88/74/96/52 网络韧性指数点）只用于演示这一关系，不是实测数据。

## 适用条件

网络模型对节点边界和加总层次敏感，跨国银行集团可能同时出现在多个网络；相关性门槛会改变结果，不能只报告一个中心性排名而不做稳健性检验。

传染模型通常区分直接资产负债表冲击、资产价格共同下跌和信心渠道；共同暴露会让表面低相关的机构在压力时同步受损，因此单一机构风险指标需加入系统性成分。 [2][3]

## 例子与计算

把金融机构按信贷与衍生品敞口连成网络。若风险分散在多个节点、没有单一枢纽，网络韧性指数为 88；基准为 74；当高连接节点的替代路径充足、资本缓冲厚时指数为 96；若一个中心节点同时连接多家机构且抵押品高度同质，冲击沿边传染，指数降到 52。中心和连接度取决于网络如何定义，必须做敏感性分析。

| 情景 | 数值（网络韧性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 分散网络 | 88 | +14 | 18.9% |
| 基准 | 74 | 0 | 0.0% |
| 低传染中心 | 96 | +22 | 29.7% |
| 高度中心 | 52 | -22 | -29.7% |

以基准（74 网络韧性指数点）为参照，低传染中心为 96，差值为 96 − 74 = +22（网络韧性指数点），相对变化为 (+22 ÷ 74) × 100% = 29.7%；高度中心为 52，相对基准差值为 52 − 74 = -22（网络韧性指数点），相对变化为 (-22 ÷ 74) × 100% = -29.7%。网络系统性风险测度要说明节点、边和数据频率，结合中心性、传染模型与尾部依赖；高连接度可能分散风险，也可能放大冲击，不能单指标下结论。

《网络溢出与系统性风险测度：连接、中心性与传染》表中的数值和百分比是在网络韧性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把高度相关直接当作真实传染，或把一家机构的重要性仅按资产规模排序。

网络数据存在报告时滞、场外交易不透明和口径变化，且关联本身可能源于共同风险因素而非真实传染；估计需要用工具变量、冲击事件或方向性溢出模型（如 Diebold–Yilmaz 方向溢出指数）进行识别。 [4][5]

## 关联

- 先修：RES-001（数据单位与统计口径）；关联阅读：RES-027（另类数据与复杂系统）、RES-033（另类数据与复杂系统：信号、噪声与网络）。

## 图解

下面三幅图依次给出《网络溢出与系统性风险测度：连接、中心性与传染》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组网络韧性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-076-zh-1-title res-076-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-076-zh-1-title">网络溢出与系统性风险测度：连接、中心性与传染 图 1</title>
    <desc id="res-076-zh-1-desc">图 1 展示《网络溢出与系统性风险测度：连接、中心性与传染》的机制链：机构连接、网络中心性、冲击传染、系统性风险；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">机构连接</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">网络中心性</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">冲击传染</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">系统性风险</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">机构连接 → 网络中心性 → 冲击传染 → 系统性风险</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「机构连接」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-076-zh-2-title res-076-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-076-zh-2-title">网络溢出与系统性风险测度：连接、中心性与传染 图 2</title>
    <desc id="res-076-zh-2-desc">图 2 为《网络溢出与系统性风险测度：连接、中心性与传染》教学算例的情景对照：分散网络 88、基准 74、低传染中心 96、高度中心 52，单位 网络韧性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">分散网络</text>
    <rect x="180" y="68" width="156" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="342" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">88</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="131" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="317" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">74</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">低传染中心</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">高度中心</text>
    <rect x="180" y="200" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="278" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">52</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（88 / 74 / 96 / 52）。单位：网络韧性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-076-zh-3-title res-076-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-076-zh-3-title">网络溢出与系统性风险测度：连接、中心性与传染 图 3</title>
    <desc id="res-076-zh-3-desc">图 3 复核《网络溢出与系统性风险测度：连接、中心性与传染》教学算例的四个情景数值：分散网络 88、基准 74、低传染中心 96、高度中心 52，基准 74，单位 网络韧性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">88</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">分散网络</text>
    <rect x="145" y="120" width="56" height="100" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="113" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">74</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">低传染中心</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">52</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高度中心</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 74；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 74）。单位：网络韧性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「机构连接」到「系统性风险」的关系写成条件链。若只看到「机构连接」改善就断言「系统性风险」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「分散网络」与「低传染中心」两种情景：网络中心性和冲击传染分别如何变化，进而把系统性风险推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（低传染中心）。** 本文算例给出分散网络 88、基准 74、低传染中心 96、高度中心 52（单位：网络韧性指数点）。计算低传染中心相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（高度中心）。** 计算高度中心 52 与分散网络 88 的差值和倍数（倍数保留两位小数），再计算高度中心相对基准 74 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是BIS的《BIS statistics》。它能为本文关于「机构连接」或「网络中心性」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 88、74、96、52（分散网络、基准、低传染中心、高度中心；单位：网络韧性指数点）。这些数字属于什么证据类型？如果一份报告写“高度中心情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“网络系统性风险测度要说明节点、边和数据频率，结合中心性、传染模型与尾部依赖；高连接度可能分散风险，也可能放大冲击，不能单指标下结论。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-027《另类数据与复杂系统》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「网络中心性→冲击传染」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「系统性风险」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“网络系统性风险测度要说明节点、边和数据频率，结合中心性、传染模型与尾部依赖；高连接度可能分散风险，也可能放大冲击，不能单指标下结论。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景高度中心（52 网络韧性指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「机构连接」→「网络中心性」→「冲击传染」→「系统性风险」；若「网络中心性」或「冲击传染」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「分散网络」情景下，网络中心性与冲击传染的组合使系统性风险为 88（网络韧性指数点）；在「低传染中心」情景下二者改善，系统性风险升至 96。若网络中心性被外部制度或价格因素抵消，或冲击传染无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 74 = +22（网络韧性指数点）；相对变化 (+22 ÷ 74) × 100% = 29.7%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 52 − 88 = -36（网络韧性指数点）；倍数 52 ÷ 88 ≈ 0.59；相对基准 (52 − 74) ÷ 74 × 100% = -29.7%。四个情景中最低的是高度中心（52），最高的是低传染中心（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「机构连接」「网络中心性」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「冲击传染」到「系统性风险」的因果链，教学算例 74 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 74 与偏离，不是官方统计或预测。应改为“按网络韧性指数点口径构造的教学情景：高度中心取 52”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（系统性风险）；②单位（网络韧性指数点）与基准情景（基准，基准值 74）；③四个情景标签及取值（分散网络、基准、低传染中心、高度中心）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「机构连接」之外的外部冲击同时改变了「网络中心性」与「系统性风险」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「冲击传染」的度量失真。可检验含义：控制外部冲击或更换数据口径后，系统性风险的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「网络中心性」和「冲击传染」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的网络韧性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「网络中心性」的运作方式是否相同；②「冲击传染」的约束、成本或制度条件是否可比；③网络韧性指数点等统计口径与基准（74）是否一致。条件假设示例：若上述三项条件成立，则“网络系统性风险测度要说明节点、边和数据频率，结合中心性、传染模型与尾部依赖；高连接度可能分散风险，也可能放大冲击，不能单指标下结论。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（网络韧性指数点）、基准（基准，基准值 74）与四个情景标签；③独立复算差值和百分比（如 96 − 74 = +22，29.7%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] BIS statistics（BIS） | 核对「机构连接」与「网络中心性」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] World Economic Outlook (WEO) Database: Assumptions and Data Conventions（International Monetary Fund） | 核对「网络中心性」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction（International Monetary Fund） | 核对「冲击传染」到「系统性风险」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Engineering Statistics Handbook（NIST） | 提供「系统性风险」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] NBER Working Papers and History（NBER） | 补充「机构连接」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《网络溢出与系统性风险测度：连接、中心性与传染》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-RES-019-01"></div>

## 来源

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-12-22）
2. International Monetary Fund. *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*. International Monetary Fund. <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions>（访问日期：2026-12-22）
3. International Monetary Fund. *Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction*. International Monetary Fund. <https://dsbb.imf.org/sdds/introduction>（访问日期：2026-12-22）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-12-22）
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/>（访问日期：2026-12-22）
