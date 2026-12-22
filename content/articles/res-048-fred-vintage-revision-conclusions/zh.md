---
lang: zh-CN
title: FRED vintage 复现：修订如何改变结论
slug: fred-vintage-revision-conclusions
summary: >-
  同一季度 GDP 在首次公布、二次估计和多年后终值可以相差几个百分点。用终值回测当时决策，会高估信息可得性；用 vintage
  数据，才能复现“当时知道什么”。
---


## 背景与时间线

在《FRED vintage 复现：修订如何改变结论》中，这个案例处理的是一个有明确日期、参与者和结果的事件。正文只把来源能核对的部分写成事实，把“如果条件不同会怎样”单独放进反事实一节。事实入口见[1][2][3][4]。

### 2020-04

美国 2020 年二季度 GDP 首次估计按年率下降约 32.9%。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2020-05

第二次估计修正为约 -31.4%，分项与库存假设调整。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2020-06

第三次估计继续修正，收入与支出分项变化。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2021-07

年度基准修订重设部分水平值。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

### 2024

多年后终值与最初发布差距缩小，但季度路径仍不同。这条记录的价值不在日期本身，而在它改变了谁的信息、约束或激励。把相邻两条放在一起，能看到决策窗口有多短。

## 可获得的信息与主体

- **统计机构（数据发布者）**：按固定日历发布初值、修正值和终值，每次补充新调查。在压力下，这个角色的最优动作会随制度、信息和流动性变化，而不是固定不变。
- **研究者（回测者）**：若用终值代替 vintage，会看到当时不存在的精度。在压力下，这个角色的最优动作会随制度、信息和流动性变化，而不是固定不变。
- **政策制定者（实时使用者）**：在数据不完整时做判断，必须接受修订风险。在压力下，这个角色的最优动作会随制度、信息和流动性变化，而不是固定不变。

## 结果与数字链

- **初值**：-32.9 %（年化）。
- **二次估计**：-31.4 %（年化）。
- **修订幅度**：约 1.5 个百分点。
- **发布滞后**：约 1 个月。

把四个数字放回同一条链：先看规模，再看比例，最后看速度。规模决定是否值得处理，比例决定谁承担损失，速度决定政策有没有时间介入。三者缺一，数字就只是背景。

## 机制

1. **样本补充。** 初值来自不完整调查，后续月份补充样本，水平与分项改变。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。
2. **基准修订。** 年度基准重设行业权重和价格口径，历史序列整体移动。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。
3. **实时决策。** 政策制定者只能看到 vintage，不知道终值。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。
4. **回测偏差。** 用终值训练模型会高估预测能力，低估不确定性。 这一步需要和上一步分开检查，否则会把同时发生的两件事写成因果。

## 反事实

1. **如果只用终值。** 回测的策略会显得更准确，但使用了未来信息。 反事实不是预测，而是把关键参数写出来，供读者替换。
2. **如果只用初值。** 噪声更大，模型可能过度反应。 反事实不是预测，而是把关键参数写出来，供读者替换。

## 边界与误读

1. **vintage 覆盖。** 不是所有序列都有完整历史版本，缺失时需说明。 遇到这种情况，应把结论降级为情景，而不是继续外推。
2. **修订原因。** 样本补充、方法变化和基准重设性质不同，不能合并处理。 遇到这种情况，应把结论降级为情景，而不是继续外推。

在《FRED vintage 复现：修订如何改变结论》中，读这个案例时，最容易犯的错误是把事后可见的结果当成事前必然。决策者当时看到的数据、法律和政治约束都不同；把“如果我在场会怎样”写成反事实，必须先交代你掌握了哪些当时不可得的信息。

<!-- case-topup-2026-11-25 -->
## 案例方法：从事实到机制

在《FRED vintage 复现：修订如何改变结论》中，一个案例要能被复核，至少要有四层：日期与主体、可观察数字、机制链、反事实。日期回答“什么时候”，主体回答“谁做了什么”，数字回答“规模多大”，机制回答“为什么连得起来”。四层缺一层，故事就会变成评论。

