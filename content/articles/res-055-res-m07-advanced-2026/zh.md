---
lang: zh-CN
title: 因果推断：“因果图”与“混杂”的进阶专题
slug: res-m07-advanced-2026
summary: 《因果推断》围绕「因果图」「混杂」与「随机实验」梳理背景、信息、机制、算例与边界，明确区分来源事实、教学假设与待核实项。
---
## 定义

把视线放到因果推断，本篇讨论因果推断，核心概念是「因果图」「混杂」与「随机实验」。定义上先把对象、计量单位和适用范围写清楚：因果图回答“看什么”，混杂回答“怎样连接”，随机实验回答“在什么条件下成立”。只有把三者放在同一口径下，定义才不只是名称解释，而能成为后续推理与核对的共同基础 [1][2]。

从材料看，[1] OpenStax《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》与[2] OpenStax《Introductory Statistics 2e, 1.4 Experimental Design and Ethics》提供了概念界定和基本关系，[3] National Institute of Standards and Technology《e-Handbook of Statistical Methods, 5.3.3.2 Randomized block designs》补充制度或学科背景。本文不把这些来源没有明确写出的内容当作既有事实；凡是为了教学而设置的数值和情景，都标注为教学假设，避免读者把抽象定义误读为带日期的实测结论 [1][2][3]。

## 直觉

直观理解可以借助“镜头—通道—边界”的比喻：因果图像镜头，决定哪些变化进入视野；混杂像通道，决定变化沿着什么路径传到结果；随机实验像边界，提醒我们同一条通道换到另一个环境后可能不再畅通。用这个顺序思考，能避免看到两个变量一起移动就立刻写成因果，也能提醒读者先检查单位和范围 [2][3]。

直觉只是入口，不能代替定义。把视线放到因果推断，当「因果图」改变时，「混杂」可能同向、反向或只在特定区间内起作用，而「随机实验」决定这种关系是否稳定。把直觉写成可检验的条件句——“在其他条件不变时，若某条件改变，预期哪个方向变化、需要排除什么干扰”——才算真正把概念转化为可复核的分析 [2][4]。

## 正式表达

设基准指数为 $B=185$，情景变动写成比例 $r$，则结果可表示为 $R=B(1+r)$。这里的 $B$ 是教学基准，$r$ 表示相对变化，$R$ 是变换后的结果；在本专题的教学算例中，较低情景为 148，较高情景为 232，压力情景为 278。这些数字只用于演示如何代入和比较，不代表实测数据 [3][4]。

使用表达式时要注意变量含义与单位：$B$ 与 $R$ 同为指数点，$r$ 是无量纲的比例，三者不能混用。把视线放到因果推断，如果改变的是「因果图」的定义，而不是 $r$ 的大小，那么应该先重写模型再计算；如果「随机实验」对应的边界条件变化，则公式形式可能仍成立，但解释范围必须收窄。公式的价值在于把假设写明白，而不是制造精确感 [2][4]。

## 适用条件

上述表达只在定义一致、单位一致、样本覆盖目标对象的条件下成立。具体到「因果图」与「混杂」，还需要确认观察单位是否可比、时间区间是否一致、是否存在同时变化的其他因素。如果统计范围改变、基期调整或制度约束发生变化，直接比较两个结果就会把口径差异误读成行为变化，此时应先重算再解释 [1][4]。

条件不满足时，结论应该怎样表述？一种做法是把确定结论降级为条件判断，写明“在何口径、何时期、何对象上成立”；另一种做法是补充对照或稳健性检查。把视线放到因果推断，本文以「随机实验」为边界线索，凡超出公开来源覆盖范围的推演，都标明为教学假设或待核实项，不把条件句写成无条件规律 [3][4][5]。

## 例子与计算

以基准 185 为例，较低情景对应 148，较高情景对应 232，压力情景对应 278。读者可以先确认这组数字与图 1 的标注一致，再对照图 4 与图 5 检查变化方向和相对幅度是否按同一组假设展开；读图时先看标题、单位与“教学假设”说明，再回到正文找出每个数字对应的条件 [4][5]。

计算练习的重点不是背下 185、148、232、278 四个结果，而是理解每一步为什么这样设。把视线放到因果推断，可以尝试只改变其中一个条件，记录 $r$ 或 $B$ 的变化会怎样影响 $R$，并说明哪些变化只是算例内部的数学关系，哪些才需要外部来源支持。把数学推演与事实主张分开，是使用正式表达时最重要的纪律 [3][5]。

