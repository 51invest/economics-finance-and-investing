---
lang: zh-CN
title: "人民币国际化与离岸市场：结算、储备与资本流动"
slug: renminbi-internationalization-offshore-markets-2026
summary: "一种货币的国际化同时体现在贸易结算、金融计价和官方储备三个层次。"
---

## 定义

一种货币的国际化同时体现在贸易结算、金融计价和官方储备三个层次。本文区分离岸与在岸市场的流动性、利差和监管边界，说明资本账户管理、套利渠道和汇率预期如何共同决定离岸市场能走多远。

本文重点考察「人民币国际化」「离岸市场」与「资本流动」展开之间的相互牵动。贸易结算只解决支付便利，不自动带来资产计价和储备功能；后者依赖可自由使用的流动性、可信的收益率曲线、托管清算网络和可预期的法治与政策框架。 [1][2]

## 直觉

货币国际化不是宣布就能实现，而是从贸易结算开始一步步累积。进出口企业愿意用本币计价，离岸市场才有初始流动性；境外投资者能方便地借入、对冲和持有该货币，才会把它纳入储备。离岸市场太浅或管制突然收紧，资本流动就会剧烈波动。

## 正式表达

把本文关系写成条件函数可记为：资本流动 = F（贸易结算，离岸流动性，计价与储备；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 只做结算/基准/成熟离岸市场/管制收紧（55/68/84/42 国际化指数点）只用于演示这一关系，不是实测数据。

## 适用条件

离岸市场发展受资本管制、清算安排和货币可兑换程度制约，不同货币的国际化路径不可简单类比；储备货币地位还取决于安全资产供给和金融市场深度。

离岸与在岸市场通过贸易发票、跨境贷款、债券发行和外汇掉期相连，两地利差与汇率预期决定资金流向；如果套利受限，离岸汇率可能偏离在岸价格并形成独立的风险溢价。 [2][3]

## 例子与计算

把货币国际化拆成贸易结算、金融计价与官方储备三层，并假设 100 单位跨境交易的使用得分为：只做结算便利为 55，基准为 68，收益率曲线和离岸清算网络成熟后升至 84，若资本管制突然收紧则降到 42。分值提高并不自动等于储备货币地位，还要看可自由使用的流动性、对冲工具和资本回流渠道。

| 情景 | 数值（国际化指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 只做结算 | 55 | -13 | -19.1% |
| 基准 | 68 | 0 | 0.0% |
| 成熟离岸市场 | 84 | +16 | 23.5% |
| 管制收紧 | 42 | -26 | -38.2% |

以基准（68 国际化指数点）为参照，成熟离岸市场为 84，差值为 84 − 68 = +16（国际化指数点），相对变化为 (+16 ÷ 68) × 100% = 23.5%；管制收紧为 42，相对基准差值为 42 − 68 = -26（国际化指数点），相对变化为 (-26 ÷ 68) × 100% = -38.2%。离岸市场深度与在岸开放互为条件；没有可投资资产和可预期规则，结算份额难以升级为计价与储备功能。

《人民币国际化与离岸市场：结算、储备与资本流动》表中的数值和百分比是在国际化指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把离岸存款规模当作国际货币地位的充分证明，或忽略在岸政策变化对离岸利差和流动性的反馈。

资本账户开放和宏观审慎管理需要平衡效率与稳定：跨境融资、短期资本和衍生品头寸会放大冲击，逆周期工具和透明度影响市场对政策可信度的判断。 [4][5]

## 关联

- 先修：ECO-001（经济学研究什么）；关联阅读：ECO-032（中国与全球经济）、ECO-048（中国的国际收支与产业链位置：外部账怎么读）。

## 图解

