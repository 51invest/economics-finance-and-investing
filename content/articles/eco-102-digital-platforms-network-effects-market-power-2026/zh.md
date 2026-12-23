---
lang: zh-CN
title: "数字平台、网络效应与市场支配力"
slug: digital-platforms-network-effects-market-power-2026
summary: "平台同时连接多个用户群体，价值随参与者数量与匹配质量上升。"
---

## 定义

平台同时连接多个用户群体，价值随参与者数量与匹配质量上升。本文解释直接与间接网络效应、转换成本和数据规模经济如何影响市场结构，并讨论高份额为何既可能提高效率，也可能成为进入壁垒。

本文重点考察「数字平台」「网络效应」与「市场支配力」展开之间的相互牵动。双边或多边平台的需求相互依赖，单边涨价分析会忽略反馈；补贴一边用户、向另一边收费是把参与外部性内部化的常见结构。 [1][2]

## 直觉

平台越大，用户越多，往往也越好用，这就是网络效应；但当用户能把数据、关系和交易记录轻易带到别处时，新平台仍有机会进入。真正让支配力持久的是转换成本与数据壁垒：用户想走却走不了，商家也不敢离开。判断平台是否垄断，要看进入和迁移是否仍然可行。

## 正式表达

把本文关系写成条件函数可记为：市场支配力 = F（用户规模，网络效应，转换成本与数据；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 单边竞争/基准平台/可互操作/高锁定（62/80/100/58 有效竞争指数点）只用于演示这一关系，不是实测数据。

## 适用条件

网络效应强弱取决于匹配效率与用户异质性，并非所有数字市场都自然趋向垄断；不同法域对数据可携、隐私和竞争的定义也会改变结论。

规模经济、数据反馈和转换成本可能带来“赢家通吃”，但用户多归属、差异化定位、开放接口和低迁移成本会限制支配力；市场结构需要结合实际进入和退出证据判断。 [2][3]

## 例子与计算

假设一个双边平台在用户可轻易多归属、数据可迁移时有效竞争指数为 100；基准情形为 80；当一侧被长期合同锁定、转换成本很高时降到 58；只有少量低频交易且替代渠道较少时为 62。平台份额上升可能来自更高匹配效率，也可能是排他锁定；判断支配力要看竞争者能否复制用户规模、数据与信任。

| 情景 | 数值（有效竞争指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 单边竞争 | 62 | -18 | -22.5% |
| 基准平台 | 80 | 0 | 0.0% |
| 可互操作 | 100 | +20 | 25.0% |
| 高锁定 | 58 | -22 | -27.5% |

以基准平台（80 有效竞争指数点）为参照，可互操作为 100，差值为 100 − 80 = +20（有效竞争指数点），相对变化为 (+20 ÷ 80) × 100% = 25.0%；高锁定为 58，相对基准差值为 58 − 80 = -22（有效竞争指数点），相对变化为 (-22 ÷ 80) × 100% = -27.5%。网络效应与数据规模经济既可能提高效率，也可能形成进入壁垒；分析平台支配力要把市场界定、多归属与转换成本放在同一证据链中。

《数字平台、网络效应与市场支配力》表中的数值和百分比是在有效竞争指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

只要有网络效应就判定进入壁垒不可突破，或仅用传统单边利润加成判断平台定价是否合理。

平台治理涉及排序、抽成、数据访问和第三方依赖；规则透明度、申诉机制与互操作性影响商家和开发者的投资，监管理应关注可竞争性而不是固定一种商业模式。 [4][5]

## 关联

- 先修：ECO-001（经济学研究什么）；关联阅读：ECO-009（竞争与垄断）、ECO-036（市场集中度、进入壁垒与平台竞争）。

## 图解