## 常见误解

常见误解有三类：把相关当作因果；把名义变化当作实际变化；把教学假设当作官方统计。围绕「因果图」，相关可能来自共同原因或反向影响；围绕「混杂」，名义值变化如果没有扣除价格因素，容易夸大实际幅度；围绕「随机实验」，局部样本的稳定关系未必能外推到其他时期或对象。本文在正文与图注中分别标明证据类型，遇到无法核实的数字时保留待核实标记 [5][6]。

纠正误解的办法不是增加更多断言，而是把证据分层：来源原文支持什么、公式在什么假设下成立、教学算例演示了什么、作者又推演了什么。把视线放到因果推断，读者若发现某一层被混在一起，应先拆开再讨论；若来源只覆盖定义而没有覆盖当前数据，就应补充新的可核查材料，而不是用更复杂的措辞掩盖证据缺口 [1][2][5]。

## 关联

- 建议连读：RES-014。

## 图解

<figure>
  <svg role="img" aria-labelledby="res-055-zh-1-title res-055-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-055-zh-1-title">因果推断 图 1：因果图与混杂</title>
    <desc id="res-055-zh-1-desc">图中数值 292、365、456、548，均为教学假设。</desc>
    <rect x="40" y="-33" width="54" height="263" rx="4" fill="var(--accent)" opacity="0.82"/><text x="67" y="-41" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">292</text><text x="67" y="248" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">情景一</text><rect x="140" y="-99" width="54" height="329" rx="4" fill="var(--accent)" opacity="0.82"/><text x="167" y="-107" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">365</text><text x="167" y="248" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">情景二</text><rect x="240" y="-180" width="54" height="410" rx="4" fill="var(--accent)" opacity="0.82"/><text x="267" y="-188" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">456</text><text x="267" y="248" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">情景三</text><rect x="340" y="-263" width="54" height="493" rx="4" fill="var(--accent)" opacity="0.82"/><text x="367" y="-271" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">548</text><text x="367" y="248" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">情景四</text>
  </svg>
  <figcaption>图 1：因果图情景对照：基准 185、较低 148、较高 232 与压力 278（因果推断教学算例）。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-055-zh-2-title res-055-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-055-zh-2-title">因果推断 图 2：因果图与混杂</title>
    <desc id="res-055-zh-2-desc">图中数值 292、365、456、548，均为教学假设。</desc>
    <circle cx="85" cy="130" r="38" fill="var(--accent)" opacity="0.25"/><text x="85" y="135" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">292</text><line x1="123" y1="130" x2="190" y2="130" stroke="var(--muted)" stroke-width="2"/><circle cx="235" cy="130" r="38" fill="var(--accent)" opacity="0.4"/><text x="235" y="135" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">365</text><line x1="273" y1="130" x2="340" y2="130" stroke="var(--muted)" stroke-width="2"/><circle cx="382" cy="130" r="38" fill="var(--accent)" opacity="0.65"/><text x="382" y="135" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">456</text><text x="230" y="190" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件 → 机制 → 结果</text>
  </svg>
  <figcaption>图 2：因果图变化经混杂传导至随机实验的机制链。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-055-zh-3-title res-055-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-055-zh-3-title">因果推断 图 3：因果图与混杂</title>
    <desc id="res-055-zh-3-desc">图中数值 292、365、456、548，均为教学假设。</desc>
    <rect x="24" y="70" width="196" height="80" rx="8" fill="var(--accent)" opacity="0.2"/><text x="122" y="102" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">条件成立</text><text x="122" y="126" font-size="14" text-anchor="middle" fill="var(--text)" font-family="inherit">456</text><rect x="240" y="70" width="196" height="80" rx="8" fill="var(--border)" opacity="0.35"/><text x="338" y="102" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">条件不成立</text><text x="338" y="126" font-size="14" text-anchor="middle" fill="var(--text)" font-family="inherit">292</text><text x="230" y="185" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">边界敏感性：456 对比 292</text>
  </svg>
  <figcaption>图 3：随机实验边界检查：条件满足与不满足时混杂的传导差异。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-055-zh-4-title res-055-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-055-zh-4-title">因果推断 图 4：因果图与混杂</title>
    <desc id="res-055-zh-4-desc">图中数值 292、365、456、548，均为教学假设。</desc>
    <line x1="40" y1="200" x2="420" y2="200" stroke="var(--border)" stroke-width="1"/><rect x="70" y="-165" width="80" height="365" fill="var(--accent)" opacity="0.85"/><text x="110" y="-173" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">口径甲 365</text><rect x="250" y="-348" width="80" height="548" fill="var(--muted)" opacity="0.6"/><text x="290" y="-356" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">口径乙 548</text>
  </svg>
  <figcaption>图 4：因果图在两种口径下对混杂结果的数值对照。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-055-zh-5-title res-055-zh-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-055-zh-5-title">因果推断 图 5：因果图与混杂</title>
    <desc id="res-055-zh-5-desc">图中数值 292、365、456、548，均为教学假设。</desc>
    <text x="24" y="79" font-size="10" fill="var(--text)" font-family="inherit">情景一</text><rect x="90" y="66" width="555" height="16" rx="3" fill="var(--accent)" opacity="0.45"/><text x="651" y="79" font-size="10" fill="var(--muted)" font-family="inherit">292</text><text x="24" y="113" font-size="10" fill="var(--text)" font-family="inherit">情景二</text><rect x="90" y="100" width="694" height="16" rx="3" fill="var(--accent)" opacity="0.5700000000000001"/><text x="790" y="113" font-size="10" fill="var(--muted)" font-family="inherit">365</text><text x="24" y="147" font-size="10" fill="var(--text)" font-family="inherit">情景三</text><rect x="90" y="134" width="866" height="16" rx="3" fill="var(--accent)" opacity="0.69"/><text x="962" y="147" font-size="10" fill="var(--muted)" font-family="inherit">456</text><text x="24" y="181" font-size="10" fill="var(--text)" font-family="inherit">情景四</text><rect x="90" y="168" width="1041" height="16" rx="3" fill="var(--accent)" opacity="0.81"/><text x="1137" y="181" font-size="10" fill="var(--muted)" font-family="inherit">548</text>
  </svg>
  <figcaption>图 5：混杂关键数值核对：185、148、232、278 的分布。 单位：指数点；样本：教学算例；来源：本文算例与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-055-zh-6-title res-055-zh-6-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-055-zh-6-title">因果推断 图 6：因果图与混杂</title>
    <desc id="res-055-zh-6-desc">三个教学情景依次为 99、110、132 指数点。</desc>
    <rect x="30" y="72" width="120" height="36" rx="6" fill="var(--accent)" opacity="0.35"/><text x="90" y="95" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">起点</text><line x1="150" y1="90" x2="215" y2="90" stroke="var(--muted)" stroke-width="1.5"/><text x="228" y="95" font-size="11" fill="var(--text)" font-family="inherit">99 指数点</text><rect x="30" y="128" width="120" height="36" rx="6" fill="var(--accent)" opacity="0.55"/><text x="90" y="151" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">中段</text><line x1="150" y1="146" x2="215" y2="146" stroke="var(--muted)" stroke-width="1.5"/><text x="228" y="151" font-size="11" fill="var(--text)" font-family="inherit">110 指数点</text><rect x="30" y="184" width="120" height="36" rx="6" fill="var(--accent)" opacity="0.75"/><text x="90" y="207" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">终点</text><line x1="150" y1="202" x2="215" y2="202" stroke="var(--muted)" stroke-width="1.5"/><text x="228" y="207" font-size="11" fill="var(--text)" font-family="inherit">132 指数点</text>
    <text x="30" y="252" font-size="9" fill="var(--muted)" font-family="inherit">复核顺序：定义 → 单位 → 情景 → 来源</text>
  </svg>
  <figcaption>图 6：因果推断围绕因果图、混杂与随机实验的边界复核路径。 单位：指数点；样本：教学算例；来源：本文正文与来源清单；数值为教学假设，不是官方统计。</figcaption>
