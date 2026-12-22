---
lang: zh-CN
title: Anscombe 四重奏与麦芽酒税：回归设定错误
slug: anscombe-quartet-regression-specification
summary: 四组数据可以有相同的均值、方差和回归系数，却呈现完全不同的形状。Anscombe 四重奏提醒：先画图、再回归；系数相同不等于模型正确。
---


## 背景与时间线

在《Anscombe 四重奏与麦芽酒税：回归设定错误》中，这个案例处理的是一个有明确日期、参与者和结果的事件。正文只把来源能核对的部分写成事实，把“如果条件不同会怎样”单独放进反事实一节。事实入口见[1][2][3][4]。

### 1973

Anscombe 发表四组构造数据，均值、方差和回归线几乎相同。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 1977

统计教学开始用四重奏强调可视化与残差诊断。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2010s

复现代码和扩展数据集进入公开教材。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2020

R/Python 教学包把四重奏作为回归第一课。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2023

本站用麦芽酒税例子说明“控制变量”不能修复错误函数形式。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

## 可获得的信息与主体

- **研究者（建模者）**：选择函数形式、样本和变量，决定模型能看到什么。在压力下，这个角色的最优动作会随制度、信息和流动性变化，而不是固定不变。
- **数据生成过程（真实机制）**：可能是线性、曲线、离群点或高杠杆点，回归线无法自动识别。在压力下，这个角色的最优动作会随制度、信息和流动性变化，而不是固定不变。
- **读者（复核者）**：只看 R² 和系数，还是看残差与图形。在压力下，这个角色的最优动作会随制度、信息和流动性变化，而不是固定不变。

## 结果与数字链

- **四组数据**：4 组。
- **x 均值**：9 相同。
- **y 均值**：7.5 相同。
- **回归斜率**：约 0.5 相同。

把四个数字放回同一条链：先看规模，再看比例，最后看速度。规模决定是否值得处理，比例决定谁承担损失，速度决定政策有没有时间介入。三者缺一，数字就只是背景。

## 机制

1. **残差。** 残差图揭示曲率、异方差和离群点，系数表看不出来。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。
2. **杠杆。** 一个高杠杆点可以主导斜率，删除后结论翻转。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。
3. **函数形式。** 线性模型拟合曲线数据时，平均斜率可能接近零但关系很强。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。
4. **可视化。** 散点图是第一道诊断，不是装饰。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。

## 反事实

1. **如果只看 R²。** 四组数据的拟合优度接近，错误设定被掩盖。 反事实不是预测，而是把关键参数写出来，供读者替换。
2. **如果删除离群点。** 斜率可能改变，但删除理由必须独立于结果。 反事实不是预测，而是把关键参数写出来，供读者替换。

## 边界与误读

1. **小样本。** 四重奏是教学构造，不能直接外推到复杂回归。 遇到这种情况，应把结论降级为情景，而不是继续外推。
2. **变量选择。** 遗漏变量和错误函数形式是两类问题，图形不能全部解决。 遇到这种情况，应把结论降级为情景，而不是继续外推。

在《Anscombe 四重奏与麦芽酒税：回归设定错误》中，读这个案例时，最容易犯的错误是把事后可见的结果当成事前必然。决策者当时看到的数据、法律和政治约束都不同；把“如果我在场会怎样”写成反事实，必须先交代你掌握了哪些当时不可得的信息。

<!-- case-topup-2026-11-25 -->
## 案例方法：从事实到机制

在《Anscombe 四重奏与麦芽酒税：回归设定错误》中，一个案例要能被复核，至少要有四层：日期与主体、可观察数字、机制链、反事实。日期回答“什么时候”，主体回答“谁做了什么”，数字回答“规模多大”，机制回答“为什么连得起来”。四层缺一层，故事就会变成评论。

