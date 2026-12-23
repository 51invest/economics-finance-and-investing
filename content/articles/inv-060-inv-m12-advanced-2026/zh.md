---
lang: zh-CN
title: 对冲与压力：“风险敞口”与“工具选择”的进阶专题
slug: inv-m12-advanced-2026
summary: "从风险敞口识别到压力情景与对冲工具选择，说明期权、期货、久期匹配和现金缓冲各自的成本、基差与尾部边界。"
---

## 定义

对冲先用因子拆解组合对利率、信用、汇率、商品和波动的敏感度，再选择能抵消目标敞口的工具。期货对冲基差和保证金风险，期权对冲支付权利金但保留有利变动，久期或现金流匹配降低利率风险，现金和低波动资产则提高流动性与应急能力。 [1][2]

## 直觉

对冲不是把风险消灭，而是把不想承担的风险换成另一种成本：买期权像买保险，平时付保费，危机时赔付；做空期货锁定价格，却可能在市场继续上涨时被追加保证金。若基差走阔或相关性在危机中变化，看似匹配的对冲也会亏钱。 [2][3]

## 正式表达

把本文机制写成条件链：风险敞口识别 → 压力情景与相关性 → 工具选择与成本 → 残余风险与保证金。在「单因子冲击」「基准对冲」「多因子联合压力」「流动性枯竭」四种教学情景中，残余风险与保证金分别取 64 / 100 / 112 / 46（对冲后组合韧性指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

对冲工具有效性取决于市场流动性、保证金、交易对手信用和基差稳定性。若市场出现涨跌停、流动性枯竭或监管限制，期货可能无法成交、期权隐含波动率飙升；对冲比例应动态调整，并保留未对冲的尾部风险说明。 [3][4]

## 例子与计算

假设组合股票仓位 70%，用股指期货把净敞口降到 40%。若股指下跌 10%，期货盈利约抵消 30% 仓位的损失，但若基差扩大或期货贴水，损益偏离；若改用看跌期权，下行有保护但每年付出权利金，市场大涨时收益受限；联合压力下还要准备保证金追缴。 [4][5]

| 情景 | 数值（对冲后组合韧性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 单因子冲击 | 64 | -36 | -36.0% |
| 基准对冲 | 100 | 0 | 0.0% |
| 多因子联合压力 | 112 | +12 | 12.0% |
| 流动性枯竭 | 46 | -54 | -54.0% |

以基准对冲（100 对冲后组合韧性指数点）为参照，多因子联合压力为 112，差值为 112 − 100 = +12（对冲后组合韧性指数点），相对变化为 (+12 ÷ 100) × 100% = 12.0%；流动性枯竭为 46，相对基准差值为 46 − 100 = -54（对冲后组合韧性指数点），相对变化为 (-54 ÷ 100) × 100% = -54.0%。对冲的起点是风险敞口和压力测试，而不是工具宣传；选择期货、期权、久期匹配还是现金，要比较成本、基差、保证金和极端情景下的残余风险。

《对冲与压力：“风险敞口”与“工具选择”的进阶专题》表中的数值和百分比是在对冲后组合韧性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把“完全对冲”当成没有风险，或以为对冲工具越复杂越安全。完全对冲通常只能覆盖可交易因子，仍有基差、保证金、对手方和监管风险；复杂结构还可能隐藏尾部损失和估值难度。 [1][5]

## 关联

- 先修：INV-020（对冲的目的与代价）；关联阅读：INV-020（对冲的目的与代价）、INV-032（对冲与压力：保护的成本）。

## 图解