下面三幅图依次给出《人民币国际化与离岸市场：结算、储备与资本流动》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组国际化指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="eco-097-zh-1-title eco-097-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-097-zh-1-title">人民币国际化与离岸市场：结算、储备与资本流动 图 1</title>
    <desc id="eco-097-zh-1-desc">图 1 展示《人民币国际化与离岸市场：结算、储备与资本流动》的机制链：贸易结算、离岸流动性、计价与储备、资本流动；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">贸易结算</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">离岸流动性</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">计价与储备</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">资本流动</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">贸易结算 → 离岸流动性 → 计价与储备 → 资本流动</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「贸易结算」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-097-zh-2-title eco-097-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-097-zh-2-title">人民币国际化与离岸市场：结算、储备与资本流动 图 2</title>
    <desc id="eco-097-zh-2-desc">图 2 为《人民币国际化与离岸市场：结算、储备与资本流动》教学算例的情景对照：只做结算 55、基准 68、成熟离岸市场 84、管制收紧 42，单位 国际化指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">只做结算</text>
    <rect x="180" y="68" width="111" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="297" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">55</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="138" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="324" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">68</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">成熟离岸市场</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">84</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">管制收紧</text>
    <rect x="180" y="200" width="85" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="271" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">42</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（55 / 68 / 84 / 42）。单位：国际化指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-097-zh-3-title eco-097-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-097-zh-3-title">人民币国际化与离岸市场：结算、储备与资本流动 图 3</title>
    <desc id="eco-097-zh-3-desc">图 3 复核《人民币国际化与离岸市场：结算、储备与资本流动》教学算例的四个情景数值：只做结算 55、基准 68、成熟离岸市场 84、管制收紧 42，基准 68，单位 国际化指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="143" width="56" height="77" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="136" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">55</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">只做结算</text>
    <rect x="145" y="106" width="56" height="114" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="99" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">84</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">成熟离岸市</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">场</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">42</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">管制收紧</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 68；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 68）。单位：国际化指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「贸易结算」到「资本流动」的关系写成条件链。若只看到「贸易结算」改善就断言「资本流动」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「只做结算」与「成熟离岸市场」两种情景：离岸流动性和计价与储备分别如何变化，进而把资本流动推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（成熟离岸市场）。** 本文算例给出只做结算 55、基准 68、成熟离岸市场 84、管制收紧 42（单位：国际化指数点）。计算成熟离岸市场相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（管制收紧）。** 计算管制收紧 42 与只做结算 55 的差值和倍数（倍数保留两位小数），再计算管制收紧相对基准 68 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是BIS的《BIS statistics》。它能为本文关于「贸易结算」或「离岸流动性」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 55、68、84、42（只做结算、基准、成熟离岸市场、管制收紧；单位：国际化指数点）。这些数字属于什么证据类型？如果一份报告写“管制收紧情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“离岸市场深度与在岸开放互为条件；没有可投资资产和可预期规则，结算份额难以升级为计价与储备功能。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 ECO-032《中国与全球经济》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「离岸流动性→计价与储备」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「资本流动」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“离岸市场深度与在岸开放互为条件；没有可投资资产和可预期规则，结算份额难以升级为计价与储备功能。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景管制收紧（42 国际化指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「贸易结算」→「离岸流动性」→「计价与储备」→「资本流动」；若「离岸流动性」或「计价与储备」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「只做结算」情景下，离岸流动性与计价与储备的组合使资本流动为 55（国际化指数点）；在「成熟离岸市场」情景下二者改善，资本流动升至 84。若离岸流动性被外部制度或价格因素抵消，或计价与储备无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 84 − 68 = +16（国际化指数点）；相对变化 (+16 ÷ 68) × 100% = 23.5%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 42 − 55 = -13（国际化指数点）；倍数 42 ÷ 55 ≈ 0.76；相对基准 (42 − 68) ÷ 68 × 100% = -38.2%。四个情景中最低的是管制收紧（42），最高的是成熟离岸市场（84）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「贸易结算」「离岸流动性」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「计价与储备」到「资本流动」的因果链，教学算例 68 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 68 与偏离，不是官方统计或预测。应改为“按国际化指数点口径构造的教学情景：管制收紧取 42”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（资本流动）；②单位（国际化指数点）与基准情景（基准，基准值 68）；③四个情景标签及取值（只做结算、基准、成熟离岸市场、管制收紧）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「贸易结算」之外的外部冲击同时改变了「离岸流动性」与「资本流动」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「计价与储备」的度量失真。可检验含义：控制外部冲击或更换数据口径后，资本流动的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「离岸流动性」和「计价与储备」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的国际化指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「离岸流动性」的运作方式是否相同；②「计价与储备」的约束、成本或制度条件是否可比；③国际化指数点等统计口径与基准（68）是否一致。条件假设示例：若上述三项条件成立，则“离岸市场深度与在岸开放互为条件；没有可投资资产和可预期规则，结算份额难以升级为计价与储备功能。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（国际化指数点）、基准（基准，基准值 68）与四个情景标签；③独立复算差值和百分比（如 84 − 68 = +16，23.5%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] BIS statistics（BIS） | 核对「贸易结算」与「离岸流动性」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] World Economic Outlook (WEO) Database: Assumptions and Data Conventions（International Monetary Fund） | 核对「离岸流动性」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Broad money (% of GDP) — World Development Indicators（World Bank） | 核对「计价与储备」到「资本流动」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] What is money?（European Central Bank） | 提供「资本流动」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] FRED economic data（FRED） | 补充「贸易结算」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《人民币国际化与离岸市场：结算、储备与资本流动》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-ECO-014-02"></div>

<div data-photo="PH-ECO-097-02"></div>

## 来源

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-12-22）
2. International Monetary Fund. *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*. International Monetary Fund. <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions>（访问日期：2026-12-22）
3. World Bank. *Broad money (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.GD.ZS>（访问日期：2026-12-22）
4. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html>（访问日期：2026-12-22）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-12-22）
