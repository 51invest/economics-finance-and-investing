---
lang: zh-CN
title: 缺失异常与样本选择
slug: missing-data-outliers-and-sample-selection
summary: 同一个“平均增长”会随谁被抽中、谁回答、缺失值怎么补和异常值怎么处理而改变；报告规则和敏感性区间，比报告一个精确数字更诚实。
---


## 研究问题

一项调查从 1,000 家企业抽取 100 家，80 家回答；回答者平均增长 6.0%，未回答者假设 -2.0%。只看回答者为 6.0%，按 80%/20% 加权为 4.4%，差 1.6 个百分点。本文问：缺失、异常值和样本选择如何改变描述性统计量，应报告什么才能说明证据边界。数值均为教学假设，未回答者的值现实中不可观测。

## 数据

假设年度调查：总体 1,000 家，样本 100 家。

| 指标 | 定义 | 单位 | 频率 | 期间 | 示例值（假设） | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| 总体 / 样本 / 应答 | 覆盖、抽取、完成 | 家 | 年 | 某年 | 1,000 / 100 / 80 | 不适用（教学假设） |
| 应答率 | 应答 ÷ 样本 | % | 年 | 某年 | 80.0 | 不适用（教学假设） |
| 应答者均值 | 应答者增长均值 | % | 年 | 某年 | 6.0 | 不适用（教学假设） |
| 未应答者均值 | 假设值 | % | 年 | 某年 | -2.0 | 不适用（教学假设） |
| 加权平均 | 0.8 × 6.0 + 0.2 × (-2.0) | % | 年 | 某年 | 4.4 | 不适用（教学假设） |

两例：五个企业增长率 4.0、5.0、6.0、5.0、60.0（%）；十个企业利润率，八个观测均值 6.0%，两个缺失。

异常值是明显偏离样本中其他观测的观测，可能来自编码错误，也可能是真实变异；只有在确认为错误时才可以剔除——这是 NIST/SEMATECH 手册的界定[1]。

## 方法与假设

先定义总体、抽样框、设计和权重；概率抽样给每个单位已知入选概率，权重还原总体。无应答分单位（整个个案）和项目（个别变量）两类。完整案例分析只保留无缺失个案，简单但可能改变样本构成；用于时间序列或配对面板时，它只保留各条序列同时可得的期，其余整期剔除且不插值，被剔除的期要写进记录并在图上留出断点，代价是其他序列在这些期本来可用的观测一并丢弃、可比窗口缩短。加权调整应答者结构；插补用相似单位或模型填补，但引入假设。异常值明显偏离其他观测；先查编码、单位和合并错误，再判断是否真实；识别判据应在查看结果之前定下，不能按结果挑选规则；Grubbs、ESD 和箱线图可辅助识别，掩蔽与淹没会让单一检验漏判或误判，需结合图形判断。异常值不应自动删除；可用中位数、截尾均值或稳健回归，并报告含与不含该值的结果。关键假设是：给定协变量后应答者与未应答者可比较；若缺失取决于未观测结果，加权和插补都不能保证无偏。

站内已有一例可直接核对：本项目两条多序列月度面板（见图表登记）按完整案例处理，2025-10 因来源无值被整月剔除——CHART-002 面板取 2024-01 至 2026-09 共 33 个月，剔除后只余 32 个观测；CHART-010 面板取 2024-01 至 2025-12 共 24 个月，同样剔除该月后余 23 个观测（见 docs/chart-register.json 对应条目）。这不是插补问题：整期剔除保全了逐期对应关系，代价是共同窗口缩短、图上留下断点，因此被剔除的期必须写进记录与图注，不能只在图上看出来。

对无应答造成的缺失值，ONS 采用插补，用相似企业的回报值来估计，并说明插补优于删除所有含缺失值的个案[2]。

## 结果

调查中应答者均值 6.0%；加权后 `0.8 × 6.0 + 0.2 × (-2.0) = 4.4%`，差 1.6 个百分点。

五个企业 4.0、5.0、6.0、5.0、60.0（%）：均值 16.0%，中位数 5.0%，去掉 60.0% 后 5.0%；一个观测把均值抬高 11.0 个百分点，中位数不变。十个企业中八个观测均值 6.0%；两个缺失均为 0.0% 时全样本均值 4.8%，均为 12.0% 时 7.2%。6.0% 只是一个情景：全样本均值 `(48.0 + v1 + v2) ÷ 10` 随两个缺失值单调递增，所以只要两值都落在 0.0% 到 12.0% 之间，均值就在 4.8% 到 7.2% 之间；假设一改，这一区间即失效。合理报告要连同假设给出区间，而不是只报 6.0%。