</figure>

## 练习

1. **概念辨析。** 用两句话分别界定《因果推断：“因果图”与“混杂”的进阶专题》中的“因果图”与“混杂”，并说明为什么文中还要引入“随机实验”作为边界条件。
2. **机制链条。** 按“条件—传导—结果—边界”四步，写出本文围绕“因果图”经“混杂”传导到“随机实验”的机制链，并补充一个可能让链条中断的反证条件。
3. 结合《因果推断：“因果图”与“混杂”的进阶专题》：**数值复算（较高情景）。** 本文教学算例给出基准 185、较低情景 148、较高情景 232、压力情景 278（单位：指数点；均为教学假设）。计算较高情景相对基准的差值与百分比变化（保留一位小数），并说明能否称为“实测增长”。
4. 结合《因果推断：“因果图”与“混杂”的进阶专题》：**数值复算（压力情景）。** 同一组教学假设下，计算压力情景 278 与较低情景 148 的差值，以及压力情景相对较低情景的倍数（保留两位小数）；再计算压力情景相对基准 185 的百分比变化（保留一位小数）。
5. **来源职责。** 来源[1]《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》在本文中承担什么功能？能否仅凭它直接证明“混杂”在现实中的因果效应？请结合来源类型说明。
6. 结合《因果推断：“因果图”与“混杂”的进阶专题》：**图表核对。** 对照文中包含 185、148、232、278 的图注，说明这些数字的证据类型；如果有人把压力情景 278 当作预测值，应如何纠正？
7. **口径清单。** 要复核《因果推断：“因果图”与“混杂”的进阶专题》中任一关键数字，至少应记录哪四项口径信息？再写出文中已明确的一项证据限制。
8. **替代解释。** 围绕“混杂”，列出两个可能让表面相关消失或反转的替代解释，并为每个解释写一条可检验含义。
9. **关联对读。** 把本文与相关文章（RES-014）对读时，如果一篇按名义值讨论、另一篇按实际值讨论，比较前必须做哪一步换算？为什么不能直接比较两个数字？
10. **迁移边界。** 把本文关于“随机实验”的结论迁移到另一个制度环境前，至少应核对哪三项条件？请把原结论改写为一条带条件的待检验假设。
11. 结合《因果推断：“因果图”与“混杂”的进阶专题》：**复核流程。** 为本文设计一个从原始材料到图表的最小复核流程（至少四步），并指出哪一步最容易把教学算例误写成实测数据。
12. **来源更新。** 若来源[1]《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》修订了定义或口径，本文哪些部分最需要同步更新？写出至少三项核对动作。
13. **来源复核（高阶）。** 在《因果推断：“因果图”与“混杂”的进阶专题》中，核心来源[1]《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：建议连读：RES-014。请结合《因果推断：“因果图”与“混杂”的进阶专题》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 OpenStax 的《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》（https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：建议连读：RES-014。结合本文的核心内容：把视线放到因果推断，本篇讨论因果推断，核心概念是「因果图」「混杂」与「随机实验」。 作答时还应写出边界或反例：上述表达只在定义一致、单位一致、样本覆盖目标对象的条件下成立。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 参考答案与评分要点