以“数据修订”为例，来源能直接支持的是公开日期、机构名称和披露数字；需要作者推演的是这些数字如何通过“实时信息”传导。把两层分开写，读者才知道哪一句可以回到原文，哪一句只是解释。

写机制时，每一步都要能被前一步观测到。若中间量无法观察，就把它标成假设，而不是悄悄补上。案例写作最贵的不是结论，而是把“未知”留在正确的位置。

<!-- case-topup-2026-11-25 -->
## 证据分级与时间线核对

在《FRED vintage 复现：修订如何改变结论》中，先把材料分成一手文件、官方统计、学术研究和媒体报道。一手文件能确定日期和条款，官方统计能确定数量级，学术研究提供机制解释，媒体报道只能提示线索。引用时按这个顺序降级，不要用报道替代文件。

在《FRED vintage 复现：修订如何改变结论》中，再做时间线核对：把每个日期和它改变的信息集对应起来。价格先动还是公告先出？监管决定在哪个时点生效？如果日期错位，因果方向就可能反转。对跨越数月的事件，至少标出“宣布、批准、实施、复盘”四个节点。

最后核对单位：金额是名义还是实际，比例的分母是什么，年度还是季度。案例中常见“数字对、单位错”的错误，纠正单位后结论会明显不同。

<!-- case-topup-2026-11-25 -->
## 反事实账本

在《FRED vintage 复现：修订如何改变结论》中，反事实要写成可替换的参数，而不是“如果当时更好”的感叹。时间、规模、制度是三类最常用的替代：如果冲击晚两个季度，资产负债表是否已经修复；如果折扣率只有一半，机构是否还需要抛售；如果保险覆盖全部负债，挤兑速度是否改变。

在《FRED vintage 复现：修订如何改变结论》中，每个替代都要写清基准和边界。基准是实际发生的路径，边界是替代仍能成立的范围。超出边界，反事实就变成幻想。把替代结果和实际结果并排，读者才能看到哪一个参数真正改变了结果。

反事实不能证明因果，但能暴露结论对哪一个假设最敏感。敏感参数就是后续研究应该优先补数据的地方。

<!-- case-topup-2026-11-25 -->
## 把案例变成检查表

在《FRED vintage 复现：修订如何改变结论》中，遇到一个新事件时，按五步检查：第一，主体和日期是否明确；第二，核心数字的分母和单位是否一致；第三，机制链中哪一步不可观察；第四，反事实的关键参数是什么；第五，另一个独立来源能否复算数量级。

五步都过，案例可以作为判断的起点；有一项不过，就把结论降级为情景。检查表不负责给出答案，它负责阻止把一个局部案例直接套到另一个市场。

最后写三行：事实、机制、边界。三行写不出来，说明案例还没有被消化，只是被复述了一遍。

<!-- case-topup-2026-11-25 -->
## 复核边界：初值、终值与修订

FRED 的初值、修订值和实时 vintage 不是同一列数字。复核结论时至少取三个 vintage：首次发布、三个月后和一年后；如果修订方向系统性偏上或偏下，原来的转折点可能移动。用最终数据回测会引入前视偏差，用实时数据则要接受噪声。本文的修订算例只展示版本差异，不证明统计机构有政治动机。若某指标的定义或季节调整方法改变，跨 vintage 比较应降级为“不同口径”，不能直接算差异。

## 关联

在《FRED vintage 复现：修订如何改变结论》中，先看这几条：
- 回到同模块母文，确认本案例只拆解一个相邻侧面。
- 与统计口径文章连读，先统一单位、时间和制度边界。
- 与识别方法文章连读，区分来源事实、作者推演和情景假设。

- 建议连读：RES-008、RES-013。

## 图表

