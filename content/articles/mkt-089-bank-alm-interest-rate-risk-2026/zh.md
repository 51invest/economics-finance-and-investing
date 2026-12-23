---
lang: zh-CN
title: "银行资产负债管理：利率风险、久期缺口与流动性缓冲"
slug: bank-alm-interest-rate-risk-2026
summary: "解释银行 ALM 的利率重定价缺口、经济价值敏感性、流动性覆盖率与压力测试，说明存款行为的作用。"
---

## 定义

银行资产负债管理（ALM）协调资产与负债的期限、利率与流动性，以控制净息差波动和净值风险。利率重定价缺口比较一定期限内重定价资产与负债之差；久期缺口衡量资产与负债久期差异，利率变动会通过股权经济价值放大。

存款行为至关重要：核心存款稳定、重定价慢，活期与定期期限不同；若存款流失或成本上升，银行需用批发融资或卖资产应对。流动性覆盖率（LCR）要求持有足够优质流动性资产应对 30 天压力，净稳定资金比例（NSFR）约束长期资金匹配。 [1][2]

## 直觉

把银行 ALM 想成家庭固定利率房贷与浮动存款：资产长期固定、负债短期浮动，利率上升时负债成本涨得比资产收益快，净息差被压缩；若储户同时取钱，还得卖资产，久期缺口和流动性风险一起爆发。 [2][3]

## 正式表达

压力测试应覆盖利率大幅变化、存款流失、资产折价、批发融资冻结与信用损失；模型需校准提前还款、存款重定价与行为假设。利率上升不一定利好银行，取决于资产—负债重定价速度与市场定价；持有到期债券的未实现损失也会影响资本与信心。 [3][4]

把上述机制落到本文链条，可写成「利率风险 → 久期缺口 → 流动性缓冲 → 银行净息差与资本」。下文的教学算例以「基准ALM」为参照，列出「利率急升」「基准ALM」「短端对冲加缓冲」「存款流失叠加」四种情景（64/100/112/48 银行ALM稳健指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「利率风险 → 久期缺口 → 流动性缓冲 → 银行净息差与资本」。下文的教学算例以「基准ALM」为参照，列出「利率急升」「基准ALM」「短端对冲加缓冲」「存款流失叠加」四种情景（64/100/112/48 银行ALM稳健指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「利率风险 → 久期缺口 → 流动性缓冲 → 银行净息差与资本」。下文的教学算例以「基准ALM」为参照，列出「利率急升」「基准ALM」「短端对冲加缓冲」「存款流失叠加」四种情景（64/100/112/48 银行ALM稳健指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「利率风险 → 久期缺口 → 流动性缓冲 → 银行净息差与资本」。下文的教学算例以「基准ALM」为参照，列出「利率急升」「基准ALM」「短端对冲加缓冲」「存款流失叠加」四种情景（64/100/112/48 银行ALM稳健指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「利率风险 → 久期缺口 → 流动性缓冲 → 银行净息差与资本」。下文的教学算例以「基准ALM」为参照，列出「利率急升」「基准ALM」「短端对冲加缓冲」「存款流失叠加」四种情景（64/100/112/48 银行ALM稳健指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「利率风险 → 久期缺口 → 流动性缓冲 → 银行净息差与资本」。下文的教学算例以「基准ALM」为参照，列出「利率急升」「基准ALM」「短端对冲加缓冲」「存款流失叠加」四种情景（64/100/112/48 银行ALM稳健指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「利率风险 → 久期缺口 → 流动性缓冲 → 银行净息差与资本」。下文的教学算例以「基准ALM」为参照，列出「利率急升」「基准ALM」「短端对冲加缓冲」「存款流失叠加」四种情景（64/100/112/48 银行ALM稳健指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

## 适用条件

常见误解是认为银行受益于所有加息，或把账面持有到期估值当作无风险。加息对净息差的影响取决于重定价缺口，对资本的影响取决于 AOCI 与久期；流动性风险可能在资本充足率仍高时突然出现。 [4][5]

## 例子与计算

假设银行资产久期 5 年、负债久期 2 年，久期缺口为 3 年。市场利率上升 150 个基点，资产市值下跌多于负债，权益受损；若银行用利率互换缩短资产久期并持有充足高流动性资产，利率风险下降，但若存款同时流失，流动性缓冲仍可能吃紧。

