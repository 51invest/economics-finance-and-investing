---
lang: zh-CN
title: "银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款"
slug: bank-liquidity-risk-deposit-runs-2026
summary: "银行用短期存款支持长期资产，正常的期限转换依赖信心和流动性缓冲。"
---

## 定义

银行用短期存款支持长期资产，正常的期限转换依赖信心和流动性缓冲。本文区分偿付能力不足与流动性错配，解释挤兑为何可以自我实现、数字银行如何加速提款，以及公共流动性与存款保险的作用边界。

本文重点考察「流动性风险」「存款挤兑」与「资产折价」展开之间的相互牵动。按面值随时可取的活期存款与不流动的长期贷款之间存在结构性错配；当足够多存款人同时提款，即使资产长期价值充足，银行也可能被迫出售资产或无法即时兑付。 [1][2]

## 直觉

银行用短期存款支持长期贷款，平时每天只有少数人取钱，银行总能应付。可一旦传言引发信心危机，所有储户同时上门，银行就被迫折价卖资产，原本有偿付能力的机构也可能倒下。存款保险和高质量流动性缓冲的作用，就是在挤兑发生时把这种自我实现的风险拦下来。

## 正式表达

把本文关系写成条件函数可记为：资产折价 = F（期限错配，信心冲击，存款挤兑；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 正常提款/基准/保险+流动性缓冲/数字挤兑（82/68/96/44 流动性韧性指数点）只用于演示这一关系，不是实测数据。

## 适用条件

银行资产负债结构、存款保险上限和抵押品规则各异；批发融资占比高的银行对同业市场更敏感，不能只用零售存款比例判断韧性。

挤兑可以自我实现：如果每个存款人相信别人不会先跑，留下是较优选择；一旦预期改变，先跑成为个体理性行为，数字银行与社交媒体让协调和传播速度更快。 [2][3]

## 例子与计算

假设银行用短期存款支持长期贷款。正常提款情形下流动性韧性指数为 82；基准为 68；当存款保险和充足的高质量流动性资产覆盖压力提款时升至 96；若手机银行使提款在数小时内集中发生、可立即变现资产不足，则降到 44。流动性风险与偿付能力不足不同：资产长期价值充足也可能因无法即时变现而失败。

| 情景 | 数值（流动性韧性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 正常提款 | 82 | +14 | 20.6% |
| 基准 | 68 | 0 | 0.0% |
| 保险+流动性缓冲 | 96 | +28 | 41.2% |
| 数字挤兑 | 44 | -24 | -35.3% |

以基准（68 流动性韧性指数点）为参照，保险+流动性缓冲为 96，差值为 96 − 68 = +28（流动性韧性指数点），相对变化为 (+28 ÷ 68) × 100% = 41.2%；数字挤兑为 44，相对基准差值为 44 − 68 = -24（流动性韧性指数点），相对变化为 (-24 ÷ 68) × 100% = -35.3%。挤兑可以因信心自我实现，公共流动性支持与存款保险能阻断协调失败，但前提是区分偿付能力风险与暂时流动性短缺，并设定抵押品和退出边界。

《银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款》表中的数值和百分比是在流动性韧性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把银行流动性紧张都归因于资不抵债，或认为存款保险可以消除一切挤兑风险。

流动性覆盖率、高质量流动性资产、压力测试和央行抵押品安排提供缓冲，但央行最后贷款需要合格抵押品与偿付能力评估；存款保险减少小额挤兑，却不覆盖所有批发融资和未保险存款。 [4][5]

## 关联

- 先修：FIN-001（货币的职能）；关联阅读：FIN-003（银行资产负债表）、FIN-004（存款贷款与信用创造）。

## 图解

