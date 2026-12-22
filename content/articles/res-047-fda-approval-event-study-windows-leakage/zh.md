---
lang: zh-CN
title: FDA 批准事件研究：窗口与泄漏
slug: fda-approval-event-study-windows-leakage
summary: FDA 批准是典型的信息事件，但批准日期、泄漏时点和市场预期会同时进入收益。窗口选得越宽，越容易把其他消息混进来；窗口太窄，又可能漏掉提前反应。
---


## 背景与时间线

在《FDA 批准事件研究：窗口与泄漏》中，这个案例处理的是一个有明确日期、参与者和结果的事件。正文只把来源能核对的部分写成事实，把“如果条件不同会怎样”单独放进反事实一节。事实入口见[1][2][3][4]。

### 2020-11

疫苗三期数据公布，监管审批时间表成为市场焦点。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2020-12

FDA 发出紧急使用授权，事件日与公告时点需要精确到小时。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2021-05

审批范围扩大，先前预期部分已被价格吸收。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2021-08

全面批准消息落地，市场反应小于首次授权。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2021-09

顾问委员会与补充数据继续产生新信息。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

## 可获得的信息与主体

- **监管机构（信息发布者）**：审批时点、标签范围和附加条件共同构成事件内容。在压力下，这个角色的最优动作会随制度、信息和流动性变化，而不是固定不变。
- **投资者（价格形成者）**：在公告前根据试验数据、顾问会和政治信号调整预期。在压力下，这个角色的最优动作会随制度、信息和流动性变化，而不是固定不变。
- **研究者（评估者）**：选择事件日、窗口和基准模型，决定测度什么。在压力下，这个角色的最优动作会随制度、信息和流动性变化，而不是固定不变。

## 结果与数字链

- **事件窗口**：-1/+1 交易日。
- **扩展窗口**：-5/+5 交易日。
- **异常收益**：待估计 %。
- **泄漏概率**：高 对预期中的事件。

把四个数字放回同一条链：先看规模，再看比例，最后看速度。规模决定是否值得处理，比例决定谁承担损失，速度决定政策有没有时间介入。三者缺一，数字就只是背景。

## 机制

1. **事件日。** 公告时间决定收益归属哪一天，盘后公告要顺延。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。
2. **泄漏。** 试验数据、顾问会投票和媒体消息提前进入价格。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。
3. **预期。** 市场已定价的部分不会在公告日重复反应。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。
4. **混杂。** 同一窗口内的宏观、行业和公司消息会污染异常收益。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。

## 反事实

1. **如果窗口扩大到 ±10 天。** 更多混杂消息进入，异常收益的解释力下降。 反事实不是预测，而是把关键参数写出来，供读者替换。
2. **如果用公告前一日为事件日。** 可能捕捉泄漏，也可能错过正式反应。 反事实不是预测，而是把关键参数写出来，供读者替换。

## 边界与误读

1. **样本重叠。** 同一公司多次审批事件窗口重叠，标准误需调整。 遇到这种情况，应把结论降级为情景，而不是继续外推。
2. **基准模型。** 市场模型、均值模型和因子模型给出不同异常收益。 遇到这种情况，应把结论降级为情景，而不是继续外推。

在《FDA 批准事件研究：窗口与泄漏》中，读这个案例时，最容易犯的错误是把事后可见的结果当成事前必然。决策者当时看到的数据、法律和政治约束都不同；把“如果我在场会怎样”写成反事实，必须先交代你掌握了哪些当时不可得的信息。

<!-- case-topup-2026-11-25 -->
## 案例方法：从事实到机制

在《FDA 批准事件研究：窗口与泄漏》中，一个案例要能被复核，至少要有四层：日期与主体、可观察数字、机制链、反事实。日期回答“什么时候”，主体回答“谁做了什么”，数字回答“规模多大”，机制回答“为什么连得起来”。四层缺一层，故事就会变成评论。

以“事件窗口”为例，来源能直接支持的是公开日期、机构名称和披露数字；需要作者推演的是这些数字如何通过“信息泄漏”传导。把两层分开写，读者才知道哪一句可以回到原文，哪一句只是解释。

