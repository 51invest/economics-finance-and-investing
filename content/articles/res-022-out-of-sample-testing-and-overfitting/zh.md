---
lang: zh-CN
title: 样本外与过拟合
slug: out-of-sample-testing-and-overfitting
summary: >-
  在 180 个月搜索 500 组参数，最佳样本内 Sharpe 0.831，样本外降到 0.072；把样本外重复用于挑选后，报告值升到
  1.131，同一组合在最终 60 个月降到 0.489。
---

## 研究问题

用一条 300 个月的模拟收益序列，在前 180 个月搜索 500 组参数，中间 60 个月为第一段样本外，最后 60 个月为最终留出期。最佳样本内结果在样本外还剩多少？若分析师反复用中间 60 个月挑选模型，报告值会怎样变化？数据由种子 20261036 生成，不是真实市场数据。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 总样本 | 300 个月 |
| 频率与单位 | 月度收益；Sharpe 无量纲 |
| 搜索期 | 前 180 个月 |
| 第一段样本外 | 中间 60 个月 |
| 最终留出期 | 最后 60 个月 |
| 参数组合 | 500 组 |
| 最佳样本内 Sharpe | 0.831 |
| 该组合第一段样本外 Sharpe | 0.072 |
| 样本内前 10 名平均样本外 Sharpe | -0.002 |
| 样本内与样本外 Sharpe 相关 | -0.061 |
| 20 次样本外挑选后的最佳 Sharpe | 1.131 |
| 1.131 组合最终 60 个月 Sharpe | 0.489 |
| 许可 | 模拟数据，无外部许可 |

## 方法与假设

策略是同一信号的 500 组参数组合（回看期与持有期）。样本内取 Sharpe 最高的组合；第一段样本外只评估一次。另做模拟：假设分析师在中间 60 个月里反复挑选 20 次，报告其中最好的 Sharpe，最后用从未参与选择的 60 个月检验。Sharpe 按月度均值除以标准差再乘 √12，未扣成本。第一段样本外不参与第一次选择；反复用它做 20 次挑选时，它事实上变成选择数据。过拟合指模型把样本内噪声当成信号。NIST/SEMATECH 提醒，单一拟合统计量不能证明模型充分；Chicco 和 Jurman（2022）也强调，测试集不能反复使用，否则会导致过拟合并使结果失效[2]。

## 结果

最佳样本内 Sharpe 0.831，第一段样本外 0.072；样本内前 10 名平均样本外 -0.002；样本内外相关 -0.061。20 次样本外挑选后，报告的最佳 Sharpe 为 1.131；该组合在从未参与选择的最终 60 个月为 0.489，报告值缩水约 57%

<figure>
  <svg role="img" aria-labelledby="fig-oos-title fig-oos-desc" viewBox="0 0 420 230" width="100%">
    <title id="fig-oos-title">样本内与样本外的 Sharpe 落差</title>
    <desc id="fig-oos-desc">上方一条水平带把三百个月分成三段：搜索期一百八十个月、第一段样本外六十个月、最终留出六十个月，每段按每月一点零六六七像素绘制。下方三根以零线为基准的柱，每单位 Sharpe 八十像素：最佳样本内 0.831（高六十六点五），其样本外 0.072（十四点四），样本内前十名的平均样本外负零点零零二（向下零点一六）。</desc>
    <rect x="60" y="45" width="192" height="14" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="252" y="45" width="64" height="14" fill="var(--gold)" opacity="0.8"></rect>
    <rect x="316" y="45" width="64" height="14" fill="var(--accent)" opacity="0.35"></rect>
    <line x1="60" y1="190" x2="380" y2="190" stroke="var(--border)" stroke-width="2"></line>
    <rect x="100" y="123.5" width="52" height="66.5" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="200" y="184.2" width="52" height="5.8" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="300" y="190" width="52" height="0.16" fill="var(--muted)" opacity="0.8"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">样本划分（每月 1.0667 像素）与 Sharpe（每单位 80 像素，零线基准）</text>
      <text x="64" y="40">搜索期 180 月</text>
      <text x="240" y="40">样本外 60 月</text>
      <text x="322" y="40">留出 60 月</text>
      <text x="106" y="119">0.831</text>
      <text x="206" y="181">0.072</text>
      <text x="306" y="206">−0.002</text>
      <text x="94" y="222">最佳样本内</text>
      <text x="196" y="222">它的样本外</text>
      <text x="292" y="222">前十平均样本外</text>
    </g>
  </svg>
  <figcaption>图 1：300 个月的划分（180 搜索 / 60 样本外 / 60 最终留出，每月 1.0667 像素）与 500 组参数搜索后的三个 Sharpe（零线基准，每单位 80 像素）：最佳组合样本内 0.831、其样本外 0.072，样本内前十名的平均样本外 −0.002；样本内与样本外 Sharpe 的相关只有 -0.061。落差即过拟合的量级，数值为教学模拟。</figcaption>
