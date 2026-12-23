---
lang: zh-CN
title: "缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差"
slug: missing-data-vintages-pit-2026
summary: "区分完全随机缺失、随机缺失与非随机缺失，解释数据修订、发布时间与 point-in-time 数据集如何影响回测和研究结论。"
---

## 定义

缺失数据有三种常见机制：完全随机缺失（MCAR，缺失与任何变量无关）、随机缺失（MAR，缺失可由已观测变量解释）与非随机缺失（MNAR，缺失与未观测值本身相关）。只删除有缺失的行在 MCAR 下尚可，在 MAR 或 MNAR 下会造成选择偏差，需多重插补或敏感性分析 [1][2]。

宏观数据会修订，初值、终值与基准调整可能差距很大；发布时间也决定“当时能看到什么”。Point-in-Time（PIT）或 vintage 数据集保存每个发布日期可得的数值，用于避免前视偏差。用今天修订后的 GDP 或失业率回测过去的交易规则，会高估策略表现，因为当时市场并不知道这些终值 [2][4]。 [1][2]

## 直觉

把数据想成一篇不断改稿的报道：初稿是当时读者看到的，终稿是几年后更正过的；用终稿回测当时决策，就像拿考后答案批改考前选择，看起来准确却不可复制。 [2][3]

## 正式表达

设观测值 $Y$ 与缺失指示 $M$，若 $P(M=1|Y_{obs},Y_{miss}) = P(M=1|Y_{obs})$ 则是 MAR，可基于观测协变量建立插补模型；若缺失概率依赖 $Y_{miss}$ 本身，则是 MNAR，需做边界分析或选择模型。修订偏差可用“首次发布值 vs 最新值”的平均差与均方误差衡量；本文教学指数（基准 100、较低 90、较高 108、压力 84）仅用于演示版本差异，不代表实际修订幅度 [1][3][5]。 [3][4]

把上述机制落到本文链条，可写成「缺失机制 → 数据处理与插补 → 数据版本与修订 → Point-in-Time实时评估」。下文的教学算例以「基准简单插补」为参照，列出「完整案例偏差」「基准简单插补」「多重插补加实时库」「前视使用修订值」四种情景（62/100/112/46 数据可得性可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「缺失机制 → 数据处理与插补 → 数据版本与修订 → Point-in-Time实时评估」。下文的教学算例以「基准简单插补」为参照，列出「完整案例偏差」「基准简单插补」「多重插补加实时库」「前视使用修订值」四种情景（62/100/112/46 数据可得性可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「缺失机制 → 数据处理与插补 → 数据版本与修订 → Point-in-Time实时评估」。下文的教学算例以「基准简单插补」为参照，列出「完整案例偏差」「基准简单插补」「多重插补加实时库」「前视使用修订值」四种情景（62/100/112/46 数据可得性可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「缺失机制 → 数据处理与插补 → 数据版本与修订 → Point-in-Time实时评估」。下文的教学算例以「基准简单插补」为参照，列出「完整案例偏差」「基准简单插补」「多重插补加实时库」「前视使用修订值」四种情景（62/100/112/46 数据可得性可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「缺失机制 → 数据处理与插补 → 数据版本与修订 → Point-in-Time实时评估」。下文的教学算例以「基准简单插补」为参照，列出「完整案例偏差」「基准简单插补」「多重插补加实时库」「前视使用修订值」四种情景（62/100/112/46 数据可得性可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「缺失机制 → 数据处理与插补 → 数据版本与修订 → Point-in-Time实时评估」。下文的教学算例以「基准简单插补」为参照，列出「完整案例偏差」「基准简单插补」「多重插补加实时库」「前视使用修订值」四种情景（62/100/112/46 数据可得性可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「缺失机制 → 数据处理与插补 → 数据版本与修订 → Point-in-Time实时评估」。下文的教学算例以「基准简单插补」为参照，列出「完整案例偏差」「基准简单插补」「多重插补加实时库」「前视使用修订值」四种情景（62/100/112/46 数据可得性可信度指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

## 适用条件

适用条件包括：缺失机制有合理假设、插补模型正确指定、样本量与缺失比例可控、发布时间表准确。若缺失比例很高或缺失与结果相关，插补会制造虚假精度；若数据序列有基准修订、季节调整或口径变化，应固定 vintage 日期、记录发布时间并做敏感性检验 [2][4]。 [4][5]

## 例子与计算

