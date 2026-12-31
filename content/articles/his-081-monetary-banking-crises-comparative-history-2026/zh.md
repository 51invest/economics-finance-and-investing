---
lang: zh-CN
title: "比较视野下的货币与银行危机史"
slug: monetary-banking-crises-comparative-history-2026
summary: "不同时代的银行危机共享相似的流动性结构，但制度约束与政策工具改变了危机路径。"
---

## 定义

不同时代的银行危机共享相似的流动性结构，但制度约束与政策工具改变了危机路径。本文比较金本位时期的银行恐慌、存款保险建立后的危机和现代跨境银行危机，强调历史类比必须核对货币制度、资产负债表与信息传播条件。

本文重点考察「银行挤兑」「金本位约束」与「最后贷款人」展开之间的相互牵动。金本位时期的银行恐慌常与黄金兑换、储备集中和支付清算瓶颈相连；央行能否在危机中自由提供流动性，取决于黄金储备、汇率承诺和抵押品安排。 [1][2]

## 直觉

银行天生短借长贷，平时多数储户不会同一天取钱，所以体系看起来稳定。但在金本位时代，央行能发多少流动性受黄金储备和汇率约束：储户挤兑时，最后贷款人若不能及时用合格抵押品放款，银行只能贱卖资产，危机沿着银行间网络扩散；有了央行支持，同样的冲击可能只是一次流动性紧张。

## 正式表达

把本文关系写成条件函数可记为：危机路径 = F（银行挤兑，金本位约束，最后贷款人；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 无央行支持/基准/全额流动性支持/黄金流失（58/72/96/48 银行体系信心指数点）只用于演示这一关系，不是实测数据。

## 适用条件

史料受统计口径、银行救助记录和信息披露限制；不同国家银行体系集中度、法律和监管差异很大，跨案例比较不能只按年份和危机名称匹配。

存款保险和最后贷款人降低了零售挤兑，却可能引发道德风险和监管宽容；批发融资、同业敞口与跨境分支让现代危机更容易通过货币市场和抵押品链条传播。 [2][3]

## 例子与计算

比较银行危机时可把信心指数设为四个教学情景：银行恐慌且无央行流动性支持时为 58；基准情形为 72；央行按合格抵押品提供最后贷款、存款保险稳定预期时为 96；若黄金储备持续流失、汇率承诺束缚政策空间，指数降到 48。金本位下的流动性支持受黄金兑换约束，这与信用货币时代不同。

| 情景 | 数值（银行体系信心指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 无央行支持 | 58 | -14 | -19.4% |
| 基准 | 72 | 0 | 0.0% |
| 全额流动性支持 | 96 | +24 | 33.3% |
| 黄金流失 | 48 | -24 | -33.3% |

以基准（72 银行体系信心指数点）为参照，全额流动性支持为 96，差值为 96 − 72 = +24（银行体系信心指数点），相对变化为 (+24 ÷ 72) × 100% = 33.3%；黄金流失为 48，相对基准差值为 48 − 72 = -24（银行体系信心指数点），相对变化为 (-24 ÷ 72) × 100% = -33.3%。历史类比必须核对货币制度、央行资产负债表与信息传播速度；银行挤兑的机制相似，但金本位、存款保险和现代支付系统会改变挤兑速度与政策空间。

《比较视野下的货币与银行危机史》表中的数值和百分比是在银行体系信心指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把现代危机直接套用十九世纪“最后贷款人”剧本，或认为存款保险建立后银行挤兑已经消失。

比较危机时要核对银行资本、资产质量、杠杆、存款结构和政策反应顺序；相同事件标签下的制度差异，足以让复制旧政策的结论失效。 [4][5]

## 关联

- 先修：HIS-001（如何读经济史与思想史）；关联阅读：HIS-024（泡沫危机比较阅读）、HIS-027（泡沫比较：1637、1720、1929 与 2008）。

## 图解