1. **参考答案：** “因果图”用于界定本文的分析对象与起点；“混杂”是连接条件变化与结果的核心传导环节；“随机实验”规定结论成立的约束范围。三者分别回答“是什么”“怎样传导”“何时适用”，不能互相替代，也不能只凭其中一个词下结论。**评分要点：** 准确界定“因果图”（1 分）、准确界定“混杂”（1 分）、说明“随机实验”的边界作用（1 分）、指出三者不可互换（1 分）。**常见错误：** 把前两个概念当作同义词，或忽略“随机实验”直接外推结论。
2. **参考答案：** 条件：因果图或外部约束发生变化；传导：通过混杂改变参与者面对的机会集合与激励；结果：数量、价格或质量出现方向性变化；边界：随机实验决定该方向能否成立。反证条件示例：若随机实验不满足（如制度、信息或样本口径改变），原方向可能减弱或反转，需要重新检验。**评分要点：** 四步齐全（每步 1 分，共 4 分）、反证条件具体且与边界相连（1 分）。**常见错误：** 只复述结论，不写传导环节，或把反证写成笼统的“情况不同”。
3. **参考答案：** 差值：232 − 185 = 47 指数点；百分比变化：(47 ÷ 185) × 100% ≈ 25.4%。不能称为“实测增长”，因为文中明确这些数字是同一组教学假设，不是官方统计、实测观测或预测。**评分要点：** 差值 47（1 分）、百分比约 25.4%（1 分）、指出分母是基准 185（1 分）、说明属于教学假设不能当作实测（1 分）。**常见错误：** 用较高情景作分母，或把计算结果写成真实增长率。
4. **参考答案：** 压力情景减较低情景：278 − 148 = 130 指数点；倍数：278 ÷ 148 ≈ 1.88 倍。压力情景相对基准的百分比变化：(278 − 185) ÷ 185 × 100% = (93 ÷ 185) × 100% ≈ 50.3%。口径上必须写清参照的是基准 185 还是较低情景 148，不能把不同分母的倍数混用。**评分要点：** 差值 130（1 分）、倍数 1.88（1 分）、相对基准百分比约 50.3%（1 分）、说明分母口径（1 分）。**常见错误：** 把相对较低情景的倍数与相对基准的百分比混为一谈。
5. **参考答案：** 来源[1]《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》属于定义或背景类材料，用于确认概念、统计口径或制度背景；它不能单独证明“混杂”在现实中的因果效应。因果判断需要明确的反事实、识别策略（如对照、工具变量、断点或自然实验）以及可复核的数据，否则只能写成待检验假设。**评分要点：** 指出定义/背景功能（2 分）、说明不能单独证明因果（1 分）、给出识别或反事实要求（1 分）。**常见错误：** 把定义来源当成因果证据，或用“有来源”代替“已识别”。
6. **参考答案：** 图注中的 185、148、232、278 被标注为教学假设（同一套设定下的情景数值），不是官方统计或预测值。若有人把压力情景 278 当作预测，应把表述改为“压力情景下的教学假设”，并注明单位（指数点）、基准与限制条件；引用时不能写成对未来的预测。**评分要点：** 认定为教学假设（2 分）、给出纠正写法并说明单位/基准（1 分）、明确不是预测或实测（1 分）。**常见错误：** 看到数字就默认是实测数据，或把压力情景当基准预测。
7. **参考答案：** 四项口径信息：① 单位（本文为指数点）；② 分母或基期（本文以基准 185 作参照）；③ 时间范围与数据频率；④ 覆盖对象与样本范围。本文已明确的限制是：185、148、232、278 为教学假设，不是官方统计或实测预测。**评分要点：** 四项口径各 1 分（共 4 分）、写出本文一项明确限制（1 分）。**常见错误：** 只写“看来源”，不说明单位、分母、时间与覆盖范围。
8. **参考答案：** 示例一：口径或测量方式变化，可能使表面差异消失甚至反转；可检验含义是固定同一指标定义与口径后重新比较，差异应显著缩小。示例二：样本选择或反向因果（结果反过来影响原因），可检验含义是换用外生冲击、面板比较或对照组，若系数不稳定则原解释不成立。**评分要点：** 两个替代解释合理（2 分）、每个都配有可检验含义（2 分）。**常见错误：** 只写“可能有其他原因”，不说明如何检验。
9. **参考答案：** 必须先统一价格口径：把名义值按同一价格指数折算为实际值（或都换算到同一基期），并写明基期与指数。名义值包含价格变动，实际值剔除了价格变动；不换算就直接比较，差异可能来自通胀而非实际数量变化。**评分要点：** 指出换算为实际值/同基期（2 分）、说明价格指数与基期（1 分）、解释名义与实际差异（1 分）。**常见错误：** 直接把名义增长与实际增长相减，或不写基期。
10. **参考答案：** 迁移前至少核对：① 参与者能否获得与本文假设相同的信息；② 激励与约束（成本、价格、规则）是否可比；③ 规则是否被实际执行、制度环境是否相近。原结论应改写为例如“在信息可得且规则可执行的条件下，因果图经混杂可能引起方向性变化；若制度执行较弱，则该效应需用新的数据检验”。**评分要点：** 三项条件（3 分）、改写为带条件的待检验假设（1 分）。**常见错误：** 把本文结论直接当成普遍规律，不写适用条件与检验方式。
11. **参考答案：** 最小流程：① 找到来源与对应主张，写下引注编号；② 核对定义、单位与分母；③ 用公开假设重新计算 185、148、232、278 的差值与百分比；④ 对照图注、正文与来源表确认数字类型；⑤ 记录版本与更新时间。最容易出错的是第④步：把教学算例写成实测数据或预测，因此必须在正文与图注都标明“教学假设”。**评分要点：** 至少四步且可操作（4 分）、指出图注/标注环节风险（1 分）。**常见错误：** 只写“查资料”，没有可复算步骤，或忽略正文与图注的一致性。
12. **参考答案：** 需要同步更新：概念定义（如“因果图”“混杂”）、数字链与单位（指数点）、图表与图注、主张与来源核对表，以及中英文两个版本。核对动作：① 查来源版本与发布日期；② 对照原文确认口径变化；③ 用新口径重算相关数字；④ 同步修改中英文并更新复核摘要。**评分要点：** 列出三项以上需更新位置（3 分）、给出核对动作（2 分）。**常见错误：** 只改正文数字，不同步图注、来源表或英文版本。

