---
lang: zh-CN
title: "资本监管、风险加权资产与损失吸收能力"
slug: capital-regulation-risk-weighted-assets-tlac-2026
summary: "银行资本监管不是简单规定贷款上限，而是以风险权重计量资产风险并约束杠杆。"
---

## 定义

银行资本监管不是简单规定贷款上限，而是以风险权重计量资产风险并约束杠杆。本文解释普通股、其他一级资本和二级资本的区别，以及风险权重模型、资本缓冲和自救债务如何影响银行行为。

本文重点考察「资本充足率」「风险加权资产」与「总损失吸收能力」展开之间的相互牵动。资本充足率分子按损失吸收能力分级，普通股是最高质量资本，其他一级资本和二级资本具有不同触发与吸损条款；分母按信用、市场和操作风险加权，再辅以杠杆率约束。 [1][2]

## 直觉

银行放贷款要占用资本，而不同资产的风险权重不同，所以监管资本约束会反过来影响信贷。若内部模型低估了风险权重，账面资本充足率看似漂亮，真实损失吸收能力却不足；一旦坏账暴露，银行要么紧急补充资本，要么被迫收缩贷款。资本缓冲的核心是能吸收真实损失，而不是满足纸面比率。

## 正式表达

把本文关系写成条件函数可记为：信贷行为 = F（风险加权资产，资本缓冲，损失吸收；其他条件）。比较静态取决于各环节的边际变化；下文「例子与计算」中的 低风险权重/基准/高损失吸收/模型低估风险（80/72/100/55 资本韧性指数点）只用于演示这一关系，不是实测数据。

## 适用条件

各国实施时点、资本定义和系统重要性附加要求不同；风险权重依赖资产分类与抵押品，跨境银行还受东道国与母国规则叠加影响。

内部评级模型可能低估风险权重，监管要求输出下限、压力测试和披露以限制模型套利；风险权重下降会释放资本并影响信贷配置，因此模型治理和审计比公式本身更关键。 [2][3]

## 例子与计算

假设一家银行普通股、资本缓冲与自救债务共同吸收损失。低风险权重资产组合的资本韧性指数为 80，基准为 72；当风险权重反映真实下行损失、资本缓冲与总损失吸收能力充足时升至 100；若内部模型低估风险权重，指数降到 55。资本充足率的分母并非自然事实，而是模型、抵押品和风险缓释后的计量结果。

| 情景 | 数值（资本韧性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 低风险权重 | 80 | +8 | 11.1% |
| 基准 | 72 | 0 | 0.0% |
| 高损失吸收 | 100 | +28 | 38.9% |
| 模型低估风险 | 55 | -17 | -23.6% |

以基准（72 资本韧性指数点）为参照，高损失吸收为 100，差值为 100 − 72 = +28（资本韧性指数点），相对变化为 (+28 ÷ 72) × 100% = 38.9%；模型低估风险为 55，相对基准差值为 55 − 72 = -17（资本韧性指数点），相对变化为 (-17 ÷ 72) × 100% = -23.6%。评估银行资本不能只看充足率数字，还要看资本质量、风险权重模型、缓冲可用性与自救债务触发条款；监管套利常发生在分母而非分子。

《资本监管、风险加权资产与损失吸收能力》表中的数值和百分比是在资本韧性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

把资本充足率达标当作没有风险，或把风险权重变化只当成技术调整而忽略其信贷后果。

资本缓冲与总损失吸收能力用于在压力情景下有序吸损，避免纳税人承担全部成本；但监管资本与市场风险溢价不是同一概念，资本增加也可能带来信贷收缩或业务转移。 [4][5]

## 关联

- 先修：FIN-001（货币的职能）；关联阅读：FIN-031（监管法律与伦理）、FIN-039（披露、适当性与利益冲突：监管的三本账）。

## 图解