以“残差图”为例，来源能直接支持的是公开日期、机构名称和披露数字；需要作者推演的是这些数字如何通过“杠杆点”传导。把两层分开写，读者才知道哪一句可以回到原文，哪一句只是解释。

写机制时，每一步都要能被前一步观测到。若中间量无法观察，就把它标成假设，而不是悄悄补上。案例写作最贵的不是结论，而是把“未知”留在正确的位置。

<!-- case-topup-2026-11-25 -->
## 证据分级与时间线核对

在《Anscombe 四重奏与麦芽酒税：回归设定错误》中，先把材料分成一手文件、官方统计、学术研究和媒体报道。一手文件能确定日期和条款，官方统计能确定数量级，学术研究提供机制解释，媒体报道只能提示线索。引用时按这个顺序降级，不要用报道替代文件。

在《Anscombe 四重奏与麦芽酒税：回归设定错误》中，再做时间线核对：把每个日期和它改变的信息集对应起来。价格先动还是公告先出？监管决定在哪个时点生效？如果日期错位，因果方向就可能反转。对跨越数月的事件，至少标出“宣布、批准、实施、复盘”四个节点。

最后核对单位：金额是名义还是实际，比例的分母是什么，年度还是季度。案例中常见“数字对、单位错”的错误，纠正单位后结论会明显不同。

<!-- case-topup-2026-11-25 -->
## 反事实账本

在《Anscombe 四重奏与麦芽酒税：回归设定错误》中，反事实要写成可替换的参数，而不是“如果当时更好”的感叹。时间、规模、制度是三类最常用的替代：如果冲击晚两个季度，资产负债表是否已经修复；如果折扣率只有一半，机构是否还需要抛售；如果保险覆盖全部负债，挤兑速度是否改变。

在《Anscombe 四重奏与麦芽酒税：回归设定错误》中，每个替代都要写清基准和边界。基准是实际发生的路径，边界是替代仍能成立的范围。超出边界，反事实就变成幻想。把替代结果和实际结果并排，读者才能看到哪一个参数真正改变了结果。

反事实不能证明因果，但能暴露结论对哪一个假设最敏感。敏感参数就是后续研究应该优先补数据的地方。

<!-- case-topup-2026-11-25 -->
## 把案例变成检查表

在《Anscombe 四重奏与麦芽酒税：回归设定错误》中，遇到一个新事件时，按五步检查：第一，主体和日期是否明确；第二，核心数字的分母和单位是否一致；第三，机制链中哪一步不可观察；第四，反事实的关键参数是什么；第五，另一个独立来源能否复算数量级。

五步都过，案例可以作为判断的起点；有一项不过，就把结论降级为情景。检查表不负责给出答案，它负责阻止把一个局部案例直接套到另一个市场。

最后写三行：事实、机制、边界。三行写不出来，说明案例还没有被消化，只是被复述了一遍。

<!-- case-topup-2026-11-25 -->
## 复核边界：残差图能回答什么

四组数据的均值、方差和回归线可以相同，残差结构却完全不同。复核时不要只看 R²；要画残差与拟合值，检查离群点的杠杆，再换一个函数形式重估。若残差呈弯曲、方差随拟合值扩大，线性系数就不能直接解释为边际效应。本文的 13 个观测点只用于展示规格敏感性；真实研究要用原始数据复算，并报告稳健标准误和替代规格。把安斯奎特四组当成“线性回归没用”也是误读：它说明先看图、再选模型。

## 关联

在《Anscombe 四重奏与麦芽酒税：回归设定错误》中，先看这几条：
- 回到同模块母文，确认本案例只拆解一个相邻侧面。
- 与统计口径文章连读，先统一单位、时间和制度边界。
- 与识别方法文章连读，区分来源事实、作者推演和情景假设。

- 建议连读：RES-013、RES-013。

## 图表

