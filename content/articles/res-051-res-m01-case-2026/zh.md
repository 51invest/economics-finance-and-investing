---
lang: zh-CN
title: 数学基础：“函数”与“比例”的案例研判
slug: res-m01-case-2026
summary: "以函数、比例与对数为工具，说明经济金融变量之间的线性与非线性关系、弹性、增长率与标度选择。"
---

## 定义

函数描述一个变量如何随另一个变量变化，经济学常用线性、幂函数、指数函数和 logistic 曲线。比例比较两个量的大小，百分比变化和弹性把绝对变化标准化；对数能把乘法增长变成加法，把弹性表示为斜率，也压缩大幅值差异。 [1][2]

## 直觉

GDP 从 100 涨到 110 是增长 10%，从 1,000 涨到 1,010 只有 1%，绝对增量相同但比例不同；对数刻度下相同的垂直距离代表相同的增长率。看长期增长用对数，看短期水平差距用原值，混用会把小基数的高增长误读成大规模扩张。 [2][3]

## 正式表达

把本文机制写成条件链：变量定义与单位 → 函数形式 → 比例弹性与对数变换 → 图表和经济解释。在「小基数高增长」「基准水平」「规模翻倍」「比率误导」四种教学情景中，图表和经济解释分别取 64 / 100 / 118 / 52（数量理解准确度指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

函数与对数变换适用于变量为正、关系相对稳定的经济金融数据。若变量有负值、零值或结构突变，对数无定义或失去解释力；比例分析还要区分分子分母口径，避免把相关关系当成函数因果。 [3][4]

## 例子与计算

假设某国人均 GDP 从 5,000 元增长到 10,000 元，同期另一国从 50,000 元增长到 55,000 元。前者增长 100%，后者增长 10%；若看成唯一目标，前者收入仍只有后者的 20%。用对数尺度比较，两者纵向距离分别是 ln 2 ≈ 0.69 和 ln 1.1 ≈ 0.095。 [4][5]

| 情景 | 数值（数量理解准确度指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 小基数高增长 | 64 | -36 | -36.0% |
| 基准水平 | 100 | 0 | 0.0% |
| 规模翻倍 | 118 | +18 | 18.0% |
| 比率误导 | 52 | -48 | -48.0% |

以基准水平（100 数量理解准确度指数点）为参照，规模翻倍为 118，差值为 118 − 100 = +18（数量理解准确度指数点），相对变化为 (+18 ÷ 100) × 100% = 18.0%；比率误导为 52，相对基准差值为 52 − 100 = -48（数量理解准确度指数点），相对变化为 (-48 ÷ 100) × 100% = -48.0%。经济分析要同时看水平、比例和增长率：对数适合长期增长和弹性，原值适合水平差距；图表和文字必须标明尺度，避免百分点与百分比混淆。

《数学基础：“函数”与“比例”的案例研判》表中的数值和百分比是在数量理解准确度指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把百分比变化和百分点变化混为一谈，或在原值轴上判断增长率。利率从 2% 升到 3% 是上升 1 个百分点、相对增加 50%；图表上原值距离相同并不代表比例变化相同。 [1][5]

## 关联

- 先修：RES-025（数学基础）；关联阅读：RES-025（数学基础）、RES-028（矩阵、微积分与数值稳定）。

## 图解

