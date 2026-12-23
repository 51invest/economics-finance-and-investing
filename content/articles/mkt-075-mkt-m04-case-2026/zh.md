---
lang: zh-CN
title: 债券与信用：“主权与国债”与“地方市政”的案例研判
slug: mkt-m04-case-2026
summary: "比较主权国债、地方市政债与公司信用债的发行主体、偿付来源和税制差异，说明利率风险、信用风险与流动性溢价如何定价。"
---

## 定义

债券是发行人承诺按期支付利息并偿还本金的债务工具。主权国债以国家征税和发钞能力为支撑，通常被视为无违约风险基准；地方市政债靠地方税收、项目收费或上级转移支付；公司债靠企业现金流和资产担保，信用风险与流动性通常更高。 [1][2]

## 直觉

买国债主要担心利率上升让价格下跌；买公司债还要担心企业还不上钱，以及急用钱时卖不出好价格；市政债有利息免税，但项目收入不确定、地方财政紧张时也可能违约。收益率更高往往不是“更划算”，而是承担了更多风险。 [2][3]

## 正式表达

把本文机制写成条件链：发行主体与偿付来源 → 利率与信用风险 → 税收与流动性 → 债券定价与回收率。在「信用利差扩大」「基准债券组合」「高信用短久期」「再融资危机」四种教学情景中，债券定价与回收率分别取 64 / 100 / 112 / 48（债券组合稳健指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

债券比较适用于有公开财务、偿付顺序和税收规则的市场。若发生外汇管制、债务重组、地方政府隐性担保或税务优惠变化，名义信用评级和实际回收率会偏离；跨境投资者还需考虑汇率和预扣税。 [3][4]

## 例子与计算

假设 10 年期国债收益率 4%、同期限 AAA 公司债 5%、AA 城投类债 6.5%。公司债多出的 1 个百分点补偿信用与流动性风险，城投多出的 1.5 个百分点可能补偿再融资与项目现金流风险；若利率上行 150 个基点，长久期债券价格下跌，信用利差走阔会进一步压低公司债价格。 [4][5]

| 情景 | 数值（债券组合稳健指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 信用利差扩大 | 64 | -36 | -36.0% |
| 基准债券组合 | 100 | 0 | 0.0% |
| 高信用短久期 | 112 | +12 | 12.0% |
| 再融资危机 | 48 | -52 | -52.0% |

以基准债券组合（100 债券组合稳健指数点）为参照，高信用短久期为 112，差值为 112 − 100 = +12（债券组合稳健指数点），相对变化为 (+12 ÷ 100) × 100% = 12.0%；再融资危机为 48，相对基准差值为 48 − 100 = -52（债券组合稳健指数点），相对变化为 (-52 ÷ 100) × 100% = -52.0%。债券的核心是偿付来源和风险溢价分解：主权、市政与公司债的违约风险、税制与流动性不同；比较收益率时要统一久期、信用和税收口径。

《债券与信用：“主权与国债”与“地方市政”的案例研判》表中的数值和百分比是在债券组合稳健指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把高票息债当成高回报，或认为国债没有风险。高票息可能补偿高违约概率；国债仍有久期风险，通胀侵蚀实际回报，外币主权债还有汇率风险。 [1][5]

## 关联

- 先修：MKT-004（债券的权利与现金流）；关联阅读：MKT-004（债券的权利与现金流）、MKT-038（信用利差、久期与违约回收）。

## 图解