<figure>
  <svg role="img" aria-labelledby="res-048-zh-1-title res-048-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-048-zh-1-title">事件时间线</title>
    <desc id="res-048-zh-1-desc">五个节点：初值、二次估计、三次估计、基准修订、终值。</desc>
    <rect x="24" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">节点 1</text>
    <foreignObject x="32" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">初值</div></foreignObject>
    <rect x="170" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="180" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">节点 2</text>
    <foreignObject x="178" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">二次估计</div></foreignObject>
    <rect x="316" y="52" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="326" y="72" font-size="9.5" font-weight="700" fill="var(--accent)">节点 3</text>
    <foreignObject x="324" y="80" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">三次估计</div></foreignObject>
    <rect x="24" y="158" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="178" font-size="9.5" font-weight="700" fill="var(--accent)">节点 4</text>
    <foreignObject x="32" y="186" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">基准修订</div></foreignObject>
    <rect x="170" y="158" width="132" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="180" y="178" font-size="9.5" font-weight="700" fill="var(--accent)">节点 5</text>
    <foreignObject x="178" y="186" width="116" height="48"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">终值</div></foreignObject>
  </svg>
  <figcaption>图 1：事件时间线。 节点按公开日期排序，教学示意，不是完整年表。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-048-zh-2-title res-048-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-048-zh-2-title">数字链</title>
    <desc id="res-048-zh-2-desc">四个关键数字：-32.9%、-31.4%、约 1.5 点、约 1 个月。</desc>
    <rect x="20" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="28" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">-32.9%</div></foreignObject>
    <rect x="128" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="136" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">-31.4%</div></foreignObject>
    <rect x="236" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="244" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">约 1.5 点</div></foreignObject>
    <rect x="344" y="90" width="96" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="352" y="100" width="80" height="54"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 10.5px/1.3 inherit; color: var(--text);">约 1 个月</div></foreignObject>
  </svg>
  <figcaption>图 2：数字链。 数字来自公开来源或明确标注的教学假设；不把估算写成统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-048-zh-3-title res-048-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-048-zh-3-title">机制回路</title>
    <desc id="res-048-zh-3-desc">四个环节：样本、基准、实时、回测。</desc>
    <rect x="30" y="66" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="84" font-size="10" font-weight="700" fill="var(--accent)">环节 1</text>
    <foreignObject x="38" y="92" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">样本</div></foreignObject>
    <rect x="246" y="66" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="256" y="84" font-size="10" font-weight="700" fill="var(--accent)">环节 2</text>
    <foreignObject x="254" y="92" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">基准</div></foreignObject>
    <rect x="30" y="174" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="192" font-size="10" font-weight="700" fill="var(--accent)">环节 3</text>
    <foreignObject x="38" y="200" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">实时</div></foreignObject>
    <rect x="246" y="174" width="184" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="256" y="192" font-size="10" font-weight="700" fill="var(--accent)">环节 4</text>
    <foreignObject x="254" y="200" width="168" height="44"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.3 inherit; color: var(--text);">回测</div></foreignObject>
  </svg>
  <figcaption>图 3：机制回路。 箭头表示教学上的传导顺序，不是唯一因果路径。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-048-zh-4-title res-048-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-048-zh-4-title">条件与结论矩阵</title>
    <desc id="res-048-zh-4-desc">四种条件组合：有 vintage、无 vintage、初值、终值。</desc>
    <rect x="26" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="36" y="74" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">有 vintage</div></foreignObject>
    <rect x="240" y="64" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="250" y="74" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">无 vintage</div></foreignObject>
    <rect x="26" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="36" y="180" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">初值</div></foreignObject>
    <rect x="240" y="170" width="194" height="84" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <foreignObject x="250" y="180" width="174" height="64"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">终值</div></foreignObject>
  </svg>
  <figcaption>图 4：条件与结论矩阵。 矩阵用于判断结论能否外推，不是概率估计；样本：本文教学假设（RES-048）；单位：图内数字标注。</figcaption>
</figure>

## 练习