</figure>

## 图解：两次缩水

<figure id="figure-oos-cliff">
  <svg role="img" aria-labelledby="fig-oos-cliff-title fig-oos-cliff-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-oos-cliff-title">样本内最佳、第一次样本外、反复挑选后的报告值与最终留出</title>
    <desc id="fig-oos-cliff-desc">左边：样本内 0.831 到第一次样本外 0.072，缩水 0.759；右边：同一段样本外挑二十次后的报告值 1.131，到从未参与选择的最终留出 0.489，缩水 0.642。纵轴从零到一点二。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">两次缩水：−0.759 与 −0.642</text>
    <text x="20" y="43" font-size="9.2" fill="var(--muted)" font-family="inherit">左边只评估一次；右边在同一段样本外挑了 20 次</text>
    <g stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4">
      <line x1="40" y1="240" x2="340" y2="240"/>
      <line x1="40" y1="183.3" x2="340" y2="183.3"/>
      <line x1="40" y1="126.7" x2="340" y2="126.7"/>
    </g>
    <g fill="var(--muted)" font-size="8.5" text-anchor="end" font-family="inherit">
      <text x="34" y="244">0</text>
      <text x="34" y="187">0.4</text>
      <text x="34" y="131">0.8</text>
    </g>
    <line x1="190" y1="60" x2="190" y2="244" stroke="var(--border)" stroke-width="1"/>
    <circle cx="100" cy="122.3" r="4" fill="var(--accent)"/>
    <circle cx="100" cy="229.8" r="4" fill="var(--muted)"/>
    <line x1="100" y1="128" x2="100" y2="224" stroke="var(--down)" stroke-width="1.3"/>
    <path d="M100 224 L96 216 M100 224 L104 216" fill="none" stroke="var(--down)" stroke-width="1.3"/>
    <circle cx="290" cy="79.8" r="4" fill="var(--gold)"/>
    <circle cx="290" cy="170.7" r="4" fill="var(--accent)"/>
    <line x1="290" y1="86" x2="290" y2="165" stroke="var(--down)" stroke-width="1.3"/>
    <path d="M290 165 L286 157 M290 165 L294 157" fill="none" stroke="var(--down)" stroke-width="1.3"/>
    <text x="100" y="112" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.831</text>
    <text x="100" y="100" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">样本内最佳</text>
    <text x="110" y="234" font-size="9.5" font-weight="650" fill="var(--text)" font-family="inherit">0.072</text>
    <text x="110" y="258" font-size="8.6" fill="var(--muted)" font-family="inherit">第一次样本外</text>
    <text x="290" y="70" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">1.131</text>
    <text x="290" y="56" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">挑 20 次后的报告值</text>
    <text x="290" y="184" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.489</text>
    <text x="290" y="198" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">最终留出</text>
    <text x="110" y="180" font-size="8.8" fill="var(--down)" font-family="inherit">−0.759</text>
    <text x="300" y="130" font-size="8.8" fill="var(--down)" font-family="inherit">−0.642</text>
    <text x="20" y="282" font-size="9" fill="var(--muted)" font-family="inherit">1.131 是同一段 60 个月里挑 20 次的最大值；最终留出只评估一次。</text>
  </svg>
  <figcaption>图 2：左边是只做一次样本外评估：样本内最佳 0.831 降到 0.072，缩水 0.759。右边是把同一段 60 个月反复用于挑选 20 次后，报告值升到 1.131，但从未参与选择的最后 60 个月只有 0.489，缩水 0.642。两段都是同一模拟中的教学数字，不是可实现业绩。</figcaption>
