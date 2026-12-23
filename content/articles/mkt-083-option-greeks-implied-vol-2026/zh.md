---
lang: zh-CN
title: "期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减"
slug: option-greeks-implied-vol-2026
summary: "解释期权价格对标的、波动率、时间与利率的敏感度，比较动态对冲、gamma 风险与波动率曲面。"
---

## 定义

期权希腊值衡量价格对不同因素的敏感度：delta 对标的资产价格的一阶敏感度，gamma 对 delta 的变化率，vega 对隐含波动率，theta 对时间流逝，rho 对利率。它们不是独立常数，随价格、时间与波动率变化。

隐含波动率由期权市场价格反推，反映市场对未来波动的定价；不同执行价与到期形成波动率曲面（微笑/偏斜/期限结构）。买入期权支付 theta 与 vega，卖出期权收取权利金但承担 gamma 与尾部风险；动态 delta 对冲可降低方向风险但不能消除波动率与跳跃风险。 [1][2]

## 直觉

把期权想成汽车保险：delta 像车价变化对保单价值的影响，gamma 像事故概率变化带来的非线性，vega 像保费对风险预期的敏感度，theta 像每天过去保单时间价值减少；卖出保险收保费看似稳定，遇到大事故会集中赔付。 [2][3]

## 正式表达

做市商与期权卖方需管理 gamma：接近到期且平值时 gamma 大，标的小幅变动会迫使频繁对冲，放大市场波动；波动率曲面期限结构反映事件风险与供需。隐含波动率高不一定意味着贵，可能反映实际尾部风险或流动性溢价。 [3][4]

把上述机制落到本文链条，可写成「标的与执行价 → Delta与Gamma → 隐含波动率Vega → 时间衰减Theta」。下文的教学算例以「基准平值」为参照，列出「深度虚值」「基准平值」「高波动率」「临近到期」四种情景（62/100/114/48 期权风险调整价值指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「标的与执行价 → Delta与Gamma → 隐含波动率Vega → 时间衰减Theta」。下文的教学算例以「基准平值」为参照，列出「深度虚值」「基准平值」「高波动率」「临近到期」四种情景（62/100/114/48 期权风险调整价值指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「标的与执行价 → Delta与Gamma → 隐含波动率Vega → 时间衰减Theta」。下文的教学算例以「基准平值」为参照，列出「深度虚值」「基准平值」「高波动率」「临近到期」四种情景（62/100/114/48 期权风险调整价值指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「标的与执行价 → Delta与Gamma → 隐含波动率Vega → 时间衰减Theta」。下文的教学算例以「基准平值」为参照，列出「深度虚值」「基准平值」「高波动率」「临近到期」四种情景（62/100/114/48 期权风险调整价值指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「标的与执行价 → Delta与Gamma → 隐含波动率Vega → 时间衰减Theta」。下文的教学算例以「基准平值」为参照，列出「深度虚值」「基准平值」「高波动率」「临近到期」四种情景（62/100/114/48 期权风险调整价值指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「标的与执行价 → Delta与Gamma → 隐含波动率Vega → 时间衰减Theta」。下文的教学算例以「基准平值」为参照，列出「深度虚值」「基准平值」「高波动率」「临近到期」四种情景（62/100/114/48 期权风险调整价值指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「标的与执行价 → Delta与Gamma → 隐含波动率Vega → 时间衰减Theta」。下文的教学算例以「基准平值」为参照，列出「深度虚值」「基准平值」「高波动率」「临近到期」四种情景（62/100/114/48 期权风险调整价值指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

## 适用条件

常见误解是只看 delta 就认为风险已对冲，忽略 gamma、vega 与跳跃；或把隐含波动率当预测。期权策略应明确最大损失、时间衰减与尾部情景，不使用杠杆超过承受能力。 [4][5]

## 例子与计算