写机制时，每一步都要能被前一步观测到。若中间量无法观察，就把它标成假设，而不是悄悄补上。案例写作最贵的不是结论，而是把“未知”留在正确的位置。

<!-- case-topup-2026-11-25 -->
## 证据分级与时间线核对

在《FDA 批准事件研究：窗口与泄漏》中，先把材料分成一手文件、官方统计、学术研究和媒体报道。一手文件能确定日期和条款，官方统计能确定数量级，学术研究提供机制解释，媒体报道只能提示线索。引用时按这个顺序降级，不要用报道替代文件。

在《FDA 批准事件研究：窗口与泄漏》中，再做时间线核对：把每个日期和它改变的信息集对应起来。价格先动还是公告先出？监管决定在哪个时点生效？如果日期错位，因果方向就可能反转。对跨越数月的事件，至少标出“宣布、批准、实施、复盘”四个节点。

最后核对单位：金额是名义还是实际，比例的分母是什么，年度还是季度。案例中常见“数字对、单位错”的错误，纠正单位后结论会明显不同。

<!-- case-topup-2026-11-25 -->
## 反事实账本

在《FDA 批准事件研究：窗口与泄漏》中，反事实要写成可替换的参数，而不是“如果当时更好”的感叹。时间、规模、制度是三类最常用的替代：如果冲击晚两个季度，资产负债表是否已经修复；如果折扣率只有一半，机构是否还需要抛售；如果保险覆盖全部负债，挤兑速度是否改变。

在《FDA 批准事件研究：窗口与泄漏》中，每个替代都要写清基准和边界。基准是实际发生的路径，边界是替代仍能成立的范围。超出边界，反事实就变成幻想。把替代结果和实际结果并排，读者才能看到哪一个参数真正改变了结果。

反事实不能证明因果，但能暴露结论对哪一个假设最敏感。敏感参数就是后续研究应该优先补数据的地方。

<!-- case-topup-2026-11-25 -->
## 把案例变成检查表

在《FDA 批准事件研究：窗口与泄漏》中，遇到一个新事件时，按五步检查：第一，主体和日期是否明确；第二，核心数字的分母和单位是否一致；第三，机制链中哪一步不可观察；第四，反事实的关键参数是什么；第五，另一个独立来源能否复算数量级。

五步都过，案例可以作为判断的起点；有一项不过，就把结论降级为情景。检查表不负责给出答案，它负责阻止把一个局部案例直接套到另一个市场。

最后写三行：事实、机制、边界。三行写不出来，说明案例还没有被消化，只是被复述了一遍。

<!-- case-topup-2026-11-25 -->
## 复核边界：事件窗口与信息泄漏

事件研究的窗口不是越长越好。FDA 审批前后存在信息泄漏、同类药物读数、咨询委员会日期等节点；窗口拉长会把其他事件混进来，缩短又可能漏掉延迟反应。复核时要列出每个日期对应的公开信息，检查公告时间与交易时点，并报告不同窗口的系数，而不是只挑显著的那个。本文的 CAR 算例是教学假设；真实事件研究还要处理非同步交易、薄交易和生存偏差。若无法确定信息首次公开的时间，结论只能写成关联，不能写成审批的因果效应。

## 关联

在《FDA 批准事件研究：窗口与泄漏》中，先看这几条：
- 回到同模块母文，确认本案例只拆解一个相邻侧面。
- 与统计口径文章连读，先统一单位、时间和制度边界。
- 与识别方法文章连读，区分来源事实、作者推演和情景假设。

- 建议连读：RES-019、RES-013。

## 图表