<figure>
  <svg role="img" aria-labelledby="res-045-zh-1-title res-045-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-045-zh-1-title">事件时间线</title>
    <desc id="res-045-zh-1-desc">五个节点：1973 论文、教学采用、代码复现、教学包、本站案例。</desc>
    <rect x="24" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">节点 1</text>
    <foreignObject x="32" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">1973 论文</div></foreignObject>
    <rect x="170" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="180" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">节点 2</text>
    <foreignObject x="178" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">教学采用</div></foreignObject>
    <rect x="316" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="326" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">节点 3</text>
    <foreignObject x="324" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">代码复现</div></foreignObject>
    <rect x="24" y="158" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="178" font-size="9.5" font-weight="700" fill="var(--accent)">节点 4</text>
    <foreignObject x="32" y="186" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">教学包</div></foreignObject>
    <rect x="170" y="158" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="180" y="178" font-size="9.5" font-weight="700" fill="var(--accent)">节点 5</text>
    <foreignObject x="178" y="186" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">本站案例</div></foreignObject>
  </svg>
  <figcaption>图 1：事件时间线。 节点按公开日期排序，教学示意，不是完整年表。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-045-zh-2-title res-045-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-045-zh-2-title">数字链</title>
    <desc id="res-045-zh-2-desc">四个关键数字：4 组、x=9、y=7.5、斜率 0.5。</desc>
    <rect x="20" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="28" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">4 组</div></foreignObject>
    <rect x="128" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="136" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">x=9</div></foreignObject>
    <rect x="236" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="244" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">y=7.5</div></foreignObject>
    <rect x="344" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="352" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">斜率 0.5</div></foreignObject>
  </svg>
  <figcaption>图 2：数字链。 数字来自公开来源或明确标注的教学假设；不把估算写成统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-045-zh-3-title res-045-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-045-zh-3-title">机制回路</title>
    <desc id="res-045-zh-3-desc">四个环节：散点、残差、杠杆、设定。</desc>
    <rect x="30" y="66" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="84" font-size="10" font-weight="700" fill="var(--accent)">环节 1</text>
    <foreignObject x="38" y="92" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">散点</div></foreignObject>
    <rect x="246" y="66" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="256" y="84" font-size="10" font-weight="700" fill="var(--accent)">环节 2</text>
    <foreignObject x="254" y="92" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">残差</div></foreignObject>
    <rect x="30" y="174" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="192" font-size="10" font-weight="700" fill="var(--accent)">环节 3</text>
    <foreignObject x="38" y="200" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">杠杆</div></foreignObject>
    <rect x="246" y="174" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="256" y="192" font-size="10" font-weight="700" fill="var(--accent)">环节 4</text>
    <foreignObject x="254" y="200" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">设定</div></foreignObject>
  </svg>
  <figcaption>图 3：机制回路。 箭头表示教学上的传导顺序，不是唯一因果路径。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-045-zh-4-title res-045-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-045-zh-4-title">条件与结论矩阵</title>
    <desc id="res-045-zh-4-desc">四种条件组合：线性、曲线、无离群、有离群。</desc>
    <rect x="26" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="36" y="74" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">线性</div></foreignObject>
    <rect x="240" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="250" y="74" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">曲线</div></foreignObject>
    <rect x="26" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="36" y="180" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">无离群</div></foreignObject>
    <rect x="240" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="250" y="180" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">有离群</div></foreignObject>
  </svg>
  <figcaption>图 4：条件与结论矩阵。 矩阵用于判断结论能否外推，不是概率估计；样本：本文教学假设（RES-045）；单位：图内数字标注。</figcaption>
</figure>

## 练习

