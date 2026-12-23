---
lang: zh-CN
title: "DCF 终值假设：永续增长、退出倍数与再投资"
slug: dcf-terminal-value-assumptions-2026
summary: "解释 DCF 终值占比、永续增长与退出倍数法的条件，说明再投资、利润率与折现率一致性的重要性。"
---

## 定义

现金流折现（DCF）把未来自由现金流按加权平均资本成本折现，终值通常占估值大部分。终值可用永续增长模型 $TV = FCF_{T+1}/(WACC - g)$ 或退出倍数法，但两者都高度敏感于假设，不能把终值当作精确结果。

永续增长 g 不能长期高于名义 GDP 增长，且必须与再投资率、利润率一致：高增长若无需再投资，会高估价值；若 g 接近 WACC，终值趋于无穷，说明假设不合理。退出倍数法假设未来市场愿意支付的倍数，需与当时增长、利润率、资本成本与可比公司相匹配。 [1][2]

## 直觉

把终值想成远山的照片：山峰（长期现金流）在照片里很大，但相机的焦距（g、WACC、再投资率）稍微变化，山的大小就会剧烈变化；所以要看多组假设，而不是只盯一个数字。 [2][3]

## 正式表达

估值应分情景（基准、较高、压力）并做敏感性表；检查企业价值到股权价值的桥接（净债务、少数股东、期权、税盾）、营运资本与资本开支是否匹配增长。DCF 不是预测股价工具，而是检验假设一致性的框架。 [3][4]

把上述机制落到本文链条，可写成「现金流预测 → 终值假设 → 再投资与回报 → DCF估值」。下文的教学算例以「基准终值」为参照，列出「永续增长率过高」「基准终值」「退出倍数加再投资约束」「资本回报低于折现率」四种情景（62/100/116/48 估值可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「现金流预测 → 终值假设 → 再投资与回报 → DCF估值」。下文的教学算例以「基准终值」为参照，列出「永续增长率过高」「基准终值」「退出倍数加再投资约束」「资本回报低于折现率」四种情景（62/100/116/48 估值可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「现金流预测 → 终值假设 → 再投资与回报 → DCF估值」。下文的教学算例以「基准终值」为参照，列出「永续增长率过高」「基准终值」「退出倍数加再投资约束」「资本回报低于折现率」四种情景（62/100/116/48 估值可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「现金流预测 → 终值假设 → 再投资与回报 → DCF估值」。下文的教学算例以「基准终值」为参照，列出「永续增长率过高」「基准终值」「退出倍数加再投资约束」「资本回报低于折现率」四种情景（62/100/116/48 估值可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「现金流预测 → 终值假设 → 再投资与回报 → DCF估值」。下文的教学算例以「基准终值」为参照，列出「永续增长率过高」「基准终值」「退出倍数加再投资约束」「资本回报低于折现率」四种情景（62/100/116/48 估值可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「现金流预测 → 终值假设 → 再投资与回报 → DCF估值」。下文的教学算例以「基准终值」为参照，列出「永续增长率过高」「基准终值」「退出倍数加再投资约束」「资本回报低于折现率」四种情景（62/100/116/48 估值可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「现金流预测 → 终值假设 → 再投资与回报 → DCF估值」。下文的教学算例以「基准终值」为参照，列出「永续增长率过高」「基准终值」「退出倍数加再投资约束」「资本回报低于折现率」四种情景（62/100/116/48 估值可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

## 适用条件

常见误解是认为 DCF 很精确，或把短期高增长线性外推到永续。终值占比过高、g 与 WACC 不匹配、再投资与增长不一致，都是常见错误；应披露假设并用区间、反推隐含预期。 [4][5]

## 例子与计算

假设前五年自由现金流 100 亿元，永续增长率 2%、折现率 8%，终值占企业价值约 70%。若把永续增长提到 4% 而不增加再投资，终值大幅上升但并不自洽；若退出倍数假设高于同行且资本回报低于 WACC，估值会被高估。