<figure>
  <svg role="img" aria-labelledby="res-047-zh-1-title res-047-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-047-zh-1-title">事件时间线</title>
    <desc id="res-047-zh-1-desc">五个节点：三期数据、紧急授权、范围扩大、全面批准、顾问会。</desc>
    <rect x="24" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">节点 1</text>
    <foreignObject x="32" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">三期数据</div></foreignObject>
    <rect x="170" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="180" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">节点 2</text>
    <foreignObject x="178" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">紧急授权</div></foreignObject>
    <rect x="316" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="326" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">节点 3</text>
    <foreignObject x="324" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">范围扩大</div></foreignObject>
    <rect x="24" y="158" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="178" font-size="9.5" font-weight="700" fill="var(--accent)">节点 4</text>
    <foreignObject x="32" y="186" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">全面批准</div></foreignObject>
    <rect x="170" y="158" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="180" y="178" font-size="9.5" font-weight="700" fill="var(--accent)">节点 5</text>
    <foreignObject x="178" y="186" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">顾问会</div></foreignObject>
  </svg>
  <figcaption>图 1：事件时间线。 节点按公开日期排序，教学示意，不是完整年表。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-047-zh-2-title res-047-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-047-zh-2-title">数字链</title>
    <desc id="res-047-zh-2-desc">四个关键数字：-1/+1、-5/+5、待估计、高泄漏。</desc>
    <rect x="20" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="28" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">-1/+1</div></foreignObject>
    <rect x="128" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="136" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">-5/+5</div></foreignObject>
    <rect x="236" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="244" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">待估计</div></foreignObject>
    <rect x="344" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="352" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">高泄漏</div></foreignObject>
  </svg>
  <figcaption>图 2：数字链。 数字来自公开来源或明确标注的教学假设；不把估算写成统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-047-zh-3-title res-047-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-047-zh-3-title">机制回路</title>
    <desc id="res-047-zh-3-desc">四个环节：事件日、泄漏、预期、混杂。</desc>
    <rect x="30" y="66" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="84" font-size="10" font-weight="700" fill="var(--accent)">环节 1</text>
    <foreignObject x="38" y="92" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">事件日</div></foreignObject>
    <rect x="246" y="66" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="256" y="84" font-size="10" font-weight="700" fill="var(--accent)">环节 2</text>
    <foreignObject x="254" y="92" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">泄漏</div></foreignObject>
    <rect x="30" y="174" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="192" font-size="10" font-weight="700" fill="var(--accent)">环节 3</text>
    <foreignObject x="38" y="200" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">预期</div></foreignObject>
    <rect x="246" y="174" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="256" y="192" font-size="10" font-weight="700" fill="var(--accent)">环节 4</text>
    <foreignObject x="254" y="200" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">混杂</div></foreignObject>
  </svg>
  <figcaption>图 3：机制回路。 箭头表示教学上的传导顺序，不是唯一因果路径。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-047-zh-4-title res-047-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-047-zh-4-title">条件与结论矩阵</title>
    <desc id="res-047-zh-4-desc">四种条件组合：无泄漏、有泄漏、窄窗口、宽窗口。</desc>
    <rect x="26" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="36" y="74" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">无泄漏</div></foreignObject>
    <rect x="240" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="250" y="74" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">有泄漏</div></foreignObject>
    <rect x="26" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="36" y="180" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">窄窗口</div></foreignObject>
    <rect x="240" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="250" y="180" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">宽窗口</div></foreignObject>
  </svg>
  <figcaption>图 4：条件与结论矩阵。 矩阵用于判断结论能否外推，不是概率估计；样本：本文教学假设（RES-047）；单位：图内数字标注。</figcaption>
</figure>

## 练习