| 情景 | 数值（银行ALM稳健指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 利率急升 | 64 | -36 | -36.0% |
| 基准ALM | 100 | 0 | 0.0% |
| 短端对冲加缓冲 | 112 | +12 | 12.0% |
| 存款流失叠加 | 48 | -52 | -52.0% |

以基准ALM（100 银行ALM稳健指数点）为参照，短端对冲加缓冲为 112，差值为 112 − 100 = +12（银行ALM稳健指数点），相对变化为 (+12 ÷ 100) × 100% = 12.0%；存款流失叠加为 48，相对基准差值为 48 − 100 = -52（银行ALM稳健指数点），相对变化为 (-52 ÷ 100) × 100% = -52.0%。银行资产负债管理要同时管理久期缺口、流动性缓冲和存款稳定性；利率风险与流动性风险会互相放大，不能只靠单一的久期或比率指标。

《银行资产负债管理：利率风险、久期缺口与流动性缓冲》表中的数值和百分比是在银行ALM稳健指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把相关关系当成因果、把名义变化当成实际变化、把教学算例当成实测数据，或者忽略来源只覆盖其明确表述的范围。 [1][5]

## 关联

- 先修：FIN-030（金融稳定）；关联阅读：MKT-008（银行理财与信托产品）、MKT-023（保险与养老产品结构）。

## 图解

