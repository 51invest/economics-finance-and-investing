---
lang: zh-CN
title: 概率与统计：“随机变量”与“分布”的案例研判
slug: res-m02-case-2026
summary: "以随机变量、概率分布、期望和方差为基础，解释大数定律与中心极限定理如何支撑抽样推断，以及尾部风险为何重要。"
---

## 定义

随机变量把不确定结果映射为数值，概率分布描述各结果出现的可能性。期望值是长期平均，方差衡量离散程度；大数定律说样本均值随样本量增大趋近总体均值，中心极限定理说独立同分布随机变量的样本均值近似正态。 [1][2]

## 直觉

掷一枚公平硬币一次，结果要么 0 要么 1；掷 1,000 次，正面比例通常接近 50%，但并非必然。个股收益分布往往有厚尾和偏度，正态分布假设会低估暴跌概率；样本均值稳定不代表单次风险小。 [2][3]

## 正式表达

把本文机制写成条件链：随机变量与分布 → 期望与方差 → 样本均值和极限定理 → 概率推断与尾部风险。在「小样本厚尾」「基准分布」「大样本独立同分布」「极端尾部冲击」四种教学情景中，概率推断与尾部风险分别取 64 / 100 / 112 / 48（概率估计稳健性指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

概率分布与抽样定理适用于重复随机试验或可近似独立同分布的数据。金融收益存在波动聚集、厚尾、相关性和结构突变，简单独立同分布假设会低估极端风险；小样本下正态近似也可能不可靠，应使用 t 分布、自助法或经验分布。 [3][4]

## 例子与计算

假设某策略单月收益均值 1%、标准差 4%，若假定正态，月度亏损超过 10% 的概率很低；但历史数据有厚尾，实际出现 -12% 的月份并不少。样本量从 24 个月扩到 240 个月能改善均值估计，却不能消除尾部风险，需结合压力测试。 [4][5]

| 情景 | 数值（概率估计稳健性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 小样本厚尾 | 64 | -36 | -36.0% |
| 基准分布 | 100 | 0 | 0.0% |
| 大样本独立同分布 | 112 | +12 | 12.0% |
| 极端尾部冲击 | 48 | -52 | -52.0% |

以基准分布（100 概率估计稳健性指数点）为参照，大样本独立同分布为 112，差值为 112 − 100 = +12（概率估计稳健性指数点），相对变化为 (+12 ÷ 100) × 100% = 12.0%；极端尾部冲击为 48，相对基准差值为 48 − 100 = -52（概率估计稳健性指数点），相对变化为 (-52 ÷ 100) × 100% = -52.0%。概率分布是模型不是真相；均值、方差和极限定理描述长期规律，但小样本、相关性和厚尾会让极端风险被低估，要用稳健分布和压力测试补充。

《概率与统计：“随机变量”与“分布”的案例研判》表中的数值和百分比是在概率估计稳健性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是认为“大数定律保证平均回报一定实现”，或把正态分布当作所有资产收益的真实模型。大数定律只说明概率收敛，不保证短期不亏；正态分布低估肥尾事件，VaR 等风险指标依赖分布假设。 [1][5]

## 关联

- 先修：RES-009（概率分布与期望方差）；关联阅读：RES-009（概率分布与期望方差）、RES-010（协方差与相关性）。

## 图解

