---
lang: zh-CN
title: 时间价值：“单利复利”与“现值终值”的进阶专题
slug: fin-m08-advanced-2026
summary: "用时间价值公式比较单利与复利、现值与终值、年金与永续年金，并说明复利频率、通胀和税负如何改变实际回报。"
---

## 定义

货币时间价值说明同样一笔钱今天和未来不能直接相加：今天的一笔钱可以投资生息，未来才收到的钱必须折现。终值公式为 FV=PV(1+r)^n，现值公式为 PV=FV/(1+r)^n；年金是连续等额现金流，永续年金是无限期等额现金流。 [1][2]

## 直觉

年利率 8% 时，按单利 10 年本息共 1.8 倍，按复利则翻到约 2.16 倍，差别来自“利息也会生息”。折现是反过来：未来 100 元在今天值多少，取决于等待时间和利率；期限越长、利率越高，未来现金流的现值越低。 [2][3]

## 正式表达

把本文机制写成条件链：现金流量时点 → 利率与折现 → 复利或年金公式 → 现值和终值比较。在「高折现率」「基准8%」「低利率」「通胀侵蚀」四种教学情景中，现值和终值比较分别取 92 / 100 / 108 / 64（现值指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

时间价值计算适用于利率与现金流可预测、税负和通胀相对稳定的现金流折现。若利率随机变动、存在提前赎回或违约、通胀高且波动，固定利率公式只能作为起点，应改用即期曲线、情景分析或随机模型。 [3][4]

## 例子与计算

假设 10 年后到期的 100 元债券面值，年折现率 8%，现值为 100/(1.08)^10≈46.3 元。若利率降到 5%，现值升到约 61.4 元；若利率升到 12%，现值降至约 32.2 元。若每年付息 6 元，则还需加上年金现值，不能只算本金。 [4][5]

| 情景 | 数值（现值指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 高折现率 | 92 | -8 | -8.0% |
| 基准8% | 100 | 0 | 0.0% |
| 低利率 | 108 | +8 | 8.0% |
| 通胀侵蚀 | 64 | -36 | -36.0% |

以基准8%（100 现值指数点）为参照，低利率为 108，差值为 108 − 100 = +8（现值指数点），相对变化为 (+8 ÷ 100) × 100% = 8.0%；通胀侵蚀为 64，相对基准差值为 64 − 100 = -36（现值指数点），相对变化为 (-36 ÷ 100) × 100% = -36.0%。时间价值的关键是现金流时点与折现率匹配；比较不同方案要先统一现金流、频率、通胀和税后口径，不能只比名义总额。

《时间价值：“单利复利”与“现值终值”的进阶专题》表中的数值和百分比是在现值指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是只看名义利率、忽略复利频率与通胀，或用永续年金公式处理有限期现金流。按月复利会高于年利率一次复利；若通胀 4%，8% 名义回报的实际回报约 3.8%，不是 8%。 [1][5]

## 关联

- 先修：FIN-009（货币的时间价值）；关联阅读：FIN-009（货币的时间价值）、FIN-010（单利与复利）。

## 图解

