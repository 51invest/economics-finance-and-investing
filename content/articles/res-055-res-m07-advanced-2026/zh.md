---
lang: zh-CN
title: 因果推断：“因果图”与“混杂”的进阶专题
slug: res-m07-advanced-2026
summary: "以因果图、混杂、碰撞变量和中介为工具，说明如何区分相关与因果，以及哪些变量应该控制、哪些不能控制。"
---

## 定义

因果图用有向边表示变量之间的因果假设，箭头从原因指向结果。混杂变量同时影响处理和结果，不控制会产生遗漏变量偏差；碰撞变量是两个原因的共同结果，控制它会人为制造相关；中介位于因果链中间，控制它会阻断总效应。 [1][2]

## 直觉

冰激凌销量和溺水人数相关，但真正原因是气温，控制气温后相关大幅减弱；若只看销售员能力和业绩，能力可能是业绩的原因，也可能是被业绩筛选出来的结果，把高绩效样本挑出来会制造虚假关系。画因果图能逼你说明“谁影响谁”。 [2][3]

## 正式表达

把本文机制写成条件链：因果假设 → 混杂与选择路径 → 识别策略 → 效应估计与反事实。在「未控制混杂」「基准控制策略」「因果图加准实验」「碰撞变量偏差」四种教学情景中，效应估计与反事实分别取 60 / 100 / 114 / 48（推断可信度指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

因果图方法适用于可以明确变量角色、因果方向大体稳定且数据足够的研究设计。若存在未观测混杂、双向因果、测量误差或复杂制度反馈，仅靠控制变量无法识别因果，需要工具变量、断点回归、双重差分等准实验设计。 [3][4]

## 例子与计算

假设研究教育对收入的影响，年龄、家庭背景和地区同时影响教育与收入，属于混杂变量；若把“是否担任经理”也放进回归，而教育通过能力影响经理职位，它可能是中介，控制后会低估教育总效应。若只挑高收入者研究，则可能因选择产生碰撞偏差。 [4][5]

| 情景 | 数值（推断可信度指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 未控制混杂 | 60 | -40 | -40.0% |
| 基准控制策略 | 100 | 0 | 0.0% |
| 因果图加准实验 | 114 | +14 | 14.0% |
| 碰撞变量偏差 | 48 | -52 | -52.0% |

以基准控制策略（100 推断可信度指数点）为参照，因果图加准实验为 114，差值为 114 − 100 = +14（推断可信度指数点），相对变化为 (+14 ÷ 100) × 100% = 14.0%；碰撞变量偏差为 48，相对基准差值为 48 − 100 = -52（推断可信度指数点），相对变化为 (-52 ÷ 100) × 100% = -52.0%。识别因果要先画因果图，再决定控制、分层或设计准实验；不是控制越多越好，控制混杂需要，控制中介和碰撞变量反而有害，未观测混杂要靠研究设计解决。

《因果推断：“因果图”与“混杂”的进阶专题》表中的数值和百分比是在推断可信度指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是认为“控制变量越多越准确”。控制中介会抹掉真实总效应，控制碰撞变量会引入选择偏差，控制结果之后发生的变量更是错误；变量选择必须基于因果图，而不是数据可得性。 [1][5]

## 关联

- 先修：RES-014（控制变量与混杂）；关联阅读：RES-014（控制变量与混杂）、RES-015（因果关系与识别）。

## 图解

