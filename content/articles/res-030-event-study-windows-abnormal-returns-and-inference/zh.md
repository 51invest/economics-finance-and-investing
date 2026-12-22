---
lang: zh-CN
title: 事件研究：窗口、异常收益与推断
slug: event-study-windows-abnormal-returns-and-inference
summary: 事件研究把事件窗口的实际收益减去模型预期收益，得到异常收益；窗口选择和推断方法决定结论是否可信。
---


## 定义

**事件研究**（event study）衡量某一事件对公司价值的影响。**估计窗口**是在事件前用未受事件影响的日期估计正常收益模型，**事件窗口**是事件前后用于计算异常收益的日期。**异常收益**（AR）是实际收益减模型预期收益；**累计异常收益**（CAR）是窗口内 AR 之和。市场模型常用 R_i = α + β R_m + ε，α、β 从估计窗口得到[1]。

## 直觉

事件研究像看一场手术前后的体检报告：要判断某项治疗是否有效，不能只看术后指标，还要看术前趋势、同期其他病人的变化和测量误差。异常收益就是“扣掉市场正常波动后，事件窗口内多出来的那部分收益”。估计窗口是术前基线，事件窗口是术后观察期，检验统计量则回答“这点异常是真实效果，还是噪声”。窗口选得越宽，越容易把其他消息混进来；窗口太窄，又可能漏掉延迟反应。

## 机制

步骤是：定义事件和事件日，选估计窗口和事件窗口，估计正常收益模型，计算 AR 和 CAR，再做横截面或时间序列检验。事件日必须来自公开且可验证的时间戳，否则会前视。窗口越长，越能捕捉延迟反应，也越容易混入其他消息。薄交易会让收盘价滞后，AR 被平滑；事件重叠会让多个公司的 AR 相关，普通 t 检验低估标准误。模型误设、非正常收益分布和波动率上升也要处理[2][3]。

## 例子与计算

假设估计窗口得到 α=0.0、β=1.2，事件日市场收益 1.0%，公司实际收益 3.2%。预期收益为 1.2%，AR = 3.2% − 1.2% = 2.0%。若事件后两天 AR 分别为 1.5% 和 −0.5%，三日 CAR = 2.0% + 1.5% − 0.5% = 3.0%。若估计窗口残差标准差为 1.5%，单日 AR 2.0% 的 t 值约 1.33，在常规阈值下不显著；CAR 的显著性还要考虑事件期相关性。以上为教学假设，不含交易成本和横截面相关。

## 第二个算例：市场模型与显著性

假设用 120 个交易日估计市场模型，得到 α = 0.001、β = 1.2。事件日市场收益 2.0%，个股收益 3.0%，预期收益 = 0.001 + 1.2 × 0.02 = 0.025，异常收益 = 0.03 − 0.025 = 0.005，即 0.5%。若异常收益的标准差为 1.5%，单日 t 值 = 0.5%/1.5% = 0.33，远低于常用 1.96 的门槛，不能拒绝“没有异常收益”。若事件窗口 3 天的累计异常收益为 1.5%，标准差按 √3 放大到 2.6%，t 值约 0.58，仍不显著。只有把估计窗口的残差标准差、事件聚集和横截面相关性一起考虑，才能判断 0.5% 是经济上有意义，还是统计上只是噪声。以上为教学假设。

## 边界与误区

第一，事件日不是公告日就可能是前视；盘后公告应把事件日放到下一交易日。第二，异常收益不是因果证明，事件可能与其他消息同时发生。第三，CAR 不能简单把每日 AR 相加后套用单日 t 检验，事件期存在相关和波动率变化。第四，薄交易和停牌会让价格无法及时反映信息。第五，样本很小或事件高度重叠时，显著性检验要改用稳健标准误或置换检验。

## 失败模式

第一种失败是事件日错位：公告在收盘后发布，却把当天算进事件窗口；应把首次可交易的反应日记为第 0 天。第二种失败是混淆事件：同一窗口内有财报、并购或行业政策，异常收益无法归因于单一事件。第三种失败是薄交易和停牌：价格没有连续更新，β 估计和异常收益都被扭曲。第四种失败是事件聚集：同一行业多家公司在同一天发生事件，横截面相关性使 t 值虚高；应使用聚类稳健标准误或组合法。第五种失败是多重检验：试了多个窗口、多个模型，只报告最显著的一个，等于数据挖掘。

## 三问自检

第一，事件日是否按“首次可交易反应”定义，估计窗口是否干净、没有混入事件期？第二，异常收益模型是什么，α、β、残差标准差和基准是否写清，是否检查了薄交易？第三，统计显著性和经济意义是否分开，是否处理了事件聚集、多重检验和横截面相关？三问都答清，0.5% 的异常收益才有解释力。

## 相邻概念与反例

