---
lang: zh-CN
title: "多期双重差分与交错采纳：识别、偏误与稳健估计"
slug: difference-in-differences-staggered-adoption-2026
summary: "不同地区在不同时间实施政策时，传统双向固定效应回归可能把已处理组当作对照组，产生负权重和偏误。"
---

## 定义

不同地区在不同时间实施政策时，传统双向固定效应回归可能把已处理组当作对照组，产生负权重和偏误。本文解释交错双重差分的因果识别条件、如何诊断偏误，以及事件研究与新估计量的用途。

本文重点考察「双重差分」「交错采纳」与「处理效应异质性」展开之间的相互牵动。双重差分识别的是处理前后组间变化趋势差，在平行趋势成立且处理前没有预期效应时，简单两期模型才能解释为平均处理效应；交错采纳会让加权方式变得复杂。 [1][2]

## 直觉

很多政策在不同地区先后实施，研究者想用多期双重差分比较处理组和对照组。但如果已经实施政策的地区还被当成对照组，或者处理效应随时间变化，简单回归会给出负权重，甚至把真实的负效应算成正的。做交错采纳研究要画事件研究图检查平行趋势，并用对异质性稳健的估计方法。

## 正式表达

把本文关系写成条件函数可记为：稳健估计 = F（政策采纳时点，处理组对照，趋势与异质性；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 负权重偏误/基准/事件研究检验/平行趋势失败（62/76/96/54 识别可信度指数点）只用于演示这一关系，不是实测数据。

## 适用条件

交错政策常伴随同时发生的地方改革和选择进入，平行趋势不可直接检验；估计结果对对照池和处理时点定义敏感，不能无条件外推。

双向固定效应在效应随时间变化且组别异构时，会把早期处理组用于识别后期效应，产生负权重；事件研究图、队列处理和 Sun–Abraham 或 Callaway–Sant’Anna 等估计量可帮助诊断和修正。 [2][3]

## 例子与计算

多地区在不同年份实施政策时，若直接把已处理组当对照，双向固定效应估计可能产生负权重。未处理这种异质性时，识别可信度指数为 62；基准为 76；用事件研究检查预期效应、改用对异质性稳健的估计量后达到 96；若处理前趋势已经分化，指数降到 54。平行趋势无法由单个 p 值证明，需要图形与安慰剂支持。

| 情景 | 数值（识别可信度指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 负权重偏误 | 62 | -14 | -18.4% |
| 基准 | 76 | 0 | 0.0% |
| 事件研究检验 | 96 | +20 | 26.3% |
| 平行趋势失败 | 54 | -22 | -28.9% |

以基准（76 识别可信度指数点）为参照，事件研究检验为 96，差值为 96 − 76 = +20（识别可信度指数点），相对变化为 (+20 ÷ 76) × 100% = 26.3%；平行趋势失败为 54，相对基准差值为 54 − 76 = -22（识别可信度指数点），相对变化为 (-22 ÷ 76) × 100% = -28.9%。交错双重差分要先画事件研究图、报告队列异质性并采用稳健估计量；敏感性与安慰剂检验应围绕识别假设设计，而不是只换控制变量。

《多期双重差分与交错采纳：识别、偏误与稳健估计》表中的数值和百分比是在识别可信度指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

用双向固定效应跑出显著系数就宣布因果，或把所有未处理单元都当成稳定对照组。

稳健结论需要检查平行趋势、预期效应、溢出、样本组成变化和面板不平衡，并用安慰剂检验、替换对照组和不同方法交叉验证；显著并不自动说明内部有效。 [4][5]

## 关联

- 先修：RES-001（数据单位与统计口径）；关联阅读：RES-014（控制变量与混杂）、RES-015（因果关系与识别）。

## 图解