下面四幅图依次给出《因果推断：“因果图”与“混杂”的进阶专题》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组推断可信度指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-055-zh-1-title res-055-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-055-zh-1-title">因果推断：“因果图”与“混杂”的进阶专题 图 1</title>
    <desc id="res-055-zh-1-desc">图 1 展示《因果推断：“因果图”与“混杂”的进阶专题》的机制链：因果假设、混杂与选择路径、识别策略、效应估计与反事实；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">关联假设</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">混杂与选择路径</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">识别策略</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">效应估计与反事</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">实</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">关联假设 → 混杂与选择路径 → 识别策略 → 效应估计与反事</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「关联假设」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-055-zh-2-title res-055-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-055-zh-2-title">因果推断：“因果图”与“混杂”的进阶专题 图 2</title>
    <desc id="res-055-zh-2-desc">图 2 为《因果推断：“因果图”与“混杂”的进阶专题》教学算例的情景对照：未控制混杂 60、基准控制策略 100、因果图加准实验 114、碰撞变量偏差 48，单位 推断可信度指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">未控制混杂</text>
    <rect x="180" y="68" width="89" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="275" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">60</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准控制策略</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">关联图加准实验</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">碰撞变量偏差</text>
    <rect x="180" y="200" width="72" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="258" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（60 / 100 / 114 / 48）。单位：推断可信度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-055-zh-3-title res-055-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-055-zh-3-title">因果推断：“因果图”与“混杂”的进阶专题 图 3</title>
    <desc id="res-055-zh-3-desc">图 3 复核《因果推断：“因果图”与“混杂”的进阶专题》教学算例的四个情景数值：未控制混杂 60、基准控制策略 100、因果图加准实验 114、碰撞变量偏差 48，基准 100，单位 推断可信度指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="158" width="56" height="62" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="151" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">60</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">未控制混杂</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准控制策</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">略</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">关联图加准</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">实验</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">碰撞变量偏</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">差</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：推断可信度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-055-zh-4-title res-055-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-055-zh-4-title">因果推断：“因果图”与“混杂”的进阶专题 图 4</title>
    <desc id="res-055-zh-4-desc">图 4 以两栏列出《因果推断：“因果图”与“混杂”的进阶专题》的适用条件与失效边界：左栏为「因果假设」「混杂与选择路径」「识别策略」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「关联假设」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「混杂与选择路径」到「识别策略」的传</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③识别关联要先画关联图，再决定控制、分</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">层或设计准实验</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「效应估计与反事实」的度量口径或样本</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「混杂与选择路径」被外部冲击替代，观</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">察不到「识别策略」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「因果假设」→「效应估计与反事实」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「因果假设」到「效应估计与反事实」的关系写成条件链。若只看到「因果假设」改善就断言「效应估计与反事实」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「未控制混杂」与「因果图加准实验」两种情景：混杂与选择路径和识别策略分别如何变化，进而把效应估计与反事实推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（因果图加准实验）。** 本文算例给出未控制混杂 60、基准控制策略 100、因果图加准实验 114、碰撞变量偏差 48（单位：推断可信度指数点）。计算因果图加准实验相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（碰撞变量偏差）。** 计算碰撞变量偏差 48 与未控制混杂 60 的差值和倍数（倍数保留两位小数），再计算碰撞变量偏差相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax的《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》。它能为本文关于「因果假设」或「混杂与选择路径」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 60、100、114、48（未控制混杂、基准控制策略、因果图加准实验、碰撞变量偏差；单位：推断可信度指数点）。这些数字属于什么证据类型？如果一份报告写“碰撞变量偏差情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“识别因果要先画因果图，再决定控制、分层或设计准实验；不是控制越多越好，控制混杂需要，控制中介和碰撞变量反而有害，未观测混杂要靠研究设计解决。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-014《控制变量与混杂》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「混杂与选择路径→识别策略」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「效应估计与反事实」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“识别因果要先画因果图，再决定控制、分层或设计准实验；不是控制越多越好，控制混杂需要，控制中介和碰撞变量反而有害，未观测混杂要靠研究设计解决。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景碰撞变量偏差（48 推断可信度指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把未控制混杂、基准控制策略、因果图加准实验、碰撞变量偏差标为 60 / 100 / 114 / 48（推断可信度指数点）。如果一篇报告只引用因果图加准实验（114）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「效应估计与反事实」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「因果假设→混杂与选择路径→识别策略→效应估计与反事实」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「因果假设」→「混杂与选择路径」→「识别策略」→「效应估计与反事实」；若「混杂与选择路径」或「识别策略」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「未控制混杂」情景下，混杂与选择路径与识别策略的组合使效应估计与反事实为 60（推断可信度指数点）；在「因果图加准实验」情景下二者改善，效应估计与反事实升至 114。若混杂与选择路径被外部制度或价格因素抵消，或识别策略无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 114 − 100 = +14（推断可信度指数点）；相对变化 (+14 ÷ 100) × 100% = 14.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 60 = -12（推断可信度指数点）；倍数 48 ÷ 60 ≈ 0.80；相对基准 (48 − 100) ÷ 100 × 100% = -52.0%。四个情景中最低的是碰撞变量偏差（48），最高的是因果图加准实验（114）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「因果假设」「混杂与选择路径」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「识别策略」到「效应估计与反事实」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按推断可信度指数点口径构造的教学情景：碰撞变量偏差取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（效应估计与反事实）；②单位（推断可信度指数点）与基准情景（基准控制策略，基准值 100）；③四个情景标签及取值（未控制混杂、基准控制策略、因果图加准实验、碰撞变量偏差）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「因果假设」之外的外部冲击同时改变了「混杂与选择路径」与「效应估计与反事实」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「识别策略」的度量失真。可检验含义：控制外部冲击或更换数据口径后，效应估计与反事实的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「混杂与选择路径」和「识别策略」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的推断可信度指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「混杂与选择路径」的运作方式是否相同；②「识别策略」的约束、成本或制度条件是否可比；③推断可信度指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“识别因果要先画因果图，再决定控制、分层或设计准实验；不是控制越多越好，控制混杂需要，控制中介和碰撞变量反而有害，未观测混杂要靠研究设计解决。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（推断可信度指数点）、基准（基准控制策略，基准值 100）与四个情景标签；③独立复算差值和百分比（如 114 − 100 = +14，14.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准控制策略（100）及其他情景未控制混杂、碰撞变量偏差。准确表述：在推断可信度指数点口径的教学假设下，因果图加准实验取 114，用于演示「混杂与选择路径→识别策略」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量识别策略与效应估计与反事实，可排除只凭「因果假设」变化就推断结果的误读；第二类是对照或反事实证据：找到「混杂与选择路径」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准控制策略」为基准情景，观察①「因果假设」的变化指标；②「混杂与选择路径」与「识别策略」的中间指标；③「效应估计与反事实」的结果指标（用推断可信度指数点或同口径度量）。边界：识别因果要先画因果图，再决定控制、分层或设计准实验；不是控制越多越好，控制混杂需要，控制中介和碰撞变量反而有害，未观测混杂要靠研究设计解决。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling（OpenStax） | 核对「因果假设」与「混杂与选择路径」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Introductory Statistics 2e, 1.4 Experimental Design and Ethics（OpenStax） | 核对「混杂与选择路径」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] e-Handbook of Statistical Methods, 5.3.3.2 Randomized block designs（National Institute of Standards and Technology） | 核对「识别策略」到「效应估计与反事实」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] DataBank（World Bank） | 提供「效应估计与反事实」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] NIST data and standards（NIST） | 补充「因果假设」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] OECD data（OECD） | 核对「因果假设」与「混杂与选择路径」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] Seasonal adjustment（Office for National Statistics (UK)） | 核对「混杂与选择路径」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks, flows and accounting rules" and Chapter 13 "The balance sheet"（United Nations） | 核对「识别策略」到「效应估计与反事实」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] National assessment for learning outcomes in Laos, grade 5, world around us (proficiency) — World Bank Open Data indicator（World Bank） | 提供「效应估计与反事实」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] TIMSS in Moldova, Science (mean score) — World Bank Open Data indicator（World Bank） | 补充「因果假设」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] National assessment for learning outcomes in Niger, CM2, French, minimal competency (%) — World Bank Open Data indicator（World Bank） | 核对「因果假设」与「混杂与选择路径」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] Employees (%) — World Bank Open Data indicator（World Bank） | 核对「混杂与选择路径」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |

《因果推断：“因果图”与“混杂”的进阶专题》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-RES-014-01"></div>

## 来源

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling>（访问日期：2026-10-30）
2. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 1.4 Experimental Design and Ethics*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/1-4-experimental-design-and-ethics>（访问日期：2026-10-30）
3. NIST/SEMATECH. *e-Handbook of Statistical Methods, 5.3.3.2 Randomized block designs*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/pri/section3/pri332.htm>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-11-25）
8. European Commission; International Monetary Fund; Organisation for Economic Co-operation and Development; United Nations; World Bank. *System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks, flows and accounting rules" and Chapter 13 "The balance sheet"*. United Nations. <https://unstats.un.org/unsd/nationalaccount/docs/SNA2008.pdf>（访问日期：2026-11-03）
9. World Bank. *National assessment for learning outcomes in Laos, grade 5, world around us (proficiency) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.9_LAO.LEAR.TEST.5.WORLD.PROF>（访问日期：2026-12-19）
10. World Bank. *TIMSS in Moldova, Science (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.9_MDA.TIMSS.SCIEN.MEAN>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Niger, CM2, French, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.9_NER.LEAR.TEST.CM2.FR.MIN>（访问日期：2026-12-19）
12. World Bank. *Employees (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employee.All>（访问日期：2026-12-19）