下面三幅图依次给出《银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组流动性韧性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="fin-085-zh-1-title fin-085-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-085-zh-1-title">银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款 图 1</title>
    <desc id="fin-085-zh-1-desc">图 1 展示《银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款》的机制链：期限错配、信心冲击、存款挤兑、资产折价；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">期限错配</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">信心冲击</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">存款挤兑</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">资产折价</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">期限错配 → 信心冲击 → 存款挤兑 → 资产折价</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「期限错配」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-085-zh-2-title fin-085-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-085-zh-2-title">银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款 图 2</title>
    <desc id="fin-085-zh-2-desc">图 2 为《银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款》教学算例的情景对照：正常提款 82、基准 68、保险+流动性缓冲 96、数字挤兑 44，单位 流动性韧性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">正常提款</text>
    <rect x="180" y="68" width="145" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="331" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">82</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="120" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="306" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">68</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">保险+流动性缓冲</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">数字挤兑</text>
    <rect x="180" y="200" width="78" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="264" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">44</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（82 / 68 / 96 / 44）。单位：流动性韧性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-085-zh-3-title fin-085-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-085-zh-3-title">银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款 图 3</title>
    <desc id="fin-085-zh-3-desc">图 3 复核《银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款》教学算例的四个情景数值：正常提款 82、基准 68、保险+流动性缓冲 96、数字挤兑 44，基准 68，单位 流动性韧性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="92" width="56" height="128" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="85" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">82</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">正常提款</text>
    <rect x="145" y="125" width="56" height="95" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="118" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">保险+流动</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">性缓冲</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">44</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">数字挤兑</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 68；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 68）。单位：流动性韧性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「期限错配」到「资产折价」的关系写成条件链。若只看到「期限错配」改善就断言「资产折价」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「正常提款」与「保险+流动性缓冲」两种情景：信心冲击和存款挤兑分别如何变化，进而把资产折价推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（保险+流动性缓冲）。** 本文算例给出正常提款 82、基准 68、保险+流动性缓冲 96、数字挤兑 44（单位：流动性韧性指数点）。计算保险+流动性缓冲相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（数字挤兑）。** 计算数字挤兑 44 与正常提款 82 的差值和倍数（倍数保留两位小数），再计算数字挤兑相对基准 68 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是Board of Governors of the Federal Reserve System的《Assets and Liabilities of Commercial Banks in the United States (H.8)》。它能为本文关于「期限错配」或「信心冲击」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 82、68、96、44（正常提款、基准、保险+流动性缓冲、数字挤兑；单位：流动性韧性指数点）。这些数字属于什么证据类型？如果一份报告写“数字挤兑情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“挤兑可以因信心自我实现，公共流动性支持与存款保险能阻断协调失败，但前提是区分偿付能力风险与暂时流动性短缺，并设定抵押品和退出边界。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 FIN-003《银行资产负债表》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「信心冲击→存款挤兑」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「资产折价」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“挤兑可以因信心自我实现，公共流动性支持与存款保险能阻断协调失败，但前提是区分偿付能力风险与暂时流动性短缺，并设定抵押品和退出边界。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景数字挤兑（44 流动性韧性指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「期限错配」→「信心冲击」→「存款挤兑」→「资产折价」；若「信心冲击」或「存款挤兑」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「正常提款」情景下，信心冲击与存款挤兑的组合使资产折价为 82（流动性韧性指数点）；在「保险+流动性缓冲」情景下二者改善，资产折价升至 96。若信心冲击被外部制度或价格因素抵消，或存款挤兑无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 68 = +28（流动性韧性指数点）；相对变化 (+28 ÷ 68) × 100% = 41.2%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 44 − 82 = -38（流动性韧性指数点）；倍数 44 ÷ 82 ≈ 0.54；相对基准 (44 − 68) ÷ 68 × 100% = -35.3%。四个情景中最低的是数字挤兑（44），最高的是保险+流动性缓冲（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「期限错配」「信心冲击」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「存款挤兑」到「资产折价」的因果链，教学算例 68 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 68 与偏离，不是官方统计或预测。应改为“按流动性韧性指数点口径构造的教学情景：数字挤兑取 44”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（资产折价）；②单位（流动性韧性指数点）与基准情景（基准，基准值 68）；③四个情景标签及取值（正常提款、基准、保险+流动性缓冲、数字挤兑）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「期限错配」之外的外部冲击同时改变了「信心冲击」与「资产折价」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「存款挤兑」的度量失真。可检验含义：控制外部冲击或更换数据口径后，资产折价的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「信心冲击」和「存款挤兑」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的流动性韧性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「信心冲击」的运作方式是否相同；②「存款挤兑」的约束、成本或制度条件是否可比；③流动性韧性指数点等统计口径与基准（68）是否一致。条件假设示例：若上述三项条件成立，则“挤兑可以因信心自我实现，公共流动性支持与存款保险能阻断协调失败，但前提是区分偿付能力风险与暂时流动性短缺，并设定抵押品和退出边界。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（流动性韧性指数点）、基准（基准，基准值 68）与四个情景标签；③独立复算差值和百分比（如 96 − 68 = +28，41.2%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Assets and Liabilities of Commercial Banks in the United States (H.8)（Board of Governors of the Federal Reserve System） | 核对「期限错配」与「信心冲击」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] H.4.1 Factors Affecting Reserve Balances（Board of Governors of the Federal Reserve System） | 核对「信心冲击」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] What is collateral?（European Central Bank） | 核对「存款挤兑」到「资产折价」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Deposit Insurance（FDIC） | 提供「资产折价」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] BIS statistics（BIS） | 补充「期限错配」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-FIN-027-01"></div>

## 来源

1. Board of Governors of the Federal Reserve System. *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h8/current/default.htm>（访问日期：2026-12-22）
2. Board of Governors of the Federal Reserve System. *H.4.1 Factors Affecting Reserve Balances*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h41/current/default.htm>（访问日期：2026-12-22）
3. European Central Bank. *What is collateral?*. European Central Bank. <https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/collateral.en.html>（访问日期：2026-12-22）
4. Federal Deposit Insurance Corporation. *Deposit Insurance*. FDIC. <https://www.fdic.gov/resources/deposit-insurance/>（访问日期：2026-12-22）
5. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-12-22）