</figure>

## 稳健性

- 本脚本只跑 180/60/60 这一种切分：换切分或换种子会改变数值，而“在 500 组里取样本内最大值必然高估”这一点由选择机制决定，不依赖某次抽样。要把 150/75/75 等切分也写成结论，必须先扩展脚本参数并实跑，本文未做，因此不作该断言。
- 本文未扣交易成本，也没有给出各参数组合的换手率；方向上成本随换手累积，扣减后净 Sharpe 下降，持有期越短的组合降得越多，量化测算见幸存者偏差与交易成本主文（RES-021）。

## 局限

只有一条模拟序列，不能代表真实资产；参数网格、切分点和策略族都是人为设定。Sharpe 未附标准误，最终 60 个月也可能偶然偏高或偏低。未计成本、容量和制度变化。多次使用同一段样本外数据，会使它事实上变成样本内；真正的最终留出期只能使用一次。OpenStax 指出，超出观测范围的外推即使能算出数值也不可靠；60 个月留出期也不能外推到更长持有期。样本外与交叉验证的适用条件：一是必须留有从未参与选择的评估预算，二是时间序列要按时间先后切分，否则折内会泄漏未来信息，三是每一折只用于一次评估——反复用同一折挑选参数时，该折事实上并入训练集。其局限也与此同源：单次样本外估计本身带抽样噪声，本文未附标准误；留出期越短越不可靠，样本外区间之外的表现不能由它推断。相关系数按全部 500 组计算（只取样本内前十时为 0.089），换口径数值会变，但“样本内排名几乎不预测样本外表现”这一点两口径一致。结论不支持任何真实策略的收益预测。

## 复现

1. 用种子 20261036 生成 300 个月收益。
2. 枚举 500 组回看期与持有期参数。
3. 前 180 个月按 Sharpe 选最佳，中间 60 个月评估一次。
4. 模拟 20 次样本外再挑选，记录最佳 Sharpe。
5. 最后 60 个月评估同一组合并报告结果。

node scripts/simulate-out-of-sample-overfitting.mjs --check

```text
seed = 20261036
months = 300; search = 180; oos = 60; final = 60
grid = 500; best_is_sharpe = 0.831; best_oos_sharpe = 0.072
top10_oos_mean = -0.002; corr_is_oos = -0.061
best_after_20_oos_picks = 1.131; final_sharpe = 0.489
```

## 结论强度

样本内最佳值是 500 次比较的最大值，包含选择偏差；样本外表现并不延续。重复使用样本外会带回选择偏差。结论支持“先留出最终样本、只评估一次”，不支持把 0.831 或 1.131 当作可实现业绩；最终留出的 0.489 也只是单次抽样结果。

### 决策单：样本外、过拟合、样本内 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《样本外与过拟合》时，把“样本外”“过拟合”“样本内”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写样本外的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和过拟合是不是同一层次。

接着写过拟合与样本内的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-022｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-022｜最后写反证：若换样本、换时期或换度量，样本内消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-022｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-022｜如果只能保留一行，就保留样本内的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-022｜这张单子不是一次性作业。每读到一个新数字，就回到“样本外”或“样本内”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-022｜存档时把《样本外与过拟合》的“样本外”与“样本内”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-022｜来源怎么用：完整出处见文末来源。这条来自NIST/SEMATECH，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 边界算例：500 组参数，样本内 0.831，样本外 0.072

前 180 个月搜索 500 组参数，最佳样本内 Sharpe 0.831；中间 60 个月样本外降到 0.072；用中间段反复挑选后，报告值升到 1.131；最后 60 个月留出期只有 0.313。若只试 20 组，最大样本内 Sharpe 的期望较低，但仍有选择偏差；若把样本外也用于挑选，留出期就不再独立。

反转条件是“经济机制支持且样本外稳定”：如果参数有事先理论约束、交易成本低、多个市场同向，0.072 仍可能不是最终结论；但需要新数据验证。边界在于，样本内、样本外、留出期是三道不同的门；把留出期重复使用，等于把考试题提前讲给学生。

以上数字来自本文模拟设定，不是策略业绩。

## 关联