事件研究容易和案例研究、自然实验混淆。案例研究描述单个事件的机制和背景，不估计平均效应；自然实验利用外生冲击识别因果，需要处理组和对照组；事件研究估计事件窗口的异常收益，重点在预期收益模型和统计推断。三者的识别假设不同。反例是“异常收益显著就是事件有效”：如果事件日与财报、政策或行业新闻重叠，异常收益无法归因于单一事件；如果样本只有一家公司，统计显著性也可能来自噪声。另一个反例是“窗口越长越全面”：窗口越长，混入其他消息的概率越高，估计精度下降；应预先注册窗口和模型，避免事后挑选。比较事件研究，应看事件日定义、估计窗口、基准模型和稳健性。

## 适用边界

本文的事件研究框架适用于事件日可精确识别、预期收益模型可估计、且横截面样本足够的公开市场研究。若事件日模糊、样本只有一家公司，或事件与行业冲击重叠，异常收益的归因和显著性都会削弱。它不适用于把短期异常收益当作长期因果，也不适用于忽略交易成本和流动性。使用时先定义事件日、估计窗口和基准模型，再做安慰剂、子样本和成本调整；显著不是经济意义。

最后，若事件窗口跨越多个交易日，应把周末、假日和停牌造成的价格漂移单独处理；跨市场样本还要统一交易时区和货币，否则异常收益的加总没有可比性。

若样本公司跨行业，应做行业中性化；事件日相近的样本还要按日历聚类，否则标准误会被低估，并应报告经济幅度而不只是 t 值。

并保留可复算的中间记录与脚本。

### 决策单：估计窗口与事件窗口、异常收益与累计、推断、污染与重叠事件 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《事件研究：窗口、异常收益与推断》时，把“估计窗口与事件窗口”“异常收益与累计”“推断、污染与重叠事件”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写估计窗口与事件窗口的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和异常收益与累计是不是同一层次。

接着写异常收益与累计与推断、污染与重叠事件的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-030｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-030｜最后写反证：若换样本、换时期或换度量，推断、污染与重叠事件消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-030｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-030｜如果只能保留一行，就保留推断、污染与重叠事件的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-030｜这张单子不是一次性作业。每读到一个新数字，就回到“估计窗口与事件窗口”或“推断、污染与重叠事件”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-030｜存档时把《事件研究：窗口、异常收益与推断》的“估计窗口与事件窗口”与“推断、污染与重叠事件”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-030｜来源怎么用：完整出处见文末来源。这条来自A. Craig MacKinlay，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 关联

- RES-019 事件研究基础：本文的相邻主文，先读它再读本补篇。
- RES-010 协方差与相关性：本文的相邻主文，先读它再读本补篇。
- RES-013 线性回归入门：本文的相邻主文，先读它再读本补篇。
- RES-008 可复现研究流程：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 Journal of Economic Literature, 35(1), 13-39、OpenStax, Rice University、National Institute of Standards and Technology 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 研究问题

事件研究要回答的是“某个事件发生后，标的的异常收益是否显著偏离正常收益”。关键是正常收益模型、事件窗口、估计窗口和推断方法必须事先固定。

## 数据

需要事件日期、公告时间、价格与收益、基准或市场因子、停牌和缺失记录、样本筛选规则。事件日期要区分公告日、生效日和首个可交易时点。

## 方法

常用市场模型或因子模型估计正常收益，再用事件窗口的实际收益减正常收益得到异常收益；对多个事件做横截面聚合，并报告统计显著性和经济量级。

## 结果

结果要同时报告异常收益、累计异常收益、横截面分布、样本量和置信区间。显著性不等于因果，事件窗口内的其他消息也可能解释结果。

## 稳健性与局限

换估计窗口、换基准、换事件日定义、剔除重叠事件和极端值，检查结论是否稳定。若结果只在一个窗口成立，应写成条件性发现。

## 复现检查清单

保留事件清单、日期来源、收益数据、模型参数、窗口定义和推断代码；用另一段样本或另一市场重跑。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">事件研究：窗口、异常收益与推断：机制链</title>
    <desc id="fig-batch-chain-desc">事件研究：窗口、异常收益与推断 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">事件研究：窗口、异常收益与推断：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">事件研究把事件窗口的</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">实际收益减去模型预期…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">事件研究把事件窗口</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的实际收益减去模型</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">预期收益，得到异常</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收益；窗口选择和推</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">断方法决定结论能否…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：事件研究（event</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> study）衡量某一事件…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：事件研究（eve</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nt study）衡量某</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一事件对公司价值的</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">影响。估计窗口是在</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">事件前用未受事件影…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设估计窗口得到</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">α=0.0、β=1.2，事件…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设估计窗口得到</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">α=0.0、β=1.2，事</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">件日市场收益 1.0%</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，公司实际收益</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">3.2%。预期收益为…</text>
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
  <figcaption>图 1：事件研究：窗口、异常收益与推断的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">事件研究：窗口、异常收益与推断：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">事件研究：窗口、异常收益与推断：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，事件日不是公告日就可能是前</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">视；盘后公告应把事件日放到下一交</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">易日。第二，异常收益不是因果证明</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，事件可能与其他消息同时发生。第…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，事件日不是公告日就可能是前</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">视；盘后公告应把事件日放到下一交</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">易日。第二，异常收益不是因果证明</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，事件可能与其他消息同时发生。第…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：事件研究：窗口、异常收益与推断的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">事件研究：窗口、异常收益与推断：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">事件研究：窗口、异常收益与推断：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">事件研究把事件窗口的实际</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收益减去模型预期收益，得…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，事件日不是公告日就</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可能是前视；盘后公告应把…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，事件日不是公告日就可能是前视；</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">盘后公告应把事件日放到下一交易日。第…</text>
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
  <figcaption>图 3：事件研究：窗口、异常收益与推断的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-030-event-study-windows-abnormal-returns-and-inference-example-title fig-030-event-study-windows-abnormal-returns-and-inference-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-030-event-study-windows-abnormal-returns-and-inference-example-title">算例三行卡：事件研究：异常收益与显著性</title>
    <desc id="fig-030-event-study-windows-abnormal-returns-and-inference-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单日异常收益</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.5%</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">实际 3.0% − 预期 2.5%</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单日 t 值</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.33</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">0.5% / 1.5% 标准差</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">三日累计异常收益</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">1.5%</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">t 值约 0.58</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：异常收益看起来有量级，统计上可能只是噪声。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：估计窗口与事件窗口的作用有什么不同？
