---
lang: zh-CN
title: "业绩归因：配置、选择与汇率的分离"
slug: performance-attribution-allocation-selection-currency-2026
summary: "组合超越基准可能来自资产配置、个券选择、汇率或共同风险暴露，错误归因会导致错误的激励。"
---

## 定义

组合超越基准可能来自资产配置、个券选择、汇率或共同风险暴露，错误归因会导致错误的激励。本文解释 Brinson 归因、因子归因与货币归因的差异，以及它们各自需要的数据和假设。

本文重点考察「业绩归因」「配置效应」与「选择效应」展开之间的相互牵动。Brinson 归因把超额收益拆为配置效应、选择效应和交互项：配置比较组合与基准的资产类别权重，选择衡量类别内部的个券表现，交互项说明两者同时偏离的贡献。 [1][2]

## 直觉

组合跑赢基准，不一定是因为选股好，也可能是股票仓位押对了，或者只是汇率和共同因子帮了忙。把收益拆成资产配置、类别内选择和汇率贡献，才能看清真正来自哪里。若把 beta 和汇兑收益都算进经理能力，下一轮风格切换时就容易失望。业绩归因的价值在于诚实地区分运气、暴露与技能。

## 正式表达

把本文关系写成条件函数可记为：业绩归因 = F（资产配置权重，类别内选择，汇率与共同因子；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 配置拖累/基准/配置与选择双正/汇率逆转（72/80/96/60 超额收益归因指数点）只用于演示这一关系，不是实测数据。

## 适用条件

归因结果依赖基准选择和期间长度；非流动性资产估值滞后会扭曲配置与选择效应，货币对冲成本和衍生品保证金也会改变净贡献。

因子归因把组合暴露分解到市场、规模、价值、动量、信用等风险因子，剩余为选股或特质收益；模型选择、因子定义和风险估计误差会改变归因结果，需做稳健性检验。 [2][3]

## 例子与计算

假设一个全球组合基准为 60% 股票、30% 债券、10% 现金。若配置低配了强势资产类别，归因指数为 72；基准为 80；当资产配置和类别内选股都贡献正超额收益时达到 96；若未对冲的汇率逆转抵消海外资产收益，则降到 60。Brinson 归因拆分配置、选择与交互项，货币归因则单独处理汇率。

| 情景 | 数值（超额收益归因指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 配置拖累 | 72 | -8 | -10.0% |
| 基准 | 80 | 0 | 0.0% |
| 配置与选择双正 | 96 | +16 | 20.0% |
| 汇率逆转 | 60 | -20 | -25.0% |

以基准（80 超额收益归因指数点）为参照，配置与选择双正为 96，差值为 96 − 80 = +16（超额收益归因指数点），相对变化为 (+16 ÷ 80) × 100% = 20.0%；汇率逆转为 60，相对基准差值为 60 − 80 = -20（超额收益归因指数点），相对变化为 (-20 ÷ 80) × 100% = -25.0%。业绩归因前先确定基准和收益口径，再分别处理配置、选择、交互与汇率；不同模型的数据和假设不同，不能把同一超额收益重复计入多个效应。

《业绩归因：配置、选择与汇率的分离》表中的数值和百分比是在超额收益归因指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把相对基准的超额收益全部归为选股能力，或用单年排名判断投资经理水平。

跨境组合还要分离汇率贡献和本币资产收益，并考虑对冲工具损益；业绩评估应同时看同行、基准、风险调整收益和不同时间窗口，避免把单期运气当作长期能力。 [4][5]

## 关联

- 先修：INV-001（写一份投资目标与约束）；关联阅读：INV-021（绩效评价与归因）、INV-033（绩效归因：收益从哪里来）。

## 图解