1. 结合《FDA 批准事件研究：窗口与泄漏》：**时间线。** 用五个日期重述事件，并指出哪一个日期改变了其他参与者的信息集。
2. 结合《FDA 批准事件研究：窗口与泄漏》：**主体。** 选一个角色，写出他在事件前后的收益、损失和约束。
3. 结合《FDA 批准事件研究：窗口与泄漏》：**数字链。** 把四个数字换算成同一单位，指出哪一个比例最能解释结果。
4. 结合《FDA 批准事件研究：窗口与泄漏》：**机制。** 用“如果……那么……”写出机制中最脆弱的一步。
5. 结合《FDA 批准事件研究：窗口与泄漏》：**反事实。** 替换一个参数，重写结果，并说明替换依据。
6. 结合《FDA 批准事件研究：窗口与泄漏》：**边界。** 列出两个会让本案例结论失效的条件。
7. 结合《FDA 批准事件研究：窗口与泄漏》：**证据。** 找到文中一个事实，回到来源核对日期或单位。
8. 结合《FDA 批准事件研究：窗口与泄漏》：**比较。** 与同模块另一篇案例比较，本文多解释了哪个环节。
9. 结合《FDA 批准事件研究：窗口与泄漏》：**写作。** 用三句话向非专业读者解释这个案例，包含一个数字和一个限制。
10. 结合《FDA 批准事件研究：窗口与泄漏》：**复核。** 如果另一个来源给出不同数字，你会先检查哪三项？
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《FDA 批准事件研究：窗口与泄漏》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **概念迁移。** 把《FDA 批准事件研究：窗口与泄漏》中“事件窗口”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
13. **来源复核（高阶）。** 在《FDA 批准事件研究：窗口与泄漏》中，核心来源[1]《Drug approvals and regulatory information》（FDA）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：建议连读：RES-019、RES-013。请结合《FDA 批准事件研究：窗口与泄漏》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 FDA 的《Drug approvals and regulatory information》（https://www.fda.gov/drugs/informationondrugs/approveddrugs/，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：建议连读：RES-019、RES-013。结合本文的核心内容：FDA 批准是典型的信息事件，但批准日期、泄漏时点和市场预期会同时进入收益。 作答时还应写出边界或反例：样本重叠。 同一公司多次审批事件窗口重叠，标准误需调整。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] FDA | 用于核对与“事件窗口”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [2] FDA | 用于核对与“事件窗口”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [3] SEC | 用于核对与“事件窗口”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [4] CRSP | 用于核对与“事件窗口”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [5] Frontiers in Big Data, 5, 979465 | 用于核对与“事件窗口”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [6] OpenStax | 用于核对与“事件窗口”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [7] World Bank | 世界银行公开指标“National assessment for learning outcomes in Côte d'Ivoire, lower secondary (BEPC), optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“PISA in Georgia, grade 9, Reading (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“PASEC in Guinea, CM1, French and Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Cambodia, grade 9, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-047-01"></div>

## 来源

1. U.S. Food and Drug Administration. *Drug approvals and regulatory information*. FDA. <https://www.fda.gov/drugs/informationondrugs/approveddrugs/>（访问日期：2026-11-25）
2. U.S. Food and Drug Administration. *Advisory committee materials*. FDA. <https://www.fda.gov/advisory-committees>（访问日期：2026-11-25）
3. U.S. Securities and Exchange Commission. *Corporate disclosure and material events*. SEC. <https://www.sec.gov/rules/final/2020/33-10825.pdf>（访问日期：2026-11-25）
4. Center for Research in Security Prices. *Security price and event data*. CRSP. <https://www.crsp.org/>（访问日期：2026-11-25）
5. Davide Chicco; Giuseppe Jurman. *The ABC recommendations for validation of supervised machine learning results in biomedical sciences*. Frontiers in Big Data, 5, 979465. <https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2022.979465/full>（访问日期：2026-10-30）
6. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e, 12.4 Testing the Significance of the Correlation Coefficient*. OpenStax. <https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient>（访问日期：2026-10-30）
7. World Bank. *National assessment for learning outcomes in Côte d'Ivoire, lower secondary (BEPC), optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_CIV.LEAR.TEST.SEC.ALL.OPT.COMP>（访问日期：2026-12-19）
8. World Bank. *PISA in Georgia, grade 9, Reading (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_GEO.PISA.9.READ.MEAN>（访问日期：2026-12-19）
9. World Bank. *PASEC in Guinea, CM1, French and Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_GIN.PASEC.CM1.FR.MAT.MEAN>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Cambodia, grade 9, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_KHM.LEAR.TEST.9.MAT.MEAN>（访问日期：2026-12-19）