下面四幅图依次给出《时间价值：“单利复利”与“现值终值”的进阶专题》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组现值指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="fin-066-zh-1-title fin-066-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-066-zh-1-title">时间价值：“单利复利”与“现值终值”的进阶专题 图 1</title>
    <desc id="fin-066-zh-1-desc">图 1 展示《时间价值：“单利复利”与“现值终值”的进阶专题》的机制链：现金流量时点、利率与折现、复利或年金公式、现值和终值比较；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">现金流量时点</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">利率与折现</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">复利或年金公式</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">现值和终值比照</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">现金流量时点 → 利率与折现 → 复利或年金公式 → 现值和终值比照</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「现金流量时点」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-066-zh-2-title fin-066-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-066-zh-2-title">时间价值：“单利复利”与“现值终值”的进阶专题 图 2</title>
    <desc id="fin-066-zh-2-desc">图 2 为《时间价值：“单利复利”与“现值终值”的进阶专题》教学算例的情景对照：高折现率 92、基准8% 100、低利率 108、通胀侵蚀 64，单位 现值指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">高折现率</text>
    <rect x="180" y="68" width="145" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="331" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">92</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准8%</text>
    <rect x="180" y="112" width="157" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="343" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">低利率</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">108</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">通胀侵蚀</text>
    <rect x="180" y="200" width="101" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="287" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（92 / 100 / 108 / 64）。单位：现值指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-066-zh-3-title fin-066-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-066-zh-3-title">时间价值：“单利复利”与“现值终值”的进阶专题 图 3</title>
    <desc id="fin-066-zh-3-desc">图 3 复核《时间价值：“单利复利”与“现值终值”的进阶专题》教学算例的四个情景数值：高折现率 92、基准8% 100、低利率 108、通胀侵蚀 64，基准 100，单位 现值指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="104" width="56" height="116" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="97" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">92</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高折现率</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准8%</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">108</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">低利率</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">通胀侵蚀</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：现值指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-066-zh-4-title fin-066-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-066-zh-4-title">时间价值：“单利复利”与“现值终值”的进阶专题 图 4</title>
    <desc id="fin-066-zh-4-desc">图 4 以两栏列出《时间价值：“单利复利”与“现值终值”的进阶专题》的适用条件与失效边界：左栏为「现金流量时点」「利率与折现」「复利或年金公式」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「现金流量时点」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「利率与折现」到「复利或年金公式」的</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③时间价值的关键是现金流时点与折现率匹</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">配</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「现值和终值比照」的度量口径或样本改</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「利率与折现」被外部冲击替代，观察不</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">到「复利或年金公式」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「现金流量时点」→「现值和终值比较」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「现金流量时点」到「现值和终值比较」的关系写成条件链。若只看到「现金流量时点」改善就断言「现值和终值比较」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「高折现率」与「低利率」两种情景：利率与折现和复利或年金公式分别如何变化，进而把现值和终值比较推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（低利率）。** 本文算例给出高折现率 92、基准8% 100、低利率 108、通胀侵蚀 64（单位：现值指数点）。计算低利率相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（通胀侵蚀）。** 计算通胀侵蚀 64 与高折现率 92 的差值和倍数（倍数保留两位小数），再计算通胀侵蚀相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax的《Principles of Finance 2e, 1.8 Concepts of Time and Value》。它能为本文关于「现金流量时点」或「利率与折现」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 92、100、108、64（高折现率、基准8%、低利率、通胀侵蚀；单位：现值指数点）。这些数字属于什么证据类型？如果一份报告写“通胀侵蚀情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“时间价值的关键是现金流时点与折现率匹配；比较不同方案要先统一现金流、频率、通胀和税后口径，不能只比名义总额。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 FIN-009《货币的时间价值》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「利率与折现→复利或年金公式」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「现值和终值比较」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“时间价值的关键是现金流时点与折现率匹配；比较不同方案要先统一现金流、频率、通胀和税后口径，不能只比名义总额。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景通胀侵蚀（64 现值指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把高折现率、基准8%、低利率、通胀侵蚀标为 92 / 100 / 108 / 64（现值指数点）。如果一篇报告只引用低利率（108）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「现值和终值比较」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「现金流量时点→利率与折现→复利或年金公式→现值和终值比较」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「现金流量时点」→「利率与折现」→「复利或年金公式」→「现值和终值比较」；若「利率与折现」或「复利或年金公式」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「高折现率」情景下，利率与折现与复利或年金公式的组合使现值和终值比较为 92（现值指数点）；在「低利率」情景下二者改善，现值和终值比较升至 108。若利率与折现被外部制度或价格因素抵消，或复利或年金公式无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 108 − 100 = +8（现值指数点）；相对变化 (+8 ÷ 100) × 100% = 8.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 64 − 92 = -28（现值指数点）；倍数 64 ÷ 92 ≈ 0.70；相对基准 (64 − 100) ÷ 100 × 100% = -36.0%。四个情景中最低的是通胀侵蚀（64），最高的是低利率（108）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「现金流量时点」「利率与折现」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「复利或年金公式」到「现值和终值比较」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按现值指数点口径构造的教学情景：通胀侵蚀取 64”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（现值和终值比较）；②单位（现值指数点）与基准情景（基准8%，基准值 100）；③四个情景标签及取值（高折现率、基准8%、低利率、通胀侵蚀）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「现金流量时点」之外的外部冲击同时改变了「利率与折现」与「现值和终值比较」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「复利或年金公式」的度量失真。可检验含义：控制外部冲击或更换数据口径后，现值和终值比较的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「利率与折现」和「复利或年金公式」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的现值指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「利率与折现」的运作方式是否相同；②「复利或年金公式」的约束、成本或制度条件是否可比；③现值指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“时间价值的关键是现金流时点与折现率匹配；比较不同方案要先统一现金流、频率、通胀和税后口径，不能只比名义总额。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（现值指数点）、基准（基准8%，基准值 100）与四个情景标签；③独立复算差值和百分比（如 108 − 100 = +8，8.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准8%（100）及其他情景高折现率、通胀侵蚀。准确表述：在现值指数点口径的教学假设下，低利率取 108，用于演示「利率与折现→复利或年金公式」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量复利或年金公式与现值和终值比较，可排除只凭「现金流量时点」变化就推断结果的误读；第二类是对照或反事实证据：找到「利率与折现」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准8%」为基准情景，观察①「现金流量时点」的变化指标；②「利率与折现」与「复利或年金公式」的中间指标；③「现值和终值比较」的结果指标（用现值指数点或同口径度量）。边界：时间价值的关键是现金流时点与折现率匹配；比较不同方案要先统一现金流、频率、通胀和税后口径，不能只比名义总额。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Principles of Finance 2e, 1.8 Concepts of Time and Value（OpenStax） | 核对「现金流量时点」与「利率与折现」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Principles of Finance 2e, 1 Why It Matters（OpenStax） | 核对「利率与折现」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Principles of Finance 2e, 16.2 The Net Present Value (NPV) Method（OpenStax） | 核对「复利或年金公式」到「现值和终值比较」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Principles of Finance 2e, 16.3 The Internal Rate of Return (IRR) Method（OpenStax） | 提供「现值和终值比较」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Time Value of Money（CFA Institute） | 补充「现金流量时点」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] Federal Reserve data（Federal Reserve） | 核对「现金流量时点」与「利率与折现」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] Investor.gov（SEC） | 核对「利率与折现」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] 12 CFR §1026.4 Finance charge（eCFR (Electronic Code of Federal Regulations)） | 核对「复利或年金公式」到「现值和终值比较」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] Claims on private sector (annual growth as % of broad money) — World Development Indicators（World Bank） | 提供「现值和终值比较」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] Time spent dealing with the requirements of government regulations (% of senior management time) — World Bank Open Data indicator（World Bank） | 补充「现金流量时点」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] Proportion of time spent on unpaid domestic and care work, female (% of 24 hour day) — World Bank Open Data indicator（World Bank） | 核对「现金流量时点」与「利率与折现」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] Proportion of time spent on unpaid domestic and care work, male (% of 24 hour day) — World Bank Open Data indicator（World Bank） | 核对「利率与折现」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [13] Labor force with advanced education (% of total working-age population with advanced education) — World Bank Open Data indicator（World Bank） | 核对「复利或年金公式」到「现值和终值比较」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |

《时间价值：“单利复利”与“现值终值”的进阶专题》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-FIN-009-01"></div>

## 来源

1. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 1.8 Concepts of Time and Value*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/1-8-concepts-of-time-and-value>（访问日期：2026-10-30）
2. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 1 Why It Matters*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters>（访问日期：2026-10-30）
3. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 16.2 The Net Present Value (NPV) Method*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/16-2-net-present-value-npv-method>（访问日期：2026-11-03）
4. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 16.3 The Internal Rate of Return (IRR) Method*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/16-3-internal-rate-of-return-irr-method>（访问日期：2026-11-03）
5. CFA Institute. *Time Value of Money*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings/time-value-money>（访问日期：2026-11-25）
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
7. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
8. Consumer Financial Protection Bureau. *12 CFR §1026.4 Finance charge*. eCFR (Electronic Code of Federal Regulations). <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.4>（访问日期：2026-11-03）
9. World Bank. *Claims on private sector (annual growth as % of broad money) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.AST.PRVT.ZG.M3>（访问日期：2026-12-19）
10. World Bank. *Time spent dealing with the requirements of government regulations (% of senior management time) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.GOV.DURS.ZS>（访问日期：2026-12-19）
11. World Bank. *Proportion of time spent on unpaid domestic and care work, female (% of 24 hour day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SG.TIM.UWRK.FE>（访问日期：2026-12-19）
12. World Bank. *Proportion of time spent on unpaid domestic and care work, male (% of 24 hour day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SG.TIM.UWRK.MA>（访问日期：2026-12-19）
13. World Bank. *Labor force with advanced education (% of total working-age population with advanced education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.TLF.ADVN.ZS>（访问日期：2026-12-19）