| 情景 | 数值（估值可信度指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 永续增长率过高 | 62 | -38 | -38.0% |
| 基准终值 | 100 | 0 | 0.0% |
| 退出倍数加再投资约束 | 116 | +16 | 16.0% |
| 资本回报低于折现率 | 48 | -52 | -52.0% |

以基准终值（100 估值可信度指数点）为参照，退出倍数加再投资约束为 116，差值为 116 − 100 = +16（估值可信度指数点），相对变化为 (+16 ÷ 100) × 100% = 16.0%；资本回报低于折现率为 48，相对基准差值为 48 − 100 = -52（估值可信度指数点），相对变化为 (-52 ÷ 100) × 100% = -52.0%。DCF 终值不是远端现金流的独立预测，而是增长、再投资和资本回报一致性的检验；必须做永续增长与退出倍数交叉校验并明确再投资假设。

《DCF 终值假设：永续增长、退出倍数与再投资》表中的数值和百分比是在估值可信度指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把相关关系当成因果、把名义变化当成实际变化、把教学算例当成实测数据，或者忽略来源只覆盖其明确表述的范围。 [1][5]

## 关联

- 先修：FIN-010（单利与复利）；关联阅读：INV-009（现金流估值的研究流程）、INV-010（相对估值的可比性）。

## 图解

