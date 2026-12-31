---
lang: zh-CN
title: 假设检验与实际意义
slug: hypothesis-testing-and-practical-significance
summary: 假设检验把“没有差异”作为原假设，用样本判断证据是否足够拒绝它；p 值小只说明与零假设不一致，不等于效应大、重要或真实。
---

## 研究问题

一个假设的 36 个月样本：月均收益 1.20%，样本标准差 2.40%。策略是否产生了高于零的平均收益？如果事前设定的最低经济要求是每月 0.60%，同一组数据能否支持“达到实际意义”？本文区分统计显著与实际意义，说明 p 值、显著性水平和两类错误。数值为教学假设。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 样本量 n | 36 |
| 样本均值 | 1.20% / 月 |
| 样本标准差 | 2.40 百分点 |
| 标准误 | 0.40 百分点 |
| 原假设 H0 | μ = 0 |
| 备择假设 Ha | μ ≠ 0 |
| 实际意义门槛（事前设定） | 0.60% / 月 |

样本为假设的简单随机样本；门槛在看数据前设定，避免事后挑选标准。

## 方法与假设

检验统计量：

<div class="formula" role="math" aria-label="检验统计量等于样本均值减原假设均值再除以标准误">t = (x̄ - μ0) / (s / √n)</div>

在 H0 下，t 服从自由度 n-1 的 t 分布。取双侧检验，α = 0.05；若 |t| 超过 t(0.975, 35) = 2.030，或 p < 0.05，则拒绝 H0（OpenStax 9.1、9.5）。α 是 H0 为真时错误拒绝的概率；β 是 H0 为假时未能拒绝的概率，随真实差异变小而上升（OpenStax 9.2；NIST 7.1.3 指出小差异更难发现，且 α 降低时 β 上升）。检验功效（power）是 H0 为假时正确拒绝的概率，OpenStax 记作 1−β（OpenStax 9.2）；它与前一句构成一对：显著性水平管的是误报率，功效管的是在给定样本量下真差异被发现的概率。因此本文的 0.60% 实际门槛必须在事前设定：门槛越接近 0，同样的 n=36 越难把功效提上来，只能靠增大样本或改进设计。关键假设：简单随机样本、观察独立、均值抽样分布近似正态、μ0 和门槛事先确定。

## 结果

SE = 2.40/√36 = 0.40。

t = (1.20 - 0)/0.40 = 3.00，df = 35。

双侧 p ≈ 0.005；95% 区间为 0.39% 至 2.01%，不含 0。按 α = 0.05 拒绝 H0，数据与“月均收益为零”不一致。

但门槛是 0.60%：单侧检验 t = (1.20 - 0.60)/0.40 = 1.50，p ≈ 0.071；在 5% 水平不能拒绝 μ ≤ 0.60%。也就是说，统计上能与 0 区分，却不足以证明达到 0.60% 的经济门槛。p = 0.005 不是“H0 为真的概率”，也不是“效应为真的概率”。

<figure>
  <svg role="img" aria-labelledby="fig-prac-title fig-prac-desc" viewBox="0 0 420 190" width="100%">
    <title id="fig-prac-title">统计显著与实际意义是两条不同的线</title>
    <desc id="fig-prac-desc">水平数轴为月度平均超额收益（0 至 2.0 每月百分数）。0 处为原假设值，0.60 处为事前设定的实际意义门槛，1.20 处为样本均值圆点。样本均值既在门槛右侧，也远离 0。</desc>
    <line x1="60" y1="120" x2="380" y2="120" stroke="var(--border)" stroke-width="2"></line>
    <line x1="60" y1="60" x2="60" y2="145" stroke="var(--muted)" stroke-width="2"></line>
    <line x1="156" y1="60" x2="156" y2="145" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 3"></line>
    <circle cx="252" cy="120" r="7" fill="var(--accent)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">月度平均超额收益（% / 月，0 至 2.0）</text>
      <text x="52" y="160">0 = H₀</text>
      <text x="132" y="160">0.60 = 实际意义门槛</text>
      <text x="226" y="100">样本均值 1.20</text>
      <text x="240" y="160">1.20</text>
      <text x="60" y="46">t = 3.00：与 0 显著不同；0.60 门槛未通过（单侧 p≈0.071）</text>
    </g>
  </svg>
  <figcaption>图 1：同一条数轴上的三个位置——原假设 0、事前设定的实际意义门槛 0.60%/月、样本均值 1.20%/月（每 0.1 单位 16 像素）。统计量 t = 1.20 ÷ 0.40 = 3.00（df = 35）说明它不太可能是零效应，门槛线则提醒：显著还要看效应是否大到值得行动。数值为教学假设。</figcaption>