下面三幅图依次给出《多期双重差分与交错采纳：识别、偏误与稳健估计》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组识别可信度指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-077-zh-1-title res-077-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-077-zh-1-title">多期双重差分与交错采纳：识别、偏误与稳健估计 图 1</title>
    <desc id="res-077-zh-1-desc">图 1 展示《多期双重差分与交错采纳：识别、偏误与稳健估计》的机制链：政策采纳时点、处理组对照、趋势与异质性、稳健估计；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">政策采纳时点</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">处理组参照</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">趋势与异质性</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">稳健估计</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">政策采纳时点 → 处理组参照 → 趋势与异质性 → 稳健估计</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「政策采纳时点」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-077-zh-2-title res-077-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-077-zh-2-title">多期双重差分与交错采纳：识别、偏误与稳健估计 图 2</title>
    <desc id="res-077-zh-2-desc">图 2 为《多期双重差分与交错采纳：识别、偏误与稳健估计》教学算例的情景对照：负权重偏误 62、基准 76、事件研究检验 96、平行趋势失败 54，单位 识别可信度指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">负权重偏误</text>
    <rect x="180" y="68" width="110" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="296" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="135" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="321" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">76</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">事件研究检验</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">平行趋势失败</text>
    <rect x="180" y="200" width="96" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="282" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">54</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（62 / 76 / 96 / 54）。单位：识别可信度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-077-zh-3-title res-077-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-077-zh-3-title">多期双重差分与交错采纳：识别、偏误与稳健估计 图 3</title>
    <desc id="res-077-zh-3-desc">图 3 复核《多期双重差分与交错采纳：识别、偏误与稳健估计》教学算例的四个情景数值：负权重偏误 62、基准 76、事件研究检验 96、平行趋势失败 54，基准 76，单位 识别可信度指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="157" width="56" height="63" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="150" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">负权重偏误</text>
    <rect x="145" y="117" width="56" height="103" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="110" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">76</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">事件研究检</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">验</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">54</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">平行趋势失</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">败</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 76；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 76）。单位：识别可信度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「政策采纳时点」到「稳健估计」的关系写成条件链。若只看到「政策采纳时点」改善就断言「稳健估计」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「负权重偏误」与「事件研究检验」两种情景：处理组对照和趋势与异质性分别如何变化，进而把稳健估计推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（事件研究检验）。** 本文算例给出负权重偏误 62、基准 76、事件研究检验 96、平行趋势失败 54（单位：识别可信度指数点）。计算事件研究检验相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（平行趋势失败）。** 计算平行趋势失败 54 与负权重偏误 62 的差值和倍数（倍数保留两位小数），再计算平行趋势失败相对基准 76 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax的《Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms》。它能为本文关于「政策采纳时点」或「处理组对照」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 62、76、96、54（负权重偏误、基准、事件研究检验、平行趋势失败；单位：识别可信度指数点）。这些数字属于什么证据类型？如果一份报告写“平行趋势失败情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“交错双重差分要先画事件研究图、报告队列异质性并采用稳健估计量；敏感性与安慰剂检验应围绕识别假设设计，而不是只换控制变量。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-014《控制变量与混杂》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「处理组对照→趋势与异质性」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「稳健估计」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“交错双重差分要先画事件研究图、报告队列异质性并采用稳健估计量；敏感性与安慰剂检验应围绕识别假设设计，而不是只换控制变量。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景平行趋势失败（54 识别可信度指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「政策采纳时点」→「处理组对照」→「趋势与异质性」→「稳健估计」；若「处理组对照」或「趋势与异质性」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「负权重偏误」情景下，处理组对照与趋势与异质性的组合使稳健估计为 62（识别可信度指数点）；在「事件研究检验」情景下二者改善，稳健估计升至 96。若处理组对照被外部制度或价格因素抵消，或趋势与异质性无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 76 = +20（识别可信度指数点）；相对变化 (+20 ÷ 76) × 100% = 26.3%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 54 − 62 = -8（识别可信度指数点）；倍数 54 ÷ 62 ≈ 0.87；相对基准 (54 − 76) ÷ 76 × 100% = -28.9%。四个情景中最低的是平行趋势失败（54），最高的是事件研究检验（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「政策采纳时点」「处理组对照」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「趋势与异质性」到「稳健估计」的因果链，教学算例 76 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 76 与偏离，不是官方统计或预测。应改为“按识别可信度指数点口径构造的教学情景：平行趋势失败取 54”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（稳健估计）；②单位（识别可信度指数点）与基准情景（基准，基准值 76）；③四个情景标签及取值（负权重偏误、基准、事件研究检验、平行趋势失败）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「政策采纳时点」之外的外部冲击同时改变了「处理组对照」与「稳健估计」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「趋势与异质性」的度量失真。可检验含义：控制外部冲击或更换数据口径后，稳健估计的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「处理组对照」和「趋势与异质性」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的识别可信度指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「处理组对照」的运作方式是否相同；②「趋势与异质性」的约束、成本或制度条件是否可比；③识别可信度指数点等统计口径与基准（76）是否一致。条件假设示例：若上述三项条件成立，则“交错双重差分要先画事件研究图、报告队列异质性并采用稳健估计量；敏感性与安慰剂检验应围绕识别假设设计，而不是只换控制变量。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（识别可信度指数点）、基准（基准，基准值 76）与四个情景标签；③独立复算差值和百分比（如 96 − 76 = +20，26.3%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms（OpenStax） | 核对「政策采纳时点」与「处理组对照」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Engineering Statistics Handbook（NIST） | 核对「处理组对照」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] NBER Working Papers and History（NBER） | 核对「趋势与异质性」到「稳健估计」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] OECD data（OECD） | 提供「稳健估计」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction（International Monetary Fund） | 补充「政策采纳时点」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《多期双重差分与交错采纳：识别、偏误与稳健估计》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-RES-015-02"></div>

## 来源

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/1-1-definitions-of-statistics-probability-and-key-terms>（访问日期：2026-12-22）
2. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-12-22）
3. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/>（访问日期：2026-12-22）
4. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-12-22）
5. International Monetary Fund. *Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction*. International Monetary Fund. <https://dsbb.imf.org/sdds/introduction>（访问日期：2026-12-22）
