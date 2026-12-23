---
lang: zh-CN
title: "产权保护、合同执行与投资激励"
slug: property-rights-contract-enforcement-investment-2026
summary: "产权与合同执行决定投资者能否把未来的收益视为可置信的回报。"
---

## 定义

产权与合同执行决定投资者能否把未来的收益视为可置信的回报。本文把排他性、可转让性与执行成本放在同一框架下，说明为什么同样规模的资本在不同制度环境里会要求不同的风险补偿，并把正式规则、非正式约束和执行能力分开讨论。

本文重点考察「产权保护」「合同执行」与「交易成本」展开之间的相互牵动。明确的排他性和可转让性让投资者可以把资产抵押、拆分和退出，从而降低项目被事后侵占或收益被重新分配的风险；如果登记、担保和法院执行薄弱，投资会转向短周期、低专用性的活动。 [1][2]

## 直觉

投资者真正关心的不是纸面上有没有法条，而是违约后能否查封抵押品、变现资产并顺利退出。执行慢、担保登记弱，会压低可回收现金流，同样的项目就要求更高的风险溢价；执行强则相反。因此评估产权保护，要把“规则写了什么”和“规则能否被执行”分开看。

## 正式表达

把本文关系写成条件函数可记为：风险溢价 = F（产权界定，合同执行，抵押与退出；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 弱执行/基准/强执行/高侵占（55/78/100/42 回收指数点）只用于演示这一关系，不是实测数据。

## 适用条件

制度效应受行业专用性、企业规模和外部融资依赖影响；对通用设备或短周期交易，声誉和重复交易可以部分替代正式司法，不能把全部差异归因于产权条文本身。

正式法律只是制度的一部分，信用记录、行业协会、交易惯例和声誉机制会补充甚至替代法院执行；这些替代机制在处理标准化交易时成本较低，但面对大额、长期和关系专用性投资时需要更强的司法与监管支持。 [3][4]

## 例子与计算

假设一项专用设备投资在合同完全执行时可回收 100 单位现金流，但法院执行、担保登记和资产变现能力变化会改变实际回收水平。表中把强执行到高侵占四种制度情形换算为回收指数：同样账面现金流，在高侵占情形只能收回 42，在强执行情形则可收回 100。若投资门槛设为 70，则基准以下的两种情形需要更高风险溢价，否则项目不会启动。

| 情景 | 数值（回收指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 弱执行 | 55 | -23 | -29.5% |
| 基准 | 78 | 0 | 0.0% |
| 强执行 | 100 | +22 | 28.2% |
| 高侵占 | 42 | -36 | -46.2% |

以基准（78 回收指数点）为参照，强执行为 100，差值为 100 − 78 = +22（回收指数点），相对变化为 (+22 ÷ 78) × 100% = 28.2%；高侵占为 42，相对基准差值为 42 − 78 = -36（回收指数点），相对变化为 (-36 ÷ 78) × 100% = -46.2%。产权保护通过可回收现金流影响项目净现值和必要回报率；比较不同制度环境前，应先统一现金流口径，再说明回收率、执行时滞与抵押品折价。

《产权保护、合同执行与投资激励》表中的数值和百分比是在回收指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把“有法律”等同于“可执行”，或把发达经济体的制度形式直接照搬到不同执法能力与信息基础的经济体，都会高估纸面改革的效果。

评估制度质量时不能只看法规条文数量，还要看登记时间、争议解决、可预期的规则变更和产权交易的登记基础设施，以及这些安排对不同规模企业的差别影响。 [5]

## 关联

- 先修：ECO-001（经济学研究什么）；关联阅读：ECO-031（法律组织与比较经济）、ECO-047（合约、专用资产与组织边界：交易成本的价格账）。

## 图解