</figure>

## 稳健性

把 α 改为 0.01：t = 3.00 仍超过 2.724，对零的结论不变；实际意义结论仍不成立。若改为单侧 μ > 0，p ≈ 0.0025，结论相同。若样本量增到 100 且均值、标准差不变，SE = 0.24，t = 5.00，95% 区间 0.72% 至 1.68%，此时 0.60% 已落在区间之外，实际意义结论会改变。若测试多个策略、多个期间或反复调整门槛，5% 的假阳性率会累积；应预先登记假设并报告全部尝试。若 36 个月存在序列相关，p 值会过小；若样本有偏，估计中心会偏移。

## 局限

p 值依赖抽样设计和模型假设；它不衡量效应大小、经济价值或因果。统计显著可能来自大样本和微小差异，实际显著则取决于成本、风险、容量和机会成本。置信区间也受偏差影响。事后选择门槛、只报告显著结果、把相关当因果，都会夸大证据。本文数字为假设。

## 复现

1. 事前写下 H0、Ha、α 和实际意义门槛。
2. 计算 n、x̄、s、SE、t 和自由度。
3. 由 t 分布得到双侧或单侧 p 值。
4. 与 α 比较，写出结论强度。
5. 报告置信区间、效应大小和全部检验。

```text
se = s / sqrt(n)
t = (mean - mu0) / se
p_two = 2 * (1 - pt(abs(t), df=n-1))
```

## 结论强度

在这组假设数据中，月均收益与 0 的差异在 5% 水平统计显著（t = 3.00，p ≈ 0.005，95% 区间 0.39% 至 2.01%）；但不能证明达到 0.60% 的实际门槛（单侧 p ≈ 0.071），也不证明策略有效、可复制或具有因果效应。

### 决策单：假设检验、p 值、显著性水平 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《假设检验与实际意义》时，把“假设检验”“p 值”“显著性水平”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写假设检验的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和p 值是不是同一层次。

接着写p 值与显著性水平的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-012｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-012｜最后写反证：若换样本、换时期或换度量，显著性水平消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-012｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-012｜如果只能保留一行，就保留显著性水平的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-012｜这张单子不是一次性作业。每读到一个新数字，就回到“假设检验”或“显著性水平”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-012｜存档时把《假设检验与实际意义》的“假设检验”与“显著性水平”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-012｜来源怎么用：完整出处见文末来源。这条来自Barbara Illowsky; Susan Dean，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 边界算例：一次检验与多次检验

文中基准：n = 36、月均 1.20%、标准差 2.40 个百分点、标准误 0.40，t = 3.00，双侧 p ≈ 0.005。若只检验一个事前设定的假设，5% 水平下拒绝 H0；但“p = 0.005”不是“假设为真的概率”，也不是“效应很大的概率”。

如果同时检验 5 个独立策略，每个都用 5%，至少一个假阳性的概率约为 1 - 0.95⁵ = 22.6%。Bonferroni 校正把每个检验的门槛降到 0.05/5 = 0.01；文中 p = 0.005 仍能通过。若同时检验 20 个策略，门槛降到 0.0025，同一个 p = 0.005 就不再显著。数据没变，结论随检验次数改变。