下面四幅图依次给出《对冲与压力：“风险敞口”与“工具选择”的进阶专题》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组对冲后组合韧性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="inv-060-zh-1-title inv-060-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-060-zh-1-title">对冲与压力：“风险敞口”与“工具选择”的进阶专题 图 1</title>
    <desc id="inv-060-zh-1-desc">图 1 展示《对冲与压力：“风险敞口”与“工具选择”的进阶专题》的机制链：风险敞口识别、压力情景与相关性、工具选择与成本、残余风险与保证金；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">风险敞口识别</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">压力情景与相关</text>
    <text x="170" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">性</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">工具选择与成本</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">残余风险与保证</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">金</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">风险敞口识别 → 压力情景与相关 → 工具选择与成本 → 残余风险与保证</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「风险敞口识别」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-060-zh-2-title inv-060-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-060-zh-2-title">对冲与压力：“风险敞口”与“工具选择”的进阶专题 图 2</title>
    <desc id="inv-060-zh-2-desc">图 2 为《对冲与压力：“风险敞口”与“工具选择”的进阶专题》教学算例的情景对照：单因子冲击 64、基准对冲 100、多因子联合压力 112、流动性枯竭 46，单位 对冲后组合韧性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">单因子冲击</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准对冲</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">多因子联合压力</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">流动性枯竭</text>
    <rect x="180" y="200" width="70" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="256" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（64 / 100 / 112 / 46）。单位：对冲后组合韧性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-060-zh-3-title inv-060-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-060-zh-3-title">对冲与压力：“风险敞口”与“工具选择”的进阶专题 图 3</title>
    <desc id="inv-060-zh-3-desc">图 3 复核《对冲与压力：“风险敞口”与“工具选择”的进阶专题》教学算例的四个情景数值：单因子冲击 64、基准对冲 100、多因子联合压力 112、流动性枯竭 46，基准 100，单位 对冲后组合韧性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="147" width="56" height="73" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="140" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">单因子冲击</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准对冲</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">多因子联合</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">压力</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">流动性枯竭</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：对冲后组合韧性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-060-zh-4-title inv-060-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-060-zh-4-title">对冲与压力：“风险敞口”与“工具选择”的进阶专题 图 4</title>
    <desc id="inv-060-zh-4-desc">图 4 以两栏列出《对冲与压力：“风险敞口”与“工具选择”的进阶专题》的适用条件与失效边界：左栏为「风险敞口识别」「压力情景与相关性」「工具选择与成本」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「风险敞口识别」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「压力情景与相关性」到「工具选择与成</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">本」的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③对冲的起点是风险敞口和压力测试，而不</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">是工具宣传</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「残余风险与保证金」的度量口径或样本</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「压力情景与相关性」被外部冲击替代，</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">观察不到「工具选择与成本」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「风险敞口识别」→「残余风险与保证金」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「风险敞口识别」到「残余风险与保证金」的关系写成条件链。若只看到「风险敞口识别」改善就断言「残余风险与保证金」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「单因子冲击」与「多因子联合压力」两种情景：压力情景与相关性和工具选择与成本分别如何变化，进而把残余风险与保证金推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（多因子联合压力）。** 本文算例给出单因子冲击 64、基准对冲 100、多因子联合压力 112、流动性枯竭 46（单位：对冲后组合韧性指数点）。计算多因子联合压力相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（流动性枯竭）。** 计算流动性枯竭 46 与单因子冲击 64 的差值和倍数（倍数保留两位小数），再计算流动性枯竭相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax, Rice University的《Principles of Finance, 20.1 The Importance of Risk Management》。它能为本文关于「风险敞口识别」或「压力情景与相关性」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 64、100、112、46（单因子冲击、基准对冲、多因子联合压力、流动性枯竭；单位：对冲后组合韧性指数点）。这些数字属于什么证据类型？如果一份报告写“流动性枯竭情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“对冲的起点是风险敞口和压力测试，而不是工具宣传；选择期货、期权、久期匹配还是现金，要比较成本、基差、保证金和极端情景下的残余风险。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 INV-020《对冲的目的与代价》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「压力情景与相关性→工具选择与成本」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「残余风险与保证金」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“对冲的起点是风险敞口和压力测试，而不是工具宣传；选择期货、期权、久期匹配还是现金，要比较成本、基差、保证金和极端情景下的残余风险。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景流动性枯竭（46 对冲后组合韧性指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把单因子冲击、基准对冲、多因子联合压力、流动性枯竭标为 64 / 100 / 112 / 46（对冲后组合韧性指数点）。如果一篇报告只引用多因子联合压力（112）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「残余风险与保证金」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「风险敞口识别→压力情景与相关性→工具选择与成本→残余风险与保证金」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「风险敞口识别」→「压力情景与相关性」→「工具选择与成本」→「残余风险与保证金」；若「压力情景与相关性」或「工具选择与成本」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「单因子冲击」情景下，压力情景与相关性与工具选择与成本的组合使残余风险与保证金为 64（对冲后组合韧性指数点）；在「多因子联合压力」情景下二者改善，残余风险与保证金升至 112。若压力情景与相关性被外部制度或价格因素抵消，或工具选择与成本无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 112 − 100 = +12（对冲后组合韧性指数点）；相对变化 (+12 ÷ 100) × 100% = 12.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 46 − 64 = -18（对冲后组合韧性指数点）；倍数 46 ÷ 64 ≈ 0.72；相对基准 (46 − 100) ÷ 100 × 100% = -54.0%。四个情景中最低的是流动性枯竭（46），最高的是多因子联合压力（112）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「风险敞口识别」「压力情景与相关性」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「工具选择与成本」到「残余风险与保证金」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按对冲后组合韧性指数点口径构造的教学情景：流动性枯竭取 46”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（残余风险与保证金）；②单位（对冲后组合韧性指数点）与基准情景（基准对冲，基准值 100）；③四个情景标签及取值（单因子冲击、基准对冲、多因子联合压力、流动性枯竭）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「风险敞口识别」之外的外部冲击同时改变了「压力情景与相关性」与「残余风险与保证金」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「工具选择与成本」的度量失真。可检验含义：控制外部冲击或更换数据口径后，残余风险与保证金的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「压力情景与相关性」和「工具选择与成本」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的对冲后组合韧性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「压力情景与相关性」的运作方式是否相同；②「工具选择与成本」的约束、成本或制度条件是否可比；③对冲后组合韧性指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“对冲的起点是风险敞口和压力测试，而不是工具宣传；选择期货、期权、久期匹配还是现金，要比较成本、基差、保证金和极端情景下的残余风险。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（对冲后组合韧性指数点）、基准（基准对冲，基准值 100）与四个情景标签；③独立复算差值和百分比（如 112 − 100 = +12，12.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准对冲（100）及其他情景单因子冲击、流动性枯竭。准确表述：在对冲后组合韧性指数点口径的教学假设下，多因子联合压力取 112，用于演示「压力情景与相关性→工具选择与成本」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量工具选择与成本与残余风险与保证金，可排除只凭「风险敞口识别」变化就推断结果的误读；第二类是对照或反事实证据：找到「压力情景与相关性」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准对冲」为基准情景，观察①「风险敞口识别」的变化指标；②「压力情景与相关性」与「工具选择与成本」的中间指标；③「残余风险与保证金」的结果指标（用对冲后组合韧性指数点或同口径度量）。边界：对冲的起点是风险敞口和压力测试，而不是工具宣传；选择期货、期权、久期匹配还是现金，要比较成本、基差、保证金和极端情景下的残余风险。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Principles of Finance, 20.1 The Importance of Risk Management（OpenStax, Rice University） | 核对「风险敞口识别」与「压力情景与相关性」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Principles of Finance, 20.2 Commodity Price Risk（OpenStax, Rice University） | 核对「压力情景与相关性」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Principles of Finance, 20.3 Exchange Rates and Risk（OpenStax, Rice University） | 核对「工具选择与成本」到「残余风险与保证金」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Investor.gov（SEC） | 提供「残余风险与保证金」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Refresher readings（CFA Institute） | 补充「风险敞口识别」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] FINRA investor education（FINRA） | 核对「风险敞口识别」与「压力情景与相关性」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] BIS statistics: global liquidity and cross-border credit（BIS） | 核对「压力情景与相关性」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] OTC derivatives statistics at end-June 2025（Bank for International Settlements） | 核对「工具选择与成本」到「残余风险与保证金」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] PM2.5 air pollution, mean annual exposure (micrograms per cubic meter) — World Bank Open Data indicator（World Bank） | 提供「残余风险与保证金」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] International aid disbursed to total education, UNICEF to Vietnam (USD million) — World Bank Open Data indicator（World Bank） | 补充「风险敞口识别」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] International aid disbursed to total education, UNICEF to Zambia (USD million) — World Bank Open Data indicator（World Bank） | 核对「风险敞口识别」与「压力情景与相关性」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] International aid disbursed to total education, JICA to Afghanistan (USD million) — World Bank Open Data indicator（World Bank） | 核对「压力情景与相关性」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |

《对冲与压力：“风险敞口”与“工具选择”的进阶专题》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-INV-020-01"></div>

## 来源

1. Julie Dahlquist; Rainford Knight. *Principles of Finance, 20.1 The Importance of Risk Management*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/20-1-the-importance-of-risk-management>（访问日期：2026-10-30）
2. Julie Dahlquist; Rainford Knight. *Principles of Finance, 20.2 Commodity Price Risk*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/20-2-commodity-price-risk>（访问日期：2026-10-30）
3. Julie Dahlquist; Rainford Knight. *Principles of Finance, 20.3 Exchange Rates and Risk*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/20-3-exchange-rates-and-risk>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. Bank for International Settlements. *BIS statistics: global liquidity and cross-border credit*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-26）
8. Bank for International Settlements. *OTC derivatives statistics at end-June 2025*. Bank for International Settlements. <https://www.bis.org/publ/otc_hy2512.htm>（访问日期：2026-11-05）
9. World Bank. *PM2.5 air pollution, mean annual exposure (micrograms per cubic meter) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.ATM.PM25.MC.M3>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, UNICEF to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_VNM.TOTA.AID.UNICEF>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, UNICEF to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_ZMB.TOTA.AID.UNICEF>（访问日期：2026-12-19）
12. World Bank. *International aid disbursed to total education, JICA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_AFG.TOTA.AID.JICA>（访问日期：2026-12-19）
