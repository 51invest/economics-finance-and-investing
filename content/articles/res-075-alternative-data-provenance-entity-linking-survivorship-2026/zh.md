---
lang: zh-CN
title: "另类数据的来源、实体匹配与幸存者偏差"
slug: alternative-data-provenance-entity-linking-survivorship-2026
summary: "卫星图像、交易记录、招聘广告和网络文本可以补充传统数据，但从采集到回测之间充满选择与匹配问题。"
---

## 定义

卫星图像、交易记录、招聘广告和网络文本可以补充传统数据，但从采集到回测之间充满选择与匹配问题。本文沿着来源、覆盖、实体映射和存活样本四个环节，说明如何评估另类数据是否可用。

本文重点考察「另类数据」「实体匹配」与「幸存者偏差」展开之间的相互牵动。数据来源决定了采样机制：传感器覆盖范围、平台用户结构、企业自愿披露和网页抓取频率都可能让样本不代表目标总体；先问谁被记录、谁被遗漏。 [1][2]

## 直觉

另类数据诸如刷卡交易、卫星图片、招聘广告，覆盖面看起来比传统统计更及时，但它不是全样本。某些人群不用卡、某些地区云层遮挡卫星、被裁掉的职位只出现在部分平台，都会造成采样偏差；把公司名称或门店对应错，也会把甲的经营算到乙头上。用另类数据前，先问覆盖谁、漏掉谁、怎么匹配。

## 正式表达

把本文关系写成条件函数可记为：存活样本 = F（数据来源，覆盖与采样，实体匹配；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 覆盖偏差/基准/全量匹配/幸存偏差（62/76/96/50 另类数据可用性指数点）只用于演示这一关系，不是实测数据。

## 适用条件

另类数据的供应商常以商业机密为由不披露采集细节，外部研究者只能通过覆盖率、与官方数据交叉验证和样本稳定性间接评估质量。

实体匹配把非结构化记录映射到公司、门店或地点，名称变体、并购更名和地理编码误差会产生假匹配与漏匹配；匹配质量会直接改变因子暴露和收益估计。 [2][3]

## 例子与计算

另类数据从采集到回测要经过来源、覆盖、实体映射和存活样本四道关口。若只抓取仍在运营公司网页、平台用户不代表目标人群，可用性指数为 62；基准为 76；当样本覆盖与目标总体匹配、实体映射可审计、退市与倒闭企业也保留时达到 96；若只保留存活企业，指数降到 50。缺失的样本往往不是随机的。

| 情景 | 数值（另类数据可用性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 覆盖偏差 | 62 | -14 | -18.4% |
| 基准 | 76 | 0 | 0.0% |
| 全量匹配 | 96 | +20 | 26.3% |
| 幸存偏差 | 50 | -26 | -34.2% |

以基准（76 另类数据可用性指数点）为参照，全量匹配为 96，差值为 96 − 76 = +20（另类数据可用性指数点），相对变化为 (+20 ÷ 76) × 100% = 26.3%；幸存偏差为 50，相对基准差值为 50 − 76 = -26（另类数据可用性指数点），相对变化为 (-26 ÷ 76) × 100% = -34.2%。评估另类数据要先问谁被记录、谁被遗漏、实体如何映射到证券代码；覆盖偏差和幸存者偏差无法靠扩大样本量补救，应在研究设计阶段处理。

《另类数据的来源、实体匹配与幸存者偏差》表中的数值和百分比是在另类数据可用性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把数据市场规模大或更新频率高当作数据质量高，或只保留能被匹配上的样本却忽略系统性遗漏。

历史面板若只包含当前仍存在的公司或仍运营的门店，就产生幸存者偏差；必须恢复退市、关店和失败样本，或用明确的存活调整方法并报告覆盖缺口。 [4][5]

## 关联

- 先修：RES-001（数据单位与统计口径）；关联阅读：RES-027（另类数据与复杂系统）、RES-033（另类数据与复杂系统：信号、噪声与网络）。

## 图解

