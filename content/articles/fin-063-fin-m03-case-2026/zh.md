---
lang: zh-CN
title: 银行原理：“银行资产负债表”与“存贷款”的案例研判
slug: fin-m03-case-2026
summary: "从银行资产负债表和存贷款派生过程出发，解释准备金、资本、流动性与信用创造之间的关系，以及挤兑为何发生。"
---

## 定义

银行资产负债表左边是现金、准备金、证券和贷款，右边是存款、批发融资、债券和股东权益。贷款创造存款，但银行必须持有足够的准备金满足支付清算，并保有资本吸收损失、流动性资产应对提款。 [1][2]

## 直觉

银行不是把储户的钱原封不动锁在金库，而是把大部分资金贷出去赚利差，只留一部分准备支付日常提款。经济好时这种期限转换提高资金效率；一旦储户同时来取钱，银行被迫卖资产，原本能还的贷款也可能变成巨额损失。 [2][3]

## 正式表达

把本文机制写成条件链：存款与准备金 → 贷款与证券配置 → 信用创造与期限转换 → 银行流动性与偿付能力。在「挤兑提款」「基准存贷款」「准备金与资本充足」「批发融资冻结」四种教学情景中，银行流动性与偿付能力分别取 62 / 100 / 114 / 48（银行稳健指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

存贷款与准备金分析适用于部分准备金银行体系，并需区分央行准备金、库存现金与合格流动性资产。若银行依赖批发融资、影子银行或外币负债，传统存款框架不足以解释风险，还要看回购抵押品、外币错配与市场流动性。 [3][4]

## 例子与计算

假设银行吸收 100 亿元存款，法定与审慎准备金共 12 亿元，资本 10 亿元，其余发放贷款和证券投资。若 20% 储户同时取款，银行需迅速变现资产；若合格流动性资产充足可应对，若没有则被迫折价抛售，资本可能被损失吞噬。 [4][5]

| 情景 | 数值（银行稳健指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 挤兑提款 | 62 | -38 | -38.0% |
| 基准存贷款 | 100 | 0 | 0.0% |
| 准备金与资本充足 | 114 | +14 | 14.0% |
| 批发融资冻结 | 48 | -52 | -52.0% |

以基准存贷款（100 银行稳健指数点）为参照，准备金与资本充足为 114，差值为 114 − 100 = +14（银行稳健指数点），相对变化为 (+14 ÷ 100) × 100% = 14.0%；批发融资冻结为 48，相对基准差值为 48 − 100 = -52（银行稳健指数点），相对变化为 (-52 ÷ 100) × 100% = -52.0%。银行通过期限转换和信用创造服务经济，但准备金、资本和流动性缓冲缺一不可；分析银行风险要同时看资产质量、负债稳定性与表外敞口。

《银行原理：“银行资产负债表”与“存贷款”的案例研判》表中的数值和百分比是在银行稳健指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解有两个：一是认为“银行把存款全部贷出去，所以准备金率为零时能无限创造货币”，忽略支付清算与资本约束；二是把存款保险当作消除所有风险，忽略保险覆盖上限、道德风险和银行资产质量。 [1][5]

## 关联

- 先修：FIN-003（银行资产负债表）；关联阅读：FIN-003（银行资产负债表）、FIN-004（存款贷款与信用创造）。

## 图解

