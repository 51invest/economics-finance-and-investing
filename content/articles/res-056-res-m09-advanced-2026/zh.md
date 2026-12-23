---
lang: zh-CN
title: 预测与机器学习：“预测任务”与“基线”的进阶专题
slug: res-m09-advanced-2026
summary: "围绕预测任务、基准模型、训练验证划分、过拟合与特征泄漏，说明机器学习在金融与经济预测中的正确使用边界。"
---

## 定义

预测任务先定义预测目标、时间跨度、样本范围和损失函数，再用模型从特征映射到结果。基线模型给出简单可解释的参照，如历史均值、随机游走或逻辑回归；训练集用于拟合参数，验证集用于调参，测试集只在最后评估一次，避免过拟合。 [1][2]

## 直觉

如果模型能准确预测明天股价，它应该先轻松打败“明天等于今天”的随机游走基线；若连基线都打不过，再复杂的神经网络也没有价值。随机切分数据会让模型偷偷看到未来，标准化时用了全样本均值也会泄漏信息，回测漂亮、实盘失灵往往来自这些细节。 [2][3]

## 正式表达

把本文机制写成条件链：预测目标与信息集 → 特征与基线 → 训练验证与时间切分 → 过拟合与样本外表现。在「随机切分泄漏」「基准随机游走」「时间切分加管道」「特征过多过拟合」四种教学情景中，过拟合与样本外表现分别取 62 / 100 / 114 / 48（预测可部署性指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

机器学习预测适用于样本量大、特征可稳定获得、数据生成过程变动较慢的任务。金融数据样本少、噪声大、非平稳且受制度变化影响，深度模型容易过拟合；若没有严格的时间切分、交易成本和容量评估，预测精度不等于可盈利。 [3][4]

## 例子与计算

假设用过去 10 年数据预测下月收益，随机 K 折交叉验证得到样本外 R²=0.12，看似有效；但随机折把未来月份混入训练，测试月份与训练月份相邻，信息泄漏使结果虚高。按时间滚动切分并只用训练窗口标准化后，R² 可能降到 0.01，再扣除换手成本后超额几乎消失。 [4][5]

| 情景 | 数值（预测可部署性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 随机切分泄漏 | 62 | -38 | -38.0% |
| 基准随机游走 | 100 | 0 | 0.0% |
| 时间切分加管道 | 114 | +14 | 14.0% |
| 特征过多过拟合 | 48 | -52 | -52.0% |

以基准随机游走（100 预测可部署性指数点）为参照，时间切分加管道为 114，差值为 114 − 100 = +14（预测可部署性指数点），相对变化为 (+14 ÷ 100) × 100% = 14.0%；特征过多过拟合为 48，相对基准差值为 48 − 100 = -52（预测可部署性指数点），相对变化为 (-52 ÷ 100) × 100% = -52.0%。机器学习在金融中的价值取决于严格的时间切分、稳健基线和经济逻辑；先问模型比随机游走高多少、扣成本后还剩多少，再谈复杂算法。

《预测与机器学习：“预测任务”与“基线”的进阶专题》表中的数值和百分比是在预测可部署性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把复杂模型和更多特征视为更先进，忽略基准模型；或把预测准确率和投资收益混为一谈。较高准确率可能只来自多数类预测，交易成本、滑点和尾部损失会让实盘结果大幅低于回测。 [1][5]

## 关联

- 先修：RES-026（预测与机器学习）；关联阅读：RES-026（预测与机器学习）、RES-032（预测与机器学习：样本外、过拟合与基线）。

## 图解