下面三幅图依次给出《产权保护、合同执行与投资激励》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组回收指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="eco-094-zh-1-title eco-094-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-094-zh-1-title">产权保护、合同执行与投资激励 图 1</title>
    <desc id="eco-094-zh-1-desc">图 1 展示《产权保护、合同执行与投资激励》的机制链：产权界定、合同执行、抵押与退出、风险溢价；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">产权界定</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">合同执行</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">抵押与退出</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">风险溢价</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">产权界定 → 合同执行 → 抵押与退出 → 风险溢价</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「产权界定」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-094-zh-2-title eco-094-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-094-zh-2-title">产权保护、合同执行与投资激励 图 2</title>
    <desc id="eco-094-zh-2-desc">图 2 为《产权保护、合同执行与投资激励》教学算例的情景对照：弱执行 55、基准 78、强执行 100、高侵占 42，单位 回收指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">弱执行</text>
    <rect x="180" y="68" width="94" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="280" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">55</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="133" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="319" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">78</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">强执行</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">高侵占</text>
    <rect x="180" y="200" width="71" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="257" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">42</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（55 / 78 / 100 / 42）。单位：回收指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-094-zh-3-title eco-094-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-094-zh-3-title">产权保护、合同执行与投资激励 图 3</title>
    <desc id="eco-094-zh-3-desc">图 3 复核《产权保护、合同执行与投资激励》教学算例的四个情景数值：弱执行 55、基准 78、强执行 100、高侵占 42，基准 78，单位 回收指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="153" width="56" height="67" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="146" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">55</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">弱执行</text>
    <rect x="145" y="106" width="56" height="114" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="99" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">78</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">强执行</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">42</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高侵占</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 78；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 78）。单位：回收指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「产权界定」到「风险溢价」的关系写成条件链。若只看到「产权界定」改善就断言「风险溢价」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「弱执行」与「强执行」两种情景：合同执行和抵押与退出分别如何变化，进而把风险溢价推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（强执行）。** 本文算例给出弱执行 55、基准 78、强执行 100、高侵占 42（单位：回收指数点）。计算强执行相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（高侵占）。** 计算高侵占 42 与弱执行 55 的差值和倍数（倍数保留两位小数），再计算高侵占相对基准 78 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是World Bank的《B-READY: Market Competition: Overall Score — World Bank Open Data indicator》。它能为本文关于「产权界定」或「合同执行」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 55、78、100、42（弱执行、基准、强执行、高侵占；单位：回收指数点）。这些数字属于什么证据类型？如果一份报告写“高侵占情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“产权保护通过可回收现金流影响项目净现值和必要回报率；比较不同制度环境前，应先统一现金流口径，再说明回收率、执行时滞与抵押品折价。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 ECO-031《法律组织与比较经济》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「合同执行→抵押与退出」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「风险溢价」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“产权保护通过可回收现金流影响项目净现值和必要回报率；比较不同制度环境前，应先统一现金流口径，再说明回收率、执行时滞与抵押品折价。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景高侵占（42 回收指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「产权界定」→「合同执行」→「抵押与退出」→「风险溢价」；若「合同执行」或「抵押与退出」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「弱执行」情景下，合同执行与抵押与退出的组合使风险溢价为 55（回收指数点）；在「强执行」情景下二者改善，风险溢价升至 100。若合同执行被外部制度或价格因素抵消，或抵押与退出无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 100 − 78 = +22（回收指数点）；相对变化 (+22 ÷ 78) × 100% = 28.2%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 42 − 55 = -13（回收指数点）；倍数 42 ÷ 55 ≈ 0.76；相对基准 (42 − 78) ÷ 78 × 100% = -46.2%。四个情景中最低的是高侵占（42），最高的是强执行（100）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「产权界定」「合同执行」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「抵押与退出」到「风险溢价」的因果链，教学算例 78 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 78 与偏离，不是官方统计或预测。应改为“按回收指数点口径构造的教学情景：高侵占取 42”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（风险溢价）；②单位（回收指数点）与基准情景（基准，基准值 78）；③四个情景标签及取值（弱执行、基准、强执行、高侵占）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「产权界定」之外的外部冲击同时改变了「合同执行」与「风险溢价」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「抵押与退出」的度量失真。可检验含义：控制外部冲击或更换数据口径后，风险溢价的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「合同执行」和「抵押与退出」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的回收指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「合同执行」的运作方式是否相同；②「抵押与退出」的约束、成本或制度条件是否可比；③回收指数点等统计口径与基准（78）是否一致。条件假设示例：若上述三项条件成立，则“产权保护通过可回收现金流影响项目净现值和必要回报率；比较不同制度环境前，应先统一现金流口径，再说明回收率、执行时滞与抵押品折价。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（回收指数点）、基准（基准，基准值 78）与四个情景标签；③独立复算差值和百分比（如 100 − 78 = +22，28.2%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] B-READY: Market Competition: Overall Score — World Bank Open Data indicator（World Bank） | 核对「产权界定」与「合同执行」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] B-READY: Market Competition Pillar 1: Quality of Regulations that Promote Market Competition — World Bank Open Data indicator（World Bank） | 核对「合同执行」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Principles of Economics 3e（OpenStax, Rice University） | 核对「抵押与退出」到「风险溢价」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Back to Basics: Economic Concepts Explained（IMF） | 提供「风险溢价」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] NBER Working Papers and History（NBER） | 补充「产权界定」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《产权保护、合同执行与投资激励》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-ECO-002-02"></div>

## 来源

1. World Bank. *B-READY: Market Competition: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.MC.OS>（访问日期：2026-12-22）
2. World Bank. *B-READY: Market Competition Pillar 1: Quality of Regulations that Promote Market Competition — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.MC.P1>（访问日期：2026-12-22）
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e*. OpenStax, Rice University. <https://openstax.org/books/principles-economics-3e/pages/1-introduction>（访问日期：2026-12-22）
4. International Monetary Fund. *Back to Basics: Economic Concepts Explained*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-12-22）
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/>（访问日期：2026-12-22）
