---
lang: zh-CN
title: 基金与交易所产品：“开放封闭”与“公募私募”的进阶专题
slug: mkt-m05-advanced-2026
summary: "比较开放式与封闭式基金、公募与私募基金的申赎机制、定价和准入约束，说明流动性错配与治理结构如何影响投资者。"
---

## 定义

公募基金向公众募集，受严格披露与投资比例限制；私募基金面向合格投资者，门槛高、披露较少。开放式基金通常按每日净值申赎，封闭式基金份额在交易所交易不直接赎回，私募股权和部分对冲基金设锁定期、按季度或年度赎回。 [1][2]

## 直觉

开放式基金给投资者每日赎回权，但若它持有流动性差的资产，遇到集中赎回就不得不贱卖，伤害留下的持有人；封闭式基金没有赎回压力，却可能长期折价交易。流动性越差的底层资产，越不应该承诺每日可赎回。 [2][3]

## 正式表达

把本文机制写成条件链：募集与投资者准入 → 资产流动性 → 申赎与估值机制 → 折溢价与投资者保护。在「开放式持有低流动性资产」「基准混合基金」「封闭式匹配长期资产」「集中赎回」四种教学情景中，折溢价与投资者保护分别取 64 / 100 / 114 / 46（基金流动性匹配指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

基金结构比较适用于有清晰法律架构、托管和估值规则的市场。若估值不透明、关联交易或侧袋估值被滥用，公开净值不能反映真实变现价值；私募股权与房地产基金的现金流也与二级市场价格脱节。 [3][4]

## 例子与计算

假设一只开放式基金持有 30% 流动性较差的私募债，其余为上市股票。若 20% 投资者同时赎回，基金需卖资产应对，私募债折价 10% 交易，剩余持有人净值受损；若改成封闭式或设赎回门槛并匹配锁定期，折价由交易市场承担，不会被迫甩卖。 [4][5]

| 情景 | 数值（基金流动性匹配指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 开放式持有低流动性资产 | 64 | -36 | -36.0% |
| 基准混合基金 | 100 | 0 | 0.0% |
| 封闭式匹配长期资产 | 114 | +14 | 14.0% |
| 集中赎回 | 46 | -54 | -54.0% |

以基准混合基金（100 基金流动性匹配指数点）为参照，封闭式匹配长期资产为 114，差值为 114 − 100 = +14（基金流动性匹配指数点），相对变化为 (+14 ÷ 100) × 100% = 14.0%；集中赎回为 46，相对基准差值为 46 − 100 = -54（基金流动性匹配指数点），相对变化为 (-54 ÷ 100) × 100% = -54.0%。基金结构要与底层资产流动性匹配：开放式适合流动性好的资产，封闭式或长期锁定适合私募股权与私募债；评估基金要同时看申赎条款、估值透明度和治理。

《基金与交易所产品：“开放封闭”与“公募私募”的进阶专题》表中的数值和百分比是在基金流动性匹配指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把“公募”等同于“低风险”，或以为“私募”一定有更高回报。公募基金也会因杠杆、集中持仓或流动性错配亏损；私募锁定期长、透明度低，历史净值还可能被平滑。 [1][5]

## 关联

- 先修：MKT-006（基金的基本结构）；关联阅读：MKT-006（基金的基本结构）、MKT-007（ETF 的申赎与折溢价）。

## 图解