下面三幅图依次给出《业绩归因：配置、选择与汇率的分离》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组超额收益归因指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="inv-086-zh-1-title inv-086-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-086-zh-1-title">业绩归因：配置、选择与汇率的分离 图 1</title>
    <desc id="inv-086-zh-1-desc">图 1 展示《业绩归因：配置、选择与汇率的分离》的机制链：资产配置权重、类别内选择、汇率与共同因子、业绩归因；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">资产配置权重</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">类别内选择</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">汇率与共同因子</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">业绩归因</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">资产配置权重 → 类别内选择 → 汇率与共同因子 → 业绩归因</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「资产配置权重」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-086-zh-2-title inv-086-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-086-zh-2-title">业绩归因：配置、选择与汇率的分离 图 2</title>
    <desc id="inv-086-zh-2-desc">图 2 为《业绩归因：配置、选择与汇率的分离》教学算例的情景对照：配置拖累 72、基准 80、配置与选择双正 96、汇率逆转 60，单位 超额收益归因指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">配置拖累</text>
    <rect x="180" y="68" width="128" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="314" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">72</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="142" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="328" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">80</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">配置与选择双正</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">汇率逆转</text>
    <rect x="180" y="200" width="106" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="292" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">60</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（72 / 80 / 96 / 60）。单位：超额收益归因指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-086-zh-3-title inv-086-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-086-zh-3-title">业绩归因：配置、选择与汇率的分离 图 3</title>
    <desc id="inv-086-zh-3-desc">图 3 复核《业绩归因：配置、选择与汇率的分离》教学算例的四个情景数值：配置拖累 72、基准 80、配置与选择双正 96、汇率逆转 60，基准 80，单位 超额收益归因指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="140" width="56" height="80" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="133" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">72</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">配置拖累</text>
    <rect x="145" y="113" width="56" height="107" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="106" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">80</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">配置与选择</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">双正</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">60</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">汇率逆转</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 80；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 80）。单位：超额收益归因指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「资产配置权重」到「业绩归因」的关系写成条件链。若只看到「资产配置权重」改善就断言「业绩归因」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「配置拖累」与「配置与选择双正」两种情景：类别内选择和汇率与共同因子分别如何变化，进而把业绩归因推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（配置与选择双正）。** 本文算例给出配置拖累 72、基准 80、配置与选择双正 96、汇率逆转 60（单位：超额收益归因指数点）。计算配置与选择双正相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（汇率逆转）。** 计算汇率逆转 60 与配置拖累 72 的差值和倍数（倍数保留两位小数），再计算汇率逆转相对基准 80 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OECD的《OECD data》。它能为本文关于「资产配置权重」或「类别内选择」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 72、80、96、60（配置拖累、基准、配置与选择双正、汇率逆转；单位：超额收益归因指数点）。这些数字属于什么证据类型？如果一份报告写“汇率逆转情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“业绩归因前先确定基准和收益口径，再分别处理配置、选择、交互与汇率；不同模型的数据和假设不同，不能把同一超额收益重复计入多个效应。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 INV-021《绩效评价与归因》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「类别内选择→汇率与共同因子」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「业绩归因」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“业绩归因前先确定基准和收益口径，再分别处理配置、选择、交互与汇率；不同模型的数据和假设不同，不能把同一超额收益重复计入多个效应。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景汇率逆转（60 超额收益归因指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「资产配置权重」→「类别内选择」→「汇率与共同因子」→「业绩归因」；若「类别内选择」或「汇率与共同因子」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「配置拖累」情景下，类别内选择与汇率与共同因子的组合使业绩归因为 72（超额收益归因指数点）；在「配置与选择双正」情景下二者改善，业绩归因升至 96。若类别内选择被外部制度或价格因素抵消，或汇率与共同因子无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 80 = +16（超额收益归因指数点）；相对变化 (+16 ÷ 80) × 100% = 20.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 60 − 72 = -12（超额收益归因指数点）；倍数 60 ÷ 72 ≈ 0.83；相对基准 (60 − 80) ÷ 80 × 100% = -25.0%。四个情景中最低的是汇率逆转（60），最高的是配置与选择双正（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「资产配置权重」「类别内选择」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「汇率与共同因子」到「业绩归因」的因果链，教学算例 80 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 80 与偏离，不是官方统计或预测。应改为“按超额收益归因指数点口径构造的教学情景：汇率逆转取 60”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（业绩归因）；②单位（超额收益归因指数点）与基准情景（基准，基准值 80）；③四个情景标签及取值（配置拖累、基准、配置与选择双正、汇率逆转）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「资产配置权重」之外的外部冲击同时改变了「类别内选择」与「业绩归因」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「汇率与共同因子」的度量失真。可检验含义：控制外部冲击或更换数据口径后，业绩归因的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「类别内选择」和「汇率与共同因子」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的超额收益归因指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「类别内选择」的运作方式是否相同；②「汇率与共同因子」的约束、成本或制度条件是否可比；③超额收益归因指数点等统计口径与基准（80）是否一致。条件假设示例：若上述三项条件成立，则“业绩归因前先确定基准和收益口径，再分别处理配置、选择、交互与汇率；不同模型的数据和假设不同，不能把同一超额收益重复计入多个效应。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（超额收益归因指数点）、基准（基准，基准值 80）与四个情景标签；③独立复算差值和百分比（如 96 − 80 = +16，20.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OECD data（OECD） | 核对「资产配置权重」与「类别内选择」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Beginners' Guide to Asset Allocation, Diversification, and Rebalancing（U.S. Securities and Exchange Commission） | 核对「类别内选择」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Asset Allocation and Diversification（FINRA） | 核对「汇率与共同因子」到「业绩归因」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Net acquisition of financial assets (% of GDP) — World Development Indicators（World Bank） | 提供「业绩归因」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Federal Reserve data（Federal Reserve） | 补充「资产配置权重」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《业绩归因：配置、选择与汇率的分离》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。资产配置与金融机构。资料照片（来源页记录日期：2022-04-12 14:38:28）；具体年代与地点以原始来源页为准。

<div data-photo="PH-INV-019-01"></div>

## 来源

1. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-12-22）
2. U.S. Securities and Exchange Commission. *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*. U.S. Securities and Exchange Commission. <https://www.sec.gov/investor/pubs/assetallocation.htm>（访问日期：2026-12-22）
3. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification>（访问日期：2026-12-22）
4. World Bank. *Net acquisition of financial assets (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.AST.TOTL.GD.ZS>（访问日期：2026-12-22）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-12-22）
