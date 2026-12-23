---
lang: zh-CN
title: 收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判
slug: inv-m02-case-2026
summary: "以持有期收益率、复利与实际购买力为核心，说明费用、税费和通胀如何改变不同期限的真实回报。"
---

## 定义

持有期收益率把期间价格变化、现金分红或利息再投资加总为总回报；年化必须与持有期匹配，不能把两年 20% 简单说成每年 20%。实际收益率扣掉通胀，税费和费后再扣掉成本，才是投资者可消费的购买力增长。 [1][2]

## 直觉

同样 10% 的名义回报，如果通胀 4%、管理费 1.5%、税 2%，实际到手可能只剩 2% 左右。短期费用差距不起眼，但复利 20 年后，0.5 个百分点的费率差异可能吃掉一笔可观的终值；高换手还会加速税费和交易成本。 [2][3]

## 正式表达

把本文机制写成条件链：价格与分红 → 持有期总回报 → 费率税费与通胀 → 税后实际购买力。在「高费率高换手」「基准组合」「低成本指数」「高通胀冲击」四种教学情景中，税后实际购买力分别取 68 / 100 / 116 / 62（实际购买力指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

持有期和年化收益适用于可比较的现金流与再投资假设。若存在大额申购赎回、非定期分红、税收递延账户或通胀剧烈波动，简单年化公式会误导，应改用内部收益率和税后实际现金流。 [3][4]

## 例子与计算

假设组合每年名义回报 8%、通胀 3%、总费率 1.2%。税后实际回报约 3.5%；若换成费率 0.2% 的指数基金，其他条件相同，实际回报多出约 1 个百分点。若通胀升到 6%，名义回报不变，实际回报转为负值，持有现金或长期固定利率债券的购买力受损。 [4][5]

| 情景 | 数值（实际购买力指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 高费率高换手 | 68 | -32 | -32.0% |
| 基准组合 | 100 | 0 | 0.0% |
| 低成本指数 | 116 | +16 | 16.0% |
| 高通胀冲击 | 62 | -38 | -38.0% |

以基准组合（100 实际购买力指数点）为参照，低成本指数为 116，差值为 116 − 100 = +16（实际购买力指数点），相对变化为 (+16 ÷ 100) × 100% = 16.0%；高通胀冲击为 62，相对基准差值为 62 − 100 = -38（实际购买力指数点），相对变化为 (-38 ÷ 100) × 100% = -38.0%。投资回报应比较税后实际购买力而非名义收益；费用、换手率和通胀是长期复利中最可控也最容易被忽略的变量。

《收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判》表中的数值和百分比是在实际购买力指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把累计收益和年化收益混用，或只看税前名义回报。两年涨 21% 年化约 10%，不是 10.5%；同样名义利率在高通胀或高税负下可能实际为负，债券票息也不等于持有到期总回报。 [1][5]

## 关联

- 先修：INV-002（收益风险与成本的取舍）；关联阅读：INV-002（收益风险与成本的取舍）、INV-003（实际收益与购买力）。

## 图解