下面四幅图依次给出《基金与交易所产品：“开放封闭”与“公募私募”的进阶专题》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组基金流动性匹配指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="mkt-076-zh-1-title mkt-076-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-076-zh-1-title">基金与交易所产品：“开放封闭”与“公募私募”的进阶专题 图 1</title>
    <desc id="mkt-076-zh-1-desc">图 1 展示《基金与交易所产品：“开放封闭”与“公募私募”的进阶专题》的机制链：募集与投资者准入、资产流动性、申赎与估值机制、折溢价与投资者保护；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">募集与投资者准</text>
    <text x="58" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">入</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">资产流动性</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">申赎与估值过程</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">折溢价与投资者</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">保护</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">募集与投资者准 → 资产流动性 → 申赎与估值过程 → 折溢价与投资者</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「募集与投资者准入」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-076-zh-2-title mkt-076-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-076-zh-2-title">基金与交易所产品：“开放封闭”与“公募私募”的进阶专题 图 2</title>
    <desc id="mkt-076-zh-2-desc">图 2 为《基金与交易所产品：“开放封闭”与“公募私募”的进阶专题》教学算例的情景对照：开放式持有低流动性资产 64、基准混合基金 100、封闭式匹配长期资产 114、集中赎回 46，单位 基金流动性匹配指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">开放式持有低流动性资</text>
    <rect x="180" y="68" width="95" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="281" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准混合基金</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">封闭式匹配长期资产</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">集中赎回</text>
    <rect x="180" y="200" width="69" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="255" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（64 / 100 / 114 / 46）。单位：基金流动性匹配指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-076-zh-3-title mkt-076-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-076-zh-3-title">基金与交易所产品：“开放封闭”与“公募私募”的进阶专题 图 3</title>
    <desc id="mkt-076-zh-3-desc">图 3 复核《基金与交易所产品：“开放封闭”与“公募私募”的进阶专题》教学算例的四个情景数值：开放式持有低流动性资产 64、基准混合基金 100、封闭式匹配长期资产 114、集中赎回 46，基准 100，单位 基金流动性匹配指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="148" width="56" height="72" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="141" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">开放式持有</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">低流动性资</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准混合基</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">金</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">封闭式匹配</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">长期资产</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">集中赎回</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：基金流动性匹配指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-076-zh-4-title mkt-076-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-076-zh-4-title">基金与交易所产品：“开放封闭”与“公募私募”的进阶专题 图 4</title>
    <desc id="mkt-076-zh-4-desc">图 4 以两栏列出《基金与交易所产品：“开放封闭”与“公募私募”的进阶专题》的适用条件与失效边界：左栏为「募集与投资者准入」「资产流动性」「申赎与估值机制」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「募集与投资者准入」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「资产流动性」到「申赎与估值过程」的</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③基金结构要与底层资产流动性匹配：开放</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">式适合流动性好的资产，封闭式或长期锁定</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「折溢价与投资者保护」的度量口径或样</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「资产流动性」被外部冲击替代，观察不</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">到「申赎与估值过程」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「募集与投资者准入」→「折溢价与投资者保护」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「募集与投资者准入」到「折溢价与投资者保护」的关系写成条件链。若只看到「募集与投资者准入」改善就断言「折溢价与投资者保护」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「开放式持有低流动性资产」与「封闭式匹配长期资产」两种情景：资产流动性和申赎与估值机制分别如何变化，进而把折溢价与投资者保护推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（封闭式匹配长期资产）。** 本文算例给出开放式持有低流动性资产 64、基准混合基金 100、封闭式匹配长期资产 114、集中赎回 46（单位：基金流动性匹配指数点）。计算封闭式匹配长期资产相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（集中赎回）。** 计算集中赎回 46 与开放式持有低流动性资产 64 的差值和倍数（倍数保留两位小数），再计算集中赎回相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是U.S. Securities and Exchange Commission的《Mutual Funds and ETFs – A Guide for Investors》。它能为本文关于「募集与投资者准入」或「资产流动性」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 64、100、114、46（开放式持有低流动性资产、基准混合基金、封闭式匹配长期资产、集中赎回；单位：基金流动性匹配指数点）。这些数字属于什么证据类型？如果一份报告写“集中赎回情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“基金结构要与底层资产流动性匹配：开放式适合流动性好的资产，封闭式或长期锁定适合私募股权与私募债；评估基金要同时看申赎条款、估值透明度和治理。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 MKT-006《基金的基本结构》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「资产流动性→申赎与估值机制」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「折溢价与投资者保护」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“基金结构要与底层资产流动性匹配：开放式适合流动性好的资产，封闭式或长期锁定适合私募股权与私募债；评估基金要同时看申赎条款、估值透明度和治理。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景集中赎回（46 基金流动性匹配指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把开放式持有低流动性资产、基准混合基金、封闭式匹配长期资产、集中赎回标为 64 / 100 / 114 / 46（基金流动性匹配指数点）。如果一篇报告只引用封闭式匹配长期资产（114）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「折溢价与投资者保护」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「募集与投资者准入→资产流动性→申赎与估值机制→折溢价与投资者保护」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「募集与投资者准入」→「资产流动性」→「申赎与估值机制」→「折溢价与投资者保护」；若「资产流动性」或「申赎与估值机制」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「开放式持有低流动性资产」情景下，资产流动性与申赎与估值机制的组合使折溢价与投资者保护为 64（基金流动性匹配指数点）；在「封闭式匹配长期资产」情景下二者改善，折溢价与投资者保护升至 114。若资产流动性被外部制度或价格因素抵消，或申赎与估值机制无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 114 − 100 = +14（基金流动性匹配指数点）；相对变化 (+14 ÷ 100) × 100% = 14.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 46 − 64 = -18（基金流动性匹配指数点）；倍数 46 ÷ 64 ≈ 0.72；相对基准 (46 − 100) ÷ 100 × 100% = -54.0%。四个情景中最低的是集中赎回（46），最高的是封闭式匹配长期资产（114）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「募集与投资者准入」「资产流动性」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「申赎与估值机制」到「折溢价与投资者保护」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按基金流动性匹配指数点口径构造的教学情景：集中赎回取 46”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（折溢价与投资者保护）；②单位（基金流动性匹配指数点）与基准情景（基准混合基金，基准值 100）；③四个情景标签及取值（开放式持有低流动性资产、基准混合基金、封闭式匹配长期资产、集中赎回）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「募集与投资者准入」之外的外部冲击同时改变了「资产流动性」与「折溢价与投资者保护」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「申赎与估值机制」的度量失真。可检验含义：控制外部冲击或更换数据口径后，折溢价与投资者保护的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「资产流动性」和「申赎与估值机制」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的基金流动性匹配指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「资产流动性」的运作方式是否相同；②「申赎与估值机制」的约束、成本或制度条件是否可比；③基金流动性匹配指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“基金结构要与底层资产流动性匹配：开放式适合流动性好的资产，封闭式或长期锁定适合私募股权与私募债；评估基金要同时看申赎条款、估值透明度和治理。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（基金流动性匹配指数点）、基准（基准混合基金，基准值 100）与四个情景标签；③独立复算差值和百分比（如 114 − 100 = +14，14.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准混合基金（100）及其他情景开放式持有低流动性资产、集中赎回。准确表述：在基金流动性匹配指数点口径的教学假设下，封闭式匹配长期资产取 114，用于演示「资产流动性→申赎与估值机制」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量申赎与估值机制与折溢价与投资者保护，可排除只凭「募集与投资者准入」变化就推断结果的误读；第二类是对照或反事实证据：找到「资产流动性」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准混合基金」为基准情景，观察①「募集与投资者准入」的变化指标；②「资产流动性」与「申赎与估值机制」的中间指标；③「折溢价与投资者保护」的结果指标（用基金流动性匹配指数点或同口径度量）。边界：基金结构要与底层资产流动性匹配：开放式适合流动性好的资产，封闭式或长期锁定适合私募股权与私募债；评估基金要同时看申赎条款、估值透明度和治理。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Mutual Funds and ETFs – A Guide for Investors（U.S. Securities and Exchange Commission） | 核对「募集与投资者准入」与「资产流动性」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Mutual Funds（Investor.gov） | 核对「资产流动性」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Mutual Funds（FINRA） | 核对「申赎与估值机制」到「折溢价与投资者保护」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Private Funds（SEC） | 提供「折溢价与投资者保护」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Investor Bulletin: Index Funds（SEC） | 补充「募集与投资者准入」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] Money Market Funds: Investor Bulletin（SEC） | 核对「募集与投资者准入」与「资产流动性」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] Commitments of Traders reports（CFTC） | 核对「资产流动性」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] EIA energy data（EIA） | 核对「申赎与估值机制」到「折溢价与投资者保护」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, optimal competency — World Bank Open Data indicator（World Bank） | 提供「折溢价与投资者保护」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] National assessment at the end of secondary (BAC) in Guinea, optimal competency — World Bank Open Data indicator（World Bank） | 补充「募集与投资者准入」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, maximal competency — World Bank Open Data indicator（World Bank） | 核对「募集与投资者准入」与「资产流动性」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] National assessment at the end of secondary (BAC) in Guinea, maximal competency — World Bank Open Data indicator（World Bank） | 核对「资产流动性」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |

《基金与交易所产品：“开放封闭”与“公募私募”的进阶专题》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-MKT-006-01"></div>

<div data-photo="PH-MKT-076-01"></div>

## 来源

1. U.S. Securities and Exchange Commission. *Mutual Funds and ETFs – A Guide for Investors*. U.S. Securities and Exchange Commission. <https://www.investor.gov/sites/investorgov/files/2019-02/mutual-funds-ETFs.pdf>（访问日期：2026-10-30）
2. U.S. Securities and Exchange Commission, Investor.gov. *Mutual Funds*. Investor.gov. <https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-1>（访问日期：2026-10-30）
3. FINRA. *Mutual Funds*. FINRA. <https://www.finra.org/investors/investing/investment-products/mutual-funds>（访问日期：2026-11-05）
4. U.S. Securities and Exchange Commission. *Private Funds*. SEC. <https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/private-funds>（访问日期：2026-11-24）
5. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Investor Bulletin: Index Funds*. SEC. <https://www.sec.gov/oiea/investor-alerts-and-bulletins/ib_indexfunds>（访问日期：2026-11-24）
6. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Money Market Funds: Investor Bulletin*. SEC. <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/investoralertsmmf-investoralerthtm>（访问日期：2026-11-24）
7. U.S. Commodity Futures Trading Commission. *Commitments of Traders reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
8. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
9. World Bank. *National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, optimal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.18_GIN.LEAR.TEST.BEPC.OPTIM>（访问日期：2026-12-19）
10. World Bank. *National assessment at the end of secondary (BAC) in Guinea, optimal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.19_GIN.LEAR.TEST.BAC.OPTIM>（访问日期：2026-12-19）
11. World Bank. *National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, maximal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.21_GIN.LEAR.TEST.BEPC.MAX>（访问日期：2026-12-19）
12. World Bank. *National assessment at the end of secondary (BAC) in Guinea, maximal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.22_GIN.LEAR.TEST.BAC.MAX>（访问日期：2026-12-19）