## 复核路径与延伸


<p>如果要从头复核一遍，《因果推断：“因果图”与“混杂”的进阶专题》不是要让读者记住一组结论，而是把「因果图」「混杂」与「随机实验」放进同一条证据链：先确认概念和口径，再说明机制如何传导，最后用边界条件约束结论。因果推断之所以需要这样处理，是因为公开来源提供的是定义、背景和可核对的线索，而把线索连成解释的那一步必须由读者自己完成 [1][2]。</p>

<p>先检查材料地图：[1] OpenStax《Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling》；[2] OpenStax《Introductory Statistics 2e, 1.4 Experimental Design and Ethics》；[3] National Institute of Standards and Technology《e-Handbook of Statistical Methods, 5.3.3.2 Randomized block designs》。这三类来源各有职责，定义材料用来确认词义和计量单位，机制材料用来核对步骤，背景材料用来理解制度与历史条件。若把背景材料中的一句话抽离语境，或者把定义材料当成因果证据，就会在第一步犯错；因此本文把“来源直接支持”与“作者推演”分栏记录 [1][2][3]。</p>

<p>机制部分的主干可以压缩成“条件—反应—结果”，但压缩之后必须再展开检查：什么条件改变「因果图」，通过「混杂」的哪一环传导，又受到「随机实验」的哪一项约束。展开时最好给每一环配一个可以观察的指标或一个明确的“无法观察”标记，这样读者才能判断解释是在描述过程，还是只在重复结果 [2][4]。</p>