下面四幅图依次给出《数学基础：“函数”与“比例”的案例研判》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组数量理解准确度指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-051-zh-1-title res-051-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-051-zh-1-title">数学基础：“函数”与“比例”的案例研判 图 1</title>
    <desc id="res-051-zh-1-desc">图 1 展示《数学基础：“函数”与“比例”的案例研判》的机制链：变量定义与单位、函数形式、比例弹性与对数变换、图表和经济解释；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">变量定义与单位</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">函数形式</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">比例弹性与对数</text>
    <text x="282" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">变换</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">图表和经济解释</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">变量定义与单位 → 函数形式 → 比例弹性与对数 → 图表和经济解释</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「变量定义与单位」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-051-zh-2-title res-051-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-051-zh-2-title">数学基础：“函数”与“比例”的案例研判 图 2</title>
    <desc id="res-051-zh-2-desc">图 2 为《数学基础：“函数”与“比例”的案例研判》教学算例的情景对照：小基数高增长 64、基准水平 100、规模翻倍 118、比率误导 52，单位 数量理解准确度指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">小基数高增长</text>
    <rect x="180" y="68" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="278" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准水平</text>
    <rect x="180" y="112" width="144" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="330" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">规模翻倍</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">118</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">比率误导</text>
    <rect x="180" y="200" width="75" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="261" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">52</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（64 / 100 / 118 / 52）。单位：数量理解准确度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-051-zh-3-title res-051-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-051-zh-3-title">数学基础：“函数”与“比例”的案例研判 图 3</title>
    <desc id="res-051-zh-3-desc">图 3 复核《数学基础：“函数”与“比例”的案例研判》教学算例的四个情景数值：小基数高增长 64、基准水平 100、规模翻倍 118、比率误导 52，基准 100，单位 数量理解准确度指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="158" width="56" height="62" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="151" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">小基数高增</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">长</text>
    <rect x="145" y="93" width="56" height="127" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="86" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准水平</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">118</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">规模翻倍</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">52</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">比率误导</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：数量理解准确度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-051-zh-4-title res-051-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-051-zh-4-title">数学基础：“函数”与“比例”的案例研判 图 4</title>
    <desc id="res-051-zh-4-desc">图 4 以两栏列出《数学基础：“函数”与“比例”的案例研判》的适用条件与失效边界：左栏为「变量定义与单位」「函数形式」「比例弹性与对数变换」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「变量定义与单位」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「函数形式」到「比例弹性与对数变换」</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③经济分析要同时看水平、比例和增长率：</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">对数适合长期增长和弹性，原值适合水平差</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「图表和经济解释」的度量口径或样本改</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「函数形式」被外部冲击替代，观察不到</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">「比例弹性与对数变换」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「变量定义与单位」→「图表和经济解释」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「变量定义与单位」到「图表和经济解释」的关系写成条件链。若只看到「变量定义与单位」改善就断言「图表和经济解释」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「小基数高增长」与「规模翻倍」两种情景：函数形式和比例弹性与对数变换分别如何变化，进而把图表和经济解释推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（规模翻倍）。** 本文算例给出小基数高增长 64、基准水平 100、规模翻倍 118、比率误导 52（单位：数量理解准确度指数点）。计算规模翻倍相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（比率误导）。** 计算比率误导 52 与小基数高增长 64 的差值和倍数（倍数保留两位小数），再计算比率误导相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是NIST Physical Measurement Laboratory的《SI Units》。它能为本文关于「变量定义与单位」或「函数形式」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 64、100、118、52（小基数高增长、基准水平、规模翻倍、比率误导；单位：数量理解准确度指数点）。这些数字属于什么证据类型？如果一份报告写“比率误导情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“经济分析要同时看水平、比例和增长率：对数适合长期增长和弹性，原值适合水平差距；图表和文字必须标明尺度，避免百分点与百分比混淆。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-025《数学基础》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「函数形式→比例弹性与对数变换」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「图表和经济解释」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“经济分析要同时看水平、比例和增长率：对数适合长期增长和弹性，原值适合水平差距；图表和文字必须标明尺度，避免百分点与百分比混淆。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景比率误导（52 数量理解准确度指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把小基数高增长、基准水平、规模翻倍、比率误导标为 64 / 100 / 118 / 52（数量理解准确度指数点）。如果一篇报告只引用规模翻倍（118）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「图表和经济解释」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「变量定义与单位→函数形式→比例弹性与对数变换→图表和经济解释」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「变量定义与单位」→「函数形式」→「比例弹性与对数变换」→「图表和经济解释」；若「函数形式」或「比例弹性与对数变换」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「小基数高增长」情景下，函数形式与比例弹性与对数变换的组合使图表和经济解释为 64（数量理解准确度指数点）；在「规模翻倍」情景下二者改善，图表和经济解释升至 118。若函数形式被外部制度或价格因素抵消，或比例弹性与对数变换无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 118 − 100 = +18（数量理解准确度指数点）；相对变化 (+18 ÷ 100) × 100% = 18.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 52 − 64 = -12（数量理解准确度指数点）；倍数 52 ÷ 64 ≈ 0.81；相对基准 (52 − 100) ÷ 100 × 100% = -48.0%。四个情景中最低的是比率误导（52），最高的是规模翻倍（118）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「变量定义与单位」「函数形式」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「比例弹性与对数变换」到「图表和经济解释」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按数量理解准确度指数点口径构造的教学情景：比率误导取 52”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（图表和经济解释）；②单位（数量理解准确度指数点）与基准情景（基准水平，基准值 100）；③四个情景标签及取值（小基数高增长、基准水平、规模翻倍、比率误导）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「变量定义与单位」之外的外部冲击同时改变了「函数形式」与「图表和经济解释」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「比例弹性与对数变换」的度量失真。可检验含义：控制外部冲击或更换数据口径后，图表和经济解释的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「函数形式」和「比例弹性与对数变换」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的数量理解准确度指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「函数形式」的运作方式是否相同；②「比例弹性与对数变换」的约束、成本或制度条件是否可比；③数量理解准确度指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“经济分析要同时看水平、比例和增长率：对数适合长期增长和弹性，原值适合水平差距；图表和文字必须标明尺度，避免百分点与百分比混淆。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（数量理解准确度指数点）、基准（基准水平，基准值 100）与四个情景标签；③独立复算差值和百分比（如 118 − 100 = +18，18.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准水平（100）及其他情景小基数高增长、比率误导。准确表述：在数量理解准确度指数点口径的教学假设下，规模翻倍取 118，用于演示「函数形式→比例弹性与对数变换」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量比例弹性与对数变换与图表和经济解释，可排除只凭「变量定义与单位」变化就推断结果的误读；第二类是对照或反事实证据：找到「函数形式」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准水平」为基准情景，观察①「变量定义与单位」的变化指标；②「函数形式」与「比例弹性与对数变换」的中间指标；③「图表和经济解释」的结果指标（用数量理解准确度指数点或同口径度量）。边界：经济分析要同时看水平、比例和增长率：对数适合长期增长和弹性，原值适合水平差距；图表和文字必须标明尺度，避免百分点与百分比混淆。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] SI Units（NIST Physical Measurement Laboratory） | 核对「变量定义与单位」与「函数形式」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] NIST Digital Library of Mathematical Functions, 4.2 Logarithm（National Institute of Standards and Technology） | 核对「函数形式」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Calculus Volume 1, 4.2 Linear Approximations and Differentials（OpenStax, Rice University） | 核对「比例弹性与对数变换」到「图表和经济解释」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Mathematics for Machine Learning（Cambridge University Press, 2020） | 提供「图表和经济解释」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Optimization (scipy.optimize)（SciPy documentation） | 补充「变量定义与单位」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] OECD data（OECD） | 核对「变量定义与单位」与「函数形式」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] Engineering Statistics Handbook（NIST） | 核对「函数形式」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] Seasonal adjustment（Office for National Statistics (UK)） | 核对「比例弹性与对数变换」到「图表和经济解释」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] PIRLS in Moldova, grade 4, Reading (mean score) — World Bank Open Data indicator（World Bank） | 提供「图表和经济解释」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] National assessment for learning outcomes in Niger, CP, French, minimal competency (%) — World Bank Open Data indicator（World Bank） | 补充「变量定义与单位」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] PASEC in Senegal, Mathematics, (mean score) — World Bank Open Data indicator（World Bank） | 核对「变量定义与单位」与「函数形式」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] National assessment for learning outcomes in Ethiopia, grade 12, Mathematics, optimal competency (%) — World Bank Open Data indicator（World Bank） | 核对「函数形式」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |

《数学基础：“函数”与“比例”的案例研判》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-RES-025-01"></div>

## 来源

1. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. <https://www.nist.gov/pml/owm/metric-si/si-units>（访问日期：2026-11-21）
2. National Institute of Standards and Technology. *NIST Digital Library of Mathematical Functions, 4.2 Logarithm*. National Institute of Standards and Technology. <https://dlmf.nist.gov/4.2>（访问日期：2026-11-21）
3. OpenStax. *Calculus Volume 1, 4.2 Linear Approximations and Differentials*. OpenStax, Rice University. <https://openstax.org/books/calculus-volume-1/pages/4-2-linear-approximations-and-differentials>（访问日期：2026-11-21）
4. Marc Peter Deisenroth, A. Aldo Faisal and Cheng Soon Ong. *Mathematics for Machine Learning*. Cambridge University Press, 2020. <https://mml-book.github.io/book/mml-book.pdf>（访问日期：2026-11-21）
5. SciPy developers. *Optimization (scipy.optimize)*. SciPy documentation. <https://docs.scipy.org/doc/scipy/reference/optimize.html>（访问日期：2026-11-21）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
8. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-11-25）
9. World Bank. *PIRLS in Moldova, grade 4, Reading (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_MDA.PIRLS.READ.4.MEAN>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Niger, CP, French, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_NER.LEAR.TEST.CP.FR.MIN>（访问日期：2026-12-19）
11. World Bank. *PASEC in Senegal, Mathematics, (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_SEN.PASEC.MATH.MEAN>（访问日期：2026-12-19）
12. World Bank. *National assessment for learning outcomes in Ethiopia, grade 12, Mathematics, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_ETH.LEAR.TEST.12.MAT.OPT>（访问日期：2026-12-19）