1. 结合《FRED vintage 复现：修订如何改变结论》：**时间线。** 用五个日期重述事件，并指出哪一个日期改变了其他参与者的信息集。
2. 结合《FRED vintage 复现：修订如何改变结论》：**主体。** 选一个角色，写出他在事件前后的收益、损失和约束。
3. 结合《FRED vintage 复现：修订如何改变结论》：**数字链。** 把四个数字换算成同一单位，指出哪一个比例最能解释结果。
4. 结合《FRED vintage 复现：修订如何改变结论》：**机制。** 用“如果……那么……”写出机制中最脆弱的一步。
5. 结合《FRED vintage 复现：修订如何改变结论》：**反事实。** 替换一个参数，重写结果，并说明替换依据。
6. 结合《FRED vintage 复现：修订如何改变结论》：**边界。** 列出两个会让本案例结论失效的条件。
7. 结合《FRED vintage 复现：修订如何改变结论》：**证据。** 找到文中一个事实，回到来源核对日期或单位。
8. 结合《FRED vintage 复现：修订如何改变结论》：**比较。** 与同模块另一篇案例比较，本文多解释了哪个环节。
9. 结合《FRED vintage 复现：修订如何改变结论》：**写作。** 用三句话向非专业读者解释这个案例，包含一个数字和一个限制。
10. 结合《FRED vintage 复现：修订如何改变结论》：**复核。** 如果另一个来源给出不同数字，你会先检查哪三项？
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“数据修订”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **证据分级。** 从《FRED vintage 复现：修订如何改变结论》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
13. **来源复核（高阶）。** 在《FRED vintage 复现：修订如何改变结论》中，核心来源[1]《ALFRED vintage data》（FRED）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：建议连读：RES-008、RES-013。请结合《FRED vintage 复现：修订如何改变结论》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 FRED 的《ALFRED vintage data》（https://alfred.stlouisfed.org/，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：建议连读：RES-008、RES-013。结合本文的核心内容：同一季度 GDP 在首次公布、二次估计和多年后终值可以相差几个百分点。 作答时还应写出边界或反例：vintage 覆盖。 不是所有序列都有完整历史版本，缺失时需说明。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 按日期重建FRED vintage 复现的关键节点。
- 用数据修订和实时信息解释结果。
- 写出至少两个反事实并说明边界。

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] FRED | 用于核对与“数据修订”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [2] BEA | 用于核对与“数据修订”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [3] BLS | 用于核对与“数据修订”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [4] FRED | 用于核对与“数据修订”相关的时间、制度或数据入口；正文中的教学推演与来源事实分开标注。 |
| [5] Office for National Statistics (UK) | 用于核对与“数据修订”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [6] Office for National Statistics (UK) | 用于核对与“数据修订”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Electric power transmission and distribution losses (% of output)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Laos, grade 5, Mathematics (proficiency)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Moldova, grade 9, proficient competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CM2, French, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“PASEC in Senegal, CM1, French (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-048-01"></div>

## 来源

1. Federal Reserve Bank of St. Louis. *ALFRED vintage data*. FRED. <https://alfred.stlouisfed.org/>（访问日期：2026-11-25）
2. U.S. Bureau of Economic Analysis. *Gross Domestic Product*. BEA. <https://www.bea.gov/data/gdp/gross-domestic-product>（访问日期：2026-11-25）
3. U.S. Bureau of Labor Statistics. *Schedule of releases and revisions*. BLS. <https://www.bls.gov/bls/news-release/home.htm>（访问日期：2026-11-25）
4. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
5. Office for National Statistics. *The Office for National Statistics' Revisions Policy and Correction of Errors Policy*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/guidetostatisticalrevisions>（访问日期：2026-10-30）
6. Office for National Statistics. *National Accounts Revisions Policy: updated January 2026*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/revisionspoliciesforeconomicstatistics/nationalaccountsrevisionspolicyupdateddecember2017>（访问日期：2026-11-03）
7. World Bank. *Electric power transmission and distribution losses (% of output) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.LOSS.ZS>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Laos, grade 5, Mathematics (proficiency) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_LAO.LEAR.TEST.5.MAT.PROF>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Moldova, grade 9, proficient competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_MDA.LEAR.TEST.9.PROF>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Niger, CM2, French, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_NER.LEAR.TEST.CM2.FR.OPTIM>（访问日期：2026-12-19）
11. World Bank. *PASEC in Senegal, CM1, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_SEN.PASEC.CM1.FR.MEAN>（访问日期：2026-12-19）
