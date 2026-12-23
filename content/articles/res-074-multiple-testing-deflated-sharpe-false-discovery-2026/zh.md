---
lang: zh-CN
title: "多重检验、去偏夏普比率与错误发现"
slug: multiple-testing-deflated-sharpe-false-discovery-2026
summary: "尝试足够多的策略、参数和样本，总能找到一个夏普比率漂亮的回测，这并不等于发现了真实 alpha。"
---

## 定义

尝试足够多的策略、参数和样本，总能找到一个夏普比率漂亮的回测，这并不等于发现了真实 alpha。本文解释多重检验如何抬高最佳结果，介绍去偏夏普比率、错误发现率和预注册等校正思路。

本文重点考察「多重检验」「去偏夏普比率」与「错误发现」展开之间的相互牵动。当研究者比较多个策略或同一策略的多个参数时，最大夏普比率会随试验次数上升；若不记录试验数量并校正，显著性检验会把数据挖掘误报为发现。 [1][2]

## 直觉

研究者在同一份数据上试了几十种策略，挑出夏普比率最高的那个，看起来很漂亮。但如果每次测试都有偶然成功的概率，试得越多，纯靠运气冒出来的“发现”就越多；不做多重检验校正，就会把假信号当技能。预注册假设、记录全部试验次数，再用夏普比率调整或错误发现率控制，才能评估发现的可信度。

## 正式表达

把本文关系写成条件函数可记为：错误发现 = F（试验次数，最大夏普比，多重检验校正；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 未校正/基准/预注册校正/数据挖掘（58/74/96/46 可信发现指数点）只用于演示这一关系，不是实测数据。

## 适用条件

未报告全部试验时，校正仍会低估多重性；不同资产、频率和策略族之间不能简单合并试验次数，金融收益的厚尾和序列相关也会影响显著性。

去偏夏普比率根据收益率偏度、峰度、样本长度和试验次数调整门槛；它能提醒最佳结果有多少来自选择效应，但仍依赖试验数量记录和收益分布假设。 [2][3]

## 例子与计算

假设研究者测试了 50 个策略变体，挑出夏普比率 1.8 的一个。若不记录试验次数、直接检验显著性，可信发现指数为 46；只做简单折半校正为 58；基准为 74；事先预注册少量假设并用去偏夏普比或错误发现率校正后为 96。尝试次数越多，最大夏普比越容易由运气产生。

| 情景 | 数值（可信发现指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 未校正 | 58 | -16 | -21.6% |
| 基准 | 74 | 0 | 0.0% |
| 预注册校正 | 96 | +22 | 29.7% |
| 数据挖掘 | 46 | -28 | -37.8% |

以基准（74 可信发现指数点）为参照，预注册校正为 96，差值为 96 − 74 = +22（可信发现指数点），相对变化为 (+22 ÷ 74) × 100% = 29.7%；数据挖掘为 46，相对基准差值为 46 − 74 = -28（可信发现指数点），相对变化为 (-28 ÷ 74) × 100% = -37.8%。报告策略发现时要披露试验次数、参数网格与样本切分；去偏夏普比、错误发现率和预注册都是把“最佳回测”还原为可检验证据的方法。

《多重检验、去偏夏普比率与错误发现》表中的数值和百分比是在可信发现指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把单一回测的高夏普比率当作策略有效证据，或把样本内参数扫描的最优点当成可交易信号。

更稳健的做法是预注册主假设、报告全部试验和失败结果、保留真正未查看的测试集，并在新样本或新市场复现；只有多重检验、样本外和机制解释同时过关，结果才值得进一步投入。 [4][5]

## 关联

- 先修：RES-001（数据单位与统计口径）；关联阅读：RES-020（回测与前视偏差）、RES-021（幸存者偏差与交易成本）。

## 图解