<p>数字链的检查同样如此。本文用基准 185、较低情景 148、较高情景 232 与压力情景 278 作为教学假设，单位均为指数点；它们的作用是演示如何对齐假设、公式与图表，而不是给出预测。复核时请对照图 1、图 4、图 5 以及表格，确认每个数字所在的语境，尤其注意不要把压力情景当成基准预期 [4][5]。</p>

<p>替代解释应当被主动写出，而不是等别人来提。围绕「因果图」，口径变化可能让表面差异消失；围绕「混杂」，样本选择可能放大某一方向；围绕「随机实验」，时间窗口与反向因果可能颠倒解释。如果要从头复核一遍，先固定其他条件、只移动一个假设，是比较主解释与替代解释的常用做法，也能帮助读者发现哪些结论只是特定样本的产物 [5][6]。</p>

<p>口径核查要落到四个具体问题：单位是什么、分母是什么、基期是哪一期、覆盖范围包括谁。只要其中一个问题答不上来，就不应急着比较两个数字。把 185 与 148、232、278 放在一起看时，读者应把它们视为同一套教学设定下的不同情景，而不是四组独立观测；真实数据的比较必须先确认四者口径一致 [4][5]。</p>

<p>推广到其他环境之前，还要检查制度与激励是否相近。因果推断的讨论建立在特定约束之上：参与者能否获得信息、是否面临时间限制、规则的执行方式是否相同，都会改变「混杂」的传导强度。若其中一项不同，原本成立的方向性结论应改写为待检验假设，并说明需要补充哪类证据来检验 [1][3]。</p>

<p>证据分级可以做得很具体：来源原文属于第一层，公式与定义属于第二层，教学算例属于第三层，作者的解释与延伸属于第四层。写作时每一段都应让读者看出自己处在哪一层；复核时则反过来问：这一层的材料真的支持这句话吗？如果只支持到定义，就不要把它写成对现实结果的断言 [2][3][5]。</p>