下面三幅图依次给出《数字平台、网络效应与市场支配力》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组有效竞争指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="eco-102-zh-1-title eco-102-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-102-zh-1-title">数字平台、网络效应与市场支配力 图 1</title>
    <desc id="eco-102-zh-1-desc">图 1 展示《数字平台、网络效应与市场支配力》的机制链：用户规模、网络效应、转换成本与数据、市场支配力；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">用户规模</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">网络效应</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">转换成本与数据</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">市场支配力</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">用户规模 → 网络效应 → 转换成本与数据 → 市场支配力</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「用户规模」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-102-zh-2-title eco-102-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-102-zh-2-title">数字平台、网络效应与市场支配力 图 2</title>
    <desc id="eco-102-zh-2-desc">图 2 为《数字平台、网络效应与市场支配力》教学算例的情景对照：单边竞争 62、基准平台 80、可互操作 100、高锁定 58，单位 有效竞争指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">单边竞争</text>
    <rect x="180" y="68" width="105" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="291" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准平台</text>
    <rect x="180" y="112" width="136" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="322" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">80</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">可互操作</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">高锁定</text>
    <rect x="180" y="200" width="99" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="285" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">58</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（62 / 80 / 100 / 58）。单位：有效竞争指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-102-zh-3-title eco-102-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-102-zh-3-title">数字平台、网络效应与市场支配力 图 3</title>
    <desc id="eco-102-zh-3-desc">图 3 复核《数字平台、网络效应与市场支配力》教学算例的四个情景数值：单边竞争 62、基准平台 80、可互操作 100、高锁定 58，基准 80，单位 有效竞争指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="169" width="56" height="51" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="162" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">单边竞争</text>
    <rect x="145" y="117" width="56" height="103" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="110" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">80</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准平台</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">可互操作</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">58</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高锁定</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 80；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 80）。单位：有效竞争指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「用户规模」到「市场支配力」的关系写成条件链。若只看到「用户规模」改善就断言「市场支配力」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「单边竞争」与「可互操作」两种情景：网络效应和转换成本与数据分别如何变化，进而把市场支配力推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（可互操作）。** 本文算例给出单边竞争 62、基准平台 80、可互操作 100、高锁定 58（单位：有效竞争指数点）。计算可互操作相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（高锁定）。** 计算高锁定 58 与单边竞争 62 的差值和倍数（倍数保留两位小数），再计算高锁定相对基准 80 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是World Bank的《B-READY: Market Competition: Overall Score — World Bank Open Data indicator》。它能为本文关于「用户规模」或「网络效应」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 62、80、100、58（单边竞争、基准平台、可互操作、高锁定；单位：有效竞争指数点）。这些数字属于什么证据类型？如果一份报告写“高锁定情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“网络效应与数据规模经济既可能提高效率，也可能形成进入壁垒；分析平台支配力要把市场界定、多归属与转换成本放在同一证据链中。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 ECO-009《竞争与垄断》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「网络效应→转换成本与数据」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「市场支配力」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“网络效应与数据规模经济既可能提高效率，也可能形成进入壁垒；分析平台支配力要把市场界定、多归属与转换成本放在同一证据链中。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景高锁定（58 有效竞争指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「用户规模」→「网络效应」→「转换成本与数据」→「市场支配力」；若「网络效应」或「转换成本与数据」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「单边竞争」情景下，网络效应与转换成本与数据的组合使市场支配力为 62（有效竞争指数点）；在「可互操作」情景下二者改善，市场支配力升至 100。若网络效应被外部制度或价格因素抵消，或转换成本与数据无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 100 − 80 = +20（有效竞争指数点）；相对变化 (+20 ÷ 80) × 100% = 25.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 58 − 62 = -4（有效竞争指数点）；倍数 58 ÷ 62 ≈ 0.94；相对基准 (58 − 80) ÷ 80 × 100% = -27.5%。四个情景中最低的是高锁定（58），最高的是可互操作（100）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「用户规模」「网络效应」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「转换成本与数据」到「市场支配力」的因果链，教学算例 80 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 80 与偏离，不是官方统计或预测。应改为“按有效竞争指数点口径构造的教学情景：高锁定取 58”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（市场支配力）；②单位（有效竞争指数点）与基准情景（基准平台，基准值 80）；③四个情景标签及取值（单边竞争、基准平台、可互操作、高锁定）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「用户规模」之外的外部冲击同时改变了「网络效应」与「市场支配力」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「转换成本与数据」的度量失真。可检验含义：控制外部冲击或更换数据口径后，市场支配力的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「网络效应」和「转换成本与数据」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的有效竞争指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「网络效应」的运作方式是否相同；②「转换成本与数据」的约束、成本或制度条件是否可比；③有效竞争指数点等统计口径与基准（80）是否一致。条件假设示例：若上述三项条件成立，则“网络效应与数据规模经济既可能提高效率，也可能形成进入壁垒；分析平台支配力要把市场界定、多归属与转换成本放在同一证据链中。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（有效竞争指数点）、基准（基准平台，基准值 80）与四个情景标签；③独立复算差值和百分比（如 100 − 80 = +20，25.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] B-READY: Market Competition: Overall Score — World Bank Open Data indicator（World Bank） | 核对「用户规模」与「网络效应」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] OECD data（OECD） | 核对「网络效应」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Principles of Economics 3e（OpenStax, Rice University） | 核对「转换成本与数据」到「市场支配力」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] NBER Working Papers and History（NBER） | 提供「市场支配力」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Back to Basics: Economic Concepts Explained（IMF） | 补充「用户规模」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《数字平台、网络效应与市场支配力》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-ECO-004-01"></div>

## 来源

1. World Bank. *B-READY: Market Competition: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.MC.OS>（访问日期：2026-12-22）
2. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-12-22）
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e*. OpenStax, Rice University. <https://openstax.org/books/principles-economics-3e/pages/1-introduction>（访问日期：2026-12-22）
4. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/>（访问日期：2026-12-22）
5. International Monetary Fund. *Back to Basics: Economic Concepts Explained*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-12-22）