下面四幅图依次给出《银行原理：“银行资产负债表”与“存贷款”的案例研判》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组银行稳健指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="fin-063-zh-1-title fin-063-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-063-zh-1-title">银行原理：“银行资产负债表”与“存贷款”的案例研判 图 1</title>
    <desc id="fin-063-zh-1-desc">图 1 展示《银行原理：“银行资产负债表”与“存贷款”的案例研判》的机制链：存款与准备金、贷款与证券配置、信用创造与期限转换、银行流动性与偿付能力；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">存款与准备金</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">贷款与证券配置</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">信用创造与期限</text>
    <text x="282" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">转换</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">银行流动性与偿</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">付能力</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">存款与准备金 → 贷款与证券配置 → 信用创造与期限 → 银行流动性与偿</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「存款与准备金」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-063-zh-2-title fin-063-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-063-zh-2-title">银行原理：“银行资产负债表”与“存贷款”的案例研判 图 2</title>
    <desc id="fin-063-zh-2-desc">图 2 为《银行原理：“银行资产负债表”与“存贷款”的案例研判》教学算例的情景对照：挤兑提款 62、基准存贷款 100、准备金与资本充足 114、批发融资冻结 48，单位 银行稳健指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">挤兑提款</text>
    <rect x="180" y="68" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="278" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准存贷款</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">准备金与资本充足</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">批发融资冻结</text>
    <rect x="180" y="200" width="72" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="258" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（62 / 100 / 114 / 48）。单位：银行稳健指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-063-zh-3-title fin-063-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-063-zh-3-title">银行原理：“银行资产负债表”与“存贷款”的案例研判 图 3</title>
    <desc id="fin-063-zh-3-desc">图 3 复核《银行原理：“银行资产负债表”与“存贷款”的案例研判》教学算例的四个情景数值：挤兑提款 62、基准存贷款 100、准备金与资本充足 114、批发融资冻结 48，基准 100，单位 银行稳健指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">挤兑提款</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准存贷款</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">准备金与资</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">本充足</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">批发融资冻</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">结</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：银行稳健指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-063-zh-4-title fin-063-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-063-zh-4-title">银行原理：“银行资产负债表”与“存贷款”的案例研判 图 4</title>
    <desc id="fin-063-zh-4-desc">图 4 以两栏列出《银行原理：“银行资产负债表”与“存贷款”的案例研判》的适用条件与失效边界：左栏为「存款与准备金」「贷款与证券配置」「信用创造与期限转换」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「存款与准备金」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「贷款与证券配置」到「信用创造与期限</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">转换」的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③银行通过期限转换和信用创造服务经济，</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">但准备金、资本和流动性缓冲缺一不可</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「银行流动性与偿付能力」的度量口径或</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">样本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「贷款与证券配置」被外部冲击替代，观</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">察不到「信用创造与期限转换」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「存款与准备金」→「银行流动性与偿付能力」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「存款与准备金」到「银行流动性与偿付能力」的关系写成条件链。若只看到「存款与准备金」改善就断言「银行流动性与偿付能力」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「挤兑提款」与「准备金与资本充足」两种情景：贷款与证券配置和信用创造与期限转换分别如何变化，进而把银行流动性与偿付能力推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（准备金与资本充足）。** 本文算例给出挤兑提款 62、基准存贷款 100、准备金与资本充足 114、批发融资冻结 48（单位：银行稳健指数点）。计算准备金与资本充足相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（批发融资冻结）。** 计算批发融资冻结 48 与挤兑提款 62 的差值和倍数（倍数保留两位小数），再计算批发融资冻结相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax的《Principles of Economics 3e, 27.3 The Role of Banks》。它能为本文关于「存款与准备金」或「贷款与证券配置」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 62、100、114、48（挤兑提款、基准存贷款、准备金与资本充足、批发融资冻结；单位：银行稳健指数点）。这些数字属于什么证据类型？如果一份报告写“批发融资冻结情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“银行通过期限转换和信用创造服务经济，但准备金、资本和流动性缓冲缺一不可；分析银行风险要同时看资产质量、负债稳定性与表外敞口。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 FIN-003《银行资产负债表》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「贷款与证券配置→信用创造与期限转换」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「银行流动性与偿付能力」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“银行通过期限转换和信用创造服务经济，但准备金、资本和流动性缓冲缺一不可；分析银行风险要同时看资产质量、负债稳定性与表外敞口。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景批发融资冻结（48 银行稳健指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把挤兑提款、基准存贷款、准备金与资本充足、批发融资冻结标为 62 / 100 / 114 / 48（银行稳健指数点）。如果一篇报告只引用准备金与资本充足（114）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「银行流动性与偿付能力」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「存款与准备金→贷款与证券配置→信用创造与期限转换→银行流动性与偿付能力」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「存款与准备金」→「贷款与证券配置」→「信用创造与期限转换」→「银行流动性与偿付能力」；若「贷款与证券配置」或「信用创造与期限转换」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「挤兑提款」情景下，贷款与证券配置与信用创造与期限转换的组合使银行流动性与偿付能力为 62（银行稳健指数点）；在「准备金与资本充足」情景下二者改善，银行流动性与偿付能力升至 114。若贷款与证券配置被外部制度或价格因素抵消，或信用创造与期限转换无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 114 − 100 = +14（银行稳健指数点）；相对变化 (+14 ÷ 100) × 100% = 14.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 62 = -14（银行稳健指数点）；倍数 48 ÷ 62 ≈ 0.77；相对基准 (48 − 100) ÷ 100 × 100% = -52.0%。四个情景中最低的是批发融资冻结（48），最高的是准备金与资本充足（114）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「存款与准备金」「贷款与证券配置」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「信用创造与期限转换」到「银行流动性与偿付能力」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按银行稳健指数点口径构造的教学情景：批发融资冻结取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（银行流动性与偿付能力）；②单位（银行稳健指数点）与基准情景（基准存贷款，基准值 100）；③四个情景标签及取值（挤兑提款、基准存贷款、准备金与资本充足、批发融资冻结）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「存款与准备金」之外的外部冲击同时改变了「贷款与证券配置」与「银行流动性与偿付能力」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「信用创造与期限转换」的度量失真。可检验含义：控制外部冲击或更换数据口径后，银行流动性与偿付能力的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「贷款与证券配置」和「信用创造与期限转换」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的银行稳健指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「贷款与证券配置」的运作方式是否相同；②「信用创造与期限转换」的约束、成本或制度条件是否可比；③银行稳健指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“银行通过期限转换和信用创造服务经济，但准备金、资本和流动性缓冲缺一不可；分析银行风险要同时看资产质量、负债稳定性与表外敞口。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（银行稳健指数点）、基准（基准存贷款，基准值 100）与四个情景标签；③独立复算差值和百分比（如 114 − 100 = +14，14.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准存贷款（100）及其他情景挤兑提款、批发融资冻结。准确表述：在银行稳健指数点口径的教学假设下，准备金与资本充足取 114，用于演示「贷款与证券配置→信用创造与期限转换」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量信用创造与期限转换与银行流动性与偿付能力，可排除只凭「存款与准备金」变化就推断结果的误读；第二类是对照或反事实证据：找到「贷款与证券配置」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准存贷款」为基准情景，观察①「存款与准备金」的变化指标；②「贷款与证券配置」与「信用创造与期限转换」的中间指标；③「银行流动性与偿付能力」的结果指标（用银行稳健指数点或同口径度量）。边界：银行通过期限转换和信用创造服务经济，但准备金、资本和流动性缓冲缺一不可；分析银行风险要同时看资产质量、负债稳定性与表外敞口。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Principles of Economics 3e, 27.3 The Role of Banks（OpenStax） | 核对「存款与准备金」与「贷款与证券配置」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Assets and Liabilities of Commercial Banks in the United States (H.8)（Board of Governors of the Federal Reserve System） | 核对「贷款与证券配置」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Basel III: international regulatory framework for banks（Bank for International Settlements） | 核对「信用创造与期限转换」到「银行流动性与偿付能力」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Principles of Accounting, Volume 1: Financial Accounting, 3.1 Describe Principles, Assumptions, and Concepts of Accounting and Their Relationship to Financial Statements（OpenStax） | 提供「银行流动性与偿付能力」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Federal Reserve data（Federal Reserve） | 补充「存款与准备金」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] Investor.gov（SEC） | 核对「存款与准备金」与「贷款与证券配置」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] Bank Lending Survey（European Central Bank） | 核对「贷款与证券配置」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] What is money?（European Central Bank） | 核对「信用创造与期限转换」到「银行流动性与偿付能力」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] Bank nonperforming loans to total gross loans (%) — World Development Indicators（World Bank） | 提供「银行流动性与偿付能力」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] IBRD loans and IDA credits (DOD, current US$) — World Bank Open Data indicator（World Bank） | 补充「存款与准备金」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] Multidimensional poverty headcount ratio (World Bank) (% of population) — World Bank Open Data indicator（World Bank） | 核对「存款与准备金」与「贷款与证券配置」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] 150300:OTHER PRODUCTS — World Bank Open Data indicator（World Bank） | 核对「贷款与证券配置」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [13] 1503000:ACQUISITIONS LESS DISPOSALS OF VALUABLES (Category) — World Bank Open Data indicator（World Bank） | 核对「信用创造与期限转换」到「银行流动性与偿付能力」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |

《银行原理：“银行资产负债表”与“存贷款”的案例研判》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-FIN-003-01"></div>

<div data-photo="PH-FIN-063-01"></div>

## 来源

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 27.3 The Role of Banks*. OpenStax. <https://openstax.org/books/principles-economics-3e/pages/27-3-the-role-of-banks>（访问日期：2026-10-30）
2. Board of Governors of the Federal Reserve System. *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h8/current/default.htm>（访问日期：2026-10-30）
3. Basel Committee on Banking Supervision, Bank for International Settlements. *Basel III: international regulatory framework for banks*. Bank for International Settlements. <https://www.bis.org/bcbs/basel3.htm>（访问日期：2026-10-30）
4. Mitchell Franklin; Patty Graybeal; Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting, 3.1 Describe Principles, Assumptions, and Concepts of Accounting and Their Relationship to Financial Statements*. OpenStax. <https://openstax.org/books/principles-financial-accounting/pages/3-1-describe-principles-assumptions-and-concepts-of-accounting-and-their-relationship-to-financial-statements>（访问日期：2026-11-03）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. European Central Bank. *Bank Lending Survey*. European Central Bank. <https://www.ecb.europa.eu/stats/ecb_surveys/bank_lending_survey/html/index.en.html>（访问日期：2026-10-30）
8. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html>（访问日期：2026-10-30）
9. World Bank. *Bank nonperforming loans to total gross loans (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FB.AST.NPER.ZS>（访问日期：2026-12-19）
10. World Bank. *IBRD loans and IDA credits (DOD, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.MWBG.CD>（访问日期：2026-12-19）
11. World Bank. *Multidimensional poverty headcount ratio (World Bank) (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.POV.MPWB>（访问日期：2026-12-19）
12. World Bank. *150300:OTHER PRODUCTS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/150300>（访问日期：2026-12-19）
13. World Bank. *1503000:ACQUISITIONS LESS DISPOSALS OF VALUABLES (Category) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1503000>（访问日期：2026-12-19）