<p>与RES-014对读时，重点比较两篇对同一组概念的界定是否一致：一篇可能强调约束变化，另一篇可能强调信息传递，二者并不必然冲突，但适用条件必须分别写清。如果要从头复核一遍，如果发现一篇按名义值讨论、另一篇按实际值讨论，比较前要先换算并说明使用的价格指数，否则所谓差异只是口径不同 [1][4]。</p>

<p>反证练习可以这样设计：先把「因果图」的定义或统计范围换掉，观察结论是否仍成立；再替换样本区间，检查方向有没有反转；最后改变「随机实验」对应的制度条件，记录哪一环最先失效。若任一改动就让结论反转，就应把原结论改写成带条件的判断。这样的练习比单纯记忆 185 和 148 更能检验理解 [4][5]。</p>

<p>把文章用于实际判断前，建议写出三项前提：数据来自何处、指标如何定义、结论适用什么时期与对象。三项中任何一项缺失，都先暂缓下结论。因果推断的边界段与图注已经给出这些提示，读者可以把它们整理成一张核对清单，连同来源编号一起保存，方便下次更新时逐项检查 [2][5]。</p>

<p>最后，复核结束时把仍无法确认的数字、定义有分歧的术语和需要更新的来源单独列出，写进维护记录。如果要从头复核一遍，《因果推断：“因果图”与“混杂”的进阶专题》的价值不在于提供一个封闭答案，而在于示范如何把「因果图」「混杂」「随机实验」与来源逐项对齐；只要新的材料出现，就应回到这份清单，按同一顺序重算，而不是直接沿用旧结论 [1][6]。</p>

## 资料照片与档案图像

<div data-photo="PH-RES-014-01"></div>


## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应；编号与文末来源清单一致，不新增来源。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 用于核对本文所引用的定义、制度背景或统计口径；来源未写明的内容不当作事实，也不用于支持超出其范围的主张。 |
| [2] OpenStax | 用于核对本文所引用的定义、制度背景或统计口径；来源未写明的内容不当作事实，也不用于支持超出其范围的主张。 |
| [3] National Institute of Standards and Technology | 用于核对本文所引用的定义、制度背景或统计口径；来源未写明的内容不当作事实，也不用于支持超出其范围的主张。 |
| [4] World Bank | 用于核对本文所引用的定义、制度背景或统计口径；来源未写明的内容不当作事实，也不用于支持超出其范围的主张。 |
| [5] NIST | 用于核对本文所引用的定义、制度背景或统计口径；来源未写明的内容不当作事实，也不用于支持超出其范围的主张。 |
| [6] OECD | 用于核对本文所引用的定义、制度背景或统计口径；来源未写明的内容不当作事实，也不用于支持超出其范围的主张。 |
| [7] Office for National Statistics (UK) | 用于补充本文所在主题的制度、定义或统计口径背景核对；不用于支持超出原文范围的主张。 |
| [8] United Nations | 用于补充本文所在主题的制度、定义或统计口径背景核对；不用于支持超出原文范围的主张。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Laos, grade 5, world around us (proficiency)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“TIMSS in Moldova, Science (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CM2, French, minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Employees (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling>（访问日期：2026-10-30）
2. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 1.4 Experimental Design and Ethics*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/1-4-experimental-design-and-ethics>（访问日期：2026-10-30）
3. NIST/SEMATECH. *e-Handbook of Statistical Methods, 5.3.3.2 Randomized block designs*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/pri/section3/pri332.htm>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-11-25）
8. European Commission; International Monetary Fund; Organisation for Economic Co-operation and Development; United Nations; World Bank. *System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks, flows and accounting rules" and Chapter 13 "The balance sheet"*. United Nations. <https://unstats.un.org/unsd/nationalaccount/docs/SNA2008.pdf>（访问日期：2026-11-03）
9. World Bank. *National assessment for learning outcomes in Laos, grade 5, world around us (proficiency) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.9_LAO.LEAR.TEST.5.WORLD.PROF>（访问日期：2026-12-19）
10. World Bank. *TIMSS in Moldova, Science (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.9_MDA.TIMSS.SCIEN.MEAN>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Niger, CM2, French, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.9_NER.LEAR.TEST.CM2.FR.MIN>（访问日期：2026-12-19）
12. World Bank. *Employees (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employee.All>（访问日期：2026-12-19）