<figure>
  <svg role="img" aria-labelledby="fig-nr-title fig-nr-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-nr-title">应答者、未应答者与加权总体</title>
    <desc id="fig-nr-desc">以零线为基准的三根柱，每百分点十五像素。应答者（八十家）增长均值为正六个百分点，向上九十像素；假设的未应答者（二十家）均值负二个百分点，向下三十像素；按八比二加权的总体均值为正四点四个百分点，向上六十六像素。</desc>
    <line x1="60" y1="120" x2="380" y2="120" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="30" width="60" height="90" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="190" y="120" width="60" height="30" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="290" y="54" width="60" height="66" fill="var(--accent)" opacity="0.5"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="13">增长均值（%，零线基准，每 1 个百分点 = 15 像素）</text>
      <text x="96" y="26">+6.0</text>
      <text x="196" y="166">−2.0</text>
      <text x="296" y="50">+4.4</text>
      <text x="72" y="200">应答者 80 家</text>
      <text x="176" y="212">未应答者 20 家（假设）</text>
      <text x="284" y="200">加权总体（按 80/20 加权）</text>
    </g>
  </svg>
  <figcaption>图 1：从 1,000 家总体中抽取 100 家、80 家应答（应答率 80%）：应答者均值 +6.0%，若未应答者其实是 −2.0%，真实加权均值为 0.8 × 6.0 + 0.2 × (−2.0) = 4.4%，比只看应答者低 1.6 个百分点（零线基准，每百分点 15 像素）。未应答者均值是假设值，真实研究里它恰恰不可观测——这正是样本选择风险所在。</figcaption>
</figure>

## 稳健性

用中位数、截尾均值或稳健回归替代均值；用抽样、应答或后分层权重；比较应答者与抽样框的规模、行业和地区分布；对缺失值做最好/最坏情景和多重插补；改变异常值规则，报告含与不含极端值的结果；按子样本重算。结论只在一种假设下成立时，应明确写出。失败条件：缺失与未观测结果相关、权重基于错误抽样框、异常值是真实重要观测、样本太小导致中位数不稳定。

## 局限

未应答者真实值不可观测，加权只调整已观测特征；插补模型错了，填补值也错。异常值可能是数据错误或真实结构变化，不能仅凭统计规则判定。小样本的中位数和截尾均值不稳定。数值为假设，不是任何调查或总体的估计。

便利抽样使用现成可得的结果，可能高度偏误；抽样偏差发生在某些总体成员被选中的可能性较低时，会导致对总体作出错误结论——OpenStax 的这组界定适用于本文的样本选择讨论[3]。

## 复现

记录抽样框版本、设计、日期、应答状态、权重、缺失指示（包括被整期剔除的期）、异常值规则、插补模型和软件版本；提供缺失率表、异常值清单和敏感性区间；用原始数据重算 6.0%、4.4%、16.0%、5.0%、4.8% 和 7.2%，并标明假设情景。

## 结论强度

这是描述性敏感性分析：应答者均值 6.0%、加权估计 4.4%、异常值把均值抬高 11.0 个百分点、在两个缺失值都取 0.0% 到 12.0% 之间的假设下全样本均值落在 4.8% 到 7.2% 之间；但不能说总体增长率就是 4.4%，也不能说差异由某个原因造成。

### 决策单：缺失数据、异常值、样本选择 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《缺失异常与样本选择》时，把“缺失数据”“异常值”“样本选择”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写缺失数据的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和异常值是不是同一层次。

接着写异常值与样本选择的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-007｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-007｜最后写反证：若换样本、换时期或换度量，样本选择消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-007｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-007｜如果只能保留一行，就保留样本选择的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-007｜这张单子不是一次性作业。每读到一个新数字，就回到“缺失数据”或“样本选择”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-007｜存档时把《缺失异常与样本选择》的“缺失数据”与“样本选择”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-007｜来源怎么用：完整出处见文末来源。这条来自NIST/SEMATECH，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 关联