假设标的 100 元、行权价 100 元、剩余 30 天的看涨期权。标的涨 1 元时 Delta 约 0.5，期权涨约 0.5 元；波动率上升时 Vega 为正，期权更贵；临近到期若标的仍在 100 元附近，Theta 每日侵蚀时间价值，虚值期权可能归零。

| 情景 | 数值（期权风险调整价值指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 深度虚值 | 62 | -38 | -38.0% |
| 基准平值 | 100 | 0 | 0.0% |
| 高波动率 | 114 | +14 | 14.0% |
| 临近到期 | 48 | -52 | -52.0% |

以基准平值（100 期权风险调整价值指数点）为参照，高波动率为 114，差值为 114 − 100 = +14（期权风险调整价值指数点），相对变化为 (+14 ÷ 100) × 100% = 14.0%；临近到期为 48，相对基准差值为 48 − 100 = -52（期权风险调整价值指数点），相对变化为 (-52 ÷ 100) × 100% = -52.0%。期权价格对标的、波动率和时间的敏感度彼此联动；Delta 对冲只能中和一阶风险，Gamma、Vega 和 Theta 决定路径依赖与尾部损益。

《期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减》表中的数值和百分比是在期权风险调整价值指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把相关关系当成因果、把名义变化当成实际变化、把教学算例当成实测数据，或者忽略来源只覆盖其明确表述的范围。 [1][5]

## 关联

- 先修：FIN-010（单利与复利）；关联阅读：MKT-019（期权的权利义务与收益结构）、MKT-034（期权定价与波动率曲面）。

## 图解

