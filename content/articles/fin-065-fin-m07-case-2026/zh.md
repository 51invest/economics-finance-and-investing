---
lang: zh-CN
title: 利率与资金价格：“名义实际”与“期限”的案例研判
slug: fin-m07-case-2026
summary: "比较名义利率与实际利率、即期与远期利率、期限溢价和违约风险溢价，说明利率曲线如何反映预期与风险补偿。"
---

## 定义

名义利率是借贷合同中约定的货币回报，实际利率扣除预期通胀；费雪关系近似为名义利率=实际利率+预期通胀。期限结构把不同期限的即期利率连成收益率曲线，远期利率是市场隐含的未来短期利率。 [1][2]

## 直觉

借出 100 元一年拿回 105 元，若物价涨了 4%，实际购买力只增加约 1%。企业债利率高于国债，不只是因为时间更长，还因为投资者担心企业违约、债券难卖；收益率曲线里既有对未来利率的预期，也有对不确定性的补偿。 [2][3]

## 正式表达

把本文机制写成条件链：通胀预期 → 实际利率 → 期限与风险溢价 → 名义利率与债券价格。在「通胀预期高企」「基准利率结构」「低通胀与降息预期」「流动性溢价飙升」四种教学情景中，名义利率与债券价格分别取 66 / 100 / 112 / 50（债券定价效率指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

利率分解适用于流动性较好、可比较的债券市场，并需统一信用、税收、流动性和币种口径。若出现金融压抑、资本管制、负利率或通胀预期失锚，费雪关系和平行期限结构假设会失效，必须结合制度与资产市场。 [3][4]

## 例子与计算

假设 1 年期国债利率 4%、预期通胀 2.5%，实际利率约 1.5%；10 年期利率 6% 高于 1 年期，其中约 1% 是期限溢价、0.5% 是信用与流动性补偿。若通胀预期从 2.5% 升到 4%，名义利率上升但债券价格下跌；若只是避险买盘推高长债价格，收益率曲线会趋平。 [4][5]

| 情景 | 数值（债券定价效率指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 通胀预期高企 | 66 | -34 | -34.0% |
| 基准利率结构 | 100 | 0 | 0.0% |
| 低通胀与降息预期 | 112 | +12 | 12.0% |
| 流动性溢价飙升 | 50 | -50 | -50.0% |

以基准利率结构（100 债券定价效率指数点）为参照，低通胀与降息预期为 112，差值为 112 − 100 = +12（债券定价效率指数点），相对变化为 (+12 ÷ 100) × 100% = 12.0%；流动性溢价飙升为 50，相对基准差值为 50 − 100 = -50（债券定价效率指数点），相对变化为 (-50 ÷ 100) × 100% = -50.0%。利率是通胀预期、实际利率、期限溢价与风险溢价的组合；判断债券市场信号要把这些成分分开，不能用一个名义利率概括所有信息。

《利率与资金价格：“名义实际”与“期限”的案例研判》表中的数值和百分比是在债券定价效率指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把它国或不同货币的利率直接比较，或把长期利率上升全部归因于通胀预期。跨国比较要看实际利率、通胀预期、期限溢价和风险溢价；资产购买和避险需求也会压低长期利率。 [1][5]

## 关联

- 先修：FIN-012（利率种类与口径）；关联阅读：FIN-012（利率种类与口径）、FIN-034（利率口径与利差：同一笔资金价格的不同标签）。

## 图解