- 必需先修：数据单位与统计口径（RES-001）。
- 相关与推荐阅读：频率与时间对齐（RES-003）、季调与数据修订（RES-004）、幸存者偏差与交易成本（RES-021）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">缺失异常与样本选择：机制链</title>
    <desc id="fig-batch-chain-desc">缺失异常与样本选择 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">缺失异常与样本选择：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">同一个“平均增长”会</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">随谁被抽中、谁回答、…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同一个“平均增长”</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">会随谁被抽中、谁回</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">答、缺失值怎么补和</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">异常值怎么处理而改</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">变；报告规则和敏感…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一项调查从</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 1,000 家企业抽取…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一项调查</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">从 1,000</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">家企业抽取 100</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">家，80 家回答；回答</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">者平均增长 6.0%…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设年度调查：总体</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">1,000 家，样本 100…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设年度调查：总体</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 1,000 家，样本</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100 家。</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">读法：先看问题能否成立，再看机制能否连通，最后看判断会不会越界。</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">若中间一步缺证据，后面的结论只能当假设，不能当事实。</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为结构示意，不是新的数据图；样本为本文论证。</text>
  </svg>
  <figcaption>图 2：缺失异常与样本选择的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">缺失异常与样本选择：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">缺失异常与样本选择：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">未应答者真实值不可观测，加权只调</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">整已观测特征；插补模型错了，填补</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值也错。异常值可能是数据错误或真</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">实结构变化，不能仅凭统计规则判定…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-001）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：缺失异常与样本选择的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">缺失异常与样本选择：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">缺失异常与样本选择：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同一个“平均增长”会随谁</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">被抽中、谁回答、缺失值怎…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">未应答者真实值不可观测，</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">加权只调整已观测特征；插…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES-00</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1）。</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">检查</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先定义，再比较；不能只看</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名称</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关不等于因果，局部不等于普遍</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为比较示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：缺失异常与样本选择的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-res-007-poverty-3usd-5-zh-t wbf-res-007-poverty-3usd-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-res-007-poverty-3usd-5-zh-t">日均 3.00 美元（2021 PPP）贫困发生率：五国（2003—2022）</title>
<desc id="wbf-res-007-poverty-3usd-5-zh-d">世界银行日均 3.00 美元（2021 PPP）贫困发生率，2003—2022 年五国完整年度序列，共 20 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,209.6 62.0,209.6 82.0,209.6 102.0,215.3 122.0,209.6 142.0,209.6 162.0,209.6 182.0,209.6 202.0,209.6 222.0,209.6 242.0,209.6 262.0,209.6 282.0,209.6 302.0,209.6 322.0,204.0 342.0,209.6 362.0,204.0 382.0,198.3 402.0,181.3 422.0,175.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,204.0 62.0,209.6 82.0,209.6 102.0,215.3 122.0,215.3 142.0,215.3 162.0,209.6 182.0,209.6 202.0,215.3 222.0,209.6 242.0,209.6 262.0,215.3 282.0,209.6 302.0,209.6 322.0,215.3 342.0,215.3 362.0,209.6 382.0,209.6 402.0,209.6 422.0,209.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,164.3 62.0,170.0 82.0,170.0 102.0,170.0 122.0,170.0 142.0,164.3 162.0,153.0 182.0,136.0 202.0,141.7 222.0,136.0 242.0,124.7 262.0,136.0 282.0,96.3 302.0,113.3 322.0,130.3 342.0,119.0 362.0,158.7 382.0,164.3 402.0,164.3 422.0,175.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,164.3 62.0,158.7 82.0,164.3 102.0,164.3 122.0,181.3 142.0,181.3 162.0,164.3 182.0,175.7 202.0,141.7 222.0,158.7 242.0,141.7 262.0,164.3 282.0,153.0 302.0,141.7 322.0,170.0 342.0,158.7 362.0,164.3 382.0,153.0 402.0,175.7 422.0,170.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,204.0 62.0,56.7 82.0,136.0 102.0,164.3 122.0,181.3 142.0,198.3 162.0,181.3 182.0,181.3 202.0,181.3 222.0,192.7 242.0,181.3 262.0,181.3 282.0,187.0 302.0,192.7 322.0,192.7 342.0,198.3 362.0,209.6 382.0,204.0 402.0,209.6 422.0,198.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">3 % 人口</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.2 % 人口</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2003</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">德国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">法国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">意大利</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">西班牙</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">波兰</text>
</svg>
  <figcaption>图 5：日均 3.00 美元（2021 PPP）贫困发生率：五国（2003—2022）。单位：% 人口；样本：2003—2022 年5国完整年度序列，共 20 个年度观测（德国、法国、意大利、西班牙、波兰）；数据来源：World Bank Open Data（SI.POV.DDAY），见来源[12]；可复算数据表：docs/data-verification/wb-res-007-poverty-3usd.csv。</figcaption>
</figure>

## 练习

