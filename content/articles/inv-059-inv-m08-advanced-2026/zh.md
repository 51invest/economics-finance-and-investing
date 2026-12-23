---
lang: zh-CN
title: 量化与因子：“价值成长质量红利”与“动量”的进阶专题
slug: inv-m08-advanced-2026
summary: "梳理价值、成长、质量、红利与动量等因子的经济来源、构造步骤和失效条件，说明标准化、正交化与多重检验如何影响因子可信度。"
---

## 定义

因子是可解释一组股票收益差异的特征或风险暴露。价值因子比较价格与基本面，成长因子看收入利润增长，质量因子看盈利稳定性与资本回报，红利因子看现金分红，动量因子看过去相对强弱。构造时需定义股票池、排序指标、分组或回归权重，并进行行业市值中性化。 [1][2]

## 直觉

因子赚钱有两种解释：一是市场对某些风险要求补偿，例如价值股承受困境风险；二是行为偏差或结构性约束让价格偏离，例如投资者追涨杀跌形成动量。两者都可能失效：价值可能长期跑输，动量在急反转中会崩盘。因子研究要先问经济逻辑，再看统计显著性。 [2][3]

## 正式表达

把本文机制写成条件链：因子定义与经济逻辑 → 指标排序与标准化 → 组合构造与中性化 → 因子溢价与失效检验。在「拥挤与回撤」「基准多因子」「预注册与样本外」「因子共线性」四种教学情景中，因子溢价与失效检验分别取 64 / 100 / 114 / 50（因子组合可信度指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

因子模型适用于横截面股票数量足够、交易成本可控、风格暴露可测的市场。若市场结构变化、交易拥挤、卖空受限或样本期太短，历史因子溢价会衰减甚至反转；小盘股和新兴市场的容量、税费和涨跌停限制也必须考虑。 [3][4]

## 例子与计算

假设按市净率最低 20% 构建价值组合，月度再平衡，2010—2024 年回测年化超额 4%。若剔除微盘股、加入 0.3% 交易成本和行业中性化，超额降至 1.5%；若再用 200 个因子组合反复测试，未经多重检验校正的显著性会被高估。 [4][5]

| 情景 | 数值（因子组合可信度指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 拥挤与回撤 | 64 | -36 | -36.0% |
| 基准多因子 | 100 | 0 | 0.0% |
| 预注册与样本外 | 114 | +14 | 14.0% |
| 因子共线性 | 50 | -50 | -50.0% |

以基准多因子（100 因子组合可信度指数点）为参照，预注册与样本外为 114，差值为 114 − 100 = +14（因子组合可信度指数点），相对变化为 (+14 ÷ 100) × 100% = 14.0%；因子共线性为 50，相对基准差值为 50 − 100 = -50（因子组合可信度指数点），相对变化为 (-50 ÷ 100) × 100% = -50.0%。因子的可信度来自经济机制、稳健构造、样本外复现和成本后收益；标准化、正交化与多重检验不是技术细节，而是防止数据挖掘和风格集中的关键。

《量化与因子：“价值成长质量红利”与“动量”的进阶专题》表中的数值和百分比是在因子组合可信度指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把回测高夏普当作因子有效的充分证据，或把高度相关的因子当成多个独立机会。未经多重检验校正、未做样本外和交易成本测试的因子，很可能只是数据挖掘；同质因子叠加会放大单一风格风险。 [1][5]

## 关联

- 先修：INV-015（因子策略的经济解释）；关联阅读：INV-015（因子策略的经济解释）、INV-016（回测结果的投资解读）。

## 图解