| 检验个数 | 单次 α | 至少一次假阳性概率 | 校正门槛 | p = 0.005 是否显著 |
| ---: | ---: | ---: | ---: | --- |
| 1 | 5% | 5.0% | 5% | 是 |
| 5 | 5% | 22.6% | 1.0% | 是 |
| 20 | 5% | 64.2% | 0.25% | 否 |

实际意义也要单独看。文中 0.60% 的经济门槛对应单侧 p ≈ 0.071，5% 水平不能拒绝“μ ≤ 0.60%”；统计上能与 0 区分，不等于达到值得行动的门槛。若样本增到 100、均值和标准差不变，SE 降到 0.24，t = 5.00，0.60% 会落在 95% 区间之外，实际意义结论才改变。

边界是：α、检验次数、样本量和经济门槛必须一起报告；p 值不是效应大小，也不是因果证明。若只报告“显著”，不报告做了多少次检验和门槛，读者无法判断这是发现还是筛选出来的偶然。这也是 p 值门槛不能替代经济判断的原因。不报告检验次数，单个 p 值就无法支持可复现的结论。

## 关联

- 继续读：统计推断：“置信区间”与“假设检验”的案例研判（RES-053）。
- 必需先修：抽样与置信区间（RES-011）。
- 相关与推荐阅读：概率分布与期望方差（RES-009）、抽样与置信区间（RES-011）、线性回归入门（RES-013）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

p 值回答的是“在原假设为真时，看到至少这么极端结果的概率”，不是“原假设为真的概率”。显著性水平 5% 只是事前设定的错误率阈值；多次检验会放大第一类错误，样本很大则会把微小差异推成显著。实际意义要看效应大小、置信区间和决策成本：一个统计显著但经济上只值 0.1% 的差异，可能不值得行动。报告时应同时给出估计值、区间、检验次数和缺失数据处理。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">假设检验与实际意义：机制链</title>
    <desc id="fig-batch-chain-desc">假设检验与实际意义 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设检验与实际意义：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设检验把“没有区分</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">”作为原假设，用样本…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设检验把“没有区</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分”作为原假设，用</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">样本判断证据能否足</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">够拒绝它；p</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值小只说明与零假设…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设的</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 36 个月样本：月均收…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的 36 个月样本：月</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">均收益 1.20%，样本</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">标准差 2.40%。策</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">略能否产生了高于零…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 样本量 n | 36</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | 样本均值 |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1.20% / 月 | |…</text>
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
  <figcaption>图 2：假设检验与实际意义的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">假设检验与实际意义：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设检验与实际意义：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">p 值依赖抽样设计和模型假设；它不</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">衡量效应大小、经济价值或因果。统</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">计显著可能来自大样本和微小差异，</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">实际显著则取决于成本、风险、容量…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：抽样与置信区间（RES-01</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：假设检验与实际意义的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">假设检验与实际意义：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设检验与实际意义：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设检验把“没有差异”作</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">为原假设，用样本判断证据…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">p 值依赖抽样设计和模型</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设；它不衡量效应大小、…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：抽样与置信区间（RES-011）。</text>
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
  <figcaption>图 4：假设检验与实际意义的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. p = 0.04 是否说明效应重要？
2. 样本增大时 p 值如何变化？实际意义是否随之改变？
3. 解释 α 与 β 的区别，以及为什么固定样本下不能同时降低两者。
4. 用本文的框架说明「假设检验」与「p 值」之间的因果链，并给出一个可观察指标。
5. 结合《假设检验与实际意义》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **回源核对。** 回到来源[1]《Introductory Statistics 2e, 9.1 Null and Alternative Hypotheses》，找出正文关于“假设检验”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《假设检验与实际意义》中哪一个结论需要重写。
7. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“假设检验”的常见误读，用一个反例或数量级估算说明它为什么不成立。
8. **来源复核（高阶）。** 在《假设检验与实际意义》中，核心来源[1]《Introductory Statistics 2e, 9.1 Null and Alternative Hypotheses》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：抽样与置信区间（RES-011）。请结合《假设检验与实际意义》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《假设检验与实际意义》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《假设检验与实际意义》的图 1：统计显著与实际意义是两条不同的线。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 不说明。p 值只衡量在 H0 下观察到当前或更极端结果的概率；重要性要看效应大小、区间、成本和风险。