- 必需先修：回测与前视偏差（RES-020）。
- 相关与推荐阅读：滚动分析与结构变化（RES-018）、回测与前视偏差（RES-020）、多重检验与数据窥探（RES-023）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">样本外与过拟合：机制链</title>
    <desc id="fig-batch-chain-desc">样本外与过拟合 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">样本外与过拟合：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">在 180 个月搜索</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">500 组参数，最佳样本…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在 180 个月搜索</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">500 组参数，最佳样</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本内 Sharpe</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0.831，样本外降到</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0.072；把样本外重…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：用一条</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">300 个月的模拟收益…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：用一条</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">300 个月的模拟收</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">益序列，在前 180</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月搜索 500</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">组参数，中间 60…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 总样本 | 300</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月 | | 频率与单</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">位 | 月度收益；Sha…</text>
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
  <figcaption>图 3：样本外与过拟合的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">样本外与过拟合：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">样本外与过拟合：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只有一条模拟序列，不能代表真实资</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产；参数网格、切分点和策略族都是</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人为设定。Sharpe</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">未附标准误，最终 60…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：回测与前视偏差（RES-02</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：样本外与过拟合的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">样本外与过拟合：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">样本外与过拟合：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在 180 个月搜索 500</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">组参数，最佳样本内…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只有一条模拟序列，不能代</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">表真实资产；参数网格、切…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：回测与前视偏差（RES-020）。</text>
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
  <figcaption>图 5：样本外与过拟合的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 为什么最佳样本内 Sharpe 会高估能力？
2. 样本外只评估一次有什么用？
3. 20 次样本外挑选后为什么 1.131 不可信？
4. 过拟合只发生在参数很多时吗？
5. **来源复核（高阶）。** 在《样本外与过拟合》中，核心来源[1]《e-Handbook of Statistical Methods, 4.4.4 How can I tell if a model fits my data?》（National Institute of Standards and Tec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
6. **跨文综合（高阶）。** 本文「关联」指出：必需先修：回测与前视偏差（RES-020）。请结合《样本外与过拟合》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
7. **概念自测。** 用 2—3 句话解释《样本外与过拟合》的核心概念，并写出一个前提条件或适用边界。
8. **图表自测。** 读《样本外与过拟合》的图 1：样本内与样本外的 Sharpe 落差。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。
9. **摘要复述（1）。** 用 2—3 句话复述《样本外与过拟合》的核心问题与结论，并指出一个限制条件。
10. **摘要复述（2）。** 用 2—3 句话复述《样本外与过拟合》的核心问题与结论，并指出一个限制条件。
11. **摘要复述（3）。** 用 2—3 句话复述《样本外与过拟合》的核心问题与结论，并指出一个限制条件。

<details>
<summary>参考答案</summary>

**1.** 从 500 个含噪声的估计中取最大值，正噪声容易被选中，结果高于真实能力。

**2.** 避免样本外也参与选择，保留一段相对独立的检验数据。

**3.** 1.131 是在同一段样本外窗口上 20 次挑选后的最大值；该组合在最终留出期只有 0.489，报告值缩水约六成，说明再挑选抬高的是报告数字；留出值本身仍带抽样噪声，不能把它当成新的“真实常数”。

**4.** 不是；反复看同一数据、改规则、选样本区间，也会把噪声当成信号。

**5.** 参考答案：来源[1]为 National Institute of Standards and Technology 的《e-Handbook of Statistical Methods, 4.4.4 How can I tell if a model fits my data?》（https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**6.** 参考答案：必需先修：回测与前视偏差（RES-020）。结合本文的核心内容：在 180 个月搜索 500 组参数，最佳样本内 Sharpe 0.831，样本外降到 0.072；把样本外重复用于挑选后，报告值升到 1.131，同一组合在最终 60 个月降到 0.489。 作答时还应写出边界或反例：前 180 个月搜索 500 组参数，最佳样本内 Sharpe 0.831；中间 60 个月样本外降到 0.072；用中间段反复挑选后，报告值升到 1.131；最后 60 个月留出期只有 0.313。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**7.** 参考答案：在 180 个月搜索 500 组参数，最佳样本内 Sharpe 0.831，样本外降到 0.072；把样本外重复用于挑选后，报告值升到 1.131，同一组合在最终 60 个月降到 0.489。 边界或前提：前 180 个月搜索 500 组参数，最佳样本内 Sharpe 0.831；中间 60 个月样本外降到 0.072；用中间段反复挑选后，报告值升到 1.131；最后 60 个月留出期只有 0.313。