下面四幅图依次给出《期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组期权风险调整价值指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="mkt-083-zh-1-title mkt-083-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-083-zh-1-title">期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减 图 1</title>
    <desc id="mkt-083-zh-1-desc">图 1 展示《期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减》的机制链：标的与执行价、Delta与Gamma、隐含波动率Vega、时间衰减Theta；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">标的与执行价</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">Delta与G</text>
    <text x="170" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">amma</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">隐含波动率Ve</text>
    <text x="282" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">ga</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">时间衰减The</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">ta</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">标的与执行价 → Delta与G → 隐含波动率Ve → 时间衰减The</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「标的与执行价」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-083-zh-2-title mkt-083-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-083-zh-2-title">期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减 图 2</title>
    <desc id="mkt-083-zh-2-desc">图 2 为《期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减》教学算例的情景对照：深度虚值 62、基准平值 100、高波动率 114、临近到期 48，单位 期权风险调整价值指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">深度虚值</text>
    <rect x="180" y="68" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="278" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准平值</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">高波动率</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">临近到期</text>
    <rect x="180" y="200" width="72" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="258" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（62 / 100 / 114 / 48）。单位：期权风险调整价值指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-083-zh-3-title mkt-083-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-083-zh-3-title">期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减 图 3</title>
    <desc id="mkt-083-zh-3-desc">图 3 复核《期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减》教学算例的四个情景数值：深度虚值 62、基准平值 100、高波动率 114、临近到期 48，基准 100，单位 期权风险调整价值指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">深度虚值</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准平值</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高波动率</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">临近到期</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：期权风险调整价值指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-083-zh-4-title mkt-083-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-083-zh-4-title">期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减 图 4</title>
    <desc id="mkt-083-zh-4-desc">图 4 以两栏列出《期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减》的适用条件与失效边界：左栏为「标的与执行价」「Delta与Gamma」「隐含波动率Vega」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「标的与执行价」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「Delta与Gamma」到「隐含波</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">动率Vega」的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③期权价格对标的、波动率和时间的敏感度</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">彼此联动</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「时间衰减Theta」的度量口径或样</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「Delta与Gamma」被外部冲击</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">替代，观察不到「隐含波动率Vega」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「标的与执行价」→「时间衰减Theta」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「标的与执行价」到「时间衰减Theta」的关系写成条件链。若只看到「标的与执行价」改善就断言「时间衰减Theta」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「深度虚值」与「高波动率」两种情景：Delta与Gamma和隐含波动率Vega分别如何变化，进而把时间衰减Theta推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（高波动率）。** 本文算例给出深度虚值 62、基准平值 100、高波动率 114、临近到期 48（单位：期权风险调整价值指数点）。计算高波动率相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（临近到期）。** 计算临近到期 48 与深度虚值 62 的差值和倍数（倍数保留两位小数），再计算临近到期相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是FRED的《S&P 500 (SP500)》。它能为本文关于「标的与执行价」或「Delta与Gamma」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 62、100、114、48（深度虚值、基准平值、高波动率、临近到期；单位：期权风险调整价值指数点）。这些数字属于什么证据类型？如果一份报告写“临近到期情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“期权价格对标的、波动率和时间的敏感度彼此联动；Delta 对冲只能中和一阶风险，Gamma、Vega 和 Theta 决定路径依赖与尾部损益。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 MKT-019《期权的权利义务与收益结构》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「Delta与Gamma→隐含波动率Vega」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「时间衰减Theta」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“期权价格对标的、波动率和时间的敏感度彼此联动；Delta 对冲只能中和一阶风险，Gamma、Vega 和 Theta 决定路径依赖与尾部损益。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景临近到期（48 期权风险调整价值指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「标的与执行价」→「Delta与Gamma」→「隐含波动率Vega」→「时间衰减Theta」；若「Delta与Gamma」或「隐含波动率Vega」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「深度虚值」情景下，Delta与Gamma与隐含波动率Vega的组合使时间衰减Theta为 62（期权风险调整价值指数点）；在「高波动率」情景下二者改善，时间衰减Theta升至 114。若Delta与Gamma被外部制度或价格因素抵消，或隐含波动率Vega无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 114 − 100 = +14（期权风险调整价值指数点）；相对变化 (+14 ÷ 100) × 100% = 14.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 62 = -14（期权风险调整价值指数点）；倍数 48 ÷ 62 ≈ 0.77；相对基准 (48 − 100) ÷ 100 × 100% = -52.0%。四个情景中最低的是临近到期（48），最高的是高波动率（114）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「标的与执行价」「Delta与Gamma」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「隐含波动率Vega」到「时间衰减Theta」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按期权风险调整价值指数点口径构造的教学情景：临近到期取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（时间衰减Theta）；②单位（期权风险调整价值指数点）与基准情景（基准平值，基准值 100）；③四个情景标签及取值（深度虚值、基准平值、高波动率、临近到期）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「标的与执行价」之外的外部冲击同时改变了「Delta与Gamma」与「时间衰减Theta」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「隐含波动率Vega」的度量失真。可检验含义：控制外部冲击或更换数据口径后，时间衰减Theta的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「Delta与Gamma」和「隐含波动率Vega」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的期权风险调整价值指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「Delta与Gamma」的运作方式是否相同；②「隐含波动率Vega」的约束、成本或制度条件是否可比；③期权风险调整价值指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“期权价格对标的、波动率和时间的敏感度彼此联动；Delta 对冲只能中和一阶风险，Gamma、Vega 和 Theta 决定路径依赖与尾部损益。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（期权风险调整价值指数点）、基准（基准平值，基准值 100）与四个情景标签；③独立复算差值和百分比（如 114 − 100 = +14，14.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] S&P 500 (SP500)（FRED） | 核对「标的与执行价」与「Delta与Gamma」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)（FRED） | 核对「Delta与Gamma」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] BIS statistics（BIS） | 核对「隐含波动率Vega」到「时间衰减Theta」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Principles of Finance（OpenStax, Rice University） | 提供「时间衰减Theta」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] NBER Working Papers and History（NBER） | 补充「标的与执行价」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-ECO-022-02"></div>

## 来源

1. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500>（访问日期：2026-12-22）
2. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10>（访问日期：2026-12-22）
3. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-12-22）
4. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters>（访问日期：2026-12-22）
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/>（访问日期：2026-12-22）