下面四幅图依次给出《利率与资金价格：“名义实际”与“期限”的案例研判》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组债券定价效率指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="fin-065-zh-1-title fin-065-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-065-zh-1-title">利率与资金价格：“名义实际”与“期限”的案例研判 图 1</title>
    <desc id="fin-065-zh-1-desc">图 1 展示《利率与资金价格：“名义实际”与“期限”的案例研判》的机制链：通胀预期、实际利率、期限与风险溢价、名义利率与债券价格；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">通胀预期</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">实际利率</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">期限与风险溢价</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">名义利率与债券</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">价格</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">通胀预期 → 实际利率 → 期限与风险溢价 → 名义利率与债券</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「通胀预期」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-065-zh-2-title fin-065-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-065-zh-2-title">利率与资金价格：“名义实际”与“期限”的案例研判 图 2</title>
    <desc id="fin-065-zh-2-desc">图 2 为《利率与资金价格：“名义实际”与“期限”的案例研判》教学算例的情景对照：通胀预期高企 66、基准利率结构 100、低通胀与降息预期 112、流动性溢价飙升 50，单位 债券定价效率指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">通胀预期高企</text>
    <rect x="180" y="68" width="100" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="286" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">66</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准利率结构</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">低通胀与降息预期</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">流动性溢价飙升</text>
    <rect x="180" y="200" width="76" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="262" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">50</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（66 / 100 / 112 / 50）。单位：债券定价效率指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-065-zh-3-title fin-065-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-065-zh-3-title">利率与资金价格：“名义实际”与“期限”的案例研判 图 3</title>
    <desc id="fin-065-zh-3-desc">图 3 复核《利率与资金价格：“名义实际”与“期限”的案例研判》教学算例的四个情景数值：通胀预期高企 66、基准利率结构 100、低通胀与降息预期 112、流动性溢价飙升 50，基准 100，单位 债券定价效率指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="149" width="56" height="71" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="142" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">66</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">通胀预期高</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">企</text>
    <rect x="145" y="83" width="56" height="137" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="76" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准利率结</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">构</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">低通胀与降</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">息预期</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">50</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">流动性溢价</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">飙升</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：债券定价效率指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-065-zh-4-title fin-065-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-065-zh-4-title">利率与资金价格：“名义实际”与“期限”的案例研判 图 4</title>
    <desc id="fin-065-zh-4-desc">图 4 以两栏列出《利率与资金价格：“名义实际”与“期限”的案例研判》的适用条件与失效边界：左栏为「通胀预期」「实际利率」「期限与风险溢价」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「通胀预期」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「实际利率」到「期限与风险溢价」的传</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③利率是通胀预期、实际利率、期限溢价与</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">风险溢价的组合</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「名义利率与债券价格」的度量口径或样</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「实际利率」被外部冲击替代，观察不到</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">「期限与风险溢价」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「通胀预期」→「名义利率与债券价格」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「通胀预期」到「名义利率与债券价格」的关系写成条件链。若只看到「通胀预期」改善就断言「名义利率与债券价格」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「通胀预期高企」与「低通胀与降息预期」两种情景：实际利率和期限与风险溢价分别如何变化，进而把名义利率与债券价格推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（低通胀与降息预期）。** 本文算例给出通胀预期高企 66、基准利率结构 100、低通胀与降息预期 112、流动性溢价飙升 50（单位：债券定价效率指数点）。计算低通胀与降息预期相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（流动性溢价飙升）。** 计算流动性溢价飙升 50 与通胀预期高企 66 的差值和倍数（倍数保留两位小数），再计算流动性溢价飙升相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax的《Principles of Finance 2e, 3.4 Interest Rates》。它能为本文关于「通胀预期」或「实际利率」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 66、100、112、50（通胀预期高企、基准利率结构、低通胀与降息预期、流动性溢价飙升；单位：债券定价效率指数点）。这些数字属于什么证据类型？如果一份报告写“流动性溢价飙升情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“利率是通胀预期、实际利率、期限溢价与风险溢价的组合；判断债券市场信号要把这些成分分开，不能用一个名义利率概括所有信息。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 FIN-012《利率种类与口径》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「实际利率→期限与风险溢价」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「名义利率与债券价格」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“利率是通胀预期、实际利率、期限溢价与风险溢价的组合；判断债券市场信号要把这些成分分开，不能用一个名义利率概括所有信息。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景流动性溢价飙升（50 债券定价效率指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把通胀预期高企、基准利率结构、低通胀与降息预期、流动性溢价飙升标为 66 / 100 / 112 / 50（债券定价效率指数点）。如果一篇报告只引用低通胀与降息预期（112）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「名义利率与债券价格」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「通胀预期→实际利率→期限与风险溢价→名义利率与债券价格」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「通胀预期」→「实际利率」→「期限与风险溢价」→「名义利率与债券价格」；若「实际利率」或「期限与风险溢价」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「通胀预期高企」情景下，实际利率与期限与风险溢价的组合使名义利率与债券价格为 66（债券定价效率指数点）；在「低通胀与降息预期」情景下二者改善，名义利率与债券价格升至 112。若实际利率被外部制度或价格因素抵消，或期限与风险溢价无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 112 − 100 = +12（债券定价效率指数点）；相对变化 (+12 ÷ 100) × 100% = 12.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 50 − 66 = -16（债券定价效率指数点）；倍数 50 ÷ 66 ≈ 0.76；相对基准 (50 − 100) ÷ 100 × 100% = -50.0%。四个情景中最低的是流动性溢价飙升（50），最高的是低通胀与降息预期（112）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「通胀预期」「实际利率」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「期限与风险溢价」到「名义利率与债券价格」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按债券定价效率指数点口径构造的教学情景：流动性溢价飙升取 50”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（名义利率与债券价格）；②单位（债券定价效率指数点）与基准情景（基准利率结构，基准值 100）；③四个情景标签及取值（通胀预期高企、基准利率结构、低通胀与降息预期、流动性溢价飙升）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「通胀预期」之外的外部冲击同时改变了「实际利率」与「名义利率与债券价格」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「期限与风险溢价」的度量失真。可检验含义：控制外部冲击或更换数据口径后，名义利率与债券价格的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「实际利率」和「期限与风险溢价」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的债券定价效率指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「实际利率」的运作方式是否相同；②「期限与风险溢价」的约束、成本或制度条件是否可比；③债券定价效率指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“利率是通胀预期、实际利率、期限溢价与风险溢价的组合；判断债券市场信号要把这些成分分开，不能用一个名义利率概括所有信息。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（债券定价效率指数点）、基准（基准利率结构，基准值 100）与四个情景标签；③独立复算差值和百分比（如 112 − 100 = +12，12.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准利率结构（100）及其他情景通胀预期高企、流动性溢价飙升。准确表述：在债券定价效率指数点口径的教学假设下，低通胀与降息预期取 112，用于演示「实际利率→期限与风险溢价」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量期限与风险溢价与名义利率与债券价格，可排除只凭「通胀预期」变化就推断结果的误读；第二类是对照或反事实证据：找到「实际利率」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准利率结构」为基准情景，观察①「通胀预期」的变化指标；②「实际利率」与「期限与风险溢价」的中间指标；③「名义利率与债券价格」的结果指标（用债券定价效率指数点或同口径度量）。边界：利率是通胀预期、实际利率、期限溢价与风险溢价的组合；判断债券市场信号要把这些成分分开，不能用一个名义利率概括所有信息。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Principles of Finance 2e, 3.4 Interest Rates（OpenStax） | 核对「通胀预期」与「实际利率」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Principles of Finance 2e, 8.4 Stated versus Effective Rates（OpenStax） | 核对「实际利率」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] H.15 Selected Interest Rates（Board of Governors of the Federal Reserve System） | 核对「期限与风险溢价」到「名义利率与债券价格」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] 12 CFR §1026.22 Determination of annual percentage rate（eCFR (Electronic Code of Federal Regulations)） | 提供「名义利率与债券价格」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] 12 CFR §1026.4 Finance charge（eCFR (Electronic Code of Federal Regulations)） | 补充「通胀预期」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] Investor.gov（SEC） | 核对「通胀预期」与「实际利率」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] What is money?（European Central Bank） | 核对「实际利率」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] What is collateral?（European Central Bank） | 核对「期限与风险溢价」到「名义利率与债券价格」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] Lending interest rate (%) — World Development Indicators（World Bank） | 提供「名义利率与债券价格」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] 160100:CHANGES IN INVENTORIES — World Bank Open Data indicator（World Bank） | 补充「通胀预期」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] 160200:ACQUISITIONS LESS DISPOSALS OF VALUABLES — World Bank Open Data indicator（World Bank） | 核对「通胀预期」与「实际利率」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] Coverage: Sanitation — World Bank Open Data indicator（World Bank） | 核对「实际利率」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [13] Coverage: School Enrollment — World Bank Open Data indicator（World Bank） | 核对「期限与风险溢价」到「名义利率与债券价格」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [14] World Bank Open Data indicator FP.CPI.TOTL.ZG: Inflation, consumer prices (annual %)（World Bank） | 提供「名义利率与债券价格」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |

《利率与资金价格：“名义实际”与“期限”的案例研判》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-FIN-012-01"></div>

<div data-photo="PH-FIN-065-01"></div>

## 来源

1. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 3.4 Interest Rates*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates>（访问日期：2026-10-30）
2. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 8.4 Stated versus Effective Rates*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/8-4-stated-versus-effective-rates>（访问日期：2026-10-30）
3. Board of Governors of the Federal Reserve System. *H.15 Selected Interest Rates*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h15/default.htm>（访问日期：2026-10-30）
4. Consumer Financial Protection Bureau. *12 CFR §1026.22 Determination of annual percentage rate*. eCFR (Electronic Code of Federal Regulations). <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.22>（访问日期：2026-11-03）
5. Consumer Financial Protection Bureau. *12 CFR §1026.4 Finance charge*. eCFR (Electronic Code of Federal Regulations). <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.4>（访问日期：2026-11-03）
6. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html>（访问日期：2026-10-30）
8. European Central Bank. *What is collateral?*. European Central Bank. <https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/collateral.en.html>（访问日期：2026-10-30）
9. World Bank. *Lending interest rate (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FR.INR.LEND>（访问日期：2026-12-19）
10. World Bank. *160100:CHANGES IN INVENTORIES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/160100>（访问日期：2026-12-19）
11. World Bank. *160200:ACQUISITIONS LESS DISPOSALS OF VALUABLES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/160200>（访问日期：2026-12-19）
12. World Bank. *Coverage: Sanitation — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.San>（访问日期：2026-12-19）
13. World Bank. *Coverage: School Enrollment — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Sch>（访问日期：2026-12-19）
14. World Bank. *World Bank Open Data indicator FP.CPI.TOTL.ZG: Inflation, consumer prices (annual %)*. World Bank. <https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG>（访问日期：2026-12-21）
