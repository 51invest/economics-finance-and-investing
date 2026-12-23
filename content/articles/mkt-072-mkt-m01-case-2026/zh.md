---
lang: zh-CN
title: 现金与货币市场：“活定期”与“存单”的案例研判
slug: mkt-m01-case-2026
summary: "比较活期存款、定期存款、大额存单与商业票据的定价、流动性和信用风险，说明货币市场如何在安全性与收益之间权衡。"
---

## 定义

货币市场交易期限通常在一年以内的高流动性工具。活期存款可随时提取但利率通常最低；定期存款期限固定、提前支取会损失利息；大额存单由银行发行、面额较大、可在二级市场转让；商业票据是企业签发的短期无担保债务，依赖发行人的信用和展期能力。 [1][2]

## 直觉

把钱放在活期，图的是随时能取；换成定期或存单，愿意牺牲流动性换多一点利息；买商业票据收益更高，但你承担企业到期还不上或无法滚动发行的风险。收益差不是白给的，正是期限、流动性和信用风险的补偿。 [2][3]

## 正式表达

把本文机制写成条件链：期限与流动性 → 发行人信用 → 市场利率与再融资 → 货币工具定价与风险。在「信用担忧与展期难」「基准货币市场」「高信用短期限」「流动性冻结」四种教学情景中，货币工具定价与风险分别取 64 / 100 / 112 / 46（货币工具安全收益指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

货币市场工具的定价比较适用于流动性较好、信用披露充分的发行人和机构投资者。若出现货币基金挤兑、银行信用担忧或高收益票据市场冻结，流动性和信用溢价会突然扩大，原本短期的工具也可能难以变现。 [3][4]

## 例子与计算

假设 3 个月期国债收益率 4%、大额存单 4.5%、AA 级商业票据 5.2%。商业票据多出的 1.2 个百分点补偿信用与展期风险；若发行人评级下调或货币基金赎回，票据可能卖不出去，只能持有到期或折价转让。 [4][5]

| 情景 | 数值（货币工具安全收益指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 信用担忧与展期难 | 64 | -36 | -36.0% |
| 基准货币市场 | 100 | 0 | 0.0% |
| 高信用短期限 | 112 | +12 | 12.0% |
| 流动性冻结 | 46 | -54 | -54.0% |

以基准货币市场（100 货币工具安全收益指数点）为参照，高信用短期限为 112，差值为 112 − 100 = +12（货币工具安全收益指数点），相对变化为 (+12 ÷ 100) × 100% = 12.0%；流动性冻结为 46，相对基准差值为 46 − 100 = -54（货币工具安全收益指数点），相对变化为 (-54 ÷ 100) × 100% = -54.0%。货币市场工具没有绝对安全：收益率差对应期限、流动性、信用和再融资风险；现金管理要匹配用款时间、发行人的信用和极端赎回情景。

《现金与货币市场：“活定期”与“存单”的案例研判》表中的数值和百分比是在货币工具安全收益指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把货币基金、存单或商业票据当成“准现金”而没有信用和流动性风险。它们的净值或价格可能因利率、违约或赎回压力波动；高收益往往意味着更长的锁定期或更弱的信用。 [1][5]

## 关联

- 先修：MKT-002（现金与货币市场工具）；关联阅读：MKT-001（资产与工具的区别）、MKT-002（现金与货币市场工具）。

## 图解