1. 结合《Anscombe 四重奏与麦芽酒税：回归设定错误》：**时间线。** 用五个日期重述事件，并指出哪一个日期改变了其他参与者的信息集。
2. 结合《Anscombe 四重奏与麦芽酒税：回归设定错误》：**主体。** 选一个角色，写出他在事件前后的收益、损失和约束。
3. 结合《Anscombe 四重奏与麦芽酒税：回归设定错误》：**数字链。** 把四个数字换算成同一单位，指出哪一个比例最能解释结果。
4. 结合《Anscombe 四重奏与麦芽酒税：回归设定错误》：**机制。** 用“如果……那么……”写出机制中最脆弱的一步。
5. 结合《Anscombe 四重奏与麦芽酒税：回归设定错误》：**反事实。** 替换一个参数，重写结果，并说明替换依据。
6. 结合《Anscombe 四重奏与麦芽酒税：回归设定错误》：**边界。** 列出两个会让本案例结论失效的条件。
7. 结合《Anscombe 四重奏与麦芽酒税：回归设定错误》：**证据。** 找到文中一个事实，回到来源核对日期或单位。
8. 结合《Anscombe 四重奏与麦芽酒税：回归设定错误》：**比较。** 与同模块另一篇案例比较，本文多解释了哪个环节。
9. 结合《Anscombe 四重奏与麦芽酒税：回归设定错误》：**写作。** 用三句话向非专业读者解释这个案例，包含一个数字和一个限制。
10. 结合《Anscombe 四重奏与麦芽酒税：回归设定错误》：**复核。** 如果另一个来源给出不同数字，你会先检查哪三项？
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“残差图”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“残差图”。
13. **来源复核（高阶）。** 在《Anscombe 四重奏与麦芽酒税：回归设定错误》中，核心来源[1]《Graphs in Statistical Analysis》（The American Statistician）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：建议连读：RES-013、RES-013。请结合《Anscombe 四重奏与麦芽酒税：回归设定错误》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 The American Statistician 的《Graphs in Statistical Analysis》（https://doi.org/10.1080/00031305.1973.10478966，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：建议连读：RES-013、RES-013。结合本文的核心内容：四组数据可以有相同的均值、方差和回归系数，却呈现完全不同的形状。 作答时还应写出边界或反例：小样本。 四重奏是教学构造，不能直接外推到复杂回归。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] The American Statistician | 用于核对与“残差图”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [2] NIST | 用于核对与“残差图”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [3] FRED | 用于核对与“残差图”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [4] SEC | 用于核对与“残差图”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [5] National Institute of Standards and Technology | 用于核对与“残差图”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [6] National Institute of Standards and Technology | 用于核对与“残差图”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Final consumption expenditure (annual % growth)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Cambodia, grade 9, Language (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Laos, grade 5, Mathematics (minimal competency)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Moldova, grade 4, proficient competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CE2, French, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-045-01"></div>

## 来源

1. Francis J. Anscombe. *Graphs in Statistical Analysis*. The American Statistician. <https://doi.org/10.1080/00031305.1973.10478966>（访问日期：2026-11-25）
2. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
3. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
4. U.S. Securities and Exchange Commission. *Corporate disclosure and material events*. SEC. <https://www.sec.gov/rules/final/2020/33-10825.pdf>（访问日期：2026-11-25）
5. NIST/SEMATECH. *e-Handbook of Statistical Methods, 1.3.5.17 Detection of Outliers*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm>（访问日期：2026-10-30）
6. National Institute of Standards and Technology; SEMATECH. *NIST/SEMATECH e-Handbook of Statistical Methods, 1.3.3.26 Scatter Plot*. National Institute of Standards and Technology. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda33q.htm>（访问日期：2026-10-30）
7. World Bank. *Final consumption expenditure (annual % growth) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.CON.TOTL.KD.ZG>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Cambodia, grade 9, Language (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.5_KHM.LEAR.TEST.9.LANG.MEAN>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Laos, grade 5, Mathematics (minimal competency) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.5_LAO.LEAR.TEST.5.MAT.MIN>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Moldova, grade 4, proficient competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.5_MDA.LEAR.TEST.4.PROF>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Niger, CE2, French, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.5_NER.LEAR.TEST.CE2.FR.OPTIM>（访问日期：2026-12-19）