下面四幅图依次给出《债券与信用：“主权与国债”与“地方市政”的案例研判》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组债券组合稳健指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="mkt-075-zh-1-title mkt-075-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-075-zh-1-title">债券与信用：“主权与国债”与“地方市政”的案例研判 图 1</title>
    <desc id="mkt-075-zh-1-desc">图 1 展示《债券与信用：“主权与国债”与“地方市政”的案例研判》的机制链：发行主体与偿付来源、利率与信用风险、税收与流动性、债券定价与回收率；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">发行主体与偿付</text>
    <text x="58" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">来源</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">利率与信用风险</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">税收与流动性</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">债券定价与回收</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">率</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">发行主体与偿付 → 利率与信用风险 → 税收与流动性 → 债券定价与回收</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「发行主体与偿付来源」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-075-zh-2-title mkt-075-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-075-zh-2-title">债券与信用：“主权与国债”与“地方市政”的案例研判 图 2</title>
    <desc id="mkt-075-zh-2-desc">图 2 为《债券与信用：“主权与国债”与“地方市政”的案例研判》教学算例的情景对照：信用利差扩大 64、基准债券组合 100、高信用短久期 112、再融资危机 48，单位 债券组合稳健指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">信用利差扩大</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准债券组合</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">高信用短久期</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">再融资危机</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（64 / 100 / 112 / 48）。单位：债券组合稳健指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-075-zh-3-title mkt-075-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-075-zh-3-title">债券与信用：“主权与国债”与“地方市政”的案例研判 图 3</title>
    <desc id="mkt-075-zh-3-desc">图 3 复核《债券与信用：“主权与国债”与“地方市政”的案例研判》教学算例的四个情景数值：信用利差扩大 64、基准债券组合 100、高信用短久期 112、再融资危机 48，基准 100，单位 债券组合稳健指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="150" width="56" height="70" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="143" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">信用利差扩</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">大</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准债券组</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">合</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高信用短久</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">期</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">再融资危机</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：债券组合稳健指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-075-zh-4-title mkt-075-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-075-zh-4-title">债券与信用：“主权与国债”与“地方市政”的案例研判 图 4</title>
    <desc id="mkt-075-zh-4-desc">图 4 以两栏列出《债券与信用：“主权与国债”与“地方市政”的案例研判》的适用条件与失效边界：左栏为「发行主体与偿付来源」「利率与信用风险」「税收与流动性」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「发行主体与偿付来源」口径一致、可观</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「利率与信用风险」到「税收与流动性」</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③债券的核心是偿付来源和风险溢价分解：</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">主权、市政与公司债的违约风险、税制与流</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「债券定价与回收率」的度量口径或样本</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「利率与信用风险」被外部冲击替代，观</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">察不到「税收与流动性」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「发行主体与偿付来源」→「债券定价与回收率」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「发行主体与偿付来源」到「债券定价与回收率」的关系写成条件链。若只看到「发行主体与偿付来源」改善就断言「债券定价与回收率」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「信用利差扩大」与「高信用短久期」两种情景：利率与信用风险和税收与流动性分别如何变化，进而把债券定价与回收率推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（高信用短久期）。** 本文算例给出信用利差扩大 64、基准债券组合 100、高信用短久期 112、再融资危机 48（单位：债券组合稳健指数点）。计算高信用短久期相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（再融资危机）。** 计算再融资危机 48 与信用利差扩大 64 的差值和倍数（倍数保留两位小数），再计算再融资危机相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是FINRA的《Bonds》。它能为本文关于「发行主体与偿付来源」或「利率与信用风险」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 64、100、112、48（信用利差扩大、基准债券组合、高信用短久期、再融资危机；单位：债券组合稳健指数点）。这些数字属于什么证据类型？如果一份报告写“再融资危机情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“债券的核心是偿付来源和风险溢价分解：主权、市政与公司债的违约风险、税制与流动性不同；比较收益率时要统一久期、信用和税收口径。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 MKT-004《债券的权利与现金流》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「利率与信用风险→税收与流动性」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「债券定价与回收率」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“债券的核心是偿付来源和风险溢价分解：主权、市政与公司债的违约风险、税制与流动性不同；比较收益率时要统一久期、信用和税收口径。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景再融资危机（48 债券组合稳健指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把信用利差扩大、基准债券组合、高信用短久期、再融资危机标为 64 / 100 / 112 / 48（债券组合稳健指数点）。如果一篇报告只引用高信用短久期（112）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「债券定价与回收率」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「发行主体与偿付来源→利率与信用风险→税收与流动性→债券定价与回收率」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「发行主体与偿付来源」→「利率与信用风险」→「税收与流动性」→「债券定价与回收率」；若「利率与信用风险」或「税收与流动性」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「信用利差扩大」情景下，利率与信用风险与税收与流动性的组合使债券定价与回收率为 64（债券组合稳健指数点）；在「高信用短久期」情景下二者改善，债券定价与回收率升至 112。若利率与信用风险被外部制度或价格因素抵消，或税收与流动性无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 112 − 100 = +12（债券组合稳健指数点）；相对变化 (+12 ÷ 100) × 100% = 12.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 64 = -16（债券组合稳健指数点）；倍数 48 ÷ 64 ≈ 0.75；相对基准 (48 − 100) ÷ 100 × 100% = -52.0%。四个情景中最低的是再融资危机（48），最高的是高信用短久期（112）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「发行主体与偿付来源」「利率与信用风险」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「税收与流动性」到「债券定价与回收率」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按债券组合稳健指数点口径构造的教学情景：再融资危机取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（债券定价与回收率）；②单位（债券组合稳健指数点）与基准情景（基准债券组合，基准值 100）；③四个情景标签及取值（信用利差扩大、基准债券组合、高信用短久期、再融资危机）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「发行主体与偿付来源」之外的外部冲击同时改变了「利率与信用风险」与「债券定价与回收率」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「税收与流动性」的度量失真。可检验含义：控制外部冲击或更换数据口径后，债券定价与回收率的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「利率与信用风险」和「税收与流动性」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的债券组合稳健指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「利率与信用风险」的运作方式是否相同；②「税收与流动性」的约束、成本或制度条件是否可比；③债券组合稳健指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“债券的核心是偿付来源和风险溢价分解：主权、市政与公司债的违约风险、税制与流动性不同；比较收益率时要统一久期、信用和税收口径。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（债券组合稳健指数点）、基准（基准债券组合，基准值 100）与四个情景标签；③独立复算差值和百分比（如 112 − 100 = +12，12.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准债券组合（100）及其他情景信用利差扩大、再融资危机。准确表述：在债券组合稳健指数点口径的教学假设下，高信用短久期取 112，用于演示「利率与信用风险→税收与流动性」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量税收与流动性与债券定价与回收率，可排除只凭「发行主体与偿付来源」变化就推断结果的误读；第二类是对照或反事实证据：找到「利率与信用风险」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准债券组合」为基准情景，观察①「发行主体与偿付来源」的变化指标；②「利率与信用风险」与「税收与流动性」的中间指标；③「债券定价与回收率」的结果指标（用债券组合稳健指数点或同口径度量）。边界：债券的核心是偿付来源和风险溢价分解：主权、市政与公司债的违约风险、税制与流动性不同；比较收益率时要统一久期、信用和税收口径。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bonds（FINRA） | 核对「发行主体与偿付来源」与「利率与信用风险」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Treasury Notes（TreasuryDirect） | 核对「利率与信用风险」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Treasury Bonds（TreasuryDirect） | 核对「税收与流动性」到「债券定价与回收率」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Investor Bulletin: Municipal Bonds – An Overview（SEC） | 提供「债券定价与回收率」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Focus on Municipal Bonds（SEC） | 补充「发行主体与偿付来源」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] Debt Products FAQs（World Bank Group） | 核对「发行主体与偿付来源」与「利率与信用风险」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] A Stocktaking of the Current International Architecture for Resolving Sovereign Debt Involving Private Sector Creditors（IMF） | 核对「利率与信用风险」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] A Primer on Managing Sovereign Debt-Portfolio Risks（IMF） | 核对「税收与流动性」到「债券定价与回收率」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] Net financial flows, IMF concessional (NFL, current US$) — World Development Indicators（World Bank） | 提供「债券定价与回收率」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] Net bilateral aid flows from DAC donors, Finland (current US$) — World Bank Open Data indicator（World Bank） | 补充「发行主体与偿付来源」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] Net bilateral aid flows from DAC donors, France (current US$) — World Bank Open Data indicator（World Bank） | 核对「发行主体与偿付来源」与「利率与信用风险」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] Net bilateral aid flows from DAC donors, United Kingdom (current US$) — World Bank Open Data indicator（World Bank） | 核对「利率与信用风险」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [13] Net bilateral aid flows from DAC donors, Hungary (current US$) — World Bank Open Data indicator（World Bank） | 核对「税收与流动性」到「债券定价与回收率」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |

《债券与信用：“主权与国债”与“地方市政”的案例研判》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-MKT-004-01"></div>

## 来源

1. FINRA. *Bonds*. FINRA. <https://www.finra.org/investors/investing/investment-products/bonds>（访问日期：2026-10-30）
2. U.S. Department of the Treasury. *Treasury Notes*. TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/treasury-notes/>（访问日期：2026-11-04）
3. U.S. Department of the Treasury. *Treasury Bonds*. TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/treasury-bonds/>（访问日期：2026-11-04）
4. U.S. Securities and Exchange Commission. *Investor Bulletin: Municipal Bonds – An Overview*. SEC. <https://www.sec.gov/oiea/investor-alerts-bulletins/investor-alerts-municipalbonds>（访问日期：2026-11-24）
5. U.S. Securities and Exchange Commission. *Focus on Municipal Bonds*. SEC. <https://www.sec.gov/oiea/investor-alerts-bulletins/investor-alerts-municipal>（访问日期：2026-11-24）
6. World Bank Group Treasury. *Debt Products FAQs*. World Bank Group. <https://treasury.worldbank.org/en/about/unit/treasury/ibrd/debt-products-faqs>（访问日期：2026-11-24）
7. International Monetary Fund. *A Stocktaking of the Current International Architecture for Resolving Sovereign Debt Involving Private Sector Creditors*. IMF. <https://www.imf.org/-/media/files/publications/pp/2025/english/ppea2025034.pdf>（访问日期：2026-11-24）
8. International Monetary Fund. *A Primer on Managing Sovereign Debt-Portfolio Risks*. IMF. <https://www.imf.org/-/media/files/publications/wp/2018/wp1874.pdf>（访问日期：2026-11-24）
9. World Bank. *Net financial flows, IMF concessional (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.IMFC.CD>（访问日期：2026-12-19）
10. World Bank. *Net bilateral aid flows from DAC donors, Finland (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.FINL.CD>（访问日期：2026-12-19）
11. World Bank. *Net bilateral aid flows from DAC donors, France (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.FRAL.CD>（访问日期：2026-12-19）
12. World Bank. *Net bilateral aid flows from DAC donors, United Kingdom (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.GBRL.CD>（访问日期：2026-12-19）
13. World Bank. *Net bilateral aid flows from DAC donors, Hungary (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.HUNL.CD>（访问日期：2026-12-19）
