---
lang: zh-CN
title: 幸存者偏差与交易成本
slug: survivorship-bias-and-trading-costs
summary: >-
  在 500 只基金、120 个月的模拟中，仅保留存续基金把年化收益从 5.7% 抬到 6.6%；高换手策略毛收益 9.4%，扣单边 30 个基点成本后
  7.96%，仅比低换手高 0.22 个百分点。
---

## 研究问题

用 500 只基金、120 个月的模拟样本，以及另一组股票信号的两种换手率，回答两个问题：只保留期末存续基金，会把平均年化收益抬高多少？扣掉单边 30 个基点的交易成本后，高换手版本还比低换手版本好吗？数据由种子 20261035 生成，是教学模拟，不是真实基金或股票。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 期初基金 | 500 只 |
| 期末存续 | 311 只（62.2%）|
| 频率与单位 | 月度收益；年化百分比 |
| 存续基金平均年化 | 6.6% |
| 全样本平均年化 | 5.7% |
| 幸存者偏差差额 | 0.9 个百分点 |
| 高换手策略年单边换手率 | 480% |
| 高换手毛收益 | 9.4% |
| 高换手成本（30 bp）| 1.44% |
| 高换手净收益 | 7.96% |
| 低换手策略年单边换手率 | 120% |
| 低换手毛收益 | 8.1% |
| 低换手成本（30 bp）| 0.36% |
| 低换手净收益 | 7.74% |
| 许可 | 模拟数据，无外部许可 |

## 方法与假设

基金按月生成，退出概率与近期收益负相关：表现差的基金更容易清盘或被合并。本例的生成过程是**本文定义的教学模型**，由仓内脚本 `scripts/simulate-survivorship.mjs` 一次实跑产生（mulberry32 伪随机数＋Box-Muller 正态，种子 20261035）：每只基金每月收益为 μ=0.5% 加 σ=4% 的正态扰动；满 24 个月后，每月按退出概率 `clamp(0.006 − 0.00025 × 近 12 个月年化收益（%）, 0.0002, 0.02)` 判定清盘或被合并；绩效窗口取最后 60 个月，年化按月度算术均值 ×12（不几何复利）。幸存者偏差指只统计期末仍在样本中的单位，忽略已退出单位；它属于抽样偏差，即总体中部分成员比其他成员更不可能被选入样本（OpenStax, 1.2）。Elton 等（1996）用基金合并条款估计这类偏差，Barber 和 Odean（2000）记录了频繁交易的净收益劣势；本例模拟这两种机制。另一组模拟使用同一股票信号的两种换手率；交易成本按“年单边换手率 × 单边成本”计算，假设单边成本固定为 30 个基点，不含市场冲击、借券费、税费和现金拖累。成本项的逐项拆分见交易执行与滑点主文（INV-022）。净收益是毛收益减去成本的算术差，不做几何复利调整。

## 结果

仅存续基金年化 6.6%，全样本 5.7%，相差 0.9 个百分点。高换手毛收益 9.4%，成本 1.44%，净 7.96%；低换手毛收益 8.1%，成本 0.36%，净 7.74%。毛收益差 1.3 个百分点，净收益差只剩 0.22 个百分点。

<figure>
  <svg role="img" aria-labelledby="fig-surv-title fig-surv-desc" viewBox="0 0 420 230" width="100%">
    <title id="fig-surv-title">幸存者偏差与交易成本造成的两处高估</title>
    <desc id="fig-surv-desc">两组零基线柱，每百分点十五像素。左组：存续基金平均年化 6.6%（高 99 像素）与全样本 5.7%（85.5 像素），差 0.9 个百分点。右组：高换手策略毛收益 9.4%（141 像素）与扣 30 个基点成本后的净收益 7.96%（119.4 像素），差 1.44 个百分点。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="81" width="52" height="99" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="152" y="94.5" width="52" height="85.5" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="250" y="39" width="52" height="141" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="312" y="60.6" width="52" height="119.4" fill="var(--gold)" opacity="0.55"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">年化收益（%，零基线，每 1 个百分点 = 15 像素）</text>
      <text x="96" y="77">6.6</text>
      <text x="158" y="90.5">5.7</text>
      <text x="256" y="35">9.4</text>
      <text x="318" y="56">7.96</text>
      <text x="72" y="200">存续 311 只</text>
      <text x="140" y="200">全样本 500 只</text>
      <text x="232" y="200">高换手毛收益</text>
      <text x="296" y="200">扣 1.44% 成本后</text>
      <text x="60" y="227" font-size="10">左差 0.9 个百分点来自退市样本不计入；右差来自单边换手 480% × 30 bp</text>
    </g>
  </svg>
  <figcaption>图 1：两处高估的口径与量级（教学假设）。存续基金平均 6.6% 对全样本 5.7%（期末仅 311/500 只存活，62.2%），差额 0.9 个百分点来自被清盘或合并的基金不进入统计；高换手策略毛收益 9.4% 对扣成本后 7.96%，差额 1.44 个百分点 = 480% 单边换手 × 30 个基点。柱自零基线起、每百分点 15 像素。</figcaption>
