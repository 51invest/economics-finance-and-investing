---
lang: zh-CN
title: "外部效度、可迁移性与异质性处理效应"
slug: external-validity-transportability-heterogeneous-effects-2026
summary: "一个实验或准实验在特定样本中有效，不意味着换到另一人群、地区或时期仍然有效。"
---

## 定义

一个实验或准实验在特定样本中有效，不意味着换到另一人群、地区或时期仍然有效。本文解释外部效度与统计概括的区别、异质性处理效应的识别，以及如何用可观测特征与机制把结论迁移到新场景。

本文重点考察「外部效度」「可迁移性」与「异质性处理效应」展开之间的相互牵动。内部效度回答“在这个样本里因果效应是多少”，外部效度问“换一个环境是否仍成立”；随机化保证前者，却不会自动让样本代表全国、其他行业或未来。 [1][2]

## 直觉

一个在特定样本里有效的实验结论，换到别的城市、人群或时期未必成立，因为处理效应通常因人因时而异。要判断能推广到哪里，先要弄清机制在什么条件下成立，再比较目标环境与实验环境在可观测特征上的差异；在多个场景重复验证，比只在一个样本里追求内部有效更有说服力。

## 正式表达

把本文关系写成条件函数可记为：外部效度 = F（内部效度，异质性处理效应，可观测特征；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 样本内有效/基准/机制+多场景/外部失效（66/78/96/52 可迁移性指数点）只用于演示这一关系，不是实测数据。

## 适用条件

可迁移性依赖目标场景的数据覆盖和结构稳定性；若存在一般均衡效应、溢出或长期行为适应，局部实验效应不能简单外推。

处理效应常随年龄、收入、制度、风险和基线水平变化，平均效应会掩盖群体差异；子组分析需要预注册、多重检验校正和足够样本，否则容易发现偶然异质性。 [2][3]

## 例子与计算

一个实验在特定样本内有效，不代表换人群、地区或时期仍有效。若只报告样本平均处理效应、不说明机制和异质性，可迁移性指数为 66；基准为 78；当识别了异质性处理效应、用可观测特征与机制解释，并在多个场景验证时达到 96；若目标人群的处理效应决定因素完全不同，指数降到 52。随机化保证内部效度，不会自动带来代表性。

| 情景 | 数值（可迁移性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 样本内有效 | 66 | -12 | -15.4% |
| 基准 | 78 | 0 | 0.0% |
| 机制+多场景 | 96 | +18 | 23.1% |
| 外部失效 | 52 | -26 | -33.3% |

以基准（78 可迁移性指数点）为参照，机制+多场景为 96，差值为 96 − 78 = +18（可迁移性指数点），相对变化为 (+18 ÷ 78) × 100% = 23.1%；外部失效为 52，相对基准差值为 52 − 78 = -26（可迁移性指数点），相对变化为 (-26 ÷ 78) × 100% = -33.3%。讨论外部效度要说明目标人群、效应异质性来源与制度条件；把实验结论迁移到新场景前，应先列出处理效应可能改变的关键变量并做验证。

《外部效度、可迁移性与异质性处理效应》表中的数值和百分比是在可迁移性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把实验室或单一地区的显著结果直接写成普遍规律，或把统计显著当作效应可迁移的证明。

向新场景迁移需要明确目标人群、处理版本与实施条件，用可观测协变量重加权或建模效应异质性，并检验机制是否仍然成立；若机制依赖的中间条件改变，原效应不应直接套用。 [4][5]

## 关联

- 先修：RES-001（数据单位与统计口径）；关联阅读：RES-024（证据等级与研究报告）、RES-034（研究阅读与写作：问题、证据与复现）。

## 图解