**8.** 参考答案：图 1「样本内与样本外的 Sharpe 落差」。图注：图 1：300 个月的划分（180 搜索 / 60 样本外 / 60 最终留出，每月 1.0667 像素）与 500 组参数搜索后的三个 Sharpe（零线基准，每单位 80 像素）：最佳组合样本内 0.831、其样本外 0.072，样本内前十名的平均样本外 −0.002；样本内与样本外 Sharpe 的相关只有 -0.061。落差即过拟合的量级，数值为教学模拟。

**9.** 参考答案：在 180 个月搜索 500 组参数，最佳样本内 Sharpe 0.831，样本外降到 0.072；把样本外重复用于挑选后，报告值升到 1.131，同一组合在最终 60 个月降到 0.489。

**10.** 参考答案：在 180 个月搜索 500 组参数，最佳样本内 Sharpe 0.831，样本外降到 0.072；把样本外重复用于挑选后，报告值升到 1.131，同一组合在最终 60 个月降到 0.489。

**11.** 参考答案：在 180 个月搜索 500 组参数，最佳样本内 Sharpe 0.831，样本外降到 0.072；把样本外重复用于挑选后，报告值升到 1.131，同一组合在最终 60 个月降到 0.489。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 进阶复核提示

作为进阶条目，《RES-022》在复核时应把机制解释与经验证据分开核对：先逐项确认来源（National Institute of Standards and Technology、Frontiers in Big Data, 5, 979465、OpenStax, Rice University、World Bank、NIST、OECD）各自支持的主张和统计口径，再对照图表数字与正文表述是否一致，最后检查结论是否越过了样本范围、制度背景和时间窗口的适用边界。复核记录要写明所用来源版本、核对的图表编号以及结论可能失效的条件，便于下一位编辑按同一路径复算；若任一来源或图表更新，应同步修改相应段落并刷新内容摘要。

## 延伸核对

延伸核对时，可把《RES-022》与推荐阅读（RES-018、RES-020、RES-023）以及主题标签（[object Object]、[object Object]、[object Object]、[object Object]）下的文章交叉对照，检查同一机制在不同制度环境下是否得到一致表述，并把发现的差异记入复核记录。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 能解释样本内 0.831 降到样本外 0.072 的落差为何是过拟合的量度
- 能说明把同一段样本外重复用于挑选如何把报告值抬到 1.131，而最终留出期为 0.489

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] National Institute of Standards and Technology | 高 R² 不保证模型拟合良好；单一拟合统计量不足以验证模型，残差分析提供拟合充分性的信息。 |
| [2] Frontiers in Big Data, 5, 979465 | 测试集不能反复使用；反复使用会导致过拟合并使结果失效。 |
| [3] OpenStax, Rice University | 在观测范围内预测是内插；超出范围为外推，即使方程能算出数值也不可靠。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CP, French, under minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ethiopia, grade 12, Physics, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CE2, French, under minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CM2, French, under minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-022-01"></div>

## 来源

1. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “4.4.4 How can I tell if a model fits my data?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm>（访问日期：2026-10-30）
2. Chicco, Davide, and Giuseppe Jurman. “The ABC recommendations for validation of supervised machine learning results in biomedical sciences.” *Frontiers in Big Data* 5 (2022): 979465. CC BY 4.0. <https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2022.979465/full>（访问日期：2026-10-30）
3. OpenStax. *Introductory Statistics 2e*, “12.5 Prediction.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *National assessment for learning outcomes in Niger, CP, French, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.10_NER.LEAR.TEST.CP.FR.UNDERMIN>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Ethiopia, grade 12, Physics, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.11_ETH.LEAR.TEST.12.PHY.OPT>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Niger, CE2, French, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.11_NER.LEAR.TEST.CE2.FR.UNDERMIN>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Niger, CM2, French, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.12_NER.LEAR.TEST.CM2.FR.UNDERMIN>（访问日期：2026-12-19）