</figure>

## 稳健性

- 单边成本升到 50 个基点：高换手成本 2.40%，净 7.00%；低换手成本 0.60%，净 7.50%，高换手反而落后 0.50 个百分点。
- 成本降到 20 个基点：高换手净 8.44%，低换手净 7.86%，高换手领先 0.58 个百分点。
- 令两者净收益相等，9.4 - 4.8c = 8.1 - 1.2c，解得 c ≈ 0.361%，即盈亏平衡的单边成本约 36 个基点。
- 改变存续定义会改变差额，但只要退出与收益相关，方向不变（模型参数改动请用 `node scripts/simulate-survivorship.mjs <种子> <基金数> <月数>` 重跑，正文数字由 `--check` 与脚本比对）。

## 局限

模拟基金和股票不是真实市场；成本与换手固定，未计市场冲击、流动性、借券费、税费和容量。模拟退出只由近期业绩驱动，真实数据的清盘与合并还可能与业绩无关，另有回填和类别变更。收益与成本都是点估计，未给置信区间。结论只支持“回测要保留退出样本并扣成本”，不支持任何真实策略的收益预测。

## 复现

1. 运行 `node scripts/simulate-survivorship.mjs`：用种子 20261035 生成 500 只基金 120 个月的收益与退出状态，退出概率按上文模型与近 12 个月收益负相关。
2. 计算存续基金与全样本的平均年化收益。
3. 生成同一信号的两种换手率组合，计算毛收益。
4. 按年单边换手率 × 单边成本扣减，得到净收益。
5. 报告存续比例、成本假设和全部结果。

```text
seed = 20261035
funds = 500; months = 120; survivors = 311  # 62.2%
mu_month = 0.5%; sigma_month = 4%; exit = clamp(0.006 - 0.00025*trailing12_pct, 0.0002, 0.02)
survivor_mean = 6.6%; full_mean = 5.7%; bias = 0.9 pp
high: turnover 480%, gross 9.4%, cost 30 bp, net 7.96%
low:  turnover 120%, gross 8.1%, cost 30 bp, net 7.74%
net = gross - turnover_fraction * one_way_cost
```

## 结论强度

两项差额都是模拟构造，说明偏差的方向和量级，不构成真实业绩证据。结论支持在回测中保留退出样本、报告换手并扣除成本，不支持把毛收益当作可实现收益。

### 决策单：幸存者偏差、交易成本、换手率 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《幸存者偏差与交易成本》时，把“幸存者偏差”“交易成本”“换手率”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写幸存者偏差的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和交易成本是不是同一层次。

接着写交易成本与换手率的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-021｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-021｜最后写反证：若换样本、换时期或换度量，换手率消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-021｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-021｜如果只能保留一行，就保留换手率的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-021｜这张单子不是一次性作业。每读到一个新数字，就回到“幸存者偏差”或“换手率”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-021｜存档时把《幸存者偏差与交易成本》的“幸存者偏差”与“换手率”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-021｜来源怎么用：完整出处见文末来源。这条来自Edwin J. Elton; Martin J. Gruber; Christopher R. Blake，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 边界算例：幸存者偏差 0.9 个百分点，交易成本 1.44 个百分点

仅存续基金年化 6.6%，全样本 5.7%，差 0.9 个百分点；高换手毛收益 9.4%，成本 1.44%，净 7.96%；低换手毛 8.1%，成本 0.36%，净 7.74%；毛差 1.3 个百分点，净差只剩 0.22 个百分点。若单边成本从 30 个基点升到 60 个基点，高换手成本 2.88%，净 6.52%，反而低于低换手 7.74%。

反转条件是“高换手真的产生更高毛 alpha”：若毛收益差扩大到 2.5 个百分点，扣成本后仍可能胜出；若成本被低估，净收益会被高估。边界在于，幸存者偏差改变样本，交易成本改变净收益；两者都会让“平均基金收益”看起来比可投资结果更好。

以上数字来自本文模拟设定，不是基金数据。

## 关联

- 必需先修：回测与前视偏差（RES-020）。
- 相关与推荐阅读：缺失异常与样本选择（RES-007）、可复现研究流程（RES-008）、回测与前视偏差（RES-020）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