下面三幅图依次给出《资本监管、风险加权资产与损失吸收能力》的机制链、教学算例情景对照与数值复核；图 2、图 3 使用同一组资本韧性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="fin-087-zh-1-title fin-087-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-087-zh-1-title">资本监管、风险加权资产与损失吸收能力 图 1</title>
    <desc id="fin-087-zh-1-desc">图 1 展示《资本监管、风险加权资产与损失吸收能力》的机制链：风险加权资产、资本缓冲、损失吸收、信贷行为；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">风险加权资产</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">资本缓冲</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">损失吸收</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">信贷行为</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">风险加权资产 → 资本缓冲 → 损失吸收 → 信贷行为</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「风险加权资产」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-087-zh-2-title fin-087-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-087-zh-2-title">资本监管、风险加权资产与损失吸收能力 图 2</title>
    <desc id="fin-087-zh-2-desc">图 2 为《资本监管、风险加权资产与损失吸收能力》教学算例的情景对照：低风险权重 80、基准 72、高损失吸收 100、模型低估风险 55，单位 资本韧性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">低风险权重</text>
    <rect x="180" y="68" width="136" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="322" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">80</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准</text>
    <rect x="180" y="112" width="122" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="308" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">72</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">高损失吸收</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">模型低估风险</text>
    <rect x="180" y="200" width="94" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="280" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">55</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（80 / 72 / 100 / 55）。单位：资本韧性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-087-zh-3-title fin-087-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-087-zh-3-title">资本监管、风险加权资产与损失吸收能力 图 3</title>
    <desc id="fin-087-zh-3-desc">图 3 复核《资本监管、风险加权资产与损失吸收能力》教学算例的四个情景数值：低风险权重 80、基准 72、高损失吸收 100、模型低估风险 55，基准 72，单位 资本韧性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="113" width="56" height="107" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="106" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">80</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">低风险权重</text>
    <rect x="145" y="135" width="56" height="85" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="128" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">72</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">高损失吸收</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">55</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">模型低估风</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">险</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 72；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 72）。单位：资本韧性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「风险加权资产」到「信贷行为」的关系写成条件链。若只看到「风险加权资产」改善就断言「信贷行为」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「低风险权重」与「高损失吸收」两种情景：资本缓冲和损失吸收分别如何变化，进而把信贷行为推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（高损失吸收）。** 本文算例给出低风险权重 80、基准 72、高损失吸收 100、模型低估风险 55（单位：资本韧性指数点）。计算高损失吸收相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（模型低估风险）。** 计算模型低估风险 55 与低风险权重 80 的差值和倍数（倍数保留两位小数），再计算模型低估风险相对基准 72 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是Bank for International Settlements的《Basel III: international regulatory framework for banks》。它能为本文关于「风险加权资产」或「资本缓冲」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 80、72、100、55（低风险权重、基准、高损失吸收、模型低估风险；单位：资本韧性指数点）。这些数字属于什么证据类型？如果一份报告写“模型低估风险情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“评估银行资本不能只看充足率数字，还要看资本质量、风险权重模型、缓冲可用性与自救债务触发条款；监管套利常发生在分母而非分子。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 FIN-031《监管法律与伦理》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「资本缓冲→损失吸收」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「信贷行为」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“评估银行资本不能只看充足率数字，还要看资本质量、风险权重模型、缓冲可用性与自救债务触发条款；监管套利常发生在分母而非分子。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景模型低估风险（55 资本韧性指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「风险加权资产」→「资本缓冲」→「损失吸收」→「信贷行为」；若「资本缓冲」或「损失吸收」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「低风险权重」情景下，资本缓冲与损失吸收的组合使信贷行为为 80（资本韧性指数点）；在「高损失吸收」情景下二者改善，信贷行为升至 100。若资本缓冲被外部制度或价格因素抵消，或损失吸收无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 100 − 72 = +28（资本韧性指数点）；相对变化 (+28 ÷ 72) × 100% = 38.9%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 55 − 80 = -25（资本韧性指数点）；倍数 55 ÷ 80 ≈ 0.69；相对基准 (55 − 72) ÷ 72 × 100% = -23.6%。四个情景中最低的是模型低估风险（55），最高的是高损失吸收（100）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「风险加权资产」「资本缓冲」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「损失吸收」到「信贷行为」的因果链，教学算例 72 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 72 与偏离，不是官方统计或预测。应改为“按资本韧性指数点口径构造的教学情景：模型低估风险取 55”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（信贷行为）；②单位（资本韧性指数点）与基准情景（基准，基准值 72）；③四个情景标签及取值（低风险权重、基准、高损失吸收、模型低估风险）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「风险加权资产」之外的外部冲击同时改变了「资本缓冲」与「信贷行为」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「损失吸收」的度量失真。可检验含义：控制外部冲击或更换数据口径后，信贷行为的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「资本缓冲」和「损失吸收」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的资本韧性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「资本缓冲」的运作方式是否相同；②「损失吸收」的约束、成本或制度条件是否可比；③资本韧性指数点等统计口径与基准（72）是否一致。条件假设示例：若上述三项条件成立，则“评估银行资本不能只看充足率数字，还要看资本质量、风险权重模型、缓冲可用性与自救债务触发条款；监管套利常发生在分母而非分子。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（资本韧性指数点）、基准（基准，基准值 72）与四个情景标签；③独立复算差值和百分比（如 100 − 72 = +28，38.9%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Basel III: international regulatory framework for banks（Bank for International Settlements） | 核对「风险加权资产」与「资本缓冲」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Basel Framework: Definition of capital (CAP10)（BIS） | 核对「资本缓冲」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Bank capital to assets ratio (%) — World Development Indicators（World Bank） | 核对「损失吸收」到「信贷行为」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] 2026 Stress Test Scenarios（Board of Governors of the Federal Reserve System） | 提供「信贷行为」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] BIS statistics（BIS） | 补充「风险加权资产」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《资本监管、风险加权资产与损失吸收能力》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-FIN-025-02"></div>

## 来源

1. Basel Committee on Banking Supervision, Bank for International Settlements. *Basel III: international regulatory framework for banks*. Bank for International Settlements. <https://www.bis.org/bcbs/basel3.htm>（访问日期：2026-12-22）
2. Bank for International Settlements. *Basel Framework: Definition of capital (CAP10)*. BIS. <https://www.bis.org/committees/bcbs/basel-framework/81570/chapter-no-footnotes.pdf>（访问日期：2026-12-22）
3. World Bank. *Bank capital to assets ratio (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FB.BNK.CAPA.ZS>（访问日期：2026-12-22）
4. Board of Governors of the Federal Reserve System. *2026 Stress Test Scenarios*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm>（访问日期：2026-12-22）
5. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-12-22）