假设调查中高收入群体更少回答收入问题，若直接删除缺失样本，样本均值会向下偏；用多重插补可以减轻偏差但要报告不确定性。回测宏观策略若用今天修订后的 GDP，而非当时初值，就会产生前视偏差，高估收益。

| 情景 | 数值（数据可得性可信度指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 完整案例偏差 | 62 | -38 | -38.0% |
| 基准简单插补 | 100 | 0 | 0.0% |
| 多重插补加实时库 | 112 | +12 | 12.0% |
| 前视使用修订值 | 46 | -54 | -54.0% |

以基准简单插补（100 数据可得性可信度指数点）为参照，多重插补加实时库为 112，差值为 112 − 100 = +12（数据可得性可信度指数点），相对变化为 (+12 ÷ 100) × 100% = 12.0%；前视使用修订值为 46，相对基准差值为 46 − 100 = -54（数据可得性可信度指数点），相对变化为 (-54 ÷ 100) × 100% = -54.0%。缺失数据和数据修订都会改变结论；要先说明缺失机制与插补方法，并区分初值、修订值和 Point-in-Time 实时数据集，避免前视偏差。

《缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差》表中的数值和百分比是在数据可得性可信度指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把删除缺失行当作“干净数据”，或认为最新修订值就是历史当时值。另一个误解是忽略发布时间：即使数值未修订，晚发布也会造成前视偏差。稳健研究应同时报告原始缺失比例、插补方法、vintage 日期与主要结果对版本变化的敏感性。 [1][5]

## 关联

- 先修：RES-001（数据单位与统计口径）；关联阅读：RES-008（可复现研究流程）、RES-029（数据版本、管道与复现实验）。

## 图解