下面三幅图依次给出《比较视野下的货币与银行危机史》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组银行体系信心指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="his-081-zh-1-title his-081-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="his-081-zh-1-title">比较视野下的货币与银行危机史 图 1</title>
    <desc id="his-081-zh-1-desc">图 1 展示《比较视野下的货币与银行危机史》的机制链：银行挤兑、金本位约束、最后贷款人、危机路径；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">银行挤兑</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">金本位约束</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">最后贷款人</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">危机路径</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">银行挤兑 → 金本位约束 → 最后贷款人 → 危机路径</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「银行挤兑」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="his-081-zh-2-title his-081-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="his-081-zh-2-title">比较视野下的货币与银行危机史 图 2</title>
    <desc id="his-081-zh-2-desc">图 2 为《比较视野下的货币与银行危机史》教学算例的情景对照：无央行支持 58、基准 72、全额流动性支持 96、黄金流失 48，单位 银行体系信心指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">无央行支持</text>
    <rect x="180" y="68" width="103" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="289" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">58</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="128" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="314" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">72</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">全额流动性支持</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">黄金流失</text>
    <rect x="180" y="200" width="85" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="271" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（58 / 72 / 96 / 48）。单位：银行体系信心指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="his-081-zh-3-title his-081-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="his-081-zh-3-title">比较视野下的货币与银行危机史 图 3</title>
    <desc id="his-081-zh-3-desc">图 3 复核《比较视野下的货币与银行危机史》教学算例的四个情景数值：无央行支持 58、基准 72、全额流动性支持 96、黄金流失 48，基准 72，单位 银行体系信心指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">58</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">无央行支持</text>
    <rect x="145" y="120" width="56" height="100" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="113" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">72</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">全额流动性</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">支持</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">黄金流失</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 72；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 72）。单位：银行体系信心指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「银行挤兑」到「危机路径」的关系写成条件链。若只看到「银行挤兑」改善就断言「危机路径」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「无央行支持」与「全额流动性支持」两种情景：金本位约束和最后贷款人分别如何变化，进而把危机路径推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（全额流动性支持）。** 本文算例给出无央行支持 58、基准 72、全额流动性支持 96、黄金流失 48（单位：银行体系信心指数点）。计算全额流动性支持相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（黄金流失）。** 计算黄金流失 48 与无央行支持 58 的差值和倍数（倍数保留两位小数），再计算黄金流失相对基准 72 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是Bank of England的《The Bank of England: history》。它能为本文关于「银行挤兑」或「金本位约束」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 58、72、96、48（无央行支持、基准、全额流动性支持、黄金流失；单位：银行体系信心指数点）。这些数字属于什么证据类型？如果一份报告写“黄金流失情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“历史类比必须核对货币制度、央行资产负债表与信息传播速度；银行挤兑的机制相似，但金本位、存款保险和现代支付系统会改变挤兑速度与政策空间。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 HIS-024《泡沫危机比较阅读》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「金本位约束→最后贷款人」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「危机路径」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“历史类比必须核对货币制度、央行资产负债表与信息传播速度；银行挤兑的机制相似，但金本位、存款保险和现代支付系统会改变挤兑速度与政策空间。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景黄金流失（48 银行体系信心指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「银行挤兑」→「金本位约束」→「最后贷款人」→「危机路径」；若「金本位约束」或「最后贷款人」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「无央行支持」情景下，金本位约束与最后贷款人的组合使危机路径为 58（银行体系信心指数点）；在「全额流动性支持」情景下二者改善，危机路径升至 96。若金本位约束被外部制度或价格因素抵消，或最后贷款人无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 72 = +24（银行体系信心指数点）；相对变化 (+24 ÷ 72) × 100% = 33.3%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 58 = -10（银行体系信心指数点）；倍数 48 ÷ 58 ≈ 0.83；相对基准 (48 − 72) ÷ 72 × 100% = -33.3%。四个情景中最低的是黄金流失（48），最高的是全额流动性支持（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「银行挤兑」「金本位约束」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「最后贷款人」到「危机路径」的因果链，教学算例 72 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 72 与偏离，不是官方统计或预测。应改为“按银行体系信心指数点口径构造的教学情景：黄金流失取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（危机路径）；②单位（银行体系信心指数点）与基准情景（基准，基准值 72）；③四个情景标签及取值（无央行支持、基准、全额流动性支持、黄金流失）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「银行挤兑」之外的外部冲击同时改变了「金本位约束」与「危机路径」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「最后贷款人」的度量失真。可检验含义：控制外部冲击或更换数据口径后，危机路径的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「金本位约束」和「最后贷款人」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的银行体系信心指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「金本位约束」的运作方式是否相同；②「最后贷款人」的约束、成本或制度条件是否可比；③银行体系信心指数点等统计口径与基准（72）是否一致。条件假设示例：若上述三项条件成立，则“历史类比必须核对货币制度、央行资产负债表与信息传播速度；银行挤兑的机制相似，但金本位、存款保险和现代支付系统会改变挤兑速度与政策空间。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（银行体系信心指数点）、基准（基准，基准值 72）与四个情景标签；③独立复算差值和百分比（如 96 − 72 = +24，33.3%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] The Bank of England: history（Bank of England） | 核对「银行挤兑」与「金本位约束」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Stock Market Crash of 1929（Federal Reserve Bank of St. Louis） | 核对「金本位约束」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] The Great Recession（Federal Reserve Bank of St. Louis） | 核对「最后贷款人」到「危机路径」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] NBER Working Papers and History（NBER） | 提供「危机路径」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Net acquisition of financial assets (% of GDP) — World Development Indicators（World Bank） | 补充「银行挤兑」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《比较视野下的货币与银行危机史》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-HIS-017-01"></div>

## 来源

1. Bank of England. *The Bank of England: history*. Bank of England. <https://www.bankofengland.co.uk/about/history>（访问日期：2026-12-22）
2. Federal Reserve History. *Stock Market Crash of 1929*. Federal Reserve Bank of St. Louis. <https://www.federalreservehistory.org/essays/stock-market-crash-of-1929>（访问日期：2026-12-22）
3. Federal Reserve History. *The Great Recession*. Federal Reserve Bank of St. Louis. <https://www.federalreservehistory.org/essays/great-recession-of-200709>（访问日期：2026-12-22）
4. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/>（访问日期：2026-12-22）
5. World Bank. *Net acquisition of financial assets (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.AST.TOTL.GD.ZS>（访问日期：2026-12-22）