下面四幅图依次给出《收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组实际购买力指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="inv-055-zh-1-title inv-055-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-055-zh-1-title">收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判 图 1</title>
    <desc id="inv-055-zh-1-desc">图 1 展示《收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判》的机制链：价格与分红、持有期总回报、费率税费与通胀、税后实际购买力；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">价格与分红</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">持有期总回报</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">费率税费与通胀</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">税后实际购买力</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">价格与分红 → 持有期总回报 → 费率税费与通胀 → 税后实际购买力</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「价格与分红」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-055-zh-2-title inv-055-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-055-zh-2-title">收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判 图 2</title>
    <desc id="inv-055-zh-2-desc">图 2 为《收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判》教学算例的情景对照：高费率高换手 68、基准组合 100、低成本指数 116、高通胀冲击 62，单位 实际购买力指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">高费率高换手</text>
    <rect x="180" y="68" width="100" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="286" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">68</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准组合</text>
    <rect x="180" y="112" width="147" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="333" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">低成本指数</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">116</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">高通胀冲击</text>
    <rect x="180" y="200" width="91" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="277" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（68 / 100 / 116 / 62）。单位：实际购买力指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-055-zh-3-title inv-055-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-055-zh-3-title">收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判 图 3</title>
    <desc id="inv-055-zh-3-desc">图 3 复核《收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判》教学算例的四个情景数值：高费率高换手 68、基准组合 100、低成本指数 116、高通胀冲击 62，基准 100，单位 实际购买力指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="167" width="56" height="53" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="160" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高费率高换</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">手</text>
    <rect x="145" y="96" width="56" height="124" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="89" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准组合</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">116</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">低成本指数</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高通胀冲击</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：实际购买力指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-055-zh-4-title inv-055-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-055-zh-4-title">收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判 图 4</title>
    <desc id="inv-055-zh-4-desc">图 4 以两栏列出《收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判》的适用条件与失效边界：左栏为「价格与分红」「持有期总回报」「费率税费与通胀」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「价格与分红」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「持有期总回报」到「费率税费与通胀」</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③投资回报应比照税后实际购买力而非名义</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">收益</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「税后实际购买力」的度量口径或样本改</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「持有期总回报」被外部冲击替代，观察</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">不到「费率税费与通胀」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「价格与分红」→「税后实际购买力」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「价格与分红」到「税后实际购买力」的关系写成条件链。若只看到「价格与分红」改善就断言「税后实际购买力」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「高费率高换手」与「低成本指数」两种情景：持有期总回报和费率税费与通胀分别如何变化，进而把税后实际购买力推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（低成本指数）。** 本文算例给出高费率高换手 68、基准组合 100、低成本指数 116、高通胀冲击 62（单位：实际购买力指数点）。计算低成本指数相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（高通胀冲击）。** 计算高通胀冲击 62 与高费率高换手 68 的差值和倍数（倍数保留两位小数），再计算高通胀冲击相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是U.S. Securities and Exchange Commission的《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》。它能为本文关于「价格与分红」或「持有期总回报」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 68、100、116、62（高费率高换手、基准组合、低成本指数、高通胀冲击；单位：实际购买力指数点）。这些数字属于什么证据类型？如果一份报告写“高通胀冲击情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“投资回报应比较税后实际购买力而非名义收益；费用、换手率和通胀是长期复利中最可控也最容易被忽略的变量。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 INV-002《收益风险与成本的取舍》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「持有期总回报→费率税费与通胀」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「税后实际购买力」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“投资回报应比较税后实际购买力而非名义收益；费用、换手率和通胀是长期复利中最可控也最容易被忽略的变量。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景高通胀冲击（62 实际购买力指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把高费率高换手、基准组合、低成本指数、高通胀冲击标为 68 / 100 / 116 / 62（实际购买力指数点）。如果一篇报告只引用低成本指数（116）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「税后实际购买力」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「价格与分红→持有期总回报→费率税费与通胀→税后实际购买力」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「价格与分红」→「持有期总回报」→「费率税费与通胀」→「税后实际购买力」；若「持有期总回报」或「费率税费与通胀」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「高费率高换手」情景下，持有期总回报与费率税费与通胀的组合使税后实际购买力为 68（实际购买力指数点）；在「低成本指数」情景下二者改善，税后实际购买力升至 116。若持有期总回报被外部制度或价格因素抵消，或费率税费与通胀无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 116 − 100 = +16（实际购买力指数点）；相对变化 (+16 ÷ 100) × 100% = 16.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 62 − 68 = -6（实际购买力指数点）；倍数 62 ÷ 68 ≈ 0.91；相对基准 (62 − 100) ÷ 100 × 100% = -38.0%。四个情景中最低的是高通胀冲击（62），最高的是低成本指数（116）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「价格与分红」「持有期总回报」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「费率税费与通胀」到「税后实际购买力」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按实际购买力指数点口径构造的教学情景：高通胀冲击取 62”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（税后实际购买力）；②单位（实际购买力指数点）与基准情景（基准组合，基准值 100）；③四个情景标签及取值（高费率高换手、基准组合、低成本指数、高通胀冲击）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「价格与分红」之外的外部冲击同时改变了「持有期总回报」与「税后实际购买力」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「费率税费与通胀」的度量失真。可检验含义：控制外部冲击或更换数据口径后，税后实际购买力的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「持有期总回报」和「费率税费与通胀」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的实际购买力指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「持有期总回报」的运作方式是否相同；②「费率税费与通胀」的约束、成本或制度条件是否可比；③实际购买力指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“投资回报应比较税后实际购买力而非名义收益；费用、换手率和通胀是长期复利中最可控也最容易被忽略的变量。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（实际购买力指数点）、基准（基准组合，基准值 100）与四个情景标签；③独立复算差值和百分比（如 116 − 100 = +16，16.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准组合（100）及其他情景高费率高换手、高通胀冲击。准确表述：在实际购买力指数点口径的教学假设下，低成本指数取 116，用于演示「持有期总回报→费率税费与通胀」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量费率税费与通胀与税后实际购买力，可排除只凭「价格与分红」变化就推断结果的误读；第二类是对照或反事实证据：找到「持有期总回报」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准组合」为基准情景，观察①「价格与分红」的变化指标；②「持有期总回报」与「费率税费与通胀」的中间指标；③「税后实际购买力」的结果指标（用实际购买力指数点或同口径度量）。边界：投资回报应比较税后实际购买力而非名义收益；费用、换手率和通胀是长期复利中最可控也最容易被忽略的变量。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Beginners' Guide to Asset Allocation, Diversification, and Rebalancing（U.S. Securities and Exchange Commission） | 核对「价格与分红」与「持有期总回报」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset（OpenStax） | 核对「持有期总回报」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Principles of Finance 2e, 12.4 Historical Picture of Returns to Stocks（OpenStax） | 核对「费率税费与通胀」到「税后实际购买力」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Investor.gov（SEC） | 提供「税后实际购买力」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Refresher readings（CFA Institute） | 补充「价格与分红」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] FINRA investor education（FINRA） | 核对「价格与分红」与「持有期总回报」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] Treasury Inflation-Protected Securities (TIPS)（TreasuryDirect） | 核对「持有期总回报」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] Measuring inflation and consumer prices（European Central Bank） | 核对「费率税费与通胀」到「税后实际购买力」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] Exports of goods and services (BoP, current US$) — World Development Indicators（World Bank） | 提供「税后实际购买力」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] International aid disbursed to total education, Japan's MoFA to Afghanistan (USD million) — World Bank Open Data indicator（World Bank） | 补充「价格与分红」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] International aid disbursed to total education, Netherlands to Burkina Faso (USD million) — World Bank Open Data indicator（World Bank） | 核对「价格与分红」与「持有期总回报」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] International aid disbursed to total education, KfW to Côte d'Ivoire (USD million) — World Bank Open Data indicator（World Bank） | 核对「持有期总回报」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [13] International aid disbursed to total education, UNICEF to Cameroun (USD million) — World Bank Open Data indicator（World Bank） | 核对「费率税费与通胀」到「税后实际购买力」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |

《收益与成本应用：“持有期与复合收益”与“实际购买力”的案例研判》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-INV-002-01"></div>

## 来源

1. U.S. Securities and Exchange Commission. *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*. U.S. Securities and Exchange Commission. <https://www.sec.gov/investor/pubs/assetallocation.htm>（访问日期：2026-10-30）
2. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 15.1 Risk and Return to an Individual Asset*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/15-1-risk-and-return-to-an-individual-asset>（访问日期：2026-10-30）
3. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 12.4 Historical Picture of Returns to Stocks*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/12-4-historical-picture-of-returns-to-stocks>（访问日期：2026-11-03）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. U.S. Department of the Treasury. *Treasury Inflation-Protected Securities (TIPS)*. TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/tips/>（访问日期：2026-11-24）
8. European Central Bank. *Measuring inflation and consumer prices*. European Central Bank. <https://www.ecb.europa.eu/stats/macroeconomic_and_sectoral/hicp/html/index.en.html>（访问日期：2026-10-30）
9. World Bank. *Exports of goods and services (BoP, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.GNFS.CD>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, Japan's MoFA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_AFG.TOTA.AID.JPN>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, Netherlands to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_BFA.TOTA.AID.NLD>（访问日期：2026-12-19）
12. World Bank. *International aid disbursed to total education, KfW to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_CIV.TOTA.AID.KFW>（访问日期：2026-12-19）
13. World Bank. *International aid disbursed to total education, UNICEF to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_CMR.TOTA.AID.UNICEF>（访问日期：2026-12-19）