**2.** 在效应和标准差不变时，样本增大会降低标准误、提高 t、减小 p；实际意义取决于门槛和经济条件，不会自动改变。

**3.** α 是 H0 为真时错误拒绝的概率，β 是 H0 为假时未拒绝的概率。固定样本下降低 α 会提高 β；要同时降低需增大样本或改进设计。

**8.** 参考答案：来源[1]为 OpenStax 的《Introductory Statistics 2e, 9.1 Null and Alternative Hypotheses》（https://openstax.org/books/introductory-statistics-2e/pages/9-1-null-and-alternative-hypotheses，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：抽样与置信区间（RES-011）。结合本文的核心内容：假设检验把“没有差异”作为原假设，用样本判断证据是否足够拒绝它；p 值小只说明与零假设不一致，不等于效应大、重要或真实。 作答时还应写出边界或反例：文中基准：n = 36、月均 1.20%、标准差 2.40 个百分点、标准误 0.40，t = 3.00，双侧 p ≈ 0.005。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：假设检验把“没有差异”作为原假设，用样本判断证据是否足够拒绝它；p 值小只说明与零假设不一致，不等于效应大、重要或真实。 边界或前提：文中基准：n = 36、月均 1.20%、标准差 2.40 个百分点、标准误 0.40，t = 3.00，双侧 p ≈ 0.005。

**11.** 参考答案：图 1「统计显著与实际意义是两条不同的线」。图注：图 1：同一条数轴上的三个位置——原假设 0、事前设定的实际意义门槛 0.60%/月、样本均值 1.20%/月（每 0.1 单位 16 像素）。统计量 t = 1.20 ÷ 0.40 = 3.00（df = 35）说明它不太可能是零效应，门槛线则提醒：显著还要看效应是否大到值得行动。数值为教学假设。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-012-01"></div>

<div data-photo="PH-RES-012-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 原假设通常表述为无差异；备择假设与原假设相反；只有在样本数据支持备择假设时才拒绝原假设。 |
| [2] OpenStax | α 是原假设为真时错误拒绝的概率（第一类错误）；β 是原假设为假时未能拒绝的概率（第二类错误）；检验功效为 1−β。 |
| [3] National Institute of Standards and Technology | 统计检验用原假设和备择假设做定量判断；显著性水平 α 是原假设为真时错误拒绝的风险；β 由真实差异的大小决定，差异越小越难发现，且 α 降低时 β 上升。 |
| [4] OpenStax | 用于核对本文关于「假设检验」与「p 值」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Statistical performance indicators (SPI): Pillar 5 data infrastructure score (scale 0-100)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 1, scores in indicated level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Georgia, grade 9, Language, students in lowest level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in lowest level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “9.1 Null and Alternative Hypotheses.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/9-1-null-and-alternative-hypotheses>（访问日期：2026-10-30）
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “9.2 Outcomes and the Type I and Type II Errors.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/9-2-outcomes-and-the-type-i-and-type-ii-errors>（访问日期：2026-10-30）
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “7.1.3 What are statistical tests?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/prc/section1/prc13.htm>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Statistical performance indicators (SPI): Pillar 5 data infrastructure score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.PIL5>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_VNM.LEAR.TEST.5.MAT1>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 1, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_VNM.LEAR.TEST.5.READ1>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Language, students in lowest level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.10_GEO.LEAR.TEST.9.LANG.LOWEST>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in lowest level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.11_GEO.LEAR.TEST.9.MAT.LOWEST>（访问日期：2026-12-19）