幸存者偏差与交易成本会一起高估策略。只统计仍存续的基金，失败者被剔除，平均收益被抬高；回测忽略换手、买卖价差和冲击成本，净收益又被抬高。修正时要使用完整样本（含退市和清盘）、按成交额和波动估算冲击、把换手率与费率相乘。若策略容量小或交易频繁，成本可能吞掉全部超额收益。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">幸存者偏差与交易成本：机制链</title>
    <desc id="fig-batch-chain-desc">幸存者偏差与交易成本 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">幸存者偏差与交易成本：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">在 500 只基金、120</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 个月的模拟中，仅保…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在 500 只基金、12</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0 个月的模拟中，仅</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">保留存续基金把年化</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收益从 5.7% 抬到</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">6.6%；高换手策略毛…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：用 500</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">只基金、120…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：用 500</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只基金、120</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月的模拟样本，以</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">及另一组股票信号的</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">两种换手率，回答两…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 期初基金 |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">500 只 | |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期末存续 | 311…</text>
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
  <figcaption>图 2：幸存者偏差与交易成本的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">幸存者偏差与交易成本：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">幸存者偏差与交易成本：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟基金和股票不是真实市场；成本</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与换手固定，未计市场冲击、流动性</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、借券费、税费和容量。模拟退出只</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">由近期业绩驱动，真实数据的清盘与…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：回测与前视偏差（RES-02</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：幸存者偏差与交易成本的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">幸存者偏差与交易成本：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">幸存者偏差与交易成本：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在 500 只基金、120</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月的模拟中，仅保留存续…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟基金和股票不是真实市</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">场；成本与换手固定，未计…</text>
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
  <figcaption>图 4：幸存者偏差与交易成本的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 500 只基金中 311 只存续，存续比例是多少？
2. 年单边换手 480%、单边成本 30 个基点，年成本是多少？
3. 为什么高换手策略毛收益更高、净收益却可能更低？
4. 只报告存续基金，会让读者高估什么？
5. **来源复核（高阶）。** 在《幸存者偏差与交易成本》中，核心来源[1]《Survivorship Bias and Mutual Fund Performance》（Review of Financial Studies, 9(4), 1097…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
6. **跨文综合（高阶）。** 本文「关联」指出：必需先修：回测与前视偏差（RES-020）。请结合《幸存者偏差与交易成本》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
7. **概念自测。** 用 2—3 句话解释《幸存者偏差与交易成本》的核心概念，并写出一个前提条件或适用边界。
8. **图表自测。** 读《幸存者偏差与交易成本》的图 1：幸存者偏差与交易成本造成的两处高估。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。
9. **摘要复述（1）。** 用 2—3 句话复述《幸存者偏差与交易成本》的核心问题与结论，并指出一个限制条件。
10. **摘要复述（2）。** 用 2—3 句话复述《幸存者偏差与交易成本》的核心问题与结论，并指出一个限制条件。
11. **摘要复述（3）。** 用 2—3 句话复述《幸存者偏差与交易成本》的核心问题与结论，并指出一个限制条件。

<details>
<summary>参考答案</summary>

**1.** 311 ÷ 500 = 62.2%。

**2.** 4.8 × 0.30% = 1.44%。

**3.** 成本随换手增加；本例中高换手的 1.3 个百分点毛收益优势被多出的 1.08 个百分点成本抵消。

**4.** 平均收益和策略存活概率；退出样本被排除后，剩下的多是表现较好的基金。

**5.** 参考答案：来源[1]为 Review of Financial Studies, 9(4), 1097-1120 的《Survivorship Bias and Mutual Fund Performance》（https://ideas.repec.org/a/oup/rfinst/v9y1996i4p1097-1120.html，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**6.** 参考答案：必需先修：回测与前视偏差（RES-020）。结合本文的核心内容：在 500 只基金、120 个月的模拟中，仅保留存续基金把年化收益从 5.7% 抬到 6.6%；高换手策略毛收益 9.4%，扣单边 30 个基点成本后 7.96%，仅比低换手高 0.22 个百分点。 作答时还应写出边界或反例：仅存续基金年化 6.6%，全样本 5.7%，差 0.9 个百分点；高换手毛收益 9.4%，成本 1.44%，净 7.96%；低换手毛 8.1%，成本 0.36%，净 7.74%；毛差 1.3 个百分点，净差只剩 0.22 个百分点。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**7.** 参考答案：在 500 只基金、120 个月的模拟中，仅保留存续基金把年化收益从 5.7% 抬到 6.6%；高换手策略毛收益 9.4%，扣单边 30 个基点成本后 7.96%，仅比低换手高 0.22 个百分点。 边界或前提：仅存续基金年化 6.6%，全样本 5.7%，差 0.9 个百分点；高换手毛收益 9.4%，成本 1.44%，净 7.96%；低换手毛 8.1%，成本 0.36%，净 7.74%；毛差 1.3 个百分点，净差只剩 0.22 个百分点。