下面四幅图依次给出《预测与机器学习：“预测任务”与“基线”的进阶专题》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组预测可部署性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-056-zh-1-title res-056-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-056-zh-1-title">预测与机器学习：“预测任务”与“基线”的进阶专题 图 1</title>
    <desc id="res-056-zh-1-desc">图 1 展示《预测与机器学习：“预测任务”与“基线”的进阶专题》的机制链：预测目标与信息集、特征与基线、训练验证与时间切分、过拟合与样本外表现；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">预测目标与信息</text>
    <text x="58" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">集</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">特征与基线</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">训练验证与时间</text>
    <text x="282" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">切分</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">过拟合与样本外</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">表现</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">预测目标与信息 → 特征与基线 → 训练验证与时间 → 过拟合与样本外</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「预测目标与信息集」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-056-zh-2-title res-056-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-056-zh-2-title">预测与机器学习：“预测任务”与“基线”的进阶专题 图 2</title>
    <desc id="res-056-zh-2-desc">图 2 为《预测与机器学习：“预测任务”与“基线”的进阶专题》教学算例的情景对照：随机切分泄漏 62、基准随机游走 100、时间切分加管道 114、特征过多过拟合 48，单位 预测可部署性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">随机切分泄漏</text>
    <rect x="180" y="68" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="278" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准随机游走</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">时间切分加管道</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">特征过多过拟合</text>
    <rect x="180" y="200" width="72" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="258" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（62 / 100 / 114 / 48）。单位：预测可部署性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-056-zh-3-title res-056-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-056-zh-3-title">预测与机器学习：“预测任务”与“基线”的进阶专题 图 3</title>
    <desc id="res-056-zh-3-desc">图 3 复核《预测与机器学习：“预测任务”与“基线”的进阶专题》教学算例的四个情景数值：随机切分泄漏 62、基准随机游走 100、时间切分加管道 114、特征过多过拟合 48，基准 100，单位 预测可部署性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">随机切分泄</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">漏</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准随机游</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">走</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">时间切分加</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">管道</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">特征过多过</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">拟合</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：预测可部署性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-056-zh-4-title res-056-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-056-zh-4-title">预测与机器学习：“预测任务”与“基线”的进阶专题 图 4</title>
    <desc id="res-056-zh-4-desc">图 4 以两栏列出《预测与机器学习：“预测任务”与“基线”的进阶专题》的适用条件与失效边界：左栏为「预测目标与信息集」「特征与基线」「训练验证与时间切分」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「预测目标与信息集」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「特征与基线」到「训练验证与时间切分</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">」的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③机器学习在金融中的价值取决于严格的时</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">间切分、稳健基线和经济逻辑</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「过拟合与样本外表现」的度量口径或样</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「特征与基线」被外部冲击替代，观察不</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">到「训练验证与时间切分」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「预测目标与信息集」→「过拟合与样本外表现」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「预测目标与信息集」到「过拟合与样本外表现」的关系写成条件链。若只看到「预测目标与信息集」改善就断言「过拟合与样本外表现」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「随机切分泄漏」与「时间切分加管道」两种情景：特征与基线和训练验证与时间切分分别如何变化，进而把过拟合与样本外表现推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（时间切分加管道）。** 本文算例给出随机切分泄漏 62、基准随机游走 100、时间切分加管道 114、特征过多过拟合 48（单位：预测可部署性指数点）。计算时间切分加管道相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（特征过多过拟合）。** 计算特征过多过拟合 48 与随机切分泄漏 62 的差值和倍数（倍数保留两位小数），再计算特征过多过拟合相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax, Rice University的《Introductory Statistics 2e, 12.5 Prediction》。它能为本文关于「预测目标与信息集」或「特征与基线」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 62、100、114、48（随机切分泄漏、基准随机游走、时间切分加管道、特征过多过拟合；单位：预测可部署性指数点）。这些数字属于什么证据类型？如果一份报告写“特征过多过拟合情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“机器学习在金融中的价值取决于严格的时间切分、稳健基线和经济逻辑；先问模型比随机游走高多少、扣成本后还剩多少，再谈复杂算法。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-026《预测与机器学习》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「特征与基线→训练验证与时间切分」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「过拟合与样本外表现」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“机器学习在金融中的价值取决于严格的时间切分、稳健基线和经济逻辑；先问模型比随机游走高多少、扣成本后还剩多少，再谈复杂算法。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景特征过多过拟合（48 预测可部署性指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把随机切分泄漏、基准随机游走、时间切分加管道、特征过多过拟合标为 62 / 100 / 114 / 48（预测可部署性指数点）。如果一篇报告只引用时间切分加管道（114）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「过拟合与样本外表现」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「预测目标与信息集→特征与基线→训练验证与时间切分→过拟合与样本外表现」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「预测目标与信息集」→「特征与基线」→「训练验证与时间切分」→「过拟合与样本外表现」；若「特征与基线」或「训练验证与时间切分」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「随机切分泄漏」情景下，特征与基线与训练验证与时间切分的组合使过拟合与样本外表现为 62（预测可部署性指数点）；在「时间切分加管道」情景下二者改善，过拟合与样本外表现升至 114。若特征与基线被外部制度或价格因素抵消，或训练验证与时间切分无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 114 − 100 = +14（预测可部署性指数点）；相对变化 (+14 ÷ 100) × 100% = 14.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 62 = -14（预测可部署性指数点）；倍数 48 ÷ 62 ≈ 0.77；相对基准 (48 − 100) ÷ 100 × 100% = -52.0%。四个情景中最低的是特征过多过拟合（48），最高的是时间切分加管道（114）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「预测目标与信息集」「特征与基线」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「训练验证与时间切分」到「过拟合与样本外表现」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按预测可部署性指数点口径构造的教学情景：特征过多过拟合取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（过拟合与样本外表现）；②单位（预测可部署性指数点）与基准情景（基准随机游走，基准值 100）；③四个情景标签及取值（随机切分泄漏、基准随机游走、时间切分加管道、特征过多过拟合）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「预测目标与信息集」之外的外部冲击同时改变了「特征与基线」与「过拟合与样本外表现」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「训练验证与时间切分」的度量失真。可检验含义：控制外部冲击或更换数据口径后，过拟合与样本外表现的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「特征与基线」和「训练验证与时间切分」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的预测可部署性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「特征与基线」的运作方式是否相同；②「训练验证与时间切分」的约束、成本或制度条件是否可比；③预测可部署性指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“机器学习在金融中的价值取决于严格的时间切分、稳健基线和经济逻辑；先问模型比随机游走高多少、扣成本后还剩多少，再谈复杂算法。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（预测可部署性指数点）、基准（基准随机游走，基准值 100）与四个情景标签；③独立复算差值和百分比（如 114 − 100 = +14，14.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准随机游走（100）及其他情景随机切分泄漏、特征过多过拟合。准确表述：在预测可部署性指数点口径的教学假设下，时间切分加管道取 114，用于演示「特征与基线→训练验证与时间切分」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量训练验证与时间切分与过拟合与样本外表现，可排除只凭「预测目标与信息集」变化就推断结果的误读；第二类是对照或反事实证据：找到「特征与基线」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准随机游走」为基准情景，观察①「预测目标与信息集」的变化指标；②「特征与基线」与「训练验证与时间切分」的中间指标；③「过拟合与样本外表现」的结果指标（用预测可部署性指数点或同口径度量）。边界：机器学习在金融中的价值取决于严格的时间切分、稳健基线和经济逻辑；先问模型比随机游走高多少、扣成本后还剩多少，再谈复杂算法。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Introductory Statistics 2e, 12.5 Prediction（OpenStax, Rice University） | 核对「预测目标与信息集」与「特征与基线」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] The ABC recommendations for validation of supervised machine learning results in biomedical sciences（Frontiers in Big Data 5, 979465） | 核对「特征与基线」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Forecasting: Principles and Practice, 3rd edition（OTexts, 2021） | 核对「训练验证与时间切分」到「过拟合与样本外表现」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Common pitfalls and recommended practices（scikit-learn documentation） | 提供「过拟合与样本外表现」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Machine Learning: The High-Interest Credit Card of Technical Debt（Google Research, 2014） | 补充「预测目标与信息集」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] NIST data and standards（NIST） | 核对「预测目标与信息集」与「特征与基线」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] OECD data（OECD） | 核对「特征与基线」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] Seasonal adjustment（Office for National Statistics (UK)） | 核对「训练验证与时间切分」到「过拟合与样本外表现」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] Adolescents out of school, female (% of female lower secondary school age) — World Development Indicators（World Bank） | 提供「过拟合与样本外表现」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] Employees-Bottom 40 Percent (%) — World Bank Open Data indicator（World Bank） | 补充「预测目标与信息集」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] Employees-Top 60 Percent (%) — World Bank Open Data indicator（World Bank） | 核对「预测目标与信息集」与「特征与基线」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] Employers (%) — World Bank Open Data indicator（World Bank） | 核对「特征与基线」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [13] Employers-Bottom 40 Percent (%) — World Bank Open Data indicator（World Bank） | 核对「训练验证与时间切分」到「过拟合与样本外表现」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |

《预测与机器学习：“预测任务”与“基线”的进阶专题》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-RES-026-01"></div>

## 来源

1. OpenStax. *Introductory Statistics 2e, 12.5 Prediction*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction>（访问日期：2026-11-21）
2. Davide Chicco and Giuseppe Jurman. *The ABC recommendations for validation of supervised machine learning results in biomedical sciences*. Frontiers in Big Data 5, 979465. <https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2022.979465/full>（访问日期：2026-11-21）
3. Rob J. Hyndman and George Athanasopoulos. *Forecasting: Principles and Practice, 3rd edition*. OTexts, 2021. <https://otexts.com/fpp3/>（访问日期：2026-11-21）
4. scikit-learn developers. *Common pitfalls and recommended practices*. scikit-learn documentation. <https://scikit-learn.org/stable/common_pitfalls.html>（访问日期：2026-11-21）
5. D. Sculley, Gary Holt, Daniel Golovin, Eugene Davydov, Todd Phillips, Dietmar Ebner, Vinay Chaudhary, Michael Young, Jean-François Crespo and Dan Dennison. *Machine Learning: The High-Interest Credit Card of Technical Debt*. Google Research, 2014. <https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/>（访问日期：2026-11-21）
6. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
7. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
8. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-11-25）
9. World Bank. *Adolescents out of school, female (% of female lower secondary school age) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.UNER.LO.FE.ZS>（访问日期：2026-12-19）
10. World Bank. *Employees-Bottom 40 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employee.B40>（访问日期：2026-12-19）
11. World Bank. *Employees-Top 60 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employee.T60>（访问日期：2026-12-19）
12. World Bank. *Employers (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employer.All>（访问日期：2026-12-19）
13. World Bank. *Employers-Bottom 40 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employer.B40>（访问日期：2026-12-19）