下面四幅图依次给出《现金与货币市场：“活定期”与“存单”的案例研判》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组货币工具安全收益指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="mkt-072-zh-1-title mkt-072-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-072-zh-1-title">现金与货币市场：“活定期”与“存单”的案例研判 图 1</title>
    <desc id="mkt-072-zh-1-desc">图 1 展示《现金与货币市场：“活定期”与“存单”的案例研判》的机制链：期限与流动性、发行人信用、市场利率与再融资、货币工具定价与风险；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">期限与流动性</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">发行人信用</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">市场利率与再融</text>
    <text x="282" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">资</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">货币工具定价与</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">风险</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">期限与流动性 → 发行人信用 → 市场利率与再融 → 货币工具定价与</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「期限与流动性」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-072-zh-2-title mkt-072-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-072-zh-2-title">现金与货币市场：“活定期”与“存单”的案例研判 图 2</title>
    <desc id="mkt-072-zh-2-desc">图 2 为《现金与货币市场：“活定期”与“存单”的案例研判》教学算例的情景对照：信用担忧与展期难 64、基准货币市场 100、高信用短期限 112、流动性冻结 46，单位 货币工具安全收益指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">信用担忧与展期难</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准货币市场</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">高信用短期限</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">流动性冻结</text>
    <rect x="180" y="200" width="70" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="256" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（64 / 100 / 112 / 46）。单位：货币工具安全收益指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-072-zh-3-title mkt-072-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-072-zh-3-title">现金与货币市场：“活定期”与“存单”的案例研判 图 3</title>
    <desc id="mkt-072-zh-3-desc">图 3 复核《现金与货币市场：“活定期”与“存单”的案例研判》教学算例的四个情景数值：信用担忧与展期难 64、基准货币市场 100、高信用短期限 112、流动性冻结 46，基准 100，单位 货币工具安全收益指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="147" width="56" height="73" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="140" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">信用担忧与</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">展期难</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准货币市</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">场</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高信用短期</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">限</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">流动性冻结</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：货币工具安全收益指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-072-zh-4-title mkt-072-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-072-zh-4-title">现金与货币市场：“活定期”与“存单”的案例研判 图 4</title>
    <desc id="mkt-072-zh-4-desc">图 4 以两栏列出《现金与货币市场：“活定期”与“存单”的案例研判》的适用条件与失效边界：左栏为「期限与流动性」「发行人信用」「市场利率与再融资」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「期限与流动性」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「发行人信用」到「市场利率与再融资」</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③货币市场工具没有绝对安全：收益率差对</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">应期限、流动性、信用和再融资风险</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「货币工具定价与风险」的度量口径或样</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「发行人信用」被外部冲击替代，观察不</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">到「市场利率与再融资」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「期限与流动性」→「货币工具定价与风险」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「期限与流动性」到「货币工具定价与风险」的关系写成条件链。若只看到「期限与流动性」改善就断言「货币工具定价与风险」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「信用担忧与展期难」与「高信用短期限」两种情景：发行人信用和市场利率与再融资分别如何变化，进而把货币工具定价与风险推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（高信用短期限）。** 本文算例给出信用担忧与展期难 64、基准货币市场 100、高信用短期限 112、流动性冻结 46（单位：货币工具安全收益指数点）。计算高信用短期限相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（流动性冻结）。** 计算流动性冻结 46 与信用担忧与展期难 64 的差值和倍数（倍数保留两位小数），再计算流动性冻结相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是TreasuryDirect的《Treasury Bills》。它能为本文关于「期限与流动性」或「发行人信用」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 64、100、112、46（信用担忧与展期难、基准货币市场、高信用短期限、流动性冻结；单位：货币工具安全收益指数点）。这些数字属于什么证据类型？如果一份报告写“流动性冻结情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“货币市场工具没有绝对安全：收益率差对应期限、流动性、信用和再融资风险；现金管理要匹配用款时间、发行人的信用和极端赎回情景。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 MKT-001《资产与工具的区别》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「发行人信用→市场利率与再融资」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「货币工具定价与风险」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“货币市场工具没有绝对安全：收益率差对应期限、流动性、信用和再融资风险；现金管理要匹配用款时间、发行人的信用和极端赎回情景。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景流动性冻结（46 货币工具安全收益指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把信用担忧与展期难、基准货币市场、高信用短期限、流动性冻结标为 64 / 100 / 112 / 46（货币工具安全收益指数点）。如果一篇报告只引用高信用短期限（112）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「货币工具定价与风险」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「期限与流动性→发行人信用→市场利率与再融资→货币工具定价与风险」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「期限与流动性」→「发行人信用」→「市场利率与再融资」→「货币工具定价与风险」；若「发行人信用」或「市场利率与再融资」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「信用担忧与展期难」情景下，发行人信用与市场利率与再融资的组合使货币工具定价与风险为 64（货币工具安全收益指数点）；在「高信用短期限」情景下二者改善，货币工具定价与风险升至 112。若发行人信用被外部制度或价格因素抵消，或市场利率与再融资无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 112 − 100 = +12（货币工具安全收益指数点）；相对变化 (+12 ÷ 100) × 100% = 12.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 46 − 64 = -18（货币工具安全收益指数点）；倍数 46 ÷ 64 ≈ 0.72；相对基准 (46 − 100) ÷ 100 × 100% = -54.0%。四个情景中最低的是流动性冻结（46），最高的是高信用短期限（112）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「期限与流动性」「发行人信用」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「市场利率与再融资」到「货币工具定价与风险」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按货币工具安全收益指数点口径构造的教学情景：流动性冻结取 46”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（货币工具定价与风险）；②单位（货币工具安全收益指数点）与基准情景（基准货币市场，基准值 100）；③四个情景标签及取值（信用担忧与展期难、基准货币市场、高信用短期限、流动性冻结）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「期限与流动性」之外的外部冲击同时改变了「发行人信用」与「货币工具定价与风险」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「市场利率与再融资」的度量失真。可检验含义：控制外部冲击或更换数据口径后，货币工具定价与风险的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「发行人信用」和「市场利率与再融资」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的货币工具安全收益指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「发行人信用」的运作方式是否相同；②「市场利率与再融资」的约束、成本或制度条件是否可比；③货币工具安全收益指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“货币市场工具没有绝对安全：收益率差对应期限、流动性、信用和再融资风险；现金管理要匹配用款时间、发行人的信用和极端赎回情景。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（货币工具安全收益指数点）、基准（基准货币市场，基准值 100）与四个情景标签；③独立复算差值和百分比（如 112 − 100 = +12，12.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准货币市场（100）及其他情景信用担忧与展期难、流动性冻结。准确表述：在货币工具安全收益指数点口径的教学假设下，高信用短期限取 112，用于演示「发行人信用→市场利率与再融资」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量市场利率与再融资与货币工具定价与风险，可排除只凭「期限与流动性」变化就推断结果的误读；第二类是对照或反事实证据：找到「发行人信用」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准货币市场」为基准情景，观察①「期限与流动性」的变化指标；②「发行人信用」与「市场利率与再融资」的中间指标；③「货币工具定价与风险」的结果指标（用货币工具安全收益指数点或同口径度量）。边界：货币市场工具没有绝对安全：收益率差对应期限、流动性、信用和再融资风险；现金管理要匹配用款时间、发行人的信用和极端赎回情景。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Treasury Bills（TreasuryDirect） | 核对「期限与流动性」与「发行人信用」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Money Market Funds（SEC） | 核对「发行人信用」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Deposit Insurance（FDIC） | 核对「市场利率与再融资」到「货币工具定价与风险」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] IAS 7 Statement of Cash Flows（IFRS Foundation） | 提供「货币工具定价与风险」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Principles of Finance 2e, §1.7 Financial Instruments（OpenStax (Rice University)） | 补充「期限与流动性」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] Commercial Paper Rates and Outstanding Summary - About Commercial Paper（Federal Reserve Board） | 核对「期限与流动性」与「发行人信用」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] Commitments of Traders reports（CFTC） | 核对「发行人信用」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] EIA energy data（EIA） | 核对「市场利率与再融资」到「货币工具定价与风险」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] International aid disbursed to basic education, Netherlands to Burkina Faso (USD million) — World Bank Open Data indicator（World Bank） | 提供「货币工具定价与风险」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] International aid disbursed to basic education, KfW to Côte d'Ivoire (USD million) — World Bank Open Data indicator（World Bank） | 补充「期限与流动性」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] International aid disbursed to basic education, UNICEF to Cameroun (USD million) — World Bank Open Data indicator（World Bank） | 核对「期限与流动性」与「发行人信用」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] International aid disbursed to basic education, IMOA to Djibouti (USD million) — World Bank Open Data indicator（World Bank） | 核对「发行人信用」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |

《现金与货币市场：“活定期”与“存单”的案例研判》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-MKT-002-01"></div>

<div data-photo="PH-MKT-072-01"></div>

## 来源

1. U.S. Department of the Treasury. *Treasury Bills*. TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/treasury-bills/>（访问日期：2026-11-04）
2. U.S. Securities and Exchange Commission. *Money Market Funds*. SEC. <https://www.sec.gov/spotlight/money-market.shtml>（访问日期：2026-10-30）
3. Federal Deposit Insurance Corporation. *Deposit Insurance*. FDIC. <https://www.fdic.gov/resources/deposit-insurance/>（访问日期：2026-10-30）
4. IFRS Foundation. *IAS 7 Statement of Cash Flows*. IFRS Foundation. <https://www.ifrs.org/issued-standards/list-of-standards/ias-7-statement-of-cash-flows/>（访问日期：2026-11-04）
5. Anneusha Raval et al.. *Principles of Finance 2e, §1.7 Financial Instruments*. OpenStax (Rice University). <https://openstax.org/books/principles-finance-2e/pages/1-7-financial-instruments>（访问日期：2026-11-05）
6. Board of Governors of the Federal Reserve System. *Commercial Paper Rates and Outstanding Summary - About Commercial Paper*. Federal Reserve Board. <https://www.federalreserve.gov/releases/cp/about.htm>（访问日期：2026-11-05）
7. U.S. Commodity Futures Trading Commission. *Commitments of Traders reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
8. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
9. World Bank. *International aid disbursed to basic education, Netherlands to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_BFA.BAS.AID.NLD>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, KfW to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_CIV.BAS.AID.KFW>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, UNICEF to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_CMR.BAS.AID.UNICEF>（访问日期：2026-12-19）
12. World Bank. *International aid disbursed to basic education, IMOA to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_DJI.BAS.AID.IMOA>（访问日期：2026-12-19）