下面四幅图依次给出《银行资产负债管理：利率风险、久期缺口与流动性缓冲》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组银行ALM稳健指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="mkt-089-zh-1-title mkt-089-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-zh-1-title">银行资产负债管理：利率风险、久期缺口与流动性缓冲 图 1</title>
    <desc id="mkt-089-zh-1-desc">图 1 展示《银行资产负债管理：利率风险、久期缺口与流动性缓冲》的机制链：利率风险、久期缺口、流动性缓冲、银行净息差与资本；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">利率风险</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">久期缺口</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">流动性缓冲</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">银行净息差与资</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">本</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">利率风险 → 久期缺口 → 流动性缓冲 → 银行净息差与资</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「利率风险」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-089-zh-2-title mkt-089-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-zh-2-title">银行资产负债管理：利率风险、久期缺口与流动性缓冲 图 2</title>
    <desc id="mkt-089-zh-2-desc">图 2 为《银行资产负债管理：利率风险、久期缺口与流动性缓冲》教学算例的情景对照：利率急升 64、基准ALM 100、短端对冲加缓冲 112、存款流失叠加 48，单位 银行ALM稳健指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">利率急升</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准ALM</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">短端对冲加缓冲</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">存款流失叠加</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（64 / 100 / 112 / 48）。单位：银行ALM稳健指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-089-zh-3-title mkt-089-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-zh-3-title">银行资产负债管理：利率风险、久期缺口与流动性缓冲 图 3</title>
    <desc id="mkt-089-zh-3-desc">图 3 复核《银行资产负债管理：利率风险、久期缺口与流动性缓冲》教学算例的四个情景数值：利率急升 64、基准ALM 100、短端对冲加缓冲 112、存款流失叠加 48，基准 100，单位 银行ALM稳健指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="150" width="56" height="70" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="143" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">利率急升</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准ALM</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">短端对冲加</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">缓冲</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">存款流失叠</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">加</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：银行ALM稳健指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-089-zh-4-title mkt-089-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-zh-4-title">银行资产负债管理：利率风险、久期缺口与流动性缓冲 图 4</title>
    <desc id="mkt-089-zh-4-desc">图 4 以两栏列出《银行资产负债管理：利率风险、久期缺口与流动性缓冲》的适用条件与失效边界：左栏为「利率风险」「久期缺口」「流动性缓冲」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「利率风险」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「久期缺口」到「流动性缓冲」的传递未</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③银行资产负债管理要同时管理久期缺口、</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">流动性缓冲和存款稳定性</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「银行净息差与资本」的度量口径或样本</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「久期缺口」被外部冲击替代，观察不到</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">「流动性缓冲」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「利率风险」→「银行净息差与资本」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「利率风险」到「银行净息差与资本」的关系写成条件链。若只看到「利率风险」改善就断言「银行净息差与资本」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「利率急升」与「短端对冲加缓冲」两种情景：久期缺口和流动性缓冲分别如何变化，进而把银行净息差与资本推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（短端对冲加缓冲）。** 本文算例给出利率急升 64、基准ALM 100、短端对冲加缓冲 112、存款流失叠加 48（单位：银行ALM稳健指数点）。计算短端对冲加缓冲相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（存款流失叠加）。** 计算存款流失叠加 48 与利率急升 64 的差值和倍数（倍数保留两位小数），再计算存款流失叠加相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是BIS的《BIS statistics》。它能为本文关于「利率风险」或「久期缺口」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 64、100、112、48（利率急升、基准ALM、短端对冲加缓冲、存款流失叠加；单位：银行ALM稳健指数点）。这些数字属于什么证据类型？如果一份报告写“存款流失叠加情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“银行资产负债管理要同时管理久期缺口、流动性缓冲和存款稳定性；利率风险与流动性风险会互相放大，不能只靠单一的久期或比率指标。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 MKT-008《银行理财与信托产品》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「久期缺口→流动性缓冲」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「银行净息差与资本」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“银行资产负债管理要同时管理久期缺口、流动性缓冲和存款稳定性；利率风险与流动性风险会互相放大，不能只靠单一的久期或比率指标。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景存款流失叠加（48 银行ALM稳健指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「利率风险」→「久期缺口」→「流动性缓冲」→「银行净息差与资本」；若「久期缺口」或「流动性缓冲」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「利率急升」情景下，久期缺口与流动性缓冲的组合使银行净息差与资本为 64（银行ALM稳健指数点）；在「短端对冲加缓冲」情景下二者改善，银行净息差与资本升至 112。若久期缺口被外部制度或价格因素抵消，或流动性缓冲无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 112 − 100 = +12（银行ALM稳健指数点）；相对变化 (+12 ÷ 100) × 100% = 12.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 64 = -16（银行ALM稳健指数点）；倍数 48 ÷ 64 ≈ 0.75；相对基准 (48 − 100) ÷ 100 × 100% = -52.0%。四个情景中最低的是存款流失叠加（48），最高的是短端对冲加缓冲（112）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「利率风险」「久期缺口」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「流动性缓冲」到「银行净息差与资本」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按银行ALM稳健指数点口径构造的教学情景：存款流失叠加取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（银行净息差与资本）；②单位（银行ALM稳健指数点）与基准情景（基准ALM，基准值 100）；③四个情景标签及取值（利率急升、基准ALM、短端对冲加缓冲、存款流失叠加）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「利率风险」之外的外部冲击同时改变了「久期缺口」与「银行净息差与资本」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「流动性缓冲」的度量失真。可检验含义：控制外部冲击或更换数据口径后，银行净息差与资本的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「久期缺口」和「流动性缓冲」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的银行ALM稳健指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「久期缺口」的运作方式是否相同；②「流动性缓冲」的约束、成本或制度条件是否可比；③银行ALM稳健指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“银行资产负债管理要同时管理久期缺口、流动性缓冲和存款稳定性；利率风险与流动性风险会互相放大，不能只靠单一的久期或比率指标。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（银行ALM稳健指数点）、基准（基准ALM，基准值 100）与四个情景标签；③独立复算差值和百分比（如 112 − 100 = +12，12.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] BIS statistics（BIS） | 核对「利率风险」与「久期缺口」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] FDIC: Historical Timeline（FDIC） | 核对「久期缺口」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] History of the Federal Reserve System（Federal Reserve Board） | 核对「流动性缓冲」到「银行净息差与资本」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)（FRED） | 提供「银行净息差与资本」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] European Central Bank（ECB） | 补充「利率风险」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《银行资产负债管理：利率风险、久期缺口与流动性缓冲》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-FIN-006-02"></div>

## 来源

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-12-22）
2. Federal Deposit Insurance Corporation. *FDIC: Historical Timeline*. FDIC. <https://www.fdic.gov/about/history/>（访问日期：2026-12-22）
3. Board of Governors of the Federal Reserve System. *History of the Federal Reserve System*. Federal Reserve Board. <https://www.federalreserve.gov/aboutthefed/history.htm>（访问日期：2026-12-22）
4. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10>（访问日期：2026-12-22）
5. European Central Bank. *European Central Bank*. ECB. <https://www.ecb.europa.eu/home/html/index.en.html>（访问日期：2026-12-22）