1. 100 家中 80 家应答，应答者平均增长 6.0%，未应答者假设 -2.0%，加权平均是多少？
2. 五个企业的增长率为 4.0、5.0、6.0、5.0、60.0（%），均值、中位数和去掉 60.0 后的均值各是多少？
3. 十个企业中八个观测均值 6.0%，两个缺失；若缺失值为 0.0% 或 12.0%，全样本均值分别是多少？
4. 用 100 字说明《缺失异常与样本选择》里的核心指标，必须写出分母和单位。
5. 把“缺失数据”与“异常值”各写成一个可观察变量，并指出二者的时间差。
6. 给“样本选择”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《缺失异常与样本选择》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《缺失异常与样本选择》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《缺失异常与样本选择》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《缺失异常与样本选择》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **反事实演算。** 从《缺失异常与样本选择》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《缺失异常与样本选择》中，核心来源[1]《e-Handbook of Statistical Methods, 1.3.5.17 Detection of Outliers》（National Institute of Standards and Tec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：数据单位与统计口径（RES-001）。请结合《缺失异常与样本选择》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** `0.8 × 6.0 + 0.2 × (-2.0) = 4.4%`。

**2.** 均值 `80.0 ÷ 5 = 16.0%`；中位数 5.0%；去掉 60.0 后 `20.0 ÷ 4 = 5.0%`。

**3.** 缺失为 0.0% 时 `(8 × 6.0 + 2 × 0.0) ÷ 10 = 4.8%`；为 12.0% 时 `(8 × 6.0 + 2 × 12.0) ÷ 10 = 7.2%`。

**12.** 参考答案：来源[1]为 National Institute of Standards and Technology 的《e-Handbook of Statistical Methods, 1.3.5.17 Detection of Outliers》（https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：数据单位与统计口径（RES-001）。结合本文的核心内容：同一个“平均增长”会随谁被抽中、谁回答、缺失值怎么补和异常值怎么处理而改变；报告规则和敏感性区间，比报告一个精确数字更诚实。 作答时还应写出边界或反例：同一个“平均增长”会随谁被抽中、谁回答、缺失值怎么补和异常值怎么处理而改变；报告规则和敏感性区间，比报告一个精确数字更诚实。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] National Institute of Standards and Technology | 异常值是明显偏离样本中其他观测的观测；可能来自编码错误，也可能是真实变异；确认错误时可更正或删除，否则不应简单删除，应使用稳健方法；Grubbs、ESD 和箱线图可辅助识别，掩蔽和淹没要求结合图形。 |
| [2] Office for National Statistics (UK) | 对无应答造成的缺失值采用插补，用相似企业的回报值估计；插补优于删除所有含缺失值的个案；正式估计要求最低应答率（8 月底 64%、12 月底 74%）。 |
| [3] OpenStax | 便利抽样使用现成可得的结果，可能高度偏误；抽样偏差发生在某些总体成员被选中的可能性较低时，会导致对总体作出错误结论；无应答或拒绝参与会使应答者不再代表总体。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Chemicals (% of value added in manufacturing)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid to basic education executed by UNESCO in Madagascar (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, WFP to Mauritania (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, KfW to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, DFID to Niger (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于说明调查样本与口径变化如何影响估计：贫困发生率依赖住户调查年份、PPP 更新与贫困线设定，缺失年份不能当作零。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-007-01"></div>

## 来源

1. NIST/SEMATECH. “e-Handbook of Statistical Methods, 1.3.5.17 Detection of Outliers.” 许可未知. <https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm>（访问日期：2026-10-30）
2. Office for National Statistics. “Annual Business Survey technical report: August 2018.” Open Government Licence v3.0. <https://www.ons.gov.uk/businessindustryandtrade/business/businessservices/methodologies/annualbusinesssurveytechnicalreportaugust2018>（访问日期：2026-10-30）
3. OpenStax. “Introductory Statistics 2e, 1.2 Data, Sampling, and Variation in Data and Sampling.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Chemicals (% of value added in manufacturing) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NV.MNF.CHEM.ZS.UN>（访问日期：2026-12-19）
8. World Bank. *International aid to basic education executed by UNESCO in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_MDG.BAS.AID.UNESCO>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, WFP to Mauritania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_MRT.BAS.AID.WFP>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, KfW to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_MWI.BAS.AID.KFW>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, DFID to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_NER.BAS.AID.DFID>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator SI.POV.DDAY: Poverty headcount ratio at $3.00 a day (2021 PPP) (% of population)*. World Bank. <https://data.worldbank.org/indicator/SI.POV.DDAY>（访问日期：2026-12-21）