2. **计算或推理：** 计算：β=1.2、市场收益 1.0%、公司收益 3.2%，单日 AR 是多少？
3. **适用条件：** 适用条件：为什么多个公司同一事件日的 CAR 不能直接用普通 t 检验？
4. 用 100 字说明“事件研究：窗口、异常收益与推断”里的核心指标，必须写出分母和单位。
5. 把“估计窗口与事件窗口”与“异常收益与累计”各写成一个可观察变量，并指出二者的时间差。
6. 给“推断、污染与重叠事件”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《事件研究：窗口、异常收益与推断》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《事件研究：窗口、异常收益与推断》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《事件研究：窗口、异常收益与推断》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“估计窗口与事件窗口”。
11. **回源核对。** 回到来源[1]《Event Studies in Economics and Finance》，找出正文关于“估计窗口与事件窗口”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《事件研究：窗口、异常收益与推断》中哪一个结论需要重写。
12. **来源复核（高阶）。** 在《事件研究：窗口、异常收益与推断》中，核心来源[1]《Event Studies in Economics and Finance》（Journal of Economic Literature, 35(1),…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：RES-019 事件研究基础：本文的相邻主文，先读它再读本补篇。请结合《事件研究：窗口、异常收益与推断》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 估计窗口用于估计正常收益模型参数；事件窗口用于计算异常收益，不能混用。

**2.** 预期 1.2%，AR = 3.2% − 1.2% = 2.0%。

**3.** 同一事件会让公司收益相关，普通 t 检验低估标准误；需用聚类、稳健标准误或横截面检验。

**12.** 参考答案：来源[1]为 Journal of Economic Literature, 35(1), 13-39 的《Event Studies in Economics and Finance》（https://ideas.repec.org/a/aea/jeclit/v35y1997i1p13-39.html，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：RES-019 事件研究基础：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：事件研究（event study）衡量某一事件对公司价值的影响。 作答时还应写出边界或反例：第一，事件日不是公告日就可能是前视；盘后公告应把事件日放到下一交易日。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-030-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Journal of Economic Literature, 35(1), 13-39 | 用于核对“事件研究：窗口、异常收益与推断”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] OpenStax, Rice University | 用于核对“事件研究：窗口、异常收益与推断”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] National Institute of Standards and Technology | 用于核对“事件研究：窗口、异常收益与推断”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Educational attainment, at least completed lower secondary, population 25+, male (%) (cumulative)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Educational attainment, at least completed lower secondary, population 25+, total (%) (cumulative)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Educational attainment, at least completed post-secondary, population 25+, female (%) (cumulative)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Educational attainment, at least completed post-secondary, population 25+, male (%) (cumulative)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. A. Craig MacKinlay. *Event Studies in Economics and Finance*. Journal of Economic Literature, 35(1), 13-39. RePEc index record; cite the indexed item and link, no reproduction. <https://ideas.repec.org/a/aea/jeclit/v35y1997i1p13-39.html>（访问日期：2026-11-03）
2. OpenStax. *Introductory Statistics 2e, 12.3 The Regression Equation*. OpenStax, Rice University. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation>（访问日期：2026-10-30）
3. NIST/SEMATECH. *e-Handbook of Statistical Methods, 4.4.4 How can I tell if a model fits my data?*. National Institute of Standards and Technology. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Educational attainment, at least completed lower secondary, population 25+, male (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.CUAT.LO.MA.ZS>（访问日期：2026-12-19）
8. World Bank. *Educational attainment, at least completed lower secondary, population 25+, total (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.CUAT.LO.ZS>（访问日期：2026-12-19）
9. World Bank. *Educational attainment, at least completed post-secondary, population 25+, female (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.CUAT.PO.FE.ZS>（访问日期：2026-12-19）
10. World Bank. *Educational attainment, at least completed post-secondary, population 25+, male (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.CUAT.PO.MA.ZS>（访问日期：2026-12-19）