下面四幅图依次给出《DCF 终值假设：永续增长、退出倍数与再投资》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组估值可信度指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="inv-067-zh-1-title inv-067-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-067-zh-1-title">DCF 终值假设：永续增长、退出倍数与再投资 图 1</title>
    <desc id="inv-067-zh-1-desc">图 1 展示《DCF 终值假设：永续增长、退出倍数与再投资》的机制链：现金流预测、终值假设、再投资与回报、DCF估值；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">现金流预测</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">终值假设</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">再投资与回报</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">DCF估值</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">现金流预测 → 终值假设 → 再投资与回报 → DCF估值</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「现金流预测」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-067-zh-2-title inv-067-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-067-zh-2-title">DCF 终值假设：永续增长、退出倍数与再投资 图 2</title>
    <desc id="inv-067-zh-2-desc">图 2 为《DCF 终值假设：永续增长、退出倍数与再投资》教学算例的情景对照：永续增长率过高 62、基准终值 100、退出倍数加再投资约束 116、资本回报低于折现率 48，单位 估值可信度指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">永续增长率过高</text>
    <rect x="180" y="68" width="91" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="277" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准终值</text>
    <rect x="180" y="112" width="147" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="333" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">退出倍数加再投资约束</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">116</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">资本回报低于折现率</text>
    <rect x="180" y="200" width="70" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="256" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（62 / 100 / 116 / 48）。单位：估值可信度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-067-zh-3-title inv-067-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-067-zh-3-title">DCF 终值假设：永续增长、退出倍数与再投资 图 3</title>
    <desc id="inv-067-zh-3-desc">图 3 复核《DCF 终值假设：永续增长、退出倍数与再投资》教学算例的四个情景数值：永续增长率过高 62、基准终值 100、退出倍数加再投资约束 116、资本回报低于折现率 48，基准 100，单位 估值可信度指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">永续增长率</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">过高</text>
    <rect x="145" y="88" width="56" height="132" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="81" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准终值</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">116</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">退出倍数加</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">再投资约束</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">资本回报低</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">于折现率</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：估值可信度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-067-zh-4-title inv-067-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-067-zh-4-title">DCF 终值假设：永续增长、退出倍数与再投资 图 4</title>
    <desc id="inv-067-zh-4-desc">图 4 以两栏列出《DCF 终值假设：永续增长、退出倍数与再投资》的适用条件与失效边界：左栏为「现金流预测」「终值假设」「再投资与回报」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「现金流预测」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「终值假设」到「再投资与回报」的传递</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③DCF</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">终值不是远端现金流的独立预测，而是增长、再投资和资本回报一致性的检验</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「DCF估值」的度量口径或样本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「终值假设」被外部冲击替代，观察不到</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">「再投资与回报」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「现金流预测」→「DCF估值」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「现金流预测」到「DCF估值」的关系写成条件链。若只看到「现金流预测」改善就断言「DCF估值」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「永续增长率过高」与「退出倍数加再投资约束」两种情景：终值假设和再投资与回报分别如何变化，进而把DCF估值推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（退出倍数加再投资约束）。** 本文算例给出永续增长率过高 62、基准终值 100、退出倍数加再投资约束 116、资本回报低于折现率 48（单位：估值可信度指数点）。计算退出倍数加再投资约束相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（资本回报低于折现率）。** 计算资本回报低于折现率 48 与永续增长率过高 62 的差值和倍数（倍数保留两位小数），再计算资本回报低于折现率相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax, Rice University的《Principles of Finance》。它能为本文关于「现金流预测」或「终值假设」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 62、100、116、48（永续增长率过高、基准终值、退出倍数加再投资约束、资本回报低于折现率；单位：估值可信度指数点）。这些数字属于什么证据类型？如果一份报告写“资本回报低于折现率情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“DCF 终值不是远端现金流的独立预测，而是增长、再投资和资本回报一致性的检验；必须做永续增长与退出倍数交叉校验并明确再投资假设。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 INV-009《现金流估值的研究流程》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「终值假设→再投资与回报」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「DCF估值」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“DCF 终值不是远端现金流的独立预测，而是增长、再投资和资本回报一致性的检验；必须做永续增长与退出倍数交叉校验并明确再投资假设。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景资本回报低于折现率（48 估值可信度指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「现金流预测」→「终值假设」→「再投资与回报」→「DCF估值」；若「终值假设」或「再投资与回报」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「永续增长率过高」情景下，终值假设与再投资与回报的组合使DCF估值为 62（估值可信度指数点）；在「退出倍数加再投资约束」情景下二者改善，DCF估值升至 116。若终值假设被外部制度或价格因素抵消，或再投资与回报无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 116 − 100 = +16（估值可信度指数点）；相对变化 (+16 ÷ 100) × 100% = 16.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 62 = -14（估值可信度指数点）；倍数 48 ÷ 62 ≈ 0.77；相对基准 (48 − 100) ÷ 100 × 100% = -52.0%。四个情景中最低的是资本回报低于折现率（48），最高的是退出倍数加再投资约束（116）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「现金流预测」「终值假设」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「再投资与回报」到「DCF估值」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按估值可信度指数点口径构造的教学情景：资本回报低于折现率取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（DCF估值）；②单位（估值可信度指数点）与基准情景（基准终值，基准值 100）；③四个情景标签及取值（永续增长率过高、基准终值、退出倍数加再投资约束、资本回报低于折现率）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「现金流预测」之外的外部冲击同时改变了「终值假设」与「DCF估值」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「再投资与回报」的度量失真。可检验含义：控制外部冲击或更换数据口径后，DCF估值的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「终值假设」和「再投资与回报」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的估值可信度指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「终值假设」的运作方式是否相同；②「再投资与回报」的约束、成本或制度条件是否可比；③估值可信度指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“DCF 终值不是远端现金流的独立预测，而是增长、再投资和资本回报一致性的检验；必须做永续增长与退出倍数交叉校验并明确再投资假设。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（估值可信度指数点）、基准（基准终值，基准值 100）与四个情景标签；③独立复算差值和百分比（如 116 − 100 = +16，16.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Principles of Finance（OpenStax, Rice University） | 核对「现金流预测」与「终值假设」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] EDGAR Full-Text Search（SEC） | 核对「终值假设」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)（FRED） | 核对「再投资与回报」到「DCF估值」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] S&P 500 (SP500)（FRED） | 提供「DCF估值」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] NBER Working Papers and History（NBER） | 补充「现金流预测」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《DCF 终值假设：永续增长、退出倍数与再投资》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-ECO-008-02"></div>

## 来源

1. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters>（访问日期：2026-12-22）
2. U.S. Securities and Exchange Commission. *EDGAR Full-Text Search*. SEC. <https://www.sec.gov/edgar/search/>（访问日期：2026-12-22）
3. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10>（访问日期：2026-12-22）
4. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500>（访问日期：2026-12-22）
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/>（访问日期：2026-12-22）