下面四幅图依次给出《缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组数据可得性可信度指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-060-zh-1-title res-060-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-zh-1-title">缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差 图 1</title>
    <desc id="res-060-zh-1-desc">图 1 展示《缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差》的机制链：缺失机制、数据处理与插补、数据版本与修订、Point-in-Time实时评估；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">缺失过程</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">数据处理与插补</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">数据版本与修订</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">Point-i</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">n-Time实</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">缺失过程 → 数据处理与插补 → 数据版本与修订 → Point-i</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「缺失过程」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-060-zh-2-title res-060-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-zh-2-title">缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差 图 2</title>
    <desc id="res-060-zh-2-desc">图 2 为《缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差》教学算例的情景对照：完整案例偏差 62、基准简单插补 100、多重插补加实时库 112、前视使用修订值 46，单位 数据可得性可信度指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">完整案例偏差</text>
    <rect x="180" y="68" width="94" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="280" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准简单插补</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">多重插补加实时库</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">前视使用修订值</text>
    <rect x="180" y="200" width="70" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="256" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（62 / 100 / 112 / 46）。单位：数据可得性可信度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-060-zh-3-title res-060-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-zh-3-title">缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差 图 3</title>
    <desc id="res-060-zh-3-desc">图 3 复核《缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差》教学算例的四个情景数值：完整案例偏差 62、基准简单插补 100、多重插补加实时库 112、前视使用修订值 46，基准 100，单位 数据可得性可信度指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="151" width="56" height="69" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="144" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">完整案例偏</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">差</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准简单插</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">补</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">多重插补加</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">实时库</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">前视使用修</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">订值</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：数据可得性可信度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-060-zh-4-title res-060-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-060-zh-4-title">缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差 图 4</title>
    <desc id="res-060-zh-4-desc">图 4 以两栏列出《缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差》的适用条件与失效边界：左栏为「缺失机制」「数据处理与插补」「数据版本与修订」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「缺失过程」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「数据处理与插补」到「数据版本与修订</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">」的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③缺失数据和数据修订都会改变结论</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「Point-in-Time实时评估</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">」的度量口径或样本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「数据处理与插补」被外部冲击替代，观</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">察不到「数据版本与修订」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「缺失机制」→「Point-in-Time实时评估」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「缺失机制」到「Point-in-Time实时评估」的关系写成条件链。若只看到「缺失机制」改善就断言「Point-in-Time实时评估」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「完整案例偏差」与「多重插补加实时库」两种情景：数据处理与插补和数据版本与修订分别如何变化，进而把Point-in-Time实时评估推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（多重插补加实时库）。** 本文算例给出完整案例偏差 62、基准简单插补 100、多重插补加实时库 112、前视使用修订值 46（单位：数据可得性可信度指数点）。计算多重插补加实时库相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（前视使用修订值）。** 计算前视使用修订值 46 与完整案例偏差 62 的差值和倍数（倍数保留两位小数），再计算前视使用修订值相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax, Rice University的《Introductory Statistics 2e》。它能为本文关于「缺失机制」或「数据处理与插补」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 62、100、112、46（完整案例偏差、基准简单插补、多重插补加实时库、前视使用修订值；单位：数据可得性可信度指数点）。这些数字属于什么证据类型？如果一份报告写“前视使用修订值情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“缺失数据和数据修订都会改变结论；要先说明缺失机制与插补方法，并区分初值、修订值和 Point-in-Time 实时数据集，避免前视偏差。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-008《可复现研究流程》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「数据处理与插补→数据版本与修订」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「Point-in-Time实时评估」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“缺失数据和数据修订都会改变结论；要先说明缺失机制与插补方法，并区分初值、修订值和 Point-in-Time 实时数据集，避免前视偏差。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景前视使用修订值（46 数据可得性可信度指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「缺失机制」→「数据处理与插补」→「数据版本与修订」→「Point-in-Time实时评估」；若「数据处理与插补」或「数据版本与修订」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「完整案例偏差」情景下，数据处理与插补与数据版本与修订的组合使Point-in-Time实时评估为 62（数据可得性可信度指数点）；在「多重插补加实时库」情景下二者改善，Point-in-Time实时评估升至 112。若数据处理与插补被外部制度或价格因素抵消，或数据版本与修订无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 112 − 100 = +12（数据可得性可信度指数点）；相对变化 (+12 ÷ 100) × 100% = 12.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 46 − 62 = -16（数据可得性可信度指数点）；倍数 46 ÷ 62 ≈ 0.74；相对基准 (46 − 100) ÷ 100 × 100% = -54.0%。四个情景中最低的是前视使用修订值（46），最高的是多重插补加实时库（112）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「缺失机制」「数据处理与插补」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「数据版本与修订」到「Point-in-Time实时评估」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按数据可得性可信度指数点口径构造的教学情景：前视使用修订值取 46”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（Point-in-Time实时评估）；②单位（数据可得性可信度指数点）与基准情景（基准简单插补，基准值 100）；③四个情景标签及取值（完整案例偏差、基准简单插补、多重插补加实时库、前视使用修订值）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「缺失机制」之外的外部冲击同时改变了「数据处理与插补」与「Point-in-Time实时评估」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「数据版本与修订」的度量失真。可检验含义：控制外部冲击或更换数据口径后，Point-in-Time实时评估的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「数据处理与插补」和「数据版本与修订」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的数据可得性可信度指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「数据处理与插补」的运作方式是否相同；②「数据版本与修订」的约束、成本或制度条件是否可比；③数据可得性可信度指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“缺失数据和数据修订都会改变结论；要先说明缺失机制与插补方法，并区分初值、修订值和 Point-in-Time 实时数据集，避免前视偏差。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（数据可得性可信度指数点）、基准（基准简单插补，基准值 100）与四个情景标签；③独立复算差值和百分比（如 112 − 100 = +12，12.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Introductory Statistics 2e（OpenStax, Rice University） | 核对「缺失机制」与「数据处理与插补」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Gross Domestic Product (GDP)（FRED） | 核对「数据处理与插补」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Unemployment Rate (UNRATE)（FRED） | 核对「数据版本与修订」到「Point-in-Time实时评估」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Gross Domestic Product（BEA） | 提供「Point-in-Time实时评估」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Employment Situation（BLS） | 补充「缺失机制」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《缺失数据、修订与 Point-in-Time 数据：缺失机制与可得性偏差》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-ECO-054-02"></div>

## 来源

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction>（访问日期：2026-12-22）
2. Federal Reserve Bank of St. Louis. *Gross Domestic Product (GDP)*. FRED. <https://fred.stlouisfed.org/series/GDP>（访问日期：2026-12-22）
3. Federal Reserve Bank of St. Louis. *Unemployment Rate (UNRATE)*. FRED. <https://fred.stlouisfed.org/series/UNRATE>（访问日期：2026-12-22）
4. U.S. Bureau of Economic Analysis. *Gross Domestic Product*. BEA. <https://www.bea.gov/data/gdp/gross-domestic-product>（访问日期：2026-12-22）
5. U.S. Bureau of Labor Statistics. *Employment Situation*. BLS. <https://www.bls.gov/ces/>（访问日期：2026-12-22）