下面三幅图依次给出《另类数据的来源、实体匹配与幸存者偏差》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组另类数据可用性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="res-075-zh-1-title res-075-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-075-zh-1-title">另类数据的来源、实体匹配与幸存者偏差 图 1</title>
    <desc id="res-075-zh-1-desc">图 1 展示《另类数据的来源、实体匹配与幸存者偏差》的机制链：数据来源、覆盖与采样、实体匹配、存活样本；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">数据来源</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">覆盖与采样</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">实体匹配</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">存活样本</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">数据来源 → 覆盖与采样 → 实体匹配 → 存活样本</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「数据来源」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-075-zh-2-title res-075-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-075-zh-2-title">另类数据的来源、实体匹配与幸存者偏差 图 2</title>
    <desc id="res-075-zh-2-desc">图 2 为《另类数据的来源、实体匹配与幸存者偏差》教学算例的情景对照：覆盖偏差 62、基准 76、全量匹配 96、幸存偏差 50，单位 另类数据可用性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">覆盖偏差</text>
    <rect x="180" y="68" width="110" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="296" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="135" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="321" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">76</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">全量匹配</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">幸存偏差</text>
    <rect x="180" y="200" width="89" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="275" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">50</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（62 / 76 / 96 / 50）。单位：另类数据可用性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-075-zh-3-title res-075-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-075-zh-3-title">另类数据的来源、实体匹配与幸存者偏差 图 3</title>
    <desc id="res-075-zh-3-desc">图 3 复核《另类数据的来源、实体匹配与幸存者偏差》教学算例的四个情景数值：覆盖偏差 62、基准 76、全量匹配 96、幸存偏差 50，基准 76，单位 另类数据可用性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="149" width="56" height="71" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="142" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">覆盖偏差</text>
    <rect x="145" y="112" width="56" height="108" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="105" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">76</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">全量匹配</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">50</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">幸存偏差</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 76；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 76）。单位：另类数据可用性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「数据来源」到「存活样本」的关系写成条件链。若只看到「数据来源」改善就断言「存活样本」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「覆盖偏差」与「全量匹配」两种情景：覆盖与采样和实体匹配分别如何变化，进而把存活样本推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（全量匹配）。** 本文算例给出覆盖偏差 62、基准 76、全量匹配 96、幸存偏差 50（单位：另类数据可用性指数点）。计算全量匹配相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（幸存偏差）。** 计算幸存偏差 50 与覆盖偏差 62 的差值和倍数（倍数保留两位小数），再计算幸存偏差相对基准 76 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是Office for National Statistics (UK)的《Seasonal adjustment》。它能为本文关于「数据来源」或「覆盖与采样」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 62、76、96、50（覆盖偏差、基准、全量匹配、幸存偏差；单位：另类数据可用性指数点）。这些数字属于什么证据类型？如果一份报告写“幸存偏差情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“评估另类数据要先问谁被记录、谁被遗漏、实体如何映射到证券代码；覆盖偏差和幸存者偏差无法靠扩大样本量补救，应在研究设计阶段处理。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 RES-027《另类数据与复杂系统》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「覆盖与采样→实体匹配」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「存活样本」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“评估另类数据要先问谁被记录、谁被遗漏、实体如何映射到证券代码；覆盖偏差和幸存者偏差无法靠扩大样本量补救，应在研究设计阶段处理。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景幸存偏差（50 另类数据可用性指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「数据来源」→「覆盖与采样」→「实体匹配」→「存活样本」；若「覆盖与采样」或「实体匹配」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「覆盖偏差」情景下，覆盖与采样与实体匹配的组合使存活样本为 62（另类数据可用性指数点）；在「全量匹配」情景下二者改善，存活样本升至 96。若覆盖与采样被外部制度或价格因素抵消，或实体匹配无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 96 − 76 = +20（另类数据可用性指数点）；相对变化 (+20 ÷ 76) × 100% = 26.3%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 50 − 62 = -12（另类数据可用性指数点）；倍数 50 ÷ 62 ≈ 0.81；相对基准 (50 − 76) ÷ 76 × 100% = -34.2%。四个情景中最低的是幸存偏差（50），最高的是全量匹配（96）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「数据来源」「覆盖与采样」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「实体匹配」到「存活样本」的因果链，教学算例 76 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 76 与偏离，不是官方统计或预测。应改为“按另类数据可用性指数点口径构造的教学情景：幸存偏差取 50”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（存活样本）；②单位（另类数据可用性指数点）与基准情景（基准，基准值 76）；③四个情景标签及取值（覆盖偏差、基准、全量匹配、幸存偏差）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「数据来源」之外的外部冲击同时改变了「覆盖与采样」与「存活样本」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「实体匹配」的度量失真。可检验含义：控制外部冲击或更换数据口径后，存活样本的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「覆盖与采样」和「实体匹配」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的另类数据可用性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「覆盖与采样」的运作方式是否相同；②「实体匹配」的约束、成本或制度条件是否可比；③另类数据可用性指数点等统计口径与基准（76）是否一致。条件假设示例：若上述三项条件成立，则“评估另类数据要先问谁被记录、谁被遗漏、实体如何映射到证券代码；覆盖偏差和幸存者偏差无法靠扩大样本量补救，应在研究设计阶段处理。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（另类数据可用性指数点）、基准（基准，基准值 76）与四个情景标签；③独立复算差值和百分比（如 96 − 76 = +20，26.3%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Seasonal adjustment（Office for National Statistics (UK)） | 核对「数据来源」与「覆盖与采样」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] The Office for National Statistics' Revisions Policy and Correction of Errors Policy（Office for National Statistics (UK)） | 核对「覆盖与采样」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X)（Statistics Canada） | 核对「实体匹配」到「存活样本」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Engineering Statistics Handbook（NIST） | 提供「存活样本」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction（International Monetary Fund） | 补充「数据来源」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《另类数据的来源、实体匹配与幸存者偏差》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-RES-027-01"></div>

## 来源

1. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-12-22）
2. Office for National Statistics. *The Office for National Statistics' Revisions Policy and Correction of Errors Policy*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/guidetostatisticalrevisions>（访问日期：2026-12-22）
3. Statistics Canada. *Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X)*. Statistics Canada. <https://www150.statcan.gc.ca/n1/pub/12-539-x/2009001/benchmarking-etalonnage-eng.htm>（访问日期：2026-12-22）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-12-22）
5. International Monetary Fund. *Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction*. International Monetary Fund. <https://dsbb.imf.org/sdds/introduction>（访问日期：2026-12-22）