下面四幅图依次给出《概率与统计：“随机变量”与“分布”的案例研判》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组概率估计稳健性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-052-zh-1-title res-052-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-052-zh-1-title">概率与统计：“随机变量”与“分布”的案例研判 图 1</title>
    <desc id="res-052-zh-1-desc">图 1 展示《概率与统计：“随机变量”与“分布”的案例研判》的机制链：随机变量与分布、期望与方差、样本均值和极限定理、概率推断与尾部风险；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">随机变量与分布</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">期望与方差</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">样本均值和极限</text>
    <text x="282" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">定理</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">概率推断与尾部</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">风险</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">随机变量与分布 → 期望与方差 → 样本均值和极限 → 概率推断与尾部</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「随机变量与分布」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-052-zh-2-title res-052-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-052-zh-2-title">概率与统计：“随机变量”与“分布”的案例研判 图 2</title>
    <desc id="res-052-zh-2-desc">图 2 为《概率与统计：“随机变量”与“分布”的案例研判》教学算例的情景对照：小样本厚尾 64、基准分布 100、大样本独立同分布 112、极端尾部冲击 48，单位 概率估计稳健性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">小样本厚尾</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准分布</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">大样本独立同分布</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">极端尾部冲击</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（64 / 100 / 112 / 48）。单位：概率估计稳健性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-052-zh-3-title res-052-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-052-zh-3-title">概率与统计：“随机变量”与“分布”的案例研判 图 3</title>
    <desc id="res-052-zh-3-desc">图 3 复核《概率与统计：“随机变量”与“分布”的案例研判》教学算例的四个情景数值：小样本厚尾 64、基准分布 100、大样本独立同分布 112、极端尾部冲击 48，基准 100，单位 概率估计稳健性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="150" width="56" height="70" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="143" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">小样本厚尾</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准分布</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">大样本独立</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">同分布</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">极端尾部冲</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">击</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：概率估计稳健性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-052-zh-4-title res-052-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-052-zh-4-title">概率与统计：“随机变量”与“分布”的案例研判 图 4</title>
    <desc id="res-052-zh-4-desc">图 4 以两栏列出《概率与统计：“随机变量”与“分布”的案例研判》的适用条件与失效边界：左栏为「随机变量与分布」「期望与方差」「样本均值和极限定理」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「随机变量与分布」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「期望与方差」到「样本均值和极限定理</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">」的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③概率分布是模型不是真相</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「概率推断与尾部风险」的度量口径或样</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「期望与方差」被外部冲击替代，观察不</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">到「样本均值和极限定理」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「随机变量与分布」→「概率推断与尾部风险」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「随机变量与分布」到「概率推断与尾部风险」的关系写成条件链。若只看到「随机变量与分布」改善就断言「概率推断与尾部风险」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「小样本厚尾」与「大样本独立同分布」两种情景：期望与方差和样本均值和极限定理分别如何变化，进而把概率推断与尾部风险推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（大样本独立同分布）。** 本文算例给出小样本厚尾 64、基准分布 100、大样本独立同分布 112、极端尾部冲击 48（单位：概率估计稳健性指数点）。计算大样本独立同分布相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（极端尾部冲击）。** 计算极端尾部冲击 48 与小样本厚尾 64 的差值和倍数（倍数保留两位小数），再计算极端尾部冲击相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax的《Introductory Statistics 2e, 4.1 Probability Distribution Function (PDF) for a Discrete Random Variable》。它能为本文关于「随机变量与分布」或「期望与方差」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 64、100、112、48（小样本厚尾、基准分布、大样本独立同分布、极端尾部冲击；单位：概率估计稳健性指数点）。这些数字属于什么证据类型？如果一份报告写“极端尾部冲击情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“概率分布是模型不是真相；均值、方差和极限定理描述长期规律，但小样本、相关性和厚尾会让极端风险被低估，要用稳健分布和压力测试补充。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-009《概率分布与期望方差》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「期望与方差→样本均值和极限定理」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「概率推断与尾部风险」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“概率分布是模型不是真相；均值、方差和极限定理描述长期规律，但小样本、相关性和厚尾会让极端风险被低估，要用稳健分布和压力测试补充。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景极端尾部冲击（48 概率估计稳健性指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把小样本厚尾、基准分布、大样本独立同分布、极端尾部冲击标为 64 / 100 / 112 / 48（概率估计稳健性指数点）。如果一篇报告只引用大样本独立同分布（112）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「概率推断与尾部风险」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「随机变量与分布→期望与方差→样本均值和极限定理→概率推断与尾部风险」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「随机变量与分布」→「期望与方差」→「样本均值和极限定理」→「概率推断与尾部风险」；若「期望与方差」或「样本均值和极限定理」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「小样本厚尾」情景下，期望与方差与样本均值和极限定理的组合使概率推断与尾部风险为 64（概率估计稳健性指数点）；在「大样本独立同分布」情景下二者改善，概率推断与尾部风险升至 112。若期望与方差被外部制度或价格因素抵消，或样本均值和极限定理无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 112 − 100 = +12（概率估计稳健性指数点）；相对变化 (+12 ÷ 100) × 100% = 12.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 64 = -16（概率估计稳健性指数点）；倍数 48 ÷ 64 ≈ 0.75；相对基准 (48 − 100) ÷ 100 × 100% = -52.0%。四个情景中最低的是极端尾部冲击（48），最高的是大样本独立同分布（112）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「随机变量与分布」「期望与方差」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「样本均值和极限定理」到「概率推断与尾部风险」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按概率估计稳健性指数点口径构造的教学情景：极端尾部冲击取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（概率推断与尾部风险）；②单位（概率估计稳健性指数点）与基准情景（基准分布，基准值 100）；③四个情景标签及取值（小样本厚尾、基准分布、大样本独立同分布、极端尾部冲击）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「随机变量与分布」之外的外部冲击同时改变了「期望与方差」与「概率推断与尾部风险」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「样本均值和极限定理」的度量失真。可检验含义：控制外部冲击或更换数据口径后，概率推断与尾部风险的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「期望与方差」和「样本均值和极限定理」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的概率估计稳健性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「期望与方差」的运作方式是否相同；②「样本均值和极限定理」的约束、成本或制度条件是否可比；③概率估计稳健性指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“概率分布是模型不是真相；均值、方差和极限定理描述长期规律，但小样本、相关性和厚尾会让极端风险被低估，要用稳健分布和压力测试补充。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（概率估计稳健性指数点）、基准（基准分布，基准值 100）与四个情景标签；③独立复算差值和百分比（如 112 − 100 = +12，12.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准分布（100）及其他情景小样本厚尾、极端尾部冲击。准确表述：在概率估计稳健性指数点口径的教学假设下，大样本独立同分布取 112，用于演示「期望与方差→样本均值和极限定理」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量样本均值和极限定理与概率推断与尾部风险，可排除只凭「随机变量与分布」变化就推断结果的误读；第二类是对照或反事实证据：找到「期望与方差」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准分布」为基准情景，观察①「随机变量与分布」的变化指标；②「期望与方差」与「样本均值和极限定理」的中间指标；③「概率推断与尾部风险」的结果指标（用概率估计稳健性指数点或同口径度量）。边界：概率分布是模型不是真相；均值、方差和极限定理描述长期规律，但小样本、相关性和厚尾会让极端风险被低估，要用稳健分布和压力测试补充。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Introductory Statistics 2e, 4.1 Probability Distribution Function (PDF) for a Discrete Random Variable（OpenStax） | 核对「随机变量与分布」与「期望与方差」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Introductory Statistics 2e, 4.2 Mean or Expected Value and Standard Deviation（OpenStax） | 核对「期望与方差」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] e-Handbook of Statistical Methods, 1.3.5.6 Measures of Scale（National Institute of Standards and Technology） | 核对「样本均值和极限定理」到「概率推断与尾部风险」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] DataBank（World Bank） | 提供「概率推断与尾部风险」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] NIST data and standards（NIST） | 补充「随机变量与分布」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] OECD data（OECD） | 核对「随机变量与分布」与「期望与方差」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] Seasonal adjustment（Office for National Statistics (UK)） | 核对「期望与方差」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks, flows and accounting rules" and Chapter 13 "The balance sheet"（United Nations） | 核对「样本均值和极限定理」到「概率推断与尾部风险」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] PISA in Georgia, grade 9, Science (mean score) — World Bank Open Data indicator（World Bank） | 提供「概率推断与尾部风险」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] National assessment for learning outcomes in Ghana, P6, Mathematics, students above minimal competency (%) — World Bank Open Data indicator（World Bank） | 补充「随机变量与分布」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] PASEC in Guinea, CM1, French and Mathematics, mean score at the end of year (%) — World Bank Open Data indicator（World Bank） | 核对「随机变量与分布」与「期望与方差」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] PISA in Kyrgyzstan, grades 8-9, Reading - science (mean score) — World Bank Open Data indicator（World Bank） | 核对「期望与方差」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |

《概率与统计：“随机变量”与“分布”的案例研判》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-RES-009-01"></div>

## 来源

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 4.1 Probability Distribution Function (PDF) for a Discrete Random Variable*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/4-1-probability-distribution-function-pdf-for-a-discrete-random-variable>（访问日期：2026-10-30）
2. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 4.2 Mean or Expected Value and Standard Deviation*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/4-2-mean-or-expected-value-and-standard-deviation>（访问日期：2026-10-30）
3. NIST/SEMATECH. *e-Handbook of Statistical Methods, 1.3.5.6 Measures of Scale*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda356.htm>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-11-25）
8. European Commission; International Monetary Fund; Organisation for Economic Co-operation and Development; United Nations; World Bank. *System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks, flows and accounting rules" and Chapter 13 "The balance sheet"*. United Nations. <https://unstats.un.org/unsd/nationalaccount/docs/SNA2008.pdf>（访问日期：2026-11-03）
9. World Bank. *PISA in Georgia, grade 9, Science (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_GEO.PISA.9.SCI.MEAN>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Ghana, P6, Mathematics, students above minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_GHA.LEAR.TEST.P6.MAT.ABOV.MIN>（访问日期：2026-12-19）
11. World Bank. *PASEC in Guinea, CM1, French and Mathematics, mean score at the end of year (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_GIN.PASEC.CM1.FR.MATH.MEAN.END>（访问日期：2026-12-19）
12. World Bank. *PISA in Kyrgyzstan, grades 8-9, Reading - science (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.8_KGZ.PISA.89.READ8>（访问日期：2026-12-19）