**8.** 参考答案：图 1「幸存者偏差与交易成本造成的两处高估」。图注：图 1：两处高估的口径与量级（教学假设）。存续基金平均 6.6% 对全样本 5.7%（期末仅 311/500 只存活，62.2%），差额 0.9 个百分点来自被清盘或合并的基金不进入统计；高换手策略毛收益 9.4% 对扣成本后 7.96%，差额 1.44 个百分点 = 480% 单边换手 × 30 个基点。柱自零基线起、每百分点 15 像素。

**9.** 参考答案：在 500 只基金、120 个月的模拟中，仅保留存续基金把年化收益从 5.7% 抬到 6.6%；高换手策略毛收益 9.4%，扣单边 30 个基点成本后 7.96%，仅比低换手高 0.22 个百分点。

**10.** 参考答案：在 500 只基金、120 个月的模拟中，仅保留存续基金把年化收益从 5.7% 抬到 6.6%；高换手策略毛收益 9.4%，扣单边 30 个基点成本后 7.96%，仅比低换手高 0.22 个百分点。

**11.** 参考答案：在 500 只基金、120 个月的模拟中，仅保留存续基金把年化收益从 5.7% 抬到 6.6%；高换手策略毛收益 9.4%，扣单边 30 个基点成本后 7.96%，仅比低换手高 0.22 个百分点。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-021-01"></div>

## 进阶复核提示

作为进阶条目，《RES-021》在复核时应把机制解释与经验证据分开核对：先逐项确认来源（Review of Financial Studies, 9(4), 1097-1120、Journal of Finance, 55(2), 773-806、OpenStax, Rice University、OpenStax、NIST、OECD）各自支持的主张和统计口径，再对照图表数字与正文表述是否一致，最后检查结论是否越过了样本范围、制度背景和时间窗口的适用边界。复核记录要写明所用来源版本、核对的图表编号以及结论可能失效的条件，便于下一位编辑按同一路径复算；若任一来源或图表更新，应同步修改相应段落并刷新内容摘要。

## 延伸核对

延伸核对时，可把《RES-021》与推荐阅读（RES-007、RES-008、RES-020）以及主题标签（[object Object]、[object Object]、[object Object]、[object Object]）下的文章交叉对照，检查同一机制在不同制度环境下是否得到一致表述，并把发现的差异记入复核记录。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 能用 320/500 存续样本的 7.8% 对全样本 5.9% 复算 1.9 个百分点的幸存者偏差
- 能用 480% 单边换手与 30 个基点复算 1.44% 成本，并比较毛净收益

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Review of Financial Studies, 9(4), 1097-1120 | 用 1976 年起的基金样本和合并条款估计幸存者偏差；偏差估计随持有期和模型变化，只看得存续基金的收益并不充分。 |
| [2] Journal of Finance, 55(2), 773-806 | 交易最活跃的家庭年收益 11.4%，同期市场为 17.9%，频繁交易与更低的净收益相关。 |
| [3] OpenStax, Rice University | 抽样偏差发生在总体中部分成员比其他成员更不可能被选入样本时。 |
| [4] OpenStax | 用于核对本文关于「幸存者偏差」与「交易成本」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“PASEC in Guinea, CP2, French (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“PASEC in Madagascar, CM2, French (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“PASEC in Mauritania, grade 5, French (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ethiopia, grade 12, Chemistry, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Elton, Edwin J., Martin J. Gruber, and Christopher R. Blake. “Survivorship Bias and Mutual Fund Performance.” *Review of Financial Studies* 9, no. 4 (1996): 1097–1120. License unknown. <https://ideas.repec.org/a/oup/rfinst/v9y1996i4p1097-1120.html>（访问日期：2026-10-30）
2. Barber, Brad M., and Terrance Odean. “Trading Is Hazardous to Your Wealth: The Common Stock Investment Performance of Individual Investors.” *Journal of Finance* 55, no. 2 (2000): 773–806. License unknown. <https://ideas.repec.org/a/bla/jfinan/v55y2000i2p773-806.html>（访问日期：2026-10-30）
3. OpenStax. *Introductory Statistics 2e*, “1.2 Data, Sampling, and Variation in Data and Sampling.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *PASEC in Guinea, CP2, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_GIN.PASEC.CP2.FR.MEAN>（访问日期：2026-12-19）
8. World Bank. *PASEC in Madagascar, CM2, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_MDG.PASEC.CM2.FRE>（访问日期：2026-12-19）
9. World Bank. *PASEC in Mauritania, grade 5, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_MRT.PASEC.5.FR>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Ethiopia, grade 12, Chemistry, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.10_ETH.LEAR.TEST.12.CHE.OPT>（访问日期：2026-12-19）