下面四幅图依次给出《量化与因子：“价值成长质量红利”与“动量”的进阶专题》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组因子组合可信度指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="inv-059-zh-1-title inv-059-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-059-zh-1-title">量化与因子：“价值成长质量红利”与“动量”的进阶专题 图 1</title>
    <desc id="inv-059-zh-1-desc">图 1 展示《量化与因子：“价值成长质量红利”与“动量”的进阶专题》的机制链：因子定义与经济逻辑、指标排序与标准化、组合构造与中性化、因子溢价与失效检验；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">因子定义与经济</text>
    <text x="58" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">逻辑</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">指标排序与标准</text>
    <text x="170" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">化</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">组合构造与中性</text>
    <text x="282" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">化</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">因子溢价与失效</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">检验</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">因子定义与经济 → 指标排序与标准 → 组合构造与中性 → 因子溢价与失效</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「因子定义与经济逻辑」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-059-zh-2-title inv-059-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-059-zh-2-title">量化与因子：“价值成长质量红利”与“动量”的进阶专题 图 2</title>
    <desc id="inv-059-zh-2-desc">图 2 为《量化与因子：“价值成长质量红利”与“动量”的进阶专题》教学算例的情景对照：拥挤与回撤 64、基准多因子 100、预注册与样本外 114、因子共线性 50，单位 因子组合可信度指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">拥挤与回撤</text>
    <rect x="180" y="68" width="95" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="281" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准多因子</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">预注册与样本外</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">因子共线性</text>
    <rect x="180" y="200" width="75" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="261" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">50</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（64 / 100 / 114 / 50）。单位：因子组合可信度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-059-zh-3-title inv-059-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-059-zh-3-title">量化与因子：“价值成长质量红利”与“动量”的进阶专题 图 3</title>
    <desc id="inv-059-zh-3-desc">图 3 复核《量化与因子：“价值成长质量红利”与“动量”的进阶专题》教学算例的四个情景数值：拥挤与回撤 64、基准多因子 100、预注册与样本外 114、因子共线性 50，基准 100，单位 因子组合可信度指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="154" width="56" height="66" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="147" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">拥挤与回撤</text>
    <rect x="145" y="86" width="56" height="134" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="79" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准多因子</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">预注册与样</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">本外</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">50</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">因子共线性</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：因子组合可信度指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-059-zh-4-title inv-059-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-059-zh-4-title">量化与因子：“价值成长质量红利”与“动量”的进阶专题 图 4</title>
    <desc id="inv-059-zh-4-desc">图 4 以两栏列出《量化与因子：“价值成长质量红利”与“动量”的进阶专题》的适用条件与失效边界：左栏为「因子定义与经济逻辑」「指标排序与标准化」「组合构造与中性化」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「因子定义与经济逻辑」口径一致、可观</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「指标排序与标准化」到「组合构造与中</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">性化」的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③因子的可信度来自经济过程、稳健构造、</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">样本外复现和成本后收益</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「因子溢价与失效检验」的度量口径或样</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「指标排序与标准化」被外部冲击替代，</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">观察不到「组合构造与中性化」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「因子定义与经济逻辑」→「因子溢价与失效检验」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「因子定义与经济逻辑」到「因子溢价与失效检验」的关系写成条件链。若只看到「因子定义与经济逻辑」改善就断言「因子溢价与失效检验」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「拥挤与回撤」与「预注册与样本外」两种情景：指标排序与标准化和组合构造与中性化分别如何变化，进而把因子溢价与失效检验推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（预注册与样本外）。** 本文算例给出拥挤与回撤 64、基准多因子 100、预注册与样本外 114、因子共线性 50（单位：因子组合可信度指数点）。计算预注册与样本外相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（因子共线性）。** 计算因子共线性 50 与拥挤与回撤 64 的差值和倍数（倍数保留两位小数），再计算因子共线性相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是Dartmouth College, Tuck School of Business的《Description of Fama/French 5 Factors (2x3)》。它能为本文关于「因子定义与经济逻辑」或「指标排序与标准化」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 64、100、114、50（拥挤与回撤、基准多因子、预注册与样本外、因子共线性；单位：因子组合可信度指数点）。这些数字属于什么证据类型？如果一份报告写“因子共线性情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“因子的可信度来自经济机制、稳健构造、样本外复现和成本后收益；标准化、正交化与多重检验不是技术细节，而是防止数据挖掘和风格集中的关键。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 INV-015《因子策略的经济解释》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「指标排序与标准化→组合构造与中性化」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「因子溢价与失效检验」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“因子的可信度来自经济机制、稳健构造、样本外复现和成本后收益；标准化、正交化与多重检验不是技术细节，而是防止数据挖掘和风格集中的关键。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景因子共线性（50 因子组合可信度指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把拥挤与回撤、基准多因子、预注册与样本外、因子共线性标为 64 / 100 / 114 / 50（因子组合可信度指数点）。如果一篇报告只引用预注册与样本外（114）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「因子溢价与失效检验」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「因子定义与经济逻辑→指标排序与标准化→组合构造与中性化→因子溢价与失效检验」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「因子定义与经济逻辑」→「指标排序与标准化」→「组合构造与中性化」→「因子溢价与失效检验」；若「指标排序与标准化」或「组合构造与中性化」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「拥挤与回撤」情景下，指标排序与标准化与组合构造与中性化的组合使因子溢价与失效检验为 64（因子组合可信度指数点）；在「预注册与样本外」情景下二者改善，因子溢价与失效检验升至 114。若指标排序与标准化被外部制度或价格因素抵消，或组合构造与中性化无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 114 − 100 = +14（因子组合可信度指数点）；相对变化 (+14 ÷ 100) × 100% = 14.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 50 − 64 = -14（因子组合可信度指数点）；倍数 50 ÷ 64 ≈ 0.78；相对基准 (50 − 100) ÷ 100 × 100% = -50.0%。四个情景中最低的是因子共线性（50），最高的是预注册与样本外（114）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「因子定义与经济逻辑」「指标排序与标准化」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「组合构造与中性化」到「因子溢价与失效检验」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按因子组合可信度指数点口径构造的教学情景：因子共线性取 50”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（因子溢价与失效检验）；②单位（因子组合可信度指数点）与基准情景（基准多因子，基准值 100）；③四个情景标签及取值（拥挤与回撤、基准多因子、预注册与样本外、因子共线性）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「因子定义与经济逻辑」之外的外部冲击同时改变了「指标排序与标准化」与「因子溢价与失效检验」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「组合构造与中性化」的度量失真。可检验含义：控制外部冲击或更换数据口径后，因子溢价与失效检验的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「指标排序与标准化」和「组合构造与中性化」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的因子组合可信度指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「指标排序与标准化」的运作方式是否相同；②「组合构造与中性化」的约束、成本或制度条件是否可比；③因子组合可信度指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“因子的可信度来自经济机制、稳健构造、样本外复现和成本后收益；标准化、正交化与多重检验不是技术细节，而是防止数据挖掘和风格集中的关键。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（因子组合可信度指数点）、基准（基准多因子，基准值 100）与四个情景标签；③独立复算差值和百分比（如 114 − 100 = +14，14.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准多因子（100）及其他情景拥挤与回撤、因子共线性。准确表述：在因子组合可信度指数点口径的教学假设下，预注册与样本外取 114，用于演示「指标排序与标准化→组合构造与中性化」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量组合构造与中性化与因子溢价与失效检验，可排除只凭「因子定义与经济逻辑」变化就推断结果的误读；第二类是对照或反事实证据：找到「指标排序与标准化」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准多因子」为基准情景，观察①「因子定义与经济逻辑」的变化指标；②「指标排序与标准化」与「组合构造与中性化」的中间指标；③「因子溢价与失效检验」的结果指标（用因子组合可信度指数点或同口径度量）。边界：因子的可信度来自经济机制、稳健构造、样本外复现和成本后收益；标准化、正交化与多重检验不是技术细节，而是防止数据挖掘和风格集中的关键。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Description of Fama/French 5 Factors (2x3)（Dartmouth College, Tuck School of Business） | 核对「因子定义与经济逻辑」与「指标排序与标准化」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Detail for Monthly Momentum Factor (Mom)（Dartmouth College, Tuck School of Business） | 核对「指标排序与标准化」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] A five-factor asset pricing model (Journal of Financial Economics 116(1), 1-22; abstract)（Elsevier; abstract hosted by RePEc IDEAS） | 核对「组合构造与中性化」到「因子溢价与失效检验」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Investor.gov（SEC） | 提供「因子溢价与失效检验」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Refresher readings（CFA Institute） | 补充「因子定义与经济逻辑」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] FINRA investor education（FINRA） | 核对「因子定义与经济逻辑」与「指标排序与标准化」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] The Probability of Backtest Overfitting（Journal of Computational Finance; author manuscript hosted by David H. Bailey） | 核对「指标排序与标准化」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality（Journal of Portfolio Management; author manuscript hosted by David H. Bailey） | 核对「组合构造与中性化」到「因子溢价与失效检验」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] Exports of goods and services (constant 2015 US$) — World Development Indicators（World Bank） | 提供「因子溢价与失效检验」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] International aid disbursed to total education, JICA to Malawi (USD million) — World Bank Open Data indicator（World Bank） | 补充「因子定义与经济逻辑」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] International aid disbursed to total education, WFP to Niger (USD million) — World Bank Open Data indicator（World Bank） | 核对「因子定义与经济逻辑」与「指标排序与标准化」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] International aid disbursed to total education, USAID to Senegal (USD million) — World Bank Open Data indicator（World Bank） | 核对「指标排序与标准化」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [13] International aid disbursed to total education, UNICEF to Sierra Leone (USD million) — World Bank Open Data indicator（World Bank） | 核对「组合构造与中性化」到「因子溢价与失效检验」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |

《量化与因子：“价值成长质量红利”与“动量”的进阶专题》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-INV-015-01"></div>

## 来源

1. Kenneth R. French. *Description of Fama/French 5 Factors (2x3)*. Dartmouth College, Tuck School of Business. <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html>（访问日期：2026-11-03）
2. Kenneth R. French. *Detail for Monthly Momentum Factor (Mom)*. Dartmouth College, Tuck School of Business. <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/det_mom_factor.html>（访问日期：2026-11-03）
3. Eugene F. Fama; Kenneth R. French. *A five-factor asset pricing model (Journal of Financial Economics 116(1), 1-22; abstract)*. Elsevier; abstract hosted by RePEc IDEAS. <https://ideas.repec.org/a/eee/jfinec/v116y2015i1p1-22.html>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. David H. Bailey; Jonathan M. Borwein; Marcos López de Prado; Qiji Jim Zhu. *The Probability of Backtest Overfitting*. Journal of Computational Finance; author manuscript hosted by David H. Bailey. <https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf>（访问日期：2026-10-30）
8. David H. Bailey; Marcos López de Prado. *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality*. Journal of Portfolio Management; author manuscript hosted by David H. Bailey. <https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf>（访问日期：2026-10-30）
9. World Bank. *Exports of goods and services (constant 2015 US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.EXP.GNFS.KD>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, JICA to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_MWI.TOTA.AID.JICA>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, WFP to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_NER.TOTA.AID.WFP>（访问日期：2026-12-19）
12. World Bank. *International aid disbursed to total education, USAID to Senegal (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_SEN.TOTA.AID.USAID>（访问日期：2026-12-19）
13. World Bank. *International aid disbursed to total education, UNICEF to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_SLE.TOTA.AID.UNICEF>（访问日期：2026-12-19）