下面三幅图依次给出《外部效度、可迁移性与异质性处理效应》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组可迁移性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-082-zh-1-title res-082-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-082-zh-1-title">外部效度、可迁移性与异质性处理效应 图 1</title>
    <desc id="res-082-zh-1-desc">图 1 展示《外部效度、可迁移性与异质性处理效应》的机制链：内部效度、异质性处理效应、可观测特征、外部效度；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">内部效度</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">异质性处理效应</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">可观测特征</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">外部效度</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">内部效度 → 异质性处理效应 → 可观测特征 → 外部效度</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「内部效度」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-082-zh-2-title res-082-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-082-zh-2-title">外部效度、可迁移性与异质性处理效应 图 2</title>
    <desc id="res-082-zh-2-desc">图 2 为《外部效度、可迁移性与异质性处理效应》教学算例的情景对照：样本内有效 66、基准 78、机制+多场景 96、外部失效 52，单位 可迁移性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">样本内有效</text>
    <rect x="180" y="68" width="117" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="303" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">66</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="138" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="324" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">78</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">过程+多场景</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">外部失效</text>
    <rect x="180" y="200" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="278" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">52</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（66 / 78 / 96 / 52）。单位：可迁移性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-082-zh-3-title res-082-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-082-zh-3-title">外部效度、可迁移性与异质性处理效应 图 3</title>
    <desc id="res-082-zh-3-desc">图 3 复核《外部效度、可迁移性与异质性处理效应》教学算例的四个情景数值：样本内有效 66、基准 78、机制+多场景 96、外部失效 52，基准 78，单位 可迁移性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="142" width="56" height="78" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="135" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">66</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">样本内有效</text>
    <rect x="145" y="109" width="56" height="111" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="102" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">78</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">过程+多场</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">景</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">52</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">外部失效</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 78；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 78）。单位：可迁移性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「内部效度」到「外部效度」的关系写成条件链。若只看到「内部效度」改善就断言「外部效度」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「样本内有效」与「机制+多场景」两种情景：异质性处理效应和可观测特征分别如何变化，进而把外部效度推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（机制+多场景）。** 本文算例给出样本内有效 66、基准 78、机制+多场景 96、外部失效 52（单位：可迁移性指数点）。计算机制+多场景相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（外部失效）。** 计算外部失效 52 与样本内有效 66 的差值和倍数（倍数保留两位小数），再计算外部失效相对基准 78 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax的《Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms》。它能为本文关于「内部效度」或「异质性处理效应」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 66、78、96、52（样本内有效、基准、机制+多场景、外部失效；单位：可迁移性指数点）。这些数字属于什么证据类型？如果一份报告写“外部失效情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“讨论外部效度要说明目标人群、效应异质性来源与制度条件；把实验结论迁移到新场景前，应先列出处理效应可能改变的关键变量并做验证。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-024《证据等级与研究报告》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「异质性处理效应→可观测特征」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「外部效度」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“讨论外部效度要说明目标人群、效应异质性来源与制度条件；把实验结论迁移到新场景前，应先列出处理效应可能改变的关键变量并做验证。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景外部失效（52 可迁移性指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「内部效度」→「异质性处理效应」→「可观测特征」→「外部效度」；若「异质性处理效应」或「可观测特征」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「样本内有效」情景下，异质性处理效应与可观测特征的组合使外部效度为 66（可迁移性指数点）；在「机制+多场景」情景下二者改善，外部效度升至 96。若异质性处理效应被外部制度或价格因素抵消，或可观测特征无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 78 = +18（可迁移性指数点）；相对变化 (+18 ÷ 78) × 100% = 23.1%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 52 − 66 = -14（可迁移性指数点）；倍数 52 ÷ 66 ≈ 0.79；相对基准 (52 − 78) ÷ 78 × 100% = -33.3%。四个情景中最低的是外部失效（52），最高的是机制+多场景（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「内部效度」「异质性处理效应」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「可观测特征」到「外部效度」的因果链，教学算例 78 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 78 与偏离，不是官方统计或预测。应改为“按可迁移性指数点口径构造的教学情景：外部失效取 52”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（外部效度）；②单位（可迁移性指数点）与基准情景（基准，基准值 78）；③四个情景标签及取值（样本内有效、基准、机制+多场景、外部失效）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「内部效度」之外的外部冲击同时改变了「异质性处理效应」与「外部效度」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「可观测特征」的度量失真。可检验含义：控制外部冲击或更换数据口径后，外部效度的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「异质性处理效应」和「可观测特征」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的可迁移性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「异质性处理效应」的运作方式是否相同；②「可观测特征」的约束、成本或制度条件是否可比；③可迁移性指数点等统计口径与基准（78）是否一致。条件假设示例：若上述三项条件成立，则“讨论外部效度要说明目标人群、效应异质性来源与制度条件；把实验结论迁移到新场景前，应先列出处理效应可能改变的关键变量并做验证。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（可迁移性指数点）、基准（基准，基准值 78）与四个情景标签；③独立复算差值和百分比（如 96 − 78 = +18，23.1%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms（OpenStax） | 核对「内部效度」与「异质性处理效应」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] NBER Working Papers and History（NBER） | 核对「异质性处理效应」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] OECD data（OECD） | 核对「可观测特征」到「外部效度」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] World Bank Open Data（World Bank） | 提供「外部效度」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction（International Monetary Fund） | 补充「内部效度」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《外部效度、可迁移性与异质性处理效应》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-RES-009-02"></div>

## 来源

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/1-1-definitions-of-statistics-probability-and-key-terms>（访问日期：2026-12-22）
2. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/>（访问日期：2026-12-22）
3. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-12-22）
4. World Bank. *World Bank Open Data*. World Bank. <https://data.worldbank.org/>（访问日期：2026-12-22）
5. International Monetary Fund. *Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction*. International Monetary Fund. <https://dsbb.imf.org/sdds/introduction>（访问日期：2026-12-22）