下面三幅图依次给出《多重检验、去偏夏普比率与错误发现》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组可信发现指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-074-zh-1-title res-074-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-074-zh-1-title">多重检验、去偏夏普比率与错误发现 图 1</title>
    <desc id="res-074-zh-1-desc">图 1 展示《多重检验、去偏夏普比率与错误发现》的机制链：试验次数、最大夏普比、多重检验校正、错误发现；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">试验次数</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">最大夏普比</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">多重检验校正</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">错误发现</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">试验次数 → 最大夏普比 → 多重检验校正 → 错误发现</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「试验次数」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-074-zh-2-title res-074-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-074-zh-2-title">多重检验、去偏夏普比率与错误发现 图 2</title>
    <desc id="res-074-zh-2-desc">图 2 为《多重检验、去偏夏普比率与错误发现》教学算例的情景对照：未校正 58、基准 74、预注册校正 96、数据挖掘 46，单位 可信发现指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">未校正</text>
    <rect x="180" y="68" width="103" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="289" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">58</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="131" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="317" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">74</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">预注册校正</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">数据挖掘</text>
    <rect x="180" y="200" width="81" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="267" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（58 / 74 / 96 / 46）。单位：可信发现指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-074-zh-3-title res-074-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-074-zh-3-title">多重检验、去偏夏普比率与错误发现 图 3</title>
    <desc id="res-074-zh-3-desc">图 3 复核《多重检验、去偏夏普比率与错误发现》教学算例的四个情景数值：未校正 58、基准 74、预注册校正 96、数据挖掘 46，基准 74，单位 可信发现指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="151" width="56" height="69" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="144" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">58</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">未校正</text>
    <rect x="145" y="113" width="56" height="107" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="106" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">74</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">预注册校正</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">数据挖掘</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 74；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 74）。单位：可信发现指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「试验次数」到「错误发现」的关系写成条件链。若只看到「试验次数」改善就断言「错误发现」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「未校正」与「预注册校正」两种情景：最大夏普比和多重检验校正分别如何变化，进而把错误发现推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（预注册校正）。** 本文算例给出未校正 58、基准 74、预注册校正 96、数据挖掘 46（单位：可信发现指数点）。计算预注册校正相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（数据挖掘）。** 计算数据挖掘 46 与未校正 58 的差值和倍数（倍数保留两位小数），再计算数据挖掘相对基准 74 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax的《Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms》。它能为本文关于「试验次数」或「最大夏普比」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 58、74、96、46（未校正、基准、预注册校正、数据挖掘；单位：可信发现指数点）。这些数字属于什么证据类型？如果一份报告写“数据挖掘情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“报告策略发现时要披露试验次数、参数网格与样本切分；去偏夏普比、错误发现率和预注册都是把“最佳回测”还原为可检验证据的方法。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-020《回测与前视偏差》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「最大夏普比→多重检验校正」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「错误发现」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“报告策略发现时要披露试验次数、参数网格与样本切分；去偏夏普比、错误发现率和预注册都是把“最佳回测”还原为可检验证据的方法。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景数据挖掘（46 可信发现指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「试验次数」→「最大夏普比」→「多重检验校正」→「错误发现」；若「最大夏普比」或「多重检验校正」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「未校正」情景下，最大夏普比与多重检验校正的组合使错误发现为 58（可信发现指数点）；在「预注册校正」情景下二者改善，错误发现升至 96。若最大夏普比被外部制度或价格因素抵消，或多重检验校正无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 74 = +22（可信发现指数点）；相对变化 (+22 ÷ 74) × 100% = 29.7%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 46 − 58 = -12（可信发现指数点）；倍数 46 ÷ 58 ≈ 0.79；相对基准 (46 − 74) ÷ 74 × 100% = -37.8%。四个情景中最低的是数据挖掘（46），最高的是预注册校正（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「试验次数」「最大夏普比」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「多重检验校正」到「错误发现」的因果链，教学算例 74 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 74 与偏离，不是官方统计或预测。应改为“按可信发现指数点口径构造的教学情景：数据挖掘取 46”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（错误发现）；②单位（可信发现指数点）与基准情景（基准，基准值 74）；③四个情景标签及取值（未校正、基准、预注册校正、数据挖掘）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「试验次数」之外的外部冲击同时改变了「最大夏普比」与「错误发现」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「多重检验校正」的度量失真。可检验含义：控制外部冲击或更换数据口径后，错误发现的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「最大夏普比」和「多重检验校正」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的可信发现指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「最大夏普比」的运作方式是否相同；②「多重检验校正」的约束、成本或制度条件是否可比；③可信发现指数点等统计口径与基准（74）是否一致。条件假设示例：若上述三项条件成立，则“报告策略发现时要披露试验次数、参数网格与样本切分；去偏夏普比、错误发现率和预注册都是把“最佳回测”还原为可检验证据的方法。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（可信发现指数点）、基准（基准，基准值 74）与四个情景标签；③独立复算差值和百分比（如 96 − 74 = +22，29.7%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms（OpenStax） | 核对「试验次数」与「最大夏普比」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Engineering Statistics Handbook（NIST） | 核对「最大夏普比」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot（National Institute of Standards and Technology） | 核对「多重检验校正」到「错误发现」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] NBER Working Papers and History（NBER） | 提供「错误发现」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] OECD data（OECD） | 补充「试验次数」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《多重检验、去偏夏普比率与错误发现》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-RES-010-01"></div>

## 来源

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/1-1-definitions-of-statistics-probability-and-key-terms>（访问日期：2026-12-22）
2. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-12-22）
3. National Institute of Standards and Technology; SEMATECH. *NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33q.htm>（访问日期：2026-12-22）
4. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/>（访问日期：2026-12-22）
5. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-12-22）
